## Append to a Chain under Concurrency

### Advance Organizer

**Goal.** Let many program instances record audit events at the same moment without splitting the hash chain, and choose how soon each event must be sealed into it.

**What you need from earlier.**

- Row locks and lock order (ch03.it02): `SELECT ... FOR UPDATE` makes other lockers of that row wait until you commit or roll back, and taking locks in one consistent order prevents deadlock.
- Transactional outbox (ch06.it01): you record a row in the same commit as the business change, and a separate process handles it afterwards.
- External anchors (ch08.it03): a copy of the latest chain hash, kept outside your control, lets a verifier detect rewritten or cut-off history.

**When this applies.** Use this procedure whenever more than one process, thread or server can add to the same hash chain, such as refunds, payouts, manual overrides and webhook handlers.

Three words used throughout:

- The **head** is the newest link in the chain, meaning its position number and hash.
- A **fork** is two records that both name the same previous hash.
- An event is **sealed** once a chain hash covers its content.

> [!question] Entry Prediction  
> Two servers run this at the same moment at `READ COMMITTED`. One records a refund and the other a payout. The newest row has `id = 41` and hash `h41`. The `id` column is filled by a **database sequence**, a counter that hands out the next number on request.
>
> 
>
```sql
BEGIN;
SELECT hash FROM audit_log ORDER BY id DESC LIMIT 1;
-- the program computes new_hash from that hash plus the event
INSERT INTO audit_log (prev_hash, hash, body) VALUES (...);
COMMIT;
```
>
> 1. What `prev_hash` does each new row get?
> 2. Does wrapping the steps in a transaction prevent a problem?
> 3. If a later insert takes `id = 44` and rolls back, what `id` does the next insert get?

> [!check]- Answer & Why
>
> 1. Both can get `h41`. Each reads before the other has committed, so the chain forks.
> 2. No. A transaction makes *your own* writes all-or-nothing (atomicity). It does not stop another transaction from reading the same head.
> 3. Normally `45`. A sequence does not take numbers back on rollback, so `44` stays unused.

### Conceptual Why + Worked Example

#### The failure, step by step

```mermaid
sequenceDiagram
    participant A as Server A refund
    participant DB as Database
    participant B as Server B payout
    A->>DB: Read newest hash
    DB-->>A: h41
    B->>DB: Read newest hash
    DB-->>B: h41
    A->>DB: Insert id 42 with prev h41, commit
    B->>DB: Insert id 43 with prev h41, commit
    Note over DB: Fork. Rows 42 and 43 both follow 41
```

This is the **check-then-act gap** again: the program reads a fact ("41 is newest"), then acts on it after it may have stopped being true. It resembles write skew (ch03.it04), where each transaction writes a *separate new row* while both break one *shared rule*. Here the rule is "each link has exactly one successor".

A fork does real damage even with no attacker. An independent verifier sees row 43 fail to link to row 42, which looks just like tampering. Your own traffic produces false alarms, and people learn to ignore them.

#### Why a sequence cannot be the chain position

It is tempting to think sequence numbers have no holes and follow commit order. Neither is true.

| Time | Transaction X | Transaction Y | What a reader sees |
| --- | --- | --- | --- |
| 1 | takes `id = 50` |  | nothing new |
| 2 |  | takes `id = 51` | nothing new |
| 3 |  | commits | **51, but no 50** |
| 4a | commits later |  | 50 appears *after* 51 |
| 4b | or rolls back |  | 50 never appears |

The number is assigned when it is requested, not at commit. A hole may therefore mean "still running", "rolled back" or "deleted", and you cannot tell which from the number.

#### The fix: a serialized chain head

A **serialized chain head** is one database row holding the newest position and hash. Every writer must lock that row before adding a link, so writers take turns ("serialized"). This is the earlier technique of forcing contenders through one shared row.

