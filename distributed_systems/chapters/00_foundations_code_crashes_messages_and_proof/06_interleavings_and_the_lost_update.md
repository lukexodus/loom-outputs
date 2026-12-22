## Interleavings and the Lost Update

### Advance Organizer

In **ch00.it05** you used a log and a commit record so that a crash could not leave a change half-done. This unit covers a different danger: **nothing crashes and no message is lost, yet a change still disappears**.

The cause is two clients working on the same data at overlapping times.

| Problem | Question it asks | Tool |
| --- | --- | --- |
| Crash in the middle of a change (it05) | Is the change all there or not there at all? | Log and commit record |
| **Two changes overlapping (this unit)** | **Can one change silently erase the other?** | **Compare-and-set** |

You will learn to list every order in which two clients' steps can happen, find an order that goes wrong, and repair it.

> [!question] Entry Prediction  
> A server stores `balance = 100`. Ana's program deposits 20 and Ben's program deposits 50, at about the same time. Each program does this:
>
> 1. Ask the server for the balance (**read**).
> 2. Add its deposit, on its own machine.
> 3. Tell the server to store the result (**write**).
>
> The server handles one request at a time. Nothing crashes and no message is lost. **Write down every final balance you think is possible.**

> [!check]- Answer & Why  
> **170, 150, or 120.**
>
> Handling one request at a time protects each single read and each single write. It does not protect the **gap between** Ana's read and Ana's write, where Ben's requests can slip in. If both read 100, whoever writes last decides the balance, and the other deposit vanishes.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One bad run, concretely

This pattern of reading a value, changing it, and writing it back is called **read-modify-write**.

```mermaid
sequenceDiagram
    participant A as Ana
    participant S as Server
    participant B as Ben
    Note over S: balance = 100
    A->>S: read
    S-->>A: 100
    B->>S: read
    S-->>B: 100
    A->>S: write 120
    Note over S: balance = 120
    B->>S: write 150
    Note over S: balance = 150, Ana's 20 is gone
```

Both programs were told their write succeeded. No error appears anywhere.

#### Step 2: All the possible orders

Two operations are **concurrent** when each starts before the other has finished.

An **interleaving** (also called a **schedule**) is one merged order of all their steps. Each client's own steps stay in order: Ana cannot write before she reads.

Write $R_A$ for "Ana reads" and $W_A$ for "Ana writes", and the same for Ben. The adding step happens privately on each client, so its position does not affect the server.

To count the schedules, picture four time slots. Choose which two belong to Ana, and Ben gets the other two. The choices are slots 12, 13, 14, 23, 24, and 34, so there are **6 schedules**.

| # | Schedule | Ana reads | Ben reads | Final balance | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | $R_A\ W_A\ R_B\ W_B$ | 100 | 120 | 170 | correct |
| 2 | $R_B\ W_B\ R_A\ W_A$ | 150 | 100 | 170 | correct |
| 3 | $R_A\ R_B\ W_A\ W_B$ | 100 | 100 | 150 | Ana's deposit lost |
| 4 | $R_A\ R_B\ W_B\ W_A$ | 100 | 100 | 120 | Ben's deposit lost |
| 5 | $R_B\ R_A\ W_A\ W_B$ | 100 | 100 | 150 | Ana's deposit lost |
| 6 | $R_B\ R_A\ W_B\ W_A$ | 100 | 100 | 120 | Ben's deposit lost |

A **lost update** is when one client's completed change is overwritten by another client's write that was computed without seeing that change.

#### Step 3: The abstract rule

Look at what rows 3 to 6 share. **Someone else's write landed between a client's read and that client's write.**

$$
R_i \;\dots\; W_j \;\dots\; W_i \quad\Rightarrow\quad W_i \text{ erases the change made by } W_j
$$

Here $i$ and $j$ are two different clients, and $W_i$ is computed only from what $R_i$ returned. The stretch from $R_i$ to $W_i$ is the **vulnerable window**.

#### Step 4: What "correct" means

A **serial** execution runs whole operations one at a time, with no overlap (rows 1 and 2).

An execution is **serializable** if its steps may overlap, but every operation reads what it would have read, and the data ends as it would have ended, in **some** serial order. Schedules 3 to 6 are not serializable: neither "Ana then Ben" nor "Ben then Ana" produces 150 or 120.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens, and the repair

Ben's write says "store 150". It carries a hidden assumption, "the balance is still 100", which the server never checks.

