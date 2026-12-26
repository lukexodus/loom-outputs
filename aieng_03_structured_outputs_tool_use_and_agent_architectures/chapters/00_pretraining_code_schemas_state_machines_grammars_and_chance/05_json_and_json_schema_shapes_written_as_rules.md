## JSON and JSON Schema: Shapes Written as Rules

### Advance Organizer

**Where you are:** Chapter 0 (Pre-Training), Unit 5.

**Refresher:** In *Code You Will Write: Values, Collections, and Functions*, you built dictionaries (values found by key) and lists (values found by position) and passed them into functions.

**Problem this unit solves:** A program receives text from a file, a network reply, or a language model. Before it changes anything, such as inserting a database row, it must decide whether that text is safe to use.

Two terms come first:

- **JSON** (JavaScript Object Notation) is a plain-text format for writing data, readable by almost every programming language.
- A **schema** is a written set of rules describing what a piece of data must look like. **JSON Schema** is a standard for writing those rules in JSON itself.

By the end you can write a schema for an order record from a blank file, load JSON into Python, and tell *text that is not JSON* apart from *JSON with the wrong shape*. The rules here use only `type`, `properties`, `required`, and `items`. In this unit you check shape by hand.

> [!question] Entry Prediction  
> Here is a complete schema:
>
> 
>
```json
{
  "type": "object",
  "properties": {
    "order_id": {"type": "string"},
    "quantity": {"type": "integer"}
  }
}
```
>
> Which of these satisfy it? Commit to an answer and a reason for each.
>
> (a) `{}` (b) `{"order_id": 17}` (c) `{"colour": "red"}`

> [!check]- Answer & Why  
> **(a) passes, (b) fails, (c) passes.**
>
> `properties` is conditional: *if* a listed key is present, its value must obey the rule. Nothing here says any key must be present, so `{}` passes. In (b), `order_id` is present and is a number, not a string, so it fails. In (c), neither listed key appears, and JSON Schema allows unlisted keys by default.

### Concrete-to-Abstract Model

**A failing run with no error message**

A shop program sends a message list to a language model and asks for an order record as JSON. The request comes back with status 200. That says the request succeeded, not that the text inside is usable.

```python
import json

saved_rows = []  # stands in for a database table

reply_text = '{"order_id": "A-17", "sku": "MUG-01", "quantity": "two"}'
order = json.loads(reply_text)      # succeeds: the text is JSON
saved_rows.append(order)            # stands in for a database insert

total_cents = order["quantity"] * 450
print(len(total_cents))             # prints 1350
```

(`sku` is a short code naming a product.) Python repeats a string when you multiply it by a whole number, so `total_cents` is `"two"` written 450 times. Nothing crashed. With a real database, the bad row would now persist: a side effect that happened before anyone noticed the problem.

A different reply to the same request might look like this:

```text
Sure! Here is your order: {"order_id": "A-17", "quantity": 2}
```

Here `json.loads` raises `json.JSONDecodeError`, because the text as a whole is not JSON. A model builds its reply one sampled token at a time, so you cannot assume every run produces the same kind of reply.

**JSON: the value types**

| JSON type | Written like | Python after loading |
| --- | --- | --- |
| object (keys with values) | `{"a": 1}` | dictionary |
| array (ordered values) | `[1, 2, 3]` | list |
| string | `"two"` | `str` |
| number | `2`, `4.5`, `-1` | `int` or `float` |
| boolean | `true`, `false` | `True`, `False` |
| null ("no value") | `null` | `None` |

Syntax rules that differ from Python habits:

- Strings and keys use **double** quotes.
- No comma after the last entry, and no comments.
- `true`, `false`, and `null` are lowercase.
- The whole text is exactly one value. That value may contain many others, and it does not have to be an object: `"A-17"` alone is valid JSON.

**JSON Schema: three keywords to start**

A **keyword** is a key that JSON Schema gives a special meaning.

