# Assimalign.Cohesion.Database.KeyValuePair

The key-value model engine: `KeyValueDatabaseEngine`, an ordered key space with point operations (get/put/delete/exists), ordered range scans, and per-entry etags for conditional writes — the second model engine on the shared database kernel, and deliberately the kernel-generality proof (area DESIGN §3.10).

> **Status:** Partial.

Assembly: `Assimalign.Cohesion.Database.KeyValuePair.dll`. NuGet package: `Assimalign.Cohesion.Database.KeyValuePair`.

Catalog and Storage ship in this assembly with their existing namespaces. The former satellite
packages are retired. Wire contracts ship separately in [KeyValuePair.Protocol](../assimalign-cohesion-database-keyvaluepair-protocol/index.md).

## Reference pages

- **[KeyValueFunctionContext](key-value-function-context.md)** — Database identity and statement cancellation.
- **[KeyValueArguments](key-value-arguments.md)** — Borrowed callback values.

- **[KeyValueFunctionRequest](key-value-function-request.md)** — A reusable scalar request with detached primitive arguments.
- **[KeyValueNullBehavior](key-value-null-behavior.md)** — Whether a NULL argument skips the callback or reaches it.

- **[KeyValueFunction](key-value-function.md)** — A registered scalar CALL with an exact primitive signature.
- **[KeyValueFunctionCollection](key-value-function-collection.md)** — Register functions before the builder starts.

- **[KeyValueFunctionCatalog](key-value-function-catalog.md)** — Immutable engine-wide function lookup.
- **[KeyValueDatabaseServerOptions](key-value-database-server-options.md)** — Terminal drain deadline and peer-close linger.

- **[Design](design.md)** — Dependency boundaries and implementation decisions.
- **[Examples](examples/index.md)** — Source-backed usage and expected behavior.

The key-value model engine: `KeyValueDatabaseEngine`, an ordered key space with point operations
(get/put/delete/exists), ordered range scans, and per-entry etags for conditional writes — the
second model engine on the shared database kernel, and deliberately the kernel-generality proof
(area DESIGN §3.10).

## Purpose

The key-value engine, database and session derive from `DatabaseEngine`, `DatabaseInstance` and
`DatabaseSession`. They compose the shared kernel — storage (pages/WAL/recovery), transactions (MVCC
snapshots, lock manager), indexing (B+Tree) — never re-implementing it. Keys and values are opaque
byte sequences; keys order by unsigned lexicographic byte comparison.

## Scope

- **`KeyValueDatabaseEngine` + `KeyValueDatabaseEngineOptions`** — the data machine:
  create → use → dispose, engine-owned background workers, two file sets per
  database (`<name>` + `<name>.catalog`).
- **`KeyValueDatabase`** — the typed model surface (get/put/delete/exists/scan with
  etag-conditional writes).
- **Sessions address exactly one** — database (A5). All five typed operations reject
  sessions from another database; text and typed requests execute only against
  the receiving session's database. `Database`/server administration stays on the
  host-owned engine and is absent from the command grammar.
- **The typed request family** — (`KeyValueGetRequest`, `KeyValuePutRequest`,
  `KeyValueDeleteRequest`, `KeyValueExistsRequest`, `KeyValueScanRequest`) —
  the model's members of the shared `Database.Execution` request family.
- **The text command grammar (`GET`/`PUT`/`DELETE`/`EXISTS`/`SCAN`)** — the contract
  in COMMANDS.md (`cohesion/resources/Database/Assimalign.Cohesion.Database.KeyValuePair/docs/COMMANDS.md`), parsed by the internal `ExecuteCommandTextAsync` wire entry so the
  wire protocol's Execute message serves the model with zero protocol changes.
- **`KeyValueDatabaseServer` (+ `KeyValueDatabaseServerOptions`)** — the model's
  wire-protocol server, carrying its own full copy of the server machinery
  (servers are per-model and each model package owns its copy — owner decision
  2026-07-14; see DESIGN.md for the placement history).

## Dependencies

- **`Assimalign.Cohesion.Database`** — the area root (contracts + child-root rollup).
- **Storage component** — `KeyValueStorage` in this model assembly.
- **Catalog component** — index registrations and entry-space format marker in this assembly.
- **`Assimalign.Cohesion.Database.Storage` / `.Types`** — durability options surface
  and the shared tuple codec (direct references; the rest of the kernel arrives
  through the root).
- **`Assimalign.Cohesion.Connections`** — the transport listeners the model's
  wire-protocol server binds and accepts from (the server owns listener
  lifecycle once start is attempted).

## Usage

See the [source-backed usage examples](examples/index.md).

See [DESIGN.md](design.md) for the architecture and the decisions behind it.

`KeyValueDatabaseServerOptions.Listener` takes an `IDuplexConnectionListener`, including TCP and InMemory listeners. The server owns accepted duplex connections and their protocol I/O.

## Project references

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.Database.KeyValuePair.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database` | `CohesionSharedSource` |
| `Assimalign.Cohesion.Connections` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Storage` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Types` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Indexing` | `CohesionProjectReference` |

[Parent: Database](../index.md)

## Additional reference pages

- **[KeyValuePair catalog design](catalog-design.md)** — Reference and usage.
- **[KeyValuePair catalog](catalog.md)** — Reference and usage.
- **[KeyValuePair storage design](storage-design.md)** — Reference and usage.
- **[KeyValuePair storage](storage.md)** — Reference and usage.

## Application CALL functions

KeyValueDatabaseEngine.CreateBuilder(name).Functions registers [KeyValueFunction](key-value-function.md)
instances before Build/BuildAsync; engine.Functions exposes the frozen catalog.
[CALL](../../../../database/key-value-pair/commands/call.md) invokes exact primitive signatures
in process and over the wire. Direct Create has an empty catalog. This model has no aggregates.

## Sources

- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.KeyValuePair/docs/OVERVIEW.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.KeyValuePair/src/Assimalign.Cohesion.Database.KeyValuePair.csproj`.

The public `KeyValueDatabaseSession` derives from `DatabaseExecutionSession<KeyValueRequest>`
and accepts typed commands only. The grammar is an internal wire encoding, deliberately not a
language capability. Results use `DatabaseResult` and `DatabaseResultSet`.
