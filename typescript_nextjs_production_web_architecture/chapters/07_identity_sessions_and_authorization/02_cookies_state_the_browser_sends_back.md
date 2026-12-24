## Cookies: State the Browser Sends Back

### Advance Organizer

**Where you are:** Chapter 7 (Identity, Sessions, and Authorization), Unit 51 of 69.

**What you already have:**

- **HTTP and the untrusted client (ch00.it09):** a client sends a request, a server sends a response, and the client can change anything it sends.
- **The browser runtime (ch00.it10):** links and forms cause requests, and JavaScript in the page can read and change what the page holds.
- **Route handlers (ch06.it01):** a `route.ts` file exports one function per HTTP method and returns a response.

**The problem:** HTTP is stateless, so the server does not remember that the last request came from someone who logged in. The browser needs to hold a small value and show it again each time.

**Terms used throughout:**

| Term | Plain meaning |
| --- | --- |
| **Header** | A `Name: value` line of extra information on a request or response |
| **Cookie** | A small `name=value` pair that a server asks the browser to keep and send back |
| **Attribute** | A rule attached to a cookie, such as who may receive it |
| **Host** | The machine name in a URL, such as `app.example.com` |
| **HTTPS** | HTTP sent over an encrypted connection |

> [!question] Entry Prediction  
> A server at `https://app.example.com` sets this cookie:
>
> `session=s_demo_123; Path=/; HttpOnly; Secure; SameSite=Lax`
>
> Commit to yes or no for each:
>
> 1. A user clicks a link on `https://news.other.net` that leads to `https://app.example.com/inbox`. Is the cookie sent?
> 2. A form on `https://news.other.net` submits a POST to `https://app.example.com/email`. Is it sent?
> 3. A form on `https://blog.example.com` submits a POST to `https://app.example.com/email`. Is it sent?
> 4. JavaScript on `https://app.example.com` reads `document.cookie`. Does it see `session`?

> [!check]- Answer & Why
>
> 1. **Yes.** `Lax` allows a cross-site request when it changes the page in the address bar and uses GET.
> 2. **No.** The request is cross-site and uses POST.
> 3. **Yes.** `blog.example.com` and `app.example.com` belong to the same *site*, so `SameSite` does not restrict the request. This surprises many people.
> 4. **No.** `HttpOnly` hides the cookie from JavaScript. The browser still sends it on requests.

---

### Concrete-to-Abstract Model

#### Concrete: two exchanges on the wire

First, the user logs in. The server's response carries a `Set-Cookie` header:

```http
HTTP/1.1 204 No Content
Set-Cookie: session=s_demo_123; Path=/; HttpOnly; Secure; SameSite=Lax
```

Later, the user opens their account page. The browser adds a `Cookie` header by itself:

```http
GET /account HTTP/1.1
Host: app.example.com
Cookie: session=s_demo_123
```

Notice two things. Your page code did not attach the cookie. Also, only `name=value` came back: `HttpOnly`, `Secure`, and the other attributes stay in the browser. The server cannot inspect a `Cookie` header to learn how the cookie was set.

`s_demo_123` is a placeholder for a **session identifier**, a value that stands for "this login". How to create and check a real one is the next unit.

#### Representational: the round trip

```mermaid
sequenceDiagram
    participant B as Browser (holds the cookie jar)
    participant S as Server app.example.com
    B->>S: POST /api/login (no Cookie header yet)
    S-->>B: 204 + Set-Cookie: session=s_demo_123, with attributes
    Note over B: Stores name, value, attributes
    B->>S: GET /account + Cookie: session=s_demo_123
    Note over S: Receives name=value only
    S-->>B: 200 page
```

The **cookie jar** is the browser's store of cookies. Because the client can change what it sends, a user can edit the jar or type any `Cookie` header by hand. Never put a trusted fact such as `role=admin` in a cookie and believe it when it returns.

#### HttpOnly and Secure: two different protections

| Attribute | Question it answers | Effect |
| --- | --- | --- |
| `HttpOnly` | Can page JavaScript read it? | No. It is absent from `document.cookie` |
| `Secure` | Can it travel unencrypted? | No. It is sent on HTTPS requests only |

