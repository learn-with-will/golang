---
slug: debugging-go-programs
title: "Diagnosing deadlocks, races and nil traps"
topic: debugging-and-capstone
kind: troubleshoot
summary: "Diagnose Go deadlocks, goroutine leaks, concurrent map crashes, and typed-nil error bugs quickly and systematically."
goal: "Identify the root causes behind deadlocks, goroutine leaks, concurrent map panics, and typed-nil interfaces and apply the right Go fix."
requires: [graceful-shutdown]
aliases: []
api: ["runtime/pprof", "go vet", "go test -race"]
tags: [debugging, troubleshooting, deadlock, concurrency]
related: [graceful-shutdown, database-sql]
---
## What you see

> **Key idea:** Go crashes loudly on **all-goroutine deadlocks** and **concurrent map writes**, while **goroutine leaks** and **typed-nil errors** fail silently until inspected.

A Corner Café background service crashes with one of these runtime errors, or slowly climbs in memory:

```text
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan send]:
main.main()
```

Or you run into three equally common symptoms:
- `fatal error: concurrent map read and map write` during busy café traffic.
- `if err != nil` triggers even though your helper returned `var err *OrderError = nil`.
- Active goroutine count in `/debug/pprof/goroutine` grows steadily and never drops back down.

## Why it happens

1. **Blocked communication with zero runnable goroutines:** Sending on an unbuffered channel with no active receiver (`ch <- "Espresso"` in `main`), or forgetting to close a `jobs` channel while `wg.Wait()` waits on workers, leaves every goroutine blocked—so Go's runtime aborts with `all goroutines are asleep - deadlock!`.
2. **Classic root causes behind silent or fatal bugs:**

| Symptom | Root cause | Where it was taught |
|---|---|---|
| `all goroutines are asleep - deadlock!` | Unbuffered send/receive with no partner, re-locking `sync.Mutex`, or unclosed `jobs` channel | Lessons 14.3, 15.2, 15.3 |
| `concurrent map read and map write` | Unsynchronized `map` access across goroutines | Lesson 15.2 |
| `err != nil` on a `nil` `*OrderError` | Typed nil wrapped inside `error` interface `(type=*OrderError, val=nil)` | Lesson 9.2 |
| Rising goroutine count over time | Goroutine blocked forever on a channel after caller timed out or returned | Lessons 16.1, 19.3 |

## How to fix it

**Step 1. Read the panic stack from the goroutine header downward.** Look for the line inside *your* module (`[chan send]`, `[sync.Mutex.Lock]`, or `[semacquire]`) to see exactly which channel or lock blocked.

**Step 2. Apply the targeted fix for the root cause:**

```go
// main.go
package main

import "context"

func safeFetch(ctx context.Context) (string, error) {
	res := make(chan string, 1) // buffered so sender never leaks if ctx cancels first
	go func() {
		res <- "ok"
	}()
	select {
	case v := <-res:
		return v, nil
	case <-ctx.Done():
		return "", ctx.Err()
	}
}
```

- **For deadlocks:** ensure every `sync.Mutex.Lock()` uses `defer mu.Unlock()`, close `jobs` channels once all producers finish, and avoid unbuffered sends without a concurrent receiver.
- **For goroutine leaks:** buffer result channels (`make(chan T, 1)`) and select on `<-ctx.Done()` so workers exit cleanly when requests cancel.
- **For concurrent map crashes:** wrap shared maps in a `sync.Mutex` / `sync.RWMutex` and run `go test -race ./...` in CGO-enabled CI.
- **For typed-nil errors:** always `return nil` explicitly rather than returning a concrete `var err *CustomError`.

## Recap

- `all goroutines are asleep - deadlock!` points straight to the blocked channel send, receive, or `Lock` in the stack trace.
- Buffer single-response channels (`make(chan T, 1)`) and respect `<-ctx.Done()` to prevent goroutine leaks on timeouts.
- Guard every concurrent map access with `sync.Mutex` and verify with `go vet` and `-race`.
- Return literal `nil` for `error` interfaces to avoid typed-nil surprises.

**You now have a practical Go debugging playbook.** Next, lesson 20.2 queries SQL databases safely using standard `database/sql`.
