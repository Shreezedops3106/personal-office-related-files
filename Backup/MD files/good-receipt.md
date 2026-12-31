# Good Receipt (GRN) — Reference Documentation

This document explains how the **Good Receipt Note (GRN)** feature works end-to-end in ZedOps —
data model, backend flow, approval integration, stock impact, and the frontend UI. It reflects
the codebase as of **2026-08-18**.

Stack: Laravel (multi-tenant, `stancl/tenancy`) + Inertia/React. GRN data lives in the **tenant**
database, scoped per tenant/project.

---

## 1. Big picture

A Good Receipt records materials **physically received** into a warehouse. It can originate from
one of five sources (the `type` field), goes through an optional draft stage, then an approval
stage (either a configured multi-step **workflow**, or a simple **manual approver list**), and
once approved it becomes part of the computed stock balance for its warehouse/project.

```
┌───────────────┐     ┌────────────────────┐     ┌───────────────────┐     ┌───────────────┐
│  Source doc     │ →   │   Good Receipt      │ →   │     Approval        │ →   │     Stock       │
│  PO / TR /      │     │  (draft → completed) │     │  workflow OR manual │     │ (computed on   │
│  Delivery Note /│     │  header + line items │     │  approve/reject/    │     │  read from     │
│  ad-hoc         │     │                      │     │  return             │     │  approved GRs) │
└───────────────┘     └────────────────────┘     └───────────────────┘     └───────────────┘
```

There is **no incremental stock ledger**. Stock balance is computed live by summing accepted
quantities from qualifying `GoodReceiptItem` rows minus issued quantities from Delivery Notes —
see §7.

---

## 2. Data model

### `GoodReceipt` (`app/Models/GoodReceipt.php`, table `good_receipts`)

| Field | Notes |
|---|---|
| `good_receipt_no` | Auto-generated (e.g. `GR-00001`), unique — see §5.5 |
| `project_id` | Nullable while `status='draft'` |
| `warehouse_id` | The PO's/TR's delivery warehouse (`warehouse()` relation) |
| `receipt_location_id` | The receiving warehouse shown as "Warehouse" in the UI (`location()` relation) — a *second*, separate warehouse FK |
| `type` | `po \| tr \| petty_cash \| machinery \| hire_vendor` (plus internal `manual_stock`, used only for manual stock adjustments elsewhere, excluded from GRN listing/export) |
| `purchase_order_id`, `transfer_id`, `delivery_note_id` | Origin document links, mutually relevant depending on `type` (§6) |
| `vendor_id`, `supplier_location`, `receipt_location` | Vendor-facing fields |
| `employee_name` | Only used for `petty_cash` |
| `status` | `draft \| completed` — save-as-draft vs. submit |
| `approved_status` | `null` (pending) `\| approved \| rejected \| returned` — the approval outcome, independent of `status` |
| `approver_id` | JSON array of user IDs (manual-approval mode only) — **not cast**, hand-`json_decode`d throughout |
| `requires_approval` | `true` iff `approver_id` is non-empty at submission time |
| `attachments`, `dynamic_fields` | JSON |
| `rejection_reason` | Set on manual reject |

Relationships: `items` (hasMany `GoodReceiptItem`), `project`, `warehouse`, `location`
(`receipt_location_id`), `purchaseOrder`, `transferRequest` (fk `transfer_id`), `vendor`,
`deliveryNote`, `linkedDeliveryNotes` (siblings sharing the same `transfer_id`), `creator`,
`approvedBy`, `workflowInstance`, `purchaseReturn` (hasMany, fk `good_receipt_id`).

### `GoodReceiptItem` (`app/Models/GoodReceiptItem.php`, table `good_receipt_items`)

