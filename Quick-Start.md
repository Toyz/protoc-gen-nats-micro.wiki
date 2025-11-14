# Quick Start Guide

Get up and running with protoc-gen-nats-micro in minutes.

## Prerequisites

- Go 1.21 or later
- [Buf](https://buf.build/docs/installation) v2
- NATS server (Docker or local)

## Installation

```bash
go install github.com/toyz/protoc-gen-nats-micro/cmd/protoc-gen-nats-micro@latest
```

## Create Your First Service

### 1. Initialize Project

```bash
mkdir my-nats-service
cd my-nats-service
go mod init example.com/my-nats-service
```

### 2. Create Proto File

Create `proto/greeter/v1/service.proto`:

```protobuf
syntax = "proto3";

package greeter.v1;

import "natsmicro/options.proto";

option go_package = "example.com/my-nats-service/gen/greeter/v1";

service GreeterService {
  option (natsmicro.service) = {
    subject_prefix: "greeter.v1"
    name: "greeter_service"
    version: "1.0.0"
    description: "Simple greeting service"
    timeout: {seconds: 30}
  };
  
  rpc SayHello(HelloRequest) returns (HelloResponse) {}
  rpc SayGoodbye(GoodbyeRequest) returns (GoodbyeResponse) {}
}

message HelloRequest {
  string name = 1;
}

message HelloResponse {
  string message = 1;
}

message GoodbyeRequest {
  string name = 1;
}

message GoodbyeResponse {
  string message = 1;
}
```

### 3. Setup Buf

Create `buf.yaml`:

```yaml
version: v2
modules:
  - path: proto
lint:
  use:
    - STANDARD
breaking:
  use:
    - FILE
```

Create `buf.gen.yaml`:

```yaml
version: v2
managed:
  enabled: false
plugins:
  - local: protoc-gen-go
    out: gen
    opt:
      - paths=source_relative
  
  - local: protoc-gen-nats-micro
    out: gen
    opt:
      - module=example.com/my-nats-service/gen
      - language=go
```

**Important**: The `module` parameter is required for `protoc-gen-nats-micro` and must match your Go module path + `/gen`.

### 4. Get Dependencies

Copy the `natsmicro/options.proto` file from the protoc-gen-nats-micro repo into your `proto/nats/` directory, or add it to your buf dependencies.

### 5. Generate Code

```bash
buf generate
```

This creates:
- `gen/greeter/v1/service.pb.go` - Protobuf messages
- `gen/greeter/v1/service_nats.pb.go` - NATS service/client
- `gen/greeter/v1/shared_nats.pb.go` - Shared types

### 6. Implement Service

Create `main.go`:

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/nats-io/nats.go"
	greeterv1 "example.com/my-nats-service/gen/greeter/v1"
)

type greeterService struct{}

func (s *greeterService) SayHello(ctx context.Context, req *greeterv1.HelloRequest) (*greeterv1.HelloResponse, error) {
	return &greeterv1.HelloResponse{
		Message: fmt.Sprintf("Hello, %s!", req.Name),
	}, nil
}

func (s *greeterService) SayGoodbye(ctx context.Context, req *greeterv1.GoodbyeRequest) (*greeterv1.GoodbyeResponse, error) {
	return &greeterv1.GoodbyeResponse{
		Message: fmt.Sprintf("Goodbye, %s!", req.Name),
	}, nil
}

func main() {
	// Connect to NATS
	nc, err := nats.Connect(nats.DefaultURL)
	if err != nil {
		log.Fatal(err)
	}
	defer nc.Close()

	// Register service
	svc, err := greeterv1.RegisterGreeterServiceHandlers(nc, &greeterService{})
	if err != nil {
		log.Fatal(err)
	}
	defer svc.Stop()

	log.Println("Greeter service started on greeter.v1.*")

	// Keep running
	select {}
}
```

### 7. Start NATS Server

```bash
docker run -p 4222:4222 nats
```

Or install locally: https://docs.nats.io/running-a-nats-service/introduction/installation

### 8. Run Service

```bash
go run main.go
```

### 9. Create Client

Create `client/main.go`:

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/nats-io/nats.go"
	greeterv1 "example.com/my-nats-service/gen/greeter/v1"
)

func main() {
	// Connect to NATS
	nc, err := nats.Connect(nats.DefaultURL)
	if err != nil {
		log.Fatal(err)
	}
	defer nc.Close()

	// Create client
	client := greeterv1.NewGreeterServiceNatsClient(nc)

	// Call service
	helloResp, err := client.SayHello(context.Background(), &greeterv1.HelloRequest{
		Name: "World",
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(helloResp.Message)

	goodbyeResp, err := client.SayGoodbye(context.Background(), &greeterv1.GoodbyeRequest{
		Name: "World",
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(goodbyeResp.Message)
}
```

### 10. Test It

```bash
# Terminal 1: Start NATS
docker run -p 4222:4222 nats

# Terminal 2: Start service
go run main.go

# Terminal 3: Run client
go run client/main.go
```

Output:
```
Hello, World!
Goodbye, World!
```

## Next Steps

- **[API Reference](API-Reference)** - Learn about all proto options
- **[TypeScript Guide](TypeScript-Guide)** - Use TypeScript instead of Go
- Add **interceptors** for logging, auth, metrics
- Configure **timeouts** and **metadata**
- Implement **error handling** with type-safe codes
- Add **headers** for distributed tracing

## Common Issues

### "protoc-gen-nats-micro: program not found"

Make sure `$GOPATH/bin` is in your PATH:

```bash
export PATH=$PATH:$(go env GOPATH)/bin
```

### "natsmicro/options.proto: file not found"

Copy `proto/natsmicro/options.proto` from the [protoc-gen-nats-micro repo](https://github.com/Toyz/protoc-gen-nats-micro/tree/main/proto/nats) to your `proto/nats/` directory.

### "nats.io/micro: no required module provides package"

```bash
go get github.com/nats-io/nats.go
```

## Examples

Check out complete examples at: https://github.com/Toyz/protoc-gen-nats-micro/tree/main/examples
