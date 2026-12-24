## Signup, Login, and Logout End to End

### Advance Organizer

**Goal.** Starting from blank files, you will build three flows: create an account, prove who you are, and stop being signed in. You will also be able to say why each step and each error message is there.

**What you bring** (one-line refreshers):

- **Signed tokens (JWT):** they can be checked without a database, but are hard to cancel early, so this unit uses server-side sessions.
- **Proxy and layout checks:** they can be skipped or not re-run, so the real check sits where data is read.
- **XSS and CSRF:** `HttpOnly`, `SameSite`, and origin checks limit what injected scripts and forged requests can do with a cookie.
- **Forms:** a server function returns expected errors as values, and `useActionState` shows them.

**When this procedure applies:** email-and-password sign-in, in an app that you run with its own database.

**Assumed setup:** Next.js 16 with the App Router, Zod 4, local Postgres, and the default `@/` import alias. If your `next.config.ts` turns on `cacheComponents`, turn it off for this unit. Install with `npm install pg zod server-only` and `npm install -D @types/pg`.

> [!question] Entry Prediction  
> This login code lets the right people in. What can a stranger gain from it? Find two things.
>
> 
>
```ts
const user = await findUserByEmail(email);
if (!user) return { error: "No account with that email." };
if (!(await verifyPassword(password, user.passwordHash))) {
  return { error: "Wrong password." };
}
// The visitor already has a session cookie from browsing. Upgrade that session.
await pool.query("UPDATE sessions SET user_id = $1 WHERE token_hash = $2",
  [user.id, currentTokenHash]);
```

> [!check]- Answer & Why
>
> 1. **A list of who has an account.** The two messages differ, so typing any email reveals whether it is registered. The unknown-email path also skips the slow password hash, so it answers faster.
> 2. **Possibly the victim's login.** The token value stays the same before and after login. Anyone who knew or planted that value beforehand now holds a signed-in session.
>
> Neither flaw shows up if you only test that correct passwords work.

---

### Conceptual Why + Worked Example

#### Start with one browser's journey

A **token** is the random string in the cookie. The database stores only its **hash** (a one-way fingerprint). Follow Ana's browser:

| Step | What happens | Cookie afterwards | `sessions` rows afterwards | Ana is |
| --- | --- | --- | --- | --- |
| 1 | Visits `/account` for the first time | none | none | anonymous, sent to `/login` |
| 2 | Signs up | token A | hash(A) → Ana | signed in |
| 3 | Logs out | none | none | anonymous |
| 4 | Logs in with a wrong password | none | none | anonymous |
| 5 | Logs in correctly | token B | hash(B) → Ana | signed in |
| 6 | Someone sends the old token A again | token A | only hash(B) | that sender is anonymous |

#### Idea 1: the auth flow is a state machine

A **state machine** is a fixed set of situations (**states**) plus the only allowed moves between them (**transitions**). "Auth" here means authentication. This one has two states.

```mermaid
stateDiagram-v2
    [*] --> Anonymous
    Anonymous --> Anonymous: login fails or signup refused
    Anonymous --> Authenticated: signup or login succeeds, NEW token
    Authenticated --> Authenticated: login again, old row deleted, NEW token
    Authenticated --> Anonymous: logout, row deleted and cookie cleared
    Authenticated --> Anonymous: session expires or is revoked
```

"Authenticated" means one precise thing: **the request's cookie hashes to a session row that has not expired**. A cookie by itself proves nothing. This definition tells you what every flow must do: entering the state creates a row, and leaving it makes sure that row no longer counts.

#### Idea 2: a fresh session on login

Every successful login or signup **throws away the incoming token and issues a new one**.

The belief to drop is *"reusing the pre-login session is safe, because the user just proved their password."* The password proves who typed it. It says nothing about who else knows the token.

| Moment | Reuse the old token | Issue a new token |
| --- | --- | --- |
| Someone plants token X in Ana's browser (for example, on a shared computer) | they know X | they know X |
| Ana logs in | X now means Ana | X is deleted, Y means Ana |
| They send X | **signed in as Ana** | anonymous |

