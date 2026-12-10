# Assimalign.Cohesion.Database — Overview

The shared Database contracts define engine, session, transaction and application lifecycles.

See the [runtime error-code scheme](../../../../database/error-codes.md) for prefixes, categories and the per-model registry.

The contract root of the Cohesion Data Platform: the model-agnostic abstract bases every engine
derives from and every consumer programs against — `DatabaseEngine` (a data machine managing
logical databases), `DatabaseInstance` (a logical database), `DatabaseSession` (scoped execution
context), and `DatabaseTransaction` (explicit ACID scope) — plus the server bases
(`DatabaseServer`, `DatabaseServerSession`; servers are per-model, each implemented inside its
model package) and the engine worker base (`DatabaseEngineWorker`), the application seam
(`IDatabaseApplication`, `IDatabaseApplicationContext`, `IDatabaseApplicationBuilder`, three of
the area's four public interfaces), object ownership (`DatabaseObjectOwner`,
`DatabaseObjectLockedException`), the area's exception
root (`DatabaseException`, `DatabaseNotFoundException`, `DatabaseParseException`), and shared value
objects (`DatabaseName`, `EngineState`, `EngineModel`). The root is also the area's **rollup**: it
references every child root (Types, Types.Text, Language, Storage, Transactions, Execution, Indexing,
Protocol, Security), so one reference to the root delivers the whole base surface — including
child-owned vocabulary the contracts speak (`TransactionId` and `TransactionState` from
`Database.Transactions`, `ProtocolVersion` from `Database.Protocol`).

Database instances expose a nullable immutable `Provisioning` observation for model-owned work:
operation/object, step position, row progress, failure code and full model-supplied detail.
Hosting consumes it through the root, including online held declarations. Application Build
accepts a caller cancellation token, handed to engine factories through their application context.

## Reference pages

- **[DatabaseEngine](database-engine.md)** — Protected journal admission composition.
- **[DatabaseInstance](database-instance.md)** — Live journal admission observation.
- **[DatabaseProvisioningProgress](database-provisioning-progress.md)** — Immutable progress, failure code and held-schema detail.

- **[DatabaseTransaction](database-transaction.md)** — Protected kernel binding, savepoint observations and isolation replacement.
- **[DatabaseException](database-exception.md)** — Public contract and usage.
- **[DatabaseTransactionAbortedException](database-transaction-aborted-exception.md)** — Retryable abort kind and copied, ordered diagnostics.
- **[DatabaseCorruptionException](database-corruption-exception.md)** — CK06003 with database, page and storage cause.

## Scope

