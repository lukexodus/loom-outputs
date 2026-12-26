## Write a Compatibility Checker

### Advance Organizer

**The incident.** On Friday, the team that owns the `orders` database renames the column `amount` to `total_amount`. Your transformation reads each record with `row.get("amount", 0)`, which means "give me `amount`, or `0` if it is absent."

Nothing crashes and the row count matches the source. But the revenue dashboard shows zero for new orders, and an ML feature, "average order value", starts sliding toward zero. This is silent null substitution, with a zero instead of a null.

**Goal.** Build a small program that compares two schema versions *before* deployment, says who would break, and explains why.

**When to use it.** Run it whenever a record's schema changes, and before replaying stored records written under older versions.

**What you need from earlier units:**

- **Upgrade Order and Transitive Compatibility:** backward compatibility lets consumers upgrade first, forward compatibility lets producers upgrade first, and transitive means the promise holds against every earlier version.
- **Functions, Errors and Running a Script:** a function returns a value, `raise` signals an error, and `python3 file.py` runs a script.

**Two new ideas:**

- A **schema difference** is a list of what changed between an old and a new schema, field by field.
- A **directional compatibility function** answers one one-way question: "Can *this* reader read what *that* writer wrote?" Swapping the two inputs asks a different question.

The scope is **flat** Avro-style records, where no field contains another record or a list.

### Entry Prediction

> [!question] Predict before reading on  
> A teammate proposes this checker: `json.dumps(old) == json.dumps(new)`. It turns both schemas into text and compares the text.
>
> - **Change P:** the same two fields, listed in the opposite order.
> - **Change Q:** the new schema adds `currency`, a string with no default.
>
> 1. What does the teammate's checker say for P and for Q?
> 2. For Q, which breaks: a new consumer reading old data, or an old consumer reading new data?

> [!check]- Answer & Why
>
> 1. It says `False` for both. P is harmless because Avro matches fields by name, not position. Q is dangerous. The checker cannot tell them apart, and it gives no reason.
> 2. The **new consumer reading old data** breaks. It expects `currency`, the old data lacks it, and there is no default to use. The old consumer reading new data is fine because it ignores the extra field.
>
> So testing only "old reads new" would approve Q, and your next replay of old data would fail.

### Conceptual Why + Worked Example

#### Why it works: act out the reader

The reader walks through **its own** list of fields and tries to obtain a value for each one. A checker can follow the same steps using only the two schemas, with no data.

```mermaid
flowchart TD
    A["Take the next field the READER expects"] --> B{"Did the writer write it?<br/>(same name, or a reader alias)"}
    B -- yes --> C{"Can every written type<br/>be read by the reader?"}
    B -- no --> D{"Does the reader field<br/>have a default?"}
    C -- yes --> E["OK: use the written value"]
    C -- no --> F["Reject: type problem"]
    D -- yes --> G["OK: use the default"]
    D -- no --> H["Reject: no value available"]
```

A field that only the writer has never enters this loop, so the reader skips it.

#### Trace one change by hand

| Field | v1 (old) | v2 (new) |
| --- | --- | --- |
| `order_id` | long | long |
| `quantity` | int | long |
| `coupon` | null or string, default null | *(removed)* |
| `currency` | *(absent)* | string, no default |

An `int` holds smaller whole numbers than a `long`. Now run the flowchart twice:

| Field | Backward: v2 reads v1 | Forward: v1 reads v2 |
| --- | --- | --- |
| `order_id` | ✅ same type | ✅ same type |
| `quantity` | ✅ int fits in long | ❌ long may not fit in int |
| `coupon` | ✅ skipped | ✅ uses default null |
| `currency` | ❌ no value, no default | ✅ skipped |

Each direction has one failure, and the failures are on **different fields**.

#### Step 1: Refuse what you do not understand

Save the following code, through Step 4, in `compat.py`.

```python
PRIMITIVES = ["null", "boolean", "int", "long", "float", "double", "bytes", "string"]

def branches(field_type):
    # A list such as ["null", "string"] means "any one of these".
    if isinstance(field_type, list):      # is it already a list?
        options = field_type
    else:
        options = [field_type]            # wrap one type, so later code sees only lists
    for option in options:
        if option not in PRIMITIVES:
            raise ValueError(f"unsupported type: {option}")
    return options

def index_fields(schema):
    if schema.get("type") != "record":
        raise ValueError("only flat record schemas are supported")
    fields = {}                           # field name -> field definition
    for field in schema["fields"]:
        if field["name"] in fields:
            raise ValueError(f"duplicate field: {field['name']}")
        branches(field["type"])           # fail early on unknown shapes
        fields[field["name"]] = field
    return fields
```

