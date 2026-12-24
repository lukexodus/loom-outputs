## Where the Check Lives

### Advance Organizer

You already know that authorization is a decision about a subject, an action, a resource, and a context. This unit asks **where in the system that decision is made, and what makes the system obey it**. A correct rule in the wrong place protects nothing on the routes that never reach it.

Two refreshers:

- **ch02.it02:** Logging in establishes *who* is asking, while authorization separately decides *whether this request is allowed*, every time.
- **ch01.it03:** A call graph shows which component calls which, and a trust boundary is where data crosses from a less trusted side into a component that relies on it.

Words used below:

| Word | Plain meaning |
| --- | --- |
| Service | A program that receives requests from other programs or users and answers them |
| API gateway | The front-door service that receives internet requests and forwards them inward |
| Endpoint | One method and path pair, such as `GET /invoices/{id}` |
| Queue | A to-do list that one program writes to and another reads from later |
| Worker | A program that takes jobs from a queue and does them |

> [!question] Entry Prediction  
> An invoicing app serves two tenants, Acme and Globex. Its gateway rejects anyone who is not logged in, and rejects users who lack the "invoices" feature. Dana is a logged-in Acme user with that feature. Invoice 9002 belongs to Globex.
>
> 1. Does the gateway's check stop Dana from reading invoice 9002?
> 2. Name one other way the invoice's contents might reach someone who shouldn't see them.

> [!check]- Answer & Why
>
> 1. **No.** The gateway asked "may Dana use invoice features?" and the answer is truly yes. It never asked "may Dana read *invoice 9002*?"
> 2. Any other route to the same data counts: an export job, another internal service that calls the invoice service, a search feature, or a saved copy of the file. Each route runs only the checks that are actually on it.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three routes to one row

The protected record is one row in `invoices(id, tenant_id, total_cents)`. Acme is tenant 1 and Globex is tenant 2. Dana is user 41.

**Route 1 (R1), direct read.** Dana changes the number in the URL:

```http
GET /invoices/9002 HTTP/1.1
Host: app.example.com
Cookie: session=s_7f3a
```

The gateway looks up the session, finds user 41, confirms the feature, and forwards:

```http
GET /invoices/9002 HTTP/1.1
Host: invoice.internal
X-User-Id: 41
```

The invoice service runs `SELECT * FROM invoices WHERE id = %s` and answers `200` with Globex's invoice. This is the IDOR (insecure direct object reference) you traced before.

**Route 2 (R2), export.** Dana asks for a PDF:

```http
POST /exports HTTP/1.1
Cookie: session=s_7f3a
Content-Type: application/json

{"invoice_id": 9002}
```

The export service answers `202` (accepted, to be done later) and queues `{"invoice_id": 9002, "requested_by": 41}`. Later a worker runs:

```python
job = queue.next_job()
invoice = db.query("SELECT * FROM invoices WHERE id = %s", job["invoice_id"])
send_pdf(job["requested_by"], invoice)
```

The query is parameterized, which stops SQL injection. It does nothing about *who* may see the row.

**Route 3 (R3), internal call.** A reminder service also calls the invoice service, without going through the gateway. An attacker who can run code in that service, or in any program able to reach `invoice.internal`, sends:

```http
GET /invoices/9002 HTTP/1.1
Host: invoice.internal
X-User-Id: 88
```

The attacker typed `88`. The invoice service believes it.

#### Representational: the call graph

```mermaid
flowchart LR
  subgraph Public["Public internet: attacker-controlled input"]
    B["Dana's browser"]
  end
  subgraph Internal["Internal network"]
    G["API gateway<br/>checks: logged in? has feature?"]
    I["Invoice service"]
    E["Export service"]
    Q[("Job queue")]
    W["Export worker"]
    R["Reminder service<br/>(a program, not a person)"]
    D[("invoices table<br/>PROTECTED")]
  end
  B -->|"R1, R2"| G
  G -->|"R1"| I
  G -->|"R2"| E
  E -->|"R2"| Q
  Q -->|"R2"| W
  R -->|"R3: no gateway"| I
  I -->|"R1, R3"| D
  W -->|"R2: reads directly"| D
```

