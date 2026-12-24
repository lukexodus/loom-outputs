## Just-in-Time, Task-Scoped Tokens

### Advance Organizer

**Where you are:** Chapter 5, on credentials for **non-human identities** (software that logs in as itself, such as a background worker or a build pipeline).

**What you need first:**

- **Client credentials grant:** a service proves its own identity to the authorization server (the token issuer) and receives its own access token, with no human user involved.
- **Scope and grant:** a scope names a kind of action a token may request, and a grant or client registration sets the most that a client can ever be given.

**The problem:** short-lived tokens beat long-lived API keys, but a token can expire soon and still be far too powerful while it lives.

**What you will be able to do:** for one job step, choose the target, action and lifetime of a token, then predict what a thief could do with it.

**About the examples:** LedgerLoop and its services are invented for teaching. The lifetimes are design choices for these examples, not values required by a standard.

> [!question] Entry Prediction  
> A nightly reminder worker gets one token at second 0. It lasts 1 hour and carries `invoices:read invoices:write mail:send payments:refund`. It is accepted by the Invoices, Mailer and Payments services.
>
> The first step only reads overdue invoices. At second 30, the token is written into a log. **What can a log reader do, and for how long?** Write your answer before opening the next block.

> [!check]- Answer & Why  
> The reader can replay the token to read and change invoices, send mail, and issue refunds, wherever the worker itself was allowed to. This lasts for the rest of the hour, plus any clock leeway.
>
> **Why:** this is a **bearer** token, so holding it is enough to use it. The services cannot tell that the worker only *meant* to read invoices. They see only what the token permits.

---

### Concrete-to-Abstract Model

#### Case: one job, two steps

The worker does two things:

1. Read one customer company's (**tenant's**) overdue invoices from the Invoices service.
2. Ask the Mailer service to send reminders.

Neither step needs refunds. The reading step does not need mail, and the mailing step does not need invoice access.

So instead of one token at startup, the worker asks for a token **right before each step**. This is **just-in-time issuance**.

#### The request for step 1

```http
POST /token HTTP/1.1
Host: auth.ledgerloop.example
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer
&client_assertion=<JWT signed with the worker's private key>
&scope=invoices%3Aread
&resource=https%3A%2F%2Finvoices.ledgerloop.example%2F
```

