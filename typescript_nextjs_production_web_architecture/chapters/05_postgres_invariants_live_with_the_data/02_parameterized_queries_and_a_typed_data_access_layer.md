## Parameterized Queries and a Typed Data Access Layer

### Advance Organizer

**Goal.** You will write server-only functions that ask Postgres for data safely, check what comes back, and return only the fields the caller needs. You will also be able to say exactly what the database receives.

**Prerequisite refreshers**

- **Schemas that enforce rules (ch05.it01):** constraints such as `NOT NULL` and foreign keys make Postgres reject invalid stored data, whichever code sends it.
- **From `unknown` to trusted (ch02.it04):** a parser checks a value while the program runs and only then gives it a specific type.
- **Server-only code (ch04.it07):** `import "server-only"` makes the build fail if a browser-side module tries to import that file's code.

**When this applies:** any time your application code talks to a database, especially when part of the request came from a user.

**Words you need**

| Term | Plain meaning |
| --- | --- |
| SQL text | The string containing the command, such as `SELECT ... WHERE ...` |
| Driver | The library that carries commands from JavaScript to the database. Here it is `pg`. |
| Placeholder | A numbered slot in the SQL text (`$1`, `$2`) |
| Parameter | The value supplied for a slot |
| DTO (data transfer object) | A plain object built to hand over exactly the fields the receiver needs |

**The whole path**

```mermaid
flowchart LR
  B["Browser input (untrusted)"] --> P["Parse the input"]
  P --> F["Data access function (server-only)"]
  F -->|"SQL text + values"| DB[("Postgres")]
  DB -->|"rows, still unchecked"| C["Check rows with a schema"]
  C --> D["Build DTO with chosen fields"]
  D --> UI["Component and browser"]
```

**The practice database.** Run this once in your local Postgres, on an empty database:

```sql
CREATE TABLE users (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email         text NOT NULL UNIQUE,
  display_name  text NOT NULL,
  password_hash text NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE projects (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  owner_id      bigint NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name          text NOT NULL,
  internal_note text,
  created_at    timestamptz NOT NULL DEFAULT now()
);

INSERT INTO users (email, display_name, password_hash) VALUES
  ('ana@example.com', 'Ana', 'hash-a'),
  ('ben@example.com', 'Ben', 'hash-b');

INSERT INTO projects (owner_id, name, internal_note) VALUES
  (1, 'Garden', 'private note'),
  (1, 'Atlas', NULL);
```

`bigint` is a very large whole number type, and `GENERATED ALWAYS AS IDENTITY` makes Postgres assign the next number itself. A `password_hash` is a scrambled form of a password, and it must never leave the server.

---

> [!question] Entry Prediction  
> Code builds SQL by inserting a variable into a string:
>
> 
>
```ts
await client.query(`SELECT id FROM users WHERE email = '${email}'`);
```
>
> Write down the exact text Postgres receives, and what happens, for each input:
>
> 1. `o'brien@example.com`
> 2. `x' OR '1'='1`

> [!check]- Answer & Why
>
> 1. Postgres receives `... WHERE email = 'o'brien@example.com'`. The apostrophe **ends the string early**, so `brien...` is read as SQL. You get a syntax error.
> 2. Postgres receives `... WHERE email = 'x' OR '1'='1'`. The condition is now "email is x, **or** 1 equals 1". The second part is always true, so **both users** come back.
>
> Why: Postgres gets one string. It cannot tell which characters you wrote and which a user typed.

---

### Conceptual Why + Worked Example

#### Step 1: Send code and data separately

```ts
const email = "x' OR '1'='1";
await client.query("SELECT id FROM users WHERE email = $1", [email]);
```

The database receives two separate things:

```text
text:   SELECT id FROM users WHERE email = $1
values: ["x' OR '1'='1"]
```

