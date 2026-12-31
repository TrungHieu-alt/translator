# MV3 checklist (before reporting done / before release)

## Permissions and manifest
- [ ] Only `storage` (plus anything the design requires) and minimal host permissions (Worker origin only).
- [ ] Content script `matches` is justified and no broader than needed.
- [ ] No secret, API token, or Worker credential anywhere in the bundle (search the built `.output/` too).
- [ ] No remote code, no inline script, no `eval` / `new Function` / `document.write` / `innerHTML` with dynamic content.

## Service worker
- [ ] No required state kept only in module variables; all persisted state is in `chrome.storage`.
- [ ] Every `runtime.onMessage` path calls `sendResponse` and returns the right value for async responses.
- [ ] Message payloads from senders are validated (type + shape).
- [ ] Errors are mapped to typed codes and returned, not swallowed.
- [ ] No timers assumed to outlive the worker; `chrome.alarms` if a timer is truly needed.
- [ ] Logs contain no selected text or translated content.

## Content script and popup
- [ ] Selection is captured correctly on `mouseup` / click; text is normalized; context sentence is extracted around the selection.
- [ ] Popup lives in a Shadow DOM host; page and popup styles do not leak in either direction.
- [ ] Host element is reused; listeners are removed on teardown; page DOM outside the host is untouched.
- [ ] Popup has loading, success, error and retry states; dismiss on Esc, outside click, scroll.
- [ ] Positioning avoids viewport overflow; works on scrolled pages.
- [ ] Keyboard accessible, dark mode, Vietnamese UI copy.
- [ ] Rendered translations and selected text use `textContent`, never HTML.
- [ ] History entries persisted with the agreed schema and capped; clear action works.

## Verification
- [ ] `npx tsc --noEmit` passes.
- [ ] `npx vitest run` passes (pure logic covered: selection, context extraction, response parsing, history/cache keys).
- [ ] `npx wxt build` succeeds.
- [ ] Playwright e2e (`extension-testing`) exercised the changed path on a fixture page when UI/content logic changed.
- [ ] Deploy/submit/push only with explicit user approval.
