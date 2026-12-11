# Assimalign.Cohesion.Database.Documents.Language

This package parses the Documents engine's executable OQL surface into typed statement and expression trees.

> **Status:** Partial. RANGE and GROUPS accept literal offsets. Computed offsets are unsupported.

## Reference pages

- **[OqlSourceBindingExpression](oql-source-binding-expression.md)** — Closed ordered source-binding family.
- **[OqlJoinExpression](oql-join-expression.md)** — Scalar key JOIN/NEST and preservation flags.

- **[OqlQueryParser](oql-query-parser.md)** — Parser options, statement trees and diagnostics.
- **[OqlLanguageProfile](oql-language-profile.md)** — Executable clauses and functions.
- **[OqlClauses](oql-clauses.md)** — Transaction grammar and session-control metadata.
- **[OqlTransactionIsolation](oql-transaction-isolation.md)** — Transaction grammar and session-control metadata.

- **[OqlTransactionCommand](oql-transaction-command.md)** — Transaction grammar and session-control metadata.
- **[OqlTransactionExpression](oql-transaction-expression.md)** — Transaction grammar and session-control metadata.

- **[Design](design.md)** — Dependency boundaries and implementation decisions.
- **[Examples](examples/index.md)** — Source-backed usage and expected behavior.
- **[OqlFunctions](oql-functions.md)** — Immutable executable vocabulary and case-insensitive lookup.
- **[OqlFunction](oql-function.md)** — Arity, JSON kinds and static result metadata.
- **[OqlCallExpression](oql-call-expression.md)** — Scalar and aggregate call arguments.
- **[OqlAggregateQuantifier](oql-aggregate-quantifier.md)** — Omitted, ALL or DISTINCT aggregate input semantics.
- **[OqlCreateCollectionExpression](oql-create-collection-expression.md)** — AST members and execution contract.
- **[OqlDropCollectionExpression](oql-drop-collection-expression.md)** — AST members and execution contract.
- **[OqlUpsertExpression](oql-upsert-expression.md)** — Whole-document replacement from VALUES or SELECT.
- **[OqlInsertExpression](oql-insert-expression.md)** — AST members and execution contract.
- **[OqlReturningExpression](oql-returning-expression.md)** — Ordered affected-image projections and RAW/VALUE.
- **[OqlUpdateExpression](oql-update-expression.md)** — Partial updates, removals and filtering.
- **[OqlUpdateAssignment](oql-update-assignment.md)** — SET path and pre-update value.
- **[OqlDeleteExpression](oql-delete-expression.md)** — Target, alias and optional predicate.
- **[OqlMergeExpression](oql-merge-expression.md)** — Snapshot-based key lookup and conditional mutations.
- **[OqlMergeSource](oql-merge-source.md)** — Collection, query or expression source.
- **[OqlMergeUpdateAction](oql-merge-update-action.md)** — SET/UNSET snapshots and optional filter.
- **[OqlMergeDeleteAction](oql-merge-delete-action.md)** — Optional matched DELETE predicate.
- **[OqlMergeInsertAction](oql-merge-insert-action.md)** — Key/value expressions and optional filter.
- **[OqlWindowExpression](oql-window-expression.md)** — OVER call and name/specification.
- **[OqlWindowSpecification](oql-window-specification.md)** — Partition/order keys and copied reference.
- **[OqlWindowDefinition](oql-window-definition.md)** — Query-local declaration.
- **[OqlWindowFunctionKind](oql-window-function-kind.md)** — Ranking, navigation, frame value and ratio functions.
- **[OqlWindowFrame](oql-window-frame.md)** — Inclusive bounds and short or BETWEEN form.
- **[OqlWindowFrameUnit](oql-window-frame-unit.md)** — Physical rows, ordering-key distances or peer groups.
- **[OqlWindowExclusion](oql-window-exclusion.md)** — Members to remove after applying the frame bounds.
- **[OqlWindowBound](oql-window-bound.md)** — One inclusive bound and optional offset.
- **[OqlWindowBoundKind](oql-window-bound-kind.md)** — Ordered boundary categories.
- **[OqlWindowFrom](oql-window-from.md)** — NTH_VALUE direction.
- **[OqlWindowNulls](oql-window-nulls.md)** — Explicit null treatment.
- **[OqlMetaExpression](oql-meta-expression.md)** — AST members and execution contract.
- **[OqlObjectExpression](oql-object-expression.md)** — AST members and execution contract.
- **[OqlArrayExpression](oql-array-expression.md)** — Ordered constructor and MISSING elements.
- **[OqlComprehensionExpression](oql-comprehension-expression.md)** — Scoped ARRAY/FIRST mapping and optional WHEN.
- **[OqlCreateIndexExpression](oql-create-index-expression.md)** — Ordered scalar/array keys, scalar-only UNIQUE and conditional creation.
- **[OqlDropIndexExpression](oql-drop-index-expression.md)** — Conditional removal.
- **[OqlSubqueryExpression](oql-subquery-expression.md)** — Array-valued nested SELECT and RAW/VALUE.
- **[OqlQueryExpression](oql-query-expression.md)** — Closed query family with scoped ordering and paging.
- **[OqlSetOperationExpression](oql-set-operation-expression.md)** — Compound operands, operator and ALL flag.
- **[OqlSelectExpression](oql-select-expression.md)** — DISTINCT, VALUE/RAW and LIMIT/OFFSET operands.
- **[OqlNullPlacement](oql-null-placement.md)** — Written/default MISSING and NULL placement.
- **[OqlInExpression](oql-in-expression.md)** — AST members and execution contract.
- **[OqlBetweenExpression](oql-between-expression.md)** — AST members and execution contract.
- **[OqlLikeExpression](oql-like-expression.md)** — AST members and execution contract.
- **[OqlCaseExpression](oql-case-expression.md)** — AST members and execution contract.
- **[OqlMissingExpression](oql-missing-expression.md)** — AST members and execution contract.
- **[OqlLiteralExpression](oql-literal-expression.md)** — AST members and execution contract.
- **[OqlExplainExpression](oql-explain-expression.md)** — Data statement/MERGE plan wrapper.
- **[OqlUnnestExpression](oql-unnest-expression.md)** — Ordered INNER/LEFT array binding.
- **[OqlQuantifiedExpression](oql-quantified-expression.md)** — Scoped ANY/SOME/EVERY predicate.

