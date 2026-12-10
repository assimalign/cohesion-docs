# MERGE

Matches source rows to document keys and conditionally updates, deletes or inserts documents.

## Syntax

```syntaxsql
MERGE INTO target [ [ AS ] t ] USING source [ AS s ]
  ON [ PRIMARY ] KEY key_expression
  [ WHEN MATCHED THEN UPDATE { SET assignments [ UNSET paths ] | UNSET paths } [ WHERE predicate ] ]
  [ WHEN MATCHED THEN DELETE [ WHERE predicate ] ]
  [ WHEN NOT MATCHED THEN INSERT value_expression [ WHERE predicate ] ]
  [ RETURNING projection ]

MERGE INTO target [ [ AS ] t ] USING source [ AS s ]
  ON META(t).id = key_expression
  [ WHEN MATCHED THEN UPDATE { SET assignments [ UNSET paths ] | UNSET paths } [ WHERE predicate ] ]
  [ WHEN MATCHED THEN DELETE [ WHERE predicate ] ]
  [ WHEN NOT MATCHED THEN INSERT (KEY key_expression, VALUE value_expression) [ WHERE predicate ] ]
  [ RETURNING projection ]
```

At least one action is required, each at most once in UPDATE, DELETE, INSERT order. Missing,
repeated/out-of-order actions use CD00002; invalid direct AST source/form/action uses CD01039.
Sources can be collections, aliased parenthesized queries (including compounds), or expressions.
A query needs an alias (CD00015 in text). Generic expression aliases require AS; a path can
infer its final named member. Collections infer their name, or the final system-source segment.
Aliases are ordinal and distinct (CD00010 in text, CD01023 in a direct AST).

ON KEY sees only the source. ANSI ON sees both bindings but accepts only the written
META(target).id = expression shape, with a key computable before lookup. UPDATE values/filter
and DELETE filter see both; INSERT key/value/filter see the source and MISSING target, including
MISSING target metadata. RETURNING retains target-image scope. UPDATE destinations use the
ordinary target-relative SET/UNSET rules (CD02016/CD01017). Unavailable ON KEY target references,
unnamed AST roots and invalid META receivers use CD01040. System targets use CD04004.

The following conservatively retain CK00001: reversed ANSI equality/general ON predicates;
target-dependent keys, including a subquery capturing target; source references in RETURNING;
omitted ANSI INSERT KEY/VALUE semantics; unqualified value paths outside nested SELECT/RETURNING;
META without an explicit visible binding outside RETURNING; LIMIT, OFFSET, OPTIONS, USE INDEX,
USE KEYS, join hints and source joins. Lookup INSERT inherits ON KEY. A nested MERGE in an
expression also remains CK00001. Bare aliases cannot be keys, options, limit, offset, use or
JOIN/NEST/UNNEST starters (including LEFT/INNER); use AS and a quoted name.

## Match and action selection

Each source row matches against the statement snapshot. A string key uses ordinal comparison.
A missing document or a NULL, MISSING or non-string lookup key follows the unmatched branch.
A staged insert stays invisible to later lookups, including when source and target are the same
collection. A filtered action claims no key and contributes zero to the affected count.

| Target at lookup | Selected action | Outcome |
| --- | --- | --- |
| Present | UPDATE only | Apply SET/UNSET to the original document. |
| Present | DELETE only | Delete the original document. |
| Present | UPDATE and DELETE | Fail with CD01046. |
| Absent | INSERT | Evaluate the action WHERE first, then the explicit key if supplied, then the value. |
| Either | None | Skip the row. |

Selecting matched actions twice for one target, even from different source rows, fails with
CD01046. Repeating an insert destination fails with CD05023. An insert requires a nonblank
string key (CD02008). An explicit ANSI insert key already present at statement start raises
CD03012, including when another row selected that document for deletion. A concurrent write to
a staged destination after the statement snapshot raises CD04102.

## Results and limits

The affected count is the total number of selected updates, deletes and inserts. With
[RETURNING](../clauses/returning.md), rows follow selected source order. Updated and inserted
documents expose the post-image and new version. Deleted documents expose the pre-image and
original version. Nested reads in RETURNING still see the statement snapshot.

MERGE stages the decisions and preflights RETURNING before applying writes. Active rows, cached key
lookups, pending actions and projections share the statement memory budget (CD05018). Target
lookups, including cache hits, spend statement work (CD05020). A statement failure or cancellation
rolls back document and index changes. Failure inside an explicit transaction aborts the transaction.

## Example

Given a target collection containing `a` with `n = 1` and `b` with `n = 2`, this statement
updates `a`, deletes `b` and inserts `c`.

```sql
MERGE INTO items t
USING [{k:'a',n:3},{k:'b',n:4},{k:'c',n:5}] AS s ON KEY s.k
WHEN MATCHED THEN UPDATE SET t.n = s.n WHERE s.k = 'a'
WHEN MATCHED THEN DELETE WHERE s.k = 'b'
WHEN NOT MATCHED THEN INSERT {n:s.n}
RETURNING META(t).id AS id, t.n AS n;
```

The affected count is 3. The returned values of `n` are 3, 2 and 5 in source order.

## See also

[EXPLAIN](explain.md) · [UPDATE](update.md) · [RETURNING](../clauses/returning.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlQueryParser.Merge.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlMergeParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Merge.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Merge.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeExecutionTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeBudgetTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeAtomicityTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Client/tests/DocumentMergeWireTests.cs`.
