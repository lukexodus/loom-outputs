## Changing Data Inside Transactions

### Advance Organizer

So far you have *read* data: `SELECT` and `WHERE` pick rows, and aggregates such as `SUM` summarize them. Now you will *change* data, in the shop's live database that records sales as they happen. Engineers often call this an **OLTP** (online transaction processing) database. Reports and machine-learning models read from it, so a half-recorded sale can become a wrong number somewhere else.

The behaviour described here is **PostgreSQL** with its standard settings. A **statement** is one SQL command. A **session** is one open working conversation with the database, so two separate query tabs can be two sessions.

Our shop has three tables:

**`orders`** (primary key: `order_id`)

| order_id | customer | total |
| --- | --- | --- |
| 101 | Ana | 300 |

**`order_items`** (primary key: `item_id`; `order_id` is a foreign key to `orders`)

| item_id | order_id | product | amount |
| --- | --- | --- | --- |
| 1 | 101 | mug | 300 |

**`stock`** (primary key: `product`)

| product | units |
| --- | --- |
| mug | 10 |
| lamp | 5 |

> [!question] Entry Prediction  
> Session A announces that it is starting a group of changes that belong together. It adds order 102, worth 1100, but has **not yet confirmed** the group.
>
> 1. Session B now asks for `SUM(total)` from `orders`. Is the answer 300 or 1400?
> 2. Session A's computer then loses power. Once the database notices, what is the sum?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **300.** Session A's change is not confirmed, so B is not shown it.
> 2. **300.** An unconfirmed group never takes effect. The database discards it when it finds that the session is gone. Until then, B still cannot see it.

### Concrete-to-Abstract Model

#### Three ways to change rows

```sql
-- INSERT adds a new row
INSERT INTO orders (order_id, customer, total)
VALUES (102, 'Ben', 1100);

-- UPDATE changes rows that already exist
UPDATE stock SET units = units - 1
WHERE product = 'lamp';

-- DELETE removes rows
DELETE FROM order_items
WHERE item_id = 1;
```

These are separate illustrations, so assume the tables are back to their starting state afterwards.

`WHERE` chooses the targets, just as it does in `SELECT`. Two cases deserve care:

- An `UPDATE` or `DELETE` with **no** `WHERE` affects every row.
- One whose `WHERE` matches **no** rows is not an error. The database reports `UPDATE 0` or `DELETE 0` and carries on.

#### The incident: one sale, half recorded

Ben buys one lamp (500) and two mugs (600). Recording this takes several statements: add the order, add its items, then reduce the stock.

Unless you say otherwise, PostgreSQL makes each statement permanent as soon as it succeeds. This is called **autocommit**.

Suppose the program recording the sale dies right after the first statement. Order 102 exists, but it has no items and the stock is unchanged.

| Report | Calculation | Result |
| --- | --- | --- |
| Revenue from `orders` | 300 + 1100 | 1400 |
| Revenue from `order_items` | 300 | 300 |

Someone then records the whole sale again as order 103. Now `orders` shows 2500 while `order_items` shows 1400. One sale has been counted twice in one report.

#### Drawing a boundary around the sale

A **transaction** is a group of statements that the database treats as one unit of change.

- `BEGIN` opens the transaction.
- `COMMIT` confirms it, so all its changes take effect.
- `ROLLBACK` cancels it, so none of its changes take effect.

```mermaid
sequenceDiagram
    participant A as Session A (records the sale)
    participant DB as Database
    participant B as Session B (dashboard)
    A->>DB: BEGIN
    A->>DB: INSERT order 102
    B->>DB: SELECT SUM(total)
    DB-->>B: 300
    A->>DB: INSERT 2 items, UPDATE stock
    B->>DB: SELECT SUM(total)
    DB-->>B: 300
    A->>DB: COMMIT
    B->>DB: SELECT SUM(total)
    DB-->>B: 1400
```

#### The invariant

**Atomicity** means that all of a transaction's changes take effect, or none of them do.

A matching visibility rule answers "who sees what":

- **Your own session** sees its changes immediately, even before `COMMIT`.
- **Other sessions** see them only after `COMMIT` succeeds.

```mermaid
flowchart LR
    S["Last committed data"] -->|BEGIN| O["Open transaction<br/>changes private to this session"]
    O -->|"COMMIT succeeds"| C["All changes take effect"]
    O -->|"ROLLBACK, error or crash"| R["No changes take effect"]
```

**Why this works:** PostgreSQL does not simply overwrite a row. An `UPDATE` writes a new version and keeps the old one, and a `DELETE` marks a version as removed. Other sessions ignore these new versions and marks until the transaction is recorded as committed. If that record is never made, the old data remains the valid data. Other databases use different machinery to provide atomicity.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one sale seen from two sessions

```sql
BEGIN;

INSERT INTO orders (order_id, customer, total)
VALUES (102, 'Ben', 1100);

INSERT INTO order_items (item_id, order_id, product, amount)
VALUES (2, 102, 'lamp', 500),
       (3, 102, 'mug', 600);

UPDATE stock SET units = units - 1 WHERE product = 'lamp';
UPDATE stock SET units = units - 2 WHERE product = 'mug';

COMMIT;
```

| After A runs | A sees: revenue, lamps, mugs | B sees: revenue, lamps, mugs | Why |
| --- | --- | --- | --- |
| `BEGIN` | 300, 5, 10 | 300, 5, 10 | Nothing has changed yet |
| Order insert | 1400, 5, 10 | 300, 5, 10 | The order is private to A |
| Item inserts | 1400, 5, 10 | 300, 5, 10 | The items are private too |
| Both updates | 1400, 4, 8 | 300, 5, 10 | A reads its new row versions |
| `COMMIT` | 1400, 4, 8 | 1400, 4, 8 | All changes appear together |

