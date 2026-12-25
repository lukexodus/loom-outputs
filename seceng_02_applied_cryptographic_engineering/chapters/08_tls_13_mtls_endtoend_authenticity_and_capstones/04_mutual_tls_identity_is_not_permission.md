## Mutual TLS: Identity Is Not Permission

### Advance Organizer

**Goal.** Write the code that decides whether a calling program may do what it is asking: require a certificate, validate it, read the caller's name from it, then check that name's permissions.

**Prerequisite refreshers**

- **Running a private CA (ch07.it07):** your organization can run its own certificate authority (CA) and decide which names go into the certificates it signs.
- **Broken certificate validation (ch07.it08):** a certificate is trustworthy only if every required check passes, and any failure must end the connection.
- **TLS 1.3 handshake (ch08.it02):** the server proves its identity with `Certificate`, a `CertificateVerify` signature over the transcript (the record of handshake messages so far), and `Finished`.

**When this applies.** Use it when one **workload** (a running program, such as a payments service or a nightly job, as opposed to a person) calls another, and the receiving side must restrict who can do what.

### Start With the Broken Server

This ledger service moves money. The team believes it is "protected by mTLS" (mutual TLS, where the caller presents a certificate as well as the server).

```python
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain("ledger.crt", "ledger.key")
ctx.load_verify_locations("corp-ca.crt")
ctx.verify_mode = ssl.CERT_OPTIONAL

def handle(conn, request):
    peer = conn.getpeercert()          # details of the caller's certificate
    if peer:
        log("caller", peer["subject"])
    if request.path == "/transfers":
        return create_transfer(request)
```

> [!question] Entry Prediction  
> Four callers each send a request to `/transfers`. Which of them can create a transfer?
>
> - **A** presents no certificate.
> - **B** presents a valid certificate from the corporate CA, issued to the newsletter mailer.
> - **C** presents a valid certificate from the corporate CA, issued to the payments API.
> - **D** presents a self-signed certificate (signed with its own key, not by your CA) that claims to be the payments API.

> [!check]- Answer & Why  
> **A, B, and C succeed. Only D fails.**
>
> - **A** gets in because `CERT_OPTIONAL` *asks* for a certificate but accepts silence. `getpeercert()` returns `None`, the log line is skipped, and the transfer runs.
> - **B** gets in because a valid certificate proves who B is, and the code never asks whether the mailer may move money.
> - **C** gets in, as intended, but only by accident: the code treats C exactly like A and B.
> - **D** fails because an optional certificate is still validated *if one is sent*, and a bad one aborts the handshake.
>
> So an attacker does better by showing nothing than by showing a forgery.

### Conceptual Why + Worked Example

#### Idea 1: Client certificate authentication

**Client certificate authentication** means the caller proves its identity during the handshake, the same way the server does. The server sends a `CertificateRequest` message ("show me yours"). The caller answers with its certificate and a `CertificateVerify` signature.

```mermaid
sequenceDiagram
    participant C as Caller
    participant S as Server
    C->>S: ClientHello with key share
    S->>C: ServerHello with key share
    S->>C: CertificateRequest
    S->>C: Server Certificate, CertificateVerify, Finished
    C->>S: Caller Certificate (the list may be empty)
    C->>S: CertificateVerify (only if a certificate was sent)
    C->>S: Finished
    Note over S: Server validates, then continues or aborts
```

The signature matters because a certificate is public, so anyone can copy it. Only the holder of the matching private key can sign this particular handshake transcript.

A caller with no certificate replies with an empty list. TLS 1.3 then lets the server choose whether to continue or abort. Your configuration makes that choice:

| Server setting (Python) | Asks for a certificate? | Caller sends none | Caller sends an invalid one |
| --- | --- | --- | --- |
| `CERT_NONE` (server default) | No | Accepted | Never requested |
| `CERT_OPTIONAL` | Yes | **Accepted** | Aborted |
| `CERT_REQUIRED` | Yes | Aborted | Aborted |

#### Idea 2: Workload identity named in the certificate

Validation tells you the certificate is genuine. You still need to know *which workload* it names. That name is the **workload identity**, and it belongs in the Subject Alternative Name (SAN) field.

A common format is a **SPIFFE ID**, a naming convention that writes identities as URIs (structured names that look like web addresses):

`spiffe://prod.corp.example/payments-api`

Here `prod.corp.example` is the trust domain (which environment issued the name), and `payments-api` is the workload.

