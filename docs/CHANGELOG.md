# Changelog

## 0.5.0 — 2026-10-12

**Lifetime totals on each repo page.** The 14-day columns are a rolling
window — GitHub's own, the one it discards — so they fall as old days age out
even when nothing has changed. That is confusing when a release spike drops
off the back and a repo looks like it collapsed. Each repo page now shows
all-time clones and views beside the windowed figures, plus days on record
and the first day collected, with a note explaining which number does what.

Counts only. GitHub reports uniques per period, so there is no lifetime
unique figure — summing daily uniques would double-count anyone who came
back (ADR-0002).

Stars and forks moved to a second row. They have been zero fleet-wide since
the project started and did not deserve top billing over the number that
answers "has anyone ever cloned this".

## 0.4.0 — 2026-09-28

**Collects the whole fleet in one run.** The chunked collector existed to
survive the free plan's 50 subrequests per invocation. On Workers Paid the
ceiling is 1000, so the fleet no longer needs slicing: `REPOS_PER_RUN`
defaults to 60 and `MAX_EXTERNAL` is 400. The guard is now a runaway-loop
stop rather than a ceiling.

Every repo is now collected every three hours instead of once a day or so.
The cursor still works and the free-plan values are documented, so nothing
here is one-way. Measured on a 37-repo fleet: 39 repos, 262 calls, 119
seconds in a single run.

## 0.3.0 — 2026-09-21

Everything since the move to Cloudflare. Clio stopped being a clone counter:
it now collects package downloads and open issues alongside traffic, alerts
when its own collector stalls, mirrors GitHub's secret-scanning alerts, and
has per-repo detail pages, a light theme, and daily time series that outlive
GitHub's fourteen-day window. The dated sections below are the detail.

### Issues panel (2026-09-21)

**Issues and PRs across the fleet**, from one search call per run
(`user:<owner> is:open`) rather than one call per repo, which would not fit the
free tier's budget. Migration 0004 adds `issues` with `author_kind` —
owner, external or bot — because who opened it is the entire point. An issue
from someone other than the owner is the strongest adoption signal available:
clones are mostly machines and downloads mostly mirrors, but nobody files a
bug against software they never ran. External issues are listed first and
highlighted; each repo gets an open-count tag in HOT and a full list on its
detail page. Reconciliation to closed only happens when a search returned the
complete set, so a second page is never mistaken for resolved issues.

**Never-collected is distinguished from empty.** The first build told the
dashboard "nobody has opened an issue" when the search had simply not run.
It now records a successful run and says "not collected yet" until one exists.

**`REPOS_PER_RUN` lowered from 7 to 6.** The fleet grew to 37 and the
secret-alerts lookup added a call per repo, so seven repos alone reached the
45-call guard. That starved the fleet-wide lookups entirely and could cut the
last repo in a slice short mid-collection. A full cycle now takes about seven
runs instead of six — roughly 21 hours, well inside GitHub's 14-day window.

### Package downloads, collector alerting, light theme (2026-08-22)

**Package downloads.** Migration 0002 adds `packages` and
`package_downloads_daily`, keyed `(name, day)` and upserted with MAX like
`traffic_daily`, so re-reading an overlapping window stays idempotent. The
collector fetches pypistats after the repo slice, so repos keep first claim on
the free plan's subrequest budget; one call per package returns the full daily
history. A fourth chart panel and a PACKAGES table appear only when
`PYPI_PACKAGES` names something, and `/api/series` now returns downloads
alongside traffic.

The point is calibration, not vanity. Clones are largely mirrors, CI and
scanners; downloads are a harder signal, and putting both on one time axis
against the commit bars makes it obvious which is which.

**Collector alerting.** A silent collector was the worst failure available
here, because Clio holds days GitHub has already deleted and a gap cannot be
backfilled. Two checks: no successful sync within `STALE_RUN_HOURS` or three
consecutive failures, and — separately — any repo uncollected for
`STALE_REPO_DAYS`. The second exists because chunked collection means the
cursor can stick on part of the fleet while everything else updates, starving
one repo without the dashboard looking wrong.

`/healthz` now reports collector state and returns 503 when unhealthy, exposing
only ok, last sync and a problem count since it sits ahead of Access. Alerts
POST plain text to `ALERT_WEBHOOK`, suppressed for `ALERT_MIN_HOURS` between
repeats. Empty webhook disables alerting; the dashboard banner appears only
when something is wrong.

