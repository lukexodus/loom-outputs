## Consensus as a Service: Locks and Configuration

### Advance Organizer

**Where you are.** You can now build a replicated log that keeps a state machine identical on a majority of nodes. This unit puts that machinery to work for *other* programs.

**What you bring:**

- **Lost update:** two workers read the same value, each computes a new one, and the second write erases the first.
- **Leases and fencing:** a lock that expires (a *lease*) can pass to a new holder while the old one is merely paused, so the thing being written to must reject old token numbers.
- **Fresh reads:** a node may answer from old state unless the leader first confirms it is still leader (ReadIndex, or a valid read lease).

**The problem.** You have twenty application servers, and exactly one should run the billing job. All of them should also agree on the current billing settings. You do not want to build consensus into each application.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Coordination service** | A small consensus group that other programs ask "who may act?" and "what are the current settings?" |
| **Linearizable compare-and-set lock** | A lock taken by "if it is free, make it mine", where all such requests behave as if one machine handled them one at a time, respecting real time |
| **Consensus-issued fencing token** | A number handed out with each lock grant, which only goes up, even when coordination nodes crash |

> [!question] Entry Prediction  
> A storage server rejects any request whose token is **lower than the highest token it has seen**.
>
> 1. Worker A gets the lock with token 5, reads a balance from storage, then freezes.
> 2. A's lease expires, and Worker B gets the lock with token 8.
> 3. B has not yet sent anything to storage.
> 4. A wakes up and sends its write, stamped 5.
>
> Does storage accept or reject the write? Commit to an answer and one sentence of reasoning.

> [!check]- Answer & Why  
> **It accepts.** The highest token storage has seen is 5. Issuing token 8 at the coordination service tells storage nothing.
>
> If you said "reject", you assumed storage knows who holds the lock. It only knows the tokens that have *arrived*. The model below shows when this late write does damage and how to stop it.

---

### Concrete-to-Abstract Model

#### The concrete case

A storage server holds `balance = 100`. Worker A must add 20 and Worker B must add 30, so the correct final balance is 150. A lock named `billing` should make them take turns.

The coordination service is three nodes running one replicated log. Its state machine is tiny: for each lock, it records a holder and a token.

| Log index | Committed command | Result | State after applying |
| --- | --- | --- | --- |
| 5 | `ACQUIRE(billing, A)` | granted, token **5** | holder A |
| 6 | `ACQUIRE(billing, B)` | refused | holder A |
| 7 | `EXPIRE(billing, 5)` | freed | free |
| 8 | `ACQUIRE(billing, B)` | granted, token **8** | holder B |

#### Why this lock behaves well

`ACQUIRE` is a compare-and-set: *compare* the holder with "free", and only if they match, *set* it. It is linearizable because every request gets one position in one log. If A and B ask at the same moment, the log puts one first, and every node reaches the same verdict. The client is answered only after the command is committed and applied.

Three details keep it correct:

- **Expiry is a logged command.** If each node freed the lock by its own clock, nodes would disagree. Instead, the leader times the lease with its monotonic clock and proposes `EXPIRE`.
- **`EXPIRE` and `RELEASE` name a token.** A late `EXPIRE(billing, 5)` cannot free B's lock, whose token is 8.
- **A retried `ACQUIRE` is deduplicated.** If A's reply is lost, A resends with the same session and sequence number and gets the original token back.

#### Where the token comes from

The token is the **log index of the command that granted the lock**.

| Candidate source | What goes wrong |
| --- | --- |
| Counter in the leader's memory | A new leader may restart it and repeat old numbers |
| Wall-clock time | Skew can give a later grant a smaller number |
| Consensus term number | Two grants during one term get the same number |
| **Committed log index** | Works: committed entries survive leader changes, each index holds one command, and later grants sit at higher indexes |

Real coordination services include Apache ZooKeeper, etcd, and Google's Chubby. Their operation names differ from these, so check each system's documentation for the number it offers as a token.

#### The structure

```mermaid
flowchart LR
    W[Worker A or B]
    subgraph CS[Coordination service with one replicated log]
        L[Leader]
        F1[Follower]
        F2[Follower]
        L --- F1
        L --- F2
    end
    S[(Storage holding balance and highest token)]
    W -->|1. ACQUIRE and receive a token| L
    W -->|2. every read and write carries the token| S
```

Notice the missing arrow: **storage never asks the coordination service anything.** It protects itself using only the tokens that reach it.

#### The trace that works

