## Retry Discipline: Backoff, Jitter and Escalation

### Advance Organizer

**Goal.** You will schedule retries for an external payment call so that they don't overload the provider. When the retries run out, you will set the item aside visibly, without guessing what happened to the money.

**What you already have**

- **Idempotency keys on outbound calls (ch04.it02):** you send the same key every time you repeat one business intent, so a provider that honors the key acts on it only once.
- **The recovery sweeper (ch04.it06):** a scheduled job finds work that is still unresolved, for example because a webhook never arrived, and asks the provider about it.

**When this procedure applies.** Recall *Three Outcomes, Not Two* (ch04.it01). A **timeout** means no reply arrived within the time you were willing to wait.

| What you learned from the call | Example | Retry? |
| --- | --- | --- |
| Success | "Payout accepted and paid" | No. Record it. |
| Definitive refusal | "Destination account is closed" | No. Repeating it won't change the answer. |
| Temporary refusal | "Too many requests, slow down" | Yes, later. |
| Unknown outcome | Timeout, dropped connection, server error with no clear answer | Yes, later, with the same key. |

You cannot commit your database and the provider's system together as one atomic step. An unknown outcome is therefore something your design must handle.

> [!question] Entry Prediction  
> Your platform owes a seller $50.00, stored as `5000` minor units of USD. A hold reserves that amount while the payout is sent.
>
> The provider receives the payout and pays it, but its reply is lost. The provider then becomes unreachable for 90 seconds. Your code tries 5 more times with no pause, each failing after 0.1 s, then marks the payout `failed` and releases the hold.
>
> 1. What can go wrong with the money?
> 2. If 500 payouts run this loop at once against a provider that handles 100 calls per second, what call rate does it receive?

> [!check]- Answer & Why
>
> 1. All 5 retries are used up in about half a second, far inside a 90-second outage. The code then records "failed", although the seller **was paid**. The released hold makes the $50.00 available again. A second payout request is a new intent with a new key, so the provider pays again: $100.00 leaves for $50.00 owed.
> 2. Each loop sends about 10 calls per second, so 500 loops send about **5,000 calls per second**, 50 times what the provider handles.
>
> Fast retries did not get through any sooner. They only used up the attempts while nothing could succeed.

### Conceptual Why + Worked Example

#### Step 1: Wait longer each time (exponential backoff)

You don't know how long the trouble will last. It might be half a second or ten minutes. So start with a short wait and **double it** after each unsuccessful try.

With a first wait of 2 seconds, the waits are 2, 4, 8, 16, 32 seconds, and so on. A brief glitch is retried quickly. A long outage receives only a few calls from each item.

This is **exponential backoff**. "Backoff" means stepping back before trying again, and "exponential" means the wait is multiplied each time instead of increased by a fixed amount.

#### Step 2: Put a ceiling on the wait (the cap)

Unchecked doubling soon gets silly: the twelfth wait would be 4,096 seconds, over an hour. So choose a **cap**, the longest single wait you will allow.

$$
d_n = \min(\text{cap},\ \text{base} \times 2^{n})
$$

Here $n$ is the retry number **starting at 0**, `base` is the first wait, and `min` picks the smaller value. With base 2 s and cap 60 s:

| Retry number $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| base × 2ⁿ (seconds) | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
| $d_n$ after cap | 2 | 4 | 8 | 16 | 32 | **60** | **60** | **60** |

#### Step 3: Spread the retries out (random jitter)

Backoff slows each item down, but it does not separate items from each other. If 500 payouts fail at the same instant, all 500 come back after 2 s, again 4 s later, and again 8 s after that. The provider gets quiet gaps followed by bursts.

