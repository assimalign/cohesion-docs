# OqlWindowBound

Describes one inclusive boundary of an OQL window frame.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlWindowBound : OqlExpression
{
    public OqlWindowBound(OqlWindowBoundKind kind, long offset = 0, Location? location = null);
    public OqlWindowBound(OqlWindowBoundKind kind, decimal offset, Location? location = null);
    public OqlWindowBoundKind Kind { get; }
    public long Offset { get; }
    public decimal RangeOffset { get; }
    public override string ToString();
}
```

## Behavior and exceptions

Only `Preceding` and `Following` accept a nonzero offset. A negative offset, an unknown kind
or a nonzero offset on another kind throws `ArgumentOutOfRangeException`. `RangeOffset` gives
the exact decimal distance, including fractional RANGE offsets. `Offset` gives that distance
as an `Int64`. Reading it for a fractional distance or one above `Int64.MaxValue` throws
`InvalidOperationException`. `ToString()` uses invariant numeric formatting.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var bound = new OqlWindowBound(OqlWindowBoundKind.Preceding, 1.5m);
Console.WriteLine(bound); // 1.5 PRECEDING
```

## Related reference

[Boundary kinds](oql-window-bound-kind.md) · [Frame](oql-window-frame.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowBound.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlWindowParserTests.cs`.
