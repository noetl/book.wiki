# Roadmap (summary)

> Mirror of [`docs/ROADMAP.md`](https://github.com/noetl/book/blob/main/docs/ROADMAP.md), which is
> **canonical**. It has one paragraph per chapter. If this page and the
> repo disagree, the repo is right; fix this page.
> Last synced: 2026-11-17.

## Phases

| Phase | Focus | Ready? |
|---|---|---|
| P0 | Tooling: CI, linkcheck, example tests, the spec, labels + one issue per chapter | now |
| P1 | Ch. 3–6, How to Read, Appendices A, B, F | **now** |
| P2 | Ch. 1, 2, 7, 8, 9, 11, Introduction | **now** |
| P3 | Ch. 10, 12 + the `noetl-trace` visualizer | now (needs P0 CI + kind) |
| P4 | Ch. 13, 21, 22 (measurements), 27–31, Appendices C, D | now |
| P5 | Ch. 15–19, 20.1; case studies Ch. 33–36 | now, with care over flag states |
| P6 | Ch. 23–24 + the in-browser runner | after the runner exists |
| P7 | Ch. 14, 20, 22.3, 25, 26, 32 | later |

## Parts

- **I Getting Started** (REAL, P2): from nothing to a running playbook;
  the first project chapter.
- **II The Model** (REAL, P1): event sourcing, playbook anatomy, tools,
  control flow, composition. Carries the most myth corrections, so it is
  written first.
- **III The Three Runtimes** (REAL, P2–P3): local (`noetl run`),
  daemon (`noetl subscribe` / `serve`), distributed (gateway → server
  → EHDB bus → KEDA pools); the end-to-end trace.
- **IV EHDB** (REAL / TARGET / PARTIAL): the bus that replaced NATS, the
  move to EHDB as the state substrate (RFC #355), ehgraph.
- **V Distribution** (PARTIAL, P5): the content-addressed catalog,
  pinning, discovery, cross-instance import vs delegate.
- **VI Interop & Concurrency**: MCP and agents (REAL), coroutines (RFC
  #554, TARGET).
- **VII Resources & Performance**: the resource model (REAL), the
  measured per-step overhead and the ranked fixes (PARTIAL), WASM at the
  edge (PARTIAL).
- **VIII Applied** (PARTIAL, P7): bot fleets vs a shared VM;
  quantum-readiness case study (needs owner sign-off).
- **IX Operations** (REAL, P4): deployment, releases, rollout/rollback,
  observability, credentials, keeping knowledge true.
- **X In Practice: Case Studies** (REAL / PARTIAL, P5; outline in
  [book#100](https://github.com/noetl/book/pull/100)): real ecosystem
  projects read at a pinned commit: the travel playbooks, auth
  (deny by default, two roles), the quantum pipeline on the local
  runtime, and standing up the platform.
