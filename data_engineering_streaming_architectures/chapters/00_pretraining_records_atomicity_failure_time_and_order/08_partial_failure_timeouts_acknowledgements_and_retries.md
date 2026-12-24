## Partial Failure: Timeouts, Acknowledgements, and Retries

**Chapter 0 · Unit 8 of 59 (ch00.it08)**

### Advance Organizer

**Where this fits.** So far, your failures have happened on one machine: a crash in the middle of a write. Data pipelines also send work *between* programs, often on different machines. Then one part can fail or stall while the others keep running. That is a **partial failure**.

**The problem it solves.** A shop program asks a database on another machine to record a payment. No answer comes back. Should it send the request again? A wrong choice can lose a payment or charge someone twice.

**Words you need first:**

| Word | Plain meaning |
| --- | --- |
| Client | The program that asks (the shop program) |
| Server | The program that answers (the database) |
| Request / reply | The message asking for work, and the message coming back |
| Network | The equipment and links that carry those messages |
| Timeout | A limit the client sets on how long it will wait for a reply |

**Prerequisite refresher (ch00.it06).** Atomicity means a transaction's changes all take effect or none do, and the write-ahead log (WAL) lets crash recovery keep committed changes and discard uncommitted ones.

**Assumption for this unit:** PostgreSQL with default settings, and each SQL statement commits on its own unless stated otherwise.

---

> [!question] Entry Prediction  
> Your program sends "insert a $40 payment for order 7." It waits 5 seconds and hears nothing.
>
> 1. How many rows for that payment are in the database now: 0, 1, or can't tell?
> 2. If the program sends the same insert again, how many rows could there be afterwards?
>
> Write both answers down before reading on.

> [!check]- Answer & Why
>
> 1. **Can't tell.** Silence is consistent with the insert having happened and with it not having happened.
> 2. **1 or 2**, assuming the server is running when the retry arrives and nothing stops a second copy.
>
> If you said "0, because it failed," keep that in mind. This unit takes that idea apart.

---

### Intuition to Formalism

#### Step 1: The successful case

1. The client sends `INSERT INTO payments VALUES (7, 40);`
2. The server writes the change and commits it.
3. The server replies `INSERT 0 1`, meaning one row was inserted.
4. The client reads the reply and moves on.

The reply in step 3 is an **acknowledgement** (often shortened to **ack**): a message saying that a particular step happened. Under the assumption above, PostgreSQL sends it only after the commit record has been safely flushed to the WAL.

The client never looks inside the server. **The ack is how it learns what happened.** Now take the ack away.

#### Step 2: Four different stories, one observation

```mermaid
sequenceDiagram
    participant C as Client (shop)
    participant S as Server (database)
    Note over C,S: World A - request lost on the way
    C--xS: INSERT payment 40
    Note over C: 5 s of silence
    Note over C,S: World B - server machine loses power before commit
    C->>S: INSERT payment 40
    Note over S: Recovery later discards the uncommitted change
    Note over C: 5 s of silence
    Note over C,S: World C - server is slow
    C->>S: INSERT payment 40
    Note over C: 5 s of silence
    Note over S: Commits at second 8
    Note over C,S: World D - commit succeeds, reply lost
    C->>S: INSERT payment 40
    Note over S: Commits at second 1
    S--xC: INSERT 0 1
    Note over C: 5 s of silence
```

This is **timeout ambiguity**: when a timeout fires, the client knows only that *no reply has reached it yet*. It does not know what the server did, or what the server will do.

#### Step 3: Sort the stories by the server's state

Assume the server is back up by the time any retry reaches it.

| World | State at second 5 | Rows at second 5 | Rows later, no retry | Rows later, with retry |
| --- | --- | --- | --- | --- |
| A: request lost | **Never** will happen | 0 | 0 | 1 |
| B: power lost before commit | **Never** will happen | 0 | 0 | 1 |
| C: server slow | **Not yet**, but may still happen | 0 | 1 | **2** |
| D: reply lost | **Done** | 1 | 1 | **2** |

