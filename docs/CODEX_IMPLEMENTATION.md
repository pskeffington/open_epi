# Codex implementation queue

The maintainer has requested the roadmap and agent handoff. Start P01 after reviewing the documentation baseline. All passes below are planned. Each implementation pass requires current source inspection, narrow changes, tests, a sanitized evidence note and a status update. If a gate fails, retain the previously accepted state, revert only the new change if necessary, and document the defect.

## P01 — Reproducible workspace and executable baseline (READY)

Owner: platform; reviewer: QA. Prerequisite: initial MIT repository and documentation.
1. Inspect current files; pin a tested stable Rust toolchain; create Cargo workspace with core, store and CLI members.
2. Implement a minimal CLI with help/version and deterministic synthetic project creation/inspection. Add typed errors and read/write tests.
3. Add Linux CI for formatting, Clippy, locked builds and tests; use pinned actions with minimal permissions. Add a reproducible Docker build/test route if needed.
Deliverables: Cargo.toml, Cargo.lock, rust-toolchain.toml, crates/core, crates/store, apps/cli, .github/workflows/ci.yml, synthetic fixture, evidence/P01.md.
Gate: clean Linux checkout builds with cargo build --workspace --locked; cargo fmt --all -- --check; cargo clippy --workspace --all-targets --locked -- -D warnings; cargo test --workspace --locked. CLI creates, reopens and lists a project; invalid path fails cleanly. Record actual execution and CI URL; do not claim desktop readiness.

## P02 — Local project store and portable data (NOT STARTED)

Owner: platform. Requires P01. Implement versioned project/dataset schemas, SQLite migrations, data dictionary, CSV/JSON import/export, explicit missing codes, checksums and atomic writes. Add backup/restore and malformed input tests.
Deliverables: crates/core, crates/store, fixtures/synthetic, docs/schema, evidence/P02.md.
Gate: fixture round-trip preserves values/types/labels/missingness; duplicate identifiers and malformed input rejected; backup restoration verified; original input hash unchanged.

## P03 — Desktop shell (NOT STARTED)

Owner: UX/platform. Requires P01–P02. Compare native Rust GUI candidates; record ADR based on accessibility, maintainability, packaging and build results. Implement project browser, module navigation, import/export and errors; reuse CLI domain APIs.
Deliverables: apps/desktop, docs/adr, evidence/P03.md.
Gate: Linux desktop launch, keyboard-only project creation/open/close, clear focus indicators and error recovery; record screenshots and actual interaction test. Headless CI is not sufficient for GUI acceptance.

## P04 — Survey schema and validation (NOT STARTED)

Owner: survey. Requires P02. Implement immutable published versions; question IDs, text/number/date/single/multiple choice/Likert, constraints, required fields and declarative skip rules. Reject cycles, invalid references and inconsistent choices. Unit-test missing/skip/refusal distinctions.
Deliverables: crates/survey, JSON fixtures, evidence/P04.md.
Gate: synthetic questionnaires validate; invalid rules fail; scoring/branching matches expected paths; old responses remain tied to original version.

## P05 — Survey designer and local collection (NOT STARTED)

Owner: survey/UX. Requires P03–P04. Implement visual editor, question reorder, preview, draft/publish, responder, save/resume, local validation and CSV/JSON/data-dictionary export. Add local printable survey export. Defer network distribution, authentication and synchronization.
Gate: create, edit, publish and complete a survey with network disconnected; restart/resume; export exact synthetic response values and provenance; keyboard usability checked. Deliver evidence/P05.md and end-to-end test.

## P06 — Epidemiological core (NOT STARTED)

Owner: statistical lead. Requires P02; survey interchange after P05. Define and implement prevalence, incidence proportion, person-time incidence rate, 2x2 risk ratio/odds ratio/risk difference, specified confidence intervals and explicit denominator handling. Add typed results/warnings and reproducible export. No automated diagnosis.
Gate: independent hand/R fixtures agree within documented absolute/relative tolerances; zero cells, zero denominators, missing data and invalid counts tested; methods and estimands visible. Deliver crates/epi, reference scripts, evidence/P06.md.

## P07 — Statistical analysis and sample size (NOT STARTED)

Owner: statistical lead. Requires P06. Implement descriptive statistics, contingency tables, common two-group comparisons and regression through a reviewed R adapter, then sample-size/power routines. Expose method choice, effect estimate, confidence interval, assumptions, missingness and analysis script. Do not silently auto-select tests based only on significance. Bound subprocess time/resources.
Gate: reproducible fixtures for each method, reference package versions, parameter/assumption checks, failure states and exact analysis manifest. Deliver crates/stats, reference scripts, evidence/P07.md.

## P08 — Publication graphics and reports (NOT STARTED)

Owner: visualization. Requires P06–P07. Implement labeled histogram, boxplot, scatter, rate and forest plot templates; vector/raster exports, accessible color and tabular alternatives. Create reproducible HTML/report export; verify PDF path separately.
Gate: correct underlying data/labels/units; reference values match; rendered outputs inspected; report includes source hash and method. Deliver crates/graph, report templates, evidence/P08.md.

## P09 — Systematic review (NOT STARTED)

Owner: research. Requires P02–P03. Implement RIS/BibTeX import, DOI-aware deduplication with human override, title/abstract/full-text decisions, exclusion reasons, extraction templates and flow-count export. Keep separate reviewer decisions and adjudication. No automatic irreversible exclusion.
Gate: fixture with known duplicates and decisions yields correct audit and flow totals; export/reimport preserves provenance. Deliver crates/review, evidence/P09.md.

## P10 — Qualitative analysis and transcription (NOT STARTED)

Owner: research. Requires P02–P03. Implement local document import, stable spans, codebook, coding/memo, revision history and CSV/JSON export. Add optional offline transcription adapter only after checking model/license and accuracy with consented or synthetic fixtures.
Gate: coded spans remain valid or flag revision conflict; exported coding matches source; transcription timestamps and correction workflow verified, no automatic network. Deliver crates/qual and adapter, evidence/P10.md.

## P11 — GIS and productivity adapters (NOT STARTED)

Owner: integration. Requires P02; GIS requires P06 for rates. Evaluate QGIS/PostGIS interchange, coordinate reference systems, GeoJSON/CSV spatial joins, aggregated mapping and offline cache. Add separate reviewed adapters for PDF/OCR, references, diagrams, writing, project tools, and Office export. Defer local AI until core workflows are usable. Treat imported documents as data, not instructions.
Gate: known spatial fixture joins correctly and CRS is explicit; export fidelity and source hashes checked; each optional adapter independently testable, opt-in and license-reviewed. Split into one pass per adapter when ready. Deliver crates/gis, crates/adapters, evidence/P11-*.md.

## P12 — Release qualification and cost comparison (NOT STARTED)

Owner: QA/release; reviewers: statistics, privacy, accessibility, maintainer. Requires P05/P06 minimum for R1. Run synthetic end-to-end survey-to-analysis-to-report workflow on clean Linux. Test offline behavior, installation, backup/recovery, file/parser safety, dependency licenses and vulnerabilities. Compare user tasks and actual costs against paid alternatives; document training/hosting/hardware. Produce signed/checksummed release artifacts, SBOM and installation guide; test Nemesis only after standalone acceptance.
Gate: all R1 critical gates pass and limitations documented; no unresolved critical security defects; independent numerical and accessibility review; human maintainer sign-off. No claims of clinical suitability, HIPAA compliance or realized savings.
