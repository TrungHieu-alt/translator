---
description: Run the relevant tests (extension, Worker, eval harness) and report failures without editing files
agent: general
subagent: true
---

Run the relevant tests for: $ARGUMENTS

Where to look (use what exists in the repo):
- `extension/`: `npx tsc --noEmit`, `npx vitest run`, `npx wxt build`
- `worker/`: `npx tsc --noEmit`, `npx vitest run`
- eval harness (from repo root): `node evals/run.mjs`

Rules: do not edit any files; do not run deploy/push/secret commands; do not install global packages. Report the commands run, pass/fail, and failure details with file references. If a toolchain or script does not exist yet, report that instead of building it.
