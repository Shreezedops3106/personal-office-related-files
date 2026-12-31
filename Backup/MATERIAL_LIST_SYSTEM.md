# Material List System — Technical Reference

This document describes how the Material List and Assembly features work in the Library module of this Laravel + React (Inertia) app. It covers data structures, API endpoints, frontend behaviour, and the key design decisions.

---

## 1. Database Tables

### `material_lists`
The core table. Every row is one "option" for a material — a specific brand/model/price at a specific size.

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `material_list_id` | string | External reference code (e.g. `ML-0001`), not a FK |
| `material_discipline_category_id` | FK | Points to the 4th-level category node (the Equipment System leaf) |
| `item_link_code` | nullable string | 3-part code: `M-{component}-{size}` (e.g. `M-01-03`) — groups all brand variants of the same item+size |
| `item_name` | string | Component type name (e.g. "Busbar", "Steel Pipes") |
| `description` | nullable text | The size/variant (e.g. "size4'", "600x") |
| `brand` | nullable string | |
| `model` | nullable string | |
| `uom` | nullable string | Unit of measure |
| `unit_price` | nullable decimal(15,2) | |
| `notes` | nullable text | |
| `country` | nullable string | Origin country |
| `wastage` | nullable int | Wastage % |
| `rate_source` | nullable string | |
| `is_productivity_linkable` | boolean | Whether this material can be linked to a productivity activity |

### `material_discipline_categories`
A single self-referencing tree. Stores 4 levels:
1. **Discipline** (root, `parent_discipline_id = null`) — e.g. "Electrical", "Mechanical"
2. **Category** (child of Discipline) — e.g. "LV Distribution", "HVAC Installer"
3. **Equipment System** (child of Category) — e.g. "Distribution Board", "Chilled Water System"
4. **Component Type** (child of Equipment System) — e.g. "MCB", "Centrifugal Pump"

> **Note**: `material_lists.material_discipline_category_id` always points to the 4th level (Component Type). Navigation up the tree is done by walking `parent_discipline_id` recursively.

### `assembly_lists`
Each row is a named bundle of materials.

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `name` | string | e.g. "Electrical Panel Bundle" |
| `status` | enum | `draft` or `submitted` (submitted = read-only) |
| `linked_materials` | JSON array | Ordered list of `material_list.id` values |
| `quantities` | JSON object | `{"<material_id>": <qty>}` map |
| `created_by` / `updated_by` | FK → users | |

---

## 2. The Skeleton + Branded Record Pattern

A single material (e.g. "Busbar · 600x") is represented by **multiple rows** in `material_lists`:

- **Skeleton record**: `brand = null`, `model = null`, `unit_price = null`. Acts as the canonical placeholder that holds the `item_link_code` for the (item_name, description, category) combination. Created first when a new component size is added.
- **Branded records**: `brand = "ABB"`, `model = "Type-B600"`, `unit_price = 150.00`. One row per brand option. Each shares the same `item_link_code` as the skeleton.

The `item_link_code` (`M-{component}-{size}`) ties all variants of the same item+size together. The first two segments (`M-{component}`) identify the component type across all sizes.

**Code generation logic** (`MaterialItemCodeService`):
- Component number is assigned per equipment system — counts existing components in that category
- Size number is assigned per component type — counts existing sizes for that item_name in that category
- All brand variants of the same (category + item_name + description) share the same 3-part code

---

## 3. Material List Tab — Frontend

**File**: `resources/js/components/library/v2/MaterialTab.tsx`
**Hook**: `resources/js/components/library/v2/hooks/useMaterialTree.ts`

### How the tree loads

The tree is a 4-level hierarchy shown in the **left panel**:

```
Discipline → Category → Equipment System → [Component names listed as leaf buttons]
```

Loading is progressive and non-blocking:
1. On mount, fetches all root disciplines (level 1) via `GET /estimationlibrary/material-discipline-categories?type=main`
2. `setLoading(false)` is called immediately — disciplines render without waiting for deeper levels
3. In parallel, for each discipline, fetches its categories (level 2) → as each arrives, immediately fires equipment system requests (level 3) in parallel
4. Material rows (level 4 data) are fetched on-demand when a user expands an Equipment System node OR clicks a Component Type leaf

