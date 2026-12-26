## Backfill Across Schema Versions

### Advance Organizer

**The incident.** A team builds a new machine learning (ML) feature, "average discount per order". To get a year of history, they backfill from the **bronze** layer, the unchanged copy of every captured change. The job finishes without errors and row counts match. The feature is still badly wrong, because the year of records was written in several different shapes and the job read them all as if they had today's shape.

**Goal.** Turn every historical record into the current shape without making up any value.

**What you build on**

- **Deterministic reprocessing:** a rerun gives the same output when it reads a pinned input range with pinned code and as-of reference data, and nothing else.
- **Expand, migrate, contract:** this protects live consumers during a breaking change, but records already stored keep their old shapes.

**When to use this procedure:** whenever a job reads stored records that may be older than the current schema, such as a backfill, a rebuild, or a replay after a bug fix.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Version-aware decoding** | Read each record according to the version that *wrote* it |
| **Upcasting old records** | Convert an old-version record into a newer shape with a small function |
| **Unknown versus zero** | "We have no value" is different from "the value was nothing" |

A **decoder** is code that turns stored text or bytes into a usable record, here a Python dictionary.

### Entry Prediction

> [!question] Predict before reading on  
> Four paid orders sit in bronze. Their history has three schema versions.
>
| Order | Version | Stored payload (status omitted) |
| --- | --- | --- |
| 101 | v1 | `total: "20.00"` |
| 102 | v2 | `total_cents: 3000` |
| 103 | v3 | `total_cents: 5000, currency: "USD", discount_cents: 600` |
| 104 | v3 | `total_cents: 4000, currency: "USD", discount_cents: 0` |
>
> The backfill uses this decoder for every record:
>
> 
>
```python
def decode_naive(p):
    return {
        "order_id": p["order_id"],
        "total_cents": p.get("total_cents", 0),
        "currency": p.get("currency", ""),
        "discount_cents": p.get("discount_cents", 0),
    }
```
>
> `p.get(name, 0)` returns `0` when the name is missing. What are the row count, total revenue and average discount? Would a check comparing bronze and output row counts fail?

> [!check]- Answer & Why
>
> - **Rows:** 4 in and 4 out, so the row-count check passes.
> - **Revenue:** $0 + 3000 + 5000 + 4000 = 12000$ cents. Order 101's 2000 cents vanished, because v1 called the field `total`.
> - **Average discount:** $600 / 4 = 150$ cents. Only orders 103 and 104 have a recorded discount, so the average of *known* values is $600 / 2 = 300$ cents.
>
> **Why nothing failed:** a row-count check asks how many records arrived, not whether their values mean the right thing. The decoder replaced "I cannot find this" with a believable number.

### Conceptual Why + Worked Example

#### Why the current decoder cannot simply read history

Suppose the `orders` history went like this:

- **v1 to v2** renamed `total` (dollars as text) to `total_cents` (a whole number). This shipped before the team had a registration gate.
- **v2 to v3** added `currency` (default `"USD"`) and `discount_cents` (nullable, default null). The gate checked v3 against v2 and passed it.

Now apply Avro's resolution rules, with v3 as the reader:

| Writer | Can a v3 reader decode it? | Reason |
| --- | --- | --- |
| v3 | Yes | Same schema |
| v2 | Yes | The two missing fields have defaults |
| v1 | **No** | `total_cents` is missing and has no default |

"The latest change was compatible" describes **one step**. Reading all history needs compatibility with **every** earlier version, which is the transitive check you met in *Upgrade Order and Transitive Compatibility*.

A tempting fix is to add `"default": 0` to `total_cents`. The transitive check would then pass, and every v1 order would be worth nothing. A compatibility check shows that a record **can be decoded**, not that the decoded values are **true**. A field alias does not help either: it can rename `total`, but it cannot multiply dollars by 100.

#### The procedure at a glance

```mermaid
flowchart LR
    B["Bronze row: schema ID and payload"] --> D{"Known ID and matching payload?"}
    D -- "no" --> Q["Quarantine with reason"]
    D -- "version 1" --> A["v1 to v2: dollars to cents"]
    D -- "version 2" --> C["v2 to v3: add currency and discount"]
    D -- "version 3" --> S["Current shape"]
    A --> C
    C --> S
    A -- "conversion error" --> Q
```

