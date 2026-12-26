## How a Reader Resolves a Writer's Record

### Advance Organizer

In the rename incident, a producer (the program writing records) changed a column name, and a consumer (the program reading them) carried on with empty values. This unit gives you the exact rule that decides what a consumer receives, so you can predict it **before** you deploy.

Two terms to refresh:

- The **writer schema** describes the record as the producer wrote it.
- The **reader schema** describes the record the consumer's code expects.

A **default** is a stand-in value declared on a field in a schema. To **decode** means to turn stored bytes back into named values.

You will work with two schema systems, **Avro** and **JSON Schema**. They look alike and behave differently. Next, you will use these rules to classify kinds of schema change.

> [!question] Entry Prediction  
> An order pipeline uses Avro.
>
> - The producer's **old** schema had `currency` with `"default": "USD"`.
> - The producer deploys a **new** schema that has no `currency` field at all.
> - The consumer's reader schema still declares `currency` as a string with **no default**.
>
> What does the consumer get for `currency` on a newly written order?  
> (A) `"USD"` (B) `null` (C) a decoding error
>
> Commit to one answer and a reason before opening.

> [!check]- Answer & Why  
> **(C), an error.** The new data has no `currency`, and the reader schema offers no fallback. The old producer default plays no part: it is not in the writer schema used for this record, and even a writer's default is never consulted to fill a reader's field. The rest of this unit shows why.

### Intuition to Formalism

#### Concrete: bytes have no names

Here are a writer schema and a reader schema for the same order record.

```json
{"type": "record", "name": "Order", "fields": [
  {"name": "order_id",     "type": "long"},
  {"name": "amount_cents", "type": "long"},
  {"name": "coupon",       "type": "string"}
]}
```

```json
{"type": "record", "name": "Order", "fields": [
  {"name": "amount_cents", "type": "long"},
  {"name": "order_id",     "type": "long"},
  {"name": "channel",      "type": "string", "default": "unknown"}
]}
```

The first is the writer's and the second is the reader's. (`long` means a large whole number.)

Avro's compact binary form stores **only the values, in the writer's field order**. It stores no field names:

`[501] [1299] ["SPRING"]`

Suppose a consumer sliced these bytes using its own schema, by position. It would get `amount_cents = 501`, `order_id = 1299` and `channel = "SPRING"`. All three are wrong, and nothing raises an error.

So the reader needs **both** schemas. The writer schema says how to cut up the bytes. The reader schema says what to hand to your code. Assume for now that the consumer has been given the correct writer schema.

#### Representational: match by name