| Route | Passes the gateway? | Who decides "may this subject read this invoice?" | Who enforces that answer? |
| --- | --- | --- | --- |
| R1 direct read | Yes | Nobody | Nobody |
| R2 export | Only the initial `POST` | Nobody | Nobody |
| R3 internal call | No | Nobody | Nobody |

R1 and R2 do pass a real check, but it answers a different question. R3 skips even that one.

#### Abstract: two jobs and one rule

The table's last two columns are two separate jobs.

- A **policy decision point (PDP)** is the component that *decides*. It takes subject, action, resource, and context, applies the policy, and answers allow or deny. An answer by itself blocks nothing.
- A **policy enforcement point (PEP)** is the component that *enforces*. It sits on the request's path, obtains a decision, and lets the action happen only on an explicit allow.

The rule that ties them to the call graph is **complete mediation**:

> Every access to a protected record, by every route, passes through a PEP that applies a decision made for *that* subject, *that* action, and *that* record, at the time of the access.

"Mediate" means to stand in between. "Complete" means no route goes around.

The PDP and PEP are **roles, not necessarily separate servers**. They can be two functions in one program, or a PEP inside a service asking a separate policy service.

---

### First-Principles Mechanism & Misconceptions

#### Why position and knowledge both matter

A check can fail to protect for two independent reasons.

**1. The request never runs it.** Code only affects requests whose execution passes through it. R3 never enters the gateway, so no improvement to gateway code can change what happens on R3.

**2. The checker lacks the facts.** Compare what each component knows during R1:

| Decision input | Gateway | Invoice service, after loading the row |
| --- | --- | --- |
| Subject (who) | Yes, from the session | Only if it receives this in a way it can verify |
| Action | Yes, from the method | Yes |
| Resource ID | Yes, from the path | Yes |
| Resource's tenant | **No**, this is stored in the row | **Yes** |

The gateway sees the text `9002`. It does not know that 9002 belongs to Globex. It could be built to look that up, but that would fix only reason 1's *other* routes, not R3 or the worker.

**Why "at the time of the access"?** Suppose the export service checks Dana when she clicks, and the job runs an hour later. In between, an admin removes her from Acme. The earlier "allow" describes a state that no longer exists.

#### Misconception: "One check at the gateway covers everything behind it"

> [!question] Predict  
> A teammate adds a rule to the gateway: for `GET /invoices/{id}`, look up the invoice's tenant and compare it with the user's tenant. Which of R1, R2, R3 are now protected?

> [!check]- Answer & Why  
> **Only R1.**
>
> - **R2** enters through `POST /exports`, where the invoice ID is in the body, not the path. The new rule never matches it, and the worker reads the table itself.
> - **R3** never touches the gateway.
>
> **Refutation:** "behind the gateway" describes a network drawing, not the path a given request takes. **Repair:** for each route that ends at the data, put a PEP on that route, at a place that has the facts.

#### When a gateway check *is* enough

A gateway check can fully cover a rule when **both** conditions hold:

1. The decision needs only facts the gateway has, for example "only staff may call `/admin/stats`."
2. No other route reaches the protected action, and something actually guarantees this, such as a network rule letting only the gateway connect to that service.

Condition 2 is a trust assumption, so it belongs in your assumption ledger. If the network rule changes, the protection silently disappears.

#### Worked Example: repairing the invoice app

**Step 1. State the invariant.** A user receives an invoice's contents only if, at that moment, the user belongs to the invoice's tenant.  
*Why first:* without it, you cannot say whether a route is broken. Threat modeling here means searching for a reachable way to break this sentence.

**Step 2. Trace backward from the data.** Ask which components read the table, then who can cause them to. This finds the invoice service (R1, R3) and the worker (R2).  
*Why backward:* starting at the front door finds only routes that use the front door.

**Step 3. Write the decision once.** (This example assumes each user belongs to one tenant.)

```python
def decide(subject, action, invoice):              # PDP
    if subject is None or invoice is None:
        return "deny"
    if action in {"read", "export"} and subject.tenant_id == invoice.tenant_id:
        return "allow"
    return "deny"                                  # deny by default
```

