## The 'use client' Boundary and Serializable Props

### Advance Organizer

A Next.js app runs on two computers: your **server** and the user's **browser**. So far every component has been a **Server Component** by default, able to load data during render but unable to hold state or handle clicks. This unit shows how to add interactivity without moving the whole page to the browser.

**Refreshers**

- **Server Components** run on the server, next to the data, and may be `async`.
- **State** is a value React remembers between renders, and each render sees its own snapshot of it.
- **`keyof`, `T[K]` and mapped types** let you compute new types from the property names and property types of an existing one.

**Terms for this unit**

| Term | Plain meaning |
| --- | --- |
| Module | One file that uses `import` or `export` |
| Module graph | The map of which file imports which |
| Bundle | The JavaScript a build tool packs up to send to the browser |
| Directive | A special string at the top of a file that instructs the build tool |
| Prop | One named input to a component |
| Serialize | Turn a value in memory into data that can be sent and rebuilt elsewhere |
| Leaf | A small component near the bottom of the tree |

The examples assume the Next.js App Router. The rules were checked against React's reference documentation (version 19.3).

> [!question] Entry Prediction  
> `page.tsx` has no directive. It imports three files:
>
> - `AddToCart.tsx`, which starts with `'use client'` and imports `format.ts` (no directive)
> - `Collapsible.tsx`, which starts with `'use client'`
> - `ReviewList.tsx` (no directive)
>
> The page writes `<Collapsible><ReviewList /></Collapsible>`.
>
> 1. Is the code of `ReviewList` sent to the browser?
> 2. Is the code of `format.ts` sent to the browser?
> 3. Does the body of `AddToCart` run *only* in the browser?
>
> Write down three yes/no answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **No.** No client file imports it. The server page writes `<ReviewList />`, so it runs on the server and only its *result* is sent.
> 2. **Yes.** A client file imports it, so it joins the bundle even without a directive.
> 3. **No.** On a full page load, Next.js also runs it on the server to produce the initial HTML. The browser then runs it again to hydrate (attach interactivity).

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (a worked product page)

You need a product page with a name, an "Add to cart" button that counts clicks, and a reviews section that opens and closes.

Only two things need the browser: **counting clicks** and **opening and closing**. So only those two get `'use client'`.

```ts
// data.ts (stands in for a database)
export type Product = {
  id: string;
  name: string;
  priceCents: number;
  supplierCostCents: number; // private business data
};

export async function getProduct(id: string): Promise<Product> {
  return { id, name: "Desk lamp", priceCents: 3500, supplierCostCents: 1200 };
}

export async function getReviews(productId: string): Promise<string[]> {
  return ["Bright.", "Sturdy."];
}
```

```ts
// format.ts (no directive)
export function formatCents(cents: number): string {
  return `USD ${(cents / 100).toFixed(2)}`;
}
```

```tsx
// AddToCart.tsx
"use client";

import { useState } from "react";
import { formatCents } from "./format";

export default function AddToCart(props: { productId: string; priceCents: number }) {
  const [quantity, setQuantity] = useState(0);
  console.log("AddToCart runs; typeof window =", typeof window);

  return (
    <button onClick={() => setQuantity((q) => q + 1)}>
      Add {props.productId} at {formatCents(props.priceCents)} (in cart: {quantity})
    </button>
  );
}
```

```tsx
// Collapsible.tsx
"use client";

import { useState, type ReactNode } from "react"; // ReactNode: anything React can render

export default function Collapsible({ title, children }: { title: string; children: ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <section>
      <button onClick={() => setOpen(!open)}>{title}</button>
      {open && children}
    </section>
  );
}
```

```tsx
// ReviewList.tsx (no directive: stays on the server)
import { getReviews } from "./data";

export default async function ReviewList({ productId }: { productId: string }) {
  const reviews = await getReviews(productId);
  return <ul>{reviews.map((text) => <li key={text}>{text}</li>)}</ul>;
}
```

```tsx
// app/product/[id]/page.tsx (the other files sit in this same folder)
import AddToCart from "./AddToCart";
import Collapsible from "./Collapsible";
import ReviewList from "./ReviewList";
import { getProduct } from "./data";

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id);

  return (
    <main>
      <h1>{product.name}</h1>
      <AddToCart productId={product.id} priceCents={product.priceCents} />
      <Collapsible title="Reviews">
        <ReviewList productId={product.id} />
      </Collapsible>
    </main>
  );
}
```

**Why each decision was made**

