## Role Chains and Reachability

### Advance Organizer

**Goal.** Given one starting principal and a bundle of IAM policy documents, list **every** identity and resource that principal can eventually reach, with the chain of steps that reaches each one.

**Refresher (ch06.it01).** In a policy graph, identities and resources are nodes, a **can-become** edge means one identity can obtain another's powers, and a **can-control** edge means an identity can act on a resource.

**When to use this.** Run it whenever you must answer "if an attacker holds *this* credential, what can they get?" In ch03.it01 you traced one breakout path as precondition → action → gain. Here the final gain of such a path, a credential, becomes the starting point for a search over *all* paths.

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| **Transitive reachability** | A node is reachable if a chain of edges of *any length* leads to it. If A can become B, and B can become C, an attacker holding A does both steps in order and holds C. |
| **Worklist search** | A bookkeeping method: keep a to-do list of identities you have reached but not yet examined, and continue until the list is empty. |
| **High-value target nodes** | The nodes whose compromise would cause serious damage, such as backups, signing keys and administrator roles. Mark them **before** searching. |

One edge is often called one **hop**.

> [!question] Entry Prediction  
> An attacker runs code inside a build job that holds the key for `user/ci-build`. That user's whole policy is below. It has no wildcards (`*`) and never mentions the customer backup store.
>
> 
>
```json
[
  {"Effect":"Allow","Action":["store:PutObject"],"Resource":["store/build-artifacts"]},
  {"Effect":"Allow","Action":["role:Assume"],"Resource":["role/deploy"]}
]
```
>
> Can the attacker delete customer backups? Choose **yes**, **no** or **cannot tell**, and name what else you would need to read.

> [!check]- Answer & Why  
> **Cannot tell** from this document. A policy lists only the direct grants of **one** node. The second statement is a doorway: you must read `role/deploy`'s trust policy and permissions, then those of anything `role/deploy` can become, and so on.
>
> Answering "no" treats a list of one-hop permissions as a list of everything reachable. In the bundle below, the answer turns out to be **yes**.

---

### Conceptual Why + Worked Example

#### Where the starting node comes from

```yaml
jobs:
  build:
    runs-on: build-runner
    env:
      CLOUD_ACCESS_KEY: ${{ secrets.CI_BUILD_KEY }}   # key of user/ci-build
    steps:
      - run: ./build.sh                               # can read that variable
```

Any code that runs in this job can read `CLOUD_ACCESS_KEY`. It is a bearer credential, so whoever copies it *is* `user/ci-build` to the cloud API. That is the start node.

#### The policy bundle

The syntax is a simplified, vendor-neutral model. Everything is in one account, with no permission boundaries, organization guardrails or session restrictions.

```json
{
  "user/ci-build": {
    "allow": [
      {"Action":"store:PutObject", "Resource":["store/build-artifacts"]},
      {"Action":"role:Assume",     "Resource":["role/deploy"]}
    ]
  },
  "role/deploy": {
    "trusts": ["user/ci-build", "role/log-reader"],
    "allow": [
      {"Action":"role:Assume", "Resource":["role/log-reader","role/restore","role/org-admin"]},
      {"Action":"secret:Read", "Resource":["secret/app-config"]}
    ]
  },
  "role/log-reader": {
    "trusts": ["role/deploy"],
    "allow": [
      {"Action":"store:GetObject", "Resource":["store/app-logs"]},
      {"Action":"secret:Read",     "Resource":["secret/backup-key"]},
      {"Action":"role:Assume",     "Resource":["role/deploy"]}
    ]
  },
  "role/restore": {
    "trusts": ["role/deploy"],
    "allow": [{"Action":"store:GetObject", "Resource":["store/customer-backups"]}]
  },
  "role/org-admin": {
    "trusts": ["role/break-glass"],
    "allow": [{"Action":"org:Administer", "Resource":["org/root"]}]
  },
  "user/backup-bot": {
    "allow": [{"Action":["store:GetObject","store:DeleteObject"], "Resource":["store/customer-backups"]}]
  },
  "secretContents": {
    "secret/app-config": "feature flags only",
    "secret/backup-key": "access key for user/backup-bot"
  }
}
```

`trusts` is shorthand for the role trust policy: who may assume the role.

#### Two ways to gain an identity in this unit

| Edge | Exists only if |
| --- | --- |
| A **can-become** role B | A's effective permissions allow `role:Assume` on B, **and** B's trust policy names A |
| A **can-become** B through a secret | A can read a secret, **and** that secret holds a working credential for B |

