# Research: Invoicing Extension

**Feature**: 001-invoicing-extension
**Date**: 2026-07-02
**Phase**: 0 — Pre-design unknowns resolved

---

## 1. Module System — How Extensions Are Loaded

**Decision**: Use `nwidart/laravel-modules ^12.0.4` with the existing `extensions/` directory.

**Rationale**:
- `config/modules.php` maps `'modules' => base_path('extensions')` and `'namespace' => 'Extensions'`.
- `extensions/extensions_autoload.php` bootstraps each module's `vendor/autoload.php`.
- `modules_statuses.json` (currently `{}`) is the activation registry — enabling is done via `php artisan module:enable Invoicing`.
- The `app.ts` Inertia resolver already handles `Invoicing::PageName` convention, loading from `extensions/Invoicing/resources/js/Pages/`.
- `HandleInertiaRequests.php` already shares `has_invoicing_extension` computed from `Module::has('Invoicing') && Module::isEnabled('Invoicing')`.

**Conclusion**: Zero changes needed to the module loader; just scaffold the module correctly at `extensions/Invoicing/`.

---

## 2. PDF Generation

**Decision**: Use the existing **Gotenberg** service (headless-Chrome-based, HTML→PDF via a sidecar Docker container).

**Rationale**:
- `config/services.php` already configures `GOTENBERG_URL` / auth credentials.
- `TimeEntryController` already drives the full Gotenberg pattern: render a Blade template with `Blade::render()`, ship assets alongside it, and send via the `gotenberg/gotenberg-php` client.
- `app/Exceptions/Api/PdfRendererIsNotConfiguredException.php` and the guard `config('services.gotenberg.url') === null` are the established fallback pattern.
- No new PHP library is required; just a new Blade template under the module and a service class following the same pattern.

**Alternatives considered**:
- `barryvdh/laravel-dompdf` — not installed as a direct dependency; adding it would introduce an extra library for a feature that already has Gotenberg available.
- Browser print-to-PDF — acceptable fallback for v1 but poor UX; rejected in favour of the established pattern.

**Gotenberg local dev requirement**: `GOTENBERG_URL` must be set in `.env`. The existing `docker-compose.yml` should expose a Gotenberg service. If not present, the invoice PDF endpoint throws `PdfRendererIsNotConfiguredException` gracefully.

---

## 3. Money / Currency Storage

**Decision**: Store all monetary values as **integers (cents)**; display and calculate using the organization's configured `currency`.

**Rationale**:
- `TimeEntry.billable_rate` is `int|null` (cents per hour).
- `Organization.billable_rate` is `int|null` (cents).
- `Project.billable_rate` is `int|null` (cents).
- Consistent with existing codebase — no floating-point arithmetic in storage.
- `getOrganizationCurrencyString()` is the shared frontend helper for formatted display.

**Invoice-specific derived values**:
- `unit_price` (cents), `quantity` (decimal hours × 100 for 2dp precision, stored as `DECIMAL(10,2)`), `amount` = `unit_price × quantity / 100` (recomputed, never stored).
- `discount_amount` (cents, for fixed; or basis points 0–10000 for percentage).
- `tax_rate` (basis points, e.g., 1900 = 19%).
- `total` is always recomputed on-the-fly from stored fields, never persisted, to prevent drift.

---

## 4. Line Item Grouping Logic

**Decision**: Group by **(task_id, effective_billable_rate)** — each unique (task, rate) pair becomes one line item.

**Algorithm** (for invoice generation from time entries):
1. Query `TimeEntry` where `organization_id = ?`, `project_id = ?`, `start >= ?`, `start <= ?`, `billable = true`.
2. Group by `(task_id, billable_rate)`.
3. For each group: `description = task.name ?? project.name . ' (no task)'`, `quantity = SUM(duration_seconds) / 3600` (rounded to 2dp), `unit_price = billable_rate` (cents).
4. Sort groups by `task.name ASC, billable_rate ASC`.
5. If zero billable entries found, create invoice with no line items and return a warning flag so the UI can display the "No billable time entries" message.

