# Codex engineering instructions

## Mission and authority

Build OPEN Epi as a local-first, open-source public health productivity suite in Rust. Read README.md, ROADMAP.md, docs/ARCHITECTURE.md, docs/CODEX_IMPLEMENTATION.md, docs/CAPABILITIES.md, docs/VALIDATION.md and docs/STATUS.md before editing. Existing LICENSE is authoritative. Respect more specific nested AGENTS.md files if introduced.

## Execution protocol

1. Inspect current branch, git status, recent commits, repository tree and existing evidence. Do not discard user changes or overwrite accepted work.
2. Select the first READY pass whose dependencies are satisfied. Execute one coherent pass per workstream. Parallel agents may work only on clearly owned, non-overlapping paths with agreed interfaces.
3. Establish baseline, add focused tests, implement, run checks, and document exact results. Use small reviewable commits. Never force-push, expose secrets, or silently change licenses. Use a feature branch/PR for implementation unless the maintainer directs otherwise.
4. Update docs/STATUS.md and an evidence record for the pass, including commit/reference, commands, toolchain, fixture checksums, test result and known limitations. Label unrun tests PENDING. Do not report compilation as a GUI, deployment or statistical acceptance result.
5. If blocked, preserve evidence, record owner and cause, and select an independent ready task. Never bypass a safety or scientific validation gate.

## Agent responsibilities

- Platform: workspace, shared schemas, storage, CLI, migrations, packaging.
- Survey: form editor, validation, conditional logic, response lifecycle and interoperability.
- Epidemiology/statistics: estimands, denominators, missingness, reproducible R/reference comparisons and uncertainty.
- Research: review screening, extraction, coding, references and evidence provenance.
- UX/accessibility: keyboard and assistive technology, error feedback, usability and export workflows.
- Security/privacy: threat model, local storage, file parsers, permissions, dependency audit and release controls.
- QA/release: independent fixture and regression verification, Linux runtime tests, release evidence.
- Economics: verify public pricing, map equivalent tasks, document costs and avoid speculative savings.

## Rust engineering standards

Use stable Rust with an explicitly pinned toolchain after baseline verification. Commit Cargo.lock for applications. Use meaningful names, small functions, typed errors, clear public API docs and comments explaining domain reasoning and invariants. Prefer readable maintainable code over cleverness. Avoid unnecessary unsafe, global mutable state and unbounded allocations. Validate untrusted documents, paths and schema inputs; do not execute macros or arbitrary embedded code. Use rustfmt, Clippy and test gates; document exceptions rather than suppressing warnings indiscriminately. Separate UI, data, domain logic and adapter interfaces. Keep dependencies minimal and auditable. Inspect the maintainer's Rust best-practice repository if available and cite its exact ref; do not assume its contents.

## Statistical and privacy rules

Define estimand, unit, denominator, missing-data policy, confidence interval method and applicable assumptions. Cross-check with trusted references and independently generated R or hand-calculated fixtures. Do not present observational associations as causal, or generic calculators as clinical advice. Keep results linked to data version, analysis settings and software version. Use synthetic/public non-identifiable data by default. No real PHI, personal identifiers, credentials or participant recordings in Git, CI, logs or public artifacts. Do not claim HIPAA compliance, IRB approval or medical-device status. Protect source files; avoid destructive writes. No network or AI upload without explicit consent; local inference is optional, not required for core tasks. Human review is required for substantive AI output.

## Definition of done

Acceptance criteria in the relevant pass and docs/VALIDATION.md must be met with evidence. A plan, scaffold, merge or passing unit test alone is not a production release. Report actual findings, failed checks, pending human review and next ready pass.
