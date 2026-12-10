# EXPLAIN

Returns the chosen OQL plan without executing SELECT, INSERT, UPSERT, UPDATE, DELETE or MERGE.

## Syntax

```syntaxsql
EXPLAIN { select_statement | insert_statement | upsert_statement | update_statement | delete_statement | merge_statement } [ ; ]
```

## Remarks

Normal binding, parameter validation and provisioning admission apply to the wrapped statement. No
document is read by its data executor or inserted, even if the surrounding transaction commits. DDL,
nested EXPLAIN and ANALYZE are excluded with `CK00001`. Planning failures keep their codes.

The [shared eight-column shape](../../../sql/language/statements/explain.md) is node_id, parent_id,
operator, target, index, detail, estimated_rows and actual_rows. Nodes appear in depth-first
pre-order; available index-entry estimates are populated and actual counts remain NULL.
Operators include CollectionScan, IndexSeek, IndexIntersection,
SystemCollection, Insert, InsertSelect, Upsert, UpsertSelect, Update and Delete. IndexSeek reports its selected index and bounds.
Documents sends one JSON Document per row, including explicit null members. A test guard checks
that every plan record has a description mapping; this does not admit DDL under EXPLAIN.

VALUE/RAW uses ProjectValue for an ungrouped projection. DISTINCT adds a parent Distinct above
the projection or Group stage, without changing the shared result columns.

[SubqueryExpression](../expressions/subqueries.md) detail includes captured names and cache policy.
Nested plans bind without executing queries or callbacks, including in mutation statements.

EXPLAIN DELETE emits a Delete root with a CollectionScan or IndexSeek child and the chosen filter/access
detail. With the by_score index, `EXPLAIN DELETE FROM items WHERE score >= 2` describes Delete
with detail `filter=True; access=IndexSeek` and its by_score seek, without deleting documents.

EXPLAIN UPDATE emits an Update root and its CollectionScan/IndexSeek child. For example,
`EXPLAIN UPDATE items SET score = score + 1 WHERE score >= 2` describes the filter and chosen
access without changing scores.

EXPLAIN UPSERT returns an Upsert root for VALUES or UpsertSelect above its source SELECT plan.
`EXPLAIN UPSERT INTO items (KEY, VALUE) VALUES ('a', 1);` describes Upsert without replacing a.

LIMIT/OFFSET counts are validated without reads and appear as `limit=...; offset=...` in Select
detail. Composite IndexSeek detail prints every equality-prefix and next-path range bound, such as
`a = 1 AND b = 2 AND c <= 3`.

[UNNEST](../clauses/unnest.md) adds Unnest/LeftUnnest nodes between projection/grouping and access,
with each variable in Detail. Virtual-source expansion uses SystemCollectionScan. For example,
`EXPLAIN SELECT t FROM items d LEFT UNNEST d.tags t` describes LeftUnnest without expansion.

