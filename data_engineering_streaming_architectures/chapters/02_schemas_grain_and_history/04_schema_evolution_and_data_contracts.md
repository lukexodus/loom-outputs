## Schema Evolution and Data Contracts

### Advance Organizer

**Where this fits:** Chapter 2 is about what a record *means*. This unit asks what happens when the **shape** of that record has to change while the pipeline keeps running.

**Three refreshers**

- **Event design (ch02.it01):** an event needs a stable identity, an event time, and a declared grain (what exactly one record stands for).
- **State is a fold (ch01.it02):** current state comes from applying a function to each record in the log, in order.
- **Bytes on disk (ch00.it05):** appending a record stores serialized bytes, and later changes to your code do not alter those bytes.

**Words used in this unit**

| Term | Plain meaning |
| --- | --- |
| **Field** | One named entry in a record, such as `amount_cents` |
| **Schema** | The list of fields, their types, and any fallback values |
| **Writer** | Code that turns a record into bytes (here, a Kafka producer) |
| **Reader** | Code that turns bytes back into a record (here, a consumer) |
| **Rolling deployment** | Upgrading running copies of a program a few at a time, so old and new code run together |

**The problem:** you cannot upgrade every writer, every reader, and every stored record at the same instant.

### Entry Prediction

> [!question] Commit before reading on  
> An `orders` topic holds records shaped `{order_id, amount_cents}`. A team adds a **required** field, `currency`, meaning it has no fallback value. During the rollout, old and new writers and readers all run at once. A reader ignores fields it does not know.
>
> Which fails?
>
> - (a) Old reader, new record
> - (b) New reader, old record
> - (c) Both
> - (d) Neither

> [!check]- Answer & Why  
> **(b).** The new reader requires `currency`, but old records never contained it, and there is nothing to substitute.
>
> (a) succeeds because the old reader never asks for `currency` and ignores the extra field.

### Intuition to Formalism (Concreteness Fading)

**Concrete: one log, two versions**

Call the original schema **v1** and the changed one **v2**. Halfway through a rolling deployment, the log might look like this:

| Offset | Written by | Stored record |
| --- | --- | --- |
| 0 | v1 writer | `{"order_id": "A1", "amount_cents": 450}` |
| 1 | v1 writer | `{"order_id": "A2", "amount_cents": 300}` |
| 2 | v2 writer | `{"order_id": "A3", "amount_cents": 700, "currency": "USD"}` |
| 3 | v1 writer | `{"order_id": "A4", "amount_cents": 250}` |

**Representational: four possible meetings**

```mermaid
flowchart LR
  W1["Old writer v1"] -->|"appends v1 records"| L["orders topic: v1, v1, v2, v1"]
  W2["New writer v2"] -->|"appends v2 records"| L
  L -->|"sees v1 and v2"| R1["Old reader v1"]
  L -->|"sees v1 and v2"| R2["New reader v2"]
```

Two reader versions times two record versions gives four pairs. Old with old and new with new are easy. The two **mixed** pairs need names:

- **Backward compatibility:** a **new reader** can read **old data**.
- **Forward compatibility:** an **old reader** can read **new data**.

Both are judged from the new schema's point of view: it looks *backward* at records already written, and *forward* to meeting code that predates it.

**Worked example: add `currency` with a fallback**

A **field default** is a value declared in the reader's schema, to be used when the incoming record does not have that field. Here v2 declares `currency` with default `"USD"`.

| Step | Pair | What the reader does | Why |
| --- | --- | --- | --- |
| 1 | v2 reader, v1 record | Fills in `"USD"` | The field is absent and a default exists |
| 2 | v1 reader, v2 record | Ignores `currency` | v1 never asks for it |
| 3 | Verdict | Backward **and** forward compatible | Both mixed pairs can be read |

The default is also a **factual claim**: "every record without a currency was in USD." If some old orders were in euros, the code runs and the answer is wrong.

**Runnable experiment**

Save this as `compat.py` and run `python3 compat.py`.

