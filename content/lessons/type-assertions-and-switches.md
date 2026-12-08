---
slug: type-assertions-and-switches
title: "Type assertions and type switches"
topic: interfaces
kind: task
summary: "Extract concrete types from interfaces safely using comma-ok type assertions and type switches."
goal: "Unwrap interface values safely with v, ok := x.(T) and switch v := x.(type) without runtime panics."
requires: [interface-values-and-nil]
aliases: []
api: ["x.(T)", "x.(type)"]
tags: [interfaces, type-assertions, type-switch, any]
related: [interface-values-and-nil, errors-as-values]
---
## Why you need it

> **Key idea:** Always use the **two-value assertion** `v, ok := x.(T)` or a **type switch** `switch v := x.(type)`—a single-value assertion panics when the type does not match.

Corner Café sometimes receives mixed metadata values (`any`): a string order note (`"extra hot"`), an integer price (`475`), or a boolean loyalty flag (`true`). Before you can measure string length or add cents, you must extract the underlying concrete type safely.

Go gives you two runtime inspection tools: type assertions for one expected type, and type switches for branching across several types.

> **Type assertion:** an expression `x.(T)` that checks whether interface `x` holds concrete type `T` (or satisfies interface `T`) and extracts its value.

> **Type switch:** a `switch v := x.(type)` block that branches on the concrete type stored inside an interface value.

## Safe type assertions (`v, ok`)

> **You might think:** Writing `name := raw.(string)` returns an empty string if `raw` actually holds an `int`.
>
> **Actually:** Single-value `raw.(string)` **panics immediately** if `raw` does not hold a `string`. Always use the comma-ok form `if name, ok := raw.(string); ok { ... }`.

## Type switches for multiple possibilities

When an interface value could hold one of several concrete types, write `switch val := v.(type)`:

```go
// main.go
package main

import "fmt"
func describe(v any) {
	switch val := v.(type) {
	case string:
		fmt.Printf("Note (%d bytes): %s\n", len(val), val)
	case int:
		fmt.Printf("Cents: %d\n", val)
	default:
		fmt.Printf("Other (%T): %v\n", val, val)
	}
}
func main() {
	describe("extra hot")
	describe(475)
	describe(true)
	var raw any = "Maya"
	if name, ok := raw.(string); ok {
		fmt.Println("Customer:", name)
	}
}
```

**Result:**

```text
Note (9 bytes): extra hot
Cents: 475
Other (bool): true
Customer: Maya
```

Inside each `case`, `val` automatically has that branch's concrete type (`string` in `case string`, `int` in `case int`), so you can call `len(val)` directly without extra assertions.

| Form | Syntax | When mismatched | Best use |
|---|---|---|---|
| Safe type assertion | `s, ok := x.(string)` | `ok == false`, `s == ""` | Testing one expected concrete or interface type |
| Unsafe type assertion | `s := x.(string)` | Runtime `panic` | Avoid unless guaranteed by prior check |
| Type switch | `switch v := x.(type)` | Falls into `default` | Handling several concrete types cleanly |

## Try it

**Step 1.** Save the `describe` snippet above in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Add a `case bool:` branch inside `describe` that prints `"Flag: true"` or `"Flag: false"` and verify `describe(true)` matches it instead of `default`.

**Step 3.** Write a safe assertion `if n, ok := raw.(int); ok` after `"Maya"` and print a fallback message when `ok` is `false`.

## Common mistakes

- **Using single-value `s := x.(string)` on untrusted input.** If `x` is `nil` or holds an `int`, your service panics and crashes. Always check `ok`.
- **Listing two types in one case (`case int, float64:`) and expecting `val` to be numeric.** When a `case` lists multiple types, `val` keeps type `any` because Go cannot pick a single concrete type. Split them into separate cases if you need type-specific operations.
- **Using `x.(type)` outside a `switch` header.** `.(type)` is valid only inside `switch ... := x.(type)`. Use `x.(T)` everywhere else.

## Recap

- Inspect an interface for one expected type safely with `v, ok := x.(T)`.
- Never use bare `v := x.(T)` on unverified values—it panics on mismatch.
- Use `switch v := x.(type)` to branch cleanly across multiple concrete types.
- Each single-type `case` gives `v` that exact concrete type automatically.

**You have finished Chapter 9.** Next, Chapter 10 covers Go's `error` interface, wrapping failures with `%w`, and `panic`/`recover`.
