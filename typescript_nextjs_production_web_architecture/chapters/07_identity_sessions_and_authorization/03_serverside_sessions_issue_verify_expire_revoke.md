## Server-Side Sessions: Issue, Verify, Expire, Revoke

### Advance Organizer

HTTP is stateless, so each request arrives with no memory of the one before it. A login therefore has to leave something behind that later requests can show.

**Refreshers**

- **Password hashing (ch07.it01):** you store a salted, slow hash of a password, never the password itself.
- **Cookies (ch07.it02):** the server sends `Set-Cookie`, and the browser then sends that value back automatically.
- **Transactions and concurrent writes (ch05.it05):** requests can overlap, and a single SQL statement such as an `UPDATE` or `DELETE` acts atomically on the rows it changes.

**The problem:** after the password check succeeds, what should the cookie contain, and how can the server later take that access away?

**Terms used in this unit**

| Term | Plain meaning |
| --- | --- |
| **Token** | A secret string that stands for "this login" |
| **Session** | The server's record of one login, stored here as one table row |
| **Opaque** | The string has no meaning inside it, so reading it tells you nothing |
| **Expire** | Stop working because time ran out |
| **Revoke** | Stop working because the server decided so |

> [!question] Entry Prediction  
> Maria logs in. An attacker copies the value of her session cookie. Maria then opens her browser tools and deletes the cookie, so her screen shows her as logged out.
>
> Does the attacker's next request succeed? Name the thing that decides it.

> [!check]- Answer & Why  
> **Yes, it succeeds** (assuming the session has not expired). Deleting the cookie removes Maria's *copy* of the string. The server's session row is untouched, and the attacker has another copy. The row decides.

### Concrete-to-Abstract Model

#### Concrete: a cloakroom ticket

A cloakroom gives you a ticket with a long random number and writes that number in its book. Anyone holding the ticket gets the coat. Tearing up your copy does not cross out the line in the book. A photocopy still works until the attendant crosses it out.

A token like this is called a **bearer** token: whoever bears (carries) it is accepted.

#### The first new idea: random opaque tokens

The token must be impossible to guess. Node provides a **cryptographically secure random generator**, a source of randomness designed so that seeing past outputs does not help predict the next one.

```js
import { randomBytes } from "node:crypto";

const token = randomBytes(32).toString("base64url");
```

- 32 bytes is 256 random bits (a bit is one yes/no choice), giving $2^{256}$ possible tokens.
- `base64url` writes those bytes as 43 characters that are safe to put in a cookie or URL.
- `Math.random()` is **not** designed for secrets. Do not use it here.

#### The second new idea: store only a hash of the token

**SHA-256** is a fast hash function: the same input always gives the same fixed-length output (the **digest**), and you cannot practically work backwards from the output to a long random input.

The browser holds the token $T$. The table holds only $H(T)$, its SHA-256 digest.

| Where | What it holds (shortened, illustrative) |
| --- | --- |
| Maria's cookie | `q7Vd…x2Kc` |
| `sessions.token_hash` | `9f3a…07be` |

If someone reads the table and pastes `9f3a…07be` into a cookie, the server hashes *that* string and gets a different digest. No row matches.

#### Representational: login to logout, with a theft

```mermaid
sequenceDiagram
    participant M as Maria's browser
    participant S as Next.js server
    participant D as sessions table
    participant A as Attacker
    M->>S: POST login (email, password)
    S->>D: INSERT hash(T), user 42, expiry times
    S-->>M: Set-Cookie session=T
    M->>S: GET /account with cookie T
    S->>D: Find live row for hash(T)
    D-->>S: user 42
    S-->>M: Maria's page
    Note over M,A: Attacker copies the string T
    A->>S: GET /account with cookie T
    S->>D: Find live row for hash(T)
    D-->>S: user 42
    S-->>A: Maria's page (server cannot tell them apart)
    M->>S: POST logout with cookie T
    S->>D: DELETE row for hash(T)
    S-->>M: Set-Cookie that expires the cookie
    A->>S: GET /account with cookie T
    S->>D: Find live row for hash(T)
    D-->>S: no row
    S-->>A: Not signed in
```

#### The third new idea: expiry and renewal

