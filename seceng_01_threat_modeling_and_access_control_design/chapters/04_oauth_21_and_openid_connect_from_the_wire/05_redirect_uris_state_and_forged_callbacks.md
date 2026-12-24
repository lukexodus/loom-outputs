## Redirect URIs, state, and Forged Callbacks

### Advance Organizer

**Where this sits.** You have traced the authorization code flow. The app sends your browser to the authorization server (the service that logs you in and asks for consent). That server sends the browser back with a one-time **code**, and the app trades the code for tokens.

**Refreshers.**

- **PKCE** (ch04.it04): whoever redeems a code must present the secret *verifier* matching the *challenge* sent when that flow started.
- **Origins, sites, and CSRF** (ch00.it03): another site can make your browser send a request to an app, and the browser may attach your cookies automatically.

**The problem solved here.** The trip back from the authorization server is an ordinary browser request to an ordinary URL. Two questions decide whether it is safe:

1. **Where** may the code be sent?
2. **Whose** flow does an arriving code answer?

> [!question] Entry Prediction  
> TaskBoard uses PKCE. Its authorization server accepts any return address that starts with `https://taskboard.example/`. Can an attacker still get a victim's calendar data? Choose one and write down your reason.
>
> A. No, because PKCE makes a stolen code useless.  
> B. No, because the code can only go to TaskBoard's own domain.  
> C. Yes.

> [!check]- Answer & Why  
> **C**, given two conditions shown in Trace 2 below: some page on the domain passes the code onward, and the attacker can redeem it.
>
> PKCE checks that the redeemer knows the verifier for *this flow*. If the attacker **started** the flow by sending the victim a crafted link, the attacker chose the challenge and holds the verifier. B fails because "on our domain" does not mean "stays on our domain."

### Concrete-to-Abstract Model

#### Trace 1: the honest round trip

The **redirect URI** is the return address for the code. The request handler at that address is called the **callback**. Values after `?` in a URL are its **query parameters**.

```http
GET /authorize?response_type=code&client_id=taskboard
    &redirect_uri=https%3A%2F%2Ftaskboard.example%2Fcallback
    &scope=calendar.read%20calendar.write
    &state=Qm7x...&code_challenge=E9Me...&code_challenge_method=S256 HTTP/1.1
Host: login.idp.example

HTTP/1.1 302 Found
Location: https://taskboard.example/callback?code=Splx...&state=Qm7x...
```

`302` with a `Location` header tells the browser to go to that URL. `client_id` names the app. `%3A` and `%2F` are URL-safe spellings of `:` and `/`.

#### Trace 2: a loose rule leaks the code

TaskBoard also has a link forwarder, `/go?to=...`. It sends the browser to whatever `to` says and copies along any other query parameters.

An endpoint that forwards browsers to a destination taken from the request, without restricting it, is an **open redirect**.

The attacker sends the victim this link:

```http
https://login.idp.example/authorize?response_type=code&client_id=taskboard
  &redirect_uri=https%3A%2F%2Ftaskboard.example%2Fgo%3Fto%3Dhttps%3A%2F%2Fevil.example%2Fc
  &scope=calendar.read%20calendar.write
  &code_challenge=<hash of the ATTACKER's verifier>&code_challenge_method=S256
```

The victim is already signed in at the provider and has a stored grant for TaskBoard, so no consent screen need appear.

```http
HTTP/1.1 302 Found          (from the provider)
Location: https://taskboard.example/go?to=https%3A%2F%2Fevil.example%2Fc&code=VICTIM_CODE

HTTP/1.1 302 Found          (from TaskBoard's /go)
Location: https://evil.example/c?code=VICTIM_CODE
```

The attacker now sends `VICTIM_CODE`, their own verifier, and the same `/go` redirect URI to the **token endpoint** (the server-to-server address that trades codes for tokens):

```json
{ "access_token": "…", "token_type": "Bearer", "expires_in": 600,
  "scope": "calendar.read calendar.write" }
```

**Assumption ledger.**

- `/go` copies the extra parameters. A forwarder that drops them would not leak the code this way.
- This token request needs no secret held by TaskBoard's server. If it did, the attacker could not redeem the code directly, which changes the attack path. Do not treat that as permission to loosen the redirect rule.

**The repair is exact redirect URI matching:** the provider accepts a `redirect_uri` only if it is character-for-character one of the addresses registered in advance.

```python
if request.redirect_uri not in client.registered_redirect_uris:   # a set of full strings
    return error_page(400)      # show an error; do NOT redirect to the rejected address
```