**Avro schema resolution** is the procedure that turns a writer's record into the reader's shape. It pairs fields **by name**, not by position.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Avro field matching by name (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<text x="130" y="35" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">Writer wrote</text>  
<text x="510" y="35" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">Reader receives</text>  
<g fill="`#eef2ff`" stroke="`#334155`">  
<rect x="20" y="55" width="220" height="40" rx="6" />  
<rect x="20" y="115" width="220" height="40" rx="6" />  
<rect x="20" y="175" width="220" height="40" rx="6" />  
<rect x="400" y="55" width="220" height="40" rx="6" />  
<rect x="400" y="115" width="220" height="40" rx="6" />  
<rect x="400" y="175" width="220" height="40" rx="6" />  
</g>  
<g font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="130" y="80">order_id = 501</text>  
<text x="130" y="140">amount_cents = 1299</text>  
<text x="130" y="200">coupon = "SPRING"</text>  
<text x="510" y="80">amount_cents = 1299</text>  
<text x="510" y="140">order_id = 501</text>  
<text x="510" y="200">channel = "unknown"</text>  
</g>  
<g stroke="`#2563eb`" stroke-width="2.5" fill="none">  
<line x1="240" y1="75" x2="400" y2="135" />  
<line x1="240" y1="135" x2="400" y2="75" />  
</g>  
<line x1="240" y1="195" x2="280" y2="195" stroke="`#b91c1c`" stroke-width="2.5" />  
<path d="M280 187 L296 203 M296 187 L280 203" stroke="`#b91c1c`" stroke-width="3" />  
<text x="285" y="232" text-anchor="middle" font-size="13" fill="`#b91c1c`">skipped</text>  
<line x1="345" y1="195" x2="398" y2="195" stroke="`#15803d`" stroke-width="2.5" stroke-dasharray="6 4" />  
<polygon points="400,195 390,190 390,200" fill="`#15803d`" />  
<text x="360" y="232" text-anchor="middle" font-size="13" fill="`#15803d`">reader default</text>  
</svg>

**Worked example, one decision at a time:**

| Step | Question | Result | Why |
| --- | --- | --- | --- |
| 0 | How are the bytes cut? | `501`, `1299`, `"SPRING"` | Only the writer schema matches the byte layout. |
| 1 | Reader wants `amount_cents`. Did the writer have it? | Yes: `1299` | The names match, so the different position is irrelevant. |
| 2 | Reader wants `order_id`. Did the writer have it? | Yes: `501` | Same rule. |
| 3 | Reader wants `channel`. Did the writer have it? | No. Use `"unknown"` | The **reader's** default fills the gap. |
| 4 | What about `coupon`? | Ignored | The reader never asked for it. |

Steps 3 and 4 are the idea of **reader defaults and ignored fields**: a missing field is filled from the reader's default, and an extra field is read past and discarded.

#### Abstract: the invariant

> **Every field in the output comes from the reader's list. Its value comes from the written data if the name exists there, otherwise from the reader's default, otherwise there is no output.**

```mermaid
flowchart TD
    A["Decode the bytes using the WRITER schema"] --> B["Take the next READER field"]
    B --> C{"Did the writer have this exact name?"}
    C -- Yes --> D["Use the written value"]
    C -- No --> E{"Does the READER field have a default?"}
    E -- Yes --> F["Use the reader default"]
    E -- No --> G["Error: no record comes out"]
    D --> H{"More reader fields?"}
    F --> H
    H -- Yes --> B
    H -- No --> I["Return the record without writer-only fields"]
```

The same rule as a small Python model. It starts *after* the bytes have been decoded with the writer schema.

```python
def resolve(written, reader_fields):
    result = {}
    for field in reader_fields:
        name = field["name"]
        if name in written:
            result[name] = written[name]
        elif "default" in field:          # a default of None still counts
            result[name] = field["default"]
        else:
            raise ValueError("no written value and no reader default: " + name)
    return result

written = {"order_id": 501, "amount_cents": 1299, "coupon": "SPRING"}
reader = [{"name": "amount_cents"}, {"name": "order_id"},
          {"name": "channel", "default": "unknown"}]
print(resolve(written, reader))
# {'amount_cents': 1299, 'order_id': 501, 'channel': 'unknown'}
```

Notice that `resolve` never receives the writer's defaults. It has no use for them.

> [!question] Faded Example: finish the resolution  
> Written data: `order_id = 88`, `amount_cents = 400`, `note = "gift"`.
>
> Reader fields:
>
> - `order_id`, long, no default
> - `currency`, string, default `"USD"`
> - `amount_cents`, long, no default
> - `region`, type `["null", "string"]` (may be null or text), no default
>
> Step 1: `order_id` exists in the data, so it is `88`.  
> Step 2: `currency` is ____ because ____.  
> Step 3: `amount_cents` is ____ because ____.  
> Step 4: `region` is ____ because ____.  
> Step 5: `note` is ____.  
> Final output: ____

> [!check]- Answer & Why
>
> - Step 2: `"USD"`, because the data lacks it and the reader has a default.
> - Step 3: `400`, because the names match.
> - Step 4: **error**, because the data lacks it and there is no default. Allowing null as a type does not supply a value.
> - Step 5: ignored.
> - Final output: **none**. Three fields resolving does not give you a partial record.
>
> If "region unknown" is acceptable to this consumer, the fix is to add `"default": null` to the reader's `region` field.

### First-Principles Mechanism & Misconceptions

Resolution answers two separate questions:

1. **What is physically in the data?** The writer schema answers this.
2. **What does this consumer's code need?** The reader schema answers this.

A reader default is the consumer saying, "If the data cannot give me this field, this value is acceptable to me." Only the consumer can make that statement about its own code.

#### Misconception 1: "The writer's default protects the reader"

> [!question] Predict  
> A producer renames `amount_cents` to `total_cents` and gives `total_cents` a `"default": 0`. The team says, "Old consumers are safe because there is a default." The old reader declares `amount_cents` with no default. What happens?

> [!check]- Answer & Why  
> **Refute:** the old reader gets an error. To resolution, a rename is two unrelated events: the writer has an extra field (`total_cents`, ignored, default and all), and it lacks a field the reader wants (`amount_cents`, no reader default).
>
> **Repair:** a fallback for a missing field must be in the **reader** schema, on the name the **reader** uses. Also ask whether you want a fallback at all. A reader default of `0` would stop the error and report zero revenue for every new order. For money, a loud failure is the better outcome.

#### Boundary conditions

- **Null is not absent.** If the writer had the field and wrote `null`, the reader receives `null`. Its default is not used.
- **Names must match exactly.** `userId`, `userid` and `user_id` are three different fields.
- **A writer default can matter while writing.** Some libraries use it when your program omits a value. The value is then stored in the bytes like any other, so resolution sees ordinary data.
- **Reader defaults are applied at read time.** Suppose you reprocess old events (a backfill) after changing a default from `"unknown"` to `"web"`. The same stored bytes now produce different output. For a repeatable backfill, keep a fixed, recorded reader schema.
- **Scope of this unit.** The examples use flat records with the same record name on both sides, and same-named fields keep the same type.

### JSON Schema Works Differently

**The incident:** a producer adds `gift_note` to its order events. A consumer checks each event against this JSON Schema, and from that moment rejects every new order.

```json
{
  "type": "object",
  "properties": {
    "order_id":     {"type": "integer"},
    "amount_cents": {"type": "integer"},
    "channel":      {"type": "string", "default": "web"}
  },
  "required": ["order_id", "amount_cents"],
  "additionalProperties": false
}
```

A JSON document carries its own field names. A JSON Schema **validator** checks that document and answers *valid* or *invalid*. It does not reshape it. JSON Schema calls fields **properties**.

The **content model** says what happens to properties the schema does not declare:

- **Open:** they are allowed. This is what you get if you leave out `additionalProperties`.
- **Closed:** they are forbidden. `"additionalProperties": false` does this in flat schemas like this one.

| The document... | Avro resolution | JSON Schema, open | JSON Schema, closed |
| --- | --- | --- | --- |
| has an undeclared field | drops it | valid, field **stays** | **invalid** |
| lacks an optional field that has a default | fills the default | valid, field **still absent** | same |
| lacks a `required` field that has a default | fills the default | **invalid** | **invalid** |

In the Avro column, "required" does not apply: every reader field must end up with a value.

In JSON Schema, `default` is a note about the field. Standard validation does not insert it, although some libraries offer that as an option. Your code must apply the fallback itself:

```python
channel = event.get("channel", "web")
```

If you write `event.get("channel")` and trust the schema to fill it, you get `None`. That is silent null substitution again.

#### Misconception 2: "Avro's compatibility rules carry over to JSON Schema"

> [!question] Predict  
> In Avro, a producer adding a field does not break an old reader. Does the same hold for a consumer using JSON Schema?

> [!check]- Answer & Why  
> **Refute:** only if the old reader's schema is **open**. A closed schema rejects the new property, as in the `gift_note` incident.
>
> **Repair:** before judging any JSON Schema change, check the content model. Then check the `required` list. Do not infer the outcome from `default`.

A further trap runs the other way. Suppose the old schema was open and did not declare `channel`. Old producers were therefore allowed to send `"channel": 3`. A new reader that declares `channel` as an optional string would reject that old document. In an open model, even adding an optional property is not guaranteed to be safe for old data.

### Contrasting Cases

The written data is `order_id = 501`, `amount_cents = 1299`. Only the Avro reader changes.

| Case | Reader declares | Outcome | Lesson |
| --- | --- | --- | --- |
| A | `order_id`, `amount_cents`, `channel` (default `"web"`) | `501, 1299, "web"` | Deliberate fallback |
| B | `order_id`, `amount_cents`, `channel` (no default) | Error | Loud failure |
| C | `order_id`, `total_cents` (nullable, default `null`) | `501, null` | A default hides a name mismatch |
| D | `order_id` | `501` | Extra data is ignored |

**Non-example:** a JSON Schema validator checks `{"order_id": 501, "amount_cents": 1299}` against the schema above. It answers "valid", and the document is unchanged, with no `channel`. A `default` appears in the schema, but no resolution has happened.

Cases B and C differ by one declaration. That declaration decides whether a mismatch stops the pipeline or flows into your dashboards and ML features.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A colleague says, "Avro matches fields by name, so my consumer only needs its own schema to decode." Explain what is wrong, then state the rule for filling each reader field.

> [!check]- Answer & Why  
> The binary data has no names, only values in the writer's order. The writer schema is needed to cut the bytes and attach names. Only then can names be matched. For each reader field: use the written value if the name exists, otherwise the reader default, otherwise raise an error.

> [!question] 2. Discrimination  
> Written: `user_id = 9`, `nickname = null`, `plan = "pro"`.  
> Reader: `plan`; `user_id`; `nickname` (type `["string", "null"]`, default `"anon"`); `tier` (default `"free"`).
>
> Give the output. Then say what changes if the reader also declares `signup_day` with no default.

> [!check]- Answer & Why  
> Output: `plan = "pro"`, `user_id = 9`, `nickname = null`, `tier = "free"`.
>
> `nickname` **was written**, as null, so `"anon"` is not used. `tier` was not written, so its default applies.
>
> Adding `signup_day` with no default produces an error and no record.

> [!question] 3. Novel transfer  
> You are backfilling last year's JSON events. Today's reader schema is **closed**. It no longer declares `coupon`, and it adds an optional `channel` with default `"web"`. An old event is `{"order_id": 1, "amount_cents": 500, "coupon": "X"}`.
>
> What happens, and what would you change?

> [!check]- Answer & Why  
> The event is **invalid**, because `coupon` is undeclared and the schema is closed. In Avro, dropping a field from the reader would have been harmless here.
>
> Either keep `coupon` declared as an optional property, or deliberately make the schema open. The first keeps the schema strict against other unknown fields.
>
> Passing validation still does not add `channel`. Apply `"web"` in your transformation code, and only if it is true of last year's orders.

> [!question] 4. Spiral link: defaults and compatibility  
> A new reader adds a field that old data lacks. (a) Which compatibility direction is being tested? (b) In Avro, is making the field nullable enough? (c) In JSON Schema, what decides whether the old document passes on this field's absence?

> [!check]- Answer & Why  
> (a) **Backward**: a new reader is reading old data.  
> (b) **No.** Nullable says which values are allowed. A default says what to use when the field is absent. You need `"default": null`.  
> (c) Whether the field is in **`required`**. A `default` does not rescue a missing required property.

### Retention Anchors

**Primitives**

- The writer schema cuts the bytes. The reader schema shapes the output.
- Avro fields are matched by name.
- A JSON Schema validator judges a document and does not reshape it.
- Open allows undeclared properties. Closed rejects them.

**Causal edges**

- Writer-only field → ignored by an Avro reader.
- Reader-only field with a default → filled.
- Reader-only field without a default → error.
- Rename plus reader default → quiet substitution.
- Closed JSON Schema plus undeclared property → rejection.
- Changed reader default plus backfill → different output from the same bytes.

**Refuted misconceptions**

- ✗ "The writer's default fills what the data lacks." ✓ Only the reader's default does.
- ✗ "Avro's rules apply to JSON Schema." ✓ Check the content model and `required`.
