## Client Types, Browser Apps, and Retired Grants

### Advance Organizer

**Where you are.** Chapter 4 follows OAuth on the wire. You already have the authorization code flow, the code verifier and challenge (together called **PKCE**), exact redirect URI matching, and `state`.

- **Refresher, redirects:** an exact redirect URI controls where the code is delivered, and `state` ties the callback to the browser session that started the flow.
- **Refresher, bearer tokens:** whoever holds a bearer token can use it.

**The problem this unit solves.** The same flow runs inside very different programs: a web server, JavaScript in a browser, a phone app, a terminal command. They differ in **who can read their memory and files**. That decides what they can prove about themselves and where tokens can safely live.

The running system is **Tix**, a maintenance-ticket product. Many companies (tenants) share one database. Login is handled by a third-party authorization server at `login.example`.

> [!question] Entry Prediction  
> Tix's browser app keeps its access token in `localStorage`. The team moves all tokens to their own server, and the browser now holds only an `HttpOnly` session cookie. Predict yes or no for each:
>
> 1. Can injected script (XSS) still copy the access token out?
> 2. Can injected script still close a ticket as the victim?
> 3. Can the team now drop its CSRF defenses?

> [!check]- Answer & Why
>
> 1. **No.** The token is not in the browser, so there is nothing to copy.
> 2. **Yes.** The script runs inside the app's origin, and its requests carry the cookie just as the real app's requests do.
> 3. **No.** The browser's authority is now a cookie, which is an ambient credential. That is exactly the condition CSRF needs.
>
> The move changes **what can be stolen**. It does not change **what the browser can be made to do**.

---

### Concrete-to-Abstract Model

#### Case: a secret that isn't

A Tix developer ships this in the browser bundle:

```javascript
const CLIENT_ID = "tix-web";
const CLIENT_SECRET = "s3cr3t-9f2a";   // "so only our app can get tokens"
```

Any visitor opens developer tools and reads it, either in the source files or in the outgoing request:

```http
POST /token HTTP/1.1
Host: login.example
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=Qz81...&code_verifier=dBjf...
&redirect_uri=https%3A%2F%2Fapp.tix.example%2Fcallback
&client_id=tix-web&client_secret=s3cr3t-9f2a
```

Minifying or scrambling the code does not help, because the program must reconstruct the secret in order to send it. The same holds for a phone app: anyone can download it and take it apart.

#### Two client types

| Term | Meaning | Can it authenticate itself to the authorization server? | Examples |
| --- | --- | --- | --- |
| **Confidential client** | Holds a credential that users and attackers cannot read | Yes | Code on a server you control |
| **Public client** | Cannot keep a credential from whoever runs it | No | Browser app, phone app, distributed command-line tool |

