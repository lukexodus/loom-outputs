## The Hostile Review

### Advance Organizer

**Where you are.** This is the last unit of the curriculum. In ch09.it05 (Attacking a Design) you chose a guarantee and a fault, then wrote the trace that breaks the guarantee. A trace is a step-by-step list of events. This unit swaps the seat. A hostile reviewer attacks your design, and you answer without notes.

**The problem.** Defenders lose reviews in two ways. Some name a product ("we use Raft") and stop, so the reviewer's trace is still standing. Others claim "never loses data" with no boundary, and one trace makes the claim false. Both answers skip the same three facts: what is promised, why it holds, and when it stops holding.

**Four moves, new this unit.** Each one is a sentence you can write.

| Move | Plain meaning | Test it must pass |
| --- | --- | --- |
| **Claim** | One sentence naming the operation, the guarantee, and the fault budget (the failures the design promises to survive). | A reviewer can write a counterexample trace against it. |
| **Mechanism** | The specific protocol rule that makes the claim true. | You can say which step breaks if the rule is deleted. |
| **Assumption answer** | The condition the mechanism needs, named so the reviewer can check it, and whether it sits inside the fault budget. | One trace can confirm or refute it. |
| **Concede-and-repair** | Where the assumption fails, name the fault, the trace, and whether safety or liveness is lost. Then give the fix and its price. | After the fix, every other guarantee is re-checked. |

Concession and repair count as one move. A concession with no repair is only a confession. A repair with no concession is a patch nobody can audit.

Each concession is typed with the split from ch01.it05. **Safety lost** means a wrong thing happened or a promised thing was lost. **Liveness lost** means a promised thing never happens. The two have different severity, so a defense must say which one it conceded.

> [!question] Entry Prediction  
> **LedgerKV** is a 3-node replicated key-value store holding account balances. A write is acknowledged only after a majority (2 of 3 nodes) has written it to disk with fsync. Nodes N1 and N2 share **Rack A**, which has one power feed. N3 sits in **Rack B**. The design doc says: *"An acknowledged write is never lost, and the store stays available through any single node failure."*
>
> The reviewer says: *"Rack A just lost power. N1 and N2 are dark. N3 is up."*
>
> Predict before opening the key:  
> (a) What happens to a write acknowledged yesterday?  
> (b) What happens to a new write submitted now?  
> (c) Is the doc's sentence false, and if so, which part?

> [!check]- Answer & Why  
> **(a)** The write survives. Power loss is a crash-recovery fault, meaning the node dies but its disk keeps its contents. The write was fsynced before the acknowledgement, so N1 and N2 replay their logs when power returns.
>
> **(b)** It cannot commit. N3 alone is 1 node of 3, so it cannot win an election or form a majority. Writes, and linearizable reads, stall until a second node returns. That is **liveness lost, safety intact**.
>
> **(c)** The sentence is literally true, because one node failing is survivable. The flaw is the fault budget. The layout puts a whole majority inside one rack, so the rack is the real unit of failure. Because the claim never named racks, the reviewer chose them. Conceding "data loss" here would be an over-concession, since the trace shows only a stall.

### Concrete-to-Abstract Model

#### Concrete: the same review, escalated

The reviewer escalates: *"Rack A did not just lose power. It burned. The disks are gone. What about yesterday's write?"*

**Weak defense:** "We use Raft, so committed writes are safe."

The trace below stands against it. Every number from here on is an illustrative input, not a measurement.

1. A client writes `x=5`. Leader N1 appends it and sends it to N2. N2 fsyncs, so the majority {N1, N2} holds it. N1 acknowledges. N3 is lagging and lacks the entry.
2. Rack A burns, and the N1 and N2 disks are destroyed.
3. N3 is 1 of 3 and cannot elect a leader. At 3 a.m. an operator forces N3 to start as a one-node cluster to restore service.
4. The store answers with the old value, and `x=5` is gone. An acknowledged write was lost.

The weak answer fails because "Raft" is a name, and the objection is about one guarantee under one fault. The trace breaks no Raft rule. It steps outside the assumption that Raft's guarantee rests on.

**Strong defense, five lines:**

