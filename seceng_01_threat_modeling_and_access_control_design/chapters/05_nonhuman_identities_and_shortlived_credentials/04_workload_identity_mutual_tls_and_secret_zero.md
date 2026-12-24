## Workload Identity, Mutual TLS, and Secret Zero

### Advance Organizer

A **workload** is any running program that needs its own identity, such as a web service, a background job or an AI agent. This is what a non-human identity (NHI) stands for.

You already have two pieces:

- **Client credentials (ch05.it03):** a service authenticates to the authorization server with its own client secret or signed client assertion, and receives a token with no end user.
- **HTTP over TLS (ch00.it01):** TLS protects the channel and lets the client check which server it reached, and the request and response travel inside it.

Two questions remain open:

1. Where did the service get that secret or private key in the first place?
2. When one internal service calls another, how does the receiver know **who** is calling, and **whether to allow it**?

| Question | Concept in this unit |
| --- | --- |
| Where does the first credential come from? | Secret-zero problem |
| How can a program get one with nothing stored in it? | Platform-attested workload identity |
| How does each side of a connection learn who the other is? | Mutual TLS |
| What may this caller do here? | Service-to-service authorization |

> [!question] Entry Prediction  
> `payments` accepts connections only from programs holding a certificate (a signed identity document) issued by your company. Every internal service has one.
>
> `reports` is a read-only dashboard service. An attacker finds a bug that lets them run code inside it, then sends `POST /refunds` to `payments`.
>
> Does the connection succeed? Does the refund happen? Write down both answers and your reason.

> [!check]- Answer & Why  
> **The connection succeeds.** `reports` really does hold a valid company certificate, and the attacker is using it from inside.
>
> **The refund depends on something the question has not mentioned:** whether `payments` checks *which* service is calling before it runs the refund code. A certificate establishes a name. It does not say what that name may do.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: following the secret backwards

`reports` starts up and asks for its token:

```http
POST /token HTTP/1.1
Host: auth.shop.internal
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=reports&client_secret=S1-long-random-value
```

Someone had to put `S1` where `reports` could read it: a configuration file, an environment variable, or the program's packaged files. So the team moves `S1` into a **secrets manager**, a server that stores secrets and hands them to callers who log in:

```http
GET /v1/secrets/reports-client-secret HTTP/1.1
Host: secrets.shop.internal
Authorization: Bearer S0-token-for-the-secrets-manager
```

Now someone has to put `S0` where `reports` can read it.

That is the **secret-zero problem**: a workload needs a first credential to obtain all its others. If that first credential is a stored secret, you have moved the problem without solving it. Another vault in front of `S0` would only create a secret before `S0`.

#### Concrete: asking with no secret

The way out is to use something that already knows what this program is. The **platform** is the system that starts your programs and keeps them running, such as a cloud provider or a container scheduler. It launched `reports`, so it knows which running process is `reports`.

Vouching for a fact from first-hand knowledge is called **attesting** it. The result is a **platform-attested workload identity**.

Two more terms before the trace:

- A **certificate** is a signed statement saying "this public key belongs to this name, until this time."
- A **certificate authority (CA)** is the service that signs certificates. Other programs hold the CA's public key so they can check its signatures.

`reports` generates its own key pair and asks a small identity program on the same machine (the **local agent**) to certify the public half:

```http
POST /certificate HTTP/1.1
Host: local-identity-agent
Content-Type: application/json

{ "public_key": "PUBLIC-KEY-OF-THIS-PROCESS" }
```

There is no `Authorization` header and no name in the body. The agent asks the operating system which process is on the other end of this local connection, then matches that process against what the platform said it started.

The response, shown as readable JSON (real certificates use a binary format called X.509):

```json
{
  "name": "reports.shop.internal",
  "public_key": "PUBLIC-KEY-OF-THIS-PROCESS",
  "issuer": "shop-workload-ca",
  "not_before": "2026-12-25T09:00:00Z",
  "not_after":  "2026-12-25T10:00:00Z",
  "signature": "SIGNED-BY-THE-CA"
}
```

