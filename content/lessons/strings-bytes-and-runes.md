---
slug: strings-bytes-and-runes
title: "Strings, bytes and runes"
topic: strings-and-formatting
kind: concept
summary: "Understand Go strings as immutable UTF-8 byte sequences, count characters with runes, and iterate text safely."
goal: "Explain the difference between bytes and runes in UTF-8 strings and iterate Unicode characters safely with for range."
requires: [constants-and-iota]
aliases: []
api: ["len(s)", "utf8.RuneCountInString", "rune"]
tags: [strings, utf8, runes, bytes]
related: [constants-and-iota, string-utilities]
---
## Why you need it

> **Key idea:** A Go `string` holds **immutable UTF-8 bytes**, so `len(s)` counts **bytes**, not characters.

Our shop name **Corner Café** has an accented `é`. In ASCII, every letter takes one byte. In UTF-8, `é` takes two bytes.

If you slice or count raw bytes without knowing that, accented menu items break right down the middle. Understanding bytes and runes keeps every customer name and menu label intact.

> **UTF-8:** a variable-width text encoding where English letters take 1 byte and international characters or emoji take 2 to 4 bytes.

> **Byte:** an 8-bit unit of raw data (`uint8`), and Go's underlying element inside a `string`.

> **Rune:** Go's name for a single Unicode code point (`int32`), representing one logical character.

## Bytes versus runes

> **You might think:** `len("Café")` returns `4` because `"Café"` has four letters.
>
> **Actually:** `len("Café")` returns `5` because `é` takes two bytes in UTF-8. Use `utf8.RuneCountInString` to count characters.

```go
// main.go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	name := "Café"
	fmt.Println("Bytes:", len(name))
	fmt.Println("Runes:", utf8.RuneCountInString(name))

	for i, r := range name {
		fmt.Printf("byte %d: %c (U+%04X)\n", i, r, r)
	}

	runes := []rune(name)
	fmt.Println("First two runes:", string(runes[:2]))
}
```

**Result:**

```text
Bytes: 5
Runes: 4
byte 0: C (U+0043)
byte 1: a (U+0061)
byte 2: f (U+0066)
byte 3: é (U+00E9)
First two runes: Ca
```

Look closely at the loop output. The index jumps from `2` to `3`, and `é` spans bytes `3` and `4`. Walking a string with `for range` decodes one full `rune` per step automatically.

| Operation | What it measures or yields | Example on `"Café"` |
|---|---|---|
| `len(s)` | Byte length | `5` |
| `utf8.RuneCountInString(s)` | Character (rune) count | `4` |
| `s[0]` | Single `byte` (`uint8`) | `'C'` (`67`) |
| `for i, r := range s` | Byte offset `i` and decoded `rune` `r` | `0:'C'`, `1:'a'`, `2:'f'`, `3:'é'` |

## Strings are immutable

Go strings cannot be modified in place. Writing `s[0] = 'L'` fails to compile:

```go
// main.go
package main

func main() {
	s := "latte"
	s[0] = 'L'
}
```

**Result:**

```text
.\main.go:6:2: cannot assign to s[0] (neither addressable nor a map index expression)
```

To build a modified string, convert it to `[]byte` or `[]rune`, edit the copy, or build a fresh string.

## Common mistakes

- **Using `len(s)` to check character length.** For `"Café"`, `len(s)` is `5`, not `4`. Call `utf8.RuneCountInString(s)` when you need human character counts.
- **Slicing `s[:n]` on non-ASCII text.** Slicing by raw byte index can cut a multi-byte character in half and print broken symbols. Convert to `[]rune(s)` before slicing by character count.
- **Confusing `'a'` (rune) with `"a"` (string).** Single quotes create a `rune` integer, while double quotes create a `string`.

## Recap

- Go strings store read-only UTF-8 bytes and cannot be changed in place.
- `len(s)` counts bytes; `utf8.RuneCountInString(s)` counts characters.
- `for i, r := range s` decodes full Unicode runes alongside each rune's starting byte index.
- Convert with `[]rune(s)` or `[]byte(s)` when you need to index or edit characters.

**You now know how Go stores and decodes text.** Next, lesson 3.2 puts `strings` and `strconv` to work cleaning and joining café text.
