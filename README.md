<!-- markdownlint-disable MD033 MD041 -->

<div align="center">

# ApiGate

**A single-command static API surface audit.**

Express · Fastify · NestJS · OpenAPI 2/3
One command. One report. One exit code.

<p>
  <a href="https://www.npmjs.com/package/@stelnyx/apigate"><img alt="npm" src="https://img.shields.io/npm/v/@stelnyx/apigate.svg?style=flat-square&labelColor=0a0a0a&color=00cc66"></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-00cc66.svg?style=flat-square&labelColor=0a0a0a"></a>
  <img alt="node" src="https://img.shields.io/badge/node-%E2%89%A520-00cc66.svg?style=flat-square&labelColor=0a0a0a">
  <a href="SECURITY.md"><img alt="security" src="https://img.shields.io/badge/security-policy-00cc66.svg?style=flat-square&labelColor=0a0a0a"></a>
  <a href="https://github.com/Stelnyx/apigate/actions/workflows/ci.yml"><img alt="self-scan" src="https://github.com/Stelnyx/apigate/actions/workflows/ci.yml/badge.svg?branch=main"></a>
</p>

</div>

---

**ApiGate** is part of the Stelnyx developer-tool family alongside [LuxScope](https://stelnyx.com/), [LuxFaber](https://stelnyx.com/), and [SecGate](https://github.com/Stelnyx/SecGate). It reads source code and OpenAPI specs on disk and produces one report: every endpoint it can detect, its declared auth posture, code/spec drift, and five transparent 0–100 rubrics. **100% static** — no HTTP requests, credentials, or running server. Zero network calls. With a fixed report timestamp, the same input and configuration produce byte-identical output.

```mermaid
flowchart LR
  src["Source files<br/>Express, Fastify, NestJS"] --> ag
  spec["OpenAPI 2.0 / 3.x specs"] --> ag
  cfg[".apigate.config.json<br/>and CLI flags"] --> ag
  ref["git ref<br/>(optional --diff)"] --> ag
  ag["ApiGate<br/>static, no network"] --> json["apigate-report.json"]
  ag --> html["repo-name.html"]
  ag --> con["Console summary"]
  ag --> exit["Exit code 0 / 1 / 2"]
```

Module map, pipeline and gate logic: [ARCHITECTURE.md](ARCHITECTURE.md).

**Honest positioning.** ApiGate is a **surface auditor**, not a runtime scanner and not a DAST tool. The report explicitly states what a static analysis CAN and CANNOT prove — it's a printed trust feature, not a footnote. ApiGate cannot verify runtime authorization (BOLA / object-level access). It can prove that an endpoint declares a guard. It cannot prove the guard is correct. See [What this does NOT prove](#what-this-does-not-prove).

**Status.** Early release; the latest published version is shown by the npm badge above. Releases are built by a tag-triggered GitHub Actions workflow that publishes with npm trusted publishing. npm provenance starts with 0.3.4. Report vulnerabilities via [SECURITY.md](SECURITY.md).

**Accuracy contract.** ApiGate's parsing + scoring pipeline is deterministic. With the same files, configuration, tool version, and report timestamp, it produces JSON- and HTML-byte-identical reports. Three test suites lock the contract:

- `test/determinism.mjs` — byte-equality of JSON and HTML across reruns of the inventory, classifier, drift, score, risk, filter, and renderer calls on the Express + OpenAPI fixture `test/fixtures/sample-app`.
- `test/golden-apigate.mjs` — hand-crafted Express + OpenAPI fixture; expected endpoint count, posture distribution, drift buckets, and headline score are inline so any change surfaces in code review.
- `test/report-theme-contract.mjs` — asserts the HTML report is rendered through `@stelnyx/report-theme`, not by a parallel local renderer.

---

## Headline Score

Every run with code endpoints produces a **Headline Score (0–100)** alongside the binary PASS/FAIL gate (`NOTHING_ANALYSED` when there was nothing to analyse). The score is the arithmetic mean of five 0–100 rubrics (console output for `test/fixtures/sample-app`):

```
Headline:  85 / 100   █████████████████░░░   STRONG  rubric v1

  Inventory         86 / 100   █████████████████░░░
  Auth Coverage     60 / 100   ████████████░░░░░░░░
  Open Risk         88 / 100   ██████████████████░░
  Spec Drift        90 / 100   ██████████████████░░
  Determinism      100 / 100   ████████████████████
```

| Rubric              | What it measures                                                                                       |
|---------------------|--------------------------------------------------------------------------------------------------------|
| **Inventory Resolved** | `100 × resolved / total`. Routes mounted via dynamic prefixes drag this down — never silently dropped. |
| **Auth Coverage**      | `100 × guarded / (guarded + open + unknown)`. UNKNOWN counts against — a route we couldn't classify is not a confirmed guard. Intentional-public endpoints (login/signup/refresh/health/...) are excluded — they're declared public-by-design, not a coverage gap. |
| **Open Endpoint Risk** | Starts at 100. Open write methods (POST/PUT/PATCH/DELETE) `-12` each; other open methods `-3` each. Intentional-public endpoints are skipped. Floor 0. |
| **Spec Drift**         | Starts at 100. Shadow `-5`, stale `-5`, auth-drift `-10` each. Floor 0. `null` (excluded from mean) when no spec found. |
| **Determinism**        | Locked at 100 in v0.1. The byte-equality test is what actually enforces it.                            |

Bands: `STRONG ≥ 85`, `GOOD ≥ 70`, `MIXED ≥ 50`, `WEAK < 50`. Same bands as SecGate / LuxFaber / LuxScope.

**No endpoints, no score.** When a scan finds no code endpoints (even if an OpenAPI spec exists), nothing was measured: `headlineScore` and every entry in `rubrics` are `null` in the JSON report, and the console and HTML show `n/a` with no band. The formulas for scans that find endpoints are unchanged (`rubric v1`). If `package.json` declares `express`, `fastify` or `@nestjs/*` and 0 endpoints were found, ApiGate prints a `WARNING:` line naming the framework and adds `{ "file": "package.json", "reason": "framework-detected-no-endpoints", "framework": "express | fastify | nest" }` to `warnings`. When there are no code endpoints and no OpenAPI spec, the status is `NOTHING_ANALYSED`, not `PASS`, and a `NOTICE:` line (also in the HTML report) says that ApiGate reads only Express, Fastify and NestJS routes and OpenAPI 2/3 specs. The exit code stays 0 unless a gate turns the scan into `FAIL`: `--fail-on empty` (`no-endpoints`), or `requireSpec` when no spec is found (`missing-spec`).

The binary gate (exit 1 on open write methods, configurable) is independent of the score. `headlineScore` + `rubrics` are written to `apigate-report.json` for CI dashboards and trend tracking.

---

## TL;DR

```bash
npx @stelnyx/apigate .
```

Inventories every HTTP endpoint, classifies auth posture, diffs against any OpenAPI spec, writes a JSON report + a single-file HTML report. Exit `0` on clean, `1` on open-write endpoints (default policy). That's the whole product.

---

## What it does today

ApiGate walks source files in a directory and produces:

- **One normalized JSON report** — every endpoint, posture, drift bucket, rubric, headline
- **One single-file HTML report** — rendered through `@stelnyx/report-theme`; visually + structurally identical to SecGate / LuxScope / LuxFaber reports. It makes no external requests when opened (see [Network access](#network-access)).
- **One exit code** — `1` on open-write endpoints (configurable); blocks CI

ApiGate does not run code. It does not send HTTP requests. It does not require credentials or a running server. Everything happens at parse-time against source files.

The bounded scan builds one sorted candidate-file index and shares it across all enabled parsers. File limits, default vendor/build exclusions, symlink skipping, depth limits, and progress reporting therefore apply once per scan rather than once per framework.

---

## Frameworks

| Framework  | Detection                                                                                                                |
|------------|--------------------------------------------------------------------------------------------------------------------------|
| **Express**  | acorn AST for `.js/.mjs/.cjs`; regex fallback for `.ts/.tsx`. Resolves `app.use('/prefix', router)` mounts in the same file and across files: `app.use('/p', mw, importedRouter)` (the last argument is the router) follows relative imports (`./x.js`, `./x`, `./dir` to `dir/index.js`; ESM default, named and namespace imports; CommonJS `require`) to a router the file exports (`export default r`, `export { r }`, `export const r`, `module.exports = r`, `module.exports = { r }`, `exports.x = r`), including routers that mount other routers in other files. Mount middleware is added to the route's auth markers, and a router mounted twice yields one route per prefix. An exported `Router()` that no resolved mount reaches (alias or package imports such as `@/routes/x`, mounts in `.ts/.tsx` files, scans of a sub-directory, factory exports like `module.exports = function build() {...}`, cycles, more than 64 prefixes, routers nested inside a mounted file, a router mounted both in its own file and from another file, a router whose mount owner is nested on another local Router(), a router whose same-file owner sits on an `express()` app that is itself mounted) is `UNRESOLVED` with reason `mount-prefix-cross-file`; an `express()` app stays a root. A path-less mount middleware must be a function defined in the mounting file, otherwise the prefix counts as dynamic. `.ts/.tsx` files are never rewritten across files, so their routers keep their own path. AST files also track any variable assigned from `express()` / `express.Router()` / `Router()` whatever its name, and parse `app.route('/x').get(...).post(...)` chains. Path-less `router.use(requireAuth)` guards routes registered on that router after it only when `router` is a `const/let/var` declared once from a router factory, never reassigned, and the `use()` is a plain statement in the same block as the declaration. These `use()` calls are ignored (routes stay OPEN): `this.router.use(...)`, a router received as a parameter, a `use()` inside `if` or a helper function, `X.use(someCall(), auth)`, and wrappers like `jwt(...).unless(...)`. Not resolved: re-export barrels, aliases and package imports (see above), path-less `app.use(auth)` flowing into routers mounted on `app`, `route('/x').all(auth)` guarding the other verbs of the chain, and all of the above in `.ts/.tsx` files. Routers created in factory functions or received as parameters are parsed (routes and mounts), with the `use()` limits above. These routes count only in a repository that uses Express: a scanned file imports or requires `express`, or the target's `package.json` declares it. Otherwise `app.get(...)` and `router.get(...)` calls, which Hono and Koa also use, are not counted. |
| **Fastify**  | acorn AST for `.js/.mjs/.cjs`; regex extractor for `.ts` (no TypeScript dependency, `fastify.delete<{ Params: ... }>(...)` generics are skipped). The extractor also handles `.mts/.cts`, and the CLI scan collects them. Handles `fastify.<method>(...)` and `fastify.route({ method, url, preHandler })`. `register(plugin, { prefix })` prefixes are not applied. |
| **NestJS**   | Decorator extraction over `.ts/.tsx/.js/.mjs`. Pairs `@Controller(...)` with method decorators `@Get / @Post / @Put / @Patch / @Delete / @Options / @Head / @All`. Captures class- and method-level guards (`@UseGuards`, `@Auth`, `@Roles`), global guards (`APP_GUARD` providers, `useGlobalGuards`) and a literal `setGlobalPrefix()`; see [NestJS global guards and prefix](#nestjs-global-guards-and-prefix). The `@nestjs/swagger` decorators (`@ApiBearerAuth`, `@ApiCookieAuth`, `@ApiSecurity`, `@ApiOAuth2`, `@ApiBasicAuth`) only describe the OpenAPI document, so they do not count as auth. |
| **OpenAPI**  | Parses `*.yaml`/`*.yml`/`*.json` with `swagger:` (2.0) or `openapi:` (3.x) root. Honors operation-level `security` and root inheritance. |

Nothing else is parsed. For example, ApiGate does not read FastAPI, Django or Flask (Python), Hono, tRPC, Koa, or Next.js and Remix route handlers. On a repository built only on those it finds 0 endpoints and reports `NOTHING_ANALYSED`. In a repository that also uses Express, their `app.get(...)`-style calls can still be read as Express routes.

Routes that can't be statically resolved (dynamic mount prefixes, computed method names, unparseable files) are emitted as `UNRESOLVED` — never guessed. They count against the **Inventory Resolved** rubric so the report tells you what ApiGate could and couldn't see.

---

## Network access

ApiGate makes **zero** network calls. No telemetry, no account, no phone-home, no advisory database, no spec fetching from URLs. Reports are written to local files only. Code never leaves your machine.

This is unconditional, not a flag. Air-gapped CI works as well as a developer laptop.

The HTML report is one file with inlined CSS and script. It loads no web fonts, scripts or stylesheets from other hosts, so opening it in a browser makes no external requests. The report uses the system font stack.

---

## What this does NOT prove

The honesty wedge of ApiGate. The report renders this section in every run, never hidden behind a toggle:

1. **Static analysis cannot verify runtime authorization (BOLA / object-level access).** ApiGate only inspects declared auth posture, not the correctness of the auth middleware itself.
2. An endpoint with a declared auth identifier in its middleware chain is classified `GUARDED` — the middleware may still be misconfigured, bypassable, or insecure at runtime.
3. Routes mounted via dynamic strings (computed prefixes, runtime registration, factory functions) are reported as `UNRESOLVED` rather than guessed.
4. ApiGate uses a built-in heuristic pattern list to mark common public-auth paths (login / signup / refresh / health / OAuth callbacks) as **intentional-public**. The heuristic is deterministic and configurable but can be wrong both ways — review the marked endpoints and override `publicAuthPatterns` in `.apigate.config.json` if your project disagrees.
5. ApiGate makes zero network calls. It does not send code, telemetry, or scan artifacts anywhere.

If you need runtime authorization testing (BOLA, IDOR, broken object-level auth), use a dynamic scanner. ApiGate complements DAST tooling; it does not replace it.

### Heuristic posture: public-by-design

Most APIs intentionally expose a handful of unauthenticated endpoints — sign-up, login, refresh, password reset, OAuth callbacks, health probes. Without help, ApiGate's `openWriteMethods: true` default would flag every one of these as FAIL on first run.

ApiGate ships a deterministic, exact-match list of these patterns (see `lib/heuristics.mjs` → `DEFAULT_PUBLIC_AUTH_PATTERNS`). Endpoints matched by the list:

- **Stay in the inventory** — they're never hidden.
- **Keep their declared posture** (OPEN / UNKNOWN) — the heuristic does not lie about what the code says.
- **Are excluded from the default exit-1 gate.**
- **Are excluded from the Auth Coverage denominator.**
- Are tagged `PUBLIC` (in addition to their posture) in the HTML report.

Override the pattern list:

```json
{
  "publicAuthPatterns": [
    { "method": "POST", "path": "/api/v2/auth/login" },
    { "method": "GET",  "path": "/api/v2/auth/google/callback" }
  ]
}
```

`[]` disables the heuristic entirely (every open endpoint counts).
`failOn.intentionalPublic: true` keeps the heuristic for the report but makes those endpoints fail the gate (strict / compliance mode).

---

## Install

### From npm (recommended)

```bash
npm install -g @stelnyx/apigate
```

### One-shot via npx

```bash
npx @stelnyx/apigate .
```

### From source

```bash
git clone https://github.com/Stelnyx/apigate.git
cd apigate
npm install
chmod +x apigate.js
sudo ln -sf "$(pwd)/apigate.js" /usr/local/bin/apigate
```

---

## Usage

```bash
# Scan current directory
apigate .

# Scan a specific path
apigate /path/to/project

# Write reports to a custom directory
apigate /path/to/project --output-dir /tmp/reports

# Strip absolute paths (auto-on when CI=true)
apigate /path/to/project --strip-paths

# JSON only / HTML only
apigate . --format json
apigate . --format html

# Raise or lower scan safeguards for unusual trees
apigate . --max-files 50000 --max-depth 40 --max-file-bytes 2097152 --scan-timeout-ms 60000

# Scan a multi-project workspace intentionally
apigate /path/to/workspace --allow-workspace --max-files 50000

# Show parser warnings
apigate . --debug

# PR-aware: did this branch introduce a new unauthenticated route?
apigate . --diff main

# Narrow the visible endpoint table (view-only — does not affect exit code)
apigate . --filter risk=HIGH,posture=OPEN

# Print one endpoint's evidence chain (no files written, exit 0)
apigate . --explain GET /audit/security-events

# Tighten the gate at CI time without editing .apigate.config.json
apigate . --fail-on open-write,unknown,drift,missing-spec,new-open-write

# Byte-stable timestamp for CI (matches SOURCE_DATE_EPOCH convention)
APIGATE_TIMESTAMP="$(date -u +%Y-%m-%dT%H:%M:%SZ)" apigate .

# Version / help
apigate --version
apigate --help
```

**`--fail-on` tokens** (comma-separated):

| Token                | Maps to                                  |
|----------------------|------------------------------------------|
| `open-write`         | `failOn.openWriteMethods = true`         |
| `open-read`          | `failOn.openReadMethods  = true`         |
| `unknown`            | `failOn.unknown          = true`         |
| `drift`              | `failOn.drift            = true`         |
| `intentional-public` | `failOn.intentionalPublic = true`        |
| `new-open-write`     | `failOn.newOpenWrite     = true` (needs `--diff`) |
| `missing-spec`       | `requireSpec             = true`         |
| `empty`              | `failOn.emptyInventory   = true` (exit 1 when no code or spec endpoints are found) |

Unknown tokens throw — CI typos can never silently relax policy.

**`--filter` grammar:**

```
key=value
key=v1|v2          # OR within a key
key1=v1,key2=v2    # AND across keys
```

Keys: `risk` (HIGH|MED|LOW), `posture` (GUARDED|OPEN|UNKNOWN), `framework`
(express|fastify|nest|openapi), `method` (any HTTP verb), `changed`
(added|removed|changedPosture|changedRisk — requires `--diff`).

**Exit codes**

| Code | Meaning                                                          |
|:----:|------------------------------------------------------------------|
| `0`  | PASS — `gate.reasons` is empty; or NOTHING_ANALYSED — no code endpoints and no OpenAPI spec were found |
| `1`  | FAIL — `gate.reasons[]` lists the exact gate(s) that fired       |
| `2`  | Invalid target or CLI error                                      |

The `gate.reasons[]` array in the JSON report holds the locked enum set
(`drift`, `intentional-public`, `missing-spec`, `new-open-write`, `no-endpoints`,
`open-read`, `open-write`, `unknown-endpoint`) sorted lexicographically and deduplicated, so CI can
grep failure causes without scraping stdout.

---

## Configuration

Create `.apigate.config.json` in your scan target directory. All fields optional.

```json
{
  "frameworks": {
    "express": true, "fastify": true, "nest": true, "openapi": true
  },
  "auth": {
    "express":  ["requireAuth", "passport.authenticate", "jwt"],
    "fastify":  ["onRequest", "preHandler", "fastify.authenticate"],
    "nest":     ["UseGuards", "AuthGuard", "JwtAuthGuard"]
  },
  "failOn": {
    "openWriteMethods":  true,
    "openReadMethods":   false,
    "unknown":           false,
    "drift":             false,
    "intentionalPublic": false,
    "newOpenWrite":      true,
    "emptyInventory":    false
  },
  "publicDecorators": ["Public", "SkipAuth", "AllowAnonymous"],
  "requireSpec": false,
  "strictPublic": false,
  "excludePaths": ["node_modules/**", "**/node_modules/**", "dist/**", "**/dist/**", "**/*.test.*"],
  "scan": {
    "maxFiles": 20000,
    "maxDepth": 30,
    "maxFileBytes": 1048576,
    "timeoutMs": 30000
  }
}
```

A fully-commented example config lives at [`.apigate.config.example.json`](.apigate.config.example.json) — copy into your repo as `.apigate.config.json` and edit.

### Field reference

| Field         | Type    | Default                                | Description                                                                 |
|---------------|---------|----------------------------------------|-----------------------------------------------------------------------------|
| `frameworks`  | object  | all `true`                             | Toggle individual parsers                                                  |
| `auth`        | object  | per-framework defaults                 | Identifier names that classify an endpoint as `GUARDED` when present       |
| `failOn`      | object  | `openWriteMethods` and `newOpenWrite` `true`, the rest `false` | Exit-code policy: `openWriteMethods`, `openReadMethods`, `unknown`, `drift`, `intentionalPublic`, `newOpenWrite`, `emptyInventory` |
| `publicAuthPatterns` | array | `null` (built-in list)          | `{ method, path }` pairs marked intentional-public. `[]` disables the heuristic |
| `severityOverrides` | array | `[]`                             | `{ method, path, risk, reason }` entries that pin an endpoint's risk tier (exact method and path) |
| `publicDecorators` | array | `["Public", "SkipAuth", "AllowAnonymous"]` | NestJS decorator names (no `@`) that cancel the global guard for the controller or method carrying them. `[]` disables it |
| `requireSpec` | boolean | `false`                                | Fail when no OpenAPI 2/3 spec is detected                                |
| `strictPublic`| boolean | `false`                                | Disable built-in public-auth patterns unless `publicAuthPatterns` is set  |
| `excludePaths`| array   | vendor/build/test dirs                 | Globs of files to skip during the walk                                    |
| `scan`        | object  | bounded file/depth/size/time limits    | Safety limits for pathological trees                                      |

### Precedence

```
CLI flag  >  .apigate.config.json  >  built-in defaults
```

Missing config: silent, defaults apply. Invalid JSON: error logged, defaults apply.

### Auth identifier configuration

ApiGate's classifier reports `GUARDED` when one of the declared auth identifiers appears in the endpoint's middleware/decorator chain. The defaults:

- **Express**: `requireAuth`, `authenticate`, `passport.authenticate`, `ensureAuthenticated`, `isAuthenticated`, `verifyToken`, `requireRole`, `requireScope`, `jwt`, `checkJwt`
- **Fastify**: `onRequest`, `preHandler`, `fastify.authenticate`, `verifyJWT`, `requireAuth`
- **NestJS**: `UseGuards`, `Auth`, `Authenticated`, `RequireAuth`, `Roles`, `JwtAuthGuard`, `AuthGuard`

A helper counts only where ApiGate sees it in the route's own chain. In Express that means a route argument (`app.get('/x', security.isAuthorized(), handler)` is matched as `isAuthorized`), a path-less `app.use(helper)` before the route, or the middleware of an `app.use('/p', mw, router)` mount. A middleware mounted on a path alone, such as `app.use('/api/basket', security.isAuthorized())`, is not attached to the routes declared elsewhere, so they stay `OPEN` even when the name is listed.

For project-specific helpers (e.g., a custom `requireOrg` middleware), set the list in `.apigate.config.json`. A list replaces that framework's defaults, so repeat the defaults you still use:

```json
{ "auth": { "express": ["requireAuth", "requireOrg", "requireBilling"] } }
```

ApiGate does **not** inspect what these identifiers do at runtime. Their declared presence is the signal — that's the static-analysis honesty contract.

### NestJS global guards and prefix

ApiGate reads these forms in any scanned file (comments are ignored):

- `{ provide: APP_GUARD, useClass: X }` or `{ provide: APP_GUARD, useExisting: X }`, in any key order, with no nested braces inside the literal.
- `app.useGlobalGuards(new A(), new B())`.
- `app.setGlobalPrefix('literal')`, optionally with `{ exclude: [...] }`.

The rule: the guard class names (`X`, `A`, `B`) are added as markers to **every** Nest endpoint found in the scan, and an endpoint becomes `GUARDED` only if one of those names is in `auth.nest`. `JwtAuthGuard` and `AuthGuard` are in the defaults. A global guard with any other name (say `OrgGuard`) changes nothing: its endpoints stay `OPEN` until you add the name, for example `{ "auth": { "nest": ["UseGuards", "OrgGuard"] } }`. ApiGate does not judge what a guard does.

A controller or method decorated with a `publicDecorators` name (default `Public`, `SkipAuth`, `AllowAnonymous`) does not receive the global guard markers, so it stays `OPEN`. Decorators are matched by name only. An explicit marker on the same endpoint, such as `@UseGuards(JwtAuthGuard)` next to `@Public()`, is kept and the endpoint is `GUARDED`.

The prefix applies to every Nest endpoint in the scan. A non-literal argument (`setGlobalPrefix(process.env.PREFIX)`) or two calls with different prefixes leave all Nest endpoints unresolved (`global-prefix-not-static-string`). In `exclude`, string entries and `{ path, method }` entries are matched against the un-prefixed controller plus method path by exact text; the `method` is not checked. A non-literal `exclude`, or a pattern with route parameters, is ignored and the prefix still applies.

Limits: the scope is the whole scan, not a module or app, so a monorepo with several Nest apps in one scan shares guards and prefix. Not detected: `useFactory` and `useValue` providers, guards passed to `useGlobalGuards` as a variable, `RouterModule` path trees, versioning.

---

## Dogfood

ApiGate has been scanned against four targets. The committed sample reports in `samples/` are versioned artifacts: `realworld-express` was produced with ApiGate 0.2.0, `immich-nest` and `ghost-express` with 0.2.1 (the `version` field of each `apigate-report.json`). The first is a **vendored test fixture** (100/100). The rest are real public / production codebases — their numbers move with each scan because the codebases and the parser move. Reproducing a scan today with the commands below produces a current-version report, not a copy of the committed artifact.

| Target | Framework | Endpoints | Headline | Role |
|---|---|---:|---:|---|
| [`samples/realworld-express`](samples/realworld-express/) (report for [`test/fixtures/realworld-express`](test/fixtures/realworld-express/), SHA in its SOURCE.md) | Express | 20 | **100** | Baseline fixture, also used by `test/scan-safeguards.mjs`. **Not a marketing showcase.** |
| [`samples/immich-nest`](samples/immich-nest/) (cloned, SHA in SOURCE) | NestJS | 255 | **64** | Real public NestJS reference — [Immich](https://github.com/immich-app/immich), ~50K★. 183 guarded · 35 open · 14 HIGH risk. |
| [`samples/ghost-express`](samples/ghost-express/) (cloned, SHA in SOURCE) | Express | 303 | **66** | Real public Express reference — [Ghost](https://github.com/TryGhost/Ghost), ~50K★. Demonstrates `auth.express` customization. |
| slstudio (private) | NestJS | 423 | **70** | Private production reference. 330 guarded · 96 open · 52 HIGH risk. |

**What the numbers say.**

- `realworld-express` 100/100 doesn't mean ApiGate "passed Express" — it is a small vendored fixture.
- `immich` 64/100 and `ghost` 66/100 are honest scans of real codebases against ApiGate's default policy + lightweight per-repo config. Both have real OPEN findings worth triage; both also exhibit the known parser limits documented in `parserCapabilities` (for example project-specific middleware names).
- `slstudio` 70/100 internal — surfaced ~39 false-GUARDED endpoints whose only declared marker was `@ApiBearerAuth` (Swagger doc decorator) on first run. Reviewable in 30 seconds via `matchedAuthMarker`. Since 0.4.1 the `@nestjs/swagger` decorators are no longer auth markers.

**Reproducing the public scans:**

```bash
# Immich
git clone --depth 1 https://github.com/immich-app/immich /tmp/immich
APIGATE_TIMESTAMP="2026-05-20T00:00:00.000Z" \
  apigate /tmp/immich/server --strip-paths

# Ghost (needs a small auth.express extension — see samples/ghost-express/SOURCE.md)
git clone --depth 1 https://github.com/TryGhost/Ghost /tmp/ghost
APIGATE_TIMESTAMP="2026-05-20T00:00:00.000Z" \
  apigate /tmp/ghost/ghost/core --strip-paths
```

For tighter CI gates:

```json
{
  "failOn": { "unknown": true, "intentionalPublic": true, "newOpenWrite": true },
  "requireSpec": true,
  "strictPublic": true
}
```

`failOn.unknown` means "cannot prove guarded" fails the run. `requireSpec` prevents a green drift score when no OpenAPI file is present. `strictPublic` disables the built-in public-auth list unless your repo provides `publicAuthPatterns`. `newOpenWrite` (default ON with `--diff`) fails when a PR adds an unauthenticated write endpoint.

---

## CI / CD

### GitHub Actions — minimal

```yaml
- name: Run ApiGate
  run: npx @stelnyx/apigate .
  # exits 1 on open write endpoints by default — blocks the pipeline
```

### Non-blocking (report only)

```yaml
- name: Run ApiGate
  run: npx @stelnyx/apigate . || true

- name: Upload report
  uses: actions/upload-artifact@v4
  with:
    name: apigate-report
    path: |
      apigate-report.json
      *.html
```

### Releasing ApiGate

Package releases are published by the `Publish` GitHub Actions workflow when a
`vX.Y.Z` tag is pushed. The workflow uses npm trusted publishing through
OIDC, so there is no npm token in GitHub secrets and no local publish step.

Release summary: bump the npm version, merge to `main`, push a matching
`vX.Y.Z` tag on `main`, then confirm the workflow run and the npm provenance
with `npm view`. There is no GitHub Release step. See
[CONTRIBUTING.md](CONTRIBUTING.md#releases) for the exact checklist and npm
Trusted Publisher settings.

---

## Report output

Each run writes:

- **`apigate-report.json`** — machine-readable, schema below
- **`<repo-name>.html`** — single-file HTML report (rendered through `@stelnyx/report-theme`)

### JSON schema

```json
{
  "version": "0.4.2",
  "rubricVersion": "v1",
  "riskVersion": "v1",
  "timestamp": "ISO 8601",
  "target": "/absolute/path or repo basename",
  "mode": "static",
  "status": "PASS | FAIL | NOTHING_ANALYSED",
  "gate": {
    "status": "PASS | FAIL | NOTHING_ANALYSED",
    "reasons": ["drift", "intentional-public", "missing-spec", "new-open-write", "no-endpoints", "open-read", "open-write", "unknown-endpoint"]
  },
  "headlineScore": 85,   // null when no code endpoints were found (rubrics too)
  "rubrics": {
    "inventoryResolved": 86,
    "authCoverage": 60,
    "openEndpointRisk": 88,
    "specDrift": 90,
    "determinism": 100
  },
  "summary": {
    "endpoints": 7, "resolved": 6, "unresolved": 1,
    "guarded": 4, "open": 2, "unknown": 1, "intentionalPublic": 2,
    "risk": { "HIGH": 1, "MED": 1, "LOW": 5 },
    "specEndpoints": 6, "shadow": 1, "stale": 1, "authDrift": 0,
    "unknownReasons": { "mount-prefix-not-static": 1 }
  },
  "endpoints": [
    {
      "method": "GET | POST | PUT | PATCH | DELETE | OPTIONS | HEAD | ALL",
      "path":   "/users/:id",
      "file":   "src/server.js",
      "line":   42,
      "framework": "express | fastify | nest | openapi",
      "resolved": true,
      "posture":  "GUARDED | OPEN | UNKNOWN",
      "intentionalPublic": false,
      "authMarkers": ["requireAuth"],
      "matchedAuthMarker": "requireAuth",
      "risk": "HIGH | MED | LOW",
      "riskReason": "open write method",
      "unresolvedReason": null
    }
  ],
  "drift": {
    "shadow":    [{ "kind": "shadow",  "method": "POST", "path": "/x", "note": "..." }],
    "stale":     [{ "kind": "stale",   "method": "GET",  "path": "/y", "note": "..." }],
    "authDrift": [{ "kind": "authDriftDeclaredOnly", "method": "PUT", "path": "/z", "note": "..." }]
  },
  "refDiff": {
    "baseRef": "main",
    "baseSha": "abc12345...",
    "added":           [{ "method": "POST", "path": "/admin/purge", "posture": "OPEN", "risk": "HIGH", "intentionalPublic": false }],
    "removed":         [],
    "changedPosture":  [{ "method": "PUT", "path": "/x", "from": "GUARDED", "to": "OPEN" }],
    "changedRisk":     [{ "method": "POST", "path": "/y", "from": "MED", "to": "HIGH" }]
  },
  "frameworksDetected": ["express", "openapi"],
  "specsDetected": ["openapi.yaml"],
  "parserCapabilities": {
    "express":  { "sameFileMountPrefix": true, "crossFileMountPrefix": true, "dynamicMountPrefix": "UNRESOLVED", "routeChains": "AST files: ...", "routerLevelMiddleware": "AST files: ..." },
    "fastify":  { "registerPrefixPropagation": false, "routeOptionsParsed": true },
    "nest":     { "controllerObjectArg": "path field only", "classLevelGuards": true },
    "openapi":  { "missingSecurity": "UNKNOWN (conservative)", "operationSecurityEmptyArray": "OPEN" }
  },
  "riskTier": { "version": "v1", "sensitivePathTokens": 9, "buckets": ["HIGH","MED","LOW"], "overrideHook": "config.severityOverrides" },
  "filter": "risk=HIGH,posture=OPEN",
  "warnings": [],
  "limitations": ["..."]
}
```

### Keys by version

| Added in | Key | Why |
|---|---|---|
| 0.1.2 | `gate.reasons[]` | Enum-locked list of gates that fired. CI grep target. |
| 0.1.2 | `endpoints[].matchedAuthMarker` | First declared identifier that triggered a GUARDED classification. |
| 0.1.2 | `summary.unknownReasons{}` | Per-`unresolvedReason` counts. |
| 0.1.2 | `parserCapabilities{}` | Frozen matrix of what each parser sees vs. leaves unresolved. |
| 0.2.0 | `refDiff{}` | PR-aware diff vs a git ref. Surfaces added / removed / changedPosture / changedRisk. |
| 0.2.0 | `endpoints[].risk` / `riskReason` | Per-endpoint HIGH/MED/LOW tier. Frozen v1 ladder. |
| 0.2.0 | `summary.risk{}` | HIGH/MED/LOW counts. |
| 0.2.0 | `riskTier{}` + `riskVersion` | Rubric version of the risk ladder. |
| 0.2.0 | `filter` | The filter expression in effect (view-only). |
| 0.3.0 | `parserCapabilities.nest.methodDecoratorsBelowAnchor` | Now `true` — bidirectional decorator scan captures markers above AND below `@Get`/`@Post`. |
| 0.3.0 | `parserCapabilities.nest.globalGuardDetection` | As of 0.3.0, documented as `NOT DETECTED` — NestJS `APP_GUARD` / `useGlobalGuards` providers are invisible. Superseded by 0.4.0. |
| 0.3.0 | LIMITATIONS entry #7 | As of 0.3.0, the global-guard blind spot was disclosed in every printed report. Rewritten in 0.4.0. |
| 0.3.4 | `parserCapabilities.express.routerVariableTracking` / `routeChains` / `routerLevelMiddleware` | Any-name routers, `route()` chains and path-less `X.use(mw)` markers (AST files only). |
| 0.4.0 | `parserCapabilities.nest.globalGuardDetection` | Now `true`. New keys `globalGuardRules`, `globalPrefix`, `publicDecorators`; new unresolved reason `global-prefix-not-static-string`. The LIMITATIONS global-guard entry is rewritten. |

### Posture tiers

| Posture     | Meaning                                                                                  |
|-------------|------------------------------------------------------------------------------------------|
| **GUARDED** | At least one declared auth identifier present in the endpoint's middleware/decorator chain |
| **OPEN**    | Endpoint resolved, no auth identifier present                                            |
| **UNKNOWN** | Endpoint itself is unresolved, OR (specs) no security block present                      |

### `matchedAuthMarker` in practice — what reviewability looks like

`matchedAuthMarker` (added in v0.1.2) is the lever for catching a false GUARDED without changing the trust model. The classifier still flags an endpoint GUARDED when any declared identifier appears in its decorator chain — but the report now shows you exactly *which* identifier triggered the match, so an unusual one stands out.

Real example from dogfooding v0.1.2 against a 423-endpoint production NestJS app:

```
matchedAuthMarker distribution (GUARDED endpoints):
  313  ApiBearerAuth   ← Swagger documentation decorator
   12  UseGuards       ← actual runtime guard
    2  Roles
```

`@ApiBearerAuth()` is a Swagger documentation decorator, **not** a runtime guard. 313 of the 327 GUARDED endpoints matched on it. Most are still protected by a global `APP_GUARD` registered in `app.module.ts` (that scan predates global guard detection, see `parserCapabilities.nest`), but 39 had no other guard identifier in their decorator chain at all. Without `matchedAuthMarker` those would have been silent in the report. With it, the reviewer has a 30-second triage path.

That scan ran with the defaults of the time, which listed `ApiBearerAuth` as an auth marker. Since 0.4.1 the `@nestjs/swagger` decorators are not in the defaults, so those endpoints are `OPEN` unless a real guard is found; only a custom `auth.nest` list in `.apigate.config.json` that names them counts them again.

---

## Design parity

ApiGate shares the same report shell, navigation, typography, and design tokens as SecGate, LuxScope, and LuxFaber. The HTML report is rendered through `@stelnyx/report-theme@^0.1.4` with no fork or parallel document shell. See [DESIGN_PARITY.md](DESIGN_PARITY.md) for the contract.

If a missing theme component blocks ApiGate, the resolution is an upstream PR to `report-theme`, not a local patch. That's how the four-tool shelf stays one product.

---

## Documentation

| Doc                                                    | What's in it                                                                   |
|--------------------------------------------------------|--------------------------------------------------------------------------------|
| [`CHANGELOG.md`](CHANGELOG.md)                         | Version history — Added / Changed / Fixed per release                          |
| [`ARCHITECTURE.md`](ARCHITECTURE.md)                   | Module map, pipeline, scoring and gate logic, determinism, test layout         |
| [`OPEN-CORE.md`](OPEN-CORE.md)                         | OSS core boundary and paid extension roadmap                                   |
| [`DESIGN_PARITY.md`](DESIGN_PARITY.md)                 | The report-theme consumption contract                                          |
| [`SECURITY.md`](SECURITY.md)                           | Vulnerability reporting, SLA, coordinated disclosure                           |
| [`CONTRIBUTING.md`](CONTRIBUTING.md)                   | Dev setup, branch + commit conventions, PR checklist                           |

---

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Report vulnerabilities privately per [`SECURITY.md`](SECURITY.md) — **do not open public issues for security reports**.

---

## License

[MIT](LICENSE) — © Stelnyx
