# Development History 1.x

This page continues the
[Development History](https://github.com/aellington89/finance-stack/wiki/Development-History)
past **v1.0.0**. It covers the 1.x series, from the first patch after the 1.0
commitment through the work on `master` that no release carries yet. It records
what shipped in each release, why, and the implementation decisions that
recurred.

The history is kept up to date as work lands. Each issue's commits add their
entry under [Unreleased](#unreleased--since-v120), and when a release is cut,
that section becomes the release's section. For the authoritative, per-issue
record see
[`CHANGELOG.md`](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md).
The design approved for each issue before it was built is on
[Plans](https://github.com/aellington89/finance-stack/wiki/Plans), and what is
planned next is in the repository's
[Projects](https://github.com/aellington89/finance-stack/projects).

---

## Table of Contents

- [Overview](#overview)
- [Release timeline at a glance](#release-timeline-at-a-glance)
- [How releases are cut after 1.0](#how-releases-are-cut-after-10)
- [v1.0.1 — Advisories against the tree as it stood](#v101--advisories-against-the-tree-as-it-stood)
- [v1.0.2 – v1.0.4 — Maintenance releases cut from a tag](#v102--v104--maintenance-releases-cut-from-a-tag)
- [v1.1.0 — The first minor after 1.0](#v110--the-first-minor-after-10)
- [v1.1.1 — Waterfalls that show the movement](#v111--waterfalls-that-show-the-movement)
- [v1.1.2 — Forms sized to their container](#v112--forms-sized-to-their-container)
- [v1.2.0 — Keyboard, colour, and the last browser prompt](#v120--keyboard-colour-and-the-last-browser-prompt)
- [Unreleased — since v1.2.0](#unreleased--since-v120)
- [Implementation Decisions](#implementation-decisions)
- [Release-to-issue index](#release-to-issue-index)

---

## Overview

v1.0.0 made a promise: *log in, don't lose your data, expose it safely.* The
1.x series is the work of keeping that promise while adding to the product, and
most of the releases below are shaped by the promise more than by the features
they carry.

- **Patches stay cheap to undo.** For an operator, the most useful property of a
  patch release is that rolling it back means re-pinning the previous image
  against an unchanged schema. When `master` held a migration, routine
  dependency bumps shipped from a branch cut from the previous tag instead
  (v1.0.2–v1.0.4), so they could reach a deployment without it.
- **The first minor rounded out what 1.0 had deferred.** v1.1.0 made the
  importer idempotent and stopped it hardcoding database ids. It added an
  error-tracking backend, made the CSP nonce-based and brought React components
  into the coverage gate.
- **UX debt gets paid in small releases.** The charts, forms, keyboard access
  and confirmation dialogs were fixed one theme at a time (v1.1.1, v1.1.2,
  v1.2.0), each with tests that pin the fix.
- **Deployment keeps maturing after it first worked.** Since v1.2.0, an upgrade
  installs the release's whole stack definition rather than only re-pinning its
  version, and optional services are declared rather than remembered.

---

## Release timeline at a glance

| Version | Date | Migration | Theme |
|---|---|---|---|
| **v1.0.1** | 2026-09-12 | none | Four HIGH advisories against already-resolved packages; `vitest` 5 |
| **v1.0.2** | 2026-09-12 | none | First maintenance release cut from a tag: React 19.3, Metabase 0.58.33.1 |
| **v1.0.3** | 2026-09-20 | none | Maintenance release: runtime dependency bumps for the app and importer |
| **v1.0.4** | 2026-09-23 | none | Maintenance release: `next` 16.3.5, Metabase 0.58.34 |
| **v1.1.0** | 2026-09-23 | backward-compatible | Importer idempotency and name-resolved lookups, error tracking, nonce CSP, component coverage, major-aware release tooling |
| **v1.1.1** | 2026-09-25 | none | Debt and Net Worth waterfalls zoom to the period's movement |
| **v1.1.2** | 2026-09-26 | none | Transaction and account forms stack at narrow widths |
| **v1.2.0** | 2026-10-07 | none | Keyboard-operable tables, icons beside colour, named charts; in-app confirmations; the audit allowlist |
| _Unreleased_ | — | none so far | Upgrades install the release's stack definition; optional services declared in `.env`; the roadmap retired for Projects |

---

## How releases are cut after 1.0

Up to v1.0.0 each phase shipped as one release. After it, **phases are themes
for grouping work, not release targets.** A release is cut when `[Unreleased]`
is worth deploying, and its number follows from what it contains: breaking
means a major, anything under `### Added` means a minor, and everything else is
a patch. v1.1.0 was the first release cut this way. It carried six Phase 3
issues while the rest of the phase stayed open.

Two changes in this series made the version number harder to get wrong:

- **The tooling learned what a major is ([#315](../../issues/315)).** The
  release-notes generator could suggest only a minor or a patch, an assumption
  left over from before 1.0. It now suggests a major when `[Unreleased]`
  carries a `breaking` migration marker, and `--bump=` covers a breaking change
  that ships no migration. The changelog gate refuses a breaking release that
  did not increment its major.
- **The generator stopped reading only labels.** It drafted v1.1.0 itself as a
  patch, because the features it could see were labelled `bug` or
  `infrastructure`. An entry under `### Added` now suggests a minor on its own.
  That signal is written by the PR that lands the feature, so it can't drift
  the way a label chosen when the issue was filed can.

---

## v1.0.1 — Advisories against the tree as it stood

**Date:** 2026-09-12 | **Migration:** none | **Issues:** — *(an advisory and dependency release)*

Four HIGH advisories were published against `browserslist`, `fast-uri`,
`js-yaml` and `sharp`, at versions the lockfile already resolved. No bump had
introduced them. That is why every open Dependabot PR went red at the same
moment, and why re-running a job could never clear it: this is the failure mode
the build-time audit gate exists to catch. `sharp` was the one that ships, and
it failed the **runtime** audit as well as the build-time one. Which of the two
gates goes red is the diagnosis: runtime red means the advisory has reached
users. All four fixes resolved inside ranges `app/package.json` already
declared, so the fix was a lockfile refresh with no manifest edit.

The dev tree also took its first post-1.0 major, `vitest` 4 → 5. A
devDependency's major does not make the release a major, because a
dependency's semver level is a statement about that dependency, not about the
release carrying it. `vitest` and `@vitest/coverage-v8` peer-depend on each
other exactly, so they moved in one commit, verified against a real Postgres.

---

## v1.0.2 – v1.0.4 — Maintenance releases cut from a tag

**Dates:** 2026-09-12, 2026-09-20, 2026-09-23 | **Migration:** none | **PRs:** [#335](../../pull/335), [#337](../../pull/337), [#338](../../pull/338), [#344](../../pull/344)

By this point `[Unreleased]` held the importer work from
[#124](../../issues/124), which adds a table and a migration. That makes the
release carrying it a minor, and makes rolling it back a dump restore. Routine
bumps should not have to wait for it, nor take on its rollback cost, so three
patch releases were cut from **branches off the previous tag** rather than from
`master`. Each holds only the bumps, and a rollback from any of them is an image
re-pin against an unchanged schema.

| Version | What it carried | What it deliberately left out |
|---|---|---|
| v1.0.2 | `react`/`react-dom` 19.3.0, Metabase v0.58.33.1 | — |
| v1.0.3 | `lucide-react`, `zod`, `psycopg2-binary` | `pytest` 9, whose requirements file arrives with #124 and so does not exist at the tag |
| v1.0.4 | `next` 16.3.5, Metabase v0.58.34, `dotenv` 18, the dev-dependency group | `node:25-alpine`: a non-LTS line, already end-of-life, whose image fails the scan |

The procedure now lives in
[`docs/releases.md`](https://github.com/aellington89/finance-stack/blob/master/docs/releases.md)
§ Maintenance releases, together with the trap found while cutting v1.0.2:
**retargeting a Dependabot PR at the release branch makes Dependabot rebase it
onto `patch`.** Merging it would then drag everything on `master` into the
release, migration included. It was caught only because a `git pull` printed
files that had no business on that branch. Cherry-picking takes the diff
without the ancestry. v1.0.4 also had to repair two bumps to land on its tag.
Dependabot's Metabase PR edited only the root compose file, which the parity
gate rejects. The dev-dependency PR had been generated against a manifest that
already held the withheld `jsdom`.

---

## v1.1.0 — The first minor after 1.0

**Date:** 2026-09-23 | **Migration:** backward-compatible | **Issues:** [#124](../../issues/124), [#232](../../issues/232), [#237](../../issues/237), [#273](../../issues/273), [#296](../../issues/296), [#315](../../issues/315)

- **The importer stopped re-importing what it had already imported, and one bad
  file stopped taking it down ([#124](../../issues/124)).**
  - **The fix:** every file is hashed and recorded in a new `import_log`
    table. A **partial unique index** on `sha256 WHERE status = 'imported'`
    makes a second successful import of the same bytes impossible, rather than
    relying on a check-then-act lookup.
  - **Failures:** a parser exception used to `sys.exit(1)` into a restart loop
    on the same file. It now records a `failed` row and moves on, so the
    quarantine is a database row, not a directory the non-root container would
    have to own. Connection failures are classified separately and back off,
    because dead-lettering every good file during a Postgres restart would be
    worse than the crash loop.
  - **Tests:** the first Python suite in the repository runs in CI, connected
    as `finance_importer` so that the append-only privilege is asserted rather
    than assumed.
- **The importer resolves rows by name instead of by hardcoded id
  ([#273](../../issues/273)).**
  - **The defect:** the paystub parser had pinned seventeen primary keys as
    literals, most of them categories the user can rename or delete. That is
    the seed-data taxonomy's defect cell again. The dangerous case was never a
    deleted row, which fails loudly on a foreign key. It was a **reused id**,
    which would have filed rows under whatever category then held it, with no
    error.
  - **Resolution:** a tracked `importer/lookups.py` now resolves names and
    refuses ambiguous ones. A parser can declare `REQUIRED_LOOKUPS`, and the
    dispatcher proves them against the live database before opening a
    document. That check has to run at runtime, because `importer/parsers/` is
    gitignored and invisible to any CI gate.
- **Errors have somewhere durable to go ([#232](../../issues/232)).**
  - **The sink:** setting `ERROR_DSN` sends each failure to any backend that
    speaks the Sentry ingest protocol. **No SDK ships**: `serializeError()`
    runs once and both sinks receive its redacted output, so the bound
    parameters that #129's redaction strips cannot reach the tracker by a
    second route.
  - **The backend:** a self-hosted GlitchTip runs behind `--profile errors`.
    It is one container with its queue on the existing Postgres, under a role
    that can reach nothing but its own database.
  - **What it doesn't do:** alerting is still email to the container log.
    The docs say so ([#340](../../issues/340)).
- **The CSP is nonce-based ([#237](../../issues/237)).**
  - **`script-src`:** it no longer allows inline script. `proxy.ts` mints a
    nonce per request and overwrites a nonce-free floor compiled into the
    routes manifest. The floor also omits `'unsafe-inline'`, so if the
    overwrite ever stopped, the app would fail visibly instead of quietly
    serving a weaker policy.
  - **`style-src`:** it keeps `'unsafe-inline'`, because `sonner` and Next's
    own 404 page inject styles that cannot carry a nonce.
  - **The chart stylesheet:** `chart.tsx` no longer injects a stylesheet,
    which closes a sink where database category names were written into a
    `<style>` body.
- **React components joined the coverage gate ([#296](../../issues/296)).**
  - **The change:** a `jsdom` vitest project mounts components and hooks. The
    denominator grew 62% (1,649 → 2,677 statements) while the figure held,
    88.3% → 86.1%.
  - **Before excluding the chart wrappers, their logic was moved out**, so the
    exclusion hid no untested code. The exclusion itself rests on a
    measurement: under jsdom, recharts mounts but draws nothing.
  - **Duplicates removed:** thirty-three definitions of four formatting
    functions became one each.

---

## v1.1.1 — Waterfalls that show the movement

**Date:** 2026-09-25 | **Migration:** none | **Issues:** [#251](../../issues/251)

The Debt and Net Worth waterfalls drew Start and End as bars rising from $0, so
the axis had to span the whole balance. The bars in between, which are the
reason to draw a waterfall, came out one or two percent tall. The axis now
zooms to the bridge and clips Start and End at the plot's edge. It does so only
when that at least doubles the scale of the bars, measured on the axis as
drawn, and the zoomed range covers every level the running balance passes
through, not just the two ends. Only the axis changed, so
`start + payments + interest + other = end` still reconciles. The logic lives in
a unit-tested `waterfall-axis.ts`, and each chart gained three `YAxis` props.

---

## v1.1.2 — Forms sized to their container

**Date:** 2026-09-26 | **Migration:** none | **Issues:** [#145](../../issues/145), [#321](../../issues/321)

**The problem:** the transaction and account forms put two fields side by side
at every width. On a phone, each field got about 140px and the date ran across
the Amount field.

**The fix:** paired fields now go two-up only once the *form* is 28rem wide,
the narrowest width at which the longest date the picker shows still fits.
Below that they stack. It is a **container query**, not the viewport breakpoint
the issue proposed. From `lg` up, the Transactions page docks the form in a
380px column, and a viewport breakpoint cannot see that column. `md:` would
have kept the docked form two-up and overflowing.

**Also:** the account forms now fill their card. A fixed maximum width had left
an empty strip beside them.

---

## v1.2.0 — Keyboard, colour, and the last browser prompt

**Date:** 2026-10-07 | **Migration:** none | **Issues:** [#144](../../issues/144), [#148](../../issues/148) | **PRs:** [#352](../../pull/352), [#353](../../pull/353), [#360](../../pull/360)

- **Accessibility ([#144](../../issues/144)).**
  - **Keyboard:** the five expandable dashboard tables used to open only on a
    mouse click. Each expandable row now has a real button that Tab reaches,
    that Enter and Space toggle, and that announces whether it is expanded.
  - **Colour:** every green or red *change* now carries a trend icon too.
    Balances do not. A balance's sign is what it is, not which way it moved,
    so a down arrow on a credit-card balance would mislead.
  - **Charts:** every chart's SVG is named after its card and described in one
    sentence. This was the first test to render the recharts wrappers, with
    `ResponsiveContainer` fixed at a real size.
- **The last browser prompt is gone ([#148](../../issues/148)).**
  - **The dialog:** switching the inline edit to another row used to raise
    the browser's own confirm box. It now opens an in-app dialog.
  - **Cancel first:** every delete dialog now puts **Cancel** first. That also
    changed what each dialog focuses when it opens. Before, pressing Enter
    straight after opening a Settings or account delete dialog deleted the
    record. Every delete dialog now opens on Cancel.
  - **The guard:** a `no-alert` lint rule keeps browser prompts from coming
    back.
- **Supply-chain gates grew the escape hatches they had been missing
  ([#352](../../pull/352)).**
  - **The audit allowlist:** `npm audit` met an advisory with no fix at all,
    in `braces`. The answer was a per-advisory allowlist, keyed on the
    advisory rather than the package, so the seven packages reported only
    collaterally stay covered by the gate. It fails closed on a report it
    cannot read, and an entry reaches the runtime gate only with an explicit
    marker.
  - **The importer image:** it stopped shipping pip. That fixed a urllib3
    finding at its source rather than suppressing it, and cleared two other
    suppressions with it.

One consequence was left for the next release: upgraded hosts did not pick up
this release's Metabase bump. `deploy.sh` re-pinned only `APP_VERSION`, which
became [#347](../../issues/347).

---

## Unreleased — since v1.2.0

**Migration:** none so far | **Issues:** [#143](../../issues/143), [#185](../../issues/185), [#193](../../issues/193), [#347](../../issues/347), [#396](../../issues/396)

*Each issue's commits add their entry here. When the next release is cut, this
section becomes its section.*

- **An upgrade installs the release's stack definition, not just its version
  ([#347](../../issues/347)).**
  - **The bundle:** `deploy.sh` now fetches the release bundle, checks it
    against its `.sha256`, and installs its files at the moment it pins
    `APP_VERSION`. A failed upgrade restores them along with `.env`.
  - **Edited config is treated the way dpkg treats it:** an edited
    `compose.yml` that the release also changes stops the upgrade with
    instructions. An edited Caddyfile is kept, with the release's copy written
    beside it. Local changes belong in `compose.override.yml`.
  - **Self-update:** the script updates itself, forward-only. A host on an
    older `deploy.sh` needs a one-time bootstrap.
- **Optional services are declared, not remembered ([#185](../../issues/185)).**
  - **The bug:** a Caddy, Metabase or GlitchTip started by hand was removed
    by the systemd unit's stop and never restarted by its start. On a
    deployment host, that took away the only way in besides SSH.
  - **The fix:** listing profiles in `COMPOSE_PROFILES` in `.env` makes every
    `docker compose` command include them.
  - **The audit:** a new Services and profiles section records which services
    start by default and why. It also records that imports reach balances
    only after a rebuild, which [#394](../../issues/394) tracks.
- **Hydration patterns rewritten rather than suppressed
  ([#193](../../issues/193)).** `eslint-plugin-react-hooks` is no longer
  pinned. `useIsMobile` reads the viewport through `useSyncExternalStore`, and
  the date-range picker's saved macros come from a lazy initializer behind a
  hydration flag. Removing the pin alone would have moved nothing, since the
  old version still satisfied the range. The lockfile had to be lifted
  explicitly.
- **Asset Performance's % Change keeps its sign ([#143](../../issues/143)).**
  - **The fix:** an account that went from -$100 to +$50 read -150% in red.
    It now reads +150% in green, and an account with no starting balance
    shows a dash, matching the Liabilities rule.
  - **The issue's premise:** it asked for a `useMemo` around a hierarchy
    build that the table never performed. The real builds moved into pure,
    unit-tested functions instead.
- **Planning moves out of the repository ([#396](../../issues/396)).**
  `docs/roadmap.md` is retired: the roadmaps are GitHub Projects, and the
  design approved for each issue is published on
  [Plans](https://github.com/aellington89/finance-stack/wiki/Plans). This page
  began here, and the history is now written as work lands rather than after a
  release.
- **Security.** `next` 16.4.3 fixes a HIGH advisory that did apply to deployed
  instances. Crafted requests to a Server Action could tie up the CPU, and
  `authenticate` can be called before signing in.

---

## Implementation Decisions

Themes that recur across the 1.x series.

### A patch should roll back as an image re-pin

The `**Migration:**` marker tells an operator what a rollback costs, and a patch
release should cost the least: re-pin the previous image against an unchanged
schema. When `master` holds a migration, a patch is cut from the previous tag
rather than waiting for the minor, and a bump that does not fit the tag is left
out and said so in the changelog, not forced in.

### Resolve by meaning, and refuse ambiguity

An id that code pins to user data is a silent wrong answer waiting for the row
to be reused. Resolving by name fixes that only if names are checked too:
`resolve()` refuses a name two rows share rather than letting the last one
read win. Where a dependency cannot be seen by CI, the check runs at runtime,
before any document is opened.

### Redaction is the reason there is no SDK

An error-tracking SDK receives the raw error, which carries every bound value
of the failing statement. Taming it with a hook would mean a second copy of the
redaction rules, free to drift from the first. Instead, both sinks receive the
output of one `serializeError()`, so the leak is unreachable rather than
guarded against.

### Fail closed, visibly

The CSP floor omits `'unsafe-inline'` so that a broken overwrite shows up as an
app that does not hydrate, not as a weaker policy that still looks right to
`curl -I`. The audit allowlist treats a report it cannot parse as a failure,
not as zero findings. In both cases a silent pass is the worst outcome, so the
design makes failure loud.

### An honest denominator

A coverage figure is only as meaningful as what it divides by. The chart
wrappers were emptied of logic before they were excluded, and the exclusion
rests on a measurement (recharts draws nothing under jsdom), not on its
reputation. A smaller number over a truer set beats a larger one that asks the
components nothing.

### Fix the cause before suppressing the finding

The importer stopped shipping pip instead of suppressing the urllib3 it vendors,
and lockfile refreshes cleared most advisories before any entry was written.
When nothing else works, a suppression covers one advisory, not one package,
so the next real finding against the same package still turns the gate red.

### Size to the container, not the screen

A component that can be docked into a narrow column cannot know its width from
the viewport. Container queries let the form decide from its own width, which
is what fixed both the phone layout and the docked desktop form.

### The deployed stack is the release's stack

An upgrade that changes only the version leaves a host running a stack
definition from whichever release it was first installed with, and nothing
notices. Since #347 the bundle is the unit of upgrade. It is verified before
any file is touched, snapshotted for rollback, and installed with operator
edits treated as the operator's.

---

## Release-to-issue index

Primary issues and PRs per release, for navigation. See
[`CHANGELOG.md`](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md)
for the complete record.

| Version | Primary issues and PRs |
|---|---|
| v1.0.1 | — *(advisories and routine bumps)* |
| v1.0.2 | — *(routine bumps, cut from `v1.0.1`)* |
| v1.0.3 | — *(routine bumps, cut from `v1.0.2`)* |
| v1.0.4 | [PR #335](../../pull/335), [PR #337](../../pull/337), [PR #338](../../pull/338), [PR #344](../../pull/344) |
| v1.1.0 | [#124](../../issues/124), [#232](../../issues/232), [#237](../../issues/237), [#273](../../issues/273), [#296](../../issues/296), [#315](../../issues/315) |
| v1.1.1 | [#251](../../issues/251) |
| v1.1.2 | [#145](../../issues/145), [#321](../../issues/321) |
| v1.2.0 | [#144](../../issues/144), [#148](../../issues/148), [PR #352](../../pull/352), [PR #353](../../pull/353), [PR #360](../../pull/360) |
| _Unreleased_ | [#143](../../issues/143), [#185](../../issues/185), [#193](../../issues/193), [#347](../../issues/347), [#396](../../issues/396), [PR #382](../../pull/382) |

---

_This page covers the 1.x series. For v0.1.0 through v1.0.0, see
[Development History](https://github.com/aellington89/finance-stack/wiki/Development-History);
for the alpha buildout, see
[Alpha Development History](https://github.com/aellington89/finance-stack/wiki/Alpha-Development-History)._
