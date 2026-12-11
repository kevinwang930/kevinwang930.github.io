---
title: "Apache Kafka Internals"
date: 2024-06-27T19:16:55+08:00
categories:
- event
- kafka
tags:
- event
- kafka
keywords:
- event
- kafka
#thumbnailImage: //example.com/image.jpg
---
Apache Kafka is a distributed event streaming platform built around an append-only commit log. This post introduces Kafka's cluster topology, then walks through the core implementation of **Apache Kafka 4.4**—covering the server and client network layers, the storage engine (segments, indexes, write/read paths, purgatory, and zero-copy), and the Producer and Consumer clients.

<!--more-->

# 1. Overview & Cluster Topology

At its core, Kafka is a distributed, append-only commit log. Events are organized into **topics**, and each topic is split into one or more ordered **partitions** spread across broker nodes. **Producers** batch records and append them to the tail of a partition's **leader** replica, which assigns each record a monotonically increasing 64-bit **offset** and advances its **Log End Offset (LEO)**.

For fault tolerance, each partition has **follower** replicas on other brokers that continuously pull batches from the leader. Replicas that stay caught up form the **In-Sync Replicas (ISR)**. Once every replica in the ISR has replicated up to an offset, the leader advances the **High Watermark (HW)**—the commit boundary visible to consumers (with `READ_COMMITTED` consumers further bounded by the **Last Stable Offset / LSO** of open transactions).

**Consumers** pull records sequentially by offset and persist their progress in the internal `__consumer_offsets` topic. Different **consumer groups** can read the same topic independently at their own pace, while within a single group each partition is assigned to at most one consumer to scale processing horizontally.

![Topic partitions and producers](images/image.png)

## 1.1 Cluster Topology

A Kafka cluster consists of **broker** nodes that store partition message logs and serve client reads and writes, alongside a **controller** role that manages cluster-wide metadata (broker membership, topic creation, partition leader election, and ISR updates).

For any given partition, one broker hosts the **Leader** replica and other brokers host **Follower** replicas. Replication is **pull-based** rather than push-based:

1. **A (`ProduceRequest`)**: The producer sends a batch to the partition leader (Broker 2).
2. **B (Local append & follower `FetchRequest`)**: The leader appends the batch to its local `Message Log` (`LEO` advances from `3` to `4`) and parks the producer in `DelayedProduce` (for `acks=all`). Followers (Brokers 1 and 3) continuously pull from the leader via `FetchRequest`, carrying their `fetchOffset` and `lastFetchedEpoch` so the leader can verify log consistency before serving data.
3. **C (`FetchResponse` & `HW` advance)**: The leader returns the new records and current `highWatermark` in `FetchResponse`. Followers append the records to their local logs and immediately issue the next `FetchRequest` at offset `4`.
4. **D (`ProduceResponse`)**: Once all ISR followers report `fetchOffset >= 4`, the leader advances `highWatermark` to `4`, completes `DelayedProduce`, and acknowledges the producer.

![Kafka Cluster Partition Message Log Replication](images/kraft-cluster.jpg)

---

# 2. Network

Kafka communicates over persistent TCP connections using a length-delimited binary request/response protocol built directly on **Java NIO** (`Selector` and `KafkaChannel`, shared by both brokers and clients). On the broker side, Kafka uses a **multi-stage Reactor** pipeline to keep socket I/O non-blocking and completely decoupled from disk, replication, and remote-storage work:

1. **Network Threads** (`Processor`) read complete requests from the OS `Socket Receive Buffer` and enqueue them into a bounded **Request Queue** (`RequestChannel`).
2. **IO Threads** (`KafkaRequestHandler`) dequeue requests and execute them against the OS `Page Cache` (`Disk`), delegate cold tiered reads to **Tiered Fetch Threads** (`RemoteLogManager` ↔ `Remote Storage`), or park requests that must wait on peer brokers/data into the **Purgatory Map** (`DelayedOperationPurgatory`).
3. Completed replies are placed on the originating processor's **Response Queue**, where the **Network Thread** flushes them to the `Socket Send Buffer` back to the client.

![Kafka Broker Network and Request Processing Pipeline](images/broker-network.jpg)

## 2.1 Server Network Implementation

In Kafka 4.4, `KafkaRaftServer`, `BrokerServer`, `ControllerServer`, `SocketServer`, and `KafkaApis` live in `core/`, while `BrokerLifecycleManager` and `KRaftMetadataCache` live in `server/` and `metadata/`.

### Server Wiring (`KafkaRaftServer`)

`kafka.Kafka.main()` unconditionally builds a `KafkaRaftServer`. Depending on `process.roles`, `KafkaRaftServer` instantiates an optional `ControllerServer`, an optional `BrokerServer`, and a single `SharedServer`:

```plantuml
@startuml
top to bottom direction

class KafkaRaftServer {
  SharedServer sharedServer
  Option<BrokerServer> broker
  Option<ControllerServer> controller
  startup()
  shutdown()
}

class SharedServer {
  KafkaConfig brokerConfig
  KafkaConfig controllerConfig
  KafkaRaftManager raftManager
  MetadataLoader loader
  SnapshotEmitter snapshotEmitter
  SnapshotGenerator snapshotGenerator
  startForController(listenerInfo)
  startForBroker()
}

class ControllerServer {
  SharedServer sharedServer
  QuorumController controller
  SocketServer socketServer
  ControllerApis controllerApis
  KafkaRequestHandlerPool controllerApisHandlerPool
  KRaftMetadataCache metadataCache
}

class BrokerServer {
  SharedServer sharedServer
  BrokerLifecycleManager lifecycleManager
  SocketServer socketServer
  KafkaApis dataPlaneRequestProcessor
  KafkaRequestHandlerPool dataPlaneRequestHandlerPool
  LogManager logManager
  ReplicaManager replicaManager
  GroupCoordinator groupCoordinator
  TransactionCoordinator transactionCoordinator
  KRaftMetadataCache metadataCache
}

class QuorumController {
  KafkaEventQueue queue
  RaftClient raftClient
  ClusterControlManager clusterControl
  ReplicationControlManager replicationControl
}

class MetadataLoader {
  KafkaEventQueue eventQueue
  MetadataImage image
  Map<String, MetadataPublisher> publishers
}

class KRaftMetadataCache {
  volatile MetadataImage currentImage
}

KafkaRaftServer *-- SharedServer
KafkaRaftServer *-- "0..1" ControllerServer
KafkaRaftServer *-- "0..1" BrokerServer
ControllerServer *-- QuorumController
SharedServer *-- MetadataLoader
BrokerServer o-- KRaftMetadataCache
MetadataLoader ..> KRaftMetadataCache : publishes immutable MetadataImage
@enduml
```

