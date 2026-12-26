## Worked Cases: Expand/Contract Schema Migrations

### Advance Organizer

**Goal.** Rename a database column while the program that uses it keeps serving requests, and say at every step whether you can still roll back.

**Refresher (ch00.it04).** A failed readiness check means "stop sending this instance traffic", while a failed liveness check means "restart it".

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Database | A program that stores data for other programs |
| Table | A grid of stored data, such as `orders` |
| Row / column | One record (one order) / one named field (`email`) |
| SQL | The language used to ask a database to read or change things |
| Instance | One running copy of your program |
| Deploy | Replacing the running code with a new version |
| Rollback | Deploying an earlier version of the code again |
| Migration | A statement that changes a live database's structure or bulk-edits its data |

The examples use PostgreSQL, a widely used database.

**When this applies.** Use this procedure when you must change something that running code reads or writes, and you cannot stop all of that code first.

### A table's structure is a promise to the code

A table's **schema** is its list of column names, the kind of value each holds, and the rules on those values.

```sql
CREATE TABLE orders (
  id    BIGINT PRIMARY KEY,  -- whole number, unique for each row
  email TEXT NOT NULL        -- text, and every row must have a value
);
```

Code depends on this schema by name. `SELECT email FROM orders` (read the `email` column) works only while a column called `email` exists. An empty value is written `NULL`, and `NOT NULL` forbids it.

> [!question] Entry Prediction  
> Four instances serve requests that read `email`. A teammate renames the column to `contact_email`, then deploys matching new code **one instance at a time**.
>
> 1. What happens to requests during the deploy?
> 2. Partway through, someone rolls the code back. Does that fix it?
> 3. Would deploying first and renaming afterwards be safe?

> [!check]- Answer & Why
>
> 1. Every request handled by an old instance fails, because old code asks for a column that no longer exists.
> 2. No. It makes things worse. Rollback changes the code, but the column is still called `contact_email`.
> 3. No. Then each new instance fails until the rename runs. With one rename and one gradual deploy, neither order works.

### Failure trace: the one-step rename

A deploy usually does **not** replace every instance at the same instant. In a **rolling deploy**, instances are replaced a few at a time, so **old and new code versions run together**.

Readiness checks are part of this. A new instance gets traffic only after it reports ready, and the old instances keep serving meanwhile.

```mermaid
flowchart LR
  R["Incoming requests"] --> O["Old instances: ask for email"]
  R --> N["New instances: ask for contact_email"]
  O -->|fails after rename| T[("orders table: column is now contact_email")]
  N -->|works| T
```

Suppose 100 requests per second are spread evenly, and one instance is replaced every 30 seconds. Each new instance is ready before an old one is removed, so four are always serving.

| Time after rename | Old / new | Requests failing | Failures in the interval |
| --- | --- | --- | --- |
| 0–30 s | 4 / 0 | 100% | 3,000 |
| 30–60 s | 3 / 1 | 75% | 2,250 |
| 60–90 s | 2 / 2 | 50% | 1,500 |
| 90–120 s | 1 / 3 | 25% | 750 |

That is 7,500 failed requests. With a 99.9% success target over 30 days, there are $100 \times 2{,}592{,}000 = 259{,}200{,}000$ requests and an error budget of $259{,}200$. This one deploy spends about 2.9% of it.

Now suppose someone rolls back at 60 seconds. Working new instances are replaced by broken old ones until **100%** of requests fail. The burn rate is $100\% / 0.1\% = 1000$, so a full month's budget would last about 43 minutes.

Restarting instances does not help either: a restart runs the same code against the same table. And if the readiness check itself read `email`, all four old instances would be marked not ready right after the rename.

### Conceptual Why: expand, backfill, contract

The safe method never makes one instant where code and table must change together.

1. **Expand:** add the new structure beside the old. Old code ignores it.
2. **Backfill:** copy existing data from the old column into the new one.
3. **Contract:** remove the old structure, only after nothing uses it.

Code changes are deployed between these steps. The invariant (a rule that must always hold) is:

> The current table and data must work for every code version that is running, including one you may roll back to.

"Rollback is safe to version X" means X can read and write correctly against the table **as it is now**.

### Worked Example: `email` → `contact_email`

We use four code versions. The `?` marks are slots filled by the values listed after the statement. Assume each `db.run` is saved permanently as soon as it finishes.

| Version | Writes | Reads |
| --- | --- | --- |
| V1 (today) | old | old |
| V2 | both | old |
| V3 | both | new |
| V4 | new | new |

#### Step 1: Expand

```sql
ALTER TABLE orders ADD COLUMN contact_email TEXT;
```

`ALTER TABLE` changes a table's structure. The new column **allows NULL** because V1 does not know it exists. If it were `NOT NULL` with no automatic value, V1's new rows would be rejected.

**Rollback:** V1 is still running and unaffected.

#### Step 2: Deploy V2 (write both, read old)

