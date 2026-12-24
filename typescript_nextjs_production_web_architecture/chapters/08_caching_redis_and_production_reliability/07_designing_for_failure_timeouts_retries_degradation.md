## Designing for Failure: Timeouts, Retries, Degradation

### Advance Organizer

A **dependency** is anything your code has to wait for that it doesn't control, such as Postgres, Redis, or another company's web service. Earlier units made your app correct when those things answer. This unit covers what happens when they answer late, sometimes, or never.

We'll use one example throughout, a small online bookshop:

| Dependency | What the shop uses it for | Can a book page work without it? |
| --- | --- | --- |
| Postgres | Books and orders (the source of truth) | No |
| Redis | A cached copy of book details | Yes, more slowly |
| Recommendation service | "You might also like" | Yes |
| Payment provider | Charging cards at checkout | Page yes, checkout no |

Three refreshers:

- **Connection pool:** a small, fixed set of database connections that requests borrow and return.
- **Idempotency key:** a unique label sent with an operation so that repeating it has the effect of doing it once.
- **Cache-aside:** read the cache first; on a miss, read the database and fill the cache.

> [!question] Entry Prediction  
> A Server Component runs this code. The recommendation service accepts the connection and then never replies.
>
> 
>
```ts
try {
  const res = await fetch(recsUrl);
  return await res.json();
} catch {
  return [];
}
```
>
> What does the user see after three seconds? **(a)** an empty suggestions list, **(b)** still waiting, or **(c)** an error page.

> [!check]- Answer & Why  
> **(b), still waiting.** `catch` runs only when the promise **rejects**. A promise that is still pending has not failed yet, so `await` stays suspended. Node's built-in `fetch` does eventually give up, but by default only after about five minutes. With a `<Suspense>` boundary, the suggestions area shows its loading fallback all that time. Without one, the content around it waits too.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Watch a hang, then end it

Save this as `hang.ts` and run `node hang.ts` (Node 24 or newer runs TypeScript files directly).

```ts
import { createServer } from "node:http";

// A broken dependency: it receives requests and never answers.
const server = createServer(() => {});

server.listen(4000, async () => {
  const started = Date.now();
  try {
    await fetch("http://localhost:4000", { signal: AbortSignal.timeout(500) });
  } catch (error) {
    const name = error instanceof Error ? error.name : "unknown";
    console.log(name, Date.now() - started);
  } finally {
    server.closeAllConnections();
    server.close();
  }
});
```

You should see `TimeoutError` followed by a number close to 500.

- A **timeout** is a limit on how long you will wait.
- **Cancellation** is telling the operation to stop, so it can free what it is holding.
- An **`AbortSignal`** is the object that carries the "stop now" notice. `AbortSignal.timeout(500)` sends that notice after 500 milliseconds (ms).

Now delete the `signal` option and run it again. The program just sits there. Press Ctrl+C to stop it.

#### Step 2: Representational. The same event as a picture

```mermaid
sequenceDiagram
    participant U as Browser
    participant N as Next.js server
    participant R as Recommendation service
    U->>N: GET /books/42
    N-->>U: Book title and price, plus loading placeholder
    N->>R: GET suggestions for 42
    Note over R: No reply
    Note over N: 500 ms timer fires
    N--xR: Abort the request
    N-->>U: Stream "Suggestions unavailable"
```

The abort ends **your side** of the conversation. It cannot promise that the other side stopped working.

#### Step 3: Abstract. The invariant

An **invariant** is a rule that must always hold.

> **Every wait on a dependency has a deadline and a planned result for when the deadline passes.**

A planned result is one of two things:

1. A **fallback**: a lesser but honest answer (hide the suggestions, read Postgres instead of Redis).
2. A **clear failure**: tell the user quickly that the action did not complete, or that its outcome is unknown.

---

### Worked Example: A Deadline Plus Graceful Degradation

**Graceful degradation** means that when an optional part fails, the core keeps working and the missing part is reduced or hidden.

