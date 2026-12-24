## Unaided: Choose, Build, and Attack an Authorization Layer

### Advance Organizer

**Goal.** Start from a product's rules written in plain words. End with a justified authorization design, working code with a database safety net, a set of tests, and an honest search for ways to gain access one should not have.

**When this applies.** Use it when different people or programs should get different access to different things, especially when several customers (**tenants**) share one system.

**What you already have (one-line refreshers):**

- **Attribute conditions (ABAC, attribute-based access control):** a decision can depend on facts about the subject, the object, or the request, such as "is this document restricted?"
- **Relationship checks (ReBAC, relationship-based access control):** a decision can follow stored links, such as "Ana edits this folder, and the folder contains this document."
- **Stale permissions:** a check that uses old permission data can let a removed person see new content.
- **Membership lifecycles:** memberships and grants move between states such as invited, active, and removed, and only an active one should count.

**Three new ideas in this unit:**

1. **Model selection by rule shape:** pick the model from what each rule actually depends on.
2. **Layered enforcement:** several checks in a row, each answering a different question.
3. **Permission test matrix:** a table of who tries what, on which object, and the expected answer.

---

> [!question] Entry Prediction  
> Ben is an administrator at the company **Globex**. He sends this request about a document that belongs to another company, **Acme**:
>
> 
>
```http
POST /tenants/acme/documents/d7/share HTTP/1.1
Host: api.harbordocs.example
Authorization: Bearer <Ben's token>
Content-Type: application/json

{"user": "user:mallory", "relation": "owner"}
```
>
> His token, decoded:
>
> 
>
```json
{"iss": "https://auth.harbordocs.example", "sub": "user:ben",
 "aud": "https://api.harbordocs.example", "tenant": "globex",
 "role": "admin", "exp": 1798185900}
```
>
> The handler:
>
> 
>
```python
claims = verify(token)   # signature, issuer, audience, expiry all pass
db.execute("SELECT set_config('app.tenant_id', %s, true)", ("acme",))  # from the URL
if claims["role"] in ("admin", "editor"):
    db.add_tuple("acme", "doc:d7", body["relation"], body["user"])
```
>
> The database has **row-level security** (RLS: the database itself hides rows belonging to other tenants). What happens?

> [!check]- Answer & Why  
> **Mallory becomes owner of Acme's document.**
>
> - The token check proves **who** Ben is. It says nothing about what he may do here. Authentication does not imply authorization.
> - `"admin"` means admin **of Globex**. The handler never compares that tenant with `acme`.
> - Nothing asks whether Ben has any relationship to `d7`, or whether anyone may hand out `owner` this way.
> - RLS does **not** save you. The code told the database "this request is for `acme`," so writing an `acme` row is allowed. RLS enforces the tenant context you give it. It does not check that the caller belongs there.

---

### Conceptual Why + Worked Example

The product is **Harbor Docs**, a multi-tenant document workspace. Customers log in through their own **identity provider** (IdP: the outside service that checks their passwords or passkeys).

| # | Product rule |
| --- | --- |
| R1 | Workspace admins and billing admins may read invoices. Admins may manage members. |
| R2 | A person may read or edit a document if it, or a folder above it, was shared with them. |
| R3 | A **restricted** document may be exported only after a recent phishing-resistant login. |
| R4 | A summarizer AI agent may read on a user's behalf, and nothing else. |
| R5 | Acme's build pipeline may import documents into the handbook folder, and nothing else. |
| Wall | Nothing ever crosses tenants. |

The procedure has six steps: **trace, bound, choose, build, test, attack**.

#### Step 1: Trace the real requests and credentials

*Why first:* you cannot protect a path you have not seen. There are three kinds of caller here, and two are not people. A **non-human identity** is an account used by software.

**Caller A: Ana, a person.** Her browser holds only a session cookie. A backend-for-frontend (a small server that keeps tokens out of the browser) logs her in using the authorization code flow with **PKCE** (the code verifier and code challenge pair). Our authorization server sends her to Acme's IdP, then issues our own API token:

```json
{"iss": "https://auth.harbordocs.example", "sub": "user:ana",
 "aud": "https://api.harbordocs.example", "tenant": "acme",
 "scope": "docs:read docs:write docs:share docs:export",
 "acr": "phr", "auth_time": 1798185500, "exp": 1798185900}
```

`acr` is the login strength. Here `phr` is the label our server uses for "phishing-resistant." `auth_time` is when that login happened.

The IdP's **ID token** (its statement about the login) is checked by our authorization server and never accepted by the API. Ana is identified by the pair (IdP issuer, IdP subject), and Acme logins are accepted only from Acme's IdP.

**Caller B: the summarizer agent.** Ana first sees a consent screen:

```text
Summarizer wants to act for you in the Acme workspace:
  • Read documents you can read        (docs:read)
  • Keep access while you are away     (offline_access)
```

The **blast radius** of this grant (everything that could be harmed if the agent is hijacked) is every Acme document Ana can read, for as long as the grant lives. So the grant covers one tenant, is read-only, and can be revoked. An organization-wide admin consent would widen it to every user, so this agent is not offered one.

The agent then performs a **token exchange**: it trades Ana's grant token for a narrower one that names both parties. (Line breaks added for reading.)

```http
POST /oauth/token HTTP/1.1
Host: auth.harbordocs.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<Ana's grant to the agent>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<agent's platform-issued identity token>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&audience=https://api.harbordocs.example
&scope=docs:read
```

```json
{"sub": "user:ana", "act": {"sub": "agent:summarizer"}, "tenant": "acme",
 "scope": "docs:read", "gid": "grant-88",
 "aud": "https://api.harbordocs.example", "exp": 1798185900}
```

`act` says who is actually acting. `gid` is our own claim naming the stored grant, so revoking the grant can take effect before the token expires.

**Caller C: the build pipeline.** A CI (continuous integration) pipeline runs automated jobs. It presents its own pipeline-issued identity token:

```json
{"iss": "https://ci.example", "sub": "repo:acme/handbook:ref:refs/heads/main",
 "aud": "https://auth.harbordocs.example", "exp": 1798185900}
```

Our trust policy matches that issuer, audience, and subject **exactly**, then issues a 5-minute token for `svc:ci-importer` with scope `docs:import`. No API key is stored anywhere. A long-lived key would keep working after being copied out of a log or a laptop, for an internal service just as for an external one.

#### Step 2: Draw the boundaries and state what must never happen

```mermaid
flowchart LR
  subgraph OUT["Outside our control"]
    B["Ana's browser"]
    IDP["Acme's identity provider"]
    AG["Summarizer agent"]
    CI["Acme's CI pipeline"]
  end
  subgraph OURS["Our services"]
    BFF["Backend-for-frontend"]
    AS["Authorization server"]
    API["Documents API with central check"]
    Q["Job queue"]
    W["Export worker"]
  end
  DB[("PostgreSQL with row-level security")]
  B -->|session cookie| BFF
  BFF -->|code flow with PKCE| AS
  AS -->|federated login| IDP
  BFF -->|user token| API
  AG -->|token exchange| AS
  AG -->|delegated token| API
  CI -->|pipeline identity token| AS
  CI -->|5-minute service token| API
  API --> DB
  API --> Q
  Q --> W
  W --> DB
```

A **trust boundary** is any arrow where data passes from something you control less to something you control more. Every arrow leaving the "Outside" box is one.

*Why invariants and not a checklist:* a checklist asks "do we use TLS and tokens?" The Globex request passes that test and still breaks the system. A threat model asks, "Can any sequence of allowed requests make this statement false?"

| Invariant (must always hold) | Violation trace to try | Control | Residual risk |
| --- | --- | --- | --- |
| I1: No data crosses tenants | Globex token, `/tenants/acme/...` URL | Tenant match, membership, RLS | A database role that bypasses RLS |
| I2: A delegate never exceeds its user or its ceiling | Agent calls share | Intersection of authority | Injected text misuses what the agent may read |
| I3: Nobody raises their own access | Editor obtains owner | Grant-authority rules | A new endpoint that writes permission data |
| I4: Restricted export needs strong, recent login | Password session calls export | Attribute condition | A viewer can still copy text by hand |