B's **first** contact with storage is a read that carries token 8. This raises storage's highest token *before* B relies on the value.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant C as Coordination service
    participant B as Worker B
    participant S as Storage
    A->>C: ACQUIRE billing
    C-->>A: granted, token 5
    A->>S: read with token 5
    S-->>A: 100
    Note over A: A freezes
    Note over C: lease runs out and EXPIRE 5 commits
    B->>C: ACQUIRE billing
    C-->>B: granted, token 8
    B->>S: read with token 8
    S-->>B: 100, highest token is now 8
    A->>S: write 120 with token 5
    S--xA: rejected, 5 is lower than 8
    B->>S: write 130 with token 8
    S-->>B: ok
```

A learns that its work did not happen. It can acquire the lock again, read 130, and write 150.

#### Run it

Save this as `fenced_lock.py` and run `python3 fenced_lock.py`. It models one already-replicated state machine and the storage server, with no real network or clock.

```python
class Storage:
    def __init__(self):
        self.balance = 100
        self.highest = 0      # a real server must keep this on durable storage

    def admit(self, token):
        if token < self.highest:
            return False
        self.highest = token
        return True

    def read(self, token):
        return self.balance if self.admit(token) else None

    def write(self, token, value):
        if not self.admit(token):
            return "REJECTED"
        self.balance = value
        return "ok"

class LockMachine:
    def __init__(self):
        self.index = 4        # entries 1-4 hold earlier commands
        self.holder = None
        self.token = None

    def apply(self, command, arg):   # applies one committed log entry
        self.index += 1
        if command == "ACQUIRE" and self.holder is None:
            self.holder, self.token = arg, self.index
            return self.token
        if command == "EXPIRE" and arg == self.token:
            self.holder, self.token = None, None
        return None

def run(b_read_is_fenced):
    lock, store = LockMachine(), Storage()
    a = lock.apply("ACQUIRE", "A")   # index 5
    a_saw = store.read(a)            # A reads, then freezes
    lock.apply("ACQUIRE", "B")       # index 6: refused
    lock.apply("EXPIRE", a)          # index 7
    b = lock.apply("ACQUIRE", "B")   # index 8
    b_saw = store.read(b) if b_read_is_fenced else store.balance
    a_result = store.write(a, a_saw + 20)    # A wakes
    b_result = store.write(b, b_saw + 30)
    print(b_read_is_fenced, a_result, b_result, store.balance)

run(False)
run(True)
```

Expected output:

```text
False ok ok 130
True REJECTED ok 130
```

Both runs end at 130, but they mean different things. In the first, A was told `ok` and its 20 vanished: a **lost update** despite a correct lock and a token check. In the second, A was told the truth and can retry.

#### The guarantees, stated precisely

**Safety at the lock service:** at any log position, each lock has at most one recorded holder.

**Safety at the resource:** if storage accepts request $i$ before request $j$, their tokens satisfy

$$
t_i \le t_j
$$

So once storage accepts token 8, nothing stamped below 8 gets in. This does **not** say that only one worker *believes* it holds the lock, or that only the current holder's requests are ever accepted.

**Liveness:** suppose the holder stops renewing, a majority of coordination nodes are up and connected, timing eventually behaves (partial synchrony), and some live client keeps retrying and can reach the leader. Then *some* client is eventually granted the lock. No particular client is promised a turn.

#### The same service holds configuration

Settings are small values with version numbers. Two operators both read `rate = 10, version 4`:

| Step | Command | Result |
| --- | --- | --- |
| 1 | Operator X: set `rate = 12` if version is 4 | succeeds, now version 5 |
| 2 | Operator Y: set `rate = 15` if version is 4 | refused, so Y must re-read |

The compare-and-set prevents a lost update. Readers who need the latest value need a fresh read. Even a fresh value can become old right after it arrives, so if acting on old settings is unsafe, the resource being changed must check the version too.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a fenced leader lock

**Task.** Three copies of a scheduler program are running. Only one, the *leader*, should write the job table in a database. (This application leader is separate from the consensus leader inside the coordination service.)

| Step | Design choice | Causal reason |
| --- | --- | --- |
| 1. Find the resource | The database stores `highest` beside the job table | Only the thing being changed can block a late change |
| 2. Take the lock | `ACQUIRE(sched, me)` through the log, on a 3-node service | One order decides races; one crash is tolerated |
| 3. Get the token | Log index of the grant | It rises across grants and leader changes |
| 4. Keep the lock | Lease of 10 s, `RENEW` every 3 s, confirmed by a majority | A dead holder stops renewing; a live one has several chances per lease |
| 5. Start work | Read the job table **with the token**, then write | Older tokens are shut out before the new leader relies on the data |
| 6. Stop work | Stop if 10 s pass since *sending* the last successful renewal | The coordination leader started its timer no earlier than that |

The database performs each request as one serializable transaction:

```text
write(token, new_table):
    if token < highest: reject
    highest = token
    job_table = new_table
    commit durably, then reply