```python
def read(record, schema):
    result = {}
    for name, rule in schema.items():
        if name in record:
            if type(record[name]) is not rule["type"]:
                return "FAIL: wrong type for " + name
            result[name] = record[name]
        elif "default" in rule:
            result[name] = rule["default"]
        else:
            return "FAIL: missing " + name
    return result

v1 = {"order_id": {"type": str},
      "amount_cents": {"type": int}}

v2_required = {"order_id": {"type": str},
               "amount_cents": {"type": int},
               "currency": {"type": str}}

v2_default = {"order_id": {"type": str},
              "amount_cents": {"type": int},
              "currency": {"type": str, "default": "USD"}}

old_record = {"order_id": "A1", "amount_cents": 450}
new_record = {"order_id": "A3", "amount_cents": 700, "currency": "EUR"}

print("old reader, new record:", read(new_record, v1))
print("required, old record:  ", read(old_record, v2_required))
print("default, old record:   ", read(old_record, v2_default))
```

**Output**

```text
old reader, new record: {'order_id': 'A3', 'amount_cents': 700}
required, old record:   FAIL: missing currency
default, old record:    {'order_id': 'A1', 'amount_cents': 450, 'currency': 'USD'}
```

Look closely at the first line. The old reader "succeeds", but it has silently dropped `EUR`. If it adds 700 into a USD total, the total is wrong. **Readable does not mean correct.**

**Abstract: the invariant rule**

For a reader schema and the schema a record was written with, matching fields by name:

| Field appears in | Result in this model |
| --- | --- |
| Both, same type | Copy the value |
| Both, different type | **Fail** |
| Writer only | Ignore it |
| Reader only, with default | Use the default |
| Reader only, no default | **Fail** |

A change is safe for a given reader-writer pair only if no field lands in a **Fail** row.

### First-Principles Mechanism & Misconceptions

**Why this happens**

A deployment changes **code**. It does not change **bytes already appended**. Compatibility is therefore settled each time a reader meets a record, possibly long after it was written.

This gives a safe upgrade order:

| The change is | Upgrade first | Reason |
| --- | --- | --- |
| Backward compatible only | Readers (all of them) | New readers handle old data, but old readers cannot handle new data |
| Forward compatible only | Writers | Old readers handle new data, but new readers cannot handle old data |
| Both | Either | Every pair works |

"Writers first" has a catch. New readers still cannot be deployed safely while old records remain to be read, including during a replay.

**Misconception 1: "Adding a field is always safe"**

> [!question] Predict  
> A teammate says, "We only *added* a field, so deploy in any order." Name two different ways this can fail.

> [!check]- Answer & Why  
> **Refute:**
>
> 1. The new field has no default, so new readers fail on old records.
> 2. An old reader is strict and rejects unknown fields, so it fails on new records.
>
> **Repair:** adding a field is structurally safe in both directions when the new reader has a default for it **and** old readers ignore unknown fields. You must still check that the addition does not change the meaning of existing fields.

**Misconception 2: "Old records are upgraded when the schema changes"**

> [!question] Predict  
> Offsets 0–999 were written with v1. You deploy v2 with a new defaulted field, then replay from offset 0. What is stored at offset 5?

> [!check]- Answer & Why  
> **The original v1 bytes.** The default appears only in the reader's in-memory result. Nothing rewrites the log.
>
> **Repair:** a reader must handle every schema version it can still encounter. **Retention** may eventually remove old records. With **key-based compaction**, the latest record for a rarely updated key can keep an old schema indefinitely.

The belief often comes from databases. After this PostgreSQL statement, queries show `USD` for existing rows:

```sql
ALTER TABLE orders ADD COLUMN currency text DEFAULT 'USD';
```

PostgreSQL manages both the storage and the reads, so it can supply that value (it need not physically rewrite every row). A Kafka topic stores your bytes and does not apply your new schema to them.

**Where to stop a bad change: at the producer**

A **data contract** is the agreement between those who write data and those who read it: field names, types, defaults, and meanings such as units.

A **contract check at the producer** enforces that agreement *before* data enters the log. It has two gates:

