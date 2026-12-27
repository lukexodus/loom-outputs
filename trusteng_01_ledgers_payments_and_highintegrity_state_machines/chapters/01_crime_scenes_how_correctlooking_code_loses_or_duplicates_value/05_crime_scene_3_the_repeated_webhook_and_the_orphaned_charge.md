## Crime Scene 3: The Repeated Webhook and the Orphaned Charge

### Advance Organizer

**Where you are.** This is Chapter 1, where code that looks correct loses or duplicates value. This crime scene sits on the boundary between your system and a payment provider.

**What you need:**

- **Transactions from your program (ch00.it05):** changes made inside one transaction are saved together at commit, or not at all.
- **Requests, responses and webhooks (ch01.it02):** you send the provider a request and get a response; later the provider calls *your* server with a webhook and waits for your response.

**The problem.** Your database and the provider's system save their changes separately. You will reproduce two failures that follow from this: one credits a customer twice, and the other charges a customer and leaves you with no record of it.

> [!question] Entry Prediction  
> A **handler** is the function that runs when a webhook arrives. This one adds a top-up to a user's wallet, commits, then replies `200` (the HTTP code for success).
>
> 1. The commit succeeds, but the `200` reply is lost on the network. A top-up of USD 50.00 started from a wallet of 0. What might the balance be a few minutes later?
> 2. Your checkout code charges the card inside `try`, saves a record, and refunds in `except`. The program is forcibly stopped after the charge and before the save. Which line runs next?

> [!check]- Answer & Why
>
> 1. **USD 100.00.** The provider never saw your success reply, so it sends the webhook again. The handler adds 50.00 again.
> 2. **None of them.** `except` is an instruction your running program carries out. A stopped program carries out no instructions, so there is no record and no refund.

### Concrete-to-Abstract Model

#### The grounded case

Maya tops up her wallet with USD 50.00, stored as the integer `5000` with the code `USD`. The provider charges her card once, and her wallet ends up with `10000`.

Later she tops up USD 20.00. Your server charges her card, then stops during a routine restart before saving anything. Her bank shows the payment. Your database shows nothing.

#### Picture 1: one event, two deliveries

```mermaid
sequenceDiagram
    participant P as Provider
    participant H as Your webhook handler
    participant D as Your database
    P->>H: evt_1 says pay_A succeeded (delivery 1)
    H->>D: Add 5000, mark succeeded, COMMIT
    D-->>H: Saved
    H--xP: 200 OK is lost on the way
    Note over P: No success reply seen, so send again
    P->>H: evt_1 says pay_A succeeded (delivery 2)
    H->>D: Add 5000, mark succeeded, COMMIT
    D-->>H: Saved
    H-->>P: 200 OK
    Note over D: Balance is 10000 for one charge of 5000
```

**Duplicate delivery** means the same event reaches your handler more than once.

#### Picture 2: the gap after the charge

A **process** is one running copy of your program. When it **crashes** or is killed, it stops immediately, wherever it was.

```mermaid
sequenceDiagram
    participant A as Your app process
    participant P as Provider
    participant D as Your database
    A->>P: Charge 2000 USD (pay_B)
    P-->>A: Succeeded
    Note over P: The charge is now saved at the provider
    Note over A,D: CRASH WINDOW opens
    Note over A: Process dies here
    A--xD: INSERT and COMMIT never happen
    Note over D: No row for pay_B
```

A **crash window** is the stretch between two steps where stopping leaves one step done and the other not. An **orphaned charge** is a real charge at the provider with no matching record in your database.

#### The abstract shape

Both failures have the same structure: one side has saved something, and the other side does not know it.

| Who saved | Who doesn't know | What happens next | Damage |
| --- | --- | --- | --- |
| You (credit committed) | Provider (no reply seen) | It sends the event again | One charge, two credits |
| Provider (card charged) | You (process died first) | Nothing in your code remembers it | A charge, no credit |

The value-integrity invariant we want is:

> **Each successful charge at the provider has one local record and produces exactly one credit, however many messages arrive and wherever your process stops.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: reproduce both crimes

