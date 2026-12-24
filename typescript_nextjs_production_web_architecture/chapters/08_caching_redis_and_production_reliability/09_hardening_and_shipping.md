## Hardening and Shipping

### Advance Organizer

**Where you are:** Chapter 8, Unit 67 of 69. You can build the app and watch it with logs. This unit is about putting it in front of real users without breaking it or exposing it.

**Refreshers:**

- **Observability (ch08.it08):** structured logs carry a request ID, and secrets and personal data are redacted.
- **XSS and CSRF (ch07.it07):** escape output, verify the origin of state-changing requests, and use a Content Security Policy (CSP) as a backstop.
- **Safe migrations (ch05.it03):** *expand* the schema, *migrate* the data, and *contract* later, so running code keeps working.
- **Server-only secrets (ch04.it07):** `NEXT_PUBLIC_` values reach the browser, and other server variables must stay on the server.

**New words:**

| Term | Plain meaning |
| --- | --- |
| Production | The live system, with real users and real data |
| Deploy | Put a new version where users reach it |
| Release | One set of changes, plus the steps that ship it |
| Header | A named line of extra information on an HTTP request or response |
| HTTPS | HTTP sent through an encrypted connection (called TLS) that also checks the server's identity |
| Instance | One running copy of your server |

**The problem solved:** your laptop proves that the code *can* work. It does not prove that the live system is configured, migrated, patched, and protected.

> [!question] Entry Prediction  
> `npm run build` finishes with no errors. Which of these can still go wrong in production?
>
> A. A page fails because a database column does not exist.  
> B. A server action fails because an environment variable is missing.  
> C. An attacker runs code on your server through a flaw in your framework version.  
> D. A browser sends a request to your site over unencrypted HTTP.
>
> Write your letters and one reason before opening.

> [!check]- Answer & Why  
> **All four can.** The build compiles your code and, by default, type-checks it. It does not prove that the production database matches your row types, that runtime variables exist, that your dependencies have no published flaws, or how browsers will connect. Each gap needs its own check.

---

### Concrete-to-Abstract Model

#### The grounded case

You run a document-request app. This release adds a **due date** to each request. The new page reads `requests.due_date`.

You deploy the code first and plan to run the migration "right after". For those few minutes, every visit to that page asks Postgres for a column that does not exist. Users see your `error.tsx` screen.

The code and the build were both fine. The **order** was wrong.

#### The release as a sequence of gates

A **gate** is a step that must succeed before the next one starts.

```mermaid
flowchart TD
    A["1. Install exact versions"] --> B["2. Audit dependencies"]
    B --> C["3. Type-check and test"]
    C --> D["4. Build"]
    D --> E["5. Migrate production database (expand only)"]
    E --> F["6. Deploy new code"]
    F --> G["7. Smoke test the live site"]
    B -. fails .-> X["Stop: old version keeps serving"]
    C -. fails .-> X
    D -. fails .-> X
    E -. fails .-> X
    G -. fails .-> R["Redeploy previous version"]
```

A **smoke test** is a short check that the live site basically works.

**The invariant (a rule that must stay true):** at every moment of a release, whatever code is running must work with the database, keys, and browsers it is talking to.

The next four parts each protect that release.

---

#### Part A: HTTPS and security headers

**Concrete first.** A **security header** is a response header that tells the browser to be stricter. You can see your headers from the terminal:

```bash
curl -I https://app.example.com
```

`-I` asks for the headers only. Here is an illustrative response after hardening, shortened:

```text
HTTP/2 200
strict-transport-security: max-age=300
content-security-policy: default-src 'self'; ... frame-ancestors 'none'
x-content-type-options: nosniff
referrer-policy: strict-origin-when-cross-origin
```

| Header | What the browser does | Failure it prevents |
| --- | --- | --- |
| `Strict-Transport-Security` (HSTS) | Uses only HTTPS for this site for `max-age` seconds | A later visit starts on plain HTTP, where someone on the network can intercept it |
| `Content-Security-Policy` | Loads and runs only allowed sources | Injected markup pulls in an attacker's script file |
| `frame-ancestors 'none'` (part of CSP) | Refuses to show your page inside another page | A hidden copy of your page receives a user's click ("clickjacking") |
| `X-Content-Type-Options: nosniff` | Trusts the declared file type | An uploaded text file is guessed to be a script |
| `Referrer-Policy` | Limits the address sent to other sites | Private paths or query values leak to a third party |

**Worked configuration** [Unverified: not run against your app]. Add this to your existing config object.

