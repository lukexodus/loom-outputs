## Breaking Changes: Expand, Migrate, Contract

### Advance Organizer

**Goal.** Plan a column rename as a series of releases. Each release must work beside the one before it, and you must know how to undo it.

A **release** here means one change put into production: a table change, a new version of an application, or a new version of a consumer.

**Prerequisite refreshers**

- **ch06.it07:** Table-structure changes (DDL) do not arrive as row events, so the change data capture (CDC) connector detects them from table metadata, and a pre-deploy migration gate checks them before they run.
- **ch06.it04:** Upgrade order decides whether readers or writers change first, and *transitive* compatibility checks a new schema against all earlier versions, not only the latest.

**Link back to ch06.it03.** A decoder that matches fields by name sees a rename as *removing* one field and *adding* another.

**When this procedure applies.** Use it when a change would break a writer or reader that cannot switch at the same instant. The running example renames `orders.amt` to `orders.total_cents`. The unit stays the same (integer cents). Assume `amt` allows NULL and is optional with default null in the stream schema.

> [!question] Entry Prediction  
> At 14:00 a team changes everything "at once": they run `ALTER TABLE orders RENAME COLUMN amt TO total_cents`, deploy the new application, and deploy the new dashboard consumer.
>
> - The topic holds three messages that no consumer has read yet: 500, 300 and 900 cents.
> - One order of 400 cents is placed after 14:00.
> - The new dashboard adds `msg["total_cents"] or 0`.
> - Another team's ML feature job still runs old code that adds `msg["amt"] or 0`.
>
> Both fields are optional with default null, so the registry's full-compatibility check passes. What total does each consumer report? What would a row-count check say?

> [!check]- Answer & Why  
> The correct total is $500+300+900+400 = 2100$ cents.
>
| Message | Carries | New dashboard adds | Old ML job adds |
| --- | --- | --- | --- |
| before 14:00 | `amt=500` | 0 | 500 |
| before 14:00 | `amt=300` | 0 | 300 |
| before 14:00 | `amt=900` | 0 | 900 |
| after 14:00 | `total_cents=400` | 400 | 0 |
| **Total** |  | **400** | **1700** |
>
> Both consumers process four rows, so a row count looks perfect.
>
> - **Old messages keep their old shape.** Deploying code does not rewrite what is already in the topic.
> - **A missing field takes its default.** This is silent null substitution, and `or 0` hides it further.
> - **The registry checked that decoding succeeds.** It did not check that the amount arrives under the name your code reads.

**Misconception: "One coordinated deploy is the simplest safe route."** There is no single instant at which everything changes:

- Application servers are often replaced one at a time, and an old server that inserts into `amt` after the rename gets an error.
- Messages written earlier are still waiting to be read.
- Undoing the deploy does not unwrite the messages that carry only `total_cents`.

### Conceptual Why + Worked Example

#### The idea

An **expand-contract migration** replaces one breaking change with several compatible ones:

1. **Expand:** add the new name beside the old one.
2. **Migrate:** move the data and the readers to the new name.
3. **Contract** (here the verb meaning *shrink*): remove the old name.

It works because old and new code can both find what they need during the transition. Undoing one step then means returning to a state that already worked.

```mermaid
flowchart TD
    S0["Start: only amt"]
    S1["1. Expand: both columns exist"]
    S2["2. Writers fill both"]
    S3["3. Old rows copied, zero disagreements"]
    S4["4. Consumers read total_cents"]
    S5["5. Writers stop filling amt"]
    S6["6. Contract: amt removed"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
    S5 -->|"deprecation window closed"| S6
    S1 -.->|"leave new column unused"| S0
    S2 -.->|"redeploy old writer"| S1
    S3 -.->|"stop the copy job"| S2
    S4 -.->|"redeploy old consumer"| S3
    S5 -.->|"write both, then refill amt"| S4
```

Solid arrows move forward. Dotted arrows are the way back. **Undo steps in reverse order, one at a time.**

