---
slug: modules-and-distribution
title: "Versioning and cross-compiling binaries"
topic: shipping-and-production
kind: task
summary: "Publish Go modules with semantic versioning (and the v2+ import path rule), upgrade idioms with go fix, and cross-compile."
goal: "Tag semantic versions cleanly, follow Go's v2+ major-version import rule, and cross-compile static binaries with GOOS/GOARCH."
requires: [reflection-and-tags]
aliases: []
api: ["GOOS / GOARCH", "go install", "go fix"]
tags: [modules, versioning, cross-compilation, distribution]
related: [reflection-and-tags, config-and-slog]
---
## Why you need it

> **Key idea:** Cross-compiling in Go needs only **`GOOS`** and **`GOARCH`** environment variables, and publishing v2+ modules requires adding **`/v2`** to the module path.

Corner Café builds its CLI on a Windows or macOS laptop and deploys it onto Linux servers. Most toolchains need containers or cross-compilers just to target another operating system.

Go ships every standard library target built in—cross-compiling is one environment variable change away.

> **Semantic versioning:** version tags formatted `vMAJOR.MINOR.PATCH` (such as `v1.4.2`) where `MAJOR` increments for breaking API changes.

## Cross-compiling and installing binaries

Set `GOOS` (`linux`, `darwin`, `windows`) and `GOARCH` (`amd64`, `arm64`) before `go build`:

```go
// main.go
package main

import (
	"fmt"
	"runtime"
)

func main() {
	fmt.Printf("Corner Cafe POS built for %s/%s\n", runtime.GOOS, runtime.GOARCH)
}
```

Build a stripped Linux `amd64` executable right from Windows or macOS:

```bash
GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o cafe-linux-amd64 .
```

On Windows PowerShell, set `$env:GOOS="linux"; $env:GOARCH="amd64"` before `go build`, then remove them afterward (`Remove-Item Env:GOOS, Env:GOARCH`).

| Command or flag | Purpose |
|---|---|
| `GOOS=linux GOARCH=amd64 go build` | Produces a native Linux x86-64 binary on any OS |
| `-trimpath` | Strips local machine filesystem paths from stack traces and debug info |
| `-ldflags="-s -w"` | Drops symbol table and DWARF debug tables for smaller deployment binaries |
| `go install example.com/cmd/cafe@latest` | Downloads, builds, and installs a CLI binary into `GOBIN` |
| `go fix ./...` | Updates Go code to modern idioms (revamped in Go 1.26) |

## Publishing modules and the v2+ rule

Go relies on the Go Module Mirror (`proxy.golang.org`) and Checksum Database (`sum.golang.org`) so `go get` fetches immutable, verified Git tags.

> **You might think:** Tagging `v2.0.0` in Git is all it takes to publish major version 2 of a Go module.
>
> **Actually:** Go's **Semantic Import Versioning** requires `/v2` at the end of `go.mod` (`module example.com/cafe/v2`) and in every import path (`import "example.com/cafe/v2/menu"`).

## Try it

**Step 1.** Save `main.go` above inside a `dist` module and run `go run .` to print your host OS and CPU architecture.

**Step 2.** Cross-compile a `cafe-linux-amd64` binary with `GOOS=linux` and `GOARCH=amd64`, plus `-trimpath -ldflags="-s -w"`.

**Step 3.** Inspect the generated file size (`ls -lh cafe-linux-amd64` or `Get-Item cafe-linux-amd64` in PowerShell) and notice the single self-contained binary (~1.5 MB).

## Common mistakes

- **Tagging `v2.0.0` without updating `module .../v2` in `go.mod`.** Tools fetching `@v2.0.0` reject the module until `go.mod` and internal imports include the `/v2` suffix.
- **Forgetting to unset `GOOS`/`GOARCH` in your shell after cross-compiling.** Subsequent `go run .` commands will fail trying to run a Linux binary on Windows or macOS.
- **Assuming `CGO_ENABLED=1` cross-compiles as easily as pure Go.** Pure Go (`CGO_ENABLED=0`) cross-compiles effortlessly; C dependencies require a matching target C cross-compiler.

## Recap

- Cross-compile pure Go binaries for any OS and CPU architecture with `GOOS` and `GOARCH`.
- Use `-trimpath` and `-ldflags="-s -w"` for clean, smaller release binaries, and `go fix ./...` (Go 1.26+) to modernize code.
- Include the major version suffix (`/v2`, `/v3`) in `go.mod` and imports when tagging `v2.0.0+`.

**You can now version and cross-compile Go binaries.** Next, lesson 19.2 wires flags, environment variables, and structured logging with `log/slog`.
