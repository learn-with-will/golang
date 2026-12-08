---
slug: http-handlers-and-routing
title: "HTTP handlers and ServeMux routing"
topic: http-services
kind: task
summary: "Build JSON HTTP endpoints with net/http, route method-and-path patterns with Go 1.22+ ServeMux, and test with httptest."
goal: "Implement net/http handlers, route HTTP methods and path parameters on ServeMux, and test routes with httptest.NewRecorder."
requires: [context-timeouts-and-values]
aliases: []
api: ["http.ServeMux", "r.PathValue", "httptest.NewRecorder"]
tags: [http, net-http, routing, servemux]
related: [context-timeouts-and-values, http-middleware-and-server]
---
## Why you need it

> **Key idea:** Go's standard **`net/http`** includes production routing (**Go 1.22+** method & `{id}` path patterns) and JSON encoding—no framework required.

Corner Café's mobile ordering app requests `GET /drinks/oat-latte` and expects clean JSON responses with proper `Content-Type` headers and status codes.

Since Go 1.22, `http.ServeMux` matches HTTP methods (`GET`, `POST`) and extracts named path parameters (`r.PathValue("id")`) natively.

> **http.Handler:** Go's standard HTTP interface (`ServeHTTP(w http.ResponseWriter, r *http.Request)`) implemented by routers, endpoints, and request wrappers.

> **ServeMux:** `net/http`'s built-in HTTP request multiplexer that dispatches incoming requests to matching handlers by method and path.

## Routing with `http.ServeMux` and testing handlers

Register routes like `"GET /drinks/{id}"`, set headers **before** calling `w.WriteHeader` or writing the body, and test handlers directly in memory with `httptest.NewRecorder`:

```go
// server.go
package httpdemo

import (
	"encoding/json"
	"net/http"
)

type Drink struct {
	ID         string `json:"id"`
	PriceCents int    `json:"priceCents"`
}

func NewMux() *http.ServeMux {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /drinks/{id}", func(w http.ResponseWriter, r *http.Request) {
		id := r.PathValue("id")
		w.Header().Set("Content-Type", "application/json")
		_ = json.NewEncoder(w).Encode(Drink{ID: id, PriceCents: 475})
	})
	return mux
}
```

```go
// server_test.go
package httpdemo

import (
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestGetDrink(t *testing.T) {
	req := httptest.NewRequest("GET", "/drinks/oat-latte", nil)
	rec := httptest.NewRecorder()
	NewMux().ServeHTTP(rec, req)
	if rec.Code != http.StatusOK || !strings.Contains(rec.Body.String(), `"id":"oat-latte"`) {
		t.Fatalf("code=%d body=%s", rec.Code, rec.Body.String())
	}
}
```

Run `go test -v .`:

```text
=== RUN   TestGetDrink
--- PASS: TestGetDrink (0.00s)
PASS
ok  	cornercafe/httpdemo	0.020s
```

> **You might think:** Calling `w.WriteHeader(http.StatusCreated)` and then `w.Header().Set("Content-Type", "application/json")` still includes the header.
>
> **Actually:** `w.WriteHeader` (or the first `w.Write`) sends headers immediately! Always set all response headers **before** calling `WriteHeader` or writing body bytes.

## Try it

**Step 1.** Create an `httpdemo` module, save `server.go` and `server_test.go` above, and run `go vet .` and `go test -v .`.

**Step 2.** Send a `"POST /drinks/oat-latte"` request in `TestGetDrink` and verify `rec.Code` returns `405` (`http.StatusMethodNotAllowed`).

**Step 3.** Add a `"POST /orders"` route that returns `http.StatusCreated` (`201`).

## Common mistakes

- **Using `http.HandleFunc` on the global `http.DefaultServeMux`.** Third-party packages with `init()` functions can register routes on `DefaultServeMux`. Always build a dedicated `mux := http.NewServeMux()`.
- **Setting `w.Header().Set(...)` after `w.WriteHeader` or `json.NewEncoder(w).Encode(...)`.** Headers written afterward are silently ignored.
- **Forgetting `return` after sending an error response (`http.Error(w, "bad", 400)`).** `http.Error` writes the status and body but does **not** exit your handler function—add `return` right after it.

## Recap

- Build a dedicated `mux := http.NewServeMux()` rather than using the global `DefaultServeMux`.
- Use Go 1.22+ patterns (`"GET /drinks/{id}"`) and `r.PathValue("id")` to route cleanly.
- Always set `w.Header()` entries before calling `w.WriteHeader` or writing the body, and `return` after `http.Error`.
- Test handlers directly without network sockets using `httptest.NewRequest` and `httptest.NewRecorder`.

**You can now build and test `net/http` routes.** Next, lesson 17.2 wraps handlers with shared request logic and configures safe `http.Server` timeouts.
