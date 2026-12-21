## Sorts, Aggregates and work_mem

### Advance Organizer

**Where you are.** Chapter 9 follows a query from "the server accepted my SQL" to "rows came back." Two earlier units set up this one:

- **Hash and merge joins (ch09.it03).** A hash join builds a hash table from one input, probes it with the other, and spills into batches when the table does not fit. A merge join walks two already-sorted inputs side by side.
- **Grouping and aggregation (ch01.it07).** GROUP BY collapses rows sharing a grouping key into one row per key. Each aggregate function (`sum`, `count`) keeps a running state per group.

**The problem.** Some plan nodes cannot answer until they have seen a lot of data. A sort needs every row. A hash aggregate needs one entry per group. Each such node gets a memory allowance. If the data fits, the node runs entirely in RAM. If not, it writes temporary files and reads them back. The SQL is identical and the speed is not. This unit teaches you to predict which case you are in and to read the evidence in a plan.

**Three new ideas** (everything else is review):

1. **External merge sort**: sorting data bigger than memory.
2. **Hash versus sorted aggregation**: two ways to compute GROUP BY, with different memory needs.
3. **Per-operation memory budget**: what `work_mem` actually limits.

**Terms you need first:**

- `work_mem` is a PostgreSQL setting. It is the memory a single sort or hash table may use before it spills. The default is 4 MB.
- A **temp file** is a scratch file PostgreSQL writes when a node spills. It is deleted when the query ends. It often lands in the OS page cache first, so a spill is cheaper than a cold-disk read, but it is never free.
- A **run** is a sorted chunk of rows saved in a temp file.
- **Fan-in** is how many sorted inputs one merge step combines.

**Where sorts come from.** ORDER BY, the inputs of a merge join, sorted aggregation (below), DISTINCT, and window functions with PARTITION BY or ORDER BY all need rows in order. A sort is a **blocking operator**: it cannot emit its first row until it has consumed its last input row.

> [!note] Out of scope  
> `CREATE INDEX` and `VACUUM` use a different setting, `maintenance_work_mem`. This unit covers only sorts and hash tables inside queries.

> [!question] Entry Prediction  
> `sales` has 1,000,000 rows and `work_mem` is the 4 MB default. Both queries below use hash aggregation.
>
> - **Q1:** `SELECT region, sum(amount) FROM sales GROUP BY region;` There are 12 distinct regions.
> - **Q2:** `SELECT customer_id, sum(amount) FROM sales GROUP BY customer_id;` There are about 100,000 distinct customers.
>
> Commit to answers before reading on. (a) Which query is at risk of writing temp files? (b) Which quantity decides it: the number of input rows, the number of distinct groups, or the width of each row?

> [!check]- Answer & Why  
> **(a)** Q2 is at risk. **(b)** The number of distinct groups decides it. A hash aggregate keeps one small entry per group, which holds the key plus the running aggregate state. Input rows are streamed through: each is folded into its group's entry and then forgotten. Q1 needs 12 entries, so its table is tiny. Q2 needs about 100,000 entries. At roughly 100 bytes each [Inference: it varies with key width and aggregate type], that is about 10 MB, more than the allowance. Both queries read the same 1,000,000 rows, so row count is not the deciding quantity.

### Concrete-to-Abstract Model

#### Concrete: sorting 12 rows with room for only 4

Pretend memory holds 4 rows at a time. The input arrives as `9, 4, 7, 1, 8, 2, 6, 3, 5, 12, 10, 11`.

**Phase 1, run generation.** Fill memory, sort it in memory, write it out as a run, and repeat.

| Step | Rows read into memory | Sorted in memory | Written to temp file |
| --- | --- | --- | --- |
| 1 | 9, 4, 7, 1 | 1, 4, 7, 9 | Run 1 |
| 2 | 8, 2, 6, 3 | 2, 3, 6, 8 | Run 2 |
| 3 | 5, 12, 10, 11 | 5, 10, 11, 12 | Run 3 |

**Phase 2, merge.** This is the "merging sorted lists" step from ch00.it06, extended to three lists. Look at the front row of every run, emit the smallest, and advance that run.

```
fronts (1,2,5) -> emit 1      fronts (7,8,10) -> emit 7
fronts (4,2,5) -> emit 2      fronts (9,8,10) -> emit 8
fronts (4,3,5) -> emit 3      fronts (9,-,10) -> emit 9
fronts (4,6,5) -> emit 4      fronts (-,-,10) -> emit 10, 11, 12
fronts (7,6,5) -> emit 5
fronts (7,6,10) -> emit 6
```

