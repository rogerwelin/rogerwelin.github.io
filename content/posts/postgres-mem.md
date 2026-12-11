+++
date = '2026-03-20T22:47:05+01:00'
draft = true
title = "Postgres Is an In-Memory Database (When It's Warm)"
+++

## Introduction

Years ago, in an architecture meeting, we were discussing whether to move our data out of an in-memory data grid and into Postgres. A colleague made the case for staying where we were:

> Reading from memory is fast while reading from disk is slow. Therefore we should avoid using relational databases like Postgres.

Nobody argued. Neither did I. Both facts are true, and it isn't close: a read from RAM takes about 100 nanoseconds, a read from a good NVMe drive about 100 microseconds. A thousand times slower.

The problem is the word *therefore*.

The argument only holds if you accept a third claim, one that never gets said out loud: that a relational database reads from disk. **Postgres never reads your rows from disk. It reads them from memory, and uses disk to refill that memory when something is missing.** That's not the textbook definition of an in-memory database, but once the memory is warm it behaves like one.

So when Postgres is slow for the reason my colleague feared, it's not because it's relational. It's because that memory is empty, or too small for the data you keep asking for. Your database isn't slow. It's cold.

To see why, we'll follow a single 8 KB [page](/2026/02/11/postgresql-bloat-is-a-feature-not-a-bug/#1-the-physical-layer-pages-and-tuples) on its way to your query, starting with the memory Postgres actually reads from: **the shared buffer cache**.

**Table of Contents**
1. [The Shared Buffer Cache Explained](#1-the-shared-buffer-cache-explained)
2. [The OS Cache](#2-the-os-cache)
3. [Demonstration](#3-demonstration)
4. [The Working Set](#4-the-working-set)
5. [Takeaways](#5-takeaways)

### 1. The Shared Buffer Cache Explained  
from disk to memory  
how a query reads: check buffer cache first, only go to disk on a miss  
clock sweep algorithm  

![clock-sweep](/assets/images/clock-sweep.svg)

### 2. The OS Cache  
the OS page cache (filesystem cache) sits below shared_buffers  
A page evicted from shared_buffers often still lives in OS cache — so "disk read" ≠ actual spinning rust / SSD access  
Double caching: why the common advice is shared_buffers = 25% of RAM — the rest is left for the OS cache  

### 3. Demonstration  
Docker examples

### 4. The Working Set (if workload fit entirely in memory or when it does not)
Most production DBs don't fit entirely in RAM — and don't need to. The working set (hot data queried frequently) is usually a fraction of total size  
How to measure your cache hit ratio: heap_blks_hit vs heap_blks_read from pg_stat_user_tables  
The punchline: at 99%+ hit ratio, Postgres is already serving from memory with full ACID — no Redis layer needed for most read workloads  
show pg_prewarm

### 5. Takeaways
Practical tuning: shared_buffers, effective_cache_size, pg_prewarm
cycle back to introduction