### Right panel — Component detail view

When a user clicks a component leaf (e.g. "Busbar"), the right panel shows:
- **By-size breakdown**: Skeleton rows group sizes; the `description` field is the size label
- **Brands table**: Rows where `brand` or `model` or `uom` or `unit_price` is non-null are "filled" and shown in the brands table
- **Skeleton row** is hidden from the brands table — it is only used for the "Add Brand" action (to get the item_link_code for the new brand row)

`isFilled(row)` = `!!(row.brand || row.model || row.uom || row.unit_price != null)`

### Global search

When a search term is entered:
- The tree filters at all levels (disc → cat → equip → component name)
- All unloaded equipment system IDs are immediately requested in parallel (`fetchAllMaterials`) so brand/model fields are searchable
- Search results are shown in a flat table on the right panel (only filled rows)
- Search debounces 500ms to avoid a request on every keystroke

### CRUD

- **Add Material** — opens a slide-over form; creates a new row, auto-generates item_link_code
- **Add to {component}** — pre-fills the form with the current component's context
- **Add Brand** (+) button on size row — opens a dialog pre-filled with the skeleton row's item_link_code, creating a new branded variant of the same size
- **Edit** — updates the existing row
- **Delete** — if the deleted row is the last filled row for that size, instead of deleting it hard, it is **converted back to a skeleton**: all brand/model/uom/price fields are set to null, preserving the item_link_code
- **Bulk Upload** — CSV/Excel upload processed via a queue job; discipline hierarchy is auto-created if missing

---

## 4. Assembly Tab — Frontend

**File**: `resources/js/components/library/v2/AssemblyTab.tsx`

The Assembly tab lives inside the Material List tab (sub-tab toggle: Materials / Assembly).

### Data loaded on mount

Two parallel requests:
1. `GET /estimationlibrary/assembly-lists` → all assemblies with their resolved materials
2. `GET /estimationlibrary/assembly-lists/all-materials` → flat list of all materials (for the picker)

### Assembly card display

Each assembly renders as a card:
- **Header**: index number, assembly name, material count, status badge (Draft/Submitted), discipline tags, assembly total, edit/delete/collapse buttons
- **Assembly total**: `sum(unit_price × qty)` across all linked materials (only materials with a non-null price contribute)
- **Material table**: 5 equally-spaced columns (`table-fixed`, each `w-1/5`): Material, Size, Qty, Unit Price, Total
  - Row total = `unit_price × qty` (shown as `—` if price is null)
- Submitted assemblies are **read-only** — no edit button shown

### Create / Edit flow (2-step modal)

**Step 1** (create only): Enter assembly name  
**Step 2**: Material picker modal
- Upper half: scrollable checkbox list of all materials (`allMaterials` data) with search
- Each material row shows: `item_name · size · brand · model` + price on the right
- Lower half: selected materials with inline qty inputs
- Save as Draft → `status: 'draft'`; Submit → `status: 'submitted'`
- Submitted assemblies CANNOT be re-edited (backend enforces 403)

### Inline rename
Draft assemblies show a pencil icon next to the name. Click → inline `<input>` with blur/Enter/Escape handlers. Sends `PUT /assembly-lists/{id}` with `{ name }` only.

---

## 5. API Endpoints

### Material List endpoints

| Route name | Method + Path | Description |
|---|---|---|
| `material-discipline-categories.list` | `GET /estimationlibrary/material-discipline-categories` | Fetches tree nodes. Params: `type=main\|sub`, `parent_discipline_id`, `per_page` |
| `material-lists.list` | `GET /estimationlibrary/material-lists/{material_discipline_category_id}` | Paginated materials for a category. Params: `per_page`, `search`, `productivity_linkable_only` |
| `material-lists.store` | `POST /estimationlibrary/material-lists` | Create a material record |
| `material-lists.update` | `PUT /estimationlibrary/material-lists/{id}` | Update a material record |
| `material-lists.destroy` | `DELETE /estimationlibrary/material-lists/{id}` | Hard delete (if no productivity link) |
| `materials-for-mapping` | `GET /estimationlibrary/materials-for-mapping` | Lean endpoint for Productivity Mapping tab: unique materials with resolved discipline names, no pricing or productivity relations |

