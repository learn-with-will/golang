---
slug: waitgroups
title: "Coordinating tasks with sync.WaitGroup"
topic: goroutines-and-channels
kind: task
summary: "Wait for concurrent goroutines reliably with sync.WaitGroup and Go 1.25's clean wg.Go helper."
goal: "Coordinate goroutine completion cleanly using sync.WaitGroup.Go (and Add/Done/Wait) without leaks or copied locks."
requires: [goroutines]
aliases: []
api: ["sync.WaitGroup", "wg.Go", "wg.Wait"]
tags: [concurrency, waitgroup, sync, goroutines]
related: [goroutines, channels]
---
## Why you need it

> **Key idea:** **`sync.WaitGroup`** lets one goroutine wait until a group of concurrent tasks finishes—and Go 1.25's **`wg.Go`** handles counting automatically.

Corner Café prepares three drinks concurrently for one table. You cannot print `"All drinks ready!"` until every drink finishes, and `time.Sleep` is pure guesswork.

`sync.WaitGroup` provides an exact, zero-value synchronization counter.

> **WaitGroup:** a synchronization counter in package `sync` that waits until all launched tasks finish (`wg.Wait()`).

## Launching tasks with `wg.Go` (Go 1.25+)

Prior to Go 1.25, you had to call `wg.Add(1)` before `go func()`, remember `defer wg.Done()` inside, and avoid forgetting either step. **Go 1.25** introduced `wg.Go(func() { ... })`, which increments the counter, launches the goroutine, and decrements on return automatically:

```go
// main.go
package main

import (
	"fmt"
	"sync"
)

func main() {
	drinks := []string{"Espresso", "Oat Latte", "Mocha"}
	var wg sync.WaitGroup
	for _, drink := range drinks {
		wg.Go(func() {
			fmt.Println("Prepared:", drink)
		})
	}
	wg.Wait()
	fmt.Println("All drinks ready!")
}
```

**Result:**

```text
Prepared: Mocha
Prepared: Oat Latte
Prepared: Espresso
All drinks ready!
```

Because **Go 1.22+** scopes each `for range` iteration's `drink` variable separately, every closure prints its own drink—and `wg.Wait()` guarantees `"All drinks ready!"` always prints last, even though the three `Prepared:` lines may arrive in any order.

> **You might think:** You can pass `wg sync.WaitGroup` by value into a helper function `prepare(wg, drink)`.
>
> **Actually:** Copying a `sync.WaitGroup` (or any `sync` type) after first use breaks its internal state (`go vet` flags this). Always pass **`*sync.WaitGroup`** by pointer.

## Classic `Add` / `Done` / `Wait`

When maintaining pre-Go 1.25 code, you will still see the three-call pattern:

| Step | Method | Where it goes |
|---|---|---|
| 1 | `wg.Add(1)` | **Before** launching `go func()` (never inside it) |
| 2 | `defer wg.Done()` | First line inside the goroutine |
| 3 | `wg.Wait()` | In the coordinator goroutine after all launches |

## Try it

**Step 1.** Save the `wg.Go` snippet in `main.go` and run `go vet .` and `go run .` three times.

**Step 2.** Confirm `"All drinks ready!"` always appears at the end even when the drink lines reorder.

**Step 3.** Extract a helper `func prepareDrink(wg *sync.WaitGroup, name string)` that calls `wg.Go(...)`, and pass `&wg` from `main()`.

## Common mistakes

- **Calling `wg.Add(1)` inside the launched goroutine.** The coordinator might hit `wg.Wait()` before the goroutine even starts, returning early while work is still pending. Use `wg.Go` or call `wg.Add` before `go`.
- **Passing `sync.WaitGroup` by value to a function.** Always pass `&wg` (`*sync.WaitGroup`) so every goroutine updates the same counter.
- **Forgetting `wg.Done()` on an early `return` when using manual `Add`/`Done`.** If not using `wg.Go`, always write `defer wg.Done()` at the top of the goroutine.

## Recap

- Use `var wg sync.WaitGroup` (ready at its zero value) to wait for concurrent tasks to finish.
- Prefer `wg.Go(func() { ... })` (Go 1.25+) so `Add(1)` and `Done()` cannot get out of sync.
- Always pass `&wg` by pointer (`*sync.WaitGroup`), never copy it after first use.

**You can now wait cleanly for concurrent goroutines.** Next, lesson 14.3 passes values safely between goroutines using typed `chan T` pipes.