The private key never left the process. The one-hour lifetime is this example's choice, and renewal is automatic.

#### Representational: the issuance chain

```mermaid
sequenceDiagram
    participant P as Platform
    participant W as reports process
    participant A as Local agent
    participant CA as Workload CA
    P->>W: Start the program with no secret inside
    P->>A: The process I just started is reports
    W->>W: Generate key pair and keep the private key
    W->>A: Certify this public key
    A->>A: Ask the operating system who is connected
    A->>CA: This public key belongs to reports
    CA->>A: Signed certificate, valid 1 hour
    A->>W: Certificate
```

The agent and the CA have keys of their own, set up by the platform. So secrets still exist in the system. What has gone is any secret that a person or a deploy script must copy **into your workload**. The chain ends at the platform, which you trust, so record that in your assumption ledger.

#### Concrete: both sides show a certificate

In ordinary TLS, only the server presents a certificate. In **mutual TLS (mTLS)**, the server also asks the client for one, and each side checks the other during the **handshake** (the setup step before any HTTP is sent).

| Check | Ordinary TLS | Mutual TLS |
| --- | --- | --- |
| Client verifies the server's certificate and name | Yes | Yes |
| Server proves it holds the matching private key | Yes | Yes |
| Server verifies the client's certificate and name | No | Yes |
| Client proves it holds the matching private key | No | Yes |

Each side proves it holds the private key by signing data unique to this handshake. A certificate is public, so copying it alone gets an attacker nothing. Compare a bearer token, where a copy is enough to use it.

#### Representational: from name to decision

```mermaid
flowchart LR
    B[Browser] -->|"session cookie"| WEB[web]
    WEB -->|"mTLS"| O[orders]
    O -->|"POST /charges: admit"| PAY[payments]
    R[reports] -->|"GET /charges/id: admit"| PAY
    R -.->|"POST /refunds: refuse"| PAY
    S[support] -->|"POST /refunds: admit"| PAY
    PAY --> DB[(charges table with tenant_id)]
```

**Service-to-service authorization** is the decision about which verified caller may perform which action. It is your principal-by-endpoint access matrix with services as the principals:

| `payments` endpoint | `orders` | `reports` | `support` | `web` |
| --- | --- | --- | --- | --- |
| `POST /charges` | admit | refuse | refuse | refuse |
| `GET /charges/{id}` | admit | admit | admit | refuse |
| `POST /refunds` | refuse | refuse | admit | refuse |

`web` calls `orders`, but has no reason to call `payments` directly, so every cell in its column says refuse.

#### Abstract: the invariants

**Invariant 1 (bootstrap).** No workload's first credential is a secret placed into it in advance.

**Invariant 2 (admission).** With $c$ the caller name taken from the verified certificate, $m$ the method, $r$ the route and $A$ the allow list:

$$
\text{admit}(c, m, r) \iff (c, m, r) \in A
$$

Anything not listed is refused (deny by default). The **violation condition** is any path on which `payments` runs an action for a caller and route that are not in $A$, including paths that skip mTLS altogether.

---

### First-Principles Mechanism & Misconceptions

#### Why each piece works

- **The bootstrap chain stops** because the platform identifies the process from facts it already holds. The workload does not have to know anything secret to be recognized.
- **The caller's name is a server-verified fact** because the CA signed the name together with a public key, and the caller proved it holds the private half. A header such as `X-Service-Name: orders` is attacker-controlled input, even when it arrives over TLS.
- **Short lifetimes shrink the exposure window.** A stolen key and certificate stop working for new connections at expiry.

#### Worked example: adding an `exporter` service

The new nightly job `exporter` must read charges for accounting.

1. **Name it separately:** `exporter.shop.internal`. *Why:* if it reused the `reports` identity, `payments` could not tell them apart, and any permission given to one would reach both.
2. **Issue its certificate through the platform.** *Why:* copying a key into the job's configuration would recreate secret zero.
3. **Require mTLS on `payments`, trusting only the workload CA.** *Why:* if public website CAs were trusted too, outsiders could present certificates that pass the signature check.
4. **Add one permission:** `exporter` on `GET /charges/{id}`. *Why:* least privilege, since its task is reading.
5. **Enforce it in one central check.** *Why:* complete mediation, so no handler can forget it.

