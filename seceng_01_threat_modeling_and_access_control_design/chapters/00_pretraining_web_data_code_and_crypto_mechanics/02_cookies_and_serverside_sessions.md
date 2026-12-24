## Cookies and Server-Side Sessions

### Advance Organizer

**Where this sits.** Threat modeling means stating what must always be true in a system, then finding ways it could be made false. Here the statement is: *only someone who logged in as Mara, and has not since been cut off, gets treated as Mara.*

**Refresher.** From *Reading an HTTP Exchange over TLS*: a client sends a request (method, path, headers, optional body), a server returns a status code, headers and body, and TLS protects both while they cross the network.

**The problem.** Mara sends her password once. Her next request arrives as a separate message, and HTTP does not by itself connect it to the login. Sites commonly solve this with a **cookie**: a small named value that a server asks the browser to store and send back later.

Some terms used below:

- A **host name** is the server's name in an address, such as `app.shop.example`.
- A **subdomain** is a name under another one: `app.shop.example` sits under `shop.example`.
- A **page script** is program code that a web page runs inside your browser.

> [!question] Entry Prediction  
> Mara logs in on a shared computer. While she is away from the desk, someone copies her cookie's value using the browser's built-in inspection tools. Mara returns, deletes all cookies and goes home. The other person now sends a request carrying the copied value.
>
> Does the server answer `200 OK` (accepted) or `401 Unauthorized` (it does not accept who you are)? Commit to one, and name the step that causes it.

> [!check]- Answer & Why  
> With nothing else done on the server, the answer is **`200 OK`**. Deleting a cookie removes the *browser's copy*. The server keeps its own record, and nothing told the server to remove it. The copied value still matches that record until the record expires or is deleted.

### Concrete-to-Abstract Model

#### 1. A login, traced

**Request 1:** Mara proves who she is.

```http
POST /login HTTP/1.1
Host: shop.example
Content-Type: application/json

{"username": "mara", "password": "example-password"}
```

**Response 1:** the server issues a cookie.

```http
HTTP/1.1 200 OK
Set-Cookie: sid=q7Xm2vR9pLk4Tz8Wb3Nc6Y; Path=/; Max-Age=3600; HttpOnly; Secure; SameSite=Lax
```

Before replying, the server saved a record:

| Session ID | User | Server expiry time |
| --- | --- | --- |
| `q7Xm2vR9pLk4Tz8Wb3Nc6Y` | mara | 10:00 |

The value `q7Xm…` is a **server-side session ID**: a long, random, unguessable label. It contains no facts about Mara. The facts stay in the server's record, and the ID only points to them. A fresh ID should be issued at every login.

**Request 2:** the browser returns the cookie.

```http
GET /orders HTTP/1.1
Host: shop.example
Cookie: sid=q7Xm2vR9pLk4Tz8Wb3Nc6Y
```

The password is not sent again. The `Cookie` header also carries only the name and value. The words after the first semicolon in `Set-Cookie` are **attributes**: storage and sending instructions that the browser keeps to itself.

#### 2. The same exchange as a structure

```mermaid
sequenceDiagram
    participant P as Page script
    participant B as Browser
    participant S as Server
    participant R as Session records
    B->>S: POST /login with name and password
    S->>R: Save record linking random ID to mara
    S-->>B: 200 with Set-Cookie
    Note over B: Stores value and attributes
    B->>S: GET /orders with Cookie header
    S->>R: Is there a live record for this ID?
    R-->>S: Yes, user mara
    S-->>B: 200 with Mara's orders
    P--xB: Cannot read sid because of HttpOnly
```

A **live** record is one that exists and has not expired or been cancelled.

#### 3. What each attribute controls

| Attribute | If present | If left out |
| --- | --- | --- |
| `HttpOnly` | Page scripts cannot read the cookie | Page scripts on a covered host can read it |
| `Secure` | Sent only over TLS (`https`) | May also be sent over unprotected `http` |
| `Domain=shop.example` | Sent to `shop.example` **and all its subdomains** | Sent only to the exact host that set it |
| `Max-Age=3600` | Browser discards it after $3600$ seconds ($1$ hour) | Kept until the browser decides its browsing session has ended |
| `SameSite=...` | Limits sending when another site's page starts the request | Depends on the browser |

Three details are easy to get wrong:

- Adding `Domain` makes the cookie travel to **more** hosts. A server can name only its own host or a parent of it, never an unrelated name.
- Restoring tabs can bring back a cookie that has no `Max-Age`, so closing the browser is not a reliable ending.
- `Path=/` means "every path on the host". It stays fixed throughout this unit.

#### 4. SameSite: who started the request?

