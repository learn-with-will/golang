---
slug: channels
title: "Channels and closing rules"
topic: goroutines-and-channels
kind: task
summary: "Communicate between goroutines with typed channels, understand unbuffered vs buffered sends, and follow closing rules."
goal: "Create unbuffered and buffered channels, range over incoming values safely, and avoid send-on-closed or nil-channel deadlocks."
requires: [waitgroups]
aliases: []
api: ["make(chan T)", "close(ch)", "<-ch"]
tags: [concurrency, channels, goroutines, communication]
related: [waitgroups, select-and-timeouts]
---
## Why you need it

> **Key idea:** A **channel** is a typed pipe connecting goroutines—sending and receiving synchronize automatically, and **only the sender should close it**.

When Corner Café's cashier takes orders and a barista pulls shots concurrently, you want a clean queue connecting them instead of manual shared flags.

Channels let one goroutine hand off values (`tickets <- "Espresso"`) while another receives them (`item := <-tickets`), establishing safe synchronization without explicit locks.

> **Channel:** a typed communication conduit (`chan T`) through which goroutines send and receive values safely.

## Unbuffered versus buffered channels

Step through how an unbuffered channel synchronizes sender and receiver compared to a buffered channel:

```sequence
@steps
actor s: Sender | Cashier goroutine @primary
actor ch: Channel | unbuffered vs buffered @blue
actor r: Receiver | Barista goroutine @green
s -> ch: ch <- "Espresso" (unbuffered)
= Unbuffered send blocks until the receiver is ready to take the value at the same instant.
ch --> r: item := <-ch | handoff completes
= Both goroutines synchronize on the handoff, then continue independently.
s -> ch: tickets <- "Latte" (buffered cap=2)
= A buffered channel accepts sends immediately until its buffer is full.
r -> ch: item := <-tickets
= Receiving drains items in FIFO order and blocks only when the buffer is empty.
```

## Closing channels and `for range`

Close a channel with `close(tickets)` when no more values will ever be sent. Ranging over `tickets` (`for item := range tickets`) reads values until the channel closes, and `last, ok := <-tickets` checks whether a value came from an open channel (`ok == true`) or a closed one (`ok == false`).

```go
// main.go
package main

import "fmt"

func main() {
	tickets := make(chan string, 2)
	go func() {
		defer close(tickets)
		tickets <- "Espresso"
		tickets <- "Oat Latte"
		tickets <- "Mocha"
	}()
	for item := range tickets {
		fmt.Println("Served:", item)
	}
	last, ok := <-tickets
	fmt.Printf("After close: val=%q ok=%t\n", last, ok)
}
```

**Result:**

```text
Served: Espresso
Served: Oat Latte
Served: Mocha
After close: val="" ok=false
```

| Channel state | Send (`ch <- v`) | Receive (`<-ch`) | `close(ch)` |
|---|---|---|---|
| **Open, unbuffered** | Blocks until receiver ready | Blocks until sender ready | Closes channel |
| **Open, buffered** | Blocks only if buffer full | Blocks only if buffer empty | Closes channel |
| **Closed** | **Panics!** | Returns `(zero, false)` immediately | **Panics!** |
| **`nil` channel** | Blocks forever | Blocks forever | **Panics!** |

> **You might think:** Receiving from a closed channel returns an error or panics.
>
> **Actually:** Receiving from a closed channel **never blocks and never panics**—it returns the zero value immediately with `ok == false`. It is **sending to** or **re-closing** a closed channel that panics (`panic: send on closed channel`).

## Try it

**Step 1.** Save the `tickets` program above in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Change `make(chan string, 2)` to unbuffered `make(chan string)` and re-run to confirm `for range` still prints all three drinks in order.

**Step 3.** Add `close(tickets)` via `defer` inside the sender only—never close from the receiver side.

## Common mistakes

- **Sending to a closed channel.** Writing `ch <- "Latte"` after `close(ch)` crashes with `panic: send on closed channel`. Ensure only the sender (or coordinated `WaitGroup` after all senders finish) calls `close`.
- **Closing a channel from the receiver.** The receiver cannot stop senders safely by calling `close`; pass a `context` or done signal instead.
- **Sending on a `var ch chan string` (`nil` channel) without `make`.** A `nil` channel blocks forever, causing a deadlock. Always initialize with `make(chan T)` or `make(chan T, n)`.

## Recap

- Create unbuffered (`make(chan T)`) or buffered (`make(chan T, n)`) channels before sending or receiving.
- Only the sender should call `close(ch)`, signaling "no more values coming."
- `for item := range ch` loops cleanly until `ch` is closed; `v, ok := <-ch` tells closed (`ok == false`) from a real zero value.
- Sending to a closed channel or closing an already-closed/`nil` channel panics.

**You have finished Chapter 14.** Next, Chapter 15 adds `select`, shared-memory locks, the race detector, bounded queues, and `testing/synctest`.
