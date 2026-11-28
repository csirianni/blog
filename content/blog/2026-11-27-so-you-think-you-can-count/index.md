---
title: 'So You Think You Can Count'
date: 2026-11-27T12:50:12-05:00
description: 'Tracking database table metadata is surprisingly difficult after a crash. We explore some design options and the solution implemented at MongoDB.'
draft: false
---

## Introduction

During my first few months on the Storage Execution team at MongoDB, I worked on a project called
"Replicated Collection Size and Count." The premise was simple: how can we track the number of
records (count) and total number of bytes (size) in a table,[^1] even after a crash? It turns
out this question has a long and storied past at the company, including a [Jira ticket from 10 years
ago](https://web.archive.org/web/20261109135545/https://jira.mongodb.org/browse/SERVER-24266) and a
disclaimer on the [official
documentation](https://web.archive.org/web/20261108181638/https://www.mongodb.com/docs/manual/reference/method/db.collection.count/):

{{< figure
  src="count-docs.png"
  class="figure-centered"
  alt="MongoDB documentation that shows the `count()` command may be incorrect after unclean shutdown"
  caption="**Figure 1**: MongoDB documentation of `count()` limitations."
>}}

Figure 1 mentions "unclean shutdown," which you can think of as any kind of crash: power outage,
`SIGKILL`, etc. Our mission, should we choose to accept it, was to guarantee that collection size
and count were correct[^2] after an unclean shutdown.

## Motivation

This post is a technical deep dive into the design of the replicated collection size and count
system. But first, why do we care about solving this problem? Well, we certainly want to return
correct query results: it's profoundly confusing for customers when `count()` returns `0` but
[`find()`](https://www.mongodb.com/docs/manual/reference/method/db.collection.find/) returns one or more records. Beyond query results, crash-resilient collection metadata
has three major benefits:

1. **Capped Collections**: MongoDB offers [capped
   collections](https://www.mongodb.com/docs/manual/core/capped-collections/), which you can think
   of as a ring buffer. Once a collection exceeds its allocated space, it must delete one or more
   documents, but if the collection size or count is incorrect, we may delete too early or too late.
2. **Usage-Based Billing**: For certain products, we bill customers based on the *logical* size
   of their data. The definition of "logical" is subtle and not relevant to this post, but the
   system's bookkeeping relies on the correctness of our collection metadata. We can't bill
   customers using incorrect data, obviously.
3. **Continuous Internode Validation**: When metadata is fully correct, we can verify it is the same
   across nodes in a distributed system and detect durability incidents. More on this later in a
   sequel blog post!

## Design

Hopefully you agree that this is an important problem to solve. Now let's jump in to the design. To
motivate some of the complexity of the problem, I'll first walk through some insufficient
alternatives, and then I'll reveal the design that is deployed in production today.

### Option #1: In-Memory Only

The easiest possible way to track collection size and count is with in-memory counters. Perhaps you
want to allow concurrent writes, so you use some atomics:

```cpp
std::atomic<int64_t> size{0};
std::atomic<int64_t> count{0};
```

When a write is committed, you update these counters. When a user queries them, you return the
values in constant time.

This design is correct precisely until a crash occurs, in which case all in-memory state, including
your metadata, is lost. When the node restarts, these counters are set back to `0`, and subsequent
`count()` queries return `0` and incorrectly suggest the collection is empty (though the actual data
is persistent and recoverable). We can do better.

### Option #2: Recomputation

At the bare minimum, you could simply recompute each collection's size and count on startup. You
perform a linear scan of each collection, counting each record and its size. This approach is
correct but cost-prohibitive. A database could contain 100k collections or more, and scanning every
collection could take several minutes. 

Startup time is directly related to availability. A typical MongoDB deployment uses a three-node
replica set that is single fault-tolerant. If a second node fails while the first is still
recovering, the replica set can no longer serve writes. So, the longer recovery takes, the larger
the window in which another failure can cause an incident.

### Option #3: Best-Effort Persistence

To improve startup time, you can leverage a classic optimization technique and trade disk space for
compute. You create a dedicated metadata table (Figure 2) that stores the size and count of each
collection, and you flush this table to disk periodically. 

{{< table-figure layout="count-single" caption="**Figure 2**: Metadata table example." >}}
{{< count-metadata >}}
{{< /table-figure >}}

After restarting, you perform a single scan of the metadata table. This approach satisfies your
performance requirements because startup now scans one record per collection, rather than every
record in the database. But a new problem arises: the persisted metadata may not be up to date after
a crash. 

You might have noticed that I said we flush "periodically." You can't flush to the file system after
every write without grinding throughput to a halt, so you must choose some flush interval (e.g., 5
seconds) to occasionally persist any changes to collection size and count. If at any point after the
last flush there are new durable writes and the node crashes, your metadata table will contain stale
data.

{{< html-figure class="table-figure" caption="**Figure 3**: Timeline where metadata changes after the last flush are lost because of a crash." >}}
<div class="count-diagram crash-diagram" role="group" aria-label="Crash timeline, in chronological order">
  <span class="crash-heading crash-heading-flush">Flush</span>
  {{< count-metadata >}}
  <span class="crash-heading crash-heading-writes">Durable Writes</span>
  <span class="crash-writes">insert(…)<br>update(…)<br>delete(…)</span>
  <span class="crash-heading crash-heading-crash">Crash</span>
  <span class="crash-cross" aria-hidden="true"></span>
  <span class="crash-time">Time</span>
  <span class="crash-axis" aria-hidden="true"></span>
  <span class="crash-ticks" aria-hidden="true"><i></i><i></i><i></i></span>
  <span class="crash-gap" aria-hidden="true"></span>
  <span class="crash-gap-label">Lost Metadata</span>
</div>
{{< /html-figure >}}

### The Real Deal

So how do we address this "stale data" problem? The answer lies in the **oplog** (operations log).
In MongoDB, the [oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/) stores a
history of replicated logical changes to the database. It's also the very foundation of replication,
as the primary node writes operations to the oplog, and the secondary nodes pull these oplog entries
and apply them locally. The durable inserts, updates, and deletes shown in Figure 3 are therefore
recorded in the oplog, and in our design, each flush is also recorded in the oplog. 

{{< table-figure layout="count-compact" caption="**Figure 4**: Flushes and writes are recorded in the oplog." >}}
{{< count-oplog >}}
{{< /table-figure >}}

The oplog thus contains all the operations that affect collection size/count, and we can even derive
the exact deltas with a little extra work. For inserts, updates, and deletes, it's easy to derive
the change in count: insert = +1, update = 0, delete = -1. Deriving size is more subtle, though,
because the operation type does not tell us the change in record size. To address this, we add a new
`sz` delta field to the aforementioned operation entries.

{{< table-figure layout="count-single" caption="**Figure 5**: Size deltas are now recorded in the oplog." highlightLast=true >}}
{{< count-oplog deltas=true >}}
{{< /table-figure >}}

By explicitly replicating `sz` and implicitly replicating count, the oplog becomes the single source
of truth for a collection's size and count. Tracking metadata table changes can thus be implemented
as a "fold" over the oplog since the last flush. Concretely, we spawn an "oplog tailer" background
thread to parse the oplog and accumulate size/count deltas. When a flush is signalled, we use a
second thread to persist the changes to disk.

{{< html-figure class="table-figure" caption="**Figure 6**: A flush is implemented using two background threads and the oplog." >}}
<div class="count-diagram flush-diagram" role="group" aria-label="The tailer reads t₃ through t₅. A flush signal triggers the second thread to record a flush at t₆.">
  <div class="flush-legend" aria-hidden="true">
    <span><i class="flush-key flush-blue"></i>Thread 1</span>
    <span><i class="flush-key flush-orange"></i>Thread 2</span>
  </div>
  {{< count-oplog deltas=true nextFlush=true >}}
  <span class="flush-tailer flush-blue">1. Oplog tailer</span>
  <span class="flush-down flush-blue" aria-hidden="true"></span>
  <span class="flush-signal">2. Flush signal</span>
  <span class="flush-left flush-orange" aria-hidden="true"></span>
  <span class="flush-write flush-orange">3. Flush</span>
</div>
{{< /html-figure >}}

During startup, we combine the contents of the metadata table with any size/count deltas in the
oplog not yet flushed. The crucial requirement here is that the persisted metadata must include
exactly the size/count contributions through a particular oplog timestamp. We call this point in
time the "valid-as-of" timestamp, and it follows that any oplog entries with a timestamp >
`validAsOf` have not yet been flushed.

To track this boundary, the oplog tailer thread records the timestamp of the latest oplog
entry it has processed. When a flush is signalled, the flusher persists the metadata changes and
their corresponding `validAsOf` timestamp atomically, storing the timestamp in a separate table
(Figure 7).

{{< table-figure layout="count-pair" caption="**Figure 7**: Metadata and valid-as-of timestamp persisted by the flush at t₂. The metadata includes all contributions through t₁." >}}
{{< count-metadata caption=true >}}
<table>
  <caption>Timestamp Table</caption>
  <thead>
    <tr><th scope="col">validAsOf</th></tr>
  </thead>
  <tbody>
    <tr><td>t₁</td></tr>
  </tbody>
</table>
{{< /table-figure >}}


With those pieces in place, we have everything we need to implement a correct, performant crash
recovery algorithm:

1. Read the persisted size/count values from the metadata table.
2. Read `validAsOf` from the timestamp table.
3. Scan the oplog from the `validAsOf` timestamp (exclusive), accumulating new size/count deltas.
4. Add the aggregated deltas to the corresponding persisted value to get the accurate size/count of
   the collection.

We still use in-memory counters, updated on commit, to serve reads in constant time, but we
initialize those counters using this recovery algorithm, and we maintain separate flushing logic to
achieve crash resilience.

## Conclusion

That is the essence of the replicated collection size and count system! The key insight is that
persistent state + a durable log go a long way toward ensuring your database metadata is tracked
both correctly and performantly, even after a crash.

I omitted a lot of interesting technical challenges for the sake of brevity. For example, how do we
actually represent the metadata table on disk? The oplog is truncated periodically, so how does the
`validAsOf` timestamp interact with oplog truncation? How do we ensure read-your-own-writes
semantics? How do we handle distributed transactions? The list goes on, but hopefully this post
captured some interesting components of the system.

Special thanks to all the engineers who contributed to this project, especially Henrik Edin, who
authored the original design, and Yuhong Zhang, who led the project to its fruition.

[^1]: You'll notice I use "table" and "collection" interchangeably throughout this post.
    "Collection" is just MongoDB parlance for a table in the relational database world.
[^2]: You might be wondering how we define "correct." Here, “correct” means that the counters agree
    with the collection’s contents as of the latest committed write.
