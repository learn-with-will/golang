---
slug: for-loops
title: "Loops with for and range"
topic: control-flow
kind: task
summary: "Repeat work with Go's single loop keyword for: C-style loops, condition-only loops, infinite loops, and range."
goal: "Write counting loops, condition loops, and range loops cleanly with for, break, and continue."
requires: [conditionals-and-if]
aliases: []
api: ["for", "range", "break / continue"]
tags: [control-flow, loops, for, range]
related: [conditionals-and-if, switch-statements]
---
## Why you need it

> **Key idea:** Go has **only one loop keyword—`for`**—and it handles counting, condition checks, infinite loops, and `range` iteration.

Corner Café prints three barista call-bells per rush, pulls shots until the hopper empties, and skips decaf lines when counting espresso totals.

Instead of giving you separate `while`, `do-while`, and `foreach` keywords, Go keeps one versatile `for` statement.

> **Loop:** a control structure that repeats a block of code while a condition holds or across items in a collection.

## Four forms of `for`

| Form | Syntax | When to use it |
|---|---|---|
| Integer range (Go 1.22+) | `for i := range n` | Repeat an exact `n` times (`0` through `n-1`) |
| Three-clause loop | `for i := 1; i <= 5; i++` | Custom start, condition, or step |
| Condition-only ("while") | `for shots > 0` | Repeat while a condition stays `true` |
| Infinite loop | `for { ... }` | Run until `break` or `return` stops it |

> **You might think:** Go has a `while` keyword for condition-based loops.
>
> **Actually:** Go has **no `while` keyword**. Drop the semicolons from `for` (`for shots > 0 { ... }`) to get a while-style loop.

```go
// main.go
package main

import "fmt"

func main() {
	for i := range 3 {
		fmt.Printf("Bell %d\n", i+1)
	}

	shots := 3
	for shots > 0 {
		fmt.Println("Pulling shot, remaining:", shots)
		shots--
	}

	for i := 1; i <= 5; i++ {
		if i == 3 {
			continue
		}
		fmt.Print(i, " ")
	}
	fmt.Println()
}
```

**Result:**

```text
Bell 1
Bell 2
Bell 3
Pulling shot, remaining: 3
Pulling shot, remaining: 2
Pulling shot, remaining: 1
1 2 4 5 
```

## Controlling loops with `break` and `continue`

- **`continue`** skips the rest of the current pass and jumps to the next iteration (skipping `3` above).
- **`break`** exits the innermost loop immediately.
- When two loops are nested, prefix a label like `outer:` above the outer `for` and write `break outer` to leave both at once.

Since **Go 1.22**, each loop iteration gets its own copy of the loop variable, fixing an older variable-capture surprise.

## Try it

**Step 1.** Save the `main.go` loop snippet above and run `go run .`.

**Step 2.** Replace `for i := 1; i <= 5; i++` with an infinite `for { ... }` counter that stops when `i == 4` using `break`.

**Step 3.** Run `go vet .` and `go run .` to confirm it prints `1 2` and exits cleanly.

## Common mistakes

- **Writing `while` out of habit.** `while shots > 0` fails to compile; write `for shots > 0`.
- **Forgetting to update the condition variable in a `for cond` loop.** If `shots--` is missing inside `for shots > 0`, the loop runs forever.
- **Wrapping the `for` header in parentheses.** Go rejects `for (i := 0; i < 3; i++)`. Leave parentheses out.

## Recap

- `for` is Go's single loop keyword for counting, conditions, infinite loops, and `range`.
- Use `for i := range n` (Go 1.22+) for clean zero-based counting.
- Use `continue` to jump to the next pass and `break` to exit a loop early.
- Omit parentheses around `for` headers and always use `{ }` braces.

**You now know how Go repeats work with `for`.** Next, lesson 4.3 replaces long `if / else if` chains with `switch`.
