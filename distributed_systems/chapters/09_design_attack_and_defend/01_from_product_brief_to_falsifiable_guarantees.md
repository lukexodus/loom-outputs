## From Product Brief to Falsifiable Guarantees

### Advance Organizer

**Goal.** You will turn a vague sentence such as "the system must be highly available and consistent" into a table of operations. Each row says what must never happen, what must eventually happen, and which failures those promises survive.

A promise is **falsifiable** when you can say what observation would prove it broken. "No seat ever has two confirmed owners" is falsifiable. "The system is robust" is not.

**Prerequisite refreshers**

| Unit | One-sentence refresher |
| --- | --- |
| ch01.it04, System Models | A system model is your written list of what the network, machines and clocks are allowed to do to you. |
| ch01.it05, Safety and Liveness | Safety says "nothing bad ever happens" and can be broken at a definite moment, while liveness says "something good eventually happens" and cannot be broken by any unfinished run. |
| ch04.it04, CAP and PACELC | During a partition you cannot have both linearizability (behaving like one up-to-date copy) and an answer from every non-crashed replica, and without a partition you still trade latency against consistency. |

**When to use this procedure.** Use it before choosing any protocol, whenever data is replicated or partitioned and someone hands you requirements in everyday language.

---

> [!question] Entry Prediction  
> A theatre's brief says: "Seat booking must be highly available and consistent." Seats are stored on three replicas. R3 gets cut off from R1 and R2. Ana books seat 12 through R1. Then Ben asks R3 to book seat 12.
>
> What can R3 reply that satisfies the brief: "confirmed", "seat taken", or something else?

```mermaid
sequenceDiagram
    participant Ana
    participant R1
    participant R2
    participant R3
    participant Ben
    Note over R3: R3 is cut off from R1 and R2
    Ana->>R1: book seat 12
    R1->>R2: store Ana's booking
    R2-->>R1: stored
    R1-->>Ana: confirmed
    Ben->>R3: book seat 12
    Note over R3,Ben: What should R3 reply?
```

> [!check]- Answer & Why  
> **No reply satisfies both words.** R3 cannot tell these two worlds apart:
>
| World | What happened on the other side | "confirmed" is | "seat taken" is |
| --- | --- | --- | --- |
| 1 | Ana booked seat 12 | wrong (two owners) | right |
| 2 | Nobody booked seat 12 | right | wrong (the seat is free) |
>
> R3 receives exactly the same messages in both worlds, so it must behave the same way in both. Any definite answer is wrong in one of them.
>
> If R3 waits or returns an error, the data stays correct, but Ben gets no real answer. That gives up availability in the CAP sense.
>
> The brief never said **which operation**, **what "consistent" forbids**, or **who must get an answer**. Those missing pieces are what you will now write.

---

### Conceptual Why + Worked Example

#### Three ideas

| Idea | Plain meaning | Why it is needed |
| --- | --- | --- |
| **Invariant-first requirements** | Write what must never happen before choosing any consistency level or protocol. | A mechanism can only be judged against a target. |
| **Per-operation guarantee** | Each operation gets its own safety and liveness statements. | Different operations suffer different harm when data is old. |
| **Fault budget** | State which failures, and how many at once, the promises must survive. | No design survives every failure, so "fault tolerant" cannot be tested. |

#### The procedure

```mermaid
flowchart TD
    A["1. List operations"] --> B["2. Write the bad trace to forbid"]
    B --> C["3. State the fault budget"]
    C --> D["4. Write safety and liveness per operation"]
    D --> E{"5. Is each row possible?"}
    E -- "No" --> F["Weaken safety or liveness (business choice)"]
    F --> D
    E -- "Yes" --> G{"6. Can you attack a row?"}
    G -- "Yes" --> H["Tighten or clarify the words"]
    H --> D
    G -- "No attack found" --> I["Guarantee table"]
```

**The brief:** "Customers browse the seat map, book a seat, and view their bookings. The system must be highly available and consistent."

#### Step 1: List the operations

| Operation | Changes data? | What a wrong answer costs |
| --- | --- | --- |
| `BookSeat(request_id, seat)` | Yes | Two people arrive for one chair |
| `MyBookings(customer)` | No | A customer thinks the purchase vanished |
| `SeatMap(show)` | No | A customer clicks a seat that is already gone |

*Why this comes first:* the costs differ widely. This is the first sign that one consistency level will not fit all three.

#### Step 2: Write the bad trace for each

- **BookSeat:** Ana is told "confirmed" for seat 12, and Ben is also told "confirmed" for seat 12. Or Ana is told "confirmed" and the booking later disappears.
- **MyBookings:** Ana is told "confirmed", opens her list, and the booking is missing.
- **SeatMap:** the map shows an owner for a booking that was never confirmed.

