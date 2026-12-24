## Code It: Validating a Token

### Advance Organizer

**Goal.** You will write a function that takes a token from a stranger and either returns *who is calling* or rejects the request and says why. It must stop forged, expired, wrong-issuer, wrong-audience and wrong-purpose tokens, and you will predict which check stops each one.

**What you already have.**

- From *Reading a JWT Payload*: a JWT (JSON Web Token) is three base64url pieces, `header.payload.signature`, and anyone holding it can read the first two.
- From *A Deny-by-Default Authorization Function*: a request is refused unless a rule explicitly allows this subject to take this action on this resource.

**When this procedure applies.** Use it whenever your code receives a signed token and is about to act on what it says. The sender might be a person's browser, another service, an automated build job or an AI agent.

**The key idea from earlier.** Base64url is *encoding*, so decoding a token only tells you what it **claims**. A signature check tells you who wrote those claims. It does not tell you whether they were written for *you*.

> [!question] Entry Prediction  
> An invoices API uses this validator (simplified):
>
> 
>
```python
def naive_validate(token, public_key_text, now):
    header, claims = decode(token)      # base64url decoding only
    if header["alg"] == "RS256":
        ok = rsa_verify(token, public_key_text)
    elif header["alg"] == "HS256":
        ok = hmac_verify(token, public_key_text)
    elif header["alg"] == "none":
        ok = True
    else:
        ok = False
    if ok and claims["exp"] > now:
        return claims
    return None
```
>
> `alg` is the header field naming the signing method. **RS256** is a public-key signature. **HS256** is a message authentication code, where one shared key both creates and checks the tag. **none** means unsigned.
>
> Which of these unexpired tokens get in?
>
> - A: the attacker writes `"alg": "none"` and `"sub": "admin"`, with no signature.
> - B: the attacker writes `"alg": "HS256"` and creates the tag using your issuer's *public* key text as the shared key.
> - C: a real RS256 token from your issuer, made for the company's *marketing* API.

> [!check]- Answer & Why  
> **All three get in.**
>
> - A gets in because the sender chose "no checking" and the code obeyed.
> - B gets in because a public key is published for anyone to read. The sender switched the method so that this public text became the "secret", which the attacker also knows. This is called *algorithm confusion*.
> - C gets in because nothing asks who the token was meant for. The signature is perfectly genuine.
>
> A and B refute "the header may choose how the token is verified." C refutes "a good signature means the token is meant for this service." Many maintained libraries now block A and B, but you should still state the allowed method yourself.

### Conceptual Why + Worked Example

#### Step 1: Start with the request

```http
GET /invoices/4812 HTTP/1.1
Host: invoices.example.com
Authorization: Bearer <header>.<payload>.<signature>
```

This travels over a TLS-protected channel. TLS protects the token on the way, but it says nothing about whether the sender made it up.

Decoded, the header and payload read:

```json
{ "alg": "RS256", "typ": "at+jwt", "kid": "2026-a" }
```

```json
{
  "iss": "https://login.example.com",
  "aud": "https://invoices.example.com",
  "sub": "user-831",
  "tenant_id": "t-42",
  "exp": 1798157100
}
```

- `iss` (issuer) is who signed the token.
- `aud` (audience) is which service it is for.
- `sub` (subject) is who it is about.
- `tenant_id` is a field our issuer adds to name the customer organization.
- `exp` is the expiry time, in seconds since 1 January 1970.
- `typ` says what *kind* of token this is.
- `kid` (key ID) says which of the issuer's keys signed it.

#### Step 2: State what must never be violated

**Security invariant:** the invoices API acts for a caller only if *our* issuer signed the token, *for this API*, *for calling APIs*, and it has not expired.

Every line of code below exists to block a specific request that would break this sentence.

#### Step 3: Get the keys from the right place

An issuer publishes its public keys as a **JSON Web Key Set (JWKS)**:

```json
{ "keys": [
  { "kty": "RSA", "use": "sig", "alg": "RS256",
    "kid": "2026-a", "n": "<very long number>", "e": "AQAB" }
] }
```

Here `n` and `e` are the two numbers that make up an RSA public key. The set can hold several keys, so that the issuer can switch to a new signing key while tokens signed by the old one are still alive.

Your service downloads this set over HTTPS from an address **written in your own configuration**. The token's `kid` may only *pick one key out of that set*. It can never add a key or say where to fetch one.

#### Step 4: See the order of the gates

