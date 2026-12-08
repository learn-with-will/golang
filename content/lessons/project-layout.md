---
slug: project-layout
title: "Project layout with cmd and internal"
topic: packages-and-modules
kind: concept
summary: "Organize multi-package Go projects using cmd/ for entrypoints and internal/ for compiler-enforced private packages."
goal: "Structure a multi-package Go repository with cmd/ and internal/ and explain Go's compiler enforcement of internal/."
requires: [modules-and-go-mod]
aliases: []
api: ["cmd/", "internal/"]
tags: [project-layout, packages, architecture, internal]
related: [modules-and-go-mod, interfaces]
---
## Why you need it

> **Key idea:** Keep your project flat while small; when a module grows, put binaries under **`cmd/`** and private helper packages under **`internal/`**.

Corner Café now has a menu package, a tax calculation package, and a point-of-sale CLI. If you expose `tax` at the module root, external modules can import it directly and depend on helpers you planned to change later.

Go gives `internal/` special compiler enforcement so private packages stay truly private to your module.

> **internal package:** any package inside a directory named `internal`—the Go compiler blocks code outside that directory's parent tree from importing it.

## How a Go project grows

Small single-binary programs do fine with `.go` files right in the root folder (`main.go`, `order.go`). As a project splits into binaries and libraries, follow the official layout (`go.dev/doc/modules/layout`):

```tree
cornercafe/pos (module root with go.mod)
  cmd
    pos | main.go (`package main` entrypoint) @primary
  internal
    tax | tax.go (private to cornercafe/pos) @amber
  menu | menu.go (public reusable package) @blue
```

See how `internal/tax/tax.go` and `cmd/pos/main.go` connect:

```go
// internal/tax/tax.go
package tax

const DefaultPercent = 8

func Compute(subtotalCents int) int {
	return (subtotalCents*DefaultPercent + 50) / 100
}
```

```go
// cmd/pos/main.go
package main

import (
	"cornercafe/pos/internal/tax"
	"cornercafe/pos/menu"
	"fmt"
)

func main() {
	drinks := menu.Standard()
	latte := drinks["latte"]
	t := tax.Compute(latte.PriceCents)
	fmt.Printf("%s: $%d.%02d (tax $%d.%02d)\n",
		latte.Name, latte.PriceCents/100, latte.PriceCents%100, t/100, t%100)
}
```

**Result:**

```text
Oat Latte: $4.75 (tax $0.38)
```

> **You might think:** Putting code in `internal/` is just a polite naming convention like Python's `_leading_underscore`.
>
> **Actually:** The Go compiler **enforces** `internal/`—any outside module trying to import `cornercafe/pos/internal/tax` fails to compile (`use of internal package ... not allowed`).

## Package design principles

| Guideline | Why it works in Go |
|---|---|
| Name packages for what they **provide**, not what they contain | `menu` and `tax` read clearly (`tax.Compute`), unlike `utils` or `common` |
| Avoid huge `pkg/` trees on day one | Start simple; move packages into `internal/` or root folders only as needed |
| Keep `cmd/<name>/main.go` thin | Wire flags and dependencies in `cmd/`, keep testable logic in library packages |

## Common mistakes

- **Creating catch-all packages named `utils`, `helpers`, or `models`.** Generic names attract unrelated code and quickly cause import cycles. Group packages by domain responsibility (`menu`, `tax`, `orders`).
- **Putting `main.go` and reusable library code in the same `package main` directory when multiple binaries need it.** Move shared code into `internal/` or a named package, and put each binary under `cmd/<app>/`.
- **Over-engineering a tiny CLI with five nested folders.** A single-purpose tool with 2–3 files belongs cleanly at the module root until complexity earns subdirectories.

## Recap

- Start simple at the module root; introduce `cmd/<app>/` for multiple binaries and `internal/` for private packages.
- The Go compiler strictly rejects external imports of any `internal/` package.
- Name packages concisely by domain capability (`menu`, `tax`) rather than generic buckets (`utils`).
- Keep `main.go` thin so business logic lives in testable packages.

**You have finished Chapter 8.** Next, Chapter 9 introduces Go's implicit behavior contracts (`interface` types) that decouple packages cleanly.
