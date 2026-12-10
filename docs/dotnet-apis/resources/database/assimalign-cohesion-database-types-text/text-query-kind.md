# TextQueryKind

Identifies the operation represented by a full-text query node.

Namespace: `Assimalign.Cohesion.Database.Types.Text`.

## Signature

```csharp
public enum TextQueryKind : byte
{
    Empty = 0,
    Operand = 1,
    Not = 2,
    And = 3,
    Or = 4,
    Phrase = 5,
    Optional = 6,
}
```

## Behavior and exceptions

| Kind | Meaning |
|:---|:---|
| `Empty` | Empty query, which matches no document. |
| `Operand` | Lexeme, optionally with a prefix or weight restriction. |
| `Not` | Negates its single child. |
| `And` | Requires both children. |
| `Or` | Accepts either child. |
| `Phrase` | Joins children at a specified positional distance. |
| `Optional` | The left child determines eligibility. The right child can add to the score. |

`Optional` preserves the score-only clauses of the Lucene subset. The canonical reader accepts
its `<?>` spelling. The Boolean and phrase operations follow PostgreSQL REL_17_11 matching
semantics.

## Related reference

[Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextQueryKind.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextQueryMatcher.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextQueryParser.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/LuceneQueryParser.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/docs/POSTGRESQL_LICENSE.txt`.
