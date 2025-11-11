# Interceptors

Interceptors provide middleware capabilities for cross-cutting concerns like logging, authentication, metrics, and distributed tracing.

## Overview

Interceptors wrap RPC calls and allow you to:
- Log requests and responses
- Measure execution time
- Authenticate requests
- Add distributed tracing
- Transform errors
- Retry failed requests
- Rate limit operations

Both **server-side** and **client-side** interceptors are supported.

## Server Interceptors

### Basic Example

```go
func loggingInterceptor(
    ctx context.Context,
    req interface{},
    info *productv1.UnaryServerInfo,
    handler productv1.UnaryHandler,
) (interface{}, error) {
    start := time.Now()
    
    log.Printf("[%s] Request received", info.Method)
    
    // Call the actual handler
    resp, err := handler(ctx, req)
    
    duration := time.Since(start)
    log.Printf("[%s] Completed in %v (err: %v)", info.Method, duration, err)
    
    return resp, err
}

// Register with interceptor
productv1.RegisterProductServiceHandlers(nc, impl,
    productv1.WithServerInterceptor(loggingInterceptor),
)
```

### Authentication Interceptor

```go
func authInterceptor(
    ctx context.Context,
    req interface{},
    info *productv1.UnaryServerInfo,
    handler productv1.UnaryHandler,
) (interface{}, error) {
    // Read auth token from headers
    headers := productv1.IncomingHeaders(ctx)
    if headers == nil {
        return nil, productv1.NewProductServiceUnauthenticatedError(
            info.Method,
            "missing headers",
        )
    }
    
    token := headers.Get("Authorization")
    if token == "" {
        return nil, productv1.NewProductServiceUnauthenticatedError(
            info.Method,
            "missing authorization token",
        )
    }
    
    // Validate token
    user, err := validateToken(token)
    if err != nil {
        return nil, productv1.NewProductServiceUnauthenticatedError(
            info.Method,
            "invalid token",
        )
    }
    
    // Add user to context for handlers to use
    ctx = context.WithValue(ctx, "user", user)
    
    return handler(ctx, req)
}
```

### Metrics Interceptor

```go
func metricsInterceptor(
    ctx context.Context,
    req interface{},
    info *productv1.UnaryServerInfo,
    handler productv1.UnaryHandler,
) (interface{}, error) {
    start := time.Now()
    
    resp, err := handler(ctx, req)
    
    duration := time.Since(start)
    
    // Record metrics
    methodDuration.WithLabelValues(info.Method).Observe(duration.Seconds())
    
    if err != nil {
        methodErrors.WithLabelValues(info.Method, getErrorCode(err)).Inc()
    } else {
        methodSuccess.WithLabelValues(info.Method).Inc()
    }
    
    return resp, err
}
```

### Recovery Interceptor

```go
func recoveryInterceptor(
    ctx context.Context,
    req interface{},
    info *productv1.UnaryServerInfo,
    handler productv1.UnaryHandler,
) (resp interface{}, err error) {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("[%s] PANIC: %v\n%s", info.Method, r, debug.Stack())
            err = productv1.NewProductServiceInternalError(
                info.Method,
                "internal server error",
            )
        }
    }()
    
    return handler(ctx, req)
}
```

### Chaining Multiple Interceptors

```go
productv1.RegisterProductServiceHandlers(nc, impl,
    productv1.WithServerInterceptor(recoveryInterceptor),
    productv1.WithServerInterceptor(metricsInterceptor),
    productv1.WithServerInterceptor(authInterceptor),
    productv1.WithServerInterceptor(loggingInterceptor),
)
```

**Execution order**: recovery → metrics → auth → logging → handler

The first interceptor wraps all others, so put recovery first and logging last for correct behavior.

## Client Interceptors

### Basic Example

```go
func clientLoggingInterceptor(
    ctx context.Context,
    method string,
    req, reply interface{},
    invoker productv1.UnaryInvoker,
) error {
    start := time.Now()
    
    log.Printf("[Client] Calling %s", method)
    
    err := invoker(ctx, method, req, reply)
    
    duration := time.Since(start)
    log.Printf("[Client] %s completed in %v (err: %v)", method, duration, err)
    
    return err
}

client := productv1.NewProductServiceNatsClient(nc,
    productv1.WithClientInterceptor(clientLoggingInterceptor),
)
```

