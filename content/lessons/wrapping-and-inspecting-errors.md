---
slug: wrapping-and-inspecting-errors
title: "Wrapping and inspecting errors"
topic: errors
kind: task
summary: "Add context to errors with fmt.Errorf %w, combine errors with errors.Join, and inspect chains with errors.Is and errors.AsType."
goal: "Wrap errors using %w without losing underlying causes and inspect wrapped error trees with errors.Is, errors.As, and errors.AsType."
requires: [errors-as-values]
aliases: []
api: ["fmt.Errorf %w", "errors.Is", "errors.AsType"]
tags: [errors, error-wrapping, errors-is, errors-as]
related: [errors-as-values, panic-and-recover]
---
## Why you need it

> **Key idea:** Wrap errors with **`%w`** in `fmt.Errorf` to add human context while keeping the original error inspectable via **`errors.Is`** and **`errors.AsType`**.

If `takeOrder` simply returns `ErrSoldOut`, the log shows `"sold out"` with no clue which drink or function failed. Conversely, formatting with `%v` (`fmt.Errorf("takeOrder: %v", err)`) turns the error into plain text and hides `ErrSoldOut` from callers.

Wrapping with `%w` (added in Go 1.13) preserves the error chain so both logs and programmatic checks succeed.

> **Error wrapping:** embedding an inner `error` inside a new contextual error (`fmt.Errorf("...: %w", err)`) so callers can inspect the underlying cause.

## Wrapping with `%w` and unwrapping

Step through how a wrapped error chain builds and is inspected:

```flow
@steps
root: ErrSoldOut | sentinel error @primary
custom: *StockError | Drink="Matcha", Err=ErrSoldOut @blue
wrap: fmt.Errorf %w | "takeOrder: Matcha: sold out" @amber
check: errors.Is / AsType | walks Unwrap() tree @green
root -> custom: stored in Err
= Custom error types expose their inner error by implementing Unwrap() error.
custom -> wrap: wrapped with %w
= fmt.Errorf with %w records context without throwing away *StockError or ErrSoldOut.
wrap -> check: inspected by caller
= errors.Is finds ErrSoldOut anywhere in the chain; errors.AsType extracts *StockError cleanly.
```

```go
// main.go
package main

import (
	"errors"
	"fmt"
)

var ErrSoldOut = errors.New("sold out")

type StockError struct {
	Drink string
	Err   error
}

func (e *StockError) Error() string { return fmt.Sprintf("%s: %v", e.Drink, e.Err) }
func (e *StockError) Unwrap() error { return e.Err }

func takeOrder(drink string) error {
	return fmt.Errorf("takeOrder: %w", &StockError{Drink: drink, Err: ErrSoldOut})
}
```

```go
// main.go (continued)
func main() {
	err := takeOrder("Matcha")
	fmt.Println("Error:", err)
	fmt.Println("Is ErrSoldOut?", errors.Is(err, ErrSoldOut))
	if se, ok := errors.AsType[*StockError](err); ok {
		fmt.Println("Matched drink:", se.Drink)
	}
}
```

**Result:**

```text
Error: takeOrder: Matcha: sold out
Is ErrSoldOut? true
Matched drink: Matcha
```

## `errors.Is`, `errors.As`, `errors.AsType`, and `errors.Join`

> **You might think:** Checking `err == ErrSoldOut` still works after wrapping with `%w`.
>
> **Actually:** Plain `==` only compares the outermost error. Always use **`errors.Is(err, ErrSoldOut)`** so Go walks the entire unwrap chain.

| Function | Since | Purpose |
|---|---|---|
| `errors.Is(err, target)` | Go 1.13 | Checks if any error in `err`'s tree matches sentinel `target` |
| `errors.As(err, &target)` | Go 1.13 | Extracts first matching concrete error type into `&target` |
| `errors.AsType[E](err)` | Go 1.26 | Generic, type-safe version returning `(E, bool)` without pre-declaring a variable |
| `errors.Join(errs...)` | Go 1.20 | Combines multiple non-nil errors into one multi-error tree |

## Try it

**Step 1.** Combine both `main.go` blocks above and run `go vet .` and `go run .`.

**Step 2.** Replace `%w` with `%v` in `takeOrder`, re-run, and see `errors.Is` and `errors.AsType` both become `false`.

**Step 3.** Restore `%w`, then also verify `var se *StockError; errors.As(err, &se)` works identically alongside `errors.AsType[*StockError](err)`.

## Common mistakes

- **Using `err == target` instead of `errors.Is(err, target)`.** Plain equality breaks as soon as any layer wraps the error with `%w`.
- **Wrapping with `%v` when callers still need `errors.Is` or `errors.AsType`.** `%v` converts the error to flat text and breaks the unwrap chain. Use `%w` when the underlying error is part of your contract, and `%v` only when you intentionally want to hide implementation details.
- **Adding `"failed to"` noise at every wrap layer.** Write `"takeOrder: %w"` or `"load menu: %w"` instead of `"failed to takeOrder: failed to..."`.

## Recap

- Use `fmt.Errorf("context: %w", err)` to add context while preserving the original error.
- Implement `Unwrap() error` on custom error structs so Go can inspect wrapped causes.
- Use `errors.Is` for sentinel matching and `errors.AsType[T]` (Go 1.26+) or `errors.As` to extract custom error types.
- Use `errors.Join` when multiple independent operations fail and you want to report all errors together.

**You can now wrap and inspect Go error trees cleanly.** Next, lesson 10.3 covers `panic` and `recover`—and why Go reserves them for unrecoverable bugs rather than ordinary errors.
