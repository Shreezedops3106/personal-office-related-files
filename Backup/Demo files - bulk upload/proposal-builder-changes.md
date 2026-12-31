# Estimation Proposal Builder: Change Report

| | |
|---|---|
| **Branch** | `feat/proposal-sections` |
| **Commit** | `e16218d5a`, "feat: section-based estimation proposals with a full-screen Word-style editor" (3 Nov 2026) |
| **Status** | Committed and pushed to `origin/feat/proposal-sections`. **Not merged** into `stage`. |
| **Size** | 65 files: 4,445 lines added, 455 removed |
| **Reference document** | `ZEDOPS_Technical_Commercial_Proposal_Revised.pdf` (a 7-page Technical & Commercial Proposal sample) |

> **⚠️ Branch notice (4 Nov 2026).** `origin/feat/proposal-sections` now also holds Nithya Shree's merge commit `8ce2620d3`, which brings in her customer contact person and labour indirect cost commits. Meanwhile, `origin/LITE-658-code-cleanup-in-library-and-estimation` was force-pushed back to this commit (`e16218d5a`). The proposal builder work described here is commit `e16218d5a` alone. Separate the two branches before either is merged; see [Section 12](#12-branch-status-and-next-steps).

---

## 1. Summary

The old Proposal Builder could only produce a fixed two-page proposal: a cover letter and a cost summary. Estimators need a full client proposal like the reference document, and they need to customise it per estimation.

The builder is now a **section-based proposal** edited in a **full-screen, Word-style editor**:

- **Proposal tab:** the estimation's Proposal tab is a read-only preview. It has an **Edit proposal** button.
- **Editor:** Edit proposal opens a full-screen editor with:
  - one slim top bar
  - a page outline that can be hidden
  - the selected page typed on directly, with a word-processor toolbar
  - settings in a panel that floats over the page
- **Pages:** a proposal is an ordered list of pages: 7 standard sections plus any number of custom pages. Pages can be added, deleted, renamed, reordered (drag or arrows) and switched on or off.
- **Commercial details:**
  - cover-page details
  - a revision record
  - sign-off names
  - VAT treatment
  - amount in words
  - auto-fill words
- **Company templates:** save a proposal or a single page, then reuse it on any estimation.
- **PDF export:** each section prints on its own sheet.

---

## 2. Features for users

### 2.1 The Proposal tab on an estimation (read-only)
- **Shows:** the whole proposal as it prints, page by page, with zoom and page navigation.
- **Actions:** **Checklist**, **Export PDF**, **Edit proposal** and **Submit for Approval**.
- **Edit proposal is hidden** when:
  - the estimation is locked (submitted, approved, awarded, not awarded, or a superseded revision), or
  - the user only has view access to proposals.
- **Never saves.** Saving belongs to the editor.

### 2.2 The Proposal Editor (full screen)
- **Route:** `GET /estimations/{id}/proposal/edit` (`estimation.proposal.editor`).
- **Layout:** `EditorLayout`, with no app sidebar or app top bar. It's the same layout as the Takeoff workspace.
- **Top bar, one row:**
  - back to the estimation, title, status
  - show/hide pages
  - Edit page / Preview
  - Templates
  - settings tabs: Details, Pricing, Branding, Signatures, Review
  - save status, Checklist, Export PDF, Submit
- **Compact on narrower screens:** below `2xl` width, the view, export, template and settings buttons show as icons, with their names on hover, so the bar never wraps.
- **Settings panel:**
  - Opens over the top right of the page, so it doesn't push the page down.
  - Clicking the open tab again, or **Collapse**, closes it. Nothing is lost when it closes.
- **Pages outline (left, can be hidden):**
  - **Each page shows:** its number, title, type and an on/off switch.
  - **Reorder:** drag a page by its handle, or use the up/down arrows.
  - **Delete:** any written page, including the sample Scope, Inclusions & Exclusions and Terms. Built-in pages can only be switched off.
  - **Add page:** inserts a page right after the current one.
  - **Room for titles:** the move and delete buttons only appear on hover or on the selected page.
