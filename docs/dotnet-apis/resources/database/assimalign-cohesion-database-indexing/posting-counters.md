# PostingCounters

Holds physical posting and document counts read together from a posting index.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public readonly record struct PostingCounters(long PostingCount, long EntryCount, long TotalDocumentLength);
```

## Behavior and exceptions

| Member | Meaning |
| --- | --- |
| `PostingCount` | Stored posting versions for the requested term, or zero for an absent term. |
| `EntryCount` | Stored document versions across the index, including documents with no terms. |
| `TotalDocumentLength` | Sum of the lengths of all those document versions. |

`PostingIndex.GetCounters(term)` reads all three values under one read latch. Tombstoned versions
continue to count until they are physically removed. For a document's length at a particular
snapshot, use `PostingIndex.GetDocumentLength`.

## Related reference

[Assembly](index.md) · [PostingIndex](posting-index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/ValueObjects/PostingCounters.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndex.Read.cs`.