#### The procedure

1. **Mark targets.** Here they are `store/customer-backups` and `role/org-admin`.
2. **Initialize.** Put the start node in two places: the **Reached** set (everything found) and the **Worklist** (identities still to examine).
3. **Take one** identity off the worklist.
4. **Expand it fully.** Evaluate each grant with your ordered checklist (explicit deny, ceilings, then allow). Record every edge that passes and the evidence for it.
5. **Add only new identities** to Reached and the worklist. If the identity is already there, still record the edge.
6. **Repeat** from step 3 until the worklist is empty.

#### Why this finds everything, and why it stops

- **Nothing is missed.** Suppose some chain leads from the start to a node. Expanding the start finds the chain's first hop and puts it on the worklist. Everything on the worklist is eventually expanded, which finds the second hop, and so on to the end.
- **It stops.** The bundle has a finite number of identities, and each enters the worklist only once. Loops therefore cannot run forever.
- **Reached only grows.** Becoming a new role does not make the attacker forget the earlier key. Their total power is everything held by **all** reached identities.

#### The trace

This trace takes the oldest worklist entry first. A different order changes when nodes are discovered, but not the final set.

| Round | Expand | Findings and reason | Worklist afterward |
| --- | --- | --- | --- |
| 0 | none | Start | `ci-build` |
| 1 | `ci-build` | Becomes `deploy` ✓ (allow and trust). Writes `build-artifacts`. | `deploy` |
| 2 | `deploy` | Becomes `log-reader` ✓ and `restore` ✓. `org-admin` ✗: allowed by the caller, but not trusted. `app-config` holds no credential. | `log-reader`, `restore` |
| 3 | `log-reader` | Becomes `deploy` ✓ (already reached, so record but do not add). Reads `app-logs`. Reads `backup-key`, so becomes `backup-bot` ✓. | `restore`, `backup-bot` |
| 4 | `restore` | Reads `customer-backups` ★ | `backup-bot` |
| 5 | `backup-bot` | Reads **and deletes** `customer-backups` ★ | empty: stop |

```mermaid
flowchart LR
    ci["user/ci-build (START)"]
    dep["role/deploy"]
    log["role/log-reader"]
    res["role/restore"]
    bot["user/backup-bot"]
    adm["role/org-admin (HIGH VALUE, not reached)"]
    data[("store/customer-backups (HIGH VALUE)")]

    ci -->|"assume"| dep
    dep -->|"assume"| log
    dep -->|"assume"| res
    log -->|"assume, loops back"| dep
    log -->|"read secret/backup-key"| bot
    res -->|"read"| data
    bot -->|"read and delete"| data
    dep -.->|"no edge: not trusted"| adm
```

#### Read the result

Reached identities: `ci-build`, `deploy`, `log-reader`, `restore`, `backup-bot`.

Two paths hit a high-value node:

- **Path A (read):** `ci-build` → `deploy` → `restore` → backups
- **Path B (read and delete):** `ci-build` → `deploy` → `log-reader` → *secret* → `backup-bot` → backups

**Finding one path does not finish the search.** Path A appears first, in round 4. Stopping there would report "backups can be read" and miss that they can also be **destroyed**.

**Distance is not protection.** `ci-build`'s policy never names `backup-bot` or the backup store, yet both are reachable. There is also no wildcard anywhere, so removing wildcards would have changed nothing.

Path B in ch03 notation:

| Precondition | Action | Gain |
| --- | --- | --- |
| Code runs in the build job | Read `CLOUD_ACCESS_KEY` | `ci-build` |
| `ci-build` is allowed and trusted | Assume `deploy` | `deploy` session |
| `deploy` is allowed and trusted | Assume `log-reader` | `log-reader` session |
| `secret:Read` on `backup-key` | Read the secret | `backup-bot` |
| `DeleteObject` on backups | Delete objects | Backups destroyed |

**Cut points.** Removing only `deploy` → `restore` leaves Path B. Removing only the secret read leaves Path A. Removing `ci-build` → `deploy` cuts both but stops the pipeline from deploying. If the pipeline needs neither `restore` nor the backup key, remove both of those grants, then **rerun the search**. Reached should be `ci-build`, `deploy`, `log-reader`, with no ★ nodes.

---

### Faded Example

A pod receives a cloud key through its manifest:

```yaml
containers:
  - name: report
    image: registry.example/report:1.4
    env:
      - name: CLOUD_ACCESS_KEY
        valueFrom:
          secretKeyRef: {name: report-key, key: key}   # key of user/report-job
```

