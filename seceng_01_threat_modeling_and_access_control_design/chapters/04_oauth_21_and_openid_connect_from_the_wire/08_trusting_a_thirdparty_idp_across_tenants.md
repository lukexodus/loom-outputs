## Trusting a Third-Party IdP Across Tenants

### Advance Organizer

**Where you are:** Chapter 4, Unit 36 of 75. You can run an OpenID Connect (OIDC) login and validate the token. This unit asks what that valid token actually entitles someone to when **many customers share your app**.

**Refreshers:**

- **ID tokens:** an ID token tells your app who logged in, while an access token is for calling an API.
- **Callbacks:** exact redirect URI matching and a session-bound `state` stop forged or misdirected callbacks.
- **Trust boundaries:** on a call graph, a trust boundary is an edge where data arrives from something controlled by a different party.

**Terms used throughout:**

- An **identity provider (IdP)** is the server that signs users in and tells your app who they are. In OAuth terms it is the authorization server.
- A **tenant** is one customer's isolated slice of your app.

**The problem:** your invoicing app, Ledgerly, serves Acme and Globex. Each company connects **its own IdP**, so Globex's administrator controls a server whose signed statements your app accepts. What stops those statements from reaching Acme's data?

| New idea | Question it answers |
| --- | --- |
| Issuer pinning via discovery metadata | Which server is this, and which keys are its own? |
| Tenant-to-IdP binding | Which tenant may this server speak for? |
| Account linking | Which local account is this external person? |
| Mix-up defense | Which server did this login response come from? |

> [!question] Entry Prediction  
> Ledgerly's callback runs this code:
>
> 
>
```python
# Passes: signature (issuer's own keys), pinned algorithm,
# issuer is one of our configured IdPs, audience, expiry, nonce
claims = validate_id_token(token)
user = db.one("SELECT id, tenant_id FROM users WHERE email = $1",
              claims["email"])
sessions.create(user_id=user.id, tenant_id=user.tenant_id)
```
>
> Globex's administrator edits a user in Globex's own directory, then signs in. Ledgerly receives:
>
> 
>
```json
{
  "iss": "https://sso.globex.example",
  "sub": "g-7781",
  "aud": "ledgerly-at-globex",
  "email": "alice@acme.example",
  "email_verified": true,
  "nonce": "n-91c4",
  "exp": 1798200000
}
```
>
> Who is logged in, to which tenant, and which check should have stopped it?

> [!check]- Answer & Why  
> The administrator is logged in **as Alice, inside Acme's tenant**.
>
> Every token check passes honestly: Globex really did sign this token, for Ledgerly, just now. The flaw comes afterward. The code lets an email typed by Globex select an account, and lets that account select the tenant.
>
> `email_verified: true` does not help, because Globex wrote that claim too.

---

### Concrete-to-Abstract Model

#### Case: what arrives, and what it proves

Ledgerly sends Alice's browser to Acme's IdP:

```http
HTTP/1.1 302 Found
Location: https://login.acme-idp.example/authorize?response_type=code
  &client_id=ledgerly-at-acme
  &redirect_uri=https%3A%2F%2Fapp.example%2Fcallback%2Fcon_acme
  &scope=openid%20email&state=S1&nonce=N1
  &code_challenge=E9Mel...&code_challenge_method=S256
```

(The line breaks are for reading.) `scope=openid email` asks for an ID token and email claims. A scope controls **which claims you ask for**, not whether they are true.

When a signed ID token comes back, separate what you checked from what you merely believe:

| Claim | What your app can verify | What it takes on faith |
| --- | --- | --- |
| `iss` + signature | The holder of this issuer's key signed the token | The key has not been stolen |
| `aud`, `nonce`, `exp` | Meant for your app, this login, still fresh | Nothing significant beyond the signature |
| `sub` | It is the value this issuer sent | The issuer never gives it to a different person |
| `email`, `name`, `groups` | Only that the issuer said so | All of it |
| Any `tenant_id` or role claim | Only that the issuer said so | All of it |

**A valid signature proves who said something, not that it is true.** Across tenants, every claim from Globex's IdP is attacker-controlled input.

#### 1. Issuer pinning via discovery metadata

OIDC IdPs publish a **discovery document**, a JSON description of themselves at a standard path under the issuer URL:

```http
GET /.well-known/openid-configuration HTTP/1.1
Host: login.acme-idp.example

HTTP/1.1 200 OK
Content-Type: application/json

{
  "issuer": "https://login.acme-idp.example",
  "authorization_endpoint": "https://login.acme-idp.example/authorize",
  "token_endpoint": "https://login.acme-idp.example/token",
  "jwks_uri": "https://login.acme-idp.example/keys",
  "authorization_response_iss_parameter_supported": true
}
```