The browser-app standard says a secret built into an app given to many users should not be treated as confidential. [ietf](https://www.ietf.org/ietf-ftp/rfc/rfc10017.txt)

A `client_id` is a **name**, not proof. PKCE proves that the program redeeming a code is the same instance that started the flow. It does **not** prove that the program is the genuine Tix app.

#### Backend-for-frontend

A **backend-for-frontend (BFF)** is a small server that belongs to your web app and does the OAuth work for it. It has three jobs:

1. Act as a **confidential client**.
2. Keep access and refresh tokens, tied to a cookie session.
3. Forward the browser's API calls, swapping the cookie for the access token.

This reuses the server-side session ID you know: the cookie points to a record, and the record now holds tokens.

```mermaid
sequenceDiagram
    participant B as Browser app (untrusted)
    participant F as BFF (confidential client)
    participant AS as Authorization server
    participant API as Ticket API
    B->>F: GET /login
    F-->>B: 302 to AS with state and code_challenge
    B->>AS: User logs in and consents
    AS-->>B: 302 to BFF callback with code and state
    B->>F: GET /callback
    F->>AS: POST /token with code, verifier, client secret
    AS-->>F: Access token and refresh token
    F-->>B: Set-Cookie with session ID only
    Note over B,F: Boundary 1 - only the cookie crosses
    B->>F: POST /api/tickets/41/close with cookie
    Note over F,API: Boundary 2 - bearer token stays server side
    F->>API: Same action with Bearer token
    API-->>F: 200
    F-->>B: 200
```

**The invariant to hold:** *a token or client credential must never reach a place where someone other than its intended holder can read it.*

The standard for this is RFC 10017, published as a Best Current Practice in August 2026. It ranks the BFF as the most secure of its three browser architectures and strongly recommends it for business apps and apps handling personal data. [datatracker.ietf.org](https://datatracker.ietf.org/doc/html/rfc10017)[ietf](https://www.ietf.org/ietf-ftp/rfc/rfc10017.txt)

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the Tix web dashboard

**Step 1: Choose the client type.**  
The dashboard runs in a browser, so browser code alone would be a public client. Tix holds tenant data and can run a server, so choose a **BFF** as a confidential client, still using PKCE.  
*Why:* injected script then finds no token to take. It also cannot quietly run its own login flow and redeem the code, because it lacks the client credential.

**Step 2: Start the login.**

```http
HTTP/1.1 302 Found
Location: https://login.example/authorize?response_type=code&client_id=tix-web
  &redirect_uri=https%3A%2F%2Fapp.tix.example%2Fcallback
  &scope=tickets.read%20tickets.write
  &state=af0i...&code_challenge=E9Me...&code_challenge_method=S256
Set-Cookie: __Host-tx=7c1d...; Secure; HttpOnly; SameSite=Lax; Path=/
```

*Why `Lax` here:* the callback arrives as a navigation coming from another site. A `Strict` cookie would be withheld, and the BFF could not find its saved `state` and verifier.

**Step 3: Redeem the code on the back channel.**

```http
POST /token HTTP/1.1
Host: login.example
Authorization: Basic base64(tix-web:SECRET)
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=Qz81...&code_verifier=dBjf...
&redirect_uri=https%3A%2F%2Fapp.tix.example%2Fcallback
```

*Why:* the secret travels only from server to server.

**Step 4: Give the browser a session, not a token.**

```http
HTTP/1.1 302 Found
Location: /
Set-Cookie: __Host-sid=NEW-RANDOM; Secure; HttpOnly; SameSite=Strict; Path=/
```

*Why:* a fresh ID is session rotation at login. `HttpOnly` blocks script from reading it. The `__Host-` prefix forbids a `Domain` attribute, so the cookie is not shared with subdomains. (RFC 10017 suggests the newer `__Host-Http-` prefix.)

**Step 5: Defend the cookie against CSRF.**

```http
POST /api/tickets/41/close HTTP/1.1
Host: app.tix.example
Cookie: __Host-sid=NEW-RANDOM
X-Tix-CSRF: 1
```

The BFF **rejects any `/api` request lacking `X-Tix-CSRF`** and grants no CORS access to other origins.  
*Why:* an HTML form cannot add a custom header. Script on another origin can try, but the browser first sends a permission check (a CORS preflight), the BFF refuses, and the real request is never sent.

**Step 6: Forward only to known destinations.**

```python
ROUTES = {("POST", "close"): "https://api.tix.example/tickets/{id}/close"}
```

*Why:* the BFF attaches tokens. If a caller could choose the destination host, the BFF would deliver the user's token to it. Allow only listed hosts, paths, and methods, and validate `{id}`.

**Step 7: Authorize at the API.** The access token payload after signature verification:

```json
{"iss": "https://login.example", "sub": "u-318", "aud": "https://api.tix.example",
 "exp": 1798200600, "scope": "tickets.read tickets.write", "tid": "acme"}
```

```sql
UPDATE tickets SET status = 'closed'
WHERE id = :ticket_id AND tenant_id = :tid_from_token;
```

*Why:* a valid login says who is calling, not which tickets they may touch. The API still checks signature, issuer, audience, expiry, the user's permission to close, and tenant ownership. The BFF does not replace any of these.

#### Threat model slice

| Invariant | Violating path | Control | Residual risk |
| --- | --- | --- | --- |
| Script cannot obtain tokens | XSS reads browser storage | BFF keeps tokens server side | XSS can still act through the BFF while the page is open |
| Only the Tix front end causes state changes | Forged request rides the cookie | `SameSite`, required header, strict CORS | XSS on the app's own origin passes all three |
| Tokens go only to the Ticket API | Caller steers the proxy | Route allowlist | A wrong allowlist entry |
| A user touches only their tenant | Changed ticket ID | Tenant predicate from the token | Wrong `tid` issued upstream (assumption to record) |

A BFF also does not make revocation disappear. It can delete its session record, but a signed access token already copied elsewhere stays valid until expiry unless the API checks revocation state.

#### Misconception repair

**"A secret inside the browser or phone app stays secret."** False. It ships to every user, so any user can extract it and present themselves as your client. If the authorization server treats it as proof of identity, that proof is worthless.

**"With a BFF, CSRF is no longer our problem."** False, and backwards. You traded a token that the app attaches deliberately for a cookie that the browser attaches automatically. RFC 10017 states that a BFF MUST implement a proper CSRF defense. [ietf](https://www.ietf.org/ietf-ftp/rfc/rfc10017.txt)

Why `SameSite=Strict` alone can fail: `status.tix.example` and `app.tix.example` are different **origins** but the same **site**. If an attacker takes over the status page, its requests to the BFF still carry the cookie. The required header plus strict CORS closes this path. A CORS rule that trusts every `*.tix.example` origin with credentials reopens it.

#### The two retired grants

OAuth 2.1 consolidates OAuth 2.0 with later security practice and leaves both of these out. It was still an Internet-Draft, not a final standard, at revision 17, dated late October 2026. You will still meet both in older systems. [cratis](https://www.cratis.io/identity/specs/identity-standards-references-v1/)

**Implicit grant:** the access token comes back directly in the redirect, with no code exchange.

```http
HTTP/1.1 302 Found
Location: https://app.tix.example/cb#access_token=eyJhbGci...&token_type=Bearer
```

**Password grant:** the app collects the user's password and sends it itself.

```http
POST /token HTTP/1.1
Host: login.example

grant_type=password&username=ana%40acme.example&password=hunter2&client_id=tix-mobile
```

|  | Implicit | Password |
| --- | --- | --- |
| What is exposed | Access token, in the URL | The user's actual password |
| Who can get it | Page scripts, browser history, whoever captures a misdirected redirect | The app, its logs, its libraries, anyone who compromises it |
| Why PKCE and consent don't save it | There is no code to bind a verifier to | No redirect, so no code and no authorization-server consent screen |
| Extra damage | The app cannot verify the token was issued to it | Trains users to type passwords into apps; blocks origin-bound phishing-resistant login |
| Replacement | Authorization code with PKCE | Authorization code with PKCE |

For browser apps, RFC 10017 says they MUST NOT use the Implicit grant, and that the password grant MUST NOT be used. [ietf](https://www.ietf.org/ietf-ftp/rfc/rfc10017.txt)

The key difference in harm: a leaked token is limited by scope, audience, and expiry. A leaked password has **none of those limits** and may work on other sites where the user reused it.

#### Choosing for web, phone, and terminal

```mermaid
flowchart TD
    A{"Where does the code that handles tokens run?"}
    A -->|"Server you control"| S["Confidential client. Tokens in server storage"]
    A -->|"Browser"| B{"Can you run a backend?"}
    B -->|"Yes"| F["BFF. Browser holds a session cookie only"]
    B -->|"No"| P["Public client with PKCE. Accept XSS token theft risk"]
    A -->|"Phone"| M["Public client with PKCE, system browser, OS secure storage"]
    A -->|"Terminal"| C{"Can it open a browser on this machine?"}
    C -->|"Yes"| L["Public client with PKCE and loopback redirect"]
    C -->|"No"| D["Device authorization grant"]
```

**Public browser client, if you truly have no backend:** keep tokens in memory rather than persistent storage, keep lifetimes short, and rotate refresh tokens under an absolute lifetime. These shrink the damage. They do not stop XSS from starting a fresh flow of its own.

**Phone app:**

- Log in through the **system browser**, not a web view embedded in your app, which your app could read passwords from.
- Prefer a **claimed HTTPS link** (the operating system verifies your app owns that domain). A custom scheme such as `tix://callback` can be claimed by another app. PKCE then makes an intercepted code useless to it.
- Store the refresh token in the OS secure storage (iOS Keychain, or encryption keyed by Android Keystore).

#### Faded practice: the `tix` command-line tool

Given: technicians install `tix` on their laptops and run `tix login`.

- **Step 1, client type:** public. Every installed copy is readable by its user.
- **Step 2, user authentication:** open the system browser at the authorization server. The tool never asks for the password.
- **Your turn, Step 3:** where does the code come back, and what protects it?
- **Your turn, Step 4:** where are tokens stored, and what residual risk remains?
- **Your turn, Step 5:** what changes on a remote server reached only by SSH?

> [!question] Complete steps 3 to 5  
> Write your design before opening the answer.

> [!check]- Answer & Why  
> **Step 3:** the tool listens temporarily on a **loopback address**, a network address that stays inside this machine, such as `http://127.0.0.1:49152/callback`. It uses PKCE and checks `state`. Another local program that sees the code cannot redeem it without the verifier. The port may vary on each run, so authorization servers following the native-app standard (RFC 8252) allow any port for loopback addresses while matching the rest.
>
> **Step 4:** the OS credential store. A plain file readable only by the owner is a weaker fallback. Residual risk: malware running as the same user may read either one, depending on the operating system's protections. Limit the damage with narrow scopes, short access tokens, refresh rotation, and revocation at logout.
>
> **Step 5:** the browser on the laptop cannot reach the server's loopback address. Use the **device authorization grant**: the tool shows a URL and short code, the user approves on another device, and the tool polls for the token. New threat: an attacker can start this flow and trick a victim into entering the attacker's code. Show clearly what is being approved, keep codes short-lived, and enable this grant only for clients that need it.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal chain  
> Why does moving from a browser-only client to a BFF remove one attack, leave a second, and require defense against a third? Name all three.

> [!check]- Answer & Why
>
> - **Removed:** token theft. Tokens never enter the browser, and the confidential credential stops injected script from redeeming a code of its own.
> - **Remains:** XSS acting as the user through the BFF, because injected code shares the app's origin and its requests look legitimate.
> - **Must defend:** CSRF, because the session cookie is sent automatically, whether or not the user intended the request.

> [!question] 2. Audit and redesign an unseen system  
> **StockRoom** serves many retail companies from one database. Login uses a third-party authorization server.
>
> - **A.** The scanner phone app shows its own username and password form, uses `grant_type=password`, and embeds a `client_secret`.
> - **B.** The admin website has a BFF. Its cookie is `SameSite=Lax; Secure; HttpOnly; Domain=stockroom.example`. It has no other CSRF check.
> - **C.** The BFF forwards `GET /proxy?url=...` to any address, attaching the user's token.
> - **D.** The API runs `SELECT * FROM stock WHERE tenant_id = :tenant_from_query_string`.
>
> For each item, give the violating path and the fix.

> [!check]- Answer & Why  
> **A.** The app sees every password, and the embedded secret is extractable, so anyone can pose as the app. *Fix:* register a public client, use authorization code with PKCE in the system browser with a claimed HTTPS redirect, drop the secret, and keep refresh tokens in OS secure storage.
>
> **B.** `Domain=stockroom.example` sends the cookie to every subdomain, so a compromised subdomain can receive the session ID. `HttpOnly` only stops page script from reading it, not a server that receives it. That subdomain is also same-site, so `Lax` does not block its forged requests. *Fix:* use a `__Host-` cookie with no `Domain`, `SameSite=Strict` for the session, a required custom header or anti-forgery token, and CORS that trusts no other origin.
>
> **C.** An attacker who can get the BFF to call their address receives the bearer token. This needs a path past CSRF protection or script on the origin, both of which B and XSS can supply. *Fix:* replace the open proxy with an allowlist of method and path routes to fixed hosts.
>
> **D.** A legitimately logged-in user changes the query string and reads another company's stock. *Fix:* take the tenant from a verified token claim or server-side membership record, put it in the query predicate, and add a negative test where tenant A requests tenant B's data. Authentication never implied authorization here.

---

### Retention Anchors

**Core primitives**

- **Public client:** cannot keep a credential from its user.
- **Confidential client:** holds a credential in a place attackers cannot read.
- **BFF:** tokens on the server, cookie in the browser.

**Causal edges**

- Code shipped to users → any embedded secret is readable.
- Token in browser → XSS can copy it.
- Cookie in browser → CSRF defense required.
- Token in URL (implicit) → history and script exposure.
- Password given to app (password grant) → the app gains the user's full login authority.

**Boundary conditions**

- A BFF stops token theft, **not** XSS acting through the page.
- PKCE binds a code to the flow instance, **not** to a genuine app.
- `SameSite` distinguishes sites, **not** origins.
- A BFF changes where tokens live, **not** what the API must authorize.

**One question to ask of any design:** *who can read the place where this credential sits, and who can cause it to be used without reading it?*
