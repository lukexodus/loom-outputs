## Selection and Projection: σ, π and SELECT–WHERE

### Advance Organizer

**Where you are:** Chapter 1, Relations and Core SQL. You can describe a table and its keys. Now you will ask it questions.

**Two refreshers:**

- A **relation** is a set of tuples (rows) with named attributes (columns) that follow one schema, and a **candidate key** is a smallest group of attributes whose values identify each tuple.
- A **predicate** is a statement that becomes true or false once you plug a value, here one row, into it.

**The problem this unit solves:** an English question such as "Which cities have well-paid staff?" hides two separate decisions, *which rows* count and *which columns* to show. Mixing them up produces queries that run without error and answer the wrong question.

**Relational algebra** is a small set of operations that take relations as input and give a relation as output. Each operation is called an **operator**. This unit teaches two of them and how to chain them.

**Setup.** This unit assumes a disposable PostgreSQL database named `scratch`. Save this as `unit10.sql`:

```sql
DROP TABLE IF EXISTS staff;

CREATE TABLE staff (
    staff_id integer PRIMARY KEY,
    name     text,
    city     text,
    team     text,
    pay      integer   -- in thousands
);

INSERT INTO staff VALUES
    (1, 'Ana',   'Lima', 'Support', 30),
    (2, 'Ben',   'Oslo', 'Support', 42),
    (3, 'Carla', 'Lima', 'Data',    55),
    (4, 'Dan',   'Lima', 'Support', 47),
    (5, 'Eli',   'Oslo', 'Data',    61),
    (6, 'Fe',    'Lima', 'Data',    38);
```

Load it with `psql -d scratch -f unit10.sql`, then open `psql -d scratch` to type queries. Every cell in this unit's tables holds a value.

> [!question] Entry Prediction  
> Using the six rows above, how many rows does this return: **2, 4, or 6**? Write down your number and your reason before running it.
>
> 
>
```sql
SELECT city FROM staff WHERE pay >= 40;
```

> [!check]- Answer & Why  
> **4 rows:** Oslo, Lima, Lima, Oslo (possibly in another order, since no order was requested).
>
> Four people earn at least 40: Ben, Carla, Dan and Eli. Each surviving row contributes its city. SQL does not merge equal results unless you ask it to.
>
> If you said **2**, you were thinking of a set of cities. That is what relational algebra gives, and this gap is a central point of the unit. If you said **6**, you treated `WHERE` as not removing rows.

---

### Concrete-to-Abstract Model

#### Grounded case

Question: **"Which cities have someone earning at least 40?"**

**Step 1: decide which rows count.** Test `pay >= 40` on each row, one at a time.

| staff_id | name | city | team | pay | `pay >= 40` |
| --- | --- | --- | --- | --- | --- |
| 1 | Ana | Lima | Support | 30 | false |
| 2 | Ben | Oslo | Support | 42 | **true** |
| 3 | Carla | Lima | Data | 55 | **true** |
| 4 | Dan | Lima | Support | 47 | **true** |
| 5 | Eli | Oslo | Data | 61 | **true** |
| 6 | Fe | Lima | Data | 38 | false |

Keeping only the true rows is **selection**, written $\sigma$ (the Greek letter *sigma*). It leaves 4 rows, each still with all 5 columns.

**Step 2: decide which columns to show.** Keep only `city`. This is **projection**, written $\pi$ (the Greek letter *pi*, unrelated here to 3.14). The values are Oslo, Lima, Lima, Oslo.

**Step 3: apply the set rule.** A relation is a set, so each tuple appears at most once. The algebra's result is therefore {Lima, Oslo}: 2 rows.

#### The structure: an operator tree

Feeding one operator's output into the next is **operator composition**. It works because each operator takes a relation and returns a relation. Draw it as a tree: the stored table is the leaf, and the final answer comes out of the root. Read it from the bottom up.

