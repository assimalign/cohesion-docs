# PostingTerm

Pairs a dictionary term with the posting data for one document.

Namespace: `Assimalign.Cohesion.Database.Indexing`.

## Signature

```csharp
public readonly record struct PostingTerm(IndexKey Term, ReadOnlyMemory<byte> Payload);
```

## Behavior and exceptions

`Term` holds the complete encoded key. Supply distinct terms in ascending unsigned byte order
for each document. `PostingIndex` accepts keys from 1 through 1,024 bytes.

`Payload` holds caller-encoded bytes such as the positions and weights of this term in the
document. Insertion accepts up to 520 bytes per term. Deletion uses the complete set of old
term keys and ignores their payloads.

## Related reference

[Assembly](index.md) · [PostingIndex](posting-index.md) · [PostingCursor](posting-cursor.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/ValueObjects/PostingTerm.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Indexing/src/PostingIndex.cs`.
