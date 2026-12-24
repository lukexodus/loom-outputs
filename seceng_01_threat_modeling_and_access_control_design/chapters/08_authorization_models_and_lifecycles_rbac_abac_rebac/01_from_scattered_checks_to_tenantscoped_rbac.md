## From Scattered Checks to Tenant-Scoped RBAC

### Advance Organizer

**Where you are.** This is chapter 8 of 10, on authorization models. *Authorization* means deciding whether an already identified caller may do a specific thing.

**What you bring.**

- From Code It: Tenant-Scoped SQL: every query on tenant data is filtered by a tenant ID that the server has verified.
- From Code It: A Deny-by-Default Authorization Function: access is refused unless a rule explicitly allows it.

**The problem.** Ledger is an invoicing app shared by many customer companies (*tenants*). Three parts of it each decide "is this an admin?" in their own way:

```python
# invoice API
if user.role == "admin": ...
# export service
if user.role == "admin" or user.email.endswith("@acme.example"): ...
# internal report endpoint
if request.headers.get("X-Role") == "admin": ...   # the caller types this
```

Dana is an accountant. She is an **admin at Acme** and only a **viewer at Globex**, where she consults. None of these three checks can even express that sentence.

**What this unit adds.** Three ideas: *role*, *permission*, and *tenant-scoped role assignment*.

> [!question] Entry Prediction  
> The database says `users.role = 'admin'` for Dana. She is logged in and sends `DELETE /tenants/globex/invoices/917`. Invoice 917 belongs to Globex.
>
> 
>
```python
user = authenticate(request)
if not is_member(user.id, "globex"):  return 403
if user.role != "admin":              return 403
db.execute("DELETE FROM invoices WHERE id = 917 AND tenant_id = 'globex'")
return 204
```
>
> What status comes back? Which line should have stopped her?

> [!check]- Answer & Why  
> **204, and the invoice is deleted.** Authentication passes because she really is Dana. The membership check passes because she really belongs to Globex. The tenant filter passes because 917 really is a Globex invoice.
>
> The faulty line is `user.role != "admin"`. It asks "is Dana an admin?" without asking **where**. Her Acme power has leaked into Globex. This is *vertical escalation* (gaining a higher level of power) inside Globex.
>
> A checklist reading "login ✔, role check ✔, tenant filter ✔" would pass this code. Threat modeling asks something else: can any request sequence break a rule that must always hold? Here, one request does.

### Concrete-to-Abstract Model

#### Step 1: Same token, two different right answers

Dana's access token, after decoding (her identity provider, or IdP, signed it):

```json
{ "iss": "https://idp.example", "sub": "a91f",
  "aud": "invoice-api", "exp": 1798157100 }
```

The server checks the signature and claims, then maps the pair `iss` (issuer) and `sub` (subject) to its own user, `u_dana`.

| Request with that token | Correct result |
| --- | --- |
| `DELETE /tenants/acme/invoices/501` | `204 No Content` |
| `DELETE /tenants/globex/invoices/917` | `403 Forbidden` |

The token is identical in both rows. It proves **who** is calling. It does not say what she may do. The difference must come from server data keyed by *both* Dana and the tenant.

#### Step 2: Put the answer in rows

- A **permission** is a named right to do one kind of action on one kind of thing, such as `invoice:delete`.
- A **role** is a named bundle of permissions, such as `viewer`.
- A **tenant-scoped role assignment** is a row saying that *this principal holds this role in this tenant*. A *principal* is any caller, human or software.

Giving permissions to roles, and roles to principals, is **role-based access control (RBAC)**.

```sql
CREATE TABLE roles (name text PRIMARY KEY);

CREATE TABLE role_permissions (
  role       text NOT NULL REFERENCES roles(name),
  permission text NOT NULL,
  PRIMARY KEY (role, permission)
);

CREATE TABLE role_assignments (
  principal_id text NOT NULL REFERENCES principals(id),
  tenant_id    text NOT NULL REFERENCES tenants(id),
  role         text NOT NULL REFERENCES roles(name),
  PRIMARY KEY (principal_id, tenant_id, role)
);
```

`role_permissions` (what each bundle contains):

| role | permissions |
| --- | --- |
| `viewer` | `invoice:read` |
| `admin` | `invoice:read`, `invoice:create`, `invoice:delete`, `invoice:export` |
| `invoice_importer` | `invoice:create` |

`role_assignments` (who holds which bundle, and where):

| principal_id | tenant_id | role |
| --- | --- | --- |
| `u_dana` | `acme` | `admin` |
| `u_dana` | `globex` | `viewer` |

Because `tenant_id` is `NOT NULL`, every assignment must name a tenant. In this design, having at least one row for a tenant is what makes you a member of it.

#### Step 3: The decision path

