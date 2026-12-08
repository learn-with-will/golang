---
slug: goroutines
title: "Goroutines and the scheduler"
topic: goroutines-and-channels
kind: concept
summary: "Launch lightweight concurrent tasks with the go keyword, understand Go's M:N scheduler, and keep main from exiting early."
goal: "Explain how goroutines differ from OS threads, distinguish concurrency from parallelism, and avoid premature main exit."
requires: [benchmarks-and-fuzzing]
aliases: []
api: ["go f()"]
tags: [concurrency, goroutines, scheduler, basics]
related: [benchmarks-and-fuzzing, waitgroups]
---
## Why you need it

> **Key idea:** Prefixing a function call with **`go`** launches a **goroutine**—a lightweight concurrent task managed by Go's runtime, not an expensive OS thread.

During Corner Café's morning rush, one order needs espresso shots pulled, milk steamed, and a pastry warmed at the same time. Doing those steps strictly one after another keeps every customer waiting.

Go builds concurrency right into the language with goroutines, multiplexing thousands of lightweight tasks onto a small pool of OS threads automatically.

> **Goroutine:** a lightweight, independently executing function managed by the Go runtime, starting with a small growable stack of just a few kilobytes.

> **Concurrency:** structuring a program to deal with multiple independent tasks at once, whether they interleave on one CPU core or run simultaneously across many cores (**parallelism**).

## Launching goroutines and the `main` rule

Start any function concurrently by writing `go brew("Espresso #1")`. However, starting a goroutine returns immediately—and **when `main` returns, the entire Go program exits**, stopping all other goroutines without waiting.

```go
// main.go
package main

import (
	"fmt"
	"time"
)

func brew(order string) {
	fmt.Println("Started:", order)
}

func main() {
	go brew("Espresso #1")
	go brew("Oat Latte #2")
	fmt.Println("Cashier ready for next customer")
	time.Sleep(50 * time.Millisecond)
}
```

**Result:**

```text
Cashier ready for next customer
Started: Espresso #1
Started: Oat Latte #2
```

Notice two critical details:
1. `"Cashier ready for next customer"` printed first because scheduling a goroutine takes a moment while `main` continues right away.
2. Notice the print order between `Espresso #1` and `Oat Latte #2` is **not guaranteed**—Go's scheduler can run either first.
3. Using `time.Sleep` in real code is fragile; lesson 14.2 replaces it with `sync.WaitGroup`.

> **You might think:** Each goroutine spawns a separate 1–2 MB operating system thread.
>
> **Actually:** Go's runtime uses an **M:N scheduler** (`GOMAXPROCS` controls active OS threads) that parks and resumes tens of thousands of goroutines in user space with tiny initial stacks.

## Common mistakes

- **Letting `main()` return before background goroutines finish.** Once `main` exits, the OS tears down the whole process immediately, cutting off unfinished goroutines.
- **Using `time.Sleep` to wait for goroutines.** Sleeps either waste time or fail randomly under heavy CPU load. Synchronize properly with `sync.WaitGroup` or message queues.
- **Assuming `go f()` runs immediately before the next line of `main()`.** Execution order between `main` and the new goroutine is nondeterministic.

## Recap

- Start a concurrent task with `go fn(...)`.
- Goroutines are lightweight runtime-managed tasks multiplexed across OS threads by Go's scheduler.
- Concurrency is about structuring independent tasks; parallelism is executing them simultaneously on multiple CPU cores.
- Never rely on `time.Sleep` to wait for goroutines—use proper synchronization tools instead.

**You now know how goroutines launch and run.** Next, lesson 14.2 coordinates goroutine completion cleanly using `sync.WaitGroup`.
