---
title: "The Evolution of etcd Storage: Decoupled Raft, Segmented WALs, and the Kubernetes Wall (v2.0 - v2.3)"
published: false
description: "How etcd v2 rebuilt consensus and on-disk persistence with etcd/raft, wal, and snap while leaving the in-memory v2store untouched, and how Kubernetes v1.0 broke those assumptions."
tags: etcd, distributedsystems, databases, storage, kubernetes
series: The Evolution of etcd Storage
---

<!--
DRAFT OUTLINE for Part 2 of "The Evolution of etcd Storage".
- Style rules: ../../AGENTS.md (no em/en dashes, plain direct technical prose).
- Series notes: ../AGENTS.md, ../etcd_storage_history.md (Phase 2: v2.0 - v2.3), ../coreos_history.md.
- Primary source tags:
  - /Users/frosner/Documents/etcd @ v2.3.8 (and v2.0.0 / v2.2.0 for historical milestones)
  - /Users/frosner/Documents/kubernetes @ v1.0.0 (pkg/tools/etcd_helper.go, pkg/tools/etcd_helper_watch.go)
-->

## Motivation: Half a Storage Rewrite (`v0.4` to `v2.0`)

- Recap where Part 1 ended: `etcd v0.4` worked well for CoreOS's small `/etc` workload, but `goraft` caused three production problems (tight coupling and untestability, unchecksummed log entries and racy snapshots, and write-path / log-compaction stalls).
- Frame an `etcd` node's storage explicitly as two halves:
  1. **On-disk durability:** the write-ahead log and snapshot files on disk.
  2. **Live queryable state:** the in-memory state machine serving client reads, watches, and CAS updates.
- State the central thesis of Part 2: `etcd v2.0` (released January 2015) was **half a storage rewrite**. CoreOS replaced `goraft` from scratch to make consensus and on-disk durability reliable and fast for early production adopters, while deliberately keeping the in-memory `v2store` tree and v2 HTTP+JSON API almost unchanged.
- Preview the second half of the story: six months later, **Kubernetes v1.0** (July 2015) adopted `etcd v2` as its cluster state store, bringing a much larger and busier workload that exposed the limits of leaving `v2store` in RAM.

## Decoupling Consensus and Transport: `etcd/raft` and `rafthttp`

- Explain why CoreOS built `etcd/raft` from scratch instead of patching `goraft`:
  - Contrast `goraft`'s monolithic `server` struct (embedding HTTP transport, `time.Tick`, `os.File`, and synchronous `ApplyFunc` under `Log.mutex`) with `etcd/raft`'s pure state-machine library design.
  - Inspect [`raft/node.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/raft/node.go): `Node` interface (`Tick()`, `Propose()`, `Step()`, `Ready()`, `Advance()`) and `Ready` struct (`SoftState`, `HardState`, `Entries`, `Snapshot`, `CommittedEntries`, `Messages`).
  - Note why this architectural boundary mattered for reliability: zero sockets, zero wall-clock timers, and zero file I/O inside `raft`, enabling deterministic unit and simulation testing of partitions, dropped messages, and step-downs.
- Walk through the new event-driven write loop in [`etcdserver/raft.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/etcdserver/raft.go) (`raftNode.start()`):
  - Multiple concurrent client `PUT`s enter `Propose()` and are grouped by `etcd/raft` into a single `Ready` batch.
  - On each `rd := <-r.Ready()`, `etcdserver` executes a strict, decoupled pipeline: persist `rd.HardState` and `rd.Entries` (and `rd.Snapshot` if present) to disk, append entries to `raft.MemoryStorage`, send `rd.Messages` to peers, dispatch `rd.CommittedEntries` to the apply loop, and call `r.Advance()`.
  - Mention the leader optimization: leader can send `AppendEntries` messages in parallel with writing to its own WAL, overlapping disk sync and network RTT.
