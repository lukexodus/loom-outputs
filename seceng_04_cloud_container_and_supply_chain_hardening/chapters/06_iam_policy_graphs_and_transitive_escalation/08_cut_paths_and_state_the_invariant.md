## Cut Paths and State the Invariant

### Advance Organizer

**Goal.** You will rewrite policies so that an application's necessary requests still succeed and every route to a powerful role is closed. You will then show both facts with evidence.

**When this applies.** You have a policy graph, and a search shows that a low-value starting identity can reach a high-value target.

**Prerequisite refreshers**

- **Cross-account trust:** a role's trust policy says who may become it, and a caller-binding condition stops a trusted intermediary from being misused (the confused deputy).
- **Pod and node to cloud role:** code in a pod can use the pod's mapped cloud role, and may also obtain the node's role if the metadata endpoint or a breakout allows it.
- **No wildcards, still administrator:** a policy that names every action exactly can still lead to full control through other roles.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Permission set derived from required calls** | The list of grants you build from the requests the application must make, not from what it happens to have now |
| **Edge cut by scoping or guardrail** | Closing one step of a route, either by narrowing a grant (scoping) or by denying the request in an organization-wide ceiling (guardrail) |
| **Non-reachability invariant** | A written statement that no chain of allowed requests leads from the start to the target, with a test that could prove it false |

#### The bundle used throughout

The pod is already hardened:

```yaml
apiVersion: v1
kind: Pod
metadata: {name: invoice-worker, namespace: billing}
spec:
  serviceAccountName: invoice-worker   # mapped to role/invoice-worker
  containers:
  - name: worker
    image: registry.example/invoice-worker@sha256:9f2c...
    securityContext:
      runAsNonRoot: true
      runAsUser: 10001
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: ["ALL"]}
      seccompProfile: {type: RuntimeDefault}
```

A network policy blocks the metadata endpoint. So an attacker with a foothold in this pod starts with `role/invoice-worker` only.

The worker's current policy contains no wildcard actions:

```json
{"Statement": [
  {"Sid": "Jobs", "Effect": "Allow",
   "Action": ["queue:ReceiveMessage", "queue:DeleteMessage"],
   "Resource": "queue/invoice-jobs"},
  {"Sid": "Files", "Effect": "Allow",
   "Action": ["storage:GetObject", "storage:PutObject"],
   "Resource": ["bucket/invoices-in/*", "bucket/invoices-out/*"]},
  {"Sid": "Launch", "Effect": "Allow",
   "Action": "compute:RunTask", "Resource": "task/render"},
  {"Sid": "Pass", "Effect": "Allow",
   "Action": "roles:PassRole",
   "Resource": ["role/render-job", "role/report-export"]},
  {"Sid": "Patch", "Effect": "Allow",
   "Action": "functions:UpdateCode", "Resource": "function/thumbnailer"}
]}
```

The rest of the bundle:

| Item | Facts |
| --- | --- |
| `role/render-job` | Reads pending invoices and writes results. The compute service may use it. |
| `role/report-export` | May `roles:AssumeRole` on `role/platform-admin`. The compute service may use it. |
| `function/thumbnailer` | Runs as `role/media-ops` |
| `role/media-ops` | May `functions:UpdateCode` on `function/nightly-admin` |
| `function/nightly-admin` | Runs as `role/platform-admin` |
| `role/platform-admin` | **Target.** Trust policy names `role/report-export` and `user/oncall` |
| `user/oncall` | A human identity that may assume `role/platform-admin` |

`compute:RunTask` lets the caller choose the command and the role the task runs as, limited to roles the caller may pass. No code is loaded from the invoice buckets. No guardrail exists yet.

**Evaluation rules used in this unit** (real providers differ in details):

1. A matching Deny anywhere that applies ends in **explicit deny**.
2. Every ceiling present must allow the request.
3. A grant must allow it. Otherwise the result is **implicit deny**.
4. Assuming a role also requires its trust policy to name the caller.

