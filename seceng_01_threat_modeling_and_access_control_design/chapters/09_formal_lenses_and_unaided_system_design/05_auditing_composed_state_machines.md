## Auditing Composed State Machines

### Advance Organizer

**Goal.** Given several lifecycles that are each implemented correctly (login, tokens, delegation, membership), find an order of events that breaks a system-wide rule, then close it.

**Refreshers**

- **Attack trees:** start from the attacker's goal and work backward through AND/OR conditions.
- **Sign-in audit:** each step of a sign-in flow must be bound to the same browser, client, and identity provider (IdP, the service that signs the user in).
- **Delegation chain:** an agent's authority should be no more than the intersection of what the user holds, what was granted, and what the agent may do.
- **Membership lifecycle:** membership is a state machine, and removal must deal with whatever it leaves behind.

**When to apply it.** Use this procedure whenever one lifecycle relies on a fact that another lifecycle can change: a queued job, a stored grant, a cached role, a token claim, a pending approval, or a redirect that returns later.

**Three new terms**

| Term | Meaning |
| --- | --- |
| **Composed state machine** | One machine whose state is the current state of *every* part taken together. Any part can take its next step at any time its guard allows. |
| **Seam between protocols** | A place where one part's decision relies on a fact that another part owns, often through a copy that can outlive the truth. |
| **Bad-state reachability search** | Trying the possible event orders to see whether any of them reaches a violation. |

> [!question] Entry Prediction  
> Harbor is a multi-tenant reporting app. On Monday, Mara (a member of tenant `acme`) lets an AI agent produce a weekly export, and the job is queued for Friday. On Tuesday, an admin removes Mara. The removal deletes her sessions and revokes her refresh token families. Access tokens last 300 seconds. The requirement is that removal takes full effect within 300 seconds.
>
> Can Friday's job still read `acme` data under Mara's authority?

> [!check]- Answer & Why  
> **It can, if the job's token is minted from a stored delegation grant that removal never touched.** Deleting sessions and revoking refresh tokens ends *Mara's* ways of getting tokens. A stored grant is the *agent's* way. The 300-second lifetime does not help, because Friday's token does not exist yet on Tuesday. It will be fresh, correctly signed, and unexpired.

### Conceptual Why + Worked Example

#### Why correct parts can make a broken whole

Each protocol guarantees something about its own events. "This token is authentic and unexpired" is a token guarantee. "Mara was removed" is a membership fact. The rule "a removed user's authority reads nothing" spans both, so neither component enforces it unless someone connects them.

A per-component review therefore passes:

| Component | Its own check | Result |
| --- | --- | --- |
| Login | Code flow with PKCE (verifier and challenge), state, nonce, issuer checks | Pass |
| Tokens | Pinned algorithm, issuer, audience, expiry, rotation with reuse detection | Pass |
| Delegation | Agent authenticates, grant is active, scope is narrow | Pass |
| Database | Every query has a tenant predicate, row-level security is on | Pass |
| Membership | Removal is immediate and ends sessions and refresh tokens | Pass |

A checklist stops here. Threat modeling asks a different question: **is there any reachable sequence that violates the invariant?**

#### The system

```mermaid
flowchart LR
  subgraph Ext["Third-party IdP"]
    IdP["Identity provider"]
  end
  subgraph Client["Mara's browser (untrusted)"]
    B["Web page"]
  end
  subgraph Core["Harbor services"]
    BFF["Web backend (BFF)"]
    AS["Authorization server"]
    API["Reports API"]
    Q["Job queue"]
    W["Agent export worker, client report-agent"]
  end
  DB[("Postgres, all tenants")]
  B --> BFF
  BFF --> IdP
  BFF --> API
  BFF --> Q
  Q --> W
  W --> AS
  W --> API
  AS --> DB
  API --> DB
```

The boxes mark trust boundaries. A **queue** is a list of jobs waiting to run later, and a **worker** is the program that takes jobs off it and runs them.

