# Go Implementation Guide

Complete guide for using `protoc-gen-nats-micro` with Go to build type-safe NATS microservices.

## Table of Contents

- [Setup](#setup)
- [Basic Usage](#basic-usage)
- [Server Implementation](#server-implementation)
- [Client Usage](#client-usage)
- [Advanced Features](#advanced-features)
  - [Interceptors](#interceptors)
  - [Headers](#headers)
  - [Error Handling](#error-handling)
  - [Timeouts](#timeouts)
  - [Metadata](#metadata)
  - [JSON Encoding](#json-encoding)
- [Generated Code Structure](#generated-code-structure)
- [Best Practices](#best-practices)
- [Testing](#testing)
- [Common Issues](#common-issues)

## Setup

### Prerequisites

- Go 1.21 or later
- Protocol Buffers compiler (`protoc`)
- Buf CLI (recommended) or protoc directly
- NATS server running

### Installation

1. **Install the plugin**:

```bash
go install github.com/toyz/protoc-gen-nats-micro/cmd/protoc-gen-nats-micro@latest
```

2. **Install NATS Go client**:

```bash
go get github.com/nats-io/nats.go
```

3. **Configure buf.gen.yaml**:

```yaml
version: v2
plugins:
  - remote: buf.build/protocolbuffers/go
    out: gen
    opt:
      - paths=source_relative
  - local: protoc-gen-nats-micro
    out: gen
    opt:
      - paths=source_relative
      - language=go
```

## Basic Usage

### Define Your Service

Create a proto file with NATS microservice options:

```protobuf
syntax = "proto3";
package example.v1;

import "natsmicro/options.proto";

option go_package = "example/gen/example/v1";

service ExampleService {
  option (natsmicro.service) = {
    subject_prefix: "example_service"
    name: "ExampleService"
    version: "1.0.0"
    description: "Example service for demonstration"
  };
  
  rpc Echo(EchoRequest) returns (EchoResponse) {
    option (natsmicro.endpoint) = {
      timeout: 5
    };
  }
  
  rpc GetGreeting(GreetingRequest) returns (GreetingResponse);
}

message EchoRequest {
  string message = 1;
}

message EchoResponse {
  string message = 1;
  int64 timestamp = 2;
}

message GreetingRequest {
  string name = 1;
}

message GreetingResponse {
  string greeting = 1;
}
```

### Generate Code

```bash
# Using buf
buf generate

# Or using protoc directly
protoc --go_out=. --go_opt=paths=source_relative \
  --nats-micro_out=. --nats-micro_opt=paths=source_relative,language=go \
  proto/example/v1/service.proto
```

This generates:
- `service.pb.go` - Protobuf message types
- `service_nats.pb.go` - NATS client and server code
- `shared_nats.pb.go` - Shared types (errors, headers)

## Server Implementation

### Basic Server

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"
    "os/signal"
    "syscall"
    "time"

    "github.com/nats-io/nats.go"
    pb "example/gen/example/v1"
)

// Implement the service interface
type exampleService struct{}

func (s *exampleService) Echo(ctx context.Context, req *pb.EchoRequest) (*pb.EchoResponse, error) {
    log.Printf("Echo called with message: %s", req.Message)
    
    return &pb.EchoResponse{
        Message:   req.Message,
        Timestamp: time.Now().Unix(),
    }, nil
}

func (s *exampleService) GetGreeting(ctx context.Context, req *pb.GreetingRequest) (*pb.GreetingResponse, error) {
    log.Printf("GetGreeting called for: %s", req.Name)
    
    return &pb.GreetingResponse{
        Greeting: fmt.Sprintf("Hello, %s!", req.Name),
    }, nil
}

func main() {
    // Connect to NATS
    nc, err := nats.Connect(nats.DefaultURL)
    if err != nil {
        log.Fatal(err)
    }
    defer nc.Close()

    log.Println("Connected to NATS")

    // Register service
    svc, err := pb.RegisterExampleServiceHandlers(nc, &exampleService{})
    if err != nil {
        log.Fatal(err)
    }
    defer svc.Stop()

    info := svc.Info()
    log.Printf("ExampleService registered and running")
    log.Printf("Service ID: %s", info.ID)
    log.Printf("Service name: %s", info.Name)
    log.Printf("Service version: %s", info.Version)

    // Wait for interrupt signal
    sigCh := make(chan os.Signal, 1)
    signal.Notify(sigCh, os.Interrupt, syscall.SIGTERM)
    <-sigCh

    log.Println("Shutting down...")
}
```

### Server with Interceptors

```go
// Logging interceptor
func loggingInterceptor(next pb.ExampleServiceHandler) pb.ExampleServiceHandler {
    return pb.ExampleServiceHandler{
        Echo: func(ctx context.Context, req *pb.EchoRequest) (*pb.EchoResponse, error) {
            start := time.Now()
            log.Printf("[Request] Echo: %+v", req)
            
            resp, err := next.Echo(ctx, req)
            
            log.Printf("[Response] Echo took %v, error: %v", time.Since(start), err)
            return resp, err
        },
        GetGreeting: func(ctx context.Context, req *pb.GreetingRequest) (*pb.GreetingResponse, error) {
            start := time.Now()
            log.Printf("[Request] GetGreeting: %+v", req)
            
            resp, err := next.GetGreeting(ctx, req)
            
            log.Printf("[Response] GetGreeting took %v, error: %v", time.Since(start), err)
            return resp, err
        },
    }
}

func main() {
    nc, _ := nats.Connect(nats.DefaultURL)
    defer nc.Close()

    // Create handler with interceptor
    handler := loggingInterceptor(pb.ExampleServiceHandler{
        Echo:        (&exampleService{}).Echo,
        GetGreeting: (&exampleService{}).GetGreeting,
    })

    svc, _ := pb.RegisterExampleServiceHandlers(nc, &handler)
    defer svc.Stop()

    // ... rest of server code
}
```

## Client Usage

### Basic Client

```go
package main

import (
    "context"
    "fmt"
    "log"
    "time"

    "github.com/nats-io/nats.go"
    pb "example/gen/example/v1"
)

func main() {
    // Connect to NATS
    nc, err := nats.Connect(nats.DefaultURL)
    if err != nil {
        log.Fatal(err)
    }
    defer nc.Close()

    log.Println("Connected to NATS")

    // Create client
    client := pb.NewExampleServiceNatsClient(nc)
    log.Println("ExampleService client created")

    // Make requests
    ctx := context.Background()

    // Echo
    echoResp, err := client.Echo(ctx, &pb.EchoRequest{
        Message: "Hello from Go!",
    })
    if err != nil {
        log.Fatalf("Echo error: %v", err)
    }
    fmt.Printf("Echo response: %s (timestamp: %d)\n", echoResp.Message, echoResp.Timestamp)

    // GetGreeting
    greetingResp, err := client.GetGreeting(ctx, &pb.GreetingRequest{
        Name: "Go Developer",
    })
    if err != nil {
        log.Fatalf("GetGreeting error: %v", err)
    }
    fmt.Printf("Greeting: %s\n", greetingResp.Greeting)
}
```

### Client with Options

```go
// Create client with custom timeout
client := pb.NewExampleServiceNatsClient(nc, pb.WithRequestTimeout(5*time.Second))

// Use context with timeout
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()

resp, err := client.Echo(ctx, &pb.EchoRequest{Message: "test"})
```

## Advanced Features

### Interceptors

Interceptors allow you to add middleware functionality to your clients and servers.

#### Client Interceptor

```go
// Auth interceptor adds authentication token
func authInterceptor(next pb.ExampleServiceInvoker) pb.ExampleServiceInvoker {
    return func(ctx context.Context, req any, headers map[string]string, method string) (any, map[string]string, error) {
        // Add auth token to headers
        headers["Authorization"] = "Bearer " + getAuthToken()
        
        // Call next interceptor or actual RPC
        return next(ctx, req, headers, method)
    }
}

// Create client with interceptor
client := pb.NewExampleServiceNatsClient(nc,
    pb.WithInterceptor(authInterceptor),
)
```

#### Multiple Interceptors

```go
client := pb.NewExampleServiceNatsClient(nc,
    pb.WithInterceptor(loggingInterceptor),
    pb.WithInterceptor(authInterceptor),
    pb.WithInterceptor(tracingInterceptor),
)
```

### Headers

Headers allow bidirectional metadata passing between client and server.

#### Client Side - Sending Headers

```go
// Add custom headers to request
headers := map[string]string{
    "X-Request-ID": "abc-123",
    "X-User-ID":    "user-456",
}

resp, respHeaders, err := client.EchoWithHeaders(ctx, &pb.EchoRequest{
    Message: "test",
}, headers)

// Access response headers
fmt.Printf("Response headers: %+v\n", respHeaders)
```

#### Server Side - Reading and Setting Headers

```go
func (s *exampleService) Echo(ctx context.Context, req *pb.EchoRequest) (*pb.EchoResponse, error) {
    // Read request headers from context
    reqHeaders := pb.GetRequestHeaders(ctx)
    requestID := reqHeaders["X-Request-ID"]
    
    log.Printf("Request ID: %s", requestID)
    
    // Set response headers
    respHeaders := map[string]string{
        "X-Response-ID": generateResponseID(),
        "X-Server-Time": time.Now().Format(time.RFC3339),
    }
    pb.SetResponseHeaders(ctx, respHeaders)
    
    return &pb.EchoResponse{Message: req.Message}, nil
}
```

### Error Handling

The generated code includes custom error types for better error handling.

#### Server Side - Returning Errors

```go
func (s *exampleService) GetGreeting(ctx context.Context, req *pb.GreetingRequest) (*pb.GreetingResponse, error) {
    if req.Name == "" {
        return nil, pb.NewExampleServiceError(
            pb.ERROR_CODE_INVALID_ARGUMENT,
            "GetGreeting",
            "name cannot be empty",
        )
    }
    
    // Business logic
    return &pb.GreetingResponse{
        Greeting: fmt.Sprintf("Hello, %s!", req.Name),
    }, nil
}
```

#### Client Side - Handling Errors

```go
resp, err := client.GetGreeting(ctx, &pb.GreetingRequest{Name: ""})
if err != nil {
    // Check if it's a service error
    if svcErr, ok := err.(*pb.ExampleServiceError); ok {
        switch svcErr.Code {
        case pb.ERROR_CODE_INVALID_ARGUMENT:
            log.Printf("Invalid argument: %s", svcErr.Message)
        case pb.ERROR_CODE_NOT_FOUND:
            log.Printf("Not found: %s", svcErr.Message)
        case pb.ERROR_CODE_UNAVAILABLE:
            log.Printf("Service unavailable: %s", svcErr.Message)
        default:
            log.Printf("Error [%s]: %s", svcErr.Code, svcErr.Message)
        }
        return
    }
    
    // Handle other errors
    log.Fatalf("Unexpected error: %v", err)
}
```

### Timeouts

Multiple levels of timeout configuration:

#### Service-Level Timeout (Proto)

```protobuf
service ExampleService {
  option (natsmicro.service) = {
    timeout: 10  // Default 10 seconds for all endpoints
  };
  
  rpc Echo(EchoRequest) returns (EchoResponse);
}
```

#### Endpoint-Level Timeout (Proto)

```protobuf
rpc GetGreeting(GreetingRequest) returns (GreetingResponse) {
  option (natsmicro.endpoint) = {
    timeout: 2  // Override service timeout for this endpoint
  };
}
```

#### Client-Level Timeout (Runtime)

```go
// Set default timeout for all requests from this client
client := pb.NewExampleServiceNatsClient(nc, 
    pb.WithRequestTimeout(5*time.Second),
)
```

#### Request-Level Timeout (Runtime)

```go
// Use context with deadline for specific request
ctx, cancel := context.WithTimeout(context.Background(), 1*time.Second)
defer cancel()

resp, err := client.Echo(ctx, req)
if err == context.DeadlineExceeded {
    log.Println("Request timed out")
}
```

### Metadata

Add discoverable metadata to services and endpoints.

```protobuf
service ExampleService {
  option (natsmicro.service) = {
    metadata: [
      {key: "team", value: "backend"},
      {key: "environment", value: "production"}
    ]
  };
  
  rpc Echo(EchoRequest) returns (EchoResponse) {
    option (natsmicro.endpoint) = {
      metadata: [
        {key: "rate_limit", value: "100/min"},
        {key: "cacheable", value: "false"}
      ]
    };
  }
}
```

Access metadata at runtime:

```go
info := svc.Info()
fmt.Printf("Service metadata: %+v\n", info.Metadata)

// Endpoint metadata is available via service stats
stats := svc.Stats()
for _, endpoint := range stats.Endpoints {
    fmt.Printf("Endpoint %s metadata: %+v\n", endpoint.Name, endpoint.Metadata)
}
```

### JSON Encoding

Use JSON encoding instead of Protobuf for message serialization:

```protobuf
service ExampleService {
  option (natsmicro.service) = {
    use_json: true  // Use JSON encoding for all messages
  };
  
  rpc Echo(EchoRequest) returns (EchoResponse);
}
```

Benefits:
- Human-readable payloads
- Better debugging experience
- Easier integration with non-protobuf systems

Trade-offs:
- Larger message sizes
- Slower serialization
- Loss of protobuf schema validation

## Generated Code Structure

The plugin generates three types of files per service:

### 1. `service.pb.go` (Standard Protobuf)

Generated by `protoc-gen-go`, contains:
- Message type definitions
- Protobuf marshal/unmarshal methods
- Field accessors

### 2. `service_nats.pb.go` (NATS Client/Server)

Generated by `protoc-gen-nats-micro`, contains:
- Client implementation (`NewExampleServiceNatsClient`)
- Server registration (`RegisterExampleServiceHandlers`)
- Handler interface
- Client options (timeout, interceptors)

### 3. `shared_nats.pb.go` (Shared Types)

Generated once per package, contains:
- Error types (`ExampleServiceError`)
- Error codes constants
- Header utilities
- Common interceptor types

## Best Practices

### 1. Use Context Properly

```go
// Always pass context from caller
func (s *exampleService) Echo(ctx context.Context, req *pb.EchoRequest) (*pb.EchoResponse, error) {
    // Check for cancellation
    select {
    case <-ctx.Done():
        return nil, ctx.Err()
    default:
    }
    
    // Pass context to downstream calls
    result, err := s.database.QueryContext(ctx, "SELECT ...")
    if err != nil {
        return nil, err
    }
    
    return &pb.EchoResponse{Message: result}, nil
}
```

### 2. Graceful Shutdown

```go
func main() {
    nc, _ := nats.Connect(nats.DefaultURL)
    defer nc.Close()

    svc, _ := pb.RegisterExampleServiceHandlers(nc, &exampleService{})
    
    // Wait for shutdown signal
    sigCh := make(chan os.Signal, 1)
    signal.Notify(sigCh, os.Interrupt, syscall.SIGTERM)
    <-sigCh

    log.Println("Shutting down gracefully...")
    
    // Stop accepting new requests
    svc.Stop()
    
    // Wait for in-flight requests to complete
    time.Sleep(5 * time.Second)
    
    log.Println("Shutdown complete")
}
```

### 3. Error Handling

```go
// Always wrap errors with context
func (s *exampleService) GetGreeting(ctx context.Context, req *pb.GreetingRequest) (*pb.GreetingResponse, error) {
    if req.Name == "" {
        return nil, pb.NewExampleServiceError(
            pb.ERROR_CODE_INVALID_ARGUMENT,
            "GetGreeting",
            "name is required",
        )
    }
    
    user, err := s.userService.GetUser(ctx, req.Name)
    if err != nil {
        // Wrap internal errors
        return nil, pb.NewExampleServiceError(
            pb.ERROR_CODE_INTERNAL,
            "GetGreeting",
            fmt.Sprintf("failed to get user: %v", err),
        )
    }
    
    return &pb.GreetingResponse{Greeting: user.Greeting}, nil
}
```

### 4. Use Interceptors for Cross-Cutting Concerns

```go
// Logging, auth, tracing, metrics should be interceptors
func main() {
    nc, _ := nats.Connect(nats.DefaultURL)
    
    client := pb.NewExampleServiceNatsClient(nc,
        pb.WithInterceptor(loggingInterceptor),
        pb.WithInterceptor(authInterceptor),
        pb.WithInterceptor(metricsInterceptor),
    )
    
    // Business logic remains clean
    resp, _ := client.Echo(context.Background(), &pb.EchoRequest{Message: "test"})
}
```

### 5. Connection Management

```go
// Reuse connections
var globalNC *nats.Conn

func init() {
    var err error
    globalNC, err = nats.Connect(nats.DefaultURL,
        nats.MaxReconnects(-1),  // Infinite reconnects
        nats.ReconnectWait(2*time.Second),
        nats.DisconnectErrHandler(func(nc *nats.Conn, err error) {
            log.Printf("Disconnected: %v", err)
        }),
        nats.ReconnectHandler(func(nc *nats.Conn) {
            log.Printf("Reconnected to %s", nc.ConnectedUrl())
        }),
    )
    if err != nil {
        log.Fatal(err)
    }
}

func main() {
    defer globalNC.Close()
    
    client := pb.NewExampleServiceNatsClient(globalNC)
    // Use client...
}
```

## Testing

### Unit Testing Service Handlers

```go
func TestEcho(t *testing.T) {
    svc := &exampleService{}
    ctx := context.Background()
    
    req := &pb.EchoRequest{Message: "test"}
    resp, err := svc.Echo(ctx, req)
    
    if err != nil {
        t.Fatalf("Echo failed: %v", err)
    }
    
    if resp.Message != "test" {
        t.Errorf("Expected 'test', got '%s'", resp.Message)
    }
}
```

### Integration Testing with NATS

```go
func TestServiceIntegration(t *testing.T) {
    // Start test NATS server
    opts := &server.Options{Port: -1} // Random port
    ns := server.NewServer(opts)
    if err := server.Run(ns); err != nil {
        t.Fatal(err)
    }
    defer ns.Shutdown()

    // Connect client
    nc, err := nats.Connect(ns.ClientURL())
    if err != nil {
        t.Fatal(err)
    }
    defer nc.Close()

    // Start service
    svc, err := pb.RegisterExampleServiceHandlers(nc, &exampleService{})
    if err != nil {
        t.Fatal(err)
    }
    defer svc.Stop()

    // Create client
    client := pb.NewExampleServiceNatsClient(nc)

    // Test
    resp, err := client.Echo(context.Background(), &pb.EchoRequest{Message: "test"})
    if err != nil {
        t.Fatalf("Echo failed: %v", err)
    }
    
    if resp.Message != "test" {
        t.Errorf("Expected 'test', got '%s'", resp.Message)
    }
}
```

## Common Issues

### 1. "No responders available"

**Cause**: Server not running or wrong subject prefix

**Solution**:
```go
// Ensure server is running
svc, err := pb.RegisterExampleServiceHandlers(nc, &exampleService{})
if err != nil {
    log.Fatal(err)
}
log.Println("Service registered successfully")

// Check service info
info := svc.Info()
log.Printf("Service listening on: %s.*", info.Name)
```

### 2. Import Cycle Errors

**Cause**: Circular dependencies between proto files

**Solution**: Restructure proto files or use buf to manage dependencies properly

### 3. Context Deadline Exceeded

**Cause**: Request timeout too short or server too slow

**Solution**:
```go
// Increase timeout
client := pb.NewExampleServiceNatsClient(nc,
    pb.WithRequestTimeout(30*time.Second),
)

// Or use per-request timeout
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
resp, err := client.Echo(ctx, req)
```

### 4. Connection Issues

**Cause**: NATS server not running or wrong URL

**Solution**:
```go
// Test NATS connection
nc, err := nats.Connect(
    nats.DefaultURL,
    nats.Timeout(5*time.Second),
    nats.ErrorHandler(func(nc *nats.Conn, sub *nats.Subscription, err error) {
        log.Printf("NATS error: %v", err)
    }),
)
if err != nil {
    log.Fatalf("Failed to connect to NATS: %v", err)
}

// Check connection status
if nc.IsConnected() {
    log.Println("Connected to NATS successfully")
}
```

## Next Steps

- Check out the [API Reference](API-Reference) for all proto options
- See the [examples directory](https://github.com/Toyz/protoc-gen-nats-micro/tree/main/examples) for complete working code
- Read about [Interceptors](#interceptors) for middleware patterns
- Learn about [Headers](#headers) for request/response metadata

---

For more information, visit the [main repository](https://github.com/Toyz/protoc-gen-nats-micro) or check out the other language guides:
- [TypeScript Guide](TypeScript-Guide)
- [Python Guide](Python-Guide)
