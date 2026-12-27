## The Webhook Inbox: Store First, Apply Once

### Advance Organizer

**Goal.** Build a webhook receiver that can get the same payment event twenty times, crash at awkward moments, and still record **exactly one journal entry**.

**What you already have:**

- **Make the Database Refuse Bad History:** constraints, append-only privileges and a commit-time balance check let the database reject invalid ledger writes.
- **Be the Idempotent Server:** you claim a key with a unique insert, so repeating a request doesn't repeat its work.
- **Signed Webhooks:** you verify the HMAC signature (a keyed hash proving the sender knows a shared secret) and the replay time window before trusting a message.

**When to use this procedure.** Use it whenever an outside **provider** (a payment company or billing service) tells you something happened and your database must react.

This assumes the usual provider behavior: if it doesn't get a success reply (an HTTP `2xx` status), it sends the event again, for a limited time. So one event can arrive many times. Check your provider's documentation for its exact retry rules.

In *Crime Scene 3* you saw a repeated webhook and an orphaned charge (money taken, nothing recorded). Now you build the defense.

> [!question] Entry Prediction  
> This handler looks reasonable. Assume `post_payment` writes a journal entry and has **no** unique business reference.
>
> 
>
```python
seen = set()

def receive(event):
    if event["id"] in seen:
        return 200
    seen.add(event["id"])
    background.submit(post_payment, event)   # do the work later
    return 200
```
>
> How many journal entries do you end with in each case?
>
> 1. The entry is posted, the server restarts, and the provider redelivers.
> 2. The server crashes after replying 200, before the background task runs.
> 3. Two servers each receive a copy of the event.
> 4. `post_payment` fails because the database is briefly unreachable.

> [!check]- Answer & Why
>
> 1. **Two.** The restart emptied `seen`, so the copy looks new.
> 2. **Zero, possibly forever.** The provider got 200 and considers its job done. The only copy of the work was in memory.
> 3. **Two.** Each server has its own `seen`.
> 4. **Zero.** The ID is already marked as seen and the 200 has been sent.
>
> There are two separate mistakes. **Remembering IDs in memory** fails because memory is neither shared nor durable (durable means it survives a crash or restart). **Replying before storing** fails because a `2xx` tells the provider it may stop trying.

---

### Conceptual Why + Worked Example

#### Why you need two commits

You cannot wrap the provider's charge and your database write in one transaction. A protocol called **two-phase commit** does this across systems: every participant first promises it can commit, then all are told to do so. A payment provider's ordinary HTTP API offers no such "promise" step. The charge commits on their side by itself.

So you make two promises of your own, each with its own commit.

| Commit | The promise | What it writes | New idea |
| --- | --- | --- | --- |
| 1. Receive | "I have this event and won't lose it." | One row in an **inbox** | **Durable inbox table** |
| (inside 1) | "Another copy adds nothing." | Unique provider event ID | **Deduplication by provider event ID** |
| 2. Apply | "Its bookkeeping happened, once." | Journal entry **and** processed mark | **Effect and processed mark in one transaction** |

A **worker** is simply a loop, separate from the web request, that reads stored events and does the bookkeeping.

```mermaid
sequenceDiagram
    participant P as Provider
    participant H as Webhook handler
    participant D as Database
    participant W as Worker
    P->>H: Send signed event evt_81
    H->>H: Verify signature and time window
    H->>D: Commit 1 stores inbox row unless already there
    D-->>H: Committed
    H-->>P: 200 OK, the event is now mine
    W->>D: Begin and claim the unprocessed row
    W->>D: Insert journal entry and posting lines
    W->>D: Commit 2 saves entry and processed mark together
```

#### The scenario

A marketplace buyer pays $50.00. The platform keeps $5.00 and owes the seller $45.00. The provider sends:

```json
{"id": "evt_81", "type": "payment.succeeded",
 "data": {"charge_id": "ch_204", "order_id": "ord_9",
          "amount_minor": 5000, "currency": "USD"}}
```

Amounts are integer minor units (5000 cents). Never use floating point for money. If a provider sends `50.00`, parse it as an exact decimal; Python's `json.loads` needs `parse_float=Decimal` for that.

#### Step 1: Create the inbox

The examples use PostgreSQL.

```sql
CREATE TABLE webhook_inbox (
  provider          text        NOT NULL,
  provider_event_id text        NOT NULL,
  payload           text        NOT NULL,  -- body exactly as received
  received_at       timestamptz NOT NULL DEFAULT now(),
  processed_at      timestamptz,           -- NULL means not yet applied
  PRIMARY KEY (provider, provider_event_id)
);
```