This package parses the Documents engine's executable OQL surface into typed statement and
expression trees. It provides `OqlLanguageProfile`, stable `OqlClauses` names, `OqlQueryParser`,
`OqlQueryStatement`, `OqlSelectExpression`, `OqlCreateIndexExpression`, `OqlDropIndexExpression`
, and expression nodes for projection, filtering, grouping, aggregates, ordering, nested properties,
and array access.

See the [source-backed usage examples](examples/index.md).

The package references only the shared `Assimalign.Cohesion.Database.Language` package. The
Documents engine supplies catalog binding, planning, and execution. Queries and index DDL address
one collection in the session's database. `CREATE INDEX` and `DROP INDEX` use the same
parse-plan-execute path as `SELECT`; INSERT, UPSERT, UPDATE, DELETE, MERGE, collection DDL and EXPLAIN also execute. UPSERT replaces whole documents.
OQL follows the SQL++ MISSING contract. DEFINE/ELEMENT/FLATTEN are ordinary field names;
their old statement/call positions report CK00001. Expression subqueries and EXISTS
execute. [Derived and expression sources](../../../../database/document/language/clauses/from.md)
also execute through OqlSelectExpression.Source; correlation and DML subqueries execute with statement-start reads and shared work/memory limits.

See [DESIGN.md](design.md) for the supported-clause matrix, statement/expression grammar,
diagnostics, scope restrictions, and extension rules. Co-located Shouldly tests provide the parser
and lexer conformance corpora.

## Project references

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.Database.Language` | `CohesionProjectReference` |

[Parent: Database](../index.md)

## Sources

- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/docs/OVERVIEW.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/Assimalign.Cohesion.Database.Documents.Language.csproj`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlLanguageProfile.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlWindowParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeExecutionTests.cs`.
