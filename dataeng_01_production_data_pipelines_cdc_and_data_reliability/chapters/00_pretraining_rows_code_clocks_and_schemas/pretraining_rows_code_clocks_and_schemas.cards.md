---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Keys] A sender retries an event, and the receiver gives each arrival a fresh ID. Why does the primary key fail to block the duplicate?
A: The two copies have different key values, so they look like two separate records.
Extra: To recognise a retry, the ID must come from the source and stay the same on every attempt.

---

Q: [Ch0 / Keys] An order points to customer 42, who exists, but the order really belongs to customer 24. Will an enforced foreign key catch it?
A: No. The reference is valid even though it is wrong.
Extra: A foreign key checks that the target exists, not that it is the right target.

---

Q: [Ch0 / Keys] A copied table has a column called `order_id`. What must be true before you rely on it being unique?
A: A uniqueness or primary key rule must be enforced on this copy, or you must check the data for repeats.
Extra: Neither the column name nor a rule in the source system protects a copy.

---

Q: [Ch0 / SQL] A table has 5 rows, and `amount` is `NULL` in 2. What do `COUNT(*)` and `COUNT(amount)` return?
A: 5 and 3.
Extra: `COUNT(*)` counts rows, while `COUNT(amount)` counts non-`NULL` values.

---

Q: [Ch0 / SQL] Why does `WHERE amount <> 100` leave out rows where `amount` is `NULL`?
A: Comparing `NULL` with 100 gives unknown, and `WHERE` keeps only true rows.
Extra: To include them, add `OR amount IS NULL`.

---

Q: [Ch0 / SQL] A query without `ORDER BY` has listed the newest row first for months. Can your code depend on that?
A: No. Row order is not promised without `ORDER BY`.
Extra: A change in data or query plan can change the order without raising an error.

---

Q: [Ch0 / SQL] Ten sales rows belong to three customers. After `GROUP BY customer_id`, what does one output row represent, and how many rows are there?
A: One customer's group, so three rows.
Extra: Naming the input and output grain exposes totals computed at the wrong level.

---

Q: [Ch0 / Joins] Four orders have 2, 1, 0 and 3 matching payments. How many rows do the inner and left joins on payments return?
A: Inner: 6. Left: 7.
Extra: The left join adds one row for the order with no match.

---

Q: [Ch0 / Joins] An order worth 100 has three payment rows. You join, then run `SUM(orders.amount)`. What does this order contribute, and why?
A: 300, because its amount is repeated once per matching payment.
Extra: Reduce payments to one row per order before joining, if the report needs order grain.

---

Q: [Ch0 / Joins] A join inflated your revenue. Why can `SUM(DISTINCT amount)` make the answer wrong in a new way?
A: It also collapses separate orders that happen to have the same amount.
Extra: Equal values do not prove that two rows are accidental copies.

---

Q: [Ch0 / Joins] Order A has two payments, B has none and C has one. The inner join returns 3 rows for 3 orders. What is hidden?
A: B was dropped and A was duplicated, and the two effects cancel in the row count.
Extra: Reconcile keys and totals as well as the number of rows.

---

Q: [Ch0 / Joins] `orders LEFT JOIN payments` must keep unpaid orders, but `WHERE payments.status = 'paid'` removes them. Where should the condition go?
A: In the `ON` clause.
Extra: Unmatched rows have `NULL` status, so a later `WHERE` test rejects them.

---

Q: [Ch0 / Transactions] A two-step transfer runs in autocommit mode and fails after the debit. How does this differ from a failure inside one explicit transaction?
A: In autocommit the debit stays. In the transaction it can be rolled back with nothing applied.
Extra: Atomicity applies to one transaction, not to a series of separate commits.

---

Q: [Ch0 / Transactions] Maya has 200 points and Leo 100. You read Maya, a 30-point transfer from her to him commits, then you read Leo. What total do you see?
A: 330, although the true total is always 300.
Extra: When each `SELECT` takes its own view of committed data, two reads can straddle a commit.

---

Q: [Ch0 / Transactions] Why record a fixed transfer ID, under a primary key, in the same transaction as the balance changes?
A: A retry hits the repeated ID, so you can roll it back before the transfer applies twice.
Extra: The ID record and the balance changes must commit or fail together.

---

Q: [Ch0 / Transactions] Your correction script reports `UPDATE 0` and no error. What should you conclude?
A: No rows were changed, so the intended correction did not happen.
Extra: Check the affected row count against what you expected before committing.

---

Q: [Ch0 / Python] After `a = [[1], [2]]`, `b = a.copy()` and `b[0].append(9)`, what is `a[0]`?
A: `[1, 9]`.
Extra: `.copy()` makes a new outer list, but the inner lists are still shared.

---

Q: [Ch0 / Python] A loop sums rows `ann 5`, `bo 3`, `ann 2` by name, but `totals = {}` is inside the loop. What is left in `totals`?
A: Only `{"ann": 2}`.
Extra: The accumulator must be created once, before the loop, to remember earlier rows.

---

Q: [Ch0 / Errors] Contrast a syntax error on line 30 with a `KeyError` raised on line 30. What happens to the effects of lines 1–29?
A: With the syntax error they never ran. With the `KeyError` they already happened and remain.
Extra: An exception stops later steps but does not undo earlier ones, apart from what a transaction rolls back.

