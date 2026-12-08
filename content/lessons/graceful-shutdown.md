---
slug: graceful-shutdown
title: "Graceful shutdown and OS signals"
topic: shipping-and-production
kind: task
summary: "Catch SIGINT and SIGTERM cleanly with signal.NotifyContext and drain in-flight HTTP requests with srv.Shutdown."
goal: "Wire signal.NotifyContext to http.Server.Shutdown so active Corner Café requests finish before the process exits."
requires: [config-and-slog]
aliases: []
api: ["signal.NotifyContext", "srv.Shutdown", "http.ErrServerClosed"]
tags: [shutdown, signals, http-server, production]
related: [config-and-slog, debugging-go-programs]
---
## Why you need it

> **Key idea:** Catch OS stop signals with **`signal.NotifyContext`** and call **`srv.Shutdown(shutCtx)`** so in-flight customer orders finish instead of dropping mid-payment.

When you deploy a new version of Corner Café's API or press Ctrl+C, the operating system sends `SIGINT` or `SIGTERM`. If the server exits immediately, active requests fail halfway through.

`os/signal.NotifyContext` pairs naturally with `http.Server.Shutdown` to stop accepting new connections while giving active requests a bounded grace period to finish.

> **Graceful shutdown:** stopping new incoming work upon a termination signal while waiting up to a bounded timeout for in-flight requests to complete cleanly.

## Wiring `signal.NotifyContext` and `srv.Shutdown`

```go
// main.go
package main
import (
	"context"
	"errors"
	"net/http"
	"time"
)
func serveWithGracefulShutdown(ctx context.Context, srv *http.Server) error {
	errCh := make(chan error, 1)
	go func() {
		if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			errCh <- err
		}
		close(errCh)
	}()
	select {
	case err := <-errCh:
		return err
	case <-ctx.Done():
		shutCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		return srv.Shutdown(shutCtx)
	}
}
```

Look closely at the three safeguards inside `serveWithGracefulShutdown`:
1. **`!errors.Is(err, http.ErrServerClosed)`:** `Shutdown` causes `ListenAndServe` to return `http.ErrServerClosed` intentionally—ignore that expected error while still catching real startup errors like `"address already in use"`.
2. **Fresh `context.Background()` for `shutCtx`:** Because `ctx` is already canceled when `<-ctx.Done()` fires, you **must** derive the 5-second shutdown timeout from `context.Background()`, not the canceled `ctx`!
3. **`signal.NotifyContext` in `main`:**

```go
// main.go (continued)
func main() {
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	srv := &http.Server{Addr: ":8080", ReadHeaderTimeout: 5 * time.Second}
	if err := serveWithGracefulShutdown(ctx, srv); err != nil {
		panic(err)
	}
}
```

> **You might think:** Calling `srv.Close()` is identical to `srv.Shutdown(shutCtx)`.
>
> **Actually:** `srv.Close()` severs every active connection **immediately**, aborting in-flight responses. **`srv.Shutdown(shutCtx)`** stops new requests and waits cleanly for active handlers until they finish or `shutCtx` expires.

## Try it

**Step 1.** Combine both blocks into `main.go` inside a new module, run `go vet .`, and start it with `go run .` (test on `:8080` or another free port).

**Step 2.** Press `Ctrl+C` (`SIGINT`) in the terminal and confirm the program exits cleanly with zero panic.

**Step 3.** Write a quick test passing an already-canceled `context.WithCancel` context and a `&http.Server{Addr: "127.0.0.1:0"}` to verify `serveWithGracefulShutdown` returns `nil`.

## Common mistakes

- **Deriving `shutCtx` from the already-canceled `ctx` (`context.WithTimeout(ctx, 5*time.Second)`).** Because `ctx` is already canceled, `shutCtx` expires immediately at 0 ms and `Shutdown` aborts active requests! Derive `shutCtx` from `context.Background()`.
- **Treating `http.ErrServerClosed` as a fatal error.** `ListenAndServe` always returns `http.ErrServerClosed` when `Shutdown` starts; filter it with `!errors.Is(err, http.ErrServerClosed)`.
- **Using an unbuffered `errCh := make(chan error)` for `ListenAndServe`.** If `ctx` cancels first, an unbuffered `errCh <- err` would block forever and leak that goroutine. Always buffer `make(chan error, 1)`.

## Recap

- Use `signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)` and `defer stop()` in `main`.
- Wait on both `ListenAndServe` errors (via a buffered channel) and `<-ctx.Done()` in a `select`.
- Pass a fresh `context.WithTimeout(context.Background(), 5*time.Second)` to `srv.Shutdown`.
- Ignore `http.ErrServerClosed` on intentional shutdown, and prefer `Shutdown` over `Close`.

**You have finished Chapter 19.** Next, Chapter 20 closes the course with a Go debugging guide, `database/sql`, and the Corner Café health checker capstone.