**Why raise an error?** A checker that skips a shape it cannot read would report "compatible" without having checked it.

#### Step 2: Match names, then compare types

A **type promotion** is a written type that a reader may accept as another type. These are Avro's promotions.

```python
PROMOTIONS = {                 # written type -> other types that may read it
    "int": ["long", "float", "double"],
    "long": ["float", "double"],
    "float": ["double"],
    "string": ["bytes"],
    "bytes": ["string"],
}

def find_match(reader_field, writer_fields):
    # Try the reader's own name first, then its aliases (former names).
    for name in [reader_field["name"]] + reader_field.get("aliases", []):
        if name in writer_fields:
            return writer_fields[name]
    return None

def type_readable(writer_type, reader_type):
    for written in branches(writer_type):
        accepted = [written] + PROMOTIONS.get(written, [])
        if not any(t in accepted for t in branches(reader_type)):
            return False
    return True
```

`any(...)` is true if at least one item passes. The outer loop demands that **every** type the writer *might* write has somewhere to go. A writer that sometimes writes null therefore breaks a string-only reader.

#### Step 3: The directional compatibility function

```python
def can_read(reader, writer):
    """Return a list of reasons for rejection. An empty list means compatible."""
    writer_fields = index_fields(writer)
    reader_fields = index_fields(reader)
    reasons = []
    if writer["name"] not in [reader["name"]] + reader.get("aliases", []):
        reasons.append(f"record name {writer['name']} is unknown to the reader")
    for name, field in reader_fields.items():
        source = find_match(field, writer_fields)
        if source is None:
            if "default" not in field:    # NOT field.get("default")
                reasons.append(f"{name}: not written, and the reader has no default")
        elif not type_readable(source["type"], field["type"]):
            reasons.append(f"{name}: written as {source['type']}, cannot be read as {field['type']}")
    return reasons

def check(old, new):
    return {
        "backward": can_read(reader=new, writer=old),
        "forward": can_read(reader=old, writer=new),
    }
```

**Why `"default" not in field`?** A default of null is a real default, written `None` in Python. `field.get("default")` returns `None` both for "default is null" and for "there is no default".

**Why return reasons instead of `False`?** The person fixing the change needs the field and the cause.

#### Step 4: The schema difference

The compatibility function says *who breaks*. The difference says *what changed*, including changes that break nobody.

```python
def schema_diff(old, new):
    old_fields = index_fields(old)
    changes = []          # each entry is a pair: (kind of change, field)
    matched = []          # old names that still have a partner
    for name, field in index_fields(new).items():
        before = find_match(field, old_fields)
        if before is None:
            changes.append(("added", name))
            continue      # skip to the next field
        matched.append(before["name"])
        if before["name"] != name:
            changes.append(("renamed", f"{before['name']} -> {name}"))
        if sorted(branches(before["type"])) != sorted(branches(field["type"])):
            changes.append(("retyped", name))
        had = ("default" in before, before.get("default"))   # (exists?, value)
        has = ("default" in field, field.get("default"))
        if had != has:
            changes.append(("default changed", name))
    for name in old_fields:
        if name not in matched:
            changes.append(("removed", name))
    return changes
```

Sorting the type lists means that merely reordering `["null", "string"]` is not reported as a retype. A rename **without** an alias appears as "removed" plus "added", because the program cannot guess your intent.

#### Step 5: Run it on the traced example

Save this as `demo.py` and run `python3 demo.py`.

```python
from compat import check, schema_diff

v1 = {"type": "record", "name": "Order", "fields": [
    {"name": "order_id", "type": "long"},
    {"name": "quantity", "type": "int"},
    {"name": "coupon", "type": ["null", "string"], "default": None}]}

v2 = {"type": "record", "name": "Order", "fields": [
    {"name": "order_id", "type": "long"},
    {"name": "quantity", "type": "long"},
    {"name": "currency", "type": "string"}]}

print(schema_diff(v1, v2))
print(check(v1, v2))
```

The output, wrapped here for reading, matches the hand trace:

```text
[('retyped', 'quantity'), ('added', 'currency'), ('removed', 'coupon')]
{'backward': ['currency: not written, and the reader has no default'],
 'forward': ['quantity: written as long, cannot be read as int']}
```

#### Step 6: Test every class of change

Save this as `test_compat.py`. Each row states the verdict you expect *before* the code computes it.

