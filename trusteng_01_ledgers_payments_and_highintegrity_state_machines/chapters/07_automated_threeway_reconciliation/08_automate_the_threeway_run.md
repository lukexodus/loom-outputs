## Automate the Three-Way Run

### Advance Organizer

**Goal.** Build a run that places every item from your ledger, the provider report and the bank statement in **exactly one bucket**, and raises an alarm when it cannot.

**What you already have**

- **ch01.it07:** an invariant (a rule that must always hold) can be written as a query that returns the rows breaking it, so zero rows means pass.
- **ch07.it04:** match by shared reference first, then tie each payout batch's net total to one bank deposit.
- **ch07.it07:** a break (a disagreement that needs action) is fixed by a new, linked, approved adjusting entry, never by editing history.

**When to use this.** Use it whenever money moves through a system you do not control. A payment provider will not join your database transaction, so two-phase commit cannot keep the two of you in step. You have to compare afterwards, repeatedly and without relying on someone remembering to do it.

**Words used below**

| Word | Meaning |
| --- | --- |
| Scheduler | A program that starts other programs at set times (`cron` is a common one) |
| Run | One execution of the reconciliation program |
| Bucket | The one result label an item receives in a run |
| Page | An alert that interrupts a person now, even at night |
| Ticket | A work item handled during working hours |

> [!question] Entry Prediction  
> All amounts are in cents. A job runs this query. An *inner join* (plain `JOIN`) keeps only rows that found a partner.
>
> 
>
```sql
SELECT l.reference
FROM ledger_items l
JOIN provider_lines p ON p.reference = l.reference
WHERE l.amount <> p.amount;
```
>
| Ledger | Provider report |
| --- | --- |
| `ch_1` 10000 | `ch_1` 10000 |
| `ch_2` 5000 | `ch_2` 5000 |
| `ch_2` 5000 | `ch_3` 3000 |
>
> How many breaks does the job report? How many things are actually wrong? What does it report if the provider file never downloaded?

> [!check]- Answer & Why  
> It reports **zero breaks**, but two things are wrong:
>
> - `ch_2` is in the ledger twice (for example, a repeated webhook reached a code path with no unique reference). Both copies join to the same provider line, and both amounts agree.
> - `ch_3` was charged but never recorded. It has no partner, so the join drops it.
>
> With no provider file, the table is empty, nothing joins, and the job again reports zero. **"No breaks" can mean "nothing was examined."**

---

### Conceptual Why + Worked Example

#### Three ideas

A **scheduled reconciliation job** is a matching program that a scheduler starts without a person, for a stated cutoff date, and that leaves a record of whether it finished.

**Completeness accounting** means proving that everything that went into the run came out in exactly one bucket:

$$
\text{items in scope} = \text{matched} + \text{pending} + \text{break} + \text{resolved}
$$

- **matched:** the records that should corroborate it agree.
- **pending:** agreement is not there yet, but lateness is still allowed.
- **break:** something disagrees and needs action.
- **resolved:** an earlier break, now repaired by a linked entry.

**Alert thresholds** are written rules that turn a run's results into silence, a ticket or a page.

Matching totals are not enough on their own. If one item is dropped and an equal one is counted twice, the totals still agree. The proof has to be item by item.

#### The shape of the run

```mermaid
flowchart TD
    A["Scheduler starts the job"] --> B["Commit run row: running"]
    B --> C{"Inputs present and control totals agree?"}
    C -- no --> F["Mark run failed and page"]
    C -- yes --> D["Copy every item into scope"]
    D --> E["Classify each item into a bucket"]
    E --> G{"Any item unplaced or placed twice?"}
    G -- yes --> F
    G -- no --> H["Commit buckets, alerts and complete status"]
    H --> I["Relay sends any ticket or page"]
    W["Watchdog on its own schedule"] --> X{"Complete run for yesterday?"}
    X -- no --> P["Page"]
```

#### The data

A marketplace reconciles up to **26 December**, running on the morning of the 27th. The provider or bank may be up to 2 days late. All amounts are USD cents, debit positive.

| ID | Ledger (provider receivable) | Date |
| --- | --- | --- |
| L1 | `ch_1` +10000 | 24 Dec |
| L2 | `ch_2` +5000 | 24 Dec |
| L3 | `ch_2` +5000 | 24 Dec |
| L4 | `re_1` −2000 (refund) | 24 Dec |
| L5 | `fee_1` −450 | 24 Dec |
| L6 | `ch_4` +4000 | 26 Dec |
| L7 | `ch_5` +2000 | 24 Dec |

