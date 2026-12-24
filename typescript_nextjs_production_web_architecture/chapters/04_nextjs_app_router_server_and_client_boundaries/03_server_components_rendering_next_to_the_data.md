## Server Components: Rendering Next to the Data

### Advance Organizer

**Where you are:** Chapter 4, unit 32 of 69. You already know *when* HTML can be produced (ch04.it01) and *which file* makes which URL (ch04.it02). This unit asks a new question: **on which computer program does each line of a component run?**

**Two refreshers**

- **File routing (ch04.it02):** `app/books/page.tsx` answers the URL `/books`, and a folder named `[id]` captures part of the URL, delivered as `params`, which you must `await`.
- **async/await (ch00.it08):** `await` pauses one function until a Promise settles, while other work carries on.

**Reconnect with ch03.it01:** a component is a function that returns *element objects*, which are plain descriptions of UI. So someone has to call that function. Who does, and where?

**The problem solved.** You could load a book list from the browser, as follows.

| Step | Fetch in the browser with an effect | Server Component |
| --- | --- | --- |
| 1 | Download the component's JavaScript | Server calls the component |
| 2 | Render an empty list | Component reads the data directly |
| 3 | An effect requests an API you had to build | Component returns elements with the data in them |
| 4 | Store the JSON in state and render again | Browser receives the finished result |

**Words used here**

| Term | Meaning in this unit |
| --- | --- |
| **Server** | The Node.js process started by `npm run dev` or `npm run start`. It is a *role*: during development it runs on your own laptop. |
| **Render** | React calls your component function to get its elements. |
| **JavaScript bundle** | The code files the browser downloads and runs. |
| **Hook** | A React function whose name starts with `use`, such as `useState`. |