```mermaid
flowchart BT
    R["Leaf: staff<br/>6 rows, 5 columns"] --> S["σ pay ≥ 40<br/>4 rows, 5 columns"]
    S --> P["Root: π city<br/>2 rows, 1 column"]
```

In one line of algebra, read from the inside out:

$$
\pi_{\text{city}}\big(\sigma_{\text{pay} \ge 40}(\text{staff})\big)
$$

#### The same tree in SQL

```sql
SELECT DISTINCT city      -- π city, with copies removed
FROM staff                -- the leaf
WHERE pay >= 40;          -- σ pay >= 40
```

| Part of the question | Algebra | SQL |
| --- | --- | --- |
| Which table? | leaf | `FROM` |
| Which rows? | $\sigma$ | `WHERE` |
| Which columns? | $\pi$ | the column list after `SELECT` |
| Each result only once? | built into $\pi$ | `DISTINCT` |

`SELECT *` means "keep every column", so `SELECT * FROM staff WHERE pay >= 40;` is a selection with no narrowing of columns.

#### Back to sets and bags

Earlier you separated a **set** (no repeated elements) from a **bag** (copies are counted). That difference now has a practical effect. Classic relational algebra works on sets. SQL query results are bags, and `DISTINCT` is how you ask SQL to turn the bag into a set.

`DISTINCT` compares **whole output rows**. With `SELECT DISTINCT city, team`, two rows are copies only if both city and team match.

#### The invariants

For a predicate $p$, a column list $L$ and a relation $R$:

$$
\sigma_p(R) = \{\, t \in R \mid p(t) \text{ is true} \,\}
$$

$$
\pi_L(R) = \{\, t[L] \mid t \in R \,\}
$$

The first says: collect each tuple $t$ of $R$ for which $p$ is true. The second says: take each tuple $t$ of $R$, cut it down to the columns in $L$ (written $t[L]$), and collect the results as a set.

|  | Selection $\sigma$ | Projection $\pi$ |
| --- | --- | --- |
| Chooses | rows | columns |
| Columns out | same as input | only those listed |
| Rows out, algebra | at most the input count | at most the input count |
| Rows out, SQL without `DISTINCT` | one for each row passing `WHERE` | one for each row fed into it |

#### Composition has rules

A filter can only use columns that still exist at its point in the tree.

- $\pi_{\text{city}}(\sigma_{\text{pay} \ge 40}(\text{staff}))$ is **valid**: `pay` is still there when the filter runs.
- $\sigma_{\text{pay} \ge 40}(\pi_{\text{city}}(\text{staff}))$ is **invalid**: projection already threw `pay` away.

You may swap $\sigma$ and $\pi$ only when the predicate uses nothing but the kept columns. For example, filtering on `city = 'Oslo'` works on either side of $\pi_{\text{city}}$.

Two selections stacked together act like one selection joining both predicates with `AND`.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Question:** "Which teams have someone in Lima earning more than 35?"

**1. Find the leaf.** All the facts needed are columns of `staff`.

**2. Write the row test.** It must be decidable by looking at one row alone. "In Lima" and "earning more than 35" must hold for the *same person*, so combine them with `AND`. "More than" means `>`, while "at least" would mean `>=`.

**3. Choose the columns.** The question asks for teams, so keep `team` only. `city` and `pay` are needed for the test, so the filter sits **below** the projection.

**4. Decide on copies.** "Which teams" asks for each team once. `staff_id` is the key and you are dropping it, so copies are possible. Use `DISTINCT`.

**5. Predict the rows.**

| name | `city = 'Lima'` | `pay > 35` | both (`AND`) | team kept |
| --- | --- | --- | --- | --- |
| Ana | true | false | false |  |
| Ben | false | true | false |  |
| Carla | true | true | **true** | Data |
| Dan | true | true | **true** | Support |
| Eli | false | true | false |  |
| Fe | true | true | **true** | Data |

The kept values are Data, Support, Data. As a set, that is **{Data, Support}**.

