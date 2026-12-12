# VectorMetric

Selects the distance used to order dense vector neighbors.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public enum VectorMetric : byte { L2 = 1, Cosine = 2, InnerProduct = 3, L1 = 4 }
```

## Behavior and exceptions

Smaller distances sort first. Each metric compares vectors of the same dimension.

| Member | Distance |
| --- | --- |
| `L2` | Euclidean distance, the square root of the sum of squared coordinate differences. |
| `Cosine` | One minus cosine similarity. Divide the dot product by the product of the two norms and clamp the similarity to [−1, 1]. Either zero norm gives positive infinity. |
| `InnerProduct` | The negative dot product. A larger dot product gives a smaller distance. |
| `L1` | Manhattan distance, the sum of absolute coordinate differences. |

## Related reference

[Assembly](index.md) · [VectorDistance](vector-distance.md) · [ExactVectorSearch](exact-vector-search.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/VectorMetric.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/docs/DESIGN.md`.
