# SqlDerivedTableReference

An aliased query body used as a relation in FROM, JOIN or a comma-separated item.

Namespace: `Assimalign.Cohesion.Database.Sql.Language`.

## Signature

```csharp
public sealed class SqlDerivedTableReference : SqlRelationReference
{
    public bool IsLateral { get; }
    public SqlQueryBodyExpression Query { get; }
    public IReadOnlyList<string> Columns { get; }
}
// Alias is inherited from SqlRelationReference.
```

## Behavior and exceptions

The parser requires an alias. `Columns` is empty when the body supplies the output names.
An explicit list renames them in order. Planning requires a full-width list and nonblank
output names (`CS05013`), even for an empty body. Duplicate names remain ambiguous on reference
(`CS01015`). The alias hides underlying qualifiers. Derived outputs preserve expression types,
modifiers, nullability, domains and collation provenance.

An ordinary derived table has `IsLateral == false`. The parser sets it to true for
`LATERAL (query)` and for an aliased join group containing a lateral member. A lateral body
resolves names in its own tables, then earlier visible inputs at the same
`FROM` level, then enclosing queries. A body that reads an earlier input runs once per supplying
row under the same statement snapshot. An independent body materializes once per statement,
even with `LATERAL`.

The accessors do not throw validation exceptions. Missing aliases or malformed lists are `CS00003`
parser diagnostics. Query nesting shares the 32-level limit (`CK00001`). A derived body that
needs a sibling without `LATERAL` gets `CS01073`. A lateral body on the right of a `RIGHT` or
`FULL` join that reads the left side gets `CS01072`. Unknown names, hidden qualifiers and
references to later inputs get `CS01015`. Ordering over derived outputs and inside the body
supports per-key `NULLS FIRST` and `NULLS LAST`. Using a table name or function call as the
operand of `LATERAL` produces `CS00013` at the keyword.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Sql.Language;

var statement = (SqlQueryStatement)new SqlQueryParser().Parse(
    "SELECT d.a FROM t CROSS JOIN LATERAL (SELECT t.id) AS d (a);");
var select = (SqlSelectExpression)statement.SqlExpression;
var derived = (SqlDerivedTableReference)select.From[0].Joins[0].Table;
Console.WriteLine(derived.Alias);      // d
Console.WriteLine(derived.Columns[0]); // a
Console.WriteLine(derived.IsLateral);  // True
```

For `t` containing IDs 1, 2 and 3, execution returns those IDs with output name `a`, in unspecified order.

Query also accepts [set bodies](sql-set-operation-expression.md), such as
`SELECT d.id FROM (SELECT id FROM a UNION SELECT id FROM b) d;`. Their synthesized output metadata
retains common types, modifiers and collation rather than borrowing physical source ordinals.

## Related reference

[Assembly](index.md) · [SqlRelationReference](sql-relation-reference.md) · [SqlSelectExpression](sql-select-expression.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Language/src/SqlDerivedTableReference.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Language/tests/SqlDerivedTableParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlDerivedTableExecutionTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlLateralScopeTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/SqlLateralExecutionTests.cs`.
