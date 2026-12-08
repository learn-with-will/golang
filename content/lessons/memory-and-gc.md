---
slug: memory-and-gc
title: "Memory model, escape analysis and GC"
topic: performance-and-reflection
kind: concept
summary: "Understand stack vs heap allocation via escape analysis (-gcflags=-m), Go's garbage collector, and happens-before rules."
goal: "Inspect compiler escape decisions with go build -gcflags=-m and explain Go's garbage collector and happens-before memory model."
requires: [http-clients]
aliases: []
api: ["go build -gcflags=-m", "GOGC", "GOMEMLIMIT"]
tags: [memory, escape-analysis, gc, performance]
related: [http-clients, profiling]
---
## Why you need it

> **Key idea:** Go's compiler uses **escape analysis** to place values on the **stack** when possible and moves them to the **heap** only when they outlive the function call.

During busy mornings at Corner Café, reducing unnecessary heap allocations lowers garbage collection pressure without manual `free()` calls. At the same time, guessing where variables live leads to premature micro-optimizations.

Knowing how escape analysis, Go's garbage collector, and the Go Memory Model work helps you focus on real bottlenecks.

> **Escape analysis:** the compiler pass that determines whether a variable's lifetime stays within one function's stack frame or escapes to the garbage-collected heap.

## Stack versus heap and `-gcflags=-m`

See how returning a struct by value keeps `t` on the stack, whereas returning `&t` moves `t` to the heap:

```go
// main.go
package main

type Ticket struct{ ID int }

func stackTicket(id int) Ticket {
	t := Ticket{ID: id}
	return t
}

func heapTicket(id int) *Ticket {
	t := Ticket{ID: id}
	return &t
}

func main() {
	a := stackTicket(1)
	b := heapTicket(2)
	_ = a.ID + b.ID
}
```

Inspect the compiler's decisions with `go build -gcflags="-m" .`:

```text
./main.go:5:6: can inline stackTicket
./main.go:10:6: can inline heapTicket
./main.go:15:6: can inline main
./main.go:16:18: inlining call to stackTicket
./main.go:17:17: inlining call to heapTicket
./main.go:11:2: moved to heap: t
```

Look at line 11: `moved to heap: t`. Because `heapTicket` returns `&t`, `t` outlives `heapTicket`'s stack frame, so Go places it on the heap safely.

## The garbage collector and memory model

Go uses a **concurrent, tri-color mark-and-sweep** garbage collector (non-generational and non-compacting as of Go 1.27). Two environment knobs tune it:
- **`GOGC`** (default `100`): triggers a GC cycle when live heap doubles relative to the last cycle.
- **`GOMEMLIMIT`**: sets a soft total memory ceiling (great in containers with fixed RAM limits).

> **You might think:** Returning a pointer `*Drink` is always faster than returning a `Drink` struct because it avoids copying.
>
> **Actually:** Returning `&Drink` often forces a **heap allocation** (`moved to heap`), adding GC work, whereas returning a small struct by value stays fast on the stack! Always measure first.

For concurrent memory visibility, The Go Memory Model (`go.dev/ref/mem`) defines **happens-before** ordering: channel send/close precedes receive, `sync.Mutex.Unlock()` precedes the next `Lock()`, and `wg.Go`/`Done` precedes `wg.Wait()` returning.

## Common mistakes

- **Returning pointers to small structs "for performance" without measuring.** Forcing heap escapes creates more GC work than copying a 2–4 field struct on the stack.
- **Preallocating slices with `make([]Order, n)` instead of `make([]Order, 0, n)` before `append`.** Passing `n` as the length fills `n` zeroed items first, appending *after* them.
- **Assuming compiler escape behavior never changes across Go releases.** Treat `-gcflags=-m` as a diagnostic aid, not a language guarantee.

## Recap

- Escape analysis (`go build -gcflags="-m"`) decides stack vs heap placement at compile time.
- Returning small structs by value often keeps allocations off the heap.
- Tune Go's concurrent mark-and-sweep GC with `GOGC` and `GOMEMLIMIT` only after measuring.
- Rely on channels, `sync.Mutex`, `WaitGroup`, or `sync/atomic` to establish happens-before guarantees across goroutines.

**You now understand Go's memory placement and GC basics.** Next, lesson 18.2 measures real CPU and memory hotspots with `pprof`.
