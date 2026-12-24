---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch02]
status: draft
---

Q: [Ch02 · Event Design] Why can a complete event history rebuild current state, while the current state alone cannot rebuild the history?

A: Current state keeps only the result, and overwrites discard the earlier values that led to it.

Extra: Replay is only as complete as the events you captured and still keep.

---

Q: [Ch02 · Event Design] A customer changes delivery address. You want the change both queryable as "what happened" and as "where do we ship now." Which record is appended and which is updated?

A: Append an address-changed event, and update the customer's current-state record.

Extra: An event describes a moment that stays true, while current state describes how things are now.

---

Q: [Ch02 · Grain] A table has been proposed with columns but no grain sentence. Why can't you yet say what `COUNT(*)` means?

A: You don't know which occurrence, of which thing, one row stands for.

Extra: State it as "one record per [occurrence] of [thing]" before choosing identity and fields.

---

Q: [Ch02 · Grain] You store daily sales totals only. Later someone asks for sales by hour. Can this data answer it?

A: No. Detail that was never captured cannot be derived from the totals.

Extra: Fine grain can be rolled up later, but the reverse needs another source that kept the detail.

---

Q: [Ch02 · Event Identity] A producer times out and resends a payment event. What must be true of the event ID for deduplication to work?

A: The resend must carry the same ID as the original attempt.

Extra: An ID generated per send identifies the transmission, not the occurrence. A stable ID also does nothing unless something deduplicates on it.

---

Q: [Ch02 · Event Time] A phone records a purchase offline at 23:58 Monday and uploads it Tuesday morning. Which day's sales should it count toward when reporting when purchases happened?

A: Monday, using the event-time field.

Extra: Arrival time measures delivery, and event time is only as accurate as the source clock.

---

Q: [Ch02 · Fact Grain] A $10 order-level shipping fee is copied onto each of an order's 3 line-item rows. What does `SUM(shipping_fee)` return for that order, and why?

A: $30, because a coarse-grain value is repeated on every finer-grain row.

Extra: Keep the measure in a table at its own grain, or allocate it across lines so the parts add to $10.

---

Q: [Ch02 · Star Schema] Why must a dimension's join key be unique before you join a fact table to it?

A: A unique key gives each fact row at most one match, so rows cannot fan out.

Extra: "At most one" still allows zero matches, which an inner join silently drops.

---

Q: [Ch02 · Fact Joins] An order has 2 payment rows and 3 shipment rows. You join both fact tables on `order_id` and then sum payments. What goes wrong?

A: The join makes 6 rows, so each payment is counted 3 times.

Extra: Aggregate each fact to the shared grain first, then join.

---

Q: [Ch02 · Additivity] One sale is 1 unit at $10 and another is 9 units at $1 each. What is the average price per unit sold?

A: $1.90, which is $19 of revenue divided by 10 units.

Extra: Averaging the two row prices gives $5.50 because it weights rows equally instead of units.

---

Q: [Ch02 · Additivity] Why is "it is numeric" not enough to justify summing a column?

A: A sum is meaningful only if the measure is additive over that grouping and the rows don't repeat it.

Extra: Recompute non-additive measures such as ratios from their additive parts.

---

Q: [Ch02 · Modeling Trade-off] When would you favor a normalized model, and when a star schema?

A: Normalize for transactional writes. Consider a star for analytical reads.

Extra: The choice follows the workload, so "most normalized" is not automatically best.

---

Q: [Ch02 · Versioned Dimensions] A customer's city changes on March 1. Which join gives January orders the city in effect when they were placed?

A: An as-of join that matches each order's event time to the version valid at that moment.

Extra: Joining to the open version instead answers "what is the city now?"

---

Q: [Ch02 · Validity Intervals] One version ends at `2026-03-01 00:00` and the next starts then. Which one matches an order placed exactly at that instant?

A: The new one, because `valid_from` is included and `valid_to` is excluded.

Extra: Half-open intervals let periods touch without overlapping.

---

Q: [Ch02 · As-Of Joins] Why is `BETWEEN valid_from AND valid_to` wrong for touching version periods?

A: `BETWEEN` includes both ends, so a boundary timestamp matches two versions.

Extra: Use `t >= valid_from AND (t < valid_to OR valid_to IS NULL)`.

---

Q: [Ch02 · As-Of Joins] Orders placed under each customer's latest version vanish from an as-of join. Which condition was probably forgotten?

A: `OR valid_to IS NULL`, which lets the open version match.

Extra: `t < NULL` is not true in SQL. Keep the `OR` in parentheses with the end-time test.

---

Q: [Ch02 · Version Updates] Why must closing the old version and opening the new one happen in one transaction?

A: Otherwise a reader or a failure can see the change half done, with no open version or with two.

Extra: Which of the two appears depends on the order of the writes.

---

Q: [Ch02 · Validating History] After adding an as-of join, total revenue matches the source. Why is that not enough to validate revenue by city?

A: Revenue can be assigned to the wrong city while the grand total stays the same.

Extra: Check group totals against known cases, and check that each covered order matches exactly one version.

---

Q: [Ch02 · Version Updates] A statement meant to close a customer's open version affects 0 rows. What should you do before moving on?

A: Find out why, such as a change already applied, a wrong key, or a missing open version.

Extra: An expected no-op and a lost change can look identical from the row count alone.

---

Q: [Ch02 · Compatibility] What is the difference between backward and forward compatibility?

A: Backward means new readers read old data. Forward means old readers read new data.

Extra: The direction is named from the schema change: looking back at old data, or ahead to new data.

---

Q: [Ch02 · Rolling Deployment] Why do you check both compatibility directions during a rolling deployment?

A: Old and new versions run at once, so each may read data written by the other.

Extra: This applies when both versions produce to and consume from the shared stream.

---

Q: [Ch02 · Schema Evolution] Under what two conditions is adding a field safe in both directions?

A: New readers have a default for it, and old readers tolerate the unknown field.

Extra: The first gives backward compatibility and the second gives forward compatibility.

---

Q: [Ch02 · Replay] You deploy a new schema and replay a year-old log. Why must the new reader still handle the old schema?

A: The stored bytes were not upgraded. The new code is interpreting old records.

Extra: Check compatibility against every version still retained, not only the previous one.

---

Q: [Ch02 · Consumer Failure] A consumer meets an old record lacking a required field with no default, and it commits only after success. Why does the backlog grow?

A: It keeps failing on that record, so the offset cannot safely advance while new records arrive.

Extra: Skipping the record moves the consumer forward but needs a deliberate way to preserve and repair it.

---

Q: [Ch02 · Data Contracts] Why enforce the contract at the producer before append, not only in consumers?

A: It keeps invalid records out of the log, where every current reader and future replay would meet them.

Extra: The check should block both incompatible schemas and records that don't satisfy the schema.

---

Q: [Ch02 · Data Contracts] A producer keeps `amount_cents` as an integer but starts sending whole dollars. Will a structural check catch it?

A: No. The shape and type are still valid, but the meaning changed.

Extra: Catching this needs semantic rules, tests or reconciliation, and a new field name is safer than redefining an old one.
