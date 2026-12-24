## Copies and Leaders: Replication

### Advance Organizer

So far you have protected data on **one machine**, and seen what goes wrong when two machines **talk**.

| You already have | What it says | What it cannot do |
| --- | --- | --- |
| Atomicity and the write-ahead log (WAL) | The database saves a record of each change to disk first, so crash recovery leaves no half-finished transaction | Help if the disk or the whole machine is gone |
| Timeouts, acknowledgements, retries | A missing reply does not tell you whether the work happened | Keep a second copy of anything |

This unit answers one question: **if the machine holding the data dies, which writes are still there?**

Three new ideas do the work:

- **Leader and follower replicas.** A *replica* is a full copy of the database on another machine, and keeping copies up to date is *replication*. The **leader** is the one copy that accepts writes. A **follower** receives the leader's changes and applies them to its own copy. PostgreSQL (Postgres) calls these the *primary* and the *standby*.
- **Synchronous versus asynchronous copying.** This is whether the leader waits for a follower before telling the client "saved".
- **Failover.** This is making a follower the new leader after the old one is lost.

---

> [!question] Entry Prediction  
> A shop's database has a leader and one follower. The leader replies "saved" for order 103. An instant later the leader's disk is destroyed, and the follower takes over.
>
> Is order 103 in the database?
>
> **A.** Yes, because there is a follower.  
> **B.** No, because the leader died.  
> **C.** It depends on something. If you pick this, say on what.

> [!check]- Answer & Why  
> **C.** It depends on whether the follower **already had** order 103 when the leader died. The reply "saved" only guarantees that if the leader was set to wait for the follower before sending it. The existence of a follower, on its own, promises nothing about the newest writes.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two order books

Ana takes orders and writes them in her book. Ben, in another building, keeps a copy. Ana sends him each order as a message.

Ana can tell the customer "your order is recorded" at one of two moments:

1. **Right after writing it in her own book.** This is fast. If her book burns before the message reaches Ben, the customer was told something that is no longer true.
2. **After Ben answers "copied".** This is slower. Whenever the customer hears "recorded", two books hold the order.

The only difference is **when the customer is answered**.

#### Representational: the same thing as messages

**Asynchronous** ("do not wait"). The reply and the copy are independent, so the leader can die between them.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Follower
    C->>L: save order 103
    L->>L: write WAL and fsync
    L-->>C: saved
    Note over L: leader dies here
    L--xF: copy of order 103 never arrives
    Note over F: has 101 and 102 only
```

**Synchronous** ("wait first"). The reply to the client comes only after the follower's reply to the leader.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Follower
    C->>L: save order 103
    L->>L: write WAL and fsync
    L->>F: WAL record for order 103
    F->>F: write WAL and fsync
    F-->>L: I have it
    L-->>C: saved
```

What gets copied is the WAL: the follower receives the leader's records **in the order the leader wrote them, with no gaps**. So a follower may be behind, but it never holds record 5 while missing record 4.

#### Worked example: kill the leader at every step

Orders 101 and 102 are safely on both machines. Order 103 is in progress. This short program stops the leader after 0, 1, 2 or 3 steps. You can save it as `crash.py` and run `python crash.py`.

```python
def write_then_crash(mode, steps_completed):
    follower = [101, 102]
    told_saved = False

    if mode == "async":
        steps = ["save_on_leader", "reply", "copy_to_follower"]
    else:
        steps = ["save_on_leader", "copy_to_follower", "reply"]

    for step in steps[:steps_completed]:   # the leader dies after these
        if step == "copy_to_follower":
            follower.append(103)
        elif step == "reply":
            told_saved = True

    return told_saved, 103 in follower     # the follower takes over

for mode in ["async", "sync"]:
    for n in range(4):
        print(mode, n, write_then_crash(mode, n))
```

The output, read row by row:

| Mode | Steps done | Client told "saved"? | On the new leader? | Meaning |
| --- | --- | --- | --- | --- |
| async | 0 | False | False | Nothing was promised |
| async | 1 | False | False | On the dead leader only. Nothing was promised |
| async | 2 | **True** | **False** | **A promised write is lost** |
| async | 3 | True | True | Safe, because the copy got there in time |
| sync | 0 | False | False | Nothing was promised |
| sync | 1 | False | False | Nothing was promised |
| sync | 2 | False | True | Saved, but the client does not know |
| sync | 3 | True | True | Safe |

The causes, step by step:

- **async 2** is the dangerous row. The reply left before the copy did. (The program fixes this order to expose the gap. In a real system the two race each other.)
- **sync** never produces "told saved, but missing", because the reply step cannot run until the copy step has finished.
- **sync 2** is the timeout ambiguity you already know. The write survived, but the client heard nothing. A blind retry could create a duplicate.

#### Faded example: you finish it

