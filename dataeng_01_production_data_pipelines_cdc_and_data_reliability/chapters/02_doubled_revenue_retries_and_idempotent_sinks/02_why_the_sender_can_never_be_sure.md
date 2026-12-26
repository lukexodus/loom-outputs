## Why the Sender Can Never Be Sure

### Advance Organizer

A data pipeline moves records from a **source** (where they are created) to a **sink** (where they are stored for analysis). In *Incident: The Retry That Inflated Revenue*, a load that seemed to fail was run again, and the same sales were counted twice.

This unit explains why the script could not tell whether running it again was safe. Four everyday words carry the whole idea:

| Word | Plain meaning |
| --- | --- |
| **Request** | A message asking another program to do something, such as "insert this sale" |
| **Acknowledgement** (**ack**) | The reply that says "done", often just `OK` |
| **Timeout** | The longest the sender is willing to wait for that reply |
| **Retry** | Sending the same request again |

Throughout this unit, a sale has been **applied** when the sink has inserted and committed it.

> [!question] Entry Prediction  
> Your script sends one ₱250 sale to the analytics database. It waits 5 seconds, hears nothing, and raises `TimeoutError`.
>
> Is the sale in the database: **yes**, **no**, or **something else**? Write down your answer and one reason.

> [!check]- Answer & Why  
> **Something else: you cannot tell from what the script saw.** The sale may be missing, may be committed already, or may be committed a moment from now. The error reports that *the sender stopped waiting*. It reports nothing about what the receiver did.

---

### Intuition to Formalism

#### Concrete: one sale, one silence

The warehouse's revenue total is ₱1,000. Sale 5001, worth ₱250, happens at the shop, so the correct new total is **₱1,250**.

```python
def load_sale(sale):
    try:
        warehouse_insert(sale, timeout_seconds=5)  # insert, COMMIT, wait for OK
        return "confirmed"
    except TimeoutError:
        return "unknown"   # note: not "failed"
```

`warehouse_insert` stands for whatever code sends the sale over the network, the connection between the two computers.

#### Representational: different worlds, same view

```mermaid
sequenceDiagram
    participant S as Sender script
    participant R as Warehouse
    S->>R: Insert sale 5001
    alt World A - request lost on the way
        Note over R: Never hears of the sale
    else World B - receiver fails before COMMIT
        Note over R: Transaction rolls back, nothing stored
    else World C - receiver is slow
        Note over R: Blocked on a row lock, will COMMIT later
    else World D - reply lost or late
        Note over R: COMMIT succeeds
        R--xS: OK does not arrive in time
    end
    Note over S: 5 seconds pass with no OK. All four worlds look the same
```

#### Worked example: what does each choice do?

The sender has two choices: **give up** (never resend) or **retry** (here, once). Assume the retry itself succeeds, and that the slow request in World C eventually commits.

| World | Copies at second 5 | Final total if you give up | Final total if you retry |
| --- | --- | --- | --- |
| A: request lost | 0 | ₱1,000 (sale lost) | ₱1,250 (correct) |
| B: failed before commit | 0 | ₱1,000 (sale lost) | ₱1,250 (correct) |
| C: still working | 0, for now | ₱1,250 (correct) | ₱1,500 (counted twice) |
| D: committed, no OK seen | 1 | ₱1,250 (correct) | ₱1,500 (counted twice) |

Read it step by step:

1. **World A.** Nothing reached the warehouse, so only a second send can get the sale there.
2. **World B.** Atomicity means the failed transaction left nothing behind. Again, only a second send helps.
3. **World C.** The first request is still alive. A retry creates a *second* request, and both can commit.
4. **World D.** The work is finished. A retry asks for it to be done again, and an append-only load obliges.

Worlds A and B need a retry. Worlds C and D need you to stop. The sender cannot tell which pair it is in.

#### Abstract: the rule

> **Request-acknowledgement ambiguity:** when a sender has sent a request and received no reply, the request may have been *never applied*, *not yet applied*, or *already applied*. The silence does not say which.

A sender facing that silence can adopt one of two policies:

| Policy | What the sender does | Times the sale is applied | Risk |
| --- | --- | --- | --- |
| **At-most-once delivery** | Sends once and never resends | 0 or 1 | Loss |
| **At-least-once delivery** | Resends until it receives an OK | 1 or more, once an OK arrives | Duplicates |

