---
slug: panic-and-recover
title: "Panic and recover"
topic: errors
kind: concept
summary: "Understand what triggers a Go panic, how recover catches panics inside deferred functions, and when panic is appropriate."
goal: "Distinguish ordinary returned errors from panics and safely contain unexpected panics at boundaries using defer and recover."
requires: [wrapping-and-inspecting-errors]
aliases: []
api: ["panic", "recover", "defer"]
tags: [errors, panic, recover, defer]
related: [wrapping-and-inspecting-errors, io-readers-and-writers]
---
## Why you need it

> **Key idea:** Never use **`panic`** for everyday failures like missing menu items—reserve it for impossible programmer bugs, and use **`recover`** inside `defer` only at clean safety boundaries.

Corner Café's order handler must never crash the whole point-of-sale server because one drink is out of stock or one request is malformed. That is what returned `error` values are for.

Still, runtime mistakes like out-of-bounds slice indexing or `nil` pointer dereferences trigger a `panic`. Knowing how `panic` unwinds deferred calls and how `recover` stops it lets you guard top-level boundaries safely.

> **Panic:** a runtime mechanism that immediately stops normal execution in the current goroutine, runs deferred functions, and crashes the program unless recovered.

> **Recover:** a built-in function that catches a panic value and restores normal control flow—effective only when called directly inside a deferred function.

## Returning errors versus panicking

> **You might think:** `panic` and `recover` are Go's version of `try` and `catch` exceptions.
>
> **Actually:** Idiomatic Go returns `error` for every expected failure (bad input, missing files, network timeouts). `panic` is reserved for broken invariants or unrecoverable startup misconfiguration, and `recover` is used sparingly at boundaries (such as HTTP servers or plugin runners).

| Situation | Use `error` return | Use `panic` |
|---|---|---|
| Drink missing or invalid user input | Yes | No |
| Network call timed out | Yes | No |
| Unreachable internal state or broken invariant | Rarely | Yes |
| Package-level `MustCompile` helper on hardcoded valid text | No | Yes |

## Catching a panic at a boundary with `recover`

Calling `recover()` directly inside a `defer` closure catches the panic value and lets you convert it into a returned `error` via a named return:

```go
// main.go
package main

import "fmt"

func runSafely(fn func()) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("recovered panic: %v", r)
		}
	}()
	fn()
	return nil
}

func main() {
	err := runSafely(func() {
		panic("espresso boiler pressure spike")
	})
	fmt.Println("Caught:", err)
	fmt.Println("POS keeps serving.")
}
```

**Result:**

```text
Caught: recovered panic: espresso boiler pressure spike
POS keeps serving.
```

Notice two strict rules:
1. `recover()` returns `nil` unless called **directly** inside a deferred function while a panic is active.
2. When a panic occurs, Go still runs every `defer` already scheduled in that goroutine before crashing or recovering.

## Common mistakes

- **Using `panic` for expected errors like `"user not found"`.** Forcing callers to use `recover` violates Go conventions and surprises every reader. Return an `error`.
- **Calling `recover()` inside normal code or inside a helper called by `defer` incorrectly.** `recover()` only stops panics when invoked directly in the deferred function itself.
- **Recovering silently without logging or returning an error.** Swallowing a panic hides real bugs like nil-pointer dereferences; always turn `r` into an error or log it with a stack trace.

## Recap

- Return `error` values for all expected failures; reserve `panic` for broken invariants and unrecoverable bugs.
- A panic unwinds the current goroutine's stack, executing every scheduled `defer` in LIFO order.
- Calling `recover()` directly inside a `defer` function captures the panic value so a boundary can convert it into an `error`.

**You have finished Chapter 10.** Next, Chapter 11 explores Go's standard I/O interfaces, safe file handling with `os.Root`, JSON/CSV, and `time`.