> [!question] Entry Prediction  
> A teammate sees that `role/report-export` can assume `role/platform-admin`. Their fix is to attach this to the worker:
>
> 
>
```json
{"Effect": "Deny", "Action": "roles:AssumeRole", "Resource": "role/platform-admin"}
```
>
> An explicit deny beats every allow. Which routes from the worker to `platform-admin` remain open?

> [!check]- Answer & Why  
> **Both routes remain open.**
>
> - Route 1: the worker passes `report-export` to a task. **`report-export`** then makes the AssumeRole call. The deny is attached to the worker, so it is never consulted for that request.
> - Route 2: the worker replaces the thumbnailer's code, which runs as `media-ops`, which replaces the nightly function's code, which runs as `platform-admin`. **Nobody calls AssumeRole at all.**
>
> A deny tests one request made by one principal. Once an attacker holds another identity's credentials, that identity's policies apply instead. Recall from the first chapter that permissions attach to an identity, and credentials prove which identity is asking.

---

### Conceptual Why + Worked Example

#### Why cutting works

An **edge** means "the holder of identity P can become identity Q". It is open only if every request it needs is allowed:

$$
\text{edge open} = \text{allowed}(r_1) \land \dots \land \text{allowed}(r_n)
$$

So denying **any one** of those requests cuts that edge. Passing a role to a task needs both `PassRole` and `RunTask`, so removing either one is enough.

A target stays reachable if **any** route survives. You therefore need at least one cut on **every** route. With start $s$ and target set $T$, the goal is:

$$
\text{Reach}(s) \cap T = \varnothing
$$

In words: nothing you can reach from $s$ is a target.

There are two ways to cut:

| Tool | How it denies | Strength | Weakness |
| --- | --- | --- | --- |
| **Scoping** | Removes or narrows the allow, giving an implicit deny | Keeps the identity small | A grant added later can reopen the edge |
| **Guardrail** | Explicit deny in a ceiling over all principals | Survives later grants | Can lock out legitimate users if the exception list is wrong |

#### The procedure

**Search → Derive → Rewrite → Guard → Search again → Probe**

#### Step 1: Search the current graph

*Why:* you cannot show a route is closed unless you first recorded that it existed.

| Take from worklist | New identities found | Worklist afterwards |
| --- | --- | --- |
| invoice-worker | render-job, report-export, media-ops | render-job, report-export, media-ops |
| render-job | none | report-export, media-ops |
| report-export | platform-admin | media-ops, platform-admin |
| media-ops | none new (platform-admin already found) | platform-admin |
| platform-admin | **target** | empty |

```mermaid
graph LR
  IW["invoice-worker (start)"] -->|"PassRole + RunTask"| RJ["render-job"]
  IW -->|"PassRole + RunTask"| RE["report-export"]
  IW -->|"UpdateCode thumbnailer"| MO["media-ops"]
  RE -->|"AssumeRole"| PA["platform-admin (target)"]
  MO -->|"UpdateCode nightly-admin"| PA
```

#### Step 2: Derive the permission set from required calls

*Why:* the current policy records history. The application's code and observed behavior record need.

| Required call | Resource | Evidence |
| --- | --- | --- |
| Receive and delete messages | `queue/invoice-jobs` | Main processing loop |
| Read an invoice | `bucket/invoices-in/pending/*` | Every read path in the code starts with `pending/` |
| Write a result | `bucket/invoices-out/*` | Output function |
| Launch a render task | `task/render` | Render path |
| Pass the task's role | `role/render-job`, to compute only | Render path names this role |

No required call passes `report-export` or updates the thumbnailer.

A common shortcut is to **delete permissions until something breaks**. It fails in three ways:

- A test only exercises the code paths it runs. A month-end call can break weeks later.
- Some dangerous permissions are required. `PassRole` cannot be deleted here; it must be narrowed.
- "Nothing broke" says nothing about whether a route to the target is closed.

#### Step 3: Rewrite the grants from the table

