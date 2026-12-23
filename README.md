# Observability

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

Observability gives authorised operators and software a dependable view of technical performance, reliability, distributed execution, monitoring coverage and operational alerts, without mistaking measurements for business facts.

This repository holds the target contract and declarations only; nothing is implemented or released.

## Capabilities

- Registered sources and instruments, with validated metric, span and source-health intake and per-item receipts.
- Qualified windows, traces, service-level objectives and error budgets that show sampling, gaps and unknowns.
- Alert rules, episodes, acknowledgement, silence and maintenance windows.
- Pipeline status, retention, holds, erasure, export and import.
- Headless service and HTTP interface, an in-process recorder and optional Nuxt screens.

It is not a log store, audit record, report builder, incident manager or repair tool.

## Installation and integration

[CONTRACT.md](CONTRACT.md) is the only integration document: see *Install*, *Settings* and *Host passes* for composition, *Client and server functions* for operations, and *Test substitutes* for developing without the implementation.

## Dependencies

PostgreSQL (operational mode), a verified caller and access decisions, server time with UTC assurance, and the Clock, Error Normalisation, UUID Generator and Cryptographic libraries. Configuration, Audit and applicable governance are needed for operational and critical actions. Other integrations are optional.

## Documents

| Document | Holds |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public contract |
| [AGENTS.md](AGENTS.md) | Instructions for implementers and agents |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [RESOURCES.md](RESOURCES.md) | External authorities |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [LICENSE](LICENSE) | Licence |