**Pinning** means storing the issuer string when the connection is set up and holding everything to it:

1. The document's `issuer` must exactly equal the URL you built the request from. Otherwise Globex's document could claim to be Acme.
2. The ID token's `iss` must exactly equal the stored issuer.
3. Signing keys come only from **that issuer's** `jwks_uri`, cached under `(issuer, kid)`, where `kid` is the key ID.
4. Never discover a server or fetch keys from a URL supplied by the incoming token.

Rule 3 matters. If all IdPs' keys share one cache indexed by `kid` alone, Globex can sign a token that says `"iss": "https://login.acme-idp.example"` with Globex's key, and it verifies.

You pin the issuer, not one particular key, so normal key rotation still works.

#### 2. Tenant-to-IdP binding

Pinning identifies the speaker. **Binding** is your own database record of which tenant that speaker represents.

| Connection | Tenant | Issuer | Organization value |
| --- | --- | --- | --- |
| `con_acme` | `t_acme` | `https://login.acme-idp.example` | (dedicated issuer) |
| `con_globex` | `t_globex` | `https://sso.globex.example` | (dedicated issuer) |

The tenant comes from **this row**. It never comes from a claim, an email domain, or a request field on the callback.

Some IdPs use **one issuer for many organizations**. Google is an example. There, `iss` alone does not identify a customer, so the binding must also require an organization claim such as Google's `hd`. Microsoft Entra supplies a directory ID in `tid`.

A login page may use the typed email domain to *choose* which connection to try. That is routing, not proof.

Whoever can edit this row can redirect a tenant's whole login. Its settings endpoint therefore needs strict authorization: only that tenant's administrators, only for their own row.

#### 3. Account linking

**Account linking** attaches an external identity to a local account. The external identity is the stable key you already know: issuer plus subject.

- **Unsafe:** "An account with this email exists, so this must be its owner."
- **Safe:** look up `(connection, sub)`. If there is no link, create a new account inside the bound tenant, or require proof of control of the existing account (for example, the user is already signed into it and confirms the link).

A real instance of the unsafe pattern was published in 2023 under the name **nOAuth**: apps matching users by Microsoft Entra's `email` claim could be taken over, because a directory administrator could set that value.

#### Structure and invariant

```mermaid
flowchart LR
  B["Browser"]
  subgraph ACME["Controlled by Acme"]
    A["Acme IdP"]
  end
  subgraph GLOBEX["Controlled by Globex: may be hostile"]
    G["Globex IdP"]
  end
  subgraph APP["Controlled by Ledgerly"]
    CB["Login callback"]
    DB[("Connections, links, users, invoices")]
    API["Invoice API"]
  end
  B --> CB
  A -->|"signed claims"| CB
  G -->|"signed claims"| CB
  CB -->|"resolve binding and link"| DB
  CB -->|"session: user and tenant"| API
  API -->|"filter by session tenant"| DB
```

The security invariant, for every session $s$ created through connection $c$:

$$
s.\text{tenant} = \text{bind}(c)\;\wedge\; s.\text{user} = \text{link}(c,\ \text{sub})\;\wedge\; \text{tenant}(s.\text{user}) = s.\text{tenant}
$$

In words: **an IdP's power ends at its own tenant's boundary.**

Inside that boundary it has great power. Acme's IdP can impersonate any Acme user linked to it. You cannot remove that while delegating login to it, so record it in the assumption ledger.

#### 4. Mix-up defense (issuer in the response)

The invariant covers sessions. A second attack steals an authorization code **before** any ID token is checked.

Assume Ledgerly uses one shared `/callback` for all IdPs and is registered at Acme as a public client. Globex's hostile authorization endpoint bounces Alice's browser onward to Acme.

```mermaid
sequenceDiagram
  participant U as Alice browser
  participant L as Ledgerly
  participant G as Globex IdP (hostile)
  participant A as Acme IdP (honest)
  U->>L: Lured to GET /t/globex/login
  L-->>U: 302 to Globex with state S and challenge for V
  Note over L: Remembers S and V as a Globex login
  U->>G: GET /authorize
  G-->>U: 302 to Acme with Acme client_id, same state and challenge
  U->>A: GET /authorize, Alice is already signed in
  A-->>U: 302 to /callback with code C, state S, iss of Acme
  U->>L: GET /callback
  L->>G: POST /token with code C and verifier V
  Note over G: Holds C and V, can redeem them at Acme
```

`state` matches because it is Alice's own. PKCE does not help here because Ledgerly hands the verifier to the attacker along with the code.

The defense is for the honest IdP to name itself in the authorization response (RFC 9207):

