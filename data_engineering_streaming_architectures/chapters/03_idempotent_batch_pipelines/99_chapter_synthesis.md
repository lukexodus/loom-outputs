## Chapter 3 Synthesis: Idempotent Batch Pipelines

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Data interval passed in: start and end"] --> D["Job computes output"]
    B["Fixed inputs: event rows and lookup tables"] --> D
    C["Fixed code, parameters and time zone"] --> D
    D -->|"same inputs give same output"| E["Repeatable result"]
    E --> F{"How is it written?"}
    F -->|"complete slice"| G["Delete and insert in one transaction"]
    F -->|"keyed records"| H["Upsert on a stable business key"]
    F -->|"blind append"| X["Rerun creates duplicates"]
    G --> I["Rerun is safe"]
    H --> I
    I --> J["Validate before readers see it"]
    J --> K["Atomic publish: one switching step"]
    K --> L["Readers see old version or new version"]
    L --> M["Reconcile output against source"]
    X --> M
    M -->|"total too high"| N["Check uniqueness at the grain"]
    M -->|"total too low"| O["Find missing keys"]
    M -->|"result drifts"| P["Check inputs, bounds and appends"]
    N --> F
    O --> A
    P --> B
```

The chain has separate links, and each gives its own guarantee:

- **Repeatable computation:** the same inputs produce the same rows.
- **Idempotent write:** writing those rows again leaves the same state.
- **Atomic publish:** readers never see a half-finished version.
- **Reconciliation:** evidence that the result matches the source.

Having one of these does not give you the others.

### Side-by-Side Discrimination Table

| Confusable pair | Use or rely on A when | Use or rely on B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Repeatable computation **B:** Idempotent write | You need the same rows from the same inputs | You need reruns to leave the same table | Correct rows are appended twice |
| **A:** Delete-and-insert **B:** Upsert | You hold the **complete** slice, and records may disappear | You hold some records with stable keys | Upsert leaves removed records behind; replacing with a partial input erases good data |
| **A:** Transaction **B:** Idempotency | One attempt must fully happen or not happen | Many attempts must end in the same state | A transaction around a plain `INSERT` still double-counts on rerun |
| **A:** Idempotent write **B:** Atomic publish | The concern is **repeating** the job | The concern is reading **during** the job | A safe-to-rerun file job still exposes half-written output |
| **A:** Database transaction **B:** Staging plus pointer swap | Output is changed inside one database | Output is files that must switch as a set | Readers mix old and new files |
| **A:** `event_time` interval **B:** Arrival cutoff or input snapshot | You decide which period a row belongs to | You decide which rows a particular run may see | A late row changes a rerun's answer |
| **A:** Uniqueness check **B:** Missing-key query | Looking for extra rows at the grain | Looking for source keys absent from output | A table with no duplicates is assumed to be complete |
| **A:** Run-twice test **B:** Reconciliation | Testing whether a rerun changes the output | Testing whether the output agrees with the source | A job that is wrong the same way every time passes |

### Interleaved Practice Set

> [!question] Problem 1: The afternoon rerun  
> A job builds one day of `sales_report`, which has no unique constraint. Time zone is `Asia/Manila`.
>
> 
>
```sql
BEGIN;
DELETE FROM sales_report WHERE sale_date = :day;
INSERT INTO sales_report (sale_id, sale_date, amount)
SELECT sale_id, sold_at::date, amount
FROM sales
WHERE sold_at >= now() - interval '24 hours'
  AND sold_at <  now();
