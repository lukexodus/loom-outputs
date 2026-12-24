## OpenID Connect: ID Tokens Are Not Access Tokens

### Advance Organizer

**Where you are.** You can already run the authorization code flow and validate a signed token. This unit adds the piece that turns "this app may call an API" into "this app knows who logged in."

**Two refreshers.**

- *Authorization code flow (ch04.it03):* the browser carries a short-lived code back to the app, and the app's server swaps that code, plus its code verifier, for tokens over the back channel.
- *Token validation (ch03.it03):* accept a signed token only after checking the pinned algorithm, signature, issuer, audience and expiry.

**The problem.** OAuth answers "what may this app do at this API?" It was not designed to tell the app who the person is. **OpenID Connect (OIDC)** is a standard layer on top of OAuth that adds that answer, as a second token.

**Words used below.**

- An **identity provider (IdP)** is an authorization server that also logs the person in and vouches for who they are.
- A **claim** is one field in a token's payload.
- An **ID token** is a signed JWT in which the IdP tells one particular client application that a person logged in.

This unit covers only tokens that start with a person logging in. How programs get tokens with no person present belongs to later units.

> [!question] Entry Prediction  
> Your Notes API checks a token's signature, issuer and expiry, but not its audience. It reads `sub` (the user's identifier) to decide whose notes to return. This IdP gives a user the same `sub` in every app.
>
> Alice signs in to an unrelated app, QuizFun, using the same IdP. She approves sign-in only. QuizFun's developer takes her ID token and sends it to your Notes API.
>
> What happens, and why? Commit to an answer before opening the next block.

> [!check]- Answer & Why  
> The API returns Alice's notes. The signature is real, the issuer is right, the token is unexpired, and `sub` names Alice. Every check the API performs passes.
>
> The one fact that would expose the problem is `aud`, which says the token was issued **to QuizFun**. Alice never agreed to let QuizFun read her notes. A valid signature proves who wrote a token, not who it was written for.

### Concrete-to-Abstract Model

#### Step 1: One login on the wire

Notes is a web app using the backend-for-frontend pattern: its server is the client, and the browser only ever holds a session cookie.

The server sends the browser to the IdP. The scope `openid` is what asks for an ID token.

```http
GET /authorize?response_type=code
    &client_id=notes-web
    &redirect_uri=https%3A%2F%2Fapp.notes.example%2Fcallback
    &scope=openid%20email%20notes.read
    &state=s-4Hd8
    &nonce=n-7Qk2xV9pLm
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: login.example-idp.com
```

The consent screen turns those scopes into words for Alice:

| Scope | Alice is approving | Where the effect shows up |
| --- | --- | --- |
| `openid` | "Sign you in" | An ID token is issued |
| `email` | "See your email address" | Email claims become available to the app |
| `notes.read` | "Read your notes" | The access token permits reading at the Notes API |

After Alice approves, the browser returns with a code, and the server exchanges it:

```http
POST /token HTTP/1.1
Host: login.example-idp.com
Authorization: Basic <notes-web client credentials>
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=Xy9aQ&redirect_uri=https%3A%2F%2Fapp.notes.example%2Fcallback&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token": "eyJ...",
  "id_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 600
}
```

#### Step 2: Open both tokens

You learned to read a JWT payload in ch03.it02. Read `aud` first.

**ID token**

```json
{
  "iss": "https://login.example-idp.com",
  "sub": "a1f3c9",
  "aud": "notes-web",
  "iat": 1798185600,
  "exp": 1798185900,
  "nonce": "n-7Qk2xV9pLm",
  "email": "alice@acme.example",
  "email_verified": true
}
```

**Access token** (this IdP happens to use a JWT)

```json
{
  "iss": "https://login.example-idp.com",
  "sub": "a1f3c9",
  "aud": "https://api.notes.example",
  "iat": 1798185600,
  "exp": 1798186200,
  "client_id": "notes-web",
  "scope": "notes.read"
}
```

Both come from the same issuer, about the same person, and may be signed with the same key. They differ in who they are for.

| Question | ID token | Access token |
| --- | --- | --- |
| Who is meant to read it? | The client (`notes-web`) | The resource server (Notes API) |
| What does it say? | "This person logged in to you" | "The bearer may do these things here" |
| Does the client inspect it? | Yes, it must validate it | No, the client just passes it along |
| Is it sent to the API? | No | Yes |
| Format | Always a JWT | A JWT or an opaque token |