### Retry Interceptor

```go
func retryInterceptor(
    ctx context.Context,
    method string,
    req, reply interface{},
    invoker productv1.UnaryInvoker,
) error {
    maxRetries := 3
    backoff := 100 * time.Millisecond
    
    var err error
    for i := 0; i < maxRetries; i++ {
        err = invoker(ctx, method, req, reply)
        
        if err == nil {
            return nil
        }
        
        // Don't retry client errors
        if productv1.IsProductServiceInvalidArgument(err) ||
           productv1.IsProductServiceNotFound(err) {
            return err
        }
        
        // Exponential backoff
        if i < maxRetries-1 {
            time.Sleep(backoff)
            backoff *= 2
        }
    }
    
    return err
}
```

### Distributed Tracing Interceptor

```go
func tracingInterceptor(
    ctx context.Context,
    method string,
    req, reply interface{},
    invoker productv1.UnaryInvoker,
) error {
    // Create or extract trace ID
    traceID := getTraceID(ctx)
    if traceID == "" {
        traceID = generateTraceID()
    }
    
    // Add trace headers
    headers := nats.Header{}
    headers.Set("X-Trace-Id", traceID)
    headers.Set("X-Span-Id", generateSpanID())
    headers.Set("X-Parent-Span-Id", getSpanID(ctx))
    ctx = productv1.WithOutgoingHeaders(ctx, headers)
    
    // Create span
    span := tracer.StartSpan(method)
    defer span.Finish()
    
    err := invoker(ctx, method, req, reply)
    
    if err != nil {
        span.SetTag("error", true)
        span.SetTag("error.message", err.Error())
    }
    
    // Read response headers for trace context
    if respHeaders := productv1.ResponseHeaders(ctx); respHeaders != nil {
        if serverSpan := respHeaders.Get("X-Server-Span-Id"); serverSpan != "" {
            span.SetTag("server.span.id", serverSpan)
        }
    }
    
    return err
}
```

## Headers in Interceptors

Interceptors can read and set headers for request/response communication.

### Server-Side Headers

```go
func serverHeaderInterceptor(
    ctx context.Context,
    req interface{},
    info *productv1.UnaryServerInfo,
    handler productv1.UnaryHandler,
) (interface{}, error) {
    // Read request headers
    if headers := productv1.IncomingHeaders(ctx); headers != nil {
        traceID := headers.Get("X-Trace-Id")
        log.Printf("Trace-ID: %s", traceID)
    }
    
    // Set response headers
    responseHeaders := nats.Header{}
    responseHeaders.Set("X-Server-Version", "1.0.0")
    responseHeaders.Set("X-Request-Id", generateRequestID())
    productv1.SetResponseHeaders(ctx, responseHeaders)
    
    return handler(ctx, req)
}
```

### Client-Side Headers

```go
func clientHeaderInterceptor(
    ctx context.Context,
    method string,
    req, reply interface{},
    invoker productv1.UnaryInvoker,
) error {
    // Set request headers
    headers := nats.Header{}
    headers.Set("X-Client-Version", "1.0.0")
    headers.Set("X-Request-Id", generateRequestID())
    ctx = productv1.WithOutgoingHeaders(ctx, headers)
    
    err := invoker(ctx, method, req, reply)
    
    // Read response headers
    if respHeaders := productv1.ResponseHeaders(ctx); respHeaders != nil {
        serverVersion := respHeaders.Get("X-Server-Version")
        log.Printf("Server version: %s", serverVersion)
    }
    
    return err
}
```

## Best Practices

1. **Order matters**: Place recovery first, logging last
2. **Don't modify request/response**: Clone if you need to modify
3. **Handle context cancellation**: Check `ctx.Done()` in long operations
4. **Set timeouts**: Don't let interceptors hang indefinitely
5. **Be efficient**: Interceptors run on every call
6. **Use headers for metadata**: Don't pollute context with too many values
7. **Test interceptors**: Easy to test in isolation
8. **Document behavior**: Especially for auth/security interceptors

## TypeScript Interceptors

TypeScript has similar support. See [TypeScript-Guide#interceptors](TypeScript-Guide#interceptors).

## See Also

- [API Reference - Interceptors](API-Reference#interceptors)
- [Headers Documentation](Headers)
- [Error Handling](Error-Handling)