*Why:* R1 and R2 ask the same question, so they should get answers from the same rule.

**Step 4. Enforce inside the invoice service.**

```python
def get_invoice(session_id, invoice_id):
    user = load_user_from_session(session_id)      # server-side lookup
    invoice = load_invoice(invoice_id)
    if decide(user, "read", invoice) != "allow":   # PEP
        return 404
    return 200, invoice
```

*Why here:* R1 and R3 both pass through this function, and it has the row. The service now verifies the session ID itself and ignores `X-User-Id`, so a typed `88` means nothing. Returning `404` avoids confirming that the invoice exists.

**Step 5. Give the reminder service its own identity.** It is a program, so it has no user session. It presents its own credential, and the policy grants that principal only the narrow action it needs, such as reading unpaid invoices to send reminders.  
*Why:* being on the internal network is not a credential. This adds a separate rule and a separate authenticated entry to the invoice service; the user rule in Step 3 stays unchanged.

**Step 6. Enforce again in the worker.**

```python
job = queue.next_job()
user = load_user(job["requested_by"])              # None if since removed
invoice = load_invoice(job["invoice_id"])
if decide(user, "export", invoice) != "allow":     # PEP
    record_denial(job)
else:
    send_pdf(user, invoice)
```

*Why:* the worker reads the table itself, so the invoice service's PEP is not on this path.

**Step 7. Record what is still assumed.** The worker trusts `requested_by`. The export service must set it from the verified session, never copy it from the request body (the mass assignment trap), and only the export service should be able to write to the queue. **Residual risk:** an attacker who takes over the worker itself can skip its `if` and read whatever its database account allows. A PEP restrains requests passing through a program, not someone who controls that program. Least privilege on the database account limits the damage.

#### Faded Example: a grades system

**Invariant:** a grade is revealed only to the student it belongs to, or to a teacher of that course.

- **Route A:** app → gateway (logged in?) → grade service, which loads the grade, calls `decide(user, "read", grade)`, and returns it only on allow.
- **Route B:** app → gateway (logged in?) → file service, which returns the stored file `/sheets/{course_id}.csv` containing the whole class's grades.
- **Route C:** a nightly program reads each row of the grades table and emails that grade to the address of the student named in the same row.

Route A is done for you: the PDP is `decide`, the PEP is the grade service's condition around the return, and the facts come from the verified user and the loaded row.

> [!question] Faded Step 1: audit Route B  
> Name the PDP and PEP for the question "may this user see this class sheet?" Give one request that breaks the invariant, then say where the repair goes.

> [!check]- Answer & Why  
> **Neither exists.** The gateway only checks login. A logged-in student sends `GET /sheets/CS101.csv` and receives everyone's grades.
>
> **Repair:** a PEP in the file service that asks whether this user teaches CS101 before returning the file. The grade service's check does not help, because Route B reads a **copy** of the data by a different path. Copies need the same protection as the original rows.

> [!question] Faded Step 2: audit Route C  
> No function named `decide` appears. Is the invariant broken?

> [!check]- Answer & Why  
> **Not by what is described.** No requester chooses which row or which recipient: the code takes both from the same row, so the rule "a student sees their own grade" is built into the selection itself.
>
> The protection rests on assumptions to record: the stored email address is really that student's, and users cannot change someone else's. Judge a route by whether it can violate the invariant, not by whether it contains a particular function name.

---

### Contrasting Cases

| Design | PDP | PEP | Verdict |
| --- | --- | --- | --- |
| **A.** Invoice service asks a separate policy service and returns data only on allow | Policy service | Invoice service | Mediates this route |
| **B.** Query is `SELECT id, total_cents FROM invoices WHERE id = %s AND tenant_id = %s`, with the tenant taken from the verified session | The ownership predicate | The database applying it | Mediates this query; both jobs are fused |
| **C.** Service gets "deny" from the policy service, writes a log line, and returns the invoice anyway | Policy service | None | Non-example: a decision with no enforcement |
| **D.** Web page hides the "Download" button for other tenants' invoices | Code in the browser | Code in the browser | Non-example: the attacker controls the browser and can send the request directly |
| **E.** Service returns the invoice to anyone who is logged in | Answers "is there a session?" | Service | Non-example: it enforces the wrong question, because authentication is not authorization |