| Step | Start only when | Way back |
| --- | --- | --- |
| 1. Add column | Gate passes the new schema | Leave the column unused |
| 2. Write both | Step 1 is live | Redeploy the old writer |
| 3. Copy old rows | No old writer is still running | Stop the job |
| 4. Switch consumers | Columns agree on every row | Redeploy the old consumer |
| 5. Stop writing `amt` | Every consumer has switched | Write both again, then refill `amt` |
| 6. Remove `amt` | Deprecation window has closed | Costly: re-add the column and refill it |

#### Worked example, step 1: expand

```sql
ALTER TABLE orders ADD COLUMN total_cents BIGINT NULL;
```

The stream schema moves from version 1 to version 2:

```json
{"type": "record", "name": "Order", "fields": [
  {"name": "order_id",    "type": "long"},
  {"name": "amt",         "type": ["null", "long"], "default": null},
  {"name": "total_cents", "type": ["null", "long"], "default": null}
]}
```

**Why this is safe:** old readers ignore the extra field, and new readers get null when reading old messages. Run the pre-deploy gate before the `ALTER TABLE`.

#### Step 2: write both

```sql
INSERT INTO orders (order_id, amt, total_cents) VALUES (%s, %s, %s);
UPDATE orders SET amt = %s, total_cents = %s WHERE order_id = %s;
```

The application passes the same amount to both columns. **Why one statement:** both columns change atomically, so no committed write from the new application leaves them different.

While servers are still being replaced, an old server may update only `amt`. That leaves `total_cents` stale, which means it holds an outdated value. Step 3 starts only after the last old server is gone.

#### Step 3: copy old values

Rows written before step 2 have no `total_cents`. Filling them in is called a **backfill**.

```python
last_id = 0
while True:
    cur.execute(                                   # next 1,000 keys
        "SELECT order_id FROM orders WHERE order_id > %s "
        "ORDER BY order_id LIMIT 1000", (last_id,))
    ids = [row[0] for row in cur.fetchall()]
    if not ids:
        break
    cur.execute(                                   # copy within that range
        "UPDATE orders SET total_cents = amt "
        "WHERE order_id >= %s AND order_id <= %s "
        "AND total_cents IS DISTINCT FROM amt",
        (ids[0], ids[-1]))
    conn.commit()                                  # releases the row locks
    last_id = ids[-1]
```

| Choice | Reason |
| --- | --- |
| Small batches by primary key | Avoids a long-running transaction that blocks checkout writes |
| Assign `total_cents = amt` | Running it twice gives the same result, so a restart is safe |
| `IS DISTINCT FROM` | Means "differs from, counting NULL as a value"; catches empty *and* stale rows |

Then test that the two columns have converged:

```sql
SELECT COUNT(*) FROM orders WHERE total_cents IS DISTINCT FROM amt;
-- must return 0 before step 4
```

#### Step 4: switch the consumers

Each consumer reads the new name and falls back to the old one for older messages.

```python
def order_cents(image):              # use for before AND after images
    new = image.get("total_cents")
    value = new if new is not None else image.get("amt")
    if value is None:
        raise ValueError(f"order {image['order_id']}: no amount")
    return value
```

- **`is not None`, not `or`:** zero is a real amount.
- **Raise an error:** a loud failure is better than adding a silent zero.
- **Read with schema version 2:** a reader schema that lacks `amt` discards it from old messages before your code sees it.

| Message | `amt` | `total_cents` | Result |
| --- | --- | --- | --- |
| Written before step 1 | 500 | null | 500 |
| Written after step 2 | 400 | 400 | 400 |
| Written after step 5 (new order) | null | 250 | 250 |
| Broken record | null | null | error |

One awkward case remains. An old-server update during step 2 can leave a message with `amt=700, total_cents=500`. The copy job later emits a corrected change for that row. A sink that applies changes per key in position order converges to 700. A sink that adds every message as a new sale does not.

#### Steps 5 and 6: contract

At step 5, deploy an application that writes only `total_cents`. **Disable the copy job first.** After this point, running it would overwrite good values with stale or empty ones.