```mermaid
flowchart TD
    T["Token from Authorization header"] --> P
    CFG["Our configuration: issuer, audience, algorithm, key set"]
    subgraph U["Untrusted: the sender may have written anything"]
        P{"Parses into 3 parts?"} -->|yes| A{"alg on our allowlist?"}
        A -->|yes| K{"kid in our key set?"}
        K -->|yes| S{"Signature verifies?"}
    end
    subgraph V["Signed by a key we trust"]
        Y{"typ is access token?"} -->|yes| I{"iss is ours?"}
        I -->|yes| D{"aud includes us?"}
        D -->|yes| E{"Inside time window?"}
        E -->|yes| M{"sub and tenant present?"}
    end
    S -->|yes| Y
    M -->|yes| OK["Principal, passed on to authorization"]
    CFG -.-> A
    CFG -.-> K
    P -->|no| R["401 reject"]
    A -->|no| R
    K -->|no| R
    S -->|no| R
    Y -->|no| R
    I -->|no| R
    D -->|no| R
    E -->|no| R
    M -->|no| R
```

The order matters. Until the signature passes, every field is attacker-controlled input. Only afterwards may you believe what the token says.

#### Step 5: Write it

Install the one library with `pip install cryptography`, then save this as `validator.py`. We write the checks by hand so you can see each one. In production, use a maintained JWT library (see Boundary Conditions).

A `try/except` block means "attempt this, and if it reports an error, do the `except` part instead."

```python
import base64
import json
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

ISSUER = "https://login.example.com"
AUDIENCE = "https://invoices.example.com"
ALLOWED_ALGS = ("RS256",)                        # pinned: WE decide
ACCESS_TYPES = ("at+jwt", "application/at+jwt")  # kind of token we take
LEEWAY = 60                                      # seconds of clock error

def b64url_decode(part):
    # JWTs drop the trailing "=" padding; put it back before decoding
    return base64.urlsafe_b64decode(part + "=" * (-len(part) % 4))

def load_jwks(jwks):
    keys = {}
    for k in jwks["keys"]:
        if k["kty"] == "RSA" and k.get("use", "sig") == "sig":
            n = int.from_bytes(b64url_decode(k["n"]), "big")
            e = int.from_bytes(b64url_decode(k["e"]), "big")
            keys[k["kid"]] = rsa.RSAPublicNumbers(e, n).public_key()
    return keys

def validate(token, keys, now):
    """Return (principal, "ok") or (None, reason)."""
    # Gate 1: parse. Junk must be rejected, not crash the server.
    try:
        h64, p64, s64 = token.split(".")
        header = json.loads(b64url_decode(h64))
        signature = b64url_decode(s64)
        signed_bytes = f"{h64}.{p64}".encode("ascii")
    except ValueError:
        return None, "malformed"
    if not isinstance(header, dict):
        return None, "malformed"

    # Gate 2: the header may state a method; only our list is accepted.
    if header.get("alg") not in ALLOWED_ALGS:
        return None, "alg"

    # Gate 3: kid only selects among keys we already trust.
    kid = header.get("kid")
    if not isinstance(kid, str) or kid not in keys:
        return None, "unknown-key"

    # Gate 4: always RSA here, whatever the token says.
    try:
        keys[kid].verify(signature, signed_bytes,
                         padding.PKCS1v15(), hashes.SHA256())
    except InvalidSignature:
        return None, "signature"

    # Gate 5: purpose. The header is covered by the signature.
    if header.get("typ") not in ACCESS_TYPES:
        return None, "purpose"

    try:
        claims = json.loads(b64url_decode(p64))
    except ValueError:
        return None, "malformed"
    if not isinstance(claims, dict):
        return None, "malformed"

    # Gate 6: the exact issuer we expect.
    if claims.get("iss") != ISSUER:
        return None, "issuer"

    # Gate 7: aud may be one string or a list. Match whole values.
    aud = claims.get("aud")
    audiences = aud if isinstance(aud, list) else [aud]
    if AUDIENCE not in audiences:
        return None, "audience"

    # Gate 8: a missing exp means reject, never "lasts forever".
    exp = claims.get("exp")
    if not isinstance(exp, (int, float)) or now >= exp + LEEWAY:
        return None, "expired"
    nbf = claims.get("nbf", 0)      # optional "not before" time
    if not isinstance(nbf, (int, float)) or now < nbf - LEEWAY:
        return None, "not-yet-valid"

    # Gate 9: we need to know who is calling, and for which tenant.
    sub, tenant = claims.get("sub"), claims.get("tenant_id")
    if not isinstance(sub, str) or not isinstance(tenant, str):
        return None, "identity"
    return {"issuer": ISSUER, "subject": sub, "tenant": tenant}, "ok"
```

