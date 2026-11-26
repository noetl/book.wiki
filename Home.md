# The NoETL Book — wiki

This wiki is the book's **coordination space**: who is working on what,
the style guide, decisions, and discussion. The book itself (chapters,
quizzes, examples) and its spec live in the
[repo](https://github.com/noetl/book) and change only through PRs.

> 2026-11-13: the skeleton, roadmap, workflow and spec are merged
> ([#1](https://github.com/noetl/book/pull/1), [#2](https://github.com/noetl/book/pull/2),
> [#52](https://github.com/noetl/book/pull/52)). Every chapter and task has an issue
> (#3–#51). **To start, pick an `agent-ok` issue from [Assignments](Assignments).**

## Start here

| If you want to… | Go to |
|---|---|
| See the whole arc of the book and what's ready to write | [Roadmap](Roadmap) (summary) · [`docs/ROADMAP.md`](https://github.com/noetl/book/blob/main/docs/ROADMAP.md) (canonical) |
| Contribute, or set up your AI agent to contribute | [Contributing](Contributing) · [`CONTRIBUTING.md`](https://github.com/noetl/book/blob/main/CONTRIBUTING.md) |
| Read the spec | [Spec](Spec) |
| See who holds which chapter | [Assignments](Assignments) |
| Check writing conventions | [Style Guide](Style-Guide) |
| See decisions and open questions | [Decisions](Decisions) |
| Understand the pedagogy and per-chapter goals | [`docs/BOOK-PLAN.md`](https://github.com/noetl/book/blob/main/docs/BOOK-PLAN.md) |
| See the table of contents | [`src/SUMMARY.md`](https://github.com/noetl/book/blob/main/src/SUMMARY.md) |

## The book at a glance

| Part | Chapters | Status | Phase |
|---|---|---|---|
| I Getting Started | 1 Getting Started · 2 Project: first playbook | REAL | P2 |
| II The Model | 3 What NoETL Is · 4 Anatomy · 5 Tools · 6 Control Flow · 7 Sub-Playbooks | REAL | P1 (7: P2) |
| III The Three Runtimes | 8 Local · 9 Daemon · 10 Distributed · 11 Choosing a runtime, and when not to use NoETL · 12 Project: distributed | REAL | P2–P3 (11.1–11.7: P5) |
| IV The Substrate: EHDB and ehgraph | 13 EHDB · 14 State substrate · 15 ehgraph *(7-section outline in review, [book#109](https://github.com/noetl/book/pull/109))* | REAL / TARGET / PARTIAL | P4 / P7 / P5 |
| V Distribution | 16 Catalog · 17 Cross-instance | PARTIAL | P5 |
| VI Interop & Concurrency | 18 MCP & Agents · 19 Project: MCP + agent · 20 Coroutines | REAL / REAL / TARGET | P5 / P5 / P7 |
| VII Resources & Performance | 21 Resource Model · 22 Overhead · 23 WASM at the Edge · 24 Project: edge | REAL / PARTIAL / PARTIAL / PARTIAL | P4 / P4 / P6 / P6 |
| VIII Applied | 25 Bot Fleets · 26 Case study: quantum pipeline on the local runtime (`noetl/quantum`) | PARTIAL / REAL | P7 / P5 |
| IX Operations | 27 Deployment · 28 Releases · 29 Rollout · 30 Observability · 31 Credentials · 32 Representation drift | REAL | P4 (32: P7) |
| X In Practice: Case Studies | 33 Travel playbooks · 34 Auth · 35 Standing up the platform | REAL / PARTIAL / PARTIAL | P5 |
| XI Data Pipelines: Lineage, Governance and Mesh | 36 Data lineage · 37 Data governance · 38 Data mesh | PARTIAL | P5 |

**REAL** = shipped; **PARTIAL** = partly shipped, or behind an off flag;
**TARGET** = designed, not built. **Ready to write now:** Phases P0–P2
(tooling, Part II, Part I, local runtime).

Tracking: [noetl/ai-meta#563](https://github.com/noetl/ai-meta/issues/563).

## Progress

**82 of 175 pages written** (see the generated [status ledger](https://github.com/noetl/book/blob/main/src/appendix-05-status-ledger.md)).
Merged: P0 tooling (CI, example runner, quizzes, generated Appendices A–D), Part I (Ch. 1–2), Part II Ch. 4–7, Part III Ch. 8, 9, 11, How to Read, Introduction, Appendices A, B, E, F, G, H.
**Ch. 3 landed** ([book#64](https://github.com/noetl/book/pull/64), 2026-11-15): 3.4 is PARTIAL. EHDB-only internal catalog is the target; Postgres by default at server v3.161.2 ([#51](https://github.com/noetl/book/issues/51)).
**P4 operations:** Ch. 30 ([book#86](https://github.com/noetl/book/pull/86)) merged 2026-11-15.
**P4 operations:** Ch. 28 ([book#88](https://github.com/noetl/book/pull/88)) merged 2026-11-15.
**P4 operations:** Ch. 27 ([book#90](https://github.com/noetl/book/pull/90)) merged 2026-11-15.
**P4 operations:** Ch. 29 ([book#91](https://github.com/noetl/book/pull/91)) merged 2026-11-15.
**P4 operations:** Ch. 31 ([book#94](https://github.com/noetl/book/pull/94)) merged 2026-11-15; Ch. 13.5 REAL ([book#92](https://github.com/noetl/book/pull/92)).
**Case studies:** Part X merged ([book#100](https://github.com/noetl/book/pull/100)); Ch. 26 is the public quantum study ([book#101](https://github.com/noetl/book/pull/101), merged 2026-11-19; #51 Q4).
**Honest positioning + data pipelines:** outline + samples 11.2 and 36.1 merged 2026-11-20 ([book#107](https://github.com/noetl/book/pull/107), [#106](https://github.com/noetl/book/issues/106)); chapters #102–#105.
**ehgraph (2026-11-26):** Ch. 15 outline + samples 15.1 and 15.3 in review ([book#109](https://github.com/noetl/book/pull/109), [#108](https://github.com/noetl/book/issues/108); chapter [#25](https://github.com/noetl/book/issues/25)). After it merges the book is 84 of 179 pages.
Next phase: P3 (Ch. 10, 12, trace visualizer).

_Last refreshed: 
