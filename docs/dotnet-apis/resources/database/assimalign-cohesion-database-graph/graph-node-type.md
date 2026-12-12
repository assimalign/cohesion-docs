# GraphNodeType

An immutable node declaration selected by its identifying label.

Namespace: `Assimalign.Cohesion.Database.Graph`.

## Signature

```csharp
public sealed class GraphNodeType
{
    public string IdentifyingLabel { get; }
    public IReadOnlyList<string> ImpliedLabels { get; }
    public IReadOnlyList<GraphPropertyType> Properties { get; }
    public static GraphNodeType Create(string identifyingLabel,
        IEnumerable<string>? impliedLabels = null, IEnumerable<GraphPropertyType>? properties = null);
}
```

## Behavior and exceptions

Create copies declarations in ordinal order. Null lists mean none. Blank names, repeated implied
labels, implying this type's own identifying label, or null/repeated properties throw ArgumentException.
Names compare ordinally and case-sensitively. Schema publication also refuses an implied label
that identifies another node type (CG03011).

A member node must already carry every implied label and satisfy declared scalar types and
NOT NULL rules; labels are never synthesized. Multiple matching node types all apply. Open mode permits
additional labels and properties. In [closed mode](graph-type-mode.md), each node must match at
least one type, and the matching declarations must cover all its labels and properties (`CG03014`).
Missing implied labels use CG03012 and property violations use CG03003. Removing an identifying
label removes that membership. Deleting a node is allowed.
See [publication and existing-data validation](graph-schema.md#graph-type-operations).

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Graph;
using Assimalign.Cohesion.Database.Types;

var node = GraphNodeType.Create("Person", ["Entity"],
    [GraphPropertyType.Create("name", DatabaseType.String, required: true)]);
Console.WriteLine(node.ImpliedLabels[0]); // Entity
```

## Related reference

[Assembly](index.md) · [GraphType](graph-type.md) · [GraphPropertyType](graph-property-type.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/GraphNodeType.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphTypeTests.cs`.
