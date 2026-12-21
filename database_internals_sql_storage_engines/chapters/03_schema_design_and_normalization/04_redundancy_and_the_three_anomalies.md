## Redundancy and the Three Anomalies

### Advance Organizer

You can now turn a diagram of entities and relationships into tables. This unit answers the next question: **how can you tell that a table design is bad?**

The test is practical. You try to damage the data using ordinary `INSERT`, `UPDATE` and `DELETE` statements. If a normal-looking statement can make a table disagree with itself, or erase something you meant to keep, the design has a problem.

Two refreshers:

- **Changing Data Safely:** `INSERT`, `UPDATE` and `DELETE` change rows, and `BEGIN ... ROLLBACK` lets you try a change and then undo it.
- **From Diagram to Tables:** each entity usually becomes a table, and relationships become foreign keys or junction tables.

A **wide table** is an informal name for one table that holds columns about several different things at once. An **anomaly** is an unwanted side effect of an ordinary data change.

> [!question] Entry Prediction  
> A shop keeps one row for each product on each order. The primary key is `(order_id, product_id)`.
>
| order_id | product_id | product_name | current_price | price_charged | qty |
| --- | --- | --- | --- | --- | --- |
| 101 | 1 | Desk Lamp | 30 | 25 | 1 |
| 102 | 1 | Desk Lamp | 30 | 30 | 2 |
| 103 | 1 | Desk Lamp | 30 | 30 | 1 |
| 103 | 2 | Notebook | 4 | 4 | 5 |
>
> The lamp's price rises to 35. Someone runs:
>
> 
>
```sql
UPDATE order_line_wide SET current_price = 35
WHERE order_id = 103 AND product_id = 1;
```
>
> What happens? (A) PostgreSQL raises an error. (B) All three lamp rows change. (C) One row changes, and there is no error.

> [!check]- Answer & Why  
> **C.** `UPDATE` changes exactly the rows that match `WHERE`, and only one row matches. No declared rule says that lamp rows must agree, so PostgreSQL accepts it. The table now says the lamp costs both 30 and 35 today.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scenario

The shop has three rules. These come from how the business works, not from looking at the rows.

1. Each product has **one** name.
2. Each product has **one** current price at any moment.
3. `price_charged` is what was agreed at the time of that sale. Different sales may have different prices.

Run this in your disposable, resettable database using `psql`:

```sql
DROP TABLE IF EXISTS order_line_wide;

CREATE TABLE order_line_wide (
  order_id      integer NOT NULL,
  product_id    integer NOT NULL,
  product_name  text    NOT NULL,
  current_price integer NOT NULL CHECK (current_price > 0),
  price_charged integer NOT NULL CHECK (price_charged > 0),
  qty           integer NOT NULL CHECK (qty > 0),
  PRIMARY KEY (order_id, product_id)
);

INSERT INTO order_line_wide VALUES
  (101, 1, 'Desk Lamp', 30, 25, 1),
  (102, 1, 'Desk Lamp', 30, 30, 2),
  (103, 1, 'Desk Lamp', 30, 30, 1),
  (103, 2, 'Notebook',   4,  4, 5);
```

Now we attack it three ways.

#### Worked attack 1: make the table contradict itself

```sql
BEGIN;
UPDATE order_line_wide SET current_price = 35
WHERE order_id = 103 AND product_id = 1;

SELECT product_id, count(DISTINCT current_price) AS prices
FROM order_line_wide
GROUP BY product_id
HAVING count(DISTINCT current_price) > 1;
ROLLBACK;
```

```
 product_id | prices
------------+--------
          1 |      2
```

**Why each step matters:**

- The `UPDATE` touches one of the three rows that record the lamp's current price.
- The query groups by product and looks for disagreement. It finds two prices where rule 2 allows one.
- The table alone cannot tell you which price is right. Majority vote would pick 30, which is the *old* price.

This is an **update anomaly**: a fact is stored in several rows, and changing only some of them leaves the rows contradicting each other.

An `INSERT` can cause the same harm. A new lamp order that types `current_price` as 32 also creates disagreement. Judge the problem by the harm (copies disagree), not only by the SQL verb.

#### Worked attack 2: a fact with nowhere to go

The shop starts selling a Stapler at 8. Nobody has ordered it yet.

```sql
INSERT INTO order_line_wide (product_id, product_name, current_price)
VALUES (3, 'Stapler', 8);
```

```
ERROR:  null value in column "order_id" of relation "order_line_wide" violates not-null constraint
```

**Why:** every row in this table describes an order line. There is no order, so there is no valid row. You cannot simply allow `NULL` here, because `order_id` is part of the primary key.

You could invent a fake order:

