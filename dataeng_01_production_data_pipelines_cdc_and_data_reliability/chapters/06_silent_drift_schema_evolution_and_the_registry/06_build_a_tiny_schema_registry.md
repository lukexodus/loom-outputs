## Build a Tiny Schema Registry

### Advance Organizer

**The incident.** A shop's `orders` table feeds a log through log-based CDC. A revenue dashboard and a machine learning feature job read that log. One Monday the orders team adds a `discount_cents` column. Nothing crashes and every row arrives, but reported revenue is badly wrong. A consumer decoded old messages using the new schema.

**Goal.** You will build two things in plain Python:

1. A **registry**, a program that stores schemas and refuses incompatible ones.
2. A **decoder**, a function that reads each message using the exact schema that wrote it.

**What you already have**

- From *Write a Compatibility Checker*: a function can answer "can this reader schema read data written with that writer schema?" and list the reasons if it cannot.
- From *Build a Tiny Partitioned Log*: a log is an append-only sequence, each message has an offset, and each consumer tracks its own position.
- From *How a Reader Resolves a Writer's Record*: fields are matched by name or alias, extra writer fields are ignored, and missing fields take the reader's default.

**When this procedure applies.** Use it when records outlive the code that wrote them, and producers and consumers change at different times. A replayed or backfilled log is the typical case, because it holds several schema versions side by side.

> [!question] Entry Prediction  
> To save space, each message below carries **only values, in the writer's field order**, with no field names. (Real Avro binary encoding also leaves out field names.)
>
> - Schema V1 is `order_id`, `amount_cents` (default 0).
> - Schema V2 is `order_id`, `discount_cents` (default 0), `amount_cents` (default 0).
>
> The log holds `[101, 2500]` and `[102, 1800]`, written with V1, then `[103, 100, 700]`, written with V2.
>
> A consumer says "V2 is the latest, so I will decode everything with V2." It pairs names with values by position and fills any leftover names with their defaults. What total revenue (`amount_cents`) does it report? Does anything fail?

> [!check]- Answer & Why  
> It reports **700** instead of **5000**, and nothing fails.
>
| Message | Decoded as | Revenue counted |
| --- | --- | --- |
| `[101, 2500]` | order 101, discount 2500, amount 0 | 0 (should be 2500) |
| `[102, 1800]` | order 102, discount 1800, amount 0 | 0 (should be 1800) |
| `[103, 100, 700]` | order 103, discount 100, amount 700 | 700 |
>
> **Why:** V1 bytes can only be interpreted through V1's field order. A row-count check sees 3 rows in and 3 rows out, so it passes.
>
> The schema change itself was compatible in both directions. The bug is that the consumer used the wrong **writer** schema. The latest schema alone cannot decode every stored record.

---

### Conceptual Why + Worked Example

#### Three new ideas

**Subject and version.** A *subject* is the name of one line of schemas that evolve together, such as `orders-value` (the message values in the `orders` topic). A *version* is the position within that line: 1, 2, 3.

**Schema ID carried with each message.** A *schema ID* is a number that points to one exact schema across the whole registry. The producer puts it in every message. An ID, once assigned, never changes what it points to.

**Registration gate.** This is the check that runs when a producer asks to register a schema. An incompatible schema gets no ID, so a producer that follows the rules cannot write with it.

Version and ID are easy to confuse:

| Registration, in time order | Subject | Version | Schema ID |
| --- | --- | --- | --- |
| Order V1 | `orders-value` | 1 | 1 |
| Payment V1 | `payments-value` | 1 | 2 |
| Order V2 | `orders-value` | 2 | 3 |

```mermaid
sequenceDiagram
    participant P as Producer
    participant R as Registry
    participant L as Log
    participant C as Consumer
    P->>R: register subject and schema
    alt compatible with earlier versions
        R-->>P: schema ID
        P->>L: append ID plus values
    else incompatible
        R-->>P: rejected, nothing is written
    end
    C->>L: read next offset
    C->>R: fetch schema for this ID
    R-->>C: exact writer schema
    C->>C: resolve writer schema to reader schema
```

The gate sits **before** the log because a bad record, once appended, is there for every consumer and every future replay.

Save the code in Steps 1 to 4, in order, into one file called `registry.py`.

#### Step 1: The compatibility check

