## Observability: Structured Logs, Request IDs, Redaction

### Advance Organizer

**Goal.** Add logging to one request path, inject a failure, and work out what happened from the log output alone.

A **log** is a record your program writes while it runs. **Observability** means being able to work out what a running program did from what it reports.

**What you build on:**

- **Designing for failure (ch08.it07):** calls to a database or cache need timeouts, and your app should degrade in a planned way when they fail.
- **Failure paths (ch04.it08):** expected outcomes such as "not found" are handled as normal results, while unexpected exceptions are thrown and caught by an error boundary.

**When this procedure applies:** any server code where someone may later ask, "What happened to my request?" That covers route handlers, Server Actions, and server rendering.

**The three ideas in this unit:**

| Idea | Plain meaning |
| --- | --- |
| Structured log event | One line per thing that happened, written with named fields |
| Correlation ID | A label shared by every line that belongs to the same piece of work. For one request, we call it the **request ID** |
| Redaction | Keeping secrets and personal data out of the log, or blanking them before the line is written |

> [!question] Entry Prediction  
> Ana and Ben each request an order at about the same moment. Your server prints:
>
> 
>
```text
fetching order
fetching order
session ok
session ok
order sent
Error: canceling statement due to statement timeout
```
>
> Whose request failed, and for which order?

> [!check]- Answer & Why  
> **You cannot tell.** While one request is paused at an `await`, another runs, so their lines interleave. No line says which request, user, or order it belongs to. The error sits right after `order sent`, but being next to each other does not mean one caused the other.
>
> This refutes a common belief: **"Scattered `console.log` lines are enough in production."** They feel enough on your laptop because you send one request at a time.

---

### Conceptual Why + Worked Example

#### Step 1: See the finished result first

Here is one line of the kind you will produce (wrapped here for reading, but written as a single line):

```json
{"event":"db.query_failed","operation":"getOrderFor","errorName":"Error",
 "errorCode":"57014","time":"2026-12-24T02:00:00.060Z","level":"error","requestId":"req-B"}
```

| Part | Question it answers | Why it is a named field |
| --- | --- | --- |
| `event` | What happened? | You can search for the exact name |
| `errorCode` | Which kind of failure? (`57014` is Postgres for "query canceled", which includes statement timeouts) | A code stays stable when message wording changes |
| `time` | When? | Puts events in order |
| `level` | How serious? (`info`, `warn`, `error`) | Lets you find failures first |
| `requestId` | Which request? | Ties this line to its neighbors |

This is a **structured log event**. It is JSON, so a program can filter it by field. `JSON.stringify` also escapes line breaks inside values, so text typed by a user cannot fake a second log line.

`console.log` itself is fine here. It writes to the program's standard output (the text stream you see in the terminal), which hosting platforms usually collect. The problem in the prediction was what the lines *contained*.

#### Step 2: The request path

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Route handler
    participant D as Data access layer
    participant DB as Postgres
    B->>R: GET /api/orders/ord_2
    Note over R: create or read requestId
    Note over R: log request.received
    Note over R: log session.resolved
    R->>D: getOrderFor(userId, orderId)
    D->>DB: SELECT
    DB--xD: error 57014
    D--xR: throws
    Note over R: log db.query_failed
    Note over R: log request.completed with status 503
    R-->>B: 503 and requestId
```

Log at **decision points**: the request arrives, identity is established, access is refused, a dependency fails, the request ends. Each one answers a question you would ask during a real failure.

#### Step 3: Run the complete example

Save this as `lab.ts` and run `node lab.ts` (Node 24, or 22.18 and later, can run this TypeScript file directly). The database is faked so that you can inject a failure on purpose.

```ts
// lab.ts
type Level = "info" | "warn" | "error";

// A discriminated union: each event lists exactly the fields we CHOSE to record.
type LogEvent =
| { event: "request.received"; method: string; route: string }
| { event: "session.resolved"; userId: string | null }
| { event: "order.access_denied"; userId: string; orderId: string;
      reason: "not_found" | "not_owner" }
| { event: "db.query_failed"; operation: string;
      errorName: string; errorCode: string | null }
| { event: "request.completed"; status: number; durationMs: number };

