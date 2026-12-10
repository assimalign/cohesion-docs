# OqlExplainExpression

Represents a request to describe an OQL data statement without executing it.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlExplainExpression : OqlExpression
{
    public OqlExpression Statement { get; }
}
```

## Behavior and exceptions

Parser-created wrapper around SELECT, INSERT, UPSERT, UPDATE, DELETE or MERGE. It has no public constructor. Statement retains the
wrapped AST; planning validates it and returns DatabasePlanDescription without data execution. DDL,
nested EXPLAIN and ANALYZE report CK00001. Parsing returns diagnostics; executing a malformed
request throws DatabaseParseException before planning.

MERGE describes source, key access, ordered actions/filters and RETURNING without document
reads, probes or callbacks. For window queries, WindowAggregate lists shared partition/order keys
and the effective frame of each frame-capable function. See [EXPLAIN](../../../../database/document/language/statements/explain.md).

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var statement = (OqlQueryStatement)new OqlQueryParser().Parse(
    "EXPLAIN SELECT name FROM items");
var explain = (OqlExplainExpression)statement.OqlExpression;
Console.WriteLine(explain.Statement is OqlSelectExpression); // True
```

## Related reference

[Assembly](index.md) · [OqlUpdateExpression](oql-update-expression.md) · [EXPLAIN](../../../../database/document/language/statements/explain.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlExplainExpression.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentExplainTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Describe.cs`.
