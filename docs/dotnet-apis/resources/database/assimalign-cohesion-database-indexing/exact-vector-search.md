# ExactVectorSearch

Finds the nearest entries in a caller-supplied stream of visible vectors.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public static class ExactVectorSearch
{
    public static ValueTask<ReadOnlyMemory<(ulong EntryReference, double Distance)>> FindNearestAsync(
        VectorMetric metric, DatabaseVector query, int k,
        IAsyncEnumerable<(ulong EntryReference, DatabaseVector Vector)> candidates,
        CancellationToken cancellationToken = default);
}
```

## Behavior and exceptions

The caller supplies candidates visible to its snapshot. For positive `k`, the scan measures each
candidate once and retains at most `k` reference/distance pairs. The returned memory owns the
results. Entries sort by ascending distance, then by ascending unsigned entry reference, including
ties at the cutoff. A zero-norm cosine result sorts after every finite distance.

A zero `k` skips enumeration. If the stream has fewer than `k` entries, the result contains all
of them. The token reaches the enumerator and is checked between entries.

| Exception | Trigger |
| --- | --- |
| `ArgumentNullException` | The query, source or a candidate vector is null. |
| `ArgumentOutOfRangeException` | The metric is unknown or `k` is negative. |
| `IndexException` | A candidate and the query have different dimensions (`CK02005`). |
| `OperationCanceledException` | The operation is canceled. |

## Related reference

[Assembly](index.md) · [VectorDistance](vector-distance.md) · [Exact vector search example](examples/exact-vector-search.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/ExactVectorSearch.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/Internal/ExactVectorScan.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/tests/ExactVectorSearchTests.cs`.
