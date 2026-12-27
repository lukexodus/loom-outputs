---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch03]
status: draft
---

Q: [Atomic Spend / Read-Then-Write] A balance is 1,000. Two requests each read it, subtract 300 in application code and write the result. Why can a non-negative `CHECK` miss the bug?
A: Both can write 700. The value is legal, but one of the two spends has been lost.
Extra: A `CHECK` tests the resulting value, not whether it was computed from a stale one.

---

Q: [Atomic Spend / READ COMMITTED] In PostgreSQL, why can a guarded `UPDATE` prevent an overspend even at `READ COMMITTED`?
A: After waiting for a competing writer to commit, it re-tests its `WHERE` clause against the new row version.
Extra: The arithmetic must also use the current column value, such as `balance = balance - :amount`.

---

Q: [Atomic Spend / Row Count] A guarded spend completes without an error but affects 0 rows. What must the application do next?
A: Treat it as no spend and write no postings.
Extra: A false guard is not a database error, so only the row count reveals the refusal.

---

Q: [Atomic Spend / Duplicate vs Overspend] A wallet holds 1,000 and one 300 request arrives twice. What stops the second debit when the balance guard passes?
A: A unique business reference, written in the same transaction as the debit.
Extra: The guard asks whether funds suffice, not whether this request was already handled.

---

Q: [Atomic Spend / Technique Boundary] When is a guarded single-row `UPDATE` insufficient to enforce a money rule?
A: When the rule cannot be tested on the row being updated, such as a limit summed over many rows.
Extra: A row's re-checked `WHERE` clause does not serialize separate inserts elsewhere.

---

Q: [Row Locks / Plain vs Locking Read] Transaction A has updated a row but not committed. How does B's plain `SELECT` differ from B's `SELECT ... FOR UPDATE` at `READ COMMITTED`?
A: The plain read returns the last committed value without waiting. The locking read waits for A to finish.
Extra: Deciding from the plain read can therefore use a value that is about to be replaced.

---

Q: [Row Locks / Mixed Paths] One spending path uses `FOR UPDATE`. Another does a plain read, computes a balance and writes it. Is the account protected?
A: No. The second path can still write a result based on a stale value.
Extra: A lock protects a read-decide-write rule only when every writer follows a safe protocol.

---

Q: [Row Locks / Lock Order] A transaction locks accounts 5 and 9, then later locks account 1. Each pair was sorted. Why can it still deadlock?
A: Its overall order is 5, 9, 1, so a transaction locking 1 then 5 can form a cycle with it.
Extra: Collect all account IDs first, then lock them in one global order.

---

Q: [Row Locks / Balanced Journal] Why does "every entry sums to zero" not rule out a double-spend?
A: Two spends can each create a perfectly balanced entry.
Extra: Balancing checks the shape of an entry, not whether the funds were available.

---

Q: [Optimistic Concurrency / Locking Contrast] How does a version check differ from `FOR UPDATE` in when it handles a conflict?
A: A version check detects it at write time. `FOR UPDATE` makes competing lockers wait from read time.
Extra: The optimistic `UPDATE` still holds a row lock from the write until commit or rollback.

---

Q: [Optimistic Concurrency / Conflict Retry] A version-checked write affects 0 rows. Why is resending the same new balance wrong?
A: That balance and the decision behind it came from stale data. Re-read, re-decide, recompute and then write.
Extra: Swapping in only the newer version number would recreate the lost update.

---

Q: [Optimistic Concurrency / Separate Requests] A user loads a balance-related edit form and submits it minutes later. What must travel with the submission?
A: The row version read with the values the user saw.
Extra: Reading a fresh version at submit time would hide changes made while the form was open.

---

Q: [Concurrency Control / Selection] For a read-compute-write on one hot row that one statement cannot express, which is the better default: version check or `FOR UPDATE`?
A: `FOR UPDATE`.
Extra: With frequent collisions, waiting avoids repeatedly doing work that will be rejected.

---

Q: [Write Skew / Phantom Inserts] Two PostgreSQL transactions lock all of today's existing payout rows before summing. Why can both still exceed the limit?
A: Locking existing rows does not block either from inserting a new payout row.
Extra: The contenders need a conflict on something that already exists, or `SERIALIZABLE` with retry.

---

Q: [Write Skew / REPEATABLE READ] Why can `REPEATABLE READ` fail to enforce a daily `SUM` limit?
A: Both transactions can read the same snapshot total and insert different rows without a write conflict.
Extra: A stable snapshot does not guarantee that concurrent decisions are serializable.