Each record enters the chain at **its own version** and walks forward.

#### Step 1: List the versions in your pinned range

```sql
SELECT schema_id, COUNT(*) AS events
FROM bronze_orders
WHERE log_position >= 1000 AND log_position < 9000
GROUP BY schema_id;
```

**Why:** you need a path to the current shape for every version present, not only the ones you remember. The half-open range keeps the input fixed between reruns.

Each message carries a **schema ID**. Your registry (as in *Build a Tiny Schema Registry*) maps that ID to a subject and version. Here ID 11 is v1, 27 is v2 and 42 is v3. IDs are labels, so never do arithmetic on them.

#### Step 2: Decide where every value comes from

First gather facts from the producer team, who own the data, and record them in the data contract:

- **F1:** the shop charged only US dollars for as long as any v1 or v2 producer was running.
- **F2:** discount codes have always worked, but the app did not save the discount on the order until v3.

For each field an old record lacks, take the first rule that applies:

1. **Compute it** from the record's own fields.
2. **Use a constant** that a documented fact fixes for every affected record.
3. **Look it up** in pinned, as-of reference data.
4. **Otherwise mark it unknown** (`None` in Python, `NULL` in SQL). If the current shape forbids that, quarantine the record and take the problem to the contract owner.

| Current field | Source for v1 | Source for v2 | Rule |
| --- | --- | --- | --- |
| `total_cents` | `total` × 100 | already present | Compute |
| `currency` | `"USD"` | `"USD"` | Constant (F1) |
| `discount_cents` | `None` | `None` | Unknown (F2) |

These stored values make different claims:

| Value | Claim |
| --- | --- |
| `0` | We know the amount, and it was nothing |
| `""` | We know the text, and it is empty |
| `None` / `NULL` | We do not have the value |

#### Step 3: Write one converter per version step

```python
import json
from decimal import Decimal

def v1_to_v2(r):
    # Decimal does exact base-10 arithmetic, which money needs
    cents = Decimal(r["total"]) * 100
    if cents != int(cents):          # refuse to silently drop part of a cent
        raise ValueError("total is not a whole number of cents")
    return {"order_id": r["order_id"], "total_cents": int(cents),
            "status": r["status"]}

def v2_to_v3(r):
    return {"order_id": r["order_id"], "total_cents": r["total_cents"],
            "status": r["status"],
            "currency": "USD",       # fact F1
            "discount_cents": None}  # fact F2: happened, but not stored

UPCASTERS = {1: v1_to_v2, 2: v2_to_v3}  # key = version converted FROM
CURRENT_VERSION = 3

def upcast(version, record):
    if not 1 <= version <= CURRENT_VERSION:
        raise ValueError("unsupported version")
    while version < CURRENT_VERSION:
        record = UPCASTERS[version](record)
        version += 1
    return record
```

**Why a chain:** each function explains one historical change. When v4 arrives, you add one step instead of rewriting a converter for every old version.

**Why no clock or live-database lookups:** the same old record must always produce the same result. A duplicate delivery then converts identically. That alone does not stop it being counted twice; your sink still has to be idempotent.

#### Step 4: Decode by the writer's version, and fail loudly

```python
VERSION_OF_ID = {11: 1, 27: 2, 42: 3}   # saved copy of the registry lookup

FIELDS = {                              # field names each version writes
    1: {"order_id", "total", "status"},
    2: {"order_id", "total_cents", "status"},
    3: {"order_id", "total_cents", "status", "currency", "discount_cents"},
}

def decode(row):
    version = VERSION_OF_ID[row["schema_id"]]  # unknown ID raises KeyError
    record = json.loads(row["payload"])
    if set(record) != FIELDS[version]:         # set(record) = its key names
        raise ValueError("payload does not match its writer schema")
    return version, record
```

**Why not guess the version from the field names:** two versions can use identical names with different meanings. The writer's ID records which promise the producer was following.

This compact check covers field names only. A production decoder would validate types against the writer schema too.

#### Step 5: Run it and report coverage