**Setup (do this first).** Since Next.js 16.4, new projects get `cacheComponents: true` and `partialPrefetching: true` in `next.config.ts`. For this unit, **delete both lines**. With Cache Components on, a data read like ours needs an extra wrapper that the next unit teaches. Then run `npm install zod`. File paths below assume `app/` sits at the project root, with no `src/` folder. [nowaterprogramming](https://nowaterprogramming.com/blog/nextjs-16-4-measured)

> [!question] Entry Prediction  
> This is `app/books/page.tsx`. `loadBooks()` reads a file that holds each book's `title` and a private `supplierEmail`.
>
> 
>
```tsx
export default async function BooksPage() {
  console.log("A: BooksPage starts");
  const books = await loadBooks();
  return <ul>{books.map((b) => <li key={b.id}>{b.title}</li>)}</ul>;
}
```
>
> You run `npm run dev` and open `/books`. Commit to answers:
>
> 1. Which program runs line `A`: the server or the browser?
> 2. Which of these reach the browser: the `BooksPage` function, the titles, the supplier emails?

> [!check]- Answer & Why
>
> 1. **The server.** The message appears in the terminal. In development, React may also copy it into the browser console with a `Server` label. The copy does not mean the line ran there.
> 2. **The titles only.** The server calls the function and sends what it *returned*. The function stays behind. The emails were read but never returned, so they are not part of the output.
>
> If you guessed "browser", you were using the model from the React chapter, where your components ran in the browser. In the App Router, that is no longer the default.

---

### Concrete-to-Abstract Model

#### The grounded case

**The data**, in `data/books.json`:

```json
[
  { "id": "b1", "title": "Dune", "copies": 3, "supplierEmail": "orders@example.com" },
  { "id": "b2", "title": "Emma", "copies": 0, "supplierEmail": "orders@example.com" }
]
```

**The loader**, in `lib/books.ts`:

```ts
import { readFile } from "node:fs/promises";
import path from "node:path";
import { z } from "zod";

const BookSchema = z.object({
  id: z.string(),
  title: z.string(),
  copies: z.number().int().nonnegative(),
  supplierEmail: z.string(),
});

export type Book = z.infer<typeof BookSchema>;

export async function loadBooks(): Promise<Book[]> {
  // process.cwd() is the working directory: your project root
  const file = path.join(process.cwd(), "data", "books.json");
  const raw: unknown = JSON.parse(await readFile(file, "utf8"));
  return z.array(BookSchema).parse(raw); // throws if the shape is wrong
}
```

The file is outside your program, so it crosses a trust boundary: it starts as `unknown` and becomes `Book[]` only after parsing.

**The page**, in `app/books/page.tsx`:

```tsx
import { loadBooks } from "../../lib/books";

export default async function BooksPage() {
  console.log("A: BooksPage starts");
  const books = await loadBooks();
  console.log(`B: loaded ${books.length} books`);

  return (
    <main>
      <h1>Books</h1>
      <ul>
        {books.map((book) => (
          <li key={book.id}>
            {book.title}: {book.copies} copies
          </li>
        ))}
      </ul>
    </main>
  );
}
```

#### Concept 1: Server Components by default

This file contains no special marker. In the App Router, that makes `BooksPage` a **Server Component**: a component whose function runs only in the server's rendering environment. You did not opt in.

The other kind is a **Client Component**, which you opt into with the line `"use client"` at the top of its file. You will see a small one shortly.

#### Concept 2: Async data access during render

A Server Component may be `async`. It can `await` the data in the middle of rendering, with no effect, no state, and no API of your own.

| Order | What happens on the server |
| --- | --- |
| 1 | A request for `/books` arrives. |
| 2 | React calls `BooksPage()`. Line `A` prints. |
| 3 | `await loadBooks()` pauses this function. The server can work on other tasks. |
| 4 | The file is read and parsed. The function resumes, and line `B` prints. |
| 5 | It returns elements such as an `li` with key `b1`. These are data. |
| 6 | The server turns the result into a response. The browser displays it. |

For now, this page's result is not ready until the `await` finishes. The next unit deals with that waiting.

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Server
  participant F as books.json
  B->>S: GET /books
  S->>S: Call BooksPage
  S->>F: Read file
  F-->>S: File text
  S->>S: Parse data and build elements
  S-->>B: Rendered output only
  Note over B: BooksPage is never called here
```

#### The invariant

> **A Server Component's code stays on the server. Its output crosses to the browser.**

| Stays on the server | Crosses to the browser |
| --- | --- |
| The `BooksPage` and `loadBooks` code | The heading and list items |
| The file path and the file read | Each title and copy count |
| `supplierEmail`, because it is never rendered | **Anything you do render** |

The last row is a security rule. Server code is private, but **rendered values are public** to whoever receives the page. Choose what you render as carefully as what you put in a JSON response.

This list therefore adds **no component JavaScript of its own**. The page still downloads React and Next.js framework code.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: who runs each line?

Add one Client Component to compare against. Create `app/books/Counter.tsx`. It is not named `page.tsx`, so it makes no URL.

```tsx
"use client";

import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  console.log("C: Counter renders");

  return (
    <button
      onClick={() => {
        console.log("D: clicked");
        setCount(count + 1);
      }}
    >
      Clicked {count} times
    </button>
  );
}
```

In `page.tsx`, add `import { Counter } from "./Counter";` and place `<Counter />` under the heading. Then open `/books` in development and click once.

| Line | Server, on page load | Browser, on page load | Browser, on click | Why |
| --- | --- | --- | --- | --- |
| `A`, `B` | Yes | No | No | Server Component. A state change in `Counter` does not call the page again. |
| `C` | Yes | Yes | Yes | The server calls it to make the first HTML. The browser calls it to hydrate, then again after each state change. |
| `D` | No | No | Yes | A handler runs only when its event happens. |

Development mode may print a line more than once, and may show labeled copies of server logs. Judge **where** a line runs, not how many times it printed.

Notice line `C`: **a Client Component also runs on the server.** "Client" means its code is *also* sent to the browser.

#### Misconception 1: "Server Components can use `useState` and `onClick`"

#### Concept 3: No state or event handlers on the server

> [!question] Predict the failure  
> Someone adds these to `BooksPage`, which has no `"use client"` line:
>
> - (a) `const [onlyInStock, setOnlyInStock] = useState(false);`
> - (b) `<button onClick={() => console.log("hi")}>Filter</button>`
> - (c) `const wide = window.innerWidth > 800;`
>
> Will `npx tsc --noEmit` catch any of them? What will Next.js do?

> [!check]- Answer & Why  
> **`tsc` accepts all three.** The types are valid. Types describe values, not which program runs a line, and they are erased before the code runs. Next.js and the JavaScript environment enforce this boundary.
>
| Code | What goes wrong | Why |
| --- | --- | --- |
| (a) `useState` | Next.js reports that this API works only in a Client Component | State must survive between renders in a running React. A Server Component is called, gives its output, and keeps no state for later clicks. |
| (b) `onClick` | An error saying event handlers cannot be passed to Client Component props | The handler would have to run in the browser. A function from the server cannot simply be written into the output as text. |
| (c) `window` | `ReferenceError: window is not defined` | `window` belongs to the browser. Node.js has no page window. |
>
> Effects (`useEffect`) are also unavailable, because they run after a commit in the browser's React.
>
> **Repair:** keep data reading in the Server Component, and put the interactive piece in a Client Component, as `Counter` does.

`Counter` needs nothing from the page. Handing server data to a Client Component has its own rules, which come in a later unit.

#### Misconception 2: "Server-side rendering and Server Components are the same thing"

> [!question] Run the experiment  
> Stop the dev server. Run `npm run build`, then `npm run start`.
>
> 1. When will `A` and `B` print: during the build, on each refresh, or both?
> 2. After the server starts, you change `copies` in `books.json` from 3 to 9. What does a refresh show?

> [!check]- Answer & Why
>
> 1. **During the build, and not on refresh.** Nothing on this page depends on the individual request, so Next.js rendered it at build time (ch04.it01). The build's route list marks `/books` as static.
> 2. **Still 3.** The server is sending the stored result. Build again to see 9.
>
> So a Server Component does not require rendering on each request. Its "server" can be the machine running the build.

The two ideas answer different questions.

| Question | Name of the idea | Possible answers |
| --- | --- | --- |
| **When and where is the first HTML made?** | Rendering strategy | Build time, request time, or in the browser |
| **Can this component's code run in the browser?** | Server or Client Component | Server: never. Client: yes. |

Your experiments give one counterexample in each direction. `Counter` gets server-rendered HTML yet is *not* a Server Component. `BooksPage` is a Server Component yet was *not* rendered per request.

#### Faded practice: a detail page

> [!question] Fill the blanks, then predict  
> Complete `app/books/[id]/page.tsx`.
>
> 
>
```tsx
import { loadBooks } from "../../../lib/books";