- Explain `rafthttp` streaming ([`rafthttp/transport.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/rafthttp/transport.go), [`rafthttp/stream.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/rafthttp/stream.go), [`rafthttp/pipeline.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/rafthttp/pipeline.go)):
  - Persistent HTTP streaming connections (`msgappv2` codec) plus HTTP pipeline fallback replace `goraft`'s 50 ms `Peer.heartbeat()` stop-and-wait polling loop.
  - Proposals are pushed to followers immediately instead of waiting up to 50 ms for the next heartbeat tick.
- *[Planned diagram/animation]*: Side-by-side write-path flow comparing `goraft` (50 ms timer polling, per-entry `Log.mutex` lock, synchronous apply) vs. `etcd/raft` (`Ready()` batching, pipelined `rafthttp` streaming, decoupled WAL and apply loop).

## Rebuilding the On-Disk Layer: Segmented `wal` and `snap`

- Show the new on-disk directory layout under `/var/lib/etcd/member/` contrasted against `v0.4`'s single `log` file and `snapshot/<term>_<index>.ss`:
  - `member/wal/%016x-%016x.wal` (`$seq-$firstIndex.wal` segmented write-ahead log files)
  - `member/snap/%016x-%016x.snap` (`$term-$index.snap` snapshot files)
- **Inside `wal` ([`wal/wal.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/wal/wal.go), [`wal/encoder.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/wal/encoder.go), [`wal/decoder.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/wal/decoder.go)):**
  - **Record framing and CRC32 chaining:** `walpb.Record` types (`metadataType`, `entryType`, `stateType`, `crcType`, `snapshotType`) with running CRC32-Castagnoli checksums chained across records and across segment boundaries (`crcType` record at the start of each new segment), eliminating `goraft`'s unchecksummed log hazard.
  - **Batched appends and `fdatasync`:** `WAL.Save(HardState, []Entry)` writes an entire `Ready` batch into a buffered encoder and issues a single sync, replacing `goraft`'s per-entry `Seek` + `Fprintf` + `Write` syscalls.
  - **64 MB preallocation and `Fdatasync` (introduced in `v2.2`):** `fileutil.Preallocate` reserves `segmentSizeBytes = 64 MB` up front (`wal/wal.go`), so `fileutil.Fdatasync` (`pkg/fileutil/sync_linux.go`) flushes only data blocks without forcing filesystem inode/size metadata syncs on every batch.
  - **Segment rotation (`WAL.cut()`) instead of monolithic log rewrites:** When a segment exceeds 64 MB, `wal` opens a new `$seq-$index.wal` file. After a snapshot is saved, obsolete older segments are released and purged in the background (`pkg/fileutil/purge.go`) instead of blocking all writes to rewrite `log.new` and `os.Rename`.
  - **Crash recovery and tail repair (`wal/repair.go`):** How `WAL.ReadAll()` detects and truncates torn tail writes (`io.ErrUnexpectedEOF`) while refusing to mask mid-log corruption (`ErrCRCMismatch`).