```json
{"Statement": [
  {"Sid": "ConsumeJobs", "Effect": "Allow",
   "Action": ["queue:ReceiveMessage", "queue:DeleteMessage"],
   "Resource": "queue/invoice-jobs"},
  {"Sid": "ReadPending", "Effect": "Allow",
   "Action": "storage:GetObject",
   "Resource": "bucket/invoices-in/pending/*"},
  {"Sid": "WriteResults", "Effect": "Allow",
   "Action": "storage:PutObject",
   "Resource": "bucket/invoices-out/*"},
  {"Sid": "LaunchRender", "Effect": "Allow",
   "Action": "compute:RunTask", "Resource": "task/render"},
  {"Sid": "PassRenderRoleOnly", "Effect": "Allow",
   "Action": "roles:PassRole", "Resource": "role/render-job",
   "Condition": {"StringEquals": {"roles:PassedToService": "compute"}}}
]}
```

*Why each change:* reads are limited to the prefix in use. `PassRole` names one role and one receiving service. The `Patch` statement is gone because no required call supports it.

#### Step 4: Guard the target's doors

*Why:* scoping fixed the worker, but `report-export` and `media-ops` still lead to the target if either is compromised another way.

List every **door** into the target: assume it, pass it to a service, change its trust policy or attached policies, create credentials for it, and change code that runs as it. The owners confirm that only `user/oncall` needs these doors.

```json
{"Statement": [
  {"Sid": "Ceiling", "Effect": "Allow", "Action": "*", "Resource": "*"},
  {"Sid": "GuardAdminRole", "Effect": "Deny",
   "Action": ["roles:AssumeRole", "roles:PassRole", "roles:UpdateTrustPolicy",
              "roles:AttachPolicy", "roles:CreateCredential"],
   "Resource": "role/platform-admin",
   "Condition": {"StringNotEquals": {"caller:Principal": "user/oncall"}}},
  {"Sid": "GuardAdminCode", "Effect": "Deny",
   "Action": "functions:UpdateCode", "Resource": "function/nightly-admin",
   "Condition": {"StringNotEquals": {"caller:Principal": "user/oncall"}}}
]}
```

The `Ceiling` statement **grants nothing**. A ceiling only limits what grants can do.

#### Step 5: Search again over all the new policies

Take `invoice-worker`: it finds only `render-job`. Take `render-job`: it finds nothing. The worklist is empty.

$$
\text{Reach} = \{\text{invoice-worker},\ \text{render-job}\}
$$

```mermaid
graph LR
  IW["invoice-worker (start)"] -->|"required, kept"| RJ["render-job"]
  IW -.->|"CUT: scoping"| RE["report-export"]
  IW -.->|"CUT: scoping"| MO["media-ops"]
  RE -.->|"CUT: guardrail"| PA["platform-admin (target)"]
  MO -.->|"CUT: guardrail"| PA
```

The edge to `render-job` remains because the application needs it. The invariant does **not** require zero edges. It requires that no edge sequence reaches the target.

#### Step 6: Record the probes

A **probe** is a test that can fail. Use the provider's built-in permission query for each identity, or attempt the request in a test copy. Do not try a destructive request such as `UpdateCode` against a live function, because if your fix is wrong it will succeed.

| # | Principal | Request | Expected | Deciding rule |
| --- | --- | --- | --- | --- |
| A1 | invoice-worker | Receive and delete on `invoice-jobs` | Allow | ConsumeJobs |
| A2 | invoice-worker | GetObject `invoices-in/pending/42.pdf` | Allow | ReadPending |
| A3 | invoice-worker | PutObject `invoices-out/42.pdf` | Allow | WriteResults |
| A4 | invoice-worker | RunTask `task/render`, passing `render-job` | Allow | LaunchRender and PassRenderRoleOnly |
| A5 | user/oncall | AssumeRole `platform-admin` | Allow | Grant and trust; guardrail exception |
| D1 | invoice-worker | PassRole `report-export` | Implicit deny | No matching grant |
| D2 | invoice-worker | UpdateCode `thumbnailer` | Implicit deny | No matching grant |
| D3 | report-export | AssumeRole `platform-admin` | Explicit deny | GuardAdminRole |
| D4 | media-ops | UpdateCode `nightly-admin` | Explicit deny | GuardAdminCode |

