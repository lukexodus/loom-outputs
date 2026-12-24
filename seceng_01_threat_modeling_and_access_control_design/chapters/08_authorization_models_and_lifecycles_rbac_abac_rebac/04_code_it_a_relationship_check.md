## Code It: A Relationship Check

### Advance Organizer

**Goal.** Write a function that answers one question: *may this principal have this relation to this object, inside this tenant?* It must follow relationship rules, stop when relationships loop, and never use another tenant's facts.

**What you already have:**

- **ReBAC (relationship-based access control)** derives permission from a path of stored relationships, such as "Bo is in a group that can view the folder holding this document."
- **Small decision functions** return early when they can answer, and deny otherwise.
- **Tenant-scoped SQL** puts a tenant predicate on every data access.

**When this procedure applies:** access depends on chains such as groups, folders or projects, so one `role` column can't answer the question.

**The starting facts.** Each row is a **relationship tuple**, which is one stored fact. A subject written `group:partners#member` is a **userset**, meaning everyone who is a `member` of that group.

| tenant | object | relation | subject |
| --- | --- | --- | --- |
| acme | `doc:roadmap` | parent | `folder:plans` |
| acme | `doc:roadmap` | editor | `user:ana` |
| acme | `folder:plans` | viewer | `group:partners#member` |
| acme | `group:partners` | member | `user:bo` |
| globex | `group:partners` | member | `user:mallory` |

Acme and Globex are two customers sharing one database. Each happens to have a group named `partners`.

### Entry Prediction

Mallory belongs only to Globex. She logs in normally and sends:

```http
GET /v1/docs/roadmap HTTP/1.1
Host: docs.example.com
Authorization: Bearer <valid access token>
```

```json
{"iss": "https://as.example.com", "sub": "user:mallory",
 "aud": "https://docs.example.com", "scope": "docs:read", "exp": 1798185900}
```

The server runs this first draft. `lookup` returns matching subjects from **all** rows, and a userset is stored as a pair such as `("group:partners", "member")`.

```python
def naive_check(obj, relation, who):
    for subject in lookup(obj, relation):
        if subject == who:
            return True
        if isinstance(subject, tuple) and naive_check(*subject, who):
            return True
    for parent in lookup(obj, "parent"):
        if naive_check(parent, relation, who):
            return True
    return False
```

> [!question] Predict before reading on
>
> 1. What does `naive_check("doc:roadmap", "viewer", "user:mallory")` return?
> 2. What happens if someone makes `folder:plans` and `folder:archive` each other's parent, and a user with no access asks?

> [!check]- Answer & Why
>
> 1. **`True`.** The path is `doc:roadmap` → parent `folder:plans` → viewers are `group:partners#member` → the lookup for that group returns **both** `bo` and `mallory`. Her token is genuine, so authentication succeeded. It proves who she is and says nothing about whether she may read this document.
> 2. **It recurses until Python raises `RecursionError`.** Each folder sends the search to the other, and nothing remembers where the search has been.
>
> Notice that every row was legitimate when written. Acme shared its folder with its own group, and Globex added its own employee to its own group. The flaw exists only in the **combined path**.

### Conceptual Why + Worked Example

#### Step 0: State the invariant and break it

A threat model starts with a sentence that must always be true, then looks for a way to make it false.

- **Invariant:** a request in tenant  is allowed only if **every** tuple on the allowing path belongs to .
- **Violation condition:** at least one tuple on that path belongs to another tenant.
- **Counterexample trace:** Mallory's request above, where the last tuple is Globex's and the earlier ones are Acme's.

This refutes a tempting belief: *"if each tuple was valid when written, inherited access is safe."* Write validation examines one tuple. Permission comes from a **path**, so the path is what you must constrain.

```mermaid
flowchart LR
  subgraph acme["Tenant acme"]
    D["doc:roadmap"] -->|parent| F["folder:plans"]
    D -->|editor| A["user:ana"]
    F -->|viewer| GA["group:partners#member"]
    GA -->|member| B["user:bo"]
  end
  subgraph globex["Tenant globex"]
    GG["group:partners#member"] -->|member| M["user:mallory"]
  end
  GA -.->|"forbidden jump: same name, other tenant"| GG
```

#### Step 1: Put the tenant in the lookup key

Relationship tuples are tenant data, so the isolation invariant covers them too.

```python
TUPLES = {
  ("acme", "doc:roadmap", "parent"):   ["folder:plans"],
  ("acme", "doc:roadmap", "editor"):   ["user:ana"],
  ("acme", "folder:plans", "viewer"):  ["agent:summarizer",
                                        ("group:partners", "member")],
  ("acme", "group:partners", "member"):   ["user:bo"],
  ("globex", "group:partners", "member"): ["user:mallory"],
}
```

