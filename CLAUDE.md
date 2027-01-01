# WXYC Shared Library

This is the shared library for WXYC services, published to GitHub Packages as `@wxyc/shared`.

## Tag Stability Policy (READ BEFORE EDITING `.github/workflows/`)

This repo publishes reusable GitHub Actions workflows that other WXYC repos consume by tag:

- `check-charset-corpus-drift.yml` — consumed as `WXYC/wxyc-shared/.github/workflows/check-charset-corpus-drift.yml@gha/v1` (14 consumers as of 2026-08-07)
- `check-api-spec-drift.yml` — consumed as `WXYC/wxyc-shared/.github/workflows/check-api-spec-drift.yml@gha/v1` (added by #323 for #319; no consumers yet — the Python services adopt it as part of library-metadata-lookup#1159 / request-o-matic#218)

`gha/v1` is a **moving major tag**. It points at the latest commit on `main` that is non-breaking for the v1 contract. Consumers pin to `@gha/v1` to opt into compatible improvements; they pin to a SHA only if they want frozen behavior.

**One tag covers every reusable workflow in this repo, but each workflow is its own contract.** That is a known wart, not a design: a `gha/v2` cut forced by a break in one workflow freezes `gha/v1` for consumers of the *other* workflows, so no future non-breaking improvement can reach them without violating the freeze. Splitting into per-workflow tags (`charset/v1`, `spec-drift/v1`) is the fix; it is deliberately not coupled to any one change. Until then, weigh a `v2` cut against every consumer set, not just the one whose workflow broke.

**Pinning `@gha/v1` on `uses:` does not pin everything.** It pins the workflow YAML. The *script* the workflow executes comes from whatever the `wxyc-shared-ref` input says, which defaults to `main`. A consumer that pins `@gha/v1` and leaves `wxyc-shared-ref` unset therefore runs tagged YAML against main's script — 4 of the 14 charset consumers (request-o-matic, wikidata-cache, archive, wxyc-archive-search) are in that state as of 2026-08-07. Either set `wxyc-shared-ref: gha/v1` everywhere or drop the input; the mixed state means "pinned to `gha/v1`" is not a statement about what actually ran.

### Before changing any reusable workflow, decide: is this breaking?

A change is **breaking** if it does any of the following to a `workflow_call`-enabled file:

1. Adds a new required `inputs:` entry, or removes/renames an existing input.
2. Adds a new required `secrets:` entry, or removes/renames an existing secret.
3. Removes or renames an `outputs:` entry.
4. Changes the default value of an existing input in a way a consumer could depend on.
5. Changes observable behavior consumers rely on — e.g. the job no longer fails on a condition it previously failed on, the runner OS major version bumps, a step that produced an artifact stops producing it.

Anything else is **non-breaking**: bugfixes, perf work, internal refactors, *additive* optional inputs/outputs/secrets, dependency bumps that don't change observable behavior.

**Rule 5 is about the runner OS, not about action majors.** An `actions/checkout@v6→v7` or `actions/setup-node@v6→v7` bump inside a reusable workflow is a dependency bump under the non-breaking list above, provided `runs-on` is unchanged and no input/secret/output/permission moved with it. This came up concretely: `gha/v1` sat at `1858cba` for 2.5 months while `main` carried exactly those two bumps (`484b3d8`, `867d35f`, both 2026-07-16), and reading rule 5 to cover them would have cost a `gha/v2` migration across 12 repos to deliver a zero-behavior change. Check `git diff gha/v1 origin/main -- .github/workflows/<file>.yml` before assuming a long tag lag means a large contract delta — most commits on `main` never touch a published workflow.

**Adding a brand-new `workflow_call` file is additive and non-breaking — but the tag still has to move for anyone to reach it.** A file that does not exist at `gha/v1` makes `uses: …@gha/v1` fail at *workflow startup*, not at a step, so the consumer sees a run with no jobs rather than a useful error. "Additive, so no tag action needed" is the trap; the correct reading is "additive, so the non-breaking bump procedure applies." (WXYC/wxyc-shared#319's Constraints section originally said the former, and #323 said the latter — this paragraph is the reconciliation.)

### The bump procedure

**Non-breaking change** — re-point `gha/v1` at the new commit after merge:

```bash
git fetch origin
git tag -f gha/v1 origin/main
git push --force origin gha/v1
```

**Breaking change** — *do not move `gha/v1`*. Cut `gha/v2` instead:

```bash
git tag -a gha/v2 -m "v2: <one-line summary of what broke>" origin/main
git push origin gha/v2
```

Then file a migration ticket in every consumer repo that pins `@gha/v1` for this workflow.

**Do not size that migration with `gh search code`.** The code-search index lags and silently under-reports: on 2026-08-07 it returned 6 consumers of `check-charset-corpus-drift.yml` when the true count was 14 — it missed `wxyc-etl`, which publishes the org's *other* reusable workflow. Enumerate by walking every repo's workflow directory instead:

```bash
for r in $(gh repo list WXYC --limit 100 --json name --jq '.[].name'); do
  gh api "repos/WXYC/$r/contents/.github/workflows" --jq '.[].path' 2>/dev/null \
    | while read -r p; do
        gh api "repos/WXYC/$r/contents/$p" --jq '.content' 2>/dev/null | base64 -d \
          | grep -q 'wxyc-shared/.github/workflows/<file>.yml@' && echo "$r $p"
      done
done
```

A missed consumer is worse than a slow search: it stays on a frozen `gha/v1` after everyone else migrates, and nobody finds out until its next scheduled run fails.

### Why this matters

Force-pushing `gha/v1` past a breaking change silently breaks every consumer's CI the next time their workflow fires. Consumers have no signal — the `@gha/v1` ref is the same string they had yesterday. The cost of cutting `gha/v2` is one tag and one round of consumer PRs; the cost of breaking `gha/v1` is debugging in a dozen repos at once.

### Caller permissions contract

Callers of `check-charset-corpus-drift.yml` must grant at minimum:

```yaml
permissions:
  contents: read
  packages: read   # `npm pack @wxyc/shared` authenticates to npm.pkg.github.com via the caller's GITHUB_TOKEN, forwarded as the `npm-token` secret
```

Granting less makes the `npm pack` step fail with an opaque 401 — the workflow does fail (not startup_failure), but `--silent` suppresses the error message and a reader of the caller's `permissions:` block won't see why.

**Both sides must declare every forwarded scope.** Reusable-workflow permissions intersect (caller ∩ callee) at job dispatch, and the intersection also governs the GITHUB_TOKEN the caller forwards into `secrets.npm-token`. Concretely: if the callee declares only `contents: read`, the forwarded token gets narrowed to `contents: read` regardless of what the caller granted — `npm pack` will 401. This file therefore declares `permissions: contents: read + packages: read` at workflow level even though no step in this file uses `packages: read` directly; it's there so the caller's grant can survive the intersection. The 2026-05-12 → 2026-05-14 org-wide drift outage (commit `a90dc3a` first added the narrow `permissions: contents: read` block; PR fixing it added `packages: read` back) is the receipt.

**Escalating the required caller permissions is itself a breaking change** (rule 5 above — observable behavior). If a revision of this workflow needs another scope from the caller (e.g., `id-token: write` for OIDC), cut `gha/v2` and migrate consumers. The asymmetry matters: dropping a required scope is non-breaking; adding one breaks every caller that hardened to the previous floor.

Watch for the **caller-callee narrowing trap** when changing the workflow's own `permissions:` block: if a reusable workflow declares `contents: write` at the workflow level (e.g., to push tags) but its callers hardened to `contents: read`, the matrix run startup_failures with no jobs and no obvious error. See [WXYC/Backend-Service#857](https://github.com/WXYC/Backend-Service/issues/857) (silent for 10 commits across 2 days) and PR [#858](https://github.com/WXYC/Backend-Service/pull/858) for the recovery pattern. `check-charset-corpus-drift.yml` is read-only today, so it can't trip this — but the trap applies to any future revision that takes a write scope, and a `gha/v2` migration is the safest way to surface it.

## Architecture

This package provides:
- **DTOs** (`@wxyc/shared/dtos`) - Generated from OpenAPI spec (`api.yaml`)
- **Auto-DJ** (`@wxyc/shared/auto-dj`) - Auto-DJ type contracts: the orchestrator <-> Arduino management-channel messages + virtual switch API, plus a discriminated-union type and type guards
- **Auth Client** (`@wxyc/shared/auth-client`) - Better Auth client with role/capability system
- **Validation** (`@wxyc/shared/validation`) - Shared validation utilities
- **Test Utilities** (`@wxyc/shared/test-utils`) - Fixtures and factories for testing

## Key Files

- `api.yaml` - OpenAPI 3.0 spec, single source of truth for API types
- `tsup.config.ts` - Build configuration with multiple entry points
- `src/auth-client/` - Authorization system with roles, capabilities, and branded types

## Authorization Model

The auth system has two dimensions:

1. **Roles** — a chain: member < dj < musicDirector < stationManager. **This repo owns role identity and order only**: `ROLES` (the chain's single declaration, highest first), `ROLE_ALIASES` + `canonicalizeRole()` (the one alias table — fail-closed, for servers), and `Authorization`/`roleToAuthorization` (the ascending numeric projection — fail-open to `NO`, for client display gating; pinned against `ROLES` by test). **Permission grants live in Backend-Service's `auth.roles.ts`, not here.** The chain is not enforced by any runtime fallback — Backend-Service's middleware checks each role's flat grant set, and a CI invariant there proves the grants are monotone along this chain. This package deliberately carries no grant table: the JWT transports a role, not a permission set, so a client-side copy could only drift (one did — `ROLE_PERMISSIONS`, removed in 5.0.0 with zero external consumers). A client needs thresholds (`roleToAuthorization(...) >= MD`), never per-resource grants.
2. **Capabilities** (cross-cutting): `editor`, `webmaster`, `reviews_beta`, `archive_admin` - can be granted to any user. The escape hatch for anything that can't be expressed monotonically along the role chain.
   - `reviews_beta`: its holder sees the review screens while they are open to staff only. A music director or station manager can grant or remove it, per account (no capability delegates it; music directors use `PUT`/`DELETE /reviews/reviewers/{id}/reviews-beta`, never better-auth admin); it is removed once the screens open to every DJ.
   - `archive_admin` (screen label "Archive admin", exported in `CAPABILITY_LABELS`): the powers over the auto DJ, the station word list and the certification views that do not follow the role chain. A station manager grants or removes it per account; no capability delegates it.

Use `Authorization` enum for numeric comparisons, branded types (`RoleAuthorizedUser`, `CapabilityAuthorizedUser`) for compile-time enforcement. When adding an alias string, remember `ROLE_ALIASES` is pinned by deep-equal in Backend-Service's `shared-type-compatibility.test.ts` — a widening here deliberately turns BS CI red on its next dependency bump so the admin-flag implications get reviewed there, not discovered.

## Publishing

Published to GitHub Packages on version tags. The version bump lands by PR, like any other change; never push it straight to `main`. Several services install this package, and a PR runs the checks before anything is published.

1. On a branch, raise the version without tagging, and commit `package.json` and `package-lock.json` as `chore(release): @wxyc/shared vX.Y.Z`:
   ```bash
   npm version patch|minor|major --no-git-tag-version
   ```
2. Open a PR and rebase-merge it once the checks are green.
3. Tag the commit that landed on `main`, and push only that tag:
   ```bash
   git fetch origin
   git tag -a vX.Y.Z -m vX.Y.Z "$(gh pr view <number> --json mergeCommit --jq .mergeCommit.oid)"
   git push origin vX.Y.Z
   ```

Don't tag the branch commit: a rebase-merge gives it a new hash, so the tag would point at a commit that is not on `main`.

Pushing the tag is what publishes. `.github/workflows/publish.yml` builds, tests and publishes from it.

## Code Generation

DTOs are generated from `api.yaml`. TypeScript uses `openapi-typescript` (pure Node.js); Swift and Kotlin use the Java-based `openapi-generator-cli`; Python uses `datamodel-code-generator` via a standalone script rather than an npm one-liner (see below):
```bash
npm run generate:typescript  # TypeScript types (openapi-typescript, no JVM)  -> src/generated/
npm run generate:python      # Python pydantic models (datamodel-codegen)     -> generated/python/
npm run generate:swift       # Swift types (openapi-generator-cli, requires Java)  -> generated/swift/
npm run generate:kotlin      # Kotlin types (openapi-generator-cli, requires Java) -> generated/kotlin/
```

The TypeScript codegen script (`scripts/generate-models.js`) produces:
- `src/generated/openapi-types.d.ts` -- raw openapi-typescript output
- `src/generated/models/index.ts` -- re-export layer with const objects for enums

All four output trees are **in-repo and gitignored** (`src/generated/`, `generated/`) — they're regenerated artifacts, never committed here.

### Output locations and consumers

**`generate:typescript` and `generate:swift` produce output real consumers vendor; `generate:python` and `generate:kotlin` are still local reference trees only.** TypeScript ships the DTOs in the published package; Swift's `generated/swift/` is vendored directly into **three** downstream trees, each pinned by its own `contract-version.json` (see "Swift codegen uses the `swift6` generator" below). Editing this repo's codegen flags for TypeScript or Swift is therefore a real change for a downstream repo; editing Python or Kotlin flags changes nothing until each of those gets its own migration — the "Who'd notice a change here" column is the one to read before assuming otherwise, per repo, not per language.

| Script | Output (gitignored) | Who'd notice a change here | Where those types actually come from |
|---|---|---|---|
| `generate:typescript` | `src/generated/` | **Backend-Service, dj-site** | Imported from the published `@wxyc/shared/dtos` |
| `generate:python` | `generated/python/` | Nobody yet | Canonical script now lives here (`scripts/generate-python-models.sh`, #107); both Python services still run their own unmigrated local copy (see below) until each ships its own migration PR |
| `generate:swift` | `generated/swift/` | **wxyc-ios-64, wxyc-dj-ios, wxyc-swift-auth** | All three vendor this output directly, each regenerated against its own pinned wxyc-shared commit: ios-64 into `Shared/WXYCAPIModels/` (WXYC/wxyc-ios-64#598), dj-ios into `Packages/WXYCAPIModels/` (WXYC/wxyc-dj-ios#75, merged 2026-08-17 — ~262 files), and wxyc-swift-auth into `Sources/WXYCAuth/Generated/` (WXYC/wxyc-swift-auth#2). dj-ios keeps a handful of DTOs hand-authored alongside the vendored tree (`Packages/WXYCAPI/Sources/WXYCAPI/DTOs/`), each for a reason its CLAUDE.md records per type — a deliberate residue, not an unmigrated remainder. **They are not symmetric on `Infrastructure/`** — see the `CalendarDate` section below, which is where that asymmetry bites. **wxyc-swift-auth is the one that vendors a *subset*** — see below |
| `generate:kotlin` | `generated/kotlin/` | Nobody | WXYC-Android hand-authors types mirroring `api.yaml` |

**Where the Python models really come from, and where that's headed.** As of #107, the canonical Python codegen script is `scripts/generate-python-models.sh` in this repo, living next to `api.yaml`. That colocation solves only half of what its two predecessors had to do: those scripts lived in the *consumer* repo and had to go find the spec elsewhere (a sibling wxyc-shared checkout, worktree-aware via `git rev-parse --git-common-dir`, or a GitHub download), while this one already has the spec next door. It does **not** solve the other half — locating *this script* from a consumer repo — and the org's global CLAUDE.md requiring a worktree for all new development makes that the normal case, not an edge case: a caller's cwd is typically `<repo>/.worktrees/<branch>`, and a plain `../wxyc-shared` from there resolves to `<repo>/.worktrees/wxyc-shared`, which doesn't exist. It takes `--input`/`--output`/`--ref` flags, defaults to this repo's own `api.yaml` -> `generated/python/models.py`, and downloads from `raw.githubusercontent.com` only in the fallback case of being invoked without a local `api.yaml` at all — see "Pinning the spec ref" below for what `--ref` controls on that download and why #319 made it necessary. **Today, both Python services still run their own pre-#107 copy** — `scripts/generate_api_models.sh` in [library-metadata-lookup](https://github.com/WXYC/library-metadata-lookup/blob/main/scripts/generate_api_models.sh) and [request-o-matic](https://github.com/WXYC/request-o-matic/blob/main/scripts/generate_api_models.sh) — and commit the result as `generated/api_models.py` in their own repo; migrating each one onto the shared script is separate, per-repo follow-up work (their own PR, their own review), not part of #107's change here. Once a consumer migrates, the worktree-safe invocation is:

```bash
WXYC_SHARED="$(dirname "$(git rev-parse --git-common-dir)")/../wxyc-shared"
bash "$WXYC_SHARED/scripts/generate-python-models.sh" --output generated/api_models.py
```

run from anywhere inside the consumer's own checkout, worktree or not — `git rev-parse --git-common-dir` reports the consumer's main repo root even from inside a linked worktree, so `../wxyc-shared` resolves relative to *that*, not to cwd (verified byte-identical against LML's current output, modulo the regenerate-with header line, when run this way — `ruff format` picks up the *consumer's* `pyproject.toml` line-length because the output path lives inside their tree).

The `datamodel-code-generator` version pin — previously three-way drifted (LML `datamodel-code-generator[http]==0.56.1`, request-o-matic `datamodel-code-generator==0.57.0`, this repo unpinned) — now lives in exactly one place: `DATAMODEL_CODEGEN_PIN` inside `scripts/generate-python-models.sh`, currently `datamodel-code-generator[http]==0.56.1`. When `uv` is available the script runs that exact version on a pinned interpreter (`uvx --python 3.12`), ignoring whatever else is on PATH or in a local venv. That is **not** a full lockfile, though: black, isort, and pydantic are pulled in transitively and left to float, and 0.56.1 still formats via black+isort by default (it emits a `FutureWarning` saying so) — a transitive release that changes formatting output can still produce a different diff on two machines that both honor this pin. "The generator version and interpreter are pinned" is the accurate claim; "output is guaranteed byte-identical everywhere" is not one this script makes. Without `uv` it falls back to a local `.venv`/PATH-resolved `datamodel-codegen` (found by walking up from the invocation directory looking for `.venv/bin/datamodel-codegen`, nearest match wins — not against this repo's own checkout, which would never find a consumer's venv, and not just the caller's bare cwd, which misses a `.venv` sitting at an ancestor whenever the script is invoked from a subdirectory of the caller's repo. An earlier version of this fix jumped straight to the caller's git-derived repo root instead, which regressed the opposite layout — `.venv` living beside a subdirectory's own `pyproject.toml`, not at the repo root — and depended on `git` being installed at all; the upward walk needs neither git nor any particular directory layout, so it is a strict superset of both the original bug and that regression. See #311.) and warns, without failing, if that binary's version doesn't match the pin. **This is why #107 was sequenced ahead of #302** (`--strict-nullable`): with three invocations there were three places to add the flag and three places for it to drift further; with one, it's one edit. request-o-matic's own pin (0.57.0) does not automatically become 0.56.1 by this repo's script existing — reconciling it is part of that consumer's migration PR, not something this repo can do on request-o-matic's behalf.

For Kotlin the hand-authored types still live in the consumer repo. Swift no longer works that way: **both** Swift consumers vendor this repo's generated output (see "Swift codegen uses the `swift6` generator" below). `wxyc-dj-ios`'s remaining hand-authored DTOs (`Packages/WXYCAPI/Sources/WXYCAPI/DTOs/`) sit *beside* its vendored `Packages/WXYCAPIModels/`, not instead of it, and its CLAUDE.md gives a per-type reason for each — a wire shape `api.yaml` doesn't actually match, a field the app deliberately never sends, an enum whose generated cases the UI already switches over exhaustively. Read that table before assuming any given one is just waiting on a migration. (`library-scanner`, formerly a Swift consumer, is now an archived/read-only repo.)

Migrating each consumer onto the generated output is tracked separately, blocked by this output-path fix (#197): WXYC/WXYC-Android#25 and WXYC/wxyc-ios-64#412 remain; WXYC/wxyc-dj-ios#75 is **done** (closed; PR WXYC/wxyc-dj-ios#78 merged 2026-08-17). All are sub-issues of the codegen umbrella #106. Once a consumer migrates, its `-o` path (or its own build step) should point at wherever that repo checks the generated client in; until then these stay in-repo.

### Swift codegen uses the `swift6` generator

`generate:swift` runs `openapi-generator-cli` with `-g swift6` against `openapi-config/swift6.yaml` (the `swift5` generator and its `openapi-config/swift.yaml` are retired — `swift5` doesn't emit `Sendable`, which is a hard requirement for Swift 6 strict-concurrency consumers like `wxyc-ios-64`). The `swift6` templates bake `Sendable, Codable, Hashable` onto every generated model unconditionally — there's no `sendable` flag to toggle. `swift6.yaml` also sets `enumUnknownDefaultCase`/`oneOfUnknownDefaultCase` so unrecognized enum/oneOf values decode into an `unknownDefault` case instead of throwing, matching the degrade-don't-throw discipline the mobile consumers rely on.

**One consumer vendors a subset, and the difference matters when reading a diff of this repo's Swift output.** `wxyc-ios-64` and `wxyc-dj-ios` vendor the whole of `Models/`; `wxyc-swift-auth` vendors only the 16 schemas reachable from the non-device `/auth/*` operations, demotes its `Infrastructure/` copies to `internal`, and enforces both with a `$ref` closure computed from `api.yaml` (WXYC/wxyc-swift-auth#2). That is deliberate rather than an unmigrated remainder: that package lands in *both* apps' dependency graphs alongside their own full trees, so vendoring everything would put a third public copy of every app-facing schema into each graph. Two consequences for edits here. Adding a schema `$ref`'d from an auth operation **breaks that repo's regen** until its allow-list names it — by design, since an allow-list silently drops what nobody classified. And renaming or re-scoping an auth schema is a three-consumer change, not a two-consumer one.

Two gotchas, both verified against the current `api.yaml`:

1. **`identifiableModels: false` is required, not cosmetic.** Its swift6 default is `true`. Left on, the synthesized oneOf catch-all (e.g. `V2FlowsheetLatestGet200Response`) gets an `extension … : Identifiable {}` with no `id` conformance, and the generated package fails to compile. `swift6.yaml` sets it to `false`, which drops every `Identifiable` extension — verify with `grep -rl ": Identifiable" generated/swift | wc -l` (should be `0`).
2. **`generateApis: false` does not suppress the `APIs/` directory under `swift6`.** It still emits `Sources/WXYCAPI/APIs/DefaultAPI.swift` (~148KB) and friends even though this repo only wants models. That's harmless for the in-repo reference tree, but any consumer that vendors `generated/swift` (WXYC/wxyc-ios-64#598 and future Swift consumers) must drop `APIs/` themselves — don't rely on the config to keep it out.

### `format: date` maps to `CalendarDate`, not `Foundation.Date` (WXYC/wxyc-shared#351, #357)

`format: date` and `format: date-time` are **not the same wire concept**, and the Swift generator must not treat them as one. `format: date-time` is a true instant — a point on the UTC timeline — and `Foundation.Date` is the correct type for it; those 65 sites are untouched by anything below. `format: date` is a **calendar date**: a day on a wall calendar with no time-of-day and no timezone. The 10 in `api.yaml` today are `CatalogExportRow.rotation_kill_date`, `Review.add_date`, `RotationEntry.add_date`/`.kill_date`, `RotationRowSummary.add_date`/`.kill_date`, `Rotation.rotation_add_date`/`.rotation_kill_date`, `KillRotationRequest.kill_date`, and `Concert.starts_on`, plus the two `GET /concerts` `from`/`to` query params. `Rotation.add_date` is deliberately not on this list: WXYC/Backend-Service#2349-class — it is a raw Postgres `timestamptz` rendering, not RFC 3339 in either shape, so it carries no `format` at all (see the `#228` block in `tests/api-spec.test.ts`). Decoding a calendar date into `Foundation.Date` fabricates a UTC-midnight instant the value never had, which silently renders a day early for any client west of UTC and re-encodes as a date-time (`"2026-08-20T00:00:00.000Z"`) instead of round-tripping the bare `"2026-08-20"` the server expects.

`openapi-config/swift6.yaml` fixes this with a format-scoped mapping:

```yaml
typeMappings:
  date: CalendarDate
```

The #355 spike confirmed this generator version keys `typeMappings` on the OpenAPI `format`, not the base `type` — mapping `date` retargets exactly the 10 `format: date` schema properties plus the 2 `GET /concerts` query params, 12 spec sites in all, and leaves all 65 `format: date-time` properties on `Date`. Verified by exhaustive diff, not sampling.

Downstream of those 10 spec properties the generator emits **12** `CalendarDate` property declarations across **8** model files, and the gap is worth knowing before you conclude a count is wrong: `RotationWithAlbum` is an `allOf` over `RotationEntry`, which the generator flattens, so `add_date`/`kill_date` are emitted twice. The eight files are `CatalogExportRow`, `KillRotationRequest`, `Review`, `Concert`, `RotationEntry`, `Rotation`, `RotationRowSummary`, and `RotationWithAlbum`; the 2 query params land in `APIs/`, which this repo's vendoring consumers drop. Alongside them 67 `Date` property declarations are unmoved — a *composite*-expanded count, likewise not equal to the 65 spec sites, and for the same reason; unlike the two counts above, this one is not re-derived here (it needs a full `allOf` graph walk or an actual generator run, not a line count) and may itself be stale. **All of these are live numbers, not constants** — re-derive the two spec-site counts (`grep -c 'format: date$' api.yaml`, `grep -c 'format: date-time' api.yaml`) rather than trusting this paragraph. It has already gone stale once, and instructively: written against api.yaml 1.36.0 it read "9 schema properties + 2 query params (11 sites)" and "43 `format: date-time`", both of which were exactly right *then*. Ten minor versions later `format: date` had fallen to 9 and `date-time` risen to 52, so a rebase turned two correct numbers into two wrong ones with nothing failing — and it happened again: WXYC/wxyc-shared#228's `Rotation` reconciliation first pushed `format: date` sites to 10 (adding `rotation_add_date`, and for the first time counting `RotationRowSummary`'s pre-existing pair) without updating this paragraph or the model-file list below it, then a same-PR fix to `Rotation.add_date`'s wrongly-claimed format (it is a raw `timestamptz` render, not RFC 3339 — see the property's own description) dropped the schema-property count to 9. The counts are worth stating — they are what "verified by exhaustive diff, not sampling" means concretely — but they are a measurement of a moving target, and any PR that sits long enough to be rebased must re-take it.

`typeMappings` only substitutes the emitted type *name* — it does not synthesize the type. `CalendarDate` itself is hand-vendored at `openapi-config/swift-support/CalendarDate.swift` (`Codable` via `singleValueContainer` to/from the bare `YYYY-MM-DD` string, `Comparable` by `(year, month, day)` tuple with no `Calendar`/`TimeZone` in the comparison, `Sendable`, `Hashable`; the sanctioned instant→day bridge is `init(_:in:)`/`today(in:)`, so that conversion idiom exists in exactly one place instead of being reinvented per call site). The `postgenerate:swift` npm hook (`scripts/copy-swift-support-files.js`) copies it into `generated/swift/Sources/WXYCAPI/Infrastructure/` immediately after `generate:swift` runs — npm invokes `post<script>` hooks automatically, so this is ordinary generator output with no manual step for a consumer to remember. That destination is *derived* from `swift6.yaml`'s own `projectName`/`useSPMFileStructure` rather than hardcoded (see `tests/calendar-date-codegen.test.ts`), because this repo's CI never runs `generate:swift` (next paragraph) — a `projectName` rename is the one desync a plain existence check can't catch.

**CI typechecks `CalendarDate.swift` directly, not through `generate:swift`.** This repo's CI has no Java step (Java-based codegen — `generate:swift` and `generate:kotlin` — has always been dev-only here), so it can never run the generator to prove the support file still compiles. `.github/workflows/ci.yml` instead runs `swiftc -typecheck -swift-version 6 -strict-concurrency=complete` against the file directly, in a pinned `swift:6.2.4-noble` Docker container matching `wxyc-ios-64`'s Swift 6.2 toolchain. The flags are load-bearing: a bare `swiftc` typechecks in Swift 5 mode, which would pass code that fails to compile in `wxyc-ios-64`'s `swift-tools-version:6.2` / strict-concurrency package.

The behavioral test suite for `CalendarDate` (round-trip, timezone-shift regression, total ordering, malformed-input rejection, leap years, instant→day bridging) lives in `wxyc-ios-64` (WXYC/wxyc-ios-64#941), not here — that repo is `CalendarDate`'s compilation home and the only place with a Swift test runner in CI.

**The adoption gate, stated so it is satisfiable.** #357's Constraints originally borrowed wxyc-ios-64#941's rule that a consumer's regen diff must come back *empty*, a non-empty one being its own red flag. That rule is sound for a regen at an unchanged pin and unreachable for this change: both Swift consumers pin api.yaml **1.36.0** against a `main` now past **1.47.0**, so any regen at a bumped pin necessarily carries ten minor versions of unrelated schema drift. The gate that means what the empty-diff rule was reaching for is: **the `CalendarDate`-attributable hunks are exactly the retyped `format: date` properties plus the new `Infrastructure/CalendarDate.swift`, and nothing else in the diff traces to this change.** Everything else in that diff is the pin bump's business, reviewed on its own terms.

**Consumers that stage `Infrastructure/` through an allow-list must add `CalendarDate.swift` in the same PR as the pin bump.** The two Swift consumers are not symmetric here, and only one is exposed. `wxyc-ios-64` does `rsync -a --delete .../Infrastructure/` and picks up new generator support files for free. `wxyc-dj-ios` deliberately does not: its `scripts/regenerate-api-types.sh` rsyncs `Models/` whole but stages `Infrastructure/` through a six-name `INFRA_KEEP` allow-list, because most of the generator's full `Infrastructure/` output is an HTTP client a models-only package never calls, and one file in it is actively harmful: `Extensions.swift` declares `extension String: @retroactive CodingKey`, whose `String.init?(intValue:)` wins overload resolution wherever `String.init` is passed as a bare function value over an `Int`, so `[1, 2, 3].map(String.init)` yields `[nil, nil, nil]` — app-wide, no import required at the use site, from the moment the module is linked. So a dj-ios regen at a pin carrying this change vendors six models referencing a type it just filtered out — *cannot find type 'CalendarDate' in scope*. Its count guard cannot catch this: `(( STAGED_INFRA == ${#INFRA_KEEP[@]} ))` counts a staging directory built by looping over `INFRA_KEEP`, so it is equal by construction. Tracked as step 1 of WXYC/wxyc-dj-ios#79, which must land in the *same* PR as dj-ios's pin bump, never after it.

### Python codegen and `nullable` on required fields

`scripts/generate-python-models.sh` runs `datamodel-codegen` **with `--strict-nullable`** (#302): a `required` + `nullable: true` property generates as `X | None = Field(...)` — the value nullable, the key still required (the ellipsis is pydantic's required marker, not a default). This is what makes the required-but-nullable idiom this spec uses wherever a null carries meaning (`BulkResolveProvenanceEntry.confidence`, `BulkResolveTrackIdentity.resolved_artist_name`, `CompilationTrackSuggestions.discogs_release_id`) actually expressible through the generated Python models. A bats test pins the flag's presence; don't remove it, and don't reshape `api.yaml` to route around the generator.

**The retained side effect (know it before regenerating a consumer):** the same flag stops *optional non-nullable* properties from generating as `Optional` (that was a byproduct of the old defaulting bug, not the contract). After a consumer regenerates, explicitly passing `None` to those fields raises `ValidationError`, and inbound JSON `null` for them becomes a 422. The measured blast radius at 1.30.0 was 72 changed field declarations — 36 widened (the fix), 36 narrowed (the side effect) — and the narrowed list lives in #302. Each Python consumer (library-metadata-lookup, request-o-matic) audits its construction sites and inbound-null surface as part of its own regen PR; LML's audit found seven production sites needing present-but-null guards (Discogs API and cache reads), fixed ahead of its regen. **Until a consumer's regen ticket merges (LML: library-metadata-lookup#1153; ROM: request-o-matic#218), that repo's committed `api_models.py` still has the old non-Optional shapes — do not write producer code that emits the documented nulls against an unregenerated model.**

### Python codegen and `format: uri` on the streaming URL fields (#428)

`api.yaml` annotates the five streaming URL fields (`spotify_url`, `apple_music_url`, `youtube_music_url`, `bandcamp_url`, `soundcloud_url`, in `FlowsheetEntryFields`, `FlowsheetV2TrackEntry`, `AlbumMetadata`, `StreamingLinks` and `DiscogsMatchResult`) with `format: uri`, purely as documentation. `datamodel-codegen`'s default mapping for `type: string, format: uri` is pydantic's `AnyUrl`, which validates **at construction** — and these five fields carry pre-existing malformed/wrong-shaped stored values (WXYC/Backend-Service#1710), so a naive regen would turn already-persisted rows into hard decode failures on read. The intake schemas are outside those five: `IntakeItem` declares `spotify_url`, `apple_music_url` and `bandcamp_url` as plain strings, and `NewIntakeItemRequest` and `IntakeItemPatch` declare `bandcamp_url` as a plain string bounded by `maxLength: 512` (it is validated server-side as an https `bandcamp.com` link), so none of them has a `format: uri` for the generator to turn into `AnyUrl`. TypeScript (`string | null`) and Swift (`String?`) codegen treat `format: uri` as documentation-only; **Kotlin does not** — `openapi-generator`'s kotlin generator emits `val spotifyUrl: java.net.URI? = null`, the same construction-time parse of stored values that this pin exists to avoid, so a Kotlin consumer regenerating models has to pin these five fields to `String` itself or accept decode failures on the pre-guard rows. `scripts/generate-python-models.sh` makes Python match the documentation-only consumers by running a **post-generation substitution**, `pin_streaming_url_fields_to_str()`, that rewrites exactly those five fields' generated type from `AnyUrl` back to `str`, leaving every other `format: uri` field (the archive presigned-GET `url`, the OAuth device-flow `verification_uri`/`verification_uri_complete`) untouched.

**Why a post-generation substitution and not a codegen flag.** Two `datamodel-codegen` 0.56.1 flags look like they should do this field-scoped and don't: `--type-mappings 'string+uri=string'` is documented as format-scoped but is actually document-wide — it retargets every `format: uri` field in the spec. `--type-overrides '{"Model.field": "path.To.Type"}'` is documented as `"Scoped: ... replaces specific field only"`, but that claim does not hold for format-derived types — verified empirically (2026-08-31): overriding `StreamingLinks.spotify_url` alone also flipped the unrelated `DeviceCodeResponse.verification_uri` to the override target. Neither flag can express "these five fields only," which is exactly what #428's decision requires, so the pin is a regex substitution over the generated file instead — see the function's own comment in `scripts/generate-python-models.sh` for the mechanics and the exact field-line shapes it has to handle. Any leftover unused `from pydantic import AnyUrl` (only possible if some future regen removes every other `format: uri` field) is cleaned up by the `ruff check --fix` step that already runs after this one — no import bookkeeping needed in the pin itself.

**The pin is line-anchored, so it fails open against a shape it wasn't written for — a hard AST post-condition catches that.** The sed only matches `fieldname: AnyUrl` on one line. Adding `--use-annotated` to `run_codegen` (not done today, but verified against both the pinned 0.56.1 and 0.76.0) makes a described field — all five of these carry a description — generate instead as a multi-line `Annotated[AnyUrl | None, Field(description="...")]`, which the sed never matches; `pin_streaming_url_fields_to_str()` still returns 0, silently. `verify_streaming_url_fields_pinned()`, run immediately after the pin, closes that: it parses the generated file as Python, walks every class's `AnnAssign` nodes, and for each of the five field names asserts the annotation resolves to plain `str` — a structural check, not another line-anchored pattern, so it catches any future shape the sed doesn't handle, not just the one reproduced above. A bats test (`the AST post-condition fails loudly when the sed pin no-ops`) proves this by shadowing `sed` with a passthrough stub, simulating the pin no-op-ing for any reason.

**The post-condition is an allowlist (`is it str?`), not a denylist on the token `AnyUrl` (#466).** A denylist reads the field's own annotation and resolves no indirection, so it failed open through a named `$ref` schema. `api.yaml`'s `DiscogsMatchResult` says these fields "will be migrated to use `$ref` in a future version", and this generator wraps a named scalar schema in a `RootModel` — 1.56.0 already emits `class Url(RootModel[constr(max_length=2048)])`. After that migration one of the five generates as `class StreamingUrl(RootModel[AnyUrl])` plus `spotify_url: StreamingUrl | None`: the sed doesn't match it, the annotation holds no `AnyUrl` token, and a denylist reports nothing while the field decodes as a validated `AnyUrl` anyway — precisely the outcome #428 exists to prevent. The allowlist asks instead whether the names the annotation references, minus the wrappers that don't change what it decodes as (`Optional`, `Union`, `Annotated`, `Field`), are exactly `{str}`. It therefore also rejects a narrowed `constr(...)` and a `RootModel[str]` wrapper, deliberately: a bound still validates at decode time, a wrapper needs `.root` to reach the value, and neither should land unnoticed. A bound has two spellings and the name allowlist only sees one — under `--use-annotated` a `maxLength` moves out of the type and into the metadata, as `Annotated[str | None, Field(description=…, max_length=2048)]`, whose referenced names are exactly `{str}` once the wrappers come off. `Field` cannot leave the wrapper set to fix that (every correctly pinned field would fail the moment that flag is added), so the narrowing keywords are checked directly against a closed set — `max_length`, `min_length`, `pattern` are the only ways pydantic narrows a `str`. **One narrow exemption (#687):** `NewIntakeItemRequest.bandcamp_url` and `IntakeItemPatch.bandcamp_url` carry `maxLength: 512` (the `intake_items` column width), which generates as `constr(max_length=512)`. A bound on a field that is only ever sent is the server's input validation, not the #428 decode failure, and a request-side bound added in a later minor is a breaking change (oasdiff `request-property-max-length-set`), so the contract ships it with the field. The exemption is keyed on the `(class, field)` pair, never the bare name, and allows `max_length` alone; the same bound on a response schema, or any other keyword or type on those two fields, still fails the post-condition.

**The rename guard lives in the bats suite, not in the script — deliberately, and divergently from LML (#466).** Both the sed and the post-condition key on the five literal names in `STREAMING_URL_FIELDS`, so renaming one upstream makes the sed no-op on a name that isn't there while the AST walk finds nothing to report: green, with four of five pinned. Asserting presence inside the script doesn't work here, because this script takes `--input` and is exercised against minimal fixture specs that legitimately declare none of the five — and scoping the requirement to what the input declares goes vacuous on exactly the rename it's meant to catch. A rename guard can only be written against a *known* document, so it lives in `scripts/__tests__/generate-python-models.test.sh` as an assertion over this repo's own `api.yaml`, which is where a rename originates and therefore where it should fire, before any consumer regenerates.

**That guard asserts from the AnyUrl side, not the name side, because each of the five names is declared by five separate `format: uri` schemas** (`AlbumMetadata`, `StreamingLinks`, `FlowsheetEntryFields`, `FlowsheetV2TrackEntry`, `DiscogsMatchResult`; the intake schemas declare plain strings and sit outside the count). "Does `spotify_url: str` appear somewhere in the output" is satisfied by the four survivors of a one-schema rename while the fifth ships as `AnyUrl`; counting declarations against pinned declarations doesn't close it either, since a renamed field leaves both counts equal at four. What closes it is the complement: the set of fields that generate as `AnyUrl` **at all** must be exactly the six unrelated `format: uri` fields #428 left alone (`url`, `verification_uri`, `verification_uri_complete`, and the specialty-show artwork links `square_url`, `master_url`, `wide_url` from #700). A renamed streaming field lands in that set and gets named — and so does a *new* streaming URL field added to `api.yaml` without being added to `STREAMING_URL_FIELDS`, which is the same defect arriving from the other direction. A new unrelated `format: uri` field will also fail this test; that is the point, not a nuisance — it forces the "does this need pinning?" decision at the moment someone has the context to answer it. LML's fork asserts presence inside the script instead, which is correct *there* — it has exactly one input — so this line stays divergent on purpose.

**The pin is NAME-keyed, not schema-scoped; the `max_length` exemption is keyed on (class, field).** The sed pin and the `str` check match on the field name string alone, with no notion of which schema it belongs to. The `max_length` exemption for `bandcamp_url` (#687) is narrower: it is keyed on the (class, field) pair in `BOUNDED_REQUEST_FIELDS`, so it holds per declaring class (`NewIntakeItemRequest`, `IntakeItemPatch`). A schema that reuses one of those through a plain `allOf` generates `class Derived(NewIntakeItemRequest)` (or `IntakeItemPatch`) and keeps the exemption, because the field stays declared on the parent class. Only an `allOf` that re-declares `bandcamp_url` puts the field under a new class name, and then the generator's post-condition fails loudly until that (class, field) pair gets its own entry in `BOUNDED_REQUEST_FIELDS`. No schema does either today: both are referenced only as request bodies, never through `allOf`. A future, unrelated schema that happens to declare its own field named e.g. `spotify_url` with `format: uri` gets silently pinned to `str` too, and the post-condition would treat that as correct rather than catching an unintended scope-widening — from the field name alone, the two cases are indistinguishable. Accepted rather than fixed: closing it would mean parsing the generated file's class structure instead of matching on name, real cost against a hypothetical this specific given how distinctive the five names are.

**Enforcement lives elsewhere, deliberately — and it has now shipped.** This pin makes `format: uri` documentation-only for Python, matching TypeScript and Swift (and closing the gap Kotlin still has) — it is not where malformed streaming URLs get caught. That enforcement lives at two runtime seams, both merged 2026-08-31: the BS boundary guard (`sanitizeLookupStreamingUrls`, WXYC/Backend-Service#2351) and the LML read seam (`streaming_links` read-out, `lookup/enrichment/streaming_link_validation.py`, WXYC/library-metadata-lookup#1296; it suppresses on the way out and never rewrites the persisted row), both suppressing a malformed value to `null` rather than raising, matching the WXYC/Backend-Service#1714 and #2345 suppress-to-null policy. The two seams deliberately disagree on `bandcamp_url`: the BS boundary applies its host allowlist to spotify/apple_music/youtube_music/soundcloud and checks bandcamp for well-formedness only (custom-domain deep links defeat a host allowlist there), while the LML read seam host-checks all five and additionally floors youtube_music/bandcamp/soundcloud on well-formedness. `api.yaml` carries this as **two** YAML-anchored notes rather than 25 copies (WXYC/wxyc-shared#431): `&streaming-url-note-album` on the three deep-link fields (`spotify_url`/`apple_music_url`/`bandcamp_url`, 15 field/schema pairs) and `&streaming-url-note-search` on the two search-URL fields (`youtube_music_url`/`soundcloud_url`, 10 pairs). Two, not one, because YAML cannot concatenate scalars and the album-vs-search lead sentence is load-bearing — `StreamingResolution` carries a verdict for exactly the three deep-link services and none for the two search ones. The enforcement paragraph is word-for-word identical across both; only the lead differs, plus the bandcamp split-seam clause, which names `bandcamp_url` explicitly and appears in the album note only. Both anchors are defined at their first-in-document-order site in `FlowsheetEntryFields`, which is load-bearing (a YAML anchor must precede its aliases) — see `tests/api-spec.test.ts`'s streaming-URL suite, which asserts the anchor/alias counts against the raw spec source, since the parser expands aliases before any parsed-tree assertion can see them. **Both Python consumers (library-metadata-lookup, request-o-matic) still need the same `pin_streaming_url_fields_to_str` pin in their own, currently unmigrated `scripts/generate_api_models.sh`** as part of their own post-#428 regen PRs — this script's pin only protects a caller of *this* canonical script, and per the Output locations and consumers table above, neither Python service has migrated onto it yet.

### Pinning the spec ref (and detecting drift)

`scripts/generate-python-models.sh`'s GitHub download fallback (taken only when a caller has no local `api.yaml` next to the script — see the table above) used to hardcode `main`. That meant an `api.yaml` merge here silently changed what an unpinned caller downloaded on its *next* run, with no commit in the caller's repo and no signal to anyone — [#319](https://github.com/WXYC/wxyc-shared/issues/319). The fix has two independent halves, matching #319's decided "A + B'":

**A — pin the download with `--ref`.** Pass `--ref <git-ref>`, or set the `WXYC_SHARED_REF` env var (the flag wins if both are given), to pin the download to a specific wxyc-shared commit instead of tracking `main`:

```bash
bash "$WXYC_SHARED/scripts/generate-python-models.sh" --ref <commit-sha> --output generated/api_models.py
```

**Prefer a commit SHA over a tag.** Tags in this repo are not immutable by policy — `gha/v1` is explicitly a *moving* major tag (see the Tag Stability Policy above) — so a SHA is the only ref that actually pins; a tag can move out from under a caller exactly the way `main` already does. `--ref` accepts tags too (nothing stops you), but a SHA is the only choice that makes "pinned" mean what it sounds like.

Leaving `--ref`/`WXYC_SHARED_REF` unset is still permitted — the download just falls back to `main` — but the script now prints a loud, impossible-to-miss warning to stderr when it takes that path, instead of downloading silently. Erroring outright on an unpinned download was considered and rejected: this script has existing unpinned callers today (both Python consumers currently run their own pre-#107 copies, and even post-migration nothing forces a caller to pass `--ref`), and turning an unset flag into a hard failure would break every one of them with no migration window. The warning is the honest middle ground — CI callers should always pass `--ref`, but the script does not get to unilaterally decide that for every caller.

`--ref`/`WXYC_SHARED_REF` only affects the download fallback: `--input` and a local `PROJECT_DIR/api.yaml` both still win outright (a `Note:` on stderr says so if you passed `--ref` alongside either), matching the resolution order this script already had.

**B' — detect drift on a schedule, without a cross-repo credential.** #319's ticket proposed (option B) having this repo `repository_dispatch` into each Python consumer on every `api.yaml` merge, which needs a new write-scoped token stored *here*, forwarding into two other repos. B' does the same job without that credential: `.github/workflows/check-api-spec-drift.yml` is a read-only reusable workflow a consumer calls **on its own schedule**, comparing its pinned ref against wxyc-shared's current `main`. The consumer's own thin caller workflow decides what "stale" means for it — open an issue, open a regen PR, just log it — using its own `GITHUB_TOKEN`, not a token from this repo.

**The drift signal is api.yaml's CONTENT (a SHA-256 hash), not `info.version` (PR #323 review).** An earlier draft of this workflow compared `info.version` strings between the two refs. A survey of the last 15 commits touching `api.yaml` on this repo's `main` found 9 of 15 did **not** bump `info.version` — including a commit titled "make include_tracks omittable in the generated types" and commits that add fields outright. Per library-metadata-lookup#1117, the observed staleness symptom included a *docstring* divergence: `datamodel-codegen` renders `description:` into `Field(description=...)`, so even a "docs-only" `api.yaml` commit changes a consumer's generated `api_models.py`. A version-string comparison would have reported `drift: false` on all nine of those — a check that says "current" while a consumer is genuinely stale is worse than no check at all, which is exactly the failure mode #319 itself describes ("a check nobody believes"). `check-spec-drift.sh` therefore takes both refs' full `api.yaml` content, already fetched and hashed by the workflow step, and compares the hashes; `info.version` at each ref is still surfaced as an output and in the summary (useful for a human skimming the report) but plays no role in the `drift` decision. `scripts/__tests__/check-spec-drift.test.sh` pins the regression case explicitly: same version string, different content hash, must report `drift: true`.

```yaml
# in a Python consumer repo, e.g. .github/workflows/wxyc-shared-drift.yml
on:
  schedule:
    - cron: '0 13 * * 1'   # weekly, Monday 13:00 UTC
  workflow_dispatch: {}
permissions:
  contents: read
jobs:
  check-drift:
    uses: WXYC/wxyc-shared/.github/workflows/check-api-spec-drift.yml@main
    with:
      pinned-ref: '<the commit SHA generate-python-models.sh --ref is pinned to>'
  # a following job gated on `needs: check-drift` and
  # `if: needs.check-drift.outputs.drift == 'true'` is where the consumer
  # decides what to do -- that job declares its OWN write permissions in the
  # consumer's own workflow file, not here.
```

Inputs: `pinned-ref` (required) — the ref the caller wants checked; `wxyc-shared-ref` (optional, default `main`) — which ref of *this reusable workflow's own script* to run, independent of which api.yaml refs are being compared (those are always the caller's `pinned-ref` vs. wxyc-shared's current `main`). Outputs: `drift` (`"true"`/`"false"`), `current-sha`, `current-version`, `pinned-version` — plus a human-readable summary in the job log and `$GITHUB_STEP_SUMMARY`.

**Permissions contract: `contents: read` only, and nothing else.** Every read this workflow does is unauthenticated public content — `git ls-remote` for wxyc-shared's `main` SHA (doesn't count against the GitHub REST API rate limit, unlike `gh api`) and `raw.githubusercontent.com` fetches for api.yaml at two refs, the same fetch the download fallback above already makes. No secrets are declared or needed. Per the Tag Stability Policy above, reusable-workflow permissions intersect caller ∩ callee — escalating this workflow's required floor in a future revision is itself a breaking change and needs a `gha/v2` cut, not a same-file edit; this file is new today with no `gha/v1` implications yet, which is exactly why that note belongs here before the first caller adopts it.

**`${{ }}` expressions never go inline into a `run:` block.** `inputs.pinned-ref` and every `steps.*.outputs.*` value this workflow's shell steps need are passed through that step's `env:` and referenced as a shell variable (`"$PINNED_REF"`), never spliced directly into the script text (`... "${{ inputs.pinned-ref }}"`). GitHub Actions substitutes `${{ }}` textually before the shell parses the script, so an inline expression turns a caller-controlled string — `pinned-ref` is exactly that, since a caller may wire it to a `workflow_dispatch` input or a branch name — into executable shell. `actionlint` does not flag `inputs.*` as untrusted, so this doesn't show up as a lint failure; it's a manual review discipline, not an automated one. Keep new `run:` steps in this file to the same pattern.

This workflow is deliberately never a hard gate: `check-spec-drift.sh` (the comparison logic it runs) always exits `0` on a successful comparison, drift or not — see that script's own header for why a passing exit even when `drift: 'true'` is the correct behavior, not a bug.

`scripts/generate-python-models.sh`'s `--ref` support and this workflow are both new as of #319 and have no `gha/v1` implications: neither is `check-charset-corpus-drift.yml`, so the Tag Stability Policy's bump procedure doesn't apply to them yet. After this PR merges, tag `gha/v1` should be moved to include it (`git tag -f gha/v1 origin/main && git push --force origin gha/v1`, per the non-breaking bump procedure above) so a consumer pinning `@gha/v1` picks it up — that tag move is a maintainer release action taken after merge, not part of this PR.

## Breaking-change gate

Run `npm run check:breaking` before changing `api.yaml`. It runs `oasdiff breaking` against `origin/main` with `--fail-on ERR`, mirroring the `breaking-changes.yml` PR job.

Both sides pass `--err-ignore oasdiff-err-ignore.txt`, a whitelist of findings that are breaking by oasdiff's static rules but provably not on the wire (e.g. a property reachable only through an array that has never shipped a non-empty value). Every entry needs a written justification in the file. Three properties to keep in mind:

- **Entries are diff-scoped.** A line matches only while its change is in `main`..PR; once merged it stops matching and is inert. Prune dead *entries* — never the file. Both callers pass the path unconditionally and oasdiff exits 121 when it is missing, so deleting an emptied file turns the next api.yaml PR red with an auto-comment blaming breaking changes that don't exist. An entry-free file of comments is the floor; `scripts/check-breaking-changes.sh` fails fast with that explanation if it goes missing.
- **Entries are verbatim oasdiff message text.** A substring won't match. An oasdiff release that rewords a finding silently un-matches its entry, so a red job after an oasdiff upgrade means re-pasting the new wording, not re-litigating the change.
- **After rebasing a contract PR, run `npm run prune:oasdiff-ignore`.** Entries whose change already landed on `main` match nothing and fail the staleness test in `scripts/__tests__/check-breaking-changes.test.sh`; the command drops them and any comment block left empty (see the header of `oasdiff-err-ignore.txt` for the lifecycle).
- **A PR that adds a dead entry fails.** `scripts/check-added-oasdiff-ignores.sh` (CI enforces it through the "Added oasdiff ignores are live" step, `npm run check:added-oasdiff-ignores`) judges only the lines the branch adds against the merge base, using oasdiff's own liveness rule (`scripts/oasdiff-entry-live.sh`, shared with the prune). It names the entry and `npm run prune:oasdiff-ignore`; older stale entries keep the existing staleness behavior.
- **The file is not an escape hatch for real breaks.** A genuine breaking change gets a contract-version conversation, not a line in the whitelist.

## Version bump gate

**Any content change to `api.yaml` must move `info.version` (line ~9) forward.** `check-version-bump.yml` fails a PR that changes `api.yaml`'s content without also raising `info.version` — breaking → **major**, additive path/schema/field → minor, description/docs-only → patch; a version that moves *backwards* fails too (a reused number republishes an already-used identity for a different shape).

The breaking → major rule is stated here because its absence was read as permission: every breaking change before `2.0.0` shipped as a minor, including five consecutive schema deletions (1.61.0–1.65.0). That was defensible each time — those schemas were swept and had no consumer, so nothing broke in practice — but it left the scale unable to express the case where something does break. `2.0.0` is the first major, cut for `GET /flowsheet`'s retype (#485); `3.0.0` followed for `GET /flowsheet/range`'s (#487). A whitelist entry in `oasdiff-err-ignore.txt` suppresses the *gate*, not the incompatibility; if a change needs one of those lines, the version is where consumers are told. The two are a pair — neither substitutes for the other. **But do not read a quiet gate as "not breaking."** Those two retypes are the same defect and the same fix, and oasdiff classified them differently: #485 changed the response body itself from `array` to `object` and tripped ERR, while #487 only changed an item schema from `allOf` to `oneOf` *inside* a response property, which oasdiff reports as two warnings and zero errors — even though it deleted two published schemas and changed the type every consumer generates for a row. So #487 took a major with no whitelist entry at all, and the version was the only signal consumers got. The gate finds a subset of breaking changes; deciding the bump is still yours. The diff is byte-level, deliberately: a `#`-comment or whitespace edit *inside `api.yaml`* counts as content and requires a bump (`datamodel-codegen` renders descriptions into generated output, and byte-level is the only definition that never argues). A PR that leaves `api.yaml` byte-identical — edits to any other file, comments included — never trips the gate, regardless of what `info.version` says.

This exists because `info.version` had stopped meaning anything: a survey of five consecutive `api.yaml`-touching commits found all five landed at an unchanged `1.35.0` (the last bump before them was `8c35e97`), including `363718c`, which added a whole path (`/config/secrets`) and schema (`AppSecrets`) with no version move at all. Downstream consumers record `info.version` as a human-readable identity of "what shape did I generate against" (see WXYC/wxyc-ios-64's `contract-version.json`) — a version that doesn't move makes that identity false. `363718c` is reconciled by this PR's own version bump (`1.35.0` → `1.36.0`), which covers both its change and this one; there is no separate retroactive commit.

Run `npm run check:version-bump` locally before opening a PR that touches `api.yaml`, the same way `npm run check:breaking` is run before the breaking-change gate. Like `check-spec-drift.sh` (#319), the decision is driven by comparing `api.yaml`'s content against the base ref, not by trusting a version string in isolation — the difference here is that this gate *fails the job*, where the spec-drift check is deliberately informational only (it answers a different question: "is a *consumer's pin* stale", not "did *this PR* forget to bump").

`tests/api-spec.test.ts` pins the current `info.version` as a literal sentinel (`pins info.version to the released contract version`) — bumping the version means updating that literal in the same PR, or the test suite (not just CI) tells you the bump didn't happen.

When two contract PRs touch `api.yaml` in parallel worktrees, only the one that lands first bumps against the version it started from. The second is protected structurally, not by a merge queue or a merge-time re-check — neither exists in this repo. What actually defends it: the gate runs on GitHub's `refs/pull/N/merge` preview (which folds in whatever `main` holds when the job runs), and once the first PR lands, the second's rebase hits a conflict on the `version:` line — both edited it — forcing a push, and the push re-fires the gate against the new base. When resolving that conflict, take the **higher** version and raise it: rebase's ours/theirs inversion makes the intuitive "keep mine" silently restore the older number, which the gate rejects as backward motion. Don't pre-emptively bump on behalf of a sibling PR you can see is coming; the rebase conflict is the mechanism that makes the second author bump deliberately. Also know what the gate is not: with no `required_status_checks` rule on `main` (and org admins holding ruleset bypass), a red X is a signal a reviewer must notice, not a merge block.

## Analytics event contract

`src/analytics/listener-events.json` (documented by the hand-written `src/analytics/listener-events.schema.json`) is the cross-platform PostHog event contract for the WXYC listener apps. Both apps report into PostHog project `134292` with shared event names — platform is carried by `$lib`, not by the name — so compatibility has to live in the properties; see `WXYC-Android/docs/adr/0001-shared-posthog-project.md`. Its two consumers are `wxyc-ios-64` and `WXYC-Android`, each vendoring the file at a pinned merge SHA and converting its own hardcoded event-name-pin suite into a **contract ⊇ app** assertion. The seed is the union of those pin suites plus the five reserved DJ-replies names — not the apps' full declaration sets: iOS events outside its pin tables (`playback_heartbeat`, `stall_recovery`, the On Tour and Spotlight families, …) are not yet declared here, so a consumer drives the ⊇ check off the names its pin tables hold, and an undeclared single-platform name is a gap to fill in this file, not a consumer failure.

The contract ⊇ app rule. **This section is the normative statement of it.** Consumers cite it at the merge SHA they vendor the contract file from; they do not restate it, because a restatement is exactly what drifts — rules 3 and 4 below are deliberately stronger than the text drafted in #521, whose rule 3 (`K ⊆ keys(props)` alone, for a closed event) left rule 5's "a dropped property fails in the repo that drifted" unenforceable, and whose rule 4 gave a `vocabulary`-bound property nothing at `props[k]` to agree with. For platform `P` and an event named `E` that the app declares with wire property keys `K`:

1. exactly one entry in `events` has `name == E`;
2. that entry's `platforms` contains `P`;
3. let `props = entry.platformProperties[P]` if `platformProperties` is present, else `entry.properties`, and let `required(props)` be the keys of `props` not marked `optional`; then `required(props) ⊆ K ⊆ keys(props)`. If `entry.openProperties` is `true` only the lower bound applies: undeclared keys are allowed, but every required key must still be emitted. `K` is the set of keys the event type itself declares — sample it before the analytics client stamps its per-capture common properties (`meta.commonProperties[P]`, e.g. iOS's `build_type`) and before the PostHog SDK adds its own `$`-prefixed keys; neither is part of `K` or of `props`;
4. for each `k ∈ K` the app's type/unit/enum agrees with `props[k]` **after dereferencing its vocabulary**: when `props[k].vocabulary` names an entry `V` in the top-level `vocabulary` block, the effective `type`/`unit`/`enum` are `V`'s, with `V.platformEnum[P]` replacing `V.enum` when that key exists — so Android's `play.source`/`pause.source` are checked against `vocabulary.source.platformEnum.android` and iOS's against `vocabulary.source.enum`. A property may omit `unit`/`enum` and carry them only through `V` (`play.source` and `pause.source` do), so reading `props[k]` alone checks nothing; `resolveProperty` in `tests/listener-events.test.ts` is the reference dereference, and that suite guarantees a property never contradicts its vocabulary;
5. the contract MAY hold names and properties the app does not emit — a `"reserved"` entry, or the other platform's — and that is the direction of the ⊇. A rename, a unit drift, or a dropped property fails **in the repo that drifted**.

This file is **data only**: it touches no version number, cuts no tag, and is not gated by `check-version-bump.sh` (that gate reads `api.yaml`'s content only, and this file changing content leaves `api.yaml` byte-identical). Consumers pin this file by its **merge SHA**, not by a tag — there is no release step for it, unlike `api.yaml`'s `gha`/`vN` tags above. `meta.version` is the version of the file's *shape*, not of its contents: it moves only on an incompatible change to `listener-events.schema.json` (a renamed or re-typed field), never on a data change, so a consumer that pins `meta.version` learns nothing from an equality check after a re-vendor — the merge SHA is the data version.

```bash
npm test               # runs tests/listener-events.test.ts among the rest of the suite
```

## Testing

```bash
npm test              # Unit tests
npm run lint:e2e      # Typecheck the e2e/ and tests/ suites (no live stack needed)
npm run test:e2e      # E2E tests (requires running services)
```

`lint:e2e` — `tsc -p tsconfig.e2e.json`, a typecheck-only pass with `rootDir: "."` so these files aren't flagged as outside the base `rootDir: "./src"` — is the **only** thing that typechecks either `e2e/**` or `tests/**`. It does not run the stack; it's cheap and dependency-free. The two directories are in it for opposite reasons, and the difference matters when you're deciding where a failure will surface:

- **`e2e/`** is excluded from both `lint` (base `tsconfig.json` excludes `e2e`) and `npm test` (vitest excludes `e2e/**`), and the live suite (`npm run test:e2e`) only runs from another repo's deploy gate (`bs-lml-gate.yml`). Without `lint:e2e`, a broken `e2e/` file merges green here and first surfaces as a `bs-lml-gate` failure that blocks BS/LML prod promotion. See #266.
- **`tests/`** is the inverse: `npm test` *does* run it, but vitest transpiles via esbuild and never typechecks, so a type error there is invisible to the test suite. `tests/**` sat in no tsconfig at all until #416 — the repo's largest test file had never been compiled by anything, which let three `@ts-expect-error` directives sit on the wrong line, silently asserting nothing.

Both inherit `noUncheckedIndexedAccess` from `tsconfig.json`, which `--strict` alone does **not** imply — a standalone `tsc --strict` on one of these files will under-report. Reproduce what CI sees with `npm run lint:e2e`, not an ad-hoc `tsc` invocation. `allowJs` is on so `tests/calendar-date-codegen.test.ts` can import the plain-JS `scripts/copy-swift-support-files.js`; `checkJs` stays off, so that script's body is not typechecked.

## Testing Standards

This project follows **Test-Driven Development (TDD)**. All code changes must be test-driven - this is not optional.

### TDD Workflow

1. **Red**: Write a failing test that describes the desired behavior. Run it and verify it fails for the expected reason.
2. **Green**: Write the minimum code necessary to make the test pass. Run the test and confirm it passes.
3. **Refactor**: Look for opportunities to improve the code while keeping tests green. Re-run tests after each change.
4. **Repeat**: Continue this cycle until the feature is complete.

**Key principle**: No production code without a failing test first.
