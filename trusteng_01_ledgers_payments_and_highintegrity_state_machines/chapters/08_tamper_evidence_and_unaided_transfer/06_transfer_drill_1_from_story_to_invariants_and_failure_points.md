## Transfer Drill 1: From Story to Invariants and Failure Points

### Advance Organizer

**Goal.** You will take a workflow you have not seen, written as an ordinary story, and produce:

- the parties, accounts and states,
- the statements that must always hold, and
- every place where a retry, race or crash could lose or duplicate value.

**When to use this.** Use it before writing any table or endpoint, whenever value (money, credits, seats, points) is promised between parties and some step depends on an outside system.

**Refreshers**

- **Executable invariant check:** turn each way value can go wrong into a query that returns the offending rows.
- **Saga:** a series of local commits, with compensating actions (new steps that offset earlier ones) if a later step fails.
- **Three-way match:** compare your ledger, the provider's report and the bank statement, because each can be wrong on its own.
- **Entitlements as ledger units:** lessons or seats can be posted like a currency, balancing to zero within their own unit.

**Three new terms**

| Term | Plain meaning | Output |
| --- | --- | --- |
| **Workflow decomposition** | Breaking a story into who owes whom, what moves, and what changes state | Parties, units, accounts, events, states |
| **Invariant inventory** | The written list of everything that must be true | Sentences, each with a check |
| **Failure-point inventory** | The written list of every gap where something can go wrong | Location, trigger, damage, broken invariant |

> [!question] Entry Prediction  
> A student pays $100.00 for 3 lessons. The payment provider sends a **webhook** (an HTTP request telling you something happened). Its signature has already been verified. This handler runs inside one transaction at READ COMMITTED, with no uniqueness constraints:
>
> 
>
```python
def on_payment_webhook(event):
    purchase = get_purchase(event["purchase_id"])
    if purchase.status != "paid":
        post_payment_entry(purchase)   # balanced: +10000 / -10000
        grant_lessons(purchase, 3)
        set_status(purchase, "paid")
    commit()
```
>
> The provider delivers the webhook twice at the same moment. (1) What does the student end up with? (2) Will a trial balance (checking that all postings sum to zero) detect it?

> [!check]- Answer & Why
>
> 1. **Six lessons and two payment entries.** Both transactions can read "not paid" before either commits. The second status update waits for the first and then overwrites the same value, so its inserts still commit. This is a check-then-act gap.
> 2. **No.** Each entry balances, so two of them also balance. Zero-sum shows that each entry is internally consistent. It does not show that the entry should exist, or exist only once.
>
> A verified signature shows who sent the message. It does not show that this is the first delivery.

### Conceptual Why + Worked Example

#### Why you start with promises

It is tempting to begin with a `purchases` table, a `wallets.balance` column and a `POST /buy` endpoint. That design can only hold what those names mention. No endpoint is called "the platform still owes this student two lessons" or "the provider kept a fee".

A mutable `balance` column is also unsafe as the record of money. Overwriting it destroys the history, concurrent writes can lose updates, and a wrong number cannot explain itself. A stored balance is acceptable only as a copy of the journal, maintained in the same transaction and checked by recomputation.

So work in this order:

```mermaid
flowchart LR
    A[1 Parties and promises] --> B[2 Units and movements]
    B --> C[3 Accounts and entries]
    C --> D[4 States and events]
    D --> E[5 Invariant inventory]
    E --> F[6 Failure-point inventory]
    F -->|new question found| A
```

Promises tell you which accounts exist. Accounts and states tell you what must be true. What must be true tells you what a failure would damage.

#### The story

> A tutoring platform sells a pack of 3 lessons for $100.00. An external provider charges the card and deducts a $3.20 fee before sending money to the platform's bank. Each time a lesson is taught, the platform keeps 15% and owes the tutor the rest. Students may refund unused lessons.

This resembles the marketplace order from Chapter 1: a buyer, a seller, a fee. The resemblance is misleading.

| Question | Marketplace order | Lesson pack |
| --- | --- | --- |
| When is value earned? | Around one delivery | Lesson by lesson, over weeks |
| What does the buyer hold? | A claim on goods | Countable credits that can be spent |
| What can race? | Payment, cancellation | Also two bookings for the last credit, and refund against teaching |

The familiar shape gives you a starting list. It does not replace a fresh analysis.

#### Steps 1 and 2: promises and units

| Promise | Why it matters |
| --- | --- |
| Provider owes platform the charged amount | The money is not in the bank yet |
| Platform owes student 3 lessons, backed by $100.00 | Payment is not revenue yet |
| Platform owes tutor a share per taught lesson | The debt begins at teaching, not at purchase |

