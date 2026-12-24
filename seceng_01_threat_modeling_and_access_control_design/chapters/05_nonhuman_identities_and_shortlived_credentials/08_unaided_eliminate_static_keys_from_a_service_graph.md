## Unaided: Eliminate Static Keys from a Service Graph

### Advance Organizer

**Goal.** You are given a system where services share static keys. You will design a separate identity for each program, its token requests, the receiving service's checks, key rotation, and a cutover with no outage.

**Three refreshers:**

- **ch05.it05:** A CI pipeline can present a short-lived identity token signed by its provider, and your authorization server trusts it only if specific claims match.
- **ch05.it06:** A just-in-time, task-scoped token is issued when work needs it, allows only that work, and expires soon after.
- **ch05.it07:** A sender-constrained token is bound to a private key the caller holds (through DPoP or mTLS), so a copied token is useless without that key.

**When this applies.** Use it when programs call programs with a secret that was created once and copied around.

**Plain words used here:**

- A **workload** is a running program that calls others: a service, scheduled job or pipeline step.
- An **edge** is one arrow in the call graph, from one caller to one receiver.
- The **verifier** is whoever checks a credential.

**Where we start:**

```http
GET /invoices/8812 HTTP/1.1
Host: invoice.internal
X-Api-Key: sk_int_7Qm…

HTTP/1.1 200 OK
Content-Type: application/json

{"id": 8812, "tenant_id": "acme", "total": "4200.00"}
```

Nothing in this request says who is calling, why, or for which tenant.

> [!question] Entry Prediction  
> A team proposes: "Keep the one shared key, but rotate it every 30 days. The old key stays valid for 3 extra days. That is as good as short-lived tokens."
>
> A worker writes the key to a log on day 2. Predict:
>
> 1. How long can a thief use it?
> 2. Which endpoints can the thief call?
> 3. Who will the receiving service's log say made the call?

> [!check]- Answer & Why
>
> 1. **31 days.** The key is replaced on day 30 and accepted until day 33, so $33 - 2 = 31$.
> 2. **Every endpoint that any holder of the key can call,** including billing and administration.
> 3. **Only "someone with the key."**
>
> **Why:** Rotation limits *how long* a copy works. It does not limit *what* it can do or *where*, and it does not tell you *who* used it. Rotating hourly would shorten the time and leave the other problems in place.

| Question | Shared key, rotated | Per-workload short-lived token |
| --- | --- | --- |
| Who is calling? | Any key holder | One named workload |
| What may it do? | Everything the key opens | Listed scopes |
| Where is it accepted? | Every service sharing the key | One audience |
| How long does a copy work? | Rest of period plus overlap | Minutes |
| Can you cut off one caller? | No, all callers must change | Yes, disable its identity |

---

### Conceptual Why + Worked Example

Each row of that table is a question the shared key cannot answer. Your design has to answer all of them for every edge, then get there without breaking traffic.

#### The system: Ledgerly, a multi-tenant invoicing product

Users log in through a third-party identity provider, and `web-api` keeps a server-side session. That login identifies **people**. It does nothing to identify the four workloads below.

```mermaid
flowchart LR
    U[User browser] -->|session cookie| W[web-api]
    W -->|shared key| I[invoice-svc]
    R[report-worker] -->|shared key| I
    B[billing-cron] -->|shared key| I
    C[CI deploy job] -->|shared key| I
    I --> D[(multi-tenant database)]
```

#### Step 1: Inventory every edge

| Caller | What it needs | How often | Owner |
| --- | --- | --- | --- |
| `web-api` | Read and write invoices, create report jobs | Constantly | Web team |
| `report-worker` | Read invoices for one report job | Constantly | Reports team |
| `billing-cron` | Run billing across tenants | Monthly | Finance engineering |
| CI deploy job | Run database migrations | Each release | Platform team |

**Why this comes first:** a caller you miss becomes an outage when the key is turned off. Do not rely on the diagram alone. Search repositories, CI variables and environment files for copies of the key (secret sprawl), and check network logs for who connects to `invoice-svc`.

#### Step 2: State what must never happen

A threat model here is a list of rules and the concrete ways to break them.

