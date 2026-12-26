# Course Blueprint: DataEng 01 — Production Data Pipelines, CDC and Data Reliability

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen transactional OLTP database feeding analytical and ML/AI consumers, design and implement a fault-tolerant ingestion and transformation pipeline—including log-based CDC, backward/forward-compatible schema evolution, idempotent late-arriving event handling, automated data-quality contracts, and safe backfill procedures—unaided, without managed ETL magic.
- **Assumed Prerequisites:** Everyday computer use: installing applications and creating, editing and saving text files, Integer and decimal arithmetic, Rearranging a single equation, Reading calendar dates and clock times
- **Detected Pre-Training Gaps:** Relational tables, primary keys and foreign keys, Writing SQL to filter, join and aggregate, Data changes, transactions and atomicity, Basic Python: variables, collections, loops, functions and exceptions, Running scripts from a terminal, Database access and JSON serialization from code, UTC timestamps and event time versus processing time, Tumbling windows and the arithmetic that assigns events to them, Schemas, nullability and default values in Avro and JSON Schema, Writer versus reader schema, and backward versus forward compatibility

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Tables, Rows and Keys"]
    ch00_it02["ch00.it02: Asking Questions in SQL: Filter and Aggregate"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Joins and the Row-Multiplication Trap"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Changing Data Inside Transactions"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Python from Zero: Values, Collections and Loops"]
    ch00_it06["ch00.it06: Functions, Errors and Running a Script"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Python Meets the Database: Parameters and JSON"]
    ch00_it04 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Two Clocks: Event Time and Processing Time"]
    ch00_it02 --> ch00_it08
    ch00_it09["ch00.it09: Tumbling Windows and Daily Buckets"]
    ch00_it05 --> ch00_it09
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Schemas: Types, Optional Fields and Defaults"]
    ch00_it07 --> ch00_it10
    ch00_it11["ch00.it11: Backward and Forward Compatibility"]
    ch00_it10 --> ch00_it11
    ch01_it01["ch01.it01: One Shop Database, Many Consumers"]
    ch00_it02 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch01_it02["ch01.it02: Build the Full-Copy Pipeline by Hand"]
    ch01_it01 --> ch01_it02
    ch00_it07 --> ch01_it02
    ch01_it03["ch01.it03: Incident: The Poller That Stalled Checkout"]
    ch01_it02 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch01_it04["ch01.it04: Incremental Polling with a Cursor"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Incident: Deleted at the Source, Alive in the Warehouse"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Incident: The Commit That Landed Behind the Cursor"]
    ch01_it04 --> ch01_it06
    ch00_it08 --> ch01_it06
    ch01_it07["ch01.it07: From Incidents to Pipeline Invariants"]
    ch01_it03 --> ch01_it07
    ch01_it05 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch00_it03 --> ch01_it07
    ch02_it01["ch02.it01: Incident: The Retry That Inflated Revenue"]
    ch01_it02 --> ch02_it01
    ch01_it07 --> ch02_it01
    ch02_it02["ch02.it02: Why the Sender Can Never Be Sure"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Idempotency: Twice Has the Same Effect as Once"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Deterministic Identity for Rows and Events"]
    ch02_it03 --> ch02_it04
    ch00_it07 --> ch02_it04
    ch02_it05["ch02.it05: Build an Upsert Sink"]
    ch02_it04 --> ch02_it05
    ch00_it04 --> ch02_it05
    ch02_it06["ch02.it06: Version Guards and Tombstones"]
    ch02_it05 --> ch02_it06
    ch01_it05 --> ch02_it06
    ch02_it07["ch02.it07: Commit Data and Progress Together"]
    ch02_it06 --> ch02_it07
    ch00_it04 --> ch02_it07
    ch02_it08["ch02.it08: Effectively-Once Is an End-to-End Property"]
    ch02_it07 --> ch02_it08
    ch02_it02 --> ch02_it08
    ch03_it01["ch03.it01: The Write-Ahead Log in One Sitting"]
    ch00_it04 --> ch03_it01
    ch01_it05 --> ch03_it01
    ch01_it06 --> ch03_it01
    ch03_it02["ch03.it02: Rebuild a Table by Replaying Changes"]
    ch03_it01 --> ch03_it02
    ch00_it06 --> ch03_it02
    ch02_it06 --> ch03_it02
    ch03_it03["ch03.it03: Logical Decoding: From Log Records to Row Changes"]
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Anatomy of a Change Event"]
    ch03_it03 --> ch03_it04
    ch00_it08 --> ch03_it04
    ch00_it10 --> ch03_it04
    ch03_it05["ch03.it05: Replication Slots: The Bookmark That Pins the Log"]
    ch03_it03 --> ch03_it05
    ch03_it06["ch03.it06: Build a CDC Reader"]
    ch03_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch02_it07 --> ch03_it06
    ch00_it07 --> ch03_it06
    ch03_it07["ch03.it07: Apply Changes Transactionally and Idempotently"]
    ch03_it06 --> ch03_it07
    ch03_it02 --> ch03_it07
    ch02_it06 --> ch03_it07
    ch04_it01["ch04.it01: Incident: Half the Customers Are Missing"]
    ch03_it07 --> ch04_it01
    ch01_it02 --> ch04_it01
    ch04_it02["ch04.it02: A Durable Partitioned Log"]
    ch03_it06 --> ch04_it02
    ch02_it02 --> ch04_it02
    ch04_it03["ch04.it03: Build a Tiny Partitioned Log"]
    ch04_it02 --> ch04_it03
    ch02_it04 --> ch04_it03
    ch00_it06 --> ch04_it03
    ch04_it04["ch04.it04: Recovery Watermarks: What Is Safe to Acknowledge?"]
    ch04_it03 --> ch04_it04
    ch03_it06 --> ch04_it04
    ch02_it07 --> ch04_it04
    ch04_it05["ch04.it05: Crash Drills: Kill It at Every Step"]
    ch04_it04 --> ch04_it05
    ch01_it07 --> ch04_it05
    ch04_it06["ch04.it06: Incident: The Slot Is Gone"]
    ch04_it01 --> ch04_it06
    ch04_it04 --> ch04_it06
    ch03_it05 --> ch04_it06
    ch04_it07["ch04.it07: Lag, Heartbeats and Freshness"]
    ch04_it04 --> ch04_it07
    ch00_it08 --> ch04_it07
    ch05_it01["ch05.it01: Incident: Yesterday's Sales Counted Today"]
    ch00_it09 --> ch05_it01
    ch03_it04 --> ch05_it01
    ch04_it02 --> ch05_it01
    ch05_it02["ch05.it02: Event-Time Watermarks"]
    ch05_it01 --> ch05_it02
    ch04_it04 --> ch05_it02
    ch05_it03["ch05.it03: Watermarks Across Partitions"]
    ch05_it02 --> ch05_it03
    ch04_it02 --> ch05_it03
    ch05_it04["ch05.it04: Choosing the Delay from Observed Lateness"]
    ch05_it02 --> ch05_it04
    ch00_it02 --> ch05_it04
    ch05_it05["ch05.it05: Late Anyway: Drop, Divert or Correct"]
    ch05_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Aggregates Under Updates and Deletes"]
    ch05_it05 --> ch05_it06
    ch03_it04 --> ch05_it06
    ch02_it08 --> ch05_it06
    ch05_it07["ch05.it07: Build an Idempotent Daily Aggregator"]
    ch05_it06 --> ch05_it07
    ch05_it03 --> ch05_it07
    ch03_it07 --> ch05_it07
    ch06_it01["ch06.it01: Incident: The Rename Nobody Heard"]
    ch00_it11 --> ch06_it01
    ch03_it07 --> ch06_it01
    ch05_it07 --> ch06_it01
    ch06_it02["ch06.it02: How a Reader Resolves a Writer's Record"]
    ch06_it01 --> ch06_it02
    ch00_it10 --> ch06_it02
    ch06_it03["ch06.it03: Classifying Changes: Add, Remove, Rename, Retype"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Upgrade Order and Transitive Compatibility"]
    ch06_it03 --> ch06_it04
    ch04_it02 --> ch06_it04
    ch06_it05["ch06.it05: Write a Compatibility Checker"]
    ch06_it04 --> ch06_it05
    ch00_it06 --> ch06_it05
    ch06_it06["ch06.it06: Build a Tiny Schema Registry"]
    ch06_it05 --> ch06_it06
    ch04_it03 --> ch06_it06
    ch06_it07["ch06.it07: When the Source Table Changes Under CDC"]
    ch06_it06 --> ch06_it07
    ch03_it03 --> ch06_it07
    ch06_it08["ch06.it08: Breaking Changes: Expand, Migrate, Contract"]
    ch06_it07 --> ch06_it08
    ch06_it04 --> ch06_it08
    ch07_it01["ch07.it01: Incident: Every Row Arrived, Every Price Was Wrong"]
    ch06_it08 --> ch07_it01
    ch01_it07 --> ch07_it01
    ch05_it07 --> ch07_it01
    ch07_it02["ch07.it02: Expectations as Executable Queries"]
    ch07_it01 --> ch07_it02
    ch00_it03 --> ch07_it02
    ch07_it03["ch07.it03: Reconciliation and Business Invariants"]
    ch07_it02 --> ch07_it03
    ch04_it04 --> ch07_it03
    ch02_it04 --> ch07_it03
    ch07_it04["ch07.it04: Writing the Data Contract"]
    ch07_it03 --> ch07_it04
    ch06_it08 --> ch07_it04
    ch04_it07 --> ch07_it04
    ch07_it05["ch07.it05: Bronze, Silver and Gold as Trust Boundaries"]
    ch07_it04 --> ch07_it05
    ch03_it06 --> ch07_it05
    ch07_it06["ch07.it06: Turn Raw Changes into Clean Tables"]
    ch07_it05 --> ch07_it06
    ch03_it07 --> ch07_it06
    ch00_it03 --> ch07_it06
    ch07_it07["ch07.it07: Gates, Quarantine and Circuit Breakers"]
    ch07_it06 --> ch07_it07
    ch07_it04 --> ch07_it07
    ch07_it08["ch07.it08: Serving ML and AI Consumers"]
    ch07_it07 --> ch07_it08
    ch07_it06 --> ch07_it08
    ch01_it01 --> ch07_it08
    ch08_it01["ch08.it01: Incident: The Backfill That Rewrote History"]
    ch07_it07 --> ch08_it01
    ch05_it07 --> ch08_it01
    ch08_it02["ch08.it02: Deterministic Reprocessing"]
    ch08_it01 --> ch08_it02
    ch07_it06 --> ch08_it02
    ch04_it02 --> ch08_it02
    ch08_it03["ch08.it03: Backfill Across Schema Versions"]
    ch08_it02 --> ch08_it03
    ch06_it08 --> ch08_it03
    ch08_it04["ch08.it04: Resumable Backfill Under Duplicate Delivery"]
    ch08_it02 --> ch08_it04
    ch02_it08 --> ch08_it04
    ch08_it05["ch08.it05: Shadow Build, Validate, Swap"]
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch07_it07 --> ch08_it05
    ch08_it06["ch08.it06: Backfill While Changes Keep Arriving"]
    ch08_it05 --> ch08_it06
    ch04_it01 --> ch08_it06
    ch02_it06 --> ch08_it06
    ch08_it07["ch08.it07: Capstone Design: A Database You Have Never Seen"]
    ch08_it06 --> ch08_it07
    ch07_it08 --> ch08_it07
    ch06_it08 --> ch08_it07
    ch08_it08["ch08.it08: Capstone Build: End to End by Hand"]
    ch08_it07 --> ch08_it08
    ch04_it05 --> ch08_it08
    ch08_it09["ch08.it09: Capstone Chaos Test and Incident Runbook"]
    ch08_it08 --> ch08_it09
```

## Chapter 0: Pre-Training: Rows, Code, Clocks and Schemas *(Pre-Training)*

Build the minimum vocabulary and hand skills (SQL, Python, two clocks, two compatibility directions) that every later incident depends on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Tables, Rows and Keys | `conceptual` | Table, row and column, Primary key, Foreign key | Everyday computer use: installing applications and creating, editing and saving text files | A row is identified by its position in the table; Rows with identical visible values must be the same real-world thing | - |
| `ch00.it02` | Asking Questions in SQL: Filter and Aggregate | `procedural` | SELECT with WHERE, GROUP BY, Aggregate functions (COUNT, SUM, MAX) | ch00.it01, Integer and decimal arithmetic | Rows come back in insertion order without ORDER BY; NULL behaves like zero or an empty string | - |
| `ch00.it03` | Joins and the Row-Multiplication Trap | `procedural` | Inner and left join, One-to-many fan-out | ch00.it02 | A join never changes how many rows there are; DISTINCT is a safe universal fix for inflated totals | - |
| `ch00.it04` | Changing Data Inside Transactions | `mixed` | INSERT, UPDATE and DELETE, COMMIT and ROLLBACK, Atomicity | ch00.it02 | Others see each statement as soon as it runs inside a transaction; A crash mid-transaction leaves half the changes behind | - |
| `ch00.it05` | Python from Zero: Values, Collections and Loops | `procedural` | Variables and types, Lists and dictionaries, Loops and conditionals | Everyday computer use: installing applications and creating, editing and saving text files, Integer and decimal arithmetic | Assigning a list to a second name makes a copy; A variable updates itself when the values used to compute it change | - |
| `ch00.it06` | Functions, Errors and Running a Script | `procedural` | Functions and return values, Exceptions with try/except, Running a script from a terminal | ch00.it05 | Catching every exception and continuing makes code reliable; An error undoes the work the program already did | - |
| `ch00.it07` | Python Meets the Database: Parameters and JSON | `procedural` | Database connection and cursor, Parameterized query, JSON serialization and parsing | ch00.it04, ch00.it06 | Gluing strings together to build SQL is fine for internal tools; JSON preserves every database type, including exact decimals and timestamps | - |
| `ch00.it08` | Two Clocks: Event Time and Processing Time | `conceptual` | UTC instant and time zone, Event time, Processing time | ch00.it02, Reading calendar dates and clock times | Records arrive in the order the events happened; A local clock reading without a zone identifies one unique instant | - |
| `ch00.it09` | Tumbling Windows and Daily Buckets | `mixed` | Tumbling window, Half-open interval [start, end), Window-assignment arithmetic | ch00.it05, ch00.it08, Rearranging a single equation | An event exactly at midnight belongs to both days; Daily totals come out the same whichever clock is used | - |
| `ch00.it10` | Schemas: Types, Optional Fields and Defaults | `factual` | Schema as a promise about record shape, Required, optional and nullable, Default value, Avro and JSON Schema notation | ch00.it07 | Optional, nullable and having a default all mean the same thing; Any JSON that parses is valid data | - |
| `ch00.it11` | Backward and Forward Compatibility | `conceptual` | Writer schema versus reader schema, Backward compatibility, Forward compatibility | ch00.it10 | Backward compatible means old readers can read new data; Adding a field is always safe | - |

## Chapter 1: The Naive Pipeline and the Source It Hurts

Build the obvious copy-and-poll pipeline, then turn its failures against a live shop database into invariants every later design must keep.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | One Shop Database, Many Consumers | `conceptual` | Transactional (OLTP) versus analytical workload, Source, pipeline and sink, Consumers: dashboards, ML features, embedding retrieval | ch00.it02, ch00.it04 | Analytics can safely run straight against the production database; Models and search indexes will average out bad records | - |
| `ch01.it02` | Build the Full-Copy Pipeline by Hand | `procedural` | Extract and load, Full refresh, Atomic publish | ch01.it01, ch00.it07 | Truncate-then-insert is harmless because the job is quick; A script that exits without error produced a correct copy | - |
| `ch01.it03` | Incident: The Poller That Stalled Checkout | `conceptual` | Row lock and blocked writer, Long-running transaction, Index lookup versus full scan | ch01.it02, ch00.it04 | Reading data can never slow down writes; Adding an index removes all the cost of polling | `metaphor_illustration`: A shop with one order ledger: a slow stock-taker holds a hand on several lines while cashiers who need those lines queue, and another cashier writes freely on an untouched line. |
| `ch01.it04` | Incremental Polling with a Cursor | `procedural` | Polling cursor on updated_at, Keyset pagination with a tie-breaker, Small indexed batches | ch01.it03 | A timestamp-only cursor never skips rows that share a timestamp; OFFSET pagination stays stable while rows are changing | - |
| `ch01.it05` | Incident: Deleted at the Source, Alive in the Warehouse | `conceptual` | Hard delete versus soft delete, Ghost row, Collapsed intermediate states | ch01.it04 | Polling updated_at captures deletes safely; Polling more often is enough to see every state a row passed through | `comparison`: Matching source and warehouse shelves: an item removed from the source leaves a bare gap with no note, while the warehouse shelf still displays its ghost. |
| `ch01.it06` | Incident: The Commit That Landed Behind the Cursor | `conceptual` | Timestamp assigned before commit, Commit visibility order, Overlap (lookback) window | ch01.it04, ch00.it08 | A larger updated_at always means the row committed later; A few minutes of lookback guarantees completeness | - |
| `ch01.it07` | From Incidents to Pipeline Invariants | `mixed` | Pipeline invariant, Completeness and uniqueness, Convergence to source state, Key-set reconciliation | ch01.it03, ch01.it05, ch01.it06, ch00.it03 | Matching row counts prove the copy matches; A pipeline is correct if today's run looks right | - |

## Chapter 2: Doubled Revenue: Retries and Idempotent Sinks

A retried load inflates revenue, showing that delivery can repeat and that the sink's design is what makes repetition harmless.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Incident: The Retry That Inflated Revenue | `mixed` | Retry after partial failure, Duplicate delivery, Append-only load | ch01.it02, ch01.it07 | A failed job wrote nothing; Duplicates are rare enough to clean up by hand | - |
| `ch02.it02` | Why the Sender Can Never Be Sure | `conceptual` | Request-acknowledgement ambiguity, At-most-once delivery, At-least-once delivery | ch02.it01 | A reliable enough network or messaging product delivers each message exactly once; A timeout means the request did not happen | - |
| `ch02.it03` | Idempotency: Twice Has the Same Effect as Once | `conceptual` | Idempotent operation, Assignment versus increment, Replay safety | ch02.it02 | Idempotent means the code is guaranteed to run only once; Every UPDATE statement is idempotent | `metaphor_illustration`: An elevator call button pressed repeatedly still summons one elevator, beside a vending button that drops one more can with every paid press. |
| `ch02.it04` | Deterministic Identity for Rows and Events | `mixed` | Business key versus event identity, Deterministic event ID, Hash function | ch02.it03, ch00.it07 | A fresh random UUID assigned at load time allows later deduplication; Hashing row values alone always distinguishes real events | - |
| `ch02.it05` | Build an Upsert Sink | `procedural` | Unique constraint, Upsert (INSERT ON CONFLICT or MERGE) | ch02.it04, ch00.it04 | Checking with SELECT and then inserting is safe under concurrency; An upsert protects against duplicates without a unique constraint | - |
| `ch02.it06` | Version Guards and Tombstones | `procedural` | Per-key version, Conditional upsert, Tombstone | ch02.it05, ch01.it05 | The last message to arrive is the newest one; Physically removing a deleted sink row is safe under replay | - |
| `ch02.it07` | Commit Data and Progress Together | `procedural` | Atomic data-and-cursor commit, Crash-point analysis | ch02.it06, ch00.it04 | Saving the cursor before writing the data is a safe order; Two commits run back to back behave like one | - |
| `ch02.it08` | Effectively-Once Is an End-to-End Property | `conceptual` | Effectively-once processing, Deduplication ledger, Non-idempotent side effect | ch02.it07, ch02.it02 | Exactly-once delivery happens on its own, without an idempotent sink; A messaging system's exactly-once setting also protects external databases and services | - |

## Chapter 3: Log-Based CDC: Following the Database's Diary

Stop guessing changes from current state and read the database's own ordered record of committed changes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Write-Ahead Log in One Sitting | `conceptual` | Log-based change data capture (CDC), Write-ahead log, Log sequence number and commit order | ch00.it04, ch01.it05, ch01.it06 | The log is an optional debugging trace; Changes are reported in the order their transactions started | `metaphor_illustration`: A bound ledger that only gains new numbered lines, beside a chalkboard of current balances that is wiped and redrawn from those lines. |
| `ch03.it02` | Rebuild a Table by Replaying Changes | `procedural` | Log replay: changes applied in order produce state, Table-stream duality | ch03.it01, ch00.it06, ch02.it06 | Replay can start anywhere and still give the right table; Only the most recent log entries matter | - |
| `ch03.it03` | Logical Decoding: From Log Records to Row Changes | `conceptual` | Logical decoding, Captured table set (publication), Replica identity | ch03.it01 | The log stores the SQL statements that ran; Update and delete events always carry the full previous row | - |
| `ch03.it04` | Anatomy of a Change Event | `factual` | Operation type, Before and after images, Source position and transaction metadata | ch03.it03, ch00.it08, ch00.it10 | An event's arrival time is when the change happened; A delete event carries a new version of the row | - |
| `ch03.it05` | Replication Slots: The Bookmark That Pins the Log | `conceptual` | Replication slot, Confirmed position, Log retention pressure | ch03.it03 | A stopped consumer has no effect on the source database; The server never resends a change after a restart | `metaphor_illustration`: An absent reader's bookmark clamps a logbook so nothing after it may be shredded, while new pages pile toward the ceiling of a small archive room. |
| `ch03.it06` | Build a CDC Reader | `procedural` | Replication stream consumption loop, Persist, then acknowledge, Raw change table | ch03.it04, ch03.it05, ch02.it07, ch00.it07 | Acknowledging on receipt is as safe as acknowledging after storage; Events can be cleaned on the way in, so originals need not be kept | - |
| `ch03.it07` | Apply Changes Transactionally and Idempotently | `procedural` | Position-guarded apply, Source-transaction boundary, Key change as delete plus insert | ch03.it06, ch03.it02, ch02.it06 | Commit timestamps are a unique and safe ordering key; Each row change can be published independently of its transaction | - |

## Chapter 4: CDC That Survives Crashes: Snapshots, Offsets and Recovery

Join a snapshot to the live stream without gaps, fan changes out through a durable log, and restart from a position that is safe.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Incident: Half the Customers Are Missing | `mixed` | Initial snapshot, Consistent handoff position, Overlap versus gap | ch03.it07, ch01.it02 | Starting the stream will eventually deliver all existing rows; Taking the snapshot first and starting capture afterwards loses nothing | `metaphor_illustration`: A security camera already recording when a group photo is taken catches every later movement, contrasted with a camera switched on late that leaves an unrecorded stretch. |
| `ch04.it02` | A Durable Partitioned Log | `conceptual` | Topic and offset, Partition key and per-partition order, Independent consumers | ch03.it06, ch02.it02 | The log preserves one global order across partitions; A message disappears once one consumer has read it | `metaphor_illustration`: Several checkout lanes where each household always joins the same lane: order holds inside a lane while lanes move at visibly different speeds. |
| `ch04.it03` | Build a Tiny Partitioned Log | `procedural` | Append and read by offset, Hash partitioning, Committed consumer offset | ch04.it02, ch02.it04, ch00.it06 | Changing the partition count leaves every key in its old partition; Committing offsets makes processing exactly-once by itself | - |
| `ch04.it04` | Recovery Watermarks: What Is Safe to Acknowledge? | `mixed` | Recovery watermark across source, log and sink, Contiguous completed prefix, Restart position | ch04.it03, ch03.it06, ch02.it07 | Acknowledge the highest finished position even if earlier work is still in flight; One saved position is enough for every stage of the pipeline | - |
| `ch04.it05` | Crash Drills: Kill It at Every Step | `procedural` | Fault injection, Crash-point matrix, Convergence test | ch04.it04, ch01.it07 | A clean restart proves nothing was lost; Testing the success path also covers recovery | - |
| `ch04.it06` | Incident: The Slot Is Gone | `mixed` | Unrecoverable gap detection, Re-snapshot, Removing rows deleted during the gap | ch04.it01, ch04.it04, ch03.it05 | A recreated slot resumes where the old one stopped; Upserting a fresh snapshot fully repairs the sink | - |
| `ch04.it07` | Lag, Heartbeats and Freshness | `mixed` | End-to-end lag, Heartbeat event, Freshness objective | ch04.it04, ch00.it08 | No errors and no new events mean the pipeline is healthy; Backlog measured in messages equals staleness measured in time | - |

## Chapter 5: Late and Out-of-Order Events: Aggregates That Stay True

Fix daily numbers corrupted by delayed events by using the right clock, estimating when a day is done, and correcting it when the estimate fails.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Incident: Yesterday's Sales Counted Today | `mixed` | Late and out-of-order events, Business time, commit time and ingestion time | ch00.it09, ch03.it04, ch04.it02 | Database commit time is when the business event happened; Partition ordering means events arrive in event-time order | `metaphor_illustration`: A mailroom where letters with older postmarks keep landing in today's tray, as one clerk files by tray and another by postmark. |
| `ch05.it02` | Event-Time Watermarks | `conceptual` | Event-time watermark, Delay bound, Window finalization | ch05.it01, ch04.it04 | A watermark guarantees that nothing older can still arrive; An event-time watermark is the same thing as a CDC recovery position | - |
| `ch05.it03` | Watermarks Across Partitions | `mixed` | Per-partition watermark, Minimum combination, Idle partition | ch05.it02, ch04.it02 | The fastest partition should drive the watermark; Ignoring an idle partition carries no risk of late data | - |
| `ch05.it04` | Choosing the Delay from Observed Lateness | `mixed` | Lateness per event, Percentile by sorting and counting, Completeness-latency trade-off | ch05.it02, ch00.it02 | The average delay is a safe bound; A large enough finite delay guarantees completeness | - |
| `ch05.it05` | Late Anyway: Drop, Divert or Correct | `conceptual` | Allowed lateness, Late-event side output, Provisional versus restated result | ch05.it02, ch05.it04 | Dropping rare late events is harmless; A published daily number must never change | - |
| `ch05.it06` | Aggregates Under Updates and Deletes | `procedural` | Retract the old contribution and add the new, Recompute the affected window | ch05.it05, ch03.it04, ch02.it08 | Aggregates only ever need to add newly arrived rows; Incremental addition stays correct when a change is delivered twice | - |
| `ch05.it07` | Build an Idempotent Daily Aggregator | `procedural` | Dirty-window tracking, Idempotent window overwrite | ch05.it06, ch05.it03, ch03.it07 | Rerunning is safe however the results are written; Correct results on in-order test data show the aggregator is correct | - |

## Chapter 6: Silent Drift: Schema Evolution and the Registry

A harmless-looking source migration silently empties downstream fields, motivating machine-checked compatibility between every writer and reader.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Incident: The Rename Nobody Heard | `mixed` | Schema drift, Silent null substitution, Strict decoding that fails loudly | ch00.it11, ch03.it07, ch05.it07 | A breaking schema change raises an error immediately; Filling any missing field with NULL makes code more robust | - |
| `ch06.it02` | How a Reader Resolves a Writer's Record | `conceptual` | Avro schema resolution by field name, Reader defaults and ignored fields, Open versus closed JSON Schema content model | ch06.it01, ch00.it10 | The writer's default fills a field the reader expects but the data lacks; Avro compatibility rules carry over unchanged to JSON Schema | - |
| `ch06.it03` | Classifying Changes: Add, Remove, Rename, Retype | `procedural` | Two-direction compatibility test, Type promotion, Field alias | ch06.it02 | A rename is safe if the values are unchanged; Widening a numeric type is safe in both directions | `comparison`: Two paper-form scenes: a clerk with the new rulebook fills a box missing from an old form using a default, and a clerk with the old rulebook skips an unfamiliar box on a new form. |
| `ch06.it04` | Upgrade Order and Transitive Compatibility | `conceptual` | Consumer-first versus producer-first rollout, Full compatibility, Transitive compatibility | ch06.it03, ch04.it02 | Checking only the previous version protects a full replay; Producers can always deploy first | - |
| `ch06.it05` | Write a Compatibility Checker | `procedural` | Schema difference, Directional compatibility function | ch06.it04, ch00.it06 | Comparing schema text for equality is a compatibility check; Checking one direction covers both | - |
| `ch06.it06` | Build a Tiny Schema Registry | `procedural` | Subject and version, Schema ID carried with each message, Registration gate | ch06.it05, ch04.it03 | A registry automatically validates the meaning of every message; The latest schema alone can decode any stored record | - |
| `ch06.it07` | When the Source Table Changes Under CDC | `mixed` | Schema changes (DDL) are not row events, Table-metadata change detection, Pre-deploy migration gate | ch06.it06, ch03.it03 | CDC propagates source schema changes safely on its own; Adding a column with a default emits an update event for every existing row | - |
| `ch06.it08` | Breaking Changes: Expand, Migrate, Contract | `procedural` | Expand-contract migration, Versioned stream, Deprecation window | ch06.it07, ch06.it04 | One coordinated deploy is the simplest safe route; The old field can go as soon as the new consumers are live | - |

## Chapter 7: Right Count, Wrong Data: Contracts and Layered Trust

Data can arrive completely and parse cleanly yet be wrong, so trust must be earned through value-level checks enforced at layer boundaries.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Incident: Every Row Arrived, Every Price Was Wrong | `conceptual` | Structural versus semantic validity, Semantic corruption, Check blind spot | ch06.it08, ch01.it07, ch05.it07 | Downstream row-count checks catch semantic data corruption; A schema-compatible change cannot alter meaning | `comparison`: Two pallets with equal numbers of sealed, correctly labelled boxes: a cutaway shows one holds wrong contents while a counting clerk approves both. |
| `ch07.it02` | Expectations as Executable Queries | `procedural` | Violation query, Column domain rule, Referential check | ch07.it01, ch00.it03 | Source constraints make sink checks unnecessary; A bare pass or fail result is enough to act on | - |
| `ch07.it03` | Reconciliation and Business Invariants | `mixed` | Totals and checksums at one source position, Cross-table business invariant, Trailing-baseline comparison | ch07.it02, ch04.it04, ch02.it04 | Matching totals prove every row is right; Source-to-sink reconciliation detects an error that began at the source | - |
| `ch07.it04` | Writing the Data Contract | `mixed` | Data contract: shape, meaning, quality and freshness, Producer ownership, Change and violation policy | ch07.it03, ch06.it08, ch04.it07 | A data contract is just the schema; Writing a contract down enforces it | - |
| `ch07.it05` | Bronze, Silver and Gold as Trust Boundaries | `conceptual` | Immutable raw layer (bronze), Cleaned and conformed layer (silver), Consumer-ready layer (gold) | ch07.it04, ch03.it06 | The three layers are just three copies of the same data; Raw data should be corrected in place once a bug is found | `concept_diagram`: Three adjoining rooms (sealed archive, cleaning workshop, public showroom) with inspection points at the doorways and a side bay for rejected items. |
| `ch07.it06` | Turn Raw Changes into Clean Tables | `procedural` | Latest-per-key with ROW_NUMBER, History table with validity intervals, Deterministic tie-break | ch07.it05, ch03.it07, ch00.it03 | DISTINCT correctly removes replayed change events; A current-state table can answer what was true last month | - |
| `ch07.it07` | Gates, Quarantine and Circuit Breakers | `procedural` | Write-audit-publish, Quarantine table, Circuit breaker: halt or continue | ch07.it06, ch07.it04 | Silently dropping bad rows keeps the pipeline healthy; Alerting after publishing is as good as blocking before it | - |
| `ch07.it08` | Serving ML and AI Consumers | `conceptual` | Point-in-time correct feature join, Future-data leakage, Update and delete propagation to a retrieval index | ch07.it07, ch07.it06, ch01.it01 | The latest values are fine for building training data; Deleting a source row automatically removes its embedding from the search index | - |

## Chapter 8: Safe Backfills and the Unaided Build

Reprocess history deterministically despite drift and duplicates, then design, build and attack a pipeline for an unfamiliar database.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Incident: The Backfill That Rewrote History | `mixed` | Backfill, Sources of nondeterminism, Stale overwrite of live data | ch07.it07, ch05.it07 | A backfill is just the normal job run on old dates; The same code always produces the same output | - |
| `ch08.it02` | Deterministic Reprocessing | `conceptual` | Pinned input range, Pinned code and as-of reference data, Output depends only on declared inputs | ch08.it01, ch07.it06, ch04.it02 | Re-querying the live source reproduces history; The message log always retains everything a replay needs | - |
| `ch08.it03` | Backfill Across Schema Versions | `procedural` | Version-aware decoding, Upcasting old records, Unknown versus zero | ch08.it02, ch06.it08 | Missing historical fields can be filled with zero or an empty string; If the latest change was compatible, the current decoder can read all history | - |
| `ch08.it04` | Resumable Backfill Under Duplicate Delivery | `procedural` | Chunked partition overwrite, Backfill checkpoint, Deduplicate before aggregating | ch08.it02, ch02.it08 | Resume by appending from roughly where it failed; Duplicates in raw history were already dealt with the first time | - |
| `ch08.it05` | Shadow Build, Validate, Swap | `procedural` | Shadow table, Old-versus-new difference report, Atomic cutover and rollback | ch08.it03, ch08.it04, ch07.it07 | Fixing rows in place with UPDATE is the safest repair; Matching row counts are enough to approve the swap | `metaphor_illustration`: A replacement bridge finished and load-tested beside the one still carrying traffic, with a switchable junction that can send vehicles back. |
| `ch08.it06` | Backfill While Changes Keep Arriving | `mixed` | Low and high log markers around each chunk, Live change wins over chunk read, Catch-up before cutover | ch08.it05, ch04.it01, ch02.it06 | Source writes must be stopped to backfill safely; A backfill chunk can simply overwrite what live processing wrote | - |
| `ch08.it07` | Capstone Design: A Database You Have Never Seen | `mixed` | Source profiling, Per-table capture choice, Design decision record | ch08.it06, ch07.it08, ch06.it08 | One pipeline pattern fits every table; Polling is never acceptable once log-based CDC is available | - |
| `ch08.it08` | Capstone Build: End to End by Hand | `procedural` | End-to-end position tracing, Acceptance tests derived from invariants | ch08.it07, ch04.it05 | Components that pass alone will be correct together; A demo on clean data shows the pipeline is ready | - |
| `ch08.it09` | Capstone Chaos Test and Incident Runbook | `mixed` | Combined failure scenario, Symptom-to-invariant triage, Recovery runbook | ch08.it08 | Surviving each failure separately means surviving them together; Patching the dashboard number resolves the incident | - |