| Field | Meaning |
|---|---|
| `material_id`, `item_code`, `item_name`, `uom`, `unit_price`, `total_amount` | Line identity/pricing |
| `receipt_quantity` | The ordered/required cap for this line (from the source PO/TR/DN) |
| `accepted_quantity` | **Cumulative** total accepted so far across all receipts against this line |
| `current_received_quantity` | The amount accepted **in this specific submission** (delta) |
| `rejected_quantity` | Cumulative rejected qty, validated `<= receipt_quantity` |
| `rejected_reason`, `rejected_reason_type`, `attachments` | Rejection evidence |

Note: the frontend currently submits `accepted_quantity` and `current_received_quantity` as the
*same* value (`received_qty`) rather than truly tracking a running cumulative total client-side —
worth verifying against real multi-partial-delivery scenarios if that distinction matters.
`current_rejected_quantity` is validated on input but is **not** a persisted column — it's folded
into `rejected_quantity` before save.

---

## 3. The `type` field — five ways a GRN can originate

| `type` | Origin | Behavior |
|---|---|---|
| **`po`** (Through PO) | `PurchaseOrder` | Vendor + PO selected. Blocks a second GRN against a PO with `delivery_status='delivered'`, and blocks a second **pending** GRN (`status=completed`, `approved_status=null`) against the same PO. On approval, syncs the PO's item levels via `PurchaseOrderService::updateItemsLevels()`. |
| **`tr`** (Transfer Request) | `TransferRequest` | Requires selecting both the TR and a specific Delivery Note (issue) generated from it. On approval, syncs TR item levels via `TransferRequestService::updateTrItemsLevels()`. |
| **`petty_cash`** | None (ad hoc) | No PO/TR reference; line items added manually from the Material Master. `receipt_quantity` = `received_qty` directly — there's no "ordered" quantity. Uses `employee_name`/`supplier_location`/`receipt_location` instead of vendor fields. |
| **`machinery`** (Fabrication) | `DeliveryNote` directly | Raised directly against a Delivery Note/Material Issue, not via a TR. One GRN per Delivery Note is enforced. |
| **`hire_vendor`** (Sub-contractor) | `DeliveryNote` directly | Same direct-DN-linked behavior as `machinery`, different DN issue-type filter. |

These core linking fields (`project_id`, `warehouse_id`, `type`, `purchase_order_id`,
`transfer_id`) are set once at creation and are **immutable on edit** — the update flow strips
them from the payload before saving.

---

## 4. Lifecycle

### 4.1 Create (draft or submit)

`GoodReceiptController::store` → `GoodReceiptService::handleStoreGoodReceipt()`:

1. Validate `status in [draft, completed]`, then build a **dynamic validation rule set** —
   `warehouse_id`/`project_id` become optional for drafts; `purchase_order_id`/`transfer_id`
   requirements toggle based on `type`; `approver_id` becomes required *only if* the project has
   no configured approval workflow for tool `grn` (checked via
   `WorkflowInstanceRepository::findTemplateForProject`).
2. **PO guard** (completed + `type=po`): reject if the PO is already `delivery_status=delivered`,
   or if another GRN is already pending against it.
3. **Quantity/rejection validation** (non-draft): for each item, `current_received_quantity +
   current_rejected_quantity` (+ previously-accepted, for `po`) must reconcile against the
   source's `issued_quantity`; a non-empty `rejected_reason` is required wherever
   `current_rejected_quantity > 0`.
4. **One-GRN-per-Delivery-Note guard** for `machinery`/`hire_vendor`.
5. In a DB transaction: uploads header attachments to S3 (`good-receipt-attachments`) and
   per-item attachments (`good-receipt-item-attachments`); generates `good_receipt_no`; sets
   `requires_approval` from whether `approver_id` was supplied; forces `approved_status = null`
   for non-drafts; creates the `GoodReceipt` + `GoodReceiptItem` rows.
6. If not a draft: either creates a **workflow instance** (§5) if a template exists for the
   project, or emails/notifies the listed **manual approvers**.
7. Logs an `ActivityLogger` entry (`module=material_tracking`, `tool=good_receipt`,
   `action=created`).

