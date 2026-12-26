## Writing the Data Contract

### Advance Organizer

You can already register schemas, write violation queries and reconcile a target against its source. What is still missing is one agreed statement of **what was promised, by whom, and what happens when the promise breaks**.

That statement is a **data contract**: a file describing the promises made about one dataset, written so that a program can read it. Each individual promise is a **clause**. The team that creates the data is the **producer**, and the people and programs that use it are **consumers**.

Three refreshers:

- **Reconciliation and business invariants:** compare source and target at the same source position, and test rules that must hold across tables.
- **Expand, migrate, contract:** make a breaking change by adding the new form, moving consumers, then removing the old form. Here "contract" means *shrink*, not *agreement*.
- **Heartbeats and freshness:** a regularly written test record shows how far behind the pipeline is, even when real business activity is quiet.

#### The incident

A shop's `orders.amount` column holds an integer number of **cents**, so $50.00 is stored as `5000`. A new release of the checkout service starts writing whole **dollars**, so the same order is stored as `50`.

The column is still a required integer. Change data capture (CDC) copies it faithfully. The revenue dashboard divides by 100, and revenue for new orders falls by 99%. A machine-learning feature, "average recent order value", shrinks with it. Nothing crashes.

> [!question] Entry Prediction  
> Which of these checks fails for a new order? Commit to an answer before opening the next block.
>
> - **A.** The schema registry's compatibility check
> - **B.** Row-count and total reconciliation between source and analytical table
> - **C.** Uniqueness of `order_id`
> - **D.** `amount` equals the sum of `qty × unit_price_cents` over the order's lines, where the lines are still written in cents

> [!check]- Answer & Why  
> **Only D fails.**
>
> - **A passes** because no name, type or optionality changed.
> - **B passes** because source and target both contain `50`. Reconciliation shows that the copy matches the source, not that the source means what it used to.
> - **C passes** because no key is repeated.
> - **D fails** because it compares `50` with an independently written `5000`.

### Concrete-to-Abstract Model

#### Concrete: four questions a consumer needs answered

| Part | Consumer's question | Answer for `orders` |
| --- | --- | --- |
| **Shape** | What fields exist, with what types? | `order_id` integer, `status` text, `amount` integer |
| **Meaning** | What does a value stand for? | `amount` is in cents; a deleted source row must disappear downstream |
| **Quality** | What must always be true? | One row per `order_id` |
| **Freshness** | How old may the data be? | At most 15 minutes behind source commits |

The schema you registered earlier answers the first row, plus small parts of the others, such as a list of allowed values. It does not, by itself, show that a number is in cents or that data arrived on time.

#### Who makes the promise

**Producer ownership** means the team whose software creates the data is accountable for the contract. The reason is causal: the checkout team knows what `amount` means, and it can stop a bad release *before* it ships. An analytics team can only notice afterwards.

Consumers may request clauses, but the producer must accept them. A rule that consumers wrote alone is an expectation, not a promise. Another team may still respond to particular failures. In this design, the data platform team answers freshness alerts because it runs the pipeline.

#### What happens on change and on failure

Two policies complete the contract:

- A **change policy** says what counts as breaking and what the producer must do first. A change of *meaning* counts, even when the shape is identical.
- A **violation policy** says who is told when a clause fails, and how urgently. Here `page` means interrupt someone now, and `ticket` means handle it in working hours.

#### Representational: from file to action

```mermaid
flowchart TD
    P["Producer: checkout team"] -->|owns and edits| C["Contract file"]
    U["Consumers: dashboard, ML feature"] -->|request clauses| P
    C -->|before release| G["Change gate and registry gate"]
    C -->|after loads| Q["Violation queries"]
    C -->|on a timer| F["Heartbeat age check"]
    G -->|fail| R["Release refused"]
    Q -->|fail| N["Named team told"]
    F -->|fail| N
```

#### Abstract: the invariant

> **Every clause has a check that runs automatically, at a stated moment, and reports failure to a named team.**

A clause without a check is only documentation. A check without a clause enforces a rule that nobody agreed to.

### Worked → Faded Practice + Misconception Repair

#### Worked step 1: write the contract

This is a small format made for this course, not an industry standard. Save it as `contract.json`.

