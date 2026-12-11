# GraphTypeMode

Determines which elements the current graph type admits on writes.

Namespace: `Assimalign.Cohesion.Database.Graph`.

## Signature

```csharp
public enum GraphTypeMode : byte
{
    Open = 0,
    Closed = 1
}
```

## Behavior and exceptions

| Value | Write rules |
| --- | --- |
| `Open` | Enforce declared node and edge rules. Permit additional labels, relationship types and properties. |
| `Closed` | Every node must have a declared identifying label. Every relationship must have a declared edge type. |

In closed mode a node must satisfy all of its matching declarations. Together those declarations
must cover every label and property on the node. Each relationship may carry only properties
declared for its edge type and its source and target must match the declared endpoint types.
Data writes use existing tokens. An existing token alone does not authorize its use on an
element. Deletion is allowed in either mode.

| Code | Condition |
| --- | --- |
| `CG03014` | A closed write needs a new token, lacks a matching type, or uses a label or property outside its matching declarations. |
| `CG03012` | A node omits an implied label required by a matching type. |
| `CG03013` | A relationship or endpoint-label write violates the declared source or target membership. |
| `CG03003` | A property violates its declared type or NOT NULL rule. |
| `CG03010` | Existing data fails validation. The prior declarations and mode stay in force. |
| `CG03011` | A close was requested with no graph type set. |

An initial declaration defaults to open. [GraphSchema](graph-schema.md#graph-type-operations) reads its mode at the
session snapshot. Closing validates all stored elements in a single schema transaction. Exceeding
the work (`CG05004`) or memory (`CG05020`) budget leaves the prior mode in force. Reopening
requires no data scan. Mode changes require autocommit (`CG04025`), and a writer whose snapshot
predates the close can fail with `CG04007`.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Graph;

await using var engine = GraphDatabaseEngine.Create("people", new());
var database = await engine.CreateDatabaseAsync("graph");
await using var session = await database.CreateSessionAsync();
var schema = GraphSchema.Open(database, session);

await schema.SetGraphTypeAsync(GraphType.Create([GraphNodeType.Create("Person")]));
await schema.CloseGraphTypeAsync();
Console.WriteLine(await schema.GetGraphTypeModeAsync()); // Closed
await schema.OpenGraphTypeAsync();
```

## Related reference

[Assembly](index.md) · [GraphType](graph-type.md) · [GraphSchema](graph-schema.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/GraphTypeMode.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/GraphSchema.ClosedGraphTypes.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/src/GraphDatabase.ClosedTypes.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphTypeModeTests.cs`.