```sql
CREATE TABLE audit_head (
  chain_id      text   PRIMARY KEY,
  last_position bigint NOT NULL,
  last_hash     text   NOT NULL
);
-- The fixed starting value: position 0 and 64 zeros
INSERT INTO audit_head VALUES ('main', 0, repeat('0', 64));

CREATE TABLE audit_log (
  chain_id  text   NOT NULL,
  chain_pos bigint NOT NULL CHECK (chain_pos >= 1),
  prev_hash text   NOT NULL,
  hash      text   NOT NULL,
  body      text   NOT NULL,          -- canonical JSON of the event
  PRIMARY KEY (chain_id, chain_pos),  -- one record per position
  UNIQUE (chain_id, prev_hash)        -- one successor per link: no forks
);
```

The two uniqueness rules are a backstop. If some code path skips the lock and tries to fork, the database rejects the insert.

#### Worked example: record a refund and its audit event

```python
import hashlib, json

def canonical_text(obj):
    return json.dumps(obj, sort_keys=True, separators=(",", ":"),
                      ensure_ascii=False)

def sha256_hex(obj):
    return hashlib.sha256(canonical_text(obj).encode("utf-8")).hexdigest()

def link_hash(chain_id, chain_pos, prev_hash, body):
    return sha256_hex({"chain_id": chain_id, "chain_pos": chain_pos,
                       "prev_hash": prev_hash, "body": body})

def append_audit(cur, chain_id, event):
    # Step 1: lock the head and read it
    cur.execute("SELECT last_position, last_hash FROM audit_head "
                "WHERE chain_id = %s FOR UPDATE", (chain_id,))
    last_pos, last_hash = cur.fetchone()
    # Step 2: build the next link from what was read under the lock
    pos = last_pos + 1
    body = canonical_text(event)
    new_hash = link_hash(chain_id, pos, last_hash, body)
    # Step 3: add the record
    cur.execute("INSERT INTO audit_log "
                "(chain_id, chain_pos, prev_hash, hash, body) "
                "VALUES (%s, %s, %s, %s, %s)",
                (chain_id, pos, last_hash, new_hash, body))
    # Step 4: move the head
    cur.execute("UPDATE audit_head SET last_position = %s, last_hash = %s "
                "WHERE chain_id = %s", (pos, new_hash, chain_id))

# The caller: one transaction for the money and its evidence
with conn.transaction(), conn.cursor() as cur:
    post_refund(cur, refund)   # your ledger posting function
    append_audit(cur, "main", {
        "actor": "agent:17", "action": "refund.post",
        "time": "2026-12-27T09:15:00Z", "reason": "duplicate order",
        "correlation_id": "c-8812",
        "amount_minor": 2500, "currency": "PHP"})
```

| Step | Why it is there |
| --- | --- |
| Lock first, then read | The value you read cannot change before you commit. |
| Position is `last_pos + 1` | The counter is ordinary row data, so a rollback undoes it and leaves no hole. |
| Previous hash goes inside the hashed object | Each link commits to its predecessor, its position and its content. |
| Same transaction as the refund | You cannot get money without evidence, or evidence without money. |
| Append is called **last** | The head lock is held briefly, and every writer takes it after its account locks, which keeps lock order consistent. |

The amount is an integer in minor units with its currency code. A binary floating-point number has no place in money or in evidence about money.

#### Trace: the same two servers, now safe

| Time | Server A | Server B | Committed head |
| --- | --- | --- | --- |
| 1 | locks head, reads (41, h41) |  | (41, h41) |
| 2 |  | asks for the lock, **waits** | (41, h41) |
| 3 | inserts 42, moves head, commits | waiting | (42, h42) |
| 4 |  | gets lock, reads **(42, h42)** | (42, h42) |
| 5 |  | inserts 43 with prev `h42`, commits | (43, h43) |

At step 4, PostgreSQL at `READ COMMITTED` hands B the newest committed version of the locked row. If A had rolled back, B would read (41, h41) and use position 42. For one chain, positions now follow commit order.

#### Gap detection

**Gap detection** means checking that chain positions run 1, 2, 3, … with nothing missing. It works here because positions come from the head row, so normal operation cannot leave a hole. A hole is therefore a real finding.

