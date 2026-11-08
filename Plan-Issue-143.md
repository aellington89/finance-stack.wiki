<!-- plan-meta: {"issue": 143, "title": "Pure, tested hierarchy builds for Net Worth Drivers and Asset Performance", "approved": "2026-11-04", "base": null, "source": "143.md"} -->
> **Plan for [#143](https://github.com/aellington89/finance-stack/issues/143)**, approved 2026-11-04. A plan is the design as it was approved, before implementation: what shipped is in the code, the PR and [CHANGELOG.md](https://github.com/aellington89/finance-stack/blob/master/CHANGELOG.md), and `file:line` references point at the tree as it was then. All plans: [Plans](https://github.com/aellington89/finance-stack/wiki/Plans). Published retroactively on 2026-11-07, so no base commit is recorded.

# Plan — Issue #143: pure, tested hierarchy builds for Net Worth Drivers and Asset Performance

## Context

Issue #143 (filed 2026-05-17, part of the #138–#146 audit batch) asks for two things:

1. `useMemo` the hierarchy build in `net-worth-drivers-table.tsx` so that a re-render unrelated to the table doesn't recompute it.
2. Move the `getAssetPerformance` post-processing into a pure function, with unit tests for the empty, single-point and negative cases.

The investigation shows that **item 1 rests on a false premise**. The table has never built a hierarchy. **Item 2 turns up a real display bug.** The decisions you made:

- **Item 1 → redirect.** Give the drivers table's actual hierarchy build, which runs on the server in `getNetWorthDrivers`, the same treatment as item 2: a pure function with edge-case tests. No `useMemo`. AC1 gets closed with the evidence below.
- **% Change → pin, then fix.** Move the code without changing behavior, with tests that pin today's output. Then, in a separate commit, make asset % Change match the Liabilities semantics.

**Summary:** move the two server-side hierarchy builds (assets performance, net worth drivers) into db-free pure modules, add unit tests for their edge cases, then fix the asset % Change sign and zero-start display. **Size: S/M.** The code changes are about 5 files plus 4 test files, and all of the logic already exists.

## Scope

**In scope**
- A shared percent helper (one copy instead of three).
- `buildAssetPerformance` and `buildNetWorthDrivers` as pure functions, each with unit tests.
- The asset % Change fix (type, builder, table) and its changelog entry.

**Out of scope**
- SQL and query changes. This follows the issue's own out-of-scope line, and the fix is entirely post-processing.
- Unifying the asset and liability performance builders or types. After the fix they differ only in sort direction; that is a follow-up.
- The zero-denominator share columns (% of Parent, % of Total), which read `0.00%`. They get pinned, not changed (see Open questions).
- #342 (holdings), which will extend this code later.

**Non-goal:** any memoization. There is nothing to memoize, as shown below.

## Current state (verified)

**Drivers table — why AC1 is moot**
- `components/dashboard/net-worth-drivers-table.tsx:23-197` receives a fully built `DriversData` and only maps it to rows. Its only state is `expanded` (`:24`). The version from when the issue was filed (`git show 5e9191d:…`) is the same apart from local formatters.
- The hierarchy is built on the server in `getNetWorthDrivers`, at `lib/queries/net-worth-drilldown.ts:166-267`. That runs once per request, from `app/(app)/dashboard/net-worth/page.tsx:58-65` (a Server Component with `force-dynamic`).
- The table reaches the client as RSC children, through `app/(app)/layout.tsx` (`SidebarProvider`/`TooltipProvider`), and consumes no context. A sidebar toggle or a change in a sibling's state therefore doesn't re-render it. The only re-render is an expand toggle, which has to redraw the rows anyway.
- There is no React Compiler (`next.config.ts`).

**Asset performance build**
- The post-processing is at `lib/queries/assets-drilldown.ts:289-424`: parse with `parseFloat(..) || 0`, group in Maps by category → type → account, then sort each level by `currentValue` descending.
- `pct(num, den)` at `:110-112` returns `0` when `den === 0`.
- `percentChange = pct(change, startValue)` at `:384`, `:397`, `:411`, `:422`. This produces both problems:
  - **Negative start flips the sign.** -$100 → +$50 is a change of +150, but `pct(150, -100)` gives -150%. It renders red, with a down arrow (`SignedChange`).
  - **Zero start reads `0.00%`.** An account opened mid-range has no row on `dateFrom`, so `balanceAtDate` falls back to 0 through `COALESCE`.
- Real data can hit this case: a current-asset account that is briefly overdrawn. `Finances_Test` has none.
- The Liabilities twin already handles both. It uses `pctOrNull(change, Math.abs(start))` (`lib/queries/liabilities-drilldown.ts:165-166`, `:434`) with `number | null` types (`:80-104`), and renders through `formatPercentChange` (`lib/format/financial.ts:63`, `components/dashboard/liability-performance-table.tsx:123`). `SignedChange` accepts `null` (`components/dashboard/signed-change.tsx:6-11`).
- The asset table renders with `signedPercent` at `components/dashboard/asset-performance-table.tsx:115,152,178,206`.

**Duplication:** `round2` and `pct` are defined three times: `assets-drilldown.ts:110`, `liabilities-drilldown.ts:159-166` (plus `pctOrNull`), and inline at `net-worth-drilldown.ts:168-170`.

**Tests today**
- Integration only, and only the happy path:
  - `tests/integration/queries/assets-drilldown.test.ts:139-194`: sum invariants, scoping.
  - `tests/integration/queries/net-worth-drilldown.test.ts:73+`.
- The tables have jsdom render tests with fixture data: `tests/unit/components/{asset-performance,net-worth-drivers}-table.test.tsx`.

**Prior art**
- #296 (`9ea15a4`) moved logic into sibling pure `.ts` modules that `import type` from query modules (`components/dashboard/debt-mix-tiles.ts:1`).
- Its evidence for a mechanical move: "not one assertion changed."
- `lib/queries/_aggregates.ts` is the db-free helper convention, tested in `tests/unit/lib/queries/_aggregates.test.ts`.
- The `unit` vitest project collects `tests/unit/**/*.test.ts` with a node environment (`vitest.config.ts:13-19`).

## Proposed design

Each builder takes the **raw pg rows** (numeric columns arrive as strings) and returns the existing public type. Parsing is part of what gets tested, and each query function shrinks to `query → build(rows)`.

```ts
// lib/queries/_percent.ts — db-free, replaces the three local copies
export const round2: (n: number) => number;
export const pct: (num: number, den: number) => number;               // 0 when den === 0
export const pctOrNull: (num: number, den: number) => number | null;  // null when den === 0

// lib/queries/asset-performance.ts
import type { PerformanceData } from "@/lib/queries/assets-drilldown";
export interface AssetPerformanceRow {
  category_id: number; category_name: string;
  account_type_id: number; account_type_name: string;
  account_id: number; account_name: string;
  start_balance: string; end_balance: string;
}
export function buildAssetPerformance(rows: readonly AssetPerformanceRow[]): PerformanceData;

// lib/queries/net-worth-drivers.ts
import type { DriversData } from "@/lib/queries/net-worth-drilldown";
export type NetWorthDriverRow = AssetPerformanceRow; // same 8 columns; declared separately, not shared
export function buildNetWorthDrivers(rows: readonly NetWorthDriverRow[]): DriversData;
```

**Key decisions**
- **Separate db-free modules**, not exports from the query modules. This matches #296 and `_aggregates.ts`, and keeps `@/lib/db` (which constructs the Pool at import) out of the unit project. The cycle that `import type` creates is erased at compile. There is no `import/no-cycle` rule in `eslint.config.mjs` (checked), and `debt-mix-tiles.ts` already does the same thing.
- **The public types stay where they are**, so the page and table imports don't move.
- **Each row type is declared in its own module.** The two have the same columns today, but #342 will change the asset query and not the drivers query.
- **The fix copies the Liabilities semantics exactly**: `|start|` as the denominator, `null` when start is 0, rendered as `"—"` with no icon and no colour. One meaning of % Change across the app beats a new asset-specific rule.

**Compatibility**
- The asset fields `percentChange` (×3) and `totalPercentChange` become `number | null`. The only consumer is `asset-performance-table.tsx`, and `tsc` catches every other site.
- No schema change, no migration, no API change.

**Alternatives rejected**
- `useMemo` in the table: it does nothing (see above).
- React `cache()` around the queries: each one is called once per request already.
- Fixing in the same commit as the move: that loses the "unchanged assertions" evidence that the move was mechanical.

## Implementation steps

1. **Shared percent helpers.** *(no deps)*
   - Add `lib/queries/_percent.ts`.
   - Swap in the local copies at `assets-drilldown.ts:110-112`, `liabilities-drilldown.ts:159-166` and `net-worth-drilldown.ts:168-170`. The definitions are identical.
   - Add `tests/unit/lib/queries/_percent.test.ts`: zero denominator (`0` or `null`), rounding to 2 dp, negative numerator and negative denominator.
2. **Move `buildAssetPerformance` without changing it.** *(after 1; can run in parallel with 4)*
   - Move `assets-drilldown.ts:278-424` verbatim into `lib/queries/asset-performance.ts`. `getAssetPerformance` then returns `buildAssetPerformance(result.rows as AssetPerformanceRow[])`.
   - Add `tests/unit/lib/queries/asset-performance.test.ts`, which pins **today's** output (cases under Testing). Two of those assertions are labelled known-wrong: negative start gives -150, zero start gives `0`.
   - The integration test stays untouched and must still pass.
3. **Fix asset % Change.** *(after 2)*
   - In `asset-performance.ts`, switch the 4 sites to `pctOrNull(x, Math.abs(start))`.
   - In `assets-drilldown.ts`, make the 4 type fields `number | null`, and rewrite the `getAssetPerformance` docstring (`:243-247`) to state the semantics, the way the Liabilities docstring does.
   - In `asset-performance-table.tsx`, replace `signedPercent` with `formatPercentChange` at the 4 sites.
   - Flip the two known-wrong assertions, and the empty-input total (`0` becomes `null`).
   - Add jsdom cases to `asset-performance-table.test.tsx`.
   - Add a `CHANGELOG.md` `### Fixed` entry.
4. **Move `buildNetWorthDrivers` without changing it.** *(after 1; can run in parallel with 2–3)*
   - Move `net-worth-drilldown.ts:155-267` into `lib/queries/net-worth-drivers.ts`. `getNetWorthDrivers` then returns `buildNetWorthDrivers(rows)`.
   - Add `tests/unit/lib/queries/net-worth-drivers.test.ts`, which pins today's behavior.
   - `net-worth-drivers-table.tsx` stays unchanged.
5. **Docs.** *(after 1–4, or folded into each commit)*
   - Add `_percent.ts`, `asset-performance.ts` and `net-worth-drivers.ts` to `docs/project-structure.md:172-186`.

One PR on `test` → `master`, with one commit per step.

## Risks and mitigations

- **The move drifts from the original.** The integration suites (`assets-drilldown`, `net-worth-drilldown`, `liabilities-drilldown` for step 1) run unchanged, and the pinned unit tests land in the same commit as each move.
- **The `null` widening misses a consumer.** `npm run typecheck`; the grep found only the table and its test.
- **Float sums.** The pinned values are rounded percentages, so assert them exactly. Use `toBeCloseTo` for summed balances, as the integration tests already do.
- **Sort ties.** `Array.prototype.sort` is stable, so equal values keep row order (category → type → account id). Pin this so a future change that reorders tied rows fails a test.
- **A known rounding quirk.** `Math.round` rounds `.5` toward +∞, so -x.xx5 and +x.xx5 round asymmetrically. This is out of scope; don't pin values that land on it.
- **Rollback.** Each commit reverts on its own. Reverting step 3 alone brings back today's display; steps 1, 2 and 4 change no behavior.

## Testing strategy

**`buildAssetPerformance`** (unit, step 2 pins and step 3 flips):
- **Empty:** totals are 0, `categories: []`, `totalPercentChange` is `0` (becomes `null`).
- **Single point, end only (opened mid-range):** start 0, change = end, % is `0` (becomes `null`).
- **Single point, start only:** change = -start, -100%.
- **`dateFrom === dateTo`:** start equals end, change 0, 0%.
- **Negative start:** -100 → 50 gives % -150 (becomes +150). Negative to more negative gives a negative %. Positive to negative gives a negative %.
- **Aggregation:** 2 categories × 2 types × 2 accounts. Category = Σ type = Σ account for both values. Shares sum to about 100.
- **Interleaved row order** still groups correctly.
- **Type whose accounts net to 0:** `percentOfParent` is 0. A negative account inside a positive type gets a negative share.
- **Sorting:** `currentValue` descending at all three levels; ties stay stable.
- **Unparseable balances** (`""`, `"abc"`) become 0.

**`buildNetWorthDrivers`** (unit, pinned):
- **Empty:** `{ totalChange: 0, categories: [] }`.
- **Offsetting categories:** `totalChange` is 0, so every `percentOfTotal` is 0.
- **A type with change 0 but non-zero accounts:** `percentOfParent` is 0.
- **Signed contributions:** a paydown inside a category that grew its debt gets a negative `percentOfParent`, and the account contributions sum to 100.
- **Ordering:** types and accounts sort by |change| descending; categories keep row (SQL) order.
- Single point; unparseable balances become 0.

**jsdom** (`asset-performance-table.test.tsx`, step 3):
- `percentChange: null` renders `"—"`, with no `text-green-600`/`text-red-600` and no trend svg, at every level and in the footer.
- Negative start renders `+150.00%` in green with `lucide-trending-up`.

**Regression:**
- The full `test:integration` run covers all three query modules.
- `liability-performance-table` and the drivers-table jsdom suites must stay green.

| Acceptance criterion | Verified by |
|---|---|
| AC1: hierarchy build memoized; no recompute on unrelated re-render | Reinterpreted (your call). The table has no build to memoize; evidence under Current state. The real build is extracted and tested in step 4. Close with an issue comment. |
| AC2: pure function extracted, with edge-case unit tests | Steps 2 and 4 unit suites; integration suites unchanged and green. |
| AC3 (proposed): asset % Change has the right sign for a negative start and shows "—" for a zero start | Step 3 unit flips plus jsdom cases. |

**Verify commands**, from `app/`, with the stack up:

```bash
npm run test:unit && npm run test:jsdom && npm run test:integration
```

```bash
npm run typecheck && npm run lint && npm run check:changelog && npm run check:docs
```

**Live check:**
- Run a dev server on :3002 against `Finances_Test`, whose earliest balance is 2025-07-31.
- Open `/dashboard/assets?dateFrom=2025-07-01&dateTo=2025-08-31`. Every row has a zero start, so after step 3 the % Change column should read "—" throughout, and before it "0.00%".
- The default 30-day range must render the same as today.

## Documentation and handoff

**Developer-facing**
- Add the three modules to `docs/project-structure.md`.
- Add a head comment to each builder, saying why it is separate (unit-reachable, db-free) and stating the % Change semantics.
- Rewrite the `getAssetPerformance` docstring.

**Changelog**
- Steps 1, 2 and 4 are internal and get no entry, per CONTRIBUTING ("user-visible changes").
- Step 3 gets one `### Fixed` entry under `[Unreleased]`, roughly: *"Asset Performance % Change no longer shows a gain as a loss for an account that started the range overdrawn, and shows '—' instead of 0.00% for an account with no balance at the start of the range."* Link it to Issue #143.

**End-user training**
- No user guide covers the drilldown pages (checked `README.md` and `docs/`), so nothing becomes inaccurate.
- The changelog entry is the user-facing note. No new material is warranted for a fix that brings Assets in line with Liabilities.

**Maintainer handoff**
- Draft a short #143 comment recording the AC1 reinterpretation and its evidence. Post it only on your OK.
- #342 should extend `buildAssetPerformance` and its tests rather than the query.

## Open questions

1. **Should the zero-denominator share columns** (% of Parent / % of Total reading `0.00%` when a parent nets to 0, or when Net Worth Drivers' total change is 0) **also become "—"?**
   - Why it matters: it's the same class of display issue as % Change, but the columns hold shares, not changes, and they are in both the Liabilities and the Drivers tables.
   - Recommendation: leave them pinned now and open a follow-up issue if you want it.
   - Non-blocking.
2. **Should the asset and liability performance types and builders be unified** once step 3 makes them match?
   - Recommendation: a follow-up. Defer until #342, which will reshape the asset side anyway.
   - Non-blocking.
3. **Should step 1 (`_percent.ts`) also touch `liabilities-drilldown.ts`?** It's outside the issue's file list.
   - Recommendation: yes. It's a mechanical swap of an identical definition, covered by the existing Liabilities integration tests, and it stops a fourth and fifth copy.
   - Non-blocking. If you say no, the step shrinks to the asset and drivers modules.
