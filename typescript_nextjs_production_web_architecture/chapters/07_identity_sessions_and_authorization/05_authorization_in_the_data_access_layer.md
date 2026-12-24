## Authorization in the Data Access Layer

### Advance Organizer

**Where you are.** In *ch07.it03* you built server-side sessions: a random token in a cookie, looked up on the server, expired and revocable. That tells your app **who is calling**. This unit decides **what that caller may do**.

**Three refreshers.**

- *ch07.it03:* a session is valid only if the server finds the token's hash in storage and it has not expired or been revoked.
- *ch05.it02:* a data access function sends values as query parameters (`$1`) and returns a DTO (data transfer object), a plain object holding only the fields the caller needs.
- *ch02.it06:* a branded type adds a compile-time label to a value, so ordinary code must get it from a checking function.

**The problem.** A user who is properly logged in can still ask for someone else's data by sending a different record ID.

**Running example.** A notes app for one organization, with three people:

| Person | User ID | Role | Owns |
| --- | --- | --- | --- |
| Ana | 1 | member | note 17 |
| Ben | 2 | member | note 18 |
| Cy | 3 | admin | no notes here |

---

> [!question] Entry Prediction  
> The page shows a **Delete** button only on your own notes. Behind it is a Server Action that checks you are logged in, then runs `DELETE FROM notes WHERE id = $1` with the `noteId` from the form.
>
> Ben is logged in. He sends `noteId=17`, which is Ana's note. What happens, and why?
>
> - A. Nothing, because Ben never saw a button for note 17.
> - B. The database rejects it, because Ben is not Ana.
> - C. Note 17 is deleted.

> [!check]- Answer & Why  
> **C.** The button is only HTML drawn in Ben's browser. A Server Action is a public HTTP endpoint, so Ben can send it any value. He can open the browser's developer tools on his own note, change the hidden `noteId` input from `18` to `17`, and click Delete.
>
> **Not A:** what the page displays does not limit what a request can contain.  
> **Not B:** the database sees one connection from your application. In this design it has no idea that Ben is the person behind the query.

---

### Concrete-to-Abstract Model

#### Two different questions

| Term | Question | Ben deleting note 17 |
| --- | --- | --- |
| **Authentication** | Who are you? | Passes: he is user 2. |
| **Authorization** | May *you* do *this* to *that*? | Should fail: note 17 belongs to user 1. |

The broken action in the prediction answered the first question and never asked the second.

#### Two sources of permission

- An **object-level ownership check** compares the caller with one particular record: is `note.owner_id` equal to the caller's user ID? "Object" means this one row, not notes in general.
- A **role permission** is granted by the caller's job label, stored on the server. Here, an `admin` may read and delete other people's notes.

#### Write the table before the code

An **actor-by-action table** lists every kind of caller down the side and every operation across the top. Each cell says allow or deny.

| Actor | Read | Rename | Delete |
| --- | --- | --- | --- |
| No valid session | deny | deny | deny |
| Owner of the note | allow | allow | allow |
| Member, not the owner | deny | deny | deny |
| Admin, not the owner | allow | **deny** | allow |

The bold cell is a product decision: admins can remove content but cannot put words in someone's mouth. Writing the table forces you to make such decisions on purpose.

```mermaid
flowchart TD
    C["Request with a session cookie"] --> Q1{"Authentication:<br/>valid session?"}
    Q1 -->|no| U["401 unauthenticated"]
    Q1 -->|yes| Q2{"Authorization:<br/>does the table allow this actor,<br/>action, and row?"}
    Q2 -->|no| N["403 forbidden, or 404 to hide the row"]
    Q2 -->|yes| OK["Do the work"]
```

A `403` says "I know who you are, and no." A `404` for a note you may not see also avoids confirming that it exists. This unit uses `404` for notes.

#### Where the question gets asked

A **data access layer (DAL)** is a set of server-only modules that are the only code allowed to query your application's data. The Next.js documentation recommends creating one for new projects, and says it should run only on the server, perform authorization checks, and return minimal DTOs. [nextjs](https://nextjs.org/docs/app/guides/data-security)[unpkg](https://unpkg.com/next@16.2.7/dist/docs/01-app/02-guides/data-security.md)

Making it the **enforcement point** means the rule is applied there, in the function that touches the row. Pages, actions, and route handlers then call those functions.

```mermaid
flowchart LR
    P["Server Component page"] --> D
    A["Server Action<br/>(public POST)"] --> D
    R["Route handler<br/>(public URL)"] --> D
    subgraph DAL["Data access layer (server-only)"]
        D["getNote, renameNote, deleteNote<br/>session + table + row"]
    end
    D --> DB[("Postgres")]
    X["Shortcut: a query written<br/>directly in a route"] -.->|"no check runs"| DB
```

