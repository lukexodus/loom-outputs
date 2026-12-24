## Privilege Escalation: Sideways and Upward

### Advance Organizer

**Where you are.** Chapter 2 is about one gap: knowing *who* someone is does not tell you *what they may do*.

**What you already have.** In the last unit you stopped insecure direct object reference (IDOR) by adding an ownership predicate to the SQL, so the logged-in user, not the ID in the URL, limits which rows can be touched.

**The problem now.** A query can pick exactly the right row and your app can still be taken over. The caller may run an operation meant for someone more powerful, or change a column they should never control.

**Terms used in this unit**

| Term | Plain meaning |
| --- | --- |
| Privilege | What a principal is allowed to do |
| Privilege escalation | Gaining privilege the policy did not grant |
| Route | One method plus one path, such as `DELETE /api/admin/users/{id}` |
| Handler | The function the server runs for a route |
| `curl` | A command-line program that sends any HTTP request you type |

**The running example** is a multi-tenant helpdesk app with this `users` table:

| id | tenant_id | role | display_name |
| --- | --- | --- | --- |
| 40 | 7 (Acme) | admin | Ada |
| 41 | 7 (Acme) | member | Mia |
| 42 | 7 (Acme) | member | Raj |
| 90 | 9 (Globex) | member | Gil |

**Attacker capability:** Mia has her own valid login and can send any request she likes. She has stolen nothing. Assume your CSRF defenses are working; they do not matter here, because Mia is sending her own requests on purpose.

> [!question] Entry Prediction  
> Mia's profile page has one text box, "Display name". It has no role field. The server runs this handler:
>
> 
>
```python
def patch_me(session_id, body):
    user_id = sessions.get(session_id)    # session ID -> user ID
    if user_id is None:
        return 401
    user = db.load_user(user_id)          # all columns, as a dictionary
    for field, value in body.items():
        user[field] = value
    db.save_user(user)                    # writes every column back
    return 200
```
>
> Using `curl`, Mia sends `{"display_name": "Mia R.", "role": "admin"}`. What happens to her row?
>
> - A. The request fails, because the page has no role field.
> - B. The name changes, but the role stays `member`.
> - C. The name changes, and Mia becomes an admin.
>
> Commit to one answer and name the line of code that decides it.

> [!check]- Answer & Why  
> **C.** The deciding line is `user[field] = value`. The loop takes its field names from the request body, and Mia writes the request body.
>
> - **A is wrong** because the server never sees the page. It sees only the request.
> - **B is wrong** because nothing in the handler treats `role` differently from `display_name`.

---

### Concrete-to-Abstract Model

#### Case 1: one extra field

The request:

```http
PATCH /api/me HTTP/1.1
Host: help.example.com
Cookie: sid=s_mia
Content-Type: application/json

{"display_name": "Mia R.", "role": "admin"}
```

The response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 41, "tenant_id": 7, "role": "admin", "display_name": "Mia R."}
```

What the database runs, with the parameters filled in so you can read it:

```sql
UPDATE users
SET tenant_id = 7, role = 'admin', display_name = 'Mia R.'
WHERE id = 41;
```

Look at what did **not** go wrong:

- Mia was correctly authenticated.
- `WHERE id = 41` limits the write to her own row, so there is no IDOR.
- The query can be fully parameterized, so there is no SQL injection.

The flaw is that the caller chose **which columns** to write. This is **mass assignment**: copying fields from a request into a stored record in bulk, without deciding which fields this caller may set. In 2012, a researcher used a flaw of this kind to give himself access to a project on GitHub that he had no right to change.

#### Case 2: a direct call to an admin route

Start again with Mia as a `member`. The app shows a "Delete user" button only to admins. Here is the handler behind that button:

```python
def delete_user(session_id, target_id):
    user_id = sessions.get(session_id)
    if user_id is None:          # "Are you logged in?" and nothing else
        return 401
    db.execute("DELETE FROM users WHERE id = ?", (target_id,))
    return 204                   # success, nothing to send back
