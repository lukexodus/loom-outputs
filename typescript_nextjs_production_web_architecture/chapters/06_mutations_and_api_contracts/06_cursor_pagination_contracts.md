## Cursor Pagination Contracts

### Advance Organizer

**Goal.** Build an endpoint that hands out a long list in small chunks, without repeating or losing rows while the data changes.

**Words you need**

| Term | Plain meaning |
| --- | --- |
| **Pagination** | Returning a long list in small chunks called **pages** |
| **Limit** | The maximum number of items in one page |
| **Query string** | The part of a URL after `?`, such as `?limit=2` |
| **Traversal** | Reading page 1, then the next page, and so on to the end |

**What you already have**

- A Route Handler is an HTTP contract: it defines which inputs it accepts, which status codes it returns, and what shape the body has.
- An index is a sorted lookup structure, and `EXPLAIN ANALYZE` shows whether a query actually uses it.

**When this procedure applies.** A list is too long for one response, rows may be added or removed while someone reads it, and "give me the next page" is enough. Feeds, comment threads, and activity logs fit this description.

---

> [!question] Entry Prediction  
> A feed shows the newest posts first, 2 per page. The posts, newest first, are **F, E, D, C, B, A**.
>
> The server computes page *n* by skipping the first `(n - 1) × 2` rows and returning the next 2. A reader loads page 1 and sees **F, E**.
>
> 1. Before the reader asks for page 2, a new post **G** is published. What does page 2 show?
> 2. In a separate run, **F** is deleted instead. What does page 2 show?

> [!check]- Answer & Why
>
> 1. The list is now G, F, E, D, C, B, A. Skipping 2 removes G and F, so page 2 is **E, D**. The reader sees **E twice**.
> 2. The list is now E, D, C, B, A. Skipping 2 removes E and D, so page 2 is **C, B**. The reader **never sees D**.
>
> **Why:** "skip 2" counts positions from the top. Inserting or deleting above the reader moves every later row to a different position.

### Conceptual Why + Worked Example

#### Step 1: Position versus bookmark

There are two ways to say where the next page starts.

| Approach | The client says | SQL idea | What a change above does |
| --- | --- | --- | --- |
| **Offset pagination** | "Skip 2 rows" | `LIMIT 2 OFFSET 2` | Shifts the page |
| **Cursor pagination** | "Continue after E" | `WHERE` rows sort after E | Nothing: E's sort values are unchanged |

A **cursor** is a bookmark that records the sort values of the last item the client received. This technique is also called *keyset* or *seek* pagination.

#### Step 2: See the offset bug yourself

Run this in `psql` (the Postgres command-line client) against your local container.

```sql
CREATE TABLE posts (
  id         integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title      text NOT NULL,
  status     text NOT NULL CHECK (status IN ('draft', 'published')),
  created_at timestamptz(3) NOT NULL DEFAULT now()  -- (3) = millisecond precision
);

INSERT INTO posts (title, status, created_at) VALUES
  ('A', 'published', '2026-12-24 09:00+00'),
  ('B', 'published', '2026-12-24 09:05+00'),
  ('C', 'published', '2026-12-24 09:05+00'),
  ('D', 'published', '2026-12-24 09:05+00'),
  ('E', 'published', '2026-12-24 09:10+00'),
  ('F', 'published', '2026-12-24 09:15+00');

-- Page 1: F, E
SELECT title FROM posts ORDER BY created_at DESC, id DESC LIMIT 2 OFFSET 0;

INSERT INTO posts (title, status, created_at)
VALUES ('G', 'published', '2026-12-24 09:20+00');

-- Page 2: E, D  (E repeats)
SELECT title FROM posts ORDER BY created_at DESC, id DESC LIMIT 2 OFFSET 2;
```

#### Step 3: Why `created_at` alone is not enough

> **Misconception:** "Ordering by `created_at` is stable, because time only moves forward."

B, C, and D share the same timestamp. This can happen with bulk imports, with several inserts in one transaction (`now()` returns the same value throughout), or by coincidence.

Start again from A–F and use a bookmark that holds only the time:

| Request | Condition | Result | Problem |
| --- | --- | --- | --- |
| Page 1 | none | F, E |  |
| Page 2 | `created_at < 09:10` | two of B, C, D, say D, C | Which two is not guaranteed |
| Page 3 | `created_at < 09:05` | A | **B is skipped** |

Switching to `<=` does not repair it. Page 3 would match B, C, and D again, so rows repeat, and the reader may never get past 09:05.

**The fix is a tie-breaker:** add a unique column as the last sort key. With `ORDER BY created_at DESC, id DESC`, no two rows ever tie, so there is exactly one order:

| Title | F | E | D | C | B | A |
| --- | --- | --- | --- | --- | --- | --- |
| `created_at` | 09:15 | 09:10 | 09:05 | 09:05 | 09:05 | 09:00 |
| `id` | 6 | 5 | 4 | 3 | 2 | 1 |

The bookmark must hold **both** values. Postgres can compare them as a pair:

```sql
(created_at, id) < ('2026-12-24 09:05+00', 3)
-- means: created_at < 09:05
--        OR (created_at = 09:05 AND id < 3)
```

It compares the first values, and looks at the second only on a tie. After C, this returns B then A, with nothing skipped.

#### Step 4: The cursor's round trip

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Route Handler
    participant DB as Postgres
    C->>S: GET /api/posts?limit=2
    S->>DB: Fetch 3 newest published rows
    DB-->>S: F, E, D
    S-->>C: items F and E, nextCursor made from E
    Note over C,S: The token is now outside the server and can be changed
    C->>S: GET /api/posts?limit=2&cursor=TOKEN
    S->>S: Decode and validate TOKEN
    S->>DB: Fetch 3 published rows after E
    DB-->>S: D, C, B
    S-->>C: items D and C, nextCursor made from C
```

The server asks for **one more row than the limit**. If that extra row arrives, there is a next page. The extra row is not returned yet.

#### Step 5: An opaque, validated cursor

**Opaque** means the client treats the cursor as a meaningless string: it stores it and sends it back, but never builds or reads it. That leaves you free to change what is inside.

To make the string, we turn an object into JSON and then into **base64url**, a reversible way of spelling data using only characters that are safe in a URL. It hides nothing, because anyone can decode it.

> **Misconception:** "My server created the cursor, so I can trust it when it comes back."

The returning string is ordinary request input. So the decoder is a parser from untrusted text to a trusted type, the same job as your earlier `unknown` → trusted parsers.

```ts
// lib/cursor.ts
import { z } from "zod";

const CursorSchema = z.strictObject({        // reject unexpected keys
  v: z.literal(1),                           // format version, for deploys
  createdAt: z.iso.datetime(),               // must be a real timestamp string
  id: z.number().int().positive().max(2_147_483_647), // fits Postgres integer
});
export type Cursor = z.infer<typeof CursorSchema>;

export function encodeCursor(cursor: Cursor): string {
  return Buffer.from(JSON.stringify(cursor), "utf8").toString("base64url");
}

export function decodeCursor(
  token: string,
): { ok: true; cursor: Cursor } | { ok: false } {
  let raw: unknown;                          // nothing is assumed yet
  try {
    raw = JSON.parse(Buffer.from(token, "base64url").toString("utf8"));
  } catch {
    return { ok: false };                    // bad input is an expected failure
  }
  const parsed = CursorSchema.safeParse(raw);
  return parsed.success ? { ok: true, cursor: parsed.data } : { ok: false };
}
```

#### Step 6: The query

This assumes your existing connection pool is exported from `lib/db.ts`.

```ts
// lib/posts.ts
import "server-only";
import { z } from "zod";
import { pool } from "./db";
import type { Cursor } from "./cursor";

const PostRow = z.object({ id: z.number().int(), title: z.string(), created_at: z.date() });
export type PostDTO = { id: number; title: string; createdAt: string };

