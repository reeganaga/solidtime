# Tasks: Invoicing Extension

**Feature**: 001-invoicing-extension
**Created**: 2026-07-02
**Spec**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md) | **Data Model**: [data-model.md](data-model.md) | **Contracts**: [contracts/api.md](contracts/api.md)

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel with other [P] tasks in the same phase (different files, no shared dependencies)
- **[Story]**: User story this task belongs to (US1–US6)
- All paths are relative to repository root

---

## Phase 1: Setup (Module Scaffold)

**Purpose**: Create the `extensions/Invoicing/` module skeleton so nwidart/laravel-modules can discover, boot, and route the extension.

- [ ] T001 Create `extensions/Invoicing/module.json` with name `Invoicing`, namespace `Extensions\\Invoicing`, alias `invoicing`
- [ ] T002 Create `extensions/Invoicing/composer.json` with autoload PSR-4 `Extensions\\Invoicing\\` → `app/`
- [ ] T003 [P] Create `extensions/Invoicing/package.json` (empty devDependencies; mirrors root package.json scripts convention)
- [ ] T004 [P] Create `extensions/Invoicing/vite.config.js` inheriting root Vite config for module asset compilation
- [ ] T005 Create `extensions/Invoicing/app/Providers/InvoicingServiceProvider.php` registering routes, migrations, and views
- [ ] T006 Create empty `extensions/Invoicing/routes/api.php` (placeholder; routes added in later phases)
- [ ] T007 Enable module via `php artisan module:enable Invoicing` and confirm `modules_statuses.json` updated

**Checkpoint**: `php artisan module:list` shows `Invoicing` as enabled; no errors on `php artisan route:list`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Database schema, base models, and pure-logic services that every user story depends on.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T008 Create migration `extensions/Invoicing/database/migrations/2026_07_02_000001_create_invoice_settings_table.php` per data-model.md InvoiceSettings schema
- [ ] T009 [P] Create migration `extensions/Invoicing/database/migrations/2026_07_02_000002_create_invoices_table.php` per data-model.md Invoice schema (all columns, indexes, FK to organizations + clients)
- [ ] T010 [P] Create migration `extensions/Invoicing/database/migrations/2026_07_02_000003_create_invoice_line_items_table.php` per data-model.md InvoiceLineItem schema (FK to invoices, CASCADE delete)
- [ ] T011 Run `php artisan module:migrate Invoicing` and confirm tables created
- [ ] T012 Create `extensions/Invoicing/app/Models/InvoiceSettings.php` with fillable, casts (tax_rate_default as int, e_invoicing_enabled as bool), and `belongsTo(Organization)` relationship
- [ ] T013 [P] Create `extensions/Invoicing/app/Models/Invoice.php` with fillable, casts (status as enum, tax_rate/discount_amount as int, issue_date/due_at/paid_date as date), `belongsTo(Organization)`, `belongsTo(Client)`, `hasMany(InvoiceLineItem)` relationships, and `getComputedTotalsAttribute()` appended via InvoiceTotalCalculator
- [ ] T014 [P] Create `extensions/Invoicing/app/Models/InvoiceLineItem.php` with fillable, casts (unit_price as int, quantity as decimal string), and `belongsTo(Invoice)` relationship
- [ ] T015 Create `extensions/Invoicing/app/Services/InvoiceTotalCalculator.php` implementing `calculate(Invoice $invoice): array` returning `subtotal`, `discount_value`, `tax_amount`, `total` (all in cents, integer math only)
- [ ] T016 [P] Write `extensions/Invoicing/tests/Unit/InvoiceTotalCalculatorTest.php` covering: no discount no VAT, fixed discount, percentage discount, VAT only, discount + VAT, discount capped at subtotal, tax_rate 0 treated as no VAT
- [ ] T017 Create `extensions/Invoicing/app/Services/ReferenceGenerator.php` implementing `next(Organization $organization): string` using `SELECT ... FOR UPDATE` on invoice_settings row, per-year counter reset, formatted as `{PREFIX}-{YYYY}-{NNN}`
- [ ] T018 [P] Write `extensions/Invoicing/tests/Unit/ReferenceGeneratorTest.php` covering: first invoice of year, sequential increment, year rollover resets to 001, custom prefix, 3-digit zero-padding

