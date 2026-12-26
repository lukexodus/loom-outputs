## Tables, Rows and Keys

### Advance Organizer

A small shop keeps its records in a **database**, a program that stores information and hands it back on request. Other people want copies of that information for sales reports and for machine-learning models (programs that learn patterns from past data). The chain of programs that copies and reshapes it is called a **data pipeline**, and building a reliable one is the goal of this course.

`Shop's database → copying program → report tables → people and models`

Here is one way it breaks. The shop takes two orders, for $40 and $25. A copying program sends them to a report table. The network drops the "received" message for the second order, so the program sends that order again. Sending again after no answer is called a **retry**.

```mermaid
sequenceDiagram
    participant P as Copying program
    participant R as Report table
    P->>R: Add order 5001 (40 dollars)
    R-->>P: Received
    P->>R: Add order 5002 (25 dollars)
    R--xP: Reply lost on the network
    P->>R: Add order 5002 again (retry)
    Note over R: Report shows 40 + 25 + 25 = 90, the truth is 65
```

The report now overstates sales by $25, and nobody saw an error message. To catch this, something must be able to answer one question: **"Is this a new record, or one I already have?"**

You already know how to edit and save a text file. A database also keeps what you save, but it organises it so that each record can be named exactly.

> [!question] Entry Prediction  
> All data in this unit is invented. Here are two lists from the shop.
>
> **customers**
>
| customer_id | name | city |
| --- | --- | --- |
| 7 | Sam Lee | Leeds |
| 3 | Priya Nair | York |
| 12 | Sam Lee | Leeds |
>
> **orders** (totals in dollars)
>
| order_id | customer_id | total |
| --- | --- | --- |
| 5001 | 12 | 40 |
| 5002 | 3 | 25 |
| 5003 | 7 | 40 |
| 5004 | 12 | 15 |
>
> Before reading on: (a) Which line of **customers** does order 5001 belong to? (b) Are the two Sam Lee lines one customer? (c) Which other order came from the same customer as 5001?

> [!check]- Answer & Why  
> (a) The **third** line, the one numbered 12. The number 12 is what connects them. The line's position does not.
>
> (b) The shop has recorded them as **two customers**, 7 and 12. Matching names and cities do not merge them.
>
> (c) Order **5004**, which also carries 12. Order 5003 belongs to the other Sam Lee.

### Intuition to Formalism

#### Concrete: the shop's three words

- A **table** is a named grid holding records of one kind. `customers` is one table and `orders` is another.
- A **row** is one horizontal line: one record, such as one customer or one order.
- A **column** is one vertical slot: the same kind of fact for every row, such as `city`. (The `_` in `customer_id` stands in for a space, and "id" is short for identifier.)

The description of which tables exist, what columns they have and how they connect is called the **schema**.

#### Representational: rows pointing at rows

Each order stores a customer number. Read that number as an arrow to one particular customer row.

```mermaid
flowchart LR
    subgraph orders_table["orders table"]
        o1["order_id 5001<br/>customer_id 12"]
        o2["order_id 5002<br/>customer_id 3"]
        o3["order_id 5003<br/>customer_id 7"]
        o4["order_id 5004<br/>customer_id 12"]
    end
    subgraph customers_table["customers table"]
        c7["customer_id 7<br/>Sam Lee, Leeds"]
        c3["customer_id 3<br/>Priya Nair, York"]
        c12["customer_id 12<br/>Sam Lee, Leeds"]
    end
    o1 --> c12
    o2 --> c3
    o3 --> c7
    o4 --> c12
```

Every order has one arrow leaving it. A customer may have several arrows arriving.

#### Abstract: two rules

**Primary key.** A column chosen to identify rows in its own table. Every row has a value in it, and no two rows share one. So a given value finds one row, or none if it was never used.

- In `customers`, the primary key is `customer_id`.
- In `orders`, the primary key is `order_id`.

**Foreign key.** A column whose value refers to a key in another table (usually its primary key). `orders.customer_id` (read "the `customer_id` column of `orders`") is a foreign key to `customers`. Its values **may repeat**, because one customer can order many times.

The same column name plays two roles here: primary key in `customers`, foreign key in `orders`.

#### Worked example: who placed order 5004, and what else did they order?