(The `agent:summarizer` entry is used in Step 5.)

**Why:** a lookup now can't be written without naming a tenant. This is **tenant-bounded traversal**: a *traversal* is a walk from fact to fact, and this one receives one tenant at the start and passes it unchanged to every later step.

#### Step 2: Write the rewrite rules once

A **rewrite rule** says that one relationship can be earned through another. "Every editor is also a viewer" is a rule, so you don't store a second viewer tuple for each editor.

```python
# (object type, relation) -> stronger relations on the SAME object
IMPLIED_BY = {("doc", "viewer"): ["editor"],
              ("folder", "viewer"): ["editor"]}

# object type -> relations that flow down from its PARENT
INHERITED = {"doc": ["viewer", "editor"],
             "folder": ["viewer", "editor"]}
```

**Why the direction matters:** `viewer` is implied by `editor`. Reversing that entry would turn every viewer into an editor.

#### Step 3: Search, and remember where you've been

A **cycle** is a path that returns to where it started. A **visited set** records each `(object, relation)` question already asked during this check.

```python
def check(tenant, obj, relation, who, tuples, visited=None):
    if visited is None:
        visited = set()                  # fresh for each new check
    node = (obj, relation)
    if node in visited:
        return False                     # this route adds nothing new
    visited.add(node)

    kind = obj.split(":", 1)[0]          # "doc:roadmap" -> "doc"

    # A. Direct facts and usersets, in THIS tenant
    for subject in tuples.get((tenant, obj, relation), []):
        if subject == who:
            return True
        if isinstance(subject, tuple):
            group, group_rel = subject
            if check(tenant, group, group_rel, who, tuples, visited):
                return True

    # B. Rewrite: stronger relation on the same object
    for stronger in IMPLIED_BY.get((kind, relation), []):
        if check(tenant, obj, stronger, who, tuples, visited):
            return True

    # C. Rewrite: same relation on the parent
    if relation in INHERITED.get(kind, []):
        for parent in tuples.get((tenant, obj, "parent"), []):
            if check(tenant, parent, relation, who, tuples, visited):
                return True

    return False                         # deny by default
```

**Why returning `False` on a repeat is safe here:** a repeated question is either still being searched higher up, or was searched and found nothing. All these rules mean "**or**" (any one route suffices), so asking again can't produce a new route.

#### Step 4: Trace an allow and a deny

`check("acme", "doc:roadmap", "viewer", "user:bo", TUPLES)`

| Order | Question asked | What happens |
| --- | --- | --- |
| 1 | `doc:roadmap` viewer | No direct fact, so try rule B |
| 2 | `doc:roadmap` editor | Only Ana, so try the parent |
| 3 | `folder:plans` editor | Nothing found, return to question 1 and try rule C |
| 4 | `folder:plans` viewer | Finds the partners userset |
| 5 | `group:partners` member | Finds Bo: **allow** |

For Mallory, the server's membership lookup gives tenant `globex`. Globex has no parent or editor tuple for `doc:roadmap`, so the search ends at once: **deny**.

#### Step 5: Call it from a real request path

Suppose an AI agent summarizes documents for Bo. It doesn't hold Bo's password, his token for general use, or a permanent API key. It asks the authorization server for a narrower token by **token exchange**:

```http
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<Bo's token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<agent's token>
&actor_token_type=urn:ietf:params:oauth:token-type:access_token
&resource=https://docs.example.com
&scope=docs:read
```

The agent also authenticates itself with a signed client assertion (omitted above). The line breaks are for reading. The issued token might carry:

```json
{"iss": "https://as.example.com", "sub": "user:bo",
 "act": {"sub": "agent:summarizer"},
 "aud": "https://docs.example.com", "scope": "docs:read", "exp": 1798185900}
```

```python
def can_read(claims, tenant, doc):
    # Already verified: signature, pinned algorithm, iss, aud, exp.
    # tenant comes from a server-side membership lookup.
    if "docs:read" not in claims["scope"].split():
        return False
    principals = [claims["sub"]]
    if "act" in claims:
        principals.append(claims["act"]["sub"])   # current actor
    return all(check(tenant, doc, "viewer", p, TUPLES)
               for p in principals)
```

**Why both checks:** this design uses authority intersection. The scope, Bo's relationships **and** the agent's relationships must all allow the read. A prompt injection can change what the agent asks for, but this code runs outside the model. Each `check` call also gets its own visited set.

The request is a small state machine. Audit it by testing that every failed guard stops the request.

| Transition | Guard | If it fails |
| --- | --- | --- |
| Received → Authenticated | Token checks pass | Reject (401) |
| Authenticated → Tenant bound | Membership verified | Reject |
| Tenant bound → Authorized | `can_read` is true | Reject (404) |
| Authorized → Served | Fetch uses the same tenant predicate | Return no row |

