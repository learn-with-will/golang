---
slug: packages-and-exports
title: "Packages and exported identifiers"
topic: packages-and-modules
kind: concept
summary: "Organize Go files into packages by directory, control visibility with capitalization, and understand package init."
goal: "Structure Go code into packages, expose public APIs with uppercase identifiers, and avoid import cycles."
requires: [project-cafe-order-cli]
aliases: []
api: ["package", "import", "init()"]
tags: [packages, exports, visibility, imports]
related: [project-cafe-order-cli, modules-and-go-mod]
---
## Why you need it

> **Key idea:** In Go, a **package** is a directory of `.go` files, and **capitalization alone** decides what other packages can see.

As Corner Café's codebase grows, keeping menu lookups, tax rules, and CLI printing inside `package main` mixes unrelated responsibilities. You want a reusable `menu` package whose public types are clear and whose internal notes stay private.

Go skips `public`, `private`, and `protected` keywords completely—one casing rule controls visibility across the entire language.

> **Package:** a directory of `.go` files sharing the same `package <name>` declaration that compiles together as one unit.

> **Exported identifier:** any type, function, method, field, or constant whose name starts with an uppercase letter, making it visible to other packages.

## Exported versus unexported names

Identifiers starting with an uppercase letter (`Drink`, `PriceCents`, `Standard`) are exported. Identifiers starting with a lowercase letter (`secretNote`, `helper`) stay private to that package.

```go
// menu/menu.go
package menu

type Drink struct {
	Name       string
	PriceCents int
	secretNote string
}

func Standard() map[string]Drink {
	return map[string]Drink{
		"espresso": {Name: "Espresso", PriceCents: 300, secretNote: "18g"},
		"latte":    {Name: "Oat Latte", PriceCents: 475, secretNote: "2 shots"},
	}
}
```

```go
// cmd/pos/main.go
package main

import (
	"cornercafe/pos/menu"
	"fmt"
)

func main() {
	drinks := menu.Standard()
	latte := drinks["latte"]
	fmt.Printf("%s: $%d.%02d\n", latte.Name, latte.PriceCents/100, latte.PriceCents%100)
}
```

Trying to read `d.secretNote` from another package fails at compile time:

```text
cmd\main.go:8:16: d.secretNote undefined (cannot refer to unexported field secretNote)
```

> **You might think:** Putting `secretNote` in a struct makes it visible to any package that holds a `menu.Drink`.
>
> **Actually:** Export rules apply to **struct fields and methods too**. Unexported fields stay hidden outside `package menu` (and packages like `encoding/json` ignore them).

## Import rules, aliases, and `init()`

| Feature | Syntax | Purpose |
|---|---|---|
| Standard import | `import "cornercafe/pos/menu"` | Qualified access via `menu.Standard()` |
| Import alias | `import cafemenu "cornercafe/pos/menu"` | Disambiguate two packages with the same name |
| Blank import | `import _ "example.com/driver"` | Run package initialization side effects only |

Every package can also define `func init()`, which runs once automatically when the package is imported, after package-level variables initialize and before `main()`. Prefer explicit setup functions over `init()` unless registering a driver or codec, because hidden startup side effects make tests harder to control.

## Common mistakes

- **Giving two files in the same directory different `package` names.** Every non-test `.go` file in one folder must share the same `package` clause.
- **Creating an import cycle (`a` imports `b` and `b` imports `a`).** Go forbids import cycles at compile time. Move shared types into a third small package that both import.
- **Overusing dot imports (`import . "fmt"`).** Dot imports dump every exported name into your local scope and break readability; qualify calls with `fmt.Println` instead.

## Recap

- Every `.go` file in a directory shares one `package` name (usually matching the directory name).
- Uppercase names are exported across packages; lowercase names stay package-private.
- Import cycles are compile errors—keep dependencies acyclic.
- Reserve `init()` and blank imports (`_`) for driver registration rather than business logic.

**You now know how Go packages group and export code.** Next, lesson 8.2 shows how `go.mod` and `go.sum` track module versions and dependencies.
