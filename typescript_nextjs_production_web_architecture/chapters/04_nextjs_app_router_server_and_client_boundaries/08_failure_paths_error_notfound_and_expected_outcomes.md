## Failure Paths: error, not-found, and Expected Outcomes

### Advance Organizer

**Goal.** Given any failure in a page, you will predict **which file renders** and **what detail reaches the browser**, then wire up those files.

**Refreshers**

- **Suspense and streaming:** the server can send part of a page first and the rest later.
- **`'use client'`:** marks where code starts being shipped to the browser. Props crossing from server to client must be serializable (convertible to data that can be sent).
- **`throw`:** stops the current function and travels up to the nearest handler.

**Three terms**

- An **error boundary** is a React component that acts like a `catch` for the components *inside* it while React is rendering them (working out what goes on screen).
- **Fallback UI** is what the boundary shows in place of the broken part.
- A **production build** is what real users get (`npm run build`, then `npm start`). The development server (`npm run dev`) shows extra debugging detail.

**When this applies:** every page that loads something that might be absent, unavailable, or broken.

**Version assumed:** Next.js 16.3 or later. The recovery prop `retry` became stable in 16.3.0; 16.2 had it as `unstable_retry`. Check yours with `npx next --version`. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/error)

### Entry Prediction

> [!question] Predict before reading on  
> Your app has `app/projects/layout.tsx` and `app/projects/error.tsx`. There is also an `app/global-error.tsx`, and no `app/error.tsx`.
>
> 1. The **layout** in `projects` throws `new Error("db password is hunter2")` while rendering on the server. Which file's UI appears?
> 2. In production, does the browser receive the word `hunter2`?
> 3. A button's click handler throws. Which boundary shows its fallback?

> [!check]- Answer & Why
>
> 1. **`global-error.tsx`.** `projects/error.tsx` sits *inside* `projects/layout.tsx`, so it cannot catch its own parent. The error keeps travelling up.
> 2. **No.** For errors from Server Components, production sends a generic message and an identifier.
> 3. **None.** A click handler runs after rendering has finished, so no boundary is watching it.

### Conceptual Why + Worked Example

#### Start with the concrete requirements

A project page receives an id from the URL. Five different things can happen:

| Visit | What is true | What the user should see |
| --- | --- | --- |
| `/projects/p1` | Project exists | The project |
| `/projects/p2` | Project was archived | "Archived on …" |
| `/projects/nope` | No such project | A "not found" screen |
| `/projects/p3` | Our stored record is damaged | A safe failure screen |
| `/projects/boom` | The data store is unreachable | A safe failure screen |

The first three are **expected outcomes**: normal behavior that you can name in advance and design a screen for. The last two are **unexpected exceptions**: a bug or a broken dependency.

| Situation | How code expresses it | Who draws the screen |
| --- | --- | --- |
| Expected, and the thing exists | Return a value | Your page |
| Expected, and the thing is absent | Call `notFound()` | `not-found.tsx` |
| Unexpected | `throw` | `error.tsx` |

**Why not throw for everything?** A thrown server error loses its message on the way to the production browser. The browser gets a rebuilt, generic error, so your custom error class or extra fields cannot be relied on there. An "archived" result thrown as an error would be indistinguishable from a crash. A returned value keeps its meaning, and TypeScript can check that you handled it.

#### The files

```text
app/
  layout.tsx            (already exists)
  global-error.tsx      last line of defense
  not-found.tsx         URLs that match no route
  projects/
    layout.tsx
    error.tsx           unexpected failures below projects/layout
    [id]/
      page.tsx
      not-found.tsx     "no such project"
lib/
  projects.ts
```

#### Step 1: the data function separates the two kinds

```ts
// lib/projects.ts
import "server-only"; // a browser-side import of this file fails the build

type Project = { id: string; name: string; archivedOn: string | null };

export type LoadResult =
| { kind: "ok"; project: Project }
| { kind: "archived"; archivedOn: string }
| { kind: "missing" };

// A Map is a built-in lookup table. It stands in for a database.
// Values are unknown because stored data is not trusted until parsed.
const store = new Map<string, unknown>([
  ["p1", { id: "p1", name: "Apollo", archivedOn: null }],
  ["p2", { id: "p2", name: "Gemini", archivedOn: "2026-03-01" }],
  ["p3", { id: "p3", name: 42, archivedOn: null }], // damaged
]);

function parseProject(raw: unknown): Project | null {
  if (typeof raw !== "object" || raw === null) return null;
  if (!("id" in raw) || !("name" in raw) || !("archivedOn" in raw)) return null;
  const { id, name, archivedOn } = raw;
  if (typeof id !== "string" || typeof name !== "string") return null;
  if (typeof archivedOn !== "string" && archivedOn !== null) return null;
  return { id, name, archivedOn };
}

export async function loadProject(id: string): Promise<LoadResult> {
  if (id === "boom") {
    // Simulated outage with a sensitive message
    throw new Error("connect failed: password=hunter2");
  }
  const raw = store.get(id);
  if (raw === undefined) return { kind: "missing" }; // expected

  const project = parseProject(raw);
  if (project === null) throw new Error(`Damaged record: ${id}`); // unexpected

  if (project.archivedOn !== null) {
    return { kind: "archived", archivedOn: project.archivedOn }; // expected
  }
  return { kind: "ok", project };
}
```

