# OqlWindowBound

Describes one inclusive boundary of an OQL window frame.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlWindowBound : OqlExpression
{
    public OqlWindowBound(OqlWindowBoundKind kind, long offset = 0, Location? location = null);
    public OqlWindowBoundKind Kind { get; }
    public long Offset { get; }
    public override string ToString();
}
```

## Behavior and exceptions

Only `Preceding` and `Following` accept a nonzero offset. A negative offset, an unknown kind
or a nonzero offset on another kind throws `ArgumentOutOfRangeException`. `ToString()` renders
the boundary with an invariant decimal offset when present.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var bound = new OqlWindowBound(OqlWindowBoundKind.Preceding, 2);
Console.WriteLine(bound); // 2 PRECEDING
```

## Related reference

[Boundary kinds](oql-window-bound-kind.md) · [Frame](oql-window-frame.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowBound.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlWindowParserTests.cs`.
