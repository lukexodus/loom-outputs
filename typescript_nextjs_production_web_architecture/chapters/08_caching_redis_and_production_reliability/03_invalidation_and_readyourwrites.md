## Invalidation and Read-Your-Writes

### Advance Organizer

**Where you are:** Chapter 8 is about making an app fast without making it wrong. You can already cache a result. This unit is about what to do when the data behind that result changes.

**Two refreshers:**

- **Cache Components:** a function marked `'use cache'` saves its result under a key built from its arguments and captured values, and `cacheLife` sets how long that result may be reused.
- **Form actions:** a `'use server'` function receives `FormData`, and `useActionState` gives the form its typed result and pending flag.

**The problem:** a staff member changes a price and the database saves it, but the page still shows the old price because it is reading a saved copy.

**Two new words:**

- To **invalidate** a cache entry (one saved result) is to tell the server that the saved copy is no longer good.
- **Read-your-writes** means that after you save something, the next thing *you* see includes your change.

**Assumptions:** Next.js 16 or later with `cacheComponents: true`, and one running Next.js server process. Running several copies of the server needs extra coordination that this unit does not cover.

> [!question] Entry Prediction  
> The menu's latte price is cached with `cacheLife('hours')`. It is currently 500 cents.
>
> Ana (staff) saves 700. Ben already has the menu open in a tab. Cara opens the menu after the save.
>
> What does each person see if the save action **only** writes to Postgres? What changes if the action also calls `updateTag` on the right label? Write down your six answers.

> [!check]- Answer & Why
>
| Person | Database write only | Write, then `updateTag` |
| --- | --- | --- |
| Ana | 500 | 700 |
| Ben's untouched tab | 500 | **500** |
| Cara | 500 | 700 |
>
> Postgres and the cache hold separate copies. Writing one does not change the other. `updateTag` changes what the *server* does from now on. It cannot change a page that Ben's browser has already drawn.

---

### Concrete-to-Abstract Model

#### 1. A cache tag is a label on a saved result

A **cache tag** is a string you attach to a cache entry so you can find it later. The key and the tag do different jobs:

- The **key** answers "have I already computed this exact call?" Next.js builds it for you.
- The **tag** answers "which saved results does this change affect?" You choose it.

Put the tag names in one place, so readers and writers cannot drift apart through a typo:

```ts
// app/menu/tags.ts
export const tags = {
  menu: 'menu',
  item: (id: string) => `item:${id}`,
};
```

```ts
// app/menu/data.ts
import 'server-only';
import { cacheLife, cacheTag } from 'next/cache';
import { z } from 'zod';
import { pool } from '@/lib/db';
import { tags } from './tags';

const ItemRow = z.object({
  id: z.string(),
  name: z.string(),
  price_cents: z.number().int(),
});

export type MenuItem = { id: string; name: string; priceCents: number };

function toItem(raw: unknown): MenuItem {
  const row = ItemRow.parse(raw); // row types are claims until checked
  return { id: row.id, name: row.name, priceCents: row.price_cents };
}

export async function getMenu(): Promise<MenuItem[]> {
  'use cache';
  cacheLife('hours');
  cacheTag(tags.menu);
  const { rows } = await pool.query(
    'SELECT id, name, price_cents FROM menu_items ORDER BY name, id',
  );
  return rows.map(toItem);
}

export async function getItem(id: string): Promise<MenuItem | null> {
  'use cache';
  cacheLife('hours');
  cacheTag(tags.item(id));
  const { rows } = await pool.query(
    'SELECT id, name, price_cents FROM menu_items WHERE id = $1',
    [id],
  );
  return rows.length === 0 ? null : toItem(rows[0]);
}
```

| Saved call | Tag | Affected by a latte price change? |
| --- | --- | --- |
| `getMenu()` | `menu` | Yes, the list shows the price |
| `getItem('latte')` | `item:latte` | Yes |
| `getItem('mocha')` | `item:mocha` | No, so leave it cached |