A delayed request still travelling through the network also belongs under **Not yet**.

World D produces a **retry-induced duplicate**: the same intended action takes effect twice because the client sent it again. World C can produce one too, even though the database showed **zero rows** when the client gave up.

#### Step 4: The invariant rule

> **After a timeout, the outcome is unknown. Check what a retry does if the first attempt is Never, Not yet, or Done. A retry is safe only if the final result is correct in all three.**

#### Worked Example: a retry that is safe

Change the design. Before the first attempt, the client makes up an ID for *this one payment*, `pay-7`, and the table makes that ID a primary key.

```sql
CREATE TABLE payments (payment_id text PRIMARY KEY, order_id int, amount int);
INSERT INTO payments VALUES ('pay-7', 7, 40);  -- a retry sends exactly this again
```

Now apply the rule.

| State | What the retry does | Why | Payments recorded |
| --- | --- | --- | --- |
| Never | Inserts the row | No row has the ID | 1 |
| Not yet | One of the two attempts wins and the other is rejected | A primary key allows one row per value. If one insert is uncommitted, PostgreSQL makes the other wait to see whether it commits. | 1 |
| Done | Is rejected | The committed row already has the ID | 1 |

A rejected attempt reports:

```
ERROR:  duplicate key value violates unique constraint "payments_pkey"
```

Here that error is useful news: **a row for `pay-7` is committed**. Read the row to confirm it holds the order and amount you meant.

Two conditions make this work:

- **The client chooses the ID before the first attempt and reuses it.** A fresh ID on each retry, or an ID the database numbers automatically on insert, would let both rows in.
- **The database enforces it.** In the "Not yet" state, the retry may itself have to wait and time out. The same rule still applies to the next retry.

#### Run it yourself

This pretend database is a list of dictionaries, so no server is needed. Save it as `timeout_worlds.py`.

```python
def insert(table, row, unique):
    # any(...) is True if some existing row has the same payment_id
    if unique and any(r["payment_id"] == row["payment_id"] for r in table):
        return                      # rejected: ID already present
    table.append(row)

def total_after_retry(state, unique):
    table = []
    row = {"payment_id": "pay-7", "amount": 40}
    if state == "done":
        insert(table, row, unique)  # first attempt already landed
    insert(table, row, unique)      # the retry
    if state == "not yet":
        insert(table, row, unique)  # first attempt lands late
    total = 0
    for r in table:
        total = total + r["amount"]
    return total

for state in ["never", "not yet", "done"]:
    print(state, total_after_retry(state, False), total_after_retry(state, True))
```

> [!question] Predict the output  
> Each line shows: state, total without a unique ID, total with one. Predict all three lines, then run `python3 timeout_worlds.py`.

> [!check]- Answer & Why
>
> 
>
```
never 40 40
not yet 80 40
done 80 40
```
>
> Without the check, any state where the first attempt also lands gives two rows. With it, the second arrival is ignored.
>
> **Limit of this toy:** its check and append run with nothing in between. A real database serves many requests with interleaved execution, so use a database constraint, not your own "look, then insert" code.

#### Faded Example: you finish it

An account has a balance of 100. The client sends this and times out:

```sql
UPDATE accounts SET balance = balance - 40 WHERE id = 1;
```

> [!question] Complete the table
>
| State of first attempt | Balance at timeout | Balance after one retry (all attempts finished) |
| --- | --- | --- |
| Never | 100 | ? |
| Not yet | ? | ? |
| Done | ? | ? |
>
> Is a blind retry safe?

> [!check]- Answer & Why
>
| State | At timeout | After retry |
| --- | --- | --- |
| Never | 100 | 60 |
| Not yet | 100 | 20 |
| Done | 60 | 20 |
>
> **Not safe.** The statement says "subtract 40 from whatever is there," so every execution subtracts again. Atomicity holds for each attempt separately. It does not join two attempts into one.

---

### First-Principles Mechanism & Misconceptions

