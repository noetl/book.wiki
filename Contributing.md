# Contributing

> Summary. The binding version is
> [`CONTRIBUTING.md`](https://github.com/noetl/book/blob/main/CONTRIBUTING.md); agents also load
> [`AGENTS.md`](https://github.com/noetl/book/blob/main/AGENTS.md).

- **Spec-driven** with [GitHub Spec Kit](https://github.com/github/spec-kit):
  `uv tool install specify-cli`, then `specify init --here --force
  --integration <agent>` (once per repo). The spec is in
  `specs/001-noetl-book/` and the constitution in
  `.specify/memory/constitution.md`. Write against each chapter's
  acceptance criteria, and update the spec in the same PR when reality
  changes. Front door: [Spec](Spec). It is initialised and merged; the
  issues are #3–#51.
- **One issue per chapter or task**, labelled type / part / badge /
  phase, with `needs-verification`, `owner-decision` and `agent-ok`
  flags. Status: Todo → In progress → In review (PR) → Done. The issue is
  the source of truth; [Assignments](Assignments) mirrors it.
- **Wiki = coordination** (this space). **Repo = published content and
  anything binding.**

## Rules for AI agents (short form)

1. Never label TARGET as REAL. Verify each REAL claim against code at a
   named release and cite it.
2. Read the spec, the issue and this wiki's Style Guide and Decisions
   before writing. Update the spec and issue when scope changes.
3. One issue, one branch, one PR. Never push to `main`.
4. Run `mdbook build`, the linkcheck and the examples.
5. Record status on the issue and on [Assignments](Assignments).
6. Public repo: no secrets, internal hostnames or project IDs.

**The loop:** sync → claim → verify → draft → check → PR → record →
next. The copy-paste **agent brief** is in
[`CONTRIBUTING.md` §5](https://github.com/noetl/book/blob/main/CONTRIBUTING.md#5-rules-for-ai-agents).