To keep the focus on conversion, each payload below is the after image of one insert.

```python
bronze = [
    {"schema_id": 11, "payload": '{"order_id":101,"total":"20.00","status":"paid"}'},
    {"schema_id": 27, "payload": '{"order_id":102,"total_cents":3000,"status":"paid"}'},
    {"schema_id": 42, "payload": '{"order_id":103,"total_cents":5000,"status":"paid",'
                                 '"currency":"USD","discount_cents":600}'},
    {"schema_id": 42, "payload": '{"order_id":104,"total_cents":4000,"status":"paid",'
                                 '"currency":"USD","discount_cents":0}'},
]

silver, quarantine = [], []
for row in bronze:
    try:
        version, record = decode(row)
        current = upcast(version, record)
        current["source_version"] = version     # remember the origin
        silver.append(current)
    except (KeyError, ValueError, TypeError, ArithmeticError) as error:
        quarantine.append({"row": row, "reason": repr(error)})

revenue = sum(r["total_cents"] for r in silver)  # all USD in this example
known = [r["discount_cents"] for r in silver if r["discount_cents"] is not None]
average = sum(known) / len(known) if known else None

print(len(silver), len(quarantine), revenue)
print(average, f"known for {len(known)} of {len(silver)}")
```

```text
4 0 14000
300.0 known for 2 of 4
```

**Why report "2 of 4":** an average of 300 based on half the orders is a weaker claim than one based on all of them. Consumers need to see that. If an ML feature needs a number in place of `None`, make that estimate as a visible choice in the feature step, not inside the converter.

Note the test `is not None`. Writing `if r["discount_cents"]` would also discard the real zero, because Python treats `0` as false.

#### Step 6: Check meaning, not just counts

```python
sample = {"order_id": 1, "total": "19.99", "status": "paid"}
assert v1_to_v2(sample)["total_cents"] == 1999   # stops the script if false
```

After loading silver, run a violation query that should return no rows:

```sql
SELECT order_id
FROM orders_silver
WHERE source_version < 3 AND discount_cents IS NOT NULL;
```

**Why:** the first check tests a conversion against an answer worked out by hand. The second catches anyone who later "tidies" unknown discounts into zeros.

### Faded Example

Version 4 (schema ID 58) adds three fields. The producer team confirms:

- **F3:** the mobile app launched after the last v3 producer was retired. Before that, every order came from the website.
- **F4:** gift wrapping was first offered after the last v3 producer was retired.
- **F5:** coupon codes have always been accepted, but were not saved on orders until v4.

> [!question] Fill the four blanks
>
> 
>
```python
def v3_to_v4(r):
    return {
        "order_id": r["order_id"], "total_cents": r["total_cents"],
        "status": r["status"], "currency": r["currency"],
        "discount_cents": r["discount_cents"],
        "channel": ____,               # blank 1
        "gift_wrap_fee_cents": ____,   # blank 2
        "coupon_code": ____,           # blank 3
    }
```
>
> **Blank 4:** which other definitions in the script must change?

> [!check]- Answer & Why
>
> 1. `"web"`. F3 fixes the value for every older order.
> 2. `0`. F4 establishes that no one could have paid a wrapping fee. **This zero is knowledge, not a placeholder.**
> 3. `None`. A coupon may have been used. `""` would claim that you know the code was empty.
> 4. Add `3: v3_to_v4` to `UPCASTERS`, set `CURRENT_VERSION = 4`, add the v4 field names to `FIELDS`, and add `58: 4` to `VERSION_OF_ID`.
>
> The existing converters stay unchanged. A v1 record now takes three steps.

### Boundary Conditions & Failure Modes

| Situation | Why the basic procedure breaks | What to do |
| --- | --- | --- |
| Same name and type, new meaning (total starts excluding tax) | Structural checks see no change | Register the meaning change as a new version. If it was not versioned, use a documented source-position boundary if one truly separates the two meanings; otherwise quarantine |
| Records from before schema IDs existed | There is no writer label | Assign versions from documented deployment evidence, never from a guess |
| A version number is treated as a date | During a rollout, old and new producers can write at the same time | State facts in terms of which producers were running, and verify them |
| Two old versions need different fill values | A chain forgets where a record started | Pass the original version to the converter that needs it |
| Delete events | They have a before image but no after image | Upcast the image that exists and keep the operation type and source position |
| Bronze no longer reaches far enough back | The OLTP table holds current state only | Report the gap. Polling `updated_at` cannot recover hard-deleted rows or collapsed intermediate states |

