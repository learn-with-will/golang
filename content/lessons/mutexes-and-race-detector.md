---
slug: mutexes-and-race-detector
title: "Mutexes, atomics and the race detector"
topic: concurrency-patterns
kind: task
summary: "Protect shared state with sync.Mutex and sync/atomic, understand data races, and learn how go test -race catches them."
goal: "Guard shared data with sync.Mutex or sync/atomic and explain how data races cause undefined behavior and how -race detects them."
requires: [select-and-timeouts]
aliases: []
api: ["sync.Mutex", "sync/atomic", "go test -race"]
tags: [concurrency, mutex, atomic, race-detector]
related: [select-and-timeouts, worker-pools]
---
## Why you need it

> **Key idea:** Concurrent reads and writes without synchronization create a **data race** (undefined behavior)—protect shared state with **`sync.Mutex`** or **`sync/atomic`**, and test with **`-race`**.

When five baristas update Corner Café's shared till total at the same time, plain `total += cents` silently loses updates or crashes on a shared `map`.

Go gives you mutual exclusion (`sync.Mutex`) and lock-free atomic counters (`sync/atomic`), plus a built-in dynamic race detector (`go test -race`).

> **Data race:** two goroutines accessing the same memory location concurrently where at least one access is a write and there is no synchronization between them.

> **Mutex:** a mutual exclusion lock (`sync.Mutex`) ensuring only one goroutine accesses a protected block of state at a time.

## Guarding state with `sync.Mutex` and `sync/atomic`

A zero-value `sync.Mutex` is ready to use unlocked. Lock it on entry and immediately schedule `defer c.mu.Unlock()` so every return path releases the lock:

```go
// main.go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)
type SafeCounter struct {
	mu    sync.Mutex
	total int
}
func (c *SafeCounter) Add(cents int) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.total += cents
}
func main() {
	var till SafeCounter
	var cups atomic.Int64
	var wg sync.WaitGroup
	for range 5 { wg.Go(func() { till.Add(300); cups.Add(1) }) }
	wg.Wait()
	fmt.Printf("Cups: %d, Till: %d cents\n", cups.Load(), till.total)
}
```

**Result:**

```text
Cups: 5, Till: 1500 cents
```

| Tool | Best fit | Notes |
|---|---|---|
| `sync.Mutex` | Protecting a struct, slice, or map invariant | Place `mu` directly above the fields it protects |
| `sync.RWMutex` | Read-heavy caches with rare writes | Multiple `RLock` readers run concurrently; `Lock` waits for exclusive access |
| `sync/atomic` (`atomic.Int64`, `atomic.Bool`) | Single counters or flags | Lock-free hardware operations without a mutex |
| Channels | Passing ownership or queuing work | Prefer whichever is simpler: channels for communication, mutexes for state |

## Detecting data races with `-race`

> **You might think:** If a concurrent test passes ten times without `-race`, the code is race-free.
>
> **Actually:** Data races depend on exact CPU timing and can hide for weeks before corrupting production data or crashing maps. Always run `go test -race ./...` in CI (requires CGO and a C compiler such as `gcc` on the host; see `go.dev/doc/articles/race_detector`).

When the race detector spots concurrent unsynchronized reads/writes during execution, it prints `WARNING: DATA RACE` alongside the exact file and line numbers of both the conflicting write and the concurrent read/write.

## Try it

**Step 1.** Save the `SafeCounter` program in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Confirm `Cups: 5, Till: 1500 cents` prints consistently on repeated runs.

**Step 3.** If your machine has CGO and `gcc` enabled, run `go run -race .` to verify zero race warnings.

## Common mistakes

- **Passing a struct containing a `sync.Mutex` by value.** Copying a locked mutex breaks mutual exclusion and fails `go vet`. Always pass `*SafeCounter` by pointer.
- **Calling `mu.Lock()` twice in the same goroutine (re-entrant locking).** `sync.Mutex` is **not** re-entrant; locking it again before unlocking deadlocks immediately.
- **Forgetting `sync.Mutex` around concurrent `map` reads and writes.** Go's runtime terminates the whole process immediately with `fatal error: concurrent map read and map write`.

## Recap

- Never share mutable state across goroutines without synchronization (`sync.Mutex`, `sync/atomic`, or channels).
- Always pair `mu.Lock()` with `defer mu.Unlock()` and pass mutex-holding structs by pointer.
- Use `atomic.Int64` or `atomic.Bool` for simple counters and flags.
- Run `go test -race ./...` in CGO-enabled environments to catch timing-dependent data races.

**You can now protect shared state safely.** Next, lesson 15.3 builds bounded worker queues and tests concurrent timing deterministically with `testing/synctest`.
