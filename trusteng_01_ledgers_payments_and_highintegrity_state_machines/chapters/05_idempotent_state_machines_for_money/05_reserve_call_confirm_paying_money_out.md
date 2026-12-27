## Reserve, Call, Confirm: Paying Money Out

### Advance Organizer

**Goal.** You will build a **payout** (your platform sending a seller money it owes them) that does not pay twice, and does not spend money already promised elsewhere, whichever step crashes or times out.

**When this applies.** Use this procedure whenever something of value leaves your system because of a call to someone else's system, and you might not hear the answer. Examples include bank payouts, gift card issuing and partner voucher redemption.

**What you already have:**

- **Balance holds:** a *hold* sets money aside so nobody else can spend it, and it is later *captured* (really spent) or *released* (made spendable again).
- **Idempotency keys:** a unique label sent with a request, so the provider can recognise a repeat and not perform the action twice.
- **Waiting states and late events:** an unfinished operation stays in a named state until something specific resolves it.
- **Three outcomes:** a remote call can succeed, fail, or leave you not knowing.

**Words used below:**

| Term | Meaning here |
| --- | --- |
| Provider | The outside company that moves the money |
| Seller payable | Your record of what you owe the seller |
| Posted | What the journal (your append-only accounting record) says you owe |
| Available | $\text{posted} - \text{held}$ |
| Minor units | Whole cents: $80.00 is stored as the integer `8000`, never as a floating-point number |
| Webhook | A message the provider sends to your server when something happens |
| Sweeper | A scheduled job that looks for unfinished work and resolves it |

**Assumptions for this unit.** One currency per payout, no payout fee, PostgreSQL at READ COMMITTED. The provider accepts idempotency keys, lets you look up a payout by your own reference, and sends signed webhooks. The caller is already authenticated, so `seller_id` can be trusted.

### Entry Prediction

> [!question] Where do these two designs lose money?  
> A seller is owed `8000` + `2000` = `10000` cents. Both functions are meant to pay out safely.
>
> 
>
```python
# Design A: pay first, record afterwards
def withdraw_a(seller, amount):
    if available(seller) >= amount:
        provider.create_payout(seller, amount)
        deduct(seller, amount)

# Design B: hold first, undo on any error
def withdraw_b(seller, amount):
    place_hold(seller, amount)            # atomic, committed
    try:
        provider.create_payout(seller, amount)
        capture_hold(seller, amount)
    except Exception:
        release_hold(seller, amount)
```
>
> 1. In A, what happens if two requests for `8000` run at the same time?
> 2. In A, what happens if the process crashes right after the provider accepts?
> 3. In B, what happens if the provider pays but the response times out?

> [!check]- Answer & Why  
> **1. Double-spend.**
>
| Step | Request 1 | Request 2 |
| --- | --- | --- |
| 1 | reads available = 10000 |  |
| 2 |  | reads available = 10000 |
| 3 | sends 8000 |  |
| 4 |  | sends 8000 |
| 5 | deducts | deducts |
>
> You sent `16000` against `10000`. A non-negative constraint would reject the second deduction, but by then the money has left. It detects the problem and does not prevent it.
>
> **2. Orphaned payment.** The money is gone and your books still say you owe it. The seller can withdraw it again.
>
> **3. Paid twice.** A timeout means you did not hear the answer. It does not mean nothing happened. Releasing makes the money spendable while it may already be in the seller's bank.
>
> Both designs share one flaw: they let money be **spendable inside your system** while it may be **leaving your system**.

### Conceptual Why + Worked Example

#### The three rules

You cannot wrap your database and the provider in one all-or-nothing transaction. The payment API gives you requests and responses, with no way to join your commit. So there will always be moments when the two disagree. The aim is to make every such moment harmless.

| Rule | What it says | Why it works |
| --- | --- | --- |
| **Reserve before call** | Commit the hold and the intent *before* contacting the provider | From the first instant money could move, nobody else can spend it, and a crash leaves a record to follow |
| **Confirm only on evidence** | Record "paid" only when the provider's own record says paid | "I sent the request" and "they accepted it" are not "the money moved" |
| **Release only on definitive failure** | Free the hold only when you know the payout did not happen *and never will* | Silence, timeouts and crashes carry no information about the money |