```sql
BEGIN;
INSERT INTO order_line_wide VALUES (0, 3, 'Stapler', 8, 8, 1);
SELECT sum(price_charged * qty) AS revenue FROM order_line_wide;
ROLLBACK;
```

Real revenue is $25 + 60 + 30 + 20 = 135$. The query now returns **143**, because it counts a sale that never happened.

This is an **insertion anomaly**: you cannot record one fact without also supplying, or inventing, an unrelated fact.

#### Worked attack 3: lose a fact by accident

Order 103 is cancelled, and the shop removes its lines.

```sql
BEGIN;
DELETE FROM order_line_wide WHERE order_id = 103;   -- removes 2 rows
SELECT * FROM order_line_wide WHERE product_id = 2; -- returns 0 rows
ROLLBACK;
```

**Why:** the only record that product 2 is a Notebook costing 4 was inside an order line. You meant to remove a sale, and you also removed a product. The lamp survives only because other orders happen to mention it.

This is a **deletion anomaly**: removing one fact also removes the last copy of a different fact.

#### The representational view

Look at the three lamp rows. Follow where each cell's meaning points.

```mermaid
flowchart LR
  R1["row: order 101, lamp"]
  R2["row: order 102, lamp"]
  R3["row: order 103, lamp"]
  F["ONE fact: lamp costs 30 today"]
  A["fact: order 101 agreed 25"]
  B["fact: order 102 agreed 30"]
  C["fact: order 103 agreed 30"]
  R1 -->|current_price| F
  R2 -->|current_price| F
  R3 -->|current_price| F
  R1 -->|price_charged| A
  R2 -->|price_charged| B
  R3 -->|price_charged| C
```

Three `current_price` cells point to **one** fact. Three `price_charged` cells point to **three** facts, even though two of them contain the number 30.

#### The abstract rule

A **redundant fact** is the same fact stored in more than one place, so that the rules require those places to agree.

To test a column, ask:

1. **What is this value a fact about?** A product, or this particular order line?
2. **If two of these cells differed, would one have to be wrong?** If yes, they are copies of one fact. If both could be true, they are separate facts.

The design goal is that **each fact has one place, and each kind of thing can be recorded without needing another kind to exist first.**

#### Worked repair

Product facts move to a `product` table. Facts about one sale stay in `order_line`. A full design would also have an `orders` table, which is left out here to keep the focus on products.

```sql
DROP TABLE IF EXISTS order_line;
DROP TABLE IF EXISTS product;

CREATE TABLE product (
  product_id    integer PRIMARY KEY,
  product_name  text    NOT NULL,
  current_price integer NOT NULL CHECK (current_price > 0)
);

CREATE TABLE order_line (
  order_id      integer NOT NULL,
  product_id    integer NOT NULL REFERENCES product ON DELETE RESTRICT,
  price_charged integer NOT NULL CHECK (price_charged > 0),
  qty           integer NOT NULL CHECK (qty > 0),
  PRIMARY KEY (order_id, product_id)
);

-- INSERT ... SELECT fills a table from a query result
INSERT INTO product
  SELECT DISTINCT product_id, product_name, current_price FROM order_line_wide;
INSERT INTO order_line
  SELECT order_id, product_id, price_charged, qty FROM order_line_wide;
```

`DISTINCT` collapses the three identical lamp descriptions into one row. If the copies had already disagreed, it would produce two lamp rows and the primary key would reject them.

Joining the two tables on `product_id` gives back the four original rows. Now repeat the attacks:

| Attack | Statement on the new design | Result |
| --- | --- | --- |
| Change the lamp price | `UPDATE product SET current_price = 35 WHERE product_id = 1;` | One cell changes. Past sales keep 25, 30, 30. |
| Add the Stapler | `INSERT INTO product VALUES (3, 'Stapler', 8);` | Succeeds with no fake order. |
| Cancel order 103 | `DELETE FROM order_line WHERE order_id = 103;` | The Notebook remains in `product`. |

### First-Principles Mechanism & Misconceptions

#### Why the anomalies happen

The cause is a **mismatch between what a row stands for and what its columns describe**.

A row of `order_line_wide` stands for one order line. `price_charged` and `qty` describe that line. `product_name` and `current_price` describe the product, which can appear on many lines or none. Each case causes one harm:

| Number of lines for a product | What goes wrong |
| --- | --- |
| Many | Many copies, which can disagree (update anomaly) |
| Zero | No row to hold the product (insertion anomaly) |
| Going from one to zero | The last copy disappears (deletion anomaly) |

The database enforces only the rules you declare. A `CHECK` constraint examines the row being written, and the primary key only stops two rows from sharing a key. Neither one of the constraints you declared says "all lamp rows must show the same price".

#### Misconception 1: "Redundancy only wastes disk space"

