## The Balance That Forgot Its History

### Advance Organizer

Earlier you caught money bugs as they happened and wrote queries that report broken rules. This unit asks a question that comes afterwards: **when a number is wrong, can your data tell you why?**

This is the first building block of a **ledger**, meaning a lasting record of every movement of value. Later units build on it.

You need two refreshers:

- **Reading and changing rows with SQL:** `SELECT` reads rows, `INSERT` adds a row, and `UPDATE` overwrites values in existing rows.
- **Executable invariant check:** a query for a rule that must always hold, written so that every returned row is a violation.

You will meet three new terms: **destructive update**, **append-only journal** and **derived balance**.

All amounts are integers in **minor units** (centavos), with a currency code. So `3700 PHP` in the database means ₱37.00.

---

### The scenario

Mara has a wallet in your app. A **wallet** here is money she has topped up and can spend. Top-ups arrive through a payment provider's webhook.

Your database holds this table:

| wallet_id | currency | balance_minor |
| --- | --- | --- |
| 7 | PHP | 25400 |

Mara's receipts add up to ₱217.00, but the table says ₱254.00. **Her wallet is ₱37.00 too high.**

> [!question] Entry Prediction  
> Every change to this table ran inside a transaction. Using only the table above, can you work out which bug added the extra ₱37.00? Commit to **yes** or **no**, with one sentence of reasoning, before reading on.

> [!check]- Answer & Why  
> **No.** The table stores only the latest result. It holds nothing about the steps that produced it. Several different bugs can leave exactly this row, as the next section shows. Transactions don't help, because they control *how* a change happens and do not keep a record of *what the value was before*.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the whiteboard and the bound book

Picture a shop that keeps each customer's total on a whiteboard. Every purchase, someone wipes the number and writes a new one. When a customer disputes the total, there is nothing to inspect.

A second shop uses a bound book with numbered pages. Each movement gets its own line in ink, and the total is worked out at the bottom. A dispute is settled by reading down the lines.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Left, a hand erases and rewrites a single total on a whiteboard. Right, a bound book with numbered pages lists separate ink lines and a total at the bottom.](Attachments/ch02_it01_v1.jpg)
*An overwritten total keeps only the answer. A journal keeps the movements that produce the answer.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

The **Wiped and rewritten** side is what `UPDATE wallet SET balance_minor = ...` does. This is a **destructive update**: a write that replaces a value so that the old value is no longer in your data.

The picture has one limit. Ink is hard to erase, but a database row is not. Nothing about a table stops an `UPDATE` unless you arrange for that.

#### Representational: three histories, one row

Suppose this is what Mara really did:

1. Topped up ₱500.00.
2. Bought order A for ₱120.00.
3. Topped up ₱37.00 (provider event `evt_31`).
4. Bought order B for ₱37.00.
5. Bought order C for ₱163.00.

The correct result is ₱217.00. Each of these bugs gives ₱254.00 instead:

| Bug | What happened |
| --- | --- |
| **Duplicate delivery** | The `evt_31` webhook arrived twice, and both deliveries added ₱37.00. |
| **Lost update** | Orders B and C both read 41700 under READ COMMITTED. B wrote 38000. C then wrote 41700 − 16300 = 25400, erasing B's deduction. |
| **Hand edit** | Someone ran an `UPDATE` that added ₱37.00 while "fixing" a complaint. |

```mermaid
flowchart LR
    A["Webhook counted twice"] --> S["balance_minor = 25400"]
    B["Order B deduction overwritten"] --> S
    C["Manual +3700 edit"] --> S
    S -. "cannot work backwards" .-> Q["Which one happened?"]
```

Three different pasts lead to one identical present. You cannot run the arrows backwards.

#### Representational: keep the movements instead

Now record each movement as its own row. Here the duplicate-webhook bug happened:

| id | time | amount_minor | caused_by | running total |
| --- | --- | --- | --- | --- |
| 1 | 09:00 | +50000 | provider event evt_10 | 50000 |
| 2 | 09:40 | −12000 | order A | 38000 |
| 3 | 10:15 | +3700 | provider event evt_31 | 41700 |
| 4 | 10:16 | +3700 | provider event evt_31 | 45400 |
| 5 | 11:02 | −3700 | order B | 38000 |
| 6 | 11:02 | −16300 | order C | 25400 |