- **Why the primary key:** the database, shared by every server, now does the remembering.
- **Why include `provider`:** two providers could use the same ID.
- **Why keep the raw body:** it is your evidence of what you were told.

#### Step 2: Receive, store, then acknowledge

In these examples, `with db.transaction()` commits on normal exit and rolls back on an error. `crash_if` lets a test kill the code at a chosen point, a technique called **fault injection**.

```python
class Crash(BaseException):
    """Simulated process death. 'except Exception' will not swallow it."""

def crash_if(here, crash_at):
    if here == crash_at:
        raise Crash(here)

def receive(request, crash_at=None):
    raw = request.body
    if not verified(raw, request.headers):       # HMAC + replay window
        return 401
    event = json.loads(raw, parse_float=Decimal)

    with db.transaction():                       # COMMIT 1
        db.execute("""
            INSERT INTO webhook_inbox (provider, provider_event_id, payload)
            VALUES ('acmepay', %s, %s)
            ON CONFLICT (provider, provider_event_id) DO NOTHING
        """, (event["id"], raw.decode("utf-8")))
        crash_if("before_inbox_commit", crash_at)

    crash_if("after_inbox_commit", crash_at)
    return 200                                   # only after the commit
```

| Line of reasoning | Why |
| --- | --- |
| Verify first | Forged messages must never enter the inbox. |
| `ON CONFLICT ... DO NOTHING` | A duplicate is normal, so it isn't an error. |
| Duplicates also get 200 | The event is already safe. An error would only cause more retries. |
| Failed insert gives no 200 | The exception becomes an error reply, so the provider retries. |

If two copies arrive at the same moment, PostgreSQL makes the second insert wait until the first commits or rolls back. If the first commits, the second does nothing. If it rolls back, the second inserts. Either way, a 200 means a row is committed.

#### Step 3: Apply the effect and mark it, together

First, the posting function. It **never commits on its own**: it joins the caller's transaction.

```python
def post_entry(business_ref, lines):
    """Call only inside a transaction opened by the caller."""
    row = db.query_one("""
        INSERT INTO journal_entries (business_ref) VALUES (%s)
        ON CONFLICT (business_ref) DO NOTHING
        RETURNING entry_id
    """, (business_ref,))
    if row is None:
        return                      # this money fact is already recorded
    for account, amount_minor, currency in lines:
        db.execute("""
            INSERT INTO postings (entry_id, account_id, amount_minor, currency)
            VALUES (%s, %s, %s, %s)
        """, (row.entry_id, account, amount_minor, currency))
```

Then the worker:

```python
def process(provider, event_id, crash_at=None):
    with db.transaction():                       # COMMIT 2
        row = db.query_one("""
            UPDATE webhook_inbox SET processed_at = now()
            WHERE provider = %s AND provider_event_id = %s
              AND processed_at IS NULL
            RETURNING payload
        """, (provider, event_id))
        if row is None:
            return                               # nothing left to do
        crash_if("after_claim", crash_at)

        event = json.loads(row.payload, parse_float=Decimal)
        if event["type"] != "payment.succeeded":
            raise UnhandledEvent(event["type"])  # rolls back, stays visible
        d = event["data"]
        order = load_order(d["order_id"])        # our own record
        if (d["amount_minor"], d["currency"]) != (order.amount_minor, order.currency):
            raise AmountMismatch(event_id)

        post_entry(f"acmepay:charge:{d['charge_id']}:succeeded", [
            ("provider_receivable", order.amount_minor, order.currency),
            (f"seller_payable:{order.seller_id}",
                 -(order.amount_minor - order.fee_minor), order.currency),
            ("platform_fee_revenue", -order.fee_minor, order.currency),
        ])
        crash_if("after_post", crash_at)
    crash_if("after_process_commit", crash_at)
```

**Why the conditional update comes first.** It checks and claims in one statement. A second worker waits for the row, rechecks `processed_at IS NULL`, and gets no row. Marking first is safe here because nobody else sees the mark until commit. A crash erases it along with everything else.

**The posting lines balance:** $5000 - 4500 - 500 = 0$. Debits are positive and credits negative.

**Why two layers of uniqueness:**

- The **event ID** stops copies of the same message.
- The **business reference** stops two *different* messages or code paths from recording the same charge twice.