```http
GET /callback?code=C&state=S&iss=https%3A%2F%2Flogin.acme-idp.example HTTP/1.1
Host: app.example
```

Ledgerly expected `https://sso.globex.example`, so it rejects **before calling any token endpoint**. If the expected IdP's metadata advertises `iss` support, a missing `iss` is also rejected.

For IdPs without `iss` support, register a **distinct redirect URI per connection** and check that the response arrived on the expected one. A confidential client makes redeeming a stolen code harder, but it does not replace this check.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: repair Ledgerly's login

**Step 1: state the threat as a reachable violation.**

| Item | Entry |
| --- | --- |
| Invariant | Globex's IdP can never produce a session in Acme's tenant |
| Attacker capability | Controls every claim and endpoint of Globex's IdP |
| Precondition | Accounts are found by email, with no tenant restriction |
| Counterexample trace | Set email to Alice's, sign in, receive Alice's session |
| Control | Binding chooses the tenant, `(connection, sub)` chooses the user |
| Residual risk | Acme's own IdP, if compromised, can impersonate Acme users |

Notice that a checklist reading "validate signature, issuer, audience, expiry" was fully satisfied. Threat modeling found the bug by asking **how the invariant could become false**.

**Step 2: make the data model carry the binding.**

```sql
CREATE TABLE idp_connections (
  id        TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL REFERENCES tenants(id),
  issuer    TEXT NOT NULL,
  client_id TEXT NOT NULL,
  org_claim TEXT,                     -- NULL for a dedicated issuer
  org_value TEXT NOT NULL DEFAULT '',
  UNIQUE (issuer, org_value)
);

CREATE TABLE identity_links (
  connection_id TEXT NOT NULL REFERENCES idp_connections(id),
  subject       TEXT NOT NULL,
  user_id       TEXT NOT NULL REFERENCES users(id),
  PRIMARY KEY (connection_id, subject)
);
```

*Why:* the unique constraint stops two tenants from claiming the same identity source. `org_value` is an empty string rather than NULL because SQL unique constraints usually treat NULLs as distinct from each other.

Changing a connection's issuer must be forbidden, or must delete its links. Otherwise old subjects would be reinterpreted by a new server.

**Step 3: guard every transition.**

```python
def callback(request):
    pre = prelogin.pop(request.cookies.get("prelogin"))   # single use
    if pre is None or request.query.get("state") != pre.state:
        return reject(400)

    conn = db.connection(pre.connection_id)    # chosen BEFORE redirecting
    meta = pinned_metadata(conn.issuer)

    iss = request.query.get("iss")
    if iss is None and meta.get("authorization_response_iss_parameter_supported"):
        return reject(400)
    if iss is not None and iss != conn.issuer:            # mix-up guard
        return reject(400)
    if request.path != f"/callback/{conn.id}":            # mix-up guard
        return reject(400)

    tokens = redeem_code(meta["token_endpoint"], conn,
                         request.query["code"], pre.verifier)
    claims = validate_id_token(
        tokens["id_token"], keys=keys_for(conn.issuer),   # this issuer only
        algorithms=["RS256"], issuer=conn.issuer,
        audience=conn.client_id, nonce=pre.nonce)

    if conn.org_claim and claims.get(conn.org_claim) != conn.org_value:
        return reject(403)

    user = db.one("""
        SELECT u.id FROM identity_links l
        JOIN users u ON u.id = l.user_id
        WHERE l.connection_id = $1 AND l.subject = $2
          AND u.tenant_id = $3""",
        conn.id, claims["sub"], conn.tenant_id)
    if user is None:
        return require_invitation_or_proof(conn, claims)

    sid = sessions.create(user_id=user.id, tenant_id=conn.tenant_id,
                          connection_id=conn.id)          # fresh session ID
    return redirect_home(sid)   # HttpOnly, Secure, SameSite cookie
```

| Step in the code | Why it is there |
| --- | --- |
| `conn` read from the pre-login record | The response cannot choose its own rules |
| Issuer and path checks before `redeem_code` | A code is never sent to the wrong server |
| `keys_for(conn.issuer)` | One IdP cannot sign as another |
| Tenant filter in the link query | A bad link row still cannot cross tenants |
| `connection_id` kept in the session | Disconnecting an IdP can end its sessions |

The pre-login cookie should be `HttpOnly`, `Secure`, and `SameSite=Lax`. `Lax` lets it accompany the top-level redirect back from the IdP.

**Step 4: replay the attack.** Globex's token passes validation for `con_globex`. The link query looks for `(con_globex, g-7781)` within `t_globex`. Alice's email is never used to find an account, so no path leads to her session.

#### Faded step: one issuer, two customers