There are two units: `USD`, stored as integer cents, and `LESSON`, a non-money unit.

Do not use floating-point numbers for either money or rates applied to money. Binary floats cannot represent most decimal fractions exactly, so `0.1 + 0.2` does not equal `0.3`, and errors can accumulate.

Integers alone do not settle division. $10000 = 3 \times 3333 + 1$, so the lesson values are **3334, 3333, 3333**. Rounding each third to 3333 on its own would strand 1 cent in the student's account.

#### Step 3: accounts and entries

| Account | Type | Meaning |
| --- | --- | --- |
| `provider_receivable` | Asset | Provider owes us |
| `bank` | Asset | Cash we hold |
| `prepaid:<pack>` | Liability | Untaught value owed to the student |
| `tutor_payable:<tutor>` | Liability | Earned, not yet paid out |
| `commission_revenue` | Revenue | Our 15% |
| `provider_fee` | Expense | Cost of card processing |

Debits are positive and credits are negative.

| Event | Postings (cents) | Sum | Why |
| --- | --- | --- | --- |
| Payment confirmed | receivable +10000, prepaid −10000 | 0 | We are owed cash and we owe lessons |
| Settlement received | bank +9680, fee +320, receivable −10000 | 0 | The provider's debt is discharged |
| First lesson taught | prepaid +3334, tutor −2834, revenue −500 | 0 | Part of what we owed the student is now earned |
| Tutor paid | tutor +2834, bank −2834 | 0 | Our debt to the tutor is discharged |

For the split, 15% of 3334 is 500.1. The declared mode is round half up, giving commission 500. The tutor gets $3334 - 500 = 2834$ **by subtraction**, so no cent can appear or vanish.

The `LESSON` unit moves alongside the money:

- **Grant:** issued −3, available +3 (same transaction as the payment entry)
- **Reserve** (booking): available −1, reserved +1
- **Consume** (taught): reserved −1, consumed +1 (same transaction as the money split)
- **Revoke** (refund): available −1, revoked +1

**Arithmetic check** after all three lessons are taught and paid out: the bank holds $9680 - 8500 = 1180$. Revenue minus fee is $1500 - 320 = 1180$. The two agree.

#### Step 4: states, events and who reports them

```mermaid
stateDiagram-v2
    state Purchase {
        [*] --> payment_pending
        payment_pending --> paid : provider confirms
        payment_pending --> failed : definitive decline
        paid --> disputed : chargeback opened
        disputed --> paid : dispute won
        disputed --> charged_back : dispute lost
    }
    state Lesson {
        [*] --> available
        available --> reserved : student books
        reserved --> available : booking cancelled
        reserved --> consumed : lesson taught
        available --> refund_pending : refund requested
        refund_pending --> refunded : provider confirms
        refund_pending --> available : definitive failure
    }
    state Payout {
        [*] --> requested
        requested --> sending : worker claims
        sending --> sent : provider confirms
        sending --> rejected : definitive failure
    }
```

Every in-flight state needs a **named resolver**, meaning the process responsible for moving it on. Here a recovery sweeper (a job that looks for stuck records) queries the provider about old `payment_pending`, `refund_pending` and `sending` rows, and escalates what it cannot resolve.