```python
ALLOWED = {
    ("POST", "/charges"):      {"orders.shop.internal"},
    ("GET",  "/charges/{id}"): {"orders.shop.internal", "reports.shop.internal",
                                "support.shop.internal", "exporter.shop.internal"},
    ("POST", "/refunds"):      {"support.shop.internal"},
}

def admit(peer_name, method, route):
    # peer_name comes from the TLS layer, never from a header or body
    if peer_name is None:
        return False
    return peer_name in ALLOWED.get((method, route), set())
```

6. **Write negative tests.** `exporter` sending `POST /refunds` must get `403`. A caller with no certificate must fail during the handshake, so it receives no HTTP status at all.

> [!question] Faded example: you finish it  
> A new service, `fraud`, must call `POST /holds` on `payments`, which freezes a charge. It also reads charges.
>
> 1. Name its identity.
> 2. Say how it gets its certificate, and what must **not** appear in its configuration.
> 3. Write the lines you would change in `ALLOWED`.
> 4. Write two negative tests, one for `fraud` and one for another service.

> [!check]- Answer & Why
>
> 1. `fraud.shop.internal`, used by no other service, so it can be permitted and removed on its own.
> 2. It generates a key pair, and the local agent gets it certified from the platform's knowledge of the process. No private key, API key or bootstrap token is configured.
> 3. Add the route and extend the read route:
>
>    
>
   ```python
   ("POST", "/holds"): {"fraud.shop.internal"},
   # and add "fraud.shop.internal" to the set for ("GET", "/charges/{id}")
   ```
> 4. Examples: `fraud` sending `POST /refunds` gets `403`, and `reports` sending `POST /holds` gets `403`. The first shows the new identity received only what it needs. The second shows the new route is closed to existing callers.

#### Misconception 1: "We use mTLS, so internal calls are authorized"

> [!question] Predict  
> `payments` requires mTLS but never calls `admit`. What happens to this request on a connection opened with the `reports` certificate?
>
> 
>
```http
POST /refunds HTTP/1.1
Host: payments.shop.internal
Content-Type: application/json

{"charge_id": "ch_881", "tenant_id": 42, "amount": 500}
```

> [!check]- Answer & Why  
> **Refute:** it returns success and money moves. Every check that exists passes: the certificate is genuine and the channel is protected. Nobody asked whether `reports` may refund.
>
> **Repair:** mTLS answers "who is calling?" A separate decision, made on every request, answers "may this caller do this?" Call `admit` before the handler runs, and return `403` when it says no.

#### Misconception 2: "A secrets manager removes the bootstrap secret"

> [!question] Predict  
> A team stores all secrets in a secrets manager. Each service logs in to it using a token written into its deployment file. How many long-lived secrets can an attacker who reads that file use?

> [!check]- Answer & Why  
> **Refute:** they get the token, and with it **every secret that token may read**. The manager centralizes storage and can log access, but it still has to recognize the caller somehow.
>
> **Repair:** let the secrets manager recognize the workload by its platform-attested identity, for example over mTLS. It remains useful for secrets your platform cannot replace, such as an API key that an outside payment company issued to you.

#### Boundary conditions: where the guarantees stop

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Attacker runs code inside `orders` | They act with the `orders` identity | Keep its permissions narrow. The identity limits damage but cannot detect this. |
| Someone can deploy any program under the name `support` | The platform will vouch for it | Restrict and review who can deploy each identity |
| A proxy in front ends the mTLS connection | The application sees only what the proxy forwards | Have the proxy overwrite the caller-name header, and block every route that bypasses the proxy |
| A connection stays open past certificate expiry | Expiry is normally checked only at the handshake | Set a maximum connection age |
| You must cut off a caller **now** | Its certificate is still valid | Remove it from the allow list, which is server-side state checked per request |
| `orders` sends `tenant_id: 42` | Admission says nothing about which tenant's data is right | Apply object-level checks as well |