| Decision | Reason |
| --- | --- |
| The page has no directive | It loads data, which belongs on the server |
| The directive is on `AddToCart`, not the page | State and `onClick` are needed only in this leaf |
| The page passes `id` and `priceCents`, not `product` | `supplierCostCents` must not reach the user |
| `ReviewList` goes *inside* `Collapsible` as `children` | The page imports it, so it can stay a Server Component |

The `priceCents` prop is for display only. The browser is untrusted, so when an order is placed, the server must look up the price itself.

**Run it:** start `npm run dev`, open `/product/1`, and reload. Your terminal prints `typeof window = undefined` (there is no browser window on the server). The browser console prints `object`. One component ran in two places.

#### Step 2: Representation (two different trees)

First, the **module graph**. Arrows mean "imports".

```mermaid
graph TD
  P["page.tsx : SERVER"] -->|imports| A["AddToCart.tsx : CLIENT ('use client')"]
  P -->|imports| C["Collapsible.tsx : CLIENT ('use client')"]
  P -->|imports| R["ReviewList.tsx : SERVER"]
  P -->|imports| D["data.ts : SERVER"]
  R -->|imports| D
  A -->|imports| F["format.ts : CLIENT (inherited)"]
  classDef client fill:#ffe8a3,stroke:#8a6d00,color:#000
  classDef server fill:#cfe3ff,stroke:#1d4f91,color:#000
  class A,C,F client
  class P,R,D server
```

Second, the **render tree**. Arrows mean "displays inside".

```mermaid
graph TD
  P["ProductPage : SERVER"] --> A["AddToCart : CLIENT"]
  P --> C["Collapsible : CLIENT"]
  C -->|children| R["ReviewList : SERVER"]
  classDef client fill:#ffe8a3,stroke:#8a6d00,color:#000
  classDef server fill:#cfe3ff,stroke:#1d4f91,color:#000
  class A,C client
  class P,R server
```

In the second tree, a server component sits *inside* a client component. This is legal because **color comes from imports, not from nesting**.

#### Step 3: Abstract (the invariant rules)

