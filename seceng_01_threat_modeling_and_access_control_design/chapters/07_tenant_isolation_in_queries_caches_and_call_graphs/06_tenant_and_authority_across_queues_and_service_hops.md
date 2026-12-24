## Tenant and Authority Across Queues and Service Hops

### Advance Organizer

**Where you are.** You can derive a tenant from a verified identity and scope queries, caches and file paths to it. All of that assumed the check and the work happen inside one request. This unit covers what happens when the work happens **later, in a different program**.

**Three refreshers:**

- **Tenant context:** the tenant a request acts in must come from a verified identity plus a membership lookup, not from text the caller typed.
- **Attenuation:** effective authority is the *intersection* of what every party in the chain may do, so it can only stay the same or shrink at each hop.
- **State-machine notation:** an event moves a system between states only if its guard condition is true, and otherwise the transition is rejected.

**New words.** A **queue** is a waiting line of messages that one program stores and another picks up later. The program that adds a message is the **producer**. The program that takes it out and does the work is the **worker**.

**The problem.** A user asks for a large export. The API checks that she is allowed, puts a message on a queue and replies "queued". Minutes later a worker builds the file. What the API checked may no longer be true.

> [!question] Entry Prediction  
> Dana is a member of tenant `acme`. At 09:00 she requests an export of all invoices. Her access token expires at 09:15. At 09:02 she is removed from `acme`. At 09:10 the worker picks up the job. Only the API ever checked her membership.
>
> What happens at 09:10? **(a)** The job fails. **(b)** The export completes and Dana can get it. **(c)** The file comes out empty.
>
> Write down your choice and the reason before opening the answer.

> [!check]- Answer & Why  
> **(b).** Removing Dana changes a row in the `memberships` table. It does not reach into the queue and change her message. The worker reads the message, queries `acme`'s invoices with its own database access, and succeeds. Nothing errors and nothing looks unusual in the logs.
>
> If you chose (a) or (c), find the line of code that would have noticed the removal. In this design there is none.

---

### Concrete-to-Abstract Model

#### The concrete case

The request and response (status `202 Accepted` means "received, not finished"):

```http
POST /v1/tenants/t_acme/exports HTTP/1.1
Host: api.example.com
Authorization: Bearer <Dana's access token>
Content-Type: application/json

{"resource": "invoices", "format": "csv"}
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"job_id": "job_7Q2", "status": "queued"}
```

The API verified the token, looked up Dana's membership in `t_acme`, and then queued this:

```json
{"tenant_id": "t_acme", "user_id": "u_dana", "authorized": true,
 "resource": "invoices", "deliver_to": "dana@acme.example"}
```

The worker does this:

```python
def handle(msg):                      # UNSAFE
    if msg["authorized"]:
        rows = db.query("SELECT * FROM invoices WHERE tenant_id = %s",
                        [msg["tenant_id"]])
        send(rows, msg["deliver_to"])
```

The query is parameterized and has a tenant predicate, yet it is still unsafe. `"authorized": true` is a note about 09:00, and the worker reads it as a fact about 09:10.

#### The picture in time

```mermaid
sequenceDiagram
    participant D as Dana
    participant A as API
    participant Q as Queue
    participant W as Export worker
    participant B as Database
    D->>A: 09:00 request export
    A->>B: Is Dana a member of acme?
    B-->>A: yes (time of CHECK)
    A->>Q: put job message
    A-->>D: 202 queued
    Note over B: 09:02 Dana's membership is deleted
    Q->>W: 09:10 hand over job message
    W->>B: read acme invoices (time of USE)
    B-->>W: all rows
    W-->>D: export delivered
```

The **time-of-check to time-of-use gap** is the interval between verifying a fact and acting on it, during which the fact can change. Here it is at least ten minutes. A backlog or a retry can stretch it to hours.

#### The picture in space

Recall from call graphs and trust boundaries that a boundary sits wherever data arrives from a place with different writers than you assumed. Ask who can put a message on this queue.

```mermaid
flowchart LR
    API["API service"] -->|writes jobs| Q[("Queue")]
    OPS["Operator replay tool"] -->|can also write| Q
    IMG["Image service, compromised"] -->|holds the same queue key| Q
    subgraph TB["Trust boundary: verify what arrives"]
        W["Export worker, can read every tenant"]
    end
    Q --> W
    W --> DB[("Multi-tenant database")]
```

Suppose the compromised image service writes this:

