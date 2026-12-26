## From Incidents to Pipeline Invariants

### Advance Organizer

You have watched one pipeline fail three ways. The **source** is a shop's transactional (OLTP) database, and the **sink** is the warehouse copy that dashboards and ML features read.

| Earlier unit | One-sentence refresher |
| --- | --- |
| The Poller That Stalled Checkout | The extract job held locks long enough that customers' checkout writes had to wait. |
| Deleted at the Source, Alive in the Warehouse | A hard delete left no row for the `updated_at` poller to find, so the sink kept a ghost row. |
| The Commit That Landed Behind the Cursor | A change was timestamped early but committed late, after the cursor had passed it, so the poller skipped it. |
| Joins and the Row-Multiplication Trap | Joining one row to many matching rows repeats the one row. |

In each story, someone had to notice that something was wrong. This unit turns "something looks off" into statements you can test with SQL, so that the pipeline is judged by evidence.

> [!question] Entry Prediction  
> The source has 5 orders and the sink has 5 rows. Adding up the order totals gives 2,070 on both sides. What can you conclude?
>
> A. The sink matches the source.  
> B. The sink has the right orders, though some details might differ.  
> C. Neither of these follows.

> [!check]- Answer & Why  
> **C.** A count and a sum each squeeze a whole table into one number, and very different tables can produce the same number. A missing order can be offset by a ghost row or a repeated row. Below you will see a sink that passes both checks and has four separate defects.

### Concrete-to-Abstract Model

#### The grounded case

Here are the source and the sink after a few days of polling.

| Source `order_id` | status | total |  | Sink `order_id` | status | total |
| --- | --- | --- | --- | --- | --- | --- |
| 101 | paid | 500 |  | 101 | paid | 500 |
| 102 | shipped | 250 |  | 102 | **paid** | 250 |
| 103 | paid | 900 |  | 104 | paid | 120 |
| 104 | paid | 120 |  | **104** | paid | 120 |
| 105 | paid | 300 |  | **106** | paid | 1080 |

Each difference has its own cause:

- **103 and 105 are absent.** One slow import transaction inserted both and committed behind the cursor.
- **102 is out of date.** Its change to `shipped` also committed late.
- **104 appears twice.** The load step joined orders to payments, and order 104 was paid in two parts.
- **106 should not exist.** It was hard-deleted at the source.

The numbers were chosen so that the totals agree. The point is that nothing prevents such an agreement.

```mermaid
flowchart LR
    S["Source orders"] -->|"poll on updated_at"| E["Extract job"]
    E -->|"join to payments, load"| W["Sink: warehouse copy"]
    C1["Hard delete is never polled"] -.->|"extra key 106"| W
    C2["Late commit lands behind cursor"] -.->|"missing 103, 105 and stale 102"| W
    C3["One-to-many join fan-out"] -.->|"repeated key 104"| W
```

#### Compare the keys, not the totals

A primary key names *which* order a row is about. So collect the set of keys on each side and compare the two sets. This is **key-set reconciliation** ("reconcile" means to check two records against each other).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 325" role="img" aria-label="Key-set reconciliation of source and sink keys" font-family="sans-serif">  
 <title>Key-set reconciliation (svg_diagram)</title>  
 <text x="320" y="20" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Key-set reconciliation (svg_diagram)</text>  
 <circle cx="250" cy="165" r="115" fill="`#3b82f6`" fill-opacity="0.15" stroke="`#3b82f6`" stroke-width="2" />  
 <circle cx="390" cy="165" r="115" fill="`#f59e0b`" fill-opacity="0.15" stroke="`#f59e0b`" stroke-width="2" />  
 <text x="170" y="45" text-anchor="middle" font-size="14" fill="currentColor">Source keys S</text>  
 <text x="470" y="45" text-anchor="middle" font-size="14" fill="currentColor">Sink keys C</text>  
 <text x="200" y="155" text-anchor="middle" font-size="14" font-weight="bold" fill="currentColor">MISSING</text>  
 <text x="200" y="180" text-anchor="middle" font-size="14" fill="currentColor">103, 105</text>  
 <text x="320" y="155" text-anchor="middle" font-size="13" font-weight="bold" fill="currentColor">IN BOTH</text>  
 <text x="320" y="180" text-anchor="middle" font-size="13" fill="currentColor">101 102 104</text>  
 <text x="442" y="155" text-anchor="middle" font-size="14" font-weight="bold" fill="currentColor">EXTRA</text>  
 <text x="442" y="180" text-anchor="middle" font-size="14" fill="currentColor">106</text>  
 <text x="320" y="305" text-anchor="middle" font-size="13" fill="currentColor">Inside "IN BOTH": 104 is stored twice, and 102 holds an old value</text>  
