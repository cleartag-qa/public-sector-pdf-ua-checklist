# QA-checklista för offentliga ekonomirapporter i PDF/UA-1 (Svenska — DOS-lagen & EN 301 549)

> Kopiera direkt till Jira, Trello, Notion eller byråns leveranschecklista innan kommuners och myndigheters årsredovisningar, delårsrapporter eller budget-PDF:er publiceras.

## Förkontroll före taggning
- [ ] **Låst layout:** Slutversionen är godkänd av ekonomi/ledning (undvik att lägga tid på tidiga utkast).
- [ ] **Inga personuppgifter (PII):** Dokumentet är en offentlig eller färdigställd verksamhets-/ekonomirapport (inga ifyllda medborgarformulär eller känsliga personuppgifter).

## Teknisk validering (PAC 2026 & veraPDF)
- [ ] **PDF/UA-1 (`veraPDF` / PAC 2026 flik `PDF/UA`):** `0` fel (ISO 14289-1 / Matterhorn).
- [ ] **WCAG (`PAC 2026` flik `WCAG`):** `0` strukturella fel; eventuella kontrastanmärkningar från låst grafisk profil dokumenteras öppet i leveransintyget istället för att ändra kommunens färger utan godkännande.
- [ ] **PAC 2026 `Quality` & `AI`:** Granskade utan oväntade avvikelser i läsordning eller struktur.

## Finansiella tabeller, fotnoter & svensk formatering
- [ ] **Flernivårubriker i tabeller:** Sammanslagna kolumnrubriker (t.ex. utfall/budget över flera år) har korrekta `ID`- och `Headers`-kopplingar samt konsekvent `ColSpan` / `RowSpan`.
- [ ] **100 % sifferbevarande & svenska talformat:** Tusentalsavgränsning med mellanslag (`1 245 600 kr`) och kommatecken (`14,8 %`) delas inte upp felaktigt; inga synliga siffror eller summor har försvunnit i taggträdet.
- [ ] **Fotnoter:** Fotnotsmarkörer är märkta med `<Lbl>`, klickbar intern `<Link>` och fristående `<Note>` utan felaktig kapsling i `<P>`.
- [ ] **Sidhuvud & sidnummer:** Märkta som `/Artifact /Pagination` så att de inte bryter meningar eller flersidiga tabeller.
- [ ] **Visuell oföränderlighet:** Jämförelse mot original-PDF visar **0,0000 % visuell layoutförändring** (identiska radbrytningar, typsnitt och marginaler).

## Språk, navigering & skärmläsarkontroll
- [ ] **Metadata & dokumentspråk:** Tydlig dokumenttitel, `DisplayDocTitle = true`, korrekt BCP 47 `/Lang` (`sv-SE`) samt fullständig Unicode-teckenmappning för `å`, `ä`, `ö`.
- [ ] **Rubriker & bokmärken:** Logisk `H1 → H2 → H3`-hierarki (inga överhoppade nivåer) som stämmer med PDF-bokmärken.
- [ ] **Diagram & bilder:** Meningsfull alt-text för ekonomiska diagram; ren dekor märkt som `/Artifact`.
- [ ] **Stickprov i Acrobat Reader + NVDA (Windows):** Kontrollera att rubriker, en komplex ekonomitabell och en fotnot läses upp tydligt på svenska i rätt ordning.

---
*CC0 1.0 Public Domain · Underhålls av [ClearTag QA (Harborline Desk)](https://cleartag-qa.github.io/guides/eu-arsredovisning-rgaa-pdf-ua/)*