**Checkpoint**: All unit tests pass (`php artisan test --filter InvoiceTotalCalculator` and `ReferenceGenerator`); no TS/PHP errors

---

## Phase 3: User Story 1 – Browse and Manage Invoice List (Priority: P1) 🎯 MVP Start

**Goal**: Authenticated owners/admins can navigate to `/invoices` and see all organization invoices (or an empty state). The sidebar nav item is live.

**Independent Test**: `GET /api/v1/organizations/{org}/invoices` returns 200 with paginated data for admin; 403 for member. `/invoices` page renders with empty state and "New Invoice" button.

### Tests for User Story 1

- [ ] T019 [P] [US1] Write `InvoiceControllerTest::test_index_*` in `extensions/Invoicing/tests/Feature/InvoiceControllerTest.php`: returns 200 + paginated invoices for owner/admin, returns 403 for member/employee, scopes to correct organization, supports `filter[status]` and `filter[client_id]` params

### Implementation for User Story 1

- [ ] T020 [P] [US1] Create `extensions/Invoicing/app/Http/Resources/InvoiceResource.php` with all list-view fields: id, reference, status, issue_date, due_at, paid_date, seller_name, buyer_name, currency, tax_rate, discount_type, discount_amount, and computed subtotal/tax_amount/total via InvoiceTotalCalculator
- [ ] T021 [US1] Implement `InvoiceController::index` in `extensions/Invoicing/app/Http/Controllers/InvoiceController.php` with `checkPermission($org, 'invoices:view')`, org-scoped query, optional status/client_id filters, and paginated InvoiceResource response
- [ ] T022 [US1] Register `GET /v1/organizations/{organization}/invoices` route in `extensions/Invoicing/routes/api.php` under `auth:api` + `verified` middleware
- [ ] T023 [US1] Create `extensions/Invoicing/resources/js/Pages/Invoices/Index.vue` with AppLayout wrapper, PageTitle, `@tanstack/vue-table` invoice list (columns: Reference, Client, Issue Date, Due Date, Total, Status badge), empty-state panel, and "New Invoice" button placeholder

**Checkpoint**: `GET /api/v1/organizations/{org}/invoices` returns correct data; `/invoices` page renders with nav item visible in sidebar; permission tests pass

---

## Phase 4: User Story 2 – Generate Invoice from Tracked Time (Priority: P1)

**Goal**: Owners/admins can open "New Invoice", pick client + project + date range, and have an invoice created with line items auto-populated from billable time entries (grouped by task+rate). On success they are redirected to the invoice detail page.

**Independent Test**: Posting to `POST /invoices` with client_id, project_id, billing_period_start/end creates an invoice with line items aggregated by (task, billable_rate). Posting without billable entries returns the invoice with `has_no_billable_entries: true`.

### Tests for User Story 2

- [ ] T024 [P] [US2] Write `extensions/Invoicing/tests/Unit/LineItemGeneratorTest.php`: groups by (task_id, billable_rate), correct quantity sum in hours (2dp), deleted task falls back to `{project_name} (no task)`, zero billable entries returns empty array + `has_no_billable_entries: true`, non-billable entries are excluded
- [ ] T025 [P] [US2] Write `InvoiceControllerTest::test_store_*`: creates invoice + line items from time entries, returns 201 + DetailedInvoiceResource, reference is auto-generated, scoped to organization, returns 403 for member

### Implementation for User Story 2