- **Page canvas (centre):**
  - **Written pages and the cover letter** are typed on an A4-width sheet with the full toolbar.
  - **Built-in pages** (cover, commercial offer, authorization) show exactly as they print, with shortcuts such as *Edit details*, *Change logo*, *Edit pricing* and *Edit signatures* that open the right settings tab.
  - **A slim title row** to rename the page and switch it in or out of the proposal.
- **Preview:** the whole document with zoom and page navigation. It's full width when the outline is hidden.
- **New proposals** show a prompt to start from a company template instead of the standard pages.

### 2.3 The 7 standard sections

| # | Section | Type | Content |
|---|---|---|---|
| — | Cover page | `cover` (built-in) | Company, title, project, location, client, attention, client RFQ, proposal no., revision/date, linked estimate (e.g. `EST-2026-0045 / Rev. 03`), validity, prepared by |
| 01 | Cover letter | `letter` (built-in, written) | The letter, plus the **Document Control & Revision Record** table |
| 02 | Detailed scope of work | `scope` (written) | Pre-filled from the estimation's scope description, plus sample text |
| 03 | Commercial offer | `commercial` (built-in) | The existing pricing engine, plus VAT rows and amount in words |
| 04 | Inclusions & exclusions | `inclusions_exclusions` (written) | Sample bullet lists |
| 05 | Terms & conditions | `terms` (written) | Sample clauses, using `{currency}` and `{valid_until}` |
| 06 | Authorization | `signoff` (built-in) | Prepared / Reviewed / Approved signatures, plus client acknowledgement |
| … | Custom pages | `custom` (written) | Any number, placed anywhere |

- **Numbering:** "01", "02"… applies only when the cover page is switched on. The cover itself isn't numbered.
- **Signatures:** when the Authorization page is on, the signatures move there. Otherwise they stay on the letter page, as before.

### 2.4 Word-style editor
The shared `RichTextEditor` has a new `variant="document"`:
- **Text:** headings (**Paragraph** / H1–H3), **Text size** (small, normal, large, huge), bold, italic, underline, strikethrough.
- **Colour:** text colour and highlight colour.
- **Layout:** numbered and bullet lists, indent, alignment (left, centre, right).
- **Inserts:** links and images (pasted or uploaded, stored inline).
- **Tables:** insert a 3×3 table, add a row below, add a column to the right, delete a row, delete a column, delete the table.
- **Clear formatting.**
- **Usability:** the toolbar stays in view while the page scrolls, and every tool shows its name on hover.

### 2.5 Auto-fill words
These words fill in automatically on any written page and in the letter:
- `{project_name}`, `{client_name}`, `{company_name}`
- `{proposal_number}`, `{estimate_number}`
- `{valid_until}`
- `{total}`, `{total_in_words}`, `{currency}`

Values are HTML-escaped. An unknown or empty word stays as typed.

### 2.6 Commercial details and sign-off
- **Details tab:**
  - **Proposal date:** printed on every page. If it isn't set, pages print today's date.
  - **Revision, attention and client reference (RFQ).**
  - **Valid until.**
- **VAT, in the Pricing tab:**
  - **Prices exclude VAT**, with a rate: shows "Total Offer (excl. VAT)", a "VAT (x%)" line and "Total incl. VAT".
  - **Prices include VAT:** shows "Total Offer (incl. VAT)".
  - **No VAT wording:** the original wording.
  - Proposals saved before this feature keep **No VAT wording**.
