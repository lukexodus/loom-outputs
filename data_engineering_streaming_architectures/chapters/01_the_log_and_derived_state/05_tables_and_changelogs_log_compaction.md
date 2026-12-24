## Tables and Changelogs: Log Compaction

*About the evidence:* the example data is invented for teaching. The Kafka behavior comes from the cited documentation. The printed results come from running the small Python simulation below, which imitates the rules and is not Kafka itself.

### Advance Organizer

**Where you are.** You have seen that state is a fold over a log, and that Kafka keeps a log durably. This unit connects those ideas to database tables.

**The problem.** A service needs to rebuild a table of users and their subscription plans by reading a Kafka topic.

- If Kafka keeps every record, the topic grows with every change.
- If Kafka deletes records by age, a user whose plan has not changed for a year can disappear.
- We want a third choice: **discard outdated records, but keep the newest one for each user.**

**Two refreshers first**, because everything here builds on them:

- **State is a fold over the log:** start with an empty table and apply each record in order.
- **One Kafka partition** is an ordered, durable log in which each record has an offset (its position number).

**One pair of words.** A Kafka record can carry a **key** (*which thing* this is about, such as `u1`) and a **value** (*what* is being said about it, such as `pro`).

**Your path:** table → change records → table again → shrinking the log → handling deletes → timing and limits.

> [!question] Entry Prediction  
> A topic holds these records in order: `u1=free`, `u2=free`, `u1=pro`. Kafka is set to keep the newest value per key.
>
> A new reader connects some time later. Can it see `u1=free`? Choose **yes**, **no**, or **it depends**, and say why.

> [!check]- Answer & Why  
> **It depends.** `u1=free` is outdated, so Kafka is *allowed* to remove it. The removal happens later, in the background. The reader may see it or may not, and a correct program must work either way.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A table changes

Here is a Postgres table, `account(user_id, plan)`, where `user_id` is the primary key. Each committed change is also written to a Kafka topic.

```sql
INSERT INTO account VALUES ('u1', 'free');
INSERT INTO account VALUES ('u2', 'free');
UPDATE account SET plan = 'pro'  WHERE user_id = 'u1';
INSERT INTO account VALUES ('u3', 'free');
DELETE FROM account WHERE user_id = 'u2';
UPDATE account SET plan = 'team' WHERE user_id = 'u1';
UPDATE account SET plan = 'pro'  WHERE user_id = 'u3';
```

| Offset | Table change | Record key | Record value |
| --- | --- | --- | --- |
| 0 | insert u1 | `u1` | `free` |
| 1 | insert u2 | `u2` | `free` |
| 2 | update u1 | `u1` | `pro` |
| 3 | insert u3 | `u3` | `free` |
| 4 | **delete u2** | `u2` | **null** |
| 5 | update u1 | `u1` | `team` |
| 6 | update u3 | `u3` | `pro` |

This topic is a **changelog**: a log of the changes made to a table, one record per changed row. Here the key is the row's primary key and the value is the row's **whole new content**.

Offset 4 is a **tombstone**: a record with a key and a null value, meaning "this key has been deleted." The value must be a true null; the text "null" does not count. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

(How a program reliably captures Postgres changes is a separate problem. Here we assume it works.)

#### Step 2: Changelog back to table

Fold the records with two rules:

1. A value inserts or overwrites that key's row.
2. A tombstone removes that key's row.

| After offset | Rebuilt table |
| --- | --- |
| 0 | u1=free |
| 1 | u1=free, u2=free |
| 2 | u1=pro, u2=free |
| 3 | u1=pro, u2=free, u3=free |
| 4 | u1=pro, u3=free |
| 5 | u1=team, u3=free |
| 6 | u1=team, u3=pro |

> [!question] Checkpoint 1  
> If offset 2 were delivered twice in a row, what would change in the rebuilt table? Why?

> [!check]- Answer & Why  
> **Nothing.** "Set u1 to pro" gives the same result whether applied once or twice. It is an idempotent operation, so this retry-induced duplicate is harmless.

#### Step 3: Which records still matter?

To know the **final** table, you only need the last record for each key. Offsets 0 and 2 are replaced by offset 5. Offset 1 is replaced by offset 4. Offset 3 is replaced by offset 6.

**Key-based log compaction** is Kafka's background removal of records that have a newer record with the same key. It always keeps at least the last known value for each key within one partition. So all records for one key need to be in the same partition. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

