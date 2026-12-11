# Database

Database supplies shared kernels, model engines, hosting, clients, and managed-resource integration.

> **Status:** Partial. Package-level pages distinguish implemented behavior from deferred surfaces.

The multi-model OLTP database engine family for Cohesion: five independent database engines —
**SQL**, **Documents**, **Graph**, **Blob**, and **KeyValuePair** — sharing one durable kernel
(storage, write-ahead logging, transactions, indexing). A hosted database is an ordinary
customer-owned `Sdk.Database` executable whose `Program.cs` composes its engines, code-first schema,
servers, and provisioning.

The old application model's Database integration, `Database.Hosting.ApplicationModel`, was removed
in cohesion #1869. Database adopts the resource-provider design once it is in main.

## Packages

The six model projects include their Catalog and Storage components. The five empty model Security
projects are retired. Public component types retain their namespaces. The Blob catalog is internal.
The five Protocol packages own 52 moved public wire types under new namespaces. See the
[migration guide](../../../database/model-project-migration.md).

| Package | Role | Shared-framework delivery |
|---|---|---|
| [`Assimalign.Cohesion.Database`](assimalign-cohesion-database/index.md) | `Root` | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Blob`](assimalign-cohesion-database-blob/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Blob.Protocol`](assimalign-cohesion-database-blob-protocol/index.md) | Wire contracts | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Blob.Client`](assimalign-cohesion-database-blob-client/index.md) | Client | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Cache`](assimalign-cohesion-database-cache/index.md) | Feature library | Not listed in this framework |
| [`Assimalign.Cohesion.Database.Cache.Client`](assimalign-cohesion-database-cache-client/index.md) | Client | Separate package; not in this framework |
| [`Assimalign.Cohesion.Database.Cache.Language`](assimalign-cohesion-database-cache-language/index.md) | Feature library | Not listed in this framework |
| [`Assimalign.Cohesion.Database.Client`](assimalign-cohesion-database-client/index.md) | Client | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Documents`](assimalign-cohesion-database-documents/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Documents.Protocol`](assimalign-cohesion-database-documents-protocol/index.md) | Wire contracts | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Documents.Client`](assimalign-cohesion-database-documents-client/index.md) | Client | Separate package; not in this framework |
| [`Assimalign.Cohesion.Database.Documents.Language`](assimalign-cohesion-database-documents-language/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Embedded`](assimalign-cohesion-database-embedded/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Execution`](assimalign-cohesion-database-execution/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Graph`](assimalign-cohesion-database-graph/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Graph.Protocol`](assimalign-cohesion-database-graph-protocol/index.md) | Wire contracts | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Graph.Client`](assimalign-cohesion-database-graph-client/index.md) | Client | Separate package; not in this framework |
| [`Assimalign.Cohesion.Database.Graph.Language`](assimalign-cohesion-database-graph-language/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Hosting`](assimalign-cohesion-database-hosting/index.md) | Hosting | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Indexing`](assimalign-cohesion-database-indexing/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.KeyValuePair`](assimalign-cohesion-database-keyvaluepair/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.KeyValuePair.Protocol`](assimalign-cohesion-database-keyvaluepair-protocol/index.md) | Wire contracts | Public reference and runtime |
| [`Assimalign.Cohesion.Database.KeyValuePair.Client`](assimalign-cohesion-database-keyvaluepair-client/index.md) | Client | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Language`](assimalign-cohesion-database-language/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Memory`](assimalign-cohesion-database-memory/index.md) | Feature library | Not listed in this framework |
| [`Assimalign.Cohesion.Database.Protocol`](assimalign-cohesion-database-protocol/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Security`](assimalign-cohesion-database-security/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Sql`](assimalign-cohesion-database-sql/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Sql.Protocol`](assimalign-cohesion-database-sql-protocol/index.md) | Wire contracts | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Sql.Client`](assimalign-cohesion-database-sql-client/index.md) | Client | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Sql.Language`](assimalign-cohesion-database-sql-language/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Sql.Schema`](assimalign-cohesion-database-sql-schema/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Tcp`](assimalign-cohesion-database-tcp/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Storage`](assimalign-cohesion-database-storage/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Testing`](assimalign-cohesion-database-testing/index.md) | Testing | Not listed in this framework |
| [`Assimalign.Cohesion.Database.Transactions`](assimalign-cohesion-database-transactions/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Types`](assimalign-cohesion-database-types/index.md) | Feature library | Public reference and runtime |
| [`Assimalign.Cohesion.Database.Types.Text`](assimalign-cohesion-database-types-text/index.md) | Feature library | Public reference and runtime |

