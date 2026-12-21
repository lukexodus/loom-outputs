---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Keys] Why can sample data disprove that a column is a key but never prove it?

A: One duplicate breaks uniqueness, but the absence of duplicates so far says nothing about rows that may arrive later.

Extra: A key comes from a real-world rule about all legal states, not from today's state.

---

Q: [Ch01 / Keys] `(member_id)` is unique in `members`. Why is `(member_id, email)` not a candidate key?

A: It has a spare column, since `member_id` alone already identifies the row.

Extra: Passing the "can two legal rows agree?" test shows uniqueness, but a candidate key must also be minimal.

---

Q: [Ch01 / Foreign Keys] A non-NULL foreign key references a declared key. Why does it find exactly one target row?

A: The foreign key guarantees at least one match, and the target key guarantees at most one.

Extra: A NULL foreign key is allowed unless forbidden, and it references no row.

---

Q: [Ch01 / Relations] A table has no declared key or uniqueness constraint. How can it depart from a relation?

A: It can accept identical rows, so it behaves as a bag and not a set.

Extra: A real-world uniqueness rule is enforced only when it is declared as a constraint.

---

Q: [Ch01 / Projection] Why can $\pi_L(R)$ produce duplicate candidates even when $R$ has none?

A: Projection may drop the columns that told two rows apart.

Extra: Set-based algebra removes the copies, while SQL keeps them unless you write `DISTINCT`.

---

Q: [Ch01 / σ and π] When can $\sigma_p(\pi_L(R))$ be rewritten as $\pi_L(\sigma_p(R))$, and the reverse?

A: When the predicate $p$ uses only columns in $L$.

Extra: If $p$ needs a dropped column, filtering after projection is not even defined.

---

Q: [Ch01 / DISTINCT] `enrolments` has key `(student_id, course_id)`, both NOT NULL. Does `SELECT student_id FROM enrolments WHERE course_id = 'DB'` need `DISTINCT`?

A: No. With the course fixed, each student can appear at most once.

Extra: Without the filter, a student enrolled in several courses would repeat.

---

Q: [Ch01 / σ and π] Why can filtering and projecting one table not answer "which students passed every course they took"?

A: σ tests each row alone, so it cannot check a condition across all of one student's rows.

Extra: It can answer "passed at least one" because a single qualifying row is enough.

---

Q: [Ch01 / NULL] You need every row whose `score` is not 50, including missing scores. What `WHERE` condition works?

A: `score <> 50 OR score IS NULL`

Extra: `score <> 50` is UNKNOWN for NULL, and `WHERE` keeps only TRUE.

---

Q: [Ch01 / Three-Valued Logic] Why does `NOT (score = 50)` still exclude a NULL score?

A: `score = 50` is UNKNOWN, and NOT UNKNOWN remains UNKNOWN.

Extra: With F = 0, U = ½, T = 1, NOT is $1-x$, so ½ stays ½.

---

Q: [Ch01 / Three-Valued Logic] Why is `FALSE AND UNKNOWN` FALSE rather than UNKNOWN?

A: One FALSE side settles an AND, whatever the unknown side might be.

Extra: The mirror case is `TRUE OR UNKNOWN`, which is TRUE.

---

Q: [Ch01 / NULL] How does the treatment of two NULLs differ between `=` and `DISTINCT`?

A: `=` gives UNKNOWN, but `DISTINCT` treats the two NULLs as duplicates.

Extra: Grouping and set operations follow the `DISTINCT` notion of sameness.

---

Q: [Ch01 / COALESCE] Scores are 80, NULL and 100. What does `AVG(COALESCE(score, 0))` return, compared with `AVG(score)`?

A: 60, compared with 90.

Extra: Turning "unknown" into zero is a modeling decision that changes both the sum and the divisor.

---

Q: [Ch01 / Joins] Join values are `R = {1, 1, 2, NULL}` and `S = {1, 1, 1, 2, NULL}`. How many rows does the inner equijoin return?

A: 7, from $2 \times 3$ for value 1 plus $1 \times 1$ for value 2.

Extra: Matching counts multiply per value, and NULL never matches under `=`.

---

Q: [Ch01 / Joins] Why can an equijoin of `loans` to `members` on the member key never return more rows than `loans`?

A: The key lets each loan match at most one member.

Extra: A NOT NULL foreign key also guarantees at least one match, giving exactly one row per loan.

---

Q: [Ch01 / Joins] "An inner join is defined as a filtered product." Why does this not mean the database must build the product?

A: The definition fixes the result, not the execution method.

Extra: Any physical plan is acceptable if it returns the same rows with the same multiplicities.

---

Q: [Ch01 / Outer Joins] Why can `members LEFT JOIN loans ... WHERE loans.status = 'open'` lose members who have no loan?

A: Their padded `status` is NULL, so the `WHERE` test is UNKNOWN and removes them.

Extra: Put the condition in `ON` if it defines which loans count as partners.