#### The concrete trace

**Monday.** Mara consents to the agent. `offline_access` means the agent may act while she is away.

```http
GET /authorize?response_type=code&client_id=report-agent
    &redirect_uri=https%3A%2F%2Fagent.harbor.example%2Fcb
    &scope=reports%3Aread%20offline_access
    &state=af0ifj&code_challenge=E9Mel...&code_challenge_method=S256 HTTP/1.1
Host: auth.harbor.example
```

Harbor stores grant `d-17` (Mara, `acme`, `report-agent`, `reports:read`), and the agent queues the export.

**Tuesday.** The admin removes Mara.

```http
DELETE /tenants/acme/members/user-mara HTTP/1.1
Host: api.harbor.example
Authorization: Bearer <admin token>

HTTP/1.1 204 No Content
```

**Friday.** The worker proves its own identity with a signed client assertion and asks for a token. The `grant_type` below is Harbor's own extension to OAuth, not a standard grant.

```http
POST /oauth/token HTTP/1.1
Host: auth.harbor.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:harbor:grant-type:delegation
&delegation_id=d-17
&scope=reports:read
&resource=https://api.harbor.example
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=eyJ...
```

*(Line breaks and unencoded characters are for readability.)*

The issued token payload:

```json
{
  "iss": "https://auth.harbor.example",
  "sub": "user-mara",
  "act": { "sub": "report-agent" },
  "aud": "https://api.harbor.example",
  "tenant": "acme",
  "scope": "reports:read",
  "delegation_id": "d-17",
  "iat": 1800000000,
  "exp": 1800000300
}
```

The API validates it and runs:

```sql
SELECT id, title, total FROM reports WHERE tenant_id = $1;  -- $1 = 'acme'
```

Tenant isolation works exactly as written and returns `acme` rows. The worker emails them to the address saved on the job, which Mara still reads.

A stateless token did not remove the need for server-side state. The signature shows who issued the token and that it is unaltered. It cannot show that the authority behind it still exists.

#### Step 1: State the violation

Write the rule as something you can detect.

- **Invariant:** more than 300 seconds after Mara's removal from `acme`, nothing reads or sends `acme` data under her authority.
- **Violation condition:** a read or send happens under Mara's authority while her membership is `removed`, beyond that window.

*Why:* "Removal should work" cannot be searched for. A violation condition can.

#### Step 2: Draw each machine separately

This uses the state-and-transition notation from the start of the course.

```mermaid
stateDiagram-v2
  state "Membership" as M {
    [*] --> invited
    invited --> active : accept
    active --> removed : admin removes
  }
  state "Session" as S {
    [*] --> signed_in
    signed_in --> ended : logout or removal
  }
  state "Refresh family" as R {
    [*] --> live
    live --> dead : reuse detected or removal
  }
  state "Grant d-17" as D {
    [*] --> granted
    granted --> revoked : user revokes
  }
  state "Export job" as J {
    [*] --> queued
    queued --> done : grant is granted
  }
```

*Why separately first:* you can check each part's guards against its own code. Notice that "removal" appears in the session and refresh machines but not in the grant machine.

#### Step 3: Locate the seams

For every guard on the way to the dangerous action, ask who owns the fact, and whether the guard reads it live or reads a copy.

| Decision | Relies on | Owner | Live or copy? | Finding |
| --- | --- | --- | --- | --- |
| Mint token | Grant is active | Delegation | Live | Sound |
| Mint token | Mara may still authorize | Membership | Copy: the grant, made while she was a member | **Seam** |
| API read | `tenant` claim | Membership | Copy, expires in 300 s | Within requirement, **if** no new copies are minted |
| Removal cleanup | List of everything that carries authority | All | Hand-written list | Grants are missing |

*Why:* bugs between parts sit where one part assumes another has already checked.

#### Step 4: Search the composed machine

