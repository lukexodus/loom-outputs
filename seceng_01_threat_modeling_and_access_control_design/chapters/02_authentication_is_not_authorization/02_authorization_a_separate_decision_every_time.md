## Authorization: A Separate Decision Every Time

### Advance Organizer

In the previous unit, **authentication** answered *"Which principal sent this request?"* A **principal** is an identity the system can name, such as a person or a program.

This unit answers the next question: ***"May that principal do this, to this thing, right now?"*** Answering it is called **authorization**.

| Question | Answered by | Example answer |
| --- | --- | --- |
| Who sent this? | Authentication | "Maria" |
| May Maria approve invoice 881 now? | Authorization | "No" |
| What must never happen? | Security invariant | "Nobody approves their own invoice" |

The running example is **Ledgerly**, an invoicing app shared by several customer companies. Each company is a **tenant**. Here the tenants are `acme` and `birch`.

This unit covers how one decision is made. Login standards, credential formats, larger permission models, and applying the decision to database queries are left to later units.

---

> [!question] Entry Prediction  
> Maria is a clerk at `acme`. She signed in with a passkey, a phishing-resistant authenticator. The web page shows **no Approve button** to clerks. Maria created invoice 881, and she types this request by hand:
>
> 
>
```http
POST /invoices/881/approve HTTP/1.1
Host: api.ledgerly.example
Cookie: session=7f3a9c
```
>
> The server code is:
>
> 
>
```python
def approve(request, invoice_id):
    user = look_up_session(request)
    if user is None:
        return 401
    mark_approved(invoice_id)
    return 200
```
>
> What status code comes back, and what happens to invoice 881?

> [!check]- Answer & Why  
> **200, and the invoice is approved.** The code asks only whether there is a logged-in user. It never asks whether *this* user may approve *this* invoice.
>
> The hidden button changes what the page displays. It does not limit what requests Maria, or an attacker using her account, can send. The passkey makes the server more confident that the sender is Maria, but Maria still should not be approving her own invoice.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: What the server needs to know

To refuse Maria correctly, the server needs more than her name:

| Input | Plain question | In Maria's request | Where the server gets it |
| --- | --- | --- | --- |
| **Subject** | Who is asking? | `maria`, tenant `acme`, job `clerk` | Session ID, then the server's own user records |
| **Action** | To do what? | `invoice.approve` | Method and path, mapped by the server |
| **Resource** | To which thing? | Invoice 881: `acme`, `pending`, created by `maria` | The path names it; the database describes it |
| **Context** | Under what circumstances? | Current time, or acting for someone else | Server clock and server records |

The request may say *which* action and *which* invoice the caller wants. It must not supply the facts that justify permission. If Maria adds `{"job": "approver"}` to the body, that is attacker-controlled input, and the server ignores it.

An **authorization decision** takes these four inputs (subject, action, resource, context) and returns **allow** or **deny**.

#### Step 2: Write down what is allowed

A **policy** is a written set of rules that says which combinations are allowed. Ledgerly starts with three:

| Rule | Allow this action | Only if all of these hold |
| --- | --- | --- |
| R1 | `invoice.read` | Same tenant; job is `clerk` or `approver` |
| R2 | `invoice.create` | Same tenant; job is `clerk` |
| R3 | `invoice.approve` | Same tenant; job is `approver`; status is `pending`; subject did not create it |

"Same tenant" means the subject's tenant equals the resource's tenant.

One more sentence completes the policy: **if no rule matches, the answer is deny.** This is called **deny by default**.

The same policy as a function:

```python
def decide(subject, action, resource, context):
    same_tenant = subject["tenant"] == resource["tenant"]

    if action == "invoice.read" and same_tenant and subject["job"] in {"clerk", "approver"}:
        return "allow"   # R1
    if action == "invoice.create" and same_tenant and subject["job"] == "clerk":
        return "allow"   # R2
    if (action == "invoice.approve" and same_tenant
            and subject["job"] == "approver"
            and resource["status"] == "pending"
            and resource["created_by"] != subject["id"]):
        return "allow"   # R3

    return "deny"        # no rule matched
```

