# OPEN Epi

An open-source, local-first epidemiological analysis application written in Rust. OPEN Epi targets public health researchers and practitioners who need scientifically reproducible analysis without mandatory software subscriptions or cloud accounts.

## Scope

The application imports existing study datasets, supports aggregate-count calculators, computes epidemiological measures and uncertainty, evaluates diagnostic performance, plans study sample sizes, and exports epidemiological tables, figures and reports. Linux is the initial deployment target. The CLI and desktop UI share the same calculation engine.

This repository is for OPEN Epi only. Standalone survey builders, general statistical packages, Office applications, transcription, literature review, general GIS, reference managers and other OPENsource projects are outside scope. Epidemiological analysis of imported survey responses is in scope; designing or distributing surveys is not.

## Development status

Requirements and engineering plan only. No software build, numerical qualification, deployment or product-equivalence claim has been established.

## Engineering documentation

- [Roadmap](ROADMAP.md)
- [Codex instructions](AGENTS.md)
- [Implementation passes](docs/CODEX_IMPLEMENTATION.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Paid capability comparison and target register](docs/CAPABILITIES.md)
- [Validation gates](docs/VALIDATION.md)
- [Status](docs/STATUS.md)

MIT license. See [LICENSE](LICENSE).