Each row carries **two** deadlines. The numbers below are example policy choices for this unit.

- **Idle deadline** (`expires_at`): 7 days. Using the session can push it forward. This is **renewal**.
- **Absolute deadline** (`absolute_expires_at`): 30 days after login. Nothing moves it.

To avoid a database write on every request, renew only when less than half of the idle window (3.5 days) remains.

| Day of request | Idle deadline before | Time left | Action | Idle deadline after |
| --- | --- | --- | --- | --- |
| 0 (login) | none | none | create row | 7 |
| 2 | 7 | 5 days | accept, no write | 7 |
| 5 | 7 | 2 days | accept and renew | 12 |
| 11 | 12 | 1 day | accept and renew | 18 |
| 17 | 18 | 1 day | accept and renew | 24 |
| 23 | 24 | 1 day | accept and renew | 30 (the cap) |
| 29 | 30 | 1 day | accept, cannot pass cap | 30 |
| 30 | 30 | 0 | **reject** | row is dead |

A different user who stops after day 5 is rejected from day 12 onwards.

#### The fourth new idea: revocation

**Revocation** means deleting the row before its deadlines. The next check finds nothing.

```mermaid
stateDiagram-v2
    [*] --> Live: login inserts row
    Live --> Live: used near idle deadline, deadline moves forward
    Live --> Expired: idle deadline reached
    Live --> Expired: absolute deadline reached
    Live --> Deleted: logout or revoke
    Expired --> Deleted: cleanup removes dead row
```

#### Abstract: the invariant

An **invariant** is a rule that must always hold. A token $T$ is accepted at time $t$ only if some row $r$ satisfies all three conditions:

$$
r.\text{token\_hash} = H(T) \;\land\; t < r.\text{expires\_at} \;\land\; t < r.\text{absolute\_expires\_at}
$$

In words: **the row exists, it has not sat idle too long, and it is not too old.** The symbol $\land$ means AND.

#### Runnable experiment: watch all four ideas

This version uses an in-memory `Map` as a pretend table, so you need no database. Save it as `session-lab.mjs` and run `node session-lab.mjs`.

```js
import { randomBytes, createHash } from "node:crypto";

const DAY = 86_400_000; // milliseconds
const IDLE = 7 * DAY;
const CAP = 30 * DAY;
const table = new Map(); // token hash -> row

const hash = (token) => createHash("sha256").update(token).digest("hex");

function issue(userId, now) {
  const token = randomBytes(32).toString("base64url");
  table.set(hash(token), { userId, expiresAt: now + IDLE, capAt: now + CAP });
  return token;
}

function verify(token, now) {
  const row = table.get(hash(token));
  if (!row || now >= row.expiresAt || now >= row.capAt) return null;
  if (row.expiresAt - now < IDLE / 2) {
    row.expiresAt = Math.min(now + IDLE, row.capAt);
  }
  return row.userId;
}

const revoke = (token) => table.delete(hash(token));

const maria = issue(42, 0);
const stolen = maria; // theft is just copying a string

console.log("1", verify(maria, 1 * DAY), verify(stolen, 1 * DAY));
// Maria deletes her cookie here: no server code runs
console.log("2", verify(stolen, 2 * DAY));
revoke(maria);
console.log("3", verify(stolen, 2 * DAY));

const second = issue(42, 3 * DAY);
console.log("4", verify(hash(second), 3 * DAY));

const busy = issue(7, 0);
console.log("5", [5, 11, 17, 23, 29, 30].map((d) => verify(busy, d * DAY)));
```

**Output**

```text
1 42 42
2 42
3 null
4 null
5 [ 7, 7, 7, 7, 7, null ]
```

### Worked → Faded Practice + Misconception Repair

#### Worked Example: the real implementation

This example assumes a `users` table with an `integer` key `id`, a shared Postgres `pool` in `src/lib/db.ts`, and your ch07.it01 function `checkCredentials`, which returns a user ID or `null`.

**Step 1: the migration**

```sql
CREATE TABLE sessions (
  token_hash          text        PRIMARY KEY,
  user_id             integer     NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at          timestamptz NOT NULL DEFAULT now(),
  expires_at          timestamptz NOT NULL,
  absolute_expires_at timestamptz NOT NULL,
  CHECK (expires_at <= absolute_expires_at)
);
CREATE INDEX sessions_user_id_idx ON sessions (user_id);
```

