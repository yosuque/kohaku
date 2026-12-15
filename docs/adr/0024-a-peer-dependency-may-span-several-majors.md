# 0024. A peer dependency may span several majors when the API the package uses is common to them

- Status: accepted
- Date: 2026-12-15
- Deciders: yosuque + Claude Code
- Phase: operations

## Context and problem

jsdom 31 replaced its CSS parsing, selector and computed-style implementation. In this repository that changed five test expectations and no implementation. `@kohaku-ui/sandbox` declares jsdom as an optional peer dependency, used only by `@kohaku-ui/sandbox/smoke`, and the peer range was the catalog's `^30.1.1`.

Moving the catalog to `^31.0.1` would have moved the published peer range with it, and a consumer on jsdom 30 would have had to upgrade jsdom in order to take a kohaku release that changed nothing in how kohaku uses it. The same situation had come up once before: `@kohaku-ui/storage-redis` publishes `ioredis: ^5.11.1 || ^6.0.0`. That was decided for one package; this ADR states the rule.

## Options considered

- **Option A**: follow the catalog. The peer range becomes the newest major only (`^31.0.1`)
- **Option B**: widen the range. Keep the previous major and add the new one (`^30.1.1 || ^31.0.0`), while the devDependency and the lockfile move to the newest
- **Option C**: stay on the previous major

## Decision

Chosen: **Option B**

When a third-party peer dependency gets a new major and the API surface the package uses is the same in both, the published peer range is written out as `^<old floor> || ^<new major>.0.0` instead of `catalog:`. The devDependency stays on `catalog:`, which moves to the new major, so CI verifies the newest major only.

For jsdom: `packages/sandbox/package.json` declares `jsdom: ^30.1.1 || ^31.0.0`. The smoke entry uses `JSDOM` with `pretendToBeVisual`, `window.MessageEvent`, `addEventListener` / `dispatchEvent` and `close` on an empty document, none of which jsdom 31 changed, and its source is unchanged.

The rule does not cover a dependency whose objects or types cross the package's public API. There the consumer and kohaku must be on one major ([ADR-0023](0023-move-to-hono-5-and-publish-a-single-major-range.md), hono).

### Rationale

- A peer is installed by the consumer. A range narrower than what actually works forces an upgrade on them (or a peer warning) for no change on kohaku's side.
- The package's use of the peer is internal: no jsdom or ioredis type appears in a kohaku signature that the consumer's own copy has to match, so two majors cannot meet.
- It is the treatment `storage-redis` already gives ioredis, so the published manifests follow one rule.

## Consequences (trade-offs)

- Good: a consumer upgrades the peer on their own schedule; a kohaku release does not force it.
- Costs / bad: the older major is no longer verified. Its support rests on the last `main` that ran on it and on the package's source not having changed since. jsdom 30 was not re-run when the range was widened.
- Costs / bad: the pack smoke installs peers from the registry by range, not from the lockfile. It may resolve a release newer than the lockfile's, outside the cooldown, and an upstream release can fail the `build` job on an unrelated pull request (this happened with ioredis types on 2026-12-01).
- Costs / bad: the range is hand-written and no longer follows the catalog. A later major needs a deliberate edit.
- Revisit when: the package starts using an API that exists only in the newer major, or a defect is reported that occurs only on the older one. Then drop the older major from the range, with a changeset.

## References

- PR #158 (jsdom 31.0.1, `.changeset/jsdom-31.md`)
- `packages/storage-redis/package.json` (the ioredis precedent)
- [ADR-0002](0002-update-dependencies-lockfile-only-with-cooldown.md), [ADR-0023](0023-move-to-hono-5-and-publish-a-single-major-range.md)