**Assumption ledger:** the IdP correctly authenticates its own users, our signing key stays private, and the application's database role cannot bypass RLS.

#### Step 3: Choose a model from each rule's shape

**Model selection by rule shape** means asking one question per rule: *what facts would I need to answer yes or no?*

| The answer depends on... | Shape | Model |
| --- | --- | --- |
| The person's job in the tenant, the same for every object of a type | Job → permission | **RBAC** (role-based access control) |
| A property of the subject, object, or request right now | Condition | **ABAC** |
| A link between this subject and this object, possibly through other objects | Path | **ReBAC** |

Applied to Harbor Docs:

- **R1 is RBAC.** Invoices are not shared one by one. A role lookup answers it.
- **R2 is ReBAC.** Trying it with roles needs `folder-17-editor`, `folder-18-editor`, and so on. That is role explosion.
- **R3 is ABAC added to R2.** You need the relationship **and** the condition.
- **R4 and R5 are limits on delegates and services,** expressed with scopes, a registered ceiling, and a relationship for the importer.
- **The wall is not a model choice.** Every model operates inside it.

**Is ReBAC always better than RBAC? No.** ReBAC can express R1, by storing "Ana is billing admin of tenant Acme" as a relationship. That is a role table with more machinery. A path engine brings traversal cost, relationship records that must stay in step with your data, and staleness to manage. It earns that cost when access really follows paths. A product with three fixed roles and no per-object sharing is better served by RBAC.

#### Step 4: Build the check in layers

**Layered enforcement** means each layer asks its own question, and a request must pass all of them.

| Layer | Question |
| --- | --- |
| L1 Token | Is this genuine, current, and meant for this API? |
| L2 Tenant | Does this principal belong to the named tenant **right now**? |
| L3 Ceiling | May this token and this actor attempt this kind of action? |
| L4 Object | May this subject do this to **this** object? |
| L5 Database | Do other tenants' rows stay hidden if the code forgets a filter? |

In *Where the Check Lives*, you saw that the check must sit on the server, on every path. L1 to L4 do that. L5 is the backstop from *Row-Level Security as a Backstop*.

**The database:**

```sql
CREATE TABLE memberships (
  tenant_id text, user_id text,
  role  text NOT NULL CHECK (role IN ('member','billing_admin','admin')),
  state text NOT NULL CHECK (state IN ('invited','active','removed')),
  PRIMARY KEY (tenant_id, user_id));

CREATE TABLE service_accounts (
  tenant_id text, id text, owner text NOT NULL, purpose text NOT NULL,
  state text NOT NULL, PRIMARY KEY (tenant_id, id));

CREATE TABLE agent_grants (
  tenant_id text, grant_id text, user_id text NOT NULL,
  agent_id text NOT NULL, state text NOT NULL,
  PRIMARY KEY (tenant_id, grant_id));

CREATE TABLE folders (
  tenant_id text, id text, parent_id text,
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id, parent_id) REFERENCES folders (tenant_id, id));

CREATE TABLE documents (
  tenant_id text, id text, folder_id text NOT NULL,
  title text, body text, restricted boolean NOT NULL DEFAULT false,
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id, folder_id) REFERENCES folders (tenant_id, id));

CREATE TABLE tuples (          -- relationship records
  tenant_id text, object text, subject text,
  relation text CHECK (relation IN ('viewer','editor','owner','importer')),
  PRIMARY KEY (tenant_id, object, relation, subject));

-- Repeat these three statements for EVERY table above.
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE documents FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_wall ON documents
  USING      (tenant_id = current_setting('app.tenant_id', true))
  WITH CHECK (tenant_id = current_setting('app.tenant_id', true));
```

*Why each choice:*

- The **composite foreign keys** (tenant plus ID) make it impossible to file an Acme document in a Globex folder.
- `USING` filters existing rows, and `WITH CHECK` rejects bad new rows.
- With no tenant set, the comparison matches nothing, so it fails closed. This assumes tenant IDs are never empty strings.
- `FORCE` applies the policy to the table's owner too. The application should still connect as a separate role that is not a superuser and lacks `BYPASSRLS` (a permission to skip these policies).

