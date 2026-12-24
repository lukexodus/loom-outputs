## Connections and Pooling

### Advance Organizer

Your app can already send safe, parameterized SQL through a typed data access layer. This unit is about the **pipe** that SQL travels through. Pipes cost time to open, and Postgres allows only a limited number of them.

| Term | Plain meaning |
| --- | --- |
| **Connection** | An open, logged-in conversation between your program and Postgres |
| **Handshake** | The back-and-forth messages that set a connection up |
| **Backend** | The separate server process Postgres runs to serve one connection |
| **Pool** | An object that keeps connections open and lends them out |
| **Check out / release** | Borrow a connection from the pool / give it back |
| **Process** | One running copy of a program, with its own memory |
| **Instance** | One running copy of your app server |

**What you need from earlier:**

- **Data access layer (ch05.it02):** your functions send SQL text and parameters separately, then return DTOs (plain objects shaped for the caller).
- **`await` (ch00.it08):** it pauses one async function while other work carries on, so many queries can be in progress at once.
- **Modules (ch00.it06):** a process runs a module's top-level code on first import, then reuses the result.

This unit uses `pg` (also called node-postgres) as the Postgres library.

> [!question] Entry Prediction  
> Postgres allows 10 connections and keeps 3 of them for administrators. You run **two** copies of your app, each with a pool of up to 5 connections. Each copy gets 5 requests at once, and each query takes 1 second.
>
> Do all 10 finish after about 1 second, do some wait, or do some fail?

> [!check]- Answer & Why  
> **7 succeed and 3 fail immediately.** The app may use only $10 - 3 = 7$ connections. Each pool believes it may open 5, and neither knows the other exists. Postgres refuses the extra 3. It does not hold them in a line.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Opening a connection costs something

Before your first query can run, several things happen:

1. The network link is set up.
2. Encryption is negotiated, if it is turned on.
3. Your password is checked.
4. Postgres starts a backend process, which uses server memory.

This script compares opening a new connection every time with reusing one.

```js
// cost.mjs
import { Client, Pool } from "pg";
const url = process.env.DATABASE_URL, N = 50;

let t = performance.now();
for (let i = 0; i < N; i++) {
  const c = new Client({ connectionString: url }); // one single connection
  await c.connect();
  await c.query("SELECT 1");
  await c.end();
}
console.log(`new each time: ${((performance.now() - t) / N).toFixed(1)} ms`);

const pool = new Pool({ connectionString: url, max: 1 });
await pool.query("SELECT 1"); // open it once, outside the timing
t = performance.now();
for (let i = 0; i < N; i++) await pool.query("SELECT 1");
console.log(`reused:        ${((performance.now() - t) / N).toFixed(1)} ms`);
await pool.end();
```

[Verified] On my test machine (PostgreSQL 16, same computer, password login, no encryption), a new connection per query took **5.6 ms** and a reused one took **0.2 ms**. [Inference] Across a real network with encryption, the gap is usually larger.

#### Step 2: A pool is a fixed set of seats with a waiting line

Set up a deliberately tiny server so the limits are easy to hit. These are macOS/Linux shell commands.

```bash
docker run --name pooltest -e POSTGRES_PASSWORD=pw -p 5433:5432 \
  -d postgres:16 -c max_connections=10
# wait a few seconds for startup, then make a NON-administrator login:
docker exec pooltest psql -U postgres -c "create role app login password 'app'"
npm install pg
export DATABASE_URL=postgres://app:app@localhost:5433/postgres
```

[Unverified] I ran the same settings on a directly installed PostgreSQL 16, not through these Docker commands.

