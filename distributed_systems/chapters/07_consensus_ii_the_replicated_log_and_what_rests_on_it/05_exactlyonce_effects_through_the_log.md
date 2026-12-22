## Exactly-Once Effects Through the Log

### Advance Organizer

**Goal.** By the end you can trace a leader crash that happens after a command commits but before the client hears back. You can also write the **apply step** that stops the retried command from taking effect twice on any replica. To **apply** an entry means to feed a committed log entry to the state machine, which then changes its state.

**What you are building on** (one sentence each):

- **Retries Without Double Effects:** a client that hears nothing must retry, and a server stays safe by remembering request IDs durably and not redoing finished work.
- **Proving Committed Entries Survive:** once an entry is committed in Raft, every later leader has it in its log.
- **Deterministic state machines:** replicas that start in the same state and apply the same commands in the same order end in the same state.

**When this procedure applies.** Use it when clients send commands to a replicated log, retry on timeout, and at least one command is **not idempotent** (doing it twice differs from doing it once). "Add 50 to Alice's balance" is such a command.

---

> [!question] Entry Prediction  
> Three servers run Raft, and S1 is leader. Alice's balance is 100. A client asks S1 to deposit 50. S1 replicates the entry, commits it, applies it, and then **crashes before replying**. The client times out and sends the same deposit to the new leader, S2. S2 follows every Raft rule you have learned, and applies every committed entry.
>
> What is Alice's final balance: 100, 150, or 200? Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **200.** The first deposit is committed, so S2 has it in its log and will keep it. The retry looks to S2 like a new command, so S2 appends it as a second entry. Both entries commit, and both are applied.
>
> Every replica agrees on 200. Raft did its job, which is to make replicas agree on the log. It does not know that two entries came from one intention.

---

### Conceptual Why + Worked Example

#### Why the client must retry, and why that is dangerous

The client sent a deposit and got silence. At least three different histories produce that silence.

| What really happened | Is the deposit in the surviving log? | What the client sees |
| --- | --- | --- |
| Request lost before reaching S1 | No | Timeout |
| S1 appended it, then crashed before any follower got it | No | Timeout |
| S1 committed it, then crashed before replying | **Yes** | Timeout |

These are **indistinguishable executions** to the client. If it gives up, the deposit may never happen. If it retries, the deposit may be logged twice. So the client retries, and the servers must recognise the retry.

#### Two new ideas

**Client session and sequence number.** Each client gets a unique ID, such as `c7`, and numbers its requests 1, 2, 3, and so on. A **retry reuses the same number**. A new request gets the next number. The client's **session** is what the state machine remembers about that client: the last number it executed and the result it produced.

For now, assume each client has **only one request waiting for a reply at a time**.

**Deduplication inside the state machine.** The check "have I already done this?" is part of the apply step. The session table is part of the replicated state, next to the account balances.

#### The procedure

| Step | Who | Action | Why |
| --- | --- | --- | --- |
| 1 | Client | Attach `(client ID, sequence number)` to the command. On timeout, resend with the **same** pair. | The identity must be chosen by the only party that knows "this is the same intention". |
| 2 | Leader | Put the pair **inside the log entry**, along with the command. | Whatever is in the log reaches every replica and survives leader changes. |
| 3 | Every replica | When applying, compare the number with the session. Execute only if it is newer. | All replicas see the same entries in the same order, so all make the same skip decision. |
| 4 | Every replica | Record the number **and result** in the same step as the effect. | A retry needs the original answer, and effect and memory must never disagree. |
| 5 | Leader | Reply with whatever the apply step returns. | A first attempt and a retry get the same answer. |

#### The apply step

