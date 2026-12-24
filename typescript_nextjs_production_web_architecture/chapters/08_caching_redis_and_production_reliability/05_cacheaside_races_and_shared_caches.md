## Cache-Aside, Races, and Shared Caches

### Advance Organizer

**Where you are.** You can cache data, tag it, invalidate it after a commit, and use Redis. This unit asks what happens when those steps from different requests overlap.

**Refreshers.**

- *Invalidation and read-your-writes:* you discard cached data after the source commits, so the person who made a change sees it next.
- *Redis expiry and atomicity:* a key can expire after a TTL (time to live), and a single command or script runs with nothing else in the middle.

**Terms used here.**

| Term | Plain meaning |
| --- | --- |
| Source of truth | The place whose answer counts, here Postgres |
| Hit / miss | The cache has the value / does not have it |
| Fill | Writing a value into the cache after a miss |
| Instance | One running copy of your server process |
| Load balancer | A program that spreads incoming requests across instances |

**Problem solved.** A cache can keep serving an old price although your write code invalidated it. You will learn to find the ordering that causes this, limit the damage, and keep many misses from overwhelming the database.

> [!question] Entry Prediction  
> Product 7 costs 1000 cents. A reader misses the cache and loads it from Postgres. A writer changes the price to 1200, commits, and then deletes the cache key.
>
> 1. After **both** requests finish, can the cache still hold 1000? If so, in what order did the steps happen?
> 2. Two instances each cache in their own `Map`. Instance A handles the write and deletes its entry. What does instance B serve?

> [!check]- Answer & Why
>
> 1. **Yes.** The reader loads 1000, the writer commits and deletes, and then the reader stores 1000. The delete ran *before* there was anything to delete.
> 2. **B can still serve 1000.** A `Map` lives in one process's memory, so A's delete cannot touch it.

### Concrete-to-Abstract Model

#### The pattern: cache-aside

**Cache-aside** means your application manages the cache itself, beside the database:

1. Look in the cache. On a hit, return the value.
2. On a miss, read the database.
3. Fill the cache with a TTL, then return the value.

A write commits to the database first and then deletes the key.

#### Run the race

Save this as `race.ts`. Two `Map`s stand in for Postgres and Redis, and a paused promise forces the bad ordering every time. TTL is left out so you can see the race alone.

```ts
import { test } from "node:test";
import assert from "node:assert/strict";

const db = new Map([["7", 1000]]);        // stands in for Postgres
const cache = new Map<string, number>();  // stands in for Redis

async function getPrice(id: string, beforeFill?: Promise<void>): Promise<number> {
  const hit = cache.get(id);
  if (hit !== undefined) return hit;
  const price = db.get(id);               // miss: read the source
  if (price === undefined) throw new Error("no such product");
  await beforeFill;                       // test hook: pause here
  cache.set(id, price);                   // fill
  return price;
}

function setPrice(id: string, price: number): void {
  db.set(id, price);                      // "commit"
  cache.delete(id);                       // then invalidate
}

test("a late fill leaves stale data cached", async () => {
  const pause = Promise.withResolvers<void>();
  const slowRead = getPrice("7", pause.promise); // reads 1000, pauses
  setPrice("7", 1200);                           // deletes nothing
  pause.resolve();                               // reader stores 1000
  await slowRead;
  assert.equal(await getPrice("7"), 1000);       // stale
  assert.equal(db.get("7"), 1200);               // truth
});
```

Run `node --test race.ts` (Node 22.18 or newer runs this TypeScript file directly). The test **passes**, which proves the bug exists.

#### The same race as a picture

This is the **stale-fill race**: a reader fills the cache with data that became old while the reader was holding it.

```mermaid
sequenceDiagram
  participant R as Reader
  participant C as Cache
  participant D as Postgres
  participant W as Writer
  R->>C: GET product 7
  C-->>R: miss
  R->>D: SELECT price
  D-->>R: 1000
  W->>D: UPDATE to 1200 and COMMIT
  W->>C: DEL product 7 (nothing there)
  R->>C: SET 1000 (late fill)
  Note over C,D: Cache says 1000, Postgres says 1200
```

This is the interleaving you met in async code. Every `await` lets other work run, and the reader has one between its database read and its fill. Row locks and transactions in Postgres do not cover that later Redis write.

**A TTL bounds the damage.** With a 60-second TTL, the wrong entry dies at most 60 seconds after it is *stored*. It does not prevent the wrong entry.

#### Where does the cache live?

