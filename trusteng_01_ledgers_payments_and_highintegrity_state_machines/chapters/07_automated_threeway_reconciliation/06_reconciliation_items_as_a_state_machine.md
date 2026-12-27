## Reconciliation Items as a State Machine

### Advance Organizer

**Goal.** Build a matcher that remembers what it has already decided. Running it again must never reopen a finished item or resolve one twice, and an item that stays late for too long must be escalated.

**What you already have**

- **Guarded transition** (ch05.it02): `UPDATE ... SET state = new WHERE state = expected`, then check the number of rows affected.
- **Classify the breaks** (ch07.it05): a disagreement is an item missing on one side, an amount or currency mismatch, or a timing difference.

**When this applies.** Use it whenever records from independent sources arrive at different times and someone may act on the differences.

**The running example.** A *payout* is one transfer in which the payment provider sends a batch of your money to your bank. You expect three records of it to agree: your ledger, the provider's report and your bank statement.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Item lifecycle** | Each thing being reconciled is a stored row that moves through `unmatched`, `matched`, `break` and `resolved`. |
| **Aging window** | How long an item may wait for a missing record before "probably just late" becomes "someone must look". |
| **Rerunnable matching** | Running the matcher again on the same records and the same date changes nothing. |

### The failure: a report with no memory

A common first design is a query, run each morning, that lists whatever does not agree today.

| Day | What happens | What the report shows |
| --- | --- | --- |
| 1 | The bank line for payout PO-7 has not arrived, which is normal | PO-7 missing |
| 2 | Still not arrived | PO-7 missing |
| 5 | Asha asks the provider to send the money again | PO-7 missing |
| 6 | Ben reads the same report | PO-7 missing |

> [!question] Entry Prediction  
> Name three questions that this report cannot answer. Which one could cost real money on Day 6?

> [!check]- Answer & Why
>
> 1. **How old is this problem?** Day 1 (harmless) and Day 5 (worrying) look identical.
> 2. **Has someone already handled it?** Ben cannot tell that Asha acted, so he may request the money a second time. This is the costly one.
> 3. **What happened to items that disappeared?** If the query reads only recent files, an old unsolved item can drop off the list without being solved.
>
> Regenerating the report recomputes the *differences*, but throws away the *decisions*. Reconciliation is not only a report. It is a set of long-lived items, and the report is a view of them.

### Conceptual Why + Worked Example

#### Step 1: Replace flags with one state

In ch05.it01 you saw scattered flags allow nonsense. Columns such as `is_matched`, `is_late` and `is_closed` can all be true at once. One `state` column can hold only one answer.

```mermaid
stateDiagram-v2
  state "break" as brk
  [*] --> unmatched
  unmatched --> matched : all three agree
  unmatched --> brk : records disagree
  unmatched --> brk : older than window
  brk --> resolved : late records agree
  brk --> resolved : correction recorded
  matched --> [*]
  resolved --> [*]
```

- `unmatched` means waiting, with nothing wrong yet.
- `matched` means all three records arrived and agree. It is terminal.
- `break` means a person needs to look.
- `resolved` means it was a break and has been closed with evidence. It is terminal.

A late item that finally agrees goes from `break` to `resolved`, not to `matched`. This keeps the fact that it was once a problem.

The complete state-by-event table is:

| Current state | Waiting, inside window | All three agree | Records disagree | Waiting, past window | Correction recorded |
| --- | --- | --- | --- | --- | --- |
| `unmatched` | stay | `matched` | `break` | `break` | reject |
| `matched` | no change | no change | cannot occur* | no change | reject |
| `break` | stay | `resolved` | stay | stay | `resolved` |
| `resolved` | no change | no change | no change | no change | same evidence: already applied; different: reject |

*The schema below allows only one line per source, and stored lines are never edited.

#### Step 2: Treat lateness and disagreement differently

- **Missing record:** time may fix it, so wait for the length of the window.
- **Different amounts or currencies:** time cannot change stored numbers, so make it a break immediately.

Compare integer minor units and the currency code exactly. A difference of one cent is a break. Do not use floating-point numbers, which cannot even represent `0.1 + 0.2` as exactly `0.3`. A "close enough" tolerance can hide a real shortfall.

