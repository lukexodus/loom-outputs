## Table of Contents: Database Internals, SQL & Storage Engines

### Pre-training: The Ground a Database Stands On

- The Workbench: Server, Client and a Throwaway Database
- Sets, Bags and Tuples
- Predicates and For-Every Questions
- Bytes, Blocks and the Price of a Trip to Storage
- write(), the Page Cache, fsync and What a Crash Erases
- Finding Things: Binary Search, Merging and Hash Buckets
- Trees, Directed Graphs and Cycles
- Two Workers, One Balance

### Relations and Core SQL

- Relations, Schemas and Keys
- Selection and Projection: σ, π and SELECT–WHERE
- NULL and Three-Valued Logic
- Joins: Product, Then Filter
- Outer Joins and the ON versus WHERE Trap
- Set Operations
- Grouping and Aggregation
- The Logical Order of a Query
- From English to Algebra to SQL

### Complex SQL: Composing, Windowing, Recursing and Writing

- Subqueries: Scalar, IN and Derived Tables
- Correlated Subqueries, EXISTS and For-Every Questions
- Common Table Expressions
- Window Functions: Partition, Order, Rank
- Window Frames and Neighboring Rows
- Recursive Queries over Hierarchies
- Changing Data Safely

### Schema Design and Normalization

- Entities, Relationships and Cardinality
- From Diagram to Tables
- Constraints: Making Bad States Unrepresentable
- Redundancy and the Three Anomalies
- Functional Dependencies and Keys
- First to Third Normal Form
- BCNF and Lossless Decomposition
- Design Capstone and Deliberate Denormalization

### Pages, Heap Files and the Buffer Pool

- A Row as Bytes
- The Slotted Page
- Heap Files, Free Space and Oversized Values
- The Buffer Pool
- Counting Pages: Your First EXPLAIN

### Index Structures: B+Trees and LSM Trees

- B+Tree Search and Fan-Out
- B+Tree Insertion and Splits
- Deletion, Underflow and Index Bloat
- Composite Indexes and Key Order
- Covering, Partial and Expression Indexes
- Choosing an Access Path
- LSM Writes: Log, Memtable and SSTables
- LSM Reads: Newest Wins, Filters Skip
- Compaction: Tiered versus Leveled
- B+Tree versus LSM: Counting Amplification

### Durability: Write-Ahead Logging and Recovery

- Transactions: All or Nothing, and Kept
- Steal, No-Force and Why Redo and Undo Exist
- The Write-Ahead Rule
- Commit Latency and Torn Pages
- Checkpoints
- ARIES Analysis
- ARIES Redo: Repeating History
- ARIES Undo and Crashes During Recovery
- PostgreSQL Recovery and Point-in-Time Restore

### Isolation: Schedules, Anomalies and Locks

- Schedules and Serializability
- Conflicts and the Precedence Graph
- Dirty Reads, Non-Repeatable Reads and Lost Updates
- Phantoms and Write Skew
- Isolation Levels in PostgreSQL
- Shared, Exclusive and Two-Phase Locking
- PostgreSQL Row and Table Locks
- Deadlocks and Retries
- Protecting Rows That Do Not Exist Yet

### MVCC: Versions, Snapshots and Serializable

- Row Versions: xmin, xmax and ctid
- Snapshots and the Visibility Test
- Read Committed versus Repeatable Read
- The Write-Skew Hole in Snapshot Isolation
- Serializable Snapshot Isolation
- Dead Tuples, Vacuum and Bloat
- HOT Updates, the Visibility Map and Freezing

### Query Execution, Planning and Tuning

- Plan Trees and the Pull Model
- Nested Loop Joins
- Hash Joins and Merge Joins
- Sorts, Aggregates and work_mem
- Statistics and Row Estimates
- The Cost Model and Plan Choice
- Reading EXPLAIN (ANALYZE, BUFFERS)
- Diagnosing a Bad Plan
- Fix It and Prove It
- When the Plan Is Not the Problem
- Capstone I: Rescue a Slow Workload
- Capstone II: Incident Review Across the Engine
