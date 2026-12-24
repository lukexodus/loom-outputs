## Unaided: Audit an Unseen API for Authorization Gaps

### Advance Organizer

**Goal.** You are handed routes and database queries for an application you have never seen. You work out who should be able to do what, find every missing or misplaced check, and prove each one with a request sequence.

**Prerequisites, one line each**

- **Where the Check Lives:** every path to a protected effect must pass an enforcement point that runs on the server and fails closed.
- **Deny-by-Default Function:** access is refused unless a rule allows this subject to do this action on this resource in this context.
- **Two-Service, Two-Tenant Threat Model:** a threat is a reachable violation of a security invariant, and a trace shows how to reach it.

**Words used below**

| Term | Meaning |
| --- | --- |
| Endpoint (route) | One method plus path pattern, such as `GET /reports/{id}` |
| Handler | The function that serves one route |
| Router | A group of routes |
| Middleware | A function that runs before every handler on a router |
| Service | A program that calls your API, with no person at the keyboard. It is a principal too. |

**When this applies.** Use it whenever code lets more than one principal reach shared data: a code review, a new service, or an inherited codebase.

This is not ticking boxes on a list. You state what must never happen, then try to make it happen.

---

> [!question] Entry Prediction  
> Every route below is on a router protected by `require_login`, which returns `401` to anyone without a valid session. Report 502 is a draft belonging to company 1.
>
> 
>
```python
@api.get("/reports/{id}")
def get_report(req, id):
    return db.one("SELECT * FROM reports WHERE id = ?", [id])

@api.post("/reports/{id}/publish")
def publish(req, id):
    db.run("UPDATE reports SET status='published' "
           "WHERE id = ? AND company_id = ?", [id, req.user.company_id])
    if req.user.role != "admin":
        return Response(403)
    return Response(200)
```
>
> 1. Bo, logged in at company 2, requests `GET /reports/502`. What comes back?
> 2. Max, an ordinary member of company 1, calls publish on 502 and receives `403`. What is the report's status now?

> [!check]- Answer & Why
>
> 1. **`200` with company 1's draft.** The middleware established that Bo is Bo. Nothing asked whether Bo may read report 502.
> 2. **`published`.** The write ran before the role check. The `403` describes the response, not what happened to the data.
>
> The naive audit sees "the router requires login" and "there is an admin check" and passes both routes.

---

### Conceptual Why + Worked Example

#### Why the middleware is not enough

`require_login` runs before the handler and knows **who** is calling. In this application it does not know which report will be touched or what will be done to it. An authorization decision needs subject, action, resource and context. The middleware supplies only the subject.

```mermaid
flowchart LR
    R["Bo, company 2<br/>GET /api/reports/502"] --> M{"require_login<br/>Who are you?"}
    M -- "no session" --> X["401"]
    M -- "valid session" --> H["get_report handler<br/>May Bo read report 502?<br/>NEVER ASKED"]
    H --> Q["SELECT WHERE id = 502"]
    Q --> E["200 with company 1's draft"]
```

#### The two tools

A **principal-by-endpoint access matrix** is a table that states, for every principal and every endpoint, whether the request is allowed and under what condition. It records what *should* happen.

An **enforcement gap** is any place where the code lets through a request that the matrix denies. The check may be absent, or present but misplaced: too late, on the wrong object, fed by untrusted input, or missing from one path.

#### The procedure, and why each step exists

| Step | Do this | Why it is needed |
| --- | --- | --- |
| 1 | List every way in | An unlisted route never gets audited |
| 2 | Name principals by their relationship to the data | "Logged-in user" hides author, colleague and outsider |
| 3 | Fill the matrix from **intent**, not code | If copied from code, every bug becomes "policy" |
| 4 | Walk each path to its effect and note what is checked, and when | A check after the write protects nothing |
| 5 | Turn each mismatch into a trace | A trace separates a real gap from a suspicion |
| 6 | Fix, then add a negative test case | The test keeps the gap from returning |

#### The system under audit

**What the product owner says:**

- Each user belongs to one company and is a `member` or an `admin`.
- Anyone in a company may list and read its reports.
- A report's author may edit its title and body, only while it is a `draft`.
- Only admins of that company may publish or delete.
- A nightly program, `archive-job`, may read **published** reports from all companies. Another program, `email-sender`, needs no report access.

**Data:** company 1 has Ana (member), Max (member) and Ada (admin). Company 2 has Bo (member). Ana wrote report 501 (`published`) and report 502 (`draft`).

