## Sender-Constrained Tokens: DPoP and mTLS Binding

### Advance Organizer

**Where you are:** Chapter 5 (non-human identities and short-lived credentials), Unit 44 of 75.

**What you already have:**

- **Workload identity and mutual TLS (ch05.it04):** A platform can vouch for a running service, and in mutual TLS (mTLS) both ends of a connection present a certificate and prove they hold its private key.
- **Just-in-time tokens (ch05.it06):** A service gets a short-lived, narrowly scoped token only when a task needs it.
- **Signatures and hashes (ch00.it06):** A private key signs, the matching public key verifies, and a hash is a fixed-size fingerprint of some bytes.

**The problem:** In ch03.it01 you learned that for a bearer token, *possession is authority*. A 10-minute, read-only token is better than a permanent API key, but anyone who copies it can use it for those 10 minutes. This unit adds a second requirement: **the sender must also prove it holds a particular private key.** A token with that requirement is called **sender-constrained**.

**The running system:** `report-agent` is a service account that builds invoice reports for tenant `acme`. It has a named owner, a stated purpose, and no end user. It gets tokens from the authorization server with the client credentials grant and calls two APIs, the Invoice API and an older Export API. Both accept the audience `https://api.example.com`.

> [!question] Entry Prediction  
> A debug log captures `report-agent`'s access token. The token names the agent's public key. An attacker reads the log two minutes later and does **not** have the private key. The Invoice API checks that key. The Export API still uses your validator from ch03.it03.
>
> Which attempts succeed?
>
> - **A:** Send the token to the Invoice API as `Bearer`.
> - **B:** Send it to the Invoice API with a fresh signature made by the attacker's own key.
> - **C:** Send it to the Export API as `Bearer`.

> [!check]- Answer & Why  
> **Only C succeeds.**
>
> - **A fails** because the Invoice API sees a key-bound token arriving without proof of that key.
> - **B fails** because the attacker's signature is valid, but it comes from the wrong key.
> - **C succeeds** because the old validator checks the issuer's signature, issuer, audience, and expiry, and all of them are genuine. It never looks at which key the token names.
>
> Binding a token does nothing by itself. **The resource server has to enforce it.**

### Concrete-to-Abstract Model

#### Step 1: Get a bound token

The first new idea is **proof of possession**: showing that you hold a private key by using it, without ever sending it. **DPoP** ("Demonstrating Proof of Possession", RFC 9449) does this with an extra HTTP header.

A **DPoP proof** is a small JWT that the *client* signs with its own private key, made fresh for each request.

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: <proof signed by report-agent's DPoP key>

grant_type=client_credentials&scope=invoices%3Aread
&resource=https%3A%2F%2Fapi.example.com
&client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer
&client_assertion=<signed client assertion>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"access_token":"eyJ...","token_type":"DPoP","expires_in":600,"scope":"invoices:read"}
```

The request uses two signatures for two different jobs. The client assertion says *who is asking*. The DPoP proof says *which key the new token must be tied to*.

The decoded access token (values shortened for illustration):

```json
{
  "iss": "https://auth.example.com",
  "sub": "report-agent",
  "aud": "https://api.example.com",
  "tenant_id": "acme",
  "scope": "invoices:read",
  "iat": 1798156800,
  "exp": 1798157400,
  "jti": "at-7f3a",
  "cnf": { "jkt": "0ZcOCORZNY..." }
}
```

- `cnf` ("confirmation") names the key the sender must prove.
- `jkt` is that public key's **thumbprint**, meaning a base64url-encoded SHA-256 hash of the key.

#### Step 2: Use it

```http
GET /v1/invoices?status=open HTTP/1.1
Host: api.example.com
Authorization: DPoP eyJ...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIs...
```

The decoded proof has a header and a payload:

```json
{ "typ": "dpop+jwt", "alg": "ES256",
  "jwk": { "kty": "EC", "crv": "P-256", "x": "...", "y": "..." } }
