## Signed Tokens (JWT) and the Revocation Trade-off

### Advance Organizer

In ch07.it03 you built **server-side sessions**: the browser holds a random opaque token, the database holds its hash and expiry, and the server looks up that row on each request.

This unit studies the other common design, where the token **carries the data itself** and the server checks it with mathematics instead of a lookup.

| Question | Server-side session | Signed token |
| --- | --- | --- |
| What is in the cookie? | A random value that means nothing by itself | Readable data plus a tamper-evident seal |
| How does the server trust it? | It finds a matching database row | It checks the seal |

The terms you need:

| Term | Plain meaning |
| --- | --- |
| **JWT** (JSON Web Token) | A standard text format for a small JSON object plus a seal |
| **Claim** | One name and value inside that object, such as `"sub": "user_17"` |
| **Secret key** | Random bytes that only your server knows |
| **Signature** | The seal, computed from the token's contents and a key |
| **base64url** | A way to re-spell bytes using URL-safe characters. **No key is involved, so anyone can reverse it** |

> [!question] Entry Prediction  
> A shop's server issues this token to a signed-in user (it is one line, broken here at the dots):
>
> 
>
```text
eyJhbGciOiJIUzI1NiJ9
.eyJwbGFuIjoiZnJlZSIsInN1YiI6InVzZXJfMTciLCJpc3MiOiJodHRwczovL3Nob3AuZXhhbXBsZSIsImF1ZCI6InNob3Atd2ViIiwiaWF0IjoxNzk4MDk5MjAwLCJleHAiOjE3OTgxMDAxMDB9
.--mc4D3fuPNnt4yVlofunTZkyumNQYVtT6VE7ki_oeE
```
>
> 1. Can someone **without** the secret key find out which user this is for?
> 2. The token lasts 15 minutes. At minute 4 someone copies it. At minute 5 the user clicks "Log out" and the server clears the cookie. At minute 6 the copy is sent to the server. Accepted or rejected?
>
> Write both answers down before continuing.

> [!check]- Answer & Why
>
> 1. **Yes.** The middle part is only base64url, which anyone can reverse.
> 2. **Accepted** by a server that only checks the token. Clearing the cookie removes one copy from one browser. Nothing in the other copy changed, and the server kept no record it could cross out.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: take the token apart

A signed JWT has three parts separated by dots: `header.payload.signature`. Decoding the first two gives:

```json
{ "alg": "HS256" }
```

```json
{
  "plan": "free",
  "sub": "user_17",
  "iss": "https://shop.example",
  "aud": "shop-web",
  "iat": 1798099200,
  "exp": 1798100100
}
```

| Claim | Meaning | Value here |
| --- | --- | --- |
| `sub` (subject) | Who the token is about | `user_17` |
| `iss` (issuer) | Who created it | the shop |
| `aud` (audience) | Who is meant to accept it | `shop-web` |
| `iat` (issued at) | Creation time, in seconds since 1 January 1970 | 24 Dec 2026, 08:00 UTC |
| `exp` (expires) | Time from which it is no longer valid | 900 seconds later |
| `plan` | The shop's own claim | `free` |

`alg` names the signing method. `HS256` uses one secret key with the SHA-256 hash function. You can think of it as a hash with a secret mixed in. (Strictly, cryptographers call this a *message authentication code*. JWT calls it a signature.)

#### Runnable experiment

This needs Node 22.18 or newer, which runs `.ts` files directly. It removes the types without checking them (type erasure).

```bash
mkdir jwt-lab && cd jwt-lab
npm init -y && npm pkg set type=module
npm install jose@6
# save the code below as jwt-lab.ts, then:
node jwt-lab.ts
```

`jose` is a widely used JWT library. `TextEncoder` turns text into raw bytes, which is the form the library wants for a key.