**Code:**

```python
def require_login(req):
    user = sessions.get(req.cookies.get("sid"))
    if user is None:
        return Response(401)
    req.user = user            # id, company_id, role: loaded server-side

def require_service(req):
    service = services.lookup(req.headers.get("X-Service-Credential"))
    if service is None:
        return Response(401)
    req.service = service      # e.g. "archive-job" or "email-sender"

api = Router(prefix="/api", middleware=[require_login])
internal = Router(prefix="/internal", middleware=[require_service])

@api.get("/reports")
def list_reports(req):
    return db.all("SELECT id, title, status FROM reports WHERE company_id = ?",
                  [req.user.company_id])

@api.get("/reports/{id}")
def get_report(req, id):
    return db.one("SELECT * FROM reports WHERE id = ?", [id])

@api.patch("/reports/{id}")
def edit_report(req, id):
    report = db.one("SELECT * FROM reports WHERE id = ? AND company_id = ?",
                    [id, req.user.company_id])
    if report is None:
        return Response(404)
    if report.author_id != req.user.id:
        return Response(403)
    db.update("reports", values=req.json, where={"id": id})  # writes all sent fields
    return Response(200)

@api.post("/reports/{id}/publish")
def publish(req, id):
    db.run("UPDATE reports SET status='published' WHERE id = ? AND company_id = ?",
           [id, req.user.company_id])
    if req.user.role != "admin":
        return Response(403)
    return Response(200)

@api.delete("/reports/{id}")
def delete_report(req, id):
    if req.headers.get("X-Role") != "admin":
        return Response(403)
    db.run("DELETE FROM reports WHERE id = ? AND company_id = ?",
           [id, req.user.company_id])
    return Response(200)

@internal.get("/reports/{id}")
def archive_read(req, id):
    return db.one("SELECT * FROM reports WHERE id = ?", [id])
```

#### Steps 1–3: the intended matrix

There are six ways in. Read each cell as "may this principal do this to a **company 1** report?"

| Endpoint | No login | Author | Colleague | Own-company admin | Other company | `archive-job` | `email-sender` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `GET /api/reports` | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `GET /api/reports/{id}` | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `PATCH /api/reports/{id}` | ❌ | title, body, if draft | ❌ | ❌ (assumed) | ❌ | ❌ | ❌ |
| `POST …/publish` | ❌ | ❌ | ❌ | ✅ if draft | ❌ | ❌ | ❌ |
| `DELETE /api/reports/{id}` | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `GET /internal/reports/{id}` | ❌ | ❌ | ❌ | ❌ | ❌ | published only | ❌ |

The owner never said whether admins may edit other people's reports. Deny it and write that in your assumption ledger. Least privilege is the safe default, and someone can correct it.

#### Step 4: what the code actually checks

"—" means the policy does not require that check.

| Route | Identity | Role or service | Tenant | Owner | State | Writable fields |
| --- | --- | --- | --- | --- | --- | --- |
| list | ✅ | — | ✅ in SQL | — | — | — |
| get | ✅ | — | **missing (G1)** | — | — | — |
| edit | ✅ | — | ✅ | ✅ | **missing (G3)** | **any (G2)** |
| publish | ✅ | **after write (G4)** | ✅ | — | harmless to repeat | — |
| delete | ✅ | **from header (G5)** | ✅ | — | — | — |
| internal read | ✅ | **any service (G6)** | — | — | **missing (G6)** | — |

The list route is sound. An audit should say so and give the reason: its tenant value comes from the server-side user record and filters every returned row.

#### Step 5: prove each gap

Each trace starts from the original data. The human attacker needs only an ordinary account and any program that can send HTTP requests.

**G1: cross-company read (sideways escalation)**

```http
GET /api/reports/502        Cookie: sid=BO
→ 200 {"id":502,"company_id":1,"status":"draft","body":"..."}
```

**G2: author publishes without an admin (upward escalation)**

```http
PATCH /api/reports/502      Cookie: sid=ANA
{"status":"published"}
→ 200                       (502 is now published)
```

Sending `{"company_id":2}` instead moves the report into another company. This is mass assignment.

**G3: published content rewritten**

```http
PATCH /api/reports/501      Cookie: sid=ANA
{"body":"changed after approval"}
→ 200
```

**G4: refused, yet done**

```http
POST /api/reports/502/publish    Cookie: sid=MAX
→ 403
GET /api/reports/502             Cookie: sid=ADA
→ 200 {"id":502,"status":"published"}
```

