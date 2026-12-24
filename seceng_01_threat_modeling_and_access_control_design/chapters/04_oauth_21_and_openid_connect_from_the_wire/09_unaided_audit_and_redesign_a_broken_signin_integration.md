## Unaided: Audit and Redesign a Broken Sign-In Integration

### Advance Organizer

**Goal.** You are given HTTP traces from a sign-in system you have never seen. You find every place where two things that should be tied together are not, show the attack, and write the corrected flow. You do this without a template.

**When this applies.** Use this procedure whenever a result travels through several hands before your server trusts it: third-party sign-in, account linking, emailed sign-in links, and payment returns. Programs acting with no person present are outside this unit.

**Prerequisite refreshers**

- **PKCE (ch04.it04):** the app keeps a random secret (the *code verifier*), sends its hash (the *code challenge*) at the start, and must show the secret to exchange the one-time code for tokens.
- **Redirect URIs and `state` (ch04.it05):** the identity provider must return the browser only to an exactly registered address, and `state` is a random value that ties that return to the browser session that started.
- **Client types (ch04.it06):** a backend can keep a secret (*confidential client*), code running in the browser cannot (*public client*), and a *backend-for-frontend* (BFF) keeps tokens on a server so the browser holds only a session cookie.
- **Third-party IdPs (ch04.it08):** each tenant (customer organization) is bound to its own identity provider, and a user is identified by the pair (issuer, subject), meaning *which provider* and *which ID at that provider*.

**Words used throughout**

| Term | Plain meaning |
| --- | --- |
| IdP (identity provider) | The outside service where the user types their password |
| Client | Your application, which asks the IdP to sign the user in |
| Callback | The address on your app that the IdP sends the browser back to |
| ID token | A signed statement *to your app* about who signed in |
| Access token | A pass *for an API* to perform certain actions |
| Claim | One field inside a token |

OAuth 2.1, the rulebook this chapter follows, is still an Internet-Draft, meaning a proposal that has not yet become a final standard. OpenID Connect (OIDC) is the sign-in layer built on top of OAuth. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)

> [!question] Entry Prediction  
> Ledgerly is an invoicing app shared by many companies. Each company connects its own IdP. Ledgerly uses a popular, well-maintained OAuth library. The library confirms that the ID token's signature is valid, and Ledgerly then runs `SELECT id FROM users WHERE email = ?` with the token's email.
>
> Can the administrator of one company's IdP sign in as an employee of another company? Commit to yes or no, with a reason, before opening.

> [!check]- Answer & Why  
> **Yes, if the app lets the token decide which keys verify it, or accepts any connected company's IdP.** The administrator makes their own IdP sign a token containing the victim's email. The signature is genuine, because that IdP really signed it. The email lookup then finds the victim.
>
> A valid signature answers only "did this key sign these bytes?" It does not answer "is this signer allowed to speak for this user?" The library cannot know that. Only your data model knows it.

---

### Conceptual Why + Worked Example

#### Why a working login can still be broken

A sign-in flow is a relay. A value leaves your server, passes through the browser, visits the IdP, and comes back. An honest user sends the right values every time, so ordinary testing succeeds. An attacker keeps each individual value *genuine* but **swaps which values travel together**: their code in your browser, your code in their browser, their provider's token for your account.

So the question to ask at each step is not only "is this value valid?" It is "**does this value belong with the other values here?**"

#### What the library does and what you still decide

| A reputable library can | You still decide |
| --- | --- |
| Generate random `state`, verifier, and nonce | Where they are stored, and whether they are compared and used once |
| Verify a signature | **Which issuer's keys** are acceptable for this flow |
| Check `aud` (audience) and `exp` (expiry) | What audience you expect, and whether the check is switched on |
| Send the token request | Which redirect URIs you registered at the IdP |
| Return the claims | Which account, tenant, and data those claims unlock |

Library defaults differ, so read what yours checks. The belief "we use a good library, so the integration is secure" fails in the right-hand column.

#### Step 1: Collect the concrete traces

**(a) Start of sign-in**

```http
GET /login?company=acme HTTP/1.1
Host: app.ledgerly.example
Cookie: sid=s_81

HTTP/1.1 302 Found
Location: https://login.acme-idp.example/authorize
  ?response_type=code
  &client_id=ledgerly
  &redirect_uri=https://app.ledgerly.example/callback
  &scope=openid%20email
  &state=acme
```

**(b) The browser returns from the IdP**

```http
GET /callback?code=c_7Qm2&state=acme HTTP/1.1
Host: app.ledgerly.example
Cookie: sid=s_81
```