Rows 3 and 4 name the same event. The cause is now visible.

The signs here describe the wallet only: `+` means Mara has more to spend and `−` means less. They are **not** the debit and credit signs you learned earlier. Later units connect the two.

#### Abstract: the rule

An **append-only journal** is a table where each movement is added as a new row, and existing rows are never changed or deleted. To **append** means to add to the end. A mistake is corrected by adding another row.

A **derived balance** is a balance you calculate from the journal rows rather than keep as the original fact. For wallet $w$, currency $c$ and time $t$:

$$
\text{balance}(w,c,t)=\sum \text{amount of every row for } w \text{ and } c \text{ recorded up to } t
$$

```sql
CREATE TABLE wallet_journal (
  id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  wallet_id    BIGINT      NOT NULL,
  amount_minor BIGINT      NOT NULL CHECK (amount_minor <> 0),
  currency     CHAR(3)     NOT NULL,
  caused_by    TEXT        NOT NULL,
  recorded_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Current balance
SELECT currency, SUM(amount_minor) AS balance_minor
FROM wallet_journal
WHERE wallet_id = $1
GROUP BY currency;

-- Past balance: add one condition
SELECT currency, SUM(amount_minor) AS balance_minor
FROM wallet_journal
WHERE wallet_id = $1 AND recorded_at <= $2
GROUP BY currency;
```

The syntax is PostgreSQL. `$1` and `$2` are parameters your code supplies. `TIMESTAMPTZ` stores a moment in time, and `now()` fills it in automatically. A wallet with no rows returns no result, so your code should treat that as zero.

The amount column is an integer on purpose. A sum over thousands of binary fractions would accumulate representation error.

---

### Worked Example: explain and repair Mara's wallet

**Step 1. State the gap.** The system shows 25400 and the receipts support 21700. The gap is +3700.  
*Why:* a signed gap tells you what size and direction of movement to look for.

**Step 2. List the movements** for wallet 7, ordered by `id`.  
*Why:* you are looking for the reason, and the reasons are in the rows.

**Step 3. Match rows to real events.** Rows 3 and 4 both cite `evt_31`, but Mara paid once.  
*Why:* two rows of 3700 are not suspicious by themselves, since someone can top up twice. The shared cause is the evidence. You would confirm it against the provider's own record.

**Step 4. Append a correction.** Leave row 4 where it is.

```sql
INSERT INTO wallet_journal (wallet_id, amount_minor, currency, caused_by)
VALUES (7, -3700, 'PHP', 'correction of row 4: evt_31 recorded twice');
```

*Why:* deleting row 4 would give the right total but erase the fact that Mara could briefly spend ₱37.00 she never paid.

**Step 5. Verify both present and past.** Say the correction is recorded at 14:30.

| Question | Result |
| --- | --- |
| Balance now | 25400 − 3700 = **21700** |
| Balance as recorded at 10:30 | 50000 − 12000 + 3700 + 3700 = **45400** |

*Why:* the present is now right, and the past still shows what the system actually believed, mistake included.

#### Faded Example: your turn

Wallet 9 should hold 65000, but order D was charged twice:

| id | time | amount_minor | caused_by |
| --- | --- | --- | --- |
| 1 | 08:00 | +100000 | provider event evt_50 |
| 2 | 08:30 | −25000 | order D |
| 3 | 08:31 | −25000 | order D |
| 4 | 09:00 | −10000 | order E |

> [!question] Faded Step  
> The current sum is 40000, and rows 2 and 3 share a cause. You record a correction at 10:00.
>
> 1. What `amount_minor` and `caused_by` do you append?
> 2. After the correction, what is the balance now?
> 3. After the correction, what is the balance as recorded at 08:45?

> [!check]- Answer & Why
>
> 1. `+25000`, with something like `correction of row 3: order D charged twice`. The wrong movement took value away, so the correction puts it back, and the text points to the row it answers.
> 2. `100000 − 25000 − 25000 − 10000 + 25000 = 65000`.
> 3. `100000 − 25000 − 25000 = 50000`. The correction was recorded at 10:00, so a query for rows up to 08:45 excludes it. A later fix does not rewrite what was recorded earlier.