| Keyword | The question it asks |
| --- | --- |
| `type` | What kind of value is this? |
| `properties` | For each named key that is *present*, does its value obey that key's rule? |
| `required` | Are all of these keys present? |

The names for `type` are `"object"`, `"array"`, `"string"`, `"number"`, `"boolean"`, `"null"`, and `"integer"`. An integer is a number with no fractional part: `2` and `2.0` pass, while `2.5` and `"2"` fail.

`properties` and `required` only apply to objects. For any other kind of value they are skipped, so you need `"type": "object"` to insist on an object in the first place.

**Structural picture: two gates**

```mermaid
flowchart TD
    A["Text arrives"] --> B{"Gate 1: does it load as JSON?"}
    B -- "no" --> C["Not JSON<br/>fix quotes, commas, extra words"]
    B -- "yes" --> D{"Gate 2: does the value obey the schema?"}
    D -- "no" --> E["JSON, wrong shape<br/>fix keys or value types"]
    D -- "yes" --> F["Right shape"]
    F --> G["Check the meaning before<br/>any side effect"]
```

**Invariant:** no side effect happens until both gates pass. Gate 1 judges the *text*. Gate 2 judges the *loaded value*, so it cannot be asked until Gate 1 passes.

The two failures also need different responses. Suppose your program answers every problem with "send valid JSON". A wrong-shape reply already *is* valid JSON, so the message tells the model nothing about what to change. In a loop with no attempt limit, the same mistake could come back again and again.

### Worked -> Faded Practice + Misconception Repair

**Worked example: an order schema from a blank file**

Start with one record you want to accept, saved as `order_record.json`:

```json
{
  "order_id": "A-17",
  "paid": false,
  "customer": {"name": "Mina Park"},
  "lines": [
    {"sku": "MUG-01", "quantity": 2, "unit_price": 4.5},
    {"sku": "TEE-M", "quantity": 1, "unit_price": 12}
  ]
}
```

One example cannot tell you which parts are mandatory, so decide that before writing:

- Every order needs an ID, a paid flag, a customer name, and a list of lines.
- A customer *may* add a gift note.
- Every line needs a product code, a whole-number quantity, and a price.

The record is **nested**: values sit inside other values. The schema follows the same tree.

```mermaid
flowchart TD
    O["order: object"] --> I["order_id: string"]
    O --> P["paid: boolean"]
    O --> C["customer: object"]
    O --> L["lines: array"]
    C --> N["name: string"]
    C -. "optional" .-> G["gift_note: string"]
    L -- "items: every element" --> E["one line: object"]
    E --> S["sku: string"]
    E --> Q["quantity: integer"]
    E --> U["unit_price: number"]
```

**Step 1: fix the outer type.** Write `"type": "object"`. *Why:* this rejects a bare string, list, or number, which the key rules would otherwise skip.

**Step 2: name the outer keys.** Add each to `properties` with its type, then list the mandatory ones in `required`. *Why both:* one describes values, the other demands presence.

**Step 3: describe the nested object.** The rule for `customer` is a small schema of its own, with `type`, `properties`, and `required`. *Why:* `required` covers only the keys of its own object. Requiring `customer` at the top does not require `name` inside it.

**Step 4: describe the array.** Give `lines` an `items` rule, which every element must obey. *Why:* you do not know how many lines an order will have, so you describe a line once.

The finished `order_schema.json`:

```json
{
  "type": "object",
  "properties": {
    "order_id": {"type": "string"},
    "paid": {"type": "boolean"},
    "customer": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "gift_note": {"type": "string"}
      },
      "required": ["name"]
    },
    "lines": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "sku": {"type": "string"},
          "quantity": {"type": "integer"},
          "unit_price": {"type": "number"}
        },
        "required": ["sku", "quantity", "unit_price"]
      }
    }
  },
  "required": ["order_id", "paid", "customer", "lines"]
}
```

