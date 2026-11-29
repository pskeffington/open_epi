# Proposed architecture and data contracts

Status: design proposal; no implementation verified.

## Workspace

Use one Cargo workspace initially. Keep stable domain contracts independent from GUI choice. Evaluate egui/eframe and a web UI adapter only after a Linux prototype; select the smallest maintainable stack that passes accessibility requirements. Prefer SQLite with migrations for local projects. PostgreSQL, hosted survey service and multi-user sync are separate optional workstreams. Use serde for versioned schemas, CSV/JSON interchange, and Arrow/Polars only when benchmarks justify them. Integrate R through a scoped process adapter with explicit scripts/arguments, timeouts and captured versions, not unsanitized shell evaluation.

Proposed paths:
- crates/core: project metadata, IDs, schema, shared typed errors.
- crates/store: SQLite migrations, repository interfaces and backup/restore.
- crates/survey: questionnaire schema, logic, validation and response lifecycle.
- crates/epi: epidemiology calculations with reference fixtures.
- crates/stats: analysis specification and statistical engine adapters.
- crates/review, crates/qual, crates/graph, crates/gis: domain-specific workspaces.
- crates/adapters: file formats, R, document, reference, transcription and optional AI.
- apps/cli: automation and reproducible batch workflows.
- apps/desktop: accessible integrated native workspace.
- fixtures/synthetic: deterministic datasets with manifests and no participant identifiers.
- tests/compatibility: format and numerical regression suites.
- docs/adr: architectural decision records.
- evidence: small sanitized reports and links to CI artifacts; no raw sensitive data.

No module may access another module's database internals directly. Use explicit typed APIs. Keep inputs immutable and version outputs. Write via temporary files or transactions; recover from interruptions; document migrations and reversible backup procedures.

## Interchange contracts

All persisted schemas carry schema_version; opaque stable IDs are scoped to a project. Dates/times use ISO 8601 with explicit timezone or explicit date-only semantics. Distinguish missing, not applicable, refused, skipped and zero. Preserve units and categorical value labels.

| Record | Minimum fields |
|---|---|
| Project | id, title, schema_version, created_at, data_classification, provenance |
| Dataset | id, version, source_hash, variable dictionary, rows/format, import settings |
| Variable | id, name, type, unit, levels, missing_codes, definition |
| Survey | id, version, title, consent_text, questions, logic, publication_status |
| Question | id, type, prompt, options, constraints, display_order, branching rules |
| Response | id, survey_version, status, answers, collected_at, revision, validation errors |
| AnalysisSpec | id, dataset_version, method_id, estimand, variables, filters, missing_policy, parameters |
| AnalysisResult | spec_id, engine/version, estimates, uncertainty, denominators, warnings, provenance |
| ReviewRecord | id, citation identifiers, screening decisions, exclusion reason, extraction fields, provenance |
| QualCode | id, document reference, span, code label, revision, author/role |
| ExportManifest | source_versions, format, tool_versions, hashes, created_at |

Use JSON Schema fixtures and explicit compatibility tests. Survey version is immutable after local publication. New versions must not silently reinterpret old responses. Check conditional rule cycles and references; no arbitrary user-authored executable code. If sync is later implemented, use revision tracking and explicit conflict resolution; never silently discard answers.

## Deployment and security

Default local-only, no account, no telemetry. Local web services bind loopback, use appropriate authentication/CSRF protections and never expose data by default. Scope external adapters to the current project, sanitize file paths and parser inputs, redact logs, and document permission boundaries. Provide export and recovery even without a network. Use system key storage and vetted libraries where encryption is needed; never design custom cryptography. Real sensitive data requires a separate reviewed security, privacy and governance gate.

Cross-project integrations with existing document and analytical tools, Paul's Notes methods, and Nemesis packaging are candidates only: confirm interfaces and licenses at exact revisions before coupling. Keep OPEN Epi independently usable.