**G5: caller declares their own role**

```http
DELETE /api/reports/501     Cookie: sid=MAX
X-Role: admin
→ 200
```

`X-Role` is attacker-controlled input being used as a source of authority.

**G6: a service reads what its job never needs**

```http
GET /internal/reports/502
X-Service-Credential: <email-sender's credential>
→ 200 {"status":"draft", ...}
```

This is the middleware mistake again, with a program as the caller. A valid credential proves *which* service is calling, not *what it may do*. "It is internal" and "its credential is secret" are trust assumptions. If that one long-lived credential is stolen, every company's drafts are readable.

#### Step 6: fix and test

```python
def authorize(principal, action, report):
    if principal.kind == "service":
        return (principal.name == "archive-job" and action == "read"
                and report.status == "published")
    if report.company_id != principal.company_id:
        return False
    if action == "read":
        return True
    if action == "edit":
        return report.author_id == principal.id and report.status == "draft"
    if action == "publish":
        return principal.role == "admin" and report.status == "draft"
    if action == "delete":
        return principal.role == "admin"
    return False                                   # deny by default

def load_allowed(principal, action, id):
    report = db.one("SELECT * FROM reports WHERE id = ?", [id])
    if report is None or not authorize(principal, action, report):
        return None
    return report

@api.patch("/reports/{id}")
def edit_report(req, id):
    if load_allowed(req.user, "edit", id) is None:
        return Response(404)
    changes = {}
    for field in ["title", "body"]:                # only these are writable
        if field in req.json:
            changes[field] = req.json[field]
    db.update("reports", values=changes, where={"id": id, "status": "draft"})
    return Response(200)
```

The middleware sets `principal.kind` to `"user"` or `"service"`. Each other single-report route calls `load_allowed` **before** any effect and returns `404` on refusal. The list route keeps its tenant filter.

```python
# Fresh data for each test. Check the data, not only the status code.
call(MAX, "POST", "/api/reports/502/publish")
assert status_in_db(502) == "draft"      # assert: fail the test if this is false

call(ANA, "PATCH", "/api/reports/502", {"status": "published"})
assert status_in_db(502) == "draft"

assert call(BO, "GET", "/api/reports/502").status == 404
```

Write at least one such test for each of the six gaps.

---

### Faded Example

**Spec:** employees read only their own expense claims. Managers read all claims in their company. A manager may approve a `submitted` claim in their company, but never their own.

**Data:** company 1 has Eli and Fay (employees) and Mia (manager). Company 2 has Ned (manager). Claim 900 is Eli's, `submitted`. Claim 901 is Mia's, `submitted`. Claim 902 is Eli's, `draft`.

```python
api = Router(prefix="/api", middleware=[require_login])

@api.get("/claims/{id}")
def get_claim(req, id):
    claim = db.one("SELECT * FROM claims WHERE id = ? AND company_id = ?",
                   [id, req.user.company_id])
    if claim is None:
        return Response(404)
    return claim

@api.post("/claims/{id}/approve")
def approve(req, id):
    if req.user.role != "manager":
        return Response(403)
    db.run("UPDATE claims SET status = 'approved' WHERE id = ?", [id])
    return Response(200)
```

**Done for you:** the `GET` row, and its gap.

| Endpoint | Owner (employee) | Other employee | Manager, not owner | Manager, own claim | Other-company manager |
| --- | --- | --- | --- | --- | --- |
| `GET` | ✅ | ❌ | ✅ | ✅ | ❌ |
| `approve` | ? | ? | ? | ? | ? |

The `GET` gap: the query checks company but not ownership, so `GET /api/claims/900` with Fay's session returns `200`.

> [!question] Complete the audit
>
> 1. Fill the five `approve` cells.
> 2. Name every gap in `approve`.
> 3. Write one trace per gap.
> 4. Write a fix for both routes.