// Record<...> makes the compiler reject a new event that has no level.
const LEVEL: Record<LogEvent["event"], Level> = {
  "request.received": "info",
  "session.resolved": "info",
  "order.access_denied": "warn",
  "db.query_failed": "error",
  "request.completed": "info",
};

// Backstop: blank these keys at any depth.
const BLOCKED = new Set([
  "password", "passwordhash", "token", "sessiontoken",
  "cookie", "set-cookie", "authorization", "email", "phone",
]);

function redact(value: unknown): unknown {
  if (Array.isArray(value)) return value.map(redact);
  if (typeof value !== "object" || value === null) return value;
  return Object.fromEntries(
    Object.entries(value).map(([key, v]) =>
      [key, BLOCKED.has(key.toLowerCase()) ? "[REDACTED]" : redact(v)]),
  );
}

// The closure remembers requestId, so no call site can forget it.
// `write` can be swapped out in tests.
function createLogger(
  requestId: string,
  write: (line: string) => void = console.log,
) {
  return (entry: LogEvent): void => {
    // Trusted fields come LAST, so `entry` cannot overwrite them.
    const record = {
      ...entry,
      time: new Date().toISOString(),
      level: LEVEL[entry.event],
      requestId,
    };
    write(JSON.stringify(redact(record)));
  };
}

// Never log the whole error: pick safe parts.
function describeError(err: unknown): { errorName: string; errorCode: string | null } {
  if (!(err instanceof Error)) return { errorName: "NonError", errorCode: null };
  const errorCode = "code" in err && typeof err.code === "string" ? err.code : null;
  return { errorName: err.name, errorCode };
}

// ---- Fake database with an injected failure ----
type Order = { id: string; ownerId: string; totalCents: number };

const ORDERS = new Map<string, Order>([
  ["ord_1", { id: "ord_1", ownerId: "u_ana", totalCents: 1200 }],
  ["ord_3", { id: "ord_3", ownerId: "u_ben", totalCents: 500 }],
]);

const sleep = (ms: number) => new Promise<void>((done) => setTimeout(done, ms));

async function queryOrder(id: string): Promise<Order | null> {
  await sleep(id === "ord_2" ? 50 : 10);
  if (id === "ord_2") { // injected failure
    throw Object.assign(
      new Error("canceling statement due to statement timeout"),
      { code: "57014" },
    );
  }
  return ORDERS.get(id) ?? null;
}

// ---- Data access layer: ownership is enforced here ----
type OrderResult =
| { ok: true; order: { id: string; totalCents: number } }
| { ok: false; reason: "not_found" | "not_owner" };

async function getOrderFor(userId: string, orderId: string): Promise<OrderResult> {
  const row = await queryOrder(orderId);
  if (!row) return { ok: false, reason: "not_found" };
  if (row.ownerId !== userId) return { ok: false, reason: "not_owner" };
  return { ok: true, order: { id: row.id, totalCents: row.totalCents } };
}

// ---- Request path ----
async function handleGetOrder(
  requestId: string, userId: string | null, orderId: string,
): Promise<void> {
  const log = createLogger(requestId);
  const startedAt = performance.now();
  let status = 500;
  log({ event: "request.received", method: "GET", route: "/api/orders/[id]" });
  try {
    log({ event: "session.resolved", userId });
    if (userId === null) { status = 401; return; }

    const result = await getOrderFor(userId, orderId);
    if (!result.ok) {
      log({ event: "order.access_denied", userId, orderId, reason: result.reason });
      status = 404; // same answer for "missing" and "not yours"
      return;
    }
    status = 200;
  } catch (err) {
    log({ event: "db.query_failed", operation: "getOrderFor", ...describeError(err) });
    status = 503;
  } finally {
    // `finally` runs after success, early return, or a caught error.
    log({ event: "request.completed", status,
          durationMs: Math.round(performance.now() - startedAt) });
  }
}

