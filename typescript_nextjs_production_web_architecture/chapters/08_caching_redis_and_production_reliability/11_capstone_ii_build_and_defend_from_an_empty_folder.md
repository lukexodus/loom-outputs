## Capstone II: Build and Defend from an Empty Folder

### Advance Organizer

**Goal.** Turn a paper design into a running, tested app, then point to the line that enforces each of its rules.

**Refresher.** In Capstone I you wrote down a trust-boundary diagram, a list of invariants (rules that must always be true) with their enforcement points, and decision records with their trade-offs.

**When this procedure applies.** You have a design for a small app and an empty folder. It does not prepare you for large traffic, legal compliance work, or several teams changing one system.

**Two new ideas:**

| Idea | Plain meaning |
| --- | --- |
| **Vertical-slice delivery** | Build one thin feature through every layer (database to screen to test) until it works, then start the next. |
| **Invariant verification pass** | For each rule: **locate** the code that enforces it, **attack** it with a test, **sabotage** the code to see the test fail, then **ship** (check the production build). |

**The worked design.** If your Capstone I design differs, use the same procedure with your own rules. Here it is a notes app:

- Signed-in users write private notes.
- They can publish a note to a public board that anyone can read.
- A moderator can remove a note from the board.

**What was checked.** I ran the finished code with Next.js 16.5.3, Node 22, PostgreSQL 16 and a local Redis: type check, tests, production build and browser test. I swapped the generated layout for a plain one. I did not run the Docker commands below.

