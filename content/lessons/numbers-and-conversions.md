---
slug: numbers-and-conversions
title: "Numbers, booleans and explicit conversions"
topic: variables-and-types
kind: concept
summary: "Work with integers, floats, and booleans; store Corner Café prices in integer cents; and convert types explicitly."
goal: "Pick integer cents for money, avoid float rounding drift, and write explicit numeric conversions in Go."
requires: [variables-and-zero-values]
aliases: []
tags: [types, numbers, integers, conversions]
related: [variables-and-zero-values, constants-and-iota]
---
## Why you need it

> **Key idea:** Store money as **integer cents**, and convert between numeric types **explicitly**.

Corner Café sells a Latte for `$4.50` and charges 8% tax. If you store `$4.50` as a floating-point decimal, binary rounding drift can leave a receipt off by a cent.

Go also refuses to mix numeric types silently—even `int` and `int64`, or `int` and `float64`. Knowing Go's numeric rules prevents subtle billing bugs and compiler errors.

> **Type conversion:** writing `T(value)` to convert a value explicitly into target type `T`.

## Integers and exact money math

Go provides signed integers (`int`, `int8`, `int16`, `int32`, `int64`) and unsigned integers (`uint`, `uint8`, `uint16`, `uint32`, `uint64`). In everyday code, reach for plain `int`.

> **You might think:** Floating-point `float64` values represent simple prices like `0.10` and `0.20` dollars accurately.
>
> **Actually:** Binary `float64` cannot store `0.1` or `0.2` exactly. Adding two `float64` variables `0.1` and `0.2` produces `0.30000000000000004`.

Instead of storing dollars as floats, store prices in integer cents (`450` for `$4.50`):

```go
// main.go
package main

import "fmt"

func main() {
	a := 0.1
	b := 0.2
	fmt.Println("float64 0.1 + 0.2:", a+b)
	fmt.Println("5 / 2:", 5/2, "| 5.0 / 2.0:", 5.0/2.0)
}
```

**Result:**

```text
float64 0.1 + 0.2: 0.30000000000000004
5 / 2: 2 | 5.0 / 2.0: 2.5
```

Notice integer division truncates toward zero (`5 / 2` gives `2`), while floating-point division keeps the fraction (`2.5`).

## Booleans and comparisons

A `bool` holds either `true` or `false`. Comparison operators (`==`, `!=`, `<`, `<=`, `>`, `>=`) and logical operators (`&&`, `||`, `!`) produce `bool` values.

Go has **no truthiness**: you cannot pass `1` or `""` to an `if` check—only a real `bool`.

## Explicit conversions only

> **Key idea:** Go never performs **implicit** conversions between different numeric types—write `float64(x)` or `int(y)` every time.

Look what happens if you multiply an `int` quantity by a `float64` rate directly:

```go
// main.go
package main

import "fmt"

func main() {
	var qty int = 2
	var rate float64 = 4.50
	fmt.Println(qty * rate)
}
```

**Result:**

```text
.\main.go:8:14: invalid operation: qty * rate (mismatched types int and float64)
```

Convert one side explicitly before multiplying:

```go
// main.go
package main

import "fmt"

func main() {
	qty := 3
	unitCents := 450
	taxRate := 0.08

	subtotal := qty * unitCents
	taxCents := int(float64(subtotal) * taxRate)
	total := subtotal + taxCents

	fmt.Printf("Subtotal: %d, Tax: %d, Total: %d cents\n", subtotal, taxCents, total)
}
```

**Result:**

```text
Subtotal: 1350, Tax: 108, Total: 1458 cents
```

## Common mistakes

- **Expecting `int(3.9)` to round to `4`.** Converting a float to `int` always truncates toward zero, returning `3`. Add `0.5` or use `math.Round` before converting when you want rounding.
- **Using `float64` for money totals.** Binary floats accumulate penny drift across long daily summaries. Keep prices in integer cents (`int` or `int64`) and format dollars only when printing.
- **Forgetting that `5 / 2` yields `2`.** Integer division drops the remainder; convert at least one operand to `float64` when you need decimals.

## Recap

- Prefer `int` for counts and integer cents (`450` for `$4.50`) for money math.
- Use `float64` for measurements or tax rates, remembering binary float rounding limits.
- Go has strict typing with no automatic numeric conversions—convert explicitly with `T(v)`.
- `bool` accepts only `true` and `false` (no truthy integers or strings).

**You now understand Go's basic numbers, booleans, and conversions.** Next, lesson 2.3 shows how `const` and `iota` name fixed values cleanly.
