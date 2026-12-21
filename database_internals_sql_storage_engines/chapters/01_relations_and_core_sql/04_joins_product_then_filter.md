## Joins: Product, Then Filter

### Advance Organizer

**Where you are:** Chapter 1, unit 4 of Relations and Core SQL.

**What you need from earlier:**

- **ch01.it01:** a *relation* is a table of named columns, and a *key* identifies a row, while a *foreign key* stores a value that refers to a key in another table.
- **ch01.it03:** a comparison involving NULL gives UNKNOWN, and a row filter keeps only rows whose predicate is TRUE.

**The problem:** a well-designed database stores member names in one table and loans in another, so each name is written only once. To answer "who borrowed which book?", you must put the two tables back together. That operation is a **join**.

**What you will be able to do:** build a join by hand and predict how many rows it returns.

> [!question] Entry Prediction  
> A library has these two tables.
>
> **member**
>
| member_id (key) | name |
| --- | --- |
| 1 | Ana |
| 2 | Ben |
| 3 | Cy |
>
> **loan**
>
| loan_id (key) | member_id (foreign key) | title |
| --- | --- | --- |
| 10 | 1 | Dune |
| 11 | 1 | Emma |
| 12 | 2 | Ivanhoe |
>
> You list every member together with each book that member borrowed. Commit to answers before opening: How many rows are there? How often does Ana appear? How often does Cy appear?

> [!check]- Answer & Why  
> There are **3 rows**: Ana–Dune, Ana–Emma and Ben–Ivanhoe.
>
> Ana appears **twice** because two loans carry her `member_id`. Cy appears **zero** times because no loan carries the value 3. The row count comes from how many *matching pairs* exist, not from how many members there are.

### Concrete-to-Abstract Model

#### Step 1: Make every possible pair

Ignore for a moment who borrowed what. Pair each member with each loan.

|  | loan 10 (member 1) | loan 11 (member 1) | loan 12 (member 2) |
| --- | --- | --- | --- |
| **Ana (1)** | (Ana, 10) | (Ana, 11) | (Ana, 12) |
| **Ben (2)** | (Ben, 10) | (Ben, 11) | (Ben, 12) |
| **Cy (3)** | (Cy, 10) | (Cy, 11) | (Cy, 12) |

This gives $3 \times 3 = 9$ pairs. Each pair is one wider tuple holding all the attributes of both rows.

The set of all such pairings is the **Cartesian product**, written $R \times S$. If $|R|$ means "the number of rows in $R$", then:

$$
|R \times S| = |R| \cdot |S|
$$

#### Step 2: Test every pair

Now ask of each pair: *does the member's ID equal the loan's member ID?*

|  | loan 10 (1) | loan 11 (1) | loan 12 (2) |
| --- | --- | --- | --- |
| **Ana (1)** | ✓ | ✓ | ✗ |
| **Ben (2)** | ✗ | ✗ | ✓ |
| **Cy (3)** | ✗ | ✗ | ✗ |

The test `member.member_id = loan.member_id` is a **join predicate**: a predicate that reads values from both inputs and is evaluated on a pair. The notation `table.column` says which table's column you mean.

#### Step 3: Keep the TRUE pairs

```mermaid
flowchart LR
    M["member: 3 rows"] --> P["Cartesian product<br/>3 × 3 = 9 pairs"]
    L["loan: 3 rows"] --> P
    P --> F{"member.member_id =<br/>loan.member_id"}
    F -->|TRUE| K["keep: 3 rows"]
    F -->|FALSE or UNKNOWN| D["discard: 6 pairs"]
```

This product followed by a filter is an **inner join**, written $R \bowtie_p S$, where $p$ is the join predicate. Using $\sigma_p$ for "select the rows where $p$ is TRUE":

$$
R \bowtie_p S = \sigma_p(R \times S)
$$

**Invariant:** a pairing of one row $r$ from $R$ with one row $s$ from $S$ is in the result exactly when $p(r, s)$ is TRUE. A row with no TRUE pairing does not appear at all.

#### Run it

Save this as `joins.sql`. `TEMP` tables vanish when the session ends, so the script is safe to rerun.