- **Claim.** An acknowledged write survives any failure that leaves at least one node of its commit majority with its disk intact. That covers any single-node loss and power loss to any set of nodes.
- **Mechanism.** The leader acknowledges only after a majority has fsynced the entry. A later leader needs votes from a majority, and that majority must overlap the commit majority in at least one node. The vote rule compares last log term, then last index, and refuses any candidate missing the entry (ch07.it04, leader completeness).
- **Assumption.** At least one node of every commit majority keeps its disk. Here one rack holds a full majority, so rack-level disk loss is outside what the design covers.
- **Concession.** Destroying Rack A can erase every copy of an entry. N3 then cannot elect a leader (**liveness lost**), and a forced restart loses acknowledged writes (**safety lost**, specifically durability). This is a design flaw, not a deployment detail.
- **Repair and cost.** Put one node in each of three failure domains (zones).
  - **Latency.** Commit latency is roughly the nearest follower's round trip plus its fsync. In-rack that is $0.5 + 2 = 2.5$ ms. Cross-zone it becomes $6 + 2 = 8$ ms, about 3× slower.
  - **Availability.** Assume each domain is independently down with probability $p = 0.01$. Before the repair, availability is lost exactly when Rack A is down, so unavailability is $p = 0.01$. After it, availability is lost when two or more of three zones are down: $3p^2(1-p) + p^3 \approx 0.0003$, about 34× better.

#### Representational: the shape of every defense

```mermaid
flowchart TD
  A["Hostile attack: a trace under some fault"] --> B["Trace it first: does the design really break?"]
  B --> C["Claim: guarantee, operation, fault budget"]
  C --> D["Mechanism: the protocol rule that makes it true"]
  D --> E["Assumption: what the rule needs. Inside the fault budget?"]
  E -->|"holds"| F["Answer ends: claim, mechanism, assumption"]
  E -->|"fails"| G["Concede: name the fault, the trace, safety or liveness lost"]
  G --> H["Repair and its new cost"]
  H --> I["Re-audit every other guarantee on the repaired design"]
  I -->|"another guarantee got worse"| G
  I -->|"none worse, or each worse cell is a stated cost"| J["Answer ends with the cost written down"]
```

The loop from the re-audit back to the concession is what "no silent weakening" means. A repair is a new design, so the whole audit must be recomputed on it.

#### The audit, before → after the zone repair

| Guarantee | One node crashes | One failure domain loses power | One failure domain destroyed | Leader partitioned from both others |
| --- | --- | --- | --- | --- |
| Acknowledged write survives | holds → holds | holds → holds | **lost → holds** | holds → holds |
| Writes accepted | holds → holds | stalls → holds | stalls → holds | majority side only → majority side only |

Before the repair, "failure domain" means Rack A, which holds two nodes. After it, a domain holds one node. The cost row sits outside the table: commit latency goes from 2.5 ms to 8 ms, and it is written down as the price of the two improved cells.

#### Abstract: the invariant

$$
\text{for each claimed } G:\quad M(G)\ \wedge\ A(G)\ \Rightarrow\ G,\qquad A(G)\ \text{is implied by the fault budget, or the gap is conceded}
$$

Here $M$ is the mechanism and $A$ is the assumption. A repair is valid only if, in the recomputed audit table, no cell got worse unless it is listed as a stated cost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the stale-read attack

**Setup.** A teammate wants the leader to answer reads straight from its in-memory state, to skip a network round trip. The doc says reads are linearizable: a read that starts after a write is acknowledged returns that write or something newer.

**Attack.** N1 is leader in term 4. A partition separates N1 from N2 and N3, and all three stay alive. N2 wins term 5 and commits `balance=70`, which was 100. A client on N1's side of the partition reads the balance.

**Step 1: trace first.** N1 hears nothing, so it still believes it leads term 4. It answers from memory: 100. The write of 70 was acknowledged before the read began, so the read must return 70. This is a stale read from a deposed leader, the split-brain shape of two nodes each believing they lead. Tracing first matters because defending a design that really breaks is a concession in disguise.

**Step 2: claim.** A read submitted after a write to the same key was acknowledged returns that write or a later one, whenever a majority of nodes is up and mutually connected. A read that cannot be confirmed blocks rather than answering stale.

**Step 3: mechanism (ReadIndex).**

1. After its no-op entry for the term has committed, the leader records its current commit index.
2. It sends a heartbeat round and waits for a majority to confirm they still follow it in this term.
3. It waits until its state machine has applied up to the recorded index.
4. It answers.

Step 2 kills the trace: N1's heartbeats reach no majority, so it never confirms and never answers. Delete step 2 and the stale read returns. That is the rule-removal check showing the rule is load-bearing.

**Step 4: assumption.** The rule needs only a message round trip to a majority, with no clock assumption. It survives clock skew and process pauses, unlike a lease-based read, which assumes bounded drift. The partition is inside the fault budget.

**Step 5: concession.** Clients stuck on the minority side get no answer until they reach the majority side or the partition heals. This is the forced choice from ch04.it04: consistency over availability during a partition, so **liveness is lost for the minority side and safety is kept**. Even with no partition there is the PACELC cost: every read pays a round trip to confirm leadership.

**Step 6: repair and cost.** The dashboard team objects: "90% of our reads are for display, and 6 ms is too slow."

