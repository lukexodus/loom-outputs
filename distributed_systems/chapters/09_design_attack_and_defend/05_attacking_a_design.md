## Attacking a Design

### Advance Organizer

**Goal.** You are given a design you have never seen. For each thing it promises, you either show exactly how to make that promise false, or explain why nothing on your fault list can.

**Refreshers**

- **ch07.it08, Break Your Own Raft:** you ran fault schedules against Raft, checked invariants automatically, and removed rules to watch the checks fail.
- **ch09.it03, Composing the Architecture:** a promise made by one component holds for the whole system only if it also survives the handoffs between components.
- **ch09.it04, Failures That Are Not Clean:** a **gray failure** is a part that half works, for example one that answers health checks while failing at its real job.

**When this applies.** Use it on a written design, before or after it is built, whenever someone says "this is safe."

#### The design under attack: SeatKeeper

SeatKeeper books numbered seats. It has a primary server **A** (the leader), a backup **B** (the follower), and a monitor **M** that decides who is primary.

| Rule | What the design says |
| --- | --- |
| R1 | A client sends `book(seat, user)` to the primary that M last told it about. |
| R2 | The primary handles one request at a time. If another user holds the seat, it replies TAKEN. If the same user holds it, it replies OK. Otherwise it records the booking and fsyncs (forces it to disk). |
| R3 | It sends a copy to the backup and waits up to 1 s for "I have it on disk." |
| R4 | On that acknowledgement, **or on timeout**, it replies OK. It never resends the copy. |
| R5 | M pings the primary every 1 s. After 5 s with no reply, it tells B "you are primary" and tells the clients it can reach. M never switches back. |
| R6 | A promoted B serves alone and ignores copies from A. A restarted server, including M, resumes the role and facts it had saved on disk. |

> [!question] Entry Prediction  
> The team says: "Every booking goes to the backup before we say OK, and 500 random test runs found no problem. A seat cannot be booked twice."
>
> Is that right? If not, name one fault and the rule it exploits.

> [!check]- Answer & Why  
> It is not right. R4 says the primary replies after an acknowledgement **or a timeout**. *Sending* a copy is not the same as the backup *having* it. A network partition (some links cut) can leave A serving one client while M promotes B for another, and both can sell seat 7.
>
> The 500 clean runs show only that those 500 schedules did not break it.

### Conceptual Why + Worked Example

#### Why attack at all?

In ch00.it08 you saw a lopsided fact. **One** counterexample trace shows that an invariant is false. A thousand clean runs do not show that it is true, because they are a thousand samples from a far larger set of possible orderings.

So you stop waiting for bad luck and arrange it. An **adversarial fault schedule** is an ordered list of faults and ordinary steps, chosen on purpose and timed to make one particular promise false. Think of yourself as an opponent who controls the network, the clocks and the freezes, but who must obey the design's rules.

In ch07.it08, random schedules searched for trouble. Here you aim.

A **guarantee-by-fault audit** organizes the aiming. You make a grid of every promise against every kind of fault, and give each cell one verdict:

| Verdict | What you must show |
| --- | --- |
| **BROKEN** | A schedule that someone else can replay step by step |
| **ARGUED** | A reason, built from the design's rules, why no schedule with this fault works |
| **OPEN** | Neither yet, often because the design does not say what happens |

No cell stays blank, and "I could not think of a trace" is **OPEN**, not ARGUED.

#### Step 1: Write each promise so it can be false

| Name | Promise | Kind |
| --- | --- | --- |
| S1 | No seat is ever confirmed (OK) to two different users. | Safety (nothing bad happens) |
| S2 | Once a user gets OK, whoever is primary from then on has that booking. | Safety |
| L1 | A client that can reach the current primary (the one M names) and keeps retrying eventually gets a reply. | Liveness (something good eventually happens) |

The kind matters. A safety violation is a **finite** trace: you can point to the step where it went wrong. A liveness violation is a **never-ending** one: you must show how the waiting can continue forever.

#### Step 2: Work backwards from the disaster

Guessing faults at random is slow. Start at the bad ending and ask "what had to be true just before this?" For S1:

1. Ana and Ben both hold OK for seat 7.
2. So two replies came from servers that each saw seat 7 as free.
3. A single server handles one request at a time (R2), so there were **two** servers acting as primary.
4. So M promoted B while A was still able to serve (R5).
5. So M stopped hearing a server that was not dead. A partition, a pause or a delay can each cause that.

The weak point is step 5: silence looks the same whether A is dead or only unreachable (indistinguishable executions).

#### Step 3: Write the schedule and replay it

The fault is a **pause**: A freezes for 8 s and then continues where it left off.

