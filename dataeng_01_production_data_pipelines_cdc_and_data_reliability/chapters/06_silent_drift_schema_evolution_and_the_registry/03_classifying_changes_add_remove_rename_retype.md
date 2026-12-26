## Classifying Changes: Add, Remove, Rename, Retype

### Advance Organizer

**The incident.** At 12:00 an orders team renames a field from `amount_cents` to `total_cents`. The values do not change. The pipeline does not crash. At midnight the row count matches the source exactly, but the day's revenue is about half of what it should be.

The pipeline was still using the old schema, where `amount_cents` defaulted to `null`. Every afternoon record therefore decoded with an empty amount, and `SUM` skipped it. This is **silent null substitution**, and a row-count check cannot see it.

**Goal.** Given any proposed change to a record's shape, work out who can still read what, and whether the values survive.

**When to use this.** Run the procedure before a column is added, removed, renamed or retyped anywhere that records outlive the code that wrote them. Examples are CDC (change data capture) events, a raw change table, or messages waiting in a topic.

**Refresher from the last unit.** A reader matches the writer's fields to its own **by name**, ignores extra writer fields, fills missing ones from its own **default**, and raises an error if there is no default.

This unit uses Avro's rules unless it says otherwise. *Decoding* means turning stored data back into a record by following those rules.

> [!question] Entry Prediction  
> A field is renamed from `amount_cents` to `total_cents`. Values are unchanged. Both the old and new schemas give the field `"default": null`. What happens when readers and writers are on different schemas?
>
> - (a) Decoding raises an error.
> - (b) Decoding succeeds and the values arrive.
> - (c) Decoding succeeds and the values are lost.

> [!check]- Answer & Why  
> **(c).** The decoder has no idea that the two names mean the same thing. It sees one field it expects but cannot find, so it uses the default. It also sees one field it does not recognize, so it ignores it. Both actions are legal, so nothing raises an error.
>
> Unchanged values do not help, because the reader never connects them to the name it is looking for.

---

### Conceptual Why + Worked Example

#### Why one change needs two tests

You met **backward** and **forward compatibility** in Chapter 0. A schema change creates two different mismatched pairs, and each can fail on its own.

The **two-direction compatibility test** runs the reader's matching rules once for each pair:

| Pass | Reader uses | Data was written with | If it passes |
| --- | --- | --- | --- |
| 1 | **new** schema | **old** schema | backward compatible |
| 2 | **old** schema | **new** schema | forward compatible |

To keep the names straight, stand where the reader stands. A new reader looking *back* at old data is the backward test.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Two clerks. One with a new rulebook fills a default for a box missing from an old form. One with an old rulebook skips an unfamiliar box on a new form.](Attachments/ch06_it03_v1.jpg)
*Left is the backward test (new reads old). Right is the forward test (old reads new).*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

In the picture, the rulebook is the reader schema, the form is a record written under the writer schema, and each box is a field.

**Where the analogy breaks:** a human clerk might guess that a box labeled "Total" is the old "Amount" box. A decoder never guesses. A clerk might also accept a number because it happens to fit in the box, while a decoder judges the *declared types*.

#### The procedure

1. Write the old and new schemas side by side.
2. **Pass 1:** the new schema reads the old one. Check every reader field.
3. **Pass 2:** swap the roles and check every reader field again.
4. Record a verdict for each direction. One failing field fails that whole direction.
5. **Audit the values.** For each passing direction, ask what was defaulted, ignored or altered.

For each reader field, follow this path:

The diagram uses two new ideas.

- **Type promotion** is a fixed list of conversions the decoder may perform when the writer's type differs from the reader's.
- A **field alias** is an alternative name listed on a reader's field, so it can match data written under that name.

#### Type promotion: mostly one-way

| Writer's type | Reader may declare |
| --- | --- |
| `int` | `long`, `float`, `double` |
| `long` | `float`, `double` |
| `float` | `double` |
| `string` | `bytes` |
| `bytes` | `string` |

Anything not listed, and not an exact match, is an error for these simple types. There is no `long` → `int`. The `string`/`bytes` pair is the unusual two-way case, and reading bytes as text still assumes they hold valid text (UTF-8).

#### Worked example: widen a type and add a field

Orders are approaching the largest value an `int` can hold, 2,147,483,647 (about 21.47 million currency units when stored in cents). The team also wants to record a currency.

Old schema:

```json
{"type": "record", "name": "Order", "fields": [
  {"name": "order_id",     "type": "long"},
  {"name": "amount_cents", "type": "int"}
]}
```

New schema:

