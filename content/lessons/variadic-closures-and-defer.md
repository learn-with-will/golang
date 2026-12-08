---
slug: variadic-closures-and-defer
title: "Variadic functions, closures and defer"
topic: functions-and-pointers
kind: task
summary: "Accept variable argument counts with ...T, capture state in closures, and schedule LIFO cleanup with defer."
goal: "Write variadic functions, stateful closures, and LIFO defer statements while understanding eager argument evaluation."
requires: [defining-functions]
aliases: []
api: ["...T", "defer", "func()"]
tags: [functions, variadic, closures, defer]
related: [defining-functions, pointers]
---
## Why you need it

> **Key idea:** **`...T`** collects any number of arguments into a slice, **closures** remember surrounding variables, and **`defer`** runs cleanup in reverse order when a function returns.

At Corner Café, an order counter sums one drink or ten drinks, generates sequential ticket numbers, and always closes the cash drawer before exiting—even if an error occurs mid-shift.

Go handles all three needs directly inside its function model without extra classes or special syntax.

> **Variadic function:** a function whose final parameter uses `...T` so callers can pass zero, one, or many arguments of type `T`.

> **Closure:** an anonymous function value that captures and remembers variables from the scope where it was created.

> **defer:** a statement that schedules a function call to execute automatically right before the enclosing function returns.

## Variadic parameters and closures

Inside `func sumCents(amounts ...int) int`, Go treats `amounts` as an ordinary `[]int` slice. If you already hold a slice `prices`, pass it directly by unpacking with `prices...`.

A function is also a first-class value you can return from another function. In `makeCounter`, the returned function closes over `n` and increments it on every call:

```go
// main.go
package main

import "fmt"

func sumCents(amounts ...int) int {
	total := 0
	for _, a := range amounts {
		total += a
	}
	return total
}

func makeCounter(prefix string) func() string {
	n := 0
	return func() string {
		n++
		return fmt.Sprintf("%s-%03d", prefix, n)
	}
}
```

## Cleanup order with `defer`

When a function executes multiple `defer` statements, Go pushes each call onto a stack. Arguments are evaluated **immediately** when `defer` runs, and the calls run **last-in, first-out (LIFO)** when the surrounding function returns:

```flow
@steps
d1: defer Lock cash drawer | registered first @primary
d2: defer Print Z-report | registered second @blue
body: 1. Close register | runs immediately @green
r2: 2. Print Z-report | runs first on return @amber
r1: 3. Lock cash drawer | runs last on return @amber
d1 -> d2: stacks in order
= Go evaluates any call arguments now and pushes the deferred calls onto a stack.
d2 -> body: executes body
= Normal statements in processShift finish first.
body -> r2: function returning
= As processShift returns, the most recently deferred call runs first.
r2 -> r1: unwinds stack
= The earliest deferred call runs last, guaranteeing reverse-order cleanup.
```

> **You might think:** Putting `defer` inside a `for` loop runs cleanup at the end of each loop iteration.
>
> **Actually:** `defer` belongs to the enclosing **function**, not a `for` block. Deferred calls inside a loop pile up until the whole function returns.

See all three features run together:

```go
// main.go (continued)
func processShift() {
	defer fmt.Println("3. Lock cash drawer")
	defer fmt.Println("2. Print Z-report")
	fmt.Println("1. Close register")
}

func main() {
	prices := []int{300, 450, 525}
	fmt.Println("Sum:", sumCents(prices...))
	nextTicket := makeCounter("CAFE")
	fmt.Println(nextTicket(), nextTicket())
	processShift()
}
```

**Result:**

```text
Sum: 1275
CAFE-001 CAFE-002
1. Close register
2. Print Z-report
3. Lock cash drawer
```

## Try it

**Step 1.** Combine both blocks above into `main.go` and run `go run .`.

**Step 2.** Call `sumCents(300, 450)` directly alongside `sumCents(prices...)` to see both single arguments and slice unpacking work.

**Step 3.** Add a `defer` in `processShift` that prints a counter variable `x := 1`, then change `x = 99` on the next line. Re-run and observe it prints `1`, proving `defer` captured the argument value immediately.

## Common mistakes

- **Passing a slice `prices` to `sumCents(prices)` without `...`.** Without `prices...`, Go rejects passing `[]int` as `int`. Write `sumCents(prices...)`.
- **Deferring file closes inside a long `for` loop.** Open handles stay open until the enclosing function returns, risking resource exhaustion. Move each iteration's work into a small helper function so `defer` runs on every item.
- **Assuming `defer` reads updated argument variables later.** `defer fmt.Println(x)` evaluates `x` at the `defer` line, not when the function exits. Wrap in a closure `defer func() { fmt.Println(x) }()` only if you intentionally want the later value.

## Recap

- Variadic parameters (`...T`) collect arguments into a `[]T` slice; unpack existing slices with `s...`.
- Closures capture local variables from their enclosing scope and keep them alive across calls.
- `defer` evaluates arguments right away and executes deferred calls in LIFO order when the function returns.
- Never place `defer` inside unbounded loops—extract a helper function instead.

**You now know variadic functions, closures, and `defer`.** Next, lesson 6.3 explains Go's call-by-value rule and how passing by address works.
