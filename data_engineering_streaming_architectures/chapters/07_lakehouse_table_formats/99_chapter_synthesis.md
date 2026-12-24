## Chapter 7 Synthesis: Lakehouse Table Formats

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Object store: immutable objects, one-key atomicity"] --> B["A folder listing cannot give a safe multi-file change"]
    B --> C["Metadata tree: snapshots list exactly which files count"]
    C --> D["Commit: conflict check, then atomic pointer swap"]
    C --> E["Column IDs and partition specs recorded in metadata"]
    E --> F["Schema and partition changes without rewriting old files"]
    F -.->|"can change what overwrite-by-partition replaces"| D
    D --> G["Readers pin one complete snapshot"]
    D --> H["Row changes: copy-on-write or merge-on-read"]
    D --> I["Streaming: data and progress marker in one commit"]
    H --> J["Old versions, small files and delete files pile up"]
    I --> J
    J --> K["Compaction: same rows, better file layout"]
    K -.->|"can conflict with concurrent writes"| D
    K --> L["Snapshot expiry: frees unused files, gives up history"]
    L -.->|"can remove a progress marker"| I
    A --> M["Failed writes leave unreferenced files"]
    M --> N["Orphan cleanup"]
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use or rely on A when | Use or rely on B when | Failure if you mix them up |
| --- | --- | --- | --- |
| Atomic object write vs atomic table commit | You replace one object | A change spans many files | Readers see half a change |
| Copy-on-write vs merge-on-read | Reads dominate and updates are infrequent or batched | Updates are frequent and you can maintain the table | CoW rewrites too much, or MoR reads slow down |
| Table compaction vs Kafka log compaction | You want the same rows in better-sized files | You want a topic to retain at least the latest value per key | Expecting table compaction to deduplicate rows |
| Snapshot expiry vs orphan cleanup | Old snapshots are no longer needed | Files were never referenced by a commit, such as after a failed write | Storage is not reclaimed, or unsafe cleanup deletes in-progress files |
| Time travel vs rollback | You want to *read* a past state | You want to make a past state *current* | Rollback discards later good commits from the current view |
| Schema evolution vs partition evolution | Columns or their definitions change | The grouping rule for new data changes | Expecting old files to be reorganized |
| Commit retry vs replay check | Another writer moved the pointer first | You do not know whether *your own* batch already landed | A blind retry appends the batch twice |
| `DELETE` vs physical erasure | Rows must leave the current view | The bytes must also be gone | Reporting data as erased while it is still stored |

### Interleaved Practice Set

> [!question] 1. The missing marker  
> A streaming writer commits batch 42, but the reply is lost. Before the writer restarts, a compaction job commits successfully. On restart, the writer checks only the **current** snapshot for its batch marker, finds none, and appends batch 42 again. The second commit succeeds. What went wrong?

> [!check]- Answer & Why  
> Batch 42 did land. The compaction created a newer snapshot that does not carry the streaming writer's marker.
>
> The writer must search back through the current snapshot's history for the latest marker **from its own writer identity**. That history must be retained long enough to cover the writer's longest outage.
>
> Optimistic concurrency does not help here. A second append is a valid change to the files, and the commit mechanism does not know it repeats the same business events.

> [!question] 2. The column that came back empty  
> Someone drops the `discount` column and then adds a new column with the same name. All old rows now show `NULL`. Good orders have been written since. Snapshot expiry and compaction are scheduled for tonight. What do you do?

> [!check]- Answer & Why
>
> 1. **Pause expiry and compaction.** Expiry could remove the history you need. Compaction could rewrite files without the dropped column.
> 2. **Find the last snapshot committed before the drop** and confirm that time travel shows the old values. Check how your engine handles schemas during time travel.
> 3. **`MERGE` the old values into the new column** using a stable, non-NULL key. Decide which value wins for rows changed after the drop.
>
> The new column has a new ID, so it does not match the old values even though the name is the same. Rollback is the wrong tool: it would remove later good orders from the current view, and in Iceberg it does not by itself undo a schema change.

> [!question] 3. Fresh but slow  
> A merge-on-read stream commits every 1 minute. Assume each commit adds 4 data files and 4 delete files. Compaction runs once a day. Queries slow down badly by evening, and users say 5-minute freshness is fine. How many new files does the stream add per day now, and what would you change?

> [!check]- Answer & Why  
> **Now:** 1,440 commits × 8 files = **11,520 files per day**.
>
> **At 5 minutes:** 288 commits × 8 = **2,304 files per day**, assuming files per commit stays the same.
>
> Also compact more often. With 5-minute commits and hourly compaction, about 12 × 8 = **96 new files** build up between runs, if each run finishes and can clean them all.
>
> Compacting partitions that are still being updated can cause commit conflicts. Target quieter partitions where possible, and plan for retries on active ones. Compaction alone will not free storage, because older snapshots still use the old files.

> [!question] 4. The successful overwrite  
> A table changes from `day(event_ts)` to `hour(event_ts)` partitioning. Later, a job recomputes a day written under the new rule, using dynamic partition overwrite. The goal is to replace the whole day. The corrected output has no rows from 02:00 to 03:00 because all rows in that hour were bogus. The commit succeeds. What is in the table?

> [!check]- Answer & Why  
> **The bogus 02:00 rows are still there.** Dynamic overwrite replaces only the partitions that appear in the output. Under daily partitioning, any output row for that day replaced the whole day. Under hourly partitioning, an hour with no output is left alone.
>
> State the intent explicitly by overwriting the full `event_ts` range for that day. A successful commit shows that the change was applied safely under the writer's rules, not that those rules matched what you meant.

### Novel Transfer Challenge

> [!question] The erased runner  
> A fitness app stores heart-rate readings in a merge-on-read table fed by a stream from Kafka. The table has a tag that preserves a quarter-end snapshot for auditors. Kafka keeps events for 14 days.
>
> A user asks for their data to be erased. An engineer runs `DELETE`, expires old snapshots, and reports "done."
>
> Why might that be false, and what plan would you follow?

> [!check]- Answer & Why  
> **Why it might be false**
>
> - Merge-on-read marks rows dead. The current snapshot can still use the data file that holds their bytes, so expiry keeps that file.
> - The tag keeps the quarter-end snapshot and its files alive.
> - Kafka replays or late events from the user's device can insert readings again.
> - Failed writes may have left orphan files containing the readings.
>
> **Plan**
>
> 1. **Stop re-entry.** Block this user's events in the ingestion path, including replays.
> 2. **Delete** the user's rows from the table.
> 3. **Rewrite the affected files** so the dead rows are physically left out. Confirm that compaction selects them, since default thresholds may skip a file with few deletes.
> 4. **Resolve the tag** with the privacy or legal owner. Audit retention and erasure may conflict, and that is not an engineer's call alone.
> 5. **Expire snapshots**, with a cutoff later than the rewrite commit. Check for other tags, branches and minimum-retention settings.
> 6. **Clean up orphans**, using a dry run first and an age threshold that protects running writes.
> 7. **Check other copies:** Kafka, downstream tables, exports, backups and old object versions if the storage bucket has versioning.
> 8. **Verify** before reporting completion, and say what is still waiting to age out.
>
> **The connecting idea:** removing a row from the table's current view, removing its files from table history and removing every copy are three different jobs.