```json
{"tenant_id": "t_globex", "user_id": "u_anyone", "authorized": true,
 "resource": "invoices", "deliver_to": "x@attacker.example"}
```

The worker exports another company's invoices to the attacker. This is the confused deputy from your earlier traces: the worker has broad access, and someone with less access chooses how it is used.

#### The invariant

> **Security invariant:** A worker releases tenant T's data for requester P only if the job really was created for P in T, **and** P, plus anything acting for P, is still allowed to do it when the data is read and when it is handed over.

It is **violated** by any path (first run, retry, manual replay, scheduled run or download) where data moves and either half is false. Two designs follow from the two halves.

**Job authorization context** is the set of facts a message carries, or points to, so that the worker can establish who asked, in which tenant, for exactly what, and check it again. It is *evidence to verify*, not an order to obey.

**Re-authorization at execution** means the worker makes the authorization decision again, against current data, just before producing the effect.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: design the message

The API signs the job with its private key. A public-key signature is chosen over a shared-key message authentication code because anyone who can *verify* with a shared key can also *forge*.

```json
{
  "typ": "export-job+jwt", "alg": "ES256"
}
{
  "iss": "https://api.example.com",
  "aud": "export-worker",
  "jti": "job_7Q2",
  "tenant": "t_acme",
  "requester": {"iss": "https://login.example.com", "sub": "u_dana"},
  "action": "export",
  "resource": "invoices",
  "format": "csv",
  "iat": "09:00",
  "exp": "10:00"
}
```

The first object is the header and the second is the payload. Times are shown as clock times for readability; real tokens use seconds since 1970. The API also writes a row in a `jobs` table with state `queued`.

| Choice | Why it is there |
| --- | --- |
| `typ` and `aud` | A job cannot be mistaken for a login token, or the reverse |
| `jti` (job ID) plus `jobs` row | A signature does not stop a genuine message from being sent twice |
| `tenant` inside the signature | A queue writer cannot swap `acme` for `globex` |
| `requester` as issuer plus subject | Tells the worker exactly whom to re-check |
| `action`, `resource`, `format` | The job asks for one narrow thing |
| `exp` | An old job cannot wait in the queue indefinitely |
| **No** `authorized: true` | The worker decides this itself |
| **No** access token, refresh token or API key | Queues keep copies, so a stored credential can leak and be replayed |
| **No** free-form `deliver_to` | Delivery goes through a logged-in download |

#### Worked example, part 2: design the worker

```python
def handle(message):
    job = verify_job(message)                                   # step 1

    with db.transaction() as tx:                                # step 2
        tx.execute("SELECT set_config('app.tenant_id', %s, true)",
                   [job.tenant])

        if lock_job(tx, job.id, job.tenant) != "queued":        # step 3
            return reject("unknown or already handled")

        user = resolve_user(tx, job.requester)
        if not may_export(tx, user, job.tenant):                # step 4
            return refuse(tx, job, "requester not a member now")

        rows = tx.execute(EXPORT_SQL,                           # step 5
                          {"tenant": job.tenant, "user": user})
        files.write(f"exports/{job.tenant}/{job.id}.csv", rows)
        set_state(tx, job.id, "ready")
```

```sql
-- EXPORT_SQL
SELECT i.id, i.amount, i.issued_on
FROM invoices AS i
WHERE i.tenant_id = %(tenant)s
  AND EXISTS (SELECT 1 FROM memberships AS m
              WHERE m.tenant_id = i.tenant_id
                AND m.user_id = %(user)s);
```

**The reason for each step:**

1. **Verify first.** Check the signature with a pinned algorithm, then `typ`, `iss`, `aud` and `exp`. Until this passes, every field is attacker-controlled input.
2. **Set the tenant for this transaction only.** A worker reuses database connections across tenants, so a longer-lived setting could bleed into the next job. Row-level security backs up the query, provided the worker's database account does not bypass it.
3. **Lock the job row.** `lock_job` uses `SELECT ... FOR UPDATE`, so a duplicate delivery waits, then sees the job is no longer `queued`.
4. **Re-authorize** with the same central check function the API uses. This gives a clear, recorded refusal.
5. **Repeat the membership condition inside the read.** Step 4 and step 5 are separate moments. One SQL statement sees one consistent view of the data, so the condition and the rows are evaluated together.

If the membership lookup is unavailable, the error rolls the transaction back and the job stays `queued` for retry. That is failing closed.

#### Worked example, part 3: guard the hand-over

