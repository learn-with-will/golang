---
slug: defining-functions
title: "Functions and multiple return values"
topic: functions-and-pointers
kind: task
summary: "Write Go functions with typed parameters, return multiple values (such as a result and error), and name returns carefully."
goal: "Define Go functions with multiple return values, handle errors with the comma-err pattern, and discard unneeded values with _."
requires: [project-menu-tracker]
aliases: []
api: ["func", "return", "errors.New"]
tags: [functions, multiple-returns, errors, basics]
related: [project-menu-tracker, variadic-closures-and-defer]
---
## Why you need it

> **Key idea:** Go functions declare explicit parameter and return types, and routinely return **(value, error)** pairs.

Corner Café's menu lookup, tax calculation, and receipt formatting all belong in clean, reusable helpers rather than one giant `main()`.

Unlike languages that throw exceptions out of band, Go functions return both a normal answer and a status or error together. Callers inspect both values explicitly right at the call site.

> **Multiple return values:** a Go function signature returning two or more results, most commonly `(result, error)`.

## Parameters, types, and multiple returns

Declare a function with `func name(params) returnType`. When two adjacent parameters share a type, you can write the type once (`a, b int`), or list each explicitly (`total int, off int`).

```go
// main.go
package main

import (
	"errors"
	"fmt"
)
func lookupPrice(menu map[string]int, drink string) (int, error) {
	price, ok := menu[drink]
	if !ok {
		return 0, errors.New("drink not found: " + drink)
	}
	return price, nil
}
func main() {
	menu := map[string]int{"Espresso": 300, "Latte": 450}
	if price, err := lookupPrice(menu, "Latte"); err != nil {
		fmt.Println("Error:", err)
	} else {
		fmt.Printf("Latte costs %d cents\n", price)
	}
	if _, err := lookupPrice(menu, "Matcha"); err != nil {
		fmt.Println("Error:", err)
	}
}
```

**Result:**

```text
Latte costs 450 cents
Error: drink not found: Matcha
```

Notice how `if _, err := lookupPrice(...); err != nil` uses the blank identifier `_` to discard the unused price when checking only for failure.

## Named return values and bare `return`

> **You might think:** Named return values (`func split(cents int) (dollars, rem int)`) are always shorter and clearer.
>
> **Actually:** Named returns help document what two same-type results mean (like `(dollars, cents int)`), but a bare `return` can hide what values leave a long function. Prefer explicit `return a, b` outside tiny helpers.

| Style | Example | Best use |
|---|---|---|
| Unnamed returns | `(int, error)` | Most functions—clear, explicit `return price, nil` |
| Named returns | `(dollars, cents int)` | Documenting multiple results of the same type |

## Try it

**Step 1.** Save the `lookupPrice` example above into `main.go` and run `go vet .` and `go run .`.

**Step 2.** Add a helper `func splitCents(total int) (dollars, cents int)` that returns `total / 100, total % 100`.

**Step 3.** Call `d, c := splitCents(price)` inside `main()` and print `"Latte costs $4.50"`.

## Common mistakes

- **Ignoring an error with `_` in real code.** Discarding `err` hides broken lookups or failed saves. Check `if err != nil` right away.
- **Expecting Go functions to accept default parameter values or keyword names.** Go has neither default parameters nor keyword arguments (`lookup(drink: "Latte")` is invalid). Pass every argument in order.
- **Returning fewer values than the signature lists.** If a function returns `(int, error)`, every `return` statement must provide both values (such as `return 0, err`).

## Recap

- Declare parameter types and return types explicitly in `func` signatures.
- Return `(value, error)` pairs to report both results and failures cleanly.
- Use `_` to discard a return value you intentionally do not need.
- Reserve named return values for clarifying same-type pairs, and prefer explicit `return` statements.

**You can now write clean Go functions with multiple returns.** Next, lesson 6.2 covers variadic parameters, anonymous functions, and `defer`.
