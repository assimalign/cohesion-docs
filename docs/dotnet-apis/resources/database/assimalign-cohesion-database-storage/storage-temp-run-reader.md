# StorageTempRunReader

Reads a sealed run or captured prefix and can seek to a saved boundary or a fixed-width record.

Namespace: `Assimalign.Cohesion.Database.Storage`.

## Signature

```csharp
public sealed class StorageTempRunReader : IDisposable
{
    public void Seek(long position);
    public void SeekFixedRecord(long ordinal);
    public bool TryRead(Span<byte> destination, out int length,
        CancellationToken cancellationToken = default);
    public void Dispose();
}
```

## Behavior and exceptions

Open a sealed run with `StorageTempRun.OpenReader`, or capture the current records with
`OpenPrefixReader`. Supply at least the maximum record length of that run or captured prefix.
`TryRead` returns true for a record, including an empty record. At EOF it returns false with a
length of zero. A short destination throws `ArgumentException` without failing the reader.

`Seek` accepts a position saved before an append or the captured end. A position inside a
record or length prefix makes the next read fail permanently with `CK05004`. `SeekFixedRecord`
accepts a zero-based ordinal or the count for EOF. Records must have equal widths within the
run or captured prefix, otherwise it throws `InvalidOperationException`. Both seeks reject
out-of-range values with `ArgumentOutOfRangeException` and a disposed reader, run or statement
with `ObjectDisposedException`. Seeking cannot recover a failed reader.

Every read failure after argument validation permanently fails this reader, even cancellation
before any bytes are consumed. Integrity failures and subsequent retries use CK05004; retries
perform no I/O and emit no further damage event/counter. Temporary I/O uses CK05005. Cancellation
first throws OperationCanceledException. A disposed reader throws ObjectDisposedException;
disposed run/statement checks fail the reader on their first read, then retries use CK05004.
Dispose releases the private page; other readers can still use the run.

## Related reference

[Run](storage-temp-run.md) · [Temporary exception](storage-temp-exception.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/tests/StorageTempSeekTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/src/StorageTempRunReader.cs`.