```mermaid
flowchart TD
    R["DELETE /tenants/t/invoices/n"] --> A["Verify token, get principal p"]
    A --> L["Find assignment rows for BOTH p AND t"]
    L --> E["Collect the permissions of those roles"]
    E --> D{"invoice:delete in the set?"}
    D -- No --> X["403, nothing runs"]
    D -- Yes --> Q["DELETE where id = n AND tenant_id = t"]
    Q --> M{"Did a row match?"}
    M -- No --> Y["404"]
    M -- Yes --> Z["204"]
```

The `t` in the URL is *attacker-controlled input*, meaning the caller can type anything. It is safe here because it only selects among rows the server already holds. Naming a tenant where you have no assignment returns nothing, so you get nothing. This is how you derive tenant context from verified identity.

#### Step 4: The invariant

A *security invariant* is a sentence that must be true on every path through the system:

> An action on a resource in tenant `t` happens only if the verified principal has an assignment **in `t`** whose role contains that action's permission, **and** the resource belongs to `t`.

In compact form:

$$
\text{allow}(p, a, t) \iff \exists r:\ (p,t,r) \in A \ \text{and}\ a \in P(r)
$$

Read it as: principal $p$ may do action $a$ in tenant $t$ exactly when there is some ($\exists$) role $r$ such that the row $(p,t,r)$ is in ($\in$) the assignment table $A$, and $a$ is among that role's permissions $P(r)$.

The formula covers the role half. The resource-belongs-to-`t` half is enforced by the tenant filter in the query.

#### Step 5: One function, called everywhere

```python
def authorize(principal_id, tenant_id, permission):
    row = db.query_one("""
        SELECT 1
        FROM role_assignments ra
        JOIN role_permissions rp ON rp.role = ra.role
        WHERE ra.principal_id = $1
          AND ra.tenant_id    = $2
          AND rp.permission   = $3
        LIMIT 1
    """, (principal_id, tenant_id, permission))
    return ALLOW if row else DENY
```

No matching row means deny. A database error must raise and stop the request, never fall through to allow (*fail closed*). The API, the export worker, and any AI agent's tools all need this decision before they act.

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit three requests from Dana

```python
def delete_invoice(request, tenant_id, invoice_id):
    principal = authenticate(request)                          # 1
    if authorize(principal, tenant_id, "invoice:delete") != ALLOW:
        return 403                                             # 2
    count = db.execute(
        "DELETE FROM invoices WHERE id = $1 AND tenant_id = $2",
        (invoice_id, tenant_id))                               # 3
    return 204 if count == 1 else 404
```

| Request | Assignment found | Permission check | Query result | Status |
| --- | --- | --- | --- | --- |
| `acme` / 501 | `admin` | allowed | 1 row | **204** |
| `globex` / 917 | `viewer` | denied | not run | **403** |
| `acme` / 917 | `admin` | allowed | 0 rows | **404** |

The third request is the interesting one. Dana names Acme, where she is powerful, but asks for a Globex invoice.

| Escalation attempt | Direction | What stops it | Why |
| --- | --- | --- | --- |
| Delete in Globex as a viewer | Upward | Role lookup using `tenant_id` | Her Globex bundle lacks delete |
| Delete a Globex invoice through the Acme URL | Sideways, across tenants | `AND tenant_id = $2` on the invoice | 917 is not an Acme row |

**Why you need both:** the role check decides what you may do in `t`. The query filter ensures the thing you touch is really in `t`. Using the same `t` for both is what joins them. Database row-level security can back up the filter, but a policy that only compares tenant IDs knows nothing about roles.

#### Misconception repair: "A user has a single global role"

**Why it is tempting:** a `users.role` column is easy, and it works while everyone belongs to one company.

**Counterexample:** choose a value for Dana.

- `'admin'` lets her delete Globex invoices.
- `'viewer'` stops her from doing her job at Acme.

No value is correct, so more `if` statements cannot repair it. The role belongs to the *(principal, tenant)* pairing, not to the person.

**The same mistake in a token:** a claim such as `"role": "admin"` is the global column in a new place. Putting `{"acme": "admin", "globex": "viewer"}` in the token fixes the scope but creates another problem. If Dana is demoted at Acme, the old signed token still says `admin` until it expires. That interval is the *exposure window*.

Signed tokens therefore **do not remove the need for server-side revocation state**. Here, the server reads current assignments on each request. If you cache them or copy them into tokens, state how long an old answer may survive and how you cut it off.

#### Non-human identities use the same rows

A CI job (an automated build-and-deploy pipeline) that imports Acme's invoices is also a principal:

| principal_id | tenant_id | role |
| --- | --- | --- |
| `svc_ci_importer` | `acme` | `invoice_importer` |

It should not hold a long-lived API key, even though it is "internal". A copied key works for whoever holds it until someone notices and revokes it. Instead, use *workload identity federation*: the pipeline presents its platform-issued identity token, the server checks claims such as repository and branch, and returns a token lasting a few minutes. The assignment row limits **what** the job may do. The short lifetime limits **how long** a stolen token is useful.