> **Invariant:** every read or write of a note goes through a function that requires a verified session, and decides using that session and the stored row. It never trusts a user ID or role sent by the client.

---

### Worked -> Faded Practice + Misconception Repair

Assumed tables: `users(id, role)`, `sessions(token_hash, user_id, expires_at)`, and `notes(id, owner_id, title)`. IDs are integers. Revoking a session deletes its row.

#### Step 1: Give IDs distinct types

```ts
// lib/ids.ts
declare const brand: unique symbol;
export type Brand<T, Name extends string> = T & { readonly [brand]: Name };

export type UserId = Brand<number, "UserId">;
export type NoteId = Brand<number, "NoteId">;

export function parseNoteId(input: unknown): NoteId | null {
  if (typeof input !== "string" || !/^[1-9]\d{0,8}$/.test(input)) return null;
  return Number(input) as NoteId;
}
```

**Why:** a user ID cannot be passed by accident where a note ID belongs. `parseNoteId` proves only that the text looks like an ID. It says nothing about whose note it is.

#### Step 2: Turn the table into data

```ts
// lib/policy.ts
export type Role = "member" | "admin";
export type Action = "read" | "rename" | "delete";

// "member" and "admin" mean: that role acting on SOMEONE ELSE'S note
const rules: Record<Action, { owner: boolean; member: boolean; admin: boolean }> = {
  read:   { owner: true, member: false, admin: true },
  rename: { owner: true, member: false, admin: false },
  delete: { owner: true, member: false, admin: true },
};

export function canOnOthers(role: Role, action: Action): boolean {
  return rules[action][role];
}

export function can(
  actor: { userId: number; role: Role },
  action: Action,
  ownerId: number,
): boolean {
  return actor.userId === ownerId ? rules[action].owner : rules[action][actor.role];
}
```

**Why:** `Record<Action, ...>` means "one entry for every action." If you add `"share"` to `Action`, `tsc` reports an error until you decide all three cells.

**Run it.** Copy `policy.ts` into a scratch file named `matrix.mts`, add the lines below, and run `node matrix.mts` (Node 22.18 or newer runs TypeScript by removing the types).

```ts
const people = [
  { name: "Ana (owner)", userId: 1, role: "member" },
  { name: "Ben (other)", userId: 2, role: "member" },
  { name: "Cy  (admin)", userId: 3, role: "admin" },
] as const;

for (const person of people) {
  const cells = (["read", "rename", "delete"] as const).map(
    (action) => `${action}:${can(person, action, 1) ? "allow" : "deny"}`,
  );
  console.log(person.name, cells.join("  "));
}
```

```text
Ana (owner) read:allow  rename:allow  delete:allow
Ben (other) read:deny  rename:deny  delete:deny
Cy  (admin) read:allow  rename:deny  delete:allow
```

The "no valid session" row is missing because `can` requires an actor. Step 3 handles that row.

#### Step 3: Make "verified session" a type

```ts
// lib/session.ts
import "server-only";
import { createHash } from "node:crypto";
import { cookies } from "next/headers";
import { z } from "zod";
import { pool } from "@/lib/db";
import type { Brand, UserId } from "@/lib/ids";
import type { Role } from "@/lib/policy";

export type VerifiedSession = Brand<{ userId: UserId; role: Role }, "VerifiedSession">;

const SessionRow = z.object({
  id: z.number().int(),
  role: z.enum(["member", "admin"]),
});

export async function verifySession(): Promise<VerifiedSession | null> {
  const token = (await cookies()).get("session")?.value;
  if (!token) return null;
  const tokenHash = createHash("sha256").update(token).digest("hex");
  const { rows } = await pool.query(
    `SELECT u.id, u.role
       FROM sessions s JOIN users u ON u.id = s.user_id
      WHERE s.token_hash = $1 AND s.expires_at > now()`,
    [tokenHash],
  );
  const row = SessionRow.safeParse(rows[0]);
  if (!row.success) return null;
  return { userId: row.data.id as UserId, role: row.data.role } as VerifiedSession;
}
```

**Why each choice:**

- The role comes from the `users` table, never from the request. A demoted admin loses the permission on their next request.
- This is the one place that is meant to create a `VerifiedSession`. A function that asks for that type is asking for proof that this check ran.

#### Step 4: Enforce inside the data functions

