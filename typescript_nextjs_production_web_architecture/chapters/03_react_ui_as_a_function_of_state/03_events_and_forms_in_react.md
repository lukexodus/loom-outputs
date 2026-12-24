## Events and Forms in React

### Advance Organizer

**Goal.** By the end, you can predict when each handler runs and what a form's data contains, then build a form from a blank file that checks its input against a schema.

**You already have:**

- **State snapshots:** each render sees its own fixed copy of state, and calling a setter queues a new render.
- **Schema-first contracts:** you describe valid data once as a schema, check unknown input against it, and take the TypeScript type from it.
- **Browser events and forms:** some events have a **default action**, which is what the browser does on its own. For a form, that is sending an HTTP request and loading the response.

**Use this procedure when** something must happen because a user did something, such as clicking, typing or submitting.

| Term | Plain meaning |
| --- | --- |
| Event | The browser's record that something happened, such as a click |
| Handler | A function you hand over, to be run when that event happens |
| `FormData` | A built-in browser object holding the name and value pairs from a form |
| Payload | The data being sent or handed on |

**Set up a place to experiment.** Vite is a small tool that serves your TypeScript and React files to the browser.

```bash
npm create vite@latest form-lab -- --template react-ts
cd form-lab
npm install
npm install zod
npm run dev
```

Edit `src/App.tsx`, and keep the browser's Console open (right-click the page, choose Inspect, then Console). `npm run dev` does **not** check types. Run `npm run build` for that. The examples here were checked with React 19.3, Zod 4.6 and TypeScript 7.1.

> [!question] Entry Prediction
>
> 
>
```tsx
function save(label: string) {
  console.log("saved", label);
}

export default function App() {
  return (
    <>
      <button onClick={save("A")}>A</button>
      <button onClick={() => save("B")}>B</button>
    </>
  );
}
```
>
> Using `npm run dev`, what is printed (1) when the page appears, (2) when you click A, and (3) when you click B?

> [!check]- Answer & Why
>
> 1. `saved A` appears **before any click**, twice in this setup. `save("A")` is a call, so it runs while `App` renders. It appears twice because the project uses `StrictMode`, a development-only checking mode that calls your component an extra time.
> 2. Clicking A prints **nothing**. `save` returned nothing (`undefined`), so that is all button A was given as its handler.
> 3. Clicking B prints `saved B`. The arrow function was stored during render and runs on the click.
>
> `npm run build` rejects the A line with `Type 'void' is not assignable to type 'MouseEventHandler<HTMLButtonElement> | undefined'`. The dev server still runs it because types are erased.

---

### Conceptual Why + Worked Example

#### Idea 1: Pass the handler; don't call it

JSX creates element objects, and each prop is a value stored in that object. Whatever sits inside `{...}` is worked out **during render**.

| You write | What happens during render | What `onClick` holds | What a click does |
| --- | --- | --- | --- |
| `onClick={save}` | Looks up `save` | The function `save` | Runs `save(event)` |
| `onClick={() => save("B")}` | Creates a new arrow function | That arrow | Runs the arrow, which calls `save("B")` |
| `onClick={save("A")}` | **Calls `save` now** | Its return value | Nothing here, because it returned `undefined` |

So `onClick={save()}` does **not** register `save` as the handler. It runs `save` and registers the result.

The first row has a catch: React passes the event object as the first argument. Pass `save` directly only if its parameter expects an event. To send your own value, wrap the call in an arrow.

The arrow is also a closure. It reads the state snapshot of the render that created it.

#### Idea 2: Decide who holds each input's current text

```mermaid
flowchart TB
  subgraph C["Controlled: React state holds the text"]
    direction LR
    A1["User types"] --> A2["onChange runs"] --> A3["setName queues a render"] --> A4["Input shows value={name}"]
  end
  subgraph U["Uncontrolled: the input element holds the text"]
    direction LR
    B1["User types"] --> B2["DOM input stores it"] --> B3["Your code reads it on submit"]
  end
```