#### Step 3: The structure

```mermaid
flowchart LR
  IdP["Identity provider"]
  B["Browser"]
  W["notes-web server (client)"]
  API["Notes API (resource server)"]
  DB[("Multi-tenant database")]

  IdP -->|"ID token, aud = notes-web"| W
  IdP -->|"access token, aud = Notes API"| W
  W -->|"session cookie only"| B
  W -->|"access token only"| API
  API -->|"query limited to the user's tenants"| DB
```

The ID token stops at the client. Only the access token crosses to the API.

#### Step 4: The invariants

A threat is a reachable violation of something that must always be true. Here are the two things that must be true on every path:

1. **API invariant:** the Notes API acts only on an access token issued for the Notes API.
2. **Login invariant:** `notes-web` creates a session only from an ID token issued to `notes-web`, in answer to this login attempt.

#### The nonce: tying an ID token to one login

A **nonce** is a random, hard-to-guess value the client creates for each login. The client stores it with the pre-login session and sends it in the authorization request. The IdP copies it into the ID token, and the client checks that the two match.

Without it, a genuine ID token from a *different* login of the same app would pass every other check.

The three per-login values do different jobs:

| Value | Who checks it | What it ties together |
| --- | --- | --- |
| `state` | Client, at the callback | The redirect response to this browser session |
| Code verifier and challenge (together called PKCE) | IdP, at the token endpoint | The code to whoever started the flow |
| `nonce` | Client, inside the ID token | The ID token to this login attempt |

#### The stable identity key: who is this, next year?

Your database needs to recognize Alice on every future login. The **stable identity key** is the pair `(iss, sub)`.

- `sub` is the IdP's identifier for a person. It is never reassigned within that issuer.
- `iss` is needed because `sub` is unique only *within* one issuer. Two IdPs can each have a user `1001`.

```sql
CREATE TABLE user_identities (
  issuer   TEXT NOT NULL,
  subject  TEXT NOT NULL,
  user_id  TEXT NOT NULL,
  PRIMARY KEY (issuer, subject)
);

CREATE TABLE memberships (
  user_id    TEXT NOT NULL,
  tenant_id  TEXT NOT NULL,
  role       TEXT NOT NULL,
  PRIMARY KEY (user_id, tenant_id)
);
```

The key tells you **who** the person is. The `memberships` table tells you **what they may reach**. A perfect login by someone with no membership row should open nothing.

One boundary: some IdPs give the same person a different `sub` in each application. The key is still stable, but the `sub` your API sees may differ from the one your web app sees. Check your provider's documentation. The examples here assume they match.

### Worked → Faded Practice + Misconception Repair

#### Worked example: finishing a login

The job is to turn an ID token into a session without breaking the login invariant. This runs in the `notes-web` server after the token response arrives. `verify_signature` stands for your ch03.it03 check with a pinned algorithm and the IdP's JWKS.

```python
def complete_login(id_token, pre_login):
    # 1. Authentic?
    claims = verify_signature(id_token, ["RS256"], IDP_JWKS)

    # 2. From the IdP we expect?
    if claims["iss"] != EXPECTED_ISSUER:
        return reject()

    # 3. Issued to this app?
    aud = claims["aud"]                      # a string or a list
    audiences = [aud] if isinstance(aud, str) else aud
    if audiences != [CLIENT_ID]:             # "notes-web", nothing else
        return reject()

    # 4. Still fresh?
    if now() >= claims["exp"] + LEEWAY:
        return reject()

    # 5. Answer to THIS login attempt?
    expected = pre_login.pop("nonce", None)  # single use
    if expected is None or claims.get("nonce") != expected:
        return reject()

    # 6. Who is this in our database?
    user_id = find_user(claims["iss"], claims["sub"])
    if user_id is None:
        return reject()                      # deny by default

    # 7. Start a new session
    return create_session(user_id)           # fresh session ID
```