---

Q: [Write Skew / Shared Row] At `READ COMMITTED`, why run the `SUM` as a new statement after locking the shared seller row?
A: The new statement's snapshot includes the previous lock holder's committed payout.
Extra: Every path that adds a payout must lock that same row first.

---

Q: [Write Skew / Running Total] How can a daily payout limit across many rows be enforced without summing them for each request?
A: Conditionally increment one shared seller-day total, and insert the payout in the same transaction only if 1 row changed.
Extra: The total row must already exist or be safely created first, with duplicate creation prevented by a unique key.

---

Q: [Write Skew / Single Statement] Why can one `INSERT ... SELECT` that checks a `SUM` still race at `READ COMMITTED`?
A: Two statements can each sum a snapshot that excludes the other's insert.
Extra: Being one statement does not by itself make contenders collide.

---

Q: [SERIALIZABLE / Meaning] What is the contrast between `SERIALIZABLE` execution and making transactions literally take turns?
A: Serializable transactions may run concurrently, but the database aborts one when no safe serial order can be guaranteed.
Extra: A retry loop is therefore part of correct use.

---

Q: [SERIALIZABLE / Retry Scope] A transaction gets error `40001` on its final `INSERT`. What must be retried?
A: The entire transaction body, beginning with its reads and decision, in a new transaction.
Extra: The failed statement depended on reads that may no longer justify it.

---

Q: [SERIALIZABLE / External Effects] Why must a payment-provider call happen outside the retry loop, after a successful commit?
A: A database rollback cannot undo the call, and a retry could make it again.
Extra: Moving the call does not by itself guarantee delivery or deduplication after a crash.

---

Q: [Balance Holds / Posted vs Available] A wallet has 1,000 posted and 700 in active holds. Should a 500 withdrawal succeed?
A: No. Only 300 is available.
Extra: Every spending path must subtract active holds, or reserved money can be spent twice.

---

Q: [Balance Holds / Hold vs Payment] Why does placing a hold lower available balance but leave posted balance unchanged?
A: It reserves money without moving value.
Extra: Capture is the step that pays and records the movement in the journal.

---

Q: [Balance Holds / Partial Capture] Posted is 1,000 with one active hold of 400. After capturing 250 and closing the hold, what is available?
A: 750.
Extra: Posted falls by 250 and held by 400, returning the unused 150 to available.

---

Q: [Balance Holds / Concurrent Reservation] Why must competing hold requests lock or conditionally update the same wallet row?
A: Separate hold inserts would not otherwise force them to collide over the same available money.
Extra: The hold record and cached held amount must commit together.

---

Q: [Capture vs Expiry / Competing Exits] Capture and the expiry job both found the same hold `active`. What ensures only one can finish it?
A: Each conditionally changes it from `active`, and proceeds only if 1 row changed.
Extra: Release and any other exit path need the same guard.

---

Q: [Capture vs Expiry / Deadline Enforcement] The expiry job is late and an expired hold still says `active`. What must stop capture?
A: The capture's `UPDATE` must require that the current time is before `expires_at`, along with `status = 'active'`.
Extra: The job cleans up state, while the capture statement enforces the deadline.

---

Q: [Capture vs Expiry / Time Boundary] With a PostgreSQL guard of `expires_at > now()`, can a transaction that began just before expiry still capture just after it?
A: Yes, if it still wins the `active` hold, because `now()` is fixed at transaction start.
Extra: A rule about the actual moment of update or commit would need a different time design.

---

Q: [Concurrency Harness / Barrier] Why release test workers from a barrier instead of simply starting them one after another?
A: To make their operations much more likely to overlap.
Extra: A barrier encourages a race but does not guarantee every dangerous interleaving.

---

Q: [Concurrency Harness / Success Count] A wallet has 1,000 available and 10 distinct 300 hold requests arrive together. If all finish without unexplained errors, what success count should the test require?
A: Exactly 3.
Extra: Checking only for no overspend would also pass a system that rejected everyone.

---

Q: [Concurrency Harness / Independent Evidence] Why is a correct-looking balance column insufficient proof that a trial passed?
A: It can disagree with the journal, active holds or success records.
Extra: Compare independent sources so one faulty cached value cannot vouch for itself.

---

Q: [Concurrency Harness / Negative Control] Why should the harness first make a deliberately unsafe implementation fail?
A: To show that the test can actually detect the race it targets.
Extra: Repeated passes add confidence only when the harness can produce the dangerous overlap.
