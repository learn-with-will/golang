---
slug: http-middleware-and-server
title: "Middleware and production http.Server"
topic: http-services
kind: task
summary: "Compose HTTP middleware by wrapping http.Handler, and configure an explicit http.Server with safe timeouts."
goal: "Write composable net/http middleware functions and configure production ReadHeaderTimeout, ReadTimeout, WriteTimeout, and IdleTimeout."
requires: [http-handlers-and-routing]
aliases: []
api: ["http.HandlerFunc", "http.Server", "ReadHeaderTimeout"]
tags: [http, middleware, server, timeouts]
related: [http-handlers-and-routing, http-clients]
---
## Why you need it

> **Key idea:** Go HTTP **middleware** is simply a function `func(http.Handler) http.Handler`, and a production server always sets explicit **`http.Server` timeouts**.

Every Corner Café endpoint needs shared headers, request logging, or panic recovery without copy-pasting boilerplate into every handler. Meanwhile, calling bare `http.ListenAndServe(":8080", mux)` leaves your server open with **no timeouts** against slow or stalled clients.

Standard `net/http` solves both cleanly with handler wrapping and `http.Server` configuration.

> **Middleware:** a function accepting an `http.Handler` and returning a wrapped `http.Handler` to run shared logic before and/or after the inner handler.

## Wrapping handlers as middleware

Wrap `next http.Handler` with `http.HandlerFunc(func(w, r) { ... next.ServeHTTP(w, r) })`:

```go
// middleware.go
package httpdemo

import "net/http"

func WithHeader(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("X-Cafe", "Corner")
		next.ServeHTTP(w, r)
	})
}
```

Because `WithHeader(NewMux())` returns an `http.Handler`, you can stack multiple wrappers (`Recover(Log(WithHeader(mux)))`) cleanly without any framework-specific hooks.

## Always configure an explicit `http.Server`

> **You might think:** `http.ListenAndServe(":8080", handler)` sets sensible production timeouts by default.
>
> **Actually:** `http.ListenAndServe` uses an internal `http.Server` with **zero timeouts** (`0` = wait forever). Slowloris or stalled clients can tie up file descriptors indefinitely.

Configure an explicit `&http.Server{...}` struct instead:

```go
// cmd/server/main.go
package main

import (
	"net/http"
	"time"
)

func newServer(handler http.Handler) *http.Server {
	return &http.Server{
		Addr:              ":8080",
		Handler:           handler,
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      15 * time.Second,
		IdleTimeout:       60 * time.Second,
	}
}
```

| `http.Server` field | What it bounds |
|---|---|
| `ReadHeaderTimeout` | Time allowed to read request headers (defends against slow header attacks) |
| `ReadTimeout` | Total time from accept through reading the request body |
| `WriteTimeout` | Time from end of reading request headers to finishing writing the response |
| `IdleTimeout` | How long idle keep-alive connections stay open waiting for the next request |

## Try it

**Step 1.** Add `WithHeader` to `httpdemo` and test `WithHeader(NewMux()).ServeHTTP(rec, req)` with `httptest.NewRecorder`.

**Step 2.** Assert `rec.Header().Get("X-Cafe") == "Corner"` inside `TestGetDrink`.

**Step 3.** Add a logging middleware `WithRequestLog(next http.Handler) http.Handler` that records `start := time.Now()` before `next.ServeHTTP(w, r)` and logs `r.Method`, `r.URL.Path`, and `time.Since(start)`.

## Common mistakes

- **Using `http.ListenAndServe` directly in production services.** Always construct `&http.Server{...}` with `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, and `IdleTimeout`.
- **Forgetting to call `next.ServeHTTP(w, r)` inside middleware.** Omitting `next.ServeHTTP` stops the request silently with an empty `200 OK` response unless you intended to short-circuit with an error.
- **Letting `r.Body` grow without limit.** Wrap `r.Body = http.MaxBytesReader(w, r.Body, 1<<20)` before decoding untrusted JSON payloads.

## Recap

- Write Go middleware as `func(http.Handler) http.Handler` using `http.HandlerFunc`.
- Chain middleware cleanly around your `http.ServeMux`.
- Always configure `&http.Server` with `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, and `IdleTimeout` instead of `http.ListenAndServe`.
- Protect JSON endpoints with `http.MaxBytesReader` to cap incoming request body size.

**You now know how to build safe `net/http` middleware and servers.** Next, lesson 17.3 makes outbound HTTP requests properly using `http.Client` and tests them with `httptest.NewServer`.