1. Route files such as `page.tsx` start on the **server**.
2. Follow the imports. A `'use client'` file marks a **boundary**: that module and everything it imports, directly or indirectly, is client code. [react](https://react.dev/reference/rsc/use-client#serializable-types)
3. One file can be **both** colors if server code and client code each import it.
4. Every prop passed **from server to client** must be serializable.
5. Everything sent to a Client Component is **visible to the user**, whether or not it appears on screen.

---

### First-Principles Mechanism & Misconceptions

#### Why the boundary lives in the module graph

The build tool must decide which files go into the bundle **before any user visits**. Imports can be read straight from the source. What gets rendered depends on data and clicks that do not exist yet. So the decision is made per file, by following imports.

#### Why props must be serializable

The server and browser share no memory. Only data can travel between them, over HTTP.

A function is not just text. It is code plus the variables it closed over (its **closure**), and those live in the server's memory. A class instance has a similar problem: its data could be copied, but its methods belong to a class that would not be rebuilt on the other side.

| Crosses from server to client | Rejected |
| --- | --- |
| string, number, boolean, bigint, `null`, `undefined` | Ordinary functions written in server code |
| Arrays and plain objects (with serializable contents) | Class instances such as `new Money(5)` |
| `Date`, `Map`, `Set`, `Promise` | Objects with no prototype (`Object.create(null)`) |
| JSX elements | Symbols made with `Symbol("x")` |

React's list also allows typed arrays, array buffers, and symbols registered with `Symbol.for`. [react](https://react.dev/reference/rsc/use-client#serializable-types)

This is wider than JSON. JSON turns a `Date` into a string, while React delivers it as a `Date`.

**TypeScript will not save you here.** A function-valued prop is a perfectly good type, so plain `tsc` accepts it. The failure appears when the page renders or builds. Your editor may warn you through the Next.js plugin.

#### Misconception 1: "`'use client'` means browser only"

**Predict:** what happens on a full page load with this component?

```tsx
"use client";

export default function WidthLabel() {
  const width = window.innerWidth;
  return <p>{width}px</p>;
}
```

**Refute:** the server run fails with `window is not defined`. If the component ran only in the browser, this could not happen.

**Repair:** read `'use client'` as "this code is *also* sent to and run in the browser". Touch browser-only objects inside an event handler or an effect, because neither runs during the server render.

```tsx
"use client";

import { useEffect, useState } from "react";

export default function WidthLabel() {
  const [width, setWidth] = useState<number | null>(null);
  useEffect(() => {
    setWidth(window.innerWidth); // runs only in the browser, after commit
  }, []);
  return <p>{width === null ? "Measuring…" : `${width}px`}</p>;
}
```

#### Misconception 2: "A file without a directive stays on the server"

**Predict:** `AddToCart.tsx` imports `format.ts`. Suppose `format.ts` also held `const MARGIN = 0.62`, and `formatCents` used it. Does `0.62` stay private?

**Refute:** no. A client file imports `format.ts`, so all of that client subtree's code is delivered to the browser, components or not. Treat every line in it as published. [react](https://react.dev/reference/rsc/use-client#serializable-types)

**Repair:** a missing directive means "**takes the color of whoever imports me**". It does not mean "server".

#### The leak that type-checks

```ts
// types.ts
export type User = { name: string; avatarUrl: string; passwordHash: string };
export type PublicUser = Pick<User, "name" | "avatarUrl">;
```

```tsx
// UserBadge.tsx
"use client";

import type { PublicUser } from "./types";

export default function UserBadge({ user }: { user: PublicUser }) {
  console.log(user);
  return <span>{user.name}</span>;
}
```

```tsx
// page.tsx (getUser returns a full User as a plain object)
import UserBadge from "./UserBadge";
import { getUser } from "./data";

export default async function Page() {
  const user = await getUser();
  return <UserBadge user={user} />; // no type error
}
```

The browser console shows `passwordHash`. TypeScript is **structural**: a `User` has everything a `PublicUser` requires, so it is assignable. `Pick` changes the *type* only, and types are erased. The object keeps all its properties.

**Repair** by building a new object that lists each field:

```tsx
const publicUser: PublicUser = { name: user.name, avatarUrl: user.avatarUrl };
return <UserBadge user={publicUser} />;
```

Do not write `{ ...user }`. It still copies the hash, and excess property checks do not catch extra fields that arrive through a spread.

#### Boundary conditions: where the simple model needs care

- **Client to client:** no network crossing occurs, so a Client Component may pass ordinary functions to another one.
- **Type-only imports:** `import type` is erased, so it pulls no file into the bundle.
- **Server content as `children`:** the client component can show, hide or wrap it. It cannot feed its own state into props the server already used.
- **Function exceptions:** a function exported from a `'use client'` file can be handed through as a prop, though server code cannot call it. React also has a special kind of server function that may cross, which is a later topic.
- **Third-party components** that use hooks but lack the directive need a small `'use client'` file of yours that imports them.
- **Scope:** these rules describe React Server Component setups such as the App Router, not every React app.

---

### Contrasting Cases

Assume `Widget` is imported from a `'use client'` file.

| Written in | Code | Result | Deciding feature |
| --- | --- | --- | --- |
| Server file | `<Widget addedAt={new Date()} />` | Works | Supported built-in |
| Server file | `<Widget tags={new Set(["a"])} />` | Works | Supported built-in |
| Server file | `<Widget onBuy={() => save(id)} />` | **Fails** | Function created on the server |
| Server file | `<Widget price={new Money(3500)} />` | **Fails** | Class instance |
| Server file | `<Widget price={{ cents: 3500 }} />` | Works | Plain object |
| Client file | `<Widget onBuy={() => save(id)} />` | Works | No boundary crossed (`save` must be browser-safe) |

**Non-example of safety:** `<Widget user={fullUserRecord} />` can work perfectly and still be a security bug. Serializable means "can be sent", not "should be sent".

#### Faded example: fill the blanks

A page needs a closable announcement, loaded on the server, and a like button. `getArticle()` returns `{ id, title, likes, authorEmail }`.

```tsx
// Dismissible.tsx
____(1)____

import { useState, type ReactNode } from "react";

export default function Dismissible({ children }: { children: ____(2)____ }) {
  const [visible, setVisible] = useState(true);
  if (!visible) return null;
  return (
    <aside>
      ____(3)____
      <button onClick={() => setVisible(false)}>Close</button>
    </aside>
  );
}
```

```tsx
// page.tsx, inside an async Server Component
const article = await getArticle();
return (
  <main>
    ____(4)____   {/* show <Announcement /> inside Dismissible */}
    <LikeButton ____(5)____ />  {/* a client component needing id and like count */}
  </main>
);
```

> [!question] Complete blanks 1 to 5  
> For each, say *why*, not only *what*.

> [!check]- Answer & Why
>
> 1. `"use client";` because the file uses state and `onClick`.
> 2. `ReactNode`, so it accepts any renderable content without knowing what it is.
> 3. `{children}`, which places the already-prepared server content.
> 4. `<Dismissible><Announcement /></Dismissible>`. The **page** imports `Announcement`, so it stays on the server.
> 5. `articleId={article.id} initialLikes={article.likes}`. Passing `article` would also send `authorEmail`.

---

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Explain what `'use client'` marks, and why a `Date` can cross the boundary while a server-written function cannot.

> [!check]- Answer & Why  
> It marks a boundary in the **module graph**: that file and everything it imports become client code. It does not mean "browser only".
>
> A `Date` is data that React knows how to encode and rebuild. A function is behavior tied to a closure in server memory, and React has no general way to rebuild that in the browser.

> [!question] 2. Discrimination
>
> - `page.tsx` imports `Tabs` and `Chart`, and writes `<Tabs><Chart /></Tabs>`.
> - `Tabs.tsx` starts with `'use client'` and imports `Icon` and `money`.
> - `Chart.tsx` has no directive and imports `money`.
> - `Icon.tsx` and `money.ts` have no directive.
>
> Color every module: server, client, or both.

> [!check]- Answer & Why
>
| Module | Color | Why |
| --- | --- | --- |
| `page.tsx` | Server | Route file, not imported by client code |
| `Tabs.tsx` | Client | Has the directive |
| `Icon.tsx` | Client | Imported by a client file |
| `Chart.tsx` | Server | Imported only by the page, despite appearing inside `Tabs` |
| `money.ts` | **Both** | Imported by server code (`Chart`) and client code (`Tabs`) |

> [!question] 3. Novel transfer: refactor and write the code  
> A teammate's `TeamPanel.tsx` is a `'use client'` component. The server page passes it `employees`, where each item is `{ id: string; name: string; salaryCents: number }`, and `isManager: boolean`. It lists names. A button reveals salaries, but only if `isManager` is true.
>
> Redesign it so non-managers never receive salary data, and only the show/hide behavior is client code. Write all the components.

> [!check]- Answer & Why
>
> 
>
```tsx
// Reveal.tsx
"use client";
import { useState, type ReactNode } from "react";

export default function Reveal({ children }: { children: ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setOpen(!open)}>{open ? "Hide" : "Show"} salaries</button>
      {open && children}
    </div>
  );
}
```
>
> 
>
```tsx
// TeamPanel.tsx (no directive)
import Reveal from "./Reveal";

type Employee = { id: string; name: string; salaryCents: number };

export default function TeamPanel({ employees, isManager }: { employees: Employee[]; isManager: boolean }) {
  return (
    <section>
      <ul>{employees.map((e) => <li key={e.id}>{e.name}</li>)}</ul>
      {isManager ? (
        <Reveal>
          <ul>{employees.map((e) => <li key={e.id}>{e.name}: {e.salaryCents / 100}</li>)}</ul>
        </Reveal>
      ) : null}
    </section>
  );
}
```
>
> The **server** decides whether salary content exists at all. Hiding with `open` is only a display choice: `children` is a prop, so a manager's browser receives the salaries even while they are hidden. That is acceptable only because managers are allowed to see them. `isManager` must come from a check the server trusts, never from a value the browser supplies.

> [!question] 4. Spiral link: types
>
> 
>
```ts
type Props = { title: string; count: number; onSelect: (id: string) => void };

type FunctionKeys<T> = {
  [K in keyof T]: T[K] extends (...args: never[]) => unknown ? K : never;
}[keyof T];
```
>
> (a) What is `FunctionKeys<Props>`? (b) Why can this type not prove that props are safe to send?

> [!check]- Answer & Why  
> (a) `"onSelect"`. The mapped type turns each property into its own name or `never`. Indexing with `[keyof T]` collects the results, and `never` disappears from the union.
>
> (b) It only inspects top-level properties. It misses nested functions, class instances and, as written, optional function props (their type includes `undefined`). It also says nothing about secrets: a `passwordHash: string` is perfectly serializable. Structural typing further allows an object to carry properties that its declared type never mentions.

---

### Retention Anchors

**Primitives**

- `'use client'` marks an entry into client code, per **file**.
- Serializable means the value can be encoded on one machine and rebuilt on another.
- `children` lets server-rendered content sit inside a client component.

**Causal edges**

- Client file imports a module → that module joins the bundle.
- Separate memories → props must be data React can encode.
- Sent to the browser → readable by the user, shown or not.
- Narrow `Pick` type, full object → full object still sent.
- Directive at the leaves → less code shipped, and data loading stays on the server.

**Refuted**

- ~~Client Components run only in the browser.~~ They also run on the server to produce initial HTML.
- ~~No directive means Server Component.~~ The importer decides.
- ~~Nesting inside a client component makes something client code.~~ Imports decide, not nesting.
