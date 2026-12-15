---
"@kohaku-ui/llm": patch
---

Python port (`kohaku-ui` on PyPI): the native `gemini` adapter now passes the API version (`v1beta`) to the google-genai SDK explicitly instead of relying on the SDK's default. google-genai 3.x changed that default to `v1`, and the `gemini` extra (`google-genai>=1.0`) has no upper bound, so an install that resolved 3.x called `…/v1/models/<model>:generateContent` while the TypeScript port (and a 1.x / 2.x install) called `…/v1beta/…`. The adapter now calls `v1beta` whichever SDK version is installed (verified on google-genai 2.x and 3.x), with or without `KOHAKU_LLM_BASE_URL`.

**Behaviour change** — the adapter also passes `vertexai=False`. It has always spoken the Gemini Developer API (API key, `x-goog-api-key`), like the TypeScript provider, but with `GOOGLE_GENAI_USE_VERTEXAI=true` in the environment the SDK silently switched it to Vertex AI. That environment variable no longer affects kohaku's `gemini` provider.

No TypeScript change: `@kohaku-ui/llm` is listed only because a changeset must name an npm package, and the fixed group moves npm and PyPI to the same version.