| ID | Provider report, payout `po_7`, 26 Dec |
| --- | --- |
| P1 | `ch_1` +10000 |
| P2 | `ch_2` +5000 |
| P3 | `ch_3` +3000 |
| P4 | `ch_5` +1999 |
| P5 | `re_1` −2000 |
| P6 | `fee_1` −450 |

| ID | Bank statement |
| --- | --- |
| B1 | `po_7` +17549, 26 Dec |

To keep the tables small, the posting that moves a paid batch from receivable to cash is left out. Boundary Conditions says where it goes.

#### Step 1: Schedule it, and record that it started

```
0 6 * * *   python reconcile.py   # every day at 06:00
```

```sql
CREATE TABLE recon_run (
  run_id  BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  as_of   DATE NOT NULL,   -- cutoff date covered
  status  TEXT NOT NULL CHECK (status IN ('running','complete','failed'))
);
```

The overall program (the helper functions are pseudocode):

```python
def run_reconciliation(db, as_of):
    run_id = start_run(db, as_of)            # commits 'running' on its own
    try:
        with db.transaction(isolation="repeatable read"):
            check_inputs(db, as_of)
            build_scope(db, run_id, as_of)
            rows = classify(load_scope(db, run_id), as_of)
            save_buckets(db, run_id, rows)
            check_complete(db, run_id)       # raises, naming the bad items
            queue_alerts(db, run_id)         # outbox rows, same commit
            mark(db, run_id, "complete")
    except Exception as error:
        mark_failed_and_queue_alert(db, run_id, error)   # new transaction
        raise
```

**Why each choice**

- **`as_of` is an argument**, so you can rerun an old date and get a run about that date.
- **`running` is committed first**, so a crash leaves visible evidence.
- **One snapshot** (repeatable read) means a posting committed mid-run cannot appear in one step and be absent from another.
- **Alerts go to the outbox** in the same commit. Sending after the commit would be a dual write: a crash in between loses the alert.
- **The job never writes to the ledger.** Rerunning it cannot move value.

#### Step 2: Check the inputs before trusting them

`check_inputs` raises an error unless all of these hold:

| Check | Value here |
| --- | --- |
| The expected provider file and bank statement are loaded | both present |
| Parsed provider lines and net equal the file's control totals | 6 lines, 17549 |
| Bank opening balance + lines = closing balance | 50000 + 17549 = 67549 |
| A provider file is not empty when the ledger says activity was due | not empty |

**Why:** completeness accounting can only count what entered. A parser that skips a bad line loses money *before* the count begins.

#### Step 3: Write down everything the run is responsible for

```sql
CREATE TABLE recon_scope (
  run_id    BIGINT NOT NULL REFERENCES recon_run,
  source    TEXT   NOT NULL CHECK (source IN ('ledger','provider','bank')),
  item_id   BIGINT NOT NULL,
  reference TEXT   NOT NULL,
  payout_id TEXT,
  currency  TEXT   NOT NULL,
  amount    BIGINT NOT NULL,      -- minor units
  item_date DATE   NOT NULL,
  PRIMARY KEY (run_id, source, item_id)
);

CREATE TABLE recon_bucket (
  run_id  BIGINT NOT NULL,
  source  TEXT   NOT NULL,
  item_id BIGINT NOT NULL,
  bucket  TEXT   NOT NULL
          CHECK (bucket IN ('matched','pending','break','resolved')),
  reason  TEXT,
  PRIMARY KEY (run_id, source, item_id),                 -- at most one
  FOREIGN KEY (run_id, source, item_id) REFERENCES recon_scope  -- real items only
);
```

`build_scope` uses three plain `SELECT`s stacked with `UNION ALL` (which keeps every row). `ledger_items` is a saved query over receivable-account postings.

```sql
INSERT INTO recon_scope
SELECT :run_id, 'ledger', posting_id, reference, NULL, currency, amount, effective_date
  FROM ledger_items   WHERE effective_date <= :as_of
UNION ALL
SELECT :run_id, 'provider', line_id, reference, payout_id, currency, amount, payout_date
  FROM provider_lines WHERE payout_date <= :as_of
UNION ALL
SELECT :run_id, 'bank', line_id, reference, NULL, currency, amount, value_date
  FROM bank_lines     WHERE value_date <= :as_of;
```

**Why:** this is the denominator. It has no joins, so no item can be lost for lacking a partner.

#### Step 4: Classify