```mermaid
sequenceDiagram
    participant C1 as Ana
    participant A as A (primary)
    participant M as M (monitor)
    participant B as B (backup)
    participant C2 as Ben
    C1->>A: book(7, Ana)
    Note over A: FAULT: freezes for 8 s before reading it
    M->>A: ping
    Note over M: 5 s with no reply
    M->>B: you are primary
    C2->>B: book(7, Ben)
    B-->>C2: OK
    Note over A: wakes, still believes it is primary
    A->>B: copy of (7, Ana)
    Note over B: ignores it (R6)
    Note over A: 1 s timeout (R4)
    A-->>C1: OK
```

Why each step is legal:

- **The freeze** stops A from answering pings, so R5 fires exactly as written.
- **Ben's OK** is correct by B's records, which show seat 7 as free.
- **A wakes without knowing** any time passed that matters. No rule tells it to check whether it is still primary.
- **The ignored copy** does not stop A. R4 turns silence into OK.

Ana and Ben both hold seat 7, so S1 is **BROKEN** under pause. S2 is broken too: B is primary and does not have Ana's confirmed booking.

#### Step 4: Fill the whole grid

Each row adds **only that fault** to an otherwise healthy run.

| Fault | S1 | S2 | L1 |
| --- | --- | --- | --- |
| Crash and restart, never two servers down at once | BROKEN | BROKEN | ARGUED |
| Partition | BROKEN | BROKEN | ARGUED |
| Pause | BROKEN | BROKEN | ARGUED |
| Delay past a timeout | BROKEN | BROKEN | ARGUED |
| Duplicate or reorder, with no timeout firing | ARGUED | ARGUED | ARGUED |
| Wall-clock skew (clocks disagree on the time) | ARGUED | ARGUED | ARGUED |
| Gray: A's disk hangs, but A still answers pings | ARGUED | ARGUED | BROKEN |

**The crash trace** (S1 and S2) is easy to miss, because only one server is ever down:

1. B crashes.
2. Ana books seat 7. A times out and replies OK (R4).
3. B restarts. It never receives Ana's copy (R4: no resend).
4. A crashes. M promotes B.
5. Ben books seat 7 on B and gets OK.

**Partition and delay:** M stops receiving A's ping replies, because they are cut or more than 5 s late, and promotes B. Ana still uses A, and Ben uses B.

#### Step 5: Argue the other cells

An ARGUED cell needs a reason as concrete as a trace.

- **S1, duplicate/reorder.** No ping is late, so M never promotes, and only A answers bookings. Use induction over requests. At the start no seat has a user. A handles one request at a time and records a user only for a free seat, so each request preserves "at most one user per seat." A duplicate request from Ana just gets OK again.
- **S2, duplicate/reorder.** A stays primary throughout. It fsyncs before any OK, and no rule deletes a booking.
- **S1 and S2, skew.** R3 and R5 measure *how long* something took on one machine's monotonic clock (a stopwatch). No rule reads or compares the time of day, so changing wall clocks changes no step.
- **S1 and S2, gray.** Pings succeed, so A stays primary. A cannot confirm anything new without finishing an fsync, and earlier records stay on A.
- **L1, first six rows.** Crashed servers restart and resume their roles. Pauses and delays end. The primary waits at most 1 s for the backup per request. This relies on each server eventually staying up long enough to answer.

#### The gray cell

A's disk hangs forever. The part of A that answers pings still works, so M never promotes B. Every booking waits at R2's fsync:

`client retries → A accepts → fsync hangs → client times out → repeat forever`

L1 is **BROKEN**. The loop is the never-ending trace. The health check tests a different path from the real work.

Notice the overall pattern. "Reply on timeout" helps L1 keep answering during partitions, and it is also what lets S1 and S2 fail. You met that forced choice in the CAP discussion.

### Faded Example

**TabKeeper** adds money to canteen accounts.

1. A worker gets a **10 s lease** (a time-limited lock) on the account, with a fencing token (a number that grows with each grant). Take the lock service as correct and always available.
2. It reads the balance from a single storage server.
3. It checks that more than 2 s of lease remain, using its monotonic clock, counted from when it asked for the lease.
4. It sends `write(balance + amount, token)`.
5. Storage saves the value, notes the token in a log **without comparing it**, and replies OK. The worker then tells the customer OK and releases the lease.

Promises:

- **G1 (safety):** every top-up answered OK is included in the balance.
- **G2 (liveness):** a crashed worker does not leave an account locked forever.

The starting balance is 100. Worker W1 adds 10 and worker W2 adds 5, so the correct result is 115.

> [!question] Faded Step 1: pause  
> Working backwards: an OK'd top-up is missing, so one write replaced it with a value computed from an older balance.
>
> The schedule begins: W1 gets token 33, reads 100, and passes the check. **Finish it.** Say where the pause goes, how long it is, and what each worker does.

