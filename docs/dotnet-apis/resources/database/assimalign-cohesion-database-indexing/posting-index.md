# PostingIndex

Stores versioned postings for each term in a document and serves snapshot-visible reads.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public sealed partial class PostingIndex
{
    public const int MaxTermLength = BTreeIndex.MaxKeyLength;
    public const int MaxPayloadLength = 520;
    public const int MaxTerms = 355_626;
    public static int FormatVersion { get; }
    public string Name { get; }
}
```

`PostingIndexManager` creates and attaches the index. `Name` is the model catalog name.
`FormatVersion` is 1.

## Document writes

```csharp
public ValueTask<PostingUndo> InsertAsync(TransactionContext transaction, ulong entryReference,
    int documentLength, IReadOnlyList<PostingTerm> terms, CancellationToken cancellationToken = default);
public ValueTask<PostingUndo> InsertAsync(StorageTransaction bracket, TransactionSnapshot snapshot,
    ulong entryReference, int documentLength, IReadOnlyList<PostingTerm> terms,
    CancellationToken cancellationToken = default);
public ValueTask<PostingUndo> DeleteAsync(TransactionContext transaction, ulong entryReference,
    IReadOnlyList<PostingTerm> terms, CancellationToken cancellationToken = default);
public ValueTask<PostingUndo> DeleteAsync(StorageTransaction bracket, TransactionSnapshot snapshot,
    ulong entryReference, IReadOnlyList<PostingTerm> terms, CancellationToken cancellationToken = default);
public ValueTask UndoAsync(StorageTransaction bracket, PostingUndo undo,
    CancellationToken cancellationToken = default);
```

Supply all the document's distinct terms in ascending byte order. Each key is 1 through 1,024
bytes and each inserted payload is at most 520 bytes. A document can have zero through 355,626
terms. Its length is a separate nonnegative value supplied by the caller.

`InsertAsync` creates a version for the document and each term. `DeleteAsync` tombstones the
version using the complete old term set and ignores payloads. To update a document, delete the
old terms and insert the new set in the same storage transaction. The context overloads resolve
the paired storage transaction. The explicit overloads take the caller's storage transaction and
pinned statement snapshot. Roll back the entire storage transaction if a write fails or is
canceled. Both operations return a receipt for logical undo after statement commit.

Invalid term order, duplicate terms, oversized keys or payloads, excess terms, and conflicting
versions raise `IndexException`. A negative document length raises `ArgumentOutOfRangeException`.
`UndoAsync` accepts receipts from the same physical index.

## Reads

```csharp
public PostingCursor OpenCursor(TransactionSnapshot snapshot, IndexKey term, ulong startReference = 0);
public int? GetDocumentLength(TransactionSnapshot snapshot, ulong entryReference);
public PostingCounters GetCounters(IndexKey term);
public IEnumerable<IndexKey> EnumerateTerms(IndexKeyRange range,
    CancellationToken cancellationToken = default);
```

`OpenCursor` opens a scan for one term without reading pages. It includes `startReference`.
`GetDocumentLength` returns the visible document version's length, including for a document
without terms, or null if the document is absent from the snapshot.

`GetCounters` returns physical counts, including versions retained for older snapshots.
`EnumerateTerms` yields owned keys for physically populated terms in unsigned byte order,
respecting both bounds of the range. The enumeration can observe concurrent changes ahead of
its current position.

## Related reference

[Assembly](index.md) · [PostingIndexManager](posting-index-manager.md) · [PostingTerm](posting-term.md) · [PostingCursor](posting-cursor.md) · [PostingCounters](posting-counters.md) · [PostingUndo](posting-undo.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndex.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndex.Read.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/docs/DESIGN.md`.
