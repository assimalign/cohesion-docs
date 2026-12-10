# TextErrorCode

Identifies a failure in text analysis, vector construction, query parsing or ranking.

Namespace: `Assimalign.Cohesion.Database.Types.Text`.

## Signature

```csharp
public enum TextErrorCode
{
    UnknownAnalyzer,
    AnalyzerVersionMismatch,
    InvalidUnicode,
    InvalidLexeme,
    VectorTooLarge,
    QuerySyntax,
    QueryTooLarge,
    QueryTooDeep,
    InvalidQueryDistance,
    UnsupportedQueryConstruct,
    InvalidRankWeights,
}
```

## Behavior and exceptions

Read the value from [TextException](text-exception.md). Query diagnostics can also report an
input offset.

| Value | Condition |
| --- | --- |
| UnknownAnalyzer | Exact case-sensitive analyzer name is unavailable |
| AnalyzerVersionMismatch | Requested version is unavailable |
| InvalidUnicode | Invalid Unicode scalar sequence |
| InvalidLexeme | Explicit lexeme is empty, contains a null or exceeds 2,047 UTF-8 bytes |
| VectorTooLarge | Lexeme/position payload exceeds 1,048,575 bytes |
| `QuerySyntax` | Unexpected token, incomplete query or an empty explicit operator child. |
| `QueryTooLarge` | An operand exceeds 2,046 UTF-8 bytes or starts at byte offset 1,048,575 or greater. |
| `QueryTooDeep` | Query nesting exceeds 4,096 levels. |
| `InvalidQueryDistance` | An explicit phrase distance falls outside 0 through 16,384, or an operator receives an invalid distance. The canonical reader accepts signed 16-bit phrase distances. |
| `UnsupportedQueryConstruct` | A Lucene construct is outside the supported subset. |
| `InvalidRankWeights` | The span has fewer than four weights, or one of its first four exceeds one. |

See the [database condition registry](../../../../database/error-codes.md#text-analysis-conditions).

## Related reference

[Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Exceptions/TextErrorCode.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Properties/ErrorMessages.resx`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextQueryNode.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextQueryParser.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextRanking.cs`.