> [!check]- Answer & Why  
> **1. Cells:** ❌, ❌, ✅ if submitted, ❌, ❌.
>
> **2 and 3. Three gaps.** The role check is correctly placed, but it only shows that the caller is *a* manager.
>
| Gap | Trace | Result |
| --- | --- | --- |
| No tenant check | Ned: `POST /api/claims/900/approve` | Company 2 approves company 1's money |
| No self-approval ban | Mia: `POST /api/claims/901/approve` | Mia approves her own claim |
| No state guard | Mia: `POST /api/claims/902/approve` | A draft never submitted becomes approved |
>
> **4. Fix.** In `get_claim`, after loading:
>
> 
>
```python
if req.user.role != "manager" and claim.owner_id != req.user.id:
    return Response(404)
```
>
> In `approve`, keep the role check and put the other conditions in the write itself (`<>` means "not equal"):
>
> 
>
```python
changed = db.run(
    "UPDATE claims SET status = 'approved' "
    "WHERE id = ? AND company_id = ? AND owner_id <> ? "
    "AND status = 'submitted'",
    [id, req.user.company_id, req.user.id])
if changed == 0:          # number of rows updated
    return Response(404)
return Response(200)
```
>
> **Why in the `WHERE`:** the conditions are tested at the moment of the write, so the state cannot change between check and effect.

---

### Boundary Conditions & Failure Modes

| Where the procedure breaks | What goes wrong | What to do |
| --- | --- | --- |
| Nobody can state the intent | You cannot tell a gap from a feature | Deny, record the assumption, get an owner to confirm |
| The route list comes from documentation | Debug, old or automatically generated routes are skipped | Take routes from the router code or the running application |
| Data has paths without routes | Scheduled jobs, message handlers and exports bypass the matrix | Add each as a row |
| Access depends on sharing or assignment | Role columns miss people who gained access through a relationship | Add those columns, and audit who can **create** the relationship |
| Check and write are separate steps | Another request changes the state in between | Put the guard in the write's `WHERE` |
| Matrix is complete | False assurance: it says nothing about CSRF, XSS or injection | Record these as separate threats. The cookie-based writes above still need CSRF protection. |

A matrix can be fully filled and still wrong. If the intended policy is unsafe, code that matches it is unsafe too. Test the cells against your invariants, such as "no company's data ever reaches another company."

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Build your own tables.

> [!question] Unassisted: audit this helpdesk  
> **Spec:** a requester may read their own tickets and the public comments on them. Staff may read all tickets and comments in their organization, and may assign a ticket to a staff member of that organization. Internal comments are for staff only. A program called `summarizer` summarizes a ticket for a user who asks, and may see only what that user may see. Another program, `billing-sync`, needs no ticket access.
>
> **Data:** organization 1 has Rita (id 50, requester) and Sam (51, staff). Organization 2 has Tom (60, staff). Ticket 700 is in organization 1, requested by Rita, assigned to Sam. It has public comment 71 and internal comment 72. Ticket 800 is in organization 2 and has internal comment 81.
>
> 
>
```python
def can_read(user, ticket):
    if user.id == ticket.requester_id: return True
    if user.id == ticket.assignee_id:  return True
    return user.role == "staff" and user.org_id == ticket.org_id

api = Router(prefix="/api", middleware=[require_login])
internal = Router(prefix="/internal", middleware=[require_service])

@api.get("/tickets/{tid}")
def get_ticket(req, tid):
    ticket = load_ticket(tid)                 # responds 404 if absent
    if not can_read(req.user, ticket): return Response(404)
    return ticket                             # no comments included

@api.get("/tickets/{tid}/comments/{cid}")
def get_comment(req, tid, cid):
    if not can_read(req.user, load_ticket(tid)): return Response(404)
    return db.one("SELECT * FROM comments WHERE id = ?", [cid])

@api.post("/tickets/{tid}/assign")
def assign(req, tid):
    if req.user.role != "staff": return Response(403)
    db.run("UPDATE tickets SET assignee_id = ? WHERE id = ? AND org_id = ?",
           [req.json["assignee_id"], tid, req.user.org_id])
    return Response(200)

@internal.get("/tickets/{tid}")
def service_read(req, tid):
    user = load_user(req.headers["X-Acting-User"])
    ticket = load_ticket(tid)
    if not can_read(user, ticket): return Response(404)
    return {"ticket": ticket, "comments": all_comments(tid)}
```
>
> Produce the access matrix, every enforcement gap with a trace, the fixes, and negative tests.