---

Q: [Ch0 / Errors] A loader uses `except Exception: pass` for each record and finishes cleanly. Why is that not evidence of a complete load?
A: Failed records may have been skipped without any trace.
Extra: Catch a named error and decide explicitly what happens to the rejected record.

---

Q: [Ch0 / Errors] A script saves 60 of 100 items, then crashes. What must you know before rerunning all 100?
A: Whether repeating the 60 saved items is safe.
Extra: A stable source ID with an enforced key can block duplicates on retry.

---

Q: [Ch0 / Python + SQL] Why pass a customer's name through `?` instead of building it into the SQL string?
A: The database then treats the name as a value, never as part of the command.
Extra: This prevents SQL injection and keeps names containing apostrophes from breaking the query.

---

Q: [Ch0 / Python + SQL] You have one value for one `?`. Which is the tuple, `(name)` or `(name,)`?
A: `(name,)`.
Extra: The comma makes the tuple; parentheses alone only group an expression.

---

Q: [Ch0 / JSON] A `Decimal` amount must survive a round trip through JSON exactly. What do you write, and what do you do on reading?
A: Write it as a string, then convert that string back to `Decimal`.
Extra: JSON does not preserve Python types, so both directions need an explicit conversion.

---

Q: [Ch0 / JSON] A script writes an export file inside a database transaction, then rolls back. What happens to the file?
A: It remains, with whatever was written to it.
Extra: The transaction undoes database changes only, so file output needs its own cleanup.

---

Q: [Ch0 / Python + SQL] In SQLite, how do you make several `SELECT`s from Python see one consistent state?
A: Run `BEGIN`, do all the reads, then `COMMIT`.
Extra: This is engine-specific: PostgreSQL's default `READ COMMITTED` takes a new view per statement, even inside `BEGIN`.

---

Q: [Ch0 / Time] A sale happens at `14:00+08:00` and is processed at `06:05Z` the same day. What is the delay?
A: 5 minutes.
Extra: `14:00+08:00` is `06:00Z`, so convert to a common offset before subtracting.

---

Q: [Ch0 / Time] A sale made at 23:58 on the 1st arrives at 00:03 on the 2nd. Which daily total gets it under event time, and under processing time?
A: Event time: the 1st. Processing time: the 2nd.
Extra: Event-time totals match when things happened, but late rows can revise them.

---

Q: [Ch0 / Windows] With 300-second tumbling windows starting at epoch 0, where does `t = 1000` belong?
A: In `[900, 1200)`.
Extra: `window_start = t - (t % 300)`.

---

Q: [Ch0 / Windows] Why use `start <= t < end` instead of ending each window at "end minus one second"?
A: It covers fractional seconds without gaps and puts each boundary instant in only one window.
Extra: With the shorter end, a time such as 59.5 seconds can fall between two windows.

---

Q: [Ch0 / Windows] A sale occurs at `06:00+08:00` on March 2. Which date gets it under UTC daily buckets and under Manila daily buckets?
A: UTC: March 1. Manila: March 2.
Extra: Moving bucket boundaries can change daily totals without changing the grand total.

---

Q: [Ch0 / Windows] A Python bucketing formula is ported to a SQL database whose `%` keeps the dividend's sign. Which timestamps may now be bucketed wrongly?
A: Negative ones that are not exactly on a boundary, meaning times before the 1970 epoch with no offset shift.
Extra: A negative remainder moves `window_start` in the wrong direction.

---

Q: [Ch0 / Schemas] A JSON Schema lists `coupon` under `properties` with type `string`, but not under `required`. How are `{}` and `{"coupon": null}` judged?
A: `{}` passes and `{"coupon": null}` fails.
Extra: Optional means the key may be absent; it does not make `null` an allowed value.

---

Q: [Ch0 / Schemas] A producer renames `amount`, and your code reads `order.get("amount", 0)`. Why is this worse than a crash?
A: Totals silently treat every renamed amount as zero.
Extra: For a required field, validate the record and read `order["amount"]`.

---

Q: [Ch0 / Schemas] A record has `amount: -500` where refunds are impossible, yet it passes a type-only schema. Which claim is still unproven?
A: That the record is correct.
Extra: Parsing checks the format and conformance checks the declared rules, neither of which guarantees business truth.

---

Q: [Ch0 / Compatibility] Under Avro, a new schema adds a field with no default. Which direction works: new reader with old data, or old reader with new data?
A: Only old reader with new data, which is forward compatibility.
Extra: The new reader cannot fill the field, while the old reader ignores it.

---

Q: [Ch0 / Compatibility] An old reader uses a JSON Schema with `additionalProperties: false`. A writer adds a field with a default. What happens?
A: The old reader rejects the record.
Extra: A default does not make an extra field acceptable to a closed schema.

---

Q: [Ch0 / Compatibility] A change is backward compatible but not forward compatible. Who should be upgraded first, and why?
A: Readers, because the new ones can read old data while old ones cannot read new data.
Extra: Start writing the new shape only after every affected reader has been upgraded.

---

Q: [Ch0 / Compatibility] A writer changes `amount` from pesos to centavos but keeps its name and integer type. Why can a compatibility check pass?
A: The structure is unchanged, although the meaning is now different.
Extra: Readers may report values 100 times too large without any read error.