// Three overlapping requests. Fixed IDs keep the lab easy to read.
Promise.all([
  handleGetOrder("req-A", "u_ana", "ord_1"),
  handleGetOrder("req-B", "u_ben", "ord_2"),
  handleGetOrder("req-C", "u_ana", "ord_3"),
]);
```

#### Step 4: Why each choice works

1. **One ID per request** removes the guessing caused by interleaving. This is the **correlation ID**.
2. **Typed events** make you decide in advance which fields to record. This "allow only what is listed" approach is called an **allowlist**, and it is your main protection.
3. **`redact`** is a **denylist** (block the listed names). It is the second layer, for when something slips through.
4. **`describeError`** exists because `JSON.stringify(new Error("x"))` gives `{}`, so logging the object loses the information. Logging every property instead can leak data: a Postgres duplicate-key error has a `detail` text that contains the duplicated value, such as an email address.
5. **Expected and unexpected outcomes stay distinct.** "Not your order" is a returned value logged as `warn`. A timeout is a thrown exception logged as `error`.
6. **The response hides what the log keeps.** The caller gets 404 either way, so they learn nothing about other people's orders. Your log records `not_owner`.

#### Step 5: Reconstruct the failure

The output, with `time` shortened and durations approximate:

```text
{"event":"request.received",...,"requestId":"req-A"}
{"event":"session.resolved","userId":"u_ana",...,"requestId":"req-A"}
{"event":"request.received",...,"requestId":"req-B"}
{"event":"session.resolved","userId":"u_ben",...,"requestId":"req-B"}
{"event":"request.received",...,"requestId":"req-C"}
{"event":"session.resolved","userId":"u_ana",...,"requestId":"req-C"}
{"event":"request.completed","status":200,"durationMs":10,...,"requestId":"req-A"}
{"event":"order.access_denied","userId":"u_ana","orderId":"ord_3","reason":"not_owner",...,"requestId":"req-C"}
{"event":"request.completed","status":404,"durationMs":11,...,"requestId":"req-C"}
{"event":"db.query_failed","operation":"getOrderFor","errorName":"Error","errorCode":"57014",...,"requestId":"req-B"}
{"event":"request.completed","status":503,"durationMs":50,...,"requestId":"req-B"}
```

First find a line with `"level":"error"`, copy its `requestId`, then filter on it. `grep` is a terminal command that keeps only matching lines:

```bash
node lab.ts | grep '"requestId":"req-B"'
# Windows PowerShell: node lab.ts | Select-String '"requestId":"req-B"'
```

The story from those four lines: Ben (`u_ben`) asked for an order. `getOrderFor` failed with a query cancellation after about 50 ms, and he received a 503.

One gap remains: **which order?** `orderId` appears only in the denial event, so the failure line does not say. Add `orderId` to `db.query_failed` and run it again. Gaps like this are why you practice reconstruction before a real failure.

#### Step 6: Types do not redact

Add this inside `handleGetOrder`:

```ts
const user = { id: "u_ana", email: "ana@example.com", passwordHash: "$argon2id$..." };
const entry = { event: "session.resolved" as const, userId: user.id, ...user };
log(entry); // compiles
```

TypeScript checks for extra properties on object literals passed directly, and `entry` is a variable. Its type is structurally compatible, and types are erased before the program runs. Every property reaches `JSON.stringify`. Here `redact` blanks `email` and `passwordHash`, but it would miss a sensitive field named `homeAddress`. **Pick fields one by one and never spread a record into a log.**

This also refutes **"Logging the full request body is harmless."** A login body contains the password in readable form. Logging it stores that password in your log system, which defeats the slow hashing you used to protect it in the database. A free-text field can hide a card number under an innocent key such as `notes`, where key-based redaction cannot see it.

An internal `userId` is safer than an email address, but it still points to a person. Limit who can read the logs and delete them after a set period.

#### Step 7: Wire it into Next.js

Move the types, `LEVEL`, `BLOCKED`, `redact`, `createLogger`, and `describeError` into `lib/log.ts` and export what other files use.

Create the ID once, in `proxy.ts` (the name Next.js 16 gave to the former `middleware.ts`): [github](https://github.com/developerEhsan/nextjs-logger)

```ts
// proxy.ts
import { NextResponse, type NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const requestId = crypto.randomUUID();
  const headers = new Headers(request.headers);
  headers.set("x-request-id", requestId); // overwrite whatever the client sent

  const response = NextResponse.next({ request: { headers } }); // to your server code
  response.headers.set("x-request-id", requestId);              // to the caller
  return response;
}
```

A client is outside your trust boundary, so it could send a duplicate or misleading ID. If your proxy already does optimistic redirects, merge this into that function.

Read the ID where the work happens, and put it in error bodies so a user can quote it:

```ts
// In a route handler
const requestId = request.headers.get("x-request-id") ?? crypto.randomUUID();