```python
def create_order(id, addr):
    db.run("INSERT INTO orders (id, email, contact_email) VALUES (?, ?, ?)",
           id, addr, addr)          # INSERT adds a row

def change_email(id, addr):
    db.run("UPDATE orders SET email = ?, contact_email = ? WHERE id = ?",
           addr, addr, id)          # UPDATE edits a row

def read_email(id):
    return db.get("SELECT email FROM orders WHERE id = ?", id)
```

V2 still reads `email`, because V1 instances are writing only that column.

**Rollback to V1:** safe. `email` is still complete. However, later V1 edits make `contact_email` out of date, so you must backfill after returning to V2.

#### Step 3: Backfill

Start only when **no V1 instance is running**. Otherwise V1 can keep creating gaps behind you.

```python
last = 0                                    # ids are positive whole numbers
top = db.get("SELECT MAX(id) FROM orders") or 0
while last < top:
    db.run("UPDATE orders SET contact_email = email "
           "WHERE id > ? AND id <= ? "
           "AND contact_email IS DISTINCT FROM email",
           last, last + 1000)
    last = last + 1000
```

**Why batches?** A row being updated makes other writes to it wait. Small batches keep each wait short.

**Why `IS DISTINCT FROM`?** It means "these differ, treating NULL as a value". Checking only for NULL misses this case:

| Event during the V1/V2 mix | `email` | `contact_email` |
| --- | --- | --- |
| V2 creates the order | `a@x.com` | `a@x.com` |
| V1 changes the address | `b@x.com` | `a@x.com` (stale, not NULL) |

Verify before continuing. The result must be `0`:

```sql
SELECT COUNT(*) FROM orders WHERE contact_email IS DISTINCT FROM email;
```

**Rollback to V1:** safe, with the same need to backfill again afterwards.

#### Step 4: Deploy V3 (write both, read new)

```python
def read_email(id):
    return db.get("SELECT contact_email FROM orders WHERE id = ?", id)
# create_order and change_email are the same as in V2
```

**Rollback to V2:** safe, because V3 keeps `email` current.

#### Step 5: Move the "required" rule

After every instance is V3:

```sql
ALTER TABLE orders ALTER COLUMN contact_email SET NOT NULL;
ALTER TABLE orders ALTER COLUMN email DROP NOT NULL;
```

The second statement matters: V4 will not supply `email`, so its new rows would otherwise be rejected.

**Rollback to V2:** safe. **V1 is no longer safe**, because it does not supply `contact_email`. A migration can remove a rollback choice without any code being deployed.

#### Step 6: Deploy V4 (new column only)

```python
def create_order(id, addr):
    db.run("INSERT INTO orders (id, contact_email) VALUES (?, ?)", id, addr)

def change_email(id, addr):
    db.run("UPDATE orders SET contact_email = ? WHERE id = ?", addr, id)
# read_email is the same as in V3
```

**Rollback to V3:** safe. **V2 is unsafe:** it reads `email`, which is empty or out of date for rows V4 has written.

#### Step 7: Contract

After no V3 instance remains, and nothing else reads or writes `email`:

```sql
ALTER TABLE orders DROP COLUMN email;
```

**Rollback to V4:** safe. **V3 is unsafe**, because it writes a column that is gone. Rolling back code does **not** bring back a dropped column or its data.

#### Rollback ledger

| After step | Code now | Nearest earlier version | Safe to return to it? | Further back |
| --- | --- | --- | --- | --- |
| 1 Expand | V1 | (none) | Not needed | (none) |
| 2 Deploy | V2 | V1 | Yes, then backfill later | (none) |
| 3 Backfill | V2 | V1 | Yes, then backfill again | (none) |
| 4 Deploy | V3 | V2 | Yes | V1: yes, then backfill again |
| 5 Rules | V3 | V2 | Yes | V1: **no** |
| 6 Deploy | V4 | V3 | Yes | V2 and V1: **no** |
| 7 Contract | V4 | V3 | **No** | All earlier: **no** |

### Faded Example

Rename `users.nickname` to `display_name`. A nickname is **optional**: users may clear it, which stores `NULL`.

> [!question] Fill blanks A–G
>
> 1. Expand: **A** = the migration statement.
> 2. V2 edit: `UPDATE users SET nickname = ?, ____ WHERE id = ?` (**B**)
> 3. Backfill may start only when **C**. Condition: `AND display_name ______ nickname` (**D**)
> 4. V3 reads **E** and writes both.
> 5. Do we need `SET NOT NULL` or `DROP NOT NULL`? (**F**)
> 6. Deploy V4, which uses only `display_name`.
> 7. Contract: `ALTER TABLE users DROP COLUMN nickname;` (**G**: which earlier version is now safe to run?)

> [!check]- Answer & Why
>
> - **A:** `ALTER TABLE users ADD COLUMN display_name TEXT;` Old code can ignore an added column that allows NULL.
> - **B:** `display_name = ?` Both values change in one statement, so they stay matched.
> - **C:** no V1 instance is running. V1 writes would leave the new column behind.
> - **D:** `IS DISTINCT FROM`. It catches stale values, including a nickname that was cleared to NULL. The ordinary "not equal" sign `<>` does not select a row when either side is NULL.
> - **E:** `display_name`.
> - **F:** No. The column was optional, and stays optional.
> - **G:** Only V4. V3 and V2 still write `nickname`, and V1 reads and writes it.

