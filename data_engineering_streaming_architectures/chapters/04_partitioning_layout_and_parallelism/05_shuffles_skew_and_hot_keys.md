## Shuffles, Skew, and Hot Keys

### Advance Organizer

**Where you are:** Chapter 4, Partitioning, Layout, and Parallelism. You know how to split data by key. This unit shows what happens when one key holds most of the data.

**Refreshers:**

- **Partitioned logs (ch04.it03):** records with the same key go to the same partition, and order is kept only within a partition.
- **Aggregating (ch00.it03):** `GROUP BY` collects rows sharing a value and computes one result per group.
- **Rates (ch00.it12):** time to finish equals the amount of work divided by the processing rate.

**Words used here:**

| Term | Plain meaning |
| --- | --- |
| **Worker** | A process that does part of a job, alongside other workers |
| **Stage** | A step of a job that must finish completely before the next step can finish |
| **Shuffle by key** | Moving rows between workers so that all rows with the same key end up together |
| **Hot key** | One key that has far more rows than the others |
| **Data skew** | Uneven amounts of data across workers |
| **Salt** | A small extra number added to a key to split it into several pieces |

**Problem solved:** a job runs on many machines, yet it takes almost as long as on one, because one machine received most of the rows.

> [!question] Entry Prediction  
> You total the order amounts per shop. There are 1,200,000 orders:
>
| Shop | Orders |
| --- | --- |
| Shop 7 | 900,000 |
| Shops 1 to 6 | 50,000 each |
>
> A row goes to worker number `shop_id % number_of_workers` (`%` means remainder after division). Each worker processes 10,000 rows per second.
>
> 1. How long does the stage take with 4 workers?
> 2. How long with 8 workers: about half, or something else?
>
> Write both numbers down before reading on.

> [!check]- Answer & Why  
> **95 seconds with 4 workers, and 90 seconds with 8.**
>
> Shop 7's 900,000 rows share one key, so they all go to one worker. With 4 workers, that worker also gets shop 3, for 950,000 rows. With 8 workers it gets shop 7 alone, which is still 900,000 rows. Doubling the workers saved only 5 seconds.

---

### Concrete-to-Abstract Model

#### The grounded case

The input starts out cut into 4 chunks, one per worker. Each chunk holds a mix of shops. No worker can total shop 7 correctly from its own chunk alone, so rows must move. This movement is the **shuffle**.

Placement uses the hashing-and-modulo idea from ch00.it10. Here the "hash" is just the shop ID, so you can check it by hand.

| Worker (4 total) | Shops received | Rows | Time at 10,000 rows/s |
| --- | --- | --- | --- |
| 0 | 4 | 50,000 | 5 s |
| 1 | 1, 5 | 100,000 | 10 s |
| 2 | 2, 6 | 100,000 | 10 s |
| 3 | 3, **7** | **950,000** | **95 s** |

Three workers sit idle while worker 3 keeps going. An even split would give 300,000 rows each and finish in 30 seconds.

```mermaid
flowchart LR
    I["Input: 1,200,000 orders in 4 mixed chunks"]
    I -->|"shuffle by shop_id"| W0["Worker 0: 50k rows"]
    I --> W1["Worker 1: 100k rows"]
    I --> W2["Worker 2: 100k rows"]
    I --> W3["Worker 3: 950k rows"]
    W0 --> D["Stage ends when the LAST worker ends: 95 s"]
    W1 --> D
    W2 --> D
    W3 --> D
```

#### The invariant

A plain shuffle by key keeps this promise: **all rows with the same key go to the same worker**. That makes the answer correct, and it is also why one hot key cannot be spread out.

Let $L_w$ be the number of rows on worker $w$, and $r$ the rows one worker processes per second. Counting computation only:

$$
T_{\text{stage}} = \frac{\max_w L_w}{r} \qquad T_{\text{stage}} \ge \frac{\text{rows of the biggest key}}{r}
$$

Adding workers can lower the load from *other* keys sharing the hot worker. It cannot go below the biggest key's own 90 seconds.

Real engines cut a stage into many small **tasks**, and each worker runs several of them. The rule still holds: one key's rows go to one task.

#### The way out: salted two-stage aggregation

