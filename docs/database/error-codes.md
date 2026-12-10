# Database error codes

Database runtime diagnostics use a two-letter prefix and five decimal digits.

Branch on the complete code, such as `CS05067`, rather than a prefix, numeric suffix, message or SQLSTATE.
Identities are append-only; retired identities remain reserved and `00000` is unassigned.

| Prefix | Owner | Authoritative per-model registry |
| --- | --- | --- |
| CK | Shared kernel and infrastructure | [Kernel](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md#kernel-migration) |
| CS | SQL | [SQL](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md#sql-migration) |
| CD | Documents | [Documents](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md#documents-migration) |
| CB | Blob | [Blob](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md#blob-migration) |
| CG | Graph | [Graph](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md#graph-migration) |
| CV | KeyValuePair | [KeyValuePair](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md#keyvaluepair-migration) |
| CC | Cache (reserved) | [Registry](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md) |

The suffix allocates two category digits and three condition digits within these ranges.
Categories help organize the registry; callers still match the complete identity.

| Suffix range | Category |
| --- | --- |
| 00001–00100 | Language and syntax |
| 00101–00999 | Reserved |
| 01000–01999 | Binding and name resolution |
| 02000–02999 | Values, types and encoding |
| 03000–03999 | Schema, catalog and constraints |
| 04000–04999 | Transactions, locking and transaction state |
| 05000–05999 | Execution, capabilities and budgets |
| 06000–06999 | Storage, durability and format |
| 07000–07999 | Protocol, transport, authentication and sessions |
| 08000–08999 | Configuration and argument validation |
| 09000–09999 | Hosting, pooling and lifecycle |
| 10000–99999 | Reserved |

`Diagnostic.Code` carries the identity separately from its unprefixed `Message`. Legacy
message-only failures carry one `CODE: message` prefix; this includes the SQL declared-script
`CS03201`–`CS03205` refusals. Wire Error text also composes one prefix for legacy readers, while
structured diagnostic messages remain unprefixed. Do not parse a human-readable message when a
diagnostic carrier is available.

The migration preserves SQLSTATEs, numeric wire error kinds, frame layouts, protocol versions
and disk formats. Standard .NET argument guards retain their exception contracts. Build and SDK
diagnostics, including `COHDBSDK…`, `COHDBCLIENT001`, `COHRES…`, `COHAM001` and `COHSDK002`,
are independent analyzer identities and remain unchanged.

Use the model references for current conditions: [SQL](sql/language/diagnostics.md),
[Documents](document/language/diagnostics.md), [Graph](graph/language/diagnostics.md),
[Key-Value Pair](key-value-pair/diagnostics.md), [Blob](blob/operations.md) and [Cache](cache/index.md).
The source registry also lists [newly coded conditions](https://github.com/assimalign/cohesion/blob/2dd935103/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md#rules-audit-condition-additions).

The omitted SQL semicolon is informational `CS00009`; it does not refuse parsing or execution.
`CS00100` is retired and remains reserved. Recognized unsupported clauses use `CK00001`.
Hard SQL deadlocks carry `CS04065`, mapped to SQLSTATE `40P01` (`deadlock_detected`). These
SQLSTATE mappings are documented code mappings, not separate wire fields.

## Temporary storage

StorageTempException exposes Code separately from its unprefixed message. These conditions
refuse disposable work without taking durable databases offline; they have no assigned SQLSTATE.
Eligible SQL sorts, hash aggregation/DISTINCT, hash joins, retained SELECT outputs (including
nested SELECTs and unordered CTAS sources), window partitions, membership subqueries, recursive
CTEs, set operations and nested-loop inners use this substrate.

| Code | Meaning and trigger |
| --- | --- |
| CK05001 | Engine physical temporary-byte quota exceeded |
| CK05002 | Statement physical temporary-byte quota exceeded where more quota can permit completion; oversized/unencodable SQL rows retain CS05067 at every quota |
| CK05003 | New temporary page would cross the engine free-space floor |
| CK05004 | Temporary page/record integrity failure, including the join directory hash check, a read after seeking into a record length or payload, or retry of a failed reader |
| CK05005 | Temporary space unavailable: probe, lease, sweep, create, read, write or close I/O failure |
| CK05006 | Encoded sort record exceeds its declared maximum |

Failed-reader retries emit no further damage event/counter. See
[temporary storage](../dotnet-apis/resources/database/assimalign-cohesion-database-storage/design.md#disposable-query-storage)
and [SQL configuration](../dotnet-apis/resources/database/assimalign-cohesion-database-sql/sql-database-engine-options.md#temporary-space).

## SQL statement memory

CS05067 (53200) covers every retained plain SELECT buffer and materialized result, including
joins, sorts, grouping, set operations and caches. The default StatementMemoryBudget is 64 MiB;
eligible root ORDER BY and ordered DISTINCT, including CTAS source roots, plus eligible plain
hash aggregation/DISTINCT and root hash joins spill where their
reservation would refuse. Every eligible retained SELECT output now has a spill owner, including
final/unordered CTAS output, ordered index scans (primary or secondary), nested SELECTs, hash output, window partitions,
set operations and loop inners. Excluded owners still need sufficient memory. See [spill exclusions and lifetime](sql/performance.md#root-sort-spilling).
When plain bytes fill the grant first, window/JSON memory refusals also use CS05067. With no
plain bytes live, their grants retain CS05079 and CS05094. A declared-script CTAS refusal stays
online, publishes no table and resumes at that statement on a later Build with a larger budget.
INSERT SELECT sources and subqueries in data-changing statements charge their retained SELECT
buffers to the same grant. The INSERT write set (coerced values and encoded records) is outside
this source charge. See
[statement memory](sql/performance.md#statement-memory).

| Code | Additional refusal conditions | SQLSTATE |
| --- | --- | --- |
| CS05067 | New index-build workspace charging; ineligible hash states/codecs, an over-budget single group, eight-level repartition exhaustion, computed join keys, oversized build/cache/output records, insufficient minimum working sets or reservations optional arenas cannot satisfy; ninth undisposed spilled client result (internal runs take no slot). Plain SELECT buffers in an INSERT SELECT source or DML subquery exhaust the statement grant. | 53200 |

CREATE [UNIQUE] INDEX and UNIQUE/PRIMARY KEY constraints report CS05067 directly; schema-apply
migration/rollback rebuilds report CS03402 with CS05067 as cause. These are new build refusals;
increase the statement budget. See [witnesses](sql/language/statements/create-index.md#building-over-existing-data).

Eligible IN, ANY and ALL subqueries and recursive CTEs spill to temporary storage, including the
recursive UNION duplicate index. A recursive record that cannot be encoded within 16,384 bytes retains CS05067.
An oversized membership value preserves the original refusal, which can be CS05079 inside a window
or CS05067. An oversized window partition, including an implicit single partition, can spill. If the fallback cannot run, the original CS05079 or CS05067 is preserved.
A recursive UNION seen-set writeback can surface CK05002 to a competing reservation. Later probes
of that failed index return the same error. A catalog with a SQL-defined function disables
membership and recursive spills and the indexed fallback for an oversized window partition.
INSERT, UPDATE, DELETE and MERGE never spill their sources. If retained plain SELECT buffers exhaust the grant,
the statement refuses CS05067 before the first write and leaves the target unchanged.
Ordered DISTINCT’s separate seen set, joined DML and SQL/JSON retain their own
limits. See [eligibility and refusal conditions](sql/performance.md#root-sort-spilling).

## SQL COPY TO STDOUT

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS01070 | Invalid, duplicate or incompatible COPY option | — |
| CS01071 | Duplicate output/FORCE_QUOTE column or FORCE_QUOTE column outside export | — |
| CS04075 | COPY inside an explicit transaction | 25001 |
| CS05095 | CopyToAsync received a non-COPY statement | — |
| CS05096 | COPY lacks outbound-stream capability or consumer API | — |

Legacy options use CS00003; missing output columns use CS01015 (42703). COPY FROM, files, PROGRAM,
binary, query export and views use CK00001. Malformed protocol exchanges retain CK07005.
See [COPY TO STDOUT](sql/language/statements/copy-to.md).

## SQL/JSON path functions

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS01068 | Path is not a string constant or parameter | 42804 |
| CS01069 | Invalid SQL/JSON context, path, DEFAULT or RETURNING signature | 42804 |
| CS02081 | Invalid/unsupported path or PASSING, refused before rows | 42601/0A000 |
| CS02082 | Strict accessor structural error | 2203A |
| CS02083 | Empty sequence with ERROR ON EMPTY | 2203F |
| CS02084 | Context number exceeds jsonb exponent, precision or scale bounds | 22003 |
| CS05093 | Result cardinality or scalar-kind violation | 22034/2203B |
| CS05094 | Path size, statement work or transient result memory limit exceeded | 54000 |

When a target table’s CHECK constraint, domain or index evaluates SQL/JSON, INSERT SELECT can
refuse CS05067 where INSERT VALUES refuses CS05094.

See [SQL/JSON path functions](sql/language/functions/json-path.md).

## Transaction and capability conditions

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CK04004 | Nested OQL BEGIN/START; faults the existing transaction | — |
| CD04104 | Document COMMIT/ROLLBACK without an explicit transaction | — |
| CD04105 | OQL collection/index DDL inside an explicit transaction | — |
| CD07002 | Text transaction control without the negotiated transaction-status capability | — |
| CK07002 | Malformed negotiated statement Ready: exactly I/T/E plus a retained-state 0/1 byte is required | — |
| CK04008 | Undo marker is foreign, released, discarded or ended; undo control context is foreign, stale, a statement view or a snapshot pin | — |
| CK04009 | Partial undo or failed statement memory compensation is running or incomplete, or statement/control/end activity prevents control admission; retry its target or an earlier marker, or roll back the transaction | — |
| CK04010 | An open write stream prevents undo marker creation, release or rollback-to | — |
| CK04011 | A transaction has reached the supported limit of 65,535 open write streams | — |
| CK04012 | Named savepoint control requires an explicit transaction with an owned kernel binding | — |
| CK04013 | Savepoint name is absent from the current transaction | — |

CD04101 retains the aborted-transaction condition and original failure until recovery.
CK00001 also covers nested GQL path modes/selectors, unselected unbounded WALK even with LIMIT,
and selector/inline WHERE execution. Selected paths support binding and EXPLAIN in this step.
Outer GQL modes and SQL UPDATE ... FROM / DELETE ... USING execute.
Optional SQL costing falls back on committed definition changes; mutation execution retains
CS04006 (no SQLSTATE). See [OQL transactions](document/language/statements/transactions.md),
[GQL modes](graph/language/patterns.md#path-modes) and [SQL performance](sql/performance.md).

Named [SQL](sql/language/statements/savepoint.md), [OQL](document/language/statements/transactions.md#named-savepoints)
and [GQL](graph/language/statements/transactions.md#named-savepoints) controls permit duplicate
names and select the newest. After incomplete undo, CK04009 admits only rollback to the same
or an outer retained scope, or whole ROLLBACK. Wire Ready reports a failed transaction and
the session stays open. Ordinary Graph/Documents statement failures require whole rollback;
ordinary SQL statement failures preserve earlier work. Pool return clears every savepoint.
Database disposal takes precedence over a live CK04009 fence: direct transaction controls,
refusals and commit throw ObjectDisposedException. SQL returns CS04005 followed by Ready `E`
on the same open InMemory/TCP session; Graph retains CG09019. SQL named CK04009 refusals carry
the statement span and translated cause. Named-control I/O, including parameter reads and
result preparation, uses CS06041 (58030) and aborts the explicit transaction under #1364;
recoverable incomplete undo retains CK04009.

## SQL JSON access

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS01067 | Invalid JSON extraction or IS JSON signature | 42883 |
| CS02078 | Malformed access/assignment input, invalid Unicode/UTF-8 or depth over 128 | 22032 |
| CS02079 | Wrong JSON kind for a Boolean or numeric scalar cast | 22023 |
| CS02080 | Incompatible declared CASE/COALESCE alternatives in any scalar position, or unresolved polymorphic/unsupported parameter alternatives at planning | 42804/42846 |

See [JSON access](sql/language/expressions/json-access.md). Malformed text under IS JSON returns
FALSE; WITH/WITHOUT UNIQUE KEYS remains CK00001.

## SQL index conditions

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS03082 | Predicate on a primary key | 42P16 |
| CS03083 | Type change of a column read by a partial-index predicate, widening included | 0A000 |
| CS03084 | Inconsistent predicate text/dependency metadata | 42P17 |
| CS03085 | Invalid per-column key-order width/value or directed primary-key metadata | 42P17 |
| CS05091 | Prohibited expression or unproven immutable call/conversion in a predicate | 42P17 |
| CS05092 | Non-row-local ON CONFLICT inference predicate: subquery, aggregate, window or sequence | — |

Unresolved predicate registrations use existing CS01009 (42883) for table writes. See
[CREATE INDEX](sql/language/statements/create-index.md#partial-indexes).

## Named graph schema rules

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG01021 | Named index or constraint requested for DROP is absent | — |
| CG01022 | Schema property references a variable other than its FOR declaration | — |
| CG01023 | Warning: read-only statement names an entity property unknown throughout its visible catalog; once per ordinal name | — |
| CG03008 | Database-wide ordinal, case-sensitive index/constraint name is already used | — |
| CG03009 | Duplicate constraint kind or incompatible property type rule | — |
| CG03010 | Existing data violates a newly created named constraint or proposed graph type, including edge endpoints and properties | — |
| CG03011 | Invalid graph-type declaration/mutation name, endpoint reference or identifying/implied label overlap | — |
| CG03012 | Node write omits an implied label required by its node type | — |
| CG03013 | Relationship or endpoint-label write violates declared source/target node-type membership | — |
| CG04025 | Schema write inside an explicit transaction, including typed writes and conditional no-ops; aborts the transaction | — |
| CG06019 | Catalog record version differs from v5; recreate the database, no legacy reader | — |

See [GraphSchema](../dotnet-apis/resources/database/assimalign-cohesion-database-graph/graph-schema.md)
for the typed surface and [schema DDL](graph/language/statements/create-index.md) for text commands.
DDL work/memory limits use CG05004/CG05020; invalid GraphQueryLimits use CG08021, without SQLSTATE.

## SQL operator diagnostics

ILIKE and postfix casts allocate no new code. LIKE/ILIKE ESCAPE errors reuse CS02034 (22025);
invariant LIKE/ILIKE and their NOT forms share CS05040 (no SQLSTATE). Postfix casts retain CAST
diagnostics; unary signs on a TEXT cast use CS02003 (42804). Regex, SIMILAR TO and exponentiation
^ retain CK00001. Bitwise operators execute; CS02077 (42804) rejects operands outside
SMALLINT/INTEGER/BIGINT or a shift count outside INTEGER after SMALLINT widening, including
a typed NULL BIGINT count. See [SQL operators](sql/language/expressions/operators.md).

## Joined SQL mutations

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS05068 | UPDATE target has more than one source association; refused before SET evaluation or writes | 21000 (`cardinality_violation`) |
| CS05069 | Direct RIGHT, FULL or unaliased parenthesized joined-DML source; before reads/writes; derived SELECT containing RIGHT or FULL executes | — |
| CS05070 | FULL JOIN lacks a safe mandatory hash equality or proven non-throwing ON evaluation; before input reads | — |

DELETE USING deduplicates physical targets instead. A cardinality failure preserves earlier
explicit-transaction work. See [UPDATE FROM](sql/language/statements/update.md#from-sources).

## Quantified comparisons

Quantified comparisons allocate no new code. They reuse CS05013 for a subquery with other than
one column (no SQLSTATE), CS01015 for name binding (42703 for unknown columns), and CS02055 for
incompatible compared non-NULL values (42804). Repeated grouping keys that do not match still
use CS05017 for ungrouped references. See [ANY/SOME/ALL](sql/language/expressions/quantified-comparisons.md).

## SQL TRUNCATE

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS03067 | TRUNCATE RESTRICT omits a required referencing table, even an empty one | 0A000 (`feature_not_supported`) |
| CS04066 | TRUNCATE in an explicit transaction; prior work and active state remain usable | 25001 (`active_sql_transaction`) |
| CS04064 | Concurrent TRUNCATE closure/identity change requires retry | 40001 (`serialization_failure`) |

See [TRUNCATE](sql/language/statements/truncate.md) for recursive CASCADE, identity policies and
snapshot retention. Retired-source DML keeps CS04006 (no SQLSTATE); read-only old snapshots continue.

## SQL ALTER COLUMN TYPE

[TYPE with USING](sql/language/statements/alter-table.md#alter-column-type) adds CS02064 for a
missing assignment cast on an old value, USING result or dependent default (42804,
datatype_mismatch). Full-definition default/implicit collation changes retain CS05013 (no SQLSTATE).
Identity, view, CHECK/domain, FK, index, lock and conversion failures retain their existing codes;
see [SQL diagnostics](sql/language/diagnostics.md#alter-column-type-conditions).

## SQL target list width

CS05097 (54011, too_many_columns) refuses a SELECT or RETURNING target list above 1,664
syntactic or expanded entries, including nested bodies and view expansion. The diagnostic names
the limit and attempted count. See [target list limits](sql/language/clauses/join.md#qualified-wildcards).

## Combined format refusals

Current B-tree page format is 3; format-2 trees refuse CK06101 before any write in SQL, Documents,
Graph and KeyValuePair. Model markers remain separate. If an image is older than both gates,
clean and abruptly stopped images receive one stable refusal per model on repeated open:

| Model | First refusal | Gate order |
| --- | --- | --- |
| SQL | CS06041 | Current format 39 refuses earlier catalog/data-storage markers, including 37/38, before any write; then B-tree roots |
| KeyValuePair | CV06107 | Entry-space marker, then B-tree roots |
| Documents | CD06105 | Catalog kind/version headers, then B-tree roots |
| Graph | CK06101, in its existing message-only carrier | Entity/registration and B-tree roots, then catalog v5 |

Every file, journal, backup and sidecar remains unchanged through refusal and disposal. Blob
uses no B-tree. Recreate using exported data from the engine that wrote the old image; there
is no upgrade reader. See [B-tree format](../dotnet-apis/resources/database/assimalign-cohesion-database-indexing/design.md#page-format-3).

Current SQL format 39 retains applied-schema history and per-index owners. Formats 37/38 and
all earlier markers refuse CS06041 before any file write. Documents index format 4 refuses
version 3 with CD06105; KeyValuePair entry format 3 refuses version 2 with CV06107. All these
refusals apply to clean and abruptly stopped files. Every SQL, Documents and
KeyValuePair database in an earlier format must be recreated. Graph catalog is now v5;
entity/registration format 5 is unchanged.

## Journal admission

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CK04014 | Statement deadline during checkpoint admission, immediate catalog-mutation refusal, or SQL index-owner reservation LockTimeout expiry | 57014 |
| CK06006 | Journal admission paused for a pending checkpoint; Degraded health while online | — |

At appended bytes `ceil(J/2)` for J above zero, new write brackets pause even with the size trigger
off. A non-failing pending checkpoint can pause indefinitely. Persistent checkpoint/write-back
failures retain the offline window. SQL StatementTimeout defaults to zero; normal waits have no
default deadline. See [admission policy](../dotnet-apis/resources/database/assimalign-cohesion-database/design.md#journal-admission).

## SQL typed schema migrations

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS03105 | Compiled-schema policy refusal, including unsafe explicit rollback regardless of destructive opt-in, never-seen destructive declarations without opt-in, namespace/dependency/default policy and non-literal DefaultSql on apply/Build/script generation (Build phase 3 leads its message with CS03101) | — |
| CS03402 | Joint preparation, reservation or space admission failed, or an unpublished target/route was discarded; old schema retained online unless an independent storage latch fires; space refusals report needed/available bytes | — |
| CS03403 | Joint publication commit unconfirmed; recovery decides whether the old or new schema is current | — |
| CS03404 | Session relation creation or table rename names a relation reserved by a pending joint plan | — |
| CS03405 | Warning: Build holds an earlier first-applied declaration with non-Safe reversal, dropped-object re-creation or existing-data validation; stored schema remains online, Degraded, with hashes and refused steps | — |

See [typed migration diagnostics](sql/language/diagnostics.md#typed-schema-migrations),
[conversion safety](sql/language/statements/alter-table.md#conversion-safety-and-application-rollback)
and [health/recovery](sql/index.md#typed-migration-health-and-recovery). Failed joint preparation
does not retry automatically. Every deferred and inline schema apply uses joint publication.
Formats 37/38 and all earlier formats are refused with CS06041
before writes; SQL record-space format 39 is current.

## SQL MERGE

[MERGE](sql/language/statements/merge.md) adds CS01053 for merge_action() outside MERGE RETURNING
and CS05071 for a WHEN following an unconditional clause of the same match kind. Neither has an
assigned SQLSTATE. FULL associations reuse CS05070 for missing safe hash equality or ON safety
proof (no SQLSTATE). Execution reuses CS05036 (21000) for repeated physical target modifications,
including after rechecks, and CS05067 (53200) for retained joined-DML state exhaustion before writes.
Direct/referential overlaps compose without CS05036. CS04064 (40001) covers target recheck/apply-time
modified-row version conflicts, including stale Snapshot targets; shared cascade/parent checks and
host-ended transactions retain their ordinary uncoded aborts. Direct uniqueness (CS03037, 23505)
precedes final FK (CS03039, 23503) and referential SET-action constraint failures. Plain EXPLAIN
remains nonexecuting; SQL storage stays at format 39.

## SQL CREATE TABLE AS

[CTAS](sql/language/statements/create-table.md#create-table-as) adds CS03068 for missing, blank,
duplicate or wrong-width output names (42601, syntax_error). Existing CS03049 covers a destination
collision (42P07); IF NOT EXISTS instead skips. Explicit transactions use CS04003 (25001), and
retained source/copy memory exhaustion uses CS05067 (53200). SQL format 39 is unchanged.

## SQL table rewrite

[RewriteTableAsync](../dotnet-apis/resources/database/assimalign-cohesion-database-sql/sql-database.md)
reuses CS04006 (no SQLSTATE) for DML needing a retired layout, including stale foreign-key probes;
retry the whole transaction. Its exclusive source-table lock is acquired before queueing and uses
engine LockTimeout: expiry retains CS04044 / 55P03. Missing tables retain CS01051 / 42P01 and
changed descriptions CS04064 / 40001. SQL format 39 is unchanged.

## Document array indexes

The typed [array-key API](../dotnet-apis/resources/database/assimalign-cohesion-database-documents/document-index-key.md)
adds CD03025 for multiple array keys, UNIQUE array indexes or IncludeMissing with a leading array
key, and CD03026 for an encoded index definition above 8,092 bytes (before posting extraction or
tree creation). Neither has an assigned SQLSTATE. Unsupported typed WHEN constants/tree sizes
retain ArgumentException. Index v4 is required; v1/v2/v3 open refusals retain CD06105 (no SQLSTATE).

OQL array DDL adds located CD01028 (projection/WHEN path outside its variable), CD02027
(unsupported WHEN scalar constant), CD03027 (excluded source/projection/WHEN expression, including an element path starting with a
subscript) and
CD03028 (WHEN above 32 levels/128 nodes), before catalog writes. None has an assigned SQLSTATE.
See [CREATE INDEX](document/language/statements/create-index.md).

## Document comprehensions

OQL [ARRAY/FIRST comprehensions](document/language/expressions/comprehensions.md) add CD01027 for
an empty variable in a directly constructed AST (no SQLSTATE). Aggregate or metadata misuse
retains CD05001; retired ARRAY()/FIRST() calls retain CK00001.

## Document aggregate quantifiers and memory

OQL [aggregates](document/language/functions/aggregate-functions.md) add CD00011 for parsed
ALL/DISTINCT on a scalar call or star, and CD01029 for an invalid enum quantifier, scalar
quantifier or quantified star in a directly constructed call AST. Neither has an assigned SQLSTATE.
Final statistic overflow retains CD02007 (22003). Retained SELECT sources, group staging, native
accumulators, DISTINCT sets, ARRAY_AGG inputs/results, projection/order storage and RETURNING
share StatementMemoryBudget with ordered candidate buckets/keys/identities, GROUP AS wrappers/arrays
and DML pending buffers, window partitions/keys/navigation/results and index-build workspace. CD05018 refuses
exhaustion before result publication; pending-buffer exhaustion precedes any write (no SQLSTATE).

OQL [GROUP AS and group aliases](document/language/clauses/group-by.md) add CD00012 for GROUP AS
without GROUP BY, CD01030 for invalid/colliding declarations or direct-AST alias-list shape, and
CD01031 for a group array used in an aggregate row input. None has an assigned SQLSTATE.

## Document RETURNING

OQL [RETURNING](document/language/clauses/returning.md) adds CD01026 (empty direct-AST output name),
CD05018 (retained-result budget exceeded) and CD05019 (serialized depth above 256 including a named
wrapper). None has an assigned SQLSTATE. The existing CD05016 enforces the 16 MiB frame cap inside
the write transaction. See [Document diagnostics](document/language/diagnostics.md#engine-codes).

## Graph shortest paths

[GQL selectors](graph/language/path-selectors.md) add CG00011 for a missing/nonpositive/nonliteral
Int64 SHORTEST count and CG01016 for a search prefilter referencing a peer-path-only variable
in the same MATCH, with or without a selector. Neither has an assigned SQLSTATE. Counted ANY
retains CK00001. Selector execution uses CG05004 for work or unresolved 64-hop searches and
CG05020 for retained history/state/output; no partial result escapes. Neither has a SQLSTATE.

Typed shortest-path reconstruction adds CG05022 when a selected node or relationship is absent
while the operation remains active (no SQLSTATE). Session/transaction termination keeps its
lifecycle refusal. See [Graph diagnostics](graph/language/diagnostics.md#typed-shortest-search).

## Graph MERGE conditions

| Code | Registry meaning | SQLSTATE |
| --- | --- | --- |
| CG03004 | NULL, non-finite or non-scalar MERGE equality, proven or evaluated | — |
| CG03005 | Bound node is NULL, absent or incompatible with its node pattern | — |
| CG03006 | Labels/properties on a repeated or bound MERGE node | — |
| CG03007 | Relationship variable declared before MERGE | — |
| CK04002 | MERGE statement/session ended while the database is live | — |
| CG04024 | Retryable stale Snapshot MERGE pattern decision | — |
| CG05023 | Invalid bound MERGE pattern lock identity | — |

[MERGE](graph/language/statements/merge.md) executes whole-pattern match/create and ordered SET
branches. Snapshot reports CG04024; ReadCommitted re-matches. Bare list/map equalities retain
parser CK00001; other proven/evaluated invalid equalities use CG03004. None of these conditions has
an assigned SQLSTATE. See [Graph diagnostics](graph/language/diagnostics.md#planning-and-execution-diagnostics).

## Text analysis conditions

Database.Types.Text is an independently consumable child root. TextException.Code uses
TextErrorCode outside the model diagnostic namespace. No model translates these conditions yet.

| Code | Condition |
| --- | --- |
| `UnknownAnalyzer` | Analyzer name is unavailable; names are case-sensitive |
| `AnalyzerVersionMismatch` | Requested analyzer version is unavailable |
| `InvalidUnicode` | Input contains an invalid Unicode scalar sequence |
| `InvalidLexeme` | Explicit lexeme is empty, contains a null or exceeds 2,047 UTF-8 bytes |
| `VectorTooLarge` | Vector lexeme/position payload exceeds 1,048,575 bytes |
| `QuerySyntax` | `Invalid full-text query syntax.` |
| `QueryTooLarge` | `A query operand exceeds 2046 UTF-8 bytes or starts at offset 1048575 or greater.` |
| `QueryTooDeep` | `Full-text query nesting exceeds 4096 levels.` |
| `InvalidQueryDistance` | `A phrase distance must be between 0 and 16384.` |
| `UnsupportedQueryConstruct` | `Unsupported Lucene query construct '{0}'.` |
| `InvalidRankWeights` | `Supply at least four rank weights. Each of the first four must be at most one or NaN.` |

`TextException.Position` is a zero-based UTF-16 offset when input location is available. The
message then uses the template `{0} UTF-16 offset {1}.` Failures without a location have a null
position.

## Graph catalog requirement

Catalog v5 makes kind-8 edge declarations enforced endpoint/property invariants. V4 refuses
CG06019 before any write, clean or after an abrupt stop. Recreate every old Graph database;
there is no legacy reader. SQL, Documents, KeyValuePair and B-tree formats are unchanged.

## Graph format requirement

Graph record and tree-registration format 5 is required. `CG06017` refuses earlier formats,
including format 4, at open before logical recovery scrub. Recreate the database; there is no
in-place upgrade or assigned SQLSTATE. See [Graph format diagnostics](graph/language/diagnostics.md#planning-and-execution-diagnostics).

## Developer function conditions

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG05021 | Graph callback/result/accumulator contract failure | — |
| CD05017 | Document callback/result/accumulator contract failure | — |
| CV00019 | CALL lacks its function name | — |
| CV01018 | Unknown Key-Value function | — |
| CV01019 | No Key-Value overload for the argument count | — |
| CV01020 | No Key-Value overload for the exact non-NULL types | — |
| CV01021 | Multiple NULL-compatible Key-Value overloads | — |
| CV02016 | Key-Value result violates the declared primitive type | — |
| CV05003 | Key-Value callback failed | — |
| CK07003 | Same-session callback reentry refused before nested execution | — |

External callback I/O/timeouts retain the callback code and cause. Existing DatabaseException,
out-of-memory, insufficient stack and actual statement cancellation retain their identity.
See [Graph](graph/language/diagnostics.md#application-function-conditions),
[Documents](document/language/diagnostics.md#application-function-conditions) and
[Key-Value](key-value-pair/diagnostics.md#registered-call-functions).

## SQL WITH RECURSIVE

[WITH RECURSIVE](sql/language/clauses/with.md) binds all list names in dependency order. The non-recursive
term fixes output width, types, modifiers, domains and collations; use the cast or COLLATE hint
to preserve that contract. Recursive UNION ALL/DISTINCT fixpoints execute on demand through shared
readers. Single-pass scans reclaim consumed history; retained rows, DISTINCT state and consumer
scratch share StatementMemoryBudget. All definitions bind, but unused definitions do not execute.
Mutual recursion, recursive UNION ORDER BY/LIMIT/FETCH/OFFSET, SELECT locking tails and WITH
RECURSIVE ... MERGE remain CK00001. Plain WITH ... MERGE executes. No format changes apply.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS01054 | Recursive definition lacks top-level anchor UNION [ALL] recursive term | 42P19 |
| CS01055 | Self-reference in the non-recursive term | 42P19 |
| CS01056 | Self-reference inside a scalar, IN, quantified or EXISTS subquery | 42P19 |
| CS01057 | Self-reference on the nullable side of an outer join | 42P19 |
| CS01058 | Self-reference under INTERSECT ALL | 42P19 |
| CS01059 | Self-reference on either side of EXCEPT ALL or the right of EXCEPT DISTINCT | 42P19 |
| CS01060 | Recursive term does not have exactly one self-reference | 42P19 |
| CS01061 | Aggregate at the query level containing the self-reference | 42P19 |
| CS02065 | Anchor, recursive output or declared column-list width mismatch | 42601 |
| CS02066 | UNION changes the anchor type, domain or modifiers; cast hint | 42804 |
| CS02067 | UNION changes or conflicts with anchor collation; COLLATE hint | 42P21 |
| CS05067 | Recursive rows or duplicate keys cannot spill, or consumer scratch or a minimum working set exceeds the grant | 53200 |
| CS05090 | Internal invariant: a CTE opens more readers than its plan counted | XX000 |

## OQL null placement

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CD00013 | NULLS without FIRST or LAST | — |
| CD01032 | Invalid null-placement enum in a direct ordering AST | — |

[Ordering eligibility](document/language/statements/explain.md#index-ordering-eligibility) reports
plan reasons, consumption and sort elision/retention; it adds no diagnostic or storage format.

## GQL list operations

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG00012 | Both slice bounds omitted; planning refusal, including EXPLAIN | — |
| CG01017 | Missing/empty iterator declaration in a direct comprehension AST | — |
| CG02014 | Invalid list source or slice-bound kind/range | — |
| CG05024 | Aggregate inside a comprehension predicate or projection | — |
| CG01018 | Missing/empty reduce/list-predicate declaration or identical reduce names | — |
| CG02015 | Reduce/list-predicate source is neither list nor NULL; known kinds fail planning | — |
| CG05025 | Malformed reduce/list-predicate body/quantifier AST or body aggregate | — |
| CG05026 | Reduce shape/type planning exceeds 65,536 node visits or closure steps | — |

See [GQL list comprehensions](graph/language/expressions/list-comprehensions.md) and
[slices](graph/language/expressions/list-slices.md), [reduce](graph/language/expressions/reduce.md)
and [list predicates](graph/language/expressions/list-predicates.md). Known non-Boolean predicates
use CG02013, including empty/NULL inputs and EXPLAIN. [Pattern comprehensions](graph/language/expressions/pattern-comprehensions.md) execute.

## SQL sequence catalog conditions

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS02002 | Extended to identity or noncycling standalone sequence exhaustion | 22003 |
| CS03069 | Invalid resolved sequence options or restart/current value | 22023 |
| CS03070 | Occupied sequence/table/view relation name involving a sequence | 42P07 |
| CS03071 | Sequence namespace absent | 3F000 |
| CS03072 | Sequence definition exceeds the catalog record limit | 54000 |
| CS03073 | Named sequence or object identity is absent | 42P01 |
| CS03074 | Unsupported persisted sequence expression or sequence DDL in a provisioning script; constant column allocation defaults execute | 0A000 |
| CS03075 | setval value outside sequence bounds | 22003 |
| CS03076 | Unsupported sequence evaluation context, including NEXT VALUE FOR in RETURNING, or detached evaluation | 0A000 |
| CS03077 | Malformed sequence reference or invalid runtime call argument | 22023 |
| CS04067 | Dropped/replaced sequence incarnation | 40001 |
| CS04068 | currval is undefined for this sequence in this session | 55000 |
| CS04069 | lastval is undefined or its sequence was dropped | 55000 |
| CS04070 | DISCARD ALL inside an explicit transaction | 25001 |
| CS06061 | Malformed sequence definition, directory or reservation | XX001 |

These cover [sequence SQL](sql/language/statements/create-sequence.md),
[session functions](sql/language/functions/sequences.md) and [DISCARD ALL](sql/language/statements/discard-all.md),
as well as internal [catalog/allocation conditions](../dotnet-apis/resources/database/assimalign-cohesion-database-sql/catalog-design.md#standalone-sequences).

## SQL aggregate FILTER

[Grouping sets and masks](sql/language/clauses/group-by.md) add:

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS00010 | GROUPING SETS inside ROLLUP/CUBE | 42601 |
| CS01062 | GROUPING argument does not match its associated level's grouping expressions | 42803 |
| CS01063 | GROUPING requires 1–31 non-star arguments | 54023 |
| CS05074 | GROUPING outside grouped output or in grouping/aggregate inputs | 42803 |
| CS05075 | More than 4096 sets before DISTINCT | 54001 |
| CS05067 | Retained per-set aggregate/DISTINCT/order state or mask plan exhausts the statement budget | 53200 |

Aggregate FILTER retains:

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS05072 | FILTER on a scalar/non-aggregate call | 42809 |
| CS05073 | Same-scope aggregate inside FILTER | 42803 |
| CS02003 | Non-Boolean FILTER condition | 42804 |

See [FILTER evaluation and placement](sql/language/clauses/filter.md).

## OQL expression subqueries

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CD00014 | Direct IN subquery requires SELECT RAW or SELECT VALUE | — |
| CD00015 | Derived FROM SELECT has no alias | — |
| CD01033 | FROM expression has no explicit alias or implicit field name | — |
| CD01034 | Unbound source variable without an input-row scope | — |
| CD01036 | VALUES subquery references its destination binding without a local declaration | — |

[Subqueries](document/language/expressions/subqueries.md) share the existing CD05018 memory budget
and CD05015 projection-depth guard. Correlation and DML subqueries execute.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CD05020 | Shared expression/lookup/set-operation/window work budget exhausted across subqueries, expression sources, key joins and compounds, including cache hits and window sort comparisons | — |

## Correlated GQL EXISTS

These codes have no assigned SQLSTATE. See [EXISTS](graph/language/expressions/exists.md).

| Code | Meaning and trigger |
| --- | --- |
| CG00013 | EXISTS lacks a nonempty braced pattern |
| CG01019 | Proven incompatible correlated pattern kind |
| CG02016 | Incompatible runtime correlated entity kind |
| CG05027 | Malformed/missing correlated subplan or missing argument |

## SQL window functions

See [OVER and WINDOW](sql/language/clauses/window.md) for placement, inheritance and memory rules.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS00011 | Window argument count or call modifier | 42601 |
| CS01064 | Duplicate WINDOW name | 42P20 |
| CS01065 | Unknown/self/forward window reference | 42704 |
| CS01066 | Copied PARTITION BY, overridden ORDER BY or copying an explicit frame | 42P20 |
| CS02068 | Non-integer offset or bucket count | 42804 |
| CS02069 | Incompatible navigation value/default types | 42804 |
| CS02070 | Noninteger ROWS frame offset | 42804 |
| CS02071 | NULL frame offset | 22004 |
| CS02072 | Negative frame offset | 22013 |
| CS02073 | Noninteger NTH_VALUE index | 42804 |
| CS02074 | Unsupported offset RANGE ordering-key domain | 0A000 |
| CS02075 | Incompatible RANGE offset domain | 0A000 |
| CS02076 | Negative or NaN RANGE offset | 22013 |
| CS05076 | Window placement or missing OVER | 42P20 |
| CS05077 | Nested window | 42P20 |
| CS05078 | Nonpositive NTILE count | 22014 |
| CS05079 | Window state exceeds statement memory grant | 54000 |
| CS05080 | Invalid frame boundary categories | 42P20 |
| CS05081 | Row variable, aggregate or window in frame offset | 42P20 |
| CS05082 | Nonpositive NTH_VALUE index | 22016 |
| CS05083 | OVER on a scalar function | 42809 |
| CS05084 | Application/order-sensitive or restart-path frame recomputation exceeds 1,000,000 candidate visits per statement | 54000 |
| CS05086 | Offset RANGE has other than one ORDER BY key | 42P20 |
| CS05087 | GROUPS without ORDER BY | 42P20 |
| CS05088 | NULL treatment on a function other than LAG/LEAD/FIRST_VALUE/LAST_VALUE/NTH_VALUE | 42601 |

## Identity integration

[Identity columns](sql/language/clauses/identity.md) use owned sequences and early-bound column defaults.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS03078 | ADD GENERATED requires NOT NULL | 55000 |
| CS03079 | Column has no identity for the ALTER operation | 55000 |
| CS03080 | Sequence required by identity or column default | 2BP01 |
| CS03081 | Invalid OWNED BY target or identity ownership change | 55000 |

Allocator exhaustion retains CS02002 (22003). A disappearing identity incarnation or an unplanned
live referential sequence-default dependency uses retryable CS04067 (40001); retry to replan.
Backfill memory exhaustion uses CS05067 (53200) before publication.

## Pattern comprehensions

[Pattern comprehensions](graph/language/expressions/pattern-comprehensions.md) collect every correlated inner match in order.
The optional path name shadows locally; other existing pattern names correlate. NULL arguments
produce no matches, duplicates and NULL projections remain, and zero-hop relationship quantifiers
are accepted. Inner aggregates are refused. EXPLAIN shows CollectApply. Collection shares the
statement operation, snapshot, update overlay and work/memory budgets (CG05004/CG05020).
Scalar composite results use graph.composite-values; entity lists remain CG05001 until #1662.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CG00014 | Pattern comprehension requires a nonempty path and projection | — |
| CG05028 | Malformed pattern comprehension, aggregate projection or missing collection plan | — |

## Foreign-key update declarations

ON UPDATE CASCADE, SET NULL and SET DEFAULT execute on stored-key changes. RESTRICT is immediate;
NO ACTION checks the statement-final state.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS05085 | Different referential-action origins propose conflicting replacements for one column | 27000 |

All closures, including plain DELETE CASCADE, charge StatementMemoryBudget (CS05067 / 53200).
Duplicate/incomplete action syntax retains CS00003. Invalid catalog actions use CS06059 (XX001),
unsupported table extensions CS06060 (0A000), and earlier catalog formats CS06041. Compiled v8 artifacts
are refused with InvalidDocument at schema.format. See [constraints](sql/language/constraints.md#on-update-declarations).

## Window frames and aggregate execution

[ROWS, RANGE offsets, GROUPS and EXCLUDE](sql/language/clauses/window.md) execute, with NULL treatment for
navigation and frame value functions. Safe native moving aggregates run in O(n) work.
Application/order-sensitive aggregates retain CS05084; volatile or subquery arguments/FILTER
use restart semantics and that fallback can also reach CS05084 for native aggregates. Visits
count before FILTER/arguments across functions, partitions and stages, including under LIMIT.
Equal cached frames spend none. ANALYZE reports frame_visits, transitions, inverse_transitions
and boundary_visits. CS05079 covers window grant exhaustion with no plain SELECT bytes live;
when plain bytes fill the grant first it uses CS05067 (53200). DML/recursive cache admission to
the window owner can also use CS05067. Eligible stages can spill one partition larger than the remaining grant. A failed fallback
preserves the original memory code. See [window spilling](sql/performance.md#root-sort-spilling).

## GQL composite queries

[UNION, EXCEPT, INTERSECT and OTHERWISE](graph/language/clauses/union.md) execute with isolated operand scopes, matching case-sensitive
columns, type reconciliation and one statement snapshot. UNION keeps the first structural
occurrence; UNION ALL preserves duplicates. Paging is operand-local and UNION binds above NEXT.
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
| CG05029 | Modifying operand or stage in a composite pipeline | — |
| CG05030 | UNION duplicate-elimination state exceeds the shared memory grant | — |
| CG05031 | Internal statement lookup unexpectedly lacks its key; original KeyNotFoundException is retained | — |
| CG05032 | EXCEPT/INTERSECT retained frames, rows or hash state exceed the shared memory grant | — |

## SQL transaction isolation

[SET TRANSACTION](sql/language/statements/set-transaction.md) changes the current block before its first admitted data statement,
including plain EXPLAIN and failed data/DDL attempts. Parse/control failures leave configuration
open. READ UNCOMMITTED maps to ReadCommitted; REPEATABLE READ maps to Snapshot, fixed at the
original BEGIN even after early SET. This differs from PostgreSQL's first-query snapshot.
Outside-block SET changes no default, including for SERIALIZABLE. Refusals preserve the block.

| Code | Meaning and trigger | SQLSTATE |
| --- | --- | --- |
| CS00012 | Malformed or incomplete transaction isolation mode | 42601 |
| CS04071 | SET outside a block: warning and successful no-op | 25000 |
| CS04072 | SET after the first admitted data statement or during an operation | 25001 |
| CS04073 | SERIALIZABLE in a state-valid BEGIN or active usable block | 0A000 |
| CS04074 | SET TRANSACTION while any named savepoint is active | 25001 |

## OQL key joins and NEST

[Key JOIN and NEST](document/language/clauses/join.md) execute left to right with UNNEST, per-source META and synthetic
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

## HTTP health binding

CK07102 reports an HTTP health listener socket bind failure in DatabaseException.Diagnostics.
The original Web startup failure and socket cause are retained; host startup rolls back prior
services. Unsupported managed health assignments are skipped with informational Hosting event 18,
while event 19 reports replacement of a different explicit health URI. Neither event changes
readiness. See [health composition](../dotnet-apis/resources/database/assimalign-cohesion-database-hosting/design.md#platform-endpoints-and-http-health).

## OQL compound queries

OQL compound ordering reports CD01037 for an all-RAW/VALUE result with no named members, or
CD01038 for an unbound member, META or star. Neither has an assigned SQLSTATE. Distinct keys,
right-side multiset keys/counters, sort and output state use CD05018; compound row/equality/sort
work uses CD05020. UNION, INTERSECT and EXCEPT, including ALL, execute in every query position.
Explicit DISTINCT modifiers and subqueries in compound ORDER BY remain CK00001.
CD05021 means planning, EXPLAIN or evaluation exhausted the executing thread's available stack;
the statement fails and the session stays open, including over TCP. It has no assigned SQLSTATE.
See [set operations](document/language/statements/select.md#set-operations).

## OQL MERGE and windows

[MERGE](document/language/statements/merge.md) executes matched updates and deletes
and unmatched inserts. [Windows](document/language/statements/select.md#windows) execute ranking,
navigation, frame value and aggregate functions. These diagnostics have no assigned SQLSTATE.

| Code | Meaning and trigger |
| --- | --- |
| CD01039 | Direct MERGE AST has an invalid source, form or action shape |
| CD01040 | MERGE references the unavailable ON KEY target, an unnamed AST root or invalid metadata receiver |
| CD01041 | Empty or duplicate WINDOW name |
| CD01042 | Unknown, self or forward window reference |
| CD01043 | Copied window supplies PARTITION BY/replaces ORDER BY, or direct OVER has neither/both name and specification |
| CD01044 | Window in an invalid position or window-only function without OVER |
| CD01045 | Window nested in another window's argument or key |
| CD01046 | Multiple MERGE UPDATE or DELETE actions select one target document. `MERGE selected more than one UPDATE or DELETE for target '{0}'.` |
| CD01047 | Frame start and end categories cannot form a frame. `The window frame start and end categories cannot form a frame.` |
| CD01048 | An explicit frame has no ORDER BY after named windows resolve. `An explicit window frame requires ORDER BY.` |
| CD01049 | The function does not accept an explicit frame. `This function does not accept an explicit window frame.` |
| CD01050 | FROM FIRST or FROM LAST modifies a function other than NTH_VALUE. `FROM FIRST or FROM LAST requires NTH_VALUE.` |
| CD01051 | Null treatment modifies a function other than FIRST_VALUE, LAST_VALUE, NTH_VALUE, LAG or LEAD. `This function does not accept RESPECT NULLS or IGNORE NULLS.` |
| CD01052 | OVER is applied to a known scalar function. `OVER requires an aggregate or window function.` |
| CD01053 | A parenthesized specification copies a named window with a frame. `A named window with a frame cannot be copied.` |
| CD05018 | The statement memory budget is exceeded, including retained MERGE actions, window frames, replay inputs or results |
| CD05020 | The statement work budget is exhausted, including MERGE probes and window evaluation |
| CD05022 | Retired and reserved following the introduction of MERGE execution |
| CD05023 | Multiple MERGE INSERT actions select the same destination key. `MERGE selected more than one INSERT for document key '{0}'.` |
| CD05024 | Frame recomputation for registered aggregates or volatile inputs exceeds 1,000,000 input visits in one statement. `Window frame recomputation exceeds 1,000,000 input visits in this statement.` |

A RANGE offset raises CK00001 with `RANGE offsets are not supported.` An invalid NTH_VALUE index
uses CK00001 with `NTH_VALUE requires a positive Int64 integer literal index.` With OVER, an
unknown function reports CD00008 before window-modifier validation. CD00006 covers invalid
function arity. An invalid ALL or DISTINCT argument list on an aggregate window uses CD01029.
Aggregate overflow uses CD02007.

MERGE uses CD02008 for an invalid insert key or an unrepresentable document value. An insert key
that already existed in the statement snapshot raises CD03012. A concurrent destination change
can raise CD04102. RETURNING retains its CD05019 depth limit.

## GQL inline CALL

Returning and unit [CALL subqueries](graph/language/clauses/next.md#inline-call-subqueries) share
statement work and memory. The following conditions have no assigned SQLSTATE.

| Code | Meaning and trigger |
| --- | --- |
| CG00002 | Nonempty CALL body ends in WITH, or its final segment neither writes nor returns. `A CALL body must end with RETURN or contain a data-modifying clause. WITH cannot conclude the body.` |
| CG00007 | A write inside a nested CALL is incompatible with read-only catalog introspection |
| CG01024 | Returned name shadows an outer binding, including imports and star expansion |
| CG01025 | Warning when OPTIONAL modifies a unit CALL, which already preserves every input. `OPTIONAL is redundant on a unit CALL.` |
| CG03003 | A statement with a writing CALL inspects, updates, matches through, or delivers an entity it deleted earlier. `The entity was deleted earlier in this statement.` |
| CG05001 | A returning CALL concludes the enclosing query, or ExecutePaths receives a writing query |
| CG05029 | A composite operand writes directly outside a CALL |
| CG05033 | A composite operand contains a writing CALL, or a CALL combines a composite query with a write. `A composite query cannot materialize writes for each CALL invocation.` |
| CK00001 | An empty, EXPLAIN, catalog, schema or transaction CALL body uses `CALL requires a nonempty query body.` Named procedures, FOREACH and CALL IN TRANSACTIONS also use CK00001. |

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/docs/DESIGN.md`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlJsonPathFixTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Execution/GraphUpdates.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Execution/SqlPlanExecutor.Subqueries.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Planning/GraphPlanner.Composite.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Evaluation/DocumentExpressionEvaluator.WindowFold.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeAtomicityTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeExecutionTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlSortSpillConformanceTests.RecursiveLifetime.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Binding/SqlBoundTableCache.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentAggregateMemory.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Properties/ErrorMessages.resx`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/Properties/ErrorMessages.resx`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Properties/ErrorMessages.resx`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlWritingCallTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlCallDeletedEntityTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Planning/GraphPlanner.Call.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Merge.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlQueryParser.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/src/StorageTempRunReader.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Execution/SqlPlanExecutor.WindowPartition.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Execution/SqlRecursiveSpool.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Execution/SqlMembershipVector.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Properties/ErrorMessages.resx`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Exceptions/TextException.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md`.
- **T3 batch 6** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md`, code/tests and `cohesion/docs/EVENT_SOURCES.md` at `a3daa99a0`.

- **T3 batch 5** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md`, code/tests and `cohesion/docs/EVENT_SOURCES.md` at `2dd935103`.
- **Batch 19, SQ-A3** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md` and `Assimalign.Cohesion.Database.Sql/src/Internal/Provisioning/SqlProvisioningCodes.cs` at `0b00f181e`, checked against code and tests.
- **Savepoint fix pass** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SavepointFixTests.cs`, `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Client/tests/SavepointFailureWireTests.cs` and `cohesion/resources/Database/Assimalign.Cohesion.Database/tests/SavepointSeamTests.cs` at `ff5112515`.
- **Batch 14** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md` at `c3dc498bf`, checked against the batch-14 code and tests.

- **Batch 13** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md` at `4ef359bad`, checked against code and tests.

- **Batch 12** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md` at `4607aa81f`, checked against code and test cases.

- **Batch 11** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md` at `ae48b04cb`, checked against the executable tests.

- **Batch 10** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md` at `1f654d2d2`; sequence sorting accounting follows executor code and `SqlSequenceFifthPassTests.Accounting.cs`.
- **Batch 9** — `cohesion/resources/Database/Assimalign.Cohesion.Database/docs/ERROR-CODES.md` at `46803a9ba`.
