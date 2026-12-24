## The Authorization Code Flow, Request by Request

### Advance Organizer

**Position:** Chapter 4, OAuth 2.1 and OpenID Connect from the Wire. You know the four roles (resource owner, client application, authorization server, resource server). This unit shows the messages they exchange and who can see each one.

**Refreshers**

- **Scopes and consent (ch04.it02):** a scope names one slice of access, and the stored grant records that a user allowed a particular client those scopes.
- **Origins and sites (ch00.it03):** a cross-site top-level `GET` navigation carries `SameSite=Lax` cookies but not `SameSite=Strict` cookies.

**Problem solved:** an application needs access to a user's data without receiving the user's password, and without its access token passing through the browser.

**Scope of this unit:** a person at a browser, and a client application with its own server that can keep a secret.

> **Not deployable as shown.** The traces omit parameters that later units add, including PKCE (ch04.it04), which OAuth 2.1 requires. OAuth 2.1 is also still an IETF Internet-Draft (revision -17 checked; later revisions may differ). [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)

> [!question] Entry Prediction  
> Dana clicks **Connect accounting** in the app Ledgerly, signs in at her accounting service, approves access, and returns to Ledgerly, which then shows her invoices.
>
> Which of these pass through Dana's browser? Commit to yes or no for each.
>
> 1. Her accounting password
> 2. A temporary code from the authorization server
> 3. The access token Ledgerly uses to read invoices
> 4. Ledgerly's own secret for identifying itself

> [!check]- Answer & Why
>
> 1. **Yes.** She types it into the browser, which sends it to the authorization server only. Ledgerly never receives it.
> 2. **Yes.** The browser is how the authorization server gets this code to Ledgerly.
> 3. **No.** Ledgerly's server receives it directly from the authorization server.
> 4. **No.** It is sent only from Ledgerly's server to the authorization server.
>
> The flow is built around this split: something of limited use goes through the browser, and the powerful credentials do not.

### Concrete-to-Abstract Model

#### The case

| Role | Who | Address |
| --- | --- | --- |
| Resource owner | Dana (user `u_881`, tenant `t_42`) | her browser |
| Client application | Ledgerly | `app.ledgerly.example` |
| Authorization server | accounting service sign-in | `auth.books.example` |
| Resource server | accounting API | `api.books.example` |

Before any request, Ledgerly's developer **registers** the client. The authorization server stores:

| Registered item | Value | Secret? |
| --- | --- | --- |
| `client_id` (the client's name at this server) | `ledgerly-web` | No |
| Client secret (the client's password at this server) | `kP9xQm2v` (shortened for reading) | **Yes** |
| Redirect URI | `https://app.ledgerly.example/oauth/callback` | No |

#### Four terms

A **redirect** is a response with a 3xx status and a `Location` header. The browser reads it and requests that URL by itself. An **endpoint** is a URL a server exposes for one job.

| Term | Meaning |
| --- | --- |
| **Front channel** | Messages between client and authorization server that are *carried by the browser*, using redirects |
| **Back channel** | A *direct* HTTPS request from one server to another; the browser is not in the path |
| **Redirect URI** | The registered client address where the authorization server sends the browser back |
| **Authorization code** | A short-lived, single-use value that stands for "this approval happened"; the client trades it for tokens |

#### Structure

```mermaid
sequenceDiagram
    participant B as Browser (Dana)
    participant C as Client server (Ledgerly)
    participant A as Authorization server
    participant R as Resource server

    Note over B,A: Front channel, the browser carries the messages
    B->>C: 1. GET /connect
    C-->>B: 2. Redirect to /authorize
    B->>A: 3. GET /authorize
    A-->>B: Login page, then consent screen
    B->>A: 4. POST credentials, then approval
    A-->>B: 5. Redirect to redirect URI with code
    B->>C: 6. GET /oauth/callback with code

    Note over C,A: Back channel, server to server
    C->>A: 7. POST /token with code and client secret
    A-->>C: 8. Access token and refresh token

    C-->>B: 9. Redirect to /reports
    B->>C: 10. GET /reports

    Note over C,R: Back channel
    C->>R: 11. GET /invoices with access token
    R-->>C: 12. Invoice data
    C-->>B: 13. HTML page, no tokens
```

#### The invariants

A threat model for this flow asks whether any reachable path breaks a statement that must always hold.

| Security invariant | Violation condition |
| --- | --- |
| **I1.** Dana's password reaches only the authorization server | The client receives or records it |
| **I2.** Client secret, access token and refresh token never pass through the browser | Any response, cookie, URL or script hands one to the browser |
| **I3.** A code yields tokens at most once, only to its own client, only before expiry | A second use, another client, or a late use succeeds |

"Every path" includes error pages and logging, not just the successful run.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Dana's trace

Values such as `%3A` and `%2F` are URL encoding for `:` and `/`. Cookie values and tokens are shortened.

**Steps 1–2: the client starts the flow**

```http
GET /connect HTTP/1.1
Host: app.ledgerly.example
Cookie: ledger_sid=9f2a…

HTTP/1.1 302 Found
Location: https://auth.books.example/authorize?response_type=code
  &client_id=ledgerly-web
  &redirect_uri=https%3A%2F%2Fapp.ledgerly.example%2Foauth%2Fcallback
  &scope=invoices.read
```

(The `Location` value is one line on the wire.)

- `response_type=code` asks for a code, not a token.
- `scope` states the least access Ledgerly needs.
- Nothing here is secret. Dana can read and edit this URL, so the authorization server treats every parameter as attacker-controlled input.

**Steps 3–4: authentication, then consent**

```http
GET /authorize?response_type=code&client_id=ledgerly-web&… HTTP/1.1
Host: auth.books.example
Cookie: as_sid=71bc…
```

- The server checks that `client_id` is known and the redirect URI is registered for it. **Why:** otherwise whoever built the link could choose where the code is delivered.
- If `as_sid` is missing or expired, Dana signs in here. This establishes *who she is*.
- The consent screen then asks whether Ledgerly may have `invoices.read`. This establishes *what Ledgerly may attempt*.
- The approval is a `POST` authenticated by an ambient cookie, so the authorization server must protect it against CSRF.

**Steps 5–6: the code travels back**

```http
HTTP/1.1 302 Found
Location: https://app.ledgerly.example/oauth/callback?code=c_7Kq9Zr

GET /oauth/callback?code=c_7Kq9Zr HTTP/1.1
Host: app.ledgerly.example
Cookie: ledger_sid=9f2a…
```

- The server stores the code with its client, redirect URI, user, scope and expiry. The code must expire soon after issue, with 10 minutes recommended as the maximum. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)
- Ledgerly needs `ledger_sid` here to know whose connection this is. This is a cross-site top-level `GET`: `SameSite=Lax` sends the cookie, `Strict` would not.
- The callback is attacker-controlled input. Anyone can type this URL with any `code`. This trace does not yet let Ledgerly confirm that the callback belongs to a flow this browser started.

**Steps 7–8: the back-channel exchange**

```http
POST /token HTTP/1.1
Host: auth.books.example
Authorization: Basic bGVkZ2VybHktd2ViOmtQOXhRbTJ2
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=c_7Kq9Zr&redirect_uri=https%3A%2F%2Fapp.ledgerly.example%2Foauth%2Fcallback

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"access_token":"eyJhbGciOiJSUzI1NiIs…","token_type":"Bearer",
 "expires_in":600,"refresh_token":"rt_Q2mX…","scope":"invoices.read"}
```

- The `Basic` value is `ledgerly-web:kP9xQm2v` in Base64. It is encoding, **not** encryption; TLS is what hides it in transit.
- **Why a secret:** `client_id` is visible to anyone. The secret shows that the caller is Ledgerly, so someone who only copied the code cannot redeem it directly.
- `redirect_uri` is repeated so the server can compare it with the one tied to the code. OAuth 2.0 (RFC 6749) requires this; the 2.1 draft lists the parameter among its differences (§10.2), so check your provider.
- `no-store` tells caches to keep no copy; the draft requires it on responses that carry tokens. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)

**Steps 9–13: use the token**

```http
HTTP/1.1 303 See Other
Location: /reports
```

This redirect moves the browser to a URL without the code. The callback page should load no third-party scripts, since those could read the code from the address.