```python
def verify(chain_id, rows, anchor_pos, anchor_hash):
    # rows: (chain_pos, prev_hash, hash, body), ordered by chain_pos
    expected_pos, expected_prev = 1, "0" * 64
    anchor_seen = False
    for pos, prev_hash, stored_hash, body in rows:
        if pos != expected_pos:
            return f"GAP: expected {expected_pos}, found {pos}"
        if prev_hash != expected_prev:
            return f"BROKEN LINK at {pos}"
        if stored_hash != link_hash(chain_id, pos, prev_hash, body):
            return f"ALTERED at {pos}"
        if pos == anchor_pos:
            if stored_hash != anchor_hash:
                return f"ANCHOR MISMATCH at {pos}"
            anchor_seen = True
        expected_pos, expected_prev = pos + 1, stored_hash
    return "OK" if anchor_seen else "TRUNCATED: anchored position missing"
```

Gap detection finds holes in the middle. It cannot see that the newest rows were removed, because what remains still counts 1, 2, 3. The anchor check covers that, up to the anchored position.

#### The price, and the alternative: batched chaining

The head lock lasts until commit finishes, so one chain accepts one append at a time. If each turn takes 4 ms (an illustrative figure, so measure your own), the ceiling is about $1000 / 4 = 250$ appends per second. Adding servers only lengthens the queue.

**Batched chaining** removes the queue from writers. They insert *unsealed* events and never touch the head. A single background process, the **sealer**, periodically groups those events and adds one chain link per group.

```mermaid
flowchart LR
    W1[Writer 1] --> E[(Unsealed events)]
    W2[Writer 2] --> E
    W3[Writer 3] --> E
    E --> S[Sealer locks head then picks events]
    S --> B1[Batch 1]
    B1 --> B2[Batch 2]
    B2 --> B3[Batch 3]
    B3 -.-> X[External anchor]
```

```sql
INSERT INTO audit_head VALUES ('batched', 0, repeat('0', 64));

CREATE TABLE audit_event (
  event_id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, -- a label only
  body        text NOT NULL,
  recorded_at timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE audit_batch (
  batch_no    bigint PRIMARY KEY CHECK (batch_no >= 1),  -- chain position
  prev_hash   text NOT NULL UNIQUE,
  hash        text NOT NULL,
  event_count integer NOT NULL CHECK (event_count >= 1)
);
CREATE TABLE audit_batch_member (
  event_id bigint PRIMARY KEY REFERENCES audit_event,  -- sealed at most once
  batch_no bigint NOT NULL REFERENCES audit_batch,
  slot     integer NOT NULL CHECK (slot >= 1),         -- order inside batch
  UNIQUE (batch_no, slot)
);
```

Writers run one `INSERT INTO audit_event` inside their business transaction. The sealer does the rest.

```python
def seal_batch(conn, limit):
    with conn.transaction(), conn.cursor() as cur:
        # 1. Lock the head BEFORE choosing events
        cur.execute("SELECT last_position, last_hash FROM audit_head "
                    "WHERE chain_id = 'batched' FOR UPDATE")
        last_no, last_hash = cur.fetchone()
        # 2. Choose every event that has no membership row yet
        cur.execute(
            "SELECT e.event_id, e.body FROM audit_event e "
            "WHERE NOT EXISTS (SELECT 1 FROM audit_batch_member m "
            "                  WHERE m.event_id = e.event_id) "
            "ORDER BY e.event_id LIMIT %s", (limit,))
        events = cur.fetchall()
        if not events:
            return 0
        # 3. One hash covers the whole group, in a recorded order
        batch_no = last_no + 1
        new_hash = sha256_hex({"batch_no": batch_no, "prev_hash": last_hash,
                               "events": [[i, b] for i, b in events]})
        cur.execute("INSERT INTO audit_batch VALUES (%s, %s, %s, %s)",
                    (batch_no, last_hash, new_hash, len(events)))
        for slot, (event_id, _) in enumerate(events, start=1):
            cur.execute("INSERT INTO audit_batch_member VALUES (%s, %s, %s)",
                        (event_id, batch_no, slot))
        cur.execute("UPDATE audit_head SET last_position = %s, last_hash = %s "
                    "WHERE chain_id = 'batched'", (batch_no, new_hash))
        return len(events)
```