*Why traces before terms:* a theatre manager can agree or disagree with a story. "Do you want linearizability?" is not a question they can answer.

The first trace becomes an **invariant**, a condition that must hold in every state:

$$
\text{for every seat } s:\ (\text{number of confirmed, uncancelled bookings of } s) \le 1
$$

Because it is precise, a program can check it. Here the input is every booking that a customer was told is confirmed and has not asked to cancel, gathered from all replicas.

```python
def double_booked(bookings):
    owners = {}                              # seat -> booking id
    for booking_id, b in bookings.items():
        if b["seat"] in owners:              # second owner found
            return (owners[b["seat"]], booking_id)   # the evidence
        owners[b["seat"]] = booking_id
    return None                              # no violation seen
```

A returned pair is a counterexample. `None` only means that *this run* showed no violation. It does not prove that none can happen.

#### Step 3: State the fault budget (call it F1)

| Item | Inside the budget |
| --- | --- |
| Replicas | 3 copies, with at most 1 crashed **or** cut off at any moment |
| Crashes | A crashed replica may restart, and data it forced to disk survives |
| Messages | May be lost, delayed, duplicated or reordered |
| Timing | No delay limit is assumed for safety. Progress is promised only once delays stay bounded long enough (**partial synchrony**) |
| Clocks | Wall clocks may be wrong by any amount |
| Excluded | Lying replicas (**Byzantine** faults), destroyed disks, two replicas down together |

*Why 3 and 1:* tolerating $f = 1$ crashed replica with majority voting needs $2f + 1 = 3$ replicas. The two that remain still form a majority.

*Beyond the budget:* if two replicas are unreachable but their disks are intact, we still require that no seat is double-booked, but we promise no progress. If disks are destroyed, we promise nothing.

#### Step 4: Choose the weakest contract that forbids the bad trace

"Weakest" means the one that restricts the system least while still ruling out the harm.

| Contract | Plain meaning | Can a cut-off replica keep answering? |
| --- | --- | --- |
| Linearizable | Acts like one copy, and a finished write is seen by every later read | Not safely |
| Sequential | Everyone sees one common order, which may lag real time | Not for every read and write |
| Causal | Nobody sees an effect before its cause | Yes, for a client that stays with that replica |
| Read-your-writes | You see your own earlier writes | Only if it already has your writes |
| Monotonic reads | Your view never goes backwards | Only if it has what you already saw |
| Eventual | Replicas agree some time after writes stop | Yes |

Eventual consistency on its own is a **liveness** property. No unfinished run violates it, so it can never carry a "never" promise by itself.

#### The finished table (under F1)

| Operation | Safety (never) | Liveness (eventually) |
| --- | --- | --- |
| **BookSeat** | Linearizable per seat. At most one owner. A "confirmed" booking is never lost. One `request_id` creates at most one booking. | Once delays are bounded, a client that keeps retrying and can reach the 2-replica side gets "confirmed" or "taken". |
| **MyBookings** | Shows only confirmed bookings. Read-your-writes and monotonic reads per customer account, across devices. | A client that keeps retrying and can reach an up-to-date replica gets the list. |
| **SeatMap** | Shows only bookings that were really confirmed. It may be out of date. | Every non-crashed replica that receives the request answers. After healing, and once writes stop, all maps agree. |

*Why SeatMap may be stale:* the map is only a hint. `BookSeat` checks the seat again, so an old map causes a "taken" reply and never a double booking. Serving it from a nearby replica is also faster, which is the latency side of PACELC.

**Misconception refuted: "one consistency level should cover the whole system."**

| If everything were | Then |
| --- | --- |
| Linearizable | A cut-off replica could not even show the seat map. |
| Eventual | Two sides of a partition could both sell seat 12. |

#### Step 5: Check that each row is possible

Ask two questions about each row:

1. Can the answer be wrong because of a write this replica has not heard about?
2. Does the liveness statement require a cut-off replica to answer?

Two "yes" answers mean the row is **impossible**, as in the Entry Prediction.

| Row | Q1 | Q2 | Verdict |
| --- | --- | --- | --- |
| BookSeat | Yes | No | Possible |
| MyBookings | Yes | No | Possible |
| SeatMap | No, staleness is allowed | Yes | Possible |

**Misconception refuted: "highly available and consistent" is a usable requirement.** It does not say which row you are in, so it can demand two "yes" answers without anyone noticing.

#### Step 6: Attack your own words

| Attack trace | Weak wording it exposes | Fix already in the table |
| --- | --- | --- |
| Ana's booking commits, the reply is lost, she retries and gets a second seat. | "At most one owner per seat" still holds. | One `request_id` creates at most one booking. |
| Ana books on her phone, then her laptop shows nothing. | "Read-your-writes per connection" | Per customer account, across devices |

