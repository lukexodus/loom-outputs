## Proving the Rules: Integration and Negative Tests

### Advance Organizer

**Goal:** turn each security rule in your app into a test that **fails when the rule's check is removed**.

**Prerequisite refreshers**

- **ch07.it08:** you built signup, login and logout, so a browser can obtain and discard a session cookie.
- **ch00.it05:** a test is an executable prediction that passes when its assertions hold and fails when they don't.

**Use this procedure when** a sentence about your app contains "only", "never" or "at most once", such as "Only the owner can mark an invoice as sent."

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Security invariant | A rule that must always be true, whoever is asking |
| Mock | A fake stand-in that returns whatever the test tells it to |
| Integration test | A test that runs several real parts together, here your function and a real Postgres |
| Negative test | A test that tries something forbidden and expects refusal |
| Positive control | The matching allowed action, proving the test setup can succeed at all |
| End-to-end (E2E) test | A program drives a real browser against the running app |
| Fixture | Known starting data created for a test |

**What each kind of test actually runs**

```mermaid
flowchart LR
  IT[Integration test] --> DAL[Data access layer]
  E2E[Browser test] --> B[Real browser]
  B --> P[proxy.ts]
  P --> N[Pages, actions, route handlers]
  N --> DAL
  DAL --> DB[(Real Postgres test database)]
```

An integration test enters at the data access layer (DAL). A browser test enters at the front door and passes through everything.

> [!question] Entry Prediction  
> A suite replaces the database with a mock. One test makes the mock throw "duplicate email" and checks that signup shows an error. Another checks that Alice can read **her own** invoice.
>
> A teammate then drops the `UNIQUE` constraint on email and deletes the ownership check. Which tests turn red?

> [!check]- Answer & Why  
> **Neither.** The mock throws "duplicate email" because the test told it to, whether or not the real table has a constraint. Alice reading her own invoice works with or without an ownership check.
>
> A test only notices a removed rule if its outcome **depends** on that rule.

### Conceptual Why + Worked Example

**The five-step procedure**

| Step | Do this | Why |
| --- | --- | --- |
| 1. State | Write the invariant as one sentence | It names the actor, action and target |
| 2. Arrange | Put real rows in a real test database | Constraints and SQL only run in a real database |
| 3. Attack | Perform the action as the **wrong** actor | Allowed actors never reach the refusal path |
| 4. Assert | Check the response, the stored state and a positive control | A refusal message alone can hide a change or a broken setup |
| 5. Break | Disable the check, see red, restore it | This shows the test can detect the flaw |

**Invariant:** "A member cannot read another member's invoice. An admin can."

#### The code under test

This unit assumes your DAL functions receive the signed-in user (the `viewer`) as a parameter. The page or action reads the session cookie and passes the viewer in. That lets a test call the function without a web request.

```ts
// lib/invoices.ts
import 'server-only';
import { z } from 'zod';
import { pool } from './db';

export type Viewer = { userId: number; role: 'member' | 'admin' };

const Invoice = z.object({
  id: z.number(),
  memo: z.string(),
  amountCents: z.number(),
  status: z.enum(['draft', 'sent']),
});

export async function getInvoice(viewer: Viewer, invoiceId: number) {
  const { rows } = await pool.query(
    `SELECT id, memo, amount_cents AS "amountCents", status
       FROM invoices
      WHERE id = $1 AND (owner_id = $2 OR $3::boolean)`, // the rule
    [invoiceId, viewer.userId, viewer.role === 'admin'],
  );
  return rows[0] ? Invoice.parse(rows[0]) : null;
}
```

#### Arrange: a disposable database

Create a second database named `app_test` in your Postgres container and run your migrations on it. Put its address in `.env.test`, along with any other settings your startup validation requires:

```plaintext
DATABASE_URL=postgres://postgres:postgres@localhost:5432/app_test
```

