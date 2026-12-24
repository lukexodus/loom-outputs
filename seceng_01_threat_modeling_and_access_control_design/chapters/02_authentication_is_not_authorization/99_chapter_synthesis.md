## Chapter 2 Synthesis: Authentication Is Not Authorization

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CRED["Credential"] --> AUTHN["Authentication: verify the evidence"]
    AUTHN --> SESS["New session ID bound to one principal"]
    THEFT["Session ID or API key copied"] -->|"attacker is believed"| SESS

    SESS --> INPUT["Subject, action, resource, context"]
    FACTS["Current facts from server data"] --> INPUT
    INPUT --> PDP["PDP decides: can this happen?"]
    POLICY["Policy: deny by default, least privilege"] --> PDP

    PDP --> FUNC["Function: this operation at all?"]
    PDP --> OBJ["Object: on this record?"]
    PDP --> FIELD["Fields and values: may these be written?"]

    FUNC --> PEP["PEP enforces before the effect"]
    OBJ --> PEP
    FIELD --> PEP
    PEP --> EFFECT["Data is read or changed"]

    FUNC -.->|"if missing"| VERT["Vertical escalation"]
    OBJ -.->|"if missing"| IDOR["IDOR: another owner's record"]
    FIELD -.->|"if missing"| MASS["Mass assignment"]
    MASS -->|"can rewrite role or owner"| FACTS

    BYPASS["Worker, import, old API, internal caller"] -.->|"can go around the PEP"| EFFECT
    TESTS["Success tests and refusal tests"] -->|"check"| PDP
```

Follow the loop from **mass assignment** back to **facts**. A correct rule that reads a corrupted role or owner will confidently give the wrong answer.

### Side-by-Side Discrimination Table

**The layers of a request**

| Control | Use it to answer | Failure if missing | What it does *not* do |
| --- | --- | --- | --- |
| Authentication | Who is calling? | Requests can't be trusted as coming from anyone | Grant permission |
| Function-level check | May they perform this operation? | A viewer voids invoices | Limit which records |
| Object-level check or ownership predicate | May they act on this record? | Changing an ID reaches another tenant | Limit the operation or fields |
| Field allowlist | Which fields may the request write? | The caller sets `role` or `owner_id` | Limit the values |
| Value check | Is this value permitted here? | An allowed field gets a forbidden value | Choose which fields are writable |
| Complete mediation | Does every path run the needed checks? | A side route skips them | Make a wrong rule right |

**Pairs that are easy to confuse**

| A | B | How to tell them apart |
| --- | --- | --- |
| **Horizontal escalation:** reaching a peer's data or actions | **Vertical escalation:** gaining higher-level powers | Ask whether the attacker moved sideways or upward. |
| **PDP:** decides | **PEP:** enforces | A "deny" that nothing obeys protects nothing. |
| **Rotation at login:** stops a planted session ID from becoming logged in | **Expiry or revocation:** ends access through a copied ID or key | One acts at login, the other limits the damage afterwards. |
| **Phishing-resistant login:** stops a fake site from getting something usable | **Session protection:** guards what exists after login | A passkey does the first, not the second. |
| **Hidden button:** changes what honest users see | **Server check:** changes what requests can do | Only the server check is a security control here. |

### Interleaved Practice Set

Decide your answer before opening each one.

> [!question] 1. The upgraded login  
> A team replaces passwords with passkeys. A viewer (read-only user) then sends a request to this route.
>
> 
>
```python
@app.post("/invoices/<invoice_id>/void")
@login_required
def void(invoice_id):
    db.execute(
        "UPDATE invoices SET status='void' WHERE id=? AND tenant_id=?",
        (invoice_id, session.tenant_id))
    return "", 204
```
>
> What happens with an invoice from their own tenant? From another tenant? What did passkeys change?

> [!check]- Answer & Why
>
> - **Own tenant:** the invoice is voided. The route checks login and tenant, but never whether a viewer may void. This is vertical escalation.
> - **Other tenant:** no row matches, so nothing changes. The route still returns `204`, which looks like success.
> - **Passkeys:** they strengthen authentication and change neither result.
>
> **Fix:** check permission to void *before* the write, keep the tenant predicate, and return `404` if no row was updated.

> [!question] 2. The careful-looking check  
> Policy: a user may add lines only to invoices they are allowed to edit, and amounts must be positive.
>
> 
>
```python
@app.post("/invoices/<invoice_id>/lines")
@login_required
def add_line(invoice_id):
    invoice = db.get_invoice(invoice_id)
    if not can(current_user, "add_line", invoice):
        abort(403)
    db.insert("invoice_lines", values=request.json)
    return "", 201