```

Mia never sees the button. She types the request herself:

```http
DELETE /api/admin/users/42 HTTP/1.1
Host: help.example.com
Cookie: sid=s_mia
```

```http
HTTP/1.1 204 No Content
```

Raj is gone. The handler checked authentication and then acted as though that settled authorization.

The missing control is **function-level authorization**: a server-side check of whether this principal may perform this *operation* at all. It is a different question from object-level authorization.

| Check | Question it answers |
| --- | --- |
| Function-level | May Mia delete users **at all**? |
| Object-level | May this caller act on **user 42**? |

#### Which direction did the attacker move?

- **Horizontal escalation** is sideways. You reach data or actions belonging to another principal or tenant, often one with the same rank as you.
- **Vertical escalation** is upward. You gain a power reserved for a higher level of privilege.

The direction describes **what was gained**. Mass assignment and a missing route check describe **how**.

| Hole | Example | Direction |
| --- | --- | --- |
| Missing object check (IDOR) | Mia reads Raj's private ticket | Horizontal |
| Missing function check | Mia deletes a user | Vertical |
| Mass assignment of `role` | Mia sets `"role": "admin"` | Vertical |
| Mass assignment of `tenant_id` | Mia sets `"tenant_id": 9` and enters Globex | Horizontal |

The two directions can chain. If Mia could change *Ada's* password (sideways, to another account), she could then log in as an admin (upward).

#### The structure

```mermaid
flowchart TD
    subgraph CLIENT["Caller's computer: untrusted"]
        BTN["Button in the web page"]
        CURL["curl or a script"]
    end
    BTN --> REQ["HTTP request: method, path, headers, body"]
    CURL --> REQ
    REQ -->|crosses the trust boundary| AUTHN{"1. Does the session ID<br/>map to a user?"}
    AUTHN -->|no| E401["401: not logged in"]
    AUTHN -->|yes| FUNC{"2. May this user's stored role<br/>call this route?"}
    FUNC -->|no| E403["403: not allowed"]
    FUNC -->|yes| FIELD{"3. Is every body field and value<br/>writable through this route?"}
    FIELD -->|no| E400["400: refused"]
    FIELD -->|yes| OBJ{"4. Is the target row<br/>within this user's reach?"}
    OBJ -->|no| E404["404: not found"]
    OBJ -->|yes| DB["Change the database"]
```

Question 1 is authentication. Questions 2 to 4 are authorization, and passing one says nothing about the others.

#### The invariants

A threat model here is not a list of boxes such as "admin pages require login". Mia *was* logged in, so that box would be ticked while Raj was being deleted. Instead, state what must always be true and look for a request that makes it false.

| Security invariant (on every path) | Violation trace | Control |
| --- | --- | --- |
| Only admins of a tenant can delete its users | Mia sends `DELETE /api/admin/users/42` | Route check plus tenant predicate |
| A member cannot change their own role or tenant | Mia adds `"role": "admin"` to a `PATCH` | Field allowlist |

In compact form, where $\land$ means "and", and $F_{body} \subseteq F_{writable}$ means "every field in the body is also in the writable set":

$$
\text{allow} = \text{authenticated} \land \text{route permitted} \land (F_{body} \subseteq F_{writable}) \land \text{row in reach}
$$

For routes with no body or no target row, that part has nothing to check. Allowed *values* also need checking, as you will see in the faded step.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: a field allowlist

A **field allowlist** is a set of the field names a caller may write. Any name outside it is refused.

```python
SELF_WRITABLE = {"display_name", "time_zone"}              # step 2

def patch_me(session_id, body):
    user_id = sessions.get(session_id)                     # step 1
    if user_id is None:
        return 401

    for field in body:                                     # step 3
        if field not in SELF_WRITABLE:
            return 400

    if "display_name" in body:                             # step 4
        db.execute("UPDATE users SET display_name = ? WHERE id = ?",
                   (body["display_name"], user_id))
    if "time_zone" in body:
        db.execute("UPDATE users SET time_zone = ? WHERE id = ?",
                   (body["time_zone"], user_id))
    return 200