* **`SharedServer`**: Owns the node's `KafkaRaftManager` (networking + Raft log for `__cluster_metadata`), `MetadataLoader`, and `SnapshotGenerator`. Even in combined mode, only one `SharedServer` exists.
* **`ControllerServer` & `QuorumController`**: `QuorumController` executes all cluster state mutations on a single-threaded `KafkaEventQueue`, appending metadata records to `RaftClient` and applying them only after Raft quorum commit. `KafkaRaftServer.startup()` always starts `ControllerServer` before `BrokerServer`, and shuts down `BrokerServer` before `ControllerServer`.
* **`BrokerServer`**: Registers with the active controller via `BrokerLifecycleManager`, catches up on `__cluster_metadata` via `MetadataLoader` (which publishes immutable `MetadataImage` snapshots into lock-free `KRaftMetadataCache`), unfences the broker, and finally opens client traffic via `socketServer.enableRequestProcessing(...)`.

### `SocketServer` Reactor Pipeline

`SocketServer` implements the broker's multi-stage Reactor pipeline:

* **`DataPlaneAcceptor` (1 thread per listener)**: Registers the `ServerSocketChannel` for `OP_ACCEPT`, accepts incoming TCP connections, applies connection quotas, and hands accepted `SocketChannel`s round-robin to `Processor`s via each processor's `newConnections` queue. *(Note: Kafka 4.4 removed the legacy `controlPlaneAcceptor`; `SocketServer` uses `DataPlaneAcceptor` for both broker data-plane listeners and controller listeners.)*
* **`Processor` (`num.network.threads` per listener)**: Each processor runs its own NIO `Selector` loop—reading complete requests from the OS `Socket Receive Buffer` into `RequestChannel.requestQueue`, and writing replies from its private `responseQueue` back to the `Socket Send Buffer`.
* **`RequestChannel`**: Bounded handoff bridge between `Processor` threads and `KafkaRequestHandler` threads, holding `requestQueue` (`ArrayBlockingQueue`) and a prioritized `callbackQueue` for async completions.
* **`KafkaRequestHandlerPool` (`num.io.threads`)**: Worker threads that pull requests from `RequestChannel` and invoke `KafkaApis.handle(request, requestLocal)` (or `ControllerApis` on controllers), enqueueing responses back to the originating `Processor`.

```plantuml
@startuml
top to bottom direction

class SocketServer {
  Map<Endpoint, DataPlaneAcceptor> dataPlaneAcceptors
  RequestChannel dataPlaneRequestChannel
  MemoryPool memoryPool
  ConnectionQuotas connectionQuotas
}

abstract class Acceptor {
  Selector nioSelector
  ServerSocketChannel serverChannel
  List<Processor> processors
  run()
  acceptNewConnections()
}

class DataPlaneAcceptor extends Acceptor

class Processor {
  int id
  Selector selector
  BlockingQueue<SocketChannel> newConnections
  BlockingDeque<Response> responseQueue
  Map<String, Response> inflightResponses
  run()
}

class Selector {
  java.nio.channels.Selector nioSelector
  Map<String, KafkaChannel> channels
  Map<String, NetworkReceive> completedReceives
  List<NetworkSend> completedSends
  poll(timeout)
}

class KafkaChannel {
  NetworkReceive receive
  NetworkSend send
  TransportLayer transportLayer
  ChannelMuteState muteState
}

class RequestChannel {
  ArrayBlockingQueue<BaseRequest> requestQueue
  ArrayBlockingQueue<BaseRequest> callbackQueue
  Map<Integer, Processor> processors
  sendRequest(Request)
  sendResponse(Response)
  receiveRequest(timeout)
}

class KafkaRequestHandlerPool {
  List<KafkaRequestHandler> runnables
}

class KafkaRequestHandler {
  RequestChannel requestChannel
  ApiRequestHandler apis
  RequestLocal requestLocal
  run()
}

class KafkaApis {
  handle(request, requestLocal)
  handleProduceRequest(request, requestLocal)
  handleFetchRequest(request)
}

SocketServer *-- DataPlaneAcceptor
SocketServer *-- RequestChannel
Acceptor *-- Processor : round-robin\nnewConnections
Processor *-- Selector
Selector *-- KafkaChannel
Processor --> RequestChannel : sendRequest / responseQueue
KafkaRequestHandlerPool *-- KafkaRequestHandler
KafkaRequestHandler --> RequestChannel : receiveRequest
KafkaRequestHandler --> KafkaApis : handle()
@enduml
```

Inside `Processor.run()` (`core/src/main/scala/kafka/network/SocketServer.scala`), a single non-blocking loop drives all connections assigned to that processor:

```scala
// SocketServer.scala — Processor.run()
while (shouldRun.get()) {
  configureNewConnections()   // register accepted SocketChannels with OP_READ
  processNewResponses()       // dequeue responses -> channel.setSend (OP_WRITE) or unmute
  poll()                      // selector.poll(...) executes non-blocking NIO reads/writes
  processCompletedReceives()  // mute channel -> requestChannel.sendRequest(req)
  processCompletedSends()     // remove inflight response -> unmute channel (re-enable OP_READ)
  processDisconnected()
  closeExcessConnections()
}
```

Two details make this loop safe and predictable:
1. **Strict per-connection ordering**: When `processCompletedReceives()` finishes reading a request from a channel, it calls `selector.mute(connectionId)` (clearing `OP_READ`) until `processCompletedSends()` finishes sending that request's response. A single connection never has two requests racing across worker threads.
2. **Backpressure via `MemoryPool`**: If `RequestChannel` fills up or `MemoryPool.tryAllocate(...)` fails, `KafkaChannel.read()` mutes the channel until memory is released by `KafkaRequestHandler`'s `finally { request.releaseBuffer() }`.

Each worker thread in `KafkaRequestHandler.run()` (`core/src/main/scala/kafka/server/KafkaRequestHandler.scala`) drains `callbackQueue` with priority before polling `requestQueue`:

```scala
// KafkaRequestHandler.scala — core loop
while (!stopped) {
  val req = requestChannel.receiveRequest(300) // prioritizes callbackQueue over requestQueue
  req match {
    case _: ShutdownRequest => completeShutdown(); return
    case callback: CallbackRequest =>
      callback.fun().accept(requestLocal)
      apis.tryCompleteActions()
    case request: Request =>
      try {
        apis.handle(request, requestLocal)
      } finally {
        request.releaseBuffer() // returns buffer to SocketServer.memoryPool
      }
    case null => // idle
  }
}
```

## 2.2 Client Network Implementation (`NetworkClient`)

Producer, Consumer, and Admin clients share the same non-blocking NIO engine (`NetworkClient`) and immutable metadata cache (`Metadata` / `MetadataSnapshot`):

```plantuml
@startuml
top to bottom direction

interface KafkaClient {
  boolean ready(Node node, long now)
  void send(ClientRequest request, long now)
  List<ClientResponse> poll(long timeout, long now)
  void wakeup()
}

class NetworkClient implements KafkaClient {
  Selectable selector
  MetadataUpdater metadataUpdater
  ClusterConnectionStates connectionStates
  InFlightRequests inFlightRequests
  ApiVersions apiVersions
}

class Selector {
  java.nio.channels.Selector nioSelector
  Map<String, KafkaChannel> channels
  poll(timeout)
}

class ClusterConnectionStates {
  Map<String, NodeConnectionState> nodeState
}

class InFlightRequests {
  int maxInFlightRequestsPerConnection
  Map<String, Deque<InFlightRequest>> requests
}

class Metadata {
  volatile MetadataSnapshot metadataSnapshot
  int updateVersion
  long lastRefreshMs
  Cluster fetch()
  updatePartitionLeadership(...)
}

class MetadataSnapshot {
  Cluster clusterInstance
  Map<TopicPartition, PartitionMetadata> metadataByPartition
  Map<Integer, Node> nodes
  Map<String, Uuid> topicIds
}

NetworkClient *-- Selector
NetworkClient *-- ClusterConnectionStates
NetworkClient *-- InFlightRequests
NetworkClient o-- Metadata : via DefaultMetadataUpdater
Metadata *-- MetadataSnapshot
@enduml
```

