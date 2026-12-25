## No Wildcards, Still Administrator

### Advance Organizer

You are building an **IAM policy graph**: identities and resources are dots, and an arrow means "can become" or "can control". Two earlier units supply the arrows used here:

- **Edges Through Compute (ch06.it03):** If you can pass a role to new compute, or replace code that already runs as a role, your code can act with that role.
- **Edges That Rewrite the Rules (ch06.it04):** If you can edit permissions, trust, or credentials, you can change who is allowed to do what.

This unit covers the case a line-by-line review tends to miss: **an arrow that no single permission creates.** The next unit turns to cutting such paths and stating the invariant.

**Assumption about syntax.** The policies below use an illustrative, vendor-neutral JSON dialect. Real action names, condition keys, and service rules differ by provider. In this dialect:

1. Assuming a role needs **both** an allow for the caller and a trust policy on the role that names the caller.
2. Creating a function that runs as a role needs `iam:PassRole` on that role, held by the **same caller** that creates the function.
3. Replacing a function's code needs no `iam:PassRole`, because the role is already attached.

### Entry Prediction

A **function** here is a piece of code that the cloud runs for you under a role. A **resource tag** is a key-value label on a cloud resource (not the image tag you met earlier).

You have a foothold inside this pod:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: report-builder
  namespace: reports
  annotations:
    iam.example.com/cloud-role: role/report-builder   # per-workload cloud identity
---
apiVersion: v1
kind: Pod
metadata: {name: report-builder, namespace: reports}
spec:
  serviceAccountName: report-builder
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile: {type: RuntimeDefault}
  containers:
  - name: app
    image: registry.example.com/report-builder@sha256:<digest>
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: ["ALL"]}
```

```text
$ id
uid=10001 gid=10001 groups=10001
$ grep -E 'CapEff|NoNewPrivs|Seccomp:' /proc/self/status
CapEff:     0000000000000000
NoNewPrivs: 1
Seccomp:    2          # 2 means a system-call filter is active
```

Policy attached to `role/report-builder`:

```json
{"Statement": [
  {"Sid": "S1", "Effect": "Allow",
   "Action": ["storage:GetObject", "storage:PutObject"],
   "Resource": ["bucket/reports-out/daily.csv"]},
  {"Sid": "S2", "Effect": "Allow",
   "Action": ["compute:TagFunction"],
   "Resource": ["function/format-report", "function/nightly-cleanup"]},
  {"Sid": "S3", "Effect": "Allow",
   "Action": ["compute:UpdateFunctionCode"],
   "Resource": ["function/format-report", "function/nightly-cleanup"],
   "Condition": {"StringEquals": {"resource:tag/team": "reports"}}}
]}
```

Facts about one function:

```yaml
function/nightly-cleanup:
  tags: {team: platform}      # belongs to another team
  runsAs: role/cleanup-exec
  schedule: hourly
```

Policy attached to `role/cleanup-exec`:

```json
{"Statement": [
  {"Sid": "S4", "Effect": "Allow",
   "Action": ["iam:PassRole"],
   "Resource": ["role/platform-admin"],
   "Condition": {"StringEquals": {"iam:PassedToService": "compute"}}},
  {"Sid": "S5", "Effect": "Allow",
   "Action": ["compute:CreateFunction", "compute:InvokeFunction"],
   "Resource": ["function/cleanup-helper"]}
]}
```

`role/platform-admin` is the administrator role. Its trust policy allows the `compute` service to assume it. An organization guardrail denies `iam:CreateAccessKey` and `iam:UpdateAssumeRolePolicy` on the administrator identities. No permission boundaries or session restrictions apply.

> [!question] Predict before reading on  
> No policy shown contains a wildcard, and S3 limits code changes to functions tagged `team: reports`. Can code in this container become administrator? Decide yes or no, and list the statement IDs you think are involved.

> [!check]- Answer & Why  
> **Yes, using S2, S3, S4, and S5.** The condition in S3 is false right now, but S2 lets the same identity change the tag that S3 reads. That leads to `cleanup-exec`, which holds two statements that together hand `platform-admin` to new code. If you answered "no" because of the condition, you evaluated the world as it is, not as the attacker can make it.

### Intuition to Formalism

#### Concrete: walk the route

Each row names who calls, why the call is allowed, and what it gains.

| # | Caller | Precondition (evidence) | Action | Gain |
| --- | --- | --- | --- | --- |
| 1 | `report-builder` | S2 names `nightly-cleanup` | Set tag `team=reports` | S3's condition becomes true |
| 2 | `report-builder` | S3, plus the new tag | Replace the function's code | At the next hourly run, attacker code acts as `cleanup-exec` |
| 3 | `cleanup-exec` | S4 **and** S5; `platform-admin` trusts `compute` | Create `cleanup-helper` running as `platform-admin` | Attacker code is attached to the admin role |
| 4 | `cleanup-exec` | S5 | Invoke `cleanup-helper` | **Administrator** |

The guardrail denies two actions, and the route uses neither.

A permission query shows why this is easy to miss:

| Request by `report-builder` on `nightly-cleanup` | Tag at that moment | Decision |
| --- | --- | --- |
| `compute:UpdateFunctionCode` | `team=platform` | Implicit deny |
| `compute:TagFunction` | `team=platform` | Allow |
| `compute:UpdateFunctionCode` | `team=reports` | Allow |

Row 1 is a correct answer to a narrow question: "Is this allowed **now**?"

#### Representational: draw it

A dashed arrow is one that exists only under a condition.

```mermaid
flowchart TD
    FH["Foothold in report-builder pod"] -->|"receives credentials for"| RB["role/report-builder"]
    RB -->|"S2: set tag team=reports"| FN["function/nightly-cleanup"]
    RB -.->|"S3: replace code, only if tag team=reports"| FN
    FN -->|"runs as"| CE["role/cleanup-exec"]
    CE -->|"S4 + S5: pass role, create, invoke"| PA["role/platform-admin: target"]
