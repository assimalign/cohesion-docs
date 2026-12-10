# DocumentDatabaseSession

Executes OQL statements and typed requests against one Documents database.

Namespace: `Assimalign.Cohesion.Database.Documents`.

## Signature

```csharp
public sealed class DocumentDatabaseSession : DatabaseLanguageSession<DocumentQueryRequest>
{
    public new DocumentDatabase Database { get; }
    public new DocumentDatabaseTransaction? CurrentTransaction { get; }
    public new ValueTask<DocumentDatabaseTransaction> BeginTransactionAsync(
        CancellationToken cancellationToken = default);
    public new ValueTask<DocumentDatabaseTransaction> BeginTransactionAsync(
        IsolationLevel isolationLevel, CancellationToken cancellationToken = default);
    public ValueTask<DocumentCollection> CreateCollectionAsync(string name,
        CancellationToken cancellationToken = default);
    public ValueTask<DocumentCollection> GetCollectionAsync(string name,
        CancellationToken cancellationToken = default);
    public ValueTask DropCollectionAsync(string name, CancellationToken cancellationToken = default);
    public IAsyncEnumerable<DocumentCollection> GetCollectionsAsync(
        CancellationToken cancellationToken = default);
}
```

The session inherits text and typed `ExecuteAsync` overloads. The text overload takes the OQL
statement, optional named parameters and an optional cancellation token.

## Behavior and exceptions

- **Session state** — `Database` is the database this session uses. `CurrentTransaction` is null
  when no explicit transaction is open and includes an aborted transaction until it ends.
- **Transactions** — `BeginTransactionAsync` starts an explicit transaction with snapshot isolation
  by default. The overload accepts `IsolationLevel.Snapshot` or `IsolationLevel.ReadCommitted`.
- **Collection access** — `CreateCollectionAsync` creates a collection and `GetCollectionAsync`
  opens an existing one. Both return a collection bound to the session.
- **Collection removal** — `DropCollectionAsync` drops the collection, its documents and its
  indexes.
- **Collection enumeration** — `GetCollectionsAsync` yields session-bound collections in ordinal
  name order when enumeration starts.

A session executes [MERGE](../../../../database/document/language/statements/merge.md) against the statement snapshot.
It stages actions and any requested RETURNING images before applying changes. A failed mutation
rolls back its document and index writes. In an explicit transaction, the failure also aborts the
transaction. [Window queries](../../../../database/document/language/statements/select.md#windows) use statement memory
and work budgets. EXPLAIN binds the statement and returns its plan without executing it.

## Example

With an open Documents session, this query reads an inline source and uses its complete ordered
partition before producing the requested page.

```csharp
using System.Threading.Tasks;

using Assimalign.Cohesion.Database.Documents;
using Assimalign.Cohesion.Database.Execution;

static ValueTask<DatabaseResult> QueryAsync(DocumentDatabaseSession session)
{
    return session.ExecuteAsync(
        "SELECT DISTINCT SUM(x) OVER (ORDER BY x) AS v FROM [2,1,1,3] AS x " +
        "ORDER BY v DESC LIMIT 1 OFFSET 1");
}
```

## Related reference

[Statement budgets](document-database-engine-options.md) · [Assembly](index.md)

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/DocumentDatabaseSession.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentFrameStageTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/tests/DocumentMergeAtomicityTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database/src/DatabaseLanguageSession.cs`.