> [!question] Predict  
> Suppose disk space were free and unlimited. Would `order_line_wide` then be a good design?

> [!check]- Answer & Why  
> **No.** All three anomalies remain.
>
> **Refute:** attack 1 produced two current prices for one lamp, with no error. Free storage would not tell you which is correct. Attacks 2 and 3 have nothing to do with space at all.
>
> **Repair:** the main danger of redundancy is that copies can disagree. Extra space is a cost too, but it is not the reason your data becomes wrong.

#### Misconception 2: "Any repeated value in a column is a design flaw"

> [!question] Predict  
> In the repaired `order_line`, the value 30 appears twice in `price_charged`, and `product_id` 1 appears three times. Should you remove these repeats? For example, could you drop `price_charged` and look up `product.current_price` instead?

> [!check]- Answer & Why  
> **No to both.**
>
> **Refute:** drop `price_charged`, raise the lamp to 35, and revenue computed from `current_price` becomes $35 + 70 + 35 + 20 = 160$. The shop actually agreed to 135. You would have rewritten history.
>
> The repeated `product_id` is a foreign key. Each occurrence says something different: *this particular line* is for the lamp.
>
> **Repair:** equal values are redundant only when they restate the same fact. An old invoice's price is history, not a copy of today's price.

#### Boundary conditions

- **The rules decide, not the sample rows.** Two columns that happen to match today may describe separate facts. If the shop's rules allowed a different current price in each region, "lamp price" would really be a fact about a product *in a region*.
- **Anomalies are hazards of changing stored data.** A join result repeats "Desk Lamp" on three rows, but it is only query output. Editing nothing, it cannot drift out of agreement.
- **One place does not mean correct.** After the repair you can still type 350 instead of 35. The lamp's price will be consistently wrong, but it will not contradict itself.
- **A careful `WHERE` is not a design guarantee.** `WHERE product_id = 1` would update all three wide rows correctly. It relies on every present and future writer getting it right.

### Contrasting Cases

| Case | What repeats | If two copies differ | Verdict |
| --- | --- | --- | --- |
| `current_price` on each lamp line | One product's price today | One must be wrong | **Redundant** |
| `price_charged` = 30 on two lines | A number | Both can be true | Not redundant |
| Customer's *current* email on every order | One customer's contact detail | One must be wrong | **Redundant** |
| Address each parcel was *actually sent to* | Possibly the same text | Both can be true | Not redundant: history |
| Two products that both cost 4 | A coincidence | Both can be true | Not redundant |
| Non-example: product names in a join result | Output text, not stored data | Not applicable | No stored redundancy |

Notice the pairs. The same kind of value, such as a price or an address, can be a copy or a historical fact. A clear column name such as `price_charged` or `shipped_to_address` records which one you mean.

#### Faded example: a library

Rule: each member has one current phone number.

```sql
CREATE TABLE loan_wide (
  loan_id      integer PRIMARY KEY,
  member_id    integer NOT NULL,
  member_phone text    NOT NULL,
  loan_date    date    NOT NULL
);

INSERT INTO loan_wide VALUES
  (1, 7, '555-0101', '2026-03-02'),
  (2, 7, '555-0101', '2026-05-10'),
  (3, 9, '555-0199', '2026-05-10');
```

**Step 1 (done for you).** `member_phone` describes the member, not the loan. Member 7 has two loans, so the phone number is stored twice. It is redundant.

**Step 2 (done for you).** Update anomaly:

```sql
UPDATE loan_wide SET member_phone = '555-0123' WHERE loan_id = 2;
```

Member 7 now has two "current" numbers.

> [!question] Step 3 (your turn)  
> The date `2026-05-10` appears twice. Is it a redundant fact?

> [!check]- Answer & Why  
> **No.** One cell says when loan 2 happened, and the other says when loan 3 happened. Changing one does not make the other wrong.

> [!question] Step 4 (your turn)  
> Write one statement that causes a deletion anomaly. Name the fact lost by accident.

> [!check]- Answer & Why
>
> 
>
```sql
DELETE FROM loan_wide WHERE loan_id = 3;
```
>
> Removing the loan also removes the only record of member 9's phone number. Deleting loan 1 would not do this, because loan 2 still carries member 7's number.

> [!question] Step 5 (your turn)  
> A new member, 12, joins with phone `555-0177` but has borrowed nothing. Write the natural `INSERT` and predict the result.

> [!check]- Answer & Why
>
> 
>
```sql
INSERT INTO loan_wide (member_id, member_phone) VALUES (12, '555-0177');
```
>
> It fails with a not-null violation on `loan_id`. The table can only hold a member as part of a loan. This is an insertion anomaly.

### Exit Check (Unassisted Production)

