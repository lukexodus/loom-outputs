## Cache Components: Static Shells and 'use cache'

### Advance Organizer

**Where you are.** You know that a **cache** stores a result under a **key** and may reuse it while it is fresh enough (ch08.it01). `<Suspense>` lets the server send a placeholder first and stream the slow part later (ch04.it04). The data access layer checks who is asking before it returns private data (ch07.it05).

**The problem.** A shop page has a title that never changes, a product list that changes now and then, and a greeting that differs per person. In ch04.it01, static or server rendering looked like a choice for a whole page. Here you choose **region by region**.

**Three new ideas:**

1. The **prerendered shell** versus request-time content. To *prerender* means to render before any visitor asks. The *shell* is the part of the page produced that way.
2. **`'use cache'` keys.** A *directive* is a special string that changes how Next.js treats the code. This one says "store this function's result and reuse it."
3. **`cacheLife` profiles**, which say how old a stored result may get.

**Stated assumptions.** This unit uses Next.js 16 with Cache Components turned on, running as one Node.js server that you start yourself.

> [!question] Entry Prediction  
> A shop page has three regions:
>
> - a heading written directly in the code,
> - a product list marked `'use cache'`,
> - a greeting, "Hi, *name*", based on the visitor's cookie.
>
> Ana loads the page. Ten seconds later Ben loads it.
>
> 1. Which regions could Ben receive that were computed *before he arrived*?
> 2. What happens if you move the cookie reading *inside* a `'use cache'` function?
>
> Write your answer before opening the next block.

> [!check]- Answer & Why
>
> 1. The heading and the product list. Neither depends on who is asking, so one result serves everyone. The greeting depends on Ben's cookie, which does not exist on the server until his request arrives.
> 2. It is an error. A shared cached result can be handed to many visitors, so Next.js does not let it read one visitor's cookies.

### Concrete-to-Abstract Model

#### The grounded case

Create a project with `npx create-next-app@latest shop` and accept the recommended defaults. Check the configuration:

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true, // the docs say to set this; it concerns link preloading
};

export default nextConfig;
```

Add a stand-in database, so that no Postgres setup is needed:

```ts
// lib/store.ts
import "server-only";

export type User = { id: string; name: string };

// Demo only. Real session tokens are random, and you store only their hash.
const sessions = new Map<string, User>([
  ["demo-ana", { id: "u1", name: "Ana" }],
  ["demo-ben", { id: "u2", name: "Ben" }],
]);

export function findUserByToken(token: string | undefined): User | null {
  return token ? (sessions.get(token) ?? null) : null;
}

export async function queryProducts() {
  console.log("DB: queryProducts");
  return [
    { id: "p1", name: "Mug", price: 8 },
    { id: "p2", name: "Notebook", price: 5 },
  ];
}

export async function queryOrderCount(userId: string) {
  console.log("DB: queryOrderCount", userId);
  return userId === "u1" ? 3 : 0;
}
```

Now the page:

```tsx
// app/shop/page.tsx
import { Suspense } from "react";
import { cookies } from "next/headers";
import { cacheLife } from "next/cache";
import { findUserByToken, queryProducts } from "@/lib/store";

async function ProductList() {
  "use cache";            // store the result
  cacheLife("hours");     // how old it may get

  const products = await queryProducts();
  const computedAt = new Date().toISOString();
  return (
    <section>
      <ul>
        {products.map((p) => (
          <li key={p.id}>{p.name}: ${p.price}</li>
        ))}
      </ul>
      <small>List computed at {computedAt}</small>
    </section>
  );
}

async function Greeting() {
  const token = (await cookies()).get("session")?.value; // needs a real request
  const user = findUserByToken(token);
  const now = new Date().toISOString();
  return <p>{user ? `Hi, ${user.name}` : "Hi, guest"} (at {now})</p>;
}

