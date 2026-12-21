## Design Capstone and Deliberate Denormalization

### Advance Organizer

**Where you are.** This unit closes the schema design chapter. You will take a plain-English story, turn it into tables, query them, and then *on purpose* store one fact twice.

**What you build on:**

- **Constraints** are rules declared in the schema that make the database reject bad rows.
- **BCNF and lossless decomposition:** in every table, whatever determines other columns must be a key (or contain one), and splitting a table must not lose or invent rows when rejoined.
- **Common table expressions (CTEs):** `WITH name AS (...)` names one step so that a later step can use its rows.

**The problem.** A normalized schema stores each fact once, so some answers must be recomputed every time someone asks. Storing a ready-made answer can make that read cheaper, but now something has to keep the answer true.

**Two words used throughout:**

- A **source fact** is something you were told, such as "Ana booked 2 seats".
- **Derived data** is anything you could recompute from source facts, such as "5 seats are taken".

> [!question] Entry Prediction  
> PostgreSQL can run a query and *store its result rows* under a name. This is called a **materialized view**.
>
> You create one showing that a cooking class has earned 30500 cents. Then you insert a new booking worth 4500 cents and read the materialized view again. What number do you see, and why?

> [!check]- Answer & Why  
> You see **30500**. The materialized view holds rows that were computed when it was created. Inserting into the underlying tables does not rerun its query.
>
> If you predicted 35000, you pictured a saved *question* that is asked again on each read. A materialized view is a saved *answer*. You will trace this below.

---

### Concrete-to-Abstract Model

#### The story

A community cooking school tells you:

1. Members have a name and an email, and no two members share an email.
2. The school offers classes, such as Fresh Pasta. Each class has a unique title and a current list price.
3. A class runs on particular dates. Each run is a **session** with a seat capacity.
4. A member can book one or more seats in a session, with at most one booking per member per session.
5. A booking keeps the price per seat agreed at booking time, even if the list price changes later.

#### From sentences to structure

| Sentence | Design decision | Why |
| --- | --- | --- |
| 1 | `members`, with `UNIQUE` email | Email is a candidate key |
| 2 | `classes`, with `UNIQUE` title | Class facts are stored once |
| 3 | `sessions` with a foreign key to `classes` | One class, many sessions (1:N) |
| 4 | Junction table `bookings`, key `(member_id, session_id)` | Members and sessions are M:N |
| 5 | `price_cents_per_seat` in `bookings` | The agreed price is its own source fact |

In the diagram below, a double bar `||` means "exactly one", and a circle with a fork `o{` means "zero or more".

```mermaid
erDiagram
    CLASSES ||--o{ SESSIONS : "runs as"
    SESSIONS ||--o{ BOOKINGS : "receives"
    MEMBERS ||--o{ BOOKINGS : "makes"
    MEMBERS {
        int member_id PK
        text email UK
        text name
    }
    CLASSES {
        int class_id PK
        text title UK
        int list_price_cents
    }
    SESSIONS {
        int session_id PK
        int class_id FK
        timestamp starts_at
        int capacity
    }
    BOOKINGS {
        int member_id PK, FK
        int session_id PK, FK
        int seats
        int price_cents_per_seat
    }
```

#### Declare it

Run this in your disposable database. A `timestamp` holds a date and a time of day. `ON DELETE RESTRICT` refuses to delete a row that other rows still refer to.

```sql
CREATE TABLE members (
  member_id integer PRIMARY KEY,
  email     text NOT NULL UNIQUE,
  name      text NOT NULL
);
CREATE TABLE classes (
  class_id         integer PRIMARY KEY,
  title            text NOT NULL UNIQUE,
  list_price_cents integer NOT NULL CHECK (list_price_cents >= 0)
);
CREATE TABLE sessions (
  session_id integer PRIMARY KEY,
  class_id   integer NOT NULL REFERENCES classes ON DELETE RESTRICT,
  starts_at  timestamp NOT NULL,
  capacity   integer NOT NULL CHECK (capacity > 0),
  UNIQUE (class_id, starts_at)
);
CREATE TABLE bookings (
  member_id  integer NOT NULL REFERENCES members ON DELETE RESTRICT,
  session_id integer NOT NULL REFERENCES sessions ON DELETE RESTRICT,
  seats      integer NOT NULL CHECK (seats > 0),
  price_cents_per_seat integer NOT NULL CHECK (price_cents_per_seat >= 0),
  PRIMARY KEY (member_id, session_id)
);

INSERT INTO members VALUES
  (1,'ana@example.com','Ana'), (2,'ben@example.com','Ben'),
  (3,'carla@example.com','Carla');
INSERT INTO classes VALUES (1,'Fresh Pasta',4500), (2,'Sourdough',5500);
INSERT INTO sessions VALUES
  (10,1,'2027-01-09 10:00',6), (11,1,'2027-01-16 10:00',6),
  (12,2,'2027-01-10 14:00',4);
INSERT INTO bookings VALUES (1,10,2,4000), (2,10,3,4500), (3,12,4,5500);
```

