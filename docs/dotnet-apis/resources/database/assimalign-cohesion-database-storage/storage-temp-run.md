# StorageTempRun

Stores append-only byte records with independent readers over sealed runs or captured prefixes.

Namespace: `Assimalign.Cohesion.Database.Storage`.

## Signature

```csharp
public sealed class StorageTempRun : IDisposable
{
    public long RecordCount { get; private set; }
    public int MaximumRecordLength { get; private set; }
    public bool IsSealed { get; }
    public long Position { get; }
    public void Append(ReadOnlySpan<byte> record, CancellationToken cancellationToken = default);
    public void Seal(CancellationToken cancellationToken = default);
    public StorageTempRunReader OpenReader(long memoryGrant);
    public StorageTempRunReader OpenPrefixReader(long memoryGrant);
    public StorageTempRunReader OpenReader(long memoryGrant, long position);
    public void Dispose();
}
```

## Behavior and exceptions

`StorageTempStatement.CreateRun` creates the run. `Append` copies a record before returning.
Empty runs, empty records and records spanning pages are valid. A four-byte length prefixes each record.
The space and statement quotas account for physical 8 KiB pages. `Seal` flushes the tail and
allows independent `OpenReader` calls. Appending to a sealed run or using `OpenReader` on an
unsealed run raises `InvalidOperationException`. Size the caller-owned reader destination with
`MaximumRecordLength` for a sealed run.

`OpenPrefixReader` also works before sealing. It captures the current end, record count and
maximum width, including records on the writer's partial page. Later appends do not change the
prefix reader's destination size or its seek bounds. Each reader needs a memory grant of at
least 8,192 bytes. Smaller grants raise `ArgumentOutOfRangeException`.

Canceling or failing an append or seal releases the run's pages. Disposing the run closes its
file and releases quota. Quota and free-space-floor refusals raise `StorageTempException`.
Temporary I/O failures use `CK05005`. Appending, sealing or opening a reader on a disposed run
raises `ObjectDisposedException`.

## Saved positions

Save `Position` immediately before `Append` and pass that position to the two-argument
`OpenReader` after sealing, or to a reader's `Seek`. The end position reads EOF. A position
belongs only to its run. Use the saved value without calculating an offset. A position
outside the range raises `ArgumentOutOfRangeException`. A position inside a record or length
prefix makes the next read raise `StorageTempException` with code `CK05004` and permanently fails
that reader. Reading `Position` on a disposed run raises `ObjectDisposedException`.

## Related reference

[Statement](storage-temp-statement.md) · [Reader](storage-temp-run-reader.md) · [Temporary storage](design.md#disposable-query-storage)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/tests/StorageTempSeekTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/src/StorageTempRun.cs`.

