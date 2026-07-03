# Quickstart: Invoicing Extension

**Feature**: 001-invoicing-extension
**Date**: 2026-07-02
**Purpose**: Validation guide — proves the feature works end-to-end without implementation details.

---

## Prerequisites

1. solidtime running locally with Sail: `./vendor/bin/sail up -d`
2. The `Invoicing` module enabled: `./vendor/bin/sail artisan module:enable Invoicing`
3. Frontend assets rebuilt: `./vendor/bin/sail npm run build` (or `npm run dev`)
4. Gotenberg running (optional, required only for PDF download test):
   - Add `GOTENBERG_URL=http://gotenberg:3000` to `.env`
   - Add the Gotenberg service to your local `docker-compose.override.yml` or use `deploy/docker-compose.yml` as reference.
5. At least one organization with an owner account logged in.
6. At least one client and one project (with billable rate set) with tracked billable time entries.

---

## Scenario 1 — Sidebar Navigation Shows "Invoices"

**Expected**: The sidebar shows "Invoices" directly below "Tags" when logged in as an owner or admin.

**Steps**:
1. Log in as organization owner.
2. Look at the left sidebar navigation.
3. Verify "Invoices" appears below "Tags" and above "Import / Export".

**Expected outcome**: "Invoices" link is visible. Clicking it navigates to `/invoices`.

---

## Scenario 2 — Invoice List (Empty State)

**Expected**: Empty state message with a "New Invoice" button when no invoices exist.

**Steps**:
1. Navigate to `/invoices`.
2. Verify the empty-state message is shown.
3. Verify the "New Invoice" button is present.

---

## Scenario 3 — Generate Invoice from Tracked Time

**Expected**: Selecting a client, project, and date range creates an invoice with auto-populated line items grouped by task+rate, and redirects to the invoice detail page.

**Steps**:
1. On the Invoices page, click "New Invoice".
2. Select a client from the dropdown.
3. Select a project associated with that client.
4. Set date range: first and last day of a month with tracked time.
5. Click "Generate".
6. Verify redirect to the invoice detail page.
7. Verify the line items table is pre-populated with tasks, hours, and rates matching what is shown in Detailed Reporting for the same filters.
8. Verify the reference number follows the format `INV-{YEAR}-{NNN}` (or configured prefix).

**Boundary case**: Select a date range with no billable entries → verify a warning "No billable time entries found" is displayed and the invoice is still created with an empty line items table.

---

## Scenario 4 — Edit Invoice and Save

**Expected**: All invoice fields are editable; changes persist only after clicking Save; totals recalculate in real time.

**Steps**:
1. Open an existing draft invoice.
2. Edit the "Buyer Name" field.
3. Verify a "You have unsaved changes" indicator appears.
4. Add a new manual line item row: name = "Consulting", qty = 2, rate = 15000 (€150/hr).
5. Verify the Subtotal and Total update immediately in the UI.
6. Set VAT to 19% (enter `19`).
7. Verify VAT amount appears and Total increases accordingly.
8. Click "Save".
9. Refresh the page and verify all changes are persisted.

---

## Scenario 5 — Discount (Fixed and Percentage)

**Expected**: Discount is optional; when set it reduces the total correctly; when blank it does not appear.

**Steps (fixed discount)**:
1. Open an invoice with some line items.
2. Set discount type to "Fixed" and enter a discount amount.
3. Verify "Discount" line appears in totals with the correct deduction.
4. Save and refresh to confirm persistence.

**Steps (no discount)**:
1. Leave the discount field blank.
2. Verify no "Discount" line appears in the totals section.

---

## Scenario 6 — Invoice Status Changes

**Expected**: Status can be changed at any time; invoice content remains editable at all statuses.

**Steps**:
1. Open a Draft invoice.
2. Change status to "Sent" — verify badge updates.
3. Edit a line item description and save — verify edit succeeds.
4. Change status to "Paid" — set an optional paid date — verify badge shows "Paid".
5. Edit the notes field and save — verify edit still succeeds.

---

## Scenario 7 — Invoice Settings (Default Seller Info + Logo)

**Expected**: Saving invoice settings pre-fills new invoices with the configured defaults.

**Steps**:
1. Navigate to Organization Settings → Invoice Settings.
2. Set seller name, address, VAT number, and reference prefix (e.g., `DEMO`).
3. Upload a logo image (PNG or JPEG, < 2 MB).
4. Save settings.
5. Create a new invoice (click "New Invoice").
6. Verify the FROM block is pre-filled with the saved seller information.
7. Verify the logo appears in the invoice header instead of plain text.
8. Verify the reference number uses the `DEMO` prefix: `DEMO-{YEAR}-001`.

---

## Scenario 8 — PDF Download

**Prerequisite**: Gotenberg configured (see Prerequisites above).

**Expected**: Clicking "Download PDF" produces a PDF that faithfully reproduces the on-screen invoice.

**Steps**:
1. Open a complete invoice with line items, discount, VAT, and notes.
2. Click "Download PDF".
3. Verify a file is downloaded named `invoice-{reference}.pdf`.
4. Open the PDF and verify:
   - Logo or company name in header
   - FROM and BILL TO blocks
   - All line items with correct quantities and rates
   - Subtotal, Discount, VAT, and Total lines
   - Notes text at the bottom

---

## Scenario 9 — Permission Boundary

**Expected**: Members (non-admin) cannot access invoice routes.

**Steps**:
1. Log in as a user with the "Employee" role.
2. Navigate to `/invoices`.
3. Verify a 403 response or redirect with an appropriate error message.
4. Verify the "Invoices" link does not appear in the sidebar for this user.

---

## Reference

- Data model: [data-model.md](../data-model.md)
- API contracts: [contracts/api.md](../contracts/api.md)
- Spec: [spec.md](../spec.md)
