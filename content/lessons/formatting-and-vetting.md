---
slug: formatting-and-vetting
title: "Formatting with gofmt and vetting with go vet"
topic: getting-started
kind: task
summary: "Format Go code automatically with gofmt and catch likely bugs early with go vet and compiler checks."
goal: "Run gofmt and go vet on Go source files and fix unused imports and Printf placeholder mismatches."
requires: [go-setup-and-toolchain]
aliases: []
api: ["gofmt", "go fmt", "go vet"]
tags: [gofmt, go-vet, formatting, tooling]
related: [go-setup-and-toolchain, variables-and-zero-values]
---
## Why you need it

> **Key idea:** Go settles formatting debates with **`gofmt`** and catches suspicious code patterns with **`go vet`**.

When multiple developers edit Corner Café's codebase, inconsistent tabs, spaces, and brace placement create noisy diffs. Worse, tiny mistakes like passing an integer to `%s` in a print call can slip past a quick glance.

Go solves both problems out of the box. Every Go installation includes `gofmt` for canonical formatting and `go vet` for static checks.

> **Linter:** a static analysis tool that inspects source code without running it to warn about likely bugs or style issues.

## Formatting with `gofmt`

> **Key idea:** `gofmt` uses tabs for indentation, lines up grouped fields, and enforces **one standard Go style**.

> **You might think:** Formatting rules in Go are preferences you configure in a `.prettierrc` or `.eslintrc` file.
>
> **Actually:** Go has **no style config file**. Standard Go code is whatever `gofmt` outputs, and editors run it automatically on every save.

Look at an unformatted snippet in `ugly.go`:

```go
// ugly.go
package main
import "fmt"
func main() {
fmt.Println(  "Espresso" )
}
```

Run `gofmt -d ugly.go` to preview the exact diff, or `gofmt -w ugly.go` to rewrite the file in place:

```bash
gofmt -d ugly.go
```

**Result:**

```text
diff ugly.go.orig ugly.go
--- ugly.go.orig
+++ ugly.go
@@ -1,5 +1,7 @@
 package main
+
 import "fmt"
+
 func main() {
-fmt.Println(  "Espresso" )
+	fmt.Println("Espresso")
 }
```

To format every Go file in the current module at once, run `go fmt ./...`.

## Catching bugs with `go vet`

> **Key idea:** Valid Go syntax can still hold bugs; **`go vet`** inspects types and calls to flag common mistakes.

Suppose a café script prints a price in cents using `%s` (which expects a string) instead of `%d` (which expects an integer):

```go
// main.go
package main

import "fmt"

func main() {
	price := 450
	fmt.Printf("Latte costs %s cents\n", price)
}
```

This compiles cleanly because `fmt.Printf` accepts any value. Run `go vet .` to catch the mismatch before it hits a receipt:

```bash
go vet .
```

**Result:**

```text
main.go:7:26: fmt.Printf format %s has arg price of wrong type int
```

Fix `%s` to `%d`, and `go vet .` exits quietly with zero warnings.

## Compiler strictness on unused imports

Unlike many languages that only warn about unused imports, Go treats an unused import as a **compile error**.

```go
// main.go
package main

import (
	"fmt"
	"strings"
)

func main() {
	fmt.Println("Espresso")
}
```

**Result:**

```text
.\main.go:5:2: "strings" imported and not used
```

This rule keeps dependencies clean and compile times fast.

## Try it

**Step 1.** Save the `fmt.Printf` snippet above into `main.go` inside a module folder.

**Step 2.** Run `go vet .` and observe the warning on `%s`.

**Step 3.** Replace `%s` with `%d`, run `go fmt ./...`, then run `go vet .` and `go run .` to confirm clean output:

```text
Latte costs 450 cents
```

## Common mistakes

- **Running `gofmt file.go` without `-w` and thinking the file changed.** Bare `gofmt file.go` prints formatted code to your terminal without modifying the file. Pass `-w` to write changes or use `go fmt ./...`.
- **Ignoring `go vet` warnings because `go run .` compiled.** `go vet` finds real bugs (wrong `Printf` placeholders, unreachable code, copied locks) that the compiler allows.
- **Putting an opening `{` on its own line.** Go inserts semicolons automatically at line breaks, so `func main()\n{` fails to compile. Always place `{` on the same line, and let `gofmt` keep it there.

## Recap

- Run `gofmt -w` or `go fmt ./...` so every Go file follows the same official style.
- Run `go vet .` to catch `Printf` mismatches and other subtle bugs before running code.
- Remove unused imports immediately; Go refuses to compile files with unused imports.

**You have finished Chapter 1.** Next, Chapter 2 covers storing values, default states, exact integer math, and named fixed values.
