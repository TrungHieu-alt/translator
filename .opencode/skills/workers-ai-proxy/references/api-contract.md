# Translate API contract (working draft)

> Canonical, final version: `docs/spec/api-contract.md` (owned by the architect). This draft is the starting point; if they differ, the architect's file wins.

Base URL: the deployed Worker URL (configured in the extension settings). Content-Type: `application/json`.

## `GET /health`

Readiness probe used by `evals/run.mjs` and the extension settings check.

```json
200 OK
{ "ok": true, "version": "string (optional)" }
```

## `POST /translate`

### Request

```json
{
  "text": "run",
  "context": "I run every morning before work.",
  "mode": "word"
}
```

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `text` | string | yes | trimmed, non-empty. Max lengths: `word` 100, `phrase` 300, `sentence` 1000, `paragraph` 4000 characters (architect may adjust). |
| `context` | string | no | surrounding sentence / page context, max 1500 characters. |
| `mode` | string | yes | `word` \| `phrase` \| `sentence` \| `paragraph`. |

`mode` semantics:
- `word` / `phrase` → lexical lookup: Vietnamese meaning(s) for this text in this context, plus IPA / part of speech / examples for `word` when available.
- `sentence` / `paragraph` → natural Vietnamese translation, preserving line breaks/structure for paragraphs.

### Success response `200`

```json
{
  "kind": "lexical",
  "sourceText": "run",
  "sourceLang": "en",
  "targetLang": "vi",
  "translation": "chạy",
  "lexical": {
    "lemma": "run",
    "ipa": "/rʌn/",
    "partOfSpeech": ["verb"],
    "meanings": [
      { "vi": "chạy", "note": "chạy bộ", "example": "I run every morning.", "exampleVi": "Tôi chạy bộ mỗi sáng." }
    ],
    "synonyms": ["jog", "sprint"]
  },
  "notes": null,
  "meta": { "model": "@cf/...", "promptVersion": "v0", "cached": false }
}
```

- `kind`: `"lexical"` for `word`/`phrase`, `"translation"` for `sentence`/`paragraph`.
- `translation`: concise Vietnamese gloss for lexical, full Vietnamese translation for sentence/paragraph.
- `lexical`: object for lexical mode; `null` for sentence/paragraph.
- `notes`: optional short usage note (idiom, register, context), else `null`.
- `meta.cached`: whether the response came from cache.

### Error response

```json
{ "error": { "code": "invalid_request", "message": "Human-readable, no secrets or upstream internals." } }
```

| HTTP | `error.code` | When |
| --- | --- | --- |
| 400 | `invalid_request` | bad JSON, missing/invalid fields, unsupported mode |
| 413 | `text_too_long` | text or context over max length |
| 429 | `rate_limited` | per-client limit exceeded |
| 502 | `upstream_error` | Workers AI failed or returned invalid output after retry |
| 504 | `timeout` | model call timed out |

## CORS

- Allowed origin: the extension origin (`chrome-extension://<extension-id>`) from Worker config. Not `*` unless the architect approves.
- Methods: `POST`, `OPTIONS` (and `GET` for `/health` if called from the extension).
- Headers: `Content-Type`.