export default function ShopPage() {
  return (
    <main>
      <h1>Corner Shop</h1>
      <ProductList />
      <Suspense fallback={<p>Checking who you are…</p>}>
        <Greeting />
      </Suspense>
    </main>
  );
}
```

#### What happens, and why

| Step | When | What happens | Why |
| --- | --- | --- | --- |
| 1 | Build | The `<h1>` is rendered | It needs no data |
| 2 | Build | `ProductList` runs and its result is stored | It needs nothing from a visitor |
| 3 | Build | `Greeting` stops at `cookies()` | No visitor exists yet |
| 4 | Build | The `<Suspense>` fallback goes into the shell | It holds the greeting's place |
| 5 | Request | The shell is sent immediately | It is already made |
| 6 | Request | `Greeting` runs and streams into the placeholder | Now there is a cookie to read |

```mermaid
flowchart TD
  subgraph BUILD["Build time: no visitor exists"]
    H["Heading: needs no data"] --> S["Static shell"]
    P["ProductList: use cache, no visitor data"] --> S
    F["Greeting fallback"] --> S
  end
  subgraph REQ["Request time: once per visit"]
    S -->|"1. sent first"| B["Visitor's browser"]
    C["This visitor's cookie"] --> G["Greeting runs"]
    G -->|"2. streamed into the fallback's place"| B
  end
```

This mix of a ready-made shell and streamed pieces is called Partial Prerendering. [nextjs](https://nextjs.org/docs/app/getting-started/caching?ref=ihatereading.in)

#### Run it

```bash
npm run build      # the route table should mark /shop with ◐ (partial prerender)
npm run start
curl -s -H "Cookie: session=demo-ana" http://localhost:3000/shop | grep -o 'Hi, [A-Za-z]*'
curl -s -H "Cookie: session=demo-ben" http://localhost:3000/shop | grep -o 'Hi, [A-Za-z]*'
```

Each command should print that person's greeting, possibly more than once. In a browser, add the `session` cookie with developer tools and use a private window for the second user. Ana and Ben see the **same list timestamp** and **different greeting timestamps**.

Test this with `build` and `start`. The development server (`npm run dev`) does extra cache refreshing while you edit, so it can mislead you.

#### The model: two questions per region

Ask: **(a)** can it be made without knowing the visitor or the request? **(b)** may the result be reused?

| Label | Meaning | In the shell? |
| --- | --- | --- |
| **Prerendered** | Plain output that needs no data loading | Yes |
| **Cached** | `'use cache'` result, stored under a key | Yes, if it needs no request data. Otherwise it is filled in at request time |
| **Per-request** | Runs again for every request, inside `<Suspense>` | No, only its fallback |

> **Invariant:** everything in the shell must be right for *every* visitor. Everything that changes a cached result *between callers* must be in its key.

#### How old may it get? `cacheLife`

A lifetime has three timing numbers: [nextjs](https://nextjs.org/docs/app/api-reference/functions/cacheLife)

- **`stale`**: how long the *browser* may reuse its copy, when moving between pages, without asking the server.
- **`revalidate`**: after this age, the next request still gets the old copy at once, and the server builds a new one in the background.
- **`expire`**: after this long with no requests, the next visitor waits for a new result.

```text
ProductList with "hours" (revalidate 1 hour, expire 1 day)

made 09:00            10:00                              (much later)
|---- reuse -------|--- next request: OLD copy now, ---|--- after 1 day with no
                            new copy built behind it           requests: wait for NEW
```

| Profile | stale | revalidate | expire |
| --- | --- | --- | --- |
| `default` | 5 min | 15 min | never |
| `seconds` | 30 s | 1 s | 1 min |
| `minutes` | 5 min | 1 min | 1 hour |
| `hours` | 5 min | 1 hour | 1 day |
| `days` | 5 min | 1 day | 1 week |
| `weeks` | 5 min | 1 week | 30 days |
| `max` | 5 min | 30 days | 1 year |

If you omit `cacheLife`, you get `default`. Write it anyway, so a reader can see the lifetime. Very short lifetimes change the labeling: an `expire` under 5 minutes, or a `revalidate` of zero, keeps the result out of the prerender. So `seconds` behaves as a request-time hole and needs `<Suspense>`. [nextjs](https://nextjs.org/docs/app/api-reference/functions/cacheLife)

Choose a profile by asking **"how old can this be before someone is harmed or annoyed?"**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a cached result for each user

Goal: show each signed-in user an order count. It may be briefly old.

```tsx
// add to app/shop/page.tsx; also import queryOrderCount
async function getOrderCount(userId: string) {
  "use cache";
  cacheLife("minutes");
  return queryOrderCount(userId);
}

async function OrderBadge() {
  const token = (await cookies()).get("session")?.value; // 1. read outside the cache
  const user = findUserByToken(token);                   // 2. verify on every request
  if (!user) return null;
  const count = await getOrderCount(user.id);            // 3. pass the verified id
  return <p>Orders: {count}</p>;
}

