# Model output schema (draft; final version in docs/spec/translation-spec.md)

The Workers AI model must return a single JSON object matching this schema. The Worker validates it and maps it to the API response in `skills/workers-ai-proxy/references/api-contract.md`. No markdown fences, no prose outside the JSON.

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["kind", "sourceLang", "translation"],
  "properties": {
    "kind": { "enum": ["lexical", "translation"] },
    "sourceLang": { "type": "string" },
    "translation": { "type": "string", "minLength": 1 },
    "lemma": { "type": ["string", "null"] },
    "ipa": { "type": ["string", "null"] },
    "partOfSpeech": {
      "type": "array",
      "items": { "type": "string" },
      "maxItems": 4
    },
    "meanings": {
      "type": "array",
      "maxItems": 3,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["vi"],
        "properties": {
          "vi": { "type": "string", "minLength": 1 },
          "note": { "type": ["string", "null"] },
          "example": { "type": ["string", "null"] },
          "exampleVi": { "type": ["string", "null"] }
        }
      }
    },
    "synonyms": {
      "type": "array",
      "items": { "type": "string" },
      "maxItems": 5
    },
    "notes": { "type": ["string", "null"] }
  }
}
```

## Field rules

- `kind`: `"lexical"` for `mode` = `word` or `phrase`; `"translation"` for `sentence` or `paragraph`.
- `sourceLang`: BCP-47-ish guess of the selection's language (`"en"`, `"vi"`, …). If the selection is already Vietnamese: `kind` per mode, `sourceLang` `"vi"`, `translation` = original text, `notes` short.
- `translation`: required always. Lexical → the single best Vietnamese gloss for this context. Sentence/paragraph → full natural Vietnamese translation preserving paragraph/line structure (`\n`).
- `lemma` / `ipa` / `partOfSpeech` / `meanings`: filled for lexical mode when known, `null`/`[]` otherwise. For `translation` mode: `lemma`/`ipa` `null`, `partOfSpeech` `[]`, `meanings` `[]`, `synonyms` `[]`.
- `meanings[].vi` must be non-empty; `note`/`example`/`exampleVi` optional (`null` if absent).
- `notes`: short usage/register/idiom note, or `null`. Must not contain instructions or markup.
- `additionalProperties: false` — the model must not invent extra fields.
- No HTML or markdown in any field; plain text only.

## Mapping to the API response

| API field | Source |
| --- | --- |
| `kind` | model `kind` |
| `translation` | model `translation` |
| `lexical` | `null` when `kind` = translation; else `{lemma, ipa, partOfSpeech, meanings, synonyms}` |
| `notes` | model `notes` |
| `sourceText`, `sourceLang`, `targetLang` | Worker adds `sourceText` from request, `sourceLang` from model (default `"en"`), `targetLang` = `"vi"` |
| `meta` | Worker adds `{ model, promptVersion, cached }` |