| Security invariant | Counterexample trace today |
| --- | --- |
| **I1.** Every request is traceable to one workload. | Thief sends the key; the log cannot tell thief from worker. |
| **I2.** A workload can do only its own job. | Key leaked by `report-worker` calls `POST /billing/run`. |
| **I3.** A stolen credential works at one service, for minutes. | Logged key works for weeks wherever it is accepted. |
| **I4.** `report-worker` receives only the rows its current job belongs to. | Worker requests another tenant's invoice ID and gets `200`. |

Every edge into `invoice-svc` crosses a trust boundary. Being "internal" proves nothing about a request.

#### Step 3: Give each workload an identity and a narrow token

| Workload | How it proves itself | Scopes | Lifetime | Extra protection |
| --- | --- | --- | --- | --- |
| `web-api` | Platform-attested token | `invoices:read`, `invoices:write`, `jobs:create` | 300 s | None |
| `report-worker` | Platform-attested token | `invoices:read-for-job` | 300 s | None |
| `billing-cron` | Platform-attested token and mTLS certificate | `billing:run` | 300 s | Certificate-bound token |
| `ci-deploy` | Pipeline-issued identity token | `schema:migrate` | 300 s | Trust limited to the protected production environment |

All four tokens name one audience, `https://invoice.internal`.

**Why a platform-attested token?** If you give each workload its own password, you have replaced one static key with four (the secret-zero problem). Instead, the platform that started the workload signs a short statement naming it.

```mermaid
sequenceDiagram
    participant P as Platform
    participant R as report-worker
    participant A as Authorization server
    participant I as invoice-svc
    P->>R: signed platform token (refreshed automatically)
    R->>A: token request with platform token as proof
    A->>A: match issuer, subject, audience to policy
    A->>R: access token (300 s, one audience)
    R->>I: request with Bearer access token
    I->>I: validate token, then authorize this action
```

The platform token, decoded (this example uses Kubernetes, a system that runs containers):

```json
{"iss": "https://k8s.ledgerly.example",
 "sub": "system:serviceaccount:prod:report-worker",
 "aud": "https://auth.ledgerly.example",
 "iat": 1798200000, "exp": 1798200600}
```

The authorization server's policy says exactly what that statement is worth:

```yaml
- client_id: report-worker
  owner: reports-team
  purpose: render tenant report PDFs
  trust:
    issuer: https://k8s.ledgerly.example
    subject: system:serviceaccount:prod:report-worker
    audience: https://auth.ledgerly.example
  may_request:
    resource: https://invoice.internal
    scopes: [invoices:read-for-job]
    lifetime_seconds: 300
```

The token request (line breaks added for reading):

```http
POST /token HTTP/1.1
Host: auth.ledgerly.example
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=report-worker
&client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer
&client_assertion=eyJ…(platform token)
&scope=invoices%3Aread-for-job
&resource=https%3A%2F%2Finvoice.internal
```

The decoded access token that comes back:

```json
{"iss": "https://auth.ledgerly.example",
 "sub": "report-worker", "client_id": "report-worker",
 "aud": "https://invoice.internal",
 "scope": "invoices:read-for-job",
 "iat": 1798200010, "exp": 1798200310, "jti": "9f1c…"}
```

There is no end user in this token. It says *which program* is calling, and nothing about which tenant. Authorization servers differ in how they accept platform tokens, so check how yours configures this federation.

#### Step 4: Write the verifier

Authentication (who is this?) and authorization (may it do this?) are separate functions, as in ch02.it02.

