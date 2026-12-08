---
slug: test-doubles-and-coverage
title: "Test doubles, temp dirs and coverage"
topic: testing
kind: task
summary: "Replace external services with simple interface fakes, isolate file tests with t.TempDir(), and measure test coverage."
goal: "Write lightweight interface test doubles, use t.TempDir() and t.Cleanup, and inspect coverage with go test -cover."
requires: [unit-and-table-tests]
aliases: []
api: ["t.TempDir()", "t.Cleanup", "go test -cover"]
tags: [testing, test-doubles, coverage, interfaces]
related: [unit-and-table-tests, benchmarks-and-fuzzing]
---
## Why you need it

> **Key idea:** Small interfaces make **test doubles** trivial structs with zero mocking libraries, and **`t.TempDir()`** cleans up temporary files automatically.

Corner Café's `FinishOrder` sends an SMS receipt via a notification service, and `SaveNote` writes customer instructions to disk. Real unit tests should not send real text messages or leave stray files behind in your project directory.

Go's interfaces and `testing.T` helpers keep tests fast, offline, and isolated.

> **Test double:** a lightweight fake or stub implementation of an interface used in tests instead of a real external dependency.

## Interface test doubles and `t.TempDir()`

Because `FinishOrder` accepts a small `Notifier` interface (`Send(msg string) error`), a 4-line `fakeNotifier` struct records messages in memory:

```go
// receipt.go
package cafetest

import (
	"fmt"
	"os"
	"path/filepath"
	"strings"
)

type Notifier interface{ Send(msg string) error }

func FinishOrder(n Notifier, customer string, cents int) error {
	return n.Send(fmt.Sprintf("%s: $%d.%02d", customer, cents/100, cents%100))
}

func SaveNote(dir, name, note string) error {
	return os.WriteFile(filepath.Join(dir, name), []byte(strings.TrimSpace(note)), 0o644)
}
```

```go
// receipt_test.go
package cafetest

import (
	"os"
	"path/filepath"
	"testing"
)
type fakeNotifier struct{ sent []string }
func (f *fakeNotifier) Send(msg string) error {
	f.sent = append(f.sent, msg)
	return nil
}
func TestFinishOrderAndNote(t *testing.T) {
	fn := &fakeNotifier{}
	if err := FinishOrder(fn, "Maya", 475); err != nil || fn.sent[0] != "Maya: $4.75" {
		t.Fatalf("err=%v sent=%v", err, fn.sent)
	}
	dir := t.TempDir()
	_ = SaveNote(dir, "note.txt", "  oat milk  ")
	b, _ := os.ReadFile(filepath.Join(dir, "note.txt"))
	if string(b) != "oat milk" {
		t.Fatalf("got %q", string(b))
	}
}
```

Run `go test -v -cover .`:

```text
=== RUN   TestFinishOrderAndNote
--- PASS: TestFinishOrderAndNote (0.00s)
PASS
coverage: 100.0% of statements
```

| Helper | Purpose |
|---|---|
| `t.TempDir()` | Creates a unique temporary folder deleted automatically when the test ends |
| `t.Setenv("KEY", "val")` | Temporarily sets an environment variable and restores it after the test (incompatible with `t.Parallel()`) |
| `t.Cleanup(fn)` | Registers teardown callbacks guaranteed to run after subtests finish |
| `go test -coverprofile=cov.out` | Writes detailed coverage data viewable in HTML via `go tool cover -html=cov.out` |

> **You might think:** Reaching 100% statement coverage proves a package is bug-free.
>
> **Actually:** Coverage shows which lines **executed**, not whether edge cases and error paths were asserted properly. Treat low coverage as a signal of untested code, not 100% as a guarantee.

## Try it

**Step 1.** Add `receipt.go` and `receipt_test.go` above to `cafetest` and run `go test -v -cover .`.

**Step 2.** Run `go test -coverprofile=cov.out .` followed by `go tool cover -func=cov.out` to see per-function statement coverage.

**Step 3.** Add an error-returning fake `failingNotifier` to verify `FinishOrder` forwards errors from `n.Send` unchanged.

## Common mistakes

- **Using `t.Parallel()` in a test that calls `t.Setenv`.** Process environment variables are global; Go panics if `t.Setenv` runs alongside `t.Parallel()`.
- **Writing test files into the repo's real working directory without cleanup.** Always use `t.TempDir()` so test runs stay isolated and clean.
- **Building fragile mock frameworks for 1-method interfaces.** A 4-line struct fake is clearer and checks interfaces at compile time.

## Recap

- Accept small interfaces (`Notifier`) so tests can pass simple in-memory fakes with zero mocking libraries.
- Use `t.TempDir()` for temporary files and `t.Cleanup` for custom teardown hooks.
- Check test coverage with `go test -cover` and `go tool cover -html`.

**You can now write isolated tests with fakes and coverage reports.** Next, lesson 13.3 covers measuring performance with `b.Loop()`, testable `Example` functions, and built-in fuzzing.