That last row matters in a multi-tenant system. This query stops a charge from being returned under the wrong tenant:

```sql
SELECT id, amount, status
FROM charges
WHERE id = $1 AND tenant_id = $2;
```

But if the caller chooses both `$1` and `$2`, a compromised caller can supply a matching pair for any tenant. Service identity does **not** prove which end user or tenant a request is for. Record this as residual risk.

---

### Contrasting Cases

Each design protects the same `POST /refunds` endpoint.

| Design | What the request carries | Stored bootstrap secret? | Caller identified? | Caller restricted? |
| --- | --- | --- | --- | --- |
| **Non-example:** "only the internal network can reach it" | Nothing | None, and no identity either | No | No |
| **Non-example:** one shared API key | `X-API-Key: K` | Yes | No, only "someone with K" | No |
| Separate long-lived key per service | `X-API-Key: K-reports` | Yes | Yes, until the key leaks | Only with an allow list |
| Platform identity and mTLS, no check | Certificate in handshake | No | Yes | **No** |
| Platform identity, mTLS and `admit` | Certificate in handshake | No | Yes | Yes |

A long-lived key for an internal service is not made safe by being internal. It gets copied into files and logs (secret sprawl) and keeps working until someone notices and replaces it.

The pattern also appears in different forms in real products:

- **Kubernetes** (a container scheduler) can give each running program a short-lived signed token as a file. This is platform-attested identity delivered as a token instead of a certificate.
- **Cloud virtual machines** can receive temporary credentials from the provider based on a role assigned to the machine.
- **SPIFFE** is an open standard for workload identity, and its implementation SPIRE issues short-lived certificates after checking facts about a workload.

---

### Exit Check (Unassisted Production)

Close the sections above and write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> From a blank page, list the steps by which a newly started workload gets a certificate with no stored secret. For each step, say who knows or proves what. Then name what you are trusting without verifying.

> [!check]- Answer & Why
>
> 1. The platform starts the workload, so it knows which process is which.
> 2. The workload generates a key pair and keeps the private key.
> 3. It sends the public key to the local agent.
> 4. The agent identifies the caller through the operating system and the platform's records, not through the caller's claims.
> 5. The CA signs a short-lived certificate binding the name to the public key.
>
> **Trusted:** the platform's records, the agent and CA keys, and control over who may deploy under each name. If any of these fails, a correctly signed certificate can carry the wrong name.

> [!question] 2. Discrimination  
> For each, say whether it solves secret zero, authenticates the caller, and authorizes the call.
>
> - (a) A service reads a private key from its packaged files and uses it to sign a client assertion.
> - (b) A platform-issued certificate, mTLS, and `if peer_name.endswith(".shop.internal"): run()`
> - (c) A platform-issued certificate, mTLS, and a per-route allow list.

> [!check]- Answer & Why
>
> - (a) **No, yes, not by itself.** Signing avoids sending the key over the network, but the key was still stored in advance.
> - (b) **Yes, yes, no in any useful sense.** Every internal service passes, so `reports` can still refund.
> - (c) **Yes, yes, yes** at the service level. Tenant and object checks are still separate.

> [!question] 3. Novel transfer  
> A clinic booking product serves many clinics (tenants).
>
> - `portal`, the web backend for staff, reads appointments and patient notes.
> - `booking` creates and reads appointments.
> - `notifier`, a job that runs each evening, reads tomorrow's appointments and sends texts using an API key issued by an outside SMS company.
> - `records` owns the `appointments` and `notes` tables, both with `tenant_id`.
>
> Today all services share one `INTERNAL_API_KEY`, and `records` is reachable only on the internal network.
>
> Produce: (1) two invariants with violation conditions, (2) how each service gets an identity, (3) the access matrix for `records`, (4) code for the admission check, (5) what happens to the SMS key, (6) a tenant-scoped query for reading a note, (7) the residual risk.