```

```json
{ "jti": "p-91c2",
  "htm": "GET",
  "htu": "https://api.example.com/v1/invoices",
  "iat": 1798156920,
  "ath": "fUHyO2r2Z3..." }
```

| Field | Plain meaning |
| --- | --- |
| `jwk` | The client's **public** key, written as JSON |
| `htm`, `htu` | The HTTP method and URL this proof is for. `htu` leaves out the query string |
| `iat` | When the proof was made |
| `jti` | A unique ID for this one proof |
| `ath` | Hash of the access token sent with it |

Notice what is **not** signed: the request body, the query string, and other headers. DPoP also does not encrypt anything, so you still need TLS.

#### Step 3: See the structure

The public key inside the proof is attacker-controlled input, since anyone can make a key pair and sign with it. It becomes meaningful only when its thumbprint matches `cnf.jkt`, which is protected by the authorization server's signature.

```mermaid
flowchart LR
  AS["Authorization server signature"] -->|protects| AT["Access token with cnf.jkt"]
  JWK["Public key in proof header"] -->|thumbprint must equal cnf.jkt| AT
  JWK -->|verifies signature on| PR["Proof claims"]
  AT -->|hash must equal ath| PR
  PR -->|htm and htu must match| REQ["The actual request"]
```

**Security invariant:** On *every* path that accepts a key-bound token, the API acts only if the sender has proved possession of the key named in that token.

**Violation condition:** A bound token gets a successful response for a sender that did not prove that key. Attempt C is exactly this violation.

#### The other method: certificate-bound tokens

With mTLS, the client has already proved possession of a private key during the connection setup. A **certificate-bound token** (RFC 8705) records the hash of the client's certificate:

```json
"cnf": { "x5t#S256": "bwcK0esc3A..." }
```

The API hashes the certificate from **this TLS connection** and compares the two values.

|  | DPoP | Certificate-bound (mTLS) |
| --- | --- | --- |
| Where possession is proved | A signed header on each request | The TLS connection setup |
| Claim in the token | `cnf.jkt` | `cnf["x5t#S256"]` |
| `Authorization` scheme | `DPoP` | Still `Bearer` |
| Typical fit | Clients that cannot easily use client certificates | Services that already have workload certificates |

The third row matters. A certificate-bound token looks like an ordinary bearer token on the wire, so an API that ignores `cnf` will accept it from anyone.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the Invoice API

Defaults for this example: only `ES256` is allowed, and a proof's `iat` must be within 60 seconds of server time.

```python
ORIGIN = "https://api.example.com"   # from server config, not the Host header

def list_invoices(request, now):
    # 1. Require the DPoP scheme
    scheme, token = split_authorization(request.headers)
    if scheme != "DPoP":
        return reject(401)

    # 2. The usual token checks from ch03.it03
    claims = validate_access_token(token, ORIGIN, now)
    if claims is None:
        return reject(401)
    bound_key = claims.get("cnf", {}).get("jkt")
    if bound_key is None:
        return reject(401)

    # 3. Exactly one proof, correctly signed by the key in its header
    proofs = request.headers.get_all("DPoP")
    if len(proofs) != 1:
        return reject(401)
    proof = verify_proof(proofs[0], typ="dpop+jwt", algs={"ES256"})
    if proof is None:
        return reject(401)

    # 4. Is it the RIGHT key?
    if thumbprint(proof.jwk) != bound_key:
        return reject(401)

    # 5. Is the proof for THIS request and THIS token, and fresh?
    if proof.htm != request.method or proof.htu != ORIGIN + request.path:
        return reject(401)
    if proof.ath != b64url(sha256(token)):
        return reject(401)
    if abs(now - proof.iat) > 60:
        return reject(401)

    # 6. Has this proof been used already?
    if not seen_proofs.add_if_absent((bound_key, proof.jti), ttl=120):
        return reject(401)

    # 7. Authorization: a separate question
    if "invoices:read" not in claims["scope"].split():
        return reject(403)
    return db.execute(
        "SELECT id, total FROM invoices WHERE tenant_id = ? AND status = ?",
        [claims["tenant_id"], request.query.get("status", "open")])
