# Feature Specification: Invoicing Extension

**Feature Branch**: `001-invoicing-extension`

**Created**: 2026-07-02

**Status**: Draft

**Input**: User description: "Create me the extension for invoicing: menu Invoicing below Tags, display all invoices, button add invoice, choose client/project/date range, redirect to invoice page after creation. Invoice has company logo/name, columns project/task/qty/rate/amount, tasks populate from time tracker, notes below invoice, discount/VAT optional."

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 – Browse and Manage Invoice List (Priority: P1)

As an organization owner or admin, I want a dedicated Invoices section in the main navigation (below Tags) so I can see all invoices at a glance and manage their lifecycle.

**Why this priority**: The invoice list is the entry point to the entire invoicing workflow. All other stories depend on it existing.

**Independent Test**: Navigating to `/invoices` shows a list of existing invoices with their reference number, client name, total amount, status, and issue date. The page renders even with zero invoices.

**Acceptance Scenarios**:

1. **Given** I am logged in as an owner or admin, **When** I look at the sidebar, **Then** I see an "Invoices" menu item positioned directly below "Tags".
2. **Given** I click "Invoices" in the sidebar, **When** the page loads, **Then** I see a list of all invoices for my organization, each showing: reference number, client name, issue date, due date, total, and status badge (Draft / Sent / Paid / Cancelled).
3. **Given** no invoices have been created, **When** I visit the Invoices page, **Then** I see an empty-state message and a prominent "New Invoice" button.
4. **Given** I am a member (non-admin), **When** I try to access the Invoices page, **Then** I receive a 403 authorization error.

---

### User Story 2 – Generate an Invoice from Tracked Time (Priority: P1)

As an owner or admin, I want to create a new invoice by selecting a client, a project, and a date range so that time-tracked entries for that period are automatically turned into invoice line items.

**Why this priority**: Auto-populating from time data is the core differentiating value of this feature; without it the invoicing is just a manual form.

**Independent Test**: Creating an invoice by selecting Client "Acme Corp", Project "Website Redesign", date range "1 Apr – 30 Apr 2026" produces invoice line items grouped by task, with hours aggregated as quantity and the project's billable rate as unit price.

**Acceptance Scenarios**:

1. **Given** I click "New Invoice", **When** the creation dialog opens, **Then** I see fields for: Client (dropdown of existing clients), Project (dropdown filtered to the selected client's projects), Date Range (start/end date picker identical to the one in Detailed Reporting), and a "Generate" button.
2. **Given** I select a client, project, and date range, **When** I click "Generate", **Then** the system groups billable time entries by **task + effective rate**, calculates total hours per group, and pre-fills invoice line items with: task name as description, total hours as quantity, the **effective billable rate already resolved per time entry** (the same value shown in Detailed Reporting) as unit price. If the same task has entries at different rates, each distinct task+rate combination produces a **separate line item** (e.g., "Development @ €120" and "Development @ €95").
3. **Given** no billable time entries exist for the selected combination, **When** I click "Generate", **Then** I see a warning message "No billable time entries found for the selected filters" and the invoice is created with zero line items so I can add them manually.
4. **Given** I click "Generate" successfully, **When** the invoice is created, **Then** I am redirected to the invoice detail/edit page for the newly created invoice.

---

### User Story 3 – View and Edit an Invoice (Priority: P1)

As an owner or admin, I want to view and edit all details of an invoice — including company branding, buyer details, line items, notes, discount, and VAT — before sending it to the client.

**Why this priority**: Invoices require customization before they can be sent; a read-only view is insufficient.

**Independent Test**: Opening an existing invoice shows all sections fully populated and editable inline, and saving changes persists them immediately.

**Acceptance Scenarios**:

1. **Given** I am on the invoice detail page, **When** I look at the layout, **Then** I see:
   - **Header**: Organization logo (or name if no logo is set) on the left; invoice reference number and status badge on the right.
   - **FROM** block: seller name, address lines, VAT/tax number.
   - **BILL TO** block: client name, address, VAT/tax number (pulled from client record, editable per invoice).
   - **Dates**: Issue date and Due date.
   - **Line items table**: columns Description, QTY, Rate, Amount; rows editable and re-orderable; "Add row" button.
   - **Totals section**: Subtotal (auto-calculated), Discount (optional amount or percentage), VAT (optional percentage), Total.
   - **Notes/Footer** area: free-text field below the totals.
2. **Given** I update any editable field, **When** I click the explicit **"Save" button**, **Then** all staged changes are persisted together. Calculated totals (subtotal, VAT, total) update automatically in real time as I type, but nothing is written to the database until I click Save.
3. **Given** I upload a logo image, **When** the invoice is displayed or exported, **Then** the logo appears in the header instead of the plain company name text.
4. **Given** I leave the Discount field blank, **When** totals are calculated, **Then** no discount line appears in the totals section and the subtotal equals the total (before VAT).
5. **Given** I leave the VAT field blank, **When** totals are calculated, **Then** no VAT line appears and only subtotal and total are shown.
6. **Given** I add, edit, or delete a line item row manually, **When** I save, **Then** all line item changes and recalculated totals are persisted.
7. **Given** I type in the Notes field, **When** I save, **Then** the note appears at the bottom of the rendered and exported invoice.

---

### User Story 4 – Manage Invoice Status (Priority: P2)

As an owner or admin, I want to transition an invoice through statuses (Draft → Sent → Paid, or Cancelled) so that I can track where each invoice is in its lifecycle. Invoices remain fully editable at all statuses.

**Why this priority**: Status tracking is essential for accounts-receivable visibility but is not required to create or view invoices.

**Independent Test**: An invoice created via Story 2 starts as "Draft". Manually changing it to "Sent" and then "Paid" succeeds. All fields remain editable throughout.

**Acceptance Scenarios**:

1. **Given** a new invoice is generated, **When** it is created, **Then** its status is "Draft".
2. **Given** an invoice in "Draft" status, **When** I change status to "Sent", **Then** the status badge updates and the change is saved. The invoice content remains fully editable.
3. **Given** an invoice in "Sent" status, **When** I mark it as "Paid" with an optional paid date, **Then** the status shows "Paid" and the paid date is stored. The invoice content remains fully editable.
4. **Given** any invoice, **When** I set status to "Cancelled", **Then** the invoice is marked cancelled. The invoice content remains fully editable.
5. **Given** any invoice at any status, **When** I click "Download PDF", **Then** the current content is rendered to a PDF for delivery to the client. There is no "Send" button — delivery is always done by downloading the PDF and sending it manually.

---

### User Story 5 – Download Invoice as PDF (Priority: P2)

As an owner or admin, I want to download an invoice as a PDF so I can send it to my client via email or file transfer.

**Why this priority**: Delivering the invoice to the client is a core use-case but can be done manually using browser print initially; a proper download is a high-value enhancement.

**Independent Test**: Clicking "Download PDF" on any invoice produces a PDF file that matches the on-screen layout including logo, line items, totals, and notes.

**Acceptance Scenarios**:

1. **Given** I am viewing an invoice, **When** I click "Download PDF", **Then** a PDF is generated and downloaded containing all invoice data: branding, FROM/BILL TO, line items, totals, notes/footer.
2. **Given** the invoice has a logo, **When** the PDF is generated, **Then** the logo appears in the PDF header.
3. **Given** the invoice has a Discount and VAT, **When** the PDF is generated, **Then** the discount and VAT lines appear in the totals section of the PDF.

---

### User Story 6 – Organization-Wide Invoice Settings (Priority: P3)

As an organization owner, I want to configure default seller information (company name, address, VAT number, logo, default payment terms, default footer) so that every new invoice pre-fills with this data and I don't have to re-enter it each time.

**Why this priority**: Reduces friction for repeat invoice creation but is not required to produce a functional invoice.

**Independent Test**: Setting a default seller name and footer in Invoice Settings causes all newly created invoices to be pre-populated with those values.

**Acceptance Scenarios**:

1. **Given** I navigate to Organization Settings → Invoice Settings, **When** the page loads, **Then** I see fields for: company name, address (lines 1–3, post code, city, country), VAT/tax number, logo upload, **invoice reference prefix** (default: `INV`), default payment terms text, and default footer/notes.
2. **Given** I save Invoice Settings, **When** I create a new invoice, **Then** the FROM block is pre-filled with the saved defaults.
3. **Given** I upload a logo in Invoice Settings, **When** a new invoice is created, **Then** the invoice header shows that logo by default.

---

### Edge Cases

- What happens when a time entry's task has been deleted? → The line item description falls back to the project name with a note "(task removed)".
- What happens if a client has no billable time entries for the selected date range? → Invoice is created with an empty line-items table and a UI warning.
- What happens if the VAT rate is 0%? → Treated the same as blank; no VAT line is rendered.
- What happens if a discount percentage would make the total negative? → The system caps the discount so the total cannot go below zero and shows a validation error.
- What happens when the organization has no logo and no seller name set? → The invoice header shows a placeholder "Your Company Name" and a prompt to configure Invoice Settings.
- What happens when two users edit the same invoice simultaneously? → Last-write-wins; no collaborative locking is required for v1.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The sidebar navigation MUST display an "Invoices" item positioned directly below "Tags", visible only when the invoicing extension is enabled and the user has the `invoices:view` permission.
- **FR-002**: The Invoices list page MUST display all organization invoices with reference, client name, issue date, due date, total amount, and status; sorted by issue date descending by default.
- **FR-003**: Users MUST be able to create a new invoice by selecting a client, a single project, and a date range; the system MUST pre-populate line items from billable time entries **grouped by task and effective rate** — each unique task+rate combination produces one line item.
- **FR-004**: Each invoice line item MUST contain: description (task name), quantity (total tracked hours), unit rate (the **effective billable rate already resolved per time entry** — the same rate solidtime computes and displays in Detailed Reporting, respecting the full rate hierarchy: organization → member → project → project-member overrides), and calculated amount.
- **FR-005**: Line items MUST be manually editable (add, edit, delete, reorder) after auto-population.
- **FR-006**: Every invoice MUST carry a unique, human-readable reference number formatted as `{PREFIX}-{YYYY}-{NNN}` (e.g., INV-2026-014). The sequential counter MUST reset to 001 each calendar year, scoped per organization. The prefix (default: `INV`) MUST be configurable per organization in Invoice Settings. The reference number MUST be editable on the invoice detail page to accommodate manual corrections.
- **FR-007**: The invoice totals section MUST auto-calculate: subtotal (sum of line item amounts), optional discount (fixed amount or percentage), optional VAT (percentage applied after discount), and total.
- **FR-008**: Discount and VAT fields MUST be optional; when left blank they MUST NOT appear in the rendered or exported invoice.
- **FR-009**: A free-text notes/footer field MUST be available on each invoice and rendered at the bottom of the printed/exported output.
- **FR-010**: Invoices MUST support the following statuses: Draft, Sent, Paid, Cancelled. Status MUST be settable manually by the user at any time. **All invoices MUST remain fully editable regardless of status** — there are no read-only or locked states. There is no automated "Send" action; "Sent" is a manual status marker only.
- **FR-011**: Each invoice MUST store an issue date and an optional due date; paid invoices MUST store an optional paid date.
- **FR-012**: Organization owners MUST be able to configure default invoice settings (seller information, logo, payment terms, default notes) in Organization Settings.
- **FR-013**: Invoice settings MUST support uploading a logo image; the logo MUST appear in the invoice header, replacing the plain-text company name when present.
- **FR-014**: Users MUST be able to download any invoice as a PDF at any time regardless of its status. The **"Download PDF" button is the sole invoice delivery mechanism** — there is no in-app email send action.
- **FR-015**: All invoice read and write operations MUST be gated by organization-scoped permissions (`invoices:view`, `invoices:create`, `invoices:update`, `invoices:delete`).
- **FR-016**: The invoice creation date-range picker MUST use the same UI component and behavior as the date filter in the Detailed Reporting page.
- **FR-017**: After successful invoice creation, the user MUST be redirected to the invoice detail page for the newly created invoice.
- **FR-018**: The invoice detail page MUST use an explicit **Save button** to persist changes. Calculated totals (subtotal, discount, VAT, total) MUST recalculate in real time as the user edits fields, but no data MUST be written to the database until the user explicitly clicks Save. Unsaved changes MUST be visually indicated (e.g., a "You have unsaved changes" notice or a highlighted Save button).

### Constitution Alignment *(mandatory)*

- **CA-001 Data Integrity**: Invoice totals are derived from line item data stored in the database; calculated fields are recomputed on read rather than stored to prevent drift. Time-entry data is read-only from the invoicing extension's perspective — no modification of tracked time occurs. Rollback: migration adds new tables only; removing the extension module drops nothing from the core schema.
- **CA-002 Test Evidence**: Required tests include: unit tests for total calculation logic (subtotal, discount, VAT, total edge cases); feature tests for all REST endpoints (list, create, update, delete invoice; download; invoice settings CRUD); permission boundary tests (non-admin cannot access invoice routes); a UI integration test verifying the invoice creation flow (select client → project → date range → line items populated → redirect).
- **CA-003 Tenant Security**: All invoice queries MUST be scoped to `organization_id`. Invoice settings, line items, and logo files MUST be isolated per organization. Logo uploads MUST be stored in an organization-namespaced path. The `invoices:view` permission MUST be checked on every read; `invoices:create/update/delete` on every write. Sensitive seller/buyer data (VAT numbers) MUST NOT be logged.
- **CA-004 Compatibility**: The invoicing feature is delivered as a self-contained Laravel module under `extensions/Invoicing`. No core API routes or existing payloads are modified. The new API routes under `/v1/organizations/{organization}/invoices` and `/v1/organizations/{organization}/invoice-settings` follow the existing API versioning convention. The `has_invoicing_extension` Inertia shared prop already exists and requires no breaking change.
- **CA-005 Operability**: Failed PDF generation and failed time-entry lookups MUST emit error-level log entries with invoice ID, organization ID, and error context. Invoice creation and status transitions MUST be traceable via the existing audit log mechanism. Diagnostic errors MUST NOT expose raw SQL or file paths to API consumers.

### Key Entities *(include if feature involves data)*

- **Invoice**: Represents a single billing document. Key attributes: reference number, status (draft/sent/paid/cancelled), issue date, due date, paid date, seller information snapshot, buyer information snapshot, currency, subtotal, discount amount/type, VAT rate, total, notes, footer. Belongs to an Organization and optionally a Client.
- **InvoiceLineItem**: A single billable row on an invoice. Key attributes: description, quantity (hours), unit price (rate), calculated amount, sort order. Belongs to an Invoice. May optionally reference the source Task and Project for traceability.
- **InvoiceSettings**: Organization-level defaults used to pre-fill new invoices. Key attributes: seller name, address fields, VAT number, logo file reference, **invoice reference prefix** (default: `INV`), default payment terms text, default notes/footer text. One record per Organization.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An owner can generate a complete, downloadable invoice from tracked time data in under 3 minutes from clicking "New Invoice" to clicking "Download PDF".
- **SC-002**: All invoice calculations (subtotal, discount, VAT, total) are accurate to 2 decimal places for any valid combination of line items, discount, and VAT rate.
- **SC-003**: The Invoices list page loads all invoices for an organization within 2 seconds for organizations with up to 500 invoices.
- **SC-004**: 100% of invoice read and write API endpoints return a 403 response when accessed by a user without the required permission, with no data leakage across organization boundaries.
- **SC-005**: PDF downloads render within 5 seconds for invoices with up to 50 line items.
- **SC-006**: Time entry data used to populate invoice line items matches exactly what is shown in the Detailed Reporting view for the same client/project/date-range combination.

---

## Clarifications

### Session 2026-07-02

- Q: Which billable rate should be used as the unit price per invoice line item when generating from time entries? → A: Effective rate per time entry — the already-resolved rate solidtime computes for each entry (same value visible in Detailed Reporting), respecting the full rate hierarchy.
- Q: How should edits to an invoice be persisted? → A: Explicit save button — all edits are staged and written to the database only when the user clicks Save; totals recalculate in real time as the user types.
- Q: What is the invoice reference number format and sequence behavior? → A: Per-year sequence resetting each January 1, formatted as `{PREFIX}-{YYYY}-{NNN}`. The prefix (default: `INV`) is user-configurable per organization in Invoice Settings.
- Q: How should time entries be grouped into line items when the same task has entries at different rates? → A: Group by task + effective rate — each distinct task+rate combination becomes a separate line item.
- Q: Are invoices editable after being marked Sent or Paid? What delivery actions exist? → A: Always editable regardless of status. No "Send" button — status is set manually; the only delivery action is "Download PDF".

---

## Assumptions

- The invoicing feature is delivered as a Laravel module (extension) that can be enabled/disabled independently; the `extensions/Invoicing` path and module system already exist in the project.
- Currency for an invoice defaults to the organization's configured currency; per-invoice currency override is out of scope for v1.
- E-Invoice / EN 16931 XML export (as shown in the mockup badge) is out of scope for v1; the badge in the mockup is noted as a future enhancement.
- Email delivery of invoices directly from the app is out of scope for v1; users download the PDF and send it themselves.
- Multi-project invoices (combining time from multiple projects in one invoice) are out of scope for v1; each invoice covers one project.
- The existing `invoices:view`, `invoices:create`, `invoices:update`, `invoices:delete`, `invoice-settings:view`, `invoice-settings:update` permissions already defined in `PermissionStore.php` are the authoritative permission set; no new permissions need to be defined.
- The existing `has_invoicing_extension` Inertia shared prop is already wired up in `HandleInertiaRequests.php`; no middleware changes are needed to surface the feature flag.
- Logo images are stored in the existing application storage with organization-scoped paths; a dedicated media management library is not required.
- The date-range filter component used in Detailed Reporting is available as a shared Vue component and can be reused without modification.
- Recurring / scheduled invoices are out of scope for v1.