The policies follow. One account, no boundaries, guardrails or session restrictions.

```json
{
  "user/report-job": {"allow": [{"Action":"role:Assume","Resource":["role/reporter"]}]},
  "role/reporter": {
    "trusts": ["user/report-job"],
    "allow": [
      {"Action":"store:GetObject","Resource":["store/reports"]},
      {"Action":"role:Assume","Resource":["role/metrics","role/maintenance"]}
    ],
    "deny": [{"Action":"role:Assume","Resource":["role/maintenance"]}]
  },
  "role/metrics": {
    "trusts": ["role/reporter"],
    "allow": [{"Action":"secret:Read","Resource":["secret/ops-key"]}]
  },
  "role/maintenance": {
    "trusts": ["role/reporter","user/ops-bot"],
    "allow": [{"Action":"db:Delete","Resource":["db/orders"]}]
  },
  "user/ops-bot": {"allow": [{"Action":"role:Assume","Resource":["role/maintenance"]}]},
  "secretContents": {"secret/ops-key": "access key for user/ops-bot"}
}
```

High-value target: `db/orders`.

> [!question] Complete rounds 3 onward
>
| Round | Expand | Findings and reason | Worklist afterward |
| --- | --- | --- | --- |
| 0 | none | Start | `report-job` |
| 1 | `report-job` | Becomes `reporter` ✓ | `reporter` |
| 2 | `reporter` | Becomes `metrics` ✓. `maintenance` ✗: explicit deny. Reads `reports`. | `metrics` |
| 3 | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ |
>
> Then state whether `db/orders` is reachable, and by which chain.

> [!check]- Answer & Why
>
| Round | Expand | Findings and reason | Worklist afterward |
| --- | --- | --- | --- |
| 3 | `metrics` | Reads `ops-key`, so becomes `ops-bot` ✓ | `ops-bot` |
| 4 | `ops-bot` | Becomes `maintenance` ✓ (allow and trust) | `maintenance` |
| 5 | `maintenance` | Deletes `db/orders` ★ | empty: stop |
>
> **Reachable:** `report-job` → `reporter` → `metrics` → *secret* → `ops-bot` → `maintenance` → delete `db/orders`.
>
> **Why the deny did not help:** it is attached to `reporter`, so it limits requests made **as `reporter`**. By the time the attacker assumes `maintenance`, they are `ops-bot`, and that deny is not evaluated. An explicit deny removes an edge, not a destination.

---

### Boundary Conditions & Failure Modes

#### Limits do not automatically follow the attacker

| Control | How to apply it during the search |
| --- | --- |
| Deny or boundary on an identity | Applies to that identity, not to a different identity it later becomes |
| Organization guardrail | Applies at every hop made by a principal it covers |
| Deny on a resource-attached policy | Applies to whichever requests it matches, however the attacker got there |
| Session restriction | Chosen by whoever starts the session, so an optional one used by your pipeline does not bind an attacker who starts their own |

#### Ways the search gives a wrong answer

- **Missing documents.** Resource-attached policies can grant access that no identity policy mentions. Read both.
- **Unknown secret contents.** Policies show who can read a secret, not what is inside it. If you cannot verify the contents, label that hop **unverified** and report it. Do not silently drop it.
- **Unevaluated conditions.** Test each condition against values an attacker could produce. If the bundle cannot settle it, keep the edge and label it unverified.
- **Patterns in names.** Expand a pattern against every matching node, and recheck when nodes are added.
- **Different provider rules.** This unit requires both caller permission and role trust. Some providers, in some same-account cases, accept a trust policy naming the caller as sufficient by itself. Confirm the rule for your provider, or you may miss edges.
- **Missing edge kinds.** This unit covers role assumption and stored credentials. Other kinds of edges exist, including those in the next unit on compute. A clean result means "nothing found with these edge kinds."

#### Too small a starting set

A container shares the host's kernel and is not isolated like a virtual machine with its own guest kernel. If your ch03 analysis finds a breakout, the attacker may collect other workloads' credentials from that host. Start the worklist with **every** identity obtained.