```tsx
// Controlled: state decides what the box shows
<input name="displayName" value={name} onChange={(e) => setName(e.target.value)} />

// Uncontrolled: the box keeps its own text; defaultValue only sets the start
<input name="seats" type="number" defaultValue="1" />
```

`e.target` is the element the event came from, and `.value` is its current text.

You do **not** need a state variable for every input. Ask when you need the value:

| Need | Choose |
| --- | --- |
| Use it *while the user types* (character counter, live preview, disabling a button) | Controlled |
| Use it *only on submit* | Uncontrolled |

Checkboxes follow the same split, but use `checked` and `defaultChecked` for their ticked state.

#### Idea 3: On submit, ask the form for everything

`new FormData(formElement)` collects what the form would have sent. The `name` attribute becomes the entry's name.

| Control | Entry in `FormData` |
| --- | --- |
| Text box containing `Ada` | `"Ada"` |
| Empty text box | `""` |
| Number box showing 3 | `"3"`, a **string** |
| Ticked checkbox with no `value` | `"on"` |
| Ticked checkbox with `value="halal"` | `"halal"` |
| Unticked checkbox | **No entry** |
| Control with no `name`, or a disabled one | **No entry** |

`formData.get("x")` returns a string, a `File` (from a file picker) or `null`. TypeScript cannot know what the user entered, so treat the collected data as untrusted and parse it.

#### The procedure for building from blank

1. Write the schema.
2. Write the inputs, giving each a `name` that matches a schema property.
3. Add state only for values needed before submit, plus errors and results.
4. In the submit handler: stop the default action, collect, parse, then branch on success or failure.

```mermaid
flowchart LR
  F["Form controls"] --> D["FormData: strings and files"] --> O["Plain object: unknown"] --> P{"safeParse"}
  P -->|success| V["Typed Invite value"]
  P -->|failure| E["Error state, then messages on screen"]
```

#### Worked example: invite a teammate

Create `src/invite-schema.ts`:

```ts
import { z } from "zod";

export const InviteSchema = z.object({
  displayName: z
    .string()
    .trim() // remove outer spaces BEFORE checking length
    .min(1, "Enter a name")
    .max(30, "Use 30 characters or fewer"),
  email: z.email("Enter a valid email address"),
  seats: z.coerce // coerce: convert "3" to 3, then check it
    .number()
    .int("Use a whole number")
    .min(1, "Choose at least 1 seat")
    .max(5, "Choose at most 5 seats"),
  canBill: z
    .literal("on") // the only string accepted
    .optional() // an unticked box sends nothing
    .transform((value) => value === "on"), // turn it into true or false
});

export type Invite = z.infer<typeof InviteSchema>;
```

Replace `src/App.tsx`:

```tsx
import { useState } from "react";
import type { ChangeEvent, SubmitEvent } from "react";
import { z } from "zod";
import { InviteSchema, type Invite } from "./invite-schema";

// For each Invite property: an optional list of messages
type FieldErrors = { [Field in keyof Invite]?: string[] };

export default function App() {
  const [name, setName] = useState(""); // needed while typing
  const [errors, setErrors] = useState<FieldErrors>({});
  const [summary, setSummary] = useState("");

  function handleNameChange(event: ChangeEvent<HTMLInputElement>) {
    setName(event.target.value);
  }

  function handleSubmit(event: SubmitEvent<HTMLFormElement>) {
    event.preventDefault(); // 1
    const formData = new FormData(event.currentTarget); // 2
    const raw: unknown = Object.fromEntries(formData); // 3
    const result = InviteSchema.safeParse(raw); // 4

    if (!result.success) {
      setErrors(z.flattenError(result.error).fieldErrors); // 5
      setSummary("");
      return;
    }

    setErrors({}); // 6
    setSummary(JSON.stringify(result.data));
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label>
        Name
        <input name="displayName" value={name} onChange={handleNameChange} />
      </label>
      <p>{name.length}/30</p>
      <p>{errors.displayName?.[0]}</p>

      <label>
        Email
        <input name="email" type="email" />
      </label>
      <p>{errors.email?.[0]}</p>

      <label>
        Seats
        <input name="seats" type="number" defaultValue="1" />
      </label>
      <p>{errors.seats?.[0]}</p>

      <label>
        <input name="canBill" type="checkbox" />
        Can manage billing
      </label>

      <button type="submit">Send invite</button>
      <output>{summary}</output>
    </form>
  );
}
```

