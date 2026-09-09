+++
date = '2026-03-20T22:47:05+01:00'
draft = true
title = 'Your PostgreSQL database is not slow, it's cold'
+++

## Introduction

Years ago a colleague of mine said something in a architecture meeting that I desperately want to ....

> Reading from memory is fast while reading from disk is slow. Therefore we should avoid using relational databases like Postgres.

Nobody in the room argued. Why would they? Both of those facts are correct, and they aren't close calls. A read from RAM takes on the order of 100 nanoseconds. A read from a good NVMe drive takes around 100 microseconds - a thousand times longer. On the spinning disks many of us grew up with it was closer to 10 milliseconds, a hundred thousand times longer. If your database really did go to disk for every row it handed back, it would be slow, and no amount of tuning would rescue it.

The problem is the word *therefore*.

The argument only holds if you accept a third claim, one that never gets said out loud because everyone assumes it: that a relational database reads from disk. Postgres mostly doesn't. It reads from memory, and it goes to disk only to refill that memory when what it needs isn't already there. A query that finds its data in the buffer cache never issues a read syscall at all - it follows a pointer into shared memory and hands you the row.

That's the part worth internalizing: **Postgres is an in-memory database that happens to keep a durable copy on disk**. When it feels slow, it's rarely because it's relational. It's because the memory it reads from is empty, or too small to hold the data you keep asking for. Your database isn't slow. It's cold.

To see why, we'll follow a single 8 KB page on its way to your query, starting with the memory Postgres actually reads from: **the shared buffer cache**.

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




