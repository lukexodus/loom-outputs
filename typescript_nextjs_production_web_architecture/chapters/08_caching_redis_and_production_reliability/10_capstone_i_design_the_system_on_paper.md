## Capstone I: Design the System on Paper

### Advance Organizer

**Where you are.** You have the parts: types, rendering, data, authentication, caching and shipping. This unit assembles them into a **design**, a written description of the system that exists before the code does.

**What you bring:**

- **Shared contracts and version skew:** old and new copies of your app run side by side during a deploy, so message shapes must change compatibly.
- **Cursor pagination:** "the next page" means "rows after this one" in a stable order.
- **Negative tests:** you prove a rule by attempting to break it and seeing the refusal.
- **Rate limiting:** an atomic Redis counter limits how often one key may act.
- **Hardening and shipping:** secrets, headers, migrations and patching are part of the product.

**The problem solved.** A blank folder and a vague request invite you to start with whatever screen you can picture. The rules that protect users then get squeezed in wherever there is room. You will use three tools to prevent that:

| Tool | Plain meaning |
| --- | --- |
| **Trust-boundary data-flow diagram** | A picture of where data travels, marking where the receiver must stop believing the sender |
| **Invariant with an enforcement point** | A rule that must always be true, plus the exact place that keeps it true |
| **Decision record** | A short note saying what you chose, what you rejected and what it costs |

> [!question] Entry Prediction  
> A tool library lends physical tools. The rule is that one drill can have only one borrower at a time. Ana and Ben both tap **Borrow** on the same drill at the same instant. Which of these can *guarantee* the rule?
>
> A. The button is disabled in the browser when the drill is out.  
> B. The Server Action runs `if (await isAvailable(id))` before inserting the loan.  
> C. `proxy.ts` checks availability before the request reaches the action.  
> D. A uniqueness rule inside Postgres.
>
> Choose one and say what goes wrong with the others.

> [!check]- Answer & Why  
> **D.**
>
> - **A** runs on Ana's and Ben's devices. Their screens may be out of date, and anyone can send the request without using your button.
> - **B** has a gap between checking and inserting. Both requests can read "available" before either one inserts.
> - **C** has the same gap, and it sits even farther from the write.
> - **D** is checked by the one system that both writes must pass through, at the moment of writing. One insert succeeds and the other is refused.
>
> The general question is: *which place sees every attempt and can refuse it at the moment it matters?*

### Concrete-to-Abstract Model

#### The brief

> "Our neighbourhood tool library needs a website. Anyone can browse the tools. Members borrow them. Staff record returns. Each tool is a single physical item. A member may hold at most 3 tools."

Defaults assumed where the brief is silent: staff create accounts, there are no due dates or payments, and the app may run as more than one server instance.

#### One tap, traced

Ana taps **Borrow**. Follow the data before naming any pattern.

| Step | What moves | Can the receiver believe it? |
| --- | --- | --- |
| 1 | Browser sends `toolId`, a retry key and a cookie | No. All three can be forged or altered |
| 2 | Server parses the two form fields | Now the *shape* is known to be right |
| 3 | Server looks up the cookie's session | Now *who is asking* is known |
| 4 | Server sends parameterized SQL to Postgres | Postgres applies its own constraints |
| 5 | A result returns to the server | Rows are claims until checked |
| 6 | Server sends a result to the browser | Ana can read every byte of it |

Notice that steps 2 and 3 establish different things. A perfectly shaped `toolId` can come from a signed-out stranger.

#### Tool 1: the trust-boundary data-flow diagram

A **data flow** is data moving from one place to another. A **trust boundary** is a line it crosses where the receiver can no longer assume the sender is honest or correct. Draw boxes for places that run code or store data, label each arrow with what it carries, and group the boxes into zones.

```mermaid
flowchart LR
  subgraph Z1["Zone 1: Browser, controlled by the user"]
    B["Forms, pages, cookie jar"]
  end
  subgraph Z2["Zone 2: Next.js server, our code"]
    A["Server Action<br/>parse input"]
    D["Data access layer<br/>authenticate, rate limit, authorize"]
    R["Server Components<br/>render"]
  end
  subgraph Z3["Zone 3: Data stores"]
    PG[("Postgres<br/>source of truth")]
    RD[("Redis<br/>rate counters")]
  end
  B -->|"toolId, retry key, cookie"| A
  A -->|"typed input, session token"| D
  D -->|"count this attempt"| RD
  D -->|"parameterized SQL"| PG
  PG -->|"rows"| D
  D -->|"result value"| A
  A -->|"result value"| B
  D -->|"minimal DTOs"| R
  R -->|"HTML and RSC payload"| B
```