```python
from compat import check

def record(fields):
    return {"type": "record", "name": "Order", "fields": fields}

ID = {"name": "id", "type": "long"}
X = {"name": "x", "type": "int"}
X_DEF = {"name": "x", "type": "int", "default": 0}
X_LONG = {"name": "x", "type": "long"}
X_TEXT = {"name": "x", "type": "string"}
X_NULL = {"name": "x", "type": ["null", "int"]}
X_NULL_DEF = {"name": "x", "type": ["null", "int"], "default": None}
Y = {"name": "y", "type": "int"}
Y_DEF = {"name": "y", "type": "int", "default": 0}
Y_ALIAS = {"name": "y", "type": "int", "aliases": ["x"]}

# label, old fields, new fields, backward ok?, forward ok?
CASES = [
    ("identical",              [ID, X],      [ID, X],          True,  True),
    ("reordered",              [ID, X],      [X, ID],          True,  True),
    ("add with default",       [ID],         [ID, X_DEF],      True,  True),
    ("add with null default",  [ID],         [ID, X_NULL_DEF], True,  True),
    ("add without default",    [ID],         [ID, X],          False, True),
    ("remove with default",    [ID, X_DEF],  [ID],             True,  True),
    ("remove without default", [ID, X],      [ID],             True,  False),
    ("default removed",        [ID, X_DEF],  [ID, X],          True,  True),
    ("widen int to long",      [ID, X],      [ID, X_LONG],     True,  False),
    ("narrow long to int",     [ID, X_LONG], [ID, X],          False, True),
    ("int to string",          [ID, X],      [ID, X_TEXT],     False, False),
    ("start allowing null",    [ID, X],      [ID, X_NULL],     True,  False),
    ("stop allowing null",     [ID, X_NULL], [ID, X],          False, True),
    ("rename, no alias",       [ID, X],      [ID, Y],          False, False),
    ("rename with alias",      [ID, X],      [ID, Y_ALIAS],    True,  False),
    ("rename, both defaulted", [ID, X_DEF],  [ID, Y_DEF],      True,  True),
]

failures = 0
for label, old, new, want_backward, want_forward in CASES:
    result = check(record(old), record(new))
    got = (result["backward"] == [], result["forward"] == [])
    if got != (want_backward, want_forward):
        failures += 1
        print("FAIL", label, result)

# A shape we do not understand must be refused, never passed.
nested = {"name": "x", "type": {"type": "array", "items": "int"}}
try:
    check(record([ID]), record([ID, nested]))
    failures += 1
    print("FAIL unsupported type was accepted")
except ValueError:
    pass                  # the error is what we wanted

print(f"{len(CASES) + 1} tests, {failures} failures")
```

Running `python3 test_compat.py` prints `17 tests, 0 failures`. The last table row passes in both directions, yet it can lose data. You will see why below.

### Faded Example

> [!question] Fill the three blanks, then predict the output  
> A replay reads records from **every** old version, so checking only the latest one may not be enough. Add this to `compat.py`. Here `history` lists earlier schemas, oldest first.
>
> 
>
```python
def check_history(history, new, mode, transitive):
    if mode == "full":
        directions = ________          # blank 1
    else:
        directions = [mode]            # "backward" or "forward"
    if transitive:
        olds = history
    else:
        olds = ________                # blank 2: a list with only the latest
    problems = []
    for old in olds:
        result = ________              # blank 3
        for direction in directions:
            for reason in result[direction]:
                problems.append(f"{direction}: {reason}")
    return problems
```
>
> The versions are:
>
> - **a:** `order_id`
> - **b:** `order_id`, plus `channel` (string, default `"web"`)
> - **c (new):** `order_id`, plus `channel` (string, **no** default)
>
> What does `check_history([a, b], c, "backward", transitive)` return when `transitive` is `False`, and when it is `True`?

> [!check]- Answer & Why
>
> 1. `["backward", "forward"]`, because full compatibility means both directions.
> 2. `history[-1:]`. This takes a list holding only the last item. It also stays safely empty when there is no history, whereas `[history[-1]]` would crash.
> 3. `check(old, new)`. The order matters because `check` decides reader and writer from it.
>
> With `False`, the result is `[]`, since records written with **b** contain `channel`.
>
> With `True`, the result is `['backward: channel: not written, and the reader has no default']`. Records written with **a** have no `channel`, and **c** no longer supplies one. Every neighboring pair passed, but the chain from **a** to **c** did not.

### Boundary Conditions & Failure Modes

"Compatible" means **the record can be decoded** under these rules. It does not mean the values are correct.