```

Step 6 assumes the two clocks run at nearly the same rate. It reduces wasted work, but safety at the database does not depend on it.

**How long does takeover take?** The holder renews at time 0 s and then crashes. Normally the lease ends at 10 s, followed by the `EXPIRE` commit and a candidate's next retry.

Now suppose the coordination leader also crashes at 8 s, and a new one is elected at 10 s. The new leader does not know how much lease time has passed, so it safely restarts the full 10 s. Expiry moves to about 20 s. Takeover is slower, but the database rule is unchanged.

**What stops without a majority (two of three nodes down)?**

| Stops | Continues |
| --- | --- |
| New grants, renewals, releases, expiry | The database still accepts the newest token it has seen |
| Configuration changes | Stale reads from a surviving node, if the service permits them |
| Fresh reads (a read lease lasts only until it runs out) | Application work that needs no coordination |

The current scheduler leader cannot renew, so under step 6 it stops. It cannot tell "the majority is down" from "I alone am cut off and someone else has the lock", so it assumes the worse case.

#### Faded practice: you fill the blanks

> [!question] Complete entries ① to ⑧  
> **Coordination log**
>
| Index | Command | Result |
| --- | --- | --- |
| 20 | `ACQUIRE(sched, P1)` | ① |
| 21 | `ACQUIRE(sched, P2)` | ② |
| 22 | `EXPIRE(sched, 20)` | lock freed |
| 23 | `ACQUIRE(sched, P2)` | ③ |
| 24 | `EXPIRE(sched, 20)`, a late repeat | ④ |
>
> **Database requests, in arrival order**
>
| Request | Verdict |
| --- | --- |
| P1 reads with token 20 | accepted, highest = 20 |
| P2 reads with token 23 | ⑤ |
| P1 writes with token 20 | ⑥ |
| P2 writes with token 23 | ⑦ |
| Database restarts. It kept the job table on disk but `highest` only in memory, so `highest` is now 0 |  |
| A delayed copy of P1's write arrives, token 20 | ⑧ |

> [!check]- Answer & Why
>
> 1. Granted, token 20, because the lock was free.
> 2. Refused, because P1 holds it.
> 3. Granted, token 23, the index of this grant.
> 4. No effect. The current token is 23, so an expiry aimed at 20 does not match.
> 5. Accepted, and highest becomes 23.
> 6. Rejected, because 20 is lower than 23.
> 7. Accepted, because 23 is not lower than 23.
> 8. **Accepted, which is a safety violation.** P1's old table overwrites P2's. The database forgot what it had promised to reject.
>
> **Repair:** store `highest` durably, in the same transaction as the data, before replying. The coordination service was correct throughout; the failure was entirely at the resource.

#### Misconception 1: "A consensus-backed lock makes the whole application safe"

Consensus protects the *record of who was granted the lock*. It does not control everything a holder does.

| Gap | Concrete failure | What helps |
| --- | --- | --- |
| Resource ignores tokens | A paused worker wakes and writes anyway | The resource must check |
| Work has several steps | Holder debits one account, then crashes before crediting the other | An atomic transaction or a write-ahead log with a commit record |
| One holder's message is duplicated | An old write with the *same* token replays over a newer one | Durable request IDs |
| Effect is outside your control | A and B both email the same invoice | An ID based on the work (`invoice-42`), if the email provider deduplicates it |
| Several resources | Database A has seen token 8, database B has not | Each checks its own `highest`; the new holder presents its token to each |

If the email provider offers no deduplication, a risk of duplicate email remains. State that risk in your design.

#### Misconception 2: "Put all application data in the consensus group and it will scale"

Every write in one group passes through **one leader**, which sends it to every follower. Each node also stores the full data.

Suppose the leader can send 100 MB per second (100,000 KB), and each write is 10 KB. Considering only that network limit:

| Group size | Copies the leader sends | KB sent per write | Ceiling on writes per second |
| --- | --- | --- | --- |
| 3 | 2 | 20 | 5,000 |
| 5 | 4 | 40 | 2,500 |
| 7 | 6 | 60 | about 1,667 |

Grouping many writes into one message (*batching*) reduces overhead, but the leader must still send every byte to every follower. Extra members buy **fault tolerance**, not write capacity.

So keep the coordination service for small, important facts, such as who holds a lock and which settings are current. Keep invoices and images elsewhere.

#### When this model applies, and when it breaks

| Condition | If it does not hold |
| --- | --- |
| Resource checks the token atomically with the change | A late request can slip between check and change |
| Resource remembers `highest` durably | A restart reopens the door to old holders |
| Clients may crash or pause but follow the protocol | A faulty or hostile client can invent a huge token; fencing is not access control |
| Coordination log history is preserved | A service rebuilt from empty issues low tokens, and resources reject legitimate holders |
| Holder renews only while making progress | A stuck job whose renewal loop still runs can hold the lock forever |

---

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Causal explanation  
> A reviewer says: "Your lock is linearizable, so two workers can never both believe they hold it. Remove the database's token check." Refute this with a short trace. Then explain why the token survives a crash of the coordination leader.

> [!check]- Answer & Why  
> **Trace:** A is granted the lock, then A pauses, then the lease expires and B is granted it, then A resumes and writes.
>
> **Why linearizability does not help:** it orders operations *at the lock service*. It says nothing about the time between A receiving "granted" and A using that answer. A still believes it holds the lock, and without a check the database accepts its write.
>
> **Why the token survives:** it is the index of a committed entry. A newly elected leader must contain every committed entry, so later grants are appended after it and get higher indexes. A counter held only in the old leader's memory would have no such protection.

> [!question] 2. Hostile review of a new design  
> A team runs a 5-node coordination service. Whoever holds the lock `primary` may write order records to a separate storage server, then email the customer. Their plan:
>
> - (a) Before each write, the holder asks the nearest coordination node, "Am I still the holder?"
> - (b) The fencing token is the coordination service's current term number.
> - (c) All order records are also stored in the coordination service, "because it is consistent".
>
> Find the flaws and give your replacement design. State safety at storage, state liveness, and say what happens when 3 of the 5 coordination nodes crash. Also address the email.

> [!check]- Answer & Why  
> **(a) Two flaws.** The nearest node may be a lagging follower and give a stale answer. Even a fresh answer can expire during a pause before the write. A check by the *client* cannot replace a check by the *resource*. Make storage check the token on every request.
>
> **(b) Terms repeat.** A and then B can both be granted the lock during term 4. Both carry token 4, so A's late write passes. Use the log index of each grant.
>
> **(c) It does not scale.** One leader must send every order to four followers, and every node stores all of them. Keep only the lock and settings there.
>
> **Replacement:** acquire through the log; take the grant's index as the token; renew a lease; make the first storage read carry the token; check and durably record `highest` atomically with each change.
>
> **Safety:** the tokens of requests storage accepts never decrease in acceptance order.
>
> **Liveness:** if the holder stops renewing, at least 3 of 5 nodes are up and connected, timing eventually behaves, and a live candidate keeps trying and can reach the leader, then some candidate is eventually granted the lock.
>
> **3 of 5 crashed:** only 2 remain, short of the majority of 3. There are no grants, renewals, expiry, configuration changes, or fresh reads once any read lease ends. The holder should stop when its own lease time runs out, so order writing pauses until a majority returns. If it wrongly continues, storage still accepts its token, and no newer token can be issued during the outage.
>
> **Email:** storage fencing does not protect it. Send an ID derived from the order so the provider can reject duplicates. If the provider cannot, say plainly that duplicate emails remain possible.

If you missed (a) or (b), rerun the script and change one line at a time until you can predict each output.

---

### Retention Anchors

**Core primitives**

- **Coordination service:** a small replicated state machine for "who may act" and "which settings".
- **Lock:** compare-and-set through one log, with a lease.
- **Token:** the log index of the grant.

**Causal chain**

One log orders requests → one recorded holder → each grant gets a higher token → the holder presents it before relying on data → the resource rejects anything older.

**Boundaries to recite**

- A lock grant is information that can become old. The resource does the enforcing.
- Fencing blocks older holders once a newer token has **arrived**. It does not make several steps atomic or remove duplicates.
- No majority means no new decisions.
- More members in one group tolerate more crashes but do not add write capacity.

**Design sentence:** *"Storage never accepts a token lower than one it has accepted; with a connected majority and eventually timely messages, an abandoned lock is eventually regranted; without a majority, nothing is granted or renewed."*

**Next:** what to do when the data is too much for one group.