**The central check:**

```python
import time
from dataclasses import dataclass

@dataclass(frozen=True)
class Rule:
    scope: str
    permission: str | None = None   # role rule (RBAC)
    relation: str | None = None     # path rule (ReBAC)
    condition: object = None        # attribute rule (ABAC)

def strong_login_if_restricted(claims, doc, now):
    if not doc.restricted:
        return True
    return claims.get("acr") == "phr" and now - claims.get("auth_time", 0) <= 300

RULES = {
    "invoice.read":  Rule("billing:read",  permission="invoice:read"),
    "member.manage": Rule("members:write", permission="member:manage"),
    "doc.read":      Rule("docs:read",     relation="viewer"),
    "doc.write":     Rule("docs:write",    relation="editor"),
    "doc.share":     Rule("docs:share",    relation="editor"),
    "doc.delete":    Rule("docs:write",    relation="owner"),
    "doc.export":    Rule("docs:export",   relation="viewer",
                          condition=strong_login_if_restricted),
    "folder.import": Rule("docs:import",   relation="importer"),
}
ROLE_PERMISSIONS = {
    "member": set(),
    "billing_admin": {"invoice:read"},
    "admin": {"invoice:read", "member:manage"},
}
# Rewrite rules: an owner is also an editor, and an editor is also a viewer.
SATISFIES = {
    "viewer": {"viewer", "editor", "owner"},
    "editor": {"editor", "owner"},
    "owner": {"owner"},
    "importer": {"importer"},
}
AGENT_CEILING = {"agent:summarizer": {"docs:read"}}

def has_relation(db, tenant, subject, needed, obj):
    seen = set()                              # stops folder loops
    while obj is not None and obj not in seen:
        seen.add(obj)
        if db.tuple_exists(tenant, obj, SATISFIES[needed], subject):
            return True
        obj = db.parent_of(tenant, obj)       # never leaves the tenant
    return False

def decide(db, claims, tenant, action, obj, now):
    rule = RULES.get(action)
    if rule is None:
        return False                          # deny by default
    # L2: tenant context, looked up live
    subject = claims["sub"]
    if claims.get("tenant") != tenant or not db.principal_active(tenant, subject):
        return False
    # L3: delegation ceiling
    if rule.scope not in claims.get("scope", "").split():
        return False
    actor = claims.get("act", {}).get("sub")
    if actor is not None:
        if rule.scope not in AGENT_CEILING.get(actor, set()):
            return False
        if not db.grant_active(tenant, claims.get("gid"), subject, actor):
            return False
    # L4: object rule
    if rule.permission is not None:
        return rule.permission in ROLE_PERMISSIONS.get(db.role_of(tenant, subject), set())
    if rule.relation is None or not has_relation(db, tenant, subject, rule.relation, obj):
        return False
    return rule.condition is None or rule.condition(claims, db.get_doc(tenant, obj), now)

def handle(db, raw_token, tenant, action, obj, operation):
    claims = verify_access_token(raw_token)   # L1: algorithm, iss, aud, exp, denylist
    with db.transaction():
        db.execute("SELECT set_config('app.tenant_id', %s, true)", (tenant,))  # L5
        if not decide(db, claims, tenant, action, obj, time.time()):
            return 404                        # does not confirm the object exists
        return operation(db)

def share(db, claims, tenant, doc, target, relation, now):
    allowed = (relation in {"viewer", "editor"}          # never owner by sharing
               and decide(db, claims, tenant, "doc.share", doc, now)
               and db.principal_active(tenant, target))  # no outsiders
    if allowed:
        db.add_tuple(tenant, doc, relation, target)
    return allowed
```

`db.principal_active` returns true only for an active membership or active service account in that tenant. `share` runs inside the same transaction wrapper.

*Why this order:* setting the tenant before `decide` is safe because the setting only **narrows** what is visible. Permission still comes from the membership row found by the check.

For agents, the effective authority is an intersection:

$$
\text{effective} = \text{token scopes} \cap \text{agent ceiling} \cap \text{what the user may do now}
$$

