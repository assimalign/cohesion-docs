# VectorDistance

Measures the distance between two dense vectors.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public static class VectorDistance
{
    public static double Measure(VectorMetric metric, DatabaseVector left, DatabaseVector right);
}
```

## Behavior and exceptions

`Measure` widens each coordinate to `double` before arithmetic. The scalar and hardware-accelerated
paths accumulate each sum in four lanes and add those lanes in the same order. For identical inputs,
the returned distances are bit-identical across x64 and ARM64. Exact search ranks candidates by this
returned value, including the square root for `L2` and positive infinity for a zero cosine norm.

| Exception | Trigger |
| --- | --- |
| `ArgumentNullException` | Either vector is null. |
| `ArgumentOutOfRangeException` | The metric is unknown. |
| `IndexException` | The vectors have different dimensions (`CK02005`). |

## Related reference

[Assembly](index.md) · [VectorMetric](vector-metric.md) · [DatabaseVector](../assimalign-cohesion-database-types/database-vector.md) · [ExactVectorSearch](exact-vector-search.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/VectorDistance.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/Internal/VectorDistanceKernel.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/tests/VectorDistanceTests.cs`.