export async function listPublishedPosts(limit: number, after?: Cursor) {
  const params: unknown[] = [limit + 1];       // one extra: "is there more?"
  let where = "status = 'published'";          // visibility rule lives HERE
  if (after) {                                 // page 1 has no bookmark
    params.push(after.createdAt, after.id);
    where += " AND (created_at, id) < ($2::timestamptz, $3::int)";
  }
  // `where` holds only text written above. Client values travel in `params`.
  const result = await pool.query(
    `SELECT id, title, created_at FROM posts
     WHERE ${where}
     ORDER BY created_at DESC, id DESC
     LIMIT $1`,
    params,
  );
  const rows = z.array(PostRow).parse(result.rows);   // check the row claim
  const items: PostDTO[] = rows.slice(0, limit).map((r) => ({
    id: r.id, title: r.title, createdAt: r.created_at.toISOString(),
  }));
  return { items, hasMore: rows.length > limit };
}
```

#### Step 7: The HTTP contract

| Input | Rule | On violation |
| --- | --- | --- |
| `limit` | Optional, 1 to 100, default 20 | 400 |
| `cursor` | Optional, must decode and validate | 400 |

| Output | Meaning |
| --- | --- |
| `items` | This page |
| `nextCursor: string` | Send this to get the next page |
| `nextCursor: null` | End of the list |

```ts
// app/api/posts/route.ts
import type { NextRequest } from "next/server";
import { z } from "zod";
import { decodeCursor, encodeCursor, type Cursor } from "@/lib/cursor";
import { listPublishedPosts, type PostDTO } from "@/lib/posts";

type PostPage = { items: PostDTO[]; nextCursor: string | null };
const Limit = z.coerce.number().int().min(1).max(100).default(20); // cap the work

function problem(slug: string, title: string) {
  return Response.json(
    { type: `/problems/${slug}`, title, status: 400 },
    { status: 400, headers: { "content-type": "application/problem+json" } },
  );
}

export async function GET(request: NextRequest) {
  const query = request.nextUrl.searchParams;
  // get() returns null when absent; undefined lets the default apply
  const limit = Limit.safeParse(query.get("limit") ?? undefined);
  if (!limit.success) return problem("invalid-limit", "Invalid limit");

  let after: Cursor | undefined;
  const token = query.get("cursor");
  if (token !== null) {
    const decoded = decodeCursor(token);
    // Never fall back to page 1: the client would silently receive repeats
    if (!decoded.ok) return problem("invalid-cursor", "Invalid cursor");
    after = decoded.cursor;
  }

  const { items, hasMore } = await listPublishedPosts(limit.data, after);
  const last = items.at(-1);                   // last RETURNED item, not the extra
  const body: PostPage = {
    items,
    nextCursor: hasMore && last
      ? encodeCursor({ v: 1, createdAt: last.createdAt, id: last.id })
      : null,
  };
  return Response.json(body);
}
```

#### Step 8: Run it and change the cursor

Reset the table with `TRUNCATE posts RESTART IDENTITY;`, insert A–F again, and start the app.

```bash
curl -i 'http://localhost:3000/api/posts?limit=2'               # F, E
curl -i 'http://localhost:3000/api/posts?limit=2&cursor=TOKEN'  # D, C
curl -i 'http://localhost:3000/api/posts?cursor=hello'          # 400
```

Insert G, or delete E, between the first two requests. Page 2 is still **D, C**. Deleting E is safe because the cursor holds E's *values*, so the row does not need to exist.

Now write your own cursor:

```bash
node -e 'console.log(Buffer.from(JSON.stringify({v:1,createdAt:"2099-01-01T00:00:00.000Z",id:1})).toString("base64url"))'
```

> [!question] Predict: does the server accept this handmade cursor, and is that a problem?

> [!check]- Answer & Why  
> It is **accepted**, because it has a valid shape. Validation proves that a value is well formed. It does **not** prove that your server created it.
>
> Here that is harmless: the cursor only chooses a starting point, and `status = 'published'` is still applied by the server. It would be a real flaw if the cursor carried `status` and the query used it, since a client could then ask for drafts. **Design rule:** a cursor may say *where to resume*, never *what the caller is allowed to see*.

#### Step 9: Check the query plan

Offset also costs more the deeper you go, because Postgres must still produce the rows it then throws away. Load enough data to see it:

```sql
TRUNCATE posts RESTART IDENTITY;
CREATE INDEX posts_feed_idx ON posts (status, created_at, id);

