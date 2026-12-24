## Streaming, Suspense, and Request Waterfalls

### Advance Organizer

**Position.** Chapter 4, Next.js App Router: Server and Client Boundaries (ch04.it04, unit 33 of 69).

**What you already have**

- **Server Components (ch04.it03):** a component that runs on the server and can `await` data inside its body.
- **Async (ch00.it08):** `await` pauses that one async function, and promises that are *started* before being awaited can overlap.
- **HTTP (ch00.it09):** a response sends its status code and headers first, then its body.

**The problem.** A page needs three pieces of data, and one is slow. The user stares at a blank screen until the slowest work is done. You will learn to fix two separate faults:

1. **Nothing shows while waiting.** This is a problem of *visibility*.
2. **Queries wait in line when they need not.** This is a problem of *scheduling*.

**New words**

| Term | Plain meaning |
| --- | --- |
| Suspend | A component cannot finish rendering yet because it is awaiting something |
| Suspense boundary | A `<Suspense>` wrapper marking a region that is allowed to be late |
| Fallback | What the region shows until it is ready |
| Chunk | One piece of a response body, sent before the rest exists |
| Streaming | Sending the response body chunk by chunk |
| Request waterfall | Queries running one after another, drawing a staircase on a timeline |

**Default used here:** the App Router with TypeScript, with the optional Cache Components setting **off** unless stated.

---

> [!question] Entry Prediction  
> Each call below is a fake query with a fixed delay.
>
> 
>
```tsx
export default async function Page() {
  const user = await getUser();               // 1 s
  const orders = await getOrders(user.id);    // 2 s
  const tip = await getTip();                 // 1 s
  return <main>{/* shows user, orders, tip */}</main>;
}
```
>
> You add a `loading.tsx` file that shows "Loading…". Write down (a) when the user first sees something and (b) when the tip appears.

> [!check]- Answer & Why  
> (a) Almost immediately: the "Loading…" text. (b) At about **4 s**, together with everything else.
>
> The loading file gives the server something to send early. It does not change the order of the three `await` lines, so the data still takes 1 + 2 + 1 = 4 s.

---

### Concrete-to-Abstract Model

#### Step 1: Build the slow page

```ts
// lib/fake.ts  (stand-ins for database queries)
export type User = { id: string; name: string };

export function delay<T>(ms: number, value: T): Promise<T> {
  return new Promise((resolve) => setTimeout(() => resolve(value), ms));
}

export const getUser = () => delay<User>(1000, { id: "u1", name: "Ana" });
export const getOrders = (userId: string) =>
  delay(2000, [`Order A (${userId})`, `Order B (${userId})`]);
export const getTip = () => delay(1000, "Tip: save your receipts");
```

```tsx
// app/dashboard/page.tsx  (version 0)
import { getUser, getOrders, getTip } from "@/lib/fake"; // @/ means project root

export default async function Page() {
  const user = await getUser();
  const orders = await getOrders(user.id);
  const tip = await getTip();

  return (
    <main>
      <h2>Hello, {user.name}</h2>
      <ul>{orders.map((o) => <li key={o}>{o}</li>)}</ul>
      <p>{tip}</p>
    </main>
  );
}
```

Version 0 has no boundary, so the server cannot send the page until the last line of data arrives.

```mermaid
gantt
    title Version 0: a waterfall (seconds)
    dateFormat X
    axisFormat %S
    section Queries
    getUser            :0, 1
    getOrders          :1, 3
    getTip             :3, 4
    section Screen
    Blank              :crit, 0, 4
    Everything appears :milestone, 4, 4
```

Only one of those waits is **necessary**. `getOrders` needs `user.id`. `getTip` needs nothing, yet it waits 3 s to start.

#### Step 2: Add a fallback with `loading.tsx`

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <p>Loading dashboard…</p>;
}
```

Next.js turns this file into a Suspense boundary around the page. Conceptually:

```tsx
<RootLayout>
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</RootLayout>
```

The fallback now appears at about 0 s. The real content still appears at 4 s.

One placement detail matters: `loading.js` wraps the page and nested layouts, but not the `layout.js` in its own folder. If that layout awaits slow data, this fallback cannot cover the wait. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/loading)

#### Step 3: See the streamed HTML

The server now answers in pieces over one HTTP response.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js server
    B->>S: GET /dashboard
    S-->>B: t=0 status 200, headers, layout, fallback
    Note over B: Paints "Loading dashboard…"
    Note over S: Queries still running
    S-->>B: t=4 finished HTML and a small swap script
    Note over B: Script replaces the fallback
    S-->>B: End of response
```

