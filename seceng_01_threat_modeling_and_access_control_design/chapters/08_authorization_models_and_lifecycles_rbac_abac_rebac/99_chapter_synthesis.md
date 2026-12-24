## Chapter 8 Synthesis: Authorization Models and Lifecycles: RBAC, ABAC, ReBAC

Every unit in this chapter serves one question: **may this caller do this action on this object, in this tenant, right now?** RBAC, ABAC and ReBAC supply different kinds of facts for the answer. Administration, lifecycles and freshness determine whether those facts can be trusted.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    ID["Verified identity<br/>(authentication only)"] --> MEM{"Active member of<br/>the requested tenant?"}
    IDP["IdP disables a user"] -->|"app must receive and apply it"| LIFE["Membership lifecycle<br/>Invited, Active, Suspended, Removed"]
    LIFE -->|"sets current state"| MEM
    MEM -->|"no"| DENY["Deny"]
    MEM -->|"yes"| POL{"Does every part<br/>of the rule hold?"}

    ADMIN["Permission to write facts<br/>grant rule, separation of duties"] -->|"controls"| RBAC
    ADMIN -->|"controls"| REBAC
    WRITER["Trusted attribute writers"] -->|"control"| ABAC

    RBAC["RBAC<br/>role assigned in this tenant"] -->|"permissions"| POL
    ABAC["ABAC<br/>subject, resource, context"] -->|"conditions"| POL
    REBAC["ReBAC<br/>same-tenant tuples"] -->|"path to the object"| POL

    DEL["Agent or delegated token"] -->|"intersect limits, never add"| POL
    STALE["Cache, token copy, replica lag"] -->|"can feed old facts"| POL
    FRESH["Freshness requirement<br/>consistency token"] -->|"rejects data that is too old"| POL

    POL -->|"no, missing, or too old"| DENY
    POL -->|"yes"| ALLOW["Allow this action<br/>on this tenant's object"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or rely on A when... | Use or rely on B when... | Failure if you confuse them |
| --- | --- | --- | --- |
| **A: Authentication / B: Authorization** | You need to know *who* is calling | You need to know *what* they may do | Any valid token gets access |
| **A: RBAC / B: ABAC** | The answer depends on a job | The answer depends on a current fact (amount, device, status) | Role explosion, such as `approver-under-10k-weekdays` |
| **A: RBAC / B: ReBAC** | A permission applies across a tenant | Access depends on a link to *this* object | A role opens every document when only one was shared |
| **A: ABAC / B: ReBAC** | You test values: `status == "open"` | You follow links: user → group → folder → document | Copied attributes drift from the real relationships |
| **A: Role check / B: Tenant query filter** | Checking the caller may perform the action | Checking the object belongs to the tenant | You need **both**; either one alone leaves a gap |
| **A: Short token lifetime / B: Revocation** | Limiting how long a token is usable | Stopping authority because something changed | Removed users keep access until expiry |
| **A: Shorter cache time / B: Consistency token** | Shrinking the general stale window | Ensuring newer content is judged by new enough permissions | New content leaks inside the "short" window |
| **A: IdP disable / B: App deprovisioning** | Blocking new sign-ins through that IdP | Stopping your sessions, tokens, jobs and grants | Offboarding looks complete but access survives |
| **A: Suspended / B: Removed** | The pause may be reversed | The membership has ended for good | Old grants come back unexpectedly |
| **A: Delegation / B: Service acting as itself** | Work is done for a user, limited by that user | A job has its own narrow, owned authority | Confused deputy: a user borrows the service's power |
| **A: Grant-authority rule / B: Separation of duties** | Limiting what one caller can hand out or change | Requiring different *people* for a sensitive change | One person, or their agent, approves their own change |

### Interleaved Practice Set

Try each problem before opening its answer. For each one, ask what facts the decision uses, who can change them, and how old they can be.

> [!question] Problem 1: The folder check  
> A route verifies Ken's token and then calls this function. (Groups are left out to keep it short.)
>
> 
>
```python
def has_viewer(obj, user, tenant):
    for t in db.tuples(object=obj, relation="viewer", tenant=tenant):
        if t.subject == user:
            return True
    for parent in db.parents(obj):
        if has_viewer(parent, user, tenant):
            return True
    return False
```
>
> 1. Find two defects in the search.
> 2. Ken was suspended yesterday, but his viewer tuple on a parent folder still exists. What happens?

> [!check]- Answer & Why  
> **Defect 1:** `db.parents(obj)` has no tenant filter. It can follow another tenant's parent link, for example when object IDs repeat across tenants. Filtering only the viewer tuples is not enough, because *every* fact on the path must belong to the request's tenant.
>
> **Defect 2:** Nothing records visited objects. A parent loop recurses until the program fails.
>
> **Ken:** The function returns `True`. His token shows who he is, and the tuple shows an old relationship. Neither shows that he is still an active member.
>
> 
>
```python
def has_viewer(obj, user, tenant, seen):
    if obj in seen:
        return False
    seen.add(obj)
    for t in db.tuples(object=obj, relation="viewer", tenant=tenant):
        if t.subject == user:
            return True
    return any(has_viewer(p, user, tenant, seen)
               for p in db.parents(obj, tenant=tenant))

def can_view(doc, user, tenant):
    if not is_active_member(user, tenant):  # live check
        return False
    return has_viewer(doc, user, tenant, set())
```
>
> **Tests to add:** a cross-tenant parent link with a reused ID, a parent loop, and a suspended user with a surviving tuple. All three should be denied. Also test that a rightful viewer gets in.

> [!question] Problem 2: Twenty seconds  
> Allow decisions are cached for 5 minutes.
>
> - 10:00:00: Ana removes Ben's access to the `Salaries` document.
> - 10:00:10: Ana adds next year's raises.
> - 10:00:20: Ben opens the document.
>
> A teammate says, "Cut the cache to 30 seconds." Does that solve it? What would you do?

> [!check]- Answer & Why  
> **No.** Ben reads only 20 seconds after removal, so a cached allow can still be valid. This is a **new-enemy leak**: old permissions are applied to newer content.
>
> **Fix:** When the new content is saved, store a consistency token with it. To read that version, require a decision based on permission data at least that new. An older cached allow does not qualify. If sufficiently fresh data is unavailable, **refuse**.
>
> **Limit of the fix:** It protects the newer content. It does not by itself stop a stale read of the *old* version, and it cannot recall a copy Ben already downloaded.

> [!question] Problem 3: The helpful team lead  
> Rosa holds `ticket:read`, `ticket:reply` and `group:edit_members`. Members of the `finance` group receive `invoice:refund`. The add-member endpoint checks only `group:edit_members`.
>
> Rosa's AI assistant has a token with scopes `ticket:read` and `group:edit_members`.
>
> 1. Can the assistant add Rosa to `finance`?
> 2. What rule should stop this?
> 3. Would asking Rosa to click "Approve" count as separation of duties?

> [!check]- Answer & Why
>
> 1. **Yes, with the current endpoint.** `group:edit_members` is both held by Rosa and included in the token's scopes. Adding her to `finance` then gives *Rosa* `invoice:refund`. The assistant may still lack the refund scope, but Rosa has gained new authority.
> 2. **The grant-authority rule.** Adding someone to `finance` hands out `invoice:refund`. The caller must hold everything being handed out and have authority over the target group. Neither Rosa nor her assistant holds `invoice:refund`, so deny. First confirm that the group and the new member belong to the tenant, because an empty result set can pass a subset test by accident.
> 3. **No.** It is still one person. A sensitive change needs a second, authorized *person*.
>
> Intersection stops the assistant from exceeding Rosa's authority. It does not stop either of them from using a flawed administration action to *enlarge* it.

> [!question] Problem 4: Friday offboarding  
> At 17:00, Jun is disabled in the company IdP. Your app has **not** processed that change. What can still succeed?
>
> 1. A new sign-in through that IdP.
> 2. Jun's existing 12-hour session.
> 3. Jun's 90-day API token, which checks your app's membership table on every request.
> 4. A nightly export Jun set up under a service account.
> 5. Opening a spreadsheet Jun downloaded last week.

> [!check]- Answer & Why
>
| Path | Still succeeds? | For how long | What closes it |
| --- | --- | --- | --- |
| New IdP sign-in | No | Blocked at the IdP | Already closed |
| Existing session | Yes | Until the session expires | Apply the change; revoke the session or check membership on use |
| API token | **Yes** | Until expiry, up to 90 days | Update membership to Suspended or Removed, and revoke the token |
| Service-account export | Yes | Potentially forever | Assign a new owner or disable it; rotate any secret Jun could copy |
| Downloaded file | Yes | Indefinitely | Your app cannot recall it |
>
> The trap is path 3. A live check is only as current as the data it reads. Your table still says Jun is Active.

### Novel Transfer Challenge

> [!question] The vaccine warehouse  
> A warehouse stores vaccines for several client companies. Each client is a separate tenant. A robot releases pallets for shipment when staff ask it to.
>
> A release should happen only if:
>
> - the staff member is a dispatcher for that client,
> - they are assigned to the loading zone holding the pallet,
> - a recent temperature reading is in range, and
> - the batch has not been recalled.
>
> The current design has these features:
>
> - The robot uses a permanent key that can release any pallet.
> - Dispatchers can edit temperature readings to correct mistakes.
> - Approval creates a signed 30-minute release ticket. The robot checks only the ticket.
>
> At 01:50, a ticket is issued. At 02:00, the batch is recalled. At 02:05, the robot acts.
>
> 1. **Choose:** Which model fits each condition?
> 2. **Attack:** Describe the weakness in each of the three design features.
> 3. **Build:** What must be checked at 02:05?
> 4. **Bound:** A freezer fails at night and pallets must be moved urgently. What emergency access would you allow?
> 5. **Test:** Name one allow test and three deny tests.

> [!check]- Answer & Why  
> **1. Choose**
>
| Condition | Model |
| --- | --- |
| Dispatcher for this client | RBAC, scoped to the tenant |
| Assigned to the zone holding the pallet | ReBAC: worker → zone → pallet |
| Recent temperature in range | ABAC, using a trusted sensor source |
| Batch not recalled | ABAC, using a current recall status |
>
> All four must hold, along with active membership and the pallet belonging to that client. A search that only asks whether *any* path allows access would be wrong.
>
> **2. Attack**
>
> - **Permanent, broad key:** The robot can act as a confused deputy. A stolen key opens every client's stock. Give the robot its own identity with short-lived, narrow credentials. Intersect its limits with the requesting worker's authority and the task's scope.
> - **Editable readings:** Writing a fact the policy reads is effectively a permission. A dispatcher can turn an unsafe pallet into an "approved" one. Only the sensor system should write readings. Record corrections separately, with the author visible and approval by a second person.
> - **Ticket as proof:** A valid signature does not make the facts current. The 01:50 ticket knows nothing about the 02:00 recall.
>
> **3. Build**
>
> At 02:05, check again at the point of action: membership, role, tenant ownership, zone assignment, temperature age and value, recall status, and delegation limits. The recall causes a denial. If recall status or a fresh reading is unavailable, deny.
>
> **4. Bound**
>
> Allow only *moving the affected pallets to backup cold storage*, not shipping them. The access should be approved by a second person, time-limited, revocable, logged and alerted. It must not let its holder create roles, keys or assignments that last after it ends. It needs its own narrow rule, since a failing freezer may put temperatures out of range.
>
> **5. Test**
>
> - **Allow:** An active, assigned dispatcher releases their client's safe, unrecalled pallet.
> - **Deny:** The same request after a recall, even with an unexpired ticket.
> - **Deny:** A dispatcher for Client A requests Client B's pallet.
> - **Deny:** The temperature reading is missing or too old.
>
> Test these through both the staff request and the robot's execution path. A database tenant backstop may catch a missing filter, but it will not catch a missing recall rule.

**Carry forward:** After any change, ask: *what can still succeed, by which path, and for how long?*
