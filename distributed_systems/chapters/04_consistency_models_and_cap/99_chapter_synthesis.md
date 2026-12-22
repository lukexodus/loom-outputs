## Chapter 4 Synthesis: Consistency Models and CAP

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["History: invocations, responses, pending operations"]
    H --> RT["Real-time order: A's response comes before B's invocation"]
    H --> CL["Each client's own order"]
    H --> RF["Reads-from: which write each read saw"]

    RT --> LIN["Linearizable: one legal line that respects real time"]
    CL --> LIN
    LIN -->|"drop real time"| SEQ["Sequential: one legal line, client order kept"]
    CL --> CAU["Causal: a legal line per client, cause order kept"]
    RF --> CAU
    SEQ -->|"drop the single shared line"| CAU

    DEL["All writes delivered + same-result rule"] --> EV["Convergence: replicas end up agreeing"]

    LIN --> Q{"Peer's message has not arrived. What does the replica do?"}
    Q -->|"waits, link only slow"| LAT["Latency cost (PACELC: Else, L vs C)"]
    Q -->|"waits, message never comes"| NOA["No response: CAP availability lost"]
    Q -->|"answers alone"| STALE["May be stale: linearizability at risk"]
```

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when... | Use B when... | If you mix them up |
| --- | --- | --- | --- |
| Real-time order / cause order | Judging linearizability | Judging causal consistency | You treat "happened earlier" as "caused it" |
| Pending write / failed write | The client timed out and the outcome is unknown | There is positive evidence the write never took effect and never will | You reject a valid history, or retry and apply a write twice |
| Linearizable / sequential | A finished write must be visible to every later read | Only one agreed order and each client's own order matter | You pass a system that serves stale reads as "one copy" |
| Sequential / causal | Everyone must agree on the order of **all** writes | Unrelated writes may appear in different orders | Two clients disagree about which concurrent write "won" |
| Causal / eventual | Effects must never appear before their causes | Replicas must agree in the end | You assume one gives you the other. Plain versions of each do not |
| CAP availability / uptime | Proving what a design can do during a partition | Reporting how often requests succeeded | "99.99% up" gets mistaken for "CAP-available" |
| Partition trade-off / latency trade-off | Messages between replicas are lost | The link works but takes time | You think consistency is free when nothing is broken |

**Source check** (the scenarios and verdicts below are my own reasoning from these definitions, not quoted results):

- CAP's "consistency" means atomic, or linearizable, consistency. [comp.nus.edu.sg](https://www.comp.nus.edu.sg/%7Egilbert/pubs/BrewersConjecture-SigAct.pdf)
- CAP availability is strict: even a node cut off from all others must still produce a valid response. [ar5iv.arxiv.org](https://ar5iv.arxiv.org/html/1509.05393)
- PACELC comes from Abadi, who separates the failure-time trade-off from the latency trade-off that data replication creates during normal operation. [cs.umd.edu](https://cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)
- In causal memory, readers may disagree on the order of concurrent writes. Adding convergence gives a stronger model, often called causal+. [academia](https://www.academia.edu/144810681/Causal_memory_definitions_implementation_and_programming)[arxiv](https://arxiv.org/pdf/1512.00168)

### Interleaved Practice Set

> [!question] Practice 1: The write that never replied  
> Register `x` starts at 0.
>
> 
>
```plaintext
Client A: write(x,1)   invoked t=1, timed out, no response
Client B: read(x) → 1  invoked t=3, response t=4
Client C: read(x) → 0  invoked t=5, response t=6
```
>
> Is this history linearizable? Is it sequentially consistent?

> [!check]- Answer & Why  
> **Not linearizable.** The write is pending, so it may or may not have taken effect. B returned 1, so it did, at some point before t=4. C started after B finished, so C must come later in the line and cannot return 0.
>
> **Sequentially consistent.** This line is legal: C reads 0, A writes 1, B reads 1. Each client has only one operation, so no client's order is broken. Sequential consistency ignores that C started after B finished.
>
> **Trap:** "A timed out, so the write failed." B's read is evidence that it took effect.

> [!question] Practice 2: Two readers disagree  
> `x` starts at 0. A writes 1 and B writes 2, concurrently. C reads 1, then 2. D reads 2, then 1.
>
> (a) What is the strongest of linearizable, sequential and causal that this satisfies?  
> (b) What changes if B had **read 1** before writing 2?

> [!check]- Answer & Why  
> **(a) Causal.** C needs the write of 1 before the write of 2. D needs the reverse. No single line can do both, so it is not sequential, and therefore not linearizable. Causal allows it because the two writes are concurrent and each reader gets its own line.
>
> **(b) Not even causal.** B saw 1 and then wrote 2, so the write of 1 is a cause of the write of 2. Every client must order them that way, and D does not.
>
> **Note:** you cannot judge eventual consistency from this short history. It is a claim about what happens in the long run.

> [!question] Practice 3: The log-file accusation  
> A teammate says: "The system is not linearizable. Server 1 logged the write's response at 10:00:00.120. Server 2 logged the read's invocation at 10:00:00.180, and the read returned the old value." Each clock is within ε = 50 ms of true time. Has the teammate proved it?

> [!check]- Answer & Why  
> **No.** The logged gap is 60 ms, but two clocks can disagree by up to 2ε = 100 ms. The read may really have started before the write's response, which makes the two overlap. Overlapping operations can be ordered either way.
>
> There is a second weakness: server logs are not what clients sent and received. Measure the history at the client, ideally with one clock. If the response really does come before the invocation, and no other write explains the old value, then you have a counterexample.

> [!question] Practice 4: "We have a primary, so we're CP"  
> Site 1 holds the primary. It acknowledges writes immediately and copies them to Site 2 afterward. Site 2 serves reads from its own copy and forwards writes to Site 1.
>
> (a) During a partition, is this CP, AP or neither?  
> (b) With a healthy link, is it linearizable?  
> (c) A client writes through Site 2, then reads there and misses its own write. What fix would give sequential consistency?

> [!check]- Answer & Why  
> **(a) Neither.** Writes sent to Site 2 cannot reach the primary, so they get no real response: not CAP-available. Site 2 still answers reads, possibly with old data: not linearizable.
>
> **(b) No.** A write can be acknowledged before Site 2 has it, so a later read there can be stale. The design has chosen low latency over linearizability, with no partition involved.
>
> **(c)** Keep each client on one replica, and make that replica apply the primary's log in order. It must hold a read until it has applied everything that client has already written or seen. This is the "shared log plus sticky, caught-up reads" recipe. It does not make the system linearizable, because *other* clients may still read older values.

### Novel Transfer Challenge

> [!question] The trail board in two mountain huts  
> Two ranger huts each keep a copy of a trail status board, linked by an unreliable radio. You are given these requirements:
>
> 1. A hiker asking either hut for the status always gets an answer.
> 2. No hut shows a "reopened" notice without having seen the closure it answers.
> 3. When the radio works again, both boards end up the same.
> 4. After a closure is **confirmed** to the ranger, neither hut reports the trail open until someone reopens it.
>
> Design the behaviour of `read`, `close` and `reopen`. Then say whether your system is CP or AP.

> [!check]- Answer & Why  
> **One workable design:**
>
| Operation | Behaviour | Serves requirement |
| --- | --- | --- |
| `read` | Answer from the local board | 1 |
| `reopen` | Apply locally, send later, deliver only after its causes | 2 |
| `close` | Apply locally, then confirm only after the other hut has applied it and replied | 4 |
| Concurrent `close` and `reopen` | "Closed" wins at both huts | 3 (with delivery of all updates) |
>
> **During an outage**, hikers still get answers and rangers can still reopen. A `close` stays **pending**. The ranger must be told it is unconfirmed, not that it failed, because the other hut may have applied it and only the reply was lost.
>
> **With a healthy radio**, only `close` pays a round trip. That is the latency side of PACELC, applied to one operation.
>
> **CP or AP? Neither.** `close` can go unanswered during a partition, so the system is not CAP-available. A hut can still read "closed" after the other hut has completed a `reopen`, so it is not linearizable.
>
> **Why this works:** requirement 4 asks for less than linearizability. It protects one direction only (never wrongly "open" after confirmation), so reads can stay local. The useful question is what each operation does when the peer's message is late or never comes, not which two-letter label the system gets.