```json
{"type": "record", "name": "Order", "fields": [
  {"name": "order_id",     "type": "long"},
  {"name": "amount_cents", "type": "long"},
  {"name": "currency",     "type": ["null", "string"], "default": null}
]}
```

**Pass 1: new reader, old data** `{order_id: 7001, amount_cents: 1250}`

| Reader field | Found in writer? | Rule applied | Result |
| --- | --- | --- | --- |
| `order_id` | yes | same type | 7001 |
| `amount_cents` | yes | `int` promoted to `long` | 1250 |
| `currency` | no | reader has a default | `null` |

Verdict: **backward passes**. The `null` is honest, since old records never stated a currency.

**Pass 2: old reader, new data** `{order_id: 7002, amount_cents: 900, currency: "EUR"}`

| Reader field | Found in writer? | Rule applied | Result |
| --- | --- | --- | --- |
| `order_id` | yes | same type | 7002 |
| `amount_cents` | yes | `long` → `int` is not a promotion | **error** |
| *(`currency`, writer only)* | — | ignored | — |

Verdict: **forward fails**.

Notice that 900 fits easily in an `int`. It still fails, because Avro compares the writer's declared type with the reader's. Widening is therefore **not** safe in both directions.

#### Deriving the four change types

Do not memorize this table. Each cell follows from the diagram, so cover the right two columns and derive them.

| Change | Pass 1: new reads old | Pass 2: old reads new |
| --- | --- | --- |
| **Add** a field | needs a default in the **new** schema | passes; extra field ignored |
| **Remove** a field | passes; extra field ignored | needs a default in the **old** schema |
| **Retype** `int` → `long` | passes by promotion | fails |
| **Retype** `long` → `int` | fails | passes by promotion |
| **Retype** `string` → `int` | fails | fails |

Removing is adding viewed from the other side. This has a practical consequence: when you remove a field, the default that rescues old readers must **already be in the old schema**. Editing the new schema cannot supply it.

#### Rename: a remove and an add at once

Without an alias, the decoder treats a rename as removing one name and adding another. To add an alias, put the old name on the new field:

```json
{"name": "total_cents", "type": ["null", "int"], "default": null,
 "aliases": ["amount_cents"]}
```

| Rename setup | New reads old | Old reads new |
| --- | --- | --- |
| No alias, no defaults | error | error |
| No alias, both have defaults | passes, **value lost** | passes, **value lost** |
| Alias, old field has no default | passes, value kept | error |
| Alias, old field has a default | passes, value kept | passes, **value lost** |

The alias helps only Pass 1. The old schema was written before the new name existed, so it has no alias pointing forward to it.

The second row is the noon incident. **A passing verdict means "decodes without error," not "keeps the data."** That is why step 5 exists.

---

### Faded Example

A proposed change renames a customer field (with an alias), widens `qty`, and removes `note`.

Old schema fields:

```json
{"name": "order_id", "type": "long"}
{"name": "cust_id",  "type": "long"}
{"name": "qty",      "type": "int"}
{"name": "note",     "type": ["null", "string"]}
```

New schema fields:

```json
{"name": "order_id",    "type": "long"}
{"name": "customer_id", "type": "long", "aliases": ["cust_id"]}
{"name": "qty",         "type": "long"}
```

> [!question] Fill in the blanks  
> **Pass 1: new reads old**

| Field | Rule applied | Result |
| --- | --- | --- |
| `order_id` | same type | carried |
| `customer_id` | matched through alias | carried |
| `qty` | ___ | ___ |
| `note` (writer only) | ___ | ___ |

> **Pass 2: old reads new**

| Field | Rule applied | Result |
| --- | --- | --- |
| `order_id` | same type | carried |
| `cust_id` | ___ | ___ |
| `qty` | ___ | ___ |
| `note` | ___ | ___ |

> Give the verdict for each direction.

> [!check]- Answer & Why  
> **Pass 1 passes.**
>
> - `qty`: `int` is promoted to `long`, so the value is carried.
> - `note`: it exists only in the writer, so it is ignored. Confirm that no consumer of the new output still needs it.
>
> **Pass 2 fails, for three independent reasons.**
>
> - `cust_id`: the writer only has `customer_id`, the old reader has no matching alias, and there is no default. Error.
> - `qty`: `long` cannot be promoted to `int`. Error.
> - `note`: the writer lacks it and the old reader has no default. Error. A type that *allows* `null` does not *supply* `null`. Nullable is not the same as having a default.
>
> Fixing any one of these still leaves the other two, so check every field even after finding the first error.

---

### Boundary Conditions & Failure Modes