```json
{
  "dataset": "orders",
  "version": 3,
  "owner": "checkout-team",
  "consumers": ["revenue-dashboard", "order-value-feature"],
  "compatibility": "full_transitive",
  "change_policy": {
    "breaking": ["remove or rename a field", "change a type",
                 "change a meaning", "weaken a promise"],
    "requires": "new version on a new stream",
    "deprecation_days": 30
  },
  "clauses": [
    {"id": "shape.columns",
     "statement": "These columns exist with these types",
     "rule": {"type": "columns", "columns":
       {"order_id": "INTEGER", "status": "TEXT", "amount": "INTEGER"}},
     "severity": "page", "notify": "checkout-team"},
    {"id": "quality.unique_key",
     "statement": "One row per order",
     "rule": {"type": "unique"},
     "severity": "page", "notify": "data-platform-team"},
    {"id": "meaning.status",
     "statement": "status is one of the four order states",
     "rule": {"type": "allowed_values",
              "values": ["pending", "paid", "shipped", "cancelled"]},
     "severity": "ticket", "notify": "checkout-team"},
    {"id": "meaning.amount_cents",
     "statement": "amount is in cents and equals the order's line total",
     "rule": {"type": "equals_line_total"},
     "severity": "page", "notify": "checkout-team"},
    {"id": "meaning.deletes",
     "statement": "An order deleted at the source is absent here",
     "rule": {"type": "no_ghost_rows"},
     "severity": "ticket", "notify": "data-platform-team"},
    {"id": "freshness.heartbeat",
     "statement": "At most 15 minutes behind source commits",
     "rule": {"type": "max_heartbeat_age", "seconds": 900},
     "severity": "page", "notify": "data-platform-team"}
  ]
}
```

#### Worked step 2: derive one check per clause

Ask of each clause: **what observation would prove this promise broken?**

| Clause | Observation that breaks it | What this check cannot see |
| --- | --- | --- |
| `shape.columns` | A column is missing or has another type | A changed meaning |
| `quality.unique_key` | One key appears twice | Missing rows, wrong values |
| `meaning.status` | A value outside the list | A valid but incorrect status |
| `meaning.amount_cents` | Amount differs from line total | Both sides changing units together |
| `meaning.deletes` | Target key absent from source | Wrong values in surviving rows |
| `freshness.heartbeat` | Newest heartbeat is too old | Whether the data is correct |

The last column matters. Passing means "no violation of *this* kind was found".

#### Worked step 3: make the file executable

Save this as `check_contract.py` beside the contract. One new piece of SQL: `HAVING` filters groups, as `WHERE` filters rows.

```python
import json
import sqlite3

def violations(db, rule, now):
    kind = rule["type"]
    if kind == "columns":
        actual = {}
        sql = "SELECT name, type FROM pragma_table_info('orders')"
        for name, column_type in db.execute(sql):
            actual[name] = column_type
        bad = []
        for name, wanted in rule["columns"].items():
            if actual.get(name) != wanted:
                bad.append(name)
        return bad
    if kind == "unique":
        sql = """SELECT order_id FROM orders
                 GROUP BY order_id HAVING COUNT(*) > 1"""
        return db.execute(sql).fetchall()
    if kind == "allowed_values":
        marks = ",".join(["?"] * len(rule["values"]))
        sql = f"""SELECT order_id, status FROM orders
                  WHERE status IS NULL OR status NOT IN ({marks})"""
        return db.execute(sql, rule["values"]).fetchall()
    if kind == "equals_line_total":
        sql = """SELECT o.order_id, o.amount,
                        SUM(l.qty * l.unit_price_cents)
                 FROM orders AS o
                 LEFT JOIN order_lines AS l ON l.order_id = o.order_id
                 GROUP BY o.order_id, o.amount
                 HAVING o.amount IS NULL
                     OR SUM(l.qty * l.unit_price_cents) IS NULL
                     OR o.amount <> SUM(l.qty * l.unit_price_cents)"""
        return db.execute(sql).fetchall()
    if kind == "no_ghost_rows":
        sql = """SELECT o.order_id FROM orders AS o
                 LEFT JOIN source_keys AS s ON s.order_id = o.order_id
                 WHERE s.order_id IS NULL"""
        return db.execute(sql).fetchall()
    if kind == "max_heartbeat_age":
        sql = "SELECT MAX(committed_at) FROM heartbeat"
        newest = db.execute(sql).fetchone()[0]
        if newest is None or now - newest > rule["seconds"]:
            return [("stale", newest)]
        return []
    raise ValueError(f"no check for rule type {kind}")

def run(db, contract, now):
    failed = []
    for clause in contract["clauses"]:
        try:
            rows = violations(db, clause["rule"], now)
        except Exception as error:
            rows = [("check could not run", str(error))]
        if rows:
            failed.append((clause["id"], clause["severity"],
                           clause["notify"], rows[:3]))
    return failed

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders (order_id INTEGER, status TEXT, amount INTEGER);
CREATE TABLE order_lines (order_id INTEGER, qty INTEGER,
                          unit_price_cents INTEGER);
CREATE TABLE source_keys (order_id INTEGER);
CREATE TABLE heartbeat (committed_at INTEGER);
INSERT INTO orders VALUES (1, 'paid', 5000), (2, 'paid', 50);
INSERT INTO order_lines VALUES (1, 1, 5000), (2, 1, 5000);
INSERT INTO source_keys VALUES (1), (2);
INSERT INTO heartbeat VALUES (1000);
""")

with open("contract.json") as file:
    contract = json.load(file)

for failure in run(db, contract, now=1300):
    print(failure)
```

