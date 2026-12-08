---
slug: http-clients
title: "HTTP clients and httptest"
topic: http-services
kind: task
summary: "Make safe outbound HTTP calls with a configured http.Client and context, close bodies, and test against httptest.NewServer."
goal: "Configure reusable http.Client timeouts, attach request contexts, close response bodies safely, and test clients with httptest.NewServer."
requires: [http-middleware-and-server]
aliases: []
api: ["http.Client", "http.NewRequestWithContext", "httptest.NewServer"]
tags: [http, client, httptest, net-http]
related: [http-middleware-and-server, memory-and-gc]
---
## Why you need it

> **Key idea:** Never use `http.Get` in production—build a **reusable `http.Client` with a timeout**, attach **`ctx`** with `http.NewRequestWithContext`, and always **`defer resp.Body.Close()`**.

Corner Café's backend checks a supplier's stock API over HTTP. Calling bare `http.Get(url)` uses `http.DefaultClient`, which has **no timeout** and can hang goroutines forever if a remote supplier stalls.

Standard `net/http` + `net/http/httptest` lets you configure a resilient client and test it end-to-end against a real local test server.

## Safe `http.Client` requests and `httptest.NewServer`

> **You might think:** Creating a brand-new `&http.Client{Timeout: 5 * time.Second}` inside every request function is good isolation.
>
> **Actually:** Each `http.Client` owns its own connection pool (`Transport`). Reuse **one** configured `*http.Client` across requests so Go reuses TCP/TLS connections cleanly instead of leaking idle sockets.

```go
// server_test.go
package httpdemo
import (
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)
func TestClientAgainstServer(t *testing.T) {
	srv := httptest.NewServer(WithHeader(NewMux()))
	defer srv.Close()
	req, _ := http.NewRequestWithContext(t.Context(), "GET", srv.URL+"/drinks/espresso", nil)
	resp, err := srv.Client().Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	body, _ := io.ReadAll(resp.Body)
	if !strings.Contains(string(body), `"id":"espresso"`) {
		t.Fatalf("unexpected body: %s", body)
	}
}
```

Run `go test -v .`:

```text
=== RUN   TestClientAgainstServer
--- PASS: TestClientAgainstServer (0.00s)
PASS
ok  	cornercafe/httpdemo	0.020s
```

Notice `httptest.NewServer` binds an ephemeral port on `127.0.0.1` for fast, real HTTP round-trips in unit tests, and `defer srv.Close()` tears it down cleanly.

| Habit | Why it matters |
|---|---|
| `client := &http.Client{Timeout: 5 * time.Second}` | Bounds total request duration; reuse one client across calls |
| `http.NewRequestWithContext(ctx, method, url, body)` | Propagates caller cancellation and deadlines |
| `defer resp.Body.Close()` after `if err != nil` | Frees underlying TCP connections back to the pool |
| Check `resp.StatusCode` explicitly | HTTP `404` or `500` responses return `err == nil`! |

## Try it

**Step 1.** Add `TestClientAgainstServer` to `server_test.go` in `httpdemo` and run `go vet .` and `go test -v .`.

**Step 2.** Assert `resp.StatusCode == http.StatusOK` and `resp.Header.Get("X-Cafe") == "Corner"` inside the test.

**Step 3.** Send a `"POST"` request to `srv.URL + "/drinks/espresso"` and assert `resp.StatusCode == http.StatusMethodNotAllowed`.

## Common mistakes

- **Using `http.Get(url)` in production services.** `http.DefaultClient` has `Timeout == 0` (no timeout) and ignores your `context.Context`.
- **Assuming `err == nil` means the HTTP status was `200 OK`.** `client.Do` only returns an `err` on network or transport failure; a `404` or `503` response has `err == nil`, so always inspect `resp.StatusCode`.
- **Forgetting `defer resp.Body.Close()`.** Unclosed bodies leak connections and exhaust sockets (`http.Client` cannot reuse a connection until the body is read and closed).

## Recap

- Build and reuse a configured `&http.Client{Timeout: ...}` instead of `http.Get`.
- Create requests with `http.NewRequestWithContext` so cancellation propagates cleanly.
- Check `if err != nil`, `defer resp.Body.Close()`, and verify `resp.StatusCode`.
- Test HTTP clients reliably offline with `httptest.NewServer`.

**You have finished Chapter 17.** Next, Chapter 18 examines Go's memory model, stack vs heap placement, the garbage collector, `pprof` profiling, and `reflect`.