**Random jitter** means choosing the actual wait at random. The common form, called **full jitter**, picks any value from 0 up to $d_n$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Retry times of four payouts with and without jitter</title>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="40" y="28">No jitter: four payouts return together</text>  
<text x="40" y="128">Full jitter: the same four payouts spread out</text>  
</g>  
<g fill="`#d9534f`">  
<circle cx="110" cy="45" r="4" /><circle cx="110" cy="58" r="4" /><circle cx="110" cy="71" r="4" /><circle cx="110" cy="84" r="4" />  
<circle cx="250" cy="45" r="4" /><circle cx="250" cy="58" r="4" /><circle cx="250" cy="71" r="4" /><circle cx="250" cy="84" r="4" />  
<circle cx="530" cy="45" r="4" /><circle cx="530" cy="58" r="4" /><circle cx="530" cy="71" r="4" /><circle cx="530" cy="84" r="4" />  
</g>  
<g fill="`#2e8b57`">  
<circle cx="54" cy="145" r="4" /><circle cx="149" cy="145" r="4" /><circle cx="355" cy="145" r="4" />  
<circle cx="100" cy="160" r="4" /><circle cx="135" cy="160" r="4" /><circle cx="387" cy="160" r="4" />  
<circle cx="75" cy="175" r="4" /><circle cx="201" cy="175" r="4" /><circle cx="285" cy="175" r="4" />  
<circle cx="107" cy="190" r="4" /><circle cx="219" cy="190" r="4" /><circle cx="492" cy="190" r="4" />  
</g>  
<line x1="40" y1="210" x2="600" y2="210" stroke="currentColor" />  
<g fill="currentColor" font-size="11" font-family="sans-serif" text-anchor="middle">  
<text x="40" y="227">0</text><text x="110" y="227">2</text><text x="180" y="227">4</text><text x="250" y="227">6</text><text x="320" y="227">8</text><text x="390" y="227">10</text><text x="460" y="227">12</text><text x="530" y="227">14</text><text x="600" y="227">16</text>  
<text x="320" y="245">seconds since the shared failure</text>  
</g>  
</svg>

Jitter has a cost you must plan for. A random wait between 0 and $d_n$ averages **half** of $d_n$, so the same number of retries covers about half as much time.

#### Step 4: Limit the retries, then escalate

Choose a maximum number of retries. With 8 retries, the ceilings add up to 2+4+8+16+32+60+60+60 = **242 s**. With full jitter the average total is about **121 s**, enough to outlast a typical 90-second outage.

When the retries are used up, you have learned only that **you still don't know**. Running out of retries does not mean the operation failed. It means automatic retrying has stopped.

So move the item to an **escalation queue**: a visible list of unresolved items that a person or another process must settle using evidence. It can simply be the rows with `status = 'escalated'`.

| For a parked item | Why |
| --- | --- |
| Status says `escalated`, not `failed` | The outcome is still unknown. |
| The hold stays in place | The money may already be gone. |
| No ledger entry is posted yet | The journal records what you know happened. |
| No replacement payout with a new key | That could pay twice. |
| Someone is alerted, with a reason and age | An unwatched queue loses value quietly. |

Evidence can be a late webhook, a successful query, or the provider's **settlement file** (its periodic list of the money it actually moved).

#### Step 5: The complete procedure


```mermaid
flowchart TD
    A["Due row: pending and next_try_at reached"] --> B{"Claim updated 1 row?"}
    B -- No --> Z["Skip: not ours"]
    B -- Yes --> C["Query provider, send only with the same key"]
    C --> D{"Outcome?"}
    D -- Succeeded --> S["One transaction: mark succeeded, capture hold, post entry"]
    D -- Declined --> F["One transaction: mark failed, release hold"]
    D -- Unknown --> E{"Retries left?"}
    E -- Yes --> W["Save next_try_at with a jittered wait"]
    W --> A
    E -- No --> P["Escalate: keep hold, raise alert"]
    P -. later evidence .-> S
    P -. later evidence .-> F
```

Assume the provider lets you look up a payout by its key, and remembers keys for longer than your retry period. `provider` is a stand-in for its client library.

```python
import random

BASE_MS, CAP_MS, MAX_RETRIES = 2_000, 60_000, 8
CLAIM_SECONDS = 30   # longer than the slowest query plus send you allow

def delay_ceiling_ms(attempt):            # attempt 0 = first retry
    return min(CAP_MS, BASE_MS * 2 ** attempt)

def ask_provider(provider, key, amount_minor, currency):
    try:
        record = provider.look_up(key)    # query before deciding
        if record is None:                # provider shows nothing
            record = provider.send_payout(amount_minor, currency,
                                          idempotency_key=key)  # SAME key
        return record.status              # "succeeded", "declined", "unknown"
    except (TimeoutError, ConnectionError, ProviderUnavailable):
        return "unknown"

def settle(db, job_id, outcome):
    new_status = "succeeded" if outcome == "succeeded" else "failed"
    cur = db.cursor()
    cur.execute("""UPDATE payout_jobs SET status = %s
                   WHERE id = %s AND status IN ('pending', 'escalated')""",
                (new_status, job_id))
    if cur.rowcount == 1:                 # only one caller may move money
        if outcome == "succeeded":
            capture_hold_and_post(cur, job_id)
        else:
            release_hold(cur, job_id)
    db.commit()

def work_one(db, provider, job_id):
    cur = db.cursor()
    # A: claim the row, so other workers skip it for a while
    cur.execute("""UPDATE payout_jobs
                   SET next_try_at = now() + %s * interval '1 second'
                   WHERE id = %s AND status = 'pending'
                     AND next_try_at <= now()""", (CLAIM_SECONDS, job_id))
    won = cur.rowcount == 1
    db.commit()
    if not won:
        return

    cur.execute("""SELECT idempotency_key, amount_minor, currency, retries
                   FROM payout_jobs WHERE id = %s""", (job_id,))
    key, amount_minor, currency, retries = cur.fetchone()
    db.commit()                           # B: no transaction open during the call
    outcome = ask_provider(provider, key, amount_minor, currency)

    if outcome in ("succeeded", "declined"):
        settle(db, job_id, outcome)
    elif retries < MAX_RETRIES:           # C: schedule, don't sleep
        wait_ms = random.randint(0, delay_ceiling_ms(retries))
        cur.execute("""UPDATE payout_jobs
                       SET retries = retries + 1,
                           next_try_at = now() + %s * interval '1 millisecond'
                       WHERE id = %s AND status = 'pending'""",
                    (wait_ms, job_id))
        db.commit()
    else:                                 # D: park it
        cur.execute("""UPDATE payout_jobs
                       SET status = 'escalated', escalated_at = now(),
                           escalation_reason = 'retries used up, outcome unknown'
                       WHERE id = %s AND status = 'pending'""", (job_id,))
        db.commit()
```