**Rationale**: Decided by user in clarification Q4 (2026-07-02). Prevents revenue loss from rate averaging. Matches Detailed Reporting behaviour.

---

## 5. Reference Number Generation

**Decision**: `{PREFIX}-{YYYY}-{NNN}` — per-calendar-year sequence, prefix configurable in InvoiceSettings (default `INV`).

**Implementation strategy**:
- Store `reference_counter` as a DB column on `invoice_settings` (per organization per year) OR query `MAX(sequence_number)` per org per year at creation time.
- Use a DB-level advisory lock or `SELECT ... FOR UPDATE` on the settings row to prevent race conditions when two invoices are created concurrently.
- Sequence stored as `invoice_settings.current_year` (int, year) and `invoice_settings.current_sequence` (int).
- On new invoice: if `current_year ≠ YEAR(NOW())`, reset `current_sequence = 1` and update `current_year`; else increment `current_sequence`.
- Format: `sprintf('%s-%d-%03d', $prefix, $year, $seq)` → e.g., `INV-2026-014`.
- The generated reference is pre-filled but remains **editable** on the invoice detail page.

---

## 6. Frontend Architecture — Reuse Patterns

**Decision**: Use the following existing shared components/utilities without modification:

| Component/Utility | Path | Used for |
|---|---|---|
| `DateRangePicker` | `@/packages/ui/src/Input/DateRangePicker.vue` | Invoice creation date range |
| `AppLayout` | `@/Layouts/AppLayout.vue` | All module pages |
| `MainContainer` | `@/packages/ui/src/MainContainer.vue` | Page wrapper |
| `PageTitle` | `@/Components/Common/PageTitle.vue` | Page heading |
| `canViewInvoices()` | `@/utils/permissions.ts` | Nav guard (already exists) |
| `isInvoicingActivated()` | `@/utils/billing.ts` | Extension flag (already exists) |
| `@tanstack/vue-table` | - | Invoice list table |
| `@tanstack/vue-query` | - | API data fetching |
| `@tanstack/vue-form` | - | Invoice edit form |
| `getOrganizationCurrencyString()` | `@/utils/money.ts` | Currency display |

**Nav item**: Already exists in `AppLayout.vue` lines 253–257; it just needs the module enabled.

---

## 7. Testing Approach

**Decision**: Follow existing PHPUnit conventions for backend; Vitest for frontend units.

- **Backend unit tests**: `tests/Unit/` — calculation service (totals, discount, VAT, reference generation).
- **Backend feature tests**: `tests/Feature/` (or module-local `tests/`) — HTTP tests covering all endpoints with permission boundary assertions.
- **Frontend unit tests**: Vitest — invoice totals computation composable.
- **E2E**: Playwright test file `e2e/invoices.spec.ts` — create flow, list view, PDF download button.

---

## 8. Logo Storage

**Decision**: Store logo files on the `private` disk under `organizations/{organization_id}/invoice-logo/{filename}`.

**Rationale**: Matches the pattern used for exports (`'exports'` folder) and profile photos. Files are served via a signed URL or a dedicated download endpoint to prevent direct public access.

**Validation**: Max 2 MB, MIME types `image/png`, `image/jpeg`, `image/svg+xml`.

---

## Summary of Resolved Unknowns

| Unknown | Decision |
|---------|----------|
| Module loader | nwidart/laravel-modules, `extensions/Invoicing/` |
| PDF generation | Gotenberg (existing service) |
| Money storage | Integer cents; `DECIMAL(10,2)` for quantity |
| Line item grouping | Group by (task_id, billable_rate) |
| Reference format | `{PREFIX}-{YYYY}-{NNN}`, per-org per-year counter in InvoiceSettings |
| Frontend reuse | DateRangePicker, AppLayout, permissions helpers — all existing |
| Testing | PHPUnit + Vitest + Playwright (existing patterns) |
| Logo storage | Private disk, `organizations/{id}/invoice-logo/` |
