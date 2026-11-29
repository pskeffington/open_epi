# Development status

Baseline observed: initial main commit fedf0849aca7b37cfc422d4895ea524e5eed2bd6 contains only README.md and MIT LICENSE. No application code or runtime evidence at this baseline.

| Pass | State | Evidence / next action |
|---|---|---|
| M00 planning | REVIEW | Roadmap and Codex instructions authored; verify committed tree |
| P01 workspace | READY | Implement minimal CLI/core/store, toolchain and Linux CI |
| P02–P12 | NOT STARTED | Dependencies and gates in docs/CODEX_IMPLEMENTATION.md |

## Handoff

Active next pass: P01. Accountable role: platform lead, with maintainer acceptance. No engineering agents have been independently launched and no application builds or tests have run. Preserve MIT license. Proposed architecture and candidate upstream integrations require validation. No real health data in public Git or CI.

## Open risks and decisions

- R01: statistical correctness — independent numerical reference and domain review required.
- R02: accessibility — native GUI selection depends on actual keyboard and assistive technology evaluation.
- R03: dependency licensing — pin and verify upstream SPDX terms before redistribution.
- R04: privacy — no sensitive records until reviewed controls and authorization exist.
- R05: costs — no product-level savings until verified price and equivalent-workflow evidence.
- R06: branding — check name/trademark availability before public release; open_epi is current repository identifier.