| Step | Why it exists | What breaks without it |
| --- | --- | --- |
| 1 | Claims are only attacker-supplied text until verified | Anyone can write any `sub` |
| 2 | A `sub` means something only relative to its issuer | Another issuer's user can collide with yours |
| 3 | The token must be about a login to *you* | A login at QuizFun becomes a login at Notes |
| 4 | Limits how long a leaked token is usable | Old tokens keep working |
| 5 | Ties the token to the browser that started this login | A token from another login is accepted |
| 6 | Uses the key that never moves to another person | A lookup by email can find the wrong account |
| 7 | Replaces the pre-login session ID | A session ID planted before login stays valid |

Requiring exactly one audience is a deliberately strict default. If your IdP adds other audiences, allow them only if you have a specific reason to trust each one.

After step 7, the ID token's job is done. The browser uses your session cookie. If the IdP disables Alice an hour later, this session does not notice on its own. Your server needs state it can revoke, and a signed JWT does not remove that need.

#### Faded step: guard the API

> [!question] Fill in A, B and C  
> The same validation skeleton now protects `GET /notes/{id}`. Complete the three blanks so the API invariant holds, the granted scope is enforced, and one tenant cannot read another's note.
>
> 
>
```python
def get_note(access_token, note_id):
    claims = verify_signature(access_token, ["RS256"], IDP_JWKS)
    if claims["iss"] != EXPECTED_ISSUER or now() >= claims["exp"] + LEEWAY:
        return 401

    aud = claims["aud"]
    audiences = [aud] if isinstance(aud, str) else aud
    if ____A____:
        return 401

    if ____B____:
        return 403

    user_id = find_user(claims["iss"], claims["sub"])
    row = db.query_one(
        "SELECT n.body FROM notes n "
        "JOIN memberships m ON m.tenant_id = n.tenant_id "
        "WHERE n.id = ? AND ____C____",
        (note_id, user_id))
    return (200, row) if row else 404
```

> [!check]- Answer & Why  
> **A:** `"https://api.notes.example" not in audiences`  
> The API looks for *its own* identifier. An ID token carries `notes-web`, so it is rejected here.
>
> **B:** `"notes.read" not in claims.get("scope", "").split()`  
> Scope limits what this client was granted. Splitting on spaces avoids accidental partial-text matches.
>
> **C:** `m.user_id = ?`  
> The note comes back only if the caller belongs to the note's tenant. Without this, any logged-in user could change the ID in the URL and read another tenant's note (IDOR).
>
> Notice the layers. A and B judge the token. C judges this user against this object. Passing A and B says nothing about C.

#### Misconception 1: "An ID token works as proof of access"

**Why it is tempting:** it is signed, it names the user, and sending it to the API often "just works" in testing.

**Counterexample trace** against the API invariant:

1. Alice signs in to QuizFun and approves sign-in only.
2. QuizFun receives an ID token with `aud: "quizfun"` and `sub: "a1f3c9"`.
3. QuizFun sends `GET /notes/17` with `Authorization: Bearer <that ID token>`.
4. An API that skips the audience check finds Alice and returns her note.

**Repair:** require the API's own audience. Also register clients and APIs under different identifiers, so `aud` can tell them apart. Some providers additionally mark JWT access tokens with `typ: at+jwt` in the header, which an API can require.

#### The reverse mistake: "An access token proves who is logging in"

Suppose Notes adds a mobile login endpoint:

```http
POST /mobile-login HTTP/1.1
Host: app.notes.example
Content-Type: application/json

{"access_token": "eyJ...issued-to-quizfun..."}
```

The server presents that token to the IdP's profile endpoint (OIDC calls it UserInfo), which replies with `sub: "a1f3c9"`. The server then creates a session for Alice.

QuizFun's developer is now logged in to Notes **as Alice**. The profile reply proves the token can fetch Alice's profile. It does not prove that Alice is the one calling, or that she was logging in to Notes.

This is a **confused deputy**: a component with real power is tricked into using it for the wrong party.

**Repair:** never create a session from a bare access token. Have your server run the code exchange itself and validate the resulting ID token as above.

#### Misconception 2: "Email is a safe permanent user identifier"

**Counterexample trace:**

| When | Event | `sub` | `email` |
| --- | --- | --- | --- |
| January | Alice Reyes joins Acme and stores private notes | `a1f3c9` | `alice@acme.example` |
| June | She leaves the company |  |  |
| September | Acme gives the address to new hire Alice Tan | `7be204` | `alice@acme.example` |

