## Browser-Mediated Threats: XSS and CSRF Defenses

*Assumed versions: Next.js 16.1.7 or later (App Router, `proxy.ts`) and React 19.*

### Advance Organizer

You can now issue session cookies and check who may touch which object. This unit covers two attacks that get past those checks by **using the victim's own browser**. The server sees a real session, so it says yes.

| Threat | Plain meaning | What goes wrong |
| --- | --- | --- |
| **XSS** (cross-site scripting) | Attacker's text runs as *code* inside your page | It acts as the logged-in user |
| **CSRF** (cross-site request forgery) | Another page makes the browser send a request to your app | The browser attaches the user's cookie for it |

Refreshers on what this builds on:

- **Cookies:** the browser stores what `Set-Cookie` sends and attaches it automatically to later matching requests.
- **Elements:** JSX produces plain objects that describe UI, which React then turns into HTML or page nodes.
- **Server Actions:** each one is a public POST endpoint, so anyone can try to call it with any arguments.

Two terms you need now:

- An **origin** is scheme + host + port, such as `https://app.example.com` (port 443 implied).
- A **site** is broader: the scheme plus the domain you register, such as `https` + `example.com`. So `app.example.com` and `blog.example.com` are **different origins but the same site**.

> [!question] Entry Prediction  
> Your app runs at `app.example.com`. Its session cookie is `HttpOnly; Secure; SameSite=Lax`. The route handler `POST /api/email` reads the session, then changes that user's email from a JSON body. You added no CORS headers.
>
> An attacker controls a page at `blog.example.com`. A logged-in user visits it, and its script sends a POST to your handler. **Does the email change?** Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **Yes, it can.** `blog` and `app` are the same *site*, so `SameSite=Lax` lets the cookie go along. The attacker shapes the request so the browser sends it without asking your server first. The missing CORS headers only stop the attacker's script from *reading* the reply. The write has already happened.

### Intuition to Formalism (Concreteness Fading)

#### Worked Example 1: one string, two renders

Run this yourself after `npm install react react-dom`.

```js
// escape-demo.mjs   →   node escape-demo.mjs
import { createElement as h } from "react";
import { renderToStaticMarkup } from "react-dom/server";

const comment = `<img src=x onerror="alert('ran')">`; // typed by a user

console.log(renderToStaticMarkup(h("p", null, comment)));
console.log(renderToStaticMarkup(
  h("p", { dangerouslySetInnerHTML: { __html: comment } })
));
```

Output:

```html
<p>&lt;img src=x onerror=&quot;alert(&#x27;ran&#x27;)&quot;&gt;</p>
<p><img src=x onerror="alert('ran')"></p>
```

1. **Line 1 is escaped.** *Escaping* means replacing characters that have special meaning with harmless codes. `&lt;` tells the HTML parser to *show* a `<`, not to start a tag.
2. **Line 2 is raw.** The parser sees a real `<img>`. Loading `x` fails, so the `onerror` code runs.
3. **The string was identical.** Only the destination differed.

A **sink** is a place where a string can be treated as more than plain text.

| Sink | What the browser does with the string | Defense |
| --- | --- | --- |
| `{value}` in JSX (not a dangerous sink) | Shows it as text | Built in |
| `dangerouslySetInnerHTML`, `element.innerHTML` | Parses it as HTML | Sanitize |
| `href` and other URL attributes | Follows it as an address | Allow only known schemes |
| `eval`, `new Function` | Runs it as code | Never pass user data |

To **sanitize** is to rebuild HTML keeping only tags and attributes on an approved list.

#### Worked Example 2: a profile with three untrusted fields

A profile has a `name`, a `website` link, and a `bioHtml` with bold text. Each lands in a different place, so each needs a different treatment.

```ts
// lib/safe.ts
// npm install sanitize-html && npm install -D @types/sanitize-html
import sanitizeHtml from "sanitize-html";

export type SafeUrl = string & { readonly __brand: "SafeUrl" };
export type SafeHtml = string & { readonly __brand: "SafeHtml" };

export function parseWebUrl(raw: string): SafeUrl | null {
  try {
    const url = new URL(raw); // parses the way browsers do
    const ok = url.protocol === "https:" || url.protocol === "http:";
    return ok ? (url.href as SafeUrl) : null;
  } catch {
    return null; // not a complete URL
  }
}

export function toSafeHtml(dirty: string): SafeHtml {
  return sanitizeHtml(dirty, {
    allowedTags: ["p", "strong", "em", "a"],
    allowedAttributes: { a: ["href"] },
    allowedSchemes: ["http", "https"],
    allowProtocolRelative: false,
  }) as SafeHtml;
}
```

