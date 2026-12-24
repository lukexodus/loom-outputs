## Origins, Sites, and Cross-Site Attacks

### Advance Organizer

**Refresher (ch00.it02):** the server keeps your login record, your browser keeps only a random session ID in a cookie, and the browser attaches that cookie automatically to matching requests.

That automatic attachment creates this unit's problem. **If another page can make your browser send a request, can it borrow your login?** For any hostile page, ask three separate questions:

1. **Send:** can it make the browser send the request?
2. **Ride:** will your cookie go along with it?
3. **Read:** can the hostile page see the reply?

Then ask a fourth: what if the attacker's code runs *inside your own app's page*?

This is the browser part of the threat models you will build later. A **threat model** is a reasoned account of how something that must stay true could be broken.

**Cast used throughout** (all made up):

| Address | What it is |
| --- | --- |
| `https://records.bayan.example` | A document records app that you log into |
| `https://api.bayan.example` | Its data service, which replies in JSON |
| `https://blog.bayan.example` | A staff blog where many people can post |
| `https://evil.example` | The attacker's website |

> [!question] Entry Prediction  
> You are logged in to `records.bayan.example`. Its cookie is `SameSite=None; Secure; HttpOnly`. You visit `evil.example`, which silently submits a form that shares your document 42 with the attacker. The records server sends **no** permissions for other websites to read its replies.
>
> Predict yes or no: (a) Does the request arrive? (b) Is your cookie attached? (c) Can the evil page read the reply? (d) Is the document shared?

> [!check]- Answer & Why  
> **(a) Yes. (b) Yes. (c) No. (d) Yes.**  
> Browsers have long let one website submit a form to another. `SameSite=None` lets the cookie travel. The browser hides the reply from the evil page, but by then the server has already done the work. **Blocking the read does not undo the write.**

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: watch the attack on the wire

**1. You log in.**

```http
HTTP/1.1 200 OK
Set-Cookie: session=s-7f3a9c; Secure; HttpOnly; SameSite=None
```

**2. Later, you open a page on `evil.example`.** It contains:

```html
<form action="https://records.bayan.example/documents/42/share" method="POST">
  <input type="hidden" name="with" value="attacker@evil.example">
</form>
\<script\>document.forms[0].submit()\</script\>  <!-- presses Submit by itself -->
```

**3. Your browser sends this.** (`%40` is how `@` is written in form data.)

```http
POST /documents/42/share HTTP/1.1
Host: records.bayan.example
Origin: https://evil.example
Sec-Fetch-Site: cross-site
Content-Type: application/x-www-form-urlencoded
Cookie: session=s-7f3a9c

with=attacker%40evil.example
```

The browser added the last two headers about *who asked* (`Origin`, `Sec-Fetch-Site`). A hostile web page cannot fake them. The server in this example ignores them.

```mermaid
sequenceDiagram
    participant V as Victim browser
    participant E as evil.example
    participant R as records.bayan.example
    V->>E: GET the bait page
    E-->>V: HTML with a self-submitting form
    V->>R: POST share, session cookie attached automatically
    R-->>V: 200 OK, document shared
    Note over V,E: The evil page cannot read the 200 reply
```

#### New concept 1: origin versus site

A web address has a **scheme** (`https`), a **host** (`records.bayan.example`) and a **port** (a numbered door on the host; HTTPS uses 443 unless stated otherwise).

- An **origin** is scheme + host + port. All three must match exactly.
- A **site** is scheme + **registrable domain**. The registrable domain is the part someone can register as their own, here `bayan.example`. Subdomains and ports are ignored.

| Compared with `https://records.bayan.example` | Same origin? | Same site? |
| --- | --- | --- |
| `https://records.bayan.example:443/inbox` | Yes (the path does not count) | Yes |
| `https://api.bayan.example` | No (host) | **Yes** |
| `https://blog.bayan.example` | No (host) | **Yes** |
| `https://records.bayan.example:8443` | No (port) | Yes |
| `http://records.bayan.example` | No (scheme) | No in current definitions, which include the scheme |
| `https://evil.example` | No | No |

Some endings are shared by unrelated owners. Browsers keep a **Public Suffix List** of them. Because `github.io` is on it, `alice.github.io` and `bob.github.io` are *different sites*.