```ts
// lib/recommendations.ts
import "server-only";
import { z } from "zod";
import { env } from "@/lib/env";

const Items = z.array(z.object({ id: z.string(), title: z.string() }));

export type Recommendations =
| { status: "ok"; items: z.infer<typeof Items> }
| { status: "unavailable" };

export async function getRecommendations(bookId: string): Promise<Recommendations> {
  try {
    const res = await fetch(
      `${env.RECS_URL}/books/${encodeURIComponent(bookId)}`,
      { signal: AbortSignal.timeout(500) },
    );
    if (!res.ok) return { status: "unavailable" };
    const parsed = Items.safeParse(await res.json());
    return parsed.success
      ? { status: "ok", items: parsed.data }
      : { status: "unavailable" };
  } catch {
    return { status: "unavailable" };
  }
}
```

```tsx
// app/books/[id]/page.tsx (imports omitted; loading.tsx sits beside it)
export default async function BookPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const book = await getBook(id); // essential: a failure reaches error.tsx
  if (!book) notFound();

  return (
    <main>
      <h1>{book.title}</h1>
      <Suspense fallback={<p>Loading suggestions…</p>}>
        <Suggestions bookId={id} />
      </Suspense>
    </main>
  );
}

async function Suggestions({ bookId }: { bookId: string }) {
  const recs = await getRecommendations(bookId);
  if (recs.status === "unavailable") return <p>Suggestions are unavailable right now.</p>;
  return <ul>{recs.items.map((b) => <li key={b.id}>{b.title}</li>)}</ul>;
}
```

| Decision | Why |
| --- | --- |
| 500 ms deadline | Suppose 99 of 100 healthy calls finish within 200 ms. 500 ms leaves headroom without testing the user's patience. |
| `"unavailable"` instead of `[]` | `[]` means "there are no suggestions". "We couldn't find out" is a different fact, so it gets a different type. |
| Bad status and bad body also map to `"unavailable"` | `fetch` does not reject on a 500, and a sick service may send nonsense. |
| `<Suspense>` around the suggestions | The book is shown without waiting for the optional part. |
| No retry | The feature is optional, and retrying adds waiting and load. |

The deadline value is an example. In your app, base it on how long healthy calls actually take.

---

### First-Principles Mechanism: Deadlines for Postgres and Redis

#### Why a hang spreads

While a request waits, it keeps holding things: memory, an open connection, and sometimes a pooled database connection. If requests arrive faster than stuck ones finish, those resources run out. Then requests that never needed the broken dependency start failing too. A deadline puts a ceiling on how long each request can hold them.

#### "Stop waiting" is not always "stop working"

| Mechanism | What it actually limits |
| --- | --- |
| `AbortSignal` on `fetch` | Aborts your request; the remote server may still finish the work |
| Postgres `statement_timeout` | The **database** cancels the statement |
| `pg` `query_timeout` | Your **client** stops waiting for the query |
| `pg` `connectionTimeoutMillis` | The wait to get a connection |
| A `Promise.race` wrapper (below) | Only your `await`; the work continues |