The last line is deny by default. Nobody had to write a rule saying "clerks may not approve."

#### Step 3: The flow of one request

```mermaid
flowchart TD
    A["Request arrives"] --> B{"Authentication: which principal?"}
    B -->|"cannot establish one"| C["401: not authenticated"]
    B -->|"principal established"| D["Gather subject, action, resource, context"]
    D --> E{"Does any rule allow this combination?"}
    P["Written policy"] --> E
    E -->|"yes"| F["Allow: perform the action"]
    E -->|"no"| G["Deny: 403, nothing changes"]
```

**401** means the server has no valid authentication for the request. Its official name, "Unauthorized," is misleading. **403** (Forbidden) is the usual answer when the server knows who you are and still refuses.

#### Step 4: Worked examples

Facts held by the server:

- `maria`: `acme`, clerk. `dev`: `acme`, approver. `lena`: `birch`, approver.
- Invoice 881: `acme`, `pending`, created by `maria`.

| Request | Check, step by step | Result and reason |
| --- | --- | --- |
| Dev approves 881 | R3: tenant ✓, approver ✓, pending ✓, not creator ✓ | **Allow (200).** Every condition of one rule holds. |
| Maria approves 881 | R3: job ✗, creator ✗. R1 and R2 cover other actions. | **Deny (403).** Her login succeeded, but no rule matches. |
| Lena approves 881 | R3: tenant ✗, although her job is right | **Deny (403).** An approver at `birch` has no authority over `acme`. |
| Dev deletes 881 | No rule mentions `invoice.delete` | **Deny (403).** Deny by default. |

The method is always the same: collect the four inputs, look for **one rule whose every condition is true**, and deny if there is none.

#### Step 5: Your turn (faded)

Invoice 902 belongs to `acme`, was created by `maria`, and is already `approved`.

> [!question] Complete the decisions
>
> 1. Dev approves 902: tenant ✓, job ✓, not creator ✓, status ___ → ___
> 2. Maria reads 902: matching rule ___ → ___
> 3. Dev creates an `acme` invoice: matching rule ___ → ___

> [!check]- Answer & Why
>
> 1. Status ✗ → **deny**. R3 needs every condition. A resource's current state is part of the decision.
> 2. R1 → **allow**. Same tenant and job `clerk`. Creating the invoice is irrelevant to R1.
> 3. No rule → **deny**. R2 requires job `clerk`. Being an approver does not include everything a clerk can do unless a rule says so.

---

### First-Principles Mechanism & Misconceptions

#### Why the decision is separate, and made every time

Authentication produces one thing: a principal. It contains no information about the action or the resource. One logged-in session can send hundreds of requests, and the correct answer differs between them.

The answer can also change for an *identical* request:

- Dev's approval of 881 is allowed at 10:00. At 10:01 the invoice is no longer `pending`.
- Dev moves out of the approver job. His session still authenticates him, but R3 must now fail.

So each request gets a fresh decision using **current** facts. A job label copied at login and never rechecked would keep granting authority Dev no longer has.

#### Misconception: "Logged in means allowed"

> [!question] Predict  
> A teammate says: "All our endpoints require login with phishing-resistant passkeys, so only authorized requests get through." Name one request that disproves this.

> [!check]- Answer & Why  
> **Refute:** Lena, properly logged in at `birch`, sends `POST /invoices/881/approve` for an `acme` invoice. A login-only check accepts it.
>
> **Repair:** Login narrows the callers to *known* principals. It says nothing about which of their requests are *allowed*. Authenticate first, then decide on subject, action, resource, and context. Stronger authentication improves the accuracy of the subject input only.

#### Why deny by default

Suppose there are 5 principals, 6 actions, and 200 invoices:

$$
5 \times 6 \times 200 = 6000 \text{ combinations}
$$

Nobody reliably lists everything that should be forbidden. Compare what happens when a rule writer forgets something:

| Default | Forgotten case | What you notice |
| --- | --- | --- |
| Deny | A legitimate user is blocked | A complaint, then a narrow rule is added |
| Allow | An illegitimate request succeeds | Possibly nothing, until harm is found |

