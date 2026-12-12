# OqlWindowFrameUnit

Selects the unit used to locate window frame boundaries.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public enum OqlWindowFrameUnit
{
    Rows, Range, Groups
}
```

## Members

| Value | Effect |
| --- | --- |
| `Rows` (0) | Count positions in window order. |
| `Range` (1) | Measure distance on the ordering key. Include peers at each boundary. |
| `Groups` (2) | Count distinct peer groups in window order. Include every row of each selected group. |

An offset RANGE requires one effective ORDER BY term. In ascending order, PRECEDING subtracts
the offset and FOLLOWING adds it. Descending order reverses the arithmetic. NULL and MISSING
each use their own peer boundary. A Boolean, string, array or object as the current key yields
an empty offset frame.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var current = new OqlWindowBound(OqlWindowBoundKind.CurrentRow);
var frame = new OqlWindowFrame(OqlWindowFrameUnit.Range, current, current, between: false);
Console.WriteLine(frame); // RANGE CURRENT ROW
```

## Related reference

[Frame](oql-window-frame.md) · [Frame defaults](../../../../database/document/language/statements/select.md#windows) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowFrameUnit.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowFrame.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentWindowBoundaries.cs`.
