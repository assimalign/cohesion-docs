# TextQuery

An immutable full-text query that matches and ranks an in-memory document vector.

Namespace: `Assimalign.Cohesion.Database.Types.Text`.

## Signature

```csharp
using System;

public sealed class TextQuery : IEquatable<TextQuery>
{
    public const int MaxOperandBytes = 2046;
    public const int OperandOffsetLimit = 1048575;
    public const int MaxDistance = 16384;
    public const int MaxNesting = 4096;

    public static TextQuery Empty { get; }
    public TextQueryNode Root { get; }
    public static TextQuery Create(TextQueryNode root);

    public static TextQuery Parse(TextAnalyzer analyzer, string text);
    public static TextQuery ParsePlain(TextAnalyzer analyzer, string text);
    public static TextQuery ParsePhrase(TextAnalyzer analyzer, string text);
    public static TextQuery ParseWeb(TextAnalyzer analyzer, string text);
    public static TextQuery ParseLucene(TextAnalyzer analyzer, string text);
    public static TextQuery ParseLiteral(string text);
    public static TextQuery ParseCanonical(string text);

    public bool Matches(TextVector vector);
    public float Rank(TextVector vector,
        TextRankNormalization normalization = TextRankNormalization.None);
    public float Rank(TextVector vector, ReadOnlySpan<float> weights,
        TextRankNormalization normalization = TextRankNormalization.None);
    public float RankCoverDensity(TextVector vector,
        TextRankNormalization normalization = TextRankNormalization.None);
    public float RankCoverDensity(TextVector vector, ReadOnlySpan<float> weights,
        TextRankNormalization normalization = TextRankNormalization.None);

    public bool Equals(TextQuery? other);
    public override bool Equals(object? obj);
    public override int GetHashCode();
    public override string ToString();
}
```

## Behavior and exceptions

Choose a reader according to the meaning of punctuation and whitespace in the input.

| Reader | Input and result |
|:---|:---|
| `Parse` | PostgreSQL operators, with each operand analyzed. In decreasing precedence, `!` negates, `<->` or `<N>` joins terms at a distance, `&` requires both and `\|` accepts either. Parentheses group expressions. A colon introduces a prefix asterisk or weight letters. |
| `ParsePlain` | Requires all surviving analyzed terms. Repeated words remain separate operands. |
| `ParsePhrase` | Requires analyzed terms in order at their original relative positions, including gaps left by stop words. |
| `ParseWeb` | Adjacent terms are required. Double quotes form phrases, a leading minus excludes a term and an infix `or` joins alternatives. An unmatched quote extends to the end. |
| `ParseLucene` | Bare terms default to OR. Double quotes form phrases, parentheses group clauses, `+` requires a clause and `-` prohibits it. A trailing `*` on a bare term matches a prefix. |
| `ParseLiteral` | PostgreSQL operator syntax with exact operand spelling and case. |
| `ParseCanonical` | Reads the result of `ToString()`, including `<?>` for optional scoring and signed phrase distances produced by stop-word removal. |

In the Lucene subset, uppercase `AND` and `&&` require the adjoining clauses. Uppercase `OR` and
`||` join alternatives. Uppercase `NOT` and `!` prohibit a clause. A group made entirely of
prohibitions is empty. Field selectors, fuzzy terms, phrase proximity, boosts, ranges,
comparisons, regular expressions and other wildcard forms raise `UnsupportedQueryConstruct`.
Malformed groups and incomplete escapes raise `QuerySyntax`.

`Create` retains the immutable `Root`. An empty root yields `Empty`, which renders as the empty
string and matches no document. Equality and hashing preserve operand order, spelling and
restrictions. Use the same analyzer for the document and the analyzed query to apply the same
folding, stop words and stemming to both.

Each operand takes at most 2,046 UTF-8 bytes. Its starting offset must be below 1,048,575 bytes,
counting one terminator per preceding operand. A final operand may extend past that offset.
Ordinary phrase input accepts distances from 0 through 16,384. The canonical reader accepts the
signed 16-bit distance that can result when an analyzed phrase loses stop words. Nesting is
limited to 4,096 levels. A contiguous run of the same AND or OR operator counts as one tree level.

`Matches` tests eligibility. A stripped lexeme can satisfy a weight restriction outside a
phrase, but cannot establish the positions a phrase needs. `Rank` scores term frequency or
proximity and can return a positive score when the document fails the match. `RankCoverDensity`
scores spans of matching positions and skips stripped lexemes. A matching optional clause can
add to both scores while its required sibling determines eligibility. Both scores describe one
document. Index-wide statistics and BM25 are outside this API.

The default D, C, B and A ranking weights are `0.1f`, `0.2f`, `0.4f` and `1f`. Custom spans
supply at least four entries. A negative value or NaN selects the corresponding default, zero
is valid and entries after the fourth are ignored. A short span or a value above one in the
first four raises `InvalidRankWeights`. Null required arguments throw `ArgumentNullException`.
The PostgreSQL-style readers, matcher and rank calculations follow PostgreSQL REL_17_11.

## Related reference

[TextQueryNode](text-query-node.md) · [TextRankNormalization](text-rank-normalization.md) · [Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextQuery.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextQueryParser.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/LuceneQueryParser.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextQueryMatcher.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextRanking.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Internal/TextRankCovers.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/tests/TextQueryValueTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/tests/TextLuceneQueryTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/docs/POSTGRESQL_LICENSE.txt`.
