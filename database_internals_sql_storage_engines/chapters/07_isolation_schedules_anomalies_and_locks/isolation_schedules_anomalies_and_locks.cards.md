---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Schedules and Serializability] Why does a schedule that matches some serial order count as correct, even though its steps overlap?
A: Every transaction is correct alone, so every serial order is correct. A schedule with the same reads and final state as one of those orders inherits that correctness.
Extra: Correctness is borrowed from the serial order the schedule matches.

---

Q: [Ch07 / Schedules and Serializability] A schedule ends in the same final state as a serial order, but one transaction's reads differ from that order's reads. Is it serializable?
A: No. Serializable requires the same reads and the same final state as some serial order.
Extra: A matching final state alone is not enough.

---

Q: [Ch07 / Schedules and Serializability] Does "serializable" mean the steps physically run one transaction at a time?
A: No. It constrains the outcome, not the timing of steps.
Extra: Overlap is allowed because it cuts idle waiting. The overlap just must not produce an outcome no serial order could.

---

Q: [Ch07 / Schedules and Serializability] A numeric check shows a schedule matches a serial order. What does that establish?
A: Only that it matches for the starting values you tested.
Extra: It speaks for those inputs, not for every possible database state.

---

Q: [Ch07 / Conflicts and the Precedence Graph] When do you draw an arrow $T_i \to T_j$?
A: When $T_i$'s operation on an item came first, $T_j$'s later operation is on the same item, and the pair conflicts (different transactions, at least one write).
Extra: Check all three shapes (write-write, read-write, write-read). Read-read pairs never produce arrows.

---

Q: [Ch07 / Conflicts and the Precedence Graph] You are given a full history and asked "is it serializable?" What is the procedure?
A: Split the history by item, list the conflicting pairs, draw earlier-transaction → later-transaction arrows, then hunt for a cycle.
Extra: Skip two reads on the same item and skip two operations from the same transaction.

---

Q: [Ch07 / Conflicts and the Precedence Graph] You find a cycle in the precedence graph. What exactly do you conclude?
A: The schedule is not conflict-serializable. Do not claim its outcome is wrong.
Extra: The test is sufficient, not necessary. The blind-write example is a not conflict-serializable schedule whose outcome is still fine.

---

Q: [Ch07 / Conflicts and the Precedence Graph] The graph is acyclic. What does that give you?
A: The schedule is conflict-serializable, and every forward-pointing order of the graph is an equivalent serial run.
Extra: Several equivalent serial orders may exist.

---

Q: [Ch07 / Conflicts and the Precedence Graph] Why is looking only for two-node loops an unsafe way to check for a cycle?
A: Cycles can be longer, as in schedule E, so you must follow arrows until you return to a node or run out.
Extra: It is the same path-following as the ch00.it07 cycle hunt, with transactions as nodes.

---

Q: [Ch07 / Dirty Reads, Non-Repeatable Reads and Lost Updates] Non-repeatable read vs lost update: what question separates them?
A: Non-repeatable read: did someone commit a change between my two reads? Lost update: did the row change between my read and my write?
Extra: A lost update erases another write. A non-repeatable read only shows you two different answers.

---

Q: [Ch07 / Dirty Reads, Non-Repeatable Reads and Lost Updates] Why can "read, decide in program code, then write" lose an update?
A: The gap between the read and the write lets another transaction change the row, so the write rests on a stale read and overwrites that change.
Extra: The decision happens outside the database, so the database cannot recheck it.

---

Q: [Ch07 / Dirty Reads, Non-Repeatable Reads and Lost Updates] Why does `UPDATE ... SET seats = seats - 1 WHERE seats > 0` prevent overselling where read-then-write does not?
A: The calculation applies to the current row, and the `WHERE` rule is rechecked after any wait, so both changes count and no seat goes negative.
Extra: If zero rows were updated, the action was refused and your program must stop.

---

Q: [Ch07 / Dirty Reads, Non-Repeatable Reads and Lost Updates] Does wrapping the steps in `BEGIN`/`COMMIT` prevent non-repeatable reads or lost updates at PostgreSQL's default settings?
A: No. It gives atomicity only, and the default settings allow both anomalies, though not dirty reads.
Extra: Atomicity (all or nothing) is a different promise from isolation (how overlapping transactions see each other).

---

Q: [Ch07 / Phantoms and Write Skew] Phantom vs dirty read: what defines a phantom?
A: A row appears in or vanishes from a repeated predicate read because another transaction changed set membership. The change can be committed.
Extra: A dirty read is about uncommitted data. A phantom is about set membership in a repeated read of a condition.

---

Q: [Ch07 / Phantoms and Write Skew] Write skew writes different rows, so why does it still break a rule?
A: The conflict hides in the shared read set. Each transaction reads the set, decides its change is safe, and writes a different row, so the combined result violates the rule.
Extra: In the precedence picture each read precedes the other's set-changing write, forming a cycle, so no serial order matches.

---

Q: [Ch07 / Phantoms and Write Skew] Write skew vs lost update: which one needs the same row updated twice?
A: Lost update. Write skew writes different rows, so no same-row collision is visible.
Extra: This is why a same-row write check cannot catch write skew.

---

Q: [Ch07 / Isolation Levels in PostgreSQL] Read Committed vs Repeatable Read: what differs?
A: Read Committed gets a fresh committed view per statement. Repeatable Read gets one fixed view per transaction.
Extra: The fixed view blocks non-repeatable reads and phantoms.

---

Q: [Ch07 / Isolation Levels in PostgreSQL] How does a fixed view turn lost updates into errors?
A: Trying to overwrite a row that changed after your view was fixed forces an error instead of a silent overwrite.
Extra: Per the anchors, the lost-update risk at Read Committed applies to values computed outside and written back, not to `SET x = x + n`.

