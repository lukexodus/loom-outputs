---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Minor Units] Why must a stored money amount carry a currency code along with its integer?
A: The code sets the currency and exponent, so without it the integer has no defined value.
Extra: The integer `1250` means JPY 1250, USD 12.50 or KWD 1.250.

---

Q: [Ch00 / Minor Units] A provider expects minor units. What integer do you send for KWD 12.50?
A: `12500`
Extra: KWD has exponent 3, so multiply by 1000; assuming two decimals sends a tenth of the amount.

---

Q: [Ch00 / Minor Units] A shared helper converts every amount with `major * 100`. What happens to a JPY 500 charge?
A: It becomes `50000` minor units, which is 100 times too much.
Extra: JPY has exponent 0, so the factor must come from the currency code.

---

Q: [Ch00 / Binary Floating Point] Why can a binary float not store 0.1 exactly?
A: 0.1 has a factor of 5 in its denominator, so its binary expansion repeats and must be rounded.
Extra: Only fractions whose reduced denominator is a power of 2 terminate in binary.

---

Q: [Ch00 / Binary Floating Point] In Python, why does `int(0.29 * 100)` return `28`?
A: The product is slightly below 29, and `int` chops off the fraction.
Extra: A tiny representation error becomes a whole-centavo error once you chop or compare.

---

Q: [Ch00 / Exact Types] What is the difference between `Decimal("0.1")` and `Decimal(0.1)`?
A: The first is exactly 0.1; the second exactly preserves the float's nearby value.
Extra: `Decimal` cannot recover precision lost before it received the value.

---

Q: [Ch00 / Exact Types] Your code stores integer centavos. Why can a float still corrupt an incoming JSON amount?
A: The JSON reader may turn a decimal number into a float before your code sees it.
Extra: In Python, `json.loads(..., parse_float=Decimal)` keeps the decimal text exact.

---

Q: [Ch00 / Rounding] You split `10000` centavos three ways with `10000 // 3`. What must the program still decide?
A: Who receives the remaining 1 centavo.
Extra: Exact types preserve amounts but do not choose an allocation or rounding rule.

---

Q: [Ch00 / Keys] A payment event is delivered twice and each insert gets a new row ID. What stops the second copy from being stored?
A: A unique constraint on the event's own reference.
Extra: A generated primary key identifies the row, not the real-world event.

---

Q: [Ch00 / Constraints] Why is an application's "already exists?" check not enough to prevent duplicates?
A: Two sessions can both see no row before either one inserts.
Extra: The check helps produce a friendly message; the database's unique constraint enforces the rule.

---

Q: [Ch00 / Constraints] What different question does a foreign key answer from a primary key?
A: A foreign key asks whether the referenced row exists; a primary key asks which row this is.
Extra: A valid reference does not prove that it points to the correct row for the business event.

---

Q: [Ch00 / Constraints] Why might an amount column need `NOT NULL` in addition to `CHECK (amount > 0)`?
A: A `CHECK` does not reject `NULL`.
Extra: A comparison with `NULL` is unknown, and SQL checks reject only false results.

---

Q: [Ch00 / SQL Writes] A payment should become paid only if it is still pending. Where do you put the pending condition?
A: In the `UPDATE` statement's `WHERE`, together with the payment's ID.
Extra: A separate earlier check can be out of date when the write runs.

---

Q: [Ch00 / SQL Writes] A conditional `UPDATE` reports 0 rows and no error. What do you know?
A: No row passed `WHERE`, so nothing was changed.
Extra: Your program must treat an unexpected count as a failure or investigate it.

---

Q: [Ch00 / SQL Filters] Why can `status = 'pending' AND id = ? OR id = ?` change a non-pending row?
A: `AND` binds before `OR`, so the second ID bypasses the status test.
Extra: Write `status = 'pending' AND (id = ? OR id = ?)`.

---

Q: [Ch00 / SQL Totals] A total is `SUM(amount)` over zero matching rows. What comes back?
A: `NULL`, not `0`.
Extra: Use `COALESCE(SUM(amount), 0)` when an empty set should mean zero.

---

Q: [Ch00 / History] Why prefer adding a movement row over overwriting a stored value when history matters?
A: Adding preserves the earlier facts, while overwriting loses the old value.
Extra: A preserved history is not automatically tamper-evident or immutable.

---

Q: [Ch00 / Transactions] Marking a payment paid and adding its movement row are two writes. Why put them in one transaction?
A: A stop between them would otherwise leave the stored data inconsistent.
Extra: Sharing a function does not by itself make writes atomic.

---

Q: [Ch00 / Transactions] The second write in a transaction affects 0 rows but raises no error, when 1 was required. What should the program do?
A: Roll back the transaction and raise an error.
Extra: The database will not know your expected row count unless your code enforces it.

---

Q: [Ch00 / Transactions] An email call fails after a successful `COMMIT`. Can `ROLLBACK` undo the committed payment?
A: No.
Extra: Rollback discards only pending database changes; later effects need their own recovery plan.

---

Q: [Ch00 / Transactions] Why must a program handle the result of `COMMIT`?
A: The commit itself can fail.
Extra: Success must not be reported just because the earlier writes raised no error.