* **`ClusterConnectionStates`**: Tracks per-broker connection lifecycle (`DISCONNECTED` → `CONNECTING` → `CHECKING_API_VERSIONS` → `READY`) with exponential reconnect backoff and DNS IP rotation.
* **`InFlightRequests`**: Maintains a FIFO `Deque<InFlightRequest>` per broker, capping pipelined requests at `max.in.flight.requests.per.connection`.
* **`Metadata` & `MetadataSnapshot`**: Shared between application and I/O threads. Readers access `metadata.fetch()` lock-free via `volatile MetadataSnapshot`. In Kafka 4.x (KIP-951), `ProduceResponse` and `FetchResponse` also carry `currentLeader` info so clients update leadership via `metadata.updatePartitionLeadership(...)` without waiting for a full `Metadata` RPC.

---

# 3. Storage

Kafka treats the filesystem as a first-class, high-throughput storage layer rather than a slow fallback, relying on four core design principles:

* **Append-only sequential I/O**: Every partition is stored as an ordered, append-only commit log split into immutable **segments** plus one append-only active segment at the tail—turning all writes into sequential appends and allowing O(1) retention cleanup by simply deleting old segment files.
* **OS Page Cache over JVM heap**: Kafka avoids caching message data inside the JVM (eliminating GC overhead and keeping cache warm across broker restarts). Writes land in the Linux **OS page cache** and are flushed asynchronously in the background, while durability comes from in-sync replication across brokers rather than per-message `fsync`.
* **Sparse indexes & zero-copy transfer**: Compact memory-mapped sparse indexes map offsets and timestamps to physical file positions, and because the on-disk batch layout matches the network wire format, reads stream directly from the OS page cache to the socket via `sendfile` without copying bytes into user space.
* **Local + optional Tiered Storage**: Recent hot segments live on local disks for low-latency tail reads, while older closed segments can optionally be offloaded to remote object storage without changing how clients consume by offset.

## 3.1 Local Storage Structure (Directories, Segments & Indexes)

Rather than storing a partition as one giant ever-growing file, Kafka splits every partition log into a sequence of fixed-size **Log Segments**—immutable **inactive segments** followed by a single append-only **active segment** at the tail:

![Kafka Partition Log Segments](images/log-segments.jpg)

### On-Disk Directory Layout (`log.dirs`)

On a broker's local disk, each `log.dirs` root holds broker-wide offset checkpoints alongside one subdirectory per partition replica named `<topic>-<partition>` (corresponding to one `UnifiedLog` instance):

```text
/var/lib/kafka/data/                          # log.dirs root
├── meta.properties                           # cluster.id, node.id, directory.id
├── replication-offset-checkpoint             # per-partition High Watermark (HW)
├── recovery-point-offset-checkpoint          # per-partition last flushed offset
├── log-start-offset-checkpoint               # per-partition earliest available offset
├── cleaner-offset-checkpoint                 # log compaction progress
└── orders-0/                                 # <topic>-<partition> (one UnifiedLog)
    ├── partition.metadata                    # binds directory to topic UUID (KIP-516)
    ├── leader-epoch-checkpoint               # (leaderEpoch -> startOffset) map for truncation
    ├── 00000000000000000000.log              # Inactive Segment 1: offsets 0..99,999
    ├── 00000000000000000000.index            # Sparse offset index (8 B/entry, mmap)
    ├── 00000000000000000000.timeindex        # Sparse timestamp index (12 B/entry, mmap)
    ├── 00000000000000000000.txnindex         # Aborted txn ranges (created only if needed)
    ├── 00000000000000100000.log              # Inactive Segment 2: offsets 100,000..199,999
    ├── 00000000000000100000.index
    ├── 00000000000000100000.timeindex
    ├── 00000000000000100000.snapshot         # ProducerStateManager snapshot at segment roll
    ├── 00000000000000200000.log              # Active Segment 3: offsets 200,000.. (Next Write / LEO)
    ├── 00000000000000200000.index
    └── 00000000000000200000.timeindex
```

### Active vs. Inactive Segments & Segment Rolling

* **20-digit `baseOffset` naming**: Every segment's files are prefixed with the 20-digit zero-padded offset of its first record (e.g., `00000000000000100000.log` starts at offset `100,000`). In memory, `LocalLog` indexes all segments in a `ConcurrentSkipListMap<Long, LogSegment>` keyed by `baseOffset`, so locating the segment for any offset is an O(log S) `floorEntry` lookup.
* **Only the active segment accepts writes**: All appends go sequentially to the tail (`Next Write / LEO`) of the highest-offset segment, while older inactive segments are strictly read-only.
* **Rolling (`UnifiedLog.maybeRoll`)**: Kafka rolls a new active segment when the current one hits `segment.bytes` (default **1 GiB**), exceeds `segment.ms` (default **7 days**), or its `.index`/`.timeindex` reaches `segment.index.bytes` (default **10 MiB**). On roll, the old segment's pre-allocated index files are trimmed to their exact used size, and a `.snapshot` file persists `ProducerStateManager` state so broker restart does not have to replay older segments.
* **O(1) retention & safe compaction**: Because old segments are immutable files, time/size retention (`retention.ms` / `retention.bytes`) simply renames expired segments to `.deleted` and unlinks them in O(1) without touching active writes. Similarly, log compaction (`cleanup.policy=compact`) rewrites only inactive segments into `.cleaned` → `.swap` files before atomically swapping them in.

### Core Storage Classes & Per-Partition Files

```plantuml
@startuml
top to bottom direction

class LogManager {
  Map<TopicPartition, UnifiedLog> currentLogs
}

class UnifiedLog {
  Object lock
  LocalLog localLog
  ProducerStateManager producerStateManager
  LeaderEpochFileCache leaderEpochCache
  volatile LogOffsetMetadata highWatermarkMetadata
  appendAsLeader(records, ...)
  read(startOffset, maxLength, isolation, minOneMessage)
}

class LocalLog {
  LogSegments segments
  volatile LogOffsetMetadata nextOffsetMetadata
  append(lastOffset, records)
  read(startOffset, maxLength, minOneMessage, maxOffsetMetadata, includeAbortedTxns)
}

class LogSegment {
  long baseOffset
  FileRecords log
  LazyIndex<OffsetIndex> lazyOffsetIndex
  LazyIndex<TimeIndex> lazyTimeIndex
  TransactionIndex txnIndex
  append(largestOffset, records)
  read(startOffset, maxSize, maxPositionOpt, minOneMessage)
}

LogManager *-- UnifiedLog
UnifiedLog *-- LocalLog
LocalLog *-- "1..*" LogSegment : ConcurrentSkipListMap<baseOffset, LogSegment>
@enduml
```

