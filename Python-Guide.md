# Python Guide

Complete guide for using protoc-gen-nats-micro with Python to build async NATS microservices.

## Overview

The Python code generator creates async/await clients and servers with full type hints, dataclasses, and interceptor support. All generated code is compatible with Python 3.10+.

## Features

- **Async/await** - Full async support using `asyncio`
- **Type hints** - Complete type annotations for IDE support
- **Dataclasses** - Request/response types as dataclasses
- **Interceptors** - Client and server middleware
- **Headers** - Bidirectional header propagation
- **Error handling** - Type-safe error codes
- **JSON encoding** - Optional JSON instead of protobuf

## Setup

### Prerequisites

```bash
# Install Python 3.10 or later
python --version

# Install required packages
pip install nats-py protobuf
```

### Code Generation

Create a `buf.gen.py.yaml`:

```yaml
version: v2
managed:
  enabled: false
plugins:
  # Standard Python protobuf
  - protoc_builtin: python
    out: gen
  
  # Python type stubs
  - protoc_builtin: pyi
    out: gen
  
  # NATS microservice code
  - local: protoc-gen-nats-micro
    out: gen
    opt:
      - paths=source_relative
      - language=python
```

Generate code:

```bash
# Generate extensions
buf generate --path extensions/proto/natsmicro/options.proto

# Generate your services
buf generate --template buf.gen.py.yaml your/protos
```

## Basic Usage

### Define Service

```protobuf
syntax = "proto3";
package hello.v1;
import "natsmicro/options.proto";

service GreeterService {
  option (natsmicro.service) = {
    subject_prefix: "hello.v1"
    name: "greeter"
    version: "1.0.0"
  };
  
  rpc SayHello(HelloRequest) returns (HelloResponse) {}
}

message HelloRequest {
  string name = 1;
}

message HelloResponse {
  string message = 1;
}
```

### Server Implementation

```python
import asyncio
import nats
from hello.v1.service_nats_pb2 import (
    GreeterServiceServer,
    HelloRequest,
    HelloResponse
)

class GreeterService(GreeterServiceServer):
    async def SayHello(self, request: HelloRequest) -> HelloResponse:
        return HelloResponse(message=f"Hello, {request.name}!")

async def main():
    # Connect to NATS
    nc = await nats.connect("nats://localhost:4222")
    
    # Create service
    service = GreeterService()
    
    # Register with NATS
    await service.register(nc)
    
    print("Server running...")
    
    # Keep running
    try:
        await asyncio.Event().wait()
    except KeyboardInterrupt:
        await service.stop()
        await nc.close()

if __name__ == "__main__":
    asyncio.run(main())
```

### Client Usage

```python
import asyncio
import nats
from hello.v1.service_nats_pb2 import (
    GreeterServiceClient,
    HelloRequest
)

async def main():
    # Connect to NATS
    nc = await nats.connect("nats://localhost:4222")
    
    # Create client
    client = GreeterServiceClient(nc)
    
    # Make request
    response = await client.SayHello(HelloRequest(name="World"))
    print(response.message)  # "Hello, World!"
    
    await nc.close()

if __name__ == "__main__":
    asyncio.run(main())
```

## Advanced Features

### Server Interceptors

Interceptors allow you to add cross-cutting concerns like logging, authentication, and metrics:

```python
from typing import Callable, Awaitable, Any
from hello.v1.shared_nats_pb2 import (
    UnaryServerHandler,
    UnaryServerInterceptor,
    UnaryServerInfo
)

# Logging interceptor
async def logging_interceptor(
    ctx: Any,
    request: Any,
    info: UnaryServerInfo,
    handler: UnaryServerHandler
) -> Any:
    print(f"→ [Server] {info.service}.{info.method}")
    try:
        response = await handler(ctx, request)
        print(f"← [Server] {info.service}.{info.method} - Success")
        return response
    except Exception as e:
        print(f"← [Server] {info.service}.{info.method} - Error: {e}")
        raise

# Authentication interceptor
async def auth_interceptor(
    ctx: Any,
    request: Any,
    info: UnaryServerInfo,
    handler: UnaryServerHandler
) -> Any:
    # Check headers for auth token
    from hello.v1.shared_nats_pb2 import IncomingHeaders
    headers = IncomingHeaders(ctx)
    
    if not headers or "authorization" not in headers:
        from hello.v1.shared_nats_pb2 import ERROR_CODE_UNAUTHENTICATED
        raise Exception(f"[{ERROR_CODE_UNAUTHENTICATED}] Missing authorization")
    
    # Validate token...
    return await handler(ctx, request)

# Register with interceptors
service = GreeterService()
await service.register(
    nc,
    server_interceptors=[logging_interceptor, auth_interceptor]
)
```

