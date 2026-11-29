# OPEN Epi — validation contract

Each method must have a method ID/version, design, input domain, denominator and unit, estimand, formula/reference, assumptions, CI/test method, missingness and zero-cell policy, independently specified expected outputs and error behavior. Reference source: authoritative methods literature and versioned independent R scripts or verified hand calculations; vendor examples supplement, not replace, numerical verification. Record exact package versions, commands, input hashes and numeric tolerances before execution. Counts exact; for finite floating values set per-method absolute/relative tolerances with rationale (initial proposal 1e-8 absolute and 1e-6 relative for well-conditioned simple calculations, review per method). Never pass incorrect undefined/overflowing values as valid. Avoid arbitrary continuity corrections. Use test cases that separate estimands and catch reversed groups.

| Gate | Required evidence |
|---|---|
| Build | Clean Linux locked build, tests, fmt/Clippy, CI ref |
| Data | Round-trip exact values/coding, source hash, missingness, safe failures, restore |
| Epidemiology | Reference comparisons and edge cases for every shipped design/method |
| Diagnostic | Score ties, threshold direction, confusion counts and independent AUC/CI |
| Study design | Named formula, input checks, sample-size rounding and independent results |
| Desktop | Actual Linux interaction, keyboard workflow, readable errors and accessible labels |
| Reports | Engine/table/figure agreement, export/reopen, rendered output inspection |
| Security | No default network, safe parsing, no sensitive fixtures, dependency audit/SBOM |
| Release | Clean installation, offline end-to-end workflow, recovery, sign-off |
| Paid-task benchmark | Equivalent task scoped to specific method, test dataset, accuracy, user workflow, license terms and total-cost assumptions; unavailable licensed tests marked pending |

Use evidence ladder: PLANNED, IMPLEMENTED, STATICALLY CHECKED, EXECUTED, INSPECTED, ACCEPTED. No promotion merely because code was written, CI passed or plan exists. Record limitations and failures honestly. No real PHI in Git/CI, clinical recommendations, claim of regulatory compliance or assertions of full commercial equivalence. Benchmark only functions relevant to epidemiology.
