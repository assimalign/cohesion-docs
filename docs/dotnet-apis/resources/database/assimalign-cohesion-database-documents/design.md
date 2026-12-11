# Assimalign.Cohesion.Database.Documents design

This page describes the boundaries and implementation shape of `Assimalign.Cohesion.Database.Documents`.

> **Status:** Partial.

## Compound query values

UNION, INTERSECT and EXCEPT, including ALL, consume the closed
[query-expression family](../assimalign-cohesion-database-documents-language/oql-query-expression.md).
UNION uses structural DISTINCT equality and retains the first representative; UNION ALL streams
operand rows. INTERSECT ALL keeps min(m,n) and EXCEPT ALL max(m-n,0) occurrences; distinct forms
keep the first qualifying left representative. Both read the right input first and retain keys
and counts, even when the left is empty; LIMIT 0 skips both. EXCEPT ALL discards successive
matched left occurrences and retains later unmatched ones in left order.
Headers are planned as value, matching named columns or whole-document Json.
Compound ordering binds result members and reports CD01037 for all-RAW/VALUE ordering and CD01038
for unbound members, META or star. Enclosing aliases cannot fill absent result members.
Compound sorting, distinct keys, right-side multiset keys/counters and output share the memory
grant; row/equality/sort work shares the work grant. Fixed-type unordered pages stop when complete;
dynamic headers inspect pre-page values. LIMIT 0 does not open sources. EXPLAIN remains nonexecuting.
Compounds execute in expression subqueries, derived FROM, INSERT/UPSERT SELECT and correlated
operands. Whole-document cells pass directly as array elements or derived rows; caching requires
all operands to be uncorrelated and cacheable. Subqueries in compound ORDER BY remain CK00001.
Planning, EXPLAIN or evaluation stack exhaustion reports CD05021 while preserving the session,
including over TCP. No catalog or wire format changes.
See [SELECT](../../../../database/document/language/statements/select.md#set-operations).

## Model component boundaries

Catalog, Storage and the empty Security satellite are now part of `Assimalign.Cohesion.Database.Documents`.
Public Catalog and Storage types retain their namespaces and members; they ship in the model
assembly and NuGet package. Replace satellite references with the model package and recompile.
Assembly-qualified type names change, with no compatibility assembly or type forwarders.

The direction is engine → Catalog → Storage → shared kernel. Public component types live in
`src/Catalog/` and `src/Storage/`; internal types live in `src/Internal/Catalog/`
and `src/Internal/Storage/`. Engine persistence strategies and catalog-aware codecs belong
in `src/Internal/Engine/Storage/`. Transaction record-space adapters belong to Storage.

Roslyn architecture tests check actual compiler inputs and resolved symbols: Storage cannot use
Catalog or engine types; Catalog cannot use engine types. Storage permits shared Storage,
Transactions and Indexing plus the BCL reference pack. Catalog additionally permits the
area root and Types. Protocol, Language, Schema and Connections are disallowed in both constrained
layers; engine code has no external assembly restriction.

Wire messages, codecs and transfer values now belong to [Documents.Protocol](../assimalign-cohesion-database-documents-protocol/index.md).
Engine and client reference those same contracts. Moved wire types change namespace as well as
assembly identity; update their imports. Wire and disk formats are unchanged.

## String comparison and collation (#1025)

Documents remains ordinal-only. OQL string predicates, ordering, grouping, and distinct comparisons
use case-sensitive .NET ordinal (UTF-16 code-unit) order. String index keys encode that same order,
including supplementary characters; they do not inherit SQL's UTF-8 collation transforms. Collection
names, document IDs, JSON property names, and prefix listings are also ordinal and case-sensitive.
Administrative database lookup remains ordinal-ignore-case. SQL database defaults, column
collations, and expression `COLLATE` have no effect on this model. Configurable document collation
is deferred; stored text retains its original form.

## Intent and composition

Documents combines the Blob engine's lifecycle, session transaction, worker, and stamped chunk
discipline with SQL's parse, logical planning, physical planning, and execution split. `Storage`,
journaling, paging, locks, MVCC, and B+Tree algorithms belong to the shared kernel. No kernel
contract or existing public interface was widened. The model adds internal implementations of the
frozen document contracts.

Every OQL statement flows through these stages. Catalog metadata informs query access-path selection
and index-DDL planning; `SELECT`, `CREATE INDEX`, and `DROP INDEX` all reach the same plan
executor rather than an index-management side channel.

```mermaid
flowchart TD
    Text["OQL text"] --> Parse["OqlQueryParser and profile"]
    Parse --> Ast["OqlQueryStatement and diagnostics"]
    Ast --> Logical["Query semantics or index-DDL validation"]
    Logical --> Physical["DocumentPlanner access path or catalog operation"]
    Catalog["Collection and index catalog"] --> Physical
    Physical --> Execute["DocumentPlanExecutor"]
    Data["Snapshot-visible documents"] --> Execute
    Execute --> Result["Query rows or DDL command result"]
```

| Component or assembly | Responsibility |
| --- | --- |
| `Database.Documents` | Engine, bound sessions, CRUD, OQL query/index-DDL plans and execution, server and builder extension |
| `Database.Documents.Language` | Profile, parser, AST, stable diagnostic locations |
| Catalog component in `Database.Documents` | Versioned collection/document/index metadata and transactional index maintenance |
| Storage component in `Database.Documents` | Explicit JSON validation, stamped metadata/chunk records, kernel record-space adapter |
| `Database` and child roots | Shared contracts, transaction coordinator, lock manager, WAL, pages, B+Tree |

The engine references Documents.Language, Documents.Protocol and the Database root. Its Catalog
component uses Documents Storage and shared indexing/transactions, never engine types. There are no Hosting or
ApplicationModel references.

## Sessions and authority

Explicit commit and rollback observe cancellation only before their end starts, leaving the
transaction usable when canceled then. A started commit ignores caller cancellation and returns
the real append/durability outcome. Automatic commit takes over without the caller token after
execution completes. Execution and lock waits remain cancellable; a dead wire connection can
still lose the result. See [the shared boundary](../assimalign-cohesion-database-transactions/transaction-coordinator.md#commit-and-rollback).

The database's direct collection methods run automatic transactions. Methods called through
`session.Database` use that session's active transaction. OQL statements execute through the session
and therefore use its active transaction or an automatic statement transaction. Collection CRUD
always takes a session; a collection rejects sessions from another database. A handle obtained
through a session remains bound to that specific session and fails once it closes. Collection names
are database-local, case-sensitive names; OQL has one collection source and no database
qualification or server commands. The inherited `IDatabase.Engine` lifecycle reference remains the
frozen root API; executing OQL or CRUD never interprets it as session authority over other
databases.

Each statement uses one `ITransactionContext`. Automatic operations commit on success and roll back
on failure. Explicit transaction operations leave commit to the caller; a failing operation rolls
back the whole explicit transaction. Snapshot isolation fixes the read horizon at transaction start.
ReadCommitted captures one statement snapshot and pins its retention horizon for the statement.
Serializable is rejected rather than silently weakened.

The shared lock manager serializes writers per logical database. Before changing a document,
collection, or index, the operation compares its snapshot with the latest state under that lock. An
intervening change raises `DatabaseTransactionAbortedException`. Reads stay snapshot based. Catalog
and index writes use the same logical context as content chunks; rollback and crash recovery cannot
publish a partial document.

Collections created by these APIs have `DatabaseObjectOwner.Adhoc`. A collection directly marked
`Schema` refuses `DROP COLLECTION`, `CREATE INDEX`, and `DROP INDEX`, with
`DatabaseObjectLockedException` naming the collection, owning schema, and requested operation.
`Document` contents remain mutable. There is no compiled-schema provisioning authority in this engine.

## OQL query and DDL semantics

### SQL++ scalar functions

The parser, profile and evaluator share [OqlFunctions](../assimalign-cohesion-database-documents-language/oql-functions.md),
with 34 scalar functions alongside META and eleven native aggregate names. See the [scalar reference](../../../../database/document/language/functions/scalar-functions.md)
for signatures, examples and NULL/MISSING rules. Calls validate every argument/context before reads;
lazy conditionals evaluate only through their selected argument. Functions are not index seek bounds.
String indexing counts code points. Constructed strings/work buffers cap at 1,048,576 UTF-16 units.
ROUND uses exact digits once, including at negative scales. SQRT and fractional POWER calculate in
double and convert through round-trip text to Decimal. Function domain failures use CD02019
(no assigned SQLSTATE); overflow/string limits use CD02007 (22003).

Each explicit transaction captures one UTC clock instant, reused by NOW_STR/NOW_MILLIS across
statements; autocommit captures one per statement. Strings use yyyy-MM-ddTHH:mm:ss.fffZ.
COUNT, LENGTH, POSITION, ARRAY_LENGTH and epoch-millisecond calls use Int64/long, including
empty grouped metadata and wire results. Mixed numeric columns promote to Decimal; heterogeneous
columns normalize numeric cells to Decimal for embedded/client agreement.

### Catalog introspection

Collections are already discoverable through `GetCollectionsAsync` and `GetCollectionAsync`. OQL
adds only the catalog facts those handles do not expose, through two virtual document collections:

| Source | `Document` properties | Cardinality |
| --- | --- | --- |
| `COHESION_SCHEMA.INDEXES` | `COLLECTION_CATALOG`, `COLLECTION_NAME`, `INDEX_NAME`, `PATH`, `PATHS`, `IS_UNIQUE` | One document per visible definition; PATHS renders ordered scalar/array keys and PATH its first key; array keys use canonical v and a quoted source root; IS_UNIQUE is the actual flag |
| `COHESION_SCHEMA.OBJECT_OWNERSHIP` | `COLLECTION_CATALOG`, `COLLECTION_NAME`, `OBJECT_TYPE`, `OBJECT_NAME`, `OWNER`, `OWNING_SCHEMA` | One document per visible collection; `OBJECT_TYPE` is `COLLECTION` |

`COLLECTION_CATALOG` is the bound database name. `OWNER` preserves SQL's `Adhoc` and `Schema`
values; `OWNING_SCHEMA` is the schema name or JSON null. Documents enforces ownership on the
collection: index DDL checks that collection's owner. The index metadata has no independent
ownership, so the ownership source reports collections and does not invent an index owner. `Index`
paths retain the catalog's canonical document-path spelling; physical generation IDs and B+Tree
pages remain internal. There is no collection schema or inferred document-field catalog.

The sources are document shaped: `SELECT *` returns one JSON document per entry, and ordinary
projection, aliases, parameters, filtering, grouping, aggregates, and ordering use the same
evaluator as stored documents. `For` example:

```sql
SELECT INDEX_NAME, PATH FROM COHESION_SCHEMA.INDEXES
WHERE COLLECTION_NAME = 'items' ORDER BY INDEX_NAME

SELECT OBJECT_NAME, OWNER, OWNING_SCHEMA
FROM COHESION_SCHEMA.OBJECT_OWNERSHIP
```

This follows the existing choice to put document index DDL in OQL and keeps the frozen database
interface unchanged. The system-source names are case-insensitive; their JSON property names are
case-sensitive, as with all document paths. Only the reserved `COHESION_SCHEMA` qualifier is
accepted: it names a source in the session's database, never another database. Ordinary
`other.items` remains invalid. Quoting the entire system-source name also identifies the same
reserved source.

Every query computes documents directly from the same transaction catalog snapshot used by the
statement. Snapshot transactions retain their read horizon, while own uncommitted catalog writes are
visible. Subsequent statements observe committed catalog changes according to their isolation level.
No metadata copy, content record, or synthetic collection is stored, and existing collection listing
stays unchanged.

The sources are read-only. `CREATE INDEX` and `DROP INDEX` targeting either source, and
`CreateCollectionAsync` or `DropCollectionAsync` using either reserved name, throw
`DatabaseException` with `System collection '<canonical source>' is read-only.` before ordinary
catalog lookup or mutation with CD04004. OQL INSERT, UPSERT, UPDATE and DELETE execute for stored collections; system targets use CD04004. Virtual sources do not provide
mutable `IDocumentCollection` handles.

### Stored document queries

The supported clause matrix lives in the language package's
[DESIGN.md](../assimalign-cohesion-database-documents-language/design.md) . SELECT, FROM, WHERE,
GROUP BY, HAVING, ORDER BY, LIMIT/OFFSET, INSERT, UPSERT, UPDATE, DELETE, EXPLAIN, collection and index DDL execute. Nested queries
and database administration statements are rejected with
`CK00001`. The parser advertises only clauses this executor supports. AST diagnostics are checked
both for text requests and directly constructed requests.

Projection supports whole documents, nested field paths, zero-based array element paths, literals,
parameters, arithmetic, and aggregates. `SELECT *` returns one `document` column containing the
entire JSON value. Objects and arrays remain `JsonElement` values; scalars become null, Boolean,
decimal, or string. Mixed-type columns advertise `DatabaseType.Null` as unknown rather than guessing
a schema. An explicit alias resolves duplicate projected column names; otherwise they fail. No POCO
reflection, schema inference, or runtime code generation is involved. Query JSON parsing uses the
same 128-level nesting limit as storage validation and index extraction, so every accepted document
can be queried at its stored depth.

SELECT supports ALL/DISTINCT and VALUE/RAW through [OqlSelectExpression](../assimalign-cohesion-database-documents-language/oql-select-expression.md).
VALUE/RAW produces one bare `value` column and normalizes a root MISSING to NULL before DISTINCT,
projected ordering and completion counting. Named projections omit MISSING object members; array
elements become JSON null. DISTINCT uses grouping's structural collation, retains the first value,
and runs after projection and before ordering. Ordering outside the projection after alias rewriting
is `CD01014` (no SQLSTATE). SELECT constructors allow 256 result levels, including nested
parameters/stored values and a named wrapper; exceeding this is `CD05015` at the constructor
(no SQLSTATE). INSERT retains its 128-level JSON limit and `CD02008`.

The internal DocumentRowWriter maps every result to one JSON value on every transport: named lists
become objects, VALUE/RAW stays bare, mixed star becomes a `document` member and lone star preserves
stored bytes through DISTINCT and ordering. Bare GetBytes(0) returns JSON bytes, named strings
unquoted UTF-8 and named NULL/MISSING empty memory. See [SELECT](../../../../database/document/language/statements/select.md).

Absent fields, incompatible traversal, navigation through NULL and out-of-range indices produce
MISSING. NULL and MISSING have separate grouping and presence tests. WHERE/HAVING use the common
SQL++ truth conversion, retaining nonzero numbers and nonempty values as TRUE. Equality compares scalar values and structurally
compares arrays/objects. Range predicates compare only values of the same scalar kind. Arithmetic
requires decimal operands; invalid numeric input and division by zero fail explicitly.

COUNT(*) counts input rows, including expanded UNNEST rows; expression aggregates skip both NULL and MISSING. COUNT(expression) counts present nonnull values. SUM and AVG require numeric
nonnull inputs. SUM, AVG, MIN, and MAX over no nonnull inputs return null; COUNT returns zero.
Ungrouped aggregate queries yield a single group even for an empty source. Outside aggregate calls,
grouped projection, HAVING, and ORDER BY expressions must be a group key or an expression built from
group keys and constants. `Group`-key binding compares expression structure, preserves literal scalar
types, and treats qualified and unqualified paths to the same iteration variable as equivalent.
`Group` values compare structurally.

Results are deterministic. A scan and an index seek both establish ordinal document-ID order before
filtering and projection. GROUP BY uses the total order MISSING, NULL, Boolean, decimal, ordinal string,
array, object. Arrays compare element by element; objects compare property names in ordinal order
and their values. ORDER BY accepts source expressions or a standalone explicit projection alias;
alias names take precedence over source fields for that standalone form. It compares its expressions
and preserves the established order for ties. This baseline makes identical data and queries return
identical sequences across access paths. Query results are materialized and own their JSON values;
they do not retain a transaction or borrowed storage memory after execution.

GROUP AS arrays contain FROM/UNNEST bindings and explicit group-term aliases, omitting MISSING
and retaining NULL. Empty grouped input yields zero groups; array element order is unspecified.
See [GROUP BY](../../../../database/document/language/clauses/group-by.md) for post-group scope
and diagnostic rules, and [OqlSelectExpression](../assimalign-cohesion-database-documents-language/oql-select-expression.md)
for the public metadata.

## Result paging

[OqlSelectExpression](../assimalign-cohesion-database-documents-language/oql-select-expression.md)
carries Limit and Offset. Planning checks nonnegative Int64 counts before collection lookup,
including EXPLAIN/direct AST calls. Invalid counts, including NULL, use CD00007; missing parameters
retain CD01005. Ordinary stored-source paging runs after HAVING, DISTINCT, ORDER BY and column-type
inference. LIMIT 0 instead validates statically then returns planned metadata without execution.
Simple derived/expression sources page before projection and infer dynamic types over the selected
page. Empty pages retain metadata, query AffectedCount stays -1, and INSERT/UPSERT SELECT consumes
only the page.

## `Index` planning and writes

`CREATE [UNIQUE] INDEX [IF NOT EXISTS] <index-name> ON <collection> (<path>, ...)` and
`DROP INDEX [IF EXISTS] <index-name> ON <collection>`
are OQL statements. `DocumentPlanner` binds them to catalog-operation plans and
`DocumentPlanExecutor` executes those plans under the statement's `ITransactionContext`. This
replaces the former extension-member entry point and leaves the frozen `IDocumentDatabase` member
list unchanged; there is no runtime switch on internal database implementations.

The create path uses the same segment grammar as a WHERE path, including nested object fields, array
subscripts, and bracket-string property names. Planning converts those segments to the catalog's
lossless canonical path without changing their case or treating a property name's punctuation as
structure.

The executor takes the logical database's exclusive writer lock, enforces schema ownership using the
specific `CREATE INDEX` or `DROP INDEX` operation name, and delegates the transactional catalog/tree
work to Documents.Catalog. The catalog owns index definitions and maintains shared B+Trees during
every Put/`Delete` and collection drop. `Index` creation populates existing documents in its
transaction; queries never lazily build trees. Dropping an index removes its visible definition in
the same transaction, so subsequent physical plans stop selecting it while older snapshots retain
their defined visibility.

Successful index DDL returns a command `DatabaseResult` with `Success` status and an affected count of
zero; index definition changes are not document-row mutations.

The physical planner uses applicable equality/range predicates on indexed paths, including parameter
values, reversed operands, and conjunctive bounds. Bounded snapshot-visible probes rank candidate costs first; ties use longest leading equality prefix,
then a range on the next path, then UNIQUE, then ordinal index name. A non-leading-only bound scans. The executor reapplies the full predicate to candidates, preserving mixed-shape
semantics. See the [catalog design](catalog-design.md) for
composite key collation, NULL/MISSING rules, visibility filtering and restart recovery. Index
records use v4; v1/v2/v3 indexes are refused with CD06105 before recovery writes, with a recreate remedy and no upgrade.
UNIQUE keys containing NULL/MISSING do not conflict. Duplicate valued scalar keys use
DocumentConstraintViolationException/CD03020 (23505); array/object components use CD02021.
Direct path counts outside 1..32 use CD03022. Constraints are immediate per row; failed explicit
transactions require RollbackAsync. Conditional CREATE keeps any same-named definition; conditional
DROP ignores an absent index. Snapshot conflicts precede no-ops; an existing schema-owned index
still refuses DROP. See [CREATE INDEX](../../../../database/document/language/statements/create-index.md).

## Typed array index postings

OQL now admits [INCLUDE MISSING](../../../../database/document/language/statements/create-index.md#include-missing)
on the leading scalar key, using the existing v4 catalog flag. Catalog PATH/PATHS[0] render the
suffix, and INCLUDE_MISSING exposes its Boolean value. [EXPLAIN ordering eligibility](../../../../database/document/language/statements/explain.md#index-ordering-eligibility)
reports conservative per-index proofs, direction and fallback reasons, including bounded complex-tag
probes. Eligible scalar indexes now supply forward/reverse execution order and report
`consumed=True; sort=elided`. The cursor completes each equal-ORDER-BY-prefix bucket, repairs
ties into ascending document identity order and applies the full residual predicate. Fixed-type
projections permit early LIMIT/OFFSET termination; inferred types read all matches. Bucket keys,
identities and metadata share StatementMemoryBudget (CD05018). Intersections and other rejected
shapes retain sorting. See [ORDER BY](../../../../database/document/language/clauses/order-by.md#index-order-and-paging).

[DocumentIndexKey](document-index-key.md) adds a typed DISTINCT array projection, optionally
filtered by a bounded [DocumentIndexPredicate](document-index-predicate.md). One array key may
appear at any compound position. Qualifying scalar values deduplicate per document version;
NULL posts, while MISSING and complex element projections do not. Empty/filtered arrays have no
postings. All WHEN conjuncts apply to the same element. Search deduplicates document candidates;
the original array and full residual predicate remain necessary for query semantics.

Metadata persists Keys and IncludeMissing; Paths/Path remain scalar-only and are empty for array
indexes. Multiple array keys, UNIQUE array indexes and IncludeMissing with a leading array key
use CD03025. Definition records above 8,092 bytes use CD03026 before extraction/tree creation.
A vector constant in a typed predicate raises `DocumentCatalogException` with `CD02008`.
Other unsupported constants (including Single/Double) and trees above 32 levels/128 nodes
throw ArgumentException. OQL DISTINCT ARRAY DDL and ANY/UNNEST access planning execute; see
[CREATE INDEX](../../../../database/document/language/statements/create-index.md).

OQL array DDL validates before catalog mutation: CD01028 for a projection/WHEN path outside
its variable, CD02027 for an unsupported scalar constant, CD03027 for an excluded expression,
and CD03028 for WHEN above 32 levels/128 nodes. These located diagnostics have no SQLSTATE.
[Array access](../../../../database/document/language/statements/create-index.md#array-access-and-fetch-bounds)
deduplicates document candidates, reapplies the complete residual and retains UNNEST multiplicity.

## Data mutation and serialization semantics

OQL INSERT provides insert-only VALUES/SELECT writes with duplicate-key diagnostics. The collection API
provides deterministic mutation semantics: Put replaces the complete JSON value by ordinal identity,
`Delete` removes that identity, and each operation either completes in its transaction or rolls back.
Put captures caller memory before awaiting and returns a new version. An optional expected version
must match an existing visible document; mismatch fails. Versions use the durable kernel sequence
allocator, are strictly increasing for successful writes, and may have gaps. `Delete`/reinsert and
restart never reuse an old version.

[OQL DELETE](../../../../database/document/language/statements/delete.md) chooses the same scan/seek
as a SELECT filter, reapplies its full predicate and collects matching snapshot identities before
the first write. META remains a residual filter. The shared delete primitive checks writer and
snapshot conflicts, tombstones content and removes catalog/index entries in one transaction.
Rollback restores both documents and index visibility; older snapshots can still read deleted
documents. A later conflict rolls back earlier deletions; failure in an explicit transaction aborts
all its work. No WHERE deletes every document while retaining the collection and index definitions.
Schema ownership permits content deletion, system sources use CD04004 and absent targets CD01002.
Without RETURNING, success reports deleted count with no Document frames. No format or protocol version changes.

Nested objects, arrays, and scalar roots are accepted. JSON validation and exact byte-preservation
rules are specified in the
[storage format](storage-design.md) . Adding/removing
fields and changing a scalar's type are supported complete-document replacements. They need no
compiled schema migration and update indexes in the same transaction. The new shape can change
predicate membership and projection types by the explicit mixed-shape rules above.

## Partial updates

[OQL UPDATE](../../../../database/document/language/statements/update.md) freezes candidates and every
SET value from the statement snapshot before writing. It reapplies the full filter after any index
seek. SET/UNSET changes content, versions and indexes atomically; failure rolls back the statement or
aborts the entire explicit transaction. Every match gets a higher version, including an unchanged
match. Without RETURNING, completion reports the matched count without Document frames. EXPLAIN adds an Update root
and scan/seek child. No storage or protocol version changes.

Untouched property names and values retain their original UTF-8 bytes. Whitespace around rewritten
container members can normalize; surviving members keep order and new members append in target
order. Missing objects can be created for SET. Every index requires an existing in-range array,
including removal paths beneath missing members. UNSET of an absent member is a no-op; UNSET cannot
end in an index. SET-to-MISSING removes object members or writes null to existing array elements.
CD02016 identifies invalid targets/shapes, CD01017 normalized duplicate/prefix overlaps and
CD02018 invalid stored JSON or a patched depth beyond 128. No SQLSTATE is assigned to these codes.

## Lifecycle and durability

`DocumentDatabaseEngine.Create` starts four engine-owned workers: checkpoint, write-ahead-log flush,
dirty-page write-back, and MVCC version purge. `Workers` exposes them through the existing engine
contract. The observable state is Running, Faulted while a worker retains a reported failure, and
Disposed after close. Disposal is idempotent: stop/join workers, dispose coordinators (rolling back
open transactions), then durably flush and close each storage file set. Close errors are aggregated
after attempting every database.

File-backed databases have `document.dat`, `document.log`, and `document.bak` under one validated
database-name directory. `Open` performs kernel WAL replay with its checkpoint deferred, scrubs
uncommitted record writers and index changes, and then completes the recovery checkpoint. Both
synchronous and grouped durability acknowledge commits only after the journal is durable.
Memory-backed databases use the identical storage/transaction implementation over in-memory streams.

### Version purge refusals

A refusal against the same blocker is reported once after at least three actual attempts spanning
FailureBackoff (one second) on the engine clock. Not-due calls do not count; a changed blocker or
completed work resets the episode, while unrelated writes/WAL activity do not. Close, drop or
replacement ends it. A busy full pass retries after FailureBackoff. The report sets worker Fault
and engine Faulted but keeps clients served: HasFailingWorker remains false for the observation,
and it contributes neither offline time nor minimum-pass count. Completion clears the fault when
no other failure remains. ForeignStorage refusals report immediately as operational failures;
the checkpointer and statement-deferred checkpoint hand-off use the same distinction. See
[shared reporting](../assimalign-cohesion-database/design.md#worker-failure-reporting).

If catalog history maintenance also fails after purge failed, the original purge exception escapes
unchanged, with the maintenance error in Data["HistoryMaintenanceFailure"]. Busy, cancellation and
disposal keep their classifications; maintenance failure alone propagates normally. This preservation
excludes OutOfMemoryException, which propagates without further maintenance when purge raises it. See
[catalog maintenance](catalog-design.md#bounded-version-history).
Evidence: `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/VersionPurgeRefusalTests.cs`
and `tests/Catalog/DocumentCatalogTests.MaintenanceFailures.cs` in the same project.

## Limits and verification

The current engine materializes query inputs/results and whole JSON values in managed memory. Chunk
persistence handles documents larger than a page but does not promise a bounded heap independent of
document/query size. `Database`-wide writer locking is conservative; there is no query-cost statistics
model or external sort. Key joins and correlated/DML subqueries execute. Uncorrelated
[expression subqueries](../../../../database/document/language/expressions/subqueries.md) and EXISTS execute. Document server/client and hosting composition execute;
replication and model-specific security remain outside this surface.

Co-located tests cover nested/mixed JSON, expected-version writes, explicit commit and rollback,
both isolation levels, cross-database/session guards, direct-marked schema ownership,
indexed-versus-scanned queries, and file reopen. `Storage`/catalog tests exercise crash images with
committed and abandoned writes and index recovery. All serialization and activation are static BCL
calls compatible with trimming and NativeAOT.

The frozen lock manager does not cancel queued requests on transaction rollback. Documents rechecks
the context after a writer grant and releases any grant to an ended transaction. A caller
cancellation token cancels a pending wait promptly; without cancellation, an ended operation fails
when the earlier writer releases. Operation completion and abort are serialized to avoid duplicate
logical rollback.

The engine's durability setting configures the storage's physical commit gate. The current
transaction coordinator flushes logical document commits synchronously in both settings; grouped
logical commit batching is not claimed. The WAL flush worker remains the engine-owned implementation
of the shared storage flush duty.

## Document wire family and server

[DocumentProtocol](../assimalign-cohesion-database-documents-protocol/document-protocol.md) binds messages 64–72 to one Documents endpoint.
[DocumentDatabaseServer](document-database-server.md) serves OQL and document/collection commands;
[DocumentClient](../assimalign-cohesion-database-documents-client/document-client.md) rents authenticated
connections. Shared protocol 2.1 negotiates startup; Documents retains Failure for structured errors.

ResultHeader precedes Document objects (whole source values or projections with omitted MISSING),
then Complete with two Int64 fields: result count and affected count. ResultRow 68 is retired.
Command 69 carries CRUD/collection operations, StoredDocument 70 and Collection 71 carry responses,
and Failure 72 is terminal without Complete. Malformed UTF-8 is rejected. See the codec pages for
payload validation and [OQL diagnostics](../../../../database/document/language/diagnostics.md) for
Documents execution codes, including collection ownership, duplicate keys, LIKE errors, DISTINCT ordering,
SELECT constructor depth, UPDATE target/overlap/stored-JSON failures and scalar domain errors.

The formatter retains one encoded frame, with backpressure supplied by TCP. InMemory can queue
output if its reader stops. Queries and client results remain materialized. Text transactions
execute on the connection-owned session; negotiated Ready status follows Execute and Command,
including Failure. See [transactions](../../../../database/document/language/statements/transactions.md).

## Phase 29: deferred hosting composition

The owner-approved `Database` hosting composition
(`cohesion/docs/programs/DATABASE_HOSTING_DESIGN.md`) is implemented as
`AddDocuments((context, engine) => ...)` on `IDatabaseApplicationBuilder`. This replaces
`AddDocumentDatabase`. The model callback runs during application `Build` and receives an
`IDocumentDatabaseEngineBuilder`. It configures the complete option set, including
`FileSystemPath? RootPath`, durability, storage strategy, identity and worker intervals; it neither
binds configuration nor accesses a service container. Retained builder options and factories reject
mutation after the first engine `Build` attempt.

`AddWorker` and `AddServer` take factories whose engine argument exists before the factory runs. The
engine schedules custom workers through the common `IDatabaseEngineWorker.Run` contract; this is the
concrete generic consumer that earns `IDatabaseEngineBuilder`. There are no additional strongly
typed factory overloads: a model-specific factory can cast its argument, while ordinary workers
remain portable across models. The engine owns successful factory products and cleans them up on
subsequent construction failure. Nested servers must front that exact engine. The application
snapshots each engine's Servers for start/stop; disposing the engine disposes its servers and custom
workers.

`DocumentDatabaseEngine.Create(options)` remains the standalone entry point. `Application` factory
registrations are application-owned; instance registrations remain caller-owned, including their
nested components. All four named database operations now take `DatabaseName`, with the existing
implicit string conversion preserving ordinary literal call sites. Empty/default names are rejected.

The explicit requirement for StorageStrategy supersedes the draft's statement that this model lacks
a storage injection parameter. `IDocumentStorageStrategy` provides create/open/drop, existence and
discovery using the existing `DocumentStorage` product. It overrides RootPath without allocating
default files; returned storage is engine-owned and the strategy itself is borrowed. Durability is
supplied explicitly, and opening must defer checkpointing until engine recovery. Default file/memory
selection remains unchanged.

`DocumentDatabaseEngine.CreateBuilder()` exposes the model builder for the concrete hosting
builder's `AddEngine(name, build => ...)` overload. The consumer assigns resolved
configuration/service values, registers nested server/worker factories, and returns `Build()`; the
model package still never sees DI. There is no generic production orchestration over
`IDatabaseEngineBuilder`; the base contract supports model-agnostic worker composition,
demonstrated by tests exercising the public factory through that base interface.

## Declared dependencies

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.Database.Documents.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Connections` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Execution` | `CohesionSharedSource` |
| `Assimalign.Cohesion.Database` | `CohesionSharedSource` |
| `Assimalign.Cohesion.Database` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Documents.Language` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Storage` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Transactions` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Indexing` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Types` | `CohesionProjectReference` |

[Assembly overview](index.md) · [Examples](examples/index.md)

## UPSERT and generated JSON bytes

[UPSERT](../../../../database/document/language/statements/upsert.md) shares INSERT validation and
the Put write primitive. Inputs materialize before writes; repeated keys fail CD03012 with
`Document key 'a' appears more than once in one statement.` Whole-document versions and indexes
change atomically. Shared validation messages name INSERT or UPSERT as written.

One RFC 8259 encoder supplies generated JSON bytes for INSERT, UPSERT, constructors, named
projections and bare VALUE/RAW rows across in-process, InMemory and TCP paths. Unicode, HTML
characters and U+2028/U+2029 remain literal UTF-8. Quotes, backslashes and controls escape.
Raw stored/lone-star bytes retain their exact representation. See [JSON bytes](../../../../database/document/language/statements/select.md#json-bytes).

## Array bindings and predicates

[UNNEST/LEFT UNNEST](../../../../database/document/language/clauses/unnest.md) expands arrays before
WHERE and preserves document-ID/array order. LEFT synthesizes MISSING for empty/non-array inputs;
star constructs owned objects keyed by binding names. Quantifiers use inner lexical scopes and
true/not-true element results; collection MISSING propagates and NULL/non-array gives NULL.
Array IN retains the separate NULL-left rule, including NULL IN [] = NULL.

FROM/JOIN/NEST/UNNEST names are unique, including the implicit source name (CD00010 in text, CD01023
for direct SELECT AST duplicates/empty names). Quantifiers may shadow outer names. META on
an array/quantifier variable is CD05001. EXPLAIN adds Unnest/LeftUnnest and SystemCollectionScan
without changing the shared eight columns. Catalog, storage and wire layouts are unchanged;
the profile also admits text transaction control in process and over the wire.

## Database files

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| `CD06103` | Missing journal/backup, incomplete creation or unrecoverable files during create/open; preserve ambiguous files and restore the complete file set, or drop/recreate only a known incomplete create as directed | — |
| `CK06003` | Detected storage corruption; DatabaseCorruptionException carries database, optional page and original cause; refused opens also retain CD06103 | — |

Reads, statements, transactions and create/open translate storage corruption, including coded and
aggregate causes. Damaged reads fail instead of omitting documents; legitimate reclamation retains
absence semantics. The existing wire execution-failure path carries the code and leaves the
connection usable. See [DatabaseCorruptionException](../assimalign-cohesion-database/database-corruption-exception.md).

This is a database lifecycle diagnostic carried by DatabaseException.Diagnostics, rather than a
query evaluation error. A leftover directory without its data file remains DatabaseNotFoundException
with the same diagnostic. Missing sidecars are never recreated. Transient open I/O failures ask for
a retry once resolved and carry no restore/drop advice. No SQLSTATE is assigned to CD06103.

## Database creation, open and drop

File-backed Documents databases require their original document.dat, document.log and document.bak.
Create and open refuse a missing journal or backup with CD06103 in DatabaseException.Diagnostics;
neither operation recreates a sidecar, even beside an empty, cleanly closed database. Preserve an
ambiguous file set and restore the complete backup: a lost journal can contain acknowledged commits.

A leftover directory without its data file is DatabaseNotFoundException on open, retaining CD06103.
A data file no larger than one page is an incomplete create, since successful creation flushes two
pages. These known incomplete cases direct DropDatabaseAsync followed by CreateDatabaseAsync;
ordinary create does not adopt them. Drop removes document.dat before deleting the remaining directory.

A partial final data page goes through WAL recovery. An uncommitted torn extension at the tail is
tolerated and overwritten by the next allocation, preserving committed content. Unrecoverable
corruption uses DatabaseCorruptionException / CK06003 with CD06103 retained as an additional
diagnostic and verified-backup recovery advice. Transient storage I/O, including a full
pinned buffer pool, instead asks callers to retry OpenDatabaseAsync after resolving the condition,
without drop or backup advice. The shared storage format is 4; this does not change Document record formats.

### Lifecycle API

```csharp
public new ValueTask<DocumentDatabase> CreateDatabaseAsync(DatabaseName name, CancellationToken cancellationToken = default);
public new ValueTask<DocumentDatabase> OpenDatabaseAsync(DatabaseName name, CancellationToken cancellationToken = default);
public ValueTask DropDatabaseAsync(DatabaseName name, CancellationToken cancellationToken = default);
```

Disposed engines throw ObjectDisposedException; cancellation throws OperationCanceledException.
Invalid names use DatabaseName validation, and an existing completed database rejects create.
The file-set code is an Error diagnostic with no assigned SQLSTATE. Declared Build also refuses
missing sidecars without writing replacements; declared databases cannot be dropped.

On a fresh in-memory engine:

```csharp
using Assimalign.Cohesion.Database.Documents;

await using var engine = DocumentDatabaseEngine.Create("sales-engine", new());
var database = await engine.CreateDatabaseAsync("sales");
await database.DisposeAsync();
var reopened = await engine.OpenDatabaseAsync("SALES"); // reopens the same logical database
await engine.DropDatabaseAsync("sales");
```

See [database lifecycle](../../../../database/document/index.md) and the DocumentDatabaseNameTests
file-set refusal, crash recovery and transient-open cases.

## Engine failure boundaries

[RETURNING](../../../../database/document/language/clauses/returning.md) retains owned projected
post-images (DELETE pre-images) before transaction completion. Writes, index changes, projection,
metadata normalization and frame/depth preflight succeed together or roll back. Explicit failures
retain the whole-transaction abort-until-rollback rule. StatementMemoryBudget defaults to 64 MiB
and estimates retained SELECT source/group staging, native accumulators, DISTINCT sets, ARRAY_AGG
inputs/results, projection/order storage and RETURNING together; see [options](document-database-engine-options.md).
GROUP AS wrappers/arrays and DML pending buffers share the counter. Refusal occurs before result
publication; pending-buffer exhaustion precedes any write. Application callback-owned state is
outside the estimate. [Aggregates](../../../../database/document/language/functions/aggregate-functions.md)
document ALL/DISTINCT, Boolean input filtering and exact-moment sample statistics.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CD01026 | Empty direct-AST RETURNING output name, before mutation | — |
| CD01027 | Empty direct-AST comprehension variable, before data access | — |
| CD00011 | Parsed ALL/DISTINCT on a scalar call or star | — |
| CD01029 | Invalid aggregate quantifier enum, scalar quantifier or quantified star in a directly constructed call AST | — |
| CD00012 | GROUP AS without preceding GROUP BY terms | — |
| CD01030 | Invalid/empty/duplicate grouping alias, collision with FROM/UNNEST, or invalid direct-AST alias list | — |
| CD01031 | GROUP AS referenced in an aggregate row input | — |
| CD00013 | NULLS without FIRST or LAST | — |
| CD01032 | Invalid null-placement enum in a direct ordering AST | — |
| CD05018 | Accounted SELECT/group/aggregate/output/DML pending/RETURNING memory exceeds StatementMemoryBudget | — |
| CD05019 | Serialized RETURNING value exceeds 256 levels, counting a named wrapper | — |

The existing CD05016 enforces 16 MiB frames inside the write transaction. Constructor-depth
errors retain CD05015. No capability flag protects older clients from a committed autocommit
RETURNING response they reject; see [client compatibility](../assimalign-cohesion-database-documents-client/design.md#returning-and-client-compatibility).

Content chunk failures return from storage to the engine's failure handler. It orders the
operation completion gate, transaction end gate and coordinator apply gate, so exactly one abort
runs even when failure races rollback or session disposal. Earlier chunks and statements are
undone together. An explicit session refuses commands with CD04101 until the caller rolls back.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| `CD06104` | Storage operation or open I/O failure, including I/O inside catalog/index-registration wrappers; original cause retained | — |
| `CD06105` | Catalog/index failure; additional model diagnostic for attached-index corruption | — |
| `CD03024` | CREATE INDEX finds an existing name without IF NOT EXISTS | — |
| `CD03025` | Multiple array keys, UNIQUE array index, or IncludeMissing with a leading array key | — |
| `CD03026` | Encoded index definition exceeds 8,092 bytes before extraction/tree creation | — |
| `CD01025` | DROP INDEX finds no index without IF EXISTS | — |
| `CD02026` | Encoded composite index key exceeds 1,024 bytes during build or mutation | — |

Child-root storage, catalog and index failures cross the engine boundary as DatabaseException
with Error diagnostics and the original InnerException. Explicit and automatic transaction begin
use the same translator. Wrapped I/O keeps CD06104. Attached-index corruption instead uses
DatabaseCorruptionException, leading with CK06003 and retaining CK06102 and CD06105.
Existing offline/unconfirmed-commit classifications remain in force. An I/O open failure releases
acquired resources, publishes no database and permits retry after resolution.

A failed operation aborts an explicit transaction; roll it back before further work. In autocommit
the next statement can run immediately. CD04101 is in Diagnostics with an ordinary embedded
message. The wire adds its prefix and returns ExecutionFailure with diagnostics, preserving the
connection. Index-name/key-size user failures retain their distinct CD03024, CD01025 and CD02026 diagnostics.

### Cleanup diagnostics

After a successful automatic commit, snapshot-cleanup failure preserves the committed result
and releases the session hold. `OutOfMemoryException` still propagates. Cleanup failure before
commit success or inside an explicit transaction still fails the operation.

| EventSource | Event ID | Name | Level | Payload |
| --- | --- | --- | --- | --- |
| `Assimalign.Cohesion.Database.Documents` | 13 | `StatementCleanupFailed` | Warning | `database`, `exceptionType` |

The warning omits the exception message because it may contain document input. The committed
write survives reopen; do not retry a write reported as successful because of this warning.

## Terminal errors and drain

Terminal shared Error delivery starts one ShutdownDrainTimeout deadline before the write. The
server writes and flushes the complete frame, completes connection Output, then consumes peer input
until peer close, TerminalDrainLinger or the outer deadline. The default drain budget is 30 seconds;
linger defaults to two seconds and starts after output completion. Capacity refusals use the same
sequence without creating a session, and are registered before I/O so Stop joins their cleanup.
Soft stop allows its terminal notice to drain, including a stop racing the final Ready flush.

Hard abort or outer expiry aborts blocked transport I/O. Teardown joins pending I/O and detaches
callbacks before disposing token sources, the transport and engine session. Every resource release
is attempted even when an earlier disposal fails. Final cleanup is joined without another timeout:
a transport/execution that ignores abort can delay Stop. ShutdownDrainTimeout bounds graceful work;
it does not abandon resources still owned by pending I/O. An unread idle pooled peer releases its
server slot after linger rather than occupying the whole outer budget.

Both ShutdownDrainTimeout and TerminalDrainLinger must be greater than zero and at most
4,294,967,294 milliseconds. Infinite values are refused with ArgumentOutOfRangeException at server
construction. Setters store values and creation snapshots them. A disposed input reader during
drain counts as transport closure. TLS terminal delivery remains a known gap (#1086): completing
the TLS output does not complete its inner TCP output, so a fatal frame can still be lost.

See [DocumentDatabaseServerOptions](document-database-server-options.md) for signatures and configuration.

### Terminal drain diagnostics

Provider `Assimalign.Cohesion.Database.Documents` reports terminal-session deadline aborts:

| Id | Event | Level | Payload |
| --- | --- | --- | --- |
| 14 | TerminalDrainTimedOut | Warning | sessionId, drainTimeoutMilliseconds, suppressedCount |

Warnings are limited to one per second per provider; the next emitted warning carries the number
suppressed. The process-wide total-terminal-drain-timeouts polling counter counts every terminal
session deadline that wins the abort transition, even with events disabled or warnings suppressed.
Normal peer-close linger expiry and a server hard abort do not emit this event. Capacity refusals
have no session and do not increment this session counter. This warning adds no diagnostic code
or SQLSTATE.

## Maintenance lane isolation

Page write-back, WAL group flush, version purge and checkpoint use dedicated lanes for each
database. Each engine/worker kind admits 64 non-stuck operations under a hard ceiling of 128
lane threads, including parked and stuck runners. Due databases are admitted round-robin.
A stuck operation releases its admission slot after four intervals, clamped to 1–4 seconds,
but retains its I/O and storage ownership until completion. At the thread ceiling, further work
waits for a runner to return. After initialization, idle visits allocate nothing and dispatch no lane; parked runners
retire after 30 seconds. Completion wakes collect outcomes without accelerating healthy peers'
write-back interval. Full purge passes becoming due during running work remain owed.

The pump collects outcomes and maintains per-database backoff and failure state. Saturation and
stuck lanes are observational failures: worker Fault and engine Faulted expose the delay while
HasFailingWorker remains false for the observation alone. Operational faults retain precedence.
Disposal joins running lanes before closing storage, with periodic warnings and no I/O-abandonment
timeout. See [shared admission and operations](../assimalign-cohesion-database/design.md#maintenance-lane-isolation).
## Maintenance worker events

Provider `Assimalign.Cohesion.Database` reports maintenance lane delays for this model:

| Id | Event | Level | Payload |
| --- | --- | --- | --- |
| 35 | WorkerLaneDelayed | Warning | workerName, workerKind, database, reason, elapsedSeconds |
| 36 | WorkerLaneDisposalWaiting | Warning | workerName, workerKind, database, elapsedSeconds |

Event 35 names `capacity` deferral (zero elapsed time) or a `stuck` operation (its runtime),
limited to once per second per database/worker. The accompanying worker failure is observational:
engine Faulted can coexist with a serving database, and the report does not advance the offline
policy or replace an unresolved operational fault. Event 36 repeats once per second for each
running lane while disposal waits, measuring elapsed disposal time. Storage stays open until I/O
returns. These events add no diagnostic code or SQLSTATE. See [lane limits and worker health](../assimalign-cohesion-database/design.md#maintenance-lane-isolation).

## Bounded access probes and intersection

Candidate index paths use BTreeIndex.CountRange under the statement snapshot, bounded to 512 physical entries and 32 page visits. Complete counts measure visible index entries, which can exceed JSON candidate identities; incomplete probes are lower bounds. Ties retain prefix/range/UNIQUE/name rules. Ordinary execution skips a probe when only one path is eligible; EXPLAIN can probe that sole input for its estimate.

Comparable complete inputs can intersect ordinal, deduplicated document identities before any JSON read. The chosen inputs add constrained paths and are bounded in number; incomplete inputs keep one driver. The merge stops when empty and the complete predicate still filters surviving documents. SELECT, UPDATE, DELETE and INSERT/UPSERT SELECT share access selection; mutations stage identities before writes. Results remain materialized.

EXPLAIN labels IndexSeek estimates exact_index_entries or lower_bound with probe_entries/probe_pages. IndexIntersection's minimum-input estimate is an upper bound, not joint selectivity. actual_rows stays NULL. No persisted statistics, ANALYZE command, disk-format or wire change is added. DocumentAccessCostTests covers skewed choices, pre-JSON intersection and mutation semantics.

## OQL text transactions

[OqlTransactionExpression](../assimalign-cohesion-database-documents-language/oql-transaction-expression.md)
represents BEGIN/START, COMMIT and ROLLBACK. In-process and wire sessions dispatch controls
against their current transaction, using Snapshot by default or explicit READ COMMITTED.
CD07002 refuses controls only without negotiated transaction-status. A current Documents client
negotiates status after Execute and Command and rolls back active or failed work before reuse,
or discards the connection if reuse cannot be certified. See
[wire transactions](../assimalign-cohesion-database-documents-client/document-connection.md#text-transactions).

Nested BEGIN reports CK04004 and faults the current transaction. COMMIT/ROLLBACK without
one reports CD04104. A faulted transaction retains CD04101 until ROLLBACK; faulted COMMIT
ends it without committing. OQL CREATE/DROP COLLECTION/INDEX, including conditional no-ops,
report CD04105 before mutation in an explicit transaction and fault it. These text DDL forms
use automatic statement transactions; typed C# collection operations retain their existing
contract. Named SAVEPOINT, RELEASE and ROLLBACK TO execute with exact decoded names and
newest-duplicate lookup. Ordinary statement failures still require whole rollback; incomplete
undo uses CK04009 and admits retry to the same or an outer scope, or whole rollback. Missing
transaction/name uses CK04012/CK04013. SET TRANSACTION remains CK00001. These conditions have no SQLSTATE.
Database disposal precedes a live CK04009 fence. Direct transaction controls, refusals and
commit throw ObjectDisposedException; disposal/offline probes run outside the root monitor.
See [syntax and examples](../../../../database/document/language/statements/transactions.md).

## Application function API

DocumentDatabaseEngine.CreateBuilder(name).Functions.Add(function) registers functions before
the builder's single Build/BuildAsync attempt. The builder owns
[DocumentFunctionCollection](document-function-collection.md); the engine's public
DocumentFunctionCatalog Functions property exposes the frozen engine-local catalog.
Registration freezes before storage/workers, even after a failed attempt. Names compare
ordinally ignoring case. Functions serve every database/session and are not persisted.

[DocumentFunction](document-function.md) documents the callback contract: trusted, stateless
or thread-safe code, no engine reentry, no retained borrowed values/context, and cooperative
cancellation through derived cores. Same-session reentry uses CK07003 before nested execution.
There is no determinism/volatility metadata or purity guarantee.

Document callback/result/accumulator failures use CD05017. Typed integer input conversion preserves CD02008 for fractional values and CD02007 (22003) for out-of-range values. NULL/MISSING policies remain distinct. Each aggregate appearance owns independent state; typed empty aggregates return NULL.

External I/O and timeout exceptions retain their cause under the callback code.
DatabaseException, out-of-memory, insufficient stack and actual statement cancellation keep
their identity. Completed wire failures leave the connection reusable.
Statement failures abort an explicit transaction; roll back to recover.
No SQLSTATE is assigned to the function-specific codes. External callback effects cannot
be rolled back.

## Expression subqueries and EXISTS

[Expression subqueries](../../../../database/document/language/expressions/subqueries.md) return
owned arrays on the statement's snapshot and budget. Lazy deterministic results cache per statement;
callbacks and NOW functions disable caching. Unreached branches perform no nested execution.
Correlation and DML subqueries execute. Captures follow lexical shadowing and every enclosing
GROUP BY; ORDER BY subqueries can capture projection aliases. IS now binds above EXISTS and the
comparison/IN/BETWEEN/LIKE tier; the [full precedence table](../../../../database/document/language/expressions/operators.md#precedence)
also includes string concatenation and IS [NOT] DISTINCT FROM.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CD00014 | Direct IN subquery requires RAW/VALUE | — |
| CD00015 | Derived FROM SELECT has no alias | — |
| CD01033 | FROM expression has no explicit alias or implicit field name | — |
| CD01034 | Unbound source variable without an input-row scope | — |
| CD05020 | Shared reached-expression work budget exhausted | — |

CD05015 now guards complete SELECT projection depth, including named row wrappers. CD05018
covers nested sources, scratch and results. Cached arrays have statement lifetime; uncached
arrays release with their consumer expression/row. Retained output and keys own charged copies.
StatementWorkBudget defaults to 10,000,000 reached expression evaluations, shared across all depths
and cache hits. DML nested reads see statement-start content; RETURNING captures its normal
post-image (DELETE pre-image) and actual metadata. See the linked subquery reference for examples
and the explicit/implicit correlation rules.

## Source aliases

An unaliased collection supplies its binding name everywhere: paths, META, DML, grouping,
DISTINCT, ordering, index analysis and EXPLAIN. System sources use their final segment as written;
quoted stored collection names remain opaque, including dots. In FROM items, items.g reads g
and items is the complete value; use items.items.g or an explicit alias to reach a self-named field.
CREATE INDEX keys remain document-relative and do not use the collection name as an alias.
An inner bare FROM name correlates only to an explicit outer alias; implicit collection,
JOIN/NEST, UNNEST and expression-source names leave it naming a collection. Explicit paths
can capture either kind of binding.

VALUES has no destination row. A VALUES subquery that references an otherwise unbound destination
binding fails planning with CD01036, including through META or nested captures. A bare FROM
may read the destination collection; a bare FROM naming an explicit destination alias fails too.
Local declarations may shadow that name. Direct VALUES paths retain CD05001.

## Derived and expression FROM sources

[FROM](../../../../database/document/language/clauses/from.md) admits derived SELECTs with a required
alias and expressions that may capture outer bindings. [OqlSelectExpression.Source](../assimalign-cohesion-database-documents-language/oql-select-expression.md)
retains the source; Collection is empty for these queries. Stars wrap the alias and META returns
NULL. Simple sources stream through LIMIT; sorting, grouping and DISTINCT retain required rows
under CD05018. LIMIT 0 validates statically, then skips every source and execution stage while
keeping planned column metadata. All levels share the operation snapshot, own writes and budget.
Correlated sources evaluate per outer row; INSERT/UPSERT SELECT accepts both source forms.
[Key JOIN and NEST](../../../../database/document/language/clauses/join.md) execute, including
within correlated queries and INSERT/UPSERT SELECT sources.

## OQL key joins and NEST

[Key JOIN and NEST](../../../../database/document/language/clauses/join.md) execute left to right with UNNEST, per-source META and synthetic
stars. Collection names and inferred UNNEST names are valid implicit aliases; explicit and
implicit names share duplicate detection (CD00010 in text, CD01023 in direct ASTs). Lookups share the
operation snapshot. The hit/miss cache uses at most one eighth of StatementMemoryBudget (8 MiB
default); eviction drops complete entries and NEST arrays, while retained rows keep their own
charges. Oversized entries bypass caching. EXPLAIN shows KeyJoin/LeftKeyJoin/KeyNest/LeftKeyNest
without lookups. No SQLSTATE is assigned to these conditions.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CD00016 | Retired and reserved: former joined-statement explicit-alias requirement | — |
| CD01035 | Unbound/self/forward key source or ambiguous/invalid joined META | — |
| CD02028 | JOIN/NEST key is neither string, NULL nor MISSING; arrays unsupported | — |
| CD05018 | Shared retained statement memory exhausted, including lookup cache and retained rows | — |
| CD05020 | Shared expression/lookup work exhausted, including cache hits | — |

## Savepoint execution conformance

The completed [cross-model matrix](../assimalign-cohesion-database-transactions/design.md#savepoint-execution-conformance)
covers failed-control policy, target/outer/root recovery after incomplete undo, live crash images,
reader/lock progress, and disposal/pool return while undo is admitted. Recoverable undo failures
fence reads, writes and commit with CK04009 until recovery; corruption aborts instead. Ends and
teardown drain admitted undo. Uncommitted roots are scrubbed after crash; committed roots recover
the retained prefix and subsequent committed writes. No persistent marker or new diagnostic code is introduced.
Evidence: the model project's `tests/SavepointMatrixTests.cs` and the Transactions design's
Cross-model conformance (#1726, XT-5) section.

## Refused opens and recovery

Format gates finish before any recovery writes. When journal replay is needed, they inspect
Storage's recovered read-only view; a refusal leaves every data, journal, backup, catalog and
sidecar byte unchanged, including after a crash on an older format. Accepted databases retain
the existing physical and logical recovery. Probes emit no Storage lifecycle telemetry or page-read
counts; a corrupt page they read still emits PageChecksumFailed (Error). See
[shared format preflight](../assimalign-cohesion-database-storage/design.md#read-only-recovered-format-preflight).
Evidence: this model project's `tests/RefusedOpenTests.cs` and `tests/FormatProbeFixTests.cs`.

## B-tree compatibility

Current B-tree pages use format 3. Format-2 trees refuse CK06101 through recovered read-only
preflight before recovery or any other write. Clean and crashed file sets remain unchanged.
When both model metadata and B-tree stamps are old, catalog kind/version headers precede B-tree roots, so the
single refusal is CD06105. See [combined refusal order](../../../../database/error-codes.md#combined-format-refusals).

## MERGE and window execution

[MERGE](../../../../database/document/language/statements/merge.md) reads each source row and looks up its key in the
statement snapshot. It stages at most one action per destination and preflights RETURNING in
source order. A selected update or insert returns its post-image and new version. A selected
delete returns its pre-image and original version. Conflict, cancellation or a projection
failure rolls back the statement and its index updates. A failed statement aborts the whole explicit
transaction. Later ordinary statements and BEGIN fail with CD04101. ROLLBACK ends the transaction.
COMMIT also ends it, raises CD04101 and commits nothing.

Window evaluation follows grouping and HAVING, before projection, DISTINCT, final ordering and
paging. Calls sharing partition and order keys share a sort and may use different frames.
Whole-partition aggregates fold once. For a changing frame starting at UNBOUNDED PRECEDING,
deterministic built-ins can advance incrementally. A moving start replays frame members.
Registered aggregates and volatile arguments replay on changing frames and share a limit of
1,000,000 replayed members per statement (CD05024). Each frame visit also charges the statement
work budget (CD05020). Window state, cached inputs for IGNORE NULLS and results use the memory
budget (CD05018) without spilling. See [frame defaults and limits](../../../../database/document/language/statements/select.md#windows).

## Index builds and reclamation

Index format 4 gives every physical generation a separate page owner and signed-root retirement
receipts. DROP waits for the last readable snapshot, then reclaims exactly its owner in durable
batches of at most 64 pages. Open discovers orphan owners through Storage's resident directory
rather than scanning every page again. Clean and abruptly stopped version-3 indexes refuse
CD06105 before writes; recreate those databases.

Builds commit at most 64 postings per bracket and publish once. Workspace now charges
StatementMemoryBudget and can refuse CD05018; a raw standalone DocumentCatalog defaults to
256 MiB. Use a larger engine grant or that standalone build. See
[validation order and witnesses](../../../../database/document/language/statements/create-index.md#build-memory-and-validation).
Graph and Documents' receipt path yields to checkpoints and admission pauses.

IndexBuildBegan/IndexBuildEnded (15/16) carry database and physical objectId; end adds succeeded.
Every begun build ends once on publication, failure, cancellation or abandonment. PagesReclaimed
(17) reports only nonempty committed batches, with database, objectId and pages (at most 64).
These Informational build events use Info opcode; payloads contain no indexed values. See
[shared lifecycle events](../assimalign-cohesion-database-indexing/design.md#build-and-reclamation-events).

## Session execution (#1576, 2026-10-16)

`DocumentDatabaseSession` derives from `DatabaseLanguageSession<DocumentQueryRequest>` for typed and text
execution. `DocumentQueryRequest` owns its typed `Statement` and optional `Parameters` over
the memberless `DatabaseRequest` root. Results use the `DatabaseResult` family.

## Sources

- **Implicit aliases and refusals** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentImplicitAliasTests.cs`, `DocumentImplicitAliasBindingTests.cs` and `DocumentImplicitAliasFixTests.cs` in the same directory.

- **Key joins and cache** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentKeyJoinTests.cs`, `DocumentKeyJoinCacheTests.cs` and `DocumentKeyJoinSnapshotTests.cs` in the same directory.

- **Lane isolation evidence** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentWorkerResilienceTests.cs` and `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/MaintenanceCapacityTests.cs`.
- **Terminal delivery** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentServerDrainTests.cs`, `DocumentServerRejectionDrainTests.cs`, `DocumentServerRejectionSetupTests.cs` and `DocumentTerminalDrainEventTests.cs` in the same directory.

- **Conformance evidence** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentCommitCancellationTests.cs`.
- **Conformance evidence** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentOperationOutcomeTests.cs`.

- **Boundary and index failures** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/ChildRootFailureWireTests.cs`, `IndexFailureTranslationTests.cs` and `StorageOpenFailureTests.cs` in the same directory.

- **Current project boundaries** — `cohesion/resources/Database/README.md`.
- **Build guard** — `cohesion/resources/Database/Directory.Build.targets`.

- **Lifecycle implementation** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/DocumentDatabaseEngine.cs`.
- **File-set and recovery cases** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentDatabaseNameTests.cs`.
- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/docs/DESIGN.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Assimalign.Cohesion.Database.Documents.csproj`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Merge.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Evaluation/DocumentExpressionEvaluator.WindowFold.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentFrameWorkTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeAtomicityTests.cs`.
