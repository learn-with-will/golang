---
slug: files-and-paths
title: "Files, directories and os.Root"
topic: files-and-data
kind: task
summary: "Read and write files with os, join paths portably with path/filepath, and block path traversal with os.Root."
goal: "Read and write files safely, clean up handles with defer, and confine directory access using os.OpenRoot."
requires: [io-readers-and-writers]
aliases: []
api: ["os.ReadFile", "os.OpenRoot", "filepath.Join"]
tags: [files, os, os-root, paths]
related: [io-readers-and-writers, json-and-csv]
---
## Why you need it

> **Key idea:** Use **`os.ReadFile`** / **`os.WriteFile`** for small files, **`filepath.Join`** for cross-platform paths, and **`os.OpenRoot`** (Go 1.24+) to lock file access inside one directory.

Corner Café stores daily menu exports in a data folder. Hardcoding `/` or `\` separators breaks across Windows and Linux, and joining untrusted filenames with `filepath.Join` alone can still let `"../secret.txt"` escape the folder.

Go's `os` and `path/filepath` packages solve both portability and directory confinement cleanly.

> **os.Root:** a directory handle (Go 1.24+) whose file methods reject any path or symlink that tries to escape outside that root folder.

## Working with files and `os.OpenRoot`

For quick whole-file reads and writes, `os.ReadFile(path)` and `os.WriteFile(path, data, 0o644)` open, transfer, and close the file in one call. When streaming larger files with `os.Open` or `os.Create`, always check `err` first and schedule `defer f.Close()`.

```go
// main.go
package main

import (
	"fmt"
	"os"
	"path/filepath"
)
func main() {
	dir, _ := os.MkdirTemp("", "cafe-data-*")
	defer os.RemoveAll(dir)
	menuPath := filepath.Join(dir, "menu.txt")
	if err := os.WriteFile(menuPath, []byte("Espresso,300\n"), 0o644); err != nil {
		panic(err)
	}
	root, err := os.OpenRoot(dir)
	if err != nil {
		panic(err)
	}
	defer root.Close()
	data, err := root.ReadFile("menu.txt")
	fmt.Println("Safe read:", string(data), "err:", err)
	_, travErr := root.ReadFile("../secret.txt")
	fmt.Println("Traversal blocked:", travErr != nil)
}
```

**Result:**

```text
Safe read: Espresso,300
 err: <nil>
Traversal blocked: true
```

> **You might think:** `filepath.Clean` or `filepath.Join(dir, userInput)` prevents directory traversal attacks.
>
> **Actually:** `filepath.Join(dir, "../secret.txt")` resolves cleanly to a path **above** `dir`, and symlinks can still point outside. **`os.OpenRoot(dir)`** enforces confinement inside the OS layer.

| Task | Idiomatic Go API | Notes |
|---|---|---|
| Read a small config or menu file | `os.ReadFile(path)` | Returns `([]byte, error)` |
| Write a whole file | `os.WriteFile(path, data, 0o644)` | Replaces or creates file |
| Build OS-specific file paths | `filepath.Join(dir, "menu.txt")` | Uses `/` on Unix, `\` on Windows |
| Confine reads/writes to one folder | `os.OpenRoot(dir)` | Blocks `..` escapes and external symlinks |

## Try it

**Step 1.** Save the `os.OpenRoot` snippet in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Replace `root.ReadFile("../secret.txt")` with `root.WriteFile("daily.txt", []byte("Latte,475\n"), 0o644)` and read it back via `root.ReadFile("daily.txt")`.

**Step 3.** Print `travErr` when testing `root.ReadFile("../secret.txt")` to inspect the exact OS-level boundary error.

## Common mistakes

- **Calling `defer f.Close()` before checking `if err != nil` on `os.Open`.** If `os.Open` failed, `f` is `nil` and `f.Close()` panics at function exit. Always check `err` first, then `defer f.Close()`.
- **Using `path.Join` instead of `filepath.Join` for disk paths.** `path` is for slash-separated URLs; `path/filepath` handles Windows drive letters and backslashes properly.
- **Ignoring errors from `f.Close()` after writing a file.** Buffered OS writes may report disk-full errors only on `Close()`; check `if err := f.Close(); err != nil` on write paths.

## Recap

- Use `filepath.Join` (not string concatenation or `path.Join`) for local filesystem paths.
- Check `if err != nil` before scheduling `defer f.Close()`.
- Use `os.ReadFile` / `os.WriteFile` for small files and `os.Open` / `os.Create` for streams.
- Use `os.OpenRoot` (Go 1.24+) whenever file names come from user or external input.

**You can now read and write files safely.** Next, lesson 11.3 decodes and encodes JSON and CSV records.