#### Step 3: Store evidence and decisions separately

Assumptions: PostgreSQL, Python with the `psycopg2` library, and one line per source for each payout.

```sql
CREATE TABLE recon_item (
  payout_ref     text PRIMARY KEY,          -- one item per payout, forever
  opened_on      date NOT NULL,             -- the age is measured from here
  state          text NOT NULL DEFAULT 'unmatched'
                 CHECK (state IN ('unmatched','matched','break','resolved')),
  break_kind     text CHECK (break_kind IN ('mismatch','overdue')),
  resolution_ref text,
  CHECK ((state IN ('break','resolved')) = (break_kind IS NOT NULL)),
  CHECK ((state = 'resolved') = (resolution_ref IS NOT NULL))
);

CREATE TABLE recon_side (                   -- evidence: insert only
  payout_ref    text   NOT NULL REFERENCES recon_item,
  source        text   NOT NULL CHECK (source IN ('ledger','provider','bank')),
  line_key      text   NOT NULL,
  amount_minor  bigint NOT NULL,
  currency      char(3) NOT NULL,
  business_date date   NOT NULL,
  PRIMARY KEY (source, line_key),           -- a line is used at most once
  UNIQUE (payout_ref, source)               -- an item gets one line per source
);

CREATE TABLE escalation_queue (
  payout_ref text PRIMARY KEY REFERENCES recon_item,  -- queued at most once
  break_kind text NOT NULL
);
```

Updating `state` in place is acceptable here because it records workflow progress, not money. The ledger and the evidence lines remain insert-only.

#### Step 4: Accept each new record safely

`as_of` is the date the matcher treats as "today". Passing it in, instead of reading the computer's clock, lets you test day 5 without waiting five days.

```python
WINDOW_DAYS = 3

def record_side(conn, ref, source, line_key, amount, currency, day, as_of):
    with conn:                       # one transaction: commit, or roll back
        with conn.cursor() as cur:
            # A. Create the item, or lock the existing one.
            cur.execute("""
                INSERT INTO recon_item (payout_ref, opened_on) VALUES (%s, %s)
                ON CONFLICT (payout_ref) DO UPDATE
                SET opened_on = LEAST(recon_item.opened_on, EXCLUDED.opened_on)
            """, (ref, day))
            # B. Store the evidence. Loading the same line again does nothing.
            cur.execute("""
                INSERT INTO recon_side VALUES (%s, %s, %s, %s, %s, %s)
                ON CONFLICT (source, line_key) DO NOTHING
            """, (ref, source, line_key, amount, currency, day))
            # C. Decide, inside the same transaction.
            evaluate(cur, ref, as_of)
```

- **A** makes everyone working on one payout wait on the same row. `EXCLUDED` means the row you tried to insert. `LEAST` picks the earlier date, so a later record can never make the item look younger.
- **B** ignores only a repeat of the same source line.
- **C** ensures that the evidence and the decision are saved together or not at all.

#### Step 5: Decide, moving only forward

```python
def move(cur, ref, expected, new, break_kind=None, resolution_ref=None):
    cur.execute("""
        UPDATE recon_item
        SET state = %s,
            break_kind = COALESCE(%s, break_kind),  -- keep old value if None
            resolution_ref = %s
        WHERE payout_ref = %s AND state = %s        -- the guard
    """, (new, break_kind, resolution_ref, ref, expected))
    return cur.rowcount == 1

def open_break(cur, ref, kind):
    if move(cur, ref, 'unmatched', 'break', break_kind=kind):
        cur.execute("INSERT INTO escalation_queue VALUES (%s, %s)", (ref, kind))

def evaluate(cur, ref, as_of):
    cur.execute("SELECT state, opened_on FROM recon_item "
                "WHERE payout_ref = %s FOR UPDATE", (ref,))
    state, opened_on = cur.fetchone()
    if state in ('matched', 'resolved'):
        return                                      # terminal: never reopen

    cur.execute("SELECT amount_minor, currency FROM recon_side "
                "WHERE payout_ref = %s", (ref,))
    sides = cur.fetchall()
    disagree = len(set(sides)) > 1                  # exact amount and currency
    all_agree = len(sides) == 3 and not disagree    # 3 rows = one per source
    overdue = (as_of - opened_on).days > WINDOW_DAYS

    if state == 'unmatched':
        if disagree:
            open_break(cur, ref, 'mismatch')
        elif all_agree:
            move(cur, ref, 'unmatched', 'matched')
        elif overdue:
            open_break(cur, ref, 'overdue')
    elif state == 'break' and all_agree:
        move(cur, ref, 'break', 'resolved', resolution_ref='late-match')
```

