## PKCE: Proving You Started the Flow

### Advance Organizer

**Where you are:** Chapter 4 of 10 (OAuth 2.1 and OpenID Connect from the Wire), unit 32 of 75.

**What you already have:**

- **Authorization code flow:** the app sends your browser to the authorization server, gets back a one-time **authorization code** on its redirect URI, and swaps that code for tokens with a direct call.
- **Encoding and hashes:** anyone can reverse an encoding, but a cryptographic hash is a one-way fingerprint.
- **Decision functions:** check each failing condition, return early, and allow only if nothing failed.

**The problem:** the code travels through the browser (the front channel), where it can be copied or moved. The **token endpoint**, the server address that swaps codes for tokens, needs to tell *the party who started this login* apart from *anyone who holds the code*.

**PKCE** (said "pixy", short for Proof Key for Code Exchange) does this. The app makes up a secret at the start, shows only a fingerprint of it, and reveals the secret at the end.

### Entry Prediction

The login starts with this request. The `code_challenge` is a SHA-256 hash, written in base64url, of a secret string called the **code verifier**.

```http
GET /authorize?response_type=code&client_id=notes-web
    &redirect_uri=https://notes.example/callback&scope=notes.read
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: id.example
```

The authorization server answers after the user, Maria, logs in and consents:

```http
HTTP/1.1 302 Found
Location: https://notes.example/callback?code=c_7Qm2
```

> [!question] Entry Prediction  
> An attacker, Mallory, reads **both** messages in a log. For now, assume the token endpoint asks for no client password. Which request gets her a token?
>
> - A. The code alone
> - B. The code, with the challenge sent as `code_verifier`
> - C. The code, with the base64url-decoded challenge as `code_verifier`
> - D. None of these
>
> Commit to one and say why before opening the answer.

> [!check]- Answer & Why  
> **D.**
>
> - **A fails** because the server requires a verifier for a code that started with a challenge.
> - **B fails** because the server hashes whatever you send. The hash of the challenge is not the challenge.
> - **C fails** because decoding only recovers the 32 bytes of the *hash*. It does not recover the text that was hashed.
>
> Mallory has seen the fingerprint, not the thing that produced it.

### Concrete-to-Abstract Model

#### Case 1: Code interception (no PKCE)

**Code interception** means an attacker gets a copy of the code and redeems it herself.

Picture the phone version of the notes app. It has no built-in password, because anyone can unpack an installed app and read what is inside. It receives the code through a **custom URL scheme**, a link prefix such as `notesapp://` that a phone app registers to receive. A malicious app registers the same prefix.

| # | Who → whom | What happens |
| --- | --- | --- |
| 1 | Notes app → authorization server | Starts login (no challenge) |
| 2 | Server → phone | `302` to `notesapp://callback?code=c_7Qm2` |
| 3 | Phone → **malicious app** | Hands it the link |
| 4 | Malicious app → token endpoint | `code=c_7Qm2&client_id=notes-mobile` |
| 5 | Server → malicious app | `200` with Maria's access token |

#### Case 2: Code injection (no PKCE)

**Code injection** means the attacker puts a stolen code into *her own* session with the real app, so the app redeems it for her.

Now use the web app. It has a **client secret**, a password the authorization server issued to the app. Sending it is called **client authentication**: the app proves which app it is.

| # | Who → whom | What happens |
| --- | --- | --- |
| 1 | Mallory | Reads Maria's still-unused code `c_7Qm2` |
| 2 | Mallory → notes.example | Starts her own login |
| 3 | Mallory → notes.example | `GET /callback?code=c_7Qm2` with **her** session cookie |
| 4 | notes.example → token endpoint | Code plus the **valid** client secret |
| 5 | Server → notes.example | Maria's tokens |
| 6 | notes.example → Mallory | Maria's notes, shown in Mallory's session |

Mallory never learned the secret. The honest app used it on her behalf.

#### The mechanism

- **Code verifier:** a fresh random string that the client makes for **one** login and keeps to itself.
- **Code challenge:** the fingerprint of that string.

$$
\text{challenge} = \text{base64url}(\text{SHA-256}(\text{verifier}))
$$

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Client app
    participant A as Authorization server
    B->>C: Start login
    Note over C: Make a fresh verifier and keep it in this session
    C->>B: Redirect carrying the challenge
    B->>A: Front channel: authorize request with challenge
    Note over A: Log in user, store challenge with the new code
    A->>B: Redirect carrying the code
    B->>C: Front channel: code
    C->>A: Direct call: code and verifier
    Note over A: Does hash of verifier match the stored challenge?
    A->>C: Tokens only if it matches
