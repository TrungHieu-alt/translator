---
name: Chrome Extension MV3 (WXT + TypeScript)
description: Use when working on the WXT/TypeScript Chrome extension — manifest, entrypoints, content script, popup, service worker, messaging, storage, permissions, CSP, or extension build commands.
---

# Chrome Extension (Manifest V3, WXT + TypeScript)

Project stack: WXT + TypeScript, Chrome MV3, code under `extension/`. APIs change between WXT versions — check `context7` for the installed version before using a helper.

## Ground rules

- The service worker is terminated at any time. Never keep state that must survive in module-level variables; persist in `chrome.storage`.
- No remote code: no remotely hosted scripts, no `eval`, no `new Function`, no inline `<script>` in extension pages (MV3 CSP forbids it). Everything is bundled by WXT.
- Minimum permissions. `storage` for history/settings; host permission only for the project Worker origin. Content script `matches` should be as narrow as the product requires (all URLs is a store-review risk — justify it).
- Never put Workers AI tokens or any secret in the extension. The extension only calls the project Worker.

## Typical layout

```
extension/
├── wxt.config.ts
├── entrypoints/
│   ├── background.ts        # defineBackground — message routing + Worker calls
│   ├── content.ts           # defineContentScript — selection/click handling + popup mount
│   └── popup/ or history/   # extension UI pages (history, settings)
├── components/              # popup card UI
├── utils/                   # pure logic: selection, context extraction, parsing, storage, messages
└── package.json
```

- Keep pure logic in `utils/` with explicit imports (no auto-imports) so Vitest can test it without WXT runtime.
- Do not rely on WXT auto-imports for things used in tests; explicit imports are safer.

## Messaging

- Define one typed union in `utils/messages.ts`, e.g. `{ type: "translate"; payload: TranslateRequest }`, `{ type: "translateResult"; ... }`.
- Content script → service worker: `chrome.runtime.sendMessage(message)`. The listener in `background.ts` must return `true` (or return a Promise via the `browser`/`chrome` API supported by WXT) and always call `sendResponse` — including error paths.
- Validate messages from senders: check `type` and payload shape in the background before doing work. Never trust arbitrary message data.
- Request/response shapes are defined in `docs/spec/api-contract.md` (reference draft: `skills/workers-ai-proxy/references/api-contract.md`). Do not invent a different shape locally.
- Surface errors as typed error codes (`invalid_request`, `rate_limited`, `upstream_error`, `timeout`, `network_error`) so the popup can show a retry state.

## Service worker

- Stateless request handler: read settings from `chrome.storage`, call `fetch` to the Worker, return result.
- No `setTimeout`/`setInterval` assumptions for long work; if a background timer is truly needed, use `chrome.alarms`.
- Never log selected text or translations to the console by default.

## Content script + popup

- Use Shadow DOM for the popup (`createShadowRootUi` from WXT or a manual single host element with `attachShadow`); styles inside must not leak to the page and page styles must not leak in. See `selection-popup-ui`.
- One reused host element; remove listeners on teardown; never mutate page DOM outside your host.
- Read the selection before the popup steals focus.

## Storage

- History in `chrome.storage.local` (cap entries, e.g. 200, and note the quota ~10MB; `unlimitedStorage` only if the design proves it is needed).
- Settings in `chrome.storage.sync` or `.local` as specified by the design. Version the stored schema.
- Who can read/write history: only extension code. Persist the minimum needed.

## Build and verification (from `extension/`)

- `npx wxt prepare` — generate `.wxt/` types after install/config changes.
- `npx tsc --noEmit` (or `pnpm typecheck`) — typecheck.
- `npx vitest run` — unit tests.
- `npx wxt build` — production build into `.output/chrome-mv3`.
- `npx wxt` — dev mode with HMR. `npx wxt zip` — store package.
- Deploy/submit (`wxt submit*`) requires user approval — permission `ask`.

## Before reporting done

Run `references/mv3-checklist.md` mentally against the change. Report what you ran.