**Why each numbered step works**

| Step | Reason |
| --- | --- |
| 1. `preventDefault()` | Stops the browser from sending the form and loading a new page |
| 2. `currentTarget` | The element whose handler is running, here the `<form>` |
| 3. `fromEntries` | Turns name and value pairs into an object shaped for the schema |
| 4. `safeParse` | Returns success or failure as a value, so bad input needs no `throw` |
| 5. `flattenError` | Groups messages by property name; `?.[0]` shows the first, if any |
| 6. Clear errors | Old messages would otherwise stay in state and on screen |

Two further details:

- `noValidate` turns off the browser's built-in blocking pop-ups, so your schema's messages are the ones shown.
- Import the event types from `react`. The browser has its own `SubmitEvent` type, which is a different one. Older tutorials use `FormEvent`; @types/react 19.2.10 marks it as deprecated, and React's `SubmitEvent` type only exists from that version on. "Deprecated" means still present but not meant for new code. [github](https://github.com/vercel/next.js/pull/99821)

**Trace two submissions**

| What the user did | Collected data | Outcome |
| --- | --- | --- |
| Clicked Send with everything untouched | `displayName: ""`, `email: ""`, `seats: "1"` | Name and email messages appear |
| Typed `" Ada "`, then `ada@example.com`, set 3 seats, left the box unticked | `displayName: " Ada "`, `email: "ada@example.com"`, `seats: "3"` | `{"displayName":"Ada","email":"ada@example.com","seats":3,"canBill":false}` |

In the second row, the parsed result differs from the raw data: spaces are gone, `seats` is a number, and the missing checkbox became `false`. The counter still shows `6/30`, because it counts the untrimmed state.

---

### Faded Example

Complete the six blanks in this feedback form.

```tsx
import { useState } from "react";
import type { ChangeEvent, SubmitEvent } from "react";
import { z } from "zod";

const FeedbackSchema = z.object({
  rating: z.enum(["good", "okay", "bad"], "Choose a rating"),
  message: z.string().trim().min(5, "Write at least 5 characters"),
  anonymous: z.literal("on").optional().transform((v) => v === "on"),
});

export default function Feedback() {
  const [message, setMessage] = useState("");
  const [status, setStatus] = useState("");

  function handleChange(event: ChangeEvent<HTMLTextAreaElement>) {
    setMessage(event.target.value);
  }

  function handleSubmit(event: SubmitEvent<HTMLFormElement>) {
    /* ① */;
    const formData = new FormData(/* ② */);
    const result = FeedbackSchema.safeParse(/* ③ */);
    setStatus(
      result.success ? JSON.stringify(result.data) : result.error.issues[0].message,
    );
  }

  return (
    <form onSubmit={/* ④ */} noValidate>
      <select /* ⑤ */ defaultValue="">
        <option value="">Pick one</option>
        <option value="good">Good</option>
        <option value="okay">Okay</option>
        <option value="bad">Bad</option>
      </select>
      <textarea name="message" value={message} /* ⑥ */ />
      <p>{message.length} characters</p>
      <label>
        <input type="checkbox" name="anonymous" /> Send anonymously
      </label>
      <button type="submit">Send</button>
      <p>{status}</p>
    </form>
  );
}
```

> [!question] Fill and predict  
> Fill ① to ⑥. Then predict the status text if the user picks Good, types `Great app`, leaves the box unticked and clicks Send.

