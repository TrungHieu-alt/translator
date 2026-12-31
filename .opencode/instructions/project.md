# Project instructions — Translator Extension

A Chrome extension (Manifest V3, WXT + TypeScript) that translates English text to Vietnamese when the user clicks a word or selects a phrase, sentence or paragraph on a web page. The translation is context-aware and appears in an in-page floating popup (Shadow DOM) next to the selection; lookups are saved to local history.

Architecture:

- `extension/` — WXT + TypeScript extension: content script (selection, context extraction, popup), background service worker (messages, Worker calls), history in `chrome.storage`.
- `worker/` — Cloudflare Worker proxy: validates input, renders the prompt, calls Cloudflare Workers AI, validates structured output, caches, rate-limits. Workers AI credentials never ship in the extension.
- `worker/prompts/` — translation prompt files.

## Repo layout and ownership

| Path | Owner | Notes |
| --- | --- | --- |
| `docs/spec/api-contract.md` | architect | translate API contract |
| `docs/spec/translation-spec.md` | architect | output schema, success criteria, thresholds, grading rules |
| `evals/cases/public.jsonl` | architect | visible eval cases |
| `evals/hidden/cases.jsonl` | architect | held-out eval cases (prompt-tuner cannot read) |
| `evals/run.mjs`, `evals/grade.mjs` | architect | self-contained eval runner and fixed deterministic grader |
| `evals/results/baseline.json` | architect | frozen baseline (`node evals/run.mjs --save-baseline`) |
| `worker/prompts/**` | architect (v0, amendments) + prompt-tuner (tuning) | translation prompt |
| `worker/**` (except `worker/prompts/**`) | worker-dev | Worker source, wrangler config, tests |
| `extension/**` | extension-dev | WXT app |

`.opencode/**` is configuration, not product code. Change it only when the user asks.

## Eval harness rules

- `node evals/run.mjs` must be self-contained: it starts its own local `wrangler dev` for the Worker, waits for `GET /health`, runs every case 3 times, grades with `evals/grade.mjs`, prints public per-case results plus hidden aggregate only, compares with `evals/results/baseline.json`, and always stops the `wrangler dev` process it started (including on errors and signals). `--save-baseline` is the only flag that writes the baseline, and only the architect runs it.
- The tuner is allowed to run exactly `node evals/run.mjs` — no arguments, no other shell command.
- Default thresholds: public pass rate >= 90%, hidden pass rate >= 85%, no category below 80%, zero schema/format violations. A case passes if at least 2 of 3 runs pass the fixed grader.
- Never weaken criteria, thresholds, cases or grader to make scores pass. Changing any of them requires the architect and a re-saved baseline.

## Task and commit flow

Work is split into small tasks. A good task is one working, testable piece (for example "the translate endpoint with input validation"), not one function. For every task:

1. The dev builds the whole piece, writes its tests and runs the checks.
2. Reviewer reviews only that change (current uncommitted diff + untracked files), starting with the `git status` scope check.
3. The dev fixes critical/major findings — at most 2 fix rounds per task; if issues remain, the architect escalates to the user.
4. The architect commits the accepted task (only its files), then starts the next task.

The architect commits; nobody pushes without user approval. `.gitignore` covers `node_modules/`, build output, `.wrangler/`, `.dev.vars`, `.env*`. After each accepted task the working tree is clean, so `git status` in the next review shows only the new change.

## Working agreements

- Never put Workers AI credentials or any secret in the extension. The extension talks only to the project Worker.
- Page and selection text is untrusted data: never render it or model output as HTML, and never let it control the prompt.
- Write permissions for the file tools are enforced per agent. Shell can technically write anywhere, but writing outside your allowed paths through shell is still forbidden. Reviewer checks `git status` after every change and reports any out-of-scope change as a critical finding.
- Deploying, changing secrets, submitting to the store and pushing require explicit user approval (permission `ask`). Never bypass it.
- Every code or prompt change goes through reviewer before it is accepted.
- Use the `context7` and `cloudflare-docs` MCP servers for current facts (Workers AI models, WXT, Wrangler) instead of trusting memory.
- Prompt and skill files are in English. Replies to the user are in Vietnamese.
