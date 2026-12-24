## Table of Contents: Data Engineering & Streaming Architectures

### Pre-training: Records, Atomicity, Failure, Time, and Order

- Write It Yourself: Records, Loops, and Accumulators
- Tables, Keys, and Row Changes in Postgres
- Filtering and Aggregating with SQL
- Joins and Row Multiplication
- Bytes on Disk: Serialization, Appends, and Durability
- Atomicity and the Write-Ahead Log
- Concurrent Writers: Lost Updates and Compare-and-Swap
- Partial Failure: Timeouts, Acknowledgements, and Retries
- Copies and Leaders: Replication
- Hashing and Modulo: Deterministic Placement
- Time as Data: Instants, Zones, and Clock Skew
- Rates, Backlogs, and Drain Time
- Percentiles by Sorting and Counting
- Dependency Graphs: DAGs and Topological Order

### The Log and Derived State

- The Append-Only Log and Offsets
- State Is a Fold over the Log
- Idempotence: Making Repeats Harmless
- Kafka as a Durable Log (One Partition)
- Tables and Changelogs: Log Compaction
- Batch and Streaming: Bounded and Unbounded Reads

### Schemas, Grain, and History

- Event Design: Identity, Time, and Grain
- Facts, Dimensions, and Star Schemas
- Keeping History: Versioned Dimensions and As-Of Joins
- Schema Evolution and Data Contracts

### Idempotent Batch Pipelines

- A Batch Job as a Function of a Data Interval
- Idempotent Writes: Replace a Slice or Upsert by Key
- Atomic Publish: No Half-Finished Output
- Debugging Batch Output: Duplicates, Gaps, and Drift

### Partitioning, Layout, and Parallelism

- Columnar Files and Data Skipping
- Table Partitioning and the Small-Files Trap
- Partitioned Logs: Keys and Ordering
- Consumer Groups and Rebalancing
- Shuffles, Skew, and Hot Keys

### Delivery Guarantees and Backpressure

- At-Most-Once versus At-Least-Once
- Durable Producing and the Idempotent Producer
- Effectively-Once Sinks: Commit Results and Progress Together
- Kafka Transactions: Atomic Consume-Transform-Produce
- Dual Writes, Outbox, and Change Data Capture
- Backpressure and Consumer Lag

### Event Time, State, and Late Data

- Event Time versus Processing Time
- Windows: Tumbling, Sliding, and Session
- Watermarks: Deciding When a Window Is Done
- Late Data: Drop, Divert, or Correct
- Stateful Processing and Checkpoints
- Stream Joins and Enrichment

### Lakehouse Table Formats

- Why a Folder of Files Is Not a Table
- The Iceberg Metadata Tree
- ACID Commits with Optimistic Concurrency
- Row-Level Changes: Copy-on-Write and Merge-on-Read
- Table Maintenance: Time Travel, Compaction, and Expiry
- Schema and Partition Evolution
- Streaming into a Lakehouse without Duplicates

### Orchestration, Debugging, and Architecture

- Orchestration DAGs and Data Intervals
- Retries, Task Boundaries, and Zombies
- Backfills without Collateral Damage
- Data Quality Gates and Quarantine
- Observability and a Debugging Method
- Fault Drill: Debug a Broken Pipeline
- Capstone: Architect a Batch and Streaming Pipeline