### Client Interceptors

```python
from hello.v1.shared_nats_pb2 import (
    UnaryClientInvoker,
    UnaryClientInterceptor
)

# Logging interceptor
async def client_logging_interceptor(
    ctx: Any,
    method: str,
    request: Any,
    response: Any,
    invoker: UnaryClientInvoker
) -> None:
    print(f"→ [Client] Calling {method}")
    await invoker(ctx, method, request, response)
    print(f"← [Client] {method} - Success")

# Auth header interceptor
async def client_auth_interceptor(
    ctx: Any,
    method: str,
    request: Any,
    response: Any,
    invoker: UnaryClientInvoker
) -> None:
    from hello.v1.shared_nats_pb2 import WithOutgoingHeaders
    import nats
    
    # Add auth header
    headers = nats.Header()
    headers["authorization"] = ["Bearer token123"]
    ctx = WithOutgoingHeaders(ctx, headers)
    
    await invoker(ctx, method, request, response)

# Create client with interceptors
client = GreeterServiceClient(
    nc,
    client_interceptors=[client_logging_interceptor, client_auth_interceptor]
)
```

### Headers

#### Server: Reading Request Headers

```python
from hello.v1.shared_nats_pb2 import IncomingHeaders

class GreeterService(GreeterServiceServer):
    async def SayHello(self, request: HelloRequest) -> HelloResponse:
        # Read incoming headers
        headers = IncomingHeaders(request)
        
        if headers:
            trace_id = headers.get("x-trace-id", [""])[0]
            print(f"Trace ID: {trace_id}")
        
        return HelloResponse(message=f"Hello, {request.name}!")
```

#### Server: Setting Response Headers

```python
from hello.v1.shared_nats_pb2 import SetResponseHeaders
import nats

class GreeterService(GreeterServiceServer):
    async def SayHello(self, request: HelloRequest) -> HelloResponse:
        # Set response headers
        headers = nats.Header()
        headers["x-server-version"] = ["1.0.0"]
        headers["x-processed-at"] = [str(asyncio.get_event_loop().time())]
        
        SetResponseHeaders(request, headers)
        
        return HelloResponse(message=f"Hello, {request.name}!")
```

#### Client: Sending Headers

```python
from hello.v1.shared_nats_pb2 import WithOutgoingHeaders
import nats

# Add headers to request context
headers = nats.Header()
headers["x-trace-id"] = ["trace-123"]
headers["authorization"] = ["Bearer token123"]

ctx = WithOutgoingHeaders({}, headers)

response = await client.SayHello(HelloRequest(name="World"), context=ctx)
```

#### Client: Reading Response Headers

```python
from hello.v1.shared_nats_pb2 import ResponseHeaders

response = await client.SayHello(HelloRequest(name="World"))

# Read response headers
headers = ResponseHeaders(response)
if headers:
    server_version = headers.get("x-server-version", [""])[0]
    print(f"Server version: {server_version}")
```

### Error Handling

#### Standard Error Codes

```python
from hello.v1.shared_nats_pb2 import (
    ERROR_CODE_INVALID_ARGUMENT,
    ERROR_CODE_NOT_FOUND,
    ERROR_CODE_ALREADY_EXISTS,
    ERROR_CODE_PERMISSION_DENIED,
    ERROR_CODE_UNAUTHENTICATED,
    ERROR_CODE_INTERNAL,
    ERROR_CODE_UNAVAILABLE
)

class GreeterService(GreeterServiceServer):
    async def SayHello(self, request: HelloRequest) -> HelloResponse:
        if not request.name:
            raise ValueError(f"[{ERROR_CODE_INVALID_ARGUMENT}] Name is required")
        
        if request.name == "admin":
            raise PermissionError(f"[{ERROR_CODE_PERMISSION_DENIED}] Access denied")
        
        return HelloResponse(message=f"Hello, {request.name}!")
```

#### Custom Error Classes