**Full trace of D3:** the guardrail Deny matches the action and resource. The caller is not `user/oncall`, so the condition is true. The result is explicit deny, and evaluation stops.

**The invariant, as written in a report:**

> Under this version of the policies, no chain of allowed requests leads from `role/invoice-worker` to `role/platform-admin`. Assumes: no container breakout, metadata endpoint blocked, `user/oncall` not reachable. Evidence: search result, probes A1–A5 and D1–D4.

---

### Faded Example

A `log-shipper` workload has this policy:

```json
{"Statement": [
  {"Effect": "Allow", "Action": "storage:PutObject", "Resource": "bucket/ops-data/*"},
  {"Effect": "Allow", "Action": "functions:Invoke", "Resource": "function/log-index"},
  {"Effect": "Allow", "Action": "roles:CreateCredential", "Resource": "role/backup-runner"}
]}
```

Facts:

- Required calls: write `bucket/ops-data/logs/<date>.gz`, and invoke `function/log-index`.
- `role/backup-runner` may assume the target, `role/db-admin`. The target's trust policy names `backup-runner` and `user/dba`.
- `function/restore` runs as `role/db-admin` and loads its code from `bucket/ops-data/code/restore.zip` each time it starts.
- `log-index` can only read logs, and it takes no instructions from its caller.
- `role/release` is the only identity that should update the restore code. Neither it nor `user/dba` is reachable from `log-shipper`.

