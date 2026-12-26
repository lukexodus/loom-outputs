## Chapter 6 Synthesis: Silent Drift: Schema Evolution and the Registry

**The chapter in one line:** data changes shape, and your job is to catch the change *before* release, survive it *safely* if it arrives anyway, and remember that the right shape does not mean the right value.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["A shape change is planned<br/>producer code or ALTER TABLE"] --> B{"Checked before release?"}

    B -->|"yes"| C["Classify the change<br/>add, remove, rename, retype"]
    C --> D["Check compatibility<br/>which reader meets which writer"]
    D --> E{"Registry or migration gate"}
    E -->|"accepted"| F["Roll out in a safe order"]
    E -->|"rejected"| G["Redesign<br/>expand, migrate, contract<br/>or versioned stream"]
    G --> D

    B -->|"no"| H["Schema drift reaches the reader<br/>under CDC, DDL alone sends no row event"]
    H --> I{"How does the reader react?"}
    I -->|"tolerant lookup"| J["NULL replaces good values<br/>believable wrong total"]
    I -->|"strict decode or drift detector"| K["Stop and keep the offset<br/>lag grows, alert fires"]
    J --> L["Fix the cause and repair from raw events<br/>plan around the position guard"]
    K --> L

    F --> M["Decode each record<br/>writer schema from ID, resolved to reader schema"]
    L --> M
    M --> N["Shape is handled<br/>meaning still needs its own checks"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when… | Think of B when… | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Backward / **B:** Forward | New readers must read old data, so consumers go first | Old readers must read new data, so producers may go first | The deploy order creates a reader that cannot decode |
| **A:** Previous-version check / **B:** Transitive check | Only neighboring versions can ever meet | Old records are retained or replayed | A replay fails on a version nobody checked |
| **A:** Nullable / **B:** Defaulted | A written value is allowed to be null | The reader needs a value the writer never wrote | A "nullable" field with no default causes a decode error |
| **A:** Alias / **B:** Default | The same value was written under an old name | No value exists and the stand-in is true | A rename hides behind a made-up value |
| **A:** Tolerant lookup / **B:** Strict decoding | A field is truly optional and its absence has a defined meaning | A field is required | NULL silently overwrites good data |
| **A:** Migration gate / **B:** Drift detector | The source has not changed yet | A changed row description has arrived | You rely on detection for something you could have prevented |
| **A:** Registry check / **B:** Strict decoding | A new schema is being registered | An actual message is being read | You assume the registry inspects your messages |
| **A:** Expand, migrate, contract / **B:** Versioned stream | Old and new fields can live side by side | The same name must carry an incompatible type | Old readers break during the change |
| **A:** Schema ID / **B:** Subject version | Finding the exact writer schema | Tracking one subject's history | You decode with the wrong schema |
| **A:** Compatible / **B:** Correct | The reader can decode the record | The decoded value means what you think | Every check passes and the report is wrong |

### Interleaved Practice Set

> [!question] Problem 1: The replay that worked yesterday  
> A payment schema has three versions:
>
> - **v1:** `payment_id`, `amount`
> - **v2:** adds `currency` with default `"PHP"`
> - **v3:** keeps `currency` but removes its default
>
> The registry checks backward compatibility against the **previous version only**. A consumer adopts v3 as its reader schema and replays all retained records.
>
> 1. Was v3 accepted?
> 2. What happens during the replay?
> 3. What is the smallest safe fix?

> [!check]- Answer & Why
>
> 1. **Yes.** A v3 reader can read v2 data, because v2 writers always wrote `currency`.
> 2. **It fails on the first v1 record it meets.** v1 never wrote `currency`, and the v3 reader has no default. A strict consumer stops and does not move its offset past that record.
> 3. **Use v2 as the reader schema again.** It reads v1 (fills `"PHP"`), v2 and v3 records. The consumer chooses its reader schema, and it does not have to be the latest one.
>
> First confirm that `"PHP"` is **true** for every v1 payment. Then turn on transitive backward checking so that a similar change is rejected at registration.

> [!question] Problem 2: The quiet hour  
> A copied table holds three payments: 200, 300 and 500 pesos. Someone renames the source column `amount` to `total_amount`. For one hour, nothing writes to the table. Then the 300 and 500 rows get a status update.
>
> The consumer reads `row.get("amount")` and upserts the result.
>
> 1. What does the consumer learn during the quiet hour?
> 2. What total does the copy report afterward?
> 3. Would strict decoding and a row-count check behave differently from each other?
> 4. How should the change have been shipped?

> [!check]- Answer & Why
>
> 1. **Nothing.** DDL is not a row event, so the copy stays as it was.
> 2. **200 instead of 1000.** The two updated rows get NULL, and `SUM` skips them.
> 3. **Yes.** The row count stays at 3 and looks healthy. Strict decoding raises on the missing field, rolls back and holds the offset.
> 4. **Expand, migrate, contract.** Add `total_amount`, keep both columns in agreement, move every consumer, then remove `amount`. The drift detector must be prepared to accept the added column before rows with the new shape arrive.
>
> **Repair warning:** if the tolerant consumer already saved those event positions, a `>` guard will block a correction at the same position. Plan the repair from raw events deliberately.

> [!question] Problem 3: One proposal, three changes  
> The old schema has `id`, `amount` (long), and `note` (null or string, **no default**).
>
> The new schema has `id`, `amount` (double), and `channel` (string, default `"web"`). It drops `note`.
>
> Using Avro rules, which directions pass, and who deploys first? Is anything still risky?

> [!check]- Answer & Why  
> **Backward passes** (`reader=new, writer=old`):
>
> - A long can be promoted to a double.
> - The new reader ignores `note`.
> - `channel` is filled from its default.
>
> **Forward fails** (`reader=old, writer=new`):
>
> - A double cannot be read as a long.
> - The old reader needs `note`, which is no longer written and has no default. Being nullable does not help.
>
> So **consumers deploy first**.
>
> **Remaining risks:**
>
> - `"web"` may be false for old records.
> - A double can round money values.
> - Rolling consumers back after producers have upgraded is unsafe, because new records remain in the log and the old reader cannot decode them.

> [!question] Problem 4: The shortcut backfill  
> You need to reprocess a year of records. A teammate says, "Skip the ID lookups and decode everything with the latest schema."
>
> Also, the reader default for `region` has changed from `"NCR"` to `"unknown"` since the first run.
>
> What would you check or change before starting?

> [!check]- Answer & Why
>
> - **Reject the shortcut.** The writer schema tells Avro how to cut the bytes. The wrong one can cause an error or, worse, plausible wrong values.
> - **Confirm that every schema ID in the range can be fetched.** An unknown ID means stop and keep the offset.
> - **Expect different output from the same bytes.** Records without `region` used to become `"NCR"` and will now become `"unknown"`. Decide which is intended before overwriting anything.
> - **Check the sink.** It must be idempotent, so repeats do not count twice. Its position guard must also allow any correction you actually intend.
>
> Matching row counts would not reveal the `region` difference.

### Novel Transfer Challenge

> [!question] The vaccine refrigerators  
> Thousands of refrigerator sensors send `temp` as a **long in tenths of a degree Celsius**, so `45` means 4.5 °C. New firmware should send degrees as a **double**, such as `4.5`.
>
> - Firmware updates will take weeks.
> - Some consumers will upgrade late.
> - A year of readings must stay replayable for audits.
> - An alert fires when the temperature leaves the 2–8 °C range.
>
> A teammate says, "Keep the name `temp` and change it to double. A new reader can promote old longs, so backward compatibility passes."
>
> 1. What is wrong with this proposal?
> 2. Design a safe rollout.
> 3. What must remain true after the old field is no longer written?

> [!check]- Answer & Why  
> **1. It is decodable but wrong.**
>
> - An old `45` becomes `45.0` °C, which triggers a false alarm.
> - Old readers expecting a long cannot read the new double.
> - A compatibility checker sees types, not units.
>
> **2. Expand, migrate, contract, using a new name.**
>
> - **Expand:** add `temp_celsius` as null or double with default `null`, and keep `temp`. This passes both directions between these two versions.
> - **Prepare consumers:** use `temp_celsius` when it is not null, and otherwise use `temp / 10`.
> - **Upgrade firmware:** new devices write **both** fields from the same reading, at the same precision.
> - **Contract:** stop writing `temp` only after every consumer is confirmed to use `temp_celsius`, all devices are upgraded and the agreed window has closed.
>
> Do not write `new_value or temp / 10`. A real reading of `0.0` counts as false in that expression, and a near-freezing fridge is exactly what you must not miss. Test with `is not None`.
>
> A versioned stream is also a valid design, especially if the name `temp` had to be kept. It still needs a plan for old devices, old consumers and duplicates.
>
> **3. Old records must still mean the same thing.**
>
> - The audit reader keeps both `temp` and `temp_celsius`, each with a default, plus the divide-by-10 rule.
> - Dropping `temp` from that reader would turn old readings into `null` without an error.
> - Every old writer schema ID must remain fetchable.
>
> **Operational point:** if strict decoding stops the alert consumer, fridges are no longer being monitored through it. Keep raw capture running, alert on the stall itself and have a fallback way to check temperatures.