COMMIT;
```
>
> The session time zone is `Asia/Manila`, and every sale reaches `sales` immediately. The job ran at 01:00 on 1 March (for 28 February) and at 01:00 on 2 March (for 1 March). At 15:00 on 2 March, someone reruns it for 1 March.
>
> After the rerun, what is missing from 1 March, and what is duplicated? Fix the job.

> [!check]- Answer & Why  
> **What the rerun does**
>
> - The `DELETE` removes every row with `sale_date` = 1 March.
> - The `INSERT` reads from 15:00 on 1 March to 15:00 on 2 March.
>
> **Result**
>
> - 1 March keeps only sales from 15:00 to midnight. Sales from **00:00 to 15:00 are missing**.
> - 2 March sales from **00:00 to 01:00 are duplicated**: the 01:00 run inserted them once, and the rerun inserted them again.
> - 2 March sales from 01:00 to 15:00 appear once, although this run was meant to touch only 1 March.
>
> **Two defects**
>
> 1. `now()` is a hidden input, so `:day` does not control which rows are read.
> 2. The `INSERT` writes outside the slice that the `DELETE` clears.
>
> **Fix:** derive both the deleted slice and the input interval from parameters.
>
> 
>
```sql
BEGIN;
DELETE FROM sales_report WHERE sale_date = :day;
INSERT INTO sales_report (sale_id, sale_date, amount)
SELECT sale_id, :day, amount
FROM sales
WHERE sold_at >= :start   -- 2026-03-01 00:00+08
  AND sold_at <  :end;    -- 2026-03-02 00:00+08
COMMIT;
```
>
> The transaction was never the problem. It committed the wrong change completely.

> [!question] Problem 2: The member who left  
> Every night a job receives the **complete** list of active gym memberships and upserts it into `active_members` on `membership_id`. Each row is overwritten, not added to.
>
> Finance says expected monthly revenue is too high. The uniqueness check passes, and running the job twice changes nothing.
>
> What is wrong, which query finds it, and how should the write change?

> [!check]- Answer & Why  
> **Cause:** cancelled memberships disappear from the source list, but an upsert only touches keys it receives. Old rows linger.
>
> **Find them** by looking for output keys with no source key:
>
> 
>
```sql
SELECT o.membership_id, o.monthly_fee
FROM active_members o
LEFT JOIN source_snapshot s
       ON s.membership_id = o.membership_id
