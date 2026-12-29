# Public-Sector Financial PDF QA Checklist (English — UK PSBAR 2018 & US ADA Title II)

> Copy-paste this checklist into Jira, Linear, Notion, or your agency's client handover ticket before publishing any council Statement of Accounts, Municipal Budget Book, ACFR, or Higher-Ed Catalog PDF.

## Pre-Flight Hygiene
- [ ] **Final layout locked:** Finance/client sign-off is complete (avoid tagging draft v2/v3).
- [ ] **No personal PII:** Document is a public or pre-publication institutional report (no filled citizen forms, personal banking, payroll, or medical data).

## Machine & Structural Validation
- [ ] **PDF/UA-1 (`veraPDF` / PAC 2026 `PDF/UA` tab):** `0` errors.
- [ ] **WCAG (`PAC 2026 WCAG` tab):** `0` structural errors; any source-palette color contrast items (WCAG 1.4) are explicitly documented in the QA summary rather than silently altering locked brand colors.
- [ ] **PAC 2026 `Quality` & `AI` tabs:** Reviewed cleanly; no unexpected reading-order splits or unlabeled structural blocks.

## Financial Tables, Footnotes & Layout Integrity
- [ ] **Multi-level merged headers:** Stacked fiscal-year or fund columns use explicit `ID` / `Headers` bindings (not flat `Scope` alone) with valid `ColSpan` / `RowSpan` counts.
- [ ] **100% numeric conservation:** Spot-check complex financial tables to verify no visible numbers, totals, or footnotes were accidentally dropped or hidden as `/Artifact`.
- [ ] **Footnotes:** Inline reference markers use `<Lbl>`, link via in-page `<Link>` to the footnote, and block `<Note>` elements are not improperly nested inside `<P>`.
- [ ] **Running headers & page numbers:** Marked `/Artifact /Pagination` so they do not interrupt sentences or cross-page tables.
- [ ] **Visual fidelity:** Side-by-side comparison against the original approved PDF confirms **zero visual pixel shift** (identical page breaks, fonts, and decimal alignment).

## Navigation, Metadata & Screen-Reader Spot Check
- [ ] **Metadata & language:** Clear document title set, `DisplayDocTitle = true`, and accurate BCP 47 `/Lang` (`en-GB` or `en-US`).
- [ ] **Headings & bookmarks:** Sequential `H1 → H2 → H3` hierarchy (no skipped levels) matching clickable PDF bookmarks.
- [ ] **Figures & charts:** Concise, data-bearing alternative text on meaningful charts/diagrams; purely decorative graphics marked `/Artifact`.
- [ ] **Windows Acrobat Reader + NVDA spot check:** Verify headings, one multi-level financial table, and one footnote read cleanly in logical order.

---
*CC0 1.0 Public Domain · Maintained by [ClearTag QA (Harborline Desk)](https://cleartag-qa.github.io/guides/financial-tables-pac-2026/)*
