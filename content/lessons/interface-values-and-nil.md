---
slug: interface-values-and-nil
title: "Interface values, any and typed nil"
topic: interfaces
kind: concept
summary: "Understand the (type, value) pair inside an interface, use any cleanly, and avoid pointer-method and typed-nil traps."
goal: "Explain Go's (type, value) interface representation, method-set rules for pointers, and why typed nil != nil."
requires: [interfaces]
aliases: []
api: ["any", "interface{}", "nil"]
tags: [interfaces, typed-nil, any, method-sets]
related: [interfaces, type-assertions-and-switches]
---
## Why you need it

> **Key idea:** An interface value holds a **`(type, value)`** pair, so it equals `nil` **only when both parts are unset**.

At Corner Café, a validation function returns an `error` (Go's built-in error interface). Returning a typed `nil` pointer by mistake makes `if err != nil` trigger even when nothing went wrong!

Understanding how Go represents interface values and pointer method sets prevents this classic surprise.

> **Typed nil:** an interface value whose concrete value is `nil` while its concrete type tag is non-nil, making `iface == nil` evaluate to `false`.

## The `(type, value)` pair inside an interface

An interface box stores two words: the concrete **type** (`*OrderError`) and the **value** (`nil` or an address). Compare a true `nil` interface against a typed `nil`:

```flow
@steps
t1: var err *OrderError | nil concrete pointer @primary
ret1: return err (as error) | type=*OrderError, val=nil @red
chk1: if err != nil | evaluates TRUE! @red
ret2: return nil | type=nil, val=nil @green
chk2: if err != nil | evaluates FALSE @green
t1 -> ret1: wraps typed pointer
= Assigning a nil *OrderError into error sets the interface's type tag to *OrderError.
ret1 -> chk1: non-nil check
= Because the type tag is *OrderError (not nil), err != nil is unexpectedly true!
ret2 -> chk2: literal nil return
= Returning literal nil leaves both type and value nil, so err == nil behaves as expected.
```

```go
// main.go
package main

import "fmt"
type OrderError struct{ Msg string }
func (e *OrderError) Error() string { return e.Msg }
func brokenCheck(qty int) error {
	var err *OrderError
	if qty <= 0 {
		err = &OrderError{Msg: "quantity must be positive"}
	}
	return err
}
func fixedCheck(qty int) error {
	if qty <= 0 {
		return &OrderError{Msg: "quantity must be positive"}
	}
	return nil
}
func main() {
	fmt.Println("brokenCheck(2) == nil?", brokenCheck(2) == nil)
	fmt.Println("fixedCheck(2) == nil?", fixedCheck(2) == nil)
}
```

**Result:**

```text
brokenCheck(2) == nil? false
fixedCheck(2) == nil? true
```

Always return a literal `nil` (never an uninitialized concrete pointer variable) when returning "no error" from an interface-returning function.

## Method sets: `T` versus `*T`

> **You might think:** If `*Till` has a `Reset()` method, passing a `Till` struct value to `Resetter` works too.
>
> **Actually:** The method set of `T` includes only value-receiver methods, while `*T` includes both value and pointer receivers. Pass `&t` whenever an interface requires a pointer-receiver method.

```go
// main.go
package main

type Resetter interface{ Reset() }
type Till struct{ Total int }

func (t *Till) Reset()     { t.Total = 0 }
func clearAll(r Resetter)  { r.Reset() }

func main() {
	t := Till{Total: 500}
	clearAll(t)
}
```

**Result:**

```text
.\main.go:11:11: cannot use t (variable of struct type Till) as Resetter value in argument to clearAll: Till does not implement Resetter (method Reset has pointer receiver)
```

## The empty interface `any`

Since Go 1.18, `any` is a built-in alias for `interface{}` (zero required methods, satisfied by every Go type). Reach for `any` only when values genuinely vary (such as JSON decoding or formatting), and inspect them safely in lesson 9.3.

## Common mistakes

- **Returning `var err *CustomError` when no failure occurred.** `return err` wraps a typed `nil` inside `error` and breaks `if err != nil`. Always `return nil` explicitly.
- **Passing a non-pointer struct `t` to an interface whose method uses a pointer receiver.** Pass `&t` instead.
- **Overusing `any` everywhere instead of concrete types or small interfaces.** Overusing `any` throws away compile-time type safety.

## Recap

- An interface value holds a `(type, value)` pair and equals `nil` only when both are `nil`.
- Always return literal `nil` for "no error," never a typed `nil` pointer.
- Value `T` satisfies only value-receiver methods; `*T` satisfies both value and pointer receivers.
- `any` (alias for `interface{}`) accepts any value when types genuinely vary.

**You now understand interface internals and method sets.** Next, lesson 9.3 shows how to extract and inspect the concrete value stored inside `any`.
