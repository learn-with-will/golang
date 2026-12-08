---
slug: modules-and-go-mod
title: "Modules and go.mod"
topic: packages-and-modules
kind: task
summary: "Manage Go module paths, dependencies, go.sum checksums, and tidy builds using go.mod and Go module commands."
goal: "Configure go.mod, inspect dependency graphs, and keep go.mod and go.sum clean with go mod tidy."
requires: [packages-and-exports]
aliases: []
api: ["go mod tidy", "go get", "go.mod"]
tags: [modules, go-mod, dependencies, tooling]
related: [packages-and-exports, project-layout]
---
## Why you need it

> **Key idea:** A module's **`go.mod`** declares your import root and dependency versions, while **`go.sum`** locks cryptographic checksums for reproducible builds.

Once Corner Café adds subpackages (`cornercafe/pos/menu`) or pulls in a third-party package, Go needs to know where `cornercafe/pos` begins and which exact dependency versions your build expects.

Since **Go 1.16**, modules are the default mode everywhere—the legacy `GOPATH` workspace requirement is gone.

> **go.mod:** the manifest file at a module's root listing its module path, Go language version, and required dependencies.

> **go.sum:** a lock file storing cryptographic hashes of every downloaded module version so builds stay verifiable.

## Reading `go.mod` and `go.sum`

```text
// go.mod
module cornercafe/pos

go 1.27

require (
	github.com/example/helper v1.2.0
)
```

- **`module cornercafe/pos`:** sets the import prefix for every subpackage inside this repository (`cornercafe/pos/menu`, `cornercafe/pos/internal/tax`).
- **`go 1.27`:** records the minimum Go language semantics the module targets.
- **`require`:** lists direct (and indirect, marked `// indirect`) dependency versions chosen using **Minimal Version Selection (MVS)**—Go picks the oldest version satisfying every `go.mod` constraint rather than silently upgrading to the newest minor release.

Always commit **both** `go.mod` and `go.sum` to version control so teammates and CI get identical verified code.

## Managing dependencies

| Command | What it does |
|---|---|
| `go get example.com/pkg@v1.4.2` | Adds or updates a dependency to a specific version |
| `go get -u ./...` | Upgrades direct and indirect dependencies to latest minor/patch versions |
| `go mod tidy` | Adds missing imports to `go.mod` and removes unused ones |
| `go mod verify` | Confirms cached downloads match `go.sum` hashes |

> **You might think:** You can delete an unused `require` line from `go.mod` by hand and be done.
>
> **Actually:** Run `go mod tidy` instead—it updates both `go.mod` and `go.sum` cleanly and ensures transitive requirements stay consistent.

In **Go 1.25+**, `go.mod` also supports an `ignore` directive to skip non-Go directories (such as large build-output folders) during package pattern walks like `./...`.

## Try it

**Step 1.** Inside a new folder `pos`, run `go mod init cornercafe/pos`.

**Step 2.** Add `menu/menu.go` and `cmd/pos/main.go` from lesson 8.1 and run `go run ./cmd/pos`.

**Step 3.** Run `go mod tidy` and `go list ./...` to see Go list every package inside `cornercafe/pos`.

## Common mistakes

- **Omitting `go.sum` from Git.** Leaving `go.sum` untracked loses cryptographic verification across builds. Always commit both `go.mod` and `go.sum`.
- **Importing a package by relative path (`import "./menu"`).** Go modules forbid relative imports; always import from the module path (`"cornercafe/pos/menu"`).
- **Editing `go.mod` with stale requirements after deleting code.** Run `go mod tidy` regularly before committing to keep `go.mod` and `go.sum` accurate.

## Recap

- `go.mod` defines the module import root, Go version, and minimum required dependency versions.
- `go.sum` verifies dependency checksums for repeatable builds; commit both files.
- Use `go get pkg@version` to add or pin dependencies and `go mod tidy` to prune unused ones.
- Always import internal subpackages using the full module path prefix (`cornercafe/pos/...`).

**You can now manage Go modules and dependencies cleanly.** Next, lesson 8.3 shows how real Go projects organize directories with `cmd/` and `internal/`.
