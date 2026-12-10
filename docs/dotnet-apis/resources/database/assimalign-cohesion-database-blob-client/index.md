# Assimalign.Cohesion.Database.Blob.Client

`Assimalign.Cohesion.Database.Blob.Client` provides typed uploads, downloads, deletion, properties, and prefix listing over the Blob wire family.

> **Status:** Partial.

## Contract dependencies and client errors

This client references Database.Client, Blob.Protocol, shared Protocol and Types, and Connections. Wire contracts and transferred values use the
`Assimalign.Cohesion.Database.Blob.Protocol` namespace. The client references no engine.
COHDBCLIENT001 rejects engine project references, resolved engine assemblies and engine source imports.

`BlobClientException` derives directly from `System.Exception` and declares its own
non-null, read-only Diagnostics. Catch this client exception for remote failures; catching
`DatabaseException` no longer handles them. See the [migration guide](../../../../database/model-project-migration.md#remote-failures).

## Reference pages

- **[Design](design.md)** — Dependency boundaries and implementation decisions.
- **[Examples](examples/index.md)** — Source-backed usage and expected behavior.
- **[`BlobClient`](blob-client.md)** — Documented public type.
- **[`BlobClientException`](blob-client-exception.md)** — Documented public type.
- **[`BlobClientOptions`](blob-client-options.md)** — Documented public type.
- **[`BlobConnection`](blob-connection.md)** — Documented public type.

`Assimalign.Cohesion.Database.Blob.Client` provides typed uploads, downloads, deletion, properties,
and prefix listing over the Blob wire family. It targets .NET 10 and NativeAOT, uses explicit binary
codecs, and requires neither reflection nor Microsoft.Extensions.

`BlobClient.Create` composes `DatabaseConnectionSettings` and an `IDuplexConnectionFactory`. The shared
`Database.Client` owns dialing, authentication, framing, and connection pooling; this package owns
Blob exchanges and the streaming API. The application supplies the transport factory. `Database` and
container provisioning remain server-side engine operations.

See the [source-backed usage examples](examples/index.md).

Uploads read from the source's current position and leave it open. The source need not seek or
expose a length; use `length: -1` when the remaining length is unknown. A nonnegative length must
match exactly. `overwrite: false` rejects an existing name. Upload success means the server
acknowledged the completed operation. An automatic upload has committed by then. An upload in
an open host transaction becomes visible when the host commits.

Downloads return a nonseekable read-only stream after validated transfer metadata arrives. `Read` it
to EOF and dispose it. Content is held in a bounded queue of 64 KiB chunks; neither the client nor
the server needs an object-sized buffer. Content larger than available memory requires file-backed
server storage. Both synchronous and asynchronous reads are supported.

One connection admits one exchange at a time. A live download or listing can hold its exchange while
waiting for the consumer. `Dispose` streams and enumerators before starting another operation. `Dispose`
rented connections before the client; healthy connections return to the shared pool. Disposing a
connection cancels and waits for its current exchange.

`BlobClientException.Code` preserves a server's stable `ProtocolErrorCode`; local truncation or
malformed frames map to `ProtocolViolation`, and transport failures map to `Internal`. Every
failed Blob exchange closes its connection, including rejected metadata operations. Rent a fresh
connection after failure. Missing metadata returns null and deletion of a missing object returns
false; downloading a missing object throws.

The token passed to `DownloadAsync` remains active after that method returns. A canceled `ReadAsync`
token cancels the entire download. Early stream or listing disposal aborts an unfinished exchange.
Server errors and truncation after download startup surface on reads; they remain failures on
subsequent reads and cannot become successful EOF. Bytes already read before a later error are
unverified partial content and must be discarded by the caller.

An interrupted upload before complete reception is rolled back and cannot expose a partial object.
Cancellation or connection loss after the server commits but before its acknowledgement arrives has
an uncertain outcome: the complete object may have been published. The protocol does not provide
exactly-once retry or a way to resolve that acknowledgement race.

See [DESIGN.md](design.md) for queue, pooling, and failure details, and the
[Blob engine wire specification](../assimalign-cohesion-database-blob/design.md#blob-wire-family)
for payload layouts.

## Project references

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.Database.Types` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Client` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Blob.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Connections` | `CohesionProjectReference` |

[Parent: Database](../index.md)

Uploads/downloads can join an open host server transaction; completed uploads then await host
commit for publication. See [host transfer semantics](../../../../database/blob/operations.md#host-transactions).

## Sources

- **Current project boundaries** — `cohesion/resources/Database/README.md`.
- **Build guard** — `cohesion/resources/Database/Directory.Build.targets`.

- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Blob.Client/docs/OVERVIEW.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Blob.Client/src/Assimalign.Cohesion.Database.Blob.Client.csproj`.