```

#### Why each step exists

| Step | What goes wrong without it |
| --- | --- |
| 1 | A stolen bound token is accepted as a plain bearer token |
| 2 | Forged, expired, or wrong-audience tokens get through |
| 3 | The proof is unsigned or uses a disallowed algorithm (`verify_proof` also rejects a `jwk` containing private key material) |
| 4 | **Any attacker's key works.** This line connects the proof to the token |
| 5 | A proof captured for one URL, method, token, or time is reused for another |
| 6 | A copied token and proof pair is replayed inside the time window |
| 7 | A proven key is treated as permission to read anything |

Three points of causal reasoning:

- **Step 6 comes after steps 3 to 5** so that junk requests cannot fill the store of seen IDs.
- **The 120-second lifetime** covers a proof dated 60 seconds ahead, which stays acceptable for 120 seconds.
- **`seen_proofs` must be shared by all API instances.** Otherwise a replay sent to a second instance succeeds. RFC 9449 does not strictly require `jti` tracking, but this course does.

Step 6 is also **server-side state**. A stateless JWT does not remove it, and binding does not revoke anything. To stop a token before `exp`, you still need something like a denylist by token ID.

> [!question] Faded Example: mTLS behind a load balancer  
> A load balancer ends the client's TLS connection, then opens its own mTLS connection to the Invoice API. The API never sees the client's handshake. The load balancer passes the client certificate in an `X-Client-Cert` header.
>
> Fill in (a), (b), and (c), then state the rule (d) for the load balancer.
>
> 
>
```python
def check_binding(request, claims):
    if ______:                      # (a) who is allowed to send that header?
        return reject(401)
    cert = request.headers.get("X-Client-Cert")
    expected = claims.get("cnf", {}).get("x5t#S256")
    if ______:                      # (b) what if either value is missing?
        return reject(401)
    if ______:                      # (c) the binding comparison
        return reject(401)
```

> [!check]- Answer & Why
>
> 
>
```python
    if request.peer_identity != LOAD_BALANCER:        # (a)
    if cert is None or expected is None:              # (b)
    if b64url(sha256(der_bytes(cert))) != expected:   # (c)
```
>
> **(d)** The load balancer must delete any `X-Client-Cert` header sent by a client, and set it only from a certificate used in a successful TLS handshake.
>
> **Why:** A certificate is public. An attacker can hold a copy of it without holding its private key. The proof comes from the handshake, not from the certificate text. If a client can supply that header, the attacker pastes in the certificate, the hashes match, and the binding is bypassed. (`der_bytes` means the certificate's standard binary form, which is what gets hashed.)

#### Misconception repair: "Binding protects us even if the agent is hacked"

**It does not.** Sender-constraining separates the *token* from the *key*. An attacker who controls the workload has both.

Suppose the key sits in protective hardware that will sign but never reveals the key (a **non-exportable** key). The attacker runs code inside `report-agent`:

1. The attacker requests a token, or reads the current one from memory.
2. The attacker asks the hardware to sign a proof for `GET /v1/invoices`.
3. Every check from 1 to 7 passes. The API returns `acme`'s invoices.

The key was never stolen, but it was **used**. The attacker can also sign proofs dated in the future, copy them out with the token, and use them after losing access, until the token expires.

A server can limit this stockpiling by demanding a value it chose recently, called a **nonce**, inside each proof:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: DPoP error="use_dpop_nonce"
DPoP-Nonce: n-48Kd0
```

The nonce does nothing against an attacker who is still inside the workload. What limits that damage is narrow scope, a single tenant, short token lifetime, detecting and removing the attacker, disabling the client, and revoking its live tokens.

