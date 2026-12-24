## Transactions and Concurrent Writes

### Advance Organizer

**Where you are.** Your data access layer sends parameterized queries to Postgres, and constraints such as `CHECK` stop bad rows from being stored. This unit handles a problem those do not catch: **two requests changing the same data at the same time**.

**What you are building on.**

- Parameterized queries send values such as `$1` separately from the SQL text, so data is never run as code.
- At every `await`, your async function pauses and other tasks may run before it resumes.

**Terms you need first.**

| Term | Plain meaning |
| --- | --- |
| Connection | One open conversation between your program and Postgres |
| Transaction | A group of SQL statements on one connection, treated as a single unit |
| `BEGIN` | Starts a transaction |
| `COMMIT` | Makes all its changes permanent and visible to others |
| `ROLLBACK` | Throws all its changes away |

**The problem solved.** Money, seats and stock must stay correct when a server crashes halfway, or when two users act in the same instant.

> [!question] Entry Prediction  
> An account holds **100**. Request A withdraws 30 and request B withdraws 50. Each runs this inside its own `BEGIN ... COMMIT`:
>
> 1. `SELECT` the balance.
> 2. Subtract in TypeScript.
> 3. `UPDATE` the row with the result.
>
> Both read before either writes, and A writes first. What is the final balance: **20**, **70**, **50**, or does one request fail? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **50**, and neither request fails, using Postgres's default settings. Both computed from 100: A wrote 70, then B wrote 50 over it. A's withdrawal vanished even though A was told it succeeded. If you predicted 20, you probably expected the transaction to make B wait before *reading*. It does not.

### Concrete-to-Abstract Model

#### Case 1: the half-finished transfer

Moving 30 from Ana to Ben takes two writes:

```sql
UPDATE accounts SET balance = balance - 30 WHERE id = 1;  -- Ana
-- the server crashes here
UPDATE accounts SET balance = balance + 30 WHERE id = 2;  -- Ben
```

Run like this, each statement commits by itself (**autocommit**). The crash leaves Ana 30 poorer and Ben unchanged.

**Atomic commit and rollback** fixes this. *Atomic* means all or nothing.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 30 WHERE id = 1;
UPDATE accounts SET balance = balance + 30 WHERE id = 2;
COMMIT;
```

If anything goes wrong before `COMMIT`, including a lost connection, neither change survives.

#### The same idea in TypeScript

A **pool** hands out connections. `pool.query` may use a different connection on each call, so a transaction must borrow **one client** and use it for every statement.

```ts
// tx.ts
import type { Pool, PoolClient } from "pg";

type Begin = "BEGIN" | "BEGIN ISOLATION LEVEL SERIALIZABLE"; // second form: explained later

export async function withTransaction<T>(
  pool: Pool,
  work: (client: PoolClient) => Promise<T>,
  begin: Begin = "BEGIN",
): Promise<T> {
  const client = await pool.connect();          // borrow one connection
  let broken = false;
  try {
    await client.query(begin);
    const result = await work(client);          // all queries must use `client`
    await client.query("COMMIT");
    return result;
  } catch (error) {
    await client.query("ROLLBACK").catch(() => {
      broken = true;                            // do not reuse this connection
    });
    throw error;                                // the caller still sees the failure
  } finally {
    client.release(broken);                     // always give it back (or destroy it)
  }
}
```

After any SQL error, Postgres rejects further statements in that transaction until you roll back. So do not catch a query error inside `work` and carry on: the final `COMMIT` would perform a rollback, and your code could report success.

#### Case 2: the lost update

Atomicity says nothing about what *other* transactions may do in between. That is governed by the **isolation level**: the rule for how much concurrent transactions can see and disturb each other.

Postgres's default is **Read Committed**:

- Each statement sees data that was committed before that statement started, plus its own transaction's changes.
- It never sees another transaction's uncommitted changes.
- A plain `SELECT` takes nothing that would stop others from changing the row.

```mermaid
sequenceDiagram
    participant A as A withdraws 30
    participant R as Account row 1
    participant B as B withdraws 50
    A->>R: SELECT balance
    R-->>A: 100
    B->>R: SELECT balance
    R-->>B: 100
    A->>R: UPDATE balance = 70
    B->>R: UPDATE balance = 50
    Note over R,B: B must wait for A to finish
    A->>R: COMMIT, balance is 70
    R-->>B: B may now write
    B->>R: COMMIT, balance is 50
