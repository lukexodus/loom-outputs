## Leases, Pauses, and Fencing Tokens

### Advance Organizer

**Goal.** By the end of this unit you can do two things unaided:

1. Build a trace in which a frozen client damages data even though it "held the lock".
2. Write the check, on the storage side, that rejects the damaging request.

**Refreshers.**

- **Wall Clocks Lie:** time-of-day clocks disagree and can jump, so measure *how long* something took with a monotonic clock.
- **Failover and Split-Brain:** a slow node can be wrongly suspected dead and replaced, leaving two nodes that both act as leader.

**When this applies.** Several machines take turns changing one shared thing, such as a record, a file, or a job queue, and two acting at once would cause damage.

**Three new terms.** A **lock** is a permission that only one client is supposed to hold at a time, and a **lock service** is a server that hands it out.

| Term | Plain meaning |
| --- | --- |
| **Time-bounded lease** | A lock that expires by itself after a fixed duration unless the holder renews it |
| **Process pause** | A running program stops executing for a while, then continues where it left off, without noticing the gap |
| **Fencing token** | A number that increases with every new grant of the lease, sent with each request and **checked by the thing being changed** |

Why expire at all? If a client holding an ordinary lock crashes, nobody else can ever take it. A lease lets the system move on.

---

> [!question] Entry Prediction  
> A shop's stock count is kept on a storage server. Client A sells 3 items using this code:
>
> 
>
```python
deadline = time.monotonic() + 10      # set just before asking
token = lock_service.acquire("stock", seconds=10)
stock = storage.read()
if time.monotonic() < deadline:       # "do I still hold it?"
    storage.write(stock - 3)
```
>
> The `if` passes. Then, *before the next line runs*, A freezes for 15 seconds. Meanwhile client B wants to sell 4 items. The stock started at 10. What is the final value?

> [!check]- Answer & Why  
> **7**, although the correct value is $10 - 3 - 4 = 3$.
>
> A's lease expires during the freeze, so the lock service rightly gives it to B. B reads 10 and writes 6. A then wakes on the line *after* the check, and writes 7. B's sale is erased.
>
> The check was true when it ran. It was no longer true when the write happened.

---

### Conceptual Why + Worked Example

#### Step 1: Trace the failure

| Time (s) | Actor | Event | Stored stock | Why it matters |
| --- | --- | --- | --- | --- |
| 0 | A | Asks for the lease, sets its deadline to 10 | 10 | Counting from the *send* time errs on the safe side |
| 0.1 | Service | Grants; will expire it at 10.1 | 10 | The service uses its own clock |
| 1 | A | Reads 10 | 10 |  |
| 2 | A | Checks the deadline: passes | 10 | 8 seconds appear to remain |
| 2 to 17 | A | **Paused** | 10 | A runs no code at all |
| 10.1 | Service | A's lease expires | 10 | Needed so a dead A cannot block everyone |
| 12 | B | Gets the lease | 10 | Correct behavior |
| 13 | B | Reads 10 | 10 |  |
| 14 | B | Writes 6 | 6 |  |
| 17 | A | Resumes and writes 7 | **7** | Stale data overwrites new data |

This is the **lost update** you saw with interleaved steps, now spread across machines. The lease was meant to prevent that interleaving, and it did not.

(Diagram: who knew what, and when)

```mermaid
sequenceDiagram
    participant A as Client A
    participant L as Lock service
    participant B as Client B
    participant S as Storage
    A->>L: acquire
    L-->>A: lease for 10 s
    A->>S: read stock
    S-->>A: 10
    Note over A: deadline check passes
    Note over A: paused for 15 s
    Note over L: lease of A expires
    B->>L: acquire
    L-->>B: lease for 10 s
    B->>S: read stock
    S-->>B: 10
    B->>S: write 6
    S-->>B: OK
    Note over A: resumes
    A->>S: write 7
    S-->>A: OK
```

Pauses have ordinary causes. A language runtime may stop the program to reclaim unused memory (**garbage collection**). The operating system may run other programs for a while, a virtual machine may be suspended, or memory may have to be fetched back from disk.

#### Step 2: See why checking harder cannot work

> [!warning] Misconception: "Checking my own lease just before writing makes the write safe"  
> A check and a write are two separate steps. A pause can fall between them, however close together they are in your source code. A second check only creates a new "last check", with its own gap after it.
>
> A pause is not even required. A can send the write in time and the network can **delay** it until after B has written.

> [!warning] Misconception: "A lock with a timeout guarantees mutual exclusion"  
> *Mutual exclusion* means only one client acts at a time. The timeout lets the service stop **believing** A holds the lock. It cannot stop A from **acting**. In the trace, the service never granted two live leases, yet two clients acted as holder.

In an asynchronous system there is no upper bound on pauses or delays, so no lease duration is long enough to be certain.

#### Step 3: Move the check to where the damage happens

