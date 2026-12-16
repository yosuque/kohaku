# Contributing to kohaku

English | [日本語](CONTRIBUTING.ja.md)

Thank you for your interest in kohaku. This document is the entry point for external contributors. For day-to-day development conventions and pitfalls (the same guide AI coding agents use), see [AGENTS.md](AGENTS.md). Recurring step-by-step procedures live under `docs/runbooks/` (e.g. [protocol-change.md](docs/runbooks/protocol-change.md), [add-component.md](docs/runbooks/add-component.md), [python-mirror.md](docs/runbooks/python-mirror.md)) — this document intentionally stays at the policy level and links out to those rather than duplicating their steps.

## 1. Ways to contribute

- **Bug report** — open an issue using the *Bug report* template.
- **Feature request** — open an issue using the *Feature request* template.
- **Conformance report** — if you maintain another implementation of the Kohaku Protocol (a different language, a different host), report the result of running `kohaku conformance --rest <url>` against it using the *Conformance report* template. This is the intended channel for cross-implementation compatibility discussion; see [spec/SPEC.md](spec/SPEC.md) for the normative protocol this checks against.
- **Pull request** — see [§10](#10-commits-and-pull-requests) below.

All issue templates are under `.github/ISSUE_TEMPLATE/`.

## 2. Prerequisites

- Node >= 26.12.1, pnpm 12. `.node-version` (26.12.1) is not only a local-development pin: it is the Node floor (see below), so editing it is a published, breaking change.
- Python >= 3.13 and [uv](https://docs.astral.sh/uv/) — only needed if you touch anything under `python/`.

### Supported runtime versions

**One verified version per runtime, and that version is the declared floor.** CI runs exactly one Node version and exactly one Python version; neither older nor newer releases are tested. What the packages declare as their minimum (`engines.node`, `requires-python`) is always the version CI actually ran, so nothing is promised that was not verified. Newer releases are expected to work but are not tested.

The floors are raised deliberately, not automatically: review them at least when a new Node LTS line or a new Python minor version ships. Raising one is a breaking change for consumers on the older runtime, so it always comes with a changeset: a `patch` one whose text starts with **Breaking** (§11).

- **Node** — `.node-version` is the single source. Every workflow's setup-node reads it (`node-version-file`), and `pnpm meta:sync` / `pnpm init:versions` write `>=` it into every published package's `engines.node`, the root `package.json` and the project `kohaku init` generates (CI fails on drift). To raise it: edit `.node-version`, run `pnpm regen`, regenerate the `kohaku init` goldens (§5), update the version in README / CONTRIBUTING / docs/user-guide / AGENTS.md (both languages), and add a changeset. If the new floor's major differs, bump `@types/node` in the pnpm catalog with it.
- **Python** — no single file; change all of these together: `requires-python` in `python/pyproject.toml`, `python/kohaku/pyproject.toml` and `python/examples/sales-api/pyproject.toml`; the classifiers in `python/kohaku/pyproject.toml`; ruff's `target-version` and mypy's `python_version` in `python/pyproject.toml`; `PYTHON_VERSION` in `.github/workflows/ci.yml` and `python-version` in `release.yml` / `published-e2e.yml`. Then `cd python && uv lock && uv sync && uv run ruff check --fix`, run the full Python verification, update python/README and docs/user-guide (both languages), and add a changeset (the Python distribution has no changelog of its own; its version follows the TypeScript one).

## 3. Setup

```bash
cp .env.example .env    # LLM provider settings; a key is optional
pnpm install
pnpm test
```

An LLM key is not required to get started: the L0 fixed Specs (and everything `pnpm test` exercises) work fully without one. You only need a key to exercise the L1/L2 generation path with a real provider.

## 4. Verification discipline

- After any change, always run `pnpm test && pnpm typecheck && pnpm check:ci` from the **repository root**. The last one is Biome (formatting + lint), which CI also runs; `pnpm check` applies the fixable parts in place. Running from inside a package directory only exercises that package.
- To run a single package's tests: `pnpm vitest run --project <name>` (the name comes from that package's `vitest.config.ts`).
- If you touched anything under `python/`:
  ```bash
  cd python && uv run ruff check && uv run ruff format --check && uv run mypy && uv run lint-imports && uv run pytest
  ```
- If you touched the protocol (`spec/`), run a self-check: `node cli/bin/kohaku.js conformance --self`.

## 5. Generated artifacts

Several files in this repository are generated, not hand-written. CI regenerates each one and fails the build on any diff (`git diff --exit-code`; the init goldens are instead byte-compared by `pnpm test`), so **a change that requires regeneration must include the regenerated output in the same commit**. Never hand-edit a generated file listed below.

| Command | Output | When it is needed |
|---|---|---|
| `pnpm --filter @kohaku-ui/spec run generate-schemas` | `spec/schemas/` | After changing the Zod schemas in `packages/spec-core/src/schema/*.ts` |
| `pnpm --filter @kohaku-ui/registry run export-core-catalog` | `python/kohaku/src/kohaku/registry/_data/core-catalog.json` | After changing `packages/registry/src/core/*` |
| `pnpm --filter @kohaku-ui/spec run generate-cross-language-fixtures` | `spec/test/fixtures/cross-language-canonical.json` | After changing canonical JSON / hash / cacheKey / the sanitize allowlist |
| `pnpm intents:emit` | `apps/sample-web/src/generated/facet-views.json` | After changing facets in `apps/sample-api/src/intents/catalog.ts` |
| `pnpm seed` | `apps/sample-api/src/domain/seed/` | After changing the seed generator |
| `pnpm meta:sync` | `publishConfig` and the shared publishing metadata in the publishable packages' `package.json` (`packages/*`, `cli`, `spec`), plus the root `package.json`'s `engines.node` | After adding or changing an `exports` entry of a publishable package, or changing `.node-version` |
| `pnpm python:version` | `python/kohaku/pyproject.toml`, `python/kohaku/src/kohaku/__init__.py`, `python/uv.lock` | After the TypeScript version changes (`pnpm version` runs it) |
| `pnpm init:versions` | `cli/src/init/versions.ts` | After changing a version in the `catalog:` block of `pnpm-workspace.yaml` that `kohaku init` pins (the package list is in `scripts/lib/init-versions.mjs`), or changing `.node-version` |
| `KOHAKU_UPDATE_INIT_GOLDEN=1 pnpm vitest run --project cli cli/test/init/render-golden.test.ts` | `cli/test/init/__golden__/` | After an intentional change to a `kohaku init` template (the test byte-compares the generated project, plain and `--mcp`) |

Two more artifacts are pinned by a test but written by hand, because their value is a judgement rather than a function of the source:

- The core catalog's fingerprint: `packages/registry/test/catalog.test.ts` (TS) and `python/kohaku/tests/registry/test_fingerprint.py` (Python). Adding or changing a core component changes it; run the test once and paste the new value from the failure diff (see [add-component.md](docs/runbooks/add-component.md)).
- The docs snippets under `apps/docs-site/snippets/`: the first code block of each `docs/paths/*.md` page is pasted from there (edit the snippet, then paste it into both language pages; `apps/docs-site/test/snippets.test.ts` fails on a mismatch).

**`pnpm regen` runs every command in the table above, in the right order, and stops at the first failure** (run `pnpm install` first, since the steps depend on the workspace being installed). It does not touch the two hand-pinned artifacts. If you know which one applies, running only that command is faster; the order, if you run them yourself, is:

```
pnpm install
pnpm --filter @kohaku-ui/spec run generate-schemas
pnpm --filter @kohaku-ui/registry run export-core-catalog
pnpm --filter @kohaku-ui/spec run generate-cross-language-fixtures
pnpm intents:emit
pnpm seed
pnpm meta:sync
pnpm python:version
pnpm init:versions
KOHAKU_UPDATE_INIT_GOLDEN=1 pnpm vitest run --project cli cli/test/init/render-golden.test.ts
```

## 6. Bilingual documentation

English (unsuffixed) is the canonical source for every document; the `.ja.md` counterpart must be updated in the same change. This applies to: `README.md`, `docs/design.md`, `docs/specification.md`, `docs/user-guide.md`, `docs/why-kohaku.md`, `docs/paths/*.md`, `spec/SPEC.md`, `python/README.md`, and `CONTRIBUTING.md` itself.

## 7. Testing rules

- **Never write a test that calls a real LLM.** Use `FakeLlm` (`@kohaku-ui/llm/fake`, scripted responses) or `FixtureLlm` (`@kohaku-ui/evals`, record/replay) instead.
- A test that involves persistence must pass a `mkdtemp` temporary directory rather than touching `apps/sample-api/.data/` (that directory is local runtime state, not test fixture state).
- If you intentionally change rendered UI output, regenerate the golden Specs with `KOHAKU_GOLDEN_UPDATE=1` and review the diff before committing it.
- `storage-redis` and `storage-postgres`'s adapter tests use Docker (via testcontainers) when it's available, pulling `redis:7-alpine` / `postgres:16-alpine` on first run; set `KOHAKU_ADAPTER_TESTS=skip` to skip them entirely (e.g. when Docker isn't installed).

## 8. Dependency direction

The package dependency direction (no reverse flow) is enforced in three places at once:
- `spec/test/dependency-direction.test.ts`'s `LAYERS` array (TS)
- `python/pyproject.toml`'s `[tool.importlinter]` section (Python)
- `AGENTS.md`'s description of the dependency direction (documentation)

If you add a new package, or an import that crosses a layer boundary, update all three.

Every workspace directory needs its own `vitest.config.ts` (its `name` is what `--project` selects) — one without it makes the root Vitest config recurse into itself and fail. A package with no tests yet still needs a minimal `passWithNoTests: true` config.

## 9. Working with AI coding agents

[AGENTS.md](AGENTS.md) is the single source of truth for agent-facing guidance (commands, conventions, pitfalls). `CLAUDE.md` and `.github/copilot-instructions.md` are pointers into it, not duplicates — update `AGENTS.md`, not the pointers.

Recurring change procedures live under `docs/runbooks/`; `.claude/skills/` are thin wrappers around those runbooks, not a separate source of instructions.

The repository ships an `.mcp.json` so you can use the `kohaku-sales` MCP server directly. To see rendered UI (not a placeholder), build the shared renderer first: `pnpm --filter @kohaku-ui-sample/mcp build:renderer`. The `start:http` HTTP entry point is an **unauthenticated demo** — do not expose it through a public tunnel.

## 10. Commits and pull requests

- One commit, one concern.
- Commit messages follow Conventional Commits in English (`feat(scope): ...`, `fix: ...`, `docs: ...`, `ci: ...`, `chore: ...` — check `git log` for the exact style in use).
- Fill out the pull request template's checklist.
- If you changed the L1/L2 prompt (`packages/composer/src/prompt.ts`), bump `PROMPT_REVISION`. This is an operational value that separates the compose cache by prompt generation; the checklist item exists specifically so it doesn't get missed in review.
- **No CLA and no DCO are required.** Per Apache-2.0 §5, contributions you submit are accepted under the same license as the project.

## 11. Releases

Releases run from `main` through Changesets, in two steps. Add a changeset to any pull request that
changes published behaviour:

```bash
pnpm changeset
```

**Pick `patch`.** Dependency updates, bug fixes, refactoring, and small features or improvements all take
a patch bump, and that covers nearly every pull request. While the packages are 0.x this also holds for a
breaking change such as a raised runtime floor or a dependency major that the public API exposes: keep the
bump at `patch` and start the changeset text with **Breaking**, so the CHANGELOG and the release notes say
it. A `minor` or `major` bump is the maintainer's decision for a particular release, not a level a pull
request picks. The cost of this rule falls on consumers: a `^0.6.0` (or `~0.6.0`) range accepts every
0.6.x, breaking ones included, so a consumer who must not take a breaking change automatically pins an
exact version and reads the release notes before moving it.

Once a changeset-carrying pull request merges to `main`, the Version workflow opens or updates a
`chore(release): version packages` pull request. Review that pull request's diff before merging it: it
touches all thirty package manifests, the thirty `CHANGELOG.md` files, `python/kohaku/pyproject.toml`,
`python/kohaku/src/kohaku/__init__.py`, and the lockfile. Merging it does **not** publish — it makes a
draft GitHub Release `vX.Y.Z` appear, with a body generated from the CHANGELOGs. Publishing is a
separate, deliberate step: run the Release workflow with `dry_run=true` from `main` first, then publish
the draft (which creates the tag), then watch the Release workflow publish to npm and then PyPI. See
[docs/runbooks/release.md](docs/runbooks/release.md) for the full procedure and the pre-publish
checklist.

All thirty `@kohaku-ui/*` packages share one version — they are one implementation of one wire protocol,
and a version split would let a consumer end up with two incompatible `spec-core` copies. See
[.changeset/README.md](.changeset/README.md). Nothing is published from a developer's machine.

## 12. Dependencies

- Dependency updates arrive through Dependabot PRs.
- CI's `pnpm audit --prod --audit-level=high` is currently report-only (non-blocking).
- `zod` is a peerDependency in every package. Bump its version only in the `catalog:` entry in `pnpm-workspace.yaml` — never per-package.
