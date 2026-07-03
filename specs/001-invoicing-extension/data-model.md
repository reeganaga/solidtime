# Data Model: Invoicing Extension

**Feature**: 001-invoicing-extension
**Date**: 2026-07-02
**Phase**: 1 — Design

---

## Entities

### Invoice

Represents a single billing document issued by an organization to a client.

| Column | Type | Nullable | Notes |
|--------|------|----------|-------|
| `id` | `uuid` | NO | Primary key |
| `organization_id` | `uuid` | NO | FK → `organizations.id`, tenant scope |
| `client_id` | `uuid` | YES | FK → `clients.id`; nullable for manual invoices without a client |
| `reference` | `varchar(64)` | NO | Human-readable reference, e.g., `INV-2026-014`; unique per organization |
| `status` | `enum('draft','sent','paid','cancelled')` | NO | Default: `draft` |
| `issue_date` | `date` | NO | The invoice date shown on the document |
| `due_at` | `date` | YES | Optional payment due date |
| `paid_date` | `date` | YES | Set when status transitions to `paid` |
| `seller_name` | `varchar(255)` | NO | Snapshot of seller at time of creation; editable |
| `seller_vatin` | `varchar(64)` | YES | Seller VAT/tax number |
| `seller_address_line_1` | `varchar(255)` | YES | |
| `seller_address_line_2` | `varchar(255)` | YES | |
| `seller_address_line_3` | `varchar(255)` | YES | |
| `seller_address_post_code` | `varchar(32)` | YES | |
| `seller_address_city` | `varchar(128)` | YES | |
| `seller_address_country` | `varchar(128)` | YES | |
| `seller_phone` | `varchar(64)` | YES | |
| `seller_email` | `varchar(255)` | YES | |
| `buyer_name` | `varchar(255)` | NO | Snapshot of client name; editable |
| `buyer_vatin` | `varchar(64)` | YES | Buyer VAT/tax number |
| `buyer_address_line_1` | `varchar(255)` | YES | |
| `buyer_address_line_2` | `varchar(255)` | YES | |
| `buyer_address_line_3` | `varchar(255)` | YES | |
| `buyer_address_post_code` | `varchar(32)` | YES | |
| `buyer_address_city` | `varchar(128)` | YES | |
| `buyer_address_country` | `varchar(128)` | YES | |
| `buyer_phone` | `varchar(64)` | YES | |
| `buyer_email` | `varchar(255)` | YES | |
| `currency` | `varchar(8)` | NO | ISO currency code, e.g., `EUR`; copied from org at creation |
| `tax_rate` | `integer` | NO | VAT in basis points (e.g., 1900 = 19%). 0 = no VAT. |
| `discount_type` | `enum('percentage','fixed')` | YES | NULL = no discount |
| `discount_amount` | `bigint unsigned` | NO | Cents for `fixed`; basis points (0–10000) for `percentage`. Default 0. |
| `payment_iban` | `varchar(64)` | YES | Optional IBAN shown on invoice |
| `payment_terms` | `text` | YES | Free text payment terms |
| `notes` | `text` | YES | Notes shown below the line items table |
| `footer` | `text` | YES | Footer text at the bottom of the PDF |
| `is_eu_reverse_charge` | `boolean` | NO | Default `false` |
| `billing_period_start` | `date` | YES | Source date range used at generation time |
| `billing_period_end` | `date` | YES | Source date range used at generation time |
| `created_at` | `timestamp` | YES | |
| `updated_at` | `timestamp` | YES | |

**Indexes**: `organization_id`, `(organization_id, reference)` UNIQUE, `client_id`, `status`, `issue_date`.

**Computed (not stored)**:
- `subtotal` = SUM of `invoice_line_items.unit_price * quantity` for this invoice
- `discount_value` = derived from `discount_type` + `discount_amount` + `subtotal`
- `tax_amount` = `(subtotal - discount_value) * tax_rate / 10000`
- `total` = `subtotal - discount_value + tax_amount`

**Relationships**:
- Belongs to `Organization`
- Belongs to (optionally) `Client`
- Has many `InvoiceLineItem`

---

### InvoiceLineItem

One billable row on an invoice.

| Column | Type | Nullable | Notes |
|--------|------|----------|-------|
| `id` | `uuid` | NO | Primary key |
| `invoice_id` | `uuid` | NO | FK → `invoices.id`, CASCADE delete |
| `name` | `varchar(255)` | NO | Line item description shown on invoice |
| `description` | `text` | YES | Optional additional detail |
| `unit_price` | `bigint unsigned` | NO | Cents per unit (hour) |
| `quantity` | `decimal(10,2)` | NO | Hours (e.g., 32.0) |
| `order_index` | `integer` | NO | Sort order for display; auto-assigned |
| `created_at` | `timestamp` | YES | |
| `updated_at` | `timestamp` | YES | |