#### Step 4: Run the worker

```python
def run_worker_once():
    pending = db.query_all("""
        SELECT provider, provider_event_id FROM webhook_inbox
        WHERE processed_at IS NULL ORDER BY received_at
    """)
    for r in pending:
        try:
            process(r.provider, r.provider_event_id)
        except Exception:
            log.exception("left unprocessed: %s", r.provider_event_id)
```

Run this repeatedly. **Once you reply 200, you own the event.** The provider won't remind you, so this loop is what finishes interrupted work.

#### Step 5: Prove it with twenty deliveries

```python
def test_twenty_deliveries():
    schedule = ["before_inbox_commit", "after_inbox_commit", "after_claim",
                "after_post", "after_process_commit"] + [None] * 15
    for point in schedule:
        try:
            receive(signed_request("evt_81"), crash_at=point)
            process("acmepay", "evt_81", crash_at=point)
        except Crash:
            pass

    assert scalar("SELECT count(*) FROM webhook_inbox") == 1
    assert scalar("SELECT count(*) FROM journal_entries") == 1
    assert scalar("""SELECT count(*) FROM webhook_inbox
                     WHERE processed_at IS NULL""") == 0
    assert scalar("""SELECT SUM(amount_minor) FROM postings
                     WHERE account_id = 'provider_receivable'""") == 5000
```

The test starts with an empty inbox and ledger. Here is what each attempt leaves behind:

| Attempt | Crash point | Inbox row | Entries | Provider got 200? |
| --- | --- | --- | --- | --- |
| 1 | Before inbox commit | None | 0 | No |
| 2 | After inbox commit | Unprocessed | 0 | No |
| 3 | After claim | Unprocessed (claim rolled back) | 0 | Yes |
| 4 | After posting, before commit | Unprocessed (entry rolled back) | 0 | Yes |
| 5 | After effect commit | Processed | **1** | Yes |
| 6–20 | None | Processed | **1** | Yes |

This test runs attempts one at a time. Also run a barrier-synchronized version, where 20 threads start `receive` then `process` together, and make the same assertions.

---

### Faded Example

A full $50.00 refund arrives. In this marketplace, a full refund also returns the $5.00 fee. The event is `evt_95`, type `refund.succeeded`, with `refund_id = "rf_7"` and `charge_id = "ch_204"`.

> [!question] Fill the four blanks
>
> 
>
```python
# In receive(): same inbox
# INSERT ... ON CONFLICT (provider, provider_event_id)  ___(1)___

# In process(), inside one transaction:
row = db.query_one("""
    UPDATE webhook_inbox SET processed_at = now()
    WHERE provider = %s AND provider_event_id = %s AND ___(2)___
    RETURNING payload
""", (provider, event_id))
if row is None:
    return

post_entry(___(3)___, [
    ("provider_receivable", ___(4a)___, "USD"),
    ("seller_payable:S7",   ___(4b)___, "USD"),
    ("platform_fee_revenue",___(4c)___, "USD"),
])
```
>
> Also answer: should the refund edit or delete the original entry?

> [!check]- Answer & Why
>
> 1. `DO NOTHING`. A repeated delivery adds nothing and is still acknowledged.
> 2. `processed_at IS NULL`. Without it, every run claims the row again.
> 3. `f"acmepay:refund:{refund_id}"`, here `acmepay:refund:rf_7`. Keying on the charge ID alone would block a legitimate second partial refund of the same charge.
> 4. `-5000`, `+4500`, `+500`. These reverse each original line and sum to zero.
>
> **Never edit or delete the original.** The sale happened, and the refund is a new event with its own entry. Keeping both preserves the audit trail.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Effect outside the database (email, another API) | Rollback cannot undo it, so a retry may repeat it. | Commit the intent first, then call with one key per intent. |
| Posting function commits by itself | A crash can leave an entry with no processed mark. | The caller owns the transaction. |
| Same event ID, different business content | `DO NOTHING` silently hides the conflict. | Compare a request fingerprint (hash) and report mismatches. |
| Same business reference, different amounts | `post_entry` silently skips the second claim. | Compare with the recorded entry and raise on a mismatch. |
| An event always fails | It stays unprocessed. | Report old unprocessed rows and investigate. |
| Old inbox rows are deleted | A very late copy looks new. | Keep the IDs long enough; the business reference remains a backstop. |
| Retries carry the original timestamp | Your replay window rejects real retries. | Check how the provider signs retries. |
| Higher isolation level | The losing worker may get a serialization error instead of no row. | Retry the whole transaction. |
| The event never arrives | An inbox cannot store what it never got. | This is the next unit's problem. |