The first attack also shows that a timeout means **unknown**, not "failed".

---

### Faded Example

The brief grows: "Customers can cancel a booking. They can also post comments and replies on a show's page, and commenting should keep working during network trouble."

> [!question] Fill the gaps  
> **Part A: Cancel.** Consider this trace:
>
> 1. Ana books seat 12 and gets booking `b1`.
> 2. Ana cancels. The network keeps a delayed duplicate of this message.
> 3. Ben books seat 12 and gets booking `b2`.
> 4. The duplicate cancel arrives.
>
> - Never: ______
> - The cancel request must name: ______ (a seat or a booking?)
> - Safety contract: ______
> - Liveness: ______
>
> **Part B: Comments.**
>
> - Never: ______
> - Weakest contract: ______
> - Liveness: ______
>
> **Part C: Complete the checker.** `screen` is the list of comments a replica displays, in order.
>
> 
>
```python
def orphan_reply(screen):
    shown = {}
    for c in screen:
        if c["reply_to"] is not None and ______:
            return c["id"]
        ______
    return None
```

> [!check]- Answer & Why  
> **Part A**
>
> - **Never:** a cancel of `b1` removes `b2`, or any other booking.
> - **Name a booking.** "Cancel seat 12" would free Ben's seat when the duplicate arrives. "Cancel `b1`" is harmless the second time, so it is idempotent.
> - **Safety:** linearizable together with `BookSeat` on that seat, because both change who owns it. A successful cancel is never undone, and `MyBookings` never shows `b1` as active to Ana again.
> - **Liveness:** once delays are bounded, a retrying client that can reach the 2-replica side eventually gets "cancelled" or "no such booking".
>
> **Part B**
>
> - **Never:** a reply is displayed without the comment it answers.
> - **Contract:** causal. Linearizability would block posting on a cut-off replica for no real benefit. Plain eventual consistency would allow the orphan reply.
> - **Liveness:** every non-crashed replica accepts posts and serves reads to clients that stay with it, and after healing all comments reach all replicas. A client that switches replicas may have to wait for the new one to catch up.
>
> **Part C**
>
> 
>
```python
        if c["reply_to"] is not None and c["reply_to"] not in shown:
            return c["id"]
        shown[c["id"]] = True
```
>
> The check remembers what has already appeared. A reply whose parent has not appeared yet is the evidence of a violation.

---

### Boundary Conditions & Failure Modes

#### 1. The invariant spans several items

The theatre adds "at most 4 seats per customer". Ana holds 3. She books seats 20 and 21 at the same moment. Each request sees 3, each seat has one owner, and Ana ends with 5.

Per-seat guarantees do not protect a per-customer invariant. List every invariant separately, then mark **every operation that can break it**. If the items live on different partitions, you will need coordination across them, such as two-phase commit.

#### 2. "Eventually" has no deadline

"Ben eventually gets an answer" cannot be disproved by waiting an hour. "Ben gets an answer within 2 seconds" can, because it breaks at a definite moment. Adding a deadline turns a liveness wish into a **safety** property. Under unbounded delays you cannot promise it, so write the timing condition next to it.

#### 3. The brief mentions time

"Cancellation closes 1 hour before the show" depends on a clock, and F1 lets wall clocks be arbitrarily wrong. Either add a limit on clock error to the budget, or define closing as an event recorded in the replicated log ("sales closed").

#### 4. The business may accept the bad trace

A theatre might prefer to overbook and compensate the loser with a refund. The invariant then changes to "every double booking is eventually compensated". That is a legitimate choice, but it belongs to the business. State it openly and never introduce it silently through a weak protocol.

#### 5. What the table does not do

The table says **what** is promised, not **how**. A complete table does not show that any protocol meets it. It gives you the target to test with fault injection and invariant checks.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: Unassisted production  
> **Brief:** "A school canteen uses prepaid cards. Students pay at several tills, parents top up online and check balances, and anyone can view the menu. A balance must never go below zero. It should always be up and consistent."
>
> Produce:
>
> 1. A fault budget.
> 2. A table with safety and liveness for `Pay`, `TopUp`, `ViewBalance` and `ViewMenu`.
> 3. One sentence saying which part of "always up" you cannot promise, and why.
> 4. A Python function `violation(log)`, written from scratch. Each entry in `log` is an applied event with `type` (`"topup"` or `"pay"`), `card`, `amount` and `req_id`, in commit order. Return a description of the first violation, or `None`.