A **per-instance cache** lives in one process's memory. A **shared cache** is one service that every instance talks to, such as Redis.

```mermaid
flowchart TB
  subgraph A[Instance A]
    MA[("A's private Map")]
  end
  subgraph B[Instance B]
    MB[("B's private Map")]
  end
  LB[Load balancer] --> A
  LB --> B
  A --> R[("Redis: shared cache")]
  B --> R
  A --> P[("Postgres: source of truth")]
  B --> P
```

**The invariant** (the rule that must always hold):

> Store a value only if no invalidation has happened since before you read it. Give every entry a TTL. Invalidate everywhere the value is stored.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: a version check

**Idea.** Keep a counter per product, called its **version**. Every write increases it. A reader notes the version *before* reading the database and fills only if the number is unchanged.

Change `race.ts` like this:

```ts
const versions = new Map<string, number>();

// in getPrice, right after the miss:
const seen = versions.get(id) ?? 0;       // 1. note the version FIRST
const price = db.get(id);                 // 2. then read
// ...existing undefined check and await...
if ((versions.get(id) ?? 0) === seen) {   // 3. fill only if unchanged
  cache.set(id, price);
}

// in setPrice, after the commit:
versions.set(id, (versions.get(id) ?? 0) + 1);
cache.delete(id);
```

Change the first stale assertion to expect `1200`, and rename the test. The slow reader still *returns* 1000 to its own caller, but it no longer *leaves* 1000 behind.

In one process, the check and the fill are safe because there is no `await` between them. With Redis, a separate `GET` and `SET` would reopen the gap, so each step must be one script.

#### The Redis version

`Store` is a small wrapper that you write around your Redis client. Its method names are ours, not a library's.

```ts
import "server-only";
import { z } from "zod";
import { store } from "./store";
import { findProductRow, updatePriceRow } from "./data";

// store: {
//   get(key: string): Promise<string | null>;
//   eval(script: string, keys: string[], args: string[]): Promise<unknown>;
//   setIfAbsent(key: string, value: string, ttlMs: number): Promise<boolean>;
// }

const Product = z.object({ id: z.string(), priceCents: z.number().int() });
type Product = z.infer<typeof Product>;

const FILL_IF_UNCHANGED = `
  if (redis.call('GET', KEYS[1]) or '0') == ARGV[1] then
    redis.call('SET', KEYS[2], ARGV[2], 'EX', ARGV[3])
    return 1
  end
  return 0`;

const BUMP_AND_DELETE = `
  redis.call('INCR', KEYS[1])
  redis.call('DEL', KEYS[2])`;

const dataKey = (id: string) => `product:v1:${id}`;
const verKey = (id: string) => `product-ver:${id}`;

// Cached text is a claim until parsed. Anything invalid counts as a miss.
export function decode(raw: string | null): Product | undefined {
  if (raw === null) return undefined;
  try {
    const parsed = Product.safeParse(JSON.parse(raw));
    return parsed.success ? parsed.data : undefined;
  } catch {
    return undefined;
  }
}

export async function getProduct(id: string): Promise<Product | null> {
  const hit = decode(await store.get(dataKey(id)));
  if (hit) return hit;

  const seen = (await store.get(verKey(id))) ?? "0"; // before the DB read
  const row = await findProductRow(id);              // returns a DTO or null
  if (row === null) return null;

  await store.eval(FILL_IF_UNCHANGED, [verKey(id), dataKey(id)],
    [seen, JSON.stringify(row), "60"]);
  return row;
}

export async function changePrice(id: string, priceCents: number): Promise<void> {
  await updatePriceRow(id, priceCents);              // resolves after COMMIT
  await store.eval(BUMP_AND_DELETE, [verKey(id), dataKey(id)], []);
}
```

**Why it works.** There are only three places a slow fill can land:

| The reader's timing | Result |
| --- | --- |
| Reads old data and fills **before** the version bump | The writer's delete removes it |
| Reads the version before the bump, fills **after** it | Versions differ, so the fill is refused |
| Reads the version **after** the bump | The commit already happened, so the data is new |

**Where it breaks.** The check relies on the bump actually happening. If the server crashes between commit and invalidation, or a manual SQL edit skips `changePrice`, only the TTL saves you. The version key has no TTL here: if it expired or Redis evicted it (removed it to free memory), the counter would restart and an old `seen` could match again.

#### Faded step 1: order matters

