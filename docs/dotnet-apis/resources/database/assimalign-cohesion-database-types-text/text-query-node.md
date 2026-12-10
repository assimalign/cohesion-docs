# TextQueryNode

An immutable operand or operator in a full-text query tree.

Namespace: `Assimalign.Cohesion.Database.Types.Text`.

## Signature

```csharp
using System;

public sealed class TextQueryNode : IEquatable<TextQueryNode>
{
    public static TextQueryNode Empty { get; }
    public TextQueryKind Kind { get; }
    public string? Text { get; }
    public TextWeightMask Weights { get; }
    public bool IsPrefix { get; }
    public int Distance { get; }
    public TextQueryNode? Left { get; }
    public TextQueryNode? Right { get; }

    public static TextQueryNode Create(string text, TextWeightMask weights = TextWeightMask.None,
        bool isPrefix = false);
    public static TextQueryNode Create(TextQueryKind kind, TextQueryNode left,
        TextQueryNode? right = null, int distance = 1);
    public bool Equals(TextQueryNode? other);
    public override bool Equals(object? obj);
    public override int GetHashCode();
    public override string ToString();
}
```

## Behavior and exceptions

The string overload keeps the exact spelling, including spaces and separators. An operand can
combine a prefix match with any combination of the four defined weights. Empty text or an
embedded null raises `InvalidLexeme`, an invalid Unicode sequence raises `InvalidUnicode` and
an operand over 2,046 UTF-8 bytes raises `QueryTooLarge`. Undefined weight bits throw
`ArgumentOutOfRangeException`.

The operator overload takes one child for `Not` and two for `And`, `Or`, `Phrase` and `Optional`.
`Empty` can be a query root. Using it as an operator child raises `QuerySyntax`. A null left
child throws `ArgumentNullException`. An invalid operator kind throws
`ArgumentOutOfRangeException` and an incorrect child count throws `ArgumentException`.

Supply a `distance` from 0 through 16,384 for a phrase and leave the default of 1 for other
operators. An invalid distance raises `InvalidQueryDistance`. The `Distance` property is zero
for non-phrase nodes and can be negative on phrases read after stop-word removal. Nesting and
operand offsets use the [query limits](text-query.md#behavior-and-exceptions).

The left child of `Optional` controls matching. Its right child can contribute to ranking. Node
comparison and hashing follow canonical token order. Regrouping a run of ANDs or ORs preserves
equality, while swapping distinct operands changes it. The canonical rendering of operands,
weights and parentheses follows PostgreSQL REL_17_11.

## Related reference

[TextQuery](text-query.md) · [TextQueryKind](text-query-kind.md) · [Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextQueryNode.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextQueryRendering.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextValidation.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/tests/TextQueryValueTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/docs/POSTGRESQL_LICENSE.txt`.