```mermaid
flowchart TB
    subgraph S1["One site: https and bayan.example"]
        R["Origin: records.bayan.example"]
        A["Origin: api.bayan.example"]
        B["Origin: blog.bayan.example"]
    end
    subgraph S2["Another site: https and evil.example"]
        E["Origin: evil.example"]
    end
    E -->|"cross-site and cross-origin"| R
    B -->|"same-site but cross-origin"| R
```

#### Representational: three questions, three controls

| Question | What decides it | Compares |
| --- | --- | --- |
| **Send** | Mostly allowed. Some request shapes need permission first (CORS preflight) | Origins |
| **Ride** | Cookie `Domain`, `Secure` and `SameSite` | Destination host, and *sites* |
| **Read** | Same-origin policy, loosened by CORS | Origins |

#### Abstract: the invariant

An **invariant** is a sentence that must always be true. For our app:

> A request changes a user's data only if the server has evidence that the app's own page asked for it, **and** that this user is allowed to make that change.

The second half matters. A valid session answers "who is this?" It does not answer "may this person share document 42?" The server must check both.

---

### First-Principles Mechanism & Misconceptions

#### New concept 2: same-origin policy and CORS

**Why it exists.** One browser holds your logins for many websites. Without a barrier, any page you visit could open your inbox and read it.

The **same-origin policy (SOP)** is that barrier. Script from one origin cannot read another origin's replies or page contents. It still allows many cross-origin *sends*, such as links, images and form submissions, because the web was built on them.

**CORS** (Cross-Origin Resource Sharing) is how a server *loosens* the SOP. Its response headers tell the browser which other origins may read.

**Simple requests** go straight out. Roughly, these are `GET`, `HEAD` or `POST` with no custom headers, and with a body type that an ordinary form could produce: `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`.

**Other requests** started by script, such as `DELETE`, a JSON content type or a custom header, get a **preflight**: the browser first asks permission.

```http
OPTIONS /documents/42 HTTP/1.1
Host: api.bayan.example
Origin: https://records.bayan.example
Access-Control-Request-Method: DELETE
```

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://records.bayan.example
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: DELETE
Vary: Origin
```

If permission is missing, the real `DELETE` is never sent. `Vary: Origin` tells caches that the reply differs by requesting origin.

**Reading a reply to a request that carried cookies** needs both `Access-Control-Allow-Credentials: true` and one exact origin. The browser rejects the wildcard `*` in that case.

**The classic mistake:** the server copies whatever `Origin` arrives into `Access-Control-Allow-Origin` and also allows credentials. This gives every website permission to read.

#### Misconception 1: "CORS is our API's access control"

> [!question] Predict  
> `api.bayan.example` allows only `https://records.bayan.example` in CORS. An attacker, or an automated bot, calls the API from a terminal with a stolen session ID and types a fake `Origin` header. What stops the call?

> [!check]- Answer & Why  
> **Nothing in CORS stops it.**  
> **Refute:** SOP and CORS are rules that *browsers* apply to protect their users. A terminal tool, a server program, a build job or an AI agent making direct calls is not a browser. It can send any header and read every reply.
>
> 
>
```http
GET /documents/42 HTTP/1.1
Host: api.bayan.example
Origin: https://records.bayan.example     <- typed by the attacker
Cookie: session=s-7f3a9c                  <- stolen
```
>
> **Repair:** CORS answers "which web pages may read through a user's browser?" Access control is the server checking, on every request, who is calling and what they may do.

#### SameSite: when does the cookie ride?

| Request going to `records.bayan.example` | `Strict` | `Lax` | `None` |
| --- | --- | --- | --- |
| Started by records itself | Sent | Sent | Sent |
| Started by `blog.bayan.example` (same-site) | **Sent** | **Sent** | Sent |
| User clicks a link on `evil.example` (the whole tab moves, using `GET`) | Held back | **Sent** | Sent |
| Form `POST` from `evil.example` | Held back | Held back | Sent |
| Background script or image request from `evil.example` | Held back | Held back | Sent, unless the browser blocks third-party cookies |