```

Look at the wait. B *is* paused at its `UPDATE`, but too late: the number 50 was already calculated from an old reading. This is a **lost update**.

#### Run it yourself

Create the table in your local Postgres:

```sql
CREATE TABLE accounts (
  id      integer PRIMARY KEY,
  owner   text    NOT NULL,
  balance integer NOT NULL CHECK (balance >= 0)
);
INSERT INTO accounts (id, owner, balance) VALUES (1, 'Ana', 100), (2, 'Ben', 0);
```

Then run this script with `node lost-update.mts` (Node 22.18 or newer), with `pg` installed and `DATABASE_URL` set:

```ts
// lost-update.mts
import { Pool } from "pg";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
await pool.query("UPDATE accounts SET balance = 100 WHERE id = 1");

const a = await pool.connect();
const b = await pool.connect();
const read = "SELECT balance FROM accounts WHERE id = 1";
const write = "UPDATE accounts SET balance = $1 WHERE id = 1";

await a.query("BEGIN");
await b.query("BEGIN");
const seenByA: number = (await a.query(read)).rows[0]?.balance;
const seenByB: number = (await b.query(read)).rows[0]?.balance;

await a.query(write, [seenByA - 30]);
const pending = b.query(write, [seenByB - 50]); // start it, do NOT await yet
await a.query("COMMIT");                        // lets B's write proceed
await pending;
await b.query("COMMIT");

console.log((await pool.query(read)).rows);     // [ { balance: 50 } ]
a.release();
b.release();
await pool.end();
```

If you had written `await b.query(...)` before committing A, the script would hang: B waits for A, and your script would not reach A's `COMMIT` until B finished.

#### The invariant

$$
\text{final balance} = \text{starting balance} - \sum \text{successful withdrawals}
$$

($\sum$ means "add them all up".) To keep this true, **each write must be based on the value that is current while no one else can change it**. The `CHECK` constraint cannot enforce this: 70 and 50 are both non-negative, so both writes are legal.

### Worked → Faded Practice + Misconception Repair

A **row lock** is a claim on a row. Other transactions that try to change or lock that row must wait until the holder commits or rolls back. Every `UPDATE` takes one automatically.

#### Worked Example 1: fix it with an atomic update

Let Postgres read and calculate *inside the write*:

```ts
export async function withdraw(pool: Pool, accountId: number, amount: number): Promise<number> {
  // `amount` must already be validated as a positive integer at the trust boundary.
  const result = await pool.query<{ balance: number }>(
    `UPDATE accounts
        SET balance = balance - $1          -- uses the current value
      WHERE id = $2 AND balance >= $1       -- rule checked at write time
      RETURNING balance`,
    [amount, accountId],
  );
  const row = result.rows[0];
  if (row === undefined) throw new Error("Insufficient funds or no such account");
  return row.balance;
}
```

| Step | A (withdraw 30) | B (withdraw 50) | Committed balance |
| --- | --- | --- | --- |
| 1 | Locks row, computes 70 |  | 100 |
| 2 |  | Finds the lock, waits | 100 |
| 3 | Commits |  | 70 |
| 4 |  | Rechecks `70 >= 50` on the **new** row, writes 20 | 20 |

**Why it works:** after waiting, Postgres re-evaluates the `WHERE` and the `SET` against the newly committed row. No stale number is carried in from TypeScript. One statement is already atomic, so no explicit `BEGIN` is needed.

#### Worked Example 2: fix it with a row lock

Sometimes TypeScript must make the decision. Suppose a fee of 5 applies when a withdrawal leaves less than 50. Use `SELECT ... FOR UPDATE`, which **locks the row at read time**.

```ts
function nextBalance(balance: number, amount: number): number {
  const remaining = balance - amount;
  const afterFee = remaining < 50 ? remaining - 5 : remaining;
  if (afterFee < 0) throw new Error("Insufficient funds");
  return afterFee;
}

