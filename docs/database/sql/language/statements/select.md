# SELECT (Cohesion SQL)

Retrieves rows from stored tables and system relations, including N-way joins and products.

> **Status:** Partial. The documented subset is measured against the live SQL engine.

## Syntax

```syntaxsql
[ WITH [ RECURSIVE ] common_table_expression [ , ...n ] ]
SELECT [ DISTINCT ] [ TOP ( count_expression ) ] <select_list>
[ FROM <table_source> [ <join> ...n ] [ , <table_source> [ <join> ...n ] ...n ] ]
[ WHERE search_condition ]
[ GROUP BY expression [ , ...n ] ]
[ HAVING search_condition ]
[ WINDOW window_name AS ( window_specification ) [ , ...n ] ]
[ ORDER BY <order_by_item> [ , ...n ] ]
[ LIMIT count_expression ] [ OFFSET count_expression [ ROW | ROWS ] ]
-- Or OFFSET then LIMIT; or FETCH FIRST/NEXT [count] ROW/ROWS ONLY with OFFSET in either order.
[ ; ]

<select_list> ::= <select_item> [ , ...n ]
<select_item> ::= * | [ schema_name . ] table_name . * | expression [ [ AS ] column_alias ]
<table_source> ::= [ schema_name . ] table_name [ [ AS ] table_alias ]
                 | ( select_statement ) [ AS ] table_alias [ ( column_name [ , ...n ] ) ]
<join> ::= { [ INNER ] JOIN | LEFT [ OUTER ] JOIN | RIGHT [ OUTER ] JOIN | FULL [ OUTER ] JOIN } <table_source>
           { ON search_condition | USING ( column_name [ , ...n ] ) }
         | CROSS JOIN <table_source>
         | NATURAL [ INNER | LEFT [ OUTER ] | RIGHT [ OUTER ] | FULL [ OUTER ] ] JOIN <table_source>
<order_by_item> ::= { expression | column_alias | select_list_ordinal } [ ASC | DESC ]
```

## Arguments

