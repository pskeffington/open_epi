# Capability and expenditure register

Purpose: prioritize paid end-user tasks, not government-wide market share. Candidate products are investigation targets, not qualified substitutes. Prices and savings are deliberately not asserted until official dated plan evidence is captured. No product affiliation implied.

| ID | Priority | Capability/module | Paid comparison | Candidate open foundation | Qualification focus |
|---|---|---|---|---|---|
| C01 | P0 | open_epi: study tables, rates, risks, RR, OR | Commercial epidemiology packages | R; CDC Epi Info as historical reference | Denominators, exact/approximate CI, reproducibility |
| C02 | P0 | open_survey: design, skip logic, collection | Qualtrics, SurveyMonkey | ODK, LimeSurvey, XLSForm | Offline completion, logic, exports, accessibility |
| C03 | P0 | open_stats: visual statistical workflow | SAS, SPSS, Stata, JMP | R, jamovi, JASP | Reference estimates, missing data, assumptions |
| C04 | P1 | open_review: review screening and extraction | Covidence, Rayyan | ASReview, Zotero | Deduplication, dual screening, audit, PRISMA export |
| C05 | P1 | open_qual: coding and thematic analysis | NVivo, MAXQDA, Dedoose | QualCoder, Taguette | Stable text spans, codebook, memo, export |
| C06 | P1 | open_graph: scientific graphics | GraphPad Prism | ggplot2, Plotly | Accurate labels/units, vector exports, accessible color |
| C07 | P1 | open_power: sample size and power | PASS, nQuery | R stats/pwr | Assumptions, effect definition, reference cases |
| C08 | P1 | open_transcribe: caption/transcript workflow | Otter, Rev | whisper.cpp | Local operation, timestamps, human correction |
| C09 | P1 | open_gis: public health spatial analysis | ArcGIS | QGIS, PostGIS | CRS, joins, offline map, aggregation/privacy |
| C10 | P1 | open_pdf: ingestion, annotation and OCR | Acrobat Pro | Tesseract and PDF libraries | Parser safety, fidelity, true redaction verification |
| C11 | P1 | open_cite: references | EndNote | Zotero, CSL | Identifier provenance, RIS/BibTeX export |
| C12 | P2 | open_illustrate: scientific diagrams | BioRender | Inkscape, permissively licensed assets | Original output, license provenance |
| C13 | P2 | open_write: writing assistance | Grammarly | LanguageTool, local models | Opt-in, no silent changes, privacy |
| C14 | P2 | open_project: research coordination | Project, Smartsheet | OpenProject | Dependencies, portable task export |
| C15 | P2 | open_office: documents and spreadsheets | Microsoft 365 | LibreOffice, Rust-native candidates | OOXML round trips, accessibility, offline use |

## Source verification queue

Use official pages as primary records. Confirm actual prices and scope when conducting an expenditure pass. Official starting points:
- CDC Epi Info: https://www.cdc.gov/epi-info/ (verify current product and support status).
- SurveyMonkey pricing: https://www.surveymonkey.com/pricing/
- GraphPad pricing: https://www.graphpad.com/pricing/
- Stata: https://www.stata.com/order/
- Covidence: https://www.covidence.org/
- BioRender: https://www.biorender.com/
- NVivo: https://lumivero.com/products/nvivo/
- Dedoose: https://www.dedoose.com/
- Adobe: https://www.adobe.com/acrobat.html
- Zotero: https://www.zotero.org/
- ODK: https://getodk.org/
- XLSForm: https://xlsform.org/
- R: https://www.r-project.org/
- PRISMA: https://www.prisma-statement.org/

For each candidate record upstream URL, exact commit/tag, SPDX license, last release date, dependencies, redistribution terms, build result, functionality gaps and alternatives. For each paid comparison record SKU, plan, geographic region, price, billing period, tax, eligibility, source URL, observed date and captured evidence. Do not count free institutional access as out-of-pocket spend.

## Cost model

Annual avoidable licensing = sum of baseline subscriptions actually paid and fully replaceable. Net annual benefit = avoided recurring costs minus replacement recurring costs. One-time transition costs (migration, training, hardware) are separate. For a multi-year comparison use explicit price and adoption assumptions, avoid double counting bundles, and report uncertainty. Do not claim a savings amount without task-equivalence and cost evidence.
