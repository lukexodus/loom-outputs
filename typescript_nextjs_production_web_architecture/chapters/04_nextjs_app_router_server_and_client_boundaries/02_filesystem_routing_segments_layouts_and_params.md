## File-System Routing: Segments, Layouts, and Params

### Advance Organizer

**Goal:** given any URL, name the files that draw it, predict what stays on screen when you move to another URL, and build a nested route with a changeable part.

**When this applies:** whenever you add a screen to a Next.js app that uses the **App Router**, the system that turns folders inside `app/` into web addresses.

**Refreshers:**

- From ch04.it01, a server can prepare a page's HTML ahead of time or when a request arrives, and hydration then makes it interactive.
- From ch00.it06, `package.json` records your project's packages and scripts, and `import`/`export` connect its files.

**Terms used here:**

| Term | Plain meaning | Example |
| --- | --- | --- |
| Path | The part of a URL after the host | `/shelves/history` |
| Segment | One piece of the path, between slashes | `shelves`, `history` |
| Route | A path pattern your app answers | `/shelves/[shelfId]` |
| Special file | A filename Next.js treats in a fixed way | `page.tsx`, `layout.tsx` |

**Setup.** These notes target Next.js 16.4. Run:

```bash
npx create-next-app@latest route-lab --yes
cd route-lab
```

New projects from this version have a mode called Cache Components switched on. It needs tools from later units, so open `next.config.ts` and delete the `cacheComponents` and `partialPrefetching` lines if present. Then run `npm run dev` and open `http://localhost:3000` (your own computer, port 3000). If your project has `src/app/`, read `app/` below as `src/app/`. [nextjs](https://nextjs.org/blog/next-16-4)

> [!question] Entry Prediction  
> Which of these paths show a page: `/`, `/about`, `/about/TeamList`, `/blog`, `/blog/helpers`?
>
> 
>
```text
app/
  page.tsx
  about/
    page.tsx
    TeamList.tsx
  blog/
    helpers.ts
```

> [!check]- Answer & Why  
> Only `/` and `/about`. The others give **404**, the HTTP status for "not found".
>
> A folder supplies a segment of the path, but a segment becomes visitable as a page only when its folder has a `page` file. `TeamList.tsx` and `helpers.ts` are ordinary modules that other files can import. This refutes the idea that every file in `app/` has its own URL.

### Conceptual Why + Worked Example

We will build a small library with these paths: `/`, `/shelves`, `/shelves/history`, and `/shelves/history/books/1`.

#### Step 1: Folders spell the path, `page.tsx` opens it

```text
app/
  layout.tsx                 wraps every page
  page.tsx                   /
  shelves/
    data.ts                  no URL (ordinary module)
    layout.tsx               wraps everything under /shelves
    page.tsx                 /shelves
    [shelfId]/
      layout.tsx             wraps everything under one shelf
      page.tsx               /shelves/history
      books/
        [bookId]/
          page.tsx           /shelves/history/books/1
```

A folder in square brackets is a **dynamic segment**: a slot that accepts whatever text appears at that position in the URL. The name inside the brackets is the label you use to read that text. So one `[shelfId]` folder serves `history`, `science`, and any other value.

Next.js finds the component in a special file through its **default export**, the one main thing a module exports.

#### Step 2: Layouts wrap pages

A **layout** is a component that surrounds everything below its folder. It receives that inner content as a prop named `children`. For `/shelves/history/books/1`, the files nest like this:

```mermaid
flowchart TD
  U["URL: /shelves/history/books/1"] --> A["app/layout.tsx covers /"]
  A -->|children| B["shelves/layout.tsx covers /shelves"]
  B -->|children| C["[shelfId]/layout.tsx covers /shelves/history"]
  C -->|children| D["books/[bookId]/page.tsx: the exact page"]
```

`books/` has no layout, so it adds a path segment but no wrapper.

#### Step 3: The data and the outer files

Replace the generated `app/layout.tsx` and `app/page.tsx`, and create the rest.

`app/shelves/data.ts`

```ts
export type Book = { id: string; title: string };
export type Shelf = { id: string; name: string; books: Book[] };

export const shelves: Shelf[] = [
  { id: "history", name: "History", books: [
    { id: "1", title: "Rome" }, { id: "2", title: "Egypt" } ] },
  { id: "science", name: "Science", books: [
    { id: "1", title: "Cells" } ] },
];

// find returns the first match, or undefined if there is none
export function findShelf(id: string): Shelf | undefined {
  return shelves.find((s) => s.id === id);
}
```

`app/layout.tsx` (the **root layout**, which is required and supplies `<html>` and `<body>`)

```tsx
import type { ReactNode } from "react"; // ReactNode: anything React can show
import Link from "next/link";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link> | <Link href="/shelves">Shelves</Link>
        </nav>
        <input placeholder="Root note" />
        {children}
      </body>
    </html>
  );
}
```

`Link` is Next.js's version of `<a>`. It moves to the new path without reloading the whole document. The text boxes are uncontrolled inputs, so the browser holds what you type. They will show us which parts of the screen survive.

`app/page.tsx`

```tsx
export default function HomePage() {
  return <h1>Welcome</h1>;
}
```

`app/shelves/layout.tsx`

```tsx
import type { ReactNode } from "react";
import Link from "next/link";
import { shelves } from "./data";

export default function ShelvesLayout({ children }: { children: ReactNode }) {
  return (
    <section>
      <h1>Library</h1>
      <input placeholder="Library note" />
      <ul>
        {shelves.map((s) => (
          <li key={s.id}><Link href={`/shelves/${s.id}`}>{s.name}</Link></li>
        ))}
      </ul>
      {children}
    </section>
  );
}
```

`app/shelves/page.tsx`

```tsx
export default function ShelvesPage() {
  return <p>Pick a shelf.</p>;
}
```

#### Step 4: Read the dynamic values with `params`

Next.js hands the captured values to your component in a prop called `params`. In current versions it is a Promise, so the function must be `async` and must `await` it before reading a name. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/page)