The rules favour one kind of mistake on purpose. A hold kept too long delays a seller and can be fixed. A hold released too early can send money you may never recover.

#### The picture: three short transactions, with the call outside them

```mermaid
sequenceDiagram
    participant S as Seller
    participant A as Your service
    participant D as Your database
    participant P as Provider
    S->>A: Cash out 8000 (ref A)
    A->>D: Tx 1 - hold 8000, payout is reserved
    A->>D: Tx 2 - payout is sending
    A->>P: Create payout (key K)
    P--xA: Response lost (timeout)
    Note over A,D: Change nothing. The hold stays.
    P->>A: Signed webhook about this payout
    A->>P: Fetch current status
    P-->>A: paid
    A->>D: Tx 3 - mark paid, post entry, capture hold
```

```mermaid
stateDiagram-v2
    [*] --> reserved : hold placed
    reserved --> sending : committed before the call
    reserved --> failed : cancelled, never sent
    sending --> pending : provider accepted
    sending --> paid : evidence of payment
    sending --> failed : definitive failure
    pending --> paid : evidence of payment
    pending --> failed : definitive failure
    paid --> [*]
    failed --> [*]
```

No arrow is labelled "timeout". A timeout leaves the state where it is.

#### Step 0: the tables

The code is Python-like pseudocode with real SQL. The connection commits at the end of each outermost `with db.transaction()` block. A nested block commits together with the outer one.

```sql
CREATE TABLE seller_balance (
  seller_id    bigint,
  currency     char(3),
  posted_minor bigint NOT NULL,            -- amount owed, kept in step with the journal
  held_minor   bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (seller_id, currency),
  CHECK (held_minor >= 0),
  CHECK (posted_minor - held_minor >= 0)
);

CREATE TABLE payout (                      -- this row is also the hold record
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  seller_id     bigint  NOT NULL,
  currency      char(3) NOT NULL,
  amount_minor  bigint  NOT NULL CHECK (amount_minor > 0),
  request_ref   text    NOT NULL,          -- one per business intent
  idem_key      text    NOT NULL UNIQUE,   -- sent to the provider
  state         text    NOT NULL CHECK (state IN
                  ('reserved','sending','pending','paid','failed')),
  provider_ref  text    UNIQUE,
  first_sent_at timestamptz,
  updated_at    timestamptz NOT NULL DEFAULT now(),
  UNIQUE (seller_id, request_ref),
  FOREIGN KEY (seller_id, currency) REFERENCES seller_balance
);
```

A lone balance column that code overwrites would be unsafe for money, because it keeps no history to check it against. Here the **journal is the truth**. `seller_balance` is a stored total, changed only in the same transaction as the records that justify it.

#### Step 1: reserve

```python
def request_payout(db, seller_id, currency, amount, request_ref):
    with db.transaction():
        # Claim the intent. A repeat of the same reference inserts nothing.
        new = db.execute("""
            INSERT INTO payout (seller_id, currency, amount_minor,
                                request_ref, idem_key, state)
            VALUES (%s, %s, %s, %s, %s, 'reserved')
            ON CONFLICT (seller_id, request_ref) DO NOTHING
            RETURNING id""",            # RETURNING hands back the new row's id
            (seller_id, currency, amount, request_ref, str(uuid4()))).fetchone()

        if new is None:
            old = find_by_ref(db, seller_id, request_ref)
            if (old.currency, old.amount_minor) != (currency, amount):
                raise Conflict("same reference, different request")
            return old.id

        # Check and reserve in one statement.
        held = db.execute("""
            UPDATE seller_balance SET held_minor = held_minor + %s
            WHERE seller_id = %s AND currency = %s
              AND posted_minor - held_minor >= %s""",
            (amount, seller_id, currency, amount))
        if held.rowcount != 1:
            raise InsufficientFunds()   # rolls back the payout row too
        return new.id
```

**Why:** the `WHERE` clause makes the check and the hold a single action, so two requests cannot both pass on the same money. The key is created once and stored, so every later attempt reuses it.

#### Step 2: mark as sending, commit, then call