- [ ] T026 [US2] Create `extensions/Invoicing/app/Services/LineItemGenerator.php` querying `time_entries` where org=?, project=?, start/end range, billable=true; grouping by (task_id, billable_rate); returning array of line item data sorted task name ASC, rate ASC
- [ ] T027 [P] [US2] Create `extensions/Invoicing/app/Http/Requests/InvoiceStoreRequest.php` validating all invoice creation fields per contracts/api.md (client_id, project_id optional; billing_period_start/end optional; seller/buyer fields optional; issue_date defaults to today)
- [ ] T028 [P] [US2] Create `extensions/Invoicing/app/Http/Resources/InvoiceLineItemResource.php` with id, invoice_id, name, description, unit_price, quantity, order_index, created_at, updated_at
- [ ] T029 [P] [US2] Create `extensions/Invoicing/app/Http/Resources/DetailedInvoiceResource.php` extending InvoiceResource with `entries` (InvoiceLineItemResource collection), `has_no_billable_entries` (not stored, passed from controller), and all computed totals
- [ ] T030 [US2] Implement `InvoiceController::store` in `extensions/Invoicing/app/Http/Controllers/InvoiceController.php`: checkPermission `invoices:create`, pre-fill seller fields from InvoiceSettings defaults, call ReferenceGenerator for reference, optionally call LineItemGenerator if project_id + date range provided, persist Invoice + InvoiceLineItems in DB transaction, return 201 + DetailedInvoiceResource
- [ ] T031 [US2] Register `POST /v1/organizations/{organization}/invoices` route in `extensions/Invoicing/routes/api.php`
- [ ] T032 [US2] Add "New Invoice" dialog to `extensions/Invoicing/resources/js/Pages/Invoices/Index.vue`: Client combobox (existing ClientCombobox or select), Project dropdown filtered by selected client, DateRangePicker from `@/packages/ui/src/Input/DateRangePicker.vue`, "Generate" button calling `POST /invoices` API; on success redirect to `/invoices/{id}`

**Checkpoint**: Create invoice via dialog → redirected to invoice detail page; line items populated from time entries; unit and feature tests pass

---

## Phase 5: User Story 3 – View and Edit an Invoice (Priority: P1)

**Goal**: The invoice detail/edit page shows all invoice fields (branding, FROM/BILL TO, dates, line items table, discount, VAT, notes/footer) and persists all changes via an explicit Save button. Totals recalculate in real time.

**Independent Test**: `GET /invoices` + `PUT /invoices/{id}` round-trips correctly. Invoice detail page renders all sections; editing a line item updates the running total preview before Save; clicking Save persists and confirms.

### Tests for User Story 3

