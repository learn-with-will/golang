---
slug: variables-and-zero-values
title: "Variables and zero values"
topic: variables-and-types
kind: concept
summary: "Declare variables with var or :=, rely on Go's guaranteed zero values, and avoid shadowing and unused-variable errors."
goal: "Choose between var and :=, predict every basic type's zero value, and avoid accidental variable shadowing."
requires: [formatting-and-vetting]
aliases: []
api: ["var", ":="]
tags: [variables, zero-values, declarations, types]
related: [formatting-and-vetting, numbers-and-conversions]
---
## Why you need it

> **Key idea:** Every variable in Go has a **fixed type** and a safe **zero value** from the moment you declare it.

At Corner Café, an order program tracks a customer's name, drink count, total price in cents, and loyalty status. Leaving any field uninitialized in some languages causes random memory garbage or `undefined` crashes.

Go avoids uninitialized variables completely. You declare names with `var` or the short syntax `:=`, and Go fills any unset variable with a predictable default.

> **Variable:** a named storage location that holds a value of one specific static type.

> **Zero value:** the safe default value Go assigns automatically when you declare a variable without an explicit value.

## Declaring with `var` and `:=`

Go offers two clean ways to create a variable:

| Syntax | Where it works | When to use it |
|---|---|---|
| `var drinkCount int` | Package level and inside functions | When you want the zero value or need an explicit type |
| `shopName := "Corner Cafe"` | Inside functions only | Everyday local variables where the right side shows the type |

```go
// main.go
package main

import "fmt"

func main() {
	var drinkCount int
	var totalCents int
	var guestName string
	var member bool

	shopName := "Corner Cafe"
	latteCents := 450

	fmt.Printf("Defaults: %d, %d, %q, %t\n", drinkCount, totalCents, guestName, member)
	fmt.Printf("Shop: %s | Latte: %d cents\n", shopName, latteCents)
}
```

**Result:**

```text
Defaults: 0, 0, "", false
Shop: Corner Cafe | Latte: 450 cents
```

Notice `:=` infers the type from the value on the right (`string` for `"Corner Cafe"`, `int` for `450`). Once Go chooses a variable's type, you cannot assign a value of another type to it.

## Go's guaranteed zero values

> **Key idea:** Every declared variable starts in a **known, usable state**—there is no `undefined` in Go.

> **You might think:** Declaring `var totalCents int` leaves the variable empty until you write `totalCents = 0`.
>
> **Actually:** `var totalCents int` already holds `0`. Go initializes every variable to its type's zero value automatically.

| Type category | Zero value |
|---|---|
| Numeric types (`int`, `float64`) | `0` |
| Booleans (`bool`) | `false` |
| Strings (`string`) | `""` (empty string) |
| Composite reference types (covered later) | `nil` |

## Unused variables and re-declaration rules

Just like unused imports, an unused local variable is a **compile error** in Go:

```go
// main.go
package main

func main() {
	price := 450
}
```

**Result:**

```text
.\main.go:4:2: declared and not used: price
```

Also, `:=` declares at least one **new** variable in the current block. Writing `:=` twice on the same variable name fails:

```go
// main.go
package main

import "fmt"

func main() {
	price := 300
	price := 450
	fmt.Println(price)
}
```

**Result:**

```text
.\main.go:7:8: no new variables on left side of :=
```

Use plain `=` to update an existing variable (`price = 450`).

## Common mistakes

- **Using `:=` at package level.** Outside a function, Go rejects `shop := "Corner Cafe"` with `syntax error: non-declaration statement outside function body`. Use `var shop = "Corner Cafe"` at package level.
- **Using `:=` inside an inner block and shadowing an outer variable.** Writing `total := 100` inside an `if` block creates a separate inner `total` that disappears when the block ends. Use `=` when you mean to update the outer variable.
- **Leaving a temporary variable unused while debugging.** Comment it out or assign to the blank identifier `_` temporarily so the file compiles.

## Recap

- Use `var` when you want a zero value, an explicit type, or a package-level variable.
- Use `:=` inside functions to declare and initialize local variables concisely.
- Go guarantees predictable zero values (`0`, `false`, `""`) for every declared variable.
- Unused local variables and duplicate `:=` declarations are compile-time errors.

**You now know how Go declares variables and sets zero values.** Next, lesson 2.2 explores numbers, booleans, and why Go insists on converting numeric types explicitly.
