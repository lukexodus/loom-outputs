## Crime Scene 4: Saved but Never Announced

### Advance Organizer

**Where this fits.** Earlier crime scenes showed value going wrong when requests collide, when pennies are rounded, and when a webhook arrives twice. This one needs no second request and no arithmetic. A single order, handled once, can go wrong because the server has to tell **two separate systems** about it.

**The running case.** A buyer pays for marketplace order 1042, stored as `5000` minor units of `USD` ($50.00). The payment provider sends your server a webhook saying the payment succeeded. Your server must then:

1. **Record it:** mark the order `paid` in your database.
2. **Announce it:** tell the fulfilment service, so the seller ships.

Assume every webhook and caller here is genuine and permitted. The subject is what gets recorded, not who is allowed to ask.

**Three terms first.**

| Term | Plain meaning | Here |
| --- | --- | --- |
| **Message queue** | A separate program that stores messages until another program collects them. *Publishing* means handing it a message. It replies with a *confirmation* once it has the message safely. | Holds `OrderPaid` until fulfilment picks it up |
| **Dual write** | One business change that needs writes to two systems that cannot share a transaction | Database **and** queue |
| **Partial failure** | Some parts of an operation succeed while others fail or go silent, and the rest keeps running | Database saved, queue never told |

A program that collects messages from the queue is called a **worker**. In this unit, assume the queue never loses a message it has confirmed. The trouble arises even with that generous assumption.

---

> [!question] Entry Prediction  
> Your handler commits `status = 'paid'`, and on the very next line publishes `OrderPaid`. The update only matches orders that are still `pending`, and you publish only if it changed a row.
>
> The process is killed **between** the commit and the publish. The provider never got a success reply, so it sends the webhook again. What happens to the shipment?
>
> (a) The second delivery publishes it.  
> (b) It is never published.  
> (c) It is published twice.
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **(b).** The first run already committed `paid`. On redelivery the update finds no `pending` row, changes 0 rows, and skips the publish. The server replies with success, so the provider stops retrying. The buyer paid, your database agrees, and nobody ever tells the seller to ship.
>
> The guard that protects you against a repeated webhook does its job, and in doing so it makes the missing message permanent.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the code that looks right

```python
def on_payment_webhook(order_id):
    db.execute("BEGIN")
    cur = db.execute(
        "UPDATE orders SET status = 'paid' "
        "WHERE id = ? AND status = 'pending'",
        (order_id,))
    changed = cur.rowcount
    db.execute("COMMIT")

    if changed == 1:
        queue.publish("OrderPaid", order_id)   # waits for confirmation

    return 200   # "success" reply to the provider
```

It reads like a sensible to-do list: save, then announce. To audit it, stop reading it as a list and read it as a series of **places where the process can die**: a power cut, running out of memory, or a routine deployment that restarts the server.

#### Representational: mark every crash point

```mermaid
sequenceDiagram
    participant P as Payment provider
    participant S as Your server
    participant D as Database
    participant Q as Message queue
    P->>S: webhook for order 1042
    S->>D: BEGIN and UPDATE to paid
    Note over S,D: K1 crash before COMMIT
    S->>D: COMMIT
    D-->>S: committed
    Note over S,Q: K2 crash before publish
    S->>Q: publish OrderPaid
    Note over S,Q: K3 crash or timeout while waiting
    Q-->>S: confirmed
    Note over P,S: K4 crash before reply
    S-->>P: 200 success
```

#### Worked example: commit, then publish

At each crash point, ask the same three questions: **What does the database hold? What does the queue hold? Does a retry repair it?**

**K1, before COMMIT.** The database never committed, so atomicity discards the update. The order is `pending` and the queue is empty. The two systems **agree**. Both lag behind reality, since the provider has the money, but no success reply was sent, so redelivery runs the whole handler again. *Repaired by retry.*

**K2, after COMMIT, before publish.** Durability keeps `paid`. The publish instruction existed only in the memory of the dead process. **The queue is missing a fact.** Redelivery changes 0 rows and skips the publish. *Not repaired.*

**K3, while waiting for confirmation.** The database holds `paid`. The queue may or may not hold the message, because three different histories look identical from your side:

- The message never arrived.
- The queue stored it, but the confirmation was lost.
- The message is still on its way.

This is partial failure in its hardest form: **silence is not the same as "no"**. The queue *may* be missing a fact, and your code cannot tell. A redelivered webhook skips the publish again.

**K4, after confirmation, before the reply.** Both systems hold the fact. Redelivery changes 0 rows and publishes nothing. *Consistent.*

A crash **during** COMMIT (the request is sent but no answer returns) is also uncertain. The database has either all of the change or none of it, so you land in the K1 case or the K2 case.

#### Faded example: now you walk publish-then-commit

A colleague says, "Just announce it before committing."

```python
db.execute("BEGIN")
cur = db.execute("UPDATE ...same guarded update...", (order_id,))
if cur.rowcount == 1:
    queue.publish("OrderPaid", order_id)     # moved up
db.execute("COMMIT")
return 200
```