Notice that a parse failure **throws** here. Bad input typed by a user is expected. Bad data in *your own* store means something is broken.

#### Step 2: the page handles every expected case

```tsx
// app/projects/[id]/page.tsx
import { notFound } from "next/navigation";
import { loadProject } from "@/lib/projects"; // @/ means the project root

export default async function ProjectPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const result = await loadProject(id); // no try/catch: let bugs travel up

  switch (result.kind) {
    case "missing":
      notFound(); // return type is never, so execution stops here
    case "archived":
      return <p>Archived on {result.archivedOn}.</p>;
    case "ok":
      return <h2>{result.project.name}</h2>;
    default: {
      const unhandled: never = result; // compile error if a kind is added
      return unhandled;
    }
  }
}
```

`notFound()` works by throwing a special signal that Next.js recognizes. It ends rendering of that route segment and shows the nearest not-found UI instead. You do not write `return` before it. [nextjs](https://nextjs.org/docs/app/api-reference/functions/not-found)

#### Step 3: the two special screens

```tsx
// app/projects/[id]/not-found.tsx
import Link from "next/link"; // Next.js's link component

export default function ProjectNotFound() {
  // This component receives no props
  return (
    <>
      <h2>No such project</h2>
      <Link href="/">Go home</Link>
    </>
  );
}
```

```tsx
// app/projects/error.tsx
"use client"; // required: boundaries must be Client Components

import { useEffect } from "react";

function digestOf(error: unknown): string | undefined {
  if (typeof error === "object" && error !== null && "digest" in error) {
    return typeof error.digest === "string" ? error.digest : undefined;
  }
  return undefined;
}

export default function ProjectsError({
  error,
  retry,
}: {
  error: unknown; // anything can be thrown, so narrow before use
  retry: () => void;
}) {
  const digest = digestOf(error);

  useEffect(() => {
    console.error(error); // this prints in the BROWSER console
  }, [error]);

  return (
    <>
      <h2>We could not load this.</h2>
      {digest !== undefined && <p>Support code: {digest}</p>}
      <button onClick={() => retry()}>Try again</button>
    </>
  );
}
```

Why each choice:

- **No `error.message` on screen.** Server Component errors arrive with a generic message, but Client Component errors keep their original one, which may hold details users should not see. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/error)
- **Show the `digest`.** It is a short generated code. A user can report it, and you match it against the server logs. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/error)
- **`retry`, not `reset`.** `retry()` re-fetches and re-renders what is inside the boundary. The older `reset()` only clears the error state without fetching again, so it cannot recover from a failed server load. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/error)

#### Step 4: the outer safety nets

```tsx
// app/global-error.tsx
"use client";

export default function GlobalError({ retry }: { retry: () => void }) {
  return (
    <html lang="en">
      <body>
        <h2>Something went wrong.</h2>
        <button onClick={() => retry()}>Try again</button>
      </body>
    </html>
  );
}
```

It needs its own `<html>` and `<body>` because it replaces the root layout when it is active. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/error)

```tsx
// app/not-found.tsx
export default function RootNotFound() {
  return <h2>This page does not exist.</h2>;
}
```

```tsx
// app/projects/layout.tsx
import type { ReactNode } from "react";

export default function ProjectsLayout({ children }: { children: ReactNode }) {
  return (
    <section>
      <h1>Projects</h1>
      {children}
    </section>
  );
}
```

#### The picture: what wraps what

```mermaid
flowchart TD
  G["global-error.tsx (boundary)"] --> RL["app/layout.tsx"]
  RL --> PL["projects/layout.tsx"]
  PL --> E["projects/error.tsx (boundary)"]
  E --> NF["projects/[id]/not-found.tsx (catches notFound)"]
  NF --> P["projects/[id]/page.tsx"]
  P -. "throw new Error: goes up to" .-> E
  P -. "notFound(): goes up to" .-> NF
  PL -. "layout throws: skips E, goes up to" .-> G
```

