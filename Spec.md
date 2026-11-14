# Spec

The book's spec is managed with [GitHub Spec Kit](https://github.com/github/spec-kit)
(v1.4.0, initialised for Claude Code). It lives **in the repo**, so it is
versioned, reviewed in PRs and readable by agents. This page is its
front door.

| Artifact | Path | What it holds |
|---|---|---|
| Constitution v1.0.0 | [`.specify/memory/constitution.md`](https://github.com/noetl/book/blob/main/.specify/memory/constitution.md) | The non-negotiables: honesty badges, verify before REAL, spec-driven, one issue/one PR, checks are gates, record status back, public by default, sources over memory |
| Spec | [`specs/001-noetl-book/spec.md`](https://github.com/noetl/book/blob/main/specs/001-noetl-book/spec.md) | Scope, audience, user stories, FRs, the book-wide [CH-ALL](https://github.com/noetl/book/blob/main/specs/001-noetl-book/spec.md#ch-all) criteria, and acceptance criteria for all 48 items |
| Plan | [`plan.md`](https://github.com/noetl/book/blob/main/specs/001-noetl-book/plan.md) | Technical context + constitution check (pedagogy stays in BOOK-PLAN) |
| Tasks | [`tasks.md`](https://github.com/noetl/book/blob/main/specs/001-noetl-book/tasks.md) | One task per issue, by phase |

**Status (2026-11-13):** ratified and merged ([book#52](https://github.com/noetl/book/pull/52)).
P0–P2 items are **Specified**. Later-phase items are **Drafts**: refine
them with `/speckit-clarify` in a spec PR before starting.

Each item has an anchor: `spec.md#ch-04`, `#t-01`, `#ap-a`, …. Every
issue links its own anchor.

## Changing the spec

Discuss here or on an issue labelled `type:spec`. A change counts only
once it is merged into `specs/`, with the matching ROADMAP, BOOK-PLAN
and issue updates in the same PR (constitution III). Run
`/speckit-analyze` before opening the PR.