```python
def execute(accounts, op):
    kind, name, amount = op
    if kind == "open":
        accounts[name] = amount
    elif kind == "deposit":
        accounts[name] += amount
    return accounts[name]

def apply_naive(state, entry):
    return execute(state["accounts"], entry["op"])

def apply_once(state, entry):
    cid, seq = entry["client"], entry["seq"]
    last_seq, saved = state["sessions"].get(cid, (0, None))
    if seq < last_seq:      # old delayed copy: client has already moved on
        return "stale"
    if seq == last_seq:     # retry: change nothing, repeat the answer
        return saved
    result = execute(state["accounts"], entry["op"])   # first time
    state["sessions"][cid] = (seq, result)             # remember it
    return result

log = [
  {"client": "admin", "seq": 1, "op": ("open", "alice", 100)},   # index 1, term 1
  {"client": "c7",    "seq": 1, "op": ("deposit", "alice", 50)}, # index 2, term 1
  {"client": "c7",    "seq": 1, "op": ("deposit", "alice", 50)}, # index 3, term 2 (retry)
]

for apply in (apply_naive, apply_once):
    state = {"accounts": {}, "sessions": {}}
    replies = [apply(state, entry) for entry in log]
    print(apply.__name__, replies, state["accounts"])
```

Save this as `once.py` and run `python3 once.py`. The expected output is:

```plaintext
apply_naive [100, 150, 200] {'alice': 200}
apply_once [100, 150, 150] {'alice': 150}
```

The script does not simulate Raft. It takes the log that the crash leaves behind and shows what each apply step does with it.

#### The full crash trace

```mermaid
sequenceDiagram
    participant C as Client c7
    participant S1
    participant S2
    participant S3
    Note over S1: leader, term 1
    C->>S1: deposit 50, seq 1
    S1->>S2: store entry at index 2
    S1->>S3: store entry at index 2
    S2-->>S1: stored
    S3-->>S1: stored
    Note over S1: commit index 2, apply, alice = 150
    Note over S1: CRASH before reply
    Note over S2,S3: both hold index 2 but have not heard it committed
    S2->>S3: RequestVote, term 2
    S3-->>S2: vote granted
    Note over C: timeout, outcome unknown
    C->>S2: retry deposit 50, seq 1
    S2->>S3: store entry at index 3, term 2
    S3-->>S2: stored
    Note over S2: commit index 3
    Note over S2: apply index 2, execute, alice = 150
    Note over S2: apply index 3, duplicate, skip
    S2-->>C: result 150
```

Now follow S2's state one step at a time.

| Moment on S2 | Log indexes | Commit index | `sessions["c7"]` | Alice |
| --- | --- | --- | --- | --- |
| Wins election | 1, 2 | 1 | none | 100 |
| Appends the retry | 1, 2, 3 | 1 | none | 100 |
| S3 stores index 3 | 1, 2, 3 | 3 | none | 100 |
| Applies index 2 | 1, 2, 3 | 3 | (1, 150) | 150 |
| Applies index 3 | 1, 2, 3 | 3 | (1, 150) | 150 |

**Why each turn happens:**

1. **S3 votes for S2** because S2's last entry (term 1, index 2) is at least as up to date as S3's own.
2. **S2 does not immediately commit index 2.** The current-term commit rule forbids committing a term-1 entry by counting copies.
3. **The retry creates a term-2 entry.** Once a majority stores index 3, it commits, and index 2 commits indirectly with it.
4. **Index 2 executes and index 3 is skipped.** The log holds the request twice, but the balance changes once.

When S1 restarts, its in-memory balances and sessions are gone, while its log is still on disk. It learns the commit index from S2 and replays indexes 1 to 3 through `apply_once`. It rebuilds both the balance (150) and the session table.

If instead the original entry had never reached a follower, S2 would not have it. The retry would then be the first copy and would execute once. **The client and the apply code behave the same in both cases.**

---

#### Two misconceptions, refuted

**"Raft executes every client command exactly once automatically."** Raft orders **log entries**. In the trace above, one client request became two committed entries. State machine safety still holds, because no two replicas apply different entries at the same index. It says nothing about two indexes holding the same request.

**"The deduplication table only needs to exist on the current leader."** Any follower can become the next leader. Consider two broken designs:

| Broken design | What goes wrong |
| --- | --- |
| Only the leader keeps a table | S2 wins the election with an empty table and executes the retry again. |
| Only the leader checks, and followers apply everything | The old leader has 150 and followers have 200. The replicas have **diverged**. |

A leader may use its copy of the table as a shortcut: if the request was **already applied**, reply with the saved result without appending. This is safe because applied entries are committed. Otherwise, append the retry and let the apply step decide.