| Step | Action | Result | Why this step is safe |
| --- | --- | --- | --- |
| 1 | Find `order_id` 5004 in `orders` | One row | A primary key value cannot appear twice |
| 2 | Read its foreign key | `customer_id` is 12 | This value is the arrow |
| 3 | Find 12 in `customers` | Sam Lee, Leeds (third line) | It is the primary key there, so the arrow has one target |
| 4 | Find every order holding 12 | 5001 and 5004 | A foreign key may repeat, so check all rows |

#### Faded example: your turn

> [!question] Complete steps 2 and 3  
> Start from order **5003**. Step 1 is done: its row has `customer_id` 7.
>
> Step 2: Which customer row is that, and why can there be only one?
>
> Step 3: Which orders point to that row?

> [!check]- Answer & Why  
> Step 2: The row with `customer_id` 7, Sam Lee of Leeds. There is only one because `customer_id` is the primary key of `customers`.
>
> Step 3: Only **5003**. Orders 5001 and 5004 show a customer with the same name, but their arrows hold 12. Follow the key value, never the name.

### First-Principles Mechanism & Misconceptions

#### Why a key works

A key works because it is a **rule about every row, including rows that do not exist yet**. You **declare** the rule, meaning you write it into the schema. A database that **enforces** it then checks each arriving row and refuses one that would break it.

Naming a column `order_id` declares nothing. Without the rule, or some program doing the same check, a repeated value can slip in.

#### Misconception 1: "A row is identified by its position"

> [!question] Predict  
> A colleague writes "order 5001 belongs to the third customer." Later the customer list is shown sorted by name, so Priya Nair appears first. Does the note still work?

> [!check]- Answer & Why  
> **Refute:** No. The list now reads Priya (3), Sam (7), Sam (12). The third line happens to be 12 here, but only by luck: the two Sam Lee rows tie on name and could appear either way round.
>
> **Repair:** Write "order 5001 belongs to customer 12." A table's meaning does not include a row order, and a database may return rows in a different order unless you ask for a particular one. The key value travels with the row wherever it is shown.

#### Misconception 2: "Rows that look the same are the same thing"

> [!question] Predict  
> Each pair below shows two rows from a list of orders. In which pair was one real order recorded twice?
>
| Pair | order_id | customer_id | total |
| --- | --- | --- | --- |
| A | 5002 | 3 | 25 |
| A | 5002 | 3 | 25 |
| B | 5007 | 3 | 25 |
| B | 5008 | 3 | 25 |

