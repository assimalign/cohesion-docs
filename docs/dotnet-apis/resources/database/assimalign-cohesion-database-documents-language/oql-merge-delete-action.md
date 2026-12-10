# OqlMergeDeleteAction

The matched MERGE DELETE action and its optional WHERE predicate.

Namespace: `Assimalign.Cohesion.Database.Documents.Language`.

## Signature

```csharp
public sealed record OqlMergeDeleteAction
{
    public OqlMergeDeleteAction(OqlExpression? predicate = null);
    public OqlExpression? Predicate { get; }
}
```

## Behavior and exceptions

Construction stores the optional predicate without executing or validating it. Predicate=null
means no action filter. A supplied filter sees both matched target and source; EXPLAIN retains
it as a residual after key matching. This has the same Predicate shape as UPDATE and INSERT
actions. A selected delete returns the original image when RETURNING is requested.
Selecting an update and a delete for the same target fails with CD01046. See
[MERGE](../../../../database/document/language/statements/merge.md).

## Example

```csharp
using System;

using Assimalign.Cohesion.Database.Documents.Language;

var delete = new OqlMergeDeleteAction();
Console.WriteLine(delete.Predicate is null); // True
```

## Related reference

[OqlMergeExpression](oql-merge-expression.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlMergeDeleteAction.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Merge.cs`.