**1. Alias support can be missing.** The Avro specification makes alias handling optional for implementations. Test the actual decoder you deploy with a record written under the old name, and assert on the *value*, not only on the absence of an error.

**2. A default can invent facts.** If the new `currency` field defaulted to `"USD"`, every old order would claim to be in US dollars. It decodes cleanly and may be false.

**3. Promotion can change values.** `long` → `double` and `int` → `float` are allowed but can lose precision. For example, 16,777,217 stored as a `float` becomes 16,777,216.

**4. Nullability can fail late.** Suppose `string` becomes `["null", "string"]`. An old `string` reader handles new records that contain text, then errors on the first `null`. Mark Pass 2 as **failed**, because the new schema permits a record the old reader cannot read. A test sample without nulls would mislead you.

**5. Meaning is invisible.** If `amount_cents` starts holding whole currency units with the same name and type, both passes succeed. The test inspects names, types and defaults, never what a number means.

**6. JSON Schema can give different verdicts.** With a **closed** content model (`"additionalProperties": false`), unknown fields are rejected instead of ignored. Re-derive using that validator's rules, and do not assume Avro's aliases or promotions exist there.

**7. Reprocessing reads old data.** A **backfill** is a deliberate rerun of processing over previously stored records to fill in or rebuild output. A backfill from the raw change table, or a restart from an earlier position, hands old records to new code. That is Pass 1.

An idempotent upsert stops replayed records from creating duplicates. It does **not** stop a bad decode: a backfill using a rename without an alias can reliably overwrite good amounts with `null`, the same way every time.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: classify and repair  
> Old schema:

```json
{"name": "payment_id", "type": "long"}
{"name": "fee_rate",   "type": "float"}
{"name": "method",     "type": "string", "default": "unknown"}
{"name": "region",     "type": "string"}
```

> New schema:

```json
{"name": "payment_id", "type": "long"}
{"name": "fee_rate",   "type": "double"}
{"name": "market",     "type": "string", "aliases": ["region"], "default": "unknown"}
{"name": "risk_flag",  "type": "boolean"}
```

> 1. Give both verdicts and name every failing field.
> 2. Which passing behavior loses information?
> 3. Change the *new* schema so that both directions decode.

> [!check]- Answer & Why  
> **Backward (new reads old): fails**, only because of `risk_flag`. The old data lacks it and there is no default. `fee_rate` is promoted, `market` finds `region` through its alias, and `method` is ignored.
>
> **Forward (old reads new): fails** on two fields.
>
> - `fee_rate`: `double` cannot be read as `float`.
> - `region`: the new data calls it `market`, the old schema has no alias for that, and there is no default.
>
> **Information loss:** in the forward direction, `method` decodes as `"unknown"` for every new record. It does not raise an error, but the real method is gone.
>
> **Repair:**
>
> - Give `risk_flag` the type `["null", "boolean"]` with default `null`. A default of `false` would claim that old payments were assessed and found not risky.
> - Keep `fee_rate` as `float`, postponing the retype.
> - Keep the name `region`, postponing the rename.
>
> Both directions now decode. `method` still reads as `"unknown"` for old readers, so someone must decide whether that loss is acceptable before removing it.

> [!question] Problem 2: transfer to a new case  
> An ML feature job validates incoming JSON events with a JSON Schema that sets `"additionalProperties": false`. A producer wants to add an optional `device_type`. The new schema declares it as optional and stays closed.
>
> Derive both directions. Would the verdict be the same for an Avro field added with a default?

> [!check]- Answer & Why  
> **Backward passes.** The new schema can validate old events without `device_type`, because the field is optional.
>
> **Forward fails** for any event that includes `device_type`. The old closed schema rejects unknown properties.
>
> **Avro differs:** an old Avro reader ignores the extra field, so adding a field with a default passes both directions. The method is the same (two passes), but the matching rules are not. Events that happen to omit `device_type` would pass the old schema, so a sample made only of those would hide the failure.

---

### Retention Anchors

**Decision triggers**

- "We're just renaming it." → Treat it as remove plus add, then check for an alias.
- "We're only widening it." → Run Pass 2.
- "We're removing an unused field." → Check the **old** schema for a default.
- "We're adding a field." → Check the **new** schema for a default, then ask whether that default is true.

**Invariants**

- Every verdict belongs to a specific pair: one reader schema and one writer schema.
- Backward means new reads old. Forward means old reads new.
- The reader's defaults and aliases do the rescuing.
- A direction passes only if every record the writer's schema permits can be decoded.

**Error traps**

- Unchanged values do not make a rename safe.
- Nullable does not mean defaulted.
- "No error" does not mean "correct data."
- A matching row count does not show that the fields arrived.
