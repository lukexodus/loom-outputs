## Attenuation: Effective Authority as an Intersection

### Advance Organizer

**Where you are:** Chapter 6, Delegation Chains and the Confused Deputy. You can already read *who* a request is for. This unit computes *what* that request may do.

**Three refreshers:**

- **Reading claims (ch06.it03):** in a token, `sub` names the person being acted for, and `act.sub` names the program actually making the call.
- **Deny-by-default function (ch02.it06):** the code returns "allow" only when every required rule says yes.
- **Scopes and consent (ch04.it02):** a scope is a named slice of access, such as `invoices:read`, that the user approves for a client application.

**Two plain terms:**

- A **delegate** is a program that does work for someone else, such as a reporting service or a build job.
- **Authority** is the set of things a request can actually get done, written as pairs of *action* and *object* (for example, "read invoice 812").

**The problem solved:** a delegate often has access of its own, and it also carries a user's token. If your code combines the two carelessly, someone gains power they should not have.

> [!question] Entry Prediction  
> Priya is an administrator at the company (tenant) Acme. She clicks **Export March invoices**. A service called `report-svc` does the work. Its own service account can read every tenant's invoices, because it also runs nightly billing.
>
> While working for Priya, what should `report-svc` be able to do?
>
> - **A.** Everything Priya can do.
> - **B.** Everything Priya can do, plus everything `report-svc` can do.
> - **C.** Less than either A or B.
>
> Commit to one, and name what limits it.

> [!check]- Answer & Why  
> **C.** It should be able to read Acme's March invoices and nothing else.
>
> A fails because the export never needs to delete or edit, so that power only adds damage if the service has a bug or is compromised. B fails because the service's access to other tenants would become reachable through Priya's click. Three separate limits apply at once: what Priya may do, what the service was granted, and what this task needs.

---

### Concrete-to-Abstract Model

#### The grounded case: follow the requests

The web app calls `report-svc` with **token A**:

```json
{
  "iss": "https://auth.ledger.example",
  "sub": "u_priya",
  "aud": "https://reports.ledger.example",
  "scope": "invoices:read invoices:write",
  "exp": 1798157100
}
```

`report-svc` must call the invoice API. Token A is addressed to `report-svc`, so passing it along would be token passthrough. Instead the service performs a token exchange, proving its own identity with a signed client assertion:

```http
POST /token HTTP/1.1
Host: auth.ledger.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<token A>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&scope=invoices:read
&resource=https://invoices.ledger.example
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<signed by report-svc>
```

(Line breaks and unencoded characters are for reading.) The authorization server returns **token B**, which lives for 300 seconds:

```json
{
  "iss": "https://auth.ledger.example",
  "sub": "u_priya",
  "act": { "sub": "report-svc" },
  "aud": "https://invoices.ledger.example",
  "scope": "invoices:read",
  "exp": 1798157100
}
```

Priya may delete invoices, but token B cannot. Authority got smaller as it moved.

#### The three limits

| Set | Question it answers | Where the truth lives | Priya's export |
| --- | --- | --- | --- |
| $U$ (user) | What may this person do **right now**? | Your database of roles and ownership | Read, write, delete on Acme invoices |
| $G$ (grant) | What was this delegate allowed to do for them? | Stored grant at the authorization server, carried as `scope` | Read and write invoices |
| $T$ (task) | What does this one job need? | A server-side task record | Read Acme's March invoices |

