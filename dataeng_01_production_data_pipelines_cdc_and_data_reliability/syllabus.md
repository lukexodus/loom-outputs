## Table of Contents: DataEng 01 — Production Data Pipelines, CDC and Data Reliability

### Pre-Training: Rows, Code, Clocks and Schemas

- Tables, Rows and Keys
- Asking Questions in SQL: Filter and Aggregate
- Joins and the Row-Multiplication Trap
- Changing Data Inside Transactions
- Python from Zero: Values, Collections and Loops
- Functions, Errors and Running a Script
- Python Meets the Database: Parameters and JSON
- Two Clocks: Event Time and Processing Time
- Tumbling Windows and Daily Buckets
- Schemas: Types, Optional Fields and Defaults
- Backward and Forward Compatibility

### The Naive Pipeline and the Source It Hurts

- One Shop Database, Many Consumers
- Build the Full-Copy Pipeline by Hand
- Incident: The Poller That Stalled Checkout
- Incremental Polling with a Cursor
- Incident: Deleted at the Source, Alive in the Warehouse
- Incident: The Commit That Landed Behind the Cursor
- From Incidents to Pipeline Invariants

### Doubled Revenue: Retries and Idempotent Sinks

- Incident: The Retry That Inflated Revenue
- Why the Sender Can Never Be Sure
- Idempotency: Twice Has the Same Effect as Once
- Deterministic Identity for Rows and Events
- Build an Upsert Sink
- Version Guards and Tombstones
- Commit Data and Progress Together
- Effectively-Once Is an End-to-End Property

### Log-Based CDC: Following the Database's Diary

- The Write-Ahead Log in One Sitting
- Rebuild a Table by Replaying Changes
- Logical Decoding: From Log Records to Row Changes
- Anatomy of a Change Event
- Replication Slots: The Bookmark That Pins the Log
- Build a CDC Reader
- Apply Changes Transactionally and Idempotently

### CDC That Survives Crashes: Snapshots, Offsets and Recovery

- Incident: Half the Customers Are Missing
- A Durable Partitioned Log
- Build a Tiny Partitioned Log
- Recovery Watermarks: What Is Safe to Acknowledge?
- Crash Drills: Kill It at Every Step
- Incident: The Slot Is Gone
- Lag, Heartbeats and Freshness

### Late and Out-of-Order Events: Aggregates That Stay True

- Incident: Yesterday's Sales Counted Today
- Event-Time Watermarks
- Watermarks Across Partitions
- Choosing the Delay from Observed Lateness
- Late Anyway: Drop, Divert or Correct
- Aggregates Under Updates and Deletes
- Build an Idempotent Daily Aggregator

### Silent Drift: Schema Evolution and the Registry

- Incident: The Rename Nobody Heard
- How a Reader Resolves a Writer's Record
- Classifying Changes: Add, Remove, Rename, Retype
- Upgrade Order and Transitive Compatibility
- Write a Compatibility Checker
- Build a Tiny Schema Registry
- When the Source Table Changes Under CDC
- Breaking Changes: Expand, Migrate, Contract

### Right Count, Wrong Data: Contracts and Layered Trust

- Incident: Every Row Arrived, Every Price Was Wrong
- Expectations as Executable Queries
- Reconciliation and Business Invariants
- Writing the Data Contract
- Bronze, Silver and Gold as Trust Boundaries
- Turn Raw Changes into Clean Tables
- Gates, Quarantine and Circuit Breakers
- Serving ML and AI Consumers

### Safe Backfills and the Unaided Build

- Incident: The Backfill That Rewrote History
- Deterministic Reprocessing
- Backfill Across Schema Versions
- Resumable Backfill Under Duplicate Delivery
- Shadow Build, Validate, Swap
- Backfill While Changes Keep Arriving
- Capstone Design: A Database You Have Never Seen
- Capstone Build: End to End by Hand
- Capstone Chaos Test and Incident Runbook