- **Rejected repair:** making every read local. That would silently weaken the guarantee for every caller.
- **Chosen repair:** add a second, explicitly named operation.
  - `read_linearizable` uses ReadIndex and costs about a nearest-follower round trip, roughly 6 ms in the three-zone layout.
  - `read_stale_ok` is served by any replica and returns the applied log index, so callers can see how old the data is. It gives consistent-prefix reads but not read-your-writes.
- **Cost:** callers must choose, and dashboards may show data that lags by the replication lag.
- **Audit:** write guarantees and linearizable reads are unchanged. The new guarantee is per-operation and stated.

#### Faded example

> [!question] Faded Step: the in-doubt coordinator  
> LedgerKV is now sharded. Account A lives on shard 1 and account B on shard 2, and each shard is its own 3-node replica group in the three-zone layout. A transfer of 30 from A to B uses two-phase commit with one coordinator process that has a single disk.
>
> **Attack:** *"Both shards voted yes to prepare. The coordinator crashed and its disk is gone. Your doc says transfers are atomic."*
>
> **Given.**
>
> - **Trace:** both shards hold the prepared transaction and wait. Neither received a decision.
> - **Claim:** a transfer either applies on both shards or on neither.
> - **Mechanism:** a yes vote is a durable promise. The shard has committed the prepared record through its own replica group and will not abort on its own. The coordinator writes its decision record before telling anyone.
>
> **Fill in:**
>
> 1. The assumption.
> 2. The concession, typed as safety or liveness lost, and which accounts it hits.
> 3. A repair and its new cost. Use 8 ms for any replicated commit and 2 ms for the coordinator's single fsync. Count the sequential steps: prepare, decision record, commit.

> [!check]- Answer & Why  
> **Assumption.** The coordinator's decision record survives, and the coordinator is eventually reachable. The mechanism only works if someone holds the decision that all participants can ask for.
>
> **Concession.** Each shard sees two executions it cannot tell apart. In one, the coordinator died before deciding. In the other, it decided commit, told the other shard, and then died. The other shard may already have applied the transfer, so neither shard can safely abort or commit alone. They stay in the **in-doubt window** (ch08.it06), holding locks on A and B. Atomicity is preserved because nobody guesses, so **safety is kept and liveness is lost** for those two accounts until the decision is recovered. If an operator guesses wrong, safety is lost too.
>
> **Repair and cost.** Run the coordinator as its own consensus group, so the decision record is a replicated command ("two-phase commit over consensus groups"). This removes the single-disk dependency.
>
> - **Latency before:** $8 + 2 + 8 = 18$ ms.
> - **Latency after:** $8 + 8 + 8 = 24$ ms.
> - **Added cost:** 6 ms, or +33%, plus another replica group to operate.
> - **Alternative for the decision record:** a saga with compensating actions. It would remove the blocking, but it exposes the intermediate state of A debited and B not yet credited. That is a weaker isolation guarantee than the doc claims, so it is recorded as rejected.
>
> The coordinator group can still be blocked if it loses its own majority. State that as the remaining boundary.

#### Misconception repair 1: "A strong defense never concedes a weakness"

An unconceded claim is either false or too vague to test. The rack fire, the minority-side read, and the in-doubt window each had a trace the reviewer could produce without your help. Conceding turns the reviewer's finding into your finding, with the boundary and the repair already attached.

A concession is not hedging like "mostly reliable". It names the fault, the trace, and which guarantee type is lost.

The boundary runs the other way too. Concede only what the trace supports. In the entry prediction, power loss produced a stall, so conceding "data loss" would have been wrong. It would have hidden the real flaw, which was the rack holding a majority.

#### Misconception repair 2: "Naming a technology answers an objection"

A name does not fix the guarantee, because the mechanism and its configuration do.

- **LedgerKV with local reads** is a Raft cluster that serves stale reads. LedgerKV with ReadIndex is linearizable. The product name is the same in both.
- **Kafka** acknowledges a write after the partition leader alone has it when configured with `acks=1`. A leader crash right after that acknowledgement can lose the write. With `acks=all`, the acknowledgement waits for the in-sync replicas, and `min.insync.replicas` sets the floor.

An answer that is only a product name has no claim, no mechanism, and no assumption. The reviewer's trace is still standing after it.

### Exit Check (Production & Transfer)

> [!question] Question 1: Causal explanation  
> The LedgerKV doc can truthfully say "acknowledged writes survive loss of power to Rack A" but cannot say "acknowledged writes survive destruction of Rack A." Using mechanism and assumption, explain exactly where the two cases differ. Type each failure as safety lost or liveness lost.

