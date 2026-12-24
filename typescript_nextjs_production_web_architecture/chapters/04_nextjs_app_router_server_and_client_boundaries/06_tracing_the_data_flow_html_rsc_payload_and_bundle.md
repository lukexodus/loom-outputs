## Tracing the Data Flow: HTML, RSC Payload, and Bundle

### Advance Organizer

**Goal.** For any page, you will be able to answer two questions: *what data reached the browser, and when?* Use this procedure whenever a page touches data that some users shouldn't see.

**What you already have**

- **ch04.it04:** streaming lets the server send a page in pieces, with Suspense fallbacks shown while slower pieces are still loading.
- **ch04.it05:** `'use client'` marks where browser code begins, and props crossing that line must be serializable (able to be turned into data and sent).
- **ch00.it09 and ch04.it01:** the person using the browser can read anything that reaches it, and server-rendered HTML becomes interactive through hydration.

**New words**

- **Network panel:** the tab in your browser's developer tools that lists every request and response.
- **Production build:** the optimized app made by `next build` and served by `next start`, as opposed to the development server.
- **Chunk:** one JavaScript file out of the pieces your app's code is split into. Together they are the **bundle**.
- **Prefetch:** fetching something before you ask for it, so that a later click feels fast.

**The idea first.** Data can reach the browser in three carriers. We need these first, because every trace is a search through them.

| Carrier | Plain meaning | What to look for |
| --- | --- | --- |
| **Initial HTML** | The document sent on a full page load | Visible page content, plus a copy of the RSC payload tucked inside `\<script\>` tags |
| **RSC payload** | React's data description of what Server Components rendered, plus props for Client Components | Inside the HTML on first load, or as its own response later |
| **JavaScript chunks** | Code | Client Component code, including text written into it |

Next.js documents that props are serialized into the payload, which sits inside the HTML on first load and is fetched during client-side navigation. [nextjs](https://nextjs.org/docs/app/getting-started/server-and-client-components)

You don't need to read the payload's format. That is a framework detail. You only need to find *which values are in it*.

---

> [!question] Entry Prediction  
> A server page loads full staff records, including `salary`, and passes them to this Client Component:
>
> 
>
```tsx
type Row = { id: number; name: string };
export function StaffList({ people }: { people: Row[] }) { /* shows only names */ }
```
>
> 1. Will TypeScript reject passing records that have an extra `salary` field?
> 2. You open the **Home** page and click nothing. Can the salary already be in your browser?
> 3. You then click the "Staff" link. Does the browser download a new HTML document?

> [!check]- Answer & Why
>
> 1. **No.** TypeScript checks structural compatibility: an object with `id`, `name` and more still fits `Row`. The type is also erased before the code runs, so it removes nothing.
> 2. **Yes**, in the app below. The link to Staff was on screen, so Next.js prefetched that page's payload.
> 3. **No.** In that run, the click sent no request at all, because the data had already arrived.

---

### Conceptual Why + Worked Example

#### Why data travels

A Server Component runs on the server, and its variables stay there. A Client Component also runs in the browser, so the browser needs its props. That gives three rules to test:

1. What a Server Component **renders** is sent.
2. What it **passes as a prop** to a Client Component is sent, whether or not it is displayed.
3. What is **written into client code** is sent as part of a chunk.

#### The app

The results below come from production builds I ran with Next.js 16.5.3 and React 19.3.1. A script driving a headless (no visible window) Chromium browser recorded the requests, which are the kind the Network panel lists.

We plant **marker values**: unusual strings and numbers that are easy to search for, such as `91337`.

```bash
npm i next@16.5.3 react@19.3.1 react-dom@19.3.1
npm i -D typescript @types/react @types/node
```

```ts
// lib/people.ts  (a stand-in for a database)
export type Person = { id: number; name: string; salary: number; payrollCode: string };

const people: Person[] = [
  { id: 1, name: "Ana Reyes", salary: 91337, payrollCode: "PAY-ANA-7Q" },
  { id: 2, name: "Ben Cruz", salary: 84211, payrollCode: "PAY-BEN-4K" },
];

export async function getPeople(): Promise<Person[]> {
  return people;
}
```

```tsx
// app/layout.tsx
import Link from "next/link";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link> <Link href="/staff">Staff</Link>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

```tsx
// app/page.tsx
export default function Home() {
  return <h1>Welcome to the office</h1>;
}
```

```tsx
// app/staff/page.tsx  (Server Component)
import { getPeople } from "../../lib/people";
import { StaffList } from "./StaffList";

export default async function StaffPage() {
  const people = await getPeople();           // full records, on the server
  return (
    <main>
      <h1>Staff directory</h1>
      <StaffList people={people} />           {/* everything crosses here */}
    </main>
  );
}
```

```tsx
// app/staff/StaffList.tsx
"use client";
import { useState } from "react";

type Row = { id: number; name: string };      // a type, gone at runtime
const HIDDEN_HINT = "HINT-IN-BUNDLE-55";      // written into client code

export function StaffList({ people }: { people: Row[] }) {
  const [query, setQuery] = useState("");
  const shown = people.filter((p) => p.name.includes(query));
  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      {query === "help" && <p>{HIDDEN_HINT}</p>}
      <ul>{shown.map((p) => <li key={p.id}>{p.name}</li>)}</ul>
    </>
  );
}
```

#### The flow you are about to observe

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js server
    Note over B,S: Full page load of Home
    B->>S: Request document /
    S-->>B: HTML with inline payload
    B->>S: Request JavaScript chunks
    S-->>B: Code
    Note over B: Staff link is on screen
    B->>S: Prefetch /staff (header rsc: 1)
    S-->>B: RSC payload with all StaffList props
    B->>S: Request StaffList chunk
    S-->>B: StaffList code
    Note over B: Click Staff: nothing new is requested
```