The output is `1..12` in order. The final merge streams straight to the parent node and is not written back to disk. Temp I/O was 12 rows written (the runs) and 12 rows read (the merge).

#### Representational: the shape

```mermaid
flowchart LR
  IN["Input rows: N total"] --> G["Run generation: fill memory M, sort, write"]
  subgraph disk["Temp files on disk"]
    R1["Run 1, sorted"]
    R2["Run 2, sorted"]
    R3["Run 3, sorted"]
  end
  G --> R1
  G --> R2
  G --> R3
  R1 --> MG["Merge: repeatedly emit the smallest front row"]
  R2 --> MG
  R3 --> MG
  MG --> OUT["Sorted rows to parent node"]
```

#### Abstract: the invariant

Let $N$ be the data size, $M$ the memory allowance, and $k$ the fan-in. If $N \le M$, the whole input is sorted in memory and there is no temp I/O. Otherwise:

$$
R = \left\lceil \frac{N}{M} \right\rceil \qquad P = \left\lceil \log_k R \right\rceil \qquad \text{temp written} = \text{temp read} = N \times P
$$

Here $R$ is the number of runs and $P$ is the number of merge passes. Each pass rewrites everything, except the last, which streams to the parent. Check against the trace: $N=12$, $M=4$, so $R=3$. With $k=3$, $P=1$ and 12 rows were written. ✓

In practice PostgreSQL's fan-in is large [Inference: determined by memory, typically dozens to hundreds], so one merge pass is the norm. The main cost of a spill is one full write and one full read of the data.

> [!note] Spiral link: compaction (ch05.it09)  
> An LSM compaction is the same merge. It combines $k$ sorted SSTables into fewer, and each pass rewrites all the data, which is write amplification. The difference is that a sort's runs are thrown away afterward, while SSTable merges are permanent and also drop overwritten versions and safe tombstones.

#### Two ways to aggregate

Take six rows of `(customer, amount)`: `(A,5) (B,3) (A,2) (C,7) (B,1) (A,4)`. The result is A=11, B=4, C=7.

**Hash aggregation.** Keep a hash table of group to running total. Each input row looks up its group (the hash buckets from ch00.it06), updates the total, and is forgotten. Memory grows with the number of distinct groups, not rows. It is a blocking operator, because results are emitted only after all input is consumed, in arbitrary order.

If the table is full, PostgreSQL 13 and later keep absorbing rows whose group is already in the table. Rows needing a new group are written to spill partitions chosen by hash of the key. After the input ends, it emits the in-memory groups, then re-reads each spilled partition as fresh input. This is the same batching idea as the hash join spill. With room for only 2 groups, trace the stream:

| Row | Action |
| --- | --- |
| (A,5), (B,3) | A and B enter the table. It is now full. |
| (A,2) | Group A is present, so A = 7. |
| (C,7) | New group and no room, so spill it to a partition file. |
| (B,1), (A,4) | Present groups, so B = 4 and A = 11. |
| end of input | Emit A=11, B=4. Re-read the partition, process (C,7), and emit C=7. |

**Sorted aggregation** (shown as `GroupAggregate`). Feed it rows already ordered by the grouping key, so each group is one adjacent block. It holds only the current group's state and emits a group when the key changes. Its own memory is tiny. The cost is in getting sorted input, either from a Sort node, which may spill as above, or from an index that already delivers rows in order.

|  | HashAggregate | GroupAggregate |
| --- | --- | --- |
| Needs | memory proportional to distinct groups | sorted input; its own state is one group |
| Output order | arbitrary | sorted by the grouping key |
| Output timing | blocking | streaming if input is already sorted |
| When memory runs out | spill partitions (batches) | the Sort below it spills (external merge) |
| Natural win | few groups, unsorted input | input already sorted, or the same order is wanted anyway |

Which one the planner picks, and how it guesses group counts, is the subject of the next two units. Here you only need to read what it chose.

#### What "budget" means

`work_mem` is a ceiling per memory-hungry plan node, not per query. It is also per parallel worker, since each worker runs its own copy of the node. Hash-based nodes get `work_mem × hash_mem_multiplier`. That second setting was added in PostgreSQL 13, and its default is 2.0 since version 15 (check yours with `SHOW hash_mem_multiplier;`). Streaming nodes such as a Seq Scan hold no budget.

Take one plausible parallel plan with `work_mem` = 64 MB, so a hash node gets $H = 64 \times 2 = 128$ MB:

```mermaid
flowchart TD
  S["Sort, leader only: ceiling W"]
  F["Finalize HashAggregate, leader only: ceiling H"]
  GT["Gather: leader plus 2 workers launched"]
  P0["Partial HashAggregate in leader: ceiling H"]
  P1["Partial HashAggregate in worker 0: ceiling H"]
  P2["Partial HashAggregate in worker 1: ceiling H"]
  S --> F --> GT
  GT --> P0
  GT --> P1
  GT --> P2
```

| Node | Copies | Ceiling each | Subtotal |
| --- | --- | --- | --- |
| Sort | 1 | 64 MB | 64 MB |
| Finalize HashAggregate | 1 | 128 MB | 128 MB |
| Partial HashAggregate | 3 | 128 MB | 384 MB |
| **Worst case if all live at once** |  |  | **576 MB** |

That is 9 times the 64 MB setting, from one query. The ceiling is not a reservation: a sort needing 3 MB uses 3 MB even if `work_mem` is 1 GB. Actual use is also approximate, and hash tables can overshoot slightly.

#### Reading the evidence

| Plan detail line | Meaning |
| --- | --- |
| `Sort Method: quicksort Memory: 2048kB` | The input fit, so there was no temp I/O. |
| `Sort Method: top-N heapsort Memory: 26kB` | This is ORDER BY with LIMIT k. The node keeps only the best k rows so far, so memory scales with k, not N. It never spills. |
| `Sort Method: external merge Disk: 31232kB` | Spilled. Sorted runs went to temp files, and Disk is the temp space used. |
| `HashAggregate` with `Batches: 1 Memory Usage: 4121kB` | The table fit. |
| `Batches: 5 Memory Usage: 8273kB Disk Usage: 13720kB` | Spilled. `Batches` above 1 is the tell, and Memory Usage sits near the ceiling. |

### Worked → Faded Practice + Misconception Repair

#### Worked example: diagnose one plan

Query: `SELECT customer_id, sum(amount) AS total FROM sales GROUP BY customer_id ORDER BY total DESC LIMIT 10;` The table has 1,000,000 rows and about 100,000 customers, with default settings (`work_mem` = 4 MB, hash multiplier 2.0, so a hash ceiling of 8 MB). The excerpt below is illustrative, and the `(…)` stands for cost and timing numbers you can ignore until the next unit.

```
Limit (…)
  ->  Sort (…)
        Sort Key: (sum(amount)) DESC
        Sort Method: top-N heapsort  Memory: 26kB
        ->  HashAggregate (…)
              Group Key: customer_id
              Batches: 5  Memory Usage: 8273kB  Disk Usage: 13720kB
              ->  Seq Scan on sales (…)
```

1. **Find the nodes that hold a budget.** Sort and HashAggregate do. The Seq Scan streams rows, so it does not. Limit just stops after 10 rows.
2. **Read each evidence line.** The Sort is `top-N heapsort` with 26 kB. It keeps 10 rows no matter how many groups arrive, so it is healthy and can never spill. The HashAggregate shows `Batches: 5` and a `Disk Usage` line, so it spilled.
3. **Explain the spill causally.** The table filled at 8273 kB, just above the 8 MB ceiling (8192 kB). Roughly 100,000 groups at about 100 bytes is about 10 MB, which does not fit. Rows for groups that did not fit were written to partition files and re-read.
4. **Choose a remedy the evidence supports.** The spill is in the aggregate, so raise the budget for this query only:

   

   ```sql
   BEGIN;
   SET LOCAL work_mem = '16MB';   -- hash ceiling becomes 32 MB; reverts at COMMIT or ROLLBACK
   EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT …;
   ROLLBACK;
   ```

   Expected result: `Batches: 1` and no `Disk Usage`. Raising the budget would do nothing for the Sort, which was already in memory.

> [!question] Run it yourself (prediction first)  
> In a disposable database, run the setup below. `ANALYZE sales;` is a given command that refreshes what the planner knows about the table. The next unit explains it.
>
> 
>
```sql
DROP TABLE IF EXISTS sales;
CREATE TABLE sales AS
SELECT g AS id,
       (random()*99999)::int + 1 AS customer_id,
       (random()*999)::int + 1  AS amount
FROM generate_series(1, 1000000) AS g;
ANALYZE sales;
SET max_parallel_workers_per_gather = 0;   -- keep plans simple
```
>
> Then run each experiment, keeping `COSTS OFF, TIMING OFF` so only the memory evidence prints:
>
> 
>
```sql
SET work_mem = '4MB';
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT customer_id, sum(amount) FROM sales GROUP BY customer_id;       -- E1
SET work_mem = '64MB';
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT customer_id, sum(amount) FROM sales GROUP BY customer_id;       -- E2
SET enable_hashagg = off;   -- diagnostic switch only, never a production fix
SET work_mem = '4MB';
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT customer_id, sum(amount) FROM sales GROUP BY customer_id;       -- E3
RESET ALL;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT * FROM sales ORDER BY amount DESC LIMIT 10;                     -- E4
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT * FROM sales ORDER BY amount DESC;                              -- E5
```
>
> Before running, predict the key evidence line for E1 through E5.

