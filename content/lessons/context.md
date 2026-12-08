---
slug: context
title: "Context cancellation and deadlines"
topic: context
kind: concept
summary: "Propagate cancellation signals across goroutines and API boundaries using Go's context.Context tree."
goal: "Explain how context.Context trees propagate cancellation, choose Background vs TODO, and always defer cancel()."
requires: [project-cafe-order-processor]
aliases: []
api: ["context.Background", "context.WithCancel", "ctx.Done()"]
tags: [context, cancellation, concurrency, production]
related: [project-cafe-order-processor, context-timeouts-and-values]
---
## Why you need it

> **Key idea:** **`context.Context`** carries **cancellation signals** and **deadlines** across API calls and goroutines, flowing top-down from parent to child.

When a Corner Café customer cancels a mobile order or closes their HTTP tab, the backend should stop waiting on slow kitchen workers or upstream supplier checks immediately instead of wasting CPU and database connections.

Go's `context` package solves this uniformly across the entire standard library (`net/http`, `database/sql`, `os/exec`).

> **context.Context:** Go's standard interface passed as a function's first parameter (`ctx`) to carry cancellation signals, deadlines, and request-scoped values.

## Parent-to-child cancellation trees

Contexts form a tree starting from `context.Background()` (root) or `context.TODO()` (temporary placeholder). Canceling a parent context cancels every child derived from it automatically—without affecting siblings or parents above it:

```flow
@steps
bg: context.Background() | root context @primary
req: WithTimeout(bg, 2s) | HTTP request ctx @blue
db: WithCancel(req) | inventory query @green
sup: WithCancel(req) | supplier ping @green
bg -> req: derives request ctx
= Every incoming request derives a bounded child context from Background().
req -> db: passes ctx down
= Canceling req (or hitting its 2s deadline) closes db.Done() immediately.
req -> sup: passes ctx down
= Both child operations cancel together when the parent request finishes or times out.
```

## Watching `ctx.Done()` and calling `cancel()`

Every `WithCancel` / `WithTimeout` / `WithDeadline` function returns `(ctx, cancel)`. Always call `defer cancel()` immediately—even if the timeout already fired—so the runtime frees internal timers and parent links right away:

```go
// main.go
package main

import (
	"context"
	"fmt"
	"time"
)

func brewWatcher(ctx context.Context) {
	<-ctx.Done()
	fmt.Println("Stopped watcher:", ctx.Err())
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()
	go brewWatcher(ctx)
	time.Sleep(10 * time.Millisecond)
	cancel()
	time.Sleep(10 * time.Millisecond)
}
```

**Result:**

```text
Stopped watcher: context canceled
```

| Root or constructor | Purpose |
|---|---|
| `context.Background()` | Non-nil empty root context in `main`, servers, and top-level tests |
| `context.TODO()` | Non-nil placeholder when refactoring code that does not yet receive a `ctx` |
| `context.WithCancel(parent)` | Derives a child context canceled manually via `cancel()` |

> **You might think:** Storing `ctx` as a field inside a `Client` or `OrderService` struct saves typing `ctx` on every method.
>
> **Actually:** Go convention strongly forbids storing `context.Context` in structs. Pass `ctx` explicitly as the **first argument** (`func Brew(ctx context.Context, ...)`) so each call carries its own request lifetime and deadline.

## Common mistakes

- **Forgetting `defer cancel()` after `context.WithCancel` or `context.WithTimeout`.** Leaving out `cancel()` leaks parent references and timers until the parent context completes (`go vet` flags unused `cancel` functions).
- **Storing `ctx` inside a struct field.** Requests have per-call lifetimes; always pass `ctx` as the first parameter of each function.
- **Passing `nil` as a `context.Context`.** Use `context.TODO()` instead of `nil` when a context is temporarily unavailable.

## Recap

- Pass `ctx context.Context` explicitly as the first parameter of functions doing I/O or concurrent work.
- Start top-level calls with `context.Background()` (or `context.TODO()` while migrating).
- Always call `defer cancel()` on derived contexts to avoid resource leaks.
- Wait on `<-ctx.Done()` inside `select` loops and inspect `ctx.Err()` (`context.Canceled` or `context.DeadlineExceeded`).

**You now know how Go propagates cancellation with `context`.** Next, lesson 16.2 sets timeouts, attaches cancellation causes, and stores typed request-scoped values safely.