Give up the promise temporarily, then restore it.

1. **Stage 1:** group by `(shop_id, salt)`. Shop 7 becomes 4 smaller keys, each producing a **partial result** (a subtotal).
2. **Stage 2:** group the subtotals by `shop_id` and add them.

```mermaid
flowchart LR
    I["1,200,000 orders"] -->|"shuffle by shop_id and salt"| A["W0: 275k rows"]
    I --> B["W1: 325k rows"]
    I --> C["W2: 325k rows"]
    I --> E["W3: 275k rows"]
    A -->|"subtotals"| M["Shuffle by shop_id: only 10 rows"]
    B --> M
    C --> M
    E --> M
    M --> R["7 final shop totals"]
```

This works because addition gives the same total however you group the rows. A calculation is **combinable** when you can compute it on separate parts and merge the part results into the exact answer.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: salting in plain Python

This runs on your machine. It *simulates* 4 workers in one process, at 1/1000 of the data size. It uses the dictionary accumulator from ch00.it01.

```python
from collections import Counter

WORKERS = 4
SALTS = 4
HOT = {7}

orders = []
for order_id in range(1200):
    shop = 7 if order_id < 900 else 1 + order_id % 6
    orders.append({"order_id": order_id, "shop_id": shop, "amount": 10})

def salt_of(row):
    if row["shop_id"] in HOT:
        return row["order_id"] % SALTS
    return 0

# Stage 1: subtotal per (shop, salt)
load = Counter()
partials = {}
for row in orders:
    key = (row["shop_id"], salt_of(row))
    worker = (key[0] + key[1]) % WORKERS
    load[worker] += 1
    partials[key] = partials.get(key, 0) + row["amount"]

# Stage 2: merge subtotals per shop
totals = {}
for (shop, salt), part in partials.items():
    totals[shop] = totals.get(shop, 0) + part

print(sorted(load.items()))
print(len(partials))
print(sorted(totals.items()))
```

Expected output:

```
[(0, 275), (1, 325), (2, 325), (3, 275)]
10
[(1, 500), (2, 500), (3, 500), (4, 500), (5, 500), (6, 500), (7, 9000)]
```

#### Why each step is there

| Step | Causal reason |
| --- | --- |
| Salt only shop 7 | Small keys cause no problem, and splitting them only creates more subtotals to merge. |
| `order_id % SALTS` | It spreads shop 7 evenly here (225 rows per salt). |
| Salt comes from the row, not a random number | A rerun sends each row to the same place. If only part of a job is rerun, random placement can lose or double-count rows unless the engine redoes extra work. |
| `(shop + salt) % WORKERS` | The salt changes the destination. A salt that does not affect placement changes nothing about load. |
| Stage 2 groups by shop only | It removes the salt and restores one answer per shop. |

At full size, the busiest worker has 325,000 rows, so stage 1 takes 32.5 s instead of 95 s. Stage 2 handles 10 rows, which is negligible.

**Verify it:** set `SALTS = 1`. The loads become 50, 100, 100, 950, and the totals stay identical. Salting should change *where work happens*, never the answer.

#### Before you salt: can the engine combine first?

Each input chunk could total its own rows per shop **before** shuffling. This is called **partial aggregation**. With 4 chunks and 7 shops, at most 28 subtotal rows move, and the hot key stops mattering.

Spark does this automatically for built-in functions such as `sum` and `count`. You can see it:

```python
from pyspark.sql import functions as F

orders.groupBy("shop_id").agg(F.sum("amount")).explain()
```

