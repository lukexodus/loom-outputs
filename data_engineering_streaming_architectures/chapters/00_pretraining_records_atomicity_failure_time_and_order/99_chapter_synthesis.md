## Chapter 0 Synthesis: Pre-training: Records, Atomicity, Failure, Time, and Order

[Inference] This whole sheet is my synthesis of your unit anchors: the links between units and the practice scenarios are my own construction, and I have not run the code or SQL.

One anchor is incomplete. The Time as Data summary stops at "convert to the right zone before naming the day," and I have not filled in the rest.

### Cross-Unit Mental Model Map

Start with one concrete story. A customer pays 50. The payment is a **record**, it is saved, the network may fail while saving it, and later it is counted in a report. Each box below answers "what could go wrong next?"

```mermaid
flowchart TD
    R["Records and accumulators"] --> T["Tables, keys, constraints"]
    T --> Q["Filter, group, aggregate"]
    J["Joins"] -->|"can copy rows and inflate"| Q
    R --> B["Serialize to bytes"]
    B -->|"flush then fsync"| D["Durability"]
    D --> W["Write-ahead log"]
    W --> A["Atomic commit"]
    A -->|"does not by itself prevent"| L["Lost updates"]
    L -->|"prevented by"| C["Atomic update or compare-and-swap"]
    A -->|"changes copied to followers"| RP["Replication"]
    RP -->|"waiting or failover"| TO["Timeout: outcome unknown"]
    TO --> RT["Retry"]
    RT -->|"can cause"| DUP["Duplicate effect"]
    T -->|"unique ID rejects"| DUP
    RT -->|"adds arrivals"| BL["Backlog and drain time"]
    P["Percentiles"] -->|"inform timeout choice"| TO
    H["Hash and modulo"] -->|"a busy bucket can build up"| BL
    TM["UTC, zones, clock skew"] -->|"affect day grouping and order"| Q
    G["DAG"] -->|"orders pipeline steps"| Q
```

The learning arc has five questions, and each depends on the one before:

1. **What is the data?** Records, tables and queries.
2. **Did it survive?** Bytes, `fsync`, logs and commits.
3. **What if others are involved?** Concurrent writers, lost replies and copies.
4. **Where and when does it belong?** Hashing and time.
5. **Can the system keep up, and in what order?** Rates, percentiles and DAGs.

### Side-by-Side Discrimination Table

| Easily confused | Use or mean A when | Use or mean B when | If you mix them up |
| --- | --- | --- | --- |
| `WHERE` vs `HAVING` | Filtering single rows | Filtering groups by a total or count | An error, or the wrong rows enter the total |
| `PRIMARY KEY` vs `UNIQUE` | The row's main identifier, never `NULL` | Another value that must not repeat | Several `NULL`s slip through by default |
| Inner vs left join | You want matching pairs only | You must keep unmatched left rows | Customers with no orders vanish |
| `flush` vs `fsync` | Program buffer → OS cache | OS cache → disk | A power cut loses "saved" data |
| Durability vs atomicity | Committed work survives a crash | A transaction is all or nothing | A saved half-transfer, when two statements commit separately |
| Transaction vs compare-and-swap | Changes must be kept or discarded together | A write must depend on an unchanged value | One writer erases another |
| Timeout vs acknowledgement | You stopped waiting | A particular step was confirmed | A retry repeats work that already happened |
| Synchronous vs asynchronous | Reply after the follower has the copy | Reply without waiting | Failover can lose an acknowledged write |
| Replica vs backup | A current copy for taking over | An older copy for recovering from bad changes | A bad `DELETE` is copied to the replica too |
| Average vs percentile | Total divided by count | A position in the sorted sample | Slow cases stay hidden |
| Capacity $p$ vs spare capacity $p - a$ | How fast you can work | How fast the backlog shrinks | Drain time looks far too short |
| Past event vs future appointment | Store the UTC instant | Store local date, time and zone name | A zone rule change shifts the appointment |
| Dependency vs no path | One task must wait | The tasks may overlap | Missing inputs, or needless waiting |