### Boundary Conditions & Failure Modes

- **A migration can block live requests.** Changing structure needs a **lock**, which makes other statements wait. In PostgreSQL, `SET NOT NULL` may hold one while checking every row. On a large table (PostgreSQL 12 or later), first add and validate a check rule:

```sql
ALTER TABLE orders ADD CONSTRAINT email_present
  CHECK (contact_email IS NOT NULL) NOT VALID;           -- checks new writes only
ALTER TABLE orders VALIDATE CONSTRAINT email_present;    -- checks old rows
ALTER TABLE orders ALTER COLUMN contact_email SET NOT NULL;
ALTER TABLE orders DROP CONSTRAINT email_present;
```

The first statement already makes V1 unsafe, so run it no earlier than step 5.

- **Hidden users of the column.** Reports, scheduled scripts, and other programs that use the table count as code versions too.
- **Long-running old code.** A job started before the deploy is still an old instance until it finishes.
- **Code that relies on column position.** `SELECT *` followed by "take the second value", or an `INSERT` that names no columns, can break even at expand.
- **Changed meaning.** Splitting a full name into two columns is more than a rename. Converting back may lose information, so plan both directions.
- **After contract.** Restoring a backup is data recovery, not code rollback, and it can lose writes made since the backup.
- **When you may not need this.** If planned downtime is acceptable and you can stop every user of the table, a direct rename is simpler.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: plan the whole rename  
> `accounts(id, phone TEXT NOT NULL)` must become `mobile`. Several instances use rolling deploys, and a nightly report script also reads `phone`.
>
> Write every migration statement and code change in order. Say when the report changes, and state at each step whether you can roll the service back.

> [!check]- Answer & Why
>
| Step | Action | Rollback of the service |
| --- | --- | --- |
| 1 | `ALTER TABLE accounts ADD COLUMN mobile TEXT;` | V1 unaffected |
| 2 | V2: inserts and updates set `phone` and `mobile`; reads `phone` | V1 safe; backfill afterwards |
| 3 | With no V1 left, run in batches: `UPDATE accounts SET mobile = phone WHERE mobile IS DISTINCT FROM phone` plus an id range; verify count is 0 | V1 safe; backfill again |
| 4 | V3: writes both; reads `mobile` | V2 safe; V1 safe with another backfill |
| 4b | Change the report to read `mobile` | Service choices unchanged |
| 5 | `ALTER TABLE accounts ALTER COLUMN mobile SET NOT NULL;` then `ALTER TABLE accounts ALTER COLUMN phone DROP NOT NULL;` | V2 safe; V1 unsafe |
| 6 | V4: writes and reads only `mobile` | V3 safe; V2 and V1 unsafe |
| 7 | `ALTER TABLE accounts DROP COLUMN phone;` | Only V4 safe |
>
> **Why the report moves before step 6:** V4 stops updating `phone`. The report would then read missing or old numbers, well before the column is dropped. It can move any time after the backfill is verified and before V4.

> [!question] Transfer: messages in a queue  
> A producer puts messages like `{"user": 42}` into a queue, and a consumer reads `message["user"]`. The field must become `user_id`. Messages may wait for hours.
>
> What is the safe order? Why is replacing all instances not enough to remove the old format?

> [!check]- Answer & Why
>
> 1. **Expand the reader:** deploy consumers that use `user_id` if present, otherwise `user`. Old consumers are still a safe rollback.
> 2. **Write both:** once all consumers are updated, deploy producers that send both fields. Old consumers still work.
> 3. **Drain:** wait until every message lacking `user_id` has been processed, including any saved to be processed again. This replaces the backfill.
> 4. **Stop writing the old field:** producers send only `user_id`. Rolling consumers back to the original version is now unsafe.
> 5. **Contract:** after confirming step 3, deploy consumers that read only `user_id`.
>
> **Why:** queued messages are stored data. Replacing or rolling back code does not rewrite them. Changing the reader first ensures that something can understand each format before it arrives.

### Retention Anchors

**Decision cues**

- "Rename, remove, or tighten a rule on something running code uses" → expand, backfill, contract.
- "Rolling deploy" → assume old and new run together.

**Invariants**

- Add before you use; stop using before you remove.
- Write both before reading new.
- Finish removing old writers before the backfill.
- Ask of every step: "Which earlier version works with the data **now**?"

**Error traps**

| Trap | Correction |
| --- | --- |
| "The deploy switches everything at once." | A rolling deploy creates a mixed-version period. |
| "Rollback undoes it." | Code rollback leaves the table and data as they are. |
| "The new column is non-NULL, so it is correct." | It may hold an old value; compare the columns. |
| "Contract is routine cleanup." | It is the point where earlier code stops being usable. |

**Next Steps:** ch01.it01, *One Checkout Request, Many Places to Fail*, follows a single checkout through several places where it can break.