**Why the marked lines matter**

- **A:** two workers may see the same due row, but only one update succeeds. If that worker crashes, the row becomes due again after 30 s.
- **B:** a slow provider must not keep database locks open.
- **C:** the schedule is stored in the table, so it survives a crash. A `sleep` held in memory would not.
- **D:** `WHERE status = 'pending'` stops a late worker from overwriting a result that a webhook has already recorded.

On success, `capture_hold_and_post` adds one balanced entry: debit seller payable `5000`, credit provider receivable (clearing) `5000`. The retry code never edits a balance.

#### Step 6: Trace the $50.00 payout

The provider pays on the first call, loses the reply, and is unreachable until second 90. Call durations are ignored to keep the arithmetic simple.

| Pass | Time (s) | Result | Ceiling (s) | Random wait drawn (s) |
| --- | --- | --- | --- | --- |
| 1 | 0.0 | unknown | 2 | 1.2 |
| 2 | 1.2 | unknown | 4 | 3.1 |
| 3 | 4.3 | unknown | 8 | 5.0 |
| 4 | 9.3 | unknown | 16 | 12.4 |
| 5 | 21.7 | unknown | 32 | 20.3 |
| 6 | 42.0 | unknown | 60 | 41.0 |
| 7 | 83.0 | unknown | 60 | 37.0 |
| 8 | 120.0 | query finds **succeeded** | none | none |

The seller was paid once, one entry was posted, and 7 of the 8 retries were used.

To watch the queue, group by currency so that unlike amounts are never added together:

```sql
SELECT currency, COUNT(*) AS items,
       SUM(amount_minor) AS unresolved_minor,
       MIN(escalated_at) AS oldest
FROM payout_jobs
WHERE status = 'escalated'
GROUP BY currency;
```

### Faded Example

A course platform sends a full refund of `1200` minor units of EUR. Its settings are base 1 s, cap 20 s, and 6 retries, with full jitter. The same lookup and key guarantees apply.

```python
BASE_MS, CAP_MS, MAX_RETRIES = 1_000, 20_000, 6

def delay_ceiling_ms(attempt):
    return ______________________              # blank 1

# inside the worker, when the outcome is "unknown":
if retries < MAX_RETRIES:
    wait_ms = ______________________           # blank 2
    # ...save retries + 1 and next_try_at
else:
    cur.execute("""UPDATE refund_jobs SET status = ______     -- blank 3
                   WHERE id = %s AND status = ______""",      # blank 4
                (job_id,))
```

> [!question] Fill the gaps
>
> 1. Complete blanks 1 to 4.
> 2. List the six ceilings, their sum, and the average total wait.
> 3. The provider is down for 40 s, starting at the first call. Will a typical refund resolve automatically?