#### Why the time rule has slack

Two computers' clocks rarely agree exactly. **Clock leeway** is a small allowance for that difference. A token passes the time gate only when

$$
\text{now} < \text{exp} + \text{leeway} \quad\text{and}\quad \text{now} \ge \text{nbf} - \text{leeway}
$$

With `exp = 1798157100` and 60 seconds of leeway, the token is accepted at `1798157159` and rejected at `1798157160`. Keep leeway small, because it lengthens every token's life.

#### Why there is a separate purpose check

One issuer often signs several kinds of token with the same key. A *sign-in token* (usually called an ID token) tells a web app that someone logged in. An *access token* is meant to be sent to an API. **Token purpose confusion** is when a service accepts one kind where it expected another.

The `at+jwt` value is the standard label for JWT access tokens (RFC 9068). Some issuers do not set it, in which case you need another documented difference between their token kinds.

#### Step 6: Attack your own code

Save this as `test_validate.py` and run `python test_validate.py`. Each row is a negative test case except the first.

```python
import base64, json, time
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa
from validator import validate

def b64(raw):
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode()

def enc(obj):
    return b64(json.dumps(obj).encode())

def mint(key, header, claims):
    body = f"{enc(header)}.{enc(claims)}"
    sig = key.sign(body.encode(), padding.PKCS1v15(), hashes.SHA256())
    return f"{body}.{b64(sig)}"

real = rsa.generate_private_key(public_exponent=65537, key_size=2048)
evil = rsa.generate_private_key(public_exponent=65537, key_size=2048)
keys = {"2026-a": real.public_key()}
now = int(time.time())
H = {"alg": "RS256", "typ": "at+jwt", "kid": "2026-a"}
C = {"iss": "https://login.example.com",
     "aud": "https://invoices.example.com",
     "sub": "user-831", "tenant_id": "t-42", "exp": now + 300}

cases = [
    ("ok",          mint(real, H, C)),
    ("alg",         enc({**H, "alg": "none"}) + "." + enc(C) + "."),
    ("alg",         mint(real, {**H, "alg": "HS256"}, C)),
    ("unknown-key", mint(evil, {**H, "kid": "mine"}, C)),
    ("signature",   mint(evil, H, C)),
    ("purpose",     mint(real, {**H, "typ": "JWT"}, C)),
    ("issuer",      mint(real, H, {**C, "iss": "https://evil.example"})),
    ("audience",    mint(real, H, {**C, "aud": "https://marketing.example.com"})),
    ("expired",     mint(real, H, {**C, "exp": now - 3600})),
]
for expected, token in cases:
    principal, reason = validate(token, keys, now)
    assert reason == expected, (expected, reason)
    assert (principal is not None) == (expected == "ok")
print("all", len(cases), "cases behaved")
```

#### Step 7: Validation is not permission

A passing token answers "who is calling?" It does **not** answer "may they see invoice 4812?" Your authorization function still decides that.

```python
principal, reason = validate(token, keys, time.time())
if principal is None:
    return 401          # we do not accept this credential
if not authorize(principal, "read", "invoice", invoice_id):
    return 403          # we accept who you are; the answer is no
row = db.execute(
    "SELECT id, total FROM invoices WHERE id = ? AND tenant_id = ?",
    (invoice_id, principal["tenant"]),
).fetchone()
```

The tenant comes from the verified token, never from a URL or request body. Log the `reason` for your own team, but never log the token itself, since whoever reads it can replay it.

### Faded Example

A **CI job** (continuous integration: an automated program that builds and ships code) asks your deploy API to release a new version. When the job starts, the CI company's issuer gives it a token that expires minutes later.

Two facts change the problem:

1. This CI company serves **many customers**, all signed with the same keys. A stranger's job can obtain a genuine token naming your audience.
2. Its tokens say `"typ": "JWT"`, so `typ` cannot tell token kinds apart.

