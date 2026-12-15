---
sidebar_position: 12
---

# Design a Distributed Database (A Dynamo-Style, Highly Available Key-Value Store)

A distributed database stores data across many machines instead of one — and the whole reason to do that, surviving the failure of any single machine or even an entire data center without an outage, is also what makes it hard: once data lives on more than one machine, those machines can disagree about what the data currently is, especially the instant any of them can't talk to the others. This design makes a deliberate, specific choice about that disagreement: **never let it become unavailability.** Every node keeps answering reads and writes through node failures and network partitions, accepting that a read can occasionally come back a version behind, in exchange for never simply refusing to answer.

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Requirements](#requirements)
3. [Capacity Estimation](#capacity-estimation)
4. [System APIs](#system-apis)
5. [Internal Data Model & Storage Engine](#internal-data-model--storage-engine)
6. [High-Level Design](#high-level-design)
7. [Component Design](#component-design)
8. [Staying Available Through Node Failures and Network Partitions](#staying-available-through-node-failures-and-network-partitions)
9. [Data Partitioning](#data-partitioning)
10. [Caching Strategy](#caching-strategy)
11. [Consistency Model](#consistency-model)
12. [Security](#security)
13. [Monitoring & Analytics](#monitoring--analytics)
14. [Trade-offs](#trade-offs)
15. [Additional Considerations](#additional-considerations)
16. [Summary](#summary)

---

## Problem Statement

Design a general-purpose, horizontally scalable key-value store — in the spirit of Amazon DynamoDB or Apache Cassandra — used as shared infrastructure by many internal applications (session stores, shopping carts, user profiles), where:

- Clients store and retrieve data by key: `PUT(key, value)`, `GET(key)`, `DELETE(key)`. There is no schema, no joins, and no multi-key transaction — a deliberate scope cut, covered under requirements below.
- The dataset is far larger than any single machine can hold, so it's partitioned across every node in the cluster, and that partitioning rebalances automatically and incrementally as nodes are added or removed — never a manual, cluster-wide re-shard.
- Every key is replicated onto multiple nodes, and a client chooses, **per request**, how many replicas must agree before a read or write counts as successful — a direct trade between consistency and latency/availability, not a single fixed choice baked into the system.
- Any single node, rack, or even an entire data center can fail, and the system must keep serving **both reads and writes for every key** throughout — not degrade to read-only, and not refuse some keys while serving others.
- When a network partition or a burst of concurrent writes forces two replicas to briefly hold different values for the same key, the system must detect that disagreement — never silently keep one write and discard the other — and give the application a way to reconcile it once the partition heals.
- The constraint that distinguishes this design from a single-leader database (PostgreSQL with a primary, or a Raft-based system like CockroachDB): **there is no leader, anywhere, for any piece of data.** No single node's failure can, by itself, make any key temporarily unreadable or unwritable.

---

## Requirements

### Functional Requirements

1. **Key-value interface**: `PUT(key, value)`, `GET(key)`, `DELETE(key)`. Values are opaque blobs to the store (the application decides their internal structure).
2. **Horizontal scalability**: adding or removing a node redistributes a small, bounded fraction of the data — not a full reshuffle.
3. **Tunable consistency per request**: a client picks how many replicas must participate in a write (`W`) and a read (`R`) out of the total replica count (`N`) for that key.
4. **Always-writable**: a write should succeed even while some replicas for that key are unreachable, not fail outright.
5. **Conflict detection and resolution**: concurrent writes to the same key during a partition must be detected as a genuine conflict (not silently resolved by picking a winner with no record of the loser) and exposed to the application to merge.
6. **Multi-datacenter replication**: data replicates across regions, both for disaster recovery and to serve reads from a data center near the requester.

Out of scope, by deliberate design choice: secondary indexes, ad-hoc queries, joins, and multi-key transactions across arbitrary keys. A single key's own operations are atomic; nothing is promised across two different keys. Systems that need those guarantees are built as a separate layer on top of a store like this one, not as part of it — exactly the scope Dynamo and Cassandra themselves chose.

### Non-Functional Requirements

1. **Scale**: ~300-node cluster, replication factor N=3, ~500 TB of logical data (~1.5 PB physically stored after replication), ~500,000 operations/sec aggregate (70% reads, 30% writes).
2. **Latency**: **p99.9 < 300 ms** for both reads and writes — the real published target from Amazon's original Dynamo design, chosen because at this scale even a small percentage of slow requests is a large absolute number of unhappy callers.
3. **Availability**: 99.995%+, with an explicit **"always writable"** design philosophy — the system accepts a write during significant partial failure rather than rejecting it, a deliberate AP choice (see [Trade-offs](#trade-offs)).
4. **Consistency**: no single fixed guarantee. Default to eventual consistency with background reconciliation; a client can opt into a strong, quorum-overlap guarantee (`R + W > N`) on a per-operation basis.
5. **Durability**: a successful write survives the immediate loss of any single node (it was already replicated before being acknowledged) and the loss of an entire data center within a bounded replication-lag window.
6. **Partition tolerance**: during a network partition, **both** sides keep accepting reads and writes for the keys they can still form a workable quorum for, reconciling any divergent versions once the partition heals.

---

## Capacity Estimation

### Traffic & Storage Estimates

- **Logical dataset**: ~500 TB. With replication factor **N = 3**, physically stored data is **~1.5 PB** across the cluster.
- **Per-node storage**: 1.5 PB / 300 nodes ≈ **5 TB/node** — comfortably within a single commodity node's local SSD capacity.
- **Aggregate traffic**: ~500,000 ops/sec → ~350,000 reads/sec, ~150,000 writes/sec.

**So what:** at 5 TB/node and roughly 1,700 ops/sec/node on average (500K ÷ 300), no individual node is under unusual pressure — capacity and traffic both grow by **adding nodes**, not by requiring ever-larger or ever-faster individual machines. That's the entire point of partitioning the dataset in the first place, and it's why this design treats horizontal scalability as a requirement from day one rather than an optimization bolted on later.

### Replication Overhead

- 150,000 logical writes/sec × N = 3 replicas ⇒ **450,000 physical write operations/sec** cluster-wide ⇒ ~1,500 writes/sec/node on average.

**So what:** replication cost scales **linearly** with N, not with cluster size — going from N=3 to N=5 for a more durability-sensitive dataset is a deliberate, bounded cost decision (roughly +67% write load for that data), not something that gets structurally more expensive as the cluster grows. This is what makes "pick your own replication factor per dataset" a reasonable knob to expose, rather than a dangerous one.

### Partitioning Overhead (Virtual Nodes)

- Each of the 300 physical nodes owns **256 virtual nodes** on the hash ring → 300 × 256 ≈ **76,800 ring positions** total.

**So what:** losing or adding one physical node reassigns ownership of only its ~256 ring segments — roughly **1/300th** of the ring, and therefore roughly 1/300th of the data (~5 TB in this example) — not a cluster-wide reshuffle. This is the exact number that makes incremental rebalancing (requirement #2) possible at all; see [Data Partitioning](#data-partitioning) for why virtual nodes specifically are what delivers this.

### Latency Budget

- Target: **p99.9 < 300 ms**. Intra-data-center round trips run roughly 0.5–2 ms; cross-region round trips typically run tens to low hundreds of milliseconds.

**So what:** a quorum operation that only has to wait on replicas **within one data center** fits this budget with enormous headroom. A design that required a synchronous round trip to a **different, geographically distant** data center on every single operation would burn most or all of the 300 ms budget on network transit alone — which is exactly why, as detailed in the multi-datacenter design below, cross-DC replication is asynchronous by default, and a client's quorum is satisfied by local replicas first.

### Multi-Datacenter Estimates

- 3 data centers; for a given key, place 2 of its 3 replicas in the primary (serving) data center and 1 in a secondary data center for disaster recovery, replicated asynchronously.

**So what:** a quorum write (`W=2` of `N=3`) can be satisfied **entirely within the primary data center**, never waiting on the slow cross-DC link for an ordinary operation to succeed — while the system still survives a complete loss of the primary data center, at the cost of however many of the most recent writes hadn't yet made it across the asynchronous link.

---

## System APIs

The interface is deliberately minimal — this is the entire reason the system can make strong availability guarantees that a richer query interface couldn't.

```http
PUT    /v1/kv/{key}?consistency={ONE|QUORUM|ALL}
       Body: { "value": <bytes>, "context": "<opaque vector-clock token>" }
       Response 200: {}

GET    /v1/kv/{key}?consistency={ONE|QUORUM|ALL}
       Response 200: { "values": [ { "value": <bytes>, "context": "<token>" }, ... ] }
       # More than one entry in "values" means an unresolved sibling conflict —
       # the application must merge them and PUT back a single resolved value.

DELETE /v1/kv/{key}?consistency={ONE|QUORUM|ALL}
       Response 200: {}
       # Internally a tombstone write, not an immediate physical delete —
       # see Internal Data Model & Storage Engine below.
```

- **`consistency`** maps directly to how many replicas must participate: `ONE` (fastest, weakest), `QUORUM` (a majority of N — the usual default), `ALL` (strongest, least available — a single slow replica blocks the whole request).
- **`context`** is the key mechanic that makes conflict detection possible at all: every `GET` returns an opaque token representing the vector clock of the version(s) the client just read, and every `PUT` must include the token from the client's most recent read of that key. That token is how the system knows **which prior version this write is based on** — the detail covered in depth under [Component Design](#component-design).
- A `GET` returning multiple `values` is not an error — it's the system being honest that it genuinely cannot tell which of two concurrent writes "wins," and handing that decision to the one party who actually can: the application.

---

## Internal Data Model & Storage Engine

Each node stores its share of the keyspace using a **log-structured merge-tree (LSM-tree)** — the same storage-engine family covered in the [HLD Blueprint's storage engine discussion](./Fundamentals/00_HLD%20Blueprint.md#6-database-selection), chosen here for the same reason it's chosen anywhere write volume dominates: writes are sequential appends, not in-place updates.

1. **Commit log**: every write is first appended to an on-disk, sequential commit log — the same durability-before-apply idea as [Write-Ahead Logging](../QnA/02_PostgreSQL_Internals.md#what-is-write-ahead-logging): if the node crashes a moment later, replaying this log recovers anything that was durably written but not yet reflected in the in-memory structure below.
2. **Memtable**: the write is also applied to an in-memory, sorted structure. Reads check this first, since it holds the most recent data.
3. **SSTable flush**: once the memtable reaches a size threshold, it's flushed to disk as an immutable, sorted **SSTable** (Sorted String Table), and a fresh, empty memtable takes over for new writes.
4. **Compaction**: a background process periodically merges multiple SSTables into fewer, larger ones — bounding how many files a read has to check, and physically discarding tombstoned (deleted) data once it's been safely propagated to all replicas.

**A stored "row" is not just bytes — it's a set of versions.** Because concurrent writes to the same key are explicitly allowed (requirement #4), a node may be holding more than one unreconciled version of a key at once, each tagged with a **vector clock** (its causal version history, not a wall-clock timestamp — see [Component Design](#component-design)). A read returns all of them when they're genuinely concurrent, rather than the storage layer silently picking one.

---

## High-Level Design

```
 Client (or client library that knows the ring)
       │
       ▼
 Any node in the cluster, acting as Coordinator for THIS request
 (no dedicated load-balancer tier, no leader — any node can coordinate any request)
       │
       │  hash(key) → walk the consistent-hash ring → find this key's
       │  preference list: the N nodes responsible for it
       ▼
 ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
 │ Replica Node │   │ Replica Node │   │ Replica Node │   ← the preference list for this key
 │      A       │   │      B       │   │      C       │
 │ (commit log + │   │ (commit log + │   │ (commit log + │
 │  memtable +   │   │  memtable +   │   │  memtable +   │
 │  SSTables)    │   │  SSTables)    │   │  SSTables)    │
 └─────────────┘   └─────────────┘   └─────────────┘

 Cross-cutting, running continuously on every node, not on the request path:
 ┌────────────────────┐  ┌───────────────────────┐  ┌───────────────────────┐
 │ Gossip protocol      │  │ Hinted handoff store   │  │ Anti-entropy / Merkle  │
 │ (membership +        │  │ (temporary stand-in    │  │ tree sync (background  │
 │  failure detection)  │  │  for an unreachable     │  │  replica reconciliation)│
 └────────────────────┘  │  replica)               │  └───────────────────────┘
                          └───────────────────────┘
```

### Key Components

| Component | Role | Why it's separate |
| --- | --- | --- |
| **Any-node coordinator** | Whichever node a client happens to contact for a given request acts as that request's coordinator | Eliminates a dedicated load-balancer/coordinator tier as a single point of failure — there's no special "front door" machine whose failure takes down access to the whole cluster |
| **Consistent-hash ring** | Shared logic, held identically by every node (propagated via gossip), mapping any key to its preference list | Kept as replicated, shared state rather than a centralized partition-map service — a centralized map is exactly the kind of single dependency this design exists to eliminate |
| **Replica nodes** | Hold the actual data for the keys in their part of the ring | Deliberately symmetric — no node is "special" — so that losing any one of them is a routine, automatically handled event, never an escalation |
| **Gossip membership layer** | Continuously answers "which nodes are alive" in the background | Kept off the request path entirely — a `GET`/`PUT` never pays the cost of a synchronous liveness check, because gossip has already been doing that work continuously |
| **Hinted handoff store** | Temporarily holds a write meant for a replica that's currently unreachable | Explicitly temporary stand-in data, not this node's own — kept apart from permanent storage so it's never confused with, or compacted alongside, actual owned data |
| **Anti-entropy / Merkle tree sync** | Background reconciliation between replicas that may have missed each other's writes | Too expensive to run synchronously on every request — it only needs to run often enough to bound how long replicas can stay disagreeing, not on every operation |

---

## Component Design

### 1. Replication & Quorum Reads/Writes

For a key with replica count N, a write is sent to all N replicas in its preference list, but the coordinator only waits for **W** acknowledgments before telling the client it succeeded; a read queries **R** replicas and returns whichever version(s) it sees. Choosing `R + W > N` guarantees every read overlaps at least one replica that has the most recently acknowledged write — the same quorum-intersection guarantee covered in [Quorum-based replication](../QnA/01_Distributed_Systems.md#what-is-quorum-based-replication). With N=3, a common choice is W=2, R=2: both tolerate one replica being unreachable without blocking, while still guaranteeing overlap (2+2=4 > 3).

### 2. Conflict Resolution via Vector Clocks

A **vector clock** is one counter per node that has ever written a given key, letting the system distinguish "this version strictly descends from that one" (causally ordered — safe to discard the older one) from "these two versions were written concurrently, neither aware of the other" (a genuine conflict, not a case of one simply being newer). When a client's `PUT` carries a `context` token whose vector clock is a strict ancestor of what a replica already has, the new write safely supersedes the old one. When two writes' vector clocks are **incomparable** — neither is an ancestor of the other — both are kept as **sibling versions**, returned together on the next `GET`, and it's the application's job to merge them and write back a single resolved version with a vector clock descending from both. This is strictly more informative than resolving the conflict silently by timestamp (**last-write-wins**), which this design's trade-offs section weighs explicitly.

### 3. Gossip-Based Failure Detection & Membership

Nodes don't rely on a centralized registry to know who's in the cluster or who's alive. Each node periodically gossips its known membership state to a few random peers (the **SWIM**-style protocol also used by Consul and Serf), so membership changes and failure suspicions propagate through the whole cluster in a small, roughly-constant number of hops regardless of cluster size — the same mechanism detailed in [How do you detect node failure in a distributed system?](../QnA/01_Distributed_Systems.md#how-do-you-detect-node-failure-in-a-distributed-system). A node is marked suspect, then dead, based on accumulated missed gossip rounds (often using a **Phi Accrual** detector that adapts to each node's normal jitter rather than one fixed global timeout), and that state change itself propagates the same way — through gossip, not a central authority.

### 4. Anti-Entropy & Read Repair

Two mechanisms keep replicas from silently drifting apart forever:
- **Read repair**: whenever a read's quorum reveals that one queried replica returned a stale version, the coordinator pushes the newer version to that replica right then, as a side effect of normal traffic — the cheapest form of reconciliation, since it rides along on reads that were happening anyway.
- **Anti-entropy via Merkle trees**: for data that simply never gets read again for a long time, a background process periodically compares two replicas' data using a **Merkle tree** (a hash tree where each parent node's hash summarizes its children) — two replicas first compare their top-level hash; if it matches, that entire subtree is identical and the comparison stops there; if it differs, the process recurses into just the differing branches. This finds the actual differences between two potentially enormous datasets by exchanging a handful of hashes, not by transferring or hashing the entire dataset on every comparison.

---

## Staying Available Through Node Failures and Network Partitions

This is the section the whole design is organized around — not "how do we replicate data," but "what actually happens, concretely, the instant a replica a write needs is unreachable."

**The scenario.** A key's preference list is nodes A, B, C (N=3). A client issues a write with `W=2`. Node C is currently unreachable — crashed, or on the far side of a network partition.

1. The coordinator sends the write to A, B, and C as usual. A and C — wait, C is down, so the coordinator gets acknowledgments from A and B. **That's already W=2.** The write succeeds and the client gets a success response — the system never needed C to be reachable at all for this particular write to count as durable and successful.
2. But C still needs this data eventually — it's C's job to hold a copy, and the system shouldn't just quietly accept that C is permanently behind. This is where a **sloppy quorum** comes in: instead of giving up on replicating a third copy, the coordinator hands the write to the **next healthy node on the ring past C** — call it node D, which isn't part of C's normal preference list at all. D stores this write as a **hint**: a note that says, in effect, "this data actually belongs to C; hold it until C comes back."
3. D doesn't serve this hinted data as if it were its own in response to ordinary reads for other keys — it's quarantined, waiting. Once gossip reports that C is healthy again, D replays its hints to C and deletes them locally. C is now caught up, without ever having been reachable at the moment the write actually happened.
4. If D itself never gets the chance to hand the hint back — it crashes before C recovers, say — the write isn't lost: A and B already have durable copies (that's what the W=2 acknowledgment already guaranteed), and the background **anti-entropy** process (Component Design §4) eventually notices, via Merkle tree comparison, that C is missing data A and B have, and repairs it directly — more slowly than hinted handoff, but just as surely.

**Why this is the mechanism the rest of the design serves.** Steps 2–4 are precisely what makes "always writable" (NFR #3) survive a replica being briefly or even permanently unreachable, without ever blocking the client on that replica's recovery — and precisely what makes "detect and reconcile conflicts" (FR #5) necessary in the first place: if node C had accepted a *different* write directly from some other coordinator while it was partitioned away from A and B, there would now be two genuinely concurrent, unreconciled versions of this key, which is exactly the vector-clock-tagged sibling scenario Component Design §2 exists to handle. Sloppy quorum and vector clocks aren't two unrelated features — sloppy quorum is what makes a partition survivable at all, and vector clocks are what make the aftermath of surviving one safe to reconcile instead of silently wrong.

---

## Data Partitioning

**Consistent hashing** maps every key, and every node, onto the same fixed-size hash ring (typically hashing into a 128- or 160-bit space). A key belongs to the first node found walking clockwise from its hash position — and its full preference list (the N replicas) is simply the next N **distinct physical nodes** encountered continuing clockwise from there.

**Virtual nodes** are what make this practical at scale: instead of each physical node owning one large, contiguous arc of the ring, each physical node owns **many small, scattered positions** (256 in this design's capacity estimate). This solves two problems a naive single-position-per-node ring has: it spreads a failed node's data across *many* other nodes instead of dumping it all onto whichever one node happened to be its single neighbor, and it lets heterogeneous hardware take a proportional share — a bigger node is simply assigned more virtual node positions, not a differently-shaped slice of the ring.

**Rebalancing**, concretely: adding a new physical node means assigning it some number of virtual-node positions on the existing ring; each of those positions "takes over" one small arc from whichever node currently owns it, so the new node streams in roughly `(1/total physical nodes)` of the overall data — not the whole dataset, and not a stop-the-world operation, since the ring's ownership changes incrementally, position by position, while reads and writes continue being served by whichever node currently owns a given arc at that instant.

**Hot keys**: a single extremely popular key — a viral piece of content, a shared counter — still lands on just one preference list of N nodes, no matter how hot it is, since consistent hashing doesn't know or care about access frequency. Mitigation mirrors the approach used elsewhere in this notebook for celebrity/hot-partition problems: split a known-hot key's load across several sub-keys (`key#0..9`) that land on different ring positions, and merge results at the application layer, or front it with a thin read-through cache that absorbs the read volume before it ever reaches the ring.

---

## Caching Strategy

| Data | Store | Notes |
| --- | --- | --- |
| Recently written/read keys | In-process **row cache** per node | Memtable already serves this role for the most recent writes; a dedicated row cache extends it to recently read, not-recently-written hot data |
| SSTable index blocks | In-process **key cache** per node | Avoids a disk seek to find where a key lives within an SSTable on every lookup |
| Ring topology / membership | In-memory on every node, kept current via gossip | Never queried externally — it's local state every node already needs for routing |
| Hinted-handoff data | A quarantined, temporary on-disk store | Not really a cache at all — explicitly temporary custody of someone else's data, as covered above |

There's no cluster-wide shared cache tier analogous to a Redis layer in front of this system, for the same reason there wasn't one in front of the Collab Server's state in this notebook's [Google Docs design](./10_Design_Google_Docs.md#caching-strategy): each node's own in-memory structures already are the fast path for its slice of the data — a separate cache in front would just be a second copy of the same thing, with its own invalidation problem.

---

## Consistency Model

This system deliberately doesn't offer one fixed consistency guarantee — it offers a **knob**, set per request:

- **`R + W > N`** (e.g., R=2, W=2, N=3): guarantees every read overlaps at least one replica holding the most recent acknowledged write — a strong, quorum-based guarantee, though still not strict linearizability, since there's no single global ordering authority (no leader) establishing one true "latest" across every possible concurrent writer.
- **`R + W ≤ N`** (e.g., R=1, W=1): faster and more available — a write succeeds the instant any single replica has it, a read is satisfied by any single replica — at the cost of a read sometimes missing the most recent write entirely.
- **During a sloppy-quorum fallback** (the scenario walked through above), the usual `R + W > N` math is temporarily weakened: a write counted toward `W` might have landed on a hinted stand-in node rather than one of the key's "real" N replicas, so the overlap guarantee the formula normally promises doesn't fully hold again until that hint is delivered or anti-entropy catches it up. This is a **known, bounded, and temporary** loosening — not a silent correctness gap — which is exactly the trade this design's "always writable" philosophy is choosing to make.

Across all of these, the actual promise is **eventual consistency with tunable staleness**, not a single sentence like "this system is strongly consistent" or "this system is eventually consistent" — see [What is the difference between strong consistency and eventual consistency?](../QnA/01_Distributed_Systems.md#what-is-the-difference-between-strong-consistency-and-eventual-consistency) for why per-feature tuning, rather than a single cluster-wide answer, is usually the right framing.

---

## Security

- **Authentication and authorization** are enforced per keyspace (a logical grouping of keys, roughly analogous to a database or table), not globally — one tenant's credentials should never grant access to another tenant's keys on a shared cluster.
- **Encryption in transit** (TLS) between clients and coordinators, and between nodes for replication and gossip traffic — gossip in particular is worth calling out: an unauthenticated node that can inject gossip messages could claim false membership information and disrupt routing, so inter-node gossip needs the same authentication as any other inter-node traffic, not an exemption because it's "just metadata."
- **Encryption at rest** for SSTables and the commit log, with keys managed by a KMS, especially important here since a node's local disk holds a meaningful fraction of the whole dataset.
- **Tombstone-aware deletion**: a `DELETE` doesn't scrub bytes from every replica instantly (see [Internal Data Model & Storage Engine](#internal-data-model--storage-engine)) — for data under a deletion compliance requirement (GDPR-style erasure), the system needs a defined upper bound on how long a tombstone can take to propagate and physically compact away across every replica and every hint in flight, not just an assumption that `DELETE` means "gone."

---

## Monitoring & Analytics

**Key metrics:**
- Read/write latency percentiles, broken down **per consistency level** — `ONE` and `QUORUM` have structurally different latency profiles, and averaging them together hides which one is actually violating the p99.9 budget.
- Hinted-handoff queue depth and age, per node — a persistently growing hint queue for one node is an early, direct signal that node is unhealthy, often before its own health checks say so.
- Anti-entropy / repair lag — how far behind the slowest replica for any key currently is, which is the real-world number behind the abstract "eventual" in eventual consistency.
- Ring balance — load (storage and ops/sec) per physical node, to catch a virtual-node assignment that's left one node carrying a disproportionate share.
- Gossip convergence time — how long a membership change takes to propagate to the whole cluster, which bounds how quickly the system reacts to a real failure.
- Tombstone count and compaction backlog — a growing backlog directly predicts worsening read latency, since reads have to skip over more and more dead data until compaction catches up.

**Tooling**: Prometheus/Grafana for the numeric time series above; alert on sustained hinted-handoff growth and on repair lag crossing a threshold tied to any compliance-driven deletion SLA, both of which are leading indicators, not just lagging ones.

---

## Trade-offs

| Decision | Alternative | Why | What we give up |
| --- | --- | --- | --- |
| No leader — any node coordinates any request (AP, Dynamo-style) | A single-leader or Raft-consensus architecture per partition (Spanner, CockroachDB-style, CP) | The stated requirement is "always writable" through partial failure — no coordination round trip to a leader should ever be a precondition for a write to succeed | True linearizability. Two clients can observe different "latest" values for a brief window, and conflicting writes need explicit reconciliation rather than never occurring in the first place |
| Vector clocks + application-level conflict resolution | Last-write-wins by wall-clock timestamp | A concurrent write is real, useful information — silently discarding one side loses data the application might have cared about preserving | More complexity for the application, which must sometimes merge sibling versions itself, and vector clocks themselves grow with the number of distinct writers unless pruned |
| Gossip-based, fully decentralized membership | A centralized coordination service (ZooKeeper/etcd) tracking cluster membership | Removes membership tracking itself as a dependency with its own single point of failure | Slower, probabilistic convergence of membership changes (seconds, not milliseconds) compared to a consensus-backed registry's immediate, authoritative answer |
| LSM-tree storage engine per node | A B-tree engine (as PostgreSQL uses) | This workload is write-heavy and append-friendly; sequential writes sustain far higher throughput than in-place B-tree updates at this scale | Reads sometimes have to check multiple SSTables before compaction catches up, and space is temporarily held by not-yet-compacted stale versions and tombstones |

---

## Additional Considerations

### Scalability Challenges Recap

1. **No single node can hold the dataset** → consistent hashing with virtual nodes, incremental rebalancing on membership change.
2. **A replica being briefly unreachable shouldn't block a write** → sloppy quorum + hinted handoff.
3. **Concurrent writes during a partition are a real possibility, not an edge case** → vector clocks surface them as siblings instead of silently resolving them.
4. **Replicas that miss writes entirely need a path back to agreement** → read repair for hot keys, Merkle-tree anti-entropy for cold ones.

### Future Enhancements

1. A secondary-index layer built as a separate, eventually-consistent projection fed by the same write stream, for applications that outgrow pure key-value lookups without forcing every user of the store to pay for indexing they don't need.
2. Tunable per-keyspace replication topology (e.g., 2 local + 1 remote vs. fully multi-region active-active) instead of one cluster-wide default.
3. Automatic hot-key detection that triggers the sub-key splitting described under [Data Partitioning](#data-partitioning), instead of requiring an application team to notice and implement it manually.
4. A lightweight, optional strongly-consistent mode (e.g., a Raft-backed "compare-and-swap" primitive) for the small subset of keys — feature flags, leader-election keys for *other* systems — that genuinely need linearizability, without changing the default behavior for everything else.

---

## Summary

The hard part of designing a distributed database isn't storing data on more than one machine — it's deciding, explicitly, what happens the instant those machines can't agree, and refusing to let that moment become an outage. This design answers that by removing leadership entirely: any node can coordinate any request, replication uses a quorum rather than a single authority, a temporarily unreachable replica is covered by a sloppy quorum and a hinted stand-in rather than blocking the write, and any resulting disagreement is made visible through vector clocks and resolved — by read repair quickly, or by background anti-entropy eventually — rather than silently papered over. Every other piece of the system, from consistent hashing to the LSM-tree storage engine to gossip-based membership, exists to make that one guarantee — the system keeps answering — hold up under real node failures and real network partitions, not just in the common case where nothing goes wrong.