The storage server is the one place that sees every change at the moment it is applied. So:

1. The lock service attaches a **fencing token** to each new grant: 33, then 34, then 35. It never reuses or lowers a number.
2. The client sends its token with **every read and every write**.
3. Storage remembers the highest token it has admitted, and rejects anything lower.

This is the epoch number idea, with one token per grant and enforcement by the resource. Google's Chubby lock service calls its version a *sequencer*.

```python
def admit(s, token):
    if s["fencing"] and token < s["highest"]:
        return False                      # an older grant: refuse
    s["highest"] = max(s["highest"], token)
    return True

def read(s, token):
    if not admit(s, token):
        return None
    return s["stock"]

def write(s, token, value):
    if not admit(s, token):
        return "REJECTED"
    s["stock"] = value
    return "OK"

def run(fencing):
    s = {"fencing": fencing, "highest": 0, "stock": 10}
    a = read(s, 33)                       # A reads, then freezes
    b = read(s, 34)                       # lease expired, B holds token 34
    b_result = write(s, 34, b - 4)
    a_result = write(s, 33, a - 3)        # A wakes up
    print(fencing, b_result, a_result, s["stock"])

run(False)
run(True)
```

Running it prints:

```text
False OK OK 7
True OK REJECTED 6
```

The server must run each `read` or `write` as **one atomic step**, including its token check. Otherwise you have rebuilt the check-then-act gap inside the server.

A rejection does not complete A's sale. A must get a new lease (with a new token), **read again**, and recompute: $6 - 3 = 3$.

#### Step 4: Why reads must carry the token too

Suppose only writes were checked, and A woke *after B read* but *before B wrote*:

| Order | Request | Writes checked only | Reads and writes checked |
| --- | --- | --- | --- |
| 1 | A reads (33) | gets 10 | gets 10, highest = 33 |
| 2 | B reads (34) | gets 10, highest unchanged | gets 10, **highest = 34** |
| 3 | A writes 7 (33) | **accepted** | **rejected** |
| 4 | B writes 6 (34) | accepted, A's sale vanishes | accepted |

With writes checked only, storage has not yet heard of token 34 at step 3. B's read is how B **announces** that a newer grant exists.

#### Step 5: State the safety property and argue it

**Safety:** if a client's read and later write are both accepted under token $k$, no write under a different token was applied between them.

- The stored highest token never decreases.
- After the read, it is at least $k$, so every smaller token is rejected.
- If a larger token had been admitted in between, the write under $k$ would have been rejected. It was accepted, so none was.

This assumes each token belongs to one client doing one read-then-write at a time.

The two mechanisms have different jobs. **The lease provides liveness:** a dead holder does not block others forever, as long as the lock service is working. **The token check provides safety:** an outdated holder cannot interfere with a newer one's work.

---

### Faded Example

Two workers issue receipt numbers from a shared counter, `next_receipt = 500`. Worker P gets token 7 and Worker Q later gets token 8. Fill the blanks before opening the key.

> [!question] Complete the storage server and both traces
>
> 
>
```python
def admit(s, token):
    if ________:                      # blank 1
        return False
    ________                          # blank 2
    return True

def read(s, token):
    if not ________:                  # blank 3
        return None
    return s["next_receipt"]

def write(s, token, value):
    if not admit(s, token):
        return "REJECTED"
    s["next_receipt"] = value
    return "OK"
```
>
> **Blank 4, trace X:** P reads (500) and pauses. Q reads, Q writes 501, then P writes 501. What does each write return?
>
> **Blank 5, trace Y:** P reads and pauses past expiry. Q gets token 8, but P wakes and writes 501 *before Q reads*. What happens?
>
> **Blank 6:** When may a worker print receipt number 500 for a customer: before its write, or after `OK`?

> [!check]- Answer & Why
>
> 1. `token < s["highest"]`. Use `<`, not `<=`, because the current holder sends the same token on both its read and its write.
> 2. `s["highest"] = token`. This records the newest grant seen.
> 3. `admit(s, token)`. Reads must announce the token.
> 4. Q gets `OK` and P gets `REJECTED`. Q's read raised the highest token to 8. Only Q may issue receipt 500.
> 5. P's write is **accepted**. Q then reads 501 and writes 502. P issues 500 and Q issues 501, with no duplicate. Storage has no idea P's lease expired: it compares tokens, not time. The safety property still holds.
> 6. **After `OK`.** Printing is an effect outside storage, so the token check cannot undo it. A crash after `OK` but before printing leaves a skipped number, which this design accepts.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The resource cannot check tokens (email, a printer, many outside services) | **Fencing is impossible**; the stale request is carried out | Put a checking server on the only path to the resource, use a duplicate check the resource does offer, or weaken the promise |
| `highest` is kept only in memory | After a restart, old tokens are accepted again | Save the token and the data change durably, in one commit, before replying |
| The lock service forgets its counter | New holders get old numbers and are rejected, or ordering breaks | Store the counter durably; keeping the lock service itself fault-tolerant is a later topic |
| One lease protects two storage servers | Server 2 may not have heard of token 34 yet | The new holder must announce its token at **every** server, by reading there, before relying on any of them |
| The same holder's old message arrives again | Its token is still current, so it passes | Add durable request-ID deduplication; fencing does not remove duplicates |
| The client times its lease with a wall clock | A clock correction can stretch or shrink the lease | Use a monotonic clock and leave a safety margin |
| The machine was suspended | Some monotonic clocks do not count suspended time, so the client thinks little time passed | Never rely on the client's clock for safety |

