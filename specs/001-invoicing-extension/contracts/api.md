# API Contracts: Invoicing Extension

**Feature**: 001-invoicing-extension
**Date**: 2026-07-02
**Base path**: `/api/v1/organizations/{organization}/`
**Auth**: Bearer token (`auth:api`) + `verified` middleware on all routes
**Content-Type**: `application/json`

All routes follow the existing solidtime convention:
- Organization is resolved via route model binding; tenant scope is enforced in every controller.
- Pagination follows `?page=N` with the default `config('app.pagination_per_page_default')`.
- Money values are integers (cents). Quantity is a decimal string.
- Error responses follow the existing `{ error: true, key: string, message: string }` shape.

---

## Invoice Settings

### `GET /invoice-settings`

Retrieve the organization's invoice settings.

**Permission**: `invoice-settings:view`

**Response 200**:
```json
{
  "data": {
    "organization_id": "uuid",
    "reference_prefix": "INV",
    "current_year": 2026,
    "current_sequence": 14,
    "seller_name": "Solidtime GmbH",
    "seller_vatin": "ATU73800728",
    "seller_address_line_1": "Türkenstraße 19",
    "seller_address_line_2": null,
    "seller_address_line_3": null,
    "seller_address_post_code": "1090",
    "seller_address_city": "Wien",
    "seller_address_country": "Austria",
    "seller_phone": null,
    "seller_email": "billing@solidtime.io",
    "logo_url": "https://…/invoice-logo.png",
    "payment_iban": "AT12 3456 7890 1234 5678",
    "payment_terms": "Due within 14 days",
    "notes_default": null,
    "footer_default": null,
    "tax_rate_default": 1900,
    "e_invoicing_enabled": false,
    "created_at": "2026-01-01T00:00:00Z",
    "updated_at": "2026-07-02T10:00:00Z"
  }
}
```

**Response 404**: Settings record does not exist yet for this organization.

---

### `PUT /invoice-settings`

Create or update invoice settings (upsert).

**Permission**: `invoice-settings:update`

**Request body**:
```json
{
  "reference_prefix": "INV",
  "seller_name": "Solidtime GmbH",
  "seller_vatin": "ATU73800728",
  "seller_address_line_1": "Türkenstraße 19",
  "seller_address_line_2": null,
  "seller_address_line_3": null,
  "seller_address_post_code": "1090",
  "seller_address_city": "Wien",
  "seller_address_country": "Austria",
  "seller_phone": null,
  "seller_email": "billing@solidtime.io",
  "payment_iban": "AT12 3456 7890 1234 5678",
  "payment_terms": "Due within 14 days",
  "notes_default": null,
  "footer_default": null,
  "tax_rate_default": 1900,
  "e_invoicing_enabled": false
}
```

All fields optional (partial update supported). `reference_prefix` max 16 chars, alphanumeric + hyphens.

**Response 200**: Same as `GET /invoice-settings` response.

---

### `POST /invoice-settings/logo`

Upload organization invoice logo.

**Permission**: `invoice-settings:update`

**Request**: `multipart/form-data` with field `logo` (file).
Constraints: max 2 MB, MIME `image/png`, `image/jpeg`, `image/svg+xml`.

**Response 200**:
```json
{
  "data": {
    "logo_url": "https://…/invoice-logo.png"
  }
}
```

**Response 422**: Validation error (file too large, wrong MIME type).

---

### `DELETE /invoice-settings/logo`

Remove the organization invoice logo.

**Permission**: `invoice-settings:update`

**Response 204**: No content.

---

## Invoices

### `GET /invoices`

List all invoices for the organization.

**Permission**: `invoices:view`

**Query params**:
| Param | Type | Description |
|-------|------|-------------|
| `page` | int | Pagination |
| `filter[status]` | string | One of `draft`, `sent`, `paid`, `cancelled` |
| `filter[client_id]` | uuid | Filter by client |

**Response 200**:
```json
{
  "data": [
    {
      "id": "uuid",
      "organization_id": "uuid",
      "client_id": "uuid",
      "reference": "INV-2026-014",
      "status": "paid",
      "issue_date": "2026-04-17",
      "due_at": "2026-05-01",
      "paid_date": "2026-05-03",
      "seller_name": "Solidtime GmbH",
      "buyer_name": "Acme Corp",
      "currency": "EUR",
      "tax_rate": 1900,
      "discount_type": "fixed",
      "discount_amount": 28500,
      "subtotal": 588500,
      "tax_amount": 106400,
      "total": 666400,
      "created_at": "2026-04-17T09:00:00Z",
      "updated_at": "2026-04-17T09:00:00Z"
    }
  ],
  "links": { "…": "…" },
  "meta": { "current_page": 1, "last_page": 1, "per_page": 25, "total": 1 }
}
```

