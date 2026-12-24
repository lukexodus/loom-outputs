# Course Blueprint: Data Engineering & Streaming Architectures

- **Expertise Level:** `novice`
- **Learning Goal:** Architect and debug idempotent batch and streaming data pipelines: design schemas, partitioning, event-time watermarks, exactly-once/at-least-once semantics, lakehouse table formats, and orchestration DAGs from first principles — unaided.
- **Assumed Prerequisites:** Basic arithmetic and rearranging a single equation, Reading short Python code (not writing it from memory), Running terminal commands and reading their output
- **Detected Pre-Training Gaps:** Writing small Python programs from a blank file (ch00.it01), Relational tables, keys, NULL, and row changes (ch00.it02), Filtering and aggregating with SQL (ch00.it03), Joins and row multiplication (ch00.it04), Serialization, file appends, and durability (ch00.it05), Transactions, atomicity, and write-ahead logging (ch00.it06), Concurrency, lost updates, and compare-and-swap (ch00.it07), Partial failure, timeouts, and retries (ch00.it08), Replication, leaders, and failover (ch00.it09), Hashing and modulo placement (ch00.it10), Timestamps, time zones, and clock skew (ch00.it11), Rate and backlog arithmetic (ch00.it12), Percentiles without distribution theory (ch00.it13), Directed acyclic graphs and topological order (ch00.it14)

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Write It Yourself: Records, Loops, and Accumulators"]
    ch00_it02["ch00.it02: Tables, Keys, and Row Changes in Postgres"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Filtering and Aggregating with SQL"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Joins and Row Multiplication"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Bytes on Disk: Serialization, Appends, and Durability"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Atomicity and the Write-Ahead Log"]
    ch00_it02 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Concurrent Writers: Lost Updates and Compare-and-Swap"]
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Partial Failure: Timeouts, Acknowledgements, and Retries"]
    ch00_it06 --> ch00_it08
    ch00_it09["ch00.it09: Copies and Leaders: Replication"]
    ch00_it06 --> ch00_it09
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Hashing and Modulo: Deterministic Placement"]
    ch00_it01 --> ch00_it10
    ch00_it11["ch00.it11: Time as Data: Instants, Zones, and Clock Skew"]
    ch00_it01 --> ch00_it11
    ch00_it12["ch00.it12: Rates, Backlogs, and Drain Time"]
    ch00_it13["ch00.it13: Percentiles by Sorting and Counting"]
    ch00_it01 --> ch00_it13
    ch00_it14["ch00.it14: Dependency Graphs: DAGs and Topological Order"]
    ch00_it01 --> ch00_it14
    ch01_it01["ch01.it01: The Append-Only Log and Offsets"]
    ch00_it01 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: State Is a Fold over the Log"]
    ch01_it01 --> ch01_it02
    ch00_it06 --> ch01_it02
    ch01_it03["ch01.it03: Idempotence: Making Repeats Harmless"]
    ch01_it02 --> ch01_it03
    ch00_it02 --> ch01_it03
    ch00_it08 --> ch01_it03
    ch01_it04["ch01.it04: Kafka as a Durable Log (One Partition)"]
    ch01_it01 --> ch01_it04
    ch00_it08 --> ch01_it04
    ch01_it05["ch01.it05: Tables and Changelogs: Log Compaction"]
    ch01_it02 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Batch and Streaming: Bounded and Unbounded Reads"]
    ch01_it02 --> ch01_it06
    ch01_it04 --> ch01_it06
    ch02_it01["ch02.it01: Event Design: Identity, Time, and Grain"]
    ch00_it02 --> ch02_it01
    ch00_it11 --> ch02_it01
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Facts, Dimensions, and Star Schemas"]
    ch02_it01 --> ch02_it02
    ch00_it04 --> ch02_it02
    ch02_it03["ch02.it03: Keeping History: Versioned Dimensions and As-Of Joins"]
    ch02_it02 --> ch02_it03
    ch00_it06 --> ch02_it03
    ch00_it11 --> ch02_it03
    ch02_it04["ch02.it04: Schema Evolution and Data Contracts"]
    ch02_it01 --> ch02_it04
    ch01_it02 --> ch02_it04
    ch00_it05 --> ch02_it04
    ch03_it01["ch03.it01: A Batch Job as a Function of a Data Interval"]
    ch01_it03 --> ch03_it01
    ch00_it03 --> ch03_it01
    ch00_it11 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch03_it02["ch03.it02: Idempotent Writes: Replace a Slice or Upsert by Key"]
    ch03_it01 --> ch03_it02
    ch00_it02 --> ch03_it02
    ch00_it06 --> ch03_it02
    ch03_it03["ch03.it03: Atomic Publish: No Half-Finished Output"]
    ch03_it02 --> ch03_it03
    ch00_it06 --> ch03_it03
    ch03_it04["ch03.it04: Debugging Batch Output: Duplicates, Gaps, and Drift"]
    ch03_it02 --> ch03_it04
    ch00_it04 --> ch03_it04
    ch02_it01 --> ch03_it04
    ch04_it01["ch04.it01: Columnar Files and Data Skipping"]
    ch00_it05 --> ch04_it01
    ch00_it03 --> ch04_it01
    ch03_it01 --> ch04_it01
    ch04_it02["ch04.it02: Table Partitioning and the Small-Files Trap"]
    ch04_it01 --> ch04_it02
    ch03_it02 --> ch04_it02
    ch04_it03["ch04.it03: Partitioned Logs: Keys and Ordering"]
    ch01_it04 --> ch04_it03
    ch00_it10 --> ch04_it03
    ch02_it01 --> ch04_it03
    ch04_it04["ch04.it04: Consumer Groups and Rebalancing"]
    ch04_it03 --> ch04_it04
    ch00_it08 --> ch04_it04
    ch04_it05["ch04.it05: Shuffles, Skew, and Hot Keys"]
    ch04_it03 --> ch04_it05
    ch00_it03 --> ch04_it05
    ch00_it12 --> ch04_it05
    ch05_it01["ch05.it01: At-Most-Once versus At-Least-Once"]
    ch04_it04 --> ch05_it01
    ch01_it04 --> ch05_it01
    ch00_it08 --> ch05_it01
    ch05_it02["ch05.it02: Durable Producing and the Idempotent Producer"]
    ch05_it01 --> ch05_it02
    ch04_it03 --> ch05_it02
    ch00_it09 --> ch05_it02
    ch05_it03["ch05.it03: Effectively-Once Sinks: Commit Results and Progress Together"]
    ch05_it01 --> ch05_it03
    ch03_it02 --> ch05_it03
    ch01_it03 --> ch05_it03
    ch00_it06 --> ch05_it03
    ch05_it04["ch05.it04: Kafka Transactions: Atomic Consume-Transform-Produce"]
    ch05_it02 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Dual Writes, Outbox, and Change Data Capture"]
    ch05_it03 --> ch05_it05
    ch00_it06 --> ch05_it05
    ch01_it02 --> ch05_it05
    ch02_it04 --> ch05_it05
    ch05_it06["ch05.it06: Backpressure and Consumer Lag"]
    ch00_it12 --> ch05_it06
    ch01_it04 --> ch05_it06
    ch04_it04 --> ch05_it06
    ch06_it01["ch06.it01: Event Time versus Processing Time"]
    ch00_it11 --> ch06_it01
    ch01_it06 --> ch06_it01
    ch04_it03 --> ch06_it01
    ch06_it02["ch06.it02: Windows: Tumbling, Sliding, and Session"]
    ch06_it01 --> ch06_it02
    ch00_it03 --> ch06_it02
    ch06_it03["ch06.it03: Watermarks: Deciding When a Window Is Done"]
    ch06_it02 --> ch06_it03
    ch00_it13 --> ch06_it03
    ch04_it03 --> ch06_it03
    ch06_it04["ch06.it04: Late Data: Drop, Divert, or Correct"]
    ch06_it03 --> ch06_it04
    ch03_it02 --> ch06_it04
    ch01_it03 --> ch06_it04
    ch06_it05["ch06.it05: Stateful Processing and Checkpoints"]
    ch06_it03 --> ch06_it05
    ch05_it03 --> ch06_it05
    ch05_it04 --> ch06_it05
    ch01_it02 --> ch06_it05
    ch06_it06["ch06.it06: Stream Joins and Enrichment"]
    ch06_it04 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch02_it03 --> ch06_it06
    ch01_it05 --> ch06_it06
    ch07_it01["ch07.it01: Why a Folder of Files Is Not a Table"]
    ch03_it03 --> ch07_it01
    ch04_it02 --> ch07_it01
    ch07_it02["ch07.it02: The Iceberg Metadata Tree"]
    ch07_it01 --> ch07_it02
    ch04_it01 --> ch07_it02
    ch07_it03["ch07.it03: ACID Commits with Optimistic Concurrency"]
    ch07_it02 --> ch07_it03
    ch00_it06 --> ch07_it03
    ch00_it07 --> ch07_it03
    ch07_it04["ch07.it04: Row-Level Changes: Copy-on-Write and Merge-on-Read"]
    ch07_it03 --> ch07_it04
    ch03_it02 --> ch07_it04
    ch07_it05["ch07.it05: Table Maintenance: Time Travel, Compaction, and Expiry"]
    ch07_it04 --> ch07_it05
    ch04_it02 --> ch07_it05
    ch07_it06["ch07.it06: Schema and Partition Evolution"]
    ch07_it02 --> ch07_it06
    ch02_it04 --> ch07_it06
    ch04_it02 --> ch07_it06
    ch07_it07["ch07.it07: Streaming into a Lakehouse without Duplicates"]
    ch07_it05 --> ch07_it07
    ch05_it03 --> ch07_it07
    ch06_it05 --> ch07_it07
    ch08_it01["ch08.it01: Orchestration DAGs and Data Intervals"]
    ch00_it14 --> ch08_it01
    ch03_it01 --> ch08_it01
    ch08_it02["ch08.it02: Retries, Task Boundaries, and Zombies"]
    ch08_it01 --> ch08_it02
    ch03_it03 --> ch08_it02
    ch00_it07 --> ch08_it02
    ch00_it08 --> ch08_it02
    ch08_it03["ch08.it03: Backfills without Collateral Damage"]
    ch08_it02 --> ch08_it03
    ch02_it03 --> ch08_it03
    ch03_it02 --> ch08_it03
    ch05_it06 --> ch08_it03
    ch08_it04["ch08.it04: Data Quality Gates and Quarantine"]
    ch08_it02 --> ch08_it04
    ch02_it04 --> ch08_it04
    ch03_it04 --> ch08_it04
    ch07_it03 --> ch08_it04
    ch08_it05["ch08.it05: Observability and a Debugging Method"]
    ch08_it04 --> ch08_it05
    ch05_it06 --> ch08_it05
    ch06_it03 --> ch08_it05
    ch08_it06["ch08.it06: Fault Drill: Debug a Broken Pipeline"]
    ch08_it05 --> ch08_it06
    ch04_it05 --> ch08_it06
    ch05_it05 --> ch08_it06
    ch06_it04 --> ch08_it06
    ch07_it07 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: Architect a Batch and Streaming Pipeline"]
    ch08_it06 --> ch08_it07
    ch08_it03 --> ch08_it07
    ch07_it06 --> ch08_it07
    ch06_it06 --> ch08_it07
    ch02_it02 --> ch08_it07
