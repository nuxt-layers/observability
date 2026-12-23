# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/observability` is the technical monitoring service of Nuxt Layers. It collects qualified metrics, traces and source health, evaluates service-level objectives and alert rules, and reports what it cannot see. Headless core, optional presentation.

- **Owns:** source and instrument definitions, admitted observations and spans, windows, objectives, rules, alert episodes and annotations, maintenance windows, monitoring coverage and pipeline status, its receipts, data operations and outbox.
- **Never owns:** business transactions or outcomes, diagnostic records (Logging), accountable evidence (Audit), authored reports (Reporting), notice delivery (Notifications), identity or permissions (IAM), time correction, configuration custody, infrastructure operation, repair, incident cases or legal conclusions.

### Governing documents

- [CONTRACT.md](CONTRACT.md) is the public contract: implement it exactly. The design (entry *Observability conceptual design* in [RESOURCES.md](RESOURCES.md)) governs behaviour, ownership and acceptance. Where they differ, stop and reconcile them; never choose silently.
- A change to public behaviour, or to what is implemented, updates `CONTRACT.md`, `capability.json` and `infrastructure-requirements.json` together in the same pull request.
- Consume only the published contracts of other artefacts (*Provider contracts reviewed*). Where one is unpublished or partial, build the owned port with a test substitute and leave the real integration disabled. Open points are under *Relationships with other artefacts* in the contract.

### Development requirements

- Before implementing behaviour, write the test specification the engineering standard requires under `docs/`, derived from the design and contract, and write contract tests first wherever practicable.
- Source directories are `app/`, `server/` and `shared/`; there is no `src/`. Contracts stay framework independent; the core never imports presentation.
- Publish a `STORAGE-REGISTER.md` and a threat model with the first persistence code. Never edit a released migration.
- Versions follow `toolchain.json`; update it only with the Development Tools `toolchain sync` command. No install scripts.

### Rules that protect the contract

- Fail closed. No in-memory, file or permissive fallback outside diagnostic mode, which is never a fallback.
- Scope, actor and assurance come only from trusted server ports.
- Unknown is never zero or healthy; missing data never resolves an alert; acknowledgement and silence never change a condition.
- No secrets, personal data, free text or undeclared labels in telemetry, events, diagnostics or errors.
- Use Clock, Error Normalisation, UUID Generator and Cryptographic rather than local equivalents.
- Test substitutes are refused outside test configuration.

### Verification

No build or test tooling exists yet. The implementation adds `package.json` scripts and records the checks here. Prepare, but do not run without authorisation, the checks CI and the owner execute.