```python
class ServiceError(Exception):
    def __init__(self, code: str, message: str, data: bytes = b""):
        self.code = code
        self.message = message
        self.data = data
        super().__init__(message)
    
    def NatsErrorCode(self) -> str:
        return self.code
    
    def NatsErrorMessage(self) -> str:
        return self.message
    
    def NatsErrorData(self) -> bytes:
        return self.data

# Usage
class GreeterService(GreeterServiceServer):
    async def SayHello(self, request: HelloRequest) -> HelloResponse:
        if not request.name:
            raise ServiceError(
                ERROR_CODE_INVALID_ARGUMENT,
                "Name cannot be empty",
                b'{"field": "name"}'
            )
        
        return HelloResponse(message=f"Hello, {request.name}!")
```

#### Client Error Handling

```python
from hello.v1.shared_nats_pb2 import ERROR_CODE_NOT_FOUND

try:
    response = await client.SayHello(HelloRequest(name="test"))
except Exception as e:
    error_msg = str(e)
    
    if ERROR_CODE_NOT_FOUND in error_msg:
        print("Resource not found")
    elif ERROR_CODE_INVALID_ARGUMENT in error_msg:
        print("Invalid request")
    else:
        print(f"Error: {error_msg}")
```

### Timeouts

#### Service-Level Timeout

```protobuf
service GreeterService {
  option (natsmicro.service) = {
    subject_prefix: "hello.v1"
    timeout: { seconds: 5 }  // 5 second default for all endpoints
  };
  
  rpc SayHello(HelloRequest) returns (HelloResponse) {}
}
```

#### Endpoint-Level Timeout

```protobuf
service GreeterService {
  option (natsmicro.service) = {
    subject_prefix: "hello.v1"
    timeout: { seconds: 5 }
  };
  
  rpc SlowOperation(SlowRequest) returns (SlowResponse) {
    option (natsmicro.endpoint) = {
      timeout: { seconds: 30 }  // Override for this endpoint
    };
  }
}
```

#### Client Timeout

```python
import asyncio

# Using asyncio timeout
try:
    response = await asyncio.wait_for(
        client.SayHello(HelloRequest(name="World")),
        timeout=3.0  # 3 second timeout
    )
except asyncio.TimeoutError:
    print("Request timed out")
```

### Metadata

#### Service Metadata

```protobuf
service GreeterService {
  option (natsmicro.service) = {
    subject_prefix: "hello.v1"
    name: "greeter"
    version: "1.0.0"
    description: "Simple greeting service"
    metadata: {
      key: "team"
      value: "platform"
    }
    metadata: {
      key: "environment"
      value: "production"
    }
  };
  
  rpc SayHello(HelloRequest) returns (HelloResponse) {}
}
```

#### Endpoint Metadata

```protobuf
rpc SayHello(HelloRequest) returns (HelloResponse) {
  option (natsmicro.endpoint) = {
    metadata: {
      key: "category"
      value: "greeting"
    }
    metadata: {
      key: "rate_limit"
      value: "100"
    }
  };
}
```

### JSON Encoding

Use JSON instead of binary protobuf:

```protobuf
service GreeterService {
  option (natsmicro.service) = {
    subject_prefix: "hello.v1"
    json: true  // Use JSON encoding
  };
  
  rpc SayHello(HelloRequest) returns (HelloResponse) {}
}
```

This makes messages human-readable for debugging but is less efficient.

## Generated Code Structure

For a proto file `hello/v1/service.proto`:

```
gen/
  hello/
    v1/
      service_pb2.py          # Protobuf messages
      service_pb2.pyi         # Type stubs
      service_nats_pb2.py     # NATS client & server
      shared_nats_pb2.py      # Shared types (errors, headers, interceptors)
```

### Generated Classes

**Server Base Class:**
```python
class GreeterServiceServer:
    async def SayHello(self, request: HelloRequest) -> HelloResponse:
        raise NotImplementedError()
    
    async def register(
        self,
        nc: nats.Client,
        server_interceptors: list[UnaryServerInterceptor] = None
    ) -> micro.Service:
        ...
    
    async def stop(self) -> None:
        ...
```

**Client Class:**
```python
class GreeterServiceClient:
    def __init__(
        self,
        nc: nats.Client,
        subject_prefix: str = "hello.v1",
        client_interceptors: list[UnaryClientInterceptor] = None
    ):
        ...
    
    async def SayHello(
        self,
        request: HelloRequest,
        timeout: float = 5.0,
        context: Any = None
    ) -> HelloResponse:
        ...
```

## Best Practices

### 1. Use Type Hints

```python
from hello.v1.service_nats_pb2 import HelloRequest, HelloResponse

async def SayHello(self, request: HelloRequest) -> HelloResponse:
    # IDE autocomplete and type checking work perfectly
    return HelloResponse(message=f"Hello, {request.name}!")
```