> [!question] Fill the five blanks
>
> 
>
```python
CI_ISSUER = "https://ci.example.net"
AUDIENCE = "https://deploy.example.com"
ALLOWED_SUB = "repo:acme/billing:ref:refs/heads/main"  # our main branch

def validate_ci(token, ci_keys, now):
    try:
        h64, p64, s64 = token.split(".")
        header = json.loads(b64url_decode(h64))
        claims = json.loads(b64url_decode(p64))   # not trusted yet
        signature = b64url_decode(s64)
        signed_bytes = f"{h64}.{p64}".encode("ascii")
    except ValueError:
        return None, "malformed"
    if not isinstance(header, dict) or not isinstance(claims, dict):
        return None, "malformed"
    if header.get("alg") not in ____1____:
        return None, "alg"
    kid = header.get("kid")
    if not isinstance(kid, str) or kid not in ____2____:
        return None, "unknown-key"
    try:
        ____2____[kid].verify(signature, signed_bytes,
                              padding.PKCS1v15(), hashes.SHA256())
    except InvalidSignature:
        return None, "signature"
    if claims.get("iss") != CI_ISSUER:
        return None, "issuer"
    aud = claims.get("aud")
    audiences = aud if isinstance(aud, list) else [aud]
    if ____3____:
        return None, "audience"
    exp = claims.get("exp")
    if not isinstance(exp, (int, float)) or ____4____:
        return None, "expired"
    if ____5____:
        return None, "subject"
    return {"issuer": CI_ISSUER, "subject": claims["sub"]}, "ok"
```

> [!check]- Answer & Why
>
> 1. `ALLOWED_ALGS`: the method comes from our configuration.
> 2. `ci_keys`: CI tokens are checked only against the CI issuer's keys. Keys from your login issuer must not work here.
> 3. `AUDIENCE not in audiences`: a token the job obtained for some other service must not deploy your code.
> 4. `now >= exp + LEEWAY`: the short life limits how long a leaked job token works.
> 5. `claims.get("sub") != ALLOWED_SUB`: **this is the gate that stops the stranger.** Their token has a good signature, the right issuer and possibly your audience. Only the subject shows it is not your repository's main branch.
>
> In place of the `typ` check, purpose is pinned by using a separate key set and issuer, a dedicated audience and one exact subject. An exact match is deliberate: a "starts with `repo:acme/`" rule would let any branch of any of your repositories deploy.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The issuer starts using a new key | Real tokens fail with `unknown-key` | Download the key set again from your configured address, at most once every few minutes, so junk `kid` values cannot force endless downloads |
| Header contains `jku` (a key address) or `jwk` (an embedded key) | Following it lets the sender supply their own key | Ignore both |
| Several issuers share one pile of keys | Issuer A's key can sign a token naming issuer B | Keep one key set per configured issuer |
| Code tests `AUDIENCE in aud` on a string | Python matches *part* of a string, so `…example.com.evil.net` passes | Turn it into a list and match whole values |
| A service or agent gets `audience` errors when passing a token onward | Someone "fixes" it by accepting the other service's audience | Keep audiences separate and obtain a token meant for the service being called |
| A real token is stolen | It passes every gate (token replay) | Keep lifetimes short and keep tokens out of logs and URLs |
| A user is removed one minute after the token was issued | The token still passes until `exp` | This function cannot know about the removal |

**Do not assume signed tokens remove the need for server-side records.** `validate` consults nothing that changes when an account is disabled. If removal must take effect sooner than `exp`, some information held on the server has to be checked. The next unit works out where it lives.

**Permanent API keys are not a safe shortcut.** A *service account* is an identity for a program. If it holds a key with no expiry and no audience, a leaked copy works wherever that key is accepted until someone notices and removes it. Internal services and agents need short-lived tokens that name one audience, just as users do.

**With a maintained library**, state the same decisions explicitly. Using PyJWT:

```python
claims = jwt.decode(
    token, key, algorithms=["RS256"],
    issuer=ISSUER, audience=AUDIENCE, leeway=60,
    options={"require": ["exp", "iss", "aud", "sub"]},
)
if jwt.get_unverified_header(token).get("typ") not in ACCESS_TYPES:
    reject()   # safe to read now: decode already verified the signature
```

Here `key` is the public key you selected by `kid` from the configured set. A rejected token makes `decode` raise an error, which you must turn into a 401.

### Exit Check (Unassisted Problem & Transfer)

Work these without scrolling up.

> [!question] Unassisted problem  
> A reports API has issuer `https://id.acme.test`, audience `https://reports.acme.test`, algorithm RS256, type `at+jwt`, one key `k7`, and 60 seconds of leeway. It checks in the same order as `validate`.
>
> Unless stated otherwise, each token has `alg` RS256, `typ` at+jwt, `kid` k7, a real signature, the correct `iss` and `aud`, `exp = now + 300`, and subject and tenant present.
>
> **Part 1.** Give the result for each.
>
> 1. An AI agent's token: `sub` is `svc:report-agent`, `tenant_id` is `t-19`, `aud` is a list holding the reports and export APIs, `exp = now - 30`.
> 2. `alg` is `none`, with an empty signature.
> 3. A sign-in token: `typ` is `JWT`, `aud` is `web-app-123`.
> 4. `kid` is `k9`, signed with the attacker's own key.
> 5. `kid` is `k7`, signed with the attacker's own key.
> 6. `aud` is the single string `https://reports.acme.test.evil.example`.
> 7. `exp = now - 60`.
>
> **Part 2.** The agent in token 1 requests report 77, which belongs to tenant `t-4`. What should happen?
>
> **Part 3.** A partner company's issuer, `https://login.partner.test`, with its own keys, must now be accepted. Its users may only ever act in tenant `t-partner`. Write the change.

