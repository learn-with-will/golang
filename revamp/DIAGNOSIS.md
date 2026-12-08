# Diagnosis: Go (Golang) Course (Pre-Revamp Audit)

Audited on 2026-12-08 against `golang/` (`origin/main` at commit `6c80874`).

## Quantitative Snapshot
- **Architecture:** Standalone React + Vite + TypeScript app (`src/`, `public/`, `scripts/`, `package.json`) instead of the shared content-only `course-shell`.
- **Format:** 24 flat monolithic lessons (`8` beginner, `8` intermediate, `8` advanced) with no chapter hierarchy, no tracks beyond a level tag, no glossary, and no interactive diagrams.
- **Lessons:** 24 lessons, `47,295` total words, avg `1,971` words (min `1,843`, max `2,173`), `498` claimed minutes (~8.3 hours), while the Learning Portal card advertises `40` hours.
- **Kinds & Structure:** Every lesson uses a rigid 14-section academic outline (*Learning Objectives*, *Why It Matters*, *Concept Explanation*, *Key Terminology*, *Options and Trade-offs*, *Worked Example*, *Real World Analogy*, *Examples*, *Common Mistakes*, *Best Practices*, *Summary*, *Flash Cards*, *Exercises*, *Further Reading*). Zero `troubleshoot` ("Fix it") lessons and only 1 capstone project (lesson 24).
- **Quiz bank:** `144` questions across 24 files (`74` `single-choice`, `23` `multiple-choice`, `24` `fill-blank`, `18` `match-pair`, `5` `ordering`).

## Key Problems Found
1. **Standalone app maintenance overhead:** Carries its own Vite/React router, Prism bundler, progress store, and validation scripts instead of using `learn-with-will/course-shell`.
2. **100% quiz answer-position bias + raw backticks:** `74 / 74` (`100%`) `single-choice` answers are `"a"`. `22 / 23` `multiple-choice` answers are `["a","b","c"]` (and `1 / 23` is `["a","b","d"]`). `70 / 144` questions contain raw Markdown backticks rendered literally in quiz UI.
3. **Monolithic ~2,000-word lessons with disconnected examples:** Readers face 14 mandatory sections per lesson before seeing a small focused task, and examples jump between unrelated domains instead of building one cohesive setting.
4. **Modern Go gaps:** Written before Go 1.23–1.27 additions (`iter` range-over-func, `os.Root`, `encoding/json` `omitzero` and `encoding/json/v2`, `testing.B.Loop()`, `testing.T.Context()`, `sync.WaitGroup.Go`, `testing/synctest`, `errors.AsType`, `new(expr)`, Go 1.27 generic methods on concrete types, `database/sql`).
5. **No glossary or stepped visual diagrams:** Terms are not mapped to first-use lessons, and execution/concurrency flows lack interactive stepped diagrams.