One sealer is the plan, but restarts can leave two running. The head lock makes the second wait, and its event query then runs after the first has committed.

#### The trap inside batching

A tempting shortcut is to remember a **high-water mark**, the largest `event_id` already sealed, and select `event_id > mark`. Replay the sequence table above. Event 51 commits and is sealed, so the mark becomes 51. Event 50 commits afterwards and is never selected. It stays unsealed with no error at all.

Ask instead **"which events are not yet sealed?"**, as the `NOT EXISTS` query does. For the same reason, run gap detection on `batch_no` and `slot`, never on `event_id`. A verifier also checks that each batch has exactly `event_count` members and recomputes its hash.

#### Choosing between them

| Question | Serialized chain head | Batched chaining |
| --- | --- | --- |
| When is an event sealed? | At its own commit | At a later sealer run |
| Do writers wait for each other on the chain? | Yes | No |
| What limits the rate? | Time each writer holds the head | Sealer speed |
| Can an unsealed event vanish without a trace? | There are no unsealed events | Yes, until sealed |
| If sealing code fails | The business transaction fails | Business continues, backlog grows |

### Faded Example

You can also use the optimistic method from ch03.it03: read without locking, then write only if the head is unchanged. Fill in blanks (1) to (5).

> [!question] Complete the compare-and-swap append
>
> 
>
```python
def append_optimistic(cur, chain_id, event):
    cur.execute("SELECT last_position, last_hash FROM audit_head "
                "WHERE chain_id = %s", (chain_id,))
    last_pos, last_hash = cur.fetchone()
    pos = ____                                          # (1)
    body = canonical_text(event)
    new_hash = link_hash(chain_id, pos, ____, body)     # (2)
    cur.execute("UPDATE audit_head SET last_position = %s, last_hash = %s "
                "WHERE chain_id = %s AND ____",         # (3)
                (pos, new_hash, chain_id, last_pos))
    if cur.rowcount != ____:                            # (4)
        ____                                            # (5)
    cur.execute("INSERT INTO audit_log "
                "(chain_id, chain_pos, prev_hash, hash, body) "
                "VALUES (%s, %s, %s, %s, %s)",
                (chain_id, pos, last_hash, new_hash, body))
```
>
> Then explain what happens to server B's `UPDATE` if A has updated the head but not yet committed.

> [!check]- Answer & Why
>
> 1. `last_pos + 1`, because the position still comes from the head and not from a sequence.
> 2. `last_hash`, because the new link must name the head you read.
> 3. `last_position = %s`, which makes the write conditional on the head not having moved.
> 4. `1`, since the rows-affected count is the decision result.
> 5. `raise HeadMoved()`, with `HeadMoved` an exception you define. The caller rolls back and reruns the **whole** transaction with a bounded retry count, backoff and jitter. That transaction must be free of external side effects.
>
> B's `UPDATE` waits on A's row lock. After A commits, B rechecks the condition against the new row, matches zero rows and retries. If A rolls back, B's update succeeds.
>
> "Optimistic" does not mean "no waiting". The row is still locked from `UPDATE` to commit. Under heavy contention this version also wastes work on retries, so the plain lock is usually the better choice for a busy head.

### Boundary Conditions & Failure Modes

#### Locking and isolation

- Locking the newest *log* row with `ORDER BY chain_pos DESC LIMIT 1 FOR UPDATE` is not enough. At `READ COMMITTED`, a waiter can still receive the old row and miss the newly inserted one. The uniqueness rules would then reject its insert.
- At `REPEATABLE READ` or `SERIALIZABLE`, PostgreSQL does not hand a waiter the newer head. It raises a serialization failure, so you must rerun the transaction.
- Taking the head lock early, or calling a payment provider while holding it, stalls every writer. It can also create deadlocks. A 400 ms call under the lock caps the chain at about $1000 / 400 = 2.5$ appends per second.

#### What the chain cannot prove

