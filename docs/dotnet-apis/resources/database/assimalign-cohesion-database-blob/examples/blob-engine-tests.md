# Blob Engine Tests

This example exercises `Assimalign.Cohesion.Database.Blob` through its co-located test source.

> **Status:** Partial.

The transaction example uses two sessions on the same database. The writer replaces a blob
inside a transaction. The reader sees the committed version throughout the transaction.

## Behavior exercised

- **Streaming and transactions** — Closing an upload completes its content. An explicit
  transaction publishes the replacement on commit and restores the previous version on rollback.
- **Readers** — The tests cover snapshot and read-committed isolation, stale writers and a
  read stream that keeps an older version available after deletion.
- **Containers and engine lifetime** — The tests cover schema-owned container drop refusal,
  transactional drops, stale handles and reopening a file-backed database.

## Source example

```csharp
using System;

using Assimalign.Cohesion.Database.Blob;

await using var engine = BlobDatabaseEngine.Create("blob-engine", new BlobDatabaseEngineOptions());
var database = await engine.CreateDatabaseAsync("test");
await using var writer = await database.CreateSessionAsync();
var files = await writer.CreateContainerAsync("files");
await using (var upload = await files.OpenWriteAsync("item"))
{
    await upload.WriteAsync("old"u8.ToArray());
}

await using var reader = await database.CreateSessionAsync();
var committed = await reader.GetContainerAsync("files");
await using (var transaction = await writer.BeginTransactionAsync())
{
    await using (var upload = await files.OpenWriteAsync("item"))
    {
        await upload.WriteAsync(new byte[30_000]);
    }

    Console.WriteLine((await files.GetPropertiesAsync("item"))?.Length);     // 30000
    Console.WriteLine((await committed.GetPropertiesAsync("item"))?.Length); // 3
    await transaction.RollbackAsync();
}

Console.WriteLine((await files.GetPropertiesAsync("item"))?.Length); // 3
```

[All examples](index.md) · [Assembly overview](../index.md)

## Sources

- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Blob/tests/BlobEngineTests.cs`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Blob/tests/Assimalign.Cohesion.Database.Blob.Tests.csproj`.