The `user:` strings are shorthand. A real system keys principals on issuer plus subject.

**A signed token does not remove server state.** The tuples are server state read at request time, so deleting one changes the next uncached check. Revoking the *token itself* before expiry still needs something like a denylist or per-user token version.

### Faded Example

Now a deployment service. A CI (automated build) job proves its identity with a pipeline-issued token and receives a short-lived token for principal `svc:ci-billing`. The same kind of check applies to this non-human identity.

| tenant_id | object | relation | subject | subject_rel |
| --- | --- | --- | --- | --- |
| acme | `app:billing-api` | parent | `project:payments` |  |
| acme | `project:payments` | deployer | `team:release` | member |
| acme | `team:release` | member | `team:oncall` | member |
| acme | `team:oncall` | member | `team:release` | member |
| acme | `team:oncall` | member | `svc:ci-billing` |  |
| globex | `team:release` | member | `svc:ci-other` |  |

An empty `subject_rel` means a single principal or object. A filled one means a userset.

> [!question] Fill blanks 1–5, then predict two results
>
> 
>
```python
IMPLIED_BY = {("app", "deployer"): ["maintainer"],
              ("project", "deployer"): ["maintainer"]}
INHERITED = {"app": ["deployer", "maintainer"]}

def check(db, tenant, obj, relation, who, visited=None):
    if visited is None:
        visited = set()
    node = (obj, relation)
    # BLANK 1: terminate on cycles

    rows = db.execute(
        "SELECT subject, subject_rel FROM rel_tuple "
        "WHERE ____ AND object = %s AND relation = %s",   # BLANK 2
        (____, obj, relation)).fetchall()
    for subject, subject_rel in rows:
        if subject_rel == "" and subject == who:
            return True
        if subject_rel and check(____):                   # BLANK 3
            return True
    kind = obj.split(":", 1)[0]
    for stronger in IMPLIED_BY.get((kind, relation), []):
        if check(db, tenant, obj, stronger, who, visited):
            return True
    if relation in INHERITED.get(kind, []):
        parents = db.execute(
            "SELECT subject FROM rel_tuple WHERE ____",   # BLANK 4
            (____,)).fetchall()
        for (parent,) in parents:
            if check(db, tenant, parent, relation, who, visited):
                return True
    # BLANK 5
```
>
> Predict `deployer` on `app:billing-api` for (a) `svc:ci-billing` in `acme` and (b) `svc:ci-other` in `globex`.

> [!check]- Answer & Why
>
> 1. `if node in visited: return False`, then `visited.add(node)`. The two teams include each other, so without this the search can loop.
> 2. `tenant_id = %s`, with parameter `tenant`. Every userset hop runs this query, so every hop stays inside the tenant.
> 3. `db, tenant, subject, subject_rel, who, visited`. Pass the **same** tenant and the **same** visited set.
> 4. `tenant_id = %s AND object = %s AND relation = 'parent'`, with parameters `tenant, obj` in place of the single blank. Parent edges need the tenant predicate as much as membership edges do.
> 5. `return False`. No path means no permission.
>
> **(a) Allow:** app → project → release team → on-call team → CI principal. **(b) Deny:** Globex has no parent tuple for this app, so Acme's deployer grant is never reached. A test that covers only (a) would miss a tenant predicate you forgot.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| A rule says "viewers **except** blocked users" or "**both** A and B" | Treating a repeated node as `False` can give wrong answers, and negating that `False` could allow access | This function handles "or" rules only; don't bolt exclusions onto it |
| `visited=set()` as a Python default, or one set reused for user and agent | Old visits persist and change later decisions | Create a new set for each check |
| Very deep or wide relationship graph | A visited set stops loops but doesn't limit work or recursion depth | Set a node budget; on exceeding it, log and fail closed |
| Tenant taken from a header without verification | The function faithfully searches the tenant the caller chose | Verify membership before calling `check` |
| Check uses the tenant, but the document query filters only by ID | A permitted same-named object can lead to another tenant's data being returned | Use the same tenant context for the decision **and** the fetch |
| A queued job runs long after the request | Permission may differ by execution time | Re-authorize at execution |
| The product really needs cross-tenant sharing | This function intentionally can't express it | Design an explicit, separately checked grant; don't remove the tenant predicate |

A row-level security policy on the tuple table, with a transaction-local tenant setting, can also enforce the tenant filter in the database. It works only if the querying database role can't bypass row security.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: write it from a blank file  
> A ticket system has these rules: an `owner` is also a `commenter`; a `commenter` is also a `reader`; a ticket inherits **only** `reader` from its parent queue; queues can nest and may accidentally form a cycle. `lookup(tenant, object, relation)` returns `(subject, subject_rel)` pairs.
>
> Write `check` **without recursion**, using a list of pending questions. Then name three tests that must deny.