#### Why no timeout can settle it

The client learns about the server only through messages that arrive. Set the timeout to any length $T$ and compare:

- a server that is dead and will never reply;
- a server that is alive and will reply just after $T$.

Up to time $T$, the client observes exactly the same thing in both: nothing. No logic on the client can separate two cases that look identical to it.

Changing $T$ changes which mistake you risk:

| Timeout | Healthy server that replies in 8 s | Dead server |
| --- | --- | --- |
| 2 s | You give up on a working server | You react after 2 s |
| 60 s | You get the answer | You wait 60 s before reacting |

**Boundary conditions.**

- **The argument applies** when there is no guaranteed maximum time for a reply, which is the safe assumption for ordinary networks and servers.
- **It would not apply** if a system truly guaranteed every live peer's reply within a fixed limit and that guarantee never broke. A **peer** is the program at the other end.
- **A definite reply resolves that attempt.** A success ack means it happened. A duplicate-key error means *this attempt* added nothing.
- **A dropped connection after sending is just as ambiguous as a timeout**, even though it looks like an error.

#### Misconception 1: "A timeout means the operation did not happen"

> [!question] Predict
>
> 
>
```python
try:
    pay(order_id=7, amount=40, timeout_seconds=5)
except TimeoutError:
    print("Payment failed. You were not charged.")
```
>
> Is the printed message true?

> [!check]- Answer & Why  
> **Refute:** not necessarily. In World D the charge is already committed. In World C it may commit a few seconds after this message appears.
>
> **Repair:** the timeout describes *your waiting*, not the server's work. An honest message is "We could not confirm your payment yet." The program should then find out, or retry in a way that is safe in all three states.

#### Misconception 2: "TCP already makes every operation take effect exactly once"

**TCP** (Transmission Control Protocol) is the set of network rules that many programs use to send data over a **connection**, an ongoing conversation between two machines. It delivers bytes in order, resends lost pieces and throws away duplicate pieces.

> [!question] Predict  
> Given that TCP throws away duplicates, can your program's retry still create two payment rows?

> [!check]- Answer & Why  
> **Refute:** yes.
>
> - TCP removes duplicate *pieces of one connection's byte stream*. Your retry is **new data**, possibly on a new connection. TCP cannot know that it means the same payment.
> - TCP has its own ack, but it says only that bytes reached the other machine's operating system. It does not say the database read them or committed anything.
> - If the connection breaks, TCP cannot tell you how far the request got in being processed.
>
> **Repair:** protection against repeating an *action* must come from something that can recognize the action, such as the database rejecting a second `pay-7`.

**An ack vouches only for the step it names:**

| Ack | What it tells you | What it does not tell you |
| --- | --- | --- |
| TCP ack | Bytes reached the receiving machine | The application processed them |
| An application's "request received" | The application got the request | The work is finished or saved |
| PostgreSQL's reply to a commit | The transaction is committed | Anything about other attempts still on the way |

---

### Contrasting Cases

Each row asks the same question: what if the client retries once?

| Operation (starting point) | Never | Not yet | Done | Blind retry safe? |
| --- | --- | --- | --- | --- |
| `INSERT`, no unique key | 1 row | 2 rows | 2 rows | **No** |
| `INSERT` with reused primary key | 1 row | 1 row | 1 row | **Yes**, handling the duplicate error |
| `SET balance = balance - 40` (100) | 60 | 20 | 20 | **No** |
| `SET balance = 60, version = 4 WHERE id = 1 AND version = 3` | 60 | 60 | 60 | **Yes**: compare-and-swap succeeds at most once here |
| `DELETE WHERE payment_id = 'pay-7'` | gone | gone | gone | **Yes**, if nothing re-creates that ID |
| `SET status = 'paid'` | paid | paid | paid | **Only if** no one else changes the status in between |

Two traps hide in the "yes" rows:

- In the compare-and-swap row, a retry that changes **0 rows** tells you the version is no longer 3. It does not tell you *who* changed it.
- In the status row, suppose another program sets `refunded` after your first attempt. Your late retry writes `paid` over it, which is a lost update.

