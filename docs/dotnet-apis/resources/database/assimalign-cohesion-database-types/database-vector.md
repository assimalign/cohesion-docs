# DatabaseVector

An immutable vector of 1 through 16,000 finite single-precision coordinates.

Namespace: `Assimalign.Cohesion.Database.Types`.

## Signature

```csharp
using System;

public sealed class DatabaseVector : IEquatable<DatabaseVector>, IComparable<DatabaseVector>
{
    public static DatabaseVector Create(ReadOnlySpan<float> components);
    public int Dimension { get; }
    public ReadOnlySpan<float> Components { get; }
    public int CompareTo(DatabaseVector? other);
    public bool Equals(DatabaseVector? other);
    public override bool Equals(object? obj);
    public override int GetHashCode();
}
```

## Behavior and exceptions

`Create` copies the coordinates in order. Changing the input array afterward leaves the vector
intact. `Dimension` is fixed, and `Components` returns a read-only span over the copy. Both
signs of zero become positive zero. All other finite values retain their bits.

| Input to `Create` | Failure |
| --- | --- |
| Empty span or more than 16,000 coordinates | `DatabaseTypeException` with message code `CK02003` |
| NaN, positive infinity or negative infinity | `DatabaseTypeException` with message code `CK02004` |

`CompareTo` compares coordinates in order. The first differing coordinate decides the result.
If one vector is a proper prefix of the other, the shorter vector sorts first. A null reference
sorts before every vector. Two vectors are equal when their dimensions and all coordinates match.
Equal vectors have the same hash code.

## Type metadata

`DatabaseType.Vector` has byte value 20. In `new DatabaseTypeInfo(DatabaseType.Vector, maxLength)`,
`MaxLength` specifies the **exact dimension**. A null or omitted length admits any supported
dimension. A supplied length outside 1 through 16,000 throws `DatabaseTypeException` with
`CK02003`. Decimal `Precision` and `Scale` have no effect on a vector.

## Key encoding

`DatabaseKeyWriter.AppendVector(DatabaseVector value)` appends one component and returns the
writer. The component consists of the tag byte `0x14`, one order-preserving four-byte big-endian
word per coordinate, and a four-byte zero terminator. Its size is `4 × Dimension + 5` bytes.
Unsigned byte comparison gives the same order as `CompareTo`. A null vector throws
`ArgumentNullException`. A resulting key length above `int.MaxValue` throws `OverflowException`.

`DatabaseKeyReader.ReadVector()` consumes the component and returns a `DatabaseVector` that
owns its coordinates. `ReadVector` and `Skip` both validate the dimension (`CK02003`) and
reject encodings of nonfinite values or negative zero (`CK02004`). A missing, truncated or
wrongly tagged component also makes `ReadVector` throw `DatabaseTypeException`.

```csharp
using System;

using Assimalign.Cohesion.Database.Types;

var vector = DatabaseVector.Create([-1f, 0f, 1f]);
var writer = new DatabaseKeyWriter().AppendVector(vector);
var reader = new DatabaseKeyReader(writer.WrittenSpan);
Console.WriteLine(reader.ReadVector().Equals(vector)); // True
```

## Model support

No database model stores or queries a numeric vector yet. Applications can measure distances or
search their own candidates with [ExactVectorSearch](../assimalign-cohesion-database-indexing/exact-vector-search.md).
The model APIs that accept typed values report the following diagnostics.

| Model | Refusal |
| --- | --- |
| SQL | `CS05057` for a vector parameter, typed catalog column, or function or cast signature. An unregistered `VECTOR` column type name gives `CS02010`. |
| Documents | `CD02008` for a vector parameter, function type or index predicate constant. |
| Graph | `CG03003` for a vector parameter (including one nested in a list or map), property, index lookup or type declaration. A callback returning a vector gives `CG05021`. |
| KeyValuePair | `CV02017` for a vector command parameter, function argument or declared function type. A callback returning a vector in violation of its declared result type gives `CV02016`. |

A direct [GraphStore](../assimalign-cohesion-database-graph/graph-store.md) call with a vector
property or lookup key throws `ArgumentException` with `CG03003` in `Data["Code"]`.

## Related reference

[Assembly](index.md) · [Design](design.md) · [VectorDistance](../assimalign-cohesion-database-indexing/vector-distance.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types/src/DatabaseVector.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types/src/DatabaseType.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types/src/DatabaseTypeInfo.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types/src/DatabaseKeyWriter.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types/src/DatabaseKeyReader.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types/docs/DESIGN.md`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Sql/docs/DESIGN.md`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/ParameterBindingTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/docs/DESIGN.md`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.KeyValuePair/tests/KeyValueVectorRefusalTests.cs`.