- **Root bases (concrete-types plan, phases 3 and 6, #1259 and #1262)** — `DatabaseEngine`,
  `DatabaseInstance`, `DatabaseSession`, `DatabaseTransaction`, `DatabaseServer`,
  `DatabaseServerSession` and `DatabaseEngineWorker` are the abstract bases of the area's
  concrete-first rule: non-virtual public members over protected cores, field-backed fixed state,
  protected attach methods frozen after composition, and one copy of the behavior every model
  shares (the explicit-transaction state machine, the one "already active" check, the engine's
  worker pump, state fold and disposal order, the server lifecycle). Every model derives its
  leaves from them since phase 4, and phase 6 deleted the ten interfaces they replaced
  (`IDatabaseEngine`, `IDatabase`, `IDatabaseSession`, `IDatabaseTransaction`, `IDatabaseServer`,
  `IDatabaseServerContext`, `IDatabaseServerSession`, `IDatabaseEngineWorker`,
  `IDatabaseEngineBuilder`, `IDatabaseSchemaProvisioner`). See [Design](design.md), "Root
  bases".
- **Engine contracts** — create/open/drop/enumerate logical databases. Engines are **data
  machines**: operational from creation, no start/stop ceremony; disposal quiesces their
  background workers and durably flushes. `State` is observational
  (`Running`/`Faulted`/`Disposed`); `Workers` exposes the engine-owned background loops for
  diagnostics (name, kind, cadence). The `DatabaseEngineWorker` base never lets a failure end its
  loop: it records a database's failure (`Fault`), skips that database for `FailureBackoff` while
  the others keep the worker's pace, and retries; `Faulted` lasts exactly while a worker holds a
  failure it has not worked off (#1268). Persistent purge refusals can be observational: State
  is Faulted while clients remain served and HasFailingWorker(name) is false. That method reports
  operational database failures; HasEngineWideFailure reports an engine-wide failure. A database whose work
  keeps failing operationally for `WorkerFailureWindow` (100 s by default) across at least
  `WorkerFailureMinimumPasses` failed passes (three by default, owner decision 42) is taken
  offline (owner decision 25). Failures, recoveries and give-ups are written to the
  `Assimalign.Cohesion.Database` event source.
  See [worker reporting](design.md#worker-failure-reporting) for the three-attempt/time threshold,
  recovery, event counts and protected ReportFailure overload.
- **Server contracts** — `DatabaseServer` (start/stop lifecycle — "running" lives on the server,
  never the engine — with the one `Engine` it fronts and its active `Sessions`). Servers are
  per-model and this base is the only area-wide requirement — each model derives its server from
  it inside its model package (`SqlDatabaseServer` in `Database.Sql`).
- **Application composition seam** — `IDatabaseApplicationBuilder` / `IDatabaseApplication` /
  `IDatabaseApplicationContext`: model packages register deferred engines against this root seam
  (e.g. `Database.Sql`'s `AddSql("orders-sql", sql => ...)` with its declared databases and nested
  server factories) without knowing the hosting implementation. Every owned engine is registered by
  name (`AddEngine(name, factory)`), so the hosting layer refuses a duplicate name before any
  factory runs. The seam names the root bases (`AddEngine(DatabaseEngine)`,
  `Engines`, `Servers`, `GetEngine(name)`), and the static extension `GetEngine<TEngine>(name)`
  returns a model's engine typed. Composition roots register background work through the concrete
  `DatabaseApplicationBuilder.AddService` in `Database.Hosting`; the root contracts expose no
  hosting-library types. `Database.Hosting` implements the seam
  (`DatabaseApplication.CreateBuilder(args)`) so services start before servers and stop after
  them in reverse order.
- **No schema type** — schemas and their provisioning belong to the model that owns their shape
  (owner decision 50 of 2026-10-09): SQL declarations, the compiled schema and its migration result
  live in `Database.Sql.Schema`, and the SQL engine builder provisions the databases it declares.
  `DatabaseInstance` has no capability member.
- **Object ownership** — `DatabaseObjectOwner` distinguishes code-first provisioning from ad-hoc
  statements. Schema-owned objects require schema apply to change; ad-hoc objects remain mutable
  through session statements. `DatabaseObjectLockedException` identifies the refused object,
  owning schema, and operation; a model whose owner is not a compiled schema (the SQL engine's
  declared database) passes its own message.
- **Session contracts** — `DatabaseSession` owns lifecycle, state and explicit transactions.
  `DatabaseExecutionSession<TRequest>` adds typed execution; `DatabaseLanguageSession<TRequest>`
  adds text execution for Sql, Documents and Graph. KeyValuePair is typed-only, and Blob has
  no execute member. Sessions are single-threaded; disposal rolls back an active transaction.
- **Error root** — `DatabaseException` for the contract root and everything built above it;
  `DatabaseNotFoundException` for the exact missing-database outcome of
  `DatabaseEngine.OpenDatabaseAsync`; `DatabaseParseException` for statement text a session's
  language rejects; `DatabaseOfflineException` (with a model `Code`) for every operation on a
  database whose journal or data fsync (#1243), journal drain (#1252) or header slot write
  (#1268) failed, or whose engine gave up on it (owner decision 25), until it is reopened, and
  `DatabaseTransactionCommitUnconfirmedException` for work that may have committed when it did.
  `DatabaseCorruptionException` reports storage integrity failure with CK06003, the database,
  optional page and original cause; corruption never reads as absence.
  `DatabaseEngine.OfflineDatabases` lists the offline databases for health, and
  `DatabaseEngine.GetOfflineError` says what took one offline. Child roots own independent
  exception roots (see [Design](design.md)).

## Maintenance lanes

Built-in maintenance uses [capped per-database lanes](design.md#maintenance-lane-isolation):
64 non-stuck operations and at most 128 lane threads per engine/worker kind, with round-robin
admission and idle retirement. Saturation/stuck observations leave databases serving and emit
root warning 35; disposal waits for in-flight I/O and emits warning 36 periodically.
See [protected reporting members and events](design.md#worker-failure-reporting).

## Open inventory and failures

[DatabaseEngine.OpenDatabases](database-engine.md#opendatabases-and-custom-engines) is a non-opening
snapshot. Custom engines must implement the new protected abstract GetOpenDatabasesCore().
[FailedOpens](database-engine.md#failedopens) exposes immutable [DatabaseOpenFailure](database-open-failure.md)
metadata for failed stored opens, retained until success, drop, absence or disposal.

## Dependencies

`Core`, `Connections`, the nine child roots the root rolls up (`Database.Types.Text`, `Database.Execution`, `Database.Indexing`,
`Database.Language`, `Database.Protocol`, `Database.Security`, `Database.Storage`,
`Database.Transactions`, `Database.Types` — child roots never reference the root), and the
existing private `Web` implementation reference (excluded from the package dependency list). The
HTTP `admin` control plane is a separate Hosting concern implemented through that project's
private `Web.Hosting`/`Web.Health` references.

## Consumers

Every `resources/Database/*` project. Model engines (`Database.Sql`, …) derive from the bases;
each model's server (`SqlDatabaseServer`, …) pumps wire-protocol frames into sessions;
`Database.Client` owns connection pooling and framed exchanges, while each model client
materializes results; `Database.Hosting` composes servers into a host.

See [Design](design.md) for the contract-shape decisions.

Phase 29 gave each model an options-bearing engine builder with deferred worker/server factories
(sealed and typed over the model's engine since phase 4 of the concrete-types plan).
`DatabaseEngine.Servers` exposes nested servers for host lifecycle discovery; engines retain their
disposal ownership. Named engine operations use `DatabaseName`. `IDatabaseApplication` is
asynchronously disposable, its context includes all engines and ordinal `GetEngine(name)`, and its
builder exposes AddEngine(instance) and AddEngine(name, factory) plus one-shot Build without a
mutable registry or Use stage.

[Examples](examples/index.md) · [Parent: Database](../index.md)

## Shared server options

[DatabaseServerOptions](database-server-options.md) owns common transport/session settings for the five model leaves.

## Precise database absence

[DatabaseNotFoundException](database-not-found-exception.md) adds an explicit diagnostics-bearing overload.

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/OVERVIEW.md`.