```ts
// next.config.ts
import type { NextConfig } from "next";

const isDev = process.env.NODE_ENV === "development";

const csp = [
  "default-src 'self'",                       // same site unless stated otherwise
  `script-src 'self' 'unsafe-inline'${isDev ? " 'unsafe-eval'" : ""}`,
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' blob: data:",
  "font-src 'self'",
  "object-src 'none'",                        // no old-style plugins
  "base-uri 'self'",                          // injected markup cannot move relative links
  "form-action 'self'",                       // forms submit only to this site
  "frame-ancestors 'none'",
].join("; ");

const securityHeaders = [
  { key: "Strict-Transport-Security", value: "max-age=300" },
  { key: "Content-Security-Policy", value: csp },
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
];

const nextConfig: NextConfig = {
  async headers() {
    return [{ source: "/:path*", headers: securityHeaders }]; // every path
  },
};

export default nextConfig;
```

**Why each choice:**

1. **HSTS starts at 300 seconds.** Browsers remember it. If your HTTPS setup breaks, a two-year value can lock returning users out. Raise it (for example to `63072000`, two years) after HTTPS has proved stable.
2. **HTTPS itself is not set by this file.** Your host, or a server placed in front of your app, usually holds the certificate. Configure it there to redirect HTTP to HTTPS.
3. **`'unsafe-inline'` is a real weakness.** It lets inline scripts run, including injected ones. This policy still limits where script *files* load from, but escaping remains your main XSS defense.