```ts
// test/db.ts
import { pool } from '../lib/db';
import { hashPassword } from '../lib/password';
import type { Viewer } from '../lib/invoices';

// Safety guard: the next function erases data.
const url = new URL(process.env.DATABASE_URL ?? 'postgres://unset/unset');
if (!url.pathname.endsWith('_test')) {
  throw new Error('Refusing to wipe a database not named *_test');
}

async function addUser(email: string, role: Viewer['role']): Promise<Viewer> {
  const { rows } = await pool.query(
    'INSERT INTO users (email, password_hash, role) VALUES ($1, $2, $3) RETURNING id',
    [email, await hashPassword('correct-horse-battery-staple'), role],
  );
  return { userId: rows[0].id, role };
}

export async function resetAndSeed() {
  // Empty the tables and restart ID numbering at 1
  await pool.query('TRUNCATE users, sessions, invoices RESTART IDENTITY CASCADE');
  const alice = await addUser('alice@example.test', 'member');
  const bob = await addUser('bob@example.test', 'member');
  const admin = await addUser('admin@example.test', 'admin');
  const { rows } = await pool.query(
    `INSERT INTO invoices (owner_id, memo, amount_cents, status)
     VALUES ($1, 'CANARY-BOB-7Q', 4200, 'draft') RETURNING id`,
    [bob.userId],
  );
  return { alice, bob, admin, bobInvoiceId: rows[0].id as number };
}

// "Whatever resetAndSeed eventually returns"
export type World = Awaited<ReturnType<typeof resetAndSeed>>;
```

`CANARY-BOB-7Q` is a **canary**: a unique made-up value. If it ever appears in something Alice receives, Bob's data leaked.

#### Attack and assert

```ts
// test/invoices.test.ts
import { test, beforeEach, after } from 'node:test';
import assert from 'node:assert/strict';
import { pool } from '../lib/db';
import { getInvoice } from '../lib/invoices';
import { resetAndSeed, type World } from './db';

let world: World;
beforeEach(async () => { world = await resetAndSeed(); }); // fresh rows each time
after(() => pool.end()); // close connections so the process can exit

test('control: the owner can read the invoice', async () => {
  const invoice = await getInvoice(world.bob, world.bobInvoiceId);
  assert.equal(invoice?.memo, 'CANARY-BOB-7Q');
});

test('another member cannot read it', async () => {
  const invoice = await getInvoice(world.alice, world.bobInvoiceId); // same row
  assert.equal(invoice, null);
});

test('control: an admin can read it', async () => {
  const invoice = await getInvoice(world.admin, world.bobInvoiceId);
  assert.equal(invoice?.memo, 'CANARY-BOB-7Q');
});
```

#### Run it

Install the tools with `npm i -D tsx @playwright/test`, then add this script to `package.json`:

```json
{
  "scripts": {
    "test:int": "node --env-file=.env.test --conditions=react-server --import tsx --test --test-concurrency=1 test/*.test.ts"
  }
}
```

| Part | Why it is there |
| --- | --- |
| `--env-file=.env.test` | Points the app code at the test database |
| `--conditions=react-server` | Makes `server-only` load its harmless server version; without it, the import throws |
| `--import tsx` | Lets Node run your TypeScript imports the way you wrote them |
| `--test-concurrency=1` | Runs test files one at a time, so they don't wipe each other's rows |

#### Break it on purpose

Change the rule line to this, then run again:

```sql
WHERE id = $1 AND (owner_id = $2 OR $3::boolean OR TRUE)
```

Abridged, illustrative output:

```plaintext
✔ control: the owner can read the invoice
✖ another member cannot read it
  AssertionError: actual { memo: 'CANARY-BOB-7Q', ... }, expected null
✔ control: an admin can read it
```

Restore the line and confirm everything is green.

**Why add `OR TRUE` instead of deleting the condition?** Deleting it leaves three parameters supplied to a query that uses one. Postgres rejects the query, so the test turns red because of a **crash**. You want the **assertion** to fail, showing that forbidden data came back.

#### Constraints need the real database too

This revisits ch05.it01. Add it to the same file:

```ts
test('the database rejects a zero amount', async () => {
  await assert.rejects(
    pool.query(
      `INSERT INTO invoices (owner_id, memo, amount_cents, status)
       VALUES ($1, 'x', 0, 'draft')`,
      [world.alice.userId],
    ),
    { code: '23514' }, // Postgres code for "CHECK constraint violated"
  );
});
```

Drop the `CHECK` in the test database and this turns red. A mock has no constraints to drop. The similar code for a `UNIQUE` violation is `23505`.

#### The browser test