```

#### Abstract: name the pattern

- A **harmful permission combination** is a set of grants where none creates an escalation edge by itself, but together they do. S2 with S3 is one. S4 with S5 is another.
- A **conditional edge** is an edge that exists only when a stated condition holds. Label it with the condition, then ask who can make that condition true.
- A **composite escalation** is a route that depends on such combinations, so reading any one grant alone does not reveal it. The four-call route above is one.

An escalation technique has a list of **preconditions**. Draw its edge when every one of them either already holds or can be made to hold by the attacker:

$$
\text{edge exists} \iff \text{for every precondition } p:\ \big(p \text{ holds}\big) \text{ or } \big(\text{attacker can make } p \text{ hold}\big)
$$

Some combinations worth checking:

| Technique | Grants needed | Other facts needed |
| --- | --- | --- |
| Pass a role to new compute | `PassRole` + create + a way to run it (same caller for `PassRole` and create) | Role trusts that service |
| Retag, then use | Tagging + a tag-conditioned action | The action leads somewhere useful |
| Rewrite a policy, then attach it | Create policy version + attach policy | Attach is allowed on an identity you hold |
| Rewrite trust, then assume | Update trust policy + assume role | Both target the same useful role |

### First-Principles Mechanism & Misconceptions

#### Why this happens

The cloud provider API authorizes **one request at a time**. It takes the principal, action, resource, and request context, then applies your ordered evaluation checklist to the current state. It does not ask what this request will make possible next.

Some allowed requests change the very facts that later decisions read: tags, policy contents, trust policies, or the code running under a role. So a series of individually authorized requests can end somewhere no policy author intended.

#### How to search for it

1. For each identity you hold, work out its effective set across **all** its policies: grants within ceilings, minus denies.
2. Check each technique's precondition list against that set.
3. For each false condition, find the value it reads and ask which reachable identity can change it.
4. When you gain an identity, add it to the worklist and **recheck every edge you marked blocked**.

#### Boundaries

- **One request, one principal.** If one request needs two permissions, the same caller must hold both. Grants on different identities can still combine across requests, when one identity changes state that another identity's request reads.
- **Explicit deny still wins.** A deny on a required call closes that route. It says nothing about other routes.
- **Some values are out of reach.** A condition blocks an edge when no reachable identity can make it true. `iam:PassedToService` reflects the service that actually receives the role, so the caller cannot simply claim another value.
- **The code must run.** Replacing code gains the role only when something runs the function. Here the hourly schedule does.

#### What the container settings did not do

The pod's restrictions are real: no effective capabilities, no privilege gain, a read-only root filesystem, and a seccomp filter. They limit what the process can ask of the shared kernel.

The route never needs more from the kernel. The seccomp filter sees system calls such as `connect` and `write`, not that the bytes sent mean `UpdateFunctionCode`. A container gives weaker isolation than a virtual machine, but even a virtual machine would leave these four edges in place if it held the same cloud credentials. An image vulnerability scan reads packages in image layers, not these policies, so a clean scan says nothing about this route.

#### Misconception 1

> [!question] Predict  
> A team replaces every `*` with exact action and resource names. Does this remove transitive escalation?

> [!check]- Answer & Why  
> **Refute:** No. The route above has no wildcard. `iam:PassRole` on exactly `role/platform-admin` is precise and still hands over administrator when paired with function creation.
>
> **Repair:** Removing wildcards shrinks what each statement matches and limits match-set drift. It does not show what the named grants achieve **together**. You still have to build the graph.

#### Misconception 2

> [!question] Predict  
> A reviewer examines S1 through S5 one at a time and marks each "reasonable for its stated purpose". What can the reviewer conclude about the set?

> [!check]- Answer & Why  
> **Refute:** Nothing about escalation. S2 reads as labelling. S3 reads as "only our team's functions". S4 is limited to one service. The danger lies in how one statement satisfies another's precondition.
>
> **Repair:** Review by **technique**, not by line. For each target, gather every grant and fact that could fill each precondition, including grants from other policy documents.

### Contrasting Cases

**Case A: retag, then use.** This is S2 with S3 above. The attacker changes a **label** that a condition reads.

**Case B: rewrite, then attach.** `policy/reports-extra` is currently attached to nothing.

```json
{"Statement": [
  {"Sid": "T1", "Effect": "Allow",
   "Action": ["iam:CreatePolicyVersion"],
   "Resource": ["policy/reports-extra"]},
  {"Sid": "T2", "Effect": "Allow",
   "Action": ["iam:AttachRolePolicy"],
   "Resource": ["role/report-builder"],
   "Condition": {"StringEquals": {"iam:PolicyName": "reports-extra"}}}
]}
```

Here a new policy version takes effect immediately. The attacker writes administrator actions into `reports-extra`, naming each one, then attaches it to their own role. The condition fixes the policy's **name**, not its **contents**.

**Non-example: a combination that stays blocked.**

```json
{"Statement": [
  {"Sid": "N1", "Effect": "Allow",
   "Action": ["iam:PassRole"],
   "Resource": ["role/platform-admin"],
   "Condition": {"StringEquals": {"iam:PassedToService": "database"}}},
  {"Sid": "N2", "Effect": "Allow",
   "Action": ["compute:CreateFunction", "compute:InvokeFunction"],
   "Resource": ["function/helper"]}
]}
```

|  | Case A | Case B | Non-example |
| --- | --- | --- | --- |
| Looks risky alone? | No | No | `PassRole` on admin does |
| Condition reads | Resource tag | Policy name | Receiving service |
| Can the attacker satisfy it? | Yes, by retagging | Yes, the allowed name is enough | No, creating a function passes to `compute` |
| Edge? | **Yes** | **Yes** | **No**, on these facts |

How alarming a grant looks is a poor guide. Whether **every precondition can be filled** decides the edge.

#### Faded example

`role/ticket-bot` holds these grants. The secret is tagged `env=prod` and stores an access key for `user/ops-admin`, an administrator.

```json
{"Statement": [
  {"Sid": "F1", "Effect": "Allow",
   "Action": ["secrets:ReadValue"],
   "Resource": ["secret/ops-admin-key"],
   "Condition": {"StringEquals": {"resource:tag/env": "test"}}},
  {"Sid": "F2", "Effect": "Allow",
   "Action": ["secrets:TagSecret"],
   "Resource": ["secret/ops-admin-key"],
   "Condition": {"StringEquals": {"request:tag/env": "test"}}}
]}
```

`resource:tag/env` is the tag already on the resource. `request:tag/env` is the value the caller is asking to set.

| # | Action | Why allowed or denied | Gain |
| --- | --- | --- | --- |
| 0 | Read the secret now | Denied: tag is `prod`, F1 needs `test` | None |
| 1 | ? | ? | ? |
| 2 | ? | ? | ? |

> [!question] Fill rows 1 and 2  
> Does the condition on F2 prevent the escalation? Explain which value each condition checks.

> [!check]- Answer & Why
>
| # | Action | Why allowed | Gain |
| --- | --- | --- | --- |
| 1 | Set tag `env=test` | F2 checks the **requested** value, which is `test` | F1's condition becomes true |
| 2 | Read the secret | F1 checks the **current** tag, now `test` | The administrator's access key |
>
> F2 does not prevent it. It permits exactly the one value the attacker needs. It never asks what the tag was before, or what the secret holds.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: how can every request in a route be correctly authorized while the route as a whole reaches administrator?

> [!check]- Answer & Why  
> Authorization judges one request against the current state. It does not evaluate where a sequence leads. Earlier allowed requests can change state (tags, code, policy, trust) or yield new identities, which fills the preconditions of later requests.

> [!question] 2. Discrimination  
> Which of these creates an edge to administrator? Assume no other grants, and that `platform-admin` trusts `compute`.
>
> - **(a)** `role/a` holds only `iam:PassRole` on `platform-admin`. `role/b` holds only function create and invoke. The attacker holds both roles.
> - **(b)** The same grants sit in two separate policy documents, both attached to `role/a`.
> - **(c)** `role/c` may replace the code of an hourly function running as `platform-admin`, only if `request:sourceIp` is within `10.0.0.0/8`. The attacker's pod calls from `10.4.2.17`, and the provider sees that address.

> [!check]- Answer & Why
>
> - **(a) No.** The create request needs both permissions from the same caller. Neither role has a way to change what the other is allowed.
> - **(b) Yes.** Both documents count toward one effective set. Splitting grants across files changes nothing.
> - **(c) Yes.** The edge is conditional, and the foothold already satisfies the condition. A network condition does not stop an attacker who is inside that network.

> [!question] 3. Novel transfer  
> Trace a route to administrator. Give precondition, action, and gain for each call. Name the combinations, and identify any grant that looks dangerous but is not used.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata: {name: metrics-shipper, namespace: ops}
spec:
  automountServiceAccountToken: false
  securityContext: {runAsNonRoot: true, runAsUser: 10001, seccompProfile: {type: RuntimeDefault}}
  containers:
  - name: app
    image: registry.example.com/shipper@sha256:<digest>
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: ["ALL"]}
```
>
> The pod has no per-workload cloud identity. No network policy restricts its egress, and the node's metadata endpoint serves credentials for `role/node` to pods.
>
> 
>
```json
{"role/node": [
   {"Sid": "M1", "Effect": "Allow", "Action": ["sts:AssumeRole"],
    "Resource": ["role/maintenance"]},
   {"Sid": "M2", "Effect": "Allow", "Action": ["iam:UpdateAssumeRolePolicy"],
    "Resource": ["role/maintenance"]},
   {"Sid": "M3", "Effect": "Allow", "Action": ["iam:PassRole"],
    "Resource": ["role/platform-admin"]}
 ],
 "role/maintenance": [
   {"Sid": "M4", "Effect": "Allow", "Action": ["iam:TagUser"],
    "Resource": ["user/ops-admin"]},
   {"Sid": "M5", "Effect": "Allow", "Action": ["iam:CreateAccessKey"],
    "Resource": ["user/ops-admin"],
    "Condition": {"StringEquals": {"resource:tag/breakglass": "true"}}}
 ]}
```
>
> `role/maintenance` currently trusts only `user/alice`. `user/ops-admin` is an administrator tagged `breakglass=false`. No guardrail, boundary, or session restriction applies.

