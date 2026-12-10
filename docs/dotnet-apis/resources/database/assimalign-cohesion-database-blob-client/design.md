# Assimalign.Cohesion.Database.Blob.Client design

This page describes the boundaries and implementation shape of `Assimalign.Cohesion.Database.Blob.Client`.

> **Status:** Partial.

## Contract dependencies and client errors

This client references Database.Client, Blob.Protocol, shared Protocol and Types, and Connections. Wire contracts and transferred values use the
`Assimalign.Cohesion.Database.Blob.Protocol` namespace. The client references no engine.
COHDBCLIENT001 rejects engine project references, resolved engine assemblies and engine source imports.

`BlobClientException` derives directly from `System.Exception` and declares its own
non-null, read-only Diagnostics. Catch this client exception for remote failures; catching
`DatabaseException` no longer handles them. See the [migration guide](../../../../database/model-project-migration.md#remote-failures).

## Borrowed wire transaction scopes

Uploads/downloads now join an open host server transaction. Successful borrowed uploads complete
the operation and await host commit for publication; only automatic envelopes are committed or
disposed by the server. Admission refuses an ended captured host with CK04005 instead of silently
starting autocommit. Failed uploads abort the destination operation before buffered disposal,
including protocol failures while the connection is live. Downloads select metadata and content
from one version under Snapshot or READ COMMITTED and release the read hold before completion.
Acknowledgment failures abort the borrowed read operation before disposal. No transaction-control
message or client API is added. See [transfer semantics](../../../../database/blob/operations.md#host-transactions)
and the [savepoint matrix](../assimalign-cohesion-database-transactions/design.md#savepoint-execution-conformance).

## Ownership and family

The typed client binds `Database.Client` to the exact `BlobProtocol.Family` instance.
`BlobClient.ConnectAsync` rents an authenticated shared connection and wraps its lease in
`BlobConnection`. `Database` selection happens in the shared handshake and is immutable; Blob
requests carry container and object names only. The client never chooses a concrete transport and
owns no parallel handshake, frame parser, or connection pool.

The dependency arrows below point from each consuming package to its dependency.

```mermaid
flowchart LR
    Client["Database.Blob.Client"] --> Shared["Database.Client"]
    Client --> Blob["Database.Blob.Protocol"]
    Client --> Connections["Connections abstractions"]
    Client --> Protocol["Database.Protocol"]
    Shared --> Protocol
    Blob --> Protocol
```

| Package | Responsibility |
| --- | --- |
| `Assimalign.Cohesion.Database.Blob.Client` | Typed operation APIs, Blob transfer validation, bounded list materialization, client errors |
| `Assimalign.Cohesion.Database.Client` | Pool leases, transport dialing, startup handshake, framed exchanges, bounded streaming lifetime |
| `Assimalign.Cohesion.Database.Blob.Protocol` | Blob codecs and shared transfer state machine |
| `Assimalign.Cohesion.Database.Protocol` | Family validation, frame envelope, startup and error vocabulary |
| `Assimalign.Cohesion.Connections` | Transport-neutral connection factory |

The public API exposes the sealed `BlobClient` and `BlobConnection` classes, a static client factory,
options, and a typed exception. Blob consumes
the shared streaming exchange contract without changing its own caller-facing connection contract or
its model's wire protocol. Explicit codecs and ordinary generic delegates keep the implementation
compatible with `net10.0` and NativeAOT without reflection. The streaming migration adds no
dependencies or shipped-library `InternalsVisibleTo` grants.

## Upload and atomic publication

Upload sends `Write(container, name, overwrite)` followed by `BlobProtocolTransfer.SendAsync`. The
shared Blob helper sends start metadata, reads one at-most-65,536-byte source chunk, sends it, and
waits for a cumulative acknowledgement before advancing the source. It verifies known length and
finishes with `TransferComplete(actualLength)`. The client then requires a second
`TransferComplete` from the server with the same count to acknowledge the completed upload. The
caller's stream stays open on success, cancellation, and failure.

Acknowledgement of each chunk only establishes destination acceptance. The server verifies transfer
completion and disposes the destination. It commits an automatic upload before acknowledging it.
An upload in an open host transaction waits for host commit to publish. Premature EOF, incorrect
counts, failed source reads, cancellation, or disconnect during reception abort the transaction.
A preexisting blob remains visible until replacement commits; no
partial replacement or partial new blob is readable.

There is no idempotency token or exactly-once claim. If the client sends completion and then loses
the connection or is canceled, the server may already have committed the complete blob. A failed
client call alone cannot distinguish that outcome from an aborted upload. Successful return is
stronger: it confirms receipt of the matching upload acknowledgement.

## Streaming downloads and bounded memory

The download exchange derives from `DatabaseStreamingExchange`. Its `OpenCoreAsync` override sends the Blob read request
and validates `TransferStart`; `DownloadAsync` returns only after that validation, so errors before
startup fail the method itself. Its `CopyToCoreAsync` override passes the metadata, frame adapters, and
borrowed destination stream to `BlobProtocolTransfer.ReceiveAsync`, which verifies chunks, counts,
acknowledgements, and terminal completion. This is Blob-specific wire work. The shared client runs
the producer and owns the content stream and its lifetime. `BlobDownloadStream` is only an exception
facade over that shared stream.

The shared content stream reads from a single-slot bounded queue. The shared destination adapter
copies received content into entries no larger than 65,536 bytes because incoming frame payload
ownership belongs to the frame reader. Once the queue fills, destination writes wait for consumer
progress, which also stops further protocol acknowledgements. Content memory is bounded by the
consumer's current chunk, one queued chunk, a pending destination chunk, and a fixed number of
frame/source buffers, independent of object length. Caller-controlled read/copy buffers are
additional. The server must use file-backed storage for objects larger than its heap; an in-memory
engine necessarily retains its stored content.

The sequence shows when streaming may return to the caller while the shared exchange stays active.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Blob client
    participant E as Shared exchange
    participant S as Blob server
    A->>C: DownloadAsync
    C->>E: ExecuteStreamingAsync
    E->>S: Read
    S-->>E: TransferStart
    E-->>C: Shared stream after startup validation
    C-->>A: Stream
    loop Bounded content flow
        S-->>E: Chunk
        E->>E: Await bounded destination write
        A->>E: ReadAsync through Blob facade
        E-->>S: ChunkAcknowledgement
    end
    S-->>E: TransferComplete
    E-->>A: EOF after verified completion and queued content
```

The shared producer records failure independently of queue completion. Reads consult that sticky
failure before returning content and before returning EOF. Queue exhaustion alone never means
success: EOF requires verified protocol completion. A server error, connection truncation, or
invalid count throws `BlobClientException`, even if earlier reads yielded valid chunks. Subsequent
reads continue to throw. Consumers must discard partial destination content if a copy fails. Streams
are read-only, sequential, and reject simultaneous reads; length and seek are unsupported even when
the server declared a length.

## Cancellation, disposal, and pooled leases

Each connection allows only one exchange. Starting another while one is active fails promptly with
`InvalidOperationException`. Downloads call `DatabaseConnection.ExecuteStreamingAsync`, so a
healthy typed connection retains its caller-owned shared pool lease until connection disposal; a
background producer cannot accidentally return that lease while using frames. Normal verified
completion releases the operation slot, even if some verified bytes remain in the download's bounded
local queue. `Dispose` downloads before starting subsequent work.

The download-start token remains active on the returned stream. Disposing the connection cancels and
joins an active producer. A token passed to any asynchronous read cancels the whole transfer,
including a producer blocked on a full queue or awaiting a wire frame. Synchronous or asynchronous
stream disposal cancels an unfinished producer, waits for its completion and connection teardown,
and discards remaining queued bytes. It suppresses already-recorded transfer failures; reads are the
error surface. Disposing a fully completed stream leaves the connection healthy. Connection disposal
cancels and joins any current operation before returning its lease. Disposing a pooled client
follows the shared ownership rule: dispose rented connections first.

Cancellation surfaces as `OperationCanceledException`. Failed source streams may also propagate
their own exception types; transport-style failures are translated by the shared client. After any
failed exchange, the client immediately returns its invalidated rental so transport closure wakes
the server and causes unfinished uploads to roll back. No retry or resume occurs.

## Errors and metadata operations

A model reader adapter recognizes shared `Error` frames and throws `DatabaseClientException` with
their original code and message before `BlobProtocolTransfer` can collapse them into
`ProtocolException`. Preserving diagnostics at that helper boundary remains necessary, but the
adapter no longer changes the exception type to force pool invalidation. The shared pool uses the
exchange's completion evidence instead of inspecting the error code. Blob failures never certify
that the session is reusable: every Blob server error terminates its session, and an abandoned
transfer may retain unread frames.

The typed operation boundary and the download stream facade translate shared client errors to
`BlobClientException` only after shared health processing. This retains the existing Blob error
surface, original wire code, and sticky read failures. Ordinary Blob operations also retain their
frame-only adapters for completed transport pipes that report `InvalidOperationException`: these
preserve existing Blob upload and metadata diagnostics without changing SQL or `Key`-Value transport
behavior. Downloads use the shared streaming frame adapters for that normalization. These adapters
do not control connection health or intercept errors from caller-owned streams. Blob-specific
codecs, transfer validation, chunk and upload acknowledgements, metadata shapes, and
typed exception mapping remain in Blob; producer coordination, content buffering, cancellation, and
connection release belong to the shared client.

`Delete` accepts only an operation completion count of zero or one. Properties accepts a single
matching item followed by completion(1), or completion(0) for absence. Listings yield metadata
through another one-slot queue, validating prefix membership and the final item count. Early
enumeration disposal cancels the producer and invalidates an unfinished exchange. The metadata
protocol has no per-item acknowledgement; this client bounds its own queue, but a transport without
backpressure may buffer an entire listing. Blob content retains its explicit one-chunk
acknowledgement window regardless of transport behavior.

Every server error, including ordinary missing-container or overwrite rejection, closes the
connection. Rent another connection to continue. Missing blob properties and deletion misses are
normal null/false results; downloading a missing blob is an error. Local malformed frames, ordering
mistakes, and truncation map to `ProtocolViolation`; transport failures map to `Internal`.
Deadline behavior comes from supplied cancellation tokens and server lifecycle options.

## Scope and verification

This package does not provision databases or containers, expose SQL commands, multiplex requests,
retry operations, resume content, introduce transport-specific convenience APIs, or expose a
buffered byte-array content API. Tests use `Connections.InMemory`, including nonseekable content,
interrupted uploads, cancellation in both directions, server errors, scoping, pooling, and a
file-backed transfer materially larger than a child process's managed heap.

The shared streaming contract also supports test-level consumers from a second model, so future
Documents and Graph clients can supply their own startup and content protocol without copying Blob's
former queue, producer, cancellation, or rental-release machinery. Listings remain a Blob-owned
bounded typed enumeration: they produce metadata items rather than a content stream and validate
Blob-specific prefix and item-count rules.

## Duplex transport composition

`ConnectionFactory` accepts `IDuplexConnectionFactory`. The shared client reads and writes
framed bytes through the returned `IDuplexConnection`; the common `IConnection` root carries
identity, features and lifecycle only. TCP, InMemory and TLS-layered duplex factories satisfy
this contract. The pool owns each established connection and disposes it when discarded or
when the pool closes; transport disposal has signaled `ConnectionClosed` before it completes.

### Breaking changes from 10.0.0-preview.1 (#1459)

`BlobClientOptions.ConnectionFactory` changes from `IConnectionFactory?` to
`IDuplexConnectionFactory?`. Changing the property's getter and setter signatures breaks
preview.1 binaries and source that supplies a factory typed only as `IConnectionFactory`.
This preview break is accepted under owner decisions 15 and 58. Rebuild consumers and use
`IDuplexConnectionFactory` for factory variables and custom implementations. Custom factories
can derive from `DuplexConnectionFactory`, implement `ConnectCoreAsync` returning
`ValueTask<IDuplexConnection>`, and produce a `DuplexConnection` implementation. Built-in TCP,
InMemory and TLS-layered duplex factories already satisfy the new contract. Database wire
framing, handshake and model messages are unchanged.

## Declared dependencies

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.Database.Types` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Client` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Blob.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Connections` | `CohesionProjectReference` |

[Assembly overview](index.md) · [Examples](examples/index.md)

## Rental isolation

BlobConnection wraps a new shared lease for each rental; the pool retains only its internal connector.
Database is captured before return, allowing operation diagnostics to finish after the core lease
is disposed. Ended leases permanently reject execution and report IsOpen false; cleanup cannot
reach another renter. See [DatabaseConnection](../assimalign-cohesion-database-client/database-connection.md)
for disposal, shutdown and SQL/Graph transaction-status reset.

## Queued terminal errors

Before the next admitted operation writes a request, the shared connector checks buffered input or
a closed transport and consumes a queued terminal Error once. Its original code reaches
BlobClientException and the connector is discarded. This also applies to streaming startup;
IsOpen continues to describe physical transport health. Unexpected/malformed terminal frames use
ProtocolViolation; clean EOF without an Error remains Internal. Rent-time pings are not implemented.
A clean handshake EOF has its own message naming the startup handshake. See
[shared admission](../assimalign-cohesion-database-client/database-connection.md#queued-terminal-errors)
and [terminal delivery/TLS limits](../assimalign-cohesion-database-protocol/design.md#terminal-delivery-and-frame-writes).

## Sources

- **Borrowed transfers and savepoints** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Blob.Client/tests/BorrowedTransferWireTests.cs`, `SavepointAdapterWireTests.cs` and `BlobTransactionFailureWireTests.cs` in the same directory.

- **Current project boundaries** — `cohesion/resources/Database/README.md`.
- **Build guard** — `cohesion/resources/Database/Directory.Build.targets`.

- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Blob.Client/docs/DESIGN.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Blob.Client/src/Assimalign.Cohesion.Database.Blob.Client.csproj`.