| File | Class | On-Disk Layout & Purpose |
|---|---|---|
| `.log` | `FileRecords` | Sequential `RecordBatch` frames written via `FileChannel` directly into OS page cache. |
| `.index` | `OffsetIndex` | Memory-mapped (`MappedByteBuffer`) **sparse** index: 8 bytes/entry (`4B relativeOffset` + `4B physicalPosition`), appended once every `index.interval.bytes` (default 4 KiB). |
| `.timeindex` | `TimeIndex` | Memory-mapped sparse index: 12 bytes/entry (`8B timestamp` + `4B relativeOffset`), used for timestamp-based offset lookup and retention. |
| `.txnindex` | `TransactionIndex` | Records aborted transaction ranges (`firstOffset`, `lastOffset`, `producerId`) so `READ_COMMITTED` consumers can filter out aborted batches. |
| `.snapshot` | `ProducerStateManager` | Persists active `(producerId, epoch, lastSequence)` state at segment roll boundaries for fast idempotent/transactional recovery. |
| `leader-epoch-checkpoint` | `LeaderEpochFileCache` | Maps `(leaderEpoch -> startOffset)` so followers can detect and truncate divergent logs after leader failover. |
| `partition.metadata` | `PartitionMetadataFile` | Stores the topic's immutable UUID (`KIP-516`) so recreated topics with the same name never collide on disk. |

Because `.index` stores 4-byte **relative offsets** (`offset - baseOffset`) sparsely every 4 KiB rather than indexing every single message, a 1 GiB `.log` segment typically needs only a few megabytes of index data—keeping the hot tail pinned in OS page cache.

## 3.2 Write Path (Deep Dive)

A produce request goes through four phases on the leader broker: **validation & local append**, **delayed ack parking (if `acks=all`)**, **follower fetch & HW advancement**, and **response completion**.

```plantuml
@startuml
participant "Producer" as P
participant "SocketServer /\nKafkaApis" as API
participant "ReplicaManager /\nPartition" as RM
participant "UnifiedLog /\nLogSegment" as LOG
participant "DelayedProduce\nPurgatory" as PURG
participant "Follower\nReplicaFetcherThread" as FOL

== 1. Local Append on Leader ==
P -> API ++ : ProduceRequest (acks=-1)
API -> RM ++ : handleProduceAppend() -> appendRecords()
RM -> RM : Partition.appendRecordsToLeader()\n[check min.insync.replicas under readLock]
RM -> LOG ++ : UnifiedLog.appendAsLeader()\n[synchronized(lock)]
LOG -> LOG : LogValidator: validate CRC & assign offsets\nmaybeRoll() & ProducerStateManager check
LOG -> LOG : LocalLog.append() -> LogSegment.append()\nFileRecords.append() (OS page cache)\nOffsetIndex / TimeIndex sparse update
LOG --> RM -- : LogAppendInfo (lastOffset, LEO++)

== 2. Park in Purgatory (Non-Blocking) ==
RM -> PURG ++ : tryCompleteElseWatch(DelayedProduce,\nrequiredOffset = lastOffset + 1)
PURG -> PURG : add to sharded Watchers &\nTimingWheel (request.timeout.ms)
PURG --> RM -- : parked (handler thread freed!)
deactivate RM
deactivate API

== 3. Follower Replication & High Watermark ==
FOL -> API ++ : FetchRequest (replicaId, fetchOffset=followerLEO)
API -> RM ++ : fetchMessages() -> Partition.fetchRecords()
RM -> LOG : read from local log (isolation=LOG_END)
RM -> RM : updateFollowerFetchState()\n1. update follower LEO\n2. maybeExpandIsr()\n3. maybeIncrementLeaderHW() [min LEO in ISR]
RM -> PURG ++ : tryCompleteDelayedRequests()\n-> checkAndComplete(TopicPartitionKey)
PURG -> PURG : DelayedProduce.tryComplete()\nleaderLog.highWatermark >= requiredOffset?
PURG -> API : onComplete() -> sendResponse(ProduceResponse)
API --> P : ProduceResponse (baseOffset, Errors.NONE)
deactivate PURG
RM --> API -- : FetchResponse (batches, leaderHW)
API --> FOL -- : FetchResponse -> appendAsFollower()
@enduml
```

### Step 1: Validation, Offset Assignment & Disk Append

1. **`KafkaApis.handleProduceRequest`** validates authorization and batch format, registers a `sendResponseCallback` (which enforces quotas and calls `requestChannel.sendResponse`), and invokes `replicaManager.handleProduceAppend(...)`.
2. **`ReplicaManager.appendRecords`** validates `requiredAcks` (`-1`, `0`, or `1`) and calls `appendRecordsToLeader` → `appendToLocalLog` → `Partition.appendRecordsToLeader`.
3. **`Partition.appendRecordsToLeader`** acquires `leaderIsrUpdateLock.readLock()`, verifies `inSyncSize >= min.insync.replicas` when `requiredAcks == -1` (otherwise throws `NotEnoughReplicasException`), calls `leaderLog.appendAsLeader(...)`, and calls `maybeIncrementLeaderHW(leaderLog)` (which immediately advances HW if `ISR.size == 1`).
4. **`UnifiedLog.append`** acquires the partition's `synchronized (lock)` monitor and executes:
   * `LogValidator.validateMessagesAndAssignOffsets(...)`: verifies CRC, decompresses only when necessary (e.g., timestamp validation or compression conversion), and assigns sequential offsets starting at `localLog.logEndOffset()`.
   * `maybeRoll(...)`: rolls a new active `LogSegment` if the current segment cannot fit the batch or exceeded its roll time.
   * `analyzeAndValidateProducerState(...)`: checks `ProducerStateManager` for idempotent sequence numbers (detecting duplicates or `OutOfOrderSequenceException`) and transaction state.
   * `localLog.append(lastOffset, validRecords)`: delegates to `segments.activeSegment().append(...)` and advances `nextOffsetMetadata` (LEO = `lastOffset + 1`).
5. **`LogSegment.append`** (`storage/src/main/java/org/apache/kafka/storage/internals/log/LogSegment.java`) writes sequentially to `FileRecords` (`FileChannel`) and updates sparse indexes only when `bytesSinceLastIndexEntry > indexIntervalBytes`:

```java
// LogSegment.java — sequential append + sparse index update
public void append(long largestOffset, MemoryRecords records) throws IOException {
    if (records.sizeInBytes() > 0) {
        int physicalPosition = log.sizeInBytes();
        ensureOffsetInRange(largestOffset);
        log.append(records); // FileRecords.append -> records.writeFullyTo(FileChannel)
        for (RecordBatch batch : records.batches()) {
            long batchMaxTimestamp = batch.maxTimestamp();
            long batchLastOffset = batch.lastOffset();
            if (batchMaxTimestamp > maxTimestampSoFar()) {
                maxTimestampAndOffsetSoFar = new TimestampOffset(batchMaxTimestamp, batchLastOffset);
            }
            if (bytesSinceLastIndexEntry > indexIntervalBytes) {
                offsetIndex().append(batchLastOffset, physicalPosition);
                timeIndex().maybeAppend(maxTimestampSoFar(), shallowOffsetOfMaxTimestampSoFar());
                bytesSinceLastIndexEntry = 0;
            }
            int sizeInBytes = batch.sizeInBytes();
            physicalPosition += sizeInBytes;
            bytesSinceLastIndexEntry += sizeInBytes;
        }
    }
}
```

