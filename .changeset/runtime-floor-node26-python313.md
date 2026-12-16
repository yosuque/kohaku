---
"@kohaku-ui/admin-react": patch
"@kohaku-ui/authz-hmac": patch
"@kohaku-ui/authz-jwt": patch
"@kohaku-ui/client": patch
"@kohaku-ui/composer": patch
"@kohaku-ui/data-binding": patch
"@kohaku-ui/domain-mcp": patch
"@kohaku-ui/evals": patch
"@kohaku-ui/host": patch
"@kohaku-ui/host-a2ui": patch
"@kohaku-ui/host-core": patch
"@kohaku-ui/host-mcp-apps": patch
"@kohaku-ui/host-rest": patch
"@kohaku-ui/intents": patch
"@kohaku-ui/lineage": patch
"@kohaku-ui/llm": patch
"@kohaku-ui/mcp-renderer": patch
"@kohaku-ui/otel": patch
"@kohaku-ui/registry": patch
"@kohaku-ui/renderer-core": patch
"@kohaku-ui/renderer-react": patch
"@kohaku-ui/renderer-wc": patch
"@kohaku-ui/sandbox": patch
"@kohaku-ui/semantic-llm": patch
"@kohaku-ui/spec-core": patch
"@kohaku-ui/storage-memory": patch
"@kohaku-ui/storage-postgres": patch
"@kohaku-ui/storage-redis": patch
"@kohaku-ui/cli": patch
"@kohaku-ui/spec": patch
---

**Breaking** — raise the minimum runtimes: Node from 24.22.1 to **26.12.1** and Python (the `kohaku-ui` distribution) from 3.12 to **3.13**. Every published package's `engines.node` is now `>=26.12.1`, and so is the `package.json` that `kohaku init` generates; `kohaku-ui` now declares `requires-python = ">=3.13"`. CI now verifies exactly one version of each runtime, and the declared floor is that version (CONTRIBUTING.md §2), so Node 24 and Python 3.12 are no longer tested. Projects still on Node 24 or Python 3.12 should upgrade before taking this release.