---

Q: [Ch01 / Outer Joins] In `members m LEFT JOIN loans l ON l.member_id = m.id AND m.city = 'Cebu'`, what happens to members from other cities?

A: They remain, each padded with NULLs in the loan columns.

Extra: `ON` controls matching; to remove preserved rows, filter them in `WHERE`.

---

Q: [Ch01 / Anti-Join] After a left join, why test the right table's primary key with `IS NULL` to find rows with no partner?

A: A stored primary key is never NULL, so a NULL there can only be padding.

Extra: A nullable column could be NULL in a real matched row.

---

Q: [Ch01 / Set Operations] When must you use `UNION ALL` instead of `UNION`?

A: When repeated rows are separate records that must all survive.

Extra: `UNION` removes duplicates both across inputs and within a single input.

---

Q: [Ch01 / Set Operations] `loans(member_id, book_id)`: why does `WHERE book_id = 1 AND book_id = 2` fail to find members who borrowed both books?

A: `AND` requires one row to satisfy both, and one `book_id` cannot be 1 and 2.

Extra: `INTERSECT` the `member_id` results for each book.

---

Q: [Ch01 / Set Operations] How do you find members who have never borrowed book 1, including members with no loans?

A: All member IDs `EXCEPT` the member IDs that have a loan of book 1.

Extra: `book_id <> 1` only finds loans of other books; the starting collection belongs on the left.

---

Q: [Ch01 / Set Operations] Why can intersecting only `name` columns report a false "both"?

A: Two different people with the same name compare as one identical row.

Extra: Set operators judge the selected columns only, so include the key.

---

Q: [Ch01 / Grouping] "Members with more than 3 open loans": which clause takes "open", and which takes "more than 3"?

A: "Open" goes in `WHERE`, and `COUNT(*) > 3` goes in `HAVING`.

Extra: `WHERE` filters rows before grouping; `HAVING` filters the groups' summaries.

---

Q: [Ch01 / Counting] In a `members LEFT JOIN loans` report grouped by member, why use `COUNT(loans.id)` for loan totals, where `id` is the primary key?

A: It skips the padded NULL, so a member with no loans gets 0.

Extra: `COUNT(*)` counts the padded row and reports 1.

---

Q: [Ch01 / Aggregates] A query with no `GROUP BY` sums and counts zero rows. How do `SUM(x)` and `COUNT(x)` differ?

A: `SUM(x)` is NULL, while `COUNT(x)` is 0.

Extra: A sum of zero and no values to sum are reported differently.

---

Q: [Ch01 / Grouping] A filter removes every row. Why does `COUNT(*)` return one row without `GROUP BY` but none with it?

A: Without `GROUP BY` there is always one group; with it, groups exist only for rows that are present.

Extra: To report zeros per entity, start from the complete entity list and left join.

---

Q: [Ch01 / Logical Order] Why does PostgreSQL reject a `SELECT` alias used in `WHERE`?

A: `WHERE` is logically evaluated before `SELECT` creates the alias.

Extra: `ORDER BY` comes after `SELECT`, so it can use the alias.

---

Q: [Ch01 / Logical Order] Why can adding a `WHERE` condition change a group's total, while adding a `HAVING` condition cannot?

A: `WHERE` changes the rows fed into the aggregate; `HAVING` only keeps or drops the finished group.

Extra: This follows from the order `WHERE → GROUP BY → HAVING`.

---

Q: [Ch01 / ORDER BY and LIMIT] Two rows tie on `score` at the `LIMIT` boundary. How do you make the selected rows deterministic?

A: Add a unique tiebreaker to `ORDER BY`, such as `ORDER BY score DESC, id`.

Extra: Without it, either tied row may be returned.

---

Q: [Ch01 / Query Design] A question asks for a total "for each member". What should you write before any SQL?

A: A grain sentence stating what one result row means, here "one row per member".

Extra: The grain determines the grouping and exposes joins that multiply rows.

---

Q: [Ch01 / Fan-Out] One member has 2 loans and 3 fines. You join both to the member and then sum fines. By what factor is the total inflated?

A: 2, because each fine is repeated once for each loan.

Extra: Drop `loans` if the question does not need it; otherwise summarize each child table before combining.

---

Q: [Ch01 / Fan-Out] Why is `SUM(DISTINCT amount)` an unsafe repair for a join that duplicated fines?

A: It also collapses separate fines that happen to have the same amount.

Extra: Equal values do not mean the same entity.

---

Q: [Ch01 / Query Design] When is it safe to remove a joined table that contributes nothing to the aggregate?

A: When removing it preserves the intended filtering, grouping, output columns and row coverage.

Extra: A table that is not aggregated may still be essential, for example to include members with no loans.

---

Q: [Ch01 / Testing Queries] What small test case exposes fan-out between two child tables?

A: One parent with at least two rows in each child table.

Extra: With only one row per child, the multiplication factor is 1 and the bug stays hidden.
