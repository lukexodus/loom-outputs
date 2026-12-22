## Retries Without Double Effects

### Advance Organizer

**Goal.** You will write a server function that applies a retried request **once, even if the server crashes partway through**. You will also be able to produce the step-by-step story that breaks a badly written one.

**What you already have (one line each):**

- **What a Crash Erases:** a crash wipes memory, while data that was successfully `fsync`'d (forced onto disk) survives.
- **Toy Unreliable Network:** messages can be lost, delayed, duplicated, or reordered.
- **Logs, Replay, and Atomicity:** you can rebuild state by re-reading an append-only log, and a change should take effect entirely or not at all.
- **Slow or Dead?:** a timeout tells you that no reply arrived, not why.

**Words used here:**

| Term | Plain meaning |
| --- | --- |
| **Handler** | The server function that runs when a request arrives |
| **Effect** | A change that outlasts the request, such as money moved or a seat booked |
| **Retry** | Sending the same request again, usually after a timeout |
| **Request ID** | A label that names one intended action, such as "this particular payment" |

**When to use this procedure:** any time a sender might send a request more than once and doing the action twice would be wrong.

---

> [!question] Entry Prediction  
> Ana has 100 in her wallet. She pays 30, **once**. Here is the code:
>
> 
>
```python
# client
def pay_with_retry():
    while True:
        reply = send("pay", 30)   # returns None after a timeout
        if reply is not None:
            return reply

# server handler
def pay(amount):
    balance["ana"] -= amount
    return "ok"
```
>
> The first request arrives, but the **reply** is lost. The second attempt goes through fully.
>
> 1. What is Ana's final balance?
> 2. Would the client have seen anything different if the first **request** had been lost instead?

> [!check]- Answer & Why
>
> 1. **40.** The server ran the handler twice. It had no way to know the second message was the same payment.
> 2. **No.** In both cases the client sends, waits, hears nothing, and times out. These are indistinguishable executions from the client's side, yet in one the money has moved and in the other it hasn't.

---

### Conceptual Why + Worked Example

#### Step 1: Silence forces a choice

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Run A, the request is lost
    C-xS: pay 30
    Note over S: balance stays 100
    Note over C: timeout
    Note over C,S: Run B, the reply is lost
    C->>S: pay 30
    Note over S: balance 100 becomes 70
    S--xC: ok
    Note over C: timeout
```

After the timeout, the client has two policies to choose from.

| Policy | Rule | Times the effect happens | Cost |
| --- | --- | --- | --- |
| **At-most-once** | Send once, never resend (and nothing else duplicates the message, or the server filters duplicates) | 0 or 1 | The payment may silently not happen |
| **At-least-once** | Resend until a reply arrives | 1 or more, once a reply is received | The payment may happen twice |

If an at-least-once client gives up or crashes before getting a reply, it cannot even claim "at least one".

**Misconception to drop: "A good enough network delivers exactly once."** Look at the diagram. Resending risks a second copy in Run B. Not resending leaves zero copies in Run A. The network gives the client nothing that tells the two apart.

"But TCP removes duplicates." TCP (the protocol behind most internet connections) does discard repeated pieces **within one connection**. If that connection breaks and your program opens a new one and sends the payment again, TCP treats it as new data.

What we *can* build is this:

> **at-least-once sending + a server that ignores repeats = one effect**

Products that advertise "exactly-once" are generally describing an exactly-once *effect* inside a boundary they control, not a network that never needs to resend.

#### Step 2: Some operations don't mind repeats

An operation is **idempotent** if doing it twice in a row leaves the same state as doing it once. Written compactly, where $f$ is the operation and $s$ is the state:

$$
f(f(s)) = f(s)
$$

`address = "12 Oak St"` is idempotent. `balance = balance - 30` is not.

> [!question] Quick Check  
> Which are idempotent? (a) add `"vip"` to a set, which holds no repeats; (b) append an order to a list; (c) delete a file, where "already gone" counts as fine.

> [!check]- Answer & Why  
> **(a) and (c)** are idempotent because the second run changes nothing. **(b)** is not, because the list grows each time. For (c), the *reply* might differ ("deleted" versus "not found"), but the *state* is the same.

Idempotence has a limit. Suppose you set the address to A, then set it to B, and then a delayed duplicate of "set A" arrives. The address goes back to A. The operation was idempotent, but a **late** repeat still did damage.

Rewriting the payment as `balance = 70` is also risky. Two clients that both read 100 can each write their own answer, giving a lost update.

#### Step 3: Remember which requests you have handled

**Durable request-ID deduplication** works like this:

1. The client creates one ID per intended action and **reuses it on every retry**.
2. The server keeps a table of `ID → reply` **on disk**.
3. A repeated ID gets the stored reply, with no new effect.

**Misconception to drop: "Keeping processed IDs in memory is enough."**

| Step | Event | Balance on disk | Seen IDs in memory |
| --- | --- | --- | --- |
| 1 | Handle `r1`: save balance, remember `r1` | 70 | {r1} |
| 2 | Reply is lost, then the server crashes | 70 | **erased** |
| 3 | Restart, client retries `r1` | 70 | {} |
| 4 | `r1` looks new, so apply it again | **40** | {r1} |

The effect survived the crash, but the memory of having done it did not.

#### Step 4: Two disk writes are still not enough

Now save the IDs to disk too, but as a **separate** write from the balance. A crash can land between the two.

**Order 1: effect first, then ID**

| Step | Event | Balance | Saved IDs |
| --- | --- | --- | --- |
| 1 | Write balance, `fsync` | 70 | {} |
| 2 | **Crash** | 70 | {} |
| 3 | Restart, retry `r1`: looks new, apply again | **40** | {} |
| 4 | Save `r1`, reply "ok" | 40 | {r1} |

Ana asked to pay 30 and paid 60.

**Order 2: ID first, then effect**

| Step | Event | Balance | Saved IDs |
| --- | --- | --- | --- |
| 1 | Save `r1`, `fsync` | 100 | {r1} |
| 2 | **Crash** | 100 | {r1} |
| 3 | Restart, retry `r1`: "already done", reply "ok" | **100** | {r1} |

Ana is told she paid, but no money moved.

Swapping the order only swaps the bug. The invariant we need is:

> **An ID is saved on disk if and only if its effect is saved on disk.**

So both must go in **one atomic write**.

#### Step 5: The complete handler

Save this as `retry_once.py` and run `python retry_once.py`. It creates and deletes a scratch file named `payments.log`, so run it in an empty folder.

```python
import json, os, random