At every arrow that crosses a zone line, ask four questions:

1. **Shape:** is it parsed?
2. **Identity and permission:** who sent it, and may they do this?
3. **Volume:** how often may they send it?
4. **Exposure:** what does the reply reveal?

#### Tool 2: invariants with enforcement points

An **invariant** is a sentence that must be true at all times, such as "a tool has at most one unreturned loan." An **enforcement point** is the specific code or database rule that refuses anything that would make the sentence false.

| Place | What it covers | Role |
| --- | --- | --- |
| Disabled button, hidden link | Honest users of your screen | Convenience only |
| `proxy.ts` redirect | Some navigations | Early redirect only |
| Check inside one action | That one entry point | Weak if a second entry point appears |
| Data access layer (DAL) | All app code that goes through it | Who may see or do what |
| Postgres constraint | Every writer, including scripts | Facts about the data |

Choose the lowest place that has **enough information** to judge and that **every relevant attempt passes through**. A constraint can see that two loans name one drill. In this design, it cannot know which person is looking at a page, so that rule belongs in the DAL.

#### Tool 3: decision records

A **decision record** is a few lines written when you choose between workable options:

> **Question** · **Options** · **Choice and reason** · **Cost accepted** · **Revisit when**

The last two fields make it honest. A choice with no stated cost has not been examined. "Revisit when" names the evidence that would change your mind.

#### From any brief to a design

1. List the **actors** (who uses it) and the **things** they act on.
2. Draw the flows and boundaries.
3. Turn each "only", "at most", "never" and "must" into an invariant with an enforcement point.
4. Specify schema, routes, contracts, sessions, cache keys and failure behavior.
5. Write a decision record wherever a reasonable person could have chosen differently.

The order matters: invariants shape the schema and function signatures, so write them first.

### Worked -> Faded Practice + Misconception Repair

#### Worked step 1: actors and invariants

Actors are **visitor**, **member** and **staff**. Things are **tools**, **loans**, **members** and **sessions**.

| # | Invariant | Enforcement point | Test that could prove it wrong |
| --- | --- | --- | --- |
| I1 | A tool has at most one unreturned loan | Postgres partial unique index | Two simultaneous borrows leave one loan |
| I2 | Members see only their own loans | DAL filters by the session's member ID | Member B looks for A's loan |
| I3 | Only staff record returns | DAL role check | A member invokes the return action |
| I4 | One borrow intention creates at most one loan | `UNIQUE (member_id, idempotency_key)` | Send the same request twice |
| I5 | A leaked sessions table contains no usable token | Store only the token's hash | Inspect the table after sign-in |
| I6 | A member holds at most 3 tools | **You decide this below** | **You decide** |

#### Worked step 2: schema

A **partial unique index** is a uniqueness rule that applies only to rows matching a `WHERE` condition. Returned loans stay as history, while only one open loan per tool is allowed.

```sql
CREATE TABLE members (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email         text NOT NULL UNIQUE,
  password_hash text NOT NULL,
  role          text NOT NULL CHECK (role IN ('member', 'staff'))
);
CREATE TABLE sessions (
  token_hash text PRIMARY KEY,
  member_id  uuid NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  expires_at timestamptz NOT NULL
);
CREATE TABLE tools (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name        text NOT NULL,
  description text NOT NULL
);
CREATE TABLE loans (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tool_id         uuid NOT NULL REFERENCES tools(id)   ON DELETE RESTRICT,
  member_id       uuid NOT NULL REFERENCES members(id) ON DELETE RESTRICT,
  idempotency_key uuid NOT NULL,
  borrowed_at     timestamptz NOT NULL DEFAULT now(),
  returned_at     timestamptz,
  UNIQUE (member_id, idempotency_key)
);
-- I1
CREATE UNIQUE INDEX one_open_loan_per_tool
  ON loans (tool_id) WHERE returned_at IS NULL;
-- supports the list queries
CREATE INDEX loans_by_member ON loans (member_id, borrowed_at DESC, id DESC);
CREATE INDEX tools_by_name   ON tools (name, id);
```

