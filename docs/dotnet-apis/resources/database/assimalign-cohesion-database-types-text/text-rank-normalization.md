# TextRankNormalization

Selects normalization factors for a document-local full-text rank.

Namespace: `Assimalign.Cohesion.Database.Types.Text`.

## Signature

```csharp
using System;

[Flags]
public enum TextRankNormalization : int
{
    None = 0,
    LogDocumentLength = 1,
    DocumentLength = 2,
    MeanHarmonicExtentDistance = 4,
    UniqueWordCount = 8,
    LogUniqueWordCount = 16,
    RankPlusOne = 32,
}
```

## Behavior and exceptions

Combine flags with bitwise OR. Both ranking methods apply the selected factors in the order
below and ignore unknown bits. The normalization calculations follow PostgreSQL REL_17_11.

| Flag | Effect |
|:---|:---|
| `None` | Leaves the score unnormalized. |
| `LogDocumentLength` | Divides by log₂(length + 1) for frequency rank or ln(length + 1) for cover density. |
| `DocumentLength` | Divides by document length. A stripped lexeme counts as one occurrence. |
| `MeanHarmonicExtentDistance` | For cover density, divides by the number of extents divided by the sum of inverse distances between successive increasing extent centers, when that sum is positive. |
| `UniqueWordCount` | Divides by the number of distinct document lexemes. |
| `LogUniqueWordCount` | Divides by log₂(distinct lexemes + 1). |
| `RankPlusOne` | Divides the current score by itself plus one, after the other selected factors. |

## Related reference

[TextQuery](text-query.md) · [Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextRankNormalization.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextRanking.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextRankCovers.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/docs/POSTGRESQL_LICENSE.txt`.
