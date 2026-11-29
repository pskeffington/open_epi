# OPEN Epi — paid end-user capability comparison

## Price evidence

Public vendor list pricing reviewed 2026-11-29. USD unless noted. Annual single-user plans, new-purchase prices where applicable. Academic eligibility, taxes, location and renewals can differ. These are published offers, not actual individual purchases, market shares or verified savings. Each product is a comparison target for a subset of tasks only.

| Product | Individual plan | Price / year | Primary source |
|---|---|---:|---|
| PASS | Commercial single-user | $1,195 | https://www.ncss.com/online-store/ |
| PASS | Academic single-user | $895 | https://www.ncss.com/online-store/?price=academic |
| GraphPad Prism | Corporate personal | $520 | https://www.graphpad.com/how-to-buy/ |
| GraphPad Prism | Academic personal | $260 | https://www.graphpad.com/how-to-buy/ |
| GraphPad Prism | Student personal | $142 | https://www.graphpad.com/how-to-buy/ |
| Stata/MP 2-core | Prof+ faculty/staff | $395 | https://www.stata.com/order/new/edu/profplus/ |
| Stata/SE | Prof+ faculty/staff | $275 | https://www.stata.com/order/new/edu/profplus/ |
| Stata/BE | Prof+ faculty/staff | $175 | https://www.stata.com/order/new/edu/profplus/ |
| MedCalc | Single-user subscription | EUR 179 | https://www.medcalc.org/en/manual/png/ |

CDC Epi Info is a historical free reference, not a paid product: https://www.cdc.gov/EpiInfo/ reports development and technical assistance discontinued since September 2025. Existing users may have free tools or institution-funded access. Do not conflate this application with CDC Epi Info or the separate OpenEpi project. Check branding before release.

## Capability source register

- S01 Stata epidemiology: https://www.stata.com/features/epidemiology/
- S02 Stata epidemiologic tables: https://www.stata.com/features/overview/tables-for-epidemiologists/
- S03 CDC StatCalc: https://www.cdc.gov/epiinfo/user-guide/statcalc/statcalcintro.html
- S04 MedCalc ROC: https://www.medcalc.org/en/manual/roc-curves.php
- S05 PASS scope and pricing: https://www.ncss.com/online-store/
- S06 Prism licensing: https://www.graphpad.com/how-to-buy/ (verify exact graph/analysis method capabilities before comparative testing).
- S07 CDC Epi Info: https://www.cdc.gov/EpiInfo/

## Requirements and engineering targets

| ID | Benchmark | Target workflow | Priority | Pass |
|---|---|---|---|---|
| EPI-01 | Stata, CDC | Prevalence, incidence proportion, person-time rates, mortality with explicit population/time and intervals | P0 | P03 |
| EPI-02 | Stata, CDC | Design-appropriate 2x2 risks, RR, OR, RD and intervals | P0 | P03 |
| EPI-03 | Stata, CDC | 2x2 and 2xN contingency tables, chi-square and Fisher exact where defined | P0 | P03 |
| EPI-04 | Stata, CDC | Stratified 2x2 tables, MH common OR, homogeneity diagnostics, explicitly chosen estimands | P0 | P04 |
| EPI-05 | PASS, CDC | Single proportion/population survey sample size with design effect and finite population option | P0 | P05 |
| EPI-06 | PASS, CDC | Cohort/cross-sectional and unmatched case-control sample size | P0 | P05 |
| EPI-07 | MedCalc | Sensitivity, specificity, PPV/NPV, likelihood ratios and confidence intervals | P0 | P06 |
| EPI-08 | MedCalc | Threshold tables, ROC curve, AUC and uncertainty | P0 | P06 |
| EPI-09 | Prism comparison | Epidemiological rate/effect plots, forest plot, exportable tables/figures | P0 | P08 |
| EPI-10 | Stata comparison | Logistic and Poisson models with exposure offset, adjusted estimates | P1 | P10 |
| EPI-11 | MedCalc/Prism comparison | Kaplan–Meier, log-rank and Cox model after independent validation | P1 | P10 |
| EPI-12 | CDC Epi Info | Outbreak case definitions as metadata, attack rates, epidemic curves and descriptive summaries | P1 | P09 |
| EPI-13 | Stata, CDC | Matched case-control tables and exact McNemar | P1 | P09 |
| EPI-14 | Stata comparison | Direct standardization and complex-survey estimates with explicit weights/design | P1 | P10 |

Benchmark features beyond the cited core methods are proposed targets; verify current vendor method documentation before claiming parity. More than one tool can address the same workflow. Do not sum alternative or overlapping subscriptions as savings. Compare a predefined user task, exact procedure, supported scope, correctness, offline usability, accessibility, report quality and cost. Record whether users actually pay, and distinguish list-price exposure from net savings after migration/training/support. A zero mandatory license fee is the target, not a claim of zero total cost.

## First paid-task substitution benchmark

For each synthetic dataset: import or enter counts, specify study design, run the method, verify estimate/CI/test, generate a report, reopen and reproduce. Measure number of successful tasks, time and user steps, output correctness and costs. Compare against a lawfully available licensed tool when available, or documented public examples and independent R calculations. Mark licensed comparisons PENDING if no access. No benchmark results fabricated.
