# OqlWindowExpression

Represents an aggregate or window function with its OVER target and explicit modifiers.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlWindowExpression : OqlExpression
{
    public OqlWindowExpression(OqlCallExpression call,
        OqlWindowSpecification? specification = null, string? name = null,
        Location? location = null);
    public OqlWindowExpression(OqlCallExpression call, OqlWindowSpecification? specification,
        string? name, Location? location, OqlWindowFrom? from, OqlWindowNulls? nulls);
    public OqlWindowFrom? From { get; }
    public OqlWindowNulls? Nulls { get; }
    public OqlCallExpression Call { get; }
    public OqlWindowSpecification? Specification { get; }
    public string? Name { get; }
}
```

## Behavior and exceptions

Null call throws ArgumentNullException. Construction retains children. Planning requires
exactly one of Name or Specification (CD01043). Calls occur only in SELECT projections and
SELECT ORDER BY at their query level (CD01044); nested windows use CD01045. The longer overload records explicit
[direction](oql-window-from.md) and [null treatment](oql-window-nulls.md). Omitted modifiers
are null. The shorter overload omits both. See [defaults and name resolution](../../../../database/document/language/statements/select.md#windows).

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var parsed = (OqlQueryStatement)new OqlQueryParser().Parse(
    "SELECT ROW_NUMBER() OVER () AS n FROM items");
var select = (OqlSelectExpression)parsed.OqlExpression;
Console.WriteLine(select.Windows.Count); // 0: the specification is inline
```

## Related reference

[Specification](oql-window-specification.md) · [Definition](oql-window-definition.md) · [Function kind](oql-window-function-kind.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowExpression.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlWindowParserTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Windows.cs`.
