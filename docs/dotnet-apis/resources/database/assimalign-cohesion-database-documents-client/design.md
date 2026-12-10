# Assimalign.Cohesion.Database.Documents.Client design

The client layers OQL and document exchanges over Database.Client's authenticated connection pool.

> **Status:** Implemented. Support covers the documented operations.

## Contract dependencies and client errors

This client references Database.Client, Documents.Protocol, shared Protocol and Types, and Connections,
plus model-neutral Execution. Wire contracts and transferred values use the
`Assimalign.Cohesion.Database.Documents.Protocol` namespace. The client references no engine.
COHDBCLIENT001 rejects engine project references, resolved engine assemblies and engine source imports.

`DocumentClientException` derives directly from `System.Exception` and declares its own
non-null, read-only Diagnostics. Catch this client exception for remote failures; catching
`DatabaseException` no longer handles them. See the [migration guide](../../../../database/model-project-migration.md#remote-failures).

## Ownership and dependencies

Documents.Client owns sealed client, rental, result and exception types. Database.Client owns
dialing, authentication, pool limits, leases and connection reuse. Documents.Protocol owns model codecs;
Protocol owns family-bound framing. The caller supplies an IDuplexConnectionFactory. No runtime
reflection or POCO serializer is used.

Each rental runs one exchange at a time. Requests capture parameters/content before the first await.
Engine queries and client results materialize. The server formatter retains one encoded frame;
TCP backpressure bounds queued output, while InMemory output can queue more bytes if its reader
stops. One value must fit the shared 16 MiB frame limit.

## MERGE and window results

[MERGE](../../../../database/document/language/statements/merge.md) uses the normal Execute exchange. The affected count
sums selected updates, deletes and inserts. RETURNING yields images in selected source order.
A repeated matched target raises CD01046 through DocumentClientException. The rental remains
usable after an automatic statement fails. Framed windows use the same row and column formats
as other SELECT expressions over InMemory and TCP.

## Results and MISSING

QueryAsync returns DocumentResultSet. Lone SELECT *, VALUE and RAW set IsDocumentQuery even for empty results and
retains owned JsonElement values in Documents and the single row cell. Projections use one JSON
Document object per row and header ordinals. MISSING members are omitted, explicit NULL retained.
DocumentRow.SupportsMissing is true; IsMissing separates absence from NULL, while GetValue and
indexers return null for either. Projected numbers are exact Decimal or Int64 according to column
metadata, objects/arrays JsonElement.
Duplicate header names or unknown/duplicate projected members are malformed responses.

VALUE/RAW uses one `value` column. The engine converts top-level MISSING to NULL before DISTINCT,
projected ordering and result counting. InMemory/TCP and embedded byte results agree. GetBytes(0)
for bare rows returns JSON, including quoted strings and `null`; lone star preserves raw stored
bytes. Named strings use unquoted UTF-8 and named NULL/MISSING uses empty memory. SELECT constructors
execute to 256 levels (`CD05015`); DISTINCT ordering outside the projection uses `CD01014`.

ExecuteAsync returns affected count: inserted/deleted document count, zero for DDL, -1 for reads. Collection
operations return names; server-side session-bound collection handles do not cross the wire.
Get returns null for absence, Put returns the new version, Delete returns whether a document was
removed. Expected-version checks retain engine semantics. OQL INSERT is insert-only.

[UPSERT](../../../../database/document/language/statements/upsert.md) uses the same Execute exchange,
returning written-pair count without Document frames when RETURNING is omitted. Existing keys are replaced; repeated input
keys fail CD03012, retaining diagnostics and a reusable connection. Generated INSERT/UPSERT,
constructor and VALUE/RAW bytes use the engine's one RFC 8259 encoder: literal UTF-8 Unicode with
only quotes, backslashes and control characters escaped. Wire framing is unchanged.

## Failures and connection reuse

Without RETURNING, OQL DELETE reports deleted count through Complete, with no Document frames. QueryAsync returns
empty rows/Columns/Documents with AffectedCount set; ExecuteAsync returns the count. Predicate
validation and coded failures retain the existing Failure/reuse contract, including a read-only
system-target refusal followed by a successful zero-match DELETE on the same rental.

Model Failure (72) terminates a rejected statement without Complete, including after partial rows.
The client discards accumulated results and throws DocumentClientException, preserving the protocol
category and DocumentClientException.Diagnostics. A fully decoded Failure leaves the connection available for recovery. In an explicit transaction,
subsequent work reports CD04101 until ROLLBACK; pool return resets failed work before reuse.
Shared Error, invalid order/counts/UTF-8/JSON, truncation, transport loss and unfinished cancellation
discard it. Mutations canceled after publication can have unknown outcomes.

Without RETURNING, OQL UPDATE also uses Complete without Document frames; AffectedCount is the matched count,
including unchanged matches. Every match receives a new version. QueryAsync returns empty Columns,
Documents and rows. SET/UNSET path failures (CD02016), target overlaps (CD01017) and invalid/deep
patched storage JSON (CD02018) have no assigned SQLSTATE and use the same reusable Failure path.
See [UPDATE](../../../../database/document/language/statements/update.md).

Server failure text is bounded to 4096 UTF-16 characters and diagnostics to 256, with explicit
truncation/omission markers. Retained codes/spans stay intact. See the complete
[OQL diagnostic table](../../../../database/document/language/diagnostics.md) for Documents execution codes and
parser codes; all these statement refusals use the same structured Failure carrier.

The [34 scalar functions](../../../../database/document/language/functions/scalar-functions.md)
share embedded execution semantics. COUNT, LENGTH, POSITION, ARRAY_LENGTH and epoch-millisecond
functions decode Int64 columns to long, including metadata on empty grouped results. Mixed numeric
columns promote to Decimal; heterogeneous columns normalize numeric cells to Decimal. Domain errors
such as SQRT(-1) retain CD02019 (no SQLSTATE) through Failure and leave the connection reusable.

Dispose returns a healthy rental once. Abort discards it. Operation registration shares the
wrapper's teardown lock, so repeated disposal cannot return a later rental of the same connection.
Client disposal closes idle sessions and outstanding sessions when they return.

## RETURNING and client compatibility

QueryAsync accepts INSERT/UPSERT/UPDATE/DELETE/MERGE [RETURNING](../../../../database/document/language/clauses/returning.md)
and returns owned rows plus AffectedCount. ExecuteAsync drains the same rows and returns the count.
Completion accepts affected count -1 for reads or a nonnegative count equal to received rows for
RETURNING, including two zeros for no matches. Mismatched counts or values below -1 are protocol
violations. Named projections preserve MISSING by omission; lone star and RAW/VALUE set
IsDocumentQuery, including when empty. Star preserves image bytes; RAW/VALUE normalizes MISSING to null.

There is **no RETURNING capability flag or negotiation**. Older clients that require -1 for every
result header reject the completion with ProtocolViolation and close the connection after an
autocommit write has committed. Retrying reapplies the write: starting at n = 1, `SET n = n + 10`
can commit 11 despite the client error, then commit 21 on retry. In an explicit transaction the
closed session rolls back uncommitted work. Use an updated client for RETURNING; an older client's
protocol error does not mean the autocommit write rolled back.

Projection failures instead occur inside the write transaction, before any result header, and roll
back writes. CD05018 is retained-result budget exhaustion; CD05019 serialized depth beyond 256
including the named wrapper; CD01026 an empty direct-AST output name. They have no SQLSTATE.
DocumentReturningWireTests covers these contracts on InMemory and TCP.

## Text transactions and pool return

[DocumentConnection](document-connection.md#text-transactions) uses ordinary Execute for
BEGIN/START, COMMIT and ROLLBACK. Snapshot is the default; READ COMMITTED is explicit.
Typed CRUD shares the same transaction. Documents negotiates transaction-status: Ready follows
each Execute and Command terminal response, including Failure. CD07002 remains live for
controls without that agreement.

The postamble is exactly I/T/E plus a zero retained-state byte. Documents declares no family
reset statement, so pool return needs only a rollback when active/failed, then Idle with zero
retained state. See [Ready codecs](../assimalign-cohesion-database-protocol/protocol-transaction-status-message.md).

Pool return rolls back active or failed work and requires Idle before reuse. Documents reset
uses Execute 64 with an empty JSON parameter object and Complete 66 with two zero Int64 counts.
A legacy or unnegotiated peer cannot certify reuse and is discarded, as are invalid/missing
status and failed reset.

After Complete, bounded status cleanup ignores caller cancellation. Lost completion or Ready
can still fail COMMIT and leave its outcome unknown to the caller; the client discards the
connection without retrying COMMIT or claiming to undo committed work. The five-second Ready
timeout raises OperationCanceledException independently of the caller token; a close before
Ready raises DocumentClientException with ProtocolViolation.

## Protocol and scope

Shared protocol 2.1 handles startup; the 2.0 major changed Documents projection encoding. Documents
negotiates no core Diagnostics capability and retains its own Failure frame. OQL/CRUD/collections
execute over InMemory and TCP, including text transactions. Remote database lifecycle, replication
and model-specific security policies remain unsupported.

[Assembly](index.md) · [Examples](examples/index.md) · [DocumentProtocol](../assimalign-cohesion-database-documents-protocol/document-protocol.md)

## Result paging

OQL [LIMIT/OFFSET](../../../../database/document/language/clauses/limit-offset.md) uses ordinary JSON
parameters. Complete counts returned Document frames and query AffectedCount stays -1. Empty pages
retain columns, IsDocumentQuery and static function types. Invalid counts preserve CD00007 and
the operand span over InMemory and TCP; the authenticated session remains reusable.

## Array query results

[UNNEST and LEFT UNNEST](../../../../database/document/language/clauses/unnest.md) use the existing
query exchange. With expansion, star returns synthetic whole-document objects keyed by the FROM
alias (or collection name) and array variables. MISSING LEFT bindings are omitted; actual NULL
elements remain null. Without expansion, star retains the stored bytes. Grouped COUNT over
expanded rows retains Int64 metadata and values.

ANY/SOME/EVERY and array IN use the same result encoding. Duplicate parsed binding names retain
CD00010; direct AST duplicate/empty bindings use CD01023. Neither code has an assigned SQLSTATE.
These failures use the existing structured Failure carrier and leave the connection reusable.

## Rental isolation

DocumentConnection wraps a new shared lease for each rental; the pool retains only its internal connector.
Database is captured before return, allowing operation diagnostics to finish after the core lease
is disposed. Ended leases permanently reject execution and report IsOpen false; cleanup cannot
reach another renter. See [DatabaseConnection](../assimalign-cohesion-database-client/database-connection.md)
for disposal, shutdown and SQL/Graph/Documents transaction-status reset.

## Queued terminal errors

Before the next admitted operation writes a request, the shared connector checks buffered input or
a closed transport and consumes a queued terminal Error once. Its original code reaches
DocumentClientException and the connector is discarded. This also applies to streaming startup;
IsOpen continues to describe physical transport health. Unexpected/malformed terminal frames use
ProtocolViolation; clean EOF without an Error remains Internal. Rent-time pings are not implemented.
A clean handshake EOF has its own message naming the startup handshake. See
[shared admission](../assimalign-cohesion-database-client/database-connection.md#queued-terminal-errors)
and [terminal delivery/TLS limits](../assimalign-cohesion-database-protocol/design.md#terminal-delivery-and-frame-writes).

## Aggregate results and refusals

All eleven native aggregate names and ALL/DISTINCT use the existing result exchange. COUNT is
Int64, ARRAY_AGG is Json, Boolean aggregates are Boolean and STDDEV/VARIANCE are Decimal,
including empty-result metadata. ARRAY_AGG retains explicit NULL and skips MISSING. Read-only
aggregate results keep AffectedCount = -1. EXPLAIN lists names and quantifiers without evaluation.

[GROUP AS](../../../../database/document/language/clauses/group-by.md) returns owned JSON wrapper arrays
over InMemory and TCP. CD00012 rejects a missing GROUP BY, CD01030 invalid grouping declarations,
and CD01031 a group array in an aggregate row input. None has an assigned SQLSTATE.

CD00011 identifies parsed scalar/star quantifiers; invalid direct-AST quantifiers instead use
engine-side CD01029. Neither has an assigned SQLSTATE. CD05018 covers retained SELECT sources,
groups (including GROUP AS wrappers/arrays), aggregates, DML pending buffers and RETURNING together,
before result publication. Pending-buffer exhaustion precedes any write. Located aggregate failures
retain their call span. InMemory/TCP refusals preserve the session; explicit transaction failures
require ROLLBACK and undo earlier work in that transaction. No API or protocol version changes.

## Sources

- **Current project boundaries** — `cohesion/resources/Database/README.md`.
- **Build guard** — `cohesion/resources/Database/Directory.Build.targets`.

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/docs/DESIGN.md`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/tests/DocumentClientWireTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/tests/DocumentClientDiagnosticTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/tests/DocumentMergeWireTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/tests/DocumentWindowWireTests.cs`.