Neither one implies the other. A `Secure` cookie without `HttpOnly` is readable by scripts. An `HttpOnly` cookie without `Secure` can travel over plain HTTP, where others on the network can read it.

There is one development exception: the HTTPS requirement does not apply to `Secure` cookies set by `localhost`. If such a cookie goes missing in one particular browser during local work, check that browser's handling of this exception first. [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

#### SameSite: who started the request?

An **origin** is the scheme (`http` or `https`), host, and port together. A **site** is broader. It is built on the registrable domain: a public suffix plus the one label before it. A *public suffix* is an ending under which separate owners register names, such as `com`, `co.uk`, or `github.io`. The current definition of site also includes the scheme. [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Glossary/site)

| Page making the request | Target | Same origin? | Same site? |
| --- | --- | --- | --- |
| `https://app.example.com` | `https://app.example.com` | Yes | Yes |
| `https://blog.example.com` | `https://app.example.com` | No | **Yes** |
| `http://localhost:3000` | `http://localhost:4000` | No | **Yes** (port ignored) |
| `https://alice.github.io` | `https://bob.github.io` | No | No (`github.io` is a public suffix) |
| `https://news.other.net` | `https://app.example.com` | No | No |

`SameSite` controls what happens when the request is **cross-site** (not same-site):

| Value | Same-site request | Cross-site request |
| --- | --- | --- |
| `Strict` | Sent | Never sent |
| `Lax` | Sent | Sent only on a top-level navigation using a safe method [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) |
| `None` | Sent | Sent, and `Secure` is required |

A **top-level navigation** changes the URL in the address bar. Clicking a link qualifies. Loading an image or calling `fetch()` does not. A **safe method**, such as GET, is one meant only to read.

