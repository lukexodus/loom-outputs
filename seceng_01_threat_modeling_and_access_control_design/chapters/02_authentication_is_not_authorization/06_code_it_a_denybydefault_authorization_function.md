## Code It: A Deny-by-Default Authorization Function

### Advance Organizer

**Goal.** You will write `can(principal, action, resource)`, a function that answers one question: *may this caller do this thing to this object?* You will also write tests showing that it refuses the wrong user, the wrong tenant, an unknown action, and a failed lookup.

**What you already have**

- **Small decision functions (ch00.it04):** a function takes inputs and uses early returns to hand back an answer.
- **Sideways and upward escalation (ch02.it04):** an attacker may reach a peer's data (horizontal) or a more powerful user's abilities (vertical).
- **Where the check lives (ch02.it05):** the server must check every path to a protected object, because anything in the browser can be bypassed.

In ch02.it02 you saw that authorization is a separate decision every time. Here you turn that decision into code.

**When to use this procedure.** Use it whenever a request, background job or automated program is about to read or change something that not everyone may touch.

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| **Central check function** | One function that holds the permission rules, called by every part of the server that needs a decision |
| **Fail closed** | When the function cannot find out whether something is allowed, it answers "no" |
| **Negative test case** | A test that passes only when a request is **refused** |

---

> [!question] Entry Prediction  
> A developer wrote this when the product had one customer company, `acme`. A second company, `globex`, has now joined. (A **tenant** is one such customer, whose data must stay separate.)
>
> 
>
```python
def can_naive(principal, action, resource, db):
    if principal is None:        # None means "no value": nobody is signed in
        return False
    if action == "invoice:update" and db.role_of(principal, "acme") == "viewer":
        return False
    return True
```
>
> A **role** is a job label such as `viewer` or `editor`. Ana is an `editor` at acme, Ben is a `viewer` at acme, and Gita is an `editor` at globex. Both of these tests pass:
>
> - Ana can update an acme invoice.
> - Ben can read an acme invoice.
>
> Name at least two requests this function allows but should refuse.

> [!check]- Answer & Why
>
> - **Gita reads or updates an acme invoice.** She has no acme role, so the role is not `"viewer"`, and the code falls through to `True`.
> - **Ana updates a globex invoice.** The code checks her acme role and never asks which tenant owns the invoice.
> - **Ana runs `invoice:delete`.** No rule mentions deleting, so it is allowed.
>
> **Why the tests missed this:** they only asked whether permitted people succeed. A function that always returns `True` would also pass both. Success tests show that the feature works. They say nothing about whether unwanted requests are refused.

---

### Conceptual Why + Worked Example

#### Start with one request

Ana signs in to acme and sends this request, naming a **globex** invoice:

```http
PATCH /invoices/inv-900 HTTP/1.1
Host: api.example.test
Cookie: sid=8f3c1a
Content-Type: application/json

{"amount": 1, "tenant": "acme"}
```

The required response is a refusal:

```http
HTTP/1.1 403 Forbidden
```

Sort the facts by where they come from:

| Fact | Source | Can the caller choose it? |
| --- | --- | --- |
| Principal is `user:ana` | Server looks up the session ID | No, if the session is sound |
| Action is `invoice:update` | The server code for this route | No |
| Invoice ID is `inv-900` | Request path | **Yes** |
| `"tenant": "acme"` | Request body | **Yes** |
| Which tenant owns `inv-900` | Server's database | No |
| Ana's role in that tenant | Server's database | No |

Ana is properly authenticated: the server knows who she is. That does not entitle her to this invoice. The decision must rest on the server's facts, so the body's `tenant` field gets no say.

#### Where the function sits

A person is not the only kind of principal. A **service account** is an identity for a program. Here, `svc:report-bot` is a nightly job that reads acme invoices to build a report.

```mermaid
flowchart LR
    B["Any browser"] -->|"untrusted request"| H
    subgraph S["Our server: inside the trust boundary"]
        H["Invoice route code"] --> C["can: the central check"]
        J["Nightly job as svc:report-bot"] --> C
        C --> D[("Invoices and memberships")]
    end
```

The route code and the job are **policy enforcement points**: they ask, then obey. `can` is the **policy decision point**: it answers. The job gets no free pass for being internal.

#### The procedure