```
>
> Find the gaps.

> [!check]- Answer & Why
>
> 1. **The checked object is not the used object.** `can` checks the invoice in the URL, but the insert takes `invoice_id` from the body. A caller can put their own invoice in the URL and someone else's in the body.
> 2. **Mass assignment.** The body chooses which columns are written.
> 3. **No value check.** A negative amount is accepted.
>
> 
>
```python
    data = request.json
    if not is_positive_number(data.get("amount")):
        abort(400)
    db.insert("invoice_lines", values={
        "invoice_id": invoice.id,      # the object that was checked
        "description": data.get("description"),
        "amount": data["amount"],
    })
```
>
> Also make sure `can` returns `False` when the invoice does not exist.

> [!question] 3. The assistant and the queue  
> Bob lets an AI agent void draft invoices for him for one hour. The API checks the request and puts a job in a queue. A worker runs it later, using a permanent full-access key. Before it runs, Bob is changed to read-only.
>
> What can go wrong, and what should the worker do?

> [!check]- Answer & Why  
> **What goes wrong:** the worker voids the invoice on the strength of an old decision. The queue and worker form another path to the effect. The permanent key also creates a large blast radius if copied.
>
> **What the worker should do:**
>
> - Take the identity of Bob and the agent from trusted server-side job data.
> - At execution, check that Bob **may still** void this invoice.
> - Check that the agent's grant covers this action and has not expired.
> - Update only if the invoice is still a draft, for example with `WHERE ... AND status='draft'`.
> - Use a limited, revocable, short-lived credential.
>
> The agent gets only what **both** Bob's permissions and the grant allow.

> [!question] 4. Three green tests  
> Policy: viewers may read. Admins may read and void. Both are limited to their own tenant.
>
> 
>
```python
def can(user, action, invoice):
    if user.tenant_id != invoice.tenant_id:
        return False
    if user.role == "viewer" and action == "void":
        return False
    return True
```
>
> These tests pass: an admin voids their own tenant's invoice, a wrong-tenant void is refused, and a viewer's void is refused. Is the function safe?

> [!check]- Answer & Why  
> No. It lists what is **forbidden** and allows everything else. A viewer may `delete`, and an unknown role may do anything within the tenant. If both tenant IDs are `None`, they also count as a match.
>
> 
>
```python
ALLOWED = {("viewer", "read"), ("admin", "read"), ("admin", "void")}

def can(user, action, invoice):
    if user is None or invoice is None:
        return False
    if user.tenant_id is None or user.tenant_id != invoice.tenant_id:
        return False
    return (user.role, action) in ALLOWED
```
>
> Add refusal tests for a viewer deleting, an unknown role, and missing tenant IDs. Keep a success test. Then temporarily remove the tenant rule and confirm that the wrong-tenant test fails.

### Novel Transfer Challenge

> [!question] The parcel lockers  
> An apartment company runs parcel lockers in several buildings.
>
> **Policy:** a resident may open lockers only for parcels addressed to their flat. A manager may open any locker in their own building, and must record a reason.
>
> **Design:**
>
> - Residents sign in with passkeys, including on a shared lobby tablet. The tablet keeps the same session ID before and after login.
> - A gateway requires a valid session for every `/api/*` request.
> - `PATCH /api/me` saves every body field to the user's row, which includes `name`, `phone`, `flat_id`, and `role`.
> - `GET /api/parcels/{id}` returns any parcel in the user's building, including its `pickup_code`. The code opens the locker at its keypad.
> - `POST /api/parcels/{id}/open` checks login only. The app hides the button for other people's parcels.
> - The locker controller accepts `POST /unlock` from anyone on the building Wi-Fi because it is "internal."
>
> Find the ways this design breaks the policy. Which one would survive even a correct "own flat" check on the open route?

> [!check]- Answer & Why
>
| Gap | Effect | Fix |
| --- | --- | --- |
| Session ID kept across login | Someone who planted the ID gets the resident's session | Issue a new ID at login and kill the old one |
| Profile saves every field | A resident changes `flat_id` or makes themselves a manager | Allow only fields such as `name` and `phone`; validate them |
| Parcel read checks building only | Neighbors can read each other's pickup codes | Check the flat (or manager role and building); return the code only to those entitled to use it |
| Open route checks login only | A resident can open another flat's locker by sending its parcel ID | Check subject, action, parcel, and context on the server; require a reason from managers |
| Controller trusts the Wi-Fi | Anyone on it can unlock without using the API | Authenticate the server as a service, with a limited, revocable credential; refuse other callers |
>
> **The one that survives:** changing `flat_id`. After that write, the attacker appears to live in the victim's flat, so a correct "own flat" rule says yes. Protect the data that grants access as carefully as the action it grants.
>
> **Why the gateway and passkeys are not enough:** the gateway only asks whether there is a session, and Wi-Fi calls to the controller never pass through it. Passkeys protect sign-in, not what a signed-in request may do.
>
> **Final habit:** for each locker-opening path (app, keypad, controller), ask who decides, who enforces, and what goes around both.