Use Next.js 16.5.2 or later on the 16 line, because the December 15, 2026 security fixes shipped in 16.5.2 and 15.5.31. [dev](https://dev.to/muhammad_rauf_94e46dca55a/nextjs-december-2026-security-release-1652-15531-triage-guide-for-self-hosted-vercel-1hlo)

> [!question] Entry Prediction  
> Your design says "only the owner can publish a note." Your page lists only your own notes, each with a Publish button. You click around on your laptop and everything works.
>
> 1. Could another signed-in user publish your note?
> 2. In production you run two copies of the app. You click Unpublish. What might a visitor see?

> [!check]- Answer & Why
>
> 1. **You cannot tell from the screen.** A Server Function is reachable by a direct POST with any note ID. Hiding a button enforces nothing. Only a server-side check does, and only a test that tries to break it shows the check is there. Following the design does not prove you implemented it.
> 2. **Possibly the note you just removed.** Clearing a cache in one process need not clear it in another. The default Next.js cache is held in memory and is not shared across instances. A one-laptop test never has a second instance, so "works locally" says nothing about this. [nextjs](https://nextjs.org/docs/app/guides/self-hosting)

---

### Conceptual Why + Worked Example

#### Why build in slices

If you build all tables, then all server code, then all screens, the first end-to-end run happens last. A failure could then be anywhere. With slices, a failure is most likely in the few lines you added since the last working run.

```mermaid
flowchart TB
  subgraph S1["Slice 1: sign in and keep private notes"]
    direction LR
    A1[Browser form] --> B1[Server Function] --> C1[Data access layer] --> D1[(Postgres and Redis)]
  end
  S1 -->|"gate: attack tests pass and the build succeeds"| S2
  subgraph S2["Slice 2: publish to the board"]
    direction LR
    A2[Publish button] --> B2[Server Function] --> C2[Data access layer] --> D2[(Postgres)]
    B2 -->|"after commit"| E2[Board cache]
  end
```

#### The invariant ledger (write this before any code)

| ID | Invariant | Enforced by | Proof |
| --- | --- | --- | --- |
| I1 | Nobody else can read my private note | `WHERE owner_id = $1` | database test |
| I2 | Only the owner publishes; owner or moderator unpublishes | you decide (Faded Example) | database test |
| I3 | A publish or unpublish shows on the next board load | you decide (Faded Example) | browser test |
| I4 | 5 login attempts per email per 60 s window; refuse if the counter is unreachable | Redis script, run before the password check | Redis test |
| I5 | The database never stores a usable session token | hash before `INSERT` | inspection |

#### Step 0: from an empty folder

You need Node 22 or newer and Docker.

```bash
npx create-next-app@16 notes --ts --app --use-npm --yes
cd notes
npm ls next                       # must show 16.5.2 or later
npm install pg zod redis server-only
npm install -D @types/pg tsx @playwright/test
npx playwright install chromium   # the browser used by the end-to-end test
mkdir -p db lib scripts tests/e2e app/login

docker run -d --name notes-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=notes \
  -p 127.0.0.1:5432:5432 postgres:18
docker run -d --name notes-redis -p 127.0.0.1:6379:6379 redis:8
```

Open `next.config.ts` and confirm it has `cacheComponents: true`. This setting enables `'use cache'`.

Create two settings files. The generated `.gitignore` already keeps `.env*` files out of Git.

```bash
# .env.local
DATABASE_URL=postgres://postgres:dev@localhost:5432/notes
REDIS_URL=redis://localhost:6379

# .env.test  (separate databases, so tests never touch your dev data)
DATABASE_URL=postgres://postgres:dev@localhost:5432/notes_test
REDIS_URL=redis://localhost:6379/1
```

Add these entries inside `"scripts"` in `package.json`:

```json
"typecheck": "tsc --noEmit",
"seed": "node --env-file=.env.local --conditions=react-server --import tsx scripts/seed.ts",
"test": "node --env-file=.env.test --conditions=react-server --import tsx --test tests/*.test.ts",
"test:e2e": "playwright test"
```

`tsx` lets Node run TypeScript by stripping the types, so run `typecheck` separately. The `server-only` package throws when imported outside server code. The flag `--conditions=react-server` tells Node that these scripts are server code.

#### Step 1: the bottom layers

The database is the last line of defense, so start there.

```sql
-- db/001.sql
CREATE TABLE users (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email         text NOT NULL UNIQUE CHECK (email = lower(email)),
  password_hash text NOT NULL,
  role          text NOT NULL DEFAULT 'member' CHECK (role IN ('member','moderator'))
);
CREATE TABLE sessions (
  token_hash text PRIMARY KEY,          -- I5: a hash, never the token
  user_id    uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  expires_at timestamptz NOT NULL
);
CREATE TABLE notes (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id   uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title      text NOT NULL CHECK (char_length(title) BETWEEN 1 AND 200),
  is_public  boolean NOT NULL DEFAULT false,   -- private unless someone acts
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX notes_owner  ON notes (owner_id, created_at DESC, id DESC);
CREATE INDEX notes_public ON notes (created_at DESC, id DESC) WHERE is_public;
```

Apply it to both databases (wait a few seconds after starting Postgres):

```bash
docker exec -i notes-db psql -U postgres -d notes -v ON_ERROR_STOP=1 < db/001.sql
docker exec notes-db createdb -U postgres notes_test
docker exec -i notes-db psql -U postgres -d notes_test -v ON_ERROR_STOP=1 < db/001.sql
```

Next, configuration and the connection pool. A missing setting should stop the app at startup, not during a user's request.

```ts
// lib/env.ts
import "server-only";
import { z } from "zod";

export const env = z
  .object({ DATABASE_URL: z.string().min(1), REDIS_URL: z.string().min(1) })
  .parse(process.env);
```

```ts
// lib/db.ts
import "server-only";
import { Pool } from "pg";
import { env } from "./env";

export const pool = new Pool({
  connectionString: env.DATABASE_URL,
  max: 10,                        // bounded, because the server has a limit
  connectionTimeoutMillis: 2_000, // do not wait forever for a connection
  statement_timeout: 3_000,       // or for a slow query
});
```

Passwords use `scrypt`, which is deliberately slow and memory-hungry and is built into Node.

```ts
// lib/password.ts
import "server-only";
import { randomBytes, scrypt, timingSafeEqual } from "node:crypto";

const OPTIONS = { N: 2 ** 17, r: 8, p: 1, maxmem: 256 * 1024 * 1024 };

function derive(password: string, salt: Buffer): Promise<Buffer> {
  return new Promise((resolve, reject) => {
    scrypt(password, salt, 64, OPTIONS, (error, key) =>
      error ? reject(error) : resolve(key),
    );
  });
}

export async function hashPassword(password: string): Promise<string> {
  const salt = randomBytes(16);   // a new salt for every user
  const key = await derive(password, salt);
  return `${salt.toString("hex")}:${key.toString("hex")}`;
}

export async function verifyPassword(password: string, stored: string) {
  const [salt, key] = stored.split(":");
  if (!salt || !key) return false;
  const expected = Buffer.from(key, "hex");
  const actual = await derive(password, Buffer.from(salt, "hex"));
  return actual.length === expected.length && timingSafeEqual(actual, expected);
}
```

Sessions use a random token in a cookie and only its hash in the database.

```ts
// lib/session.ts
import "server-only";
import { createHash, randomBytes } from "node:crypto";
import { cookies } from "next/headers";
import { z } from "zod";
import { pool } from "./db";

const ViewerRow = z.object({ id: z.uuid(), role: z.enum(["member", "moderator"]) });
export type Viewer = z.infer<typeof ViewerRow>;

const WEEK_SECONDS = 60 * 60 * 24 * 7;
const hashToken = (token: string) => createHash("sha256").update(token).digest("hex");

export async function getViewer(): Promise<Viewer | null> {
  const token = (await cookies()).get("session")?.value;
  if (!token) return null;
  const { rows } = await pool.query(
    `SELECT u.id, u.role FROM sessions s JOIN users u ON u.id = s.user_id
     WHERE s.token_hash = $1 AND s.expires_at > now()`, // expiry checked on every use
    [hashToken(token)],
  );
  return rows[0] ? ViewerRow.parse(rows[0]) : null;    // row type is verified
}

export async function replaceSession(userId: string) {
  const jar = await cookies();
  const old = jar.get("session")?.value;
  if (old) {
    await pool.query("DELETE FROM sessions WHERE token_hash = $1", [hashToken(old)]);
  }
  const token = randomBytes(32).toString("base64url"); // fresh on every login
  await pool.query(
    `INSERT INTO sessions (token_hash, user_id, expires_at)
     VALUES ($1, $2, now() + make_interval(secs => $3))`,
    [hashToken(token), userId, WEEK_SECONDS],
  );
  jar.set("session", token, {
    httpOnly: true,                                   // page scripts cannot read it
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: WEEK_SECONDS,
  });
}
```

The **data access layer** (the only code that queries notes) takes a `Viewer` as a required argument. Forgetting to pass one is a type error. The types cannot check your SQL, which is why tests follow.

```ts
// lib/notes.ts
import "server-only";
import { z } from "zod";
import { pool } from "./db";
import type { Viewer } from "./session";

const NoteRow = z.object({ id: z.uuid(), title: z.string(), is_public: z.boolean() });
export type NoteDTO = { id: string; title: string; isPublic: boolean };

function toDTO(row: unknown): NoteDTO {   // send out only these three fields
  const note = NoteRow.parse(row);
  return { id: note.id, title: note.title, isPublic: note.is_public };
}

export async function createNote(viewer: Viewer, title: string) {
  const { rows } = await pool.query(
    `INSERT INTO notes (owner_id, title) VALUES ($1, $2)
     RETURNING id, title, is_public`,     // owner comes from the session, not the form
    [viewer.id, title],
  );
  return toDTO(rows[0]);
}

export async function listMyNotes(viewer: Viewer) {
  const { rows } = await pool.query(
    `SELECT id, title, is_public FROM notes WHERE owner_id = $1
     ORDER BY created_at DESC, id DESC LIMIT 50`,     // I1
    [viewer.id],
  );
  return rows.map(toDTO);
}
```

#### Step 2: the limiter and the Server Functions

The Redis script counts and sets the expiry as one indivisible step. If Redis does not answer within 500 ms, the limiter says `unavailable`.

```ts
// lib/limit.ts
import "server-only";
import { createClient } from "redis";
import { env } from "./env";

const SCRIPT = `
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('PEXPIRE', KEYS[1], ARGV[1]) end
return n`;

const client = createClient({ url: env.REDIS_URL, disableOfflineQueue: true });
client.on("error", () => console.error(JSON.stringify({ event: "redis_error" })));
let connecting: Promise<unknown> | undefined;

async function count(key: string, windowMs: number) {
  connecting ??= client.connect().catch((error: unknown) => {
    connecting = undefined;       // let a later call try again
    throw error;
  });
  await connecting;
  return client.eval(SCRIPT, { keys: [key], arguments: [String(windowMs)] });
}

export async function allowAttempt(
  key: string, limit: number, windowMs: number,
): Promise<"allowed" | "limited" | "unavailable"> {
  let timer: NodeJS.Timeout | undefined;
  const deadline = new Promise<never>((_, reject) => {
    timer = setTimeout(() => reject(new Error("timeout")), 500);
  });
  try {
    const n = await Promise.race([count(key, windowMs), deadline]);
    return Number(n) <= limit ? "allowed" : "limited";
  } catch {
    return "unavailable";
  } finally {
    clearTimeout(timer);
  }
}

export async function closeLimiter() {
  if (client.isOpen) await client.close();
}
```

```ts
// app/actions.ts
"use server";

import { refresh } from "next/cache";
import { redirect } from "next/navigation";
import { z } from "zod";
import { pool } from "../lib/db";
import { allowAttempt } from "../lib/limit";
import { createNote } from "../lib/notes";
import { verifyPassword } from "../lib/password";
import { getViewer, replaceSession } from "../lib/session";

const Login = z.object({
  email: z.string().trim().toLowerCase().pipe(z.email()),
  password: z.string().min(1).max(200),
});
const UserRow = z.object({ id: z.uuid(), password_hash: z.string() });
const BAD_LOGIN = "Wrong email or password.";
const DUMMY_HASH = `${"00".repeat(16)}:${"00".repeat(64)}`;

export type LoginState = { error?: string };

export async function login(_previous: LoginState, form: FormData): Promise<LoginState> {
  const input = Login.safeParse({
    email: form.get("email"),
    password: form.get("password"),
  });
  if (!input.success) return { error: BAD_LOGIN };

  // I4: count BEFORE the expensive check. Anything but "allowed" is refused.
  const gate = await allowAttempt(`login:${input.data.email}`, 5, 60_000);
  if (gate !== "allowed") return { error: "Please wait a minute and try again." };

  const { rows } = await pool.query(
    "SELECT id, password_hash FROM users WHERE email = $1",
    [input.data.email],
  );
  const user = rows[0] ? UserRow.parse(rows[0]) : null;
  // Hash even for unknown emails, so both cases do similar work and reply alike.
  const matches = await verifyPassword(input.data.password, user?.password_hash ?? DUMMY_HASH);
  if (!user || !matches) return { error: BAD_LOGIN };

  await replaceSession(user.id);
  redirect("/");
}

// Not exported: every export of a "use server" file can be called from outside.
async function requireViewer() {
  const viewer = await getViewer();
  if (!viewer) redirect("/login");
  return viewer;
}

export async function addNote(form: FormData) {
  const viewer = await requireViewer();           // authenticate inside the function
  const title = z.string().trim().min(1).max(200).safeParse(form.get("title"));
  if (!title.success) return;                     // blank titles are ignored
  await createNote(viewer, title.data);
  refresh();                                      // re-render this user's page
}
```

#### Step 3: the screens

Reading a cookie needs a real request. With Cache Components on, put that work inside `<Suspense>`, so the rest of the page can be prepared in advance.

```tsx
// app/page.tsx
import Link from "next/link";
import { Suspense } from "react";
import { listMyNotes } from "../lib/notes";
import { getViewer } from "../lib/session";
import { addNote } from "./actions";

export default function Home() {
  return (
    <main>
      <h1>Notes</h1>
      <Suspense fallback={<p>Loading your notes…</p>}>
        <MyNotes />
      </Suspense>
    </main>
  );
}

async function MyNotes() {
  const viewer = await getViewer();
  if (!viewer) return <Link href="/login">Sign in</Link>;
  const notes = await listMyNotes(viewer);
  return (
    <>
      <form action={addNote}>
        <input name="title" aria-label="Title" required maxLength={200} />
        <button>Add</button>
      </form>
      <ul aria-label="My notes">
        {notes.map((note) => <li key={note.id}>{note.title}</li>)}
      </ul>
    </>
  );
}
```

```tsx
// app/login/page.tsx
"use client";

import { useActionState } from "react";
import { login, type LoginState } from "../actions";

const initial: LoginState = {};

export default function LoginPage() {
  const [state, formAction, pending] = useActionState(login, initial);
  return (
    <form action={formAction}>
      <label>Email <input name="email" type="email" required /></label>
      <label>Password <input name="password" type="password" required /></label>
      {state.error && <p role="alert">{state.error}</p>}
      <button disabled={pending}>Sign in</button>
    </form>
  );
}
```

#### Step 4: the verification pass

Create local accounts. Never run this against a real system, since the password is written in the file.

```ts
// scripts/seed.ts
import { pool } from "../lib/db";
import { hashPassword } from "../lib/password";

async function main() {
  const people = [["ana@example.test", "member"], ["ben@example.test", "member"],
                  ["mod@example.test", "moderator"]];
  for (const [email, role] of people) {
    await pool.query(
      `INSERT INTO users (email, password_hash, role) VALUES ($1, $2, $3)
       ON CONFLICT (email) DO NOTHING`,
      [email, await hashPassword("local-dev-only"), role],
    );
  }
  await pool.end();
}
main();
```

Now **attack** the rules. This is the integration and negative testing from "Proving the Rules", applied to your ledger.

```ts
// tests/helpers.ts
import { randomUUID } from "node:crypto";
import { pool } from "../lib/db";
import type { Viewer } from "../lib/session";

export async function makeUser(role: Viewer["role"] = "member"): Promise<Viewer> {
  const { rows } = await pool.query(
    `INSERT INTO users (email, password_hash, role) VALUES ($1, 'unused', $2)
     RETURNING id`,
    [`${randomUUID()}@example.test`, role],
  );
  return { id: rows[0].id, role };
}
```

```ts
// tests/notes.test.ts
import assert from "node:assert/strict";
import { after, test } from "node:test";
import { pool } from "../lib/db";
import { createNote, listMyNotes } from "../lib/notes";
import { makeUser } from "./helpers";

after(() => pool.end());

test("I1: nobody else sees my private note", async () => {
  const ana = await makeUser();
  const ben = await makeUser();
  const secret = await createNote(ana, "ana's plan");

  const bensView = await listMyNotes(ben);
  assert.equal(bensView.some((n) => n.id === secret.id), false);

  // Control: without this, a query returning nothing at all would "pass".
  const anasView = await listMyNotes(ana);
  assert.equal(anasView.some((n) => n.id === secret.id), true);
});
```

```ts
// tests/limit.test.ts
import assert from "node:assert/strict";
import { randomUUID } from "node:crypto";
import { after, test } from "node:test";
import { allowAttempt, closeLimiter } from "../lib/limit";

after(() => closeLimiter());

test("I4: the sixth attempt in a window is refused", async () => {
  const key = `test:${randomUUID()}`;
  const results = await Promise.all(         // all at once, to test atomic counting
    Array.from({ length: 6 }, () => allowAttempt(key, 5, 60_000)),
  );
  assert.equal(results.filter((r) => r === "allowed").length, 5);
  assert.equal(results.filter((r) => r === "limited").length, 1);
});
```

```bash
npm run typecheck && npm test && npm run seed
```

**Sabotage I1.** In `listMyNotes`, change `WHERE owner_id = $1` to `WHERE owner_id = $1 OR true`. Run `npm test`. I1 must fail with `true !== false`. Then restore the line.

Why not delete the `WHERE` clause? The code would still send one parameter to a query that asks for none. The test would fail from a database error, which proves nothing about ownership. **A sabotage must fail for the right reason.**

**Check I4 when Redis is down.** Run `docker stop notes-redis`, then try to sign in. You should be asked to wait. Run `docker start notes-redis` afterward. This is a deliberate fail-closed choice: login is unavailable during the outage, and guessing stays blocked.

**Check I5.** Sign in, copy the `session` cookie from your browser's developer tools, and hash it:

```bash
printf %s 'PASTE_COOKIE_HERE' | sha256sum     # macOS: shasum -a 256
docker exec notes-db psql -U postgres -d notes -c "SELECT token_hash FROM sessions"
```

The hash should appear in the table. The cookie value itself should not.

**Ship.** Run `npm run build && npm start`. The development server is not what production runs.

---

### Faded Example: Slice 2, the public board

**Spec.** The owner may publish or unpublish. A moderator may only unpublish. Anyone may read the board. Changes show on the next load.

**The tests are given.** Add the first to `tests/notes.test.ts`, and add `listPublicNotes` and `setVisibility` to its import from `../lib/notes`.

```ts
test("I2: a stranger cannot publish; a moderator can only unpublish", async () => {
  const ana = await makeUser();
  const ben = await makeUser();
  const mod = await makeUser("moderator");
  const note = await createNote(ana, "draft");
  const isOnBoard = async () => (await listPublicNotes()).some((n) => n.id === note.id);

  assert.deepEqual(await setVisibility(ben, note.id, true), { ok: false });
  assert.deepEqual(await setVisibility(mod, note.id, true), { ok: false });
  assert.equal(await isOnBoard(), false);
  assert.deepEqual(await setVisibility(ana, note.id, true), { ok: true });
  assert.equal(await isOnBoard(), true);
  assert.deepEqual(await setVisibility(ben, note.id, false), { ok: false });
  assert.deepEqual(await setVisibility(mod, note.id, false), { ok: true });
  assert.equal(await isOnBoard(), false);
});
```

A database test cannot see the Next.js cache, so I3 needs a real browser.

```ts
// playwright.config.ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./tests/e2e",
  use: { baseURL: "http://localhost:3000" },
  webServer: {
    command: "npm run build && npm start",   // test the production build
    url: "http://localhost:3000",
    reuseExistingServer: false,              // stop your dev server first
  },
});
```

```ts
// tests/e2e/board.spec.ts
import { expect, test } from "@playwright/test";

test("I3: publish and unpublish reach the public board at once", async ({ browser }) => {
  const title = `e2e-${Date.now()}`;
  const owner = await (await browser.newContext()).newPage();
  const stranger = await (await browser.newContext()).newPage(); // separate cookies
  const board = stranger.getByRole("list", { name: "Public notes" });
  const mine = owner.getByRole("list", { name: "My notes" })
    .getByRole("listitem").filter({ hasText: title });

  await owner.goto("/login");
  await owner.getByLabel("Email").fill("ana@example.test");
  await owner.getByLabel("Password").fill("local-dev-only");
  await owner.getByRole("button", { name: "Sign in" }).click();
  await owner.getByLabel("Title").fill(title);
  await owner.getByRole("button", { name: "Add" }).click();

  await stranger.goto("/");                  // the stranger reads first
  await expect(board).toBeAttached();
  await expect(board.getByText(title)).toHaveCount(0);

  await mine.getByRole("button", { name: "Publish", exact: true }).click();
  await expect(mine.getByRole("button", { name: "Unpublish" })).toBeVisible();
  await stranger.reload();
  await expect(board.getByText(title)).toBeVisible();

  await mine.getByRole("button", { name: "Unpublish" }).click();
  await expect(mine.getByRole("button", { name: "Publish", exact: true })).toBeVisible();
  await stranger.reload();
  await expect(board).toBeAttached();        // wait for the real list
  await expect(board.getByText(title)).toHaveCount(0);
});
```

**Given: additions to existing files.**

```ts
// lib/notes.ts (add)
export async function listPublicNotes() {
  const { rows } = await pool.query(
    `SELECT id, title, is_public FROM notes WHERE is_public
     ORDER BY created_at DESC, id DESC LIMIT 50`,
  );
  return rows.map(toDTO);
}
```

```tsx
// app/page.tsx
// 1. Extend the imports:
import { connection } from "next/server";
import { getBoard } from "../lib/board";
import { addNote, changeVisibility } from "./actions";

// 2. In Home, below the first <Suspense> block:
<h2>Public board</h2>
<Suspense fallback={<p>Loading the board…</p>}>
  <Board />
</Suspense>

// 3. In MyNotes, replace the <li> line:
<li key={note.id}>
  {note.title}
  <form action={changeVisibility}>
    <input type="hidden" name="noteId" value={note.id} />
    <input type="hidden" name="isPublic" value={String(!note.isPublic)} />
    <button>{note.isPublic ? "Unpublish" : "Publish"}</button>
  </form>
</li>

// 4. A new component:
async function Board() {
  await connection();   // wait for a real request, so the build does not query the board
  const notes = await getBoard();
  return (
    <ul aria-label="Public notes">
      {notes.map((note) => <li key={note.id}>{note.title}</li>)}
    </ul>
  );
}
```

**Your turn: fill ①, ② and ③, then answer ④.**

```ts
// lib/notes.ts (add)
export async function setVisibility(viewer: Viewer, noteId: string, isPublic: boolean) {
  const { rowCount } = await pool.query(
    `UPDATE notes SET is_public = $3
     WHERE /* ① which rows may THIS viewer change to THIS value? */`,
    [noteId, viewer.id, isPublic, viewer.role === "moderator"],
  );
  return rowCount === 1 ? ({ ok: true } as const) : ({ ok: false } as const);
}
```

```ts
// lib/board.ts
import "server-only";
import { cacheLife, cacheTag } from "next/cache";
import { listPublicNotes } from "./notes";

export async function getBoard() {
  /* ② three lines: cache this, label it, bound its age to minutes */
  return listPublicNotes();
}
```

```ts
// app/actions.ts (add; also import setVisibility, and updateTag alongside refresh)
export async function changeVisibility(form: FormData) {
  const viewer = await requireViewer();
  const input = z
    .object({ noteId: z.uuid(), isPublic: z.enum(["true", "false"]) })
    .safeParse({ noteId: form.get("noteId"), isPublic: form.get("isPublic") });
  if (!input.success) return;
  const result = await setVisibility(viewer, input.data.noteId, input.data.isPublic === "true");
  if (!result.ok) return;
  /* ③ two calls, now that the write has committed */
}
```

> [!question] ④ Why does the stranger load the board before the owner publishes?  
> Then run `npm test && npm run test:e2e`, and sabotage both new rules.

> [!check]- Answer & Why  
> **①**
>
> 
>
```sql
id = $1 AND (owner_id = $2 OR ($4 AND is_public AND NOT $3))
```
>
> The check and the write are one statement, so nothing can change between them. The moderator branch applies only to a note that is public and is being made private.
>
> **②**
>
> 
>
```ts
"use cache";
cacheTag("board");
cacheLife("minutes");
```
>
> The board is the same for everyone, so sharing it is safe. The tag lets a write expire it, and the lifetime limits staleness if an invalidation is ever missed.
>
> **③**
>
> 
>
```ts
updateTag("board");
refresh();
```
>
> Invalidate **after** commit. Doing it before lets another request refill the cache with the old rows. `updateTag` makes the next read wait for fresh data.
>
> **④** To fill the cache with the old board. With an empty cache, the first read after publishing would be fresh even without `updateTag`, and the test could pass with the bug in place.
>
> **Sabotage.** Replace the moderator branch with just `$4`: I2 must fail, because a moderator can now publish. Comment out `updateTag`: I3 must fail, because the new note is missing from the board.
>
> The browser test signs in once per run. More than five runs in a minute will hit your own limiter, which is I4 working.

---

### Boundary Conditions & Failure Modes

**Where passing locally stops being evidence:**

| Production difference | What breaks | Response |
| --- | --- | --- |
| Several app instances | Each has its own board cache | Shared cache handler with `'use cache: remote'` and tag coordination, then test with two instances |
| Several instances | Each opens up to 10 database connections | Budget the total against the server limit |
| Plain HTTP on a non-localhost address | The `Secure` cookie is not kept, so login fails | Serve over HTTPS |
| Many logins at once | Each `scrypt` uses about 128 MiB | Load-test, and limit by client as well |
| New database | Tables do not exist | Run migrations before deploying |

**Limits of this limiter.** Keying by email lets an attacker use up a victim's five attempts. It also does not stop one password being tried on thousands of emails. A second limit by client address helps, but trust an address only when a proxy you control supplies it. A fixed window also allows about ten attempts in a short burst across its boundary.

**Proxy is not your lock.** This app has no `proxy.ts`. If you add one for redirects, keep every check above. Since December 2026, Next.js treats Proxy bypasses as ordinary bugs, not vulnerabilities. [nextjs](https://nextjs.org/blog/december-2026-security-release)

**What this build leaves out.** This is a teaching core, not a hardened release. Before shipping, apply "Designing for Failure" and "Hardening and Shipping":

- Logout with session revocation, and account registration.
- Security headers, a Content Security Policy and HTTPS.
- Health checks, correlation IDs and structured error logs.
- An idempotency key for `addNote`, since a resubmitted request creates a second note.
- Pagination past 50 notes, and cleanup of expired sessions.
- Versioned migration tooling in your deploy pipeline.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Build from an empty folder  
> Close this unit. Build your Capstone I design, or a shared bookmarks app, without copying this code or asking an AI. Official documentation is allowed.
>
> Pass only if you can show all of these:
>
> - [ ] An invariant ledger written **before** the code.
> - [ ] Login **and logout**, plus one ownership or role rule.
> - [ ] One cached public read with invalidation, and one rate-limited action.
> - [ ] For each invariant: the enforcing line, an attack test with a control (or a written inspection), and a sabotage that made it fail.
> - [ ] A passing type check, tests and production build.
> - [ ] A short list of what your local checks cannot prove.

> [!check]- Answer & Why  
> There is no single correct code. Grade the evidence:
>
> - **Enforcing line:** it must run on the server for every path to the data. A hidden button or a redirect does not count.
> - **Logout:** save the cookie value, log out, then send it again. It must be refused. Clearing the browser cookie alone leaves a stolen copy usable, so the session row must be deleted.
> - **Control:** shows the test can see the allowed case, so it is not passing on emptiness.
> - **Sabotage:** shows the test detects the loss of the rule.
> - **Limits list:** it should name at least multi-instance behavior and something about load or deployment. An empty list means you treated local success as production proof.

> [!question] 2. Transfer: suspension  
> New rule: "A moderator can suspend a user. Effective immediately, that user cannot sign in or act, and their notes leave the public board."
>
> Name every enforcement point, any cache work, the schema change, and one attack test.

> [!check]- Answer & Why
>
> - **Schema:** add a nullable `suspended_at` column in a new migration. It is additive, so old code keeps running during the deploy.
> - **Existing sessions:** `getViewer` adds `AND u.suspended_at IS NULL`. Every protected action goes through it.
> - **New logins:** the login query applies the same condition and returns the same generic message.
> - **Public data:** `listPublicNotes` joins `users` and excludes suspended owners. This read needs no session, so the `getViewer` check does not cover it.
> - **The suspend action:** it checks the moderator role on the server, commits, then calls `updateTag("board")`. This is a second write path that must invalidate the board. Deleting the user's sessions is useful extra cleanup.
> - **Attack test:** sign the user in, warm the board, suspend them, then send their old cookie to an action and reload the board as a stranger. The action must be refused and the notes gone. As a control, another user must still work.
>
> The trap is changing only the login query. That leaves existing sessions working for up to a week and the notes still public.

---

### Retention Anchors

**Decision triggers**

| When you… | Do this |
| --- | --- |
| Start a feature | Write its invariant, then build one slice through every layer |
| Add an exported Server Function | Authenticate, parse the arguments, authorize |
| Add `'use cache'` | Ask who may see the result, and list every write that must invalidate it |
| Add a new way to read data | Recheck every access rule on that path |
| See a test pass | Ask what change would make it fail, then make that change |
| Hear "it works on my machine" | Ask about instance count, HTTPS, settings, migrations and load |

**Invariants to carry with you**

- A rule you cannot point to in code is a wish.
- A test you have never seen fail has not yet shown what it detects.
- A design says what should be true. Tests give evidence about what is true, only for the cases and environment they cover.

**Common traps:** checking access only in the UI, invalidating before commit, testing a cold cache, asserting "not there" while the page is still loading, and sabotaging in a way that fails for an unrelated reason.

This is the final unit. The habit to keep is **locate, attack, sabotage, ship**.
