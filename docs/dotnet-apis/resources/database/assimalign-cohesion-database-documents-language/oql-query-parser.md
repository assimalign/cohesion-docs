# OqlQueryParser

Parses OQL text into a statement with syntax nodes and located diagnostics.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed partial class OqlQueryParser : QueryParser
{
    public OqlQueryParser(QueryParserOptions? options = null);
    public OqlQueryParser(bool allowUnregisteredFunctions, QueryParserOptions? options = null);
}
```

## Behavior and exceptions

The parser retains written frame bounds and function modifiers in the [window call](oql-window-expression.md).
The default constructor diagnoses an unregistered function. Passing true allows the engine to
resolve application functions during planning. For a call with OVER, an unknown function name
takes precedence over an invalid modifier when the engine resolves names. Diagnostics use
zero-based UTF-16 offsets with exclusive ends.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var statement = (OqlQueryStatement)new OqlQueryParser().Parse(
    "SELECT NTH_VALUE(x,1) FROM FIRST RESPECT NULLS OVER (ORDER BY k ROWS +2 PRECEDING) FROM c");
var select = (OqlSelectExpression)statement.OqlExpression;
var window = (OqlWindowExpression)select.Projections[0].Expression;
Console.WriteLine(window.Specification!.Frame); // ROWS 2 PRECEDING
```

## Related reference

[Profile](oql-language-profile.md) · [Window specification](oql-window-specification.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlQueryParser.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlQueryParser.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlQueryParser.Expressions.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlWindowParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentFrameStageTests.cs`.
