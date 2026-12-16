# @kohaku-ui/admin-react

## 0.6.1

### Patch Changes

- [#138](https://github.com/yosuque/kohaku/pull/138) [`2f5fa15`](https://github.com/yosuque/kohaku/commit/2f5fa156e84262d3380d5fda9cfce133382e8589) Thanks [@yosuque](https://github.com/yosuque)! - **Breaking** — raise the minimum runtimes: Node from 24.22.1 to **26.12.1** and Python (the `kohaku-ui` distribution) from 3.12 to **3.13**. Every published package's `engines.node` is now `>=26.12.1`, and so is the `package.json` that `kohaku init` generates; `kohaku-ui` now declares `requires-python = ">=3.13"`. CI now verifies exactly one version of each runtime, and the declared floor is that version (CONTRIBUTING.md §2), so Node 24 and Python 3.12 are no longer tested. Projects still on Node 24 or Python 3.12 should upgrade before taking this release.
- Updated dependencies [[`5b25a58`](https://github.com/yosuque/kohaku/commit/5b25a58d91e2811c37a9c2e1f2405ea9ebad7334), [`2f5fa15`](https://github.com/yosuque/kohaku/commit/2f5fa156e84262d3380d5fda9cfce133382e8589)]:
  - @kohaku-ui/sandbox@0.6.1
  - @kohaku-ui/client@0.6.1
  - @kohaku-ui/renderer-core@0.6.1
  - @kohaku-ui/spec-core@0.6.1

## 0.6.0

### Minor Changes

- [#118](https://github.com/yosuque/kohaku/pull/118) [`8274641`](https://github.com/yosuque/kohaku/commit/82746415eb6e7188590d6523fab94e1d41b167fe) Thanks [@yosuque](https://github.com/yosuque)! - A successful `POST /approvals` now records an `action.approvalIssued` lineage event (SPEC LIN-ACT-001, design.md [#72](https://github.com/yosuque/kohaku/issues/72)), so an auditor can see that an approval was minted and an approver's inbox can tell "issued, not yet used" from "not yet approved".
  
  - The event's **actor is the approver** (the one `action.*` event whose actor is not the requester). Its payload is `{ action, payloadHash, requesterId, approverId, ttlSeconds, expiresAt }`; it carries no token id (`jti`) or anything the token could be rebuilt from. `expiresAt` is computed by the host as issue time + `ttlSeconds` (the `ApprovalPort` does not report its own expiry), so it is advisory: it differs from the real expiry when the port's own default TTL differs from `DEFAULT_APPROVAL_TTL_SECONDS` or when the port clamps the lifetime.
  - Recording is fail-open and happens only after issuance succeeded; a recorder failure is reported to `onError` (`approvals.audit`) and the response stays 200. `ActionAuditRecorder.approvalIssued` (and lineage's `RestActionAuditRecorder.approvalIssued`) is **optional**, so a custom recorder keeps working unchanged; `createActionAuditRecorder` (lineage) implements it. MCP is unchanged (it has no issuance tool).
  - **Evidence packs**: `action.approvalIssued` is now listed in `approvals.jsonl`, so the `approvals` count and `manifest` hash of a pack built over a window that contains one differ from before.
  - `@kohaku-ui/admin-react`: the Approvals tab reads the new event (`PendingApproval.issued`) and shows "Issued by … — recorded expiry in …" as information only (the recorded expiry is the requested TTL and advisory, so it never disables Approve; only a token minted in the current page session does). Settlement is still decided by `action.approved` alone; an expired issuance is ignored. `derivePendingApprovals` takes an optional `{ now }`. New `AdminMessages.approvals.issuedBy` (a custom `AdminMessages` object must add it); `approveDisabledIssued` now describes the page-session case only.
  - Python port (`kohaku-ui` on PyPI): the same event, recorder method, evidence inclusion and `POST /approvals` recording.

### Patch Changes

- Updated dependencies [[`a6d485e`](https://github.com/yosuque/kohaku/commit/a6d485ef80f441f12ff6340748c8965bb6e578d2), [`0aad4eb`](https://github.com/yosuque/kohaku/commit/0aad4ebd9645542e65da006fabc6fb7cbf850bee), [`0d7d372`](https://github.com/yosuque/kohaku/commit/0d7d372a05ab7307d455dd0020fecd25e028fc9f), [`ad4ee22`](https://github.com/yosuque/kohaku/commit/ad4ee22db5d73dcaee0527dc037740325504be85), [`8d50be6`](https://github.com/yosuque/kohaku/commit/8d50be647b2cc19d7fce639803c31169f4a6a49d), [`687d437`](https://github.com/yosuque/kohaku/commit/687d437df3117305fc9c69bc33142ff1ad4ff55a)]:
  - @kohaku-ui/spec-core@0.6.0
  - @kohaku-ui/client@0.6.0
  - @kohaku-ui/renderer-core@0.6.0
  - @kohaku-ui/sandbox@0.6.0

## 0.5.0

### Minor Changes

- [#90](https://github.com/yosuque/kohaku/pull/90) [`ec72334`](https://github.com/yosuque/kohaku/commit/ec723342ee08ec94982950caf0584b79fbd23b83) Thanks [@yosuque](https://github.com/yosuque)! - Raise the minimum Node version from 22 to 24.22.1: every published package's `engines.node` is now `>=24.22.1`, and so is the `package.json` that `kohaku init` generates. Node 22 is no longer tested in CI (the matrix is now Node 24 and 26), so the declared floor follows what is actually verified. Projects still on Node 22 should upgrade Node before taking this release.

### Patch Changes

- Updated dependencies [[`ec72334`](https://github.com/yosuque/kohaku/commit/ec723342ee08ec94982950caf0584b79fbd23b83), [`7dada20`](https://github.com/yosuque/kohaku/commit/7dada207c923752a410219d26bd073216ee5814d), [`b336fcb`](https://github.com/yosuque/kohaku/commit/b336fcbcefb08f8eb8240f5a61cf45db4a43721e)]:
  - @kohaku-ui/client@0.5.0
  - @kohaku-ui/renderer-core@0.5.0
  - @kohaku-ui/sandbox@0.5.0
  - @kohaku-ui/spec-core@0.5.0

## 0.4.1

### Patch Changes

- [#64](https://github.com/yosuque/kohaku/pull/64) [`f5e5c1b`](https://github.com/yosuque/kohaku/commit/f5e5c1b20b6af1c5298ad6dcb7edac9fc4d25c89) Thanks [@yosuque](https://github.com/yosuque)! - The Lineage tab and the DevTools lineage panel show the composition tier (L0/L1/L2) only for `view.*` / `component.*` events, and render an `action.*` event's gate tier as `gate:<tier>` in its own color, so `L1` and `approve` no longer share one undifferentiated column. The wire payload is unchanged.

- [#66](https://github.com/yosuque/kohaku/pull/66) [`a0238af`](https://github.com/yosuque/kohaku/commit/a0238afa081a14419e272ab5d6096142dbe634e7) Thanks [@yosuque](https://github.com/yosuque)! - The DevTools lineage panel and the admin Lineage tab now mark event times as UTC (`HH:MM:SSZ`) and expose the full ISO-8601 instant in a `title` attribute, instead of showing an unlabeled UTC clock time.

- [#78](https://github.com/yosuque/kohaku/pull/78) [`15105f0`](https://github.com/yosuque/kohaku/commit/15105f06fefe11f416c342f81c44f6c2f3bd1eaf) Thanks [@yosuque](https://github.com/yosuque)! - The Analytics tab's pending-promotions card now exposes whether its count is still loading, ready or unavailable (`data-state` on the card, and `status` on `usePendingPromotionCount()`), because the "—" it shows reads the same while loading and after a failed read.

- [#75](https://github.com/yosuque/kohaku/pull/75) [`171103f`](https://github.com/yosuque/kohaku/commit/171103f58ab87ff98daad8cb12901d417079d76b) Thanks [@yosuque](https://github.com/yosuque)! - **Breaking for custom full dictionaries:** a product that supplies its own complete `RendererMessages` (instead of spreading `DEFAULT_MESSAGES`) must add the two new required keys `actionApprovalPrompt` and `actionAwaitingApprovalDetail`, and one that supplies a complete `AdminMessages` must add `tabApprovals` and the `approvals` block (see `defaultAdminMessages`); partial overrides on top of the defaults are unaffected.
  
  Approvals get an approver-facing inbox and a default requester-side step, with no wire, SPEC or lineage-event change (design.md decision 72). `@kohaku-ui/admin-react` adds an **Approvals** tab (`ApprovalsTab`, `useApprovalInbox`, the `PendingApproval` type; the lineage-derivation function itself is deliberately not exported, since the settle rule belongs with lineage and is not yet released): it derives the pending `"approve"`-tier requests from the lineage tail (the last 24 hours, at most 1000 `action.approvalRequested` / `action.approved` events, with a notice when the cap is reached; `action.invoked` is deliberately not read) and mints a copyable bearer token with `POST /approvals`. Approve is disabled for a row whose recorded payload does not match its hash and while an issued token is still valid; a payload that cannot be re-hashed marks only that row `payloadHashState: "unverifiable"`. `KohakuAdmin` gains `hiddenTabs?: AdminTabKey[]` so a host that wires no `ApprovalPort` can hide the tab. `AdminMessages` gains `tabApprovals` and an `approvals` block (a custom dictionary must add them). `@kohaku-ui/renderer-react` now defaults `requestApproval` to a `globalThis.prompt` for the token, asked only once the node is already awaiting approval and only on a surface that carries an Action manifest (a cancelled or unavailable prompt sends the request tokenless as before; `renderer-wc` has no such default). `@kohaku-ui/renderer-core` adds `RendererMessages.actionApprovalPrompt` / `actionAwaitingApprovalDetail` (a custom full `RendererMessages` object must add them) and the awaiting-approval notice now names the request id and the first 12 hex digits of the payload hash (the renderer shortens it, so `actionAwaitingApprovalDetail(requestId, shortHash)` receives the short form). It also exports `shouldPromptForApproval(phase)` (the rule behind the default prompt, now shared) and `shortPayloadHash(hash)` (also used by the Approvals tab). The Approvals tab sends `ttlSeconds` explicitly so its countdown matches the issued token.

- [#76](https://github.com/yosuque/kohaku/pull/76) [`656de8e`](https://github.com/yosuque/kohaku/commit/656de8ec3aeb1ee311e25688b88437d450d9dfd9) Thanks [@yosuque](https://github.com/yosuque)! - Reviewer schema corrections now feed back into the schema extractor (design.md [#73](https://github.com/yosuque/kohaku/issues/73)), and the Analytics tab reports the catalog gaps. `@kohaku-ui/evals`: `createSchemaExtractor` takes `examples` / `maxExamples` (default 2, at most 5) and adds a "Reviewer-corrected examples" section to its prompt only when there is at least one example (a throwing, rejecting or aborted provider is treated as none; each draft JSON is cut to 4000 characters); the provider receives the extraction input and a signal for its own short budget `examplesTimeoutMs` (default `min(3000, timeoutMs / 4)` ms; a slow read costs the suggestion its examples, never the suggestion, and the LLM call keeps the whole `timeoutMs`), and `SchemaExtractionInput` gains an optional `tenant`; `SCHEMA_EXTRACTOR_VERSION` is now `"0.2"`, which is stamped onto every suggestion and `component.schemaEdited`. `@kohaku-ui/lineage`: new `schemaEditExamples(storage, { limit })` mines those examples from the lineage log (one read of the reviewer edits, nothing more when none changed a suggestion, then a lookup by `artifactId` for each of the at most `limit` artifacts it uses, and a per-tenant memo of the result for `cacheTtlMs`, default 5 s, so a nomination pass does not re-read the log per candidate; an input with a `tenant` reads only that tenant's records, one without only tenant-less records, so a process-wide extractor never shows one tenant's components while extracting for another); `LineageSummary` gains `l2ByIntent` and `schemaEditsByComponent` (additive fields of `GET /analytics/summary`); `ComponentSchemaEditedPayload` now declares the `acknowledged` field the service already recorded. `l2ByIntent` counts real generations apart from fallbacks (see the usage-metering changeset for the definition) and reads fallbacks off `view.composed`, so an Intent whose L2 only ever fails shows with `generated: 0`. `@kohaku-ui/client` types the two fields as optional, and `@kohaku-ui/admin-react`'s Analytics tab gains a "Catalog gaps" section (Intents going to L2, most-edited schemas, promotions awaiting action via the new `usePendingPromotionCount` hook, which counts with one `GET /promotions?status=` per pending status: a 401 / 403 shows "—" silently, any other failure raises one notice).

- [#76](https://github.com/yosuque/kohaku/pull/76) [`632f2d8`](https://github.com/yosuque/kohaku/commit/632f2d8f711bf73192f026973876e068ec4837bf) Thanks [@yosuque](https://github.com/yosuque)! - Usage metering derived from lineage (design.md [#74](https://github.com/yosuque/kohaku/issues/74)). `@kohaku-ui/lineage` adds the pure `summarizeUsage` (per-day, per-tenant rows: compositions, cache outcomes, tiers, L2 generations, fallbacks, LLM tokens from `view.composed`'s `decision.usage`, fixations), `mergeUsageRows` (adds two row lists key by key, so pages can be folded one at a time) `iterateLineagePages` (the cursor loop over a source's `pageLineage`, refusing a cursor that does not advance, now shared by the evidence pack builder and the usage export) and `LineageSummary.usage`, so `GET /analytics/summary` gains a `summary.usage` array (additive; the wire is otherwise unchanged). `l2Generated` counts the composes that actually generated an L2 Spec and succeeded: a record whose `payload.fallback` has kind `generation` or no kind (which keeps the L2 label when generation fails or the budget skips L2) and a single-flight follower (`decision.coalesced`) are not counted, while a negotiation downgrade (`fallback.kind` `negotiation`, applied to a Spec that was generated and paid for) is; `fallbacks` counts the `view.composed` records that carry `payload.fallback`, not `view.fallback` (the REST and the MCP profile both record one next to the composed record, so counting both would double-count). The Python `kohaku.lineage` mirrors both, plus `merge_usage_rows`. `@kohaku-ui/client` types it as `UsageRowView` (the new summary fields are optional there, since an older host omits them), and the admin Analytics tab shows a "Usage by day" table, labelled as a sample of the most recent events, with the fixation columns named for what they count (composes served from a fixation vs. fixation operations, the latter named `fixationsCreated` / `fixationsRemoved` in the rows and `fixations_created` / `fixations_removed` in the CSV). `@kohaku-ui/cli` adds `kohaku usage export` (`--data-dir` or `--rest`, `--since` / `--until`, `--format csv|json`, `--out`), which reads the whole lineage log, folding each chunk into the running rows instead of holding every event (`--data-dir` streams `lineage.jsonl` line by line in chunks of 500 matching events, opens only that file and writes nothing, so a corrupt `promotions.json` is left alone, and a malformed line is skipped, counted and warned about on stderr; `--rest` pages `GET /lineage`, each request limited by `--timeout-ms`, default 30000), and `--out` is written to `<out>.tmp` and renamed into place, and writes a fixed-header CSV for metering (lines end in LF; a tenant starting with `=`, `+`, `-` or `@` gets a leading apostrophe so a spreadsheet does not read it as a formula). A missing `--data-dir`, both or neither of `--data-dir` / `--rest`, an empty `--tenant` (which would read as no filter), and a `--tenant` that disagrees with the `x-kohaku-tenant` header exit 2 instead of exporting nothing or the wrong thing; the `tenant` option of `summarizeUsage` / `summarizeLineage` (and the Python mirror) now reads `""` as no filter, like a StoragePort, and a compose through an MCP host, which resolves no tenant, lands in the row whose tenant is empty; `evidence export` shares the same helpers, so its tenant / header mismatch now also exits 2. The host's in-process daily token ledger is not used for metering.
- Updated dependencies [[`e250463`](https://github.com/yosuque/kohaku/commit/e2504639145c3baacd1843c72512e8abf4f21b08), [`cb6e91a`](https://github.com/yosuque/kohaku/commit/cb6e91afdbbc083587cd32941ebac07b0151753a), [`171103f`](https://github.com/yosuque/kohaku/commit/171103f58ab87ff98daad8cb12901d417079d76b), [`b712fef`](https://github.com/yosuque/kohaku/commit/b712fef7404c6af1ca6ff726890eb6ddfd44dbfc), [`003e360`](https://github.com/yosuque/kohaku/commit/003e3605159973f6837fccf87f83691b40839483), [`6bb1769`](https://github.com/yosuque/kohaku/commit/6bb1769feb9eed35f32e8e489453ceea6c932745), [`f34568b`](https://github.com/yosuque/kohaku/commit/f34568bb40e3c136bfc74e9c7d10c50c812f7e18), [`06a724e`](https://github.com/yosuque/kohaku/commit/06a724e046a432e8c64af217911bb2683ab8ca9d), [`71e17f9`](https://github.com/yosuque/kohaku/commit/71e17f9d970e01abaa8ebdf967054ad468555b56), [`ab25ddc`](https://github.com/yosuque/kohaku/commit/ab25ddc5691e216e6d5d027920a0a9abbc8f4207), [`206b95b`](https://github.com/yosuque/kohaku/commit/206b95b425800ec5af8f7e9ac203a8be70fd8d0b), [`7c92cc4`](https://github.com/yosuque/kohaku/commit/7c92cc433e40a88f3b43eaeba7fd0af1a8755cad), [`a936266`](https://github.com/yosuque/kohaku/commit/a9362668b281564bc09a3b4a20233f8e1294bf41), [`0a2a43b`](https://github.com/yosuque/kohaku/commit/0a2a43b5ea0cbe90df1bbe53af9137452654e477), [`656de8e`](https://github.com/yosuque/kohaku/commit/656de8ec3aeb1ee311e25688b88437d450d9dfd9), [`f8ecb4c`](https://github.com/yosuque/kohaku/commit/f8ecb4c71ba780378849c27c8ccdc6a14b31dcdc), [`4072ca8`](https://github.com/yosuque/kohaku/commit/4072ca8c86f28c2bb79abbfc0483b2e6242b7768), [`632f2d8`](https://github.com/yosuque/kohaku/commit/632f2d8f711bf73192f026973876e068ec4837bf)]:
  - @kohaku-ui/spec-core@0.4.1
  - @kohaku-ui/client@0.4.1
  - @kohaku-ui/renderer-core@0.4.1
  - @kohaku-ui/sandbox@0.4.1

## 0.4.0

### Minor Changes

- [#58](https://github.com/yosuque/kohaku/pull/58) [`fcd4eb7`](https://github.com/yosuque/kohaku/commit/fcd4eb7c8c6608030d4f9045648a305fa2e5992f) Thanks [@yosuque](https://github.com/yosuque)! - Add catalog migration: deprecate a part, roll out a replacement gradually, and bulk-rewrite the fixations
  still pinned on the old one (see `docs/design.md` decision [#65](https://github.com/yosuque/kohaku/issues/65)).
  
  - `@kohaku-ui/registry`: `ComponentDefinition` gains `deprecated?` (`{reason, since?, replacedBy?: {type,
    version?}, sunset?}`) and a TS-only `migrateProps?(props)` hook next to `fallback`. `resolveCatalog`
    validates that every `replacedBy` resolves in the merged catalog. A deprecated part drops out of the L1
    generation vocabulary but keeps validating Specs that already reference it, and the catalog fingerprint
    folds in a `!deprecated` suffix per such entry (every other entry's fingerprint contribution is
    unaffected). New `stagedCatalogFor({ stable, next, inRollout })` builds a `catalogFor`-shaped function for
    canary-rolling a migrated catalog in per tenant (tenant-neutral traffic always gets `stable`).
  - `@kohaku-ui/lineage`: `FIXATION_EVENT_TYPES` gains `intent.migrated`, recorded by a new
    `Fixations.replace(intentHash, pinnedSpec, { approver, guard, planId })` that rewrites a fixation's
    pinned structure in place (TOCTOU-guarded on the caller's observed revision/fixatedAt/structureHash/
    catalogFingerprint). `PromotionCandidate` also gains `origin` (kit/generatorVersion/model, read from
    `component.generated` and kept across every transition) — a promotion-review gap noted since U2.
  - `@kohaku-ui/host-core`: new `analyzeCatalogImpact` (broken fixations, deprecated-part usage, published
    promotions on a deprecated/removed part, origin-kit mismatches) and `planCatalogMigration` /
    `applyCatalogMigration` / `verifyCatalogMigrationPlan` (plan a bulk rewrite, revalidate it against the
    target catalog, then commit it through a host-supplied fixation-replace surface).
  - `@kohaku-ui/host-rest`: `GET /catalog` now serializes `deprecated` on each component (MAY, omitted when
    the part isn't deprecated).
  - `@kohaku-ui/client`: `SerializedComponentDef` / `CatalogResponse` gain `deprecated` /
    `SerializedDeprecation`; `PromotionCandidateView` gains `origin` / `PromotionOriginView`.
  - `@kohaku-ui/cli`: new `kohaku migrate plan --data-dir --catalog --out` (read-only) and `kohaku migrate
    apply --plan --approver --data-dir` (commits it; not safe to run concurrently with a live host sharing
    `--data-dir`).
  - `@kohaku-ui/admin-react`: the promotion card shows the candidate's generation kit/generatorVersion when
    known (`origin`, EN + JA copy).
  
  Fully additive: a catalog with no deprecated parts, a fixation store with no `intent.migrated` events, and a
  promotion record with no `origin` are all byte-identical to before this change.

- [#55](https://github.com/yosuque/kohaku/pull/55) [`730e625`](https://github.com/yosuque/kohaku/commit/730e62584b249056078792f6f646019cb225b049) Thanks [@yosuque](https://github.com/yosuque)! - Add `kohaku explain <requestId>` and Kohaku DevTools (`@kohaku-ui/admin-react/devtools`), answering "why
  did this view come out this way" from a request id alone: tier, cache hit/miss, the cache key's individual
  components, the L1/L2 decision flow (attempts, capability-negotiation downgrades, single-flight
  coalescing, token usage), capability scopes, and the related lineage events.
  
  - `ComposeTrace.cacheKeyParts` records the exact `CacheKeyParts` a compose's `cacheKey` was built from
    (the opaque, colon-joined `cacheKey` string cannot be split back apart after the fact).
  - `view.composed` / `component.generated` / `component.used` / `view.fallback` lineage payloads gain
    `correlationId`, `cacheKey`, `cacheKeyParts`, `generatorVersion`, `kit`, `fallback`, and a `decision`
    summary — all optional and omitted when unset, so every pre-existing event keeps its exact shape.
  - `host-mcp-apps`' MCP compose correlation id is now `mcp:<sessionId>:<jsonrpc id>` (or `mcp:<jsonrpc id>`
    for a session-less transport such as stdio), replacing the bare JSON-RPC request id.
  - `@kohaku-ui/client` reads a compose response's `X-Request-Id` header (`ComposeView.requestId`, the
    stream's `done` event), adds `KohakuClientConfig.onResponse`, and exposes `client.explain(requestId)` /
    the pure `buildExplainReport(events, spec?)`.
  - `kohaku explain <requestId> --rest <baseUrl>` renders the explain report as text or JSON (`--json`),
    optionally with capability scopes (`--spec <file>`).
  - `@kohaku-ui/admin-react/devtools`'s `KohakuDevTools` component (+ `withDevToolsCapture` for a
    "recent requests" quick-pick) renders the same report across six panels, on its own subpath decoupled
    from `AdminProvider`/`KohakuAdmin` (same dependency boundary as the package root: client / renderer-core
    / sandbox / spec-core only, never `renderer-react`).
  
  See docs/user-guide.md's "Kohaku DevTools and `kohaku explain`" section, including the
  `Access-Control-Expose-Headers: X-Request-Id` CORS requirement for a browser-hosted client.

### Patch Changes

- Updated dependencies [[`fcd4eb7`](https://github.com/yosuque/kohaku/commit/fcd4eb7c8c6608030d4f9045648a305fa2e5992f), [`5f1bbbd`](https://github.com/yosuque/kohaku/commit/5f1bbbd09fe1edb984a7b0f5a0c5212c3da628ea), [`cc17b7b`](https://github.com/yosuque/kohaku/commit/cc17b7bc3c96e49b1b74197ac20cd7a3d8ee0b47), [`730e625`](https://github.com/yosuque/kohaku/commit/730e62584b249056078792f6f646019cb225b049), [`730e625`](https://github.com/yosuque/kohaku/commit/730e62584b249056078792f6f646019cb225b049), [`730e625`](https://github.com/yosuque/kohaku/commit/730e62584b249056078792f6f646019cb225b049), [`5d167cb`](https://github.com/yosuque/kohaku/commit/5d167cb386cc1f91102644f8a99bd5b5c2949ce0), [`730e625`](https://github.com/yosuque/kohaku/commit/730e62584b249056078792f6f646019cb225b049)]:
  - @kohaku-ui/client@0.4.0
  - @kohaku-ui/renderer-core@0.4.0
  - @kohaku-ui/spec-core@0.4.0
  - @kohaku-ui/sandbox@0.4.0

## 0.3.0

### Minor Changes

- [#25](https://github.com/yosuque/kohaku/pull/25) [`71ee5a7`](https://github.com/yosuque/kohaku/commit/71ee5a7efb14ec43c082cba471ff302044992643) Thanks [@yosuque](https://github.com/yosuque)! - New package: the governance console (View Lineage / Analytics / Promotion review / Fixation) the sample's Admin page shipped with, now as embeddable React components. It talks to the host only through `@kohaku-ui/client` (inject a `KohakuClient`), takes an `AdminMessages` dictionary for i18n, follows renderer-core `ThemeTokens` via `--kohaku-color-*`, and keeps the sha256-identical promotion preview (direct sandbox mount). Product-specific pieces are slots: `toolbar`, `extraTabs`, `promotionDefaults`. Depends only on `client` + `renderer-core` + `sandbox` + `spec-core` (never `renderer-react` or `host-rest`); `apps/sample-web`'s Admin page is now a thin wrapper over it.

- [#32](https://github.com/yosuque/kohaku/pull/32) [`cf54c4e`](https://github.com/yosuque/kohaku/commit/cf54c4e305d6776ceafdf218758ead4d35467369) Thanks [@yosuque](https://github.com/yosuque)! - Governance console review fixes: unhandled rejections, thresholds, RBAC boundary, promotion actions, and acknowledgement.
  
  - **Unhandled rejections ([#8](https://github.com/yosuque/kohaku/issues/8)):** `useLineage` and `useFixations` now `.catch` their GET calls (guarded by the same `stillCurrent()` staleness check every data hook already uses): a 403 becomes the role explanation (`describeDeniedOperation`), anything else the generic `fetchFailed` text — surfaced via `notify` instead of an unhandled promise rejection. New message keys: `lineage.opRead` / `lineage.fetchFailed`, `fixations.opRead` / `fixations.fetchFailed`.
  - **Threshold refetch (4.1):** `promotionMinUses` / `fixationMinUses` are now fetched once per `(client, tenant)` by `AdminProvider` and exposed through `useAdmin()`; `usePromotions` and `useFixations` read them from context instead of each issuing their own `GET /analytics/summary` on every reload. `AdminProvider` (and `KohakuAdmin`) gain an optional `tenant` prop for this.
  - **`/ui` boundary ([#10](https://github.com/yosuque/kohaku/issues/10)):** `describeDeniedOperation` (renamed from `deniedMessage`) and `TIER_COLOR` move from the generic `/ui` subpath to the package root (`rbac.ts` / `tiers.ts`) — they are domain vocabulary (RBAC / session semantics, generation-tier identity), not presentation primitives. `describeDeniedOperation` also now distinguishes a 401 (`authRequiredMessage`, new message key — "sign in again") from a 403 `CAPABILITY_DENIED` (`deniedMessage`, the existing role explanation).
  - **Acknowledgement on the wire ([#9](https://github.com/yosuque/kohaku/issues/9), carried from the `@kohaku-ui/client` review):** the Promotions tab now sends `acknowledgedSuggestion: true` when the reviewer ticked the acknowledgement for a suggestion-bearing candidate approval (omitted otherwise). **Breaking (0.x):** carrying it required changing `PromotionCardProps.onAction`'s signature from `(kind, draft?)` to `(candidate, kind, draft?, opts?)` — a positional change, not an additive one — since both `PromotionCard` and `PromotionCardProps` are root exports of this package.
  - **"all" filter ([#15](https://github.com/yosuque/kohaku/issues/15)):** the Promotions tab's "all" status filter is now a plain read-only `GET /promotions` (via `promotion.list`), same as every other status — it no longer fires the side-effecting `promotion.evaluate` as a side effect of merely viewing the list. Extracting new candidates is now an explicit "Extract candidates" toolbar button (`evaluateButton`) that calls `promotion.evaluate` and reloads.
  - **Withdraw vs. unpublish (4.9):** `PromotionActionKind` gains `"unpublish"`. Both still call `PromotionsClient.withdraw` on the wire, but the reviewer-facing operation label (`opWithdraw` vs. new `opUnpublish`) and success notice (`withdrawnNotice`, reworded, vs. new `unpublishedNotice`) now differ by whether the candidate was already published.
  - **Cleanup (4.7):** `runPromotionAction` is extracted out of `PromotionsTab`'s JSX; `PromotionCard` is wrapped in `memo`, its query-path combination is computed via `useMemo`, and busy state is now per-card (`busyArtifactId`) instead of disabling every card while any one action is in flight. Stale plan-round references (R7 / R10 / "Task 4 fix round 1" / "Task 6" / "Task 8" / "B2") are removed from `theme.ts`, `ui.tsx`, and `draft.ts`'s comments; `PromotionDefaults` / `initialDraft`'s doc comments now describe the real prefill precedence (suggestion → product `initialDraftFor` → built-in `genericInitialDraft`).
  - **README (4.8):** documents the host prerequisite (`createKohakuRoutes` must wire `lineage` / `promotions` / `fixations` — the `kohaku init` starter does not yet), adds `zod` to the install line, and documents `authRequiredMessage` / the evaluate button / the root-vs-`/ui` boundary.

- [#25](https://github.com/yosuque/kohaku/pull/25) [`c451acd`](https://github.com/yosuque/kohaku/commit/c451acdd720210ce0f0f852446b69e91615584f2) Thanks [@yosuque](https://github.com/yosuque)! - The package root no longer exports the thirteen generic UI primitives (`card`, `Field`, `Empty`, `smallButton`, `StatCard`, `StatusBadge`, `BarRow`, `sectionTitle`, `selectStyle`, `TextAreaField`, `ErrorBanner`, `TIER_COLOR`, `deniedMessage`) alongside its domain API — they move to a new `@kohaku-ui/admin-react/ui` subpath. The root now carries only `KohakuAdmin`, the tabs, the hooks, `AdminMessages`/`defaultAdminMessages`, and the `NoticeKind`/`NotifyFn` types used by `AdminProvider`'s `onNotice` (those two stay on the root even though they're defined alongside the primitives). If your app imports any of the thirteen from the package root, switch that import to `@kohaku-ui/admin-react/ui`; every other import (`KohakuAdmin`, `AdminMessages`, etc.) is unaffected. This package has not been published yet, so this is a record of the change rather than a migration for existing consumers.

- [#29](https://github.com/yosuque/kohaku/pull/29) [`cd12831`](https://github.com/yosuque/kohaku/commit/cd12831667055a0d7aec31453dcc6a7e3448e47c) Thanks [@yosuque](https://github.com/yosuque)! - LLM auto-extraction of the promotion schema (advisory). `createPromotions` gains a `suggestSchema` hook, called fail-open at auto-nomination; `@kohaku-ui/evals` ships the reference extractor (`createSchemaExtractor`, stamped `l2-schema-extraction@0.1`) next to the judge, whose L2 rubric is now 0.4 with a `suggestion_fidelity` criterion. The proposal is persisted on the candidate, exposed as an additive optional `suggestion` on the candidate JSON, audited as `component.schemaSuggested`, and the reviewer's edits are audited as `component.schemaEdited`. `summarizeLineage` adds `review` (nominated → reviewed turnaround, zero-edit acceptances) and `promotions.schemaSuggested / schemaEdited`. `@kohaku-ui/admin-react`'s Promotions tab prefills from the proposal, shows a per-field diff and requires an acknowledgement before approving.
  
  **Note for consumers who never supply a schema (no `draft`/`suggestion` passed to `judge()`):** the default gate is unchanged. A later fix (see the `@kohaku-ui/evals` / `@kohaku-ui/lineage` changesets for the judge-fidelity / rubric-variant follow-up) made `judge()` drop `suggestion_fidelity` entirely (rather than auto-scoring it 1) and score the remaining criteria under exactly `l2PromotionRubricV0_3`'s own weights whenever neither a `draft` nor a `suggestion` is known, so a no-schema consumer no longer sees the +0.10 inflation this note originally warned about. Pinning `l2PromotionRubricV0_3` explicitly remains available but is no longer necessary for that reason. **`rubricVersion` in the persisted verdict always names the configured rubric** (`"0.4"` for the built-in default, even in this dropped-criterion case) — `rubricVariant: "no-schema"` is what records that `suggestion_fidelity` was dropped, not a version change.

### Patch Changes

- Updated dependencies [[`a26f9be`](https://github.com/yosuque/kohaku/commit/a26f9be35f5702287e79f67f13bd3298bfb73bc5), [`ad51284`](https://github.com/yosuque/kohaku/commit/ad5128464169d389e0c462c59184d411ba359d8e), [`cffc1aa`](https://github.com/yosuque/kohaku/commit/cffc1aac259bfdc8f22c48ae57427a809853924e), [`9e227c9`](https://github.com/yosuque/kohaku/commit/9e227c9dd2ceda6b9c2483296be4b4dc0e090bfd), [`cd12831`](https://github.com/yosuque/kohaku/commit/cd12831667055a0d7aec31453dcc6a7e3448e47c)]:
  - @kohaku-ui/spec-core@0.3.0
  - @kohaku-ui/client@0.3.0
  - @kohaku-ui/renderer-core@0.3.0
  - @kohaku-ui/sandbox@0.3.0
