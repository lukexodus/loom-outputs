## Why Proxy and Layout Checks Are Not Enough

### Advance Organizer

**Domain map:** sessions (who is this?) → authorization (what may they do?) → data access layer (where it is enforced) → **this unit (why earlier checkpoints cannot replace it)**.

**Problem:** a check protects data only if every way of reaching the data passes through it. Two convenient places to put a check fail that test.

**Refreshers**

- **Authorization in the data access layer (ch07.it05):** the data access layer (DAL) is the server-only module through which data is read and written, and it checks the caller before acting.
- **File-system routing (ch04.it02):** folders under `app/` become URL segments, `layout.tsx` wraps the pages beneath it, and `[id]` folders capture values from the URL.
- **Server Actions (ch06.it02):** every `'use server'` function can be invoked by an HTTP POST from anyone.

**New terms**

| Term | Meaning |
| --- | --- |
| `proxy.ts` | A file at the project root (or in `src/`) whose function runs on the server *before* a matched request reaches your route. It was formerly named `middleware.ts`. |
| Matcher | The list of path patterns that decides which requests the proxy sees. |
| Optimistic check | A quick guess made from the cookie alone, without asking the database. |
| Entry point | Any URL or function that an outside request can reach. |
| Client navigation | Clicking a `<Link>`: the browser fetches new server output and updates the page without a full reload. |

**Assumed setup:** Next.js 16 or later (App Router), database-backed opaque session tokens, the `pg` Postgres client, and Zod 4. The helper `getSession()` from earlier units reads the cookie, hashes the token, looks up the session row, and returns `Session | null`:

```ts
export type Session = { userId: string; orgId: string; role: 'admin' | 'member' };
```

### Entry Prediction

> [!question] Commit to an answer before reading on  
> An app checks sessions in two places: `proxy.ts` redirects requests that have no `session` cookie, and `app/dashboard/layout.tsx` calls `getSession()` and redirects if it returns `null`. The invoices page queries the database with no check of its own.
>
> A user loads `/dashboard`. An administrator then deletes the user's session row. The user clicks the **Invoices** link. What appears?

> [!check]- Answer & Why  
> **The invoices appear.** The proxy sees that a cookie exists and lets the request through; it never asks whether the session is still valid. The dashboard layout is already on screen, so the server renders only the new page and the layout check does not run. The page has no check, so it returns the data.

### Intuition to Formalism

#### Concrete: the vulnerable app

```ts
// proxy.ts
import { NextRequest, NextResponse } from 'next/server';

export function proxy(request: NextRequest) {
  console.log('[proxy]', request.nextUrl.pathname);
  // Optimistic: asks only "is there a cookie?"
  if (!request.cookies.has('session')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  return NextResponse.next();
}

export const config = { matcher: ['/dashboard/:path*'] };
```

```tsx
// app/dashboard/layout.tsx
import Link from 'next/link';
import { redirect } from 'next/navigation';
import { getSession } from '@/lib/session';

export default async function Layout({ children }: { children: React.ReactNode }) {
  console.log('[layout] check');
  if (!(await getSession())) redirect('/login');
  return (
    <>
      <nav>
        <Link href="/dashboard">Home</Link> <Link href="/dashboard/invoices">Invoices</Link>
      </nav>
      {children}
    </>
  );
}
```

```tsx
// app/dashboard/page.tsx
export default function Home() {
  console.log('[page] home');
  return <h1>Home</h1>;
}
```

```ts
// lib/invoices.ts  (VULNERABLE: nobody is asked who they are)
import 'server-only';
import { pool } from './db';

export async function listAllInvoices() {
  const { rows } = await pool.query('SELECT id, total_cents FROM invoices');
  return rows;
}
```

```tsx
// app/dashboard/invoices/page.tsx
import { listAllInvoices } from '@/lib/invoices';

export default async function Invoices() {
  console.log('[page] invoices');
  const rows = await listAllInvoices();
  return <pre>{JSON.stringify(rows)}</pre>;
}
```

```ts
// app/api/invoices/route.ts
import { listAllInvoices } from '@/lib/invoices';

export async function GET() {
  return Response.json(await listAllInvoices());
}
```

