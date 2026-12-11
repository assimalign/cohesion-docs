# OqlLanguageProfile

Exposes the executable OQL vocabulary used by the Documents parser.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public static class OqlLanguageProfile
{
    public static QueryLanguageProfile Instance { get; }
}
```

## Behavior and exceptions

The profile includes the built-in functions from [OqlFunctions](oql-functions.md) and the
[clause names](oql-clauses.md) for MERGE, OVER, WINDOW, ROWS, RANGE (including numeric offsets),
GROUPS, EXCLUDE, null treatment and traversal direction. The [window reference](../../../../database/document/language/statements/select.md#windows)
lists the combinations each function accepts.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

Console.WriteLine(OqlLanguageProfile.Instance.Supports(OqlClauses.Merge)); // True
Console.WriteLine(OqlLanguageProfile.Instance.Supports(OqlClauses.WindowRows)); // True
```

## Related reference

[Parser](oql-query-parser.md) · [Clause names](oql-clauses.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlLanguageProfile.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlClauses.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/tests/OqlLanguageProfileTests.cs`.
