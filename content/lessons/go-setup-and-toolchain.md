---
slug: go-setup-and-toolchain
title: "Installing Go and the toolchain"
topic: getting-started
kind: task
summary: "Install Go 1.27, check your environment, initialize a module with go mod init, and run or compile code."
goal: "Install the Go toolchain, create a module folder, and run and build a Go program from the terminal."
requires: [what-is-go]
aliases: []
api: ["go mod init", "go run", "go build"]
tags: [setup, toolchain, go-command, module]
related: [what-is-go, formatting-and-vetting]
---
## Why you need it

> **Key idea:** One download gives you the **entire Go toolchain**—compiler, module manager, test runner, and formatter.

Before writing Corner Café's first receipt tool, you need a working Go installation on your computer. Unlike ecosystems where you piece together separate package managers, linters, and test runners, Go ships one `go` command that handles them all.

> **Toolchain:** the set of official commands (`go`, `gofmt`) that compile, format, test, and inspect Go code.

> **Terminal:** a text window where you type commands and press Enter to run them.

## Installing Go

Download the official installer for Windows, macOS, or Linux from `go.dev/dl` and follow the installer steps. Then open a new terminal and verify the version:

```bash
go version
```

**Result:**

```text
go version go1.27.4 windows/amd64
```

Your exact OS (`darwin/arm64` on Apple Silicon, `linux/amd64` on Linux) and patch number may differ. Any Go 1.27 release works smoothly for this course.

To see where Go looks for cached packages and tools, run `go env GOPATH GOMODCACHE`:

```bash
go env GOPATH GOMODCACHE
```

Go sets sensible defaults automatically, so you rarely need to edit environment variables manually.

## Creating your first module

> **Key idea:** Every modern Go project lives in a folder with a **`go.mod`** file created by `go mod init`.

Since Go 1.16, Go organizes projects into **modules** rather than forcing you into a single global workspace folder.

> **Module:** a project folder defined by a `go.mod` file that tracks your module name, Go version, and dependencies.

Create a folder named `cafe-hello`, move into it, and initialize a module:

```bash
mkdir cafe-hello
cd cafe-hello
go mod init cornercafe/hello
```

**Result:**

```text
go: creating new go.mod: module cornercafe/hello
```

Inside `cafe-hello`, Go creates a tiny `go.mod` file:

```text
// go.mod
module cornercafe/hello

go 1.27
```

## Try it

**Step 1.** Create `main.go` inside `cafe-hello` with this code:

```go
// main.go
package main

import "fmt"

func main() {
	fmt.Println("Corner Cafe POS ready!")
}
```

**Step 2.** Run the program directly in one step with `go run .`:

```bash
go run .
```

**Result:**

```text
Corner Cafe POS ready!
```

**Step 3.** Compile a standalone executable with `go build`, then run that binary directly:

```bash
go build .
./hello
```

On Windows PowerShell, `go build .` writes `hello.exe`, and you run `.\hello.exe`.

| Command | What it does | When to use it |
|---|---|---|
| `go run .` | Compiles to a temp folder and runs | Quick local checks while coding |
| `go build .` | Writes an executable binary in the current folder | Shipping or running repeatedly |
| `go mod init <name>` | Creates a `go.mod` file | Starting a new project |

## Common mistakes

- **Running `go run .` without a `go.mod` file.** Go prints `go: go.mod file not found in current directory or any parent directory`. Run `go mod init cornercafe/hello` first.
- **Passing a directory to `go run` when no `.go` files exist.** Go reports `no Go files in ...`. Make sure `main.go` is saved in the current directory.
- **Forgetting to open a new terminal after installing Go.** Your old terminal still holds the previous `PATH`. Close it and open a fresh window before running `go version`.

## Recap

- Download Go from `go.dev/dl` and check it with `go version`.
- Run `go mod init <module-name>` in each new project folder to create `go.mod`.
- Use `go run .` for quick runs during development and `go build .` to produce a standalone binary.

**Your Go toolchain is ready.** Next, lesson 1.3 shows how `gofmt` keeps formatting uniform and `go vet` catches subtle bugs before your code runs.
