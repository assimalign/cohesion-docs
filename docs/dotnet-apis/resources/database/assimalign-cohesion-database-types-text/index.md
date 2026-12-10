# Assimalign.Cohesion.Database.Types.Text

The Text assembly analyzes documents and runs full-text queries against individual vectors.

> **Status:** Implemented. Query parsing, matching and ranking operate on in-memory values.

The `Assimalign.Cohesion.Database.Types.Text` package exposes deterministic `simple` and `english`
analyzers, weighted document vectors and immutable query trees. It depends on Database.Types and
ships in the App.Database reference and runtime packs. Applications can parse a query and score
a document directly. Posting storage, index-wide BM25 and SQL, OQL and GQL integration are
outside the assembly.

## Reference pages

- **[TextAnalyzer](text-analyzer.md)** — Analyze documents and normalize query operands.
- **[TextAnalyzerDescriptor](text-analyzer-descriptor.md)** — Identify an analyzer by name, version and accent folding.
- **[TextVector](text-vector.md)** — Read the sorted lexemes and positions used for matching.
- **[TextLexeme](text-lexeme.md)** — Create an explicit lexeme with weighted positions.
- **[TextPosition](text-position.md)** — Store a positive clamped position.
- **[TextWeight](text-weight.md)** — Assign D, C, B or A to a position.
- **[TextQuery](text-query.md)** — Parse a query, test a match and rank a document.
- **[TextQueryNode](text-query-node.md)** — Construct and inspect individual operands and operators.
- **[TextQueryKind](text-query-kind.md)** — Identify each node's operation and child roles.
- **[TextWeightMask](text-weight-mask.md)** — Restrict an operand to selected position weights.
- **[TextRankNormalization](text-rank-normalization.md)** — Combine score normalization factors.
- **[TextException](text-exception.md)** — Read a condition and its optional input location.
- **[TextErrorCode](text-error-code.md)** — Look up analysis, query and ranking conditions.
- **[Design](design.md)** — Check analyzer identity, query limits and PostgreSQL compatibility.

## Usage

```csharp
using System;

using Assimalign.Cohesion.Database.Types.Text;

var analyzer = TextAnalyzer.Create(TextAnalyzerDescriptor.Create("english", foldAccents: true));
var vector = analyzer.Analyze("The foxes jumped");
Console.WriteLine(vector.Lexemes[0].Text); // fox
Console.WriteLine(vector.Lexemes[0].Positions[0].Position); // 2
```

A required Lucene term controls eligibility. A matching optional term increases both ranks.

```csharp
using System;

using Assimalign.Cohesion.Database.Types.Text;

var analyzer = TextAnalyzer.Simple;
var query = TextQuery.ParseLucene(analyzer, "+alpha beta");
var required = analyzer.Analyze("alpha");
var both = analyzer.Analyze("alpha beta");

Console.WriteLine(query.Matches(required)); // True
Console.WriteLine(query.Matches(both)); // True
Console.WriteLine(query.Rank(both) > query.Rank(required)); // True
Console.WriteLine(query.RankCoverDensity(both) > query.RankCoverDensity(required)); // True
```

Persist all three descriptor fields with analyzed data. A change to tokenizer, folding,
stop-word or stemmer output requires a new analyzer version. Resolution uses the exact identity.

[Parent: Database](../index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Assimalign.Cohesion.Database.Types.Text.csproj`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextQuery.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/tests/TextRankingTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/docs/DESIGN.md`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Refs/src/Assimalign.Cohesion.Database.Refs.csproj`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Runtime/src/Assimalign.Cohesion.Database.Runtime.csproj`.