The symbol $\cap$ means **intersection**: keep only the items that appear in *every* set.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 430" width="100%" role="img">  
<title>Effective authority is the overlap of U, G and T (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="430" rx="8" fill="`#ffffff`" />  
<circle cx="250" cy="170" r="130" fill="`#3b82f6`" fill-opacity="0.18" stroke="`#1d4ed8`" stroke-width="2" />  
<circle cx="390" cy="170" r="130" fill="`#f59e0b`" fill-opacity="0.18" stroke="`#b45309`" stroke-width="2" />  
<circle cx="320" cy="280" r="130" fill="`#10b981`" fill-opacity="0.18" stroke="`#047857`" stroke-width="2" />  
<g font-family="sans-serif" font-size="14" fill="`#111827`" text-anchor="middle">  
<text x="180" y="90" font-weight="bold">U: user now</text>  
<text x="460" y="90" font-weight="bold">G: grant</text>  
<text x="320" y="375" font-weight="bold">T: this task</text>  
<text x="185" y="170">delete</text>  
<text x="320" y="100">write,</text>  
<text x="320" y="118">read April</text>  
<text x="458" y="165">read/write</text>  
<text x="458" y="183">Globex</text>  
<text x="320" y="195" font-weight="bold">E: read Acme</text>  
<text x="320" y="213" font-weight="bold">March</text>  
</g>  
<text x="14" y="418" font-family="sans-serif" font-size="12" fill="`#374151`">Effective authority (svg_diagram)</text>  
</svg>

Globex is a different tenant. A scope like `invoices:read` says nothing about *which* invoices, so $G$ alone would include Globex's. $U$ removes them.

#### The rule

**Authority intersection** is the first new idea:

$$
E = U \cap G \cap T
$$

$E$ is the delegate's *effective authority*. In code you rarely build these large sets. You ask three yes/no questions about one requested action on one object, and join them with **AND**.

The delegate's own service-account permissions **appear nowhere in this formula**.

#### Every hop narrows

A **hop** is one service calling the next. **Attenuation at each hop** (attenuation means "making weaker"), the second new idea, says each new token may keep or lose authority, never gain it:

$$
E_{next} = E_{incoming} \cap G_{next} \cap T \quad\Longrightarrow\quad E_{next} \subseteq E_{incoming}
$$

The symbol $\subseteq$ means "contains nothing that is not also in".

```mermaid
flowchart LR
    W["Web app<br/>Priya signed in"]
    subgraph B["Internal services: each arrow crosses a trust boundary"]
        R["report-svc"]
        I["Invoice API<br/>checks U, G, T"]
        F["Attachment API<br/>checks U, G, T"]
    end
    AS["Authorization server<br/>only narrows scope"]
    DB[("Roles, invoices,<br/>task records")]
    W -->|"A: scope read write"| R
    R -->|"exchange A"| AS
    AS -->|"B: scope read, act report-svc"| R
    R -->|"B + task ID"| I
    I -->|"exchange B"| AS
    AS -->|"C: scope read, act invoice-api"| I
    I -->|"C + task ID"| F
    I --> DB
    F --> DB
```

#### The same rule as a threat model

Threat modeling here means stating what must always be true, then looking for a reachable request sequence that makes it false. Ticking "we use OAuth" would not find any of these.

| Element | For this system |
| --- | --- |
| Security invariant | Every action done for a user lies inside $U \cap G \cap T$, on every path |
| Attacker capability | Runs code inside `report-svc` and holds token A |
| Counterexample to test | Exchange A for `invoices:write`, then edit an invoice |
| Control | Invoice API checks a task record that `report-svc` cannot change |
| Residual risk | The attacker can still read what the live task covers until the token or task expires |

Notice the counterexample. `report-svc` *chose* to request only `invoices:read`. A compromised service would request `invoices:write`, and the grant allows it. **A delegate narrowing itself is good hygiene, but it is no defense against that delegate.** The limit must be enforced by a component the delegate does not control.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: build the enforcement

**Step 1. Narrow at the authorization server.**

*Why:* a token should never carry more than the one before it. In Python, `&` between sets means intersection.

```python
def scope_for_next_hop(requested, incoming, grant):
    issued = requested & incoming & grant
    if not issued:
        raise ExchangeDenied()
    return issued
```

This runs only after the server has authenticated the caller and verified the incoming token, including that the token was addressed to that caller.

**Step 2. Compute $U$ from current data.**

*Why:* a role can change after a token is issued, so ask the database, not the token.

```python
def user_can(user, action, invoice):
    if user.tenant_id != invoice.tenant_id:
        return False
    if user.role == "admin":
        return action in {"invoices:read", "invoices:write", "invoices:delete"}
    if user.role == "member":
        return (action in {"invoices:read", "invoices:write"}
                and invoice.owner_id == user.id)
    return False                      # unknown role: deny
```

**Step 3. Compute $T$ from a record the delegate cannot edit.**

*Why:* when Priya clicks Export, the web app stores the task's user, tenant, action, month, expiry, and permitted services. The delegate sends only the task's ID. That ID is attacker-controlled input, so the record must be bound to both the user and the caller.

```python
def task_allows(task, token, action, invoice, now):
    if task is None or now >= task.expires_at:
        return False
    if task.user_id != token["sub"]:
        return False
    if token["act"]["sub"] not in task.actors:
        return False
    return (action == task.action
            and invoice.tenant_id == task.tenant_id
            and invoice.month == task.month)
```

**Step 4. Join all three, denying by default.**

*Why:* each early return is one circle saying no. This is the small decision function from ch00.it04, applied three times.

```python
def authorize(token, task, action, invoice, now):
    # token is already verified: signature, issuer, audience, expiry
    user = users.get(token["sub"])    # with several IdPs, key by (iss, sub)
    if user is None or "act" not in token:
        return False
    if not user_can(user, action, invoice):            # U
        return False
    if action not in token.get("scope", "").split():   # G
        return False
    return task_allows(task, token, action, invoice, now)  # T
```

Run three of Priya's requests through it:

| Request with token B | $U$ | $G$ | $T$ | Result |
| --- | --- | --- | --- | --- |
| `GET /invoices/812` (Acme, March) | yes | yes | yes | `200` |
| `DELETE /invoices/812` | yes | **no** | **no** | `403` |
| `GET /invoices/977` (Acme, April) | yes | yes | **no** | `403` |

**Step 5. Apply the same limits to list queries.**

*Why:* an export returns many rows, and `WHERE ... AND` is itself an intersection. Run this only after the action has passed the scope check and the task checks.

```sql
SELECT id, total_cents
FROM invoices
WHERE tenant_id = :user_tenant                                -- U
  AND (:user_role = 'admin'
       OR (:user_role = 'member' AND owner_id = :user_id))    -- U
  AND tenant_id = :task_tenant                                -- T
  AND month = :task_month;                                    -- T
```

**Step 6. Write negative tests where only one limit says no.**

*Why:* if two limits reject the same request, deleting one check goes unnoticed.

```python
# Only U says no: Sam, a member, requests Priya's invoice
assert not authorize(sam_token, sam_task, "invoices:read", priya_march, now)
# Only G says no: the task permits write, but the token is read-only
assert not authorize(token_b, write_task, "invoices:write", priya_march, now)
# Only T says no: wrong month
assert not authorize(token_b, task, "invoices:read", priya_april, now)
```

#### Faded step: your turn on the second hop

> [!question] Faded Practice  
> The invoice API now calls the attachment API to fetch a scanned copy of an invoice. It exchanges token B.
>
> - Token B scope: `invoices:read`
> - `invoice-api` requests: `invoices:read invoices:delete`
> - Grant for `invoice-api`: `invoices:read invoices:delete`
> - The task record permits both `report-svc` and `invoice-api`
>
> **1.** What scope does token C get? **2.** What does its `act` claim look like? **3.** Fill the three blanks.
>
> 
>
```python
def authorize_attachment(token, task, attachment, now):
    invoice = invoices.get(attachment.invoice_id)
    user = users.get(token["sub"])
    if invoice is None or user is None or "act" not in token:
        return False
    if ________:        # U
        return False
    if ________:        # G
        return False
    return ________     # T
```

> [!check]- Answer & Why  
> **1.** `invoices:read`. The request and the grant both include delete, but the incoming token does not. A later hop cannot recover what an earlier hop dropped.
>
> **2.**
>
> 
>
```json
"act": { "sub": "invoice-api", "act": { "sub": "report-svc" } }
```
>
> The outer `act` is the current caller. The nested one is history. Under RFC 8693, earlier actors are informational and are not used for access decisions, which is why the narrowing must already be reflected in `scope` and the task.
>
> **3.**
>
> 
>
```python
not user_can(user, "invoices:read", invoice)
"invoices:read" not in token.get("scope", "").split()
task_allows(task, token, "invoices:read", invoice, now)
```
>
> The check is made against the **parent invoice**, because tenant and ownership live there. Checking only that the attachment ID exists would be an IDOR. The attachment API repeats all three checks because it cannot assume every caller already did.

#### Misconception repair

**Misconception 1: "A delegate acting for an administrator should receive all administrator power."**

It feels natural because the administrator asked for the work. But she asked for an *export*. If `report-svc` receives all of $U$, one injected line of code in it can delete every Acme invoice. With $E$, the same compromise reads one month. The administrator's role sets the **ceiling**, and the grant and task lower it. This also limits the consent grant's blast radius: the broader $G$ is, the more $T$ has to hold back.

**Misconception 2: "The delegate's own permissions add to the user's."**

Here is the bug (`|` means union, "in either set"):

```python
allowed = user_can(user, action, invoice) or service_can(actor, action, invoice)
# as sets: E = U | D, where D is the service's own access
```

Sam, an ordinary Acme member, sends:

```http
GET /invoices/5501 HTTP/1.1
Host: invoices.ledger.example
Authorization: Bearer <sub=u_sam, act=report-svc, scope=invoices:read>
```

Invoice 5501 belongs to Globex. `user_can` says no, `service_can` says yes, and Sam's export receives `200 OK` with another company's data. The token was perfectly authentic. **Authentication told you who was calling, not what they may get.**

This is the third new idea, **escalation through delegation**: a request routed through a delegate achieves something that the intersection forbids. It takes the two directions you know from ch02.it04:

| Direction | How delegation produces it |
| --- | --- |
| Sideways (horizontal) | Sam reaches another user's or tenant's invoices through the service's broad read access |
| Upward (vertical) | Sam performs an administrator action because the service is allowed to |

**When the service really needs its own power** (say, saving the finished file to storage the user cannot touch), make that a **separate operation** with its own client-credentials token and a fixed destination chosen by server code. Never merge $D$ into the check on user data.

#### Three shortcuts that break the intersection

| Shortcut | What goes wrong | Repair |
| --- | --- | --- |
| A hop calls onward with only its own service token | `sub` disappears, so downstream code cannot apply this user's limits | Exchange the incoming token at every hop |
| "The JWT is signed, so no server state is needed" | Priya is demoted, but her token is unchanged until it expires | Read $U$ live; check the grant through introspection if changes must apply before expiry |
| A long-lived internal API key | It names no user or task and stays useful long after theft | Workload identity plus short-lived, audience-restricted tokens |

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why can adding more hops never increase effective authority when every hop intersects? Name one implementation choice that would destroy this guarantee.

> [!check]- Answer & Why  
> An intersection keeps only items already in the incoming set, so $A \cap B \subseteq A$. Repeating it produces a sequence of sets that stays the same or shrinks.
>
> The guarantee breaks if a hop replaces the incoming authority instead of intersecting with it, for example by calling downstream with its own service token, or by forming a union with its own permissions. It also breaks if the authorization server issues whatever scope is requested without comparing it to the incoming token.

> [!question] Transfer to a new system  
> A multi-tenant code-hosting platform runs a build job (`ci-runner`) when someone clicks **Deploy**.
>
> - Lee may `deploy:staging` on project `api`.
> - Dana may `deploy:staging`, `deploy:prod`, and `secrets:read`.
> - The grant for `ci-runner` acting for a user is `deploy:staging deploy:prod`, and the incoming scope matches it.
> - `ci-runner`'s own account has `deploy:prod` and `secrets:read` for a nightly scheduled release.
> - Each click creates a task: deploy one commit of `api` to **staging**.
>
> The attacker can change a build script that runs inside the job.
>
> **1.** Lee deploys, and the script requests a production deploy. Which limits reject it?  
> **2.** Dana deploys, and the script requests a production deploy, then secrets. Which limits reject each?  
> **3.** A reviewer finds `perms = user_perms if user else service_perms`. What is the flaw, and how would you redesign it?

> [!check]- Answer & Why  
> **1.** $U$ rejects it (Lee cannot deploy to production) and $T$ rejects it (the task is staging). $G$ permits it, which shows that a grant is not proof the *user* may act.
>
> **2.** Production deploy: only $T$ rejects it. Dana has the right and the grant includes it, so without a task limit, a changed script borrows her full power. Secrets: $G$ and $T$ reject it, although $U$ permits it.
>
> **3.** It fails open. If the user lookup fails on a user-triggered request (deleted account, wrong issuer, bad `sub`), the job quietly receives the service's production and secrets access. Split the two paths: user-triggered requests require a resolvable user and deny otherwise. The nightly release uses a separate client-credentials token with no end user, obtained through platform-attested workload identity, with its own narrow policy and fixed task. A build triggered by a click must have no way to obtain that token, including from the runner's environment. If the script can obtain it, your per-request intersection is bypassed entirely.

---

### Retention Anchors

**Core primitives**

- **Authority intersection:** $E = U \cap G \cap T$. User now, grant, task.
- **Attenuation at each hop:** authority stays equal or shrinks.
- **Escalation through delegation:** a delegate's path achieves what $E$ forbids.

**Causal edges**

- Union with the delegate's permissions → users reach things they could not reach directly.
- No grant or task limit → a compromised delegate holds all the user's power.
- Onward call with only a service identity → the user's limits are lost.
- Task record outside the delegate's control → the delegate cannot widen its own job.

**Boundary conditions**

- The intersection limits misuse but does not eliminate it: anything inside $E$ is still reachable by a compromised delegate.
- A correct formula with a wrong $U$ (for example, a missing tenant check) is still wrong.
- Scopes usually name actions, not particular objects, so object-level checks remain necessary.
- A scope in a token is a snapshot. $U$ can be read live at each request.
- Work with no user needs its own policy and path, not a fallback inside the user path.
