# Changelog

All notable changes to ApiGate are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) + [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Local Claude Code rules in `.claude/CLAUDE.md`** (commands, tests and fixtures, repo rules, release), a one-line `AGENTS.md` that imports it for other tools, and an `npm run check` script that runs `lint`, `test` and `npm pack --dry-run` in order. `.gitignore` keeps ignoring the rest of `.claude/`.

## [0.4.2] - 2026-11-20

### Fixed
- The HTML report no longer loads Google Fonts. `lib/report.mjs` now passes
  `skipInterFont: true` to the `@stelnyx/report-theme` shell, so opening the
  report makes no external requests and the page uses the system font stack.
  README, ARCHITECTURE, DESIGN_PARITY, OPEN-CORE and the docs site no longer
  describe a Google Fonts request.
- Fastify routes in `.mts` and `.cts` files were never found by the CLI scan,
  although the Fastify parser reads them (see 0.3.4). The shared file walk now
  collects both extensions. Express, NestJS and OpenAPI still ignore them.
- `--diff`: a new intentional-public open write (for example `POST /login`)
  tripped the `new-open-write` gate reason, because `refDiff.added` items did
  not carry `intentionalPublic`. Added items now include
  `intentionalPublic`, and such an endpoint no longer fails the gate. With
  `--fail-on intentional-public` it reports `intentional-public` only.

## [0.4.1] - 2026-11-16

### Fixed
- The `@nestjs/swagger` decorators `@ApiBearerAuth`, `@ApiCookieAuth` and
  `@ApiSecurity` were default NestJS auth markers, so an endpoint whose only
  "auth" was one of them was reported GUARDED although those decorators only
  describe the OpenAPI document and enforce nothing. They are no longer in
  the defaults (`@ApiOAuth2` and `@ApiBasicAuth` never were); such endpoints
  are now OPEN. A config that lists them in `auth.nest` still counts them.
- A scan that finds no code endpoints and no OpenAPI spec printed
  `STATUS: PASS`. Its status is now `NOTHING_ANALYSED` in the console, the
  JSON report and the HTML report, with a notice that ApiGate reads only
  Express, Fastify and NestJS routes and OpenAPI 2/3 specs. The exit code
  stays 0; `--fail-on empty` (`no-endpoints`) and `requireSpec`
  (`missing-spec`) still turn it into FAIL.
- `app.get('/x', ...)` and `router.get('/x', ...)` calls were read as Express
  routes in any JavaScript or TypeScript file, so a Hono app got "express"
  endpoints and `STATUS: PASS`. They now count only when a scanned file
  imports or requires `express` or the target's `package.json` declares it;
  otherwise they are ignored, so a scan of a Hono-only app is
  `NOTHING_ANALYSED`.

### Changed
- README: the frameworks ApiGate does not parse (for example FastAPI, Hono,
  tRPC), the default auth identifiers per framework, where a custom helper
  must appear to count, and that an `auth.<framework>` list replaces the
  defaults.

## [0.4.0] - 2026-11-15

### Added
- Express routers defined in one file and mounted in another now get their
  mount prefix and mount middleware: `app.use("/p", mw, importedRouter)`
  with relative ESM or CommonJS imports (`./x.js`, `./x`, `./dir`), nested
  across files, and one route per prefix when a router is mounted twice.
  `parserCapabilities.express.crossFileMountPrefix` is now `true`.
- NestJS global guards: `{ provide: APP_GUARD, useClass|useExisting: X }`
  providers and `useGlobalGuards(new X())` calls add the guard class name as
  an auth marker to every Nest endpoint in the scan. An endpoint is GUARDED
  only when the name is in `auth.nest`; a global guard with another name is
  still reported OPEN.
- `publicDecorators` config key (default `Public`, `SkipAuth`,
  `AllowAnonymous`): a Nest controller or method with one of these
  decorators does not receive the global guard markers.
- NestJS `setGlobalPrefix('literal')` is applied to every Nest endpoint path,
  and a literal `exclude` array is honored. A non-literal prefix leaves the
  endpoints unresolved with the new reason `global-prefix-not-static-string`.

### Changed
- Dropped Node 18 (end of life). `engines.node` is now `>=20`, and the CI
  matrix runs Node 20, 22, 24 and 26.
- Bumped `acorn` to 8.19 and `yaml` to 2.9.1. Dev tooling moved to ESLint 10,
  `@eslint/js` 10 and `globals` 17; `npm audit` is clean again.
- An exported `Router()` that no resolved mount reaches (alias or package
  imports, mounts in `.ts/.tsx` files, scans of a sub-directory, factory
  exports, mount cycles) is now `UNRESOLVED` with the new reason
  `mount-prefix-cross-file` instead of a resolved bare path. An `express()`
  app stays a root.
- `parserCapabilities.nest.globalGuardDetection` is now `true`, with new keys
  `globalGuardRules`, `globalPrefix` and `publicDecorators`. The report
  limitation about global guards describes what is and is not detected.

### Fixed
- Endpoint sorting is a total order when unresolved endpoints (path `null`)
  are mixed with resolved ones, so output no longer depends on input order.
- Nest: decorators on the same line before `@Get(...)` are now read, and a
  method declared on the anchor line (`@Get() list() {}`) no longer takes the
  decorators of the next method.

## [0.3.4] - 2026-11-14

### Performance
- Shared candidate file index across parsers, so each file is no longer
  rescanned per parser.

### Changed
- The `Publish` workflow now runs on a `vX.Y.Z` tag push (or a manual run
  from that tag), checks the tag against `package.json` and `main`, and
  publishes with `npm publish --provenance`. It no longer depends on a
  GitHub Release event.
- The `Publish` job installs dependencies with `npm ci --ignore-scripts`, so
  no dependency install script runs in the job that can publish to npm.
- `CHANGELOG.md` is now included in the npm package.
- Removed the npm provenance badge and claims from the README, SECURITY.md
  and the docs page. Provenance is documented from this version on.

### Fixed
- Correction: the 0.3.3 note below says releases publish with provenance.
  That was not true: 0.3.0 to 0.3.3 were published without npm provenance.
- Fastify: `.ts`, `.mts` and `.cts` files are now parsed (regex extractor, no
  new dependency), including `fastify.delete<{ Params: ... }>(...)` generics
  and `fastify.route({...})`. Previously only `.js/.mjs/.cjs` were read, so a
  TypeScript Fastify app reported 0 endpoints.
- A scan with no code endpoints (with or without an OpenAPI spec) no longer scores
  `100 / 100 STRONG`. `headlineScore` and all `rubrics` are now `null` (JSON),
  `n/a` (console, HTML), with no band. **Breaking for consumers that parse
  `headlineScore` as a number.** Scans that find endpoints score as before
  (`rubric v1`).
- Express (AST files): routers assigned from `express()`, `express.Router()`
  or `Router()` are recognized whatever their variable name; previously only
  names like `app`, `router` or `*Router` were parsed.
- Express (AST files): `X.route(path).get(...).post(...)` chains are now
  parsed, including per-method middleware.
- Express (AST files): path-less `X.use(mw)` adds its identifiers as auth
  markers to routes registered on `X` after it, in source order, so a router
  guarded by `router.use(requireAuth)` is no longer reported OPEN. To never
  hide an open route, it only applies when `X` is declared once in that scope
  from a router factory and never reassigned, and the `use()` is a plain
  statement in the same block. `this.router`, router parameters, `use()`
  inside `if` or a helper function, `X.use(someCall(), auth)` and
  `jwt(...).unless(...)` are ignored, so those routes stay OPEN.
- `parserCapabilities.express` documents the three behaviors and their limits.

### Added
- Warning `framework-detected-no-endpoints` (`{ file: "package.json", reason,
  framework }`) and a console `WARNING:` line when `package.json` declares
  `express`, `fastify` or `@nestjs/*` and 0 endpoints were found.
- Opt-in `--fail-on empty` / `failOn.emptyInventory`: exit 1 with gate reason
  `no-endpoints` when no endpoints are found. Default stays exit 0.

## [0.3.3] - 2026-07-10

### Changed
- Releases now publish from GitHub Actions with npm trusted publishing (OIDC)
  and provenance, without long-lived npm tokens.
- Release documentation now describes the tag-to-GitHub-Release flow and
  required npm Trusted Publisher settings.

## [0.3.1] - 2026-07-10

### Fixed
- Large multi-project targets no longer hang silently during file walking.
  ApiGate now detects workspace-like targets with multiple nested projects and
  exits with a clear message unless `--allow-workspace` is passed.
- The directory walk now skips common vendor and build directories by default
  (`node_modules`, `.git`, `dist`, `build`, `coverage`, `vendor`, and common
  framework caches), skips symlinks, tracks real paths, and enforces bounded
  file/depth/time limits.
- Matching files larger than the configured parse cap are skipped with parser
  warnings instead of being read wholesale.
- Report writes now fail with concise CLI messages when the output directory
  is not writable.

### Added
- Scan safeguard flags: `--max-files`, `--max-depth`,
  `--max-file-bytes`, `--scan-timeout-ms`, and `--allow-workspace`.
- Regression coverage for workspace detection, nested vendor exclusion,
  symlink-cycle tolerance, and max-file-limit failure.

## [0.3.0] - 2026-05-20

### Fixed
- **Bidirectional decorator scan in `lib/parsers/nest.mjs`.** Method-level
  decorators placed *below* the `@Get`/`@Post`/etc. anchor and *above*
  the method body were silently dropped:
  ```ts
  @Get('/users')
  @UseGuards(JwtAuthGuard)      // ← previously MISSED
  @ApiBearerAuth()              // ← previously MISSED
  async findUsers() {}
  ```
  v0.3 adds a downward pass that mirrors the existing upward scan
  (same skip rules, same break-on-non-`@` rule). Merged into the
  endpoint's `authMarkers` via the existing `dedupSorted` helper.
- New fixture `test/fixtures/nest-decorators-below/` and four
  `test/parser-nest.mjs` assertions covering above-only, below-only,
  mixed both-sides, and sorted-deduped output. Existing `nest-app`
  fixture + golden snapshot unchanged (no regression).

### Changed
- **`auth.nest` defaults expanded.** Real production NestJS projects use
  more decorator names than the doc-canonical `@UseGuards`. Added:
  `Authenticated`, `RequireAuth`, `ApiCookieAuth`, `ApiSecurity`. The
  Immich dogfood went from 0 GUARDED / 37 score (v0.2.1) to 183
  GUARDED / 64 score (v0.3.0) on the same SHA. `auth.express` defaults
  unchanged — Express middleware names are too project-specific to ship
  more in defaults; users continue to extend `auth.express` in
  `.apigate.config.json` (see Ghost sample for the pattern).
- **`parserCapabilities.nest` documents three new realities:**
  `methodDecoratorsBelowAnchor: true` (now captured),
  `multilineControllerArg: "PARTIAL"` (Bug B, deferred to v0.4),
  `globalGuardDetection: "NOT DETECTED"` (formal acknowledgement of the
  NestJS `useGlobalGuards` / `APP_GUARD` blind spot — endpoints whose
  only protection is the global guard will be reported OPEN).
- **7th LIMITATIONS entry** added to every report: the global-guard
  blind spot is now a printed first-class disclosure, not buried in
  the capabilities matrix.

### Added
- **Dogfood lineup expanded.** Two public targets join the suite:
  - `samples/immich-nest/` — Immich at SHA
    `815ff677fc4837e46d58c47312bd98e04163a69a` (NestJS, 255 endpoints,
    headline 64). Demonstrates the v0.3 parser fix + defaults
    expansion.
  - `samples/ghost-express/` — Ghost at SHA
    `870ffaef8ec13f4680d5ed9c7a9ed1ad936c083a` (Express, 303 endpoints,
    headline 66). Shows how to extend `auth.express` for project-
    specific middleware namespaces.
  Both are *not* vendored — the existing `test/fixtures/realworld-express`
  remains the deterministic test fixture. README updated with a Dogfood
  section that reframes `nest-realworld` as the locked determinism
  baseline (100/100) and surfaces real public scores for the rest.

### Notes
- Determinism contract preserved: pure forward string iteration in the
  new helper, no clocks, no RNG, `dedupSorted` keeps marker arrays
  byte-stable. Existing `test/determinism.mjs` passes unchanged. Two-run
  byte-equality independently verified for Immich and Ghost sample
  reports.

## [0.2.1] - 2026-05-20

### Fixed
- HTML table cells (Path, Location) overflowed the viewport when long
  file paths contained no break characters (e.g.
  `src/auth/auth.controller.ts:50`). Path and Location `<code>` elements
  now use `word-break: break-all`, and every report table (endpoints,
  drift, refDiff, unknownReasons, parserCapabilities) is wrapped in an
  `overflow-x: auto` container so ultra-wide rows degrade to horizontal
  scroll instead of bleeding off the page.
- Surfaced via slstudio dogfood: 427-endpoint NestJS scan, `.ts` paths
  with no hyphens did not wrap. Determinism preserved — both fixes are
  constant template-literal attributes.

### Notes
- `v0.2.0` was published to npm but contained the overflow bug above
  (long file paths bled off the right edge of the endpoint table on the
  slstudio scan). `v0.2.1` is the hotfix. Anyone who installed `0.2.0`
  should upgrade. All `v0.2.0` feature work (`--diff`, risk tier,
  `--filter`, `--explain`, layout reorder, vanilla JS) is included in
  `v0.2.1`.

## [0.2.0] - 2026-05-20 *(deprecated — install 0.2.1 or later)*

### Added
- **`--diff <ref>` flag — PR-aware scanning.** Spins a detached git worktree
  at the resolved SHA, runs the same `buildInventory` + `classifyAll` +
  risk pipeline against the base tree, and emits `refDiff` with four
  buckets:
  ```jsonc
  "refDiff": {
    "baseRef": "main",
    "baseSha": "abc12345",
    "added":           [{ "method": "POST", "path": "/admin/purge", "risk": "HIGH" }],
    "removed":         [...],
    "changedPosture":  [{ "method": "PUT", "path": "/x", "from": "GUARDED", "to": "OPEN" }],
    "changedRisk":     [{ "method": "POST", "path": "/y", "from": "MED",   "to": "HIGH" }]
  }
  ```
  Worktree cleanup runs unconditionally in a `finally`. Stale worktrees
  from prior crashes are pruned at start.
- **Risk tier per endpoint (`risk` + `riskReason`).** Deterministic ladder
  using a frozen 9-token sensitive-path pattern list (`admin`, `auth`,
  `billing`, `delete`, `internal`, `password`, `secret`, `token`,
  `users`). HIGH at the top, MED in the middle, LOW at the bottom — the
  endpoint table is now sorted risk-DESC by default so the actionable
  surface lands first. Risk version locked at `v1`; see the top-level
  `riskTier` and `riskVersion` in the JSON report.
- **`--filter <expr>` flag — view-only narrowing.** Keys: `risk`,
  `posture`, `framework`, `method`, `changed`. Multiple values per key
  are OR; multiple keys are AND. Filter affects only the HTML endpoint
  table — `summary`, `gate.reasons`, `headlineScore`, and exit code
  always reflect the full scan. Unknown keys / values throw (CI typos
  cannot silently relax policy).
- **`--explain <method> <path>` flag.** Single-purpose evidence chain
  printer — prints file:line, posture, marked auth identifier, risk +
  reason, refDiff context, and OpenAPI presence for one endpoint. No
  file writes, exit 0 always. Path normalization aligns `/users/:id`
  with `/users/{id}` and `/users/<id>`.
- **HTML filter + sort.** Vanilla JS (~50 LOC), no dependencies, no
  `setInterval` / `Math.random` / `Date.now` / `fetch`. Text input above
  the endpoint table filters rows by visible cells; column header clicks
  toggle sort; filter + sort state mirrored to `location.hash` so links
  survive page reloads. Theme contract test asserts the JS is the only
  injected script and contains no non-deterministic primitives.
- **`new-open-write` gate reason.** Fires when `--diff` is active and
  the base→current diff added an OPEN write method. Default ON when
  `--diff` is provided. `--fail-on new-open-write` token added.
- **Risk override hook.** Existing reserved `config.severityOverrides`
  field is now live — pin specific `(method, path)` pairs to a fixed
  risk tier with a custom reason. Validated at config load.
- New test suites: `test/risk.mjs`, `test/diff.mjs`, `test/filter.mjs`,
  `test/explain.mjs`. Determinism + theme-contract tests gained
  assertions for risk, filter, refDiff, and the JS injection.
- New top-level `riskTier` block + `riskVersion` key — consumers can read
  the rubric version that produced the tier.

### Changed
- **HTML layout reorder.** Action material first, trust material last.
  New section order: Overview → PR changes (only with `--diff`) → Gate →
  Endpoints → Spec drift → Rubrics → Unknown reasons → ──── trust ────
  → Parser capabilities → Limitations. Capabilities + Limitations were
  moved BELOW the endpoint inventory so reviewers see the work surface
  first. Sidebar nav reflects the new order.
- **KPI grid prioritizes risk.** New "HIGH risk" + "MED risk" tiles at
  the top of the grid. Score-hero sub-line is now
  `HIGH · MED · LOW · status` instead of `guarded · open · unknown`.
- **Endpoint table gets a "Risk" column** (between Framework and
  Posture). Sorted risk-DESC, then method ASC, then path ASC.
- **`--help` is grouped by purpose**: Output, Investigation, Policy,
  Debug. `APIGATE_TIMESTAMP` env var now documented in `--help`.
- **Limitations gains a 5th statement** disclosing the risk tier is a
  pattern-based heuristic — not a runtime exploitability claim.

### Removed
- **`--deterministic` flag.** Overlapped with the `APIGATE_TIMESTAMP`
  env var (which matches the `SOURCE_DATE_EPOCH` convention). Set the
  env var in CI for byte-stable output. Non-breaking: no public scripts
  passed the flag.

### Flag count
| Version | Flags |
|---|---|
| 0.1.2 | 8 (`--output-dir --format --fail-on --strip-paths --deterministic --debug --version --help`) |
| 0.2.0 | 10 (drop `--deterministic`; add `--diff --filter --explain`) |

## [0.1.2] - 2026-05-19

### Added
- **`gate` object in the JSON report.** Every report now carries
  `gate: { status, reasons[] }` where `reasons` is a sorted, deduped array
  drawn from a locked enum (`drift`, `intentional-public`, `missing-spec`,
  `open-read`, `open-write`, `unknown-endpoint`). CI can grep the failure
  cause without scraping stdout. The terminal output also prints a
  `REASONS:` line on FAIL.
- **`matchedAuthMarker` per endpoint.** When an endpoint is GUARDED, the
  classifier records the first declared identifier that triggered the
  match (e.g. `passport.authenticate`). A reviewer can now distinguish a
  legitimate guard from a coincidental name without re-reading the source.
  Rendered in a new "Marker / Reason" column in the HTML endpoint table.
- **`parserCapabilities` matrix in the report.** A frozen, deterministic
  matrix per parser (Express / Fastify / NestJS / OpenAPI) describing
  exactly what each parser sees and what it intentionally leaves
  unresolved (e.g. Express cross-file mounts, Fastify register prefixes).
  Embedded in JSON and rendered as a dedicated HTML section. The honesty
  contract, machine-readable.
- **`summary.unknownReasons` bucket counts.** Standardized
  `unresolvedReason` strings from all parsers are summed into a
  deterministic `{reason: count}` object so "low inventory" becomes
  actionable triage instead of a vague penalty.
- **`--fail-on <list>` CLI flag.** Comma-separated tokens
  (`open-write,open-read,unknown,drift,intentional-public,missing-spec`)
  tighten exit-1 policy on top of `.apigate.config.json` without writing
  a file. Unknown tokens throw — CI typos can never silently relax
  policy.
- `test/gate.mjs` (gate resolution + flag parsing) and
  `test/capabilities.mjs` (matrix freeze + known-reasons sort) lock the
  new contracts.
- Theme contract test now also asserts that gate reasons,
  `parserCapabilities`, `matchedAuthMarker`, and `unknownReasons` all
  surface in the rendered HTML.

### Changed
- `apigate.js` `resolveStatus()` is replaced by the new `resolveGate()`
  in `lib/gate.mjs`. Status semantics are unchanged; the diff is that
  the reasons that drove the status are now first-class output.
- HTML report sidebar gains "Gate", "Unknown reasons", and "Parser
  capabilities" entries (the first two only when populated). Endpoint
  table gains a "Marker / Reason" column.
- `--help` documents the new flag and JSON keys.

## [0.1.1] - 2026-05-19

### Added
- **Intentional-public heuristic** (`lib/heuristics.mjs`). A deterministic
  exact-match pattern list flags common public-auth endpoints
  (login / signup / refresh / health / OAuth callbacks) as
  `intentionalPublic: true`. Default behavior:
    - Endpoints stay in the inventory and keep their declared posture.
    - They are excluded from the default exit-1 gate.
    - They are excluded from the Auth Coverage denominator.
    - They are tagged `PUBLIC` next to their posture in the HTML report.
  Configurable via `.apigate.config.json`: `publicAuthPatterns` (override
  the list, set `[]` to disable) and `failOn.intentionalPublic` (set
  `true` for strict / compliance mode — every open endpoint counts).
- A new line in the printed **"What this does NOT prove"** section
  discloses the heuristic and notes it can be wrong both ways.
- `test/heuristics.mjs` — pattern matching, override behavior, disable
  behavior, default list size.

### Changed
- **Auth Coverage formula.**
    - Before: `100 × guarded / (guarded + open)` — UNKNOWNs silently
      excluded from the denominator, which inflated the score.
    - After:  `100 × guarded / (guarded + open + unknown)` — UNKNOWNs
      count against coverage. Intentional-public endpoints are excluded
      from the denominator because they're declared public-by-design.
    - Rationale: an UNKNOWN endpoint is not a confirmed guard, and
      hiding it from the score contradicts the "static analysis cannot
      prove runtime authz" framing of the report.
    - Golden + score test expectations updated; the RealWorld sample
      moves to 100 / 100 because every open endpoint is now matched by
      the public-auth heuristic.
- **Report artifact renamed**: `apigate-v7-report.json` →
  `apigate-report.json` everywhere (writer, README, JSON schema docs,
  CI examples, sample, gitignore). The `v7` suffix had no provenance —
  killed the phantom.
- **OPEN-CORE.md** clarified: paid tiers may add convenience, scale,
  persistence, branding, or workflow on top of findings. They cannot
  redact or gate a finding (endpoint, posture, drift, disclosure) the
  OSS report would otherwise show.
- **RealWorld sample report** regenerated:
  20 endpoints — 17 guarded · 3 open · 0 unknown · 3 intentional-public.
  Headline 100 / 100 STRONG. STATUS: PASS (exit 0) by default.
  Strict mode still flags the 3 auth endpoints.
- README rubric table updated to match the new Auth Coverage formula
  exactly. New "Heuristic posture: public-by-design" section explains
  the contract and the strict opt-in path.

### Fixed
- `parsers/nest.mjs`: `@Controller({ path: 'x', version: '1' })` and
  `@Controller([...])` forms now resolve. (Dogfood surface against
  cirrus/slstudio production NestJS went from 26 / 423 resolved to
  423 / 423 after this fix; landed as the last commit of 0.1.0 and
  carried into 0.1.1.)

### Removed
- Committed `.a5c/cache/compression` agent-tooling artifact and added
  `.a5c/` to `.gitignore`. No build depends on it.

## [0.1.0] - 2026-05-19

### Added
- **Static API surface audit.** ApiGate enumerates HTTP endpoints from
  Express, Fastify, NestJS, and OpenAPI 2.0 / 3.x specs. Reads source on
  disk only — zero HTTP requests, no credentials, no telemetry.
- **Auth posture classifier.** Per-endpoint `GUARDED / OPEN / UNKNOWN`
  classification based on static presence of declared auth identifiers.
  Configurable per framework via `.apigate.config.json`.
- **Spec drift detection.** When an OpenAPI/Swagger doc is present, ApiGate
  emits `shadow` (code-only), `stale` (spec-only), and `authDrift`
  (posture mismatch in either direction) buckets.
- **Five-rubric headline score.** `inventoryResolved`, `authCoverage`,
  `openEndpointRisk`, `specDrift`, `determinism`. Headline = arithmetic
  mean of non-null rubrics. Rule version pinned at `v1`.
- **HTML + JSON output via `@stelnyx/report-theme@^0.1.0`.** Same shell,
  tokens, and component primitives as SecGate / LuxScope / LuxFaber. No
  local renderer, no fork. Limitations section ("What this does NOT prove")
  rendered in every report as a printed trust feature.
- **Determinism contract test** (`test/determinism.mjs`): JSON and HTML
  byte-equality across two runs of the full pipeline against the sample
  fixture. Closes the class of silent flakes caused by Map iteration,
  Set ordering, or hidden clocks.
- **Golden snapshot test** (`test/golden-apigate.mjs`): hand-crafted
  Express + OpenAPI fixture (`test/fixtures/sample-app`); expected endpoint
  count, posture distribution, drift buckets, rubric values, and headline
  score are inline so any drift surfaces as a literal diff in code review.
- **report-theme contract test** (`test/report-theme-contract.mjs`):
  asserts every report is rendered through the shared theme shell
  (`class="shell"`, `<aside>`, `<main>`, exactly one `<!doctype>`) and
  that `lib/report.mjs` never emits its own HTML document. Backed by an
  ESLint rule (`no-restricted-syntax`) forbidding `<!doctype` literals
  anywhere outside the theme call path.
- **Sample report.** [`samples/realworld-express/`](samples/realworld-express/)
  ships the rendered report for the canonical
  [RealWorld backend](https://github.com/gothinkster/node-express-realworld-example-app)
  (`30b68e1e881462b2f4164ea09ab4c4f5699c7b0b`), vendored under
  `test/fixtures/realworld-express/`.

### Notes
- This is the initial release. Subsequent versions follow SemVer; the rubric
  formula is locked at `v1` and any change to the locked golden numbers
  must be intentional and reviewed.