A **site** is, for now, a family of host names sharing one registered name. `shop.example` and `api.shop.example` are the same site, while `ads.example` is a different one. The next unit makes this boundary precise. All pages that start requests here use `https`.

| Value | Request started by a page on another site |
| --- | --- |
| `Strict` | Cookie is not sent |
| `Lax` | Sent only when the whole window moves to the address using a read request (`GET`), such as clicking a link |
| `None` | Allowed, but only if the cookie is also `Secure`. Browser privacy settings may still block it |

Set `SameSite` explicitly. Chrome and Edge default to Lax when it is missing, while Firefox ships that default only behind a setting and Safari does not support it. Chrome's default is also looser than a written `Lax`: a cookie set within the last two minutes is still sent on a top-level `POST` from another site. [github](https://github.com/mdn/content/pull/46556)[sitepoint](https://www.sitepoint.com/secure-cookies-samesite-reference/)

#### 5. The browser's sending decision

```mermaid
flowchart TD
    A["Browser is about to send a request"] --> B{"Cookie still unexpired?"}
    B -- No --> X["Do not attach"]
    B -- Yes --> C{"Host covered by Domain rule?"}
    C -- No --> X
    C -- Yes --> D{"Path covered?"}
    D -- No --> X
    D -- Yes --> E{"Secure cookie over plain http?"}
    E -- Yes --> X
    E -- No --> F{"SameSite allows it?"}
    F -- No --> X
    F -- Yes --> G["Attach cookie automatically"]
```

`HttpOnly` is missing from this chart on purpose. It controls **reading by scripts**, not **sending**.

#### 6. The invariant: automatic sending is not intent

A **credential** is something presented to show who is asking. A cookie used for login is an **ambient credential**: the browser attaches it automatically when its rules match, without Mara choosing to send it for that particular request.

So an arriving cookie shows that the sender holds the ID. It does **not** show that Mara meant to make this request.

Keep these rules separate:

1. **Server rule:** treat a request as Mara's only if its ID matches a live record for Mara.
2. **Browser rule:** attributes limit where the browser sends the ID and whether scripts can read it.
3. **Permission rule:** knowing the requester is Mara does not show she may view order `1002`. The server must check that separately.

Attributes are obeyed by browsers. A program that already holds the ID, such as a custom script or an automated job, can write the `Cookie` header itself and ignore every attribute.

### Worked → Faded Practice + Misconception Repair

In these exercises, requests come from typed addresses, links, forms (fill-in fields with a submit button) or images. Background requests made by page scripts have an extra rule that is outside this unit.

#### Worked example

The host `app.shop.example` sends:

```http
Set-Cookie: sid=Hd83kQm5Ws1Vn7Rt2Yp9Lc; Path=/; Secure; SameSite=Strict
```

Read the header first. `Domain` is missing, so only `app.shop.example` receives it. `HttpOnly` is missing, so scripts can read it. `Max-Age` is missing, so no fixed browser lifetime is set.

| Event | Result | Causal reason |
| --- | --- | --- |
| Mara types `https://app.shop.example/account` | **Sent** | Host matches, TLS is used, and Mara typed the address, so no other site's page started it |
| She clicks a link to `https://api.shop.example/orders` | **Not sent** | The two hosts are the same site, but this cookie belongs only to `app` |
| She types `http://app.shop.example` | **Not sent on that `http` request** | `Secure` forbids it |
| A link on `news.example` leads to `https://app.shop.example` | **Not sent** | `Strict` withholds it when another site starts the request |
| A script on an `app.shop.example` page reads `document.cookie`, the script's list of readable cookies | **Readable** | No `HttpOnly` |

The second row matters: **passing the `SameSite` check does not override the host check**. Every sending rule must pass.

#### Faded example

The host `login.shop.example` sends:

```http
Set-Cookie: sid=Bz4nP8cXq2Jf6Ha9Ku3Md5; Domain=shop.example; Path=/; Max-Age=600; HttpOnly; Secure; SameSite=Lax
```

> [!question] Complete the trace  
> Case A is done for you. For B through E, give the result and the attribute that decides it.
>
| Case | Time after login | Event | Your prediction |
| --- | --- | --- | --- |
| A | 2 min | A form on `app.shop.example` sends `POST` to `https://api.shop.example/orders` | **Sent:** `Domain` covers `api`, and both hosts are one site |
| B | 3 min | A link on `mail.example` opens `https://app.shop.example/orders` | ? |
| C | 4 min | A form on `ads.example` sends `POST` to `https://api.shop.example/orders` | ? |
| D | 5 min | A script on `app.shop.example` tries to read `sid` | ? |
| E | 11 min | Mara types `https://app.shop.example` | ? |

