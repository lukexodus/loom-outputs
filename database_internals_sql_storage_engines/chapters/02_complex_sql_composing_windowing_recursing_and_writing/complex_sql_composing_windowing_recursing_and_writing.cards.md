---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Scalar Subqueries] In `WHERE price > (SELECT AVG(price) FROM items WHERE category = 'x')`, category `x` has no items. What does the outer query return?
A: No rows, and no error.
Extra: `AVG` over zero rows is `NULL`, so the comparison is UNKNOWN and `WHERE` keeps only TRUE.

---

Q: [Ch02 / Scalar Subqueries] A query with `= (SELECT id FROM users WHERE name = 'Ana')` works today. Why can it still be unsafe?
A: Nothing shown guarantees at most one row. A second `Ana` would make the query fail at run time.
Extra: The guarantee must come from the query or a constraint, such as equality on a unique key, not from the current data.

---

Q: [Ch02 / IN vs JOIN] A customer has three orders. How often does that customer appear with `IN (SELECT customer_id FROM orders)`, compared with an inner join to `orders`?
A: Once with `IN`, three times with the join.
Extra: `IN` only tests membership for each outer row, while a join emits one row per matching pair.

---

Q: [Ch02 / NOT IN and NULL] Why can one `NULL` in the inner list make `NOT IN` return no rows?
A: A value that matches nothing else still has an UNKNOWN comparison with `NULL`, so the predicate never becomes TRUE.
Extra: A value that does match gives FALSE, so neither kind of row survives `WHERE`.

---

Q: [Ch02 / Derived Tables] You need the average **customer** total, but `orders` has one row per order. What must the derived table's grain be?
A: One row per customer, holding that customer's total. The outer query then applies `AVG`.
Extra: `AVG(amount)` directly on `orders` averages orders, not customers.

---

Q: [Ch02 / Correlated Subqueries] What makes a subquery correlated rather than independent?
A: It reads a value from the current outer row.
Extra: Its answer can change from row to row, although the database need not physically execute it once per row.

---

Q: [Ch02 / EXISTS] Why is `EXISTS (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id)` TRUE even for a customer with no orders?
A: An aggregate without `GROUP BY` returns one row, here containing 0, and `EXISTS` tests only whether a row exists.
Extra: To test for orders, remove the aggregate and use `SELECT 1`.

---

Q: [Ch02 / Lost Correlation] `customers` and `orders` both have an `id` column. In `EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = id)`, which `id` is used?
A: `o.id`, the inner one, so the intended correlation is silently lost.
Extra: An unprefixed name binds to the nearest scope that has it, so write `c.id`.

---

Q: [Ch02 / NOT EXISTS vs NOT IN] Why does a `NULL` `customer_id` in `orders` not empty a `NOT EXISTS` search for customers without orders?
A: The `NULL` row simply fails the equality match, so it does not count as evidence of an order.
Extra: `NOT EXISTS` asks whether any row qualified, not whether every comparison in a list was definitely unequal.

---

Q: [Ch02 / For-Every Questions] In "students who passed every required course", what does a row returned by the middle subquery represent?
A: A required course that the current student has not passed.
Extra: The outer `NOT EXISTS` rejects a student if even one such counterexample exists.

---

Q: [Ch02 / For-Every Questions] The required-course list is empty. Which students satisfy "passed every required course"?
A: All candidate students.
Extra: With no requirement there can be no missing requirement, so the statement is vacuously true.

---

Q: [Ch02 / CTE Fan-Out] An order has 3 items and 2 payments. Why is `SUM(payment)` wrong after joining both child tables directly to the order?
A: The join makes 3 × 2 = 6 rows, so each payment is counted three times.
Extra: Aggregate each child list to one row per order in its own CTE before joining.

---

Q: [Ch02 / CTE Debugging] A chain of CTEs produces a surprising total without an error. How do you locate the faulty step?
A: Make each CTE in turn the main query's `FROM` and check its rows against its intended grain.
Extra: Fan-out and dropped rows are logic errors, so SQL will not report them.

---

Q: [Ch02 / CTE Evaluation] Why does putting a query in a PostgreSQL CTE not guarantee that it is computed once and stored?
A: PostgreSQL 12 and later may inline it into the outer query.
Extra: By default this applies to a side-effect-free, nonrecursive CTE referenced once; `MATERIALIZED` requests separate evaluation.

---

Q: [Ch02 / Window vs GROUP BY] You must show every employee beside their department's average salary. Which construct fits, and why not `GROUP BY` alone?
A: `AVG(salary) OVER (PARTITION BY dept_id)`, because it keeps every employee row.
Extra: `GROUP BY dept_id` changes the grain to one row per department.

---