```mermaid
stateDiagram-v2
    [*] --> queued : API checks requester and records job
    queued --> ready : worker runs [message valid, job queued, requester allowed now]
    queued --> refused : requester not allowed now
    ready --> delivered : download [logged-in requester allowed now]
    ready --> ready : download rejected, nothing changes
    refused --> [*]
    delivered --> [*]
```

The download endpoint runs the check once more. Dana can still *log in*, but:

```http
GET /v1/tenants/t_acme/exports/job_7Q2/file HTTP/1.1
Cookie: session=<Dana's session>

HTTP/1.1 404 Not Found
```

#### How much does each check buy?

Take a queue delay $d_q = 10$ minutes, a run time $d_{run} = 4$ minutes, and an emailed link that works without login for $L = 1440$ minutes (24 hours). The worst case is removal just after the API's check:

$$
W = d_q + d_{run} + L = 10 + 4 + 1440 = 1454 \text{ minutes}
$$

| Design | Longest exposure window after removal |
| --- | --- |
| Check at API only, 24-hour link | 1454 minutes |
| Add a check when the worker starts | about $d_{run} + L = 1444$ minutes |
| Also require login and a check at download | no new download can start; one already in progress may finish |

A worker check alone barely helps while a long-lived link remains. The cost of the full design is small: at 20,000 jobs a day and three checks each (API, worker, download), that is $60{,}000$ lookups a day, about $0.7$ per second on average.

#### The next service hop

Suppose the worker calls a separate rendering service to make a PDF. It should not forward Dana's token, and it should not use a permanent internal API key. After re-authorizing, it proves its own workload identity to the authorization server and obtains a token like this:

```json
{"iss": "https://login.example.com", "aud": "https://render.internal",
 "sub": "u_dana", "act": {"sub": "svc:export-worker"},
 "tenant": "t_acme", "scope": "document:render",
 "iat": "09:10", "exp": "09:15"}
```

The token is for one audience, one tenant and one action, and is short-lived. Token exchange (RFC 8693) can express this, but your authorization server must be specifically configured to accept the signed job and the worker's identity as the basis for issuing it. The rendering service verifies the token itself.

> [!question] Faded Step: an agent in the chain  
> Now a reporting agent requests the export **on Dana's behalf**, under grant `grant_51`. Before the worker runs, Dana revokes that grant. She remains a member of `acme`.
>
> Fill in the three blanks, then predict the outcome.
>
> 
>
```json
"requester": {"iss": "https://login.example.com", "sub": "u_dana"},
"actor": ________,
"grant_id": ________
```
>
> 
>
```python
if not may_export(tx, user, job.tenant):
    return refuse(tx, job, "requester not a member now")
if ________________________________:
    return refuse(tx, job, "agent no longer allowed")
```

> [!check]- Answer & Why
>
> 
>
```json
"actor": {"sub": "agent_reports"},
"grant_id": "grant_51"
```
>
> 
>
```python
if not grant_is_live(tx, job.grant_id, user=user, actor=job.actor,
                     tenant=job.tenant, scope="invoices:export"):
```
>
> **Outcome:** refused, although Dana is still a member.
>
> **Why:** effective authority is an intersection, evaluated now:
>
> $$
> \text{job request} \cap \text{Dana now} \cap \text{agent's grant now} \cap \text{worker's own limits}
> $$
>
> Checking Dana alone lets the agent keep acting after she withdrew it, which is delegation turning into escalation. Checking only that *some* grant with that ID exists is also too weak: it must match this user, agent, tenant and scope. The blast radius of a grant includes every job already queued under it.

#### Misconception repair

**"It came from our internal queue, so we can trust it as written."**  
"Internal" describes the network location, not who wrote this message. The `t_globex` trace above needs only one other service holding the queue key. TLS protects the message in transit and encryption protects it in storage, but neither stops an authorized writer from writing a lie.

**"The message is a signed JWT, so it is stateless and nothing needs looking up."**  
At 09:10 Dana's token and the signed job both verify, and neither has expired. She is still removed. A signature shows who wrote something and that it is unchanged. Noticing removal or revocation takes current server-side state.

**"She was authenticated, so the job is authorized."**  
Authentication establishes that the requester is Dana. It says nothing about whether Dana may export `acme`'s data, and even less about whether she still may ten minutes later.

**"A permanent API key is fine for an internal worker."**  
Such a key identifies the worker but not the tenant, requester or task. If it leaks, it works for every tenant until someone notices and rotates it. Use an attested workload identity and short-lived narrow tokens.