**6. Write the tree and the SQL.**

$$
\pi_{\text{team}}\big(\sigma_{\text{city} = \text{'Lima'} \,\wedge\, \text{pay} > 35}(\text{staff})\big)
$$

Here $\wedge$ means `AND`.

```sql
SELECT DISTINCT team
FROM staff
WHERE city = 'Lima' AND pay > 35;
```

Expected: 2 rows, `Data` and `Support`, in no guaranteed order. Text goes in single quotes, and with PostgreSQL's usual settings `'lima'` does not equal `'Lima'`.

#### Faded step 1: fill two blanks

> [!question] Which cities have someone on the Data team?  
> Complete the query, then predict the exact rows. Also predict the row count if the first blank were left empty.
>
> 
>
```sql
SELECT ________ city
FROM staff
WHERE ________________;
```

> [!check]- Answer & Why
>
> 
>
```sql
SELECT DISTINCT city
FROM staff
WHERE team = 'Data';
```
>
> **2 rows:** Lima, Oslo.
>
> The filter keeps Carla (Lima), Eli (Oslo) and Fe (Lima). Without `DISTINCT` you get **3 rows**, with Lima twice, because Carla and Fe differ only in columns that the projection drops.

#### Faded step 2: build the tree yourself

> [!question] Which city and team combinations include someone earning under 50?  
> Write the σ/π expression, then the SQL, then the exact rows.

> [!check]- Answer & Why
>
> $$
> \pi_{\text{city, team}}\big(\sigma_{\text{pay} < 50}(\text{staff})\big)
> $$
>
> 
>
```sql
SELECT DISTINCT city, team
FROM staff
WHERE pay < 50;
```
>
> **3 rows:** (Lima, Support), (Oslo, Support), (Lima, Data).
>
> Four people pass the filter: Ana, Ben, Dan and Fe. Ana and Dan both give (Lima, Support), so that pair is merged. Support appears in two result rows because `DISTINCT` compares the whole pair, not `team` alone.

#### Misconception repair

**Misconception 1: "SQL's `SELECT` is the algebra's selection."**

It is not, despite the names. Run this:

```sql
SELECT city FROM staff;
```

It returns 6 rows. No row was filtered out; only columns were removed. The column list after `SELECT` performs **projection** (keeping duplicates). **Selection** $\sigma$ corresponds to `WHERE`.

**Misconception 2: "Keeping fewer columns can never produce duplicate rows."**

The six `staff` rows are all different. After keeping only `city`, there are four copies of Lima and two of Oslo. The columns you removed, such as `staff_id` and `name`, were what told those rows apart.

The safe rule: if your kept columns include a whole candidate key, copies cannot appear, because different rows must differ somewhere in that key. If they do not, check whether copies are possible before leaving out `DISTINCT`. Seeing none in today's data is not a guarantee about tomorrow's.

#### Boundary: what σ and π cannot answer

Compare these two questions, which use your earlier "there exists" and "for every":

- "Cities where **there exists** someone earning at least 40." This is exactly $\pi_{\text{city}}(\sigma_{\text{pay} \ge 40}(\text{staff}))$.
- "Cities where **every** person earns at least 40." The same query is **wrong** here: it returns Lima, although Ana in Lima earns 30.

The reason is that $\sigma$ judges each row alone, and $\pi$ only trims the survivors. Adding a row to `staff` can never remove a row from a σ/π result. A "for every" answer must be able to shrink: hiring one low-paid person in Oslo should remove Oslo. So σ and π alone cannot express it.

---

### Exit Check (Production & Transfer)

Work on a blank page, without running anything first. This new table records one temperature reading per sensor per day. Its primary key is the pair **(sensor_id, day)**.

**reading**

| sensor_id | day | temp | flag |
| --- | --- | --- | --- |
| 7 | 1 | 21 | ok |
| 7 | 2 | 35 | check |
| 7 | 3 | 36 | check |
| 8 | 1 | 35 | check |
| 8 | 2 | 22 | ok |
| 9 | 1 | 20 | ok |