WHERE s.membership_id IS NULL;
```
>
> **Fix:** the input is the complete set, so replace the whole set in one transaction. First check that the file really is complete (for example, against a row count supplied by the sender). Replacing with a truncated file would delete real members.
>
> If the source sent only changes, you would need explicit deletion markers.
>
> **Why the checks passed:** the job is idempotent and has no duplicates, yet it is still wrong.

> [!question] Problem 3: The "safe" retry  
> A job writes several files straight into `reports/2026-03-01/`. To avoid overwriting anything, every attempt uses new random file names. A dashboard sums all files in that folder.
>
> Attempt 1 crashes after writing 3 of 5 files. Attempt 2 succeeds.
>
> What did the dashboard show during and after these attempts? Redesign the output step.

> [!check]- Answer & Why  
> **What it showed**
>
> - While files were being written: partial totals.
> - After the crash: a partial total that looked finished.
> - After the retry: 8 files (3 leftover plus 5 new), so part of the data is **counted twice**.
>
> **Redesign**
>
> 1. Write each attempt into a fresh staging folder that the dashboard never reads.
> 2. Validate it: unique at the grain, no missing keys, values match the source.
> 3. Atomically point `current/2026-03-01` to the validated folder.
> 4. Have the dashboard read the pointer **once** per load, then read only that folder.
>
> Random names prevented overwriting, which is exactly why failed output accumulated. The pointer swap is the single switching step, and it also makes reruns replace the visible result.
>
> Renaming a folder is not a safe substitute unless your storage system guarantees that the rename is atomic.

> [!question] Problem 4: Monday versus Thursday  
> A job sums USD orders for 1 March and converts them to PHP using a `rates` table.
>
| Run | Orders summed (USD) | Rate used | Output (PHP) |
| --- | --- | --- | --- |
| Monday | 1,000 | 58.00 | 58,000 |
| Thursday | 1,020 | 58.50 | 59,670 |
>
> The code, `start` and `end` are identical. A new order worth USD 20 has an `event_time` on 1 March but arrived on Wednesday.
>
> Account for every peso of the difference, then make reruns reproducible.

> [!check]- Answer & Why  
> **Difference:** ₱59,670 − ₱58,000 = **₱1,670**
>
| Cause | Calculation | PHP |
| --- | --- | --- |
| Late order, at the old rate | 20 × 58.00 | 1,160 |
| Rate change, on all orders | 1,020 × (58.50 − 58.00) | 510 |
| **Total** |  | **1,670** |
>
> **Make it reproducible**
>
> - Pass an input cutoff, such as `ingested_at < :cutoff`, or read from a saved snapshot. This fixes which orders the run can see.
> - Keep rates versioned or effective-dated, and pass the version to the job.
>
> **A separate business decision:** should the late order be included in a corrected report? If so, publish a new run with a later cutoff and record that it is a correction. A change you chose and can explain is different from unexplained drift.

### Novel Transfer Challenge

> [!question] The flood bulletin  
> A city publishes an hourly rainfall bulletin per barangay. A text-alert service reads it and warns residents when rainfall crosses a threshold.
>
> - Rain sensors go offline and upload readings hours late.
> - After reconnecting, a sensor may **resend** readings it already sent.
> - Technicians sometimes correct a sensor calibration table.
> - A slow run for 10:00 can still be working when a corrected rerun for 10:00 starts.
> - A barangay with a dead sensor has no readings.
>
> Design the pipeline. State:
>
> 1. What the job takes as input parameters.
> 2. How it handles resends and late readings.
> 3. The single step at which readers switch versions.
> 4. How a slow old run is stopped from overwriting a newer one.
> 5. How reruns avoid repeated text alerts.
> 6. What you validate before publishing.

> [!check]- Answer & Why  
> **1. Parameters**  
> `start` and `end` (half-open, with time zone), `input_cutoff` on arrival time, and `calibration_version`.
>
> **2. Resends and late readings**
>
> - Assign readings to an hour by `reading_time`; limit what a run sees by `received_at < input_cutoff`.
> - Keep one reading per business key `(sensor_id, reading_time)` before joining or summing. If resends can differ, declare a rule, such as "latest received before the cutoff wins".
> - Late readings enter through a new run with a later cutoff, which replaces that hour's bulletin.
>
> This deduplication follows a stated rule about the source. It is not a `DISTINCT` added to hide a bad join.
>
> **3. Switching step**  
> Each run writes to its own new run folder. After validation, one conditional upsert moves the pointer. The alert service reads the pointer once, then reads that run only.
>
> **4. Stale runs**
>
> 
>
```sql
INSERT INTO bulletin_pointer
    (hour_start, run_path, input_cutoff, calibration_version)
VALUES
    (:hour_start, :run_path, :cutoff, :calibration_version)
ON CONFLICT (hour_start) DO UPDATE
SET run_path = EXCLUDED.run_path,
    input_cutoff = EXCLUDED.input_cutoff,
    calibration_version = EXCLUDED.calibration_version
WHERE (EXCLUDED.input_cutoff, EXCLUDED.calibration_version)
    > (bulletin_pointer.input_cutoff, bulletin_pointer.calibration_version);
```
>
> If no row changes, the run is stale or already published. This assumes calibration versions only increase and every new run uses the current one. The version check and the swap happen in one statement, so another run cannot slip between them.
>
> **5. Alerts**  
> Moving a pointer can be repeated safely; a sent text cannot be taken back.
>
> - Keep an alert record with a unique key such as `(barangay_id, hour_start, alert_level)`.
> - Mark it `pending`, send, then mark it `sent`. Retry pending alerts, with only one sender claiming each at a time.
> - A crash between sending and marking `sent` can still cause a duplicate unless the SMS provider also recognizes the key. For a flood warning, a rare duplicate is usually a better failure than a lost alert.
>
> **6. Validation**
>
> - One row per `(barangay_id, hour_start)`.
> - Every expected barangay is present, checked against the barangay list, not only against barangays that sent readings.
> - A dead sensor shows **"no data"**, never `0 mm`. Zero would tell people it is not raining.
> - Values reconcile key by key with the same input cutoff and calibration version, using a query written independently of the job's logic.
>
> **Why this is the whole chapter:** fixed inputs make the computation repeatable, the run folder and pointer make writing and publishing safe, the version check handles overlap, and reconciliation tests whether the result is right.