**A report for stuck events:**

```sql
SELECT provider, provider_event_id, received_at
FROM webhook_inbox
WHERE processed_at IS NULL
  AND received_at < now() - interval '10 minutes';
```

The ten-minute threshold is an example. This query detects a problem but doesn't fix it. Later, you will also compare the provider's settlement file (its list of money actually moved) with your records.

**Is one transaction in the handler wrong?** No. Inbox insert, journal entry and processed mark could all commit together before the 200, and that would still apply once. The drawback is that a processing failure also discards the stored event, leaving you dependent on the provider's limited retries. It also makes the provider wait while you work. Store first to separate *keeping* an event from *applying* it.

**Exactly one entry is not the whole ledger story.** `UPDATE balance = balance + 5000` could also run once inside this transaction, but it would keep no record of why the money moved. Post immutable entries; derive or maintain balances from them.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: break it, then fix it  
> Assume `post_entry` here has **no** unique business reference, and `insert_inbox` and `mark_processed` use your inbox table.
>
> 
>
```python
def receive(request):
    event = verify_and_parse(request)
    with db.transaction():
        inserted = insert_inbox(event)   # False if already there
    if not inserted:
        return 200
    with db.transaction():
        post_payment_entry(event)
    with db.transaction():
        mark_processed(event)
    return 200
```
>
> 1. Give a delivery sequence that ends with **zero** entries.
> 2. A teammate adds a worker that posts and marks every unprocessed row. Give a sequence that ends with **two** entries.
> 3. Describe the fix.

> [!check]- Answer & Why
>
> 1. Delivery 1 stores the row and crashes before posting. Delivery 2 finds the row, returns 200, and the provider stops. **"Already stored" was mistaken for "already applied."**
> 2. Delivery 1 stores the row, commits the entry, then crashes before marking. The worker sees an unprocessed row and posts again. **The entry and the mark could disagree.** A worker running while the handler is between these steps does the same.
> 3. The handler only verifies, stores, commits and replies 200. Processing claims the row with `processed_at IS NULL`, posts, and commits **once**. Add a unique business reference as the second layer.

> [!question] Transfer: subscription credits  
> When a customer's invoice is paid, you must grant 1,000 API credits and email a receipt. The provider sends **both** `invoice.paid` and `checkout.completed` for the same invoice, with different event IDs. Either may be redelivered.
>
> Design: the deduplication keys, what goes in the effect transaction, and how the email is handled. Can you guarantee exactly one email?

> [!check]- Answer & Why  
> **Keys.** Deduplicate messages by `(provider, event_id)`. Deduplicate the grant by a unique business reference such as `credits:invoice:{invoice_id}`. The two event types have different IDs, so the inbox alone would let both grant credits.
>
> **One transaction:** claim the inbox row, insert an append-only grant of 1,000 credits, record an "email this receipt" intent with the same kind of unique invoice-based key, and set the processed mark. If the grant or intent already exists, add nothing but still mark this event processed.
>
> **After commit:** a separate sender reads the intent and calls the email service with one stable key.
>
> **Exactly one email?** Only if the email service helps, for example by honoring an idempotency key for long enough or letting you query whether it sent. Otherwise a crash after sending, before recording success, leaves an unknown outcome. Your database transaction cannot cover an email.

---

### Retention Anchors

**Decision triggers**

- An outside system tells you something happened: **store it, then acknowledge**.
- You are about to write `if id in seen`: ask what happens after a restart or on a second server.
- You see two commits between an effect and its "done" mark: **merge them**.
- The effect leaves your database: the single-transaction guarantee stops there.

**Invariants**

1. A `2xx` reply means the event is committed to durable storage.
2. There is at most one inbox row per `(provider, event_id)`.
3. An event's processed mark and database effect commit together or not at all.
4. There is at most one journal entry per business fact.

**Error traps**

| Trap | Correction |
| --- | --- |
| "I remember the IDs I've seen." | Memory is lost on restart and isn't shared. Use a unique database key. |
| "Reply fast, save later." | A crash in between can lose the event. Save, then reply. |
| "It's in the inbox, so it's done." | Stored and applied are different facts. |
| "Unique event IDs are enough." | Different events can describe the same money. |

**One sentence to keep:** *Commit the message before you thank the sender, and commit the effect with its "done" mark.*