```js
// burst.mjs
import { Pool } from "pg";
const max = Number(process.env.MAX ?? 3);
const n = Number(process.env.N ?? 7);
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max,
  connectionTimeoutMillis: Number(process.env.WAIT ?? 0), // 0 = wait forever
});
const start = Date.now();
const secs = () => ((Date.now() - start) / 1000).toFixed(1);

const jobs = Array.from({ length: n }, async (_, i) => {
  try {
    await pool.query("SELECT pg_sleep(1)"); // a query that takes 1 second
    console.log(`request ${i + 1} done at ${secs()}s`);
  } catch (e) {
    console.log(`request ${i + 1} FAILED at ${secs()}s: ${e.code ?? "-"} ${e.message}`);
  }
});
console.log(`total=${pool.totalCount} idle=${pool.idleCount} waiting=${pool.waitingCount}`);
await Promise.all(jobs);
await pool.end();
```

**Worked trace:** run `MAX=3 N=7 node burst.mjs`. [Verified] It prints `total=3 idle=0 waiting=4`, then:

| Time | Using the 3 connections | Still in line | Why |
| --- | --- | --- | --- |
| 0 s | requests 1, 2, 3 | 4, 5, 6, 7 | The pool may not open a 4th |
| 1 s | requests 4, 5, 6 | 7 | 1, 2, 3 released their connections |
| 2 s | request 7 | none | 4, 5, 6 released |
| 3 s | none | none | All done |

Each query takes 1 second, yet request 7 took 3 seconds. The extra 2 seconds were spent **waiting for a connection**.

**Now limit the wait:** `MAX=3 N=9 WAIT=1500 node burst.mjs`. [Verified] Requests 1 to 6 succeed. Requests 7, 8 and 9 fail at 1.5 s with `timeout exceeded when trying to connect`, because their turn would not have come until 2 s.

This is **pool exhaustion**: every connection is checked out, so new work must wait or give up. The library's default wait limit is 0, meaning there is no timeout, so set one. [node-postgres](https://node-postgres.com/apis/pool)

#### Step 3: Every process has its own pool

Run two copies of the program, 0.3 seconds apart. The `&` starts the first one in the background.

```bash
MAX=5 N=5 node burst.mjs & sleep 0.3; MAX=5 N=5 node burst.mjs
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Two process pools competing for one Postgres connection limit</title>  
<rect x="0" y="0" width="640" height="290" fill="`#ffffff`" />  
<text x="10" y="18" font-weight="bold" fill="`#111827`">(svg_diagram) Two pools, one shared server limit</text>  
<rect x="10" y="40" width="220" height="80" rx="8" fill="none" stroke="`#2563eb`" stroke-width="2" />  
<text x="20" y="60" fill="`#111827`">Process 1: pool max 5</text>  
<g fill="`#2563eb`"><rect x="20" y="75" width="30" height="30" /><rect x="60" y="75" width="30" height="30" /><rect x="100" y="75" width="30" height="30" /><rect x="140" y="75" width="30" height="30" /><rect x="180" y="75" width="30" height="30" /></g>  
<rect x="10" y="160" width="220" height="80" rx="8" fill="none" stroke="`#d97706`" stroke-width="2" />  
<text x="20" y="180" fill="`#111827`">Process 2: pool max 5</text>  
<g fill="`#d97706`"><rect x="20" y="195" width="30" height="30" /><rect x="60" y="195" width="30" height="30" /></g>  
<g fill="`#ffffff`" stroke="`#dc2626`" stroke-width="2"><rect x="100" y="195" width="30" height="30" /><rect x="140" y="195" width="30" height="30" /><rect x="180" y="195" width="30" height="30" /></g>  
<g fill="`#dc2626`" font-size="18" text-anchor="middle"><text x="115" y="216">✕</text><text x="155" y="216">✕</text><text x="195" y="216">✕</text></g>  
<rect x="390" y="40" width="240" height="200" rx="8" fill="none" stroke="`#111827`" stroke-width="2" />  
<text x="402" y="62" fill="`#111827`">Postgres: max_connections = 10</text>  
<g fill="`#2563eb`"><rect x="405" y="80" width="34" height="34" /><rect x="449" y="80" width="34" height="34" /><rect x="493" y="80" width="34" height="34" /><rect x="537" y="80" width="34" height="34" /><rect x="581" y="80" width="34" height="34" /></g>  
<g fill="`#d97706`"><rect x="405" y="130" width="34" height="34" /><rect x="449" y="130" width="34" height="34" /></g>  
<g fill="`#9ca3af`"><rect x="493" y="130" width="34" height="34" /><rect x="537" y="130" width="34" height="34" /><rect x="581" y="130" width="34" height="34" /></g>  
<text x="405" y="192" fill="`#111827`">Colored: 7 slots the app can use</text>  
<text x="405" y="212" fill="`#111827`">Gray: 3 kept for administrators</text>  
<path d="M230 88 L385 97" stroke="`#2563eb`" stroke-width="2" fill="none" />  
<path d="M385 97 l-10 -5 l0 9 z" fill="`#2563eb`" />  
<text x="272" y="82" fill="`#2563eb`">5 accepted</text>  
<path d="M230 200 L385 150" stroke="`#d97706`" stroke-width="2" fill="none" />  
<path d="M385 150 l-11 -1 l3 9 z" fill="`#d97706`" />  
<text x="245" y="168" fill="`#d97706`">2 accepted</text>  
<text x="10" y="268" fill="`#dc2626`">3 connection attempts from Process 2 are refused at once (error code 53300)</text>  
</svg>

