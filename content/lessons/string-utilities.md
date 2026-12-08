---
slug: string-utilities
title: "Splitting, joining and building strings"
topic: strings-and-formatting
kind: task
summary: "Clean order input with strings, convert text to integers with strconv, and build strings efficiently with strings.Builder."
goal: "Trim, split, convert, and concatenate Go strings cleanly using strings, strconv, and strings.Builder."
requires: [strings-bytes-and-runes]
aliases: []
api: ["strings.TrimSpace", "strings.Builder", "strconv.Atoi"]
tags: [strings, strconv, builder, text]
related: [strings-bytes-and-runes, formatting-with-fmt]
---
## Why you need it

> **Key idea:** Use **`strings`** to clean and split text, **`strconv`** to parse numbers, and **`strings.Builder`** to assemble long strings cleanly.

Corner Café imports daily drink entries from text lines like `"  oat latte , 475  "`. Extra spaces creep in, drink names come in lowercase, and prices arrive as text instead of integers.

Because Go strings are immutable, appending with `+` inside a loop allocates a new string every time. Go's standard library solves both text cleanup and fast assembly.

## Cleaning and converting text

Three standard functions handle almost every daily cleanup task:

| Package & function | Purpose | Example result |
|---|---|---|
| `strings.TrimSpace(s)` | Strips leading and trailing whitespace | `"  latte "` → `"latte"` |
| `strings.Split(s, sep)` | Splits text on a separator | `"a,b"` → `["a", "b"]` |
| `strings.ToUpper(s)` | Converts ASCII/Unicode letters to uppercase | `"latte"` → `"LATTE"` |
| `strconv.Atoi(s)` | Parses decimal text into an `int` | `"475"` → `475` |
| `strconv.Itoa(n)` | Formats an `int` as decimal text | `475` → `"475"` |

> **You might think:** `int("475")` converts text `"475"` into the number `475` like in Python.
>
> **Actually:** `int("475")` fails to compile in Go. Use `strconv.Atoi("475")`, which returns both the integer and an error check value.

## Assembling text with `strings.Builder`

> **Key idea:** Write chunks into a **`strings.Builder`** and call `.String()` once at the end.

Look at how cleanup, parsing, and `strings.Builder` fit together in one short script:

```go
// main.go
package main

import (
	"fmt"
	"strconv"
	"strings"
)
func main() {
	raw := "  oat latte , 475  "
	parts := strings.Split(raw, ",")
	drink := strings.TrimSpace(parts[0])
	cents, err := strconv.Atoi(strings.TrimSpace(parts[1]))
	if err != nil {
		fmt.Println("Invalid price:", err)
		return
	}

	var b strings.Builder
	b.WriteString(strings.ToUpper(drink))
	b.WriteString(": ")
	b.WriteString(strconv.Itoa(cents))
	b.WriteString(" cents")
	fmt.Println(b.String())
}
```

**Result:**

```text
OAT LATTE: 475 cents
```

Notice `var b strings.Builder` starts ready to use at its zero value—no extra constructor call needed.

## Try it

**Step 1.** Save the cleanup snippet above as `main.go` and run `go run .`.

**Step 2.** Change `raw` to `"  iced matcha , 525  "` and re-run to confirm it prints `ICED MATCHA: 525 cents`.

**Step 3.** Replace `525` with `free` and run again to see `strconv.Atoi` catch the bad input cleanly instead of crashing.

## Common mistakes

- **Casting a string with `int(s)` or `string(65)`.** `int("42")` is a compile error, and `string(65)` returns `"A"` (Unicode code point 65), not `"65"`. Always reach for `strconv.Atoi` and `strconv.Itoa`.
- **Joining strings with `+=` in large loops.** Repeated `+=` copies the growing text on every iteration. Use `strings.Join` for a list of parts or `strings.Builder` inside loops.
- **Ignoring the error returned by `strconv.Atoi`.** If you write `cents, _ := strconv.Atoi(text)`, invalid input silently turns into `0`. Always check `if err != nil`.

## Recap

- Clean messy input with `strings.TrimSpace`, `strings.Split`, and `strings.ToUpper`.
- Convert between integers and decimal strings with `strconv.Atoi` and `strconv.Itoa`.
- Always check the second return value from `strconv.Atoi` for parse errors.
- Assemble repeated pieces efficiently with `strings.Builder`.

**You can now clean, parse, and assemble text in Go.** Next, lesson 3.3 introduces `fmt` formatting verbs for crisp receipts and debug output.
