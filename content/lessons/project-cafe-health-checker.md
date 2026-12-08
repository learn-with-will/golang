---
slug: project-cafe-health-checker
title: "Project: Corner Café health checker CLI"
topic: debugging-and-capstone
kind: build
summary: "Build and test the capstone concurrent URL health checker CLI using worker pools, context timeouts, http.Client, slog, and httptest."
goal: "Combine concurrency, context timeouts, net/http, slog, signal handling, and httptest into a tested production-style CLI."
requires: [database-sql]
aliases: []
tags: [capstone, project, concurrency, http-client, testing]
related: [worker-pools, http-clients, graceful-shutdown]
---
## What you'll build

> **Key idea:** Bring the whole Go course together into one **tested, signal-aware concurrent CLI** that probes Corner Café's supplier and POS endpoints cleanly.

A three-file Go CLI (`checker.go`, `main.go`, `checker_test.go`) in a `health` module that checks a list of URLs concurrently using a bounded worker pool, per-request `context.WithTimeout`, structured `log/slog` logs, OS signal handling, and `httptest.NewServer` integration tests:

```text
=== RUN   TestRunHealthChecks
time=2026-12-08T20:20:44.962+07:00 level=INFO msg="endpoint healthy" url=http://127.0.0.1:58457 status=200
time=2026-12-08T20:20:44.964+07:00 level=INFO msg="endpoint healthy" url=http://127.0.0.1:58457 status=200
time=2026-12-08T20:20:44.964+07:00 level=ERROR msg="endpoint unhealthy" url=http://127.0.0.1:58458 status=503 err=<nil>
--- PASS: TestRunHealthChecks (0.01s)
PASS
ok  	cornercafe/health	0.023s
```

- Bounded worker pool (`wg.Go` + `jobs` + `results`) checks multiple URLs concurrently.
- Each request derives a 2-second timeout via `context.WithTimeout` and closes `resp.Body` immediately.
- `run` returns exit code `0` when all endpoints succeed (`< 400`) and `1` if any fails.

## Steps

**Step 1. Initialize the module and write `checker.go`.** Create a `health` folder and run `go mod init cornercafe/health`. Define `CheckResult` (`URL string`, `StatusCode int`, `Err error`). Implement `checkOne(ctx, client, u)` using `context.WithTimeout(ctx, 2*time.Second)` and `http.NewRequestWithContext`.

**Step 2. Add bounded `CheckAll` concurrency.** In `checker.go`, create buffered `jobs` and `results` channels sized to `len(urls)`, launch `workers` goroutines with `wg.Go`, feed `urls`, `close(jobs)`, `wg.Wait()`, `close(results)`, and collect all `CheckResult` values.

**Step 3. Build the CLI entrypoint in `main.go`.** Use `signal.NotifyContext` in `main()` so `SIGINT`/`SIGTERM` cancels active probes cleanly, create a reusable `&http.Client{Timeout: 3 * time.Second}`, log each result with `slog`, and exit with `os.Exit(run(ctx, client, os.Args[1:]))`.

**Step 4. Write `httptest.NewServer` tests in `checker_test.go`.** Spin up a `200 OK` server and a `503 Service Unavailable` server with `httptest.NewServer`, call `run(t.Context(), ...)`, and assert exit codes `0` and `1`.

## Check your work

1. Run `go vet .` and verify zero warnings.
2. Run `go test -v .` and confirm `TestRunHealthChecks` passes cleanly.
3. Try `go run . https://go.dev` in an online terminal (or start a local server) and verify structured `slog` output and exit code `0`.

## Solution

```go
// checker.go
package main
import (
	"context"
	"net/http"
	"sync"
	"time"
)
type CheckResult struct {
	URL        string
	StatusCode int
	Err        error
}
func checkOne(ctx context.Context, client *http.Client, u string) CheckResult {
	reqCtx, cancel := context.WithTimeout(ctx, 2*time.Second)
	defer cancel()
	req, err := http.NewRequestWithContext(reqCtx, "GET", u, nil)
	if err != nil { return CheckResult{URL: u, Err: err} }
	resp, err := client.Do(req)
	if err != nil { return CheckResult{URL: u, Err: err} }
	resp.Body.Close()
	return CheckResult{URL: u, StatusCode: resp.StatusCode}
}
```

```go
// checker.go (continued)
func CheckAll(ctx context.Context, client *http.Client, urls []string, workers int) []CheckResult {
	jobs := make(chan string, len(urls))
	results := make(chan CheckResult, len(urls))
	var wg sync.WaitGroup
	for range workers {
		wg.Go(func() {
			for u := range jobs { results <- checkOne(ctx, client, u) }
		})
	}
	for _, u := range urls { jobs <- u }
	close(jobs)
	wg.Wait()
	close(results)
	var out []CheckResult
	for r := range results { out = append(out, r) }
	return out
}
```

```go
// main.go
package main
import (
	"context"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)
func run(ctx context.Context, client *http.Client, urls []string) int {
	log := slog.New(slog.NewTextHandler(os.Stdout, nil))
	exitCode := 0
	for _, r := range CheckAll(ctx, client, urls, 3) {
		if r.Err != nil || r.StatusCode >= 400 {
			log.Error("endpoint unhealthy", "url", r.URL, "status", r.StatusCode, "err", r.Err)
			exitCode = 1
			continue
		}
		log.Info("endpoint healthy", "url", r.URL, "status", r.StatusCode)
	}
	return exitCode
}
```

```go
// main.go (continued)
func main() {
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	client := &http.Client{Timeout: 3 * time.Second}
	os.Exit(run(ctx, client, os.Args[1:]))
}
```

```go
// checker_test.go
package main

import (
	"net/http"
	"net/http/httptest"
	"testing"
)

func TestRunHealthChecks(t *testing.T) {
	okSrv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { w.WriteHeader(200) }))
	defer okSrv.Close()
	badSrv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { w.WriteHeader(503) }))
	defer badSrv.Close()
	if code := run(t.Context(), okSrv.Client(), []string{okSrv.URL}); code != 0 {
		t.Fatalf("expected exit 0, got %d", code)
	}
	if code := run(t.Context(), okSrv.Client(), []string{okSrv.URL, badSrv.URL}); code != 1 {
		t.Fatalf("expected exit 1, got %d", code)
	}
}
```

## Recap

- Bounded worker pools keep concurrent HTTP checks fast without spawning unbounded goroutines.
- Per-request `context.WithTimeout` plus a reusable `http.Client` prevents slow endpoints from hanging the CLI.
- `signal.NotifyContext` and `log/slog` make CLI operations clean in scripts and CI pipelines.
- `httptest.NewServer` lets you verify both healthy (`0`) and unhealthy (`1`) exit paths deterministically offline.

**Congratulations—you have completed the Go course!** Use the quizzes and Corner Café projects to revisit any chapter whenever you need a refresher.