```tsx
// app/users/[id]/page.tsx
import { notFound } from "next/navigation";
import { parseWebUrl, toSafeHtml, type SafeHtml } from "@/lib/safe";
import { getProfile } from "@/lib/profiles"; // returns a DTO

function RichText({ html }: { html: SafeHtml }) {
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const profile = await getProfile((await params).id);
  if (!profile) notFound();
  const website = parseWebUrl(profile.website);

  return (
    <main>
      <h1>{profile.name}</h1>
      {website && <a href={website}>Website</a>}
      <RichText html={toSafeHtml(profile.bioHtml)} />
    </main>
  );
}
```

Why each step:

1. **`name` needs nothing extra.** `{profile.name}` is escaped.
2. **`website` needs a scheme list.** A scheme is the part before the colon. A `javascript:` address runs code when clicked. React 19 blocks `javascript:` URLs, but your own allow-list states what *is* acceptable and rejects everything else. [bun](https://bun.com/docs/lint/rules/react/jsx-no-script-url.md)
3. **`bioHtml` needs a sanitizer.** Escaping would display the tags as text. Use a maintained library, not your own regular expression.
4. **The brand makes skipping step 3 a type error** at `RichText`. It guards only that component: raw `dangerouslySetInnerHTML` still accepts any string, so keep it in as few files as you can.

#### The second threat: a forged request

```mermaid
sequenceDiagram
    participant U as Victim's browser
    participant A as blog.example.com (attacker page)
    participant S as app.example.com (your app)
    U->>S: Log in
    S-->>U: Set-Cookie session
    U->>A: Visit a page
    A-->>U: Page containing a script
    U->>S: POST /api/email plus session cookie (added by browser)
    Note over S: Cookie is valid, so the user looks authorized
    S-->>U: Success, and the script cannot read this reply
```

The attacker never sees the cookie. They only need the browser to **send** it. The script on their page is short:

```js
// Runs on https://blog.example.com
fetch("https://app.example.com/api/email", {
  method: "POST",
  credentials: "include",                    // attach cookies
  headers: { "Content-Type": "text/plain" }, // avoids a permission check
  body: JSON.stringify({ email: "attacker@evil.test" }),
});
```

`request.json()` parses the body even though it is labelled `text/plain`.

#### Worked Example 3: close the hole

Browsers add an `Origin` header to POST requests, naming the origin that sent them. Page JavaScript cannot fake it. **Verifying the origin** means comparing that header with your own, exactly.

```ts
// lib/same-origin.ts
export function isSameOrigin(request: Request, appOrigin: string): boolean {
  return request.headers.get("origin") === appOrigin;
}
```

```ts
// app/api/email/route.ts
import { z } from "zod";
import { env } from "@/lib/env"; // validated at startup
import { isSameOrigin } from "@/lib/same-origin";
import { getSession } from "@/lib/session";
import { updateEmail } from "@/lib/users";

const Body = z.object({ email: z.email() });
const problem = (status: number, title: string) =>
  Response.json({ title, status }, {
    status,
    headers: { "Content-Type": "application/problem+json" },
  });

export async function POST(request: Request) {
  if (!isSameOrigin(request, env.APP_ORIGIN)) return problem(403, "Cross-origin request");

  const session = await getSession();
  if (!session) return problem(401, "Not signed in");

  const body = Body.safeParse(await request.json().catch(() => null));
  if (!body.success) return problem(400, "Invalid body");

  await updateEmail(session.userId, body.data.email);
  return new Response(null, { status: 204 });
}
```

1. **Origin first:** reject forged requests before any work.
2. **Compare with configuration** (`APP_ORIGIN=https://app.example.com`), not with anything the caller supplies.
3. **Missing header means reject.** This is the safe default for a browser-only, cookie-authenticated write.
4. **Session and parsing still follow.** An origin check is not authorization or validation.

Prove the rule with a test:

```ts
// same-origin.test.ts   →   node --test same-origin.test.ts
// (Node 22.18+ runs TypeScript directly)
import { test } from "node:test";
import assert from "node:assert/strict";
import { isSameOrigin } from "./lib/same-origin.ts";

const APP = "https://app.example.com";
const req = (origin?: string) =>
  new Request(APP, { method: "POST", headers: origin ? { origin } : {} });

test("only the exact app origin passes", () => {
  assert.equal(isSameOrigin(req(APP), APP), true);
  for (const bad of ["https://blog.example.com", "https://app.example.com.evil.test",
                     "http://app.example.com", "null", undefined]) {
    assert.equal(isSameOrigin(req(bad), APP), false, String(bad));
  }
});
```

#### The abstract rules

1. **Untrusted data must reach the page as data.** Before it enters a sink, pass it through a defense built for that sink.
2. **A cookie-authenticated write must show it came from an origin you trust.**
3. **A Content Security Policy limits damage when rule 1 fails.** It does not replace rule 1.

Classify every path like this:

```mermaid
flowchart TD
    P["A path in your app"] --> K{"Render or request?"}
    K -->|"Render untrusted data"| R{"Where does it land?"}
    R -->|"JSX text"| R1["Built-in escaping"]
    R -->|"Raw HTML"| R2["Sanitize"]
    R -->|"URL attribute"| R3["Scheme allow-list"]
    K -->|"Request that changes data"| Q{"How is the caller proven?"}
    Q -->|"Cookie, via Server Action"| Q1["Built-in origin check"]
    Q -->|"Cookie, via your route handler"| Q2["Add your own origin check"]
    Q -->|"Signature, such as a webhook"| Q3["Verify the signature"]
```

### First-Principles Mechanism & Misconceptions

#### Why XSS happens

The HTML parser receives one stream of characters. It cannot know which ones you wrote and which a user typed. Escaping removes the confusion *before* parsing. In the browser, React goes further and creates text nodes directly, so the string is never parsed as HTML.

Injected script runs **with your page's origin**. It can read the page, click buttons, and send requests that carry cookies. `HttpOnly` stops it from *reading* the session cookie, not from *using* it. Its requests also pass your origin check. **XSS defeats your CSRF defenses.**

One subtlety: a `\<script\>` added later through `innerHTML` does not run, but an `onerror` attribute does. In server-rendered HTML, both run. Blocking only `\<script\>` is therefore useless.

#### Why CSRF happens

Cookies are attached based on **where the request is going**, not who asked for it. `SameSite=Lax` narrows this by withholding the cookie from cross-*site* POSTs, but:

- sibling subdomains are same-site, as in your prediction;
- `Lax` still sends cookies when the user follows a link, so a GET must never change data.

#### What Server Actions do for you

Server Actions accept only POST, and Next.js compares the host in `Origin` with `x-forwarded-host`, or `Host` if that is absent, and rejects a mismatch unless you listed it in `allowedOrigins`. Limits of this protection: [nextjs](https://nextjs.org/docs/app/guides/data-security)[nextjs](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions)

- A request with no `Origin` header skips the comparison. [nextjs](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions)
- Versions from 16.0.1 up to, but not including, 16.1.7 wrongly treated `Origin: null` as missing. `null` is what a sandboxed frame sends. Upgrade. [incibe](https://www.incibe.es/en/incibe-cert/early-warning/vulnerabilities/cve-2026-27978)
- Every entry in `allowedOrigins` is trust you are granting. Keep the list narrow.
- It says nothing about whether this user may perform this action.

Route handlers you write have no built-in CSRF protection. [github](https://github.com/vercel/next.js/discussions/101245)

#### Content Security Policy as a backstop

A **Content Security Policy (CSP)** is a response header telling the browser which scripts and other resources it may load or run. A **nonce** is a random, one-time value. Only scripts carrying this response's nonce are trusted, along with scripts those trusted ones load (`'strict-dynamic'`).

```ts
// proxy.ts  (merge with your redirect logic if you already have this file)
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const dev = process.env.NODE_ENV === "development";
  const csp = [
    "default-src 'self'",
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${dev ? " 'unsafe-eval'" : ""}`,
    `style-src 'self' ${dev ? "'unsafe-inline'" : `'nonce-${nonce}'`}`,
    "object-src 'none'",
    "base-uri 'self'",
    "form-action 'self'",
    "frame-ancestors 'none'",
  ].join("; ");

  const headers = new Headers(request.headers);
  headers.set("x-nonce", nonce);
  headers.set("Content-Security-Policy", csp); // Next.js reads the nonce here

  const response = NextResponse.next({ request: { headers } });
  response.headers.set("Content-Security-Policy", csp); // browser enforces this
  return response;
}
```

Suppose your sanitizer is forgotten and the `<img onerror>` string is injected. This policy **blocks the handler**, because inline handlers cannot carry a nonce. The unwanted `<img>` is still in the page.

#### CSP boundary conditions

- **Nonces need request-time rendering.** A fresh nonce cannot be placed into pages built ahead of time. Calling `await connection()` (from `next/server`) in a page opts it in. This costs server work. [nextjs](https://nextjs.org/docs/app/guides/content-security-policy)
- **`'unsafe-inline'` in `script-src`** (without a nonce) lets the injected handler run. Such a policy is a weak XSS backstop.
- **Inline `style={{...}}` attributes** in server HTML are blocked by the strict `style-src` above. Use CSS classes, or loosen styles deliberately.
- **Roll out safely** with the `Content-Security-Policy-Report-Only` header, which reports violations without blocking.

#### Misconception 1: "React makes XSS impossible"

> [!question] Predict  
> A teammate renders Markdown converted to HTML with `dangerouslySetInnerHTML`, and says "React escapes everything." Is the page safe?

> [!check]- Answer & Why  
> **Refute:** this prop exists to *turn escaping off*. Worked Example 1 showed the raw tag coming through. React also cannot protect `innerHTML` you set yourself through a ref.
>
> **Repair:** React escapes JSX text and attribute values. It does not make HTML safe. Sanitize the converter's *output* before it reaches the sink.

#### Misconception 2: "CORS by itself prevents CSRF"

**CORS** (cross-origin resource sharing) is how a server lets a script from another origin *read* its responses. For some requests the browser first sends a **preflight**, an `OPTIONS` request asking permission.

> [!question] Predict  
> Your handler sends no CORS headers. A cross-origin page POSTs to it with `Content-Type: text/plain`. Does your handler run?

> [!check]- Answer & Why  
> **Refute:** yes. This is a "simple" request, the kind an HTML form could already send, so there is no preflight. The browser delivers it and only hides the reply from the script.
>
> A cross-origin `application/json` POST *would* be preflighted and stopped, but the attacker picks the content type, not you.
>
> **Repair:** CORS controls who may read, plus which non-simple requests may be sent. Protect writes with an origin check on the server.

### Contrasting Cases

#### Rendering

| Code | Safe? | Deciding feature |
| --- | --- | --- |
| `<p>{comment}</p>` | Yes | Escaped text |
| `<input defaultValue={comment} />` | Yes | Escaped attribute, not a URL |
| `<div dangerouslySetInnerHTML={{ __html: comment }} />` | **No** | Parsed as HTML |
| `<a href={userUrl}>` | **Incomplete** | No list of allowed schemes |
| `<RichText html={toSafeHtml(comment)} />` | Yes, within the sanitizer's rules | Rebuilt from an allow-list |

#### Requests

| Path | Origin check to add? | Why |
| --- | --- | --- |
| Server Action using the session cookie | No, built in | Still authorize inside it |
| Your `DELETE` handler using the cookie | **Yes** | No automatic check. Preflight helps, but keep one clear server rule |
| Payment webhook with a signed body | No (non-example) | No cookie to abuse. Verify the signature |
| API reading a token your code puts in an `Authorization` header | No (non-example) | The browser does not attach it automatically |
| `GET /api/logout` that ends the session | Fix the method | Make it a POST, then check origin |

#### Faded Example 1: choose the comparison

> [!question] Complete the check  
> A teammate wrote this. Name an origin that wrongly passes, then write the fix.
>
> 
>
```ts
const origin = request.headers.get("origin") ?? "";
return origin.startsWith(env.APP_ORIGIN);
```

> [!check]- Answer & Why  
> `https://app.example.com.evil.test` starts with your origin but belongs to someone else. Use `return origin === env.APP_ORIGIN;`. An origin is an identity, so partial matches have no meaning.

#### Faded Example 2: finish the link

> [!question] Fill the blank  
> `javascript:` is blocked by React, but you want only web links, with plain text as the fallback.
>
> 
>
```tsx
function Website({ raw }: { raw: string }) {
  const url = ________;
  return url ? <a href={url}>Visit</a> : <span>{raw}</span>;
}
```

> [!check]- Answer & Why  
> `parseWebUrl(raw)`. It parses first and then checks the protocol, so capital letters or leading spaces do not slip past as they could with a text comparison. The fallback is safe because `{raw}` is escaped.

### Exit Check (Unassisted Production)

Write your answers before opening any key.

> [!question] 1. Mechanism recall  
> Your ownership check is correct: users can change only their own records. Why can CSRF still cause harm?

> [!check]- Answer & Why  
> The forged request carries the victim's own cookie, so the server correctly identifies the victim, who does own the record. Authorization answers "may this user do it?" The origin check answers "did a page I trust send it?" You need both.

> [!question] 2. Discrimination: audit four paths  
> State the missing defense, if any.
>
> - (a) A Server Action that deletes a post by ID and checks only that the user is signed in.
> - (b) A cookie-authenticated `PATCH` handler with Zod validation and ownership checks.
> - (c) A search page showing `<h1>Results for {query}</h1>`.
> - (d) A webhook handler that parses its body with Zod but checks no signature.

> [!check]- Answer & Why
>
> - (a) Object-level authorization. CSRF is covered, but any signed-in user can delete any post.
> - (b) An origin check. Validation checks the shape of data, not who sent it.
> - (c) Nothing for XSS. The query is escaped JSX text.
> - (d) Signature verification. Valid shape does not prove the sender. An origin check would be the wrong tool.

> [!question] 3. Novel transfer  
> A product page embeds data for search engines. `product.name` comes from a seller. Find the hole and fix it.
>
> 
>
```tsx
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify(product) }}
/>
```

> [!check]- Answer & Why  
> `JSON.stringify` makes valid JSON, not safe HTML. A name containing `\</script\>` ends the block early, and whatever follows is parsed as HTML. Fix:
>
> 
>
```ts
JSON.stringify(product).replace(/</g, "\\u003c")
```
>
> JSON reads `\u003c` as `<`, so the data is unchanged, but the HTML parser never sees a tag. An HTML sanitizer would be the wrong tool, because the destination is JSON inside a script element.

> [!question] 4. Spiral link: cookies and the browser  
> A teammate says: "Our cookie is `HttpOnly` and `SameSite=Lax`, so XSS and CSRF are handled." Correct both claims. Also explain why blocking JavaScript requests alone would not stop CSRF.

> [!check]- Answer & Why  
> `HttpOnly` prevents script from reading the cookie, but injected script can still send requests that use it. `Lax` blocks cookies on cross-site POSTs, but not on same-site requests from a sibling subdomain, or on link-style GET navigation.
>
> Also, submitting an HTML form is itself a browser default action that sends an HTTP request, including to another origin. CSRF does not depend on `fetch`.

**Ready to move on when** you can classify every render and write path in a small app, and name the missing defense, without the flowchart.

### Retention Anchors

**Primitives**

- Sink: where a string can become markup, an address to follow, or code.
- Escape to show text. Sanitize to allow some HTML. Allow-list schemes for URLs.
- Origin is narrower than site.
- CSP with nonces is the second line of defense.

**Causal edges**

- Untrusted string → parsed as HTML → runs at your origin → acts as the user.
- Automatic cookies + no origin check → another page's request is accepted as the user's.
- XSS present → origin checks and `SameSite` no longer protect.
- Server Action → origin check built in. Your route handler → you write it.

**Refuted misconceptions**

- "React makes XSS impossible." It escapes JSX values. Raw HTML sinks remain yours.
- "CORS prevents CSRF." A simple request still runs on your server.