```python
def send(db, payout_id):
    with db.transaction():
        p = db.execute("""
            UPDATE payout SET state = 'sending',
                   first_sent_at = now(), updated_at = now()
            WHERE id = %s AND state = 'reserved'
            RETURNING *""", (payout_id,)).fetchone()
    if p is None:
        return                      # already taken, or cancelled
    call_provider(db, p)            # no transaction is open here

def call_provider(db, p):
    try:
        remote = provider.create_payout(
            amount=p.amount_minor, currency=p.currency,
            destination=destination_of(p.seller_id),
            reference=str(p.id), idempotency_key=p.idem_key)
    except Rejected as e:
        if e.code in NEVER_CREATED:     # short allow-list from provider docs
            settle_failed(db, p.id)
        return                          # any other rejection: unknown
    except Exception:
        return                          # timeout, 5xx, bug: unknown
    apply_status(db, p.id, remote)
```

**Why:**

- Committing `sending` first means a crash cannot erase the fact that a call may have happened.
- Keeping the call outside a transaction avoids holding database locks while waiting on the network.
- The default is **unknown**. An error must earn its way onto `NEVER_CREATED`, for example "destination account does not exist".

#### Step 3: record only what the evidence shows

```python
def apply_status(db, payout_id, remote):    # remote = provider's own record
    if remote.status == "paid":
        settle_paid(db, payout_id, remote.id)
    elif remote.status == "failed":         # documented as final
        settle_failed(db, payout_id)
    else:                                   # accepted, queued, processing
        mark_pending(db, payout_id, remote.id)

def mark_pending(db, payout_id, provider_ref):
    with db.transaction():
        db.execute("""UPDATE payout SET state = 'pending',
                      provider_ref = %s, updated_at = now()
                      WHERE id = %s AND state = 'sending'""",
                   (provider_ref, payout_id))

def settle_paid(db, payout_id, provider_ref):
    with db.transaction():
        p = db.execute("""
            UPDATE payout SET state = 'paid', provider_ref = %s, updated_at = now()
            WHERE id = %s AND state IN ('sending','pending')
            RETURNING *""", (provider_ref, payout_id)).fetchone()
        if p is None:
            return already_or_escalate(db, payout_id, "paid")
        post_entry(db, business_ref=f"payout:{p.id}:paid", lines=[
            (seller_payable(p.seller_id), p.currency, +p.amount_minor),  # debit
            (PROVIDER_CLEARING,           p.currency, -p.amount_minor),  # credit
        ])
        db.execute("""UPDATE seller_balance
                      SET posted_minor = posted_minor - %s,
                          held_minor   = held_minor   - %s
                      WHERE seller_id = %s AND currency = %s""",
                   (p.amount_minor, p.amount_minor, p.seller_id, p.currency))

def settle_failed(db, payout_id):
    with db.transaction():
        p = db.execute("""
            UPDATE payout SET state = 'failed', updated_at = now()
            WHERE id = %s AND state IN ('sending','pending')
            RETURNING *""", (payout_id,)).fetchone()
        if p is None:
            return already_or_escalate(db, payout_id, "failed")
        db.execute("""UPDATE seller_balance SET held_minor = held_minor - %s
                      WHERE seller_id = %s AND currency = %s""",
                   (p.amount_minor, p.seller_id, p.currency))

def already_or_escalate(db, payout_id, wanted):
    if current_state(db, payout_id) != wanted:
        escalate(payout_id, f"provider says {wanted}, we disagree")
```

**Why:**

- The guarded `UPDATE` lets only one caller win, so the entry is posted once.
- State, entry and balance change together or not at all.
- A debit to seller payable *reduces* what you owe. The credit to provider clearing reduces the money the provider holds for you.
- A failure posts no entry, because no money moved.

#### Step 4: the two resolvers

```python
def process_event(db, event):   # already signature-checked and saved in the inbox
    remote = provider.get_payout(event.provider_payout_id)   # ask for current truth
    with db.transaction():
        if claim_unprocessed(db, event.id):   # guarded "processed" mark
            apply_status(db, int(remote.reference), remote)

def sweep(db):   # spaced out with exponential backoff and random jitter
    for p in stale_unfinished_payouts(db):
        if p.state == "reserved":
            send(db, p.id)
            continue
        remote = provider.find_payout(reference=str(p.id))  # if this raises, retry later
        if remote:
            apply_status(db, p.id, remote)
        elif p.state == "sending" and key_still_honoured(p):
            call_provider(db, p)                            # SAME idempotency key
        else:
            escalate(p.id, "outcome cannot be determined")  # hold stays
```

