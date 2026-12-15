---
"@kohaku-ui/sandbox": patch
---

The optional `jsdom` peer dependency of `@kohaku-ui/sandbox` (used only by `@kohaku-ui/sandbox/smoke`) is now `^30.1.1 || ^31.0.0` instead of `^30.1.1`, so a project can install either major. `createL2Smoke` uses only the `JSDOM` constructor, the window's event and `MessageEvent` APIs and `window.close()`, which are the same in both. This repository's own tests now run against jsdom 31.
