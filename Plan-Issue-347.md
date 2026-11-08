<!-- plan-meta: {"issue": 347, "title": "deploy.sh refreshes the stack definition on upgrade", "approved": "2026-10-08", "base": null, "source": "347.md"} -->
> **Plan for [#347](https://github.com/aellington89/finance-stack/issues/347)**, approved 2026-10-08. A plan is the design as it was approved, before implementation: what shipped is in the code, the PR and [CHANGELOG.md](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md), and `file:line` references point at the tree as it was then. All plans: [Plans](https://github.com/aellington89/finance-stack/wiki/Plans). Published retroactively on 2026-11-07, so no base commit is recorded.

# #347 — deploy.sh refreshes the stack definition on upgrade

## Context

**Problem.** `./deploy.sh X.Y.Z` changes nothing on a host except the `APP_VERSION` pin (`pin_version`, `deploy/deploy.sh:154-173`).
- `compose.yml`, `.env.example`, `caddy/Caddyfile`, `README.md` and `deploy.sh` stay at whichever bundle was installed first.
- The health gate checks only `build.version`, so the drift is invisible.
- Rollback (`:419-426`) also re-pins `APP_VERSION` only.

**Evidence.**
- Since v0.4.0, `compose.yml` changed in 6 of 10 releases and `.env.example` in 1. `deploy.sh`, `README.md`, `finance-stack.service` and the `Caddyfile` changed in none.
- The live host is current only because the 1.2.0 files were copied over by hand.
- `compose.yml.bak` there is v0.4.1/v1.0.0's compose.

**Findings that shape the fix:**
1. **`BACKUP_DBS` drift lives in `.env`.** The template has `BACKUP_DBS` as an active line (`deploy/.env.example:208`), so every `.env` overrides the compose default.
   - Only an old-template-vs-new-template report catches this.
   - Comparing the new template to `.env` would flag 11 optional keys on every run. On the live host, all of `.env`'s missing keys are commented-out optional ones.
   - For v1.0.4→v1.1.0, the template diff gives exactly the useful signal: 10 added keys and the `BACKUP_DBS` default change.
2. **A refreshed file doesn't reach running optional services.** `metabase`, `glitchtip` and `caddy` are profile-gated (`deploy/compose.yml:379,441,517`), and `deploy.sh` pulls and runs `up -d` without profiles.
   - Compose's orphan check counts profile-disabled services as defined.
   - So the running containers are left alone on their old definition, and `--remove-orphans` won't remove them either.
3. **Operators are told to edit shipped files.**
   - The docs say to edit `caddy/Caddyfile` for `tls internal` and `email` (`docs/deployment.md:488,497`; `caddy/Caddyfile:13,21-24`).
   - `deploy/README.md:239` implies editing `compose.yml` to move the app port.
   - A blind overwrite would undo those edits, and the health gate polls `127.0.0.1:3001` directly, so it would never notice.

**Intended outcome:**
- An upgrade installs the target release's stack definition.
- Rollback restores it together with `.env`.
- Nothing operator-owned is silently lost.
- "Couldn't get the bundle" becomes a refusal, not silent drift.

## Approach (D1: fetch & refresh the bundle)

The release bundle `finance-stack-X.Y.Z.tar.gz` becomes the unit of upgrade:

```
preflight → get + verify + stage bundle(TARGET) → template report → pull (staged compose)
  → backup gate (old stack, old files) → snapshot → pin .env + install files → up -d --remove-orphans → health gate
                                           ▲                                                         │
                                           └──── rollback: restore snapshot, re-pin PREV, up -d ─────┘
  → commit: .deployed-version, cache bundle, keep replaced files, update deploy.sh, prune, re-up optional services
```

Nothing in the install directory changes before the snapshot, so exit 1 keeps meaning "nothing changed". The backup gate runs on the old files, so a stopped stack's postgres starts on its old image (`:355-361`).

**Getting the bundle.** The first source that works wins:
1. `DEPLOY_BUNDLE=/path/…tar.gz`, with its `.sha256` beside it (D4).
2. The `.bundles/` cache, re-verified on use.
3. `${DEPLOY_RELEASE_URL:-https://github.com/aellington89/finance-stack/releases/download}/vX.Y.Z/…`, fetched with `curl --proto '=https'`. All 11 releases since v0.4.0 carry both assets.
4. Nothing found:
   - If `compose.yml`'s stamp equals TARGET, continue without a refresh (offline converge, or first install).
   - Otherwise exit 1 and print the manual steps.

`DEPLOY_SKIP_BUNDLE=1` keeps today's behaviour as an escape hatch.

**Verification.** All checks run in a fresh `WORK_DIR` subdirectory:
- **Checksum.** The script compares the hash itself, checking both the `.sha256`'s hash and its filename field. It doesn't use `sha256sum -c`, which trusts whatever filename the `.sha256` file names.
- **Archive members.** It lists members before extracting and allows only regular files and directories under `finance-stack-X.Y.Z/`. Absolute paths and `..` are rejected. It extracts with `--no-same-owner`.
- **Identity.** `.env.example` `APP_VERSION` must equal TARGET. Every bundle since v0.4.0 is stamped that way, so deliberate rollbacks to old releases still work.
- **Project name.** The staged `name:` must equal the current project name.
- **Compose check.** `docker compose --project-directory . --env-file .env -f <staged> [-f compose.override.yml] config -q` must pass.

**Stamps.** Both are added at pack time with `sed`, the same way `APP_VERSION` is today:
- `compose.yml` gets a comment line, `# finance-stack bundle: X.Y.Z` (it reads `unreleased` in git). The parity gate doesn't see comments.
- `deploy.sh` gets `DEPLOY_SCRIPT_VERSION="X.Y.Z"`.

**File classes.** "Shipped" means every regular file in the bundle except the never-touched paths. Because this is a deny-list, a release can add a file without a script change.

| Class | Files | On upgrade |
|---|---|---|
| Config | `compose.yml`, `caddy/Caddyfile` | Edit rules (D3) |
| Reference | `.env.example`, `README.md`, `finance-stack.service`, any future file | Replace and keep the old copy. If the unit changed, say to re-copy it to `/etc/systemd/system` |
| Script | `deploy.sh` | Replaced at commit, forward-only (D2) |
| Never touched | `.env` (except `APP_VERSION`), `compose.override.y*ml`, `imports/`, `importer/parsers/`, `backups/`, state files | — |

**Edit rules** (D3, same approach as dpkg's config-file handling). The baseline is the bundle named by the installed `compose.yml`'s stamp, taken from the cache or downloaded.

| Installed file is… | `compose.yml` | `caddy/Caddyfile` |
|---|---|---|
| = target's | no-op | no-op |
| = baseline (unedited) | replace | replace |
| edited; release didn't change it | keep; warn to move edits to `compose.override.yml` | keep |
| edited; release changed it | exit 1 with instructions | keep; write `Caddyfile.dist`; warn |
| unstamped / no baseline (every pre-fix host) | replace; keep old copy; prominent notice | keep if different; `.dist`; warn |

**Install and rollback.**
- After the backup gate, snapshot every file about to change, next to the existing `.env` pristine copy.
- Pin `.env`, then install each file through a temp file and `mv`, setting modes explicitly.
- Any failure restores the snapshot and exits 1.
- `ENV_DIRTY` becomes one flag covering `.env` and the files, so the abort trap restores both.
- Rollback restores the snapshot and runs `up -d --remove-orphans`, so a service added by the failed release does not survive.
- On commit, the replaced files go to `.bundle-backup/` (one generation).

**Template report.** It compares the installed `.env.example` with the staged one and never prints `.env` values. It reports:
- keys added;
- defaults that changed while `.env` still holds the old value;
- keys removed that `.env` still sets.

It exits 1 when the release adds an active `changeme` key that `.env` lacks (D4).

**Optional services** (D2). After commit, for each profile listed by `docker compose config --profiles`, run `docker compose --profile P up -d --no-deps` on that profile's running services. A failure is a warning only: the app is already committed, so the script still exits 0.

**Smaller changes.**
- The backup gate also runs on a same-version run that changes `compose.yml`. A true no-op still logs "already deployed".
- Exit codes stay 0/1/2/3. Exit 1 gains new causes, and exit 2 now also means the previous files were restored.

**One-time bootstrap.** A host on a pre-fix `deploy.sh` copies only the new `deploy.sh` out of the new bundle, then runs `./deploy.sh X.Y.Z`. That run takes the unstamped path. Hosts that skip the bootstrap keep today's behaviour, and nothing breaks.

## Decisions

Decided 2026-10-08. D1–D4 went with the recommendation each time.

| # | Decision | Outcome |
|---|---|---|
| D1 | Approach | **Fetch & refresh the bundle**, as described above. The stamp is the offline fallback. |
| D2 | Scope beyond the core refresh | **All four are in:** self-update of `deploy.sh` (Step 5), re-up of running optional services (Step 6), the `.bundles/` cache (Step 3), and `--remove-orphans` on both apply and rollback (Step 3). |
| D3 | Edited config | **Same approach as dpkg's config-file handling.** If `compose.yml` was edited and the release also changes it, exit 1. An edited Caddyfile is kept, and the release's copy is written as `caddy/Caddyfile.dist`. |
| D4 | Hard-fail policies | **Both are exit 1:** a new active `changeme` key missing from `.env`, and `DEPLOY_BUNDLE` without a `.sha256` beside it. |
| D5 | Semver of the release | Deferred to release time. The recommendation is minor, with a clear Changed note. |

Two follow-up issues to file:
- Split the Caddyfile so the shipped file `import`s an operator-owned snippet.
- Take a `flock` around `deploy.sh` runs.

## Implementation steps

All work goes on `test`, one commit per step (`Issue #347 - …`), in a single PR to master.

1. **Pack script and stamps.** No host behaviour change.
   - New `scripts/pack-bundle.sh VERSION OUTDIR`. It packs the git-tracked `deploy/` files plus `caddy/Caddyfile` and the empty data dirs. It fills in the stamps, asserts each one landed, and asserts no file sits under a never-touched path. It writes the `.tar.gz` and `.sha256` in today's format.
   - `.github/workflows/release.yml:102-130` calls the script.
   - Stamp placeholders go into `deploy/compose.yml` and `deploy/deploy.sh`.
   - `deploy-smoke.yml` packs a bundle and runs every existing step from the extracted copy, not the checkout's `deploy/`.
   - Wire the new script into `backup-smoke.yml` (`paths:` and the shellcheck list) and into deploy-smoke's `paths:`.
2. **Get, verify and stage** (`deploy/deploy.sh`).
   - Add `bundle_obtain`, `bundle_verify` and `bundle_stage`, plus `DEPLOY_BUNDLE`, `DEPLOY_RELEASE_URL` and `DEPLOY_SKIP_BUNDLE`.
   - Add the stamp fallback, staged validation, and a pull from the staged compose.
   - At this step it logs what would change and installs nothing.
3. **Install and roll back** (`deploy/deploy.sh`, `.gitignore`). This step closes the core acceptance criteria.
   - Snapshot and restore, generalizing `ENV_DIRTY`.
   - `bundle_plan` with the edit rules, then install.
   - Restore on rollback, with `--remove-orphans`.
   - Run the backup gate when `compose.yml` changes.
   - Commit: cache and prune, `.bundle-backup/`, summary lines.
   - `.gitignore` gains `/deploy/.bundles/` and `/deploy/.bundle-backup/`.
4. **Template report** (`deploy/deploy.sh`). Needs only Step 2.
5. **Self-update** (`deploy/deploy.sh`, `scripts/pack-bundle.sh`). Depends on 3.
6. **Optional-service re-up** (`deploy/deploy.sh`). Depends on 3.
7. **Docs.**
   - `deploy/README.md`:
     - § Upgrading: replace "the whole procedure" (`:166`) and add the bootstrap step.
     - § What it does, § Exit codes and § Rolling back.
     - § Overrides: three new rows; the `:239` port row points to the override.
     - § Doing it by hand (`:241-256`).
     - A new § Customizing the stack.
     - The layout tree (`:18-29`).
   - `docs/deployment.md`:
     - Mirror the README changes (from `:215`).
     - § TLS termination: Caddyfile edits survive upgrades.
     - Fix the stale `BACKUP_DBS` default (`:363`).
   - `docs/releases.md` § Deployment bundle: the pack script and stamps. The asset name and format are now an API.
   - `CONTRIBUTING.md`: `:180` "three overrides" becomes six; the § Deploy smoke scenarios.
   - `deploy/.env.example:26`: the upgrade line is already wrong.
   - `CHANGELOG.md`: a Fixed entry with the bootstrap step in bold, plus Changed/Added entries.

Steps 4, 5 and 6 are independent of each other once their prerequisites land.

## Reuse

- `pin_version` (`deploy/deploy.sh:154-173`): its temp file + `mv` + mode pattern is how every file gets installed.
- `ENV_PRISTINE` / `ENV_DIRTY` / `cleanup` trap (`:106-120`): grows into the file snapshot.
- `compose_project_name` (`:92-100`): generalize it to take a file argument, for the staged name guard and stamp reading.
- `prune_images` (`:470-488`): apply the same keep-TARGET-and-PREV rule to `.bundles/`.
- `env_get` (`:129-135`) and the `env_names` regex (`scripts/check-deploy-parity.sh:149-151`): template parsing.
- The bogus-9.9.9 trick in deploy-smoke (`.github/workflows/deploy-smoke.yml:67-76`): failed-upgrade scenarios at no image cost.

## Verification

**deploy-smoke.** It runs from a packed bundle, with job-level `DEPLOY_RELEASE_URL=https://deploy-smoke.invalid/…` so nothing can depend on GitHub. Each scenario and what it must show:

| Scenario | Expected result |
|---|---|
| First install via `DEPLOY_BUNDLE` | Cache is seeded |
| Same-version re-run | Cache hit; "already deployed"; no dump |
| Offline converge | Proceeds on the stamp |
| Offline `./deploy.sh 9.9.9` | Exit 1, nothing changed |
| Bad hash, `.sha256` naming another file, symlink member, `../` member | Exit 1 each, nothing changed |
| VER′ variant refresh | New label on the running container; backup gate ran; old copies in `.bundle-backup/`; template report lines; `deploy.sh` replaced |
| 9.9.9 with a changed compose and an added sidecar | Exit 2; files byte-identical to before; sidecar removed; `deploy.sh` unchanged |
| Edited `compose.yml` | Exit 1 |
| Edited Caddyfile | `Caddyfile.dist` |
| New required key | Exit 1 before the pull |
| `timeout -s INT` during the health gate | Files and `.env` restored |
| caddy started under `--profile edge` | Recreated on the new label |

Keep the existing asserted messages word-for-word: "already deployed", "pre-upgrade dump:", the first-install skip line, and the restore command.

**Other checks:**
- `shellcheck` (backup-smoke) on `deploy/deploy.sh` and `scripts/pack-bundle.sh`.
- `./scripts/check-deploy-parity.sh` locally, to show the stamp comment is invisible to the gate.
- Pack locally and diff against the published v1.2.0 tarball. The only differences should be the stamps.
- With Docker Desktop up, the local rehearsal recipe (`COMPOSE_PROJECT_NAME` plus the override that renames containers). This also shows an override survives and is included in validation.
- The next real upgrade on the live host, which takes the bootstrap path. Check the notice, `.bundle-backup/compose.yml`, `.bundles/`, and `docker compose config | grep ERROR_DSN`.

## Risks

- **Partial installs.** Covered by the snapshot, temp + `mv` per file, and the abort trap.
- **Bundle integrity vs authenticity.** The checksum gives integrity only, at the same trust level as pulling images by tag. Signing is a follow-up.
- **Retracting a bad self-update.** Updates are forward-only, so a revert release must keep a higher stamp: revert behaviour, never the stamping. Per host, `DEPLOY_SKIP_BUNDLE=1`, or copy the file back from `.bundle-backup/`.
- **Concurrent runs.** They could race on files, as they already can on `.env`; a `flock` is a follow-up.
- **The `!override` tag** for moving `ports` in an override. It exists, but its minimum Compose version is unconfirmed, so check the host's version before documenting it.
- **The smoke job gets about 6–8 minutes longer.** It already runs weekly and is path-filtered.

**Rollback of this change.** Revert on master and cut a patch that keeps the stamping. On a host, `DEPLOY_SKIP_BUNDLE=1` restores today's behaviour immediately.