```ts
// lib/data/notes.ts
import "server-only";
import { z } from "zod";
import { pool } from "@/lib/db";
import type { NoteId } from "@/lib/ids";
import { can, canOnOthers } from "@/lib/policy";
import type { VerifiedSession } from "@/lib/session";

type Result<T> = { ok: true; value: T } | { ok: false; error: "not_found" };
export type NoteDTO = { id: NoteId; title: string };

const NoteRow = z.object({ owner_id: z.number(), title: z.string() });

export async function getNote(
  session: VerifiedSession, noteId: NoteId,
): Promise<Result<NoteDTO>> {
  const { rows } = await pool.query(
    "SELECT owner_id, title FROM notes WHERE id = $1", [noteId],
  );
  if (rows.length === 0) return { ok: false, error: "not_found" };
  const note = NoteRow.parse(rows[0]);
  if (!can(session, "read", note.owner_id)) return { ok: false, error: "not_found" };
  return { ok: true, value: { id: noteId, title: note.title } };
}

export async function deleteNote(
  session: VerifiedSession, noteId: NoteId,
): Promise<Result<null>> {
  const { rows } = await pool.query(
    `DELETE FROM notes
      WHERE id = $1 AND (owner_id = $2 OR $3)
      RETURNING id`,
    [noteId, session.userId, canOnOthers(session.role, "delete")],
  );
  return rows.length === 1
    ? { ok: true, value: null }
    : { ok: false, error: "not_found" };
}
```

**Why the two functions differ:**

- `getNote` loads the row, then decides. Nothing is changed, and nothing leaves the function unless the decision is allow.
- `deleteNote` puts the rule **inside the write**. One statement checks and deletes, so the row cannot change in the gap between a separate check and the delete.
- That `WHERE` clause assumes the owner is always allowed. If the `owner` cell for delete ever became `false`, you would have to change the SQL too.

#### Step 5: Keep the action thin

```ts
// app/notes/actions.ts
"use server";
import { deleteNote } from "@/lib/data/notes";
import { parseNoteId } from "@/lib/ids";
import { verifySession } from "@/lib/session";

type State = { error: string | null };

export async function deleteNoteAction(_prev: State, formData: FormData): Promise<State> {
  const session = await verifySession();   // identity comes from the cookie
  if (!session) return { error: "Please sign in." };
  const noteId = parseNoteId(formData.get("noteId"));   // untrusted input
  if (!noteId) return { error: "Note not found." };
  const result = await deleteNote(session, noteId);     // authorization happens here
  return { error: result.ok ? null : "Note not found." };
}
```

#### Trace: the same request from three people

Each sends `noteId=17`, starting from a fresh copy of the data.

| Caller | `$2` | `$3` | `owner_id = $2 OR $3` | Outcome |
| --- | --- | --- | --- | --- |
| Ben | 2 | false | false OR false | 0 rows, note survives |
| Ana | 1 | false | true OR false | deleted |
| Cy | 3 | true | false OR true | deleted |

#### Faded step: finish `renameNote`

> [!question] Fill the three blanks
>
> 
>
```ts
export async function renameNote(
  session: VerifiedSession, noteId: NoteId, title: string, // title already validated
): Promise<Result<NoteDTO>> {
  const { rows } = await pool.query(
    `UPDATE notes SET title = $1
      WHERE id = $2 AND ( ________ )
      RETURNING title`,
    [title, noteId, ________, ________],
  );
  if (rows.length === 0) return { ok: false, error: "not_found" };
  return { ok: true, value: { id: noteId, title } };
}
```
>
> Then predict: what happens when Cy, an admin, renames note 17?

> [!check]- Answer & Why
>
> - Condition: `owner_id = $3 OR $4`
> - Parameters: `session.userId` and `canOnOthers(session.role, "rename")`
>
> The numbering shifts because `$1` is now the title. For Cy, the condition is `false OR false`, so no row changes and he gets `not_found`. The table says admins cannot rename other people's notes.
>
> Since Cy *can* read note 17, you could reasonably return a separate `forbidden` result here. That would take another lookup or a different result design. The important part is that the write does not happen.

#### Misconception 1: "Hiding the button secures the action"