// In a Server Component or Server Action (headers from "next/headers")
const idForAction = (await headers()).get("x-request-id") ?? crypto.randomUUID();

// lib/problem.ts
export function problem(status: number, title: string, requestId: string): Response {
  return Response.json(
    { type: "about:blank", title, status, requestId },
    { status, headers: { "content-type": "application/problem+json" } },
  );
}
```

#### Step 8: Add a safety net for uncaught errors

Next.js lets you export an `onRequestError` function from `instrumentation.ts` to track server errors. Be selective with its arguments: `request.path` can include the query string, and `request.headers` is provided too. Headers can carry the session cookie. The reference example sends the whole `request` object to a reporting service, so do not copy that part unchanged. [nextjs](https://nextjs.org/docs/pages/api-reference/next-config-js/instrumentationHook)

First add this event to `LogEvent`, with level `error` in `LEVEL`:

```ts
| { event: "request.unhandled_error"; method: string; route: string;
    digest: string | null; errorName: string; errorCode: string | null }
```

```ts
// instrumentation.ts
import type { Instrumentation } from "next";
import { createLogger, describeError } from "@/lib/log";

export const onRequestError: Instrumentation.onRequestError = (err, request, context) => {
  const id = request.headers["x-request-id"];
  createLogger(typeof id === "string" ? id : "unknown")({
    event: "request.unhandled_error",
    method: request.method,
    route: context.routePath, // the route file pattern, not the raw URL
    digest: typeof err === "object" && err !== null && "digest" in err
      ? String(err.digest) : null,
    ...describeError(err),
  });
};
```

The **digest** is a short code Next.js attaches to certain server errors. In production, your `error.tsx` receives it as `error.digest`. Showing it on the error screen lets a user's report lead you to this line.

---

### Faded Example

Instrument a login route. The response must stay identical for an unknown email and a wrong password, to prevent account enumeration. Fill in the four TODOs.

```ts
// Add to LogEvent (and give each a level)
| { event: "auth.input_rejected"; /* TODO 1: fields */ }
| { event: "auth.login_failed";   /* TODO 2: fields */ }
| { event: "auth.login_succeeded"; userId: string }
| { event: "auth.login_errored"; errorName: string; errorCode: string | null }
```

```ts
export async function POST(request: Request): Promise<Response> {
  const requestId = request.headers.get("x-request-id") ?? crypto.randomUUID();
  const log = createLogger(requestId);
  try {
    const input = LoginSchema.safeParse(await request.json().catch(() => null));
    if (!input.success) {
      // TODO 1: log it
      return problem(400, "Invalid input", requestId);
    }
    const user = await findUserByEmail(input.data.email);
    // verifyPassword does the same hashing work when user is null
    const passwordOk = await verifyPassword(user, input.data.password);
    if (!user || !passwordOk) {
      // TODO 2: log it
      return problem(401, "Invalid email or password", requestId);
    }
    const token = await createSession(user.id);
    // TODO 3: log it
    return sessionResponse(token);
  } catch (err) {
    // TODO 4: log it
    return problem(500, "Login failed", requestId);
  }
}
```

> [!question] Fill the four TODOs  
> For each, ask: what will I need to know later, and what must never be written down?

> [!check]- Answer & Why  
> **TODO 1**, type `fields: string[]`:
>
> 
>
```ts
log({ event: "auth.input_rejected",
      fields: input.error.issues.map((i) => i.path.join(".")) });
```
>
> Field *names* show what was wrong. Field *values* could include the password.
>
> **TODO 2**, type `userId: string | null; reason: "unknown_email" | "wrong_password"`:
>
> 
>
```ts
log({ event: "auth.login_failed", userId: user?.id ?? null,
      reason: user ? "wrong_password" : "unknown_email" });