</svg>

#### The abstraction: pipeline invariants

An **invariant** is something that must stay true no matter how events unfold. A **pipeline invariant** is such a statement about a pipeline: it must hold whether rows were deleted, transactions ran slowly or jobs overlapped. A useful form is a query that **returns no rows when the invariant holds**.

| Invariant | Plain statement | What breaks it |
| --- | --- | --- |
| **Completeness** | Every source key is in the sink. | Missing keys |
| **Uniqueness** | No key is in the sink more than once. | Repeated keys |
| **Convergence to source state** | Once the pipeline catches up, the sink shows what the source shows. | Extra keys, stale values |

Completeness and uniqueness together mean that each source key appears **exactly one time**. Convergence is stronger: it also demands that deleted rows disappear and that values agree. A missing row technically breaks convergence too, but report it as a completeness failure because that name says more.

The poller that stalled checkout breaks **none** of these three. Its sink could be perfect. It broke a different kind of invariant, one that protects the source: *extracting data must not make checkout writes wait noticeably*. Comparing keys cannot detect that. You detect it by watching for blocked writers on the source.

#### The source keeps moving

An order placed a second ago is not in the sink yet, and that is ordinary delay. Two habits separate delay from defects:

1. **Use a cut-off.** Judge only rows with `created_at` earlier than a chosen UTC instant, giving the half-open range "everything before the cut-off". Set it further back than your longest transaction, because `created_at` is also assigned before commit.
2. **Recheck.** A recent update or delete may still be on its way. Run the comparison again after the next pipeline run, and investigate what persists.

The source and sink are usually separate databases. So first load the source keys, plus the columns you want to compare, into a check table beside the sink. Read them with small indexed batches and keyset pagination, so that your check does not stall checkout.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: diagnose the orders sink

Save this as `check.py` and run it from a terminal. `CREATE TABLE` makes an empty table, and `":memory:"` makes a throwaway database. All orders here are older than the cut-off.

```python
import sqlite3

db = sqlite3.connect(":memory:")
cur = db.cursor()
cur.execute("CREATE TABLE src_orders (order_id INTEGER, status TEXT, total INTEGER)")
cur.execute("CREATE TABLE wh_orders (order_id INTEGER, status TEXT, total INTEGER)")

source = [(101, "paid", 500), (102, "shipped", 250), (103, "paid", 900),
          (104, "paid", 120), (105, "paid", 300)]
sink = [(101, "paid", 500), (102, "paid", 250), (104, "paid", 120),
        (104, "paid", 120), (106, "paid", 1080)]

cur.executemany("INSERT INTO src_orders VALUES (?, ?, ?)", source)
cur.executemany("INSERT INTO wh_orders VALUES (?, ?, ?)", sink)

def show(sql):
    cur.execute(sql)
    print(cur.fetchall())

show("SELECT COUNT(*), SUM(total) FROM src_orders")  # [(5, 2070)]
show("SELECT COUNT(*), SUM(total) FROM wh_orders")   # [(5, 2070)]
```

The sink check table has no primary key rule, so it accepted 104 twice. To try each query below, add `show("""...""")` with the query between the triple quotes.

**Step 1: missing keys.**

```sql
SELECT s.order_id
FROM src_orders AS s
LEFT JOIN wh_orders AS w ON w.order_id = s.order_id
WHERE w.order_id IS NULL
ORDER BY s.order_id;
-- 103, 105
```

