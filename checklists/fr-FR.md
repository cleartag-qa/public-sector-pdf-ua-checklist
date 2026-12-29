# Liste de contrôle QA PDF/UA-1 pour rapports financiers publics (Français — RGAA 4.1.2 & EN 301 549)

> Copiez cette check-list directement dans Jira, Notion ou votre fiche de livraison agence avant de publier un Budget Primitif, Compte Administratif ou Rapport Annuel d'une collectivité ou d'un établissement public.

## Vérifications préalables
- [ ] **Mise en page figée :** Le document est validé par la direction financière (ne pas baliser une version intermédiaire).
- [ ] **Aucune donnée personnelle (PII) :** Document public ou institutionnel en pré-publication uniquement (aucun formulaire citoyen rempli ni donnée individuelle).

## Validation automatisée (PAC 2026 & veraPDF)
- [ ] **PDF/UA-1 (`veraPDF` / PAC 2026 onglet `PDF/UA`) :** `0` erreur (ISO 14289-1 / protocole Matterhorn).
- [ ] **WCAG (`PAC 2026` onglet `WCAG`) :** `0` erreur structurelle ; les éventuelles alertes de contraste liées à la charte graphique figée sont documentées de façon transparente dans le certificat QA sans altérer les couleurs officielles.
- [ ] **PAC 2026 onglets `Quality` & `AI` :** Vérifiés proprement, sans rupture d'ordre de lecture ni bloc structurel anormal.

## Tableaux financiers, notes de bas de page & fidélité visuelle
- [ ] **En-têtes fusionnés multi-niveaux :** Les colonnes budgétaires imbriquées (ex. BP / CA / Fonctionnement / Investissement) utilisent des liaisons explicites `ID` / `Headers` et des attributs `ColSpan` / `RowSpan` cohérents.
- [ ] **Conservation à 100 % des chiffres :** Les espaces insécables des milliers (`1 245 600 €`) et virgules décimales (`14,8 %`) restent intacts ; aucun montant ni total n'est perdu dans l'arbre de balises.
- [ ] **Notes de bas de page :** Balisage propre avec `<Lbl>`, lien interne `<Link>` et bloc `<Note>` non imbriqué de façon erronée dans `<P>`.
- [ ] **En-têtes courants & pagination :** Marqués `/Artifact /Pagination` afin de ne pas interrompre la lecture des phrases ou des tableaux sur plusieurs pages.
- [ ] **Fidélité visuelle totale :** Comparaison pixel par pixel contre le PDF source confirmant **0,0000 % de décalage visuel** (sauts de page, polices et alignements conservés).

## Langue, navigation & test lecteur d'écran
- [ ] **Métadonnées & langue (`/Lang`) :** Titre explicite défini, `DisplayDocTitle = true`, balise BCP 47 `/Lang` définie sur `fr-FR`, et encodage Unicode (`ToUnicode`) intact pour les accents (`é`, `è`, `ê`, `ç`, `œ`, `€`).
- [ ] **Titres & signets :** Hiérarchie logique `H1 → H2 → H3` (sans saut de niveau) synchronisée avec les signets PDF.
- [ ] **Graphiques & schémas :** Alternatives textuelles concises et chiffrées pour les graphiques pertinents ; éléments purement décoratifs balisés en `/Artifact`.
- [ ] **Contrôle Acrobat Reader + NVDA (Windows) :** Vérifier la lecture fluide en français des titres, d'un tableau budgétaire complexe et d'une note de bas de page.

---
*CC0 1.0 Domaine Public · Maintenu par [ClearTag QA (Harborline Desk)](https://cleartag-qa.github.io/guides/eu-arsredovisning-rgaa-pdf-ua/)*
