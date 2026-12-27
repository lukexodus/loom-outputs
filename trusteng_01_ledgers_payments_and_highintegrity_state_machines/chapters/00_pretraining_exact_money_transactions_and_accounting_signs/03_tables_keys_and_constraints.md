## Tables, Keys and Constraints

### Advance Organizer

A payment company often reports events through a **webhook**, a message its computer sends to your program over the network. Suppose the same "payment received" message arrives twice, and your program adds a line to its payment list each time.

| payment_id | order_id | provider_ref | amount_minor | currency |
| --- | --- | --- | --- | --- |
| 1 | 100 | pay_A7 | 1250 | USD |
| 2 | 100 | pay_A7 | 1250 | USD |

Anything that adds up these lines now gets $25.00 for a $12.50 payment. The place where the lines are kept can be told to refuse the second one.

| Earlier units answered | This unit answers |
| --- | --- |
| How is one amount written exactly? (integer minor units plus a currency code) | Where is it stored? |
| Which number types avoid representation error? | Which new entries will the storage refuse? |

A **database** is a program that stores data and enforces rules about it. **SQL** is the language used to give it instructions. This unit uses PostgreSQL, one widely used database.

**Refresher:** you can save text in a file and run a terminal command that reads that file.

### Entry Prediction

> [!question] Predict before reading on  
> Your program checks that every order total is greater than zero before saving it. A teammate later writes a separate script that loads old orders into the same database, and forgets the check. One old order has a total of `-500`.
>
> 1. If the database holds no rule of its own, what happens?
> 2. Where must the rule live so that it applies to both programs?

> [!check]- Answer & Why
>
> 1. The `-500` order is stored. Your program's check runs only when your program runs.
> 2. In the database. Both programs have to go through it, so a rule there covers both.

### Chunked Structure & Dual Coding

#### Chunk 1: Table, row, primary key

A **table** is a named collection of records that all have the same **columns** (fields). A **row** is one record. Here is a table named `customers`:

| customer_id | email |
| --- | --- |
| 1 | [ana@example.com](mailto:ana@example.com) |
| 2 | [ben@example.com](mailto:ben@example.com) |

A **primary key** is the column chosen as each row's identity. No two rows may share a value, and it may never be empty. Here it is `customer_id`. A table has at most one primary key.

#### Chunk 2: Foreign key reference

A **foreign key** is a column whose value must match a key that exists in a referenced table. Each order names its customer this way.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "places"
    CUSTOMERS {
        bigint customer_id PK
        text email UK
    }
    ORDERS {
        bigint order_id PK
        bigint customer_id FK
        bigint total_minor
        text currency
    }
