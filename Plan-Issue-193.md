<!-- plan-meta: {"issue": 193, "title": "Adopt `react-hooks/set-state-in-effect` and drop the `eslint-plugin-react-hooks` pin", "approved": "2026-10-08", "base": null, "source": "193.md"} -->
> **Plan for [#193](https://github.com/aellington89/finance-stack/issues/193)**, approved 2026-10-08. A plan is the design as it was approved, before implementation: what shipped is in the code, the PR and [CHANGELOG.md](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md), and `file:line` references point at the tree as it was then. All plans: [Plans](https://github.com/aellington89/finance-stack/wiki/Plans). Published retroactively on 2026-11-07, so no base commit is recorded.

# Issue #193: Adopt `react-hooks/set-state-in-effect` and drop the `eslint-plugin-react-hooks` pin

## Summary

`app/package.json` pins `eslint-plugin-react-hooks` to 7.0.1 through `overrides`. The pin exists because 7.1.x reports two existing hydration patterns as `set-state-in-effect` errors. The plan:

- rewrites `useIsMobile` on `useSyncExternalStore`;
- seeds `QuickSelect`'s saved macros with a lazy `useState` initializer, behind a `useSyncExternalStore` hydration flag;
- removes the pin, then moves the lockfile to 7.1.1 *explicitly*, because removing the pin alone does nothing.

**Size: S.** That covers two ~10-line component changes, 9 new tests, a one-entry lockfile move, and a few comment and changelog lines. Every claim marked *verified* was run against the current tree from the scratchpad. No repo file was modified (see the appendix).

## Context

**Who it affects:** developers only. A fresh resolve of the lint toolchain lands on 7.1.1. That happens on a lockfile regeneration (as in #131) or on a re-resolve of `eslint-config-next`'s subtree. `npm run lint` and CI then go red on errors unrelated to the PR at hand. The pin hides that, and it also keeps the plugin off every later fix. End users see no change.

**Acceptance criteria (from the issue):**
1. `eslint-plugin-react-hooks` no longer appears in `overrides`.
2. `npm run lint` passes with the plugin resolving to 7.1.x or newer.
3. The mobile sidebar still switches layout at 768px, with no hydration warning in the console.
4. Saved date-range macros still load, save and delete, and do not flash in during SSR.
5. `npm run test:unit` and `npm run test:integration` stay green.
   - *Proposed refinement:* read this as `npm run test:coverage`, which is CI's actual step.
   - It also runs the jsdom project, where `useIsMobile`'s tests have lived since #296.
   - It also enforces the coverage thresholds. Both matter here.

**What the investigation changes about the issue.** The issue has no comments. Five points in its text turn out to be wrong or incomplete.

1. **7.1.x does not add the rule.**
   - 7.0.1's `recommended` set already has `"react-hooks/set-state-in-effect": "error"`. `eslint-config-next` spreads that whole set (`app/node_modules/eslint-config-next/dist/index.js:168`).
   - The rule already fires. Three suppressions exist for it:
     - `components/charts/gauge-badge.tsx:58`
     - `components/settings/entity-dialog.tsx:105`
     - `components/transactions/transaction-form.tsx:213`
   - What 7.1.0 changed is *detection*: it catches two call sites that 7.0.1 missed.
   - Otherwise the two recommended sets differ only in that 7.1 drops `component-hook-factories`, which reports nothing here.
   - *Verified* by diffing both packages' `configs.recommended`.
2. **The two named files are still the whole blast radius.**
   - I ran the real lint config with 7.1.1 swapped in, over the whole tree. It reports exactly two errors: `hooks/use-mobile.ts:14` and `components/ui/date-range-picker.tsx:135`.
   - A 7.0.1 control run through the same harness reports 0.
   - All three existing suppressions are still used under 7.1.1. *Verified.*
3. **Removing the override does nothing to the lockfile.**
   - 7.0.1 already satisfies `eslint-config-next`'s `^7.0.0`, so `npm install` keeps it. In simulation the lockfile came out byte-identical.
   - `npm ci` would keep linting with 7.0.1, so AC 2 would look met without being met.
   - The bump needs an explicit `npm update eslint-plugin-react-hooks`. *Verified.*
4. **The coverage gate would fail on the issue's own proposal.**
   - `hooks/**/*.ts` is held at 98% in all four metrics (`app/vitest.config.ts:266`).
   - `getServerSnapshot` runs only during a server render or hydration, and no current test does either.
   - With today's five tests, the rewritten hook measured 80% functions and 88.9% statements. With the two tests proposed below it measured 100%. *Verified.*
5. **`QuickSelect`'s `hydrated` gate never engages today.**
   - `QuickSelect` renders inside `PopoverContent`, which renders inside `PopoverPrimitive.Portal` (`components/ui/popover.tsx:29`).
   - Base UI's portal returns `null` unless the popover is open or `keepMounted` is set (`@base-ui/react/popover/portal/PopoverPortal.js:23,30`). The wrapper never passes `keepMounted`.
   - So `QuickSelect` only ever mounts on the client. The plan keeps the gate, as the issue asks, as a safeguard against a future `keepMounted`. Today nothing depends on it.

## Scope

**In scope:**
- the two refactors, with tests;
- removing the override and its `//overrides` paragraph;
- the lockfile move to 7.1.1;
- correcting two comments this change makes false. Both say react-hooks peers at `^9.0.0`, but 7.1.0 accepts ESLint `^10`;
- a changelog entry.

**Out of scope (per the issue):**
- auditing other effects;
- the `postcss` and `sharp` overrides;
- the three existing suppressions, which are all still valid under 7.1.1.

**Non-goals:**
- converting `gauge-badge.tsx:58`'s mounted guard (see Q2);
- cross-tab macro sync;
- making the plugin a direct devDependency.

## Current state

**`useIsMobile`** (`app/hooks/use-mobile.ts`, **CRLF line endings**):
- State starts as `useState<boolean | undefined>(undefined)` (:6).
- The effect subscribes to `(max-width: 767px)` and then calls `setIsMobile(window.innerWidth < 768)` synchronously (:14, the flagged line).
- The hook returns `!!isMobile` (:18), so it reports `false` on the first render of *every* mount and corrects one render later.
- It has one consumer, `SidebarProvider` (`components/ui/sidebar.tsx:69`), mounted at `app/(app)/layout.tsx:23`. That layout is SSR'd and hydrated on a page load, and mounted client-side on a navigation into `(app)`.
- The mobile branch is a closed `Sheet` (:182–205). The desktop branch is `hidden md:block` (:207+), so on phones the desktop markup rendered during hydration is hidden by CSS.
- Tests: `tests/unit/hooks/use-mobile.test.tsx` has five `renderHook` tests:
  - 767px reports mobile;
  - 768px reports desktop;
  - the query string is built from the breakpoint;
  - the width is re-read on change;
  - the listener is removed on unmount.
- `tests/jsdom/vitest-setup.ts:16–33` stubs `matchMedia` globally.

**`QuickSelect`** (`app/components/ui/date-range-picker.tsx:119`):
- It seeds `userMacros` and `hydrated` from an effect (:128–129, :134–137).
- `handleConfirmSave` and `handleDeleteMacro` (:160–177) set state and then call `saveMacros`.
- `saveMacros` swallows storage failures so that "the in-memory list still works for this session" (`date-range-macros.ts:83–91`).
- `loadMacros` returns `[]` when there is no `window` (:74–81).
- `hydrated` gates the saved list (:202) but not `atLimit` (:179).
- No test touches this UI. Only the pure helpers are tested (`tests/unit/components/date-range-macros.test.ts`), and `components/ui/**/*.tsx` is excluded from coverage.

**The pin:**
- The override is `"eslint-plugin-react-hooks": "7.0.1"` (`app/package.json:71`), with its note at :62–66.
- The lockfile holds 7.0.1 *nested*, at `node_modules/eslint-config-next/node_modules/eslint-plugin-react-hooks`.
- npm 11 wrote the current lockfile: CI runs Node 24, and the lockfile entries carry `libc` fields. Local is Node 22 with npm 10.9.4.

**CI:** the `Lint` step runs `npm run lint` (`.github/workflows/ci.yml:564`). The `Tests (with coverage)` step runs `npm run test:coverage` (:586–590).

**Prior art:**
- So far the repo has answered this rule with a justified `eslint-disable-next-line`. The three sites above came from #79 and #67.
- Lockfile refreshes are done under npm 11 to match CI (commit `9583300`).
- The roadmap is ticked in the release commit, not the PR. For example, #347 is merged but still unticked.

## Proposed design

### 1. `useIsMobile` on `useSyncExternalStore` (as the issue proposes)

The functions live at module level so their identity is stable and React never resubscribes:

```ts
const MOBILE_QUERY = `(max-width: ${MOBILE_BREAKPOINT - 1}px)`
function subscribe(onStoreChange: () => void): () => void // matchMedia(MOBILE_QUERY) add/removeEventListener("change", …)
function getSnapshot(): boolean        // window.innerWidth < MOBILE_BREAKPOINT
function getServerSnapshot(): boolean  // false
export function useIsMobile(): boolean // React.useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)
```

- The public signature is unchanged.
- The snapshot stays `innerWidth`, not `mql.matches`, because that is what today's code and tests rely on. The test stubs return `matches: false` and drive `innerWidth`.

| Render | Today | After |
|---|---|---|
| Server / hydration | `false` | `false` (server snapshot). The markup is identical, so there is no mismatch. |
| Just after hydration | real value, via the effect | real value. React re-renders with `getSnapshot`. |
| Client-only mount (navigating into `(app)`) | `false`, then the real value: two renders | the real value on the first render |
| Crossing 768px | `onChange` → `setState` | `onStoreChange` → re-read |

Row 3 is the only observable difference, and it is an improvement: a phone no longer gets one frame of the desktop branch.

### 2. `QuickSelect`: lazy initializer plus a `useSyncExternalStore` hydration flag

The prototype diff is about +9/−8 lines before comments:

1. `const [userMacros, setUserMacros] = React.useState<Macro[]>(loadMacros)`.
   - Storage is read at mount, not one render later.
   - `userMacros` stays plain mutable state, so the save and delete handlers and the storage-failure fallback are untouched.
2. `const hydrated = useHydrated()`, using a helper local to the file:
   ```ts
   const subscribeToNothing = () => () => {}
   function useHydrated(): boolean // React.useSyncExternalStore(subscribeToNothing, () => true, () => false)
   ```
   - On a client-only mount it is `true` from the first render.
   - During hydration it is `false` and then flips to `true`. That matches today's gate.
3. Delete the effect (:134–137).
4. Change the limit check to `const atLimit = hydrated && userMacros.length >= MACRO_LIMIT`.
   - With a lazy initializer, the hydration render would otherwise compute the button's `disabled` from the stored macros, while the server computed it from `[]`. That is an attribute mismatch.
   - The gate has to cover everything derived from `userMacros`, not just the list.

Add a 2–3 line comment explaining why the gate stays, given that `QuickSelect` only mounts when the popover opens.

**Alternatives rejected:**
- *A `useSyncExternalStore` macro store in `date-range-macros.ts`* (subscribe to `storage` events plus local listeners, with a cached snapshot):
  - It needs module-level state and a referentially stable cache.
  - It is harder to isolate in tests.
  - It loses the in-memory fallback on a failed write unless it keeps its own copy.
  - It adds cross-tab sync that nobody asked for.
- *A lazy initializer with no gate:* it is correct only because `keepMounted` defaults to false in another file, and the issue asks to keep the gate.
- *A lazy `useState` read of `innerWidth` in `useIsMobile`:* it hydrates with a mismatch on phones, which fails AC 3. The negative control in the testing section reproduces this.
- *Deferring the `setState`* with `queueMicrotask` or `requestAnimationFrame`: this dodges the rule without fixing the pattern.
- *A justified `eslint-disable`*, which is the repo's precedent:
  - Rejected here because these two sites have a purpose-built API, and that API also removes the extra render.
  - A suppression stays the right tool where an effect really must reset state, as in `entity-dialog` and `transaction-form`.

### 3. Unpin, then move the lockfile deliberately

1. Remove `overrides["eslint-plugin-react-hooks"]` and the `//overrides` paragraph (:62–66).
2. Run `npx -y npm@11 update eslint-plugin-react-hooks` in `app/`.

*Verified under npm 11.19.0:*
- The lockfile diff is exactly one entry: the nested 7.0.1 entry goes and a hoisted top-level 7.1.1 entry arrives (20+/20−).
- The integrity hash (`sha512-f2I7Gw6J…zRu0g==`) matches the published tarball.

Don't use the local npm 10.9.4. It adds churn: it strips 20 `libc` fields and re-adds a nested `typescript` entry.

**Rejected:**
- *Making the plugin a direct devDependency:* `eslint-config-next` owns that version, and a direct dependency can drift from it.
- *A `^7.1.1` floor override:* it contradicts AC 1.

**Backward compatibility:**
- There are no API, schema, data or environment changes.
- `useIsMobile(): boolean` is unchanged.
- The macro storage format (`dateRangeMacros`, v1) is unchanged.
- No `**Migration:**` marker is needed.

## Implementation steps

Work happens on `test`, with `Issue #193 - …` commits, and the PR goes from test to master (the branching convention).

**Ordering:**
- Steps 1–2 and steps 3–4 are independent and can run in parallel.
- Step 5 needs steps 2 and 4 first, or lint goes red.

1. **Tests for `useIsMobile`'s server snapshot and hydration.**
   - File: `tests/unit/hooks/use-mobile.test.tsx`.
   - Add the two tests described under Testing strategy.
   - Both already pass on the current code (*verified*), so the rewrite in step 2 can be shown to preserve behaviour.
2. **Rewrite `useIsMobile`.**
   - Files: `hooks/use-mobile.ts` and `vitest.config.ts`.
   - Keep `use-mobile.ts` in CRLF so the unchanged lines stay out of the diff.
   - In `vitest.config.ts`, refresh the two comments that describe the hook: "state plus a matchMedia listener" (:103) and "one 19-line file" (:263). Also note there that the server-render test is what keeps `functions` at 100%.
   - Depends on step 1.
3. **Characterization tests for saved macros.**
   - File: new `tests/unit/components/date-range-picker.test.tsx`.
   - All of them already pass on the current code (*verified*).
4. **Rework `QuickSelect`.**
   - File: `components/ui/date-range-picker.tsx`, as in Design §2.
   - Depends on step 3.
5. **Drop the pin.**
   - Edit `app/package.json`: remove the `overrides` entry and the `//overrides` paragraph.
   - Update `app/package-lock.json` with `npx -y npm@11 update eslint-plugin-react-hooks`.
   - Correct the react-hooks peer claim in the `//eslint` note (`app/package.json:113–114`) and in `.github/dependabot.yml:77–80`. "Only @next/eslint-plugin-next accepts ESLint 10" becomes "two of the four do".
   - Prove the new plugin is live: temporarily restore one old effect, confirm `npm run lint` fails with `set-state-in-effect`, then revert.
6. **Changelog** (can fold into step 5).
   - Add a bullet under `## [Unreleased]` → `### Changed`, in the usual bold-lead-sentence style. The suggested wording is under Documentation and handoff.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| False green: the override is removed but the lockfile stays on 7.0.1. | Run step 5's `npm update`. Check that `npm ls eslint-plugin-react-hooks` shows 7.1.1 and that the lockfile diff is exactly that one entry. Run the revert-one-site proof. |
| The `hooks/**` threshold fails because `getServerSnapshot` is uncovered. | Add the server-render test. Measured 100% with it, 80% functions without. |
| Local npm 10 churns the lockfile. | Run `update` with `npx -y npm@11`. Sync `node_modules` with `npx -y npm@11 ci`, because local `npm ci` fails on the typescript version skew. |
| `use-mobile.ts` turns into a whole-file diff (it is CRLF). | Edit in place, then check `git diff --stat`. |
| The plugin now floats within `^7`, so a later 7.x can flag more code. | This is the intended steady state. Dependabot raises only direct dependencies (`dependabot.yml` has no `allow: all`), so a new 7.x arrives only with an `eslint-config-next` bump or an `npm update`. CI's Lint step catches it on that PR. The fix is a refactor or a suppression with a stated reason. |
| `npx shadcn add sidebar` regenerates `use-mobile.ts` back to the effect version. | Lint now fails on that, which is the guard. Say so in the code comment. |
| Behaviour changes on client-only mounts. | Design §1, row 3. This is an improvement, and the tests pin the breakpoint and hydration behaviour. |

**Rollback:** revert the PR. In a lint-only emergency, re-add `"eslint-plugin-react-hooks": "7.0.1"` and run `npx -y npm@11 install`. Both refactors also lint clean under 7.0.1 (*verified*), so they can stay.

## Testing strategy

**`use-mobile.test.tsx` (jsdom).** Keep the five existing tests; they all pass unchanged on the prototype. Add two:
- **Server render.** At width 500, `renderToString(<Probe/>)` returns `<span>desktop</span>`.
  - This covers `getServerSnapshot` and pins the server value.
- **Hydration.** Load the server HTML into a container. At width 500, call `render(<Probe/>, { container, hydrate: true, onRecoverableError })`.
  - Assert that there is no recoverable error and no `console.error`, and that the text becomes `mobile`.
  - This pins that the client value takes over after hydration.
  - I confirmed this test can fail. As a negative control, I used a probe that reads the width during render on the client only, and the test caught the mismatch.
  - Record that in a sentence in the test's comment rather than committing the scaffolding.

**`date-range-picker.test.tsx` (jsdom, new).** It drives the public `DateRangePicker` with `userEvent`; Base UI dialogs already open that way in `transaction-delete-dialog.test.tsx`. It also uses jsdom's `localStorage`. Seven tests:
1. Stored macros are listed when the picker opens.
2. There is no "Saved" section when nothing is stored.
3. Save as… adds the macro to the list and to storage.
4. Delete removes the macro from both.
5. When `setItem` throws, the saved macro still stays for the session.
6. At `MACRO_LIMIT`, Save as… is disabled.
7. `renderToString` never contains a stored macro name. Today that holds because the popover is closed; the gate keeps it true if that ever changes.

All seven pass on both the current and the prototype code, in about 1.3s. The file is excluded from coverage, so no threshold moves.

**Out of jsdom's reach:** real layout at 768px (`docs/testing.md:137`). Do a one-off live check for that. Don't commit a new e2e spec, because the suite is deliberately held to two paths.

**Regression surface:**
- every page under `SidebarProvider` (all of `(app)`);
- the three `DateRangePicker` hosts: `transaction-filters`, `accounting-filters` and `date-range-filter`. Their existing tests (for example `accounting-filters.test.tsx`) keep running.

| AC | Verified by |
|---|---|
| 1 | Diff review: `overrides` holds only `postcss` and `sharp`. |
| 2 | `npx -y npm@11 ls eslint-plugin-react-hooks` shows 7.1.1, `npm run lint` is clean, the revert-one-site proof fails as expected, and CI's Lint step passes. |
| 3 | Five existing tests plus the server-render and hydration tests. Live check on the dev server at `:3002`: at 767px the sidebar is a `Sheet` (`data-mobile="true"` once opened), at 768px it is the docked `div[data-slot=sidebar]`, and a hard reload at 500px shows no hydration warning in the console. |
| 4 | The seven new tests. Live check: save, reload, reopen, delete, reload. |
| 5 | `npm run test:coverage` is green (unit + jsdom + integration + thresholds), locally and in CI. |

```sh
# from app/, with Docker up for the database
npx -y npm@11 ls eslint-plugin-react-hooks   # 7.1.1
git diff --stat package-lock.json            # one entry, ~20+/20-
npm run lint && npm run typecheck
npm run test:jsdom                           # fast loop over the two suites
npm run test:coverage                        # CI's gate
npm run check:changelog && npm run check:docs && npm run build
```

## Documentation and handoff

**Developer-facing:**
- `app/package.json`: drop the `//overrides` paragraph and correct the `//eslint` sentence.
- `.github/dependabot.yml:77–80`: the same correction.
- Inline comments: why `getServerSnapshot` returns `false`, and why `QuickSelect` keeps its gate.
- `vitest.config.ts`: the two hooks comments from step 2.
- CHANGELOG `[Unreleased]` → `### Changed`. Suggested bold lead sentence: **"`eslint-plugin-react-hooks` is no longer pinned to 7.0.1, and the two hydration patterns its 7.1 detection flags are rewritten rather than suppressed."** Follow it with one paragraph covering these points:
  - the rule was already on, and 7.1 catches more;
  - `useIsMobile` and the picker's saved macros now read browser state through `useSyncExternalStore` and a lazy initializer;
  - a sidebar mounted after page load picks its layout on the first render.
- Optional (Q4): a short paragraph in `docs/testing.md` under "The jsdom project" (:89). It would cover testing a server snapshot and hydration (`renderToString`, `hydrate: true` plus `onRecoverableError`). It would also record the trap that a `useSyncExternalStore` hook under `hooks/` misses the 98% gate without such a test.
- Still accurate, no change needed:
  - `docs/testing.md:104` (the hook still calls `matchMedia` on mount);
  - `docs/project-structure.md:95,104`.
- No README, environment or config changes.
- Roadmap: not in this PR; the release commit ticks it.

**End-user training:** none needed. Nothing changes for users, and no user guide covers the sidebar breakpoint or saved macros, so no existing material becomes inaccurate.

**Maintainer handoff:**
- The plugin now floats with `eslint-config-next`. When a lockfile refresh surfaces new `react-hooks/*` errors, either refactor (`useSyncExternalStore` for state that comes from the browser) or suppress with a `--` reason, as the three existing sites do.
- `gauge-badge.tsx:58` is the last remaining mounted flag, and the `useHydrated` idiom would retire it.
- react-hooks is no longer among #263's blockers for ESLint 10.

## Open questions

1. **Where should `useHydrated` live?**
   - *Why it matters:* a shared `hooks/use-hydrated.ts` falls under the 98% `hooks/**` gate, so it needs its own SSR tests. It also invites converting `gauge-badge` now.
   - *Recommendation:* keep it local to `date-range-picker.tsx`, and promote it when a second consumer arrives.
   - *Blocking:* no.
2. **Should this PR also convert `gauge-badge.tsx:58`'s suppressed mounted guard?**
   - *Why it matters:* it is the same pattern, but the issue rules out auditing other effects.
   - *Recommendation:* no. Open a follow-up issue if you want it.
   - *Blocking:* no.
3. **Should this PR correct the stale "react-hooks peers at `^9.0.0`" claim in `//eslint` and `dependabot.yml`?**
   - *Why it matters:* it is this PR's lockfile change that makes the claim false.
   - *Recommendation:* yes.
   - *Blocking:* no.
4. **Should I add the `docs/testing.md` paragraph on testing server snapshots and hydration?**
   - *Why it matters:* the coverage trap is easy to hit again.
   - *Recommendation:* yes, about six lines.
   - *Blocking:* no.
5. **Should #263 get a comment after merge saying react-hooks no longer blocks ESLint 10?**
   - *Why it matters:* it is an outward-facing post, so I'd confirm with you before posting.
   - *Recommendation:* yes, after merge.
   - *Blocking:* no.

## Appendix: how the claims were verified (scratchpad only)

- **Lint harness:**
  - Ran the repo's own `eslint.config.mjs` over the whole tree, with the react-hooks plugin swapped for the published 7.1.1 tarball: two errors.
  - The 7.0.1 control through the same harness: zero.
  - The three suppressions checked with `--report-unused-disable-directives-severity error`: clean.
- **Prototypes:**
  - Both prototypes piped through `eslint --stdin --stdin-filename <real path>` under 7.1.1 and under 7.0.1: clean.
  - The original files piped the same way fail, which proves the stdin path applies the rule.
  - Both prototypes typecheck against the app's tsconfig.
- **Tests:**
  - The test files above ran through a scratch vitest config that uses the app's jsdom setup, against both the current and the prototype code: 15/15 each time.
  - Coverage of the prototype hook was measured with and without the server-render tests.
- **Lockfile:** simulated on a copy under npm 10.9.4 and under npm 11.19.0.