With all five machines, there are at most $2 \times 2 \times 2 \times 3 \times 3 = 72$ combined states (membership 3, session 2, refresh 2, grant 2, job 3 including "none yet").

Sessions and refresh tokens can be left out of this search, because no guard on the worker's path reads them. The program below copies today's guards into code. `_replace` makes a copy of the state with some fields changed. `leaked` is a **history flag**: it remembers that the bad action happened.

```python
from collections import deque, namedtuple

S = namedtuple("S", "member grant job leaked")

def steps(s):
    if s.member == "active":
        yield "admin_removes_mara", s._replace(member="removed")
    if s.grant == "granted":
        yield "mara_revokes_grant", s._replace(grant="revoked")
    if s.job == "none" and s.member == "active" and s.grant == "granted":
        yield "agent_queues_export", s._replace(job="queued")
    # Guard copied from today's worker path: the grant only
    if s.job == "queued" and s.grant == "granted":
        yield "worker_runs_export", s._replace(
            job="done", leaked=(s.member == "removed"))

def search(start):
    frontier = deque([(start, [])])
    visited = {start}
    while frontier:
        state, trace = frontier.popleft()   # oldest first: shortest traces first
        if state.leaked:
            return trace
        for event, nxt in steps(state):
            if nxt not in visited:
                visited.add(nxt)
                frontier.append((nxt, trace + [event]))
    return None

print(search(S("active", "granted", "none", False)))
```

Output:

```text
['agent_queues_export', 'admin_removes_mara', 'worker_runs_export']
```

This is the counterexample trace. The model ignores clock time, so "run" may come days after removal, far outside 300 seconds.

```mermaid
sequenceDiagram
  participant Adm as Acme admin
  participant W as Agent worker
  participant AS as Auth server
  participant API as Reports API
  participant M as Mara
  Note over W: Monday, export queued (allowed)
  Adm->>API: Tuesday, remove Mara (allowed)
  W->>AS: Friday, token for d-17
  AS-->>W: token issued, grant is active (allowed)
  W->>API: read acme reports
  API-->>W: 200 with acme rows (allowed)
  W->>M: email export (invariant broken)
```

Now the formal labels. In STRIDE terms this is **elevation of privilege** (authority Mara no longer has) leading to **information disclosure**. As an attack tree:

```text
GOAL: receive acme data after removal
└─ AND
   ├─ a grant survives removal
   ├─ something triggers its use later (queued job, schedule, agent request)
   └─ token minting ignores current membership
```

Breaking any one AND child blocks this tree. The third is the best place, because it covers every trigger.

#### Step 5: Repair the seam and search again

Make the authorization server read the authoritative fact when it mints:

```sql
SELECT d.scope
FROM delegations d
JOIN memberships m
  ON m.tenant_id = d.tenant_id AND m.user_id = d.user_id
WHERE d.id = $1
  AND d.agent_client_id = $2
  AND d.status = 'active'    -- "granted" in the diagram
  AND m.status = 'active';   -- the missing edge
```

No row means no token (fail closed). In the model, the run guard gains `and s.member == "active"`, and `search` returns `None`.

The issued scope must still be intersected with Mara's *current* permissions and the agent's own limits. In relationship-based terms, the permission path must pass through the live `member` relationship as well as the grant.

A token minted just before removal can live for up to 300 seconds, which meets the requirement. A stricter requirement would need a live check at the API, such as a per-user token version, at the cost of extra load and dependence on that lookup.

### Faded Example

Harbor is invite-only. Acme's users sign in through Acme's IdP. All sign-in checks pass. The callback then runs:

```sql
INSERT INTO memberships (tenant_id, user_id, status)
VALUES ($1, $2, 'active')
ON CONFLICT (tenant_id, user_id)        -- a row already exists
DO UPDATE SET status = 'active';
```

Mara is removed in Harbor, but her IdP account stays enabled.

**Given, step 1:** a `removed` membership returns to `active` only after a new admin invitation.