```

| Value | Where it travels | Could a log reader see it? | Enough to redeem? |
| --- | --- | --- | --- |
| Code | Redirect URL | Yes | No |
| Challenge | Authorization URL | Yes | No |
| Verifier | Body of the token request, over TLS | Not from URL logs | Required, with the code |

#### The invariant

> **Security invariant:** tokens for a code go only to a caller who knows the secret created for the login that produced that code.

**Violation condition:** the token endpoint issues tokens for Maria's code to a request that does not carry the verifier from Maria's login.

| Control | What it contributes to the invariant |
| --- | --- |
| Fresh random verifier per login | Nobody can guess it, and two logins never share one |
| Only the hash goes through the front channel | Seeing the URL does not reveal the secret |
| Server stores the challenge with the code | The pairing is fixed before the code exists in the browser |
| Server compares on every redemption | A code on its own is useless |

A plain hash is enough here. A message authentication code would need a shared key, and a signature would need a key pair. PKCE needs neither, because the verifier itself is the secret.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: derive the challenge

| Step | Result | Why |
| --- | --- | --- |
| 1. Take 32 bytes from a secure random generator | `7418dfb4…53848d79` | 256 random bits cannot be guessed |
| 2. base64url them, dropping the `=` padding | `dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk` (verifier, 43 characters) | Safe to put in a web request |
| 3. SHA-256 the **verifier's text** | `13d31e96…cb70f9c3` (32 bytes) | Both sides hold the text, so both hash the text |
| 4. base64url those 32 bytes, no padding | `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM` | This is the challenge |

Two common bugs are hashing the random bytes from step 1 instead of the text, and sending the hash in hexadecimal. The values above are the published test example in RFC 7636 (the PKCE specification, Appendix B), so you can test your code against them.

```python
import base64, hashlib, hmac, re, secrets

def new_verifier():
    return secrets.token_urlsafe(32)          # 32 random bytes -> 43 characters

def s256(verifier):
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    return base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
```

The token request then carries the verifier:

```http
POST /token HTTP/1.1
Host: id.example
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=c_7Qm2&client_id=notes-web
&client_secret=<secret>
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

(Line breaks are for reading. OAuth 2.0 traces also repeat `redirect_uri` here, so send it if your server expects it.)

#### Worked example 2: write the server's comparison

`S256` is the name for the hash method above. A verifier must be 43 to 128 characters drawn from letters, digits, and `- . _ ~`.

```python
VERIFIER_RE  = re.compile(r"[A-Za-z0-9\-._~]{43,128}")
CHALLENGE_RE = re.compile(r"[A-Za-z0-9\-_]{43}")

# At the authorization endpoint, before any code is issued
def check_authorize(params):
    if params.get("code_challenge_method") != "S256":
        return "invalid_request"
    if not CHALLENGE_RE.fullmatch(params.get("code_challenge", "")):
        return "invalid_request"
    return "ok"

# At the token endpoint. record = what was stored when the code was issued.
# Client secret, where the app has one, is checked before this call.
def redeem(record, client_id, verifier, now):
    if record is None:
        return "invalid_grant"
    if record["used"] or now >= record["expires_at"]:
        return "invalid_grant"
    if record["client_id"] != client_id:
        return "invalid_grant"
    if record["challenge"] is None:
        return "invalid_request"
    if verifier is None or not VERIFIER_RE.fullmatch(verifier):
        return "invalid_request"
    if not hmac.compare_digest(s256(verifier), record["challenge"]):
        return "invalid_grant"
    record["used"] = True
    return "issue_tokens"
```

| Line of reasoning | Why |
| --- | --- |
| Missing method is rejected | In RFC 7636, an omitted method means `plain`, where the challenge *is* the verifier |
| Missing challenge is rejected | Otherwise an attacker could start a login without one and skip the check |
| Server hashes the input itself | It never trusts a hash computed by the caller |
| `compare_digest` | Compares without timing hints. The challenge is not secret, so this is a cheap good habit |
| `used` flag | One redemption only. In a real database, check and set it in one indivisible step |

A failed check returns `400 Bad Request` with a JSON body such as `{"error": "invalid_grant"}`.

**Replay both attacks.** The stored challenge for `c_7Qm2` is Maria's, `E9Mel…`.

- **Interception:** the malicious app has no verifier, so it gets `invalid_request`. A made-up one gets `invalid_grant`.
- **Injection:** notes.example sends the verifier from **Mallory's** session, `W-h7uZqhltDq8SBrCnbvaihqqXK0emVYTCU7PUfzqbQ`. It hashes to `0BVcTisX…`, which is not `E9Mel…`, so the result is `invalid_grant`.

#### Faded step: your turn

> [!question] Fill in the blanks, then predict
>
> 
>
```python
if not hmac.compare_digest( ______ , ______ ):   # blank 1
    return "invalid_grant"
______                                           # blank 2
return "issue_tokens"
```
>
> The record for `c_7Qm2` holds challenge `E9Mel…`, is unused, and has not expired. What does each request return, in order?
>
> 1. `code_verifier=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM`
> 2. `code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk`
> 3. Request 2, sent again
>
> Separately, what does `check_authorize` return for a request with a good challenge but no `code_challenge_method`?

> [!check]- Answer & Why  
> **Blank 1:** `s256(verifier), record["challenge"]`. Hash the fresh input and compare it with what was stored earlier.
>
> **Blank 2:** `record["used"] = True`. Without it, the same code and verifier work repeatedly.
>
> 1. `invalid_grant`: the server computes the hash of the challenge, which differs from the challenge.
> 2. `issue_tokens`: this is the string that produced the challenge.
> 3. `invalid_grant`: the code is spent.
>
> **Authorize request:** `invalid_request`. Accepting it would leave the method to a weak default.

