# OPEN Epi — isolated engineering roadmap

## Objective

Build one epidemiology application in Rust that allows a user to import local study data or enter aggregate counts, select an appropriate epidemiologic study design, calculate interpretable effect estimates and uncertainty, and generate reproducible research outputs without paying a mandatory license fee.

The target is a tested subset of paid Stata, MedCalc, PASS and GraphPad Prism workflows, with historical CDC Epi Info StatCalc as a functional baseline. See docs/CAPABILITIES.md for source-linked pricing and task requirements. Do not claim complete product equivalence.

## Scope lock

IN: epidemiological data ingestion, data dictionary, cohort/cross-sectional/case-control/person-time analysis, diagnostic accuracy, sample size, basic epidemiological figures, outbreak time-series summaries, appropriately validated adjusted models and reporting.

OUT: independent survey designer/hosting, general-purpose statistics suite, Office, transcription, systematic review, document management, general GIS, AI services, procurement systems, institutional health record systems, clinical decisions and patient diagnosis. Do not create those applications or their scaffolds. No inter-repository dependency required. Separate research-only survey analysis from survey creation. Do not carry forward any previous suite-level tasks.

## Milestones

| ID | Deliverable | Dependencies | Gate | Status |
|---|---|---|---|---|
| M01 | Single application workspace, core types, CLI, Linux CI | None | Reproducible locked build and smoke tests | READY |
| M02 | Local data import, study design metadata and project persistence | M01 | Exact fixture round trip and safe import | NOT STARTED |
| M03 | Core epidemiology and stratified analysis | M02 | Hand and independent reference results agree | NOT STARTED |
| M04 | Study planning and diagnostic accuracy calculators | M03 | Prespecified numeric and edge-case acceptance | NOT STARTED |
| M05 | Linux desktop and reproducible epidemiology reports | M03–M04 | Offline end-to-end interaction and export | NOT STARTED |
| M06 | Extended epidemiology: outbreak curves, matched studies, models, standardization | M03–M05 | Method-by-method validation | NOT STARTED |
| M07 | Linux release qualification | M05 minimum | Installation, recovery, security and independent review | NOT STARTED |

R0: runnable CLI, data contracts, synthetic fixtures. R1: core and stratified tables, planning calculators, diagnostic analysis, desktop and reports. R2: extended methods individually qualified. Release core independently of deferred advanced methods. No schedule, budget or accepted runtime evidence assumed. P01 is the next pass. Scope control supersedes prior suite-level roadmap at 9e4644952a12e52cce9c840f4dd324a7482bc019.

Maintain MIT license. Prefer native Rust for application code; evaluate reviewed, pinned numerical dependencies and independent R reference scripts. No mandatory R installation for the core calculations. No mandatory account, paid API, telemetry or cloud service.