Two limits matter. Deny by default cannot repair a rule that is **too broad**. It also cannot protect a handler that **never asks** for a decision, like the `approve` code in the Entry Prediction.

This unit's policies contain only allow rules. Some real systems also have explicit deny rules that override allows.

---

#### Least privilege: how much should a rule allow?

**Least privilege** means each principal gets only the actions, on only the resources, under only the conditions (including time) that its task requires.

This matters greatly for **non-human identities**: principals that are programs. Examples include a **service account** (an identity created for a program) and an **AI agent** (a program that chooses and sends requests to complete a task for someone).

```mermaid
flowchart LR
    M["Maria"] -->|"request with her session"| API["Ledgerly API: decides each request"]
    M -.->|"recorded grant: read and create until 18:00"| AG["Assistant agent"]
    AG -->|"agent's own credential, acting for Maria"| API
    R["Nightly report service"] -->|"its own API key"| API
    API --> DB[("Invoices: acme and birch")]
```

Each solid arrow into the API is a request that needs its own decision.

#### Misconception: "It is an internal service, so a permanent full-access key is fine"

An **API key** is a secret string that a program presents as its credential.

> [!question] Predict  
> The report service only needs to read invoices. Its key never expires and may do anything in any tenant. An attacker copies the key from a configuration file. What can the attacker do?

> [!check]- Answer & Why  
> **Refute:** Everything the policy allows `report-svc`, for as long as the key and rule remain. A server checking only the key cannot tell the thief from the service. "Internal" describes where the service was meant to run, not who is holding its key.
>
> **Repair:** Limit the actions, the tenant, and the time. Also replace permanent keys with short-lived credentials, so a stolen copy soon stops authenticating.

The repaired rule:

| Rule | Allow this action | Only if all of these hold |
| --- | --- | --- |
| R4 | `invoice.read` | Subject is `report-svc`; invoice tenant equals this run's tenant; this run has not ended |

The run's tenant and end time come from the server's record of the scheduled job, never from the caller's claim.

The **blast radius** is how much damage a stolen or misused identity can do. With 40 tenants of 500 invoices each, and four actions (read, edit, approve, delete), the broad key reaches $4 \times 40 \times 500 = 80{,}000$ action-invoice pairs. R4 reaches $1 \times 500 = 500$ during a run, which is 160 times fewer. Some risk remains: a thief acting during a run can still read that tenant's invoices.

#### An agent acting for a person

Maria lets the assistant **read and create** invoices until 18:00. Treat the agent as the subject and "acting for Maria" as server-verified context.

| Rule | Allow | Only if all of these hold |
| --- | --- | --- |
| R5 | An action by the assistant for a person | R1–R3 allow **that person** the action on this resource, **and** that person has an unexpired grant of it to the assistant |

Both must say yes:

| Agent attempts, for Maria | Maria may? | Granted? | Decision |
| --- | --- | --- | --- |
| Read 881 at 14:00 | Yes | Yes | **Allow** |
| Approve 881 at 14:00 | No | No | **Deny** |
| Read 881 at 19:00 | Yes | Expired | **Deny** |

Even if Maria mistakenly granted `invoice.approve`, the agent would be denied, because Maria cannot pass on authority she lacks. If she withdraws the grant at 14:05, the next request is denied, provided the decision looks up the current grant.

The same shape fits an automated build-and-release job (often called a **CI job**): allow `release.deploy` only for one named project, from the approved code version, while that run is active.

---

### Contrasting Cases

| Case | What is examined | Is it a sound authorization decision? |
| --- | --- | --- |
| Dev approves a pending `acme` invoice under R3 | Subject, action, resource, state | **Yes.** All relevant facts are tested. |
| `report-svc` reads under R4 | Program identity, tenant, run time | **Yes.** It is narrow and time-limited. |
| Agent creates an invoice under R5 | Agent, person, grant, time | **Yes.** It is bounded by both person and grant. |
| Non-example: "Valid session, so proceed" | Identity only | **No.** Action and resource are ignored. |
| Non-example: "Approve button is hidden" | What the page shows | **No.** A request can be sent without the button. |
| Non-example: "Came from our internal network, so allow everything" | Network location only | **No.** Location may be one context fact, but alone it gives every program there full authority. |