---

### First-Principles Mechanism & Misconceptions

#### Why the journal can answer and the column cannot

The **state** of your data is what it holds right now. A destructive update turns old state plus a change into new state, then keeps only the new state. Many combinations give the same result, so the result cannot tell you which one occurred.

An `INSERT` into a journal keeps the change itself. From the changes you can always compute the total. From the total alone you cannot recover the changes. That one-way relationship is why the journal is the original record and the balance is derived.

#### Misconception 1: "A balance column is safe if updates are transactional"

> [!question] Predict  
> You wrap the webhook handler in a transaction and use `balance_minor = balance_minor + 3700`, so no update can be lost. The webhook is delivered twice. What is in the table, and what evidence of the problem remains there?

> [!check]- Answer & Why  
> **Refute:** both transactions commit correctly, the balance rises by 7400, and the table shows no sign of which event caused it. Atomicity means all of a transaction happens or none of it does. Durability means a committed result survives. Neither one remembers the previous value or the reason for the change.
>
> **Repair:** transactions protect *how* a change is applied. For money, you also need each change stored as a row. Do both in the same transaction.

#### Misconception 2: "Application logs can reconstruct the history"

A **log** is the stream of messages your program writes while it runs, such as `credited wallet 7`.

> [!question] Predict  
> The handler writes a log line and also updates the database. Name one way the log says money moved when it did not, and one way money moved with no log line.

> [!check]- Answer & Why  
> **Refute:** the log line is written, then the transaction rolls back, so the log reports money that never moved. Or the commit succeeds and the process crashes before logging, so money moved silently. This is a **dual write**: two destinations with no shared commit. Logs may also be deleted after a few weeks, or written as free text that is unreliable to add up.
>
> **Repair:** keep logs for debugging. Put the financial record in the database, where the journal row commits or rolls back together with the rest of the change.

#### Misconception 3: "A journal also stops double-spending"

> [!question] Predict  
> A wallet's journal sums to 10000. Two sessions under READ COMMITTED each sum it, see enough money, and each append −8000. What happens?

> [!check]- Answer & Why  
> **Refute:** both inserts succeed and the derived balance is −6000. Neither row overwrites the other, so nothing is lost from the record. But each session made its decision from a sum that became out of date. This is the same **check-then-act gap** behind your first double-spend.
>
> **Repair:** the journal gives you an honest history. Preventing overspending still requires concurrency control, which is a separate job.

#### Boundary conditions

| Situation | What to know |
| --- | --- |
| Repeated webhook | The journal *exposes* a duplicate. It does not *prevent* one. |
| Someone edits a journal row | The history is damaged. In this unit, append-only is a rule your code follows, and it is not yet tamper-evident. |
| "Balance at 10:30" | In PostgreSQL, `now()` is the time the transaction *started*. A row can carry 10:29 but commit after 10:30, so this query may differ from what a screen showed at 10:30. |
| Summing gets slow | You may keep a stored total as a **cache** (a copy kept for speed). Change it in the same transaction as the journal insert, and check that the two agree. |

That agreement check is an executable invariant:

```sql
SELECT wallet_id, currency, balance_minor
FROM wallet
WHERE balance_minor <> (
  SELECT COALESCE(SUM(amount_minor), 0)
  FROM wallet_journal
  WHERE wallet_journal.wallet_id = wallet.wallet_id
    AND wallet_journal.currency  = wallet.currency
);
```

The inner query adds up the journal for each wallet row, and `COALESCE(..., 0)` uses zero when there are no rows. A returned row means the copy and the journal disagree, so investigate. No returned rows does **not** prove the history is right: a duplicate applied to both will still agree.

---

### Contrasting Cases

