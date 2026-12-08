---
slug: constants-and-iota
title: "Constants and iota"
topic: variables-and-types
kind: task
summary: "Define compile-time constants with const, understand untyped constants, and generate enumerations with iota."
goal: "Declare typed and untyped constants and build sequential or bitmask enums cleanly using iota."
requires: [numbers-and-conversions]
aliases: []
api: ["const", "iota"]
tags: [constants, iota, enums, basics]
related: [numbers-and-conversions, strings-bytes-and-runes]
---
## Why you need it

> **Key idea:** **`const`** locks unchanging café rules at compile time, and **`iota`** numbers related choices automatically.

Corner Café has fixed rules: an 8% tax rate, three cup sizes (`Small`, `Medium`, `Large`), and drink modifiers (`Decaf`, `OatMilk`, `ExtraShot`). Hardcoding magic numbers like `0`, `1`, and `2` makes order code fragile and hard to read.

Go uses `const` for values known when compiling and `iota` inside `const` blocks to generate clean, ordered values.

> **Constant:** an immutable value computed at compile time that cannot be reassigned while the program runs.

> **iota:** Go's constant counter that starts at `0` in each `const` block and increases by `1` on each line.

## Untyped vs typed constants

> **Key idea:** Untyped constants keep **high precision** and adapt cleanly to any compatible variable type.

> **You might think:** Writing `const rate = 0.08` gives `rate` type `float64` immediately.
>
> **Actually:** `const rate = 0.08` creates an **untyped** constant. Go lets you use it with `float32`, `float64`, or in compile-time math without losing precision until it meets a typed variable.

Write `const taxPercent = 8` without a type when you want flexibility, or `const taxPercent int = 8` when you want to lock the exact type.

## Enumerations and flags with `iota`

Inside a grouped `const (...)` block, `iota` starts at `0` on the first constant line and increments by one on every subsequent line—even if you omit `= iota` on the lines below:

```go
// main.go
package main

import "fmt"

const (
	SizeSmall = iota
	SizeMedium
	SizeLarge
)

const (
	FlagDecaf = 1 << iota
	FlagOatMilk
	FlagExtraShot
)

func main() {
	const taxPercent = 8
	fmt.Println("Sizes:", SizeSmall, SizeMedium, SizeLarge)
	fmt.Printf("Flags: %03b %03b %03b | Tax: %d%%\n", FlagDecaf, FlagOatMilk, FlagExtraShot, taxPercent)
}
```

**Result:**

```text
Sizes: 0 1 2
Flags: 001 010 100 | Tax: 8%
```

Look how clean `1 << iota` is: it shifts `1` left by `0`, `1`, and `2` bits to create powers of two (`1`, `2`, `4`) for bitmask flags.

## Skipping zero with `_`

If `0` should represent "unset" instead of a real cup size, discard the first `iota` value using the blank identifier `_`:

| Line in `const` block | `iota` value | Resulting value |
|---|---|---|
| `_ = iota` | `0` | Discarded |
| `SizeSmall` | `1` | `1` |
| `SizeMedium` | `2` | `2` |
| `SizeLarge` | `3` | `3` |

## Try it

**Step 1.** Save the `Sizes` and `Flags` snippet above into `main.go` inside a new module.

**Step 2.** Add a third `const` block that skips `0` with `_ = iota`, then defines `StatusPending`, `StatusBrewing`, and `StatusReady`.

**Step 3.** Print those three status values in `main()` and confirm `go run .` outputs `1 2 3`.

## Common mistakes

- **Reassigning a constant at runtime.** Trying `taxPercent = 10` fails with `cannot assign to taxPercent (neither addressable nor a map index expression)`. Use `var` for values that change.
- **Assuming `iota` continues across separate `const` blocks.** Every `const (...)` block resets `iota` back to `0`.
- **Inserting an unrelated constant mid-block.** Because `iota` increments on every constant specification line, adding a line in the middle shifts every value below it. Put standalone constants in their own `const` block.

## Recap

- Declare compile-time constants with `const`; leave them untyped when you want flexible numeric precision.
- Use `iota` inside a `const (...)` block to generate sequential enum values starting at `0`.
- Use `_ = iota` to skip `0`, or `1 << iota` to generate bitmask flags.
- Each `const` block resets `iota` to `0`.

**You have finished Chapter 2.** Next, Chapter 3 explores UTF-8 strings, runes, string helpers, and building Corner Café's receipt formatter.