No "starts with", no "ends with", and no wildcards (`*`, meaning "anything goes here").

#### Trace 3: a forged callback

Now keep the redirect URI perfectly correct. TaskBoard's **Connect calendar** button starts a flow, but its callback accepts any code that arrives.

```mermaid
sequenceDiagram
    participant A as Attacker browser
    participant I as Provider
    participant V as Victim browser
    participant T as TaskBoard
    A->>I: Sign in with ATTACKER account and consent
    I-->>A: 302 to /callback with code=ATTACKER_CODE
    Note over A: Attacker stops here and copies the URL
    A->>V: Lure victim to open that URL
    V->>T: GET /callback with ATTACKER_CODE plus victim cookie
    T->>I: Exchange ATTACKER_CODE
    I-->>T: Tokens for ATTACKER calendar
    Note over T: Saved under the VICTIM's TaskBoard account
    T->>I: Later, writes victim meetings into attacker calendar
```

This is **login CSRF**: a forged request that completes a sign-in or account connection in the victim's browser using the **attacker's** external account.

| Feature the callback serves | What the victim ends up with | What the attacker gains |
| --- | --- | --- |
| Sign in | Logged in to the attacker's account | Reads whatever the victim types or uploads there |
| Connect calendar | Attacker's calendar on the victim's account | Receives the victim's meetings |
| Add this provider as a way to sign in | Attacker's provider login on the victim's account | Can sign in as the victim |

**Why `SameSite=Lax` does not stop it.** Lax cookies travel on a cross-site *top-level GET navigation*, meaning the whole page moves to a new URL. The honest return from the provider is exactly that kind of request, so your app needs the cookie to arrive. The forged link looks the same to the browser.

#### Binding the callback: `state`

The **`state` parameter bound to the browser session** is an unguessable random value that:

1. the app creates when *this browser session* starts a flow,
2. the app saves in that session and sends to the provider,
3. the provider returns unchanged on the callback, and
4. the app requires to match, **once**, before doing anything else.

```python
# start of flow
state = secrets.token_urlsafe(32)                 # random, unguessable
verifier = secrets.token_urlsafe(32)
session.pending[state] = Flow(verifier, expires_at=now() + 600)

# callback
flow = session.pending.pop(params.get("state"), None)   # look up AND remove
if flow is None or flow.expires_at < now():
    return reject(403)
tokens = exchange_code(params["code"], flow.verifier)
```

The attacker's callback carries the attacker's `state`, which is not in the victim's `session.pending`. The guard fails and no transition happens. For sign-in, this requires a session that exists *before* login, followed by session rotation at login.

#### The abstraction: two invariants

- **I1 (destination):** a code is sent only to an exact address registered for receiving it.
- **I2 (origin of the flow):** a callback changes session S only if it answers an unused, unexpired flow that S started.

| Attack | Exact matching | Session-bound `state` | PKCE, correctly enforced |
| --- | --- | --- | --- |
| Attacker-started flow leaks the victim's code (Trace 2) | **Stops it** | No: the attacker never visits your callback to redeem | No: the attacker chose the challenge |
| Forged callback with attacker's code (Trace 3) | No: the address is genuine | **Stops it** | Stops it, with conditions below |
| Code intercepted from an honest flow | Not sufficient | No | **Stops it** |