> [!check]- Answer & Why
>
> 1. `event.preventDefault()`: without it, the browser loads a new page and your status is lost.
> 2. `event.currentTarget`: `FormData` needs the form element, not the event.
> 3. `Object.fromEntries(formData)`: the schema expects an object with named properties.
> 4. `handleSubmit`: pass the function. Writing `handleSubmit()` would call it during render, with no event.
> 5. `name="rating"`: without a name, the choice never reaches `FormData`.
> 6. `onChange={handleChange}`: without it, the controlled box is stuck at `""`.
>
> Status text: `{"rating":"good","message":"Great app","anonymous":false}`. The unticked box sends no entry, and the schema turns that absence into `false`.

---

### Boundary Conditions & Failure Modes

#### Browser validation is feedback, not security

```mermaid
flowchart LR
  U["Your form, with schema check"] -->|HTTP request| S["Server: must parse again"]
  X["Any other program"] -->|HTTP request, your check never runs| S
  S --> DB["Stored data"]
```

The code above runs on the user's machine, where the user controls it. Someone can change it, or send an HTTP request without opening your page at all. A browser check helps honest users fix mistakes quickly. Only a check on the server can **enforce** a rule. A shared schema is useful because the server can reuse it.

This form sends nothing to a server yet; it stops at a parsed value.

#### Where the procedure breaks

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Too many re-renders` | `onClick={setCount(count + 1)}` updates state during every render | `onClick={() => setCount(count + 1)}` |
| Cannot type in a box | `value` without `onChange` | Add `onChange`, or use `defaultValue` |
| Warning about an uncontrolled input becoming controlled | `useState()` started the value as `undefined` | `useState("")` |
| Only one of several ticked boxes arrives | `fromEntries` keeps the last entry for a repeated name | `formData.getAll(name)` |
| A blank number becomes `0` | `z.coerce.number()` converts `""` to `0` | Set a suitable minimum, or handle blank before converting |
| A Cancel button submits the form | A `<button>` in a form defaults to `type="submit"` | `type="button"` |
| `event.currentTarget` is `null` after `await` | It is only set while the handler is first being run | Save `const form = event.currentTarget` before the `await` |

TypeScript does not warn about that last one, so it shows up only when the code runs. Also, an `await` lets the user click again before the first submit finishes. Disabling the button helps the user, but it does not guarantee the server receives only one request.

#### Two differences to watch for

- React's `onChange` on a text box runs on **each edit**. The browser's own `change` event usually waits until the user leaves the box.
- You may see `<form action={someFunction}>` in other React code. It is not a drop-in swap for `onSubmit`: after that function succeeds, React resets the form's uncontrolled fields. This unit uses `onSubmit`. [react](https://react.dev/reference/react-dom/components/form?utm_source=chatgpt.com)

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: book a table  
> Starting from a blank file, without copying the examples, build a booking form:
>
> - **Guest name:** required after trimming, at most 40 characters.
> - **Party size:** a whole number from 1 to 8, starting at 2.
> - **Dietary needs:** any number of `vegetarian`, `halal` and `nut-free` checkboxes, all with `name="diet"`.
> - **Notes:** at most 100 characters, with a live "characters left" counter.
> - Show per-field errors. On success, show the parsed object.
>
> Before running it, predict the result for: name `Mia`, size 2, vegetarian and nut-free ticked, notes `Window`.
>
> **You pass if** `npm run build` succeeds, your prediction matches, and clearing the size box produces an error.

> [!check]- Answer & Why
>
> 
>
```tsx
import { useState } from "react";
import type { ChangeEvent, SubmitEvent } from "react";
import { z } from "zod";

const BookingSchema = z.object({
  guest: z.string().trim().min(1, "Enter your name").max(40, "Use 40 characters or fewer"),
  partySize: z.coerce.number().int("Use a whole number").min(1, "At least 1 guest").max(8, "At most 8 guests"),
  diet: z.array(z.enum(["vegetarian", "halal", "nut-free"])),
  notes: z.string().max(100, "Keep notes to 100 characters"),
});

type Booking = z.infer<typeof BookingSchema>;
type BookingErrors = { [Field in keyof Booking]?: string[] };