#### What has been guaranteed

- **Safety property:** for each pair $(c, n)$ of client and sequence number, at most one applied entry changes the accounts. After the first execution, the stored number for $c$ is at least $n$, and it never decreases. Every later copy therefore takes a skip branch.
- **Liveness property:** the request eventually executes and the client gets an answer, **provided that** the client keeps retrying, a majority stays up and connected, and timing eventually behaves well enough to keep a leader.

"Exactly-once **effect**" means retries (at least once) combined with deduplicated application (at most one effect). Messages and log entries may still be duplicated.

---

### Faded Example

A booking service hands out seat numbers. Each executed request takes the next seat and returns its number.

```python
def apply(state, entry):
    cid, seq = entry["client"], entry["seq"]
    last_seq, saved = state["sessions"].get(cid, (0, None))
    if seq < last_seq:
        return "stale"
    if seq == last_seq:
        return ________                      # (A)
    result = state["next_seat"]
    state["next_seat"] = result + 1
    state["sessions"][cid] = ________        # (B)
    return result
```

The starting state is `next_seat = 12` and `sessions = {"c1": (2, 11)}`. Three committed entries arrive.

| Index | Entry | Reply | `next_seat` afterwards |
| --- | --- | --- | --- |
| 5 | c1, seq 3 | (C) | (C) |
| 6 | c2, seq 1 | (D) | (D) |
| 7 | c1, seq 3 (retry) | (E) | (E) |

> [!question] Fill in (A) to (E)  
> Also explain why line (A) cannot be computed from the current value of `next_seat`.

> [!check]- Answer & Why  
> **(A)** `saved` **(B)** `(seq, result)`
>
| Index | Reply | `next_seat` afterwards |
| --- | --- | --- |
| 5 | 12 | 13 |
| 6 | 13 | 14 |
| 7 | 12 | 14 |
>
> **Why (A):** other clients' commands run between the original and the retry. At index 7, `next_seat - 1` is 13, which is c2's seat. Returning it would give two people the same seat, even though no extra seat was taken. Only the **saved result** is the answer to c1's request.
>
> **Why (B):** the number says whether to skip, and the result says what to reply. You need both.

---

### Boundary Conditions & Failure Modes

#### 1. One client, several requests in flight

"In flight" means sent but not yet answered. Suppose c7 sends seq 5 and seq 6 together. Seq 5 is lost and seq 6 is applied. The session now says 6. When c7 retries seq 5, the code returns `"stale"`, and **that deposit never happens**.

To fix this, allow one request at a time per session, or give each parallel worker its own session. A more elaborate option is to store results for several numbers, and discard one only after the client confirms it received the reply.

#### 2. The client forgets who it is

- If a restarted client takes a **new ID** and resends an unfinished deposit, it can execute twice.
- If it keeps the old ID but **restarts numbering** at 1, new requests are mistaken for old ones.

To survive client crashes, the client must save its ID, number, and unfinished request durably **before sending**.

#### 3. Removing old sessions

The table grows as clients come and go. If replicas delete sessions using their **own clocks**, one may skip an entry that another executes, and they diverge. The decision to delete must come through the log, so that all replicas delete at the same point.