```python
def send_at_most_once(sale):
    try:
        warehouse_insert(sale, timeout_seconds=5)
    except TimeoutError:
        log_unknown(sale)        # keep a note, never resend

def send_at_least_once(sale):
    while True:
        try:
            warehouse_insert(sale, timeout_seconds=5)
            return               # only an OK ends the loop
        except TimeoutError:
            time.sleep(2)        # pause, then resend
```

The second promise has conditions. The failure must eventually clear, and the sender must keep trying. If the script can crash, it also needs a saved list of sales still waiting for an OK.

---

### First-Principles Mechanism & Misconceptions

#### Why the ambiguity exists

The sender learns about the receiver **only through messages that arrive**. When nothing arrives, it has no new information. A lost request, a slow receiver and a lost reply all produce the same observation.

A rule that looks only at that observation must therefore act the same way in every world. Since the worlds need opposite actions, no such rule is always right.

Adding a reply to the reply does not help. The receiver would then wonder whether *its* OK arrived and wait for a confirmation, whose sender would wonder the same thing. Whoever sends the last message never learns from that exchange whether it arrived. This is known as the **Two Generals problem**.

#### Misconception 1: "A timeout means it did not happen"

> [!question] Predict  
> A teammate says: "The log shows `TimeoutError`, so the insert failed. I'll just run it again." In which worlds is that sentence false?

> [!check]- Refute & Repair  
> **Refute:** it is false in World D, where the insert already committed, and misleading in World C, where it has not failed and may still commit.
>
> **Repair:** read a timeout as **"outcome unknown"**. A longer timeout gives a slow receiver more time, so you face the question less often. It cannot remove the question, because a lost reply never arrives however long you wait.

#### A tempting fix: "I'll check first, then retry"

> [!question] Predict  
> After the timeout, the script searches the warehouse for sale 5001, finds nothing, and resends. Can the sale still end up there twice?

> [!check]- Answer & Why  
> **Yes, in World C.** "Not there now" does not mean "never arriving". The first request can commit just after your search, and then the retry commits too. The search is also a request of its own, so it can time out as well.

#### Misconception 2: "A good enough network or messaging product delivers exactly once"

A **messaging product** is software that holds messages and passes them from one program to another.

> [!question] Predict  
> You replace your flaky connection with a highly reliable one that loses one reply in a million. Do you now have exactly-once delivery?

> [!check]- Refute & Repair  
> **Refute:** no. Lost replies are rarer, but each one poses the same two choices. A pipeline that sends millions of records should still expect to meet this case. Receivers can also crash or stall, which a better network does not prevent.
>
> The internet's standard transport, TCP, resends lost pieces and discards repeated pieces *within one connection*. Its acknowledgement means the other machine's networking software received the bytes, not that the database committed your sale. If the connection breaks, your script can be left not knowing.
>
> **Repair:** when a product advertises "exactly once", ask **"covering which steps?"** Such features typically resend, then recognise and discard repeats, within the parts the product controls. A separate database at the end of your pipeline is not covered just because the messaging product is.

#### Boundary conditions

- **An explicit rejection is different from silence.** A reply saying "insert rejected, rolled back" tells you it was not applied.
- **A broken connection can be as ambiguous as a timeout** if it breaks after the request has left.
- **Hidden retries count.** If a library (ready-made code your script uses) resends automatically, your "send once" code is not at-most-once.
- **An ack means only what the receiver did before sending it.** If it replies `OK` on *receiving* the sale and crashes before `COMMIT`, the sender believes a lost sale is safe.

---

### Contrasting Cases

| Case | Policy | Why |
| --- | --- | --- |
| A delivery truck reports its position every 5 seconds to a live map | At-most-once is reasonable | A fresher position arrives soon, so resending an old one adds little |
| Sales feed a revenue dashboard | At-least-once | A lost sale is wrong money. Duplicates must then be handled at the sink |
| New documents are sent to the search index an AI assistant retrieves from | At-least-once | A lost document stays unfindable until someone notices |
| **Non-example:** "try 4 times, then drop it" | **Neither** | It can apply the sale 0 times (every request lost) or up to 4 times (every reply lost) |

The non-example matters because it looks careful. Limiting retries is sensible, but **dropping** the record afterwards gives up the at-least-once promise. To keep it, save the unconfirmed record somewhere and continue trying later.

#### Faded example: the same choice hides in your bookmark

