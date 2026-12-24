# Observability contract

> **In short:** everything needed to install, call, extend, substitute and verify `@nuxt-layers/observability`. Observability collects qualified technical metrics, traces and source health, evaluates service-level objectives (SLOs) and alert rules, and shows what it cannot see. It never records business outcomes or repairs anything.

| Status | Value |
|---|---|
| Contract version | 1.0.0-target (compatibility version 1) |
| Kind | Target contract: the interface to build |
| Implementation | Not implemented |
| Release | Not released |
| Verification | Not verified |

"Must" states a requirement on the implementation or a host. The approved design is *Observability conceptual design*; it and the shared rules are entries in [RESOURCES.md](RESOURCES.md). This contract is the public surface; anything not listed is private.

**Contents:** [Install](#install) · [Settings](#settings) · [Host passes](#host-passes) · [Client and server functions](#client-and-server-functions) · [Permissions](#permissions) · [Screens](#screens) · [Headless surface](#headless-surface) · [You will hit this](#you-will-hit-this) · [Behaviour](#behaviour) · [Errors](#errors) · [Events, evidence and diagnostics](#events-evidence-and-diagnostics) · [Security and ownership](#security-and-ownership) · [Relationships](#relationships-with-other-artefacts) · [Compatibility](#compatibility-and-versioning) · [Substitutes](#test-substitutes) · [Acceptance](#acceptance) · [Scheduler signals](#scheduler-native-signals) · [Privacy binding](#privacy-monitoring-signal-binding-target-additive)

## Install

| Item | Value |
|---|---|
| Package | `@nuxt-layers/observability` |
| Runtime | Node.js as declared in `toolchain.json`; authoritative code is server only |
| Persistence | PostgreSQL 18, private schema `observability`; none in diagnostic mode |
| Error, event, setting and message namespace | `observability` |

The dependency follows the accepted default branch; the host lockfile records the commit. No install scripts.

| Export | Runtime | Offers |
|---|---|---|
| `@nuxt-layers/observability` | Nuxt | Optional layer: HTTP mount and presentation |
| `@nuxt-layers/observability/contracts` | Any | Types, `limits`, `observabilityPermissions`, `observabilitySettings`, `observabilityAuditDefinitions`, `observabilityErrorCatalogue`, event and diagnostic codes |
| `@nuxt-layers/observability/server` | Server | `composeObservability`, `migrateObservability`, `createObservabilityHttpHandler` |
| `@nuxt-layers/observability/testing` | Test only | Port substitutes |
| `@nuxt-layers/observability/tailwind.css` | Nuxt | Tailwind source registration |
| `@nuxt-layers/observability/i18n/en-GB.json` | Any | Message catalogue |
| `@nuxt-layers/observability/help/*` | Any | Native help resources |

The root and server entries do not need Nuxt. Only the layer depends on Nuxt, Vue, the shared UI and Theme Manager, all optional peers.

```ts
import { composeObservability, migrateObservability } from '@nuxt-layers/observability/server'

await migrateObservability({ pool: migrationPool, runtimeRole: 'observability_runtime' }) // deployment step

export const observability = await composeObservability({
  mode: 'operational', installationId,
  database: { pool: runtimePool },
  clock, timeAssurance, resolveCaller, resolveProducer, resolveRequester, decide,
  digest: { policy, authority },
  settings, evidence, governance, // required in operational mode
})
```

A host's Observability composition, including adapters, must fit within 50 lines.

## Settings

Observability declares these keys for Configuration (prefix `observability.`). Every key has platform scope; those marked **T** may also be set per tenant, only to a stricter value than the platform's (a lower limit or retention; higher coverage or samples). No group, account or resource override.

| Key | Default | Bounds | Meaning |
|---|---|---|---|
| `max-sources` T | 100 | 1–1,000 | Registered active sources |
| `max-series` T | 10,000 | 1–100,000 | Active series; at most 1,000 per source |
| `max-ingest-per-second` T | 1,000 | 1–10,000 | Admitted items; at most 100 per source |
| `max-batch-items` / `max-batch-bytes` | 100 / 262,144 | 1–1,000 / 1,024–1,048,576 | Per batch |
| `max-labels` / `max-label-bytes` | 8 / 96 | 0–16 / 1–128 | Per observation / per value |
| `max-span-attributes` / `max-span-bytes` | 16 / 8,192 | 0–32 / 256–32,768 | Per span |
| `max-trace-spans` | 1,000 | 1–5,000 | Spans returned per trace; excess reported as truncated |
| `max-buffered-items` / `max-store-bytes` | 10,000 / 10 GiB | 100–100,000 / 256 MiB–100 GiB | Buffer and storage ceilings; diagnostic memory at most 64 MiB |
| `max-concurrent-queries` / `max-concurrent-jobs` | 10 / 2 | 1–50 / 1–10 | Per installation |
| `max-query-seconds` / `max-query-groups` | 5 / 100 | 1–30 / 1–1,000 | Query budget |
| `max-rules` / `max-objectives` | 100 / 100 | 1–1,000 | Per installation |
| `evaluation-seconds` / `heartbeat-seconds` | 60 / 60 | 10–300 | Minimum rule cadence / default heartbeat |
| `correction-seconds` / `max-clock-skew-seconds` | 300 / 30 | 0–3,600 / 1–300 | Late data horizon / producer skew |
| `minimum-coverage` / `minimum-samples` T | 0.95 / 1 | 0–1 / 1–10,000 | Floor for qualified results |
| `trace-sample-probability` T | 0.1 | 0–1 | Deterministic by trace ID; SLO counts are never sampled |
| `raw-metric-days` / `span-days` T | 7 / 3 | 1–30 / 1–14 | Retention |
| `aggregate-days` / `alert-days` T | 90 / 90 | 1–365 | Retention; also control history |
| `receipt-days` | 7 | 1–30 | Receipt and relayed event retention |
| `export-hours` T | 24 | 1–72 | Export handle lifetime |
| `max-silence-hours` / `max-maintenance-hours` T | 24 / 24 | 1–168 | Longest silence and window |
| `max-export-rows` / `max-import-bytes` T | 100,000 / 10 MiB | 1–1,000,000 / 1 KiB–100 MiB | Data operation limits |
| `query-cache-seconds` | 15 | 0–60 | 0 disables |
| `notification-enabled`, `event-relay-enabled`, `external-export-enabled` T | false | boolean | Need the matching port |
| `provider-reference` | none | approved binding ID | Required for external export; never an endpoint or secret |

`observability.mode` (`operational` by default, or `diagnostic`) is deployment only: it is the `mode` composition option and is never switched implicitly.

Precedence: tenant value, then platform value, then declared default. The effective value is the stricter of tenant and platform. In operational mode a missing, partial or expired Configuration answer refuses affected operations; the last qualified snapshot is used only within its validity. In diagnostic mode, `diagnostic.settings` fixes values at composition within the same bounds. Changes apply at an evaluation window boundary, and results record the settings revision they used.

## Host passes

```ts
type Id = string          // 1–128 ASCII; Observability-issued IDs are UUIDv7
type Token = string       // ^[a-z][a-z0-9-]{0,63}$
type Instant = string     // canonical UTC RFC 3339, as Clock
type PermissionName = `observability.${string}`   // the names under Permissions
type EventType = `observability.${string}`        // the types under Events

type Caller = {
  tenantId: Id | null; subjectId: Id | null; actor: 'person' | 'service'
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean
    authenticatedAt: Instant; phishingResistantAt: Instant | null }
  context?: unknown   // opaque host value, passed unchanged to ports; never stored, logged or returned
}
type Scope = { installationId: Id } & (
  | { kind: 'installation' }
  | { kind: 'tenant'; tenantId: Id; groupId?: Id; resource?: ResourceRef })
type ResourceRef = { owner: Id; type: Id; id: Id }
type PermissionResource = { type: string; id: Id; scope: Scope; owningGroupId?: Id
  attributes: Readonly<Record<string, string | number | boolean>> }

type TimeAssurance = { state: 'trusted' | 'degraded' | 'untrusted'; observedAt: Instant
  uncertaintyMs: number; source: string }

interface CompositionOptions {
  mode: 'operational' | 'diagnostic'
  installationId: Id
  database?: { pool: Pool }                              // pg-compatible; required when operational
  clock: { now(): Instant; monotonic?(): number }        // Clock
  timeAssurance(): Promise<TimeAssurance>
  resolveCaller(event: unknown): Promise<Caller | null>  // HTTP requests
  resolveProducer(sourceId: Token): Promise<Caller | null> // recorders
  resolveRequester?(requester: { subjectId: Id; tenantId: Id | null; actor: Caller['actor'] }):
    Promise<Caller | null>   // current authority for deferred work; required when operational
  decide(caller: Caller, action: PermissionName, resource: PermissionResource):
    Promise<{ allowed: boolean; reason: string }>        // Authorisation; throws and unknowns deny
  digest: { policy: Policy; authority: Authority }       // Cryptographic types; profile sha256-v1
  settings?: SettingsPort                                // required when operational
  evidence?: EvidencePort                                // required when operational
  governance?: GovernancePort                            // required where an operation needs it
  diagnostic?: { settings?: Partial<Settings> }
  definitions?: Definitions                              // trusted, idempotent
  diagnostics?: { record(fact: DiagnosticFact): void }   // Logging; never blocks or throws
  events?: { handoff(event: ObservabilityEvent): Promise<'accepted' | 'refused' | 'unknown'> }
  notices?: NoticePort
  cache?: CachePort                                      // Caching handle for observability.queries
  providers?: Readonly<Record<Id, TelemetryProvider>>    // keyed by provider-reference
  recorder?: { flushSeconds?: number }                   // default 10, 1–60
  presentation?: boolean                                 // default false
  allowedOrigins?: readonly string[]                     // HTTP state changes
}
```

```ts
type Definitions = { scope: Scope; sources: SourceDefinition[]; instruments: InstrumentDefinition[]
  objectives?: ObjectiveDefinition[]; rules?: RuleDefinition[] }[]
type SettingsContext = { kind: 'platform' } | { kind: 'tenant'; tenantId: Id }
interface SettingsPort {
  resolve(context: SettingsContext, keys: readonly string[]):
    Promise<ScopeEffectiveAnswer>   // Configuration's answer; all keys from one revision
  read(caller: Caller, context: SettingsContext):
    Promise<{ digests: Readonly<Record<string, string>> }>   // the values a change is based on
  requestChange(caller: Caller, change: { context: SettingsContext; set: Readonly<Record<string, unknown>>
    expected: Readonly<Record<string, string | null>>; reasonCode: Token; requestId: Id }):
    Promise<{ status: 'effective' | 'pending' | 'refused' | 'conflicted' | 'unknown'; changeRef?: Id; code?: string }>
}
interface EvidencePort {
  submit(input: { actor: Caller | 'system'; scope: Scope; assertion: AuditAssertion }):
    Promise<{ status: 'accepted' | 'pending' | 'rejected' | 'uncertain' | 'unavailable'; evidenceId?: Id }>
}                                   // AuditAssertion as published by Audit
interface GovernancePort {
  constraints(input: GovernedAction): Promise<{ status: 'permitted' | 'refused' | 'unknown'
    holdActive: boolean; revision: string; validUntil: Instant }>   // Privacy and Legal Compliance
  procedure(input: GovernedAction): Promise<
    | { required: false; policyRevision: string }
    | { required: true; status: 'completed'; ref: Id; policyRevision: string; validUntil: Instant }
    | { required: true; status: 'incomplete' } | { required: 'unknown' }>
}
type GovernedAction = { caller: Caller | 'system'; scope: Scope; action: PermissionName
  purpose: Token; selection?: Selection }
interface NoticePort {
  submit(notice: { intentId: string; scope: Scope; episodeId: Id; severity: Severity
    messageKey: string; parameters: Readonly<Record<string, string | number>> }):
    Promise<{ status: 'handed-off' | 'refused' | 'unconfirmed'; reference?: Id }>
  status(reference: Id): Promise<{ status: 'pending' | 'delivered' | 'failed' | 'unknown' }>
}
type CachePort = Pick<CacheHandle<string>, 'lookup' | 'store' | 'invalidate'>   // Caching's types
interface TelemetryProvider {
  export(batch: ProviderBatch, signal: AbortSignal):
    Promise<{ accepted: number; rejected: number; outcome: 'committed' | 'refused' | 'unknown' }>
  withdraw(): Promise<'withdrawn' | 'unknown'>   // no further export
}
type ProviderBatch = { batchId: Id; scope: Scope; schemaVersion: 1
  observations: readonly Observation[]; spans: readonly Span[] }
```

**Host and consumer obligations.** The host binds real providers, registers the permissions, settings and audit definitions with their owners, grants producers and operators their permissions, schedules `tasks()` (or calls `executeDueWork`), calls `shutdown()`, protects ingress and runs migrations with a separate role. Producers declare their sources and instruments, send only declared labels, keep observation IDs stable across retries and never treat monitoring as evidence or a business record. Consumers read the certainty, coverage and limitations of a result before relying on its value.

Ports are server-only. Scope, actor and assurance come only from trusted server context; a request or payload never establishes its own authority. A missing required port refuses composition; a failing one refuses the affected operation. Nothing falls back to memory, files or a permissive default.

## Client and server functions

`composeObservability` returns:

```ts
interface Observability {
  submitTelemetry(call: Call<TelemetryBatch>): Promise<Result<BatchReceipt>>
  submitSourceHealth(call: Call<SourceHealthInput>): Promise<Result<Receipt>>
  getReceipt(call: Call<{ receiptId: Id }>): Promise<Result<Receipt>>

  listSources(call: Call<ListQuery & { kind?: SourceKind; lifecycle?: Lifecycle; environment?: Token }>): Promise<Result<Page<SourceSummary>>>
  getSource(call: Call<{ sourceId: Token }>): Promise<Result<SourceDetail>>
  listInstruments(call: Call<ListQuery & { sourceId?: Token }>): Promise<Result<Page<Instrument>>>
  saveSource(call: Call<Save<SourceDefinition>>): Promise<Result<Source>>
  saveInstrument(call: Call<Save<InstrumentDefinition>>): Promise<Result<Instrument>>
  retireDefinition(call: Call<Command & { kind: 'source' | 'instrument'; id: Token; reason: Token }>): Promise<Result<RetiredDefinition>>

  getOverview(call: Call<{ range?: Range }>): Promise<Result<Overview>>
  queryMetrics(call: Call<MetricQuery>): Promise<Result<Page<WindowResult>>>
  listTraces(call: Call<TraceQuery>): Promise<Result<Page<TraceSummary>>>
  getTrace(call: Call<{ traceId: string }>): Promise<Result<Trace>>
  listObjectives(call: Call<ListQuery & { sourceId?: Token }>): Promise<Result<Page<ObjectiveSummary>>>
  saveObjective(call: Call<Save<ObjectiveDefinition>>): Promise<Result<Objective>>
  queryObjective(call: Call<{ objectiveId: Token; range?: Range; cursor?: string; limit?: number }>): Promise<Result<Page<ObjectiveResult>>>

  listRules(call: Call<ListQuery & { sourceId?: Token; state?: Rule['state'] }>): Promise<Result<Page<Rule>>>
  validateRule(call: Call<{ rule: RuleDefinition }>): Promise<Result<{ valid: boolean; issues: readonly { field: string; code: string }[] }>>
  saveRule(call: Call<Save<RuleDefinition>>): Promise<Result<Rule>>
  listAlerts(call: Call<ListQuery & { condition?: Condition; severity?: Severity; acknowledged?: boolean; range?: Range }>): Promise<Result<Page<Alert>>>
  getAlert(call: Call<{ episodeId: Id }>): Promise<Result<AlertDetail>>
  acknowledgeAlert(call: Call<Command & { episodeId: Id; reason: Token; note?: string }>): Promise<Result<Alert>>
  silenceAlert(call: Call<Command & { episodeId: Id; reason: Token; until: Instant }>): Promise<Result<Alert>>
  unsilenceAlert(call: Call<Command & { episodeId: Id; reason: Token }>): Promise<Result<Alert>>
  listMaintenance(call: Call<ListQuery & { range?: Range }>): Promise<Result<Page<Maintenance>>>
  saveMaintenance(call: Call<Save<MaintenanceDefinition>>): Promise<Result<Maintenance>>

  getPipeline(call: Call<{ stage?: Stage }>): Promise<Result<PipelineStatus>>
  getSettings(call: Call<{}>): Promise<Result<SettingsView>>
  changeSettings(call: Call<Idempotent & { set: Partial<Settings>; expected: Record<string, string | null>; reason: Token }>): Promise<Result<SettingsChange>>

  getDataOperations(call: Call<ListQuery & { kind?: OperationKind; state?: OperationState; range?: Range }>): Promise<Result<Page<DataOperation>>>
  getDataOperation(call: Call<{ operationId: Id }>): Promise<Result<DataOperation>>
  requestExport(call: Call<Idempotent & { selection: Selection; format: 'csv' | 'json'; purpose: Token }>): Promise<Result<DataOperation>>
  downloadExport(call: Call<{ operationId: Id }>): Promise<Result<ExportContent>>
  requestImport(call: Call<Idempotent & { content: Uint8Array; purpose: Token }>): Promise<Result<DataOperation>>
  requestErasure(call: Call<Idempotent & { selection: Selection; authorityRef: Id; purpose: Token }>): Promise<Result<DataOperation>>
  setHold(call: Call<Idempotent & { selection: Selection; authorityRef: Id; reason: Token; until?: Instant }>): Promise<Result<Hold>>
  releaseHold(call: Call<Command & { holdId: Id; authorityRef: Id; reason: Token }>): Promise<Result<Hold>>
  requestMigration(call: Call<Idempotent & { sourceRef: Id; targetRef: Id; selection: Selection; purpose: Token }>): Promise<Result<DataOperation>>
  withdrawProvider(call: Call<Idempotent & { expectedRevision: string; providerRef: Id; reason: Token }>): Promise<Result<DataOperation>>
  requestReplay(call: Call<Idempotent & { replay: { kind: 'evaluation'; selection: Selection } | { kind: 'events'; eventIds: readonly Id[] } }>): Promise<Result<DataOperation>>
  cancelOperation(call: Call<Command & { operationId: Id; reason: Token }>): Promise<Result<DataOperation>>
  reconcileOperation(call: Call<Command & { operationId: Id }>): Promise<Result<DataOperation>>

  executeDueWork(call: Call<{ task: TaskName; deadline: Instant }>): Promise<Result<WorkSummary>>
  relayCommittedEvents(call: Call<{ limit?: number }>): Promise<Result<readonly { eventId: Id; custody: 'accepted' | 'pending' | 'unknown' }[]>>

  recorder(sourceId: Token): Recorder
  privacy: PrivacyBinding.PrivacySignalsPort   // see Privacy monitoring signal binding
  tasks(): readonly { name: TaskName; every: number; run(): Promise<Result<WorkSummary>> }[]
  outbox: { verify(eventId: Id): Promise<ObservabilityEvent | null>; checkpoint(eventId: Id, custodyRef: Id): Promise<void> }
  readiness(): Promise<Readiness>
  shutdown(): Promise<void>
}
```

### Calls and results

```ts
type Call<I> = { caller: Caller; scope: ScopeSelector; correlationId?: Id; signal?: AbortSignal
  confirmed?: true; input: I }
type ScopeSelector = { kind: 'installation' } | { kind: 'tenant'; groupId?: Id; resource?: ResourceRef }
type Idempotent = { requestId: Id }                    // idempotency key
type Command = Idempotent & { expectedRevision: number }
type Save<D> = Idempotent & { expectedRevision: number | null; definition: D } // null creates
type Range = { from: Instant; to: Instant }            // half-open [from, to)
type ListQuery = { cursor?: string; limit?: number }   // default 50, maximum 100

type Result<T> =
  | { ok: true; certainty: 'confirmed' | 'unconfirmed'; value: T }
  | { ok: false; error: ObservabilityError }
type Page<T> = { items: readonly T[]; nextCursor?: string; cutoff: Instant
  completeness: 'complete' | 'partial' | 'unknown'; limitations: readonly Limitation[]
  provenance: { settingsRevision: string; policyRevision?: string } }
type Limitation = 'sampled' | 'withheld' | 'stale' | 'missing' | 'late' | 'truncated'
  | 'expired' | 'time-degraded' | 'no-instrumentation' | 'incomplete' | 'unknown'
```

Operations never throw for a refusal or provider failure. The tenant of a tenant-scoped call is `caller.tenantId`; a caller cannot name another. A call with a `null` tenant may use installation scope only. An empty page never proves that no undisclosed data exists.

### Definitions and telemetry

```ts
type SourceKind = 'application' | 'service' | 'worker' | 'infrastructure' | 'adapter'
type Lifecycle = 'active' | 'suspended' | 'retired'
type Health = 'healthy' | 'degraded' | 'unavailable' | 'unknown' | 'stale'
type Severity = 'info' | 'warning' | 'critical'

type SourceDefinition = {
  id: Token; producer: { subjectId: Id }; serviceName: Token; environment: Token; kind: SourceKind
  schemaVersions: readonly [1]; heartbeatSeconds: number; lifecycle: Lifecycle
  resources?: readonly ResourceRef[]; deploymentVersion?: string; ownerRef?: ResourceRef; providerRef?: Id
}
type Source = SourceDefinition & { scope: Scope; revision: number; activeFrom: Instant }

type LabelRule = { values: readonly string[] } | { maxDistinct: number; maxBytes: number }
type InstrumentDefinition = {
  id: Token; sourceId: Token; name: string       // ^[a-zA-Z][a-zA-Z0-9_.:-]{0,95}$
  unit: string; descriptionKey: string           // UCUM; message key
  labels: Readonly<Record<string, LabelRule>>    // names ^[a-zA-Z][a-zA-Z0-9_.-]{0,47}$
  cadenceSeconds: number; sensitivity: 'public' | 'internal' | 'confidential' | 'restricted'
  maxSeries: number; lifecycle: Lifecycle
} & (
  | { kind: 'counter'; temporality: 'delta' | 'cumulative' }
  | { kind: 'gauge'; aggregation: 'min' | 'max' | 'mean' | 'sum' | 'latest' }
  | { kind: 'histogram'; temporality: 'delta' | 'cumulative'; boundaries: readonly number[] }  // strictly increasing
  | { kind: 'span'; operations: readonly { name: string; spanKind: SpanKind }[]; attributes: Readonly<Record<string, LabelRule>> })
type Instrument = InstrumentDefinition & { scope: Scope; version: number; revision: number; activeFrom: Instant; activeUntil?: Instant }

type TelemetryBatch = { requestId?: Id; sourceId: Token; schemaVersion: 1; observations?: readonly Observation[]; spans?: readonly Span[] }
type Observation = {
  observationId: Id; instrumentId: Token; instrumentVersion: number; observedAt: Instant
  labels?: Readonly<Record<string, string>>; sequence?: { epoch: Id; position: number }  // required if cumulative
  trace?: { traceId: string; spanId?: string }; sampling?: { probability: number }
} & ({ value: number } | { histogram: { bucketCounts: readonly number[]; count: number; sum: number } })
type SpanKind = 'internal' | 'server' | 'client' | 'producer' | 'consumer'
type Span = {
  observationId: Id; instrumentId: Token; instrumentVersion: number
  traceId: string; spanId: string; parentSpanId?: string  // 32, 16, 16 lower-case hex; never all zero
  links?: readonly { traceId: string; spanId: string }[]
  name: string; spanKind: SpanKind; startedAt: Instant
  durationMs: number; status: 'unset' | 'ok' | 'error'; errorCode?: string
  attributes?: Readonly<Record<string, string>>; sampling?: { probability: number }
}
type SourceHealthInput = { requestId?: Id; sourceId: Token; observationId: Id; observedAt: Instant
  readiness: 'ready' | 'not-ready' | 'unknown'; availability: 'available' | 'degraded' | 'unavailable' | 'unknown'
  indicators?: Partial<Record<'backlog' | 'drops' | 'capacityRatio' | 'delayMs' | 'failures', number>>
  coverage?: number; evidenceRef?: ResourceRef }

type Stored = 'durable' | 'memory' | 'not-stored'
type BatchReceipt = { receiptId: Id; counts: Record<ItemOutcome, number>
  items: readonly { observationId: Id; outcome: ItemOutcome; stage: Stored; code?: ErrorCode }[] }
type ItemOutcome = 'accepted' | 'duplicate' | 'sampled' | 'rejected' | 'limited' | 'unknown'
type Receipt = { receiptId: Id; state: 'committed' | 'pending' | 'unconfirmed'; recordedAt: Instant; batch?: BatchReceipt }
```

The receipt ID of a submission is its `requestId`, or an issued ID when none is supplied; supply one to reconcile a lost acknowledgement. Reusing it with other content is `identity-conflict`. Retry with the same `requestId` and observation IDs. `getReceipt` returns only the caller's own receipts.

### Recorder

For producers inside the same process that publish synchronous measurement ports.

```ts
interface Recorder {
  record(name: string, value: number, labels?: Readonly<Record<string, string>>): RecorderStatus
  span(input: Omit<Span, 'observationId' | 'instrumentId' | 'instrumentVersion'>): RecorderStatus
  flush(): Promise<Result<BatchReceipt | null>>
}
type RecorderStatus = 'queued' | 'dropped' | 'disabled'
```

`span` uses the active span instrument that declares the operation name. `record` resolves the active instrument of that name for the source: a counter adds a non-negative integer (delta temporality), a gauge sets, a delta histogram observes one value. Timestamps come from the clock at the call. The recorder never blocks, throws or claims acceptance. It submits with the producer identity from `resolveProducer` and the same permission, validation, quotas and sampling as `submitTelemetry`. The buffer is bounded by `max-buffered-items`; overflow and refusal are counted and shown as coverage limitations. Buffered items are lost on abrupt termination, so never use it for mandatory evidence.

A Reporting `SignalPort` accepts a recorder directly. Other producers need a one-line mapping in the host:

```ts
const audit = { record: (m) => recorder.record(m.name, m.value, m.labels) }                     // Audit measurements
const queue = { measure: (m) => recorder.record(m.name, m.value, { partition: m.partition }) } // Message Queue
const cache = { metrics: (batch) => batch.forEach((m) => recorder.record(m.name, m.value, m.labels)) } // Caching
```

### Queries and results

```ts
type MetricQuery = { instrumentId: Token; range?: Range; aggregation: Aggregation; quantile?: number
  bucketSeconds?: number; filter?: Record<string, readonly string[]>; groupBy?: readonly string[]
  cursor?: string; limit?: number }
type Aggregation = 'count' | 'sum' | 'min' | 'max' | 'mean' | 'rate' | 'ratio' | 'quantile' | 'latest' | 'bucket'
type WindowResult = {
  sourceId: Token; instrumentId: Token; instrumentVersion: number; window: Range
  group: Record<string, string>; aggregation: Aggregation; value: number | null; unit: string
  numerator?: number; denominator?: number; buckets?: readonly { le: number | null; count: number }[]
  contributing: number; expected: number | null; sampled: boolean
  coverage: number | null; missing: number | null; late: number; rejected: number
  timeQuality: 'qualified' | 'degraded' | 'unknown'
  revision: number; evaluatedAt: Instant; watermark: Instant }
type TraceQuery = { sourceId?: Token; operation?: string; status?: Span['status']; minDurationMs?: number
  traceId?: string; range?: Range; cursor?: string; limit?: number }
type TraceSummary = { traceId: string; startedAt: Instant; durationMs: number | null; spans: number
  status: Span['status']; sourceIds: readonly Token[]; limitations: readonly Limitation[] }
type Trace = TraceSummary & { items: readonly (Span & { sourceId: Token; marks: readonly ('missing-parent' | 'conflict' | 'cycle' | 'time-skew')[] })[] }

type ObjectiveDefinition = {
  id: Token; sourceId: Token
  sli: { kind: 'ratio'; good: Token; eligible: Token }             // counter instruments
     | { kind: 'threshold'; histogram: Token; boundary: number }   // a declared boundary
  target: number                  // (0, 1]
  windowSeconds: number; minimumCoverage: number; minimumSamples: number; lifecycle: 'active' | 'retired'
}
type Objective = ObjectiveDefinition & { scope: Scope; revision: number; effectiveFrom: Instant }
type ObjectiveSummary = Objective & { latest: ObjectiveResult | null }
type ObjectiveResult = { objectiveId: Token; revision: number; window: Range
  eligible: number | null; good: number | null; ratio: number | null; target: number
  allowedBad: number | null; consumedBad: number | null; remaining: number | null
  burnRate: number | null; breached: boolean | null
  coverage: number | null; qualification: 'qualified' | 'unqualified'; limitations: readonly Limitation[]; evaluatedAt: Instant }

type RuleDefinition = {
  id: Token; sourceIds: readonly Token[]   // 1–20
  subject: { kind: 'health' } | { kind: 'coverage' }
         | { kind: 'measurement'; instrumentId: Token; aggregation: Aggregation; quantile?: number }
         | { kind: 'objective'; objectiveId: Token; value: 'ratio' | 'remaining' | 'burnRate' }
  comparator: 'gt' | 'gte' | 'lt' | 'lte' | 'eq' | 'neq'; threshold: number | Health
  windowSeconds: number; cadenceSeconds: number; forSeconds: number
  recovery: { comparator: RuleDefinition['comparator']; threshold: number | Health; forSeconds: number }
  minimumCoverage: number; minimumSamples: number; missingData: 'preserve' | 'reset-pending'
  groupBy?: readonly string[]; severity: Severity; routingIntent?: Token; state: 'active' | 'disabled' | 'retired'
}
type Rule = RuleDefinition & { scope: Scope; revision: number; effectiveFrom: Instant }
// health thresholds allow only eq and neq

type Condition = 'normal' | 'pending' | 'firing' | 'resolved' | 'unknown' | 'stale'
type Delivery = 'not-requested' | 'pending' | 'handed-off' | 'refused' | 'unconfirmed' | 'delivered' | 'failed'
type Alert = { episodeId: Id; scope: Scope; ruleId: Token; ruleRevision: number; group: Record<string, string>
  condition: Condition; lastKnownCondition: Condition; severity: Severity
  startedAt: Instant; changedAt: Instant; sequence: number; revision: number; certainty: 'confirmed' | 'unconfirmed'
  acknowledgement?: { by: Id; at: Instant; reason: Token; note?: string }   // note ≤ 280 characters
  silence?: { by: Id; from: Instant; until: Instant; reason: Token }
  delivery: { state: Delivery; reference?: Id } }
type AlertDetail = Alert & { transitions: readonly { sequence: number; from: Condition; to: Condition; at: Instant; window?: Range; reason: Token }[] }
type MaintenanceDefinition = { id: Token; sourceIds: readonly Token[]; ruleIds?: readonly Token[]
  from: Instant; to: Instant; reason: Token; cancelled?: boolean }
type Maintenance = MaintenanceDefinition & { scope: Scope; revision: number; by: Id; state: 'scheduled' | 'active' | 'expired' | 'cancelled' }

type SourceSummary = Source & { health: Health; lastObservedAt?: Instant; coverage: number | null }
type SourceDetail = SourceSummary & { instruments: readonly Instrument[]; limitations: readonly Limitation[] }
type RetiredDefinition = { kind: 'source' | 'instrument'; id: Token; revision: number; affectedRules: readonly Token[]; affectedObjectives: readonly Token[] }
type Overview = { mode: 'operational' | 'diagnostic'; range: Range; health: Health; sources: readonly SourceSummary[]
  objectives: readonly ObjectiveResult[]; activeAlerts?: readonly Alert[]; pipeline?: PipelineStatus
  limitations: readonly Limitation[] }  // alerts and pipeline only with their own read permission, else 'withheld'
type Stage = 'intake' | 'storage' | 'aggregation' | 'evaluation' | 'outbox' | 'delivery' | 'export' | 'retention'
type PipelineStatus = { mode: 'operational' | 'diagnostic'; observedAt: Instant; stages: readonly {
  stage: Stage; health: Health; accepted: number | null; duplicate: number | null; rejected: number | null
  sampled: number | null; dropped: number | null; backlog: number | null; oldestAgeSeconds: number | null
  lagSeconds: number | null; usage?: { used: number; limit: number; unit: string }
  lastSuccessAt?: Instant; lastFailureAt?: Instant; providerRef?: Id }[] }
type SettingsView = { mode: 'operational' | 'diagnostic'; revision: string
  values: readonly { key: keyof Settings; value: unknown; source: 'default' | 'platform' | 'tenant' | 'composition' }[]
  digests: Record<string, string> }  // send as `expected`; a key with no digest is sent as null
type SettingsChange = { status: 'effective' | 'pending' | 'refused' | 'unknown'; changeRef?: Id }
type Settings = Record<string, number | boolean | string> // keys and types as in Settings

type OperationKind = 'export' | 'import' | 'erase' | 'hold' | 'release' | 'migration' | 'replay' | 'retirement' | 'withdrawal'
type OperationState = 'accepted' | 'running' | 'completed' | 'partially-completed' | 'failed' | 'cancelled' | 'blocked' | 'unconfirmed'
type Selection = { sourceIds?: readonly Token[]; instrumentIds?: readonly Token[]; range: Range
  records: readonly ('definitions' | 'observations' | 'windows' | 'spans' | 'alerts' | 'receipts' | 'operations')[] }
type DataOperation = { operationId: Id; scope: Scope; kind: OperationKind; state: OperationState; revision: number
  selection?: Selection; requestedBy: Id | 'system'; createdAt: Instant; changedAt: Instant; deadline: Instant
  counts: Partial<Record<'selected' | 'processed' | 'accepted' | 'rejected' | 'duplicate' | 'unconfirmed' | 'held', number>>
  residualCopies: readonly ('held' | 'backup' | 'provider' | 'unknown')[]; code?: ErrorCode; exportExpiresAt?: Instant }
type Hold = { holdId: Id; scope: Scope; selection: Selection; reason: Token; authorityRef: Id
  from: Instant; until?: Instant; revision: number; releasedAt?: Instant }
type ExportContent = { mediaType: 'text/csv' | 'application/json'; content: ReadableStream<Uint8Array>; digest: string }

type TaskName = 'evaluate' | 'retention' | 'relay' | 'delivery' | 'recovery' | 'readiness' | 'jobs'
type WorkSummary = { claimed: number; completed: number; blocked: number; checkpoint?: Instant }
type Readiness = { state: 'initialising' | 'ready' | 'degraded' | 'unavailable' | 'stopping'
  mode: 'operational' | 'diagnostic'; observedAt: Instant
  checks: readonly { name: string; state: 'ok' | 'degraded' | 'failed' | 'unknown'; code?: ErrorCode }[] }
```

`ErrorCode`, `ObservabilityError`, `ObservabilityEvent` and `DiagnosticFact` are defined in the sections below. `Policy` and `Authority` are Cryptographic's; `AuditAssertion` is Audit's; `ScopeEffectiveAnswer` is Configuration's; `Pool` is `pg`'s.

## Permissions

`observabilityPermissions` exports these in Authorisation's `PermissionDefinition` shape, owner `observability`. None is public or guest eligible; none grants another.

| Permission (`observability.`) | Risk | Operations | Assurance |
|---|---|---|---|
| `signal:submit` | medium | submitTelemetry, submitSourceHealth, recorder | registered service |
| `receipt:read` | medium | getReceipt (own only) | registered service |
| `monitoring:read` | high | sources, instruments, overview, metrics, objectives | AAL2 |
| `trace:read` | high | listTraces, getTrace | AAL2 |
| `alert:read` | high | listAlerts, getAlert | AAL2 |
| `rule:read` | high | listRules, listMaintenance | AAL2 |
| `pipeline:read` | high | getPipeline | AAL2 |
| `settings:read` | high | getSettings | AAL2 |
| `operation:read` | high | data operation queries | AAL2 |
| `alert:acknowledge` | high | acknowledgeAlert | AAL2 |
| `alert:silence` | critical | silenceAlert, unsilenceAlert | step-up |
| `definition:manage` | critical | saveSource, saveInstrument, saveObjective, retireDefinition | step-up |
| `rule:manage` | critical | validateRule, saveRule, saveMaintenance | step-up |
| `settings:manage` | critical | changeSettings | step-up |
| `data:export` | critical | requestExport, downloadExport | step-up |
| `data:import` | critical | requestImport | step-up |
| `data:erase` | critical | requestErasure | step-up |
| `data:preserve` | critical | setHold, releaseHold | step-up |
| `provider:manage` | critical | requestMigration, withdrawProvider | step-up |
| `operation:recover` | high | requestReplay, cancelOperation, reconcileOperation (plus the operation's own permission) | step-up |
| `worker:execute` | high | executeDueWork | service only |
| `worker:relay` | high | relayCommittedEvents, outbox | service only |

*Step-up* means phishing-resistant AAL2 within five minutes (or stricter policy), explicit confirmation and any verified procedure governance requires. Confirmation is `confirmed: true` on the call (HTTP header `Observability-Confirm: true`); every critical operation except `validateRule` and `downloadExport` refuses without it as `invalid-input` with `field: 'confirmed'`. Observability checks assurance itself as well as calling `decide`, on every operation, before each deferred effect and before disclosing a result. Resource types passed to `decide` are the permission's resource part; `attributes.targetKind` names the object and is the one declared fact. A `decide` reason of `step-up` is reported as `insufficient-assurance`. A service never holds human critical authority or approves its own change. Installation scope is not a tenant wildcard, and installation operators get no tenant telemetry from it.

## Screens

Optional; enabled with `presentation: true` in the layer. Without it every operation and resource remains available.

| Route | Component | Shows and does |
|---|---|---|
| `/observability` | `ObservabilityOverview` | Health, objectives and budget, critical alerts, blind spots, range, refresh |
| `/observability/services`, `/:id` | `ObservabilitySources`, `ObservabilitySourceDetail` | Filters, charts with equivalent tables, definitions, objectives, trace links |
| `/observability/traces`, `/:id` | `ObservabilityTraces`, `ObservabilityTraceDetail` | Search, span timeline and table, gap and time markers |
| `/observability/alerts`, `/:id` | `ObservabilityAlerts`, `ObservabilityAlertDetail` | Timeline, acknowledge, silence with expiry, delivery status |
| `/observability/settings/rules` | `ObservabilityRules` | Rules, objectives, maintenance; validate, difference, save |
| `/observability/settings` | `ObservabilitySettings` | Effective values, proposals, pending and applied |
| `/observability/pipeline` | `ObservabilityPipeline` | Stages, drops, backlog, lag, capacity, remediation owner link |
| `/observability/data` | `ObservabilityData` | Export, import, erasure, holds, migration, replay, progress |
| summary card | `ObservabilitySummaryCard` | Health and active critical alerts |

Component props are `scope: ScopeSelector`, `id?: string` for detail views and `range?: Range`. Events: `navigate(route: string)` and `step-up-required(permission: PermissionName)`. Slot `related-links({ sourceId, traceId })` lets the host add separately authorised links, for example to Logging. `useObservability()` exposes the HTTP operations to host components. Module options: `presentation` (default false) and `pages` (override or disable routes). Default navigation is **Capabilities → Observability**.

Every view shows scope, filter, time zone and freshness, and distinguishes loading, empty, not instrumented, sampled or partial, stale, unknown, unavailable, invalid, denied, blocked and unconfirmed states. Cached results are cleared when scope, session or access changes. It uses the shared UI and Theme Manager tokens, text from the message catalogue, WCAG 2.2 AA, keyboard and touch operation and light, dark and mobile layouts. Titles and URLs carry no sensitive identifiers. It never calls anything but the public HTTP operations.

## Headless surface

The service functions above, `recorder`, `tasks`, `readiness` and `outbox` work without Nuxt. `createObservabilityHttpHandler(observability)` returns a web-standard handler for the mount `/api/observability/v1`; the layer mounts it when enabled.

| Method and path | Operation |
|---|---|
| `POST /signals`, `POST /source-health`, `GET /receipts/:id` | submitTelemetry, submitSourceHealth, getReceipt |
| `GET /sources`, `GET /sources/:id`, `PUT /sources/:id` | listSources, getSource, saveSource |
| `GET /instruments`, `PUT /instruments/:id`, `POST /definitions/:id/retire` | listInstruments, saveInstrument, retireDefinition |
| `GET /overview`, `POST /metrics/query` | getOverview, queryMetrics |
| `POST /traces/query`, `GET /traces/:id` | listTraces, getTrace |
| `GET /objectives`, `PUT /objectives/:id`, `GET /objectives/:id/results` | listObjectives, saveObjective, queryObjective |
| `GET /rules`, `POST /rules/validate`, `PUT /rules/:id` | listRules, validateRule, saveRule |
| `GET /alerts`, `GET /alerts/:id` | listAlerts, getAlert |
| `POST /alerts/:id/acknowledge`, `/silence`, `/unsilence` | annotation commands |
| `GET /maintenance`, `PUT /maintenance/:id` | listMaintenance, saveMaintenance |
| `GET /pipeline`, `GET /settings`, `POST /settings/changes` | getPipeline, getSettings, changeSettings |
| `GET /data-operations`, `GET /data-operations/:id` | data operation queries |
| `POST /exports`, `GET /exports/:id/content`, `POST /imports` | requestExport, downloadExport, requestImport |
| `POST /erasures`, `POST /holds`, `POST /holds/:id/release` | requestErasure, setHold, releaseHold |
| `POST /migrations`, `POST /providers/:id/withdraw`, `POST /replays` | requestMigration, withdrawProvider, requestReplay |
| `POST /data-operations/:id/cancel`, `/reconcile` | cancelOperation, reconcileOperation |

Bodies are the operation's `input` as JSON; unknown fields and versions are refused. Query strings carry only bounded filters, range and cursor. Scope is the caller's tenant; installation scope needs `scope=installation`. `groupId` may be given as a selector. Responses are the `Result` envelope with `Cache-Control: private, no-store`. Status: 200, 201 (created), 202 (accepted job); refusals as in [Errors](#errors). Partial intake is 200 with per-item outcomes. State-changing requests with browser credentials require an allowed `Origin`. Workers, composition and provider administration internals have no endpoint.

**Telemetry standards.** Metrics and traces follow stable OpenTelemetry semantics and W3C Trace Context. An OTLP/HTTP or OTLP/gRPC intake adapter is optional and not part of version 1.0.0; when added it maps onto `submitTelemetry` without new authority. OTLP logs are not accepted. No baggage is stored.

**Native export.** `json` is package `observability.monitoring-package`, `schemaVersion: 1`: `{ package, schemaVersion, scope, exportedAt, selection, definitions, records, counts, qualification, provenance, digest }`, digest `sha256-v1` over the RFC 8785 form without `digest`. `csv` has one record kind per file with units, a metadata manifest and spreadsheet-formula-safe cells. No secrets, logs, undeclared labels or cross-tenant content. Import accepts the JSON package only.

**Resources.** Message keys use `observability.screen.*`, `field.*`, `action.*`, `state.*`, `severity.*`, `unit.*`, `validation.*`, `error.*`, `event.*` and `help.*` under the `observability.` prefix, English (United Kingdom) first. Help topics are `observability.` `overview`, `sources`, `instruments`, `objectives`, `traces`, `alerts`, `rules`, `settings`, `pipeline`, `data`, `privacy`, `recovery` and `integration`.

## You will hit this

- **`source-untrusted` on first submit.** Register the source and instruments first, and grant its service principal `signal:submit`. `definitions` at composition seeds them.
- **Unknown, not zero.** No data, a zero denominator or coverage below the minimum gives `null` and `unqualified`, never 0% errors or 100% success.
- **Silence is not resolution.** Acknowledge, silence and maintenance never change an alert's condition. Missing data never resolves a firing alert.
- **`recorder` is best effort.** `queued` is not stored. Watch coverage and drop counts.
- **Diagnostic mode is not a fallback.** It refuses every change, annotation and data operation and forgets everything on restart.
- **Critical actions need governance.** Without `governance` and `evidence` ports they refuse, by design.

## Behaviour

### Validation and definition lifecycle

- Unknown fields, unknown schema versions, non-finite numbers, negative counts and durations, unordered or mismatched histogram buckets, undeclared label names or values, unsafe text and anything over a configured limit are refused without echoing the value.
- `Token` values (reasons, IDs, environments) match the stated pattern. `note` is at most 280 characters of sanitised, non-executable text.
- Sources and instruments move between `active` and `suspended`; `retired` is terminal and its ID is never reused. Only `active` ones accept data. One version is active at an instant; a change of unit, kind, temporality or boundaries creates a new instrument version.
- Objectives are `active` or `retired`; rules are `active`, `disabled` or `retired`. Definitions change only by a new revision; history keeps the revision it used.
- Contexts are installation and tenant, optionally narrowed by group or resource. Observability has no account-scoped data.

### Modes and lifecycle

Lifecycle: `initialising` → `ready` ⇄ `degraded` → `unavailable`; `stopping` from any. Start validates bindings, schema version, settings, time and access ports and recovers checkpoints, jobs, receipts and outbox before `ready`. `shutdown` stops intake, finishes admitted transactions, checkpoints and releases within 30 seconds; unconfirmed work is reconciled at next start. Monitoring unavailability never blocks a producer's own transaction.

**Diagnostic mode** keeps at most one hour, 64 MiB, 10 sources and 1,000 series in memory, needs no database, settings or evidence port and takes sources and instruments from `definitions`. It takes objectives and rules from `definitions` too. It supports submitTelemetry, submitSourceHealth, getReceipt, source, instrument, objective, rule and alert reads, getOverview, queryMetrics, traces, getPipeline, getSettings and rule evaluation in memory. Everything else is `mode-unsupported`. Authentication and `decide` still apply. Every status response and screen labels the mode.

### Calculations

- Windows are half-open. Counter rate is the sum of non-negative deltas over elapsed observation time; a changed `epoch` is a reset; unexplained negative or discontinuous deltas are excluded and reported.
- Histograms combine only identical boundaries. Quantiles are estimates returned with buckets and sample counts.
- Averages use sums and counts, never averages of averages. A missing gauge is not zero. Sampled data is not extrapolated to exact counts.
- SLO: `allowedBad = eligible × (1 − target)`, `consumedBad = eligible − good`, `remaining = allowedBad − consumedBad`, `burnRate = (consumedBad / eligible) / (1 − target)`. Negative `remaining` is overspend. For `target = 1`, `burnRate` is `null` and `breached` is `consumedBad > 0`.
- A source is `stale` after three missed intervals (at least 30 seconds). `healthy` requires current, sufficient, qualified data meeting its rules; `degraded` is measured impairment or reduced coverage; `unavailable` is confirmed inability; `unknown` is insufficient or untrusted evidence. The source's own health assertion is kept separately from derived health.
- Late data is accepted up to `correction-seconds` and produces a new result revision; older data is `outside-retention`. Excess skew or unusable time marks time quality `unknown`; receipt time is never substituted.

### Alert transitions

| From | When | To |
|---|---|---|
| normal or resolved (new episode) | condition true | pending, or firing when `forSeconds` is 0 |
| pending | true for `forSeconds` | firing |
| pending | false | normal |
| firing | recovery true for `recovery.forSeconds` | resolved |
| any | unqualified or insufficient data | unknown, keeping `lastKnownCondition` |
| any | data past freshness | stale, keeping `lastKnownCondition` |
| unknown or stale | qualified data returns | evaluated from `lastKnownCondition` |
| pending | missing data with `reset-pending` | normal |

A rule change starts a new evaluation revision, closes superseded pending episodes with a reason and keeps firing history. Disabling or retiring stops evaluation and delivery without claiming recovery. Silence and maintenance suppress new notices only; when they end, a still-firing episode is routed once. One notice intent exists per episode and transition (`intentId = episodeId:sequence`); retries reuse it and no other provider is substituted.

### Consistency, concurrency and recovery

- Acceptance is confirmed only after the observation and its deduplication record commit together. Each batch item succeeds or fails alone.
- Same identity and content digest returns the original outcome (`duplicate`); different content is `identity-conflict`. This applies to observation IDs (per source) and `requestId` (per caller and operation), for `receipt-days`. Older replays are refused.
- Commands compare `expectedRevision` and apply atomically, or `revision-conflict`. Evaluation uses one fenced owner per scope, rule revision and window, committing checkpoint, transition and event together.
- Cursors are bound to query, scope, caller and policy revision, expire after 15 minutes and are not a snapshot. Query ranges default to one hour; at most 31 days, or 7 days for raw traces, and never beyond retention.
- Schedules: evaluate every 60 seconds, retention hourly, relay, delivery and recovery at most every 30 seconds, readiness at most every 60 seconds. Missed intervals are marked unknown, never filled in. One fenced execution per scope and task.
- Jobs: `accepted` → `running` → `completed`, `partially-completed`, `failed`, `cancelled`, `blocked` or `unconfirmed`. `blocked` and `unconfirmed` leave only by `reconcileOperation`. Work runs in slices of at most 30 seconds, default deadline 15 minutes, at most 24 hours. Transient failures retry with the same identity from 1 second doubling to 5 minutes, at most eight attempts, then `blocked`. Validation, authority and revision refusals are not retried. Cancellation stops at a safe checkpoint and never undoes committed effects. Authority, scope and policy are rechecked before every consequential step, using a fresh `resolveRequester` answer; `null` or a refusal leaves the job `blocked`.
- A `signal` abort or timeout proves nothing about commitment; look up the receipt or operation.

### Degraded operation

| Unavailable | Effect |
|---|---|
| Database | Operational intake, queries and commands refuse (`store-unavailable`); nothing is buffered as accepted |
| `decide` or caller resolution | All operations refuse |
| Configuration, governance, evidence | Operations that need them refuse or wait; others continue with qualified status |
| Time assurance | Results qualified or `unknown`; no expiry is inferred |
| Events, notices, cache, provider | Alerts and queries continue; events stay pending; delivery `pending` or `unconfirmed`; bounded authoritative queries; export stops |

### Retention, holds and erasure

Retention applies from commit time under current policy. Holds prevent disposal, including affected backups where applicable. Erasure removes eligible records, derived copies, cached views and exports, records a tombstone and reports remaining copies; it never certifies deletion it cannot prove. Pending evidence and holds are never dropped on a deadline. A restored database stays quarantined until holds, tombstones, identities, outbox and permissions are reconciled. Imported records are labelled imported, authorise nothing and send no alerts.

### Capacity

On one instance with 100 sources, 10,000 series, 100 observations per second, 100 rules and ten concurrent queries: p95 producer receipt within 250 ms, p95 one-hour summary within 2 seconds, evaluation no more than two cadences behind, recovery within five minutes of a healthy restart. Limits apply before expensive work, fairly per source and scope, with `capacity-limit` and retry advice. Exact SLO counters are never silently sampled.

## Errors

`observabilityErrorCatalogue` is an Error Normalisation catalogue (source `observability`, schema 1).

```ts
type ObservabilityError = {
  code: ErrorCode; category: Category; messageKey: string; retry: Retry   // Error Normalisation types
  outcome: 'rejected' | 'not_committed' | 'uncertain' | 'unknown'
  field?: string; limit?: number; retryAfterSeconds?: number; correlationId?: Id
}
```

`ErrorCode` is `observability.` followed by a suffix below; its message key is `observability.error.<suffix>`. No error carries provider text, rejected values or hidden resource existence.

| Suffix | Category | HTTP | Meaning and next step |
|---|---|---|---|
| `invalid-input` | invalid | 400 | Correct the field or range |
| `unsupported-version` | invalid | 400 | Use a supported schema, unit or format |
| `query-limit` | invalid | 400 | Narrow the query |
| `mode-unsupported` | invalid | 400 | Not available in this mode |
| `input-too-large` | invalid | 413 | Reduce items or bytes |
| `unauthenticated` | unauthenticated | 401 | Authenticate |
| `source-untrusted` | forbidden | 403 | Producer is not bound to this source |
| `forbidden-scope` | forbidden | 403 | Not permitted; do not retry |
| `insufficient-assurance` | forbidden | 403 | Step up |
| `procedure-incomplete` | forbidden | 403 | Complete the required procedure |
| `not-found` | not_found | 404 | Absent or not disclosable |
| `revision-conflict` | conflict | 409 | Read again |
| `identity-conflict` | conflict | 409 | Identity reused with other content |
| `outside-retention` | conflict | 409 | Too old or cursor expired |
| `hold-conflict` | conflict | 409 | A hold protects the selection |
| `job-conflict` | conflict | 409 | Operation state does not allow this |
| `capacity-limit` | throttled | 429 | Retry after the given delay |
| `policy-unavailable` | unavailable | 503 | Required policy or constraint missing |
| `time-unqualified` | unavailable | 503 | Trusted time missing |
| `data-incomplete` | unavailable | 503 | No qualified result yet |
| `store-unavailable` | unavailable | 503 | Reconcile if the outcome is uncertain |
| `evaluation-failed` | unavailable | 503 | Resumes from checkpoint |
| `provider-unavailable` | unavailable | 503 | Selected provider failed |
| `evidence-unavailable` | unavailable | 503 | Required evidence custody missing |
| `outcome-unconfirmed` | unavailable | 503 | Look up the same identity |
| `unexpected-failure` | internal | 500 | Investigate; never retry blindly |

## Events, evidence and diagnostics

```ts
type ObservabilityEvent = {
  schemaVersion: 1; eventId: Id; source: 'observability'; type: EventType; scope: Scope
  aggregate: { type: string; id: Id; revision: number; sequence: number }
  occurredAt: Instant; committedAt: Instant; timeQuality: 'qualified' | 'degraded' | 'unknown'
  correlationId?: Id; classification: 'internal' | 'confidential'; purpose: Token
  data: Readonly<Record<string, string | number | boolean | readonly string[]>>
}
```

| Event type (`observability.`) | `data` |
|---|---|
| `definition.changed` | kind, id, lifecycle, effectiveAt |
| `rule.changed` | kind (rule or maintenance), id, state, from, to |
| `alert.transitioned` | previous, condition, severity, ruleId, ruleRevision, windowFrom, windowTo |
| `alert.annotated` | kind (acknowledged, silenced, unsilenced, silence-expired), until |
| `delivery.changed` | providerRef, stage, outcome |
| `settings.applied` | keys (names only), revision |
| `data-operation.changed` | kind, state, certainty, processed |
| `coverage.changed` | stage, previous, health, reason |

Events are committed with their change to an owner outbox and relayed at least once when `event-relay-enabled`. No global order. Consumers deduplicate by scope and `eventId`, order by `sequence` within an aggregate and fill gaps through queries. Transport acceptance is not consumer effect. `outbox.verify` and `outbox.checkpoint` let a transport confirm a committed source and record custody.

**Evidence.** `observabilityAuditDefinitions({ policyRef, purpose, classification, retentionClass })` returns Audit event definitions (source `observability`, version 1):

| Type (`observability.`) | Families | Capture tier |
|---|---|---|
| `definition.change`, `rule.change` | 4, 13 | controlled |
| `settings.change` | 4 | controlled |
| `alert.acknowledge`, `maintenance.change` | 13 | controlled |
| `alert.silence` | 11, 13 | controlled |
| `protected-access` | 7 | standard |
| `export` / `import` | 7, 8 / 8 | critical |
| `erasure` / `hold`, `hold.release` | 8, 9 / 8, 10 | critical |
| `provider.change` | 12 | critical |
| `replay`, `operation.control` | 13 | controlled |
| `access.denied` | 2, 11 | controlled |

`protected-access` is recorded for `listTraces`, `getTrace` and every installation-scope read. Critical effects (export, import, erasure, hold, release, provider change) require `accepted` custody before the effect. Controlled ones may proceed on an approved durable `pending` guarantee. Terminal assertions are committed with the local effect and reconciled. Without required evidence the action is refused or held. A metric, log or transport acknowledgement is never an evidence receipt.

**Diagnostics.** `DiagnosticFact` is `{ schemaVersion: 1, code, severity: 'info'|'warn'|'error', scope, occurredAt, correlationId?, operation?, stage?, safeCode?, count?, certainty }`. Codes (prefix `observability.`): `intake.rejected`, `intake.limited`, `coverage.degraded`, `delivery.unconfirmed`, `policy.refused` (warn); `evaluation.failed`, `storage.failed`, `worker.failed`, `provider.failed`, `unexpected` (error); `recovery.completed`, `lifecycle.changed` (info). Repeats are rate limited. A failing sink is counted locally and never logged recursively.

## Security and ownership

| Information | Owner |
|---|---|
| Definitions, observations, spans, windows, objectives, rules, alerts, pipeline status, receipts, data operations | Observability |
| Caller, tenant, group, permissions | IAM; referenced only |
| Diagnostic records; accountable evidence; reports; notices | Logging; Audit; Reporting; Notifications |
| Business resources and outcomes | Their source owners |

- Every record carries its scope; queries, aggregation, correlation and storage enforce it, with row-level security as defence in depth. No cross-scope trace join. Cross-tenant aggregates need an authorised installation purpose for each target, small-cohort suppression and no identifying dimensions.
- No anonymous submission or read. A trace ID is never a credential.
- Never collect or emit credentials, tokens, session values, request or response bodies, stack traces, raw URLs, query strings, personal identifiers, payment or health details or free text. Labels and attributes must be declared and bounded. Pseudonymous trace IDs may still be personal data.
- Protect against injection, forged trace context, replay, cardinality and compression attacks and server-side request forgery. Provider destinations are operator-approved bindings; no caller supplies a URL or credential.
- Encrypt in transit and at rest under host policy. Runtime and migration database roles are separate.
- No behavioural analytics, marketing, workforce monitoring or client tracking.

## Relationships with other artefacts

Observability imports only Clock, Error Normalisation, UUID Generator and Cryptographic. Every other relationship is a host-bound port, so no package cycle arises when those owners also send Observability measurements. Compose providers first, then Observability, and bind their sinks to recorders.

| Artefact | Direction and use | Their contract |
|---|---|---|
| Clock, Error Normalisation | Consumes time and error projection | Published target |
| UUID Generator, Cryptographic | Consumes `generateUuid`, `generateDigest` | Published target |
| Authentication, Authorisation, IAM Integration | Consumes caller and decisions through `resolveCaller`, `resolveProducer`, `decide` | Published target |
| Configuration, Audit | Consumes settings; submits evidence | Published target |
| Legal Compliance | Consumes constraints through `governance` | Published target |
| Privacy | Consumes constraints through `governance`; its signals bind to the `privacy` facet | Published target; no constraint facet for monitoring actions |
| Policy | Consumes procedure through `governance` | Partial facets only |
| Logging, Message Queue, Caching | Optional diagnostics, transport and cache | Published target, some proposed or partial |
| Scheduler | Optional trigger of `tasks`; publishes health and instruments to Observability | Published target |
| Help | Contributes native help | Published target |
| Notifications, Workflow, Localisation | Optional notices, procedure and translation | Not published |
| Theme Manager, shared UI | Optional presentation | Published |
| Reporting, Caching, Audit, Message Queue, others | Provides intake (`recorder`, HTTP) and qualified queries | This document |

### Provider mappings

Host adapters, within the composition limit. None has been verified against an implementation.

| Provider | Mapping |
|---|---|
| Authorisation | `resolveCaller` keeps the provider's `CallerAssertion` in `Caller.context`; `decide` sends it with a `ResourceDescriptor` of owner `observability`, the resource's type, id and facts, no public or guest eligibility. Installation scope maps to domain 2; tenant scope to domain 3 with `groupId`, or the tenant's root group when none is named |
| Audit | `submit(event, assertion)`: the adapter carries actor and scope in `event` for `resolveProducer`, never in the assertion. `person` is actor kind `human`, `system` is `automated`. Installation scope is `installation-system`; tenant is `tenant`, or `group` with `ownerGroupId` when `groupId` is set. Receipt status maps unchanged |
| Configuration | `resolve` is `resolveScopeEffective` with `atomicRequired: true`; `read` returns `ScopeView.digests`; `requestChange` sends a `ConfigurationChangeRequest` (`justification.reasonCode`, UUID `requestId`). Applied is `effective`, pending `pending`, rejected `refused`, conflicted `revision-conflict` |
| Message Queue | `handoff` builds an `MqClaim`: producer `observability`, `eventId`, resource `{owner: 'observability', type: aggregate.type, id: aggregate.id}`, scope as for Audit with the owning group. `verifyCommitted` uses `outbox.verify`; its checkpoint calls `outbox.checkpoint` with the custody ID. Accepted or duplicate custody is `accepted` |
| Legal Compliance | `governance.constraints` calls `getQualifiedConstraints` with the action, subject and time. `permitted` is `permitted`, `restricted` is `refused`, indeterminate or unavailable is `unknown`; an active hold sets `holdActive`. Its `measurements` port maps to a recorder as Audit's does |
| Help | The package ships `help/manifest.json` (schema version 1) and topic files, exports `./help/*` and declares two entries in the package `resources` array, `native-help` and `interface-messages`, each with namespace `observability`, its schema version, release, location, locales and `access: 'protected'`. No dependency on Help |
| Scheduler | The host may register `evaluate`, `retention` and `readiness` through a Scheduler `Contribution` with owner `observability`, calling `run()` from each task and supplying the caller and result classification Scheduler requires. It runs `relay`, `delivery` and `recovery` from its own timer through `executeDueWork` or `tasks()` |
| Caching | `observabilityCacheContribution` (from `/contracts`) declares `observability.queries`, revision 1: classification `confidential`, `subjectTagged: false`, partitions installation and tenant, audience `principal`, inputs `queryDigest` and `policyRevision`, TTL `query-cache-seconds` up to 60, consistency `installation`, `invalidationBoundSeconds` 15, `revocationSensitive: true`, tier `shared`. Only metric and objective results are cached; a refused or failing namespace is a miss |

**Open reconciliations.** None blocks building against this contract with substitutes; each must be closed before the named real integration.

| Item | Open point |
|---|---|
| Privacy, Policy | Publish constraint and procedure facets that cover monitoring actions, for `governance` |
| Scheduler | Its minimum interval is 60 seconds, so it cannot drive `relay`, `delivery` or `recovery` (at most every 30 seconds) |
| Notifications, Workflow, Localisation | Confirm `NoticePort`, procedure outcome and translation workflow once published |
| Reporting | Its `ReportSource` needs snapshot and watermark semantics that monitoring queries do not offer. Reporting can call the query operations through a host adapter; a native projection is a later compatible addition |
| Producers | Each declares its source and instrument definitions |

## Compatibility and versioning

Semantic versioning; the compatibility version is 1 while the major version is 1. Adding optional fields, operations, settings, error codes or event data is compatible; consumers ignore unknown response and event fields and treat unknown codes as unclassified. Removing or renaming a member, changing meaning, permission, default behaviour or retention, or adding a required port or input is breaking and needs a new major version, mount path and event version. Migrations are forward-only and never edit an applied one. Upgrades preserve data, identities and cursors where schema and policy remain compatible; otherwise they refuse safely.

## Test substitutes

`@nuxt-layers/observability/testing` provides `createClockSubstitute`, `createTimeAssuranceSubstitute`, `createCallerSubstitute`, `createDecisionSubstitute`, `createSettingsSubstitute`, `createEvidenceSubstitute`, `createGovernanceSubstitute`, `createNoticeSubstitute`, `createEventsSubstitute`, `createProviderSubstitute` and `createObservabilitySubstitute`, an in-memory `Observability` for consumers. Each can force refusal, unavailable, delayed, duplicate and unconfirmed outcomes. `createObservabilitySubstitute` follows this contract's validation, scope, permission, idempotency, state and result rules and proves no durability or capacity. All refuse to be composed unless the process is explicitly a test run.

## Acceptance

Verified through this contract only. No check has been run.

| Ref | Outcome |
|---|---|
| A01 | A host composes within 50 lines; core works without Nuxt, provider or broker; diagnostic mode is bounded; operational mode refuses missing requirements |
| A02 | Definitions and valid batches are accepted with per-item receipts; duplicates, conflicts, unsafe, untrusted, skewed, oversized and over-quota input behave as stated |
| A03 | Reference inputs give the stated counter, histogram, SLO and coverage results; unknown never becomes healthy |
| A04 | Alerts follow the transition table, including missing data, revision change, annotations and delivery stages |
| A05 | Concurrent workers, lost acknowledgements, outages and restarts cause no duplicate effect or false commitment |
| A06 | Scope, permission, assurance, procedure and evidence are enforced on every typed and HTTP path without leakage |
| A07 | Retention, holds, erasure, restore, export, import, migration, withdrawal and replay behave as stated |
| A08 | Every operation, error, permission, mapping, cursor, event and worker control is exercised; no provider type leaks |
| A09 | Capacity targets are measured and limits are fair |
| A10 | External export never occurs without approved authority and provider |
| A11 | Enabled screens cover every state, accessibly, with help and messages |
| A12 | An integrating host shows real instrumentation, recovery, coverage, time assurance and isolation |
| A13 | Compatible upgrades keep consumer code and history working |

The design's criteria OBS-A01 to OBS-A13 give the full detail and gates.


## Scheduler native signals

Observer bound to authorised Scheduler native Health/reporting queries supplies qualified source health and declared versioned instruments to submitSourceHealth and submitTelemetry. Stable observationId, instrument/version and observedAt are from actual observation; backlog count, oldest due age, technical duration and outcome count only when complete/current. Partial/unknown values are missing, never zero; use health state and safe omissions instead. Labels use approved owner/handler/state tokens, no payload, source subject or exception. Receipt acceptance is telemetry intake only; no authority, domain completion or Audit custody. Scheduler remains independent of the downstream consumer. Optional scheduling of Observability's own bounded tasks uses Scheduler general Contribution with exact scope and owner-provided eligibility/classification; no reverse package dependency.


## Privacy monitoring signal binding (target, additive)

Bind signal-intake to the registered source 'privacy' using the `privacy` facet, `recorder('privacy')` or submitTelemetry. The facet follows the [recorder](#recorder) rules, except that it keeps the supplied `observedAt` (subject to the skew and late-data limits) and drops a value whose `unit` or `scope` does not match the registered instrument and source; `ownerGroupId` is the scope's `groupId`. A source registers only the operational instruments approved in Privacy's design: processing/read latency, queue depth, deadline risk, receipt reconciliation, release failures and dependency health; exact instrument name, unit, type and allowed dimension definitions are versioned, with current time and verified scope. Reject or drop unknown instrument, invalid/negative non-gauge quantity, undeclared unit, unauthorised scope, payload or identifying labels. Use owner-authorised recorder/submit context and actual received observation, not invented monitored health. Privacy supplies no subject, case or consent payload and no raw identifiers. A void local recording call is best-effort; failures surface as degraded status, no decision effect or claim of remote ingestion. Scope only genuine installation/tenant; no independent business state or evidence substitution.

The following structural types are owned by this provider's public contract and need no reverse dependency on Privacy. Bind the declared facet to Privacy's matching consumer port. No context field is a credential: re-establish and check registered caller/workload, precise purpose, scope, resource, revision and expiry at the provider boundary. Reference revision is source-owned and opaque; UTC time is canonical. A verified result establishes only the observed provider fact (including verified negative states); expired, incomplete or contradictory results cannot support positive downstream use. All proposed exports are target specifications and do not claim implementation, operational acceptance or release. Existing signatures and compatibility versions remain unchanged; no alternate production fallback.

```ts
export namespace PrivacyBinding {
  export type Identifier = string
  export type Instant = string
  export type Scope = { installationId: Identifier; kind: 'installation' }
    | { installationId: Identifier; kind: 'tenant'; tenantId: Identifier; ownerGroupId: Identifier }
  export type SourceRef = { owner: string; type: string; id: Identifier; scope: Scope; revision?: string }
  export type Authority = { scope: Scope; controller: SourceRef; actor: SourceRef;
    purpose: string; assurance?: SourceRef; correlationId: Identifier; deadline: Instant;
    kind: 'person'|'representative'|'guest'|'workload'|'public-intake'; proof?: SourceRef }
  export type ExternalResult<T> = { status:'verified'; value:T; source:SourceRef;
    observedAt:Instant; validUntil:Instant; revision:string } |
    { status:'refused'|'unknown'|'unavailable'; code:string }
  export interface PrivacySignalsPort {
    record(x:{name:string; value:number; unit:string; observedAt:Instant; scope:Scope}):void
  }
}
```

The composed provider exposes the matching PrivacyBinding interface via its server-only `privacy` facet (or typed binding adapter for direct-source composition). Only authorised registered owner operations are admitted. Provider-specific data and receipts remain provider-owned; mapping must preserve all negative and uncertain outcomes. Independent substitutes assert exact reference/scope/identity, refusal, stale/unknown evidence and idempotency where applicable; production activation requires accepted compatible implementation and evidence.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for all modes. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(7)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export interface ProcessObservabilityFacet<E> {
  recordProcessSignal(c: ProcessBindingCall<E>, i: { signal: 'open-count'|'blocked-count'|'due-age'|'relay-age'|'pending-requests'|'unknown-requests'|'exhausted-work'|'readiness'|'operation-duration'; value: number; unit: 'count'|'seconds'|'milliseconds'|'boolean'; observedAt: string }): Promise<ProcessQualification<{ accepted: boolean }>>
}
```

Uses registered Process source instruments and recorder/submitTelemetry/submitSourceHealth; only bounded declared units, qualified scope, current observed time, technical health/counters, no identifiable source data or business result. If privacy or provider scope prevents disclosure, reject/drop and mark optional technical mode degraded; no fabricated health.