> [!check]- Answer & Why  
> **Part 1**
>
> 1. **ok.** The list includes this API, and `now` is still less than `exp + 60`.
> 2. **alg.** `none` is not on the allowlist.
> 3. **purpose.** The audience is also wrong, but the type gate comes first.
> 4. **unknown-key.** `k9` is not in the configured set.
> 5. **signature.** Naming a trusted key does not give the attacker its private half.
> 6. **audience.** Whole values are compared.
> 7. **expired.** `now >= exp + 60` is true at exact equality.
>
> **Part 2.** Refuse with 403 (no permission is shown for another tenant). The token is valid, but validation only established that the agent is a principal in `t-19`. The query must also filter on the verified tenant.
>
> **Part 3.**
>
> 
>
```python
TRUSTED = {
    "https://id.acme.test":
        {"keys": acme_keys, "fixed_tenant": None},
    "https://login.partner.test":
        {"keys": partner_keys, "fixed_tenant": "t-partner"},
}
# after parsing, before verifying:
name = claims.get("iss")            # unverified: used ONLY to look up
if not isinstance(name, str) or name not in TRUSTED:
    return None, "issuer"
entry = TRUSTED[name]
# ...find kid in entry["keys"], verify, run the other gates...
tenant = entry["fixed_tenant"] or claims.get("tenant_id")
# return {"issuer": name, "subject": sub, "tenant": tenant}
```
>
> Reading `iss` early is safe only because it chooses between entries you configured, and the signature must then match that entry's keys. The partner's tenant is set by *your* configuration. Trusting its `tenant_id` claim would let the partner name any customer. Identify users by issuer **and** subject, since two issuers can both have a `user-831`.

> [!question] Transfer: a new kind of token  
> Acme's issuer also puts tokens in "confirm your email" links. They use key `k7`, `typ` `JWT`, audience `https://reports.acme.test`, the user's `sub` and `tenant_id`, and last seven days. A teammate adds `"JWT"` to `ACCESS_TYPES` because one caller was being rejected.
>
> Write the attack as a counterexample trace, name the broken invariant, and propose a fix with a test.

> [!check]- Answer & Why  
> **Trace.** A user receives the link. The token in its URL is recorded in a web server log. Someone who can read that log copies it and sends `GET /reports` with `Authorization: Bearer <that token>`. It passes `alg`, `kid`, signature, the widened type list, issuer, audience and expiry. The API now treats the log reader as the user.
>
> **Broken invariant.** Only tokens issued for calling this API may act at it. The signature was genuine throughout, so checking it harder would not help.
>
> **Fix.** Remove `"JWT"` from `ACCESS_TYPES` and correct the rejected caller instead. Give email-link tokens their own type and audience, and preferably their own key, so that no single mistake makes them interchangeable. Make the email handler reject access tokens too.
>
> **Test.** Mint a correctly signed email-link token, send it to `validate`, and require a rejection. If someone widens the type list again, the test fails.

### Retention Anchors

**Decision triggers**

- "I am about to read a claim": has the signature passed?
- "The token says which method or key to use": does my configuration restrict that choice?
- "I am adding a second token kind or issuer": what makes them impossible to swap?

**Invariants**

- *We* choose the algorithm and key source; the token may only pick from what we allow.
- A good signature proves who wrote the token, not that it was meant for this service or this use.
- A missing required claim means reject.
- A valid token identifies a caller. Authorization still decides every action.

**Error traps**

| Trap | Which request it lets in |
| --- | --- |
| Decode without verifying | Any invented payload |
| Trust header `alg` | Unsigned or algorithm-confusion token |
| Skip `aud` | Another service's token |
| Skip the purpose check | A sign-in or email-link token |
| Accept any subject from a shared issuer | A stranger's CI job |
| Stop at "token is valid" | One tenant reading another's data |

For each check, you should be able to name the bad request it blocks. That link between an invariant, a reachable attack and a control is the threat model, and a ticked list cannot replace it.