**P1, after UPDATE, before publish (done for you).** The update rolls back and nothing was published. The systems agree, and redelivery reruns everything.

> [!question] Faded step P2: crash after the queue confirms, before COMMIT  
> What does each system hold? Which one is wrong? What happens on redelivery?

> [!check]- Answer & Why  
> The database rolls back to `pending`. The queue holds `OrderPaid`. **The queue holds a false fact:** it announces a change your database never made. A worker may already have acted on it, and ROLLBACK cannot reach into another system to take the message back.
>
> On redelivery the order is still `pending`, so the handler updates it and publishes **again**. If that attempt commits, the database catches up, but fulfilment has received two messages.

> [!question] Faded step P3: the publish call times out  
> Your code treats the timeout as a failure and runs ROLLBACK. Is that safe?

> [!check]- Answer & Why  
> No. The queue may have stored the message and only the confirmation was lost. Rolling back then leaves a false announcement. Committing instead is no safer: if the message never arrived, the queue is missing a fact. A timeout gives you no basis for either choice.

> [!question] Faded step P4: no crash, but COMMIT itself returns an error  
> Examples include a lost database connection, or the database aborting a transaction because it conflicts with another under a strict isolation level. What is left behind?

> [!check]- Answer & Why  
> If the database did abort, the queue holds a false fact, with every line of your code having run in order. Publishing first bets that COMMIT will succeed, and COMMIT is allowed to fail. With a lost connection you may not even know which way it went.

#### Abstract: the rule

Let $D$ mean "the database records the change" and $Q$ mean "the queue has the announcement". You want them **true together or false together**:

$$
D \iff Q
$$

|  | Queue has it | Queue lacks it |
| --- | --- | --- |
| **Database has it** | Consistent | **Missing announcement** (K2, K3) |
| **Database lacks it** | **False announcement** (P2, P3, P4) | Consistent |

> **Rule:** When two systems share no transaction, two ordered writes always leave a gap in which one has happened and the other has not. Reordering the writes changes **which side is wrong**. It does not remove the gap.

A brief disagreement during a healthy run is normal. The crime is a disagreement that **never heals**, or one that **someone acts on** before it does.

---

### First-Principles Mechanism & Misconceptions

#### Why the transaction cannot help

A transaction is the database's promise about **its own data**. COMMIT makes the database's changes permanent together, and ROLLBACK discards them together. The queue is a different program with its own storage. Writing `queue.publish` between `BEGIN` and `COMMIT` places it there in your source file, **not inside the transaction**.

You might ask for one transaction spanning everything. A protocol called *two-phase commit* does this by having a coordinator collect a promise from every participant before telling them all to commit. Every participant must support it, and external payment APIs generally do not offer it. Do not count on it for this kind of workflow.

#### Misconception 1: "Publishing immediately after COMMIT is as good as atomic"

> [!question] Predict  
> The gap between the two lines is about a millisecond. Suppose 1 order in 100,000 dies in it, and you handle 2,000 orders a day. How often does a paid order go unannounced?

> [!check]- Answer & Why  
> $100{,}000 / 2{,}000 = 50$ days, so **about 7 orders a year**. These rates are invented for illustration, but the arithmetic carries the point.

**Refute.** Atomic means there is **no** reachable state with only half done, not that such a state is rare. A short gap lowers how often it happens and changes nothing about what happens. Deployments, overloaded machines and slow networks also widen the gap just when traffic is busiest.

**Repair.** Say: "Commit-then-publish can **lose announcements**."

#### Misconception 2: "Publishing before COMMIT solves the problem"

> [!question] Predict  
> Nothing crashes and nothing errors. Can publish-then-commit still misbehave?

> [!check]- Answer & Why  
> **Yes.** A fast worker can receive the message and read the order **before** your COMMIT. Under READ COMMITTED it cannot see your uncommitted update, so it reads `pending` for an order it was just told is paid. It might discard the message as invalid, and then nothing ships.

```mermaid
sequenceDiagram
    participant S as Your server
    participant Q as Message queue
    participant W as Fulfilment worker
    participant D as Database
    S->>D: BEGIN and UPDATE to paid
    S->>Q: publish OrderPaid
    Q->>W: deliver OrderPaid
    W->>D: read order 1042
    D-->>W: status is pending
    S->>D: COMMIT, too late for this read
```

**Refute.** Moving the publish up trades a missing fact for a false or premature one.

**Repair.** Say: "Publish-then-commit can **announce things that are not true**, or not true yet."

#### Boundary conditions: patches that do not close the gap

| Patch | What it helps | Why the gap remains |
| --- | --- | --- |
| `try/except` around publish | An error your program survives to see | A killed process runs no `except` block |
| Retry loop around publish | A short queue outage | The loop and its counter vanish with the process |
| Returning an error so the provider retries | Reruns the handler | The guard sees `paid` and skips the publish |
| Publishing on every delivery, even with 0 rows changed | Can recover a missed message | Produces duplicates, and depends on someone else retrying after the right failure |