**Non-example (not timeout ambiguity):** the server replies `ERROR: duplicate key...` after 0.1 seconds. You have a definite answer about that attempt. Something went "wrong," but nothing about its outcome is hidden.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any answer.

> [!question] 1. Mechanism recall  
> Your request timed out. Name the three possible states, give one cause of each, and explain why the client cannot choose among them.

> [!check]- Answer & Why
>
> - **Never:** the request was lost, or the server failed before commit.
> - **Not yet:** the server is slow or the request is delayed.
> - **Done:** it committed, and the reply was lost or is late.
>
> The client observes the same silence in each. Its only evidence about the server is what arrives.

> [!question] 2. Discrimination  
> For which of these is the outcome of the attempt **unknown**?
>
> a. Timeout after sending `COMMIT`  
> b. Server replies with a duplicate-key error  
> c. Connection refused while first connecting, before anything was sent  
> d. Connection drops just after the request was sent  
> e. TCP has acked the bytes, but no database reply has arrived

> [!check]- Answer & Why  
> **Unknown: a, d, e.**
>
> - **a:** the commit may or may not have completed.
> - **b is known:** this attempt added nothing.
> - **c is known:** the request never left, so this attempt did nothing.
> - **d:** the server may have received and executed it.
> - **e:** delivery to the machine is not a commit.

> [!question] 3. Novel transfer  
> A nightly job loads 3 sales rows into a table with no unique key, all in **one transaction**. It times out. A colleague proposes: "Count tonight's rows. If the count is 0, load again. That prevents duplicates."
>
> Find the flaw, give the possible final row counts, and repair the design.

> [!check]- Answer & Why  
> **Flaw:** a count of 0 covers both **Never** and **Not yet**. An uncommitted load is invisible to the count and may commit later.
>
> **Final counts if the colleague's rule is followed:**
>
> - Never: 3
> - Not yet: **6**
> - Done: count shows 3, no reload, 3
>
> Seeing 3 rows proves the load is done. Seeing 0 does not prove it will not happen.
>
> **Repair:** give each sale a `sale_id` chosen before the first attempt, make it the primary key, and reuse it on retry. Whichever load arrives second hits a duplicate, and atomicity rolls back its whole transaction.

> [!question] 4. Spiral link (ch00.it06)  
> A server machine loses power during a three-row transaction and then recovers. What does the WAL let you conclude about the rows? What can the client that timed out still not conclude without asking?

> [!check]- Answer & Why  
> Recovery leaves **all 3 rows or none**, depending on whether the commit record was safely logged. It never leaves a partly applied transaction.
>
> The client still does not know **which of the two** happened. Atomicity narrows the possible results; it does not report which one occurred.

> [!question] 5. Boundary  
> "Let's raise the timeout from 5 seconds to 10 minutes. Then a timeout will prove the server is dead." Respond.

> [!check]- Answer & Why  
> It proves no such thing. A server or network delayed for more than 10 minutes looks identical, up to that moment, to a dead one. The longer limit causes fewer premature give-ups but slower reaction to real failures. The retry must still be safe in all three states.

---

### Retention Anchors

**Primitives**

- **Acknowledgement:** a message confirming one particular step.
- **Timeout ambiguity:** silence does not reveal Never, Not yet, or Done.
- **Retry-induced duplicate:** one intended action takes effect twice because it was sent again.

**Causal links**

- No reply → outcome unknown → a retry may repeat the work.
- Longer timeout → fewer premature give-ups, slower failure detection, no certainty.
- Same client-chosen ID plus a unique constraint → a second arrival is rejected.

**Refuted**

- ~~A timeout means it did not happen.~~ It means you stopped waiting.
- ~~TCP makes operations happen exactly once.~~ TCP manages bytes within a connection, not the meaning of your actions.
- ~~"I checked and saw nothing, so retrying is safe."~~ The first attempt may still be on its way.