A lookup by email hands Alice Tan her predecessor's account, including its roles. A lookup by `(iss, sub)` sees a new person.

It fails the other way too: if someone's address changes after a name change, an email lookup loses their account.

`email_verified: true` means the IdP checked control of the address at some point. It does not promise the address will stay with that person. Use email for display and for sending messages, not as the login key.

### Exit Check (Production & Transfer)

> [!question] Exit 1: Explain the cause  
> An attacker steals the authorization code from Alice's login. In their own browser, they start a Notes login, then call the callback with **Alice's code** and **their own valid `state`**. Assume the IdP has a bug and does not enforce the code verifier.
>
> Which check stops the attacker, and why do the others pass?

> [!check]- Answer & Why  
> The **nonce** check stops it.
>
> - `state` passes because it is the attacker's own value in the attacker's own session.
> - The code exchange succeeds because of the IdP bug.
> - Signature, issuer, audience and expiry pass because this is a genuine, fresh ID token for `notes-web`.
> - The nonce inside it is the one from **Alice's** login. The attacker's pre-login session holds a different one, so the client rejects the token and discards everything in that token response.
>
> With a correctly working IdP, the code verifier check would have failed first. The nonce is a second, independent check made by the client.

> [!question] Exit 2: Review a new design  
> A multi-tenant invoicing product adds a third-party AI assistant, `helper-bot`, that answers questions about a user's invoices. The proposed design says:
>
> - The web app passes the user's ID token to `helper-bot`.
> - `helper-bot` sends it as a Bearer token to the Invoices API.
> - The API checks the signature, then runs `SELECT tenant_id, role FROM users WHERE email = ?` and grants whatever that role allows.
>
> Without looking back:
>
> 1. State the invariants this breaks.
> 2. Give a concrete way each break is reached.
> 3. Redesign it.

> [!check]- Answer & Why  
> **Break 1: the API accepts a token not issued for it.**  
> Invariant: the API acts only on an access token for the Invoices API. Because only the signature is checked, an ID token from any app using this IdP works, even an expired one. `helper-bot` also gets the user's **whole role**: if Alice is an admin, so is the assistant. No scope limits it, and Alice never approved that access.
>
> **Break 2: identity rests on email.**  
> Invariant: a request is tied only to the account of the person who authenticated. A reassigned address gives a new employee the former employee's tenant and role.
>
> **Redesign:**
>
> - Register `helper-bot` as its own client. It runs its own code flow, and the user consents to `invoices.read` only.
> - It receives an access token with `aud` set to the Invoices API and `client_id` set to `helper-bot`. It never receives the web app's ID token.
> - The API checks signature, issuer, audience, expiry and scope.
> - It finds the user by `(issuer, subject)`, then reads tenant and role from its own database.
> - It allows an action only if **both** the token's scope and the user's role permit it, on an object in the user's tenant.
> - Keep access tokens short-lived. Removing the grant should revoke the refresh token, but an already-issued JWT stays usable until expiry unless the API checks revocation state.
>
> **Why checking the signature was not enough:** it shows the IdP wrote the token. It says nothing about which app it was written for, what that app may do, or which invoice this user may see.

### Retention Anchors

**Core primitives**

- **ID token:** tells the client that a person logged in. Its audience is the client.
- **Access token:** permits actions at an API. Its audience is the resource server.
- **Nonce:** ties an ID token to one login attempt.
- **Stable identity key:** issuer plus subject.

**Causal edges**

- API skips the audience check → another app's ID token opens your data.
- Client treats an access token as a login → another app can sign in as your user.
- Client skips the nonce check → an ID token from a different login can be accepted.
- Accounts keyed by email → a reassigned address inherits the account.
- Login succeeds → you know *who*; tenant, role and object checks still decide *what*.

**Boundary conditions**

- A shared issuer and signing key make the two tokens look alike, so audience checks must separate them.
- An access token may be opaque. The client should not depend on reading it.
- `sub` may differ between applications at some IdPs.
- The ID token expiring or the IdP disabling a user does not by itself end your app's session.

**One question to ask of any token:** who was this issued to, and what is that party allowed to do with it?