This is still **one request and one response**. React sends each boundary's completed HTML with an inline script that swaps it in for the fallback, without waiting for the page's JavaScript bundle or hydration. [nextjs](https://nextjs.org/docs/app/guides/streaming)

Run this observer to watch the chunks arrive. `getReader()` hands you the body one piece at a time.

```js
// observe.mjs  →  node observe.mjs  (while `npm run dev` is running)
const start = Date.now();
const res = await fetch("http://localhost:3000/dashboard", {
  headers: { "Accept-Encoding": "identity" }, // ask for no compression
});
console.log("status", res.status);

const reader = res.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  const text = decoder.decode(value, { stream: true });
  const seen = ["Loading", "Ana", "Order A", "Tip:"].filter((w) => text.includes(w));
  console.log(`+${Date.now() - start}ms`, seen);
}
```

Run it twice, because the first development request also spends time compiling. Expect the loading text early and the data near 4000 ms. Exact chunk counts will vary.

#### Step 4: The invariant

To draw any page's timeline, apply four rules.

1. A query **starts** when the line that calls it runs.
2. It **ends** at start plus its delay: $t_{end} = t_{start} + d$.
3. An `await` holds back everything up to the **nearest Suspense boundary above that component**. With no boundary, it holds back the whole response.
4. A region appears when its own data is ready **and** its outer region has appeared:

$$
t_{visible} = \max(t_{ready},\ t_{outer\ visible})
$$

Rule 3 has a common trap. A `<Suspense>` that a component *returns* cannot cover that same component's `await`, because the component has not returned anything yet. **The boundary must sit above the code that waits.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: remove the waterfall

**1. List the real dependencies.** Orders need the user. The tip needs nothing.

**2. Find the floor.** The longest chain is user then orders: 1 + 2 = 3 s. No arrangement of these components can show orders sooner.

**3. Choose the regions.** Name, orders, and tip can each appear on their own.

**4. Start shared work once, and await it where it is used.**

```tsx
// app/dashboard/page.tsx  (version 2)
import { Suspense } from "react";
import { getUser, getOrders, getTip, type User } from "@/lib/fake";

async function Greeting({ userPromise }: { userPromise: Promise<User> }) {
  const user = await userPromise;
  return <h2>Hello, {user.name}</h2>;
}

async function Orders({ userPromise }: { userPromise: Promise<User> }) {
  const user = await userPromise;          // real dependency
  const orders = await getOrders(user.id); // so this wait is necessary
  return <ul>{orders.map((o) => <li key={o}>{o}</li>)}</ul>;
}

async function Tip() {
  const tip = await getTip();
  return <p>{tip}</p>;
}

export default function Page() {          // not async: nothing blocks the page
  const userPromise = getUser();          // started, not awaited

  return (
    <main>
      <Suspense fallback={<p>Loading name…</p>}>
        <Greeting userPromise={userPromise} />
      </Suspense>
      <Suspense fallback={<p>Loading orders…</p>}>
        <Orders userPromise={userPromise} />
      </Suspense>
      <Suspense fallback={<p>Loading tip…</p>}>
        <Tip />
      </Suspense>
    </main>
  );
}
```

| Change | Why it works |
| --- | --- |
| `Page` has no `await` | The headings and fallbacks can be sent at once |
| `userPromise` is passed down | One query serves two components |
| `Tip` is a sibling | Its query starts at 0 s |
| Three boundaries | Each region is revealed independently |

```mermaid
gantt
    title Version 2: parallel where possible (seconds)
    dateFormat X
    axisFormat %S
    section Queries
    getUser                 :0, 1
    getTip                  :0, 1
    getOrders (needs user)  :1, 3
    section Screen
    Three fallbacks         :milestone, 0, 0
    Name and tip appear     :milestone, 1, 1
    Orders appear           :milestone, 3, 3
```

Run `observe.mjs` again (add `"Hello"` to the word list if you like). The data should now arrive near 1000 ms and 3000 ms.

#### Misconception repair

> **Wrong idea 1: "Suspense makes the slow query faster."**

Compare versions 0 and 1. Adding `loading.tsx` changed the first paint from 4 s to about 0 s, but the data still arrived at 4 s. Version 2 finished at 3 s because `getTip` **started earlier**. Suspense changes what can be shown while waiting. Starting independent work sooner changes how long you wait.

> **Wrong idea 2: "Awaits in a parent and a child run in parallel automatically."**

```tsx
async function Profile() {
  const user = await getUser();   // 0 → 1 s
  return (
    <>
      <h2>{user.name}</h2>
      <Tip />                     {/* its query runs 1 → 2 s */}
    </>
  );
}
```

`<Tip />` is only an element object describing what to render. `Tip` cannot run until `Profile` returns that element, and `Profile` cannot return until its `await` finishes. This is a waterfall spread across two files, which makes it easy to miss.

**Fix:** make them siblings, or start both promises before either is awaited. Wrapping `<Tip />` in `<Suspense>` here would not start it any earlier.

When one region truly needs two independent results, start them together:

```ts
const [user, tip] = await Promise.all([getUser(), getTip()]); // about 1 s, not 2 s
```

Boundary on this rule: a Next.js `layout` and its `page` are a framework special case, and can start their data work in parallel. The rule above applies to a component that renders a child in its own JSX after an `await`.

#### Faded example

> [!question] Fill the three blanks  
> Delays: `getProduct(id)` 500 ms, `getStock(id)` 800 ms, `getSeller(sellerId)` 700 ms, `getReviews(id)` 1500 ms. `Title` and `Reviews` are already written. The buy box needs **both** product price and stock. The seller ID comes from the product.
>
> 
>
```tsx
async function BuyBox({ id, productPromise }: { id: string; productPromise: Promise<Product> }) {
  const [product, stock] = await /* (1) */;
  return <p>{product.price} · {stock} left</p>;
}

async function Seller({ productPromise }: { productPromise: Promise<Product> }) {
  /* (2): get the seller */
  return <p>{seller.name}</p>;
}

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const productPromise = /* (3) */;
  return (
    <main>
      <Suspense fallback={<p>…</p>}><Title productPromise={productPromise} /></Suspense>
      <Suspense fallback={<p>…</p>}><BuyBox id={id} productPromise={productPromise} /></Suspense>
      <Suspense fallback={<p>…</p>}><Seller productPromise={productPromise} /></Suspense>
      <Suspense fallback={<p>…</p>}><Reviews id={id} /></Suspense>
    </main>
  );
}
```
>
> Then predict when each of the four regions is ready.

> [!check]- Answer & Why
>
> 1. `Promise.all([productPromise, getStock(id)])`
> 2. `const product = await productPromise;` then `const seller = await getSeller(product.sellerId);`
> 3. `getProduct(id)` with **no** `await`
>
> Ready times: title 0.5 s, buy box 0.8 s, seller 1.2 s, reviews 1.5 s.
>
> **Why:** the buy box takes the *maximum* of its two parallel queries (0.5, 0.8). The seller takes the *sum* of a real chain (0.5 + 0.7). Four sequential awaits would have taken 0.5 + 0.8 + 0.7 + 1.5 = 3.5 s. If you awaited at blank 3, the page itself would block for 0.5 s before showing any fallback.
>
> Awaiting `params` is fine in this setup because it involves no slow query.

---

### Where the Model Breaks

**Cache Components turned on** (`cacheComponents: true` in `next.config.ts`). Fresh data must then be read behind a `<Suspense>` boundary, or be cached with `use cache` (caching is a separate topic). Uncached data outside a boundary is flagged by default, so version 0 is reported as a problem instead of being quietly slow. [nextjs](https://nextjs.org/docs/app/getting-started/caching)

**The status code is already sent.** Once streaming starts, the headers and status code cannot be changed. A query that fails at 3 s cannot turn the `200` into a `500`. Any check that must set the status has to finish before the first byte leaves. Do not rely on status codes alone to monitor streamed failures. [nextjs](https://nextjs.org/docs/app/guides/streaming)

**Sent is not the same as painted.**

- A proxy or CDN (a server sitting between yours and the user) may collect all chunks before forwarding them.
- Safari holds back a streamed response until it has 1024 bytes, which affects tiny demos. [nextjs](https://nextjs.org/docs/app/guides/streaming)
- React can group reveals, showing content at most once every 300 ms, so treat your timeline as server readiness with small differences on screen. [nextjs](https://nextjs.org/docs/app/guides/streaming)
- Some crawlers that cannot process streamed pages well are served differently by Next.js and may wait longer for the response.

**Build time versus request time.** Use `npm run dev` for this lab. In a production build with Cache Components off, a page whose only delays are timers can be rendered at build time, and you would see no fallbacks.

**Too many boundaries.** Each fallback that swaps to content of a different size makes the page jump. Give fallbacks a similar size, and group data that only makes sense together.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "I added `loading.tsx`, so the dashboard is faster now." In two or three sentences, say what is true, what is false, and what change would reduce the total time.

> [!check]- Answer & Why  
> True: users see feedback sooner. False: the data does not arrive any sooner, because the queries start and end at the same times. To reduce the total, start independent queries together (siblings or `Promise.all`). A truly dependent chain can only be shortened by making its queries faster or removing the dependency.

> [!question] 2. Draw a new timeline  
> List what is on screen at each moment.
>
> 
>
```tsx
async function Team({ statsPromise }: { statsPromise: Promise<string> }) {
  const team = await getTeam();                 // 2000 ms
  return (
    <>
      <h2>{team.name}</h2>
      <Suspense fallback={<p>S…</p>}><Stats statsPromise={statsPromise} /></Suspense>
      <Suspense fallback={<p>P…</p>}><Projects /></Suspense>  {/* awaits 1000 ms */}
    </>
  );
}

export default function Page() {
  const statsPromise = getStats();              // 500 ms
  return (
    <>
      <Suspense fallback={<p>T…</p>}><Team statsPromise={statsPromise} /></Suspense>
      <Suspense fallback={<p>N…</p>}><News /></Suspense>       {/* awaits 500 ms */}
    </>
  );
}
```

> [!check]- Answer & Why
>
| Time | On screen | Cause |
| --- | --- | --- |
| 0 s | `T…` and `N…` | The inner fallbacks do not exist yet because `Team` has not returned |
| 0.5 s | `T…` and news | `News` is independent |
| 2 s | Team name, stats, `P…` | Stats were ready at 0.5 s but sat inside the outer region: $\max(0.5, 2) = 2$ |
| 3 s | Projects added | Its query could not start until `Team` returned: 2 + 1 |
>
> To show projects at 2 s, start its promise in `Page` and pass it down, as with `statsPromise`.

> [!question] 3. Build it unaided  
> Create `app/account/[id]/page.tsx` with your own fake queries:
>
> - `getNotice()` takes 100 ms.
> - `getAccount(id)` takes 300 ms and returns `{ name, planId }`.
> - `getPlan(planId)` takes 400 ms.
> - `getInvoices(id)` takes 2500 ms.
>
> Requirements: an "Account" heading is sent immediately. Notice, name, plan, and invoices become ready at about 0.1, 0.3, 0.7, and 2.5 s. `tsc` passes in strict mode. Check your work with an edited `observe.mjs`.
>
> Then answer: if `getInvoices` fails at 2.5 s, can the response status become `500`?

> [!check]- Answer & Why
>
> 
>
```tsx
import { Suspense } from "react";
import { getNotice, getAccount, getPlan, getInvoices, type Account } from "@/lib/account";

type AccountProps = { accountPromise: Promise<Account> };

async function Notice() {
  return <p>{await getNotice()}</p>;
}
async function Name({ accountPromise }: AccountProps) {
  const account = await accountPromise;
  return <h2>{account.name}</h2>;
}
async function Plan({ accountPromise }: AccountProps) {
  const account = await accountPromise;
  const plan = await getPlan(account.planId);
  return <p>{plan}</p>;
}
async function Invoices({ id }: { id: string }) {
  const invoices = await getInvoices(id);
  return <ul>{invoices.map((i) => <li key={i}>{i}</li>)}</ul>;
}

export default async function AccountPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const accountPromise = getAccount(id);

  return (
    <main>
      <h1>Account</h1>
      <Suspense fallback={<p>Loading notice…</p>}><Notice /></Suspense>
      <Suspense fallback={<p>Loading name…</p>}><Name accountPromise={accountPromise} /></Suspense>
      <Suspense fallback={<p>Loading plan…</p>}><Plan accountPromise={accountPromise} /></Suspense>
      <Suspense fallback={<p>Loading invoices…</p>}><Invoices id={id} /></Suspense>
    </main>
  );
}
```
>
> This assumes `lib/account.ts` returns a string for the notice and plan, and a string array for invoices.
>
> **Why:** the only real chain is account then plan (0.3 + 0.4). Everything else starts at 0 s. The browser may reveal the 0.1 s and 0.3 s regions together because of reveal grouping.
>
> **Status:** no. The `200` left with the first chunk, long before 2.5 s.

---

### Retention Anchors

**Core primitives**

- `<Suspense fallback={…}>`: a region that may arrive late.
- `loading.tsx`: a file that puts a boundary around the page in its folder.
- Streaming: one response, many chunks, fallbacks swapped for content.
- `Promise.all` and unawaited promises: ways to overlap independent work.

**Causal edges**

- `await` before the next call → the next query starts later → waterfall.
- Parent awaits before returning a child → child starts later.
- Boundary above the waiting code → earlier paint, **same query duration**.
- Independent queries started together → total approaches the longest one.
- Real dependency chain → delays add up.

**Boundary conditions**

- First chunk sent → status code and headers are fixed.
- Cache Components on → uncached data outside Suspense is flagged by default.
- Buffering and reveal grouping → paint times can lag server readiness.
- `loading.tsx` does not cover the layout in its own folder.