**Always write `SameSite` yourself.** If you omit it, Chrome and Edge treat the cookie as `Lax`, while Firefox and Safari do not by default. That implied `Lax` is also looser than the written one, because it still allows a cross-site POST for two minutes after the cookie is set. [caniuse](https://caniuse.com/mdn-http_headers_set-cookie_samesite_lax_default)[developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

`None` gives permission, not a guarantee. Browsers and user settings can still block cookies in cross-site contexts, often called *third-party cookies*.

#### Scope: which hosts and paths receive it?

`Domain` decides the hosts. Here `app.example.com` sets the cookie:

| Setting | `app.example.com` | `blog.example.com` | `api.app.example.com` |
| --- | --- | --- | --- |
| No `Domain` | Sent | Not sent | Not sent |
| `Domain=example.com` | Sent | Sent | Sent |

Leaving `Domain` out gives a host-only cookie, which is the narrower choice. Writing `Domain` widens the audience to subdomains. [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

`Path=/admin` limits sending to `/admin` and paths under it, such as `/admin/users`. It does not match `/administrator`. Use it to organize, because `Path` does not protect a cookie from being read by other paths. [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

A sibling subdomain can also *set* a `Domain=example.com` cookie that reaches your app, possibly with the same name as yours. Naming your cookie with the prefix `__Host-` blocks this: the browser accepts that name only with `Secure`, `Path=/`, and no `Domain`.

#### Lifetime: how long does the jar keep it?

| You write | Result |
| --- | --- |
| `Max-Age=3600` | Kept for 3,600 seconds |
| `Expires=<date>` | Kept until that date |
| Both | `Max-Age` wins |
| Neither | Kept until the browser session ends |
| `Max-Age=0` | Deleted now |

"Session cookie" has two meanings. In this table it means a cookie with no `Max-Age` or `Expires`. In login code it means the cookie holding the session identifier, which may well have a `Max-Age`. Closing the browser is not a reliable logout, since session restore features can bring browser-session cookies back. [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

To delete or replace a cookie, use the same name, `Domain`, and `Path`. A different `Domain` or `Path` creates a second cookie and leaves the first in place.

#### Abstract: the invariant

For every request, the browser decides afresh using the cookie's stored rules.

```mermaid
flowchart TD
    A["Request about to leave the browser"] --> C{"Cookie unexpired, and host, path, Secure rules all match?"}
    C -- no --> X["NOT sent"]
    C -- yes --> F{"Script fetch to another origin without credentials include?"}
    F -- yes --> X
    F -- no --> S{"Same-site request?"}
    S -- yes --> Y["SENT"]
    S -- no --> M{"SameSite value?"}
    M -- Strict --> X
    M -- None with Secure --> T["SENT, unless the browser blocks third-party cookies"]
    M -- Lax --> L{"Top-level navigation AND safe method such as GET?"}
    L -- yes --> Y
    L -- no --> X
```

The `credentials` question applies to `fetch()`. By default it attaches cookies only to requests to its own origin. To include them on a request to another origin, you pass `credentials: "include"`. Links, forms, and images need no such option.

**Script readability is a separate question:** a page's script can read a cookie only if the cookie lacks `HttpOnly` and its host, path, and `Secure` rules match the page.

#### Run it yourself

Save this as `lab.ts` and run `node lab.ts` (Node 22.18 or later). It uses one server under two names. `localhost` and `127.0.0.1` count as different sites, so you can produce cross-site requests on your own machine.

```ts
import { createServer } from "node:http";

const cookiesToSet: string[] = [
  "sess=s_demo_123; Path=/; HttpOnly; SameSite=Lax; Max-Age=3600",
  "theme=dark; Path=/; SameSite=Lax",
  "vault=v1; Path=/; SameSite=Strict",
  "adm=a1; Path=/admin; SameSite=Lax",
];

const otherPage = `
<a href="http://localhost:4321/echo">link</a>
<form method="get" action="http://localhost:4321/echo"><button>GET form</button></form>
<form method="post" action="http://localhost:4321/echo"><button>POST form</button></form>
<img src="http://localhost:4321/echo?img" alt="">`;

const echoPage = `<p id="out"></p>
\<script\>out.textContent = "script sees: " + document.cookie\</script\>`;

createServer((req, res) => {
  if (req.url === "/favicon.ico") return res.writeHead(204).end();
  console.log(req.method, req.headers.host, req.url, "| Cookie:", req.headers.cookie ?? "(none)");
  res.setHeader("Content-Type", "text/html");
  if (req.url === "/set") {
    res.setHeader("Set-Cookie", cookiesToSet);
    return res.end('<a href="/echo">now visit /echo</a>');
  }
  res.end(req.url === "/other" ? otherPage : echoPage);
}).listen(4321, "127.0.0.1");
```

Steps:

1. Visit `http://localhost:4321/set`, then follow the link to `/echo`.
2. Visit `http://127.0.0.1:4321/other`. Loading it also requests the image.
3. Click the link, then go back and try each form.

> [!question] Predict the terminal log  
> Which of `sess`, `theme`, `vault`, and `adm` arrive for: (a) `/echo` on localhost, (b) the image, (c) the link, (d) the GET form, (e) the POST form? What does the page script see in (a)?

> [!check]- Answer & Why
>
| Request | Cookies received | Why |
| --- | --- | --- |
| (a) same-site `/echo` | `sess`, `theme`, `vault` | `adm` fails the path rule |
| (b) cross-site image | none | Not a top-level navigation |
| (c) cross-site link | `sess`, `theme` | `Lax` allows it, `Strict` does not |
| (d) cross-site GET form | `sess`, `theme` | Also a top-level GET navigation |
| (e) cross-site POST form | none | POST is not a safe method |
>
> In (a) the script sees `theme` and `vault`. `sess` is `HttpOnly`, and `adm` does not match the path. These results were checked in headless Chrome 159.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: set a login cookie in Next.js

**Goal:** after a successful login, store the session identifier so that scripts cannot read it, it travels only over HTTPS, and it survives a click from an email.

```ts
// app/api/login/route.ts
import { cookies } from "next/headers";

type SessionCookieOptions = {
  httpOnly: true;            // literal type: false will not compile
  secure: true;
  sameSite: "lax" | "strict";
  path: "/";
  maxAge: number;            // seconds, not milliseconds
};

const sessionCookie = {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 60 * 60 * 24 * 7,  // 7 days = 604800 seconds
} satisfies SessionCookieOptions;

export async function POST(): Promise<Response> {
  // Assume the password check from the hashing unit already succeeded.
  const sessionId = "s_demo_123"; // placeholder only

  const cookieStore = await cookies();
  cookieStore.set("session", sessionId, sessionCookie);

  return new Response(null, { status: 204 });
}
```

**Why each step:**

| Choice | Cause and effect |
| --- | --- |
| `satisfies` with literal types | A weakened or misspelled option becomes a compile error |
| `httpOnly: true` | Page scripts cannot copy the value |
| `secure: true` | The value is not sent over plain HTTP |
| `sameSite: "lax"` | Email and search links arrive logged in; cross-site POSTs arrive without the cookie |
| `path: "/"` | Every route receives it |
| No `domain` | Only this host receives it |
| `maxAge` | The browser drops it after 7 days |
| `await cookies()` | It is asynchronous in current Next.js |

Call `.set` in a route handler or a `'use server'` function. A Server Component can read cookies but cannot set them, because HTTP does not allow setting cookies once streaming has started. [unpkg](https://unpkg.com/next@16.4.0/dist/docs/01-app/03-api-reference/04-functions/cookies.md)

#### Reading it back

```tsx
// app/account/page.tsx
import { cookies } from "next/headers";

export default async function AccountPage() {
  const cookieStore = await cookies();
  const sessionId = cookieStore.get("session")?.value; // string | undefined

  if (sessionId === undefined) return <p>Not signed in.</p>;
  return <p>A session cookie arrived. It is not yet verified.</p>;
}
```

The type `string | undefined` forces you to handle a missing cookie. It does **not** show that a present value is genuine. Anyone can send `Cookie: session=anything`, so the server must check the value against something it trusts.

#### Faded step

> [!question] Fill the four blanks  
> A `theme` cookie must be read by a script in the page, must arrive when someone follows a link from another site, and should last 30 days. A logout handler must remove the `session` cookie.
>
> 
>
```ts
cookieStore.set("theme", "dark", {
  httpOnly: ______,
  secure: true,
  sameSite: ______,
  path: "/",
  maxAge: ______,
});

// logout
cookieStore.set("session", "", { ...sessionCookie, maxAge: ______ });
```

> [!check]- Answer & Why
>
> - `httpOnly: false`, because the script has to read it. This is acceptable since a theme is not a secret.
> - `sameSite: "lax"`, because `"strict"` would withhold it on the first page reached from another site.
> - `maxAge: 2592000` (`60 * 60 * 24 * 30`). Using milliseconds would ask for a lifetime 1,000 times too long.
> - `maxAge: 0`, which tells the browser to delete it. The same path and (absent) domain target the original cookie.
>
> Logout here removes only the browser's copy. A copy of the value taken earlier is unaffected by this header, so the server side matters too. That is the next unit.

#### Misconception 1: "HttpOnly neutralizes cross-site scripting"

**Cross-site scripting (XSS)** means an attacker's JavaScript runs inside your page.

Trace it. Such a script runs on `app.example.com`:

1. It reads `document.cookie`. The `HttpOnly` session cookie is **not there**.
2. It calls `fetch("/api/email", { method: "POST", ... })`.
3. The browser attaches the session cookie, because the request is same-origin.
4. The script reads the response.

**Repair:** `HttpOnly` stops the script from **copying** the cookie. It does not stop the script from making requests that carry it. It limits the damage, and you still have to keep hostile scripts out. [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

#### Misconception 2: "SameSite=Lax blocks every cross-site request"

`SameSite` never blocks a request. It decides whether a **cookie** goes with it. In the lab, the server received all the cross-site requests, including the POST. Under `Lax`, the link and GET form also carried cookies.

**Repair:** another site can send your user's browser to any of your GET URLs with `Lax` cookies attached. So a GET handler must never delete, pay, or change anything. `SameSite` is also not your whole defense against unwanted requests, since sibling subdomains pass it entirely.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Our session cookie is `HttpOnly` and `Secure`, so an injected script cannot act as the user." In two or three sentences, say what is right, what is wrong, and why.

> [!check]- Answer & Why  
> Right: the script cannot read the value through `document.cookie`, and `Secure` keeps it off unencrypted connections. Wrong: the script can still send requests from the page, and the browser attaches the cookie to them automatically. Reading a cookie and causing it to be sent are separate abilities. `Secure` concerns transport and has no effect on a script already running in your HTTPS page.

> [!question] 2. Review and rewrite  
> `shop.acme.com` sets the header below at login. `help.acme.com` is run by an outside vendor.
>
> `session=s_demo_123; Domain=acme.com; Path=/; SameSite=Strict`
>
> (a) Does the vendor's server receive the cookie? (b) Can scripts on the help pages read it? (c) What happens on `http://shop.acme.com`? (d) A user clicks a link to the shop from a webmail site. What do they see? (e) Write a better header, and name one cleanup step.

> [!check]- Answer & Why
>
> - (a) **Yes.** `Domain=acme.com` includes every subdomain. `Strict` does not help, because these hosts are same-site.
> - (b) **Yes.** There is no `HttpOnly`, and the domain rule matches the help pages.
> - (c) The cookie is sent unencrypted, because there is no `Secure`.
> - (d) The first page looks logged out, because `Strict` withholds the cookie on cross-site navigation.
> - (e) `session=s_demo_123; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=604800`, with no `Domain`.
>
> **Cleanup:** removing `Domain` creates a *different* cookie. Expire the old one with `session=; Domain=acme.com; Path=/; Max-Age=0`. Because the old value was already exposed to the vendor's host, the server must also stop accepting it, not merely ask the browser to forget it.

> [!question] 3. Produce a fix  
> A payment provider on another site returns the user to your app with a form POST to `/api/payment-return`. Your session cookie is `SameSite=Lax`, and the handler finds no cookie. Explain why. Then design a fix that keeps `Lax`, and write the handler's response line.

> [!check]- Answer & Why  
> **Why:** the POST is cross-site and not a safe method, so the browser leaves the `Lax` cookie out.
>
> **Fix:** do not require the session cookie in the POST handler. Redirect the browser to a GET page, and check the session there:
>
> 
>
```ts
export async function POST(request: Request): Promise<Response> {
  // The body came from outside: validate it before using it.
  return Response.redirect(new URL("/order/confirmed", request.url), 303);
}
```
>
> Status 303 tells the browser to follow with GET. That follow-up is a top-level GET navigation, so `Lax` cookies are sent. `Strict` cookies would still be withheld, which I confirmed with the lab server in Chrome. Switching the session cookie to `SameSite=None` would also deliver it, but it would expose the cookie to every kind of cross-site request just to serve one.

---

### Retention Anchors

**Core primitives**

- `Set-Cookie` (server to browser) stores; `Cookie` (browser to server) returns `name=value` only.
- `HttpOnly` controls script reading. `Secure` controls transport.
- `SameSite` controls cross-site sending. `Domain` and `Path` control destinations. `Max-Age` controls lifetime.

**Causal edges**

- Browser attaches cookies automatically → a script or page can use a cookie it cannot read.
- `Lax` allows top-level GET navigation → GET handlers must not change anything.
- Adding `Domain` → every subdomain receives the cookie.
- The client controls what it sends → a cookie that arrives still has to be verified.

**Boundary conditions**

- Same-site is broader than same-origin: sibling subdomains and different ports usually count as same-site. Public suffixes such as `github.io` are the exception for subdomains.
- `SameSite` defaults differ between browsers, so write it explicitly.
- `Secure` has a `localhost` exception.
- `SameSite=None; Secure` can still be blocked by third-party cookie restrictions.

**Default login cookie:** `HttpOnly; Secure; SameSite=Lax; Path=/`, a `Max-Age`, and no `Domain`.

**Next:** *Server-Side Sessions: Issue, Verify, Expire, Revoke* gives the placeholder `s_demo_123` real meaning on the server.