Save this as `crime3.py` in an **empty folder** and run `python3 crime3.py`. It uses only Python's standard library. It deletes and recreates `app.db` and `provider.db` in that folder.

The provider is simulated with its own database file. To keep runs repeatable, the script chooses the payment IDs; a real provider assigns them.

```python
import os, sqlite3, subprocess, sys

APP_DB, PROVIDER_DB = "app.db", "provider.db"   # two systems, two separate commits

def setup():
    for path in (APP_DB, PROVIDER_DB):
        if os.path.exists(path):
            os.remove(path)
    app = sqlite3.connect(APP_DB)
    app.executescript("""
        CREATE TABLE wallets (
            user_id TEXT, currency TEXT, balance_minor INTEGER NOT NULL,
            PRIMARY KEY (user_id, currency));
        CREATE TABLE payments (
            provider_payment_id TEXT PRIMARY KEY, user_id TEXT NOT NULL,
            amount_minor INTEGER NOT NULL, currency TEXT NOT NULL,
            status TEXT NOT NULL);
        INSERT INTO wallets VALUES ('maya', 'USD', 0);
    """)
    app.close()
    provider = sqlite3.connect(PROVIDER_DB)
    provider.execute("CREATE TABLE charges (id TEXT PRIMARY KEY, "
                     "amount_minor INTEGER, currency TEXT)")
    provider.close()

def provider_charge(payment_id, amount_minor, currency):
    """Stands in for the provider: it saves and commits on ITS side."""
    provider = sqlite3.connect(PROVIDER_DB)
    with provider:
        provider.execute("INSERT INTO charges VALUES (?, ?, ?)",
                         (payment_id, amount_minor, currency))
    provider.close()

def checkout(payment_id, user_id, amount_minor, currency, crash=False):
    app = sqlite3.connect(APP_DB)
    try:
        provider_charge(payment_id, amount_minor, currency)     # 1. money moves
        if crash:
            os._exit(1)                                         # process dies
        app.execute("INSERT INTO payments VALUES (?, ?, ?, ?, 'pending')",
                    (payment_id, user_id, amount_minor, currency))  # 2. record
        app.commit()                                            # 3. save
    except Exception:
        print("error handler ran")
        app.rollback()
        raise
    finally:
        app.close()

def handle_webhook(event):
    app = sqlite3.connect(APP_DB)
    with app:  # both UPDATEs commit together, or neither does
        row = app.execute(
            "SELECT user_id, amount_minor, currency FROM payments "
            "WHERE provider_payment_id = ?", (event["payment_id"],)).fetchone()
        if row is not None:
            user_id, amount_minor, currency = row
            app.execute(
                "UPDATE wallets SET balance_minor = balance_minor + ? "
                "WHERE user_id = ? AND currency = ?",
                (amount_minor, user_id, currency))
            app.execute(
                "UPDATE payments SET status = 'succeeded' "
                "WHERE provider_payment_id = ?", (event["payment_id"],))
    app.close()
    return 200  # "received, do not send again"

def show(path, sql):
    db = sqlite3.connect(path)
    rows = db.execute(sql).fetchall()
    db.close()
    return rows

if __name__ == "__main__":
    if sys.argv[1:] == ["crash"]:
        checkout("pay_B", "maya", 2000, "USD", crash=True)
        sys.exit(0)

    setup()
    print("--- Scene A: one charge, two deliveries")
    checkout("pay_A", "maya", 5000, "USD")
    event = {"event_id": "evt_1", "payment_id": "pay_A"}
    for delivery in (1, 2):
        handle_webhook(event)
        print("after delivery", delivery, show(APP_DB,
              "SELECT balance_minor, currency FROM wallets"))

    print("--- Scene B: crash between the charge and the save")
    child = subprocess.run([sys.executable, __file__, "crash"])
    print("exit code:", child.returncode)
    print("provider charges:", show(PROVIDER_DB, "SELECT * FROM charges"))
    print("local payments:  ", show(APP_DB,
          "SELECT provider_payment_id, status FROM payments"))
```

Output:

```text
--- Scene A: one charge, two deliveries
after delivery 1 [(5000, 'USD')]
after delivery 2 [(10000, 'USD')]
--- Scene B: crash between the charge and the save
exit code: 1
provider charges: [('pay_A', 5000, 'USD'), ('pay_B', 2000, 'USD')]
local payments:   [('pay_A', 'succeeded')]
```