```mermaid
flowchart LR
    T["Postgres table"] -->|"each change: key + new value or null"| L["Changelog topic"]
    L -->|"fold from offset 0"| R["Rebuilt table"]
    L -->|"cleanup, later, in background"| C["Same topic, fewer records"]
    C -->|"fold from offset 0"| R
```

The two paths end at the **same final table**.

#### Step 4: The abstract rule

Let $L$ be the changelog. **fold** means replaying it into an empty table. **compact** means removing outdated records.

$$
\text{fold}(\text{compact}(L)) = \text{fold}(L)
$$

**Why it holds:** under our two fold rules, a key's final row depends only on that key's last record. Removing earlier ones cannot change it.

The rule needs each value to be the whole new row. It also needs the reader to keep up with tombstone removal, explained below.

### First-Principles Mechanism & Misconceptions

#### Why cleanup happens late

Kafka stores a partition as a series of files called **segments**. The one currently receiving new records is the **active segment**. The active segment is never compacted. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

A background process, the **log cleaner**, rewrites older segments when certain conditions are met. A write does not erase anything at the moment it arrives. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

#### Worked example: two cleanup passes

**Pass 1.** Suppose offsets 0–4 are in older segments and 5–6 are in the active segment. In this pass, the cleaner compares only offsets 0–4.

| Offset | Record | Result | Reason |
| --- | --- | --- | --- |
| 0 | u1=free | removed | offset 2 is newer for u1 |
| 1 | u2=free | removed | offset 4 is newer for u2 |
| 2 | u1=pro | **kept** | newest u1 *among 0–4* |
| 3 | u3=free | **kept** | newest u3 *among 0–4* |
| 4 | u2=null | **kept** | newest u2; tombstone still needed |
| 5, 6 | u1=team, u3=pro | **kept** | active segment |

`u1` still appears twice. Kafka does not promise only one record per key at any moment. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

**Pass 2.** Later, offsets 0–6 are all outside the active segment, and the tombstone has been kept long enough.

- Offsets 2 and 3 are removed because 5 and 6 replace them.
- Offset 4 is removed because the tombstone has expired.
- **Survivors: offsets 5 and 6.**

The survivors are *not* renumbered to 0 and 1. Compaction keeps the order of records, and a record's offset never changes. A reader asking for a removed offset simply gets the next one that still exists. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

#### The prediction rule

For a topic using compaction only:

| Record | Prediction |
| --- | --- |
| Newest for its key, with a value | **Must** survive |
| Newest for its key, tombstone, still within its keeping period | **Must** survive |
| Still in the active segment | **Must** survive cleanup |
| Older record outside the active segment, with a newer one for its key | **May** survive or be gone |
| Expired tombstone | **May** survive or be gone |