**Do you need this at all?**

- If two holders would only **waste work**, such as building the same thumbnail twice, a lease alone is usually enough.
- If the storage can check the real condition atomically ("change stock from 10 to 7 only if it is still 10"), that compare-and-set may protect the data without a token. It works only if a matching value really means nothing relevant changed, since a value can change and change back.

---

### Exit Check (Unassisted Problem & Transfer)

Write your full answers before opening either key.

> [!question] Unassisted problem: the last seat  
> Two booking servers, A and B, use a 5-second lease to sell seats. Each reads a seat from a database, and if it is free, writes the buyer's name and then tells the buyer "confirmed".
>
> 1. State an invariant the system should keep.
> 2. Build a timed trace that breaks it.
> 3. Write the database's `read_seat` and `assign` functions so your trace is rejected.

> [!check]- Answer & Why  
> **Invariant:** every buyer told "confirmed" is the recorded owner of that seat.
>
> **Trace:**
>
| Time (s) | Event |
| --- | --- |
| 0 | A gets the lease (token 1), reads seat 12C: free |
| 1 | A pauses |
| 5 | Lease expires |
| 6 | B gets the lease (token 2), reads 12C: free |
| 7 | B assigns 12C to Ben; Ben is told "confirmed" |
| 9 | A resumes and assigns 12C to Ana; Ana is told "confirmed" |
>
> Ben was confirmed but no longer owns the seat.
>
> **Check:**
>
> 
>
```python
def read_seat(s, token, seat):
    if token < s["highest"]:
        return "REJECTED"
    s["highest"] = token          # save durably before replying
    return s["owner"].get(seat, "FREE")

def assign(s, token, seat, buyer):
    if token < s["highest"]:
        return "REJECTED"
    s["highest"] = token
    s["owner"][seat] = buyer      # commit with the token
    return "OK"
```
>
> Each function runs atomically. At time 9, A sends token 1, the highest is 2, so A is rejected and must not confirm Ana. A must also treat a `"REJECTED"` read as "stop", not as a seat status.
>
> A good alternative is an atomic "assign only if still free" at the database. It enforces this particular invariant directly, provided no one can free the seat again in between.

> [!question] Transfer: the hostile reviewer  
> A clinic runs two reminder workers. The lease holder asks an outside text-message gateway to send each patient's reminder. A reviewer says: "Make the lease 10 minutes. Our pauses never exceed 1 second, so this is exactly-once safe."
>
> Refute the claim, then propose the strongest design you can. Say what it still cannot guarantee.

> [!check]- Answer & Why  
> **Refutation.** A past maximum is an observation, not a bound. A suspended machine or a delayed message can exceed it. A long lease lowers the chance of two active workers but does not remove it, and it makes recovery from a real crash take up to 10 minutes. Separately, a worker can send a message, crash before recording that it did, and cause the next worker to send it again, with no pause at all.
>
> **Design.**
>
> - The outside gateway will not check your fencing token unless it offers that feature.
> - If the gateway rejects a repeated **request ID**, give each reminder a fixed ID built from the patient and appointment, so both workers send the same one. This makes retries idempotent for as long as the gateway remembers IDs.
> - If it does not, you can route all sends through your own server that checks tokens. This blocks outdated workers, but that server can still crash between sending and recording.
>
> **What remains.** Without help from the gateway, you must choose: retry after uncertainty and risk a duplicate (at-least-once), or do not retry and risk a missed reminder (at-most-once). State that choice openly. Do not claim exactly-once.

---

### Retention Anchors

**Decision triggers**

- "We use a lock with a timeout" → ask: *what happens if the holder freezes right after checking it?*
- "The holder must be the only writer" → ask: *does the resource check a token?*
- "The resource is an outside service" → ask: *what duplicate or condition check does it offer?*

**Invariants**

- Tokens only increase, across every grant.
- The resource never admits a token lower than one it has already admitted.
- The token check and the data access are one atomic step, and the highest token is durable.

**Error traps**

- Checking the lease in the client and calling it safe.
- Checking tokens on writes but not on the reads those writes depend on.
- Expecting a rejected client's work to be done. It must read again and redo it.
- Saying "fenced" when the resource cannot check anything.

**One-line model:** the lease decides *who should go next*; the resource decides *whose request still counts*.