```

| Step | What you do | Why it matters |
| --- | --- | --- |
| 1 | Take the user ID from the session | It is a server-verified fact. An ID in the body would only be a claim. |
| 2 | List what **may** be written | Deny by default: a column added next month stays protected until someone adds it here. |
| 3 | Check all fields **before** writing any | A refused request leaves no half-finished change behind. |
| 4 | Name each column in your own SQL | Request text never becomes part of the query's structure. |

**Why not block `role` and `tenant_id` instead?** A blocklist is only as good as your memory. Add an `is_billing_owner` column later and it is writable at once.

Silently ignoring unknown fields would also protect the row. Returning 400 is the choice here because it makes the attempt visible.

#### Worked Example 2: a route check

```python
def delete_user(session_id, target_id):
    user_id = sessions.get(session_id)                     # step 1
    if user_id is None:
        return 401

    me = db.query_one(                                     # step 2
        "SELECT tenant_id, role FROM users WHERE id = ?", (user_id,))
    if me is None or me["role"] not in {"admin"}:          # step 3
        return 403

    changed = db.execute(                                  # step 4
        "DELETE FROM users WHERE id = ? AND tenant_id = ?",
        (target_id, me["tenant_id"]))
    if changed == 0:
        return 404
    return 204
```

| Step | Why it matters |
| --- | --- |
| 1 | Establishes who is calling. |
| 2 | Reads role and tenant from the server's own data. Demoting an admin takes effect on their next request. |
| 3 | Names the roles that are allowed. Any other role, including ones invented later, is refused. |
| 4 | Stops **Acme's** admin from deleting **Globex's** Gil. Being an admin is not being an admin everywhere. |

Re-run Mia's trace: her stored role is `member`, so step 3 returns 403 and Raj survives.

#### Faded step: an admin edits a user

The route is `PATCH /api/admin/users/{id}`. The policy says an admin may change the display name and role of users in their own tenant. The only roles an admin may assign are `member` and `admin`. A third role, `platform_staff`, has power over all tenants.

> [!question] Fill the five blanks
>
> 
>
```python
ADMIN_WRITABLE   = ______                                   # (1)
ASSIGNABLE_ROLES = ______                                   # (2)

def admin_patch_user(session_id, target_id, body):
    user_id = sessions.get(session_id)
    if user_id is None:
        return 401
    me = db.query_one(
        "SELECT tenant_id, role FROM users WHERE id = ?", (user_id,))
    if ______:                                              # (3)
        return 403
    for field in body:
        if field not in ADMIN_WRITABLE:
            return 400
    if "role" in body and ______:                           # (4)
        return 400
    target = db.query_one(
        "SELECT id FROM users WHERE id = ? AND ______",     # (5)
        (target_id, me["tenant_id"]))
    if target is None:
        return 404
    if "display_name" in body:
        db.execute("UPDATE users SET display_name = ? WHERE id = ?",
                   (body["display_name"], target_id))
    if "role" in body:
        db.execute("UPDATE users SET role = ? WHERE id = ?",
                   (body["role"], target_id))
    return 200