#### Step 1: Record the first load

Run `npx next build`, then `npx next start`. Open the Network panel, tick **Preserve log** (keeps the list across page loads) and **Disable cache**, then open `http://localhost:3000/`. Click "Staff" after the list settles.

| When | What was requested | Marker values inside |
| --- | --- | --- |
| Load Home | HTML document `/` | none |
| Load Home | JavaScript chunks | none |
| Load Home | Payload fetches for `/` | none |
| Load Home | Payload fetches for `/staff` | **`91337`, `PAY-ANA-7Q`**, names |
| Load Home | StaffList chunk | **`HINT-IN-BUNDLE-55`** |
| Click Staff | **nothing** | — |

To recognize a payload request, click it and read its headers. It carries the request header `rsc: 1`, its response type is `text/x-component`, and its address contains `?_rsc=`. The prefetches also carried `next-router-prefetch: 1`.

**Why the click was silent:** Next.js prefetches automatically in production, so the browser already held what it needed. [nextjs](https://nextjs.org/docs/app/guides/prefetching?ck_subscriber_id=2020659820)

#### Step 2: Search instead of scrolling

In the Network panel, press Ctrl+F on Windows or Linux, or Command+F on macOS, and search for `91337`. Search for the bare value, not `salary: 91337`, because punctuation around it may be written differently in the payload. [developer.chrome.com](https://developer.chrome.com/docs/devtools/network/reference?hl=en)

#### Step 3: Full-load the Staff page

Refresh on `/staff`. Now compare what you *see* with what *arrived*:

| Value | Visible on screen | In the HTML document | In JavaScript chunks |
| --- | --- | --- | --- |
| `Ana Reyes` | yes | yes | no |
| `91337` | no | **yes** (inside a `\<script\>`) | no |
| `PAY-ANA-7Q` | no | **yes** | no |
| `HINT-IN-BUNDLE-55` | only after typing `help` | no | **yes** |

Typing `help` sent **zero requests**. The hint was in the browser all along.

#### Step 4: Fix it, then make navigation visible

```tsx
// app/staff/page.tsx: replace the component body
const people = await getPeople();
const rows = people.map((p) => ({ id: p.id, name: p.name }));  // new, smaller objects
// ...
<StaffList people={rows} />
```

```tsx
// app/layout.tsx: for observation only, not a security fix
<Link href="/staff" prefetch={false}>Staff</Link>
```

`map` builds objects that really have only two properties. A type describes a value; `map` changes which value you send.

Rebuild and repeat. This time the click produced:

- One payload fetch for `/staff`, containing `Ana Reyes` but **not** `91337`.
- One JavaScript chunk for `StaffList`.
- **No HTML document.**

On later navigations, Client Components render in the browser without server-made HTML. React uses the new payload to update the page you already have. [nextjs](https://nextjs.org/docs/13/app/building-your-application/rendering/client-components)

| Misconception | What the trace showed |
| --- | --- |
| "Each navigation downloads a new HTML page." | A `<Link>` navigation used a payload and code, or nothing new if prefetched. |
| "If it isn't on screen, it never left the server." | Salary and payroll code arrived without ever being displayed. |

> [!question] Checkpoint  
> In your own words: why did `type Row` fail to protect `salary`, while `map` succeeded?

> [!check]- Answer & Why  
> `type Row` only limits which properties the *code* may use, and it is erased before running. The objects passed still contained `salary`. `map` creates different objects that never had it. The full records still exist on the server, but they are not passed or rendered.

---

### Faded Example

**Same procedure, new data.** A bookshop shows titles and prices. `cost` and `supplier` are private.

```tsx
// app/books/BookTable.tsx
"use client";
type BookRow = { id: number; title: string; price: number };

export function BookTable({ books }: { books: BookRow[] }) {
  return <ul>{books.map((b) => <li key={b.id}>{b.title}: {b.price}</li>)}</ul>;
}
```

```tsx
// app/books/page.tsx
import { BookTable } from "./BookTable";

const books = [
  { id: 1, title: "Dune", price: 550, cost: 31907, supplier: "SUPPLIER-KITE" },
];

export default function BooksPage() {
  // BLANK 2
  return <BookTable books={books} />;   // change this line too
}
```

> [!question] Fill the three blanks
>
> 1. Which two values will you search for to detect a leak?
> 2. Write the line that builds safe rows, and the corrected `return`.
> 3. Before and after the fix, is `31907` in (a) the visible list, (b) the HTML document, (c) a JavaScript chunk?

> [!check]- Answer & Why
>
> 1. `31907` and `SUPPLIER-KITE`. They are distinctive and belong only to private fields.
> 2. 
>
   ```tsx
   const rows = books.map((b) => ({ id: b.id, title: b.title, price: b.price }));
   return <BookTable books={rows} />;
   ```
> 3. |  | Visible list | HTML document | JavaScript chunk |
| --- | --- | --- | --- |
| Before | no | **yes** | no |
| After | no | no | no |
>
> **Why:** before the fix, the whole object is a prop, so it goes into the payload inside the HTML. It never appears in a chunk, because the array is written in a server file, not in client code.

---

### Boundary Conditions & Failure Modes

#### Development mode gives a different answer

I ran the *fixed* staff page with its records coming from a `fetch` call. Under `next dev`, `91337` **still reached the browser**, over a WebSocket (a connection that stays open so both sides can send messages). The production build sent it nowhere I checked.

One developer tool's documentation explains that server fetch results show up through React's development debug information. So do your leak trace on a production build, and don't treat a development server that others can reach as private. To look at these messages, use the Network panel's **WS** filter. [github](https://github.com/kyoung-jnn/nextjs-developer-tools)

#### Where the simple procedure can mislead you

| Situation | Why it misleads | What to do |
| --- | --- | --- |
| A click shows no request | The data may have been prefetched earlier | Record from the first load |
| You inspect the Elements panel | It shows the current page structure, not each response as it arrived | Search the Network responses |
| You use a plain `<a href>` | It causes a full page navigation, so you *do* get a new document | Check which kind of link you have |
| Client code calls `fetch` later | That data arrives in its own response | Trace those responses too |
| A search finds nothing | It only covers that string, in what you recorded | Search several markers and exercise every control [nextjs](https://nextjs.org/docs/app/guides/prefetching) |

Prefetch behavior also depends on the route and its settings. These test routes were built ahead of time, so trace your own app instead of assuming the same request list.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Predict first. Then, if you like, build it and verify.
>
> 
>
```tsx
// app/orders/page.tsx
import { Collapse } from "./Collapse";
import { OrderList } from "./OrderList";

const orders = [
  { id: 1, item: "Desk", open: true, phone: "PHONE-OPEN-111" },
  { id: 2, item: "Lamp", open: false, phone: "PHONE-CLOSED-222" },
];
const showAudit = false;

export default function OrdersPage() {
  return (
    <main>
      <OrderList orders={orders} />
      <Collapse><p>MARGIN-NOTE-333</p></Collapse>
      {showAudit && <p>AUDIT-NOTE-444</p>}
    </main>
  );
}
```
>
> 
>
```tsx
// app/orders/OrderList.tsx
"use client";
type Order = { id: number; item: string; open: boolean; phone: string };

export function OrderList({ orders }: { orders: Order[] }) {
  const visible = orders.filter((o) => o.open);
  return (
    <>
      {visible.length === 0 && <p>EMPTY-MESSAGE-555</p>}
      <ul>{visible.map((o) => <li key={o.id}>{o.item}</li>)}</ul>
    </>
  );
}
```
>
> 
>
```tsx
// app/orders/Collapse.tsx
"use client";
import { useState } from "react";

export function Collapse({ children }: { children: React.ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setOpen(!open)}>Details</button>
      {open && children}
    </div>
  );
}
```
>
> For `Desk`, `Lamp`, `PHONE-CLOSED-222`, `MARGIN-NOTE-333`, `AUDIT-NOTE-444` and `EMPTY-MESSAGE-555`, state whether each is (a) on screen at first, (b) in the HTML document, (c) in a JavaScript chunk. Then: what request does clicking **Details** send?

> [!check]- Answer & Why
>
| Value | On screen | HTML document | Chunk | Why |
| --- | --- | --- | --- | --- |
| `Desk` | yes | yes | no | Displayed, and part of a prop |
| `Lamp` | no | **yes** | no | Filtering happens after the prop arrives |
| `PHONE-CLOSED-222` | no | **yes** | no | The whole order object is a prop |
| `MARGIN-NOTE-333` | no | **yes** | no | The server rendered the children before `Collapse` chose whether to show them |
| `AUDIT-NOTE-444` | no | no | no | The condition was decided on the server, so nothing was rendered |
| `EMPTY-MESSAGE-555` | no | no | **yes** | It is written into client code |
>
> Clicking **Details** sends **no request**, because the content is already in the browser.
>
> The key contrast: a condition evaluated **on the server** can keep content from being sent. A condition evaluated **in the browser** only controls what is shown.

> [!question] Transfer: two claims to judge
>
> 1. A shop passes `validCoupons` to a Client Component, which checks the typed code in the browser. A teammate says, "The codes are safe because we never display them."
> 2. Another teammate says, "I clicked the Payroll link and no request appeared, so no payroll data was sent."

> [!check]- Answer & Why
>
> 1. **False.** The list is a Client Component prop, so it is sent in the payload. Writing the list directly into the client file would only move it into a chunk. A sound design has the browser send the typed code to the server, which checks it and returns only the outcome.
> 2. **Not established.** The payload may have been prefetched before the click. Start recording before the first full load, then search every response for a marker value.

---

### Retention Anchors

**Decision triggers**

- You are passing an object across `'use client'`: ask, "Would I be willing to show this user every field?"
- You are writing a literal value in a client file: assume the user can read it.
- You are checking for leaks: use a production build, start recording before loading, and search for marker values.

**Invariants**

- Visible on screen is a *subset* of what reached the browser.
- Props to Client Components are sent, whether displayed or not.
- Types do not remove data. Code that builds a smaller value does.

**Error traps**

- "No request on click" does not mean "no data."
- Hiding, filtering or collapsing in the browser is presentation, not protection.
- A development-mode trace is not a production trace.

**The procedure in one line:** plant markers → build for production → record from the first load → navigate and use every control → search documents, payloads and chunks → explain each hit using *rendered*, *passed as a prop*, or *written in client code*.
