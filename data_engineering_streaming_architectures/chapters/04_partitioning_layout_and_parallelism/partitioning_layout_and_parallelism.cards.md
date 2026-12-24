---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch04]
status: draft
---

Q: [Columnar Files / Layout Choice] A service fetches and updates one complete order at a time by ID. Why is a columnar file a poor fit compared with row storage?
A: The record's fields are spread across separate column chunks, while row storage keeps them together.
Extra: Columnar layout pays off when reading few columns from many rows.

---

Q: [Columnar Files / Pushdown Types] How does column pushdown differ from predicate pushdown in what each one avoids reading?
A: Column pushdown avoids unused columns. Predicate pushdown can avoid data that the filter rules out.
Extra: A query can get column savings even when its filter skips nothing.

---

Q: [Columnar Files / Footer Statistics] A row group has `min=10`, `max=500` for `amount`, and the filter is `amount = 42`. Why can't the reader skip it using these statistics?
A: 42 lies inside the range, so the statistics cannot prove that no row matches.
Extra: A range shows that a match is possible, not that one exists.

---

Q: [Columnar Files / NULL Statistics] A row group has 1,000 rows and `coupon` has a NULL count of 1,000. What can the reader do for `WHERE coupon IS NOT NULL`?
A: Skip the row group.
Extra: A NULL count equal to the row count proves that no non-NULL value exists there.

---

Q: [Columnar Files / Sort Order] Why does writing rows ordered by `order_date` usually improve skipping for date filters?
A: Each row group covers a narrower date range with less overlap, so more groups can be ruled out.
Extra: The gain is for filters related to the sort order. Other columns may stay widely spread.

---

Q: [Columnar Files / Verifying Pushdown] A query plan lists a pushed-down predicate. Why is that not enough to claim that data was skipped?
A: It shows the filter reached the reader, not that the statistics ruled anything out.
Extra: Confirm with the footer statistics and the read log.

---

Q: [Columnar Files / Code] Using `pyarrow.parquet as pq`, write a call that reads only `amount` from `orders.parquet` where `region` equals `"NCR"`.
A: `pq.read_table("orders.parquet", columns=["amount"], filters=[("region", "=", "NCR")])`
Extra: `columns` selects what is returned, and `filters` gives the reader a predicate it can use for skipping.

---

Q: [Table Partitioning / Pruning] A table is partitioned by `event_date`, but a query filters only on `user_id`, which cannot be mapped to the date. Why does no partition get pruned?
A: Any date partition could contain that user.
Extra: Handle secondary filters with sorting or bucketing.

---

Q: [Table Partitioning / Key Cardinality] A table receives 10,000 MB per day, spread evenly over 10,000 customers. What goes wrong if it is partitioned by date and `customer_id`?
A: Each daily partition holds only about 1 MB, creating many small files whose opening overhead dominates.
Extra: Compute data per partition before choosing the key.

---

Q: [Table Partitioning / Commit Frequency] A date-partitioned job commits one new file every minute. Why can it have a small-files problem despite a good partition key?
A: It adds 1,440 files to each full day's partition.
Extra: The write pattern controls file count too, so compaction is needed.

---

Q: [Table Partitioning / Compaction vs Repartitioning] What does file compaction change, and how does this differ from changing the partition key?
A: Compaction merges small files without changing rows. A new partition key changes how rows are grouped.
Extra: Compaction fixes file size, not a mismatch between the key and the query filters.

---

Q: [Table Partitioning / Safe Reruns] A rerun has only the late-arriving rows for 5 January. Why is replacing that date's partition with its output unsafe?
A: The replacement would drop the existing rows that are absent from the rerun input.
Extra: Replace a partition only when the input covers everything it should contain.

---

Q: [Partitioned Logs / Ordering Scope] Events A and B are in different partitions of one topic. Why can't their offsets tell you which was sent first?
A: Each partition is an independent log with its own offsets.
Extra: Events that need a relative order must share a partition.

---

Q: [Partitioned Logs / Partition Expansion] A key has `hash(key) = 10`. What happens to its routing when the partition count grows from 4 to 6?
A: New records move from partition 2 to partition 4, while old records stay in partition 2.
Extra: The key's history is now split, so ordering across the change is not guaranteed by the log.

---

Q: [Partitioned Logs / Retries] One producer sends batches 1 then 2 to the same partition. How can unsafe retries reverse them?
A: Batch 1 fails, batch 2 succeeds while still in flight, and the retry appends batch 1 after it.
Extra: In Kafka, idempotence preserves this order with at most 5 in-flight requests per connection.

---

Q: [Partitioned Logs / Key Design] Each account's deposits and withdrawals must be processed in order, but different accounts are independent. What should the record key be?
A: The account ID.
Extra: This assumes stable key bytes, hash and partition count, plus retry-safe production.

---

Q: [Consumer Groups / Parallelism Ceiling] A topic has 6 partitions and its consumer group has 8 busy-capable consumers. How many sit idle?
A: At least 2.
Extra: Each partition has one owner per group. This ceiling does not apply to share groups.

---

Q: [Consumer Groups / Group Isolation] Billing and fraud detection must each receive every event. Should their consumers share a group or use separate groups?
A: Separate groups.
Extra: Members of one group split partitions, while each group tracks its own committed offsets.

---

Q: [Consumer Groups / Replay After Failure] The committed offset is 100. A consumer processes offsets 100–129, then crashes before committing. Where does the new owner resume?
A: At offset 100, so those 30 records are processed again.
Extra: Make processing idempotent so that replay does not duplicate effects.

---

Q: [Consumer Groups / Assignment Rule] Why can two assignment rules cause different amounts of disruption for the same membership change?
A: They can move different numbers of partitions between owners.
Extra: Keeping existing ownership where possible reduces handoffs.

---

Q: [Shuffles / Purpose] Why does a group-by on `customer_id` need a shuffle when one customer's rows start on several workers?
A: Rows or partial subtotals with the same key must meet to produce one result.
Extra: Combining before the shuffle reduces what must travel.

---

Q: [Skew / Stage Time] Four workers process 100, 100, 100 and 900 equally costly rows in parallel. Why is the average of 300 a misleading guide to stage time?
A: The stage waits for the worker with 900 rows.
Extra: Judge skew by the busiest worker's load.

---

Q: [Hot Keys / Salted Aggregation] Why does a salted sum need a second aggregation by the original `key`?
A: Salting splits one key into several `(key, salt)` subtotals that must be recombined.
Extra: First spread the load, then restore the logical grouping.

---

Q: [Hot Keys / Exact Average] Two salted groups have `(sum, count)` of `(10, 2)` and `(50, 8)`. What is the exact overall average?
A: `(10 + 50) / (2 + 8) = 6`
Extra: Averaging the two averages gives 5.625 because it ignores their different row counts.

---

Q: [Hot Keys / Mergeability] Why can salted partial sums give an exact total while partial medians cannot generally give an exact median?
A: Sums combine exactly, but partial medians discard information about the full value distribution.
Extra: Check that partial results can be merged exactly before salting.

---

Q: [Hot Keys / Stable Salt Code] With `zlib` imported, write an 8-way salt for string `event_id` that stays the same across reruns.
A: `salt = zlib.crc32(event_id.encode()) % 8`
Extra: Python's built-in `hash()` of a string can differ between processes, and any salt choice still needs a load check.