> [!check]- Answer & Why
>
> 1. W1 freezes for 15 s, **after** the check and **before** the write.
> 2. Its lease expires.
> 3. W2 gets token 34, reads 100, writes 105, and reports OK.
> 4. W1 wakes and writes 110. Storage accepts it, and W1 reports OK.
>
> The balance is 110, so W2's 5 is lost. **BROKEN.** The check was true when made and false when used. Storage has the token but no rule that uses it.

> [!question] Faded Step 2: no pause, no crash  
> Break G1 using **only** what the network does to messages. Every worker runs at normal speed and every lease is respected.

> [!check]- Answer & Why
>
> 1. W1 writes 110. Storage applies it and W1 reports OK. The network keeps a duplicate copy of the message and delays it.
> 2. W2 gets the lease, reads 110, writes 115, and reports OK.
> 3. The delayed copy of `write(110)` arrives. Storage applies it.
>
> The balance is 110, so **BROKEN**. A lease limits when a worker *should* act. It does not limit when an old message can *arrive*, and nothing here recognizes a repeated write.

> [!question] Faded Step 3: two verdicts  
> Give BROKEN, ARGUED or OPEN, with your reason:
>
> 1. G1, when the storage server loses power and restarts.
> 2. G2, when the worker holding the lease crashes.

> [!check]- Answer & Why
>
> 1. **OPEN.** The design says storage "saves" the value but not whether it fsyncs **before** replying OK. Ask that question. If the answer is no, you have a trace: reply OK, lose power, lose the value. Do not fill the gap with the answer you hope for.
> 2. **ARGUED.** The lock service expires the lease after 10 s on its own timer, and expiry needs no action from the crashed worker. We took the lock service as correct and available. This does **not** show that any particular waiting worker eventually wins the lease, which G2 never promised.

### Boundary Conditions & Failure Modes

#### "We found no failing trace, so it is correct"

This is the main misconception. Run this model of the TabKeeper pause, saved as `hunt.py`, with `python3 hunt.py`:

```python
import random

def lost_update(pause_at, pause_len):
    """Times are in milliseconds. W1 adds 10, W2 adds 5, start = 100."""
    def when(t):                      # steps due after the pause starts are delayed
        return t + pause_len if t >= pause_at else t
    if when(2000) >= 8000:            # W1's lease check fails, so it writes nothing
        return False
    w1_write = when(2001)             # W1 read 100 earlier, so it will write 110
    w2_time = 10_500                  # lease has expired; W2 reads, then writes +5
    balance = 100
    if w1_write < w2_time:
        balance = 110
        balance = balance + 5
    else:
        balance = balance + 5
        balance = 110
    return balance != 115

random.seed(1)
found = sum(lost_update(random.randrange(60_000), random.randrange(20_001))
            for _ in range(1000))
print("random runs with a violation:", found, "of 1000")
print("aimed schedule violates:", lost_update(pause_at=2001, pause_len=15_000))
```

Output:

```text
random runs with a violation: 0 of 1000
aimed schedule violates: True
```

The pause must begin in one particular millisecond out of 60,000 and also be long enough (chance about 0.575). One run therefore fails with probability about $0.0000096$. The chance that 1,000 independent runs **all** miss it is

$$
(1 - 0.0000096)^{1000} \approx 0.99
$$

The bug is real, and this test campaign misses it about 99 times in 100. These numbers describe this model only, not real systems.

#### Where the audit itself stops

| Limit | What it means |
| --- | --- |
| **Faults combine** | ARGUED under each fault alone says nothing about two together. Suppose a primary waits for an acknowledgement that does not name its record. A duplicated old acknowledgement can be counted for a new record. If the primary then crashes while that record is still in flight, an OK'd write is lost. |
| **Missing promises** | A promise you never wrote down, such as monotonic reads, gets no column and no attack. |
| **Missing faults** | Corrupted disks, operator mistakes and Byzantine (arbitrarily wrong or lying) servers are not covered unless you add rows. |
| **Arguments rest on facts** | "fsync really reaches disk" may be false on a given system. Write such facts beside each ARGUED cell. |
| **Design is not code** | A sound written design can be implemented wrongly. |

Even a fully ARGUED grid means "holds for these promises, these faults and these facts," not "correct."

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

#### Unassisted problem: ColorStore

One setting is copied on replicas R1, R2 and R3. Its initial value is `white`, with timestamp 0.

- **Write:** the client stamps the value with its own wall-clock time and sends it to all three. Each replica keeps whichever value has the larger timestamp, fsyncs, and acknowledges, even if it discarded the incoming one. The write succeeds after 2 acknowledgements.
- **Read:** the client asks all three, takes the first 2 replies, and returns the value with the larger timestamp. It writes nothing back.

