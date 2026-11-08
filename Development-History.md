# Development History

This page documents the development history of **Finance Stack** across its
released series — from the first stable tag (**v0.1.0**) through the safety and
stability commitment of **v1.0.0**. It covers what shipped in each release, the
themes that grouped releases into phases, and the key implementation decisions
made along the way.

The earlier alpha phase — the pre-alpha infrastructure work and the
`v0.1.0-alpha.1` – `v0.1.0-alpha.5` application buildout — is recorded
separately on the
[Alpha Development History](https://github.com/aellington89/finance-stack/wiki/Alpha-Development-History)
page. Releases after v1.0.0 continue on
[Development History 1.x](https://github.com/aellington89/finance-stack/wiki/Development-History-1.x).

For the authoritative, per-issue record see
[`CHANGELOG.md`](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md);
for how milestones map to versions, see
[`docs/roadmap.md`](https://github.com/aellington89/finance-stack/blob/0088e93/docs/roadmap.md).

---

## Table of Contents

- [Overview](#overview)
- [Release timeline at a glance](#release-timeline-at-a-glance)
- [The road to v1.0.0](#the-road-to-v100)
- [v0.1.0 — First stable release](#v010--first-stable-release)
- [v0.1.1 — Importer, tests, and the first security fixes](#v011--importer-tests-and-the-first-security-fixes)
- [v0.1.2 — Assets drill-down and inline transaction editing](#v012--assets-drill-down-and-inline-transaction-editing)
- [v0.1.3 — Liabilities drill-down and dashboard standardization](#v013--liabilities-drill-down-and-dashboard-standardization)
- [v0.1.4 — Release engineering](#v014--release-engineering)
- [v0.1.5 — Phase 0: the migration refactor closes out](#v015--phase-0-the-migration-refactor-closes-out)
- [v0.2.0 — Phase 1: pre-exposure gates](#v020--phase-1-pre-exposure-gates)
- [v0.3.0 — Phase 2: auth-gated lookup-table protection](#v030--phase-2-auth-gated-lookup-table-protection)
- [v0.4.0 — Phase 2.5: deployment & upgrade (the 1.0 release candidate)](#v040--phase-25-deployment--upgrade-the-10-release-candidate)
- [v0.4.1 — The last two stabilization gates](#v041--the-last-two-stabilization-gates)
- [v1.0.0 — Stabilization](#v100--stabilization)
- [Implementation Decisions](#implementation-decisions)
- [Release-to-issue index](#release-to-issue-index)

---

## Overview

The alpha phase built the application: a purpose-built Next.js finance dashboard
that replaced the original Metabase-and-Appsmith stack, feature by feature, over
roughly four weeks in early 2026. The released series is a different kind of
story. It begins by *finishing* that buildout — the last drill-down pages, the
first automated tests — and then turns almost entirely to the question the alpha
never had to answer: **is this thing safe to run with real money in it, and safe
to expose beyond localhost?**

That question reframed the version number. Until **v0.2.0** the app had no
authentication at all — anyone who could reach the port could read and delete
every record. Closing that, and the work that had to sit around it (least-
privilege database roles, backups, audit logging, observability, secret
management, edge hardening), is what the `0.2` → `1.0` line is about. As
[`docs/roadmap.md`](https://github.com/aellington89/finance-stack/blob/0088e93/docs/roadmap.md#what-v100-means-here)
puts it, for an app like this **`1.0.0` is a safety and stability commitment —
"log in, don't lose your data, expose it safely" — not a feature-completeness
claim.** Budgets, forecasting, search and receipts were never inside the 1.0
promise; they are additive `1.x` work.

Two habits define this era and show up in nearly every release below:

- **Every gap becomes a gate.** A defect found once is closed with a CI check
  that fails the next time it recurs — the changelog gate, the seed-reference
  gates, the role-privilege gate, the docs-index gate, the `.trivyignore`
  staleness checker, coverage thresholds, and an end-to-end money-path test all
  arrived this way.
- **The version number carries information.** Releases declare a
  `**Migration:**` marker (`none` / `backward-compatible` / `breaking`) so an
  operator learns the rollback cost *before* upgrading, and from v0.2.0 onward
  each phase is a **minor** bump rather than another `0.1.x` patch.

---

## Release timeline at a glance

| Version | Date | Migration | Theme |
|---|---|---|---|
| _alpha.1–alpha.5_ | 2026-03-05 – 2026-03-28 | — | Application buildout ([Alpha history](https://github.com/aellington89/finance-stack/wiki/Alpha-Development-History)) |
| **v0.1.0** | 2026-03-29 | none | First stable release — unified sidebar navigation |
| **v0.1.1** | 2026-04-16 | none | Importer service, first test suite + CI, Net Worth drill-down, first SQLi fix |
| **v0.1.2** | 2026-05-01 | none | Assets drill-down, inline transaction edit/delete |
| **v0.1.3** | 2026-05-17 | none | Liabilities drill-down, dashboard-layout standardization |
| **v0.1.4** | 2026-07-05 | backward-compatible | Release engineering: migrations, CI gates, versioning, docs split |
| **v0.1.5** | 2026-07-10 | backward-compatible | Phase 0 — `CHECK` constraints; the migration refactor closes out |
| **v0.2.0** | 2026-08-09 | backward-compatible | Phase 1 — auth, DB lockdown, backups, observability, audit, security |
| **v0.3.0** | 2026-08-15 | backward-compatible | Phase 2 — role model, seed-data taxonomy, protected lookup rows |
| **v0.4.0** | 2026-08-22 | none | Phase 2.5 — deployment bundle + verified GHCR images (**1.0 RC**) |
| **v0.4.1** | 2026-08-29 | none | E2E money-path test, coverage thresholds |
| **v1.0.0** | 2026-08-29 | none | **Stabilization** — the safety/stability commitment |

---

## The road to v1.0.0

From v0.2.0 the roadmap organizes releases into **phases**, each a milestone that
maps to one minor version:

| Version | Phase | What it delivered |
|---|---|---|
| v0.1.5 | **Phase 0** — Quick wins + migration refactor | Finished the `0.1.x` tech-debt cleanup |
| v0.2.0 | **Phase 1** — Pre-exposure gates | The first build safe beyond localhost |
| v0.3.0 | **Phase 2** — Auth-gated lookup-table protection | Roles/admin, seed-data integrity |
| v0.4.0 | **Phase 2.5** — Deployment & upgrade | A verified artifact and a safe upgrade — **the 1.0 release candidate** |
| v1.0.0 | **Stabilization** | The safety/stability commitment, once the candidate had proven itself |

The last step is the one worth reading closely. v0.4.0 was declared the release
candidate, and *a candidate is the artifact you run in order to find out what is
wrong with it.* Promoting it to 1.0 the same day would have meant there was never
a candidate period at all. So three **stabilization gates** were defined instead:
[#294](../../issues/294) required the published bundle to actually install and
upgrade on a real host; [#141](../../issues/141) required end-to-end tests of the
core money path; [#142](../../issues/142) required a coverage floor. Only once all
three closed was **v1.0.0 tagged from the same tree as v0.4.1** — the thing that
was actually run, not a fresh build promoted on its predecessor's testing.

---

## v0.1.0 — First stable release

**Date:** 2026-03-29 | **Migration:** none | **Issues:** [#77](../../issues/77)

The alpha ended with every dashboard tab and every CRUD screen built but the
navigation still improvised per page. v0.1.0 added the piece that tied it
together: a unified, persistent **sidebar** (shadcn Sidebar) connecting all
application sections, with a Next.js **route-group split** separating the public
landing page from the authenticated app shell. That split — `(landing)/` with no
chrome, `(app)/` wrapped in the sidebar shell — is the layout seam every later
page and, eventually, the auth gate would hang off of.

Small in surface area, it is the release that turned the alpha's pile of
features into a coherent application, and so it earned the first stable tag.

---

## v0.1.1 — Importer, tests, and the first security fixes

**Date:** 2026-04-16 | **Migration:** none | **Issues:** [#84](../../issues/84), [PR #88](../../pull/88), [#79](../../issues/79), [#67](../../issues/67), [#95](../../issues/95), [#68](../../issues/68)

Three things arrived here that the project would lean on for the rest of its
life: **file ingestion, automated tests, and CI.**

- **The importer became real.** A Docker service polls subfolders under
  `imports/` and routes each subfolder to a parser module ([#84](../../issues/84)),
  and the shared lookup tables were synced across `Finances` / `Finances_Test`
  with the test database auto-seeded with 424 deterministic mock transactions on
  first launch ([PR #88](../../pull/88)).
- **Testing entered the codebase.** An error boundary, a Vitest unit/integration
  suite, and a GitHub Actions CI workflow all landed, and `/test-ui` was gated to
  development only ([#79](../../issues/79)).
- **The first security fix.** A SQL-injection vulnerability in `accounting.ts`
  and `work-expenses.ts` was closed by parameterizing every user-controlled
  filter value, and self-referential transactions were blocked
  ([#79](../../issues/79)). This is the first of a running theme — the parameter-
  ization discipline that [#179](../../issues/179) would later make an absolute,
  ESLint-enforced rule.

Also here: the Net Worth **drill-down** page (`/dashboard/net-worth`) with
waterfall analysis and a drivers table; form fields (Date, Account, Type) that
persist on submit so a user can enter a run of related transactions
([#67](../../issues/67)); and two balance-history correctness fixes — past-dated
transactions and dashboard load now fill *all* missing gap dates via
`ensureTodayBalances()` rather than only today ([#95](../../issues/95),
[#68](../../issues/68)).

---

## v0.1.2 — Assets drill-down and inline transaction editing

**Date:** 2026-05-01 | **Migration:** none | **Issues:** [#102](../../issues/102), [#99](../../issues/99), [#105](../../issues/105), [#97](../../issues/97)

- **Assets drill-down** at `/dashboard/assets`, with per-type and per-account
  liquidity classification ([#102](../../issues/102)).
- **Inline transaction editing** — row edit and single-row delete directly on
  the Transactions table, each with an atomic balance-history rebuild
  ([#99](../../issues/99)) — plus a Related Account column
  ([#105](../../issues/105)).
- The Net Worth KPI and historical-trends chart were made obviously clickable
  with a hover affordance and a chevron ([#97](../../issues/97)), signposting the
  drill-downs that now sat behind them.

---

## v0.1.3 — Liabilities drill-down and dashboard standardization

**Date:** 2026-05-17 | **Migration:** none | **Issues:** [#112](../../issues/112), [#61](../../issues/61), [#106](../../issues/106), [#107](../../issues/107)

The third drill-down completed the set: **Liabilities** at
`/dashboard/liabilities`, with a KPI strip, allocation treemap, category
decomposition, debt waterfall, debt-service summary, and a three-level
performance table ([#112](../../issues/112)). The fifteen hard-coded
`transaction_category_id` values it pinned to identify debt activity would later
be recognized as a seed-data *defect* and replaced with a
[`reporting_role`](#v030--phase-2-auth-gated-lookup-table-protection) column in
v0.3.0.

Two pieces of layout discipline landed alongside it: every dashboard page was
standardized onto one `DashboardPageHeader` contract, and the Transactions
column-visibility state moved from `localStorage` to a server-read
`txn-visible-columns` cookie to eliminate the column flash on reload
([#106](../../issues/106)). The Date Range Picker gained saveable, persisted
"Quick Select" macros and a draft-and-commit Apply flow ([#61](../../issues/61)).

> **Tagging footnote.** This release was originally tagged `v.0.1.3` — a stray
> dot, and a lightweight tag. It was normalized to an annotated `v0.1.3` on the
> same commit under [#167](../../issues/167) in v0.1.5, which is when `vX.Y.Z`
> became the project's only legal tag shape.

---

## v0.1.4 — Release engineering

**Date:** 2026-07-05 | **Migration:** backward-compatible | **Issues:** [#121](../../issues/121), [#175](../../issues/175), [#174](../../issues/174), [#173](../../issues/173), [#172](../../issues/172), [#171](../../issues/171), [#170](../../issues/170), [#168](../../issues/168), [#165](../../issues/165), [#155](../../issues/155), [#176](../../issues/176), [#127](../../issues/127), [#123](../../issues/123), [#134](../../issues/134), [#150](../../issues/150), [#157](../../issues/157)

The project stopped being released by hand. This release built the **machinery to
version, tag, document, and ship itself** — the foundation every later phase
relies on.

- **A real migration system.** `app/drizzle/schema.ts` became the single source
  of truth, with a `0000_baseline` migration and a `migrate` Compose service
  replacing the hand-maintained `init-db/schema.sql` ([#121](../../issues/121));
  a follow-up stopped the baseline re-applying on databases that had already
  adopted the schema, unblocking new migrations on the real databases
  ([#157](../../issues/157)).
- **The release pipeline.** Pushing a `vX.Y.Z` annotated tag now runs a
  version/tag-consistency gate, builds a stamped Docker image, verifies
  `/api/health` reports the right version and SHA, and publishes a GitHub Release
  whose body is the matching `CHANGELOG.md` section ([#175](../../issues/175)).
  A release-notes generator drafts the changelog block from a commit range
  ([#170](../../issues/170)), and `CONTRIBUTING.md` codified the whole workflow
  ([#174](../../issues/174)).
- **The first CI gates.** A **changelog gate** asserts `package.json` matches the
  newest changelog release and that a pushed tag is well-formed
  ([#173](../../issues/173)); a **seed-reference gate** checks that the
  `SEED_REFERENCES` names in code match the seed SQL ([#155](../../issues/155)).
- **Version visibility.** A `BUILD_INFO` constant surfaces version, git SHA and
  build time to both a sidebar version badge ([#171](../../issues/171),
  [#165](../../issues/165)) and a new "What's New" page at `/settings/about` that
  parses `CHANGELOG.md` at request time ([#172](../../issues/172)).
- **Docs restructure.** Operational reference content moved out of the README
  into focused guides under `docs/`, leaving a slim entry-point README
  ([#168](../../issues/168)).

---

## v0.1.5 — Phase 0: the migration refactor closes out

**Date:** 2026-07-10 | **Migration:** backward-compatible | **Issues:** [#147](../../issues/147)

A small, targeted release that closes the `0.1.x` tech-debt line. Database
`CHECK` constraints now reject empty-string `transaction_description` and
`account_name` — closing the gap where `NOT NULL` still permitted the `''` that
the app's own `min(1)` validators reject — with the `0002` migration backfilling
any pre-existing empty rows to a sentinel before enforcing the constraint
([#147](../../issues/147)).

With the migration system from v0.1.4 now proven, **Phase 0** was complete and
the project turned to the pre-exposure work.

---

## v0.2.0 — Phase 1: pre-exposure gates

**Date:** 2026-08-09 | **Migration:** backward-compatible | **Issues:** 23 issues, including [#120](../../issues/120), [#130](../../issues/130), [#122](../../issues/122), [#129](../../issues/129), [#180](../../issues/180), [#131](../../issues/131), [#181](../../issues/181), [#182](../../issues/182), [#179](../../issues/179), [#187](../../issues/187), [#191](../../issues/191), [#239](../../issues/239), [#249](../../issues/249), [#250](../../issues/250), [#189](../../issues/189)

The pivotal release. Until now the app had no authentication and the database
answered to a single superuser; v0.2.0 is where Finance Stack became **safe to
run beyond localhost.** The Phase 1 milestone shipped whole rather than sliced —
all 23 issues went out together.

**Authentication and authorization ([#120](../../issues/120)).** Session-based
sign-in (Auth.js / NextAuth v5, Credentials provider, JWT sessions), a `/login`
page, a `users` table storing scrypt password hashes (migration `0003`), and a
first-user / password-reset CLI. Every application page and all 18 server actions
now reject unauthenticated requests, enforced in **three layers**: the Next 16
proxy redirects to `/login`, the `(app)` layout re-verifies the session
server-side, and `requireActionUser()` gates each action individually. Only the
landing page, `/login`, `/api/auth/*` and `/api/health` remain public.

**Postgres surface-area lockdown ([#130](../../issues/130)).** The Postgres
(`5433`) and Metabase (`3000`) host ports were rebound to `127.0.0.1`, and the
long-running services stopped connecting as the superuser. Each now authenticates
as its own **least-privilege role** — `finance_app` (DML on core tables,
`SELECT`-only on `users`, no DDL), `finance_importer` (append-only on
`transactions`), and a read-only BI role. Roles and grants are re-applied
idempotently on every `docker compose up`, revoking before granting so a
hand-widened privilege converges back, and a CI **role-privilege gate**
(`verify-db-roles.sh`) asserts the whole matrix against the catalog and then
connects as each role to prove permitted statements succeed and forbidden ones
are refused.

**Backups, observability, and an audit trail.**
- Scheduled `pg_dump` backups via a default-on `pg-backup` service, with
  one-command restore and a weekly `backup-smoke` CI workflow that dumps,
  restores, and asserts a row count to catch silent corruption
  ([#122](../../issues/122)).
- Structured JSON logging and server-side error capture funneled through one
  `reportError()` choke point, with **redaction** that cuts drizzle's
  `params:` preamble and allowlists driver fields so a failed insert never logs
  the row ([#129](../../issues/129)).
- Audit logging for financial mutations: an `audit_log` table written by a
  Postgres **trigger** (migration `0004`), not by application code — so it covers
  the importer's direct inserts and any operator at `psql` too. The trigger is
  `SECURITY DEFINER` and the app's `INSERT/UPDATE/DELETE` on `audit_log` is
  revoked, so the app *causes* audit rows but can neither forge nor delete one
  ([#180](../../issues/180)).

**Security hardening, top to bottom.**
- A dependency-and-image sweep took `npm audit --omit=dev` from 19 findings to
  zero (including a `next-auth` fail-open and a drizzle-orm identifier-injection
  fix), added Trivy image scanning and Dependabot, pinned all GitHub Actions to
  commit SHAs, and stripped the package manager out of the production image
  ([#131](../../issues/131)).
- A secret-management audit shipped `docs/secrets.md`, tightened the `.env`
  ignore rules to globs (a planted `.env.production` had been shippable *inside
  the image*), and added a gitleaks secret-scan workflow
  ([#181](../../issues/181)).
- An input-validation audit routed every ID through one `parseEntityId()` schema,
  moved every DB read inside the action `try` so the only way out is an
  `ActionState`, and **banned `sql.raw()`** via ESLint after finding a search
  param reaching it ([#179](../../issues/179)).
- Edge hardening added a CSP and the usual security headers, sign-in and mutation
  rate limiting, and a `caddy` TLS-termination service behind `--profile edge`
  ([#182](../../issues/182)).

**Three "the repo said one thing, the cluster did another" findings** were caught
and closed here, each with a gate so it can't recur: Metabase's connection to
`Finances` was actually the `postgres` superuser ([#249](../../issues/249)); the
redundant `finance_metabase` role was retired ([#250](../../issues/250)); and
`metabase_user` was a **superuser** the role-attribute gate had never checked —
now the gate sweeps *every* login role and a CI negative check proves the gate
can fail ([#239](../../issues/239)).

Rounding it out: `/api/health` was split into a pure liveness probe plus a
session-gated `/api/health/seed-data` ([#191](../../issues/191)); the seed file
now applies on **every** run, fixing a production drift that had opening balances
failing ([#187](../../issues/187)); the toolchain moved to Node 24 LTS and stayed
on the Metabase LTS line; and `.env` became the single source of truth for the
database passwords, with a `preflight-superuser.sh` that turns a bare
authentication failure into an actionable message ([#189](../../issues/189)).

---

## v0.3.0 — Phase 2: auth-gated lookup-table protection

**Date:** 2026-08-15 | **Migration:** backward-compatible | **Issues:** [#87](../../issues/87), [#109](../../issues/109), [#111](../../issues/111), [#178](../../issues/178)

Auth made *who* explicit; Phase 2 made **which data the application owns**
explicit. The lookup tables that every KPI is computed from — the balance-sheet
groupings and transaction classification — are not ordinary user rows, and a
wrong edit there is not one bad row but every view at once.

- **A seed-data taxonomy ([#178](../../issues/178)).** Every lookup row now sits
  on two declared axes — does it *ship with the application*, and does *code
  depend on that specific row* — with the cross-product written into
  `docs/database.md`. The cell holding rows the user owns that code nonetheless
  hard-depends on is recorded as a **defect, not a category.** The
  `transaction_categories` "Other" row that had made a fresh install report seed
  drift now ships in `shared-lookups.sql`.
- **Protected lookup rows ([#109](../../issues/109)).** Rows the application owns
  can no longer be renamed or deleted from `/settings/categories`. Protection is
  derived as a predicate over the constants that already declare these rows,
  rather than a duplicated `protected` column — everything the seed ships is
  locked by id, and the liability categories are locked by id *and* name so
  protection is self-limiting on an install that never had them.
- **A role model and an admin screen ([#87](../../issues/87)).** `users.role`
  became a two-value vocabulary with a `CHECK` constraint, a `requireAdminUser()`
  guard, an admin-only `/settings/admin` page for the two dangerous tables, and a
  `--role` flag on the user CLI. Crucially, **the role is read from the database
  on every guarded call, not from the JWT** — a 30-day token can't keep asserting
  `admin` after a demotion, and a promotion takes effect immediately. Regular
  users keep their own category and account-type CRUD, resolving a standing
  contradiction with the superseded [#81](../../issues/81).
- **Reporting roles ([#111](../../issues/111)).** The fifteen hard-coded liability
  category IDs from v0.1.3 were replaced with a nullable `reporting_role` column
  on `transaction_categories`, resolved at query time — so the Liabilities
  drill-down now grows with a user's actual loan portfolio instead of reporting
  zeros on a fresh install. The arithmetic is deliberately unchanged.

Every one of these is backed by an extension to `check:seed-references`, which
grew a seed-contract half, a parser gate, a reporting-role gate, and a
fixture-agreement gate over this release.

---

## v0.4.0 — Phase 2.5: deployment & upgrade (the 1.0 release candidate)

**Date:** 2026-08-22 | **Migration:** none | **Issues:** [#223](../../issues/223) (epic), [#224](../../issues/224), [#225](../../issues/225), [#226](../../issues/226), [#227](../../issues/227), [#228](../../issues/228), [#229](../../issues/229), [#277](../../issues/277), [#288](../../issues/288)

Until now the deploy root *was* the git checkout: `docker-compose.yml` built from
`./app`, so deploying meant cloning the repo onto the target and building there —
and the image that ran was not the image CI had verified. Phase 2.5 replaced that
with **a verified artifact and a safe upgrade**, which is why it is a 1.0 gate
rather than tooling polish.

- **Verified images, published in the right order ([#226](../../issues/226)).**
  A `vX.Y.Z` tag now publishes four images to GHCR — `finance-app`,
  `finance-migrate`, `finance-importer`, `finance-backup` — each at both `:X.Y.Z`
  and its full commit SHA. The ordering is the feature: **build → boot → verify →
  push.** The push steps carry no `if:` condition, so an image that fails its own
  smoke test never reaches the registry and no Release is created.
- **A deployment bundle ([#227](../../issues/227)).**
  `finance-stack-X.Y.Z.tar.gz` (plus a `.sha256`) attaches to every Release and
  unpacks to `/opt/finance-stack/`. A host needs only Docker and the Compose
  plugin — no source tree, no Node, nothing compiled on the server. A parity gate
  keeps the deploy compose file and the dev compose file from drifting.
- **A backup-gated, health-gated, self-rolling-back `deploy.sh`
  ([#228](../../issues/228)).** One idempotent command installs and upgrades. It
  takes a database dump **before** any migration and treats it as a gate —
  because drizzle generates no down migrations, that dump is the only route back
  across a schema change. It health-gates the result against `/api/health`, rolls
  the application back automatically on failure, and *tells you* when a schema
  change also needs a database restore. Its exit codes are a vocabulary (`0`
  deployed, `1` aborted, `2` rolled back, `3` rollback failed).
- **Self-sufficient first-run and docs.** Database creation folded into the
  `migrate` job so first-install and upgrade are one code path
  ([#225](../../issues/225)); the importer and backup services now run from built
  images rather than bind mounts ([#224](../../issues/224)); a deployment can
  create its own first user from the bundle ([#288](../../issues/288)); and a full
  operator runbook shipped in `docs/deployment.md`, closing the epic
  ([#229](../../issues/229)).
- **Migration-reversibility markers ([#277](../../issues/277)).** Every release
  section now carries a `**Migration:**` line, parsed and enforced by the
  changelog gate and surfaced on `/settings/about` and in the Release body — so an
  operator learns whether a rollback needs a dump restore before upgrading.

CI began Trivy-scanning all four images, and a `.trivyignore` staleness checker
was added to warn (never fail) when a suppression outlives the CVE it silenced.
**v0.4.0 is the 1.0 release candidate** — the artifact the stabilization work
would run in anger.

---

## v0.4.1 — The last two stabilization gates

**Date:** 2026-08-29 | **Migration:** none | **Issues:** [#141](../../issues/141), [#142](../../issues/142), [#303](../../issues/303)

The two testing gates that v1.0.0 required both closed here.

- **The core money path is tested end to end, in a browser, against the build
  that ships ([#141](../../issues/141)).** Every piece was already covered; the
  *wiring between the pieces* was not. One Playwright spec signs in, creates an
  account with an opening balance, posts a transaction, and asserts the dashboard
  Net Worth headline moved by **exactly** the amount posted. It is a **delta
  assertion** — the seed generates twelve months relative to `CURRENT_DATE`, so
  there is no fixed total to snapshot — which is what makes it a gate rather than
  a screenshot. It runs the production build in its own `e2e` CI job, and the
  gate was proven to fail (comment out the balance rebuild and the KPI stands
  still) before it was trusted. It also fixed an accessibility bug it tripped
  over — combobox and currency fields had no accessible label.
- **Coverage is a gate rather than a report ([#142](../../issues/142)).** Vitest
  now enforces a global floor plus per-area floors, run on every PR. The visible
  half is the thresholds; the half that took the work was the **denominator** —
  fixing three latent glob defects (an `exclude` that matched nothing, a
  `contains: true` include admitting `scripts/` and matching `*.ts` against
  `*.tsx`) and replacing it with an explicit allowlist of 51 files, every
  exclusion carrying its reason.

Also here: the image-scan gate went green again after a single OpenSSL advisory
(`CVE-2026-14456`, a QUIC-server DoS) turned all four images red — suppressed
because the vulnerable code path is unreachable in images that run an HTTP/1.1
origin, two psql clients and a file poller — and `.trivyignore` went *backwards*
for the first time, pruning eight entries upstream had fixed
([#303](../../issues/303)).

---

## v1.0.0 — Stabilization

**Date:** 2026-08-29 | **Migration:** none | **Issues:** [#294](../../issues/294), [#141](../../issues/141), [#142](../../issues/142)

Not a phase of new work — the conditions under which the 1.0 promise could
honestly be made.

- **The tree is identical to `v0.4.1` apart from the version stamp.** Upgrading
  `0.4.1 → 1.0.0` pulls four freshly built images carrying the same code and
  changes nothing else. That is deliberate: the release candidate is *the thing
  that was actually run*, not a new build assembled afterward and promoted on its
  predecessor's testing.
- **The three stabilization gates are closed, and the deployment path has now
  genuinely deployed ([#294](../../issues/294)).** The first publish landed all
  four images and the checksummed bundle; a host carrying only Docker installed
  from the published artifact following `docs/deployment.md` alone; the first user
  was created from the bundle and signed in; real data sat under it long enough
  for a scheduled backup cycle to complete; and a real `v0.4.0 → v0.4.1` upgrade
  put the backup gate and health gate in front of data that actually mattered.
- **`1.0.0` is a safety and stability commitment, not a feature-completeness
  claim** — *log in, don't lose your data, expose it safely.* Budgets,
  forecasting, search and receipts were never inside it; they land as ordinary
  `1.x` minors.
- **What 1.0 still does not cover is written down, not hidden behind the version
  number:** off-site and encrypted backup storage and WAL archiving remain a
  separate concern; exposure stops at the TLS termination `--profile edge`
  already ships; images are `linux/amd64` only, because verifying an image means
  running it and an arm64 publish needs its own verified build.

---

## Implementation Decisions

Themes that recur across the released series, distilled from the per-issue record.

### "1.0 means safe, not feature-complete"

The version number encodes a promise about behavior — authentication, data
durability, safe exposure — not a feature count. This is why the security work
drove the `0.2` → `1.0` line, why a real release candidate (v0.4.0) had to prove
itself on a real host before 1.0 could be tagged, and why 1.0.0 is byte-for-byte
the candidate rather than a fresh build.

### Defense-in-depth authentication

Requests are gated at three independent layers — the proxy, the app-shell layout,
and each server action via `requireActionUser()` — so no single missed check
opens a page. Authorization goes further: the admin role is read from the
database on every guarded call rather than trusted from the 30-day JWT, so a
demotion takes effect immediately instead of a month later.

### Least-privilege database roles, converged and asserted

Each service connects as its own role; exactly one login role in the cluster is a
superuser, the maintenance identity the one-shot jobs run as. Grants are
re-applied idempotently and revoke-before-grant, so a hand-widened privilege
converges back on the next `up`. The role-attribute gate sweeps **every** login
role rather than a hardcoded list — the fix for a superuser that had sat unnoticed
beside the scoped roles — and a CI negative check widens a role on purpose to
prove the gate can still fail.

### Audit logging the app cannot forge

The audit trail is written by a `SECURITY DEFINER` Postgres trigger, not by
application code, so it captures the importer's direct inserts and an operator at
`psql` alike — writers the app can't see. The app's own write access to
`audit_log` is revoked, so it causes audit rows but can neither forge one nor
delete one covering its tracks.

### Observability without shipping an SDK

Errors funnel through one `reportError()` choke point — the single place an
error-tracking backend would later be wired — precisely so that no SDK ships by
default into the blocking `npm audit` gate and the image scan. The substantive
work is **redaction**: drizzle wraps a driver error's message around every bound
value, so serialization cuts the message at the `params:` line and copies driver
fields through an allowlist, keeping the parameterized SQL but never the row.

### The seed-data taxonomy

Reference rows are classified on two axes — ships-with-the-app, and
code-depends-on-this-exact-row — and the dangerous cell (user-owned data that code
hard-depends on) is treated as a **defect to be designed out**, not a category to
be supported. Row protection is a predicate over the constants that already
declare the rows rather than a second `protected` column, because a duplicated
fact is exactly what drifts, and `check:seed-references` proves the code-side list
and the seed SQL hold the same rows in both directions.

### A deployment artifact you can trust: build → boot → verify → push

Images are published only *after* the full stack boots from them and
`/api/health` reports the expected version and SHA, and they are SHA-tagged so a
running container traces back to the exact health response that cleared it. The
bundle is the whole deployment; two compose files describing one stack are kept
honest by a parity gate rather than by memory.

### Backup-gated, health-gated, self-rolling-back upgrades

`deploy.sh` dumps the database *before* it migrates — the only route back across a
schema change, since drizzle emits no down migrations — health-gates the result,
and rolls the application back on failure while telling the operator plainly when
a `breaking` release *also* needs a database restore. Its exit codes are a
vocabulary meant to be branched on. Complementing it, every release declares a
`**Migration:**` marker so the rollback cost is known before the upgrade, not
during a failed one.

### CI gates as executable documentation — and "only act on a CI verdict"

A defect found once becomes a check that fails the next time: the changelog gate,
the seed-reference gates, the docs-index gate, the grant gate, coverage
thresholds, and the E2E money-path test all began as gaps. `.trivyignore` has its
own discipline — every entry needs a CVE, a rationale, and an expiry; a staleness
checker warns but never fails (a gate that goes red for tidiness is one people
stop reading); and suppressions are acted on only from a **CI** verdict, after a
local run once deleted live entries because the workstation's base image was
weeks staler than CI's.

### Coverage and E2E as gates, not reports

The money-path test asserts a *delta* — Net Worth moves by exactly the amount
posted — so it detects a broken wiring rather than merely re-photographing a
known total, and coverage enforces an explicit floor over a deliberately chosen
denominator rather than reporting a number nobody was obliged to read.

### Dependency discipline

Track LTS lines (Node 24, the Metabase `0.58` LTS) rather than the newest tag;
pin a major *out* when the toolchain genuinely can't host it (TypeScript 7,
ESLint 10) rather than carry a permanently-red Dependabot PR that would let a real
regression hide in the noise; and land the compatibility fix *ahead* of a breaking
bump (react-day-picker 10, recharts 3, `@tanstack/react-table` 9) so Dependabot
can rebase its own branch onto a tree that already compiles.

---

## Release-to-issue index

Primary issues per release, for navigation. See
[`CHANGELOG.md`](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md)
for the complete, per-bullet record and
[`docs/roadmap.md`](https://github.com/aellington89/finance-stack/blob/0088e93/docs/roadmap.md#per-issue-mapping)
for the full milestone-to-version mapping.

| Version | Primary issues |
|---|---|
| v0.1.0 | [#77](../../issues/77) |
| v0.1.1 | [#84](../../issues/84), [PR #88](../../pull/88), [#79](../../issues/79), [#67](../../issues/67), [#95](../../issues/95), [#68](../../issues/68) |
| v0.1.2 | [#102](../../issues/102), [#99](../../issues/99), [#105](../../issues/105), [#97](../../issues/97) |
| v0.1.3 | [#112](../../issues/112), [#61](../../issues/61), [#106](../../issues/106), [#107](../../issues/107), [#167](../../issues/167) |
| v0.1.4 | [#121](../../issues/121), [#175](../../issues/175), [#174](../../issues/174), [#173](../../issues/173), [#172](../../issues/172), [#171](../../issues/171), [#170](../../issues/170), [#168](../../issues/168), [#165](../../issues/165), [#155](../../issues/155), [#176](../../issues/176), [#127](../../issues/127), [#123](../../issues/123), [#134](../../issues/134), [#150](../../issues/150), [#157](../../issues/157) |
| v0.1.5 | [#147](../../issues/147) |
| v0.2.0 | [#120](../../issues/120), [#130](../../issues/130), [#122](../../issues/122), [#129](../../issues/129), [#180](../../issues/180), [#131](../../issues/131), [#181](../../issues/181), [#182](../../issues/182), [#179](../../issues/179), [#187](../../issues/187), [#191](../../issues/191), [#186](../../issues/186), [#189](../../issues/189), [#194](../../issues/194), [#210](../../issues/210), [#213](../../issues/213), [#215](../../issues/215), [#217](../../issues/217), [#219](../../issues/219), [#239](../../issues/239), [#249](../../issues/249), [#250](../../issues/250) |
| v0.3.0 | [#87](../../issues/87), [#109](../../issues/109), [#111](../../issues/111), [#178](../../issues/178) |
| v0.4.0 | [#223](../../issues/223), [#224](../../issues/224), [#225](../../issues/225), [#226](../../issues/226), [#227](../../issues/227), [#228](../../issues/228), [#229](../../issues/229), [#277](../../issues/277), [#288](../../issues/288) |
| v0.4.1 | [#141](../../issues/141), [#142](../../issues/142), [#303](../../issues/303) |
| v1.0.0 | [#294](../../issues/294), [#141](../../issues/141), [#142](../../issues/142) |

---

_This page covers v0.1.0 through v1.0.0. The 1.x series continues on
[Development History 1.x](https://github.com/aellington89/finance-stack/wiki/Development-History-1.x). For the pre-alpha infrastructure work and
the alpha application buildout, see
[Alpha Development History](https://github.com/aellington89/finance-stack/wiki/Alpha-Development-History)._