```mermaid
sequenceDiagram
  participant A as Your function
  participant D as pg driver
  participant P as Postgres
  A->>D: query(text, values)
  D->>P: SQL text, with $1 still in it
  P->>P: Work out the command structure
  D->>P: Values, in a separate message
  P->>P: Treat each value as data in its slot
  P-->>D: Result rows
  D-->>A: JavaScript objects, unchecked
```

**Why this works:** Postgres decides what the command *is* from the text alone. A value that arrives in a slot cannot add an `OR`, close a quote, or start a new command. The query looks for an email literally equal to `x' OR '1'='1` and finds **0 rows**.

Three rules follow:

- Do not quote the slot. `'$1'` is just the two-character text `$1`.
- Slots match the array by position: `$1` is the first value, `$2` the second.
- The protection exists only if the value goes in the array. `` `... = ${email}` `` puts it back into the text.

#### See it yourself

Install the libraries with `npm install pg zod server-only` and `npm install -D @types/pg`. Save this as `trace.mjs`:

```js
import pg from "pg";

const client = new pg.Client({ connectionString: process.env.DATABASE_URL });
await client.connect();

const input = "x' OR '1'='1";

const built = await client.query(`SELECT id FROM users WHERE email = '${input}'`);
console.log("string-built:", built.rows.length);

const safe = await client.query("SELECT id FROM users WHERE email = $1", [input]);
console.log("parameterized:", safe.rows.length);

await client.end();
```

On macOS or Linux, run it with your own connection details:

```bash
DATABASE_URL="postgres://postgres:<password>@localhost:5432/postgres" node trace.mjs
```

You should see `2`, then `0`.

To watch what arrives, run these two commands in `psql` (the Postgres command-line client), rerun the script, then read `docker logs <container-name>`:

```sql
ALTER SYSTEM SET log_statement = 'all';
SELECT pg_reload_conf();
```

For the second query, the log shows the text with `$1`, followed by a separate line listing the parameter (exact wording varies by version). Use this logging only with practice data, because it records values.

#### Misconception 1: "Validated input is safe to put in a string"