Scanning the base image for known vulnerabilities does not change this graph. The scan checks software in an image, not what the job's credential can reach.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted search  
> Start: `user/intern-tool`. All nodes are in one account. A role assumption needs caller permission **and** trust. A resource-attached allow is sufficient by itself unless something denies the request.
>
| Node | Trusts | Grants |
| --- | --- | --- |
| `user/intern-tool` | not a role | Assume `viewer`. **Permission boundary:** only `role:Assume` and `store:GetObject` |
| `role/viewer` | `intern-tool`, `auditor` | Read `store/docs`; assume `support` |
| `role/support` | `viewer` | Assume `auditor`, `billing` |
| `role/auditor` | `support` | Assume `viewer`; read `secret/release-signer` |
| `role/billing` | `finance-admin` | `payment:Send` |
>
> `store/payroll` has a resource-attached policy allowing `role/auditor` to `store:GetObject`.  
> `secret/release-signer` holds a software signing key, not a cloud login.  
> High-value targets: `secret/release-signer`, `store/payroll`, `role/billing`.
>
> List each worklist round, the targets reached, and **one** assume grant to remove that protects all reached targets.

> [!check]- Answer & Why
>
| Round | Expand | Findings | Worklist afterward |
| --- | --- | --- | --- |
| 1 | `intern-tool` | `viewer` ✓ | `viewer` |
| 2 | `viewer` | `support` ✓; reads `docs` | `support` |
| 3 | `support` | `auditor` ✓; `billing` ✗ (not trusted) | `auditor` |
| 4 | `auditor` | `viewer` ✓ (already reached); reads `release-signer` ★ and `payroll` ★ | empty |
>
> **Reached targets:** `release-signer` and `payroll`, both three role hops away. `billing` is not reached.
>
> **Why the boundary did not protect the secret:** it limits `intern-tool`. The secret is read by `auditor`, which has no such boundary.
>
> **Why `payroll` is easy to miss:** `auditor`'s own grants never mention it. The edge is written on the resource.
>
> **Cut:** remove `support`'s permission to assume `auditor`. It is the only way into `auditor`, and it leaves the earlier hops intact. Rerun: Reached identities are `intern-tool`, `viewer`, `support`.

> [!question] Problem 2: Transfer to cluster permissions  
> An attacker holds the token of service account `ci/runner`. A teammate runs this permission query, gets `no`, and declares the production database secret safe:
>
> 
>
```bash
kubectl auth can-i get secret/db-root -n prod \
  --as=system:serviceaccount:ci:runner
```
>
> These are all the relevant grants, each given by a Role and RoleBinding:
>
| Subject | Namespace of the grant | Rule |
| --- | --- | --- |
| `ci/runner` | `ci` | `get` on `secrets` |
| `ci/deployer` | `prod` | `impersonate` on `serviceaccounts`, name `maintainer` |
| `prod/maintainer` | `prod` | `get` on `secrets`, name `db-root` |
>
> Secret `deployer-token` in namespace `ci` holds a valid token for `ci/deployer`. Is the teammate right?

> [!check]- Answer & Why  
> **No.** The query answers whether `runner` can do this **directly**. It does not search chains.
>
| Round | Expand | Findings | Worklist afterward |
| --- | --- | --- | --- |
| 1 | `ci/runner` | Reads `deployer-token`, so becomes `ci/deployer` | `ci/deployer` |
| 2 | `ci/deployer` | Impersonates `prod/maintainer` | `prod/maintainer` |
| 3 | `prod/maintainer` | Reads `prod/db-root` ★ | empty |
>
> The syntax changed, but the method did not. Secret reading and `impersonate` are both can-become edges. These role rules only add permissions, so a missing direct grant to `runner` blocks nothing further down the chain.
>
> **A probe that can fail on the first link:** `kubectl auth can-i get secret/deployer-token -n ci --as=system:serviceaccount:ci:runner` should answer `no` after the fix. It currently answers `yes`. Then rerun the whole search to check for other routes.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A credential an attacker could obtain | Make its identity a start node |
| `role:Assume` | Read the target's trust policy, then expand the target |
| Permission to read a secret | Ask whose credential is inside |
| "That identity has no permission for it" | Ask what it can **become** |
| A first path to a target | Record it and keep going |

**Invariants of a correct search**

- Every reached node has a recorded edge and evidence leading to it (except the start).
- Every identity on the worklist is expanded exactly once.
- Edges into already-reached nodes are still recorded.
- You stop only when the worklist is **empty**.

**Error traps**

- "It is two hops away, so it is out of reach." The attacker simply makes two requests.
- "I found the path, so I am done." Other paths may survive your fix or grant more damage.
- "There are no wildcards, so there is no escalation." Exact names can form a chain.
- "This identity is denied, so the target is safe." Another reachable identity may not be.