*Why:* the question is about source rows, so the source goes on the left, where every row survives the join. A source row with no partner gets `NULL` (an empty marker) in the sink columns, and `IS NULL` keeps only those rows.

**Step 2: extra keys.**

```sql
SELECT DISTINCT w.order_id
FROM wh_orders AS w
LEFT JOIN src_orders AS s ON s.order_id = w.order_id
WHERE s.order_id IS NULL;
-- 106
```

*Why:* this is the mirror question, so the two tables swap places. `DISTINCT` removes repeated result lines, so a ghost stored twice is listed once.

**Step 3: repeated keys.**

```sql
SELECT order_id, COUNT(*) AS copies
FROM wh_orders
GROUP BY order_id
HAVING COUNT(*) > 1;
-- (104, 2)
```

*Why:* grouping makes one pile per key. `HAVING` filters whole groups, much as `WHERE` filters single rows. The source is not needed, because repetition is visible in the sink alone.

**Step 4: values on shared keys.**

```sql
SELECT DISTINCT s.order_id, s.status AS source_status, w.status AS sink_status
FROM src_orders AS s
JOIN wh_orders AS w ON w.order_id = s.order_id
WHERE s.status <> w.status OR s.total <> w.total;
-- (102, 'shipped', 'paid')
```

*Why:* steps 1 to 3 look only at keys, and order 102 has the right key. `<>` means "not equal". These columns are always filled here. If a column can be `NULL`, `<>` will overlook differences involving it; PostgreSQL offers `IS DISTINCT FROM` for that case.

**Step 5: name the violations.**

| Evidence | Invariant violated |
| --- | --- |
| 103, 105 missing | Completeness |
| 104 stored twice | Uniqueness |
| 106 extra | Convergence to source state |
| 102 stale | Convergence to source state |

#### Faded practice: payments

The source `src_payments` holds keys **11, 12, 13, 14**. The sink `wh_payments` holds rows with keys **11, 13, 13, 13, 15**.

> [!question] Fill the blanks, predict each result and name each violation
>
> 
>
```sql
-- A: missing
SELECT s.payment_id
FROM src_payments AS s
LEFT JOIN wh_payments AS w ON w.payment_id = s.payment_id
WHERE ________;

-- B: extra
SELECT DISTINCT w.payment_id
FROM ________ AS w
LEFT JOIN ________ AS s ON s.payment_id = w.payment_id
WHERE ________;

-- C: repeated
SELECT payment_id, COUNT(*)
FROM wh_payments
GROUP BY ________
HAVING ________;
```
>
> Then explain what a row-count check would report.

> [!check]- Answer & Why  
> **A:** `w.payment_id IS NULL` returns **12, 14**, violating completeness. These source rows found no partner.
>
> **B:** `FROM wh_payments AS w`, `LEFT JOIN src_payments AS s`, `WHERE s.payment_id IS NULL` returns **15**, violating convergence. The sink side must be on the left, or sink-only rows cannot survive the join.
>
> **C:** `GROUP BY payment_id` with `HAVING COUNT(*) > 1` returns **(13, 3)**, violating uniqueness.
>
> **Row counts:** the source has 4 and the sink has 5, so the check says "one row too many". In fact two payments are missing. The net difference hides losses behind additions.

#### Misconception repair: "Matching row counts prove the copy matches"

Let $|S|$ mean the number of source keys, and let *surplus* mean the sink rows beyond the first for each key. Then:

$$
\text{sink rows} = |S| - \text{missing} + \text{extra} + \text{surplus}
$$

So the counts are equal whenever $\text{missing} = \text{extra} + \text{surplus}$. In the orders example, $2 = 1 + 1$. Errors in opposite directions cancel.

A matching count also says nothing about **meaning**. Order 102 could be stale while every count and sum agrees. Key-set reconciliation would miss it too, so you need the value comparison in step 4. That comparison checks only the columns you name.

#### Misconception repair: "A pipeline is correct if today's run looks right"

The same unchanged code can behave like this:

| Day | What happens at the source | Result |
| --- | --- | --- |
| Monday | Only quick inserts and updates | Every check passes |
| Tuesday | An order is hard-deleted | Ghost row |
| Wednesday | A transaction outlasts the overlap window | Missed change |