> [!check]- Answer & Why  
> Exact numbers vary by version and machine. The expected shapes are:
>
> - **E1:** `HashAggregate` with `Batches` above 1 and a `Disk Usage` line, because 100,000 groups exceed the 8 MB ceiling.
> - **E2:** `Batches: 1` and no disk line, because 64 MB (128 MB for hash) holds all the groups.
> - **E3:** `GroupAggregate` over a `Sort` showing `external merge Disk: …`. A sort must hold every row, not one entry per group, so 1,000,000 rows overflow 4 MB. Sorted aggregation does not escape the budget unless the input is already ordered.
> - **E4:** `top-N heapsort Memory: …kB`, tiny and independent of table size, since it only keeps 10 rows.
> - **E5:** `external merge Disk: …`. This is the same ORDER BY with no LIMIT, so every row must be kept.
>
> If you run on PostgreSQL 12 or earlier, E1 differs: older hash aggregation had no spill, so it simply ran over its budget.

#### Faded practice

> [!question] Faded Step 1: count the passes  
> A sort has $N = 400$ MiB of data and $M = 4$ MiB of memory. Run generation gives $R = \lceil 400/4 \rceil = 100$ runs.
>
> Finish the problem for fan-in $k = 10$. How many merge passes are there, and how much is written to and read from temp files? Then redo it for $k = 100$ and say what changed.

> [!check]- Answer & Why  
> For $k=10$, $P = \lceil \log_{10} 100 \rceil = 2$. Temp written = temp read = $400 \times 2 = 800$ MiB.
>
> For $k=100$, $P = \lceil \log_{100} 100 \rceil = 1$, so 400 MiB written and 400 MiB read. Doubling the passes doubles temp I/O because each non-final pass rewrites everything. This is the same trade as compaction. A wider merge needs more simultaneous input buffers but rewrites data fewer times.

> [!question] Faded Step 2: ceiling arithmetic  
> Use the plan shape from the diagram above (1 Sort, 1 Finalize HashAggregate, 3 Partial HashAggregates). Now `work_mem` = 32 MB with multiplier 2.0, so a hash ceiling is 64 MB. Step 1 is done: Sort = 32 MB.
>
> Finish the per-query worst case. Then compute the worst case for 50 connections all running this plan at once.

> [!check]- Answer & Why  
> Hash nodes: $(1 + 3) \times 64 = 256$ MB. Add the Sort's 32 MB for 288 MB per query. For 50 connections, $288 \times 50 = 14{,}400$ MB, about 14 GB. The budget is per node and per worker, so the totals multiply by concurrency. This is a ceiling, not a typical figure, but concurrent heavy queries can reach it.

#### Misconception repair

**Misconception 1: "work_mem caps the memory for the whole query."**  
This feels right because the setting is documented as one number and a query feels like one unit of work. The table above refutes it: one query reached a 576 MB ceiling from a 64 MB setting. The budget applies per sort or hash node, and again per parallel worker. A query with more such nodes can use many multiples of it.

**Misconception 2: "Raising work_mem globally costs nothing."**  
It feels free because memory is only used when needed, and bigger is faster once a node would have spilled. But the ceiling is multiplied by every node, worker, and connection. Faded Step 2 showed about 14 GB from a modest 32 MB setting. Memory taken by queries is also taken from the OS page cache, which hurts every read. The result can be out-of-memory kills or slower reads. Also, a node that already fits (like the top-N sort above) gains nothing from a larger budget. Targeted changes such as `SET LOCAL` for one transaction, or a setting for one reporting role, give the benefit without the global risk.

**Boundary conditions.** This model describes sorts and hash tables inside a query. It does not cover `maintenance_work_mem`. Memory-use figures are approximate. "Memory is only used as needed" still means a node can climb to its ceiling at the same moment as its neighbors.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation  
> A table has 2,000,000 rows. Q-A groups by `status`, which has 5 values. Q-B groups by `order_id`, which has 2,000,000 distinct values. `work_mem` is 4 MB, and both use hash aggregation.
>
> 1. Which one shows `Batches` above 1, and why?
> 2. A colleague says "make Q-B use sorted aggregation instead and the memory problem disappears." Is that right? Describe the one case in which it would be true.

