# PostingIndexManager

Creates, attaches and detaches posting indexes in a database's shared index directory.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public sealed class PostingIndexManager
{
    public static PostingIndexManager Create(BTreeIndexManager manager,
        IReadOnlyList<PostingIndexRegistration>? existingIndexes = null);
    public static void EnsureFormat(Storage.Storage storage,
        IEnumerable<PostingIndexRegistration> registrations);
    public ValueTask<PostingIndex> CreateIndexAsync(TransactionContext transaction, ulong ownerId,
        string name, CancellationToken cancellationToken = default);
    public ValueTask DropIndexAsync(TransactionContext transaction, ulong ownerId, string name,
        CancellationToken cancellationToken = default);
    public bool TryGetIndex(ulong ownerId, string name, out PostingIndex index);
    public IReadOnlyList<PostingIndexRegistration> ExportRegistrations();
}
```

## Behavior and exceptions

`Create` shares the B-tree manager's maintenance directory and transaction resolver. It checks
the format of every supplied registration before attaching any of them. `EnsureFormat` lets a
model validate the metadata and dictionary roots before recovery writes. An incompatible root
raises `IndexFormatException` (`CK06101`).

`CreateIndexAsync` creates an empty index in the caller's DDL transaction. Supply a nonzero,
exclusively reserved owner and a nonblank name. Reusing an owner that already holds an index
raises `IndexException`. `TryGetIndex` looks up a live handle by owner and name.
`ExportRegistrations` copies the active registrations for the model to persist in its catalog.

`DropIndexAsync` detaches the named index and raises `IndexException` for a missing registration.
The model records retirement durably and reclaims the pages after its reader horizon passes.

## Related reference

[Assembly](index.md) · [PostingIndex](posting-index.md) · [PostingIndexRegistration](posting-index-registration.md) · [BTreeIndexManager](b-tree-index-manager.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndexManager.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/docs/DESIGN.md`.
