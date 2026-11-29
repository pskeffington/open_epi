# OPEN Epi — single-application architecture

Proposed Rust workspace, subject to implementation and accessibility review. No other OPENsource applications. Use one shared epidemiological engine with CLI and desktop consumers.

- crates/epi-core: study design, typed domain records, method registry, aggregate and row-based calculations, result/error types.
- crates/epi-data: CSV import/export, dictionary, filters, local project persistence, immutable original input references and hashes.
- crates/epi-report: render method-specific tables, figures and reproducible HTML/CSV/JSON output.
- apps/cli: batch and aggregate calculators.
- apps/desktop: native Rust UI candidate (egui/eframe subject to accessibility ADR), dataset view, design selector, method forms and results.
- fixtures/synthetic: deterministic test data and independently specified reference outputs.
- tests/reference: versioned reference scripts, method comparison and edge-case tests.
- docs/methods: estimands, equations, assumptions, citations, tests and limitations.
- evidence: sanitized logs and screenshots, never participant data.

SQLite may be used for metadata and project storage after evaluating a simpler portable project format; document ADR and migration/recovery. CSV/JSON are required initial interchange. XLSX import is optional after CSV reliability. Use versioned schemas. No network services, accounts, hosted storage, external AI or general-purpose scripting in initial scope.

## Data contracts

Project: id, schema_version, title, created_at, data classification, source hashes. Dataset: version, column types, units, levels, missing codes, import settings and exclusions. StudyDesign: cohort, cross-sectional, unmatched case-control, matched case-control, person-time or diagnostic accuracy; reference group, outcome definition, exposure definition, time unit and relevant sampling design. AnalysisSpec: method_id/version, study design, inputs (aggregate or dataset), explicit filter, group coding, CI level/method, missingness and parameters. AnalysisResult: estimates, units, denominators, cell counts, interval bounds, test details, warnings, undefined values/reason, spec hash, engine version. ReportManifest: data/spec hashes, method references and versions, software version and export time.

Preserve typed missingness versus zero. Never silently choose case/control coding, reverse exposure, mix person-time units or reinterpret OR as RR. Aggregate input and dataset-derived counts must use identical domain methods. Validate finite values, nonnegative integral counts and denominators with checked arithmetic. Handle overlapping strata/invalid pairs explicitly. Use deterministic ordering and recorded seeds for stochastic procedures.

## Desktop workflow

Create/open project -> import CSV or enter aggregate table -> define design and variables -> inspect exclusions and denominators -> select method -> compute -> inspect results and assumptions -> export -> reopen/reproduce. A no-code path for every accepted R1 method is required. Use keyboard navigation, accessible labels, clear invalid-input messages, readable plots and equivalent result tables.

## Independence

R/reference packages are development and validation tools, not required for the core runtime. Optional advanced method adapters require a decision record and independent test. No duplicate calculation code in UI. No broad productivity-suite crates.