A DAL test cannot show that your login, pages and cookies are connected correctly. **Playwright** is a tool that controls a real browser from TypeScript. The Next.js documentation favors end-to-end tests over unit tests for `async` components, and suggests testing against production code. [nextjs](https://nextjs.org/docs/app/building-your-application/testing)[nextjs](https://nextjs.org/docs/app/building-your-application/testing/playwright)

Run `npx playwright install chromium` once, then configure it:

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

process.loadEnvFile('.env.test'); // the app server inherits these

export default defineConfig({
  testDir: './e2e',
  workers: 1,
  use: { baseURL: 'http://localhost:3000' },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
  webServer: {
    command: 'npm run build && npm run start',
    url: 'http://localhost:3000',
    reuseExistingServer: false, // never borrow a server using your dev database
  },
});
```

The browser test needs fixtures too:

```ts
// scripts/seed-test.ts
import { pool } from '../lib/db';
import { resetAndSeed } from '../test/db';

async function main() {
  await resetAndSeed();
  await pool.end();
}
main();
```

Add this entry under `scripts`:

```json
"test:e2e": "node --env-file=.env.test --conditions=react-server --import tsx scripts/seed-test.ts && playwright test"
```

The example assumes your invoice page calls `notFound()` when `getInvoice` returns `null`, and that `not-found.tsx` shows the heading "Not found".

```ts
// e2e/invoice-access.spec.ts
import { test, expect, type Page } from '@playwright/test';

async function logIn(page: Page, email: string) {
  await page.goto('/login');
  // getByLabel and getByRole find elements the way a user names them
  await page.getByLabel('Email').fill(email);
  await page.getByLabel('Password').fill('correct-horse-battery-staple');
  await page.getByRole('button', { name: 'Log in' }).click();
  await expect(page).toHaveURL('/dashboard'); // prove login worked
}

test('control: Bob sees his invoice', async ({ page }) => {
  await logIn(page, 'bob@example.test');
  await page.goto('/invoices/1');
  await expect(page.getByText('CANARY-BOB-7Q')).toBeVisible();
});

test("Alice cannot see Bob's invoice", async ({ page }) => {
  await logIn(page, 'alice@example.test');
  await page.goto('/invoices/1');
  // First wait for the refusal to appear...
  await expect(page.getByRole('heading', { name: 'Not found' })).toBeVisible();
  // ...then check the whole document, including data hidden in scripts
  expect(await page.content()).not.toContain('CANARY-BOB-7Q');
});
```

Each test gets its own **browser context**, meaning its own cookie storage, so Bob's session never carries into Alice's test.

The order of the last two assertions matters. A blank, still-loading page also lacks the canary.

### Faded Example

**Invariant:** "Only the owner can mark an invoice as sent. Admins cannot."

```ts
// In lib/invoices.ts
export async function markSent(viewer: Viewer, invoiceId: number) {
  const result = await pool.query(
    `UPDATE invoices SET status = 'sent' WHERE id = $1 AND owner_id = $2`,
    [invoiceId, viewer.userId],
  );
  return result.rowCount === 1 ? 'ok' : 'not_found';
}
```

> [!question] Fill in the blanks  
> Complete the test (the blanks are deliberately not valid TypeScript). Then name a positive control and a break-it edit.
>
> 
>
```ts
test("another member cannot mark Bob's invoice as sent", async () => {
  const outcome = await markSent(______, world.bobInvoiceId);
  assert.equal(outcome, ______);

  const { rows } = await pool.query(______, [world.bobInvoiceId]);
  assert.equal(______, ______);
});
```

> [!check]- Answer & Why
>
> 
>
```ts
test("another member cannot mark Bob's invoice as sent", async () => {
  const outcome = await markSent(world.alice, world.bobInvoiceId);
  assert.equal(outcome, 'not_found');

  const { rows } = await pool.query(
    'SELECT status FROM invoices WHERE id = $1', [world.bobInvoiceId]);
  assert.equal(rows[0].status, 'draft');
});

test('control: Bob can mark it as sent', async () => {
  assert.equal(await markSent(world.bob, world.bobInvoiceId), 'ok');
  const { rows } = await pool.query(
    'SELECT status FROM invoices WHERE id = $1', [world.bobInvoiceId]);
  assert.equal(rows[0].status, 'sent');
});
```
>
> **Break-it edit:** `AND (owner_id = $2 OR TRUE)`.
>
> **Why read the row back?** A faulty function could update first, check ownership afterwards and still return `'not_found'`. The response would look correct while the data had changed.
>
> The invariant also names admins, so repeat the negative test with `world.admin`.

### Boundary Conditions & Failure Modes

**Two misconceptions to drop**

| Belief | Why it fails | Replace with |
| --- | --- | --- |
| "Happy-path tests pass, so the app is secure." | A happy path is an allowed actor doing an allowed thing. It never asks for a refusal. | Test the forbidden actor for each invariant. |
| "The mocked database covers our constraints." | The mock runs no SQL, constraints or transactions. | Test database rules against real Postgres. |

**Where the procedure can mislead you**

| Situation | What goes wrong | Response |
| --- | --- | --- |
| Wrong ID or missing fixture | The refusal test passes because nothing exists | Run a control on the same row |
| Login silently failed | "Alice cannot see it" passes because nobody is logged in | Assert that login succeeded |
| Two layers enforce one rule | A redirect in `proxy.ts` hides a missing DAL check | Test the DAL directly as well |
| A route skips the DAL | DAL tests stay green while the route leaks | Send a request to the route itself |
| Button hidden from the user | The server action can still receive a direct POST | Test server-side refusal |
| Page has started streaming | `notFound()` may arrive with status 200, because the status was already sent | Assert page content and absence of the canary |
| Rolling back a transaction to clean up | Code using another pool connection cannot see the uncommitted fixtures | Truncate and reseed, as above |

**The limit of all of this:** tests show how the app behaved for the cases you tried. They do not show that no flaw exists. A route you forgot, an actor you never imagined or a race that happened not to occur can all remain.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Invariant: "Only the owner can delete an invoice, and only while it is a draft."
>
> `deleteInvoice(viewer, invoiceId)` returns `'ok'` or `'not_found'`. Without looking above, list the tests you would write. For each, give the arrangement, the actor, both assertions and the break-it edit that should turn it red.

> [!check]- Answer & Why
>
| Test | Arrange and actor | Expected result and state |
| --- | --- | --- |
| Control | Draft; Bob | `'ok'`; row is gone |
| Other member | Draft; Alice | `'not_found'`; row remains |
| Admin | Draft; admin | `'not_found'`; row remains |
| Already sent | Update status to `'sent'`; Bob | `'not_found'`; row remains |
>
> **Break-it edits**, one at a time:
>
> - Change `owner_id = $2` to `(owner_id = $2 OR TRUE)`. The other-member and admin tests should fail.
> - Change `status = 'draft'` to `(status = 'draft' OR TRUE)`. The already-sent test should fail.
>
> **Why separate edits?** The invariant has two conditions. Each needs a test that depends on it alone. If Alice attacked a *sent* invoice, either check would refuse her, and removing one would go unnoticed.

> [!question] Transfer  
> A teammate adds `GET /api/invoices/[id]/export`. Its route handler queries the database directly. Every existing test is green.
>
> Why? Write a test that exposes the problem if the handler lacks an ownership check.

> [!check]- Answer & Why  
> Existing tests never request this route. DAL tests cover only calls that go through the DAL.
>
> 
>
```ts
// Add to e2e/invoice-access.spec.ts
test('control: Bob can export', async ({ page }) => {
  await logIn(page, 'bob@example.test');
  const res = await page.request.get('/api/invoices/1/export');
  expect(res.status()).toBe(200);
  expect(await res.text()).toContain('CANARY-BOB-7Q');
});

test("Alice cannot export Bob's invoice", async ({ page }) => {
  await logIn(page, 'alice@example.test');
  const res = await page.request.get('/api/invoices/1/export');
  expect(res.status()).toBe(404);
  expect(await res.text()).not.toContain('CANARY-BOB-7Q');
});
```
>
> `page.request` sends the same cookies as the page, so the request is made as the logged-in user.
>
> **Why the control matters:** a mistyped URL also returns 404 with no canary. Bob's success shows that the route exists and can return this data. This assumes the export includes the memo and uses 404 to refuse access.
>
> **The repair** is to make the handler load the invoice through `getInvoice`, keeping enforcement in one place (ch07.it05).

### Retention Anchors

**Decision triggers**

- "Only", "never" or "at most once" means write a negative test.
- A rule inside SQL or the schema means test with real Postgres.
- A new route or action means ask which test actually reaches it.

**Invariant of the method**

- State, arrange, attack, assert response and state, then break and restore.
- Every refusal test has a positive control.

**Error traps**

- Red from a crash is not evidence that the assertion detects the flaw.
- Absence is easy to "prove" on a page that never loaded.
- Green means "these cases behaved", not "the app is secure".

**Next Steps**

Pick one invariant from your own app and complete all five steps, including watching it fail. Next is **ch08.it01: Cache Fundamentals**; keep these two-user tests, because you will want them when changing how data is served.
