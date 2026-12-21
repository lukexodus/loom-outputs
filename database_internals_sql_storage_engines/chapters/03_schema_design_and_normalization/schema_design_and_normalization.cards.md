---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Entities and Cardinality] A library records loans against "Book", but owns three physical copies of one title. What modelling error does this expose?
A: "Book" hides two entities: the title and the physical copy. Loans attach to the copy.
Extra: If two instances must be told apart and carry different facts, they need their own identity.

---

Q: [Ch03 / Entities and Cardinality] Every current customer has exactly one address. Why does this not establish a maximum of one?
A: Current rows show only what has happened, not what the business permits.
Extra: One counterexample can disprove a limit, but only a business rule can establish it.

---

Q: [Ch03 / Cardinality vs Participation] In a customer-to-order relationship, what question does participation answer that cardinality, in the sense of the maximums, does not?
A: Whether an instance must take part at all: a minimum of zero (optional) or one (mandatory).
Extra: Here "cardinality" means the maximums (1:1, 1:N, M:N), and participation means the minimums.

---

Q: [Ch03 / Joins from the Model] A report must list every customer, including those with no orders. Why is an inner join from customers to orders wrong?
A: Participation is optional, so customers with zero orders have no match and disappear.
Extra: Start from customers and use a left join to keep the unmatched rows.

---

Q: [Ch03 / Join Fan-out] An order has 3 items and 2 payments. You join all three tables and sum the payment amounts. What goes wrong?
A: The join yields 6 rows and repeats each payment 3 times, so the sum is tripled.
Extra: Aggregate each "many" side separately before joining them.

---

Q: [Ch03 / Diagram to Tables] In a 1:N relationship, why does the foreign key go on the "many" side?
A: Each row there has at most one partner, so one column can hold the reference.
Extra: A row on the "one" side may have many partners and would need a list or repeated rows.

---

Q: [Ch03 / Diagram to Tables] A member can borrow the same copy on several occasions. Why is `PRIMARY KEY (member_id, copy_id)` wrong for `loan`?
A: It permits each pair only once. The loan is a repeatable event and needs its own key.
Extra: Decide what one row means before choosing its key.

---

Q: [Ch03 / 1:1 Relationships] Every parking permit belongs to an employee, but not every employee has a permit. Which table gets the foreign key?
A: `permit`, because every permit has a partner.
Extra: Declare it `NOT NULL UNIQUE`; without `UNIQUE`, the schema allows 1:N.

---

Q: [Ch03 / Surrogate Keys] Two rows have different generated ids but describe the same real person. Why did the primary key allow this?
A: A surrogate id distinguishes rows, not real-world things.
Extra: Preventing duplicates needs a `UNIQUE` rule on a reliable real-world identifier, where one exists.

---

Q: [Ch03 / CHECK and NULL] Why does `CHECK (age > 0)` accept a NULL age?
A: The comparison is UNKNOWN, and `CHECK` rejects only FALSE.
Extra: `WHERE` differs: it keeps only TRUE. Add `NOT NULL` if a value is required.

---

Q: [Ch03 / PRIMARY KEY vs UNIQUE] Both reject duplicate key values. What extra guarantee does `PRIMARY KEY` give?
A: Its columns cannot be NULL.
Extra: In PostgreSQL, a `UNIQUE` column accepts multiple NULLs by default.

---

Q: [Ch03 / Referential Actions] A foreign key column is `NOT NULL` and declared `ON DELETE SET NULL`. What happens when a referenced parent is deleted?
A: The delete fails, because setting the child to NULL violates `NOT NULL`.
Extra: The rejected statement changes nothing, so both parent and child remain.

---

Q: [Ch03 / Cascades] A delete on `customer` reports `DELETE 1` and has `ON DELETE CASCADE` children. Why is this not proof that only one row vanished?
A: The count excludes rows removed by the cascade.
Extra: Before deleting, inspect the referential actions and count the dependent rows.

---

Q: [Ch03 / Foreign Key Indexes] In PostgreSQL, you declare `order_line.order_id REFERENCES orders`. Is `order_id` now indexed because of that declaration?
A: No. A foreign key declaration does not create an index on the referencing column.
Extra: A primary key, unique constraint or explicit index starting with `order_id` can serve it.

---

Q: [Ch03 / Limits of Constraints] Why can't a foreign key from `order_line` to `orders` enforce "every order has at least one line"?
A: It requires each line to have an order, not each order to have a line.
Extra: A row-level `CHECK` cannot count related rows, so this needs a mechanism beyond the unit's constraints.

---