Expected output:

```plaintext
('meaning.amount_cents', 'page', 'checkout-team', [(2, 50, 5000)])
```

Why it is built this way:

1. **An unknown rule type raises an error**, so a new clause cannot be silently skipped.
2. **A check that cannot run counts as a failure**, because "we could not look" is not "it is fine".
3. **Each failure carries its severity and recipient**, so the violation policy travels with the clause. The script only prints them. In production, a scheduled job must send the alert.

#### Worked step 4: check the contract itself

Ownership and policy also need checks. This function refuses an incomplete contract, or a changed or removed clause that keeps the old version number.

```python
def change_gate(old, new):
    problems = []
    if not new.get("owner"):
        problems.append("no owner")
    promises = {}
    for clause in new["clauses"]:
        for key in ["statement", "rule", "severity", "notify"]:
            if not clause.get(key):
                problems.append(f"{clause['id']} lacks {key}")
        promises[clause["id"]] = (clause.get("statement"), clause.get("rule"))
    for clause in old["clauses"]:
        before = (clause["statement"], clause["rule"])
        if (promises.get(clause["id"]) != before
                and new["version"] <= old["version"]):
            problems.append(f"{clause['id']} changed without a new version")
    return problems
```

Run it in the producer's release process, beside the registry's compatibility check. A version bump alone does not move consumers. A breaking change still needs the new stream and the deprecation window, and this small function does not verify those.

#### Where the checks meet recovery

After a crash, CDC restarts from its recovery watermark and may deliver some changes again. Position-guarded apply makes that replay harmless.

The delete check needs care: read `source_keys` at a known source position and compare when the target reflects that same position. Otherwise ordinary lag looks like corruption. If the log needed for recovery is gone, re-snapshot, remove rows deleted during the gap, and then run the contract checks.

#### Faded step

> [!question] Complete the clause and its check  
> Assume `orders` gains a `customer_id`, and the target has a `customers` table. The promise is: "every order belongs to a known customer".
>
> Fill the blanks:
>
> 
>
```plaintext
"rule": {"type": "__________"}

if kind == "__________":
    sql = """SELECT o.order_id FROM orders AS o
             ______ JOIN customers AS c ON ______________
             WHERE ______________"""
    return db.execute(sql).fetchall()
```
>
> Also choose who is notified, and say what happens if you add the clause before adding the branch.

> [!check]- Answer & Why
>
> 
>
```plaintext
"rule": {"type": "known_customer"}

if kind == "known_customer":
    sql = """SELECT o.order_id FROM orders AS o
             LEFT JOIN customers AS c ON c.customer_id = o.customer_id
             WHERE c.customer_id IS NULL"""
    return db.execute(sql).fetchall()
```
>
> - **Left join** keeps orders that have no matching customer. An inner join would remove exactly the rows you are looking for.
> - **Notify** `checkout-team`, the owner. If investigation shows the pipeline lost customer rows, the data platform team repairs it.
> - **Without the branch**, the runner reports that the check could not run. The clause cannot appear enforced by accident.
> - The new column also belongs in `shape.columns`, so this contract change needs a new version under the gate above. Adding an optional field with a default can preserve schema compatibility; a required field without a default would break backward compatibility.

#### Misconception repair

**"A data contract is just the schema."** In the incident the registry gave the right answer to its own question: the shapes were compatible. The broken promise was about meaning.