> [!check]- Answer & Why  
> The mechanism is the same in both cases: fsync-before-acknowledge on a majority, plus the vote rule that makes any new leader copy the entry. The difference is the assumption, which is that at least one node of the commit majority keeps its disk.
>
> - **Power loss** is a crash-recovery fault. The disks survive, so the assumption holds. Both nodes replay their logs on restart and the write is intact. Only **liveness** is lost, while two nodes are dark.
> - **Destruction** takes the disks. The commit majority was {N1, N2}, so every copy can vanish. If someone forces N3 to restart, an acknowledged write is lost, which is **safety (durability) lost**.
>
> The mechanism did not change. The assumption failed, so the outcome changed.

> [!question] Question 2: Transfer to a new system  
> A document store's design says: "A client acquires a lock with a 10-second lease from a coordination service. While it holds the lease, only that client writes document D."
>
> **Attack:** *"Client C acquires the lock, then pauses 15 seconds in garbage collection. The lease expires and client E acquires the lock and writes. C wakes, still believes it holds the lock, and writes."*
>
> Trace the attack, then write the five-line defense for a repaired design: claim, mechanism, assumption, concession, repair with cost.

> [!check]- Answer & Why  
> **Trace.** C's late write lands after E's and overwrites it. This is a lost update, a silent loss of an acknowledged write. A paused client cannot know its lease expired, so no lease length fixes this.
>
> **Claim.** A write from an older lock holder is never applied after a newer holder's write has been applied. This holds under process pauses, clock skew, and delayed messages, while the lock service has a majority.
>
> **Mechanism.** The coordination service issues a fencing token with every grant. It is a monotonically increasing number, taken from a linearizable counter or compare-and-set. The storage layer checks the token on every write and rejects any token lower than the highest it has seen.
>
> **Assumption.** The storage enforces the check, because the resource decides, not the client. It stores the highest token per document durably. Tokens come from a linearizable source.
>
> **Concession.** If the lock service loses its majority, no new grants are issued, so writers wait (liveness lost, safety kept). If the storage cannot check tokens, the claim is withdrawn.
>
> **Repair and cost.** Add a per-document token field and a compare on each write. The storage API changes, and legacy writers without tokens must be rejected or migrated. A stale writer now gets a loud rejection instead of silently overwriting, and clients must handle it. A longer lease is rejected because a pause can outlast any lease.

> [!question] Question 3: Diagnose a defense  
> A teammate answers a reviewer with: "We replicate across three zones using Raft, so we're highly available." List what is missing from the five-line form. Then write a replacement claim and a replacement assumption.

> [!check]- Answer & Why  
> **Missing.**
>
> - **No testable claim.** "Highly available" names no operation and no fault.
> - **No mechanism.** "Raft" is a name, not a rule the reviewer can attack.
> - **No assumption.** The answer never states that zones fail independently or that a majority of zones stays connected.
> - **No concession.** Two zones down is the obvious one. A zone that is slow rather than dead (gray failure) could also keep a leader whose commits crawl.
> - **No cost.** Cross-zone commit latency is not mentioned.
>
> **Replacement claim.** "Writes and linearizable reads are served while at least two of three zones are up, mutually connected, and responsive. With two zones lost they stall, and acknowledged data remains on disk."
>
> **Replacement assumption.** "Zone failures are independent, and fsync is honored. A bad configuration pushed to all three zones at once is correlated and is conceded."

### Retention Anchors

**Core primitives.**

- **Claim:** operation, guarantee, fault budget.
- **Mechanism:** the rule you can delete in an experiment to watch the claim fail.
- **Assumption answer:** the condition the mechanism needs, stated so the reviewer can check it.
- **Concede-and-repair:** fault, trace, safety or liveness, then the fix with its price and a recomputed audit.

**Causal edges.**

- An unstated assumption lets the reviewer choose the fault that breaks it.
- The safety-versus-liveness type of a concession sets its severity.
- Every repair is a new design, so the audit must be recomputed. Skipping that is how a repair silently weakens another guarantee.
- The same product with a different configuration gives a different guarantee. A name never substitutes for a mechanism.

**Boundary conditions.**

- The form applies to guarantees stated as predicates over traces under a named fault budget, such as durability, staleness, atomicity, and single-writer. It does not apply to vague goals like "fast" or "robust".
- The mechanisms here assume crash, omission, and partition faults. If a reviewer says "a node lies" (Byzantine), the honest answer is a one-line concession that the design is outside that model.
- A defense without evidence is an argument. A fault-injection schedule with automated invariant checks, and rule-removal runs showing each mechanism is load-bearing, make it a demonstration.
- The numbers in this unit (2.5 ms, 8 ms, $p = 0.01$) are illustrative inputs. Replace them with measurements before quoting a cost.
- Do not over-concede. Concede exactly what the trace shows and no more.