`ON DELETE RESTRICT` prevents deleting a tool or member from silently erasing loan history.

#### Worked step 3: routes

| Route or operation | Kind | Who | Note |
| --- | --- | --- | --- |
| `/tools` | Page | Anyone | Cursor over `(name, id)`; cursor is opaque and validated |
| `/tools/[toolId]` | Page | Anyone | Details plus live availability |
| `/me/loans` | Page | Member | Own loans only |
| `/staff/returns` | Page | Staff | All open loans |
| `signIn`, `signOut` | Server Actions | Anyone / member | Sign-in is rate limited |
| `borrowTool` | Server Action | Member | Carries a retry key |
| `returnLoan` | Server Action | Staff | Setting an already returned loan changes nothing |
| `updateTool` | Server Action | Staff | Edits name or description |
| `GET /api/health` | Route Handler | Monitor | Reveals status, no internal details |

Next.js documentation says to treat Server Actions as reachable by direct POST requests and check authentication and authorization within each one. Here each action meets that requirement by calling a DAL function that performs both checks. [nextjs](https://nextjs.org/docs/app/guides/data-security?utm_source=chatgpt.com)

The framework also compares the request's Origin host with the app's host and rejects a mismatch, which helps against cross-site request forgery (CSRF: another site making your browser send a request). However, a request with no Origin header is let through with a warning. This check says nothing about whether the caller has permission. [nextjs](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions?ref=blog.arcjet.com)

#### Worked step 4: contracts

Define the schema once and derive the type from it.

```ts
// contracts/borrow.ts: safe to import from client code
import { z } from "zod";

export const BorrowInput = z.object({
  toolId: z.uuid().brand<"ToolId">(),
  idempotencyKey: z.uuid(),
});
export type BorrowInput = z.infer<typeof BorrowInput>;

export type BorrowResult =
| { ok: true; loanId: string }
| { ok: false; reason:
| "signed_out" | "invalid_input" | "tool_unavailable"
| "loan_limit" | "rate_limited" | "try_later" };

export type ToolCard = { id: string; name: string; description: string };
export type MyLoan = { loanId: string; toolName: string; borrowedAt: string };
```

```ts
// app/tools/actions.ts
"use server";
// imports omitted

export async function borrowTool(
  _previous: BorrowResult | null,
  form: FormData,
): Promise<BorrowResult> {
  const parsed = BorrowInput.safeParse(Object.fromEntries(form));
  if (!parsed.success) return { ok: false, reason: "invalid_input" };
  return loans.borrow(await readSessionToken(), parsed.data);
}
```

Why is there no `memberId` in the input? A client-supplied ID would let Ben claim to be Ana. `loans.borrow` lives in a `server-only` module and derives the member from the session.

Its first design is:

1. Resolve the session, or return `signed_out`.
2. Check the rate limit for that member.
3. Insert the loan.
4. If a uniqueness rule refuses it, look up `(member_id, idempotency_key)`. A match for the same tool is a **replay**, so return that loan's ID. A match for a different tool is `invalid_input`. No match means `tool_unavailable`.

Each rendered form gets one retry key in a hidden field. Retrying that submission reuses the key.

**Version skew check:** an old browser tab may receive a `reason` added by a newer server. Keep a generic fallback message at run time. TypeScript's exhaustive check covers only the types that build was compiled with.

#### Worked step 5: sessions

| Question | Design |
| --- | --- |
| Passwords | Argon2id with a per-user salt |
| Token | Random and opaque; new one at each sign-in |
| Cookie | `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, limited lifetime |
| Server storage | Token hash, member ID, expiry |
| Sign-out | Delete the session row, then clear the cookie |
| Failed sign-in | One uniform message for unknown email or wrong password |
| Sign-in limits | Per account (keyed by a hash of the email) and per IP taken from a trusted proxy |

#### Worked step 6: cache keys

Ask two questions for each piece of data: *who may see it* and *how stale may it be?*

| Data | Cached? | What distinguishes the key | Freshness |
| --- | --- | --- | --- |
| Tool details | `'use cache'` | Function and `toolId` | Hours; tag `tool:<id>` |
| Catalogue page | `'use cache'` | Function and validated cursor | Hours; tag `catalogue` |
| Availability | No | None | Read on each request, inside `Suspense` |
| Member and staff lists | No | None | Read on each request |

This design uses the `cacheComponents` setting in the Next.js config. When staff edit a tool, commit first, then call `updateTag` for both tags. `updateTag` works only inside Server Actions and expires the tagged data immediately. [nextjs](https://nextjs.org/docs/app/api-reference/functions/cacheTag)[nextjs](https://nextjs.org/docs/app/api-reference/functions/updateTag)

There is a limit: the default cache lives in each instance's memory, and a tag invalidation on one instance does not reach the others. With several instances, a renamed tool can show its old name elsewhere until that entry expires. We accept that for descriptions. If the brief did not allow it, we would need a shared cache with coordinated invalidation. [nextjs](https://nextjs.org/docs/app/guides/self-hosting)

Redis holds counters here, such as `rl:borrow:<memberId>`, each expiring with its time window.

#### Worked step 7: failure behavior

| Failure | Behavior | Why |
| --- | --- | --- |
| Two people borrow one drill | One succeeds; one gets `tool_unavailable` | I1 |
| Reply lost after commit | Retry with the same key returns the same loan | I4 |
| Postgres down during borrow | `try_later`; never report success | No commit was confirmed |
| Postgres down while browsing | Cached details may appear; availability shows "unknown" | Degrade without inventing facts |
| Postgres slow | Query times out; bounded retries with backoff and jitter only where repeating is safe | Protects the connection pool |
| Unexpected exception | Error boundary for the user; structured log with a correlation ID | No tokens or passwords in logs |

A timeout on a write means the outcome is **unknown**, not that it failed. The retry key makes asking again safe.

#### Worked step 8: two decision records

**DR-1: Where do sessions live?**

| Field | Record |
| --- | --- |
| Options | Rows in Postgres; entries in Redis; signed stateless tokens |
| Choice | Postgres rows. Removing a member's access takes effect on their next request, and no other store is needed for identity |
| Cost accepted | One database lookup per authenticated request |
| Revisit when | Measurement shows session lookups are a significant share of latency or database load |

**DR-2: Is availability cached?**

| Field | Record |
| --- | --- |
| Options | Cache and invalidate by tag; read on each request |
| Choice | Read on each request. Staleness sends people to borrow tools that are gone, and invalidation across instances needs extra machinery |
| Cost accepted | More database reads; the value can still go stale after the page is shown, so I1 remains necessary |
| Revisit when | Measurement shows this query is a bottleneck, after checking it with `EXPLAIN ANALYZE` |

#### Faded step 1: enforce the 3-tool limit (I6)

Ana holds 2 tools. She borrows two **different** tools at once, from her phone and laptop.

| Time | Phone transaction | Laptop transaction |
| --- | --- | --- |
| t1 | Counts open loans: 2 |  |
| t2 |  | Counts open loans: 2 |
| t3 | Inserts the saw, commits |  |
| t4 |  | Inserts the ladder, commits |

She now holds 4. Both inserts satisfy I1, and a `CHECK` constraint examines only the row being written.

> [!question] Complete the design  
> Fill blanks (a), (b) and (c). Then answer (d): why must the replay lookup come before the count?
>
> 
>
```sql
BEGIN;
SELECT id FROM members WHERE id = $1 ______;          -- (a)
SELECT id, tool_id FROM loans
  WHERE member_id = $1 AND idempotency_key = $2;      -- replay lookup
SELECT count(*) FROM loans
  WHERE member_id = $1 AND ______;                    -- (b)
-- if the count is 3 or more: ______                  -- (c)
INSERT INTO loans (tool_id, member_id, idempotency_key)
  VALUES ($3, $1, $2);
COMMIT;
```

> [!check]- Answer & Why  
> **(a)** `FOR UPDATE`. It locks Ana's member row, so her second borrow waits until the first transaction ends. Other members are not blocked.
>
> **(b)** `returned_at IS NULL`. Only open loans count.
>
> **(c)** Roll back and return `loan_limit`.
>
> **(d)** Suppose the original request created her third loan and the reply was lost. Counting first would answer `loan_limit` for a request that had succeeded. The replay lookup must return the original loan and stop before the count. (A replay naming a different tool is `invalid_input`.)
>
> **Enforcement point:** the DAL function `loans.borrow`, using a row lock. **Disproof test:** with 2 open loans, send two simultaneous borrows to a real database; exactly one may succeed.
>
> **Boundaries:** this relies on Postgres's default, Read Committed, where the count after the lock sees the other transaction's committed loan. A stricter isolation level changes that reasoning. Also, a script that inserts loans without taking the lock bypasses the rule. A counter column updated atomically, with a `CHECK`, is a workable alternative that costs you a second value to keep consistent.

#### Faded step 2: decide what happens when Redis is down

> [!question] Complete DR-3  
> Redis is unreachable. **Fail-open** means allowing the action without the limit check. **Fail-closed** means refusing it. Choose separately for `borrowTool` and `signIn`, then fill in *Cost accepted* and *Revisit when*.

> [!check]- Answer & Why  
> A defensible record:
>
> - **`borrowTool`: fail open**, with a short Redis timeout and a logged warning. The caller is signed in, and I1, I4 and I6 are still enforced by Postgres and the DAL.
> - **`signIn`: fail closed**, returning "try again later". Without the counter, password guessing is no longer limited by this control.
> - **Cost accepted:** nobody new can sign in during a Redis outage, and members could send excess borrow requests.
> - **Revisit when:** outages lock out members too often, or borrow traffic threatens the database.
>
> Another choice can be correct if its reason and cost match the brief. The health check should report Redis trouble as *degraded* rather than dead, so a platform does not restart an app that can still serve most requests.

#### Misconception repair 1: "Make it work first, add security later"

Suppose version 1 has `borrow(memberId, toolId)`, with `memberId` sent by the browser. The demo works. Making it safe later means:

- changing the function's signature and every caller, because identity must come from the session;
- changing the form contract while old browser tabs still send the old shape;
- adding I1 to a table that may already hold two open loans for one drill, so the unique index **fails to build** until someone decides which loan is real.

**Repair:** security rules are part of what the feature *does*. They decide columns, indexes, signatures and result types. Hardening still happens throughout the app's life (patching, rotation), but ownership and permission belong in the first design.

#### Misconception repair 2: "There is one right architecture"

| Decision | Tool library | Public recipe site, no accounts | Internal payroll tool |
| --- | --- | --- | --- |
| Sessions | Database rows | None for readers | Short lifetime, fast revocation |
| Caching | Details yes, availability no | Cache most pages aggressively | Little or no shared caching of personal data |
| Main risk | Double loans | Traffic spikes, stale content | One person reading another's salary |

The **questions** transfer between apps. The **answers** depend on the brief. Adding Redis caching, a separate API service or stateless tokens without a requirement adds failure modes you must then design for.

#### Boundary: the paper design is a hypothesis

A diagram can omit an arrow. A test can show that a rule you believed was enforced is not. Load measurement can overturn DR-2. A dependency can have a flaw that no diagram displays. When evidence contradicts the design, change the design and its record so that they keep describing the real system.

### Exit Check (Production & Transfer)

Close the worked example and work on blank paper.

> [!question] 1. Explain the cause  
> In the tool library, why is "one open loan per tool" enforced in Postgres, while "members see only their own loans" is enforced in the DAL? Why is a `proxy.ts` redirect enough for neither?

> [!check]- Answer & Why  
> The loan rule is a fact about stored rows. Postgres sees every write and can refuse a conflicting one at the moment of writing, even under concurrency.
>
> The visibility rule depends on **who is asking**. The DAL resolves the session and filters each query by that identity.
>
> A proxy redirect acts early on a request. It does not see the rows being written, and it does not filter what a query returns. Another path to the data could also miss it.

> [!question] 2. Design a new system, unaided  
> **Brief:** "A community centre offers workshops with limited seats. Anyone can view the list. Parents with accounts book one seat per workshop and may cancel. Teachers see the attendee list for their own workshops only. Seat counts on the public list may be up to 60 seconds old, but a workshop must never be oversold."
>
> Produce:
>
> 1. a trust-boundary data-flow diagram;
> 2. at least three invariants, each with an enforcement point and a disproof test;
> 3. schema, routes and contracts, including what the client must **not** send;
> 4. session and cache design, with keys;
> 5. behavior when a reply is lost and when Redis is down;
> 6. one complete decision record.

> [!check]- Answer & Why  
> Compare the reasoning; your names may differ.
>
> **Diagram.** Browser → server → Postgres and Redis, with zone lines between browser and server and between server and stores. Label what returns: public seat counts, and attendee DTOs for the owning teacher only.
>
| Invariant | Enforcement point | Disproof test |
| --- | --- | --- |
| Never oversold | Atomic conditional update, plus `CHECK (seats_taken <= capacity)` | Two parents race for the last seat |
| One booking per parent per workshop | `UNIQUE (workshop_id, parent_id)` | Book twice |
| Teacher sees only their own attendees | DAL checks `teacher_id` against the session | Teacher B requests A's list |
| Parent cancels only their own booking | DAL deletes by booking ID **and** session parent ID | Parent B cancels A's booking |
>
> **Core transaction.**
>
> 
>
```sql
BEGIN;
INSERT INTO bookings (workshop_id, parent_id) VALUES ($1, $2);
UPDATE workshops SET seats_taken = seats_taken + 1
  WHERE id = $1 AND seats_taken < capacity;
-- zero rows updated: ROLLBACK and report "full"
COMMIT;
```
>
> The condition and the increment happen in one statement, so two requests cannot both take the last seat. A cancel deletes the booking and decrements in one transaction, only if a row was actually deleted.
>
> **Schema and routes.** Accounts with roles, sessions, workshops (`teacher_id`, `capacity`, `seats_taken`), bookings. Public list page, parent bookings page, teacher roster page, sign-in, book and cancel actions. The book action receives `workshopId`, never `parentId`, `teacherId` or a seat count.
>
> **Sessions.** Opaque token in a protected cookie, hash stored server-side.
>
> **Cache.** The public list is keyed by function and cursor. Staleness can **add up across layers**: a server entry plus a browser's reused copy. One choice is `cacheLife({ stale: 30, revalidate: 20, expire: 30 })`, rendered inside `Suspense`, which keeps those two layers within 60 seconds together. A CDN would add a third layer to count. Rosters and bookings are not cached.
>
> **Lost reply.** The unique pair already identifies the intention, so no separate retry key is needed. After the refused insert rolls back, finding this parent's existing booking means success. A cancel retried after success finds nothing to delete and leaves the count unchanged.
>
> **Redis down.** For example, booking fails open because database rules still hold, and sign-in fails closed.
>
> **Sample record.** *Question:* cache seat counts? *Options:* read each time, or cache briefly. *Choice:* cache briefly because the brief permits 60 seconds. *Cost:* a parent may click a full workshop and be refused. *Revisit when:* the permitted staleness changes or refusals become common.
>
> **Why this differs from the library:** here stale counts are explicitly acceptable, and time-based expiry limits their age on each instance without cross-instance invalidation.

**You pass** if every "only", "never" and "one" in the brief has an enforcement point, no permission relies on the browser, every cached item has a stated audience and staleness limit, and your record names a cost.

### Retention Anchors

**Core primitives**

- **Diagram:** zones, labeled flows, boundaries.
- **Invariant:** always-true sentence, enforcement point, a way to disprove it.
- **Decision record:** question, options, choice, cost, revisit trigger.

**Causal edges**

- Data crosses a boundary → check shape, identity, permission, volume and exposure.
- Check and write are separate → concurrent requests can both pass → use a constraint, atomic update or lock.
- Reply is lost → the client retries → the write must recognize the same intention.
- Data is cached → it can be stale → state the limit and add up the layers.

**Boundary conditions**

- A constraint enforces facts it can express; the DAL handles this design's caller-dependent rules.
- A row lock protects only code paths that take it.
- Tag invalidation on the default cache is per instance.
- Next.js caching APIs change between releases. For example, the one-argument form of `revalidateTag` is deprecated. Check the documentation for your installed version. [nextjs](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)
- A design remains a hypothesis until tests and measurement support it.