**What the standards say.** The current OAuth security best practice, RFC 9700, requires exact string matching of redirect URIs, with an exception for the port number in localhost addresses used by installed apps. For CSRF, an app that has made sure the provider supports PKCE may rely on PKCE's protection. Otherwise it needs single-use values in `state`, tied to the user's browser. [RFC 9700: BCP 240: Best Current Practice for OAuth 2.0 Security +2](https://www.rfc-editor.org/info/rfc9700/)

PKCE stops Trace 3 only if the verifier is stored **per session**, the provider **enforces** it, and the app **rejects callbacks with no pending flow**. Using both `state` and PKCE, stored in the same flow record, gives you a check that fails inside your own app before any token request.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: audit a multi-tenant "Connect Drive" feature

**Spec.** DocHub hosts many companies (tenants) at `<tenant>.dochub.example`. Tenants may publish their own pages, including scripts. The registered redirect rule is `https://*.dochub.example/*`. A nightly job exports each tenant's documents using connections selected by `tenant_id`.

```python
def callback(session, params):
    st = json.loads(b64url_decode(params["state"]))
    tokens = exchange_code(params["code"])
    db.execute("INSERT INTO drive_connections (tenant_id, user_id, refresh_token) "
               "VALUES (?, ?, ?)",
               [st["tenant_id"], session.user_id, tokens.refresh_token])
    return redirect(st["return_to"])
```

Assume the token exchange needs no DocHub secret and the provider accepts flows without PKCE.

**Step 1: check I1.** The wildcard admits tenant-written pages. A hostile tenant registers nothing new. It just names its own page as `redirect_uri`, and its script reads the code from the page address.  
*Why first:* if codes can leak, no callback logic can repair it, because the attacker may never call your callback.

**Step 2: check I2.** Nothing compares `state` with anything the session holds. An attacker's callback URL, opened by a victim, stores the attacker's Drive as the victim's connection.  
*Why:* the presence of a `state` parameter proves nothing. The **comparison with session data** is the control.

**Step 3: ask who supplied each value.** `tenant_id` comes from `state`. Base64url is encoding, so anyone can decode it, edit it, and encode it again. The attacker connects their own Drive with the victim company's `tenant_id`. The nightly job then copies that company's documents to it.  
*Why:* this is attacker-controlled input used as a server-verified fact. The session establishes *who* the user is, but no code checks whether that user may act for that tenant.

**Step 4: check where the browser goes next.** `return_to` is also attacker-controlled, so the callback is an open redirect.

**Step 5: repair.** Register each tenant's full callback address, such as `https://acme.dochub.example/oauth/callback`, when the tenant is created.

```python
def start(session):
    require_permission(session.user_id, session.tenant_id, "connect_drive")
    state, verifier = secrets.token_urlsafe(32), secrets.token_urlsafe(32)
    session.pending[state] = Flow(
        verifier, tenant_id=session.tenant_id,        # from the server, not the URL
        redirect_uri=callback_uri_for(session.tenant_id),
        return_key="settings", expires_at=now() + 600)
    return redirect(authorize_url(flow=session.pending[state], state=state))

def callback(session, params):
    flow = session.pending.pop(params.get("state"), None)
    if flow is None or flow.expires_at < now():
        return reject(403)
    require_permission(session.user_id, flow.tenant_id, "connect_drive")   # check again
    tokens = exchange_code(params["code"], flow.verifier, flow.redirect_uri)
    save_connection(flow.tenant_id, session.user_id, tokens.refresh_token)
    return redirect(RETURN_PAGES[flow.return_key])    # fixed dictionary of destinations
```

**Step 6: write negative tests**, meaning requests that must be refused:

- a `redirect_uri` pointing at a tenant page, or differing by one trailing `/`
- a callback with no `state`, a used `state`, or another session's `state`
- a user without `connect_drive` permission in that tenant

**Residual risk.** Tenant scripts still share an origin with that tenant's callback. Serving tenant-written pages from a separate domain removes that shared trust.

#### Faded practice: you finish it

> [!question] Is this `state` check bound?  
> A sign-in callback uses a parameterized query, and PKCE is enforced by the provider:
>
> 
>
```python
row = db.execute("SELECT verifier FROM pending_flows WHERE state = ?",
                 [params["state"]]).fetchone()
if row is None:
    return reject(403)
tokens = exchange_code(params["code"], row.verifier)
log_in(session, tokens)
```
>
> The table columns are `state`, `verifier`, and `created_at`. Write (1) the attack as a request sequence and (2) the smallest sound repair.

> [!check]- Answer & Why  
> **Trace.** The attacker starts a flow, signs in with their own account, and stops before the callback. They send the victim the full URL containing `code_A` and `state_A`. The lookup finds `state_A`, fetches the **attacker's** verifier, and the exchange succeeds. The victim is now logged in as the attacker.
>
> **Why the controls fail.** The check asks "did *we* issue this state?" when it must ask "did *this session* start this flow?" PKCE passes because the server obligingly supplies the matching verifier. The parameterized query blocks SQL injection, which is a different threat.
>
> **Repair.** Add a `session_id` column, take its value from the session cookie, never from the URL, and consume the row in one step:
>
> 
>
```sql
DELETE FROM pending_flows
WHERE state = ? AND session_id = ? AND created_at > ?
RETURNING verifier;
```
>
> `RETURNING` hands back the deleted row, so two simultaneous callbacks cannot both use it. The third parameter is the oldest creation time you still accept.

#### Misconception repair: "Any URL on our own domain is a safe redirect target"

The claim assumes that everything on your domain keeps secrets. An address containing a code is readable or forwardable by whatever handles it:

| What lives on your domain | How the code escapes |
| --- | --- |
| Open redirect that preserves parameters | The server forwards it |
| Page loading an outside company's script | The script runs inside your page and can read the address |
| Tenant-written or user-written pages | The author's script reads it |
| Any page with XSS | The injected script reads it |
| Abandoned subdomain that someone else can take over (under a wildcard rule) | The new controller receives it directly |

The same-origin policy does not help when the hostile script is already running **inside** your origin. Home-made matching fails too: "starts with `https://taskboard.example`" also accepts `https://taskboard.example.evil.example/`.

**Replacement rule:** register only the specific callback addresses whose handlers you have reviewed.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causes  
> A teammate says: "We verify `state` carefully, so keeping the wildcard redirect is fine." In three or four sentences, explain why this is wrong, and why exact matching could not replace `state` either.

> [!check]- Answer & Why  
> `state` is checked by *your callback*. In a leak, the code goes elsewhere and the attacker may redeem it without ever calling your callback, so the check never runs. Exact matching controls **where** the provider sends codes. It does not control **who makes a browser visit** the genuine address later, so an attacker's code can still arrive there.
>
> A strong answer names both invariants: destination (I1) and flow origin (I2).

> [!question] 2. Audit an unfamiliar system  
> A web-based scheduling assistant lets a signed-in user connect a mailbox with scopes `mail.read mail.send`. Its redirect URI is matched exactly. The provider also accepts authorization requests that have no `code_challenge`.
>
> 
>
```python
# start: saves session["oauth_state"] and session["verifier"], then redirects

def callback(session, params):
    if "state" in params and params["state"] != session.get("oauth_state"):
        return reject(403)
    tokens = exchange_code(params["code"], session.get("verifier"))  # None is omitted
    save_mailbox(session["user_id"], tokens)
    nxt = params.get("next", "/home")
    if nxt.startswith("/"):
        return redirect(nxt)
    return redirect("/home")
```
>
> Find the violated invariant, give a counterexample trace with its preconditions, find the second flaw, and write the repair.

> [!check]- Answer & Why  
> **Violation: I2.** The guard rejects only a *wrong* state. A **missing** state skips the check, so it fails open.
>
> **Trace.**
>
> 1. The attacker starts a flow, removes `code_challenge` from the authorization request, and consents with the attacker's mailbox.
> 2. The attacker copies `/callback?code=A`, with `state` deleted.
> 3. A signed-in victim who has no pending flow opens it.
> 4. The guard is skipped, the verifier is `None`, and the provider accepts the exchange.
> 5. The attacker's mailbox is saved on the victim's account.
>
> **Preconditions:** the victim is signed in and can be lured to the link, and the provider accepts a code issued without a challenge (given).
>
> **Impact.** The assistant may send the victim's summaries from the attacker's mailbox, leaving copies there. It also reads attacker-written mail as if it were the user's own.
>
> **Second flaw: open redirect.** `//evil.example` starts with `/`, but browsers treat it as an address on another host.
>
> **Repair.**
>
> 
>
```python
flow = session.pending.pop(params.get("state"), None)
if flow is None or flow.expires_at < now():
    return reject(403)
tokens = exchange_code(params["code"], flow.verifier)
save_mailbox(session["user_id"], tokens)
return redirect(RETURN_PAGES.get(flow.return_key, "/home"))
```
>
> Negative tests: missing `state`, wrong `state`, replayed callback, and no pending flow. Each must be refused **before** any token request.

### Retention Anchors

**Core primitives**

- **Exact redirect URI matching:** full-string equality with a pre-registered address.
- **Session-bound `state`:** random, saved in this session, required, used once.
- **Login CSRF:** the victim's browser completes a flow with the attacker's account.
- **Open redirect:** your server forwards browsers wherever the request says.

**Causal edges**

- Loose matching + a page that leaks its address → the victim's code reaches the attacker.
- Attacker starts the flow → attacker knows the verifier → PKCE does not protect the victim.
- Callback not tied to the session → attacker's code is accepted in the victim's session.
- Missing value skips a check → the control fails open.

**Boundary conditions**

- Exact matching and `state` protect different things, so you need I1 and I2 both.
- PKCE covers forged callbacks only with a per-session verifier, provider enforcement, and rejection when no flow is pending.
- `SameSite=Lax` does not block a forged top-level GET callback.
- Neither control helps if hostile script can already act inside your callback's origin.