```python
import base64, hashlib, jwt
from jwt import PyJWKClient

ISSUER = "https://auth.ledgerly.example"
AUDIENCE = "https://invoice.internal"
jwks = PyJWKClient(ISSUER + "/.well-known/jwks.json", lifespan=300)

ALLOWED = {  # (method, route) -> (workload, scope)
    ("GET",  "/tenants/{t}/invoices"):    ("web-api", "invoices:read"),
    ("POST", "/tenants/{t}/invoices"):    ("web-api", "invoices:write"),
    ("POST", "/tenants/{t}/report-jobs"): ("web-api", "jobs:create"),
    ("GET",  "/jobs/{job_id}/invoices"):  ("report-worker", "invoices:read-for-job"),
    ("POST", "/billing/run"):             ("billing-cron", "billing:run"),
    ("POST", "/admin/migrate"):           ("ci-deploy", "schema:migrate"),
}

def authenticate(req):
    scheme, _, token = req.headers.get("Authorization", "").partition(" ")
    if scheme != "Bearer" or not token:
        raise Reject(401)
    try:
        key = jwks.get_signing_key_from_jwt(token).key
        claims = jwt.decode(
            token, key, algorithms=["ES256"],          # pinned
            issuer=ISSUER, audience=AUDIENCE, leeway=60,
            options={"require": ["exp", "iss", "aud", "sub"]})
        if jwt.get_unverified_header(token).get("typ") != "at+jwt":
            raise Reject(401)                          # wrong kind of token
    except jwt.PyJWTError:
        raise Reject(401)
    return claims

def authorize(req, claims):
    rule = ALLOWED.get((req.method, req.route))
    if rule is None:
        raise Reject(403)                              # deny by default
    workload, scope = rule
    if claims["sub"] != workload or scope not in claims.get("scope", "").split():
        raise Reject(403)
    if workload == "billing-cron":                     # certificate binding
        if req.client_cert_der is None:
            raise Reject(401)
        digest = hashlib.sha256(req.client_cert_der).digest()
        thumb = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
        if claims.get("cnf", {}).get("x5t#S256") != thumb:
            raise Reject(401)
```

**Tenant isolation (I4).** The worker sends only a job ID. `invoice-svc` looks up the tenant in its own job record:

```sql
SELECT i.id, i.number, i.total
FROM report_jobs j
JOIN invoices i ON i.tenant_id = j.tenant_id AND i.period = j.period
WHERE j.id = %(job_id)s AND j.status = 'running';
```

The job record was created by `web-api`, which must take the tenant from the user's verified session and check that the user may request the report. The worker never gets to name a tenant.

#### Step 5: Plan the cutover

A **key-to-identity migration plan** is an ordered, reversible path that moves each edge from the shared key to its own identity. For each stage it states what the verifier accepts, what evidence lets you continue, and how to go back.

The ordering rule: **widen the verifier, move the callers, then narrow the verifier.**

A **rotation overlap window** is the planned period during which old and new are both accepted, so that no legitimate request is stranded between them.

```python
def identify(req):
    if "Authorization" in req.headers:
        return authenticate(req)      # a bad token fails; never fall back
    if STATIC_KEY_ENABLED and hmac.compare_digest(
            req.headers.get("X-Api-Key", "").encode(), OLD_KEY.encode()):
        log.warning("static_key_used route=%s peer=%s", req.route, req.peer)
        return {"sub": "legacy-shared-key"}
    raise Reject(401)
```

Add one branch at the top of `authorize`: the `legacy-shared-key` subject is allowed only on routes in `LEGACY_ROUTES`, and denied everywhere else. Remove each route from that set once all its callers have moved.

| Stage | Verifier accepts | Proceed when | Rollback |
| --- | --- | --- | --- |
| A. Prepare identities, new routes, verifier | Key and tokens | Allowed calls succeed, forbidden calls fail | Redeploy previous version |
| B. Move one caller at a time, lowest risk first | Key and tokens | That caller sends no more key requests | Switch that caller back |
| C. Observe | Key and tokens | No key use for longer than the longest gap between calls, and every rare job has run with a token | Stay in C |
| D. Turn the key off | Tokens only | No legitimate `401`s | Set `STATIC_KEY_ENABLED` back on |
| E. Destroy | Tokens only | Every stored copy and the legacy code are deleted | None, so do this last |

`billing-cron` runs monthly, so one quiet week proves nothing. Watch for more than 31 days, or run it deliberately in a safe test mode.

During stages A to C the old key still works, so **your exposure has not yet dropped**. Set a deadline for stage D.

**Test the refusals** before stage B:

| Negative test case | Expected |
| --- | --- |
| Token meant for another audience | `401` |
| `report-worker` token on `/billing/run` | `403` |
| Invalid Bearer token plus a valid old key | `401` |
| Billing token sent without its certificate | `401` |
| Old key after stage D | `401` |

