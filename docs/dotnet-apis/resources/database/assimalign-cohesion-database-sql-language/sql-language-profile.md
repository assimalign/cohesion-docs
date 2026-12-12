# SqlLanguageProfile

Declares executable SQL functions/clauses separately from recognized unsupported vocabulary.

Namespace: `Assimalign.Cohesion.Database.Sql.Language`.

## Signature

```csharp
public static class SqlLanguageProfile
{
    public static QueryLanguageProfile Instance { get; }
    public static IReadOnlyList<string> RecognizedUnsupportedVocabulary { get; }
    public static bool SupportsJoin(SqlJoinType joinType);
}
```

## Behavior and exceptions

Instance lists the 42 executable T1 scalar names, 16 aggregate names and CAST. Aggregates include
BOOL_AND/BOOL_OR/EVERY, STDDEV/STDDEV_SAMP/STDDEV_POP, VARIANCE/VAR_SAMP/VAR_POP and
STRING_AGG/LISTAGG. COALESCE, NULLIF,
CASE, CAST and EXTRACT remain evaluator forms; CASE is a clause rather than a function-table name. The separate read-only vocabulary lists recognized unsupported spellings for parser
diagnostics and identifier quoting. Unsupported calls report CK00001 before planning; an unknown
function outside that vocabulary reports CS01016 during planning. Recognition is not an execution
promise. SupportsJoin returns true for Inner, LeftOuter, RightOuter, FullOuter and Cross.
Non-NATURAL INNER/LEFT/RIGHT/FULL require ON or USING; CROSS accepts neither.
`SqlClauses.Natural` enables joins that derive their USING names. Qualified SELECT stars execute.
The profile includes `LATERAL` as a keyword and a supported clause. A lateral derived query
can read earlier FROM items in comma, INNER, LEFT and CROSS joins. Direct LATERAL sources in
UPDATE FROM, DELETE USING and MERGE USING receive `CK00001`. See the
[derived table reference](sql-derived-table-reference.md). FULL execution additionally
requires a safe mandatory hash equality and proven non-throwing ON evaluation (CS05070).
These accessors introduce no validation exceptions. Savepoint, ReleaseSavepoint and
RollbackToSavepoint add three named clauses; [SqlTransactionExpression](sql-transaction-expression.md)
retains their normalized names. JSON arrows and IS JSON are expression forms and add no clause.

ROW_NUMBER, RANK, DENSE_RANK, PERCENT_RANK, CUME_DIST, NTILE, LAG and LEAD are enabled
with OVER. SqlClauses.Over, Partition and Window are admitted for
[window specifications](../../../../database/sql/language/clauses/window.md), ROWS, RANGE offsets,
GROUPS, EXCLUDE, aggregate windows and IGNORE/RESPECT NULLS. FROM FIRST/LAST and
aggregate-window DISTINCT retain CK00001.

## Example

```csharp
using System;
using System.Linq;

using Assimalign.Cohesion.Database.Sql.Language;
using Assimalign.Cohesion.Database.Types;

Console.WriteLine(SqlLanguageProfile.Instance.Supports("LATERAL")); // True
Console.WriteLine(SqlLanguageProfile.SupportsJoin(SqlJoinType.Inner)); // True
Console.WriteLine(SqlLanguageProfile.SupportsJoin(SqlJoinType.LeftOuter)); // True
Console.WriteLine(SqlLanguageProfile.SupportsJoin(SqlJoinType.RightOuter)); // True
Console.WriteLine(SqlLanguageProfile.SupportsJoin(SqlJoinType.Cross)); // True
Console.WriteLine(SqlLanguageProfile.SupportsJoin(SqlJoinType.FullOuter)); // True
var statement = new SqlQueryParser().Parse("SELECT SQRT(id) FROM t;");
Console.WriteLine(statement.Diagnostics.Count(d => d.Severity == DiagnosticSeverity.Error)); // 0
Console.WriteLine(SqlLanguageProfile.Instance.Functions.Contains("DATE_TRUNC")); // True
```

TRIM/SUBSTRING/POSITION have standard grammar normalized onto calls. Bare CURRENT_*/LOCAL* forms
read clock values without parentheses. New T1 builtin names are reserved at all arities. Identifier
quoting includes those names and BOTH/LEADING/TRAILING (format 18), then PERCENT/TIES (format 19).
Current storage format is 39, with no upgrade path from an earlier format. The executable
profile contains 115 entries in `Instance.Keywords` and 93 in `Instance.Clauses`.
The SQL engine conformance suite measures all 93 supported clauses, including LATERAL,
aggregate FILTER, CREATE TABLE AS, MERGE and RECURSIVE. Of the 94 declared clause names,
`SqlClauses.All` is the unsupported one.
merge_action() is contextual
to its RETURNING clause and is not a standalone executable function-table entry.
SqlClauses.OnConflict is the `ON CONFLICT` capability name, enabled for VALUES, DEFAULT VALUES
and query-source inserts. SqlClauses.QuantifiedComparison is `QUANTIFIED COMPARISON`, enabling scalar ANY/SOME/ALL subqueries.
Distinct predicates, Boolean tests and LIKE ESCAPE add no named clause.
SqlClauses.Filter is the `FILTER` capability name, enabled for native and application aggregate
calls. See [FILTER](../../../../database/sql/language/clauses/filter.md) and
[aggregate types and NULL behavior](../../../../database/sql/language/functions/aggregate-functions.md#boolean-and-statistical-aggregates).
See [scalar contracts](../../../../database/sql/language/functions/builtin-functions.md).

SqlClauses.GroupingSets, Rollup and Cube enable expanded grouping. CreateSequence, AlterSequence,
DropSequence, NextValue and DiscardAll enable the sequence/session surface. nextval, currval,
setval and lastval are volatile BIGINT calls. GROUPING/GROUPING_ID are special forms.
See [sequences](../../../../database/sql/language/functions/sequences.md) and
[grouping masks](../../../../database/sql/language/functions/grouping.md).

SqlClauses.AlterIdentity, Serial, Overriding and OwnedBy enable identity integration.
SERIAL means BY DEFAULT identity; ALTER COLUMN identity, INSERT/MERGE overrides and OWNED BY
execute. See [identity rules](../../../../database/sql/language/clauses/identity.md).

## Related reference

[Assembly](index.md) · [SQL functions](../../../../database/sql/language/functions/builtin-functions.md) · [Diagnostics](../../../../database/sql/language/diagnostics.md)

SQL enables `SqlClauses.OnUpdate = "ON UPDATE"` for persisted
foreign-key declarations and execution. CASCADE/SET NULL/SET DEFAULT execute on key changes;
RESTRICT is immediate and NO ACTION checks statement-final rows.

The frame clause constants are:

```csharp
public const string WindowRows = "ROWS window frame";
public const string WindowRange = "RANGE window frame";
public const string WindowGroups = "GROUPS window frame";
public const string WindowExclude = "EXCLUDE window frame";
public const string WindowNullTreatment = "window NULL treatment";
```

They are members of SqlClauses. Reading them throws no exceptions;
`SqlLanguageProfile.Instance.Supports(SqlClauses.WindowRows)` returns true, as does WindowRange.

SQL enables [SqlClauses.JsonValue, JsonQuery and JsonExists](sql-clauses.md) for the
[SQL/JSON path functions](../../../../database/sql/language/functions/json-path.md).

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Language/src/SqlLanguageProfile.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Language/src/SqlClauses.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlLanguageConformanceTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlDiagnosticTests.cs`.
