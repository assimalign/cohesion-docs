# TextWeightMask

Selects the document position weights accepted by a query operand.

Namespace: `Assimalign.Cohesion.Database.Types.Text`.

## Signature

```csharp
using System;

[Flags]
public enum TextWeightMask : byte
{
    None = 0,
    D = 1,
    C = 2,
    B = 4,
    A = 8,
}
```

## Behavior and exceptions

Use `None` for an unrestricted operand. Combine named weight flags with bitwise OR to accept
any of those weights. A prefix operand accepts the same mask as an exact operand. Undefined
bits throw `ArgumentOutOfRangeException` when constructing an operand.

The weight letters and filtering of positioned lexemes follow PostgreSQL REL_17_11. A
stripped lexeme (one without positions) satisfies a weight-restricted Boolean lookup. When a
phrase needs its positions, they are unknown.

## Related reference

[TextWeight](text-weight.md) · [TextQueryNode](text-query-node.md) · [Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextWeightMask.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextQueryNode.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextQueryMatcher.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/docs/POSTGRESQL_LICENSE.txt`.
