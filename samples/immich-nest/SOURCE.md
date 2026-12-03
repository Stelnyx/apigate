# Sample: Immich (NestJS)

Public OSS NestJS reference. The committed `apigate-report.json` was generated with ApiGate v0.2.1; the reproduction command below runs the current CLI and produces a newer-version report.

## Upstream

- Repo: <https://github.com/immich-app/immich>
- Path scanned: `server/`
- Pinned SHA: `815ff677fc4837e46d58c47312bd98e04163a69a`

## Reproduce

```bash
git clone --depth 1 https://github.com/immich-app/immich /tmp/immich
cd /tmp/immich && git checkout 815ff677fc4837e46d58c47312bd98e04163a69a
APIGATE_TIMESTAMP="2026-05-20T00:00:00.000Z" \
  apigate /tmp/immich/server \
  --output-dir samples/immich-nest \
  --strip-paths
```

## Headline (committed report, v0.2.1)

- 255 endpoints
- 183 GUARDED · 35 OPEN · 37 UNKNOWN · 3 intentional-public
- 14 HIGH · 50 MED · 191 LOW
- Headline 64 / 100 · STATUS FAIL (open-write reason)
- Rubrics: inventory 85 · auth-coverage 72 · open-risk 0 · determinism 100

## Why FAIL is honest here

Immich is in active development; 14 HIGH (open-write) endpoints are real findings worth triage. Some may be protected by NestJS global guards (`useGlobalGuards` / `APP_GUARD`) — this v0.2.1 report records them as `NOT DETECTED` in `parserCapabilities.nest.globalGuardDetection`; global-guard detection shipped in v0.4.0. Pin specific endpoints in `severityOverrides` if an audit determines they are actually protected at runtime.

## What changed in the later v0.3.0 scan on this target

The committed artifact stays at v0.2.1 so the report and its numbers agree.

- Headline: 37 → 64
- GUARDED: 0 → 183
- Root cause: ApiGate's `auth.nest` defaults did not include `Authenticated` (Immich's custom guard decorator) or several Swagger security decorators. Defaults expanded in v0.3 (`Authenticated`, `RequireAuth`, `ApiCookieAuth`, `ApiSecurity`). Since v0.4.1 the Swagger decorators are no longer default auth markers; only runtime guard names count.
- The bidirectional method-decorator scan (Bug A in the v0.3 plan) also lands here but was less load-bearing — Immich already places guards above the HTTP-method decorator. The defaults change carried most of the gain.
