# GqlCallStage

Represents an inline GQL query that returns bindings or preserves each input row once.

Namespace: `Assimalign.Cohesion.Database.Graph.Language`.

## Signature

```csharp
public sealed record GqlCallStage(GqlQueryExpression Body,
    IReadOnlyList<string>? Imports = null, bool ImportAll = false,
    bool Optional = false, Location? Location = null) : GqlStage(Location);
```

## Members

| Member | Meaning |
| --- | --- |
| Body | Inner query |
| Imports | Imported variable names; null records an omitted scope, an empty list records () |
| ImportAll | Scope clause is (*) |
| Optional | A returning invocation with no results emits one NULL-extended row |
| Location | Source span |

## Behavior and exceptions

The positional record retains Body, Imports and flags; construction does not execute or validate
the query. Planning rejects a null body, or ImportAll together with a nonempty Imports list, with
CG05001. Imports use ordinal, case-sensitive binding names. Missing names use CG05001; duplicate
imports or rebinding use CG03003. An import can carry a previously deleted entity.

A returning body exports names from its final RETURN. Each name must be new in the outer scope
(CG01024). A unit body writes and exports no names. It preserves each input once, and OPTIONAL
reports CG01025. A writing body sees preceding invocations in input order. See
[CALL scope and execution](../../../../database/graph/language/clauses/next.md#inline-call-subqueries).

## Example

Following GqlCallParserTests and GqlCallSubqueryTests:

```csharp
using System;
using Assimalign.Cohesion.Database.Graph.Language;

var query = ((GqlQueryStatement)new GqlQueryParser().Parse(
    "LET x=1 CALL (x) { RETURN x+1 AS y } RETURN y")).GqlExpression;
var call = (GqlCallStage)query.Stages[1];
Console.WriteLine(call.Imports![0]); // x
Console.WriteLine(call.ImportAll);   // False
Console.WriteLine(call.Optional);    // False
```

Execution returns one row containing 2. Inspect parser diagnostics before execution.

## Related reference

[Assembly](index.md) · [GqlStage](gql-stage.md) · [GqlQueryExpression](gql-query-expression.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlWritingCallTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlStage.Call.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/tests/GqlCallParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Planning/GraphPlanner.Call.cs`.