Q: [Ch02 / RANK vs DENSE_RANK] For scores 90, 90, 80 in descending order, what place does the 80 get under each function?
A: `RANK` gives 3; `DENSE_RANK` gives 2.
Extra: `RANK` counts the rows ahead, while `DENSE_RANK` counts the distinct values ahead.

---

Q: [Ch02 / Top N per Group] You need at most 3 products per category, even when sales tie. What should number the rows?
A: `ROW_NUMBER()`, partitioned by category and ordered by sales descending plus a unique tie-breaker.
Extra: Without the tie-breaker, which tied product makes the cut is not determined.

---

Q: [Ch02 / Ranking Tie-Breakers] What goes wrong if you order `RANK()` by `score DESC, student_id`, where `student_id` is unique?
A: Equal scores no longer share a place.
Extra: Ties are decided by the whole window `ORDER BY`, not by its first column.

---

Q: [Ch02 / Filtering Window Results] Why can't `WHERE` at the same query level filter on a `ROW_NUMBER()` result?
A: `WHERE` is applied before window functions are computed.
Extra: Compute the number in a CTE or derived table, then filter one level out.

---

Q: [Ch02 / NULL in Rankings] In PostgreSQL, why might ungraded students rank first under `ORDER BY score DESC`?
A: `NULL` scores sort first by default in descending order.
Extra: Use `DESC NULLS LAST`, or filter them out if they should not be ranked at all.

---

Q: [Ch02 / Default Window Frame] Rows are (Mon, 10), (Tue, 20), (Tue, 30). What does `SUM(amt) OVER (ORDER BY day)` show on the two Tuesday rows?
A: 60 on both.
Extra: The default `RANGE` frame runs through all peers of the current row.

---

Q: [Ch02 / ROWS vs Calendar Time] Why can `ROWS 2 PRECEDING` fail to give a three-day average?
A: It takes up to three rows, whatever dates they carry.
Extra: Missing days stretch the time span, and multiple rows per day shrink it.

---

Q: [Ch02 / LAG Partitions] Each row is one store's monthly sales. What goes wrong with `LAG(sales) OVER (ORDER BY month)`?
A: The previous row may belong to another store.
Extra: Add `PARTITION BY store_id`, so each store's first month gets `NULL` instead of borrowing a value.

---

Q: [Ch02 / LAST_VALUE and Frames] Why can `LAST_VALUE(price) OVER (ORDER BY day)` fail to return the partition's final price?
A: The default frame ends at the current row's last peer, not at the end of the partition.
Extra: Extend the frame to `UNBOUNDED FOLLOWING` and order uniquely if the final row must be determined.

---

Q: [Ch02 / Recursive Evaluation] In `WITH RECURSIVE`, which rows does the recursive member read during one iteration?
A: Only the rows produced by the previous iteration.
Extra: This working table differs from the accumulated result, and the walk stops when it becomes empty.

---

Q: [Ch02 / Hierarchy Direction] Table `emp(id, manager_id)` and recursive rows `r` are used to find all reports below a manager. What is the join condition?
A: `emp.manager_id = r.id`
Extra: Move from each found person to people who name them as manager; finding ancestors reverses the step.

---

Q: [Ch02 / UNION and Cycles] Why can `UNION` fail to stop a cyclic walk that carries a `depth` column?
A: Each lap has a new depth, so revisiting a node does not produce a duplicate row.
Extra: Guard on visited nodes with a path check or the `CYCLE` clause.

---

Q: [Ch02 / Recursive Grain] With `UNION ALL`, why might one node appear twice even though the graph has no cycle?
A: Two different paths reach it.
Extra: If the question asks for nodes rather than paths, deduplicate or aggregate by node.

---

Q: [Ch02 / Safe Writes] With autocommit on, why should you issue `BEGIN` before a risky `UPDATE`?
A: It lets you verify the change and still `ROLLBACK` before it becomes permanent.
Extra: Without `BEGIN`, a successful statement commits by itself.

---

Q: [Ch02 / UPDATE FROM] Two source rows match one target row in PostgreSQL `UPDATE ... FROM`. Why is the result unsafe?
A: The target is updated only once, and which source row is used is not predictably determined.
Extra: Reduce the source to one row per target first; the matches are not applied cumulatively.

---

Q: [Ch02 / Upsert] `stock` has a unique `sku`. On conflict, how do you add the incoming `qty` to the stored `qty`?
A: `ON CONFLICT (sku) DO UPDATE SET qty = stock.qty + EXCLUDED.qty`
Extra: `stock` refers to the existing row, and `EXCLUDED` to the row proposed for insertion.

---

Q: [Ch02 / ROLLBACK and Sequences] An insert consumes generated ID 41 and is rolled back. Why should you not expect the next insert to reuse 41?
A: `ROLLBACK` removes the row but does not return the sequence number.
Extra: Generated IDs can have gaps, so they must not be treated as a gapless count.