This attack is called **session fixation**. OWASP (a widely used web security project) counts failing to rotate session IDs after login as a weakness. [github](https://github.com/OWASP/Top10/files/1464242/OWASP.Top.10.2017.GM.en.A2.update.pdf)

#### Idea 3: uniform responses

**Account enumeration** means discovering which emails have accounts. The belief to drop is *"a 'no such email' message is just friendly."* It lets anyone test a list of addresses. That can expose private membership (imagine a health support site) and tells attackers which accounts to target.

OWASP advises a generic response whether the credentials were wrong or the account does not exist. A response can leak in three ways, so check all three: [github](https://github.com/djerryz/CheatSheetSeries_CN/blob/main/cheatsheets/Authentication_Cheat_Sheet.md)

| Channel | Leak | Fix at login |
| --- | --- | --- |
| Words | two different messages | one shared message |
| Behavior | different redirect, field, or cookie | one shared failure path |
| Time | unknown email returns sooner | hash against a **dummy** (stand-in) value |

---

#### Worked example: the whole feature

**Step 1: tables** (`db/001_auth.sql`). Apply this to your local Postgres.

```sql
CREATE TABLE users (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email         text NOT NULL UNIQUE,      -- the database settles duplicate signups
  password_hash text NOT NULL              -- never the password itself
);

CREATE TABLE sessions (
  token_hash text PRIMARY KEY,             -- a leaked table holds no usable cookies
  user_id    uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  expires_at timestamptz NOT NULL          -- the server decides expiry
);
```

**Step 2: database pool** (`lib/db.ts`). Put `DATABASE_URL` in `.env.local`.

```ts
import "server-only";
import { Pool } from "pg";

const url = process.env.DATABASE_URL;
if (!url) throw new Error("DATABASE_URL is missing"); // fail at startup

export const pool = new Pool({ connectionString: url });
```

**Step 3: passwords** (`lib/password.ts`). This uses `scrypt`, which is built into Node.

```ts
import "server-only";
import { randomBytes, scrypt, timingSafeEqual } from "node:crypto";

// N = work and memory cost, r = block size, p = number of passes
const PARAMS = { N: 2 ** 15, r: 8, p: 3, maxmem: 64 * 1024 * 1024 };

function derive(password: string, salt: Buffer): Promise<Buffer> {
  return new Promise((resolve, reject) => {
    scrypt(password, salt, 32, PARAMS, (err, key) =>
      err ? reject(err) : resolve(key));
  });
}

export async function hashPassword(password: string): Promise<string> {
  const salt = randomBytes(16); // unique per password
  const key = await derive(password, salt);
  return `${salt.toString("base64")}:${key.toString("base64")}`;
}

export async function verifyPassword(password: string, stored: string): Promise<boolean> {
  const [salt, key] = stored.split(":");
  if (!salt || !key) return false;
  const expected = Buffer.from(key, "base64");
  const actual = await derive(password, Buffer.from(salt, "base64"));
  // timingSafeEqual does not stop early at the first differing byte
  return expected.length === actual.length && timingSafeEqual(expected, actual);
}

// Well-formed but matches no real password. Verifying it costs the same work.
export const DUMMY_HASH =
  `${Buffer.alloc(16).toString("base64")}:${Buffer.alloc(32).toString("base64")}`;
```

The setting `N=2^15, r=8, p=3` is one of the scrypt options listed from OWASP's guidance. It uses about 32 MiB of memory per hash. [groups.google.com](https://groups.google.com/d/msgid/django-updates/0107018f3fc8d0a5-cbfda310-4957-40c5-9d05-c5ba500cbbf7-000000%40eu-central-1.amazonses.com)

**Step 4: sessions** (`lib/session.ts`). This is the only file that touches the session cookie.

```ts
import "server-only";
import { createHash, randomBytes } from "node:crypto";
import { cookies } from "next/headers";
import { z } from "zod";
import { pool } from "./db";

const COOKIE = "session";
const LIFETIME_SECONDS = 60 * 60 * 24 * 7;
const sha256 = (value: string) => createHash("sha256").update(value).digest("hex");

export async function endSession(): Promise<void> {
  const jar = await cookies();
  const token = jar.get(COOKIE)?.value;
  if (token) {
    // Revoke on the server first: this is what makes the token useless
    await pool.query("DELETE FROM sessions WHERE token_hash = $1", [sha256(token)]);
  }
  jar.delete(COOKIE); // then tidy up the browser
}

export async function startSession(userId: string): Promise<void> {
  await endSession(); // fresh session: whatever came in is destroyed
  const token = randomBytes(32).toString("base64url"); // unguessable
  await pool.query(
    `INSERT INTO sessions (token_hash, user_id, expires_at)
     VALUES ($1, $2, now() + make_interval(secs => $3))`,
    [sha256(token), userId, LIFETIME_SECONDS],
  );
  (await cookies()).set(COOKIE, token, {
    httpOnly: true,                                // page scripts cannot read it
    secure: process.env.NODE_ENV === "production", // HTTPS only when deployed
    sameSite: "lax",                               // withheld from cross-site POSTs
    path: "/",
    maxAge: LIFETIME_SECONDS,
  });
}

const UserRow = z.object({ id: z.string(), email: z.string() });
export type CurrentUser = z.infer<typeof UserRow>;

export async function getCurrentUser(): Promise<CurrentUser | null> {
  const token = (await cookies()).get(COOKIE)?.value;
  if (!token) return null;
  const { rows } = await pool.query(
    `SELECT u.id, u.email FROM sessions s JOIN users u ON u.id = s.user_id
     WHERE s.token_hash = $1 AND s.expires_at > now()`,
    [sha256(token)],
  );
  return rows[0] ? UserRow.parse(rows[0]) : null;
}
```

A fast hash (SHA-256) is fine for tokens because they are long and random. Passwords are chosen by people and can be guessed, so they need the slow hash.

**Step 5: the three transitions** (`app/actions/auth.ts`). Every export here is a public POST endpoint.

```ts
"use server";

import { redirect } from "next/navigation";
import { z } from "zod";
import { pool } from "@/lib/db";
import { DUMMY_HASH, hashPassword, verifyPassword } from "@/lib/password";
import { endSession, startSession } from "@/lib/session";

export type FormState = { error: string | null; email: string };

const Email = z.string().trim().toLowerCase().pipe(z.email());
const SignupInput = z.object({ email: Email, password: z.string().min(15).max(128) });
const LoginInput = z.object({ email: Email, password: z.string().min(1).max(128) });
const IdRow = z.object({ id: z.string() });
const CredentialRow = z.object({ id: z.string(), password_hash: z.string() });

function typedEmail(formData: FormData): string {
  const value = formData.get("email");
  return typeof value === "string" ? value : "";
}

export async function signup(_prev: FormState, formData: FormData): Promise<FormState> {
  const email = typedEmail(formData);
  const input = SignupInput.safeParse(Object.fromEntries(formData));
  if (!input.success) {
    return { email, error: "Enter a valid email and a password of 15 to 128 characters." };
  }

  const passwordHash = await hashPassword(input.data.password);
  // ON CONFLICT DO NOTHING: a taken email returns no row instead of throwing
  const { rows } = await pool.query(
    `INSERT INTO users (email, password_hash) VALUES ($1, $2)
     ON CONFLICT (email) DO NOTHING RETURNING id`,
    [input.data.email, passwordHash],
  );
  if (!rows[0]) return { email, error: "We couldn't create an account with those details." };

  await startSession(IdRow.parse(rows[0]).id);
  redirect("/account");
}

export async function login(_prev: FormState, formData: FormData): Promise<FormState> {
  const failed = { email: typedEmail(formData), error: "Email or password is incorrect." };
  const input = LoginInput.safeParse(Object.fromEntries(formData));
  if (!input.success) return failed;

  const { rows } = await pool.query(
    "SELECT id, password_hash FROM users WHERE email = $1", [input.data.email]);
  const user = rows[0] ? CredentialRow.parse(rows[0]) : null;

  // Always do the slow work, even when there is no user
  const passwordOk = await verifyPassword(input.data.password, user?.password_hash ?? DUMMY_HASH);
  if (!user || !passwordOk) return failed;

  await startSession(user.id);
  redirect("/account");
}

export async function logout(): Promise<void> {
  await endSession(); // safe to repeat
  redirect("/login");
}
```

Three details are easy to miss:

- `redirect()` works by throwing. A `try/catch` around it would swallow the redirect.
- The 15-character minimum follows current NIST (US standards agency) guidance for password-only sign-in. It applies when a password is created, not at login.
- Logout is a form POST, not a link, because it changes state.

**Step 6: screens.** One form component serves both entry flows (`app/auth-form.tsx`):

```tsx
"use client";

import { useActionState } from "react";
import { login, signup, type FormState } from "@/app/actions/auth";

const initial: FormState = { error: null, email: "" };

export function AuthForm({ mode }: { mode: "login" | "signup" }) {
  const [state, formAction, pending] = useActionState(
    mode === "login" ? login : signup, initial);

  return (
    <form action={formAction}>
      <label>Email
        {/* React resets the form after an action; defaultValue keeps the email */}
        <input name="email" type="email" defaultValue={state.email} required />
      </label>
      <label>Password
        <input name="password" type="password" required
          autoComplete={mode === "login" ? "current-password" : "new-password"} />
      </label>
      {state.error && <p role="alert">{state.error}</p>}
      <button disabled={pending}>{mode === "login" ? "Log in" : "Sign up"}</button>
    </form>
  );
}
```

```tsx
// app/login/page.tsx  (app/signup/page.tsx is the same with mode="signup")
import { AuthForm } from "@/app/auth-form";

export default function LoginPage() {
  return <AuthForm mode="login" />;
}
```

```tsx
// app/account/page.tsx
import { redirect } from "next/navigation";
import { logout } from "@/app/actions/auth";
import { getCurrentUser } from "@/lib/session";

export default async function AccountPage() {
  const user = await getCurrentUser(); // checked where the data is used
  if (!user) redirect("/login");
  return (
    <main>
      <p>Signed in as {user.email}</p>
      <form action={logout}><button>Log out</button></form>
    </main>
  );
}
```

#### Run the experiment

1. Sign up, then run `SELECT left(token_hash, 8), user_id FROM sessions;`. You should see one row.
2. Note the cookie value in your browser's developer tools. Log out and log in again. The value should be different.
3. In the Network tab, time several failed logins with an unknown email and several with a wrong password. The ranges should overlap.
4. Temporarily replace the verify line with `const passwordOk = user ? await verifyPassword(input.data.password, user.password_hash) : false;` and time them again. Unknown emails now answer noticeably faster. Restore the line.

---

### Faded Example

A signed-in user **changes their password**. This is a new transition: every existing session for that user should end, and this browser should get a new one. Fill in the four blanks.

> [!question] Complete `changePassword`  
> This goes in `app/actions/auth.ts`. Also import `getCurrentUser`.
>
> 
>
```ts
const ChangeInput = z.object({
  current: z.string().min(1).max(128),
  next: z.string().min(15).max(128),
});

export async function changePassword(_prev: { error: string | null }, formData: FormData) {
  const user = await ________;                      // 1: who is asking?
  if (!user) redirect("/login");

  const input = ChangeInput.safeParse(Object.fromEntries(formData));
  if (!input.success) return { error: "New password must be 15 to 128 characters." };

  const { rows } = await pool.query(
    "SELECT id, password_hash FROM users WHERE id = $1", [________]);   // 2
  const row = CredentialRow.parse(rows[0]);
  if (!(await verifyPassword(input.data.current, row.password_hash))) {
    return { error: "Current password is incorrect." };
  }

  const newHash = await hashPassword(input.data.next);
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query("UPDATE users SET password_hash = $1 WHERE id = $2", [newHash, user.id]);
    await client.query("________", [user.id]);       // 3
    await client.query("COMMIT");
  } catch (error) {
    await client.query("ROLLBACK");
    throw error;
  } finally {
    client.release();
  }

  await ________;                                    // 4
  redirect("/account");
}
```
>
> Also explain: why is the specific message "Current password is incorrect" acceptable here?

> [!check]- Answer & Why
>
> 1. `getCurrentUser()`. A server function can be called by anyone, so it must check the session itself.
> 2. `user.id`. The identity comes from the session, never from a form field. A submitted ID could name someone else.
> 3. `DELETE FROM sessions WHERE user_id = $1`. A stolen session must not survive a password change. The transaction means the new password and the revocation both happen or neither does.
> 4. `startSession(user.id)`. It runs after the commit and gives this browser a new token.
>
> **The message:** the person is already signed in to this account, so it reveals nothing about which other accounts exist. Uniformity is about what a message tells someone who should not know it. It does not mean every error must be vague.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| **Signup with no email confirmation** | It still leaks. A new email signs you in and a taken one does not, however vague the message is. | Know this limit. Closing it requires always answering "check your email" and finishing signup from that message. |
| Repeated guessing | Nothing here slows someone trying many passwords. | Add an attempt-limiting control before going to production. This unit does not build one. |
| Timing | The dummy hash removes the large difference, not every tiny one. | Do not claim responses are identical in time. |
| Moving login into a route handler | The origin check built into server functions no longer applies. | Verify the origin yourself. |
| Raising scrypt cost later | The stored value omits its settings, so old hashes stop verifying. | Store the settings with each hash before you change them. |
| A login running during a password change | A login that read the old hash may create a session just after the delete. | A real gap under concurrency. A stricter design locks the user row in both flows. |
| Old rows | Expired sessions are rejected but stay in the table. | Delete them on a schedule. |
| Third-party login or password reset | These add new states, tokens, and transitions. | They are outside this unit. |

**For real products, prefer a maintained auth library.** You now know what to audit in one: token rotation, server-side revocation, password hashing, and what its errors reveal.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit 1: build from blank files  
> Close this unit. In a new project, build signup, login, and logout for a private support-group site. Signup also takes a display name, and sessions last one hour.
>
> Then write a table that justifies **every transition and every error message**. Your build passes if:
>
> - an unknown email and a wrong password look the same and take similar time;
> - each login produces a different cookie value;
> - an old cookie value, pasted back after logout, does not open `/account`;
> - logging in while already signed in in that browser leaves one row for that browser;
> - logging out twice causes no error.

> [!check]- Answer & Why  
> Compare your reasoning with this table. The code follows the worked example, plus a `display_name text NOT NULL` column, a validated name field, and a lifetime of `60 * 60`.
>
| Transition or message | Justification |
| --- | --- |
| Signup succeeds → new session | The person just set the credential. |
| Signup input error | It describes only what was typed, not who exists. |
| Signup refused | Vague wording, but the behavior still reveals the account. Say so honestly. |
| Login fails → stay anonymous, one message | Words, behavior, and time should not show whether the account exists. |
| Login succeeds → delete old, create new | A token known before login must be worthless after it. |
| Logout → delete row, then cookie | Deleting only the cookie leaves a copied token working. |
| Expiry → anonymous | The server checks `expires_at`; the browser's `maxAge` is only housekeeping. |
>
> If the old cookie still works, you probably only cleared the browser. If two rows remain after a repeat login, `startSession` is not ending the incoming session.

> [!question] Exit 2: a new case  
> A shop gives anonymous visitors a session so their cart is saved. A teammate says: "At login, just set `user_id` on that session so the cart isn't lost." Design the transition.

> [!check]- Answer & Why  
> Keep the **cart data**, not the **token**. After verifying the password, run one transaction: find the cart through the old session, move it to the user, insert a new session row, and delete the old one. After the commit, set the new cookie.
>
> Upgrading in place would let anyone who knew the anonymous token become the signed-in user. You also have a new, explicit state (anonymous *with* a session), so define what logout and expiry do to it and its cart.

> [!question] Exit 3: spot the flaw  
> To "keep auth code together," someone moves `startSession(userId: string)` into the `"use server"` file and exports it. It type-checks, and login still works. What is wrong?

> [!check]- Answer & Why  
> It is now a public endpoint. Anyone who can invoke it can pass another person's ID and receive a session as them, with no password. The `string` annotation is erased at runtime and would not prove permission anyway. Keep session creation in a `server-only` module, reachable only from code that has already verified the credential.

---

### Retention Anchors

**Decision triggers**

- "Who is this request?" → Look up the session on the server.
- Login, signup, or password change succeeds → Issue a fresh token.
- Writing a failure message → Ask what it tells a stranger, then check words, behavior, and time.
- Exporting from a `"use server"` file → Ask what happens if anyone calls it with any arguments.

**Invariants** (things that must always be true)

- Signed in means the cookie's hash matches an unexpired session row.
- A token from before a login never gains rights from that login.
- Logout revokes on the server, not only in the browser.
- The user's identity comes from the session, never from submitted fields.

**Common traps**

- Returning early for unknown emails, which leaks through timing.
- Calling signup "enumeration-proof" because its message is vague.
- Wrapping `redirect()` in a `try/catch`.
- Testing only that correct passwords work.

**Next:** you will turn these rules into automated tests that check what must be refused, as well as what must work.