> [!check]- Answer & Why  
> **Foothold:** the process asks the metadata endpoint for credentials and receives `role/node`.
>
| # | Caller | Precondition | Action | Gain |
| --- | --- | --- | --- | --- |
| 1 | `node` | M2 | Rewrite `maintenance` trust to name `role/node` | Trust half of assumption is satisfied |
| 2 | `node` | M1 and the new trust | Assume `maintenance` | Temporary session as `maintenance` |
| 3 | `maintenance` | M4 | Tag `ops-admin` with `breakglass=true` | M5's condition becomes true |
| 4 | `maintenance` | M5 and the new tag | Create an access key for `ops-admin` | **Administrator** |
>
> **Combinations:** M1 with M2 (rewrite trust, then assume), and M4 with M5 (retag, then use).
>
> **Unused:** M3. No identity reachable here can create or change compute that would receive the role, so it completes no edge on these facts. It could if such a grant appeared later.
>
> **Why the pod settings did not help:** they restrict kernel operations. The route needs only network requests to the metadata endpoint and the cloud API. Disabling the service account token removed a cluster credential, not the node's cloud credential.

> [!question] 4. Spiral link  
> A Role in cluster namespace `tools` grants only `create` on `pods`, with no wildcard. The service account `deployer` in that namespace has a ClusterRoleBinding allowing it to read Secrets across the cluster. No admission rule restricts which service account a pod uses.
>
> How does this match today's pattern, and what would removing wildcards (ch05.it04) change?

> [!check]- Answer & Why  
> The holder of `create pods` can create a pod that runs as `deployer`, then use its token to read Secrets. The grant alone does not mention Secrets. The gain comes from combining it with an existing service account and binding, the indirect access you saw in ch04.it07.
>
> Removing wildcards would change nothing, because there are none. It controls which names a rule matches, not what a named permission can reach through other objects. This route reaches cluster-wide Secrets. Whether that leads to full administrator depends on which credentials those Secrets hold.

### Retention Anchors

**Primitives**

- **Harmful permission combination:** grants that create no edge alone but create one together.
- **Conditional edge:** an edge labelled with a condition and with who can make it true.
- **Composite escalation:** a route that depends on combinations no single-line review reveals.

**Causal links**

- Allowed request → changed tag, code, policy, or trust → later condition or precondition satisfied.
- New identity → recheck previously blocked edges.
- One request needs one caller; separate requests can cooperate through changed state.

**Refuted beliefs**

- "No wildcards means no transitive escalation." Exact names can form complete routes.
- "Each permission looked reasonable, so the set is safe." Safety depends on what they enable together.
- "The condition is false today, so there is no edge." First ask who can change the value.
- "The container is restricted, so its cloud identity is contained." Kernel restrictions do not limit what IAM allows.
