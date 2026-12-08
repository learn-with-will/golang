---
slug: what-is-go
title: "What Go is"
topic: getting-started
kind: concept
summary: "What Go is for, how it compiles to a fast native binary, and what you will build at Corner Café."
goal: "Explain what Go is, trace how the compiler builds a standalone executable, and recognize Go's core design trade-offs."
requires: []
aliases: []
tags: [golang, basics, compiler, binary]
related: [go-setup-and-toolchain, formatting-and-vetting]
---
## Why you need it

> **Key idea:** Go compiles clear, readable code into a **single native executable** with built-in concurrent tasks and fast builds.

Corner Café tracks daily drinks, receipts, and supplier orders across three busy counters. Earlier spreadsheet tools slowed down during the morning rush and broke when staff installed different runtime versions.

You want a server and command-line tools that start fast, check types before shipping, and run on any machine without setup headaches.

Go (often called **Golang**) was designed at Google for this exact job. It pairs straightforward syntax with fast compilation and reliable server tooling.

> **Go:** a statically typed, compiled programming language built for simplicity, fast compilation, and safe concurrent software.

```go
// main.go
package main

import "fmt"

func main() {
	drinks := []string{"Espresso", "Cappuccino", "Latte"}
	for _, drink := range drinks {
		fmt.Println("Now serving:", drink)
	}
}
```

**Result:**

```text
Now serving: Espresso
Now serving: Cappuccino
Now serving: Latte
```

Every executable Go file starts with `package main` and enters at `func main()`. There is no class wrapper and no hidden runtime setup.

## How Go builds and runs code

> **Key idea:** The Go **compiler** turns `.go` source files directly into **machine code** for your CPU.

Interpreted languages ship source text and need a runtime installed on the target server. Go takes a different path.

> **Compiler:** a tool that translates human-readable source code into machine instructions before the program runs.

> **Native binary:** a self-contained executable file compiled for one operating system and CPU architecture.

Step through what happens when you build `main.go`:

```flow
@steps
src: main.go | your Go source file @primary
check: Type checker | verifies types and imports
compile: Go compiler | emits machine code @blue
link: Linker | bundles runtime and standard library @green
bin: Native binary | runs directly on the OS @amber
src -> check: parses code
= The compiler reads main.go and rejects type mismatches or unused imports right away.
check -> compile: lowers code
= Valid code compiles directly into native CPU instructions without an external virtual machine.
compile -> link: links packages
= The linker bundles Go's garbage collector, scheduler, and standard library packages into one file.
link -> bin: writes executable
= You get a single binary you can copy to a server and run immediately.
```

> **You might think:** Go runs inside a heavy virtual machine like Java or Python.
>
> **Actually:** Go compiles straight to a **native binary**. It embeds a small runtime inside that binary for memory cleanup and lightweight concurrent tasks.

Compare Go with two other popular backend choices:

| Language | Execution model | Deployment artifact | Typical strength |
|---|---|---|---|
| **Go** | Compiled to native binary | Single executable file | Network services, CLIs, cloud tooling |
| **Python** | Compiled to bytecode, run on VM | Source + Python interpreter | Scripting, data work, rapid prototypes |
| **C** | Compiled to native binary | Native binary (manual memory) | OS kernels, embedded drivers |

## Go's design trade-offs

> **Key idea:** Go keeps the **language small** on purpose so teams read code faster than they write it.

Go leaves out inheritance hierarchies, exception throwing, and complex operator overloading. Instead, it gives you one standard formatter, explicit error returns, and a rich standard library.

The **Go 1 compatibility promise** guarantees that Go 1 programs keep compiling as new Go 1.x releases arrive. This course is verified on **Go 1.27**, and every example uses modern, standard Go.

## What you will build

This course follows **Corner Café** across three tracks:

- **Foundations:** set up Go, work with types, strings, loops, collections, functions, and custom record types, and build a café order CLI.
- **Building real programs:** organize packages, compose shared behaviors, handle errors cleanly, process files and JSON, write generics and tests, and run concurrent workers.
- **Production Go:** manage timeouts with `context`, build `net/http` APIs, profile memory and CPU, query SQL databases, and ship a concurrent health checker.

## Common mistakes

- **Omitting `package main` or `func main()`.** An executable program must belong to `package main` and define `func main()` with no arguments and no return value.
- **Assuming Go needs an external runtime on servers.** Once you compile with `go build`, the server only needs the generated binary, not the Go compiler.

## Recap

- Go is a statically typed, compiled language built for clear, dependable services and CLI tools.
- The Go compiler builds `.go` files into a single native binary containing Go's built-in runtime.
- Go favors small, readable features, explicit error handling, and long-term Go 1 compatibility.
- This course uses Corner Café examples verified on Go 1.27.

**You now know what Go is and how it compiles.** Next, lesson 1.2 installs Go and runs your first program with the `go` command.
