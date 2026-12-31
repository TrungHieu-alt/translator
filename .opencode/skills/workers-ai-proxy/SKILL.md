---
name: Cloudflare Worker + Workers AI Proxy
description: Use when building or changing the Cloudflare Worker proxy that calls Workers AI — wrangler config, AI binding, translate endpoint, prompt rendering, validation, caching, rate limits, CORS, secrets, local dev and tests.
---

# Cloudflare Worker + Workers AI proxy

Code under `worker/`. The Worker is the only place that talks to Workers AI; the extension never holds Workers AI credentials.

## Current facts first

Model IDs, limits, parameter support (e.g. `response_format` / JSON schema / structured output) and response shapes change. Check the `cloudflare-docs` MCP server (and `context7`) before choosing a model or parameter. Do not trust model names from memory.

## Wrangler setup

- `worker/wrangler.jsonc`: `name`, `main`, `compatibility_date`, `ai: { "binding": "AI" }`, vars for non-secret config (e.g. allowed extension origin, cache TTL, rate-limit values), `observability` if useful.
- Local secrets in `worker/.dev.vars` (gitignored; never printed/committed). Production secrets with `wrangler secret put` — this requires user approval (permission `ask`).
- `wrangler types` generates `Env` types; commit the generated worker types if the team does.
- `npx wrangler dev` must start the Worker from `worker/` with the default config and port and answer `GET /health`. The architect's `evals/run.mjs` starts and stops its own `wrangler dev` and polls `/health`.

## Endpoints (see `references/api-contract.md`)

- `GET /health` → `200 { "ok": true }` — used by the eval runner for readiness.
- `POST /translate` → validate request, call Workers AI, return the contract response.
- `OPTIONS` preflight with CORS headers restricted to the extension origin from config (never `*` unless the architect approved it). Only allow the methods and headers actually used.

## Request pipeline

1. **Validate**: JSON body parses; `text` non-empty and within max length for the mode; `context` optional and capped; `mode` in `word|phrase|sentence|paragraph`; reject early with a typed error code.
2. **Cache lookup** (if the design uses caching): key = SHA-256 over canonical JSON of everything that affects output — `text`, `context`, `mode`, model, prompt version. Never cache errors. Use Cache API or KV; define TTL per mode.
3. **Rate limit** (per design): per-client key (extension ID / IP as specified); return `429 rate_limited` with a `Retry-After` hint if applicable.
4. **Render prompt**: load `worker/prompts/translate.md` (bundled as text, or per the Worker build setup). Insert user text and context as data — do not treat them as template syntax or replace them into a regex; put them inside data delimiters with the system rules. Do not rewrite prompt wording; the prompt is owned by the architect/prompt-tuner.
5. **Call Workers AI**: `env.AI.run(model, { messages, ... })`. Wrap the call with a timeout (Promise race) and a small bounded retry for transient failures. Verify the actual response field (`response`, tool calls, or structured field) for the chosen model in the docs.
6. **Parse + validate output**: model output can contain markdown fences or stray text. Prefer a structured-output mode if the model supports it; otherwise extract the first JSON object and validate it against the schema in `docs/spec/translation-spec.md`. On invalid JSON, one repair attempt at most, then `502 upstream_error`.
7. **Respond**: map model output to the API contract, include `meta` (model, prompt version, cached flag). Do not leak raw model output or upstream error details to the client.

## Safety and privacy

- Body size limit before parsing (e.g. reject > contract max). Text and context are untrusted data: they appear only inside data delimiters in the prompt.
- Never log full user text, context or translations by default. Log shape, latency, error codes, model name, token usage.
- CORS origin from `env`/vars, not hard-coded wildcard.
- Error responses use the contract error envelope: `{ "error": { "code": "...", "message": "..." } }`.

## Testing

- Unit-test the pipeline with the AI call behind a small dependency (e.g. `runAI(messages)` injected into the handler) so tests mock it; `@cloudflare/vitest-pool-workers` for Worker-level tests (`SELF.fetch` for `/health`, `/translate`; `env` from `cloudflare:test`).
- Cover: valid word/phrase/sentence/paragraph, invalid JSON, missing fields, over-length text, upstream timeout, upstream invalid JSON, cache hit/miss (key changes when text/context/mode/model/prompt version changes), CORS preflight, rate-limit path.
- `cd worker && npx vitest run`, `npx tsc --noEmit`, `npx wrangler dev` smoke test.
- Deploy/secrets require explicit user approval.

## Contract reference

`references/api-contract.md` is the working draft. The canonical contract is `docs/spec/api-contract.md`, owned by the architect — implement that; raise discrepancies instead of changing shapes locally.