LOG = "payments.log"

class Crash(Exception):
    pass

class Server:
    def __init__(self):
        self.balance = {"ana": 100}   # starting value for this toy
        self.done = {}                # request ID -> reply
        self._replay()                # memory is rebuilt from disk

    def _apply(self, rec):
        if rec["status"] == "ok":
            self.balance[rec["account"]] -= rec["amount"]
        self.done[rec["id"]] = rec["status"]   # effect and ID from ONE record

    def _replay(self):
        if not os.path.exists(LOG):
            return
        good_bytes = 0
        with open(LOG, "r+b") as f:
            for line in f:
                if not line.endswith(b"\n"):
                    break                 # half-written record, never confirmed
                self._apply(json.loads(line))
                good_bytes += len(line)
            f.truncate(good_bytes)        # remove the half line before appending
            os.fsync(f.fileno())          # make replayed records durable

    def pay(self, req_id, account, amount, crash_at=None):
        if req_id in self.done:                  # 1. seen it? same reply, no effect
            return self.done[req_id]
        status = "ok" if self.balance[account] >= amount else "refused"
        rec = {"id": req_id, "account": account,
               "amount": amount, "status": status}
        if crash_at == "before_log":
            raise Crash
        with open(LOG, "a") as f:                # 2. ONE record: ID + effect + reply
            f.write(json.dumps(rec) + "\n")
            f.flush()                            #    Python -> operating system
            os.fsync(f.fileno())                 #    operating system -> disk
        if crash_at == "after_log":
            raise Crash
        self._apply(rec)                         # 3. update memory
        return status                            # 4. only now reply

def fresh():
    if os.path.exists(LOG):
        os.remove(LOG)
    return Server()

# Experiment 1: crash, restart, retry, then a late duplicate
for point in ["before_log", "after_log"]:
    s = fresh()
    try:
        s.pay("r1", "ana", 30, crash_at=point)
    except Crash:
        s = Server()                        # restart
    first = s.pay("r1", "ana", 30)          # retry with the SAME ID
    late = s.pay("r1", "ana", 30)
    print(point, first, late, s.balance["ana"])

# Experiment 2: three purchases of 10 over a lossy network
rng = random.Random(7)
s = fresh()
for i in range(3):
    while True:
        if rng.random() < 0.4:
            continue                        # request lost: resend
        s.pay(f"buy-{i}", "ana", 10)
        if rng.random() < 0.4:
            continue                        # reply lost: resend
        break