#### Why each step matters

| Observation | Cause |
| --- | --- |
| Delivery 1 gives `5000` | The handler works correctly for one delivery. A single-delivery test passes. |
| Delivery 2 gives `10000` | `balance + 5000` adds again every time it runs. Nothing asks whether `pay_A` was already credited. |
| Status still reads `succeeded` | Writing the same status twice leaves no visible trace. |
| `os._exit(1)` is used | It ends the process at once, skipping `except` and `finally`, much like a forced kill. |
| `error handler ran` is missing | This is the evidence that no cleanup code ran. |
| `pay_B` appears only at the provider | The two systems never shared a commit. |

The amounts are exact integers, yet the balance is wrong by exactly 5000. Correct number types do not protect you from doing a correct addition twice. The balance column also cannot explain itself: `10000` from a repeated webhook looks the same as `10000` from two real top-ups.

#### Faded step 1: a tempting repair

> [!question] Does this guard work?  
> A teammate adds a check before the credit:
>
> 
>
```python
status = read_status(payment_id)      # SELECT
if status != 'succeeded':
    add_to_wallet()                   # UPDATE balance = balance + 5000
    mark_succeeded()                  # UPDATE status
commit()
```
>
> The database is PostgreSQL at READ COMMITTED. Two deliveries of `evt_1` run **at the same time**, starting from balance 0. Write an interleaving and predict the final balance.

> [!check]- Answer & Why  
> The balance can reach **10000**.
>
| Order | Delivery 1 | Delivery 2 |
| --- | --- | --- |
| 1 | reads `pending` |  |
| 2 |  | reads `pending` |
| 3 | adds 5000, marks, commits |  |
| 4 |  | adds 5000, marks, commits |
>
> This is the check-then-act gap. Delivery 2 acts on an answer that stopped being true. The guard stops a *later* repeat but not an *overlapping* one.

#### Faded step 2: close that gap

> [!question] Fill the two blanks  
> The check and the claim are now a single statement:
>
> 
>
```python
with app:
    cur = app.execute(
        "UPDATE payments SET status = 'succeeded' "
        "WHERE provider_payment_id = ? AND status = ____", (payment_id,))
    if cur.rowcount == ____:
        add_to_wallet()   # same connection, same transaction
```
>
> Why must both changes stay in one transaction?

> [!check]- Answer & Why  
> The blanks are `'pending'` and `1`.
>
> Only the delivery that actually changes `pending` to `succeeded` may credit. In PostgreSQL at READ COMMITTED, an overlapping second `UPDATE` of that row waits for the first transaction to finish. If the first committed, the second re-checks the `WHERE`, finds the row no longer `pending`, and changes 0 rows.
>
> If you committed the status *before* adding the money, you would open a new crash window: a payment marked `succeeded` that was never credited. Keeping them in one transaction means both happen or neither does.
>
> This repairs repeated success notices for one payment. It does nothing for the orphaned charge.

#### Faded step 3: does the webhook rescue the orphan?

> [!question] Trace it  
> After the script finishes, the provider sends `{"event_id": "evt_2", "payment_id": "pay_B"}` to the original `handle_webhook`. What changes, and what does the provider do next?

> [!check]- Answer & Why  
> Nothing changes locally. The `SELECT` finds no row, so the handler skips the work and still returns `200`. The provider takes that as "handled" and has no reason to retry. The handler has discarded a notice that could have revealed the orphan.
>
> The same drop can happen without any crash if a webhook arrives before checkout has committed its row. Returning an error would invite a retry and could cover that timing case. It would not repair a true orphan, because no row will ever appear and retries eventually stop.

#### Misconception 1: "My error handling covers a crash"

```python
try:
    charge = provider.create_charge(...)
    save(charge)
    db.commit()
except Exception:
    provider.refund(charge)
```

This handles some **errors reported to a running program**. It cannot handle the program ceasing to run, whether from a forced kill, a machine losing power, or the system stopping a process that used too much memory.

