## Rate Limiting with Atomic Counters

### Advance Organizer

**Goal.** You will predict exactly which requests in a rapid series get rejected, then protect your login with a limiter stored in Redis.

**Refreshers.**

- *Redis expiry and atomicity:* Redis runs each command, or each script, with no other client's command in the middle, and a key can carry a TTL (time to live) after which it disappears.
- *Login end to end:* your login action parses the form, checks the password against a slow salted hash, creates a fresh session, and answers the same way for an unknown email and a wrong password.

**Use this procedure when** repeating a request is harmful or costly: password guessing, sending email or SMS, expensive searches.

| Term | Plain meaning |
| --- | --- |
| **Rate limit** | A rule such as "at most 5 attempts per 60 seconds" |
| **Burst** | Many requests arriving close together |
| **Instance** | One running copy of your app |
| **Load balancer** | The server that spreads requests across instances |
| **Limit key** | The string naming *whose* counter a request adds to |

The three new ideas are **window and token-bucket limits**, **choosing the limit key**, and **fail-open vs fail-closed**.

> [!question] Entry Prediction  
> Your app runs as **3 instances**. Each keeps `const attempts = new Map<string, number>()` in memory and allows 5 login attempts per email per minute. An attacker sends 15 guesses at one email within a few seconds, and the load balancer spreads them evenly.
>
> How many guesses reach the password check?

> [!check]- Answer & Why  
> **All 15.** Each instance has its own `Map` and sees only 5 requests, so none of them ever counts past 5.
>
> The misconception is that *an in-process counter limits a user across all instances*. It limits a user **per process**. With $N$ instances the real limit can be up to $N$ times what you wrote, and a restart or deploy resets the count to zero.

### Conceptual Why + Worked Example

#### Step 1: Put one counter where every instance can see it

```mermaid
flowchart LR
  A["15 guesses"] --> LB["Load balancer"]
  LB -->|5| I1["Instance 1"]
  LB -->|5| I2["Instance 2"]
  LB -->|5| I3["Instance 3"]
  I1 --> R[("Redis: one counter<br/>reaches 15, so 10 are rejected")]
  I2 --> R
  I3 --> R
```

The counter must be **shared** (all instances use it) and **atomic** (two requests cannot both read "4" and both write "5"). Redis gives you both.

#### Step 2: Fixed window, traced by hand

A **fixed window** works like this: the first request creates a counter that expires after 60 s. Every request adds 1. If the new count is above the limit, reject. When the key expires, the next request starts again from 1.

Limit: **5 per 60 s**. Watch what happens near the 60-second mark.

| Time (s) | Window | Count | Decision |
| --- | --- | --- | --- |
| 0.0 | A opens, ends at 60.0 | 1 | allow |
| 59.1 to 59.7 (4 requests) | A | 2 to 5 | allow all 4 |
| 59.9 | A | 6 | **reject**, retry in 1 s |
| 60.1 | B opens, ends at 120.1 | 1 | allow |
| 60.2 to 60.5 (4 requests) | B | 2 to 5 | allow all 4 |
| 60.6 | B | 6 | **reject**, retry in 60 s |

**9 requests were allowed in 1.4 seconds**, under a rule that says 5 per 60 seconds. The window forgets everything when it expires. This is the fixed window's built-in limit: nearly twice the limit can pass around an edge.

#### Step 3: Token bucket, the same requests

A **token bucket** holds up to $C$ tokens (the *capacity*) and refills at a steady rate. Each allowed request removes 1 token. With less than 1 token, the request is rejected and removes nothing.

Let $C = 5$, refilling 1 token every 12 s (5 per minute), starting full:

| Time (s) | Tokens after refill | Decision | Tokens left |
| --- | --- | --- | --- |
| 0.0 | 5 | allow | 4 |
| 59.1 | 5 (capped) | allow | 4 |
| 59.3 | 4.02 | allow | 3.02 |
| 59.5 | 3.03 | allow | 2.03 |
| 59.7 | 2.05 | allow | 1.05 |
| 59.9 | 1.07 | allow | 0.07 |
| 60.1 to 60.6 | 0.08 to 0.13 | **reject** all 6 | unchanged by rejects |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" aria-label="Same burst under a fixed window and a token bucket (svg_diagram)" fill="currentColor" stroke="currentColor" font-family="sans-serif" font-size="13">  
<text x="10" y="18" stroke="none" font-weight="bold">Same burst, two limiters (svg_diagram)</text>  
<text x="10" y="79" stroke="none">Fixed window</text>  
<text x="10" y="139" stroke="none">Token bucket</text>  
<line x1="420" y1="40" x2="420" y2="160" stroke-dasharray="5 4" />  
<text x="420" y="34" stroke="none" text-anchor="middle">window A ends (60.0 s)</text>  
<g stroke="none"><circle cx="159" cy="75" r="8" /><circle cx="217" cy="75" r="8" /><circle cx="275" cy="75" r="8" /><circle cx="333" cy="75" r="8" /><circle cx="449" cy="75" r="8" /><circle cx="478" cy="75" r="8" /><circle cx="507" cy="75" r="8" /><circle cx="536" cy="75" r="8" /><circle cx="565" cy="75" r="8" /><circle cx="159" cy="135" r="8" /><circle cx="217" cy="135" r="8" /><circle cx="275" cy="135" r="8" /><circle cx="333" cy="135" r="8" /><circle cx="391" cy="135" r="8" /></g>  
<g stroke-width="2.5" fill="none"><path d="M385 69l12 12M397 69l-12 12M588 69l12 12M600 69l-12 12" /><path d="M443 129l12 12M455 129l-12 12M472 129l12 12M484 129l-12 12M501 129l12 12M513 129l-12 12M530 129l12 12M542 129l-12 12M559 129l12 12M571 129l-12 12M588 129l12 12M600 129l-12 12" /></g>  
<text x="159" y="180" stroke="none" text-anchor="middle">59.1 s</text>  
<text x="594" y="180" stroke="none" text-anchor="middle">60.6 s</text>  
<text x="360" y="196" stroke="none" text-anchor="middle">dot = allowed, cross = rejected</text>  
</svg>

The bucket has no edge where its memory is wiped. In any stretch of $T$ seconds, it admits at most:

$$
C + \text{refill rate} \times T
$$

It is **not** "5 in any 60 seconds" either: a full bucket plus 60 s of refill can admit 10. It separates two settings: how big a burst can be ($C$) and how fast use can continue (the refill rate).

#### Step 4: Build the fixed-window limiter

We build the fixed window because it is the simplest to write and to check. Counting and setting the expiry go in one **Lua script** (a small program Redis runs as a single unit). This assumes Redis 7 or later.

```ts
// lib/rate-limit.ts
import 'server-only'
import { z } from 'zod'
import { redis } from './redis'

// NX = set the expiry only if the key has none
const FIXED_WINDOW = `
local count = redis.call('INCR', KEYS[1])
redis.call('PEXPIRE', KEYS[1], ARGV[1], 'NX')
return { count, redis.call('PTTL', KEYS[1]) }
`

const Reply = z.tuple([z.number().int(), z.number().int()])

export type LimitResult =
| { kind: 'allowed' }
| { kind: 'limited'; retryAfterSec: number }
| { kind: 'unavailable' }

export async function hitWindow(
  key: string, limit: number, windowMs: number,
): Promise<LimitResult> {
  let raw: unknown
  try {
    raw = await redis.eval(FIXED_WINDOW, {
      keys: [key],
      arguments: [String(windowMs)],
    })
  } catch (error) {
    console.error('rate limiter unavailable', error)
    return { kind: 'unavailable' } // report it; the caller decides
  }
  const [count, ttlMs] = Reply.parse(raw)
  if (count <= limit) return { kind: 'allowed' }
  return { kind: 'limited', retryAfterSec: Math.max(1, Math.ceil(ttlMs / 1000)) }
}
```