print("lossy network:", s.balance["ana"])
```

Expected output:

```text
before_log ok ok 70
after_log ok ok 70
lossy network: 70
```

The last line is 70 for any seed. To see the bug, delete the two lines under comment `1.` and try several seeds.

**Why each choice matters:**

| Choice | Reason |
| --- | --- |
| Check `done` first | A repeat must not reach the effect, or even re-check the balance |
| One log record | A commit either includes both ID and effect, or neither |
| `fsync` before reply | Never confirm something a power cut could erase |
| Record refusals too | Otherwise a late duplicate could succeed after a top-up, although the client was told "refused" |
| Replay rebuilds `done` | The dedup table survives exactly as far as the effects do |

#### Step 6: Check every crash point

```mermaid
flowchart TD
    A[Request with ID arrives] --> B{ID in done?}
    B -->|yes| R[Return stored reply]
    B -->|no| C[Append one record and fsync]
    C --> D[Update memory]
    D --> R
    C -.->|crash and record absent| E[Retry applies it for the first time]
    C -.->|crash and record present| F[Replay restores effect and ID together]
    E --> A
    F --> A
```

| Crash point | Record after restart | What the retry does | Final balance |
| --- | --- | --- | --- |
| Before the write | Absent | Applies | 70 |
| Partway through the write | Half line, removed | Applies | 70 |
| Written, `fsync` not finished | Present or absent | Returns stored reply, or applies | 70 |
| After `fsync` | Present | Returns stored reply | 70 |

**Why this holds in general (induction):** an empty log satisfies the invariant. The only thing that adds to the saved state is one complete record, which carries both ID and effect. Half records are discarded. So the invariant holds after every step, including a crash.

---

### Faded Example

A booking server has 5 seats. This time the change spans several log lines and uses a **commit record**, as in the logs unit. Fill in blanks 1 to 6.

This is pseudocode: `log.append` adds a record, and `log.fsync` makes all appended records durable.

```python
def book(self, req_id, qty, log):
    if __(1)__:
        return __(2)__
    if self.seats >= qty:
        result, new_seats = "booked", self.seats - qty
    else:
        result, new_seats = "sold out", self.seats
    log.append(("BEGIN", req_id))
    log.append(("SEATS", req_id, new_seats))
    log.append(("DONE",  req_id, result))
    log.append(__(3)__)
    log.fsync()
    __(4)__            # several lines

def replay(records):
    seats, done, pending = 5, {}, {}
    for rec in records:
        kind, rid = rec[0], rec[1]
        if kind == "BEGIN":
            pending[rid] = {}
        elif kind == "SEATS":
            pending[rid]["seats"] = rec[2]
        elif kind == "DONE":
            pending[rid]["result"] = rec[2]
        elif kind == "COMMIT":
            seats = __(5)__
            done[rid] = __(6)__
    return seats, done
```

> [!question] Fill and Trace  
> Complete the blanks. Then: the server crashes after `DONE` reaches disk but before `COMMIT` does. What does replay return, and what happens when the client retries to book 1 seat?

> [!check]- Answer & Why
>
> 1. `req_id in self.done`
> 2. `self.done[req_id]`
> 3. `("COMMIT", req_id)`
> 4. `self.seats = new_seats`, then `self.done[req_id] = result`, then `return result`
> 5. `pending[rid]["seats"]`
> 6. `pending[rid]["result"]`
>
> **Trace:** replay sees no `COMMIT`, so it returns `(5, {})`. Neither the seat change nor the ID counts. The retry runs as a first attempt and leaves 4 seats.
>
> **Why:** the `COMMIT` record is the single point where both become real. A `DONE` line alone must not count, or you would recreate the "ID saved, effect missing" bug.

---

### Boundary Conditions & Failure Modes

#### Two copies handled at the same time

The handler above assumes **one request at a time**. With two threads (two lines of execution sharing memory):

| Step | Thread 1 | Thread 2 |
| --- | --- | --- |
| 1 | `r1` not in `done` |  |
| 2 |  | `r1` not in `done` |
| 3 | Logs and applies |  |
| 4 |  | Logs and applies, so **double effect** |

**Fix:** make check, log, and apply one uninterruptible unit. You can use a lock (only one thread may hold it at a time). In a database, you can make the request ID unique and insert it in the **same transaction** as the effect.

#### Effects outside your disk

You cannot put "send an email" or "ask another company to charge a card" inside your log write.

- Act, then record: a crash in between repeats the action.
- Record, then act: a crash in between skips it.

**Best option:** send the same ID to the receiver and have *it* deduplicate. If it can't, and it offers no way to ask "did this happen?", you must choose between possible repeats and possible misses.

#### Other ways it breaks

| Situation | What goes wrong | Rule |
| --- | --- | --- |
| Client makes a new ID per attempt | Every retry looks new | One ID per intention |
| Client crashes and forgets the ID | It may resubmit under a new ID | Save the ID durably **before** the first send |
| Server deletes old IDs | A very late copy is applied again | Keep IDs longer than any copy can still arrive. Our toy network sets no maximum delay, so deleting needs an extra rule that rejects old requests |
| Retry reaches a different replica | That replica may lack the ID | ID and effect must be copied together. Keeping replicas in agreement comes later |
| Same ID, different amount | The server returns a misleading old reply | Store the request details and reject a mismatch |
| Two *different* requests arrive out of order | Deduplication does not reorder them | Ordering is a separate problem |
| Disk is destroyed or data corrupted | The table and effects may be lost or wrong | One disk and this toy format do not protect against that |

The toy script also skips one detail: on Linux, making a **newly created** file survive a power cut requires an `fsync` of its folder as well.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before trying these.

> [!question] Problem: Loyalty Points  
> A colleague wrote this. At startup, `seen` is loaded from disk.
>
> 
>
```python
def add_points(rid, user, n):
    if rid in seen:
        return "ok"
    total = disk_read(user)
    disk_write_fsync(user, total + n)
    disk_append_fsync("seen", rid)
    seen.add(rid)
    return "ok"