### 2. Handle Errors Gracefully

```python
from hello.v1.shared_nats_pb2 import ERROR_CODE_INVALID_ARGUMENT

async def SayHello(self, request: HelloRequest) -> HelloResponse:
    if not request.name.strip():
        raise ValueError(
            f"[{ERROR_CODE_INVALID_ARGUMENT}] Name cannot be empty"
        )
    
    return HelloResponse(message=f"Hello, {request.name}!")
```

### 3. Use Interceptors for Cross-Cutting Concerns

```python
# Don't add logging to every method
# DO use interceptors:
await service.register(
    nc,
    server_interceptors=[logging_interceptor, metrics_interceptor]
)
```

### 4. Graceful Shutdown

```python
async def main():
    nc = await nats.connect("nats://localhost:4222")
    service = GreeterService()
    await service.register(nc)
    
    try:
        await asyncio.Event().wait()
    except KeyboardInterrupt:
        print("Shutting down...")
        await service.stop()
        await nc.close()
```

### 5. Connection Management

```python
import nats
from nats.errors import ConnectionClosedError, TimeoutError

async def main():
    try:
        nc = await nats.connect(
            servers=["nats://localhost:4222"],
            reconnect_time_wait=2,
            max_reconnect_attempts=10
        )
        
        # Use connection...
        
    except ConnectionClosedError:
        print("Connection closed")
    except TimeoutError:
        print("Connection timeout")
    finally:
        if nc:
            await nc.close()
```

## Testing

### Unit Testing

```python
import pytest
from hello.v1.service_nats_pb2 import GreeterService, HelloRequest

@pytest.mark.asyncio
async def test_say_hello():
    service = GreeterService()
    
    request = HelloRequest(name="Test")
    response = await service.SayHello(request)
    
    assert response.message == "Hello, Test!"

@pytest.mark.asyncio
async def test_say_hello_empty_name():
    service = GreeterService()
    
    request = HelloRequest(name="")
    
    with pytest.raises(ValueError, match="Name cannot be empty"):
        await service.SayHello(request)
```

### Integration Testing

```python
import pytest
import nats
from hello.v1.service_nats_pb2 import (
    GreeterService,
    GreeterServiceClient,
    HelloRequest
)

@pytest.mark.asyncio
async def test_full_integration():
    # Start NATS (use docker or local server)
    nc = await nats.connect("nats://localhost:4222")
    
    # Start server
    service = GreeterService()
    await service.register(nc)
    
    # Create client
    client = GreeterServiceClient(nc)
    
    # Test request
    response = await client.SayHello(HelloRequest(name="Integration"))
    assert response.message == "Hello, Integration!"
    
    # Cleanup
    await service.stop()
    await nc.close()
```

## Troubleshooting

### Import Errors

**Problem:** `ModuleNotFoundError: No module named 'natsmicro'`

**Solution:** Generate the extension proto first:
```bash
buf generate --path extensions/proto/natsmicro/options.proto
```

### Type Hint Issues

**Problem:** IDE doesn't recognize types

**Solution:** Make sure `.pyi` files are generated:
```yaml
- protoc_builtin: pyi
  out: gen
```

### Async Errors

**Problem:** `RuntimeError: This event loop is already running`

**Solution:** Use `asyncio.run()` at top level:
```python
if __name__ == "__main__":
    asyncio.run(main())
```

### Connection Issues

**Problem:** `nats: connection refused`

**Solution:** Ensure NATS server is running:
```bash
docker run -p 4222:4222 nats
```

## Examples

Complete examples are available in the repository:

- [examples/simple-py/server.py](https://github.com/Toyz/protoc-gen-nats-micro/blob/main/examples/simple-py/server.py) - Full server implementation
- [examples/simple-py/client.py](https://github.com/Toyz/protoc-gen-nats-micro/blob/main/examples/simple-py/client.py) - Client with interceptors
- [examples/protos/](https://github.com/Toyz/protoc-gen-nats-micro/tree/main/examples/protos) - Example proto definitions

## Next Steps

- Review the **[API Reference](API-Reference)** for all proto options
- Check out **[TypeScript Guide](TypeScript-Guide)** for TypeScript examples
- Explore advanced patterns with interceptors and middleware
- Deploy with Docker and Kubernetes

## See Also

- [NATS Python Client](https://github.com/nats-io/nats.py)
- [Protocol Buffers Python](https://protobuf.dev/getting-started/pythontutorial/)
- [Asyncio Documentation](https://docs.python.org/3/library/asyncio.html)