export function withdrawWithFee(pool: Pool, id: number, amount: number): Promise<number> {
  return withTransaction(pool, async (client) => {
    const { rows } = await client.query<{ balance: number }>(
      "SELECT balance FROM accounts WHERE id = $1 FOR UPDATE", // 1. lock and read
      [id],
    );
    const row = rows[0];
    if (row === undefined) throw new Error("No such account");

    const next = nextBalance(row.balance, amount);             // 2. decide
    await client.query("UPDATE accounts SET balance = $1 WHERE id = $2", [next, id]); // 3. write
    return next;                                               // 4. COMMIT releases the lock
  });
}
```

Trace: A locks and reads 100. B's `FOR UPDATE` waits. A writes 70 (no fee) and commits. B now receives **70**, sees that 20 is below 50, and writes **15**. With the stale value of 100, B would have missed the fee.

Two limits:

- A plain `SELECT` is **not** blocked by this lock. Every code path that reads in order to write must use `FOR UPDATE`.
- Keep locked transactions short. Do not call a slow external service inside one, because others wait and a pool connection stays occupied.

#### Faded Example: complete the transfer

> [!question] Fill in the five blanks
>
> 
>
```ts
export function transfer(pool: Pool, fromId: number, toId: number, amount: number): Promise<void> {
  return withTransaction(pool, async (client) => {
    const debit = await client.query(
      "UPDATE accounts SET balance = ____ WHERE id = $2 AND ____",
      [amount, fromId],
    );
    if (____) throw new Error("Insufficient funds or no source account");

    const credit = await client.query(
      "UPDATE accounts SET balance = ____ WHERE id = $2",
      [amount, toId],
    );
    if (____) throw new Error("No destination account");
  });
}
```
>
> Then explain what happens to the debit if the last line throws.

> [!check]- Answer & Why
>
> 1. `balance - $1`: calculated from the current row.
> 2. `balance >= $1`: the funds rule is checked when the row is written.
> 3. `debit.rowCount !== 1`: an `UPDATE` that matches no rows is **not** an SQL error, so your code must check.
> 4. `balance + $1`
> 5. `credit.rowCount !== 1`: without this, a wrong `toId` would commit the debit and the money would disappear.
>
> If the last line throws, `withTransaction` runs `ROLLBACK`, and the debit is undone.

**Boundary: deadlock.** A transfer from 1 to 2 locks row 1 and wants row 2. A simultaneous transfer from 2 to 1 locks row 2 and wants row 1. Neither can continue. This is a **deadlock**. Postgres detects it and aborts one with error code `40P01`. Prevent it by locking rows in one consistent order, for example by running this first inside the transaction:

```sql
SELECT id FROM accounts WHERE id IN ($1, $2) ORDER BY id FOR UPDATE;
```

#### Misconception Repair 1

> ❌ "I wrapped the read and the write in a transaction, so no update can be lost."

Your script just disproved this. Under Read Committed, a transaction gives **all-or-nothing**, not **one-at-a-time**. Protection comes from the atomic update or the row lock.

#### Misconception Repair 2

> ❌ "If two transactions conflict, the database retries the loser."

Neither Postgres nor `pg` reruns your transaction. Under Read Committed, the lost update raises **no error at all**.

A stricter level, **Serializable**, guarantees that committed serializable transactions have a result matching *some* one-at-a-time order. When Postgres cannot guarantee that, it aborts a transaction with error code `40001`. In your original read-then-write code, B would get this error instead of overwriting A. **Your code** must then rerun everything, including the reads:

```ts
function isRetryable(error: unknown): boolean {
  return typeof error === "object" && error !== null && "code" in error &&
    (error.code === "40001" || error.code === "40P01");
}

