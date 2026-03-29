# Alpha Development History

This page documents the full development history of **Finance Stack** from its initial infrastructure work through the alpha release series (v0.1.0-alpha.1 – v0.1.0-alpha.5). It covers what was built in each release, the key implementation decisions made along the way, and the commit history behind each change.

---

## Table of Contents

- [Overview](#overview)
- [Pre-Alpha: Infrastructure Foundation](#pre-alpha-infrastructure-foundation)
- [v0.1.0-alpha.1 — Application Scaffold](#v010-alpha1--application-scaffold)
- [v0.1.0-alpha.2 — ORM, Docker, and UI Foundation](#v010-alpha2--orm-docker-and-ui-foundation)
- [v0.1.0-alpha.3 — Database Layer](#v010-alpha3--database-layer)
- [v0.1.0-alpha.4 — Transaction Entry](#v010-alpha4--transaction-entry)
- [v0.1.0-alpha.5 — Dashboard and Feature Buildout](#v010-alpha5--dashboard-and-feature-buildout)
- [Implementation Decisions](#implementation-decisions)
- [Commit History](#commit-history)

---

## Overview

Finance Stack started as a Docker Compose-based personal finance data warehouse centered on Metabase and Appsmith for visualization and data entry. The alpha phase replaced both of those third-party tools with a purpose-built Next.js application, built feature-by-feature over roughly four weeks in early 2026.

**Alpha progression at a glance:**

| Version | Date | Focus |
|---|---|---|
| Pre-alpha | 2025-02-27 – 2026-03-01 | Infrastructure hardening, test database |
| v0.1.0-alpha.1 | 2026-03-05 | Next.js scaffold |
| v0.1.0-alpha.2 | 2026-03-06 | Dockerization, Drizzle ORM, shadcn/ui + charting |
| v0.1.0-alpha.3 | 2026-03-07 | Database indexes and views |
| v0.1.0-alpha.4 | 2026-03-08 | Transaction form, server actions, balance history rebuild |
| v0.1.0-alpha.5 | 2026-03-11 – 2026-03-28 | All dashboard pages, account and category CRUD |

---

## Pre-Alpha: Infrastructure Foundation

**Dates:** 2025-02-27 – 2026-03-01

Before any application code was written, the Docker Compose stack underwent a hardening pass to make it production-safe and self-initializing on a fresh clone.

### 2025-02-27 — Security and reliability hardening

**Critical bug fix:** The Postgres volume mount was corrected from `/var/lib/postgresql/data` to `/var/lib/postgresql` to match the updated `PGDATA` directory in PostgreSQL 18.

**Tier 1 — Security:**
- All credentials moved to `.env` (`.env.example` added as a template)
- `restart: unless-stopped` added to all long-running services
- Metabase and Appsmith configured to wait for a healthy Postgres before starting
- All image tags pinned: `postgres:18.0`, `metabase:v0.58.8`, `appsmith-ee:v1.87`

**Tier 2 — Operations:**
- Healthchecks added to Metabase and Appsmith for accurate `docker compose ps` status
- Log rotation added (30 MB max per service) to prevent disk fills
- `init-db/01-create-databases.sh` added for self-initialization on first run
- Memory and CPU resource limits applied to all services

**Tier 3 — Developer experience:**
- Init-script moved behind `profiles: ["init"]` so it does not run on every `docker compose up`
- Init-script entrypoint hardened with `set -euo pipefail`, retry loop, and read-only mount
- `name: finance-stack` set for consistent container/volume naming
- Labels added to all services for filtering with `docker ps --filter`
- `.dockerignore` created

### 2026-03-01 — Test database and version-controlled schema

- `Finances_Test` database added for development and testing (same schema, sample data)
- `init-db/schema.sql` added — version-controlled DDL extracted from production via `pg_dump`
- `scripts/seed-test-data.sql` added — sample accounts and transactions
- `init-db/01-create-databases.sh` updated to create both databases and apply schema on first start

---

## v0.1.0-alpha.1 — Application Scaffold

**Date:** 2026-03-05 | **Issues:** [#17](../../issues/17)

The Next.js application was scaffolded in the `app/` subdirectory, establishing the project structure and all placeholder routes.

- Initialized Next.js 16 with TypeScript, Tailwind CSS v4, and App Router
- Configured `output: 'standalone'` in `next.config.ts` for Docker deployment
- Created placeholder routes: `/dashboard`, `/dashboard/accounting`, `/dashboard/work-expenses`, `/accounts`, `/accounts/new`, `/settings/categories`
- Added stub directories for Drizzle ORM (`lib/db/`) and shadcn/ui (`components/ui/`)
- Added `.env.local.example` template for the database connection string
- Dev server configured on port 3001 to avoid conflict with Metabase (port 3000)

---

## v0.1.0-alpha.2 — ORM, Docker, and UI Foundation

**Date:** 2026-03-06 | **Issues:** [#18](../../issues/18), [#19](../../issues/19), [#20](../../issues/20)

Three foundational capabilities were added in a single day: the app was containerized, an ORM was wired to the database, and the UI component and charting libraries were installed.

### Issue #18 — Dockerize Next.js application

- `app/Dockerfile` created with a three-stage build: `deps` → `build` → `runner` on `node:22-alpine`
- `finance-app` service added to `docker-compose.yml` (port 3001, 512 MB memory, 0.5 CPU)
- App connects to PostgreSQL via `DATABASE_URL` composed from existing `.env` credentials
- Health check at `GET /api/health` using `wget` (no curl install required)
- `app/.dockerignore` added to keep the build context lean

### Issue #19 — Set up Drizzle ORM with PostgreSQL connection

- Installed `drizzle-orm`, `pg`, `drizzle-kit`, and `@types/pg`
- Ran `drizzle-kit pull` to introspect the Finances database — generated typed schema for all 7 tables with relations
- `app/drizzle.config.ts` created for Drizzle Kit configuration
- Database connection implemented in `app/lib/db/index.ts` as a global `Pool` singleton (prevents hot-reload connection leaks)
- `/api/health` endpoint enhanced with a DB connectivity check (`SELECT 1`)
- npm scripts added: `db:pull`, `db:generate`, `db:migrate`

### Issue #20 — Install and configure shadcn/ui with charting libraries

- shadcn/ui initialized (base-nova style, neutral base color, CSS variables)
- Base components installed: Button, Input, Select, Card, Table, Calendar, Popover, Dialog, Tabs, Badge, Label
- shadcn/ui Charts (Recharts-based) installed for line, bar, and area charts
- `react-chartjs-2` and `chart.js` installed for gauge/doughnut charts
- `@tanstack/react-table` installed for sortable/filterable data tables
- `cn()` class merge utility implemented in `lib/utils.ts`
- `/test-ui` verification page created demoing all four libraries

---

## v0.1.0-alpha.3 — Database Layer

**Date:** 2026-03-07 | **Issues:** [#21](../../issues/21), [#22](../../issues/22), [#23](../../issues/23), [#24](../../issues/24)

All database-layer groundwork was laid: performance indexes and the three primary query views that the application pages would read from.

### Issue #21 — Add database indexes for query performance

- Secondary indexes on `transactions`: `transaction_date`, `(account_id, transaction_date)`, `transaction_category_id`, `transaction_type_id`
- Index on `account_balance_history.balance_date` for cross-account date-range queries
- All indexes included in `init-db/schema.sql` for fresh installs

### Issue #22 — Create `v_transactions_full` database view

- Full join across transactions, accounts, account types, account type categories, transaction types, transaction categories, and related accounts
- Serves as the primary data source for the transaction list, filters, and aggregations
- Applied to both `Finances` and `Finances_Test`; Drizzle ORM schema regenerated with typed `pgView` definition

### Issue #23 — Create `v_account_balances_current` database view

- Returns the latest cumulative balance per account with full account type and category hierarchy
- Serves as the data source for the accounts balance table page
- Applied to both databases; typed `pgView` definition added to Drizzle ORM schema

### Issue #24 — Create `v_daily_totals` database view

- Returns daily transaction totals grouped by transaction type
- Serves as the data source for income/expense/investment line charts on the Personal Accounting page
- Applied to both databases; Drizzle ORM schema regenerated with typed `pgView` definition

---

## v0.1.0-alpha.4 — Transaction Entry

**Date:** 2026-03-08 | **Issues:** [#25](../../issues/25), [#26](../../issues/26), [#27](../../issues/27), [#28](../../issues/28)

The first end-to-end user-facing feature: a transaction entry form backed by a server action that writes to the database and maintains balance history.

### Issue #25 — Move Metabase behind Docker Compose profile

- `profiles: ["bi"]` added to the Metabase service so it no longer starts by default
- Saves ~2 GB RAM during normal operation
- Start on demand: `docker compose --profile bi up metabase -d`
- Existing Metabase dashboards, metrics, and models preserved in `metabase_data` volume

### Issue #26 — Build transaction entry form page

- `/transactions/new` page created with full transaction entry form
- Form fields: description, date picker, currency amount, searchable dropdowns for account, related account, type, and category
- shadcn/ui Combobox installed (searchable select using `@base-ui/react` Combobox primitive)
- Reusable `DatePicker` component created (Popover + Calendar composition)
- Reusable `CurrencyInput` component created with `$` prefix and format-on-blur
- Zod validation schema added at `lib/validations/transaction.ts`
- Stub Server Action added (wired up in Issue #27)
- sonner installed for toast notifications; `<Toaster />` added to root layout
- Server Component page fetches form options via Drizzle and passes to the client form

### Issue #27 — Implement Server Action for transaction insertion

- Stub replaced with actual Drizzle insert wrapped in a Postgres transaction
- Validates via Zod, inserts into `transactions` table, then rebuilds balance history
- Calls `revalidatePath()` for `/dashboard` and `/accounts` after successful insert
- Returns field-level validation errors or a generic DB error message on failure
- Browser autocomplete disabled on description and amount fields

### Issue #28 — Implement per-account balance history rebuild

- `lib/queries/rebuild-balance.ts` created — scoped version of `UpdateAccountBalanceHistory.sql`
- Rebuilds balance history for a single account (~400 rows, <100 ms) instead of all accounts (~15 K rows)
- Parameterized raw SQL via Drizzle's `sql` template tag (same CTE logic as the full rebuild)
- Auto-triggers inside the Server Action after insert; also rebuilds the related account if present
- Full rebuild script preserved in `scripts/` for bulk operations

---

## v0.1.0-alpha.5 — Dashboard and Feature Buildout

**Dates:** 2026-03-11 – 2026-03-28 | **Issues:** [#29](../../issues/29), [#30](../../issues/30), [#31](../../issues/31), [#33](../../issues/33), [#34](../../issues/34), [#35](../../issues/35), [#36](../../issues/36), [#37](../../issues/37), [#60](../../issues/60), [#69](../../issues/69)

The largest release. Virtually every visible feature was built in this phase: all five dashboard tabs, account and category CRUD, and the removal of Appsmith.

### 2026-03-11 — Dashboard tab framework and transaction filters (Issue #60)

**Integrate transaction form and list as dashboard tab:**
- Dashboard redesigned with 5 URL-based tabs: Summary, Personal Accounting, Transactions, Accounts, Work Expenses
- Transactions tab integrates the entry form with a recent transactions list on a single page
- Transaction list auto-refreshes after form submission via `revalidatePath`
- Shared query functions extracted to `lib/queries/transactions.ts`
- `TransactionForm` moved to `components/transactions/transaction-form.tsx`
- Server action moved to `lib/actions/transaction.ts`
- `TransactionList` component created using shadcn Table with currency formatting
- Tab navigation uses `usePathname` + `useRouter` synced to sub-routes

**Add filters to transaction list:**
- Server-side filtering via URL search params (bookmarkable)
- Filter controls: date range, description (multi-select), amount, account, type, category
- `getFilteredTransactions()` and `getUniqueDescriptions()` added to `lib/queries/transactions.ts`
- `TransactionFilters` client component created
- "Clear All" button resets all filters; empty state distinguishes filtered vs. unfiltered

### 2026-03-12 — Transaction page layout improvements (Issue #60)

**Side-by-side layout redesign:**
- Transaction form moved to a compact sidebar widget (~1/3 width) on the right
- Filters + transaction table take ~2/3 on the left
- Form uses single-column layout with Date+Amount and Type+Category in 2-col grids
- Responsive: stacks vertically below `lg` breakpoint

**Date Range Picker with Quick Select:**
- Two separate DatePicker filters replaced with a single `DateRangePicker` component
- Quick Select builder: compose a range from Last/This + number + Days/Weeks/Months/Years
- Two-month range calendar for custom date selection
- Manual date input fields below the calendar
- Reusable `DateRangePicker` at `components/ui/date-range-picker.tsx`

**Sortable table columns:**
- All 6 columns sortable: Date, Description, Amount, Account, Type, Category
- Server-side sorting via `sortBy` and `sortDir` URL search params with dynamic Drizzle `ORDER BY`
- Sort indicator arrows on active column; neutral icon on inactive columns

**Filter alignment fix:**
- `FilterSlot` wrapper component added for consistent label + control vertical alignment

### 2026-03-13 — Net worth dashboard and Appsmith removal (Issues #29, #37)

**Net worth summary dashboard (Issue #29):**
- `/dashboard` Summary tab built, replacing Metabase's Summary view
- Two-section layout: Key Performance Metrics (top) and Historical Trends (bottom)
- Net Worth headline computed from today's `cumulative_balance` snapshot, excluding Restricted Asset category
- 3 KPI gauge badges: Assets per $ of Debt, % Owned Assets, Equity per $ of Debt
- Custom SVG semicircular gauges with color-coded range segments and triangle pointers
- Client-side-only SVG rendering to avoid SSR/client hydration mismatches
- 3 time-series line charts (Recharts): Net Worth, Total Assets, Total Liabilities
- Full-precision currency tooltips with compact Y-axis labels (`$292K`)
- Auto-scaling Y-axis domain to match plotted data range
- Date range filter defaults to last 30 days with URL search params for server-side re-render
- `lib/queries/dashboard.ts` created, querying `account_balance_history` with `account_type_category_id` classification matching Metabase formulas

**Appsmith removal (Issue #37):**
- Appsmith service removed from the stack (~3 GB memory saved)

### 2026-03-15 — Accounts balance sheet and transaction table improvements (Issues #30, #31)

**Accounts balance sheet page (Issue #30):**
- Placeholder Accounts tab replaced with a visual balance sheet layout
- Two-column side-by-side cards: Assets on the left, Liabilities on the right
- Card footers (Total Assets / Total Liabilities) pinned to the bottom so totals always align
- Three-level collapsible hierarchy: Account Type Category → Account Type → individual accounts
- All rows collapsed by default; Expand All / Collapse All buttons per card
- Only open accounts shown (closed accounts excluded)
- `amountColorClass(value)` helper exported from `accounts-table.tsx`: green for positive, red for negative
- New query at `lib/queries/accounts.ts` using `ROLLUP` aggregation on `v_account_balances_current`

**Transaction page improvements (Issue #31):**
- Transaction list and "New Transaction" form wrapped in `Card` components
- Server-side pagination via `page` and `pageSize` URL params (default 25 per page)
- `buildWhereClause` and `getFilteredTransactionsCount` query added; Previous/Next controls with page count
- Page resets to 1 on filter or sort changes
- Column visibility toggle via Popover with checkboxes; persists to `localStorage` (`txn-visible-columns`)
- Minimum 1 column always visible
- `TransactionList` refactored to use a `COLUMNS` definition array for data-driven rendering

### 2026-03-16 — Remove standalone transaction pages (Issue #69)

- Standalone `/transactions` (placeholder) and `/transactions/new` (standalone form) pages deleted
- All transaction functionality remains available via `/dashboard/transactions`
- No shared components, server actions, queries, or npm dependencies were affected

### 2026-03-20 — Personal Accounting dashboard (Issue #33)

- Personal Accounting tab built with interactive filters, time-series chart, expense category breakdown, and KPI cards
- 5 server-side queries run in parallel: time series, period totals, to-date comparison, category breakdown, 12-month rolling averages
- Filters: date range, description, account, category (all multi-select), and time grouping (11 options including day-of-week, month-of-year, etc.)
- All filter state in URL search params for shareable/bookmarkable views
- Time-series area chart (Chart.js) with toggleable legend and smart date formatting per grouping type
- Donut chart showing top 10 expense categories with "Other" rollup and center total label
- 9 KPI cards across 3 columns (Income, Expenses, Investments): to-date totals, period totals, 12-month averages
- Color-coded change indicators based on metric direction (up = good for income, down = good for expenses)
- Chip overflow on multi-select filters: max 2 chips shown with "+N more" badge and hover tooltip
- `lib/queries/accounting.ts` created with raw SQL for `generate_series`, `date_trunc`, and `EXTRACT`

### 2026-03-21 — Work Expenses dashboard (Issue #34)

- Work Expenses tab built, replacing Metabase's Work Expenses view
- 4 KPI cards: Total Work Expenses, Total Work Expense Reimbursement, Net Unreimbursed, Reimbursement Rate (%)
- "Expenses vs Reimbursements Over Time" grouped bar chart with toggleable legend (Recharts `BarChart`)
- "Work Expenses by Category" donut chart reusing `ExpensesCategoryChart` with new optional `title` prop
- Date range filter (default last 30 days) with URL search params
- `DashboardDateRangeFilter` made reusable across pages via new `basePath` prop
- `lib/queries/work-expenses.ts` created with period totals, time series (`generate_series` gap filling), and category breakdown
- `components/charts/work-expenses-chart.tsx` created
- Work expense and reimbursement seed data added (6 expenses + 4 reimbursements, Jul–Sep 2024)

### 2026-03-22 — Account CRUD pages and grouped accounts view (Issue #35)

- `/accounts/new` and `/accounts/[id]/edit` pages built with full create, update, and delete support
- Account form with combobox type selector, date pickers, currency input for initial balance, and Zod validation
- Delete confirmation dialog that prevents deletion of accounts with transactions
- Server actions at `lib/actions/account.ts`: create (with opening balance transaction), update, and delete
- `/accounts` page reorganized from flat table to a grouped card layout
- Cards grouped by Account Type Category, with sub-sections per Account Type
- Two visual group sections: Assets (2×2 grid) and Liabilities (stacked)
- All cards uniform height with scrollable content overflow
- Per-type `+` icon links to `/accounts/new?typeId=X` with the Account Type combobox pre-selected
- Page uses 75% viewport width for the 3-column layout

### 2026-03-28 — Category and type management (Issue #36)

- `/settings/categories` built with full CRUD for all four reference-data tables: transaction categories, transaction types, account types, and account type categories
- 2×2 card grid layout matching the Accounts page style
- Add/edit via modal dialogs; delete via confirmation dialog with in-use guard
- Account Types card shows types nested under their parent category with collapse/expand per group
- Server actions at `lib/actions/categories.ts`; queries at `lib/queries/categories.ts`; Zod validation at `lib/validations/categories.ts`
- Delete blocked with error message if the entity is referenced by existing transactions or accounts
- Revalidates `/dashboard/transactions` and `/accounts/new` dropdowns after any mutation

---

## Implementation Decisions

### Why Next.js App Router with Server Components?

The application uses React Server Components by default throughout the App Router, fetching data directly from PostgreSQL via Drizzle in each page component. This avoids a separate API layer and keeps data-fetching co-located with the UI. Client components are used only where interactivity is required (forms, charts, filters, comboboxes). Server Actions replace traditional API routes for mutations, which allows forms to submit directly to server-side logic with Zod validation and Drizzle inserts in the same call.

### Why Drizzle ORM?

Drizzle was chosen for its TypeScript-first design and lightweight footprint. `drizzle-kit pull` introspects the existing PostgreSQL schema and generates typed table definitions, meaning the ORM schema stays in sync with the actual database without manual maintenance. For complex queries (balance history rebuilds, `generate_series` gap filling, `ROLLUP` aggregations), raw SQL is used via Drizzle's `sql` template tag rather than forcing everything through the query builder.

### Why shadcn/ui?

shadcn/ui provides accessible, unstyled-by-default components that are copied into the project rather than installed as an opaque dependency. This allows full customization without fighting the library. The Sidebar, DateRangePicker, Combobox, and Dialog components in particular were all built or extended from shadcn primitives.

### Two charting libraries

Chart.js (via `react-chartjs-2`) is used for the time-series area chart and donut chart on the Personal Accounting page. Recharts is used for the Net Worth line charts, the Work Expenses bar chart, and the dashboard's historical trend charts. The two libraries were retained side-by-side rather than consolidating because Chart.js provides better control over the specific customizations needed for the accounting chart (smart date axis formatting, toggleable legend behavior), while Recharts integrates more naturally with shadcn/ui's chart primitives for the simpler time-series views.

### Per-account balance history rebuild

`account_balance_history` stores a daily cumulative balance snapshot for every account, which is what powers all historical trend charts. Rather than rebuilding the full table (~15 K rows across all accounts) after every transaction insert, `lib/queries/rebuild-balance.ts` rebuilds only the affected account(s) (~400 rows, <100 ms). The full rebuild script is preserved in `scripts/` for bulk operations (e.g. after importing historical data).

### Server-side filtering and sorting via URL search params

All filter and sort state for the Transactions tab, the Personal Accounting tab, and the Work Expenses tab is stored in URL search params. This means filtered views are shareable and bookmarkable, and the server fetches only the relevant data on each request rather than loading everything and filtering client-side. Page, sort direction, and date ranges all round-trip through the URL.

### Metabase and Appsmith lifecycle

Metabase was moved behind `profiles: ["bi"]` early in the alpha phase (Issue #25) to avoid consuming ~2 GB RAM during regular development. Appsmith was removed entirely in Issue #37 (~3 GB memory saved) once the transaction entry form it served was implemented in Next.js. Metabase remains in the stack as an optional analytics layer for ad-hoc queries and BI dashboards.

### Route groups for navigation layout

Next.js route groups (`(landing)/` and `(app)/`) are used to apply different layouts to different parts of the app without affecting URL structure. The landing page at `/` has no sidebar; everything under `(app)/` (dashboard, accounts, settings) gets the `SidebarProvider` + `AppSidebar` + `SidebarInset` shell. This avoids conditionally rendering the sidebar in a single root layout and keeps layout concerns cleanly separated.

### Appsmith → `/transactions/new` → dashboard tab migration

Transaction entry went through three stages during the alpha: it started in Appsmith (external tool), was rebuilt as a standalone `/transactions/new` page (Issue #26), then moved into the dashboard as the Transactions tab (Issue #60). The standalone page was deleted in Issue #69 once the dashboard tab was the canonical home for transaction entry. No shared components, server actions, or queries needed to change at that step — the cleanup was purely removing the now-redundant page file.

---

## Commit History

Commits are listed from oldest to newest within each release grouping.

### Pre-Alpha

| Commit | Message |
|---|---|
| `2208ce6` | Initial commit |
| `434ccf9` | Updating README and adding comments to YAML |
| `a3526f5` | Issue #2 |
| `2d42bd2` | Issue #3 |
| `9cba70a` | Issue #4 |
| `41a299d` | Issue #5 |
| `f00a587` | Issue #14 |
| `41d50b7` | Issue #14 |
| `b77d40f` | Issue #13 |
| `90a3d22` | Issue #12 |
| `e9199d2` | Issue #8 |
| `9b53a4b` | Issue #16, Issue #39 |
| `d96f524` | README update |

### v0.1.0-alpha.1

| Commit | Message |
|---|---|
| `25c7c02` | Issue #17 |
| `357c8f8` | Next.js 16.1.6 scaffolded in app/ with all Issue #17 requirements |

### v0.1.0-alpha.2

| Commit | Message |
|---|---|
| `3b53181` | Issue #18 |
| `28c78d6` | Issue #18 — Add finance-app to docker-compose.yml |
| `29620c1` | Issue #19 |
| `3fc974e` | Issue #19 |
| `d10cfba` | Issue #19 — Add Drizzle ORM for PostgreSQL connection |
| `9bc1e61` | Issue #20 |
| `fdb11d7` | Issue #20 |
| `e40e19f` | Updating version tag |
| `0ef6304` | Updating version tag (#49) |

### v0.1.0-alpha.3

| Commit | Message |
|---|---|
| `1e55125` | Issue #21 |
| `0829029` | Issue #21 — Add Secondary Indexes to Transactions and Balance History (#50) |
| `794e6d8` | Issue #22 |
| `990e419` | Issue #22 — Create v_transactions_full database view |
| `c886853` | Issue #23 |
| `ff01e57` | Issue #23 — Create v_account_balances_current database view |
| `f239990` | Issue #24 |
| `f9753d6` | Issue #24 — Create v_daily_totals Database View |

### v0.1.0-alpha.4

| Commit | Message |
|---|---|
| `189fb2b` | Issue #25 |
| `a33155d` | Issue #25 — Move Metabase service behind Docker Compose profile |
| `3f53733` | Issues #26 and #55 |
| `f26ed4e` | Issues #26 and #55 — Build transaction entry form page (/transactions/new) |
| `ce41dbc` | Issue #27 and #28 |
| `b3c1e3d` | Issue #27 and #28 |
| `27e00f5` | Issues #27 and #28 |
| `0bc6bc3` | Issue #27 and #28 |
| `9d140d0` | Updating version tag |
| `9a653ba` | Updating version tag & README.md (#59) |

### v0.1.0-alpha.5

| Commit | Message |
|---|---|
| `a0347ad` | Issue #29 |
| `906f7ed` | Issue #29 |
| `b28d2bc` | Issue #30 |
| `aee7f10` | Issue #30 |
| `bd3a722` | Issue #31 |
| `48c37cb` | Issue #31 |
| `ebde4f8` | Issue #69 |
| `643809b` | Issue #69 |
| `ee48997` | Issue #33 |
| `8e4fa1c` | Issue #33 |
| `14419e0` | Create "public" folder during build |
| `253ebad` | Create "public" folder during build |
| `90f7bd8` | Issue #34 |
| `4995d76` | Issue #34 |
| `94f1063` | Issue #35 |
| `be7eaca` | Issue #35 |
| `7334261` | Issue #36 |
| `519f567` | Issue #36 |
| `363a7df` | Issue #37 |
| `4f4a93b` | Issue #37 |
| `7b1b36a` | Remove Appsmith |
| `0394190` | Issue #60 |
| `bfe62b3` | Issue #60 |
| `7252695` | Update to v0.1.0-alpha.5 |
| `1f2de0e` | Update to v0.1.0-alpha.5 |

### Towards v0.1.0

| Commit | Message |
|---|---|
| `fcd26a1` | Implement unified layout |
| `9aa2ee9` | Implement unified layout (#78) |