> [!check]- Answer & Why  
> **Budget:** 3 replicas with at most 1 crashed or cut off, disks survive restarts, messages may be lost, delayed, duplicated or reordered, progress only under bounded delays, no dependence on wall clocks, no lying replicas. Tills are clients of the replicas.
>
| Operation | Safety | Liveness |
| --- | --- | --- |
| Pay | Linearizable per card. Balance never below zero. One `req_id` charges at most once. An approved payment is never lost. | A retrying till that can reach the 2-replica side eventually gets "approved" or "declined", once delays are bounded. |
| TopUp | Applied at most once. An acknowledged top-up is never lost. Linearizable with `Pay`. | A retrying parent who can reach the 2-replica side eventually gets an acknowledgement, once delays are bounded. |
| ViewBalance | Only committed amounts. Read-your-writes and monotonic reads per account. | Answered by any reachable replica that is up to date enough. |
| ViewMenu | Only menus that were really published. May be stale. | Every non-crashed replica answers. Replicas converge after healing. |
>
> **Cannot promise:** a cut-off till or replica cannot approve payments, because it may not know the money was already spent elsewhere.
>
> **A defensible alternative for TopUp:** adding money cannot push a balance below zero, so a cut-off replica may accept top-ups and pass them on later. You must then say that `Pay` may briefly decline despite an acknowledged top-up, and drop "linearizable with `Pay`".
>
> 
>
```python
def violation(log):
    seen = {}
    balance = {}
    for e in log:
        if e["req_id"] in seen:
            return "applied twice: " + e["req_id"]
        seen[e["req_id"]] = True
        if e["type"] == "topup":
            change = e["amount"]
        else:
            change = -e["amount"]
        balance[e["card"]] = balance.get(e["card"], 0) + change
        if balance[e["card"]] < 0:
            return "below zero: " + e["card"]
    return None
```
>
> The check runs after **every** event. Checking only the final balance would miss a dip below zero that a later top-up hides.

> [!question] Problem 2: Transfer and critique  
> A colleague proposes this for electronic door locks. Each door keeps its own copy of the list of valid keys.
>
> - `Revoke(key)`: any server accepts it, and copies are eventually consistent.
> - `Open(door, key)`: every door answers, even when cut off.
> - Safety: "Once `Revoke` returns success, the key never opens any door."
>
> The fault budget allows any one server or door to be cut off.
>
> 1. Give a trace inside the budget that breaks the safety statement.
> 2. Write **two** different coherent versions of the guarantees.

> [!check]- Answer & Why  
> **Trace:** door D is cut off. A server accepts `Revoke(k)` and returns success. D still holds the old list. The holder of `k` presents it, and D opens. This is a finite violation.
>
> The design answers "yes" to both Step 5 questions: D can be wrong because of a write it has not heard about, and it must still answer "open or not".
>
> **Version 1, strict.** `Revoke` succeeds only once stored on a majority of servers. A door opens only after a linearizable check of the key. A cut-off door stays locked. You give up opening during a partition, including for legitimate key holders.
>
> **Version 2, time-bounded.** "A revoked key never opens a door more than 10 minutes after `Revoke` succeeded."
>
> - `Revoke` still needs a majority.
> - A door trusts its list for at most 10 minutes, counted on its **monotonic** clock from when it *sent* its last successful linearizable refresh request. This works like a lease.
> - The budget must now also assume that the door's timer rate is accurate enough (with a safety margin) and that the door does not pause between checking and unlocking.
> - A cut-off door keeps working until the lease runs out, then stays locked.
>
> Counting from the send time matters. A reply may be delayed, and counting from its arrival would stretch the old list past the 10-minute limit.
>
> Neither version is correct by itself. The building owner chooses between locking people out and tolerating a limited period of old access.

---

### Retention Anchors

**Order of work:** operations, bad traces, fault budget, safety and liveness, possibility check, attack.

| When you hear | Do this |
| --- | --- |
| "Consistent" | Ask for the trace that must never happen. |
| "Highly available" | Ask which operation, for which client, under which failures. |
| "Fault tolerant" | Write which faults, how many at once, and what happens beyond that. |
| "Never" | Make sure it is safety, and write a check that can catch a violation. |
| "Eventually" | State the conditions for progress. |
| "Within N seconds" | Treat it as safety and state the timing assumption. |

**Invariants of a good table**

- Every row has both safety and liveness. Safety alone is met by a system that refuses everything, and liveness alone by one that says "confirmed" to everyone.
- Every promise names or inherits a fault budget.
- A cut-off replica is never required to give an answer that depends on writes it may not have seen.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Choosing a protocol first | Write the invariant first. |
| One consistency level for everything | Decide per operation, according to the harm. |
| Treating a timeout as failure | It means unknown, so retry with the same request ID. |
| Protecting each item but not the invariant | Check invariants that span items and operations. |
| Using eventual consistency as a safety promise | It is liveness and forbids no finite trace. |