**Misconception: "The old field can go as soon as the new consumers are live."** Being live is not enough:

- A new consumer may have a bug, and going back to the old one requires `amt`.
- A consumer you forgot, or one that runs monthly, may still read `amt`.
- Replaying older messages still requires reading `amt`.

A **deprecation window** is an announced period in which the old field still works but is marked for removal. It closes only when both a date and the evidence are satisfied.

| Example condition | Why it is needed |
| --- | --- |
| At least 30 days: announced 4 January, earliest close 3 February | Gives owners time to act |
| Every listed consumer has confirmed the switch | The registry does not know which fields your code reads |
| The monthly training job (1 February) ran correctly on new code | Deployed code that has not run is unproven |

After the window closes, run the gate, then `ALTER TABLE orders DROP COLUMN amt`. Version 3 of the schema drops `amt` too.

The gate will pass version 3 because both names have defaults. That pass is **not** evidence that nobody needs `amt`. Also keep the version 2 reader and the fallback for as long as old messages or raw change rows can be replayed.

### Faded Example

> [!question] Fill in the missing steps  
> Rename `products.descr` to `description`. A search indexer turns the text into embeddings (numeric representations used for retrieval), and a catalog dashboard displays it. `descr` allows NULL.
>
> 1. Expand: `ALTER TABLE products ADD COLUMN __(A)__;`
> 2. Deploy an application that writes **(B)**.
> 3. Copy in batches: `UPDATE products SET description = descr WHERE product_id >= %s AND product_id <= %s AND __(C)__`
> 4. Switch consumers only when **(D)**.  
>    `text = __(E)__`
> 5. Stop writing `descr`. To undo this step: **(F)**.
>
> Extra: the copy job emits a change event for each product it updates. What should the indexer do to avoid paying to embed unchanged text again?

> [!check]- Answer & Why
>
> - **A:** `description TEXT NULL`. A nullable addition does not break inserts from old code.
> - **B:** the same text to both columns in one statement, so they cannot disagree after a committed new write.
> - **C:** `description IS DISTINCT FROM descr`. This repairs stale values as well as empty ones.
> - **D:** no old writer is running, the copy has finished, and the count of disagreeing rows is 0.
> - **E:** `new if new is not None else image.get("descr")`, where `new = image.get("description")`. An empty string is a deliberate value, and `or` would wrongly replace it with the old text.
> - **F:** redeploy the write-both application, then copy `description` into `descr` for rows that differ. Do this *before* any consumer goes back to reading `descr`.
> - **Extra:** store a hash of the text last embedded for each product, and skip the embedding call when the hash is unchanged.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| `amt` is required with no default | Old readers cannot decode once it is removed, so a full-compatibility gate rejects step 6 | Use a versioned stream |
| `amt` is `NOT NULL` in the table | Inserts that omit it fail at step 5 | Remove the constraint before step 5 |
| You rely on a field alias instead | An alias helps a new reader read old data, not an old reader read new data; Avro support for aliases is optional | Keep both fields through the transition |
| The backfill updates millions of rows | Change events flood the stream and lag grows | Slow the batches and watch the freshness objective |
| A report groups revenue by commit time | Copied old orders look like today's activity | Group by business time and apply by key |

#### When one stream cannot hold both shapes

A **versioned stream** is a second topic, such as `orders.v2`, that carries the new shape while `orders.v1` continues. Use it when one record cannot serve both old and new readers, for example when a field must keep its name but change type.

```mermaid
flowchart LR
    DB["orders table"] --> CDC["CDC connector"]
    CDC --> V1["orders.v1: old shape"]
    V1 --> T["translator"]
    T --> V2["orders.v2: new shape"]
    V1 --> OLD["consumers not yet moved"]
    V2 --> NEW["moved consumers"]
```

The **translator** is a small program that reads each old-shape message and writes it in the new shape. It must:

- use the same partition key, to preserve per-key order;
- carry over the **source position**, so sinks can recognize a change already applied;
- tolerate its own retries, which can publish duplicates.