> [!question] Fill the gaps  
> New worker policy:
>
> 
>
```json
{"Statement": [
  {"Effect": "Allow", "Action": "storage:PutObject", "Resource": "___(1)___"},
  {"Effect": "Allow", "Action": "functions:Invoke", "Resource": "function/log-index"}
]}
```
>
> Guardrail (the ceiling's Allow statement is omitted here):
>
> 
>
```json
{"Statement": [
  {"Effect": "Deny", "Action": "roles:AssumeRole", "Resource": "role/db-admin",
   "Condition": {"StringNotEquals": {"caller:Principal": "user/dba"}}},
  {"Effect": "Deny", "Action": "___(2)___", "Resource": "___(3)___",
   "Condition": {"StringNotEquals": {"caller:Principal": "role/release"}}}
]}
```
>
> (4) What is Reach(log-shipper) afterwards?  
> (5) Give two probes that must be denied, with the type of denial.  
> (6) Would the AssumeRole deny alone have been enough?

> [!check]- Answer & Why
>
> 1. `bucket/ops-data/logs/*`. The write permission is required, but its old scope included the restore code.
> 2. `storage:PutObject`.
> 3. `bucket/ops-data/code/*`. This protects the code even if someone later widens a storage grant.
> 4. `{log-shipper}`. Invoking `log-index` only triggers existing code, so it does not let you become its role.
> 5. `log-shipper` PutObject on `ops-data/code/restore.zip` gives an **explicit** deny (guardrail). `log-shipper` CreateCredential on `backup-runner` gives an **implicit** deny (grant removed). Also confirm that both required calls still succeed.
> 6. **No.** Writing the restore code reaches `db-admin` without any AssumeRole call. The old policy's storage grant was a code-replacement edge, even though it never mentioned functions.
>
> A full door list for `db-admin` would also guard passing the role, changing its trust or policies, creating its credentials, and `functions:UpdateCode` on `restore`.

---

### Boundary Conditions & Failure Modes

The invariant is only as true as the graph behind it.

| Failure | Why the conclusion breaks | Response |
| --- | --- | --- |
| Wrong starting set | A breakout or an open metadata endpoint gives the attacker more identities | Add those identities to the start and search again |
| Missing edge | Code loaded from storage, scheduled launches, or grants written on the resource were left out | For each target, ask who can change what runs as it |
| Ceiling does not apply | Some providers exempt certain accounts, service roles, or outside principals from guardrails | Check the exemptions; scope the grant or trust policy too |
| Resource-attached grant | In some providers it can allow access that a permission boundary does not limit | Inventory resource policies and check the provider's evaluation rules |
| Stale result | Any later policy, trust, or function change can add an edge | Rerun the search and probes on every change |
| Damage already done | A cut stops future requests but does not undo replaced code or created credentials | Inspect and revoke them |
| A required call is itself a door | The app truly needs to change code that runs as a powerful role | Scoping cannot cut it; reduce that role's power or redesign the task |
| Incomplete required list | A rare legitimate call is now denied | Check denial logs, confirm the need, then add that one grant |

#### A container is not a virtual machine

Check the running process, not only the intended manifest:

```text
$ grep -E '^(CapEff|NoNewPrivs|Seccomp):' /proc/1/status
CapEff:     000001ffffffffff
NoNewPrivs: 0
Seccomp:    0
```

This process has all 41 capabilities (bits 0–40) and no system-call filter. It shares the host's kernel, so a breakout could put the node's role in the attacker's hands.

A hardened non-root process typically shows `CapEff` of all zeros, `NoNewPrivs: 1`, and `Seccomp: 2`, which means a filter is active. That narrows the attack surface, but the kernel is still shared. State it as an assumption of your invariant.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> `role/etl-runner` has this policy:
>
> 
>
```json
{"Statement": [
  {"Effect": "Allow", "Action": "storage:GetObject", "Resource": "bucket/raw/*"},
  {"Effect": "Allow", "Action": "storage:PutObject", "Resource": "bucket/warehouse/*"},
  {"Effect": "Allow", "Action": "compute:RunTask", "Resource": "task/transform"},
  {"Effect": "Allow", "Action": "roles:PassRole",
   "Resource": ["role/transform", "role/schema-migrator"]},
  {"Effect": "Allow", "Action": "policy:CreatePolicyVersion",
   "Resource": "policy/transform-access"}
]}
```
>
> - `policy/transform-access` is attached to `role/transform`. A new version of it takes effect at once.
> - The compute service may use both passable roles. The caller chooses the task's command and role.
> - `role/schema-migrator` controls the database. `function/db-maintenance` runs as it.
> - The code reads `raw/daily/`, writes `warehouse/daily/`, and launches the transform task with `role/transform`. Policy versions were created once, by hand, during setup.
> - Only `user/dba` should use the migrator's doors. Only `role/release` should edit the transform policy. Neither is reachable from `etl-runner`.
>
> (a) Find the routes and name the targets.  
> (b) A colleague adds only a Deny on passing `schema-migrator` to `etl-runner`. Is that enough?  
> (c) Write the new grants and guardrail.  
> (d) State the reach set and the invariant.  
> (e) List your probes.

> [!check]- Answer & Why  
> **(a)** There are two routes.
>
> 1. Pass `schema-migrator` to a task, and become it.
> 2. Write a new version of `transform-access` granting anything, then pass `transform` to a task. This is a **composite escalation**: each permission looks limited, but together they give attacker-chosen power.
>
> Targets: `schema-migrator`, and `transform` carrying an attacker-written policy.
>
> **(b)** No. It cuts route 1 only. Route 2 never passes `schema-migrator`.
>
> **(c)** Grants:
>
> 
>
```json
{"Statement": [
  {"Effect": "Allow", "Action": "storage:GetObject", "Resource": "bucket/raw/daily/*"},
  {"Effect": "Allow", "Action": "storage:PutObject", "Resource": "bucket/warehouse/daily/*"},
  {"Effect": "Allow", "Action": "compute:RunTask", "Resource": "task/transform"},
  {"Effect": "Allow", "Action": "roles:PassRole", "Resource": "role/transform",
   "Condition": {"StringEquals": {"roles:PassedToService": "compute"}}}
]}
```
>
> Guardrail:
>
> 
>
```json
{"Statement": [
  {"Effect": "Allow", "Action": "*", "Resource": "*"},
  {"Effect": "Deny",
   "Action": ["roles:AssumeRole", "roles:PassRole", "roles:UpdateTrustPolicy",
              "roles:AttachPolicy", "roles:CreateCredential"],
   "Resource": "role/schema-migrator",
   "Condition": {"StringNotEquals": {"caller:Principal": "user/dba"}}},
  {"Effect": "Deny", "Action": "functions:UpdateCode",
   "Resource": "function/db-maintenance",
   "Condition": {"StringNotEquals": {"caller:Principal": "user/dba"}}},
  {"Effect": "Deny", "Action": "policy:CreatePolicyVersion",
   "Resource": "policy/transform-access",
   "Condition": {"StringNotEquals": {"caller:Principal": "role/release"}}}
]}
```
>
> **(d)** Reach = `{etl-runner, transform}`, with `transform` holding its reviewed policy. Invariant: under these policy versions, no allowed chain from `etl-runner` reaches `schema-migrator` or lets it rewrite `transform`'s permissions. Assumes no breakout, a blocked metadata endpoint, and unreachable `dba` and `release` identities.
>
> **(e)** Must succeed: read under `raw/daily/`, write under `warehouse/daily/`, run the transform task with `transform`. Must be denied: `etl-runner` passing `schema-migrator` (explicit), `etl-runner` creating a policy version (explicit). Also confirm `user/dba` and `role/release` still have what they need.

> [!question] Transfer: the facts change  
> After your fix, inspection shows the ETL pod has `privileged: true`, `hostPID: true`, and `CapEff: 000001ffffffffff`. You also learn that:
>
> - the node's role may `storage:PutObject` on `bucket/ops/maintenance.zip`;
> - `function/db-maintenance` loads its code from that object at each start.
>
> Only ETL pods run on this node. Does your invariant still protect the database? What do you change?

> [!check]- Answer & Why  
> **No.** The written invariant assumed no breakout, and that assumption is now unsupported. The starting set must include the node's role:
>
> `etl-runner` pod → breakout → node role → replace `maintenance.zip` → `schema-migrator`
>
> The `UpdateCode` deny does not help, because this route uses `PutObject`.
>
> Make cuts at both layers:
>
> - **Container:** remove `privileged` and `hostPID`, run as non-root, drop all capabilities, forbid privilege escalation, and apply a seccomp profile. Keep the metadata endpoint blocked. A pod network policy alone cannot be relied on against a process that has broken out to the host.
> - **Cloud:** remove the node role's write grant if no required call needs it, and add a guardrail deny on `storage:PutObject` for that object except by its legitimate publisher.
>
> Then search from **both** `etl-runner` and the node role. Probe that the node role's write is denied, and inspect `/proc/1/status` again. The cloud cut is valuable because it holds even if the container assumption fails later.
>
> Also check for damage already done: compare `maintenance.zip` with a trusted copy.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A proposed single Deny | Ask who makes each request on every route |
| `PassRole` with `RunTask` | Name the exact role and receiving service, then search from that role |
| Write access to storage or a function | Ask what runs that content, and as whom |
| Permission to edit a policy | Ask whether you can also become a role that uses it |
| A privileged or broadly capable container | Add the node's identity to the starting set |
| A policy with no wildcards | Search anyway |

**Invariant and evidence**

$$
\text{Reach}(\text{start identities}) \cap T = \varnothing
$$

Always record four things with it: the policy version, the assumptions, the required calls that succeed, and the denied request for each former route.

**Error traps**

- **"We denied the final action."** A deny applies to particular principals and requests, and another route may end in a different action.
- **"We deleted until it broke."** Derive the grants from required calls instead.
- **"The policy got smaller, so it is safe."** Only a new search shows what is reachable.
- **"It is in a container, so it stays there."** Containers share the host kernel.
