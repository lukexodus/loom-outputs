## Backward and Forward Compatibility

### Advance Organizer

In the last unit, a **schema** was a promise about record shape: each field has a name and a type, is required, optional or nullable, and may have a default value.

This unit asks what happens when that promise **changes**. Programs are rarely all updated at the same moment, and saved records can outlive the code that wrote them. So old and new shapes end up meeting.

**An incident.** A shop's app saves each order as a record. A nightly report script adds up net sales:

```python
net = 0
for order in orders:
    # .get("discount", 0) means: use 0 if there is no "discount" key
    net = net + order["total"] - order.get("discount", 0)
```

One afternoon, a developer renames `discount` to `discount_amount` in the app. That night the script runs without any error.

| Order | `total` | Real discount | Discount the script sees |
| --- | --- | --- | --- |
| 1 | 500 | 50 | 0 |
| 2 | 300 | 0 | 0 |
| 3 | 200 | 20 | 0 |
| **Net sales** |  | **930** (correct) | **1000** (reported) |

The report is overstated by 70. Counting rows would not catch it: there are three orders either way. This is **silent schema drift**, meaning the data's shape changed, nobody told the reading program, and nothing failed loudly.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A teammate says, "My schema change is backward compatible." Which is promised: (a) the **old** script can read **new** records, or (b) the **new** script can read **old** records?
> 2. The new schema adds a field `currency` with no default. Which pairing fails: old script with new records, or new script with old records?

> [!check]- Answer & Why
>
> 1. **(b).** "Backward" is the new reader looking back at older data.
> 2. **The new script with old records.** The old records have no `currency`, and the new script has nothing to put there. The old script can simply ignore the extra field in new records.
>
> If you chose (a), you hold a very common belief. The sections below show how to replace it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two roles

Every time a record is exchanged, there are two schemas to name:

- **Writer schema:** the shape used by the program that *wrote* the record.
- **Reader schema:** the shape expected by the program that is *reading* it now.

In the incident, the updated app was the writer (new schema) and the nightly script was the reader (old schema). The script never declared a schema in a file. Its code, `order["total"]` and `order.get("discount", 0)`, **was** its reader schema.

"Old" and "new" describe versions of the schema. "Writer" and "reader" describe what a program is doing with a particular record.

#### Representational: two directions

```mermaid
flowchart LR
    subgraph B["BACKWARD test"]
        W1["Writer: OLD schema"] -->|"old record"| R2["Reader: NEW schema"]
    end
    subgraph F["FORWARD test"]
        W2["Writer: NEW schema"] -->|"new record"| R1["Reader: OLD schema"]
    end
```

#### Abstract: the rule

| Label for the change from old to new | Writer | Reader | What must work |
| --- | --- | --- | --- |
| **Backward compatible** | Old | **New** | New readers can read old data |
| **Forward compatible** | New | **Old** | Old readers can read new data |
| **Both** (often called *full* compatibility) | Each | The other | Both tests pass |
| **Neither** |  |  | Both tests fail |

A test passes only if **every** record that is valid under the writer schema can be read using the reader schema. One lucky record that happens to work does not count.

### First-Principles Mechanism & Misconceptions

#### Why a read succeeds or fails

A reader can only work with what it finds in the record, plus what its own schema tells it to do when something is absent. **Avro** (the schema notation from the last unit) makes this precise. It compares the writer schema with the reader schema field by field, matching by name:

| Situation | What the reader does | Result |
| --- | --- | --- |
| Field in both, same type | Takes the value | Works |
| Field in both, writer `int`, reader `long` (a larger whole-number type) | Converts the value upward | Works |
| Field in both, writer `long`, reader `int` | Refuses, because the value might not fit | **Error** |
| Field only in the writer schema | Ignores it | Works |
| Field only in the reader schema, **with** a default | Fills in the default | Works |
| Field only in the reader schema, **without** a default | Has no value to supply | **Error** |

The default that matters is always the **reader's**. It is the reader that is missing a value.

Here are the missing-field and extra-field rules in plain Python. This simplified version does not check types.

