# Library & Estimation Modules — Reference Documentation

This document explains the two core modules of the estimation platform: the **Library** (master-data catalog) and **Estimation** (project cost-build) modules, and — most importantly — how the two are wired together. It reflects the codebase as of **2026-07-25**.

Stack: Laravel (multi-tenant, `routes/tenant.php`) + Inertia/React (`resources/js`). Every table described below lives in a **tenant** database (`database/migrations/tenant/*`), so each tenant has its own independent Library and set of Estimations.

---

## 1. Big picture

```
┌─────────────────────────┐        ┌──────────────────────────────────────┐
│         LIBRARY          │        │              ESTIMATION               │
│  (master data catalog)   │  used  │   (per-project cost build-up)         │
│                          │  by →  │                                        │
│ • Material List          │        │ • Estimation (header, type, scope)    │
│ • Labour List             │        │ • Organizers (Building/System/Sub)    │
│ • Productivity List       │        │ • Cost categories:                    │
│ • Tools & Equipment List  │        │   Material, Labour, Engineering,      │
│ • Assembly (kit) List     │        │   Tools & Equip., Management,         │
│ • Discipline hierarchy    │        │   Indirect, Overhead, Facilities      │
│ • Aliases (fuzzy match)   │        │ • Summary / Proposal / Revisions      │
└─────────────────────────┘        └──────────────────────────────────────┘
```

The Library is where prices, rates, and productivity norms are curated once. The Estimation module never invents its own pricing — every material/labour/tool/productivity cost row in an estimation is either a direct copy of a Library record's rate (at the moment it was pulled in) or a percentage derived from another estimation row. The **BOQ Bulk Import Wizard** is the main bridge between free-text client BOQs and the structured Library catalog — see §4.

---

## 2. The Library Module

### 2.1 Purpose

A per-tenant catalog of everything an estimator can price: materials, labour roles, productivity/activity norms (man-hours per unit of output), tools & equipment, and pre-built "assemblies" (kits of materials). Estimations pull from this catalog instead of every estimator re-typing prices.

### 2.2 Core entities

| Entity | Model | Table | Key fields |
|---|---|---|---|
| Material | `App\Models\MaterialList` | `material_lists` | `material_discipline_category_id`, `item_link_code`, `item_name`, `brand`, `model`, `uom`, `unit_price` (decimal 15,2), `wastage` (%), `is_productivity_linkable` |
| Labour role | `App\Models\LabourList` | `labour_lists` | `material_discipline_categories_id`, `role_name`, `skill_level`, `rate_per_hour`, `rate_per_month` |
| Productivity/activity | `App\Models\ProductivityList` | `productivity_lists` | `material_discipline_category_id` (nullable), `activity_code`, `activity_name`, `output_uom`, `man_hour_per_unit`, `output_quantity_per_day` |
| Tools & Equipment | `App\Models\ToolsEquipmentList` | `tools_equipment_lists` | `tools_equipment_id`, `name`, `rate_per_item` |
| Assembly (kit) | `App\Models\AssemblyList` | `assembly_lists` | `name`, `status` (draft/submitted), `linked_materials` (JSON id array), `quantities` (JSON) |

Adjacent "people" catalogs exist for other cost categories: `management_lists`, `engineering_design_lists`, `engineer_lists` — same shape, used by the Estimation Management/Engineering cost tabs.

