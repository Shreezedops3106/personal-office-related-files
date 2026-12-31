# ZedOps Reports Module — Design Brief

Hand this whole file to Claude Design. Build one screen at a time in the order given in the last section.

---

## 1. What this is

ZedOps is a construction/project ERP. This brief covers the **Reports module** for the Good Receipt (GRN) area — the read-only analytical layer that sits over goods received into project sites and warehouses.

**Users:** project managers, procurement officers, store keepers, and site engineers. They are on a desk browser most of the day and a tablet on site. They are not analysts. They already know their materials and vendors by name; they do not know what a pivot table is.

**The page's single job:** let a user answer a question about many receipts at once — and then get to the individual receipts behind the answer.

**The failure mode to design against:** the user exports to Excel because the screen won't answer their question. Every design decision should reduce the chance of that.

---

## 2. Visual direction

This is a dense operational tool used for hours a day, not a marketing site or an executive dashboard. Optimise for scanning, comparison and information density.

**Explicitly avoid:** cream/serif/terracotta editorial styling, dark-mode-with-neon-accent dashboards, large decorative hero areas, gradient KPI cards, big rounded "widget" panels with heavy shadows, and illustration-driven empty states. None of these suit a store keeper checking 140 receipts.

**Do use:**
- Light neutral background, white surfaces, hairline borders. Contrast comes from type weight and alignment, not from boxes and shadows.
- One accent colour used only for links, active tabs and primary actions.
- Semantic colours reserved strictly for status: approved, pending, rejected/returned. Do not reuse these anywhere decorative.
- Body/table text around 13px, tight but readable line height. Numbers in a tabular-figures face so columns align.
- 4px spacing scale. Radius 6px. Borders 1px at low contrast.
- Take the one aesthetic risk in the **table itself** — the grouped/expandable row treatment and the pinned totals row are what this product will be remembered for. Keep everything around them quiet.

**Language:** Indian construction context. Currency in ₹ with lakh/crore abbreviations where space is tight (₹48.2L). Dates as "12 Aug 2026".

---

## 3. Page anatomy

Top to bottom, on every report screen:

```
┌──────────────────────────────────────────────────────────┐
│ Reports › Materials › Good receipt        [Export] [Save] │  header
├──────────────────────────────────────────────────────────┤
│ Summary | Material receipt | Approval | Rejection |       │  report tabs
│ Vendor | Project                                          │
├──────────────────────────────────────────────────────────┤
│ [Last 30 days ▾] [Project: Tower A ×] [+ Filter]  142 rows│  filter bar
├──────────────────────────────────────────────────────────┤
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                       │  KPI row
│ │ 142  │ │₹48.2L│ │  17  │ │ 3.4% │                       │
│ └──────┘ └──────┘ └──────┘ └──────┘                       │
├──────────────────────────────────────────────────────────┤
│  ▁▃▅▇  chart (collapsible, secondary)                     │
├──────────────────────────────────────────────────────────┤
│ Grouped by vendor    [Columns] [Group by] [Export] [Save] │  table toolbar
│ ─────────────────────────────────────────────────────────│
│  rows…                                                     │
│  TOTAL row (pinned)                                        │
│  pagination                                                │
└──────────────────────────────────────────────────────────┘
```

Rules:
- The page opens with data already on screen. Never an empty state or a "choose a report" screen.
- The filter bar is always visible, never collapsed behind a modal or a drawer.
- Charts are secondary. The table is the product.
- Header actions stay in identical positions across all six report tabs.

---

## 4. Components to design

| Component | Requirements |
| --- | --- |
| **Filter chip** | Removable pill showing field + value. Three variants: applied (filled), dropdown-style (e.g. date range, click to change), and unset (outline, acts as an add button). Overflow to "+3 more" when the row wraps. |
| **Add-filter popover** | One popover, three controls: field, operator, value. Not a multi-step flow. Multi-select fields need search. |
| **Column chooser popover** | Checkbox list grouped by source: *Receipt fields*, *Material fields*, *Calculated*. Drag handle to reorder selected columns. Search at top. |
| **Group-by control** | Accepts one or two dimensions as chips. Clearing it returns the table to detail rows. |
| **KPI card** | Label, large number, optional small delta vs previous period. Clickable — clicking applies the corresponding filter, so it needs a hover affordance. Flat, no gradient. |
| **Status badge** | Approved, Pending, Rejected, Returned, Draft, Completed. Low-saturation background, readable text. Same colours as the operational GRN screens. |
| **Data table** | Sticky header, numeric right-aligned, text left-aligned, ellipsis + tooltip for long values, resizable columns, zebra-free (use hairlines). First column is a link-styled GRN number. |
| **Grouped row** | Expandable parent row showing the dimension value and aggregated measures; expands to show the GRNs inside. This is the signature element — get the indentation, chevron and weight hierarchy right. |
| **Totals row** | Pinned at the bottom of the table, visually distinct from data rows, reflects the full filtered set not the page. |
| **Unsaved-changes banner** | Appears between the tabs and the filter bar when a standard report has been modified. Contains "Reset" and "Save as report". |
| **Save-as-report dialog** | Three fields only: name, optional description, visibility (private / specific users or roles / everyone with access). |
| **Export menu** | Excel, PDF, CSV, Print. Large exports show a background-job state. |