> [!check]- Answer & Why  
> **Refute:** Only pair **A**. Pair B matches in customer and total, yet the shop issued two order numbers: Priya bought for $25 twice.
>
> **Repair:** Sameness is decided by the key that the **source** (the shop's database, where the order was born) gave the record. Cover the `order_id` column and A and B look identical, so no program could safely remove the extra row.

#### Back to the broken report

A retry is a normal way to cope with a lost reply, so a receiving table should expect repeats. The fix starts by carrying `order_id` across and making it the report table's primary key. The second copy of 5002 is then recognisably a repeat.

One trap: if the report table gives each arriving row **its own new number** and uses that as the key, the two copies get different numbers. The rule is satisfied and the duplicate gets in.

#### Where keys stop protecting you

| Situation | What can go wrong |
| --- | --- |
| The key is declared but not checked | Duplicates and arrows to nowhere can be stored |
| A foreign key holds the wrong, but real, number | Order 5004 recorded as customer 7 passes both key rules |
| You only count the rows | That wrong order still leaves four rows, so the count looks fine |
| A foreign key is left blank, where the schema allows it | The row points to nothing, for example a walk-in sale with no customer |

The first row matters for pipelines. BigQuery does not enforce primary or foreign key rules, and neither do Snowflake's standard tables. Both are databases used for large reports. In such places, your pipeline has to check keys itself. [cloud.google.com](https://docs.cloud.google.com/bigquery/docs/primary-foreign-keys)[docs.snowflake.com](https://docs.snowflake.com/sql-reference/constraints)

A primary key can also be **two or more columns together**. If each line of a receipt is stored as a row, `order_id` repeats and line numbers repeat, but the pair (order 5001, line 2) occurs once.

### Contrasting Cases

| Case | Primary key | Foreign key pointing to it | Verdict |
| --- | --- | --- | --- |
| School | `student_no` in `students` | `student_no` in `enrolments` | **Works:** two students with one name stay separate |
| Courier | `tracking_no` in `parcels` | `tracking_no` in `scans` | **Works:** many scan rows point to one parcel |
| A list numbered 1, 2, 3 and renumbered after each re-sort | `line_no` | A note saying "see line 2" | **Not a key:** unique at any moment, but the number moves to another record |
| Customers identified by name | `name` | `customer_name` in `orders` | **Not a key:** a second Sam Lee breaks it |

A column with no repeats **today** is not automatically a key. Ask whether the rule will hold for every future row. A good key value also stays with its record: it is not edited later or reused for another one.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> What does a primary key guarantee? Why may a foreign key value repeat when a primary key value may not?

> [!check]- Answer & Why  
> A primary key value is present on every row and never shared within its table, so it finds at most one row. A foreign key only says **which row is meant**. Many rows can mean the same one, as two orders can come from one customer.

> [!question] 2. Novel transfer  
> A gym has these tables.
>
> **members** (key: `member_no`)
>
| member_no | name |
| --- | --- |
| 21 | Jo Park |
| 8 | Jo Park |
>
> **classes** (key: `class_no`)
>
| class_no | title |
| --- | --- |
| C1 | Yoga |
| C2 | Spin |
>
> **bookings** (key: `booking_no`)
>
| booking_no | member_no | class_no |
| --- | --- | --- |
| 900 | 8 | C1 |
| 901 | 21 | C1 |
| 902 | 8 | C2 |
>
> Which single row does member 8 identify, and which rows point to it? Do the same for class C1.

> [!check]- Answer & Why  
> Member 8 is the **second** row of `members`, and bookings **900 and 902** point to it. Class C1 is the Yoga row, and bookings **900 and 901** point to it. `bookings` has two foreign keys, so each booking has two arrows. Position and name played no part.

> [!question] 3. Discrimination  
> A report copy of `bookings` uses `arrival_no`, assigned as rows arrive, as its primary key. How many real bookings are here, and why was nothing refused?
>
| arrival_no | booking_no | member_no | class_no |
| --- | --- | --- | --- |
| 1 | 900 | 8 | C1 |
| 2 | 901 | 21 | C1 |
| 3 | 901 | 21 | C1 |

> [!check]- Answer & Why  
> **Two** real bookings: 900 and 901. Booking 901 arrived twice. Nothing was refused because the only enforced rule concerned `arrival_no`, and 1, 2 and 3 all differ. `booking_no`, the source's own identifier, should be the key here.

> [!question] 4. Limits of the rules  
> In another copy, booking 902 is stored with `member_no` 21 instead of 8. All key rules are enforced and the number of rows matches the gym's. Will either check find the mistake?

> [!check]- Answer & Why  
> **No.** Member 21 exists, so the foreign key is satisfied, and no row is extra or missing. These checks test that the arrow lands somewhere, not that it lands on the **right** row. Finding this needs a comparison of the copied values with the source.

> [!question] 5. Link to what you already know  
> In a text editor you might say "fix line 12." Why is that a poor way to name a record that must be found next month?

> [!check]- Answer & Why  
> Adding or removing a line above it changes which text sits on line 12. A line number describes a **position**. A primary key value belongs to the **record** and stays with it when other rows come, go or are shown in another order.

### Retention Anchors

**Primitives**

- **Table:** records of one kind. **Row:** one record. **Column:** one kind of fact.
- **Primary key:** identifies one row in its own table.
- **Foreign key:** refers from a row to a key, usually in another table.

**Causal edges**

- Unique key rule, enforced → a repeated key value is refused.
- Retry plus no way to recognise repeats → duplicate rows → inflated totals.
- New key assigned on arrival → each copy looks new → duplicate gets in.
- Real but wrong foreign key value → key rules pass → the report is still wrong.

**Refuted**

- ~~A row is identified by its position.~~ It is identified by its key value.
- ~~Identical visible values mean the same thing.~~ Check the key the source assigned.
- ~~A column named `..._id` is automatically a key.~~ The rule must be declared and checked.

**Next:** you will learn to ask a database questions in a language called SQL, to pick out particular rows and add up their values.