- Sealed is not the same as anchored. Someone with full database access can rewrite links and the head consistently until an external anchor covers them. The exposed time is the wait for sealing plus the wait for anchoring.
- A chain shows that recorded events were not changed. It does not show that every action was recorded. Check completeness separately, for example by querying for journal entries that have no audit event.
- A stopped sealer raises no business errors. Alert on the age of the oldest unsealed event, with a threshold suited to your sealing interval.

#### Scaling further

You can split events into several chains, each with its own `chain_id` and head, so writers on different chains do not queue for each other. The cost is that there is no proven order *between* chains. Each chain needs its own anchor, and the verifier needs the expected list of chains so that a missing one is noticed.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Review a sealer and its auditor  
> A colleague's sealer selects unsealed events first and locks the head second. Two copies of it are running. The tables are the ones above.
>
> 1. What can go wrong, and what is the fix?
> 2. The auditor reports, "`event_id` 5005 is missing, so someone deleted it." Is that justified?
> 3. The batch numbers read 1, 2, 3, 5. What do you conclude?
> 4. The batch numbers read 1, 2, 3, but last night's anchor names batch 5. What do you conclude?

> [!check]- Answer & Why
>
> 1. Both copies can select the same events. The second waits for the lock, then tries to seal its stale list. The primary key on `audit_batch_member.event_id` rejects this and rolls its batch back. Without that key, events would be sealed twice. Lock the head first, then select.
> 2. No. `event_id` comes from a sequence, so a rollback leaves a normal hole. The hole alone proves neither deletion nor innocence.
> 3. Batch 4 is missing. Batch numbers come from the head inside the sealing transaction, so failures cannot skip one. Treat it as removal or corruption and investigate.
> 4. History was cut off or replaced. Gap detection passes, and only the anchor exposes it.

> [!question] Problem 2: A new case  
> A ride-hailing platform moves money among riders, drivers and itself.
>
> - Staff make about 2 manual fare overrides per minute. Each must be sealed the moment it commits.
> - The payment provider's webhooks arrive at 900 per second at peak, sometimes twice. Sealing within a few seconds is acceptable.
> - A turn on a serialized head takes 4 ms. A colleague proposes running the sealer every 2 seconds with `limit=1000`.
>
> Design the chaining, check the colleague's numbers, and say where each audit insert goes.

> [!check]- Answer & Why  
> **Two chains.** Overrides use a serialized chain head, because they need sealing at commit and their rate is tiny. Webhook events use batched chaining. A serialized head would need $900 \times 4 = 3600$ ms of turns every second, far more than the 1000 ms available.
>
> **The proposed sealer is too slow.** It handles at most $1000 / 2 = 500$ events per second, so the backlog grows by $900 - 500 = 400$ per second, or 24,000 per minute. It needs at least $900 \times 2 = 1800$ per run, with headroom. Raise the limit, for example to 3000, or keep sealing without pausing while a run returns a full batch. Then measure that it keeps up.
>
> **Placement.** For an override, one transaction locks the accounts in the agreed order, posts the journal entry, and calls `append_audit` last. For a webhook, one transaction claims the provider event ID in the inbox, applies the state transition and posting, and inserts the unsealed event. A duplicate delivery fails the claim, so it moves no money and records no second effect.
>
> **Anchoring and checks.** Anchor both chains. An override is sealed at commit but stays rewritable by a database administrator until anchored, so anchor right after each override if that risk matters. Alert on old unsealed events, and verify both chains for gaps, links, hashes and anchors.

### Retention Anchors

**Decision triggers**

- If more than one writer can append, there must be one shared head that they lock or conditionally update.
- If an event must be sealed at its own commit and the rate fits the ceiling, use the serialized head.
- If writers would queue too long and a delay is acceptable, use batched chaining and state the delay.

**Invariants**

- Each link has at most one successor.
- Chain positions run from 1 to the head with no gaps.
- Each batched event is sealed at most once, and eventually exactly once while the sealer is healthy.
- Every anchored position still holds the anchored hash.

**Error traps**

- "Each writer can just read the newest row and append." This forks the chain.
- "Sequence numbers have no gaps and follow commit order." They guarantee neither.
- "Seal everything above the last ID I sealed." This silently skips late commits.
- "No gaps means nothing was deleted." Removal of the newest records needs an anchor to detect.