Array IndexSeek detail renders normalized DISTINCT ARRAY keys and
`distinct_documents=True; array_residual=True`, with posting-count estimates. Candidate
identities deduplicate before fetching, and the complete predicate remains a residual.
Array/scalar accesses can participate in IndexIntersection. See
[array access and fetch bounds](create-index.md#array-access-and-fetch-bounds).

## Key joins

[JOIN and NEST](../clauses/join.md) add KeyJoin, LeftKeyJoin, KeyNest or LeftKeyNest between
projection and initial access, with collection, alias, snapshot lookup and cache policy. No document
lookup occurs under EXPLAIN. Joined ordering retains a sort; index candidates report
key_join_requires_sort. For example, `EXPLAIN SELECT * FROM [1] AS a LEFT NEST items AS b
ON META(b).id = 'a'` shows LeftKeyNest without reading items.

## Index ordering eligibility

For ORDER BY, EXPLAIN describes the selected access and adds one IndexOrderCandidate per
visible index, including candidates for ORDER BY alone. Candidate detail includes include_missing,
order_eligible and order_reason. Eligible candidates also report order_direction (forward/reverse),
equality_keys, order_prefix_keys, `tie_break=document_identity` and `equal_key_buckets=complete`.
Select detail renders the written direction/NULLS placement.

The selected eligible access and candidate report `consumed=True; sort=elided`. The Select root
also reports `early_paging=True` when fixed projection types permit early termination, or
`early_paging=False; paging_reason=result_type_inference` when all matches must establish result
types. Other candidates report `consumed=False; sort=retained`; an eligible unselected candidate
adds `consumption_reason=not_selected` or `intersection_erases_order`. The ordinary predicate
choice wins if eligible; otherwise the first eligible index in ordinal name order wins.

ORDER BY must match consecutive index keys after any skipped equality-fixed leading keys.
Varying keys must share a direction. Sparse indexes require a mandatory predicate rejecting
leading MISSING: one AND branch can prove this; both OR branches must. Direct presence tests,
comparisons and BETWEEN can establish facts; calls and computed paths cannot. Nondefault NULLS
placement needs proof that both NULL and MISSING are excluded.

Lossy array/object tags cannot prove value order. UNIQUE scalar keys or suitable scalar predicates
can prove the domain. Otherwise a snapshot-visible existence probe of at most one entry/32 pages checks
complex tags on the first varying key, without fetching documents. An incomplete probe falls back.

| order_reason | Meaning |
| --- | --- |
| eligible | Candidate satisfies the proof |
| leading_missing_not_rejected | Sparse leading key may omit qualifying documents |
| not_an_index_prefix | ORDER BY path does not match the required consecutive key |
| non_index_expression | ORDER BY uses a computed expression |
| mixed_directions | Varying keys require different scan directions |
| null_placement_mismatch | Placement differs from index order and unknowns may qualify |
| complex_values | Probe found lossy array/object values |
| scalar_domain_unproven | Probe is incomplete, or a later varying key lacks a scalar proof |
| value_missing_becomes_null | VALUE/RAW projects MISSING as NULL, changing ordering ties |
| array_index | Index contains an array projection |
| grouping_changes_order | Grouping changes input order |
| distinct_changes_order | DISTINCT changes input order |
| unnest_changes_order | UNNEST changes input order |
| intersection_erases_order | Selected identity intersection loses index order |
| collection_scan | Selected access is a collection scan |

When no ordered access is consumed, the root reports `sort=retained; order_reason=...`, including
`intersection_erases_order`, a candidate's eligibility reason, `no_index` or `no_ordered_access`.

With `CREATE INDEX ix ON items (v INCLUDE MISSING)`, scalar/nullish-only items and
`EXPLAIN SELECT META().id FROM items ORDER BY v DESC NULLS LAST`, the candidate reports
`order_eligible=True; order_reason=eligible; order_direction=reverse; ...; consumed=True; sort=elided`.
Changing to ASC NULLS LAST without a predicate excluding unknowns reports null_placement_mismatch.
These reasons are plan details, not diagnostic codes.

### MERGE and windows

[MERGE](merge.md) explains as Merge, source operators, KeyLookup/KeyJoin,
MergeUpdate/MergeDelete/MergeInsert in order, filters and RETURNING. It evaluates no source,
key or action expression, performs no target probe and reads or writes no documents.
Action filters are evaluated after matching when the statement executes.

[Windows](select.md#windows) add WindowAggregate after grouping/HAVING, before projection,
DISTINCT and final paging. Detail lists the partition and order keys, shared sorts and the written or effective default frame for each frame-capable call.
EXPLAIN validates window names, placement, literal counts/offsets and budgets without reading values.

## Examples

For items containing one document and an index by_score on score:

```sql
EXPLAIN SELECT name FROM items WHERE score >= 2 AND score < 10;
EXPLAIN INSERT INTO items (KEY, VALUE) VALUES ('fresh', 1);
```

The first description includes IndexSeek, target items, index by_score and detail `score >= 2 AND
score < 10`. The second includes Insert; no fresh document is created.

## See also

[Statements](index.md) · [SELECT](select.md) · [INSERT](insert.md) · [DatabasePlanDescription](../../../../dotnet-apis/resources/database/assimalign-cohesion-database-execution/database-plan-description.md)

## Probe costs and indexed intersection

Bounded snapshot-visible index probes choose among eligible accesses; equal costs retain equality-prefix, range, UNIQUE and ordinal-name ties. Comparable complete indexed predicates may intersect ordered document identities before JSON reads, then apply the full predicate. Incomplete inputs keep a single driver. No persisted statistics or ANALYZE command exists.

EXPLAIN can read index metadata for costing but executes no document statement. IndexSeek estimates identify exact visible index-entry counts or lower bounds; IndexIntersection reports the minimum input count as an upper bound. actual_rows stays NULL. See [access design](../../../../dotnet-apis/resources/database/assimalign-cohesion-database-documents/design.md#bounded-access-probes-and-intersection).

## Transaction controls

EXPLAIN of BEGIN/START, COMMIT or ROLLBACK reports CK00001. Text transaction control itself
executes in process and through the Documents client; CD07002 requires negotiated transaction-status.
See [transactions](transactions.md).

## Sources

- **Description and no execution** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentExplainTests.cs`.
- **Ordering eligibility** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentOrderedAccessTests.cs`.
- **JSON rows** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/tests/DocumentExplainWireTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Describe.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentFrameStageTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/tests/DocumentMergeWireTests.cs`.