---

## 5. Real sample data to use

Do not use lorem ipsum or generic "Product A" placeholders. Use these throughout.

**Projects:** Tower A — Anna Nagar · Madurai Bypass Phase 2 · Kovai Warehouse Block C · Riverside Villas

**Warehouses:** Central Store — Madurai · Site Store — Tower A · Site Store — Bypass

**Vendors:** Sri Balaji Steels · Kumar Cements · Anand Hardware & Tools · Velmurugan Traders · Deccan Aggregates

**Materials (with UOM):** TMT Bar 12mm (MT) · OPC 53 Grade Cement (Bags) · River Sand (Cft) · AAC Block 600×200×100 (Nos) · Binding Wire (Kg) · PVC Conduit 25mm (Nos)

**Receipt types:** Purchase Order · Transfer Request · Petty Cash · Machinery · Hire Vendor

**GRN numbers:** GRN-0412, GRN-0411, GRN-0409, GRN-0408 …

**Rejection reasons:** Damaged in transit · Short supply · Quality below spec · Wrong specification

**Realistic figures:** GRN counts 8–140, receipt values ₹18,750 to ₹6,42,000 per GRN, rejection rates 0%–7%, pending ages 1–14 days. Include at least one group with a `—` rejection rate (zero received quantity) and one row with no vendor, grouped as "No vendor" — these are real cases the design must handle.

---

## 6. Screens to design

Design in this order. Each builds on the last.

1. **GRN summary** — the default landing report. Detail rows, header grain, four KPIs, one chart (receipts by type). This establishes the whole layout system.
2. **Material receipt** — line grain, denser table with quantity and value columns, wider column set demonstrating horizontal scroll and column pinning of the material name.
3. **Approval status** — pending-age buckets, an approver column, and a KPI row weighted toward pending work. Show what a report looks like when the point is "what needs my attention", not "what happened".
4. **Receipt analysis, grouped** — grouped by vendor with expandable rows, a second-level grouping by project, and the totals row. This is the signature screen.
5. **Modified state** — screen 4 with columns changed and a filter added, showing the unsaved-changes banner and the save dialog open.
6. **Saved reports** — how a user finds their saved reports. Propose the entry point yourself (a tab, a sidebar section, or a dropdown next to the report title) and justify the choice.
7. **States** — loading skeleton, empty result with a specific reason and a clear-filter action, out-of-scope saved report, and query error with a reference id. Written in plain language, no apology copy, no illustrations.
8. **Tablet layout** — 1024px and 768px. Filter chips wrap, KPIs go to two columns, the table scrolls horizontally with the first column pinned. Site engineers use this on site.

---

## 7. Interactions to specify

For each screen, state what happens on click. These are the ones that matter most:

- Clicking a GRN number opens the operational Good Receipt detail screen in a new tab.
- Clicking a grouped row expands it in place; clicking the group's value re-runs the report filtered to that value, keeping existing filters.
- Clicking a KPI applies the matching filter (e.g. "Pending approval" sets Approval status = pending).
- Clicking a chart bar or segment applies it as a filter.
- Removing a filter chip re-runs immediately. There is no "Apply" button anywhere in this design.

---

## 8. Constraints

- No wizard, no multi-step configuration flow, and no "+ Custom report" button that leads to a blank form. Customisation happens on a report that is already showing data.
- No feature exists on this screen that the user cannot reach in one click from the table or filter bar.
- Every number on screen must be clickable through to the records behind it. If a number can't be drilled into, it should not be on the screen.
- Field-level permissions mean some columns are absent for some users. Design the column chooser so absence looks normal, not broken.