Note that Kafka does **not** call `fsync` on every write by default—durability relies on **in-sync replication across brokers** while the OS flushes dirty page-cache pages asynchronously in the background.

### Step 2: `acks` Semantics & Purgatory (`TimingWheel`)

After `appendToLocalLog` returns, `ReplicaManager.appendRecords` handles the three `acks` modes:

* **`acks=0`**: Immediately sends a `NoOpResponse` (no response sent over the wire; unmutes the channel).
* **`acks=1`**: Immediately invokes `sendResponseCallback` with the assigned `baseOffset`—durability is only the leader's local page cache.
* **`acks=-1` (`all`)**: `ReplicaManager.maybeAddDelayedProduce` creates a `DelayedProduce` waiting for `requiredOffset = lastOffset + 1` and registers it in **`delayedProducePurgatory`** via `tryCompleteElseWatch(...)`, freeing the `KafkaRequestHandler` thread immediately.

**How `DelayedOperationPurgatory` works** (`server-common/src/main/java/org/apache/kafka/server/purgatory/`):
* **512 Sharded Watcher Lists**: Keyed by `TopicPartitionOperationKey` so unrelated partitions never contend on watcher locks. `safeTryCompleteOrElse` checks completion *before and after* inserting into the watch list to eliminate lost wakeups.
* **Hierarchical `TimingWheel` (`SystemTimer`)**: Tracks request timeouts in O(1) insertion/deletion without per-request threads. The base wheel has `tickMs = 1` and `wheelSize = 20` (covering 20 ms); longer timeouts cascade into lazily created overflow wheels (`tickMs = 20 ms`, `400 ms`, `8000 ms`, ...). A single `DelayQueue<TimerTaskList>` wakes the `ExpiredOperationReaper` thread only when a non-empty bucket expires—avoiding busy ticking.

### Step 3: Follower Replication & HW Advancement

Each follower runs a `ReplicaFetcherThread` (`core/src/main/scala/kafka/server/ReplicaFetcherThread.scala`) that loops `maybeTruncate()` → `maybeFetch()`, sending standard `FetchRequest`s containing its `replicaId` and `fetchOffset = followerLEO` to the leader:

1. On the leader, `Partition.fetchRecords` serves batches up to `LOG_END` and calls **`Partition.updateFollowerFetchState(...)`**.
2. `updateFollowerFetchState` records the follower's fetch offset as its new LEO, calls `maybeExpandIsr(replica)` if an out-of-sync follower has caught up, and invokes **`maybeIncrementLeaderHW(...)`**.
3. `maybeIncrementLeaderHW` computes `newHW = min(leaderLEO, min(followerLEO for follower in ISR))` and advances `leaderLog.highWatermark`.
4. Whenever the leader's HW advances, `Partition.tryCompleteDelayedRequests()` calls `checkAndComplete(TopicPartitionKey)` on both `delayedProducePurgatory` and `delayedFetchPurgatory`.
5. `DelayedProduce.tryComplete()` calls `Partition.checkEnoughReplicasReachOffset(requiredOffset)`: once `leaderLog.highWatermark >= requiredOffset`, it marks the operation complete (`forceComplete()`), cancels its `TimingWheel` entry, and invokes `onComplete()` → `requestChannel.sendResponse(ProduceResponse)`.
6. Meanwhile, on the follower, `ReplicaFetcherThread.processPartitionData` appends the fetched batches via `UnifiedLog.appendAsFollower` (preserving leader-assigned offsets without re-assigning) and updates its local HW from the `FetchResponse`.

## 3.3 Read Path (Deep Dive)

Kafka's read path is engineered to avoid JVM heap copies: it locates the exact byte range using a page-cache-friendly binary search over the sparse `OffsetIndex`, wraps the range in a lazy `FileRecords` slice, parks in `DelayedFetch` if needed, and streams bytes directly from the OS page cache to the socket via **`sendfile`**.

```plantuml
@startuml
participant "Consumer" as C
participant "SocketServer /\nKafkaApis" as API
participant "ReplicaManager /\nPartition" as RM
participant "UnifiedLog /\nLocalLog" as LOG
participant "LogSegment /\nOffsetIndex" as SEG
participant "DelayedFetch\nPurgatory" as PURG
participant "PlaintextTransportLayer" as TX

C -> API ++ : FetchRequest (offset, minBytes, maxWaitMs, isolation)
API -> RM ++ : fetchMessages() -> readFromLog()
RM -> LOG ++ : Partition.readRecords() -> UnifiedLog.read(FetchIsolation)
LOG -> LOG : cap maxOffsetMetadata:\nLOG_END | HIGH_WATERMARK | TXN_COMMITTED (LSO)
LOG -> SEG ++ : segments.floorSegment(startOffset) -> LogSegment.read()
SEG -> SEG : 1. OffsetIndex.lookup() [warm-section binary search]\n2. FileRecords.searchForOffsetFromPosition() [linear scan]\n3. FileRecords.slice(startPos, fetchSize) [zero-copy view]
SEG --> LOG -- : FetchDataInfo (FileRecords slice)
LOG --> RM -- : LogReadResult

alt readableBytes < fetch.min.bytes && maxWaitMs > 0
  RM -> PURG ++ : tryCompleteElseWatch(DelayedFetch)
  note over PURG : Woken by Produce / HW advance\nor TimingWheel expiry
  PURG -> RM : onComplete() -> readFromLog(readFromPurgatory=true)
  deactivate PURG
end

RM -> API -- : sendResponse(FetchResponse with FileRecords slice)
API -> TX ++ : SendBuilder -> MultiRecordsSend -> DefaultRecordsSend\n-> FileRecords.writeTo() -> transferFrom()
TX -> C -- : FileChannel.transferTo(pos, count, socketChannel)\n[OS page cache -> NIC sendfile, 0 JVM heap copies]
deactivate API
@enduml
```

### Step 1: Visibility Boundaries (`FetchIsolation`)

`KafkaApis.handleFetchRequest` creates an incremental/full `FetchContext` via `FetchManager` (avoiding repeating unchanged partition metadata on every fetch), maps the request to a `FetchIsolation`, and calls `ReplicaManager.fetchMessages` → `Partition.readRecords` → `UnifiedLog.read` (`storage/src/main/java/org/apache/kafka/storage/internals/log/UnifiedLog.java`):