export default ___(1)___ function BookPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = ___(2)___;
  const books = ___(3)___;
  console.log(`E: looking up ${id}`);
  const book = books.find((b) => b.id === id); // first match, or undefined

  if (___(4)___) {
    return <p>No book has the id {id}.</p>;
  }
  return <h1>{book.title}</h1>;
}
```
>
> - (5) What would `tsc` say if blank 3 were `loadBooks()` with no `await`?
> - (6) In production, you visit `/books/b1` twice. When does `E` print?

> [!check]- Answer & Why
>
> 1. `async`, because the function body uses `await`.
> 2. `await params`, because `params` is a Promise.
> 3. `await loadBooks()`, which gives `Book[]`.
> 4. `!book`. This guard removes `undefined`, so `book.title` type-checks afterward.
> 5. It reports that `find` does not exist on `Promise<Book[]>`. A promise of a list is not a list. Here the type system *does* catch the mistake.
> 6. **On each visit.** The `id` comes from the requested URL, and this file does not list any ids ahead of time, so this route renders at request time. It is the same kind of component as `BooksPage`, with a different rendering strategy.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Our page is server-rendered, so during hydration the browser runs `BooksPage` again. Reading a file in it will therefore crash in the browser."
>
> What is wrong? Name one observation that supports your answer.

> [!check]- Answer & Why  
> The browser does not hydrate a Server Component by calling it. It never receives the function, only its output, so the file read is never attempted there.
>
> The colleague joined two separate ideas. Server rendering produces early HTML. Hydration then runs **Client Component** code in the browser.
>
> **Evidence:** on a production page load, the browser console shows `C` from `Counter`, but not `A` or `B`.

> [!question] 2. Diagnose a tempting fix  
> To stop `window is not defined`, someone writes this in a Server Component:
>
> 
>
```tsx
const wide = typeof window !== "undefined" && window.innerWidth > 800;
```
>
> The crash disappears. What is `wide` on a large screen, and why?

> [!check]- Answer & Why  
> **Always `false`.** The `typeof` guard is safe, but the line still runs only on the server, where `window` is undefined. No later run happens in the browser to correct it.
>
> The crash was a symptom. The real mistake is asking the server for information that only the browser has. Screen-dependent behavior belongs in browser-side code or in CSS.

> [!question] 3. Build it unaided  
> Make a `/menu` page for a café, without copying from above until you have tried.
>
> - `data/menu.json` items have `id`, `name`, `priceCents`, `supplierCostCents`, and `available`.
> - The data is parsed with a schema before use.
> - Only available items are listed, each with its price.
> - `supplierCostCents` must not reach the browser.
> - A button with no props counts "cups ordered".
>
> Then predict where a log in the page prints in development and in production, and say how you would check the privacy requirement.

> [!check]- Answer & Why  
> `lib/menu.ts`:
>
> 
>
```ts
import { readFile } from "node:fs/promises";
import path from "node:path";
import { z } from "zod";

