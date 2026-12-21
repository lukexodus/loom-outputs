## Row Versions: xmin, xmax and ctid

### Advance Organizer

**Goal.** After any mix of inserts, updates, deletes, row locks and rollbacks, you can draw every physical copy of every row on a page, with its stamps, and then check your drawing against the real page.

**What you need from earlier.**

- **ch04.it02, The Slotted Page:** a heap page holds tuples, each reached through a numbered slot (line pointer), and a record id is the pair (page, slot).
- **ch02.it07, Changing Data Safely:** `BEGIN` followed by `ROLLBACK` lets you try a change and then abandon it.
- **ch06.it09, PostgreSQL Recovery and Point-in-Time Restore:** PostgreSQL recovery relies on old row versions plus commit status rather than an undo pass.

**When this applies.** It applies to ordinary PostgreSQL tables (heap tables). This unit looks only after each change has committed or rolled back. What a reader should see while a change is still in progress is the next unit's question.

**Three new terms.**

| Term | Plain meaning |
| --- | --- |
| **Transaction id** (xid) | A number PostgreSQL gives a transaction when it first needs to stamp or change something |
| **xmin and xmax** | Two stamps in each tuple header: xmin is the xid that *created* this copy; xmax is the xid that *deleted, replaced or locked* it (0 means no stamp) |
| **Version chain** | Copies of one logical row, linked from older to newer |

A **tuple version** is one physical copy of a row. A logical row such as "account 1" may have several versions on disk.

Each header also has a pointer field, `t_ctid`, holding a record id. If the version was updated, it points to the replacement. Otherwise it points to itself.

> [!question] Entry Prediction  
> A table holds one row, `(id 1, balance 100)`. You run these:
>
> 1. `UPDATE` the balance to 80 (commits).
> 2. `BEGIN;` `UPDATE` the balance to 0; `ROLLBACK;`
>
> How many versions of the row are physically on the page? Is `xmax` zero on the row that `SELECT` now returns?

> [!check]- Answer & Why  
> **Three versions, and `xmax` is not zero.**
>
> Each `UPDATE` writes a new copy and stamps the copy it replaces. `ROLLBACK` does not remove the new copy or erase the stamp. The balance-80 row is still the correct answer, yet it carries the xid of the rolled-back transaction in `xmax`.

### Conceptual Why: Keep the Old Copy

Suppose an update wrote 80 directly over 100 and the transaction then rolled back. The database would have to fetch 100 from somewhere and put it back.

PostgreSQL instead leaves the old version's user data alone and writes a second version. The stamps record who made each one. The outcome of that transaction (commit or abort) then tells PostgreSQL whether the stamped change took effect. That is why ch06 recovery needs no undo pass: an aborted change can stay on the page and simply not count.

### Worked Example: Four Transactions on One Page