1. **State the invariants**, meaning what must always be true.
   - I1: A principal touches only resources in a tenant where it has a role.
   - I2: A role performs only the actions explicitly listed for it.
   - I3: If a needed fact is missing, the answer is no.
2. **List what is allowed.** Everything else is refused.
3. **Fetch facts from the server**, refusing as soon as one is missing.
4. **Turn errors into refusals.**
5. **Test one allowed request, then change one thing at a time** and expect refusal.

#### The complete code

Save this as `authz.py`. The `DB` class is a small stand-in for a real database, so you can run everything on your own computer.

```python
import logging

# Step 2: the policy. A set of (role, action) pairs. Absent means refused.
ALLOWED = {
    ("viewer", "invoice:read"),
    ("editor", "invoice:read"),
    ("editor", "invoice:update"),
}

class DB:
    invoices = {"inv-100": "acme", "inv-900": "globex"}   # invoice -> owning tenant
    members = {                                           # (principal, tenant) -> role
        ("user:ana", "acme"): "editor",
        ("user:ben", "acme"): "viewer",
        ("user:gita", "globex"): "editor",
        ("svc:report-bot", "acme"): "viewer",
    }

    def tenant_of(self, invoice_id):
        return self.invoices.get(invoice_id)              # None if not found

    def role_of(self, principal, tenant):
        return self.members.get((principal, tenant))      # None if not a member

def can(principal, action, resource, db=DB()):
    try:                                        # Step 4: watch for errors
        if principal is None:                   # Step 3: no caller, no access
            return False
        tenant = db.tenant_of(resource)         # tenant comes from the RESOURCE
        if tenant is None:
            return False
        role = db.role_of(principal, tenant)    # role in THAT tenant only
        if role is None:
            return False
        return (role, action) in ALLOWED        # the only route to True
    except Exception:
        logging.exception("authorization lookup failed")
        return False                            # fail closed
```

#### Why each part works

- **`ALLOWED` lists permissions, not bans.** A new action such as `invoice:delete` is refused until someone deliberately adds it. A list of bans would allow anything its author forgot.
- **The tenant is read from the invoice's record.** The caller can choose *which* invoice to name, but cannot choose who owns it.
- **The role is looked up per tenant.** Being an editor at globex gives Gita nothing at acme.
- **`try` / `except`** means that if a line inside `try` raises an error, Python jumps to `except`. A database timeout therefore becomes "no". The log line lets operators see the outage.

```mermaid
flowchart TD
    S["can is called"] --> P{"Principal present?"}
    P -- no --> X["Return False"]
    P -- yes --> T{"Resource's tenant found?"}
    T -- no --> X
    T -- yes --> R{"Role in that tenant?"}
    R -- no --> X
    R -- yes --> A{"Role and action listed?"}
    A -- no --> X
    A -- yes --> Y["Return True"]
    S -. "any lookup error" .-> X
```

In a real application, the two lookups would be parameterized queries:

```sql
SELECT tenant_id FROM invoices    WHERE id = ?;
SELECT role      FROM memberships WHERE principal_id = ? AND tenant_id = ?;
```

The route that received Ana's request uses the answer like this (a sketch, not part of `authz.py`):

```python
if not can(session_principal, "invoice:update", invoice_id_from_path):
    return 403
# only now change the invoice
```

#### The tests

Add this below the code, then run `python3 authz.py`. `assert` stops the program with an error if the statement after it is false.

```python
class BrokenDB(DB):                              # same data, but one lookup fails
    def role_of(self, principal, tenant):
        raise TimeoutError("database did not answer")

ana, edit = "user:ana", "invoice:update"

# Baseline: one request that must succeed
assert can(ana, edit, "inv-100") is True

# Negative tests
assert can("user:ben",  edit, "inv-100") is False          # wrong user: viewer
assert can("user:gita", edit, "inv-100") is False          # outsider from globex
assert can(ana, edit, "inv-900") is False                  # crossing into globex
assert can(ana, "invoice:delete", "inv-100") is False      # unknown action
assert can(ana, edit, "inv-404") is False                  # no such invoice
assert can(None, edit, "inv-100") is False                 # not signed in
assert can(ana, edit, "inv-100", BrokenDB()) is False      # lookup failure

# The program identity gets the same scrutiny
assert can("svc:report-bot", "invoice:read", "inv-100") is True
assert can("svc:report-bot", edit, "inv-100") is False
assert can("svc:report-bot", "invoice:read", "inv-900") is False

print("all tests passed")
```

