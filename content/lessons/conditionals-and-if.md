---
slug: conditionals-and-if
title: "Conditionals and if statements"
topic: control-flow
kind: concept
summary: "Branch with if, else if, and else; use Go's optional init statement; and write clean early returns."
goal: "Write clear conditional branches with Go's if-init syntax while avoiding truthiness errors and deep nesting."
requires: [project-receipt-formatter]
aliases: []
api: ["if", "else if", "else"]
tags: [control-flow, conditionals, if, branching]
related: [project-receipt-formatter, for-loops]
---
## Why you need it

> **Key idea:** Go's `if` checks a strict **`bool`** condition and supports an optional **short init statement** scoped to the branch.

At Corner Café, an order system checks whether a coupon is valid, whether a drink count earns a group discount, or whether parsed input failed. Without clear branching, every order takes the same fixed path.

Go keeps `if` lean: no parentheses around the condition, mandatory braces `{ }`, and a built-in way to declare temporary values right before the test.

> **Branching:** running different blocks of code depending on whether a boolean condition is `true` or `false`.

## Basic `if` and `if` with an init statement

You can write `if` with a plain boolean condition, or run one short setup statement before a semicolon (`;`):

```go
// main.go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	rawQty := "3"
	if qty, err := strconv.Atoi(rawQty); err != nil {
		fmt.Println("Invalid quantity:", err)
	} else if qty >= 3 {
		fmt.Printf("%d drinks qualify for the 10%% group discount.\n", qty)
	} else {
		fmt.Printf("%d drink(s) at standard price.\n", qty)
	}
}
```

**Result:**

```text
3 drinks qualify for the 10% group discount.
```

Both `qty` and `err` stay scoped inside the `if / else if / else` chain. Once that chain finishes, those temporary names vanish cleanly so they do not clutter the rest of `main`.

> **You might think:** Leaving `if items { ... }` works when `items` is a non-zero integer, just like in Python or C.
>
> **Actually:** Go requires an explicit boolean expression (`items > 0`). Passing an integer or string to `if` fails to compile.

```go
// main.go
package main

import "fmt"

func main() {
	items := 2
	if items {
		fmt.Println("has items")
	}
}
```

**Result:**

```text
.\main.go:7:5: non-boolean condition in if statement
```

## Early returns keep code flat

Idiomatic Go handles errors or invalid inputs at the top of a block and returns early. That keeps the main "happy path" unindented instead of wrapping it in nested `else` blocks.

| Style | Structure | Readability |
|---|---|---|
| Nested `else` | Happy path sits deep inside braces | Harder to follow as rules grow |
| Guard + early `return` | Failure returns right away; happy path stays flat | Standard Go idiom |

## Common mistakes

- **Omitting `{ }` around a one-line body.** Go requires braces around every `if` body, even single-line ones.
- **Placing `else` on a new line after `}`.** Automatic semicolon insertion rejects `}\nelse {` with `syntax error: unexpected else, expecting }`. Always write `} else {` on the same line.
- **Expecting variables from an `if` init statement to exist afterward.** Variables declared before `;` only live inside the `if` and its `else` branches.

## Recap

- Write `if cond { ... }` without parentheses around the condition and always include braces.
- Conditions must evaluate to a `bool`; write `count > 0` instead of `count`.
- Use `if v, err := ...; err != nil` to keep temporary check variables tightly scoped.
- Prefer early returns for error checks so the main logic stays flat and easy to read.

**You now know how Go handles `if` branches.** Next, lesson 4.2 shows how Go's single `for` keyword covers every kind of loop.
