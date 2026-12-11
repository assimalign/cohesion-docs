# OqlWindowExclusion

Selects which members to remove from a window frame after applying its bounds.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public enum OqlWindowExclusion
{
    NoOthers, CurrentRow, Group, Ties
}
```

## Members

| Value | Effect |
| --- | --- |
| `NoOthers` (0) | Keep every member. Renders as `EXCLUDE NO OTHERS`. |
| `CurrentRow` (1) | Remove the current row if the frame contains it. |
| `Group` (2) | Remove all members with the current row's ordering keys, including the current row. |
| `Ties` (3) | Remove the current row's other peers. Keep the current row if the bounds include it. |

The four choices apply to ROWS, RANGE and GROUPS. Omitting EXCLUDE keeps every member and
stores null in `OqlWindowFrame.Exclusion`.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var current = new OqlWindowBound(OqlWindowBoundKind.CurrentRow);
var frame = new OqlWindowFrame(OqlWindowFrameUnit.Range, current, current,
    between: false, location: null, exclusion: OqlWindowExclusion.CurrentRow);
Console.WriteLine(frame); // RANGE CURRENT ROW EXCLUDE CURRENT ROW
```

## Related reference

[Frame](oql-window-frame.md) · [Frame unit](oql-window-frame-unit.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowExclusion.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowFrame.cs`.