> [!question] 1. Produce  
> "Which sensors recorded a temperature above 30 on any day?" Write the operator tree, the SQL, and the exact rows. Explain why each operator sits where it does.

> [!check]- Answer & Why  
> Tree, from leaf to root: `reading` → $\sigma_{\text{temp} > 30}$ → $\pi_{\text{sensor\_id}}$.
>
> 
>
```sql
SELECT DISTINCT sensor_id
FROM reading
WHERE temp > 30;
```
>
> **2 rows:** 7 and 8.
>
> The filter is below the projection because it needs `temp`, which the projection drops. `DISTINCT` is needed because `sensor_id` is only part of the key: sensor 7 passes on two days, so a plain column list would return 7, 7, 8.

> [!question] 2. Transfer  
> Consider these two queries. For each, can duplicates **ever** appear, for any data that obeys the key? Explain why, and give the rows for the table above.
>
> 
>
```sql
SELECT sensor_id FROM reading WHERE day = 1 AND temp > 30;
SELECT sensor_id FROM reading WHERE (day = 1 OR day = 2) AND temp > 30;
```

> [!check]- Answer & Why  
> **First query: never.** Every surviving row has `day = 1`. If two of them also had the same `sensor_id`, they would agree on both key columns, so they would be the same row. The result here is one row: 8. `DISTINCT` is unnecessary even though the column list does not contain the whole key, because the filter fixes the other key column to one value.
>
> **Second query: yes, they can.** One sensor could be above 30 on both day 1 and day 2, giving two rows with different keys and the same `sensor_id`. On this table it returns 7 and 8 with no copies, but that is luck of the data, not a guarantee. Add `DISTINCT` if you want each sensor once.

> [!question] 3. Explain the error  
> A colleague says your query from question 1 lists sensors that were above 30 on **every** recorded day. Give a counterexample from the table and state the cause.

> [!check]- Answer & Why  
> Sensor 7 is in the result, yet it recorded 21 on day 1. (Sensor 8, with 22 on day 2, is another counterexample.)
>
> The cause is that selection tests one row at a time and discards the failing rows. The projection above it never learns that sensor 7 had a cool day. The query answers "**there exists** a hot reading", not "**every** reading is hot".

To verify your answers after committing to them, run this in `psql`, then run the queries above:

```sql
DROP TABLE IF EXISTS reading;
CREATE TABLE reading (
    sensor_id integer,
    day       integer,
    temp      integer,
    flag      text,
    PRIMARY KEY (sensor_id, day)
);
INSERT INTO reading VALUES
    (7,1,21,'ok'), (7,2,35,'check'), (7,3,36,'check'),
    (8,1,35,'check'), (8,2,22,'ok'), (9,1,20,'ok');
```

---

### Retention Anchors

**Core primitives**

- $\sigma_p(R)$, selection: keep the **rows** where $p$ is true. In SQL, `WHERE`.
- $\pi_L(R)$, projection: keep the **columns** in $L$. In SQL, the column list after `SELECT`.
- Composition: one operator's output is the next operator's input, drawn as a tree from leaf to root.

**Causal edges**

- Dropping columns → rows may lose what told them apart → copies can appear.
- Algebra works on sets → copies vanish. SQL returns bags → copies stay unless you write `DISTINCT`.
- Projection removes a column → no operator above it can filter on that column.
- Each row is tested alone → σ/π can answer "there exists" but not "for every".

**Boundary conditions**

- Swap σ and π only if the predicate uses kept columns alone.
- Leave out `DISTINCT` safely only when the schema, together with the filter, rules out copies.
- A result's row order is not part of these operators, so do not rely on the order you happen to see.

**Self-test sentence:** "`WHERE` picks rows, the `SELECT` list picks columns, and `DISTINCT` turns SQL's bag into the algebra's set."
