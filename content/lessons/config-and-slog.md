---
slug: config-and-slog
title: "Configuration and structured logging with slog"
topic: shipping-and-production
kind: task
summary: "Load configuration cleanly from flags and environment variables, and emit structured JSON logs with log/slog."
goal: "Parse CLI flags with environment fallbacks and log structured key-value events using log/slog."
requires: [modules-and-distribution]
aliases: []
api: ["flag.String", "os.Getenv", "log/slog"]
tags: [configuration, logging, slog, production]
related: [modules-and-distribution, graceful-shutdown]
---
## Why you need it

> **Key idea:** Combine **`flag`** and **`os.Getenv`** for 12-factor configuration, and use standard **`log/slog`** (Go 1.21+) for searchable JSON or text logs.

When Corner Café's order server runs in staging or production, port `:8080` or debug log levels should come from environment variables or CLI flags—never hardcoded strings. And when diagnosing an outage, structured JSON fields (`"addr":":9090"`, `"drinks":12`) filter far faster than unstructured `fmt.Println` lines.

## Reading flags with environment fallbacks

```go
// main.go
package main

import (
	"flag"
	"log/slog"
	"os"
)

func main() {
	addr := flag.String("addr", envOr("CAFE_ADDR", ":8080"), "listen address")
	flag.Parse()

	log := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))
	log.Info("starting cafe server", "addr", *addr, "drinks", 12)
}

func envOr(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}
```

Run `go run . -addr=:9090`:

```text
{"time":"2026-12-08T20:19:40.2432898+07:00","level":"INFO","msg":"starting cafe server","addr":":9090","drinks":12}
```

Notice the precedence: a hardcoded safe default (`:8080`) is overridden by `CAFE_ADDR`, which in turn can be overridden by `-addr=:9090` on the command line.

## Structured logging with `log/slog`

| Handler | Output style | Best fit |
|---|---|---|
| `slog.NewTextHandler` | `time=... level=INFO msg="..."` | Local terminal reading during development |
| `slog.NewJSONHandler` | `{"time":"...","level":"INFO",...}` | Production log aggregators and dashboards |

> **You might think:** Using `fmt.Sprintf` inside `log.Info(fmt.Sprintf("order %d", id))` is just as good as passing key-value pairs.
>
> **Actually:** Passing `"order", id` (or typed `slog.Int("order", id)`) keeps fields structured for search queries and avoids formatting overhead completely when that log level is disabled!

## Try it

**Step 1.** Save `main.go` above in a `slogdemo` module and run `go run . -addr=:9090`.

**Step 2.** Swap `slog.NewJSONHandler` for `slog.NewTextHandler` temporarily and re-run without `-addr` to see the human-friendly text log with `:8080`.

**Step 3.** Add `log.With("service", "corner-cafe")` and log a second event `log.Warn("low milk stock", slog.Int("liters", 2))`.

## Common mistakes

- **Calling `flag.Parse()` inside `init()` or library packages.** `flag.Parse()` breaks `go test` flags when placed in `init()`. Parse flags only inside `main()`.
- **Logging secrets (API keys, passwords, raw auth headers) in `slog` attributes.** Never pass raw secrets into log calls; redact or omit sensitive fields.
- **Using `log.Fatal` inside library helpers.** `log.Fatal` calls `os.Exit(1)` immediately, skipping all `defer` cleanup functions! Return an `error` up to `main()` instead.

## Recap

- Layer configuration cleanly: CLI `flag` overrides `os.Getenv`, which overrides safe defaults.
- Call `flag.Parse()` only in `main()`, never in `init()`.
- Use `log/slog` with `NewTextHandler` locally and `NewJSONHandler` in production, passing structured key-value pairs.
- Never call `log.Fatal` deep inside handlers or libraries—return errors so `defer` cleanup runs.

**You can now configure and instrument Go services.** Next, lesson 19.3 shuts HTTP servers down gracefully on OS termination signals.