- **`select_list`** — Expressions produce output columns; unqualified `*` expands the input columns.
- **`table_source`** — A stored table, schema-qualified system relation or [aliased derived query](../clauses/from.md#derived-tables).
- **`search_condition`** — A predicate; only `TRUE` retains a row, pair, or group.
- **`select_list_ordinal`** — A one-based output position after wildcard expansion.
- **`nonnegative_integer`** — The row count for `LIMIT` or skipped count for `OFFSET`.

## Supported clauses

| Form | Support | Boundary |
| --- | --- | --- |
| Projections, aliases, `DISTINCT`, `WHERE` | Supported (measured) | Executable scalar expressions only |
| [INNER/LEFT/RIGHT/FULL JOIN](../clauses/join.md) ... ON or USING | Supported (measured) | Outer joins NULL-extend unmatched sides; FULL requires a safe mandatory hash equality |
| CROSS JOIN, comma sources | Supported (measured) | Cartesian products; JOIN binds more tightly than comma |
| `GROUP BY`, `HAVING`, [aggregates](../functions/aggregate-functions.md) | Supported (measured) | FILTER, DISTINCT/ALL and input ORDER BY; Boolean/statistical and string aggregates |
| `ORDER BY` | Supported (measured) | Source expressions, output aliases, and output ordinals |
| [LIMIT, OFFSET, FETCH and TOP](../clauses/limit-offset.md) | Supported (measured) | One limit family; TOP is a lexical alias; nonnegative Int64 counts |
| Correlated and uncorrelated subqueries | Supported (measured) | Scalar, membership, and existence forms |
| `UNION`, `INTERSECT`, `EXCEPT` [ALL / DISTINCT] | Supported | [Set operations](../clauses/set-operations.md) in every query position; combined ORDER BY uses output names/ordinals |
| SELECT ALL | Recognized, not supported (`CK00001`) | ALL as a set quantifier executes |
| Derived tables | Supported (measured) | FROM, JOIN and comma inputs with required alias; outer ordering over derived outputs accepts per-key NULLS FIRST/LAST |
| [WITH and WITH RECURSIVE](../clauses/with.md) | Acyclic definitions and recursive fixpoints execute | Shared readers pull on demand; retained state uses statement memory |
| FOR UPDATE / FOR NO KEY UPDATE / FOR SHARE / FOR KEY SHARE | Recognized, not supported (`CK00001`) | SELECT locking tails, including CTEs and subqueries |
| Windows | Supported subset | [OVER and WINDOW](../clauses/window.md); ranking, distributions, navigation, aggregate and frame value functions |

## Remarks

[WITH](../clauses/with.md) binds query definitions; acyclic lists materialize reachable
definitions once under the statement snapshot, before any write. Targets remain stored tables.

The conformance contract measures these subsets through the live engine, including wire execution.
A SELECT without FROM reads one implicit row, at the top level and in nested queries, views,
derived tables, CTEs and set operands. Scalar expressions and function calls therefore return one
row. WHERE FALSE or NULL, LIMIT 0 or OFFSET 1 can remove it. Aggregation, DISTINCT and ordering
follow ordinary semantics; COUNT(*) over the unfiltered implicit row is 1, and over WHERE FALSE
is 0. A wildcard without FROM fails planning with CS05013.
Qualification identifies a schema within the current database, never another database.

`WHERE` filters input before grouping, and `HAVING` filters completed groups. Ordering precedes
pagination. `NULL` sorts first ascending and last descending. Equal ordering keys have unspecified
order; supply a unique tie-breaking key for deterministic paging across access paths. See the individual clause pages for
alias precedence, grouping validity, collation, and subquery cardinality.

[Windows](../clauses/window.md) run after grouping/HAVING and before DISTINCT, final ordering
and paging. Full window partitions are evaluated even with LIMIT; window functions are legal
only in SELECT output and ORDER BY at each query level.

### Bounded result selection

Without ORDER BY or DISTINCT, a limit stops output evaluation after OFFSET + LIMIT qualifying
rows. Stored-table and system-view scans stop reading at that point; LIMIT 0 reads no input on
these paths. Rows skipped by OFFSET still evaluate their projections. Unvisited rows make no
projection calls and raise no projection errors, including volatile function calls.

Grouped queries still consume aggregate input, but stop group projection and HAVING evaluation
once the window is filled. Correlated queries stop evaluating outer rows. Eligible joins stream
matches into projection; only projection stops at the window. ON/WHERE still drain every
candidate, including at LIMIT 0. Hash-build and loop-inner buffers still retain their inputs.
Volatile outputs, subquery staging and deferred collations can keep the materialized fallback.
Set operands retain their existing evaluation. DISTINCT completes
before pagination and does not use this early stop. Planning errors remain errors even when a
limit would return no rows.

An [ordered index scan](../clauses/order-by.md#index-order) can supply single-table ORDER BY
and stop after OFFSET + LIMIT qualifying rows. Other ORDER BY paths with a non-DISTINCT limit examine every qualifying input while retaining only
the best OFFSET + LIMIT rows. Deferred collations and independent volatile outputs use a full sort;
see [ordering evaluation](../clauses/order-by.md#evaluation-order). Evaluation completes before delivery; an eligible spilled result decodes lazily.

Every retained SELECT buffer shares StatementMemoryBudget (64 MiB by default), including joins,
sorts, group state, set operations, caches and results. A root ORDER BY or ordered DISTINCT can
spill when its reservation would refuse CS05067. Delivery of a spilled result is lazy; dispose
the result even after completing or canceling enumeration. At most eight returned spilled client results may
remain live per session; internal statement runs take no slot. See [spill eligibility, capacity and reader lifetime](../../performance.md#root-sort-spilling).

[USING](../clauses/join.md#using-columns) merges names and chooses a common type. Unqualified `*`
expands visible columns after merging; aliases and ordinals in ORDER BY count those columns.
Qualified `t.*` and `schema.table.*` expand that input's own columns with outer-join nullability. The [JOIN examples](../clauses/join.md#examples) cover
INNER, LEFT, USING, CROSS and comma forms with results.

SELECT and RETURNING lists have at most 1,664 syntactic or expanded targets (CS05097 / 54011).
See [NATURAL name rules, wildcard aliases and view freezing](../clauses/join.md#natural-joins).

## Index access

[ORDER BY](../clauses/order-by.md#index-order) can use leading index keys after equality-bound
prefixes, including `IS NULL`, in forward or backward order. This is cost-selected and preserves
the full WHERE filter. Joins, grouping and windows retain their sort.

[Partial indexes](create-index.md#partial-indexes) are eligible when the input's own WHERE or
input-local INNER JOIN ON conjuncts prove their predicate. A proof can enable seeks, ranges,
correlated probes or a complete scan of the indexed subset. Parameters can supply ordinary
seek values below, but cannot prove partial-index eligibility.

Index ranges are read in bounded cancellable batches. Cancellation reaches cursor open, each
move, latch waits and page/entry reads; pages and the tree latch are released before expression
evaluation. This bounds index-range buffering; SELECT retains its result-materialization rules.

SELECT, [UPDATE](update.md) and [DELETE](delete.md) share index eligibility and bounded probe-based cost selection. Mandatory
AND terms can supply `=`, `<`, `<=`, `>` or `>=` comparisons between a direct indexed column and
a non-NULL, nonvolatile value evaluable during planning, such as a literal or bound parameter.
The column may be on either side; non-negated BETWEEN supplies inclusive bounds. Target aliases
and qualified references resolve normally. Conversion to the column's storage type must preserve
the comparison value.

An index can use equality on a leading key prefix, optionally followed by a range on the next key;
a range on its first key also qualifies. Bounded probes rank eligible costs first; ties prefer the longest equality prefix, then a usable
range, uniqueness and index name. Ranges support integer, Decimal, Boolean and temporal keys,
and string/character keys under the index's matching byte-expressible collation. Guid, binary and
JSON keys support equality only. Floating-point ranges scan, and floating signed-zero comparisons
do not supply a seek bound. A mismatched string collation also supplies no bound.

Computed key expressions, column-to-column comparisons, scalar-subquery comparands, NULL
comparands, IS NULL, NOT BETWEEN and a top-level OR do not supply bounds. Without another usable
AND term, execution scans. The full WHERE, including subqueries, still filters every candidate.
Only TRUE qualifies; NULL comparisons yield UNKNOWN and select no row. SQL has no MISSING value.

Execution falls back to a residual-filtered scan when the bound index was dropped or replaced,
including reuse of its name for different keys. [EXPLAIN](explain.md) shows the planned IndexSeek
and bounds or TableScan. Seek selection changes access, not predicate results.

For [JOIN](../clauses/join.md#predicate-safety), proven non-throwing single-input restrictions can
filter both inputs early and choose equality/range seeks. Compatible equijoin keys propagate exact
constants; a full unique seek can drive the first INNER pair even when written second. LEFT keeps
nullable-side WHERE predicates after NULL extension. Casts, arithmetic and calls that may throw
remain at their original evaluation level; Immutable or Stable metadata alone is insufficient.
Both constant input seeks and inner join probes fall back to scans if their planned index is
dropped or replaced. Complete ON/WHERE predicates preserve NULL and duplicate-row semantics.

## Examples

### A. Create the conformance fixture

Execute each statement separately. Later examples referring to `t` use this fixture.

```sql
CREATE TABLE t (id INT PRIMARY KEY, name TEXT, age INT);
INSERT INTO t VALUES (1, 'Ada', 36), (2, 'Grace', 45), (3, 'Alan', 41);
```

### B. Project and filter

```sql
SELECT id, age + 1 AS next_age FROM t ORDER BY id;
SELECT id FROM t WHERE age > 40 AND name LIKE 'G%' ORDER BY id;
```

The first query returns `(1, 37)`, `(2, 46)`, and `(3, 42)`; the second returns `2`.

### C. Select without FROM

Execute each query separately:

```sql
SELECT 1;
SELECT (SELECT 42) AS answer WHERE 1 IN (SELECT 1) AND EXISTS (SELECT NULL);
SELECT 1 WHERE NULL;
SELECT COUNT(*) WHERE FALSE;
SELECT answer FROM (SELECT 1 AS answer) d;
```

The results are one row containing 1, one row containing 42, no rows, one row containing 0,
and one row containing 1. EXISTS counts its projected NULL as a row. SELECT * without FROM
fails CS05013. A non-Boolean WHERE or HAVING fails CS02003 (42804); see
[search conditions](../clauses/where.md#boolean-search-conditions).

### D. Stop before a later projection error

Execute these statements separately:

```sql
CREATE TABLE bounded_rows (id INT);
INSERT INTO bounded_rows VALUES (1), (3);
SELECT 10 / (id - 3) FROM bounded_rows LIMIT 1;
SELECT 10 / (id - 3) FROM bounded_rows LIMIT 0;
```

The queries return one row containing `-5`, then no rows. Neither evaluates division for `id = 3`.
`SELECT id FROM bounded_rows ORDER BY 10 / (id - 3) LIMIT 1` instead fails with
CS02001 (22012), because ordering evaluates the later key.

### E. Run a query from .NET

This complete client program assumes the fixture exists in database `audit` on the configured
Transmission Control Protocol (TCP) endpoint. Reference `Assimalign.Cohesion.Database.Sql.Client`
and `Assimalign.Cohesion.Connections.Tcp`.

```csharp
using System;

using Assimalign.Cohesion.Connections.Tcp;
using Assimalign.Cohesion.Database.Client;
using Assimalign.Cohesion.Database.Sql.Client;

await using var client = SqlClient.Create(new SqlClientOptions
{
    Settings = DatabaseConnectionSettings.Parse(
        "Database=audit;Endpoint=127.0.0.1:5439"),
    ConnectionFactory = new TcpConnectionFactory()
});
await using var connection = await client.ConnectAsync();
var command = new SqlCommand(
    "SELECT id FROM t WHERE age > @minimum ORDER BY id;")
    .WithParameter("minimum", 40);
SqlResultSet rows = await connection.QueryAsync(command);
foreach (SqlRow row in rows)
{
    Console.WriteLine(row.GetInt32(0));
}
```

The client materializes the complete result. One connection executes one command at a time.

## See also

[FROM](../clauses/from.md) · [JOIN](../clauses/join.md) · [WHERE](../clauses/where.md) · [ORDER BY](../clauses/order-by.md) · [Subqueries](../expressions/subqueries.md)

[Statements](index.md) · [Language (SQL)](../index.md)

Eligible root plain hash aggregation and scan/system-view unordered DISTINCT also spill fixed
states. Root INNER/LEFT/RIGHT/FULL hash joins spill only plain column keys; a computed key
(CASE, COALESCE or arithmetic) still refuses CS05067 at its memory boundary. See
[hash aggregation](../../performance.md#hash-aggregation-and-distinct-spilling) and
[join eligibility](../../performance.md#hash-join-spilling).

Eligible SELECT outputs, CTAS sources, window partitions, membership subqueries and recursive CTE
rows and duplicate state can spill on memory pressure. Eligibility depends on the catalog,
collations, record width and available temporary space. Internal runs take no client-result slot.
INSERT SELECT keeps its source in memory and refuses CS05067 before writing if the source exceeds
StatementMemoryBudget.
See [complete eligibility, refusals and limits](../../performance.md#root-sort-spilling).

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Execution/SqlPlanExecutor.WindowSpill.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Execution/SqlPlanExecutor.Membership.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Execution/SqlPlanExecutor.RecursiveTables.cs`.
- **Bounded selection and evaluation order** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlBoundedExecutionTests.cs`, `SqlBoundedSelectionRegressionTests.cs` and `SqlLanguageConformanceTests.cs` in the same directory.
- **Implicit row and composition** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlConstantSelectTests.cs`.
- **Wire results** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Client/tests/SqlSubqueryWireTests.cs`.

- **Access selection** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Internal/Planning/SqlPlanner.cs`.
- **DML equivalence** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlDmlSeekTests.cs`.
- **Join restrictions and driving input** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlJoinExecutionTests.cs`.
- **Join error safety** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlJoinPredicateSafetyTests.cs`.

- **Dialect contract** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Language/docs/DIALECT.md`
- **Execution cases** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlLanguageConformanceTests.cs`
- **Implementation** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Client/docs/OVERVIEW.md`
- **Implementation** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Client/src/SqlCommand.cs`
- **Implementation** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Client/src/SqlRow.cs`
- **TCP client transport** — `cohesion/libraries/Connections/Assimalign.Cohesion.Connections.Tcp/src/TcpConnectionFactory.cs`
