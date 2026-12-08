---
slug: io-readers-and-writers
title: "Streams with io.Reader and io.Writer"
topic: files-and-data
kind: concept
summary: "Compose files, strings, buffers, and network connections uniformly through Go's io.Reader and io.Writer interfaces."
goal: "Explain how io.Reader and io.Writer decouple data processing from storage and copy streams cleanly with io.Copy."
requires: [panic-and-recover]
aliases: []
api: ["io.Reader", "io.Writer", "io.Copy"]
tags: [io, streams, interfaces, stdlib]
related: [panic-and-recover, files-and-paths]
---
## Why you need it

> **Key idea:** **`io.Reader`** and **`io.Writer`** are one-method interfaces that let the same Go code read from or write to files, strings, memory buffers, or HTTP bodies.

Corner Café reads daily sales from disk files, tests with in-memory strings, and sends receipts over HTTP responses. Writing three separate parsers for files, strings, and network streams would waste effort.

Go's `io` package unites all byte streams behind two small interfaces.

> **io.Reader:** the standard Go interface (`Read(p []byte) (int, error)`) implemented by any source of bytes.

> **io.Writer:** the standard Go interface (`Write(p []byte) (int, error)`) implemented by any destination for bytes.

## Streaming without loading everything into memory

Because `strings.NewReader` implements `io.Reader` and `*bytes.Buffer` implements `io.Writer`, you can pass them straight to `io.Copy(dst, src)`:

```go
// main.go
package main

import (
	"bytes"
	"fmt"
	"io"
	"strings"
)

func copyNote(dst io.Writer, src io.Reader) (int64, error) {
	return io.Copy(dst, src)
}

func main() {
	src := strings.NewReader("Latte: extra oat foam")
	var buf bytes.Buffer
	n, err := copyNote(&buf, src)
	fmt.Printf("Copied %d bytes: %q (err=%v)\n", n, buf.String(), err)
}
```

**Result:**

```text
Copied 21 bytes: "Latte: extra oat foam" (err=<nil>)
```

Notice `copyNote` knows nothing about strings or buffers—it accepts `io.Writer` and `io.Reader`, so the exact same function streams a multi-gigabyte log file or an HTTP request body without buffering the whole payload in RAM.

| Helper | Package | Purpose |
|---|---|---|
| `io.Copy(dst, src)` | `io` | Streams bytes in chunks from `src` to `dst` |
| `io.ReadAll(src)` | `io` | Reads small bounded streams into a `[]byte` |
| `bufio.NewScanner(src)` | `bufio` | Reads text cleanly line by line |
| `io.MultiWriter(a, b)` | `io` | Writes the same bytes to multiple writers at once |

> **You might think:** Calling `io.ReadAll` is always the easiest way to read an `io.Reader`.
>
> **Actually:** `io.ReadAll` loads the entire stream into memory at once. Use `io.Copy` or `bufio.NewScanner` for large or untrusted streams, and wrap untrusted readers with `io.LimitReader`.

## Common mistakes

- **Calling `r.Read(buf)` once and ignoring `err == io.EOF`.** A single `Read` call may return fewer bytes than `len(buf)` alongside `io.EOF` when the stream ends. Process `n > 0` bytes before handling `err`, or let `io.Copy` and `bufio.Scanner` manage the loop.
- **Passing `buf` instead of `&buf` for `bytes.Buffer`.** `bytes.Buffer.Write` has a pointer receiver, so only `*bytes.Buffer` satisfies `io.Writer`.
- **Using `io.ReadAll` on unbounded network requests.** A huge payload can exhaust memory; pair with `io.LimitReader` when reading untrusted input.

## Recap

- `io.Reader` and `io.Writer` let one function handle files, memory buffers, strings, and network sockets.
- Prefer `io.Copy` and `bufio.Scanner` for streaming rather than loading huge payloads with `io.ReadAll`.
- Pass `&buf` when using `bytes.Buffer` as an `io.Writer`.

**You now know Go's streaming `io` abstractions.** Next, lesson 11.2 reads and writes files safely on disk using `os`, `filepath`, and Go 1.24's `os.Root`.
