---
name: Extension & Worker Testing
description: Use when writing or running tests for the extension or Worker — Vitest unit tests for pure logic, Playwright e2e loading the unpacked WXT extension, mocking the translate endpoint, and Workers pool tests.
---

# Extension & Worker testing

## What to test where

| Layer | Tool | Examples |
| --- | --- | --- |
| Pure extension logic | Vitest (node env) | word/selection parsing, context extraction, mode selection, response validation, history schema, cache keys, error-code mapping |
| Extension UI/content | Playwright e2e on a fixture page | click word → popup appears → translation shown; select phrase → popup; history persisted; popup dismissed with Esc; error + retry |
| Worker | `@cloudflare/vitest-pool-workers` | `/health`, `/translate` validation, mocked AI call, invalid model JSON, timeout, cache key completeness, rate limit, CORS preflight |

Keep the Worker's AI call behind a small injectable function (`runAI(messages)`) so unit tests mock it; test the pipeline deterministically. The real model is evaluated by `evals/run.mjs` (architect-owned), not by unit tests.

## Extension unit tests

- Put pure logic in `extension/utils/` with explicit imports (no WXT auto-imports inside those modules), so `npx vitest run` works without the WXT runtime.
- Mock `chrome.*` APIs only where needed; prefer keeping logic that touches `chrome.storage`/messaging thin.

## Playwright e2e with the real extension

- Build first: `cd extension && npx wxt build` → `.output/chrome-mv3`.
- Launch Chromium with a persistent context and the unpacked extension loaded; see `references/playwright-extension.md` for the exact recipe (flags, getting the extension ID from the service worker).
- Serve a fixture page with a local HTTP server (not `file://`) so content scripts match normally.
- Mock the Worker: either route-intercept the Worker URL in the service worker context or set the extension's endpoint setting to a local mock HTTP server started by the test. The fixture page can contain words, sentences, paragraphs, a Vietnamese sentence, and an injection string.
- Assertions to cover for changed UI paths: popup visible near the selection, loading state, translated text (not HTML), error + retry, dismiss on Esc/outside click, popup doesn't alter page DOM outside its host, history entry written.
- Screenshots/videos on failure; keep the test suite small and stable.

## Worker tests

- `cd worker && npx vitest run` with `@cloudflare/vitest-pool-workers` configured in `vitest.config.ts`.
- Use `SELF.fetch("http://example.com/translate", ...)` and mock the AI binding/`runAI`; cover error envelopes and CORS headers.
- For the end-to-end model path, rely on `node evals/run.mjs` (starts/stops its own `wrangler dev`, waits for `/health`).

## Commands recap

- Extension: `npx tsc --noEmit`, `npx vitest run`, `npx wxt build`, `npx playwright test` (if configured).
- Worker: `npx tsc --noEmit`, `npx vitest run`, `npx wrangler dev` smoke test.
- Eval harness: `node evals/run.mjs` (from repo root; architect runs `--save-baseline`).

## Rules

- Tests must not log selected text or translations in CI logs.
- Do not weaken eval cases/thresholds or skip tests to make a change pass — report failures.
- If a test depends on a live external service, mock it or mark it clearly; the eval harness is the only place that calls real Workers AI.