```

> [!check]- Answer & Why
>
> 1. `{"display_name", "role"}`. `tenant_id` is left out, so no one can be moved between tenants here.
> 2. `{"member", "admin"}`.
> 3. `me is None or me["role"] not in {"admin"}`. This is the function-level check.
> 4. `body["role"] not in ASSIGNABLE_ROLES`. Allowing the *field* is not allowing every *value*. Without this line, Ada could make herself `platform_staff`, which is vertical escalation by an admin.
> 5. `tenant_id = ?`. Without it, Ada could promote Globex's Gil, which crosses the tenant boundary.
>
> The same field, `role`, is forbidden on `/api/me` and allowed here. An allowlist belongs to a particular **route and caller**, not to the table.

#### Misconception repair: "We hid the admin button, so the admin endpoint is secure"

**Why it feels right:** you log in as a member, see no button, and find no way to delete anyone.

**Why it is false:** look again at the diagram. The button sits on the caller's side of the trust boundary. It is one convenient way to *build* a request, and `curl` is another. The server receives an HTTP request either way. The route's path can be learned from the page's code, from watching an admin's traffic, or by guessing.

In threat-model terms, hiding the button maps to **no** invariant about what the server does. Counting it as a control is false assurance.

The same reasoning applies to:

- A greyed-out or hidden form field. The caller can still send it.
- A hard-to-guess path such as `/api/admin-x7f9`. A secret name is not a permission check.
- A page that redirects non-admins. The redirect guards the page, not the route that changes data.

Keep hiding the button, because it makes the interface clearer. Just give it no security credit.

#### Programs are principals too

"Only our own program calls that route" is the hidden button again. A **service account** is an account that belongs to a program instead of a person. One example is an automated build job that tests and releases your code, often called a CI (continuous integration) job.

Suppose that job logs in with role `ci_bot` and someone extracts its credential. In Worked Example 2, `ci_bot` is not in `{"admin"}`, so deleting users returns 403. Had someone given the job the `admin` role "to make it work", the thief would now have every admin power. Give each program its own account and only the routes it needs (least privilege).

The same goes for an AI agent sending requests for Mia: a request does not earn extra privilege because software composed it.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Our export route is safe. Users must log in, and the web page shows the Export button only to admins."
>
> In two or three sentences, explain why this is wrong and what must change.

> [!check]- Answer & Why  
> Login proves identity, not permission, so any member passes it. The button runs on the caller's computer, and a member can send the export request without it. The export handler itself must check the caller's stored role and limit the exported rows to the caller's tenant.
>
> A strong answer names **both** errors: treating authentication as authorization, and treating the interface as a control.

> [!question] 2. Apply it to a new design  
> A project tracker has a `projects` table with these columns: `id`, `tenant_id`, `owner_id`, `name`, `description`, `storage_limit_gb`. Storage limits are meant to be set only by billing staff.
>
> - `PATCH /api/projects/{id}` correctly confirms that the caller owns the project and that it is in their tenant. It then copies **every** body field into the row. Owners are meant to edit only the name and description.
> - `POST /api/projects/{id}/purge` permanently deletes a project and checks only that the caller is logged in. It should be callable by the tenant's admins and by a nightly cleanup program. Each tenant has its own cleanup account with role `cleanup_bot`.
>
> (a) Give two harmful `PATCH` bodies and the direction of each.  
> (b) Explain why the ownership check does not stop them.  
> (c) Write the field allowlist and the route check.

> [!check]- Answer & Why  
> **(a)**
>
> - `{"storage_limit_gb": 100000}` is **vertical**: the owner uses a power reserved for billing staff.
> - `{"tenant_id": 9}` is **horizontal**: the caller pushes a row across the tenant boundary into another tenant's data.
>
> Setting `owner_id` is also an unauthorized write, because it hands the project to someone the caller was never allowed to assign.
>
> **(b)** The check asks whether the caller may act on this **row**. They may. It never asks which **columns** they may change.
>
> **(c)**
>
> 
>
```python
PROJECT_WRITABLE = {"name", "description"}

# in the PATCH handler, before any write
for field in body:
    if field not in PROJECT_WRITABLE:
        return 400

# in the purge handler, after the session lookup
me = db.query_one(
    "SELECT tenant_id, role FROM users WHERE id = ?", (user_id,))
if me is None or me["role"] not in {"admin", "cleanup_bot"}:
    return 403
changed = db.execute(
    "DELETE FROM projects WHERE id = ? AND tenant_id = ?",
    (project_id, me["tenant_id"]))
if changed == 0:
    return 404
return 204
```
>
> `cleanup_bot` appears in this route's set because it needs this operation. That gives it no right to delete users or change roles. The tenant predicate keeps both admins and the program inside their own tenant.

---

### Retention Anchors

**Core primitives**

- **Horizontal escalation:** sideways, into another principal's or tenant's data or actions.
- **Vertical escalation:** upward, into powers reserved for a higher level.
- **Function-level authorization:** may this principal perform this operation at all?
- **Mass assignment:** the request chooses which stored fields get written.

**Causal edges**

- Only a login check on a privileged route → any logged-in caller can use it.
- Body fields copied in bulk → the caller controls every column the code will save.
- Interface hides a control → honest users do not click it, but the route accepts the same requests as before.

**Boundary conditions**

- A route check does not replace the tenant or ownership predicate.
- An ownership predicate does not limit which fields are written.
- A field allowlist does not limit values. Check sensitive values separately.
- Creation routes (`POST`) can have mass assignment too, not only `PATCH`.
- Fields nested inside other fields need their own allowlist.
- Each method on a path is its own route. Protecting `GET` does not protect `DELETE`.
- An invariant holds only if **every** route that can break it has the check. Imports and older API versions count.

**Names you may meet:** OWASP, a nonprofit that publishes widely used security guidance, lists these in its 2023 API Security Top 10 as *Broken Function Level Authorization*, and covers mass assignment under *Broken Object Property Level Authorization*.

**Next:** you have written checks inside individual handlers. The next unit, *Where the Check Lives*, asks where checks should go so that a new route is not left without one.
