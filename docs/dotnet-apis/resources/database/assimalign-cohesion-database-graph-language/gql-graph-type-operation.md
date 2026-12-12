# GqlGraphTypeOperation

Identifies a declaration or mode operation on the current graph type.

Namespace: `Assimalign.Cohesion.Database.Graph.Language`.

## Signature

```csharp
public enum GqlGraphTypeOperation { Set, Add, Alter, Drop, Close, Open }
```

## Behavior and exceptions

`Set` replaces the complete type. `Add` requires new names, `Alter` replaces complete existing
declarations and `Drop` removes selected names. Empty Add/Alter/Drop bodies without a mode
suffix preserve the current state. Schema admission validates names and references with `CG03011`.

`Close` requests `ALTER CURRENT GRAPH TYPE CLOSED`. Closing an absent type gives `CG03011`.
The engine checks existing nodes and edges and reports `CG03010` for a violation before
publishing the mode. `Open` requests `ALTER CURRENT GRAPH TYPE OPEN` and requires no data scan.
See [GraphTypeMode](../assimalign-cohesion-database-graph/graph-type-mode.md).

See [current graph-type syntax](../../../../database/graph/language/statements/index.md#current-graph-type)
for command semantics, aliases, supported scalar types and refusals.

## Related reference

[Assembly](index.md) · [GqlSchemaCommand](gql-schema-command.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlGraphTypeCommand.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/tests/GqlGraphTypeParserTests.cs`.
