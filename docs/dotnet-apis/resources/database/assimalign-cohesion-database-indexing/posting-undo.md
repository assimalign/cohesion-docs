# PostingUndo

Records the effect of one posting-index insertion or deletion for logical rollback.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public sealed class PostingUndo
{
    public void Record(RecordSpaceVersionStore ledger);
}
```

## Behavior and exceptions

`PostingIndex.InsertAsync` and `DeleteAsync` return a receipt bound to the physical index.
Call `Record` inside the statement apply callback to enlist that receipt in the writer's
record-space version store. The ledger can then undo posting and record changes together on
savepoint or transaction rollback. A null ledger raises `ArgumentNullException`.

A caller maintaining its own ledger keeps the receipts after statement commit. While it still
holds writer ownership, it passes them to `PostingIndex.UndoAsync` in reverse statement order
in a fresh storage transaction. Passing a receipt from a different structure raises `IndexException`.

## Related reference

[Assembly](index.md) · [PostingIndex](posting-index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingUndo.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndex.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/docs/DESIGN.md`.
