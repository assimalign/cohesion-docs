# OqlWindowFrame

Retains the unit and inclusive bounds of an explicit OQL window frame.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlWindowFrame : OqlExpression
{
    public OqlWindowFrame(OqlWindowFrameUnit unit, OqlWindowBound start, OqlWindowBound end,
        bool between = true, Location? location = null);
    public OqlWindowFrameUnit Unit { get; }
    public OqlWindowBound Start { get; }
    public OqlWindowBound End { get; }
    public bool Between { get; }
    public override string ToString();
}
```

## Behavior and exceptions

The short form ends at `CurrentRow`. `Between` controls whether rendering writes both bounds.
A null bound throws `ArgumentNullException` and an unknown unit throws
`ArgumentOutOfRangeException`. An incompatible combination throws `ArgumentException`: the
start category must be at or before the end category, the start cannot be unbounded following,
and the end cannot be unbounded preceding. RANGE accepts only offset-free categories.
Different offsets in the same category can produce an empty frame.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var preceding = new OqlWindowBound(OqlWindowBoundKind.Preceding, 2);
var current = new OqlWindowBound(OqlWindowBoundKind.CurrentRow);
var frame = new OqlWindowFrame(OqlWindowFrameUnit.Rows, preceding, current, between: false);
Console.WriteLine(frame); // ROWS 2 PRECEDING
```

## Related reference

[Unit](oql-window-frame-unit.md) · [Boundary](oql-window-bound.md) · [Specification](oql-window-specification.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowFrame.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlWindowParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