**Given, step 2:** the login and membership machines, modeled below. No re-invitation occurs in this model.

> [!question] Complete steps 3 to 5  
> **Step 3:** Name the seam.
>
> **Step 4:** Fill blanks A and B, then give the shortest trace.
>
> 
>
```python
S = namedtuple("S", "member removed_once")

def steps(s):
    if s.member == "active":
        yield "admin_removes_mara", s._replace(
            member="removed", removed_once=True)
    # today's callback
    yield "mara_logs_in", ______A______

def is_bad(s):
    return ______B______
```
>
> **Step 5:** Rewrite the callback's database access.

> [!check]- Answer & Why  
> **Seam:** login *writes* a fact that the membership machine owns. Proving who Mara is has been treated as permission to join.
>
> **A:** `s._replace(member="active")`
>
> **B:** `s.removed_once and s.member == "active"`
>
> **Trace** (with `is_bad` replacing the `leaked` test in `search`): `admin_removes_mara`, then `mara_logs_in`.
>
> **Repair:** login only reads.
>
> 
>
```sql
SELECT status FROM memberships WHERE tenant_id = $1 AND user_id = $2;
```
>
> Continue into the tenant only if the result is `active`. A missing row or `removed` is denied. Only the invitation flow creates or reactivates membership. Keep the `removed` row, so the system remembers the removal.
>
> **Why:** authentication does not imply authorization. Disabling the IdP account through IdP-driven deprovisioning is a useful second layer, but Harbor's own removal must hold without it.

### Boundary Conditions & Failure Modes

#### A missing event gives false assurance

> [!question] Add one event  
> Apply only the Step 5 guard from the worked example. A month after removal, an admin invites Mara back with a smaller role, and she accepts. What happens to `d-17`?

> [!check]- Answer & Why  
> **It becomes usable again**, although Mara never consented a second time. The guard sees an active membership and an active grant. Intersecting with her current role limits what it can do, but the old consent has still been revived.
>
> The extra invariant is that a grant ends with the membership under which it was made. Revoke grants in the removal transaction (a group of changes that all take effect together or not at all):
>
> 
>
```sql
BEGIN;
UPDATE memberships SET status = 'removed'
 WHERE tenant_id = $1 AND user_id = $2;
UPDATE delegations SET status = 'revoked'
 WHERE tenant_id = $1 AND user_id = $2;
-- end sessions and refresh families as before
COMMIT;
```
>
> Keep **both** defenses: the cascade ends the grant permanently, and the mint-time guard covers a path that misses the cascade.

#### Where the search can mislead

| Failure | Why it hides bugs | Response |
| --- | --- | --- |
| Check and use modeled as one step | Code may let an event slip between them (time-of-check to time-of-use) | Make them two transitions unless the system really performs them together |
| Only "nice" event orders modeled | Queues can repeat or delay jobs, and users can use two tabs | Add duplicate, delayed, and parallel events |
| Only one tenant or user modeled | Cross-tenant mistakes cannot even be expressed | Start with at least two of each when identities can cross |
| Too many states | Combined states multiply with every part | Keep only facts that affect the violation condition |
| Search returns `None` | It covers only your model | Compare each modeled guard with the real code |

#### Seams that are easy to miss

- **Reuse detection** revokes a refresh token family. It does not by itself revoke access tokens already issued or separately stored grants.
- **Token exchange** (RFC 8693) does not by itself tie the new token's validity to later revocation of the input token. If you need that, your system must provide it.
- **A long-lived internal API key** given to the agent would have no user, no membership guard, and often no expiry. Removing Mara would change nothing about it. "Internal" does not shrink what a leaked or misused key can do. Use a workload identity and just-in-time, short-lived, scoped tokens.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the approved release
>
> - A coding agent, `fix-bot`, can push to branch `release/7`.
> - A manager approves deployment in an approval service. It stores `(branch='release/7', approved_by='dan')` and confirms that Dan did not write the code then on the branch.
> - A CI job (the automated build and deploy pipeline) receives a pipeline-issued identity token containing the repository, environment, branch, and commit hash `sha`.
> - The cloud's token service checks signature, audience, repository, and environment, then issues a 15-minute deploy token.
> - The deploy gate proceeds if an approval exists for the branch.
>
> State the invariant, the seam, a counterexample trace, and the repair.

