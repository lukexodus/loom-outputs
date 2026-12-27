## Chapter 0 Synthesis: Pre-training: Exact Money, Transactions and Accounting Signs

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    IN["Amount arrives from outside"]
    IN -->|"read as binary float"| BAD["Approximation: possible wrong centavo"]
    IN -->|"parsed from exact text"| INT["Integer minor units plus currency code"]

    INT -->|"division"| REM["Explicit remainder rule"]
    INT --> LINES["Signed lines: debit +, credit -"]
    EQ["Assets = Liabilities + Equity"] --> LINES
    LINES --> ZERO["Each entry sums to zero per currency"]

    ZERO --> WRITE["Write rows with SQL"]
    RULES["Keys and constraints refuse bad or repeated rows"] --> WRITE
    COUNT["WHERE clause and row count check"] --> WRITE

    WRITE -->|"several writes record one event"| TX["Transaction: all or nothing"]
    TX -->|"sessions overlap"| Q{"What does the decision depend on?"}
    Q -->|"only the row being updated"| ATOMIC["Condition and arithmetic inside UPDATE"]
    Q -->|"rows that others may change"| SER["SERIALIZABLE and retry the whole transaction"]
```

**How to read it:** each layer prevents a different failure. Exact numbers do not stop duplicates, unique keys do not stop partial writes, and transactions alone do not stop every concurrency error.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Integer minor units** vs **`Decimal`** | Storing and summing amounts | Parsing text and applying rates, then rounding by a stated rule | Fractions of a minor unit have no agreed owner |
| **`UNIQUE`** vs **`CHECK`** | Asking "has this been seen before?" | Asking "is this row's value allowed?" | A valid-looking amount is recorded twice |
| **Database constraint** vs **application check** | Guarding the stored data | Giving the user a helpful message early | Another code path or session gets bad data in |
| **`INSERT`** vs **`UPDATE`** | Recording that a new event happened | Changing the current state of something | Overwriting destroys history |
| **Error** vs **zero rows changed** | The statement or commit failed | The statement ran but nothing matched | Your program reports success for work never done |
| **Transaction** vs **isolation level** | Preventing half-finished writes | Controlling what overlapping transactions can do | "It's in a transaction" hides a race |
| **Conditional `UPDATE`** vs **`SERIALIZABLE`** | The rule lives in the row you change | The rule spans rows others can change | The combined rule breaks |
| **Lost update** vs **write skew** | One row: a change is overwritten | Different rows: a shared rule is broken | You apply a one-row fix to a many-row problem |
| **Debit/credit** vs **money in/out** | Recording a signed line on an account | Describing what happened to cash | Reversed entries |
| **Balanced** vs **correct** | Checking that lines sum to zero | Checking accounts, directions and amounts against the real event | A wrong entry passes every sum check |

### Interleaved Practice Set

> [!question] Problem 1: The coffee subscription  
> A customer pays in advance for three equal coffee deliveries. The provider sends `"12.500"` with currency `KWD`.
>
> 1. What integer do you store?
> 2. Write the signed entry for the advance payment.
> 3. Split the value across the three deliveries, then write the entry for the first delivery. Ignore the cost of the coffee.

> [!check]- Answer & Why
>
> 1. KWD has exponent 3, so store `(12500, "KWD")`. Parse the text exactly, without going through a float.
> 2. Cash is an asset going up. The undelivered coffee is a liability going up.
>
| Account | Signed amount |
| --- | --- |
| Cash | `+12500` |
| Customer deposits | `-12500` |
>
> 3. `12500 = 3 × 4166 + 2`. One valid rule gives the two extra units to the earliest deliveries: **4167, 4167, 4166**.
>
| Account | Signed amount |
| --- | --- |
| Customer deposits | `+4167` |
| Revenue | `-4167` |
>
> The raw liability balance is now `-8333`, shown to a reader as 8333 owed. Revenue is earned on delivery, not when the cash arrived.

> [!question] Problem 2: The repeated notification  
> A function handles a payment notification with no explicit transaction. Each statement saves on its own.
>
> 
>
```sql
UPDATE payments SET status = 'paid' WHERE id = ?;
INSERT INTO movements (event_ref, payment_id, amount_minor, currency)
VALUES (?, ?, ?, ?);
```
>
> The provider sends the same notification twice, and the server can crash at any moment. `movements` has its own row number as primary key and no other uniqueness rule. Find the defects and repair them.

> [!check]- Answer & Why  
> **Defects**
>
> - A crash between the statements can leave a paid payment with no movement.
> - The `UPDATE` does not require the payment to still be pending, and its count is ignored.
> - A new row number does not mean a new event, so the movement can be stored twice.
>
> **Repair:** add a unique constraint on `event_ref`, then run:
>
> 
>
```sql
BEGIN;
UPDATE payments SET status = 'paid'
 WHERE id = ? AND status = 'pending';