The body is split across lines for reading. The new field is `resource`, called a **resource indicator**. It explicitly tells the authorization server which protected resource (which API) the client wants to reach. Its value must be an absolute URI without a fragment (no `#...` part). [rfc-editor](https://rfc-editor.org/rfc/rfc8707.html)[rfc-editor](https://www.rfc-editor.org/info/rfc8707/)

The two fields answer different questions:

| Field | Question | Value here |
| --- | --- | --- |
| `resource` | **Where** may the token be used? | Invoices service |
| `scope` | **What** kind of action may it perform there? | Read invoices |

#### The response and the token

```json
{ "access_token": "<JWT>", "token_type": "Bearer",
  "expires_in": 120, "scope": "invoices:read" }
```

Decoded payload of the JWT:

```json
{
  "iss": "https://auth.ledgerloop.example",
  "sub": "reminder-worker",
  "client_id": "reminder-worker",
  "aud": "https://invoices.ledgerloop.example/",
  "scope": "invoices:read",
  "iat": 1798156800,
  "exp": 1798156920,
  "jti": "a91f"
}
```

`aud` (audience) names who should accept the token. The standard says the server SHOULD restrict the token's audience to the requested resource. "SHOULD" is weaker than "MUST", so test what your server actually does. [rfc-editor](https://www.rfc-editor.org/rfc/inline-errata/rfc8707.html)

**Lifetime works differently.** Core OAuth gives this request no lifetime field. The authorization server sets `expires_in`, so **you design lifetime as server policy**.

> [!question] Checkpoint 1  
> The request carries `scope=invoices:read` but no `resource`. Which question is left open?

> [!check]- Answer & Why  
> **Where** the token may be used. The server may apply a default, use no specific resource, or reject the request.  
> [rfc-editor](https://rfc-editor.org/rfc/rfc8707.html)  
> **Why it matters:** a scope string describes an action. Unless your system defines it otherwise, it does not reliably say which service should accept the token.

#### The whole job

```mermaid
sequenceDiagram
    participant W as Reminder worker
    participant A as Authorization server
    participant I as Invoices service
    participant M as Mailer service
    W->>A: Ask for Invoices, invoices:read
    A-->>W: Token 1 (120 s)
    W->>I: GET overdue invoices with Token 1
    I-->>W: Invoice list
    Note over W: Step 1 done, discard Token 1
    W->>A: Ask for Mailer, mail:send
    A-->>W: Token 2 (60 s)
    W->>M: POST reminders with Token 2
    M-->>W: 202 Accepted
```

Discarding Token 1 removes the worker's copy. It does **not** cancel copies held elsewhere. Those stay usable until they expire or a server-side revocation check rejects them.

#### Standing versus ephemeral privilege

- **Standing privilege** is power that is available all the time, whether or not a job is running.
- **Ephemeral privilege** is power that exists only briefly, around the job that needs it.

Short-lived tokens do not make *everything* ephemeral:

```mermaid
flowchart TD
    K["Worker's private key: STANDING"] --> A["Authorization server checks registration"]
    P["Maximum allowed targets and scopes: STANDING"] --> A
    A -->|"issues on request"| T["One token: EPHEMERAL"]
    T --> R["Resource server checks token and policy"]
    R -->|"all checks pass"| X["Action happens"]
```

A stolen **token** gives one short-lived permission. A stolen **private key** lets the thief request new tokens, up to the registered maximum, until the key is disabled.

That maximum is the client-credentials version of consent-grant blast radius: **what could be issued**, as opposed to what was issued this time.

#### The invariant

A **security invariant** is a statement that must always hold. Ours is:

> A token issued for a job step works only at that step's service, only for that step's kind of action, and only for a bounded time.

This matches current OAuth security guidance: limit a token's privileges to the minimum the use case requires. [mojoauth](https://mojoauth.com/blog/scoping-agent-permissions-rich-authorization-requests-rfc-9396-in-practice)

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: step 1, reading invoices

**1. State the step.** "Read tenant `t_17`'s overdue invoices. Expected time: 20 seconds."  
*Why:* you cannot choose the narrowest permission for a vague task like "do reminders".

**2. Choose the target:** the Invoices service only.  
*Why:* every service that receives a bearer token holds a usable copy. Extra audiences create extra places where that copy works. The standard allows several `resource` values, but this step needs one.

**3. Choose the action:** `invoices:read`.  
*Why:* reading never requires `invoices:write`.

**4. Choose the lifetime:** 120 seconds, set in server policy.  
*Why:* it covers the 20-second step with room for retries, without leaving an hour of access.

**5. Enforce it at the Invoices service.** A narrow token helps only if the receiver checks it.

```python
ME = "https://invoices.ledgerloop.example/"

def authorize_read(token, tenant_id):
    claims = verify_access_token(token)  # signature, pinned algorithm, type
    if claims is None: return 401
    if claims["iss"] != ISSUER: return 401
    aud = claims["aud"]
    audiences = aud if isinstance(aud, list) else [aud]
    if ME not in audiences: return 401
    if now() > claims["exp"] + LEEWAY: return 401
    if "invoices:read" not in claims["scope"].split(): return 403
    if not policy_allows(claims["sub"], "read", tenant_id): return 403
    return 200
```

Any error or missing claim must also deny the request (**fail closed**).

A valid signature and `sub` show **who** is calling (authentication). The last two checks decide **what that caller may do** (authorization).

**6. Keep the tenant filter in the database query.**

```sql
SELECT id, amount_due
FROM invoices
WHERE tenant_id = ? AND status = 'overdue';
```

The `?` receives the tenant ID that just passed the policy check.

**7. Predict a leak.** Assume the thief has only the token, and the service performs the checks above. Let leeway $L$ be 30 seconds. The remaining window $W$ is:

$$
W = (t_{\text{exp}} + L) - t_{\text{leak}}
$$

With times counted from issue, a leak at second 30 gives $W = (120 + 30) - 30 = 120$ seconds.

| Thief tries | Result | Reason |
| --- | --- | --- |
| Read `t_17` invoices | **Works** | This is what the token permits |
| Read `t_42` invoices | **Works if** the worker's policy covers `t_42` | Audience and scope do not choose tenants |
| Change an invoice | Fails | No write scope |
| Send mail or refund | Fails | Wrong audience and scope |
| Read after the window | Fails | Expired |

The second row is **residual risk**, the risk left after your controls. A platform-wide worker may be allowed to read every tenant. The `WHERE` clause limits each query to one tenant, but a thief can send many queries. Short life limits **how long**, not **how fast**.

**8. Write negative tests:** send this token to Mailer, use it for a write, and use it after `exp + L`. All three must be rejected.

#### Faded step: now you design step 2

> [!question] Fill the blanks  
> Step 2 asks the Mailer to queue reminders. It normally takes 10 seconds.
>
> 1. `resource` = ______
> 2. `scope` = ______
> 3. Lifetime = ______, because ______
> 4. The token leaks 15 seconds after issue, with 30 seconds of leeway. What works, and for how long?

> [!check]- Answer & Why
>
> 1. `https://mailer.ledgerloop.example/`, the only service this step calls.
> 2. `mail:send`, the only kind of action needed.
> 3. 60 seconds is a sensible choice: it covers the step and a retry. Another short value is defensible if you justify it from the step's duration.
> 4. With 60 seconds, $W = 60 + 30 - 15 = 75$ seconds. The thief can send whatever mail the Mailer allows this worker to send, possibly including phishing. Invoice and refund calls fail.
>
> **Why:** narrow does not mean harmless. The Mailer also needs limits on templates, recipients, tenants and sending rate if your invariants require them.

#### Misconception repair: "It is safe because it expires eventually"

Expiry limits only **time**. It says nothing about **where** the token works or **what** it can do.

For a leak at second 30, with 30 seconds of leeway:

| Property | Broad token | Step 1 token |
| --- | --- | --- |
| Remaining window | 3600 seconds | 120 seconds |
| Services | 3 | 1 |
| Scopes | 4 | 1 |
| Can issue refunds? | Yes, if policy allows the worker | No |

A counterexample needs only one trace:

**token logged → thief reads log → calls Payments before expiry → Payments accepts it → unwanted refund**

The token expires as designed, but the money has already moved. A long-lived API key for an "internal" service has the same weakness with a much longer window: being internal does not stop a log or compromised server from exposing it.

**Short-lived also does not mean revocable.** If a service only checks a JWT locally, early cancellation requires extra server-side state, such as a denylist of `jti` values. You can instead accept the remaining window as residual risk. For refunds, that may be unacceptable.

**The cost:** more token requests add latency and make jobs depend on the authorization server. If it is unavailable and no suitable valid token exists, the step should fail. Do not fall back to a broad stored key. Reusing a token briefly for the *same* target, scope and job step is a reasonable trade-off.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A teammate says, "Our worker requests tokens just in time, so stealing its private key is not serious." Explain what is wrong.

> [!check]- Answer & Why  
> Just-in-time issuance shortens each **token's** life. It does not shorten the life of the **ability to request tokens**.
>
> A thief with the private key may be able to authenticate as the worker and request any allowed token again and again. Reduce the registered maximum, protect or replace the stored key with platform-attested identity, and be able to disable the identity quickly.
>
> Platform identity removes a stored secret, but an attacker controlling the running workload may still request tokens as that workload.

> [!question] B. Apply it to a new system  
> A build pipeline uses its identity token to get access credentials. Today it gets one 1-hour token at job start:
>
> - Audiences: Artifact Store and Deploy API
> - Scopes: `artifacts:write artifacts:delete deploy:create`
>
> Step A uploads a build in 40 seconds. Step B starts a deployment in 10 seconds.
>
> 1. Redesign the two tokens.
> 2. Token A leaks 20 seconds after issue, with 30 seconds of leeway. Predict the damage.
> 3. Name one risk your narrow tokens do not remove.

> [!check]- Answer & Why  
> **1. One reasonable design**
>
| Token | Audience | Scope | Lifetime | Requested |
| --- | --- | --- | --- | --- |
| A | Artifact Store | `artifacts:write` | 90 s | Just before upload |
| B | Deploy API | `deploy:create` | 30 s | Just before deployment |
>
> Neither needs `artifacts:delete`. The lifetimes leave some margin over each step's duration.
>
> **2.** $W = 90 + 30 - 20 = 100$ seconds. The thief can write to the Artifact Store wherever policy allows this pipeline. Token A cannot deploy.
>
> However, if the thief can replace the build and Step B deploys it **by name**, the malicious file could be deployed by the legitimate job. Have the trusted build step record the file's cryptographic hash, pass it to deployment separately from the store, and verify it before running the file.
>
> **3.** A compromised build runner can still use the pipeline's identity to request permitted tokens, or alter the build before hashing it. Restrict the trust policy by claims such as repository, branch and deployment environment. Those restrictions do not make a compromised approved job trustworthy.
>
> **Why this transfers:** you traced each step to its target and action, then followed what an allowed write could affect later.

**Ready to advance when** you can do both without looking back, and can separate these three leaks: an access token, the client's private key, and control of the running workload.

---

### Retention Anchors

**Core primitives**

- **Just-in-time issuance:** get the token immediately before the step.
- **Resource indicator:** say which service the token is for.
- **Scope:** say which kind of action is requested.
- **Lifetime:** bound how long a copy works.
- **Standing privilege:** remains available between jobs.
- **Ephemeral privilege:** exists briefly for a job.

**Causal edges**

- Narrower audience → fewer services accept a stolen copy.
- Narrower scope → fewer kinds of action work.
- Shorter lifetime → less time to use it.
- Stolen ability to request tokens → short expiry can be bypassed by getting new ones.

**Boundary conditions**

- These limits work only if resource servers enforce them.
- Audience and scope do not by themselves isolate tenants or objects.
- A few seconds can be enough for serious damage.
- A copied bearer token still works for its holder while it remains acceptable. The next unit tackles that remaining weakness.

**Four questions for any job step:** Where? What? How long? If it leaks now, what happens?