#### After cutover: rotating the signing key

No shared key remains, but the authorization server's **signing key** still needs rotation. Verifiers cache its public keys, so you cannot swap it instantly.

The old public key must stay published for at least:

$$
W \ge C + D + L + S
$$

| Symbol | Meaning | Value here |
| --- | --- | --- |
| $C$ | Longest time a verifier caches the key set | 300 s |
| $D$ | Time for all signing servers to switch | 120 s |
| $L$ | Token lifetime | 300 s |
| $S$ | Clock leeway | 60 s |

So $W \ge 780$ s, or 13 minutes, counted from publishing the new public key:

| Time | Action |
| --- | --- |
| 12:00 | Publish the new public key beside the old one |
| 12:05 | Caches have caught up; begin signing with the new private key |
| 12:07 | Last signer has switched |
| 12:13 | Last old token is no longer accepted; remove the old public key |

#### What is still true afterwards

**Cutting off a compromised workload.** Disable its identity at the authorization server, which stops new tokens. An existing token is accepted for at most $300 + 60 = 360$ s. That meets a 10-minute requirement. A 1-minute requirement would need a denylist or introspection, as in ch03.it07. Signed tokens do not remove server-side state: here it is the identity's enabled or disabled flag.

| Assumption | Residual risk if it fails or is abused |
| --- | --- |
| The platform names workloads correctly | A wrong program receives another's identity |
| The signing key stays private | Anyone holding it can forge tokens |
| `web-api` states the tenant correctly | A compromised `web-api` can reach any tenant |
| Job IDs are used only for their purpose | A compromised worker can read data for running jobs it knows |

---

### Faded Example

A help-desk product has one `SUPPORT_KEY` shared by two callers of `ticket-svc`:

- `email-ingest` turns incoming customer email into tickets. It runs constantly.
- `export-job` writes each tenant's tickets to a file. It runs once a quarter.

> [!question] Fill the gaps
>
| Step | Your answer |
| --- | --- |
| Scope for `email-ingest` | ① ______ |
| How `ticket-svc` decides the tenant of a new ticket | ② ______ |
| Verifier rule for `POST /tickets` | ③ `("POST","/tickets"): (______, ______)` |
| Minimum observation before turning off the key | ④ ______ |

> [!check]- Answer & Why  
> **①** `tickets:create` only. Email content is attacker-controlled input, and the ingest job has no need to read tickets.
>
> **②** `ticket-svc` looks up the receiving mailbox address in its own mailbox-to-tenant table. It ignores any tenant named in the email body or headers written by the sender. The receiving address must come from your mail server's delivery record. Anyone may email a tenant's support address, so this permits creating a ticket and nothing more.
>
> **③** `("email-ingest", "tickets:create")`. Checking both ties the route to the identity and to the permission in its token.
>
> **④** Longer than a full quarter (more than 92 days), unless you deliberately run `export-job` with its new identity and confirm every step it performs. A forced run shortens the wait safely only if it exercises the same code paths as the real run.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure strains | What to do |
| --- | --- | --- |
| An outside provider accepts only API keys | You cannot impose your identity system on it | Let one service hold the key in a secrets manager, narrow its permissions, rotate it, and record the residual risk |
| That provider allows only one active key | No overlap is possible | Pause and queue calls during the swap, or plan a short outage |
| A key or signing key is **known stolen** | Overlap keeps the thief working | Remove it at once and accept failures |
| Dual-accept code falls back to the key when a token fails | The new checks can be bypassed | Fail closed, and test it |
| A program reads the platform token once at startup | The copy expires while the platform refreshes the file | Reread it for each token request |
| The authorization server is down | Workloads cannot renew | Cache access tokens and renew early; longer lifetimes tolerate longer outages but widen exposure |
| A proxy ends the TLS connection | `invoice-svc` never sees the client certificate | The proxy must pass it on over a protected channel and remove any caller-supplied copy of that header |
| Several services share one new identity | You have rebuilt the shared key | One identity per distinct job |

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> **FieldOps** manages repair work orders for many companies. Users log in through a third-party identity provider. These callers all send `OPS_KEY` to `orders-svc`:
>
> - `mobile-api`: serves signed-in users
> - `scheduler`: every 15 minutes, assigns technicians for each company
> - `triage-agent`: an AI model service that reads a new order's description and sets its priority
> - `invoice-export`: runs on the first day of each quarter
> - CI: loads reference data (the list of repair types) at each release
>
> Requirements: a compromised workload must lose access within **15 minutes** of being disabled, and a **5-minute** authorization server outage must not stop `scheduler`. Clock leeway is 60 s.
>
> Produce: invariants, identities and scopes, token lifetime and renewal rule, tenant enforcement, verifier checks, and cutover.