```mermaid
flowchart TD
  C["Proposed schema change"] --> G1{"Gate 1, before deploy: compatible?"}
  G1 -->|no| X1["Block the deployment"]
  G1 -->|yes| P["Deploy producer"]
  P --> G2{"Gate 2, before append: record matches schema?"}
  G2 -->|no| X2["Reject and report the record"]
  G2 -->|yes| L["Append to topic"]
```

The producer is the right place because a bad record, once appended, can affect every consumer and every replay until it is removed.

**Gate 1 as code**

This gate assumes a writer emits every field in its schema, and only those.

```python
def can_read(reader, writer):
    for name, rule in reader.items():
        if name in writer:
            if writer[name]["type"] is not rule["type"]:
                return False
        elif "default" not in rule:
            return False
    return True

def check_change(new, stored_versions, running_readers):
    for old in stored_versions:
        if not can_read(new, old):
            return "BLOCK: cannot read stored records"
    for old in running_readers:
        if not can_read(old, new):
            return "BLOCK: running readers would fail"
    return "PASS"
```

Note the two lists. Check backward against **every version still stored**, and forward against **every reader version still running**. The latest previous version alone may not be enough.

**Gate 2:** a record such as `{"order_id": "A5", "amount_cents": "450"}` is rejected under v1, because `"450"` is text and the contract says integer.

**Boundary conditions**

- **Meaning changes pass structural checks.** If `amount: int` changes from dollars to cents, names and types still match, yet totals can be wrong by a factor of 100. Catch this with written unit rules, review, and tests on known values.
- **A default covers an absent field.** In this model, a field that is present and holds `NULL` is not replaced.
- **Formats differ.** Protocol Buffers identifies fields by number, so renaming behaves differently from this name-matching model. Apache Avro permits some type widening, such as reading an `int` as a `long`.
- **The reader must be able to decode the bytes.** Compact binary formats may require the writer's exact schema, often located through a version identifier stored with each record.

### Contrasting Cases

| Change (v1 to v2) | Backward? | Forward? | Reason |
| --- | --- | --- | --- |
| Add `note`, with default | Yes | Yes | New reader fills it; old reader ignores it |
| Add `note`, no default | **No** | Yes | Old records lack it |
| Remove `note`, which had no default in v1 | Yes | **No** | Old reader still requires it |
| Remove `note`, which had a default in v1 | Yes | Yes | Old reader fills it |
| Rename `total` to `total_cents`, no defaults | **No** | **No** | Looks like one removal plus one required addition |
| Change `order_id` from `int` to `str` | **No** | **No** | Types disagree in both mixed pairs |
| **Non-example:** `amount` changes from dollars to cents | "Yes" | "Yes" | Structure is unchanged but **meaning** is broken |

Two points are easy to miss:

- **Removal safety depends on the old schema.** Old readers can use only the defaults they already have. Adding one in v2 does not help code still running v1.
- **Defaults can hide mistakes.** A renamed field with defaults on both names reads without error, while the real value is ignored and replaced by the fallback.

### Exit Check (Unassisted Production)

**Faded step first**

> [!question] Complete the analysis  
> v1 is `{order_id: str, amount_cents: int, store_id: str}` with no defaults. v2 removes `store_id`.
>
> 1. *(Done for you)* New reader, old record: **succeeds**, because the extra `store_id` is ignored.
> 2. Old reader, new record: ______ because ______.
> 3. Compatibility type and upgrade order: ______.

> [!check]- Answer & Why  
> 2. **Fails**, because the v1 reader requires `store_id`, the new record lacks it, and v1 has no default.  
> 3. **Backward compatible only.** Upgrade all readers first, then writers. After new writers start, rolling a reader back to v1 would cause failures.

**Mechanism recall**

> [!question] 1  
> How can a default make an old record readable if the stored record never changes?

> [!check]- Answer & Why  
> The reader applies the default while building its in-memory result. The bytes lack the field before and after the read. This is why the default must be in the schema of the code **doing the reading**.

**Discrimination**

> [!question] 2  
> This week you can upgrade only producers. Consumers stay on v1, which ignores unknown fields. Both proposals start from `{event_id: str, page: str}`.
>
> - **A:** add `device: str` with no default
> - **B:** remove `page`
>
> Which can ship, and what problem waits for next week?

