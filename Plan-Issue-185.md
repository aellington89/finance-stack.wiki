<!-- plan-meta: {"issue": 185, "title": "Audit the compose services and how optional ones are switched on", "approved": "2026-11-05", "base": null, "source": "185.md"} -->
> **Plan for [#185](https://github.com/aellington89/finance-stack/issues/185)**, approved 2026-11-05. A plan is the design as it was approved, before implementation: what shipped is in the code, the PR and [CHANGELOG.md](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md), and `file:line` references point at the tree as it was then. All plans: [Plans](https://github.com/aellington89/finance-stack/wiki/Plans). Published retroactively on 2026-11-07, so no base commit is recorded.

# Plan — Issue #185: audit the compose services and how optional ones are switched on

## Context

#185 was filed on 2026-07-11, while #122 (pg-backup) was being planned and the stack had seven services. It asks four things:

1. Inventory every service and whether it starts by default.
2. Decide the right default set for production and for local dev, for example whether `importer` should be opt-in, and whether `init-script` still earns its place next to `migrate`'s seed step.
3. Write the rationale down so future services get gated consistently.
4. Consider a `dev`/`prod` profile split.

Since then the stack has grown to nine services (`glitchtip` in #232, `caddy` in #182), and production has gained its own `deploy/compose.yml`, which a parity gate keeps identical to the dev file, plus `deploy.sh` and a systemd unit. The audit's answer:

- **Every service still earns its place, and the default/profile split is right.**
- **The real gap is how optional services get switched on.** Nothing declares which ones a host runs; they run because someone once started them by hand. That leaves the supported remote-access path (`caddy`) at the mercy of a stop/start cycle.
- **`init-script` is not redundant, and its job is undocumented.** It is the only thing that rebuilds `Finances` balance history, and every import needs it.

**Summary:**
- Record the inventory and a gating rule in the docs.
- Make optional services declarative through `COMPOSE_PROFILES` in `.env`, with no compose-file changes.
- Derive the two hardcoded profile lists so a new profile can't escape CI.
- Fix the drifted service docs.
- Turn two adjacent problems into follow-up issues.

**Size: M.** It is mostly docs, plus one config key, a warning in `deploy.sh` and two small script changes, each with a CI assertion.

## Scope

**In scope**
- The service inventory and the gating rule, in the docs.
- `COMPOSE_PROFILES` as the way to select optional services, in both `.env.example` templates.
- A warning in `deploy.sh` when a hand-started optional service isn't declared.
- Deriving the profile lists in the parity gate and the deploy-smoke teardown.
- Fixing the service and profile docs that have drifted.
- Closing #222.

**Out of scope, filed as follow-ups**
- **(A) Imported transactions never reach `account_balance_history`.** The fix is an automatic rebuild after an import, which is a design question about the importer role's grants.
- **(B) `migrate` creates and seeds the mock-data `Finances_Test` on every deployment host.** That one has knock-on effects in `verify-db-roles.sh`, the grants loop and the release smoke.

**Non-goals**
- No change to which services start by default.
- No `dev`/`prod` profiles.
- No compose-file service changes, so the parity gate is untouched apart from its profile list.

## Current state (verified)

**Inventory** (`docker compose config --services` → `postgres migrate pg-backup finance-app importer`; `config --profiles` → `bi edge errors init`):

| Service | Gate | Lifecycle | Still needed? | Where |
|---|---|---|---|---|
| `postgres` | default | long-running | Yes | `docker-compose.yml:28` |
| `migrate` | default | one-shot. `finance-app`, `importer`, `pg-backup` and `glitchtip` wait on it with `service_completed_successfully` | Yes. It creates the databases, roles, migrations and seeds | `:77` |
| `finance-app` | default | long-running | Yes | `:199` |
| `importer` | default | long-running, polls every 60s | Yes. Recommend it stays default (see design) | `:271` |
| `pg-backup` | default | long-running | Yes, for data safety | `:312` |
| `init-script` | `init` | one-shot, `run --rm` | **Yes**. It is the only full `Finances` balance rebuild (see below) | `:158` |
| `metabase` | `bi` | long-running | Optional | `:385` |
| `glitchtip` | `errors` | long-running | Optional | `:447` |
| `caddy` | `edge` | long-running | Optional, but it is the supported remote path on a deployment host (`deploy/compose.yml:518-526`) | `:520` |

`deploy/compose.yml` mirrors this exactly. The parity gate allows only pulled images and the loopback `finance-app` port to differ, and it compares profiles too (`scripts/check-deploy-parity.sh:1-30`, `deploy/compose.yml:16-29`).

**F1. Optional services are selected by hand, never by configuration.**
- `COMPOSE_PROFILES` appears nowhere in the repo.
- The systemd unit runs a profile-less `docker compose up -d` and `docker compose down` (`deploy/finance-stack.service`, `ExecStart`/`ExecStop`).
- `deploy.sh`'s apply step is a profile-less `up -d --remove-orphans` (`deploy/deploy.sh:1179`). It makes up for that afterwards by re-applying any profile service that is already *running* (`converge_optional_profiles`, `:867-895`).
- Reboots are covered by `restart: unless-stopped`.
- **Not covered: `systemctl stop finance-stack` followed by `start`.** Depending on how Compose's `down` treats services of an inactive profile (unverified, step 1), either stop leaves `caddy` running or start doesn't bring it back. On a deployment host the second case loses the only remote way in.
- The docs teach the hand-started form everywhere: `deploy/README.md:159`, `:390`, `docs/deployment.md:474`, `:566`, `docs/observability.md:306`, `README.md:76`.

**F2. `init-script` is load-bearing, and nothing documents when it's needed.**
- `migrate` rebuilds balance history for `Finances_Test` only (`app/scripts/migrate-and-seed.sh:239-249`).
- `init-script` runs the same SQL against `Finances`. `scripts/update-account-balance-history.sql` and `init-db/seeds/rebuild-balance-history.sql` differ only in comments and whitespace, and the rebuild is a single idempotent upsert.
- **The importer cannot write balance history:** `finance_importer` has `INSERT` on `transactions` and `import_log` only (`init-db/roles/02-grants.sql:122-126`), and `poll.py` never rebuilds.
- The app rebuilds only the accounts its own writes touch (`app/lib/actions/transaction.ts:62`, `:161`, `:239`). The dashboard layout only fills forward to today (`ensureTodayBalances`, `app/lib/queries/rebuild-balance.ts`).
- Net worth, `v_account_balances_current` (`app/drizzle/migrations/0000_baseline.sql:66`) and every drilldown read `account_balance_history`.
- **So imported transactions don't appear in any balance until someone runs `init-script`.** `docs/database.md:31-37` says it "does not run automatically" but not when it's needed, and `docs/importer.md` doesn't mention it.
- The name "init-script" describes neither what it does nor when to run it.

**F3. The old reason to gate `importer` is gone.**
- The idle-in-transaction hold that used to block DDL on the lookup tables is fixed: `connect()` rolls back after loading lookups, and `poll_once` rolls back before sleeping (`importer/poll.py:513-515`, `:598-600`).
- Idle cost is one directory scan every 60s, under a 512M cap. With no parsers it logs a warning per unmatched import type and otherwise does nothing.

**F4. No service is dev-only or prod-only.** The real environment differences are:
- the `finance-app` binding, already handled by the two-file split;
- `Finances_Test`, which every host provisions (`migrate-and-seed.sh:239-249`). That is migrate behavior, not a service, and it is follow-up (B).

**F5. Two hardcoded profile lists:** `scripts/check-deploy-parity.sh:70` and `.github/workflows/deploy-smoke.yml:657`. A fifth profile would be rendered by neither, so the parity gate would silently stop comparing its services.

**F6. The docs have drifted.**
- `README.md:7-13`: the stack table omits `migrate`, `pg-backup` and `glitchtip`.
- `README.md:63-67`: the startup list omits `pg-backup`.
- `deploy/README.md:385-391`: "Optional services" says "Neither starts by default" and lists only `bi` and `init`.
- No document states a gating rule.

**F7. #222 is already resolved.** `docker-compose.yml:1-7` names all nine services and marks the four that are profile-gated.

## Proposed design

**D1. The gating rule** (documented, and applied to all nine services):
- **Default-on** only if the core app or data safety needs it, *and* it starts with no extra configuration. That covers `postgres`, `migrate`, `finance-app`, `importer` and `pg-backup`.
- **Everything else goes behind a profile named after the capability it adds** (`bi`, `errors`, `edge`), never after an environment.
- **One-shot maintenance jobs also go behind a profile** and run with `run --rm` (`init`).
- A service that needs a credential to start must provision through `migrate`'s skip-when-empty pattern (`migrate-and-seed.sh`, the Metabase and GlitchTip blocks).

**D2. Optional services become declarative, through `COMPOSE_PROFILES` in `.env`.**
- Compose reads it from the project's `.env`, so `up`, `down`, `ps`, the systemd unit and `deploy.sh` all honour it with no code change and no compose-file change. Verified in step 1.
- Both templates get the same commented key, `# COMPOSE_PROFILES=` (e.g. `bi,edge`), with its meaning documented. The parity gate compares names, not values (`check-deploy-parity.sh:147-166`), and renders with `--env-file /dev/null`, so it is unaffected.
- `converge_optional_profiles` keeps working: for declared profiles the services are already part of the main `up -d`, and anything still hand-started is re-applied as before.
- New, and warn-only: when it finds a running profile service whose profile isn't declared, it logs `caddy is running but "edge" is not in COMPOSE_PROFILES — add it to .env so a restart keeps it`.
- `deploy.sh` still never edits `.env` (`deploy.sh:63`).
- Leave `init` out of `COMPOSE_PROFILES`. It would rerun the full rebuild on every `up`. That's harmless, being one atomic upsert, but pointless; documented.
- **Rejected:**
  - *`dev`/`prod` profiles.* The two-file split already carries the environment difference, and a profile that means "environment" would blur "profile = optional capability".
  - *`compose.override.yml` with `profiles: !reset []`.* It works, but it's per-service YAML where one key will do. Documented as the per-service escape hatch.
  - *Making `caddy` default-on.* It needs `PUBLIC_HOSTNAME` and ports 80/443, so it would fail on every fresh install.

**D3. Keep `init-script`, and document it as the step that makes imports show up in balances.** Follow-up (A) is the real fix, an automatic rebuild after an import, after which `init-script` becomes a repair tool. Renaming it is open question 1.

**D4. `importer` stays default-on.** The F3 cost is negligible. Making it opt-in would *silently stop imports* on every upgraded host whose `.env` doesn't declare the new profile, which is the very failure D2 exists to prevent.

**D5. Derive the profile lists** from `docker compose config --profiles` in the two hardcoded places (F5).

**Compatibility:** no service, image, port or volume changes. `COMPOSE_PROFILES` is unset by default, so behavior is identical until an operator sets it. On upgrade, `deploy.sh`'s `.env.example` diff (#347) reports the key as new, and the warning tells anyone running `caddy` or `metabase` by hand what to add.

## Implementation steps

1. **Verify the Compose behavior the design rests on.** No commit. Use a throwaway two-service busybox project in the scratchpad under its own `-p` name. Never touch the real `finance-stack` project or its volumes.
   - (a) Does a plain `down` remove a running service of an inactive profile?
   - (b) Does `COMPOSE_PROFILES` in the project `.env` apply to `up`, `down`, `ps` and `config --services`?

   Answer (a) decides whether the changelog entry is *Fixed* (stop/start loses `caddy`) or *Changed*. If (b) fails, stop and re-plan.
2. **Derive the profile lists.**
   - `scripts/check-deploy-parity.sh:63-71`: build `--profile` arguments from `config --profiles` of each file, and fail if the two files' profile sets differ.
   - `deploy-smoke.yml:657`: use `COMPOSE_PROFILES='*'` if step 1 shows Compose accepts it, otherwise derive the list the same way.
   - Independent of step 3.
3. **Make optional services declarative.**
   - Add `# COMPOSE_PROFILES=` with its explanation to `.env.example` and `deploy/.env.example`.
   - In `deploy/deploy.sh` `converge_optional_profiles`, add the warn-only "running but undeclared" hint.
   - In `deploy-smoke.yml`, set `COMPOSE_PROFILES=edge` in the host `.env` and assert that `deploy.sh` starts `caddy` with no `--profile`, that a `down`/`up -d` cycle brings it back, and that the existing hand-started `caddy` case now logs the hint.
   - Depends on step 1.
4. **Docs.** Depends on step 3 for the `COMPOSE_PROFILES` wording.
   - **`docs/deployment.md`**: a new "Services and profiles" section with the inventory table, the D1 rule and an adding-a-service checklist. The checklist covers: both compose files, the profile naming rule, `BACKUP_DBS` if the service owns a database, `migrate` provisioning, the compose header, the README tables, and the fact that the gates now pick a new profile up automatically. Also update the TLS walkthrough (`:566`) and the Metabase section (`:474`).
   - **`CONTRIBUTING.md`**: a pointer to that section from the parity-gate section.
   - **`README.md`**: the stack table and startup list (F6), "Start Metabase", and "Stopping the Stack".
   - **`deploy/README.md`**: "Optional services" (all four, declared through `.env`), "Reaching the app" (`COMPOSE_PROFILES=edge`), and the systemd note.
   - **`docs/observability.md:306`**: start GlitchTip the same way.
   - **`docs/database.md:31-37`** and **`docs/importer.md`**: say that imports need an `init-script` run before they show in balances.
5. **Changelog, issues.**
   - A `CHANGELOG.md` entry, under *Fixed* or *Changed* according to step 1.
   - On your OK: close #222 with a pointer to the current header, and open follow-ups (A) and (B).

One PR from `test` to `master`: step 2, step 3, and steps 4–5 as three commits.

## Risks and mitigations

- **`COMPOSE_PROFILES` behaves differently on an operator's older Compose than step 1 shows locally (v5.6.1).** `deploy/README.md:345` already requires Compose 2.24.4 or later for `!override`. Step 1 should confirm the variable works at that floor too, or the docs should state the floor it needs. I haven't verified which Compose release first read it from `.env`.
- **Someone puts `init` in `COMPOSE_PROFILES`.** The rebuild then reruns on every `up`. It's one idempotent upsert, so it is safe; the docs say to leave it out.
- **`edge` is declared without `PUBLIC_HOSTNAME`.** Caddy refuses to start, and the failure stays inside its own container (`docker-compose.yml:530-535`). The docs give the order: hostname first.
- **Data safety.** No volume, service or role changes, and `deploy.sh`'s backup gate is untouched. Step 1 runs only in a throwaway project. Never run `down -v` against the real one.
- **Rollback.** Unset `COMPOSE_PROFILES` and you get exactly today's behavior. Each commit reverts on its own.

## Testing strategy

- **Parity gate:** run `./scripts/check-deploy-parity.sh` locally. A temporary fifth profile added to only one file must fail it; added to both, it must pass. That proves the derived list compares it.
- **deploy-smoke (CI, on the PR):** the new `COMPOSE_PROFILES=edge` path, the restart cycle, the hint on the hand-started path, and the existing optional-service convergence unchanged.
- **shellcheck** (`backup-smoke.yml`) covers the `deploy.sh` change.
- **Dev stack, manual and with your OK first, because it restarts your running stack:** set `COMPOSE_PROFILES=bi` in the root `.env`, then check that `docker compose up -d` starts `metabase` and that `docker compose ps` lists it.
- **Regression:** release smoke (`release.yml:189`) sets no `COMPOSE_PROFILES`, so its default set is unchanged.

| Criterion | Verified by |
|---|---|
| Inventory of every service and its default/profile status | The "Services and profiles" table, checked against `config --services` and `config --profiles` |
| Prod vs dev default set decided | D1–D4 recorded in that section, with rationale |
| Rationale documented so future services are gated consistently | The D1 rule plus the checklist, and the derived profile lists (parity test above) |
| `dev`/`prod` split considered | Rejected in the docs with its reason; per-environment `.env` values instead |
| *(proposed)* A declared optional service survives `deploy.sh` and stop/start | deploy-smoke assertion |
| *(proposed)* The import → `init-script` dependency is documented | `docs/importer.md` and `docs/database.md` diff |

## Documentation and handoff

**Developer-facing**
- `docs/deployment.md` (the new section), `CONTRIBUTING.md` (the pointer), `README.md`, a comment on the parity script's derived list, and `CHANGELOG.md`.

**End-user training**
- The operator guides are `deploy/README.md`, which ships in the bundle, and `docs/deployment.md`. Both currently teach the hand-started `--profile X up -d` form, and that form becomes "works until a restart". Update every such instruction listed in F1.
- No existing material explains when to run `init-script`. Add the importer note.
- Release notes should tell anyone running `caddy` or `metabase` to add `COMPOSE_PROFILES` to `.env`. The `deploy.sh` hint repeats this on the host.

**Maintainer handoff**
- Adding a service means following the checklist. The gates now pick a new profile up by themselves.
- Correct the stale `importer-holds-idle-transaction` memory after this, since F3 shows it is fixed.

## Open questions

1. **Rename `init-script` to something like `rebuild-balances`?**
   - Why it matters: the name says neither what it does nor when to run it. Renaming touches both compose files, about six docs and existing habit. It is a one-shot `run --rm`, so there's no long-lived container to orphan.
   - Recommendation: yes, with `init-script` named in the changelog as the old name.
   - Non-blocking. It can be a fourth commit or its own issue.
2. **Should `importer` move behind a profile?**
   - Why it matters: the issue asks this directly.
   - Recommendation: no (D4). Revisit only if parsers ever ship in the bundle.
   - Non-blocking.
3. **Should `deploy.sh` set `COMPOSE_PROFILES` from what's running, instead of only warning?**
   - Why it matters: it would close the gap on upgrade with no operator action, but it breaks `deploy.sh`'s rule that it never edits `.env` beyond `APP_VERSION` (#347).
   - Recommendation: warn only.
   - Non-blocking.
4. **Open follow-ups (A) and (B) now, or after this lands?**
   - Recommendation: (A) now. It is a real correctness gap, independent of this work, for anyone using the importer. (B) can wait.
   - Non-blocking.
