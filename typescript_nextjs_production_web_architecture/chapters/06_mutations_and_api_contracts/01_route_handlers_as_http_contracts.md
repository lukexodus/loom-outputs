## Route Handlers as HTTP Contracts

### Advance Organizer

**Goal.** Write a "create" endpoint and a "read one" endpoint, and predict the status, headers and body of every response before running them.

**What you already have**

- **File-system routing:** folders under `app/` become URL paths, and a folder named `[id]` captures that part of the URL.
- **Schema-first contracts:** you write a runtime schema (Zod) once, then infer the TypeScript type from it.
- **Typed data access:** database calls live in functions that use parameterized queries and check rows before returning plain objects (DTOs, short for data transfer objects).
- **From HTTP on the wire:** the client controls every byte it sends.
- **From hand-written parsers:** outside input starts as untrusted and earns a narrower type only by passing checks.

**New words**

| Term | Plain meaning |
| --- | --- |
| Endpoint | One method plus one URL path, such as `GET /api/notes/7` |
| Route handler | The server function that answers an endpoint |
| Contract | The promise of which status, headers and body each kind of request gets |
| Header | A `Name: value` line describing a request or response |
| `Content-Type` | The header naming the body's format, such as `application/json` |
| `curl` | A terminal program that sends one HTTP request and prints the response |

**When this applies.** Use a route handler when a caller needs to speak HTTP to you: a mobile app, another company's server, a script, or `fetch` calls in your browser code. A Server Component that only needs data for its own page can call the data access function directly.

---

> [!question] Entry Prediction  
> This handler type-checks. (`as Body` is a type assertion, and `createNote` inserts into a table where `title` and `body` are both `text NOT NULL`.)
>
> 
>
```ts
type Body = { title: string; body: string };

export async function POST(request: Request) {
  const data = (await request.json()) as Body;
  if (!data.title) return Response.json({ error: "title required" });
  const note = await createNote(data);
  return Response.json(note);
}
```
>
> Predict the status code and what gets stored for each body:
>
> 1. `{}`
> 2. `{"title":"Milk"}`
> 3. `{"title":42,"body":"x"}`
> 4. `hello`

> [!check]- Answer & Why
>
> 1. **200**, nothing stored. `Response.json` defaults to 200, so the response says "success" while the body says "failure".
> 2. **500**, nothing stored. The title check passes, the missing `body` reaches the database as `NULL`, and `NOT NULL` rejects it. The caller's mistake is reported as your server's fault.
> 3. **200**, and a note titled `"42"` is stored. The number is truthy, and the database accepts it into a text column.
> 4. **500**, nothing stored. `request.json()` throws on text that is not JSON.
>
> `as Body` checked nothing. Types are erased before the code runs.

---

### Conceptual Why + Worked Example

#### First, one exchange on the wire

The request:

```http
POST /api/notes HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{"title":"Milk","body":"2 litres"}
```

The response we want (other headers omitted):

```http
HTTP/1.1 201 Created
Location: /api/notes/7
Content-Type: application/json

{"id":7,"title":"Milk","body":"2 litres"}
```

`201` means "I created something", and `Location` says where it now lives.

#### Idea 1: one exported function per method

A file named `route.ts` turns its folder's path into an endpoint. The **name** of each exported function is the HTTP method it answers.

```text
app/api/notes/route.ts        export POST  →  POST /api/notes
app/api/notes/[id]/route.ts   export GET   →  GET  /api/notes/7
```