#### Run it: watch which code executes

Start `npm run dev`, sign in, and watch the server terminal. The lines below are the expected result of the mechanism; the order of layout and page lines may vary.

| Step | Server log | What it shows |
| --- | --- | --- |
| 1. Load `/dashboard` | `[proxy] /dashboard`, `[layout] check`, `[page] home` | A full load runs all three. |
| 2. In `psql`: `DELETE FROM sessions;` | nothing | The session is now revoked. |
| 3. Click **Invoices** | `[proxy] /dashboard/invoices`, `[page] invoices` | **No layout line.** Data is shown. |
| 4. Reload the browser | proxy and layout lines, then a redirect to `/login` | Only a full load ran the layout check again. |

Now use `curl`, a terminal program that sends a single HTTP request with no browser involved:

```bash
curl -i http://localhost:3000/api/invoices
```

The matcher does not cover `/api`, so neither check runs, and an anonymous caller receives every invoice.

#### Representational: paths and checkpoints

```mermaid
flowchart TD
  H["Full page load"] --> P{"proxy.ts<br/>cookie present?"}
  N["Link click"] --> P
  A["Server Action POST<br/>to a matched path"] --> P
  R["GET /api/invoices<br/>outside matcher"] --> RH["Route handler"]
  P -->|full load only| L["Layout check"]
  P -->|full load or click| PG["Page"]
  P -->|action| AC["Action function"]
  L -.->|does not gate| PG
  PG --> D["DAL: who is asking,<br/>and may they?"]
  AC --> D
  RH --> D
  D --> DB[("Postgres")]
```

| Request path | Proxy runs? | Layout check runs before the data code? |
| --- | --- | --- |
| Full load of a dashboard page | Yes | It runs, but does not gate the page |
| Link click within the dashboard | Yes | No |
| Server Action POST | Only if the matcher covers the URL it is sent to | No |
| `/api/invoices` | No, with this matcher | No: layouts never wrap route handlers |

Every path meets at one place: the function that touches the data.

#### Abstract: the coverage rule

Let $R_{\text{data}}$ be the set of requests that can reach a data operation, and $R_{\text{check}}$ the set of requests that must pass a given check. That check is a sufficient guard only if

$$
R_{\text{data}} \subseteq R_{\text{check}}
$$

This is the subset idea you used for type assignability. A check *inside* the data function satisfies the rule by construction, provided that function is the only way to the data.

### First-Principles Mechanism & Misconceptions

#### Why the proxy is only an early redirect