#### Misconception 1: "Only mobile apps need PKCE"

PKCE was first published to protect mobile and similar apps that cannot keep a password. But Case 2 ran against a **server-side web app with a valid secret**, and only the verifier check stopped it.

OAuth 2.1 reflects this. It is still a draft (number 17, October 2026), not a finished standard. Under it, taking part is the default duty of every client, and insisting on it is the duty of every authorization server. There is one narrow exception, for certain apps that authenticate themselves and have another per-login safeguard covered later. Treat PKCE as required. The draft also bans the `plain` method outright. [datatracker.ietf.org](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1)[datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)

#### Misconception 2: "PKCE replaces the client secret"

The two checks answer different questions:

- **Client secret:** *Which registered app is calling?*
- **PKCE:** *Does this caller hold the secret made when this login started?*

Here is the counterexample. Mallory writes her **own** authorization URL using `client_id=notes-web` and **her** challenge, gets Maria to approve it, and captures the resulting code. PKCE alone accepts Mallory's verifier, because she really did start that login.

| Server checks | Mallory redeems that code herself | Mallory injects a code from Maria's normal login into her own session |
| --- | --- | --- |
| Secret only | Blocked | **Succeeds** |
| PKCE only | **Succeeds** | Blocked |
| Both | Blocked | Blocked |

An app that can keep a secret should use both. For apps that cannot, controlling where the code is delivered matters, which is the next unit.

#### What PKCE still leaves open

| Assumption or gap | If it fails |
| --- | --- |
| The verifier is new and random for each login | Injection can work again |
| The attacker cannot run code inside the client | A cross-site scripting attacker can act from within the app |
| Issued tokens stay private | A stolen bearer token can be replayed, and PKCE is not involved |
| The API makes its own authorization decisions | A valid login alone says nothing about which tenant's or user's notes may be read |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In Case 2 with PKCE, the app sends a valid client secret and a real, well-formed verifier. In two or three sentences, why does Maria's code still fail?

> [!check]- Answer & Why  
> Maria's code was stored with the hash of the verifier from **Maria's** login. The app, acting for Mallory's session, sends the verifier from **Mallory's** login. The two hashes differ, so the server returns `invalid_grant`. The secret only identifies the app, which was honest all along. The verifier identifies the particular login.

> [!question] 2. Audit an unfamiliar design  
> Ledgerly is a web service used by many companies (tenants). Its review notes say "PKCE: enabled, S256 enforced."
>
> 
>
```python
VERIFIER = new_verifier()          # runs once, when the web server starts

def start_login(session):
    session["verifier"] = VERIFIER
    return authorize_url(code_challenge=s256(VERIFIER))
```
>
> After login, the API runs `SELECT id, title FROM documents WHERE tenant_id = ?`, using the tenant of the token's user. Mallory works at tenant B and can read unused codes belonging to Maria at tenant A.
>
> Write the attack trace, name the broken invariant, give the fix, and say whether the `WHERE` clause protects tenant A.

> [!check]- Answer & Why  
> **Trace**
>
> 1. Maria starts a login. Her code is stored with `s256(VERIFIER)`.
> 2. Mallory reads that code before it is redeemed.
> 3. Mallory starts her own login, and her session receives the **same** `VERIFIER`.
> 4. She calls Ledgerly's callback with Maria's code and her own session cookie.
> 5. Ledgerly sends the code, its secret, and `VERIFIER`. The hashes match.
> 6. Mallory's session now holds Maria's tokens, and the API returns tenant A's documents.
>
> **Broken invariant:** the secret must belong to the one login that produced the code. Here every login shares it, so it distinguishes nobody.
>
> **Fix:** call `new_verifier()` inside `start_login`, store it in that server-side session, and delete it after use. Add a negative test: a code from session 1 redeemed through session 2 must fail.
>
> **The `WHERE` clause does not help.** It faithfully filters to Maria's tenant, because the system now believes the caller is Maria. Tenant filtering cannot repair a wrong identity.
>
> **Why the review missed it:** "PKCE enabled" confirms that a feature exists, which is false assurance. Threat modeling asks whether any sequence of requests can break the invariant.

### Retention Anchors

**Core primitives**

- **Verifier:** fresh random secret, one per login, sent only to the token endpoint.
- **Challenge:** `base64url(SHA-256(verifier))`, safe to show in the front channel.
- **Comparison:** `s256(presented_verifier) == challenge_stored_with_this_code`.

**Causal edges**

- Fresh per login → a verifier from one session cannot redeem another session's code.
- One-way hash → seeing the challenge does not yield the verifier.
- Challenge bound to the code → a stolen or swapped code fails to redeem.
- Enforced by the server → a client cannot opt out by leaving values off. The draft requires a verifier exactly when a challenge came first. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)

**Boundary conditions**

- PKCE protects the **code-for-token exchange**, not the tokens afterwards.
- It ties a code to whoever **built** the authorization request, not to proof of who approved it.
- It complements client authentication and does not replace it.
- It grants no permission. Scope, tenant, and ownership checks still apply.
