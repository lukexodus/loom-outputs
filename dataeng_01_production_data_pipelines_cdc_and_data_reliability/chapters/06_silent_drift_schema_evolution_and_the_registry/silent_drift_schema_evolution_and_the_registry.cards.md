---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Silent drift] A source renames `amount`, and the consumer uses a fallback lookup such as `.get("amount")`. Why can this damage rows that were previously correct?

A: The lookup returns null for the missing field, and the upsert writes that null over the good value.

Extra: Recording "not found" as "empty" turns a shape mismatch into a data change.

---

Q: [Ch06 / Silent drift] After silent null substitution, why can a revenue report look believable instead of failing?

A: `SUM` skips NULLs, so it still returns a number, only a smaller or incomplete one.

Extra: If every input in a group is NULL, `SUM` returns NULL, so partial damage is the harder case to notice.

---

Q: [Ch06 / Pipeline health] Row counts, key matching, lag and heartbeats are all healthy after a source rename. What important property is still untested?

A: Whether the field values are correct.

Extra: A row can arrive on time under the right key with its payload lost.

---

Q: [Ch06 / Strict decoding] Why must a decoder treat an absent field differently from a field that is present and null?

A: Null may be a real source value, while absence may mean that the data's shape has changed.

Extra: Check presence before emptiness and type, and report the position when a check fails.

---

Q: [Ch06 / Strict decoding boundary] `amount` changes from pesos to centavos but stays an integer. Will strict shape and type checks catch it?

A: No. The meaning changed while the shape and type stayed valid.

Extra: Catching this needs a semantic contract or a value-level check, such as reconciliation against the source.

---

Q: [Ch06 / Stop safely] A strict consumer stops on an undecodable event. Why should raw capture keep running?

A: It preserves the events needed to repair and catch up after the consumer is fixed.

Extra: The stall trades freshness for correctness, so its lag must raise a visible alert.

---

Q: [Ch06 / Repair] Why can replaying corrected events leave damaged rows unchanged when the sink applies only `incoming_position > stored_position`?

A: The correction has the same position as the damaged write, so the guard rejects it.

Extra: Plan a scoped repair that permits the same position without letting older events overwrite newer rows.

---

Q: [Ch06 / Avro resolution] What is the difference between the jobs of the writer schema and the reader schema?

A: The writer schema tells how to parse the bytes; the reader schema determines the shape the application receives.

Extra: Choosing a new reader schema never changes how old bytes were encoded.

---

Q: [Ch06 / Avro defaults] The reader expects `currency`, but the writer schema has no such field. The writer defines other defaults. Which default can supply `currency`?

A: Only the reader schema's default for `currency`.

Extra: Without that reader default, Avro resolution raises an error.

---

Q: [Ch06 / Rename plus default] A writer renames `region` to `area`. An old reader has `region` with default `"unknown"` and no matching alias. What does it receive?

A: `region = "unknown"`, while the written `area` value is ignored.

Extra: Decoding succeeds, but a default has quietly replaced real data.

---

Q: [Ch06 / Avro vs closed JSON Schema] A producer adds a property the consumer's schema does not declare. How do an Avro reader and a closed JSON Schema validator differ?

A: The Avro reader ignores the writer-only field; the closed JSON Schema rejects the document.

Extra: An open JSON Schema would allow it, so check the content model before applying a compatibility rule.

---

Q: [Ch06 / JSON Schema defaults] A missing property has a `default` in a JSON Schema. Why should a consumer not expect standard validation to fill it?

A: Validation judges the document and does not reshape it.

Extra: Some libraries offer default filling as extra behavior, so do not mistake it for validation.

---

Q: [Ch06 / Replay determinism] The bytes and writer schema are unchanged, but a backfill produces different values from the first run. Which schema change can explain this?

A: A changed default in the reader schema for a field the old bytes do not contain.

Extra: Reproducible output requires controlling the reader schema as well as the input data.

---

Q: [Ch06 / Compatibility direction] What distinguishes backward compatibility from forward compatibility?

A: Backward means a new reader reads old data; forward means an old reader reads new data.

Extra: Each verdict is about a particular reader and writer pair.

---

Q: [Ch06 / Add a field] A new schema adds `channel`. What lets the new reader decode old records?

A: A default for `channel` in the new schema.

Extra: Passing decode does not prove that the default truthfully describes historical records.

---

Q: [Ch06 / Remove a field] A new schema removes `coupon`. What lets old readers decode the new records?

A: A default for `coupon` in the old schema.

Extra: A default added only to the new schema cannot help a program still using the old one.

---

Q: [Ch06 / Widening] A field changes from Avro `int` to `long`. Which compatibility direction fails?

A: Forward: an old `int` reader cannot resolve data written as `long`.

Extra: Backward passes, and the forward verdict does not depend on whether a particular value would fit in an `int`.

---

Q: [Ch06 / Nullable vs default] A new Avro reader adds a `["null", "string"]` field with no default. Why does reading old records fail?

A: Allowing null does not supply a value when the writer had no such field.

Extra: An explicit null default does supply one.

---

Q: [Ch06 / Alias boundary] A new schema renames `total` to `amount` and declares `total` as an alias. Why does this alone not help an old reader of new data?