```
>
> 1. Starting from 0 points with `n = 5`, give a trace that breaks it.
> 2. Write a correct handler **and** its startup replay. You have `log.append(record)`, `log.fsync()`, and `log.records()`, which returns complete records only and ensures they are durable. The reply is the user's new total, and a retry must get the **same** reply as the original. Assume one request at a time.
> 3. A reviewer says: "We use TCP, so you can delete the dedup code." Answer in two sentences.

> [!check]- Answer & Why  
> **1. Trace:** write 5 points and `fsync`; crash before appending `rid`; restart, so `seen` lacks `rid`; the client retries; write 10 points. One action, two effects.
>
> **2. Handler:**
>
> 
>
```python
class Points:
    def __init__(self, log):
        self.log, self.points, self.done = log, {}, {}
        for rec in log.records():
            self.apply(rec)

    def apply(self, rec):
        rid, user, n = rec
        self.points[user] = self.points.get(user, 0) + n
        self.done[rid] = self.points[user]      # the original reply

    def add_points(self, rid, user, n):
        if rid in self.done:
            return self.done[rid]
        rec = (rid, user, n)
        self.log.append(rec)
        self.log.fsync()
        self.apply(rec)
        return self.done[rid]
```
>
> **Why:** one record carries both the ID and the effect. Replaying records in the same order produces the same totals, so the original replies are rebuilt too. Returning the *current* total on a retry would fail the requirement.
>
> **3.** TCP discards duplicates only within a connection. If the connection or server fails after the handler runs but before the client gets the reply, a resend on a new connection is applied again without our check.

> [!question] Transfer: The Text-Message Worker  
> A worker takes a job from a queue, asks an outside company to send a text message, then **acknowledges** the job (tells the queue "done, delete it"). The queue hands out any unacknowledged job again.
>
> 1. If the worker crashes between sending and acknowledging, what happens? Which policy is this?
> 2. What if it acknowledges *before* sending?
> 3. Would a durable `sent` table in the worker guarantee one message?
> 4. The company now accepts a request ID and deduplicates. Design the steps, and state what you still cannot promise.

> [!check]- Answer & Why
>
> 1. The job is handed out again and the text may be sent twice. This is **at-least-once**, provided the queue keeps the job and workers keep trying.
> 2. A crash after acknowledging and before sending loses the text. This is **at-most-once** (assuming no other source of duplicates).
> 3. **No.** The send happens outside the worker's atomic write. Send-then-record can repeat, and record-then-send can skip.
> 4. Give the job a fixed ID when it is **created**. Send it to the company with that ID, retry until the company confirms, and only then acknowledge. A repeated job reuses the ID, so the company accepts it once.  
>    **Remaining limits:** the company must save the ID atomically with its own accepted work and remember it long enough. Its handoff to the phone network faces the same problem again, so "accepted once" does not prove "shown on the phone once".

---

### Retention Anchors

**Decision triggers**

- You see a **retry**: ask what happens if the first attempt actually succeeded.
- The operation adds, subtracts, appends, or sends: it needs deduplication.
- The operation sets a value: check whether a **late** copy can undo a newer one.

**Invariant**

> ID saved ⇔ effect saved. **One atomic write, then reply.**

**Attack your own design with these five questions**

1. What if the reply is lost?
2. What if the server crashes between any two lines?
3. What if two copies run at once?
4. What if a copy arrives very late, or at another replica?
5. Does any effect live outside the atomic write?

**Common traps**

| Trap | Correction |
| --- | --- |
| "The network will deliver exactly once" | Resend, then deduplicate |
| "A set in memory is enough" | A crash erases it while effects remain |
| "Both are on disk, so we're fine" | Separate writes leave a gap between them |
| "A new ID for each retry" | The ID names the intention, not the message |
