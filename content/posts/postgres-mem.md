+++
date = '2026-03-20T22:47:05+01:00'
draft = false
title = "Postgres Is an In-Memory Database (When It's Warm)"
+++

## Introduction

![A Postgres elephant between a warm server with glowing pages and a frozen server with pages locked in ice](/assets/images/pg-cache.webp)

Years ago, in an architecture meeting, we were discussing whether to move our data out of an in-memory data grid and into Postgres. A colleague made the case for staying where we were:

> Reading from memory is fast while reading from disk is slow. Therefore we should avoid using relational databases like Postgres.

Nobody argued. Neither did I. Both facts are true, and it isn't close: a read from RAM takes about 100 nanoseconds, a read from a good NVMe drive about 100 microseconds. A thousand times slower.

The problem is the word *therefore*.

It assumes a relational database goes to disk for every query. **Postgres reads your data from memory, and goes to disk for the pages that memory doesn't have.**

A query that has to wait for disk is slow. But that's not a slow database. It's a cold one.

To see why, we'll follow a single 8 KB [page](/2026/02/11/postgresql-bloat-is-a-feature-not-a-bug/#1-the-physical-layer-pages-and-tuples) on its way to your query, starting with the memory Postgres actually reads from: **the shared buffer cache**.

**Table of Contents**
1. [The Shared Buffer Cache Explained](#1-the-shared-buffer-cache-explained)
2. [The OS Cache](#2-the-os-cache)
3. [The Working Set](#3-the-working-set)
4. [Takeaways](#4-takeaways)

### 1. The Shared Buffer Cache Explained  

#### How a Cache Works

You probably already know how a cache works: it keeps a copy of the data in memory so you don't have to go to the slower data store every time.

So an app checks the cache first and serves the data straight from memory when it's there. Data that's missing is fetched from the data store and copied into the cache before it's served.

A copy is only useful while it matches the original so the app has to invalidate it when the data changes in the data store. This is the hard part of caching because one missed invalidation means the app serves old data.

A cache also needs a maximum size or its copies would eat all the memory on the server. When it's full an eviction policy such as LRU (least recently used) or FIFO (first in, first out) decides which copy is removed to make room for new data.

![How a cache works: check, hit or miss, invalidate, evict](/assets/images/cache-basics.svg)

Postgres has a cache like this built in: **the shared buffer cache**. Picture the same diagram with your query as the app and the data files on disk as the data store.

The principles are the same. What differs is what it stores, how it stays fresh and how it decides what to remove.

#### What The Buffer Cache Stores

An app cache usually stores things the app understands like a user or a product. The shared buffer cache stores something lower level: [pages](/2026/02/11/postgresql-bloat-is-a-feature-not-a-bug/#1-the-physical-layer-pages-and-tuples). Postgres reads and writes its data files in 8 KB pages so that is also what it caches.

The cache itself is a row of slots called **buffers** and each buffer holds one page. How many buffers there are depends on `shared_buffers`, a Postgres configuration setting that says how much memory the cache gets. Postgres reads it at startup and the cache keeps that size while the server runs. The default is 128 MB which gives 16,384 buffers.

A buffer is more than the page though. Each one also has a small **header** that describes the page it currently holds:

![The shared buffer cache: a row of buffers, with one buffer zoomed in to show its header fields and its 8 KB page](/assets/images/postgres-buffer-cache-diagram-a.svg)

- **Address**: which page this is, given as a data file and a block number. The block number is the page's position in that file so block 0 is the first 8 KB and block 1 the next.
- **Dirty flag**: set when the page has been changed in memory and the file on disk doesn't have that change yet.
- **Usage count**: a small counter that goes up when the page is used. It tells Postgres which pages are popular.
- **Pin count**: how many processes are using the page right now. A pinned page can't be removed from the cache.

No need to memorize these. Each one gets its own part below where we watch it change in a live database.

The address also solves the first problem any cache has which is finding things. Reading 16,384 headers every time a query needs a page would be far too slow. So Postgres keeps a lookup table (a hash table) next to the buffers that maps each address to the buffer holding that page:

![The buffer manager looks up a page address in the lookup table, which points to the buffer holding that page](/assets/images/postgres-buffer-cache-diagram-b.svg)

The part of Postgres that does this lookup is called the **buffer manager**. It plays the app in our earlier diagram: a query asks the buffer manager for a page and the buffer manager checks the cache first.

#### How a Query Reads a Page

A query doesn't contain page addresses. It contains a table name and a condition:

```sql
SELECT * FROM users WHERE id = 42;
```

Postgres fills in the address itself. The table name gives the file because the system catalog records which data file belongs to `users`. The block numbers come from how the planner decides to read the table. A *sequential scan* asks for every block from first to last. An *index scan* reads a few pages of the index to find out which block holds row 42 and then asks for only that one.

<label class="zoom"><input type="checkbox"><img src="/assets/images/query-to-page.svg" alt="How a query reads a page: parse, plan, execute, then the buffer manager answers each page request with a hit or a miss" loading="lazy"></label>

The scan decides which pages are needed and the cache decides where they come from. So a sequential scan visits every page even when all of them are already in memory.

Either way each request reaches the buffer manager as a file and a block number. What happens next depends on whether that page is in the cache.

A page that is in the cache is a **hit** and the query reads it straight from memory. A page that isn't is a **miss**. The buffer manager then picks a buffer, reads the page from the data file into it and adds its address to the lookup table. From there it is served like any other cached page and it stays until its buffer is needed for something else.

[DEMO PLACEHOLDER: same query twice with EXPLAIN (ANALYZE, BUFFERS). First run shows shared read (miss), second run shows shared hit. Output must come from a real run on postgres:18.]


#### How The Buffer Cache Stays Fresh

Remember the hard part of caching: the data changes in the data store and the cached copy goes stale. That can only happen when a change reaches the data store without passing through the cache.

Postgres doesn't allow that. An INSERT, UPDATE or DELETE makes its change to the page in the buffer and not in the data file. The buffer's dirty flag is then set which means the page in memory is newer than the page in the file.

So the roles are reversed compared to an traditional app cache. The cache holds the current version and the file is the one that lags behind. There is nothing to invalidate because queries read the page from that same buffer.

[DIAGRAM D: one buffer with a newer page marked dirty, the data file with the older page, a "checkpoint" arrow from buffer to file]

That raises an obvious worry since memory is lost in a crash. Postgres covers it with a separate log on disk called the write-ahead log or WAL. Every change is described in the WAL and the WAL is written to disk when the transaction commits. After a crash Postgres replays the WAL and redoes the changes that never reached the data files.

The dirty pages themselves are written to the data files later in the background. This happens at a checkpoint which Postgres runs every five minutes by default and sooner under heavy writing. A written page is clean again and stays in the cache.

The delay is deliberate. A page that changes a hundred times between two checkpoints can be written to its file once.

{{< callout title="Key insight" >}}
A write changes its page in a buffer and not in the data file, loading the page first if it isn't cached. What has to reach disk at commit is the WAL. The data file catches up later.
{{< /callout >}}

[DEMO PLACEHOLDER: UPDATE a row, show isdirty = t in pg_buffercache. Run CHECKPOINT, show isdirty = f. Real run needed.]


#### How The Buffer Cache Decides What to Remove - The Clock Sweep Algorithm

The cache has a fixed number of buffers so sooner or later a miss arrives and every buffer is taken. The buffer manager then has to empty one. This is called **eviction**.

The ideal page to evict is the one nobody will need again. The cache recap mentioned LRU which removes the page that was used longest ago. Postgres uses a cheaper approximation called **clock sweep** and it relies on two fields from the buffer header.

The **usage count** goes up by one each time a page is used and stops at 5. The **pin count** is above zero while some query is in the middle of using the page.

Now picture the buffers in a circle with a clock hand pointing at one of them. When a buffer is needed the hand starts moving and applies three rules to each buffer it reaches:

1. Pinned: skip it.
2. Usage count above zero: lower it by one and move on.
3. Usage count zero and not pinned: evict this one.

![Animated clock sweep over six buffers: the hand lowers one usage count, skips a pinned buffer, lowers another count and evicts the first unpinned buffer with usage count zero](/assets/images/clock-sweep-steps.svg)

The next query that needs an evicted page gets a miss. But a miss doesn't have to mean a trip to disk because below Postgres sits a second cache: the operating system keeps its own copies of file pages in memory and the evicted page is often still there.

### 2. The OS Cache  
By default Postgres does not read its data files straight from the disk. It asks the operating system for them and Linux keeps its own cache of file contents in memory called the page cache. It works for every file on the machine and not just for Postgres, so we can watch it with nothing but a file and cat.

We start a container and create a 10 MB file. Writing a file also puts it in the page cache so we empty the cache before reading:

```bash
$ docker run --rm -it --privileged postgres:18 bash

$ dd if=/dev/urandom of=/tmp/demo.bin bs=1M count=10
10+0 records in
10+0 records out
10485760 bytes (10 MB, 10 MiB) copied, 0.0274438 s, 382 MB/s

$ sync && echo 3 > /proc/sys/vm/drop_caches
```

Now we read the file twice:

```bash
$ time cat /tmp/demo.bin > /dev/null

real    0m0.098s
user    0m0.000s
sys     0m0.020s

$ time cat /tmp/demo.bin > /dev/null

real    0m0.015s
user    0m0.001s
sys     0m0.015s
```

Same file and same command but the second read is about six times faster. The first read had to fetch the file from disk and the second one found it in the page cache.

A table is also just files on disk so the page cache holds Postgres pages the same way it held our demo file. That gives a page request three possible outcomes:

![Three cases side by side: a hit served from the buffer cache, a miss copied from the OS page cache without a disk read, and a miss read from disk](/assets/images/buffer-cache-os-cache.svg)

Only the third case reads from disk. A miss in the buffer cache is often the second case and that is much cheaper.

Two caches also mean that the same page can be in memory twice. That is why the Postgres documentation suggests starting `shared_buffers` at about 25% of the memory on a dedicated database server and leaving the rest to the page cache.

So the memory Postgres can read from is bigger than `shared_buffers`. But is it big enough for the pages your queries need?


### 3. The Working Set
Most production DBs don't fit entirely in RAM — and don't need to. The working set (hot data queried frequently) is usually a fraction of total size  
How to measure your cache hit ratio: heap_blks_hit vs heap_blks_read from pg_stat_user_tables  
The punchline: at 99%+ hit ratio, Postgres is already serving from memory with full ACID — no Redis layer needed for most read workloads  
show pg_prewarm

### 4. Takeaways
Practical tuning: shared_buffers, effective_cache_size, pg_prewarm
cycle back to introduction




