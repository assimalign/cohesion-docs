# OqlWindowNulls

Records whether a window call respects or skips NULL and MISSING.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed class OqlWindowNulls : OqlExpression
{
    public OqlWindowNulls(bool ignore, Location? location = null);
    public bool Ignore { get; }
}
```

## Behavior and exceptions

True selects `IGNORE NULLS`. False records an explicit `RESPECT NULLS`, the default when
the modifier is omitted. FIRST_VALUE, LAST_VALUE, NTH_VALUE, LAG and LEAD accept it.
Other window functions report `CD01051` for a null-treatment modifier.

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var treatment = new OqlWindowNulls(ignore: true);
Console.WriteLine(treatment.Ignore); // True
```

## Related reference

[Window call](oql-window-expression.md) · [Frame](oql-window-frame.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlWindowNulls.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
