## Turn Each Crime into an Executable Invariant Check

### Advance Organizer

**Goal.** Starting from a blank file, write one database query for each of the four failures. Each query returns rows only when it finds value lost or duplicated.

**When to use this procedure.** Use it whenever two records *should* agree, and a race, retry, crash or rounding step could make them disagree.

**What you bring:**

- **Reading rows (ch00.it04):** `SELECT ... WHERE` asks which rows match a condition.
- **Double-spend (ch01.it03):** under READ COMMITTED, two sessions can both pass the same balance check and both spend.
- **Penny drift (ch01.it04):** rounding each share separately can lose or create a minor unit.
- **Webhooks and orphans (ch01.it05):** a payment notice can arrive twice, or a crash can leave a provider's charge with no matching record of ours.
- **Saved but never announced (ch01.it06):** the database commit succeeds, but the message to the next service is never sent.

We stay with the marketplace order from ch01.it01, where one buyer's money concerns several parties. The specific amounts below are chosen for this unit, and the SQL is for PostgreSQL.

> [!question] Entry Prediction  
> A wallet was loaded with €100.00. Two requests raced, and each spent €80.00. Both succeeded, no error was raised, and the stored balance now reads €20.00.
>
> A teammate writes this check: `SELECT * FROM wallets WHERE balance_minor < 0;`
>
> How many rows come back?

> [!check]- Answer & Why  
> **Zero rows**, although €160.00 was spent from €100.00.
>
> Both requests read 10000 and both wrote 10000 − 8000 = 2000. One update overwrote the other, so the balance never went negative.
>
> **No exception does not mean no loss.** The database did what each statement asked. A stored balance also cannot vouch for itself. You have to compare it with a second record, here the list of spends.

### Conceptual Why + Worked Example

#### The central idea: an invariant written as a query

A **value-integrity invariant** is a statement about value that must be true, such as "the balance equals money loaded minus money spent."

An **invariant written as a query** turns that sentence around and asks the database for **the cases where it is false**.

- **Rows returned:** each row is a specific broken record to investigate.
- **No rows:** this rule found no violation in the data it examined.

Use these five steps for every check:

| Step | Question | Why it matters |
| --- | --- | --- |
| 1. State the rule | "Every ___ must ___." | You cannot query a vague worry. |
| 2. Pick two records | What should agree with what? | One number alone has nothing to contradict it. |
| 3. Ask for disagreement | Which subjects do not match? | A healthy system then produces an empty result. |
| 4. Allow for delay | Could the second record still be on its way? | Work in progress is not yet a failure. |
| 5. Test both ways | Is good data silent and planted bad data caught? | A check that has never caught anything is untested. |

#### The setup file

Save this as `setup.sql`. It contains deliberately broken data. `BIGINT` is a large whole-number type, and `TIMESTAMPTZ` is a date and time with a time zone. All money is stored in integer minor units.