```http
GET /invoices HTTP/1.1
Host: api.books.example
Authorization: Bearer eyJhbGciOiJSUzI1NiIs…
```

Payload of that token, read by the resource server (the client treats the token as an opaque string):

```json
{"iss":"https://auth.books.example","sub":"u_881",
 "aud":"https://api.books.example","client_id":"ledgerly-web",
 "scope":"invoices.read","tenant_id":"t_42",
 "iat":1798156865,"exp":1798157465}
```

After checking signature, algorithm, issuer, audience, expiry and scope, the server still limits the rows:

```sql
SELECT i.id, i.amount_due
FROM invoices i
JOIN memberships m ON m.tenant_id = i.tenant_id
WHERE i.tenant_id = $1          -- t_42, from the verified token
  AND m.user_id   = $2          -- u_881, from the verified token
  AND m.role IN ('owner', 'accountant');
```

**Authentication is not authorization.** Dana's sign-in proved identity. The scope limits what Ledgerly may do, and the query limits which tenant's rows Dana can reach. All three checks are required.

#### Who can observe what

| Value | Browser (address bar, history, permitted extensions) | Client server | Authorization server | Resource server | Network observer under TLS |
| --- | --- | --- | --- | --- | --- |
| Password | Yes, as typed | No | Yes | No | No |
| `client_id`, `scope`, redirect URI | Yes | Yes | Yes | `client_id` and `scope`, via token | No |
| Authorization code | **Yes** | Yes | Yes | No | No |
| Client secret | No | Yes | Yes (verifies it) | No | No |
| Access token | No | Yes | Yes (issues it) | Yes | No |
| Refresh token | No | Yes | Yes | No | No |

TLS hides paths, headers and bodies from the network, although destination hosts and traffic sizes remain visible. It does **not** hide anything from the two ends, their logs, or a proxy that decrypts traffic.

**Blast radius:** if Ledgerly's server leaks its secret together with stored refresh tokens, the exposure is every user who granted access, times the scopes they granted.

#### The life of one code

```mermaid
stateDiagram-v2
    [*] --> Issued: consent approved
    Issued --> Redeemed: token request, all guards true
    Issued --> Expired: lifetime ends
    Issued --> Issued: token request rejected, a guard is false
    Redeemed --> Reused: same code presented again
    Reused --> [*]: reject and revoke tokens from this code
    Expired --> [*]
```

**Guards:** client authenticated, code issued to that client, redirect URI matches the stored one (when sent), code unexpired and unused.

Single use forces the authorization server to **remember** which codes are spent. A signed JWT access token does not remove this server-side state, or the state needed for revocation.

#### Faded practice

> [!question] Complete the trace  
> ShiftBoard (`shiftboard.example`) reads Lee's calendar through `auth.cal.example`. Fill blanks [1]–[7].
>
> 
>
```http
HTTP/1.1 302 Found
Location: https://auth.cal.example/authorize?response_type=[1]
  &client_id=shiftboard&[2]=https%3A%2F%2Fshiftboard.example%2Fcb
  &scope=events.read

GET /cb?[3]=c_M4t HTTP/1.1
Host: shiftboard.example

POST /token HTTP/1.1
Host: auth.cal.example
[4]: Basic …

grant_type=[5]&code=c_M4t&redirect_uri=https%3A%2F%2Fshiftboard.example%2Fcb
```
>
> [6] Which channel carries the `GET /cb` request, and which carries the `POST /token`?  
> [7] Which values from the token response may ShiftBoard send to Lee's browser?

> [!check]- Answer & Why
>
> 1. `code`: the front channel should carry a code, not a token.
> 2. `redirect_uri`: names where the browser returns.
> 3. `code`: the server appends it to the redirect URI.
> 4. `Authorization`: carries the client's identity and secret.
> 5. `authorization_code`: says which kind of proof is being traded.
> 6. `GET /cb` is front channel, because the browser was redirected into making it. `POST /token` is back channel, server to server.
> 7. Neither token. Sending either one breaks I2. ShiftBoard can send the calendar data it fetched, with Lee's own session cookie identifying her.