Design B is compact and effective, but it protects only queries that include the predicate. A second query on the same table without it is a new unmediated route. Lists need the same care: `GET /invoices` has no single ID to check, so the tenant filter must be in the query that builds the list.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking up: what does a PDP do, what does a PEP do, and what does complete mediation require? Why is a perfect PDP alone useless?

> [!check]- Answer & Why  
> The PDP decides allow or deny from subject, action, resource, and context. The PEP sits on the path and permits the action only on allow. Complete mediation requires every access, by every route, to pass through a PEP applying a decision for that specific access at that time.
>
> A PDP alone only produces answers. If no component on the path asks it and obeys, the data flows regardless.

> [!question] 2. Discrimination  
> Service X checks "does this user have the `editor` role?" before running `UPDATE articles SET body = %s WHERE id = %s`. Articles belong to tenants. Is there a PEP? Is the route mediated?

> [!check]- Answer & Why  
> There is a PEP for the **function-level** question (may this user edit at all?), but the route is **not mediated for the object** (may they edit *this* article?). An editor in one tenant can overwrite another tenant's article. The decision must include the article's tenant, for example through `AND tenant_id = %s` with a server-verified value.

> [!question] 3. Novel transfer  
> A document app has a document service that asks a policy service before returning any document. It adds:
>
> - **Search:** gateway → search service, which returns matching text snippets from its own copy of all documents.
> - **AI assistant:** the user asks "summarize document 77." The assistant calls the document service using the assistant's own credential, which the policy allows to read every document.
>
> For each addition, which route defeats the intended user permissions, and what is the repair?

> [!check]- Answer & Why  
> **Search** skips both PDP and PEP: the document service is never called, and the copy leaks text through snippets. The search service needs its own PEP that returns only results the user may read.
>
> **Assistant** passes through both a PEP and a PDP, yet still breaks the rule, because the decision is about the **wrong subject**. The policy service answers "may the assistant read 77?" (yes) instead of also asking "may this user read 77?" The document service must learn the user's identity in a form it can verify, not from text the model produced, and allow only if the user may read the document and the assistant is permitted to act for that user.
>
> The lesson: finding a check on the route is not enough. Read what question it asks, and about whom.

> [!question] 4. Spiral link: trust boundaries and IDOR  
> A gateway verifies the session and forwards `X-Tenant-Id` to a report service, which runs `SELECT * FROM reports WHERE id = %s`. Any internal program can reach the report service. Identify the trust boundary that is being ignored, give a counterexample trace, and repair the query and its input.

> [!check]- Answer & Why  
> **Boundary:** the report service's incoming connection. Requests from arbitrary internal programs cross it, yet the service treats them as if the gateway had verified them.
>
> **Trace:** a user changes the report ID, the gateway forwards it, the query returns another tenant's row.
>
> **Repair:** `SELECT * FROM reports WHERE id = %s AND tenant_id = %s`, where the tenant value is a server-verified fact. Adding the predicate alone is insufficient: an internal attacker could type any `X-Tenant-Id`. The service must verify the identity itself (for example by looking up the session) or verify that the header really came from the gateway (for example with a message authentication code).

---

### Retention Anchors

**Primitives**

- **PDP:** decides.
- **PEP:** enforces, on the path.
- **Complete mediation:** every access, every route, the right subject and record, at the time of access.

**Causal edges**

- A route that never executes a check is unaffected by it.
- A checker without the resource's facts cannot decide object-level access.
- A copy, queue, worker, or internal caller creates another route.
- State can change between a request and its later execution, so decide again at execution.

**Refuted**

- "The gateway covers everything behind it." It covers only requests that pass through it, and only the questions it can actually answer.
- "It's internal, so the caller is trusted." Network location is not identity or permission.
- "There is a check, so the route is safe." Ask what it decides, about whom, and whether anything obeys it.

**The audit sentence:** *For this record, on this route, who decides, who enforces, and what goes around both?*
