## Schemas: Types, Optional Fields and Defaults

### Advance Organizer

In ch00.it07 you turned Python dictionaries into JSON text with `json.dumps` and back again with `json.loads`.

A database table refuses some bad rows because each column has declared rules. JSON text does not carry those rules with it. Once an order leaves the table as JSON, the program receiving it has to check the rules itself.

Here is an incident. A shop app sends each order as one line of JSON. Money is stored as whole **centavos** (₱450.00 is `45000`), which avoids decimal rounding. One day an app update renames `total_centavos` to `total`, and nobody tells the person who maintains the nightly revenue script. This kind of unannounced change in the shape of data is called **schema drift**.

> [!question] Entry Prediction  
> What does this script do: crash, or print something? If it prints, what?
>
> 
>
```python
import json

lines = [
    '{"order_id": 1, "total_centavos": 45000}',
    '{"order_id": 2, "total": 12000}',
    '{"order_id": 3, "total": 30000}',
]

revenue = 0
for line in lines:
    order = json.loads(line)
    revenue += order.get("total_centavos", 0)

print(len(lines), revenue)
```

> [!check]- Answer & Why  
> It prints `3 45000`. It does not crash.
>
> - All three lines are well-formed JSON, so `json.loads` accepts them.
> - `.get("total_centavos", 0)` returns `0` when the key is missing, so orders 2 and 3 add nothing.
> - The order count is still 3, so a check that only counts records passes.
> - The true revenue is 87000 centavos (₱870.00). The script reports ₱450.00.
>
> Nothing in the script ever stated what an order **must** look like.

### Chunked Structure & Dual Coding

#### Chunk 1: A schema is a promise about record shape

A **record** is one bundle of named values, such as one order. Each named slot is a **field**. In a Python dictionary, the field name is the **key**.

A **schema** is a written promise about records:

1. which fields exist,
2. what **type** of value each holds (whole number, text, and so on),
3. which may be left out or left empty.

A record **conforms** if it keeps every part of the promise. Checking this is called **validating**.

Two widely used ways to write a schema are **Avro** and **JSON Schema**. Both are themselves written as JSON.

#### Chunk 2: One order, two notations

**Avro:**

```json
{
  "type": "record",
  "name": "Order",
  "fields": [
    {"name": "order_id",       "type": "long"},
    {"name": "total_centavos", "type": "long"},
    {"name": "coupon_code",    "type": ["null", "string"], "default": null},
    {"name": "currency",       "type": "string", "default": "PHP"}
  ]
}
```

**JSON Schema:**

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "order_id":       {"type": "integer"},
    "total_centavos": {"type": "integer"},
    "coupon_code":    {"type": ["string", "null"]},
    "currency":       {"type": "string", "default": "PHP"}
  },
  "required": ["order_id", "total_centavos"],
  "additionalProperties": false
}
```

**Reading the shape:**

| Meaning | Avro | JSON Schema |
| --- | --- | --- |
| A record | `"type": "record"` | `"type": "object"` |
| Its fields | `"fields"` list | `"properties"` |
| Whole number | `"int"` (32-bit), `"long"` (64-bit) | `"integer"` |
| Text | `"string"` | `"string"` |

**Reading presence and emptiness:**

| Question | Avro | JSON Schema |
| --- | --- | --- |
| May it be `null`? | Only if `"null"` is one of its types | Only if `"null"` is one of its types |
| Must the key be there? | Yes, every field (see the rule below) | Only if listed in `"required"` |
| What does `default` do? | Used when reading data that lacks the field | A note only; validating does not insert it |
| Extra keys? | Not part of the record | Allowed unless `"additionalProperties": false` |

`null` is JSON's "no value here", which Python reads as `None`. A list of allowed types in Avro is called a **union**. When the default is `null`, put `"null"` first in the union, because Avro tools may reject the schema otherwise.

#### Chunk 3: Required, optional, nullable, default

These answer **different questions**:

| Term | Question it answers |
| --- | --- |
| **Required** | Must the key be present? |
| **Optional** | May the key be absent? (the opposite of required) |
| **Nullable** | If present, may the value be `null`? |
| **Default** | What value stands in when the field is absent, if something applies it? |

**Our hand rule for Avro:** a record conforms only if every declared field is present with an allowed value, with no extra keys. A default does not excuse a missing field when data is written. Libraries differ here. For example, Python's `fastavro` can fill in defaults and ignore extra keys unless you turn on stricter options. The strict rule is this unit's choice, so that nothing is filled or dropped without your knowing.

We are checking plain Python-style data. Avro also has its own JSON encoding, which writes non-null union values differently, so do not use that encoding for these exercises.

#### Chunk 4: The hand-check procedure

Run this once for each declared field.

```mermaid
flowchart TD
    A["Take one declared field"] --> B{"Is the key in the record?"}
    B -- "No" --> C{"Which notation?"}
    C -- "Avro, hand rule" --> X["REJECT"]
    C -- "JSON Schema" --> D{"Listed in required?"}
    D -- "Yes" --> X
    D -- "No" --> P["PASS: field stays absent"]
    B -- "Yes" --> E{"Is the value null?"}
    E -- "Yes" --> F{"Is null an allowed type?"}
    F -- "No" --> X
    F -- "Yes" --> Q["PASS"]
    E -- "No" --> G{"Does the value match the type?"}
    G -- "No" --> X
    G -- "Yes" --> Q