[Verified] Process 1 completed all 5. Process 2 completed 2, and the other 3 failed at 0.0 s:

```text
53300 remaining connection slots are reserved for roles with the SUPERUSER attribute
```

A **superuser** is an administrator login. `53300` is Postgres's error code for "too many connections". [Inference] When even the reserved slots are full, the message reads `sorry, too many clients already` instead, and wording varies between versions, so check the code.

#### Step 4: The rule

On a real server, `max_connections` is typically 100 by default, and 3 slots are reserved for superusers. A second reservation setting, `reserved_connections`, defaults to zero. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-connection.html)

$$
\text{available} = \text{max\_connections} - \text{all reserved slots}
$$

$$
\text{demand} = (\text{instances} \times \text{processes each} \times \text{pools per process} \times \text{pool max}) + \text{other clients}
$$

- **Inside one process:** more queries in progress than `max` means they **queue**.
- **Across all processes:** trying to open more connections than `available` means Postgres **refuses**.
- **Keep it safe:** $\text{demand} \le \text{available}$, even at your highest instance count.

"Other clients" means anything else that logs in: migration runs, scripts, your own `psql` window.

#### Complete worked example: choosing `max`

**Given:** `max_connections` is 100. The web app runs 4 instances with 1 process each. A report script uses up to 4 connections, migrations use 1, and you want 5 spare.

1. **Find what is available:** $100 - 3 = 97$. The 3 are superuser slots.
2. **Subtract other clients and spare:** $97 - 4 - 1 - 5 = 87$ for the web app.
3. **Count the worst-case instances:** during a deploy, old and new copies may run together, so plan for $4 \times 2 = 8$.
4. **Divide and round down:** $\lfloor 87 / 8 \rfloor = 10$. A value of 11 would demand 88, which is too many.
5. **Check the queue:** if each query holds a connection for 20 ms, one pool can finish at most $10 / 0.02 = 500$ queries per second. [Inference] That assumes the database itself can keep up.

**One page can use several connections.** Queries started together run on separate connections:

```tsx
export default async function DashboardPage() {
  const [tickets, users, notices] = await Promise.all([
    getOpenTickets(), getActiveUsers(), getNotices(),
  ]);
  // ...render the three lists
}
```

With `max` at 10, three of these renders can hold 9 connections at once. A fourth render gets one connection immediately, and its other two queries wait.

> [!question] Faded example: fill in the blanks  
> `max_connections` is 50 with 3 superuser slots. Other clients need 7. Your host runs up to 20 instances, 1 process each.
>
> 1. Available to the web app: ____
> 2. Largest safe pool `max`: ____
> 3. The host suddenly starts 60 instances. What happens?

> [!check]- Answer & Why
>
> 1. $50 - 3 - 7 = 40$.
> 2. $\lfloor 40 / 20 \rfloor = 2$.
> 3. Demand becomes $60 \times 2 = 120$, far above 40. Some connection attempts are refused. A smaller pool cannot fix this, since even `max: 1` demands 60. You must cap the instance count, add an external pooler (below), or raise the server limit and pay for the extra memory.

