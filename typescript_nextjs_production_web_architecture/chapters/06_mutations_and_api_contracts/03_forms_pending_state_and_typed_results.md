## Forms, Pending State, and Typed Results

### Advance Organizer

**Goal:** build a form whose every outcome you can predict before clicking: submitting, rejected input, success, and crash.

**Refresher on prerequisites:**

- A **Server Action** (a `'use server'` function) is a public HTTP POST endpoint, so every argument is untrusted.
- A form submission delivers named fields, readable as `FormData`.
- List **keys** tell React which item is which between renders.
- A **discriminated union** is a set of object shapes told apart by one shared field, such as `status`.
- **`error.tsx`** catches unexpected exceptions. Expected outcomes are ordinary results.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| Form action with `useActionState` | A function the form runs on submit, whose latest return value React keeps as state |
| Pending and optimistic UI | What you show while waiting: "working on it" (pending) or "here is the likely result" (optimistic) |
| Expected errors as return values | Foreseeable rejections come back as data, not as `throw` |

**Use this procedure** when a user submits data that the server may accept or reject.

---

> [!question] Entry Prediction  
> A user types `hr!` as an office code and submits. The app runs in production. What do they see, and what happens to their typing?
>
> 
>
```tsx
// actions.ts
"use server";
export async function registerOffice(formData: FormData) {
  const code = formData.get("code");
  if (typeof code !== "string" || !/^[A-Z]{2,6}$/.test(code)) {
    throw new Error("Code must be 2 to 6 capital letters");
  }
  // ...insert the row
}

// page.tsx: <form action={registerOffice}> ... </form>
```

> [!check]- Answer & Why  
> The nearest `error.tsx` replaces that part of the page. The form is gone, and so is what the user typed.
>
> The helpful message does not reach them either: in production, Next.js withholds server error messages from the browser so that internal details do not leak.
>
> **Why:** `throw` means "this code cannot continue." A mistyped code is not that. It is a normal answer the server should *return*.

---

### Conceptual Why + Worked Example

#### The hook

```ts
const [state, formAction, isPending] = useActionState(action, initialState);
```

| Piece | What it holds |
| --- | --- |
| `state` | `initialState` at first, then whatever `action` last returned |
| `formAction` | The function you give to `<form action={...}>` |
| `isPending` | `true` while a submitted action is unfinished |
| `action` | Your function, called as `action(previousState, formData)` |