```python
WINDOW = 2   # days of allowed lateness

def classify(items, as_of):
    provider = [i for i in items if i.source == "provider"]
    ledger   = sorted((i for i in items if i.source == "ledger"),
                      key=lambda i: i.item_id)
    bank     = [i for i in items if i.source == "bank"]
    rows, done, paid = [], set(), set()

    def place(item, bucket, reason=None):
        rows.append((item.source, item.item_id, bucket, reason))
        done.add(item.key)                       # key = (source, item_id)

    # Leg A: provider payout <-> bank deposit
    for b in bank:
        batch = (b.reference, b.currency)        # bank reference = payout ID
        amounts = [p.amount for p in provider
                   if (p.payout_id, p.currency) == batch]
        if batch in paid:
            place(b, "break", "duplicate_deposit")
        elif not amounts:
            place(b, "break", "unknown_payout")
        elif sum(amounts) != b.amount:
            place(b, "break", "net_differs")
        else:
            place(b, "matched")
            paid.add(batch)

    # Leg B: ledger posting <-> provider line, by reference
    open_lines = {}                              # reference -> unclaimed lines
    for p in provider:
        if p.key not in done:
            open_lines.setdefault(p.reference, []).append(p)

    for l in ledger:
        if l.key in done:
            continue
        if open_lines.get(l.reference):
            p = open_lines[l.reference].pop(0)   # claimed once, then gone
            if (l.amount, l.currency) != (p.amount, p.currency):
                verdict = ("break", "amount_differs")
            elif (p.payout_id, p.currency) in paid:
                verdict = ("matched", None)
            elif (as_of - p.item_date).days <= WINDOW:
                verdict = ("pending", "awaiting_bank")
            else:
                verdict = ("break", "not_at_bank")
            place(l, *verdict)
            place(p, *verdict)
        elif l.reference in open_lines:          # its lines are all claimed
            place(l, "break", "duplicate_in_ledger")
        elif (as_of - l.item_date).days <= WINDOW:
            place(l, "pending", "awaiting_provider")
        else:
            place(l, "break", "missing_at_provider")

    for lines in open_lines.values():            # nobody claimed these
        for p in lines:
            place(p, "break", "missing_in_ledger")
    return rows
```

**Why this way**

- Leg A runs first only because Leg B needs to know which payouts arrived.
- Each reference holds a **list**. A one-value-per-reference dictionary would silently discard a second line.
- `rows` is also a list. If a bug places an item twice, the primary key rejects it and the run fails loudly.
- There is **no tolerance**. The 1-cent difference on `ch_5` is how rounding drift shows itself.

The result:

| Item | Bucket | Reason |
| --- | --- | --- |
| L1, L2, L4, L5 | matched |  |
| P1, P2, P5, P6 | matched |  |
| B1 | matched | deposit equals batch net |
| L6 | pending | 0 days old |
| L3 | break | duplicate in ledger |
| P3 | break | missing in ledger (orphaned charge) |
| L7, P4 | break | amounts differ |

B1 is matched even though some lines inside its batch are broken. B1 answers only "did the money the provider announced arrive?"

#### Step 5: Prove completeness

The primary key gives "at most one". This violation query supplies "at least one":

```sql
SELECT s.source, s.item_id
FROM recon_scope s
WHERE s.run_id = :run_id
  AND NOT EXISTS (          -- true when no bucket row is found
        SELECT 1 FROM recon_bucket b
        WHERE b.run_id = s.run_id
          AND b.source = s.source
          AND b.item_id = s.item_id);
```

Then report counts and sums with `GROUP BY` source, currency and bucket:

| Source | matched | pending | break | In scope |
| --- | --- | --- | --- | --- |
| Ledger | 4 (12550) | 1 (4000) | 2 (7000) | 7 (23550) |
| Provider | 4 (12550) | 0 | 2 (4999) | 6 (17549) |
| Bank | 1 (17549) | 0 | 0 | 1 (17549) |

The matched ledger total also equals the matched provider total (12550). Check that too.

**Make the alarm fire once on purpose.** In a test copy, delete the final `for` loop. P3 now gets no bucket, the query returns `('provider', 3)`, the run is marked `failed`, and you are paged. An alarm you have never seen fire is only a hope.

#### Step 6: Apply alert thresholds

| Signal | Rule | Action |
| --- | --- | --- |
| Run failed, or input check failed | any | page |
| Value recorded or moved wrongly: duplicate, or missing in ledger | any | page |
| Sum of **absolute** break amounts, per currency | above limit (here 5000) | page |
| Break on an item dated more than 5 days ago | any | page |
| Other breaks | any | ticket |
| Pending share of recent items (dated within the window) | above 20% | ticket |