```sql
CREATE TABLE wallets (
  wallet_id TEXT PRIMARY KEY, currency TEXT NOT NULL,
  loaded_minor BIGINT NOT NULL,      -- all money ever put in
  balance_minor BIGINT NOT NULL);    -- what the app thinks is left
CREATE TABLE spends (
  spend_id TEXT PRIMARY KEY, wallet_id TEXT NOT NULL REFERENCES wallets,
  currency TEXT NOT NULL, amount_minor BIGINT NOT NULL);
CREATE TABLE orders (
  order_id TEXT PRIMARY KEY, currency TEXT NOT NULL,
  total_minor BIGINT NOT NULL, status TEXT NOT NULL, paid_at TIMESTAMPTZ);
CREATE TABLE order_shares (          -- who gets what from an order
  order_id TEXT NOT NULL REFERENCES orders, party TEXT NOT NULL,
  currency TEXT NOT NULL, amount_minor BIGINT NOT NULL,
  PRIMARY KEY (order_id, party));
CREATE TABLE provider_charges (      -- copied from the provider's export file
  charge_id TEXT PRIMARY KEY, order_id TEXT NOT NULL, currency TEXT NOT NULL,
  amount_minor BIGINT NOT NULL, charged_at TIMESTAMPTZ NOT NULL);
CREATE TABLE applied_payments (      -- a row each time OUR code counts a charge
  applied_id TEXT PRIMARY KEY, charge_id TEXT NOT NULL, order_id TEXT NOT NULL,
  currency TEXT NOT NULL, amount_minor BIGINT NOT NULL,
  applied_at TIMESTAMPTZ NOT NULL);
CREATE TABLE shipment_requests (     -- copied from what shipping RECEIVED
  request_id TEXT PRIMARY KEY, order_id TEXT NOT NULL);

INSERT INTO wallets VALUES ('w1','EUR',10000,2000), ('w2','EUR',10000,7000);
INSERT INTO spends VALUES ('s1','w1','EUR',8000), ('s2','w1','EUR',8000),
  ('s3','w2','EUR',3000);
INSERT INTO orders VALUES
  ('o1','EUR',10000,'paid','2026-01-10 09:01+00'),
  ('o2','EUR',10000,'paid','2026-01-10 09:01+00'),
  ('o3','EUR',5000,'paid','2026-01-10 09:01+00'),
  ('o4','EUR',2500,'pending',NULL),
  ('o5','EUR',4000,'paid','2026-01-10 09:01+00');
INSERT INTO order_shares VALUES
  ('o1','seller','EUR',9000), ('o1','platform','EUR',1000),
  ('o2','seller_a','EUR',3333), ('o2','seller_b','EUR',3333),
  ('o2','seller_c','EUR',3333),
  ('o3','seller','EUR',4500), ('o3','platform','EUR',500),
  ('o5','seller','EUR',3600), ('o5','platform','EUR',400);
INSERT INTO provider_charges VALUES
  ('c1','o1','EUR',10000,'2026-01-10 09:00+00'),
  ('c2','o2','EUR',10000,'2026-01-10 09:00+00'),
  ('c3','o3','EUR',5000,'2026-01-10 09:00+00'),
  ('c4','o4','EUR',2500,'2026-01-10 09:00+00'),
  ('c5','o5','EUR',4000,'2026-01-10 09:00+00');
INSERT INTO applied_payments VALUES
  ('a1','c1','o1','EUR',10000,'2026-01-10 09:01+00'),
  ('a2','c2','o2','EUR',10000,'2026-01-10 09:01+00'),
  ('a3','c3','o3','EUR',5000,'2026-01-10 09:01+00'),
  ('a4','c3','o3','EUR',5000,'2026-01-10 09:02+00'),
  ('a5','c5','o5','EUR',4000,'2026-01-10 09:01+00');
INSERT INTO shipment_requests VALUES ('r1','o1'), ('r2','o2'), ('r3','o3');
```

#### SQL tools you need

| Tool | Plain meaning |
| --- | --- |
| `wallets w`, `AS subject` | A short nickname for a table; a name for a result column |
| `LEFT JOIN ... ON` | Keep **every** row of the first table and attach matching rows from the second |
| `NULL` | "No value", for example when nothing matched |
| `COUNT(column)` | How many rows have a value there; no match counts as 0 |
| `COALESCE(x, 0)` | Use `x`, or 0 if `x` is `NULL` (a `SUM` of nothing is `NULL`) |
| `HAVING` | Like `WHERE`, but filters after `GROUP BY` has built the totals |

#### Worked check 1: the double-spend

**Rule:** every wallet's balance equals money loaded minus its spends, and spends never exceed money loaded.

Do it by hand first. The join attaches both spends to wallet `w1`:

| wallet | loaded | stored balance | spend |
| --- | --- | --- | --- |
| w1 | 10000 | 2000 | s1: 8000 |
| w1 | 10000 | 2000 | s2: 8000 |

Grouping gives total spends of 16000. The balance should be −6000, but it says 2000. Now express that comparison in SQL:

```sql
SELECT 'wallet_matches_spends' AS rule, w.wallet_id AS subject,
       w.currency AS unit,
       w.loaded_minor - COALESCE(SUM(s.amount_minor), 0) AS expected,
       w.balance_minor AS actual
FROM wallets w
LEFT JOIN spends s                -- LEFT: keep wallets with no spends too
  ON s.wallet_id = w.wallet_id AND s.currency = w.currency
GROUP BY w.wallet_id, w.currency, w.loaded_minor, w.balance_minor
HAVING w.balance_minor                                  -- lost update
         <> w.loaded_minor - COALESCE(SUM(s.amount_minor), 0)
    OR w.loaded_minor - COALESCE(SUM(s.amount_minor), 0) < 0;  -- overspend
```

`<>` means "is not equal to". The second condition matters when the balance agrees with the spends but both show an overdraft.

#### Worked check 2: the repeated webhook and the orphaned charge

**Rule:** every provider charge is counted by us exactly once, for the same amount.