```python
import json

# (writer type, reader type) pairs where the reader may widen the value
PROMOTIONS = {("int", "long"), ("int", "float"), ("int", "double"),
              ("long", "float"), ("long", "double"), ("float", "double")}

def match(reader_field, writer_fields):
    names = [reader_field["name"]] + reader_field.get("aliases", [])
    for w in writer_fields:
        if w["name"] in names:
            return w
    return None

def can_read(reader, writer):
    problems = []
    for r in reader["fields"]:
        w = match(r, writer["fields"])
        if w is None:
            if "default" not in r:
                problems.append(f"{r['name']}: not written and has no default")
        elif w["type"] != r["type"] and (w["type"], r["type"]) not in PROMOTIONS:
            problems.append(f"{r['name']}: cannot read {w['type']} as {r['type']}")
    return problems
```

**Why:** these are the resolution rules you already know, turned into a list of reasons. An empty list means "this reader can read that writer."

#### Step 2: The registry and its gate

```python
by_id = {}      # schema ID -> schema as text
subjects = {}   # subject -> list of schema IDs (first item is version 1)

def register(subject, schema):
    # sort_keys gives one standard spelling; the order of the fields LIST is kept
    text = json.dumps(schema, sort_keys=True)
    ids = subjects.get(subject, [])

    for sid in ids:                      # already registered: same answer again
        if by_id[sid] == text:
            return sid

    for version, sid in enumerate(ids, start=1):   # every earlier version
        old = json.loads(by_id[sid])
        problems = (
            [f"new reads v{version}: {p}" for p in can_read(schema, old)]
            + [f"v{version} reads new: {p}" for p in can_read(old, schema)])
        if problems:
            raise ValueError(f"rejected for {subject}: {problems}")

    sid = len(by_id) + 1                 # assign only after all checks pass
    by_id[sid] = text
    subjects[subject] = ids + [sid]
    return sid
```

`enumerate(ids, start=1)` hands you each item together with a counter starting at 1.

| Design choice | Reason |
| --- | --- |
| Return the existing ID for an identical schema | A producer can retry registration safely. It is an idempotent operation. |
| Check both directions | Old consumers must read new data, and new consumers must read old data. |
| Check **all** earlier versions | The log may still hold version 1 records, and some consumer may still run version 1. This is transitive compatibility. |
| Change the dictionaries only at the end | A rejected schema leaves no trace. |

#### Step 3: Encoder and decoder

```python
PY_TYPES = {"int": int, "long": int, "float": float,
            "double": float, "string": str}

def encode(schema_id, record):
    fields = json.loads(by_id[schema_id])["fields"]
    if set(record) != {f["name"] for f in fields}:
        raise ValueError("record fields do not match the schema")
    for f in fields:
        if type(record[f["name"]]) is not PY_TYPES[f["type"]]:
            raise ValueError(f"wrong type for {f['name']}")
    row = [record[f["name"]] for f in fields]        # values only, in order
    return json.dumps({"sid": schema_id, "row": row})

def decode(message, reader_schema):
    envelope = json.loads(message)
    sid = envelope["sid"]
    if sid not in by_id:
        raise LookupError(f"unknown schema ID {sid}")
    writer = json.loads(by_id[sid])                  # the EXACT writer schema

    problems = can_read(reader_schema, writer)
    if problems:
        raise ValueError(f"cannot read schema ID {sid}: {problems}")
    if len(writer["fields"]) != len(envelope["row"]):
        raise ValueError("value count does not match writer schema")

    # Step A: names come from the WRITER (zip pairs two lists by position)
    written = {f["name"]: v for f, v in zip(writer["fields"], envelope["row"])}

    # Step B: the shape comes from the READER
    record = {}
    for r in reader_schema["fields"]:
        w = match(r, writer["fields"])
        record[r["name"]] = written[w["name"]] if w else r["default"]
        if r["type"] in ("float", "double"):
            record[r["name"]] = float(record[r["name"]])
    return record
```

**Why two steps?** Step A turns anonymous values back into named ones, which only the writer schema can do. Step B converts that record into what *this* consumer expects. The *envelope* is just the small wrapper holding the ID and the values.

#### Step 4: Run the incident again

