---
title: "Infino tradeoffs: where it fits and where it doesn't"
description: What Infino trades away for fast, cheap retrieval on object storage, why each tradeoff exists, and what to do when one of them matters for your workload.
icon: "scale-balanced"
---

**Infino is a retrieval engine, not a transactional database.** It runs BM25
full-text, vector, and SQL queries over one copy of your data, stored as
standard Parquet in object storage. It optimizes for query speed per dollar on
that storage. Every tradeoff below follows from that choice, and each one comes
with the reason it exists and what to do if it matters for you.

## Where Infino fits

| Your workload | Fit |
| --- | --- |
| Large corpora that mostly sit cold but must stay searchable | Strong |
| Hybrid search (keyword + vector) with SQL filters, for RAG or agents | Strong |
| Read-heavy, append-mostly data: documents, logs, events, agent context | Strong |
| Data you want readable by other Parquet tools (DuckDB, Spark, Polars) | Strong |
| High-rate row updates, multi-row transactions (OLTP) | Use an OLTP database |
| Many independent writers hitting one table at once | Fits, commits publish one at a time, see below |
| One-shot queries over data nothing has touched before | Expect an object-store round trip on first touch |

## What you get

- **Fast warm queries.** On a 1-million-document index, a warm single-term
  BM25 query returns in the **microsecond range**. Once a query's byte ranges
  are cached, search runs from local memory.
- **Three query modes over one copy.** BM25, vector search, and SQL run over the
  same rows, and the search functions compose into SQL plans. There is no
  second system to keep in sync and no client-side result stitching.
- **Flat storage economics.** Data lives in object storage at object-storage
  prices, as standard Parquet, with no replication factor multiplying the
  footprint and no always-on storage tier to pay for between queries.
- **Two ways to run it.** Embed it as a library in your own process, with no
  cluster to operate, or use [Infino Cloud](/cloud) as a hosted service.

## The tradeoffs, and why

### Append-only writes, not a transactional database

**The trade.** Tables are append-only and time-ordered. An update is a delete
plus an insert, through tombstones. There are no cross-table transactions.

**Why.** Every commit is an immutable Parquet snapshot. That is what lets
readers never block, lets any Parquet reader open the data, and keeps storage
on cheap object storage instead of a mutable disk tier.

**If it matters.** Keep row-level, high-rate mutations in your OLTP database
(Postgres, MySQL) and index the data you retrieve over in Infino. Occasional
updates and deletes are fine; constant in-place mutation is the wrong workload.

### Commits publish one at a time

**The trade.** Appends, updates and deletes from any number of threads and
processes build their files side by side, but each commit is one atomic swap of
the table's manifest, so commits to a table publish one at a time. A commit
that loses the swap re-stacks its files on the newer manifest and retries,
without rebuilding them. Only a schema change that renames, drops or retypes a
column takes the table exclusively. Readers are unbounded and never blocked.

**Why.** An atomic manifest swap makes each commit a consistent snapshot with no
coordination service, no lock service and no write locks for readers. See
[How do concurrent writes work?](/faq#how-do-concurrent-writes-work).

**If it matters.** Batch writes, a document or a folder per commit rather than a
row per commit, so commits do not queue behind each other. Split data into one
table per tenant or per source when writers are independent. Bulk ingest is
parallel inside one write (about 470K docs/s with parallel index builders on a
1M-document load).

### First-touch latency on object storage

**The trade.** The first query to touch a file pays an object-store round trip,
typically hundreds of milliseconds, before its bytes are cached.

**Why.** Data lives in object storage rather than on always-on local disks. That
is the source of the storage cost advantage. Infino prunes aggressively so a
first query fetches only the byte ranges it needs, not whole files.

**If it matters.** Warm and repeated queries do not pay the round trip. For
latency-sensitive paths, run a warm-up query against the tables you serve. If your
workload is mostly one-shot queries over never-touched data, weigh this cost.

### Ingest is solid, not the headline

**The trade.** A 1M-document index builds in a couple of seconds in memory, but
ingest throughput is not where Infino leads. Query latency is.

**If it matters.** For write-dominated workloads where you rarely query, a
system tuned for ingest may serve you better.

### Indexes live inside the Parquet file

**The trade.** Infino's BM25 and vector indexes are stored inside each Parquet
file. Other tools can read the file as plain Parquet, but if a tool that does
not know about the indexes rewrites the file, the rewritten copy has no
indexes.

**Why.** Keeping data and indexes in one file means one artifact to store, copy,
and version, with no separate index store to drift out of sync.

**If it matters.** Read Infino files freely with DuckDB, Spark, Polars, or any
Parquet reader. Write through Infino. If you rewrite data with another tool,
re-ingest it through Infino to rebuild the indexes.

### No SQL wire protocol

**The trade.** The engine is embedded: you call it as a library from your own
code in Rust, Python, or Node.js, and external SQL clients (a Postgres or JDBC
client, say) cannot attach to it.

**If it matters.** Network access is through [Infino Cloud](/cloud), over its
own HTTPS API rather than a database wire protocol. You can also wrap the
library in your own service.

### Linux and macOS only

**The trade.** There are no Windows builds today. The core uses Unix-only APIs.

**If it matters.** Use WSL2 on Windows, or use [Infino Cloud](/cloud).

### Breaking changes need a major version

**The trade.** Infino follows semver from 1.0. A breaking change bumps the major
version (`1.x` to `2.0`), so minor and patch upgrades are safe to take, and a
major upgrade can need code changes.

**What protects you.** The crate's public surface is pinned in
`public-api.txt`, and each crate release is checked for breaking changes before
it ships. Pin a major version in production.

## Numbers

The full performance picture (warm vs. cold, ingest throughput, index size, and
the hardware it was recorded on) lives in
[`benches/README.md`](https://github.com/infino-ai/infino/blob/main/benches/README.md).

## See also

- [Object-storage-native retrieval](/core-concepts#object-storage-native-retrieval):
  the model behind these tradeoffs.
- [Infino Cloud limits](/cloud/limits): quotas and limits for the hosted service.
- [Architecture overview](https://github.com/infino-ai/infino/blob/main/docs/architecture/overview.md): where Infino fits best.