**Set `SameSite` explicitly.** Chromium browsers such as Chrome and Edge treat a missing value as `Lax`, but still send a cookie set within the previous two minutes on cross-site top-level POSTs. Safari and release versions of Firefox apply no such default. Published sources disagree about Firefox, so do not rely on a default there. [sitepoint](https://www.sitepoint.com/secure-cookies-samesite-reference/)[centralcsp](https://centralcsp.com/en/docs/web-security/security-headers/cookie-security)

#### New concept 3: cross-site request forgery (CSRF)

**CSRF** is an attack where another page makes the victim's browser send a request that the server treats as the victim's own wish. It needs all of these:

1. The request changes something.
2. The credential is **ambient** (attached automatically).
3. The attacker can predict everything the request must contain.
4. The browser will actually send it *with* the credential.

Despite the name, it can also come from a **same-site** sibling such as the blog.

#### Worked example: closing the share endpoint

**Step 1. Never change data on `GET`.** *Because* `Lax` still sends the cookie when a user follows a link.

**Step 2. Tighten the cookie.**

```http
Set-Cookie: __Host-session=s-7f3a9c; Path=/; Secure; HttpOnly; SameSite=Lax
```

*Because* `Lax` holds the cookie back from the evil form. The `__Host-` name prefix makes the browser require `Secure`, `Path=/` and no `Domain`. This stops a sibling subdomain from planting a cookie of that name on records.

**Step 3. Require a CSRF token.** This is a long random secret. The server stores a copy in your session and places it in its own pages. Each changing request must send it back.

*Because* the evil page can **send** to records but cannot **read** records' pages. It cannot learn the token, so condition 3 fails.

**Step 4. Check who asked.** Require `Sec-Fetch-Site: same-origin`. If that header is absent, require `Origin` to equal `https://records.bayan.example` exactly. If both are absent, reject.

*Because* accepting `same-site` would also trust the blog. OWASP's guidance is that apps targeting only modern browsers may rely on Fetch Metadata headers together with fallback options. Using it here alongside a token is a deliberate second layer. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet)

**Result.** The same attack now produces:

```http
POST /documents/42/share HTTP/1.1
Host: records.bayan.example
Origin: https://evil.example
Sec-Fetch-Site: cross-site
                                <- no cookie, no token

HTTP/1.1 403 Forbidden
```

#### Faded example: the "JSON-only" trap

`api.bayan.example` has `POST /owner`, which transfers ownership of a document. Its cookie is `SameSite=None`. The developer says: "It takes JSON, so forms cannot attack it." The server reads the body as JSON **without checking `Content-Type`**.

The attacker's form is sent as `text/plain`, with a field name and value chosen so the body comes out as:

```http
POST /owner HTTP/1.1
Host: api.bayan.example
Origin: https://evil.example
Content-Type: text/plain
Cookie: session=s-51be02

{"document":42,"newOwner":"attacker","x":"="}
```

- **Step 1 (done for you):** `text/plain` with `POST` is a simple request, so there is no preflight.
- **Step 2 (yours):** Send, Ride, Read?
- **Step 3 (yours):** Name two server rules that each block this.

> [!question] Complete Steps 2 and 3  
> Write your answers before opening.

> [!check]- Answer & Why  
> **Step 2:** Send yes. Ride yes (`SameSite=None`, assuming the browser permits this third-party cookie). Read no. The transfer still happens.  
> **Step 3:** Any two of these:
>
> - Reject any body that is not `Content-Type: application/json`. A form cannot send that type, and cross-origin script would need a preflight.
> - Reject any `Origin` that is not on an exact list.
> - Require a CSRF token.
> - Set `SameSite=Lax`, which holds the cookie back from this cross-site `POST`.
>
> **Why the developer was wrong:** expecting JSON is not the same as *enforcing* it.

#### New concept 4: cross-site scripting (XSS)

**XSS** means attacker-supplied text is treated by the victim's browser as **code belonging to your origin**. The cause is mixing data into something the browser reads as instructions.

Someone saves this as a document comment:

```html
<img src=x onerror="alert(document.domain)">
```

The image fails to load, so the browser runs the `onerror` code. This harmless probe pops up the name of the domain it is running in.

| Server reply body | What the browser does |
| --- | --- |
| `<p><img src=x onerror="alert(document.domain)"></p>` | Creates an image and **runs the code** |
| `<p>&lt;img src=x onerror=&quot;alert(document.domain)&quot;&gt;</p>` | **Displays the characters** as text |

The second row is **escaping**: writing special characters in a form that means "show this, do not interpret it."

| Variety | Where the hostile text comes from |
| --- | --- |
| Stored | Saved by the server, then shown to later visitors |
| Reflected | Carried in a request (often a crafted link) and echoed in the reply |
| DOM-based | The page's own script inserts it unsafely, possibly with no server involvement |

(The **DOM** is the browser's live, in-memory version of the page.)

```mermaid
flowchart LR
    A["Attacker saves hostile comment"] --> B["records server puts it in a page unescaped"]
    B --> C["Victim browser runs it as records origin"]
    C --> D["Reads page data and CSRF token"]
    C --> E["Sends requests with the session cookie"]
    C --> F["Sends what it read to the attacker"]
```

#### Misconception 2: "HttpOnly makes injected script harmless"

> [!question] Predict  
> Records has stored XSS. The cookie is `__Host-`, `HttpOnly`, `Secure`, `SameSite=Strict`, and a CSRF token is required. Can the injected script share document 42?

> [!check]- Answer & Why  
> **Yes.**  
> **Refute:** the script never needs to see the cookie. The browser attaches it for the script.
>
> 
>
```http
POST /documents/42/share HTTP/1.1
Host: records.bayan.example
Origin: https://records.bayan.example   <- genuine
Sec-Fetch-Site: same-origin             <- genuine
Cookie: __Host-session=s-7f3a9c         <- attached by the browser
X-CSRF-Token: k9Qd...                   <- read from the page
```
>
> Every CSRF defense passes, because the request really does come from your origin.  
> **Repair:** `HttpOnly` stops the script *copying* the session ID for use elsewhere. It does not stop the script *using* your session while the page is open. Prevent the injection itself.

| Injected script on records **can** | It **cannot** (by this route alone) |
| --- | --- |
| Read and alter anything on records' pages | Read the value of an `HttpOnly` cookie |
| Read replies from records' own origin | Read another origin's replies without CORS permission |
| Send requests carrying your session | Freely read files on your computer |
| Show a fake login box on the real address |  |

**Watch lasting permissions.** If records has a button such as "Let ReportBot act for me," injected script can press it. The bot's access may then outlive your tab and even your session. Ask of every such grant: what can it reach, for how long, and how is it withdrawn?

**Defenses, in order:**

1. **Escape at output**, using the rules for where the text lands. Good page-building tools do this by default.
2. **In page script, insert text as text.** Use `element.textContent = comment`, not `element.innerHTML = comment`.
3. **If users must submit formatting,** clean it with a maintained HTML sanitizer, a tool that strips dangerous parts.
4. **Check link addresses.** Escaping does not defuse `href="javascript:..."`. Accept only schemes such as `https`.
5. **Add a backstop:** `Content-Security-Policy: script-src 'self'` tells the browser to refuse inline code and scripts from other origins. It limits damage but does not repair the bug.

---

### Contrasting Cases

| Case | Send | Ride | Read | Verdict |
| --- | --- | --- | --- | --- |
| **A.** Evil form `POST`s to records; `SameSite=None`, no token | Yes | Yes | No | **CSRF** |
| **B.** Script injected into the *blog* submits a form to records; `SameSite=Strict`, no token or origin check | Yes | **Yes**, same-site | No | **CSRF despite `Strict`** |
| **C.** Evil script `GET`s your documents; `SameSite=None`, API copies any `Origin` and allows credentials | Yes | Yes, if third-party cookies are permitted | **Yes** | **Data theft through bad CORS** |
| **D.** Script injected into *records* itself | Yes | Yes | Yes | **XSS** |
| **Non-example 1:** attacker calls records from a terminal with no cookie | Yes | No | Sees only a `401 Unauthorized` | Not CSRF: no victim browser, no borrowed login |
| **Non-example 2:** evil form hits an API that accepts only an `Authorization` header added by the real app's script | Yes | No ambient credential | No | Not CSRF: nothing attaches automatically |

In case B, the blog's XSS does **not** make the script part of records' origin. It can send and ride, but it cannot read records' replies unless CORS allows the blog.

---

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> The evil page can send a `POST` to records. Why can a CSRF token still stop it? Name the one bug on records' own origin that defeats the token.

> [!check]- Answer & Why  
> The request must contain a secret that appears only in records' pages and in the server's session record. The SOP stops the evil page reading those pages, so it cannot build a valid request. **XSS on records** defeats this, because the injected script runs inside the origin and can read the token. A careless CORS setting that lets the evil origin read the token page would defeat it too, but that is a configuration fault that opens the read from outside.

> [!question] 2. Discrimination  
> Classify each report and give the fix.
>
> - **(i)** Visiting a forum post changes your records email address. The forum is on another site, the endpoint is `GET /set-email?to=...`, and the post is just a link you clicked. The cookie is `Lax`.
> - **(ii)** A search page shows `No results for <your text>`, and a crafted link makes it run code.
> - **(iii)** A developer reports that a script on `evil.example` can *send* a `GET` for a public logo.

> [!check]- Answer & Why
>
> - **(i) CSRF.** `Lax` sends the cookie on a clicked top-level `GET`. Make the change a `POST` and require a token.
> - **(ii) Reflected XSS.** The request text came back as markup. Escape it at output.
> - **(iii) No flaw as described.** Loading public content across origins is normal. Nothing private is read and nothing changes.

> [!question] 3. Novel transfer: design it  
> A new system has:
>
> - `app.ilaw.example`, the web app.
> - `api.ilaw.example`, a JSON API that uses a session cookie.
> - `files.ilaw.example`, which serves user uploads, including HTML files.
> - A nightly build job that uploads reports to the API.
> - `partner.example`, whose page must read `GET /announcements`, which is public.
>
> From a blank page, write: the cookie header, the CORS headers for both readers, the rules for accepting a changing request, the fix for uploads and the job's credential.

> [!check]- Answer & Why  
> **Cookie, set by the API:**  
> `Set-Cookie: __Host-session=<random>; Path=/; Secure; HttpOnly; SameSite=Lax`  
> The app and API are same-site, so the app's credentialed requests carry it.
>
> **CORS for the app** (still needed, because the origins differ):  
> `Access-Control-Allow-Origin: https://app.ilaw.example`  
> `Access-Control-Allow-Credentials: true`  
> `Vary: Origin`  
> Preflight replies also list the allowed methods and headers, such as `Content-Type` and `X-CSRF-Token`.
>
> **CORS for the partner, on `/announcements` only:**  
> `Access-Control-Allow-Origin: *` with no credentials, because the data is public.
>
> **Changing requests:** require a valid session, `Origin` exactly `https://app.ilaw.example`, `Content-Type: application/json`, a CSRF token and a check that this user may make this change. **Trap:** `Sec-Fetch-Site: same-site` is true for the app *and* for `files`, so it cannot tell them apart.
>
> **Uploads:** `files.ilaw.example` lets uploaded HTML run as a same-site page. Move uploads to a separate registrable domain such as `ilaw-uploads.example`. Also send `Content-Disposition: attachment` (download, do not display) and `X-Content-Type-Options: nosniff` (do not guess the file type).
>
> **Build job:** it is not a browser, so CORS does nothing for or against it. Give it its own identity, not a person's cookie. Send a credential in the `Authorization` header that allows only report uploads and expires quickly. A permanent key that leaks works until someone notices and removes it.

> [!question] 4. Spiral link to server-side sessions  
> You find that stored XSS ran in Ana's browser. You delete her session record on the server. What does this fix, and what does it leave broken?

> [!check]- Answer & Why  
> **Fixes:** the old session ID stops working at once, because the server no longer recognizes it. This is the control that server-side sessions give you.  
> **Leaves broken:** the hostile comment is still stored and will run again after Ana logs in. Changes already made remain, data already sent out stays out, and separate grants such as bot access may still work. Remove the payload, fix the escaping, then review and withdraw what was done.

---

### Retention Anchors

**Primitives**

- **Origin:** scheme + host + port.
- **Site:** scheme + registrable domain.
- **SOP:** limits cross-origin reading. **CORS:** a server's permission to loosen it.
- **CSRF:** the victim's browser is made to *send* with the victim's credential.
- **XSS:** attacker text *runs* as your origin.

**Causal edges**

- Automatic cookie + predictable request → CSRF.
- Sibling subdomain → same-site → `SameSite` does not hold the cookie back.
- Cannot read the page → cannot learn the CSRF token.
- Data interpreted as code → XSS → CSRF defenses fail.
- Copied `Origin` + allowed credentials → any website can read, wherever the cookie rides.

**Refuted**

- ✗ "CORS protects the API." → It instructs browsers. The server must check every caller.
- ✗ "`HttpOnly` makes XSS harmless." → The script can use the session without seeing the ID.
- ✗ "`SameSite=Strict` ends CSRF." → Same-site siblings still ride.
- ✗ "A hidden reply means nothing happened." → The write may already be done.