I assume the story's list of rules is complete. For example, it does not forbid one member from booking two sessions that start at the same time.

#### Check the normal form

| Table | What determines what | Candidate keys | Verdict |
| --- | --- | --- | --- |
| `members` | `member_id` → all; `email` → all | `member_id`; `email` | BCNF |
| `classes` | `class_id` → all; `title` → all | `class_id`; `title` | BCNF |
| `sessions` | `session_id` → all; `(class_id, starts_at)` → all | both of these | BCNF |
| `bookings` | `(member_id, session_id)` → `seats`, price | that pair | BCNF |

Look at session 10: Ana agreed to 4000 and Ben to 4500. So `session_id` does **not** determine the price, and storing the price on each booking is not a redundant copy.

#### Query it: English → algebra → SQL

**English:** which members have booked any Fresh Pasta session?

**Algebra:** join the four relations on their shared key columns, keep only the pasta class (σ), then keep the member columns (π).

$$
\pi_{\text{member\_id, name}}\big(\text{members}\bowtie\text{bookings}\bowtie\text{sessions}\bowtie\sigma_{\text{title}=\text{'Fresh Pasta'}}(\text{classes})\big)
$$

**SQL:** `EXISTS` returns each qualifying member once, even if that member booked several pasta sessions.

```sql
SELECT m.member_id, m.name
FROM members m
WHERE EXISTS (
  SELECT 1
  FROM bookings b
  JOIN sessions s ON s.session_id = b.session_id
  JOIN classes  c ON c.class_id   = s.class_id
  WHERE b.member_id = m.member_id AND c.title = 'Fresh Pasta'
);
-- Ana, Ben (row order not guaranteed)
```

**Second question:** how many seats are left in each session? The result grain is *one row per session*.

```sql
SELECT s.session_id,
       s.capacity - COALESCE(SUM(b.seats), 0) AS seats_left
FROM sessions s
LEFT JOIN bookings b ON b.session_id = s.session_id
GROUP BY s.session_id, s.capacity
ORDER BY s.session_id;
```

| session_id | hand check | seats_left |
| --- | --- | --- |
| 10 | 6 − (2 + 3) | 1 |
| 11 | 6 − 0 (no bookings, kept by `LEFT JOIN`) | 6 |
| 12 | 4 − 4 | 0 |

#### The invariant

> **Normalized design:** each source fact has one home, and derived answers are computed when asked.
>
> **Denormalization:** you deliberately store a copy or a derived value. You gain a cheaper read and take on **derived data upkeep**, the work of keeping the stored value in agreement with its source facts.

An **invariant** is a statement that must stay true through every change. Once you store a derived value, you own a new one:

$$
\text{stored value} = \text{value recomputed from source facts}
$$

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: a stored seat counter

**Step 1. Name the read.** "Seats left" appears on every view of a session page. Assume these figures for a grown school:

- 2,000 sessions and 100,000 bookings, so on average 100,000 ÷ 2,000 = 50 bookings per session.
- 10,000 seats-left reads per day and 100 new bookings per day.

**Step 2. Compare the work.** These are counts of rows the logic needs, **not** measured times.

| Per day | Normalized | With `seats_booked` on `sessions` |
| --- | --- | --- |
| Rows needed per read | 1 session + 50 bookings = 51 | 1 session |
| Rows needed for all reads | 510,000 | 10,000 |
| Rows written for 100 bookings | 100 | 200 |

*Why do this first?* If you cannot name the read and how often it happens, you have no reason to take on upkeep.

**Step 3. Add the copy, fill it from the source, then guard it.** `ALTER TABLE` changes an existing table, and `DEFAULT 0` supplies 0 when no value is given.

```sql
ALTER TABLE sessions ADD COLUMN seats_booked integer NOT NULL DEFAULT 0;

UPDATE sessions AS s
SET seats_booked = (SELECT COALESCE(SUM(b.seats), 0)
                    FROM bookings b
                    WHERE b.session_id = s.session_id);

ALTER TABLE sessions ADD CONSTRAINT seats_fit
  CHECK (seats_booked >= 0 AND seats_booked <= capacity);
```

