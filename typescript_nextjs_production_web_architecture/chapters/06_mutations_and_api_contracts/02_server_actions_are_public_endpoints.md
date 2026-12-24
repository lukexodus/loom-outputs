## Server Actions Are Public Endpoints

### Advance Organizer

**Where you are.** In ch06.it01 you wrote **route handlers**: functions that answer a specific HTTP method at a URL, where the status code and body form a contract. In ch04.it05 you saw that `'use client'` marks where code starts shipping to the browser, and that props crossing that line must be serializable (convertible to data that can be sent).

**The problem this unit solves.** Next.js lets browser code call a server function as if it were local. That is convenient, and it hides a fact: you have published an **endpoint**, an address on your server that accepts requests from the network.

**You will be able to:**

- Trace a form submission to the server.
- Replay that request with altered values.
- Say exactly what the server must check, and write those checks.

**Setup.** You need a Next.js App Router project, your local Postgres container, and the `pg`, `zod` and `server-only` packages. Behavior described here follows the Next.js documentation as updated in November 2026.

```sql
CREATE TABLE notes (
  id       int  PRIMARY KEY,
  owner_id int  NOT NULL,
  title    text NOT NULL
);
INSERT INTO notes VALUES (1, 1, 'Ana: groceries'), (2, 2, 'Ben: salary plan');
```

```ts
// lib/db.ts
import "server-only";
import { Pool } from "pg";
export const pool = new Pool({ connectionString: process.env.DATABASE_URL });
```

```ts
// lib/current-user.ts
import "server-only";
// Stand-in until you build real login. It pretends every caller is Ana (user 1).
export async function getCurrentUserId(): Promise<number> {
  return 1;
}
```

```tsx
// app/notes/page.tsx  (a Server Component)
import { pool } from "@/lib/db";
import { getCurrentUserId } from "@/lib/current-user";
import { renameNote } from "./actions";

export default async function NotesPage() {
  const userId = await getCurrentUserId();
  const { rows } = await pool.query<{ id: number; title: string }>(
    "SELECT id, title FROM notes WHERE owner_id = $1 ORDER BY id",
    [userId],
  );

  return rows.map((note) => (
    <form key={note.id} action={renameNote}>
      <input type="hidden" name="noteId" value={note.id} />
      <input name="title" defaultValue={note.title} />
      <button>Rename</button>
    </form>
  ));
}
```

```ts
// app/notes/actions.ts  (deliberately flawed)
"use server";
import { pool } from "@/lib/db";

export async function renameNote(formData: FormData) {
  const noteId = formData.get("noteId") as string;
  const title = formData.get("title") as string;
  await pool.query("UPDATE notes SET title = $1 WHERE id = $2", [title, noteId]);
}
```

A **hidden input** is a form field that is sent with the form but not displayed.

> [!question] Entry Prediction  
> The page shows Ana only her own note (id 1). No form for Ben's note (id 2) exists anywhere. Can someone change Ben's title? Pick one and give your reason.
>
> - A. No, because there is no form for note 2.
> - B. No, because Next.js hides the function behind a hard-to-guess ID.
> - C. No, because Next.js checks where requests come from.
> - D. Yes.

> [!check]- Answer & Why  
> **D.** The form is only a *suggestion* about what to send. The server receives bytes over HTTP and cannot tell whether your form produced them.
>
> - A fails because a script can send `noteId=2` without any form.
> - B fails because anyone who can load the page can read the ID.
> - C fails because the origin check protects against *other websites using a visitor's browser*. A script writes whatever headers it likes.
>
> The SQL uses parameters, so there is no SQL injection. The query is safe as *code* and still does the wrong thing with the *data*.

### Concrete-to-Abstract Model

#### 1. What `'use server'` does

`'use server'` is a **directive**: a special string that instructs the build tool. At the top of a file, it makes every exported function (each must be `async`) callable from the client. You can also put it as the first line inside one `async` function in a Server Component.

React's general name for these is **Server Functions**. One used to handle a form or a mutation (a change to data) is called a **Server Action**.

The function body stays on the server. The client receives a **reference**: an ID that means "run that function over there."

Do not confuse these two lines:

| Line | Meaning |
| --- | --- |
| `import "server-only"` | Client code must **not** import this module. |
| `"use server"` | Clients **may call** these exports over the network. |

