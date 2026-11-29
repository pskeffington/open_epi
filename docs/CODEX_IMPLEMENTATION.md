# Codex — OPEN Epi implementation only

Each pass: inspect baseline, add method/test specification, implement, execute checks, record exact evidence and update status. Preserve accepted files and roll back only failing changes. No other applications. Use synthetic/public non-identifiable fixtures. P01 is READY; other passes NOT STARTED. Roles and release gates are in AGENTS.md and docs/VALIDATION.md.

## P01 — Build foundation (READY)

Create Cargo workspace with epi-core, epi-data and CLI; pin stable Rust verified on Linux, commit Cargo.lock. Implement typed study design and analysis request/result skeleton, CLI help/version and synthetic demo. Add unit/integration tests and Linux CI (pinned actions, minimal permissions). Add a reproducible Docker test route if needed. Deliver Cargo.toml, Cargo.lock, rust-toolchain.toml, source, CI and evidence/P01.md. Gate: fmt, clippy, locked build and tests pass from clean checkout; CLI smoke run observed. No placeholder estimates in production API.

## P02 — Local data and study design

Requires P01. Implement CSV import/preview, explicit column coding, data dictionary, missingness, immutable source hash, typed study metadata, project persistence and export/reopen. Test quoted fields, bad headers, invalid counts, duplicate IDs where uniqueness required, missing codes and unsafe paths. Gate: round trip exact values and metadata; source unchanged; interrupted writes recover; independent 2x2 counts match fixture. Deliver epi-data and evidence/P02.md.

## P03 — Core epidemiologic measures (EPI-01–03)

Requires P02. Implement aggregate and row-derived measures: prevalence and incidence proportion with binomial CI, incidence and mortality rates with explicit person-time or population-period denominator, appropriate rate intervals, 2x2 RR/OR/RD with named interval methods, Pearson chi-square and Fisher exact 2x2. Define methods and exclusions for case-control data; do not offer cohort risk measures for case-control sampling. Add descriptive table and 2xN chi-square only when assumptions met. Verify against hand-calculated and independently generated reference values. Gate: documented reference values/tolerances, zero denominators/cells, empty groups, label reversal, integer overflow and invalid designs tested. Deliver epi-core, docs/methods, fixtures, evidence/P03.md.

## P04 — Stratified epidemiology (EPI-04)

Requires P03. Implement stratified 2x2 summaries, Mantel–Haenszel common OR and appropriate tests, explicit heterogeneity assessment and warnings when pooling is inappropriate. Distinguish common OR from adjusted RR; do not silently report either as causal. Gate: reference strata, sparse cells, zero informative strata, permutation tests for ordering and effect orientation; exact interval/test variants documented. Deliver method registry and evidence/P04.md.

## P05 — Study design calculators (EPI-05–06)

Requires P03. Implement sample size for a population proportion, optional finite population and design effect, two independent proportions for cohort/cross-sectional designs, and unmatched case-control planning under stated exposure/OR assumptions. Separate design inputs: alpha, power, expected outcome/exposure, allocation, sidedness, attrition. Choose named validated methods, round up and recompute achieved power when valid. Gate: independently reproduced known cases, invalid probability and impossible sample checks, monotonic properties in applicable regimes, displayed assumptions and rounding. Do not claim PASS-wide replacement. Deliver evidence/P05.md.

## P06 — Diagnostic accuracy (EPI-07–08)

Requires P03. Implement labeled TP/FP/TN/FN, sensitivity, specificity, sample PPV/NPV, likelihood ratios and intervals; distinguish sample predictive values from prevalence-adjusted estimates. ROC from scores and independent binary reference, explicit positive direction, threshold comparator, ties and AUC; add reviewed CI method. Do not recommend clinical thresholds or patient decisions. Gate: known confusion matrices, perfect/reversed/tied scores, all-positive/all-negative outcome, missing values and endpoint behavior; independent AUC/CI reference and plot data. Deliver evidence/P06.md.

## P07 — Native Linux desktop

Requires P02–P06 for complete R1 workflow; shell can be developed after P02 using accepted interfaces. Select GUI via documented build/accessibility ADR. Implement project navigation, aggregate calculator and dataset views, study selector, method-specific input validation, results with denominators/CI/assumptions and saved specs. Use shared core APIs, not UI formulas. Gate: launch on actual Linux desktop, keyboard-only project-to-result path, invalid input recovery, no network required, screenshot and interaction evidence/P07.md.

## P08 — Epidemiological reports (EPI-09)

Requires P03–P07. Build epi-report and export table CSV/JSON, self-contained HTML, SVG and PNG plots; optional PDF only after render tests. Add forest/rate plots and ROC with readable axes, units, uncertainty and accessible table equivalents. Manifest includes original data/spec hash, method version, exclusions and reference group. Gate: reproduce from saved project, numerical output matches engine, visually inspect figures, offline export and reopen. Deliver evidence/P08.md.

## P09 — Extended field epidemiology (EPI-12–13)

Requires P03–P08. Add descriptive outbreak counts, attack rates, epidemic curves with explicit time bins and missing onset handling, matched pair 2x2 and exact McNemar. No live case management, surveillance networking or survey creation. Gate: synthetic outbreak and pair fixtures, bins/counts, denominator validity, reference test comparisons. Deliver evidence/P09.md.

## P10 — Adjusted and advanced epidemiology (EPI-10–11,14)

Requires P03–P08; split into P10a logistic/Poisson, P10b survival, P10c direct standardization, P10d complex survey. Implement only reviewed methods, with convergence, offsets, censoring, ties, reference levels, proportional hazards and survey design/variance assumptions where applicable. Use independently verified libraries or optional adapters with license review; no automatic fallback to a different estimand. Gate each subpass against R reference and diagnostic failures, with explicit scope. No clinical models or predictions for patient care. Deliver evidence/P10*.md.

## P11 — Linux packaging and release

Requires P01–P08 (R1); P09–P10 may remain deferred with honest limitations. Package standalone Linux application; verify clean install/uninstall, offline launch, project export and restore; review security, license inventory/SBOM, dependencies, accessibility and crash recovery. Run end-to-end synthetic benchmark of the paid-product tasks in CAPABILITIES.md. Record actual end-user cost inputs, no parity/savings claims until verified. Generate release checksums, user guide and method index. Gate: all shipped methods accepted by independent reviewer, no unresolved critical defects, verified runtime, maintainer approval. Deliver evidence/P11.md.