```sql
CREATE TEMP TABLE member (
  member_id integer PRIMARY KEY,
  name      text NOT NULL
);
CREATE TEMP TABLE loan (
  loan_id   integer PRIMARY KEY,
  member_id integer REFERENCES member (member_id),
  title     text NOT NULL
);
INSERT INTO member VALUES (1,'Ana'), (2,'Ben'), (3,'Cy');
INSERT INTO loan VALUES (10,1,'Dune'), (11,1,'Emma'), (12,2,'Ivanhoe');

-- A: the product alone (9 rows)
SELECT * FROM member CROSS JOIN loan;

-- B: product, then filter (3 rows)
SELECT * FROM member CROSS JOIN loan
WHERE member.member_id = loan.member_id;

-- C: the same inner join in join syntax (3 rows)
SELECT * FROM member JOIN loan
  ON member.member_id = loan.member_id;
```

Run it against a disposable database (here named `scratch`):

```bash
psql -d scratch -f joins.sql
```

`CROSS JOIN` asks for the product. `JOIN ... ON` names the predicate next to the tables it connects, and `INNER JOIN` means the same as `JOIN`. Queries B and C return the same bag of rows. Their display order is not guaranteed.

### Worked → Faded Practice + Misconception Repair

#### Worked example: many-to-many

Match nurses to the patients on their ward.

**nurse**

| nurse_name | ward |
| --- | --- |
| Nia | A |
| Omar | A |
| Pia | B |

**patient**

| patient_name | ward |
| --- | --- |
| Raj | A |
| Sol | A |
| Tes | A |
| Uma | B |
| Vic | C |

```sql
SELECT nurse.nurse_name, patient.patient_name
FROM nurse JOIN patient ON nurse.ward = patient.ward;
```

This match is **many-to-many**: one ward value occurs in several rows on *both* sides.

**Step 1: Size the product.** $3 \times 5 = 15$. *Why:* a join only discards pairs from the product, so it can never exceed 15.

**Step 2: Read the predicate.** `nurse.ward = patient.ward`. *Why:* it is TRUE only when both rows hold the same non-NULL ward.

**Step 3: Count each ward separately.** *Why:* a ward A nurse can never match a ward B patient, so each ward forms its own small product.

| ward | nurse rows | patient rows | matching pairs |
| --- | --- | --- | --- |
| A | 2 | 3 | $2 \times 3 = 6$ |
| B | 1 | 1 | $1 \times 1 = 1$ |
| C | 0 | 1 | $0 \times 1 = 0$ |

**Step 4: Add.** $6 + 1 + 0 = 7$ rows.

**Step 5: Check the bounds.** $0 \le 7 \le 15$.

#### The general counting rule

For an **equality** join predicate, let $r_v$ and $s_v$ be the number of rows holding value $v$ in each input's join column. The symbol $\sum_v$ means "add this up over every value $v$":

$$
|R \bowtie S| = \sum_v r_v \cdot s_v
$$

A **one-to-many** match is the special case where one side's column is a key, so each $r_v$ is 0 or 1. In the library: $1 \cdot 2 + 1 \cdot 1 + 1 \cdot 0 = 3$.

#### Faded practice 1: a missing value

Add this row to the library: `INSERT INTO loan VALUES (13, NULL, 'Dracula');`

> [!question] Fill the blanks
>
> 1. Product size: $3 \times __ = __$
> 2. Each pair involving Dracula evaluates the predicate to ______.
> 3. Inner join size: ______

> [!check]- Answer & Why
>
> 1. $3 \times 4 = 12$. The product pairs rows without examining their values, so the NULL loan is paired too.
> 2. **UNKNOWN**. Comparing any `member_id` with NULL cannot be decided.
> 3. **3 rows**. Only TRUE pairs are kept, so Dracula disappears from the result.

#### Faded practice 2: repeated values

A `supplier` table has city values Lima, Lima, Lima, Oslo. A `store` table has city values Lima, Lima, Oslo, Oslo, Pune. You join on equal city.

> [!question] Complete the count  
> Product: ______. Lima: ___ × ___. Oslo: ___ × ___. Pune: ___ × ___. Join total: ______.

> [!check]- Answer & Why  
> Product: $4 \times 5 = 20$. Lima: $3 \times 2 = 6$. Oslo: $1 \times 2 = 2$. Pune: $0 \times 1 = 0$. Total: **8**.
>
> Every Lima supplier pairs with every Lima store, so the counts multiply. Adding $3 + 2$ would count rows, not pairs.

#### Misconception 1: "A join returns at most one row per left-table row"

In query C, `member` is written on the left. Ana produces **2** rows, Ben **1** and Cy **0**. One input row can produce zero, one or many result rows.