**Why:**

- The event is matched by **your** reference, because after a lost response you have no provider ID yet.
- "Not found" does not prove failure, since your first request may still be on its way. Sending again with the same key is safe. Releasing is not.

#### Trace it with numbers

| What happens | State | Posted | Held | Available |
| --- | --- | --- | --- | --- |
| Start | none | 10000 | 0 | 10000 |
| Request 8000 (ref A) | reserved | 10000 | 8000 | 2000 |
| A second 8000 request (ref B) | rejected | 10000 | 8000 | 2000 |
| Call for A times out | sending | 10000 | 8000 | 2000 |
| Webhook, fetch says paid | paid | 2000 | 0 | 2000 |
| Same webhook again | paid | 2000 | 0 | 2000 |

Had the fetch said `failed`, the result would be posted 10000, held 0, available 10000.

#### Crash at every step

| Crash point | What survives | Who finishes the job |
| --- | --- | --- |
| During reserve | Nothing (rolled back) | Client retries with the same reference |
| After reserve commits | `reserved` + hold | Sweeper sends |
| After `sending`, before the call | `sending` + hold | Sweeper looks up, then resends with the same key |
| After provider accepts, before you record it | `sending` + hold | Webhook or sweeper |
| During settle | Previous state + hold | Inbox reprocessing or sweeper |
| After settle commits | Final state | Nothing left to do, and repeats change nothing |

### Faded Example

A delivery platform lets couriers cash out earnings in euro cents. This provider sends **no webhooks**. It offers idempotency keys and status lookup only.

> [!question] Fill in blanks A to E
>
> 
>
```python
# inside the reserve transaction
held = db.execute("""UPDATE courier_balance SET held_minor = held_minor + %s
    WHERE courier_id = %s AND ______A______""", ...)

# before calling
with db.transaction():
    p = claim(db, payout_id, from_state="reserved", to_state=___B___)

try:
    remote = provider.create_payout(..., idempotency_key=___C___)
except TimeoutError:
    ______D______

# response: 201 Created, {"status": "queued"}
______E______
```
>
> Also answer: with no webhooks, what moves a payout to `paid`?

> [!check]- Answer & Why
>
> - **A:** `posted_minor - held_minor >= %s`. The check must be inside the write, or two requests can both pass it.
> - **B:** `"sending"`, committed before the call. It records that money may now be moving.
> - **C:** `p.idem_key`, the stored key. A fresh key on retry looks like a new payout to the provider.
> - **D:** `return`. Change nothing and keep the hold, because the outcome is unknown.
> - **E:** `mark_pending(...)`. A 201 with `queued` is evidence of acceptance, not of payment. Do not post the entry or capture the hold.
>
> **Resolver:** the sweeper, which polls status by your reference and calls `apply_status`. It is now your only route to a final state, so it needs monitoring. A payout that stays unfinished too long should raise an alert.

### Boundary Conditions & Failure Modes

| Situation | Why the simple procedure breaks | What to do |
| --- | --- | --- |
| The hold has an expiry time | A clock is not evidence, and expiry could free money already sent | Give payout holds **no automatic expiry** |
| Retries are exhausted | Giving up on asking does not tell you the answer | Escalate and keep the hold |
| Provider forgets old keys | A late resend may create a second payout | Check the documented retention period, and after it only look up or escalate |
| A retry is rejected for bad credentials | The rejection concerns this attempt, not the first one | Treat as unknown, fix credentials, look up |
| Provider replays a stored error for the same key | Resending never gives a new answer | Look up by reference, then escalate if needed |
| Status is `paid` after you recorded `failed` | You released money that left | Contradiction: escalate, then correct with new entries |
| Bank returns the money after `paid` | The hold is already captured, so there is nothing to release | Record a new event with a reversing entry, and never edit the old one |
| Fetched amount or currency differs from yours | It may be the wrong payout or a sending bug | Escalate before settling |
| Seller cancels | Safe only if nothing was sent | Allow only with a guarded `reserved` to `failed` update that releases the hold in the same transaction |