*Why this order?* Existing bookings must be counted, or the copy starts out false. The stored values are now 5, 0 and 4 for sessions 10, 11 and 12.

*A bonus:* a `CHECK` looks at one row at a time, so it could not add up many booking rows. The counter puts the total on one row, where `CHECK` can limit it.

**Step 4. Make one statement do both writes.** Here `RETURNING` hands the inserted row to the next step, and `FROM` lets `UPDATE` use those rows.

```sql
WITH new_booking AS (
  INSERT INTO bookings VALUES (3, 11, 2, 4500)
  RETURNING session_id, seats
)
UPDATE sessions AS s
SET seats_booked = s.seats_booked + n.seats
FROM new_booking AS n
WHERE s.session_id = n.session_id;
```

*Why one statement?* A single statement is **all-or-nothing**: either the booking and the counter both change, or neither does.

*Why `s.seats_booked + n.seats`?* If a program reads the number, adds to it, and writes the result back, two interleaved programs can overwrite each other (a race condition). With this form under PostgreSQL's default settings, a second booking of the same session waits for the first to finish and then adds to the new value.

**Step 5. Test the guard.** Session 12 is full. Try to give Ana one seat in it:

```sql
WITH new_booking AS (
  INSERT INTO bookings VALUES (1, 12, 1, 5500)
  RETURNING session_id, seats
)
UPDATE sessions AS s
SET seats_booked = s.seats_booked + n.seats
FROM new_booking AS n
WHERE s.session_id = n.session_id;
-- ERROR: new row for relation "sessions" violates check constraint "seats_fit"
```

The booking row is not kept either.

**Step 6. Audit the copy.** This query lists every session whose stored value disagrees with the source. Zero rows means they agree.

```sql
SELECT s.session_id, s.seats_booked,
       COALESCE(SUM(b.seats), 0) AS recomputed
FROM sessions s
LEFT JOIN bookings b ON b.session_id = s.session_id
GROUP BY s.session_id
HAVING s.seats_booked <> COALESCE(SUM(b.seats), 0);
```

#### What you have taken on

The redundancy and anomalies you studied earlier are back, by choice. Insert a booking with a plain `INSERT` and the counter is silently wrong: an **update anomaly**. The `CHECK` cannot notice, because it tests the stored number and never looks at `bookings`.

| Write to `bookings` | Upkeep required on `sessions` |
| --- | --- |
| New booking | Add its seats |
| Cancellation | Subtract its seats |
| Change of seat count | Add (new − old) |
| Move to another session | Subtract from the old one, add to the new one |

There is one more cost: bookings for the same session now take turns updating one row. Before, they only added separate booking rows.

**Surprise worth noticing:** `sessions` still passes BCNF, since `session_id` determines `seats_booked`. Normal forms examine dependencies *within one table*. They do not detect that a column can be recomputed from *another* table.

#### Misconception repair: "Normalized schemas are too slow for real systems"

This treats slowness as a property of the design. It is a property of a particular query, on particular data, run in a particular way.

In the example, the normalized read needs about 50 booking rows for one session, which is a small job. How the database *finds* those rows without examining all 100,000 matters a great deal, and the coming chapters cover it. There are remedies for a slow read that store no second copy of a business fact.

The defensible order is: **normalize, measure, then denormalize one specific read if it is still too slow**. The assumed figures above show how to argue the case. They do not prove that this school needs the counter.

#### Worked Example 2: a materialized view

The owner wants revenue per class on a dashboard, and figures from last night are good enough.

```sql
CREATE MATERIALIZED VIEW class_revenue AS
SELECT c.class_id, c.title,
       COALESCE(SUM(b.seats * b.price_cents_per_seat), 0) AS revenue_cents
FROM classes c
LEFT JOIN sessions s ON s.class_id = c.class_id
LEFT JOIN bookings b ON b.session_id = s.session_id
GROUP BY c.class_id, c.title;

SELECT * FROM class_revenue ORDER BY class_id;
-- Fresh Pasta 30500, Sourdough 22000
```

Hand check for pasta: (2 × 4000) + (3 × 4500) + (2 × 4500) = 30500.

Now Ben books one seat in session 11. Run the Step 4 statement with `VALUES (2, 11, 1, 4500)`, then read again. Finally run:

```sql
REFRESH MATERIALIZED VIEW class_revenue;
```

| Moment | Counter for session 11 | Pasta revenue in the view | Pasta revenue recomputed |
| --- | --- | --- | --- |
| After `CREATE` | 2 | 30500 | 30500 |
| After Ben books | 3 | **30500 (stale)** | 35000 |
| After `REFRESH` | 3 | 35000 | 35000 |

```mermaid
flowchart LR
    W["Your booking statement"] --> B[("bookings: source facts")]
    W -->|"same statement updates it"| C["sessions.seats_booked"]
    B -->|"read only when REFRESH runs"| M["class_revenue materialized view"]
```

#### Misconception repair: "A materialized view updates itself"

The middle row of the trace disproves it. In PostgreSQL the view stays as it was until someone runs `REFRESH`, which reruns the whole stored query. If you want it refreshed nightly, you must arrange for something to run that command nightly.

Contrast this with a plain **view** (`CREATE VIEW`), which saves only the query and runs it on each read. A plain view is not stale, but it does not save the work either.

|  | Counter column | Materialized view |
| --- | --- | --- |
| Who does the upkeep | Every statement that changes bookings | `REFRESH` |
| Freshness | Current, if no write path skips upkeep | As of the last refresh |
| Cost of upkeep | A little on every write | The whole query on every refresh |
| Typical failure | A forgotten write path | Readers trusting old numbers |

A plain `REFRESH` also makes readers of that view wait while it runs.

#### Faded Practice A: keep the counter true on cancellation

> [!question] Fill the four blanks  
> Ana cancels her booking in session 10.
>
> 
>
```sql
WITH gone AS (
  DELETE FROM bookings WHERE member_id = 1 AND session_id = 10
  RETURNING ______
)
UPDATE sessions AS s
SET seats_booked = ______
FROM ______ AS g
WHERE ______;
```
>
> Then predict: session 10's counter, the pasta revenue in `class_revenue`, and what happens if the statement is run a second time.

> [!check]- Answer & Why
>
> 
>
```sql
WITH gone AS (
  DELETE FROM bookings WHERE member_id = 1 AND session_id = 10
  RETURNING session_id, seats
)
UPDATE sessions AS s
SET seats_booked = s.seats_booked - g.seats
FROM gone AS g
WHERE s.session_id = g.session_id;
```
>
> - The counter goes from 5 to **3**, because the subtraction uses the seats from the row actually deleted.
> - The view still shows **35000** until refreshed. The recomputed value is 35000 − 8000 = 27000.
> - A second run changes **nothing**. No row is deleted, so `gone` is empty and `UPDATE` has nothing to match. Subtracting a typed-in `2` would have subtracted twice.

#### Faded Practice B: extend the design

> [!question] Declare the missing tables  
> A new rule arrives: "Each session is taught by one or more instructors. Instructors have a name and a unique email. For each session, record whether the instructor is lead or assistant."
>
> You are given the first table. Declare the second, and say which part of the rule your constraints do **not** enforce.
>
> 
>
```sql
CREATE TABLE instructors (
  instructor_id integer PRIMARY KEY,
  email text NOT NULL UNIQUE,
  name  text NOT NULL
);
```

> [!check]- Answer & Why
>
> 
>
```sql
CREATE TABLE teaching (
  session_id    integer NOT NULL REFERENCES sessions,
  instructor_id integer NOT NULL REFERENCES instructors,
  role          text NOT NULL CHECK (role IN ('lead', 'assistant')),
  PRIMARY KEY (session_id, instructor_id)
);
```
>
> - Sessions and instructors are M:N, so they need a junction table.
> - `role` depends on the *pair*: one person can lead one session and assist at another.
> - "**At least one** instructor" is not enforced. These constraints accept a session with no `teaching` rows.

---

### Exit Check (Production & Transfer)

Answer both without scrolling up, writing your answer before opening the key.

> [!question] 1. Explain the causes  
> (a) Why can `sessions` pass BCNF and still hold redundant data?
>
> (b) What does `CHECK (seats_booked <= capacity)` guarantee, and what does it not?
>
> (c) After one successful booking, why can the counter be current while the materialized view is not?

> [!check]- Answer & Why  
> **(a)** BCNF judges the dependencies among one table's columns. `seats_booked` depends properly on the key `session_id`, but its value can also be recomputed from `bookings`, which is a redundancy across tables.
>
> **(b)** It guarantees that the *stored number* does not exceed capacity. It does not guarantee that the number matches the bookings. A write that skips upkeep can oversell the session while the check still passes.
>
> **(c)** The booking statement explicitly updates the counter. Nothing in that statement refreshes the view, and PostgreSQL does not do it for you.