> [!check]- Answer & Why  
> **1. Invariants** (your wording may differ):
>
> - Only `portal` may read notes. *Violated if* any other caller, or an unauthenticated one, receives note content.
> - No workload starts with a stored bootstrap secret. *Violated if* a key or login token must be placed in its files or configuration.
>
> **2. Identity:** a separate name per service. Each generates its own key pair and receives a short-lived certificate through platform attestation. Connections use mTLS, trusting only the workload CA. Delete `INTERNAL_API_KEY` after callers have switched, and leave no route that still accepts it.
>
> **3. Matrix:**
>
| `records` endpoint | `portal` | `booking` | `notifier` |
| --- | --- | --- | --- |
| `GET /appointments` | admit | admit | admit |
| `POST /appointments` | refuse | admit | refuse |
| `GET /notes/{id}` | admit | refuse | refuse |
>
> **4. Check:**
>
> 
>
```python
PORTAL, BOOKING, NOTIFIER = "portal.clinic.internal", "booking.clinic.internal", "notifier.clinic.internal"
ALLOWED = {
    ("GET",  "/appointments"): {PORTAL, BOOKING, NOTIFIER},
    ("POST", "/appointments"): {BOOKING},
    ("GET",  "/notes/{id}"):   {PORTAL},
}

def admit(peer_name, method, route):
    if peer_name is None:
        return False
    return peer_name in ALLOWED.get((method, route), set())
```
>
> **5. SMS key:** the outside company does not accept your certificates, so this stays a long-lived secret. Keep it in a secrets manager that admits only `notifier`, identified by its certificate. An attacker running code inside `notifier` can still obtain it.
>
> **6. Query:**
>
> 
>
```sql
SELECT body FROM notes WHERE id = $1 AND tenant_id = $2;
```
>
> `portal` must take the tenant from the staff member's server-side session, never from browser input. `records` should return nothing when no row matches.
>
> **7. Residual risk:** `records` relies on `portal` for the tenant value, so a compromised `portal` can read any clinic's notes. `notifier` can read appointments too, so return only the fields it needs to send a reminder. The platform and deployment controls remain trusted.

> [!question] 4. Spiral link: ch00.it01 and ch02.it02  
> `records` receives this over ordinary TLS:
>
> 
>
```http
GET /notes/77 HTTP/1.1
Host: records.clinic.internal
X-Caller: portal.clinic.internal
```
>
> Which facts has TLS established for `records`? Would switching to mTLS make a single check at connection time enough for all later requests?

> [!check]- Answer & Why  
> TLS protects the request in transit, and lets the **client** verify that it reached `records`. It tells `records` nothing about who the client is. `X-Caller` is text the sender chose.
>
> With mTLS, `records` learns a verified name for the connection, but it must still decide **per request**. One connection can carry `GET /appointments` (allowed for `notifier`) followed by `GET /notes/77` (refused for `notifier`). Authorization is a separate decision every time.

---

### Retention Anchors

**Primitives**

- **Secret zero:** the first credential a workload needs in order to obtain the others.
- **Platform-attested identity:** the platform vouches for what it started, and the workload receives a short-lived credential.
- **Mutual TLS:** both ends present certificates and prove they hold the private keys.
- **Service-to-service authorization:** a deny-by-default decision on (verified caller, method, route).

**Causal edges**

- Stored first secret → anyone who copies it can use everything it unlocks.
- Platform knows what it launched → no secret has to be placed in the workload.
- CA signature plus private-key proof → the caller name is a server-verified fact.
- Verified name plus allow list → a decision about this call.
- Verified service name → **not** a verified user or tenant.

**Refuted**

- ✗ "mTLS means authenticated services are authorized." It supplies the name, and your policy supplies the decision.
- ✗ "A secrets manager removes the bootstrap secret." It does so only if the manager can recognize the workload without one.
- ✗ "Internal long-lived keys are fine." Network location does not stop a key from leaking or being reused.
