# KeyValueArguments

Borrowed stack-only arguments for one callback.

Namespace: `Assimalign.Cohesion.Database.KeyValuePair`.

## Signature

```csharp
public readonly ref struct KeyValueArguments
{
    public KeyValueArguments(ReadOnlySpan<object?> values, KeyValueFunctionContext context = default);
    public int Count { get; }
    public KeyValueFunctionContext Context { get; }
    public object? this[int index] { get; }
    public bool IsNull(int index);
    public T Get<T>(int index);
    public ReadOnlyMemory<byte> GetBinary(int index);
}
```

## Behavior and exceptions

Values and context are borrowed for the call only; do not retain or mutate them. Ordinals
are zero-based; out-of-range access throws IndexOutOfRangeException. Reading a vector argument
or requesting `Get<DatabaseVector>` raises `DatabaseException` with `CV02017`. Other unsupported
requested types throw NotSupportedException. A mismatched primitive value throws InvalidCastException.
Binary indexer values are ReadOnlyMemory<byte>; Get<byte[]> returns a defensive copy.

## Example

```csharp
var arguments = new KeyValueArguments(new object?[] { 42L });
Console.WriteLine(arguments.Get<long>(0)); // 42
```

## Related reference

[Assembly](index.md) · [KeyValueFunction](key-value-function.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.KeyValuePair/src/Functions/KeyValueArguments.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.KeyValuePair/tests/KeyValueFunctionTests.cs`.