**(c) Backend to IdP, directly (the back channel)**

```http
POST /token HTTP/1.1
Host: login.acme-idp.example
Authorization: Basic <ledgerly client id and secret>
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=c_7Qm2
&redirect_uri=https://app.ledgerly.example/callback
```

The response contains an ID token with this payload:

```json
{
  "iss": "https://login.acme-idp.example",
  "sub": "u-4821",
  "aud": "ledgerly",
  "exp": 1798200000,
  "email": "dana@acme.example"
}
```

**(d) What the server does next, and a later request**

```python
iss = read_without_verifying(id_token)["iss"]
claims = lib.verify(id_token, keys=fetch_keys(iss))   # keys = the issuer's public keys (JWKS)
user = db.one("SELECT id, tenant_id FROM users WHERE email = ?", claims["email"])
sessions["s_81"] = user                               # same session ID as before sign-in
```

```sql
-- GET /api/invoices/9001
SELECT * FROM invoices WHERE id = ?;
```

#### Step 2: Picture the hand-offs and trust boundaries

A *trust boundary* is a line where data arrives from a party that could lie or be manipulated.

```mermaid
sequenceDiagram
    participant B as Browser (attacker can steer it)
    participant S as Ledgerly backend
    participant I as Tenant IdP (run by the customer)
    participant D as Shared database
    B->>S: H1 Start sign-in
    S-->>B: Redirect carrying state
    B->>I: H2 Authorization request
    I-->>B: Redirect carrying code
    B->>S: H3 Callback with code and state
    S->>I: H4 Exchange code for tokens
    I-->>S: ID token
    S->>D: H5 Find the account
    B->>S: H6 Read invoice by ID
    S->>D: Query invoice
```

#### Step 3: Name what must belong together

A **protocol invariant** is a statement about which things must belong together, and it must be true on **every path** that ends in success, whatever an attacker sends.

A **flow state-machine audit** uses these invariants. You redraw the flow *as the traces show it* using the states and guarded transitions from ch00, write the check the server **really** performs on each transition, and then look for a way to make a transition fire while an invariant is false.

The procedure:

1. **Reconstruct** the states and transitions from traces and code, not from the design document.
2. **Label** each transition with its actual guard. If there is none, write "none".
3. **Derive** invariants: at each hand-off ask, "What could be swapped here?"
4. **Break** each invariant with a counterexample trace (ch01): attacker capability, precondition, requests, bad end state.
5. **Repair** with a guard based on a server-verified fact, then retry every attack.

This is why threat modeling is not a compliance checklist. "Uses OIDC: yes. Verifies signatures: yes. Has `state`: yes." Ledgerly can tick all three and still be taken over.

| Invariant | What Ledgerly actually checks | Verdict |
| --- | --- | --- |
| I1. The callback belongs to the browser that started the flow | `state` is the company name, never compared with the session | Broken |
| I2. The code belongs to this flow | Nothing | Broken |
| I3. The token comes from the issuer chosen at the start | The token chooses its own issuer | Broken |
| I4. The account belongs to that issuer and subject | Email only | Broken |
| I5. The signed-in session is new | Old session ID reused | Broken |
| I6. The data belongs to the user's tenant | Invoice ID only | Broken |

#### Step 4: Break each invariant