**"Our threat model checklist is complete: TLS yes, encryption yes, authentication yes."**  
Dana's export passes all three and still violates the invariant. A threat model asks which reachable trace breaks the invariant:

| Reachable violation | Control | Residual risk |
| --- | --- | --- |
| Queue writer invents a job | Signature verification | A stolen API signing key allows forged jobs |
| Genuine job is replayed | Locked job state | Depends on the integrity of the `jobs` table |
| Requester removed before run | Re-check plus condition in the read | Removal during the read is not seen by that read |
| Requester removed before download | Login and re-check at download | Data already downloaded cannot be recalled |
| Worker itself is compromised | Limit its identity and network reach | It can set any tenant, so row security does not contain it |

Turn these into negative test cases. Remove the requester while the job waits and expect `refused`. Alter one byte of `tenant` and expect rejection. Deliver the same message twice and expect one export.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "The API signs every job, so the worker can simply run it." In a few sentences, say what the signature establishes, what it does not, and why.

> [!check]- Answer & Why  
> It establishes that a holder of the API's private key produced exactly these contents. It does **not** establish that the job has not already run, or that the requester is still allowed. The signature was computed at enqueue time and cannot change when the membership table changes. That is the time-of-check to time-of-use gap. Replay needs job state; removal needs a fresh check.

> [!question] 2. Transfer: a scheduled sync  
> A third-party identity provider handles login. Priya, in tenant `globex`, lets an agent create a **weekly** job that sends new customer records to an outside web address. Before week 3, Priya is removed from `globex` in your application, but her account at the identity provider stays active.
>
> Design (i) what the stored job holds, (ii) what is checked on each run, and (iii) what happens in week 3.

> [!check]- Answer & Why  
> **(i) Stored job:** job ID, `globex`, Priya's issuer and subject, the agent as actor, the grant ID, the action and record type, the destination approved at creation, and a review or expiry date. No access token. Protect it so that only the API can create or change it.
>
> **(ii) Each run:** claim this week's run once. Then check current membership, the live grant, the schedule's expiry, and that the destination is still approved. Read with the tenant predicate. Obtain a fresh short-lived token for each service hop. Because the destination is attacker-influenced input, restrict where the sender can connect to prevent server-side request forgery.
>
> **(iii) Week 3:** refuse, pause the schedule, write an audit record and notify a responsible contact at `globex`.
>
> **Why:** an active login at the identity provider proves who Priya is, not that she belongs to `globex`. There is no later download to guard, so the check must happen at read and send time. A batch already being sent is residual risk. If the business wants the sync to outlive Priya, someone currently allowed must explicitly take it over, or it must get its own service account with a named owner, purpose and narrow grant. It should not silently continue under her name.

> [!question] 3. Transfer: a pipeline job  
> A build pipeline, holding a 10-minute identity token, queues a data migration for one tenant. The migration starts 45 minutes later. A teammate proposes giving the token a 24-hour lifetime and putting it in the message. What would you do instead?

> [!check]- Answer & Why  
> Verify the pipeline's token at enqueue time. Record its verified identity claims (such as repository and branch), the tenant and the exact migration in the signed job. At execution, check that the current trust policy still accepts those claims for this action and that the job has not been cancelled. The worker then obtains its own short-lived token for that one tenant and task.
>
> **Why:** a 24-hour token sitting in a queue is a long-lived bearer secret with copies. Lengthening it enlarges the exposure window, and its signature would still not reflect a later change to the trust policy.

---

### Retention Anchors

**Core primitives**

- **Job authorization context:** verifiable facts about who asked, for which tenant, to do what. It is evidence, not an order.
- **Time-of-check to time-of-use gap:** the interval in which a checked fact can change before it is used.
- **Re-authorization at execution:** ask again, against current data, just before the effect.

**Causal edges**

- Queue added → check and use separate in time → removal can fall between them.
- Removal changes server data → queued messages and signed tokens stay the same → the worker must look.
- Broad worker access plus believed message fields → confused deputy.
- Long-lived download link → long exposure window, even with a worker check.

**Boundary conditions**

- A signature gives origin and integrity, not freshness of authority or one-time use.
- Re-authorization narrows the gap; it cannot recall data already delivered.
- Every path needs the guard, including retries, replays, schedules and downloads.
- Unknown answer means do not run.
- A compromised worker is a separate threat that message verification does not solve.