---

### `POST /invoices`

Create a new invoice, optionally pre-populated from time entries.

**Permission**: `invoices:create`

**Request body**:
```json
{
  "client_id": "uuid",
  "project_id": "uuid",
  "billing_period_start": "2026-04-01",
  "billing_period_end": "2026-04-30",
  "issue_date": "2026-04-17",
  "due_at": "2026-05-01",
  "seller_name": "Solidtime GmbH",
  "seller_vatin": "ATU73800728",
  "seller_address_line_1": "Türkenstraße 19",
  "seller_address_post_code": "1090",
  "seller_address_city": "Wien",
  "seller_address_country": "Austria",
  "buyer_name": "Acme Corp",
  "buyer_vatin": "DE299876541",
  "buyer_address_line_1": "128 Market St",
  "buyer_address_city": "Berlin",
  "currency": "EUR",
  "tax_rate": 1900,
  "discount_type": null,
  "discount_amount": 0,
  "payment_terms": null,
  "notes": null,
  "footer": null,
  "is_eu_reverse_charge": false
}
```

- `billing_period_start` + `billing_period_end` + `project_id` are optional. When provided, time entries are queried and line items auto-generated.
- `issue_date` defaults to today when omitted.
- All seller/buyer fields optional; pre-filled from InvoiceSettings defaults when omitted.

**Response 201**:
```json
{
  "data": {
    "id": "uuid",
    "reference": "INV-2026-015",
    "status": "draft",
    "…": "…(all Invoice fields)",
    "entries": [
      {
        "id": "uuid",
        "invoice_id": "uuid",
        "name": "Senior development",
        "description": null,
        "unit_price": 12000,
        "quantity": "32.00",
        "order_index": 0,
        "created_at": "…",
        "updated_at": "…"
      }
    ],
    "has_no_billable_entries": false
  }
}
```

`has_no_billable_entries: true` is returned (not stored) when a date range + project was specified but no billable time entries were found.

---

### `GET /invoices/{invoice}`

Retrieve a single invoice with all line items.

**Permission**: `invoices:view`

**Response 200**: Same shape as the `POST /invoices` 201 response `data` object.

**Response 404**: Invoice not found or not in this organization.

---

### `PUT /invoices/{invoice}`

Update an invoice (all fields, including line items replace).

**Permission**: `invoices:update`

**Request body**: Same fields as `POST /invoices`, plus:
```json
{
  "status": "sent",
  "paid_date": null,
  "entries": [
    {
      "id": "uuid-existing",
      "name": "Senior development",
      "description": null,
      "unit_price": 12000,
      "quantity": "32.00",
      "order_index": 0
    },
    {
      "name": "Project management",
      "description": null,
      "unit_price": 11000,
      "quantity": "6.50",
      "order_index": 1
    }
  ]
}
```

- `entries` is a full replacement (upsert by `id` if present; insert if `id` absent; delete any existing entries not present in the array).
- All fields partial (only send what changed).

**Response 200**: Full invoice with entries (same as GET).

---

### `DELETE /invoices/{invoice}`

Delete an invoice.

**Permission**: `invoices:delete`

**Response 204**: No content.

---

### `POST /invoices/{invoice}/download`

Generate and return a signed download URL for the invoice PDF.

**Permission**: `invoices:download`

**Request body**:
```json
{ "with_e_invoice": false }
```

**Response 200**:
```json
{ "download_link": "https://…/exports/invoice-INV-2026-014-….pdf?signature=…" }
```

**Response 400**: `{ "error": true, "key": "pdf_renderer_is_not_configured", "message": "…" }` when Gotenberg is not available.

---

## Notes

- All monetary amounts in responses are in **cents** (integer).
- Computed fields (`subtotal`, `tax_amount`, `total`) are calculated server-side on every response; they are never stored.
- `logo_url` in invoice settings is a signed temporary URL; clients should not cache it indefinitely.
- The `entries` array in PUT uses a full-replacement merge: existing entries with matching `id` are updated; entries without `id` are created; entries present in DB but absent from the request are deleted.
