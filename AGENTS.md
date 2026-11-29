# Codex — OPEN Epi engineering instructions

## Scope and authority

Build only the epidemiology application in this repository. Read README.md, ROADMAP.md, docs/CODEX_IMPLEMENTATION.md, docs/ARCHITECTURE.md, docs/CAPABILITIES.md, docs/VALIDATION.md and docs/STATUS.md. The current scope supersedes the former broad OPENsource suite plan. Do not create open_survey, open_stats, open_review or other standalone products. Do not edit external repositories. Preserve existing LICENSE.

## Execution

Inspect git status, current HEAD, tree and evidence. Select the first unblocked pass. Establish a baseline, implement one coherent change, test, document and commit it. Use a reviewable branch unless instructed otherwise. Never discard user changes or force-push. Record exact commands, toolchain, fixture hashes, observed results, commit and failures in evidence/Pxx.md and docs/STATUS.md. Pending checks are not passing checks. Do not advance a failed prerequisite. Escalate scope conflicts to maintainer.

## Engineering

Use stable Rust, pin verified toolchain and dependency versions, commit Cargo.lock, use readable names and domain-focused comments, explicit Result errors, checked integer arithmetic, bounded allocations, safe file handling and typed inputs. Keep UI separate from epidemiological engine. No duplicated formulas in UI. Avoid custom cryptography, arbitrary code execution, macros from imported files and unnecessary unsafe. Document each method's source and assumptions. Run cargo fmt --all -- --check, cargo clippy --workspace --all-targets --locked -- -D warnings, cargo build --workspace --locked and cargo test --workspace --locked. Add Linux CI with minimal permissions, pinned actions and synthetic fixtures. If available, inspect the maintainer's rust_bp standards at exact ref; no assumptions about its content.

## Scientific rules

A method must state the study design, estimand, denominator/unit, reference group, missingness, interval/test method, and conditions of validity. Return typed undefined/non-estimable results with warnings rather than infinity/NaN as valid conclusions. No silent zero-cell corrections or automatic test selection based solely on significance. Independent hand calculations and pinned R scripts must verify each engine method. R is a validation dependency unless an explicitly accepted optional adapter is needed for advanced methods. Maintain a method inventory and references. Report effect estimates and uncertainty, not unsupported causal or clinical interpretations. Never claim clinical qualification.

## Data and release

Default synthetic or approved public non-identifiable data. No PHI, participant identifiers, secrets or confidential records in Git, CI, logs or public examples. Local-only by default; no network or cloud upload. Validate file inputs, preserve original bytes and back up local projects. Accessibility testing requires actual keyboard and assistive technology checks. Do not claim HIPAA or Section 508 compliance without appropriate evidence. Use actual Linux runtime and recovery tests; do not equate a successful build with production readiness.

## Responsibilities

Platform engineer owns workspace/store/CLI; epidemiology reviewer owns methods and estimands; independent QA verifies reference fixtures; UX engineer owns desktop and accessible reporting; security reviewer owns file handling/privacy/dependencies; maintainer approves release. These are roles, not evidence that agents or staff have been assigned.

Next action: execute P01 only. No suite scaffolding.