Validation answers "is this an acceptable value?" It does not answer "can this change my SQL?" The name `O'Brien` is completely valid, and so is the email `o'brien@example.com` (Zod's `z.email()` accepts it). Both contain the character that ends an SQL string.

**Do both:** validate to enforce your application's rules, and parameterize to keep data out of code.

#### Step 2: Treat returned rows as unchecked

The driver lets you write a type argument:

```ts
type User = { id: number; email: string; displayName: string };

const result = await client.query<User>(
  "SELECT id, email, display_name FROM users WHERE id = $1",
  [1],
);
```

`tsc` reports no errors. Compare what it believes with what exists when the code runs:

| Property | `tsc` believes | Actual value | Cause |
| --- | --- | --- | --- |
| `id` | `number` | `"1"` (string) | `pg` returns `bigint` as a string |
| `email` | `string` | `"ana@example.com"` | Matches by luck of agreement |
| `displayName` | `string` | `undefined` | The column is `display_name` |

So `result.rows[0].id + 1` gives `"11"`, and `result.rows[0].displayName.toUpperCase()` throws.

#### Misconception 2: "`query<User>()` verifies that rows are Users"

It verifies nothing. Types are erased before the program runs. Recall from generic functions (ch02.it01) that a type parameter is useful when it *relates* things, such as an input to an output. Here `User` appears only in the output, and nothing connects it to your SQL string. You chose it, and the compiler believed you. It behaves like an `as` assertion.

The driver's default conversions are worth knowing (a project can reconfigure them):

| Postgres type | JavaScript value |
| --- | --- |
| `integer` | number |
| `bigint` | string |
| `text` | string |
| `timestamptz` | `Date` |
| result of `count(*)` (counts rows) | string, because it is a `bigint` |

`bigint` becomes a string because JavaScript numbers cannot hold every whole number exactly above about 9 quadrillion.

#### Step 3: Build the data access layer

A **data access layer** is the small set of files that are allowed to talk to the database. Everything else calls their functions.

**File 1: `lib/db.ts`** is the single door to Postgres.

```ts
import "server-only";               // Why: database code must never reach the browser
import { Client } from "pg";

const connectionString = process.env.DATABASE_URL;
if (!connectionString) throw new Error("DATABASE_URL is not set"); // fail early

export async function query(
  text: string,
  values: readonly unknown[] = [],
): Promise<unknown[]> {             // Why: callers MUST check before using a row
  const client = new Client({ connectionString });
  await client.connect();
  try {
    const result = await client.query(text, [...values]);
    return result.rows;
  } finally {
    await client.end();             // `finally` runs whether or not the query threw
  }
}
```

The driver types rows as `any` by default. Returning `unknown[]` switches checking back on. Opening a connection per call keeps this unit simple; a later unit improves it, and only this file will need to change.

**File 2: `lib/users.ts`** holds the check and the DTO.

```ts
import "server-only";
import { z } from "zod";
import { query } from "./db";

// Describes the row exactly as the driver delivers it
const ProfileRow = z.object({ id: z.string(), display_name: z.string() });

// Describes what the caller is allowed to have
export type ProfileDTO = { id: string; displayName: string };

export async function getProfile(id: string): Promise<ProfileDTO | null> {
  const rows = await query(
    "SELECT id, display_name FROM users WHERE id = $1", // only needed columns
    [id],
  );
  const row = rows[0];
  if (row === undefined) return null;  // expected: no such user

  const user = ProfileRow.parse(row);  // throws if code and database disagree
  return { id: user.id, displayName: user.display_name };
}
```

**Why `parse` and not `safeParse`?** A missing user is an expected outcome, so it returns `null`. A row with the wrong shape is a bug, so it should throw and reach your error boundary.

**File 3: `app/users/[id]/page.tsx`** is the caller.

```tsx
import { notFound } from "next/navigation";
import { z } from "zod";
import { getProfile } from "@/lib/users"; // "@/" means the project root
import { ProfileCard } from "./profile-card";

const IdParam = z.string().regex(/^[1-9]\d{0,17}$/); // a positive whole number

export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const id = IdParam.safeParse((await params).id);
  if (!id.success) notFound();

  const profile = await getProfile(id.data);
  if (profile === null) notFound();

  return <ProfileCard profile={profile} />;
}
```

**File 4: `app/users/[id]/profile-card.tsx`** runs on the client side of the boundary.

```tsx
"use client";
import type { ProfileDTO } from "@/lib/users"; // type only, so it is erased

export function ProfileCard({ profile }: { profile: ProfileDTO }) {
  return <h1>{profile.displayName}</h1>;
}
```

**Trace for `/users/1`:**

1. The URL gives the string `"1"`, and `IdParam` accepts it.
2. Postgres receives the text with `$1` and the values `["1"]`.
3. The driver returns `[{ id: "1", display_name: "Ana" }]`.
4. `ProfileRow` confirms the shape.
5. The component receives `{ id: "1", displayName: "Ana" }`.

#### Why build the DTO field by field?

Props passed to a Client Component are serialized into the RSC payload, **including fields you never display**. Passing a `SELECT *` row would send `password_hash` to the browser.

TypeScript will not necessarily stop you, because compatibility is structural:

```ts
const row = { id: "1", displayName: "Ana", password_hash: "hash-a" };
const dto: ProfileDTO = row; // compiles: extra properties are allowed here
```

Excess property checks apply to fresh object literals, not to this variable. Selecting only needed columns and writing the returned object yourself keeps the extra data out.

#### Step 4: Choose names and keywords from an allow-list

A placeholder can stand for a **value**. It cannot stand for an **identifier** (the name of a table or column) or a **keyword** (a command word such as `DESC`).

`ORDER BY` sorts the result rows by a column, ascending (`ASC`) or descending (`DESC`). This fails **silently**:

```ts
await query("SELECT name FROM projects ORDER BY $1", ["name"]);
```

Postgres sorts every row by the same constant text `'name'`, so nothing is sorted and no error appears.

The fix is an **allow-list**: a fixed set of choices written in your source code. The input only *selects* one of them. You will build this next.

---

### Faded Example

`listProjects` returns one owner's projects. The sort choice comes from the browser. Unknown choices fall back to `"newest"`.

> [!question] Fill the four blanks
>
> 
>
```ts
import "server-only";
import { z } from "zod";
import { query } from "./db";

const ORDER_BY = {
  name: "name ASC",
  newest: "created_at DESC",
} satisfies { [key: string]: string };

type SortKey = keyof typeof ORDER_BY;

function isSortKey(value: unknown): value is SortKey {
  // BLANK 1: true only for keys you wrote in ORDER_BY
}

const ProjectRow = z.object({
  // BLANK 2: the three columns, as the driver delivers them
});

export type ProjectDTO = { id: string; name: string; createdAt: string };

export async function listProjects(
  ownerId: string,
  sort: unknown,
): Promise<ProjectDTO[]> {
  const key: SortKey = isSortKey(sort) ? sort : "newest";
  const rows = await query(
    // BLANK 3: SQL text and values
  );
  return rows.map((row) => {
    // BLANK 4: check the row, then build the DTO
  });
}
```

> [!check]- Answer & Why  
> **Blank 1**
>
> 
>
```ts
return typeof value === "string" && Object.hasOwn(ORDER_BY, value);
```
>
> `Object.hasOwn` checks only properties the object itself has. `"toString" in ORDER_BY` would be `true`, because every ordinary object inherits `toString`.
>
> **Blank 2**
>
> 
>
```ts
id: z.string(),
name: z.string(),
created_at: z.date(),
```
>
> `bigint` arrives as a string and `timestamptz` as a `Date`.
>
> **Blank 3**
>
> 
>
```ts
`SELECT id, name, created_at FROM projects
 WHERE owner_id = $1
 ORDER BY ${ORDER_BY[key]}`,
[ownerId],
```
>
> The owner is a value, so it uses `$1`. The inserted sort text is safe because it can only be one of two strings **you wrote**. `internal_note` is never selected.
>
> **Blank 4**
>
> 
>
```ts
const p = ProjectRow.parse(row);
return { id: p.id, name: p.name, createdAt: p.created_at.toISOString() };
```
>
> The DTO renames the column and turns the `Date` into a standard text timestamp. React can pass a `Date` to a Client Component, but a string also survives plain JSON unchanged.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Column, table, or sort direction from input | Syntax error or silently ignored sorting | Allow-list |
| A list of values with `IN ($1)` | One slot holds one value, not a list of them | `WHERE id = ANY($1)` with values `[ids]` |
| Pattern search: `name ILIKE $1` (`ILIKE` matches text, ignoring case) | `%` and `_` in the value still act as wildcards in the pattern | Put a backslash before `\`, `%`, and `_` if users mean them literally |
| Column renamed but schema not updated | `parse` throws | Intended: update the query and schema together |
| Very large `bigint` converted with `Number()` | Digits can be lost | Keep IDs as strings |
| A user requests another user's ID | The query is safe from rewriting but still returns the data | Check who is allowed; parameters do not do this |

**Where the model stops:** parameters protect the *structure* of a command. They say nothing about whether a value is sensible (parsing does that), whether stored data is valid (constraints do that), or whether this person may see the result (authorization does that).

---

### Exit Check (Unassisted Problem & Transfer)

Write your answers before opening the keys.

> [!question] Unassisted problem  
> Write `getUserSummary(email)` as a data access function using `query` from `lib/db.ts`.
>
> - It returns `{ displayName: string; projectCount: number }`, or `null` if no user has that email.
> - No unchecked row may be used.
> - No other user fields may be returned.
>
> Then state what Postgres receives for `getUserSummary("o'brien@example.com")`.

> [!check]- Answer & Why
>
> 
>
```ts
import "server-only";
import { z } from "zod";
import { query } from "./db";

const UserRow = z.object({ id: z.string(), display_name: z.string() });
const CountRow = z.object({ total: z.string() });

export type UserSummaryDTO = { displayName: string; projectCount: number };

export async function getUserSummary(
  email: string,
): Promise<UserSummaryDTO | null> {
  const users = await query(
    "SELECT id, display_name FROM users WHERE email = $1",
    [email],
  );
  if (users[0] === undefined) return null;
  const user = UserRow.parse(users[0]);

  const counts = await query(
    "SELECT count(*) AS total FROM projects WHERE owner_id = $1",
    [user.id],
  );
  const { total } = CountRow.parse(counts[0]);

  return { displayName: user.display_name, projectCount: Number(total) };
}
```
>
> Postgres receives the first text, containing `$1`, and separately the value `o'brien@example.com`. With the practice data there is no match, so the function returns `null` and the second query never runs.
>
> Why each part matters:
>
> - `AS total` names the count column so the schema can refer to it.
> - `count(*)` arrives as a string, so convert it *after* checking. `Number` is safe for realistic project counts.
> - The `id` is used inside the function and left out of the DTO.

> [!question] Transfer: a new case  
> A teammate says: "This is safe. The IDs came from our own database, and `direction` has the type `"ASC" | "DESC"`."
>
> 
>
```ts
async function pickProjects(ids: string[], direction: "ASC" | "DESC") {
  return query(
    `SELECT * FROM projects WHERE id IN (${ids.join(",")})
     ORDER BY name ${direction}`,
  );
}

// caller, where both inputs came from the browser
pickProjects(input.ids, input.direction as "ASC" | "DESC");
```
>
> Find every problem and rewrite the function. Assume the server already knows the signed-in user's `ownerId`.

> [!check]- Answer & Why  
> **Problems**
>
> 1. The IDs went to the browser and came back, so they are untrusted again. Joining them into the text lets them rewrite the command.
> 2. `as` checks nothing when the program runs, so `direction` can be any string.
> 3. `SELECT *` returns `internal_note`.
> 4. Nothing limits results to the signed-in user's projects.
> 5. An empty list produces `IN ()`, which is a syntax error.
> 6. Rows are returned unchecked.
>
> **Rewrite**
>
> 
>
```ts
const PickRow = z.object({ id: z.string(), name: z.string() });

export async function pickProjects(
  ownerId: string,
  ids: string[],
  direction: unknown,
): Promise<z.infer<typeof PickRow>[]> {
  const keyword = direction === "DESC" ? "DESC" : "ASC";
  const rows = await query(
    `SELECT id, name FROM projects
     WHERE id = ANY($1) AND owner_id = $2
     ORDER BY name ${keyword}`,
    [ids, ownerId],
  );
  return rows.map((row) => PickRow.parse(row));
}
```
>
> - The comparison is a two-item allow-list: both possible strings are in your source.
> - `ANY($1)` receives the whole list as one value, and an empty list matches nothing.
> - `owner_id = $2` enforces ownership. `ownerId` must come from the server, never from the browser.
> - Here the schema output already has the DTO's shape, and `z.object` drops unknown keys by default.
> - The caller should also check each ID's format with `IdParam`, so bad input is rejected before reaching the database.

---

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| A value going into SQL | Placeholder plus values array |
| A name or keyword chosen by input | Allow-list |
| A row coming back | Treat it as `unknown`, then parse |
| Data leaving the data layer | Build a DTO with chosen fields |
| `${` inside SQL | Prove every possible inserted string was written by you |

**Invariants**

- The SQL text is built only from strings in your source code.
- Outside values travel in the values array.
- No row is trusted until a runtime check passes.
- Secrets and unneeded columns do not leave the data layer.

**Error traps**

- "I validated it, so I can concatenate it."
- "I wrote `query<User>`, so it is a `User`."
- "It did not error, so `ORDER BY $1` sorted."
- "The type says `ProfileDTO`, so there are no extra fields."

**One-line recall:** *Text is code, the array is data, rows are claims, DTOs are deliberate.*
