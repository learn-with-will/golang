---
slug: errors-as-values
title: "Errors as values"
topic: errors
kind: task
summary: "Return and check Go's built-in error interface explicitly, define sentinel errors, and write clear error messages."
goal: "Create and return sentinel errors with errors.New, check errors explicitly, and format lowercase error strings."
requires: [type-assertions-and-switches]
aliases: []
api: ["error", "errors.New", "fmt.Errorf"]
tags: [errors, sentinel-errors, error-handling, idioms]
related: [type-assertions-and-switches, wrapping-and-inspecting-errors]
---
## Why you need it

> **Key idea:** In Go, **errors are ordinary values** returned from functions—you inspect them explicitly with `if err != nil` right where a call can fail.

When Corner Café runs out of oat milk or fails to parse a price, the caller needs to handle that failure cleanly rather than letting an unhandled exception unwind the whole call stack silently.

Because `error` is just a built-in one-method interface (`type error interface { Error() string }`), you can store errors in variables, compare them, pass them around, and return them cleanly.

> **Sentinel error:** a package-level exported `error` variable (like `ErrOutOfStock`) representing a specific, expected failure condition.

## Returning and checking errors

Create simple error values with `errors.New` or formatted messages with `fmt.Errorf`. By Go convention, error strings start in **lowercase** and omit trailing punctuation because callers often wrap them with context later.

```go
// main.go
package main

import (
	"errors"
	"fmt"
)
var ErrOutOfStock = errors.New("item out of stock")
func brew(drink string, stock map[string]int) error {
	if stock[drink] <= 0 {
		return ErrOutOfStock
	}
	stock[drink]--
	return nil
}
func main() {
	stock := map[string]int{"Latte": 1}
	for range 2 {
		if err := brew("Latte", stock); err != nil {
			fmt.Println("Order failed:", err)
			continue
		}
		fmt.Println("Brewed Latte!")
	}
}
```

**Result:**

```text
Brewed Latte!
Order failed: item out of stock
```

> **You might think:** Repeating `if err != nil` makes Go noisy and fragile.
>
> **Actually:** Explicit checks force every failure path into view right at the call site, so bugs cannot slip quietly through unnoticed `try` blocks.

## Designing clear error returns

| Pattern | Example | Why Go teams prefer it |
|---|---|---|
| Lowercase, no period | `errors.New("item out of stock")` | Wraps cleanly as `"take order: item out of stock"` |
| `Err` prefix on sentinels | `var ErrOutOfStock = ...` | Immediately marks exported sentinel errors |
| Handle or return early | `if err != nil { return err }` | Keeps the main logic unindented |

## Try it

**Step 1.** Save the `brew` example in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Add a second sentinel error `var ErrUnknownDrink = errors.New("unknown drink")` and check `_, ok := stock[drink]` before checking `stock[drink] <= 0`.

**Step 3.** Call `brew("Matcha", stock)` in `main()` and confirm it prints `Order failed: unknown drink`.

## Common mistakes

- **Ignoring an error return with `_`.** Writing `val, _ := parseOrder(s)` hides failures until bad data crashes later. Always check `err` or explicitly document why it is impossible.
- **Capitalizing error strings or ending them with `.` or `!`.** Keep errors lowercase with no trailing punctuation so wrapped chains read cleanly.
- **Shadowing `err` inside an `if` block when an outer `err` is expected later.** Watch out for `:=` inside inner scopes.

## Recap

- `error` is a built-in one-method interface (`Error() string`).
- Check errors explicitly right at the call site with `if err != nil`.
- Define exported sentinel errors with `var ErrXxx = errors.New(...)`.
- Format error text in lowercase without trailing punctuation.

**You now know Go's core error-as-value model.** Next, lesson 10.2 wraps errors with context (`%w`) and inspects error chains safely with `errors.Is`, `errors.As`, and `errors.AsType`.