**Compare-and-set (CAS)** sends that assumption along with the write: "store 150, **only if** the balance is still 100."

```python
def compare_and_set(store, key, expected, new):   # runs on the server
    if store[key] == expected:
        store[key] = new
        return True      # applied
    return False         # rejected, nothing changed
```

CAS is **atomic**: no other step on that data can happen between the compare and the write. In the toy server, this holds because its loop takes one message from the queue and finishes the whole function before taking the next.

The client must handle rejection by starting over:

```python
def deposit(store, key, amount):
    while True:
        seen = store[key]          # one request to the server: read
        new = seen + amount        # local: compute from THAT read
        if compare_and_set(store, key, seen, new):   # one request
            return new
```

#### Worked example: repairing schedule 3

| Turn | Action | Server balance after | Why |
| --- | --- | --- | --- |
| 1 | Ana reads 100 | 100 | Reading changes nothing |
| 2 | Ben reads 100 | 100 | Ben is now inside his vulnerable window too |
| 3 | Ana: CAS(100 → 120) is **True** | 120 | Her assumption "still 100" holds |
| 4 | Ben: CAS(100 → 150) is **False** | 120 | His assumption is wrong, so nothing is erased |
| 5 | Ben reads 120 | 120 | He must learn about Ana's change |
| 6 | Ben: CAS(120 → 170) is **True** | 170 | His new value includes her deposit |

The result matches the serial order "Ana then Ben". The overlap still happened; CAS **detected** it and forced Ben to redo his work.

#### Runnable experiment

Save this as `lost.py` and run `python lost.py`. Each letter in a schedule means "that client takes its next step".

```python
AMOUNT = {"A": 20, "B": 50}

def run(schedule, use_cas):
    balance = 100
    seen = {"A": None, "B": None}       # what each client last read
    done = {"A": False, "B": False}
    for who in schedule + "AABB":       # extra turns leave room to retry
        if done[who]:
            continue
        if seen[who] is None:
            seen[who] = balance         # read
        elif use_cas and balance != seen[who]:
            seen[who] = None            # rejected: read again next turn
        else:
            balance = seen[who] + AMOUNT[who]   # write
            done[who] = True
    return balance

for s in ["AABB", "BBAA", "ABAB", "ABBA", "BAAB", "BABA"]:
    print(s, "plain:", run(s, False), "cas:", run(s, True))
```

The `plain` column should match the table of six schedules. The `cas` column should read 170 on every line.

#### Faded example 1: complete the trace

> [!question] Repair schedule 6 (`BABA`)  
> Fill in turns 4 to 6, including **why** each happens.
>
| Turn | Action | Balance after |
| --- | --- | --- |
| 1 | Ben reads 100 | 100 |
| 2 | Ana reads 100 | 100 |
| 3 | Ben: CAS(100 → 150) is True | 150 |
| 4 | Ana: CAS( ___ → ___ ) is ___ | ___ |
| 5 | Ana ___ | ___ |
| 6 | Ana: ___ | ___ |

> [!check]- Answer & Why
>
| Turn | Action | Balance after | Why |
| --- | --- | --- | --- |
| 4 | Ana: CAS(100 → 120) is **False** | 150 | Ben changed the balance inside her window |
| 5 | Ana reads 150 | 150 | Her old value can no longer be used |
| 6 | Ana: CAS(150 → 170) is **True** | 170 | Computed from the value she compares against |

#### Faded example 2: find the broken retry

> [!question] This version uses CAS. Is it safe?
>
> 
>
```python
new = store[key] + amount          # read and compute ONCE
while True:
    seen = store[key]              # read again
    if compare_and_set(store, key, seen, new):
        break
```
>
> Give a run that goes wrong, then state the fix.

> [!check]- Answer & Why  
> **Not safe.** Both clients compute first: Ana gets `new = 120`, Ben gets `new = 150`. Ana reads 100 and applies 120. Ben then reads 120 and runs CAS(120 → 150), which **succeeds** and erases Ana's deposit.
>
> CAS only checks that the value equals `expected`. It cannot know where `new` came from.
>
> **Fix:** move the computation inside the loop, so that `new = seen + amount` uses the same `seen` passed as `expected`.

#### Misconception 1: "I used a transaction, so I can't lose updates"

A **transaction** is a group of database steps treated as one unit. A database's **isolation level** is a setting that controls how much concurrent transactions can affect each other.

