# OqlWindowFrame

Retains the unit, inclusive bounds and optional exclusion of an explicit OQL window frame.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlWindowFrame : OqlExpression
{
    public OqlWindowFrame(OqlWindowFrameUnit unit, OqlWindowBound start, OqlWindowBound end,
        bool between = true, Location? location = null);
    public OqlWindowFrame(OqlWindowFrameUnit unit, OqlWindowBound start, OqlWindowBound end,
        bool between, Location? location, OqlWindowExclusion? exclusion);
    public OqlWindowFrameUnit Unit { get; }
    public OqlWindowBound Start { get; }
    public OqlWindowBound End { get; }
    public bool Between { get; }
    public OqlWindowExclusion? Exclusion { get; }
    public bool HasOffset { get; }
    public override string ToString();
}
```

## Behavior and exceptions

The short form ends at `CurrentRow`. `Between` controls whether rendering writes both bounds.
`HasOffset` is true when either bound is `Preceding` or `Following`, even for a literal zero.
`Exclusion` is null when omitted. `ToString()` preserves an explicit `EXCLUDE NO OTHERS`.

A null bound throws `ArgumentNullException`. An unknown unit or exclusion throws
`ArgumentOutOfRangeException`. Incompatible bounds throw `ArgumentException`. The start
category must be at or before the end category, the start cannot be unbounded following,
and the end cannot be unbounded preceding. Different offsets in the same category can produce
an empty frame. ROWS and GROUPS require nonnegative Int64 offsets. RANGE accepts exact,
nonnegative Decimal offsets.

An explicit frame requires window ORDER BY (`CD01048`). An offset RANGE with multiple ordering
terms gives `CD01054`. Invalid RANGE and GROUPS offset literals give `CD01055` and `CD01056`,
respectively. EXCLUDE without an explicit frame gives `CD01057`.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var preceding = new OqlWindowBound(OqlWindowBoundKind.Preceding, 2);
var current = new OqlWindowBound(OqlWindowBoundKind.CurrentRow);
var frame = new OqlWindowFrame(OqlWindowFrameUnit.Groups, preceding, current,
    between: false, location: null, exclusion: OqlWindowExclusion.Ties);
Console.WriteLine(frame); // GROUPS 2 PRECEDING EXCLUDE TIES
```

## Related reference

[Unit](oql-window-frame-unit.md) · [Exclusion](oql-window-exclusion.md) · [Boundary](oql-window-bound.md) · [Specification](oql-window-specification.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowFrame.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlQueryParser.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlWindowParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