**Step 5: load JSON in code and apply Gate 1.** `json.load` reads from an open file, while `json.loads` reads from a string.

```python
import json

def load_text(text):
    try:
        return {"is_json": True, "value": json.loads(text)}
    except json.JSONDecodeError:
        return {"is_json": False, "value": None}

# "with" opens the file and closes it automatically afterwards
with open("order_schema.json", encoding="utf-8") as schema_file:
    schema = json.load(schema_file)

print(schema["required"])

replies = {
    "r1": '{"order_id": "A-17", "paid": false}',
    "r2": "{'order_id': 'A-17'}",
    "r3": '{"order_id": "A-17",}',
    "r4": '"A-17"',
}

for name, text in replies.items():
    result = load_text(text)
    if result["is_json"]:
        print(name, "is JSON, loaded as", type(result["value"]).__name__)
    else:
        print(name, "is NOT JSON")
```

Output:

```text
['order_id', 'paid', 'customer', 'lines']
r1 is JSON, loaded as dict
r2 is NOT JSON
r3 is NOT JSON
r4 is JSON, loaded as str
```

The separate `is_json` flag matters: the text `null` is valid JSON and loads as `None`, so `None` alone could not signal failure.

Loading the schema gives you an ordinary dictionary. **It checks nothing by itself.**

**Step 6: apply Gate 2 by hand.** Start at the outer value: check `type`, then `required`, then each present key under `properties`. Ask the same questions inside each nested object and each array element.

- `r1` has the wrong shape, because `customer` and `lines` are missing.
- `r4` has the wrong shape, because it is a string rather than an object.
- `r2` and `r3` never reach Gate 2.

> [!question] Faded Step  
> A return record looks like this:
>
> 
>
```json
{"return_id": "R-9", "refund": 4.5, "reason": "chipped",
 "lines": [{"sku": "MUG-01", "quantity": 1}]}
```
>
> `return_id`, `refund`, and `lines` are mandatory, and `reason` is optional. Each line needs `sku` and a whole-number `quantity`. Fill blanks 1 to 7:
>
> 
>
```text
{
  "type": __1__,
  "properties": {
    "return_id": {"type": "string"},
    "refund": {"type": __2__},
    "reason": {"type": "string"},
    "lines": {
      "type": __3__,
      __4__: {
        "type": "object",
        "properties": {
          "sku": {"type": "string"},
          "quantity": {"type": __5__}
        },
        "required": __6__
      }
    }
  },
  "required": __7__
}
```
>
> Then classify these two texts:
>
> X: `{"return_id": "R-9", "refund": 4.5, "lines": [{"sku": "MUG-01"}]}`
>
> Y: `{"return_id": "R-9", "refund": 4.5, "lines": [],}`

> [!check]- Answer & Why
>
> 1. `"object"`, because the record is a set of named values.
> 2. `"number"`, because a refund may have a fractional part.
> 3. `"array"`, because there can be any number of lines.
> 4. `"items"`, the rule applied to every element.
> 5. `"integer"`, because half a mug cannot be returned.
> 6. `["sku", "quantity"]`, the keys each line must have.
> 7. `["return_id", "refund", "lines"]`, leaving `reason` optional.
>
> **X is JSON with the wrong shape:** it loads, but its line has no `quantity`. **Y is not JSON:** there is a comma after the last entry, so it fails before the schema matters.

**Misconception repair 1: "Listing a field under `properties` makes it required."**

It does not. Compare what happens to `gift_note`:

| `gift_note` is... | Only in `properties` | In `properties` and `required` |
| --- | --- | --- |
| absent | passes | **fails** |
| present, a string | passes | passes |
| present, a number | fails | fails |
| present, `null` | fails | fails |

The last row is a separate trap. *Optional* means the key may be left out. It does not mean the value may be `null`, because `null` is not a string.

