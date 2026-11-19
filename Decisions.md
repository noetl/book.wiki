# Decisions

| Date | Decision | By | Where recorded |
|---|---|---|---|
| 2026-11-13 | The book is an mdBook in `noetl/book`, registered in ai-meta as `repos/book` | owner | ai-meta#563, ai-meta#564 |
| 2026-11-13 | Pedagogy: Rust Book structure + Brown CEL interactive layer (quizzes, checkpoints, trace visualization) | owner | BOOK-PLAN §2 |
| 2026-11-13 | Spec-driven with GitHub Spec Kit; spec is repo-canonical (`specs/001-noetl-book/`), the wiki Spec page is its front door | owner (accepted) | CONTRIBUTING §2, book#52 |
| 2026-11-13 | Constitution v1.0.0 ratified | owner (via Phase 0 request) | `.specify/memory/constitution.md` |

## Open (owner) — tracked in [#51](https://github.com/noetl/book/issues/51)

From BOOK-PLAN §9:
1. Hosting: where the book is published.
2. License for the book text.
3. Quiz telemetry: none, or anonymous?
4. ~~Ch. 26 quantum-readiness case study: its source repo is private. Sanitize it or swap it?~~ **Decided 2026-11-17 (owner): swap.** Ch. 26 is the public `noetl/quantum` case study ([#97](https://github.com/noetl/book/issues/97), REAL, project level only); the private study is retired ([#36](https://github.com/noetl/book/issues/36), not planned). Part X closes to 33–35. Change: [book#101](https://github.com/noetl/book/pull/101).
5. Edge runner scope: add an `http` host to the in-browser runner?
