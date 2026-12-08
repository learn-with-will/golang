---
slug: switch-statements
title: "Switch statements"
topic: control-flow
kind: task
summary: "Match values cleanly with switch, group cases on one line, use tagless switches, and avoid fallthrough bugs."
goal: "Write value and tagless switch statements in Go without accidental fallthrough."
requires: [for-loops]
aliases: []
api: ["switch", "case", "default"]
tags: [control-flow, switch, branching, basics]
related: [for-loops, arrays]
---
## Why you need it

> **Key idea:** Go's `switch` stops automatically after the matching `case`—**no `break` needed**.

Corner Café checks opening hours by day of the week and assigns loyalty rewards by order total. Writing five `else if` branches quickly gets noisy.

Go's `switch` lets you match multiple values in a single `case`, evaluate arbitrary boolean conditions in a tagless `switch`, and skip error-prone `break` boilerplate.

> **Fallthrough:** continuing from one `switch` case into the next case automatically—disabled by default in Go.

## Value `switch` and tagless `switch`

> **You might think:** Forgetting `break` at the end of a `case` causes Go to fall through into the next `case`, like in C or JavaScript.
>
> **Actually:** Go exits the `switch` automatically once the matched `case` finishes. You only fall through if you write the explicit `fallthrough` keyword.

```go
// main.go
package main

import "fmt"

func main() {
	day := "Sat"
	switch day {
	case "Sat", "Sun":
		fmt.Println("Weekend brunch hours: 7 AM - 4 PM")
	default:
		fmt.Println("Weekday hours: 6 AM - 6 PM")
	}

	cents := 1650
	switch {
	case cents >= 1500:
		fmt.Println("Free pastry reward unlocked!")
	case cents >= 800:
		fmt.Println("Double loyalty stamps")
	default:
		fmt.Println("Standard stamp")
	}
}
```

**Result:**

```text
Weekend brunch hours: 7 AM - 4 PM
Free pastry reward unlocked!
```

Look at both patterns:
- **Comma-separated cases** (`case "Sat", "Sun":`) match any value in the list without repeating code.
- **Tagless `switch { ... }`** leaves out the value after `switch` and writes boolean expressions in each `case`, replacing long `if / else if` ladders cleanly.

| `switch` form | Header | `case` expression | Best fit |
|---|---|---|---|
| Value `switch` | `switch day {` | `"Sat", "Sun"` | Comparing one value against fixed options |
| Tagless `switch` | `switch {` | `cents >= 1500` | Multi-way boolean conditions or ranges |

## Try it

**Step 1.** Save the `switch` snippet in `main.go` and run `go run .`.

**Step 2.** Change `day` to `"Tue"` and `cents` to `950`, then run `go run .` to confirm it prints weekday hours and double loyalty stamps.

**Step 3.** Add an optional init statement (`switch tier := 2; tier { ... }`) to print `"Gold"` for `2` and `"Silver"` for `1`.

## Common mistakes

- **Adding `break` inside every `case` out of C habit.** Extra `break` statements add clutter for no change; omit them unless leaving a `case` early or breaking out of a labeled outer loop.
- **Using `break` inside a `switch` hoping to exit an enclosing `for` loop.** Inside `switch`, bare `break` exits only the `switch`, not the outer `for`. Label the loop (`loop: for ...`) and write `break loop`.
- **Putting overlapping conditions out of order in a tagless `switch`.** Go evaluates cases top to bottom and stops at the first match. Put the most specific or highest threshold (`cents >= 1500`) first.

## Recap

- Go's `switch` never falls through by default, so you do not need `break` at the end of cases.
- Group matching values in one `case` with commas (`case "Sat", "Sun":`).
- Use tagless `switch { ... }` as a cleaner alternative to long `if / else if` chains.
- Bare `break` inside a `switch` exits the `switch` itself, not an enclosing loop.

**You have finished Chapter 4.** Next, Chapter 5 introduces Go's built-in collections: arrays, slices, and maps.
