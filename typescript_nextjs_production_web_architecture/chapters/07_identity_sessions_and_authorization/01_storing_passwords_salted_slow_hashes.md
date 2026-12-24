## Storing Passwords: Salted, Slow Hashes

### Advance Organizer

**Where this sits.** This unit opens the work on identity: how your app checks that a person knows the password for an account.

**What you bring.**

- **Typed data access (ch05.it02):** a parameterized query sends values separately from the SQL text, inside functions with typed inputs and outputs.
- **Async (ch00.it08):** `await` pauses one function until a Promise settles, while other tasks can run.

**The problem.** Databases get copied through stolen backups, injection bugs and misplaced dumps. Assume someone will one day read your `users` table. Your storage scheme decides what they learn from it.

**Defaults used here.** Node.js 22.18 or later (which runs simple `.ts` files directly), a `pg` connection pool exported from `@/lib/db`, and `scrypt`, which is built into Node.

> [!question] Entry Prediction  
> Ana and Ben both chose the password `sunshine1`. Consider three ways to store it:
>
> - **A:** run it through SHA-256, a fast function that turns text into a fixed-size fingerprint.
> - **B:** encrypt it, with the secret key in a server environment variable.
> - **C:** give each user a random value, mix it with the password, and run a deliberately slow function.
>
> For each scheme, predict: (1) does the table show that Ana and Ben share a password? (2) What if the intruder also gets the server's environment variables?

> [!check]- Answer & Why
>
| Scheme | Shared password visible? | With server secrets too |
| --- | --- | --- |
| A | **Yes.** Same input gives the same output. | No change, since A has no secret. Guessing works with the table alone. |
| B | Not if each encryption adds fresh randomness. | **Every password is readable at once.** The key reverses the encryption. |
| C | **No.** Different random values give different outputs. | No decryption key exists. The intruder must still guess, slowly, one user at a time. |
>
> The key question is whether there is a way back, and if not, how expensive each guess is.

### Concrete-to-Abstract Model

#### Step 1: Two different transformations

**Plaintext** means the readable original, here `sunshine1`.

**Encryption** is two-way. A secret **key** scrambles the data, and a key unscrambles it. Use it when your app must read the value again.

**Hashing** is one-way. A hash function turns any input into a fixed-size output, and there is no key that reverses it. The same input always gives the same output:

```text
SHA-256("sunshine1") = 284fff3bd254b48cca05a8bfc4fad69e05cad0d086513a034a66a118829e6fa4
```

Your app never needs to read a password back. It only needs to answer "is this the same password as before?" So it hashes what the user submits and compares the two hashes.

#### Step 2: One-way does not mean unguessable

An intruder cannot reverse that hash, but does not have to. They can hash likely passwords and look for matches:

```text
guess "password"  -> 5e88...  no match
guess "123456"    -> 8d96...  no match
guess "sunshine1" -> 284f...  matches Ana's row AND Ben's row
```

This is **offline guessing**: the intruder has a copy of the table and guesses on their own hardware. Your server never sees the attempts, so it cannot block them.

#### Step 3: A per-user salt removes the shortcut

A **salt** is a random value generated separately for each password. It goes into the hash along with the password, and it is stored next to the result.

| User | Salt (shortened) | Hash of password + salt (illustrative) |
| --- | --- | --- |
| Ana | `q7Lm…` | `9c1e…` |
| Ben | `Xp20…` | `47ab…` |

The salt is **not secret**. Its job is to make each user a separate problem. A guess computed with Ana's salt says nothing about Ben. It also defeats tables of hashes computed in advance, because the intruder could not have known your salts.

#### Step 4: Slowness raises the price of every guess

SHA-256 was built to be fast. A **password hashing function** is built to be expensive, with adjustable settings. A **memory-hard** one also needs a large block of memory for each computation. This matters because graphics processors (GPUs) can run huge numbers of small calculations side by side, but far fewer that each need many megabytes.

The two standard choices here:

- **Argon2id** is the usual first choice. OWASP, a widely used web security project, gives a minimum of 19 MiB of memory, 2 iterations and 1 degree of parallelism. Node has had it built in since v24.7.0. [raw.githubusercontent.com](https://raw.githubusercontent.com/OWASP/CheatSheetSeries/master/cheatsheets/Password_Storage_Cheat_Sheet.md)[jetbrains.github.io](https://jetbrains.github.io/kotlin-wrappers/kotlin-node/node.crypto/argon2.html)
- **scrypt** is the fallback, and this unit uses it because it also runs on older Node versions. OWASP's settings are a CPU/memory cost of 2^17, block size 8 and parallelization 1. In code these are `N`, `r` and `p`. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password%5FStorage%5FCheat%5FSheet.html)

One scrypt call at these settings uses about $128 \times N \times r = 128$ MiB.

#### Step 5: See the two levers work

These are **assumed round numbers** to show the shape, not benchmarks: 1,000 users, a list of 10 million likely passwords, 10 billion SHA-256 guesses per second, and 1,000 scrypt guesses per second.

| Storage | Computations to try the whole list on everyone | Time |
| --- | --- | --- |
| SHA-256, no salt | $10^7$ | 0.001 s |
| SHA-256, salted | $10^7 \times 1000 = 10^{10}$ | 1 s |
| scrypt, no salt | $10^7$ | about 2.8 hours |
| scrypt, salted | $10^{10}$ | about 116 days |

The salt multiplies the work by the number of users. Slowness multiplies the cost of each guess. You need both.

**Boundary:** against **one chosen user**, salted scrypt takes only about 2.8 hours to try the whole list. If their password is 1,000th on the list, it takes about 1 second.

#### Step 6: The structure and the invariant

```mermaid
flowchart TD
  subgraph SIGNUP["Signup"]
    P1["password"] --> H1["slow hash"]
    S1["new random salt"] --> H1
    H1 --> ROW["stored row: settings, salt, hash"]
  end
  subgraph VERIFY["Later password check"]
    P2["submitted password"] --> H2["same slow hash"]
    ROW -->|"same salt and settings"| H2
    H2 --> C{"equal?"}
    ROW -->|"stored hash"| C
  end
```

No arrow leads from the stored row back to the password.

> **Invariant:** the server stores what is needed to *check* a password (settings, salt, hash) and nothing that can *return* it.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Schema and hashing

First, let the schema enforce rules, as in ch05.it01:

```sql
CREATE TABLE users (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email         text NOT NULL UNIQUE CHECK (email = lower(email)),
  password_hash text NOT NULL CHECK (password_hash LIKE 'scrypt$%')
);
```

The last `CHECK` catches a bug that would save a raw password. It is a safety net, not proof that the value is a real hash.

Install the guard package with `npm install server-only`, then create `lib/password.ts`:

```ts
import "server-only";
import { randomBytes, scrypt, timingSafeEqual } from "node:crypto";

const N = 2 ** 17;
const R = 8;
const P = 1;
const SALT_BYTES = 16;
const KEY_BYTES = 32; // length of the hash output

type Cost = { N: number; r: number; p: number };

function derive(password: string, salt: Buffer, cost: Cost): Promise<Buffer> {
  // Node's default memory cap (32 MiB) is too small for N = 2^17.
  const options = { ...cost, maxmem: 256 * cost.N * cost.r };
  return new Promise((resolve, reject) => {
    // normalize: the same typed characters always become the same bytes
    scrypt(password.normalize("NFC"), salt, KEY_BYTES, options, (error, key) => {
      if (error) reject(error);
      else resolve(key);
    });
  });
}

export async function hashPassword(password: string): Promise<string> {
  const salt = randomBytes(SALT_BYTES);
  const key = await derive(password, salt, { N, r: R, p: P });
  return ["scrypt", N, R, P, salt.toString("base64"), key.toString("base64")].join("$");
}
```

| Step | Why |
| --- | --- |
| `randomBytes` inside `hashPassword` | Every call gets a new, unpredictable salt. A constant salt would make equal passwords match again. |
| `scrypt`, not `scryptSync` | The slow work runs off the main JavaScript thread, so other requests keep moving. |
| Explicit `N` | Node's default is $2^{14}$, below the setting above. |
| `maxmem` | Without it, this call throws `memory limit exceeded`. |
| Settings saved in the string | You can raise the cost later and still check old rows. |
| `base64` and `$` | Base64 writes raw bytes as text, and it never produces `$`, so `$` is a safe separator. |

#### Worked Example 2: Signup

```ts
// app/signup/actions.ts
"use server";

import { z } from "zod";
import { pool } from "@/lib/db";
import { hashPassword } from "@/lib/password";

const SignupInput = z.object({
  email: z.string().trim().toLowerCase().pipe(z.email()),
  password: z.string().min(15).max(128),
});

export type SignupState =
| { status: "idle" }
| { status: "created" }
| { status: "error"; message: string };

export async function signup(
  _previous: SignupState,
  formData: FormData,
): Promise<SignupState> {
  // 1. Every argument is untrusted.
  const parsed = SignupInput.safeParse({
    email: formData.get("email"),
    password: formData.get("password"),
  });
  if (!parsed.success) {
    return { status: "error", message: "Enter a valid email and 15 to 128 characters." };
  }

  // 2. Hash before anything touches the database.
  const passwordHash = await hashPassword(parsed.data.password);

  // 3. The unique constraint decides duplicates, even under concurrency.
  const result = await pool.query(
    `INSERT INTO users (email, password_hash) VALUES ($1, $2)
     ON CONFLICT (email) DO NOTHING RETURNING id`,
    [parsed.data.email, passwordHash],
  );
  if (result.rowCount === 0) {
    return { status: "error", message: "That email cannot be registered." };
  }
  return { status: "created" };
}
```

`ON CONFLICT ... DO NOTHING` means a duplicate email inserts no row instead of raising an error. The plaintext password is never stored, returned or logged.

The 15-character minimum follows NIST, the US standards institute, which requires it when a password is the only proof of identity. NIST also calls for rejecting commonly used, expected or compromised values using a blocklist. Add that check before production; it is omitted here. [pages.nist.gov](https://pages.nist.gov/800-63-4/sp800-63b/authenticators)[centraleyes](https://www.centraleyes.com/nist-password-guidelines/)

#### Faded Step: Verification

> [!question] Fill the four blanks  
> Add this to `lib/password.ts`. `timingSafeEqual(a, b)` compares two equal-length byte buffers in **constant time**: how long it takes does not reveal where they first differ.
>
> 
>
```ts
export async function verifyPassword(password: string, stored: string): Promise<boolean> {
  const [scheme, n, r, p, salt, key] = stored.split("$");
  if (scheme !== "scrypt" || !n || !r || !p || !salt || !key) {
    throw new Error("Unrecognized password hash format");
  }
  const expected = Buffer.from(key, "base64");
  if (expected.length !== KEY_BYTES) throw new Error("Corrupt password hash");

  const actual = await derive(
    /* BLANK 1 */,
    /* BLANK 2 */,
    /* BLANK 3 */,
  );
  return /* BLANK 4 */;
}
```

> [!check]- Answer & Why
>
> 
>
```ts
  const actual = await derive(
    password,
    Buffer.from(salt, "base64"),
    { N: Number(n), r: Number(r), p: Number(p) },
  );
  return timingSafeEqual(actual, expected);
```
>
> - **Stored salt:** a new salt would produce a different hash, so even the right password would fail.
> - **Stored settings:** today's constants may differ from those used when this row was written.
> - **No decryption:** you repeat the forward computation and compare.
> - **Length check:** it rejects a damaged row loudly instead of treating it as an ordinary wrong password.

Now prove it. Save this as `lib/password.test.ts`:

```ts
import test from "node:test";
import assert from "node:assert/strict";
import { hashPassword, verifyPassword } from "./password.ts";

test("same password gives different stored strings", async () => {
  const a = await hashPassword("correct horse battery");
  const b = await hashPassword("correct horse battery");
  assert.notEqual(a, b);
});

test("only the right password verifies", async () => {
  const stored = await hashPassword("correct horse battery");
  assert.equal(await verifyPassword("correct horse battery", stored), true);
  assert.equal(await verifyPassword("Correct horse battery", stored), false);
});
```

```bash
node --conditions=react-server --test lib/password.test.ts
```

The flag lets `server-only` load in this server-side test. Without it, the import throws.

#### Misconception Repair

> [!warning] "SHA-256 is secure, so it is fine for passwords"  
> SHA-256 is one-way, but it is **fast**, and speed helps the guesser. Adding a salt helps, yet in the table above, salted SHA-256 still fell in 1 second. OWASP likewise says fast hashes such as SHA-256 are unsuitable for passwords. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password%5FStorage%5FCheat%5FSheet.html)

> [!warning] "Encrypting passwords is just as safe as hashing them"  
> Encryption is designed to be reversed. Your server needs the key to use it, so someone who breaks into the server may get the table **and** the key. Then every password is readable with no guessing, including strong ones. A slow salted hash has no such key.

#### When the model breaks

- **Weak passwords** still fall to guessing, only more slowly.
- **Reused passwords** that leaked from another site may be among the first guesses. Your hashing cannot undo that.
- **Guesses sent to your login page** are online guessing. Limit how many attempts you accept (rate limiting); slow hashing alone is not that limit.
- **A compromised running server** can read passwords as users submit them, before they are hashed.
- **Your own capacity** is finite. By default Node runs up to 4 of these calls at once, about 512 MiB in total. Check your server's memory, and time one call on it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Your salted scrypt table leaks, salts included. A teammate says, "The salts leaked, so salting was useless. And scrypt means nobody's password can be recovered." Correct both claims.

> [!check]- Answer & Why  
> **First claim:** salts are designed to work even when public. Each salt changes the hash input, so a guess must be recomputed for each user. Precomputed tables and "crack once, match everyone" stop working.
>
> **Second claim:** scrypt makes each guess expensive, not impossible. The intruder can still choose one user and try common or previously leaked passwords. A weak one may fall quickly. Tell affected users to change it, here and anywhere they reused it.

> [!question] 2. Build it unaided  
> A year later you raise `N` from $2^{17}$ to $2^{18}$. You cannot decrypt the old hashes. Without looking back, write:
>
> 1. `needsRehash(stored: string): boolean` in `lib/password.ts`.
> 2. `checkLogin(email, password)` in a server-only module. It returns `{ ok: true, userId }` or `{ ok: false }`, and upgrades an old hash when it safely can.
>
> First decide: at what moment does your server legitimately have the plaintext?

> [!check]- Answer & Why  
> The server has the plaintext when the user submits it. Upgrade only **after** it verifies.
>
> 
>
```ts
// lib/password.ts: set N = 2 ** 18, then add
export function needsRehash(stored: string): boolean {
  return !stored.startsWith(`scrypt$${N}$${R}$${P}$`);
}
```
>
> 
>
```ts
// lib/login.ts
import "server-only";
import { z } from "zod";
import { pool } from "@/lib/db";
import { hashPassword, needsRehash, verifyPassword } from "@/lib/password";

// pg returns bigint columns as strings
const UserRow = z.object({ id: z.string(), password_hash: z.string() });

export async function checkLogin(email: string, password: string) {
  const result = await pool.query(
    "SELECT id, password_hash FROM users WHERE email = $1",
    [email.trim().toLowerCase()],
  );
  const row = UserRow.optional().parse(result.rows[0]);
  if (!row || !(await verifyPassword(password, row.password_hash))) {
    return { ok: false } as const;
  }
  if (needsRehash(row.password_hash)) {
    await pool.query(
      "UPDATE users SET password_hash = $1 WHERE id = $2 AND password_hash = $3",
      [await hashPassword(password), row.id, row.password_hash],
    );
  }
  return { ok: true, userId: row.id } as const;
}
```
>
> **Why it works**
>
> - Old rows verify because their settings are read from the stored string.
> - `AND password_hash = $3` stops this upgrade from overwriting a password changed in the meantime, which would be a lost update.
> - Users who never return keep the old cost.
> - Memory per call doubles to 256 MiB, so recheck server capacity.
>
> **Remaining leak:** an unknown email returns faster than a wrong password, which can reveal which emails are registered. One mitigation is to verify against a fixed dummy hash when no row exists.

### Retention Anchors

**Core primitives**

- **Hash:** one-way. **Encryption:** reversible with a key.
- **Salt:** random, unique per password, stored openly beside the hash.
- **Slow, memory-hard hash:** Argon2id or scrypt, with settings stored alongside the result.

**Causal edges**

- Fast hash → cheap guesses → recovered passwords.
- Unique salt → no shared work across users.
- Higher cost → slower guessing **and** more load on your server.
- Correct password submitted → the chance to upgrade its hash.

**Boundary conditions**

- Slow hashing limits offline guessing. It cannot rescue weak or reused passwords.
- It does not replace limits on login attempts or protect a compromised running server.

**Recall in one line:** never recover the password; recompute with the stored salt and settings, then compare.
