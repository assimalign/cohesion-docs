# PostingIndexRegistration

Identifies a posting index and its fixed metadata page for catalog persistence.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public sealed record PostingIndexRegistration(ulong OwnerId, string Name, long RootPageId);
```

## Behavior and exceptions

| Member | Meaning |
| --- | --- |
| `OwnerId` | The physical page owner reserved exclusively for this index. |
| `Name` | The name the model assigned in its catalog. |
| `RootPageId` | The fixed metadata page from which the manager locates the term dictionary. |

Persist the records returned by `PostingIndexManager.ExportRegistrations()`. On reopen, pass the
live registrations to `PostingIndexManager.Create` to reattach their indexes.

## Related reference

[Assembly](index.md) · [PostingIndexManager](posting-index-manager.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndexRegistration.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndexManager.cs`.
