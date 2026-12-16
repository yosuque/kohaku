# @kohaku-ui/llm

## 0.6.1

### Patch Changes

- [#151](https://github.com/yosuque/kohaku/pull/151) [`4c9b0aa`](https://github.com/yosuque/kohaku/commit/4c9b0aaffdb8f60c264c6873ae4c12fc5ecbf0c5) Thanks [@yosuque](https://github.com/yosuque)! - Python port (`kohaku-ui` on PyPI): the native `gemini` adapter now passes the API version (`v1beta`) to the google-genai SDK explicitly instead of relying on the SDK's default. google-genai 3.x changed that default to `v1`, and the `gemini` extra (`google-genai>=1.0`) has no upper bound, so an install that resolved 3.x called `…/v1/models/<model>:generateContent` while the TypeScript port (and a 1.x / 2.x install) called `…/v1beta/…`. The adapter now calls `v1beta` whichever SDK version is installed (verified on google-genai 2.x and 3.x), with or without `KOHAKU_LLM_BASE_URL`.
  
  **Behaviour change** — the adapter also passes `vertexai=False`. It has always spoken the Gemini Developer API (API key, `x-goog-api-key`), like the TypeScript provider, but with `GOOGLE_GENAI_USE_VERTEXAI=true` in the environment the SDK silently switched it to Vertex AI. That environment variable no longer affects kohaku's `gemini` provider.
  
  No TypeScript change: `@kohaku-ui/llm` is listed only because a changeset must name an npm package, and the fixed group moves npm and PyPI to the same version.

- [#138](https://github.com/yosuque/kohaku/pull/138) [`2f5fa15`](https://github.com/yosuque/kohaku/commit/2f5fa156e84262d3380d5fda9cfce133382e8589) Thanks [@yosuque](https://github.com/yosuque)! - **Breaking** — raise the minimum runtimes: Node from 24.22.1 to **26.12.1** and Python (the `kohaku-ui` distribution) from 3.12 to **3.13**. Every published package's `engines.node` is now `>=26.12.1`, and so is the `package.json` that `kohaku init` generates; `kohaku-ui` now declares `requires-python = ">=3.13"`. CI now verifies exactly one version of each runtime, and the declared floor is that version (CONTRIBUTING.md §2), so Node 24 and Python 3.12 are no longer tested. Projects still on Node 24 or Python 3.12 should upgrade before taking this release.

## 0.6.0

### Patch Changes

- [#115](https://github.com/yosuque/kohaku/pull/115) [`fe69027`](https://github.com/yosuque/kohaku/commit/fe690270abbd5f93c7fbd34fbf11cfc2a9dc2eb7) Thanks [@yosuque](https://github.com/yosuque)! - **Behaviour change** — `KOHAKU_LLM_BASE_URL` is now honoured by `claude`, `openai` and `gemini` in the TypeScript package. It was resolved from the environment but only ever passed to the `ollama` / `llama` provider, so a gateway or proxy in front of the Anthropic, OpenAI or Gemini API was silently ignored and requests went to the vendor's default endpoint. **A value left over in your environment for Ollama will now redirect those providers too: unset it when you switch provider.** An empty value is ignored.
  
  The value's convention is now defined per provider and is identical in the TypeScript and Python ports: for `claude` and `gemini` it is the vendor root without the API-version path (`https://gw.example`; a trailing `/v1` / `/v1beta` is accepted and stripped, so both spellings reach the same URL), for `openai` / `ollama` / `llama` (OpenAI-compatible) it includes `/v1` and is used as given. In Python this changes `claude` / `gemini` only for a value that ended in `/v1` / `/v1beta` (the SDKs append the version themselves, so such a value used to produce `/v1/v1/messages`).
  
  **Behaviour change** — the TypeScript `claude` provider no longer sends `temperature` (the same as the Python port, ADR-0003): from `anthropic-version` 2026-10-21 the Messages API rejects sampling parameters, and `@ai-sdk/anthropic` already dropped it for current models while logging an `AI SDK Warning` on every call. `KOHAKU_LLM_TEMPERATURE` and a per-call `temperature` are still accepted; every other provider still receives them.
  
  Python port: when a base URL is configured, the `claude` adapter also sends `X-Api-Key: <key>` next to the SDK's own auth header (`anthropic` SDK 2.x authenticates `api_key=` with `Authorization: Bearer`), so a gateway that reads only `x-api-key` keeps working. Without a base URL the request is left exactly as the SDK builds it.
  
  `LlmConfig` gains an optional, test-only `fetch` (a transport injection point; never read from the environment). New wire-contract tests run the real provider SDKs against a scripted transport in both languages and pin the final URL and auth headers each provider sends, with the base-URL cases shared through the cross-language golden fixture.

- [#104](https://github.com/yosuque/kohaku/pull/104) [`8fb2d04`](https://github.com/yosuque/kohaku/commit/8fb2d0419712e14951821934bfe489c558a87c07) Thanks [@yosuque](https://github.com/yosuque)! - Python port (`kohaku-ui` on PyPI): the native `claude` adapter no longer sends `temperature`. Every request on the default (non-injected) path failed with `TypeError: AsyncMessages.create() got an unexpected keyword argument 'temperature'`, because the `anthropic` SDK's `messages.create` has no such parameter; under SDK 2.x's `anthropic-version: 2026-10-21` the Messages API also rejects `temperature` / `top_p` / `top_k` outright. `KOHAKU_LLM_TEMPERATURE` and a per-call `temperature` are still accepted but are not forwarded to Anthropic (kohaku's identical-display guarantee comes from the Spec cache; temperature 0 is only auxiliary). The TypeScript `@kohaku-ui/llm` is unchanged: it carries no code change in this entry and is listed only because a changeset must name an npm package, and the fixed group moves npm and PyPI to the same version. See `python/README.md`.

## 0.5.0

### Minor Changes

- [#90](https://github.com/yosuque/kohaku/pull/90) [`ec72334`](https://github.com/yosuque/kohaku/commit/ec723342ee08ec94982950caf0584b79fbd23b83) Thanks [@yosuque](https://github.com/yosuque)! - Raise the minimum Node version from 22 to 24.22.1: every published package's `engines.node` is now `>=24.22.1`, and so is the `package.json` that `kohaku init` generates. Node 22 is no longer tested in CI (the matrix is now Node 24 and 26), so the declared floor follows what is actually verified. Projects still on Node 22 should upgrade Node before taking this release.

## 0.4.1

No changes in this release.

## 0.4.0

No changes in this release.

## 0.3.0

### Patch Changes

- [#33](https://github.com/yosuque/kohaku/pull/33) [`79d4307`](https://github.com/yosuque/kohaku/commit/79d430747add16102065f9ff9f0f7c1071750094) Thanks [@yosuque](https://github.com/yosuque)! - Dependency updates: the Vercel AI SDK (`ai` ^7.0.108, `@ai-sdk/anthropic` ^4.0.58, `@ai-sdk/openai` ^4.0.72, `@ai-sdk/google` ^4.0.76, `@ai-sdk/openai-compatible` ^3.0.53). Projects generated by `kohaku init` now pin `@ai-sdk/anthropic` ^4.0.58, `@ai-sdk/openai-compatible` ^3.0.53, `@types/node` ^26.6.2 and `tsx` ^4.23.15.

- [#32](https://github.com/yosuque/kohaku/pull/32) [`b19b7c1`](https://github.com/yosuque/kohaku/commit/b19b7c156304c2e63ce9d1851d5bd0479442fd62) Thanks [@yosuque](https://github.com/yosuque)! - `kohaku init`'s generated project no longer falls back to a fixed `dev-secret-change-me` capability secret:
  `server/app.ts` now throws `KOHAKU_CAPABILITY_SECRET is required (see .env.example)` when it is unset, and
  `initProject` writes a real, randomly generated secret (`randomBytes(32).toString("base64url")`) to a
  git-ignored `.env` so the generated project still runs out of the box; `.env.example` now ships that var
  empty (with a comment) instead of a shared placeholder value, and the generated `server/app.ts` loads `.env`
  itself so this also works when it's imported directly (the golden test, scripting) rather than only via
  `server/main.ts`.
  
  `@kohaku-ui/llm`'s `resolveLlmEnv` now treats an empty-string (or whitespace-only) `KOHAKU_LLM_API_KEY` or
  provider-standard key env var as unset instead of a configured empty key — needed because the generated
  `.env.example`'s `KOHAKU_LLM_API_KEY=` placeholder previously defeated the fallback to `ANTHROPIC_API_KEY` /
  `OPENAI_API_KEY` / `GOOGLE_GENERATIVE_AI_API_KEY` once loaded via `process.loadEnvFile`.
  
  Also: the CLI's own description and `--help` text now mention `init` / project generation; `kohaku init`'s
  "Next steps" output and the generated README point at the one-time `KOHAKU_GOLDEN_UPDATE=1 npm test`; the
  generated README notes that Chat only answers within the generated Intent catalog (`NO_MATCH` otherwise,
  widened via `fallbackIntent`); and the root README / user guide point at
  `cli/test/init/fixtures/sales.csv` for anyone without a CSV of their own to try.

## 0.2.0

### Patch Changes

- [#9](https://github.com/yosuque/kohaku/pull/9) [`0bea3f0`](https://github.com/yosuque/kohaku/commit/0bea3f047c496e08be629077bdd2018db153dd75) Thanks [@yosuque](https://github.com/yosuque)! - Fix `/lineage` and `/analytics/summary`'s `limit` query parsing, and the LLM retry adapter's `Retry-After` header parsing, to accept only whole decimal-digit strings (rejecting hex, scientific notation, numeric separators, and trailing garbage that a bare `Number`/`parseFloat` would otherwise silently misparse) — closing a TS/Python cross-language divergence on these inputs.

- [#18](https://github.com/yosuque/kohaku/pull/18) [`6e8ae87`](https://github.com/yosuque/kohaku/commit/6e8ae870edb7c1a79a99e126a7e0bf3bacbe1c7f) Thanks [@yosuque](https://github.com/yosuque)! - The provider SDKs (`@ai-sdk/anthropic`, `@ai-sdk/openai`, `@ai-sdk/google`, `@ai-sdk/openai-compatible`) are now optional peer dependencies instead of regular dependencies: install only the one(s) for the providers you configure. They were already loaded lazily per provider; a provider whose SDK is not installed now fails with an error naming the package to add.
