# Course Blueprint: Distributed Systems

- **Expertise Level:** `novice`
- **Learning Goal:** Design and critique replication, partitioning, and consensus protocols: state safety and liveness properties, predict failure modes under partitions/clock skew/asynchrony, and defend an architecture against a hostile reviewer — unaided.
- **Assumed Prerequisites:** Reading and tracing short code snippets, Running a provided script from a command line, Basic arithmetic and rearranging a single equation, Everyday user-level familiarity with client-server apps
- **Detected Pre-Training Gaps:** Writing short programs from a blank page: state, functions, conditionals, loops, Process memory versus durable storage, and what a crash erases, Network behavior: delay, loss, duplication, reordering, timeouts, Reading and drawing space-time diagrams, Append-only logs, replay, and transaction atomicity, Concurrent interleavings, lost updates, and serializability, Deterministic state machines, Invariants and counterexamples, Proof by induction and by contradiction, Sets, intersections, and majority quorums, Hash functions and modular arithmetic, Counting-based failure probability and correlated failures

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)
Domain [Systems Thinking | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: State and Handlers From a Blank Page"]
    ch00_it02["ch00.it02: What a Crash Erases"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Messages on an Unreliable Network"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Build a Toy Unreliable Network"]
    ch00_it01 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Logs, Replay, and Atomicity"]
    ch00_it01 --> ch00_it05
    ch00_it02 --> ch00_it05
    ch00_it06["ch00.it06: Interleavings and the Lost Update"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Deterministic State Machines"]
    ch00_it01 --> ch00_it07
    ch00_it05 --> ch00_it07
    ch00_it08["ch00.it08: Invariants and Counterexamples"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Arguing That It Can Never Happen"]
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Majorities Must Overlap"]
    ch00_it09 --> ch00_it10
    ch00_it11["ch00.it11: Hashing and Modulo Placement"]
    ch00_it01 --> ch00_it11
    ch00_it12["ch00.it12: Counting Failure Odds"]
    ch00_it10 --> ch00_it12
    ch01_it01["ch01.it01: Three Disasters in Slow Motion"]
    ch00_it03 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: Slow or Dead? The Timeout Dilemma"]
    ch00_it03 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Retries Without Double Effects"]
    ch00_it02 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch00_it05 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Name Your Adversary: System Models"]
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Safety and Liveness"]
    ch00_it08 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Two Generals: A Goal No Protocol Reaches"]
    ch00_it09 --> ch01_it06
    ch01_it02 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: Wall Clocks Lie"]
    ch00_it02 --> ch02_it01
    ch00_it03 --> ch02_it01
    ch02_it02["ch02.it02: How Last-Write-Wins Loses Data"]
    ch01_it01 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Happens-Before"]
    ch00_it03 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Lamport Clocks"]
    ch00_it04 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Vector Clocks Detect Concurrency"]
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Shipping the Log to Followers"]
    ch00_it05 --> ch03_it01
    ch00_it07 --> ch03_it01
    ch01_it01 --> ch03_it01
    ch03_it02["ch03.it02: What Does OK Promise?"]
    ch01_it05 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Stale Reads and Your Own Writes"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Reads That Go Back in Time"]
    ch02_it03 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Failover and Split-Brain"]
    ch00_it10 --> ch03_it05
    ch01_it02 --> ch03_it05
    ch03_it02 --> ch03_it05
    ch03_it06["ch03.it06: Leases, Pauses, and Fencing Tokens"]
    ch02_it01 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch04_it01["ch04.it01: Histories: What Clients Actually Saw"]
    ch02_it03 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: Linearizability: Acting Like One Copy"]
    ch00_it06 --> ch04_it02
    ch00_it09 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Weaker Contracts: Sequential, Causal, Eventual"]
    ch01_it05 --> ch04_it03
    ch03_it04 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: CAP and PACELC, Stated Precisely"]
    ch00_it09 --> ch04_it04
    ch01_it04 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch05_it01["ch05.it01: Quorum Reads and Writes"]
    ch00_it04 --> ch05_it01
    ch00_it10 --> ch05_it01
    ch03_it03 --> ch05_it01
    ch05_it02["ch05.it02: Where Quorums Break"]
    ch01_it02 --> ch05_it02
    ch04_it02 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Healing Divergent Replicas"]
    ch00_it11 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it04["ch05.it04: Multiple Leaders and Write Conflicts"]
    ch02_it02 --> ch05_it04
    ch03_it01 --> ch05_it04
    ch03_it05 --> ch05_it04
    ch05_it05["ch05.it05: Version Vectors and Siblings"]
    ch02_it05 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Merges That Always Converge: CRDTs"]
    ch00_it08 --> ch05_it06
    ch01_it03 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch06_it01["ch06.it01: The Consensus Problem"]
    ch00_it10 --> ch06_it01
    ch01_it04 --> ch06_it01
    ch01_it05 --> ch06_it01
    ch03_it05 --> ch06_it01
    ch06_it02["ch06.it02: What FLP Does and Does Not Forbid"]
    ch01_it06 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Raft Terms: Watching Leadership Change"]
    ch02_it04 --> ch06_it03
    ch03_it05 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Winning an Election"]
    ch00_it09 --> ch06_it04
    ch00_it10 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Persist Before You Reply"]
    ch00_it02 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: AppendEntries and Log Matching"]
    ch00_it05 --> ch07_it01
    ch00_it09 --> ch07_it01
    ch06_it05 --> ch07_it01
    ch07_it02["ch07.it02: Who May Lead: The Election Restriction"]
    ch00_it10 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: When Is an Entry Committed?"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Proving Committed Entries Survive"]
    ch00_it09 --> ch07_it04
    ch00_it10 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Exactly-Once Effects Through the Log"]
    ch01_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Serving Fresh Reads"]
    ch03_it06 --> ch07_it06
    ch04_it02 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it07["ch07.it07: Changing Membership Safely"]
    ch00_it10 --> ch07_it07
    ch07_it04 --> ch07_it07
    ch07_it08["ch07.it08: Lab: Break Your Own Raft"]
    ch00_it04 --> ch07_it08
    ch00_it08 --> ch07_it08
    ch07_it04 --> ch07_it08
    ch07_it09["ch07.it09: Consensus as a Service: Locks and Configuration"]
    ch00_it06 --> ch07_it09
    ch03_it06 --> ch07_it09
    ch07_it06 --> ch07_it09
    ch08_it01["ch08.it01: Key Ranges Versus Hashes"]
    ch00_it11 --> ch08_it01
    ch03_it01 --> ch08_it01
    ch08_it02["ch08.it02: Skew and Hot Keys"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Rebalancing and Consistent Hashing"]
    ch00_it11 --> ch08_it03
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Who Owns This Shard Now?"]
    ch03_it06 --> ch08_it04
    ch07_it09 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Secondary Indexes Across Shards"]
    ch04_it03 --> ch08_it05
    ch08_it01 --> ch08_it05
    ch08_it06["ch08.it06: Two-Phase Commit and the In-Doubt Window"]
    ch00_it05 --> ch08_it06
    ch00_it06 --> ch08_it06
    ch06_it01 --> ch08_it06
    ch08_it01 --> ch08_it06
    ch08_it07["ch08.it07: Replicated Commit Versus Sagas"]
    ch01_it03 --> ch08_it07
    ch07_it04 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Buying Order With Bounded Clocks"]
    ch02_it01 --> ch08_it08
    ch04_it02 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch09_it01["ch09.it01: From Product Brief to Falsifiable Guarantees"]
    ch01_it04 --> ch09_it01
    ch01_it05 --> ch09_it01
    ch04_it04 --> ch09_it01
    ch09_it02["ch09.it02: Latency and Availability Budgets"]
    ch00_it12 --> ch09_it02
    ch07_it01 --> ch09_it02
    ch09_it01 --> ch09_it02
    ch09_it03["ch09.it03: Composing the Architecture"]
    ch05_it02 --> ch09_it03
    ch08_it04 --> ch09_it03
    ch08_it07 --> ch09_it03
    ch09_it02 --> ch09_it03
    ch09_it04["ch09.it04: Failures That Are Not Clean"]
    ch01_it03 --> ch09_it04
    ch06_it04 --> ch09_it04
    ch09_it01 --> ch09_it04
    ch09_it05["ch09.it05: Attacking a Design"]
    ch07_it08 --> ch09_it05
    ch09_it03 --> ch09_it05
    ch09_it04 --> ch09_it05
    ch09_it06["ch09.it06: The Hostile Review"]
    ch09_it05 --> ch09_it06
```

## Chapter 0: Foundations: Code, Crashes, Messages, and Proof *(Pre-Training)*

Before many machines can disagree, you must be able to program one, crash it, message it, and argue about what it can never do.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | State and Handlers From a Blank Page | `procedural` | variables and dictionaries as state, functions with parameters and return values, conditional branching | Reading and tracing short code snippets, Running a provided script from a command line | Being able to read code means being able to write it; Assigning a dictionary to a second name creates an independent copy |
| `ch00.it02` | What a Crash Erases | `conceptual` | process and in-memory state, durable storage and fsync, process crash versus power loss | ch00.it01 | A returned write call means the data is safely on disk; A restarted process remembers what it was in the middle of doing |
| `ch00.it03` | Messages on an Unreliable Network | `conceptual` | message passing without shared memory, delay, loss, duplication, and reordering, round trip and timeout, space-time diagram | ch00.it01, Everyday user-level familiarity with client-server apps | TCP guarantees the server processed a request exactly once; Messages arrive in the order sent, even across reconnections |
| `ch00.it04` | Build a Toy Unreliable Network | `procedural` | loops over events, list as a message queue, seeded random drop, duplication, and reorder | ch00.it01, ch00.it03 | A random failure seen once can never be reproduced; A handler that works when messages arrive in send order is correct |
| `ch00.it05` | Logs, Replay, and Atomicity | `mixed` | append-only write-ahead log, replay to rebuild state, transaction commit record | ch00.it01, ch00.it02 | The table is the source of truth and the log is only for debugging; Changes logged before a crash take effect even without a commit record |
| `ch00.it06` | Interleavings and the Lost Update | `conceptual` | interleaving of concurrent steps, lost update, atomic compare-and-set, serializable execution | ch00.it05 | Any transaction prevents lost updates at every isolation level; A race that never appeared in testing cannot happen |
| `ch00.it07` | Deterministic State Machines | `conceptual` | state machine: state, command, transition, determinism, same ordered log gives same state | ch00.it01, ch00.it05 | Receiving the same set of commands in any order yields the same state |
| `ch00.it08` | Invariants and Counterexamples | `conceptual` | predicate over a state, invariant, counterexample trace | ch00.it07 | Many passing test runs prove an invariant holds; An invariant only needs to hold when the system is idle |
| `ch00.it09` | Arguing That It Can Never Happen | `procedural` | induction over protocol steps, contradiction from the first violation | ch00.it08 | Checking the first few steps is a proof by induction; Assuming the invariant before a step is circular reasoning |
| `ch00.it10` | Majorities Must Overlap | `mixed` | set intersection, majority quorum, tolerating f crashes with 2f+1 nodes | ch00.it09, Basic arithmetic and rearranging a single equation | A fourth node lets a three-node majority system survive more crashes; Any two groups holding half the nodes must overlap |
| `ch00.it11` | Hashing and Modulo Placement | `procedural` | stable hash function, modulo bucketing | ch00.it01, Basic arithmetic and rearranging a single equation | Similar keys hash to neighboring buckets; A language's built-in hash returns the same value on every machine and run |
| `ch00.it12` | Counting Failure Odds | `procedural` | probability as a long-run fraction, multiplying independent failures, correlated failure domain | ch00.it10, Basic arithmetic and rearranging a single equation | Replicas fail independently wherever they are placed; Three nodes each down 1% of the time leave a majority system down 3% of the time |

## Chapter 1: Partial Failure and the Language of Correctness

Processes learn about each other only through unreliable messages, so every guarantee must say what may fail, what must never happen, and what must eventually happen.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Three Disasters in Slow Motion | `conceptual` | replica, network partition, stale read, split-brain | ch00.it03, ch00.it06, ch00.it07 | Adding a second copy automatically makes a system safer; A network partition means a node has crashed |
| `ch01.it02` | Slow or Dead? The Timeout Dilemma | `conceptual` | partial failure, indistinguishable executions, heartbeat failure detector, false suspicion | ch00.it03, ch01.it01 | A timeout proves the request was never executed; A long enough timeout eliminates false suspicion in an asynchronous network |
| `ch01.it03` | Retries Without Double Effects | `procedural` | at-most-once versus at-least-once, idempotent operation, durable request-ID deduplication | ch00.it02, ch00.it04, ch00.it05, ch01.it02 | The network can provide exactly-once delivery; Remembering processed request IDs in memory is enough |
| `ch01.it04` | Name Your Adversary: System Models | `conceptual` | synchronous, partially synchronous, and asynchronous timing, crash-stop and crash-recovery faults, omission and partition faults, Byzantine fault | ch01.it02 | Asynchronous just means the network is slow; Surviving crashes implies surviving corrupted or malicious nodes |
| `ch01.it05` | Safety and Liveness | `conceptual` | safety property, liveness property, finite versus never-ending violation | ch00.it08, ch01.it04 | Liveness means low latency; A system that stops responding has violated safety |
| `ch01.it06` | Two Generals: A Goal No Protocol Reaches | `conceptual` | uncertainty about the last message, impossibility argument, weakening the guarantee | ch00.it09, ch01.it02, ch01.it05 | Enough rounds of acknowledgements eventually make both sides certain |

## Chapter 2: Time, Causality, and Order

Physical clocks are unreliable witnesses, so order must be reconstructed from which events could have influenced which.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Wall Clocks Lie | `conceptual` | clock skew and drift, NTP correction, wall clock versus monotonic clock | ch00.it02, ch00.it03 | NTP-synchronized clocks agree exactly; Monotonic clock readings can be compared across machines |
| `ch02.it02` | How Last-Write-Wins Loses Data | `conceptual` | last-write-wins, silent loss of an acknowledged write | ch01.it01, ch02.it01 | The write with the larger timestamp happened later |
| `ch02.it03` | Happens-Before | `conceptual` | happens-before relation, concurrent events, causal chain | ch00.it03, ch02.it02 | Concurrent means occurring at the same instant; An earlier timestamp implies influence on a later event |
| `ch02.it04` | Lamport Clocks | `procedural` | logical counter, max-then-increment receive rule, total order by tie-break | ch00.it04, ch02.it03 | A smaller Lamport stamp means that event caused the other |
| `ch02.it05` | Vector Clocks Detect Concurrency | `procedural` | vector timestamp, element-wise comparison, merge on receive | ch02.it04 | Vector clocks resolve conflicting writes; Two incomparable vectors indicate a bug |

## Chapter 3: Single-Leader Replication and Its Failures

Letting one node order all writes is simple until lag and failover reveal what an acknowledgement really promised.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Shipping the Log to Followers | `mixed` | leader and follower roles, replication log, follower log position | ch00.it05, ch00.it07, ch01.it01 | Replication makes backups unnecessary; Followers may apply entries in any order as long as all arrive |
| `ch03.it02` | What Does OK Promise? | `conceptual` | synchronous acknowledgement, asynchronous acknowledgement, data-loss window | ch01.it05, ch03.it01 | An acknowledged write always survives failover; Waiting for every follower is strictly better |
| `ch03.it03` | Stale Reads and Your Own Writes | `conceptual` | replication lag, read-your-writes guarantee | ch03.it02 | Lag is a tiny, bounded delay that can be ignored |
| `ch03.it04` | Reads That Go Back in Time | `conceptual` | monotonic reads, consistent-prefix reads | ch02.it03, ch03.it03 | Reading your own writes implies every other ordering guarantee |
| `ch03.it05` | Failover and Split-Brain | `mixed` | leader promotion, divergent histories from two leaders, epoch number | ch00.it10, ch01.it02, ch03.it02 | The old leader knows it has been replaced; Promoting the most up-to-date follower alone prevents split-brain |
| `ch03.it06` | Leases, Pauses, and Fencing Tokens | `procedural` | time-bounded lease, process pause, fencing token checked by the resource | ch02.it01, ch03.it05 | A lock with a timeout guarantees mutual exclusion; Checking your own lease just before writing makes the write safe |

## Chapter 4: Consistency Models and CAP

A consistency model is a contract about which client-observed histories are legal, and stronger contracts cost availability or latency.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Histories: What Clients Actually Saw | `procedural` | operation invocation and response, overlapping operations, read-write register specification | ch02.it03, ch03.it03 | An operation takes effect the instant the client sends it |
| `ch04.it02` | Linearizability: Acting Like One Copy | `mixed` | linearization point, real-time order constraint, single-copy illusion | ch00.it06, ch00.it09, ch04.it01 | Linearizable and serializable mean the same thing; All replicas must hold identical data at every instant |
| `ch04.it03` | Weaker Contracts: Sequential, Causal, Eventual | `conceptual` | sequential consistency, causal consistency, eventual consistency | ch01.it05, ch03.it04, ch04.it02 | Eventual consistency promises fresh reads after a short bounded delay; Causal consistency orders concurrent writes identically everywhere |
| `ch04.it04` | CAP and PACELC, Stated Precisely | `conceptual` | CAP definition of availability, forced choice during a partition, latency versus consistency without a partition | ch00.it09, ch01.it04, ch04.it02 | CAP means pick any two of three; A distributed system can simply opt out of partitions |

## Chapter 5: Replication Without a Single Leader

Without one node to order writes, correctness rests on overlapping quorums and merge rules, each with sharp limits.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Quorum Reads and Writes | `procedural` | replica count N with write and read quorums, the W + R > N overlap rule, version numbers to pick the newest value | ch00.it04, ch00.it10, ch03.it03 | W + R > N by itself guarantees linearizability; The value held by most responders is the newest |
| `ch05.it02` | Where Quorums Break | `conceptual` | partially failed write, new-then-old read inversion, sloppy quorum and hinted handoff | ch01.it02, ch04.it02, ch05.it01 | A write that reports failure is rolled back everywhere; A sloppy quorum gives the same overlap guarantee as a strict one |
| `ch05.it03` | Healing Divergent Replicas | `mixed` | read repair, anti-entropy with Merkle trees, tombstone | ch00.it11, ch05.it01 | Removing a key from reachable replicas deletes it; Read repair alone eventually fixes every replica |
| `ch05.it04` | Multiple Leaders and Write Conflicts | `conceptual` | multi-leader replication, write-write conflict, conflict avoidance through a home leader | ch02.it02, ch03.it01, ch03.it05 | Conflicts are too rare to design for; A second leader adds capacity without changing any guarantee |
| `ch05.it05` | Version Vectors and Siblings | `procedural` | version vector per value, causal context on writes, sibling values | ch02.it05, ch05.it04 | Taking the union of siblings is always a correct merge |
| `ch05.it06` | Merges That Always Converge: CRDTs | `procedural` | commutative, associative, idempotent merge, grow-only counter, strong eventual consistency | ch00.it08, ch01.it03, ch05.it05 | CRDTs make any application logic conflict-free; Summing two replicas' totals is a safe merge |

## Chapter 6: Consensus I: Agreement, Terms, and Elections

Consensus lets a group make one irreversible decision despite crashes, and Raft builds it from numbered terms and majority votes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Consensus Problem | `conceptual` | agreement, validity, termination | ch00.it10, ch01.it04, ch01.it05, ch03.it05 | Every node must be up before a value can be decided; A single round of majority voting is a consensus protocol |
| `ch06.it02` | What FLP Does and Does Not Forbid | `conceptual` | FLP impossibility result, partial synchrony for liveness, randomization for liveness | ch01.it06, ch06.it01 | FLP shows consensus is impossible in practice; FLP says an asynchronous protocol must eventually decide wrongly |
| `ch06.it03` | Raft Terms: Watching Leadership Change | `mixed` | term number, follower, candidate, and leader roles, step down on a higher term | ch02.it04, ch03.it05, ch06.it01 | Only one node can believe it is leader at any moment; A term is a fixed length of time |
| `ch06.it04` | Winning an Election | `procedural` | RequestVote exchange, one vote per term, randomized election timeout | ch00.it09, ch00.it10, ch06.it02, ch06.it03 | Randomized timeouts are what make elections safe; A minority partition can elect a leader if it times out first |
| `ch06.it05` | Persist Before You Reply | `procedural` | persistent term and vote, persist-before-reply ordering | ch00.it02, ch06.it04 | Saving state just after sending the reply is good enough |

## Chapter 7: Consensus II: The Replicated Log and What Rests on It

An elected leader turns repeated agreement into a replicated log whose rules ensure committed entries are never lost or reordered.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | AppendEntries and Log Matching | `procedural` | previous-entry consistency check, log matching property, conflicting suffix replacement | ch00.it05, ch00.it09, ch06.it05 | Every entry that reaches any log will eventually be committed; A follower keeps its conflicting entries alongside the leader's |
| `ch07.it02` | Who May Lead: The Election Restriction | `conceptual` | last-term-then-index comparison, vote refusal to stale candidates | ch00.it10, ch07.it01 | The longest log is the most up to date |
| `ch07.it03` | When Is an Entry Committed? | `conceptual` | commit index, current-term commit rule, indirect commitment of earlier entries | ch07.it02 | An entry stored on a majority is automatically committed |
| `ch07.it04` | Proving Committed Entries Survive | `procedural` | leader completeness, state machine safety, timing condition for progress | ch00.it09, ch00.it10, ch07.it03 | Raft's safety depends on the same timing assumptions as its liveness |
| `ch07.it05` | Exactly-Once Effects Through the Log | `procedural` | client session and sequence number, deduplication inside the state machine | ch01.it03, ch07.it04 | Raft executes every client command exactly once automatically; The deduplication table only needs to exist on the current leader |
| `ch07.it06` | Serving Fresh Reads | `conceptual` | ReadIndex leadership confirmation, lease-based read, no-op entry at the start of a term | ch03.it06, ch04.it02, ch07.it04 | Reading from the leader is always linearizable |
| `ch07.it07` | Changing Membership Safely | `mixed` | disjoint-majorities hazard, one-server-at-a-time change, non-voting catch-up | ch00.it10, ch07.it04 | Changing members is just a configuration file rollout; An empty new node can vote immediately with no availability risk |
| `ch07.it08` | Lab: Break Your Own Raft | `procedural` | fault-injection schedule, automated invariant checks, rule removal experiment | ch00.it04, ch00.it08, ch07.it04 | Thousands of passing random runs prove the implementation correct |
| `ch07.it09` | Consensus as a Service: Locks and Configuration | `mixed` | coordination service, linearizable compare-and-set lock, consensus-issued fencing token | ch00.it06, ch03.it06, ch07.it06 | A consensus-backed lock makes the whole application safe; Sending all application data through one consensus group will scale it |

## Chapter 8: Partitioning and Cross-Shard Coordination

Splitting data buys scale at the price of new problems: balance, ownership, and atomicity across independent replication groups.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Key Ranges Versus Hashes | `conceptual` | partition (shard), key-range partitioning, hash partitioning | ch00.it11, ch03.it01 | Partitioning and replication are alternative choices |
| `ch08.it02` | Skew and Hot Keys | `conceptual` | load skew, hot key, key splitting | ch08.it01 | Hashing keys eliminates hot spots; Equal data per shard means equal load |
| `ch08.it03` | Rebalancing and Consistent Hashing | `procedural` | key movement under mod N, hash ring with virtual nodes, fixed partition count | ch00.it11, ch08.it01 | Consistent hashing balances load perfectly; Rebalancing is free once the new map is computed |
| `ch08.it04` | Who Owns This Shard Now? | `mixed` | partition map, request routing, ownership epoch during migration | ch03.it06, ch07.it09, ch08.it03 | A partition map update takes effect everywhere instantly |
| `ch08.it05` | Secondary Indexes Across Shards | `conceptual` | document-partitioned local index, term-partitioned global index, scatter-gather read | ch04.it03, ch08.it01 | A global index stays consistent with the data at no extra cost |
| `ch08.it06` | Two-Phase Commit and the In-Doubt Window | `mixed` | coordinator and participants, prepare vote as a durable promise, in-doubt blocked state | ch00.it05, ch00.it06, ch06.it01, ch08.it01 | A participant that voted yes may abort after a timeout; Two-phase commit tolerates coordinator failure as consensus does |
| `ch08.it07` | Replicated Commit Versus Sagas | `conceptual` | two-phase commit over consensus groups, saga with compensating actions, exposed intermediate state | ch01.it03, ch07.it04, ch08.it06 | A saga gives the same isolation as a transaction; Replicating the coordinator removes every source of blocking |
| `ch08.it08` | Buying Order With Bounded Clocks | `conceptual` | clock uncertainty interval, commit wait | ch02.it01, ch04.it02, ch08.it07 | Atomic clocks or GPS reduce clock error to zero |

## Chapter 9: Design, Attack, and Defend

A design is defensible only when each guarantee is tied to a mechanism, an assumption, and a trace of what happens when that assumption fails.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | From Product Brief to Falsifiable Guarantees | `procedural` | invariant-first requirements, per-operation guarantee, fault budget | ch01.it04, ch01.it05, ch04.it04 | One consistency level should cover the whole system; 'Highly available and consistent' is a usable requirement |
| `ch09.it02` | Latency and Availability Budgets | `procedural` | quorum round-trip latency, failure-domain placement, quorum availability estimate | ch00.it12, ch07.it01, ch09.it01 | Spreading replicas across regions costs nothing in write latency; More replicas always make writes more available |
| `ch09.it03` | Composing the Architecture | `mixed` | control plane versus data plane, decision record with rejected alternative, guarantees across component boundaries | ch05.it02, ch08.it04, ch08.it07, ch09.it02 | Combining individually correct components yields a correct system |
| `ch09.it04` | Failures That Are Not Clean | `conceptual` | gray failure, asymmetric partition, retry storm, backoff with jitter | ch01.it03, ch06.it04, ch09.it01 | A node is either up or down, and everyone agrees which; Retrying harder helps a struggling service recover |
| `ch09.it05` | Attacking a Design | `procedural` | adversarial fault schedule, guarantee-by-fault audit | ch07.it08, ch09.it03, ch09.it04 | A design with no known failing trace has been proven correct |
| `ch09.it06` | The Hostile Review | `mixed` | claim, mechanism, assumption answer, conceding a boundary, repair with its new cost | ch09.it05 | A strong defense never concedes a weakness; Naming a technology such as Raft or Kafka answers an objection |