[Database.Types.Text](assimalign-cohesion-database-types-text/index.md) provides analyzers, immutable text vectors and queries,
and per-vector matching and ranking. The Refs and Runtime packs carry the PostgreSQL and Snowball
licenses under `licenses/Database.Types.Text/`.

## Architecture

The area root rolls up model-neutral child roots for types, language, storage, transactions,
execution, indexing, protocol, security, and text analysis. Model-specific concepts belong in
the SQL, Documents, Graph, Blob, and KeyValuePair families. The same engines support direct
in-process use and hosted operation; `Database.Embedded` composes engines without a
wire server. This architectural capability does not imply that every other resource already
uses an embedded engine.

## Dependency boundary

The single runtime module is `Assimalign.Cohesion.Database.Hosting`. Roots and feature libraries do
not depend on the hosting family or on `Assimalign.Cohesion.Hosting` and its child libraries.
Feature registration composes against the root contracts. The exact runtime may reference any
same-area library except the area's `Testing`, `ApplicationModel`, and
`ApplicationModel.Orchestration` packages, the framework producers, and harnesses, and its resolved
closure may carry neither of the two ApplicationModel packages (owner decision 2026-10-09);
integrations may not reference the exact runtime. The declarative application model remains separate
from the runtime. See the
[resource dependency rules](../index.md#dependency-rules) .

The hosting family in this area contains `Assimalign.Cohesion.Database.Hosting`.

## Framework and SDK

`Assimalign.Cohesion.Sdk.Database` delivers the `Assimalign.Cohesion.App.Database` family. Its
producers, `Assimalign.Cohesion.Database.Refs` and `Assimalign.Cohesion.Database.Runtime`, declare
`CohesionFrameworkName` and import `libraries/App/Assimalign.Cohesion.App.props`. The public and
private assembly inventory is hand-curated in the Runtime producer's `Directory.Build.props`, which
the Refs producer imports. `CohesionFrameworkAssembly` entries appear in the reference and runtime
packs; `CohesionFrameworkPrivateAssembly` entries appear only at runtime.

The SDK also references the [App hosting kernel](../../libraries/app/index.md). Its public
reference and runtime packs supply `Assimalign.Cohesion.Connections.StreamAbort`,
`Assimalign.Cohesion.Connections.StreamLimits`, `Assimalign.Cohesion.Connections.Tls`, and
`Assimalign.Cohesion.Logging.EventSource`; these assemblies are supplied by App alongside the area
inventory below.

| Public reference-pack assembly |
|---|
| `Assimalign.Cohesion.App.Database` |
| `Assimalign.Cohesion.Database` |
| `Assimalign.Cohesion.Database.Types` |
| `Assimalign.Cohesion.Database.Types.Text` |
| `Assimalign.Cohesion.Database.Language` |
| `Assimalign.Cohesion.Database.Storage` |
| `Assimalign.Cohesion.Database.Transactions` |
| `Assimalign.Cohesion.Database.Indexing` |
| `Assimalign.Cohesion.Database.Execution` |
| `Assimalign.Cohesion.Database.Protocol` |
| `Assimalign.Cohesion.Database.Security` |
| `Assimalign.Cohesion.Database.Client` |
| `Assimalign.Cohesion.Database.Embedded` |
| `Assimalign.Cohesion.Database.Hosting` |
| `Assimalign.Cohesion.Database.Sql` |
| `Assimalign.Cohesion.Database.Sql.Protocol` |
| `Assimalign.Cohesion.Database.Tcp` |
| `Assimalign.Cohesion.Database.Sql.Language` |
| `Assimalign.Cohesion.Database.Sql.Schema` |
| `Assimalign.Cohesion.Database.Sql.Client` |
| `Assimalign.Cohesion.Database.KeyValuePair` |
| `Assimalign.Cohesion.Database.KeyValuePair.Protocol` |
| `Assimalign.Cohesion.Database.KeyValuePair.Client` |
| `Assimalign.Cohesion.Database.Blob` |
| `Assimalign.Cohesion.Database.Blob.Protocol` |
| `Assimalign.Cohesion.Database.Blob.Client` |
| `Assimalign.Cohesion.Database.Documents` |
| `Assimalign.Cohesion.Database.Documents.Protocol` |
| `Assimalign.Cohesion.Database.Documents.Language` |
| `Assimalign.Cohesion.Database.Graph` |
| `Assimalign.Cohesion.Database.Graph.Protocol` |
| `Assimalign.Cohesion.Database.Graph.Language` |

| Private runtime assembly |
|---|
| `Assimalign.Cohesion.Web` |
| `Assimalign.Cohesion.Web.Hosting` |
| `Assimalign.Cohesion.Web.Health` |
| `Assimalign.Cohesion.Web.Routing` |
| `Assimalign.Cohesion.Web.Server` |
| `Assimalign.Cohesion.Http` |
| `Assimalign.Cohesion.Http.Connections` |
| `Assimalign.Cohesion.Http.ExtendedConnect` |
| `Assimalign.Cohesion.Http.Forwarded` |
| `Assimalign.Cohesion.Http.ProtocolUpgrade` |
| `Assimalign.Cohesion.Http.RequestLimits` |
| `Assimalign.Cohesion.Connections.Tcp` |
| `Assimalign.Cohesion.Connections.Quic` |
| `Assimalign.Cohesion.Connections.Security` |
| `Assimalign.Cohesion.IdentityModel` |
| `Assimalign.Cohesion.IdentityModel.Token` |
| `Assimalign.Cohesion.IdentityModel.Token.JsonWebToken` |

The Cache, Documents and Graph client packages are excluded from the area shared framework.
`Database.Client`, `Database.Blob.Client`,
`Database.KeyValuePair.Client` and `Database.Sql.Client` are public reference and runtime
assemblies. The package delivery table distinguishes assemblies present in the source tree from
those included by the current framework inventory.

## Related documentation

- **Product** — [Database](../../../database/index.md).
- **SDK** — [`Assimalign.Cohesion.Sdk.Database`](../../sdks/sdk-database/index.md).
- **Parent** — [Resources](../index.md).

## Retired package entries

These entries record packages removed from the database surface.

- [Blob.Replication](assimalign-cohesion-database-blob-replication/index.md)
- [Documents.Replication](assimalign-cohesion-database-documents-replication/index.md)
- [Graph.Replication](assimalign-cohesion-database-graph-replication/index.md)
- [KeyValuePair.Replication](assimalign-cohesion-database-keyvaluepair-replication/index.md)
- [Sql.Replication](assimalign-cohesion-database-sql-replication/index.md)
- [Replication](assimalign-cohesion-database-replication/index.md)
- [Governance](assimalign-cohesion-database-governance/index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Types.Text/src/TextQuery.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Runtime/src/Assimalign.Cohesion.Database.Runtime.csproj`.
- **Primary source** — `cohesion/resources/Database/README.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Hosting/docs/OVERVIEW.md`.
- **Source** — `cohesion/.claude/rules/resource-areas.md`.
- **Source** — `cohesion/libraries/App/Assimalign.Cohesion.App.props`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Refs/src/Assimalign.Cohesion.Database.Refs.csproj` and `cohesion/resources/Database/Assimalign.Cohesion.Database.Runtime/Directory.Build.props`.
- **Architecture source** — `cohesion/docs/resources/Database/DESIGN.md`.
