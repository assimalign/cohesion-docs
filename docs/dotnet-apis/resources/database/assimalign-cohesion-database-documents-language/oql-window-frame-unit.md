# OqlWindowFrameUnit

Selects physical positions or ordering peers when locating frame boundaries.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public enum OqlWindowFrameUnit
{
    Rows, Range
}
```

## Members

| Value | Effect |
| --- | --- |
| `Rows` (0) | Count positions in window order. |
| `Range` (1) | Use the first or last peer for a current-row bound. Only offset-free bounds are admitted. |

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
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
