# GraphType

Holds the immutable node and edge declarations for one database.

Namespace: `Assimalign.Cohesion.Database.Graph`.

## Signature

```csharp
public sealed class GraphType
{
    public IReadOnlyList<GraphNodeType> NodeTypes { get; }
    public IReadOnlyList<GraphEdgeType> EdgeTypes { get; }
    public static GraphType Create(IEnumerable<GraphNodeType>? nodeTypes = null,
        IEnumerable<GraphEdgeType>? edgeTypes = null);
}
```

## Behavior and exceptions

Create copies collections into read-only, ordinally ordered declarations: nodes by identifying
label and edges by relationship type. Null collections mean none; an empty type is valid.
Null elements or repeated identifying names within a kind throw ArgumentException. All names
compare ordinally and case-sensitively. Construction does not publish a type or validate data.

[GraphSchema](graph-schema.md#graph-type-operations) resolves edge references against the complete
resulting type, allowing ADD/ALTER fragments. An implied label cannot identify any node type
(CG03011). Membership derives from identifying labels. [GraphTypeMode](graph-type-mode.md)
determines whether writes can use additional labels, relationship types or properties.
Read or change the mode through `GraphSchema`. Node and edge rules execute. Endpoint membership
uses identifying labels (CG03013).
Property violations use CG03003. Label additions do no edge work; label removals check affected
incident declared edges. Without a current graph type, writes add no edge-validation work.

## Example

Following GraphTypeTests:

```csharp
using System;

using Assimalign.Cohesion.Database.Graph;
using Assimalign.Cohesion.Database.Types;

var type = GraphType.Create([
    GraphNodeType.Create("Person", ["Entity"],
        [GraphPropertyType.Create("name", DatabaseType.String, required: true)]),
    GraphNodeType.Create("Place")],
    [GraphEdgeType.Create("VISITS", "Person", "Place")]);
Console.WriteLine(type.NodeTypes.Count); // 2
```

## Related reference

[Assembly](index.md) · [GraphSchema](graph-schema.md) · [GraphNodeType](graph-node-type.md) · [GraphEdgeType](graph-edge-type.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/GraphType.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphTypeTests.cs`.
