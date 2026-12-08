---
slug: reflection-and-tags
title: "Reflection and struct tags"
topic: performance-and-reflection
kind: concept
summary: "Inspect types, read struct tags, and understand settability with Go's reflect package—and know when to avoid it."
goal: "Read struct field metadata and tags using reflect.TypeOf and reflect.ValueOf while recognizing reflection trade-offs."
requires: [profiling]
aliases: []
api: ["reflect.TypeOf", "reflect.ValueOf", "Field.Tag.Get"]
tags: [reflection, struct-tags, reflect, runtime]
related: [profiling, modules-and-distribution]
---
## Why you need it

> **Key idea:** **`reflect`** lets Go inspect unknown types and read **struct tags** at runtime—powering `encoding/json`, validators, and `fmt`—but should be a last resort in business code.

When `encoding/json` converts Corner Café's `Drink` struct into `{"name":"Oat Latte"}`, it uses `reflect` behind the scenes to discover field names and `` `json:"name"` `` tags at runtime.

Understanding how `reflect.Type` and `reflect.Value` work demystifies struct-tag libraries and shows why plain interfaces or generics are usually clearer.

> **Reflection:** the ability of a Go program to examine and modify types, struct fields, and tags dynamically at runtime via package `reflect`.

## Inspecting types, tags, and settability

Every `reflect` task starts with `reflect.TypeOf(v)` (type metadata) and `reflect.ValueOf(v)` (runtime value wrapper). To **modify** a field via reflection, you must pass a **pointer** (`&d`) and call `.Elem()` so `CanSet()` is `true`:

```go
// main.go
package main

import (
	"fmt"
	"reflect"
)

type Drink struct {
	Name  string `json:"name" validate:"required"`
	Cents int    `json:"cents"`
}

func main() {
	d := Drink{Name: "Oat Latte", Cents: 475}
	t := reflect.TypeOf(d)
	v := reflect.ValueOf(&d).Elem()
	for i := range t.NumField() {
		f := t.Field(i)
		fmt.Printf("%s (%s) json=%q\n", f.Name, f.Type, f.Tag.Get("json"))
	}
	v.FieldByName("Cents").SetInt(500)
	fmt.Println("Updated Cents:", d.Cents)
}
```

**Result:**

```text
Name (string) json="name"
Cents (int) json="cents"
Updated Cents: 500
```

| `reflect` concept | What it represents | Example |
|---|---|---|
| `reflect.Type` | Exact Go type (including defined names like `Drink`) | `reflect.TypeOf(d)` |
| `reflect.Kind` | Underlying category (`reflect.Struct`, `reflect.Int`, `reflect.Ptr`) | `t.Kind()` |
| `f.Tag.Get("json")` | Value of a specific struct tag key | `"name"` |
| `reflect.ValueOf(&d).Elem()` | Addressable, settable value behind pointer `&d` | Required before `.SetInt(500)` |

## Why reflection is a last resort

> **You might think:** Using `reflect` makes helpers flexible so you never have to define interfaces or type parameters.
>
> **Actually:** Reflection trades away **compile-time type safety** (bugs become runtime panics), runs slower than static code, and obscures program flow. Prefer normal structs, interfaces, or generics (`Go 1.18+`) unless writing generic serializers or validators.

## Common mistakes

- **Calling `v.FieldByName("Cents").SetInt(500)` on `reflect.ValueOf(d)` instead of `reflect.ValueOf(&d).Elem()`.** Modifying a non-addressable copy panics (`reflect: reflect.Value.SetInt using unaddressable value`).
- **Ignoring `f.IsExported()` before calling `.Interface()` or `.Set*()` on a struct field.** Reflection cannot modify unexported struct fields and panics if attempted.
- **Using `reflect` where a 1-method interface or generic function works.** Keep reflection isolated to boundary encoding/decoding libraries.

## Recap

- Use `reflect.TypeOf` and `reflect.ValueOf` to inspect runtime types, kinds, and struct tags (`f.Tag.Get("json")`).
- Pass a pointer and call `.Elem()` before mutating values with `reflect.Value`.
- Prefer static types, small interfaces, and generics over reflection whenever types are known.

**You have finished Chapter 18.** Next, Chapter 19 covers shipping Go modules and binaries, structured logging with `log/slog`, and graceful server shutdown.
