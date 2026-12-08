---
slug: database-sql
title: "SQL databases with database/sql"
topic: debugging-and-capstone
kind: task
summary: "Query SQL databases cleanly with database/sql: connection pools, parameterized QueryContext, defer rows.Close(), and rows.Err()."
goal: "Configure sql.DB connection pools, run parameterized context queries safely, and close rows without leaking connections."
requires: [debugging-go-programs]
aliases: []
api: ["sql.DB", "db.QueryContext", "rows.Err"]
tags: [database, sql, context, production]
related: [debugging-go-programs, project-cafe-health-checker]
---
## Why you need it

> **Key idea:** **`*sql.DB`** is already a **concurrency-safe connection pool**—open it once at startup, always pass **`ctx`** with parameterized `?`/`$1` queries, and check **`rows.Err()`**.

Corner Café stores drink catalogs and daily order records in a relational database (PostgreSQL, SQLite, or MySQL). Go's standard `database/sql` package provides one uniform query API, while third-party drivers plug in cleanly via blank imports (`import _ "driver"`).

Knowing how `*sql.DB` manages pools, prevents SQL injection, and releases rows avoids connection-exhaustion outages in production.

> **Connection pool:** a managed cache of reusable database connections maintained automatically by `*sql.DB` across concurrent goroutines.

## Pool configuration and safe `QueryContext`

Create **one** `*sql.DB` per database in `main` (`sql.Open` validates arguments lazily; call `db.PingContext(ctx)` to test connectivity immediately). Configure pool limits and always use `QueryContext`, `defer rows.Close()`, and `rows.Err()`:

```go
// repo.go
package dbsql

import (
	"context"
	"database/sql"
	"time"
)

type Drink struct {
	Name       string
	PriceCents int
}

func ConfigurePool(db *sql.DB) {
	db.SetMaxOpenConns(25)
	db.SetMaxIdleConns(10)
	db.SetConnMaxLifetime(5 * time.Minute)
}
```

```go
// repo.go (continued)
func ListDrinks(ctx context.Context, db *sql.DB, minCents int) ([]Drink, error) {
	rows, err := db.QueryContext(ctx, "SELECT name, price_cents FROM drinks WHERE price_cents >= ?", minCents)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []Drink
	for rows.Next() {
		var d Drink
		if err := rows.Scan(&d.Name, &d.PriceCents); err != nil {
			return nil, err
		}
		out = append(out, d)
	}
	return out, rows.Err()
}
```

Notice the placeholder `?` (SQLite/MySQL; PostgreSQL drivers use `$1`, `$2`). Never build SQL queries with `fmt.Sprintf`—parameterized placeholders prevent SQL injection.

| Task | `database/sql` method | Rule |
|---|---|---|
| Single row (`SELECT ... LIMIT 1`) | `db.QueryRowContext(ctx, sql, args...).Scan(&v)` | Returns `sql.ErrNoRows` when absent |
| Multiple rows | `db.QueryContext(ctx, sql, args...)` | `defer rows.Close()` and return `rows.Err()` |
| `INSERT` / `UPDATE` / `DELETE` | `db.ExecContext(ctx, sql, args...)` | Returns `(sql.Result, error)` |
| Atomic multi-step writes | `tx, err := db.BeginTx(ctx, nil)` | `defer tx.Rollback()` then `tx.Commit()` |

> **You might think:** Opening and closing `sql.Open(...)` inside every HTTP handler keeps database connections tidy.
>
> **Actually:** `sql.Open` allocates a whole connection pool! Open `*sql.DB` **once** at startup and share that pool across all handlers (calling `defer db.Close()` only on shutdown).

## Try it

**Step 1.** Create a `dbsql` module, save both `repo.go` blocks into `repo.go`, and verify it compiles cleanly with `go vet .`.

**Step 2.** Write a unit test using Go's `database/sql/driver` stub (or a local SQLite/Postgres driver in real projects) that calls `ListDrinks(t.Context(), db, 400)` and asserts `"Oat Latte"` (`475`) is returned cleanly.

**Step 3.** Run `go test -v .` to confirm `TestListDrinks` passes.

## Common mistakes

- **Formatting user input into SQL with `fmt.Sprintf`.** String interpolation creates SQL injection vulnerabilities. Always pass user values as query arguments (`?` or `$1`).
- **Forgetting `defer rows.Close()` or `rows.Err()`.** Unclosed `rows` hold database pool connections open until timeout, and omitting `rows.Err()` silently hides mid-stream network errors.
- **Calling `sql.Open` per request instead of once at startup.** Sharing one `*sql.DB` lets Go reuse pooled connections safely across goroutines.

## Recap

- Open `*sql.DB` once at startup and tune `SetMaxOpenConns`, `SetMaxIdleConns`, and `SetConnMaxLifetime`.
- Always pass `ctx` (`QueryContext`, `ExecContext`, `BeginTx`) and parameterized query arguments (`?` or `$1`).
- Always write `defer rows.Close()` after checking `err != nil` and return `rows.Err()` after the loop.
- Use `tx, err := db.BeginTx(ctx, nil)` with `defer tx.Rollback()` for multi-statement transactions.

**You can now query SQL databases safely in Go.** Next, lesson 20.3 finishes the course with the Corner Café concurrent health checker capstone CLI.
