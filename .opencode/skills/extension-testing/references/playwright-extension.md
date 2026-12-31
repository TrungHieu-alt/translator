# Playwright + unpacked Chrome extension recipe

Loads the built WXT output (`.output/chrome-mv3`) into Chromium via a persistent context. Chromium (not the branded Chrome) is required for the side-load flags with Playwright's bundled browser.

```ts
import { chromium, type BrowserContext } from "@playwright/test";
import path from "node:path";
import os from "node:os";
import fs from "node:fs";

const EXTENSION_PATH = path.resolve("extension/.output/chrome-mv3");

async function launchWithExtension(): Promise<BrowserContext> {
  const userDataDir = fs.mkdtempSync(path.join(os.tmpdir(), "ext-profile-"));
  const context = await chromium.launchPersistentContext(userDataDir, {
    channel: "chromium", // Playwright's Chromium build
    headless: false, // extensions need a headed browser unless using the new headless mode carefully; prefer headed/CI xvfb
    args: [
      `--disable-extensions-except=${EXTENSION_PATH}`,
      `--load-extension=${EXTENSION_PATH}`,
    ],
  });
  return context;
}

async function getExtensionId(context: BrowserContext): Promise<string> {
  // Works for MV3: wait for the service worker and read its URL.
  let [sw] = context.serviceWorkers();
  if (!sw) sw = await context.waitForEvent("serviceworker");
  // e.g. chrome-extension://<id>/background.js
  return new URL(sw.url()).host;
}
```

## Notes

- Content scripts do not run on `file://` URLs by default — serve fixture pages from a local HTTP server (`http://127.0.0.1:<port>/fixture.html`) started by the test.
- The popup lives inside a Shadow DOM host: use `page.locator("#<host-id>")` then pierce the shadow root (Playwright CSS locators pierce open shadow roots automatically; `shadowRoot` mode `"open"` is required).
- To mock the Worker endpoint, either:
  - run a tiny local mock HTTP server and set the extension endpoint setting to it (via the options page or `chrome.storage` in the service worker), or
  - use `context.route("https://<worker-origin>/**", ...)` — routing may apply to page context; for service-worker fetches, set the endpoint to the local mock server instead (most reliable).
- For the Worker e2e path, run `evals/run.mjs` (starts its own `wrangler dev`) rather than driving the model from Playwright.
- CI: run under `xvfb-run` if headed browsers are needed; close the context in `finally` and remove the temp profile.
- Keep e2e tests focused on behavior changed by the task; unit-test pure logic in `utils/` with Vitest.
