# OqlWindowFrom

Records an explicit traversal direction for NTH_VALUE.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlWindowFrom : OqlExpression
{
    public OqlWindowFrom(bool last, Location? location = null);
    public bool Last { get; }
}
```

## Behavior and exceptions

A true `Last` counts from the last eligible member of the frame. False records an explicit
`FROM FIRST`. An omitted modifier on the window call also counts from the first member.
Planning reports `CD01050` for a direction on another window function.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var direction = new OqlWindowFrom(last: true);
Console.WriteLine(direction.Last); // True
```

## Related reference

[Window call](oql-window-expression.md) · [Null treatment](oql-window-nulls.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowFrom.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