#### What does the attacker have?

This assumes every API enforces the binding, and that the mTLS client uses its certificate to authenticate.

| Attacker obtains | Bearer | DPoP-bound | Certificate-bound |
| --- | --- | --- | --- |
| Access token only | Works | Fails | Fails |
| Token and one used proof | Works | Fails if `jti` is tracked | Fails without the private key |
| Token and bound private key | Works | Works | Works |
| Control of the workload | Works | Works | Works |
| The client's login key | Gets new tokens | **Gets new tokens bound to the attacker's own key** | Gets new tokens, since login key and bound key are the same |

The last row sets the **blast radius** of the stored grant. If an administrator allowed `report-agent` to request `invoices:read` and `invoices:delete` for every tenant, a stolen login key gets all of that. Binding does not shrink a grant.

The same reasoning is why a long-lived internal API key is not acceptable: it is a bearer secret, sent in full on every request, and it stays useful long after it leaks.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why does a copied DPoP-bound token fail at a correct API, even though its signature is valid?

> [!check]- Answer & Why  
> The token's signature shows that the authorization server issued it, not that this sender is the intended holder. The token names a key thumbprint. A correct API requires a fresh proof signed by the matching private key, which the copier does not have. A proof made with another key fails the thumbprint comparison, and dropping the proof or switching to `Bearer` is rejected.

> [!question] 2. Apply it to a new system  
> `billing-sync`, a service account, calls `POST /v1/refunds` with a DPoP-bound token scoped `refunds:create`. The JSON body holds the invoice ID and amount. The API runs every check **except** `jti` tracking, with the 60-second window.
>
> **(a)** A log records the full headers of a processed request. What can a log reader do?  
> **(b)** You add `jti` tracking. Then `billing-sync`'s client assertion signing key leaks. What can the attacker do?  
> **(c)** A teammate writes "Threat model: DPoP enabled ✔". Rewrite it as an invariant, a violation condition, and one gap to check.

> [!check]- Answer & Why  
> **(a)** Until the proof ages out, the reader can resend the token and proof with a **different body**, such as another invoice or a larger amount. The method and URL still match, and DPoP does not sign the body. This works only for that same method and URL.
>
> **(b)** The attacker signs a client assertion, presents a DPoP proof from **their own** key, and receives a valid token bound to that key. Every API check passes, including `jti` tracking. Remove the leaked key's trust at the authorization server, revoke tokens already issued, and review what the grant allowed. The API must also limit each token to its own tenant and allowed invoices, because a valid proof is not authorization.
>
> **(c)**
>
> - **Invariant:** A refund is created only for a sender that proves the token's key, is authorized for that invoice's tenant, and has not reused a proof.
> - **Violation:** A refund is created when any one of those is false.
> - **Gap to check:** Does *every* route and service that can create a refund enforce this, including older ones that ignore `cnf`?
>
> A checked box says a feature exists. A threat model asks whether any reachable path breaks the invariant.

### Retention Anchors

**Core primitives**

- **Proof of possession:** show you hold a private key by using it.
- **DPoP proof:** a per-request signed JWT covering method, URL, time, unique ID, and token hash.
- **Certificate-bound token:** a token naming the hash of the certificate that must be used on the mTLS connection.

**Causal edges**

- Token names a key → the API demands proof of that key → a copied token alone is useless.
- API ignores `cnf` → the bound token behaves as a bearer token.
- Proof key not compared with `cnf.jkt` → any key passes.
- No `jti` tracking → token and proof can be replayed within the time window.

**Boundary conditions**

- A compromised workload can use the key even if it cannot copy it.
- A stolen client login key can obtain new, properly bound tokens.
- DPoP does not sign the body or query string.
- A certificate passed in a header is trustworthy only from a verified proxy that overwrites client input.
- Binding answers "does the sender hold the key?" Scope, tenant, and object checks still answer "may it do this?"