> [!question] Fill in the blanks  
> Copying is asynchronous. The leader has saved orders 201 to 205 and has replied "saved" for 201 to 204. The follower has received 201 and 202. The leader's disk is destroyed and the follower is promoted.
>
> 1. Acknowledged writes: ______
> 2. Writes on the new leader: ______
> 3. Acknowledged writes that are lost: ______
> 4. What is the situation of the client that sent order 205?

> [!check]- Answer & Why
>
> 1. 201, 202, 203, 204.
> 2. 201, 202.
> 3. **203 and 204.** They are in list 1 but not in list 2.
> 4. Order 205 is also gone, but no promise was broken, because that client was never told "saved". It sees a timeout and cannot work out the outcome from that silence.

#### Abstract: the invariant

An *invariant* is a rule that must always hold.

> **Lost acknowledged writes = writes the client was told were saved − writes held by the follower that takes over.**

(Here "−" means "remove from the first list everything that appears in the second".)

- **Synchronous:** every acknowledged write is already on the follower that was waited for. Promote that follower and the result is empty.
- **Asynchronous:** the newest acknowledged writes may not have arrived. The result can be non-empty.

---

### First-Principles Mechanism & Misconceptions

#### Why waiting works, and what it costs

A reply can only vouch for what happened **before** it was sent. The leader cannot see the follower's disk. It learns that the follower has a record only when the follower sends an acknowledgement back. So a safe "saved" is built from a chain: follower saves, follower tells leader, leader tells client.

That chain takes time. With illustrative numbers, done one after another:

| Step | Time |
| --- | --- |
| Leader saves to disk | 2 ms |
| Message to follower and answer back | 1 ms |
| Follower saves to disk | 2 ms |
| Asynchronous reply after | **2 ms** |
| Synchronous reply after | 2 + 1 + 2 = **5 ms** |

If the machines are far apart and the message there and back takes 80 ms, the synchronous reply takes 84 ms.

There is a second cost. If the leader waits for one particular follower and that follower is down, **writes stop being acknowledged**. A common remedy is two followers, waiting for whichever answers first.

#### In PostgreSQL

On the leader, two settings decide the behaviour:

```
synchronous_standby_names = 'FIRST 1 (f1)'   # wait for the follower named f1
synchronous_commit = on                      # how far the write must get
```

| `synchronous_commit` (with `f1` named) | The reply waits until the write is |
| --- | --- |
| `local` | On the leader's disk only |
| `remote_write` | Also handed to the follower's operating system, not yet fsynced |
| `on` | Also fsynced on the follower's disk |
| `remote_apply` | Also applied, so queries on the follower can see it |

`remote_write` is your buffered write versus fsync distinction again: a power cut on the follower can still lose the record.

**The trap:** `synchronous_standby_names` is empty by default. In that case `synchronous_commit = on` waits for the **leader's disk only**, and copying is asynchronous. To see what you really have, run this on the leader:

```sql
SELECT application_name, state, sync_state FROM pg_stat_replication;
```

A `sync_state` of `async` means the leader is not waiting for that follower.

One more edge: if a waiting commit is cancelled, or the leader restarts during the wait, the write can still appear on the leader afterwards. **No reply does not mean not saved.**

#### Failover, step by step

```mermaid
flowchart TD
    A[Leader stops answering] --> B[Decide it has failed, usually after a timeout]
    B --> C[Make sure the old leader can no longer accept writes]
    C --> D[Pick the follower with the most WAL records]
    D --> E[Promote it to leader]
    E --> G[Point clients at the new leader]
```

Why is the third box there? A timeout cannot tell a **dead** leader from a **slow** one. If the old leader is only slow and keeps accepting writes while the new one does too, you now have two different versions of the database. Order 104 on one may be a different order from 104 on the other, and no rule in the database merges them for you.

Postgres provides promotion (`pg_promote()`), but it does not by itself detect a dead leader or decide to promote. A person or a separate tool does that.

#### Misconception 1: "Followers exist, so an acknowledged write is safe"

> [!question] Predict  
> A system has one leader and **three** asynchronous followers. The leader replies "saved" and dies before sending that record to anyone. How many machines that are still running hold the write?

> [!check]- Answer & Why  
> **None.** *Refute:* the number of followers does not matter if the reply did not wait for any of them. *Repair:* ask "**which copies had it when the reply was sent?**", not "how many copies are there?"

#### Misconception 2: "We have replicas, so we do not need backups"

> [!question] Predict  
> Copying is synchronous. Someone runs `DELETE FROM orders;` with no `WHERE`, and it commits. What does the follower hold?

> [!check]- Answer & Why  
> **An `orders` table with no rows.** *Refute:* the follower's job is to copy the leader faithfully, and a mistaken delete is a change like any other. Synchronous copying only guarantees the follower has it by the time you are told it worked. *Repair:* you need a **backup**, a saved copy of the data as it was at an earlier moment, kept separately, that does **not** follow later changes.