// in ShopPage:
// <Suspense fallback={<p>Loading orders…</p>}><OrderBadge /></Suspense>
```

**Why each step:**

1. A cached scope cannot read cookies, so read them outside it.
2. The cookie is untrusted input. The session lookup turns it into a verified identity, and this check is never skipped because of a cache.
3. `user.id` becomes part of the key. It comes from the session, **not** from a URL or form field the visitor controls.

**Trace**, assuming the entries are still held and under a minute old:

| Call | Key includes | Outcome |
| --- | --- | --- |
| Ana: `getOrderCount("u1")` | `"u1"` | Miss: runs, stores 3 |
| Ben: `getOrderCount("u2")` | `"u2"` | Miss: runs, stores 0 |
| Ana reloads | `"u1"` | Hit: 3, no `DB:` log |

This region is **cached but not in the shell**, because its argument is only known during a request.

#### What goes into the key

Next.js builds the key from an ID for the function, its arguments or props, a fingerprint of its code, and environment variables it reads. A rule of thumb for your own data: [nextjs](https://nextjs.org/docs/app/api-reference/directives/use-cache)

| Value used inside the function | In the key? |
| --- | --- |
| Argument or prop | **Yes** |
| Variable from an enclosing function (a closure) | **Yes**, captured automatically |
| Variable declared at the top level of a file | **No** |
| Rows currently in the database | **No**, which is why results get old |
| `cookies()`, `headers()` | Not allowed at all [nextjs](https://nextjs.org/docs/app/api-reference/directives/use-cache) |

Arguments are compared by their **content**, after being *serialized* (converted to a storable form). Pass simple values such as strings and plain objects. Class instances are not supported. [nextjs](https://nextjs.org/docs/app/api-reference/directives/use-cache)

#### Faded practice: recommendations

Show each user recommendations. They are recalculated nightly, and being a day behind is acceptable. Assume `queryRecommendations(userId): Promise<string[]>` exists.

```tsx
async function getRecommendations(/* ① */) {
  /* ② */
  cacheLife(/* ③ */);
  return queryRecommendations(userId);
}

async function Recommendations() {
  const token = (await cookies()).get("session")?.value;
  const user = findUserByToken(token);
  if (!user) return null;
  const items = await getRecommendations(/* ④ */);
  return <ul>{items.map((i) => <li key={i}>{i}</li>)}</ul>;
}

// ⑤ How must ShopPage render <Recommendations />?
```

> [!question] Fill ① to ⑤, then label the region  
> Also explain why `'use cache'` does not go on `Recommendations` itself.

> [!check]- Answer & Why
>
> - ① `userId: string`, so that each user gets a separate key.
> - ② `"use cache";`
> - ③ `"days"`, which refreshes on the scale the product can tolerate. It is not an exact 24-hour guarantee: the first request after that age still gets the old copy.
> - ④ `user.id`, the verified identity.
> - ⑤ `<Suspense fallback={<p>Finding ideas…</p>}><Recommendations /></Suspense>`
>
> **Label:** cached per user, filled in at request time, not in the shell. `Recommendations` reads cookies, so it cannot itself be a shared cached scope.

#### Misconception 1: "Next.js caches every `fetch` by default"

**It does not.** Older App Router versions (13 and 14) did cache `fetch` by default, so older tutorials say this. With Cache Components, data is loaded fresh unless you choose to cache it. [nextjs](https://nextjs.org/docs/app/getting-started/caching?ref=ihatereading.in)

| You write | Result |
| --- | --- |
| `fetch` inside `'use cache'` | Reused as part of that function's result |
| `fetch` in a component inside `<Suspense>` | Runs at request time |
| `fetch` with neither | Next.js reports an error that asks you to choose |

#### Misconception 2: "Caching a personalized component is safe, since each user sees their own page"

The cache does not know who is looking. It only knows **keys**. Predict this broken code:

```tsx
let currentName = "";               // ❌ one variable shared by ALL requests

async function Welcome() {
  "use cache";
  cacheLife("minutes");
  return <p>Welcome back, {currentName}</p>;
}

