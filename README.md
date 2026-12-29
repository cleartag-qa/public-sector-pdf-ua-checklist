# Public-Sector Financial Report PDF/UA-1 & PAC 2026 QA Checklist (EN / SV / FR)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)

A practical, vendor-neutral **10-point QA checklist** for digital agencies, accessibility auditors, and annual-report studios verifying complex public-sector financial PDFs—**Statements of Accounts**, **Budget Books / ACFRs**, **Årsredovisningar**, and **Budgets Primitifs**—before client handover.

Licensed under **CC0 1.0 (Public Domain)**. Copy any checklist directly into your agency's Jira, Linear, Notion, Confluence, or client QA sign-off workflow without attribution required.

---

## Available Checklists

| Language | Standards Focus | Copy-Paste Checklist |
| --- | --- | --- |
| **English (`en-GB` / `en-US`)** | UK PSBAR 2018 · US ADA Title II (28 CFR Part 35) · WCAG 2.2 AA · PDF/UA-1 | [`checklists/en.md`](./checklists/en.md) |
| **Svenska (`sv-SE`)** | DOS-lagen (2018:1937) · EN 301 549 · WCAG 2.2 AA · PDF/UA-1 | [`checklists/sv-SE.md`](./checklists/sv-SE.md) |
| **Français (`fr-FR`)** | RGAA 4.1.2 · EN 301 549 · WCAG 2.1/2.2 AA · PDF/UA-1 | [`checklists/fr-FR.md`](./checklists/fr-FR.md) |

---

## Quick 5-Minute Agency Pre-Delivery Checklist

Before delivering any remediated municipal, council, or university financial PDF to a client, verify these 10 gates:

| # | Gate | Verification Tool | Pass Bar |
| --- | --- | --- | --- |
| 1 | **PDF/UA-1 machine compliance** | Windows PAC 2026 (`PDF/UA` tab) or `veraPDF` | **0 errors** (ISO 14289-1 / Matterhorn Protocol) |
| 2 | **WCAG machine compliance** | Windows PAC 2026 (`WCAG` tab) | **0 structural errors** (any locked-brand color contrast findings explicitly disclosed) |
| 3 | **PAC 2026 Quality & AI review** | PAC 2026 (`Quality` & `AI` tabs) | Reviewed cleanly; footnotes use `<Lbl>`, in-page `<Link>`, and block `<Note>` |
| 4 | **Multi-level table structure** | PAC 2026 Screen Reader Preview | Consistent column grids; stacked headers bound via `ID` / `Headers` (plus `RowSpan` / `ColSpan`) |
| 5 | **100% numeric conservation** | Tag extraction vs. visual table spot check | Every visible financial figure, total, and percentage exists in the semantic tag tree |
| 6 | **Running headers & footers** | PAC 2026 Screen Reader Preview | Page numbers and running banners marked `/Artifact /Pagination`—zero real content hidden |
| 7 | **Visual layout preservation** | Side-by-side overlay vs. approved source PDF | **0.0000% layout shift**—signed page breaks, fonts, and decimal alignments unchanged |
| 8 | **Metadata & BCP 47 `/Lang`** | PAC Metadata / Acrobat Properties | Descriptive document title, `DisplayDocTitle = true`, exact root `/Lang` (`en-GB`, `en-US`, `sv-SE`, `fr-FR`, etc.) |
| 9 | **Headings & bookmarks** | PDF Navigation / Tag Tree | Logical `H1 → H2 → H3` hierarchy (no skipped levels) matching clickable bookmarks |
| 10 | **Real screen-reader spot check** | Acrobat Reader + NVDA (Windows) | Headings, one dense multi-level financial table, and one footnote read cleanly in order |

---

## Plain-English Agency Handbooks & Open Benchmark

Maintained by **ClearTag QA (Harborline Desk)**—a strictly behind-the-scenes, NDA-backed PDF/UA-1 remediation desk for web agencies, accessibility consultancies, and design studios *(we never pitch end-clients)*:

- **Flagship Guide:** [How Agencies Pass PAC 2026 on 200-Page Municipal Financial Tables](https://cleartag-qa.github.io/guides/financial-tables-pac-2026/)
- **UK Agencies:** [UK Council Statements of Accounts: PSBAR 2018 Handoff Guide](https://cleartag-qa.github.io/guides/uk-council-accounts-psbar-2018/)
- **US Agencies:** [US Municipal Budget Books & ACFRs Under ADA Title II (Apr 2027 & 2028)](https://cleartag-qa.github.io/guides/us-ada-title-ii-budget-books/)
- **European Agencies:** [European Municipal Annual Reports & Budgets (EN 301 549, DOS-lagen & RGAA)](https://cleartag-qa.github.io/guides/eu-arsredovisning-rgaa-pdf-ua/)
- **Empirical Benchmark:** [54 Official Public-Sector Fiscal PDFs Across 27 Languages (258 Pages)](https://cleartag-qa.github.io/benchmark/)

---

## Disclaimer

This checklist covers technical PDF/UA-1 (ISO 14289-1) and WCAG 2.2 AA verification practices and does not constitute legal advice. Never share personal PII (filled citizen forms, medical records, personal banking files) with external remediation vendors—restrict external QA workflows to public or pre-publication institutional documents.