-- program: if the count is not 1, ROLLBACK and stop
INSERT INTO movements (event_ref, payment_id, amount_minor, currency)
VALUES (?, ?, ?, ?);
COMMIT;
-- program: on any error, ROLLBACK and re-raise
```
>
> A count of 0 needs a look: the payment may already be paid (a harmless repeat) or may not exist (a real problem). The status condition guards the state, and the unique key guards the event.

> [!question] Problem 3: Two withdrawals  
> A PostgreSQL wallet holds 100000 centavos, with `CHECK (balance_minor >= 0)`. Two `READ COMMITTED` sessions withdraw 70000 and 60000. Each reads the balance, checks it in the program, then writes `SET balance_minor = <computed value>`.
>
> What can go wrong? Does the `CHECK` help? Write a safe statement.

> [!check]- Answer & Why  
> Both sessions can read 100000. One computes 30000 and the other 40000. The later write replaces the earlier one, so **130000 centavos are paid out** while the wallet records only one withdrawal. This is a **lost update**.
>
> The `CHECK` does not help, because 30000 and 40000 are both allowed values.
>
> 
>
```sql
UPDATE wallets
   SET balance_minor = balance_minor - ?
 WHERE id = ? AND balance_minor >= ?;
```
>
> The second writer waits, then tests the condition against the newly committed balance. It matches 0 rows, and the program must decline the withdrawal. Record the ledger lines in the same transaction, only when the count is 1.

> [!question] Problem 4: One rule, two wallets  
> A customer has two PHP wallets with 50000 centavos each. Either may go negative, but their **sum** may not. Two PostgreSQL sessions run at `REPEATABLE READ`. Each sees a total of 100000 and withdraws 80000 from a different wallet.
>
> What happens, and what is the fix?

> [!check]- Answer & Why  
> Both commit, leaving a total of **-60000**. Each decided from a snapshot that lacked the other's change, and they wrote different rows, so there was no same-row conflict. This is **write skew**.
>
> Run every transaction that can affect this rule at `SERIALIZABLE`. When one is aborted with a serialization failure, retry the **whole** transaction: read, decide and write. On retry it sees a total of 20000 and declines.
>
> Putting a `SUM` subquery inside each `UPDATE` does not fix this at `REPEATABLE READ`, because each subquery still reads its transaction's snapshot.

### Novel Transfer Challenge

> [!question] The laundromat tap card  
> A laundromat sells prepaid cards. Washers send this message and **resend it if no reply arrives**:
>
> 
>
```json
{"tap_id": "W7-000918", "card": 12, "amount": 19.99, "currency": "PHP"}
```
>
> The current program:
>
> 1. Computes `int(json.loads(msg)["amount"] * 100)`.
> 2. Reads the card balance and checks that it is enough.
> 3. Writes the new balance and commits.
> 4. Inserts a history row and commits.
>
> Top-ups are booked as Cash `+`, Revenue `-`. The owner reports wrong charges, double charges and accounts that do not match the cards.
>
> Trace each symptom to a cause, then design the repair. Assume `tap_id` is unique across all washers.

> [!check]- Answer & Why  
> **Causes**
>
| Step | Problem | Effect |
| --- | --- | --- |
| Parsing | `19.99 * 100` is slightly below 1999, and `int` chops it to **1998** | Wrong charge |
| No unique event | A resent tap looks new | Double charge |
| Read, then write | Two taps can use the same old balance | Lost update |
| Two commits | A crash can save the balance without history | Records disagree |
| Top-up entry | Unused credit is a liability, not revenue | Balanced but wrong books |
>
> **Parse exactly**
>
> 
>
```python
data = json.loads(msg, parse_float=Decimal)
scaled = data["amount"] * 100          # PHP exponent is 2
if scaled != int(scaled):
    raise ValueError("too many decimal places")
amount_minor = int(scaled)             # 1999
```
>
> Also check that the currency is PHP and the amount is positive.
>
> **Constrain the data:** make `tap_id` unique and not null, make history reference an existing card, and require `balance_minor >= 0`.
>
> **Use one transaction**
>
> 1. Insert the tap with its `tap_id`. If it already exists, roll back and return the stored result.
> 2. Run the conditional update: subtract only where `balance_minor >= amount_minor`.
> 3. If 1 row changed, mark the tap accepted and insert its ledger lines.
> 4. If 0 rows changed, mark it declined with no ledger lines.
> 5. Commit, then reply.
>
> Saving declined taps means a resend gets the same answer, even if the card was topped up in between.
>
> **Correct entries**
>
| Event | Account | Signed amount |
| --- | --- | --- |
| ₱500.00 top-up | Cash | `+50000` |
|  | Card deposits (liability) | `-50000` |
| ₱19.99 wash | Card deposits (liability) | `+1999` |
|  | Revenue | `-1999` |
>
> This assumes the wash is delivered when the tap is accepted. A failed wash would need a new correcting entry.
>
> **Reconcile:** for PHP, the negated sum of the Card deposits lines should equal the sum of all card balances. Treat an empty sum as zero explicitly. A match is useful evidence, but it cannot prove that every entry is correct.

**Next Steps:** redo Problems 2 and 3 from a blank page, and state which specific failure each line of your repair prevents.