Here "revenue" means `SUM(total)` from `orders`.

The order goes in before its items because the foreign key rejects an item that points to a missing order. If A had typed `ROLLBACK` instead of `COMMIT`, both sessions would see **300, 5, 10**.

**B can read, but changing the same row is different.** If B tries to update the lamp row while A's change is unconfirmed, B **waits** until A commits or rolls back. A transaction left open for a long time can therefore stall other people's writes, so keep transactions short.

#### When a statement fails

Imagine that the item insert had reused `item_id` 1. The primary key rejects it. PostgreSQL then marks the whole transaction as failed and refuses further statements in it. Even if you type `COMMIT`, it replies `ROLLBACK`, and order 102 is not saved.

Database products differ here. MySQL, for example, usually cancels only the failed statement and leaves the transaction open. There you must issue `ROLLBACK` yourself.

#### Faded practice: cancel Ben's order

Start after the sale above has committed. Complete the two missing statements and the prediction.

> [!question] Faded Example
>
> 
>
```sql
BEGIN;
DELETE FROM order_items WHERE order_id = 102;
-- Blank 1: remove the order itself
UPDATE stock SET units = units + 1 WHERE product = 'lamp';
-- Blank 2: return the mugs to stock
-- Blank 3: what revenue does Session B see right now?
COMMIT;
```
>
> After `COMMIT`, what are the revenue, lamp count and mug count?

> [!check]- Answer & Why  
> **Blank 1:** `DELETE FROM orders WHERE order_id = 102;`  
> The items go first because the foreign key here does not allow removing an order while items still point to it.
>
> **Blank 2:** `UPDATE stock SET units = units + 2 WHERE product = 'mug';`  
> Ben's order held two mugs.
>
> **Blank 3:** **1400.** A's deletion is not yet committed, so B still sees order 102.
>
> **After `COMMIT`:** revenue 300, lamps 5, mugs 10.
>
> Notice that a later `SELECT` finds no row for order 102. The current tables cannot tell you whether it was cancelled or never existed. A process that copies data by looking for changed rows has the same blind spot: a removed row is not there to be found.

#### Misconception repair

**"Other sessions see each statement as soon as it runs."**  
This feels true because *you* see your own changes at once, and under autocommit others do too. Inside `BEGIN ... COMMIT`, however, B reads 300 at every intermediate step. Some other database products have settings that expose unconfirmed changes, but PostgreSQL does not.

**"A crash in the middle leaves half the changes behind."**  
Inside one uncommitted transaction, it does not. The half-finished work is never recorded as committed, so it never takes effect. Half a sale *can* remain if each statement was committed separately, as in the incident above.

**Atomic does not mean correct.** Suppose you write `UPDATE orders SET total = 0;` and commit it. Every total is wiped, atomically. The number of rows is unchanged, so a check that only counts rows would pass while the revenue is badly wrong.

### Exit Check (Production & Transfer)

> [!question] Exit Check: moving reward points  
> Maya's wallet holds 200 points and Leo's holds 50. `transfers` has `transfer_id` as its primary key and is currently empty.
>
> 
>
```sql
BEGIN;
UPDATE wallets SET balance = balance - 80 WHERE owner = 'Maya';
UPDATE wallets SET balance = balance + 80 WHERE owner = 'Leo';
INSERT INTO transfers (transfer_id, from_owner, to_owner, amount)
VALUES (7, 'Maya', 'Leo', 80);
COMMIT;
```
>
> 1. Between the two updates, another session runs `SELECT SUM(balance) FROM wallets`. What does it get, and why?
> 2. Your screen freezes just after you send `COMMIT`. What could have happened, and what should you check?
> 3. Now remove `BEGIN` and `COMMIT`, and run the three statements twice under autocommit. What are the balances? Would a check of total points or wallet row count catch the problem?

> [!check]- Answer & Why
>
> 1. **250.** The other session sees only committed data, so it reads Maya as 200 and Leo as 50. It never sees the in-between total of 170.
> 2. The transfer either committed completely or has not taken effect. A lost reply does not tell you which. Look for `transfer_id` 7 in `transfers`. If it is there, do not repeat the transfer. If it is absent, repeating the **same transaction with the same ID** is safe in PostgreSQL: should the first attempt commit after all, the primary key rejects the second insert and the second transaction's point changes are cancelled with it.
> 3. The first run gives Maya 120 and Leo 130. In the second run, both updates commit before the insert fails, giving **Maya 40 and Leo 210**. The total is still 250 and there are still two wallets, so neither check catches it. Comparing balances with the transfer record would: one transfer of 80 should leave Maya with 120.
>
> The primary key protects the balances only when the insert and both updates share one transaction.

### Retention Anchors

**Core primitives**

- `INSERT` adds rows, `UPDATE` changes them and `DELETE` removes them.
- `BEGIN` opens a transaction, `COMMIT` confirms it and `ROLLBACK` cancels it.
- **Atomicity:** all the changes take effect, or none do.

**Causal edges**

- Uncommitted change → visible to its own session, hidden from others.
- Successful `COMMIT` → all changes become visible together.
- Crash before commit → no changes take effect.
- Autocommit plus a failure midway → earlier statements stay.
- Fixed ID under a primary key, inside the transaction → a repeat cannot apply the changes twice.

**Boundary conditions**

- Each `SELECT` sees data committed before that statement began. Two separate `SELECT`s can therefore fall on opposite sides of a commit. In the wallet case, reading Maya before it (200) and Leo after it (130) suggests 330 points.
- Atomicity covers one transaction, not a series of separately committed ones.
- A committed transaction can still contain wrong values.
- `UPDATE 0` is not an error, so check how many rows you changed.
