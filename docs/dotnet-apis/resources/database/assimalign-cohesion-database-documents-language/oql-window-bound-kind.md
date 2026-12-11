# OqlWindowBoundKind

Identifies a boundary category in window-frame order.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public enum OqlWindowBoundKind
{
    UnboundedPreceding, Preceding, CurrentRow, Following, UnboundedFollowing
}
```

## Members

| Value | Boundary |
| --- | --- |
| `UnboundedPreceding` (0) | Start of the partition |
| `Preceding` (1) | Offset before this row |
| `CurrentRow` (2) | Current row in ROWS or current peer group in RANGE and GROUPS |
| `Following` (3) | Offset after this row |
| `UnboundedFollowing` (4) | End of the partition |

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var bound = new OqlWindowBound(OqlWindowBoundKind.CurrentRow);
Console.WriteLine(bound); // CURRENT ROW
```

## Related reference

[Boundary](oql-window-bound.md) · [Frame](oql-window-frame.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowBoundKind.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowBound.cs`.