---

Q: [Ch07 / Isolation Levels in PostgreSQL] Why does write skew survive Repeatable Read, and which level catches it?
A: The fixed view does not stop writes that land on different rows. Only Serializable catches it.
Extra: [Inference] from the documentation. Verify with the experiment before relying on it. The cost is more SQLSTATE 40001 rerun-the-whole-transaction errors.

---

Q: [Ch07 / Isolation Levels in PostgreSQL] If you request Read Uncommitted in PostgreSQL, what behavior do you get?
A: Read Committed behavior, so dirty reads never occur.
Extra: A level name is not portable. PostgreSQL's differs from the standard's and from its own older versions. Other products are unverified.

---

Q: [Ch07 / Shared, Exclusive and Two-Phase Locking] A transaction requests a lock on an item. What do you check, and what are the S and X compatibility rules?
A: Check other holders of the same item. S is compatible only with S, and X is compatible with no other transaction's lock.
Extra: Reads need S or X. Writes need X.

---

Q: [Ch07 / Shared, Exclusive and Two-Phase Locking] What breaks two-phase locking, and what does obeying it buy you?
A: Acquiring any lock after a release breaks it. Obeying it orders transactions by lock point.
Extra: Pattern: acquire, then release, never back again.

---

Q: [Ch07 / Shared, Exclusive and Two-Phase Locking] Strict 2PL vs plain 2PL: what extra rule applies?
A: Strict 2PL holds X locks until the transaction ends. Check that commit or abort came before the X release.
Extra: Even so, "strict 2PL stops every anomaly" is a trap, and so is "2PL means no deadlocks".

---

Q: [Ch07 / Shared, Exclusive and Two-Phase Locking] A transaction thinks "I'm done with this row, so I can release it." Why is that dangerous under 2PL?
A: Any later acquisition after that release breaks the 2PL pattern, so the lock-point ordering guarantee is lost.
Extra: Release is only safe when the transaction will never acquire again.

---

Q: [Ch07 / PostgreSQL Row and Table Locks] Does a plain `SELECT` take locks in PostgreSQL?
A: No row locks, but always an `ACCESS SHARE` table lock.
Extra: So "locked row, so nobody can read it" is wrong, since plain reads can still proceed.

---

Q: [Ch07 / PostgreSQL Row and Table Locks] A statement hangs. What do you do first?
A: Run query 1 and follow `blocked_by` until you reach `{}`.
Extra: `pg_locks` showing no ungranted table lock does not mean nothing is waiting, because row waits look different.

---

Q: [Ch07 / PostgreSQL Row and Table Locks] Code reads a row, computes, then writes. What is the locking fix?
A: `BEGIN`, `SELECT ... FOR UPDATE`, `UPDATE`, `COMMIT`.
Extra: Locks last until the transaction ends, not until the statement ends, so the row stays protected across the compute step.

---

Q: [Ch07 / PostgreSQL Row and Table Locks] Why is "it's only waiting, so it blocks nothing" wrong?
A: A queued request can block later ones, because a new request is checked against held locks and queued requests.
Extra: `ROW EXCLUSIVE` is a table mode, not a row lock.

---

Q: [Ch07 / PostgreSQL Row and Table Locks] You run a schema change on a busy table. What precaution does the chapter give?
A: Set `lock_timeout` and look for old open transactions.
Extra: [Inference] The link is the queue rule above: a waiting schema-change request could block later requests behind an old open transaction. Verify against the chapter text.

---

Q: [Ch07 / Deadlocks and Retries] In a waits-for graph, which way do arrows point, and what makes it a deadlock?
A: Waiter → blocker. Waiting alone is not deadlock, and a deadlock needs a cycle.
Extra: Mutual waiting is the two-node case.

---

Q: [Ch07 / Deadlocks and Retries] How do you prevent deadlocks when a transaction holds one lock and will ask for another?
A: Lock in one agreed order across all code paths, at the needed strength the first time.
Extra: Check the order across all paths, not just within one function.

---

Q: [Ch07 / Deadlocks and Retries] You get `40P01`. What is the correct recovery, and when do outside actions like emails go?
A: Roll back and rerun the whole transaction, including its reads and decisions. Perform outside actions only after `COMMIT` succeeds.
Extra: Rerunning only the failed statement would reuse stale reads and decisions.

---

Q: [Ch07 / Deadlocks and Retries] What is the limit of PostgreSQL's deadlock detection?
A: It can detect only the waits it can see.
Extra: Waits that happen outside the database, such as in application code, are invisible to it.

---

Q: [Ch07 / Protecting Rows That Do Not Exist Yet] Which defense fits "no two rows may clash" (equal key or overlap), and which fits count or total rules?
A: Clash rules: a `UNIQUE` or `EXCLUDE` constraint. Count or total rules: lock a shared parent row then check, or create a row to lock, or lock the table.
Extra: A constraint makes the conflicting insert wait, then error if the first writer commits. It binds every writer, but only for the rule it can express.

---

Q: [Ch07 / Protecting Rows That Do Not Exist Yet] Why do PostgreSQL row locks fail to stop concurrent inserts after an empty predicate read?
A: An empty result takes no row locks, so there is nothing to block concurrent inserts.
Extra: InnoDB gap locks can cover absent rows, depending on isolation level and the index searched.

---

Q: [Ch07 / Protecting Rows That Do Not Exist Yet] How does locking a parent row help with rules about absent rows?
A: It turns a clash over absent rows into a wait on an existing row. The waiting writer's later check then sees the committed row.
Extra: This works only if every writer follows the locking convention.