One more trap: some queue libraries return from `publish` after only placing the message in a local memory buffer. Then "the line ran" does not mean "the queue has it". Check what your library's return actually confirms.

A later chapter builds a design that closes this gap. For now, the skill is to **find it**.

---

### Contrasting Cases

| Case | Two separate systems? | Dual write? | What can go wrong |
| --- | --- | --- | --- |
| **A.** Webhook marks order paid, then publishes `OrderPaid` | Database, queue | **Yes** | Paid, never shipped |
| **B.** Buyer clicks "buy with store credit". Code publishes `GrantItem`, then commits the credit deduction | Queue, database | **Yes** | Item granted, credit never deducted |
| **C.** Code commits a refund record, then calls an email service directly | Database, email service | **Yes**, with no queue involved | Refund recorded, buyer never told |
| **Non-example.** One transaction marks the order paid **and** reduces stock in the same database | No | **No**: two writes, one COMMIT | A crash leaves both or neither |

Two lessons follow from the contrast:

- The number of **writes** is not the test. The number of **independent commit points** is (places where something becomes permanent on its own).
- Case B is worse than the webhook version of publish-then-commit. No provider will resend a buyer's click, so nothing brings the database back into line. The free item stays free.

---

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Draw or list the steps of commit-then-publish. Mark the crash point that leaves the queue missing a fact. Explain why the atomicity you learned for transactions does not prevent it.

> [!check]- Answer & Why  
> BEGIN, update, COMMIT, **crash here**, publish, reply. Atomicity covers only the changes inside the database transaction. The publish is a separate action on a separate system, so "database saved, queue not told" is a perfectly reachable state.

> [!question] 2. Discrimination  
> Which are dual writes?  
> (i) Insert a payment row and update the order row, then COMMIT.  
> (ii) Commit a new subscription, then publish `Welcome`.  
> (iii) Charge a card through the provider's API, then insert the charge into your database.

> [!check]- Answer & Why  
> **(ii) and (iii).** (i) has two writes but one commit point. In (iii) the provider is the first system: the charge becomes real on its side before your database knows anything.

> [!question] 3. Novel transfer  
> A ticketing app cancels a ticket by (1) committing the seat as `released` in its database, then (2) calling the provider's refund API. For **both** this order and the reverse, say who is left holding a false or missing fact after a crash between the steps. Then say what a timeout on the refund call tells you.

> [!check]- Answer & Why  
> **Commit, then refund:** the provider is missing the refund. The buyer has lost the seat and not received the money.
>
> **Refund, then commit:** your database is missing the cancellation, so it still shows a valid ticket. The buyer has the money back and can still use the seat.
>
> **Timeout:** nothing definite. The refund may or may not have happened. Retrying blindly risks refunding twice, and giving up risks never refunding.

> [!question] 4. Code audit  
> A reviewer approves this. What is wrong?
>
> 
>
```python
db.execute("COMMIT")
for attempt in range(5):
    try:
        queue.publish("PayoutRequested", payout_id)
        break
    except TimeoutError:
        pass
```

> [!check]- Answer & Why  
> Three problems:
>
> 1. A process death after COMMIT, before a successful publish, loses the message, because the loop lives only in memory.
> 2. If all five attempts time out, the code carries on silently as though it had succeeded.
> 3. A timeout may hide a successful publish, so retrying can send the payout request more than once. If the consumer pays on every message, the seller is paid repeatedly.

> [!question] 5. Spiral link  
> In the previous crime scene, a crash left an **orphaned charge**. How is it the same crime as this one? And what would ROLLBACK undo in it?

> [!check]- Answer & Why  
> An orphaned charge is a dual write: the provider records the charge, and your database fails to. The structure is the same (two systems, no shared transaction, a crash in the gap), with the provider in the role of the first write. ROLLBACK undoes only your uncommitted database changes. It cannot undo the charge.

---

### Retention Anchors

**Primitives**

- **Message queue:** a separate system that holds messages for workers.
- **Dual write:** one change, two independent commit points.
- **Partial failure:** one part succeeded while another failed, or you cannot tell.

**Causal edges**

- Commit, then publish, then crash in between → **missing** announcement.
- Publish, then commit fails or process dies → **false** announcement.
- Publish, then a worker reads before COMMIT → **premature** announcement.
- Timeout → outcome **unknown**, neither success nor failure.
- Guarded update plus redelivery → the lost message stays lost.

**Refuted**

- ✗ "The next line is basically atomic." Rare is not impossible.
- ✗ "Publish first and it's fixed." That only changes which system is wrong.
- ✗ "It's between BEGIN and COMMIT, so it's in the transaction." Only the database's own changes are.

**One-line audit habit:** wherever code makes two things permanent separately, put your finger between them and ask, "If the process dies here, who is now wrong, and who will ever fix it?"