This connects to *Name Matching* (ch07.it05). When you are the caller, you choose the expected server name in advance and require a match. When you are the server, many callers are possible, so you **extract** the name and then **look it up**. The lookup must be an exact match of the whole string.

#### Idea 3: Authentication versus authorization

- **Authentication** answers "Who is calling?" The evidence is the certificate chain plus the signature.
- **Authorization** answers "May this caller do this operation?" The evidence is a permission list that the *server's owner* wrote.

Your CA's signature says "this key belongs to the newsletter mailer." It says nothing about ledger transfers. You met the same split at the **KMS trust boundary** (ch05.it03): the KMS identified the calling workload, then consulted an access policy to decide whether it could unwrap a given key, and logged the result.

In short form:

$$
\text{allow} = \text{authenticated(caller)} \;\text{and}\; (\text{caller}, \text{operation}) \in \text{Policy}
$$

The symbol $\in$ means "is listed in."

#### Worked Example: the ledger, fixed

**Requirement.** Only the payments API may create transfers. Only the reporting job may read balances. Everyone else gets nothing. All callers hold certificates from a private CA used for workloads.

**Step 1: Write the permissions before the code.** This gives you something to check the code against.

| Identity | Method | Path |
| --- | --- | --- |
| `…/payments-api` | `POST` | `/transfers` |
| `…/reporting-job` | `GET` | `/balances` |

Anything not in the table is refused. This rule is called **deny by default**.

**Step 2: Require a certificate and name the only CA you believe.**

```python
import ssl

def build_server_context():
    ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    ctx.minimum_version = ssl.TLSVersion.TLSv1_3
    ctx.load_cert_chain("ledger.crt", "ledger.key")   # proves who WE are
    ctx.load_verify_locations("workload-ca.crt")      # trust anchor for CALLERS
    ctx.verify_mode = ssl.CERT_REQUIRED               # no certificate, no connection
    return ctx
```

*Why only one anchor:* every CA you load can introduce callers to you. Public root certificates would widen that group far beyond your own workloads.

**Step 3: Know what the library checks and what you must check.** *Time and Authority Checks* (ch07.it04) still applies, now to the caller's certificate.

| Check | Who does it here |
| --- | --- |
| Signatures chain to your trust anchor | TLS library |
| Current time is within each validity period | TLS library |
| Intermediates are allowed to act as CAs | TLS library |
| Purpose permits client authentication | TLS library (see the caveat under Boundary Conditions) |
| Caller holds the private key | TLS library, via `CertificateVerify` |
| Which workload this is | **Your code** |
| What that workload may do | **Your code** |

**Step 4: Extract exactly one identity.**

```python
def workload_identity(conn):
    cert = conn.getpeercert()
    if not cert:                          # second guard if config is ever weakened
        raise Reject("no client certificate")
    uris = [value for kind, value in cert.get("subjectAltName", ())
            if kind == "URI"]
    if len(uris) != 1:                    # zero or several is ambiguous
        raise Reject("need exactly one URI identity")
    return uris[0]
```

*Why exactly one:* if a certificate carried two names, taking "the first" or "any that matches" would make the decision depend on ordering or luck. SPIFFE certificates are required to carry exactly one URI name.

