# Assimalign.Cohesion.Database.Graph design

This page describes the boundaries and implementation shape of `Assimalign.Cohesion.Database.Graph`.

> **Status:** Partial.

## Graph types

[GraphType](graph-type.md), [GraphNodeType](graph-node-type.md), [GraphEdgeType](graph-edge-type.md)
and [GraphPropertyType](graph-property-type.md) are sealed immutable API declarations with copied,
ordinally ordered collections. Internal catalog declarations own persistence and enforcement.
[GraphSchema](graph-schema.md#graph-type-operations) publishes complete or fragment changes under
autocommit, validates new/tightened node and edge members through owner postings and preserves the prior
type on failure. Only affected rules check schema ownership and compatibility; independent agreeing
rules remain valid. Identifying/implied label overlap and dangling edge references use CG03011.

Node membership derives from identifying labels. Writes enforce implied labels and scalar
types/NOT NULL, including MERGE final state. Open mode permits extra labels and properties. Edge
declarations enforce property rules and source/target identifying-label membership (CG03013).
Relationship property writes check properties; matching MERGE validates only its writes. Label
additions do no edge work. Removals select incident edges by removed identifying label and
direction, with final endpoint checks per stage. Without a current type there is no map, edge
decode or extra write work. [GraphTypeMode](graph-type-mode.md) starts open. Closing validates every
node and relationship. Once closed, writes require declared membership, labels and properties,
and cannot discover new tokens (`CG03014`). Reopening takes effect without a data scan.
CG03010 rejects invalid existing members, CG03012 missing implied
labels and CG03003 property violations or declared-token drops. CG03009 refuses conflicting
independent property types in either publication order. All schema mutations refuse explicit
transactions with CG04025, including no-ops.

Catalog v3 introduced kinds 6/7/8 for the current-type marker, node and edge declarations.
Version 5 enforced the kind-8 endpoint and property rules. Version 6 records the mode in
the current-type marker. A set empty type differs from absence. Publication writes only changed records in one logical transaction,
discovering tokens atomically; drop retains tokens and independent constraints. Recovery preserves
the complete committed type or prior state. The engine refuses v5 and earlier with CG06019 before
writing, including when an earlier record is present only in the journal. Entity/registration format remains 5. See [catalog format](catalog-design.md#on-disk-format).

## Text indexes

[CREATE TEXT INDEX](../../../../database/graph/language/statements/create-index.md#text-indexes)
builds ordinal Unicode trigram postings for equality, STARTS WITH, ENDS WITH and CONTAINS.
Each seek reads the pattern's first trigram only and mandatorily rechecks stored values.
Patterns under three code points scan, with parameters rechecked at execution. Text access
only substitutes the already chosen node/label scan; it never moves the plan anchor or wins
another node's tie. EXPLAIN reports the access, execution decision, anchor and recheck.

Each node version maintains at most N-2 distinct tokens for N code points; short strings have
none. Work and memory for extraction/postings are charged before retention; unrelated SET
changes still maintain tokens. These costs are an exception to the ordinary 100,000-row
envelope; see [formulas and measured boundaries](../../../../database/graph/language/statements/create-index.md#write-costs-and-capacity).
Exact and text definitions coexist once per pair and kind. SHOW INDEXES keeps its columns.
Dropped trees retire after snapshot pins release; maintenance persists a receipt and frees
at most 64 owner pages per pass. Snapshot writers maintain dropped exact trees they still see.

Catalog v4 introduced the text-kind discriminator. Version 6 refuses v5 and earlier with CG06019
before writing. Graph entity/registration format remains 5; B-tree page format is 3.
If both catalog and B-tree stamps are old, CK06101 occurs first in its existing message-only
carrier. See [combined refusal order](../../../../database/error-codes.md#combined-format-refusals).

## Model component boundaries

Catalog, Storage and the empty Security satellite are now part of `Assimalign.Cohesion.Database.Graph`.
Public Catalog and Storage types retain their namespaces and members; they ship in the model
assembly and NuGet package. Replace satellite references with the model package and recompile.
Assembly-qualified type names change, with no compatibility assembly or type forwarders.

The direction is engine → Catalog → Storage → shared kernel. Public component types live in
`src/Catalog/` and `src/Storage/`; internal types live in `src/Internal/Catalog/`
and `src/Internal/Storage/`. Engine persistence strategies and catalog-aware codecs belong
in `src/Internal/Engine/Storage/`. Transaction record-space adapters belong to Storage.

Roslyn architecture tests check actual compiler inputs and resolved symbols: Storage cannot use
Catalog or engine types; Catalog cannot use engine types. Storage permits shared Storage,
Transactions and Indexing plus the BCL reference pack, and Types for graph index keys. Catalog additionally permits the
area root and Types. Protocol, Language, Schema and Connections are disallowed in both constrained
layers; engine code has no external assembly restriction.

Wire messages, codecs and transfer values now belong to [Graph.Protocol](../assimalign-cohesion-database-graph-protocol/index.md).
Engine and client reference those same contracts. Moved wire types change namespace as well as
assembly identity; update their imports. Wire and disk formats are unchanged.

## Linear composition

The planner/executor consumes [GqlStage](../assimalign-cohesion-database-graph-language/gql-stage.md)
in source order. LET adds sequential bindings, FILTER retains TRUE and FOR/UNWIND expands lists
(NULL gives zero rows; non-list CG02013). WITH or RETURN … NEXT retains only referenceable
projected names, preserving entity kinds, optionality, possible composites and Int64 COUNT types.
WITH ORDER BY/WHERE can see incoming names only without DISTINCT/aggregation; WHERE executes
after sorting/paging. A write anywhere locks before the first stage. Read stages stream owned slot bindings and sees earlier writes under Snapshot/ReadCommitted. NEXT after a write without RETURN
starts one empty row and no scope. FOR shares statement memory/work accounting with matching; mutations stage complete target tables.

Proven node/relationship list elements survive UNWIND and can anchor MATCH/DELETE. Intermediate
collect/UNWIND is valid for read-only ExecutePaths with one mandatory final entity/path. Writes
exclude ExecutePaths; final entity lists remain outside wire Execute (CG05001; #1662). No catalog
format or wire frame changes. See [language rules](../../../../database/graph/language/clauses/next.md)
and [diagnostics](../../../../database/graph/language/diagnostics.md).

## String comparison and collation (#1025)

Graph remains ordinal-only. String property predicates use case-sensitive .NET ordinal (UTF-16
code-unit) comparison; property index keys encode the same order. Labels, edge types, property keys,
and query variable bindings retain ordinal, case-sensitive identity. Administrative database lookup
remains ordinal-ignore-case. SQL database defaults and `COLLATE` overrides do not apply to GQL or
graph storage. Configurable graph collation is deferred; no case or accent folding is applied to
stored labels or property values.

## Composition and frozen contracts

The fifth database engine follows Documents' parser/planner/executor composition and Blob's
engine-owned lifecycle. `GraphDatabaseEngine` is the public factory and engine implementation;
database, session, transaction, planner and executor implementations are internal. Its dependencies
are the area root, Connections, Graph.Language and Graph.Protocol. Catalog and Storage are
components in this assembly.
`Storage` uses shared `Storage`, Transactions and Indexing rather than another pager, journal or lock
manager.

| Package | Responsibility |
| --- | --- |
| `Database.Graph` | Engine, sessions, typed operations, planning, scalar/path execution, and graph protocol server |
| `Database.Graph.Client` | NuGet-only scalar and path client over the shared connection pool; references Graph.Protocol and Database.Client |
| `Database.Graph.Language` | ISO GQL subset, AST and syntax/capability diagnostics |
| Catalog component in `Database.Graph` | Snapshot-visible labels, types, property keys, index metadata and ownership |
| Storage component in `Database.Graph` | Record encoding, kernel adapter, adjacency and property B+Trees |

The engine references the area root, Connections, Graph.Language and Graph.Protocol; shared security
contracts arrive through the area root. These are dependency edges:

```mermaid
flowchart LR
    Engine["Database.Graph"] --> Root["Database"]
    Engine --> Connections["Connections"]
    Engine --> Language["Graph.Language"]
    Engine --> Catalog["Graph Catalog component"]
    Engine --> Storage["Graph Storage component"]
    Client["Graph.Client"] --> Wire["Graph.Protocol"]
    Engine --> Wire
    Client --> SharedClient["Database.Client"]
```

No existing public interface changed. `GraphDatabase` accepts an explicit `IDatabaseSession` for
each data operation. Every entry point checks the concrete session's database identity; sharing an
engine or database name is insufficient. `GraphSchema.Open(database, session)` returns the new
sealed `GraphSchema` type, also bound to that exact database and session. Its operations join the
session transaction. Administrative database lifecycle remains on `IDatabaseEngine`; no GQL AST can
select a server, another database, or another graph.

## Physical records and adjacency

Graph format 5 requires persistent relationship-type postings. Each relationship has one posting
keyed by catalog type GUID and relationship identity; mutations, rollback, recovery and purge
maintain it with records and adjacency. Fixed outer named-type and pure-union patterns can use
these postings as anchors. Format 5 remains current. See [storage indexes](storage-design.md#secondary-indexes).

Each logical database owns `graph.dat`, `graph.log` and `graph.bak`. All records start with the
shared 16-byte little-endian writer/deleter transaction stamp. The graph payload's byte 16 is the
kind, byte 17 is format version 5, bytes 18–25 are a nonzero unsigned 64-bit identity and
bytes 26–33 hold the increasing revision. Older records and tree registrations are refused before logical recovery scrub with
CG06017; recreate the database because there is no upgrade path. Graph
identities are reserved from the shared storage sequence allocator, so rollback does not recycle an
identity. `Database`-local IDs must always be paired with the correct session.

| Page owner / kind | Payload after the stamp |
| --- | --- |
| Owner 0, catalog | Catalog-specific version, discriminant and encoded definition; see Graph.Catalog's format |
| Owner 2, kind 1 | Common graph header, label count and (string, catalog GUID) pairs, then scalar property map |
| Owner 2, kind 2 | Common graph header, source ID, target ID, catalog type GUID, type string, scalar property map |
| Owner 2, kind 3 | Common graph header, indexed label and property key |
| Owner 1, kind 4 | Zero stamps, kind/version, tree object ID, signed 64-bit root page; 34 bytes total |

Counts and fixed integers are little-endian. Strings use BinaryWriter's UTF-8 encoding with a 7-bit
encoded byte-length prefix. Property maps are ordered by ordinal key and preserve scalar type tags.
The exact tag table and index tuple encodings live in
[Graph.Storage DESIGN.md](storage-design.md) , which is the
format reference for another reader. Properties support null, Boolean, string, integral, decimal and
finite floating point values. Records fit one shared slotted page; oversized records are rejected
before publication. Large graph properties/chunking are deferred.

The adjacency B+Tree keys (node ID, direction, catalog type GUID, relationship ID) and points to
the relationship's packed physical location (page ID << 16) | slot. Every relationship has an
outgoing and incoming entry, including a self-loop. Fixed/quantified hops select direction and
catalog IDs before decoding records, reversing direction left of the anchor. Boolean expressions
select the visible types they accept; wildcard/untyped hops read all types. Pending INSERT edges
use the same selection. Both-direction reads return self-loops once. Composite keys avoid duplicate-key
boundary ambiguity after B+Tree splits. A node identity map reconstructed from records at open
provides constant-time identity lookup followed by a stamped page read.

The diagram shows the references stored by the adjacency and property trees; relationship records
carry endpoint identities referring to node records.

```mermaid
flowchart LR
    Adj["Adjacency B+Tree: node, direction, type ID, relationship"] --> Rel["Stamped relationship record"]
    Rel --> Src["Source node record"]
    Rel --> Dst["Target node record"]
    Prop["Property B+Tree: scalar, node ID"] --> Src
    Reg["Persisted tree registrations"] --> Adj
    Reg --> Prop
```

For t selected direction/type ranges and r retained entries, incident lookup costs O(t log E + r)
index work and decodes k visible references. Deterministic identity ordering adds O(k log k) CPU work. Direct traversal costs the sum
of these lookups for expanded nodes and uses `O(Vvisited)` visited state. A label scan seeks
MVCC postings keyed by catalog label GUID and node identity, decoding only visible matching
references in identity order. Index work is O(log P + r) for r retained postings in that range. A property equality anchor instead seeks its shared B+Tree in
`O(log N + candidates)` after locating index metadata, then sorts its matches. `Index` numeric keys
normalize integral, decimal and finite floating point values through double conversion. Full scalar
comparisons filter index candidates using exact represented values across all numeric types despite
key collisions. Equality, inequality, ordering, property matching, IN and DISTINCT agree: Decimal
0.1m differs from Double 0.1d, while Int64 1 equals Double 1.0. Large integers retain every bit and
subnormals remain distinct from zero. Signed zeros compare equal; NULL comparisons are UNKNOWN
while DISTINCT groups NULLs. Arithmetic keeps its own promotion. All node create/update/delete paths
maintain property indexes. GQL SET/REMOVE uses storage replacement versions.

## Transactions, atomicity and recovery

Explicit commit and rollback observe cancellation only before their end starts, leaving the
transaction usable when canceled then. Once claimed, commit ignores caller cancellation and
returns its real append/durability outcome. Automatic commit receives no caller token after
execution completes; execution and lock waits remain cancellable. A dead wire connection can
still lose the result. See [the shared boundary](../assimalign-cohesion-database-transactions/transaction-coordinator.md#commit-and-rollback).

One `TransactionCoordinator` per database owns MVCC, logical undo, journal durability, lock
management and physical statement brackets. A conservative database writer lock serializes writers
through their logical commit or rollback; readers use snapshots. Metadata and affected graph records
are checked against the latest committed view after lock acquisition, so a stale writer cannot
create an orphan endpoint or bypass a newer schema constraint. A queued writer sees the prior
writer's committed state after lock handoff, including before coordinator untracking. The latest
view includes its own writes and excludes other active transactions. Node/relationship metadata
conflicts, label/type in-use checks and property-metadata validation use this view.

Node creation and label/key metadata participate in the same logical transaction. Relationship
creation writes its record and both adjacency entries in one physical bracket. Deleting a node with
`DETACH DELETE` tombstones its incident relationships, adjacency and property entries with the node
atomically. Plain GQL `DELETE` refuses a still-connected node. `DELETE r,a` first deletes explicitly
selected relationships, then checks the nodes. The frozen typed `DeleteNodeAsync` contract
explicitly cascades and is implemented that way. Any mutation failure rolls back the owning logical
transaction, including an explicit session transaction, as in Documents.

Snapshot and ReadCommitted isolation are supported. ReadCommitted captures and pins a statement
snapshot, so metadata and each hop of a traversal share a visibility horizon. Serializable is
rejected rather than silently weakened. Explicit transactions use typed session APIs or standalone START TRANSACTION, COMMIT and
ROLLBACK text over Execute. BEGIN [TRANSACTION] is a Snapshot alias of START TRANSACTION; reserved Transaction byte 9 is rejected
with ProtocolViolation. Transaction controls use Execute text; no new connection transaction methods are added. Results materialize before
the statement transaction is released, so result iteration cannot race record reclamation.

`Open` defers the storage checkpoint, performs physical WAL recovery, then invokes coordinator record
scrub, opens catalog/store indexes, purges unproven index writers using the same recovery plan, and
checkpoints last. The process fixture exits after committed graph/index creation and after
uncommitted detach/insertion page write-back, without disposal. Restart must recover the committed
path and index, remove partial nodes/types/edges, and undo partial tombstones; it then reopens a
second time to verify the recovery checkpoint.

## Planning, execution and bounds

`GqlQueryParser` builds `GqlQueryStatement`; `GraphPlanner` resolves labels, relationship types,
variable kinds and access paths; `GraphPlanExecutor` applies that plan. The planner considers
literal inline properties and equality predicates joined by `AND` for every node position in a
pattern. It can anchor at the middle or end, expanding right and then left with appropriately
reversed directions. Bound nodes from earlier paths or clauses take precedence over scans and
seeks at any position; otherwise a bound relationship supplies an adjacent endpoint. NULL bindings
refuse a later pattern before candidate reads. Each MATCH/OPTIONAL MATCH evaluates its own WHERE
after joining its paths. A failed mandatory clause drops the row; an optional clause preserves it
with NULL for new variables. The initial binding table has one empty row. Every selected candidate
still passes labels, property predicates and bindings.

Pure pattern conjunctions and positive labeled predicates in the clause's top-level AND chain
supply required node labels. Pattern labels precede WHERE labels in source order. After bound
entities, the smallest estimate chooses among property seeks, label scans and type anchors.
Ties prefer equality seeks, then source-ordered nodes, then source-ordered relationships.
Estimates can include retained history and rolled-back publications and affect cost only. `(a)->(b:Keep)` and
`(a)->(b) WHERE b:Keep` can therefore both anchor at b. OR/XOR/NOT, truth tests,
IS NOT LABELED and label expressions containing `|`, `!` or `%` supply none. Relationship
label tests supply no node anchors, and requirements never cross clause boundaries. Pure pattern
unions such as `:A|B` merge label ranges with duplicate suppression and compete by their summed
estimate. EXPLAIN uses target `A|B` and `combine=union`. Conjunctions scan the cheapest required
label and retain the full residual; negation, wildcard and mixed expressions keep a full scan
unless another safe anchor narrows them. Pending statement nodes participate in selected ranges.
[EXPLAIN](../../../../database/graph/language/statements/explain.md) reports the label and ordinal.
Without ORDER BY, row order is unspecified even though each path keeps its element order.

Fixed outer edges with named types or pure unions can start from relationship-type postings.
The selected edge is consumed directly; the executor expands the remaining right side, then left.
Undirected edges seed both orientations except self-loops. Every endpoint, property, binding and
path-mode check remains. Quantified edges, wildcard/negated/mixed type expressions and WHERE-only
type predicates supply no type anchor, though a fixed outer edge beside a quantified segment can.
Retained type counts sum across types and double for unconstrained direction. Maintenance
reconciles counts after rollback/purge without reopening; planning reads cached counts only.
Equality seek counts are bounded to 512 physical entries and 32 page visits, with conservative
label-population fallback when incomplete. RelationshipTypeScan describes types, edge ordinal,
direction and postings tuple, with no Expand for its posting edge. Available anchor estimates
populate EstimatedRows; ActualRows remains null.

One posting head costs one physical work unit before inspection, including union priming and
resumed reads; both undirected orientations share that unit. Each accepted hop costs one viable
unit. LIMIT avoids the next posting; cancellation and work refusal stop before further inspection.
Cursor batches and retained overlay state share the statement memory ledger.

GQL patterns have fixed/quantified edges and parenthesized segments with repetition-bound sums
of at most 64 relationships. Each matched path is a trail: an edge
identity is used at most once within that path; a node may recur. Separate comma-separated paths
have separate edge sets and share variable bindings. This makes a three-edge cycle a valid three-hop
result but forbids reusing its first edge on a fourth hop. Retained execution state and final results share a statement memory budget; visited node/edge
candidates, including dead ends, share a physical-work budget. Memory exhaustion uses CG05020
and work exhaustion uses CG05004, never silent truncation. Cancellation is
observed during expansion and materialization. Repeated node/relationship variables enforce identity
equality, and conflicting variable kinds fail before execution.

Physical work charges visited anchors and selected visible relationships, including stream heads
needed to initialize the identity-ordered merge and dead ends. Incident-type discovery and its
first head share one charge; consuming a primed head does not charge again. Viable work counts hops passing trail, binding,
relationship and safe endpoint checks before state copying. CG05004 includes actual physical and
viable totals when the effective physical-work ceiling is exceeded. The 64-hop trail limit
remains. Type/direction ranges stream through bounded cancellable B+Tree batches with one decoded
head per range. Type discovery uses one-entry probes; budget checks precede head decoding,
including initialization. Refusal, cancellation and errors dispose every active parent stream.
EXPLAIN Expand describes
`adjacency=(node,direction,type_id,relationship)`, effective seek_direction, type_filter,
`physical=visited_candidates; viable=accepted_hops; physical_limit=<effective-work-ceiling>`; it executes no hops
and reports no runtime totals. EXPLAIN ANALYZE remains unsupported.

`TraverseAsync` implements the frozen `GraphTraversal` contract separately: breadth-first traversal,
an explicit nonnegative maximum depth, a visited-node set seeded with the start, and no repeated
nodes. It excludes the start even when a cycle or self-loop reaches it. Incident edges are ordered
by identity, making the breadth-first result deterministic. Its result contains visited nodes; GQL's
projected `a,r,b` values expose the actual frozen `GraphNode` /`GraphRelationship` objects through
`DatabaseRow.GetValue`. Property projections return scalars. This does not add a path member to the
frozen traversal contract. It uses the same filtered adjacency lookup, resolves type names through
the catalog (an unknown type visits nothing), and uses the engine's memory and physical-work
ceilings, including the default 1,000,000-unit work cap (`CG05004`).

`GraphPathsQueryRequest.FromGql` selects real path execution through the existing
`GraphDatabaseSession.ExecuteAsync(GraphRequest)` capability. Row and path requests
share the typed `GraphRequest` base. The returned `GraphPathsQueryResult.Paths` contains
materialized `GraphPath` objects from the matcher's bound entities and traversal sequence, under
the same pinned snapshot as scalar execution. Exactly one projection is required: a node variable
produces a singleton path, a relationship variable produces its stored source and target nodes,
and a named path (`MATCH p = (a)-[r:KNOWS]->(b) RETURN p`) preserves traversal order, including
reverse traversal and legal cycles. Properties, labels, types and database-local identities are
the actual engine values. Scalar projections, multiple projections, mutations and catalog queries
are rejected as path requests before execution. This new request/result pair adds no members to
existing public interfaces and does not infer paths from scalar rows.

The
[supported-clause matrix](../assimalign-cohesion-database-graph-language/design.md#supported-clause-matrix)
is the single executable-language inventory: MATCH, WHERE, LET, FILTER, FOR/UNWIND, WITH, NEXT, RETURN, INSERT, CREATE (compatibility
extension), DELETE, DETACH DELETE and SHOW (catalog extension). Parameters, six aggregates and
implicit/ISO GROUP BY execute. Core scalar functions and CAST execute; graph selection and
language DDL remain outside the profile.
Label/type/index management is the session-bound C# schema API. The ISO decision and conformance
corpus are documented alongside the parser; this is a bounded ISO subset, not a full conformance
claim.

## Catalog introspection (C2)

`GraphSchema.Open(database, session)` already supplies in-process discovery of labels, relationship
types, property keys and indexes. C2 preserves that interface and makes the same catalog reachable
through textual requests on `GraphDatabaseSession`, whose
`DatabaseLanguageSession<GraphRequest>` base provides typed and text execution. Dedicated
`SHOW` statements are Cohesion GQL extensions, not ISO conformance claims. A catalog definition is
not a graph node: exposing it through `MATCH` would invent graph identities and relationships and
would reserve labels in the user graph. `SHOW` instead returns a typed result set with no fabricated
graph elements or persisted system data.

`GraphDatabaseServer.Create(engine, options)` exposes these statements to the existing generic
model-owned catalog exchange over the shared `Database.Client` connection infrastructure. The
composition root supplies an `IDuplexConnectionListener` through
`GraphDatabaseServerOptions.Listener` and owns the engine lifecycle; the server owns the listener
and its accepted sessions. Startup authentication binds each connection to one database. Typed
scalar result columns and rows use the Graph-owned codecs, including GUID identities and nullable
ownership values. The same `Execute` exchange now serves scalar `MATCH`, `CREATE`, `DELETE` and
`DETACH DELETE` through the engine session; ownership, cycle and mutation validation remain engine
responsibilities. Entity and path projections use `ExecutePaths`, which dispatches a
`GraphPathsQueryRequest` and writes one `Path` frame for each real engine path, followed by
`PathsComplete`. Ordinary `Execute` rejects unsupported entity-shaped values instead of producing
scalar stand-ins. [Graph.Client](../assimalign-cohesion-database-graph-client/design.md) provides
typed access to both exchanges. The catalog contracts below remain unchanged. No existing
interface gained a transport member.

Each statement has a fixed ordered column contract. All name columns are strings, identity columns
are GUIDs, and `IS_REQUIRED` and `IS_UNIQUE` are Booleans.

| Statement | Columns in result order |
| --- | --- |
| `SHOW LABELS` | `DATABASE_NAME`, `LABEL_ID`, `LABEL_NAME` |
| `SHOW RELATIONSHIP TYPES` | `DATABASE_NAME`, `RELATIONSHIP_TYPE_ID`, `RELATIONSHIP_TYPE_NAME` |
| `SHOW PROPERTY KEYS` | `DATABASE_NAME`, `DEFINITION_TYPE`, `DEFINITION_ID`, `DEFINITION_NAME`, `PROPERTY_KEY`, `DATA_TYPE`, `IS_REQUIRED` |
| `SHOW INDEXES` | `DATABASE_NAME`, `LABEL_ID`, `LABEL_NAME`, `INDEX_NAME`, `PROPERTY_KEY`, `IS_UNIQUE` |
| `SHOW CURRENT GRAPH TYPE` | `DATABASE_NAME`, `MODE`, `DEFINITION` |
| `SHOW OBJECT OWNERSHIP` | `DATABASE_NAME`, `DEFINITION_TYPE`, `DEFINITION_ID`, `DEFINITION_NAME`, `OBJECT_TYPE`, `OBJECT_NAME`, `OWNER`, `OWNING_SCHEMA` |

`DEFINITION_TYPE` distinguishes `LABEL` from `RELATIONSHIP TYPE`, including when both have the same
name. `DATA_TYPE` is the declared shared `DatabaseType` name, or null for an unconstrained key;
observed property values do not invent a declared type. Current node-property indexes are nonunique,
so `IS_UNIQUE` is false. `Storage` pages and physical index registrations stay internal. Definition
names and their child names retain the catalog's ordinal ordering; label definitions precede
relationship-type definitions. Definitions remain discoverable when the last graph element is gone.

Ownership follows SQL's `COHESION_SCHEMA.OBJECT_OWNERSHIP` vocabulary: `OBJECT_TYPE`, `OBJECT_NAME`
, `OWNER` (`Adhoc` or `Schema`) and nullable `OWNING_SCHEMA`. The owning schema is the
compiled/schema authority, never a graph namespace. Label and relationship-type rows report their
persisted owner. Property and index metadata has no independent ownership field: its rows report the
parent definition's authority because catalog mutation enforcement checks that parent. `OBJECT_TYPE`
is `LABEL`, `RELATIONSHIP TYPE`, `PROPERTY KEY` or `INDEX`; the definition identity disambiguates
children.

The executor reads all definitions and children using the operation's existing pinned MVCC snapshot.
Snapshot transactions retain their original visibility; ReadCommitted and auto-commit statements
observe catalog changes at statement start. Own uncommitted definitions are visible in the same
transaction, other sessions cannot see them, and rollback leaves no virtual rows behind. Dropping a
definition removes its property/index/ownership rows from fresh snapshots. Results are computed at
execution time and never materialized into the graph's persistent record space.

`SHOW` always targets the session's logical database. There is no database qualifier, server
listing, graph selection, filtering, projection, or mutation composition in this bounded extension.
An attempt to append a mutation clause returns `CG00007: Graph catalog introspection is read-only.`
before any writer lock or data mutation; hand-built ASTs have the same protection. Unsupported read
composition returns the ordinary syntax/binding diagnostic. Since no synthetic graph objects are
created, ordinary graph writes cannot address or change these result rows.

## Ordering and paging

The common row/path tail projects, removes DISTINCT duplicates, caches each sort key, sorts,
offsets and limits. Mutations run for every matched binding before this tail; paging does not reduce
an admitted mutation set. Unordered read LIMIT can stop upstream work; finite ordered pages
retain bounded top-N state for OFFSET + LIMIT under the memory/work budgets. Default NULL placement is Cypher-style last ASC/first DESC. Numeric
comparison is exact, ties retain input order and nested map keys are canonicalized once for sorting.
Preparation and comparisons check cancellation; comparer cancellation reaches ordinary rollback
without a List.Sort wrapper. EXPLAIN maps SortPage and SortKey. Invalid dynamic counts use
CG02013 before reads/writer locks, unsupported/non-finite CLR inputs CG03003 and missing
parameters CG05001. No new code, SQLSTATE, catalog format or wire version is introduced.
See [ORDER BY](../../../../database/graph/language/clauses/order-by.md) and
[OFFSET/SKIP and LIMIT](../../../../database/graph/language/clauses/limit-offset.md).

## Metadata and diagnostics

[GraphSchema](graph-schema.md) exposes database-wide ordinal, case-sensitive index and constraint
names through typed discovery/create/drop operations. [GraphConstraintMetadata](graph-constraint-metadata.md)
defines independently droppable type and existence rules. Type rules permit absent/null values;
existence requires a non-NULL value. Creation validates existing owner data. Named and identical
unnamed declarations remain independent; conflicting type rules are refused. SHOW PROPERTY KEYS
reports effective rules, while typed property discovery returns declared metadata. SHOW OBJECT
OWNERSHIP includes CONSTRAINT rows with inherited parent authority. SHOW CONSTRAINTS adds
eight fixed columns, including each rule's type and requiredness.

[Text schema DDL](../../../../database/graph/language/statements/index.md#schema-statements)
routes standalone commands through GraphSchema's shared index/constraint cores. Typed and
text schema writes require autocommit; admitted explicit-transaction writes report CG04025
and abort it, even for conditional no-ops. Argument checks precede admission. Index creation
discovers missing label/property tokens; text constraints also discover missing owner tokens.
Failure rolls discovery back with publication. Owner-posting validation and index backfill
charge statement work/memory (CG05004/CG05020); invalid limits retain CG08021. Typed writes
use engine ceilings and text requests may lower limits. Entity records and tree registrations use
format 5, and B-tree pages use format 3.

Catalog v2 introduced kind-5 constraints and v3 introduced graph types. Version 6 stores the
current graph-type mode and text-index kinds. Other versions fail with CG06019 before recovery
writes, including after an unclean shutdown. Recreate databases with earlier catalog records.

| Code | Named-schema condition (no assigned SQLSTATE) |
| --- | --- |
| CG01021 | Named index/constraint requested for DROP is absent |
| CG01022 | Schema property references a variable other than the FOR declaration |
| CG03008 | Database-wide schema name is already used |
| CG03009 | Duplicate constraint kind or incompatible property type rule |
| CG03010 | Existing data violates a new constraint |
| CG04025 | Typed/text schema write inside an explicit transaction; aborts it |
| CG06019 | Catalog record version differs from v6 |

Labels, relationship types and discovered property keys persist even when the last data object is
deleted. Discovery sees the session snapshot. With an open or absent type, new data can introduce
ad-hoc definitions. A supplied property definition can require a value and its database scalar
type. Adding a constraint validates
existing objects first. Unsigned integer values map to the next wider signed database type (`byte`
to Int16, `ushort` to Int32, `uint` to Int64, `ulong` to `Decimal`); persisted CLR types remain
unchanged. Unsupported property types are refused. Dropping an in-use label/type is refused. Schema
ownership is enforced on drop and every alter/index/property-metadata path with
`DatabaseObjectLockedException`, naming the object, owning schema and operation. An initial
directly marked definition is supported to exercise that enforcement path; compiled provisioning is
not included.

| Code | Meaning |
| --- | --- |
| `CK00001` | Unsupported language capability, reported on the parsed statement |
| `CG00001`–`CG00006` | Parser syntax/literal/bound errors; see language design |
| `CG00007` | Attempt to mutate catalog introspection results |
| `CG00010` | Unknown function spelling; parsed arity uses CG00002 |
| `CG00011` | SHORTEST count is missing or is not a positive Int64 literal; no SQLSTATE |
| `CG01016` | Search prefilter references a peer-path-only binding in the same MATCH; no SQLSTATE |
| `CG05001` | Invalid hand-built function arity/unbound argument; invalid pattern, variable binding, traversal or grouping/aggregate placement |
| `CG01002` | Unknown label or relationship type |
| `CG03003` | Proven incompatible function/CAST kind; schema/data mismatch, restricted deletion, invalid graph mutation or deterministic catalog identity/name/owner/index-target error |
| `CG05004` | Physical-work budget or runtime 64-hop trail limit exceeded |
| `CG05022` | Selected shortest-path node or relationship absent during active reconstruction; lifecycle refusals take precedence; no SQLSTATE |
| `CG07005` | Session/database binding mismatch |
| `CG06006` | Storage/index, malformed catalog record or open I/O failure, including wrapped causes; original InnerException retained |
| `CK06102` | Attached-index corruption retained beside leading CK06003 and additional CG06006; no assigned SQLSTATE |
| `CG04007` | Retryable catalog snapshot conflict, or aborted explicit transaction refusing statements/BEGIN/COMMIT until rollback; original cause retained |
| `CG03004` | MERGE equality is NULL, non-finite or non-scalar, proven or evaluated; no assigned SQLSTATE |
| `CG03005` | Bound MERGE node is NULL, absent or incompatible with its node pattern; no assigned SQLSTATE |
| `CG03006` | Repeated or already-bound MERGE node has labels or properties; no assigned SQLSTATE |
| `CG03007` | MERGE relationship variable was declared before the clause; no assigned SQLSTATE |
| `CK04002` | MERGE statement/session ended while the database is live, including lock waits and late grants; no assigned SQLSTATE |
| `CG04024` | Retryable stale Snapshot MERGE pattern decision; no assigned SQLSTATE |
| `CG05023` | Invalid bound MERGE pattern lock identity; no assigned SQLSTATE |
| `CG05008` | Statement too complex for available stack (SQLSTATE 54001) |
| `CG02009` | Catalog metadata or graph element exceeds the 8,092-byte record, or indexed property exceeds the 1,016-byte key bound |
| `CG01010` | Warning: read names an unknown label; GQLSTATUS 01N50 |
| `CG01011` | Warning: read names an unknown relationship type; GQLSTATUS 01N51 |
| `CG01023` | Warning: read-only statement names an entity property unknown throughout the statement-visible catalog; no SQLSTATE |
| `CG06012` | Database offline after durable storage failure |
| `CG02013` | Evaluated value error: non-Boolean condition, invalid arithmetic/concatenation/access, zero divisor, overflow, non-finite result, function/CAST kind, conversion or domain failure, computed temporal property, SUM/AVG nonnumeric operand or constructed/collected value/row limit |
| `CG01014` | Caller parameter keys collide after stripping one sigil |
| `CG01015` | Duplicate final RETURN column name, compared ordinally and case-sensitively; rejected before reads/mutations, including empty matches and EXPLAIN; no SQLSTATE assigned |
| `CG07016` | Possible composite wire projection without negotiated graph.composite-values; before reads, writer locks or writes, even for empty matches or skipped branches; no SQLSTATE assigned |
| `CG06017` | Unsupported graph record or tree-registration format on open, including formats 1, 2, 3 and 4; requires format 5 and recreation, with no upgrade path or assigned SQLSTATE |
| `CG06018` | Missing journal/backup, incomplete creation or unrecoverable files on create/open; no assigned SQLSTATE |
| `CG09019` | Database/resource disposed during admitted execution, result streaming or a wire lifetime guard; ExecutionFailure preserves the session; no assigned SQLSTATE |
| `CK06003` | Detected storage corruption; DatabaseCorruptionException names database and optional page, retains the storage cause and advises a verified backup; no SQLSTATE |

[MERGE](../../../../database/graph/language/statements/merge.md) executes whole-pattern match/create
with ordered ON CREATE/ON MATCH SET. Snapshot conflicts use CG04024; ReadCommitted refreshes and
re-matches. CG05023 guards pattern-lock identities. Graph record/tree-registration format remains 5.

Reads, statements, transactions and create/open translate storage corruption, including coded and
aggregate causes. A damaged read fails instead of omitting nodes/relationships; legitimate
reclamation still reads as absence. Wire ExecutionFailure carries the common code and preserves
the connection. See [DatabaseCorruptionException](../assimalign-cohesion-database/database-corruption-exception.md)
for the public API and additional open-time codes.

Planner/data errors carry stable codes in `DatabaseException.Diagnostics` with code-free messages.
Unknown labels/types in optional clauses warn with CG01010/CG01011 while preserving NULL-extended
rows; a later unmatched mandatory clause can still empty the result. Kernel aborts cross the engine
boundary as `DatabaseTransactionAbortedException`; deadlocks retain their specialized subtype.
Ownership uses the shared dedicated exception rather than an invented graph ownership code.

## Named savepoint admission

[SAVEPOINT, RELEASE and ROLLBACK TO](../../../../database/graph/language/statements/transactions.md#named-savepoints)
use exact decoded names and newest-duplicate lookup. CK04012 requires an explicit bound
transaction and CK04013 identifies an absent name. Incomplete undo reports CK04009 and permits
only rollback to the same or an outer retained scope, or whole rollback. Ordinary Graph
statement failure still aborts the transaction with CG04007 and needs whole rollback. None
of these codes has a SQLSTATE. Pool return clears every savepoint.

Database disposal precedes the live CK04009 fence. Direct transaction controls, refusals and
commit throw ObjectDisposedException; wire execution retains the existing CG09019 code.
Within a savepoint, a matched MERGE with no data writes uses memory-only admission for its lock
tracker, without durable writer enrollment, a journal record or a physical undo bracket. A
transaction containing only that work commits without a durability wait. Root ends still drain
admitted bookkeeping; rollback-to restores tracker state and its memory charge before releasing
scoped grants.

## Unknown entity properties

Read-only planning resolves statically named entity properties against a database-wide,
snapshot-visible directory of declared keys and stored discoveries, including unlabeled writes
and schema-owned definitions. Earlier writes in the transaction count; rollback removes a
discovery, while removing the value retains it across reopen. Map fields, dynamic subscripts
and every writing statement skip CG01023 analysis, including correlated reads.

One Warning diagnostic per ordinal name retains its first occurrence's span when present;
pattern keys and unlocated typed nodes have none. Typed DatabaseResult.Diagnostics and the
negotiated wire Diagnostics channel preserve normal results and transaction state. EXPLAIN
also reports warnings. Neo4j warns per occurrence and retains tokens after rollback; Cohesion
deduplicates names and undoes discovery with the write. See [application rules and example](../../../../database/graph/language/expressions/property-access.md#unknown-property-warnings).

## Lifecycle and delivery

Engine construction starts WAL-flush, page-writeback, checkpoint and version-purge workers, exposed
through `Workers`. State is Running until a worker fails (Faulted) or disposal begins (Disposed).
Disposal is idempotent: stop and join workers, abort outstanding transactions, durably flush and
close each database. Logical commits are synchronous through the coordinator even when physical
grouped durability is configured. The flush worker still services the storage group-commit seam.

Names are single path components, directory lookup is case insensitive, and enumeration includes
persisted databases not yet open in memory. Root-builder `AddGraph` captures a deferred engine
factory without Hosting dependencies. Engine packages ship in the App.Database framework;
Graph.Client ships separately as a NuGet-only package, with all solution, CI and release-inventory
entries. Model security policies, replication, Hosting/ApplicationModel changes and
compiled-schema provisioning remain out of scope. The graph server uses the shared authenticator
rather than adding graph-specific authentication contracts. No reflection or runtime code
generation is used.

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
Evidence: `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/VersionPurgeRefusalTests.cs`.

## Composite values and wire framing

[List comprehensions](../../../../database/graph/language/expressions/list-comprehensions.md)
and [slices](../../../../database/graph/language/expressions/list-slices.md) execute with lexical
iterator scopes and propagated element shapes. NULL sources return NULL, empty sources return [];
filters accept only TRUE. Scalar projections from entity lists cross Execute; entity-producing
wire results retain CG05001. Complete scalar property results work in MATCH/INSERT/SET and MERGE.
List-valued properties retain CK00001. Visited/copied elements consume statement work; temporary
sources and nested results share its retained-memory ledger. Failure releases grants and rolls back
writes. No disk or wire format changes apply; graph.composite-values still gates composite results.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG00012 | Slice omits both bounds; planning refusal including EXPLAIN | — |
| CG01017 | Missing/empty iterator declaration in a direct AST | — |
| CG02014 | Invalid list source or slice-bound kind/range | — |
| CG05024 | Aggregate inside comprehension predicate/projection | — |
| CG01018 | Missing/empty reduce/list-predicate declaration or identical reduce names | — |
| CG02015 | Reduce/list-predicate source is neither list nor NULL | — |
| CG05025 | Malformed reduce/list-predicate body/quantifier AST or body aggregate | — |
| CG05026 | Reduce shape/type planning exceeds 65,536 node visits or closure steps | — |

[Reduce](../../../../database/graph/language/expressions/reduce.md) and
[list predicates](../../../../database/graph/language/expressions/list-predicates.md) reuse lexical
frames and shared execution work/memory. Sources evaluate once; reduce evaluates its seed only
for non-NULL input, then folds in order. Predicates stop only on a decisive value. Known invalid
source/test kinds fail planning even on empty input and under EXPLAIN; all names and body aggregate
placement validate before execution. Planning closure has its own cancellable 65,536-step cap.

[GraphValueCodec](../assimalign-cohesion-database-graph-protocol/graph-value-codec.md) is public in Graph and shared with its client through the
existing reference. graph.composite-values adds no message type or protocol version. Negotiated
Execute/ExecutePaths parameters use its components, including scalar parameters. Result column
bit 7 marks possible composites. Marked cells use tag 0 plus a scalar component or tag 1 plus a
little-endian length and GraphValueCodec component; unsigned and Decimal scalars use the latter. Unmarked
scalar columns keep their baseline bytes and avoid a preflight pass. Direct COUNT projection metadata is Int64; other query metadata stays unknown.

Values allow depth 64 (root zero), 65,536 total values and 16 MiB encoded bytes, counting UTF-8,
escaping and framing. A row also fits 16 MiB. Invalid referenced trees fail planning with CG03003;
constructors enforce bounds during evaluation inside the transaction with CG02013. Header sizes
check before locks and row sizes before commit, so a refused result leaves no statement writes
committed. Possible composite results without negotiation fail CG07016 statically before data
access, including skipped branches and empty matches. Stored properties/index keys stay scalar;
there is no catalog/storage format change. Path frames and GraphPathResult are unchanged.

## Graph wire family

Catalog decode failures use CG06006, snapshot conflicts use structured CG04007, and disposal
inside admitted execution or at a wire lifetime guard uses CG09019. Each is ExecutionFailure
and leaves the authenticated session ready. An explicit transaction aborted by a failed admitted
statement requires rollback before more work. Pre-statement direct-API guards retain
ObjectDisposedException. A disposed protocol reader/writer instead faults the session without
attempting another error write, including the generic Internal response.

After a successful autocommit, a non-OutOfMemoryException cleanup failure preserves success and
releases the session hold. The coordinator retains any remaining snapshot pin until shutdown.
Applications should not retry the committed statement because of its cleanup warning.

### Batched path delivery

The server coalesces complete Path frames into pooled batches bounded by 64 KiB, including
frame headers, or 32 frames. It checks elapsed time between already-materialized paths and
flushes after 10 ms, and explicitly flushes diagnostics, errors and completion. This is a
cooperative boundary rather than a timer or latency guarantee. A frame larger than the batch
is written alone and retains the 16 MiB payload limit. There is no aggregate result cap.

Path encoding measures first and writes into rented storage; the server returns that cleared
storage only after the writer has copied or sent it. Writes await transport backpressure.
The session pump serializes writer access, and teardown joins it before buffers are returned.
Path bytes, repeated entities, ordering, protocol version and capabilities are unchanged.

A failed batch or standalone transport write faults the batched writer. Later writes and
flushes throw IOException, so the session closes without appending a best-effort error to an
uncertain stream. A separate flush failure after a successful write does not fault the writer;
soft-stop cancellation of the final Ready flush can still permit its terminal Unavailable
notice. A disposed path latency/completion flush closes the session as a transport fault,
without translating it into CG09019 or trying a second write. See
[shared batching](../assimalign-cohesion-database-protocol/design.md#bounded-batches-and-borrowed-payloads).

### Path performance counters

Provider `Assimalign.Cohesion.Database.Graph` emits Verbose event 15, PathPhaseCompleted,
under Sessions, with sessionId, phase (Execute, Encode or Send) and durationMilliseconds.
Its cumulative polling counters are maintained independently of listeners:

| Counters | Meaning |
| --- | --- |
| path-execute-calls / path-execute-milliseconds | Attempted path executions and total time, including parsing, planning and materialization |
| path-encode-calls / path-encode-milliseconds | Attempted per-path encodings and total time |
| path-send-calls / path-send-milliseconds | Attempted Path handoffs and total time, including backpressure and latency flush waits |

Failure and cancellation still close an attempted phase. Diagnostics and PathsComplete do not
increment Path send counts or timings. These timings do not attribute the completion flush to
a path. [Client decode/queue counters](../assimalign-cohesion-database-graph-client/design.md#path-performance-and-diagnostics)
and [protocol transport counters](../assimalign-cohesion-database-protocol/design.md#protocol-eventsource)
complete the view; none is a wire packet count or durability setting.

### Graph EventSource cleanup warning

Enable `Assimalign.Cohesion.Database.Graph` to observe cleanup independently of statement outcome.

| ID | Event | Level | Payload |
| --- | --- | --- | --- |
| 13 | `StatementCleanupFailed` | Warning | `database`, `exceptionType`; cleanup failed after successful autocommit |

The event includes the exception type, without exception text or graph values. OutOfMemoryException
is not suppressed. See [failure and cleanup tests](../../../../database/graph/language/diagnostics.md#negotiated-wire-diagnostics).

### Frames and sessions

`GraphProtocol.Family` fixes the graph vocabulary for an accepted connection. Shared
`ProtocolChannel` handles framing and validates every type against the bound family; Graph owns all
request/result payloads. The endpoint selects Graph before startup. No model discriminator is added
to startup, and a connection or client pool cannot change families. Other endpoints may use the same
model-scoped bytes for other meanings; shared codes 1–4 and 10–13 retain their meanings.
Diagnostics uses shared byte 14; 15–63 remain reserved. Bytes 5–9 retain Graph's deployed catalog exchange. The path extension uses 64–66.
This follows the shared lexer/parser and per-model grammar precedent.

Current startup negotiates shared protocol **2.1**, optional structured diagnostics and
[graph.composite-values](../assimalign-cohesion-database-graph-protocol/graph-protocol.md). Without composite negotiation, result/parameter
payloads retain baseline encoding. Error payloads remain unchanged. Unknown major versions receive shared `UnsupportedVersion`. Compatible negotiation
chooses the smaller server/requested minor. The wire envelope is unsigned 32-bit big-endian payload
length, one type byte, then the payload. The length excludes the five-byte header and cannot exceed
16,777,216. Integers below are big-endian. A string is a nonnegative signed `int32` UTF-8 byte
length followed by those bytes. There is no padding.

| Byte | Direction | Payload |
| --- | --- | --- |
| 5 (`Execute`) | Client → server | GQL string; `int32` parameter count; repeated parameter-name string, `int32` encoded-value byte length, value bytes |
| 6 (`ResultHeader`) | Server → client | `int32` column count; repeated name string and type byte: DatabaseType in bits 0–6, negotiated composite-column flag in bit 7 |
| 7 (`ResultRow`) | Server → client | One value per column: unmarked scalar component; marked tag 0 plus scalar, or tag 1 plus little-endian Int32 length and GraphValueCodec component |
| 8 (`ResultComplete`) | Server → client | `int64` affected count. Read-only statements report −1. Writes report their mutation count, including when they return rows. |
| 9 (`Transaction`) | Client → server | Reserved legacy identifier; server rejects it with `ProtocolViolation` |
| 64 (`ExecutePaths`) | Client → server | The same GQL/parameter payload as byte 5, requesting path-shaped results |
| 65 (`Path`) | Server → client | Ordered node and relationship sequences in the format below |
| 66 (`PathsComplete`) | Server → client | Exactly eight bytes: nonnegative `int64` count of Path frames in this exchange |

Without graph.composite-values, parameters and tuples retain `DatabaseValueCodec` encoding; the precise scalar tags,
numeric transforms and variable-length escaping are specified in the unchanged SQL scalar wire
encoding (`cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/docs/WIRE-PROTOCOL.md`).
The catalog response is Header, zero or more Row frames, Complete; command responses may have only
Complete. A shared Error ends the current exchange without Complete. Existing SHOW statements and
their ordered column contracts above remain supported by `GraphDatabaseServer`. Its channel is
bound to `GraphProtocol.Family` once, before the handshake. Path messages transport the engine's
real `GraphPathsQueryResult`, without changing the existing payload definitions. A path response
contains zero or more Path frames and one PathsComplete; a shared Error terminates either exchange
without a completion frame. Statement errors leave a completely consumed exchange reusable.
Malformed or out-of-order frames are protocol violations. Server/client acceptance tests use the
production `GraphDatabaseServer` and `Graph.Client` over `Connections.InMemory`.

### Path payload

A Path payload consists of the following fields, with no trailing bytes:

1. `int32 nodeCount`, followed by `nodeCount` node records in traversal order.
2. `int32 relationshipCount`, followed by `relationshipCount` relationship records in traversal order.

The other family layouts remain prose-only. `Execute` (5) and `ExecutePaths` (64) share one payload:
bytes 0–3 hold the signed 32-bit big-endian statement length `S`, the statement starts at byte 4,
and bytes `4 + S` –`7 + S` hold the signed 32-bit big-endian parameter count. Each parameter then
starts at some byte `Q` with a signed 32-bit big-endian name length `N` at `Q`, `N` name bytes at
`Q + 4`, a signed 32-bit big-endian encoded-value length `V` at `Q + 4 + N`, and `V` tuple-codec
bytes at `Q + 8 + N`. `ResultHeader` (6) starts with its signed 32-bit big-endian column count at
bytes 0–3; each repeated column has the same four-byte name length and name bytes followed by one
`DatabaseType` byte. `ResultRow` (7) is self-delimiting tuple components from byte 0 through the
payload end. The `ResultComplete` (8) encoder emits one signed 64-bit big-endian affected count at
bytes 0–7. `Transaction` (9) is reserved and has no accepted graph payload. `PathsComplete` (66) is
exactly a nonnegative signed 64-bit big-endian path count at bytes 0–7 with no trailing bytes.

A valid Path always contains a first node, so its payload has an exact 16-byte fixed prefix. At
payload-local bytes 0–3 (bits 0–31) is the positive signed 32-bit node count in big-endian order;
bytes 4–11 (bits 32–95) are the first node's nonzero unsigned 64-bit identity in big-endian order;
and bytes 12–15 (bits 96–127) are that node's nonnegative signed 32-bit label count in big-endian
order. Its length-prefixed labels and property map follow, then any remaining node records, the
relationship count, and the repeated relationship records described below. The packet view below
shows this exact fixed Path prefix; all variable and repeated tails remain in prose.

```mermaid
packet-beta
0-31: "Node count (positive i32, big-endian)"
32-95: "First node ID (nonzero u64, big-endian)"
96-127: "First node label count (nonnegative i32, big-endian)"
```

A node record contains `uint64 id`, `int32 labelCount`, that many label strings, then a property
map. A relationship record contains `uint64 id`, `uint64 fromNodeId`, `uint64 toNodeId`,
relationship-type string, then a property map. Identities are nonzero, database-local unsigned
integers; their entire 64-bit range is preserved. Counts are nonnegative and bounded by the
remaining payload before allocation. Each path contains at least one node and exactly one fewer
relationships than nodes. Relationship `i` connects node `i` and node `i+1`; either direction is
permitted. `From`/To always retain the graph's stored edge direction, including during reverse
traversal. A one-node path has zero relationships; repeated nodes, cycles and self-loops remain
representable.

A property map is `int32 propertyCount` followed by property-name string and tagged value for each
property. Names are ordinal and unique within the map; map entry order is not significant. Graph's
scalar tags preserve the existing engine's numeric runtime types, including unsigned types absent
from the shared catalog tuple codec. Their precise payloads are:

| `Tag` | Value | Bytes after tag |
| --- | --- | --- |
| 0 | null | None |
| 1 | false | None |
| 2 | true | None |
| 3 | string | Length-prefixed UTF-8 string |
| 4 | byte | One unsigned byte |
| 5 | sbyte | One two's-complement byte |
| 6 | Int16 | Two-byte two's-complement integer |
| 7 | UInt16 | Two-byte unsigned integer |
| 8 | Int32 | Four-byte two's-complement integer |
| 9 | UInt32 | Four-byte unsigned integer |
| 10 | Int64 | Eight-byte two's-complement integer |
| 11 | UInt64 | Eight-byte unsigned integer |
| 12 | Single | Four-byte IEEE-754 binary32 bit pattern |
| 13 | Double | Eight-byte IEEE-754 binary64 bit pattern |
| 14 | `Decimal` | Four 32-bit words: low, middle, high 96-bit unsigned coefficient limbs, then flags |

`For` `Decimal`, flags bit 31 is the sign, bits 16–23 hold the scale 0–28, and all other bits must be
zero. Its value is `(-1)^sign × coefficient / 10^scale`. Each word is big-endian; limb order is
low, middle, high. Single and Double must be finite. Unknown tags, duplicate property names,
malformed lengths/counts, zero IDs, disconnected relationships and extra path bytes are protocol
violations. Node labels and relationship types remain model strings; no fake table schema is
introduced.

After Ready, the path client sends ExecutePaths and consumes zero or more Path messages followed
by one PathsComplete, or a shared Error with no completion. Requests are serialized. The
completion count must match received paths; zero matches requires count zero. Each path fits one
frame. The client decodes each Path once through `DatabaseProtocolExchange<bool>` and a one-slot
bounded queue, retaining its lease until the producer completes or is joined after disposal.
Consuming PathsComplete or a terminal ParseFailure/ExecutionFailure before any Path permits
reuse; an error after Path output, cancellation or early disposal discards the connection.
Engine materialization is bounded by the existing traversal limits; the client does
not promise unbounded graph traversal. Codecs perform static, explicit encoding and decoding with
no reflection or runtime serializer metadata.

The sequence shows the graph-owned path exchange within the shared connection lifecycle:

```mermaid
sequenceDiagram
    participant Client as Graph consumer
    participant Session as Graph path endpoint
    participant Engine as Graph engine
    Client->>Session: Startup / authentication
    Session-->>Client: Ready
    Client->>Session: ExecutePaths (GQL, scalar parameters)
    Session->>Engine: Execute graph query
    loop Each matched path
        Engine-->>Session: Ordered nodes and relationships
        Session-->>Client: Path (identities, labels, properties, directions)
    end
    Session-->>Client: PathsComplete (path count)
    Client->>Session: Terminate
```

## Phase 29: deferred hosting composition

The owner-approved `Database` hosting composition
(`cohesion/docs/programs/DATABASE_HOSTING_DESIGN.md`) is implemented as
`AddGraph((context, engine) => ...)` on `IDatabaseApplicationBuilder`. This replaces
`AddGraphDatabase`. The model callback runs during application `Build` and receives an
`GraphDatabaseEngineBuilder`. It configures the complete option set, including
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

`GraphDatabaseEngine.Create(options)` remains the standalone entry point. `Application` factory
registrations are application-owned; instance registrations remain caller-owned, including their
nested components. All four named database operations now take `DatabaseName`, with the existing
implicit string conversion preserving ordinary literal call sites. Empty/default names are rejected.

Storage selection is configured through GraphDatabaseEngineOptions.RootPath: a path selects
file-backed storage and omitting it selects memory. The former IGraphStorageStrategy interface
has been removed from the public API; GraphStorageStrategy is internal to the engine and its tests.

`GraphDatabaseEngine.CreateBuilder()` exposes the model builder for the concrete hosting builder's
`AddEngine(name, build => ...)` overload. The consumer assigns resolved configuration/service
values, registers nested server/worker factories, and returns `Build()`; the model package still
never sees DI. There is no generic production orchestration over `IDatabaseEngineBuilder`; the base
contract supports model-agnostic worker composition, demonstrated by tests exercising the public
factory through that base interface.

## Connection contracts

The server accepts `IDuplexConnection` values through `IDuplexConnectionListener`:
framed database traffic requires the byte-pipe contract. The transport listener's live
`Connections` collection is observational; the server owns every connection it accepts,
performs its I/O, and drains, aborts or disposes it during shutdown. Disposing the listener
alone does not close accepted connections. `ConnectionClosed` signals local close, abort,
peer close and, at the latest, completion of connection disposal.

### Breaking changes from 10.0.0-preview.1 (#1459)

`GraphDatabaseServerOptions.Listener` changes from `IConnectionListener?` to
`IDuplexConnectionListener?`. Changing the property's getter and setter signatures breaks
preview.1 binaries and source that supplies a listener typed only as `IConnectionListener`.
This preview break is accepted under owner decisions 15 and 58. Rebuild consumers and use
`IDuplexConnectionListener` for listener variables and custom implementations. Custom listeners
can derive from `DuplexConnectionListener`, supply `Id`, and implement `AcceptCoreAsync`
returning `ValueTask<IDuplexConnection>`; the base handles shared accept dispatch and live
connection tracking. Custom byte-pipe connections derive from `DuplexConnection` or implement
`IDuplexConnection`. Built-in duplex listeners already satisfy the new contract. Database wire
framing, handshake and model messages are unchanged.

## Declared dependencies

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.Database.Graph.Protocol` | `CohesionSharedSource` |
| `Assimalign.Cohesion.Database.Graph.Protocol` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Execution` | `CohesionSharedSource` |
| `Assimalign.Cohesion.Database` | `CohesionSharedSource` |
| `Assimalign.Cohesion.Database` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Connections` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Graph.Language` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Storage` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Transactions` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Types` | `CohesionProjectReference` |
| `Assimalign.Cohesion.Database.Indexing` | `CohesionProjectReference` |

[Assembly overview](index.md) · [Examples](examples/index.md)

## T1 scalar planning and EXPLAIN

WHERE and RETURN execute the [expanded scalar grammar](../../../../database/graph/language/expressions/operators.md)
with three-valued logic and CG02013 value errors. Parameters bind in WHERE, RETURN and property maps,
preserving runtime scalar/list/map values; normalized collisions use CG01014. EXPLAIN performs normal parameter,
binding and provisioning checks, then returns DatabasePlanDescription without executing writes.

RETURN accepts computed/aliased expressions, DISTINCT/ALL, named-binding star and standalone
evaluation. Columns follow source item order; star follows first declarations, with a named path
before its elements. Implicit names use normalized source text, or rendered syntax for source-free
ASTs. Final duplicate names fail CG01015 before execution. DISTINCT compares complete tuples and
retains the first representative's types; it does not reduce mutation counts. Entity/path equality
uses identities and ordered traversal, independently of materialization. Arithmetic uses Double
for floating operands, otherwise Decimal for decimal/ulong, otherwise checked Int64; comparison
and DISTINCT use exact values as described above.

Embedded rows can contain GraphNode, GraphRelationship and GraphPath. Wire Execute checks planned
result kinds before data reads, writer locks or mutation and rejects possible entity-valued columns with
CG05001 directing callers to ExecutePaths, including on empty inputs. EXPLAIN remains scalar.
Path requests require one bare bound entity/path from read-only composition, including DISTINCT or
star over one binding; invalid shapes use CG05001 before duplicate-name validation. A binding
supplied only by optional clauses is rejected with CG05001 during planning, even when all actual
rows would match. A mandatory clause may bind or subsequently constrain the returned entity/path.

Protocol 2.1 sends bounded Warning/Error diagnostics before scalar/path completion or Error.
[GraphPathResult](../assimalign-cohesion-database-graph-client/graph-path-result.md) exposes completion
warnings at EOF. A terminal pre-output path refusal leaves the session usable. See the complete
[GQL diagnostic table](../../../../database/graph/language/diagnostics.md).

## Aggregation and grouped results

The [aggregate pipeline](../../../../database/graph/language/functions/aggregate-functions.md)
uses exact numeric/structural grouping and DISTINCT keys. Every nonaggregate RETURN item becomes
an implicit key; ISO GROUP BY lists those keys or names, with () for no keys. A keyless empty
input produces the aggregate identities. GroupAggregate precedes projection, DISTINCT and sorting;
ORDER BY honors aliases that shadow input variables. Match bounds and mutation inputs are unchanged.

COUNT returns Int64, with Int64 wire metadata for a direct COUNT projection. SUM retains exact
integral and Decimal subtotals, promotes once to Double for floating inputs, and uses Decimal if
any retained input is Decimal/UInt64. Decimal SUM retains input scale; AVG returns Double unless
Decimal is present and rounds a Decimal average once. Invalid operands/overflow use CG02013.
COLLECT_LIST skips NULL, preserves order and observes composite limits during accumulation.
Malformed/nested/misplaced aggregates and group mismatches use CG05001; no SQLSTATE is assigned.

Negotiated GraphValueCodec tag 7 preserves Decimal's four 32-bit words, including scale. Lists
require graph.composite-values; COUNT does not. ExecutePaths keeps its projection-shape rejection.
EXPLAIN adds GroupAggregate without evaluating arguments, and aggregate value failures roll back
statement mutations. GraphAggregateTests and GraphAggregateWireTests cover local and both transports.

## Quantified expansion

[Quantified paths](../../../../database/graph/language/patterns.md#quantified-paths) use the outer path mode (default TRAIL),
with lists for variables inside repeated segments. Zero repetitions join both outer endpoint
constraints on one node and bind empty lists. Source order survives right/left index anchoring.
Only outer singleton entities can anchor. Repeated property maps apply at every occurrence.
The heap-based expansion frontier retains depth-proportional search state; materialized results
still have the existing budgets. Runtime unbounded paths fail CG05004 at a qualifying 65th
relationship before endpoint tests if that branch is visited. An unordered read LIMIT can stop
upstream before visiting it. EXPLAIN Expand detail reports
quantifier bounds, body_hops and the resolved mode; an empty max means unbounded.
Group/singleton conflicts and invalid group access use CG03003; invalid direct AST paths use
CG05001. Wire composite admission (CG07016) precedes the entity-list gate (CG05001).
No storage/catalog/wire format changes are needed.

## Scalar evaluation and transaction clock

[Scalar functions and CAST](../../../../database/graph/language/functions/scalar-functions.md)
validate signatures during planning/EXPLAIN, including empty matches. Strict NULL returns NULL;
dynamic kind/domain/conversion errors use CG02013. Proven incompatible kinds use CG03003,
invalid hand-built arity/unbound arguments CG05001, and unknown calls CG00010 (no SQLSTATE).
Entity result shapes drive static wire admission before reads or writes; scalar properties of
computed entities remain legal. Composite outputs use the existing negotiation and bounds.

Graph captures one UTC instant before starting a transaction and passes it to every evaluator.
Explicit transactions reuse it across rows, stages and statements, including ReadCommitted;
autocommit captures once per statement. The clock seam remains internal and adds no public option.
CURRENT_DATE returns its UTC DateOnly; CURRENT_TIMESTAMP returns its UTC DateTimeOffset.
Temporal values compare/order but cannot be stored properties. The language reference documents
numeric type retention, half-away rounding, code-point substring and SQL CAST/Neo4j conversion
differences. No catalog/storage/wire format changes are required.

## Working copies and update isolation

GQL [SET/REMOVE](../../../../database/graph/language/clauses/set.md) keep statement-local entity
working copies. Rows observe earlier rows; items execute left to right. Carried lists/maps/paths
refresh after each stage; later scans, seeks and endpoint functions consult the working copy.
INSERT reserves stable IDs and publishes final nodes before final relationships. Each changed
entity publishes one format-5 replacement; type-exact no-ops publish nothing. Changed-then-restored
entities still count and publish, preserving Snapshot conflicts.

Snapshot writers use first-updater-wins and old snapshots retain records and index/adjacency
entries. ReadCommitted mutations retake the statement snapshot after the writer lock and replan
against captured parameters; queued increments serialize. GraphDatabase adds no public update
verb; the sealed [GraphStore](graph-store.md) adds
UpdateNodeAsync/UpdateRelationshipAsync and accepts complete records for create.

Row-returning mutations carry direct affected counts through the existing ResultComplete frame.
EXPLAIN adds Set/Remove stages and UpdateEntity children. No wire-format change is required.

## Database creation, open and drop

File-backed Graph databases require their original graph.dat, graph.log and graph.bak.
Create and open refuse a missing journal or backup with CG06018 in DatabaseException.Diagnostics;
neither operation recreates a sidecar, even beside an empty, cleanly closed database. Preserve an
ambiguous file set and restore the complete backup: a lost journal can contain acknowledged commits.

A leftover directory without its data file is DatabaseNotFoundException on open, retaining CG06018.
A data file no larger than one page is an incomplete create, since successful creation flushes two
pages. These known incomplete cases direct DropDatabaseAsync followed by CreateDatabaseAsync;
ordinary create does not adopt them. Drop removes graph.dat before deleting the remaining directory.

A partial final data page goes through WAL recovery. An uncommitted torn extension at the tail is
tolerated and overwritten by the next allocation, preserving committed content. Unrecoverable
corruption uses DatabaseCorruptionException / CK06003 with CG06018 retained as an additional
diagnostic and verified-backup recovery advice. Transient storage I/O, including a full
pinned buffer pool, instead asks callers to retry OpenDatabaseAsync after resolving the condition,
without drop or backup advice. The shared storage format is 4; Graph records remain at format 5.

### Lifecycle API

```csharp
public new ValueTask<GraphDatabase> CreateDatabaseAsync(DatabaseName name, CancellationToken cancellationToken = default);
public new ValueTask<GraphDatabase> OpenDatabaseAsync(DatabaseName name, CancellationToken cancellationToken = default);
public ValueTask DropDatabaseAsync(DatabaseName name, CancellationToken cancellationToken = default);
```

Disposed engines throw ObjectDisposedException; cancellation throws OperationCanceledException.
Invalid names use DatabaseName validation, and an existing completed database rejects create.
The file-set code is an Error diagnostic with no assigned SQLSTATE. Declared Build also refuses
missing sidecars without writing replacements; declared databases cannot be dropped.

On a fresh in-memory engine:

```csharp
using Assimalign.Cohesion.Database.Graph;

await using var engine = GraphDatabaseEngine.Create("sales-engine", new());
var database = await engine.CreateDatabaseAsync("sales");
await database.DisposeAsync();
var reopened = await engine.OpenDatabaseAsync("SALES"); // reopens the same logical database
await engine.DropDatabaseAsync("sales");
```

See [database lifecycle](../../../../database/graph/index.md) and the GraphDatabaseNameTests
file-set refusal, crash recovery and transient-open cases.

## Engine failure boundaries

Storage and index failures use CG06006 in Diagnostics with ordinary embedded messages;
only wire formatting adds the prefix. Begin and operations share the translator. Attached-index
damage becomes DatabaseCorruptionException / CK06003 and retains CK06102 and CG06006
with the index cause/page. Existing offline classifications remain in force. I/O open failures
release resources and publish no database; resolve the condition and retry. Failed operations
abort explicit transactions until rollback; wire ExecutionFailure keeps the session.

Catalog snapshot conflicts translate to
[DatabaseTransactionAbortedException](../assimalign-cohesion-database/database-transaction-aborted-exception.md)
with CG04007. Deterministic identity reuse/rename, identity/name mismatch, retargeted index
properties or missing owners use CG03003. Malformed catalog records use CG06006; oversized
encoded metadata uses CG02009. Disposal during execution or coordinator end refusal uses
CG09019 and retains its cause. Storage/index/I/O failure takes precedence over accompanying
disposal or catalog conflict, while kernel abort/unconfirmed-commit outcomes keep their type.

An aborted-transaction refusal is DatabaseException with an Error diagnostic CG04007 and
ordinary unprefixed Message text; InnerException retains the original failure. The wire adds
`CG04007: ` once. Rollback clears the refused transaction before embedded session reuse.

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

See [GraphDatabaseServerOptions](graph-database-server-options.md) for signatures and configuration.

### Terminal drain diagnostics

Provider `Assimalign.Cohesion.Database.Graph` reports terminal-session deadline aborts:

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

## Streaming execution budgets

Read operators pass owned slot bindings incrementally; retaining operators copy or acquire ownership before requesting the next row. LIMIT without ORDER BY can stop upstream read expansion. Ordered finite pages use top-N bounded by OFFSET + LIMIT; grouping consumes its input incrementally. Mutations acquire the writer lock before their stages and materialize complete mutation target tables, so paging never reduces admitted writes. Final row/path results remain materialized before wire output.

`GraphDatabaseEngineOptions.QueryMemoryBudget` defaults to 256 MiB and `QueryWorkBudget` to
1,000,000 units; both are positive engine ceilings copied at creation. Retained rows, values,
groups, DISTINCT/sort state, writer overlays, cursor batches, merge heads and traversal state share
deterministic statement-local memory accounting. Shared containers and supported immutable leaves,
including small strings, byte arrays and boxed scalars, are counted once across operators without
duplicate owner bookkeeping charges. Physical work includes visited anchors, selected relationship
candidates, merge initialization, dead ends and FOR elements. This is retained-state accounting,
not a process heap limit.

Text-index extraction and posting maintenance are an exception to the 100,000-row envelope;
see [write costs and capacity](../../../../database/graph/language/statements/create-index.md#write-costs-and-capacity).

Default options admit 100,000 one-property rows for SET, FOR … INSERT, RETURN n and QueryPaths;
the ten-times-larger regression workloads refuse with `CG05020`. Wider rows and retained
intermediate stages reduce capacity. Raise the server engine ceilings for larger workloads.
`TraverseAsync` also uses both ceilings and now refuses beyond 1,000,000 work units by default
with `CG05004`, replacing its previously uncapped work.

In-process GraphQueryLimits can lower MemoryBytes and/or WorkUnits; omitted members inherit the engine ceiling and requests cannot raise it. GraphQueryRequest/GraphPathsQueryRequest add limits overloads, and GraphTraversal.Limits uses the same policy. Remote Execute payloads carry no per-request limits and use server engine ceilings. CG05020 reports memory exhaustion, CG05004 work/trail exhaustion and CG08021 invalid request limits. Cancellation and iterator disposal release retained state. No disk/wire format or event/counter change is added. See [configuration](graph-database-engine-options.md). GqlExecutionBudgetTests covers limits, early stop, ownership and top-N.

## Path modes

Outer WALK, TRAIL, SIMPLE and ACYCLIC apply to the complete matched path; omitted mode is
TRAIL. [Patterns](../../../../database/graph/language/patterns.md#path-modes) defines reuse
and examples. Nested modes and unselected unbounded WALK even with LIMIT report CK00001.
[Selectors](../../../../database/graph/language/path-selectors.md) and inline WHERE prefilters
execute and support EXPLAIN, including selected unbounded WALK.
Undefined direct AST modes and insertion modes use CG05001; text insertion modes use CG00002.
All modes retain CG05004 for hop/work and CG05020 for memory limits, with no SQLSTATE.

## Path selector execution

Selectors run per ordered endpoint pair and incoming binding, including zero-hop paths,
quantified bodies and all modes. Prefilters run inside search; MATCH WHERE follows selection,
before OPTIONAL null extension. Quantified decompositions deduplicate physical paths and keep
the first source-ordered accepting group binding. Relationship identity sequences, then node
sequences, break ties. ANY uses identity order; shortest selectors rank hop count first.

For element-local predicates, ANY SHORTEST and SHORTEST k use reverse breadth-first distances
and choose witnesses lazily without enumerating all ties. Path predicates and correlations
outside the current hop/endpoints retain general search; ALL SHORTEST and length groups keep
all selected ties. Work/64-hop exhaustion uses CG05004, retained histories/state/output uses
CG05020, and no partial selection escapes. See [selectors](../../../../database/graph/language/path-selectors.md).

## Application function API

GraphDatabaseEngine.CreateBuilder(name).Functions.Add(function) registers functions before
the builder's single Build/BuildAsync attempt. The builder owns
[GraphFunctionCollection](graph-function-collection.md); the engine's public
GraphFunctionCatalog Functions property exposes the frozen engine-local catalog.
Registration freezes before storage/workers, even after a failed attempt. Names compare
ordinally ignoring case. Functions serve every database/session and are not persisted.

[GraphFunction](graph-function.md) documents the callback contract: trusted, stateless
or thread-safe code, no engine reentry, no retained borrowed values/context, and cooperative
cancellation through derived cores. Same-session reentry uses CK07003 before nested execution.
There is no determinism/volatility metadata or purity guarantee.

Graph application callback/result/accumulator failures use CG05021. Dynamic argument conversions use CG02013 and known incompatible query kinds use CG03003. Retained state is charged to the existing memory budget (CG05020). Each aggregate appearance owns independent group state.

External I/O and timeout exceptions retain their cause under the callback code.
DatabaseException, out-of-memory, insufficient stack and actual statement cancellation keep
their identity. Completed wire failures leave the connection reusable.
Statement failures abort an explicit transaction; roll back to recover.
No SQLSTATE is assigned to the function-specific codes. External callback effects cannot
be rolled back.

## Whole-pattern MERGE

[MERGE](../../../../database/graph/language/statements/merge.md) evaluates equalities once per input
row and matches the complete path through the transaction's current writer overlay. A partial
match creates every unbound part. Both branch scopes validate before execution. Required-property
checks finish after ON CREATE; later SET stages cannot repair a missing property at that boundary.
The writer lock precedes a transaction-owned pattern lock. Snapshot checks matched and bound
identities and the complete decision against the latest committed view (CG04024 on conflict);
ReadCommitted refreshes and re-matches. Ended statements/sessions report CK04002 while the database
is live, and disposal takes precedence with CG09019. Failed explicit work requires rollback.

Eligible row-dependent equalities use per-row property seeks ahead of label/type scans. The writer
overlay indexes current values, maintained through creation, replacement, relabeling and deletion;
a dropped persisted index falls back to scanning. Retained changes and probes use the existing
statement memory/work budgets. EXPLAIN shows the probe and both branches without executing them.

## Correlated EXISTS

[Braced EXISTS](../../../../database/graph/language/expressions/exists.md) returns Boolean,
correlates lexical outer bindings and keeps inner declarations local. NULL pattern arguments
match nothing. It reuses the statement operation/snapshot/budget and closes at the first match.
Full-query bodies, parenthesized operands, COUNT/COLLECT blocks and bare patterns remain CK00001.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG00013 | Missing nonempty braced pattern | — |
| CG01019 | Proven incompatible correlated kind | — |
| CG02016 | Runtime correlated entity kind mismatch | — |
| CG05027 | Malformed/missing subplan or missing argument | — |

## Pattern comprehensions

[Pattern comprehensions](../../../../database/graph/language/expressions/pattern-comprehensions.md) collect every correlated inner match in order.
The optional path name shadows locally; other existing pattern names correlate. NULL arguments
produce no matches, duplicates and NULL projections remain, and zero-hop relationship quantifiers
are accepted. Inner aggregates are refused. EXPLAIN shows CollectApply. Collection shares the
statement operation, snapshot, update overlay and work/memory budgets (CG05004/CG05020).
Scalar composite results use graph.composite-values; entity lists remain CG05001 until #1662.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG00014 | Pattern comprehension requires a nonempty path and projection | — |
| CG05028 | Malformed pattern comprehension, aggregate projection or missing collection plan | — |

## Inline CALL subqueries

Inline CALL runs a returning or unit query for each incoming row, including uncorrelated
bodies. Explicit scope imports none, named bindings or all bindings; omitted scope imports none
except for the restricted leading importing WITH translation. Imports retain their kinds and
remain visible across inner scope boundaries. Returned names join the outer row and cannot shadow
an outer binding, including imports and RETURN * expansions (CG01024). An optional returning CALL emits one
NULL-extended row for an empty invocation; empty outer input invokes nothing.

Each invocation shares GraphOperation, snapshot, parameters, clock, cancellation and work/memory
budgets. Invocation and emitted rows each cost one work unit beyond inner work. Grouping,
DISTINCT/order/page, composite state and cursors release reservations per invocation or early exit.
Returning bodies join their outputs. A unit body writes and preserves each input once. Before a
writing CALL, the engine collects its input, then completes each invocation in order against the
statement’s current graph. Failure rolls back the writes. A terminal unit returns only an affected
count. EXPLAIN distinguishes Apply, OptionalApply, WriteApply, OptionalWriteApply and UnitApply.
Composite operands containing writing CALLs fail with CG05033. A read-only CALL can follow an outer
write and sees its overlay. FOREACH, named procedures and CALL IN TRANSACTIONS remain CK00001.
This adds no format or wire change. See [syntax and scope](../../../../database/graph/language/clauses/next.md#inline-call-subqueries)
and [public AST](../assimalign-cohesion-database-graph-language/gql-call-stage.md).

## GQL composite queries

[UNION, EXCEPT, INTERSECT and OTHERWISE](../../../../database/graph/language/clauses/union.md) execute with isolated operand scopes, matching case-sensitive
columns, type reconciliation and one statement snapshot. UNION keeps the first structural
occurrence; UNION ALL preserves duplicates. Paging is operand-local and NEXT binds above UNION.
All operands validate before execution. Other memory/work exhaustion retains CG05020/CG05004.
EXCEPT/INTERSECT default to DISTINCT or accept ALL multiset counts. They retain eligible left
occurrences and share structural row equality with UNION. OTHERWISE returns the whole left result
when nonempty, including NULLs/duplicates, or lazily evaluates the right on zero rows. Left errors
propagate. All four operators have equal precedence and associate left; each binds above NEXT.
EXCEPT/INTERSECT quantifiers may mix; only UNION/UNION ALL mixing is refused. Each parent hash visit
or forwarded row consumes shared work, including duplicate visits. Retained EXCEPT/INTERSECT state
and frames use CG05032; ordinary operand/output/forwarding frames use CG05020. No SQLSTATE is assigned.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG00015 | Missing composite operand, including ALL/DISTINCT after OTHERWISE | — |
| CG00016 | Mixed UNION distinct and UNION ALL modes within one tree | — |
| CG01020 | Operand column names, order or count differ | — |
| CG02017 | Proven or runtime result shapes are incompatible | — |
| CG05029 | Direct write outside a CALL in a composite pipeline | — |
| CG05033 | Writing CALL in a composite operand or write combined with a composite inside CALL | — |
| CG05030 | UNION duplicate-elimination state exceeds the shared memory grant | — |
| CG05031 | Internal statement lookup unexpectedly lacks its key; original KeyNotFoundException is retained | — |
| CG05032 | EXCEPT/INTERSECT retained frames, rows or hash state exceed the shared memory grant | — |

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

## Shared index build lifecycle

Exact and text builds commit at most 64 entries per durable chunk, retaining the writer
reservation and logical creator through one final definition publication. Graph session builds
keep their existing work/memory preflight before root allocation; direct GraphStore builds use
caller accounting with no fixed cap. Failed roots/chunks retire as orphans below the safe horizon.
Each index owns its pages independently. DROP retains old snapshots, then frees exactly that
owner with at most 64 queued candidates and 64 owner pages per pass. Passes yield to due/pending checkpoints and
admission pauses. Open discovers owners from Storage's recovered directory, avoiding a second
allocated-page scan; unknown owners are checksum-verified before receiving a retirement receipt.
The index lifecycle uses catalog 6, record 5 and B-tree 3. The graph-type mode is stored
in the catalog's current-type marker.

IndexBuildBegan/IndexBuildEnded (16/17) carry database and physical objectId; end adds succeeded.
Each begun build ends once on publication or failure/cancellation/abandonment. PagesReclaimed
(18) reports only nonempty committed batches with database, objectId and pages (at most 64).
All are Informational; build events use Info opcode without Start/Stop activity semantics.
No indexed values are emitted. See [shared lifecycle events](../assimalign-cohesion-database-indexing/design.md#build-and-reclamation-events).

## Session execution (#1576, 2026-10-16)

`GraphDatabaseSession` derives from `DatabaseLanguageSession<GraphRequest>` for typed and text
execution. `GraphRequest` owns its typed `Statement` and optional `Parameters` over
the memberless `DatabaseRequest` root. Results use the `DatabaseResult` family.

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlCallDeletedEntityTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Planning/GraphPlanner.Describe.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Execution/GraphPlanExecutor.Call.cs`.
- **Text indexes introduced in v4** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/docs/DESIGN.md`, `src/Storage/GraphStore.TextIndexes.cs`, `tests/GraphTextIndexTests.cs` and each model's `tests/FormatOrderIntegrationTests.cs`.

- **Inline CALL** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlCallSubqueryTests.cs`, `GqlCallReviewTests.cs` and `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/tests/GraphCallSubqueryWireTests.cs`.
- **Memory-only MERGE and lifecycle precedence** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/SavepointMergeLockTests.cs`, `src/Internal/Execution/GraphMergeLocks.cs` and `cohesion/resources/Database/Assimalign.Cohesion.Database/tests/SavepointSeamTests.cs`.
- **Composite set queries** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphSetQueryTests.cs`.

- **Whole-pattern MERGE** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphMergeExecutionTests.cs`, `GraphMergeFixTests.cs` and `GraphMergeExecutionConcurrencyTests.cs`.
- **Lane isolation evidence** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphWorkerResilienceTests.cs` and `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/MaintenanceCapacityTests.cs`.
- **Batched path phases and failure boundaries** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphDatabaseEventSourceTests.cs` and `GraphOperationOutcomeTests.cs` in the same directory.
- **Terminal delivery** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphServerDrainTests.cs`, `GraphServerRejectionDrainTests.cs`, `GraphServerRejectionSetupTests.cs` and `GraphTerminalDrainEventTests.cs` in the same directory.

- **Conformance evidence** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphCommitCancellationTests.cs`.

- **Current project boundaries** — `cohesion/resources/Database/README.md`.
- **Build guard** — `cohesion/resources/Database/Directory.Build.targets`.

- **Lifecycle implementation** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/GraphDatabaseEngine.cs`.
- **File-set and recovery cases** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphDatabaseNameTests.cs`.
- **Lock handoff regression** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphLockHandoffTests.cs`.

- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/docs/DESIGN.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Assimalign.Cohesion.Database.Graph.csproj`.