`'use server'` opens a door. It does not lock one.

#### 2. Trace one submission

Run `npm run dev`, open `/notes`, and choose **View Page Source**. You will see roughly this (ID shortened; the exact markup is a framework internal):

```html
<form action="" enctype="multipart/form-data" method="POST">
  <input type="hidden" name="$ACTION_ID_40a1…e9"/>
  <input type="hidden" name="noteId" value="1"/>
  <input name="title" value="Ana: groceries"/>
  <button>Rename</button>
</form>
```

Now open the browser's developer tools, select the **Network** tab, and submit the form. You will see:

| Part of the request | What you see |
| --- | --- |
| Method and path | `POST /notes` |
| Which function | A `Next-Action` header holding the ID |
| Arguments | A `multipart/form-data` body (the standard format for sending form fields) |
| Where it came from | `Origin: http://localhost:3000` |

The body's field names may carry a framework prefix such as `1_title`.

There are two forms of the same call. After hydration, React sends the ID in the `Next-Action` header. Before JavaScript loads, the browser submits the plain HTML form, and the ID travels as that `$ACTION_ID_…` field name. The server accepts both.

So the chain is: **click → HTTP POST → server looks up the ID → decodes the body → runs your function with the result.**

#### 3. Replay it with altered arguments

To **replay** a request means to send it again yourself, changed however you like. Do this only against your own app. Paste your full ID from View Source:

```js
// replay.mjs
const form = new FormData();
form.set("$ACTION_ID_PASTE_YOURS_HERE", "");
form.set("noteId", "2"); // Ben's note
form.set("title", "changed by a script");

const res = await fetch("http://localhost:3000/notes", {
  method: "POST",
  headers: { Origin: "http://localhost:3000" }, // we simply type it in
  body: form,
});
console.log(res.status);
```

Run `node replay.mjs`, then check the evidence, which is the database row:

```sql
SELECT * FROM notes WHERE id = 2;   -- title: changed by a script
```

No button was clicked and no browser was involved. Ben's data changed.

Try two more alterations:

- Delete the `title` line. `formData.get` returns `null` despite `as string`. The database's `NOT NULL` rejects it, and you get an unexpected exception.
- Set the title to `"x".repeat(10_000)`. It is stored.

#### 4. The model

```mermaid
flowchart TD
    UI["Your form or button"] --> REQ["HTTP POST: action ID + arguments"]
    SCRIPT["Any script that sends HTTP"] --> REQ
    REQ --> F{"Framework: POST? origin OK? known ID?"}
    F -->|yes| A{"You: who is calling?"}
    A -->|known caller| B{"You: are the arguments valid?"}
    B -->|valid| C{"You: may this caller change this row?"}
    C -->|yes| DB[("Write to Postgres")]
    F -->|no| R["Refuse"]
    A -->|unknown| R
    B -->|invalid| R
    C -->|no| R
```

Two terms for your checks:

- **Authentication** answers *who is calling?* The answer must come from something the server can verify, never from an argument such as `userId`.
- **Authorization** answers *may this caller do this to this thing?*

**Invariant:** an exported action must stay safe when a stranger calls it, at any time, with any arguments.

### Worked → Faded Practice + Misconception Repair

#### Worked example: close the holes

```ts
// app/notes/actions.ts
"use server";
import { z } from "zod";
import { pool } from "@/lib/db";
import { getCurrentUserId } from "@/lib/current-user";

const RenameInput = z.object({
  noteId: z.coerce.number().int().positive(),
  title: z.string().trim().min(1).max(100),
});

export async function renameNote(formData: unknown): Promise<void> {
  // Step 1: who is calling?
  const userId = await getCurrentUserId();

  // Step 2: are the arguments valid?
  if (!(formData instanceof FormData)) throw new Error("Bad request");
  const parsed = RenameInput.safeParse(Object.fromEntries(formData));
  if (!parsed.success) throw new Error("Bad request");

  // Step 3: may this caller change this row?
  const result = await pool.query(
    "UPDATE notes SET title = $1 WHERE id = $2 AND owner_id = $3",
    [parsed.data.title, parsed.data.noteId, userId],
  );
  if (result.rowCount !== 1) throw new Error("Not found");
}
```

Why each choice:

1. **`formData: unknown`** tells the truth about what arrives. `<form action={renameNote}>` still type-checks, because a function that accepts `unknown` can safely stand where one receiving `FormData` is expected.
2. **Identity comes first and from the server.** The request gets no say in who the caller is.
3. **`instanceof`** checks at runtime that the value really is a `FormData` object.
4. **The schema** turns untrusted input into trusted values, as your hand-written parsers did in ch02.it04. It coerces because form fields arrive as text, and it drops fields you did not list.
5. **Ownership lives in the `WHERE` clause.** The check and the write happen in one statement, so nothing can change between them.
6. **"Not found" covers both** a missing row and someone else's row, so the reply does not reveal which IDs exist.

Restore the rows, re-copy the ID in case it changed, and run `replay.mjs` again. The request still **reaches** your function. It now fails, and Ben's row is unchanged. The goal was never to stop the request from arriving.

Throwing is enough for this unit. The next unit covers how to show users a helpful message.

#### Boundary: what the framework already checks

| Built-in protection | What it does | What it does **not** do |
| --- | --- | --- |
| POST only | Visiting a link cannot run an action. | Stop anyone from sending a POST. |
| Origin check | Refuses a browser request whose `Origin` does not match the host. | Stop a script, which writes its own headers. |
| Encrypted action IDs | Makes IDs hard to guess. | Hide an ID from someone who was sent it. |

