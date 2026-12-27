## Idempotency Keys on Outbound Calls

### Advance Organizer

**Goal.** You will write code that asks an outside company to move money, survives timeouts and crashes, and moves that money **once**.

**Words for this unit**

| Term | Plain meaning |
| --- | --- |
| **Provider** | The outside company whose service actually moves the money, such as a card processor |
| **Outbound call** | A request your service sends to someone else's service |
| **Timeout** | You stopped waiting for the reply. You don't know what happened |
| **Retention window** | How long the provider remembers a key you sent |

**What you need from earlier**

- **ch02.it07:** your ledger records money as journal entries whose posting lines sum to zero per currency, written once under a unique business reference.
- **ch04.it01:** a call has three outcomes (success, definite failure, unknown), and unknown must never be treated as failure.

**Use this procedure when** an outbound call changes something of value (a charge, payout, refund or gift card) and you might have to send it again. A call that only reads data doesn't need it.

Assume throughout that only legitimate callers can reach your code. The focus here is keeping the value correct.

---

> [!question] Entry Prediction
>
> 
>
```python
def pay(order_id, cents):
    key = str(uuid.uuid4())   # a fresh, random, unique string
    result = provider.charge(key, order_id, cents, "USD")
    save_payment(order_id, result)
```
>
> The provider charges the buyer $50.00, but the reply is lost and `pay` raises a timeout. The buyer clicks **Pay** again, and this time everything works.
>
> How many charges does the provider hold? How many does your database hold?

> [!check]- Answer & Why  
> **Two charges and one record.** The second click ran `uuid4()` again, so the provider saw a key it had never seen and treated it as a new purchase.
>
> The first charge is the **orphaned charge** from ch01.it05: real money moved and your records don't mention it.
>
> Sending a key was not enough. It has to be the **same** key, which means it must be stored somewhere that survives the failure.

---

### Conceptual Why + Worked Example

#### Why you can't just "commit both together"

You want two things to happen as one: the provider charges, and your database records it. A database transaction can't do that, because rollback cannot pull money back from another company.

A protocol called **two-phase commit** asks every participant to promise "I am ready," then tells all of them to commit. It needs every participant to support that promise step. An ordinary payment API offers only "do this," so it is not a practical option here.

Keeping your transaction open during the call doesn't help either. If the process crashes, the database rolls your record back, but the charge stays.

So you accept that there are two separate systems, and you make **repeating the call safe**.

#### Idea 1: Idempotent operation

An operation is **idempotent** if doing it several times has the same effect as doing it once.

| Operation | Run twice | Idempotent? |
| --- | --- | --- |
| `SET status = 'succeeded'` | Still `succeeded` | Yes |
| `SET balance = balance + 5000` | Adds 10000 | No |
| "Charge $50.00" | Two charges | No |
| "Charge $50.00, key `K`" (provider supports keys) | One charge | Yes, while `K` is remembered |

An **idempotency key** is a unique string you attach to a request. A provider that supports it recognizes a repeat and does not perform the operation again.

The second row is also why a bare mutable `balance` column is unsafe for money: a retried update silently adds value and leaves no trace of why.

#### Idea 2: One key per business intent

A **business intent** is one thing the business wants to happen once, such as "collect payment for order A17."

| Situation | Key |
| --- | --- |
| Retry after a timeout | **Same** |
| Process restarted | **Same** |
| Buyer double-clicks Pay | **Same** |
| A different order for the same amount | New |
| Card definitely declined, buyer chooses another card | New (a new intent) |

A key belongs to the **intent**, never to the attempt. "A new key for every attempt" switches the protection off.

#### Idea 3: Persist intent before calling

**Persist** means save it where a crash can't erase it. Write a row holding the key, amount, currency and status `pending`, **COMMIT**, and only then call.

```mermaid
sequenceDiagram
    participant S as Your service
    participant D as Your database
    participant P as Provider
    S->>D: 1. Save intent with key K, then COMMIT
    S->>P: 2. Charge 5000 USD cents with key K
    P->>P: Money moves once
    P--xS: Reply is lost
    Note over S,D: Timeout or crash. Row still says pending
    S->>D: 3. Read the row and recover key K
    S->>P: 4. Same request with same key K
    P-->>S: The original charge, no new money
    S->>D: 5. Mark succeeded and post entry, one COMMIT
```

#### The provider does not remember forever

