# PostingCursor

Reads one term's snapshot-visible postings in ascending unsigned entry-reference order.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public sealed class PostingCursor : IAsyncDisposable
{
    public ulong CurrentEntryReference { get; }
    public ReadOnlyMemory<byte> CurrentPayload { get; }
    public ValueTask<bool> MoveNextAsync(CancellationToken cancellationToken = default);
    public ValueTask DisposeAsync();
}
```

## Behavior and exceptions

`PostingIndex.OpenCursor` opens a forward scan at an inclusive starting reference. Opening
copies the term key. The first `MoveNextAsync` reads up to one visible posting. Later batches
hold up to 64. Keep the caller's snapshot pinned until enumeration ends.

After a successful move, `CurrentEntryReference` identifies the document and `CurrentPayload`
exposes its bytes in the cursor's buffer. Copy the payload before moving again or disposing the
cursor if it needs to outlive that position. `MoveNextAsync` returns false at exhaustion.
Disposal and failed moves release the batch and the cursor's snapshot reference.

| Exception | Trigger |
| --- | --- |
| `InvalidOperationException` | Reading a current value before the first successful move or after exhaustion. |
| `ObjectDisposedException` | Moving or reading a current value after disposal. |
| `OperationCanceledException` | The move's token is canceled, including while waiting for the read latch. |

## Related reference

[Assembly](index.md) · [PostingIndex](posting-index.md) · [PostingTerm](posting-term.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingCursor.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndex.Read.cs`.