After deletion, a very late retry must not look like a new client. The usual design creates sessions through a logged "register" command and **rejects** requests from unknown sessions. The sample code, which treats an unknown client as new, is correct only if sessions are never deleted. (Ongaro's Raft dissertation, section 6.3, describes client sessions.)

#### 4. Saving state to disk

A server might save its state so that it need not replay the whole log after a restart. Balances, sessions, and the last applied index must then be saved in **one atomic write**, as with a transaction commit record.

For example, if the session reaches disk but the new balance does not, replay skips the deposit as a duplicate. The money is lost on that replica.

#### 5. Effects outside the state machine

The session table protects only the replicated state. Sending an email or charging a card from inside `apply` is **not** protected: every replica would do it, and replay would do it again. The second exit problem explores this.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Find the bug and defend your fix  
> A teammate adds withdrawals. A withdrawal is refused if the balance is too low.
>
> 
>
```python
def apply(state, entry):
    cid, seq, amount = entry["client"], entry["seq"], entry["amount"]
    last_seq, saved = state["sessions"].get(cid, (0, None))
    if seq < last_seq:
        return "stale"
    if seq == last_seq:
        return saved
    if state["balance"] < amount:
        return "refused"
    state["balance"] -= amount
    state["sessions"][cid] = (seq, "ok")
    return "ok"
```
>
> (a) Give a counterexample trace starting from a balance of 30. Include the server events that lead to two log entries for one request.  
> (b) Rewrite the faulty part.  
> (c) A reviewer says, "Replicas apply the same log, so they all agree. There is no bug." Answer the reviewer.

> [!check]- Answer & Why  
> **(a)**
>
> 1. c1 sends seq 4, "withdraw 50". The leader commits and applies it at balance 30. It returns `"refused"` and records nothing. The leader crashes before the reply arrives.
> 2. c2 deposits 100 through the new leader (assume its deposit code works correctly). The balance is 130.
> 3. c1 times out and retries seq 4. The new leader appends it.
> 4. The session still shows an older number, so the retry counts as new. The withdrawal **succeeds**, and the balance is 80.
>
> One request has been evaluated twice with two different outcomes.
>
> **(b)** A refusal is a result, so record it too.
>
> 
>
```python
    if state["balance"] < amount:
        result = "refused"
    else:
        state["balance"] -= amount
        result = "ok"
    state["sessions"][cid] = (seq, result)
    return result
```
>
> **(c)** Agreement is not correctness. All replicas do reach 80, so they satisfy state machine safety. The violated property is that each request is **decided once**. A client may already have been told "refused" (for example, if only a later duplicate's reply was lost), or may have acted on that expectation. The same request must never be decided again.

> [!question] Problem 2 (transfer): The invoice email  
> A replicated order system adds this to its apply step:
>
> 
>
```python
if i_am_leader:
    email_service.send(invoice)
```
>
> The session table is implemented correctly.  
> (a) Show one crash trace that sends **two** emails and another that sends **none**.  
> (b) Propose a better design, and state exactly what it cannot guarantee without help from the email service.

> [!check]- Answer & Why  
> **(a) Two emails:** S1 commits and applies the order, sends the email, then crashes. S2 has not yet heard that the entry committed. S2 becomes leader, commits an entry of its own term (which commits the order indirectly), applies the order, and sends again. The session table cannot help, because S2 is applying that log entry for the first time in its own state.
>
> **No email:** S1 commits the order, a follower S2 learns the commit index and applies it while `i_am_leader` is false, then S1 crashes before applying and sending. S2 becomes leader but will not apply that entry again. Nobody sends.
>
> **(b)** Keep the external call out of `apply`.
>
> 1. `apply` adds the invoice to a **pending list** in replicated state.
> 2. Whoever is currently leader sends every pending invoice.
> 3. After the service confirms, the leader logs a "sent" command, and applying it removes the invoice from the list.
>
> The list survives leader changes, so invoices are not forgotten, as long as a working leader eventually exists and the service eventually responds. A leader can still crash after sending and before "sent" commits, so the next leader sends again. This is **at-least-once**.
>
> To get one effect, send a stable request ID, such as the order's `(client ID, sequence number)`, and have the email service deduplicate it durably. If the service cannot do that, your design alone cannot promise exactly one email.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "The client retries on timeout" | Where is the request's identity, and is it inside the log entry? |
| "We deduplicate at the leader" | What does the next leader know? |
| "Raft guarantees exactly-once" | Can one request occupy two log indexes? |
| A network call inside `apply` | What happens on every replica, on replay, and on leader change? |

**Invariants**

- The session table is a function of the applied log, exactly like the balances.
- For each client, the stored sequence number never decreases.
- Effect, sequence number, and result change together.

**Error traps**

- Forgetting to save refusals and errors.
- Recomputing a reply instead of returning the saved one.
- Giving a retry a new sequence number.
- Sending several requests at once from one session that stores only the latest number.
- Deleting sessions based on each replica's local clock.

**One sentence to keep:** the client names the request, the log carries the name, and every replica checks the name when it applies.

**Next:** this unit made writes safe to retry. The next one, Serving Fresh Reads, deals with keeping reads from returning stale data.