Use your disposable database, connected as a superuser, because the inspection functions require it. `pageinspect` is an add-on shipped with PostgreSQL that shows the raw contents of a page.

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
DROP TABLE IF EXISTS acct;
-- Keep background cleanup from rearranging this practice table
CREATE TABLE acct (id int, balance int) WITH (autovacuum_enabled = false);
```

This is the query for looking at page 0. Run it after each step.

```sql
SELECT lp AS slot, t_xmin, t_xmax, t_ctid, t_data
FROM heap_page_items(get_raw_page('acct', 0))
ORDER BY lp;
```

`t_data` is the row's bytes. The first 4 bytes are `id` and the next 4 are `balance`, lowest byte first. So `64000000` is 100, `50000000` is 80 and `c8000000` is 200.

The xids below (750, 751, …) are **illustrative**. Yours will differ, and may have gaps. Read the pattern, not the numbers. To see the current transaction's id, run `SELECT pg_current_xact_id();` inside a `BEGIN` block.

#### Step 1: Insert (xid 750)

```sql
INSERT INTO acct VALUES (1, 100), (2, 200);
```

| slot | t_xmin | t_xmax | t_ctid | contents |
| --- | --- | --- | --- | --- |
| 1 | 750 | 0 | (0,1) | (1, 100) |
| 2 | 750 | 0 | (0,2) | (2, 200) |

**Why:** one statement outside a `BEGIN` block is one transaction, so both rows get the same xmin. Nothing has replaced them, so xmax is 0 and each points to itself.

#### Step 2: Update (xid 751, commits)

```sql
UPDATE acct SET balance = 80 WHERE id = 1;
```

| slot | t_xmin | t_xmax | t_ctid | contents |
| --- | --- | --- | --- | --- |
| 1 | 750 | **751** | **(0,3)** | (1, 100) |
| 2 | 750 | 0 | (0,2) | (2, 200) |
| **3** | **751** | **0** | **(0,3)** | **(1, 80)** |

**Why:** the old version gets xmax = 751 ("replaced by 751") and a forward pointer to slot 3. The new version takes a new slot with xmin = 751. The bytes for 100 are still there.

**Misconception 1: "UPDATE overwrites the row in place."** Slot 1 disproves it. Its header changed, but its balance did not.

#### Step 3: Delete (xid 752, commits)

```sql
DELETE FROM acct WHERE id = 2;
```

| slot | t_xmin | t_xmax | t_ctid | contents |
| --- | --- | --- | --- | --- |
| 2 | 750 | **752** | (0,2) | (2, 200) |

**Why:** a delete creates no new version. It only stamps xmax. The pointer stays on itself because there is no replacement.

#### Step 4: Update, then roll back (xid 753)

```sql
BEGIN;
UPDATE acct SET balance = 0 WHERE id = 1;
ROLLBACK;
```

| slot | t_xmin | t_xmax | t_ctid | contents | xid outcomes |
| --- | --- | --- | --- | --- | --- |
| 1 | 750 | 751 | (0,3) | (1, 100) | both committed |
| 2 | 750 | 752 | (0,2) | (2, 200) | both committed |
| 3 | 751 | **753** | **(0,4)** | (1, 80) | 751 committed, 753 aborted |
| 4 | **753** | 0 | (0,4) | (1, 0) | creator aborted |

**Why:** the update stamped and copied exactly as in Step 2. `ROLLBACK` recorded that 753 aborted. It did not go back and repair slot 3 or remove slot 4.

Now ask through ordinary SQL. `ctid`, `xmin` and `xmax` are hidden columns, so `SELECT *` omits them and you must name them.

```sql
SELECT ctid, xmin, xmax, * FROM acct;
```

```plaintext
 ctid  | xmin | xmax | id | balance
-------+------+------+----+---------
 (0,3) |  751 |  753 |  1 |      80
```

**Misconception 2: "A non-zero xmax proves the row is deleted."** This row is returned, with xmax = 753. The stamp records an *attempt*, and that attempt aborted.

Note the two similar names:

- **`ctid`** (query column) is the address of the version you are reading.
- **`t_ctid`** (header field) is the forward pointer. Here slot 3's `ctid` is (0,3), but its `t_ctid` still says (0,4).

### The Picture: Version Chains

```mermaid
flowchart LR
  subgraph R1["Logical row id 1: one version chain"]
    direction LR
    s1["slot 1: balance 100<br/>xmin 750, xmax 751<br/>t_ctid (0,3)"]
    s3["slot 3: balance 80<br/>xmin 751, xmax 753<br/>t_ctid (0,4)<br/>RETURNED BY SELECT"]
    s4["slot 4: balance 0<br/>xmin 753, xmax 0<br/>t_ctid (0,4)"]
    s1 -->|"751 committed"| s3
    s3 -->|"753 aborted"| s4
  end
  subgraph R2["Logical row id 2"]
    s2["slot 2: balance 200<br/>xmin 750, xmax 752 committed<br/>t_ctid (0,2)"]
  end