**Computed (not stored)**:
- `amount` = `unit_price * quantity / 100` (cents × hours → cents total; divided by 100 to keep in cents correctly: unit_price is cents/hr, quantity is hours → amount in cents = unit_price * quantity)

**Notes**: Source task/project references are intentionally **not** stored as foreign keys on the line item, to avoid referential integrity issues when tasks are deleted. The link is captured at generation time through the `name` field content.

**Indexes**: `invoice_id`, `(invoice_id, order_index)`.

---

### InvoiceSettings

Organization-level defaults for invoice pre-filling.

| Column | Type | Nullable | Notes |
|--------|------|----------|-------|
| `id` | `uuid` | NO | Primary key |
| `organization_id` | `uuid` | NO | FK → `organizations.id`; UNIQUE (one record per org) |
| `reference_prefix` | `varchar(16)` | NO | Default `INV` |
| `current_year` | `smallint unsigned` | NO | Year of last issued invoice; used for sequence reset |
| `current_sequence` | `integer unsigned` | NO | Last used sequence number in `current_year` |
| `seller_name` | `varchar(255)` | YES | |
| `seller_vatin` | `varchar(64)` | YES | |
| `seller_address_line_1` | `varchar(255)` | YES | |
| `seller_address_line_2` | `varchar(255)` | YES | |
| `seller_address_line_3` | `varchar(255)` | YES | |
| `seller_address_post_code` | `varchar(32)` | YES | |
| `seller_address_city` | `varchar(128)` | YES | |
| `seller_address_country` | `varchar(128)` | YES | |
| `seller_phone` | `varchar(64)` | YES | |
| `seller_email` | `varchar(255)` | YES | |
| `logo_path` | `varchar(512)` | YES | Storage path under `organizations/{id}/invoice-logo/` |
| `payment_iban` | `varchar(64)` | YES | |
| `payment_terms` | `text` | YES | |
| `notes_default` | `text` | YES | |
| `footer_default` | `text` | YES` | |
| `tax_rate_default` | `integer unsigned` | YES | Default VAT in basis points; NULL = no default |
| `e_invoicing_enabled` | `boolean` | NO | Default `false`; placeholder for future e-invoice |
| `created_at` | `timestamp` | YES | |
| `updated_at` | `timestamp` | YES | |

**Indexes**: `organization_id` UNIQUE.

---

## State Transitions

```
                ┌──────────┐
    create ───► │  Draft   │──────────────────────────────► Cancelled
                └──────────┘                                    ▲
                     │                                          │
               mark Sent                                  (from any)
                     ▼
                ┌──────────┐
                │   Sent   │──────────────────────────────► Cancelled
                └──────────┘
                     │
               mark Paid
                     ▼
                ┌──────────┐
                │   Paid   │──────────────────────────────► Cancelled
                └──────────┘
```

**Rules** (from spec clarification Q5):
- All invoices remain **fully editable** regardless of status.
- Status transitions are manual only — no automated triggers.
- There is no in-app "Send" action; "Sent" is a user-assigned label.

---

## Validation Rules

### Invoice
- `reference`: required, max 64 chars, unique per `organization_id`.
- `issue_date`: required, valid date.
- `due_at`: optional, must be ≥ `issue_date` when set.
- `paid_date`: optional, valid date; only meaningful when `status = 'paid'`.
- `seller_name`: required.
- `buyer_name`: required.
- `currency`: required, valid ISO 4217 code.
- `tax_rate`: integer, 0–10000 (basis points).
- `discount_amount`: integer ≥ 0; when `discount_type = 'percentage'`, max 10000.
- Discount cannot produce a total < 0 (validated at the total calculation layer).

### InvoiceLineItem
- `name`: required, max 255 chars.
- `unit_price`: integer ≥ 0.
- `quantity`: decimal ≥ 0, max 99999999.
- `order_index`: integer ≥ 0.

### InvoiceSettings
- `reference_prefix`: required, max 16 chars, alphanumeric + hyphens only.
- `current_year`: integer 2000–2100.
- `current_sequence`: integer ≥ 1.
- `logo_path`: if set, file must exist at path; validated on upload (max 2 MB, PNG/JPEG/SVG).
- `tax_rate_default`: optional, 0–10000 basis points.