> [!question] Predict  
> PostgreSQL runs at its default level, called **Read Committed**. Ana and Ben each run: `BEGIN`, read the balance, compute in the application, write the computed number, `COMMIT`. Is a lost update possible?

> [!check]- Answer & Why (Refute, then Repair)  
> **Yes.**
>
| Time | Ana's transaction | Ben's transaction |
| --- | --- | --- |
| 1 | reads 100 |  |
| 2 |  | reads 100 |
| 3 | writes 120, commits |  |
| 4 |  | writes 150, commits |
>
> Both commit, and the balance is 150.
>
> **Why:** the all-or-nothing promise from it05 says each transaction's changes are applied completely or not at all. It does not by itself say that other transactions cannot act between your read and your write. That depends on the isolation level.
>
> **Repairs, any one of these:**
>
> - Let the database do the arithmetic in one statement: `UPDATE accounts SET balance = balance + 50 WHERE id = 1;`
> - Write a CAS: `UPDATE accounts SET balance = 150 WHERE id = 1 AND balance = 100;` If zero rows changed, begin a new transaction, read again, and recompute.
> - Use the **Serializable** level, which aims to permit only serializable results. The database may abort a transaction, and your code must retry all of it.

The same level name can behave differently between products. PostgreSQL's **Repeatable Read** aborts Ben's write in this trace. MySQL's InnoDB engine at **Repeatable Read**, using an ordinary `SELECT` followed by `UPDATE`, lets the update be lost. Check the documentation for your database rather than trusting the name.

#### Misconception 2: "We tested it many times, so the race can't happen"

A **race** is a case where the result depends on the timing of concurrent steps.

> [!question] Predict  
> A test runs both deposits 10,000 times and always gets 170. It starts Ben's deposit only after Ana's returns. What has been shown about schedules 3 to 6?

> [!check]- Answer & Why (Refute, then Repair)  
> **Nothing.** The test ran schedule 1 ten thousand times. Repeating a schedule does not cover a different one.
>
> Even a test that does start both together may rarely hit the bad orders, for example when the vulnerable window is tiny compared with the gap between start times. A slow network or a paused process can widen that window later.
>
> **Repair:** force the bad order on purpose, or enumerate all schedules as `lost.py` does. In your toy network from it04, hold both read replies until both reads have been handled.

Listing by hand gets hard quickly. With **three** read-then-write clients, Ana can take 2 of 6 slots in 15 ways, and Ben 2 of the remaining 4 in 6 ways, giving $15 \times 6 = 90$ schedules. Only the 6 serial ones keep all three deposits.

#### Boundary conditions: when CAS is not enough

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Some client still uses a plain write | It can overwrite a successful CAS | Every writer of that data must use a safe update |
| Value goes 100 → 150 → 100 | CAS(expected 100) succeeds although changes happened | If history matters, store a version number that only increases, and compare that |
| A decision depends on two keys | CAS on one key does not check the other | Use a serializable transaction covering both |
| The CAS reply is lost | The client cannot tell whether the change was applied | A timeout alone cannot settle this; blind retrying may apply it twice |
| Server crashes after replying True | A change held only in memory disappears | Log it and `fsync` before replying |
| Many clients update one key | Repeated rejections and retries | Consider doing the whole operation as one server-side step |

The word **atomic** has two related uses here. In it05 it meant *a crash leaves all or none of the change*. For CAS above it means *no other client's step gets in between*. A real system usually needs both, and providing one does not automatically provide the other.

---

### Contrasting Cases

| Case | Run | Lost update? | Why |
| --- | --- | --- | --- |
| **Seat booking** | Both read "empty", each writes their own name, both are told "booked" | **Yes** | Ana's booking is overwritten by a client that never saw it |
| **Add 20 and double** | Both read 100, writing 120 and then 200 | **Yes** | Serial orders give 240 or 220, never 200 |
| **Add 20, then double** (serial) | Ends at 240 | No | Ben's read included Ana's change |
| **Non-example: set nickname** | Ana writes "Sam", then Ben writes "Max", neither reading first | No | Ben's value was never meant to build on Ana's; "Ana then Ben" explains the result |
| **Non-example: server-side add** | Each client sends one message, "add N", handled in one step | No | There is no client-side gap between reading and writing |

For the seat, the repair is `compare_and_set(store, "seat", None, "Ana")`. A rejected Ben should read again, see that the seat is taken, and **stop**. Retrying means making the decision again, which may mean giving up.

