# ApiGate: local Claude Code rules

`@stelnyx/apigate`, an npm CLI that statically inventories Express, Fastify and NestJS
endpoints, classifies auth posture and diffs them against OpenAPI 2/3 specs, with zero
network calls. Released by tag with npm trusted publishing. Global rules in
`~/.claude/CLAUDE.md` apply; this file holds only what is specific here.

## Commands

- Setup: `npm ci`. Node `>=20` (`engines`); the CI matrix runs 20, 22, 24 and 26, the
  publish workflow Node 22.
- Gate: `npm run check` = `lint`, `test`, `npm pack --dry-run`, in that order (the
  pre-tag steps in CONTRIBUTING). `npm test` is 20 `node test/*.mjs` scripts chained
  with `&&`, no test framework; each suite uses `test/_runner.mjs`.
- CI also self-scans the checkout (`node apigate.js . --output-dir /tmp/apigate-self`),
  informational only.

## Tests and fixtures

- Fixtures live in `test/fixtures/<name>/` (a new parser's fixture is `<name>-app/`);
  `sample-app` (Express + OpenAPI) backs `golden-apigate.mjs` and `determinism.mjs`.
- `test/golden-apigate.mjs` has counts, postures, drift buckets and headline (`84`)
  inline. Golden numbers move only on purpose, and the PR description says why.
- Output is deterministic: the report timestamp is the only clock value, overridden by
  `APIGATE_TIMESTAMP`. Set it when comparing JSON or HTML byte for byte.
- A new framework parser follows the "Adding a parser" steps in `ARCHITECTURE.md`
  (parser signature, inventory and config wiring, capabilities, filter values, help
  text), with a fixture under `test/fixtures/` and a `test/parser-<name>.mjs` appended
  to the `test` script.

## Rules of the repo

- The HTML report is rendered only through `@stelnyx/report-theme` (`lib/report.mjs`).
  Never fork, vendor or restyle it; a gap goes upstream as a proposed theme change
  (`DESIGN_PARITY.md`). ESLint rejects `<!doctype` literals outside `lib/report.mjs`.
- Few flags, each with a one-line scenario, grouped under Output, Investigation,
  Policy or Debug in `--help`; no overlap with `.apigate.config.json`. Unknown flag
  values throw.
- Env vars follow `APIGATE_*`. The README quick-start (the first `bash` block,
  `npx @stelnyx/apigate .`) stays at most three lines.
- Runtime dependencies are `acorn`, `acorn-walk`, `yaml` and `@stelnyx/report-theme`;
  adding one needs a justification in the PR (`SECURITY.md`).
- Every PR: README updated when flags, config fields or output shape change; a bullet
  under `[Unreleased]` in `CHANGELOG.md`. A scan writes `apigate-report.json` and
  `<dir-name>.html` into the target; only `samples/**` reports are tracked.

## Release

- One workflow, `.github/workflows/publish.yml`, on a `vX.Y.Z` tag that equals
  `package.json` `version`, on a commit that is an ancestor of `origin/main`. It refuses
  a branch, a mismatched version or a version already on npm. No GitHub Release step.
- Tag only `origin/main`: `git fetch origin && git tag vX.Y.Z origin/main && git push
  origin vX.Y.Z`. Never publish from a laptop.
- npm authenticates by trusted publishing (`npm publish --provenance`): no `NPM_TOKEN`
  or `NODE_AUTH_TOKEN` secret, ever.