### Interleaved Practice Set

Write your answer before opening each one. If you get stuck, go back to the units named under "You need".

> [!question] Problem 1: The total that doubled  
> **You need:** keys, aggregation, retries, accumulators.
>
> A table `payments(payment_id, customer, amount, status)` has no constraints. A program timed out and sent payment `p1` again.
>
| payment_id | customer | amount | status |
| --- | --- | --- | --- |
| p1 | Ana | 50 | paid |
| p2 | Ben | 30 | paid |
| p1 | Ana | 50 | paid |
| p3 | Ana | 20 | failed |
>
> 
>
```sql
SELECT customer, SUM(amount)
FROM payments
WHERE status = 'paid'
GROUP BY customer
HAVING SUM(amount) > 60;
```
>
> 1. What does the query return?
> 2. What should Ana's paid total be?
> 3. What would stop this from happening again?
> 4. A Python loop over the paid rows uses `totals[name] = amount`. It reports Ana as 50. Is it correct?

> [!check]- Answer & Why
>
> 1. One row: **Ana, 100**. Ben's 30 does not pass `HAVING`. Check: the paid rows add to 130, and the groups are 100 + 30 = 130.
> 2. **50.** The two `p1` rows describe one intended payment.
> 3. Make `payment_id` the `PRIMARY KEY` and have retries reuse the same ID. The second insert is rejected, and the program can treat that as "already recorded" after checking that the stored details match. Existing duplicates must be removed before the key can be added.
> 4. **No.** It overwrites instead of adding, so it gets 50 by luck. Give Ana a second real payment and it fails.
>
> The query was right about the rows it had. The rows were wrong. `SUM(DISTINCT amount)` is no repair, because two real payments of 50 would count once.

> [!question] Problem 2: Two buyers, one stock number  
> **You need:** transactions, lost updates, the write-ahead log.
>
> Stock of pens is 5. Buyer A wants 2 and buyer B wants 1. Each program runs `BEGIN`, reads the stock, subtracts in Python, writes the result, inserts an order and runs `COMMIT`. Postgres uses Read Committed. Both read 5 before either writes. A writes and commits first.
>
> 1. What is the final stock?
> 2. Rewrite the stock change so it is safe.
> 3. Power fails before B's commit record reaches disk. What remains of B's work?
> 4. B's program emailed "order confirmed" just before `COMMIT`. What is the problem?

> [!check]- Answer & Why
>
> 1. **4**, although it should be 2. B's write of `5 - 1` erases A's change. Both orders still exist.
> 2. Calculate inside the database and check the condition in the same statement:
>
>    
>
   ```sql
   UPDATE products
   SET stock = stock - 2
   WHERE name = 'pen' AND stock >= 2;
   ```
>
>    Insert the order only if **one row** changed. Otherwise roll back.
> 3. **None of it counts**, neither the stock change nor the order.
> 4. The email is **outside the transaction**. The customer has a confirmation for an order the database does not have. Send it after a successful commit. A crash between the two can still lose the email, so the two systems can still disagree.

> [!question] Problem 3: Slow replies during a spike  
> **You need:** rates, percentiles, timeouts.
>
> A worker processes 200 records per second. For 10 minutes, 300 arrive per second. After that, 150 arrive per second.
>
> 1. How large is the backlog after the spike, and how long does it take to drain?
> 2. Retries add 30 arrivals per second during recovery. What is the new drain time?
> 3. A separate sample of 20 reply times has eighteen of 100 ms, one of 900 ms and one of 5,000 ms. Find the average, p50, p95 and p99.
> 4. With a 1,000 ms timeout, what do you know about the slowest request when you give up?