```python
V1 = {"type": "record", "name": "Order", "fields": [
    {"name": "order_id", "type": "long"},
    {"name": "amount_cents", "type": "long", "default": 0}]}
V2 = {"type": "record", "name": "Order", "fields": [
    {"name": "order_id", "type": "long"},
    {"name": "discount_cents", "type": "long", "default": 0},
    {"name": "amount_cents", "type": "long", "default": 0}]}
PAY = {"type": "record", "name": "Payment", "fields": [
    {"name": "payment_id", "type": "long"}]}

print(register("orders-value", V1))      # 1
print(register("payments-value", PAY))   # 2
print(register("orders-value", V2))      # 3
print(register("orders-value", V2))      # 3 (retry, no new version)

V_BAD = {"type": "record", "name": "Order", "fields":
         V2["fields"] + [{"name": "currency", "type": "string"}]}
try:
    register("orders-value", V_BAD)
except ValueError as error:
    print(error)   # ... new reads v1: currency: not written and has no default

m0 = encode(1, {"order_id": 101, "amount_cents": 2500})
m1 = encode(1, {"order_id": 102, "amount_cents": 1800})
m2 = encode(3, {"order_id": 103, "discount_cents": 100, "amount_cents": 700})
log = [("101", m0), ("102", m1), ("103", m2), ("102", m1)]  # last one: a retry

table = {}
for key, message in log:
    table[key] = decode(message, V2)     # upsert by business key

print(sum(r["amount_cents"] for r in table.values()))       # 5000
```

Two separate protections are at work:

- **Correct decoding** comes from the schema ID. Each message is read with its own writer schema.
- **No inflated revenue** comes from the upsert. Adding up all four messages would give 6800, because order 102 was delivered twice.

The registry does nothing about duplicates. A retried message decodes perfectly both times, so an idempotent sink is still required.

---

### Faded Example

Now wrap the decoder in a restartable consumer. `state` stands for the saved consumer offset. A message of `None` is a tombstone (a delete). Fill the three blanks.

> [!question] Fill the blanks
>
> 
>
```python
def run_consumer(log, table, state, reader_schema):
    offset = state["next_offset"]
    while offset < len(log):
        key, message = log[offset]
        if message is None:                 # delete: there is nothing to decode
            table.pop(key, None)
        else:
            try:
                record = decode(____(1)____)
            except (LookupError, ValueError) as error:
                print(f"stopped at offset {offset}: {error}")
                ____(2)____
            table[____(3)____] = record
        offset += 1
        state["next_offset"] = offset
```
>
> Also predict: after the four messages above succeed, a fifth message arrives with `"sid": 9`. What is `state["next_offset"]` after the run stops?

> [!check]- Answer & Why
>
> 1. `message, reader_schema`. The message carries the writer's ID, and the consumer supplies its own reader schema. Passing "the latest schema" as a substitute for the writer schema is the original bug.
> 2. `raise`. The consumer must stop **without** advancing the offset. Skipping the message would move the saved position past data that never reached the table.
> 3. `key`. Writing by business key means redelivery overwrites a row and adds nothing.
>
> `state["next_offset"]` stays **4**. Offsets 0 to 3 are complete, and offset 4 is not. Once schema 9 can be fetched, a restart resumes exactly there.
>
> The table is written before the offset advances. A crash between the two repeats one upsert, which is harmless. In a real pipeline both `table` and `state` must be stored durably. These in-memory versions only show the order of operations.

---

### Boundary Conditions & Failure Modes

#### A registry does not know what your values mean

Suppose the orders team starts writing whole pesos into `amount_cents`. The field name and type are unchanged, so the schema is identical. No registration is rejected, every message decodes, and revenue is 100 times too small.

The gate compares **schemas with schemas**. It never sees a message. A negative amount or a wrong customer's ID also passes.

#### A registry is not in the data path

Type checks happen in `encode`, inside the producer's program. A producer that builds the envelope by hand can append anything to the log. It could also stamp a message with an ID belonging to another subject. A sturdier decoder also checks `sid in subjects[expected_subject]`.

#### Losing the registry means losing the data's meaning

The log may be intact, but values without field names are unreadable. Persist the registry, back it up, and keep every schema as long as any record written with it can be replayed.

```python
import os

def save(path):
    with open(path + ".tmp", "w") as f:
        json.dump({"by_id": by_id, "subjects": subjects}, f)
    os.replace(path + ".tmp", path)          # atomic publish

def load(path):
    with open(path) as f:
        data = json.load(f)
    by_id.clear()
    by_id.update({int(k): v for k, v in data["by_id"].items()})
    subjects.clear()
    subjects.update(data["subjects"])
```

Notice `int(k)`. JSON object keys are always text, so without this conversion ID `1` reloads as `"1"` and every lookup fails. A production service would call `save` before handing out a new ID, and would force the file to disk.

#### Other limits of the tiny version

| Limit | What breaks | Direction of a real fix |
| --- | --- | --- |
| Two producers register at the same moment | Both could take the same ID or version | Store in a database with unique constraints and retry on conflict |
| Flat records with simple types only | Nullable unions such as `["null", "string"]` are not supported and can crash the checker | Use a full Avro library |
| Strictest rule, hard-coded | Some safe one-directional changes are refused | Let each subject choose its compatibility setting |
| A delete has no payload | Decoding `None` fails | Handle tombstones before decoding |

