# Exact Vector Search

This example ranks three candidates by cosine distance, including two with zero norm.

> **Status:** Implemented.

## Source example

```csharp
using System;
using System.Linq;

using Assimalign.Cohesion.Database.Indexing;
using Assimalign.Cohesion.Database.Types;

var query = DatabaseVector.Create([2f]);
var zero = DatabaseVector.Create([0f]);
double distance = VectorDistance.Measure(VectorMetric.Cosine, query, zero);
Console.WriteLine(double.IsPositiveInfinity(distance)); // True

(ulong EntryReference, DatabaseVector Vector)[] candidates = [(11, zero), (12, query), (8, zero)];

var nearest = await ExactVectorSearch.FindNearestAsync(
    VectorMetric.Cosine, query, 2, candidates.ToAsyncEnumerable());

foreach (var hit in nearest.ToArray())
{
    Console.WriteLine(hit.EntryReference);
}
```

The search prints `12`, then `8`. Reference `12` has distance zero. The other two distances
are positive infinity, so reference `8` takes the remaining place.

[All examples](index.md) · [ExactVectorSearch](../exact-vector-search.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/tests/ExactVectorSearchTests.cs`.