"Newest" means the highest offset for that key, not the latest clock time written inside the value. [archive.apache.org](https://archive.apache.org/dist/kafka/0.9.0.1/scaladoc/kafka/log/package.html)

#### Run the simulation

Save this as `compact_sim.py` and run `python3 compact_sim.py`.

```python
log = [  # (offset, key, value); None means tombstone
    (0, "u1", "free"), (1, "u2", "free"), (2, "u1", "pro"),
    (3, "u3", "free"), (4, "u2", None),   (5, "u1", "team"),
    (6, "u3", "pro"),
]

def fold(records, start=None):
    table = dict(start or {})
    for offset, key, value in records:
        if value is None:
            table.pop(key, None)      # remove the row
        else:
            table[key] = value        # insert or overwrite
    return table

def compact(records, active_from, drop_tombstones=False):
    closed = [r for r in records if r[0] < active_from]
    active = [r for r in records if r[0] >= active_from]
    latest = {}
    for offset, key, value in closed:
        latest[key] = offset
    kept = []
    for offset, key, value in closed:
        if latest[key] != offset:
            continue                  # outdated
        if value is None and drop_tombstones:
            continue                  # expired tombstone
        kept.append((offset, key, value))
    return kept + active

def offsets(records):
    return [r[0] for r in records]

pass1 = compact(log, active_from=5)
pass2 = compact(pass1, active_from=7, drop_tombstones=True)
for name, records in [("full", log), ("pass1", pass1), ("pass2", pass2)]:
    print(name, offsets(records), fold(records))

saved = fold([r for r in log if r[0] < 4])     # reader stopped before 4
rest = [r for r in pass2 if r[0] >= 4]         # it returns after pass 2
print("late reader", fold(rest, start=saved))
```

Output:

```
full [0, 1, 2, 3, 4, 5, 6] {'u1': 'team', 'u3': 'pro'}
pass1 [2, 3, 4, 5, 6] {'u1': 'team', 'u3': 'pro'}
pass2 [5, 6] {'u1': 'team', 'u3': 'pro'}
late reader {'u1': 'team', 'u2': 'free', 'u3': 'pro'}
```

The simulation uses a yes/no flag where Kafka uses elapsed time.

#### Why the late reader is wrong

The first three lines agree. The last one has a **ghost row**, `u2`.

1. The reader saved a table containing `u2`, with committed offset 4 (the next record to read).
2. It stayed offline.
3. Cleanup removed the tombstone at offset 4.
4. The reader resumed and never learned about the delete.

The setting `delete.retention.ms` controls how long tombstones are kept. The default is 24 hours, and a consumer lagging longer than this setting can miss deletes. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

**Repair:** discard the saved table and rebuild from offset 0, finishing within that period.

> [!question] Checkpoint 2  
> Why does discarding the saved table matter? Would rereading from offset 0 *on top of* it be enough?

> [!check]- Answer & Why  
> It would not be enough. After pass 2 there is no record about `u2` at all, so nothing would remove the saved `u2` row. An empty starting table has no ghost to remove.

#### Misconception 1: "A compacted topic keeps every past value"

> [!question] Predict  
> After pass 2, can you answer "What was u1's first plan?" from this topic?

> [!check]- Answer & Why  
> **Refute:** no. Only `u1=team` remains for u1. The `free` and `pro` records were removed.
>
> **Repair:** compaction preserves what is needed for the *current* table. It eventually discards history, so it cannot be an **audit trail** (a complete record of who had what, and how it changed). Keep that separately, in storage that does not remove outdated records and keeps them as long as the audit requires.
>
> A reader that stays caught up can see every record as it is written. That gives no promise to a reader arriving later. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)

#### Misconception 2: "Old values vanish as soon as a newer one is written"

> [!question] Predict  
> Offset 5 (`u1=team`) has just been appended. A program reads from offset 0 and stops at the **first** record for `u1`, assuming it is current. What can go wrong?

> [!check]- Answer & Why  
> **Refute:** it can return `free` or `pro`, because outdated records may still be present.
>
> **Repair:** read through to the end and let later values overwrite earlier ones. Compaction saves space and reading work. It does not replace the fold.

#### Faded Example

A table `stock(item, qty)` has `item` as its primary key. Offsets 0–4 are in older segments, and offset 5 is in the active segment.

| Offset | Change | Key | Value |
| --- | --- | --- | --- |
| 0 | insert pen, 10 | pen | 10 |
| 1 | insert ink, 4 | ink | 4 |
| 2 | update pen to 7 | pen | 7 |
| 3 | delete ink | ink | **?** |
| 4 | insert pad, 20 | pad | 20 |
| 5 | update pen to 5 | pen | 5 |

> [!question] Complete the trace
>
> 1. Fill in the value at offset 3.
> 2. Which offsets remain after a first pass over 0–4?
> 3. Which remain after a later pass, when all six records are outside the active segment and the tombstone has expired? Assume the cleaner removes everything it is allowed to.
> 4. What table do you rebuild?

> [!check]- Answer & Why
>
> 1. **null**, a tombstone.
> 2. **2, 3, 4, 5.** Offset 0 is replaced by 2, and offset 1 by 3. Offset 5 is untouched because it is in the active segment.
> 3. **4, 5.** Offset 2 is now replaced by 5, and the expired tombstone at 3 is removed.
> 4. **pen=5, pad=20.** This matches folding all six original records.

### Contrasting Cases

| Case | Key and value | What compaction does | Verdict |
| --- | --- | --- | --- |
| Plan changelog | user ID → full new plan | keeps each user's current plan | **Good fit** |
| Stock changelog | item → full new quantity | keeps each item's current quantity | **Good fit** |
| Unique change ID as key | stable event ID → full row | finds no newer record for any ID | **Ineffective** |
| Bank deposits | account → amount of change | removes amounts needed for the total | **Non-example: corrupts the result** |

The last case deserves a trace. A **delta** is an amount of change rather than a new total.