**Why each choice**

- `PRIMARY KEY` on the hash gives a unique, indexed lookup.
- `timestamptz` stores an exact moment in time.
- `ON DELETE CASCADE` means deleting a user also deletes that user's sessions.
- The `user_id` index supports "sign out everywhere".

**Step 2: issue and verify** (`src/lib/sessions.ts`)

```ts
import "server-only";
import { createHash, randomBytes } from "node:crypto";
import { z } from "zod";
import { pool } from "./db";

export type SessionToken = string & { readonly __brand: "SessionToken" };
type TokenHash = string & { readonly __brand: "TokenHash" };

// 32 bytes in base64url is always 43 characters
const TokenShape = /^[A-Za-z0-9_-]{43}$/;

export function parseSessionToken(input: unknown): SessionToken | null {
  return typeof input === "string" && TokenShape.test(input)
    ? (input as SessionToken)
    : null;
}

function hashToken(token: SessionToken): TokenHash {
  return createHash("sha256").update(token).digest("hex") as TokenHash;
}

export async function issueSession(userId: number): Promise<SessionToken> {
  const token = randomBytes(32).toString("base64url") as SessionToken;
  await pool.query(
    `INSERT INTO sessions (token_hash, user_id, expires_at, absolute_expires_at)
     VALUES ($1, $2, now() + interval '7 days', now() + interval '30 days')`,
    [hashToken(token), userId],
  );
  return token;
}

const SessionRow = z.object({ user_id: z.number().int() });

export async function verifySession(
  token: SessionToken,
): Promise<{ userId: number } | null> {
  const tokenHash = hashToken(token);
  const result = await pool.query(
    `SELECT user_id FROM sessions
      WHERE token_hash = $1
        AND expires_at > now()
        AND absolute_expires_at > now()`,
    [tokenHash],
  );
  if (result.rows.length === 0) return null;
  const row = SessionRow.parse(result.rows[0]);

  // Renew only when under 84 hours (3.5 days) remain
  await pool.query(
    `UPDATE sessions
        SET expires_at = LEAST(now() + interval '7 days', absolute_expires_at)
      WHERE token_hash = $1
        AND expires_at > now()
        AND expires_at < now() + interval '84 hours'`,
    [tokenHash],
  );
  return { userId: row.user_id };
}
```

**Causal rationale**

1. The branded types make it a type error to pass an unparsed string to `verifySession`.
2. `$1` parameters keep the data out of the SQL code (ch05.it02).
3. `now()` uses the database clock, so every app process judges time the same way.
4. `LEAST` picks the earlier of two times, so renewal cannot pass the cap.
5. The renewal is an `UPDATE`, never an `INSERT`. If a logout deletes the row between the two queries, the update changes zero rows and the session stays dead. The one request already being checked may still finish.

**Step 3: log in and set the cookie** (`src/app/login/actions.ts`)

```ts
"use server";
import { cookies } from "next/headers";
import { z } from "zod";
import { checkCredentials } from "@/lib/passwords";
import { issueSession } from "@/lib/sessions";

export type LoginState = { ok: boolean; message: string };

const LoginInput = z.object({
  email: z.string().min(1),
  password: z.string().min(1),
});

export async function login(
  _previous: LoginState,
  formData: FormData,
): Promise<LoginState> {
  const failed = { ok: false, message: "Login failed." };
  const input = LoginInput.safeParse({
    email: formData.get("email"),
    password: formData.get("password"),
  });
  if (!input.success) return failed;

  const userId = await checkCredentials(input.data.email, input.data.password);
  if (userId === null) return failed;

  const token = await issueSession(userId);
  const cookieStore = await cookies();
  cookieStore.set("session", token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24 * 30, // seconds: matches the absolute cap
  });
  return { ok: true, message: "Signed in." };
}
```

**Step 4: read the session** (`src/lib/current-session.ts`)

```ts
import "server-only";
import { cookies } from "next/headers";
import { parseSessionToken, verifySession } from "./sessions";

export async function currentSession() {
  const cookieStore = await cookies();
  const token = parseSessionToken(cookieStore.get("session")?.value);
  return token === null ? null : verifySession(token);
}
```