> [!check]- Answer & Why
>
> 
>
```python
IMPLIED_BY = {"reader": ["commenter"], "commenter": ["owner"]}
FROM_PARENT = {("ticket", "reader"), ("queue", "reader")}

def check(lookup, tenant, obj, relation, who, max_nodes=1000):
    pending = [(obj, relation)]
    visited = set()
    while pending:
        node = pending.pop()
        if node in visited:
            continue
        if len(visited) >= max_nodes:
            return False                 # fail closed (also log it)
        visited.add(node)
        o, r = node
        for subject, subject_rel in lookup(tenant, o, r):
            if subject_rel:
                pending.append((subject, subject_rel))
            elif subject == who:
                return True
        for stronger in IMPLIED_BY.get(r, []):
            pending.append((o, stronger))
        if (o.split(":", 1)[0], r) in FROM_PARENT:
            for parent, _ in lookup(tenant, o, "parent"):
                pending.append((parent, r))
    return False
```
>
> **Why:** the list replaces Python's call stack, so deep nesting can't raise `RecursionError`. The tenant never changes inside the loop.
>
> **Three deny tests:**
>
> 1. A second tenant reuses a group name, and its member asks about the first tenant's ticket. This tests isolation.
> 2. A queue owner tries to **comment** on a ticket. Only `reader` inherits.
> 3. An outsider asks about a ticket under two queues that parent each other. This tests termination and denial together.

> [!question] Transfer: audit a multi-service design  
> Users sign in through a third-party identity provider (IdP). A triage agent calls a search service, which calls the docs service. The proposal:
>
> - Search authenticates to docs with an API key that never expires.
> - Search sends the header `X-Tenant: <value from the agent>`.
> - Docs calls `check(header_tenant, doc, "viewer", "svc:search", TUPLES)`.
> - Each tenant's admin has legitimately granted `svc:search` viewer access to that tenant's folders.
>
> Dana belongs only to Acme. Give the invariant violated, a counterexample trace and a repair.

> [!check]- Answer & Why  
> **Invariant:** a result returned for a user must be readable by that user, within a tenant where that user is a verified member.
>
> **Trace:** Dana asks the agent to triage a ticket containing an injected instruction. The agent requests a Globex document and sets `X-Tenant: globex`. Search forwards it. Docs finds the valid Globex tuple for `svc:search`, and Globex data flows back to Dana.
>
> **Why it happens:** this is a confused deputy. Docs checks the *deputy's* authority and never Dana's. Every tuple is valid and the traversal stays in one tenant, but the attacker chose **which** tenant. Tenant-bounded traversal is necessary and not sufficient.
>
> **Repair:**
>
> 1. Verify the IdP sign-in (issuer, signature, audience, expiry, nonce for the ID token) through the authorization code flow with PKCE (the code verifier and challenge). Don't use the ID token as an API access token.
> 2. Replace the permanent key with workload identity, or at least a signed client assertion, to obtain short-lived tokens. "Internal" does not make a copied static key harmless.
> 3. At each hop, use token exchange to issue a token restricted to the next service, with narrow scope, `sub` for Dana and `act` for the current actor.
> 4. Bind the tenant by looking up Dana's verified membership. A requested tenant is only a selection to validate.
> 5. In docs, require the scope and run `check` for both `sub` and the current actor, then fetch with the same tenant predicate. The current actor is the search service on this hop, so the agent's own limits must be enforced when search receives the agent's request.
> 6. Add a negative test: Dana's token plus a Globex selection must be denied, even though `svc:search` has Globex access.
>
> **Consent and blast radius:** a `docs:read` grant, especially an organization-wide one, caps the kind of action. It doesn't say which documents each user may read. The per-object check limits what a stolen or misdirected token can reach.

### Retention Anchors

**Decision triggers**

| When you see... | Ask... |
| --- | --- |
| Groups, folders, projects or nesting | Can these relationships loop? |
| A recursive or repeated lookup | Does **every** query use the same tenant? |
| A service or agent making a request | Whose authority is being checked? |
| A rule with "except" or "and" | Is an "or"-only search still correct? |

**Invariants**

- Every fact on an allowing path belongs to the request's tenant.
- The tenant comes from verified membership, and stays fixed during the check.
- No path means deny.
- Delegated access never exceeds what the scope, the user and the actor jointly allow.

**Common error traps**

- "Each tuple was valid, so the path is valid."
- "The token verified, so the request is allowed."
- Filtering the first query by tenant but not the group or parent queries.
- Testing only that the right person gets in.

**One-line recall:** *same tenant on every hop, each question once, deny when the search runs out.*