```

Read the line as: one customer has zero or more orders, and each order belongs to exactly one customer. `PK` means primary key, `FK` foreign key, and `UK` unique key.

A foreign key works in both directions. It refuses an order for a missing customer, and by default it also refuses removing a customer who still has orders.

#### Chunk 3: Uniqueness and check constraints

A **constraint** is a rule attached to a table that the database enforces. Primary and foreign keys are constraints too.

| Constraint | Question asked of a new row | What it compares against |
| --- | --- | --- |
| `PRIMARY KEY` | Is an identity present and unused? | Other rows in this table |
| `REFERENCES` (foreign key) | Does the named row exist? | Rows in the referenced table |
| `UNIQUE` | Is this value unused? | Other rows in this table |
| `CHECK` | Is this value allowed? | Only the new row itself |

One helper rule completes the set. **NULL** is the database's marker for "no value here", and `NOT NULL` refuses it. This matters because a `CHECK` lets an empty value through, and `UNIQUE` by default allows many empty values.

#### Worked Example: customers and orders

**Step 1. State the rules in words, then choose a tool for each.**

| Rule in words | Written as | Why this rule |
| --- | --- | --- |
| Each customer and order has one identity | `PRIMARY KEY` | Other data needs an unambiguous way to point at it |
| No two customers share an email | `UNIQUE` | A repeated email would make two accounts look like one person |
| Every order belongs to a real customer | `REFERENCES` | An order with no owner cannot be billed |
| A total is more than zero | `CHECK` | This design has no free or negative orders |
| A total always has a supported currency | `NOT NULL` and `CHECK` | `1250` alone does not say what it is 1250 of |

**Step 2. Write the definitions.** Save this as `schema.sql` (a **schema** is the set of table definitions). Each line inside the parentheses gives a column name, its type, then its rules. `BIGINT` holds large whole numbers and `TEXT` holds text.

```sql
CREATE TABLE customers (
    customer_id BIGINT PRIMARY KEY,
    email       TEXT   NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id    BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers (customer_id),
    total_minor BIGINT NOT NULL CHECK (total_minor > 0),
    currency    TEXT   NOT NULL CHECK (currency IN ('USD', 'EUR', 'JPY'))
);
```

`customers` comes first because `orders` refers to it. `IN (...)` means "is one of these".

**Step 3. Load the file.** This assumes PostgreSQL is installed and running. `psql` is its terminal program.

```bash
createdb shop
psql -d shop -f schema.sql
```

**Output:**

```text
CREATE TABLE
CREATE TABLE
```

**Step 4. Predict which new rows are refused.** An **insert** means adding a new row. Assume both customers above are stored, plus these orders:

| order_id | customer_id | total_minor | currency |
| --- | --- | --- | --- |
| 100 | 1 | 1250 | USD |
| 101 | 2 | 500 | JPY |

Test each candidate on its own against this starting data.

| Candidate order | Result | Rule that decides | Why |
| --- | --- | --- | --- |
| `102, 1, 1250, USD` | Accepted | none broken | A customer may place two identical orders |
| `103, 7, 900, EUR` | Refused | `orders_customer_id_fkey` | Customer 7 does not exist |
| `100, 2, 900, USD` | Refused | `orders_pkey` | Order 100 already exists |
| `104, 2, -500, JPY` | Refused | `orders_total_minor_check` | `-500` is not above zero |
| `105, 1, 900, NULL` | Refused | `NOT NULL` on `currency` | An amount needs its currency |

The names in the third column are PostgreSQL's default constraint names. They appear in error messages and tell you which rule fired. A refused row is not stored.

#### Faded Example: payments

> [!question] Fill the three blanks  
> Return to the repeated webhook. Each payment must belong to a real order, each payment company reference may appear once, and each amount must be above zero. This design assumes a single payment company.
>
> 
>
```sql
CREATE TABLE payments (
    payment_id   BIGINT PRIMARY KEY,
    order_id     BIGINT NOT NULL ______,   -- blank 1
    provider_ref TEXT   NOT NULL ______,   -- blank 2
    amount_minor BIGINT NOT NULL ______,   -- blank 3
    currency     TEXT   NOT NULL CHECK (currency IN ('USD', 'EUR', 'JPY'))
);
```

> [!check]- Answer & Why
>
> 1. `REFERENCES orders (order_id)`: money cannot be recorded against an order that does not exist.
> 2. `UNIQUE`: the second delivery carries the same `pay_A7`, so it is refused. `NOT NULL` is also needed, or many rows with no reference could be stored.
> 3. `CHECK (amount_minor > 0)`: zero and negative payments are refused.

> [!question] Predict  
> Row `1, 100, pay_A7, 1250, USD` is stored. The repeated message produces `2, 100, pay_A7, 1250, USD`. The `payment_id` is new. Is the row accepted?

> [!check]- Answer & Why  
> Refused by `UNIQUE` on `provider_ref`. The primary key is satisfied because `2` is unused, but a fresh row number says nothing about whether the **real-world event** is new. You need a unique column holding the event's own identifier.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| Primary key vs. `UNIQUE` | The row's identity: one per table, never empty | An extra no-repeats rule: a table may have several |
| Primary key vs. foreign key | Identifies **this** row | Points at a **referenced** row, and may repeat |
| `UNIQUE` vs. `CHECK` | Compares with other rows | Looks only at the new row |
| Application check vs. constraint | Covers the programs that include it | Covers every program writing to the table |

**Misconception: "The application already validates input, so constraints are unnecessary."** This is false. An import script, a command typed by hand or a later bug can all skip the application's check. Keep the application check so users get a helpful message, and keep the constraint so bad data is refused when that check is missed.

**Type trap: a whole-number column is not a "no fractions" check.** If a program sends the number `12.50` to a `BIGINT` column, PostgreSQL rounds it to `13` and stores it. Convert to minor units (`1250`) in your program before sending. Do not switch to a floating-point column, which brings back binary fraction approximation.

**What these constraints do not catch:**

- A wrong but allowed value, such as `1250` where `1520` was meant.
- One real purchase charged twice under two different references.
- Payments that together exceed the order total, since these `CHECK` rules see only one row.
- A payment in `EUR` against an order in `USD`, for the same reason: the `CHECK` on `payments` does not look at `orders`.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Choose the constraint  
> A ticket system has these rules. Name the constraint for each.
>
> - (a) Every ticket names an event that exists.
> - (b) No two vouchers have the same code.
> - (c) Seats remaining is never below zero.
> - (d) One column serves as each voucher's identity.

> [!check]- Answer & Why
>
> - (a) Foreign key, because the rule depends on a row in another table.
> - (b) `UNIQUE`, because it compares the new code with stored codes.
> - (c) `CHECK (seats_remaining >= 0)`, because it concerns one row's own value. Use `>=`, since zero seats is valid.
> - (d) `PRIMARY KEY`.

> [!question] 2. Predict  
> The stored customers are the two from the worked example. Test each new row separately: `3, Ana@example.com` and `2, cara@example.com`.

> [!check]- Answer & Why  
> The first is **accepted**: ordinary text comparison here treats capital `A` and small `a` as different. If they should count as one address, your design has to handle that, for example by converting emails to lower case before saving.
>
> The second is **refused**: the email is new, but primary key `2` is taken.

> [!question] 3. Produce a definition  
> Write a `refunds` table. Each refund has its own identity, belongs to an existing payment, carries a payment company reference that never repeats, and has a positive amount with a supported currency.

> [!check]- Answer & Why
>
> 
>
```sql
CREATE TABLE refunds (
    refund_id    BIGINT PRIMARY KEY,
    payment_id   BIGINT NOT NULL REFERENCES payments (payment_id),
    provider_ref TEXT   NOT NULL UNIQUE,
    amount_minor BIGINT NOT NULL CHECK (amount_minor > 0),
    currency     TEXT   NOT NULL CHECK (currency IN ('USD', 'EUR', 'JPY'))
);
```
>
> `payment_id` has no `UNIQUE`, so one payment can have several partial refunds. `provider_ref` does, so one reported refund is stored once. These rules do **not** stop the refunds from adding up to more than the payment.

### Retention Anchors

- **Primary key:** which row is this?
- **Foreign key:** does the thing it points to exist?
- **Unique:** has this been seen before?
- **Check:** is this row's value allowed?
- **Not null:** is there a value at all?
- **New row number ≠ new event:** store the event's own reference and make it unique.
- **Application check helps the user; database constraint guards the data.**

**Next Steps:** ch00.it04, Reading and Changing Rows with SQL, moves from defining tables to working with the rows inside them.
