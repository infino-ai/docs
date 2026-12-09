---
title: "Infino FAQ: servers, durability, search, and embeddings"
description: Operational and usage answers for evaluating and building on Infino, covering servers, durability, concurrency, embeddings, search, languages, and more.
icon: "circle-question"
---

Operational and architecture answers for evaluating Infino. Each answer is
short; follow the link for the canonical detail.

## Does Infino need a server?

No. Infino runs inside your application as a library. You add it (`cargo add infino`,
`pip install infino`, or the npm package) and open a connection to a storage root from
your own code; the engine, including SQL (DataFusion under the hood), runs in your
process. The embedded engine has no wire protocol, so external SQL clients
can't attach to it; SQL is reached through the connection's `query_sql`. To reach
Infino over the network instead, [Infino Cloud](/cloud) serves the same operations
over HTTPS. See
[Opening Infino](https://github.com/infino-ai/infino/blob/main/docs/architecture/overview.md#opening-infino).

## Is Infino a database?

Not in the transactional sense. Infino is a retrieval engine for search and analytics
over data you keep as Parquet, not an OLTP database for transactions or row-level updates.
Use it to search and retrieve alongside whatever system owns your writes.

## Is Infino a vector database?

It does what a vector database does, semantic nearest-neighbor search over your
embeddings, without being a separate store you run. Vector search is one mode among
full-text, hybrid, and SQL over a single copy of your data, and you bring your own
embeddings.

## Is Infino a search engine?

It gives you ranked full-text (BM25) search without a standalone cluster. The inverted
index is embedded in your Parquet files on object storage, and queries run inside your
application.

## When should I use Infino, and when not?

Use it for RAG and agent retrieval that wants hybrid (keyword plus semantic) relevance
over one store, for large mostly-cold corpora that must stay searchable, and to add search
and vector over Parquet you already have. It is not a system of record: transactional,
write-heavy workloads belong in an OLTP database. See [Tradeoffs](/tradeoffs) for the full
envelope.

## How does Infino compare to search engines and vector databases?

Instead of running a search cluster, a vector database, and an analytics store as three
systems with three copies of your data, Infino runs full-text, vector, and SQL over one
copy of standard Parquet on object storage. For a capability-by-capability comparison
against search engines, vector databases, lakehouse tables, and warehouses, see
[how Infino compares](https://infino.ai/vs).

## How do concurrent writes work?

**Appends, updates and deletes to a table run side by side, from any number of
threads and processes, and publish one at a time.** An append that adds a column
runs beside the others too; only a schema change that renames, drops or retypes a
column takes the table exclusively, waiting for the writes in flight. Each write is
staged and made durable by a single atomic commit. Nothing is
persisted until the commit succeeds, and a reader sees either the pre-commit or
the post-commit state, never a partial one. Across processes the commit is
guarded: the pointer to the current manifest is swapped only if it hasn't moved,
so a writer working from a stale manifest can't overwrite another's commit. A
publish that loses the race re-stacks its superfiles on the winner's manifest,
without rebuilding them, and retries with backoff. Losing to a writer that
published costs no retry budget, so a write fails with a contention error only
when the table stops making progress.
See [Write](https://github.com/infino-ai/infino/blob/main/docs/architecture/supertable.md#write),
[Commit pipeline](https://github.com/infino-ai/infino/blob/main/docs/architecture/supertable.md#commit-pipeline), and
[Concurrency](https://github.com/infino-ai/infino/blob/main/docs/architecture/supertable.md#concurrency).

## How fresh are reads? What is the consistency model?

**Snapshot isolation.** Each read runs against one manifest and never observes a
partially applied commit; publication is atomic, so a read returns the table as of
that snapshot. By default a reader checks for a newer manifest at most once a
second, so a commit from another process becomes visible within about a second,
and a commit from the same process is visible at once. Read freshness under concurrent
writers is governed by the table's configured consistency policy and applied by
the engine on every read; callers never refresh by hand. See
[Manifest](https://github.com/infino-ai/infino/blob/main/docs/architecture/supertable.md#manifest) and
[Lifecycle](https://github.com/infino-ai/infino/blob/main/docs/architecture/supertable.md#lifecycle).

## How do multiple processes or hosts share a table?

Through storage, not a coordinator. For a persistent table the backend holds the
superfiles, the manifest, and a **pointer to the current manifest**. A commit
writes the new superfiles and manifest first, then swings the pointer in one
atomic step, so any reader resolving the pointer lands on a complete manifest.
Concurrent writers from different processes are ordered by that guarded
pointer update (see concurrent writes above), so multiple processes or hosts can
read and write the same table on shared object storage with no separate service.
Verified by
[`tests/supertable_concurrent_processes.rs`](https://github.com/infino-ai/infino/blob/main/tests/supertable_concurrent_processes.rs);
see [Storage](https://github.com/infino-ai/infino/blob/main/docs/architecture/supertable.md#storage).

## Are writes durable and crash-safe?

Yes. Nothing is persisted until a commit, and a commit publishes atomically, so
a crash mid-write leaves the previously committed snapshot intact, with no
half-applied state. Committed superfiles surviving an abort mid-flight is
verified by
[`tests/supertable_commit_crash_localfs.rs`](https://github.com/infino-ai/infino/blob/main/tests/supertable_commit_crash_localfs.rs).

## Can DuckDB, pyarrow, or DataFusion read Infino's files?

Yes. Each superfile is a **valid Parquet file** (it begins with Parquet data
and ends with a standard Parquet footer), so DataFusion, DuckDB, and pyarrow can
open it as a normal table and project columns, filter rows, and run SQL over the
columnar data with no Infino-specific support. Compatibility is a property of
the bytes, not a conversion step. See
[Parquet compatibility](https://github.com/infino-ai/infino/blob/main/docs/architecture/superfile.md#parquet-compatibility).

## Are the search indexes visible to ordinary Parquet readers?

The **scalar and text columns are**: they're ordinary Parquet columns any
reader sees. The **full-text and vector index regions are not**. They lie
outside the row-group ranges described by the footer and are namespaced in the
footer's key-value metadata, so a standard reader simply skips them. Infino uses
that same footer to locate the indexes when search is requested.

**Round-trip caveat:** because the indexes live outside the standard Parquet
structures, reading a superfile and rewriting it through a generic Parquet
writer preserves the columns but **drops the index regions**. The output is
still valid Parquet, but no longer searchable by Infino without re-indexing. See
[Parquet compatibility](https://github.com/infino-ai/infino/blob/main/docs/architecture/superfile.md#parquet-compatibility).

## How does SQL run with no server?

DataFusion executes in-process; you reach it through the connection's
`query_sql`, which resolves every table the query names through the catalog into
one engine, so joins and aggregations span tables. The retrievers are also SQL
table-valued functions (`bm25_search`, `vector_search`, `token_match`,
`exact_match`, `hybrid_search`), so search composes into a SQL plan as a
relation.

```sql
-- Search is a table function, so it composes into a SQL plan as a relation:
-- rank `docs` by BM25, then group and count: one query, no separate service.
SELECT source, COUNT(*) AS hits
FROM bm25_search('docs', 'body', 'cancel subscription', 50)
GROUP BY source
```

See [Queries](https://github.com/infino-ai/infino/blob/main/docs/architecture/supertable.md#queries).

## Does Infino compute embeddings, or do I bring my own?

You bring your own. Infino indexes the vectors you supply: compute them with any model
and pass them in alongside your rows. See [Embeddings](/guides/embeddings).

## Which distance metrics does vector search support?

`cosine` (vectors are normalized for you), `l2sq` (squared Euclidean), and `negdot` (dot
product). You set the metric on the vector index when you create the table, and it cannot
be changed afterwards.

## Does Infino do hybrid search?

Yes. BM25 and vector kNN are fused with reciprocal-rank fusion in one query, via the
`hybrid_search` method or the SQL function of the same name. See [Hybrid search](/guides/search#hybrid-search).

## Can I filter vector search by other fields?

Yes. Use the pushdown text pre-filter on `vector_search` (the kNN ranks only matching
rows), or filter with SQL. See [Vector search](/guides/search#vector-search) and the
[SQL Reference](/sql-reference).

## Can I update and delete data?

Yes. Match rows by a predicate and `update` (1:1 replacement) or `delete`. Both require
durable storage (a path or an object-storage URI, not `memory://`). See [Tables](/guides/tables).

## Which languages can I use Infino from?

A Rust core with Python (`pip install infino`) and Node.js (`npm install @infino-ai/infino`)
bindings.

## What license is Infino under?

Apache-2.0.

## See also

- [How Infino works](/core-concepts)
- [Tradeoffs](/tradeoffs)
- [Quickstart](/quickstart)