These limits are starting choices for this example, not industry standards.

```python
URGENT = {"duplicate_in_ledger", "missing_in_ledger", "duplicate_deposit"}

def decide(breaks, n_pending, n_recent, limit):    # one currency at a time
    if any(b.reason in URGENT or b.age_days > 5 for b in breaks):
        return "page"
    if sum(abs(b.amount) for b in breaks) > limit:
        return "page"
    if breaks or n_pending * 100 > n_recent * 20:  # integers only
        return "ticket"
    return "quiet"
```

Here the answer is **page**, for two reasons: urgent reasons are present, and the absolute break total is 11999. That figure measures how loud to be, not how much was lost, since L7 and P4 describe one disagreement.

**Why absolute values:** a +5000 break and a −5000 break net to zero. **Why per currency:** adding cents to yen is meaningless. A threshold decides who is interrupted. It never changes an item's bucket.

#### Step 7: Watch for the run that never happened

**"No alert means the job ran" is false.** If the machine is off or the schedule was deleted, the alerting code inside the job never runs either.

A **watchdog** is a second, very small program that looks for proof of success:

```sql
SELECT 'no_complete_run' AS violation
WHERE NOT EXISTS (
  SELECT 1 FROM recon_run
  WHERE as_of = :yesterday AND status = 'complete');
```

```
0 7 * * *   python watchdog.py   # 07:00, on a different machine
```

A returned row means page, directly and not through the job's outbox. If the watchdog cannot run its query, it also pages. Set both schedules in one time zone, such as UTC.

#### Step 8: Rerun after a fix

Someone approves an adjusting entry of −5000, linked to the L3 break. Add this to `classify` just before Leg B. Each adjusting posting carries `fixes`, the keys of the items it repairs.

```python
    by_key = {i.key: i for i in items}
    for a in ledger:
        if not a.fixes:
            continue
        group  = [a] + [by_key[k] for k in a.fixes]
        ours   = sum(i.amount for i in group if i.source == "ledger")
        theirs = sum(i.amount for i in group if i.source == "provider")
        if ours == theirs and len({i.currency for i in group}) == 1:
            for i in group:
                place(i, "resolved")
```

For L3, ours is $5000 - 5000 = 0$ and theirs is 0, so both entries are **resolved**. A link alone is not enough: the amounts must actually agree. L2 still matches P2.

---

### Faded Example

Cutoff **10 March**, window 2 days, EUR cents. The page limit for absolute breaks is 500.

| Source | Items |
| --- | --- |
| Ledger | L1 `ch_a` +2500 (8 Mar) · L2 `ch_b` +4000 (8 Mar) · L3 `ch_c` +1500 (10 Mar) · L4 `ch_d` +800 (6 Mar) |
| Provider, payout `po_9`, 9 Mar | P1 `ch_a` +2500 · P2 `ch_b` +4000 · P3 `fee_9` −200 |
| Bank | B1 `po_9` +6300 (10 Mar) |

Already done for you: B1 is **matched**, and so are L1 and P1.

> [!question] Fill the missing steps
>
> 1. Bucket L2, P2, L3, L4 and P3, with reasons.
> 2. Write count and signed sum per bucket for each source. Do they add up to the scope?
> 3. Complete the check: `WHERE s.run_id = :run_id AND ______ (SELECT 1 FROM recon_bucket b WHERE ______)`
> 4. What does `decide` return, and why?