Your own tables may hold *nothing* about an orphaned charge. So start from the provider's **export file**, a list of charges as the provider recorded them.

```sql
SELECT 'each_charge_counted_once' AS rule, p.charge_id AS subject,
       p.currency AS unit, p.amount_minor AS expected,
       COALESCE(SUM(a.amount_minor), 0) AS actual
FROM provider_charges p           -- start from what MUST be accounted for
LEFT JOIN applied_payments a
  ON a.charge_id = p.charge_id AND a.currency = p.currency
WHERE p.charged_at < now() - INTERVAL '15 minutes'   -- webhook may be in flight
GROUP BY p.charge_id, p.currency, p.amount_minor
HAVING COUNT(a.applied_id) <> 1                      -- 0 = orphan, 2+ = repeat
    OR COALESCE(SUM(a.amount_minor), 0) <> p.amount_minor;  -- wrong amount
```

`now() - INTERVAL '15 minutes'` means "15 minutes ago". The 15 is a policy choice for this example. Set yours from how late your provider's notices can legitimately arrive.

There is no single commit covering both your database and the provider's. Payment APIs generally do not offer to join a shared two-phase commit (a "prepare together, then commit together" protocol), so you need to compare the records afterwards.

#### The violation report

A **violation report** is one list with a row per broken subject: which rule, which record, what unit, what was expected and what was found.

To build it, give every check the same five columns and stack them with `UNION ALL`. Save this as `checks.sql`:

1. Paste check 1 **without its final semicolon**.
2. Write `UNION ALL`.
3. Paste check 2 without its semicolon.
4. Finish with `ORDER BY rule, subject;`

Run it from your terminal:

```bash
createdb crimes
psql -d crimes -f setup.sql
psql -d crimes -f checks.sql
```

| rule | subject | unit | expected | actual |
| --- | --- | --- | --- | --- |
| each_charge_counted_once | c3 | EUR | 5000 | 10000 |
| each_charge_counted_once | c4 | EUR | 2500 | 0 |
| wallet_matches_spends | w1 | EUR | -6000 | 2000 |

Charge `c3` was counted twice, `c4` is orphaned, and `w1` was overspent. The clean records stay silent.

#### Detection versus prevention

**Detection versus prevention** is the difference between finding a bad state and stopping it from being written.

|  | Detection (these checks) | Prevention |
| --- | --- | --- |
| When it acts | After the write | During the write |
| Effect | Reports the damage | Rejects or blocks the unsafe action |
| Example for a repeated webhook | Query finds `c3` counted twice | Uniqueness constraint on `applied_payments.charge_id` rejects the second row |
| Blind spot | Damage exists until someone acts | Covers only the failure it was designed for |

You need both. A check is like a smoke alarm: useful, but it does not stop a fire from starting.

```mermaid
flowchart LR
  A["App tries to write"] -->|"Prevention: constraint or lock"| B[("Primary record")]
  C[("Second record")] --> D{"Check: do they agree?"}
  B --> D
  D -->|"No rows"| E["No violation found in this data"]
  D -->|"Rows"| F["Violation report: investigate"]
```

### Faded Example

Now you supply the missing parts. Once each works, add it to `checks.sql` with another `UNION ALL`.

> [!question] Faded step 1: penny drift  
> **Rule:** the shares of every paid order add up to exactly the order total.
>
> 
>
```sql
SELECT 'shares_equal_total' AS rule, o.order_id AS subject,
       o.currency AS unit, o.total_minor AS expected,
       COALESCE(SUM(s.amount_minor), 0) AS actual
FROM orders o
LEFT JOIN order_shares s ON ________________________
WHERE o.status = 'paid'
GROUP BY o.order_id, o.currency, o.total_minor
HAVING ________________________;
```

> [!check]- Answer & Why
>
> 
>
```sql
LEFT JOIN order_shares s
  ON s.order_id = o.order_id AND s.currency = o.currency
...
HAVING COALESCE(SUM(s.amount_minor), 0) <> o.total_minor;
```
>
> It reports `o2`: expected 10000, actual 9999.
>
> **Why match currency:** amounts in different currencies cannot be added together.
>
> **Why `<>` and not `<`:** rounding can also create money. Half of 5 cents rounded up twice gives 3 + 3 = 6.