```
>
> The caller sees one uniform response, while your restricted log keeps the real reason. Do not record the email address that was typed. People sometimes type a password into the email box.
>
> **TODO 3:**
>
> 
>
```ts
log({ event: "auth.login_succeeded", userId: user.id });
```
>
> Never log `token`. Anyone who reads it could use that session.
>
> **TODO 4:**
>
> 
>
```ts
log({ event: "auth.login_errored", ...describeError(err) });
```
>
> You get the kind of failure without dumping an object that may hold query values.

---

### Boundary Conditions & Failure Modes

**Logs answer only what you chose to record.** You saw this with the missing `orderId`. Logs are good for "what happened to this request?" They are often a poor tool for "are timeouts becoming more common?" or "which step is making requests slow?" Those usually call for **metrics** (numbers counted over time) or **traces** (timed records of each step inside a request). This unit does not teach either.

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| Secret inside a string, such as `?token=abc` or an error message | Key-based redaction does not see it | Log route patterns and error codes, not raw URLs or messages |
| You catch an error and return a response | `onRequestError` does not receive it, because it never reached the framework | Log inside your `catch` |
| Code inside a `'use cache'` function | It logs only when the function actually runs, not on cache hits | Log the request outside it |
| Passing `requestId` into a `'use cache'` function | The ID becomes part of the cache key, so every request misses | Keep request-specific values out |
| A path your `proxy.ts` matcher skips | The client's own `x-request-id` reaches your code | Cover every path that reads it |
| Your app calls another service | The ID stops at your app | Send it in a header, and have that service log it |
| The user retries | Each attempt gets a new request ID | Connect attempts by user and resource ID, or by idempotency key |
| `request.received` with no `request.completed` | The request may still be hanging, the process may have died, or the line was lost | Treat the gap as a clue, then check timeouts and health |
| A value `JSON.stringify` cannot handle (`BigInt`, a circular object) | The log call itself throws | Keep event fields to strings, numbers, booleans, `null`, and simple arrays |

If a session token does reach your logs, treat it as exposed and revoke that session. Deleting the line does not undo copies or earlier reading.

---

### Exit Check (Unassisted Problem & Transfer)

Attempt both without scrolling up.

> [!question] Part A: Instrument and test a path  
> Write `updateProfile(requestId, userId, input, save, write?)`, where `input` is `{ displayName: string; phone: string }` and `save` writes to the database. Phone numbers are unique.
>
> Requirements:
>
> 1. Define your events and log at each decision point.
> 2. Return 204 on success, 409 if the phone is taken (error code `23505`), and 503 otherwise.
> 3. Write a `node:test` that injects a duplicate-phone error whose `detail` contains the number. Prove that every line shares the request ID and that the number appears nowhere.
> 4. Change the injected error to a timeout. Using only the captured lines, write one sentence saying what happened.

> [!check]- Answer & Why  
> Add these to `LogEvent`, with levels `info`, `warn`, and `error`:
>
> 
>
> ```ts
| { event: "profile.update_requested"; userId: string; changedFields: string[] }
| { event: "profile.update_rejected"; userId: string; reason: "phone_taken" }
| { event: "profile.update_failed"; userId: string;
>     errorName: string; errorCode: string | null }
```



```ts
type Profile = { displayName: string; phone: string };

export async function updateProfile(
  requestId: string, userId: string, input: Profile,
  save: (userId: string, input: Profile) => Promise<void>,
  write?: (line: string) => void,
): Promise<number> {
  const log = createLogger(requestId, write);
  const startedAt = performance.now();
  let status = 500;
  try {
    log({ event: "profile.update_requested", userId,
          changedFields: Object.keys(input) });
    await save(userId, input);
    status = 204;
  } catch (err) {
    const info = describeError(err);
    if (info.errorCode === "23505") { // phone is this table's only unique column
      log({ event: "profile.update_rejected", userId, reason: "phone_taken" });
      status = 409;
    } else {
      log({ event: "profile.update_failed", userId, ...info });
      status = 503;
    }
  } finally {
    log({ event: "request.completed", status,
          durationMs: Math.round(performance.now() - startedAt) });
  }
  return status;
}
```
>
> 
>
```ts
// in your test file, import updateProfile from the file that defines it
import { test } from "node:test";
import assert from "node:assert/strict";

