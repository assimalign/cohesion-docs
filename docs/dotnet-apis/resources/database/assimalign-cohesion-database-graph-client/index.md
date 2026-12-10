# Assimalign.Cohesion.Database.Graph.Client

`Assimalign.Cohesion.Database.Graph.Client` is the pooled, transport-independent client for `GraphDatabaseServer`.

> **Status:** Partial. Scalar writes use Execute. Path queries require a read-only statement.

Writing CALL results include an affected count. A terminal unit CALL returns its affected count
through `ExecuteAsync`. See [CALL](../../../../database/graph/language/clauses/next.md#inline-call-subqueries).

## Contract dependencies and client errors

This client references Database.Client, Graph.Protocol, shared Protocol and Types, and Connections. Wire contracts and transferred values use the
`Assimalign.Cohesion.Database.Graph.Protocol` namespace. The client references no engine.
COHDBCLIENT001 rejects engine project references, resolved engine assemblies and engine source imports.

`GraphClientException` derives directly from `System.Exception` and declares its own
non-null, read-only Diagnostics. Catch this client exception for remote failures; catching
`DatabaseException` no longer handles them. See the [migration guide](../../../../database/model-project-migration.md#remote-failures).

## Reference pages

- **[Design](design.md)** — Dependency boundaries and implementation decisions.
- **[Examples](examples/index.md)** — Source-backed usage and expected behavior.
- **[GraphConnection](graph-connection.md)** — Public execution contract.
- **[GraphRow](graph-row.md)** — Scalar, list and map cells by ordinal/name.
- **[GraphResultSet](graph-result-set.md)** — Public execution contract.
- **[GraphPathResult](graph-path-result.md)** — Public execution contract.
- **[GraphClientException](graph-client-exception.md)** — Values and usage.

`Assimalign.Cohesion.Database.Graph.Client` is the pooled, transport-independent client for
`GraphDatabaseServer`. It ships as a NuGet package outside the App.Database shared framework.
Create an `GraphClient` through `GraphClient.Create`, supplying `GraphClientOptions` with shared
database settings and a Connections transport factory.

```mermaid
flowchart LR
    Caller --> GraphClient
    GraphClient --> GraphConnection
    GraphConnection -->|scalar statements| GraphResultSet
    GraphConnection -->|streamed entity projections| GraphPath
    GraphConnection --> Core[Database.Client pool]
    Core --> Server[GraphDatabaseServer]
```

`QueryAsync` returns scalar MATCH projections and the existing SHOW catalog rows as
`GraphResultSet`, with column metadata and rows accessible by ordinal or name.
`ExecuteAsync` sends CREATE, INSERT, SET, REMOVE, DELETE, and DETACH DELETE to the engine and returns
its affected count. The server retains engine ownership, cycle, and database-scoping enforcement.

[SET](../../../../database/graph/language/clauses/set.md) and
[REMOVE](../../../../database/graph/language/clauses/remove.md) can also return scalar rows through
QueryAsync with [GraphResultSet.AffectedCount](graph-result-set.md).

`QueryPathsAsync` returns real engine paths for a single bound projection:
`MATCH p = (a)-[r:KNOWS]->(b) RETURN p`, `MATCH (a) RETURN a`, or
`MATCH (a)-[r]->(b) RETURN r`. Paths retain ids, labels, relationship types, direction, and
properties. Enumerate to completion to verify the terminal count; abandoning an unfinished
enumeration discards its connection.

Dispose each connection to return a healthy authenticated session to the pool, and dispose the
client to close the pool. Scalar parse/execution failures retain the session; a terminal pre-output path refusal also preserves it. Unfinished streams discard it. Explicit transactions use START TRANSACTION, COMMIT and ROLLBACK over Execute.
BEGIN [TRANSACTION] is a Snapshot alias of START TRANSACTION; the reserved Transaction message remains unsupported.

Parameters bind WHERE, RETURN and property-map values under the shared bare-name contract.
RETURN supports standalone/computed expressions, aliases and DISTINCT/ALL. Duplicate final names
fail CG01015 before reads, mutation or output. Wire Execute rejects entity projections before
writes; QueryPathsAsync accepts one bare binding, including DISTINCT or star over one named binding.
Lists materialize as object?[] and maps as read-only ordinal dictionaries. Protocol 2.1 negotiates
graph.composite-values; possible unnegotiated composite results fail CG07016 before writes,
and the client refuses composite parameters locally before sending. Depth/count/encoded-byte
limits are enforced before commit. See [GraphRow](graph-row.md), [GraphValueCodec](../assimalign-cohesion-database-graph-protocol/graph-value-codec.md),
[GraphConnection](graph-connection.md) and [RETURN](../../../../database/graph/language/clauses/return.md).
The client never parses GQL or retries statements.
See [design](design.md) for completion and lifetime behavior.

Supply an `IDuplexConnectionFactory` through `GraphClientOptions.ConnectionFactory`; the shared pool owns the duplex connections it establishes.

## Project references

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.Database.Client` | `CohesionSharedSource` |
| `Assimalign.Cohesion.Database.Client` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Graph.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Types` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Connections` | `CohesionProjectReference` |

[Parent: Database](../index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/tests/GraphCallSubqueryWireTests.cs`.
- **Current project boundaries** — `cohesion/resources/Database/README.md`.
- **Build guard** — `cohesion/resources/Database/Directory.Build.targets`.
- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/docs/OVERVIEW.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/src/Assimalign.Cohesion.Database.Graph.Client.csproj`.