**Short-lived tokens do not remove server state.** A signed JWT stays valid until it expires. Removing a member or revoking a grant takes effect sooner only because L2 and L3 look up current records.

#### Step 5: Write the permission test matrix

A **permission test matrix** lists principal, action, object, and expected answer. Include allowed rows as well as denied ones, because a system that denies everything passes every negative test.

The starting facts:

```mermaid
flowchart TD
  ana["user:ana"] -->|editor| hb["folder:handbook"]
  ci["svc:ci-importer"] -->|importer| hb
  hb -->|contains| d7["doc:d7 restricted"]
  hb -->|contains| d9["doc:d9"]
  ben["user:ben at Acme"] -->|editor| d9
  ben -->|owner| scratch["folder:ben-scratch"]
```

(This Acme employee named Ben is not the Globex administrator from the prediction.)

| # | Principal | Attempt | Expected | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Ana | read d7 | Allow | L4 path via folder |
| 2 | Ana | delete d7 | Deny | L4 editor is not owner |
| 3 | Agent for Ana | read d7 | Allow | L3 and L4 |
| 4 | Agent for Ana | write d7 | Deny | L3 |
| 5 | Agent, grant revoked, token unexpired | read d7 | Deny | L3 |
| 6 | CI importer | import into handbook | Allow | L4 |
| 7 | CI importer | read d7 | Deny | L3 |
| 8 | Ben | read d7 | Deny | L4 |
| 9 | Globex admin | read d7 in Acme | Deny | L2 |
| 10 | Removed member, token unexpired | read d7 | Deny | L2 |
| 11 | Ana, password login | export d7 | Deny | L4 condition |
| 12 | Ana, recent `phr` login | export d7 | Allow | L4 condition |
| 13 | Raw SQL with tenant set to Globex | select Acme's d7 | Zero rows | L5 |

```python
for who, action, obj, expected in CASES:
    assert decide(db, CLAIMS[who], "acme", action, obj, NOW) is expected, (who, action, obj)
```

*Why test L5 separately (row 13):* if you only test through the API, a working application check hides a broken policy. The reverse can also happen.

#### Step 6: Attack it by following the writes

The check reads stored facts. **Anyone who can change one of those facts can change the answer.** So list each fact and who writes it.

| Fact the check reads | Written by | Question to ask |
| --- | --- | --- |
| Relationship tuples | share | Can you grant more than you hold? |
| A document's folder | move | Can moving it raise your own access? |
| `restricted` flag | document update | Can you switch off the condition? |
| Membership role and state | invite, role change | Can you promote yourself? |
| Agent grant and ceiling | consent, deployment | Can the agent widen itself? |
| CI trust policy | pipeline settings | Which branches qualify? |

Now a teammate adds `move`, with the ticket "editors can move documents." Ben tries:

```http
POST /tenants/acme/documents/d9/move HTTP/1.1
Authorization: Bearer <Ben's token>
Content-Type: application/json

{"folder": "folder:ben-scratch"}

HTTP/1.1 200 OK
```

Ben was an editor of `d9`. The document now sits in a folder he **owns**, so the path check makes him owner. He can delete it, and Ana has lost access. Every individual check behaved as written. The rules combined into a transitive escalation path.

**Fix:** moving requires `owner` on the document **and** `editor` on the destination folder. An owner already holds the highest relation, so a move cannot raise it. Add Ben's move to the matrix as a Deny row.

---

### Faded Example

The handbook export now runs in a background **worker**, possibly an hour after the request. The worker's database role can read any document in whichever tenant is set, so it could become a **confused deputy**: a powerful program tricked into using its power for someone who lacks it.

The API, after checking the request, stores this job. It stores verified facts, never the token itself:

```json
{"job_id": "j41", "tenant_id": "acme", "doc": "doc:d7",
 "requested_at": 1798185600,
 "claims": {"sub": "user:ana", "tenant": "acme", "scope": "docs:export",
            "acr": "phr", "auth_time": 1798185500}}
```