> [!question] 2. A fresh story
>
> - Donors have a name and a unique email.
> - Campaigns have a unique title and a goal amount.
> - A donor may pledge to a campaign any number of times. Each pledge is a positive amount. Pledges can be withdrawn (deleted) but never edited.
> - Campaigns may exceed their goals.
> - **Read A:** every campaign page view shows the total pledged, and it must include a new pledge immediately.
> - **Read B:** staff read total pledged per donor once every Monday.
>
> Produce:
>
> 1. The normalized tables with constraints.
> 2. The query for Read B, including donors who have never pledged.
> 3. One denormalization: the read it speeds, the writes it burdens, and the upkeep statement for a withdrawal.
> 4. Your decision on whether Read B needs a materialized view.
>
> Hand test: pledge 2500, then 4000, to one campaign, then withdraw the first. What total should be stored?

> [!check]- Answer & Why  
> **1. Tables**
>
> 
>
```sql
CREATE TABLE donors (
  donor_id integer PRIMARY KEY,
  email text NOT NULL UNIQUE,
  name  text NOT NULL
);
CREATE TABLE campaigns (
  campaign_id integer PRIMARY KEY,
  title text NOT NULL UNIQUE,
  goal_cents bigint NOT NULL CHECK (goal_cents > 0)
);
CREATE TABLE pledges (
  pledge_id   integer PRIMARY KEY,
  donor_id    integer NOT NULL REFERENCES donors,
  campaign_id integer NOT NULL REFERENCES campaigns,
  amount_cents integer NOT NULL CHECK (amount_cents > 0)
);
```
>
> `pledges` needs its own key because `(donor_id, campaign_id)` may repeat. (`bigint` is a whole-number type with a larger range.)
>
> **2. Read B**
>
> 
>
```sql
SELECT d.donor_id, d.name,
       COALESCE(SUM(p.amount_cents), 0) AS total_cents
FROM donors d
LEFT JOIN pledges p ON p.donor_id = d.donor_id
GROUP BY d.donor_id, d.name;
```
>
> **3. Denormalize for Read A.** It is frequent and must be current.
>
> 
>
```sql
ALTER TABLE campaigns ADD COLUMN pledged_cents bigint
  NOT NULL DEFAULT 0 CHECK (pledged_cents >= 0);
```
>
> If pledges already exist, fill the column from them before relying on it. Every new pledge and every withdrawal must now update it, and pledges to the same campaign take turns on that row.
>
> 
>
```sql
WITH gone AS (
  DELETE FROM pledges WHERE pledge_id = 1
  RETURNING campaign_id, amount_cents
)
UPDATE campaigns AS c
SET pledged_cents = c.pledged_cents - g.amount_cents
FROM gone AS g
WHERE c.campaign_id = g.campaign_id;
```
>
> Do not add a check that limits the total to the goal, because the story allows exceeding it.
>
> **4. Read B:** start with the plain query. A weekly read gives little reason to store a copy. A materialized view becomes reasonable if the query is measured to be too slow and "as of the last refresh" is acceptable.
>
> **Hand test:** 2500 + 4000 − 2500 = **4000**.

---

### Retention Anchors

**Core primitives**

- **Source fact:** stored once, in the table whose key determines it.
- **Denormalization:** a deliberate extra copy or derived value.
- **Derived data upkeep:** the work that keeps that copy in agreement with its source.
- **Materialized view:** a stored query result, renewed by `REFRESH`.

**Causal edges**

- Stored derived value → cheaper read → more work and more risk on writes.
- A write path that skips upkeep → source and copy disagree.
- Base tables change without a `REFRESH` → the materialized view is stale.

**Boundary conditions**

- A counter suits values that can be adjusted by addition and subtraction, such as counts and sums.
- A counter is trustworthy only if *every* write path maintains it, including hand-typed fixes.
- A materialized view suits reads that tolerate old data.
- A historical value, such as an agreed price, is a source fact and not a redundant copy.
- BCNF does not detect redundancy that spans tables.

**The five-line defense** for any denormalization:

1. Which read does it speed, and how often does that read happen?
2. Which writes does it burden?
3. Who performs the upkeep?
4. How stale may the value be?
5. Which query detects disagreement?

Next, you go beneath the tables to see how a row is stored as bytes, which is where the real cost of a read begins.