> [!check]- Answer & Why  
> **Invariant:** production runs only a commit that someone other than its author approved.
>
> **Seam:** the approval was made about specific code, but it is stored against a branch name, which can later point to different code.
>
> **Trace:**
>
> 1. `fix-bot` pushes commit `c1`.
> 2. Dan reviews `c1` and approves `release/7`.
> 3. `fix-bot` pushes `c2`.
> 4. The CI job for `c2` obtains a valid identity token and deploy token.
> 5. The gate finds Dan's branch approval and deploys `c2`.
>
> **Repair:** store the approved `sha`. Before issuing the deploy credential or deploying, require it to equal the verified `sha` claim, and ship only what was built from that commit. Make the approval single-use. Enforce this in a service that the pusher, including pipeline file edits, cannot change.
>
> **Why shorter tokens do not help:** the deploy token is minted after the code has already changed. Its lifetime limits replay, not a stale approval.

> [!question] Problem 2 (transfer): the second tab  
> Mara is an admin of `acme` and an ordinary member of `globex`. Connecting external storage requires admin rights. Harbor then uploads the tenant's nightly export there.
>
> 1. `GET /integrations/storage/start` checks that she is admin of the active tenant, stores `state` and the code verifier in her session, and redirects to the storage provider.
> 2. `POST /session/tenant` with `{"tenant":"globex"}` checks membership and changes `active_tenant`.
> 3. `GET /integrations/storage/callback?code=...&state=...` checks `state`, redeems the code with the verifier, and saves the grant under `session.active_tenant`.
>
> Every listed check is correct. Find the attack or accident, and repair it.

> [!check]- Answer & Why  
> **Trace:** start in `acme`, switch to `globex` in a second tab, then approve with Acme's storage account. The callback saves that grant under `globex`. The next nightly job uploads **Globex data into Acme's storage**.
>
> **Two invariants break:** tenant isolation, and function-level authorization, because a non-admin of `globex` has configured its integration.
>
> **Seam:** the admin check belongs to the tenant at the start, while the write uses the tenant at the end. `state` ties the callback to the same browser session. By itself it says nothing about which tenant the flow was for.
>
> **Repair:**
>
> - At start, save a server-side flow record keyed by `state`, holding user, tenant, verifier, and expiry.
> - At callback, take the tenant from that record, not from `active_tenant`.
> - Re-check that the user is still an active admin of that tenant.
> - Consume the record once.
>
> The re-check covers a second ordering: Mara loses admin rights while the consent screen is open.

### Retention Anchors

**Decision triggers**

- "This happens later" (queue, schedule, redirect, approval, refresh): ask what can change in between.
- "Already checked earlier": find who owns the fact and whether this is a copy.
- "Removed" or "revoked": list every route that can still **mint new** authority, not only tokens already issued.

**Procedure**

1. Write the violation condition.
2. Draw each machine.
3. Mark the seams: owner, reader, live or copy.
4. Search event orders and record the shortest counterexample.
5. Guard the point of use, cascade the change where authority must end, and search again. Keep the trace as a negative test case.

**Invariants to probe**

- Authority does not outlive its source beyond the stated latency.
- A flow finishes for the same user and tenant it started with.
- An approval applies only to the exact thing approved.
- Authentication never changes authorization state unless a policy explicitly grants that.

**Error traps**

- Every protocol passes, so the system passes.
- Short-lived tokens alone solve revocation.
- Revoking tokens also revokes grants.
- A tenant predicate proves the caller should be in that tenant.
- An empty search result proves the system secure.