- **Inside `snap` ([`snap/snapshotter.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/snap/snapshotter.go)) and `EtcdServer.snapshot()` ([`etcdserver/server.go`](https://github.com/etcd-io/etcd/blob/v2.3.8/etcdserver/server.go)):**
  - Protobuf envelope (`snappb.Snapshot{Crc, Data}`) with Castagnoli CRC32 checksum, written and synced atomically (`WriteAndSyncFile`), replacing `v0.4`'s double-JSON base64 encoding.
  - Fixing `v0.4`'s racy snapshot boundary: `EtcdServer.snapshot(snapi, confState)` runs synchronously on the apply loop right at applied index `snapi`, calls `clone := s.store.Clone()`, and then hands `clone.SaveNoCopy()` + `SaveSnap()` to a background goroutine.
  - Foreshadow the catch: JSON marshaling moved off the apply goroutine, but `s.store.Clone()` still takes `worldLock.Lock()` synchronously and allocates a full second copy of the tree in RAM.
- *[Planned diagram/animation]*: Segmented WAL layout (`$seq-$index.wal` with chained CRC32 records and 64 MB preallocation) plus segment rotation and purge after a `snap` checkpoint, contrasted with `v0.4`'s monolithic `log.new` rewrite.

## Benchmarking the Rewrite: `etcd v0.4.9` vs. `etcd v2.3.8`

- Reuse the exact 3-node Docker Compose benchmark harness from Part 1 (`benchmarks/part2_v2/run.sh`, `tmpfs`, 1 pinned core per node, `1,000` keys, `256 B` values, `PUT /v2/keys/...`, `c = 1` through `256`, `snapshot-count=2000000` for steady state).
- *(Note for implementation: re-run `./benchmarks/part2_v2/run.sh` under the updated `tmpfs` and 9-point `c` sweep so `v2.3.8.json` is strictly apples-to-apples with Part 1's `v0.4.9.json`.)*
- **Chart 1 (`v0_4_9_vs_v2_3_8_write_throughput.png`):** Compare writes/sec across `c = 1..256`, showing much higher single-client throughput (no 50 ms polling ceiling) and stronger concurrency scaling via `Ready()` WAL batching.
- **Chart 2 (`v0_4_9_vs_v2_3_8_write_latency.png`):** Compare `p50` and `p99` latency across `c = 1..256`, showing the 50 ms flat floor dropping to single-digit milliseconds at low concurrency and tighter tail latency as batching absorbs load.
- Summarize the takeaway: for the small-dataset `/etc` workload, `etcd v2` decisively solved the consensus and write-path bottlenecks from Part 1.

## The Untouched Half: `v2store` Meets Kubernetes v1.0

- **Inspecting `v2.3.8`'s `store/store.go`:**
  - Show that the in-memory `store` struct is almost identical to `v0.4.9`: `Root *node`, `WatcherHub` (1,000-slot `EventHistory`), `CurrentIndex`, `ttlKeyHeap`, `worldLock sync.RWMutex // stop the world lock`, `Clone()` doing a full `Root.Clone()`, `json.Marshal` snapshots, and the 500 ms `SyncTicker` in `etcdserver/server.go`.
  - Explain why this was reasonable in Jan 2015: preserving the v2 HTTP+JSON API and upgrading existing CoreOS clusters smoothly without changing the data model.
- **The 2015 Workload Shift: Inside a Kubernetes v1.0 Cluster on `etcd v2`:**
  - Introduce the adoption shift (mid-2014 Kubernetes chooses `etcd`, July 2015 Kubernetes v1.0 ships using `etcd v2` as its sole control-plane store; CoreOS pivots toward Kubernetes with Tectonic).
  - Concrete cluster walkthrough (parallel to Part 1's CoreOS bootstrap section) grounded in `kubernetes v1.0.0`'s [`pkg/tools/etcd_helper.go`](https://github.com/kubernetes/kubernetes/blob/v1.0.0/pkg/tools/etcd_helper.go) and [`pkg/tools/etcd_helper_watch.go`](https://github.com/kubernetes/kubernetes/blob/v1.0.0/pkg/tools/etcd_helper_watch.go):
    1. **Object storage under `/registry/*`:** Every Pod, Node, Service, ReplicationController, Endpoint, Secret, and Event serialized as a multi-KB JSON blob under hierarchical directories (`/registry/pods/default/...`, `/registry/nodes/...`, `/registry/events/...`).
    2. **Optimistic concurrency via `resourceVersion`:** Kubernetes maps `.metadata.resourceVersion` directly to `etcd`'s `modifiedIndex` and updates objects via `CompareAndSwap` (`prevIndex`).
    3. **Control-plane `LIST` + `WATCH` loops:** `kube-scheduler`, `kube-controller-manager`, and `kubelet` perform recursive `GET`s on prefixes (`LIST`) and then open HTTP long-polling watches (`?wait=true&recursive=true&waitIndex=...`) to track state changes.
    4. **Continuous status updates and short-lived TTL objects:** `kubelet` node status heartbeats, Endpoint updates, and Kubernetes `Events` (stored with per-key TTLs) drive steady background write churn across thousands of keys.
  - Add a compact side-by-side table contrasting Part 1's CoreOS `/etc` workload vs. Kubernetes v1.0's `/registry` workload (key count, payload size, write pattern, watcher count, total dataset size).
- *[Planned diagram/animation]*: Kubernetes v1.0 control-plane components (`kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `kubelet`) reading/writing `/registry/*` in `etcd v2`, showing how `LIST` + hanging-GET `WATCH` and `Events`/heartbeats interact with `v2store`.

## Where `v2store` Breaks: Architectural Limits and Scaling Walls

### Architectural and API Mismatches

- **Hierarchical directories vs. flat prefix scans:** Kubernetes treats `/registry/pods/default/nginx` as a namespaced key prefix, not a Unix filesystem with explicit directory creation/deletion semantics, yet `v2store` forces recursive tree traversal and directory metadata overhead on every `LIST`.
- **Single-key CAS vs. multi-key transactions:** `v2` only supports atomic compare-and-swap on a single key, preventing multi-key atomic invariants across related objects or indices.
- **Fragile HTTP hanging-GET watches and the 1,000-event ring buffer:**
  - Each controller opens its own HTTP connection per watched prefix, receiving one event per HTTP response and reconnecting.
  - Under bursty Pod/Event/heartbeat churn, `EventHistory` (still hardcoded to 1,000 slots) wraps around quickly, returning `401: The event in requested index is outdated and cleared` (`EcodeEventIndexCleared`).
  - Clients recovering from `401` issue expensive recursive `GET`s (`LIST`), amplifying CPU, JSON serialization, and `worldLock.RLock()` pressure (briefly note that this forced Kubernetes to build an in-memory watch cache / `cacher` inside `kube-apiserver`).
- **Per-key TTL coupling:** Every ephemeral object (such as Kubernetes `Events` or heartbeats) carries its own TTL and requires individual Raft proposals to create, refresh, or expire via the 500 ms `SyncTicker`.

### Storage Performance Walls (New Benchmarks Bridging to Part 3)

- Introduce two new benchmarks designed to run on `etcd v2.3.8` here and be re-run directly against `etcd v3` (`mvcc` + BoltDB) in Part 3:
- **New Benchmark 1: Dataset-Size Scaling & Snapshot Stall (`v2` baseline -> Part 3 `v3` comparison)**
  - *Purpose:* Measure both of `v2store`'s `O(N)` scaling walls (Go heap/GC growth and stop-the-world snapshot pauses) in one cohesive experiment as dataset size scales from CoreOS size toward Kubernetes size.
  - *What it should do:*
    - Pre-load a 3-node `etcd v2.3.8` cluster (same isolated Docker topology, with sufficient memory limit to reach 100k keys cleanly or clearly document OOM ceiling) with `N ∈ {1_000, 10_000, 50_000, 100_000}` keys using Kubernetes-sized JSON values (for example, `2 KB` or `4 KB` Pod-like payloads, spanning roughly 4 MB to 400 MB of raw data).
    - Once loaded at each `N`, record process `RSS` and Go runtime heap/GC metrics (`HeapAlloc`, `HeapObjects`, GC pause totals/max via `/debug/vars` or `pprof`/stats).
    - Run a steady write workload (for example, fixed moderate concurrency) configured with `snapshot-count=10000` long enough to trigger at least 2-3 snapshots, recording per-request latency (`p50`, `p99`, `max`, plus latency time-series around snapshot triggers) and snapshot duration/size.
  - *Expected Part 2 takeaway & Part 3 payoff:* Demonstrates linear `O(N)` growth in Go heap/GC overhead and `worldLock` `Root.Clone()` + `json.Marshal` snapshot stalls in `v2.3.8`. In Part 3, running the exact same key/value workload against `etcd v3` will show values moving off-heap into `mmap`-ed BoltDB and snapshot stalls disappearing.
- **New Benchmark 2 (Idea / Secondary): Ephemeral-Key TTL Churn vs. Shared Leases (`v2` baseline -> Part 3 `v3` comparison)**
  - *Purpose:* Quantify the storage write amplification caused by `v2`'s per-key TTL model (individual Raft refresh writes + 500 ms `SyncTicker`) so Part 3 can contrast it directly against `v3`'s shared server-side **Leases**.
  - *What it should do:*
    - Maintain `M ∈ {100, 1_000, 5_000}` active ephemeral keys (for example, `30 s` TTL, refreshed every `10 s` to simulate active heartbeats/ephemeral registrations) on a 3-node `etcd v2.3.8` cluster with no other user traffic.
    - Measure steady-state Raft write rate (committed entries/sec), WAL disk growth (MB/min), snapshot trigger frequency, and leader CPU usage over a fixed window (for example, 60 s).
    - Keep the client workload abstraction clean so Part 3 can attach the same `M` keys to a small number of shared Leases (for example, 1 lease per simulated worker node) and compare WAL bytes/min and Raft writes/sec side by side.
  - *Expected Part 2 takeaway & Part 3 payoff:* Makes per-key TTL write amplification concrete in MB/min of WAL growth and unnecessary snapshot triggers in `v2`, setting up why `v3` decoupled expiration into shared Leases.

## Looking Ahead to Part 3: Requirements for a New Storage Engine

- Highlight the lasting split legacy of `etcd v2`:
  - The consensus and WAL half (`etcd/raft` + segmented `wal`) succeeded so well that it remained the foundation of `etcd v3` and was adopted across the wider Go distributed-systems ecosystem.
  - The live state half (`v2store`) could not be patched into a disk-backed, multi-version database for Kubernetes scale.
- Distill the concrete storage requirements that directly motivated `etcd v3` (without spoiling BoltDB internals yet):
  1. **Off-heap, disk-backed storage** so datasets can exceed RAM comfort zones without Go GC pauses.
  2. **Incremental on-disk updates** instead of stop-the-world `O(N)` tree clones and JSON dumps.
  3. **Flat, lexically sorted binary keyspace** for fast prefix/range scans (`LIST`).
  4. **Multi-version concurrency control (MVCC)** with persistent revision history so `LIST` + `WATCH` streams do not lose history after 1,000 events.
  5. **Atomic multi-key transactions (`Txn`) and shared Leases** to replace single-key CAS and per-key TTL write amplification.
- Bridge to Part 3: how CoreOS co-designed the `v3` gRPC API and storage layer around an in-memory `treeIndex` and a pure-Go on-disk B+tree (`BoltDB`).