`app/shelves/[shelfId]/layout.tsx`

```tsx
import type { ReactNode } from "react";
import Link from "next/link";
import { findShelf } from "../data";

type Props = {
  children: ReactNode;
  params: Promise<{ shelfId: string }>; // key matches the folder [shelfId]
};

export default async function ShelfLayout({ children, params }: Props) {
  const { shelfId } = await params;      // wait, then unpack
  const shelf = findShelf(shelfId);      // the URL text may match nothing
  if (!shelf) return <p>No shelf called {shelfId}.</p>;

  return (
    <div>
      <h2>{shelf.name}</h2>
      <input placeholder="Shelf note" />
      <ul>
        {shelf.books.map((b) => (
          <li key={b.id}>
            <Link href={`/shelves/${shelf.id}/books/${b.id}`}>{b.title}</Link>
          </li>
        ))}
      </ul>
      {children}
    </div>
  );
}
```

`app/shelves/[shelfId]/page.tsx`

```tsx
export default function ShelfPage() {
  return <p>Pick a book.</p>;
}
```

`app/shelves/[shelfId]/books/[bookId]/page.tsx`

```tsx
import { findShelf } from "../../../data";

type Props = { params: Promise<{ shelfId: string; bookId: string }> };

export default async function BookPage({ params }: Props) {
  const { shelfId, bookId } = await params;
  // ?. means: if the left side is undefined, stop and give undefined
  const book = findShelf(shelfId)?.books.find((b) => b.id === bookId);
  if (!book) return <p>No such book.</p>;

  return (
    <article>
      <h3>{book.title}</h3>
      <input placeholder="Book note" />
    </article>
  );
}
```

A file receives only the slots at or above its own folder. The shelf layout gets `shelfId` but **not** `bookId`. The book page gets both.

Next.js can also generate these types from your folders: `PageProps<'/shelves/[shelfId]'>` for a page and `LayoutProps<'/shelves/[shelfId]'>` for a layout. They are created when you run `npm run dev` or a build. We write the types by hand here so you can see their shape.

