# GraphResultSet

Materialized graph scalar, list and map rows with negotiated statement diagnostics.

Namespace: `Assimalign.Cohesion.Database.Graph.Client`.

## Signature

```csharp
public sealed class GraphResultSet : IReadOnlyList<GraphRow>
{
    public IReadOnlyList<GraphColumn> Columns { get; }
    public IReadOnlyList<ProtocolDiagnostic> Diagnostics { get; }
    public long AffectedCount { get; }
    public int Count { get; }
    public GraphRow this[int index] { get; }
}
```

## Behavior and exceptions

Construction is internal. Rows own their values and retain runtime scalar types, including nested values. [GraphRow](graph-row.md)
exposes object?[] lists and read-only ordinal string maps. Composite cells require negotiated
graph.composite-values; the composite-column flag is removed from public column types. Diagnostics holds
the negotiated Warning/Error list at completed result return and is never null. It is empty when
nothing was reported, on a baseline 2.0 exchange
or without diagnostics. Unknown-name warnings do not turn success into failure. An invalid row index
throws ArgumentOutOfRangeException. Statement failures throw GraphClientException instead of
returning this successful result.

RETURN columns use explicit aliases or normalized source text. The engine rejects duplicate final
names with CG01015 before output, including collisions between aliases and implicit names. Scalar
standalone/computed RETURN and DISTINCT use this same container; retained values keep their runtime
types. This adds no result frame or public member.

`Count` counts returned rows. `AffectedCount` is −1 for a read-only statement. For a write it
includes creations, deletions and distinct surviving updates to pre-existing entities. In a
writing CALL, updates are counted separately for each invocation. An entity created and then
updated within the same invocation counts once. For example, merging keys
`2, 1, 2` into an empty graph and incrementing a property on the repeated key reports an
affected count of three across the invocations. Two nodes exist. A no-op update contributes zero.
A terminal unit CALL can report a positive affected count with no result rows or columns.
ResultComplete carries AffectedCount without a framing change.

## Example

```csharp
using System;
using System.Linq;

var result = await connection.QueryAsync("MATCH (n:Absent) RETURN n.name");
Console.WriteLine(result.Count); // 0 when the label is absent
Console.WriteLine(result.Diagnostics.Any(d => d.Code == "CG01010")); // True with diagnostics negotiated
```

If `name` is also unknown database-wide, that read additionally carries CG01023. Property
warnings use ProtocolDiagnosticSeverity.Warning, once per ordinal name, and preserve the normal
result. Their first occurrence is located when the AST has a span. See
[unknown-property rules](../../../../database/graph/language/expressions/property-access.md#unknown-property-warnings).

On a fresh database connection with diagnostics negotiated, following GraphWireDiagnosticTests:

```csharp
using System;
using System.Linq;

await connection.ExecuteAsync("INSERT (:Keep {name:'k'})");
var missing = await connection.QueryAsync("MATCH (n:Keep) RETURN n.never_seen");
Console.WriteLine(missing.Count);                     // 1
Console.WriteLine(missing[0][0] is null);              // True
Console.WriteLine(missing.Diagnostics.Single().Code); // CG01023
```

```csharp
using System;
using System.Collections.Generic;

await connection.ExecuteAsync("INSERT (:P {x:1}), (:P {x:1})");
var updated = await connection.QueryAsync("MATCH (a:P) SET a.x=$value RETURN a.x",
    new Dictionary<string, object?> { ["value"] = 3 });
Console.WriteLine(updated.Count);         // 2
Console.WriteLine(updated.AffectedCount); // 2
```

This follows GraphUpdateWireTests; update failures retain the ready connection.

## Related reference

[Connection](graph-connection.md) · [Path completion](graph-path-result.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/src/GraphResultSet.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/tests/GraphWireDiagnosticTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Client/tests/GraphCallSubqueryWireTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Execution/GraphCallEffects.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/Internal/Execution/GraphPlanExecutor.Call.cs`.