**Light theme.** All colours now derive from one set of custom properties with
a `[data-theme=light]` override, including the SVG charts — inline SVG inherits
the document's variables, so the panels follow the theme rather than leaving
neon lines on a white page. Light chart hues are re-picked rather than reused.
Theme resolves before first paint, follows `prefers-color-scheme` when unset,
and the header toggle persists an override.

**Docs.** README gains a Configuration section covering every variable, and a
"Why not just use the Insights tab" section: GitHub discards traffic after 14
days with no export, and clone counts mostly are not people.

### Time series (2026-08-03)

Added, cloudflare branch:
- GET /api/series?days=N[&repo=NAME] returns the daily series as JSON. Fleet
  scope aggregates; repo scope returns that repo's rows. Uniques are per-day
  and are never summed (ADR-0002); fleet scope reports peak-per-day.
- ACTIVITY section on the dashboard: 90-day inline SVG of daily clones (area +
  line), views (dashed) and commits (bars, independent scale).
- Per-repo clone sparklines in the HOT table, 30-day window.

No schema change. traffic_daily, commits_daily and repo_metrics_daily were
already keyed (repo_id, day); only the presentation layer was summing them
away. Missing days render as gaps rather than zeros, because at REPOS_PER_RUN
per 3h a full fleet cycle takes about 1.5 days and early per-repo rows are
unevenly dense. A day present with value 0 is a real zero and is drawn.

## 0.2.0 — 2026-07-29 (cloudflare branch)

Ported from the Debian/LXC build to a single Cloudflare Worker with D1, behind
Cloudflare Access, on the free tier. Collection is chunked across runs because
the free plan allows 50 external subrequests per invocation. The self-hosted
build survives on the `debian-lxc` branch.

Full port to Cloudflare. The LXC deployment on `main` is superseded.

### Added
- Worker handling both collection (`scheduled`) and the dashboard (`fetch`).
- D1 schema, migration `0001_init`.
- Chunked collection with a cursor in `sync_state`, and a `Budget` guard on
  external subrequests. See `adr/0003`.
- Cloudflare Access as the authentication boundary, with `REQUIRE_ACCESS`
  defaulting to on so the Worker fails closed. See `adr/0004`.
- Authenticated `GET /sync` and a footer link to advance one slice manually.
- `docs/SETUP-CLOUDFLARE.md` — build from nothing, including both Cloudflare traps.
- `tools/zt-warp-flag.sh`, `tools/cf-redirect-scope.sh`.

### Changed
- Schema ported to SQLite: `BIGINT`→`INTEGER`, booleans as 0/1, dates as TEXT,
  `GREATEST(a,b)`→ two-argument `MAX(a,b)`. Traffic upserts stay idempotent.
- D1 writes batched per repo rather than statement by statement.
- `REPOS_PER_RUN` 8 → 7, for subrequest headroom.

### Fixed
- `stats/commit_activity` returns 202 while GitHub computes it. Skipping outright
  left MOST ACTIVE empty for days; one retry after 3s resolves it, since the first
  request is what triggers the computation.

## 0.1.0 — 2026-07-29

Debian/LXC build: Postgres, a systemd-timed collector, and a Flask dashboard
behind Basic auth.

First working version.

### Added
- Collector: repos, daily metrics, traffic, referrers, paths, star history,
  commit history. Stdlib HTTP + psycopg2, no dependency tree.
- Postgres schema, 8 tables, idempotent traffic upserts.
- Flask dashboard with Basic Auth: metric tiles, HOT, REFERRERS,
  MOST ACTIVE, GOING COLD.
- systemd collector timer (daily, jittered, persistent) and gunicorn web unit.
- `install.sh` — reproducible build on fresh Debian 12.

### Fixed
- Postgres cluster forced to C.UTF-8. The default SQL_ASCII cluster raised
  `UnicodeEncodeError` on any non-ASCII repo description and aborted the sync
  partway through the fleet. See `adr/0001`.

### Notes
- Dashboard reports peak-per-day uniques, never summed. See `adr/0002`.
- No tailnet identifiers in tracked files; footer host comes from `.env`.