> [!question] Faded step 2: saved but never announced  
> **Rule:** every paid order reaches shipping exactly once. Allow 5 minutes for delivery.
>
> 
>
```sql
SELECT 'each_paid_order_shipped_once' AS rule, o.order_id AS subject,
       'requests' AS unit, 1 AS expected,
       COUNT(r.request_id) AS actual
FROM orders o
LEFT JOIN ____________ r ON ____________
WHERE o.status = 'paid' AND ____________
GROUP BY o.order_id
HAVING ____________;
```

> [!check]- Answer & Why
>
> 
>
```sql
LEFT JOIN shipment_requests r ON r.order_id = o.order_id
WHERE o.status = 'paid' AND o.paid_at < now() - INTERVAL '5 minutes'
GROUP BY o.order_id
HAVING COUNT(r.request_id) <> 1;
```
>
> It reports `o5`: expected 1, actual 0. A count of 2 or more would also be caught, meaning the goods might ship twice.
>
> **Why read what shipping received:** an `announced = true` flag set by the sender records only what the sender believes. The receiver's record shows whether the request arrived.

> [!question] Faded step 3: reverse the direction  
> Worked check 2 starts from the provider's charges. What if *we* counted a payment that the provider has no record of?
>
> Plant this row, then write the check from scratch. The export covers activity up to `2026-01-11 00:00+00`.
>
> 
>
```sql
INSERT INTO applied_payments VALUES
  ('a9','c9','o1','EUR',700,'2026-01-10 10:00+00');
```

> [!check]- Answer & Why
>
> 
>
```sql
SELECT 'counted_but_never_charged' AS rule, a.applied_id AS subject,
       a.currency AS unit, 0 AS expected, a.amount_minor AS actual
FROM applied_payments a
LEFT JOIN provider_charges p
  ON p.charge_id = a.charge_id AND p.currency = a.currency
WHERE p.charge_id IS NULL        -- nothing matched
  AND a.applied_at < TIMESTAMPTZ '2026-01-11 00:00+00';
```
>
> It reports `a9`. Use `IS NULL` to test for a missing value, because `= NULL` never matches.
>
> **Why a separate check:** a `LEFT JOIN` keeps every row on its first side only. A query starting from provider charges never visits `a9`.
>
> **Why the cutoff:** a newer payment may be real but not yet covered by the export.

### Boundary Conditions & Failure Modes

A query can run successfully and still miss a loss.

| Failure | What goes wrong | Response |
| --- | --- | --- |
| Export missing or half loaded | Check 2 has fewer rows to examine and may stay silent | Verify the file's row count and period before trusting the result |
| Comparing only grand totals | One order short 1 cent and another over by 1 cent cancel out | Group by the smallest thing that must balance |
| Joining two "many" tables at once | Two shares × two payments gives four rows, inflating sums | Compare one detail table at a time |
| Currency condition in the join | A stray wrong-currency row can be ignored | Also check from the detail table back, as in faded step 3 |
| Missing `paid_at` on a paid order | A comparison with `NULL` excludes the row | Report `status = 'paid' AND paid_at IS NULL` |
| Running related reads separately | New commits can land between them | Keep the comparison in one statement, which reads one snapshot under READ COMMITTED |

Three further limits:

- **A check verifies only what it compares.** Check 2 would not notice a charge applied to the wrong order, because it never compares `order_id`.
- **The split check does not verify currency conversion.** It catches drift among shares in one currency. Checking a conversion needs the source amount, the rate and the rounding rule as well.
- **Never loosen money checks to hide decimals.** Floating-point types are not safe for currency arithmetic. Keep integer minor units or exact decimal types, and do not accept "within one cent" as equal.

When a row appears, investigate it. Overwriting a number until the report goes quiet can destroy the clue without returning any money.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back.

> [!question] Unassisted problem: concert tickets  
> Start with a blank file. You have these tables:
>
> - `events(event_id, capacity, sold_count)`
> - `tickets(ticket_id, event_id, charge_id, issued_at)`
> - `ticket_charges(charge_id, currency, amount_minor, charged_at)`, from the provider's export
> - `payouts(charge_id, party, currency, amount_minor)`, the organiser and platform shares
>
> Each charge buys exactly one ticket, and there are no free tickets. Allow 15 minutes for processing. The export covers up to `2026-01-11 00:00+00`.
>
> Write checks for these failures:
>
> 1. Racing buyers oversell an event, or the counter loses an update.
> 2. A charge yields no ticket or several tickets, or a ticket has no charge.
> 3. Payout shares lose or create money.
>
> **Test case:** event `e1` has capacity 1 and `sold_count` 1, but has tickets `t1` (charge `h1`) and `t2` (charge `h2`). Charges `h1`, `h2` and `h3` are each €25.00, dated 10 January 2026. `h3` has no ticket. `h1` and `h2` pay out 2250 + 250. `h3` pays out 2250 + 249.
>
> Predict the violations before running anything.