This also affects the bag behaviour from **ch00.it02 (Sets, Bags and Tuples)**. Selecting only `member.name` from the library join gives Ana, Ana, Ben. The two Ana rows came from different loans, and SQL keeps both.

**When "at most one" is true:** each row on one side matches at most one row on the other when the predicate equates its column with the other table's **key**. Each loan matches at most one member. That guarantee comes from the key, not from which table you write on the left.

#### Misconception 2: "The database must build the full product before filtering"

Product-then-filter **defines which rows must come out**. It does not prescribe the steps. Here are two methods for the library join.

```text
Method 1: test every pair
for each m in member:
    for each l in loan:
        if (m.member_id = l.member_id) is TRUE:
            output (m, l)

Method 2: look up the partner
sort member by member_id              # once
for each l in loan:
    if l.member_id is NULL: skip
    binary-search member for l.member_id
    if a row m is found: output (m, l)
```

Both produce the same bag of rows. Method 2 relies on `member_id` being a key, so there is at most one member to find.

Even Method 1 never stores all the pairs: it tests one, then outputs or drops it. With 1,000 members and 5,000 loans, Method 1 tests 5,000,000 pairs. After sorting, Method 2 needs at most 10 search probes per loan, or 50,000 in total.

**Boundary:** this model tells you *what* the result is. It does not tell you how PostgreSQL computes it, how long that takes or how much memory it uses.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Causal explanation  
> Using "product, then filter", explain why one input row can appear several times in an inner join while another appears nowhere.

> [!check]- Answer & Why  
> The product pairs each input row with *every* row of the other table. The filter then judges each pair independently.
>
> A row appears once for each of its pairs that makes the predicate TRUE. Several TRUE pairs give several result rows. If all its pairs are FALSE or UNKNOWN, it appears nowhere.

> [!question] 2. Produce a query and predict its size  
> A game has these rows.
>
> **player(handle, region):** (kai, eu), (lee, eu), (mo, us), (nat, NULL), (oz, ap)
>
> **server(server_name, region):** (s1, eu), (s2, eu), (s3, eu), (s4, us), (s5, sa)
>
> (a) Write SQL listing each player with each server in the same region. (b) Give the product size and the join size. (c) Must the engine create every pair in the product?

> [!check]- Answer & Why  
> (a)
>
> 
>
```sql
SELECT player.handle, server.server_name
FROM player JOIN server ON player.region = server.region;
```
>
> (b) The product has $5 \times 5 = 25$ pairs. The join has **7** rows: eu gives $2 \times 3 = 6$ and us gives $1 \times 1 = 1$. The ap and sa regions each lack a partner. The NULL region makes the predicate UNKNOWN.
>
> (c) **No.** The product defines the correct answer. The engine may use any method that returns the same bag.

> [!question] 3. Transfer: a predicate that is not equality  
> **item(item_name, price):** (pen, 2), (book, 12), (lamp, 25)
>
> **gift_card(card_code, amount):** (c1, 10), (c2, 30)
>
> List every item and card where the card alone can pay for the item. Write the query, list the result and say whether the $r_v \cdot s_v$ rule applies.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT item.item_name, gift_card.card_code
FROM item JOIN gift_card ON item.price <= gift_card.amount;
```
>
> Of the 6 pairs, **4** are TRUE: (pen, c1), (pen, c2), (book, c2) and (lamp, c2).
>
> The $r_v \cdot s_v$ rule **does not apply**, because matching rows need not hold the same value. The product-then-filter definition still works: a join predicate can be any predicate over the pair.

**Exit gate:** you pass when you can answer all three unaided, including the reasons. If a count was wrong, draw the pair grid and mark each cell.

### Retention Anchors

**Core primitives**

- **Cartesian product:** every row of one input paired with every row of the other.
- **Join predicate:** the test applied to each pair.
- **Inner join:** the pairs for which that test is TRUE.

**Causal edges**

- Product size is $|R| \cdot |S|$, so filtering it bounds the join between 0 and that number.
- Repeated matching values on both sides cause counts to multiply.
- A key on one side limits each row on the other side to at most one match.
- A NULL compared with `=` gives UNKNOWN, so that pair is dropped.

**Boundary conditions**

- The per-value counting rule is for equality predicates.
- A predicate that is TRUE for every pair makes the join as large as the product.
- If either input is empty, the product and the inner join are empty.
- The definition describes the result, not the execution method.

**Next Steps**

Next is **ch01.it05, Outer Joins**. Carry this question into it: Cy has no loan, so how could a report still list Cy?