*Why not the Common Name* (an older free-text name field in the certificate's subject): the SAN is the field designed to hold typed names. Read one field only, with no fallback.

**Step 5: Authorize every request.**

```python
PAYMENTS = "spiffe://prod.corp.example/payments-api"
REPORTS  = "spiffe://prod.corp.example/reporting-job"

ALLOWED = {
    (PAYMENTS, "POST", "/transfers"),
    (REPORTS,  "GET",  "/balances"),
}

def handle(conn, request):
    who = workload_identity(conn)                            # authentication
    if (who, request.method, request.path) not in ALLOWED:   # authorization
        audit("deny", who, request.method, request.path)
        return Response(403)                                 # HTTP "forbidden"
    audit("allow", who, request.method, request.path)
    return dispatch(request)
```

*Why per request:* one connection can carry many requests. The identity is established once, but each operation needs its own permission check.

*Why the same values:* check the exact `method` and `path` that `dispatch` uses to choose the operation. If the two read the request differently, you have a parse mismatch.

`Reject`, `audit`, `Response`, and `dispatch` stand for your application's own helpers. A raised `Reject` must close the connection without running anything.

```mermaid
flowchart TD
    A["Connection arrives"] --> B{"Certificate sent?"}
    B -- No --> X["Abort handshake"]
    B -- Yes --> C{"Chain, time, purpose and signature valid?"}
    C -- No --> X
    C -- Yes --> D{"Exactly one workload identity?"}
    D -- No --> Y["Close connection"]
    D -- Yes --> E{"Identity, method and path allowed?"}
    E -- No --> Z["Refuse with 403 and log"]
    E -- Yes --> F["Run operation and log"]
    Z --> G["Wait for next request"]
    F --> G
    G --> E
```

**Step 6: Test the rejections.** A test where the payments API succeeds would also pass on the broken server.

| Test caller and request | Expected result |
| --- | --- |
| No certificate | Handshake fails |
| Self-signed or expired certificate | Handshake fails |
| Certificate marked for server use only | Handshake fails |
| Newsletter mailer, `POST /transfers` | 403 |
| Reporting job, `POST /transfers` | 403 |
| Payments API, `POST /transfers` | Allowed |

In TLS 1.3, the caller can finish its side of the handshake before the server has judged its certificate. The failure may appear only when the caller first reads. A rejection test must therefore send a request and confirm that no successful response comes back.

### Faded Example

**Requirement.** A configuration service holds application settings. The deploy bot may change them (`PUT /config`). The web frontend and the API server may read them (`GET /config`). Nobody else may do anything. Fill blanks ① to ⑤.

```python
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain("config.crt", "config.key")
ctx.load_verify_locations( ① )   # choose: "public-roots.pem" or "workload-ca.crt"
ctx.verify_mode = ②

BASE = "spiffe://prod.corp.example/"
ALLOWED = {
    ③
}

def handle(conn, request):
    cert = conn.getpeercert()
    if not cert:
        raise Reject("no client certificate")
    uris = [v for k, v in cert.get("subjectAltName", ()) if k == "URI"]
    if ④ :
        raise Reject("ambiguous identity")
    if ⑤ :
        return Response(403)
    return dispatch(request)
```

> [!question] Faded Steps  
> Fill in ① to ⑤. For ② and ⑤, also say which attacker gets in if you get it wrong.

> [!check]- Answer & Why  
> ① `"workload-ca.crt"`. Only the CA that issues your workload identities should be able to introduce callers.
>
> ② `ssl.CERT_REQUIRED`. With `CERT_OPTIONAL`, a caller with no certificate completes the handshake. Here the `if not cert` line would still stop it, but any other route that forgot that line would be open.
>
> ③ Three exact entries:
>
> 
>
```python
(BASE + "deploy-bot",   "PUT", "/config"),
(BASE + "web-frontend", "GET", "/config"),
(BASE + "api-server",   "GET", "/config"),
```
>
> ④ `len(uris) != 1`. This rejects both a missing name and multiple names.
>
> ⑤ `(uris[0], request.method, request.path) not in ALLOWED`. If you check only the identity, a compromised web frontend can rewrite production settings, although it was only ever meant to read them.

### Boundary Conditions & Failure Modes

**Where the procedure can silently fail**

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| `CERT_OPTIONAL` kept for a health probe (an automated "are you alive?" check) | One forgotten route check exposes that route to anonymous callers | Give the probe a separate port with no sensitive routes, and require certificates on the main one |
| Certificate has **no** purpose list (extended key usage) at all | OpenSSL, which Python uses, accepts it for client authentication | Have your CA always set the purpose; if policy demands its presence, check it with a certificate parser |
| `"payments" in identity` | Also matches `payments-test` or `old-payments` | Compare the whole string exactly |
| Two CAs in the trust bundle, such as yours and a partner's | A partner CA could issue a certificate bearing *your* workload's name | Tie each trust domain to its own CA; separate ports with separate bundles are a simple way |
| CA signs whatever name a signing request asks for | Any workload can obtain the payments identity | Issuance must verify that the requester is entitled to the name |

**Limits in time**

- **Long-lived connections.** Certificate validity is checked during the handshake, so a connection can outlive the certificate. Set a maximum connection age. The same concern applies to **session resumption** (a later connection restarted from a saved secret, without resending certificates), so limit its lifetime too.
- **0-RTT early data** can be replayed. Do not accept it for operations that change state.
- **Stolen private key.** The thief now authenticates as that workload. Remove its permissions (effective at the next request, if the policy is reloaded live), revoke the certificate, close its open connections, and issue a new key. Short certificate lifetimes limit the damage if revocation checking fails.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Audit and repair  
> Work without notes. **Requirement:** only `payroll-runner` may `POST /salary-run`, and only `hr-portal` may `GET /payslips`.
>
> 
>
```python
ctx.load_default_certs(ssl.Purpose.CLIENT_AUTH)    # system's public roots
ctx.load_verify_locations("workload-ca.crt")
ctx.verify_mode = ssl.CERT_REQUIRED

def handle(conn, request):
    cert = conn.getpeercert()
    names = [v for k, v in cert.get("subjectAltName", ())
             if k in ("DNS", "URI")]
    if any("payroll" in n for n in names):
        return dispatch(request)
    return Response(403)
```
>
> Name each flaw, give a caller that exploits it or is wrongly affected by it, and write the fix.

> [!check]- Answer & Why
>
> 1. **Public roots are trusted.** An outsider holding a publicly issued certificate that passes the client-purpose check, for a name like `payroll.attacker.example`, can authenticate. Requiring a certificate does not help when too many issuers can supply one. Load only the workload CA.
> 2. **Substring matching.** A workload named `payroll-test`, or that outsider, passes. Use exact matching.
> 3. **Mixed, ambiguous identity sources.** Any of several DNS or URI names can satisfy the check. Require exactly one URI identity.
> 4. **No per-operation authorization.** Anything containing "payroll" can reach every operation, while the legitimate `hr-portal` is refused. Check identity, method, and path together.
> 5. **No record of decisions.** Log both allows and denials so that misuse can be investigated.
>
> 
>
```python
ctx.load_verify_locations("workload-ca.crt")       # and no load_default_certs
ctx.verify_mode = ssl.CERT_REQUIRED

BASE = "spiffe://prod.corp.example/"
ALLOWED = {
    (BASE + "payroll-runner", "POST", "/salary-run"),
    (BASE + "hr-portal",      "GET",  "/payslips"),
}

def handle(conn, request):
    who = workload_identity(conn)   # exactly one URI, else Reject
    key = (who, request.method, request.path)
    if key not in ALLOWED:
        audit("deny", *key)
        return Response(403)
    audit("allow", *key)
    return dispatch(request)
```

> [!question] Problem 2: Transfer to a new setting  
> A factory has 500 sensors. Each keeps a connection open to a data collector for weeks and sends messages of the form `(channel, reading)`. A sensor may write only to its own channel, `sensors/<its ID>/readings`. Each has its own certificate from the factory's CA.
>
> Design the acceptance rule. Then say what a thief who extracts one sensor's private key can do, and how you would stop it.

> [!check]- Answer & Why  
> **Handshake:** require a certificate, trust only the factory sensor CA, and allow the library to validate chain, time, purpose, and private-key possession.
>
> **Identity:** require exactly one URI such as `spiffe://factory.example/sensor/S-1042`. Verify the expected prefix, then take the ID as the entire remainder. Reject an empty ID or one containing `/`. A prefix test is safe *here* because it only confirms the namespace; the ID is then used in an exact comparison.
>
> **Authorization, on every message:**
>
> 
>
```python
if sensor_id not in ACTIVE_SENSORS or channel != f"sensors/{sensor_id}/readings":
    reject()
```
>
> The permitted channel is computed from the *authenticated* identity. An ID written inside a message is only a claim.
>
> **Theft:** the thief can write false readings to S-1042's channel, but not to the other 499. Mutual TLS does not make a sensor's readings true. To stop it, remove S-1042 from `ACTIVE_SENSORS` (checked on each message, so it works on already open connections), revoke the certificate, and close its connections.
>
> **What transferred:** authentication happens at the handshake, while authorization happens at each operation. The policy can be a computed rule instead of a fixed table. If all sensors shared one certificate, you could neither restrict channels per sensor nor remove just one.

### Retention Anchors

**Decision triggers**

- "Service A calls service B, and not everyone should" → mutual TLS **plus** a permission check.
- "It's from our CA, so it's fine" → ask: *which* workload, doing *what*?
- `CERT_OPTIONAL` on a server → find every path an anonymous caller can reach.

**Invariants**

1. No valid client certificate, no connection.
2. Only CAs meant to identify your callers are trusted.
3. Exactly one identity is read, from one defined field, and compared exactly.
4. Every operation is checked against policy, and unlisted means denied.
5. Rejections are tested, not assumed.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "Any certificate from our CA may call any service." | The CA vouches for a name. Each service decides what that name may do. |
| "We request client certificates, so they're enforced." | Requesting is not requiring. An optional certificate can be left out. |
| "The handshake succeeded, so the request is allowed." | A handshake authenticates. It does not authorize. |

**One sentence to keep:** *the certificate tells you who is calling, and your policy tells you whether that caller may do this.*
