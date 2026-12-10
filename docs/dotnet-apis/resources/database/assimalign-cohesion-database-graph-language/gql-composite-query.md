# GqlCompositeQuery

A binary read-only set/multiset operation or whole-result fallback with isolated operands.

Namespace: `Assimalign.Cohesion.Database.Graph.Language`.

## Signature

```csharp
public sealed record GqlCompositeQuery(
    GqlQueryExpression Left, GqlCompositeOperator Operator, GqlQueryExpression Right)
{
    public override string ToString();
}
```

## Behavior and exceptions

The positional record retains Left, Operator and Right without constructor validation.
[GqlQueryExpression.Composite](gql-query-expression.md) retains a standalone binary tree;
[GqlCompositeStage](gql-composite-stage.md) embeds it within a NEXT pipeline. ToString renders
explicit grouping, preserving the operator tree and NEXT precedence; UNION DISTINCT normalizes
to UNION; EXCEPT/INTERSECT DISTINCT normalize to their bare operator. All four operators have
equal precedence and associate left, while parentheses retain explicit grouping.

A writing CALL in a composite operand, or a composite with a write inside CALL, raises
`CG05033` during planning. Other modifying operands raise `CG05029`. Planning also rejects
mismatched column names, order or count (`CG01020`), incompatible shapes (`CG02017`) and mixed
UNION/UNION ALL modes (`CG00016`). Execution also checks
unknown runtime shapes before publishing results. UNION distinct-state exhaustion is CG05030;
EXCEPT/INTERSECT retained-state exhaustion is CG05032. OTHERWISE skips right execution when
the entire left result is nonempty, but still validates both branches statically.
These engine failures carry DatabaseException.Diagnostics and no assigned SQLSTATE. See
[Composite queries](../../../../database/graph/language/clauses/union.md) for snapshot, metadata and budget rules.

## Example

Adapted from GqlCompositeQueryParserTests:

```csharp
using System;
using Assimalign.Cohesion.Database.Graph.Language;

var statement = (GqlQueryStatement)new GqlQueryParser().Parse(
    "RETURN 1 AS x UNION RETURN 2 AS x UNION RETURN 3 AS x");
var root = statement.GqlExpression.Composite!;
Console.WriteLine(root.Operator);                   // Union
Console.WriteLine(root.Left.Composite is not null); // True
Console.WriteLine(root.Right.Composite is null);    // True
```

Inspect statement.Diagnostics before execution. This query returns rows 1, 2 and 3.

## Related reference

[Assembly](index.md) · [GqlCompositeOperator](gql-composite-operator.md) · [GqlQueryExpression](gql-query-expression.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlCompositeQuery.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/tests/GqlCompositeQueryParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Planning/GraphPlanner.Composite.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/tests/GraphCallSubqueryWireTests.cs`.