#### Step 5: Run the persistence experiment

Open `/shelves/history/books/1`. Type a different word into each of the four boxes. Before each move below, reset to this starting state.

| Move | Root | Library | Shelf | Book |
| --- | --- | --- | --- | --- |
| Click "Egypt" (same shelf) | kept | kept | kept | **empty** |
| Click "Science" | kept | kept | **empty** | gone |
| Click "Home" | kept | gone | gone | gone |
| Browser reload button | empty | empty | empty | empty |

**Why:** React preserves what stays the same component in the same position. Next.js identifies each dynamic part by its filled-in value, much like a key. `history` and `science` use the same file but count as different instances.

**The rule:** fill a layout's folder path with real values. With `Link` navigation, that layout survives if the result is the start of **both** the old and new paths, matching whole segments.

This also refutes "layouts re-render on every navigation". Shared layouts are not re-rendered. The text boxes show that the screen contents are preserved. The stronger claim that the layout function is not run again comes from the Next.js documentation, since a kept text box alone cannot prove it. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/layout.md)

### Faded Example

> [!question] Fill the five blanks  
> Build `/authors` and `/authors/ada`. A search box must keep its text when you switch authors. This file is complete:
>
> 
>
```ts
// app/authors/data.ts
export const authors = [{ id: "ada", name: "Ada" }, { id: "alan", name: "Alan" }];
```
>
> 
>
```tsx
// app/authors/___(1)___
import type { ReactNode } from "react";
import Link from "next/link";
import { authors } from "./data";

export default function AuthorsLayout({ children }: { children: ReactNode }) {
  return (
    <section>
      <input placeholder="Search" />
      {authors.map((a) => (
        <Link key={a.id} href={`/authors/${a.id}`}>{a.name}</Link>
      ))}
      ___(2)___
    </section>
  );
}
```
>
> 
>
```tsx
// app/authors/___(3)___/page.tsx
import { authors } from "../data";

type Props = { params: ___(4)___ };

export default async function AuthorPage({ params }: Props) {
  const { authorId } = ___(5)___;
  const author = authors.find((a) => a.id === authorId);
  return <h1>{author ? author.name : "Unknown author"}</h1>;
}
```
>
> Then answer: what else is needed for `/authors` itself to work?

> [!check]- Answer & Why
>
> 1. `layout.tsx`: the search box must sit in a wrapper shared by all authors.
> 2. `{children}`: without it, the layout has no place to show the page.
> 3. `[authorId]`: brackets make a slot, and the name must match the key you read.
> 4. `Promise<{ authorId: string }>`: captured URL values are text, delivered through a Promise.
> 5. `await params`: this pauses until the object is available.
>
> `/authors` also needs `app/authors/page.tsx`. A layout only wraps; it does not make its path visitable.
>
> The search box survives a move from Ada to Alan because `/authors` starts both paths.

### Boundary Conditions & Failure Modes

**Where "folder equals URL segment" changes**

| Situation | What happens |
| --- | --- |
| Folder named `(name)` | Groups files without adding a segment |
| Folder named `_name` | Private: it and its contents are left out of routing |
| `route.ts` file | Opens a path that returns a response you write, such as JSON, instead of a screen |
| `page.tsx` and `route.ts` in one folder | Conflict: choose one |
| Files in the top-level `public/` folder | Reachable by URL, unlike ordinary files in `app/` |
| `shelves/new/page.tsx` beside `[shelfId]` | `/shelves/new` uses the fixed folder, which takes priority over the slot |

**Params are untrusted input.** As in ch00.it09, anyone can type any URL, whether or not you show a link to it. `[bookId]` accepts `1`, `999`, and `banana`, always as a string. The annotation `{ bookId: string }` is erased before the program runs, so it checks nothing then. Look the value up or parse it before using it.

```ts
const n = Number(bookId);
const valid = Number.isInteger(n) && n > 0;
```

Our "No such book" message is still sent with status 200 ("success"). Sending a true not-found response is a later topic.