> [!check]- Answer & Why
>
> 1. Q-B. A hash aggregate needs one entry per group, so Q-A holds 5 entries and Q-B holds about 2,000,000, roughly 200 MB at about 100 bytes each, far above the 8 MB ceiling. Both read the same 2,000,000 rows, so row count is not what separates them.
> 2. Mostly wrong. The sorted aggregate itself holds one group at a time, but the Sort below it must hold or spill all 2,000,000 rows, so it shows `external merge` and writes temp files. The exception is when the input already arrives in `order_id` order, for example from an index on that column. Then no Sort is needed, and the GroupAggregate streams with almost no memory.

> [!question] Exit Check 2: novel application  
> A server has 32 GB of RAM and 80 connections. A DBA sets `work_mem = '1GB'` globally to speed up one monthly report. A typical query on this server has 4 memory-hungry nodes, all without parallelism.
>
> 1. Compute the worst-case ceiling.
> 2. Give two reasons it can hurt even if most queries use far less than the ceiling.
> 3. Propose a safer way to speed up that one report.

> [!check]- Answer & Why
>
> 1. $80 \times 4 \times 1$ GB $= 320$ GB, ten times the RAM. This ignores hash nodes' extra multiplier and any parallel workers, so the real worst case is higher.
> 2. First, concurrent heavy queries can climb to their ceilings together and push the server into out-of-memory trouble. Second, memory used by queries is taken from the OS page cache, so even normal reads slow down. Memory is allocated as needed rather than reserved, which is why the ceiling is not always reached, but a bad moment of concurrency can hit it.
> 3. Raise the budget only where needed, for example `BEGIN; SET LOCAL work_mem = '…'; <report>; COMMIT;` or a setting on the reporting role only. Choose the size by raising it until the report's Sort Method flips from `external merge` to `quicksort` or its `Batches` drops to 1. A tighter alternative is to reduce what must be sorted or grouped.

> [!question] Exit Check 3: spiral transfer  
> In ch05.it09, tiered compaction merges many sorted tables at once, while leveled compaction merges smaller sets more often. Use the pass formula from this unit to say which choice corresponds to a larger fan-in $k$, and what each pass costs.

> [!check]- Answer & Why  
> Tiered compaction merges many inputs per step, which is a large $k$. Fewer passes ($P = \lceil \log_k R \rceil$) means each byte is rewritten fewer times, so lower write amplification. The price is more simultaneous inputs to buffer, plus more overlapping data to search at read time. Leveled uses a smaller effective fan-in per merge and rewrites data more often. This is the same structure as the sort, where each non-final pass rewrites the full dataset.

### Retention Anchors

**Core primitives**

- **External merge sort** has two phases: sort memory-sized runs and save them to temp files, then merge the runs, always emitting the smallest front row.
- **Hash aggregation** keeps one table entry per group. **Sorted aggregation** keeps one group at a time but needs sorted input.
- **Per-operation memory budget**: `work_mem` is a ceiling for each sort or hash node and each worker. Hash nodes get `work_mem × hash_mem_multiplier`.

**Causal edges**

- Input size greater than memory means more than one run, so the data is written and read back once per merge pass.
- Memory for a hash aggregate grows with distinct groups, so many groups lead to `Batches` above 1.
- ORDER BY with LIMIT keeps only the best k rows, so it uses little memory and never spills.
- A bigger fan-in means fewer passes, so less rewriting, which is the same trade as in LSM compaction.
- More nodes, more workers, and more connections multiply the worst-case memory.

**Evidence to recognize**

- `quicksort Memory` and `Batches: 1` mean the node fit in memory.
- `top-N heapsort` means a LIMIT kept it tiny.
- `external merge Disk` means a sort spilled.
- `Batches` above 1 with `Disk Usage` means a hash aggregate spilled.

**Boundary conditions**

- `work_mem` is not a per-query cap, and raising it globally is not free.
- More memory helps only nodes that actually spill.
- Hash aggregate spilling exists from PostgreSQL 13. Older versions simply overran the budget.
- `maintenance_work_mem` governs index builds and VACUUM, and is not covered here.
- Numbers in the sample plans are illustrative. Check your own version's output.

**Next unit** (ch09.it05): this unit read plans after the fact. The next one covers how the planner forms its guesses about row counts, which decides whether it expects a sort or hash table to fit.
