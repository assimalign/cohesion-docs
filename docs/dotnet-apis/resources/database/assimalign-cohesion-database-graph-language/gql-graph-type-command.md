# GqlGraphTypeCommand

Represents a change to the declarations or mode of the current graph type.

Namespace: `Assimalign.Cohesion.Database.Graph.Language`.

## Signature

```csharp
public sealed record GqlGraphTypeCommand
{
    public GqlGraphTypeOperation Operation { get; init; }
    public bool? IsClosed { get; init; }
    public IReadOnlyList<GqlGraphNodeType> Nodes { get; init; } = [];
    public IReadOnlyList<GqlGraphEdgeType> Edges { get; init; } = [];
    public override string ToString();
}
```

## Behavior and exceptions

For SET, ADD, ALTER and DROP, `Nodes` and `Edges` carry declarations or identifying names
for DROP. `IsClosed` records a suffix after the body. True requests CLOSED, false requests
OPEN and null preserves the mode (initially open). The engine publishes the declarations and
the requested mode atomically. A mode before the declaration body is refused with `CK00001`.

Standalone `ALTER CURRENT GRAPH TYPE CLOSED` and `ALTER CURRENT GRAPH TYPE OPEN` set
`Operation` to `Close` and `Open` respectively. Both use empty element lists and a null
`IsClosed`. `ToString()` preserves the mode suffix, quotes identifiers and orders declarations,
implied labels and properties ordinally. The parser attaches the record to
`GqlSchemaCommand.GraphType`. Malformed programmatic schema commands give `CG05001`.

See [current graph-type syntax](../../../../database/graph/language/statements/index.md#current-graph-type)
for command semantics, aliases, supported scalar types and refusals.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Graph.Language;

var statement = (GqlQueryStatement)new GqlQueryParser().Parse(
    "ALTER CURRENT GRAPH TYPE SET {(:Person =>)} CLOSED");
var command = statement.GqlExpression.SchemaCommand!.GraphType!;
Console.WriteLine(command.Operation); // Set
Console.WriteLine(command.IsClosed); // True
```

## Related reference

[Assembly](index.md) · [GqlSchemaCommand](gql-schema-command.md) · [GraphTypeMode](../assimalign-cohesion-database-graph/graph-type-mode.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlGraphTypeCommand.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/tests/GqlGraphTypeParserTests.cs`.
