# SqlClauses

Named clause constants used with SqlLanguageProfile.

Namespace: `Assimalign.Cohesion.Database.Sql.Language`.

## Signature

```csharp
public static class SqlClauses
{
    public const string Natural = "NATURAL";
    public const string JsonValue = "JSON_VALUE";
    public const string JsonQuery = "JSON_QUERY";
    public const string JsonExists = "JSON_EXISTS";
    public const string CopyTo = "COPY TO STDOUT";
}
```

Natural derives USING names for SELECT joins. See
[NATURAL binding](../../../../database/sql/language/clauses/join.md#natural-joins).
The profile also accepts `"LATERAL"` for [derived tables](sql-derived-table-reference.md)
that refer to earlier FROM items.
SQL/JSON and COPY are contextual clauses and add no lexical reservation. Reading constants and
checking these names with `Supports` throw no exceptions.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Sql.Language;

Console.WriteLine(SqlLanguageProfile.Instance.Supports("LATERAL"));             // True
Console.WriteLine(SqlLanguageProfile.Instance.Supports(SqlClauses.JsonValue));  // True
Console.WriteLine(SqlLanguageProfile.Instance.Supports(SqlClauses.JsonQuery));  // True
Console.WriteLine(SqlLanguageProfile.Instance.Supports(SqlClauses.JsonExists)); // True
Console.WriteLine(SqlLanguageProfile.Instance.Supports(SqlClauses.CopyTo));     // True
```

CopyTo names the [table export clause](../../../../database/sql/language/statements/copy-to.md),
which requires the dedicated stream consumer API.

## Related reference

[Assembly](index.md) · [SqlLanguageProfile](sql-language-profile.md) · [SQL/JSON functions](../../../../database/sql/language/functions/json-path.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Language/src/SqlClauses.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql.Language/tests/SqlLanguageProfileTests.cs`.