```python
def read_record(record, reader_fields):
    result = {}
    for field in reader_fields:          # only the reader's fields are visited,
        name = field["name"]             # so extra fields are ignored
        if name in record:
            result[name] = record[name]
        elif "default" in field:
            result[name] = field["default"]
        else:
            raise ValueError("missing field with no default: " + name)
    return result

reader_v2 = [{"name": "order_id"}, {"name": "total"},
             {"name": "currency", "default": "USD"}]

print(read_record({"order_id": 1, "total": 500}, reader_v2))
# {'order_id': 1, 'total': 500, 'currency': 'USD'}
```

#### Worked example: label a change

```text
v1 (old)                          v2 (new)
order_id : int                    order_id : int
total    : int                    total    : long
note     : string, default ""     currency : string, default "USD"
```

| Step | Action | Why |
| --- | --- | --- |
| 1. List differences | `total` widened, `note` removed, `currency` added | Unchanged fields cannot cause a new failure |
| 2. Backward: write v1, read v2 | `total`: int to long works. `note`: ignored. `currency`: filled with "USD". **Pass** | The new reader has a way to handle every difference |
| 3. Forward: write v2, read v1 | `total`: long to int **fails**. `note`: filled with "". `currency`: ignored. **Fail** | One failing field is enough to fail the whole direction |
| 4. Label | **Backward only** | Only the first test passed |

#### Faded example: you finish it

```text
v1 (old)                          v2 (new)
order_id : int                    order_id : int
total    : int                    total    : int
note     : string, default ""     gift     : boolean (no default)
```

> [!question] Complete steps 2 to 4  
> Step 1 is done: `note` was removed and `gift` was added. Now run the backward test, run the forward test, and give the label.

> [!check]- Answer & Why
>
> - **Backward** (write v1, read v2): `note` is ignored, but `gift` is missing and has no default. **Fail.**
> - **Forward** (write v2, read v1): `note` is missing, but the v1 reader has a default for it. `gift` is ignored. **Pass.**
> - **Label: forward only.** The removal was harmless in both directions. The addition without a default broke backward compatibility.

#### Misconception 1: "Backward compatible means old readers can read new data"

- **Predict:** A change is checked and labelled backward compatible only. You update the app (writer) and leave the old script running. Is that safe?
- **Refute:** No. In the worked example, the change was backward only. The old v1 script meets a `long` in `total` and fails.
- **Repair:** Say the whole sentence: "**New readers** can read **old data**." Old readers reading new data is *forward* compatibility.

#### Misconception 2: "Adding a field is always safe"

- **Predict:** Adding a field removes nothing, so can anything break?
- **Refute:** Yes. Without a default, a new reader fails on every old record. There is a second trap in **JSON Schema**: a schema with `"additionalProperties": false` rejects any field it does not list, so an old reader that validates against it rejects the new records.
- **Repair:** Ask two questions. Does the new reader have a value to use for old records? Will the old reader tolerate an extra field?

Note also that in JSON Schema, `default` is only a description. A standard validator does not fill in the missing value, so your reading code must do it.

#### Boundary conditions

**1. "Compatible" means readable, not correct.** Suppose `discount` and `discount_amount` both have default `0`. Avro's rules pass both tests, because each reader fills in `0` for the name it cannot find. The label is "both", yet the real discounts are lost, just as in the incident.

Avro lets a reader schema list a field's former names (`aliases`). That can help a **new** reader find old values, but it does nothing for an old reader, and you should check that your library supports it.

**2. Neighbouring versions can pass while distant ones fail.**

| Version | Field `ref` | Backward test |
| --- | --- | --- |
| v1 | `int` |  |
| v2 | removed | v2 reads v1: pass |
| v3 | `string`, default `""` | v3 reads v2: pass |

A v3 reader given a v1 record finds an `int` where it expects a `string`, and fails. If old records are still stored, test the new schema against **every** version they were written with.

#### What the label tells you to do

| Label | Upgrade order | Condition to check |
| --- | --- | --- |
| Backward only | All readers first, then writers | No old reader remains when new writing starts |
| Forward only | All writers first, then readers | New readers never need to read old records |
| Both | Either order | The meaning of each value is preserved |
| Neither | Neither order is safe | Redesign the change |