| Records for account A | Fold rule | Balance |
| --- | --- | --- |
| +100, +50, −30 | add all | **120** |
| −30 only, after compaction | add all | **−30** |

Two ordinary repairs are to publish the full new balance (100, 150, 120), or to keep all the delta records.

**Compaction versus age-based retention:**

| Question | Compaction only | Age-based deletion |
| --- | --- | --- |
| Why is a record removed? | a newer record has its key, or it is an expired tombstone | its segment is old enough |
| Is an unchanged user's row kept? | yes | not necessarily |
| Is full history guaranteed? | no | only within the retention period |

**Other boundaries:**

- Records in a compacted topic need keys. [docs.confluent.io](https://docs.confluent.io/kafka/design/log_compaction.html)
- A topic can combine compaction with time or size limits. Then even a key's newest value can be deleted, so "must survive" no longer holds. [docs.redhat.com](https://docs.redhat.com/zh-cn/documentation/red_hat_streams_for_apache_kafka/2.6/html/kafka_configuration_tuning/managing_kafka_logs_with_delete_and_compact_policies)
- If an outdated value is appended *after* a newer one, the outdated value wins because its offset is higher.

### Exit Check (Unassisted Production)

Answer all five from memory before opening any key.

> [!question] 1. Mechanism recall  
> Explain why compaction can remove records without changing the final table. Name one reason an outdated record might still be present.

> [!check]- Answer & Why  
> With full-value records, the last record for a key decides its row, so earlier ones are unnecessary for the final result. An outdated record may remain because cleanup has not run yet, or because the relevant records are still in the active segment.

> [!question] 2. Discrimination  
> Which topics can be compacted without losing what the reader needs?
>
> - A: key = user ID, value = current email; reader wants current emails.
> - B: key = user ID, value = login time; reader wants every login.
> - C: key = cart ID, value = "added 1 item"; reader wants the item count.

> [!check]- Answer & Why  
> **Only A.** B needs history, which compaction discards. C uses deltas, so every record contributes to the answer.

> [!question] 3. Novel transfer: changing a primary key  
> Starting from u1=team and u3=pro, you run:
>
> 
>
```sql
UPDATE account SET user_id = 'u9' WHERE user_id = 'u3';
```
>
> What must the changelog receive? What happens if it receives only the `u9` record?

> [!check]- Answer & Why  
> It needs **two records**: a tombstone for `u3`, and `u9=pro`. Without the tombstone, `u3=pro` stays the newest record for `u3`. Compaction must keep it, so every rebuild contains a ghost account.

> [!question] 4. Novel transfer: an outage  
> A service keeps a saved copy of the table. It was offline for three days, and `delete.retention.ms` is 24 hours. A colleague says, "Resume from the committed offset. Compaction keeps the newest values, so we are safe." Evaluate this.

> [!check]- Answer & Why  
> **Unsafe.** Newest values are kept, but expired tombstones may have been removed. Deleted rows could remain in the saved copy. Discard the copy and rebuild from offset 0, completing within the tombstone keeping period.

> [!question] 5. Spiral link: state is a fold  
> Using the account example, fold offsets 0–5 of the **original** log. Then fold only the surviving records up to offset 5 **after pass 2**. Compare the results. What does this tell you?

> [!check]- Answer & Why
>
> - Original: **u1=team, u3=free**.
> - After pass 2: only offset 5 survives in that range, giving **u1=team**.
>
> The second table never existed at any point in the original history. Compaction preserves the result of reading to the end, **not** every intermediate table. A compacted log therefore cannot reliably show what the table looked like in the past.

**Ready to move on** when you can answer all five and explain each reason. If question 1, 3, or 5 is difficult, redo the fold in Step 2. If question 4 is difficult, retrace the late reader.

### Retention Anchors

**Primitives**

- **Changelog:** a table's changes as keyed records.
- **Key-based log compaction:** background removal of outdated records for a key.
- **Tombstone:** key plus null value, meaning delete.

**Causal edges**

- Table change → changelog record → fold → table.
- Newer record for a key → older one *may* be removed later.
- Tombstone expires → a lagging reader may miss the delete.
- Delta values + compaction → wrong totals.

**Refuted**

- ~~A compacted topic keeps every past value.~~ It keeps enough for current state and eventually discards history.
- ~~Old values vanish instantly.~~ Cleanup is lazy, so readers must handle several records per key.

**One sentence to carry forward:** *Compaction promises the destination of the fold, not the journey.*