> [!check]- Answer & Why
>
> 1. Blank 1: `min(CAP_MS, BASE_MS * 2 ** attempt)`. Blank 2: `random.randint(0, delay_ceiling_ms(retries))`. Blank 3: `'escalated'`. Blank 4: `'pending'`. The last condition protects a result already recorded by another process.
> 2. The ceilings are 1, 2, 4, 8, 16, 20 s. Their sum is **51 s**, and the average total is **25.5 s**.
> 3. **No.** Although 51 s exceeds 40 s, that is the rare case where every random draw is at its maximum. A typical item spans about 25.5 s and is escalated. That is safe for the money but creates avoidable manual work, so raise the retry limit or the cap.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Definitive refusal | Retries waste calls on a settled answer | Record the failure at once. |
| Provider says how long to wait (often a `Retry-After` header, a note attached to its reply) | Your shorter delay is rejected again | Wait at least that long, plus some jitter. |
| Key forgotten by the provider, or keys unsupported | Sending again can pay twice | Only query. Escalate if the query cannot settle it. |
| Full jitter draws nearly 0 | A retry happens almost immediately | If you need a minimum gap, wait $d_n/2$ plus a random value up to $d_n/2$. |
| Several layers each retry | 3 layers making 4 tries each can produce $4^3 = 64$ calls | Let one layer own the retries. |
| Claim time shorter than the call | A second worker starts while the first is waiting | Set a call timeout well below the claim time. |

**The hold-expiry trap.** A hold that expires while its payout is `pending` or `escalated` frees money that may already have been sent. Put that condition inside the expiry write:

```sql
UPDATE holds SET status = 'expired'
WHERE status = 'active' AND expires_at <= now()
  AND NOT EXISTS (SELECT 1 FROM payout_jobs j
                  WHERE j.hold_id = holds.id
                    AND j.status IN ('pending', 'escalated'));
```

**A different kind of retry.** Retrying after a database serialization failure is usually quick, because the transaction rolled back and your wrapper has no external side effects. A provider call has no such rollback.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Size and repair  
> **(a)** For base 0.5 s, cap 30 s and 9 retries, give the ceilings, the maximum total wait, the average total with full jitter, and the number of worker passes before escalation.
>
> **(b)** Find the money and reliability defects in this code:
>
> 
>
```python
for attempt in range(5):
    try:
        return provider.charge(amount_minor, currency, key=str(uuid4()))
    except TimeoutError:
        time.sleep(2 ** attempt)
mark_failed(order_id)
release_hold(hold_id)
```

> [!check]- Answer & Why  
> **(a)** The ceilings are 0.5, 1, 2, 4, 8, 16, 30, 30, 30 s. The maximum total is **121.5 s** and the average is **60.75 s**. There are **10 passes**: the original one plus 9 retries.
>
> **(b)**
>
> - A new key on every attempt turns one intent into up to 5 charges. Create the key once and store it before the first call.
> - Running out of tries marks the order failed, although the outcome is unknown. Escalate instead.
> - Releasing the hold lets the reserved money be spent again.
> - There is no jitter, so items that fail together retry together.
> - The schedule lives only in memory, so a crash loses it. Store the retry count and next time.
> - It never queries the provider before sending again.
>
> The missing cap matters little with 5 tries but becomes serious if someone raises the limit.

> [!question] Problem 2: Transfer to an entitlement  
> A buyer pays for a software seat. You ask an external licensing service to grant it, and the call times out. The service has **no idempotency keys**, but lets you search by your order reference. It warns that a new grant may take some time to appear in searches.
>
> Design the retry and exhaustion behavior. Then say what happens if a "granted" webhook arrives two days after escalation.

> [!check]- Answer & Why
>
> - **Retry the search, not the grant.** Use capped backoff with jitter. "Not found" is not proof that nothing happened, and without a key a second grant request could create a second seat.
> - **On exhaustion, escalate.** Keep the order unresolved, alert an owner, and record the reason. Don't report failure or refund automatically, because the buyer might then have both the seat and the money.
> - **On the late webhook**, verify its signature and deduplicate it by event ID. In one transaction, change `escalated` to `succeeded`, confirm that 1 row changed, apply any resulting ledger entry, and mark the webhook processed.
>
> Waiting longer controls load. It does not make resending safe.

### Retention Anchors

**Decision triggers**

- **Definitive answer:** record it and stop.
- **Unknown or temporary:** query, and schedule a later try.
- **Retries used up:** escalate.

**Rule to reproduce from memory**

$$
d_n = \min(\text{cap},\ \text{base} \times 2^{n}), \qquad \text{wait} = \text{random value from } 0 \text{ to } d_n
$$

**Invariants** (things that must always hold)

- One business intent keeps one idempotency key.
- Every unresolved item is either scheduled for a retry or visible in the escalation queue.
- An unknown outcome never becomes `failed` just because time or attempts ran out.
- Money moves only for the caller whose status update changed 1 row.

**Common traps**

- "Retrying harder gets through faster." It adds load and uses up attempts during the outage.
- "No retries left means it failed." It means you stopped asking automatically.
- "Backoff alone separates clients." Jitter does that.
- "Jitter keeps the same total wait." Full jitter halves it on average.