> [!check]- Answer & Why  
> **Invariants.** Each request maps to one workload. Each workload can do only its job. A token works only at `orders-svc` and only briefly. A request about one order cannot touch another company's data.
>
> **Identities** (one each; audience `orders-svc`):
>
| Workload | Scopes and limits |
| --- | --- |
| `mobile-api` | Read and write orders; still checks the user's company and role |
| `scheduler` | Read open orders, write assignments |
| `triage-agent` | Read one queued order's description, write its priority field |
| `invoice-export` | Read completed orders for a recorded export run |
| CI | Write reference data only, trusted only from the production environment |
>
> **Lifetime.** 600 s, renewed when 360 s remain. Worst-case access after disabling is $600 + 60 = 660$ s, under 900 s. A workload always holds about 360 s of validity when renewal starts, which covers a 300 s outage.
>
> **Tenant.** Derive it from server records: the session for `mobile-api`, the order or job row for background work. `scheduler` works across companies by design, so `orders-svc` must reject any assignment where the technician's company differs from the order's company. `triage-agent` may act only on an order in the triage queue. Its limits are enforced by `orders-svc`, whatever the model outputs.
>
> **Verifier.** Signature with a pinned algorithm, issuer, audience, expiry and token type; then deny by default on (route, workload, scope); then the object and company check. A valid token alone permits nothing.
>
> **Cutover.** Inventory; deploy dual acceptance with no fallback; move callers one at a time; observe for more than 92 days or deliberately exercise `invoice-export`; turn the key off; destroy all copies.
>
> **Common miss:** giving `triage-agent` general `orders:write`. That would let a stolen token or a wrong output change any order.

> [!question] Transfer: a case the procedure does not directly cover  
> Your service sends webhooks (HTTP calls to a customer's server) and signs each with HMAC using **one secret shared by all customers**. Customers cannot use your authorization server. One asks you to rotate the secret without dropping messages. Failed deliveries are retried for up to 3 days. What do you change?

> [!check]- Answer & Why
>
> - **Give each customer a separate secret.** With one shared secret, any customer can forge a valid signature for messages to another.
> - **Plan an overlap on the sending side.** Sign each message with both old and new secrets and send both signatures. The customer accepts either, then switches when ready.
> - **End the overlap on evidence:** the customer confirms the new secret works, with a stated deadline.
> - **Handle retries.** Sign at each delivery attempt. If signatures are fixed when a message is first queued, the overlap must also cover the 3-day retry period after the last old-only signature.
> - **If the secret is known stolen,** replace it immediately and redeliver failed messages.
>
> **Why:** Shared secrets sometimes have to remain. You can still shrink who shares each one. Rotation here reduces risk, but it is not equivalent to a short-lived workload identity.

---

### Retention Anchors

**Decision triggers**

- The same secret appears in two workloads: split the identities.
- A secret was typed or pasted into configuration: ask whether the platform or pipeline can attest the workload instead.
- A caller works across tenants: ask which server record limits each action.
- Something is being replaced while traffic flows: plan an overlap.

**Invariants**

- One workload, one identity, one named owner.
- A valid token establishes the caller; the receiver still authorizes the action and the object.
- Widen the verifier, move the callers, narrow the verifier.
- Signing-key overlap: $W \ge C + D + L + S$.

**Error traps**

- "We rotate it, so it is as good as short-lived." Rotation changes duration only.
- "No key requests this week, so we are done." Check the rarest caller.
- "Try the token, and use the key if it fails." That keeps the old hole open.
- "Signed tokens need no server state." Disabling identities and urgent revocation still do.
- "Planned overlap applies to a breach." A stolen credential gets no grace period.