| Design | Destructive? | Can it explain a wrong number? | Verdict |
| --- | --- | --- | --- |
| **Wallet journal:** one row per top-up, purchase and correction | No | Yes, row by row | Append-only journal with derived balance |
| **Download credits:** +10 when a plan is bought, −1 per download | No | Yes | Same pattern for an **entitlement** (a right to use something), not money |
| **Balance column plus log file** | Yes | Only by guesswork if the log is incomplete | Not a journal |
| **Movements table where staff `UPDATE` wrong amounts** | Yes | Not for the edited rows | Looks like a journal, but is not append-only |
| **User's colour theme setting** | Yes | No, and usually nobody needs it to | Overwriting is reasonable, since no value is at stake |

The test is not "is there a history table?" Ask two things: **is every change of value a new row, and do existing rows stay as they were?**

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each block.

> [!question] 1. Mechanism recall  
> Explain to a teammate why `balance_minor = 25400` cannot tell you why it is ₱37.00 too high, and what a journal stores that changes this.

> [!check]- Answer & Why  
> The column keeps only the latest result, and different sequences of events can produce the same result. A journal keeps each movement with its amount, time and cause, so you can inspect the steps and recompute the total. A good answer mentions that information was discarded. "We didn't log enough" misses the point.

> [!question] 2. Discrimination  
> A team inserts a row for every movement. When a payment is reversed, they delete the original row. The total is always correct. Is this an append-only journal? Why does it matter?

> [!check]- Answer & Why  
> **No.** Deleting changes the recorded past. You can no longer show that the payment happened, that the value was available for a while, or that it was reversed. A balance query for an earlier time now gives a different answer than before. Append an opposite row instead.

> [!question] 3. Novel transfer  
> A coworking space sells meeting-room minutes to companies. Company 4 has these events:
>
> - Mon 09:00: provider webhook confirms a purchase of 600 minutes
> - Mon 13:00: booking K uses 90
> - Tue 10:00: booking L uses 120
> - Wed 08:00: booking K is cancelled and its minutes are returned
>
> Write the journal rows. Give the balance now and as recorded at Tuesday 12:00. Then say which part of the multi-party workflow these rows do **not** yet describe.

> [!check]- Answer & Why
>
| amount_minutes | caused_by | recorded |
| --- | --- | --- |
| +600 | provider event for purchase | Mon 09:00 |
| −90 | booking K | Mon 13:00 |
| −120 | booking L | Tue 10:00 |
| +90 | cancellation of booking K | Wed 08:00 |
>
> Now: **480**. At Tuesday 12:00: `600 − 90 − 120 =` **390**. Minutes are already whole units, so no currency exponent is needed. The unit of measure is minutes, and it should be clear from the column or table.
>
> The rows track only the company's minutes. They don't show the money the company paid, where that money is now, or what the coworking space owes or has earned. A full record needs to follow value across all parties, which later units address.

> [!question] 4. Spiral link  
> Write a violation query that finds any wallet and currency whose derived balance is below zero. Which earlier bug could cause a result, and would the query have prevented it?

> [!check]- Answer & Why
>
> 
>
```sql
SELECT wallet_id, currency, SUM(amount_minor) AS balance_minor
FROM wallet_journal
GROUP BY wallet_id, currency
HAVING SUM(amount_minor) < 0;
```
>
> `HAVING` filters groups after they are summed, much as `WHERE` filters rows. The double-spend under READ COMMITTED could produce a result. The query **detects** it afterwards and does not **prevent** it. Note also that a double-spend that leaves the balance at zero or above would not appear if the rule being broken is something else, such as one order being charged twice.

---

### Retention Anchors

**Primitives**

- **Destructive update:** overwrite a value and lose the old one.
- **Append-only journal:** add a row per movement, and never change or delete rows.
- **Derived balance:** sum the rows, grouped by currency.

**Causal edges**

- Overwriting → different histories look identical → the error cannot be explained from that data.
- Keeping movements → any total can be recomputed → past balances and causes can be inspected.
- Correcting by appending → the present becomes right → the recorded past stays visible.

**Refuted misconceptions**

- "Transactions make a balance column safe." They do not preserve history.
- "Logs are enough." They do not commit together with the data.
- "A journal prevents duplicates and overspending." It records them, and prevention is separate work.

**One line to keep:** *Store what happened, and calculate where you are.*