**It is built to be cheap.** The proxy runs on every matched request, including **prefetches** (requests the browser makes for a link's destination before anyone clicks). The Next.js guide therefore says to read only the cookie there and avoid database checks. An opaque token carries no information, so a cookie-only check can learn just one thing: a cookie exists. `session=banana` passes. [nextjs](https://nextjs.org/docs/app/guides/authentication)

**Its coverage lives far from the data.** Server Actions are POSTs to the route that uses them, so a matcher that excludes a path also excludes the action calls on that path. Moving a component or editing a pattern can remove protection without any error. [nextjs](https://nextjs.org/docs/app/api-reference/file-conventions/proxy?utm_source=chatgpt.com)

**The framework layer itself has had holes.** A CVE is a public identifier for a security flaw. Next.js has had several that let requests get around this layer: CVE-2025-29927 allowed authorization checks in middleware to be bypassed; in May 2026, specially formed prefetch URLs could reach protected pages (CVE-2026-44575); and July 2026 brought another bypass affecting Turbopack apps with a single locale. Upgrade to patched releases, and keep a second check at the data so that the next flaw does not expose it. [GHSA f82v jwr5 mffw +2](https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw)

#### Why a layout is not a gate

A layout check fails for two independent reasons.

1. **It persists.** On client navigation, Next.js reuses the layouts shared by the old and new URL and renders only what changed. This is called **Partial Rendering**. As a result, the session is not rechecked on every route change. [nextjs](https://nextjs.org/docs/app/guides/authentication)
2. **It does not control its children.** The router renders route segments itself, so a layout that hides them does not stop them from running or from appearing in the RSC payload. [nextjs](https://nextjs.org/docs/app/guides/authentication)

The server learns which layouts to skip from the request. The `next-router-state-tree` header describes what the browser currently holds, and without it the server returns the full payload instead of a partial update. [Inference] Because the sender writes that header, a hand-built request can claim to hold a layout it never passed. This is the client trust boundary again. [nextjs](https://nextjs.org/docs/app/guides/cdn-caching)

#### Misconception 1: "The proxy protects every route and action"

> [!question] Predict  
> You widen the matcher to cover *every* path. Signed-in user A requests an invoice belonging to user B. Does the cookie-presence proxy stop it?

> [!check]- Answer & Why  
> **Refute:** No. A has a cookie, so the request passes. Wider coverage answers neither "is this session valid?" nor "does this row belong to this caller?"
>
> **Repair:** treat the proxy as a convenience that sends obviously signed-out visitors to `/login`. Authentication and object-level ownership are decided where the row is queried.

#### Misconception 2: "A layout check re-runs on every navigation beneath it"

> [!question] Predict  
> You load `/dashboard`, then click Invoices, Home, Invoices. How many `[layout] check` lines has the server printed in total?

> [!check]- Answer & Why  
> **One**, from the initial load.
>
> **Refute:** all three clicks stay beneath the same layout, so it is reused.
>
> **Repair:** a layout is shared *user interface*. It may ask the DAL for a user's name to display, but no page should depend on the layout having checked anything.

#### Defense in depth at the data

**Defense in depth** means using several independent checks so that one failure does not expose data. Independent is the important word: the DAL check must be complete on its own, as if the proxy and layouts did not exist.

| Layer | Job | If it is missing or bypassed |
| --- | --- | --- |
| Proxy | Early redirect | Worse user experience |
| Page or component | Choose what to show | Wrong or confusing screen |
| **DAL** | **Authenticate and authorize every operation** | **Data is exposed** |

#### Worked example: the repair

**Step 1: move the decision into the data function.** It takes no `userId` parameter, so no caller can ask for someone else's rows.

```ts
// lib/invoices.ts
import 'server-only';
import { z } from 'zod';
import { pool } from './db';
import { getSession } from './session';

const Invoice = z.object({ id: z.uuid(), totalCents: z.number().int() });
export type InvoiceDTO = z.infer<typeof Invoice>;

export type Denied = 'unauthenticated' | 'forbidden' | 'not_found';
export type Result<T> = { ok: true; value: T } | { ok: false; error: Denied };

export async function listMyInvoices(): Promise<Result<InvoiceDTO[]>> {
  const session = await getSession(); // authentication: asks the database
  if (!session) return { ok: false, error: 'unauthenticated' };

  const { rows } = await pool.query(
    // authorization: rows are scoped to the caller
    'SELECT id, total_cents AS "totalCents" FROM invoices WHERE owner_id = $1',
    [session.userId],
  );
  return { ok: true, value: z.array(Invoice).parse(rows) };
}
```

**Step 2: let each entry point translate the result.** The DAL returns a value rather than redirecting, because a page and an API need different responses.

```tsx
// app/dashboard/invoices/page.tsx
import { notFound, redirect } from 'next/navigation';
import { listMyInvoices } from '@/lib/invoices';

export default async function Invoices() {
  const result = await listMyInvoices();
  if (!result.ok) {
    if (result.error === 'unauthenticated') redirect('/login');
    notFound();
  }
  return <ul>{result.value.map((i) => <li key={i.id}>{i.totalCents / 100}</li>)}</ul>;
}
```

```ts
// app/api/invoices/route.ts
import { listMyInvoices, type Denied } from '@/lib/invoices';

const STATUS = {
  unauthenticated: 401,
  forbidden: 403,
  not_found: 404,
} as const satisfies Record<Denied, number>; // a new Denied member breaks the build

export async function GET() {
  const result = await listMyInvoices();
  if (result.ok) return Response.json(result.value);

  const status = STATUS[result.error];
  return Response.json(
    { title: result.error, status },
    { status, headers: { 'Content-Type': 'application/problem+json' } },
  );
}
```

**Step 3: keep the proxy, and delete the layout's redirect.** The proxy still gives signed-out visitors a fast redirect. The data is now safe whether or not it runs.

#### Faded example: complete the delete

> [!question] Fill blanks (1) to (6)  
> Rule: only an admin may delete an invoice, and only within their own organization.
>
> 
>
```ts
export async function deleteInvoice(id: string): Promise<Result<null>> {
  const session = await getSession();
  if (/* (1) */) return { ok: false, error: /* (2) */ };
  if (/* (3) */) return { ok: false, error: 'forbidden' };

  const { rowCount } = await pool.query(
    'DELETE FROM invoices WHERE id = $1 AND /* (4) */',
    [id, /* (5) */],
  );
  return rowCount === 1
    ? { ok: true, value: null }
    : { ok: false, error: /* (6) */ };
}
```

> [!check]- Answer & Why
>
> 1. `!session`: establish identity first.
> 2. `'unauthenticated'`: nobody is signed in.
> 3. `session.role !== 'admin'`: the role permission.
> 4. `org_id = $2`: the object-level check, made part of the delete itself.
> 5. `session.orgId`: taken from the server's session, never from form input.
> 6. `'not_found'`: from this caller's point of view, no such invoice exists.
>
> The role check alone would let an admin of one organization delete another's invoice.

The action stays thin: it validates input, calls the DAL, and reports the outcome.

```ts
// app/dashboard/invoices/actions.ts
'use server';
import { z } from 'zod';
import { deleteInvoice, type Denied } from '@/lib/invoices';

export type State = { error: Denied | 'invalid_input' } | null;

export async function removeInvoice(_prev: State, formData: FormData): Promise<State> {
  const id = z.uuid().safeParse(formData.get('id'));
  if (!id.success) return { error: 'invalid_input' };

  const result = await deleteInvoice(id.data);
  return result.ok ? null : { error: result.error };
}
```

#### Boundary conditions

- **The DAL must be the only door.** `server-only` blocks imports from client code, but any server file can still import `pool`. Run `grep -rn "lib/db" app` and treat each hit as a path that may skip your checks.
- **Build-time content has no per-visitor data call.** The guide suggests the proxy for protecting static routes that share data between users. Such a gate is only as strong as the proxy, so this course's default is to read sensitive data at request time through the DAL. [nextjs](https://nextjs.org/docs/app/guides/authentication)
- **Revocation does not erase the screen.** The DAL refuses the *next* read; content already delivered stays visible in the browser.
- **Presence checks can cause redirect loops.** If the proxy sends anyone with a cookie from `/login` to `/dashboard`, while the dashboard sends revoked sessions to `/login`, the browser bounces between them. Do not treat a cookie's existence as proof of being signed in.

### Contrasting Cases

| Design | Verdict | Deciding reason |
| --- | --- | --- |
| Presence-check proxy plus a DAL that authenticates and scopes rows | Safe, with early redirects | The guarantee is at the data. |
| No proxy, same DAL | Safe, with later redirects | The proxy was never the guarantee. |
| Proxy that verifies sessions in the database for all paths, unchecked queries | Unsafe | One distant gate, no ownership rule, and added database load on prefetches. |
| Layout check plus unchecked page query | Unsafe | The layout persists and does not gate the page. |
| Page check plus unchecked Server Action | Unsafe | The action is a separate entry point. |

**Non-example.** This action is defined for a page that checks the session, yet it deletes any invoice for any caller:

```ts
'use server';
import { pool } from '@/lib/db';

export async function deleteUnchecked(formData: FormData) {
  await pool.query('DELETE FROM invoices WHERE id = $1', [formData.get('id')]);
}
```

The query is parameterized, so the input cannot change the SQL. That protects the query's *structure* and says nothing about *permission*.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, give two independent reasons why a layout check does not protect the data of the pages beneath it.

> [!check]- Answer & Why  
> First, shared layouts are reused during client navigation, so the check does not re-run. Second, a layout does not control whether child segments render, so even when it does run it is not a gate. Fixing only the first reason would still leave the data exposed.

> [!question] 2. Discrimination  
> A cookie-presence proxy and a layout role check are in place. The DAL function is `getInvoices(userId: string)`, which returns that user's rows. The page passes it `userId` from the URL's query string. Is this defense in depth?

> [!check]- Answer & Why  
> **No.** The query is filtered, but by an identity the client chose. Anyone who gets past the earlier layers can name another user. The DAL must derive identity from the session itself and accept no caller-supplied `userId` as proof of who is asking. More layers in front do not repair a DAL that trusts its input.

> [!question] 3. Novel transfer  
> An HR app has a proxy with matcher `['/app/:path*']` that checks cookie presence, and `app/app/layout.tsx` requires the `hr` role. The page `app/app/people/[id]/page.tsx` and the handler `app/api/people/[id]/route.ts` both call `getPerson(id)`, which runs `SELECT * FROM people WHERE id = $1`. An `updateSalary` action has no check.
>
> (a) List the exposed paths. (b) Write `getPerson` so that HR may read anyone and other staff may read only themselves. (c) State the rule for `updateSalary`.

> [!check]- Answer & Why  
> **(a)** The API route is open to anyone, since it is outside the matcher and no layout wraps it. The page is open to any request carrying a cookie, because the layout is skipped on navigation and does not gate the page. The action is open to anyone who can POST to it.
>
> **(b)** Here the session's role type is `'hr' | 'staff'`, and a person's `id` is their user ID.
>
> 
>
```ts
const Person = z.object({ id: z.uuid(), name: z.string(), salaryCents: z.number().int() });
type PersonDTO = z.infer<typeof Person>;

export async function getPerson(id: string): Promise<Result<PersonDTO>> {
  const session = await getSession();
  if (!session) return { ok: false, error: 'unauthenticated' };
  if (session.role !== 'hr' && session.userId !== id) {
    return { ok: false, error: 'forbidden' };
  }
  const { rows } = await pool.query(
    'SELECT id, name, salary_cents AS "salaryCents" FROM people WHERE id = $1',
    [id],
  );
  if (rows.length === 0) return { ok: false, error: 'not_found' };
  return { ok: true, value: Person.parse(rows[0]) };
}
```
>
> Naming the columns, instead of `SELECT *`, keeps the returned DTO narrow. The `id` from the URL may say *which* record is wanted, but never *who* is asking.
>
> **(c)** The DAL write function must authenticate and require the `hr` role. The action validates both the ID and the amount, then calls that function.

> [!question] 4. Spiral link (routing and Server Actions)  
> (a) A user clicks from `/dashboard/settings/profile` to `/dashboard/settings/billing`. Each folder level above the pages has a layout. What must the server render anew? (b) The billing page renders its "Cancel plan" button only for admins. Is the cancel action protected?

> [!check]- Answer & Why  
> **(a)** Only the changed part, the billing page. The root, `dashboard`, and `settings` layouts are shared by both URLs and persist, along with any checks written inside them.
>
> **(b)** No. Hiding a button changes what is displayed, not what the server accepts. The action is its own entry point, so the DAL function it calls must check the session, role, and ownership.

### Retention Anchors

**Primitives**

- **Proxy:** early, optimistic redirect.
- **Layout:** persistent, shared user interface.
- **DAL:** the enforcement point.

**Causal edges**

- Proxy runs often → kept cheap → sees only the cookie → cannot establish validity.
- Matcher is separate from the data → a refactor or framework flaw opens a path → the data function needs its own check.
- Layout is shared between URLs → reused on navigation → its check does not re-run.
- Identity derived from the session inside the DAL → every caller inherits the check.

**Refuted**

- ~~The proxy protects every route and action.~~ It covers matched paths and, with a cookie-only check, proves nothing about identity or ownership.
- ~~A layout check re-runs on each navigation beneath it.~~ It is reused, and it never gates its children.

**One test for any new feature:** if the proxy and every layout vanished, could a stranger or the wrong user reach this data? The answer must be no.