**I1, login CSRF (forcing a victim into the attacker's account).** The attacker signs in with their own account, stops before the callback loads, and gets the victim to open `/callback?code=ATTACKER_CODE&state=acme`. The victim is now inside the attacker's account, and anything they upload goes to the attacker.

**I2, code injection.** *Precondition:* the attacker obtains a victim's unused code, for example from a log. They present it at the callback in their own browser. The backend exchanges it using its own client secret and signs the attacker in as the victim. Fixing `state` alone does **not** stop this, because the attacker can use their own valid `state` with the stolen code.

**I3 and I4, cross-tenant takeover.** *Capability:* the attacker administers the IdP of another customer, EvilCo.

```text
1. Attacker: GET /login?company=evilco        (their own browser)
2. EvilCo IdP issues: iss=evilco, sub=anything, email=dana@acme.example
3. Ledgerly fetches EvilCo's keys             -> signature VALID
4. Lookup by email                            -> Dana's row, tenant = acme
Bad end state: attacker holds a session as Dana
```

`state` and PKCE would both pass, because this is the attacker's own honest-looking flow. Pinning the issuer is also not enough on its own: an EvilCo flow correctly expects EvilCo, and the email lookup still finds Dana. **The account lookup must change.**

**I5, session fixation.** *Precondition:* the attacker can plant a session ID in the victim's browser. The victim signs in, and the planted ID becomes an authenticated session that the attacker already knows.

**I6, insecure direct object reference.** Any signed-in user changes `9001` to `9002` and reads another tenant's invoice. Signing in proved *who* they are. It did not decide *what they may read*.

#### Step 5: Write the corrected flow

```mermaid
stateDiagram-v2
    [*] --> Anonymous
    Anonymous --> Pending : login, store flow record in this session
    Pending --> Rejected : state or issuer mismatch, or record expired
    Pending --> Exchanging : state and issuer match, record consumed once
    Exchanging --> Rejected : PKCE, signature, audience, expiry or nonce fails
    Exchanging --> Rejected : no account for tenant, issuer and subject
    Exchanging --> SignedIn : all checks pass, issue new session ID
    Rejected --> [*]
    SignedIn --> [*]
```

**Start of sign-in**

```python
def login(req):
    tenant = tenants.by_slug(req.query["company"])   # server's own record
    flow = Flow(
        state=random(), verifier=random(), nonce=random(),
        tenant_id=tenant.id, issuer=tenant.issuer,   # I3: decided NOW
        created_at=now(),
    )
    sessions.save_flow(req.sid, flow)                # I1: tied to this browser
    return redirect(tenant.authorize_url,
        response_type="code", client_id="ledgerly",
        redirect_uri=CALLBACK, scope="openid email",
        state=flow.state, nonce=flow.nonce,
        code_challenge=b64url(sha256(flow.verifier)),
        code_challenge_method="S256")
```

**Callback**

```python
def callback(req):
    flow = sessions.take_flow(req.sid)        # read AND delete: single use
    if flow is None or req.query.get("state") != flow.state:
        return reject(400)                    # I1
    if expired(flow, minutes=10):
        return reject(400)
    # Stops "mix-up": sending one IdP's code to another IdP's token endpoint.
    # Assumes this IdP returns iss in the response.
    if req.query.get("iss") != flow.issuer:
        return reject(400)                    # I3

    tokens = exchange(flow.issuer, req.query["code"],
                      CALLBACK, flow.verifier)          # I2: PKCE
    idp = registry[flow.issuer]                         # configured, not from token
    claims = lib.verify(tokens.id_token, keys=idp.keys,
                        algorithms=["RS256"],
                        issuer=flow.issuer, audience="ledgerly")
    if claims.get("nonce") != flow.nonce:
        return reject(400)                              # I2 again

    user = db.one("""SELECT id, tenant_id FROM users
                     WHERE tenant_id = ? AND issuer = ? AND subject = ?""",
                  flow.tenant_id, flow.issuer, claims["sub"])    # I4
    if user is None:
        return reject(403)

    sessions.delete(req.sid)                            # I5
    new_sid = sessions.create(user.id, user.tenant_id)
    return signed_in(cookie=new_sid,
                     flags="HttpOnly; Secure; SameSite=Lax; Path=/")
```

**Every later data request**

```sql
SELECT * FROM invoices WHERE id = ? AND tenant_id = ?;  -- tenant_id from the session (I6)
```

The tenant condition enforces the company boundary. If some employees may not see some invoices, the policy needs a further check inside that tenant.

---

### Faded Example

ShiftBoard is a staff-scheduling app. It runs entirely in the browser and only needs to sign users in and show their own company's shifts.

```http
GET https://idp.example/authorize
  ?response_type=code&client_id=shiftboard-web
  &redirect_uri=https://app.shiftboard.example/cb
  &scope=openid%20calendar.write%20offline_access
  &state=Xf9...&nonce=Lm2...
  &code_challenge=...&code_challenge_method=S256
```

- The IdP has this redirect URI registered: `https://*.shiftboard.example/cb`
- Customers can host their own pages at `<name>.shiftboard.example`.
- `state` and `nonce` are stored for this tab and checked correctly.
- The app saves the returned access, ID, and refresh tokens in `localStorage` (storage that any script on the page can read).
- The refresh token never changes when used. (`offline_access` is the scope that asks for it.)

```http
GET /api/shifts HTTP/1.1
Authorization: Bearer <ID token>
X-Tenant: acme
```

```python
claims = lib.verify(token, keys=idp.keys, algorithms=["RS256"])  # audience check off
rows = db.all("SELECT * FROM shifts WHERE tenant_id = ?", req.headers["X-Tenant"])
```

> [!question] Fill the missing steps  
> Row 1 is done for you. Complete rows 2 to 5, then answer: which guards here are already correct?
>
| # | Broken invariant | Counterexample | Repair |
| --- | --- | --- | --- |
| 1 | The code is delivered only to our app | Attacker hosts `evil.shiftboard.example`, sends a victim an authorization link with that redirect URI and the **attacker's** PKCE challenge, then redeems the code | Register the one exact URI |
| 2 | A token is used only for its purpose and audience | ? | ? |
| 3 | Data tenant comes from a verified fact | ? | ? |
| 4 | A copied refresh token is detected and stopped | ? | ? |
| 5 | The stored grant allows only what the app needs | ? | ? |

> [!check]- Answer & Why
>
| # | Counterexample | Repair and why it works |
| --- | --- | --- |
| 2 | An ID token is addressed to the client, not the API. With no audience check, a token this IdP issued to a *different* app can also pass | The API accepts only access tokens meant for it, and checks issuer, audience, expiry, and pinned algorithm |
| 3 | A signed-in user changes `X-Tenant: acme` to `globex` and reads Globex shifts | Map the verified (issuer, subject) to a membership stored on the server, and query with that tenant. The header is attacker-controlled input |
| 4 | A malicious script (XSS) copies the refresh token and keeps minting access tokens. Nothing changes, so theft is invisible | Rotate on every use. If an old token reappears, revoke the whole token family (ch03) |
| 5 | A stolen token or grant can change the user's calendar, although ShiftBoard never needs to | Request only what sign-in needs: `openid`. Drop `offline_access` unless the app truly must act after the user leaves |
>
> **Already correct:** the `state` check, the nonce check, and S256 PKCE. Flagging them as broken would be a false finding.
>
> **Why PKCE did not save row 1:** PKCE proves the redeemer started the flow. Here the attacker *did* start it.
>
> **Best redesign:** move to a BFF. The backend performs the code exchange and keeps any tokens. The browser holds an `HttpOnly` session cookie. The API derives the tenant from that session. You then need CSRF protection, because the cookie is sent automatically. XSS can still send requests while the victim's page is open, but it cannot read the cookie or carry tokens away.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure can miss it | What to do |
| --- | --- | --- |
| Traces show only successful sign-in | Error returns, account linking, refresh, logout, and fallback logins never appear | List every route that can create or change a session or identity |
| The IdP does not return `iss` in the authorization response | The issuer guard above would reject every honest user | Register a different redirect URI per IdP and require the callback to arrive on the one chosen at the start. Do not simply delete the guard |
| The cookie is `SameSite=Strict`, or the IdP returns by cross-site `POST` under `Lax` | The browser omits the cookie, so the flow record is not found | For redirect (`GET`) returns, `Lax` works. A `POST` return needs a separate short-lived flow cookie with `SameSite=None; Secure`, still bound to `state` |
| The tenant's IdP is itself compromised | It can sign true-looking statements about its own users | Residual risk. Lookup by tenant keeps the damage inside that tenant |
| Your app has an XSS flaw | The script acts from inside the signed-in page | Audit it separately. Correct sign-in does not repair it |

**"Our JWTs are stateless, so there is nothing to revoke."** A JWT (a signed token readable by whoever holds it) that is checked by signature alone stays accepted until it expires, even after the user logs out or is removed. If your requirement is faster revocation than that, the server must keep state: a denylist of token IDs, a per-user token version, or a lookup at the IdP (introspection). Otherwise, state the exposure window openly as a residual risk.

**Assumption ledger for Ledgerly:** each tenant's issuer was registered by a verified administrator, user rows were provisioned with the correct (issuer, subject), and all traffic uses TLS. If account creation matches by email, the takeover can return through provisioning. Audit that path too.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Draw the states, derive your own invariants, attack, and repair.

> [!question] Problem 1: the sign-in that was already fixed  
> NoteNest's sign-in checks session-bound `state`, S256 PKCE, issuer, audience, nonce, and finds users by the stored (issuer, subject). A separate feature lets a user attach a sign-in identity to their account:
>
> 
>
```http
GET /settings/link            (signed in as user 42)
-> 302 https://idp.example/authorize?response_type=code&client_id=notenest
       &redirect_uri=https://notenest.example/link/callback
       &scope=openid&state=link-42

GET /link/callback?code=c_55&state=link-42
```
>
> 
>
```python
user_id = int(req.query["state"].split("-")[1])
claims = exchange_and_verify(req.query["code"])
db.run("INSERT INTO identities(user_id, issuer, subject) VALUES (?,?,?)",
       user_id, claims["iss"], claims["sub"])
```
>
> Find the broken invariants, give a counterexample trace, and write the corrected flow.

> [!check]- Answer & Why  
> **Invariants broken**
>
> - The account being linked must be the one signed in to the browser that started linking.
> - The callback and code must belong to that linking flow.
>
> **Trace.** *Capability:* the attacker has their own account at the same IdP and can guess that the victim is user 42.
>
> 1. The attacker builds the authorization URL with `state=link-42`.
> 2. They sign in at the IdP as **themselves**.
> 3. NoteNest reads `42` from the URL and attaches the attacker's (issuer, subject) to the victim.
> 4. The attacker uses the normal, correct sign-in and enters the victim's account.
>
> The victim clicks nothing.
>
> **Corrected flow**
>
> 1. Start linking with a `POST` protected against CSRF, only from a signed-in session, preferably after the user signs in again.
> 2. Store `{random state, verifier, nonce, issuer, user_id, purpose: "link"}` in that session.
> 3. Send PKCE and the nonce.
> 4. At the callback, consume the record once, require matching `state` and `purpose`, and require the session to still be that same user.
> 5. Verify the token fully, then insert using `user_id` from the record. A database uniqueness rule on (issuer, subject) stops one identity belonging to two accounts. In a multi-tenant system, the issuer must also be the one bound to the user's tenant.
>
> **Why it matters:** the sign-in path was correct, but it trusts a table that another path could write to. The invariant had to cover every path. Taking the user from the session without checking `state` would still be broken: the attacker could send their own callback URL to the victim and attach the attacker's identity.

> [!question] Problem 2 (transfer): no OAuth at all  
> A multi-company app emails sign-in links.
>
> 
>
```http
POST /magic          {"email": "dana@acme.example", "company": "acme"}
GET  /magic/use?t=8f3c...&company=acme&next=/home
```
>
> 
>
```python
row  = db.one("SELECT email FROM magic WHERE token_hash=? AND expires_at>?", sha256(t), now())
user = db.one("SELECT id FROM users WHERE email=? AND tenant_id=?", row.email, company_id(req.query["company"]))
sessions[req.sid].user = user
return redirect(req.query["next"])
```
>
> Apply the same audit. What must belong together?

> [!check]- Answer & Why
>
| Invariant | Attack | Repair |
| --- | --- | --- |
| One link creates at most one session | A link copied from history or logs works again until expiry | Mark it used in the same database step that validates it |
| The link signs in to the company it was issued for | The holder changes `company` to another one where that email exists, possibly bypassing that company's stricter sign-in rules | Store tenant and user ID in the token's row, and never read them from the URL |
| The signed-in session is new | A planted session ID becomes authenticated | Issue a new session ID |
| The person completing the flow meant to sign in as this user | An attacker sends the victim a link for the **attacker's** account (login CSRF) | Bind the link to the requesting browser with a cookie, or show the account and require a confirming click |
| The app redirects only within itself | `next=https://evil.example` sends the user to a fake page | Allow only listed local paths (no open redirect) |
>
> Also make the `GET` show a confirm button and consume the link only on the `POST`. Some email scanners open links automatically and would otherwise use them up.
>
> **Trade-off:** binding to the requesting browser is stronger but fails when someone requests on a laptop and opens the email on a phone. If you allow that, record the remaining risk.
>
> **Why the method transferred:** none of these findings needed an OAuth term. Each came from asking which values must belong together.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| A value returning through the browser | Who started this, and can it be used twice? |
| A code being exchanged | What ties this code to this flow? |
| Keys or endpoints chosen from incoming data | Did the sender just choose its own judge? |
| An account lookup | Who is allowed to assert this identifier? |
| A tenant or user ID in a URL, header, or `state` | Why not take it from the server's own record? |
| A successful sign-in followed by a query | Where is the authorization decision? |

**Core invariant, in one sentence:** the browser, flow, code, issuer, token, account, tenant, and data must all belong to the same story, on every path.

**Common error traps**

- A valid signature from the wrong signer is still the wrong signer.
- `state` ties the return to a browser. PKCE ties the code to the flow. Neither picks the right account.
- A client secret does not stop code injection when your own backend does the redeeming.
- Authentication says who. Authorization says what. Passing the first grants nothing by itself.
- Signature-only JWTs do not remove the need for revocation state. They delay revocation until expiry.
- A library performs checks. You choose what "correct" means.