Drawing the states also exposes policy gaps. What if a chargeback (the cardholder's bank taking the money back) arrives after a lesson was taught? This design assumes the platform absorbs the loss and the tutor keeps the pay. Write such choices down, because they determine the entries and invariants.

#### Step 5: invariant inventory

Sweep five families so that you do not list only the obvious ones.

| ID | Family | Must be true |
| --- | --- | --- |
| I1 | Balance | Every entry sums to zero in each unit |
| I2 | Once | One business fact produces at most one entry |
| I3 | Agreement | A paid purchase has its payment entry and grant, and an unpaid one has neither |
| I4 | Bounds | No lesson or payable account is spent below what it holds |
| I5 | Agreement | A pack's prepaid money equals the value of its unused lessons |
| I6 | Bounds | Refunded value plus consumed value never exceeds the amount paid |
| I7 | Agreement, external | Ledger, provider file and bank statement agree, or a break is open |
| I8 | Evidence | Every change has an audit record, and the hash chain verifies |
| I9 | Agreement | Every committed fact that others must hear about has an outbox row |

Each needs a check that **returns rows only when something is wrong**. Assume `entries(id, kind, source_ref)`, `postings(entry_id, account, unit, amount)` and `lessons(id, pack_id, value_minor, status)`. Lesson status uses the state names above.

```sql
-- I1: HAVING filters groups after they are summed
SELECT entry_id, unit FROM postings
GROUP BY entry_id, unit HAVING SUM(amount) <> 0;

-- I2: COUNT(*) counts the rows in each group
SELECT kind, source_ref FROM entries
GROUP BY kind, source_ref HAVING COUNT(*) > 1;

-- I5: COALESCE turns "no rows" into 0, and || joins text
SELECT p.id FROM packs p
WHERE (SELECT COALESCE(-SUM(amount), 0) FROM postings
       WHERE account = 'prepaid:' || p.id AND unit = 'USD')
   <> (SELECT COALESCE(SUM(value_minor), 0) FROM lessons
       WHERE pack_id = p.id
         AND status IN ('available', 'reserved', 'refund_pending'));
```

For I2, `source_ref` must name the business fact (purchase 81, lesson 5), not the webhook's event ID. A provider could report one payment in two different events.

I5 ties two units together: each unit can balance perfectly while money and lessons disagree.

Some invariants must hold at every commit (I1, I2). Others may be false for a while and must become true **within a deadline** (I7, because settlement lags). State the deadline, or a permanent break looks the same as a normal delay.

#### Step 6: failure-point inventory

A failure needs a gap: between two systems, between a read and a write, between two writes, or between your record and someone else's. Ask these questions at each gap:

1. **Twice:** what if it is repeated?
2. **Together:** what if two run at once?
3. **Torn:** what if the process dies halfway?
4. **Unsure:** what if no answer comes back?
5. **Out of order:** what if a later event arrives first?
6. **Disagree:** what if the outside record differs?
7. **Altered:** what if stored history is changed?

```mermaid
sequenceDiagram
    participant S as Student
    participant A as App
    participant D as Database
    participant P as Provider
    participant W as Worker
    S->>A: Buy pack
    Note over S,A: F1 twice
    A->>P: Charge card
    Note over A,P: F2 torn or unsure
    P-->>A: Webhook
    Note over P,A: F3 twice, F4 out of order
    A->>D: Post entry and grant lessons
    S->>A: Book or refund
    Note over A,D: F5 and F6 together
    A->>D: Mark lesson taught
    D-->>W: Work to publish
    Note over D,W: F7 torn
    W->>P: Pay tutor
    Note over W,P: F8 unsure
    P-->>A: Settlement file
    Note over P,A: F9 disagree
```

| ID | Concrete failure | Damage | Breaks |
| --- | --- | --- | --- |
| F1 | Double click creates two purchases and two charges | Student pays twice | I2 by intent |
| F2 | Card is charged, then the app crashes before recording anything | Orphaned charge: money taken, no lessons | I7 |
| F3 | Duplicate webhooks both pass the status check | Six lessons, doubled receivable | I2, I7 |
| F4 | Chargeback notice arrives before the payment success is processed | Notice dropped as "illegal", lessons later granted | I7 |
| F5 | Two bookings spend the last credit | 4 lessons from a pack of 3 | I4 |
| F6 | Refund races with "lesson taught" on one lesson | Value returned to student **and** paid to tutor | I5, I6 |
| F7 | "Taught" commits, crash before publishing the payout message | Tutor never paid, no error shown | I9 |
| F8 | Payout call times out and is retried blindly | Tutor paid twice | I2, I7 |
| F9 | Settlement file shows a different fee, or lacks a charge | Books differ from real money | I7 |
| F10 | Operator edits a posted amount | History silently rewritten | I8 |

Note on I2 for F1: two purchase IDs look distinct to the query. The check must be at the level of **one business intent**, such as one checkout key. Add that column, or the inventory has a blind spot.

#### Two failures traced in detail

**F5, the double-spend race.** One credit is left, and the balance is derived by summing postings.

| Time | Booking A | Booking B |
| --- | --- | --- |
| 1 | Reads available = 1 |  |
| 2 |  | Reads available = 1 |
| 3 | Inserts reservation, commits |  |
| 4 |  | Inserts reservation, commits |

The result is −1. An append-only journal preserves history, but it does **not** by itself prevent races. Locking the existing posting rows would not block a new insert.

**F7 and the tempting fix.** Publishing before committing only reverses the bug: a payout can be requested for a lesson whose transaction rolled back. Two-phase commit (2PC) is not a practical escape here, because it requires every participant to support "prepare, then wait for my decision". External payment APIs generally offer no such step to your coordinator. A card authorization reserves funds but is not a 2PC participant.

For F9, picture this settlement line:

```text
reference,type,gross,fee,net
ch_91,payment,100.00,3.50,96.50
```

The ledger expected a fee of 3.20 and net 96.80. The 30-cent difference is a **mismatch** to be raised as a break and explained. It must never be absorbed by editing the original entry.

F10 also has a subtlety: a hash chain detects edits, but someone who rewrites the entry and every later hash can evade it unless an external anchor holds an earlier hash.

### Faded Example

> All-or-nothing crowdfunding. A campaign seeks $1,000.00 in 30 days. Each backer pledges $50.00, and the provider **authorizes** the card (reserves funds without taking them). If the goal is met by the deadline, pledges are **captured** (actually charged). Otherwise they are released. The platform keeps 5%, and the creator gets the rest. The provider's fee is $1.75 per capture, paid by the platform. In this story, an authorization expires after 7 days.

**Given:** the parties are backer, creator, platform, provider and bank. The unit is `USD`.

> [!question] Fill the gaps  
> **A. Entries.** Complete them in cents.
>
| Event | Postings |
| --- | --- |
| Pledge authorized | ______ |
| Pledge captured | receivable +5000, ______, ______ |
| Settlement received | ______, ______, receivable −5000 |
>
> **B. Pledge states.** `authorized → capture_pending → captured`. Name at least three other states or exits, and the resolver for `capture_pending`.
>
> **C. Invariants.** (1) Each pledge is captured at most once. (2) No capture happens unless ______. (3) Creator payout never exceeds ______.
>
> **D. Failure points.** Complete these and add two of your own.
>
| Trigger | Damage |
| --- | --- |
| Deadline job runs twice | ______ |
| ______ | Capture attempted on a dead authorization |
| Backer cancels while capture is starting | ______ |

> [!check]- Answer & Why  
> **A.**
>
> - Authorization: **no money entry**. No value has changed hands. Keep a hold record instead.
> - Capture: receivable +5000, creator_payable −4750, platform_revenue −250.
> - Settlement: bank +4825, provider_fee +175, receivable −5000.
>
> After paying the creator, the bank keeps $4825 - 4750 = 75$, which equals revenue 250 minus fee 175.
>
> **B.** `released` (goal missed), `cancelled` (backer withdrew), `expired` (authorization lapsed), `capture_failed` (definitive decline). A recovery sweeper resolves `capture_pending` by querying the provider and escalates if it cannot. A timeout alone is not evidence of failure.
>
> **C.** (2) The campaign was decided successful, at or after the deadline, and the pledge is still valid. (3) The creator's captured share minus earlier payouts and reversals.
>
> **D.**
>
> - Job runs twice: backers may be charged twice.
> - The campaign (30 days) outlives the authorization (7 days). This is a failure built into the normal timeline, with no crash needed. The story needs a policy, such as re-authorizing or saving the card to charge later, and each option adds new events to decompose.
> - Cancel against capture: the backer is shown "cancelled" but is charged. Both changes must not win.
>
> **Further points:** a pledge arrives while the deadline job totals the pledges; captures partly fail after success is declared, leaving less than $1,000.00 (a policy gap); the creator payout times out; a chargeback arrives after payout.

### Boundary Conditions & Failure Modes

| The procedure fails when... | Symptom | Repair |
| --- | --- | --- |
| The story omits actors | Support staff refund from the provider's dashboard and your app never calls anything | Ask who else can move value: people, batch jobs, providers |
| Time is not listed as an event | Expiry, deadlines and settlement lag are missed | Ask what changes if nobody does anything |
| Policy is undecided | No correct entry can be written | Record a default and its owner |
| Invariants are vague | "Balances are correct" cannot be tested | Name the rows that would prove it false |
| Only the success path is drawn | No states for declines, disputes or reversals | Give every state-by-event pair an answer |
| The list is treated as proof | An unlisted gap stays invisible | Revisit it when a feature, party or provider changes |

An inventory is a list of what you have examined, not proof that nothing else exists. This drill also holds the authentication boundary fixed: callers are identified and webhook signatures are verified. Stolen credentials and fraudulent but authorized actions need separate analysis.

The inventory says **what** must be prevented or detected. Choosing and defending a specific mechanism for each item is the next drill.

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening either answer.

> [!question] Problem A: electric-vehicle charging  
> A driver starts a session in your app, and $40.00 is authorized on their card. A station owned by a third party delivers power and later sends a webhook with the final cost. You capture that cost, keep 10% (round half up) and owe the station owner the rest. The provider sends webhooks and a daily settlement file.
>
> Produce: (1) the capture entry for a $23.45 session, (2) session states, (3) at least five invariants, (4) at least six failure points, each with its damage.

> [!check]- Answer & Why  
> **1. Entry.** 10% of 2345 is 234.5, which rounds half up to 235. The station share is $2345 - 235 = 2110$. Postings: receivable +2345, station_payable −2110, commission −235. Sum: 0.
>
> **2. States.** For example: `authorizing → authorized → charging → capture_pending → captured`, with exits `declined`, `released`, `expired` and `needs_review`. Each in-flight state needs a resolver, including `charging` when no final webhook ever arrives.
>
> **3. Invariants**
>
> - At most one capture per session.
> - Captured amount equals station share plus commission.
> - Captured amount does not exceed the authorized amount.
> - Every hold is captured or released within a stated deadline.
> - Every delivered session ends in a capture or an open review item.
> - Ledger, settlement file and bank agree, or a break is open.
>
> **4. Failure points**
>
| Gap | Damage |
| --- | --- |
| Start tapped twice | Two holds |
| Final-cost webhook delivered twice | Double capture |
| Same session resent with a different cost | Wrong or second charge, so the conflict needs review |
| Webhook never arrives | Power given away, hold lingers |
| Webhook arrives after the authorization expires | Capture fails |
| Cost is above $40.00 | Shortfall with no agreed owner (policy gap) |
| Capture times out | Blind retry may charge twice, assuming failure may lose the sale |
| Crash between recording capture and publishing the owner notice | Owner's system never learns of it |
| Hold-expiry job races with capture | Hold released and also charged |
>
> **Why this counts:** a strong answer includes failures where nothing crashes (cost above the hold, expiry) and notices that the station's meter report is an external claim that can be wrong.

> [!question] Problem B (transfer): loyalty points to airline miles  
> Members convert your points into a partner airline's miles at 3 points to 2 miles. You call the partner's API. The partner sends webhooks and a monthly report. No money moves at transfer time. A member with 1,000 points asks to transfer all of them.
>
> Decompose this. What moves, what must be true, what is the most dangerous failure, and which habit from the payment examples does **not** carry over directly?

> [!check]- Answer & Why  
> **Movement.** $1000 = 333 \times 3 + 1$, so 999 points become 666 miles and **1 point stays with the member**. This assumes the policy allows only whole blocks of 3.
>
> Each unit balances separately, linked through a conversion position account:
>
> - `POINTS`: member −999, conversion_position +999
> - `MILES`: conversion_position −666, partner_delivery +666
>
> Points should be reserved while the outcome is pending, and these entries posted on the partner's confirmation.
>
> **Invariants**
>
> - Each unit sums to zero.
> - For each transfer, $\text{miles} \times 3 = \text{points} \times 2$, using the ratio recorded on that transfer.
> - Available points are never negative.
> - Each transfer ends either confirmed or released, never both.
> - The partner report and your ledger match one to one within a deadline.
> - History is append-only and verifiable.
>
> **Most dangerous failure.** The call times out, you release the reserved points, and the partner had in fact issued the miles. The member now has the miles **and** the points. A timeout is an unknown outcome, so release requires definitive evidence.
>
> **Other gaps:** double tap; transfer racing a redemption for the same points; duplicate webhook; crash between your commit and your message to the partner; a ratio change while the transfer is pending; a later reversal by the partner.
>
> **What does not carry over.** There is no bank statement, so there is no third witness for the miles. You have your ledger and the partner's report. The monthly cycle also means the deadline for a match must allow for that lag, while the pending state still needs earlier queries if the partner supports them.

### Retention Anchors

**Order of work:** promises → units → accounts → states → invariants → gaps.

**Decision triggers**

| When you see... | Ask |
| --- | --- |
| "The platform will..." | Which account records that debt? |
| A call to another company | What if the answer never comes? |
| A webhook | Twice? Early? Never? |
| "Check, then write" | What if two pass the check? |
| Commit, then send | What if the process dies between them? |
| Division or a percentage | Where does the remainder go? |
| A deadline or expiry | Who acts when time passes? |

**Invariant families:** Balance, Once, Bounds, Agreement, Evidence.

**Gap questions:** Twice, Together, Torn, Unsure, Out of order, Disagree, Altered.

**Error traps**

- Starting from tables and endpoints hides debts that no endpoint names.
- Balanced does not mean correct: a duplicate entry balances perfectly.
- A familiar story can hide new timing, new units and new races.
- A timeout does not mean failure.
- An invariant without a query, and a deadline where it needs one, is only a hope.