```

Then check for **extra keys**. One failure anywhere rejects the whole record. Notice that `default` never decides pass or fail in this procedure.

#### Worked Example A: the two schemas disagree

Record: `{"order_id": 8, "total_centavos": 12000}`

| Step | JSON Schema | Avro | Why |
| --- | --- | --- | --- |
| `order_id` | pass | pass | Present, whole number |
| `total_centavos` | pass | pass | Present, whole number |
| `coupon_code` | pass | **fail** | Absent: not in `required`, but Avro's rule needs it |
| `currency` | pass | **fail** | Absent: a default does not make it present |
| Verdict | **conforms** | **does not conform** |  |

After JSON Schema validation, the dictionary **still has no `currency` key**. Your code must supply `"PHP"` itself if it needs it, for instance with `order.get("currency", "PHP")`.

The two schemas above are therefore **not equivalent**, even though they list the same four fields.

#### Worked Example B: a wrong type

Record: `{"order_id": 7, "total_centavos": "45000", "coupon_code": null, "currency": "PHP"}`

1. `order_id` is a whole number, so it passes.
2. `total_centavos` is `"45000"`. The quotation marks make it **text**, so it fails. Neither kind of check should guess that you meant a number.
3. `coupon_code` is `null`, and `null` is allowed, so it passes.
4. `currency` is text, so it passes.

Both schemas reject the record because of step 2.

#### Faded Example 1

> [!question] Finish the check  
> Record: `{"order_id": 9, "total_centavos": 30000, "coupon_code": "SALE", "currency": null}`
>
> - `order_id`: pass
> - `total_centavos`: pass
> - `coupon_code`: ____ because ____
> - `currency`: ____ because ____
> - Verdict under each schema: ____

> [!check]- Answer & Why
>
> - `coupon_code`: **pass**, because text is one of its allowed types.
> - `currency`: **fail**, because its type is `"string"` only, so `null` is not allowed.
> - Both schemas **reject** the record.
>
> The default `"PHP"` does not rescue it. The key is present, and its value is `null`. "Present but null" is a different situation from "absent".

#### Faded Example 2: back to the incident

> [!question] Do the whole check  
> Judge `{"order_id": 3, "total": 30000}` under both schemas. List **every** reason for failure.

> [!check]- Answer & Why  
> **JSON Schema rejects it** for two reasons:
>
> - `total_centavos` is required and absent.
> - `total` is an extra key, and `additionalProperties` is `false`.
>
> **Avro's hand rule rejects it** because `total_centavos`, `coupon_code` and `currency` are absent and `total` is extra.
>
> Either schema would have exposed the rename at the first changed order, provided the script actually ran the check.

#### Putting the promise into the script

Save the JSON Schema above as `order_schema.json`, install the checking library with `pip install jsonschema`, and use it with the `lines` from the Entry Prediction:

```python
import json
from jsonschema import validate

with open("order_schema.json") as f:
    order_schema = json.load(f)

revenue = 0
for line in lines:
    order = json.loads(line)                       # Is it JSON?
    validate(instance=order, schema=order_schema)  # Does it keep the promise?
    revenue += order["total_centavos"]

