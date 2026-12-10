# Assimalign.Cohesion.Database.Storage

The physical storage kernel of the Cohesion Data Platform: fixed-size pages, a buffer pool with pin-counted caching, slotted-page record layout, a free-space map, and the journal (write-ahead log) that provides durability.

> **Status:** Partial. Ordinal seeks require equal-width records.

## Reference pages

- **[Storage](storage.md)** — Physical brackets, index-owner counts and bounded owner enumeration.
- **[Page](page.md)** — Bounded caller-memory spans and reserved overflow geometry.
- **[StorageTransactionException](storage-transaction-exception.md)** — Machine-readable foreign-storage refusal.
- **[StorageTransactionErrorCode](storage-transaction-error-code.md)** — Unspecified and ForeignStorage reasons.
- **[StorageTempSpace](storage-temp-space.md)** — Dedicated temporary directory and engine quota.
- **[StorageTempStatement](storage-temp-statement.md)** — Statement quota and run lifetime.
- **[StorageTempRun](storage-temp-run.md)** — Append records and open sealed or prefix readers.
- **[StorageTempRunReader](storage-temp-run-reader.md)** — Read into caller memory or seek by boundary or fixed-width ordinal.
- **[StorageTempSorter](storage-temp-sorter.md)** — Stable sorting over encoded keys.
- **[StorageTempSortReader](storage-temp-sort-reader.md)** — Streaming final merge and borrowed values.
- **[StorageTempPartitions](storage-temp-partitions.md)** — Bounded hash partition files.
- **[StorageTempException](storage-temp-exception.md)** — CK05001–CK05006 temporary refusals.

- **[Design](design.md)** — Dependency boundaries and implementation decisions.
- **[StorageJournal](storage-journal.md)** — Concurrent appends, durability prefixes and owned sequential payloads.
- **[StoragePageLatch](storage-page-latch.md)** — Shared/exclusive structure holds and cancellable read acquisition.
- **[StorageCorruptionException](storage-corruption-exception.md)** — CK06003, page context and wrapped-cause discovery.
- **[Examples](examples/index.md)** — Source-backed usage and expected behavior.

The physical storage kernel of the Cohesion Data Platform: fixed-size pages, a buffer pool with
pin-counted caching, slotted-page record layout, a free-space map, and the journal (write-ahead log)
that provides durability. Every database model (SQL, Documents, Graph, Blob, KeyValuePair) composes
this project for its on-disk representation. Model-specific layouts live in the `src/Storage/`
components of their engine assemblies, with their existing namespaces.

## Scope

- **Disposable query storage** — Quotas, free-space admission, checked runs, sorting and hash
  partitions. Eligible SQL root ORDER BY and ordered DISTINCT use it, including CTAS source
  sorts, hash aggregation/DISTINCT and eligible hash joins. Temporary failures keep durable databases online.
- **Pages** — 8 KiB `Page` unit with a 96-byte header (id, LSN, CRC-32C checksum, type,
  flags, slot bookkeeping), `SlottedPage` variable-length record layout, `PageSlot`
  directory entries.
- **Buffer pool** — Internal pin/unpin caching over a `StorageStream`;
  checksum stamped on write-back, verified on load.
- **Page management** — transactional allocation through `Storage.AllocatePageForWrite`, retrieval/flush
  through `StoragePageManager`; raw AllocatePage/FreePage are internal;
  `StorageFreeSpaceMap` allocation tracking, rebuilt from verified page bytes on open.
  Write touches recheck the allocation generation captured at kernel lookup; a free/reuse race
  refuses or skips the stale page, including same-owner reuse. Owner release returns pages actually
  released, so a short batch alone does not prove completion. See [page reuse](design.md#transactional-owner-release).
- **Records** — `Storage` abstract base with insert/read/update/delete over slotted
  pages and `StorageUnitIterator` full scans.
- **Journal** — [StorageJournal](storage-journal.md) write-ahead logging with begin/commit/rollback
  markers, CRC-protected frames, and recovery replay of committed operations.
- **File set** — each storage instance owns three streams: data (`.dat`), journal
  (`.log`), and backup (`.bak`), wrapped by `StorageStream`.

Storage format 4 requires entirely zero Free pages and checksummed Reclaimed pages. Nonzero
pooled pages never bypass checksum verification; raw CRC zero is escaped as `0xFFFFFFFF`.
There is no upgrade path from older formats. See [format and recovery](design.md#storage-format-4)
and [checkpoint anchors](design.md#checkpoints) for power-interruption handling. Readers can
begin, pin cached pages and end during checkpoint flush I/O; writers still wait through the
checkpoint. The latency probe is opt-in with COHESION_DB_PROBES=1 and sets no timing threshold.

Page-0 reads can recover from either 4 KiB half only with verified journal coverage after a read
error. Each accepted fallback emits HeaderReadFallback (Warning 18). Missing coverage refuses
open as I/O; a damaged readable survivor with no valid slot is CK06003. See
[recovery](design.md#page-0-and-alternating-headers) and [EventSource](design.md#storage-eventsource).

## Dependencies

This kernel references FileSystem and FileSystem.Physical. Consumers include Database.Transactions
(WAL binding), Database.Indexing (index pages), and the Storage components inside model engines.

## Usage

Models derive a thin facade from `Storage` (see the `Sql.Storage` namespace in `Assimalign.Cohesion.Database.Sql` for the
canonical example):

See the [source-backed usage examples](examples/index.md).

See [DESIGN.md](design.md) for the architecture and the decisions behind it.

## Large streamed records

Model packages can chain records larger than a page while retaining the shared kernel. Deleting a
record releases its page transactionally once its last live slot disappears.
[StorageJournal.ReadSequential](storage-journal.md#sequential-reads-and-payload-ownership) streams
records with owned payloads. Storage recovery uses an internal borrowed reader and combines
checksum verification, commit classification and page planning during initialization, followed by
ordered replay. ReadAll returns a materialized snapshot. Appends can proceed during a durable
flush; failed writes/fsync still take the database offline. See [design](design.md) for replay and reclamation.

## Project references

| Reference | Kind |
|---|---|
| `Assimalign.Cohesion.FileSystem` | `CohesionProjectReference` |
| `Assimalign.Cohesion.FileSystem.Physical` | `CohesionProjectReference` |

[Parent: Database](../index.md)

The Storage base also exposes [HasPendingCommits and DirtyPageCount](design.md#maintenance-scheduling-hints)
for constant-time, I/O-free maintenance due checks. They are advisory and add no format change.

## Sealed stream adapter

[StorageStream](storage-stream.md) retains its I/O and ownership contracts and is sealed.

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/src/StorageTempRun.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/src/StorageTempRunReader.cs`.
- **Primary source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/docs/OVERVIEW.md`.
- **Source** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Storage/src/Assimalign.Cohesion.Database.Storage.csproj`.