It does not. The button and the endpoint are separate things. Next.js states that an exported Server Action creates a public HTTP endpoint that needs its own authorization checks. [nextjs](https://nextjs.org/docs/15/app/guides/data-security)

Hiding the button is still good interface design. A Server Component may call `can(session, "delete", ownerId)` to decide whether to draw it. That call affects **what people see**; the check in `deleteNote` controls **what happens**.

#### Misconception 2: "They're logged in, so the ID they sent is fine"

A session proves that the caller is user 2. It proves nothing about `noteId=17`. Every ID from a URL, form, or JSON body is the caller's *claim about which row they want*, and you must check their right to that row.

Long random IDs make guessing harder, but IDs get shared in links and logs. They do not replace the check.

#### Boundary: where this protection stops

| Situation | Protected? | Reason |
| --- | --- | --- |
| Action calls `deleteNote` | Yes | The check is on the path. |
| Route handler runs its own `pool.query` | **No** | It never enters the function. |
| Code forges a session with `as VerifiedSession` | **No** | Types are erased; the assertion checks nothing. |
| The table itself has a wrong cell | **No** | The code faithfully enforces the mistake. |

To look for paths that skip the layer, run this from the project root:

```bash
grep -rn "pool\." app lib
```

Expect hits only in `lib/session.ts` and `lib/data/`. Investigate anything else. This is a text search, so a pool imported under another name would slip past it.

---

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> All functions in `lib/data/notes.ts` are correct. A teammate then adds two things:
>
> (a) A route handler for `/api/notes/[id]/export` that calls `verifySession()`, returns 401 if it fails, and then runs `SELECT * FROM notes WHERE id = $1`.
>
> (b) A Server Action declared as `purge(session: VerifiedSession, noteId: NoteId)`, which passes both arguments to `deleteNote`.
>
> For each, explain how Ben can reach Ana's note, and give the fix.

> [!check]- Answer & Why  
> **(a)** The route authenticates but never authorizes. Its query goes straight to the database, so the rules in the data functions never run. Ben requests `/api/notes/17/export` and receives Ana's note.
>
> *Fix:* parse the ID with `parseNoteId`, call `getNote(session, noteId)`, and return 404 when it is not `ok`. `SELECT *` also returned more columns than needed; the DTO fixes that too.
>
> **(b)** A Server Action's arguments come from the client. TypeScript types are erased, so nothing at runtime checks that `session` came from `verifySession`. Ben can send `{ userId: 1, role: "member" }` and be treated as Ana.
>
> *Fix:* accept only the untrusted note ID as `unknown`. Call `verifySession()` inside the action, then parse the ID.
>
> **The shared lesson:** (a) walks around the enforcement point, and (b) feeds it a fake identity. It needs both a path through it and an identity the server established itself.

> [!question] 2. Build it for a new domain  
> An invoicing app has these rules:
>
> - A `customer` can view their own invoices.
> - `support` staff can view every invoice and change nothing.
> - `billing` staff can view every invoice and void any open one. (To void is to cancel.)
> - Anything not listed is denied.
>
> The table is `invoices(id, customer_id, total_cents, status)`.
>
> 1. Draw the actor-by-action table.
> 2. Write `viewInvoice` and `voidInvoice` so that each requires a verified session and enforces the table.

> [!check]- Answer & Why  
> Here `VerifiedSession` carries the three new roles, and `InvoiceId` is a branded ID.
>
| Actor | View | Void |
| --- | --- | --- |
| No valid session | deny | deny |
| Customer, own invoice | allow | **deny** |
| Customer, someone else's | deny | deny |
| Support | allow | deny |
| Billing | allow | allow |
>
> 
>
```ts
export async function viewInvoice(session: VerifiedSession, id: InvoiceId) {
  const seesAll = session.role === "support" || session.role === "billing";
  const { rows } = await pool.query(
    `SELECT id, total_cents, status FROM invoices
      WHERE id = $1 AND (customer_id = $2 OR $3)`,
    [id, session.userId, seesAll],
  );
  if (rows.length === 0) return { ok: false, error: "not_found" } as const;
  return { ok: true, value: InvoiceRow.parse(rows[0]) } as const;
}

export async function voidInvoice(session: VerifiedSession, id: InvoiceId) {
  if (session.role !== "billing") return { ok: false, error: "forbidden" } as const;
  const { rows } = await pool.query(
    `UPDATE invoices SET status = 'void'
      WHERE id = $1 AND status = 'open' RETURNING id`,
    [id],
  );
  if (rows.length === 0) return { ok: false, error: "not_voidable" } as const;
  return { ok: true } as const;
}
```
>
> `InvoiceRow` is a schema for the three selected columns.
>
> **Why:** ownership does not imply every permission. A customer owns the invoice but may not void it, so copying `owner_id = $2 OR ...` into `voidInvoice` would be a hole. Voiding depends only on role. Viewing depends on ownership *or* role.
>
> **Check your answer:** no role or customer ID comes from the request, and the rule runs inside the function that runs the query.

---

### Retention Anchors

**Core primitives**

- **Authentication:** who is calling.
- **Authorization:** whether this caller may do this action to this row.
- **Ownership check:** compare the stored owner with the session's user ID.
- **Role permission:** a grant based on a server-stored role.
- **Enforcement point:** the data function that touches the row.

**Causal edges**

- Clients control requests → hidden buttons stop nothing.
- A valid session identifies the caller → it does not grant access to any ID they send.
- Table first → every allow is a deliberate decision.
- Rule inside the write statement → no gap between check and change.
- Required `VerifiedSession` parameter → `tsc` flags callers that forgot to verify.

**Boundary conditions**

- Central checks protect only the paths that go through them.
- Brands help at compile time; runtime safety comes from verifying the cookie and checking the row.
- This model assumes one organization. If several share a database, "admin" must also be limited to the caller's own organization.

**Recall line:** *Verify who, check what against which row, and do it where the data is touched.*