export default function BookingForm() {
  const [notes, setNotes] = useState("");
  const [errors, setErrors] = useState<BookingErrors>({});
  const [summary, setSummary] = useState("");

  function handleNotesChange(event: ChangeEvent<HTMLTextAreaElement>) {
    setNotes(event.target.value);
  }

  function handleSubmit(event: SubmitEvent<HTMLFormElement>) {
    event.preventDefault();
    const formData = new FormData(event.currentTarget);
    const result = BookingSchema.safeParse({
      ...Object.fromEntries(formData),
      diet: formData.getAll("diet"), // replaces the single-value entry
    });
    if (!result.success) {
      setErrors(z.flattenError(result.error).fieldErrors);
      setSummary("");
      return;
    }
    setErrors({});
    setSummary(JSON.stringify(result.data));
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label>Name <input name="guest" /></label>
      <p>{errors.guest?.[0]}</p>
      <label>Party size <input name="partySize" type="number" defaultValue="2" /></label>
      <p>{errors.partySize?.[0]}</p>
      <label><input type="checkbox" name="diet" value="vegetarian" /> Vegetarian</label>
      <label><input type="checkbox" name="diet" value="halal" /> Halal</label>
      <label><input type="checkbox" name="diet" value="nut-free" /> Nut-free</label>
      <p>{errors.diet?.[0]}</p>
      <label>Notes <textarea name="notes" value={notes} onChange={handleNotesChange} /></label>
      <p>{100 - notes.length} characters left</p>
      <p>{errors.notes?.[0]}</p>
      <button type="submit">Book</button>
      <output>{summary}</output>
    </form>
  );
}
```
>
> Result: `{"guest":"Mia","partySize":2,"diet":["vegetarian","nut-free"],"notes":"Window"}`
>
> - `getAll` is essential. It returns every ticked value, or `[]` when none are ticked.
> - A cleared size box sends `""`, which becomes `0` and fails the minimum.
> - Only `notes` needs controlled state, because only it is used while the user types.

> [!question] Transfer: a new situation
>
> 
>
```tsx
import { useState } from "react";
import type { SubmitEvent } from "react";

export default function Search() {
  const [count, setCount] = useState(0);

  function log(tag: string) {
    console.log(tag, count);
  }

  function handleSubmit(event: SubmitEvent<HTMLFormElement>) {
    event.preventDefault();
    const formData = new FormData(event.currentTarget);
    console.log("q is", formData.get("q"));
    log("submit");
    setCount(count + 1);
    log("after");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="q" defaultValue="tea" disabled={count > 0} />
      <button type="button" onClick={() => log("peek")}>Peek</button>
      <button onClick={() => log("go")}>Go</button>
    </form>
  );
}
```
>
> The user clicks **Peek**, then **Go**, then **Go** again. Write every console line in order.

> [!check]- Answer & Why
>
| Action | Printed |
| --- | --- |
| Peek | `peek 0` |
| First Go | `go 0`, `q is tea`, `submit 0`, `after 0` |
| Second Go | `go 1`, `q is null`, `submit 1`, `after 1` |
>
> - Peek has `type="button"`, so it does not submit.
> - Go has no `type`, so it submits. Its click handler runs first, then the form's submit handler.
> - `after 0` still shows 0 because the handler reads one render's snapshot. `setCount` queues a render and leaves the current `count` unchanged.
> - On the second click, the box is disabled, so it has no `FormData` entry and `get` returns `null`.

---

### Retention Anchors

**Decision triggers**

- "Something should happen when the user does X": pass a function to the `on...` prop.
- "I need this value while they type": control the input.
- "I need it only on submit": give it a `name` and read `FormData`.
- "Several controls share a name": use `getAll`.

**Invariants (always true)**

- Expressions in JSX braces are evaluated during render. A handler's body runs when something calls it.
- `FormData` values are strings or files, never numbers or booleans.
- A browser check gives feedback. The server must enforce the rules.

**Common traps**

- `onClick={save()}` calls `save` now.
- One state variable per input is not required.
- A missing `name` means missing data.
- An unticked checkbox is absent, not `false`.

**Rebuild it from memory:** schema → named inputs → `preventDefault` → `FormData` → `safeParse` → show errors or use the typed value.