```ts
import { createHmac } from "node:crypto";
import { SignJWT, jwtVerify, decodeJwt, base64url, errors } from "jose";

// Demo secret only. A real one is random and never written in code.
const secret = new TextEncoder().encode("demo-only-secret-demo-only-secret!!");
const iat = 1798099200;

const token = await new SignJWT({ plan: "free" })
  .setProtectedHeader({ alg: "HS256" })
  .setSubject("user_17")
  .setIssuer("https://shop.example")
  .setAudience("shop-web")
  .setIssuedAt(iat)
  .setExpirationTime(iat + 900)
  .sign(secret);

console.log(token);
console.log("read without the secret:", decodeJwt(token));

async function check(label: string, candidate: string, secondsAfterIssue = 60) {
  try {
    await jwtVerify(candidate, secret, {
      algorithms: ["HS256"],
      issuer: "https://shop.example",
      audience: "shop-web",
      requiredClaims: ["exp", "sub"],
      currentDate: new Date((iat + secondsAfterIssue) * 1000), // pretend clock, lab only
    });
    console.log(label, "ACCEPT");
  } catch (error) {
    if (!(error instanceof errors.JOSEError)) throw error;
    console.log(label, "REJECT", error.code);
  }
}

const [header, payload, signature] = token.split(".");
const edited = base64url.encode(
  JSON.stringify({ ...decodeJwt(token), plan: "pro" }),
);

await check("genuine", token);
await check("edited ", `${header}.${edited}.${signature}`);
await check("expired", token, 901);

// What HS256 does underneath
const recomputed = createHmac("sha256", secret)
  .update(`${header}.${payload}`)
  .digest("base64url");
console.log("recomputed matches:", recomputed === signature);
```

After printing the token and its claims, the script prints:

```text
genuine ACCEPT
edited  REJECT ERR_JWS_SIGNATURE_VERIFICATION_FAILED
expired REJECT ERR_JWT_EXPIRED
recomputed matches: true
```

#### Representational: the worked trace

Here is the genuine token checked 60 seconds after issue, followed by the edited one.

| Step | Genuine token | Edited token (`plan: "pro"`) | Why this step exists |
| --- | --- | --- | --- |
| 1. Split at the dots | 3 parts | 3 parts | Separates data from seal |
| 2. Is `alg` on **my** list? | `HS256`, yes | `HS256`, yes | The server chooses the method. The incoming token must not |
| 3. Recompute the signature over `header.payload` | Matches | **Differs, so reject** | Changed text gives a different result, and producing the right one needs the key |
| 4. Check `iss`, `aud`, `exp` | All pass, 60 s < 900 s | Never reached | A genuine seal can be on a token that is old or meant for someone else |
| 5. Check the payload's shape | Passes | Never reached | A seal shows who wrote the data, not that it has the fields your code expects |

```mermaid
flowchart TD
    A["Token arrives (untrusted text)"] --> B{"alg on server's list?"}
    B -- no --> X["Reject"]
    B -- yes --> C{"Signature matches this key?"}
    C -- no --> X
    C -- yes --> D{"iss and aud as expected?"}
    D -- no --> X
    D -- yes --> E{"now before exp?"}
    E -- no --> X
    E -- yes --> F{"Payload parses against schema?"}
    F -- no --> X
    F -- yes --> G["Trusted claims"]
```

#### Abstract: the invariant rule

$$
\text{accept} = \text{algAllowed} \land \text{signatureValid} \land \text{issuerOK} \land \text{audienceOK} \land (\text{now} < \text{exp}) \land \text{shapeOK}
$$

Every input on the right is the token, the server's fixed settings, or the clock. **None of them is changed by a user logging out.**

### First-Principles Mechanism & Misconceptions

#### Signature vs encryption

A **signature** answers "was this changed, and was it made by a key holder?" **Encryption** answers "who can read this?" The usual three-part JWT is signed only. An encrypted form (called JWE, with five parts) exists, but you only get it if you ask for it.

With `HS256`, whoever can verify can also create, because both use the same secret. Methods such as `ES256` use a **key pair** instead: a private key signs, and a public key can only verify. Use a pair when the checking service should not be able to issue tokens.

#### The verifier in a Next.js app

This is the worked example to copy. `jwtVerify` checks the seal and the claims, and Zod parses the shape, just as you turned `unknown` into trusted data in ch02.it04.