Tags are matched exactly. They are case-sensitive and limited to 256 characters. Invalidating `Menu` does nothing to `menu`, and no error tells you so. [nextjs](https://nextjs.org/docs/app/api-reference/functions/revalidateTag.md)

#### 2. Two ways to invalidate

Both functions take a tag. They differ in what the **next request** is given.

|  | `updateTag(tag)` | `revalidateTag(tag, 'max')` |
| --- | --- | --- |
| Where you can call it | Server Actions only | Server Actions and route handlers |
| Next request for that data | Waits for a fresh result | Gets the old result at once, while a new one is computed behind it |
| Re-renders the writer's current page in the action response | Yes | No |
| Use when | The writer must see the change | A short delay is acceptable |

The second behavior is called **stale-while-revalidate**: serve the old (stale) copy now, and refresh it in the background.

In the documentation's terms, `updateTag` expires the data immediately, so the next request waits for fresh data. With `'max'`, the next request starts the refresh and receives the old content while it runs. [nextjs](https://nextjs.org/docs/app/api-reference/functions/updateTag.md)[nextjs](https://nextjs.org/docs/app/api-reference/functions/revalidateTag.md)

The second argument matters. The one-argument form `revalidateTag(tag)` is deprecated, and TypeScript rejects it. In a route handler, where `updateTag` is unavailable, `revalidateTag(tag, { expire: 0 })` expires the data immediately. [nextjs](https://nextjs.org/docs/app/api-reference/functions/revalidateTag.md)

#### 3. Trace one write

```mermaid
sequenceDiagram
    participant A as Ana's browser
    participant S as Next.js server
    participant C as Server cache
    participant D as Postgres
    participant O as Cara's browser
    participant B as Ben's open tab
    A->>S: POST Server Action (latte = 700)
    S->>D: UPDATE, then COMMIT
    D-->>S: committed
    S->>C: updateTag on menu and item:latte
    S->>C: re-render /menu, needs getMenu()
    C->>D: entry expired, read again
    D-->>C: 700
    C-->>S: 700
    S-->>A: action result plus new UI (700)
    O->>S: GET /menu
    S->>C: getMenu()
    C-->>S: 700
    S-->>O: page showing 700
    Note over B: sends no request, still shows 500
```

Now compare the two functions on the reads that follow:

| Moment | With `updateTag` | With `revalidateTag(..., 'max')` |
| --- | --- | --- |
| Ana's screen as the action returns | 700 | 500 |
| First later request for the menu (anyone) | Waits, gets 700 | Gets 500, refresh starts |
| Request after the refresh finishes | 700 | 700 |
| Ben's untouched tab | 500 | 500 |

`updateTag` is not private to Ana. It expires the server's entry, so **everyone's** next server request gets fresh data.

**The invariant (the rule that must always hold):**

$$
\text{commit} \rightarrow \text{invalidate} \rightarrow \text{read}
$$

A **commit** is the moment Postgres makes a write visible to other connections. If you invalidate after it, any cache refill that *starts* after the invalidation reads a database that already holds the new value.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: change a price

```ts
// app/menu/actions.ts
'use server';

import { updateTag } from 'next/cache';
import { z } from 'zod';
import { pool } from '@/lib/db';
import { requireStaff } from '@/lib/dal';
import { tags } from './tags';

const Input = z.object({
  id: z.string().min(1),
  priceCents: z.coerce.number().int().positive(), // form text -> number
});

export type PriceState = {
  status: 'idle' | 'saved' | 'invalid' | 'not_found';
};

export async function changePrice(
  _prev: PriceState,
  formData: FormData,
): Promise<PriceState> {
  await requireStaff();                                   // 1

  const parsed = Input.safeParse({                        // 2
    id: formData.get('id'),
    priceCents: formData.get('priceCents'),
  });
  if (!parsed.success) return { status: 'invalid' };
  const { id, priceCents } = parsed.data;

  const result = await pool.query(                        // 3
    'UPDATE menu_items SET price_cents = $1 WHERE id = $2',
    [priceCents, id],
  );
  if (result.rowCount !== 1) return { status: 'not_found' }; // 4

  updateTag(tags.menu);                                   // 5
  updateTag(tags.item(id));

  return { status: 'saved' };                             // 6
}
```

| Step | Why it is here |
| --- | --- |
| 1 | An action is a public POST endpoint, so check permission inside it. |
| 2 | Every argument is untrusted until parsed. |
| 3 | A single statement outside an explicit transaction commits by itself. When `await` resumes successfully, the write is committed. |
| 4 | Nothing changed, so there is nothing to invalidate. A thrown database error also skips step 5. |
| 5 | After the commit, expire **every** tag whose results show this price. |
| 6 | The response carries both this typed result and the re-rendered page. |

The form needs no cache code. No manual reload and no copying the new price into `useState`:

```tsx
const [state, formAction, pending] = useActionState(changePrice, {
  status: 'idle',
});
```

The page draws the price from server data, and `updateTag` delivers the new server data.

#### Faded example: you place the invalidation

`withTransaction` runs `BEGIN`, then your callback, then `COMMIT`. It runs `ROLLBACK` if the callback throws. Its promise resolves only after the commit.

```ts
// Inside a 'use server' file; permission check and parsing already done.
const found = await withTransaction(async (client) => {
  const r = await client.query(
    'UPDATE menu_items SET name = $1 WHERE id = $2',
    [name, id],
  );
  if (r.rowCount !== 1) return false;
  await client.query(
    'INSERT INTO menu_audit (item_id, new_name) VALUES ($1, $2)',
    [id, name],
  );
  // Position A
  return true;
});
// Position B
if (!found) return { status: 'not_found' };
// Position C
return { status: 'saved' };
```

> [!question] Fill the gap  
> At which position does the invalidation go? Which function do you call, on which tags, if the editor must see the new name immediately?

> [!check]- Answer & Why  
> **Position C:**
>
> 
>
```ts
updateTag(tags.menu);
updateTag(tags.item(id));
```
>
> - **A** is inside the transaction, before the commit. Other connections cannot see the new name yet.
> - **B** is after the commit, so it is not stale-unsafe, but it also throws away good cache entries when nothing changed.
> - **C** runs only after a committed, real change.
>
> Both the list and the detail result contain the name, so both tags are needed.

#### Misconception 1: "Revalidating a tag updates every open browser instantly"

It does not. HTTP works as request and response: your browser asks, then the server answers. Invalidation only changes the answer to a **future** request. It sends nothing to Ben.

This end-to-end test lets you watch that happen. Seed the latte at 500, then run it against `next build` followed by `next start`:

```ts
import { test, expect } from '@playwright/test';

test('writer sees the save, an open tab waits for reload', async ({ browser }) => {
  const ana = await browser.newPage(); // separate browser sessions
  const ben = await browser.newPage();
  await signInAsStaff(ana);            // your login helper

  await ben.goto('/menu');
  await expect(ben.getByTestId('price-latte')).toHaveText('500');

  await ana.goto('/menu');
  await ana.getByLabel('Latte price (cents)').fill('700');
  await ana.getByRole('button', { name: 'Save latte' }).click();
  await expect(ana.getByTestId('price-latte')).toHaveText('700');

  await expect(ben.getByTestId('price-latte')).toHaveText('500'); // unchanged
  await ben.reload();                                            // new request
  await expect(ben.getByTestId('price-latte')).toHaveText('700');
});
```

**A related edge:** the browser also keeps some page data for navigation within the app. `updateTag` clears that stored data in the client that called the action, not in Ben's. So if Ben clicks between pages, he may briefly see his browser's own copy. A full reload asks the server. [nextjs](https://nextjs.org/docs/app/api-reference/functions/updateTag.md)

#### Misconception 2: "Invalidating before the commit is the same as after"

Suppose a separate import script updates prices. It tells the app through a route handler:

```ts
// app/api/menu-changed/route.ts
import { revalidateTag } from 'next/cache';
import { requireImportCaller } from '@/lib/dal';
import { tags } from '@/app/menu/tags';

export async function POST(request: Request) {
  await requireImportCaller(request); // your check that rejects other callers
  revalidateTag(tags.menu, { expire: 0 });
  return new Response(null, { status: 204 });
}
```

The script calls it **before** committing:

| Order | Script | Cara's request | Cached value |
| --- | --- | --- | --- |
| 1 | `BEGIN`, update to 700 |  | 500 |
| 2 | Calls `/api/menu-changed` |  | expired |
| 3 |  | Cache reads Postgres, sees committed **500** | **500, newly saved** |
| 4 | `COMMIT` |  | 500 |
| 5 |  | Later visits | 500 until the lifetime ends or another invalidation |

The invalidation was used up at step 2, before there was anything new to read. Swap steps 2 and 4, and the refill reads 700.

**Why swapping lines inside one action may seem harmless:** current Next.js [applies a route handler's invalidations when the handler returns](https://github.com/vercel/next.js/issues/99566), and Server Actions similarly delay them . [Inference] This is internal behavior rather than the documented contract, so do not build on it. You still get the bug if the function returns before the commit (a missing `await`), or if another process sends the invalidation early. Writing **commit, then invalidate** is correct in every one of these cases. [github](https://github.com/vercel/next.js/issues/99566)

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> A teammate's action does this. Sometimes the old price stays on the menu for hours.
>
> 
>
```ts
pool.query('UPDATE menu_items SET price_cents = $1 WHERE id = $2', [p, id]);
updateTag(tags.menu);
return { status: 'saved' };
```
>
> Give the chain of events, then the fix.

> [!check]- Answer & Why  
> The query has no `await`, so the action returns without waiting for the commit. The tag can be expired while Postgres still holds the old price. The re-render or another request then refills the cache with that old price, and the write commits afterwards. Nothing invalidates the refilled entry, so it is reused.
>
> It happens only *sometimes* because the result depends on whether the write or the read gets there first.
>
> **Fix:** `await` the query, check `rowCount`, then call `updateTag` for both `tags.menu` and `tags.item(id)`. The missing item tag is a second bug. The missing `await` also means a failed write would still report `saved`.

> [!question] 2. Apply it somewhere new  
> A signed-in user changes their display name. It appears on their profile, cached with the tag `user:<id>`, which they must see immediately. It also appears in a site-wide "recent authors" sidebar, tagged `recent-authors`, where a delay is acceptable.
>
> Write the lines of the action from the permission check to the return. Where does the user ID come from?

> [!check]- Answer & Why
>
> 
>
```ts
const { userId } = await requireUser();   // from the session, not the form
const parsed = DisplayName.safeParse(formData.get('displayName'));
if (!parsed.success) return { status: 'invalid' };

await pool.query(
  'UPDATE users SET display_name = $1 WHERE id = $2',
  [parsed.data, userId],
);

updateTag(`user:${userId}`);
revalidateTag('recent-authors', 'max');
return { status: 'saved' };
```
>
> A user ID taken from the form would let someone rename another user. The profile needs read-your-writes, so it gets `updateTag`. The sidebar tolerates delay, so other visitors need not wait for it.
>
> **Consequence:** if the sidebar is on the same page, the writer may see their new name in the profile and the old one in the sidebar. If that is unacceptable, the sidebar needs `updateTag` too. In real code, define both tag names in your shared `tags` object.

> [!question] 3. Find the boundary  
> Someone corrects a price directly in the Postgres command line and commits. What do new visitors see, and why?

> [!check]- Answer & Why  
> They can keep seeing the old price until the entry's lifetime leads to a refresh. The cache does not watch the database. A write that bypasses your code invalidates nothing. After committing, something must call an authorized route handler that invalidates the affected tags, here both `menu` and that item's tag.

---

### Retention Anchors

**Core primitives**

- `cacheTag(tag)` labels a saved result, inside `'use cache'`.
- `updateTag(tag)` is for Server Actions: the next request waits for fresh data.
- `revalidateTag(tag, 'max')` serves old data once more while refreshing.
- `revalidateTag(tag, { expire: 0 })` is the immediate option for route handlers.

**Causal chain**

- Write → **commit** → invalidate every affected tag → next request computes a fresh result.
- Invalidate too early → a refill can save the old value → it gets reused.

**Boundary conditions**

- Invalidation affects the server cache. It pushes nothing into open tabs.
- Another user's browser may still hold its own copy while they navigate.
- Only entries carrying the exact tag are affected.
- Writes made outside your app invalidate nothing by themselves.
- This model assumes one server process.

**One-line recall:** *Commit, then invalidate; choose by whether the next reader may see old data.*