> [!check]- Answer & Why
>
> 
>
```sql
-- 1. Capacity and counter
SELECT e.event_id, e.capacity, e.sold_count, COUNT(t.ticket_id) AS issued
FROM events e LEFT JOIN tickets t ON t.event_id = e.event_id
GROUP BY e.event_id, e.capacity, e.sold_count
HAVING COUNT(t.ticket_id) > e.capacity
    OR e.sold_count <> COUNT(t.ticket_id);

-- 2a. Every charge yields one ticket
SELECT c.charge_id, COUNT(t.ticket_id) AS issued
FROM ticket_charges c LEFT JOIN tickets t ON t.charge_id = c.charge_id
WHERE c.charged_at < now() - INTERVAL '15 minutes'
GROUP BY c.charge_id
HAVING COUNT(t.ticket_id) <> 1;

-- 2b. Every ticket has a charge
SELECT t.ticket_id
FROM tickets t LEFT JOIN ticket_charges c ON c.charge_id = t.charge_id
WHERE c.charge_id IS NULL
  AND t.issued_at < TIMESTAMPTZ '2026-01-11 00:00+00';

-- 3. Shares equal the charge
SELECT c.charge_id, c.amount_minor AS expected,
       COALESCE(SUM(p.amount_minor), 0) AS actual
FROM ticket_charges c
LEFT JOIN payouts p
  ON p.charge_id = c.charge_id AND p.currency = c.currency
WHERE c.charged_at < now() - INTERVAL '15 minutes'
GROUP BY c.charge_id, c.amount_minor
HAVING COALESCE(SUM(p.amount_minor), 0) <> c.amount_minor;
```
>
> **Expected:** check 1 reports `e1`, 2a reports `h3` with 0 tickets, 2b reports nothing, and 3 reports `h3` with 2499 instead of 2500.
>
> **Why:** the counter says 1 and looks legal, but the ticket rows show 2. Each check compares two records and groups by the thing that must be right: an event, a charge or a ticket.
>
> To put these in one violation report, give each the same five columns (`rule`, `subject`, `unit`, `expected`, `actual`) and combine them with `UNION ALL`.

> [!question] Transfer: refunds  
> A new table is added: `refunds(refund_id, charge_id, currency, amount_minor)`. Zero, partial and multiple refunds are all allowed.
>
> (a) Write a check for refunds that give back more than was charged.
>
> (b) The report has been empty for a month. A teammate says, "So the refund code is safe. We can remove its lock." Respond.

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```sql
SELECT c.charge_id, c.amount_minor AS maximum,
       SUM(r.amount_minor) AS refunded
FROM ticket_charges c
LEFT JOIN refunds r
  ON r.charge_id = c.charge_id AND r.currency = c.currency
GROUP BY c.charge_id, c.amount_minor
HAVING SUM(r.amount_minor) > c.amount_minor;
```
>
> Use `>`, not `<>`, because refunding less than the charge is legal. No waiting period is needed, since waiting cannot make an over-refund correct.
>
> This does not catch a duplicated refund that stays under the limit, or a refund in the wrong currency. Compare with the provider's refund list and check from refunds back to charges.
>
> **(b)** Keep the lock. An empty report says only that this rule found no violation in the data it examined. It may reflect a working lock, or a race that has not happened yet. **Detection does not stop the next bad write.**

### Retention Anchors

**Decision triggers**

| When you see | Check |
| --- | --- |
| A stored balance or counter | Does it match the underlying records, within its limit? |
| One total split among parties | Do the shares equal that total, per order and currency? |
| An external notice that can repeat or vanish | Is each outside event counted exactly once? Does each of our records have an outside match? |
| "Save, then tell another service" | Did the receiver get it exactly once? |

**Invariants to remember**

- A check **returns the broken cases**.
- Compare **two records**, preferably produced by different paths.
- Start from the side that **must be accounted for**, then consider the reverse direction.

**Common traps**

- "No exception, so nothing was lost." A race can lose value while every statement succeeds.
- "The report catches it, so it is prevented." A report finds damage that already exists.
- "No rows, so everything is correct." First ask what was loaded, compared and excluded.
- "The check has never failed, so it works." Plant the failure and make sure it gets caught.