An error report about the timeout will appear before the success message. That is expected, because the lookup-failure test triggers the log line.

Each negative test is an attempt to build a **counterexample trace**: a concrete sequence showing an invariant being broken. This is the core of threat modeling. You ask how each promise could be violated, then check whether that path is closed. Ticking "has access control" on a checklist would have approved `can_naive`.

> [!question] Does your test really guard the rule?  
> Suppose someone changes `db.role_of(principal, tenant)` to `db.role_of(principal, "acme")`. Which test fails: "Gita updates inv-100" or "Ana updates inv-900"?

> [!check]- Answer & Why  
> Only **"Ana updates inv-900"** fails. Ana's acme role is `editor`, so the broken code lets her change a globex invoice.
>
> The Gita test still passes, because Gita has no acme role anyway. A test guards a rule only if **breaking that rule makes the test fail**. To check this, break the code on purpose, watch the test fail, then restore the code.

---

### Faded Example

> [!question] Complete the expense-report check  
> Rules:
>
> - Employees and managers may **edit** only their own reports.
> - Managers may **approve** reports in their tenant, but **never their own**.
>
> `db.report(id)` returns something like `{"tenant": "acme", "owner": "user:raj"}`, or `None`. Fill blanks 1 to 5. Then write three negative tests for blank 6.
>
> 
>
```python
MAY = {("employee", "expense:edit"),
       ("manager",  "expense:edit"),
       ("manager",  "expense:approve")}

def can(principal, action, resource, db):
    try:
        if principal is None:
            return False
        report = db.report(resource)
        if report is None:
            return ____1____
        role = db.role_of(principal, ____2____)
        if (role, action) not in MAY:
            return False
        if action == "expense:edit":
            return ____3____
        if action == "expense:approve":
            return ____4____
        return False
    except Exception:
        logging.exception("authorization lookup failed")
        return ____5____
```
>
> Test data: `exp-1` belongs to Raj and `exp-2` to Lee, both at acme. Raj and Mia are acme employees. Lee is an acme manager. Sol is a globex manager.
>
> **Blank 6:** same tenant but wrong user, wrong tenant, and self-approval.

> [!check]- Answer & Why
>
> 1. `False`. There is no record to base a permission on.
> 2. `report["tenant"]`. The tenant comes from the resource.
> 3. `report["owner"] == principal`. This is the ownership predicate, which stops sideways access between coworkers.
> 4. `report["owner"] != principal`. Having the manager role is necessary but not sufficient.
> 5. `False`. This is failing closed.
>
> Blank 6:
>
> 
>
```python
assert can("user:mia", "expense:edit",    "exp-1", db) is False  # coworker
assert can("user:sol", "expense:approve", "exp-1", db) is False  # other tenant
assert can("user:lee", "expense:approve", "exp-2", db) is False  # own report
```
>
> Sol is a good attacker to test because he *is* a manager, just in the wrong tenant.
>
> The final `return False` matters too. If someone adds an action to `MAY` but forgets to write its rule, it stays refused.
>
> Pair these with success tests (Raj edits `exp-1`, Lee approves `exp-1`). A function that always says `False` passes every negative test.

---

### Boundary Conditions & Failure Modes

A correct function can still sit inside an unsafe system.

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| A route, export or job never calls `can` | A central function does not by itself give complete mediation | Trace every path to the data and confirm each one asks |
| The caller ignores the answer | `can(...)` runs, then the change happens anyway | Stop the action unless the result is `True` |
| Principal is read from a request field | The attacker writes `"user": "user:ana"` | Take it only from server-verified identity |
| `except` returns `True` | Causing an error grants access | Return `False` and log |
| A list or search route | Checking one invoice does not filter a query returning many | Restrict the query to tenants and records the caller may see |
| The function returns `"deny"` | Python treats non-empty text as true | Return only `True` or `False` |
| The route accepts every body field | A permitted editor also changes `tenant_id` (mass assignment) | Accept only named, permitted fields |

**Facts can change between the check and the write.** Suppose only draft invoices may be edited. Another request might finalize the invoice right after your check. Repeat the condition in the write itself, then confirm that one row changed:

```sql
UPDATE invoices SET amount = ?
WHERE id = ? AND tenant_id = ? AND status = 'draft';
```

**Internal does not mean trusted.** If `svc:report-bot` signs in with a secret key that never changes, a stolen key keeps working until someone notices and disables it. Do not accept that as normal for an internal program. `can` limits what the thief can reach, but it cannot tell the thief from the real job.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Problem: documents with states  
> Each document has a `tenant`, an `author`, and a `status` of `draft` or `published`. `db.doc(id)` returns those fields or `None`. `db.role_of(principal, tenant)` returns `"member"` or `None`.
>
> - A member of the document's tenant may **read** it if it is published.
> - Only the author may **read** a draft.
> - Only the author may **publish**, and only a draft.
>
> Write `can(principal, action, resource, db)`. Then list your negative tests.

> [!check]- Answer & Why
>
> 
>
```python
def can(principal, action, resource, db):
    try:
        if principal is None:
            return False
        doc = db.doc(resource)
        if doc is None:
            return False
        if db.role_of(principal, doc["tenant"]) is None:
            return False
        is_author = doc["author"] == principal
        if action == "doc:read":
            return (doc["status"] == "published"
                    or (doc["status"] == "draft" and is_author))
        if action == "doc:publish":
            return doc["status"] == "draft" and is_author
        return False
    except Exception:
        logging.exception("authorization lookup failed")
        return False
```
>
> **Negative tests, each changing one thing from an allowed request:**
>
> - A coworker reads a draft.
> - A member of another tenant reads a published document.
> - A coworker publishes a draft.
> - The author publishes an already published document. This is a rejected state transition.
> - The author tries `doc:delete`.
> - The document ID does not exist.
> - Nobody is signed in.
> - A database lookup raises an error.
>
> **Why:** tenant membership is checked first, so every later rule inherits it. The status rules name the states they accept, so an unexpected status such as `archived` is refused.

> [!question] Transfer: a program working for a person  
> An assistant program, `svc:helper`, is a member of **every** tenant so that it can help anyone. When a signed-in user asks for a summary, the server runs:
>
> 
>
```python
if can("svc:helper", "doc:read", doc_id, db):
    return summarize(doc_id)
```
>
> Gita from globex supplies the ID of a published acme document. What happens? Fix it and write a negative test.

> [!check]- Answer & Why  
> **Gita receives a summary of acme's document.** The code checks whether the *helper* may read it and never checks whether *Gita* may. She has used the helper's wider access to get something she could not get herself.
>
> Require both to be allowed:
>
> 
>
```python
def helper_may(user, action, doc_id, db):
    return (can(user, action, doc_id, db)
            and can("svc:helper", action, doc_id, db))

assert helper_may("user:gita", "doc:read", "acme-published", db) is False
```
>
> Here `user` must come from Gita's verified session, not from text in her request. The route calls `helper_may` instead of checking only the helper.
>
> **Why:** a program acting for someone should never get more than that person could. Requiring both also limits the helper by its own permissions.
>
> This rule is deliberately strict. The helper cannot read a user's draft or publish for them, because it is not the author. Allowing either would need an explicit, narrow rule recording who the helper is acting for and what that person asked it to do. Silently treating the helper as the user would hand it everything the user can do.

---

### Retention Anchors

**Decision triggers**

- "This code reads or changes a protected object" → ask `can` first.
- "A program is acting for a person" → check the person **and** the program.
- "I added an action, role or state" → write its refusal tests.

**Invariants to carry forward**

- Signing in establishes *who*. It does not establish *may*.
- Refusal is the default, and `True` requires a matching rule.
- The resource's tenant comes from server data.
- Missing facts and failed lookups mean no.

**Error traps**

| If you catch yourself saying | Remember |
| --- | --- |
| "The success tests pass" | `return True` passes them too |
| "All the refusal tests pass" | `return False` passes them too, so keep a success test |
| "There is a wrong-tenant test" | Break the tenant rule and confirm the test fails |
| "It's an internal service" | It is still a principal with limited permissions |
| "We have a central function" | Confirm that every path actually calls it and obeys it |

**One-line recall:** list what is allowed, fetch the facts yourself, refuse on doubt, and prove the refusals with tests.