> [!question] Faded step 1: complete the worker  
> Fill blanks A to E.
>
> 
>
```python
def run_export(db, job):
    with db.transaction():
        db.execute("SELECT set_config('app.tenant_id', %s, true)", (__A__,))
        if not decide(db, __B__, job["tenant_id"], __C__, job["doc"], now=__D__):
            return mark_failed(job, "not permitted")
        path = f"exports/{__E__}/{job['job_id']}.pdf"
        write_pdf(db.get_doc(job["tenant_id"], job["doc"]), path)
```

> [!check]- Answer & Why
>
> - **A:** `job["tenant_id"]`. Set it inside this transaction, so a reused pooled connection cannot carry over another tenant's context.
> - **B:** `job["claims"]`. The decision is about the **requester**, not the worker. This closes the confused deputy.
> - **C:** `"doc.export"`.
> - **D:** `job["requested_at"]`. Login freshness describes the moment Ana asked. Membership, relationships, grant state, and `restricted` are still read **now**, so a removal during the hour blocks the export.
> - **E:** `job["tenant_id"]`. The file path is tenant-scoped, and the download endpoint must run its own check too.
>
> For an agent's request, the stored claims must also keep `act` and `gid`. Dropping them would turn a limited agent request into a full user request. This design also assumes only the API can write to the queue.

> [!question] Faded step 2: find and close the escalation  
> A teammate writes the update endpoint like this:
>
> 
>
```python
# after decide(..., "doc.write", ...) returns True
db.update_document(tenant, doc, **request_body)
```
>
> 1. What can Ana (an editor) send to get around rule R3?
> 2. Which new rule would you add?
> 3. Write one Deny row and one Allow row.

> [!check]- Answer & Why
>
> 1. `PATCH` with `{"restricted": false}`, then export using an ordinary password login. This is mass assignment: the code copies whatever fields arrive, including one that the policy reads.
> 2. Accept only `title` and `body` on the normal update. Add a separate `doc.classify` action requiring the `owner` relation and a recent strong login:
>
> 
>
```python
def strong_login(claims, doc, now):
    return claims.get("acr") == "phr" and now - claims.get("auth_time", 0) <= 300

RULES["doc.classify"] = Rule("docs:write", relation="owner", condition=strong_login)
```
>
> 3. Deny: Ana (editor) classifies d7 as unrestricted. Allow: an owner with a recent `phr` login does the same.
>
> **Why:** a value used to make a decision needs its own write permission, at least as strict as what it protects.

---

### Boundary Conditions & Failure Modes

| Where the procedure breaks | Why | What to do |
| --- | --- | --- |
| **List and search pages** | `decide` answers about one object, so an unfiltered list leaks titles | Filter in the query or index using the same rules, and test lists separately |
| **RLS treated as the whole answer** | These policies enforce only the tenant wall, not sharing within a tenant | Keep L2 to L4 |
| **Views** | A PostgreSQL view normally applies its owner's row rights, which may bypass your intent | Use `security_invoker` views (PostgreSQL 15 or later) |
| **Unique and foreign key checks** | They are not filtered by RLS, so errors can reveal that a row exists | Include `tenant_id` in the keys |
| **Changes during a request** | A removal can commit between your check and your write | Lock the rows relied on (`SELECT ... FOR SHARE`) or use stricter transaction isolation |
| **Cached decisions** | A removed person keeps access to new content | Bound staleness, or pass a consistency token saying how fresh the data must be |
| **Stolen bearer token** | Whoever holds it can replay it until it is rejected | Short lifetime, plus proof of possession (DPoP or certificate binding) where needed |
| **Other paths to data** | Caches, file storage, jobs, and reports do not pass through your handler | Repeat your cross-tenant path hunt for each one |

One more limit: authorization bounds what the agent may read, but not what hidden instructions in a document persuade it to do with that text. Anyone who can push to the pipeline's branch can place text in the handbook. Control the agent's outputs and other tools separately, outside the model.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. Write your answer before opening either key.