> [!check]- Answer & Why  
> **1.**
>
> - L2 and P2 are **matched**: same reference and amount, and the payout reached the bank.
> - L3 is **pending** (awaiting provider): it is 0 days old.
> - L4 is **break** (missing at provider): it is 4 days old, beyond the window.
> - P3 is **break** (missing in ledger): no posting claimed it.
>
> **2.**
>
| Source | matched | pending | break | In scope |
| --- | --- | --- | --- | --- |
| Ledger | 2 (6500) | 1 (1500) | 1 (800) | 4 (8800) |
| Provider | 2 (6500) | 0 | 1 (−200) | 3 (6300) |
| Bank | 1 (6300) | 0 | 0 | 1 (6300) |
>
> All three add up.
>
> **3.** `NOT EXISTS`, with `b.run_id = s.run_id AND b.source = s.source AND b.item_id = s.item_id`. All three columns are needed because item IDs from different sources can collide.
>
> **4.** **Page.** `missing_in_ledger` is urgent. The absolute break total is $800 + 200 = 1000 > 500$. The signed total, 600, would understate the disagreement.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Provider file is late | Input check fails | Page, then rerun for the same date when it arrives |
| File is valid but has zero lines | Control totals agree, and everything looks merely pending | Fail the run if activity was due |
| You add a catch-all `else` bucket | Completeness can never fail | Leave it out, or make that bucket page |
| You scope only "yesterday's items" | Older pending items vanish without ever breaking | Include everything not yet closed |
| You match "within 1 cent" | Rounding drift is hidden | Require equality; fix the rounding rule |
| You convert amounts to floating point | False or hidden differences | Use integers from parsing to report |
| You "fix" a break by updating a balance column | The history that explains it is lost | Post a linked, approved entry |
| Watchdog shares a machine with the job | Both can die together | Separate them |
| Watchdog itself stops | Silence again | Have it ping an outside service that alerts when pings stop (a *dead man's switch*) |
| Alerts sit unsent in the outbox | Run looks complete, nobody is told | Watchdog also flags old unsent alerts |

**The receivable-to-cash posting** left out above is one more kind of ledger item. Match it to its bank line by payout ID. Do not filter it out of scope.

**Scale.** Rechecking all history grows without limit. You may skip items closed by an earlier complete run, but every open item must be carried into the next scope.

**What completeness does not prove.** It shows every item got one label, not that the label is right. A bug that marks everything `matched` passes. Test the classifier with planted duplicates, orphans and mismatches. Nor can the run see an error that all three records share.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Find at least five ways this job can stay silent while value is wrong, and give the fix for each.
>
> 
>
```python
def nightly():
    try:
        rows = db.query("""
            SELECT l.amount - p.amount AS diff
            FROM ledger_items l
            JOIN provider_lines p ON p.reference = l.reference
            WHERE l.effective_date = CURRENT_DATE - 1""")
        net = sum(r.diff for r in rows)
        if abs(net) > 100:
            send_email("breaks found", net)
    except Exception as error:
        log.warning(error)
```

> [!check]- Answer & Why
>
| Silent failure | Fix |
| --- | --- |
| Inner join drops one-sided items | Build scope without joins, then bucket every item |
| A duplicate with equal amounts passes | Claim each provider line at most once |
| Only yesterday's postings are examined | Scope everything still open |
| Opposite differences cancel | Sum absolute values |
| Currencies are added together | Group by currency |
| Differences up to 100 leave no record | Record every break; thresholds only choose the alert |
| The bank is never read | Add the payout-to-deposit leg |
| Empty or missing file looks clean | Check presence and control totals |
| The error is only logged | Mark the run failed and page |
| The job never starts | Run records plus a separate watchdog |

> [!question] Transfer: money going out  
> A delivery platform pays drivers. The three sources are its ledger's payout postings, a payout provider's status file, and the bank's list of debits. Each payout appears individually in all three.
>
> 1. What changes in the design, and which findings should page?
> 2. A report says 40 ledger items in scope: 36 matched, 2 pending, 1 break. What must happen?
> 3. The provider file arrives with zero lines and a control total of zero, though 40 payouts were due. Bank debits are not expected until tomorrow. How do you avoid a quiet night?

> [!check]- Answer & Why  
> **1.** The buckets, scope table, completeness proof and watchdog stay the same. Matching changes: both legs use the payout reference, with no batch netting. Page on a bank debit with no ledger posting (money left unrecorded) and on a second debit for one payout (a driver paid twice).
>
> **2.** $36 + 2 + 1 = 39$, not 40. One item was never accounted for. Mark the run **failed**, page, and do not publish the results. The item-by-item query names the missing one. A total can reveal the hole but cannot identify it.
>
> **3.** Control totals agree ($0 = 0$) and every payout can legitimately be bucketed as pending, so completeness passes. You need the **expectation check**: payouts were due, the file is empty, so fail and page. The pending-share threshold is a second signal, but it only raises a ticket.

---

### Retention Anchors

**Decision triggers**

| When you see | Do |
| --- | --- |
| "0 breaks" | Ask how many items were examined |
| No alert this morning | Look for a `complete` run record |
| A `JOIN` defining what gets reconciled | Replace it with scope first, then classify |
| A new kind of posting or provider line | Decide its bucket rule and plant a test case |

**Invariants**

- Every item in scope has exactly one bucket per run.
- Scope equals the sum of the buckets, per source and currency.
- Every expected date ends with a complete run or a page.
- The job reads money records and never edits them.

**Error traps**

- Treating silence as success.
- Netting breaks against each other.
- Letting a threshold or tolerance turn a break into a match.
- Running the only alarm inside the thing it watches.