If a provider offers **neither** idempotency keys **nor** lookup, this procedure cannot resolve an unknown outcome automatically. Call once, keep the hold, and resolve by hand with the provider.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: trace the payout  
> A seller has posted `50000`, held `0`. Give posted and held after each event, and justify any action.
>
> 1. Request `30000`, reference A.
> 2. The provider call times out.
> 3. The seller taps the button again (reference A, same amount).
> 4. Request `30000`, reference B.
> 5. The sweeper's lookup for A returns "not found".
> 6. The sweeper resends A and gets `401 Unauthorized`.
> 7. A webhook says A settled, the fetch says `paid`, and the webhook is then delivered again.

> [!check]- Answer & Why
>
| Event | Posted | Held | Why |
| --- | --- | --- | --- |
| 1 | 50000 | 30000 | Reserved before any call |
| 2 | 50000 | 30000 | Unknown outcome, state stays `sending` |
| 3 | 50000 | 30000 | Same intent, so the existing payout is returned |
| 4 | 50000 | 30000 | Rejected: available is only 20000 |
| 5 | 50000 | 30000 | Absence is not proof, so resend with the same key if still honoured |
| 6 | 50000 | 30000 | A 401 says nothing about the first attempt. Fix access and alert |
| 7 | 20000 | 0 | One entry posted and hold captured |
>
> The repeated webhook is stopped by its event ID. Even under a different event ID, the guarded update would match no row and find the payout already `paid`.

> [!question] Problem 2: transfer to a new setting  
> Members spend loyalty points on a partner's gift voucher. The partner API has **no idempotency keys** and **no webhooks**, but you can look up an order by your reference. Design the flow. What do you do after a timeout, and when may you return the points?

> [!check]- Answer & Why
>
> 1. **Reserve:** in one transaction, insert the redemption with a unique request reference and hold the points with a conditional update. Points are whole numbers.
> 2. **Mark `sending` and commit**, then call once.
> 3. **After a timeout:** never resend, because without idempotency a second call may issue a second voucher. Keep the hold and look up by reference.
> 4. **Found and issued:** in one transaction, mark it complete, capture the hold and post the entry (debit member points owed, credit the partner redemption account).
> 5. **Return the points** only on definitive evidence: a documented rejection meaning no voucher was or will be issued, a final failed status, or the partner's confirmation after escalation.
>
> "Not found" counts as definitive **only if** the partner's contract guarantees it, for instance that an order absent after a stated time can never be created. Without that guarantee, escalate.
>
> The transfer: resending was a tool that depended on idempotency. The three rules do not depend on it.

### Retention Anchors

**Decision triggers**

| When you see | Think |
| --- | --- |
| About to call someone who moves value | Have I committed the hold and the intent? |
| A success response | Does it say *done*, or only *accepted*? |
| An exception near a release | Does this prove it did not and will not happen? |
| A retry | Same intent, same key |
| A timer or retry limit running out | Escalate, do not release |

**Invariants, as queries that should return no rows**

```sql
-- Held money equals the total of unfinished payouts.
-- LEFT JOIN keeps balance rows that have no matching payout.
SELECT b.seller_id, b.currency
FROM seller_balance b
LEFT JOIN payout p
  ON p.seller_id = b.seller_id AND p.currency = b.currency
 AND p.state IN ('reserved','sending','pending')
GROUP BY b.seller_id, b.currency, b.held_minor
HAVING b.held_minor <> COALESCE(SUM(p.amount_minor), 0);

-- Exactly the paid payouts have a payment entry.
SELECT p.id, p.state
FROM payout p
LEFT JOIN journal_entry e ON e.business_ref = 'payout:' || p.id || ':paid'
WHERE (p.state = 'paid') <> (e.id IS NOT NULL);
```

**Error traps**

- "Call first, deduct on success" leaves the money spendable while it is leaving.
- "Release in the `except` block" treats silence as failure.

**One sentence to keep:** reserve before you call, confirm when you have evidence, and release only when failure is certain.