#### Writing the shared pool module

Install with `npm install pg zod server-only` and `npm install -D @types/pg`.

```ts
// src/lib/db.ts
import "server-only";
import { Pool, type QueryResultRow } from "pg";
import { z } from "zod";

const Env = z.object({
  DATABASE_URL: z.string().min(1),
  DB_POOL_MAX: z.coerce.number().int().positive().default(5),
});

function createPool(): Pool {
  const env = Env.parse(process.env);
  const pool = new Pool({
    connectionString: env.DATABASE_URL,
    max: env.DB_POOL_MAX,
    connectionTimeoutMillis: 2_000,
    idleTimeoutMillis: 10_000,
  });
  pool.on("error", (err) => {
    console.error("idle Postgres client failed:", err.message);
  });
  return pool;
}

const globalForDb = globalThis as typeof globalThis & { pgPool?: Pool };

export const pool = globalForDb.pgPool ?? createPool();

if (process.env.NODE_ENV !== "production") {
  globalForDb.pgPool = pool;
}

export async function query<Row extends QueryResultRow>(
  text: string,
  params: readonly unknown[] = [],
): Promise<Row[]> {
  const result = await pool.query<Row>(text, [...params]);
  return result.rows;
}
```

[Verified] This type-checks under `strict`.

| Line | Why it is there |
| --- | --- |
| `import "server-only"` | Database code and its password must stay out of browser code |
| `Env.parse` | Bad configuration fails when the module loads, with a clear error |
| `max` from the environment | Each deployment has its own arithmetic |
| `connectionTimeoutMillis` | A waiting request fails after 2 s instead of hanging |
| `idleTimeoutMillis` | Connections unused for 10 s are closed, freeing server slots |
| `pool.on("error", …)` | An unhandled error from an idle connection can crash the process |
| `globalThis` | A spot that survives when a module is run again in the same process |
| `query` | Borrows, runs and releases for you; `Row` is still an unchecked claim |

#### Why `globalThis`? Hot reload

**Hot reload** means the development server re-runs changed modules without restarting the process. A plain `const pool = new Pool()` then runs again and makes a second pool.

This script imitates a reload. Adding a different `?v=` to the import makes Node run the file again.

```js
// reload.mjs
for (let v = 1; v <= 3; v++) {
  const { pool } = await import(`./src/lib/db.ts?v=${v}`);
  await pool.query("SELECT 1");
}
const { query } = await import("./src/lib/db.ts?v=4");
const rows = await query(
  "SELECT count(*)::int AS n FROM pg_stat_activity WHERE usename = current_user",
); // pg_stat_activity is Postgres's list of current connections
console.log("open connections:", rows[0].n);
process.exit(0);
```

```bash
node --conditions=react-server reload.mjs                      # stash on
NODE_ENV=production node --conditions=react-server reload.mjs  # stash skipped
```

The `--conditions` flag lets the `server-only` import work outside Next.js.

[Verified] On Node 22.24, the first run reports **1** open connection and the second reports **4**. The second run only switches the stash off to show its effect. A real production process does not hot reload. [Inference] Next.js development reloads behave like this imitation, but I did not run a Next.js server.

### First-Principles Mechanism & Misconceptions

**The causal chain:**

- A connection needs setup work and a backend process, so **reuse** it.
- Each backend uses server resources, so the server **caps** the count.
- A pool lives in one process's memory, so it can limit **only that process**.
- Total demand is therefore a **sum over every pool**, which no single pool can see.

#### Misconception 1: "Each request should open its own connection"

> [!question] Predict  
> A function runs `const pool = new Pool()` inside itself, queries, and returns. It never calls `pool.end()`. What happens under 200 requests at once?

