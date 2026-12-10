# NEXT

Starts the next segment of one source-ordered GQL statement.

> **Status:** Implemented. Applies after RETURN or a modifying segment.

## Syntax

```syntaxsql
RETURN projection [ return_tail ] NEXT next_segment
modifying_segment NEXT next_segment
```

## Remarks

All stages run in source order in one statement transaction. LET/FILTER/FOR, MATCH and writes can
compose; RETURN … NEXT passes its projected rows to the following segment. Only aliases and
bare-variable projections carry referenceable names; star carries every current name in order.
Unaliased computed outputs cannot be named later. NULL values remain rows. GQL has no MISSING value.
See [WITH](with.md) for projection scope and duplicate carried bindings.

NEXT after a modifying segment without RETURN starts with **one empty binding and no scope**.
It does not carry the previous write's per-row bindings. A statement sees its own earlier writes
under Snapshot and ReadCommitted; an unknown label empties its MATCH stage, rather than skipping
unrelated later stages. A write anywhere takes the writer lock before the first stage. Later
paging does not reduce earlier mutations. Failure rolls back the statement under session
transaction rules.

For linear pipelines, only final columns govern wire result admission. Read-only composed queries can use ExecutePaths
for one mandatory entity/path final column; any write stage is refused by that path API. Intermediate
collect/UNWIND is permitted. Final lists of entities remain unsupported over the wire (CG05001; #1662).

[UNION, EXCEPT, INTERSECT and OTHERWISE](union.md) all bind more tightly than NEXT. Each segment can be a composite, whose operands
receive the preceding segment's complete projected binding table in isolated scopes. A NEXT
inside parentheses stays in its operand. For example,
`RETURN 1 AS x UNION ALL RETURN 2 AS x NEXT RETURN x*10 AS x` returns rows 10 and 20.
Composite pipelines require read-only operands. A writing CALL raises `CG05033`. Other writes
raise `CG05029`. Each operand is checked for wire output before execution.

## Inline CALL subqueries

```syntaxsql
[ OPTIONAL ] CALL [ (variable [ , ...n ]) | (*) | () ] { query }
```

A returning CALL invokes its body once per incoming row and joins every returned row to that input.
An empty invocation removes the input row. OPTIONAL CALL instead emits one row with NULL for
each returned binding; an actual NULL result still counts as a real row. Empty outer input
invokes nothing. Even an uncorrelated body runs for each input row, without caching. Grouping,
DISTINCT, ordering and paging apply separately to each invocation.

| Scope | Imports |
| --- | --- |
| Omitted | None, except for the supported leading importing WITH translation below |
| () | None explicitly |
| (*) | All current bindings |
| (a, b) | Exactly the named bindings |

Imports retain their scalar/entity/path kinds and remain visible across inner WITH, NEXT and
composite boundaries. They cannot be rebound (CG03003). A missing import uses CG05001; importing
a variable removed from scope fails binding. An outer row can carry a deleted entity by identity.
Inner declarations stay local and escape only through the final
RETURN. Returned bare variables or aliased expressions add names to the outer row; computed
results require aliases (CG05001).

Every returned name must be absent from the outer scope (CG01024), including imported names and
RETURN * expansions. RETURN * still expands imports after an inner WITH, so it is conservatively
refused with CG01024 when imports exist, even if WITH projects only local names. A returning CALL
cannot conclude the enclosing query by itself (CG05001); follow it with the ordinary RETURN or
mutation conclusion.

With an omitted scope, a leading importing WITH translates to imports only when it contains bare
variables without aliases, or star, and no DISTINCT, GROUP BY, ORDER BY, paging or WHERE. Explicit
ALL is accepted. No later WITH, NEXT or composite stage may follow that importing WITH; composite
operands must import the same set (order may differ). Otherwise this translation refuses CK00001.
With an explicit scope clause, WITH is an ordinary inner projection.

The read-only UNION, EXCEPT, INTERSECT, OTHERWISE and NEXT rules apply inside the braces.
All operands validate even if empty or skipped. The body shares the outer GraphOperation,
snapshot, parameters, transaction clock, cancellation and work/memory budgets. Each invocation
and emitted CALL row adds one work unit beyond inner operator work. Grants and cursors release
on completion, early exit, refusal or cancellation. For a returning body, EXPLAIN shows `Apply` or `OptionalApply` for reads and `WriteApply` or
`OptionalWriteApply` for writes. A unit body appears as `UnitApply`.

### Writing and unit bodies

A writing body can insert, merge, update or delete graph data. The engine reads the outer input
before the first invocation, then finishes each invocation in input order. Later invocations see
earlier changes. A body can issue another CALL, match data it just created, or return values after
a write. All invocations run in one statement. A failure rolls back its writes.

A unit body has no final RETURN. Its final segment must contain a write, including a nested
writing CALL. It preserves each incoming row once, even when an inner MATCH finds zero or many
matches. As the final clause it produces no columns or rows. The affected count includes creations,
deletions and distinct surviving changes to existing entities per invocation. Repeated no-op updates
add zero. OPTIONAL on a unit body reports warning `CG01025`.

A deleted entity can travel through imports, lists, maps and paths. Identity comparison, null
tests and repeated DELETE remain valid. Reading its properties, updating it, using it as an
endpoint or match anchor, or returning it as part of a result fails the statement with `CG03003`.
Inside CALL, DELETE may be followed by RETURN of an independent value.

A nonempty body ending in WITH, or a read-only body without a final RETURN, fails with `CG00002`.
An empty block, named procedures, FOREACH and CALL IN TRANSACTIONS use `CK00001`. A composite
operand that contains a writing CALL, or a CALL that combines a composite with a write, fails
planning with `CG05033`. ExecutePaths admits read-only queries.

```sql
FOR k IN [2,1,2] CALL (k) {
  MERGE (n:CallKey {k:k}) ON CREATE SET n.hits=1 ON MATCH SET n.hits=n.hits+1
  RETURN n.hits AS seen
} RETURN k,seen;
```

With no existing `CallKey` nodes, this returns `(2,1), (1,1), (2,2)` and an affected count of 3.

Execute each query separately:

```sql
CALL { RETURN 1 AS y } RETURN y;
FOR x IN [1,2] CALL (x) { RETURN x+1 AS y } RETURN x,y;
FOR x IN [1,2] OPTIONAL CALL (x) { FILTER x=1 RETURN x+1 AS y } RETURN x,y;
```

The results are `1`; `(1,2), (2,3)`; and `(1,2), (2,NULL)` respectively.
`LET x=1 CALL (x) { RETURN x } RETURN x` instead refuses CG01024 before execution.
The public node is [GqlCallStage](../../../../dotnet-apis/resources/database/assimalign-cohesion-database-graph-language/gql-call-stage.md).

## Diagnostics

| Code | Meaning and trigger |
| --- | --- |
| CG00002 | Leading/trailing NEXT, NEXT after a bare MATCH, or WITH immediately followed by NEXT |
| CG05001 | Reference to a name omitted by a projection or invalid path/wire result shape |
| CG03003 | Reference to a deleted variable or a value used as an entity |
| CG01015 | Duplicate carried name |
| CG01024 | CALL result shadows an outer binding, including imports and RETURN * expansion |
| CK00001 | NEXT YIELD, named CALL, FOREACH, standalone ordering/paging, or immediate RETURN after DELETE outside CALL |

These codes have no assigned SQLSTATE. See [Diagnostics](../diagnostics.md).

## Examples

```sql
LET x = 1 RETURN x AS next NEXT LET y = next + 1 RETURN y;
```

Result: `2`.

```sql
INSERT (:Fresh {k:1}) NEXT MATCH (a:Fresh) RETURN a.k;
```

On an initially empty graph, result: `1`. The insert commits with the statement. The equivalent
INSERT followed directly by MATCH also executes in source order and sees the inserted node.

[SET](set.md) and [REMOVE](remove.md) participate in the same stage order. Later MATCH stages
see their working copies and introduced labels; carried entity references refresh through lists,
maps and paths. One final version publishes per updated entity.

[MERGE](../statements/merge.md) participates in this stage order. Later rows and stages see its
creations and SET changes. NEXT after a write without RETURN starts one empty binding with no scope.

## See also

[WITH](with.md) · [LET](let.md) · [FOR/UNWIND](for.md) · [RETURN](../statements/return.md) · [Clauses](index.md) · [GqlStage .NET API](../../../../dotnet-apis/resources/database/assimalign-cohesion-database-graph-language/gql-stage.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Planning/GraphPlanner.Call.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlCallDeletedEntityTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlWritingCallTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/tests/GraphCallSubqueryWireTests.cs`.
- **Inline CALL scope and execution** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlCallSubqueryTests.cs`, `GqlCallReviewTests.cs` and `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/docs/DIALECT.md`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Execution/GraphPlanExecutor.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlLinearCompositionTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/tests/GraphLinearCompositionWireTests.cs`.