### Assembly endpoints

| Route name | Method + Path | Description |
|---|---|---|
| `assembly-lists.index` | `GET /estimationlibrary/assembly-lists` | All assemblies with fully resolved material data (prices, quantities, discipline tags) |
| `assembly-lists.all-materials` | `GET /estimationlibrary/assembly-lists/all-materials` | Flat list of all `material_lists` records for the picker dropdown, with sibling price fallback applied |
| `assembly-lists.store` | `POST /estimationlibrary/assembly-lists` | Create assembly. Body: `{ name, status, linked_materials: [id,...], quantities: {"id": qty} }` |
| `assembly-lists.update` | `PUT /estimationlibrary/assembly-lists/{id}` | Update assembly. Blocked if status=submitted. Accepts any subset of fields |
| `assembly-lists.destroy` | `DELETE /estimationlibrary/assembly-lists/{id}` | Delete assembly |

---

## 6. Assembly Index — Backend Logic (`AssemblyListController@index`)

This endpoint does significant server-side work per request:

1. Load all assemblies ordered by `created_at desc`
2. Load the entire `material_discipline_categories` table into memory (one query), keyed by id
3. Build a recursive closure `$rootName(mdcId)` that walks up `parent_discipline_id` to get the root discipline name
4. For each assembly:
   a. Fetch linked `MaterialList` records by their IDs (one query per assembly, selecting 8 columns)
   b. Run the **sibling price fallback** (see section 7) to fill in null prices
   c. Build the `linked_materials` array with `id, item_name, size, item_code, brand, uom, unit_price, discipline`
   d. Apply quantities from the JSON `quantities` map (fallback to qty=1 if missing)
   e. Collect unique root discipline names as `discipline_tags`
5. Return the assembled response as a plain JSON array (no pagination)

---

## 7. Sibling Price Fallback Logic

Both `index()` and `allMaterials()` use the same two-pass fallback for `material_lists` records where `unit_price IS NULL`:

**Pass 1 — same `(item_name, description)`**:  
Query for another row with the same `item_name` AND `description` AND `unit_price IS NOT NULL`, ordered by cheapest price. This covers the common case where a skeleton record exists alongside priced brand variants in the same category.

**Pass 2 — same `item_link_code`**:  
If pass 1 finds nothing (i.e. the priceless record and its priced sibling are in different `material_discipline_category_id` entries, so they have different item_link_codes, OR the descriptions differ), query for any row with the same `item_link_code` AND `unit_price IS NOT NULL`, ordered by cheapest.

If neither pass finds a sibling, the price stays `null` and renders as `—`.

The lookup is **deduplicated** — a given `(item_name||description)` key or `item_link_code` is only queried once per request, even if multiple records share it.

---

## 8. Key Design Decisions & Known Constraints

- **Assemblies store material IDs, not snapshots**: `linked_materials` is an array of current `material_list.id` values. If a material record is deleted, the assembly will silently drop it (the `index()` controller uses `if (!$m) continue`).

- **Quantities stored as JSON object keyed by string ID**: `{"42": 3, "17": 1}`. This means if a material ID is removed and re-added, it retains its old qty from the JSON object.

- **Submitted assemblies are immutable**: The `update()` endpoint returns 403 if `status == 'submitted'`. There is no "unsubmit" endpoint.

- **No assembly pagination**: All assemblies are loaded in one request. At scale this will need pagination.

- **The `allMaterials` picker shows ALL material records** including priceless skeleton records. Users who pick a skeleton record will see `—` in the assembly unless a sibling fallback price is found.

- **Delete converts to skeleton, not hard-delete, when it's the last brand for a size**: This preserves the item_link_code and the size's slot in the hierarchy so it can be repopulated later without disrupting existing assemblies that reference that ID.

- **Bulk upload** runs via a queued job — the response is immediate, and items appear after the worker processes them.

- **The `material_lists.list` endpoint is paginated** (returns Laravel resource + pagination metadata). The `allMaterials` and `assembly-lists.index` endpoints return plain JSON arrays.