The tombstone row assumes log-based CDC, which reports the delete. A poller on `updated_at` never sees a hard-deleted row, and no registry can repair that.

**Compared with real products:** Confluent Schema Registry, for example, defaults to backward compatibility against the latest version only, which is weaker than our gate. Its classic message format puts a zero byte and a 4-byte schema ID before the data. Check the settings and format of the version you deploy.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Part A.** `shipments-value` has one version: `shipment_id` (long) and `weight_grams` (int), neither with a default. The registry already holds 3 schemas. Judge each proposal **separately**, and give the version and ID if accepted.
>
> 1. Add `carrier` (string, default `"unknown"`).
> 2. Change `weight_grams` to long.
> 3. Remove `weight_grams`.
>
> **Part B.** Write `rebuild(log, reader_schema)` for a backfill. It reads the whole log from offset 0 into a **new** table, handling duplicates and tombstones. It must refuse to start if any schema ID in the log is unknown.

> [!check]- Answer & Why  
> **Part A**
>
> 1. **Accepted**, version 2, ID 4. The new reader fills the default for old data, and the old reader ignores `carrier`.
> 2. **Rejected**. The new reader can widen an old int to long, but the version 1 reader cannot read long as int.
> 3. **Rejected**. The new reader ignores the old value, but the version 1 reader needs `weight_grams` and has no default.
>
> **Part B**
>
> 
>
```python
def rebuild(log, reader_schema):
    needed = {json.loads(m)["sid"] for _, m in log if m is not None}
    missing = [sid for sid in needed if sid not in by_id]
    if missing:
        raise LookupError(f"cannot backfill, unknown IDs: {missing}")
    table = {}
    for key, message in log:
        if message is None:
            table.pop(key, None)
        else:
            table[key] = decode(message, reader_schema)
    return table
```
>
> **Why:** `needed` is the set of distinct IDs, so the check happens before any work. The same log, registry and reader schema give the same table on every run. Duplicates overwrite, and later deletes remove. The caller should publish the returned table atomically, only after the function succeeds. If decoding raises partway, the live table is untouched.

> [!question] Transfer: a new case  
> A ride-hailing company's `trips-value` V1 has `trip_id` (long) and `fare_cents` (long, default 0). A developer renames `fare_cents` to `total_fare_cents`, with default 0 and alias `fare_cents`. An ML feature job still reads with V1.
>
> 1. Does our gate accept the new schema?
> 2. What does the job see for new trips?
> 3. How would you prevent the damage?

> [!check]- Answer & Why  
> **1. Yes, it is accepted.** The new reader finds old values through the alias. The V1 reader does not find `fare_cents` in new data, but it has a default, so the rules call this readable.
>
> **2. `fare_cents = 0` for every new trip**, with no error. The job's average-fare feature drifts toward zero. The decoder followed the schema rules exactly, and the result is still wrong for this consumer.
>
> **3. Two options.**
>
> - Roll out consumers first: every V1 reader moves to the new schema before the producer writes it.
> - Add a stricter gate rule, placed inside the version loop before `if problems:`:
>
> 
>
```python
for f in old["fields"]:
    if match(f, schema["fields"]) is None:
        problems.append(f"{f['name']}: field from v{version} would disappear")
```
>
> This rule blocks the rename. The trade-off is that it also blocks deliberate removals of fields that have defaults. "Compatible" means a reader can produce a record. It does not promise that the record is useful.

---

### Retention Anchors

**Decision triggers**

- Records stored or replayed across releases → put a schema ID in every message.
- A producer wants to change a schema → the registration gate decides before anything is written.
- Unknown ID or unreadable record → stop, keep the offset, and fix the cause.
- About to backfill → confirm that every schema ID in the range can be fetched.

**Invariants**

- One schema ID points to one exact schema, forever.
- Decode = **writer schema** (from the message's ID) resolved to **reader schema** (chosen by the consumer).
- A rejected registration changes nothing.
- The saved offset never passes a record that was not applied.
- Schemas live at least as long as the records that need them.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Decode everything with the latest schema." | The latest may be your reader schema, never a stand-in for each record's writer schema. |
| "The registry validates our messages." | It checks schema compatibility. It does not see messages or know what values mean. |
| "Version 2 means ID 2." | Versions count within a subject. IDs identify schemas across the registry. |
| "The registry gives us exactly-once results." | It gives none of that. Use an idempotent sink. |
| "Row counts match, so the data is right." | The naive decoder kept all 3 rows and lost 4300 of 5000 cents. |