| Situation | What the checker does | What can go wrong | What to do |
| --- | --- | --- | --- |
| Rename where both names have defaults | Passes | The real value is replaced by the default | Review "added" plus "removed" pairs in the difference |
| `amount` changes from dollars to cents | Passes, with no difference | Totals are 100 times too large; row counts do not change | Never reuse a name for a new meaning |
| `long` to `double` | Passes backward | `9007199254740993` becomes `9007199254740992.0` | Do not promote IDs or exact counts |
| `bytes` to `string` | Passes | Bytes that are not valid text fail to decode | Test with real data |
| Default of the wrong type, such as `"abc"` for an int | Passes if only presence matters | The schema itself is invalid | Validate schemas with an Avro library too |
| Nested records, lists, enums, date-time annotations | Raises `ValueError` | Nothing passes unchecked | Add rules and tests before supporting them |
| Aliases | Honors them | Avro makes alias support optional, so your decoder may not | Test the decoder you deploy |
| JSON Schema | Not covered | Open and closed content models follow different rules | Write a separate checker |

**Where it sits in the pipeline.** Run the check before the producer's new schema goes live. If an unreadable record reaches your consumer anyway, stop loudly and do **not** confirm that source position. Alert someone quickly, because a replication slot keeps holding log while you are stopped.

A passing check also does nothing about duplicate delivery. Retries and replays still need an idempotent sink to be effectively-once.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Work this out without running code or looking back.
>
| Field | Old `Payment` | New `Payment` |
| --- | --- | --- |
| `payment_id` | long | long |
| `fee` | float | double |
| `method` | string | null or string, no default |
| `memo` | null or string, default null | *(removed)* |
| `status` | *(absent)* | string, default `"ok"` |
>
> (`double` is a more precise decimal-number type than `float`.)
>
> 1. List the schema difference.
> 2. List every rejection reason in each direction.
> 3. Who should upgrade first: producers or consumers?
> 4. Write `silent_fills(reader, writer)`, which returns the names of reader fields that would be filled from defaults.

> [!check]- Answer & Why
>
> 1. `fee` retyped, `method` retyped, `status` added, `memo` removed.
> 2. **Backward:** none. Float promotes to double, a string fits "null or string", `status` has a default, and `memo` is skipped.  
>    **Forward:** two reasons. `fee` is written as double, which a float reader cannot accept. `method` may be written as null, which a string-only reader cannot accept. `memo` is fine because the old reader has a default.
> 3. **Consumers first.** Only backward compatibility holds, so old consumers cannot safely receive new records.
> 4. One solution:
>
> 
>
```python
def silent_fills(reader, writer):
    writer_fields = index_fields(writer)
    filled = []
    for name, field in index_fields(reader).items():
        if find_match(field, writer_fields) is None and "default" in field:
            filled.append(name)
    return filled
```
>
> For this pair, the new reader on old data fills `status`, and the old reader on new data fills `memo`. These may be intended, but they should be visible.

> [!question] Transfer: a mobile app's settings file  
> Version 1 saves `theme` (string, default `"light"`) and `font_size` (int, default `12`). Version 2 renames `font_size` to `text_size`, with the same type and default. A user has chosen size 20. Phones may open files written by either version.
>
> 1. What does the checker say without an alias?
> 2. What does the user experience?
> 3. Does adding the alias `font_size` solve it?

> [!check]- Answer & Why
>
> 1. **Both directions pass**, because each reader can use a default for the name it cannot find. The difference reports `text_size` added and `font_size` removed.
> 2. The size silently becomes 12 when version 2 opens an old file, and also when version 1 opens a new one.
> 3. **Only halfway.** Version 2 can now recover 20 from old files. Version 1 was built without knowing the name `text_size`, so it still shows 12. The simplest safe choice is to keep the stored name `font_size` and change only the label on screen.
>
> The lesson carries to any stored or transmitted records: a passing verdict plus a default can still discard real information.

### Retention Anchors

**Decision triggers**

- **A schema is changing:** get the difference, then check the directions your rollout needs.
- **Old records will be replayed:** check backward against every version still stored.
- **The difference shows "added" and "removed" together:** ask whether it is a rename.

**Invariants**

- Backward means `reader=new, writer=old`. Forward means `reader=old, writer=new`.
- A reader field needs either a readable written value or a default.
- An unsupported shape raises an error. It never passes.

**Error traps**

- Comparing schema text is not a compatibility check.
- Passing one direction says nothing certain about the other.
- A null default is still a default.
- Passing neighboring versions does not prove the whole history passes.
- Compatible means decodable, not correct.

**Next:** you will build a tiny schema registry, which stores schema versions and can put this checker to work on each proposed change.