Answer each one before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a single table holding both order-line facts and product facts allows all three anomalies.

> [!check]- Answer & Why  
> Each row stands for one order line, but some columns describe a product.
>
> - A product on many lines has many copies of its facts, so a partial change makes them disagree.
> - A product on no lines has no row to live in, so recording it fails or requires a fake order.
> - Deleting a product's last line removes the last copy of its facts.
>
> An answer that only says "data is duplicated" is incomplete. It does not explain the insertion or deletion harm.

> [!question] 2. Discrimination  
> A table `payslip_wide` has one row per employee per month: `(employee_id, month, employee_email, hourly_rate_paid, hours)`. The email is the employee's current work email. `hourly_rate_paid` has been 20 for six months running. Which column stores a redundant fact, and why?

> [!check]- Answer & Why  
> **`employee_email`.** It is one fact about the employee, copied onto every payslip. Two different "current" emails would mean at least one is wrong.
>
> **`hourly_rate_paid` is not redundant.** Each cell records the rate used for that month's pay. Six equal values are six historical facts, and a later raise must not change them.

> [!question] 3. Novel transfer  
> Rule: each doctor has one current room.
>
> 
>
```sql
CREATE TABLE appointment_wide (
  appointment_id integer PRIMARY KEY,
  doctor_id      integer NOT NULL,
  doctor_room    text    NOT NULL,
  patient_name   text    NOT NULL,
  starts_on      date    NOT NULL
);
INSERT INTO appointment_wide VALUES
  (1, 5, 'B12', 'Ana', '2027-01-04'),
  (2, 5, 'B12', 'Ben', '2027-01-05'),
  (3, 8, 'C03', 'Cal', '2027-01-05');
```
>
> (a) Write a statement that makes the table contradict itself. (b) Write a query that detects the contradiction. (c) Write a statement that loses a fact. (d) Name a fact that cannot be recorded. (e) Sketch a better design.

> [!check]- Answer & Why  
> **(a)** Move only one of doctor 5's appointments:
>
> 
>
```sql
UPDATE appointment_wide SET doctor_room = 'D01' WHERE appointment_id = 1;
```
>
> **(b)** Look for a doctor with more than one room:
>
> 
>
```sql
SELECT doctor_id FROM appointment_wide
GROUP BY doctor_id
HAVING count(DISTINCT doctor_room) > 1;
```
>
> **(c)** `DELETE FROM appointment_wide WHERE appointment_id = 3;` loses the fact that doctor 8 uses room C03.
>
> **(d)** A newly hired doctor's room, before that doctor has any appointment.
>
> **(e)** `doctor(doctor_id PRIMARY KEY, doctor_room NOT NULL)` and `appointment(appointment_id PRIMARY KEY, doctor_id NOT NULL REFERENCES doctor, patient_name NOT NULL, starts_on NOT NULL)`.
>
> The room now has one cell per doctor, a doctor can exist with no appointments, and cancelling appointments leaves the doctor in place. If the clinic also needed to remember which room each past appointment *was held in*, that would be a separate historical column on `appointment`.

> [!question] 4. Spiral link: changing data safely  
> Back in `order_line_wide`, a colleague says, "If we wrap every price change in `BEGIN ... COMMIT`, the wide table is safe." You then run an update inside `BEGIN`, add `RETURNING *`, and see 1 row where you expected 3. Evaluate the claim, and say what you should do.

> [!check]- Answer & Why  
> **The claim is false.** A transaction groups changes so they are kept or undone together. It does not know that all lamp rows must agree. If you `COMMIT` the one-row update, the contradiction is saved.
>
> **What to do:** run `ROLLBACK`, correct the condition to `WHERE product_id = 1`, run it again inside `BEGIN`, check that `RETURNING` shows all three rows, then `COMMIT`.
>
> This catches *this* mistake only because you knew to expect three rows. The repaired design removes the need to keep copies in step.

### Retention Anchors

**Primitives**

- **Redundant fact:** one fact stored in several places that must agree.
- **Update anomaly:** a partial change makes copies disagree.
- **Insertion anomaly:** a fact cannot be recorded without an unrelated one.
- **Deletion anomaly:** removing one fact erases another.

**Causal edges**

- Product columns in an order-line row → one copy per order line.
- Many copies → possible contradiction.
- No order line → no home for the product.
- Last order line deleted → product forgotten.
- Separate table per kind of thing, linked by a foreign key → these three harms are removed for those facts.

**Refuted**

- ~~Redundancy only wastes disk space.~~ It lets data contradict itself.
- ~~Every repeated value is a flaw.~~ Ask whether it restates the **same fact**.

**One question to carry forward:** *"If these two cells differed, would one of them have to be wrong?"* The next unit gives rules like "one product has one current price" a precise notation.