Monday's pass is evidence about the rows you compared at that moment. It does not show that the design handles events that had not occurred. An invariant is a demand on **every** run, so test it repeatedly, and test it against deletes and slow commits on purpose.

This also answers the hope that polling `updated_at` captures deletes: after a hard delete there is no row, and so no timestamp, for the poll to return. A longer overlap window does not bring the row back.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> A teammate says: "Counts match and today's dashboard looks normal, so the pipeline is correct." Explain why both pieces of evidence are too weak, and say what you would run.

> [!check]- Answer & Why  
> Counts can match because missing rows are offset by extra and repeated rows, and counts ignore values. A normal-looking dashboard reflects only today's events and only the figures someone looked at. Run the three key queries and a value comparison with a suitable cut-off, after each pipeline run. Also exercise the pipeline with a hard delete and a late commit in a test environment, and watch the source for blocked writers.

> [!question] 2. New situation: documents behind a search assistant  
> A document database feeds a search index used by an AI assistant. It is 12:05 UTC, the last pipeline run was at 11:55, and your cut-off is 11:30. The longest transaction takes 25 minutes. All times are on the same day.
>
| Source `doc_id` | version | created |  | Index `doc_id` | version | created |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | v1 | 09:00 |  | 1 | v1 | 09:00 |
| 2 | v3 | 09:10 |  | 2 | v2 | 09:10 |
| 3 | v1 | 09:20 |  | 3 | v1 | 09:20 |
| 4 | v1 | 10:15 |  | 3 | v1 | 09:20 |
| 9 | v1 | 12:03 |  | 7 | v1 | 08:00 |
>
> Document 7 was hard-deleted at 10:00. One transaction created document 4 and saved v3 of document 2 at 10:15, then committed at 10:40. The poller's overlap is 5 minutes. The index builder joins documents to tags, and document 3 has two tags.
>
> (a) Write the missing-key query with the cut-off, using tables `src_docs` and `idx_docs`.  
> (b) List each real violation, its invariant and its cause.  
> (c) Is document 9 a violation?

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```sql
SELECT s.doc_id
FROM src_docs AS s
LEFT JOIN idx_docs AS i ON i.doc_id = s.doc_id
WHERE s.created_at < '2026-12-27 11:30:00'
  AND i.doc_id IS NULL;
```
>
> The cut-off applies to the left table, the one whose rows you are judging. This assumes timestamps are stored as UTC text in that one format.
>
> **(b)**
>
| Finding | Invariant | Cause and effect |
| --- | --- | --- |
| 4 missing | Completeness | Late commit, so the assistant cannot find it. |
| 3 repeated | Uniqueness | Tag fan-out, so it can take up two search results. |
| 7 extra | Convergence | Hard delete, so the assistant may quote a removed document. |
| 2 stale (v2, not v3) | Convergence | Late commit, so the assistant may give outdated content. |
>
> Document 2 passes key-set reconciliation, and only comparing versions exposes it.
>
> **(c)** No. It was created after the cut-off, and after the last run. Its absence is expected delay. If it is still missing once it is older than the cut-off, after further runs, it becomes a completeness failure.

### Retention Anchors

**Core primitives**

- **Pipeline invariant:** a statement that must hold however events unfold, ideally a query that returns no rows.
- **Completeness and uniqueness:** each source key is present, and present once.
- **Convergence to source state:** the sink catches up to the source, including deletions and values.
- **Key-set reconciliation:** find source-only keys, sink-only keys and repeated sink keys.

**Causal edges**

- Late commit behind the cursor → missing key (late insert) or stale value (late update).
- Hard delete with polling → extra key.
- Join fan-out in the load → repeated key.
- Offsetting errors → equal counts over unequal data.

**Boundary conditions**

- Key checks cannot see wrong values, and value checks see only the columns compared.
- A moving source needs a cut-off and a recheck.
- Reconciliation detects a symptom. It does not prove the cause or repair the sink.
- Data checks cannot show that extraction left the source unharmed.