Solid arrows mean "wraps". Dotted arrows show where a failure lands. The rule: **a failure goes to the nearest matching boundary above the code that failed.** An `error.tsx` does not wrap the `layout.tsx` or `template.tsx` of its own segment (a template is a layout-like wrapper). [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/error)

#### Run the experiment

> [!question] Predict, then run  
> Visit `/projects/boom` under `npm run dev`, then under `npm run build` followed by `npm start`. In each, open the browser console and the Network tab (the developer-tools list of requests and responses). Where does `hunter2` appear?

> [!check]- Answer & Why
>
> - **Development:** the browser can see `hunter2`, in the error overlay and console. The original message is forwarded to help you debug. Close the overlay to see your fallback.
> - **Production:** the browser shows your fallback and a support code, with no `hunter2` in the console or responses. The server terminal shows the full message with the matching digest.
>
> A test done only in development therefore tells you nothing about what users receive.

### Faded Example

An invoice page. Fill in blanks **A** to **E**.

```tsx
// app/invoices/[id]/page.tsx  (imports omitted)
// loadInvoice returns:
//   { kind: "ok"; totalCents: number } | { kind: "draft" } | { kind: "missing" }
// and THROWS if the billing service is down.
export default async function InvoicePage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const result = await loadInvoice(id);

  switch (result.kind) {
    case "missing":
      /* A */
    case "draft":
      /* B */
    case "ok":
      return (
        <>
          <p>{result.totalCents} cents</p>
          <SaveButton id={id} />
        </>
      );
  }
}
```

```tsx
// app/invoices/[id]/error.tsx
/* C: first line */

export default function InvoiceError({ retry }: { /* D */ }) {
  return <button onClick={() => retry()}>Try again</button>;
}
```

```tsx
// app/invoices/[id]/save-button.tsx
"use client";
import { useState } from "react";
import { saveReceipt } from "./save-receipt"; // may throw synchronously

export function SaveButton({ id }: { id: string }) {
  const [failed, setFailed] = useState(false);

  function handleClick() {
    /* E: call saveReceipt(id) so a failure shows a message */
  }

  return (
    <>
      <button onClick={handleClick}>Save receipt</button>
      {failed && <p role="alert">Could not save. Try again.</p>}
    </>
  );
}
```

> [!question] Complete A to E  
> For each blank, say which failure or outcome it handles.

> [!check]- Answer & Why  
> **A** `notFound();` The invoice is absent, which is expected and has its own screen.
>
> **B** `return <p>This invoice is still a draft.</p>;` A draft exists and is normal, so it is neither a 404 nor a crash.
>
> **C** `"use client";` Boundaries must be Client Components.
>
> **D** `retry: () => void` The `error` prop also arrives, but a component may leave unused props out of its type and destructuring.
>
> **E**
>
> 
>
```tsx
setFailed(false);
try {
  saveReceipt(id);
} catch (reason: unknown) {
  console.error(reason);
  setFailed(true);
}
```
>
> `error.tsx` never sees an ordinary click-handler error, so the handler must catch it and turn it into state. Resetting `failed` first clears the old message on a new attempt.
>
> There is no `try/catch` in the page: a billing outage should reach `error.tsx`.

### Boundary Conditions & Failure Modes

#### What `error.tsx` does not catch

| Failure | Why | What to do |
| --- | --- | --- |
| Ordinary `throw` in an event handler | Runs outside rendering | `try/catch` and state |
| Throw inside `setTimeout` or a later promise callback | Also outside rendering | Catch there |
| Same-segment `layout.tsx` | The layout is outside the boundary | Boundary in the parent folder |
| Root layout | Above every `error.tsx` | `global-error.tsx` |
| `notFound()` | A separate signal | `not-found.tsx` |
| Anything you caught and did not rethrow | It stopped travelling | Catch only what you can handle |

