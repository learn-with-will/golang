---
slug: context-timeouts-and-values
title: "Timeouts, causes and context values"
topic: context
kind: task
summary: "Enforce deadlines with WithTimeoutCause, inspect root causes with context.Cause, and pass scoped values safely with unexported keys."
goal: "Set timeouts and cancellation causes with context.WithTimeoutCause and store collision-free request values using unexported key types."
requires: [context]
aliases: []
api: ["context.WithTimeout", "context.Cause", "context.WithValue"]
tags: [context, timeouts, deadlines, production]
related: [context, http-handlers-and-routing]
---
## Why you need it

> **Key idea:** Use **`WithTimeout`** / **`WithTimeoutCause`** to bound slow calls, and **`WithValue`** with an **unexported key type** only for request-scoped metadata.

When Corner Café calls a slow supplier API, `context.WithTimeout` stops waiting after 15 milliseconds—and `WithTimeoutCause` (Go 1.21+) attaches the exact reason (`"machine slow"`) so logs distinguish a slow espresso machine from a client disconnect.

Meanwhile, request IDs or authenticated barista IDs often need to flow across layers without polluting every function signature—when you use unexported keys properly.

## Timeouts, causes, and `WithValue`

```go
// main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

type ctxKey struct{}

func main() {
	base := context.WithValue(context.Background(), ctxKey{}, "barista-7")
	ctx, cancel := context.WithTimeoutCause(base, 15*time.Millisecond, errors.New("machine slow"))
	defer cancel()
	<-ctx.Done()
	fmt.Println("User:", ctx.Value(ctxKey{}))
	fmt.Println("Err:", ctx.Err(), "| Cause:", context.Cause(ctx))
}
```

**Result:**

```text
User: barista-7
Err: context deadline exceeded | Cause: machine slow
```

Look closely at two details:
1. **`ctx.Err()` vs `context.Cause(ctx)`:** `ctx.Err()` returns the standard `context.DeadlineExceeded`, while `context.Cause(ctx)` returns the underlying domain error (`"machine slow"`).
2. **`type ctxKey struct{}`:** Using an unexported zero-sized struct type prevents two packages from ever colliding on the same `string` key `"user"`.

| Helper | Purpose | Rule to remember |
|---|---|---|
| `context.WithTimeout(p, d)` | Cancels after duration `d` | Always `defer cancel()` |
| `context.WithDeadline(p, t)` | Cancels at an exact `time.Time` | Child deadline cannot extend past parent deadline |
| `context.WithTimeoutCause(p, d, err)` | Cancels after `d` with custom `context.Cause` | Helps debug *why* a call timed out |
| `context.WithValue(p, key, val)` | Attaches immutable request-scoped data | Use unexported key types; never pass optional business args |

> **You might think:** `context.WithValue` is a convenient dictionary for passing `db`, `logger`, or `drinkPrice` to helpers.
>
> **Actually:** `WithValue` hides dependencies and drops compile-time type safety. Reserve `WithValue` strictly for **request-scoped data** crossing API boundaries (trace IDs, auth tokens), and pass dependencies as explicit struct fields or parameters.

## Try it

**Step 1.** Save the `ctx2` snippet above into `main.go` and run `go vet .` and `go run .`.

**Step 2.** Wrap `ctx` with a child `context.WithTimeout(ctx, 5*time.Second)` and print `ctx2.Deadline()`—notice the child keeps the parent's tighter 15 ms deadline rather than extending it to 5 seconds!

**Step 3.** Add a typed helper pair `func WithBarista(ctx context.Context, id string) context.Context` and `func BaristaFrom(ctx context.Context) (string, bool)` using `ctxKey{}`.

## Common mistakes

- **Using plain string keys like `context.WithValue(ctx, "user", "maya")`.** Any package also using `"user"` silently overwrites your value (`go vet` warns on non-built-in vs basic string keys). Always define `type ctxKey struct{}`.
- **Expecting a child `WithTimeout(parent, 10*time.Second)` to override a parent's 2-second deadline.** Context deadlines can only tighten, never lengthen.
- **Passing business parameters inside `WithValue`.** Keep domain inputs explicit in function signatures.

## Recap

- Bound I/O operations with `context.WithTimeout` or `context.WithDeadline` and always `defer cancel()`.
- Use `WithTimeoutCause` and `context.Cause(ctx)` to surface clear reasons in logs.
- Use `context.WithValue` sparingly for request-scoped metadata with unexported key types (`type ctxKey struct{}`).

**You have finished Chapter 16.** Next, Chapter 17 builds HTTP services and clients with `net/http` and `httptest`.
