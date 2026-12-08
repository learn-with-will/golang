---
slug: select-and-timeouts
title: "Multiplexing and timeouts with select"
topic: concurrency-patterns
kind: task
summary: "Wait on multiple channels simultaneously with select, enforce timeouts with time.After, and make non-blocking checks with default."
goal: "Use select to wait across multiple channels, apply timeouts safely, and handle non-blocking channel operations with default."
requires: [channels]
aliases: []
api: ["select", "time.After", "default"]
tags: [concurrency, select, timeouts, channels]
related: [channels, mutexes-and-race-detector]
---
## Why you need it

> **Key idea:** **`select`** pauses until one of several channel operations can proceed, choosing **at random** when multiple cases are ready.

Corner Café's kitchen receives drink tickets on one channel while watching a timeout timer on another. Reading from one channel directly would block forever if the espresso machine stalls.

Go's `select` lets a goroutine watch multiple send and receive operations at once—like a `switch` statement built for channels.

> **select:** a Go statement that blocks until one of its channel cases is ready to communicate, or runs `default` immediately if none are ready.

## Timeouts and non-blocking `default`

```go
// main.go
package main
import (
	"fmt"
	"time"
)
func main() {
	espresso := make(chan string)
	go func() { time.Sleep(15 * time.Millisecond); espresso <- "Double Espresso" }()
	select {
	case drink := <-espresso:
		fmt.Println("Ready:", drink)
	case <-time.After(100 * time.Millisecond):
		fmt.Println("Order timed out")
	}
	select {
	case drink := <-espresso:
		fmt.Println("Extra:", drink)
	default:
		fmt.Println("Nothing else waiting")
	}
}
```

**Result:**

```text
Ready: Double Espresso
Nothing else waiting
```

| `select` feature | Behavior | Common use |
|---|---|---|
| Multiple `case <-ch:` | Picks one ready case at random | Waiting on multiple drink stations |
| `case <-time.After(d):` | Fires if no other case finishes before duration `d` | One-shot timeout on a channel read |
| `default:` | Runs immediately if no channel case is ready | Non-blocking check or fast polling exit |
| `nil` channel case | Permanently skipped by `select` | Disabling one branch dynamically inside a loop |

> **You might think:** Putting `default:` inside a `for { select { ... } }` loop is harmless while waiting for work.
>
> **Actually:** A `for { select { case v := <-ch: ... default: } }` loop spins at 100% CPU without pausing! Only use `default` when you want a one-time non-blocking check.

## Try it

**Step 1.** Save `main.go` above and run `go vet .` and `go run .`.

**Step 2.** Increase the goroutine's `time.Sleep` from `15` to `200 * time.Millisecond` and re-run to observe `select` take the `Order timed out` branch.

**Step 3.** Add a second `make(chan string)` channel for `"Croissant"` and race both channels inside the first `select`.

## Common mistakes

- **Using `time.After` inside a tight long-running `for { select { ... } }` loop.** Before Go 1.23, `time.After` timers stayed alive until they fired; even on modern Go, reusing one `time.NewTimer` (or `time.NewTicker` for periodic ticks) expresses intent much more cleanly in long loops.
- **Assuming `select` checks cases from top to bottom when several are ready.** Go picks uniformly at random among ready cases so one fast channel cannot starve others.
- **Spinning on `default` inside an endless `for` loop.** Omit `default` whenever you actually want the goroutine to sleep until a channel is ready.

## Recap

- `select` blocks until one of its channel cases is ready and picks randomly if several are ready at once.
- Pair `select` with `<-time.After(d)` to enforce deadlines on channel communication.
- Add `default:` only for non-blocking checks, never in a busy-wait loop.
- Setting a channel variable to `nil` disables its `case` cleanly inside a loop.

**You can now multiplex channels and timeouts with `select`.** Next, lesson 15.2 protects shared state with `sync.Mutex`, `sync/atomic`, and Go's race detector.