Topic offsets in `v1` and `v2` are unrelated numbers, so never copy a committed offset from one to the other. With the usual one-subject-per-topic setup, the registry also does not compare `v2` against `v1`. Testing the translation is your job. `v1` stays for its own deprecation window.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: rollback in the middle  
> You are renaming `shipments.wt` to `weight_grams`. The billing consumer has switched to `weight_grams`, but the weekly report has not. A bug appears in the write-both application, and a colleague proposes redeploying the application that writes only `wt`.
>
> Shipment 7 currently has `wt=1200, weight_grams=1200`. After the rollback, its weight is corrected to 1500.
>
> 1. What does billing read if you follow your colleague's proposal?
> 2. Give a safe order for going back, then going forward again.
> 3. The copy job uses `WHERE weight_grams IS NULL`. Is that enough?
> 4. The announced removal date has passed, but the weekly report has not switched. Can you drop `wt`?

> [!check]- Answer & Why
>
> 1. **1200, which is stale.** The old application updates only `wt`, while billing prefers the non-null `weight_grams`.
> 2. **Back:** return billing to reading `wt`, then redeploy the old application. **Forward:** fix and deploy write-both, wait until no old server remains, copy, confirm zero disagreements, then switch billing again. Also recompute any bills made from stale values.
> 3. **No.** Shipment 7 has a non-null but wrong `weight_grams`, so it would be skipped. Use `weight_grams IS DISTINCT FROM wt` while `wt` is the column every writer maintains.
> 4. **No.** The window needs both the date *and* the evidence. Extend it and contact the report's owner.

> [!question] Problem 2 (transfer): same name, new type  
> A partner specification requires the field to stay named `amount`, but it must change from integer centavos to a decimal string in pesos (`5000` becomes `"50.00"`).
>
> A wallet sink runs `balance = balance + amount`. It has processed two `v1` payments, 5000 and 2500, and records no event IDs. The team moves it to `payments.v2`, starting from the earliest offset, where both payments appear again.
>
> What goes wrong, and what is a safe migration?

> [!check]- Answer & Why  
> **What goes wrong:** the sink adds both payments again. Even with correct unit conversion, the balance becomes 15000 centavos instead of 7500. Delivery through a new topic does not tell the sink that it has seen these payments before.
>
> **Safe migration:**
>
> 1. Keep `v1` running and create `payments.v2` through a translator, because one `amount` field cannot hold both types.
> 2. Give each payment a deterministic event ID derived from source information that is identical in both topics, such as source position plus payment key.
> 3. While still on `v1`, add a deduplication ledger. Record the ID and change the balance in one transaction.
> 4. Make sure the ledger covers every payment already in the balance. Here, record the two processed IDs without adding their amounts again, or rebuild the balance from complete history.
> 5. Switch to `v2`. Convert pesos to centavos using exact decimal arithmetic, and let the ledger skip repeats.
> 6. Keep `v1` until the deprecation window closes. Before returning to it, confirm that the old code uses the same ledger.
>
> **Why:** the versioned stream solves the *shape* problem. The idempotent sink solves the *repeat* problem. You need both.

### Retention Anchors

**Decision triggers**

| When you see | Think |
| --- | --- |
| Rename of a field that others read | Expand, migrate, contract |
| Same name must carry an incompatible type | Versioned stream |
| "Let's deploy it all at once" | What about old messages and old servers? |
| "The new consumers are live" | Is every one confirmed, and has the window closed? |

**Invariants**

- Every running reader can find the value under a name it understands.
- While consumers may read either column, the two agree on every row.
- Each step has a known way back, taken in reverse order.
- A repeated change does not change a sink's result twice.

**Error traps**

- A registry pass does not prove that values arrive.
- A matching row count does not prove that amounts are present.
- `WHERE new IS NULL` misses stale values.
- Using `or` for fallback mishandles zero and empty strings.
- A copy job left enabled after step 5 can damage good data.
- A new topic does not make duplicate processing safe.
