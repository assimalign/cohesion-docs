# Assimalign.Cohesion.Database.Security

`DatabaseAuthenticator` verifies a connection's claimed principal during the wire-protocol handshake.

> **Status:** Partial.

## Reference pages

- **[Design](design.md)** — Dependency boundaries and implementation decisions.
- **[Examples](examples/index.md)** — Source-backed usage and expected behavior.

The shared contract authenticates connections for engine wire servers. Model-specific
security features (SQL grants, document-collection ACLs, …) belong to each engine assembly. The empty model Security satellites have been removed.

## Scope

- **Authentication** — `DatabaseAuthenticator` verifies the principal a client
  claims during the wire-protocol handshake, given whatever evidence bytes the
  client's authentication response carries. `DatabaseAuthenticator.AllowAll` is
  the built-in trust-everything implementation (MVP/development posture).

## Dependencies

None — a leaf contract project.

## Consumers

Each engine’s wire server invokes `DatabaseAuthenticator` during its session handshake.

See [DESIGN.md](design.md) for the seam decisions and the MVP posture.

[Parent: Database](../index.md)

## Sources

- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Security/docs/OVERVIEW.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Security/src/Assimalign.Cohesion.Database.Security.csproj`.