**Misconception repair 2: "Any valid JSON satisfies the schema."**

`"A-17"`, `[]`, and `{"order_id": "A-17"}` are all valid JSON, and all fail the order schema. Loading answers "Is this written correctly?" The schema answers "Is this the data I asked for?"

A loose schema can make the false belief look true. The schema `{"required": ["order_id"]}` accepts the value `42`, because `required` is skipped for anything that is not an object. Add `"type": "object"` to close that gap.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A courier service accepts delivery bookings.
>
> **1. Produce.** From a blank file, write `delivery_schema.json`:
>
> - `booking_id` (text), `address`, and `parcels` are mandatory.
> - `address` holds mandatory `street` and `city` text, plus optional `landmark` text.
> - `parcels` is a list. Each parcel needs a numeric `weight_kg` and may have a true/false `fragile`.
>
> **2. Transfer.** Label each text *not JSON*, *wrong shape*, or *right shape*.
>
> T1: `{"booking_id": "D-4", "address": {"street": "12 Hill Road", "city": "Northport"}, "parcels": []}`
>
> T2: `{"booking_id": "D-4", "address": {"city": "Northport"}, "parcels": [{"weight_kg": 2}]}`
>
> T3: `{"booking_id": "D-4", "address": {"street": "12 Hill Road", "city": "Northport"}, "parcels": [{"weight_kg": "2"}]}`
>
> T4: `{"booking_id": "D-4", "address": {"street": "12 Hill Road", "city": "Northport"}, "parcels": [{"weight_kg": 2, "fragile": True}]}`
>
> **3. Explain.** A teammate says: "`landmark` is listed under `properties`, so every booking that passes has a landmark." What is wrong with this reasoning?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```json
{
  "type": "object",
  "properties": {
    "booking_id": {"type": "string"},
    "address": {
      "type": "object",
      "properties": {
        "street": {"type": "string"},
        "city": {"type": "string"},
        "landmark": {"type": "string"}
      },
      "required": ["street", "city"]
    },
    "parcels": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "weight_kg": {"type": "number"},
          "fragile": {"type": "boolean"}
        },
        "required": ["weight_kg"]
      }
    }
  },
  "required": ["booking_id", "address", "parcels"]
}
```
>
> **2.**
>
> - **T1 is the right shape.** `items` judges each element, and an empty list has no element that can break the rule. A booking with no parcels may still be a business mistake, so check for it before saving.
> - **T2 is the wrong shape.** `street` is missing from `address`.
> - **T3 is the wrong shape.** `"2"` is a string, not a number.
> - **T4 is not JSON.** JSON writes `true`, not `True`.
>
> **3.** `properties` only sets a rule for `landmark` *when it appears*. Presence is demanded by `required`, which does not list it. A booking without a landmark therefore passes, and code that reads `address["landmark"]` directly would raise an error on it.

### Retention Anchors

**Core primitives**

- JSON values are objects, arrays, strings, numbers, booleans, and null.
- `type` sets the kind, `properties` sets rules for present keys, `required` demands presence, and `items` sets the rule for every array element.

**Causal edges**

- Text is not JSON → it cannot be loaded → there is no value to compare with the schema.
- Key missing from `required` → it may be absent → later code must handle its absence.
- Loading succeeds → only the writing is confirmed, not the shape.
- Side effect before both gates → bad data can persist.

**Boundary conditions**

- A right shape does not mean right content: `"quantity": -3` passes the order schema, as does a wrong price.
- Unlisted keys are allowed by default, so a misspelled optional key such as `gift_nte` passes unnoticed.
- An empty array satisfies an `items` rule.
- Python's loader also accepts `NaN`, `Infinity`, and `-Infinity`, which are not valid JSON.
- If an object repeats a key, Python silently keeps the last value.

**Next Steps**

In *Validating by Hand, Then in Code*, you turn the Gate 2 questions you asked by hand into Python checks.