- [ ] T033 [P] [US3] Write `InvoiceControllerTest::test_show_*` and `test_update_*`: show returns DetailedInvoiceResource, update persists all fields + line items (upsert by id, delete removed entries), 403 for member, tenant isolation (cannot show/update another org's invoice)
- [ ] T034 [P] [US3] Write `extensions/Invoicing/resources/js/composables/useInvoiceTotals.test.ts` (Vitest): subtotal from line items, no discount, fixed discount, percentage discount, VAT, combined discount+VAT, VAT 0 shows no VAT line

### Implementation for User Story 3

- [ ] T035 [P] [US3] Create `extensions/Invoicing/app/Http/Requests/InvoiceUpdateRequest.php` validating all update fields per contracts/api.md including `entries` array (upsert semantics: id optional, name required, unit_price/quantity required, order_index required)
- [ ] T036 [US3] Implement `InvoiceController::show` and `InvoiceController::update` in `extensions/Invoicing/app/Http/Controllers/InvoiceController.php`: show returns DetailedInvoiceResource; update persists invoice fields, upserts/deletes line items by id in DB transaction, returns updated DetailedInvoiceResource
- [ ] T037 [US3] Register `GET /v1/organizations/{organization}/invoices/{invoice}` and `PUT /v1/organizations/{organization}/invoices/{invoice}` routes in `extensions/Invoicing/routes/api.php`
- [ ] T038 [US3] Create `extensions/Invoicing/resources/js/composables/useInvoiceTotals.ts` computing subtotal, discount_value, tax_amount, total as computed refs from reactive line items + discount/tax_rate fields (integer cents; no floating-point arithmetic)
- [ ] T039 [US3] Create `extensions/Invoicing/resources/js/Pages/Invoices/Show.vue` with: Header section (logo or seller name left, reference + status badge right), FROM block (seller fields), BILL TO block (buyer fields), Issued/Due date inputs, line items table (Description/QTY/Rate/Amount columns, add/edit/delete/reorder rows), Totals section (subtotal, optional discount row, optional VAT row, total) using useInvoiceTotals for real-time preview, Notes textarea, Footer textarea, explicit Save button, unsaved-changes indicator
- [ ] T040 [US3] Wire `Show.vue` Save button to `PUT /invoices/{id}` API; show loading state; display success/error toast on completion

**Checkpoint**: Edit any field → totals preview updates live; click Save → changes persisted; refresh page → changes retained; all feature + Vitest tests pass

---

## Phase 6: User Story 4 – Manage Invoice Status (Priority: P2)

**Goal**: Owners/admins can change invoice status (Draft / Sent / Paid / Cancelled) and set a paid date. All fields remain editable at every status. Status badge reflects current state throughout.

**Independent Test**: New invoice status is `draft`. Updating via PUT with `status: "sent"` changes badge. Updating with `status: "paid"` + `paid_date` stores both. Editing any other field while status is Paid succeeds.

### Tests for User Story 4

- [ ] T041 [P] [US4] Extend `InvoiceControllerTest` with `test_update_status_*`: draft→sent, sent→paid with paid_date, any→cancelled, update other fields while paid still persists (all-editable rule), invalid status value returns 422

### Implementation for User Story 4

- [ ] T042 [US4] Extend `InvoiceUpdateRequest` to validate `status` as nullable enum (`draft`, `sent`, `paid`, `cancelled`) and `paid_date` as nullable date (no additional business-rule locking — all statuses are fully mutable)
- [ ] T043 [US4] Add status selector dropdown and paid date field to `extensions/Invoicing/resources/js/Pages/Invoices/Show.vue` (part of the Save form; status change is part of explicit Save, not a separate action)
- [ ] T044 [US4] Update InvoiceResource / DetailedInvoiceResource to include `paid_date` in all responses

**Checkpoint**: Status transitions work end-to-end; invoice remains fully editable at all statuses; status badge reflects current value

---

## Phase 7: User Story 5 – Download Invoice as PDF (Priority: P2)

**Goal**: Owners/admins can download any invoice as a pixel-faithful PDF via Gotenberg. Clicking "Download PDF" generates the file and triggers a browser download.

**Independent Test**: `POST /invoices/{id}/download` returns a `download_link`. Requesting with Gotenberg unavailable returns `{ error: true, key: "pdf_renderer_is_not_configured" }`.

### Tests for User Story 5

- [ ] T045 [P] [US5] Write `extensions/Invoicing/tests/Feature/InvoiceDownloadControllerTest.php`: successful download returns 200 + download_link, Gotenberg unavailable returns 400 with correct key, 403 for member lacking `invoices:download` permission, tenant isolation

### Implementation for User Story 5

- [ ] T046 [US5] Create `extensions/Invoicing/resources/views/invoice-pdf.blade.php` Blade template matching the mockup layout: header with logo or seller name, reference + status, FROM/BILL TO columns, issue/due dates, line items table (Description / QTY / Rate / Amount), totals section (subtotal, optional discount, optional VAT, total), notes/footer area; styled with inline CSS (no Tailwind — Gotenberg renders raw HTML)
- [ ] T047 [US5] Create `extensions/Invoicing/app/Http/Controllers/InvoiceDownloadController.php` following the exact Gotenberg pattern from `TimeEntryController`: check `config('services.gotenberg.url')`, render Blade template with invoice data, call `Gotenberg::chromium()->pdf()`, store to private disk, return signed download_link; log error on Gotenberg failure with invoice_id + organization_id
- [ ] T048 [US5] Register `POST /v1/organizations/{organization}/invoices/{invoice}/download` route in `extensions/Invoicing/routes/api.php` (permission: `invoices:download`)
- [ ] T049 [US5] Add "Download PDF" button to `extensions/Invoicing/resources/js/Pages/Invoices/Show.vue` calling `POST /invoices/{id}/download` then `window.location.href = download_link`; show loading state; show error toast if PDF renderer not configured

**Checkpoint**: Download PDF flow works end-to-end with Gotenberg; graceful error when Gotenberg absent; PDF layout matches mockup; feature tests pass

---

## Phase 8: User Story 6 – Organization-Wide Invoice Settings (Priority: P3)

**Goal**: Organization owners can configure default seller info, reference prefix, and logo in a dedicated Invoice Settings page. New invoices pre-fill FROM block from these defaults.

**Independent Test**: `GET /invoice-settings` returns current defaults. `PUT /invoice-settings` saves. `POST /invoice-settings/logo` stores logo file. New invoice created after setting seller_name uses that as default FROM name.

### Tests for User Story 6

- [ ] T050 [P] [US6] Write `extensions/Invoicing/tests/Feature/InvoiceSettingsControllerTest.php`: GET returns 200 (or 404 if not yet set), PUT creates/updates (upsert), POST logo validates MIME + size returns logo_url, DELETE logo removes file, 403 for non-owner role, tenant isolation

### Implementation for User Story 6

- [ ] T051 [P] [US6] Create `extensions/Invoicing/app/Http/Requests/InvoiceSettingsUpdateRequest.php` validating all InvoiceSettings fields per data-model.md validation rules (reference_prefix: max 16, alphanumeric+hyphens; tax_rate_default: nullable 0–10000)
- [ ] T052 [P] [US6] Create `extensions/Invoicing/app/Http/Requests/InvoiceLogoUploadRequest.php` validating `logo` field: required file, MIME image/png|image/jpeg|image/svg+xml, max 2048 KB
- [ ] T053 [P] [US6] Create `extensions/Invoicing/app/Http/Resources/InvoiceSettingsResource.php` with all fields including `logo_url` (signed URL from private disk)
- [ ] T054 [US6] Create `extensions/Invoicing/app/Http/Controllers/InvoiceSettingsController.php` with: `show` (get or 404), `update` (upsert, checkPermission `invoice-settings:update`), `uploadLogo` (store to `organizations/{id}/invoice-logo/`, update logo_path, return logo_url), `deleteLogo` (delete file, clear logo_path); checkPermission `invoice-settings:view` on show, `invoice-settings:update` on all writes
- [ ] T055 [US6] Register invoice-settings routes in `extensions/Invoicing/routes/api.php`: `GET`, `PUT /invoice-settings`, `POST /invoice-settings/logo`, `DELETE /invoice-settings/logo`
- [ ] T056 [US6] Create `extensions/Invoicing/resources/js/Pages/InvoiceSettings.vue` with AppLayout, fields for: reference prefix, seller name/address/VAT/phone/email, logo upload (preview current logo, upload new, delete), IBAN, default payment terms, default notes, default footer, default tax rate; explicit Save button; logo upload via separate API call
- [ ] T057 [US6] Update `InvoiceController::store` to pre-fill seller_* fields from InvoiceSettings when not provided in request body (fallback chain: request field → InvoiceSettings default → empty string)

**Checkpoint**: Invoice settings page saves + loads correctly; logo upload/delete works; new invoice pre-fills FROM block from settings; feature tests pass

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Audit logging, error observability, E2E coverage, and delete endpoint.

- [ ] T058 [P] Implement `InvoiceController::destroy` in `extensions/Invoicing/app/Http/Controllers/InvoiceController.php` (checkPermission `invoices:delete`, delete invoice + cascade line items, return 204) and register `DELETE /invoices/{invoice}` route
- [ ] T059 [P] Extend `InvoiceControllerTest` with `test_destroy_*` (returns 204, 403 for member, tenant isolation)
- [ ] T060 [P] Add `laravel-auditing` `AuditableTrait` to `Invoice` and `InvoiceSettings` models; confirm audit events emitted for create, update, delete
- [ ] T061 [P] Verify `InvoiceDownloadController` logs `error` channel entry including `invoice_id`, `organization_id`, exception message on any Gotenberg failure (add log assertion to `InvoiceDownloadControllerTest`)
- [ ] T062 [P] Write `e2e/invoices.spec.ts` Playwright test covering: login → see Invoices nav item → open list page → click New Invoice → fill form → submit → assert redirected to Show page → change status to Sent → Save → Download PDF button visible
- [ ] T063 Run `php artisan test extensions/Invoicing` and confirm all tests green
- [ ] T064 [P] Run `npm run type-check` and `npm run lint` on module frontend files; fix any issues in `extensions/Invoicing/resources/js/`
- [ ] T065 Validate quickstart.md scenarios manually against running local instance

**Checkpoint**: All automated tests pass; E2E spec passes; no PHPStan/ESLint errors; quickstart scenarios verified

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies — start immediately
- **Phase 2 (Foundational)**: Depends on Phase 1 — BLOCKS all user stories
- **Phase 3 (US1)**: Depends on Phase 2 only — no other story dependency
- **Phase 4 (US2)**: Depends on Phase 2 — can run in parallel with Phase 3 (different files)
- **Phase 5 (US3)**: Depends on Phase 4 (needs InvoiceController::show/update and DetailedInvoiceResource)
- **Phase 6 (US4)**: Depends on Phase 5 (status is part of the edit form)
- **Phase 7 (US5)**: Depends on Phase 5 (Show.vue needs Download button; uses DetailedInvoiceResource)
- **Phase 8 (US6)**: Depends on Phase 4 (pre-fill in InvoiceController::store)
- **Phase 9 (Polish)**: Depends on all phases — run last

### User Story Dependencies

- **US1 (P1)**: Starts after Foundational — independent of all other stories
- **US2 (P1)**: Starts after Foundational — can run in parallel with US1 (different files)
- **US3 (P1)**: Starts after US2 (needs DetailedInvoiceResource and redirect target from US2)
- **US4 (P2)**: Starts after US3 (status field lives in Show.vue and update endpoint)
- **US5 (P2)**: Starts after US3 (PDF template uses same invoice data; Download button goes in Show.vue)
- **US6 (P3)**: Starts after US2 (pre-fill hook in store method); independent of US3–US5

### Parallel Opportunities Per Phase

**Phase 2**: T009 + T010 (migrations) can run in parallel; T013 + T014 (models) in parallel; T016 + T018 (tests) in parallel

**Phase 3**: T019 (test) + T020 (resource) can run in parallel; then T021 (controller) depends on T020; T023 (Vue page) can start in parallel with T021

**Phase 4**: T024 + T025 (tests) in parallel; T027 + T028 + T029 (request + resources) in parallel; T030 (controller store) depends on T027–T029; T032 (Vue dialog) can start in parallel with T030

**Phase 5**: T033 + T034 (tests) in parallel; T035 (request) + T038 (composable) in parallel; T036 (controller) depends on T035; T039 (Show.vue) depends on T038; T040 (wire Save) depends on T039

---

## Parallel Execution Examples

### Phase 3 – US1 Parallel Launch

```
Parallel group A: T019 (test file), T020 (InvoiceResource)
→ Then sequential: T021 (controller index), T022 (route), T023 (Vue page)
```

### Phase 4 – US2 Parallel Launch

```
Parallel group A: T024 (LineItemGeneratorTest), T025 (InvoiceControllerTest store tests)
Parallel group B: T027 (InvoiceStoreRequest), T028 (InvoiceLineItemResource), T029 (DetailedInvoiceResource)
→ Then sequential: T026 (LineItemGenerator service), T030 (controller store), T031 (route), T032 (Vue dialog)
```

### Phase 5 – US3 Parallel Launch

```
Parallel group A: T033 (InvoiceControllerTest show/update), T034 (useInvoiceTotals Vitest)
Parallel group B: T035 (InvoiceUpdateRequest), T038 (useInvoiceTotals composable)
→ Then sequential: T036 (controller show+update), T037 (route), T039 (Show.vue), T040 (wire Save)
```

---

## Implementation Strategy

### MVP Scope (User Stories 1 + 2 + 3 = P1 stories)

1. Complete Phase 1 (Setup) — ~1 h
2. Complete Phase 2 (Foundational) — ~2 h
3. Complete Phase 3 (US1 — invoice list) — ~2 h → **demo: nav item + list page**
4. Complete Phase 4 (US2 — generate from time) — ~3 h → **demo: create invoice from time entries**
5. Complete Phase 5 (US3 — view + edit) — ~4 h → **demo: full invoice editing + real-time totals**
6. **STOP and VALIDATE**: All P1 stories independently functional — this is the shippable MVP

### Incremental Delivery After MVP

7. Phase 6 (US4 — status): adds status lifecycle → deploy
8. Phase 7 (US5 — PDF): adds download → deploy
9. Phase 8 (US6 — settings): adds org defaults + logo → deploy
10. Phase 9 (Polish): audit logging, E2E, cleanup → final release

---

## Notes

- [P] tasks in the same phase can be worked on simultaneously since they touch different files
- Test tasks are listed **before** their corresponding implementation tasks — write tests first, confirm they fail, then implement
- Money arithmetic uses integer cents throughout; never use floats in PHP or JS for invoice math
- `useInvoiceTotals.ts` must mirror `InvoiceTotalCalculator.php` logic exactly to prevent front/back-end total discrepancies
- All PHPUnit tests live inside the module at `extensions/Invoicing/tests/` and are discovered by phpunit.xml module path configuration
- Vitest tests for the module composable live at `extensions/Invoicing/resources/js/composables/` following the `*.test.ts` naming convention