In the printed plan, look for `partial_sum` below or before the `Exchange` step (`Exchange` is Spark's name for a shuffle). Plans are read from the bottom up.

So **do not salt a plain Spark sum by reflex**. Salting by hand helps when:

- your combining logic is hidden inside custom code that needs all rows of a group, so the engine cannot split it, but you can rewrite it in two stages;
- rows are placed by key before any combining can happen, as when a program writes to a Kafka topic keyed by shop.

The two-stage shape in Spark looks like this. A sum is used so the logic stays readable:

```python
salted = orders.withColumn(
    "salt",
    F.when(F.col("shop_id") == 7, F.col("order_id") % 4).otherwise(F.lit(0)),
)
part = salted.groupBy("shop_id", "salt").agg(F.sum("amount").alias("part_sum"))
total = part.groupBy("shop_id").agg(F.sum("part_sum").alias("total"))
```

Spark hashes the two columns its own way, so its placement will not match our hand rule. Different salts can land in the same task (a **collision**). Check the actual row counts per task in Spark's web monitoring page.

#### Boundary: not everything can be merged

| You want | Keep per salt | Merge by |
| --- | --- | --- |
| Sum | subtotal | adding |
| Count | count | **adding** the counts (not counting them) |
| Min or max | min or max | taking the min or max again |
| Average | sum **and** count | total sum ÷ total count |
| Exact median | partial medians are not enough | cannot be merged from medians |

The **median** is the middle value of a sorted sample (with an even count, take the mean of the two middle values). Suppose salt A holds `1, 2, 3` and salt B holds `4, 5, 100, 101, 102`.

- The partial medians are 2 and 100, and their midpoint is **51**.
- The true median of all eight values is (4 + 5) / 2 = **4.5**.

The partial medians discarded the information needed to find the true middle. An exact median needs the values, or a count of how often each value occurs.

#### Faded practice

> [!question] Your turn  
> There are 3 workers and the rule is `shop_id % 3`. Shop 5 has 600,000 orders. Shops 1, 2, 3, 4 and 6 have 60,000 each. Each worker processes 10,000 rows/s.
>
> **Given:** without salting, the loads are W0 = 120k, W1 = 120k, W2 = 660k, so the stage takes 66 s.
>
> Now use 3 salts on shop 5 only, with `worker = (shop_id + salt) % 3`. Assume its rows split evenly across salts.
>
> 1. What are the three worker loads and the stage 1 time?
> 2. How many subtotal rows enter stage 2?
> 3. Fill the blanks:
>
> 
>
```python
def salt_of(row):
    if row["shop_id"] == 5:
        return ______          # blank A
    return 0

totals = {}
for (shop, salt), part in partials.items():
    totals[shop] = ______      # blank B
```

> [!check]- Answer & Why  
> **1.** Each salt has 200,000 rows. Salts 0, 1 and 2 of shop 5 go to workers 2, 0 and 1.
>
| Worker | Small shops | Hot piece | Total |
| --- | --- | --- | --- |
| 0 | 3, 6 = 120k | 200k | 320k |
| 1 | 1, 4 = 120k | 200k | 320k |
| 2 | 2 = 60k | 200k | 260k |
>
> Stage 1 takes **32 s**, set by the busiest worker. The total is still 900k, which confirms no rows were lost or duplicated.
>
> **2.** **8 rows:** 5 small shops plus 3 salted pieces of shop 5.
>
> **3.** A: `row["order_id"] % 3`. It is repeatable and gives several values for the hot shop.  
> B: `totals.get(shop, 0) + part`. It adds to what is already there. Writing just `part` would overwrite earlier subtotals and keep only one salt's share.

#### Misconception repair

**"Adding workers fixes a stage slowed by one hot key."**  
It does not. A plain shuffle by key cannot divide one key. Going from 4 to 8 workers changed 95 s to 90 s, and even 1,000 workers could not beat 90 s. You must change the *key* or reduce the rows *before* they move.

**"Moving rows between workers is essentially free."**  
A moved row is turned into bytes, typically written to disk, sent over the network, read, and turned back into a row.

Take illustrative numbers: 1 billion rows of 100 bytes each (100 GB), 4 workers, and 100 MB/s of incoming network per worker. With evenly spread input, about 3/4 of rows must move to a different worker.

- **Balanced keys:** each worker receives about 18.75 GB over the network, which takes about **3 minutes**.
- **Our skew:** worker 3 is assigned about 79% of all rows and receives about 59 GB, which takes about **10 minutes**.

Skew therefore overloads the network as well as the processor. The stage times earlier in this unit ignore this cost.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain and produce  
> A table `orders(order_id, shop_id, amount)` has one very hot shop. `order_id` is a unique integer, and `amount` may be NULL.
>
> **(a)** Explain why a plain shuffle by `shop_id` cannot be fixed by more workers.
>
> **(b)** Write a two-stage SQL query that returns the exact average amount per shop, using 4 salts. Salting every shop is acceptable here.
>
> **(c)** A teammate reuses the pattern for the median by taking the median of the 4 partial medians. What is wrong?

> [!check]- Answer & Why  
> **(a)** All rows with one key go to the same worker, so the stage can never be faster than processing the biggest key on one worker. Extra workers receive other keys or nothing.
>
> **(b)**
>
> 
>
```sql
SELECT shop_id,
       SUM(part_sum) * 1.0 / SUM(part_count) AS avg_amount
FROM (
    SELECT shop_id,
           order_id % 4  AS salt,
           SUM(amount)   AS part_sum,
           COUNT(amount) AS part_count
    FROM orders
    GROUP BY shop_id, order_id % 4
) AS partials
GROUP BY shop_id;
```
>
> - **Carry sum and count:** averaging averages gives a small piece the same weight as a large one. For example, 3 orders averaging 10 and 1 order averaging 50 have a true average of 20, not 30.
> - **`COUNT(amount)`:** it skips NULL amounts, as an average should. `COUNT(*)` would count them and lower the result.
> - **`SUM(part_count)`:** counting the partial rows would give the number of salts, not of orders.
>
> This shows the logic of the rewrite. Running it on a single database server does not by itself make it faster.
>
> **(c)** A median depends on the positions of values in the whole sorted set. Partial medians lose how the other values are spread, so merging them can give a badly wrong number. The result is not combinable in that form.

> [!question] 2. Transfer: a hot partition in a log  
> A Kafka **topic** `payments` has 6 partitions and is keyed by `merchant_id`. One consumer reads each partition and handles up to 400 messages/s. Messages arrive at 900/s. Merchant M sends 600/s, and the other 300/s are spread evenly, 50/s per partition.
>
> **(a)** How fast does the hot partition's backlog grow, and how large is it after 10 minutes?
>
> **(b)** Would adding 6 more consumers to the same consumer group help?
>
> **(c)** You change M's key to `M#0`, `M#1`, `M#2`, splitting its traffic evenly. What load results if the three land in different partitions? What if two land in the same one?
>
> **(d)** What guarantee did you give up, and what extra step do per-merchant totals now need?

> [!check]- Answer & Why  
> **(a)** The hot partition receives 600 + 50 = 650/s and drains 400/s, so it grows by **250/s**. After 600 s the backlog is **150,000** messages.
>
> **(b)** **No.** Within one consumer group, a partition is assigned to one consumer at a time. With 6 partitions, the extra consumers sit idle.
>
> **(c)** In different partitions, each of the three receives 200 + 50 = **250/s**, under the 400/s limit. If two collide, that partition receives 200 + 200 + 50 = **450/s**, and its backlog still grows by 50/s. Hashing does not promise an even spread, so check the actual placement.
>
> Salting affects only newly written messages. The 150,000 already waiting stay in their old partition and must still be drained.
>
> **(d)** You gave up **ordering across all of M's messages**, because order holds only within a partition. Totals now need a second stage that merges the subtotals of `M#0`, `M#1` and `M#2`. If processing M's payments depends on their exact sequence, such as rejecting a withdrawal that would overdraw a balance, this salting is unsafe.

---

### Retention Anchors

**Core primitives**

- **Shuffle by key:** move rows so equal keys meet.
- **Data skew:** uneven load, often caused by a hot key.
- **Salted two-stage aggregation:** subtotal by `(key, salt)`, then merge by `key`.

**Causal edges**

- Same key → same worker → the biggest key sets a floor on stage time.
- Slowest worker → stage time. The average load does not set it.
- Salt changes placement → load spreads → a second merge restores the answer.
- Partial aggregation before the shuffle → fewer rows move → less network cost and less skew.

**Boundary conditions**

- Salting needs combinable partial results. Averages need sum and count, and exact medians cannot be merged from partial medians.
- Check first whether the engine already combines before shuffling.
- Salting by key breaks ordering for that key.
- Salts can collide, so measure the real loads.
- Salt from stable row data so that reruns place rows the same way.

**One-line test:** for any group-by, ask "How many rows does the busiest worker get, and can its work be split and merged exactly?"