Initech and Umbra both use `https://id.shared-idp.example`. Ledgerly has one `client_id` there. Their organization values are `org_111` and `org_222`. New users are created automatically on first login.

> [!question] Fill the missing guard  
> An Umbra employee starts at `/t/initech/login`.
>
> 
>
```python
conn = db.connection(pre.connection_id)     # Initech's connection
claims = validate_id_token(...)             # passes
if ______________________________:
    return reject(403)
user = find_or_create_user(conn, claims["sub"])
```
>
> Write the condition, and say what happens without it.

> [!check]- Answer & Why
>
> 
>
```python
claims.get("org_id") != conn.org_value      # conn.org_claim == "org_id"
```
>
> Without it, the Umbra employee becomes a **new member of Initech**. Issuer, keys, and audience are identical for both customers, so none of those checks can tell them apart.
>
> Using `.get` makes a missing claim fail closed. For a shared issuer, connection setup must also require a non-empty organization claim and value, taken from a verified administrator login and not typed into a form.

#### Misconception repair

**"Any token from a trusted identity provider belongs to the right tenant."** It does not. "Trusted" is not one global property. Globex's IdP is trusted to speak **about Globex's users, inside Globex's tenant**. With a shared issuer, even the right provider can hand you the wrong customer's user.

| Related shortcut | Why it fails |
| --- | --- |
| "`email_verified` makes email safe to match" | The IdP asserting the email also asserts the flag |
| "Login succeeded, so access is allowed" | Authentication identifies the user, while each request still needs a tenant, role, and object decision |
| "Disconnecting the IdP ends access" | Existing sessions or tokens survive unless server-side state removes or denies them |

A JWT verified without any server lookup stays acceptable until it expires. If disconnection must take effect immediately, your app needs revocation state.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A reviewer says: "We validate `iss` in the ID token, so we are already protected against mix-up." Why is this wrong?

> [!check]- Answer & Why  
> It happens too late. In a mix-up, the app sends the code and verifier to the hostile token endpoint **in order to obtain** an ID token. By the time there is an `iss` claim to inspect, the secrets have leaked. The hostile server may return any token or an error.
>
> The app must identify the responding server from the authorization response (the `iss` parameter or a per-connection redirect URI) and compare it with the server it remembered **before** redeeming the code.

> [!question] 2. Apply it to a new design  
> A project tool allows consultants to belong to several tenants:
>
> - `users(id, email)` is global, and `memberships(user_id, tenant_id, role)` lists access.
> - The callback correctly pins the issuer and binds the connection to a tenant.
> - If no `(connection, sub)` link exists, it auto-links by email, **but only to a user who is a member of the bound tenant**.
> - The session stores `user_id`. A menu switches between all of that user's tenants.
>
> Consultant Cara belongs to Acme and Globex. Give a counterexample trace and the smallest sound redesign.

> [!check]- Answer & Why  
> **Trace:**
>
> 1. Globex's administrator issues a token with a new `sub` and Cara's email.
> 2. Cara is a Globex member, so the filtered email lookup succeeds and links that identity to her global account.
> 3. The session holds only `user_id`.
> 4. The administrator picks Acme from the menu and reads Acme's data.
>
> **Why the filter was not enough:** it checked how the session was *entered*, not what the session can *reach*.
>
> **Redesign:**
>
> - Store `tenant_id` and `connection_id` in the session, and authorize every request against that tenant.
> - Switching to Acme requires a login through Acme's connection.
> - Replace email auto-linking with a link confirmed by someone who already controls the account.
> - Do not let a tenant-scoped session change global account settings such as email or linked identities.
>
> The invariant must hold on **every path**, including tenant switching, invitations, account recovery, and any second login endpoint.

---

### Retention Anchors

**Core primitives**

- **Pinned issuer:** a stored exact string that fixes the discovery data and keys.
- **Binding:** your record of which tenant an issuer (plus organization value, if shared) may speak for.
- **Link:** `(connection, sub)` to one local user. Email is a description, not a key.
- **Response issuer:** tells you where an authorization code came from before you send it anywhere.

**Causal edges**

- Matching by email → the IdP chooses the account → cross-tenant takeover.
- Merged key cache → one IdP can sign as another → the issuer check becomes meaningless.
- Several IdPs without a response-source check → code sent to the wrong server.
- Session not fixed to a tenant → a narrow login gains access to broader memberships.

**Boundary conditions**

- A tenant's IdP can still impersonate that tenant's own users. This is accepted trust, not something token validation removes.
- A shared issuer requires an organization check in addition to `iss`.
- Binding protects login. Every later query and action still needs tenant-scoped authorization.

**The one question to ask of any IdP integration:** *If this customer's IdP lies about everything, what can it reach?* The correct answer is "only its own tenant."
