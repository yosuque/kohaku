---
"@kohaku-ui/llm": patch
---

Python port (`kohaku-ui` on PyPI): the native `gemini` adapter now passes the API version (`v1beta`) to the google-genai SDK explicitly instead of relying on the SDK's default. google-genai 3.x changed that default to `v1`, and the `gemini` extra (`google-genai>=1.0`) has no upper bound, so an install that resolved 3.x called `…/v1/models/<model>:generateContent` while the TypeScript port (and a 1.x / 2.x install) called `…/v1beta/…`. Every supported SDK version now calls `v1beta`, with or without `KOHAKU_LLM_BASE_URL`. No TypeScript change.