```ts
// lib/session-token.ts
import "server-only";
import { jwtVerify, errors } from "jose";
import { z } from "zod";

const raw = process.env.SESSION_SECRET;
if (!raw || raw.length < 32) throw new Error("SESSION_SECRET is missing or too short");
const secret = new TextEncoder().encode(raw);

const Claims = z.object({
  sub: z.string().min(1),
  plan: z.enum(["free", "pro"]),
});

export type TokenResult =
| { ok: true; claims: z.infer<typeof Claims> }
| { ok: false; reason: "expired" | "invalid" };

export async function verifySessionToken(token: string): Promise<TokenResult> {
  try {
    const { payload } = await jwtVerify(token, secret, {
      algorithms: ["HS256"],
      issuer: "https://shop.example",
      audience: "shop-web",
      requiredClaims: ["exp", "sub"],
    });
    const parsed = Claims.safeParse(payload);
    return parsed.success
      ? { ok: true, claims: parsed.data }
      : { ok: false, reason: "invalid" };
  } catch (error) {
    if (error instanceof errors.JWTExpired) return { ok: false, reason: "expired" };
    if (error instanceof errors.JOSEError) return { ok: false, reason: "invalid" };
    throw error; // a bug or outage, not a bad token
  }
}
```

```ts
// app/api/me/route.ts
import { cookies } from "next/headers";
import { verifySessionToken } from "@/lib/session-token";

export async function GET() {
  const token = (await cookies()).get("session")?.value;
  const result = token ? await verifySessionToken(token) : null;
  if (!result?.ok) {
    return Response.json(
      { title: "Not signed in", status: 401 },
      { status: 401, headers: { "Content-Type": "application/problem+json" } },
    );
  }
  return Response.json({ userId: result.claims.sub, plan: result.claims.plan });
}
```

Three details matter:

- **`decodeJwt` is not verification.** It only reads. Never make a decision from its output.
- **Require `exp`.** Without `requiredClaims`, a correctly signed token that has no `exp` is accepted indefinitely.
- **Choose a random secret of at least 32 bytes.** jose 6 does not stop you from using a short one. This prints a suitable value: `node -e "console.log(require('node:crypto').randomBytes(32).toString('base64url'))"`

