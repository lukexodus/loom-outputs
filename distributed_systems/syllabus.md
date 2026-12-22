## Table of Contents: Distributed Systems

### Foundations: Code, Crashes, Messages, and Proof

- State and Handlers From a Blank Page
- What a Crash Erases
- Messages on an Unreliable Network
- Build a Toy Unreliable Network
- Logs, Replay, and Atomicity
- Interleavings and the Lost Update
- Deterministic State Machines
- Invariants and Counterexamples
- Arguing That It Can Never Happen
- Majorities Must Overlap
- Hashing and Modulo Placement
- Counting Failure Odds

### Partial Failure and the Language of Correctness

- Three Disasters in Slow Motion
- Slow or Dead? The Timeout Dilemma
- Retries Without Double Effects
- Name Your Adversary: System Models
- Safety and Liveness
- Two Generals: A Goal No Protocol Reaches

### Time, Causality, and Order

- Wall Clocks Lie
- How Last-Write-Wins Loses Data
- Happens-Before
- Lamport Clocks
- Vector Clocks Detect Concurrency

### Single-Leader Replication and Its Failures

- Shipping the Log to Followers
- What Does OK Promise?
- Stale Reads and Your Own Writes
- Reads That Go Back in Time
- Failover and Split-Brain
- Leases, Pauses, and Fencing Tokens

### Consistency Models and CAP

- Histories: What Clients Actually Saw
- Linearizability: Acting Like One Copy
- Weaker Contracts: Sequential, Causal, Eventual
- CAP and PACELC, Stated Precisely

### Replication Without a Single Leader

- Quorum Reads and Writes
- Where Quorums Break
- Healing Divergent Replicas
- Multiple Leaders and Write Conflicts
- Version Vectors and Siblings
- Merges That Always Converge: CRDTs

### Consensus I: Agreement, Terms, and Elections

- The Consensus Problem
- What FLP Does and Does Not Forbid
- Raft Terms: Watching Leadership Change
- Winning an Election
- Persist Before You Reply

### Consensus II: The Replicated Log and What Rests on It

- AppendEntries and Log Matching
- Who May Lead: The Election Restriction
- When Is an Entry Committed?
- Proving Committed Entries Survive
- Exactly-Once Effects Through the Log
- Serving Fresh Reads
- Changing Membership Safely
- Lab: Break Your Own Raft
- Consensus as a Service: Locks and Configuration

### Partitioning and Cross-Shard Coordination

- Key Ranges Versus Hashes
- Skew and Hot Keys
- Rebalancing and Consistent Hashing
- Who Owns This Shard Now?
- Secondary Indexes Across Shards
- Two-Phase Commit and the In-Doubt Window
- Replicated Commit Versus Sagas
- Buying Order With Bounded Clocks

### Design, Attack, and Defend

- From Product Brief to Falsifiable Guarantees
- Latency and Availability Budgets
- Composing the Architecture
- Failures That Are Not Clean
- Attacking a Design
- The Hostile Review
