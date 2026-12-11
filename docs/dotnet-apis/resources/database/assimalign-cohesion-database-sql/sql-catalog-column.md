# SqlCatalogColumn

Immutable catalog column metadata, including an optional identity facet.

Namespace: `Assimalign.Cohesion.Database.Sql.Catalog`.

Assembly: `Assimalign.Cohesion.Database.Sql.dll`. NuGet package: `Assimalign.Cohesion.Database.Sql`.

## Signature

```csharp
public sealed class SqlCatalogColumn
{
    public SqlCatalogColumn(string name, DatabaseTypeInfo type, bool isNullable = true,
        string? defaultLiteral = null, Collation? collation = null, string? domainName = null,
        IReadOnlyList<string>? defaultFunctionCalls = null, SqlCatalogIdentity? identity = null,
        string? missingValueLiteral = null);
    public SqlCatalogIdentity? Identity { get; }
    public bool IsNullable { get; }
    public string? DefaultLiteral { get; }
    public string? MissingValueLiteral { get; }
}
```

## Behavior and exceptions

Identity is null for an ordinary column. Supplying [SqlCatalogIdentity](sql-catalog-identity.md)
forces IsNullable false even if isNullable is true. The facet is immutable and separate from the
durable allocation counter. Existing name/type/default/collation/domain metadata remains available.
DefaultFunctionCalls is copied into a read-only collection; identity validity is checked when the
catalog publishes/loads the table, not fully by this constructor.

MissingValueLiteral is the frozen canonical ADD COLUMN literal used for physically absent trailing
fields; null means a missing field reads NULL. It is independent of the current insert DefaultLiteral
and is preserved through SET/DROP DEFAULT, renames and restart. Reading old rows never executes the
insert default. Precision tightening and VARBINARY narrowing validate visible values, including
visible missing tails. Historical numeric/binary literals bind independently of current bounds;
an unused historical literal does not prevent tightening. New defaults and assignments must fit
the declaration. Character-width assignment retains trimming/padding rules. Table extension 6 introduced this split in format 17. Current format 39 uses extension 8, which adds ON UPDATE metadata and also
persists the TYPE default-assignment flag. Rewriting TYPE materializes missing tails in the new
owner; old descriptions retain their original missing literals for old snapshots.

Null name/type throws ArgumentNullException. A `DatabaseType.Vector` column raises
`SqlCatalogException` with `CS05057` before the collation check. A blank name/domain name,
collation on a supported type other than String or Character, or a blank function identity
throws ArgumentException. Invalid identity metadata at publication
or load throws SqlCatalogException; use no domain or DEFAULT and one built-in integer identity.

DefaultLiteral retains canonical SQL for a scalar expression as well as a literal; DefaultFunctionCalls
records resolved call identities. SQL DDL folds Immutable defaults at declaration and runs Stable/Volatile
calls per assignment on the transaction clock. Opening/rebinding never evaluates an expression default.
ADD COLUMN freezes a nonvolatile result in MissingValueLiteral; a volatile default on live rows uses
CS03027. See [DEFAULT](../../../../database/sql/language/clauses/default.md).

## Example

```csharp
var column = new SqlCatalogColumn("id", new DatabaseTypeInfo(DatabaseType.Int64),
    identity: new SqlCatalogIdentity(true, 100, 5));
Console.WriteLine(column.IsNullable); // False
Console.WriteLine(column.Identity!.Start); // 100
```

```csharp
var extra = new SqlCatalogColumn("v", new DatabaseTypeInfo(DatabaseType.Int32),
    defaultLiteral: "9", missingValueLiteral: "7");
Console.WriteLine(extra.DefaultLiteral);      // 9: future omitted-column writes
Console.WriteLine(extra.MissingValueLiteral); // 7: old missing fields
```

See [allocation](sql-catalog.md#example) for publishing the column and obtaining values.

Format 19 quotes PERCENT and TIES in persisted SQL. Format 20 adds persisted SET NULL,
SET DEFAULT and NO ACTION delete actions. Format 21 introduced namespace records of kind 15. Format 22 quotes STRING_AGG and LISTAGG
identifiers in persisted SQL. Format 23 introduced catalog views and format 24 explicit NULL
placement. Format 25 added distinct predicates, Boolean tests and LIKE ESCAPE.
Format 26 fenced temporal DEFAULT and frozen missing-value text.
Format 29 added owned-sequence metadata. Format 30 added ON UPDATE action metadata in table extension 8.
Format 31 added partial-index predicates in index extension 2. Format 32 added per-column
direction and NULL placement in mandatory index extension 3 and retained TYPE default assignment coercion.
Format 33 fenced SQL/JSON names and ordinary-call quoting. Format 34 introduced joint typed
migration intent semantics. Format 35 introduced separate physical owners for kept-table index trees and durable per-table
classification. Format 36 changed effective index orders and defaults to ASC NULLS FIRST,
matching ORDER BY. Format 37 required joint publication for every deferred job and fenced per-step intents.
Format 38 introduced applied-schema history and never shipped alone. Current format 39 adds
per-index owners; formats 37, 38 and all earlier formats refuse CS06041 before any write.
Every earlier format is refused at open; there is no
upgrade path. Compiled schema format remains version 12.

## Related reference

[Assembly](index.md) · [Design](catalog-design.md) · [SqlCatalogIdentity](sql-catalog-identity.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/src/Catalog/SqlCatalogColumn.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/Catalog/SqlCatalogTests.Identity.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/tests/Catalog/SqlCatalogTests.Rename.cs`.