> [!check]- Answer & Why  
> **Refute:** this creates 200 separate pools. The `max` of each limits nothing across them, so they try to open about 200 connections. A server with 100 slots refuses many of them. Every request also pays the setup cost.
>
> **Repair:** create the pool once at module level and import it everywhere. Requests share **connections over time**, one user of a connection at a time.

#### Misconception 2: "A bigger pool always means more throughput"

**Throughput** means how much work finishes per second.

> [!question] Predict  
> You run 80 queries that each need heavy computing on a database server with 1 processor core. Is a pool of 40 about 10 times faster than a pool of 4?

> [!check]- Answer & Why  
> **Refute:** no. One core does one computation at a time, and 40 backends must take turns on it. In my runs the total time stayed roughly flat.
>
> **Repair:** extra connections help only while the server has spare capacity to use them.

[Verified] Time to finish 80 queries on a 1-core test machine:

| Pool `max` | Computing query (two runs) | Waiting query, 50 ms sleep (one run) |
| --- | --- | --- |
| 1 | 2.85 s, 3.04 s | 4.08 s |
| 4 | 2.08 s, 3.77 s | 1.02 s |
| 16 | 2.29 s, 2.99 s | 0.26 s |
| 40 | 2.27 s, 3.58 s | 0.11 s |

The computing column is noisy, but shows no steady gain. The waiting column improves sharply, because a sleeping query uses almost no processor. So a bigger pool **can** help when queries mostly wait and the server has free slots. Real queries fall between these two extremes, so measure yours.

#### Boundary conditions: where the simple model changes