> [!check]- Answer & Why
>
> - **B: Sent.** `Domain` covers `app`. `Lax` permits a link click that moves the whole window using `GET`, even from another site.
> - **C: Not sent.** The starting page is on another site and the method is `POST`, so `Lax` withholds the cookie.
> - **D: Not readable.** `HttpOnly` hides it from scripts. It would not stop a script from causing the browser to make a request that carries it.
> - **E: Not sent.** $600 \div 60 = 10$ minutes, so the browser's copy has expired. The server must enforce its own expiry too, because a copied ID is unaffected by the browser's timer.

#### Misconception repair: "Deleting the cookie logs me out everywhere"

Mara deletes her browser's cookie from the first trace. Someone with a copy sends:

```http
GET /orders HTTP/1.1
Host: shop.example
Cookie: sid=q7Xm2vR9pLk4Tz8Wb3Nc6Y
```

The record is still live, so the server returns `200 OK`. It receives the same ID it issued and, in this basic design, cannot tell which person typed or copied it.

A real logout changes what the server will accept:

```http
POST /logout HTTP/1.1
Host: shop.example
Cookie: sid=q7Xm2vR9pLk4Tz8Wb3Nc6Y
```

The server **deletes or cancels the record**, then tells the browser to discard its copy:

```http
HTTP/1.1 204 No Content
Set-Cookie: sid=; Path=/; Max-Age=0; HttpOnly; Secure; SameSite=Lax
```

A replay of the old ID now gets `401 Unauthorized`. The record change ends the session. `Max-Age=0` is browser cleanup, and its `Domain` and `Path` settings must match those of the original cookie.

If Mara has already lost access to that browser, the server needs another control, such as "sign out all my sessions", which cancels every record for her account.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate says, "Our cookie has `HttpOnly`, `Secure` and `Max-Age=600`, so server-side logout is unnecessary." In two or three sentences, explain what is still missing.

> [!check]- Answer & Why  
> Those attributes govern the browser: script reading, TLS-only sending and how long the browser keeps its copy. They do not cancel the server's record, so someone holding a copied ID can use it while that record is live. Logout must cancel the record, and the server must enforce expiry independently.

> [!question] Apply it to several services  
> A company runs `portal.acme.example` (login), `billing.acme.example` (payments) and `blog.acme.example` (operated by an outside vendor). Portal sends:
>
> 
>
```http
Set-Cookie: sid=Tg6wE1rYu8Io3Pa5Sd7Fh2; Domain=acme.example; Path=/; Max-Age=2592000; Secure; SameSite=Lax
```
>
> 1. Can the blog's **server** receive the ID?
> 2. Can a script on a blog page read it?
> 3. A form on a blog page sends `POST` to billing. Is the cookie attached?
> 4. Propose changes. Portal and billing must still share the login.

> [!check]- Answer & Why
>
> 1. **Yes**, when the browser requests something from the blog. `Domain=acme.example` includes it. The vendor could then present that ID to billing using its own program. `HttpOnly` would not prevent the server from receiving it.
> 2. **Yes.** `HttpOnly` is missing and the blog host is covered.
> 3. **Yes.** Blog and billing are the same site, so `Lax` does not block it. The request can carry Mara's identity even if she never intended a payment action.
> 4. Move the vendor's blog to a separate registered name, such as `acmeblog.example`, and stop serving it under `acme.example`. Add `HttpOnly`. Shorten the lifetime from $2592000 \div 86400 = 30$ days to what the business needs, enforce expiry and cancellation on the server, and check permissions in billing for every action.
>
> Removing `Domain` alone would protect the cookie from the blog, but billing would also stop receiving it. Moving the blog preserves sharing between portal and billing. It also places blog-started requests on another site, so `Lax` withholds the cookie from the blog's `POST`. Every remaining host under `acme.example` still receives the ID and must be trusted with it.

### Retention Anchors

**Core primitives**

- **Session ID:** a random label pointing to a record held by the server.
- **`HttpOnly`:** scripts cannot read the value. **`Secure`:** send only over TLS.
- **`Domain`:** which hosts receive it. **`Max-Age`:** how long the browser keeps it. **`SameSite`:** which starting pages may cause it to be sent.
- **Ambient credential:** attached automatically, so its presence does not prove intent.

**Causal chain**

Login → server saves record → `Set-Cookie` → browser stores → sending rules pass → `Cookie` header → server finds a live record → requester identified → **permission checked separately**.

**Boundary conditions**

- Clearing the browser's copy does not cancel the server's record.
- Browser attributes do not restrain a program that already holds the ID.
- Missing `Domain` is narrower than a specified `Domain`.
- Write `SameSite` explicitly because defaults differ.

**Next:** *Origins, Sites, and Cross-Site Attacks* sharpens these browser boundaries and examines what can go wrong when credentials travel automatically.
