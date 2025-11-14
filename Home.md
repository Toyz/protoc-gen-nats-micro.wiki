# protoc-gen-nats-micro Wiki

A Protocol Buffers compiler plugin that generates type-safe NATS microservice code using the official `nats.io/micro` framework.

## Quick Links

- **[API Reference](API-Reference)** - Complete proto extension options reference
- **[Go Guide](Go-Guide)** - Go-specific implementation guide
- **[TypeScript Guide](TypeScript-Guide)** - TypeScript-specific documentation
- **[Python Guide](Python-Guide)** - Python async/await implementation guide
- [GitHub Repository](https://github.com/Toyz/protoc-gen-nats-micro)

## Getting Started

### Installation

```bash
go install github.com/toyz/protoc-gen-nats-micro/cmd/protoc-gen-nats-micro@latest
```

### Basic Usage

1. **Define your service** in proto:

```protobuf
syntax = "proto3";
package hello.v1;
import "natsmicro/options.proto";

service GreeterService {
  option (natsmicro.service) = {
    subject_prefix: "hello.v1"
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

2. **Generate code**:

```bash
buf generate
```

3. **Implement the service**:

```go
type greeterService struct{}

func (s *greeterService) SayHello(ctx context.Context, req *hellov1.HelloRequest) (*hellov1.HelloResponse, error) {
    return &hellov1.HelloResponse{
        Message: fmt.Sprintf("Hello, %s!", req.Name),
    }, nil
}

func main() {
    nc, _ := nats.Connect(nats.DefaultURL)
    defer nc.Close()
    
    svc, _ := hellov1.RegisterGreeterServiceHandlers(nc, &greeterService{})
    defer svc.Stop()
    
    select {} // Keep running
}
```

4. **Use the client**:

```go
nc, _ := nats.Connect(nats.DefaultURL)
defer nc.Close()

client := hellov1.NewGreeterServiceNatsClient(nc)
resp, _ := client.SayHello(context.Background(), &hellov1.HelloRequest{Name: "World"})
fmt.Println(resp.Message) // "Hello, World!"
```

## Key Features

- **Zero configuration** - Service metadata defined in proto files
- **Type-safe code** - Compile-time safety for requests/responses/errors
- **Configurable timeouts** - Service, endpoint, and runtime levels
- **Metadata** - Service and endpoint-level for discovery and operations
- **Interceptors** - Middleware for logging, auth, tracing (client and server)
- **Headers** - Bidirectional header propagation (request and response)
- **Multi-language** - Go, TypeScript, Python (Rust planned)
- **Automatic service discovery** - Via NATS, no external dependencies
- **Built-in load balancing** - NATS queue groups

## Documentation

### Core Concepts

- **[API Reference](API-Reference)** - All proto extension options
  - Service options (subject_prefix, name, version, timeout, metadata, skip, json)
  - Endpoint options (timeout, skip, metadata)
  - Generated code reference (Go, TypeScript, Python)

- **[Go Guide](Go-Guide)** - Go implementation guide
  - Setup and code generation
  - Client and server usage
  - Interceptors and middleware
  - Headers and metadata
  - Error handling and timeouts

- **[TypeScript Guide](TypeScript-Guide)** - TypeScript implementation
  - Setup and code generation
  - Client usage
  - Server implementation
  - Interceptors and headers
  - Error handling

- **[Python Guide](Python-Guide)** - Python async/await implementation
  - Async client and server
  - Type hints with dataclasses
  - Interceptors and headers
  - Error handling and timeouts

### Advanced Topics

- **Interceptors** - Middleware for cross-cutting concerns
- **Headers** - Request/response header propagation
- **Metadata** - Service discovery and operation characteristics
- **Timeouts** - Multi-level timeout configuration
- **Error Handling** - Type-safe error codes and custom errors
- **API Versioning** - Running multiple versions simultaneously

## Why protoc-gen-nats-micro?

Existing NATS code generation tools like nRPC were abandoned and didn't integrate with the official `nats.io/micro` framework.

**vs nRPC**: Active maintenance, official micro.Service API, modern idioms, configurable timeouts

**vs gRPC**: Better for internal microservices - built-in service discovery/load balancing, no service mesh needed

## Examples

Check out the [examples directory](https://github.com/Toyz/protoc-gen-nats-micro/tree/main/examples) for complete working code:

- `complex-go` - Multi-service Go server and client with interceptors
- `simple-ts` - TypeScript async client and server
- `simple-py` - Python async client and server

## Community

- **Issues**: [GitHub Issues](https://github.com/Toyz/protoc-gen-nats-micro/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Toyz/protoc-gen-nats-micro/discussions)
- **License**: MIT

## Contributing

Contributions welcome: language templates, observability integrations, benchmarks, interceptor examples.

See the [main repository](https://github.com/Toyz/protoc-gen-nats-micro) for more information.