```

The end of a chain is **not** automatically the right version. Here the end (slot 4) was made by an aborted transaction.

### The Drawing Procedure

Keep a page table and, beside it, a list of which xids committed or aborted. Call your transaction's id **T**.

| Operation on the current version | Old version | New slot |
| --- | --- | --- |
| `INSERT` | none | xmin = T, xmax = 0, t_ctid = itself |
| `UPDATE` | xmax = T, t_ctid = new address | xmin = T, xmax = 0, t_ctid = itself |
| `DELETE` | xmax = T, t_ctid = itself | none |
| `SELECT ... FOR UPDATE` | xmax = T, marked **lock only**, t_ctid = itself | none |
| `COMMIT` or `ROLLBACK` | stamps unchanged | none (update your outcome list) |

"Current version" means the one that counts, which is **not** always the last one in the chain. A later writer may overwrite an xmax and t_ctid left by an aborted transaction.

A row lock reuses the xmax field, to say "T holds this row". A separate header flag marks it as a lock, not a deletion.

### Faded Example

Continue from the Step 4 page. Three more transactions run:

```sql
-- xid 754
UPDATE acct SET balance = 70 WHERE id = 1;

-- xid 755
BEGIN;
SELECT * FROM acct WHERE id = 1 FOR UPDATE;
COMMIT;

-- xid 756
BEGIN;
INSERT INTO acct VALUES (3, 500);
ROLLBACK;
```

> [!question] Fill in the blanks  
> Slots 1 and 2 do not change. Fill in every `?`.
>
| slot | t_xmin | t_xmax | t_ctid | contents |
| --- | --- | --- | --- | --- |
| 3 | 751 | ? | ? | (1, 80) |
| 4 | 753 | 0 | (0,4) | (1, 0) |
| 5 | ? | ? | ? | ? |
| 6 | ? | ? | ? | ? |
>
> Then write the output of `SELECT ctid, xmin, xmax, * FROM acct;`.

> [!check]- Answer & Why
>
| slot | t_xmin | t_xmax | t_ctid | contents |
| --- | --- | --- | --- | --- |
| 3 | 751 | **754** | **(0,5)** | (1, 80) |
| 4 | 753 | 0 | (0,4) | (1, 0) |
| 5 | **754** | **755** (lock only) | **(0,5)** | **(1, 70)** |
| 6 | **756** | **0** | **(0,6)** | **(3, 500)** |
>
> - **754** updates slot 3, the current version, not slot 4. It overwrites the aborted stamp 753 and redirects the pointer. Nothing points to slot 4 now.
> - **755** adds no version. It only stamps slot 5.
> - **756** still wrote a tuple, even though it rolled back.
>
> 
>
```plaintext
 ctid  | xmin | xmax | id | balance
-------+------+------+----+---------
 (0,5) |  754 |  755 |  1 |      70
```
>
> Here xmax belongs to a transaction that **committed**, and the row still exists, because 755 only locked it.

To confirm the lock flag on the real page, decode the header's flag bits:

```sql
SELECT lp AS slot, t_xmin, t_xmax, t_ctid,
       'HEAP_XMAX_LOCK_ONLY' = ANY(f.raw_flags) AS lock_only
FROM heap_page_items(get_raw_page('acct', 0)),
     heap_tuple_infomask_flags(t_infomask, t_infomask2) AS f
ORDER BY lp;
```

Only slot 5 should show `lock_only` as true.

### Boundary Conditions & Failure Modes

**`ctid` is an address, not an identity.** An update gives the row a new `ctid`. Space may later be cleaned and a slot reused, and commands that rewrite a table move rows. Use a primary key to identify a row. In the example, `DELETE FROM acct WHERE ctid = '(0,1)'` deletes nothing, because slot 1 holds a replaced version.

**The new version may be on another page.** If page 0 has no room, `t_ctid` might read (1,4). Your query of page 0 will not show that tuple, so inspect page 1 as well.

**"Nothing changed" still writes a version.** `UPDATE acct SET balance = balance` normally creates a new tuple with identical contents.

**xmax is not always a single transaction id.** When several transactions share row locks on one version, xmax can hold a group id standing for all of them (a *multixact*). Check the header flags before reading it as an xid.

**Xids are not timestamps.** An id is assigned when a transaction first needs one, not when it commits. A smaller xid can commit after a larger one.

**Old versions are not permanent history.** PostgreSQL can reclaim versions that are no longer needed, which a later unit covers. Do not treat them as a backup. Recovering past states is the job of ch06.it09's base backup plus WAL replay.

**Other engines differ.** InnoDB (MySQL's usual storage engine) generally updates the current record where it sits and keeps the information needed to rebuild older versions in separate **undo logs**. The drawing procedure above does not describe InnoDB.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: draw the page  
> Start with an empty table `item(id int, qty int)`.
>
> 
>
```sql
-- xid 900
INSERT INTO item VALUES (7, 10);