> [!question] Complete the trace  
> A teammate swaps two lines, so `getProduct` reads the database first and the version second. The version starts at 0. Fill in the blanks.
>
> 1. Reader misses and reads price ____.
> 2. Writer commits 1200, bumps the version to ____, and deletes the key.
> 3. Reader reads version ____.
> 4. The fill script compares ____ with ____ and stores price ____.

> [!check]- Answer & Why
>
> 1. 1000.
> 2. Version 1.
> 3. Version 1.
> 4. It compares 1 with 1 and stores **1000**, which is stale.
>
> The version must describe the world *before* the data was read. Read afterwards, it cannot reveal a write that happened in between.

#### Worked example 2: stampede protection

A **cache stampede** happens when a popular key is missing and many requests all rebuild it at once. At 200 requests per second with a 300 ms database query, about 60 requests miss before the first fill arrives.

**Within one instance**, let requests share one in-progress promise:

```ts
const inFlight = new Map<string, Promise<Product | null>>();

export function getProductOnce(id: string): Promise<Product | null> {
  const running = inFlight.get(id);
  if (running) return running;                  // join the existing load

  const load = getProduct(id)
    .finally(() => inFlight.delete(id));        // clean up on success OR failure
  inFlight.set(id, load);                       // no await since the check
  return load;
}
```

- **No `await` between `get` and `set`**, so two requests cannot both start a load.
- **`finally` removes the entry**, so a failed load is not reused forever.
- **Limit:** four instances can still run four queries.
- **Freshness cost:** a request arriving after a write can join a load that began before it and receive the old price. Where read-your-writes matters, bypass this sharing.

#### Across instances: a lock in Redis

A **lock** is a marker meaning "someone is already doing this." `SET key token NX PX 5000` creates it only if absent (`NX`) and expires it after 5000 ms (`PX`). `setIfAbsent` runs that command. The **token** is a random value identifying the holder.

```ts
import { setTimeout as sleep } from "node:timers/promises";

export async function getProductLocked(id: string): Promise<Product | null> {
  const lockKey = `product-lock:${id}`;
  const token = crypto.randomUUID();

  for (let attempt = 0; attempt < 5; attempt++) {
    const hit = decode(await store.get(dataKey(id)));
    if (hit) return hit;

    if (await store.setIfAbsent(lockKey, token, 5000)) {
      try {
        return await getProduct(id);       // still uses the version check
      } finally {
        await releaseLock(lockKey, token);
      }
    }
    await sleep(50);                       // someone else is loading
  }
  return getProduct(id);                   // stop waiting and load it yourself
}
```

The lock expiry matters: if the holder crashes, the lock still disappears. The lock reduces duplicate work, while the **version check** protects freshness. Writers never take this lock, so it does not stop stale fills.

A missing product is never cached here, so requests for a nonexistent ID still reach the database.

#### Faded step 2: release only your own lock

> [!question] Break it, then fix it  
> Suppose `releaseLock` is a plain `DEL lockKey`. Request X takes longer than 5 seconds. Describe the failure, then write a script that prevents it. `KEYS[1]` is the lock key and `ARGV[1]` is the caller's token.

> [!check]- Answer & Why  
> X's lock expires, Y acquires a new one, then X finishes and deletes **Y's** lock. Now Z can start yet another load.
>
> 
>
```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
  return redis.call('DEL', KEYS[1])
end
return 0
```
>
> 
>
```ts
async function releaseLock(key: string, token: string): Promise<void> {
  await store.eval(RELEASE_IF_OWNER, [key], [token]); // the script above
}
```
>
> The comparison and delete must be one atomic script. With separate commands, the lock could change hands between them.

#### Worked example 3: the same boundary in Next.js

Two instances are running, and each has cached product 7 with `'use cache'`.

1. A price change reaches instance A.
2. A commits, then invalidates the product's tag.
3. The next visitor reaches instance B, which may still hold the old entry.