- **A transaction does not close the window.** `ROLLBACK` undoes your database changes, not a card charge. If the process died after `INSERT` but before `COMMIT`, the database would discard the row and the charge would still be orphaned.
- **A running handler may still not know.** If the request times out (you stop waiting for a response), the charge may or may not have happened.
- **Reordering moves the window.** Saving a `pending` row *before* charging means a crash leaves something to follow up. That row still cannot tell you whether the charge happened.

#### Misconception 2: "The provider resends only if my handler did nothing"

The provider cannot see your database. It decides using the replies it receives.

| What your handler did | What the provider saw | Can it send again? |
| --- | --- | --- |
| Crashed before commit | No success reply | Yes, and you need it to |
| Committed, then crashed before replying | No success reply | **Yes, although the credit exists** |
| Committed, reply lost | No success reply | **Yes** |
| Committed, replied too slowly | A timeout | **Yes** |
| Committed, replied in time | Success | Usually not, but providers can still deliver duplicates |

So "I received this again" tells you nothing about whether you already applied it. Your own saved data must answer that.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> "Our handler uses one transaction and replies `200` only after commit, so each top-up is credited once." Explain what this design does guarantee and where the conclusion fails.

> [!check]- Answer & Why  
> The transaction guarantees that **each run** saves all its changes or none. Replying after commit avoids telling the provider "done" before the work is saved.
>
> Neither limits **how many runs** happen. If the process dies after commit or the reply is lost, the event is sent again, and an unguarded `balance + amount` credits again.

> [!question] 2. Transfer: seller payouts  
> A job runs hourly to pay sellers:
>
> 
>
```python
if order.payout_status == 'unpaid':
    provider.send_payout(order.seller_id, order.amount_minor, order.currency)
    db.execute("UPDATE orders SET payout_status = 'paid' "
               "WHERE id = ? AND payout_status = 'unpaid'", (order.id,))
    db.commit()
```
>
> Where is the crash window? What happens on the next run? Does the condition in the `UPDATE` protect the money?

> [!check]- Answer & Why  
> The window runs from the provider accepting the payout to the commit. A crash there leaves money sent and the order still `unpaid`. This has the same shape as an orphaned charge. The next run then sends a **second payout**, so the missing record turns into duplicated value.
>
> The condition protects the **row**, not the **money**, because it runs after the payout. In faded step 2, the conditional update came first and the credit was in the same database transaction. A provider call cannot join that transaction. Two overlapping job runs could also both see `unpaid` and both pay, even with no crash.

> [!question] 3. Transfer: which entitlement is harmed?  
> An **entitlement** is something a user has the right to use, such as a subscription. A webhook handler runs one of these:
>
> - **A:** `UPDATE subscriptions SET plan = 'pro' WHERE user_id = ?`
> - **B:** `UPDATE subscriptions SET paid_days = paid_days + 30 WHERE user_id = ?`
>
> What does an immediate repeat do to each? Is the safer one always safe?

> [!check]- Answer & Why  
> **B** gives an extra 30 days, because it changes the value *relative to* what is there. **A** writes `pro` over `pro`, so an immediate repeat changes nothing in that column.
>
> A is not always safe. If the user cancels and the old event is then delivered again, A sets the cancelled user back to `pro`. Ask what has happened since the first delivery, not only whether the statement gives the same result twice in a row.

### Retention Anchors

**Core primitives**

- **Duplicate delivery:** one event reaches your handler more than once.
- **Crash window:** a gap where stopping leaves one step done and the next not.
- **Orphaned charge:** money charged at the provider, with no local record.

**Causal edges**

- Success reply not seen → provider sends again → unguarded addition credits twice.
- Charge succeeds → process dies before commit → orphaned charge.
- Separate check, then act → overlapping deliveries both pass the check.

**Boundary conditions**

- A transaction covers your database changes, not the provider's.
- `except` and `finally` cannot run in a process that has been killed.
- A conditional status update protects a credit only when the credit follows it in the **same transaction**.
- A `200` reply tells the provider to treat the event as received, so be careful about replying `200` to something you could not process.

**One question to ask of any money-moving code:** *If it stops between these two lines, or runs these lines twice, what does each system believe?*