-- xid 901
BEGIN; DELETE FROM item WHERE id = 7; ROLLBACK;

-- xid 902
BEGIN;
UPDATE item SET qty = qty + 5 WHERE id = 7;
UPDATE item SET qty = qty + 5 WHERE id = 7;
COMMIT;

-- xid 903
BEGIN; UPDATE item SET qty = 99 WHERE id = 7; ROLLBACK;
```
>
> Draw every slot with xmin, xmax, t_ctid and qty. Then say what `SELECT ctid, xmin, xmax, qty FROM item;` returns. Check your answer with `pageinspect`.

> [!check]- Answer & Why
>
| slot | t_xmin | t_xmax | t_ctid | qty |
| --- | --- | --- | --- | --- |
| 1 | 900 | 902 | (0,2) | 10 |
| 2 | 902 | 902 | (0,3) | 15 |
| 3 | 902 | 903 | (0,4) | 20 |
| 4 | 903 | 0 | (0,4) | 99 |
>
> `SELECT` returns **(0,3), xmin 902, xmax 903, qty 20**.
>
> - 901's stamp on slot 1 was overwritten by 902.
> - Each `UPDATE` writes its own version, even inside one transaction. Slot 2 was created and replaced by 902, so xmin = xmax.
> - 903 aborted, so slot 3 still counts despite its xmax and forward pointer.

> [!question] Transfer: the empty table that takes up space  
> A load fails on its final row:
>
> 
>
```sql
CREATE TABLE stock (id int, qty int CHECK (qty >= 0))
  WITH (autovacuum_enabled = false);

INSERT INTO stock
SELECT g, CASE WHEN g = 100000 THEN -1 ELSE 1 END
FROM generate_series(1, 100000) AS g;
```
>
> `SELECT count(*) FROM stock;` returns 0. What does `SELECT pg_relation_size('stock');` show, roughly, and why? What are the stamps on the stored tuples? Assume 226 of these tuples fit on one 8 KiB page.

> [!check]- Answer & Why  
> **About 3.5 MiB.** The first 99,999 rows were written to pages before the last row broke the constraint.
>
> $$
> \left\lceil \frac{99{,}999}{226} \right\rceil = 443 \text{ pages}, \qquad 443 \times 8192 = 3{,}629{,}056 \text{ bytes}
> $$
>
> Every stored tuple has the same xmin (the failed statement's xid), xmax = 0, and a `t_ctid` pointing to itself. So xmax = 0 does **not** prove a version counts either: here the creator aborted. Always consider both stamps and the outcomes of their transactions.

### Retention Anchors

**Decision triggers**

- See an `UPDATE`: stamp the old version, add a new one, link them.
- See a `DELETE`: stamp only.
- See `FOR UPDATE`: stamp only, marked lock only.
- See `ROLLBACK`: erase nothing, and record "aborted".

**Invariants**

- xmin answers "who created this copy?"
- xmax answers "who put a delete, replace or lock mark on it?"
- A stamp alone never tells you the outcome.

**Error traps**

| Trap | Correction |
| --- | --- |
| "UPDATE overwrites" | In PostgreSQL it writes a new version and keeps the old one for now |
| "xmax ≠ 0 means deleted" | It may be an aborted change or only a lock |
| "xmax = 0 means the row is good" | Its creator may have aborted |
| "The end of the chain is current" | The last link may come from an aborted update |
| "ctid identifies my row" | It identifies one version's location |