The escalation is inserted only by the call that actually changed the state, in the same transaction. A crash cannot save one without the other.

#### Step 6: Age the items that received nothing

A missing record produces no incoming event. The run must therefore visit **every open item**, not only those named in today's files.

```python
def run_matching(conn, as_of):
    with conn:
        with conn.cursor() as cur:
            cur.execute("SELECT payout_ref FROM recon_item "
                        "WHERE state IN ('unmatched','break') ORDER BY payout_ref")
            refs = [row[0] for row in cur.fetchall()]
    for ref in refs:
        with conn:                   # one short transaction per item
            with conn.cursor() as cur:
                evaluate(cur, ref, as_of)
```

If the run crashes halfway, run it again. Finished items stay finished, and the remaining items are processed.

#### Trace PO-7

The expected net amount is USD 970.00, stored as `97000`. The window is 3 days.

| Date | Event | Age | State afterwards | Why |
| --- | --- | --- | --- | --- |
| Mar 2 | Ledger and provider lines arrive | 0 | `unmatched` | Bank line still expected |
| Mar 5 | Run | 3 | `unmatched` | 3 is not greater than 3 |
| Mar 6 | Run | 4 | `break` (overdue) | One escalation queued |
| Mar 6 | Run again | 4 | `break` | Nothing changes |
| Mar 7 | Bank line `97000` arrives | 5 | `resolved` | Late records agree |
| Mar 8 | Same bank file loaded again | 6 | `resolved` | Line ignored, state terminal |

Now suppose PO-8's bank line had said `96999` on Mar 3. It would become a `mismatch` break at once, even though it is inside the window.

### Faded Example

A person has investigated a break and recorded a correction in the ledger. `entry_ref` identifies that entry. Fill in the three blanks so that two people cannot both resolve the item.

> [!question] Complete `resolve`
>
> 
>
```python
def resolve(conn, ref, entry_ref):
    with conn:
        with conn.cursor() as cur:
            cur.execute("""
                UPDATE recon_item
                SET state = 'resolved', resolution_ref = %s
                WHERE payout_ref = %s AND ________          -- blank 1
            """, (entry_ref, ref))
            if ________:                                   # blank 2
                return 'resolved'
            cur.execute("SELECT state, resolution_ref FROM recon_item "
                        "WHERE payout_ref = %s", (ref,))
            if ________:                                   # blank 3
                return 'already applied'
            raise ValueError('resolution rejected')
```

> [!check]- Answer & Why
>
> 1. `state = 'break'`. Only a break can be resolved. A weaker guard such as `state <> 'resolved'` would also target `unmatched` and `matched` items.
> 2. `cur.rowcount == 1`. The database reports whether *this* call made the change.
> 3. `cur.fetchone() == ('resolved', entry_ref)`. A retry with the same evidence is harmless. Different evidence means a second, competing resolution, which must be rejected loudly.
>
> **Why this survives a race:** under READ COMMITTED, the second `UPDATE` waits for the first to commit, then rechecks the guard against the new row. It changes zero rows. Reading the state first and updating without a guard would leave a check-then-act gap.
>
> **Money warning:** guarding the label does not stop two ledger postings made *before* this call. Post the correction in the same transaction as the guarded update, and roll it back if the transition is rejected. The next unit develops those correction entries.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A second, different bank line arrives for PO-7 | `UNIQUE (payout_ref, source)` raises an error and the transaction rolls back | Keep the raw line and send it for investigation as its own break. This needs an extra item key and break kind. Never just log and skip it. |
| The same line key arrives with a changed amount | `DO NOTHING` silently ignores the change | Compare the incoming values with the stored ones and raise an error if they differ. |
| Age is measured from `updated_at` or load time | Each reload makes the item young again, so it never escalates | Measure from a business date that can never move later. |
| Window is too short | Normal delays flood the queue | Base it on the provider's settlement lag, plus some slack. |
| Window is too long | Real missing money is noticed late | Use different windows for payment types with different lags. |
| Weekends and bank holidays | Counting calendar days makes normal delays look overdue | Count bank business days. |
| A reversal arrives after `matched` | Reopening would erase a finished decision | Treat the reversal as a new event with its own item. |
| One bank line covers two payouts | One line per item cannot express it | Extend the model to match groups before using it for this case. |
| The matching rule had a bug | Terminal items will not fix themselves | Correct them through an explicit, reviewed change. Do not reset all states. |