> [!check]- Answer & Why
>
> 1. $B = (300 - 200) \times 600 = 60{,}000$ records. Drain time is $60{,}000 / (200 - 150) = 1{,}200$ s, or **20 minutes**.
> 2. Spare capacity is $200 - 180 = 20$ per second, so $60{,}000 / 20 = 3{,}000$ s, or **50 minutes**.
> 3. Average $= 7{,}700 / 20 = 385$ ms. p50 is rank 10, so **100 ms**. p95 is rank 19, so **900 ms**. p99 is rank $\lceil 19.8 \rceil = 20$, so **5,000 ms**.
> 4. Only that no reply came in time. The work may be never done, not yet done or already done.
>
> A modest number of retries removed 30 of the 50 units of spare capacity.

> [!question] Problem 4: The nightly report  
> **You need:** DAGs, time zones, hashing.
>
> Tasks: `load`, then `dedupe`. After `dedupe`, run `sum_by_customer` and `count_by_device`. `publish` needs both.
>
> 1. Which tasks may overlap? Give two valid orders.
> 2. A sale is stamped `2026-12-23T17:30Z`. The shop's zone is UTC+8. Which local day is it?
> 3. Keys with hash values 8, 13 and 20 are placed by modulo. The bucket count changes from 4 to 5. Which keys move?

> [!check]- Answer & Why
>
> 1. `sum_by_customer` and `count_by_device` may overlap, since neither depends on the other. Valid orders are load, dedupe, sum, count, publish and load, dedupe, count, sum, publish.
> 2. **24 December, 01:30.** Grouping by the UTC date would put it in the 23rd.
> 3. With 4 buckets they are in 0, 1 and 0. With 5 they are in 3, 3 and 0. **8 and 13 move**, while 20 stays.

### Novel Transfer Challenge

> [!question] The concert gate  
> Each ticket admits one person. Two gates share a leader database with an asynchronous follower. Each gate currently does this:
>
> 1. Read whether the ticket is used.
> 2. If not, mark it used.
> 3. Open the gate.
>
> A gate retries if it gets no reply. Staff settle disputes by comparing the two gates' clocks, which can differ by up to 3 seconds.
>
> Explain how each of these can happen, and what you would change:
>
> - **A.** A copied ticket lets two people in.
> - **B.** An honest guest is refused after a slow network reply.
> - **C.** A used ticket becomes unused after the leader fails.
> - **D.** Two scans are stamped 1.2 seconds apart, and staff pick the wrong one as first.
>
> Build up in that order. Solve A before attempting B.

> [!check]- Answer & Why  
> **A. Race between read and write.** Both gates read "unused" before either writes. Combine the check and the write:
>
> 
>
```sql
UPDATE tickets
SET used_by = 'scan-7f3'
WHERE ticket_id = 'T100' AND used_by IS NULL;
```
>
> `IS NULL` tests for a missing value. Open only if one row changed. This is compare-and-swap, and one row is enough because the rule concerns one ticket.
>
> **B. Timeout ambiguity.** The first attempt succeeded but its reply was lost, so the retry sees a used ticket. Create the scan ID **once per physical scan** and reuse it on every retry. If no row changes, read `used_by`. If it holds this scan's ID, the earlier attempt was yours, so admit the guest. The gate must also open only once for that scan.
>
> **C. Asynchronous replication.** The leader replied before the follower had the change, then the follower was promoted. Waiting for the follower before replying protects against this if that follower is the one promoted. The cost is slower scans, and stalls when the follower is unreachable. Stop the old leader before promoting, so two leaders cannot both accept the ticket.
>
> **D. Clock skew.** A 1.2-second gap is smaller than the possible 3-second disagreement, so the stamps cannot settle the order. Let the successful conditional update decide who got the ticket. That tells you which write won, not who reached the gate first.

**Final checkpoint:** without looking, explain to someone why "the gate saw no reply" and "the ticket was not used" are different statements. Then apply the same reasoning to a payment.
