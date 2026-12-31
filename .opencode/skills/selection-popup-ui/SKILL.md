---
name: Selection Popup UI (Shadow DOM)
description: Use when building or changing the in-page translation popup — click vs selection trigger, context extraction, Shadow DOM isolation, positioning, dismiss behavior, loading/error states, dark mode, accessibility.
---

# Selection popup UI

The content script shows the translation in a floating card anchored near the clicked word or selected text. It must be robust on arbitrary pages, isolated from page CSS, and never break the page.

## Triggering

- **Word click**: on `click` (not `mousedown`), if the target is not inside an editable field and the clicked word is an English word (`/^[A-Za-z][A-Za-z'-]*$/` after trimming punctuation). Ignore clicks inside our own popup host.
- **Selection**: on `mouseup` when `window.getSelection()` has non-collapsed text within the page (not inside inputs/contenteditable unless the design says so), debounce ~150–250ms. Do not fire for a plain click with no selection (avoid double-trigger with word click — if selection is a single word, use `word` mode).
- **Mode mapping**: single word → `word`; multiple words without sentence-ending punctuation and short → `phrase`; text with sentence punctuation but no line breaks → `sentence`; multiple lines / long text → `paragraph`. Cap text and context lengths per `docs/spec/api-contract.md`.
- Read the selection **before** focusing/opening the popup; selection can collapse when focus moves.

## Context extraction

- For a word/phrase: the sentence containing it (expand from the selection offsets in the text node up to `.!?` or line boundaries, capped at the contract's context limit). If the selection spans elements, fall back to the nearest block ancestor's text.
- For sentence/paragraph: context may be the neighbouring sentence/heading, or `null`; never send the entire page.
- Normalize whitespace (`\s+` → single space) for word context; preserve original line breaks for paragraphs.

## Shadow DOM isolation

- Create one host element (`<div id="...">`) on `document.documentElement`, attach a Shadow DOM (`mode: "open"` for testability), and reuse it. Remove it only when the content script is invalidated.
- Inside the shadow root: a `<style>` with `:host { all: initial; position: fixed; z-index: 2147483647; }` and scoped styles; CSS custom properties for theming. WXT's `createShadowRootUi` is fine if it keeps a single host.
- Never inject styles into the page's head; never use IDs/classes that collide with the page.
- Render all dynamic text (selection, translation, examples) with `textContent` — never `innerHTML`.

## Positioning

- Use `position: fixed` and the selection's `getBoundingClientRect()` (or the last pointer position for a word click).
- Default: centered below the selection with ~8px gap; flip above when not enough space below; clamp horizontally to viewport with 8px margin.
- Reposition or close on scroll/resize (close is simpler and avoids drift); keep the popup inside the viewport even for long translations (max-height with internal scroll).

## States and interactions

- **Loading**: show a small skeleton/spinner immediately (optimistic after request is sent) with the selected text; cancel/ignore stale responses using a request sequence counter.
- **Success**: show translation; for lexical mode: word/lemma, IPA, part of speech, meanings (Vietnamese), one example + Vietnamese example, synonyms if present, short notes. Copy button copies the main translation.
- **Error**: readable Vietnamese message by error code (`network_error`, `rate_limited`, `timeout`, `upstream_error`, `invalid_request`) + Retry button.
- **Dismiss**: `Esc`, click outside the host, or scroll/resize. Clicking inside the popup must not dismiss or clear the page selection.
- Do not steal keyboard focus on open; make the copy/retry buttons reachable via keyboard when the popup is focused (`role="dialog"`, `aria-live="polite"` for the result region).

## Style baseline

- Dark mode via `@media (prefers-color-scheme: dark)` using CSS variables; readable contrast; system font stack; max-width ~360px (wider for paragraph mode, e.g. 480px); subtle shadow and border.
- User-facing copy in Vietnamese (e.g. "Đang dịch…", "Thử lại", "Sao chép", "Không kết nối được máy chủ").

## Performance and hygiene

- One host and one shadow root per page; event listeners bound once, passive where possible.
- Do not run heavy work on every mousemove/scroll; throttle/debounce.
- History save is done by the background/service worker (or via message), not by direct storage access from multiple places; send the final result once.
- Make trigger/context/mode logic pure functions in `utils/` so Vitest can cover them without a browser.