> [!check]- Answer & Why  
> **Intended matrix** (organization 1 data):
>
| Endpoint | Requester of ticket | Same-org staff | Other org | `summarizer` | `billing-sync` |
| --- | --- | --- | --- | --- | --- |
| get ticket | ✅ | ✅ | ❌ | ❌ | ❌ |
| get comment | public only | ✅ | ❌ | ❌ | ❌ |
| assign | ❌ | ✅ to same-org staff | ❌ | ❌ | ❌ |
| internal read | ❌ | ❌ | ❌ | only for a user who asked, limited to that user's view | ❌ |
>
> Another requester in organization 1 is denied on every row. Anyone not logged in is too.
>
> **Gaps and traces**
>
| Gap | Trace | Why it happens |
| --- | --- | --- |
| Comment not tied to ticket | Rita: `GET /api/tickets/700/comments/81` returns organization 2's internal comment | The check is on ticket 700, but the effect is on a different object |
| Internal comment exposed | Rita: `GET /api/tickets/700/comments/72` returns it | Permission to read the ticket was treated as permission to read everything in it |
| Unchecked assignee | Sam: `POST /api/tickets/700/assign` with `{"assignee_id":60}`, then Tom: `GET /api/tickets/700` returns `200` | Input creates a relationship that `can_read` trusts across organizations |
| Any service accepted | `billing-sync`: `GET /internal/tickets/700` with `X-Acting-User: 51` returns everything | Service authentication used as authorization |
| Claimed user believed | `summarizer`: same request although Sam never asked | A header is the caller's claim, not a server-verified fact |
| Requester view not filtered | `summarizer` with `X-Acting-User: 50` receives comment 72 | `all_comments` ignores the user's view |
>
> **`get_ticket`** calls the check on the right object, but it inherits the flaw in `assign`. It is sound only once the assignee value can be trusted.
>
> **Fixes**
>
> - `can_read`: first return `False` if `user.org_id != ticket.org_id`.
> - `assign`: load the target user and require role `staff` and the caller's organization.
> - Comments: query `WHERE id = ? AND ticket_id = ?`, and refuse internal comments to non-staff.
> - Internal route: accept only `summarizer`. When a user asks for a summary, the web app saves a server-side record (request ID, user ID, ticket ID, time). The service sends the request ID. The API reads the user from that record, checks that the ticket matches and the record is only minutes old, then filters comments for that user.
>
> **Negative tests:** run each of the six traces and require refusal. After the assignment attempt, also check that the assignee in the database is still 51.
>
> **Residual risk:** a compromised `summarizer` can still use the records of users who recently asked. Record it.

> [!question] Transfer: no route where the data leaves  
> Only current members of a project may export its documents. A second program, `report-scheduler`, can also put messages on the same queue (a waiting line of jobs that another program processes later). `202` means "accepted for later."
>
> 
>
```python
@api.post("/exports")                       # router requires login
def request_export(req):
    queue.put({"project_id": req.json["project_id"], "user_id": req.user.id})
    return Response(202)

def export_worker(message):                 # comment: "API already checked"
    rows = db.all("SELECT * FROM documents WHERE project_id = ?",
                  [message["project_id"]])
    email(address_of(message["user_id"]), rows)
```
>
> Where is the gap, how do you prove it, and where must the check live?

> [!check]- Answer & Why  
> **Gap:** nothing checks membership, either on the route or in the worker. The comment states a trust assumption that the code shows to be false.
>
> **Trace:** Bo, not a member of project 1, sends `POST /api/exports` with `{"project_id":1}` and gets `202`. The worker then emails him every document in project 1.
>
> **Where the check lives**
>
> - **In the worker, immediately before reading and sending.** This is where the effect happens. It covers every sender, and a member removed while the job was waiting.
> - **Also in the route**, to refuse early. This is helpful but not sufficient.
>
> **What the matrix needs:** a row for the queue message as well as the route, and a column for `report-scheduler`.
>
> **The harder part:** `user_id` in a message is only as trustworthy as everything that can write to the queue. The scheduler could name any member. State which export each sender may request, restrict who can write to the queue, and prefer a server-side export record that the worker looks up.
>
> **Test:** queue a message for Bo directly, bypassing the route, and assert that no email is sent.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "This router requires login" | Where is *this subject, action, resource, context* decided? |
| An ID in a path or body | Is the object that gets **checked** the same one that gets **used**? |
| `values=req.json` | Which fields carry authority or state? |
| A role or user ID in a header or body | Who verified it? |
| A check below a write | What has already happened when it refuses? |
| "Internal service" or "already checked upstream" | What if a different caller reaches this point? |
| A column that grants access, such as an assignee | Who can set it, and to what value? |

**Invariants**

- Authentication says who is calling. Authorization says whether this request may have its effect.
- Unstated permission is denied permission.
- Every path to an effect is checked before the effect.
- Services are principals and get their own columns.

**Error traps**

- Building the matrix from the code.
- Trusting a `403` without checking the data.
- Testing only the allowed user.
- Stopping at the first gap on a route. One handler can have several.