print(revenue)
```

On the second line of data, `validate` raises a `ValidationError` and the script stops before printing a total. A loud stop is safer here than a wrong number. If you catch the exception with `try/except`, record the rejected order and report it. Silently skipping it recreates the incident.

### Discriminative Contrast

#### Absent, null and empty

| Record | Key present? | Value | `order.get("currency", "PHP")` |
| --- | --- | --- | --- |
| `{}` | No | none at all | `"PHP"` |
| `{"currency": None}` | Yes | `None` | `None` |
| `{"currency": ""}` | Yes | empty text | `""` |
| `{"currency": "USD"}` | Yes | `"USD"` | `"USD"` |

Python's `.get` fallback applies **only when the key is absent**. An empty string is real text, so a schema that only says `"string"` accepts it.

#### Optional, nullable, has a default

| JSON Schema setup | `{}` | `{"x": null}` |
| --- | --- | --- |
| Optional, type `"string"` | accept | reject |
| Required, type `["string", "null"]` | reject | accept |
| Optional, type `["string", "null"]` | accept | accept |
| Required, type `"string"`, with a default | reject | reject |

The last row shows that writing a default makes a field neither optional nor nullable.

#### Parses, conforms, correct

| Check | Question | What slips through |
| --- | --- | --- |
| Parses | Is this well-formed JSON? | `42`, `[]`, `{"banana": true}` |
| Conforms | Does it keep the schema's promise? | A believable but wrong value |
| Correct | Does it match what really happened? | Needs further checks beyond shape and type |

`json.loads` performs only the first check. A schema adds the second. Neither one proves the third.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Produce the notation  
> Write:
>
> - (a) a JSON Schema property `voucher` that may be left out, but must be text if present,
> - (b) an Avro field `discount_centavos`, a `long` with default `0`,
> - (c) an Avro field `note` that may be `null`, with default `null`.

> [!check]- Answer & Why  
> (a) Inside `"properties"`:
>
> 
>
```json
"voucher": {"type": "string"}
```
>
> Also leave `voucher` **out of** `"required"`. Do not add `"null"`, because "may be left out" does not mean "may be null".
>
> (b)
>
> 
>
```json
{"name": "discount_centavos", "type": "long", "default": 0}
```
>
> This is not nullable. A default of `0` does not allow `null`.
>
> (c)
>
> 
>
```json
{"name": "note", "type": ["null", "string"], "default": null}
```
>
> The union permits `null`, and `"null"` comes first to match the default.

> [!question] 2. Conforming, but is it right?  
> A customer paid ₱450.00. The record is `{"order_id": 11, "total_centavos": 450, "coupon_code": null, "currency": "PHP"}`. Does it conform? Would counting the records reveal a problem?

> [!check]- Answer & Why  
> It conforms under **both** schemas, since every field has an allowed type. It is still wrong: 450 centavos is ₱4.50. Someone sent pesos where centavos were expected. The record count is unaffected, because one wrong record is still one record. A schema checks what you wrote into it, and these schemas say only "whole number".

> [!question] 3. Predict the Python  
> What are `a` and `b`?
>
> 
>
```python
order = {"currency": None}
a = "currency" in order
b = order.get("currency", "PHP")
```

> [!check]- Answer & Why  
> `a` is `True` and `b` is `None`. The key exists, so `.get` returns its stored value and ignores the fallback.

> [!question] 4. Refute the claim  
> A teammate says: "`currency` has a default in our JSON Schema, so after validation every order will have a currency." What is wrong?

> [!check]- Answer & Why  
> Validating judges a record. It does not fill in the `default`. An order without `currency` passes and still lacks the key, so `order["currency"]` would raise a `KeyError`. Apply the fallback in your own code, and decide separately what an explicit `null` should mean. Here the schema rejects it.

### Retention Anchors

- **Schema = promise:** field names, types, presence and emptiness.
- **Optional** is about the **key**. **Nullable** is about the **value**. **Default** is a **stand-in** that something has to apply.
- **Absent ≠ `null` ≠ `""` ≠ `0`.**
- **JSON Schema:** `properties` describes fields, and `required` demands them.
- **Avro:** nullable means a union with `"null"`. A default does not excuse omission under our writing rule.
- **Parses → conforms → correct** are three separate claims.
- **Fail loudly:** `.get(key, 0)` on a must-have money field can hide drift. Validate, then use `order[key]`.