```

## Chapter 0: Pre-training: Records, Atomicity, Failure, Time, and Order *(Pre-Training)*

Every later pipeline guarantee is assembled from a few primitives the learner first produces by hand: records, durable bytes, atomic steps, failures, copies, keys, clocks, rates, and dependency order.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Write It Yourself: Records, Loops, and Accumulators | `procedural` | Record as a dictionary, Accumulator loop, Function from input to output | Reading short Python code (not writing it from memory), Running terminal commands and reading their output | Being able to read a loop means I can write it; totals[key] = amount accumulates (it silently overwrites) |
| `ch00.it02` | Tables, Keys, and Row Changes in Postgres | `mixed` | Typed rows and columns, Primary and unique keys, NULL as unknown, INSERT, UPDATE, and DELETE | ch00.it01, Running terminal commands and reading their output | A column named id is automatically unique; NULL = NULL evaluates to true |
| `ch00.it03` | Filtering and Aggregating with SQL | `procedural` | Row filtering with WHERE, Grouping with aggregates, Group filtering with HAVING | ch00.it02 | Rows come back in insertion order; WHERE can filter on SUM(amount) |
| `ch00.it04` | Joins and Row Multiplication | `procedural` | Inner join, Left join, Join fan-out | ch00.it03 | A join never returns more rows than its larger input; A WHERE filter on the right table keeps a left join's unmatched rows |
| `ch00.it05` | Bytes on Disk: Serialization, Appends, and Durability | `conceptual` | Serialization to bytes, Sequential append versus in-place update, Buffered write versus fsync | ch00.it01 | Once write() returns, the data survives a power cut; A JSON round trip preserves types such as datetime automatically |
| `ch00.it06` | Atomicity and the Write-Ahead Log | `conceptual` | Commit and rollback, Atomicity, Write-ahead log, Crash recovery | ch00.it02, ch00.it05 | Two correct UPDATEs are safe without a transaction; The database rewrites table files first and logs the change afterwards |
| `ch00.it07` | Concurrent Writers: Lost Updates and Compare-and-Swap | `conceptual` | Interleaved execution, Lost update, Compare-and-swap | ch00.it06 | Any transaction prevents lost updates, even read-then-write at Postgres's default isolation level; If a race exists, tests will reliably reveal it |
| `ch00.it08` | Partial Failure: Timeouts, Acknowledgements, and Retries | `conceptual` | Acknowledgement, Timeout ambiguity, Retry-induced duplicate | ch00.it06 | A timeout means the operation did not happen; TCP already makes every operation take effect exactly once |
| `ch00.it09` | Copies and Leaders: Replication | `conceptual` | Leader and follower replicas, Synchronous versus asynchronous copying, Failover | ch00.it06, ch00.it08 | An acknowledged write is safe simply because followers exist; Replication replaces backups |
| `ch00.it10` | Hashing and Modulo: Deterministic Placement | `procedural` | Deterministic hash, Modulo bucketing, Collision | ch00.it01, Basic arithmetic and rearranging a single equation | Python's built-in hash() gives a string the same value in every process; Hashing guarantees equal-sized buckets |
| `ch00.it11` | Time as Data: Instants, Zones, and Clock Skew | `mixed` | UTC instant, Local time zone, Clock skew | ch00.it01 | Timestamps from two servers give the true order of events; Every local calendar day has 24 hours |
| `ch00.it12` | Rates, Backlogs, and Drain Time | `procedural` | Arrival and processing rate, Backlog, Drain time from spare capacity | Basic arithmetic and rearranging a single equation | Backlog disappears as soon as a spike ends; Processing at exactly the average arrival rate is enough to keep up |
| `ch00.it13` | Percentiles by Sorting and Counting | `procedural` | Sorted sample, Percentile by rank, Long tail | ch00.it01, Basic arithmetic and rearranging a single equation | The average delay shows how late a bad case is; The 99th percentile is the maximum |
| `ch00.it14` | Dependency Graphs: DAGs and Topological Order | `conceptual` | Dependency edge, Cycle, Topological order | ch00.it01 | A DAG always has exactly one valid execution order; A task may start as soon as any one parent finishes |

## Chapter 1: The Log and Derived State

Treat an ordered, append-only log as the source of truth: state is rebuilt by replay, and replay is safe only when repeats are harmless.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Append-Only Log and Offsets | `conceptual` | Append-only log, Offset, Reader position | ch00.it01, ch00.it05 | Reading a record removes it, as in a queue; Correcting a mistake means editing the old record |
| `ch01.it02` | State Is a Fold over the Log | `conceptual` | Derived state, Replay, Deterministic processing | ch01.it01, ch00.it06 | The current table is the truth and the log is only a backup; Replaying the same events gives the same result whatever the code reads |
| `ch01.it03` | Idempotence: Making Repeats Harmless | `mixed` | Idempotent operation, Stable event ID, Deduplication | ch01.it02, ch00.it02, ch00.it08 | Idempotent means the code runs only once; Identical payloads are always duplicates, so event IDs are unnecessary |
| `ch01.it04` | Kafka as a Durable Log (One Partition) | `mixed` | Topic, producer, and consumer, Committed consumer offset, Retention | ch01.it01, ch00.it08 | The broker deletes a message once someone reads it; Retention waits until every consumer has caught up |
| `ch01.it05` | Tables and Changelogs: Log Compaction | `conceptual` | Changelog, Key-based log compaction, Tombstone | ch01.it02, ch01.it04 | A compacted topic keeps every past value; Old values vanish the instant a newer one is written |
| `ch01.it06` | Batch and Streaming: Bounded and Unbounded Reads | `conceptual` | Bounded versus unbounded input, Incremental processing, Latency-completeness trade-off | ch01.it02, ch01.it04 | Streaming results are inherently approximate and batch results are always complete; Batch and streaming need separate sources of truth |

## Chapter 2: Schemas, Grain, and History

Data outlives the code that wrote it, so meaning, granularity, history, and compatibility must be designed as explicit contracts.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Event Design: Identity, Time, and Grain | `mixed` | Event versus current-state record, Grain, Event-time field | ch00.it02, ch00.it11, ch01.it03 | An event should hold only the entity's latest state; Grain can be decided after the data is loaded |
| `ch02.it02` | Facts, Dimensions, and Star Schemas | `conceptual` | Fact table, Dimension table, Additive versus non-additive measure | ch02.it01, ch00.it04 | Every numeric column can be summed; Maximum normalization is best for every workload |
| `ch02.it03` | Keeping History: Versioned Dimensions and As-Of Joins | `procedural` | Versioned dimension row, Half-open validity interval, As-of join | ch02.it02, ch00.it06, ch00.it11 | Joining to the current dimension row gives correct historical reports; Inclusive start and end times cannot double-match |
| `ch02.it04` | Schema Evolution and Data Contracts | `conceptual` | Backward compatibility, Forward compatibility, Field defaults, Contract check at the producer | ch02.it01, ch01.it02, ch00.it05 | Adding a field is always safe; Old records in a log are upgraded when the schema changes |

## Chapter 3: Idempotent Batch Pipelines

A batch run is a deterministic function of a named input slice that atomically replaces its own output, so rerunning it is safe.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | A Batch Job as a Function of a Data Interval | `procedural` | Data interval as a run parameter, Extract, transform, load, Immutable input slice, DataFrame transformation | ch01.it03, ch00.it03, ch00.it11, ch02.it01 | 'The last 24 hours from now' is the same as processing a named day; A job that succeeded once is automatically safe to rerun |
| `ch03.it02` | Idempotent Writes: Replace a Slice or Upsert by Key | `procedural` | Blind append, Transactional delete-and-insert, Upsert on a business key | ch03.it01, ch00.it02, ch00.it06 | An INSERT inside a transaction is idempotent; Any upsert, even one that adds amounts, makes a pipeline idempotent |
| `ch03.it03` | Atomic Publish: No Half-Finished Output | `conceptual` | Staging area, Atomic swap, Reader visibility | ch03.it02, ch00.it06 | Writing straight into the output folder is fine if the job eventually succeeds; Renaming a folder is atomic on any storage system |
| `ch03.it04` | Debugging Batch Output: Duplicates, Gaps, and Drift | `procedural` | Run-twice test, Uniqueness check at the declared grain, Source-to-target reconciliation | ch03.it02, ch00.it04, ch02.it01 | A successful exit code means the data is correct; Matching row counts prove the output is right |

## Chapter 4: Partitioning, Layout, and Parallelism

How data is split decides what can be skipped, what runs in parallel, what stays ordered, and where hotspots form.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Columnar Files and Data Skipping | `conceptual` | Row versus columnar layout, Row-group min/max statistics, Column and predicate pushdown | ch00.it05, ch00.it03, ch03.it01 | Columnar storage is faster for every workload; Any filter lets the engine skip most of a file |
| `ch04.it02` | Table Partitioning and the Small-Files Trap | `mixed` | Partition key, Partition pruning, Small-file overhead | ch04.it01, ch03.it02 | More partitions always means faster queries; A large event table should naturally be partitioned by user ID |
| `ch04.it03` | Partitioned Logs: Keys and Ordering | `conceptual` | Topic partition, Key-to-partition routing, Per-partition ordering | ch01.it04, ch00.it10, ch02.it01 | Kafka preserves order across a whole topic; Adding partitions leaves every existing key's routing unchanged |
| `ch04.it04` | Consumer Groups and Rebalancing | `conceptual` | Consumer group, Partition assignment, Rebalance | ch04.it03, ch00.it08 | Adding consumers always adds throughput; Every consumer in a group receives every message |
| `ch04.it05` | Shuffles, Skew, and Hot Keys | `mixed` | Shuffle by key, Data skew, Salted two-stage aggregation | ch04.it03, ch00.it03, ch00.it12 | Adding workers fixes a stage slowed by one hot key; Moving rows between workers is essentially free |

## Chapter 5: Delivery Guarantees and Backpressure

Correctness depends on when progress is recorded relative to effects, and stability depends on how overload is slowed, buffered, or shed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | At-Most-Once versus At-Least-Once | `conceptual` | At-most-once, At-least-once, Crash-point matrix | ch04.it04, ch01.it04, ch00.it08 | Auto-commit guarantees every message is processed; Duplicates are rare enough to ignore |
| `ch05.it02` | Durable Producing and the Idempotent Producer | `conceptual` | In-sync replica acknowledgement, Producer sequence numbers, Deduplication scope | ch05.it01, ch04.it03, ch00.it09 | The idempotent producer gives end-to-end exactly-once; acks=all by itself guarantees at least two copies |
| `ch05.it03` | Effectively-Once Sinks: Commit Results and Progress Together | `procedural` | Offsets stored in the sink transaction, Processed-ID table, Effectively-once effect | ch05.it01, ch03.it02, ch01.it03, ch00.it06 | Exactly-once means each message crosses the network only once; Committing the database and then the Kafka offset is one atomic step |
| `ch05.it04` | Kafka Transactions: Atomic Consume-Transform-Produce | `conceptual` | Multi-partition transaction, Offsets inside the transaction, Read-committed consumer | ch05.it02, ch05.it03 | Kafka transactions make a Postgres write exactly-once; Consumers hide aborted records by default |
| `ch05.it05` | Dual Writes, Outbox, and Change Data Capture | `mixed` | Dual-write problem, Transactional outbox, Change data capture from the WAL | ch05.it03, ch00.it06, ch01.it02, ch02.it04 | Retries make 'write to the database, then publish' safe; Change data capture delivers each change exactly once |
| `ch05.it06` | Backpressure and Consumer Lag | `conceptual` | Consumer lag, Bounded buffer, Backpressure, Load shedding | ch00.it12, ch01.it04, ch04.it04 | Putting Kafka in front removes the need to handle overload; A bigger buffer fixes sustained overload |

## Chapter 6: Event Time, State, and Late Data

Answers over unbounded input need explicit rules for when events happened, when to emit, what to remember, and how to correct.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Event Time versus Processing Time | `conceptual` | Event time, Processing time, Out-of-order arrival | ch00.it11, ch01.it06, ch04.it03 | Events arrive in the order they happened, at least within a partition; Grouping by arrival time gives reproducible results |
| `ch06.it02` | Windows: Tumbling, Sliding, and Session | `procedural` | Tumbling window, Sliding window, Session window | ch06.it01, ch00.it03 | Every event belongs to exactly one window; A session's bounds are known when its first event arrives |
| `ch06.it03` | Watermarks: Deciding When a Window Is Done | `conceptual` | Watermark, Out-of-orderness bound, Minimum across partitions, Window trigger | ch06.it02, ch00.it13, ch04.it03 | A watermark guarantees no older event will arrive; The watermark is the wall clock minus the allowed delay |
| `ch06.it04` | Late Data: Drop, Divert, or Correct | `mixed` | Allowed lateness, Late-event side output, Revised result | ch06.it03, ch03.it02, ch01.it03 | Late events are errors and should always be dropped; Appending a revised total beside the old one is harmless |
| `ch06.it05` | Stateful Processing and Checkpoints | `conceptual` | Keyed state, Checkpoint of state with offsets, State expiry | ch06.it03, ch05.it03, ch05.it04, ch01.it02 | Saving state without input positions is enough to recover; State can grow without bound at no cost |
| `ch06.it06` | Stream Joins and Enrichment | `conceptual` | Time-bounded stream-stream join, Stream-table join, Versioned lookup | ch06.it04, ch06.it05, ch02.it03, ch01.it05 | A stream join finds every match however late the other side arrives; A replay always sees the same lookup values as the original run |

## Chapter 7: Lakehouse Table Formats

A lakehouse table is a tree of immutable files plus one atomically swapped pointer, which turns object storage into transactional tables.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Why a Folder of Files Is Not a Table | `conceptual` | Immutable object, Directory listing as table state, Multi-file atomicity gap | ch03.it03, ch04.it02 | An object store behaves like a local filesystem; If each file write is atomic, the whole table update is atomic |
| `ch07.it02` | The Iceberg Metadata Tree | `conceptual` | Table metadata file, Snapshot, Manifest list and manifests, File-level statistics | ch07.it01, ch04.it01 | The engine finds a table's files by listing its directory; Each snapshot is a full copy of the data |
| `ch07.it03` | ACID Commits with Optimistic Concurrency | `conceptual` | Atomic catalog pointer swap, Optimistic concurrency, Snapshot isolation, Conflict check and retry | ch07.it02, ch00.it06, ch00.it07 | Writers lock the whole table in order to commit; Any two concurrent writes force one to fail for good |
| `ch07.it04` | Row-Level Changes: Copy-on-Write and Merge-on-Read | `conceptual` | Copy-on-write, Merge-on-read delete files, MERGE into a table | ch07.it03, ch03.it02 | An update edits the Parquet file in place; Merge-on-read is better in every way because its writes are cheaper |
| `ch07.it05` | Table Maintenance: Time Travel, Compaction, and Expiry | `procedural` | Time travel, Data file compaction, Snapshot expiry and orphan cleanup | ch07.it04, ch04.it02 | Table compaction drops older values per key, like Kafka log compaction; Time travel can reach any past state forever |
| `ch07.it06` | Schema and Partition Evolution | `conceptual` | Column identity by ID, Hidden partition transform, Partition spec evolution | ch07.it02, ch02.it04, ch04.it02 | Renaming a column requires rewriting every data file; Changing the partition scheme reorganizes existing files automatically |
| `ch07.it07` | Streaming into a Lakehouse without Duplicates | `mixed` | Micro-batch table commit, Progress recorded in the snapshot, Freshness versus file size | ch07.it05, ch05.it03, ch06.it05 | Retrying a commit after a timeout is automatically safe; Committing every record is the right way to get fresh data |

## Chapter 8: Orchestration, Debugging, and Architecture

Run idempotent work in dependency order, check before publishing, observe, repair by replay, and then design the whole system unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Orchestration DAGs and Data Intervals | `mixed` | Task and DAG run, Scheduled interval, Control flow versus data flow | ch00.it14, ch03.it01 | A run should process data relative to when it actually executes; The orchestrator should carry the data between tasks |
| `ch08.it02` | Retries, Task Boundaries, and Zombies | `procedural` | Retry with backoff, Rerunnable task boundary, Fencing token | ch08.it01, ch03.it03, ch00.it07, ch00.it08 | Adding retries makes a pipeline reliable; A task marked dead has definitely stopped writing |
| `ch08.it03` | Backfills without Collateral Damage | `procedural` | Backfill range, Concurrency limit, Historically correct reference data | ch08.it02, ch02.it03, ch03.it02, ch05.it06 | If the daily run is idempotent, any backfill is safe; Running every past date in parallel changes only the speed |
| `ch08.it04` | Data Quality Gates and Quarantine | `mixed` | Write-audit-publish, Blocking versus warning checks, Dead-letter quarantine | ch08.it02, ch02.it04, ch03.it04, ch07.it03 | Checking quality after publishing is good enough; One malformed record should always halt the whole pipeline |
| `ch08.it05` | Observability and a Debugging Method | `procedural` | Freshness and lag signals, Stage-by-stage reconciliation, Hypothesis-driven bisection | ch08.it04, ch05.it06, ch06.it03 | A green task status means the data is right; Rising lag always means consumers are too slow |
| `ch08.it06` | Fault Drill: Debug a Broken Pipeline | `procedural` | Failure signature, Minimal reproduction, Repair by replay | ch08.it05, ch04.it05, ch05.it05, ch06.it04, ch07.it07 | Deduplicating in the final report fixes the bug; Once the code is fixed, bad data corrects itself |
| `ch08.it07` | Capstone: Architect a Batch and Streaming Pipeline | `mixed` | Requirements-to-guarantees mapping, End-to-end failure-point table, Trade-off justification | ch08.it06, ch08.it03, ch07.it06, ch06.it06, ch02.it02 | Choosing the tools first settles the architecture; Correct results always require separate batch and streaming codebases |