**Boundary: the stricter CSP costs static output.** A **nonce** is a random value made fresh for each response. Only script tags carrying that value may run. To use one, Next.js requires that pages be dynamically rendered, because static pages are built when no request or response headers exist. It also does not work with Partial Prerendering, the prerendered-shell approach you learned. You would set the header in `proxy.ts` instead of this static list. [content security policy +2](https://nextjs.org/docs/app/building-your-application/configuring/content-security-policy)

> [!question] Predict  
> Your public help page is prerendered. You add a nonce-only script policy to it but keep it static. What does a visitor see?

> [!check]- Answer & Why  
> The text appears, but the scripts are blocked, so buttons and other interactive parts do not work. The HTML was built before any request, so its script tags cannot carry this response's nonce. Either render that route per request, or give it the static policy. Choose deliberately, route by route.

---

#### Part B: Secret management and rotation

A **secret** is a value that grants power to whoever holds it. **Rotation** means replacing it with a new one.

Start with an inventory:

| Secret | Grants | Rotation method |
| --- | --- | --- |
| `DATABASE_URL` | Read and write your data | New database credential, restart, retire the old one |
| `EMAIL_API_KEY` | Send mail as you | Two keys at the provider, switch, revoke the old one |
| `CURSOR_KEY_CURRENT` | Sign pagination cursors | Accept two keys for a while (below) |

**Rules:** keep secrets out of Git and out of `NEXT_PUBLIC_`, use different values for development and production, and fail at startup if one is missing.

```ts
// src/server/config.ts
import "server-only";
import { z } from "zod";

const Env = z.object({
  DATABASE_URL: z.string().min(1),
  EMAIL_API_KEY: z.string().min(1),
  CURSOR_KEY_CURRENT: z.string().min(32),
  CURSOR_KEY_PREVIOUS: z.string().min(32).optional(), // set only during rotation
});

export const env = Env.parse(process.env);
```

Generate a new random key like this:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64url'))"
```

**The trap.** If you replace a signing key in one step, every cursor already in a user's browser becomes invalid. During a gradual deploy it is worse: old and new instances reject each other's cursors.

**Worked example.** `createHmac` makes a signature that only a holder of the key can produce. We sign with **one** key and accept a **list**.

```ts
// signature.ts
import { createHmac, timingSafeEqual } from "node:crypto";

const mac = (payload: string, key: string): Buffer =>
  createHmac("sha256", key).update(payload).digest();

export function sign(payload: string, signingKey: string): string {
  return mac(payload, signingKey).toString("base64url");
}

export function verify(
  payload: string,
  signature: string,
  acceptedKeys: readonly string[],
): boolean {
  const given = Buffer.from(signature, "base64url");
  return acceptedKeys.some((key) => {
    const expected = mac(payload, key);
    // timingSafeEqual avoids revealing, through timing, how much matched
    return given.length === expected.length && timingSafeEqual(given, expected);
  });
}
```

```ts
// rotation.test.ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { sign, verify } from "./signature.ts";

test("three-phase rotation keeps live cursors valid", () => {
  const before = sign("page=2", "old-key");

  // Phase 1: sign with old, accept old and new
  assert.equal(verify("page=2", before, ["old-key", "new-key"]), true);

  // Phase 2: sign with new, accept both
  const after = sign("page=2", "new-key");
  assert.equal(verify("page=2", after, ["old-key", "new-key"]), true);  // a phase 1 instance
  assert.equal(verify("page=2", before, ["new-key", "old-key"]), true); // a phase 2 instance

  // Phase 3: old key removed
  assert.equal(verify("page=2", before, ["new-key"]), false);
});

test("skipping phase 1 breaks requests during the rollout", () => {
  const fromNewInstance = sign("page=2", "new-key");
  assert.equal(verify("page=2", fromNewInstance, ["old-key"]), false);
});
```

Run `node --test rotation.test.ts`. [Verified: both tests passed on Node 22.24.0. The short keys are for the test only.]

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" width="100%" role="img">  
<title>Three-phase key rotation (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="260" rx="8" fill="`#ffffff`" />  
<text x="360" y="28" text-anchor="middle" font-family="sans-serif" font-size="17" font-weight="bold" fill="`#111827`">Three-phase key rotation (svg_diagram)</text>  
<rect x="20" y="50" width="200" height="135" rx="8" fill="`#eff6ff`" stroke="`#2563eb`" />  
<rect x="260" y="50" width="200" height="135" rx="8" fill="`#fefce8`" stroke="`#ca8a04`" />  
<rect x="500" y="50" width="200" height="135" rx="8" fill="`#f0fdf4`" stroke="`#16a34a`" />  
<g font-family="sans-serif" font-size="14" fill="`#111827`" text-anchor="middle">  
<text x="120" y="76" font-weight="bold">Phase 1: teach</text>  
<text x="120" y="112">signs with: OLD</text>  
<text x="120" y="142">accepts: OLD + NEW</text>  
<text x="360" y="76" font-weight="bold">Phase 2: switch</text>  
<text x="360" y="112">signs with: NEW</text>  
<text x="360" y="142">accepts: NEW + OLD</text>  
<text x="600" y="76" font-weight="bold">Phase 3: retire</text>  
<text x="600" y="112">signs with: NEW</text>  
<text x="600" y="142">accepts: NEW</text>  
<text x="360" y="215">Start phase 2 only when every instance is on phase 1.</text>  
<text x="360" y="240">Start phase 3 only when old signatures no longer need to work.</text>  
</g>  
<path d="M224 118 H254 M247 112 L255 118 L247 124 M464 118 H494 M487 112 L495 118 L487 124" stroke="`#374151`" stroke-width="2" fill="none" />  
</svg>

This is expand, migrate, contract again, applied to keys.

**Boundaries:**

- **A leaked secret gets no grace period.** Revoke it at once and accept the breakage. An overlap would leave the attacker's copy working.
- **Deleting a committed secret does not undo the leak.** It remains in Git history, so rotate it.
- **A Postgres login has one password.** Changing it rejects new connections that use the old one, while open connections stay. For a switch without interruption, use a second login with the same permissions.
- **Running processes keep old values.** Restart or redeploy them after changing a variable.

---

#### Part C: The migrate-then-deploy pipeline

A **pipeline** is the gates above written as a script, so no step depends on memory.

For the due date, the expand migration is:

```sql
ALTER TABLE requests ADD COLUMN due_date date;
```

The column allows `NULL`, so old code that inserts rows by naming its columns still works.

| Running code | Database | Result |
| --- | --- | --- |
| Old | Old | Works |
| Old | Expanded | Works (the gap during deploy) |
| New | Expanded | Works |
| New | Old | **Fails** (deploy-first mistake) |

**Worked script** [Unverified: `db:migrate`, `deploy`, and `smoke` are scripts you define for your own tools].

```bash
#!/usr/bin/env bash
# release.sh
set -euo pipefail             # stop at the first failure or unset variable

npm ci                        # install exactly what the lockfile says
npm audit --audit-level=high  # stop on known high or critical flaws
npx tsc --noEmit              # type-check
npm test                      # uses a disposable test database
npm run build
npm run db:migrate            # production database, expand only
npm run deploy
npm run smoke                 # check the live site
```

```ts
// scripts/smoke.ts
import assert from "node:assert/strict";

const base = process.env.SMOKE_URL;
assert.ok(base?.startsWith("https://"), "SMOKE_URL must start with https://");

const get = (url: string | URL) =>
  fetch(url, { redirect: "manual", signal: AbortSignal.timeout(5_000) });

const health = await get(new URL("/api/health", base));
assert.equal(health.status, 200, "health check failed");

const home = await get(base);
for (const name of [
  "strict-transport-security",
  "content-security-policy",
  "x-content-type-options",
  "referrer-policy",
]) {
  assert.ok(home.headers.has(name), `missing header: ${name}`);
}

const plain = await get(base.replace("https://", "http://"));
assert.ok([301, 308].includes(plain.status), "HTTP is not permanently redirected");

console.log("smoke test passed");
```

**Why this design:**

- **Migrate once, from one place.** If every instance migrates at startup, several can try at the same time. Also stop two release scripts from running at once.
- **Rolling back code does not roll back the database.** Because you only expanded, the previous version still works. Contract in a later release.
- **A failed smoke test needs an action.** This script stops and reports. You then redeploy the previous version.

**Boundary:** if your build reads the production database while prerendering and needs the new column, migrate **before** building. The fixed requirement is that the schema is ready before any code needs it.

---

#### Part D: Patching dependencies and frameworks

A **patch** is an update that fixes something. A security **advisory** is a public notice describing a flaw and the fixed versions.

Version numbers usually read `MAJOR.MINOR.PATCH`. In `16.5.2`, 16 is the major line, 5 adds to it, and 2 is a fix release. A small change in number can carry an urgent fix.

**Concrete case.** In December 2025, a flaw in the protocol behind React Server Components allowed remote code execution in unpatched environments: an outsider could run code on your server. It was rated CVSS 10.0, the top of the severity scale. An app that had changed nothing and passed all its tests could be exposed. [nextjs](https://nextjs.org/blog/CVE-2025-66478?inf_ver=2)[nextjs](https://nextjs.org/cve-2025-66478)

Vercel also advised that apps left online and unpatched rotate any secrets. **Patching closes the hole, but it does not take back what may already have been copied.** [vercel](https://vercel.com/react2shell)

**As of 24 December 2026:** the December 15 release fixed further issues in v16.5.2 (Active LTS) and v15.5.31 (Maintenance LTS). LTS means a line that still receives long-term support. Check the current advisories before you copy any version number. [nextjs](https://nextjs.org/blog/december-2026-security-release)

**Worked routine** for an app on 16.x:

```bash
npm ls next                          # 1. what is installed?
npm audit                            # 2. what is known to be flawed?
npm install --save-exact next@16.5.2 # 3. move to the fixed version
npm test && npm run build            # 4. did anything break?
./release.sh                         # 5. ship it (an undeployed fix protects nobody)
```

**Boundaries:**

- A clean `npm audit` means no *matching published* advisory was found. It does not mean the code has no flaws.
- Read what `npm audit fix --force` proposes before using it. It can install a major version that breaks your app.
- Run the audit on a schedule too. New flaws appear when you are not releasing.

**Spiral link:** the same December release notes that Proxy is not an authorization boundary. Your permission checks belong in the data access layer, with `proxy.ts` used only for optimistic redirects. [nextjs](https://nextjs.org/blog/december-2026-security-release)

---

### Worked -> Faded Practice + Misconception Repair

#### Worked: the due-date release checklist

A good row names an **action**, the **evidence** that it passed, and the **failure** it prevents.

| Action | Evidence | Failure predicted if skipped |
| --- | --- | --- |
| `npm ci` | Exit code 0 | Production gets different package versions from the ones tested |
| `npm audit --audit-level=high` | Exit code 0 | A publicly known flaw ships |
| Type-check and tests, including "user B cannot read user A's request" | All pass | A broken permission check exposes records |
| Check required variables | Startup validation succeeds in production | The first real request fails on a missing value |
| Add `due_date` as nullable | Migration recorded as applied | New code queries a missing column |
| Deploy after migrating | New version reports healthy | Users hit the new page before the schema is ready |
| Run smoke test | Prints `smoke test passed` | Missing headers or a dead database goes unnoticed |
| Trigger one request and find its log by request ID | Log present, secrets redacted | You cannot diagnose failures, or logs leak data |
| Write down the previous version to return to | Identifier recorded before deploy | You search for it during an outage |

**The reasoning step:** for each change, ask "What is still running, holding, or remembering the old thing?" Old instances, open browser tabs, stored cursors, and HSTS memory all count.

#### Faded: complete this release

This release does a routine rotation of the email API key and patches Next.js. There is no schema change. The provider allows two active keys.

> [!question] Fill the blanks
>
> 1. Create a second key at the provider. The old one stays active.
> 2. **(a)** ______
> 3. **(b)** Evidence that the new key is in use: ______
> 4. **(c)** ______, and only after step 3, because ______
> 5. For the patch, the checks that must pass before deploying are ______

> [!check]- Answer & Why  
> **(a)** Put the new key in the production secret store and restart or redeploy every instance. Running processes keep the value they started with.
>
> **(b)** Send a test email and confirm in the provider's records that the **new** key was used. An email arriving alone proves nothing, since the old key still works.
>
> **(c)** Revoke the old key, because an instance or background job still using it would fail once it is gone.
>
> **5.** Exact install from the lockfile, audit, type-check, tests, and build. After deploying, confirm the installed version and run the smoke test. A security update is still a code change.

#### Misconception repair

**"A successful build means the app is production-safe."**

| The build can show | The build does not show |
| --- | --- |
| Code compiles | The production schema matches your queries |
| Types are consistent (if checking is on) | External data has those types |
| Build-time rendering succeeded | Request-time pages will succeed |
|  | Permissions are correct |
|  | Headers and HTTPS work on the live address |
|  | Dependencies are free of known flaws |

**Repair:** a build is **one gate**.

**"Framework updates matter only for new features."**

The 2025 case above refutes this: the framework itself receives requests from strangers. Your own correct code cannot make up for a flaw beneath it.

**Repair:** treat security advisories as urgent work, and keep your minor version recent so the fix is a small step.

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Why does "migrate, then deploy" work for adding a nullable column, but fail for renaming a column in one step?

> [!check]- Answer & Why  
> During a release, the old code runs against the new schema. Adding a nullable column leaves every name the old code uses in place. A rename removes a name that the old code still queries, so it fails as soon as the migration finishes. Reversing the order does not help, since new code would then query a name that does not exist. Expand with a new column, keep both filled, backfill, move the reads, and contract in a later release.

> [!question] 2. Novel application  
> A teammate proposes this Friday release. Name the failure each item causes and give a fix.
>
> 1. Rename `documents.status` to `state` in one migration.
> 2. A client component gets `undefined` for the database address, so rename the variable `NEXT_PUBLIC_DATABASE_URL`.
> 3. Set HSTS to two years on a new domain whose certificate setup is untested.
> 4. A signing key was pasted into a public chat. Rotate it with the three-phase method next week.

> [!check]- Answer & Why
>
> 1. Old instances query `status` and fail. Use expand, migrate, contract.
> 2. The database password is compiled into browser code for anyone to read. Keep the query in server code and send the client only the data it needs. If this was ever built and served, rotate the credential.
> 3. Browsers that visit remember "HTTPS only". If the certificate fails, they are locked out. Start small, verify, then raise it.
> 4. Anyone who saw the key can use it until it is removed. Replace it now, remove the old key from the accepted list immediately, and accept that existing cursors must be requested again. Then check logs for misuse.

> [!question] 3. Unassisted production  
> For your own app, without looking at the examples:
>
> 1. Write `RELEASE.md` with at least eight rows: action, evidence, failure prevented.
> 2. Write `release.sh` and a smoke test.
> 3. Deploy a first version, then release one small schema change.
> 4. Prove one gate works: add a deliberately failing test and confirm nothing deploys. Then remove it.

> [!check]- Answer & Why  
> You pass when all of these are true:
>
> - **Stops on failure:** the failing test ended the script before migration and deploy. A gate you have never seen fail is unproven.
> - **Order is safe:** the schema is ready before new code needs it, and nothing is contracted in the same release.
> - **Live evidence:** the smoke test ran against the real HTTPS address, not `localhost`.
> - **Secrets:** none appear in Git, browser code, or logs, and each has a written rotation method.
> - **Patching:** an audit is a gate and also has a schedule.
> - **Recovery:** the previous version is recorded and you know how to redeploy it.
> - **Predictions:** each row names a specific failure. "For safety" does not count.

---

### Retention Anchors

**Core primitives**

- **HTTPS and headers:** instructions that make the browser stricter.
- **Rotation:** accept the new value, switch to it, retire the old one.
- **Pipeline:** ordered gates that stop on failure.
- **Patching:** find, update, test, and **deploy**.

**Causal edges**

- Deploy before migrate → new code queries a missing column.
- One-step key swap → live signatures are rejected.
- Unpatched framework → correct app code can still be exposed.
- Leaked secret → remains usable until revoked.
- Green build → says nothing about the live configuration.

**Boundary conditions**

- A nonce CSP requires per-request rendering.
- HSTS is remembered by the browser, so raise it gradually.
- Overlap keys for routine rotation, never for a leaked key.
- Code rollback leaves the database unchanged.
- A clean audit covers only what has been published.

**One question to carry into any release:** *What fails if this step is skipped, and how would I see it?*