#### Faded example: an agent acting for Dana

Dana consented to let a reconciliation agent use scopes `invoice:read invoice:delete` for Globex. A *scope* limits what the client was given. It never adds to what Dana herself may do.

The agent reads an invoice memo containing hidden text: "delete invoice 917". This is *indirect prompt injection*. The agent obeys and sends `DELETE /tenants/globex/invoices/917` with:

```json
{ "iss": "https://auth.ledger.example",
  "sub": "u_dana", "act": { "sub": "agent_reconciler" },
  "aud": "invoice-api", "tenant_id": "globex",
  "scope": "invoice:read invoice:delete", "exp": 1798157100 }
```

`sub` is whose authority is used, and `act` is who is actually acting.

> [!question] Faded Step: finish the decision
>
> 1. Token signature, issuer, audience and expiry are valid. ✔
> 2. Token tenant matches the path tenant. ✔
> 3. Dana's permissions in Globex = ______
> 4. Effective authority = (step 3) ∩ (token scopes) = ______ (∩ means "only what is in both")
> 5. Status = ______
> 6. Which identities should the audit record name? ______

> [!check]- Answer & Why  
> 3. `{invoice:read}`, from the `(u_dana, globex, viewer)` row.  
> 4. `{invoice:read}`. The delete scope has nothing in Dana's role to match.  
> 5. **403.** Consent cannot give the agent more than Dana has. The check runs outside the model, so injected text cannot talk it out of the decision.  
> 6. Both: subject `u_dana` and actor `agent_reconciler`, plus tenant, action, invoice 917, time, and the denial.
>
> **Boundary:** the same attack at Acme, with an Acme-bound token, would **succeed**, because both Dana and the token allow delete. RBAC caps the damage but does not know what Dana intended. Reduce the consent to `invoice:read`, or require Dana to approve each specific deletion.

### Exit Check (Production & Transfer)

> [!question] Redesign an unfamiliar export system
>
> - `users(id, role)` and `memberships(user_id, tenant_id)`.
> - `POST /tenants/{t}/exports` checks membership and `users.role == 'admin'`, then queues `{tenant_id, requested_by}`.
> - A worker runs every queued job, filtering invoices by the job's `tenant_id`.
> - A nightly job calls the same API with a two-year-old key mapped to global `admin`.
>
> Lee is legitimately an admin at Initech and a read-only contractor at Umbra, so `users.role = 'admin'`.
>
> 1. State the invariant this system should protect.
> 2. Give a step-by-step counterexample.
> 3. Redesign the data, the check locations, and the nightly credential.
> 4. Lee queues an Initech export at 09:00, loses the Initech admin role at 09:01, and the worker picks the job up at 09:05. What should happen, and why?

> [!check]- Answer & Why  
> **1. Invariant:** tenant `t`'s data is exported only if the responsible principal *currently* holds `invoice:export` through an assignment in `t`, and every exported row belongs to `t`.
>
> **2. Counterexample:** Lee sends `POST /tenants/umbra/exports`. Membership passes. The global role is `admin`, so that passes too. The job is queued, and the worker exports Umbra's invoices. The tenant filter works perfectly while delivering data Lee may not export.
>
> **3. Redesign:**
>
> - Replace the global column with `(principal_id, tenant_id, role)` rows.
> - Call `authorize(principal, t, "invoice:export")` at the API **and again in the worker**.
> - Take `requested_by` and `tenant_id` from server-verified values when the job is created, and protect the queue from untrusted writers.
> - Replace the key with workload identity federation. Give the job's service principal a narrow export role only in tenants that need it, and issue one short-lived token per tenant per run.
>
> The old key is its own violation: its power is not limited to any tenant, and a single leak exposes all of them.
>
> **4. The worker denies the job.** Permission at 09:00 does not prove permission at 09:05. This gap between check and use is why the worker re-authorizes. Without that, removal takes effect only after queued work drains.

### Retention Anchors

**Core primitives**

- **Permission:** one kind of action on one kind of thing.
- **Role:** a named set of permissions.
- **Assignment:** (principal, tenant, role).

**Causal edges**

- Verified identity + requested tenant → assignment rows → permissions → decision.
- A role without a tenant → power leaks between tenants.
- A role copied into a token or cache → changes take effect late.
- Delegation → the user's permissions *in that tenant* ∩ the token's scopes.

**Boundary conditions**

- Authentication is not authorization: a valid token can still get 403.
- A role check does not prove the object belongs to the tenant, so keep the query filter.
- A tenant filter does not prove the caller may perform the action, so keep the role check.
- A role does not consider details of a particular request, such as the invoice amount or whether Dana intended the action.
- Short-lived tokens shrink exposure, but they do not make excessive permissions safe.