export async function withSerializableRetry<T>(
  pool: Pool,
  work: (client: PoolClient) => Promise<T>,
  maxAttempts = 3,
): Promise<T> {
  for (let attempt = 1; ; attempt += 1) {
    try {
      return await withTransaction(pool, work, "BEGIN ISOLATION LEVEL SERIALIZABLE");
    } catch (error) {
      if (attempt >= maxAttempts || !isRetryable(error)) throw error;
    }
  }
}
```

Because `work` may run more than once, keep outside effects such as sending email out of it. A rollback cannot unsend a message. Retries can also run out, so the caller must still handle failure.

#### Choosing a tool

| Situation | Use | Cost |
| --- | --- | --- |
| New value and rule fit in one SQL statement | Atomic update | Smallest |
| TypeScript decides, based on existing rows | `FOR UPDATE` in a transaction | Others wait |
| Rule spans data that row locks do not easily cover | Serializable with retry | Aborts and reruns |

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Causal explanation  
> In both the broken version and the atomic update, B waits for A's row lock. Why does only one of them give the right answer?

> [!check]- Answer & Why  
> What matters is **when B's new value is calculated**. In the broken version, TypeScript calculated 50 before the wait, so B writes an outdated constant. In the atomic update, Postgres evaluates `balance - 50` and the `WHERE` against the committed row after the wait. Waiting protects only decisions made *after* the wait.

> [!question] 2. Transfer to a new problem  
> An event has capacity 10 and has 9 bookings. Each request runs this in a Read Committed transaction: count the rows in `bookings` for the event, and if the count is below capacity, `INSERT` a booking. Two users click at once.
>
> - (a) How many bookings can result?
> - (b) Would locking the 9 existing booking rows help?
> - (c) Write `bookSeat(pool, eventId, userId)` from a blank file so it cannot overbook. Use tables `events(id, capacity)` and `bookings(event_id, user_id)`.

> [!check]- Answer & Why  
> **(a)** 11. Both count 9, and both insert.
>
> **(b)** No. A lock on existing rows does not stop someone from inserting a **new** row. (Postgres also rejects `FOR UPDATE` combined directly with `count(*)`.)
>
> **(c)** Lock the one row that every booking for this event must pass through:
>
> 
>
```ts
export function bookSeat(pool: Pool, eventId: number, userId: number): Promise<void> {
  return withTransaction(pool, async (client) => {
    const event = await client.query<{ capacity: number }>(
      "SELECT capacity FROM events WHERE id = $1 FOR UPDATE",
      [eventId],
    );
    const capacity = event.rows[0]?.capacity;
    if (capacity === undefined) throw new Error("No such event");

    const counted = await client.query<{ taken: number }>(
      "SELECT count(*)::int AS taken FROM bookings WHERE event_id = $1",
      [eventId],
    );
    const taken = counted.rows[0]?.taken;
    if (taken === undefined || taken >= capacity) throw new Error("Event is full");

    await client.query("INSERT INTO bookings (event_id, user_id) VALUES ($1, $2)", [eventId, userId]);
  });
}
```
>
> **Why:** the second request waits at the event row. Its count is a new statement that starts after the first request committed, so it sees 10 and refuses. This holds only if every path that adds bookings takes the same lock.
>
> **Also valid:** the same count and insert under `withSerializableRetry`, or a `seats_left` column that you decrease with an atomic update in the same transaction as the insert.

### Retention Anchors

**Core primitives**

- `BEGIN` / `COMMIT` / `ROLLBACK` on **one client**: all or nothing.
- `SET x = x - $1 WHERE ... AND x >= $1`: calculate and check at write time.
- `SELECT ... FOR UPDATE`: lock, then read, decide and write.

**Causal edges**

- Read, then calculate in the app, then write → stale value → lost update.
- Row lock taken before the read → the second transaction reads after the first finishes.
- Serializable conflict → abort → **your code** reruns the whole transaction.

**Boundary conditions**

- A transaction alone does not prevent lost updates under Read Committed.
- `CHECK` rejects illegal values, not legal-looking values computed from stale data.
- Row locks do not block plain reads or, by themselves, stop new rows from being inserted.
- Locks taken in different orders can deadlock.
- Serializable prevents more anomalies, but needs retry handling, and its guarantee covers only the transactions that use it.