```java
// UnifiedLog.java — visibility cap by FetchIsolation
public FetchDataInfo read(long startOffset, int maxLength,
                          FetchIsolation isolation, boolean minOneMessage) throws IOException {
    checkLogStartOffset(startOffset);
    LogOffsetMetadata maxOffsetMetadata = switch (isolation) {
        case LOG_END        -> localLog.logEndOffsetMetadata();    // Follower replicas
        case HIGH_WATERMARK -> fetchHighWatermarkMetadata();       // READ_UNCOMMITTED consumers
        case TXN_COMMITTED  -> fetchLastStableOffsetMetadata();    // READ_COMMITTED consumers
    };
    return localLog.read(startOffset, maxLength, minOneMessage,
                         maxOffsetMetadata, isolation == FetchIsolation.TXN_COMMITTED);
}
```

When `isolation == TXN_COMMITTED`, `LocalLog.read` also collects aborted transaction metadata from `.txnindex` (`segment.collectAbortedTxns(...)`) so the consumer can discard aborted batches locally.

### Step 2: Sparse Index Lookup & Page-Cache-Friendly Binary Search

`LocalLog.read` finds the target `LogSegment` in O(log S) via `segments.floorSegment(startOffset)` (`ConcurrentSkipListMap.floorEntry`), then calls `LogSegment.read(...)`:

```java
// LogSegment.java — offset translation and zero-copy FileRecords slice
LogOffsetPosition translateOffset(long offset, int startingFilePosition) throws IOException {
    OffsetPosition mapping = offsetIndex().lookup(offset);
    return log.searchForOffsetFromPosition(offset, Math.max(mapping.position(), startingFilePosition));
}

public FetchDataInfo read(long startOffset, int maxSize,
                          Optional<Long> maxPositionOpt, boolean minOneMessage) throws IOException {
    LogOffsetPosition startOffsetAndSize = translateOffset(startOffset);
    if (startOffsetAndSize == null) return null;
    int startPosition = startOffsetAndSize.position;
    int adjustedMaxSize = minOneMessage ? Math.max(maxSize, startOffsetAndSize.size) : maxSize;
    int fetchSize = Math.min((int) (maxPositionOpt.get() - startPosition), adjustedMaxSize);
    // Returns a lightweight FileRecords view sharing the FileChannel — no bytes read yet
    return new FetchDataInfo(offsetMetadata, log.slice(startPosition, fetchSize), ...);
}
```

Two subtle optimizations make this lookup fast under high throughput:

1. **Warm-Section Binary Search (`AbstractIndex.indexSlotRangeFor`)**: Standard binary search over a large `mmap`'d `.index` file repeatedly touches the midpoint of the file, triggering OS page faults if older index pages were evicted. Kafka defines `warmEntries = 8192 / entrySize` (**1,024 entries** for `OffsetIndex`, i.e., the last 8 KiB / ~2–3 OS pages). If `targetOffset > entry[entries - 1 - warmEntries]`, binary search runs **only inside the warm tail**, avoiding cold page faults completely on real-time consumers.
2. **Short Linear Scan + Lazy Slice**: `OffsetIndex.lookup` returns the largest indexed offset `<= startOffset` and its byte position. `FileRecords.searchForOffsetFromPosition` scans batch headers forward from that position (at most ~`index.interval.bytes`, default 4 KiB) to find the exact batch, and `FileRecords.slice(startPosition, fetchSize)` returns a view holding `(fileChannel, start, end)` with **zero heap allocation for record payloads**.

### Step 3: Long Polling via `DelayedFetch`

If the initial `readFromLog` finds fewer than `fetch.min.bytes` readable bytes (and `fetch.max.wait.ms > 0`, with no errors or diverging epoch), `ReplicaManager.fetchMessages` does not waste CPU spinning or sending empty responses. It parks a **`DelayedFetch`** (`core/src/main/scala/kafka/server/DelayedFetch.scala`) in `delayedFetchPurgatory`:

* `DelayedFetch.tryComplete()` is triggered whenever a produce append or HW advancement calls `tryCompleteDelayedRequests()`. It checks whether enough bytes have accumulated across the watched partitions (`>= fetch.min.bytes`)—or completes immediately if leadership changed, a segment rolled/truncated, or the `TimingWheel` timer (`fetch.max.wait.ms`) expired.
* On completion, `DelayedFetch.onComplete()` re-runs `replicaManager.readFromLog(..., readFromPurgatory = true)` to grab the fresh `FileRecords` slices and sends the `FetchResponse`.

### Step 4: Zero-Copy Network Transfer (`sendfile`)

When `Processor` writes the `FetchResponse` to the client socket, `SendBuilder.writeRecords(...)` keeps the `FileRecords` slice out of the JVM heap by wrapping it in `DefaultRecordsSend` inside a `MultiRecordsSend`. On `OP_WRITE`:

```text
Processor -> Selector.poll() -> KafkaChannel.write()
  -> MultiRecordsSend.writeTo(transportLayer)
    -> DefaultRecordsSend.writeTo()
      -> FileRecords.writeTo(destChannel, offset, length)
        -> destChannel.transferFrom(fileChannel, start + offset, count)
```

For `PLAINTEXT` connections, `PlaintextTransportLayer.transferFrom` (`clients/src/main/java/org/apache/kafka/common/network/PlaintextTransportLayer.java`) invokes Java NIO's `FileChannel.transferTo`:

```java
// PlaintextTransportLayer.java
@Override
public long transferFrom(FileChannel fileChannel, long position, long count) throws IOException {
    return fileChannel.transferTo(position, count, socketChannel); // Linux sendfile(2)
}
```

On Linux, `transferTo` issues `sendfile(2)`, copying bytes directly from the kernel **OS page cache** to the **NIC socket buffer** (via DMA scatter-gather) with **zero copies into user-space JVM heap** and minimal context switches.

> **TLS/SSL caveat**: For encrypted listeners (`SslTransportLayer.transferFrom`), the kernel cannot encrypt data directly during `sendfile`, so Kafka reads chunks into a reusable 32 KiB direct `ByteBuffer` (`fileChannelBuffer`) for `SSLEngine` encryption before writing to the socket.

---

# 4. Client Internals

## 4.1 Producer Internals

`KafkaProducer` is **thread-safe** and decouples caller threads from network I/O using a two-thread pipeline:

1. **Application Threads (`KafkaProducer.send`)**: Run interceptors, serialize key/value, select a partition, and append into per-partition `ProducerBatch` deques inside **`RecordAccumulator`** (allocating memory from **`BufferPool`**). `send()` returns a `Future<RecordMetadata>` immediately without waiting for network I/O.
2. **Single Background `Sender` I/O Thread (`SenderThread`)**: Polls `RecordAccumulator` for ready batches, groups them by destination **leader broker**, sends pipelined `ProduceRequest`s via `NetworkClient`, handles retries/idempotence via `TransactionManager`, invokes user callbacks, and returns `ByteBuffer`s to `BufferPool`.