**"Writing the contract down enforces it."** `contract.json` cannot stop anything. Enforcement needs a program that runs, a moment when it runs, and a team that acts on the result. To catch the incident *before* release, the checkout team should also run the line-total check on test orders produced by the new code.

**"Matching row counts prove the data is right."** Source and target can both hold two rows while one amount is wrong by a factor of 100.

**"A uniqueness clause gives exactly-once results."** It only detects duplicate rows. Under at-least-once delivery, the target needs an idempotent operation, such as a keyed, position-guarded upsert. A repeated increment can inflate a total without creating any duplicate key.

**"Polling `updated_at` can satisfy the delete clause."** A hard-deleted row is no longer there to be polled. Use log-based CDC that applies delete events, or have the source use soft deletes that the pipeline honors.

#### The same method on earlier incidents

| Incident | Clause that states the broken promise | Repair lives in |
| --- | --- | --- |
| Silent schema drift | Shape and compatibility | Registry gate, strict decoding |
| Retries inflate revenue | One effect per order | Idempotent target |
| Late events change daily totals | When a total is provisional, and when it may be restated | Watermarks and window recomputation |
| Polling blocks OLTP writes | Not a promise about the dataset | Extraction design |

The last row marks a boundary: a data contract does not replace engineering limits on the load placed on the source database.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A later release writes **both** `amount` and `unit_price_cents` in dollars. Which checks in `contract.json` catch it? What else could protect consumers?

> [!check]- Answer & Why  
> **None of the six clauses necessarily catches it.** The types still match, and the two sides of the line-total check agree with each other.
>
> A trailing-baseline comparison could flag a sudden drop in typical order value. To enforce it, add it as a clause with a threshold, severity and recipient. It can raise false alarms during a large sale and miss small changes.
>
> A release test with a known price is stronger here: ordering a $50.00 item must store `5000`. An expected value fixed independently of the new code exposes a change that two internally consistent columns hide. An intentional unit change must follow the change policy, preferably with a new field name such as `amount_dollars`.

> [!question] 2. Apply it to a new dataset  
> A library's circulation service publishes `loans(loan_id, book_id, borrowed_at, returned_at)`. `returned_at` is null while a book is out. It is promised to be in UTC and is normally recorded the moment a book is scanned in.
>
> A release starts writing local time, five hours behind UTC, with the same data type.
>
> Name the owner. Write one meaning clause, one quality clause and one freshness clause, each with its check. State what an intentional change would require.

> [!check]- Answer & Why  
> **Owner:** the circulation service team, because its release controls what gets written.
>
| Clause | Check | Policy |
| --- | --- | --- |
| **Meaning:** `returned_at` is the return instant in UTC | For each change that first fills `returned_at`, flag a gap of over 5 minutes from source commit time | Page circulation team |
| **Quality:** a return cannot precede its loan | Find rows with `returned_at < borrowed_at` | Ticket circulation team |
| **Freshness:** at most 15 minutes behind source commits | Test the age of the newest applied heartbeat | Page data platform team |
>
> - The **meaning check** catches the five-hour offset because it compares the written value with transaction metadata from the database. Its 5-minute threshold is a chosen tolerance. Legitimate offline entry would cause false alarms, so it would need to be marked separately.
> - The **quality check alone is too weak**: a book borrowed for three days still appears to be returned after it was borrowed.
> - An **intentional change** to local time changes meaning. It needs a new version and stream, a clearly named new field with its time zone, and a deprecation window for consumers.

### Retention Anchors

**Core primitives**

- **Data contract:** shape, meaning, quality and freshness, stated as clauses.
- **Producer ownership:** the team that can prevent the change is accountable for the promise.
- **Change policy:** how a promise may change.
- **Violation policy:** who acts, and how urgently, when it fails.

**Causal edges**

- Same type + new unit → compatibility check passes → consumers compute wrong results.
- Faithful copy of a wrong value → reconciliation passes.
- Clause → observation that would break it → automated check → named recipient.
- Producer release gate → some violations stopped before they reach data.

**Boundary conditions**

- A check covers only the failures it can observe.
- Detection does not repair data or make delivery idempotent.
- A change gate sees edits to the contract, not undeclared changes in application code.
- Source-to-target checks must compare the same source position.

**One-line recall:** *For each promise, ask what would prove it broken, when that will be looked for, and who will be told.*