- **Amount in words:** uses the currency's full name, e.g. "Saudi Riyals Two Million Five Hundred Fifty Thousand Only". It reuses the existing `numberToWords` helper.
- **Revision record:** filled from the estimation's revisions (Rev, date, description, prepared by, approved by).
- **Sign-off:**
  - New proposals start with **Prepared by** (the estimation's creator), **Reviewed by**, and **Approved by** (its approver, once approved).
  - The Signatures tab has a **Fill from estimation** button.

### 2.7 Company templates (Templates menu)
- **Use a template…**
  - A **document** template replaces the pages and the cover letter.
  - A **page** template adds that page after the current one. The same page template can be added more than once.
- **Save proposal as template…** saves the pages and the letter. Prices are not saved.
- **Save this page as template…** saves the written page being edited.
- **Delete a template**, after confirming.
- **Access:**
  - View-only users can list and use templates, but can't save or delete them.
  - Users with no proposal access can't see templates.

### 2.8 PDF export
- **One section per sheet:** the PDF is built one page at a time, each section starting at the top of a fresh sheet. A section longer than one sheet continues onto further sheets.
- **Page numbers:** "Page X of Y" is stamped after the PDF is built, using the real sheet count.
- **Why it changed:** html2pdf's own page-break padding is measured against its internal copy of the page. It drifted across tall pages, starting sections part-way down a sheet and leaving near-blank sheets: 8 sections came out as 14 sheets. Now 8 sections give 8 sheets.

### 2.9 Proposals saved before this change
- **Stay as they were:** a proposal saved before sections existed (`sections = null`) keeps its original two pages, "Commercial Proposal" and "Cost Summary".
- **No new wording:** it gets no numbering, revision or VAT text.
- **Can opt in:** the new sections are listed, switched off, and can be turned on.

---

## 3. Data model and migrations (all tenant migrations)

| Migration | Change |
|---|---|
| `2026_11_03_100000_add_sections_to_estimation_proposals_table` | `estimation_proposals`: `sections` (json), `proposal_revision` (string 20), `attention_to`, `client_reference` |
| `2026_11_04_100000_add_vat_to_estimation_proposals_table` | `estimation_proposals`: `vat_mode` (string 20, nullable), `vat_percentage` (decimal 5,2, nullable) |
| `2026_11_04_100100_create_estimation_proposal_templates_table` | New table `estimation_proposal_templates`: `name`, `kind` (`document` or `page`), `sections` (json), `letter_content`, `created_by`, `updated_by`, timestamps |

- **Reversible:** every migration has a working `down()`.
- **Revisions:** sections, cover details and VAT are copied to new estimation revisions (`EstimationProposalRepository::copyProposal`).
- **Section shape:** `{ id, type, title, enabled, content }`. `content` is HTML for written pages and `null` for built-in pages.

---

## 4. Backend changes

**Pattern followed:** Controller → Service → Repository, with a Form Request and a Resource for templates.

| File | Change |
|---|---|
| `app/Http/Controllers/EstimationController.php` | `proposalEditor()` renders the editor page. Validation for `sections`, cover fields and VAT. `getProposalData` also returns `context` |
| `app/Http/Controllers/EstimationProposalTemplateController.php` | **New:** `index`, `store`, `destroy` |
| `app/Http/Requests/Estimation/StoreEstimationProposalTemplateRequest.php` | **New:** a page template must be exactly one written page; a document template may include built-in pages |
| `app/Http/Resources/EstimationProposalTemplateResource.php` | **New** |
| `app/Models/EstimationProposal.php` | New fillable fields and casts |
| `app/Models/EstimationProposalTemplate.php` | **New** |
| `app/Repository/Estimation/EstimationProposalRepository.php` | `getProposalContext()`: estimate number and revision, project, client, location, scope, prepared by, approved by and date, currency name, revision history. `copyProposal` copies the new fields |
| `app/Repository/Estimation/EstimationProposalTemplateRepository.php` | **New** |
| `app/Services/Estimation/EstimationProposalService.php` | Section types as constants, `sanitizeSections()`, `formatProposal()` (one place to shape the response), `getProposalContext()` (adds the company name). The letter is now cleaned as a document |
| `app/Services/Estimation/EstimationProposalTemplateService.php` | **New:** list, create (same cleaning as a proposal), delete (404 if not found) |
| `app/Services/HtmlSanitizerService.php` | **New `sanitizeDocument()`:** headings, `span` (font size), tables, colours and images. Inline `data:image/*` only; external resources blocked. `sanitize()` is unchanged |
| `routes/Estimations/index.php` | Editor route, plus `GET/POST /estimations/proposal-templates` and `DELETE /estimations/proposal-templates/{templateId}` |

**Permissions:**
- **Editor page and template list:** need estimation and proposal access.
- **Saving and deleting templates:** also refused for proposal read-only or estimation read-only users.
- **Saving the proposal itself:** still goes through the existing editability check (locked estimations can't be saved).

---

## 5. Frontend changes

### 5.1 Pages and top-level components

| File | Role |
|---|---|
| `pages/Estimations/ProposalEditorPage.tsx` | **New:** the full-screen editor page. It loads the estimation (currency, status, lock state) and uses `EditorLayout` |
| `components/estimations/ProposalPreviewTab.tsx` | **New:** the read-only Proposal tab |
| `components/estimations/ProposalBuilder.tsx` | Rewritten as the full-screen editor |
| `pages/Estimations/EstimationDetailsPage.tsx` | The Proposal tab now loads `ProposalPreviewTab` |

### 5.2 Proposal building blocks (`components/estimations/proposal/`)

| File | Role |
|---|---|
| `useProposalWorkspace.ts` | **New:** draft, cost data, PDF export, submit and checklist in one place, shared by the tab and the editor |
| `useProposalPageRenderer.tsx` | **New:** turns a section into its A4 page, with numbering, auto-fill words, date, VAT and revision record |
| `useProposalTemplates.ts` | **New:** template list, save and delete, using the app-wide query cache |
| `proposalSections.ts` | **New:** default and legacy sections, normalising, move and move-to, custom pages, page copies, numbering, auto-fill words, sign-off defaults |
| `ProposalOutline.tsx` | **New:** the pages pane, with drag, arrows, switch, delete and add |
| `ProposalPageCanvas.tsx` | **New:** the single-page editor and built-in page view |
| `ProposalTemplatesMenu.tsx` | **New:** the Templates menu and dialogs |
| `ProposalTitlePage.tsx`, `ProposalTextPage.tsx`, `ProposalSignOffPage.tsx` | **New** A4 pages |
| `ProposalCoverPage.tsx`, `ProposalCostPage.tsx`, `ProposalCostBreakdown.tsx` | Numbered titles, revision, date, revision record, VAT rows, full currency name |
| `ProposalSettingsPanel.tsx` | Tabs in the editor's top bar, plus the floating panel. Inactive panels are now hidden; before, every panel showed at once |
| `ProposalDetailsSettings.tsx` | Renamed from `ProposalLetterSettings.tsx`. Revision, attention, client RFQ, proposal date, valid until |
| `ProposalPricingSettings.tsx` | VAT mode and rate |
| `SignatureEditor.tsx` | **Fill from estimation** button |
| `ProposalPreview.tsx`, `ProposalPreviewControls.tsx` | Render pages in section order, with a real page count. The panel toggle is optional |
| `A4Primitives.tsx`, `ProposalPreviewStyles.ts` | Section title, footer with revision, print styles for written pages (`.a4-document`) |
| `useProposalDraft.ts` | Loads and saves all new fields. Defaults for new proposals, legacy handling, resets when switching estimations |
| `useProposalPdfExport.ts` | One section per sheet |
| `ProposalToolbar.tsx` | **Removed:** folded into the editor's top bar |

### 5.3 Shared pieces

| File | Change |
|---|---|
| `components/shared/RichTextEditor.tsx` | New `document` variant: toolbar, table tools, hover hints, sticky toolbar, clearer picker labels |
| `lib/sanitizeHtml.ts` | New `sanitizeDocumentHtml()`, matching the server-side cleaner |
| `services/estimationService.ts` | Template service calls, plus the extended save payload |
| `types/proposalTemplate.ts` | **New** template types |
| `types/html2pdf.d.ts` | Typed multi-page chain |
| `docs/reference/frontend-component-index.md` | Updated |

---

## 6. Security

- **Written pages and the letter** are cleaned on save (HTMLPurifier) and again on screen (DOMPurify):
  - **Allowed:** headings, lists, links, tables, colours, font sizes and inline images.
  - **Removed:** scripts, event handlers and unsafe CSS.
- **Images:** only inline `data:image/*` images are kept. **Images from other sites are blocked**, so nothing loads from another host.
- **Validation:**
  - Section types are an allow-list (unknown types are rejected by field).
  - Up to 40 sections, page content up to about 6 MB.
- **Templates** are cleaned exactly like proposals, so applying one can't bring in HTML a proposal would refuse.

---

## 7. Fixes made along the way

1. **All settings panels showed at once.** Letter, Pricing, Branding and Signatures appeared stacked. This bug existed before this work. Only the selected panel shows now.
2. **Two outdated tests (autosave, profit refetch).** The profit % field saves when you leave the field, and the tests now do the same.
3. **Audit item PRO-3 (include overhead)** was confirmed already fixed. It's a display-only reference row and doesn't change the price.

---

## 8. Tests

### 8.1 New and updated tests
- **Backend:**
  - `tests/Feature/Estimation/EstimationProposalSectionsTest.php`: saving in order, HTML cleaning, letter formatting, VAT and date, unknown section type rejected, cover facts and revision history, legacy proposals, copying to revisions, editor page access.
  - `tests/Feature/Estimation/EstimationProposalTemplateTest.php`: save and list, page-template rules, delete, read-only and no-access users.
- **Frontend:**
  - `ProposalBuilder.sections.test.tsx`, `ProposalPreviewTab.test.tsx`
  - `ProposalOutline.test.tsx`, `ProposalTemplatesMenu.test.tsx`, `ProposalCostBreakdown.test.tsx`
  - `proposalSections.test.ts`
  - Updates: `ProposalBuilder.panels.test.tsx`, `.checklist`, `.autosave`, `.overhead`, `useProposalPdfExport.test.ts`, `ProposalPricingSettings.test.tsx`

### 8.2 Latest results (at commit time)

| Check | Result |
|---|---|
| Backend estimation tests and architecture test | 263 passed |
| Related frontend suites (estimations, estimation pages, shared, utils) | 683 passed |
| Full frontend suite | 1,698 passed, 5 failed. The 5 were already failing before this work and are unrelated (4 in `dashboardStorePresetMigration`, 1 in `ChatBriefsView`) |
| Type check | 0 errors |
| ESLint on changed files | Clean. The 2 old errors in `sanitizeHtml.ts` remain |
| Pint | Run on new files. The 4 older tab-indented PHP files were left in their existing style so they aren't reformatted wholesale |

### 8.3 Checked in the browser (local `promax` tenant)
- **Proposal tab:** read-only preview with **Edit proposal**.
- **Editor page:**
  - full screen, with a single-row top bar at 1440px
  - pages pane hides and shows, with full titles visible
  - settings panel floats over the page
  - Paragraph / Text size labels and hover hints
- **Editing:** adding a custom page, inserting a table and adding a row. The table survived a reload (4×3).
- **Auto-fill words** filled in (`{currency}` → AED, `{valid_until}`).
- **Revision record** shown from real estimation data.
- **Templates menu.**
- **PDF export:** captured inside the page without downloading. **8 sections gave 8 sheets**, each starting at the top.

---

## 9. Deployment notes

1. **Run tenant migrations:** `php artisan tenants:migrate`. This adds 3 migrations.
2. **No new packages** (PHP or npm).
3. **First load:** the editor page is a new Inertia page, so the first load after deploy builds a new bundle.

---

## 10. Known limits

- **Tables are basic:** no merged cells.
- **Images are stored inline** in the page's HTML (base64), so a page with many large images makes the proposal larger.
- **PDF output is an image of each page** (html2canvas), so text in the PDF can't be selected.
- **The revision record's "Reviewed" column** is blank, because estimations don't record a reviewer.
- **Opening the editor** may autosave once if the editor tidies the saved letter's HTML.

---

## 11. Optional extras (not done; each needs a new library)

| Extra | What it needs | Effort |
|---|---|---|
| Merged table cells, like Word | Switch the document editor to TipTap | about 2 days |
| Import a Word file (.docx) as a page | `mammoth` | about ½ day |
| Attach PDFs (e.g. datasheets) at the end of the export | `pdf-lib` | about ½ day |

---

## 12. Branch status and next steps

| Branch | Holds now | Should hold |
|---|---|---|
| `feat/proposal-sections` (local) | `e16218d5a` | `e16218d5a` ✅ |
| `origin/feat/proposal-sections` | `8ce2620d3`: Nithya Shree's two commits merged with `e16218d5a` | `e16218d5a` only |
| `origin/LITE-658-code-cleanup-in-library-and-estimation` | `e16218d5a` only | Her commits `290b65c03` and `3b9550db7` on top of `stage` |

**Before merging anything to `stage`:**
1. Restore `LITE-658` to her two commits, rebuilt on `stage`.
2. Reset `origin/feat/proposal-sections` to `e16218d5a`.
3. Agree with Nithya Shree first, because both steps are force-pushes to shared branches.
4. Then open a PR from `feat/proposal-sections` to `stage`, and merge only when approved.