const MenuSchema = z.array(
  z.object({
    id: z.string(),
    name: z.string(),
    priceCents: z.number().int().nonnegative(),
    supplierCostCents: z.number().int().nonnegative(),
    available: z.boolean(),
  }),
);

export async function loadMenu(): Promise<z.infer<typeof MenuSchema>> {
  const file = path.join(process.cwd(), "data", "menu.json");
  const raw: unknown = JSON.parse(await readFile(file, "utf8"));
  return MenuSchema.parse(raw);
}
```
>
> `app/menu/CupButton.tsx`:
>
> 
>
```tsx
"use client";

import { useState } from "react";

export function CupButton() {
  const [cups, setCups] = useState(0);
  return <button onClick={() => setCups(cups + 1)}>Cups ordered: {cups}</button>;
}
```
>
> `app/menu/page.tsx`:
>
> 
>
```tsx
import { loadMenu } from "../../lib/menu";
import { CupButton } from "./CupButton";

export default async function MenuPage() {
  const items = await loadMenu();
  console.log("rendering menu");
  const available = items.filter((item) => item.available);

  return (
    <main>
      <ul>
        {available.map((item) => (
          <li key={item.id}>
            {item.name}: {(item.priceCents / 100).toFixed(2)}
          </li>
        ))}
      </ul>
      <CupButton />
    </main>
  );
}
```
>
> **Logs:** in development, in the terminal when the page is requested, with a possible labeled copy in the browser. In production, during the build only, because nothing depends on the request. Menu edits need a new build.
>
> **Privacy check:** give one cost a distinctive value such as `13377`. Run a production build, open the page source, and search for it. It should be absent. Use production because development can send extra debugging data. This check covers this page's source for this value. It is not a full security audit.
>
> **Why it works:** the page returns only `name` and `price`. Reading a field on the server does not expose it; rendering it does.

---

### Retention Anchors

**Core primitives**

- **Server Component:** the App Router default; its code runs only on the server.
- **Async render:** a Server Component can be `async` and `await` data directly.
- **Client Component:** opted into with `"use client"`; can run on the server *and* in the browser.

**Causal edges**

- Code never sent to the browser → no component JavaScript, no state, no effects, no handlers, no `window`.
- Value rendered → value visible to the recipient.
- Nothing request-specific on the page (with this unit's configuration) → may be rendered at build time → data can be old until the next build.

**Boundary conditions**

- "Ships no component JavaScript" does not mean the page ships no JavaScript.
- "Code stays on the server" does not mean the data stays there.
- The default described here covers pages, layouts, and what they import, when no `"use client"` file is doing the importing. That case is a later unit.
- With Cache Components turned on, the rules for waiting on data change. The next unit begins there.

**One question to ask of any line:** *Which program runs this, and what does it send onward?*