**Common code failures**

- `const { bookId } = params;` omits `await`. TypeScript reports an error if `params` is typed as a Promise.
- Folder `[bookId]` but code reads `id`. A hand-written type may claim `id` exists, while its value is `undefined` when the code runs.
- Using `<a>` instead of `Link` for internal moves reloads the document and clears every box.

**Version limits.** In Next.js 14 and earlier, `params` was a plain object rather than a Promise. With Cache Components switched on, Next.js can keep recently visited screens hidden instead of discarding them, so "gone" in the experiment table may not hold. You would also need loading tools that this unit does not cover. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/page)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build it without looking back  
> A school app needs `/`, `/classes`, `/classes/7a`, and `/classes/7a/students/3`. A helper file `format.ts` must have no URL. A search box must keep its text when switching students within a class, and clear when switching classes with a `Link`.
>
> 1. Draw the file tree.
> 2. Say which file holds the search box.
> 3. Write the student page. Assume `app/classes/data.ts` exports `findStudent(classId: string, studentId: string)`, which returns `{ name: string } | undefined`.

> [!check]- Answer & Why
>
> 
>
```text
app/
  layout.tsx
  page.tsx
  classes/
    data.ts
    format.ts
    page.tsx
    [classId]/
      layout.tsx       <- search box
      page.tsx
      students/
        [studentId]/
          page.tsx
```
>
> The box belongs in `[classId]/layout.tsx`. That layout covers one filled-in class such as `/classes/7a`. Putting it in `classes/layout.tsx` would wrongly keep the text across classes. Putting it in the student page would clear it for each student.
>
> 
>
```tsx
import { findStudent } from "../../../data";

type Props = { params: Promise<{ classId: string; studentId: string }> };

export default async function StudentPage({ params }: Props) {
  const { classId, studentId } = await params;
  const student = findStudent(classId, studentId);
  if (!student) return <p>Student not found.</p>;
  return <h1>{student.name}</h1>;
}
```
>
> The check for `undefined` is needed because the URL may name a student who does not exist.

> [!question] Transfer: a documentation site
>
> 
>
```text
app/
  layout.tsx
  docs/
    search/
      page.tsx
    [version]/
      layout.tsx          <- contains a filter box
      _parts/
        Menu.tsx
      [topic]/
        page.tsx
```
>
> 1. What happens at `/docs/v2`?
> 2. Which files draw `/docs/search`?
> 3. You type in the filter box at `/docs/v2/install`. Does the text survive a `Link` to `/docs/v2/config`? To `/docs/v3/config`?
> 4. Can a visitor open `Menu.tsx` by URL?

> [!check]- Answer & Why
>
> 1. **404.** `[version]` has a layout but no `page.tsx` of its own.
> 2. `app/layout.tsx` and `docs/search/page.tsx`. The fixed folder wins over the slot. The `[version]` layout is not an ancestor folder of the search page, so it does not wrap it.
> 3. It survives the move to `/docs/v2/config`, because `/docs/v2` starts both paths. It clears on the move to `/docs/v3/config`, because the version value changed.
> 4. **No.** It sits in a private folder and is not a special route file. A page or layout can still import it and show what it draws.

### Retention Anchors

**Decision triggers**

| You want | Use |
| --- | --- |
| A new visitable screen | A folder with `page.tsx` |
| Shared screen parts that persist | `layout.tsx` in the closest common folder |
| One file for many similar paths | `[name]` folder, then `await params` |
| A helper beside a route | An ordinary file |

**Invariants**

- Folders build the path; `page` and `route` files open it.
- Layouts nest from the root downward and show the inner content through `children`.
- A file receives slot values only from its own folder and the folders above it.
- A layout persists across `Link` moves while its filled-in path still starts the URL.

**Error traps**

- "It is in `app/`, so it has a URL." Look for a `page` or `route` file.
- "Navigation redraws everything." Find the layouts both paths share.
- "The type says `string`, so the value is safe." A string can still name nothing.