If a caller uses a method you did not export, Next.js answers `405 Method Not Allowed`. [nextjs](https://nextjs.org/docs/app/getting-started/route-handlers)

#### Idea 2: the status code is part of the contract

Write this table **before** the code.

| Situation | Status | Meaning to the caller |
| --- | --- | --- |
| Read succeeded | 200 OK | Here it is |
| Create succeeded | 201 Created, plus `Location` | It now exists there |
| Body is not readable JSON, or the id is malformed | 400 Bad Request | Fix how you wrote the request |
| Well-formed id, but no such record | 404 Not Found | Nothing is there |
| Clashes with stored data (a taken username) | 409 Conflict | The current data forbids this |
| Body is in the wrong format | 415 Unsupported Media Type | Send JSON |
| Valid JSON that breaks your rules | 422 Unprocessable Content | Fix the values |
| Your server or database failed | 500 Internal Server Error | Not your fault |

Some teams use 400 for every invalid input. This unit separates 400 from 422. Either choice works if you apply it consistently.

**Refuting "200 with an error field is fine."** `fetch` is the function that sends an HTTP request from code. Its `response.ok` is `true` only for statuses 200–299.

```ts
const response = await fetch(url, options);
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const note = await response.json(); // with "200 + error", this is { error: ... }
```

A false 200 walks straight past the caller's error check. Logs and monitoring tools that count failures by status also see a success.

#### Idea 3: one error shape everywhere

If one endpoint returns `{error}`, another `{message}` and a third plain text, every caller needs three kinds of error code. **Problem Details** (the standard RFC 9457) gives errors one JSON shape, sent with `Content-Type: application/problem+json`.

```json
{
  "type": "about:blank",
  "title": "Unprocessable Content",
  "status": 422,
  "errors": [{ "field": "title", "message": "Too small" }]
}
```

- `type` identifies the kind of problem. `about:blank` means "nothing beyond what the status code says".
- `title` is a short label. With `about:blank`, use the status's standard name.
- `status` repeats the status code.
- `detail` is an optional human-readable explanation.
- `errors` is our own added field. The standard allows extra fields.

#### Why parse in this order

Each check produces what the next one needs, and the database receives only values that passed all of them.

```mermaid
flowchart TD
    A["POST /api/notes"] --> B{"Content-Type is JSON?"}
    B -- no --> E415["415"]
    B -- yes --> C{"Body reads as JSON?"}
    C -- no --> E400["400"]
    C -- yes --> D{"Passes the schema?"}
    D -- no --> E422["422"]
    D -- yes --> F{"Database call succeeds?"}
    F -- no --> E500["500"]
    F -- yes --> G["201 + Location"]
```

#### Worked Example: the files

Assume your local Postgres container and your existing `pg` pool in `lib/db.ts`. The `@/` in imports means "from the project root", the usual Next.js setup.

**1. Migration**

```sql
CREATE TABLE notes (
  id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, -- database picks the id
  title text NOT NULL CHECK (length(title) BETWEEN 1 AND 120),
  body  text NOT NULL
);
```

**2. The error helper, `lib/problem.ts`**

```ts
const TITLES = {
  400: "Bad Request",
  404: "Not Found",
  409: "Conflict",
  415: "Unsupported Media Type",
  422: "Unprocessable Content",
  500: "Internal Server Error",
} as const; // keeps these exact keys and strings in the type

type Extra = {
  detail?: string;
  errors?: { field: string; message: string }[];
};

// Only statuses listed above are accepted, so a typo like 442 fails tsc.
export function problem(status: keyof typeof TITLES, extra: Extra = {}): Response {
  return Response.json(
    { type: "about:blank", title: TITLES[status], status, ...extra },
    { status, headers: { "Content-Type": "application/problem+json" } },
  );
}
```

`status` appears twice on purpose: once in the body, and once in the options, which sets the real HTTP status.

**3. Schema and data access, `lib/notes.ts`**

```ts
import "server-only";
import { z } from "zod";
import { pool } from "@/lib/db";

export const CreateNote = z.object({
  title: z.string().trim().min(1).max(120), // mirrors the CHECK constraint
  body: z.string().max(10_000),
});
type CreateNoteInput = z.infer<typeof CreateNote>;

const Note = z.object({ id: z.number().int(), title: z.string(), body: z.string() });
export type NoteDto = z.infer<typeof Note>;

export async function createNote(input: CreateNoteInput): Promise<NoteDto> {
  const result = await pool.query(
    // RETURNING hands back the new row, including its id
    "INSERT INTO notes (title, body) VALUES ($1, $2) RETURNING id, title, body",
    [input.title, input.body],
  );
  return Note.parse(result.rows[0]); // row types are claims until checked
}

export async function findNote(id: number): Promise<NoteDto | null> {
  const result = await pool.query(
    "SELECT id, title, body FROM notes WHERE id = $1",
    [id],
  );
  const row: unknown = result.rows[0];
  return row === undefined ? null : Note.parse(row);
}
```

**4. Create, `app/api/notes/route.ts`**

```ts
import { CreateNote, createNote } from "@/lib/notes";
import { problem } from "@/lib/problem";

export async function POST(request: Request): Promise<Response> {
  // Gate 1: format. Drop extras such as "; charset=utf-8" before comparing.
  const mediaType = request.headers
    .get("content-type")?.split(";")[0]?.trim().toLowerCase();
  if (mediaType !== "application/json") {
    return problem(415, { detail: "Send Content-Type: application/json." });
  }

  // Gate 2: syntax. request.json() is typed `any`; `unknown` turns checking back on.
  let raw: unknown;
  try {
    raw = await request.json();
  } catch {
    return problem(400, { detail: "The body is not valid JSON." });
  }

  // Gate 3: meaning. safeParse returns a result instead of throwing.
  const parsed = CreateNote.safeParse(raw);
  if (!parsed.success) {
    return problem(422, {
      errors: parsed.error.issues.map((issue) => ({
        field: issue.path.join("."),
        message: issue.message,
      })),
    });
  }

  try {
    const note = await createNote(parsed.data); // parsed.data, never raw
    return Response.json(note, {
      status: 201,
      headers: { Location: `/api/notes/${note.id}` },
    });
  } catch (error) {
    console.error("POST /api/notes failed", error); // full cause stays on the server
    return problem(500); // caller learns nothing about your internals
  }
}
```

**5. The id parser, `lib/parse-id.ts`**

A path value is always a string. `Number("")` gives `0` and `Number("1e3")` gives `1000`, so converting is not the same as validating. A huge number would also overflow the `integer` column and cause a 500.

```ts
export function parseId(raw: string): number | null {
  // one digit 1-9, then up to nine more digits, and nothing else
  if (!/^[1-9][0-9]{0,9}$/.test(raw)) return null;
  const id = Number(raw);
  return id <= 2_147_483_647 ? id : null; // largest Postgres integer
}
```

**6. Read, `app/api/notes/[id]/route.ts`**

```ts
import { findNote } from "@/lib/notes";
import { parseId } from "@/lib/parse-id";
import { problem } from "@/lib/problem";

export async function GET(
  _request: Request, // unused, but params is the second argument
  { params }: { params: Promise<{ id: string }> },
): Promise<Response> {
  const id = parseId((await params).id);
  if (id === null) return problem(400, { detail: "id must be a positive whole number." });

  try {
    const note = await findNote(id);
    if (note === null) return problem(404, { detail: `No note has id ${id}.` });
    return Response.json(note); // 200 by default
  } catch (error) {
    console.error("GET /api/notes/[id] failed", error);
    return problem(500);
  }
}
```

The `params` value is a promise, so you `await` it. Next.js also offers a generated shorthand type, `RouteContext<'/users/[id]'>`, written with your own route path. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/route)[nextjs](https://nextjs.org/docs/app/getting-started/route-handlers)

#### Run it and compare

Start `npm run dev`. These commands use macOS, Linux or Git Bash quoting. `-i` prints the status and headers, `-X` sets the method, `-H` adds a header and `-d` sends a body.

```bash
curl -i -X POST http://localhost:3000/api/notes \
  -H "Content-Type: application/json" -d '{"title":"Milk","body":"2 litres"}'
curl -i http://localhost:3000/api/notes/1
curl -i http://localhost:3000/api/notes/abc
curl -i http://localhost:3000/api/notes/999999
curl -i -X POST http://localhost:3000/api/notes -d '{"title":"Milk","body":"x"}'
curl -i -X DELETE http://localhost:3000/api/notes/1
```

On a fresh table, expect **201, 200, 400, 404, 415, 405**. The fifth gets 415 because `curl -d` labels the body as form data unless you say otherwise.

---

### Faded Example

> [!question] Fill the seven blanks  
> `createTask(input)` returns `Promise<{ id: number; title: string; priority: 1 | 2 | 3 }>`.
>
> 
>
```ts
const CreateTask = z.object({
  title: z.string().trim().min(1),
  priority: z.union([z.literal(1), z.literal(2), z.literal(3)]),
});

export async function POST(request: Request): Promise<Response> {
  const mediaType = request.headers
    .get("content-type")?.split(";")[0]?.trim().toLowerCase();
  if (mediaType !== "application/json") return problem(/* ① */);

  let raw: /* ② */;
  try {
    raw = await request.json();
  } catch {
    /* ③ */
  }

  /* ④ check the shape; report field errors on failure */

  try {
    const task = await createTask(/* ⑤ */);
    return Response.json(task, /* ⑥ */);
  } catch (error) {
    console.error(error);
    /* ⑦ */
  }
}
```
>
> Then predict the status for `{"title":"Ship","priority":"2"}`.

> [!check]- Answer & Why
>
> - **①** `415`. The format is wrong, so there is no point reading the body.
> - **②** `unknown`. It forces a check before use.
> - **③** `return problem(400);`. The text cannot be read as JSON.
> - **④**
>
>   
>
  ```ts
  const parsed = CreateTask.safeParse(raw);
  if (!parsed.success) {
    return problem(422, {
      errors: parsed.error.issues.map((i) => ({
        field: i.path.join("."),
        message: i.message,
      })),
    });
  }
  ```
> - **⑤** `parsed.data`. Passing `raw` would fail `tsc`, because it is still `unknown`.
> - **⑥** `` { status: 201, headers: { Location: `/api/tasks/${task.id}` } } ``
> - **⑦** `return problem(500);`. Log the cause, and do not send it.
>
> The prediction is **422**. The string `"2"` is not the number `2`, and this schema does not convert it.

---

### Boundary Conditions & Failure Modes

| Where the model breaks | What happens | What to do |
| --- | --- | --- |
| Responses the framework builds (405, an unmatched URL, an error that escapes your handler) | They do not pass through `problem()` | Do not promise Problem Details for them unless you have handled them yourself |
| Calling `notFound()` in a handler | It does serve a 404, but not your error body. It works by throwing, so a surrounding `catch` can turn it into a 500 | In API handlers, `return problem(404)` |
| `route.ts` beside `page.tsx` in one folder | The two conflict | Keep API paths under `app/api/` |
| Assuming a `GET` result is saved and reused (cached) | Route handlers are not cached by default in current versions. With the Cache Components setting on, `GET` handlers behave like pages in this respect | Check your version and settings |
| A very large body | `.max(10_000)` runs only after the whole body has been read | A schema is not a size limit on incoming traffic; limit that before the handler |
| Public deployment | These endpoints have no login check, so anyone who can reach them can use them | Keep them local until you add authentication and permission checks [not found +2](https://nextjs.org/docs/app/api-reference/functions/not-found?utm_source=chatgpt.com) |

**Refuting "TypeScript types stop malformed requests."** `Promise<Response>` and `{ id: string }` state your intent to `tsc`. No caller runs `tsc`. The type also does not check that you chose 201 over 200. Only runtime checks protect you from input, and only sending requests (by hand or in tests) verifies your statuses.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: a product catalog  
> Without looking back, build `POST /api/products` and `GET /api/products/[id]`.
>
> - Body: `sku` (a stock code, non-empty text), `name` (non-empty text), `priceCents` (whole number, zero or more).
> - The table has `sku text NOT NULL UNIQUE` and `price_cents integer NOT NULL CHECK (price_cents >= 0)`.
> - Assume `createProduct(input)` and `findProduct(id)` exist. When a `UNIQUE` constraint is violated, `pg` throws an error whose `code` is `"23505"`.
>
> First write the contract table, then the code.

> [!check]- Answer & Why
>
| Case | Response |
| --- | --- |
| Created | 201 + `Location` |
| Not JSON format / unreadable JSON / bad values | 415 / 400 / 422 |
| `sku` already taken | 409 |
| Read: found / bad id / missing | 200 / 400 / 404 |
| Unexpected failure | 500 |
>
> The key parts of `POST` (gates 1 and 2 match the notes handler):
>
> 
>
```ts
const CreateProduct = z.object({
  sku: z.string().trim().min(1),
  name: z.string().trim().min(1),
  priceCents: z.number().int().min(0).max(2_147_483_647), // fits the column
});

function isUniqueViolation(error: unknown): boolean {
  return typeof error === "object" && error !== null
    && "code" in error && error.code === "23505";
}

// after safeParse succeeds:
try {
  const product = await createProduct(parsed.data);
  return Response.json(product, {
    status: 201,
    headers: { Location: `/api/products/${product.id}` },
  });
} catch (error) {
  if (isUniqueViolation(error)) {
    return problem(409, { detail: "That sku is already in use." });
  }
  console.error(error);
  return problem(500);
}
```
>
> `GET` awaits `params`, runs `parseId`, returns 400 for `null`, then 404 or 200.
>
> **Why not run `SELECT` first to see whether the sku exists?** Two requests can interleave: both find nothing, then both insert. The database constraint makes the final decision, and your handler translates it into 409.

> [!question] 2. Transfer: the vanishing orders  
> A partner's nightly script sends each order to your API with `fetch`. When `response.ok` is true, it **deletes its own copy**. Your handler ends like this:
>
> 
>
```ts
} catch {
  return Response.json({ success: false, message: "db error" });
}
```
>
> Your database is down for ten minutes. What happens, what must the handler return, and would adding a `Promise<Response>` return type have caught the bug?

> [!check]- Answer & Why  
> Every order sent during the outage gets **200**. The script sees `ok === true` and deletes its copy. The order was never stored, so it is now lost on both sides.
>
> Log the error and `return problem(500)`. Then `ok` is false, and the script keeps its copy.
>
> The return type would **not** catch this. A false 200 is a perfectly valid `Response`. The status carries a meaning that only your contract and your tests check.

---

### Retention Anchors

**Decision triggers**

- A caller outside your page needs HTTP → write a `route.ts` handler.
- You are about to write a handler → write the status table first.
- The caller can fix it → a 4xx status. They cannot → 500.

**Invariants**

- Parse before use: format, then syntax, then meaning, then database.
- Path params and bodies are untrusted until a runtime check passes.
- Success statuses mean success. A failure never travels as 2xx.
- Every error your handler builds uses the same Problem Details shape.
- Error causes go to your logs, not to the caller.

**Common traps**

- `await request.json() as Body` checks nothing.
- `Response.json(x)` is 200 unless you set a status.
- `Number(raw)` converts text but does not validate it.
- Forgetting to `await params`.