Converters fix **shape**, not **write safety**. Backfill output still needs the idempotent, position-guarded apply, so that a duplicate or an older event cannot overwrite newer live data.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: delivery tips  
> A model needs "average tip per delivery".
>
| ID | Version | Payload |
| --- | --- | --- |
| 1 | v1 | `distance_km: "2.5"` |
| 2 | v2 | `distance_m: 4000` |
| 3 | v3 | `distance_m: 1200, tip_cents: 300` |
| 4 | v1 | `distance_km: "0.75"` |
| 5 | v3 | `distance_m: 900, tip_cents: 0` |
>
> Facts: tipping did not exist while any v1 producer was running. It launched with v2, but tips were only saved on deliveries from v3.
>
> Write the converters. Then give the average tip and its coverage.

> [!check]- Answer & Why
>
> 
>
```python
def v1_to_v2(r):
    meters = Decimal(r["distance_km"]) * 1000
    if meters != int(meters):
        raise ValueError("not a whole number of meters")
    return {"delivery_id": r["delivery_id"], "distance_m": int(meters)}

def v2_to_v3(r, source_version):
    tip = 0 if source_version == 1 else None
    return {"delivery_id": r["delivery_id"],
            "distance_m": r["distance_m"], "tip_cents": tip}

def upcast(version, record):
    if version not in (1, 2, 3):
        raise ValueError("unsupported version")
    source_version = version
    if version == 1:
        record = v1_to_v2(record)
    if source_version <= 2:
        record = v2_to_v3(record, source_version)
    return record
```
>
> Tips for IDs 1 to 5 are `0, None, 300, 0, 0`. The average is $300 / 4 = 75$ cents, **known for 4 of 5**.
>
| Approach | Average | Error |
| --- | --- | --- |
| Evidence-based | 75 | None, given the facts |
| Fill every gap with 0 | 60 | Invents a zero tip for ID 2 |
| Mark every old tip unknown | 150 | Throws away two true zeros |
>
> **Why:** a missing field has no automatic meaning. What was true when the record was written decides it.

> [!question] Transfer: a retrieval index for a help assistant  
> Help article records feed a search index that an AI assistant quotes to customers. v2 added `visibility` (`"public"` or `"internal"`). Internal articles already existed in the v1 era, but this table did not record which they were.
>
> A teammate proposes a reader default of `"public"` and says, "The registry reports it as backward compatible." What should you do?

> [!check]- Answer & Why
>
> - **Reject the default.** Backward compatibility shows that v1 records can be decoded. It does not show that they were public. This default could expose internal text to customers.
> - **Upcast v1 visibility to `None`.**
> - **Index only articles whose latest state is explicitly `"public"`.** Apply changes in source order, so a later v2 event can supply the real value. Remove any existing index entry for an article that does not qualify, or that was deleted.
> - **Report the unknown articles** to the content owner. A trustworthy list of past visibility can become pinned reference data for a rerun.
>
> **Why this goes beyond the averaging cases:** here the unknown value controls access. Excluding an article may make answers less complete, but it does not disclose something on the strength of a guess.

### Retention Anchors

**Decision triggers**

- Reading stored history? List every writer version in the pinned range first.
- A field is missing? Compute it, cite a fact, look it up as of that time, or mark it unknown.
- About to type a default such as `0`, `""` or `"public"`? Ask what evidence makes it true.

**Invariants**

- Every record is decoded according to its writer's version.
- Every record reaches the current shape or lands in quarantine with a reason.
- No converted value lacks a source in the record, a documented fact or pinned reference data.
- The same pinned inputs and code give the same output.

**Error traps**

- "The latest change was compatible" does not mean all history is readable.
- "It decodes" does not mean the values are true.
- "The row counts match" does not mean the values survived.
- `if value:` treats a real zero like a missing value.
