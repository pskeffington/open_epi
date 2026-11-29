# Validation and release acceptance

## Evidence ladder

PLANNED -> IMPLEMENTED -> STATICALLY CHECKED -> EXECUTED -> INSPECTED -> ACCEPTED. Unrun checks are PENDING; failed checks are FAIL. No claim of acceptance without a reproducible result and reviewer where required.

| Gate | Required evidence |
|---|---|
| Build | Clean Linux clone; exact toolchain and lockfile; build and test logs; CI commit |
| Data integrity | Round trips, type and missingness preservation, corruption detection, atomic writes, recovery |
| Statistics | Method definition, independent reference values and tolerances specified before comparison, edge cases, source/version, reproducible script |
| Survey | All supported question types, invalid constraints, branching, skipped/missing, immutable versions, interrupted sessions and export |
| Accessibility | Keyboard navigation, visible focus, labels, screen-reader tests where supported, contrast, readable errors, accessible exports; record limitations, no unsupported Section 508 claim |
| Privacy | Synthetic fixtures only by default; no secrets/PHI in logs or Git; offline operation; explicit network consent; scope boundaries |
| Security | Threat model, reviewed dependency licenses, vulnerability audit, unsafe parser tests, authorization checks where relevant, release provenance/SBOM |
| Runtime | Actual Linux desktop interaction, not just compilation; clean install, uninstall, offline operation and restore |
| Interoperability | Document/data format fixture comparison; no claim of full product compatibility without representative tests |
| Economic | Dated price sources and equal-task benchmark; distinguish individual, academic and institutional prices; documented costs and uncertainty |

Use deterministic synthetic fixtures with expected outputs and hash manifests. Use independently generated reference results, not values derived from the same implementation. Handle undefined estimates explicitly rather than hiding errors. Test unknown formats, malformed files and interrupted writes. Record performance baseline (fixture size, hardware, memory, runtime); set numerical performance targets only after a measured baseline.

## Evidence template

- Pass ID, scope, commit/branch, date, runner/OS and toolchain.
- Input fixture identifiers, hashes, expected values and source.
- Exact commands, exit status, observed result, CI/artifact URLs.
- Static vs execution vs visual/human results separately.
- Known defects, impact, rollback, next action and owner.
- Decision: READY / IN PROGRESS / BLOCKED / REVIEW / ACCEPTED / DEFERRED.

## Data governance

Public repository and CI are not suitable for confidential health records. Use synthetic data and approved public non-identifiable data. Real research data requires study-specific authorization, institutional policy, privacy and security review, storage/retention rules and risk assessment before use. No health diagnoses, automated clinical decisions or certification claims. Any AI-assisted screening, writing, coding or transcription must be reviewable and must not transmit data without explicit permission.
