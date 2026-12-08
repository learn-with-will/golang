---
slug: formatting-with-fmt
title: "Formatting output with fmt"
topic: strings-and-formatting
kind: task
summary: "Format aligned columns, currency amounts, and debug strings cleanly using fmt.Printf and fmt.Sprintf verbs."
goal: "Choose the right fmt format verbs and width flags to build aligned text output in Go."
requires: [string-utilities]
aliases: []
api: ["fmt.Printf", "fmt.Sprintf", "fmt.Println"]
tags: [fmt, formatting, printf, output]
related: [string-utilities, project-receipt-formatter]
---
## Why you need it

> **Key idea:** **`fmt.Sprintf`** builds formatted strings using explicit **format verbs** like `%s`, `%d`, and `%02d`.

A café receipt needs drink names left-aligned, quantities neat, and cents zero-padded so `$9.05` never prints as `$9.5`. Building that alignment with manual spaces is tedious and brittle.

Go's `fmt` package gives you `fmt.Printf` to write formatted text straight to the terminal and `fmt.Sprintf` to return a formatted string you can store or reuse.

> **Format verb:** a placeholder starting with `%` (such as `%d` or `%s`) that controls how `fmt` formats a value.

## Essential `fmt` verbs

| Verb | Meaning | Example on `"Latte"` / `450` |
|---|---|---|
| `%s` | Plain string | `Latte` |
| `%q` | Double-quoted string with escapes | `"Latte"` |
| `%d` | Base-10 integer | `450` |
| `%02d` | Integer padded with leading zeros to width 2 | `05` (for `5`) |
| `%t` | Boolean (`true` or `false`) | `true` |
| `%v` | Default format for any value | `Latte` or `450` |
| `%#v` | Go-syntax representation (great for debugging) | `"Latte"` |
| `%T` | Go type name of the value | `int` |

## Width and alignment flags

Add a width number between `%` and the verb letter to line up columns:

- `%12s` right-aligns text in a 12-character column.
- `%-12s` left-aligns text in a 12-character column.
- `%02d` pads cents below 10 with a leading zero (`05` instead of `5`).

```go
// main.go
package main

import "fmt"

func main() {
	drink := "Oat Latte"
	qty := 2
	cents := 950

	line := fmt.Sprintf("%-12s x%d  $%2d.%02d", drink, qty, cents/100, cents%100)
	fmt.Println(line)
	fmt.Printf("Debug: %v | Go syntax: %#v | Type: %T\n", drink, drink, cents)
}
```

**Result:**

```text
Oat Latte    x2  $ 9.50
Debug: Oat Latte | Go syntax: "Oat Latte" | Type: int
```

Notice `cents/100` yields the whole dollars (`9`) and `cents%100` yields the remaining cents (`50`). Using `%02d` guarantees `$9.05` never loses its zero.

> **You might think:** `fmt.Println` and `fmt.Printf` both automatically add a newline at the end.
>
> **Actually:** `fmt.Println` appends a newline automatically, while `fmt.Printf` does **not**. Include `\n` at the end of `fmt.Printf` format strings.

## Try it

**Step 1.** Save the snippet above in `main.go` and run `go run .`.

**Step 2.** Change `cents` from `950` to `905` and confirm `%02d` prints `$ 9.05`.

**Step 3.** Add a second `fmt.Sprintf` line with `drink = "Mocha"` and `cents = 1200` and verify both dollar signs line up vertically.

## Common mistakes

- **Writing `%d` for cents without zero-padding.** Using `$%d.%d` turns `305` cents into `$3.5` instead of `$3.05`. Always format cents with `%02d`.
- **Printing a literal `%` without escaping it.** A lone `%` inside a `fmt.Printf` string expects a verb letter. Write `%%` to print a literal percent sign (`Tax (8%%)`).
- **Mismatching verb and value type.** Passing an `int` to `%s` prints `%!s(int=450)` at runtime. Run `go vet .` to catch mismatched verbs early.

## Recap

- Use `fmt.Printf` to print formatted text and `fmt.Sprintf` to return a formatted string.
- Reach for `%-Ns` for left-aligned names, `%Nd` for right-aligned numbers, and `%02d` for zero-padded cents.
- Remember `\n` in `fmt.Printf` and `%%` for literal percent signs.
- Use `%v`, `%#v`, and `%T` when inspecting values while debugging.

**You now know how to format aligned terminal output with `fmt`.** Next, lesson 3.4 puts Chapters 1–3 together to build Corner Café's receipt formatter.
