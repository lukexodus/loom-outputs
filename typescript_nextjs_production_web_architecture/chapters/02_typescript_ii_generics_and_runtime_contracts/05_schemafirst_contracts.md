## Schema-First Contracts

### Advance Organizer

**Position.** TypeScript types are erased before the program runs, so they cannot inspect a request. You have closed that gap with hand-written parsers. This unit uses a tool that builds the parser and the type from one description.

**Prerequisite refreshers**

- **Conditional types and `infer`:** a type can pattern-match another type and pull a piece out of it.
- **Hand-written parsers:** a parser takes `unknown`, checks it at runtime, and returns a trusted value or a failure.
- **Packages:** `npm install` adds someone else's code to your project, records it in `package.json` and locks the exact version in the lockfile.

**Problem solved.** A hand-written parser states the shape twice, once as a type and again as `if` checks. When one changes and the other does not, they **drift** apart.

```ts
type NewTask = { title: string; priority: number; dueDate: string }; // dueDate added here

function parseTask(input: unknown): NewTask {
  // ...checks title and priority, forgets dueDate, then ends with:
  return input as NewTask; // tsc accepts this, and dueDate may be missing
}
```

**New terms**

| Term | Meaning |
| --- | --- |
| Schema | A runtime value that describes what data must look like and can check it |
| Schema library | A package for building schemas. This unit uses **Zod 4** |
| Inferred type | A type TypeScript computes from a value, so you do not write it yourself |
| Safe parsing | Parsing that returns success or failure as a value instead of throwing |

**Setup.** Run `npm install zod@^4` in your project. The examples were run with Zod 4.6.7. Node 22.18 or newer runs `.ts` files directly, but it does not type-check them, so also run `npx tsc --noEmit`.

> [!question] Entry Prediction  
> This schema says: an object with a text `title`, and a `priority` that gets **converted** to a number.
>
> 
>
```ts
const S = z.object({ title: z.string(), priority: z.coerce.number() });
S.safeParse({ title: "Ship", priority: "", isAdmin: true });
```
>
> What happens?  
> A. Rejected because of `isAdmin`  
> B. Rejected because `""` is not a number  
> C. Success: `{ title: "Ship", priority: 0 }`  
> D. Success, with all three keys kept

> [!check]- Answer & Why  
> **C.** `z.coerce.number()` calls `Number(input)`, and `Number("")` is `0`. No minimum was declared, so `0` passes. `z.object` builds its output from the keys it declares, so `isAdmin` is silently **stripped** (left out).
>
> A is the belief that extra keys are always rejected. B is the belief that conversion refuses empty text.

### Concrete-to-Abstract Model

#### Step 1: a schema you can build yourself

A schema is an ordinary object with a `parse` function. Its type records what `parse` returns.

```ts
type Schema<T> = { parse: (input: unknown) => T };

const text: Schema<string> = {
  parse(input) {
    if (typeof input !== "string") throw new Error("expected string");
    return input;
  },
};

// Read the result type back out of any schema
type Output<S> = S extends Schema<infer T> ? T : never;

function object<Shape extends Record<string, Schema<unknown>>>(shape: Shape) {
  return {
    parse(input: unknown) {
      if (typeof input !== "object" || input === null || Array.isArray(input)) {
        throw new Error("expected object");
      }
      const source = input as Record<string, unknown>;
      const out: Record<string, unknown> = {};
      // Object.entries lists [key, value] pairs: only the SCHEMA's keys are visited
      for (const [key, field] of Object.entries(shape)) {
        out[key] = field.parse(source[key]);
      }
      return out as { [K in keyof Shape]: Output<Shape[K]> };
    },
  };
}

const note = object({ title: text });
type Note = Output<typeof note>; // { title: string }
note.parse({ title: "Hi", isAdmin: true }); // { title: "Hi" }
```

#### Step 2: what each line buys

- **`typeof note`** is written in a type position. It means "the static type of this value". The `typeof input === "string"` you already know runs at runtime and returns text. Same word, two different jobs.
- **`Output<...>`** uses `infer` to extract what `parse` returns.
- **`[K in keyof Shape]`** is a mapped type: one output property per schema key.
- **Stripping** happens because the loop walks the schema's keys, never the input's.

The one `as` on the return is a promise you keep by hand. A library makes that promise once, inside tested code, so your application does not have to.

#### Step 3: the same idea in Zod

```ts
import * as z from "zod";

const NoteSchema = z.object({ title: z.string() });
type Note = z.infer<typeof NoteSchema>; // { title: string }
```

#### Step 4: the structure (causal diagram)