**Hot reload.** An abandoned pool closes its idle connections after 10 seconds by default, so leaks show up mainly when you save often or raise that limit. Also, the stashed pool keeps its old settings. Restart the development server after changing them. [github](https://github.com/brianc/node-postgres-docs/blob/f38a3ab17959e9f5cb22d04d34a5ae8f75a839fd/content/api/1-pool.mdx)

**External pooler.** This is a separate program, such as **PgBouncer**, sitting between your app and Postgres. Your pools connect to it, and it uses its own smaller set of real server connections. The arithmetic then has two halves:

- App pools to pooler: limited by how many clients the pooler accepts.
- Pooler to Postgres: limited by the pooler's own pool sizes, which must fit the server.

In its mode that reserves a server connection for each client until disconnect, all Postgres features work. In more aggressive sharing modes, your next query may travel over a different server connection. Features that live on one connection then break, including `SET` (changing a setting) and `LISTEN` (subscribing to notifications). [pgbouncer](https://www.pgbouncer.org/features)

**Holding a connection yourself.** `pool.connect()` lends you one connection until you release it. Use it only when several statements must share a connection, which the next unit explains. Release inside `finally`, a block that runs whether or not an error was thrown:

```ts
const client = await pool.connect();
try {
  await client.query("SELECT 1");
} finally {
  client.release();
}
```

A forgotten release is a **leak**: that seat never becomes free again, and the application will quickly run out of idle connections. [node-postgres](https://node-postgres.com/apis/pool)

### Contrasting Cases

| Case | Pools or connections | What to check |
| --- | --- | --- |
| **A.** 2 long-running app servers | 1 shared pool each | $2 \times \text{max}$ plus other clients |
| **B.** Serverless hosting, where the host starts copies on demand | 1 pool per copy | The **highest** copy count; often a small `max` and an external pooler |
| **C.** A one-off migration script | 1 connection, then close it | It still uses a server slot while running |
| **Non-example:** `new Pool()` inside a function | 1 new pool per call | Nothing is shared, so this is pooling in name only |

```ts
// Non-example
export async function getUser(id: string) {
  const pool = new Pool(); // new pool on every call, never closed
  return pool.query("SELECT name FROM users WHERE id = $1", [id]);
}

// Correct: import the shared query function
export async function getUserName(id: string) {
  return query<{ name: string }>("SELECT name FROM users WHERE id = $1", [id]);
}
```

The non-example's SQL is safely parameterized. Its problem is **resource use**, not injection.

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> Why is reusing a connection faster, and what does a pool do when all its connections are busy?

> [!check]- Answer & Why  
> Reuse skips the network setup, any encryption negotiation, the password check and the start of a backend process. When all connections are busy and `max` is reached, new requests wait in a line inside your process. They proceed when a connection is released, or fail when the wait limit passes.

> [!question] 2. Predict the timeline  
> `max` is 4. Ten queries arrive together, each taking 500 ms. The wait limit is 800 ms. When does each group finish or fail?

> [!check]- Answer & Why
>
> - Requests 1 to 4 finish at 0.5 s.
> - Requests 5 to 8 wait 0.5 s and finish at 1.0 s.
> - Requests 9 and 10 would need to wait 1.0 s, so they fail at 0.8 s.
>
> The limit applies to **waiting for a connection**, so requests 5 to 8 succeed even though they take 1.0 s in total.

> [!question] 3. Discrimination  
> Log A shows `timeout exceeded when trying to connect` after 2 seconds. Log B shows error code `53300` almost instantly. What does each suggest, and where do you look?

> [!check]- Answer & Why  
> **A:** usually your own pool is exhausted. Look for slow queries, unreleased connections or an undersized `max`. The same message can also appear if opening a new connection is too slow.
>
> **B:** the server is out of slots. Add up every pool and other client. Making `max` bigger would make B worse.

> [!question] 4. Novel transfer  
> `max` is 2. Two requests run this function at the same moment. What happens, and how do you fix it?
>
> 
>
```ts
async function report() {
  const client = await pool.connect();
  try {
    await client.query("SELECT 1");
    await pool.query("SELECT 2");
  } finally {
    client.release();
  }
}
```

> [!check]- Answer & Why  
> Each request holds one connection and then asks the pool for a **second**. None is free, and neither request will release the first until it gets the second. With no wait limit they hang forever. With a limit, at least one fails, and its `finally` releases a connection that may let the other continue.
>
> **Fix:** run the second query with `client.query` too. A bigger `max` only postpones the problem until more requests arrive together.

> [!question] 5. Production: write it from a blank file  
> Write a shared pool module. It must create one pool per process, survive hot reload, validate its settings, limit the waiting time, handle idle-connection errors and stay out of browser code. Then state the largest safe `max` for `max_connections = 40`, 3 superuser slots, 2 other connections and 7 instances.

> [!check]- Answer & Why  
> Check your module for:
>
> - [ ] `server-only` import, so it cannot enter browser code
> - [ ] environment values parsed before use
> - [ ] pool created at module level, **not** inside the query function
> - [ ] `globalThis` reuse outside production, so reloads do not add pools
> - [ ] `connectionTimeoutMillis` above 0, so waits end
> - [ ] a `pool.on("error", …)` handler
> - [ ] parameters passed separately from SQL text
>
> Arithmetic: $40 - 3 - 2 = 35$, and $35 / 7 = 5$. This leaves no spare, and a deploy that doubles the instances would exceed it. To cover that, use $\lfloor 35 / 14 \rfloor = 2$.

> [!question] 6. Spiral link: modules  
> Your module exports one `pool`, and 30 files import it. Why is there only one pool? Name two situations where there are still several.

> [!check]- Answer & Why  
> A process runs a module's top-level code once and hands every importer the same result. This "once" is **per process**. You get several pools when there are several processes or instances, or when development reload re-runs the module without the `globalThis` stash. Creating pools elsewhere in your code also does it.

### Retention Anchors

**Primitives**

- Connection: costly to open, limited by the server.
- Pool: a fixed number of reusable connections plus a waiting line.
- Pool `max`: a limit **per pool**, never for the whole system.

**Causal edges**

- Busy queries exceed `max` → requests queue → wait limit passes → timeout.
- Sum of open connections reaches the server limit → refusal (`53300`).
- More processes → more pools → more demand.
- Longer holding time → fewer queries finished per second.
- Module re-run → extra pool, unless it is reused through `globalThis`.

**Refuted**

- ~~One new connection per request.~~ Share one pool per process.
- ~~Bigger pool, always faster.~~ The server's capacity still sets the ceiling.