> Note: PO/TR fulfillment-level syncing does **not** happen synchronously on create — only on
> approval (§5). The relevant call is present in the code but currently commented out.

### 4.2 Edit / resubmit

`handleUpdateGoodReceipt()` follows the same validation logic, but:

- Strips `project_id`/`warehouse_id`/`type`/`purchase_order_id`/`transfer_id` from the payload
  (immutable after creation).
- **Fully replaces** the item set (deletes existing `GoodReceiptItem` rows, recreates them) rather
  than upserting.
- Resets `approved_status = null` again for non-drafts (re-submission clears any prior outcome).
- **Re-triggers a new workflow instance** when the record is moving out of `draft`, or out of a
  previously `returned` state — this is how a returned/rejected GRN re-enters approval after the
  user fixes and resubmits it.

Only the record's own **creator** can edit it, and only while it is `draft` or `approved_status
= returned` (enforced by the frontend `GoodReceiptDetailsPage`/`GoodReceiptListTable` conditions;
mirrors backend re-submission logic).

### 4.3 Delete

`handleDeleteGoodReceipt()` — deletes the GR (items cascade at the DB level), logs
`action=deleted`. No restriction found beyond the general `.none`/`.read-only` permission checks.

---

## 5. Approval

A GRN uses **one of two mutually-exclusive approval modes**, decided at submission time by
whether the project has a configured workflow template for tool `grn`:

### 5.1 Workflow-based approval (multi-step)

- `WorkflowInstanceService::createInstanceForEntity($gr, 'good_receipt', 'grn')` creates a
  `WorkflowInstance` from the project's `grn` template and notifies the first step's role
  holders. Skipped if an active instance already exists, or the GR is a draft.
- Step actions (`approve`/`reject`/`return`, with optional `notes`) go through
  `ApprovalActionService::performWorkflowStep()` → `WorkflowInstanceService::handleStepResponse()`.
- When the workflow instance reaches a terminal state,
  `WorkflowEntityStatusService::syncEntityStatus('good_receipt', $id, $workflowStatus)` maps:
  - workflow `completed` → GR `approved_status = 'approved'`
  - workflow `rejected` → GR `approved_status = 'rejected'`
  - workflow `returned` → GR `approved_status = 'returned'`
  On approval, this is also where `GoodReceiptService::updateAssociatedRequestLevels()` gets
  called for the workflow path — syncing the linked PO/TR fulfilled quantities.
- Registered in `config/approval_entities.php` under key `good_receipt`
  (`status_field=approved_status`, `pending_values=[pending, null]`, `draft_field=status`,
  `draft_values=[draft]`) so it participates in the generic cross-entity Approvals Inbox.

### 5.2 Manual approval (approver list, no workflow template)

- The create/edit form requires an `approver_id` array; those users see an Approve/Reject control
  on the GRN details page.
- `GoodReceiptController::updateStatus` → `GoodReceiptService::handleUpdateStatus()`:
  1. Guards: `ActiveWorkflowApprovalGuard::assertManualApprovalAllowed('good_receipt', $id)`
     throws if an active workflow instance exists for this record (forces workflow-mode records
     through the workflow endpoint instead).
  2. Authorization: the current user must be present in the GR's `approver_id` list.
  3. If rejecting a `machinery`/`hire_vendor`/`tr` GRN linked to a Delivery Note, that DN's
     `delivery_status` is reset to `unreserved` (frees the stock reservation).
  4. Sets `approved_by`, `approved_status`; on **approve**, clears any prior rejection reason and
     calls `updateAssociatedRequestLevels()` to sync PO/TR item levels — the manual-path
     equivalent of the workflow's terminal-state hook.
  5. Notifies the GR's creator of the outcome; logs `action=status_updated`.

This dual-path design is covered directly by
`tests/Feature/Api/ApprovalsApiTest.php::test_active_workflow_guard_blocks_manual_approval`.

### 5.3 Status reference

| Field | Values | Meaning |
|---|---|---|
| `status` | `draft`, `completed` | Whether the record has been submitted at all |
| `approved_status` | `null`, `approved`, `rejected`, `returned` | Outcome of the approval step (`returned` is workflow-only — manual approval never sets it) |

There is **no Policy class** and **no Form Request class** for GRN — authorization is inline
Spatie `hasPermissionTo()` checks in the controller (`supplychain.material_tracking.good_receipt.
none|read-only|own-data`), and validation lives entirely in `GoodReceiptService`'s `$rule` array
plus a couple of manual-check methods.

---

## 6. Related entities

| Entity | Relationship to GRN |
|---|---|
| `PurchaseOrder` | `purchase_order_id`; `PurchaseOrder::purchaseOrderLogs()` surfaces approved GRs against it |
| `TransferRequest` | `transfer_id`; `TransferRequest::goodReceipts()` surfaces approved GRs against it |
| `DeliveryNote` | `delivery_note_id` (direct link for `tr`/`machinery`/`hire_vendor`); rejecting a GRN linked to a DN resets that DN to `unreserved` |
| `Vendor` | `vendor_id` (for `type=po`) |
| `WareHouse` | Two separate FKs — `warehouse_id` and `receipt_location_id` |
| `PurchaseReturn` | hasMany on `good_receipt_id` — a return is raised *against* an approved GRN |

A GRN can be created directly from a Delivery Note ("Create GRN" action) — the frontend passes
`?from_material_issue=<id>` to the create page, which prefills and **locks** the source fields
(§8.2).

---

## 7. Stock impact — computed, not incremental

There is no stock-ledger table that a GRN approval writes to. Current stock is computed **live**
by `StockRepository`/`StockService` by summing `GoodReceiptItem.accepted_quantity` (inbound)
across all `GoodReceipt` rows that satisfy:

```php
->where('status', '!=', 'draft')
->where(function ($q) {
    $q->where('requires_approval', false)
      ->orWhere('approved_status', 'approved');
})
```

i.e. a GRN contributes to stock as soon as it's submitted **if it needed no approver**, or only
once `approved_status = 'approved'` if it did. Rejected/returned/pending GRNs contribute nothing.
Issued/outbound quantities are subtracted from Delivery Note items, with rejected-from-DN
quantities netted out so a rejected GRN line doesn't double-count as "issued but never received."

**Practical implication:** approving a GRN doesn't run a stock-mutation step — it flips
`approved_status`, which changes the result of every stock-read query that filters on that flag.

---

## 8. Backend surface

### 8.1 Routes (`routes/MaterialTracking/GoodReceipt.php`, prefix `material-tracking/good-receipt`)

| Method | Path | Action | Name |
|---|---|---|---|
| GET | `/` | `index` (JSON list) | `mt-good-receipts.index` |
| GET | `/create` | `create` (Inertia page) | `good-receipts.create` |
| GET | `/{id}/edit` | `edit` (Inertia page) | `good-receipts.edit` |
| GET | `/{id}/view` | `view` (Inertia page) | `good-receipts.view` |
| POST | `/store` | `store` | `mt-good-receipts.store` |
| GET | `/show/{id}` | `show` (JSON detail) | `good-receipts.show` |
| PUT | `/update/{id}` | `update` | `good-receipts.update-item` |
| GET | `/destroy/{id}` | `destroy` | `mt-good-receipts.destroy` |
| PUT | `/update-status/{id}` | `updateStatus` | `good-receipts.update-status` |

A separate `App\Http\Controllers\Api\GoodReceiptController` exists but its `apiResource` route is
commented out in `routes/tenant-api.php` — currently dead code; the app uses the web/Inertia
routes above for all GRN traffic (several of which return JSON directly).

Also: `GET /reports/good-receipt/{id}` (`reports.generate-good-receipt`) generates a PDF via the
`report.gr_report` Blade view; `GET .../good-receipt/{id}/activity` feeds the Activity tab.

### 8.2 CSV export

`GoodReceiptCsvExportService::generateGoodReceiptCsvContent()` — filters by `type`, `project_id`,
`warehouse_id`, `status`, `approved_status`, date range, free text; excludes `manual_stock`;
respects `own-data` scoping. Triggered from the list page's Export button via the generic
`bulk-export.csv` endpoint (`module=good_receipt`), queued asynchronously.

---

## 9. Frontend

### 9.1 Pages

- `GoodReceiptCreateEditPage.tsx` — thin wrapper; header Save-as-Draft/Submit buttons drive
  `CreateEditGoodReceiptForm` via an imperative ref.
- `GoodReceiptDetailsPage.tsx` — Details/Activity tabs, a Workflow side-panel
  (`CurrentWorkflowTimeline` + `WorkflowHistoryTimeline`), PDF export button, and an Edit button
  gated on creator + draft/returned state.

### 9.2 `CreateEditGoodReceiptForm.tsx`

- Zod schema mirrors the backend's conditional-required-field logic per `type`, plus per-item
  refinements (received + rejected ≤ cap, rejection reason required when rejected qty > 0,
  received + rejected ≤ issued when a Delivery Note is linked). Approver requirement is injected
  dynamically via `useWorkflowAvailability(project_id, 'grn')` — mirroring the backend exactly.
- Type-specific pickers auto-fill downstream fields: selecting a PO fills vendor/project/
  warehouse/line items; selecting a TR fills the delivery location and fetches its Delivery
  Notes; selecting a Delivery Note (direct `machinery`/`hire_vendor` flow) fills warehouse and
  seeds items with `issued_quantity`.
- The Delivery Note picker for direct types server-filters out DNs that already have a non-draft
  GRN, enforcing the one-GRN-per-DN rule client-side too.
- The "prefill from Material Issue" flow (`?from_material_issue=<id>`) loads the source DN, maps
  its issue type to a receipt type, and **locks** the source fields so the origin can't be
  changed once prefilled.
- No dedicated `resources/js/services/goodReceiptService.ts` exists — CRUD calls are made
  directly from components via Inertia `router` (create/update) or `axios` (list/delete/status).

### 9.3 List & details

- `GoodReceiptListTable.tsx` — requires a serial-number configuration for `good_receipt` to exist
  before showing the Create button; filters by search/project/type; Edit action only shown to the
  creator while `status='draft'`.
- `GRNDetailsCard.tsx` — header summary with type-conditional fields (PO/vendor for `po`, TR/
  issue number for `tr`, employee/supplier for `petty_cash`); the Approve/Reject control only
  renders for a listed approver on a pending, non-draft record.
- `GRNDetailsMainContent.tsx` — line-item table with a computed "Fully/Partially Received" badge
  and a separate rejection-reasons panel.
- `GoodReceiptLineItem.tsx` — renders two different table shapes: a simplified one for
  `petty_cash` (no "ordered qty"/rejection columns, since there's no source document), and a full
  one for the other four types (ordered/issued/previously-accepted/accepted/rejected/balance).

---

## 10. Known gaps / things to double-check before relying on them

- `Vendor::goodReceipts()` joins on `vendor_location_id`, which doesn't match the `vendor_id`
  column actually used elsewhere on `GoodReceipt` — looks like a stale/unused relation, not
  something to build on.
- The private `updateStatus()` method in `GoodReceiptService` (which would auto-flip the GR's own
  `status` between `partially_filled`/`full_filled` and cascade to linked Delivery Notes
  immediately on submission) is present but its call site is commented out — the GR's `status`
  field today is only ever `draft` or `completed`.
- `GoodReceiptCsvExportService`'s "Receipt Type" label mapping doesn't cover `machinery`/
  `hire_vendor` — those export with their raw type value instead of a friendly label.
- The frontend submits `accepted_quantity` and `current_received_quantity` as the same value on
  every save rather than computing a true running cumulative — verify against real multi-partial-
  delivery PO scenarios if that distinction becomes load-bearing.