**Boundary to remember:** replication protects against **losing a machine**. It does not protect against a **bad write**.

#### When this model applies, and when it breaks

- It applies when the leader is lost and a follower takes over. If the leader only restarts with its disk intact, crash recovery from the WAL restores its committed writes, and no failover is needed.
- The synchronous guarantee holds only if you promote a follower that **has** the waited-for writes.
- It assumes the promoted follower's own disk survives.
- Some systems are configured to stop waiting when a follower is slow. While they are not waiting, you have the asynchronous guarantee, whatever the design document says.

---

### Contrasting Cases

| Case | Setup and event | Acknowledged data lost? | Deciding reason |
| --- | --- | --- | --- |
| **1** | Async. Leader's disk dies before the copy is sent | **Yes** | Reply came before the copy |
| **2** | Sync to F1. Leader dies after replying. Promote F1 | No | F1 had it before the reply |
| **3** | Sync to F1 only, F2 is async. Promote **F2** | **Possibly** | F2 was never waited for |
| **4** | Async. Leader loses power, restarts, disk intact | No | Crash recovery, not failover |
| **Non-example** | Sync. A wrong `UPDATE` sets every price to 0 | **Yes, the old prices** | Not a lost machine. Replication worked as designed, so restore from a backup |

Compare cases 2 and 3. The settings are identical, and only the choice of which follower to promote differs.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each key.

> [!question] 1. Mechanism recall  
> Explain why synchronous copying cannot produce "client was told saved, but the waited-for follower does not have it". Then name two costs.

> [!check]- Answer & Why  
> The leader sends "saved" only **after** the follower has acknowledged storing the record. The order of events makes the bad state impossible. The costs are slower writes (the reply includes a trip to the follower and its disk save) and stalled acknowledgements when the required follower is unreachable.

> [!question] 2. Discrimination  
> For each incident, choose **crash recovery**, **failover** or **backup**.  
> (a) The leader's machine catches fire.  
> (b) The leader's database process is killed and can be restarted at once on the same disk.  
> (c) A script deleted last month's invoices an hour ago.

> [!check]- Answer & Why  
> (a) **Failover.** The machine and its WAL are unavailable, so another copy must take over.  
> (b) **Crash recovery.** The WAL on the intact disk is enough.  
> (c) **Backup.** Every up-to-date follower has copied the deletion. The backup must be from before the script ran, and newer legitimate changes need care so that restoring does not wipe them out.

> [!question] 3. Novel transfer  
> A leader has two followers, A and B, and each reply waits for **either one** of them (`ANY 1 (a, b)` in Postgres). Orders 301 to 305 are all acknowledged. The leader is destroyed. A holds 301 to 303. B holds 301 to 305.  
> (a) Which do you promote, and what is lost?  
> (b) What changes if B is unreachable at that moment?

> [!check]- Answer & Why  
> (a) **Promote B. Nothing is lost.** Followers receive records in order with no gaps, so the follower that is furthest ahead holds everything either one holds. Each acknowledged order reached at least one of them.  
> (b) You must choose between **waiting** for B (no writes accepted meanwhile) and **promoting A** and losing 304 and 305. The guarantee was "on at least one of A or B", never "on A".

> [!question] 4. Spiral link: partial failure  
> Copying is synchronous. A client sends a payment, gets a timeout, and a failover follows. Can the client tell from the timeout whether the payment is on the new leader? How should it retry safely?

> [!check]- Answer & Why  
> **No.** The leader may have died before the follower received the payment (absent), or after the follower saved it but before the reply arrived (present).  
> Safe retry: the client picks a unique payment ID **before the first attempt** and reuses it on every retry, and the table has a unique key on that ID. If the payment is already there, the second insert is rejected and no duplicate is created. If it is absent, the insert succeeds. A fresh ID on each attempt would defeat this.

---

### Retention Anchors

**Primitives**

- Leader: accepts writes. Follower: copies them.
- Synchronous: copy, then reply. Asynchronous: reply without waiting for the copy.
- Failover: a follower is promoted to leader.

**Causal edges**

- Reply before copy → a leader loss can erase an acknowledged write.
- Waiting for a follower → safer writes, slower replies, and stalls if it is unreachable.
- Timeout → cannot tell dead from slow → stop the old leader before promoting.
- Promoted follower lacks a record → the system has lost it.

**Refuted**

- ~~"There are followers, so my acknowledged write is safe."~~ Ask who had it when the reply was sent, and who gets promoted.
- ~~"Replicas are backups."~~ A bad write is copied faithfully.

**One-line test:** *When "saved" was sent, which disks held the write, and is the new leader one of them?*