Do not rely on defaults. In `pg`, there is no connection timeout unless you set one, and statement and query timeouts are also off by default. [node-postgres](https://node-postgres.com/apis/client)[github](https://github.com/scl930227/node-postgres/commit/c3bd279953f9133c163040d8b39cc765892be62a)

```ts
// lib/db.ts (server-only)
export const pool = new Pool({
  connectionString: env.DATABASE_URL,
  max: 10,
  connectionTimeoutMillis: 1_000,
  statement_timeout: 2_000, // server cancels first
  query_timeout: 2_500,     // backstop if the server goes silent
});
```

#### The Redis trap

`node-redis` has a command timeout, but by default it covers only the time a command waits in the client's queue, before being sent. Once sent, the client waits as long as the server takes. There is a `rejectInFlight` option that extends the limit to the reply, though it is marked experimental. [redis](https://redis.io/docs/latest/develop/clients/nodejs/produsage/)

A small wrapper works whatever the client library does. `Promise.race` settles as soon as the first of the promises given to it settles.

```ts
// lib/deadline.ts
export async function withDeadline<T>(work: Promise<T>, ms: number): Promise<T> {
  let timer: ReturnType<typeof setTimeout> | undefined;
  const deadline = new Promise<never>((_, reject) => {
    timer = setTimeout(() => reject(new Error(`No result after ${ms} ms`)), ms);
  });
  try {
    return await Promise.race([work, deadline]);
  } finally {
    clearTimeout(timer);
  }
}
```

Also create the Redis client with `disableOfflineQueue: true`. Then commands issued while disconnected are discarded instead of queued, so your fallback starts at once. Keep an `error` event listener on the client as well. [redis](https://redis.io/docs/latest/develop/clients/nodejs/produsage/)

---

### Faded Example: Survive a Redis Outage

> [!question] Fill blanks ①, ②, and ③
>
> 
>
```ts
async function readCache(key: string): Promise<BookDTO | null> {
  try {
    const raw = await ①(redis.get(key), 100);
    if (raw === null) return null;
    const parsed = BookSchema.safeParse(JSON.parse(raw));
    return parsed.success ? parsed.data : null;
  } catch {
    return ②;
  }
}

export async function getBook(id: string): Promise<BookDTO | null> {
  const key = `book:${id}`;
  const cached = await readCache(key);
  if (cached) return cached;

  const book = await findBook(id); // Postgres
  if (book) {
    await withDeadline(redis.setEx(key, 60, JSON.stringify(book)), 100)
      .catch(③);
  }
  return book;
}
```

> [!check]- Answer & Why  
> ① `withDeadline`. A connected but stalled Redis must not hold the page.
>
> ② `null`, which means "treat it as a cache miss". Postgres has the real answer, so a cache failure costs speed and not correctness.
>
> ③ `() => {}`. The book is already in hand, so failing to cache it must not fail the request. (This silent handler hides the failure from you, which is a real gap in visibility.)
>
> **Boundary:** if Redis is down, *every* read now goes to Postgres. The cache was optional for correctness but may be essential for **capacity**. The pool limits and `connectionTimeoutMillis` make the excess fail quickly instead of queueing without end.

#### Add up the worst case

Deadlines on steps that run one after another add together. For a cache miss where every step runs to its limit:

$$
100 + 1000 + 2500 + 100 = 3700 \text{ ms}
$$

(Redis read, pool wait, query backstop, Redis write.) If 3.7 seconds is too long for this page, tighten the individual limits.

---

### Retries: Backoff With Jitter

A **transient fault** is a brief failure that clears on its own, such as a dropped connection or a service restarting. A second attempt may well succeed.

**Overload** means work arrives faster than it can be done. Here a second attempt makes things worse, because it is more work.

#### Misconception 1: "Retry immediately until it succeeds"

**Predict:** 1,000 requests per second reach a service that has started failing. Each caller makes up to 3 attempts, back to back. What load does the service receive?

**Refute:** up to 3,000 attempts per second, three times the normal load, at the moment it is weakest. With no limit on attempts, the number has no ceiling at all. Layers also multiply. If the browser, your server, and a client library each make 3 attempts:

$$
3 \times 3 \times 3 = 27 \text{ calls for one click}
$$

**Repair:**

1. **Limit** the number of attempts.
2. Retry at **one layer** only.
3. **Back off:** wait longer after each failure.
4. Add **jitter:** make each wait random, so callers don't return in step.

#### Why backoff alone is not enough

Callers that failed together and wait the same length of time also return together.

**Figure: when retries from many clients arrive (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" aria-label="Retry arrival times for three strategies (svg_diagram)">  
<title>Retry arrival times for three strategies (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="5" y="45">Fixed wait</text>  
<text x="5" y="115">Backoff, no jitter</text>  
<text x="5" y="185">Backoff + jitter</text>  
<text x="570" y="222">time →</text>  
<rect x="140" y="15" width="8" height="40" /><rect x="200" y="15" width="8" height="40" /><rect x="260" y="15" width="8" height="40" /><rect x="320" y="15" width="8" height="40" /><rect x="380" y="15" width="8" height="40" /><rect x="440" y="15" width="8" height="40" /><rect x="500" y="15" width="8" height="40" /><rect x="560" y="15" width="8" height="40" />  
<rect x="140" y="85" width="8" height="40" /><rect x="200" y="85" width="8" height="40" /><rect x="320" y="85" width="8" height="40" /><rect x="560" y="85" width="8" height="40" />  
<rect x="140" y="155" width="8" height="40" /><rect x="156" y="187" width="4" height="8" /><rect x="171" y="183" width="4" height="12" /><rect x="190" y="186" width="4" height="9" /><rect x="214" y="185" width="4" height="10" /><rect x="241" y="188" width="4" height="7" /><rect x="267" y="184" width="4" height="11" /><rect x="298" y="187" width="4" height="8" /><rect x="331" y="186" width="4" height="9" /><rect x="368" y="188" width="4" height="7" /><rect x="409" y="185" width="4" height="10" /><rect x="452" y="188" width="4" height="7" /><rect x="497" y="187" width="4" height="8" /><rect x="543" y="189" width="4" height="6" />  
</g>  
<g stroke="currentColor" stroke-width="1" opacity="0.4">  
<line x1="135" y1="55" x2="630" y2="55" /><line x1="135" y1="125" x2="630" y2="125" /><line x1="135" y1="195" x2="630" y2="195" />  
</g>  
</svg>

Taller bars mean more requests arriving at once. This is a schematic, not measured data. The first bar is the original burst.

#### The formula

One common version is called **full jitter**. For retry number $n$, starting at 0:

$$
\text{wait}_n = \text{random}\big(0,\ \min(\text{cap},\ \text{base} \times 2^n)\big)
$$

With a base of 100 ms and a cap of 2000 ms, the wait ranges are 0–100, 0–200, 0–400, 0–800, 0–1600, and then 0–2000 ms.

---

### Worked Example: A Typed Retry Helper

The operation says which kind of result it got, so the helper never has to guess.

```ts
// lib/retry.ts
export type Attempt<T> =
| { kind: "ok"; value: T }
| { kind: "transient" }
| { kind: "permanent"; reason: string };

type Policy = { maxAttempts: number; baseMs: number; capMs: number };

export async function retry<T>(
  operation: () => Promise<Attempt<T>>,
  { maxAttempts, baseMs, capMs }: Policy,
  sleep = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms)),
  random = Math.random,
): Promise<Attempt<T>> {
  let result = await operation();
  for (let n = 0; n < maxAttempts - 1 && result.kind === "transient"; n++) {
    await sleep(random() * Math.min(capMs, baseMs * 2 ** n));
    result = await operation();
  }
  return result;
}
```

`sleep` and `random` are parameters so that a test can replace them and run instantly with predictable waits:

```ts
// lib/retry.test.ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { retry } from "./retry.ts";

test("waits grow, and attempts stop at the limit", async () => {
  const waits: number[] = [];
  let calls = 0;
  await retry<string>(
    async () => { calls++; return { kind: "transient" }; },
    { maxAttempts: 3, baseMs: 100, capMs: 2000 },
    async (ms) => { waits.push(ms); },
    () => 0.5,
  );
  assert.equal(calls, 3);
  assert.deepEqual(waits, [50, 100]);
});
```

#### What may be retried

| Situation | Retry? | Reason |
| --- | --- | --- |
| Read fails with a dropped connection or 503 | Yes, within limits | Repeating a read changes nothing |
| 429 ("too many requests") or 503 with a `Retry-After` header | Only after at least that long | The server is saying when to come back |
| 400, 401, 403, 404, 422 | No | The same request will get the same answer |
| Write times out, **with** an idempotency key | Yes, with the **same** key | Duplicates are recognized |
| Write times out, **without** a key | No | It may already have happened |

This helper does not read `Retry-After`. Add that before using it with a service that sends the header.

**A timeout means "unknown", not "failed".** The payment may have gone through, with only the reply lost or late.

---

### Misconception 2: "A dependency is either up or down"

**Predict:** your check `SELECT 1` succeeds. Can users still be unable to place orders?

**Refute:** yes. Partial failure is possible in many forms:

- Simple queries are fast while one order query is blocked behind a row lock.
- Reads work while writes fail, for example because the disk is full.
- 1 request in 20 takes eight seconds and the other 19 are normal.
- The service answers quickly with wrong or malformed data.

**Repair:** don't keep a single "is it up?" flag and trust it. Give **each operation** its own deadline, validate its result, and choose its own fallback. Treat **slow** as a failure mode in its own right.

---

### Health Checks

A **health check** is a URL that a machine calls regularly to decide what to do with one running copy (**instance**) of your app. A **load balancer** is the program that spreads requests across instances. The hosting platform may also restart instances.

| Check | Question | If it fails | Should test |
| --- | --- | --- | --- |
| **Liveness** | Can this process respond at all? | Restart it | Nothing external |
| **Readiness** | Should it receive traffic now? | Stop sending requests to it | Only what it cannot be useful without |

For the bookshop, assume an instance is not useful without Postgres. Redis and recommendations have fallbacks, so they stay out.

```ts
// app/api/health/ready/route.ts
import { connection } from "next/server";
import { pool } from "@/lib/db";
import { withDeadline } from "@/lib/deadline";

export async function GET() {
  await connection(); // run for a real request, not at build time
  const headers = { "Cache-Control": "no-store" };
  try {
    await withDeadline(pool.query("SELECT 1"), 1_000);
    return Response.json({ status: "ready" }, { headers });
  } catch {
    return Response.json({ status: "unready" }, { status: 503, headers });
  }
}
```

A stored "ready" answer would be worthless. With Cache Components enabled, Next.js may try to prerender a `GET` handler, and `await connection()` stops prerendering at that line. Keep it outside the `try`, so your `catch` cannot swallow the signal Next.js uses to stop. [nextjs](https://nextjs.org/docs/messages/next-prerender-sync-request)[nextjs](https://nextjs.org/docs/app/api-reference/functions/connection.md)

The liveness route is the same idea with no dependency call: `await connection()`, then return 200.

**Boundary:** all instances usually share one database. If it goes down, they all become unready together, and even pages that could have been served from a cache may become unreachable. Add a dependency to readiness only after accepting that outcome. Putting it in liveness is worse, because restarting your app does not repair a database.

---

### Contrasting Cases

| Case | Deadline | Retry | What the user sees |
| --- | --- | --- | --- |
| Recommendations hang | Short | None | Book page with "Suggestions unavailable" |
| Redis stalls | Very short | None | Normal page, slightly slower |
| Postgres cannot serve a book | Bounded | At most one layer, limited | Quick error screen with "Try again" |
| Payment provider goes silent | Longer | Only with the same idempotency key | "We're confirming your payment" (store the order as pending and check later) |

**Non-examples: fallbacks that lie or open a door**

- `catch { return { price: 0 } }` invents data.
- `catch { return [] }` for order history tells a customer their orders don't exist.
- `catch { return true }` in a permission check grants access during an outage.

The test for a fallback is whether it is still **true and safe**. For rate limiting, this is your earlier fail-open versus fail-closed choice, now triggered by a deadline.

#### Predicting outages for the bookshop

| Outage | Without protection | With this unit's design |
| --- | --- | --- |
| Recommendations hang | Placeholder for minutes | Notice after 0.5 s |
| Redis disconnected | Each command may queue for seconds | Immediate read from Postgres |
| Postgres pool full | Requests wait indefinitely | Error after about 1 s of waiting for a connection |

---

### Exit Check (Unassisted Production)

Answer each before opening its key.

> [!question] 1. Mechanism recall  
> In your own words: why is `try/catch` not enough for a slow dependency, and what does jitter add to backoff?

> [!check]- Answer & Why  
> `catch` reacts to rejection, and a slow operation has not rejected. A deadline turns "still waiting" into a rejection or abort that code can handle. Backoff spaces out one caller's attempts. Jitter spreads **different callers** apart, so that those which failed together don't all return at the same instant.

> [!question] 2. Discrimination  
> Which of these should be retried automatically?
>
> - A. A search `GET` whose connection was reset.
> - B. A charge `POST` that timed out and has no idempotency key.
> - C. A `GET` that returned 404.
> - D. A `PUT` setting a cart quantity to 2 that returned 503 with `Retry-After: 2`.

> [!check]- Answer & Why  
> **A: yes**, with a limit and jittered backoff, because reading is safe to repeat.
>
> **B: no.** The outcome is unknown, so a retry could charge twice.
>
> **C: no.** It is not a transient fault.
>
> **D: yes, conditionally.** Setting a value to 2 is idempotent, meaning that doing it twice leaves the same result. Wait at least 2 seconds. If the user cannot reasonably wait that long, return the error instead.

> [!question] 3. Build it from scratch  
> Write `getShippingEstimate(postcode)`. A service at `env.SHIPPING_URL` returns `{ days: number }`. The estimate is optional. Allow 300 ms per attempt, at most 2 attempts, and retry only network failures, timeouts, and 5xx responses. Return a discriminated union and use `retry`. Then state the worst-case wait with a base of 50 ms.

> [!check]- Answer & Why
>
> 
>
```ts
const Body = z.object({ days: z.number().int().positive() });
export type Estimate = { status: "ok"; days: number } | { status: "unavailable" };

export async function getShippingEstimate(postcode: string): Promise<Estimate> {
  const result = await retry<number>(async () => {
    try {
      const res = await fetch(
        `${env.SHIPPING_URL}/estimate?postcode=${encodeURIComponent(postcode)}`,
        { signal: AbortSignal.timeout(300) }, // a new signal per attempt
      );
      if (res.status >= 500) return { kind: "transient" };
      if (!res.ok) return { kind: "permanent", reason: `status ${res.status}` };
      const body = Body.safeParse(await res.json());
      return body.success
        ? { kind: "ok", value: body.data.days }
        : { kind: "permanent", reason: "unexpected body" };
    } catch {
      return { kind: "transient" };
    }
  }, { maxAttempts: 2, baseMs: 50, capMs: 200 });

  return result.kind === "ok"
    ? { status: "ok", days: result.value }
    : { status: "unavailable" };
}
```
>
> The worst case is just under $300 + 50 + 300 = 650$ ms. The signal is created **inside** the operation because a signal that has already timed out stays aborted, which would make the second attempt fail immediately.

> [!question] 4. Novel transfer  
> After saving a new account, a signup action calls an email service to send a welcome message. The service now takes 8 seconds. Predict what users see with no protection, then design the behavior. Should the email service appear in the readiness check?

> [!check]- Answer & Why  
> **Without protection:** the signup button stays pending for about 8 seconds, although the account already exists. Some users resubmit or leave.
>
> **Design:** give the call a short deadline and report signup as successful even if the email call fails or times out. Say that the email may be delayed, and offer a "resend" button. Do not roll back the account. Retry automatically only if the email service accepts an idempotency key, since otherwise the user could get duplicates.
>
> **Readiness:** no. The app is still useful without email, and marking every instance unready would turn a minor delay into a full outage.

> [!question] 5. Spiral link: interleaving and idempotency  
> What can go wrong here, and how do you repair it?
>
> 
>
```ts
try {
  await withDeadline(createOrder(userId, cart), 2000);
} catch {
  return { error: "Order failed. Please try again." };
}
```

> [!check]- Answer & Why  
> `withDeadline` stops only the **waiting**. `createOrder` keeps running and may commit after the user has been told it failed. The user tries again, and there are now two orders. The message is also false for a second reason: `catch` receives every error, so it cannot assume what happened.
>
> **Repair:** send an idempotency key with the form, store it under a unique constraint, and reuse it on each retry of the same order. Report a timeout as "We couldn't confirm your order", then let the user or the server look it up by that key. Database timeouts should also bound the underlying work.

---

### Retention Anchors

**Primitives**

- **Deadline:** how long you will wait.
- **Cancellation:** asking the work to stop.
- **Degradation:** losing an optional feature while keeping the core honest and usable.
- **Backoff with jitter:** longer, randomized waits between a limited number of attempts.
- **Liveness and readiness:** "restart me?" and "send me traffic?"

**Causal edges**

- No deadline → requests hold resources → unrelated requests fail.
- Retries during overload → more load → slower recovery.
- Timeout on a write → unknown outcome → idempotency key needed before retrying.
- Shared dependency in readiness → all instances can drop out together.

**Refuted misconceptions**

- "Retry immediately until it works." This multiplies load. Limit, back off, add jitter, and retry at one layer.
- "A dependency is up or down." It can be slow, partly broken, or wrong. Handle each operation separately.

**The design question to ask of every `await` on a dependency:** *if this takes forever or fails, what does the user see?*