-- generate_series makes the numbers 1..100000, giving one post per minute
INSERT INTO posts (title, status, created_at)
SELECT 'post ' || n, 'published', timestamptz '2020-01-01 00:00+00' + n * interval '1 minute'
FROM generate_series(1, 100000) AS n;
ANALYZE posts;

EXPLAIN ANALYZE SELECT id FROM posts WHERE status = 'published'
ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 50000;

EXPLAIN ANALYZE SELECT id FROM posts WHERE status = 'published'
  AND (created_at, id) < (timestamptz '2020-02-01 00:00+00', 44640)
ORDER BY created_at DESC, id DESC LIMIT 20;
```

In the first plan, look for a step under `Limit` that handles at least 50,020 rows. In the second, expect an index scan (read backward) that returns about 20 rows. The index matches the filter first, then both sort keys, so Postgres can jump to the bookmark.

### Faded Example

Comments under one post are shown **oldest first**. Fill in blanks ① to ⑥. `CommentRow` validates `id`, `body`, and `created_at`, and the column is `timestamptz(3)`.

```ts
export async function listComments(postId: number, limit: number, after?: Cursor) {
  const params: unknown[] = [postId, /* ① */];
  let where = "post_id = $1";
  if (after) {
    params.push(after.createdAt, after.id);
    where += " AND (created_at, id) /* ② */ ($3::timestamptz, $4::int)";
  }
  const result = await pool.query(
    `SELECT id, body, created_at FROM comments
     WHERE ${where}
     ORDER BY /* ③ */
     LIMIT $2`,
    params,
  );
  const rows = z.array(CommentRow).parse(result.rows);
  const page = /* ④ */;
  const last = page.at(-1);
  const nextCursor = /* ⑤ */
    ? encodeCursor({ v: 1, createdAt: last.created_at.toISOString(), id: last.id })
    : null;
  return { page, nextCursor };
}
```

```sql
CREATE INDEX comments_page_idx ON comments ( /* ⑥ */ );
```

> [!question] Fill ① to ⑥, and say why ② differs from the posts feed.

> [!check]- Answer & Why
>
| Blank | Answer | Why |
| --- | --- | --- |
| ① | `limit + 1` | The extra row reveals whether another page exists |
| ② | `>` | Oldest first means "after the bookmark" is a **larger** pair |
| ③ | `created_at ASC, id ASC` | Unique order, in the same direction as `>` |
| ④ | `rows.slice(0, limit)` | The extra row is not part of this page |
| ⑤ | `rows.length > limit && last` | Also narrows `last` from possibly `undefined` |
| ⑥ | `post_id, created_at, id` | Equality filter first, then the sort keys |
>
> The general rule: `ASC` pairs with `>`, and `DESC` pairs with `<`. The comparison, the `ORDER BY`, and the cursor fields must describe the same order.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| User must jump to page 47 | A cursor needs the previous page's last item | Use offset if shifting is acceptable and the list is modest |
| Sort value changes (`updated_at`, vote count) | Rows cross the bookmark, causing repeats or skips | Sort by a value that never changes, or page over a saved copy |
| Sort column can be `NULL` | Comparisons become unknown and rows disappear | Require `NOT NULL` or design explicit null handling |
| Mixed directions (`created_at DESC, id ASC`) | A single pair comparison is wrong | Write `created_at < $1 OR (created_at = $1 AND id > $2)` |
| Client changes filter or sort | The old bookmark refers to a different list | Restart from page 1 |
| Cursor format changes during a deploy | Old tokens reach new code | Use `v`: accept the old version for a while, or return 400 and let clients restart |

#### The hidden precision trap

Plain Postgres `timestamptz` keeps **microseconds** (millionths of a second). A JavaScript `Date` keeps only **milliseconds** (thousandths).

Suppose the last row on a page is at `09:05:00.123900`. The cursor stores `09:05:00.123`. An unseen row at `09:05:00.123500` is older than the last row, so it belongs on the next page. But it is *newer* than the cursor, so a newest-first query **skips it**.

That is why this unit uses `timestamptz(3)`. For an existing microsecond column, select the timestamp as text (`created_at::text`) and carry that exact string in the cursor, with a schema that validates its format.

#### A cursor is not a frozen snapshot

Each request reads the data as it is *then*. New posts above the bookmark appear only after a refresh. A row can also land *below* the top but *above* your bookmark, or below it, after you have started: for example, a backdated import, or a slow transaction that commits late with an earlier timestamp. A row that lands above the bookmark is missed by this traversal. If a job must capture every row, such as billing, a feed cursor alone is not enough.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A shop lists products in one category, **cheapest first**, using `?category=mugs&limit=2`. The table `products` has `id`, `name`, `category`, and `price_cents`, all `NOT NULL`. Prices repeat.
>
> Data for `mugs` as (id, price_cents): (1, 900), (2, 500), (3, 900), (4, 900), (5, 1200).
>
> Without looking above, write:
>
> 1. The index.
> 2. The SQL for a page after the first.
> 3. The cursor schema.
> 4. The ids on every page and the cursor values after each.
> 5. What happens if product (6, 500) is added after page 1.

> [!check]- Answer & Why  
> **1. Index**
>
> 
>
```sql
CREATE INDEX products_list_idx ON products (category, price_cents, id);
```
>
> **2. Query**
>
> 
>
```sql
SELECT id, name, price_cents FROM products
WHERE category = $1 AND (price_cents, id) > ($2, $3)
ORDER BY price_cents ASC, id ASC
LIMIT $4;  -- limit + 1
```
>
> **3. Schema**
>
> 
>
```ts
const ProductCursor = z.strictObject({
  v: z.literal(1),
  priceCents: z.number().int().nonnegative().max(2_147_483_647),
  id: z.number().int().positive().max(2_147_483_647),
});
```
>
> **4. Trace**
>
| Page | ids | nextCursor holds |
| --- | --- | --- |
| 1 | 2, 1 | (900, 1) |
| 2 | 3, 4 | (900, 4) |
| 3 | 5 | `null` |
>
> **5.** (500, 6) sorts before the bookmark (900, 1), so this traversal does not show it, and page 2 is still 3, 4.
>
> **Why:** `id` makes equal prices orderable. `category` is read and validated from each request, so the cursor only records position. Prices can also change, so a repriced product may repeat or be skipped. Decide whether the shop can accept that.

> [!question] Transfer  
> A game leaderboard sorts by `score DESC, id DESC` and uses a correct cursor. Scores change every second. A player reports seeing one name twice and never seeing another. The bookmark is currently at score 70.
>
> Explain both symptoms. Then propose a design that gives stable pages.

> [!check]- Answer & Why  
> **Repeat:** a player already shown with score 90 drops to 40. They are now below the bookmark, so they appear again.
>
> **Skip:** a player not yet shown with score 50 rises to 90. They are now above the bookmark, so no later page includes them.
>
> A unique tie-breaker does not help. It gives a single order at *one moment*, but the order itself changes between requests.
>
> **Design:** periodically copy the rankings into a table such as `leaderboard_snapshot (snapshot_id, rank, player_id, score)`, unique on `(snapshot_id, rank)`. Put `snapshot_id` and the last `rank` in the cursor, and query `WHERE snapshot_id = $1 AND rank > $2 ORDER BY rank`. The rows of a saved snapshot never change. This also makes "jump to page 47" easy, since the starting rank can be calculated. The cost is that scores are slightly out of date, and old snapshots need cleanup.

### Retention Anchors

**Decision triggers**

- "The list changes while people read it" → use a cursor.
- "Users need numbered pages" → a plain cursor does not fit.
- "The sort value changes often" → pick another sort key or use a snapshot.

**Invariants** (things that must always hold)

1. The sort order ends in a unique column.
2. The cursor holds every sort key, at full precision.
3. The comparison direction matches the `ORDER BY` direction.
4. Every returning cursor is parsed before use.
5. Filters that control visibility come from the server's own logic, not the cursor.
6. The next cursor comes from the last **returned** row.

**Error traps**

- "`created_at` is unique enough." It is not guaranteed to be.
- "It is encoded, so users cannot change it." They can.
- "It passed validation, so we issued it." Validation checks shape only.
- "Invalid cursor? Just show page 1." Return 400 instead.