async function Personal() {
  const token = (await cookies()).get("session")?.value;
  currentName = findUserByToken(token)?.name ?? "guest";
  return <Welcome />;
}
```

> [!question] Ana loads the page, then Ben, a few seconds later. What does Ben see?

> [!check]- Answer & Why  
> **"Welcome back, Ana".** `Welcome` has no arguments, and a top-level variable is not part of the key, so there is one entry for everyone. Ana's request filled it.
>
> Each user has their own browser, but both are served from the **same server-side store**.
>
> **Fix:** make the dependency visible: `Welcome({ name }: { name: string })`, called as `<Welcome name={user.name} />`. For private data, key by the unique `user.id`, not by a name that two people can share.

### Exit Check (Production & Transfer)

Attempt all three without scrolling up.

> [!question] 1. Label a new page  
> A news page has: (a) a fixed masthead, (b) top headlines, the same for everyone, where a few minutes old is fine, (c) the reader's saved articles, which must be current, (d) a "readers online right now" number held in a server variable.
>
> Label each and say how you implement it. Then say what two readers see that is the same, and what differs.

> [!check]- Answer & Why
>
> - **(a) Prerendered.** Plain JSX.
> - **(b) Cached, in the shell.** `'use cache'` with `cacheLife("minutes")`, no user argument.
> - **(c) Per-request.** Read the session, check it, query without `'use cache'`, wrap in `<Suspense>`.
> - **(d) Per-request.** Put `await connection()` (imported from `next/server`; it means "wait for a real request") before reading the variable, inside `<Suspense>`. Without it, a plain synchronous read can run during the build and freeze the number into the shell. `<Suspense>` alone does not make work happen per request.  
>   [nextjs](https://nextjs.org/docs/app/getting-started/caching?ref=ihatereading.in)  
>   Both readers see the same masthead and, while they share one cache entry, the same headlines. Saved articles differ. The online number reflects the moment of each request.

> [!question] 2. Explain a timeline  
> `ProductList` uses `"hours"`. Its entry was made at 09:00. A price changes in the database at 09:10. Full page loads happen at 09:30, 10:05 and 10:06. What price does each show, and why?

> [!check]- Answer & Why
>
> - **09:30: old.** The entry is under an hour old, and database changes are not part of the key.
> - **10:05: old.** The entry has passed `revalidate`, so this request gets the old copy and starts a background refresh.
> - **10:06: new**, provided the refresh finished successfully.
>
> So "`hours`" does not mean "never more than one hour old". Do not charge a customer from a cached price. Checkout should read the price from the database.

> [!question] 3. Review this before production
>
> 
>
```ts
async function getProjectFor(projectId: string, viewerId: string) {
  "use cache";
  cacheLife("days");
  if (!(await isMember(projectId, viewerId))) return null;
  return loadProject(projectId);
}
```
>
> The key includes both IDs. Is it safe? Ben is removed from the project today. What can happen, and how do you fix it?

> [!check]- Answer & Why  
> Users do not share entries, but it is **still unsafe**. The *permission decision* is cached along with the data. After removal, Ben can keep receiving the project. Even after one day, his next request can still get the old "allowed" result while a refresh runs. If he is the only user of that key and is away for three days, that can happen on day three.
>
> **Fix:** check permission on every request and cache only the data:
>
> 
>
```ts
async function loadProjectCached(projectId: string) {
  "use cache";
  cacheLife("days");
  return loadProject(projectId);
}

// In the data access layer. viewerId comes from the verified session.
export async function getProjectFor(projectId: string, viewerId: string) {
  if (!(await isMember(projectId, viewerId))) return null;
  return loadProjectCached(projectId);
}
```
>
> Do not export `loadProjectCached`, so no caller can skip the check. Members now share one entry. The project *content* can still be old, so pick a lifetime that the product accepts.

### Retention Anchors

**Core primitives**

- **Shell:** produced before the request, so it must suit every visitor.
- **`'use cache'`:** stores an async function's or component's result under a key.
- **`cacheLife`:** `stale` (browser reuse), `revalidate` (refresh in background), `expire` (stop serving old after idle time).
- **`<Suspense>`:** holds a place for content that arrives at request time.

**Causal edges**

- Needs cookies or headers → unknown at build → read outside the cache, behind `<Suspense>`.
- Value missing from the key → different callers share one result → wrong or leaked output.
- Permission check inside the cache → the decision gets old → removed users keep access.
- Background refresh → the request that triggers it still sees the old copy.

**Boundary conditions**

- `params` and `searchParams` are also request data unless the URL values are known at build.
- A stored entry may be reused, but **reuse is not promised**. A restart empties server memory, and some hosting setups do not keep results computed at request time. Your code must be correct with or without a hit. [nextjs](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- A separate variant, `'use cache: private'`, can read cookies. It is outside this unit, and the rules above are about shared `'use cache'`. [nextjs](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- So far, only **time** refreshes a result. The next unit covers what to do when your own app changes the data and the user must see it.
