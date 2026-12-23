# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned. Reviewed 2026-12-23.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Observability conceptual design | Ownership, behaviour, interfaces and acceptance | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/observability/services-record.md) |
| Observability descriptor | Interface identifiers and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/services/observability/artefact.json) |
| Architecture Standard | Applicable requirements | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| Capability Standard | Applicable requirements | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Applicable requirements | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering Standard | Applicable requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Identity and Access Standard | Applicable requirements | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Nuxt Layer Standard | Applicable requirements | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Presentation Standard | Applicable requirements | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Privacy Standard | Applicable requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Security Standard | Applicable requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| TypeScript Package Standard | Applicable requirements | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| ADR-0001 | Repositories and composition | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Persistence and owned schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Data-store security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Delivery and dependencies | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless capabilities | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Specialisation and composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0018 | Policy governance | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework independence | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0022 | Shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Provider contracts reviewed

Informative record of the public contracts this contract was reconciled against. Software dependencies follow ADR-0008.

| Entry | Used for | Verified reference |
|---|---|---|
| clock | Time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| error-normalisation | Error catalogue | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| uuid-generator | Identifiers (proposed) | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| cryptographic | Digests | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| authentication | Caller and assurance | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| authorisation | Decisions and permission shape | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| iam-integration | Caller resolution | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| identity | Tenant and group references | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| configuration | Settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| audit | Evidence | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| privacy | Constraints (partial facets) | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| legal-compliance | Constraints (partial facet) | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| policy | Governance (partial facet) | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| logging | Diagnostics (proposed) | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| message-queue | Event custody and measurements | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| caching | Cache and measurements | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| reporting | Projections and measurements | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| scheduler | External trigger (partial facet) | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| temporal-gateway | Example of a technical producer | [CONTRACT.md](https://github.com/nuxt-layers/temporal-gateway/blob/master/CONTRACT.md) |
| theme-manager | Semantic theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| ui | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |

## Related conceptual designs

Informative: they explain provider intent where no complete public contract is published. They do not add to this contract.

| Entry | Used for | Verified reference |
|---|---|---|
| Notifications design | Notice delivery | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/notifications/services-record.md) |
| Workflow design | Procedure outcomes | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/workflow/capability-record.md) |
| Help design | Help resolution | [presentation-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/help/presentation-record.md) |
| Localisation design | Translation workflow | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/localisation/capability-record.md) |
| Privacy design | Constraints | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/privacy/capability-record.md) |
| Legal Compliance design | Constraints and holds | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/legal-compliance/capability-record.md) |
| Scheduler design | Triggers | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/scheduler/services-record.md) |

## Infrastructure

Normative for resource selection.

| Entry | Governs | Verified reference |
|---|---|---|
| Infrastructure contract | Resources, UTC assurance and gates | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Infrastructure catalogue | Database and time resources | [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Development Tools catalogue | Toolchain versions recorded in `toolchain.json` | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) |

## Standards

Normative where the contract or design names the format or target; entries marked informative are not. Links other than UCUM are taken from the architecture resource register. On 2026-12-23 the OpenTelemetry and OWASP ASVS links were retrieved and matched; the other hosts could not be reached from the review environment, so verify those before relying on them for acceptance.

| Entry | Used for | Verified reference |
|---|---|---|
| OpenTelemetry Specification | Telemetry semantics | [OpenTelemetry Specification](https://github.com/open-telemetry/opentelemetry-specification/blob/4e01937ed7d734e5f4feb8ffba89f1b6b960ab59/specification/README.md) |
| W3C Trace Context | Trace identifiers and propagation | [W3C Trace Context](https://www.w3.org/TR/2021/REC-trace-context-1-20211123/) |
| UCUM | Units | [UCUM](https://ucum.org/ucum) |
| RFC 3339 | Temporal interchange | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| RFC 8785 | Canonical JSON for export digests | [RFC 8785](https://www.rfc-editor.org/info/rfc8785/) |
| RFC 9457 | Informative: problem details where used | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |
| RFC 9562 | Issued identifiers | [RFC 9562](https://www.rfc-editor.org/info/rfc9562/) |
| WCAG 2.2 | Screens at level AA | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |
| OWASP ASVS 5.0.0 | Security assurance | [OWASP ASVS 5.0.0](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf) |
| ISO/IEC 25010:2023 | Informative: quality model | [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html) |
| NIST SP 800-137 | Informative: continuous monitoring | [NIST SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) |
| NIST SP 800-92 | Informative: log and monitoring operations | [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) |
