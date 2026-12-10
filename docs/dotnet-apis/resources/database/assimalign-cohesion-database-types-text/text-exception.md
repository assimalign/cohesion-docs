# TextException

Carries a text analysis, query or ranking condition and its optional input location.

Namespace: `Assimalign.Cohesion.Database.Types.Text`.

## Signature

```csharp
using System;

public sealed class TextException : Exception
{
    public TextErrorCode Code { get; }
    public int? Position { get; }
}
```

## Behavior and exceptions

Read `Code` to identify the [Text condition](text-error-code.md). `Position` is a zero-based
UTF-16 offset when the reader can locate the failure in the query string. For example, parsing
`cat & | dog` reports `QuerySyntax` at offset 6. Failures without an input location, including
invalid ranking weights, leave `Position` null. The assembly constructs the exception internally.
Standard argument failures use argument exceptions.

## Related reference

[Assembly](index.md) · [Design](design.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/Exceptions/TextException.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/tests/TextQueryParserTests.cs`.