```plantuml
@startuml
top to bottom direction

class KafkaProducer<K, V> {
  ProducerMetadata metadata
  RecordAccumulator accumulator
  Sender sender
  Thread ioThread
  TransactionManager transactionManager
  Serializer<K> keySerializer
  Serializer<V> valueSerializer
  Future<RecordMetadata> send(record, callback)
}

class RecordAccumulator {
  CopyOnWriteMap<String, TopicInfo> topicInfoMap
  BufferPool free
  IncompleteBatches incomplete
  append(...)
  ready(metadataSnapshot, now)
  drain(metadataSnapshot, nodes, maxSize, now)
}

class TopicInfo {
  ConcurrentMap<Integer, Deque<ProducerBatch>> batches
  BuiltInPartitioner builtInPartitioner
}

class BufferPool {
  long totalMemory
  int poolableSize
  Deque<ByteBuffer> free
  Deque<Condition> waiters
  allocate(size, maxTimeToBlockMs)
  deallocate(buffer, size)
}

class ProducerBatch {
  MemoryRecordsBuilder recordsBuilder
  List<Thunk> thunks
  ProduceRequestResult produceFuture
}

class Sender {
  KafkaClient client
  RecordAccumulator accumulator
  TransactionManager transactionManager
  runOnce()
  sendProducerData(now)
  handleProduceResponse(response, batches, now)
}

class TransactionManager {
  ProducerIdAndEpoch producerIdAndEpoch
  TxnPartitionMap txnPartitionMap
  PriorityQueue<TxnRequestHandler> pendingRequests
}

KafkaProducer *-- RecordAccumulator
KafkaProducer *-- Sender
KafkaProducer o-- TransactionManager
RecordAccumulator *-- TopicInfo
TopicInfo *-- ProducerBatch
RecordAccumulator *-- BufferPool
Sender --> RecordAccumulator : ready() / drain()
Sender --> TransactionManager : PID / seq / txn RPCs
@enduml
```

### Send & Batching Path (`KafkaProducer.doSend` → `RecordAccumulator`)

```java
// KafkaProducer.java — doSend() core flow
ClusterAndWaitTime clusterAndWaitTime = waitOnMetadata(record.topic(), record.partition(), nowMs, maxBlockTimeMs);
byte[] serializedKey   = keySerializerPlugin.get().serialize(record.topic(), record.headers(), record.key());
byte[] serializedValue = valueSerializerPlugin.get().serialize(record.topic(), record.headers(), record.value());

// Explicit partition -> key hash -> BuiltInPartitioner (adaptive sticky)
int partition = partition(record, serializedKey, serializedValue, clusterAndWaitTime.cluster);

RecordAppendResult result = accumulator.append(record.topic(), partition, timestamp,
        serializedKey, serializedValue, headers, appendCallbacks, remainingWaitMs, nowMs, cluster);

if (transactionManager != null) {
    transactionManager.maybeAddPartition(appendCallbacks.topicPartition());
}
if (result.batchIsFull || result.newBatchCreated) {
    this.sender.wakeup(); // wakes NetworkClient.selector immediately
}
return result.future;
```

Key mechanics inside `RecordAccumulator`:
* **Adaptive Sticky Partitioning (`BuiltInPartitioner`, KIP-794)**: For keyless records, the producer sticks to one partition until `batch.size` bytes are accumulated (maximizing batch efficiency), then picks the next partition inversely weighted by each partition's queue depth—automatically steering traffic away from slower brokers.
* **Lock-Friendly `BufferPool`**: `RecordAccumulator.append()` attempts `tryAppend()` under the partition deque lock; if a new batch is needed, it **releases the deque lock before calling `BufferPool.allocate()`** so waiting for memory never blocks `Sender` from draining existing batches. Buffers of exact `batch.size` are recycled in `BufferPool.free` to avoid GC pressure; if `buffer.memory` is exhausted, callers wait in a FIFO `Condition` queue up to `max.block.ms`.

### Background I/O Loop (`Sender.runOnce`) & Idempotence

```java
// Sender.java — runOnce()
void runOnce() {
    if (transactionManager != null) {
        transactionManager.maybeResolveSequences();
        if (transactionManager.hasFatalError()) { ... return; }
        transactionManager.bumpIdempotentEpochAndResetIdIfNeeded();
        if (maybeSendAndPollTransactionalRequest()) {
            return; // prioritize InitProducerId / AddPartitions / EndTxn
        }
    }
    long currentTimeMs = time.milliseconds();
    long pollTimeout = sendProducerData(currentTimeMs); // ready() -> drain() -> client.send()
    client.poll(pollTimeout, currentTimeMs);            // NIO I/O + handleProduceResponse()
}
```

1. **`accumulator.ready()`** returns broker nodes that have at least one partition with a full batch (`deque.size() > 1 || batch.isFull()`), a batch older than `linger.ms`, memory pressure (`free.queued() > 0`), or an active `flush()`.
2. **`accumulator.drain()`** round-robins across partitions owned by each ready broker (up to `max.request.size`), assigns **`ProducerIdAndEpoch`** and monotonic per-partition **sequence numbers** from `TransactionManager`, seals each `ProducerBatch` (`batch.close()`), and groups them into one `ProduceRequest` per broker.
3. **Idempotence & Transactions (`TransactionManager`)**: Enabled by default in Kafka 4.4 (`enable.idempotence=true`). The broker's `ProducerStateManager` tracks the last 5 sequence numbers per `(ProducerId, Partition)`—allowing up to `max.in.flight.requests.per.connection=5` while guaranteeing **no duplicates** and **strict per-partition ordering** even across retries. For multi-partition atomic writes, `TransactionManager` drives the transactional state machine (`FindCoordinator` → `InitProducerId` → `AddPartitionsToTxn` → `EndTxn`) prioritized ahead of data sends.

### Key Producer Configs (Kafka 4.4 Defaults)

| Config | Default (4.4) | Role |
|---|---|---|
| `acks` | `all` (`-1`) | Wait for all ISR replicas before acknowledging (`0`, `1`, `all`). |
| `enable.idempotence` | `true` | Deduplicates retries and preserves per-partition ordering via PID + sequence numbers. |
| `batch.size` | `16384` (16 KiB) | Target upper bound per partition `ProducerBatch` (and `BufferPool` poolable buffer size). |
| `linger.ms` | `5` ms | Time to wait for more records to fill a batch before sending *(changed from 0 to 5 ms in Kafka 4.0 / KIP-1030)*. |
| `buffer.memory` | `32 MiB` | Total memory managed by `BufferPool` across all pending batches. |
| `max.in.flight.requests.per.connection` | `5` | Maximum unacknowledged pipelined requests per broker (`<= 5` required for idempotence). |
| `delivery.timeout.ms` | `120000` ms | Upper bound on total time from `send()` to ack (including retries and backoff). |
| `partitioner.adaptive.partitioning.enable` | `true` | Enables queue-depth-aware sticky partitioning in `BuiltInPartitioner`. |

## 4.2 Consumer Internals

Unlike `KafkaProducer`, `KafkaConsumer` is **not thread-safe** (enforced via `acquireAndEnsureOpen()`).

In **Kafka 4.4**, `KafkaConsumer` is a thin facade that uses `ConsumerDelegateCreator` to select one of two implementations based on `group.protocol`:

* **`ClassicKafkaConsumer` (`group.protocol=classic`, default)**: Single-threaded poll loop driving `ConsumerCoordinator` (`JoinGroup`/`SyncGroup` client-side rebalancing + a separate background heartbeat thread) and `Fetcher`.
* **`AsyncKafkaConsumer` (`group.protocol=consumer`, KIP-848)**: Decoupled two-thread design where the **Application Thread** communicates via thread-safe event queues and `FetchBuffer` with a dedicated **`ConsumerNetworkThread`**, paired with server-side incremental rebalancing via `ConsumerGroupHeartbeat`.

```plantuml
@startuml
top to bottom direction

class KafkaConsumer<K, V> {
  ConsumerDelegate<K, V> delegate
  ConsumerRecords<K, V> poll(Duration)
}

interface ConsumerDelegate<K, V>

package "group.protocol = classic (default)" {
  class ClassicKafkaConsumer implements ConsumerDelegate {
    ConsumerNetworkClient client
    ConsumerCoordinator coordinator
    Fetcher<K, V> fetcher
    SubscriptionState subscriptions
  }
}

package "group.protocol = consumer (KIP-848)" {
  class AsyncKafkaConsumer implements ConsumerDelegate {
    ApplicationEventHandler applicationEventHandler
    BlockingQueue<BackgroundEvent> backgroundEventQueue
    FetchBuffer fetchBuffer
    FetchCollector<K, V> fetchCollector
    SubscriptionState subscriptions
  }

  class ApplicationEventHandler {
    BlockingQueue<ApplicationEvent> applicationEventQueue
    ConsumerNetworkThread networkThread
  }

  class ConsumerNetworkThread {
    NetworkClientDelegate networkClientDelegate
    FetchRequestManager fetchRequestManager
    ConsumerHeartbeatRequestManager heartbeatRequestManager
    CommitRequestManager commitRequestManager
    OffsetsRequestManager offsetsRequestManager
    runOnce()
  }
}

KafkaConsumer *-- ConsumerDelegate
AsyncKafkaConsumer *-- ApplicationEventHandler
ApplicationEventHandler *-- ConsumerNetworkThread
ConsumerNetworkThread --> FetchBuffer : enqueues CompletedFetch
AsyncKafkaConsumer --> FetchBuffer : awaits / drains via FetchCollector
@enduml
```

### Poll, Prefetch Pipelining & `FetchCollector`

Both `ClassicKafkaConsumer` and `AsyncKafkaConsumer` share the same core fetch machinery: **`AbstractFetch`** (builds incremental `FetchRequest`s via `FetchSessionHandler`), **`FetchBuffer`** (thread-safe queue of raw `CompletedFetch` responses), and **`FetchCollector`** (decompresses, validates CRC, filters aborted transactions for `READ_COMMITTED`, deserializes up to `max.poll.records`, and advances `SubscriptionState` offsets).

In `AsyncKafkaConsumer.poll(Duration)` (`clients/src/main/java/org/apache/kafka/clients/consumer/internals/AsyncKafkaConsumer.java`):

```java
// AsyncKafkaConsumer.java — poll() core loop
do {
    wakeupTrigger.maybeTriggerWakeup();
    // 1. Submit AsyncPollEvent to ConsumerNetworkThread (reconcile, auto-commit,
    //    reset max.poll.interval timer, update positions, trigger fetch requests)
    //    and process BackgroundEvents (rebalance listeners, async commit callbacks)
    checkInflightPoll(timer, firstPass);
    firstPass = false;

    // 2. Drain up to max.poll.records from FetchBuffer via FetchCollector
    //    (or await FetchBuffer wakeup until timer expires)
    final Fetch<K, V> fetch = pollForFetches(timer);
    if (!fetch.isEmpty()) {
        // 3. Pipeline next fetch in the background while application processes records
        sendPrefetches(timer);
        return interceptors.onConsume(new ConsumerRecords<>(fetch.records(), fetch.nextOffsets()));
    }
} while (timer.notExpired());
```

Meanwhile, `ConsumerNetworkThread.runOnce()` runs continuously in the background:
1. Drains `applicationEventQueue` via `ApplicationEventProcessor`.
2. Polls every modular `RequestManager` (`FetchRequestManager`, `ConsumerHeartbeatRequestManager`, `CommitRequestManager`, `OffsetsRequestManager`) to collect `UnsentRequest`s.
3. Drives `NetworkClientDelegate.poll(...)`, pushing fetched batches into `FetchBuffer` (waking the application thread immediately) and posting rebalance/error notifications to `backgroundEventQueue` so user callbacks still execute safely on the application thread.

`ClassicKafkaConsumer.poll(Timer)` follows the same logical sequence synchronously on the caller's thread (`updateAssignmentMetadataIfNeeded` → `pollForFetches` → `sendFetches` + `transmitSends` for pipelining).

### Group Coordination, Rebalancing & Offsets

| Aspect | Classic Protocol (`group.protocol=classic`) | Consumer Protocol (`group.protocol=consumer`, KIP-848) |
|---|---|---|
| **Rebalance driver** | Client-side: group leader runs `RangeAssignor` / `CooperativeStickyAssignor` during `JoinGroup` / `SyncGroup`. | Server-side: broker's `GroupCoordinator` computes assignments and reconciles members incrementally. |
| **Heartbeat RPC** | Separate `Heartbeat` RPC on a background thread; rebalance stalls all members during stop-the-world sync. | Unified `ConsumerGroupHeartbeat` RPC carries subscriptions, member epoch, and incremental partition assignments—only affected partitions pause. |
| **Offset storage** | Committed via `OffsetCommit` to the internal compacted topic `__consumer_offsets`. | Same `__consumer_offsets` topic, managed asynchronously by `CommitRequestManager`. |
| **Liveness check** | `session.timeout.ms` (heartbeat) + `max.poll.interval.ms` (app progress). | Broker-managed session timeout + client-side `max.poll.interval.ms` poll timer in `ConsumerHeartbeatRequestManager`. |

### Key Consumer Configs (Kafka 4.4 Defaults)

| Config | Default (4.4) | Role |
|---|---|---|
| `group.protocol` | `classic` | Selects `ClassicKafkaConsumer` (`classic`) or KIP-848 `AsyncKafkaConsumer` (`consumer`). |
| `fetch.min.bytes` | `1` byte | Minimum data broker accumulates before returning a `FetchResponse` (triggers `DelayedFetch`). |
| `fetch.max.wait.ms` | `500` ms | Maximum time broker holds a `DelayedFetch` when `< fetch.min.bytes` are available. |
| `max.partition.fetch.bytes` | `1 MiB` | Maximum bytes returned per partition in a single fetch (always returns at least 1 batch). |
| `fetch.max.bytes` | `50 MiB` | Maximum total bytes returned across all partitions in a single `FetchResponse`. |
| `max.poll.records` | `500` | Maximum records returned per `poll()` call from `FetchCollector`. |
| `max.poll.interval.ms` | `300000` ms | Max delay between `poll()` calls before consumer is considered dead and leaves the group. |
| `enable.auto.commit` | `true` | Periodically commits returned offsets every `auto.commit.interval.ms` (default `5000` ms). |
| `isolation.level` | `read_uncommitted` | `read_uncommitted` reads up to HW; `read_committed` reads up to LSO and filters aborted txns. |
