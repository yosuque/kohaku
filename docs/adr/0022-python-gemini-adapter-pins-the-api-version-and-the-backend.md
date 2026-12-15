# 0022. The Python Gemini adapter pins the API version and the backend

- Status: accepted
- Date: 2026-12-15
- Deciders: yosuque + Claude Code
- Phase: implementation

## Context and problem

The Python Gemini adapter (`python/kohaku/src/kohaku/llm/adapters/gemini_native.py`) built its `google-genai` client without naming an API version, and built `HttpOptions` only when a `base_url` was configured. The version segment of the request URL was therefore whatever the SDK defaulted to. google-genai 3.0 changed that default from `v1beta` to `v1`.

The `gemini` extra declares `google-genai>=1.0` with no upper bound, so a user who installs the published `kohaku-ui[gemini]` today resolves 3.x and is sent to `/v1`, while the TypeScript adapter (`packages/llm/src/base-url.ts`) and the cross-language goldens name `/v1beta` explicitly. The two implementations are meant to be wire-compatible.

The review of the fix found a second implicit input. The SDK reads `GOOGLE_GENAI_USE_VERTEXAI` from the environment; with it set to `true`, the client switched to the Vertex AI backend and sent the pinned `v1beta` there. This was reproduced on google-genai 2.34.0 and 3.9.0.

## Options considered

- **Option A**: keep relying on the SDK defaults (the state before this change)
- **Option B**: pin the API version only: always pass `HttpOptions(api_version="v1beta")`
- **Option C**: pin the API version and the backend: Option B plus `vertexai=False` on the client

## Decision

Chosen: **Option C**

The adapter always passes `types.HttpOptions(api_version=GEMINI_API_VERSION, base_url=…)` and `vertexai=False` to `genai.Client`, with or without a configured `base_url`. `GEMINI_API_VERSION = "v1beta"` lives in `python/kohaku/src/kohaku/llm/base_url.py`, where the base-URL normalisation uses the same constant for the version segment it strips.

The `google-genai` floor stays at `>=1.0`: on 1.0.0 the arguments are accepted and the test that asserts they are passed explicitly passes.

### Rationale

- The request URL is part of what the Python port must share with the TypeScript implementation. A value that an SDK release or an environment variable can change is not pinned by the lockfile, because the published extra has no upper bound. Naming it in the adapter is the only place where it holds for every installed SDK version.
- Option B leaves the backend to the environment. A process that sets `GOOGLE_GENAI_USE_VERTEXAI` for another library would silently move this adapter to a backend it does not support, with a version segment chosen for the other one.
- The adapter's configuration surface (`api_key`, `base_url`) describes the Gemini Developer API. Vertex AI needs a project, a location and different credentials, none of which the adapter takes.

## Consequences (trade-offs)

- Good: the Python adapter sends the same `/v1beta` paths as the TypeScript one on every google-genai version from the floor to 3.x; an SDK default change no longer changes the wire.
- Good: tests assert the `(vertexai, api_version, base_url)` triple that reaches the SDK, and that the Vertex environment switch does not move the adapter.
- Costs / bad: a deployment that set `GOOGLE_GENAI_USE_VERTEXAI=true` and reached Vertex AI through this adapter no longer does. It was never a supported configuration, but it is a behaviour change, and the changeset says so.
- Costs / bad: moving to `v1` is now a deliberate change in two places (this constant and the TypeScript base URL) rather than something an SDK upgrade brings.
- Revisit when: the features the adapter uses are available on `v1` and the TypeScript side moves; or Vertex AI support is wanted, which would be its own provider configuration rather than an environment switch.

## References

- PR #151 (the fix, with `.changeset/python-gemini-api-version-pin.md`), PR #155 (lockfile to google-genai 3.8.0)
- [ADR-0002](0002-update-dependencies-lockfile-only-with-cooldown.md) — floors are raised only for a behaviour dependency; not needed here
- `python/kohaku/tests/llm/test_gemini_native_wire.py`