One exception to the first row: React has a tool called `startTransition` for running updates in the background, and unhandled errors inside it do reach the nearest boundary. [nextjs](https://nextjs.org/docs/app/getting-started/error-handling.md)

To hand a handler's error to the boundary on purpose, save it in state and `throw` it during the next render.

#### Trap 1: `try/catch` swallows `notFound()`

```ts
try {
  const result = await loadProject(id);
  if (result.kind === "missing") notFound(); // throws a signal...
} catch {
  return <p>Something went wrong.</p>;       // ...caught right here
}
```

The not-found screen never appears. Keep `notFound()` outside `try` blocks.

#### Trap 2: redaction only covers errors that travel as errors

Production hides the message of a thrown server error. It does **not** inspect text you render or return yourself. If a Server Component catches an error and renders `<p>{reason.message}</p>`, that message is ordinary page text, and `hunter2` reaches the browser.

#### Trap 3: a not-found screen does not guarantee status 404

Before streaming starts, Next.js returns 404. After it starts, the status stays 200 while the not-found UI still renders. A `loading.tsx` or `<Suspense>` above the lookup can send the first bytes early, and the status cannot change after that. Next.js adds a noindex tag, which asks search engines not to list the page. If the real 404 status matters, do the existence check before anything streams. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)[nextjs](https://nextjs.org/docs/app/api-reference/functions/not-found)

#### Trap 4: retry is not a repair

`retry()` helps with a brief outage. The damaged record `p3` will fail every time until someone fixes the data.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: build `/reports/[slug]`  
> Without looking back, write a fake `loadReport(slug)` and all the files needed for this specification:
>
> 1. Unknown slug: a report-specific not-found screen.
> 2. Report still being generated: a message on the page.
> 3. Monthly quota used up: a different message on the page.
> 4. Service returns malformed data or is unreachable: a fallback with a support code and a retry button.
> 5. A "Copy link" button using `navigator.clipboard.writeText(url)`, a browser function that returns a promise and can fail. Show failure next to the button.
>
> Before running, write a table predicting the screen and browser-visible detail for each case. Then check with a production build.

> [!check]- Answer & Why  
> **Shape of the data function**
>
> 
>
> ```ts
> type ReportResult =
| { kind: "ready"; title: string }
| { kind: "generating" }
| { kind: "quota-exceeded" }
| { kind: "missing" };
> // Outage or malformed data: throw. Do not add a union member for it here.
```

**Files:** in `app/reports/[slug]/`, create `page.tsx`, `not-found.tsx`, `error.tsx`, and `copy-button.tsx`.

**Page:** await `params`, call the loader, and `switch` on `kind` with a `never` check. Only `missing` calls `notFound()`.

**Boundary:** starts with `"use client"`, types `error` as `unknown`, narrows to read `digest`, calls `retry`, and does not print `message`.

**Button**



```tsx
"use client";
import { useState } from "react";

export function CopyButton({ url }: { url: string }) {
  const [failed, setFailed] = useState(false);

  async function handleClick() {
    setFailed(false);
    try {
      await navigator.clipboard.writeText(url);
    } catch {
      setFailed(true);
    }
  }

  return (
    <>
      <button onClick={handleClick}>Copy link</button>
      {failed && <p role="alert">Could not copy.</p>}
    </>
  );
}
```
>
> The `await` must be inside `try`. Without it, a rejected promise would skip the `catch`.
>
> **Predictions:** cases 2 and 3 render your own text. Case 1 renders not-found, with status 404 if nothing streamed first. Case 4 renders the fallback, and only generic detail plus the digest reaches the browser. Case 5 leaves the page intact.

> [!question] Transfer: review a teammate's change  
> To "make errors friendlier", a teammate adds a `loading.tsx` to `projects/[id]/` and wraps the whole page body, including the `notFound()` call, in:
>
> 
>
```tsx
catch (reason) {
  return <p>Failed: {reason instanceof Error ? reason.message : "unknown"}</p>;
}
```
>
> (`instanceof Error` checks that the value was built as an `Error`.) The `catch` is now what every failure hits. Name what breaks for `/projects/nope` and `/projects/boom`, then describe the fix.

> [!check]- Answer & Why  
> **`/projects/nope`:** `notFound()` is caught, so the user sees a "Failed:" line instead of the not-found screen. The status is 200.
>
> **`/projects/boom`:** `hunter2` is sent to the production browser, because the message is now rendered text and no redaction applies. `error.tsx` never runs, so there is no retry button and no support code. Unless the `catch` logs it, the server has no record either.
>
> **Fix:** remove the `try/catch`. Return values handle expected cases, `notFound()` handles absence, and the boundary handles the rest.
>
> **The `loading.tsx`:** it may stay as a design choice, but after removing the `catch`, `/projects/nope` still returns 200 rather than 404, because streaming starts before the lookup finishes. Remove it if the status matters.

### Retention Anchors

**Decision triggers**

- "Can I name this outcome and design a screen for it?" **Return a value.**
- "The requested thing does not exist." **`notFound()`.**
- "This should not happen." **`throw`.**
- "It happens on a click or a timer." **Catch it there and set state.**

**Invariants**

- A boundary protects what is **inside** it, never the layout around it.
- Thrown server errors reach production browsers as generic text plus a digest.
- Text you render or return is sent exactly as you wrote it.

**Error traps**

- "`error.tsx` catches everything." It does not catch ordinary handler errors, its own segment's layout, or `notFound()`.
- "I saw the message in the browser, so users will too" (or the reverse). Check with a production build.
- "Not-found means status 404." Not once streaming has begun.

**Next:** so far your code has checked the shape of stored data after reading it. The next unit has Postgres enforce rules on the data as it is saved.