The cause is that the default in-memory cache is isolated to each Next.js process. By default, calling revalidateTag() on one instance only invalidates the cache on that instance. [nextjs](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers)[nextjs](https://nextjs.org/docs/app/guides/self-hosting)

Self-hosting a shared setup has two parts:

- **Shared values:** mark the function `'use cache: remote'` and configure a cache handler (an adapter that tells Next.js where to store entries) backed by external storage. Without configured handlers, `remote` also uses in-memory storage. [nextjs](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers)
- **Shared invalidation:** the handler must coordinate tags between instances, by implementing refreshTags(). In such a handler, both revalidateTag() and updateTag() record the invalidation, and other instances read it. [nextjs](https://nextjs.org/docs/app/guides/self-hosting)[upstash](https://upstash.com/docs/redis/tutorials/nextjs_self_hosted_caching)

Hosting platforms may supply this for you. Check what yours provides instead of assuming it.

#### Misconception repair

**"Delete-on-write guarantees fresh reads."** It does not. Delete removes only what is present *at that moment*. Your first `race.ts` run stored old data after a correctly ordered commit and delete. Deleting before the commit is no fix either, because a reader can then reload the old row before the commit lands.

**"One server's in-memory cache is visible to the others."** It is not. Two processes running identical code have two separate `Map`s. Redis shares only what you actually put in Redis, so a private `Map` placed in front of it has the same problem again.

### Exit Check (Production & Transfer)

Answer each before opening its key.

> [!question] 1. Causal explanation  
> A teammate says, "The TTL is 60 seconds, so nobody can get a price more than 60 seconds old from Redis after a change." Using plain delete-on-write without versions, is this true?

> [!check]- Answer & Why  
> **No.** The TTL starts at the fill, not at the commit. If a reader loads old data, is delayed for 20 seconds after the commit, and then fills, the old value can be served until about 80 seconds after the commit.
>
> The bound is the fill's delay after the commit plus the TTL. A version check refuses that late fill. The TTL remains necessary for lost invalidations. Browser or CDN caches can add their own staleness on top.

> [!question] 2. New application  
> Three instances cache each user's role in a private `Map` with no expiry. An administrator demotes a user, and the handling instance deletes its entry. What can go wrong, and what design would you choose if removal must apply to the next request?

> [!check]- Answer & Why  
> The other two instances can keep authorizing the user as an administrator, possibly until they restart. This is a security failure, not just old text on a page.
>
> If removal must apply to the next request, check the role in Postgres inside the data access layer and do not cache it. Moving it to Redis shares it, but leaves a window between commit and invalidation, and a failed invalidation leaves it old until expiry. A short TTL bounds staleness but does not make removal immediate.

> [!question] 3. Unassisted production  
> Without copying, write a `node:test` file that models instances A and B. B reads 1000, then A writes 1200 and invalidates. Show B's result with private caches and with one shared cache. Then say whether sharing also removes the stale-fill race.

> [!check]- Answer & Why
>
> 
>
```ts
import { test } from "node:test";
import assert from "node:assert/strict";

function instance(db: Map<string, number>, cache: Map<string, number>) {
  return {
    read(id: string) {
      const hit = cache.get(id);
      if (hit !== undefined) return hit;
      const value = db.get(id);
      if (value !== undefined) cache.set(id, value);
      return value;
    },
    write(id: string, value: number) {
      db.set(id, value);
      cache.delete(id);
    },
  };
}

for (const shared of [false, true]) {
  test(`shared cache: ${shared}`, () => {
    const db = new Map([["7", 1000]]);
    const cacheA = new Map<string, number>();
    const cacheB = shared ? cacheA : new Map<string, number>();
    const a = instance(db, cacheA);
    const b = instance(db, cacheB);

    b.read("7");
    a.write("7", 1200);
    assert.equal(b.read("7"), shared ? 1200 : 1000);
  });
}
```
>
> Sharing fixes **where** invalidation reaches. It does not fix **when** a fill arrives, so the stale-fill race remains and still needs a version check or a bounded staleness window.

### Retention Anchors

**Core primitives**

- **Cache-aside:** look, load on a miss, fill with a TTL. Writers commit, then invalidate.
- **Version check:** read the version before the data, then compare and fill atomically.
- **Stampede protection:** share a promise within an instance, or use an expiring Redis lock across instances.

**Causal edges**

- A read and its fill are separate steps → a write can fall between them → old data gets cached.
- Private memory → invalidation stays local → other instances can stay stale.
- A popular key is missing → many concurrent loads → pressure on the database.

**Boundary conditions**

| Tool | What it does | What it does not do |
| --- | --- | --- |
| Delete on write | Removes the current entry | Block a later stale fill |
| TTL | Limits how long one fill lasts | Guarantee freshness |
| Version check | Refuses fills overtaken by an invalidation | Recover a lost invalidation |
| Lock | Reduces duplicate loads | Guarantee a single loader or fresh data |
| Shared cache | Gives instances one copy | Remove races or clear private copies |

**Habit to keep:** for every cache, ask *"What can happen between my read and my fill?"* and *"Who else holds a copy?"*