Q: [Ch03 / Redundancy Test] Two cells hold the same value. What question decides whether this is redundancy?
A: "If these two cells differed, would one of them have to be wrong?"
Extra: Equal values may record different facts, such as two products that happen to cost the same.

---

Q: [Ch03 / Anomalies] Product details exist only in order-line rows, so a new product cannot be recorded before its first sale. Which anomaly is this?
A: An insertion anomaly.
Extra: The product fact has no home independent of an order.

---

Q: [Ch03 / Anomalies] Product details exist only in order-line rows, and you remove the only order for one product. Which anomaly occurs?
A: A deletion anomaly: the product's details are erased too.
Extra: A separate `product` table lets the product outlive its orders.

---

Q: [Ch03 / Historical Values] An order line stores `agreed_price` while `product` stores `current_price`. Why is this not redundancy?
A: They are different facts: the price agreed for that sale and the price now.
Extra: They may differ without either being wrong.

---

Q: [Ch03 / Attribute Closure] In `R(A, B, C, D)` with `A → B` and `B → C`, why is `A` not a superkey?
A: `A+ = {A, B, C}`, which omits `D`.
Extra: `{A, D}` is a candidate key because its closure is complete and neither column can be removed.

---

Q: [Ch03 / Superkey vs Candidate Key] A column set's closure contains every column. What further test makes it a candidate key?
A: Minimality: no column can be removed while it stays a superkey.
Extra: A table can have several candidate keys, possibly overlapping.

---

Q: [Ch03 / 2NF] `order_line(order_id, product_id, qty, product_name)` has key `(order_id, product_id)`. Which dependency violates 2NF?
A: `product_id → product_name`, because a non-key column depends on only part of the key.
Extra: This assumes the name is the product's current name, not a historical snapshot.

---

Q: [Ch03 / 3NF] `employee(emp_id, dept_id, dept_name)` is keyed by `emp_id`, and `dept_id → dept_name`. Why does it violate 3NF?
A: `dept_id` is not a superkey and `dept_name` is not part of any candidate key.
Extra: Move the department fact to `department` and keep `dept_id` in `employee` as the link.

---

Q: [Ch03 / Normal Forms and Ids] Why does adding an `id` primary key to a table with a partial dependency not fix its design?
A: The offending dependency still holds, so the same fact is still repeated.
Extra: The old composite key remains a candidate key and still needs `UNIQUE`.

---

Q: [Ch03 / 3NF vs BCNF] `{student, course} → instructor` and `instructor → course`. Why can this table satisfy 3NF yet fail BCNF?
A: `instructor` is not a superkey, but `course` is prime, which 3NF permits.
Extra: BCNF has no exception for prime attributes.

---

Q: [Ch03 / Lossless Split] You split `(student, course, instructor)` into `(student, course)` and `(course, instructor)`, where a course may have many instructors. Why is this lossy?
A: The shared column, `course`, is a superkey of neither piece.
Extra: Joining can pair a student with an instructor who never taught that student.

---

Q: [Ch03 / Dependency Preservation] Splitting into `(instructor, course)` and `(student, instructor)` is lossless. What can still be lost?
A: Enforcement of `{student, course} → instructor` through checks within either table.
Extra: Lossless joining and dependency preservation require separate tests.

---

Q: [Ch03 / Denormalization] A post stores `comment_count`. A hand-typed SQL fix deletes comments but skips the counter update. Why is the schema now untrustworthy?
A: The source rows and the stored derived value disagree.
Extra: Every write path must maintain the copy, and a comparison query should detect drift.

---

Q: [Ch03 / Counter Boundary] Why is a stored maximum harder to maintain than a stored count when rows are deleted?
A: Deleting the current maximum cannot be undone by arithmetic; the next largest value must be found.
Extra: Counts and sums can be adjusted by addition and subtraction.

---

Q: [Ch03 / Materialized Views] In PostgreSQL, base rows change after a materialized view is built. What does a query on the view return before `REFRESH`?
A: The old stored result.
Extra: It suits reads that can tolerate staleness.

---

Q: [Ch03 / BCNF Boundary] `orders.total` duplicates the sum of `order_line` amounts. Why can both tables pass BCNF despite this redundancy?
A: BCNF examines dependencies within a table, not derivations across tables.
Extra: Passing every normal-form check does not remove the need for derived-data upkeep.

---

Q: [Ch03 / Denormalization Decision] A proposed cached value would speed a rare report but add work to a very frequent write. What should you conclude by default?
A: Don't denormalize unless the report's need clearly justifies the added write cost and risk.
Extra: Weigh read frequency, write burden, upkeep, staleness tolerance and drift detection.