A: The old reader expects `total` and has no alias telling it to read `amount`.

Extra: An alias on the new reader rescues the backward direction, not automatically the forward one.

---

Q: [Ch06 / Upgrade order] A schema change is backward compatible only. Which side should upgrade first?

A: Consumers.

Extra: New consumers can read old data, but old consumers may fail on new data.

---

Q: [Ch06 / Forward-only rollout] Producers have upgraded for a forward-only change. What must happen before consumers upgrade?

A: The old data they would otherwise read must be drained.

Extra: Forward compatibility does not promise that the new reader can decode old records, so later replay also needs checking.

---

Q: [Ch06 / Transitive compatibility] v1 lacks `region`, v2 adds it with a default, and v3 removes that default. Why can v3 pass a check against v2 but fail a full replay?

A: v2 records contain `region`, but v1 records do not, and the v3 reader can no longer fill it.

Extra: Replay with v3 requires checking it as reader against every writer version still stored.

---

Q: [Ch06 / Compatibility checker] A checker treats `"default": null` as "no default". What is its logic error?

A: It tests the default's value instead of whether the `default` key is present.

Extra: Null, zero, false and empty string can all be intentional defaults.

---

Q: [Ch06 / Checker safety] Why should a compatibility checker raise an error on a schema construct it does not support?

A: A pass would claim a safety result that the checker never established.

Extra: "Unknown" must block the gate, not count as compatible.

---

Q: [Ch06 / Schema identity] During a backfill, why must a consumer use each message's schema ID instead of decoding everything with the latest writer schema?

A: Each record must be parsed with the exact schema that wrote its bytes.

Extra: The consumer may choose the latest schema as its reader, which is a separate role.

---

Q: [Ch06 / Version vs ID] What is the difference between schema version 2 and schema ID 2 in the chapter's registry?

A: A version counts within one subject; an ID identifies a schema across the registry.

Extra: Never infer one number from the other.

---

Q: [Ch06 / Unknown schema ID] A consumer cannot fetch the schema for a message's ID. Why must its saved offset not move past that message?

A: Advancing would mark an unapplied record as processed, and normal resumption would skip it.

Extra: Stop, restore access to the exact schema, then retry.

---

Q: [Ch06 / Schema retention] You are about to replay two years of records. What registry condition must you verify for the schema IDs in that range?

A: Every one can still be fetched.

Extra: Schemas must live at least as long as the records that need them.

---

Q: [Ch06 / Registry boundary] A schema passes registration. Why can the registry still not guarantee that the pipeline's results are correct?

A: It compares schema compatibility, not the meaning of the values or how they are applied.

Extra: Duplicate-safe results still require an idempotent sink.

---

Q: [Ch06 / DDL under CDC] A source adds a defaulted column, but the CDC copy's old rows do not receive the value. Why?

A: In this CDC model, the schema change alone emits no row events for those existing rows.

Extra: A backfill through source updates sends the values as ordered row events.

---

Q: [Ch06 / CDC drift detection] A table was altered an hour ago, but a metadata-comparison detector has raised nothing. How can this happen even for a change it can detect?

A: No relevant row has arrived with the new table description.

Extra: A quiet table can hide DDL from an event-driven detector.

---

Q: [Ch06 / Detector boundary] Why is comparing CDC table descriptions insufficient to catch a source default change in the chapter's pipeline?

A: Those descriptions do not include defaults.

Extra: Nullability changes are also invisible to it, so review the planned DDL at a migration gate.

---

Q: [Ch06 / Cost of stopping] A CDC consumer stops on drift and stops acknowledging progress. What source-side risk grows during the pause?

A: Retained log storage.

Extra: Alert on retention too, because a safe stop can become a source disk problem.

---

Q: [Ch06 / Breaking rename] Why is deploying a renamed field to all services "at once" still unsafe?

A: Old messages and still-running old servers can use the old name alongside new code using the new one.

Extra: Expand, migrate, then contract keeps every active reader supplied during the overlap.

---

Q: [Ch06 / Migration strategy] A field must keep its name but change to an incompatible type. What migration approach fits?

A: Publish to a new versioned stream and migrate consumers to it.

Extra: A new topic separates the formats but does not make duplicate processing safe.

---

Q: [Ch06 / Copy job] During a column rename, why can `WHERE new IS NULL` miss rows that still need synchronization?

A: A non-null `new` value can be stale if only `old` was updated afterward.

Extra: While `old` is authoritative, test for disagreement, for example `new IS DISTINCT FROM old`.

---

Q: [Ch06 / Fallback read] In Python, `row.get("new") or row.get("old")` sees `new = 0` and no `old` key. What goes wrong?

A: It returns `None`, because `or` treats the valid zero as false.

Extra: Choose the field by key presence, not truthiness.

---

Q: [Ch06 / Contract phase] Writers have stopped maintaining the old column, but the old-to-new copy job is still enabled. What is the danger?

A: The job can overwrite newer values in `new` with stale values from `old`.

Extra: Retire synchronization before the old column stops being current.

---

Q: [Ch06 / Contract gate] New consumers are live. Why is that not enough to remove the old field?

A: Some old consumer may remain, or the window for needing the old field may still be open.

Extra: Confirm every consumer and the end of the window before contracting.