The hook returns exactly these three values. The extra first parameter is the usual stumbling point: `FormData` arrives **second**. [react](https://react.dev/reference/react/useActionState.md)

#### The round trip

```mermaid
sequenceDiagram
    participant U as User
    participant F as Form in browser
    participant S as Server Action
    participant D as Postgres
    U->>F: Submit
    F->>F: isPending becomes true
    F->>S: POST with FormData
    alt Input fails the schema
        S-->>F: return status invalid
    else Code already exists
        S->>D: INSERT
        D-->>S: unique violation
        S-->>F: return status code_taken
    else Row accepted
        S->>D: INSERT
        D-->>S: new row
        S-->>F: return status saved
    else Unexpected failure
        S--xF: throw
        F->>F: error.tsx replaces the segment
    end
    F->>U: Returned result renders, isPending false
```

The final arrow applies to the three returned results. A throw goes to the error boundary instead.

#### Step 1: List every outcome as a type

```ts
// app/offices/state.ts
export type Office = { id: number; code: string; name: string };
export type OfficeValues = { code: string; name: string };

export type RegisterState =
| { status: "idle" }                       // nothing submitted yet
| { status: "invalid"; values: OfficeValues;
      fieldErrors: { code?: string[]; name?: string[] } }
| { status: "code_taken"; values: OfficeValues }
| { status: "saved"; office: Office };
```

**Why first:** the union is the list of screens you must draw. Each variant carries only the data that screen needs, so "saved with field errors" cannot be written.

#### Step 2: Let the data layer name the expected failure

```ts
// app/offices/data.ts
import "server-only";
import { z } from "zod";
import { pool } from "@/lib/db";
import type { Office } from "./state";

const OfficeRow = z.object({ id: z.number(), code: z.string(), name: z.string() });

type InsertResult =
| { ok: true; office: Office }
| { ok: false; reason: "code_taken" };

export async function insertOffice(code: string, name: string): Promise<InsertResult> {
  try {
    const { rows } = await pool.query(
      "INSERT INTO offices (code, name) VALUES ($1, $2) RETURNING id, code, name",
      [code, name],
    );
    return { ok: true, office: OfficeRow.parse(rows[0]) };
  } catch (err: unknown) {
    // 23505 is Postgres's code for a broken UNIQUE rule
    if (typeof err === "object" && err !== null && "code" in err && err.code === "23505") {
      return { ok: false, reason: "code_taken" };
    }
    throw err; // anything else is unexpected: do not disguise it
  }
}
```

**Why `catch` is narrow:** a taken code is foreseeable. A dead database is not, and reporting it as "code taken" would be a lie.

#### Step 3: Parse, act, return

```ts
// app/offices/actions.ts
"use server";
import { z } from "zod";
import { insertOffice } from "./data";
import type { RegisterState } from "./state";

const Input = z.object({
  code: z.string().trim().regex(/^[A-Z]{2,6}$/, "Use 2 to 6 capital letters"),
  name: z.string().trim().min(3, "Name is too short").max(80, "Name is too long"),
});

function text(formData: FormData, key: string): string {
  const value = formData.get(key);
  return typeof value === "string" ? value : "";
}

export async function registerOffice(
  _previous: RegisterState, // sent by the client, so never trust it
  formData: FormData,
): Promise<RegisterState> {
  const values = { code: text(formData, "code"), name: text(formData, "name") };
  const parsed = Input.safeParse(values);

  if (!parsed.success) {
    return { status: "invalid", values,
             fieldErrors: z.flattenError(parsed.error).fieldErrors };
  }

  const result = await insertOffice(parsed.data.code, parsed.data.name);
  if (!result.ok) return { status: "code_taken", values };

  return { status: "saved", office: result.office };
}
```

A real app also checks here **who** is allowed to register an office. A later chapter covers identity.

**Why `values` travels back:** when you use a form's `action`, React resets the form automatically after submission. A returned validation error still counts as a finished submission. Feeding the typed text back through `defaultValue` means the reset preserves it. [react](https://react.dev/reference/react/useActionState.md)

#### Step 4: Render every variant

```tsx
// app/offices/office-form.tsx
"use client";
import { useActionState } from "react";
import { registerOffice } from "./actions";
import type { RegisterState } from "./state";

const initialState: RegisterState = { status: "idle" };

function banner(state: RegisterState): string | null {
  switch (state.status) {
    case "idle":
    case "invalid":
      return null;
    case "code_taken":
      return `Code ${state.values.code} is already registered.`;
    case "saved":
      return `Saved ${state.office.name}.`;
    default: {
      const unreachable: never = state; // tsc fails if a variant is missed
      return unreachable;
    }
  }
}

export function OfficeForm() {
  const [state, formAction, isPending] = useActionState(registerOffice, initialState);

  const kept =
    state.status === "invalid" || state.status === "code_taken"
      ? state.values
      : { code: "", name: "" };
  const errors = state.status === "invalid" ? state.fieldErrors : {};

  return (
    <form action={formAction}>
      <label>Code <input name="code" defaultValue={kept.code} /></label>
      {errors.code && <p>{errors.code[0]}</p>}

      <label>Name <input name="name" defaultValue={kept.name} /></label>
      {errors.name && <p>{errors.name[0]}</p>}

      <button disabled={isPending}>{isPending ? "Saving…" : "Register"}</button>
      <p role="status">{isPending ? "" : banner(state)}</p>
    </form>
  );
}
```

`role="status"` asks screen readers to announce the message when it changes.

#### Trace the four paths

| Moment | `isPending` | `state.status` | User sees |
| --- | --- | --- | --- |
| First load | `false` | `idle` | Empty form |
| Just after submit | `true` | **still the previous one** | "Saving…" |
| Bad input returns | `false` | `invalid` | Field messages, typing preserved |
| Good input returns | `false` | `saved` | Success line, empty fields |
| Action throws | n/a | n/a | `error.tsx`, form removed |

Row two matters: `state` does not clear itself when you resubmit. That is why the banner is hidden while pending.

The division of labor: return known errors as state, and let unknown ones throw to the error boundary. [react](https://react.dev/reference/react/useActionState.md)

---

#### Misconception check: "A disabled button prevents duplicate writes"

It does not. `disabled` changes one button on one screen. The server can still receive the same intent twice:

- The same form is open in two tabs.
- A click lands before the page's JavaScript is running.
- The save succeeds, the response is lost, and the user tries again.
- Someone sends the POST directly, without your page.

**Rule:** pending UI is courtesy to the user. Any rule about what may be written must be enforced on the server or in the database. Techniques aimed specifically at repeated requests come in a later unit.

---

#### Optimistic UI: show a guess, then reconcile

`useOptimistic(confirmed)` returns a temporary copy of `confirmed` and a setter. You call the setter inside the form action. When the action finishes, the guess is dropped and React shows whatever the confirmed value is **now**.

```mermaid
flowchart TD
    A[Confirmed list] --> B[Submit]
    B --> C[Screen shows confirmed list plus guess]
    C --> D{Server answer}
    D -->|saved| E[Real row joins confirmed list]
    D -->|rejected| F[Confirmed list unchanged]
    D -->|throw| G[Error boundary]
    E --> H[Guess dropped, row remains]
    F --> I[Guess dropped, row disappears, show reason]
```

Worked example: adding a remark to a document. Here `addRemark(formData)` is a Server Action that parses the input and returns this:

```ts
type Remark = { id: number; text: string };
type AddResult =
| { ok: true; remark: Remark }
| { ok: false; draft: string; message: string };
```

```tsx
"use client";
import { useActionState, useOptimistic } from "react";
import { addRemark } from "./actions";

type View = { remarks: Remark[]; draft: string; error: string | null };
type Shown = Remark & { sending?: boolean };

// Runs in the browser: calls the server, then updates the CONFIRMED view.
async function save(prev: View, formData: FormData): Promise<View> {
  const result = await addRemark(formData);
  return result.ok
    ? { remarks: [...prev.remarks, result.remark], draft: "", error: null }
    : { remarks: prev.remarks, draft: result.draft, error: result.message };
}

export function Remarks({ initial }: { initial: Remark[] }) {
  const [view, dispatch, isPending] = useActionState(save, {
    remarks: initial, draft: "", error: null,
  });

  const [shown, addGuess] = useOptimistic(
    view.remarks,
    (current: Shown[], text: string): Shown[] => [
      ...current,
      { id: -(current.length + 1), text, sending: true }, // negative: temporary key
    ],
  );

  function formAction(formData: FormData) {
    const text = formData.get("text");
    if (typeof text === "string" && text.trim()) addGuess(text.trim()); // 1. guess
    dispatch(formData);                                                 // 2. ask
  }

  return (
    <>
      <ul>
        {shown.map((r) => (
          <li key={r.id}>{r.text}{r.sending && " (sending…)"}</li>
        ))}
      </ul>
      <form action={formAction}>
        <input name="text" defaultValue={view.draft} />
        <button disabled={isPending}>Add</button>
      </form>
      {!isPending && view.error && <p role="status">{view.error}</p>}
    </>
  );
}
```

**Why it reconciles without undo code:** you never edit `view.remarks` with a guess. On success the real row, with its real `id`, is added. On rejection nothing is added, so the guess simply vanishes.

---

### Faded Example

Rename a document. Fill blanks ① to ⑤. `updateTitle` returns `false` when no row has that `id`.

```ts
// state.ts
export type RenameResult =
| { status: "saved"; title: string }
| { status: "invalid"; draft: string; message: string }
| { status: "not_found" };

// actions.ts  ("use server")
const Input = z.object({
  id: z.coerce.number().int().positive(),
  title: z.string().trim().min(1).max(120),
});

export async function renameDocument(formData: FormData): Promise<RenameResult> {
  const raw = formData.get("title");
  const draft = typeof raw === "string" ? raw : "";
  const parsed = Input.safeParse({ id: formData.get("id"), title: draft });
  if (!parsed.success) return /* ① */;

  const found = await updateTitle(parsed.data.id, parsed.data.title);
  if (!found) return /* ② */;
  return { status: "saved", title: parsed.data.title };
}
```

```tsx
// rename-form.tsx  ("use client")
type View = { title: string; result: RenameResult | null };

async function save(prev: View, formData: FormData): Promise<View> {
  const result = await renameDocument(formData);
  return { title: /* ③ */, result };
}

export function RenameForm({ id, title }: { id: number; title: string }) {
  const [view, dispatch, isPending] = useActionState(save, { title, result: null });
  const [shownTitle, showTitle] = useOptimistic(view.title);

  function formAction(formData: FormData) {
    const next = formData.get("title");
    if (typeof next === "string") /* ④ */;
    dispatch(formData);
  }

  return (
    <form action={formAction}>
      <h2>{shownTitle}</h2>
      <input type="hidden" name="id" value={id} />
      <input name="title" defaultValue={/* ⑤ */} />
      <button disabled={isPending}>Rename</button>
      {!isPending && view.result?.status === "invalid" && <p>{view.result.message}</p>}
      {!isPending && view.result?.status === "not_found" && <p>Document no longer exists.</p>}
    </form>
  );
}
```

> [!question] Fill ① to ⑤, then predict: what does the heading show if the server returns `not_found`?

> [!check]- Answer & Why
>
> 1. `{ status: "invalid", draft, message: "Enter 1 to 120 characters" }`. It returns the raw draft so the user can fix it instead of retyping.
> 2. `{ status: "not_found" }`. A document deleted by someone else is foreseeable, so it is a result, not a throw.
> 3. `result.status === "saved" ? result.title : prev.title`. Only the server's confirmation may change the confirmed title.
> 4. `showTitle(next)`. This is the guess, made inside the form action.
> 5. `view.result?.status === "invalid" ? view.result.draft : view.title`. After the automatic reset, the input shows the rejected draft or else the confirmed title.
>
> **On `not_found`:** the heading briefly shows the new title, then returns to the old one, and the message appears. Nothing was renamed, so the screen must not keep claiming it was.
>
> **Also note:** the hidden `id` can be edited by anyone. The schema checks its shape, not whether this person may rename that document.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Several dispatches from one hook | They queue and run one at a time | For parallel work, use separate components, each with its own hook |
| One queued action throws | The remaining queued ones are cancelled | Return expected failures |
| Calling `formAction` from your own click handler | Pending state does not track correctly | Wrap the call in `startTransition`, React's marker for an action update. A form `action` prop does this for you |
| `initial` prop changes later | After the first dispatch, the hook ignores the initial value | Give the component a `key` if it must start over |
| Exporting `initialState` from a `'use server'` file | Fails: such files export only async functions | Keep constants and types elsewhere |
| Returning a class instance or a whole database row | It may not serialize, or it may expose private columns | Return plain, hand-picked fields |
| Connection drops mid-save | The call fails, but the row **may** have been written | Do not tell the user it failed for certain. Ask them to check current data [react](https://react.dev/reference/react/useActionState.md) |

**Where the `previousState` argument bites:** when a Server Action is passed straight to the hook, the browser sends the previous state along with the request. Never read prices, permissions, or ownership from it.

**When not to be optimistic:**

- The result is often rejected.
- A false "done" would cause real harm, such as a payment or an official approval.
- The browser cannot reasonably guess the result, such as a server-assigned reference number.

In these cases show pending UI only.

**Browser checks:** attributes like `required` give faster feedback, but anyone can bypass them. They never replace the schema.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Room reservation  
> Without looking above, build a form with `room` (like `R01`) and `day` (a date). The `bookings` table has `UNIQUE (room, day)`. Assume `insertBooking(room, day)` returns `false` when the slot is taken and throws on anything else.
>
> Write:
>
> 1. The state union.
> 2. The Server Action.
> 3. The client form with pending text and preserved input after rejection.
>
> Then predict the screen for: a bad room code, a free slot, a taken slot, and a stopped database.

> [!check]- Answer & Why
>
> 
>
> ```ts
> // state.ts
> type Values = { room: string; day: string };
> export type BookState =
| { status: "idle" }
| { status: "invalid"; values: Values }
| { status: "slot_taken"; values: Values }
| { status: "booked"; values: Values };
>
> // actions.ts
> "use server";
> const Input = z.object({ room: z.string().regex(/^R\d{2}$/), day: z.iso.date() });
>
> export async function bookRoom(_prev: BookState, fd: FormData): Promise<BookState> {
>   const room = fd.get("room");
>   const day = fd.get("day");
>   const values = {
>     room: typeof room === "string" ? room : "",
>     day: typeof day === "string" ? day : "",
>   };
>   const parsed = Input.safeParse(values);
>   if (!parsed.success) return { status: "invalid", values };
>
>   const ok = await insertBooking(parsed.data.room, parsed.data.day);
>   return ok ? { status: "booked", values } : { status: "slot_taken", values };
> }
```



```tsx
"use client";
const start: BookState = { status: "idle" };

export function BookForm() {
  const [state, formAction, isPending] = useActionState(bookRoom, start);
  const keep = state.status === "invalid" || state.status === "slot_taken";

  return (
    <form action={formAction}>
      <input name="room" aria-label="Room" defaultValue={keep ? state.values.room : ""} />
      <input name="day" type="date" aria-label="Day" defaultValue={keep ? state.values.day : ""} />
      <button disabled={isPending}>{isPending ? "Booking…" : "Book"}</button>
      <p role="status">
        {isPending ? "" :
         state.status === "invalid" ? "Check the room code and date." :
         state.status === "slot_taken" ? "That slot is taken." :
         state.status === "booked" ? `Booked ${state.values.room}.` : ""}
      </p>
    </form>
  );
}
```
>
| Case | Screen | Why |
| --- | --- | --- |
| Bad room code | Message, input kept | Returned `invalid` |
| Free slot | Confirmation, fields cleared | Returned `booked`, reset to empty defaults |
| Taken slot | "That slot is taken", input kept | Returned `slot_taken` |
| Database stopped | `error.tsx` | Unexpected throw |
>
> A conditional chain is used here for brevity. A `switch` with a `never` check is stronger, because the compiler then reports any variant you forget.

> [!question] Transfer: Releasing an official document  
> A "Release" button changes a document from `draft` to `released`, and this cannot be undone. A colleague shows "Released ✓" optimistically and disables the button, saying this makes a double release impossible.
>
> 1. What is wrong with each claim?
> 2. What should the screen show while waiting?
> 3. How should the server write the change?
> 4. The connection drops before the answer arrives. What may you tell the user?

> [!check]- Answer & Why
>
> 1. "Released ✓" is a **guess** shown as fact. Someone may act on it before the server rejects the request. The disabled button affects only this screen, not another tab, another user, or a direct POST.
> 2. Pending text such as "Releasing…". No success mark until the server confirms.
> 3. Make the condition part of the write, so the database decides atomically:
>
>    
>
   ```sql
   UPDATE documents SET status = 'released'
   WHERE id = $1 AND status = 'draft'
   RETURNING id;
   ```
>
>    No returned row means it was not a draft or does not exist. Return that as an expected result and never report a fresh release.
> 4. Only that the outcome is **unknown**. The update may have committed before the connection dropped. Show the current status from the database before offering another attempt.

---

### Retention Anchors

**Decision triggers**

| When you notice… | Do this |
| --- | --- |
| "The user could reasonably cause this" | Return a union variant |
| "This should never happen" | Let it throw to `error.tsx` |
| The user waits with no feedback | Use `isPending` |
| Success is very likely and a wrong guess is harmless | Consider `useOptimistic` |
| A rejected form loses its input | Return the values and set `defaultValue` |

**Invariants**

- Every outcome is either a `status` you render or an exception you did not expect.
- The action's signature with the hook is `(previousState, formData)`.
- Arguments from the browser are untrusted, including previous state.
- Optimistic UI is a guess. The server's answer is the record.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Validation failures should be thrown" | Throwing removes the form and hides the reason |
| "Disabled button means one write" | It only discourages a second click |
| `action(formData)` with the hook | `formData` is the second parameter |
| Catching every error as "invalid input" | Catch only what you can name, and rethrow the rest |
| Writing guesses into confirmed state | Keep the guess in `useOptimistic` |

**One-line recall:** *name the outcomes, return the expected ones, throw the rest, and treat every optimistic pixel as unconfirmed.*