> [!question] Exit 1  
> For each promise, give a replayable schedule **or** an argument.
>
> - **G1:** If write `x` succeeds, and write `y` starts afterwards and succeeds, later reads (with no other writes) return `y`.
> - **G2:** Once a read returns a new value, no later read returns an older one.
> - **G3:** If only one write is ever issued and it succeeds, every later read that completes returns it. Consider crash and restart, partition, delay, duplication, reordering and clock skew.

> [!check]- Answer & Why  
> **G1: BROKEN by clock skew.**
>
> 1. Client P's clock is 5 s fast. At true time 100 it writes `red`, stamped 105. It succeeds.
> 2. At true time 101, client Q, whose clock is correct, writes `blue`, stamped 101.
> 3. Every replica keeps `red` (105 > 101) and still acknowledges.
> 4. Q is told "success," and reads return `red`.
>
> An acknowledged write is silently lost, with no crash and no partition.
>
> **G2: BROKEN by delay.** All replicas hold `red`. A writer sends `blue` with a larger timestamp. It reaches R1, while the copies to R2 and R3 are delayed. Read 1 hears R1 and R2 and returns `blue`. Read 2 starts afterwards, hears R2 and R3, and returns `red`. The overlap rule W + R > N does not prevent this, because the write has not finished.
>
> **G3: ARGUED.** A successful write is on disk at 2 or more replicas. A completed read hears from 2. Any two groups of 2 out of 3 share a replica, so the read hears the write. The only competing value is `white` at timestamp 0, so the write's timestamp is larger (taking it that every client clock reads later than 0).
>
> - **Crash and restart:** the value was fsynced before the acknowledgement.
> - **Partition:** a read that cannot collect 2 replies does not complete, and G3 promises nothing about it.
> - **Duplicates and reordering:** another copy of the same write changes nothing.
> - **Skew:** it changes the stamp's value, but there is no second write to beat.

#### Transfer: a clinic's text reminders

A queue hands a reminder job to a worker. If the job is not acknowledged within 30 s, the queue hands it out again, as many times as needed, possibly to another worker. The queue and a shared table are durable. A worker:

1. Looks up the job ID in the table. If present, it acknowledges the job and stops.
2. Otherwise it asks the SMS provider to send and waits for "accepted."
3. It saves the job ID in the table.
4. It acknowledges the job.

The provider does not detect repeats. The promises are **S:** no reminder is sent twice, and **L:** every queued job is eventually accepted by the provider.

> [!question] Exit 2  
> A teammate says: "10,000 random worker crashes in testing produced no duplicate, so S is proven."
>
> 1. Reply to that sentence.
> 2. Audit S under a crash, and separately under a pause with no crash.
> 3. Audit L. What facts does your verdict rest on?

> [!check]- Answer & Why
>
> 1. The tests sampled schedules and did not cover them all. They may rarely or never have hit the gap between steps 2 and 3. A clean result is evidence, not proof.
> 2. **Crash: BROKEN.** The provider accepts the message, and the worker crashes before step 3. After 30 s another worker finds no ID and sends again.  
>    **Pause: BROKEN.** W1 passes step 1 and freezes for 40 s before sending. The queue hands the job to W2, which also finds no ID and sends. W1 wakes and sends. Request-ID records stop repeats only if the check and the effect cannot be split apart.
> 3. **L: ARGUED.** A job leaves the queue only when acknowledged. A worker acknowledges only after finding the ID (step 1) or saving it (step 4), and an ID is saved only after "accepted." So every removed job was accepted. Unremoved jobs keep being handed out. This rests on the queue and table staying durable, the provider eventually accepting, and some worker eventually staying healthy long enough to finish. Without those, the argument does not stand.

### Retention Anchors

**Decision triggers: attack here first**

| When the design says... | Try... |
| --- | --- |
| "On timeout, continue" | Cut or delay the reply |
| "If no heartbeat, promote" | Pause the old leader, then let it wake |
| "Check, then act" | Put a pause or a second actor in the gap |
| "Newest timestamp wins" | Make one clock fast |
| "Retry" or "redeliver" | Duplicate it, or crash between the effect and the record |
| "Health check passes" | Break the real work and leave the check working |

**Invariants of a good audit**

- Every cell is BROKEN, ARGUED or OPEN.
- BROKEN means another person can replay it. ARGUED means you can point to the rules that block every attempt.
- Safety fails with a finite trace. Liveness fails with a waiting pattern that can repeat forever.

**Error traps**

- Treating "I found no trace" as ARGUED.
- Silently adding a rule the design never stated.
- Attacking only with crashes, and forgetting pauses, late duplicates, skew and gray failure.
- Treating a clean grid as covering promises or faults that are not in it.