The Next.js docs describe the IDs as encrypted and non-deterministic, recalculated between builds, and the origin check as comparing the `Origin` header with `Host` or `X-Forwarded-Host`. These raise the bar. Neither knows that note 2 belongs to Ben, so neither is authorization. [nextjs](https://nextjs.org/docs/app/guides/data-security)

#### Faded practice: delete a note

A button can call an action directly, with ordinary arguments instead of a form:

```tsx
// app/notes/delete-button.tsx  (render it beside each note in page.tsx)
"use client";
import { deleteNote } from "./actions";

export function DeleteButton({ noteId }: { noteId: number }) {
  return <button onClick={async () => { await deleteNote(noteId); }}>Delete</button>;
}
```

> [!question] Faded Step  
> Fill the four blanks, then add the function to `actions.ts`.
>
> 
>
```ts
export async function deleteNote(noteId: ______): Promise<void> {
  const userId = ______;
  const parsed = ______.safeParse(noteId);
  if (!parsed.success) throw new Error("Bad request");

  const result = await pool.query(
    "DELETE FROM notes WHERE ______",
    [parsed.data, userId],
  );
  if (result.rowCount !== 1) throw new Error("Not found");
}
```
>
> Then predict what happens for each request body, sent as Ana: `[1]`, `[2]`, `["1"]`, `[-1]`.
>
> To test, click Delete, find the request in the Network tab, choose **Copy as fetch (Node.js)**, paste it into a `.mjs` file, edit `body`, and run it. Reinsert deleted rows as needed.

> [!check]- Answer & Why
>
> 
>
```ts
export async function deleteNote(noteId: unknown): Promise<void> {
  const userId = await getCurrentUserId();
  const parsed = z.number().int().positive().safeParse(noteId);
  if (!parsed.success) throw new Error("Bad request");

  const result = await pool.query(
    "DELETE FROM notes WHERE id = $1 AND owner_id = $2",
    [parsed.data, userId],
  );
  if (result.rowCount !== 1) throw new Error("Not found");
}
```
>
| Body | Result | Why |
| --- | --- | --- |
| `[1]` | Deleted | Valid, and Ana owns it. |
| `[2]` | "Not found" | Valid shape, wrong owner. Only the `WHERE` clause stops it. |
| `["1"]` | "Bad request" | A string is not a number. The real button sends a number, so no coercion is needed. |
| `[-1]` | "Bad request" | A number, but not a positive one. |
>
> `[2]` is the important row: perfect validation still allows a perfectly formed attack. Shape and permission are separate checks.

#### Misconception repair

**"Only my UI can invoke a Server Action."** Your replay disproved this. The related trap is protecting the *page*. A check in `page.tsx` controls what gets rendered, while the action is a separate entry point that must verify the caller itself. Hiding a button, disabling it, or redirecting away from a page changes nothing about what the server accepts. [nextjs](https://nextjs.org/docs/app/guides/data-security)

**"Parameter types are enforced when the action runs."** Types are erased before the code runs. Consider:

```ts
export async function previewCredits(amount: number): Promise<void> {
  console.log(100 + amount);
}
```

Your own typed code can only pass a number. A replayed body of `["50"]` passes a string, and the server logs `10050`, because `+` joined two pieces of text. TypeScript checked the callers it could see at build time. It never sees the request.

#### Where to put the checks

As the app grows, move the permission check and SQL into a data access module marked `import "server-only"`, and keep the action thin. Do **not** add `"use server"` to that module, or every export in it becomes callable from outside.

### Exit Check (Production & Transfer)

Answer both before opening the keys.

> [!question] 1. Explain the cause  
> A teammate says: "`setRole` is only used on the admin page, that page calls `notFound()` for non-admins, and action IDs are encrypted. So `setRole` is safe." Explain what is wrong, and name the change you require.

> [!check]- Answer & Why  
> The page and the action are reached by **separate requests**. `notFound()` runs while rendering the page and does not run as a guard in front of the action. A POST carrying the ID goes to the action.
>
> Encryption makes the ID hard to guess, but the ID is not secret from anyone it was sent to. A former admin, for example, may still have it from earlier, for as long as that ID remains valid.
>
> Required: inside `setRole` (or the server-only function it calls), identify the caller from the server, confirm the caller is an admin **now**, and validate both the target user and the role, for instance with `z.enum(["member", "admin"])`.

> [!question] 2. Transfer it  
> Review this action. Products have `id` and `price_cents`. Orders have `user_id`, `product_id`, `quantity` and `unit_price_cents`. Describe two harmful requests, then rewrite the action without looking back.
>
> 
>
```ts
"use server";
export async function placeOrder(productId: number, quantity: number, unitPriceCents: number) {
  const userId = await getCurrentUserId();
  await pool.query(
    "INSERT INTO orders (user_id, product_id, quantity, unit_price_cents) VALUES ($1,$2,$3,$4)",
    [userId, productId, quantity, unitPriceCents],
  );
}
```

> [!check]- Answer & Why  
> Harmful requests include a body of `[7, 1, 1]` (buy an expensive item for one cent) and `[7, -5, 50000]` (a negative quantity, which could turn a charge into a credit). Knowing who the caller is does not make their values honest.
>
> 
>
```ts
"use server";
const OrderInput = z.object({
  productId: z.number().int().positive(),
  quantity: z.number().int().min(1).max(20), // 20 is a chosen business limit
});

export async function placeOrder(input: unknown): Promise<void> {
  const userId = await getCurrentUserId();
  const parsed = OrderInput.safeParse(input);
  if (!parsed.success) throw new Error("Bad request");

  const result = await pool.query(
    `INSERT INTO orders (user_id, product_id, quantity, unit_price_cents)
     SELECT $1, id, $3, price_cents FROM products WHERE id = $2`,
    [userId, parsed.data.productId, parsed.data.quantity],
  );
  if (result.rowCount !== 1) throw new Error("Not found");
}
```
>
> The key move is that the **price is no longer an argument**. Validation could only confirm it is a plausible number, not that it is *the* price. If the server already knows a fact, read it on the server.
>
> Here any signed-in user may order any existing product, so the authorization rule is simple. `userId` still comes from the server, so nobody can order in another person's name.

### Retention Anchors

**Core primitives**

- `'use server'` exposes exported `async` functions to clients.
- A call is an HTTP POST carrying an action ID and arguments.
- Three checks of yours: **who** is calling, **what** arrived, and **may** they do it.

**Causal edges**

- The request travels over HTTP → anyone can construct it → the UI cannot restrict it.
- Types are erased → annotations check nothing at runtime → type arguments as `unknown` and parse them.
- Valid shape does not imply permission → check ownership against server data.
- A page check guards rendering → it does not guard the action.

**Boundary conditions**

- The origin check limits other websites acting through a browser. It does not limit scripts.
- Encrypted IDs add difficulty. They are not permission.
- Values captured when the page rendered may be stale when the action runs, so check permission again at call time.
- Whatever an action returns is sent to the client, so return only what the UI needs.
- Wire details (header names, hidden fields, body encoding) are framework internals that may change. The rule that callers and arguments are untrusted does not.

**Looking back:** this is the untrusted client of ch00.it09, the `unknown`-to-trusted parser of ch02.it04, and the request tracing of ch04.it06, now applied to a function call that only looks local.
