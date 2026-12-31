---
name: Chrome Web Store Release
description: Use when packaging or releasing the extension — version bump, wxt zip/submit, Chrome Web Store listing, permission justifications, privacy practices, changelog.
---

# Chrome Web Store release (later stage — prepare only when asked)

## Pre-flight

- Version bumped in `extension/wxt.config.ts` / `package.json` (semver); changelog entry written.
- `cd extension && npx wxt build && npx wxt zip` succeeds; inspect the zip: no `.env`, no `.dev.vars`, no source maps unless intended, no test fixtures.
- Run `skills/chrome-extension-mv3/references/mv3-checklist.md`; no secret anywhere in the bundle.
- `docs/spec` and eval thresholds met; final eval report attached.
- Privacy: history stays in `chrome.storage.local` on the user's machine; selected text/context is sent to the project Worker and Workers AI only to produce the translation. No analytics unless the user approved. Write this into the store privacy practices and a short privacy policy.

## Store listing basics

- Single purpose: translate English words/phrases/sentences/paragraphs selected on web pages into Vietnamese.
- Permission justifications: `storage` (history/settings); host permission for the Worker origin (backend calls); content script matches (show popup on pages where the user selects text). Keep `matches` as narrow as the product allows.
- Screenshots (1280x800 or 640x400), small promo tile if published, description in Vietnamese + English.
- Data usage disclosures: "website content" (selected text + context) is sent to the translation backend; not sold; not used for unrelated purposes.

## Submission

- `npx wxt submit` needs Chrome Web Store credentials via env vars — this touches production, so it requires explicit user approval (permission `ask`).
- Tag the release in git; keep the eval baseline and results for the released prompt/model version.