For its v1 API, Stripe says keys are removed automatically once they are at least 24 hours old, and a reused key that has been removed counts as a new request. Adyen documents a minimum validity of 7 days from the first submission. [docs.stripe.com](https://docs.stripe.com/docs/idempotency)[docs.adyen.com](https://docs.adyen.com/development-resources/api-idempotency)

These numbers differ between providers and can change, so read your provider's current documentation. Your rule:

- **Inside the window** (with a safety margin): resend with the saved key.
- **Outside it:** do not resend. **Query before deciding**, which means asking the provider what exists under your business reference.

#### Worked example: a $50.00 marketplace order

The platform keeps a 10% fee and owes the seller the rest. The program runs as written, using a fake provider and a fake clock. Amounts are integer cents, never floats.

```python
import sqlite3, uuid

HOUR = 3600
WINDOW = 24 * HOUR   # from YOUR provider's documentation
MARGIN = 1 * HOUR    # stop resending early
now = 0              # fake clock, in seconds

class Timeout(Exception): pass
class Crash(Exception): pass

class FakeProvider:
    def __init__(self):
        self.charges, self.keys, self.lose_reply = [], {}, 0
    def charge(self, key, ref, amount, currency):
        seen = self.keys.get(key)
        if seen and now - seen[0] < WINDOW:
            result = seen[1]                      # remembered: no new money moves
        else:
            result = {"id": f"ch_{len(self.charges) + 1}", "ref": ref,
                      "status": "succeeded"}
            self.charges.append(result)           # money moves
            self.keys[key] = (now, result)
        if self.lose_reply:
            self.lose_reply -= 1
            raise Timeout()                       # it happened, but you never hear
        return result
    def find_by_ref(self, ref):
        return [c for c in self.charges if c["ref"] == ref]

provider = FakeProvider()
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE payment_intents (
  business_ref TEXT PRIMARY KEY,          -- one row per intent
  idem_key     TEXT NOT NULL UNIQUE,      -- one key per row
  amount       INTEGER NOT NULL CHECK (amount > 0),
  currency     TEXT NOT NULL,
  created_at   INTEGER NOT NULL,
  status       TEXT NOT NULL CHECK (status IN ('pending','succeeded','failed')),
  charge_id    TEXT);
CREATE TABLE entries  (business_ref TEXT PRIMARY KEY);
CREATE TABLE postings (business_ref TEXT, account TEXT, amount INTEGER, currency TEXT);
""")

# STEP 1: save the intent and COMMIT before any call
def start_payment(ref, amount, currency):
    with db:  # COMMITs when the block ends
        # if the intent already exists, keep its ORIGINAL key
        db.execute("""INSERT INTO payment_intents
            (business_ref, idem_key, amount, currency, created_at, status)
            VALUES (?,?,?,?,?,'pending') ON CONFLICT (business_ref) DO NOTHING""",
            (ref, str(uuid.uuid4()), amount, currency, now))
    saved = db.execute("SELECT amount, currency FROM payment_intents WHERE business_ref=?",
                       (ref,)).fetchone()
    if saved != (amount, currency):
        raise ValueError("same intent, different money: this is a bug")

# STEPS 2-4: call or retry, always from the saved row
def finish_payment(ref, crash_before_record=False):
    key, amount, currency, created_at, status = db.execute(
        """SELECT idem_key, amount, currency, created_at, status
           FROM payment_intents WHERE business_ref=?""", (ref,)).fetchone()
    if status != "pending":
        return status                             # already decided: no call
    # age from created_at is cautious: the provider first saw the key later
    if now - created_at < WINDOW - MARGIN:
        try:
            result = provider.charge(key, ref, amount, currency)  # no DB transaction open
        except Timeout:
            return "pending"                      # unknown, NOT failed
    else:                                         # key may be forgotten: only look
        found = provider.find_by_ref(ref)
        if not found:
            return "needs_review"                 # a person checks; row stays pending
        result = found[0]
    if crash_before_record:
        raise Crash()                             # simulated process death
    if result["status"] == "declined":            # definitive failure
        with db:
            db.execute("""UPDATE payment_intents SET status='failed'
                          WHERE business_ref=? AND status='pending'""", (ref,))
        return "failed"
    record_success(ref, amount, currency, result["id"])
    return "succeeded"

# STEP 5: status change and journal entry commit together
def record_success(ref, amount, currency, charge_id):
    fee = amount // 10                            # declared rule: fee rounds down
    with db:
        cur = db.execute("""UPDATE payment_intents SET status='succeeded', charge_id=?
                            WHERE business_ref=? AND status='pending'""", (charge_id, ref))
        if cur.rowcount == 0:
            return                                # another caller already recorded it
        db.execute("INSERT INTO entries VALUES (?)", (ref,))
        db.executemany("INSERT INTO postings VALUES (?,?,?,?)", [
            (ref, "provider_receivable",  amount,          currency),  # debit
            (ref, "seller_payable",       -(amount - fee), currency),  # credit
            (ref, "platform_fee_revenue", -fee,            currency)]) # credit

# Lost reply, then a crash, then the buyer clicks Pay again
start_payment("order-A17", 5000, "USD")
provider.lose_reply = 1
print(finish_payment("order-A17"))                # pending
try:
    finish_payment("order-A17", crash_before_record=True)
except Crash:
    print("crashed")
start_payment("order-A17", 5000, "USD")           # second click: same row, same key
print(finish_payment("order-A17"))                # succeeded
print(finish_payment("order-A17"))                # succeeded, without calling
print(len(provider.charges),
      db.execute("SELECT COUNT(*), SUM(amount) FROM postings").fetchone())
# prints: 1 (3, 0)  -> one charge, three posting lines, summing to zero
```

The two small ledger tables stand in for the schema you built in ch02.it07. In that system, call your single posting function inside the step 5 transaction.

#### Why a crash anywhere is covered

| Crash or lost reply | What survives | Next run does | Charges |
| --- | --- | --- | --- |
| Before step 1 commits | Nothing | Starts fresh | 1 |
| After commit, before sending | `pending` row | Sends with saved key | 1 |
| Provider charged, no reply | `pending` row | Resends with saved key | 1 |
| Reply received, not recorded | `pending` row | Resends with saved key | 1 |
| After step 5 commits | `succeeded` row | Makes no call | 1 |

The resends in this table assume you are still inside the retention window.

Something must call `finish_payment` again. Here it is the buyer's retry or a restarted job. This unit assumes such a caller exists and does not cover how to find stuck rows automatically.

---

### Faded Example

Support approves a **$12.00 partial refund** on order A17. Later it may approve a second $12.00 refund on the same order. Your policy returns the 10% fee in proportion.

A refund is a new event with its own intent. `refund_intents` is like `payment_intents`, plus an `order_ref` column.

> [!question] Fill blanks ① to ⑧
>
> 
>
```python
def start_refund(refund_request_id, order_ref, cents, currency):
    with db:
        db.execute("""INSERT INTO refund_intents
            (business_ref, order_ref, idem_key, amount, currency, created_at, status)
            VALUES (?,?,?,?,?,?,'pending') ON CONFLICT (business_ref) DO NOTHING""",
            (①, order_ref, str(uuid.uuid4()), cents, currency, now))
    # ②: what must be true at this line, before any call?

def finish_refund(ref):
    row = load_refund(ref)
    if row.status != "pending":
        return row.status
    if now - row.created_at < WINDOW - MARGIN:
        result = provider.refund(key=③, ref=ref, amount=row.amount)
    else:
        result = ④
    # ... handle timeout, not found and definite failure as before ...
    with db:
        cur = db.execute("""UPDATE refund_intents SET status='succeeded'
                            WHERE business_ref=? AND ⑤""", (ref,))
        if cur.rowcount == 1:
            post(ref, [("seller_payable",       ⑥),
                       ("platform_fee_revenue", ⑦),
                       ("provider_receivable",  ⑧)])
```

> [!check]- Answer & Why
>
> 1. `refund_request_id`. Using `order_ref` would merge two legitimate $12.00 refunds into one, so the buyer would be short $12.00.
> 2. The row is **committed**. Leaving the `with` block does that. A crash now leaves evidence and a key.
> 3. `row.idem_key`, read from the database. A fresh `uuid4()` here could refund twice.
> 4. A lookup such as `provider.find_refund_by_ref(ref)`. It only reads, so it cannot move money.
> 5. `status='pending'`. Only one caller can win this change, so the entry is posted once.
> 6. `+1080`, a debit that reduces what you owe the seller.
> 7. `+120`, a debit that reduces fee revenue.
> 8. `-1200`, a credit that reduces what the provider owes you.
>
> Check: $1080 + 120 - 1200 = 0$. The original entry is untouched. The refund is a new entry.

---

### Boundary Conditions & Failure Modes

| Situation | Why the key alone fails | What to do |
| --- | --- | --- |
| Retry after the retention window | The provider may treat it as new | Query by your reference. If still unsure, leave `pending` and have a person compare it with the provider's records |
| Provider returns a saved error | Stripe v1 returns the first saved response for a key, even a 500 server error | Retrying may repeat the error forever. Query, and don't switch keys while the outcome is unknown |
| You change the amount but reuse the key | Stripe rejects a repeat whose parameters differ from the original | Build every retry from the saved row |
| You switch to a second provider after a timeout | It has never heard of your key | Settle the first outcome before going elsewhere |
| Two callers send the same key at once | One may get an "in progress" or conflict error | Treat it as unknown. The conditional update still allows one ledger entry |
| Provider has no idempotency keys | A lookup followed by a send has a check-then-act gap | Ensure only one sender per intent, query first, and don't resend blindly |
| Several refunds on one order | Different keys are different intents, so together they can exceed the charge | Check the total (pending plus succeeded) while holding a lock on the order row [docs.stripe.com](https://docs.stripe.com/api/idempotent_requests?++lang=node)[docs.stripe.com](https://docs.stripe.com/docs/idempotency) |

**The backstop.** Your records are not the money. Providers issue **settlement files**, lists of what actually moved. Comparing them with your ledger later *detects* mistakes. The key helps *prevent* them.

**Not solved here.** The repeated *incoming* webhook from ch01.it05 is the other half of that crime scene. Your outbound key does nothing to stop your own code from processing an incoming message twice.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Repair the payout job
>
> 
>
```python
for attempt in range(3):
    key = f"payout-{payout_id}-{attempt}"
    try:
        result = provider.payout(key, seller_id, 4500)
        save(payout_id, result)
        break
    except Timeout:
        continue
```
>
> (a) The provider performs every request. The first two replies are lost and the third arrives. How much money leaves, and how much is recorded?
>
> (b) Rewrite the procedure in numbered steps.
>
> (c) Your fixed version saves the intent Monday at 10:00, the call times out, and the server stays down until Wednesday 09:00. Keys last 24 hours. What happens now?

> [!check]- Answer & Why  
> **(a)** $135.00 leaves and $45.00 is recorded. The attempt number makes three different keys, so the provider sees three payouts.
>
> **(b)**
>
> 1. Save the intent (`payout_id` as unique reference, one key, 4500, currency, `pending`) and commit.
> 2. Read the row. If it isn't `pending`, stop.
> 3. If inside the window, send using the saved key. A timeout leaves it `pending`.
> 4. On success, change `pending` to `succeeded` and post the journal entry in one transaction.
> 5. On definite failure, mark `failed`. A deliberate new payout is a new intent.
>
> **(c)** The row is 47 hours old, so **do not resend**. Look up the payout by your reference. If found, record it. If not found, keep it `pending` for a person to check. Elapsed time does not prove failure.

> [!question] Problem 2 (transfer): Points for gift cards  
> A loyalty app exchanges 2,000 points for a $20 gift card bought from an outside issuer. The issuer remembers keys for **1 hour**. A user may redeem twice in one day. A colleague proposes `key = user_id + "20USD" + today's date`.
>
> What is wrong with that key? Design the flow, including what happens to the points during a timeout.

> [!check]- Answer & Why  
> **The key is wrong** because it describes what the request looks like, not the intent. Two real redemptions on one day would share it, so the second card would never be issued.
>
> **Design**
>
> 1. Give each redemption request its own ID. A double-click or retry must carry that same ID.
> 2. In **one transaction**, place a hold on 2,000 points and save the `pending` intent with its key. The hold stops those points being spent twice.
> 3. Commit, then call the issuer.
> 4. **Success:** capture the hold, mark `succeeded` and post the entry, all in one transaction.
> 5. **Definite failure:** release the hold and mark `failed`.
> 6. **Unknown:** keep the hold. Releasing it could let the user keep the points *and* receive the card. Retry with the same key within the hour, leaving a margin. After that, only query.
>
> This hold must not expire automatically while the outcome is unknown.
>
> The procedure carries over because the problem is the same: value controlled by someone else, and a reply that may never arrive.

---

### Retention Anchors

**Decision triggers**

- About to call something that moves value? **Save the intent and commit first.**
- About to retry? **Load the saved key and check its age.**
- Timed out? The status stays **`pending`**.

**Invariants** (rules that must always hold)

- One business intent has one row and one key.
- The key is committed before the first send.
- No resend once the key may have been forgotten.
- One successful intent has one journal entry, and its lines sum to zero.

**Error traps**

| Trap | Result |
| --- | --- |
| New key per attempt | Duplicate charges |
| "The provider will remember it" | A late retry becomes a new charge |
| Call first, save later | Orphaned charge |
| Treat a timeout as failure | Money moved but marked as not moved |
| One key per order when an order has several intents | Legitimate operations swallowed |

**One sentence to keep:** save the key first, reuse it while the provider still remembers it, and after that look before you act.