test("phone conflict is traceable and leaks nothing", async () => {
  const lines: string[] = [];
  const save = async () => {
    throw Object.assign(new Error("duplicate key value"), {
      code: "23505", detail: "Key (phone)=(+15550100) already exists.",
    });
  };
  const status = await updateProfile(
    "req-T", "u_ana", { displayName: "Ana", phone: "+15550100" },
    save, (line) => lines.push(line),
  );
  assert.equal(status, 409);
  assert.ok(lines.some((l) => JSON.parse(l).event === "profile.update_rejected"));
  assert.ok(lines.every((l) => JSON.parse(l).requestId === "req-T"));
  assert.ok(!lines.join("\n").includes("+15550100"));
});
```
>
> **Why it works:** you record field names, not values. A taken phone number is an expected outcome, so it gets its own event and is not reported as a crash. The last assertion is a negative test: it proves something is *absent*, which reading the code casually can miss.
>
> For the timeout, a good sentence is: "Request req-T, from u_ana, tried to change her display name and phone, the save was canceled by the database, and she received a 503."

> [!question] Part B: Transfer to a case you have not seen  
> A user reports: "Cancelling my order showed an error. I clicked again and it said it was already cancelled." Times are shortened.
>
> 
>
```text
{"time":"10:00:00.100","requestId":"a1","event":"session.resolved","userId":"u_7"}
{"time":"10:00:00.130","requestId":"a1","event":"order.cancelled","userId":"u_7","orderId":"ord_42"}
{"time":"10:00:00.900","requestId":"c3","event":"session.resolved","userId":"u_9"}
{"time":"10:00:02.131","requestId":"a1","event":"cache.invalidate_failed","errorName":"TimeoutError"}
{"time":"10:00:02.133","requestId":"a1","event":"request.completed","status":500}
{"time":"10:00:02.500","requestId":"c3","event":"request.completed","status":200}
{"time":"10:00:05.000","requestId":"b2","event":"session.resolved","userId":"u_7"}
{"time":"10:00:05.020","requestId":"b2","event":"order.cancel_rejected","orderId":"ord_42","reason":"already_cancelled"}
{"time":"10:00:05.021","requestId":"b2","event":"request.completed","status":409}
```
>
> `order.cancelled` is logged only after the database commit.
>
> 1. Is the order cancelled? Explain what happened.
> 2. What should the code do differently?
> 3. Name one thing these logs cannot tell you.

> [!check]- Answer & Why
>
> 1. **Yes.** Request `a1` committed the cancellation. Removing the old cached copy then timed out after about 2 seconds, and the handler turned that into a 500. The user was told it failed although the change was saved. The retry `b2` found the order already cancelled. `c3` belongs to another user and is unrelated.
> 2. After a commit, a failed cache invalidation should not report the whole operation as failed. Return success, log the failure as `warn` or `error`, retry the invalidation with backoff if it matters, and rely on the TTL to limit how long stale data lasts. This is graceful degradation.
> 3. Possible answers: whether anyone saw the stale order, how often invalidation times out, or why the cache was slow. The first needs events you did not record. The other two point toward metrics and traces.
>
> **Why this is a transfer:** the line that looks like the failure (the 500) does not tell you whether the change happened. You need the order of events within one request ID, then a link to the retry through `userId` and `orderId`.

---

### Retention Anchors

**Decision triggers**

- Writing a `catch` that returns a response? Log an event there.
- Adding a log field? Ask which future question it answers and whether it could hold a secret or personal data.
- Returning an error to a caller? Include the request ID.

**Rules that should always hold**

- Every line from a request carries the same server-created ID.
- Events list chosen fields. Redaction by key name is only the backstop.
- Passwords, session tokens, cookies, and whole request bodies are never logged.

**Error traps**

- "It has a type, so it is safe to log." Types are erased, and extra properties can slip through.
- "I logged the error object." It may serialize to `{}`, or carry values you did not intend to keep.
- "No error line, so nothing failed." You may not have logged that path.
- "Logs will tell me the trend." Counting and timing over many requests usually needs other tools.