**Pricing note:** `material_lists.unit_price` is the single source of truth for material price. There is **no price-history/versioning table** — updating it (via the item's own edit form, or `PATCH /material-lists/{id}/price`, or "Apply price to library" from a BOQ import) simply overwrites the value. Only `updated_by`/`updated_at` are recorded.

### 2.3 Discipline hierarchy (categorization)

`App\Models\MaterialDisciplineCategory` (table `material_discipline_categories`) is a self-referencing tree (`parent_discipline_id`). Three levels are used in practice:

1. **L1 – Discipline** (root) — fixed vocabulary: `Civil, Mechanical, Electrical, Plumbing`. Unlike lower levels, an unresolved discipline name is a **hard validation error**, never auto-created.
2. **L2 – Category** (child of discipline)
3. **L3 – Equipment System** — the leaf level. `MaterialList`, `LabourList`, and `ProductivityList` all attach here via a single FK (no many-to-many to categories). The code tolerates 1- or 2-level trees as a fallback.

`MaterialListService::getHierarchyTree()` builds the whole discipline → category → equipment-system tree in memory for the Library UI's tree/combobox, attaching per-node aliases and rolled-up material counts.

### 2.4 UOM (unit of measure) handling

Two independent, hand-synchronized synonym tables exist today:

- **Backend:** `App\Utils\UomNormalizer` (`app/Utils/UomNormalizer.php`) — `SYNONYM_MAP` of length/area/weight/volume/count synonyms → canonical unit + dimension (e.g. `mtr/mts/lm/rmt → 'm'`). **Not currently wired into any Library CRUD path** — materials are created with a free-text UOM string with no normalization at entry time.
- **Frontend:** `resources/js/utils/uom.ts` — mirrors the same synonym map plus a `BASE_CONVERSIONS` table and `resolveUom(sheetUom, libraryUom)`, which is what actually drives UOM matching **during BOQ import** (see §4.3).
- **`uom_conversions` table** (migration `2026_07_22`, seeded by `UomConversionSeeder`) stores the same conversion factors in the database (`decimal(18,8)`) — but **no application code reads it yet**. It appears to be groundwork for eventually making conversion factors admin-editable/DB-driven instead of hardcoded in `uom.ts`, but that wiring isn't done.

Because normalization only happens at import-matching time, the Library itself can accumulate inconsistent UOM spellings (`m`, `mtr`, `Metre`, …) for the same physical unit.

### 2.5 Aliases & fuzzy matching

Two tables let free-text BOQ descriptions resolve to structured Library records:

- **`material_node_aliases`** (`App\Models\MaterialNodeAlias`) — aliases for **hierarchy nodes** (discipline/category/equipment-system names). Alias uniqueness is scoped per node.
- **`material_item_aliases`** (`App\Models\MaterialItemAlias`) — aliases for **individual materials**. Alias uniqueness is **global** ("an alias must resolve to exactly one material unambiguously").

The match cascade for a free-text BOQ line (`BoqMaterialImportService::resolveMaterialLine()`) is:
1. **`exact`** — case-insensitive match against `material_lists.item_name`.
2. **`alias`** — normalized text found in `material_item_aliases`.
3. **`new`** — no match; the service still computes ranked **fuzzy suggestions** (PHP `similar_text()`, ≥40% threshold, top 5) so the UI can offer "did you mean…" even for unmatched rows.

A separate, more general resolver (`App\Services\Shared\HierarchyResolver`) handles **hierarchy node** matching (exact → alias → fuzzy suggestion at a 75% threshold, mints a placeholder ID for a brand-new node) — used for discipline/category/equipment-system resolution during bulk material uploads, but **not** for material-item matching in the BOQ wizard.

When a user accepts a fuzzy/alias match during BOQ import and opts to "save as alias," `BoqMaterialImportService::commit()` calls `MaterialItemAlias::firstOrCreate(...)` with `source = 'learned_from_import'` — so the alias table **learns** over time from accepted imports.

### 2.6 CRUD UI

Single Inertia page `resources/js/pages/Library/LibraryV2Page.tsx` → `LibraryShell.tsx`, tab-switched between: **Material List**, **Productivity List**, **Productivity Mapping** (dedicated screen for linking materials ↔ productivities), **Assembly** (kit builder), **People List** (management/engineer/engineering-design roles), plus legacy tabs (Engineering Design, Tools & Equipment, Project Facility, Company Overhead).

Backend: `App\Http\Controllers\EstimationLibrary\{MaterialListController, LabourListController, ProductivityListController}` + matching `*Service`/`*Repository` classes, routed under `routes/Library/*.php` behind a `feature:core.library` gate. Notable capabilities: paginated/searchable list, bulk CSV/Excel upload (queued job for large batches, or synchronous preview→commit for smaller ones), brand-variant bulk import (add a brand to an existing "skeleton" item), soft-delete guarded by productivity-pivot references.

### 2.7 Productivity linking (materials ↔ labour ↔ productivity)

Three pivot tables model how an "activity" consumes materials and labour:

- `productivity_material_pivots` — which materials a productivity activity consumes.
- `productivity_labour_pivots` (with pivot column `man_hours_per_unit`) — which labour roles the activity needs, and how many man-hours per unit of output *for that specific role*.
- `productivity_productivity_pivots` — lets one "parent" productivity group several sub-activities (a composite activity referencing simpler ones); saving a parent propagates its linked materials down into its linked sub-activities.

`MaterialList.is_productivity_linkable` flags materials meant to carry productivity data, used to filter the Productivity Mapping tab's material picker.

---

## 3. The Estimation Module

### 3.1 Purpose & classification axes

An **Estimation** (`App\Models\Estimation`, table `estimations`) is a versioned, per-project cost build-up. Three independent classification axes matter:

| Axis | Field | Values | Effect |
|---|---|---|---|
| Organization style | `estimation_type` | `BOQ`, `SYSTEM`, `BUILDING` | Controls how materials are grouped: flat BOQ vs. System→Sub-system vs. Building→System→Sub-system (see §3.2) |
| Pricing scope | `scope_type` | `FULL`, `SUPPLY`, `INSTALLATION` (+ `ENGINEERING`, `TESTING_COMMISSIONING`), legacy `INSTALLED` | Controls which cost tabs are visible/relevant on the View Estimation page (`estimationScopeConfig.ts`'s `SCOPE_TABS`) — e.g. `SUPPLY` only shows Material, Overhead, Company Facilities, Summary, Proposal |
| Revision state | `revision_type` / `revision_status` | `ORIGINAL`/`REVISED`, `ACTIVE`/`SUPERSEDED` | Tracks version history for the same `estimation_number` |

Workflow status (`status`) progresses `draft → submitted → approved/rejected → awarded/not_awarded`, optionally routed through a configurable approval workflow (`WorkflowInstanceService`) if the project has one configured; otherwise a manually picked `approver_id` is notified. Awarding an estimation graduates its linked Project from `tendering_bidding` to `on_going`.

### 3.2 Organizer hierarchy (Building / System / Sub-system)

`App\Models\EstimationOrganizer` (table `estimation_organizers`) is self-referencing (`parent_organizer_id`) and typed by `organizer_type` (`'building'` or `'system'`). `App\Models\EstimationSubSystem` (table `estimation_sub_systems`) is the third level.

- **BOQ** estimations don't use organizers at all — materials are grouped by a flat `section_id`/`subsection_id` on the cost row itself.
- **BUILDING** estimations: top-level organizers are `organizer_type='building'`; a System organizer can be nested under a building via `parent_organizer_id` → **Building → System → Sub-system**.
- **SYSTEM** estimations: organizers are always `organizer_type='system'` (no parent), but must carry a `parent_discipline_id` (a Main Discipline from the Library) → **System (keyed by discipline) → Sub-system**.

`BoqMaterialImportService::findOrCreateOrganizer()` / `findOrCreateSubSystemId()` do row-locked lookup-or-create of these structures during BOQ import, so importing the same building/system name twice reuses the existing organizer instead of duplicating it.

### 3.3 Cost categories

Every category follows the same pattern: `estimation_id` FK + a `*_list_id` FK back to the Library (nullable, with denormalized fields preserved for history) + a computed `total_cost`.

| Tab | Model / Table | Formula |
|---|---|---|
| **Material** | `EstimationMaterialCost` / `estimation_material_costs` | `material_cost = quantity × unit_cost` (where `unit_cost = library.unit_price × uom_factor`, see §4.4); `total_cost = material_cost + wastage_amount` |
| **Labour** | `EstimationLabourCost` / `estimation_labour_costs` | `daily_labour_cost = (working_hours + overtime) × hourly_rate`; `monthly_cost = daily_labour_cost × working_days_per_month`; `total_cost = (monthly_cost + accommodation + travel + food + custom) × quantity` |
| **Engineering** | `EstimationEngineeringCost` (+ `EstimationEngineeringCostEngineer`) | Design: `total_cost = base_cost + revision_cost` (`revision_cost` = 15% of base per revision). Engineer: `total_cost = rate_per_hour × total_hours × quantity` |
| **Tools & Equipment** | `EstimationToolsEquipmentCost` | `total_cost = quantity × unit_cost` (also tracked as `rate_per_month × duration_months`) |
| **Management** | `EstimationManagementCost` | `total_cost = rate_per_month × duration_months × quantity` |
| **Indirect** | Reuses `EstimationLabourCost` + `EstimationLabourIndirectCost` | `total_indirect_cost = Σ(custom_costs)` — a per-labour-row set of custom cost types (food/accommodation/travel/etc.), auto-creating a zero-quantity labour row if none exists |
| **Company Overhead** | `EstimationProjectOverheadContribution` + company-wide config | Company-level cost-**recovery allocation** (not a per-item cost): `contribution = project_value × overhead_percentage/100`. **Never included in the Proposal price.** |
| **Company Facilities** | `EstimationOverheadCost` | `total_cost = rate_per_month × duration_months (× quantity)` — a real project cost (e.g. site office rent) that **is** distributed into the proposal |

Each has its own `Controller` → `Service` → `Repository` triad under `app/Http/Controllers`, `app/Services/Estimation`, `app/Repository/Estimation`, plus a `store*Summary` action that persists rollups into a per-category `*_summary_schema` table.

### 3.4 Percent-of-main materials

`EstimationMaterialCost` supports modeling an accessory cost as a **percentage of another material's cost** instead of `quantity × unit_cost`, via `is_main_material`, `percent_of_main`, `main_material_cost_id`. UI: `AddPercentMaterialDialog.tsx` — pick a main material row, enter a %, live-preview `derivedCost = mainMaterial.materialCost × pct/100`. Backend validation makes `quantity`/`unit_cost` optional when `percent_of_main` is set, and requires `main_material_cost_id` in that case. These rows are grouped into their own stored section rather than one derived from a (possibly absent) linked library material.

### 3.5 Summary, Proposal, Revisions

- **Summary** (`EstimationSummaryService::getAllSummaries()`): pulls each category's summary-schema row (falling back to a live recalculation from detail rows), normalizes into `{title, subtotal, markup_percentage, markup_amount, total, breakdown}`, and sums a `grand_total` across categories.
- **Proposal** (`EstimationProposalService::calculateProposal()`, a documented 10-step algorithm): direct cost per material = `(material_cost × materialMultiplier) + (labour_cost × labourMultiplier)`; a project-wide indirect pool (Engineering + Management + Tools + Indirect + **Company Facilities**, each marked up) is allocated back into materials proportional to each item's share of direct cost; profit is applied on top of the resulting cost base. **Company Overhead % is explicitly excluded** — it's a corporate-level allocation handled separately, never folded into the client-facing proposal price.
- **Revisions**: `EstimationRepository::createRevision()` requires the parent to be `ACTIVE` + `approved`, and a `revision_reason`; creates a new `draft`/`REVISED`/`ACTIVE` row and flips all sibling revisions to `SUPERSEDED`. `EstimationCostCopyService::copyAllCosts()` then clones Organizers, Material/Labour/Engineering/Overhead(Facilities)/Management/Tools costs, and Proposal data into the new revision. **Known gap:** it does **not** copy `EstimationLabourIndirectCost` rows, summary-schema rollups, or `EstimationProjectOverheadContribution` rows — these are effectively reset on a new revision.

### 3.6 Key frontend pages (`resources/js/pages/Estimations/`)

- `CreateEstimationPage.tsx` — 2-step creation wizard (details → estimation type), with inline "create a new Project" support.
- `EditEstimationPage.tsx` — edit an existing estimation's header fields.
- `EstimationDashboardPage.tsx` — list/overview with KPI widgets.
- `EstimationDetailsPage.tsx` ("View Estimation") — the tabbed workspace shown in the app: Material, Labour, Engineering, Tools & Equipment, Management, Indirect, Company Overhead, Company Facilities, Summary, Proposal, Revision History (tabs filtered by `scope_type`).
- `BOQBulkImportPage.tsx` — the BOQ bulk-import wizard; see §4.

---

## 4. How Library and Estimation Connect: the BOQ Bulk Import Wizard

This is the main bridge between an unstructured client BOQ (Excel/CSV) and structured, priced Estimation rows pulled from the Library. UI: `resources/js/pages/Estimations/BOQBulkImportPage.tsx` (~2,800 lines). Backend: `App\Services\Estimation\BoqMaterialImportService` + `App\Http\Controllers\EstimationBoqImportController`.

### 4.1 Step 1 — Upload
User uploads an `.xlsx`/`.xls`/`.csv` with (at minimum) Material Name, Quantity, UOM columns. For **Building-based** estimations, the target building is pre-selected from the URL and a `system` column in the sheet assigns each row to a system per-row.

### 4.2 Step 2 — Map Materials
Each distinct BOQ description is resolved against the Library via `BoqMaterialImportService::resolveMaterialLine()` (see §2.5's match cascade: exact → alias → fuzzy-suggested/new). The UI shows an "Exact"/"Alias"/"Fuzzy NN%" badge per row and lets the user confirm or manually pick a different Library material. Unmatched rows can be left "unmapped" (skipped on import) or (in other flows) trigger creation of a new Library item.

### 4.3 Step 3 — UOM Conversion
For every mapped row, the frontend's `resolveUom(sheetUom, libraryUom)` (`resources/js/utils/uom.ts`) compares the BOQ sheet's unit against the matched Library item's unit:

- **`match`** — same canonical unit, factor = 1, nothing to do.
- **`auto_convert`** — different but convertible units within the same dimension (e.g. `cm → m`, `sqcm → sqm`); the exact factor is looked up from `uom.ts`'s hardcoded `BASE_CONVERSIONS` table and pre-filled. The input is shown rounded to 2 decimals for readability, but the *exact* unrounded factor is what's actually stored in state — an **"!" info icon** next to the factor reveals the true value and the "converted from X to Y" units on click (added so users aren't misled when a factor like `0.0001` displays as `0.00`).
- **`needs_factor`** — same dimension but no built-in conversion path (or a `count`-dimension mismatch, which is never auto-converted); the user must type a factor manually.
- **`incompatible` / `unknown`** — different physical dimensions, or an unrecognized unit string; these rows are **blocked** from import unless the user explicitly overrides with a manual factor.

### 4.4 Step 4 — Review & Import
Shows the final per-row breakdown (Qty, Sheet UOM, System, Library Material, Size, Brand/Model, Factor, Unit Rate, Total, Productivity) before commit. The Factor column here is **read-only** — it just displays what Step 3 already resolved, with the same "!" info popover for the exact value. Users can also assign one or more Library **productivity** activities to a BOQ line here (via a sidebar populated from `materialProductivityMap`, sourced from `MaterialListService::handleGetMaterialListWithProductivityList()`), and can override/apply a different unit price — optionally writing that price back to the Library item permanently.

On **Commit** (`POST /{id}/boq-import/commit`), `BoqMaterialImportService::commit()`:
1. Resolves/creates the Building→System→Sub-system organizer structure for each row (§3.2).
2. Aggregates rows sharing the same material + organizer + sub-system + productivity into a single line.
3. Calls into `EstimationMaterialCostRepository`, which computes:
   ```
   unit_cost      = (unit_price_override ?? library.unit_price) × uom_factor
   material_cost  = quantity × unit_cost
   wastage_amount = material_cost × (library.wastage / 100)
   total_cost     = material_cost + wastage_amount
   ```
4. Creates one `EstimationMaterialCost` row per aggregated line, and — if a productivity was assigned — corresponding `EstimationLabourCost` rows (man-hours × labour rate, via the productivity's linked labour roles from §2.7).
5. If the user opted to save an accepted alias/match, persists a new `MaterialItemAlias` (§2.5's "learning" loop).

### 4.5 Precision note (fixed 2026-07-24/25)

Because `uom_factor` can be extremely small relative to the library's unit price (e.g. `sqcm → sqm` is a `10,000×` ratio), the resulting `unit_cost` can legitimately be sub-cent (e.g. `₹0.001`). The `estimation_material_costs.unit_cost` column was originally `decimal(15,2)`, which silently truncated such values to `0.00` at the database level — not a display bug, a real data-loss bug. Fixed via:
- Migration `2026_07_24_000001_increase_unit_cost_precision_on_estimation_material_costs.php` — widens the column to `decimal(18,8)`.
- `EstimationMaterialCost` model cast for `unit_cost` changed from `'decimal:2'` to `'decimal:8'` (the cast would have re-truncated the value on read even after the column was widened).
- Frontend `MaterialCost.tsx`'s Unit Cost cell now formats with `maximumFractionDigits: 8` instead of the browser default (~3).

**Caveat:** rows imported *before* this fix already have their true unit cost permanently lost (rounded to `0.00` at insert time) — the migration only prevents the issue going forward; existing affected rows need re-import or manual correction.

### 4.6 Other Library ↔ Estimation touch-points (outside the BOQ wizard)

- **Direct material-cost CRUD**: `EstimationMaterialCostController`/`Service` also lets a user add a single material cost row directly (not via bulk BOQ import), still referencing `material_list_id` and pulling `unit_price`/`wastage` from the Library at add-time.
- **Productivity Mapping**: maintained entirely in the Library UI (§2.7), consumed read-only by the Estimation side when assigning productivities to BOQ lines.
- **Tools/Management/Engineering costs**: each has its own "pick from Library" flow analogous to materials, pulling `rate_per_item` / `rate_per_month` / `rate_per_hour` at the time a cost row is created.
- **Revision copies** preserve Library linkage IDs (`material_list_id`, `labour_list_id`, etc.) when cloning cost rows for a new revision (§3.5).

---

## 5. Known gaps / things not yet fully wired (as of this writing)

- `App\Utils\UomNormalizer` (PHP) and the `uom_conversions` DB table are **not consumed** anywhere yet — UOM matching during BOQ import runs entirely off the hardcoded TypeScript tables in `resources/js/utils/uom.ts`. Moving conversion factors server-side/DB-driven would require wiring these up.
- No CRUD screen exists for browsing/editing `material_item_aliases` or `material_node_aliases` directly — aliases are only created implicitly (bulk-upload hierarchy resolution, or the BOQ import "save as alias" checkbox).
- No price-history/versioning for `material_lists.unit_price`, `labour_lists.rate_per_hour/month`, or `tools_equipment_lists.rate_per_item` — every update overwrites the previous value with no audit trail beyond `updated_by`/`updated_at`.
- `EstimationCostCopyService::copyAllCosts()` (used when creating a revision) does not copy `EstimationLabourIndirectCost`, summary-schema rollups, or `EstimationProjectOverheadContribution` rows — these reset on a new revision.
- A separate, older "Material Master" catalog (`app/Services/MaterialMasterService.php`, `MasterMaterial`/`MaterialMasterCategory` models) exists in parallel to the Library's `MaterialList` — appears to be a legacy/alternate catalog, not integrated with the BOQ import flow described above.