In Next.js, setting cookies is not supported while a Server Component renders. That is why the cookie lasts the full 30 days from the start. Renewal changes only the database row, which remains the authority on the 7-day idle rule. [nextjs](https://nextjs.org/docs/app/api-reference/functions/cookies)

#### Faded Example: finish logout

> [!question] Faded Step  
> Fill in the four blanks. Predict what each one must do before opening the answer.
>
> 
>
```ts
// add to src/lib/sessions.ts
export async function revokeSession(token: SessionToken): Promise<void> {
  await pool.query("DELETE FROM sessions WHERE ______ = $1", [______]);
}
```
>
> 
>
```ts
// src/app/logout/actions.ts
"use server";
import { cookies } from "next/headers";
import { parseSessionToken, revokeSession } from "@/lib/sessions";

export async function logout(): Promise<void> {
  const cookieStore = await cookies();
  const token = parseSessionToken(cookieStore.get("session")?.value);
  if (token !== null) ______;
  ______;
}
```

> [!check]- Answer & Why
>
> 1. `token_hash`: the table has no raw token column.
> 2. `hashToken(token)`: hash the presented value the same way as at login.
> 3. `await revokeSession(token)`: this is the step that actually ends the session. Without `await`, the action could report success before the delete finished or failed.
> 4. `cookieStore.delete("session")`: this tidies up the browser's copy.
>
> The action takes no token argument. It reads the cookie on the server, so a form field cannot choose which session to delete.

#### Misconception Repair 1: "Deleting the cookie logs the user out"

| Action | Browser copy | Attacker's copy | Database row | Attacker accepted? |
| --- | --- | --- | --- | --- |
| Delete cookie only | gone | exists | exists | **Yes** |
| Delete row only | exists | exists | gone | No |
| Delete row and cookie | gone | exists | gone | No |

**Repair:** logout is a server-side change. Removing the cookie is housekeeping.

#### Misconception Repair 2: "A user ID or a counter can be the token"

Suppose the cookie is `session=1042`.

1. An attacker logs into their own account and receives `1042`.
2. They infer that someone else probably received `1041`.
3. They edit their cookie to `session=1041` and send a request.
4. The server finds session 1041 and treats them as that person.

A user ID such as `session=42` is worse: anyone can type it, it is the same on every login, and it cannot end one device's login separately from another's.

**Repair:** a row ID *names* a record, but a session token must *prove possession of a secret*. `HttpOnly` does not help, because the attacker is editing their own browser.

#### Boundary: why is a fast hash acceptable here?

|  | Password | Session token |
| --- | --- | --- |
| Who chooses it | A person | Your secure random generator |
| Guessability | Often common or reused | One of $2^{256}$ values |
| Hash to use | Slow, salted (Argon2id, scrypt) | SHA-256 |

With a leaked password hash, an attacker tries likely passwords, so each guess should be expensive. A random token has no list of likely values. Even at a trillion guesses per second, searching this space is far beyond any practical time.

A per-row salt is also unnecessary: tokens are already unique and unpredictable. Salting would prevent the direct lookup by `token_hash`.

This reasoning **breaks** if the token is short, derived from a name or time, or chosen by a person.

#### Other limits of the model

- **A live stolen token works.** The server cannot tell two holders apart until the row is revoked or expires.
- **Idle expiry does not stop an active thief.** Their requests renew it. The absolute cap stops them.
- **A new password does not remove old sessions by itself.** Your code must delete those rows.
- **A remembered answer delays revocation.** If code reuses an earlier "valid" result without asking the table, it can accept a deleted session.
- **Dead rows accumulate.** Run this periodically. Security does not depend on it, because verification already checks both deadlines.

```sql
DELETE FROM sessions
 WHERE expires_at <= now() OR absolute_expires_at <= now();
```

### Exit Check (Production & Transfer)

> [!question] 1. Trace the thief  
> A thief copies Maria's token on day 1 and uses it daily. On day 3, Maria changes her password. The app's password-change code does not touch `sessions`. She never presses logout.
>
> When does the thief lose access, and why? What one SQL statement should the password change have run?

> [!check]- Answer & Why  
> The thief loses access **30 days after Maria's login**, at the absolute deadline. Daily use keeps renewing the idle deadline, and verification never reads the password.
>
> The password change should have run `DELETE FROM sessions WHERE user_id = $1`, using the ID of the user whose password changed. That also signs out Maria's own device, which she can fix by logging in again.

> [!question] 2. Unassisted production: sign out other devices  
> Without looking back, write `revokeOtherSessions(token)`. It must keep the current session, delete the user's other sessions, and do nothing for a dead token. Then write the Server Action that calls it.

> [!check]- Answer & Why
>
> 
>
```ts
// src/lib/sessions.ts
export async function revokeOtherSessions(token: SessionToken): Promise<boolean> {
  const session = await verifySession(token);
  if (session === null) return false;
  await pool.query(
    "DELETE FROM sessions WHERE user_id = $1 AND token_hash <> $2",
    [session.userId, hashToken(token)],
  );
  return true;
}
```
>
> 
>
```ts
// src/app/account/actions.ts
"use server";
import { cookies } from "next/headers";
import { parseSessionToken, revokeOtherSessions } from "@/lib/sessions";

export async function signOutOtherDevices(): Promise<{ ok: boolean }> {
  const cookieStore = await cookies();
  const token = parseSessionToken(cookieStore.get("session")?.value);
  return { ok: token !== null && (await revokeOtherSessions(token)) };
}
```
>
> **Why:** the user ID comes from a verified session, not from a client argument. `<>` means "not equal", so the current row survives.

> [!question] 3. Transfer: an emailed login link  
> Design a link that works **once** and only for 15 minutes. What goes in the URL, what goes in the table, and which single statement uses it up? Why is "`SELECT`, then `DELETE`" risky?
>
> Hint: in Postgres, adding `RETURNING user_id` to a `DELETE` hands back a value from each row it removed.

> [!check]- Answer & Why  
> Put a 32-byte random token in the URL. Store its SHA-256 hash, the user ID, and an expiry 15 minutes ahead. Then consume it with one statement:
>
> 
>
```sql
DELETE FROM login_links
 WHERE token_hash = $1 AND expires_at > now()
RETURNING user_id;
```
>
> If a row comes back, issue a session. If none does, reject.
>
> With a separate `SELECT` and `DELETE`, two simultaneous requests can both read the row before either removes it, so one link creates two sessions. The single `DELETE` lets only one of them remove the row. There is no renewal, because a single-use link has nothing to extend.

> [!question] 4. Build gate: prove it in your own app  
> Implement the full flow from an empty file, then design a manual test showing that logout revokes a **copied** token. State the expected observation at each step.

> [!check]- Answer & Why
>
> 1. Log in. Exactly one new row appears, and its `token_hash` differs from the cookie value.
> 2. In the browser tools, copy the cookie value. A page that calls `currentSession()` shows you as signed in.
> 3. Press logout. The row and the browser cookie both disappear.
> 4. Recreate the `session` cookie with the copied value and reload. You must be **signed out**.
> 5. Log in again, delete only the cookie, then paste it back. You are **signed in**, which shows that cookie deletion alone revokes nothing.
>
> Step 4 is the key check. A test that only confirms the cookie disappeared would pass even if the row survived.

### Retention Anchors

**Core primitives**

- **Issue:** generate 32 secure random bytes, store the hash, send the token in a protected cookie.
- **Verify:** hash the presented token and require a row within both deadlines.
- **Expire:** the idle deadline can move, but the absolute deadline cannot.
- **Revoke:** delete the row.

**Causal edges**

- Unpredictable token → guessing is impractical.
- Hash-only storage → a leaked table does not hand out usable cookies.
- Row deleted → every copy of that token fails its next check.
- Active use → idle renewal, so an absolute cap is needed.

**Boundary conditions**

- Fast hashing is for long random tokens, never for passwords.
- Whoever holds a live token is accepted.
- Cookie deletion changes only one holder's copy.

**Next Steps**

In ch07.it04, Signed Tokens (JWT) and the Revocation Trade-off, you will study a different token design. Carry one question into it: **where does the server look to learn that a token has been revoked?**
