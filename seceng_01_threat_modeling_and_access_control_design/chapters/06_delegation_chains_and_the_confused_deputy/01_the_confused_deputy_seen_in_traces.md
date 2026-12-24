## The Confused Deputy, Seen in Traces

### Advance Organizer

You can already authenticate a user, check ownership of an object, and give a service its own identity. This chapter asks what happens when a request passes through **several** of those services before it touches data.

Two refreshers:

- **Workload identity and mutual TLS:** a service proves which program it is, without a hand-copied secret, and in mutual TLS (mTLS) both ends of a connection show certificates.
- **Object-level authorization:** the server checks that *this* requester may touch *this* record, or you get IDOR (changing an ID to reach someone else's data).

The problem solved here is that every link in a chain can be properly authenticated while the chain as a whole hands Tenant A's data to Tenant B.

**Running system.** ReportHub is a multi-tenant reporting app. A **tenant** is one customer organization. Acme and Globex are tenants, and Mallory is a user at Acme.

| Component | Role |
| --- | --- |
| `app` | Backend-for-frontend (BFF). Holds browser sessions. Users log in through a third-party IdP. |
| `export-service` | Builds export files. A non-human identity with its own token. |
| `report-api` | Guards the shared reports table. |
| `connector-service` | Stores each tenant's OAuth grant to an outside file drive. |
| `preview-service` | Fetches a URL to make a thumbnail. |

ReportHub's own authorization server issues the service tokens, using the client credentials grant.

---

> [!question] Entry Prediction  
> `report-api` receives this call. The mTLS certificate is valid. The token's signature, issuer, audience, expiry, and scope are all correct.
>
> 
>
```http
GET /internal/reports/r_900 HTTP/1.1
Host: report-api.reporthub.internal
Authorization: Bearer <valid token for svc-export>
```
>
> It returns Globex's report, which ends up in Mallory's download. What failed? Commit to one.
>
> A. Authentication of `export-service`  
> B. The token lived too long  
> C. Nobody checked whom the call was *for*  
> D. The database was not encrypted

> [!check]- Answer & Why  
> **C.** Authentication worked: the caller really was `export-service`. The token could live for five seconds and the call would still succeed. Encryption protects stored or moving bytes, but `report-api` reads them on request. The missing fact is that the request began with an Acme user.

---

### Intuition to Formalism (Concreteness Fading)

#### Worked Example 1: the export that leaks

**Step 1. Mallory asks for an export and types a Globex report ID.**

```http
POST /exports HTTP/1.1
Host: app.reporthub.example
Cookie: __Host-sid=<Mallory's session>
Content-Type: application/json

{"report_id": "r_900"}
```

The `app` can tell from the session that Mallory belongs to Acme. It passes only `{"report_id": "r_900"}` to `export-service`.

**Step 2. `export-service` calls `report-api` with its own token.**

```json
{
  "iss": "https://auth.reporthub.internal",
  "sub": "svc-export",
  "aud": "https://report-api.reporthub.internal",
  "scope": "reports:read",
  "iat": 1798185600,
  "exp": 1798185900
}
```

This token lasts 300 seconds and is limited to reading reports. It names no user and no tenant. It can read **every** tenant's reports, because exports are needed for every tenant.

**Step 3. `report-api` checks the caller and returns the row.**

```python
def get_report(request, report_id):
    claims = verify_jwt(request)        # signature, iss, aud, exp: all pass
    if "reports:read" not in claims["scope"].split():
        return deny(403)
    return db.one("SELECT * FROM reports WHERE id = ?", [report_id])
```

The query is parameterized, so there is no SQL injection. The code does what it says. The result is still a breach.

#### The same trace as a picture

```mermaid
sequenceDiagram
    participant M as Mallory (Acme)
    participant A as app
    participant E as export-service
    participant R as report-api
    participant D as database
    M->>A: POST /exports for r_900
    Note over A: Knows requester is Acme
    A->>E: Build export of r_900
    Note over E: Requester tenant is gone
    E->>R: GET r_900 with svc-export token
    Note over R: Sees only svc-export
    R->>D: Select by id only
    D-->>R: Globex row
    R-->>E: Globex report
    E-->>A: Export file
    A-->>M: Download
```

| Hop | Knows who asked? | Has power to read `r_900`? |
| --- | --- | --- |
| `app` | **Yes**, from the session | No |
| `export-service` | No | **Yes**, through its token |
| `report-api` | No | **Yes**, it guards the data |

The knowledge and the power never meet at one place where a check happens.

#### Naming what you just saw

A **confused deputy** is a program that holds authority and is steered by another party into using it for that party's purpose, when that party was not entitled to the result. A "deputy" is someone trusted to act with powers others lack. Here the deputy is `export-service`, aided by `report-api`. Mallory stole no credential and broke no cryptography. She only chose an input.

The name comes from a 1988 paper by Norm Hardy. A compiler had permission to write in a system directory. A user named the system's billing file as the compiler's output file, and the compiler overwrote it.

**Ambient authority** is power that applies automatically because of *who or where a program is*, without each request having to say which permission it relies on, or for whom. The service token is ambient: the HTTP library attaches it to every call, whatever prompted the call.

| Ambient authority | What applies it automatically |
| --- | --- |
| Session cookie | The browser |
| Service token added by a client library | The service's own code |
| Access to the internal network | The server's location |
| Database account that can read all tenants | The open connection |

#### The abstract rule

State the security invariant for every path, including paths through several services:

$$
\text{touches}(q, r) \Rightarrow \text{tenant}(r) = \text{tenant}(q) \;\wedge\; \text{may}(\text{originator}(q), \text{action}, r)
$$

Read it as: if handling request $q$ touches resource $r$, then $r$ belongs to the request's tenant **and** ($\wedge$) the person or workload that started the request may do this action to it.

The values of $\text{tenant}(q)$ and $\text{originator}(q)$ must be **server-verified facts**. A `tenant_id` typed into a request body is attacker-controlled input.

#### Worked Example 1, repaired

**Step 1. Check where the knowledge still exists.** The `app` takes tenant and user from the session and checks that this user's role may export.

**Step 2. Record the approved request on the server.** The ownership predicate (`r.tenant_id = ?`) is part of the insert.

```sql
INSERT INTO export_jobs (id, tenant_id, requested_by, report_id, status, expires_at)
SELECT ?, r.tenant_id, ?, r.id, 'pending', ?
FROM reports r
WHERE r.id = ? AND r.tenant_id = ?;   -- last value comes from the session
```

If zero rows are inserted, return 404 and stop.

**Step 3. Pass only the job ID.** `export-service` calls `GET /internal/jobs/j_51/report`. It no longer gets to name a report.

**Step 4. `report-api` derives the report from the job.**

```sql
SELECT r.* FROM export_jobs j
JOIN reports r ON r.id = j.report_id AND r.tenant_id = j.tenant_id
WHERE j.id = ? AND j.status = 'pending' AND j.expires_at > ?;
```

The old "read any report by ID" route must be **removed** for `svc-export`. Otherwise it remains a second path around the fix.

**Step 5. Test the negative case.** Mallory requests `r_900`. Expect 404, no job row, and no call to `report-api`. Downloads must also filter by the session's tenant and user.

**Residual risk:** this design trusts that only `app` can write `export_jobs`. A compromised `export-service` could still read reports for jobs that are currently pending, though no longer every report.

---

### First-Principles Mechanism & Misconceptions

#### Why authentication cannot solve this

Authentication answers "who is calling?" The attack turns on "who caused this call, and what are they entitled to?"

Compare two events:

| Event | What `report-api` receives |
| --- | --- |
| A Globex user exports `r_900` (legitimate) | `svc-export` asks for `r_900` |
| Mallory exports `r_900` (attack) | `svc-export` asks for `r_900` |

The meaningful inputs are identical. A function given identical inputs cannot return "allow" for one and "deny" for the other. So no improvement to `report-api`'s verification of the *service* can separate them. The missing information has to reach the decision, or the decision has to move to where the information is.

Three conditions produce the flaw together:

1. The deputy holds power the requester lacks.
2. The requester influences the target or the action.
3. No check ties that choice to the requester's entitlement.

Break any one of them and this attack path closes.

#### Misconception: "The calling service is authenticated, so its request is legitimate"

> [!question] Predict  
> A team proposes three upgrades to the vulnerable design: (1) mTLS everywhere, (2) 30-second tokens, (3) DPoP, so a stolen token is useless without the service's private key. Does Mallory's attack still work?

> [!check]- Answer & Why  
> **Yes, unchanged.** All three help prove that the rightful service is the one using the credential. In this attack it *is* the rightful service. The token is fresh, unstolen, and used by its holder.

**Refute.** Authentication establishes a principal. Authorization decides whether an action on a resource is allowed. Even a correct scope such as `reports:read` says what *kind* of action is allowed, not *whose* report this request may reach.

**Repair.** Say: "The caller is authentic. Now, on what basis is *this target* allowed for *whoever started this*?"

Related traps:

- **"Our JWTs are stateless, so there is nothing to track."** A denylist or per-user token version is still server-side state if you need to cut off a token before expiry. Neither one stops a confused deputy, because no token here is bad.
- **"It's internal, so a long-lived API key is fine."** A static key widens the window and the damage if it leaks. Short-lived tokens are better, yet still do not supply the missing check.
- **"The checklist passed."** "Service calls use mTLS ✓, tokens expire ✓, queries parameterized ✓" were all true of the leaking system. That is false assurance. Threat modeling searches for a reachable violation of an invariant, such as the Mallory trace.

#### Per-tenant grant binding

So far the deputy spent **its own** power. It can also spend power that **a customer handed to it**.

`connector-service` stores grants: Globex's admin clicked "Allow" on the drive's consent screen, and ReportHub kept the resulting refresh token. Now Mallory sends:

```http
POST /imports HTTP/1.1
Host: app.reporthub.example
Cookie: __Host-sid=<Mallory's session>
Content-Type: application/json

{"connection_id": "con_77", "path": "/finance/q4.xlsx"}
```

`con_77` is Globex's connection. The vulnerable code looks it up by ID alone:

```sql
SELECT refresh_token_ref FROM drive_grants WHERE id = ?;
```

The drive sees a valid token, from the right client, inside the scope Globex approved. It cannot know that an Acme user chose it.

**Per-tenant grant binding** means each stored grant is tied to the tenant that created it, using server-verified facts, and every use selects the grant *within the requester's tenant*.

The use-time repair:

```sql
SELECT refresh_token_ref FROM drive_grants
WHERE id = ? AND tenant_id = ?;   -- tenant_id from the session
```

Also check that the user's role may import. No row means deny, with no fallback to another grant (fail closed).

#### Faded Example: bind the grant at creation

The use-time check trusts `drive_grants.tenant_id`. Here is how that column currently gets written. After consent, the drive redirects the browser back:

```http
GET /connect/callback?code=<code>&state=t_acme HTTP/1.1
Host: app.reporthub.example
```

```python
tenant_id = request.query["state"]
grant = exchange_code(request.query["code"], verifier)
db.save_grant(tenant_id, grant)
```

> [!question] Complete the design  
> Mallory can read and edit URLs. (a) Give one attack trace. (b) What should `state` be, what does the server store with it, and where does `tenant_id` come from?

> [!check]- Answer & Why  
> **(a)** Mallory consents with *her own* drive account, then changes `state` to `t_globex` before the callback loads. Globex's connection now points to her drive, so Globex's later exports go to her. In the reverse direction, she lures a Globex admin into a consent flow carrying `t_acme`, which files Globex's drive under Acme.
>
> **(b)** `state` is a random, single-use value. Before redirecting, the server checks that this user may connect a drive, then stores `state → {session, tenant_id, user_id, code_verifier}`. The callback requires a matching unused record for the **same session**, and reads `tenant_id` from that record.
>
> **Why:** an accurate use-time filter over a wrongly written column enforces the attacker's choice. Binding must hold at both creation and use.

**Blast radius.** If 200 tenants granted `files.readwrite`, this one service can read and change files in 200 drives. Binding limits what *requests* can steer it to do. It does not limit a compromised `connector-service`. Request the narrowest scope that works, and isolate the stored tokens.

---

#### Server-side request forgery (SSRF)

**Server-side request forgery** is a confused deputy in which an attacker makes a server send a request to a destination the attacker chose. The server's network position, and any credentials it attaches, get spent for the attacker.

##### Worked Example 2: the thumbnail fetcher

Assume an AWS-style cloud. A **metadata service** is a special address, reachable from the machine itself, that can hand the machine temporary cloud credentials.

```http
POST /previews HTTP/1.1
Host: app.reporthub.example
Cookie: __Host-sid=<Mallory's session>
Content-Type: application/json

{"url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/preview-role"}
```

**Step 1.** Mallory cannot reach that address from her laptop.  
**Step 2.** `preview-service` can, so it sends the `GET`.  
**Step 3.** With the older metadata protocol (IMDSv1), the reply contains keys:

```json
{"AccessKeyId": "ASIA...", "SecretAccessKey": "...", "Token": "...", "Expiration": "..."}
```

**Step 4.** If the service shows Mallory the response, she now holds the server's cloud identity.

The newer protocol (IMDSv2) first demands a `PUT` with a special header, which a fetcher that only lets the attacker choose a URL will not send. Require it, but note that it protects this one destination, not other internal hosts.

##### Repairing the fetcher

Suppose previews are only needed for two partner hosts:

```python
ALLOWED = {"images.partner.example", "cdn.partner.example"}

def fetch_preview(url):
    u = parse(url)
    if u.scheme != "https" or u.host not in ALLOWED or u.port not in (None, 443):
        return deny()
    ips = resolve(u.host)                    # DNS: name -> IP addresses
    if not ips or any(not is_public(ip) for ip in ips):
        return deny()
    return http_get(u, connect_to=ips[0],    # use the address just checked
                    follow_redirects=False,  # a redirect picks a new target
                    credentials=None)        # send nothing ambient
```

Why each line matters:

- **Host allowlist:** the attacker no longer chooses freely.
- **Connect to the checked address:** a name can resolve to a public address during the check and a private one a moment later. TLS must still verify the certificate against the host name.
- **No redirects:** an allowed site could reply "now go to `169.254.169.254`".

Add a network rule that blocks this service from internal addresses, so one parsing mistake is not enough. If the product must preview *any* public URL, a host allowlist is impossible: keep the address checks, check every redirect if you follow them, and run the fetcher with no useful credentials and no internal network access.

---

### Contrasting Cases

| Case | Deputy | Authority spent | Attacker chooses | Repair |
| --- | --- | --- | --- | --- |
| Export leak | `export-service` and `report-api` | Service token | Report ID | Server-recorded job tied to tenant |
| Drive import | `connector-service` | Globex's grant | Connection ID | Per-tenant grant binding |
| Thumbnail | `preview-service` | Network position, cloud role | URL | Destination limits, no credentials |
| CSRF | The victim's browser | Session cookie | The request sent | CSRF token or Origin check |

**A vendor example.** A monitoring company enters each customer's cloud account through a role the customer creates for it. If it accepts any role name a customer types, one customer can type another's. AWS's remedy is an **external ID**: the vendor generates a distinct value per customer, the customer's role requires it, and the vendor sends the value stored for the *logged-in* customer. It does not need to be secret, but the requester must not be able to choose it.

**Non-examples**

- **Stolen token.** An attacker copies the `svc-export` token from a log and calls `report-api` from another machine. No deputy is steered; this is token replay. Fix the leak and consider proof of possession.
- **Nightly billing job.** It reads all tenants' usage on a fixed schedule. It holds broad power, but no outside party picks its target or output destination. It becomes a deputy risk if a tenant-controlled field starts choosing either one.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why `report-api` could verify the service token perfectly and still leak Globex's report.

> [!check]- Answer & Why  
> The token proves that `export-service` is calling and may read reports. The legitimate request and the attack look the same at `report-api`, because the originator's tenant was dropped upstream. The service's broad ambient authority is then spent on a target Mallory chose. A good answer names **lost originator information**, **attacker-chosen target**, and **no check tying them together**.

> [!question] 2. Discrimination  
> Which is a confused deputy?  
> (a) A former employee uses a copied API key from home.  
> (b) A tenant sets a webhook URL (where ReportHub sends event notices). ReportHub sends to it from inside its network, attaching its internal service token.  
> (c) A search service takes `tenant_id` from the session and filters every query by it.

> [!check]- Answer & Why  
> **(b).** The tenant chooses the destination, and ReportHub spends its network position and token. It is SSRF, and it also leaks the token to whoever receives the request. (a) is direct use of a credential that should have been removed, with no intermediary. (c) is a control: the filter value comes from a server-verified fact. It still needs coverage of every path.

> [!question] 3. Novel transfer  
> A shared `deploy-service` serves many tenants. A tenant's CI pipeline calls it with a pipeline-issued identity token:
>
> 
>
```json
{"iss": "https://ci.example", "aud": "deploy-service",
 "repository": "acme/web", "ref": "refs/heads/main", "exp": 1798185900}
```
>
> 
>
```http
POST /deploy
{"environment": "globex-prod", "artifact": "build-8812"}
```
>
> The service verifies the token, then uses **its own** cloud role to deploy to the named environment. Write the invariant, the counterexample, and the repair.

> [!check]- Answer & Why  
> **Invariant:** a deployment changes an environment only if the verified pipeline is permitted to deploy that artifact to it, within its own tenant.
>
> **Counterexample:** a valid `acme/web` token plus `"environment": "globex-prod"` deploys Acme's code into Globex.
>
> **Repair:** keep a server-side table mapping `(issuer, repository, ref)` to a tenant and its allowed environments, writable only by authorized tenant admins. After validating the token, select the target with both the verified claims and the requested name. Check that the artifact belongs to the same tenant. Deny on no match. Narrow the deploy credentials to that one environment and make them short-lived.
>
> **Why:** a valid signature shows which pipeline is calling. It says nothing about `environment`, which sits in attacker-controlled input. **Negative test:** the trace above returns 403 and no cloud call occurs.

> [!question] 4. Spiral link: origins and object checks  
> `blog.reporthub.example` has an XSS flaw. Script there submits an HTML form to `app.reporthub.example/imports`, which accepts form bodies. The victim is a signed-in Globex admin. The session cookie is `SameSite=Lax`. Is the cookie sent? Does the tenant filter on `drive_grants` stop this?

> [!check]- Answer & Why  
> **The cookie is sent.** The two hosts are different *origins* but the same *site*, and `SameSite` works at site level. **The tenant filter does not stop it**, since the request runs in Globex's session and names Globex's connection. The browser is the confused deputy, spending the victim's ambient cookie.
>
> Add a CSRF token tied to the session, or strictly check the `Origin` header. Keep the object check too: it stops cross-tenant IDs (the IDOR case), while the CSRF defense stops requests the user did not intend.

---

### Retention Anchors

**Primitives**

- **Confused deputy:** a privileged program steered into using authority for a party not entitled to the result.
- **Ambient authority:** power applied automatically, without saying why or for whom.
- **SSRF:** an attacker chooses where a server sends a request.
- **Per-tenant grant binding:** a grant is tied to its tenant when created and filtered by tenant when used.

**Causal edges**

- Broad authority + attacker-chosen target + no entitlement check → confused deputy.
- Originator dropped between services → downstream cannot tell attack from legitimate use.
- Tenant taken from input at grant creation → later tenant filters enforce a false binding.
- Server fetches a chosen URL → network position and attached credentials become reachable.

**Refuted**

- "Authenticated caller means legitimate request." It identifies the caller, not the entitlement behind the call.
- "Shorter or stronger tokens fix it." The rightful holder is the one being steered.
- "A passed checklist means safe." Look for a trace that breaks the invariant.