---

Q: [Ch00 / Query Parameters] Why pass values through `?` placeholders instead of building them into the SQL text?
A: The values are handled as data and cannot change the statement's structure.
Extra: Placeholder syntax varies by database driver, and placeholders do not validate business rules.

---

Q: [Ch00 / Lost Update] Two sessions read balance 100; one saves `read - 30`, then the other saves `read - 20`. Why is the final balance 80?
A: The second write uses its old copy and overwrites the first session's subtraction.
Extra: The correct balance is 50, yet both updates can succeed without an error.

---

Q: [Ch00 / Lost Update] Under `READ COMMITTED`, why does making a second writer wait not repair a value it calculated in Python?
A: Waiting does not recalculate the program's stale number.
Extra: A plain `SELECT` does not reserve the row against other writers.

---

Q: [Ch00 / Lost Update] How should a single-row debit be written so a waiting writer does not erase another debit?
A: Calculate inside the statement: `SET balance = balance - ?`.
Extra: Add `AND balance >= ?` to `WHERE` and check the row count if overdrafts are forbidden.

---

Q: [Ch00 / READ COMMITTED] Why can two `SELECT`s in one `READ COMMITTED` transaction return different values?
A: Each statement takes a fresh view of committed data when it starts.
Extra: Each statement also sees its own transaction's earlier writes.

---

Q: [Ch00 / Write Skew] What distinguishes write skew from a lost update?
A: Write skew changes different rows and breaks a shared rule; a lost update overwrites a change to the same value.
Extra: No single write has to replace another for the combined result to be invalid.

---

Q: [Ch00 / Write Skew] Two doctors are on call and at least one must remain. Why can both leave under `REPEATABLE READ`?
A: Each sees the other on call in its snapshot, then updates only its own row.
Extra: The row updates do not collide even though the decisions depend on each other.

---

Q: [Ch00 / Isolation Levels] A decision depends on rows another transaction may change. Which isolation level asks the database to reject non-serial outcomes?
A: `SERIALIZABLE`, used by every transaction that participates in the rule.
Extra: Explicit locking can also protect some rules; behavior differs by database, so test the one you use.

---

Q: [Ch00 / Serialization Retry] After a serialization failure, why retry the whole transaction instead of only the failed write?
A: The earlier reads and the decision may no longer be valid.
Extra: Retry from `BEGIN`, with a bounded number of attempts.

---

Q: [Ch00 / Isolation Portability] Why is the name `SERIALIZABLE` alone not proof that write skew is prevented?
A: Databases implement level names differently; Oracle's `SERIALIZABLE` can still allow write skew.
Extra: Verify the documented guarantee and test the exact database and rule.

---

Q: [Ch00 / Balance Equation] A customer pays in advance. Why is the cash not yet revenue?
A: You still owe the goods or service, so cash and a liability both increase.
Extra: Revenue is recognized as the promise is delivered, not merely because money arrived.

---

Q: [Ch00 / Balance Equation] What happens to the liability and revenue when you deliver an order paid in advance?
A: The liability decreases and revenue increases by the amount earned.
Extra: Any goods used also reduce an asset and create an expense.

---

Q: [Ch00 / Asset vs Expense] Why is buying stock for cash not yet an expense?
A: One asset, cash, becomes another asset, inventory.
Extra: The stock becomes an expense when it is used up or sold.

---

Q: [Ch00 / Customer Funds] A service receives ₱500 that it must later pay out to a customer. Which side of the balance equation offsets the cash increase?
A: A ₱500 liability to the customer.
Extra: Holding money does not by itself make it the service's income.

---

Q: [Ch00 / Balance Equation] Why does a balanced equation not prove that an event was recorded correctly?
A: A wrong account classification can still preserve $A = L + E$.
Extra: Booking an advance as revenue balances but overstates equity and omits the obligation.

---

Q: [Ch00 / Signed Amounts] With debit as `+`, what signs record ₱500 received as a customer advance?
A: Cash `+50000` and customer liability `-50000` centavos.
Extra: A negative liability line means the obligation increased.

---

Q: [Ch00 / Bank Statements] Your bank labels money received as a "credit". Why do you debit Cash in your books?
A: The statement uses the bank's viewpoint: its liability to you increased, while your asset increased.
Extra: Always ask whose books a debit or credit belongs to.

---

Q: [Ch00 / Display Signs] A liability has a raw balance of `-250000` centavos. How should its normal balance be shown?
A: As ₱2,500.00 owed, with the sign flipped for display.
Extra: Flipping the presentation must not change the stored ledger amounts.

---

Q: [Ch00 / Multi-Currency Entries] Why can `+100 PHP` and `-100 USD` not balance an entry?
A: Each currency must sum to zero separately.
Extra: Different currencies are different units even when their integers match.

---

Q: [Ch00 / Reversed Entries] Entries sum to zero, but Cash is ₱1,000 too low after a ₱500 receipt. What is a likely error?
A: The receipt was posted with its signs reversed.
Extra: Posting `-500` instead of `+500` creates a gap of exactly twice the amount.