> [!check]- Answer & Why  
> **A can ship** because v1 readers ignore `device`. B would break them because they require `page`.
>
> **Next week's problem:** consumers upgraded to A's schema will fail on retained records without `device`. Give the new reader an honest default, such as `"unknown"`, before upgrading consumers.

**The long memory of a log**

> [!question] 3  
> All three versions remain in the log:
>
> - **v1:** `{id: str}`
> - **v2:** `{id: str, currency: str, default "USD"}`
> - **v3:** `{id: str, currency: str}` with no default
>
> A check compares v3 only with v2 and passes. What breaks?

> [!check]- Answer & Why  
> **A v3 reader reading v1 records.** v2 records always contain `currency`, so removing the default looks harmless against v2. v1 records do not contain it.
>
> Backward checks must cover every writer version that can still be read, not only the latest one.

**Novel transfer**

> [!question] 4  
> A topic has `duration: int`, measured in seconds. The team wants milliseconds. Old readers ignore unknown fields, and old records will remain for months. Design the change without breaking either mixed pair during the transition.

> [!check]- Answer & Why
>
> 1. Do **not** reuse `duration` for milliseconds. A structural check would pass while results were wrong by a factor of 1,000.
> 2. Add `duration_ms`, with type "integer or `NULL`" and default `NULL`, meaning unknown.
> 3. New writers send **both** `duration` and `duration_ms`.
> 4. New readers use `duration_ms` when known, and otherwise compute `duration * 1000`.
> 5. Stop writing `duration` only after all old readers are gone. New readers must keep the fallback while old records can still be read, and must declare a default for `duration` before writers omit it.
>
> Old readers keep receiving seconds, and new readers can handle old history. The toy code above checks one exact type per field, so it would need extending to support "integer or `NULL`".

**Spiral link: state, replay, and backlog**

> [!question] 5  
> A consumer builds totals by folding over the log. After an upgrade it crashes on the record at offset 1200, which lacks a required field. Its committed position says to read offset 1200 next.
>
> - (a) Will restarting help?
> - (b) Records arrive at 50 per second. What backlog accumulates in 10 minutes, counting new arrivals only?
> - (c) After the fix it processes 200 per second while arrivals continue. How long to drain that backlog?

> [!check]- Answer & Why
>
> - (a) **No.** It reads the same bytes with the same deterministic code and fails again. Fix the reader, for example with a truthful default.
> - (b) $50 \times 600 = 30{,}000$ records.
> - (c) Spare capacity is $200 - 50 = 150$ per second, so drain time is $30{,}000 / 150 = 200$ seconds.
>
> A schema error can therefore stop state from advancing, not merely damage one output row.

> [!question] 6  
> Six months later, someone changes a default from `"USD"` to `"EUR"` and rebuilds totals by replay. No error appears. Is the rebuilt state the same?

> [!check]- Answer & Why  
> **Not necessarily.** Every old record without `currency` is now interpreted as EUR. The log is identical, but the reading rule feeding the fold has changed. A default is part of the data's meaning and belongs in the contract.

### Retention Anchors

**Primitives**

- **Backward:** new reads old.
- **Forward:** old reads new.
- **Default:** the reader's fallback for an absent field.
- **Producer contract check:** block incompatible schemas and invalid records before append.

**Causal edges**

- Rolling deployment → old and new versions coexist → check both directions.
- Stored bytes stay unchanged → replay meets old schemas → new readers must handle them.
- Missing field with no default → reader fails → offset cannot safely advance → backlog grows.

**Refuted misconceptions**

- ~~Adding a field is always safe.~~ It depends on new-reader defaults and old-reader handling of unknown fields.
- ~~Old log records are upgraded with the schema.~~ The new code interprets old bytes.
- ~~A passing structural check proves correctness.~~ It cannot detect a change of meaning.

**Next Steps**

In `compat.py`, predict the result before each experiment: remove `amount_cents` from a new record, then change its type to `str`. Next is **ch03.it01**, which opens Idempotent Batch Pipelines.

**Related Topics:** event identity, time, and grain (ch02.it01); state as a fold over the log (ch01.it02); serialization and durability (ch00.it05).