Two limits are worth remembering. You cannot commit your database and the bank's records together, so reconciliation detects differences after the fact and does not prevent them. Also, if no run happens while a record is late, an item can go straight to `matched` when it arrives. The money is correct, but the delay was never flagged.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Trace it  
> The window is **2 days**. For item R-1, give the state after each step, the final `break_kind` and the number of escalation rows.
>
> 1. Jun 1: ledger line, EUR `5000`
> 2. Jun 2: provider line, EUR `5000`
> 3. Jun 3: run
> 4. Jun 4: run, then run again
> 5. Jun 5: bank line, EUR `4950`
> 6. Jun 6: `resolve(R-1, 'entry-88')`
> 7. Jun 6: `resolve(R-1, 'entry-91')`
> 8. Jun 7: the bank file is loaded again

> [!check]- Answer & Why
>
| Step | State | Why |
| --- | --- | --- |
| 1–2 | `unmatched` | Bank record missing, age at most 1 |
| 3 | `unmatched` | Age 2 is not greater than 2 |
| 4 | `break` | Age 3; the second run changes nothing |
| 5 | `break` | All records are present but disagree |
| 6 | `resolved` | Guarded `break` to `resolved` |
| 7 | `resolved` | Rejected because the evidence differs |
| 8 | `resolved` | Repeated line ignored, state terminal |
>
> There is **one** escalation row, and `break_kind` is `overdue`. It records why the item *first* broke. The investigator must also read the evidence lines, which now show a 50-cent difference.

> [!question] Problem 2: A new setting  
> A school collects tuition through an over-the-counter payment partner. A teammate's matcher runs this logic for each line in **today's** partner file:
>
> 1. Insert the item. If it already exists, set `state = 'unmatched'` and `updated_at = now()`.
> 2. If `abs(float(file_amount) - float(ledger_amount)) < 0.05`, mark it `matched`.
> 3. Otherwise, if `now() - updated_at` exceeds 3 days, mark it `break`.
>
> Find four defects. For each, give one concrete failure and a fix. Then say what else is needed for three-way reconciliation.

> [!check]- Answer & Why
>
| Defect | Concrete failure | Fix |
| --- | --- | --- |
| Reload resets the state | A resolved payment reopens, and staff may refund it twice | Never overwrite state on import; allow only guarded forward moves |
| Age uses a timestamp that was just reset | A mismatch reappearing daily is never older than zero and never escalates | Set a business date once and never move it later |
| Only today's lines are processed | A payment the partner stops reporting is never examined again | Evaluate every open item on every run |
| Floating point with a tolerance | A real 4-cent shortfall is marked matched | Compare integer minor units and currency exactly |
>
> **Also needed:** the school's bank record. The ledger and partner can agree while the money never arrives. If the partner pays the school in batches, match each batch total (gross minus fees and refunds) with the bank line, as well as matching individual tuition payments between ledger and partner.

### Retention Anchors

**Decision triggers**

- A difference that someone may act on needs a stored item with an identity.
- A record is missing: wait, but only for the aging window.
- Stored records disagree: break immediately.
- A new file or a repeated run arrives: move forward or change nothing.

**Invariants**

- One item per business reference.
- Each source line is used at most once.
- `matched` and `resolved` are terminal.
- An item's age is never reset.
- Every state change is guarded, and its escalation or posting commits with it.

**Common traps**

- Rebuilding the list each day and losing earlier decisions.
- Upserting `state = 'unmatched'` during import.
- Evaluating only the items that received new records.
- Silently ignoring a second, *different* record.
- Treating a one-cent difference as harmless.