The jose documentation adds that leaving out `algorithms` accepts every algorithm that fits your key, unsigned tokens (`alg: "none"`) are always refused, and setting `issuer` or `audience` makes that claim mandatory. [raw.githubusercontent.com](https://raw.githubusercontent.com/panva/jose/v6.2.12/docs/jwt/verify/interfaces/JWTVerifyOptions.md)

#### Predict what gets caught

> [!question] Faded Example A: which tampering is caught?  
> Using `verifySessionToken`, predict **accept or reject** and name the check responsible.
>
> 1. Payload copied, then signed with a different secret.
> 2. Header changed to `{"alg":"none"}`, payload edited, signature left empty.
> 3. A token signed with the right key but with `"aud": "shop-admin"`.
> 4. An untouched, unexpired token sent by a different person who copied it.

> [!check]- Answer & Why
>
> 1. **Reject, signature.** The server recomputes with *its* key and gets a different value.
> 2. **Reject, algorithm list.** `none` is not on it, and jose never accepts unsigned tokens anyway.
> 3. **Reject, audience.** The seal is genuine, but the token was not made for this receiver.
> 4. **Accept.** No check looks at *who is sending*. A JWT like this is a **bearer token**: holding it is enough. A signature detects alteration, not theft.

> [!question] Faded Example B: fill the blanks  
> A web app signs invoice download links with `HS256`. Its issuer is `https://shop.example`. Only the service named `invoice-download` should accept them. They must expire and must name an invoice in `invoiceId`.
>
> 
>
```ts
const { payload } = await jwtVerify(token, secret, {
  algorithms: [/* 1 */],
  issuer: "https://shop.example",
  audience: /* 2 */,
  requiredClaims: [/* 3 */],
});
const Claims = z.object({ /* 4 */ });
const claims = Claims.parse(payload);
```

> [!check]- Answer & Why
>
> 1. `"HS256"`: the only method you issue.
> 2. `"invoice-download"`: this stops a session token signed with the same key from working as a download link.
> 3. `"exp"`: a link without an expiry would work indefinitely. `invoiceId` may be listed too.
> 4. `invoiceId: z.string().min(1)`: the seal does not guarantee the field exists or is a string.

#### Stateless vs stateful sessions

**Stateful** means the server keeps a record for each session and consults it. **Stateless** means it keeps none: the token and the key are enough.

| Property | Stateful (ch07.it03) | Stateless JWT |
| --- | --- | --- |
| Server read to check a session | Every request | None |
| End one session | Delete the row, effective on the next request | Cannot, until `exp` |
| User's plan changes | Visible if you read it with the session | Token shows the old value until reissued |
| What must be protected | The session table | The signing key. A leak lets others create valid tokens |

A payload is a **snapshot** from the moment of signing, much as React state is a snapshot per render.

#### Misconception 1: "It's signed, so the payload is secret"

> [!question] Predict  
> A developer puts `"homeAddress"` in a JWT and stores it in an `HttpOnly` cookie. Can the address be read?

> [!check]- Answer & Why  
> **Yes.** `HttpOnly` stops page scripts from reading the cookie, but whoever holds the cookie (the user in browser developer tools, or anyone who obtains a copy) can decode the payload.

**Refute:** your lab printed every claim using `decodeJwt`, which was never given the secret.

**Repair:** signing protects **integrity** (no undetected changes), not **confidentiality** (no unwanted reading). Put only data in the payload that the holder may read.

#### Misconception 2: "Logout immediately invalidates the token"

```mermaid
sequenceDiagram
    participant B as User's browser
    participant C as Holder of a copy
    participant S as Server (stateless)
    Note over B,S: Minute 0: token issued, exp at minute 15
    B-->>C: Token copied at minute 4
    B->>S: Minute 5: log out
    S-->>B: Set-Cookie clears the cookie
    C->>S: Minute 6: sends the copy
    S-->>C: 200, signature and exp both pass
    C->>S: Minute 16: sends the copy
    S-->>C: 401, expired
```

**Refute:** logout changed the browser's storage. It changed nothing the verifier reads.

**Repair:** a copied token remains usable for up to

$$
\text{exp} - t_{\text{logout}}
$$

In the diagram that is $15 - 5 = 10$ minutes. To shrink it, shorten the lifetime. To remove it, **add server state** and check it.

**Boundary condition:** a stateless token cannot be revoked individually before expiry. Replacing the signing key does reject old tokens, but it rejects **all** of them and signs every user out.

### Contrasting Cases

#### Three ways to carry a value

| Form | Holder can read it? | Change detected? | Verdict |
| --- | --- | --- | --- |
| base64url of JSON only (**non-example**) | Yes | No | Looks scrambled, protects nothing |
| Signed JWT | Yes | Yes | For data that may be read but not altered |
| Encrypted token | No, without the key | Yes, with the standard authenticated methods | For data the holder must not read |

None of the three stops a copied token from being sent again.

#### Choosing a session design

```mermaid
flowchart TD
    A{"Must revocation apply on the very next request?"}
    A -- yes --> S["Server-side session"]
    A -- "no, a short delay is fine" --> B{"Is a lookup on every request a real problem?"}
    B -- no --> S
    B -- yes --> H["Short-lived JWT plus server-side record for renewal"]
```

In the **renewal** design, the browser holds a short JWT and also a long-lived opaque token like the one from ch07.it03 (often called a *refresh token*). When the JWT expires, the server checks the database row before issuing a new one. Deleting the row stops renewals, so access ends within one JWT lifetime.

| Requirement | Design | Reason |
| --- | --- | --- |
| Money transfer app: "Sign out my stolen phone **now**" | Server-side session | No delay is acceptable |
| Web app asks a separate image service to do one job; that service has no database access | 60-second JWT signed with a private key | The service verifies with the public key and cannot create tokens |
| Many services, heavy traffic, a 5-minute revocation delay is agreed | 5-minute JWT plus renewal record | Most requests need no lookup, and the delay has a known limit |
| **Non-example:** 30-day JWT in a cookie with a promise of "instant sign-out everywhere" | Broken design | The promise needs state, and there is none |

For one Next.js app with one Postgres database, take the **server-side session** as your default. It is simpler to revoke, and the lookup uses an index.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> List what a server must check before trusting a JWT's claims. Then state one thing a valid signature shows and two things it does not show.

> [!check]- Answer & Why  
> Check: an allowed algorithm, the signature with your key, issuer, audience, expiry (and that `exp` exists), and the payload's shape.
>
> It shows that a key holder signed exactly these bytes. It does **not** show that they are secret, that the sender is the person they were issued to, that the session is still wanted, or that values such as `plan` are still current.

> [!question] 2. Discrimination  
> Which of these does `verifySessionToken` reject?
>
> - (a) `sub` changed to `user_1`, old signature kept.
> - (b) A genuine token copied 2 minutes after issue.
> - (c) A genuine token saying `plan: "pro"`, after the database downgraded the user.
> - (d) A genuine token, after the server's signing secret was replaced.

> [!check]- Answer & Why  
> **Rejected: (a) and (d).** In both, the signature recomputed with the current key does not match.
>
> **Accepted: (b) and (c).** The verifier asks neither who is sending nor what the database says now.

> [!question] 3. Novel transfer  
> A clinic runs one Next.js app with Postgres. Requirement A: when a manager disables a staff account, that account's **next** request must fail. Requirement B: a separate PDF service, with no database access, must accept a print job from the app for 60 seconds. Choose a design for each and justify it.

> [!check]- Answer & Why  
> **A: server-side session.** Disabling the account can delete its session rows, or the lookup can also check a "disabled" column. A stateless JWT would keep working until `exp`.
>
> **B: a signed JWT** with `exp` 60 seconds ahead, `aud` naming the PDF service, and a private/public key pair. A replay within 60 seconds is still possible, so this assumes that printing twice is tolerable. If it is not, the PDF service must record used token IDs, which is state.

> [!question] 4. Production  
> A team must keep JWTs but make single-session logout immediate. Write the table and describe what happens at sign-in, on each request, and at logout. What have they given up? (A standard claim `jti` holds a unique token ID.)

> [!check]- Answer & Why
>
> 
>
```sql
CREATE TABLE revoked_tokens (
  jti        text PRIMARY KEY,
  expires_at timestamptz NOT NULL
);
```
>
> - **Sign-in:** add `.setJti(crypto.randomUUID())` when signing.
> - **Each request:** verify first, require `jti`, then run `SELECT 1 FROM revoked_tokens WHERE jti = $1`. A returned row means reject.
> - **Logout:** insert the `jti` with the token's `exp`, using `ON CONFLICT DO NOTHING` so a repeated logout is harmless.
> - **Cleanup:** rows past `expires_at` can be deleted, because the expiry check already rejects those tokens.
>
> **Given up:** statelessness. Every request now needs a lookup. This also ends only the token whose ID you have. "Sign out everywhere" needs something per user, such as a `tokens_valid_after` time compared with `iat`.

> [!question] 5. Spiral link  
> A teammate writes `const claims = decodeJwt(token) as Claims;`. Name the two separate failures. Then say what plays the signature's role in a server-side session.

> [!check]- Answer & Why  
> **Failure 1:** nothing verified the signature or expiry, so anyone can invent claims.
>
> **Failure 2:** `as` checks nothing at runtime, so the shape is only asserted (ch02.it04). Fix both with `jwtVerify` followed by a schema parse.
>
> **Server-side session (ch07.it03):** the token is random and hard to guess, and it is trusted only if its hash matches a stored, unexpired row. The database lookup does the job the signature does here.

### Retention Anchors

**Primitives**

- A signed JWT is `header.payload.signature`. The first two are readable by anyone who holds it.
- Verify = allowed algorithm + signature + claims (`iss`, `aud`, `exp`) + shape.
- Stateful = the server consults a session record. Stateless = token and key are enough.

**Causal edges**

- Edit the payload → recomputed signature differs → reject.
- No server record → nothing to delete → a copy works until `exp`.
- Shorter lifetime → smaller exposure window → more frequent renewal.
- Add a revocation lookup → immediate logout → stateful again.

**Refuted**

- ~~Signed means secret.~~ Signing detects changes and hides nothing.
- ~~Logout kills a stateless token.~~ It removes a browser's copy, not the token's validity.