#### Testing the policy against an invariant

A review checklist might say "All endpoints require login ✓". Ledgerly passes, yet Maria can still approve her own invoice. The tick is **false assurance**.

Threat modeling instead asks whether a violation is *reachable*:

- **Invariant:** On every path, an invoice becomes `approved` only through a principal who is an approver in its tenant and did not create it.
- **Violation condition:** An invoice becomes `approved` by anyone who fails one of those tests.
- **Counterexample trace:** Maria logs in → sends the approve request → login check passes → 881 is approved.
- **Mitigation:** Require R3 before `mark_approved`, on this path and every other path that approves.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Name the four decision inputs. What is the result when no rule matches, and why is that the safer choice?

> [!check]- Answer & Why  
> **Subject, action, resource, context.** No match means **deny**. A forgotten legitimate case then shows up as a blocked request, which gets noticed and fixed. Under default allow, a forgotten forbidden case silently succeeds.

> [!question] 2. Discrimination  
> Using R1–R5, give 401, 403, or 200 for each:  
> (a) A request to read 881 with no session or other credential.  
> (b) Lena, logged in, reads 881.  
> (c) Maria, logged in, sends an approve request for 881 whose body says `"job": "approver"`.

> [!check]- Answer & Why  
> (a) **401.** No principal can be established, so there is no subject to decide about.  
> (b) **403.** Lena is authenticated, but R1 requires the same tenant.  
> (c) **403.** The server takes her job from its own records. The body is attacker-controlled and cannot grant authority.

> [!question] 3. Novel transfer  
> A platform serves several schools. Every rule below also requires the subject's school to equal the grade's school.
>
> - G1: allow `grade.read` if the subject is the student on the grade.
> - G2: allow `grade.read` if the subject teaches that course.
> - G3: allow `grade.write` if the subject teaches that course and the term is open.
>
> Decide and justify, assuming the same school throughout:  
> (a) Ana changes her own grade.  
> (b) Teacher Omar changes it after the term closes.  
> (c) The head of school reads it.  
> (d) Omar's grading agent reads it.
>
> Then write a least-privilege rule for a program that emails Ana her grades once.

> [!check]- Answer & Why  
> (a) **Deny:** G1 grants reading only, and no other rule matches.  
> (b) **Deny:** G3's time condition fails.  
> (c) **Deny:** no rule covers that person. Seniority is not permission. If the job requires access, write a narrow rule.  
> (d) **Deny:** no rule covers the agent. It does not automatically inherit Omar's authority.
>
> **Sample rule:** allow the mailer `grade.read` only if the grade belongs to Ana at her school, the server's job record names Ana for this run, and the run has not ended. It gets no write access and no other students. Sending the email is a separate action that also needs a rule limiting it to Ana's recorded address.

> [!question] 4. Spiral link: write an invariant  
> The grade-change endpoint checks only that the caller is logged in. Write the security invariant, its violation condition, and a counterexample trace.

> [!check]- Answer & Why  
> **Invariant:** On every path, a grade changes only when the subject teaches that course at that school and the term is open.  
> **Violation condition:** A grade changes while any of those facts is false.  
> **Trace:** Ana logs in → sends a change request for her grade → the login check passes → the grade changes.
>
> The invariant states the property without depending on one endpoint, so it also exposes the same flaw in an import tool or an agent path.

---

### Retention Anchors

**Primitives**

- **Authorization decision:** (subject, action, resource, context) → allow or deny.
- **Policy:** the written rules saying what is allowed.
- **Deny by default:** no matching rule means deny.
- **Least privilege:** only the needed actions, resources, conditions, and time.

**Causal edges**

- Authentication establishes the subject → authorization uses it as one of four inputs.
- Facts change → decide again on every request with current facts.
- Broader or longer-lasting grant → larger blast radius.
- Agent acting for a person → limited by both the person's permissions and the grant.

**Refuted**

- "Logged in means allowed."
- "A hidden button blocks the action."
- "Internal programs can safely hold permanent full access."
- "A ticked checklist shows the invariant holds."
