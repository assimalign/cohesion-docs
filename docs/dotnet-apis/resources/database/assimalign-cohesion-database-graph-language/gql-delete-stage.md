# GqlDeleteStage

Deletes bound entities and removes their variables from scope.

Namespace: `Assimalign.Cohesion.Database.Graph.Language`.

## Signature

```csharp
public sealed record GqlDeleteStage(IReadOnlyList<string> Variables, bool Detach = false, Location? Location = null) : GqlStage(Location);
```

## Behavior and exceptions

`Detach` also removes incident relationships. Repeating a deletion adds zero to the affected
count. A writing CALL may still carry a deleted entity through an outer row or import. Identity
comparison, a null test and another deletion are valid. Inspecting its properties or labels,
using it as an anchor, updating it or returning it anywhere in a result raises `CG03003`.
Malformed or unbound deletion operands raise `CG05001`. An immediate RETURN after a top-level
DELETE raises `CK00001`. A CALL body can return independent values after deletion. Writes remain
atomic with the rest of the statement. See [DELETE](../../../../database/graph/language/statements/delete.md).

The record constructor stores its operands; semantic validation belongs to the planner. Location
is the optional source span inherited from [GqlStage](gql-stage.md). Text parsing returns diagnostics;
session execution rejects parser errors with DatabaseParseException. Stage diagnostic codes have
no assigned SQLSTATE. See [composition diagnostics](../../../../database/graph/language/diagnostics.md).

## Example

```csharp
using System;
using Assimalign.Cohesion.Database.Graph.Language;

var query = ((GqlQueryStatement)new GqlQueryParser().Parse(
    "MATCH (a) DELETE a MATCH (b) RETURN b")).GqlExpression;
Console.WriteLine(query.Stages[1] is GqlDeleteStage); // True
```

The parser retains Match, Delete, Match, Return stages; execution applies deletion before the later match.

## Related reference

[GqlStage](gql-stage.md) · [GqlQueryExpression](gql-query-expression.md) · [Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlCallDeletedEntityTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlQueryParser.Match.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlStage.Delete.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/tests/GqlLinearCompositionParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlLinearCompositionTests.cs`.