```mermaid
flowchart TD
  S["Schema value (exists at runtime)"] -->|"z.infer of typeof S, read by tsc"| T["Static type (erased before run)"]
  S --> V{"safeParse: shape OK?"}
  U["unknown input"] --> V
  V -->|no| E["error.issues, then 400 response"]
  V -->|yes| D["parsed.data: new typed object"]
  D --> C{"Exists? Caller allowed? Not a duplicate?"}
  C -->|no| F["404 or 409 response"]
  C -->|yes| W["Change the data"]
```

**Invariant (always true):** the schema is the single source of truth for **shape**. Changing the schema changes both the runtime check and the static type. Neither one says anything about what is currently stored in your system.

#### Step 5: the four things that can happen to input

| Outcome | Cause | Example |
| --- | --- | --- |
| Accepted unchanged | Value already fits | `"Ship"` for `z.string()` |
| Changed | Coercion, `.trim()`, `.default()` | `"2"` becomes `2` |
| Stripped | Undeclared key in `z.object` | `isAdmin` disappears |
| Rejected | A rule fails | `""` for `z.string().min(1)` |

For unknown keys you choose the policy. `z.object()` drops them by default, `z.strictObject()` refuses them, and `z.looseObject()` keeps them. [devhints](https://devhints.io/zod)

#### Step 6: coercion is plain JavaScript conversion

**Coercion** means converting a value to another type before checking it. Zod does this with the built-in constructors such as `Number(input)` and `Boolean(input)`. For `z.coerce.number().int().min(1).max(3)`: [zod](https://zod.dev/api?id=pipes)

| Input | `Number(input)` | Result |
| --- | --- | --- |
| `"2"` | `2` | accepted |
| `" 3 "` | `3` | accepted |
| `""` or `null` | `0` | rejected by `min(1)` |
| `"abc"` or `undefined` | `NaN` ("not a number") | rejected |
| `"2.5"` | `2.5` | rejected by `int()` |
| `true` | `1` | **accepted** |
| `[2]` | `2` | **accepted** |

Use coercion only where input naturally arrives as text, such as form fields and URLs. JSON can carry real numbers, so for JSON bodies prefer `z.number()`.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: create a task

**Scenario.** A client asks to create a task inside a project. The title must be unique within that project, and only the project's owner may add to it. `callerId` is determined by the server from the login. It is never read from the body, because the client controls the body.

**Step A: state the shape once.**

```ts
import * as z from "zod";

const CreateTaskSchema = z.object({
  projectId: z.uuid(),                  // a standard-format unique ID
  title: z.string().trim().min(1, "Title is required").max(80),
  priority: z.coerce.number().int().min(1).max(3), // sent as text by a form
  notify: z.boolean().default(false),   // filled in when absent
});

type CreateTask = z.infer<typeof CreateTaskSchema>;
// { projectId: string; title: string; priority: number; notify: boolean }
```

*Why:* `.trim()` comes before `.min(1)`, so a title of only spaces is rejected.

`z.infer` describes the **output**. The accepted input can differ: `z.input<typeof CreateTaskSchema>` shows `priority` as `unknown`, the default input type for coerced fields, and `notify` as optional. [zod](https://zod.dev/?id=catch)

**Step B: map errors into your own format.**

`safeParse` returns a discriminated union: `{ success: true, data }` or `{ success: false, error }`. This is the Result pattern. `error.issues` is a list with one entry per problem, each holding a `path` (where) and a `message` (what).

```ts
function toFieldErrors(error: z.ZodError): Record<string, string[]> {
  const out: Record<string, string[]> = {};
  for (const issue of error.issues) {
    const field = issue.path.join(".") || "(body)"; // empty path: whole object
    (out[field] ??= []).push(issue.message);        // create the list once, then add
  }
  return out;
}
```

*Why:* clients get a small, stable format that does not depend on the library's internals. For flat objects, Zod's built-in `z.flattenError()` returns `formErrors` and `fieldErrors`. [zod](https://zod.dev/error-formatting)

**Step C: parse, then check the facts.**

Status codes used here: `201` created, `400` bad request, `404` not found, `409` conflict with existing data.

```ts
type Project = { ownerId: string; titles: Set<string> };

const projects = new Map<string, Project>([ // stands in for a database
  ["3f2b8c1a-9d4e-4b7a-8c2f-1a5e6d7c8b90",
   { ownerId: "ana", titles: new Set(["Pay rent"]) }],
]);

type Reply =
| { status: 201; task: CreateTask }
| { status: 400; errors: Record<string, string[]> }
| { status: 404 | 409; message: string };

function createTask(body: unknown, callerId: string): Reply {
  const parsed = CreateTaskSchema.safeParse(body);       // 1. shape
  if (!parsed.success) {
    return { status: 400, errors: toFieldErrors(parsed.error) };
  }
  const task = parsed.data;                              // 2. use ONLY this

  const project = projects.get(task.projectId);          // 3. existence
  if (!project || project.ownerId !== callerId) {        // 4. ownership
    return { status: 404, message: "Project not found" };
  }
  if (project.titles.has(task.title)) {                  // 5. uniqueness
    return { status: 409, message: "Title already used" };
  }
  project.titles.add(task.title);
  return { status: 201, task };
}
```

*Why the same 404 for "missing" and "not yours":* a stranger cannot use your replies to discover which projects exist.

#### Trace

Let `id` be the project's ID and `good = { projectId: id, title: " Buy milk ", priority: "2", ownerId: "mallory" }`.

| Call, in order | Stops at | Reply |
| --- | --- | --- |
| `createTask(good, "ana")` | succeeds | `201`, title `"Buy milk"`, priority `2`, `ownerId` gone |
| `createTask(good, "ana")` again | uniqueness | `409` |
| `createTask(good, "ben")` | ownership | `404` |
| `createTask(null, "ana")` | shape | `400`, error under `(body)` |

The input in row 3 is **identical** in shape to row 1. No schema could tell them apart, because the difference is who is asking.

**Boundary with a real database.** Database calls are awaited, so two requests can interleave: both check "title free?", both see yes, both insert. Keep the friendly check, and also add a **unique constraint**, a database rule that refuses a second row with the same value (here, the pair of project and title).

#### Faded practice: rename a task

> [!question] Fill the five blanks  
> Requirements: reject any unexpected key, ignore spaces around the new title, derive the type, and never let a non-owner change anything.
>
> 
>
```ts
const RenameSchema = z./* 1 */({
  projectId: z.uuid(),
  oldTitle: z.string(),
  newTitle: z.string()./* 2 */().min(1).max(80),
});
type Rename = /* 3 */;

function renameTask(body: unknown, callerId: string) {
  const parsed = RenameSchema.safeParse(body);
  if (!parsed.success) {
    return { status: 400, errors: toFieldErrors(parsed.error) };
  }
  const { projectId, oldTitle, newTitle } = parsed.data;
  const project = projects.get(projectId);
  if (/* 4 */) return { status: 404, message: "Project not found" };
  if (!project.titles.has(oldTitle)) {
    return { status: 404, message: "Task not found" };
  }
  if (/* 5 */) return { status: 409, message: "Title already used" };
  project.titles.delete(oldTitle);
  project.titles.add(newTitle);
  return { status: 200, title: newTitle };
}
```

> [!check]- Answer & Why
>
> 1. `strictObject`: the requirement is to **reject** extras, and `z.object` would only strip them.
> 2. `trim`: it runs before `min(1)`, so all-space titles fail.
> 3. `z.infer<typeof RenameSchema>`: a schema is a value, so `typeof` moves to its type and `z.infer` extracts the output.
> 4. `!project || project.ownerId !== callerId`: existence and ownership are facts about stored data. The `!project` test also narrows away `undefined` for the lines below.
> 5. `project.titles.has(newTitle)`: uniqueness applies to the value being written, not the one being replaced.

#### Misconception repair

**Myth 1: "It passed the schema, so the request is allowed."**  
A schema here sees only the input. It can confirm that `projectId` looks like an ID, not that the project exists or belongs to the caller.

| Question | Answered by |
| --- | --- |
| Is it shaped correctly? | Schema |
| Does it exist? | Data lookup |
| May this caller touch it? | Ownership or permission check |
| Is it unique? | Lookup plus database constraint |

**Myth 2: "Unknown keys are always rejected."**  
`z.object` strips them without any error. That protection also disappears if you go back to the raw input:

```ts
if (parsed.success) save(body as CreateTask);  // WRONG: extras kept, nothing converted
if (parsed.success) save(parsed.data);         // RIGHT: the checked, rebuilt object
```

Here `save` stands for any code that stores data. The `as` silences the compiler and checks nothing.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does `z.infer<typeof S>` prevent drift between type and validator? Name one kind of mistake it cannot prevent.

> [!check]- Answer & Why  
> The type is computed **from** the schema, so there is no second copy to forget. Editing the schema changes the runtime check and the type together, and `tsc` then flags code that no longer fits.
>
> It cannot prevent a wrong rule (forgetting `.max()`), or a missing existence, ownership or uniqueness check. A faithful type of a weak schema is still weak.

> [!question] 2. Predict: rejected, stripped or changed?
>
> 
>
```ts
const Settings = z.object({
  displayName: z.string().trim().min(2),
  emailOptIn: z.coerce.boolean(),
  pageSize: z.coerce.number().int().min(10).max(100).default(20),
});
```
>
> A. `{ displayName: " Jo ", emailOptIn: "false", role: "admin" }`  
> B. `{ displayName: " J ", emailOptIn: false, pageSize: "50" }`  
> C. `{ displayName: "Jo", emailOptIn: null, pageSize: null }`

> [!check]- Answer & Why  
> **A succeeds:** `{ displayName: "Jo", emailOptIn: true, pageSize: 20 }`. The name is trimmed. `Boolean("false")` is `true` because any non-empty text converts to `true`. `pageSize` is absent, so the default applies. `role` is stripped.
>
> **B is rejected** on `displayName`: trimming leaves one character. The valid `pageSize` does not rescue it, and no partial `data` is returned.
>
> **C is rejected** on `pageSize`: the default replaces only `undefined`, not `null`. `Number(null)` is `0`, below the minimum. `emailOptIn` by itself would pass, as `false`.
>
> A is the dangerous case: the user said "false" and the program recorded consent. Use `z.boolean()` for JSON. For text input, use `z.stringbool()`, which reads `"false"` as `false`.

> [!question] 3. Build it unaided  
> Write a "book seats" operation from an empty file.
>
> - The body holds an event ID and 1 to 4 seats, sent as JSON. Unexpected keys are refused.
> - Each caller may book an event once, and seats must not run out.
> - Derive the type, return failures as values, and write one `node:test` test proving a client cannot book in someone else's name.
>
> Before coding, sort every rule into "schema" or "not schema".

> [!check]- Answer & Why  
> **Schema:** ID format, a whole number from 1 to 4, no extra keys. **Not schema:** event exists, not already booked, enough seats, and who is calling.
>
> 
>
> ```ts
> import * as z from "zod";
> import { test } from "node:test";
> import assert from "node:assert/strict";
>
> const BookSchema = z.strictObject({
>   eventId: z.uuid(),
>   seats: z.number().int().min(1).max(4), // JSON: no coercion
> });
> type Booking = z.infer<typeof BookSchema>;
>
> const id = "3f2b8c1a-9d4e-4b7a-8c2f-1a5e6d7c8b90";
> const events = new Map([[id, { seatsLeft: 5, bookedBy: new Set<string>() }]]);
>
> type BookReply =
| { status: 201; booking: Booking }
| { status: 400 | 404 | 409; message: string };
>
> function book(body: unknown, callerId: string): BookReply {
>   const parsed = BookSchema.safeParse(body);
>   if (!parsed.success) {
>     return { status: 400, message: z.prettifyError(parsed.error) };
>   }
>   const { eventId, seats } = parsed.data;
>   const event = events.get(eventId);
>   if (!event) return { status: 404, message: "Event not found" };
>   if (event.bookedBy.has(callerId)) {
>     return { status: 409, message: "Already booked" };
>   }
>   if (seats > event.seatsLeft) {
>     return { status: 409, message: "Not enough seats" };
>   }
>   event.seatsLeft -= seats;
>   event.bookedBy.add(callerId);
>   return { status: 201, booking: parsed.data };
> }
>
> test("a userId smuggled into the body is refused", () => {
>   const reply = book({ eventId: id, seats: 1, userId: "ana" }, "ben");
>   assert.equal(reply.status, 400);
> });
> ```
>
> The booking is recorded under `callerId`, which the client cannot set through the body. `z.prettifyError` turns the issues into readable text. With a real database, the seat count and the one-booking rule must also be enforced by the database, because awaited requests can interleave.

### Retention Anchors

**Core primitives**

| Primitive | Job |
| --- | --- |
| `z.object` / `z.strictObject` / `z.looseObject` | Strip / reject / keep unknown keys |
| `z.infer<typeof S>` | Output type from the schema value |
| `z.input<typeof S>` | Type of what may go in |
| `S.safeParse(x)` | Success or failure as a value (`S.parse` throws) |
| `error.issues` | Where and why, ready to map |

**Causal edges**

- One schema produces both the check and the type, so shape cannot drift between them.
- Output is rebuilt from declared keys, so `z.object` strips extras.
- Coercion runs JavaScript conversion first, so surprising values can pass.
- Protection applies to `parsed.data`, not to the original input.

**Boundary conditions**

- A valid shape is not proof of existence, permission or uniqueness.
- A check made before a write can be out of date by the time of the write. Database constraints close that gap for rules they can express.
- Coercion suits text input. It is risky for booleans and unnecessary for well-typed JSON.
- Library behavior can change between major and minor versions, so keep the lockfile and test the inputs you care about.
