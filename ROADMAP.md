# Operation: OPENsource — OPEN Epi roadmap

## Objective

Deliver a free-to-use local public health research suite that enables a nonprogrammer to design a survey, collect and validate data, calculate epidemiological and statistical quantities, reproduce an analysis and export a professional report without a mandatory paid subscription. Maintain an inspectable Rust codebase, portable data and optional adapters to established open-source engines.

The target is reduced end-user cost, not wholesale replication of commercial products or unsupported claims of cost savings. Use modular applications; support an integrated workspace and standalone invocation. Linux x86_64 first, other platforms after qualification. Native Rust is the preference for our code, not a requirement to rewrite validated numerical libraries.

## Milestone register

| ID | Outcome | Accountable role | Prerequisite | Acceptance | Status |
|---|---|---|---|---|---|
| M00 | Repository foundation and qualification plan | Maintainer | Initial repository | Roadmap, license and agent instructions present | REVIEW |
| M01 | Reproducible Rust workspace and local project store | Platform lead | M00 | Build/test on Linux, versioned project schema, backup/restore | READY |
| M02 | Survey designer and offline data collection | Survey lead | M01 | Create, preview, publish locally, collect offline, validate, export | NOT STARTED |
| M03 | Epidemiology and statistical analysis | Statistical lead | M01, M02 interchange | Reference-checked estimates and reproducible reports | NOT STARTED |
| M04 | Literature and qualitative research | Research lead | M01 | Screening, extraction, coding and offline export workflow | NOT STARTED |
| M05 | Visualization, spatial analysis and publication | Visualization lead | M03 | Verified plots, maps and reproducible report exports | NOT STARTED |
| M06 | Productivity integrations | Integration lead | M01, M03 | Optional document, citation, transcription and AI adapters | NOT STARTED |
| M07 | Packaging and user qualification | Release lead | M02, M03 minimum | Offline installation, accessibility, security, recovery and user testing | NOT STARTED |

Role names describe responsibilities, not assigned staff. Maintainer is final acceptance authority; independent statistical and privacy review required where indicated.

## Release sequence

- R0: CLI plus schema and synthetic project fixture. No production data.
- R1: survey designer, local responder, CSV/data dictionary export and basic epidemiology. Fully usable offline for synthetic/public data.
- R2: reproducible statistical analysis, plots, reports, sample-size calculations and GIS.
- R3: systematic review, qualitative coding, transcription and scientific illustration.
- R4: optional office, PDF, citation, writing, project management and local AI adapters; Nemesis packaging after standalone Linux acceptance.

## Prioritization

P0: survey, epidemiology, statistics and the common project/data infrastructure. P1: systematic review, qualitative research, scientific graphics, power calculations, GIS, transcription and PDF/citation interoperability. P2: scientific illustration, writing, project and office integrations. Each module has an independent release gate. Do not wait for every module to release the core suite.

## Cost displacement evidence

Use official published individual plan pricing, region, currency, renewal period, eligibility and access date. Record academic, professional and institutional access separately. Measure licensing exposure and actual migration, hardware, support and training costs. Avoid counting bundled subscriptions twice or presenting avoided licensing as realized savings. Test equivalent user tasks against a documented baseline using synthetic/public fixtures.

## Decisions and constraints

- D01: Retain existing MIT license; review third-party dependencies before redistribution.
- D02: No mandatory account, paid API, subscription, telemetry or hosted service for core tasks.
- D03: Prefer local processing and explicit consent for any network request. Do not use confidential health records or participant identifiers in early testing.
- D04: No clinical decision support, patient diagnosis, regulatory approval or EHR integration in initial scope.
- D05: Prefer upstream contributions and adapters over unnecessary forks; pin dependency releases and document licenses.
- D06: Proposed technologies and crate boundaries are revisable after baseline testing; record ADRs for changes.

See [implementation queue](docs/CODEX_IMPLEMENTATION.md), [validation](docs/VALIDATION.md) and [status](docs/STATUS.md).