To redesign a rename: add the new field with a default while keeping the old one, have writers fill both, move every reader to the new name, and only then remove the old field. Check each of those steps with the same two tests.

### Contrasting Cases

| Case | Change | New reads old? | Old reads new? | Label | Deciding reason |
| --- | --- | --- | --- | --- | --- |
| A | Add `currency`, default `"USD"` (Avro) | Yes | Yes | Both | Default covers old records; extra field is ignored |
| B | Add `currency`, no default (Avro) | **No** | Yes | Forward only | Nothing to fill in for old records |
| C | Add `currency`, default in the new reader's code; old JSON Schema has `"additionalProperties": false` | Yes | **No** | Backward only | Old validation rejects the unknown field |
| **Non-example of safety** | `total` changes from dollars to cents, still `int` | Reads | Reads | Passes both shape tests | Values are misread by a factor of 100 |

In the last row, a record of 500 dollars becomes 50000 cents. The name and type are identical, so a shape check sees no change at all. A change of **meaning** needs its own protection, such as a new field name (`total_cents`) introduced through the careful rename steps above.

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Naming the writer and the reader, explain why adding a required field with no default is not backward compatible.

> [!check]- Answer & Why  
> The backward test uses the **old schema as writer** and the **new schema as reader**. Old records lack the field, the new reader expects it, and the reader has no default to supply. The read fails.

> [!question] 2. Discrimination  
> Label each Avro change backward, forward, both or neither.
>
> - X: remove `phone` (a `string` with no default).
> - Y: change `quantity` from `long` to `int`.
> - Z: rename `zip` to `postcode`, with no defaults and no aliases.

> [!check]- Answer & Why
>
> - **X: backward only.** The new reader ignores `phone`. The old reader requires it and has no default.
> - **Y: forward only.** An old `long` reader can accept a new `int`. A new `int` reader cannot accept an old `long`.
> - **Z: neither.** Each reader looks for a name the other writer never wrote, and has no default.

> [!question] 3. Novel transfer  
> A fitness app saves workout records. Phones update slowly, so old app versions will keep writing for months. Two years of records are stored. Tonight you update the server script that reads them, and you want it to use a new field, `device_model`. Which compatibility do you need, and how do you declare the field in Avro?

> [!check]- Answer & Why  
> You need **backward** compatibility, because the new reader will meet records written with the old schema, both stored ones and newly arriving ones.
>
> 
>
```json
{"name": "device_model", "type": ["null", "string"], "default": null}
```
>
> `null` honestly says "unknown". A made-up default such as `"iPhone"` would read without error and give false information. If other scripts still use the old schema, they ignore the new field, so this change is also forward compatible.
>
> If you have several old schema versions in storage, test the new reader against each of them.

> [!question] 4. Spiral link: nullable and default  
> A new schema adds `{"name": "middle_name", "type": ["null", "string"]}`. A teammate says, "It can be null, so old records are fine." Are they right?

> [!check]- Answer & Why  
> **No.** *Nullable* says which values are allowed. A *default* says what the reader uses when the writer had no such field. This declaration has no default, so a new reader fails on old records. Add `"default": null`, and list `"null"` first in the type.

### Retention Anchors

**Primitives**

- **Writer schema:** the shape the record was written with.
- **Reader schema:** the shape the reading program expects, whether declared in a file or implied by its code.
- **Backward:** new reader, old data.
- **Forward:** old reader, new data.

**Causal edges**

- Reader expects a field that is absent, and has a default → read continues.
- Reader expects a field that is absent, with no default → read fails.
- Writer sends an extra field → Avro ignores it; a closed JSON Schema rejects it.
- Backward only → upgrade readers first. Forward only → upgrade writers first, provided no old records remain to be read.

**Refuted beliefs**

- ~~Backward means old readers read new data.~~ That is forward.
- ~~Adding a field is always safe.~~ It depends on the default and on how the old reader treats extras.
- ~~Compatible means correct.~~ A record can read cleanly and still be wrong.

**The habit:** for any schema change, name who writes and who reads, test both directions, then label it.
