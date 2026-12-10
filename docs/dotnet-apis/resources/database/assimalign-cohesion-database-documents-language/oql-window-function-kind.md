# OqlWindowFunctionKind

Identifies the window-only function exposed by OqlFunction.WindowKind.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public enum OqlWindowFunctionKind
{
    None, RowNumber, Rank, DenseRank, PercentRank, CumeDist, Ntile, Lag, Lead,
    FirstValue, LastValue, NthValue, RatioToReport
}
```

## Members

| Value | Function / meaning |
| --- | --- |
| None (0) | Scalar or ordinary aggregate call |
| RowNumber (1) | ROW_NUMBER: one-based Int64 row number |
| Rank (2) | RANK: first peer's one-based Int64 position |
| DenseRank (3) | DENSE_RANK: one-based Int64 peer-group number |
| PercentRank (4) | PERCENT_RANK: Decimal (rank−1)/(rows−1), zero for a singleton |
| CumeDist (5) | CUME_DIST: Decimal last-peer position / partition rows |
| Ntile (6) | NTILE: one-based Int64 balanced bucket number |
| Lag (7) | LAG: preceding row's JSON value |
| Lead (8) | LEAD: following row's JSON value |
| FirstValue (9) | FIRST_VALUE: first eligible frame member |
| LastValue (10) | LAST_VALUE: last eligible frame member |
| NthValue (11) | NTH_VALUE: indexed eligible frame member |
| RatioToReport (12) | RATIO_TO_REPORT: current numeric value divided by the numeric frame sum |

All twelve window-only functions require OVER. See [functions and defaults](../../../../database/document/language/statements/select.md#windows).

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

Console.WriteLine(OqlFunctions.Find("rank")!.WindowKind); // Rank
Console.WriteLine(OqlFunctions.Find("lower")!.WindowKind); // None
```

## Related reference

[OqlFunction](oql-function.md) · [OqlWindowExpression](oql-window-expression.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowFunctionKind.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlFunction.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlFunctions.cs`.