A polling script has a saved cursor (its bookmark) at ID 6. It reads sales 7, 8 and 9 and loads them in one transaction. Then something goes wrong and the script restarts, reading everything after the bookmark.

- **Version X** saves bookmark = 9, *then* sends the batch.
- **Version Y** sends the batch, waits for OK, *then* saves bookmark = 9.

The first row is done for you:

| Situation | Version X | Version Y |
| --- | --- | --- |
| Batch never reached the sink | Restarts after 9, so 7 to 9 are **lost** | ? |
| Batch committed, OK never seen | ? | ? |

> [!question] Complete the table  
> Fill in the three blanks, then name each version's policy.

> [!check]- Answer & Why
>
| Situation | Version X | Version Y |
| --- | --- | --- |
| Batch never reached the sink | Lost | Bookmark is still 6, so it resends: **one copy, correct** |
| Batch committed, OK never seen | Skips past them: **one copy, correct** | Resends: **7 to 9 appear twice** |
>
> **X is at-most-once** and **Y is at-least-once**. Moving the bookmark is a way of saying "I will never send these again", so *when* you move it decides which risk you take.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A sender gets no OK. List the possible states of the request, and say what "retry" and "give up" each risk.

> [!check]- Answer & Why  
> **Never applied** (request lost, or receiver failed before commit), **not yet applied** (still in progress), or **already applied** (reply lost or late). Retrying risks a duplicate if it was applied or will be. Giving up risks loss if it never will be. The sender cannot choose correctly from the silence alone.

> [!question] 2. Discrimination  
> Classify each sender:
>
> 1. Sends once. On timeout it writes a log line and moves on.
> 2. Saves each record to a waiting list on disk, and removes it only after an OK. Resends whatever remains.
> 3. Retries five times, then deletes the record.

> [!check]- Answer & Why
>
> 1. **At-most-once.** It never resends, and writing a log line delivers nothing.
> 2. **At-least-once**, provided the failure eventually clears. The waiting list survives a script restart.
> 3. **Neither.** The record can be applied zero times or several times.

> [!question] 3. Novel transfer  
> A pipeline asks a service to store document 88 for AI search. The request times out. The pipeline immediately asks "do you have document 88?", the service says no, and a teammate concludes: "Good, the first attempt failed. Resending cannot duplicate it." Judge this reasoning.

> [!check]- Answer & Why  
> **It is wrong.** The answer describes the moment of the check. The first request may still be waiting or processing, and may complete afterwards. "Not yet applied" and "never applied" look identical here. Resending may still be the right choice to avoid loss, but it carries a duplicate risk.

> [!question] 4. Spiral link: the revenue incident  
> The source holds sales 1 (₱100), 2 (₱250) and 3 (₱80). After a night of timeouts, the sink holds sales 1, 2 and 2. A teammate says: "Source has 3 rows, sink has 3 rows, so we're fine." What happened, and what should be checked?

> [!check]- Answer & Why  
> Sale 2 was **applied twice**, which a retry after a successful but unconfirmed insert can cause. Sale 3 was **lost**, which giving up on an unapplied insert can cause. The counts match because the two errors cancel, yet revenue is ₱600 instead of ₱430, too high by ₱170.
>
> Compare **which keys** are present (reconciliation finds 3 missing) and check **uniqueness** (2 appears twice). A row count alone checks neither.

---

### Retention Anchors

**Primitives**

- **Ambiguity:** no ack means never, not yet, or already applied.
- **At-most-once:** never resend. No duplicates from your resending, but loss is possible.
- **At-least-once:** resend until OK. No loss if the trying continues and succeeds, but duplicates are possible.

**Causal edges**

- Silence carries no information → the sender cannot identify which world it is in.
- Retry → protects against loss → exposes you to duplicates.
- Give up → protects against resend duplicates → exposes you to loss.
- Bookmark moved before the OK → at-most-once. Moved after the OK → at-least-once.

**Refuted**

- ~~"Timeout means it did not happen."~~ It means the outcome is unknown.
- ~~"A reliable enough network or product gives exactly-once delivery by itself."~~ Reliability makes ambiguity rarer, and any "exactly once" promise has a boundary you must check.
- ~~"Matching row counts prove the load is right."~~ A loss and a duplicate can cancel out.

**Next:** if you choose at-least-once to avoid losing sales, second arrivals will happen. The next unit asks how to make a second arrival do no harm.
