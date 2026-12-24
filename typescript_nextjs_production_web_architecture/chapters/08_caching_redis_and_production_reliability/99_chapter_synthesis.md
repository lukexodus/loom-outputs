## Chapter 8 Synthesis: Caching, Redis, and Production Reliability

Most of this chapter comes down to one idea: **a copy, a counter or a remote call is only safe if you know what happens when it is old, shared, raced or missing.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  REQ["Request"] --> LIM{"Rate limit: atomic shared counter"}
  LIM -->|limited| REJ["Reject before expensive work"]
  LIM -->|allowed| AUTH["Authenticate and authorize"]
  AUTH --> KEY{"Does the key hold every input?"}
  KEY -->|no| LEAK["Wrong or leaked answer"]
  KEY -->|yes| HIT{"Usable copy?"}
  HIT -->|yes| SERVE["Serve copy and skip the source"]
  HIT -->|no| GUARD["Stampede protection"]
  GUARD --> LOAD["Load with a deadline"]
  LOAD -->|success| FILL["Fill with TTL, version checked"]
  FILL --> SERVE
  LOAD -->|slow or failed| DEG["Limited retry or honest degradation"]
  WRITE["Write"] --> COMMIT["Commit"]
  COMMIT --> INV["Invalidate every affected tag or key"]
  INV -->|next read misses| HIT
  INV -.->|older read must be refused| FILL
  REJ --> LOG["Structured log with request ID"]
  DEG --> LOG
  LOG --> SHIP["Tests, sabotage, ordered release gates"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **TTL** vs **invalidation** | Some staleness is acceptable, or you cannot see the write | Your app makes the write and knows what it affects | TTL alone shows old data after a save; invalidation alone misses outside writes |
| **`updateTag`** vs **`revalidateTag(tag, 'max')`** | A Server Action's writer must see the change next | One more old response is acceptable | The user saves, sees the old value and saves again |
| **`updateTag`** vs **`revalidateTag(tag, { expire: 0 })`** | You are in a Server Action | A route handler, such as a webhook, needs immediate expiry | `updateTag` fails outside a Server Action |
| **`'use cache'`** vs **request-time read in `<Suspense>`** | Callers with the same key may share the result | It depends on this request, or must be current | Leaked, outdated or unnecessarily slow pages |
| **`no-cache`** vs **`no-store`** | A copy may be kept but must be checked | No copy may be stored | Sensitive data stays on a device |
| **Single Redis command** vs **script** | One command does the whole job | You must read, decide and write together | Separate steps lose updates |
| **Redis lock** vs **database constraint or atomic update** | You want to reduce duplicate work | A rule must never be broken | An expired lock lets two writers through |
| **Version check** vs **stampede protection** | Stopping old data from filling the cache | Reducing many loads of one missing key | A single loader can still save old data |
| **Fixed window** vs **token bucket** | A simple count per period is enough | Edge bursts matter and you want a controlled refill | You promise a limit the algorithm does not enforce |
| **Fail open** vs **fail closed** | Availability matters more than the check | Passing unchecked would be harmful | Unlimited password guesses during a Redis outage |
| **Liveness** vs **readiness** | Deciding whether to restart | Deciding whether to send traffic | Healthy processes restart, or all instances leave service |
| **Request ID** vs **idempotency key** | Tracing one request | Recognizing the same intended write across retries | A retry gets a new ID and charges twice |

### Interleaved Practice Set

> [!question] 1. The name that will not change  
> A product page is cached under tag `product:${id}`, and the catalog list under tag `products`, both with a one-hour lifetime. An admin sometimes still sees the old name after saving. The catalog almost always shows it.
>
> 
>
```ts
export async function renameProduct(id: string, name: string) {
  'use server';
  await requireAdmin();
  updateTag(`product:${id}`);
  await db.product.update(id, { name });
}
```
>
> Find two cache bugs and one other missing safeguard. After your fix, what will a customer's already open tab show?

> [!check]- Answer & Why
>
> 1. **Invalidation happens before the commit.** A read in the gap can load the old name and save it again.
> 2. **The `products` tag is never invalidated**, so the catalog keeps its copy until time refreshes it.
> 3. **The arguments are not parsed.** TypeScript types do not check what a caller actually sends.
>
> 
>
```ts
export async function renameProduct(id: string, name: string) {
  'use server';
  await requireAdmin();
  const input = parseRename(id, name);
  await db.product.update(input.id, { name: input.name });
  updateTag(`product:${input.id}`);
  updateTag('products');
}
```
>
> The open tab can **still show the old name**. Invalidation affects the server cache and pushes nothing to browsers. This fix also assumes one server process.

> [!question] 2. Five tries, or two hundred?
>
> 
>
```ts
const key = `login:${email}`;
const used = Number((await redis.get(key)) ?? 0);
if (used >= 5) return tooMany();

const ok = await verifyPassword(email, password);
if (!ok) await redis.set(key, used + 1);
```
>
> An attacker sends 200 guesses at once. How many passwords might be checked? What happens to a real user after five recorded failures?

> [!check]- Answer & Why  
> **Possibly all 200.** They can all read `0` before any of them writes. The real user, after five recorded failures, is **blocked indefinitely**, because the key has no TTL.
>
> Count **before** verifying, and do the increment and expiry atomically:
>
> 
>
```ts
const SCRIPT = `
  local n = redis.call('INCR', KEYS[1])
  if n == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
  return n
`;

const count = Number(
  await redis.eval(SCRIPT, { keys: [key], arguments: ['60'] }),
);
if (count > 5) return tooMany();
```
>
> The full login path also needs:
>
> - a normalized email, so spelling variants share a counter
> - an IP counter checked first, because an attacker may vary the account
> - an explicit fail-closed response with a deadline if Redis is unavailable
> - a log event with the request ID and no password

> [!question] 3. Noon outage  
> Product pages use cache-aside in Redis for recommendations. The recommendation call has no timeout. Every instance's readiness check also calls that service. At noon a popular key expires while the service is slow, and soon the **whole shop** is unreachable.
>
> Trace the chain and propose fixes.

> [!check]- Answer & Why  
> **Chain:** the key expires → many requests miss → all call the slow service → requests wait with no deadline and hold resources → unrelated requests suffer. Readiness fails on the same dependency, so **all instances can leave service together**.
>
> **Fixes:**
>
> - Add a deadline and cancel the call when it passes.
> - Show the page without recommendations. They are optional.
> - Remove the service from readiness.
> - Reduce duplicate loads with a shared promise or an expiring Redis lock.
> - Limit retries, back off with jitter, and retry in one layer only.
> - Log timeouts and degraded responses.
>
> Stampede protection alone is not enough. One loader can still hang, and everyone sharing its promise waits with it.

> [!question] 4. The test that passed
>
> 
>
```ts
async function getProject(projectId: string, userId: string) {
  'use cache';
  cacheTag(`project:${projectId}`);
  await assertMember(projectId, userId);
  return db.project.find(projectId);
}
```
>
> A test removes Bob from the project, then requests it as Bob. Access is denied and the test passes. In production, removed members can still open projects. Why?

> [!check]- Answer & Why  
> The test started with a **cold cache**, so `assertMember` ran. In production Bob had already loaded the project. A later hit skips the function body, including the permission check.
>
> `userId` is part of the key, so this is not one user receiving another's entry. It is **Bob's own old permission** being reused.
>
> Check permission on every request and cache only the project data:
>
> 
>
```ts
async function getProjectData(projectId: string) {
  'use cache';
  cacheTag(`project:${projectId}`);
  return db.project.find(projectId);
}

export async function getProject(projectId: string) {
  const user = await requireUser();
  await assertMember(projectId, user.id);
  return getProjectData(projectId);
}
```
>
> The better test loads as Bob, removes Bob, then loads again. Run it against the old code first and **watch it fail**. If it passes, check that your test environment actually reuses the entry.

### Novel Transfer Challenge

> [!question] The ferry booking system  
> A ferry company runs **three app instances** with Postgres and Redis. You must support:
>
> - a busy departures page showing route details, seats left and cancellations
> - booking a seat with payment through an outside provider
> - a weather agency webhook that cancels sailings
> - a release that adds a new column for boarding gates
>
> Decide:
>
> 1. What would you cache, and what would you read fresh?
> 2. How do you prevent selling the last seat twice?
> 3. The payment call times out. What now?
> 4. Why might calling `revalidateTag` in the webhook be insufficient?
> 5. In what order do you release, and what would you watch?

> [!check]- Answer & Why  
> **1. Split by how harmful old data is.**  
> Cache route names and descriptions. Read cancellation status and seats left at request time, behind `<Suspense>`. If load forces you to cache seat counts, state the maximum staleness and label them as approximate. Booking must always check the database.
>
> **2. Enforce it where the data lives.**  
> In one Postgres transaction, update the seat count only if the sailing is open and seats remain, check that a row changed, then create the booking. A unique idempotency key stops the same intention from booking twice. A repeated request returns the earlier result. A Redis counter or lock is not the final guarantee, and a Redis script cannot make Redis and Postgres atomic together.
>
> **3. The outcome is unknown, not failed.**  
> Keep the booking as *pending* with a stored hold deadline. Retry only with the same idempotency key, if the provider supports it, or ask the provider for the status. Tell the user it is still being confirmed. Do not release the seat on the assumption that no money moved, and decide what happens if success arrives after the hold ends.
>
> **4. There are three instances.**  
> With the default cache, tag invalidation reaches only the instance that handled the webhook. Read cancellation status fresh, or use a cache and invalidation mechanism shared by all instances. Verify the webhook's signature, make repeated deliveries harmless, and commit before invalidating. Open tabs still need to refetch.
>
> **5. Migrate, then deploy.**  
> Add the column in a way the old code tolerates, such as nullable, then deploy code that uses it. Rolling back code leaves the column in place. After release, check the live configuration and follow events for failed bookings, pending payments, webhook rejections and timeouts, each with a request ID. Keep secrets and payment details out of logs.
>
> **Attack and sabotage:** send two bookings for the last seat at once, replay a request and a webhook, and force a payment timeout. Then remove the seat condition and confirm that the concurrency test fails.

**Chapter recall:** *Who can see this copy, when does it become wrong, what can race it, and what does the user see if it fails?*