> [!question] Complete the transition  
> `c_M4t` is redeemed at 20 seconds. At 40 seconds the same code arrives again with the correct client secret. What does the authorization server answer, what else should it do, and does the first JWT access token stop working at once?

> [!check]- Answer & Why  
> It rejects the request (`400`, `{"error":"invalid_grant"}`) because the code is spent. RFC 6749 also says it should, where possible, revoke tokens already issued from that code, since reuse means the code may have been copied. Revoking the refresh token stops renewal. A JWT that the resource server checks only locally **keeps working until `exp`**. Cutting it off sooner needs a denylist or introspection. That gap is the exposure window.

#### Misconception repair: "the code is the access token"

Both are unreadable strings issued after Dana approved, so they look alike. Send the code to the API:

```http
GET /invoices HTTP/1.1
Host: api.books.example
Authorization: Bearer c_7Kq9Zr

HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token"
```

A correct resource server rejects it.

| Property | Authorization code | Access token |
| --- | --- | --- |
| Presented to | Token endpoint | Resource server |
| Passes through the browser | Yes | No, in this flow |
| Needed to use it here | Code **plus** client secret | Possession of the token (bearer) |
| Uses | Once | Many, until expiry or revocation |
| Grants data access | No | Yes, within scope and the server's checks |

The code is a claim ticket. It can be traded for a token, but it cannot read an invoice.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why does the authorization server redirect the browser with a code instead of the access token? Name the properties that limit the damage when someone sees the code.

> [!check]- Answer & Why  
> A redirect URL is exposed to the browser, its history, extensions, scripts on the landing page and server logs. A bearer token seen in any of those places is usable immediately. The code instead expires quickly, works once, is tied to one client and redirect URI, and needs the client secret at the token endpoint. The token then travels only on the back channel. These limits reduce the risk of an observed code; they do not remove it, which is why further protections follow.

> [!question] Review an unseen design  
> **Relay** is a multi-tenant helpdesk that reads a CRM through a third-party authorization server. For each item, say who gains access to what, which invariant or check fails, and the fix.
>
> 1. A reverse proxy (a server in front of the app that forwards requests) logs every full URL and ships the logs to an outside vendor.
> 2. After the token exchange, Relay stores the access token in a cookie so page JavaScript can call the CRM.
> 3. To speed up first load, the CRM also accepts the authorization code as a bearer token.
> 4. The CRM runs `SELECT * FROM customers WHERE id = $1` after validating the token.

> [!check]- Answer & Why
>
> 1. The vendor and anyone with log access see codes from callback URLs. The client secret check and single use limit this, so it is **not** by itself a break of I1–I3, but it widens exposure for no benefit. Remove the `code` value from logs. If the proxy also logged `Authorization` headers on traffic it carries, that would expose reusable credentials.
> 2. **Breaks I2.** The token now reaches the browser. With a script-readable cookie, injected script (XSS) can copy and replay it. `HttpOnly` would stop page scripts from reading it, but then they could not use it as intended, and the token would still pass through the browser. Keep it on Relay's server and have the page call Relay.
> 3. Anyone who sees a code can now read data without the client secret. This removes the protection the exchange provides and defeats single use unless separately enforced. The CRM must accept only access tokens.
> 4. **Object-level authorization gap (IDOR/BOLA):** a valid token from one tenant can fetch another tenant's customer by changing the ID. Add the tenant predicate from the verified token, `AND tenant_id = $2`, then apply the user's permission check.

### Retention Anchors

**Core primitives**

- **Front channel:** carried by the browser through redirects; observable at the browser end.
- **Back channel:** direct server-to-server request.
- **Redirect URI:** registered return address for the code.
- **Authorization code:** short-lived, single-use value traded for tokens.

**Causal edges**

- Browser must return to the client → something must pass through the front channel → send a code, not a token.
- `client_id` is visible → the client proves itself with a secret at the token endpoint.
- Code must be single-use → the authorization server keeps state.
- Valid token → still check scope, tenant and object.

**Boundary conditions**

- TLS protects data in transit, not at the ends or in their logs.
- Revoking refresh tokens does not instantly kill a locally validated JWT.
- These traces assume a person at a browser and a client that can keep a secret.
- The flow as drawn is incomplete for OAuth 2.1; PKCE comes next.