| Line of reasoning | Why |
| --- | --- |
| `INCR` first, then compare | Each request gets its own number, so only the first `limit` pass |
| Expiry inside the same script | A crash cannot leave a counter that never expires |
| `NX` | Later requests do not push the window's end further away |
| `PTTL` (milliseconds left) | Tells the caller when to try again |
| `Reply.parse` | The script's reply is `unknown` until checked |

Create the `redis` client (the `redis` npm package) with `disableOfflineQueue: true`. Then a command sent while disconnected fails at once and reaches your `catch`, instead of waiting in a queue. Start `connect()` without awaiting it when the module loads, so an unreachable Redis does not stall the import. A request that arrives before the connection is ready gets `unavailable`.

On newer servers you may not need the script: Redis 8.8 added `INCREX`, which combines the increment, bounds and expiry in one atomic command. For example, `INCREX key BYINT 1 UBOUND 5 EX 60 ENX`. [redis](https://redis.io/docs/latest/develop/whats-new/8-8/)

#### Step 5: Decide what happens when Redis fails

- **Fail-open:** if the limiter cannot answer, **allow** the request. You keep the feature working and lose protection.
- **Fail-closed:** if the limiter cannot answer, **reject** the request. You keep protection and lose the feature.

Ask: *which harm is worse for this endpoint?* A public document search can fail open. Here is that complete caller, returning `429 Too Many Requests` when limited.

```ts
// lib/client-ip.ts
import 'server-only'
import { headers } from 'next/headers'

export async function clientIp(): Promise<string> {
  const h = await headers()
  // Last entry = the address your own proxy saw
  return h.get('x-forwarded-for')?.split(',').at(-1)?.trim() ?? 'unknown'
}
```

```ts
// app/api/search/route.ts  (imports omitted)
export async function GET(request: Request) {
  const ip = await clientIp()
  const result = await hitWindow(`rl:search:ip:${ip}`, 30, 60_000)

  switch (result.kind) {
    case 'limited':
      return Response.json(
        { type: 'about:blank', title: 'Too Many Requests', status: 429 },
        {
          status: 429,
          headers: {
            'Content-Type': 'application/problem+json',
            'Retry-After': String(result.retryAfterSec), // seconds to wait
          },
        },
      )
    case 'unavailable': // fail OPEN: cheap, public data
    case 'allowed': {
      const q = new URL(request.url).searchParams.get('q') ?? ''
      return Response.json(await searchDocuments(q))
    }
    default:
      return result satisfies never
  }
}
```

The IP code assumes **one reverse proxy you control** (a server that sits in front of your app) that sets or appends `x-forwarded-for`. Without it, the client can type any value into that header and get a fresh counter each time.

#### Step 6: Choose the limit key

**Credential stuffing** means trying email and password pairs leaked from *other* sites. Attackers often use a **botnet**, a large set of hijacked computers, each with its own IP address.

| Attack shape | Per-IP limit | Per-account limit |
| --- | --- | --- |
| 1 IP, 1,000 guesses at 1 account | stops it | stops it |
| 1 IP, 1 guess each at 1,000 accounts | stops it | never trips |
| 1,000 IPs, all at 1 account | never trips | stops it |
| 1,000 IPs, 1 guess each at 1,000 accounts | never trips | never trips |

So the belief that *limiting by IP address stops credential stuffing* is false. Use **both** keys on login. The last row beats both. A site-wide counter of failed logins can reveal it, and a second login factor protects accounts whose password has leaked.

Each key also has a cost. Many honest users can share one IP (an office or school), and an attacker can use up a victim's per-account allowance to keep them out until the window ends.

### Faded Example

Protect login. Allow **20 attempts per IP** and **5 per account** in 15 minutes, and **fail closed**. Fill blanks 1 to 5.

```ts
// app/login/actions.ts  (imports omitted)
'use server'

type LoginState =
| { kind: 'idle' }
| { kind: 'invalid' }
| { kind: 'limited'; retryAfterSec: number }
| { kind: 'unavailable' }

export async function login(
  _prev: LoginState, formData: FormData,
): Promise<LoginState> {
  const parsed = LoginInput.safeParse(Object.fromEntries(formData))
  if (!parsed.success) return { kind: 'invalid' }

  const ip = await clientIp()
  const email = /* BLANK 1 */
  // fixed-length key, no raw address stored in Redis
  const emailHash = createHash('sha256').update(email).digest('hex')

  const rules = [
    [/* BLANK 2 */, 20],
    [/* BLANK 3 */, 5],
  ] as const

  for (const [key, limit] of rules) {
    const result = await hitWindow(key, limit, 15 * 60_000)
    switch (result.kind) {
      case 'limited': /* BLANK 4 */
      case 'unavailable': /* BLANK 5 */
      case 'allowed': break
    }
  }

  return verifyAndStartSession({ ...parsed.data, email })
}
```

> [!question] Fill the blanks
>
> 1. to 5. Write each missing expression or statement.
> 2. Why is the IP rule listed first, and why is password verification *below* the loop?

> [!check]- Answer & Why
>
> 1. `parsed.data.email.trim().toLowerCase()`. Otherwise `Ana@x.ph` and `ana@x.ph` get separate counters for one account. Your user lookup must use the same form.
> 2. `` `rl:login:ip:${ip}` ``. The `login` part keeps this counter apart from the search counter.
> 3. `` `rl:login:acct:${emailHash}` ``. Count the submitted email **whether or not the account exists**, so the limit does not reveal which emails are registered.
> 4. `return { kind: 'limited', retryAfterSec: result.retryAfterSec }`. A Server Action reports an expected outcome as a return value. Show the same message whichever rule tripped.
> 5. `return { kind: 'unavailable' }`. This is fail-closed. The cost is real: no one can log in while Redis is unreachable. Existing sessions keep working if, as assumed here, session checks do not use the limiter.
> 6. An IP that is already over its limit returns early, so it stops adding to other people's account counters. Verification comes last so that a rejected request never tests a password and never spends the CPU and memory of the slow hash.
>
> The check lives inside the action because anyone can send that POST directly, skipping your form.

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| Burst around a window edge | Up to $2L - 1$ pass in moments (limit $L$, window opened by first request) | Accept it, or use a token bucket |
| Windows aligned to the clock | Up to $2L$ can pass | Same |
| `EXPIRE` renewed on every request | A client that keeps retrying never gets unblocked | Set expiry only when absent |
| `INCR` and `EXPIRE` sent separately | A crash between them leaves a permanent block | One script |
| Redis restarts, fails over, or evicts keys | Counts can be lost | Treat the limit as a brake, not a guarantee |
| Success resets the **IP** counter | An attacker logs in to their own account to reset it | Never reset the IP counter |
| No trusted proxy | IP is forged, or everyone shares `unknown` | Fix the deployment before relying on IP |

A limit slows guessing. It does not end it: 5 per 15 minutes is still about $96 \times 5 = 480$ guesses per account per day. Weak passwords remain weak.

`disableOfflineQueue` covers a *disconnected* Redis. A connected Redis that is slow to answer is not handled by this code; the next unit takes that up.

#### When you need the token bucket

Its refill, check, and write must also run as one script. This version uses Redis's own clock, so instances with different clocks agree.

```lua
-- KEYS[1] = bucket, ARGV[1] = capacity, ARGV[2] = ms per token
local t = redis.call('TIME')
local now = t[1] * 1000 + math.floor(t[2] / 1000)
local cap, per = tonumber(ARGV[1]), tonumber(ARGV[2])
local s = redis.call('HMGET', KEYS[1], 'tokens', 'at')
local tokens = tonumber(s[1]) or cap
local at = tonumber(s[2]) or now
tokens = math.min(cap, tokens + (now - at) / per)
local allowed, wait = 0, 0
if tokens >= 1 then
  tokens, allowed = tokens - 1, 1
else
  wait = math.ceil((1 - tokens) * per)
end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'at', now)
redis.call('PEXPIRE', KEYS[1], cap * per) -- by then it would be full anyway
return { allowed, wait }
```

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you answer.

> [!question] Problem 1: Predict the rejections  
> Requests arrive at $t$ = 0, 8, 9, 9.5, 10.5, 11, 11.5, 12 seconds. Which are rejected under each limiter?
>
> - **A:** fixed window, 3 per 10 s, window opened by the first request.
> - **B:** token bucket, capacity 3, 1 token every 4 s, starting full.

> [!check]- Answer & Why  
> **A rejects 9.5 and 12.** The first window covers 0 to 10 and counts 0, 8, 9, then rejects 9.5. A new window opens at 10.5 (ending 20.5) and counts 10.5, 11, 11.5, then rejects 12.
>
> **B rejects 10.5, 11 and 11.5.**
>
| $t$ | 0 | 8 | 9 | 9.5 | 10.5 | 11 | 11.5 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tokens after refill | 3 | 3 (capped) | 2.25 | 1.375 | 0.625 | 0.75 | 0.875 | 1.0 |
| Allowed? | yes | yes | yes | yes | no | no | no | yes |
>
> A forgets all use at second 10. B remembers that the bucket is nearly empty and recovers gradually.

> [!question] Problem 2: Find the faults
>
> 
>
```ts
const failures = Number((await redis.get(key)) ?? 0)
if (failures >= 5) return { kind: 'blocked' }
const ok = await verifyPassword(input)
if (!ok) await redis.incr(key)
```
>
> An attacker sends 50 guesses at the same moment to an account with no earlier failures. How many are tested? What else is wrong?

> [!check]- Answer & Why  
> **Up to all 50.** Each `await` lets other requests run, so they can all read 0 before any of them increments. A single `INCR` is atomic, but *read, decide, then write later* is not.
>
> The key also **never expires**, so after 5 failures the account stays blocked until someone deletes it. Fix both by calling `hitWindow` **before** `verifyPassword`.

> [!question] Problem 3: Transfer to a new endpoint  
> A "Send code by SMS" action texts a 6-digit code to a phone number the visitor types. Each SMS costs money. Choose the limit keys, the failure policy, and where the check goes. Name one more endpoint that needs its own limit.

> [!check]- Answer & Why
>
> - **Per phone number:** stops one person's phone being flooded, even from many IPs.
> - **Per IP:** stops one source cycling through many numbers.
> - **Site-wide daily cap:** bounds the bill when both numbers and IPs vary.
> - **Fail closed:** failing open allows unlimited spending while Redis is down.
> - **Place:** on the server, inside the action, before calling the SMS provider.
>
> The **code verification** step also needs a limit per account or per issued code. A 6-digit code has only 1,000,000 possibilities, so unlimited guesses would find it.

### Retention Anchors

**Login order:**

```mermaid
flowchart TD
  A["Parse and normalise input"] --> B{"IP counter"}
  B -->|allowed| C{"Account counter"}
  B -->|limited or unavailable| X["Return without checking password"]
  C -->|limited or unavailable| X
  C -->|allowed| D["Verify password"]
  D --> E["Create fresh session or uniform failure"]
```

**Decision triggers**

- More than one instance: the counter must be shared.
- Bursts at window edges matter: use a token bucket.
- New limit: ask *what is the attacker varying?* and key on what stays the same.
- New limiter call: decide fail-open or fail-closed explicitly.

**Invariants**

- Count **before** doing the expensive or harmful work.
- Count, compare and expiry happen as one atomic step.
- Every counter key has a TTL.

**Error traps**

- "My `Map` limits each user." It limits each user per process.
- "IP limiting stops credential stuffing." A botnet changes the IP.
- "5 per minute means never more than 5 in any 60 seconds." A fixed window does not promise that, and neither does a token bucket with capacity 5.