> [!question] Problem: design and attack a deployment platform  
> Many companies use **Shipyard**, and each signs in through its own IdP.
>
> - Company admins manage members and billing.
> - A team's members may view builds of every project that team works on.
> - A production deploy needs approval from a release manager of **that project**, who is not the requester and who logged in recently with a phishing-resistant method.
> - A CI pipeline may deploy the `main` branch to staging.
> - An AI agent may read build logs and open a deploy request for a user, but never approve.
>
> Current behavior: the CI trust policy matches `repo:acme/web:*`, and the requester may change which build a request points to until it is deployed.
>
> Deliver: (a) a model per rule, (b) the layers, (c) at least five matrix rows, (d) two escalation traces with fixes.

> [!check]- Answer & Why  
> **(a) Models**
>
> - Company admin powers: RBAC, since they are one job per tenant.
> - Team view of builds: ReBAC, using the path user → team → project → build.
> - Release manager of a project: a role **scoped to a project**, or equivalently a direct relationship. Either is defensible.
> - Approver differs from requester, plus recent strong login: separation of duties and attribute conditions.
> - CI and agent: scopes, ceilings, and narrow grants.
>
> **(b) Layers:** token check, live tenant membership, delegation ceiling, object rule, then RLS with tenant-inclusive keys. Recheck in the deploy worker.
>
> **(c) Rows**
>
| Principal and attempt | Expected |
| --- | --- |
| Release manager with strong login approves another person's request | Allow |
| Same person approves their own request | Deny |
| Release manager of project X approves for project Y | Deny |
| Agent for a release manager approves | Deny |
| Pipeline from a feature branch deploys to staging | Deny |
| Another tenant's admin reads an Acme build log | Deny |
>
> **(d) Traces**
>
> 1. A developer pushes a branch whose pipeline file runs a deploy. The wildcard subject matches, so unreviewed code reaches staging. **Fix:** match the exact `main` subject, and protect `main` with review. Without that review, the exact match protects little.
> 2. A requester asks to deploy harmless build 100, gets approval, then switches the request to build 101. **Fix:** make approval transaction-bound. Store the build's **digest** (a cryptographic hash of its contents) and the target environment in the approval, and have the worker verify both. Any change returns the request to "awaiting approval."
>
> Also check who can assign release managers. If someone can appoint a second account they control, "a different person" can be defeated.

> [!question] Transfer: review a proposal  
> A teammate on a clinic records system writes: "(1) Move every rule to ReBAC because it is more powerful. (2) Put roles in 8-hour JWTs so the API is stateless and needs no revocation data. (3) Give the reporting agent a permanent admin API key, since it is internal. (4) We have RLS, so drop application checks. (5) Our security checklist is complete, so the threat model is done."
>
> For each, give one concrete way it fails.

> [!check]- Answer & Why
>
> 1. A fixed rule such as "billing staff see invoices" gains traversal and record-syncing work with no benefit. An "only during an assigned shift" rule is still a condition on time. Choose by rule shape.
> 2. A nurse removed at 09:00 keeps access until the token expires, possibly 17:00. You need live membership checks, a token version, a denylist, or much shorter lifetimes. Each needs server state or leaves an exposure window.
> 3. The key leaks in a log and works indefinitely, with admin reach across whatever it can touch. Use a workload identity, short-lived tokens limited to read and one tenant, and a named owner for the identity.
> 4. A patient in the correct clinic reads another patient's record by changing the ID. The tenant wall holds while object-level authorization is missing.
> 5. Every box can be ticked while an editor still moves a record into a place they control. Write invariants and search for request sequences that break them.

---

### Retention Anchors

**Decision triggers**

- "It depends on their job" → RBAC.
- "It depends on a fact right now" → ABAC condition.
- "It depends on how they are connected to this thing" → ReBAC.
- A rule with two of these → combine them.

**Invariants**

- A valid token identifies the caller. It does not grant the action.
- Tenant membership is checked live, on every path, including jobs.
- A delegate gets the intersection of authority, never the sum.
- Writing a fact that the policy reads is itself a permission.
- The database backstop catches a forgotten filter, not a wrong rule.

**Error traps**

- A role without a tenant.
- Trusting the tenant in the URL before checking membership.
- Short token lifetime mistaken for revocation.
- A permanent key for "internal" software.
- Testing only denials, or only through one layer.
- Adding an endpoint without asking which decision facts it changes.

**The six moves:** trace, bound, choose, build, test, attack.