---

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Why can a server that handles one request at a time still lose updates? What exactly does CAS add?

> [!check]- Answer & Why  
> The read and the write are **separate requests**, so another client's write can be handled between them. The first client then writes a value computed from old information.
>
> CAS makes "check that the value is what I read" and "write" a single step. It does not prevent overlap. It rejects a write whose expected value no longer matches, and the client must then read and recompute.

> [!question] 2. Discrimination  
> Start at `x = 10`. Ana adds 1 and Ben adds 5, each by read then write. Which schedules are serializable, and what is the final value of each?
>
> - (a) $R_B\ W_B\ R_A\ W_A$
> - (b) $R_B\ R_A\ W_A\ W_B$
> - (c) $R_A\ R_B\ W_B\ W_A$

> [!check]- Answer & Why
>
> - (a) **Serializable**, final 16. It is literally serial: Ben then Ana.
> - (b) **Not serializable**, final 15. $W_A$ lands inside Ben's window, so Ana's change is erased.
> - (c) **Not serializable**, final 11. $W_B$ lands inside Ana's window, so Ben's change is erased.

> [!question] 3. Novel transfer  
> A phone and a laptop share `items = ["milk"]`. The phone adds "eggs" and the laptop adds "rice". Each reads the whole list, appends on the device, and writes the whole list back. Give a losing schedule and write the repair.

> [!check]- Answer & Why  
> Losing schedule: phone reads `["milk"]`, laptop reads `["milk"]`, phone writes `["milk","eggs"]`, laptop writes `["milk","rice"]`. The eggs are gone.
>
> 
>
```python
def add_item(store, item):
    while True:
        seen = list(store["items"])     # a private copy
        new = seen + [item]             # a new list; seen is unchanged
        if compare_and_set(store, "items", seen, new):
            return
```
>
> The copy matters in this in-memory version. If `seen` were the server's own list and you changed it in place, the comparison would no longer represent what you originally read. A final order of eggs then rice, or rice then eggs, is fine because each matches a serial order.

> [!question] 4. Spiral link: the unreliable network (it04)  
> Ana sends CAS(100 → 120). The network **duplicates** the request. Can the balance be increased twice by these two copies? Now the network also **drops the "True" reply**, and Ana receives only the "False" reply. What can go wrong?

> [!check]- Answer & Why  
> **The two copies alone:** no, provided the balance has not returned to 100 in between. The first changes it to 120, so the second is rejected.
>
> **With the dropped reply:** Ana concludes that her deposit was rejected, reads 120, and sends CAS(120 → 140). It succeeds, so one 20 deposit has been applied twice.
>
> CAS answers "does the value match?", not "was **my** earlier request already applied?" Preventing this needs extra information, such as a record on the server of which requests it has handled.

> [!question] 5. Hostile reviewer  
> A reviewer says: "Your design reads stock, subtracts one in application code, and writes it back inside a transaction. It passed load testing. Convince me it is safe." Respond.

> [!check]- Answer & Why  
> You should not claim it is safe on that evidence.
>
> - A transaction's protection against this depends on the database and isolation level, which have not been stated.
> - Load testing covers only the schedules that happened to run.
> - Losing schedule: with stock 5, two buyers both read 5 and both write 4. Two items are sold, but stock drops by one.
>
> A defensible repair is `UPDATE items SET stock = stock - 1 WHERE id = 7 AND stock > 0;` and confirm the sale only if one row changed and the transaction commits. The check and the subtraction happen in one update of the row.

**Exit gate:** move on when you can, on a blank page, list the six schedules, mark the four bad ones, and write the CAS retry loop with the computation in the right place.

---

### Retention Anchors

**Primitives**

- **Interleaving:** a merged order of steps that keeps each client's own order.
- **Lost update:** a change erased by a write that never took it into account.
- **Compare-and-set:** write only if the value still matches, as one indivisible step.
- **Serializable:** equivalent in reads and final data to some one-at-a-time order.

**Causal edges**

- Separate read and write → a gap → another write can land in it → lost update.
- CAS → the changed value is detected → write rejected → **read and recompute** → change preserved.

**Refuted**

- ~~"Any transaction prevents lost updates."~~ It depends on the database, the isolation level, and how the update is written.
- ~~"It never failed in testing, so it cannot happen."~~ A test shows only the schedules it ran.
