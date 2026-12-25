## Escalation Inside Ordinary Cluster Permissions

### Advance Organizer

You can already read a role and its binding. This unit asks what an identity can **turn into** by using what the role allows.

Three refreshers:

- **Tracing a breakout path:** write each step as precondition, action and gain, give evidence for it, and pick a cut point that stops the chain.
- **Fields that reach into the node:** `hostPath`, the host namespace flags and `privileged` weaken the separation between a pod and its node.
- **RBAC as a permission graph:** RBAC (role-based access control) links identities through bindings to roles, and roles list verb-resource rules.

This unit adds three ideas: **creating workloads is indirect access**, **reading Secrets is credential theft**, and the **`bind`, `escalate` and `impersonate` verbs**.

Two conventions apply. "Namespace" means a cluster namespace unless "kernel" is written. The cluster is also assumed to accept any well-formed object that RBAC permits. In a real review, record that as a precondition and check it.

> [!question] Entry Prediction  
> The identity `ci-runner` has one rule: `create` on `pods` in namespace `shop`. Also in `shop` are a Secret `db-creds` and a service account `release-bot`, which is allowed to list Secrets in **every** namespace.
>
> Which can `ci-runner` end up doing?  
> (a) learn the database password, (b) act as `release-bot`, (c) read Secrets in namespace `billing`

> [!check]- Answer & Why  
> **All three**, provided the attacker knows the two names.
>
> A new pod may ask for a Secret from its namespace and may name a service account from its namespace. The attacker chooses the program inside, so that program receives both. Using the `release-bot` token then reaches `billing`. No rule of `ci-runner` mentions Secrets.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete 1: Creating a pod borrows what the namespace holds

Here are the permissions from the prediction.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: deployer, namespace: shop}
rules:
- apiGroups: [""]            # "" means the core family of the API
  resources: ["pods"]
  verbs: ["create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: ci-deploys, namespace: shop}
subjects:                    # who receives the role
- {kind: ServiceAccount, name: ci-runner, namespace: shop}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: deployer}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding     # applies across the whole cluster
metadata: {name: release-bot-secrets}
subjects:
- {kind: ServiceAccount, name: release-bot, namespace: shop}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: secret-auditor}
# secret-auditor allows: get, list on secrets
```

The attacker holds the `ci-runner` token and submits this pod.

```yaml
apiVersion: v1
kind: Pod
metadata: {name: nightly-report, namespace: shop}
spec:
  serviceAccountName: release-bot        # borrow an identity
  automountServiceAccountToken: true     # ask for its token file
  containers:
  - name: c
    image: registry.example/tools:1      # attacker's choice
    env:
    - name: DB_PASSWORD                  # borrow a Secret
      valueFrom:
        secretKeyRef: {name: db-creds, key: password}
    # The program here reads the token file and DB_PASSWORD,
    # then sends both to a server the attacker runs.
```

**Worked trace**

| Step | Precondition | Action | Gain | Evidence | Why it works |
| --- | --- | --- | --- | --- | --- |
| 1 | Holds `ci-runner` token; knows both names (e.g. from manifests in the repository) | Create the pod | Attacker's program runs in `shop` | `deployer` rule | RBAC allows `create pods` |
| 2 | `release-bot` and `db-creds` exist in `shop` | Pod references both | Token and password | Pod fields | The cluster supplies them to the pod. The creator needs no `get secrets` |
| 3 | `release-bot` has a cluster-wide binding | Send API requests with the token | Secrets in all namespaces | `ClusterRoleBinding` | A bearer credential works for whoever holds it |

The official guidance states that creating workloads in a namespace implicitly grants access to many other resources in that namespace, and that because pods can run as any service account there, it also grants the API access of any of them. [kubernetes](https://kubernetes.io/docs/concepts/security/rbac-good-practices)[docs.kubernetes.io](https://v1-35.docs.kubernetes.io/docs/concepts/security/rbac-good-practices/)

A **workload** object is anything that makes the cluster create pods for you, such as a Deployment, Job or CronJob. Permission to create one, or to change its pod template with `update` or `patch`, opens the same route.

#### Concrete 2: The same right can reach the node

The rule is unchanged. Only the submitted pod differs.

```yaml
apiVersion: v1
kind: Pod
metadata: {name: debug-helper, namespace: shop}
spec:
  hostPID: true
  containers:
  - name: c
    image: registry.example/tools:1
    securityContext: {privileged: true, runAsUser: 0}
    volumeMounts: [{name: node-root, mountPath: /host}]
  volumes:
  - name: node-root
    hostPath: {path: /}
```

Illustrative output from inside this container:

```text
$ grep CapEff /proc/self/status
CapEff: 000001ffffffffff          # every capability, on a kernel that defines 41
$ cat /proc/1/comm
systemd                           # PID 1 is the node's first process
$ readlink /proc/self/ns/mnt /proc/1/ns/mnt
mnt:[4026532587]                  # this container's mount table
mnt:[4026531841]                  # the node's mount table
$ ls /host/var/lib/kubelet/pods   # node files, seen through the bind mount
1f0c...  8ab2...  c913...
```

Read it line by line:

1. UID 0 with all capabilities is running on the **node's own kernel**.
2. `hostPID` makes node processes visible.
3. The mount namespaces still differ, yet `/host` exposes the node's whole filesystem. One separate view does not protect you when another field hands over the files.
4. The **kubelet** (the node's agent that starts pods) keeps pod files in that directory, including token files of other pods on this node.

Those other pods may belong to other namespaces. So a rule limited to `shop` can end up outside `shop`.

A container is not a small virtual machine. It is a process sharing the node's kernel, and these fields remove much of what restricted that process.

#### Concrete 3: Reading a Secret can mean becoming someone

Now a different identity, `viewer`, has a "read-only" role in `shop`:

```yaml
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "list"]
```

One Secret it can read is this:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: release-bot-token
  namespace: shop
  annotations:
    kubernetes.io/service-account.name: release-bot
type: kubernetes.io/service-account-token
data:
  token: ZXlKaGJHY2lP...   # base64: a reversible re-spelling, NOT encryption
```

**Worked trace**

| Step | Action | Gain | Why |
| --- | --- | --- | --- |
| 1 | `list secrets` in `shop` | Contents of every Secret there | A list response carries the data, not only the names |
| 2 | Reverse the base64 | A usable `release-bot` token | No key is needed |
| 3 | Send requests with that token | `release-bot` rights, cluster-wide | The API server authenticates the token, not the person holding it |

The verbs only read, but what was read is a **credential**, and the credential can do whatever its owner can do. Both `list` and `watch` (a stream of changes) reveal contents, because a list response includes the contents of all Secrets it returns. [docs.kubernetes.io](https://v1-35.docs.kubernetes.io/docs/concepts/security/rbac-good-practices/)

**Boundary:** current Kubernetes does not automatically create a long-lived token Secret for each service account (this changed in version 1.24). Do not assume one exists. Check for that `type` line, and also for passwords and keys that open other systems.

#### Concrete 4: Three verbs that step around the grant guard

RBAC has a built-in guard: **you cannot grant rights you do not already hold**. Three verbs get around it, directly or by switching identity.

| Verb | Applies to | Also needed | What it permits |
| --- | --- | --- | --- |
| `bind` | roles, clusterroles | `create` on a binding type | Attach a role containing rights you lack |
| `escalate` | roles, clusterroles | `create`, `update` or `patch` on them | Write rights you lack into a role |
| `impersonate` | users, groups, service accounts | Nothing else | Send requests *as* that identity |

**`bind` example.** No wildcard (`*`, meaning "every") appears.

```yaml
rules:   # Role "onboarder" in shop, bound to identity "helper"
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["rolebindings"]
  verbs: ["create"]
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["clusterroles"]
  verbs: ["bind"]
  resourceNames: ["admin"]     # only the role with this name
```

`helper` creates a RoleBinding in `shop` that names itself and the built-in ClusterRole `admin`. It now has broad control of `shop`, including pods, Secrets and role bindings.

**`escalate` example.**

```yaml
rules:   # Role "self-editor", bound to identity "tuner"
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["roles"]
  verbs: ["get", "update", "escalate"]
  resourceNames: ["self-editor"]
```

`tuner` may edit only one role, but it is **its own**. It can add any namespaced rule there and receive it at once.

**`impersonate` example.**

```yaml
rules:   # bound to identity "support" by a RoleBinding in shop
- apiGroups: [""]
  resources: ["serviceaccounts"]
  verbs: ["impersonate"]
```

`support` adds a header (a labelled line sent with a request):

```text
Impersonate-User: system:serviceaccount:shop:release-bot
```

The request is then judged as `release-bot`, including its cluster-wide Secret access. No token was stolen. Permission to impersonate *groups* is more dangerous still, since it can include `system:masters`, a built-in group that is allowed everything.

Version note: with the classic `impersonate` verb, impersonation cannot be limited by action. A narrower form, constrained impersonation, is beta since Kubernetes v1.36 and enabled by default, but existing impersonate rules keep working. Treat a classic rule as full impersonation of whatever it names. [kubernetes](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/)[github](https://github.com/kubernetes/website/blob/main/content/en/blog/_posts/2026/kubernetes-v1-36-release/index.md)

#### Representation: the graph gains new arrows

```mermaid
flowchart LR
    CI["ci-runner: create pods in shop"]
    V["viewer: get, list secrets in shop"]
    S["support: impersonate service accounts in shop"]
    RB["release-bot: service account in shop"]
    DB["Secret db-creds in shop"]
    ALL["Secrets in every namespace"]
    N["Node filesystem"]
    T["Tokens of other pods on that node"]

    CI -->|"pod names it"| RB
    CI -->|"pod references it"| DB
    CI -->|"pod with hostPath and privileged"| N
    V -->|"reads its token Secret"| RB
    S -->|"sends requests as it"| RB
    RB -->|"ClusterRoleBinding"| ALL
    N -->|"reads token files"| T
```

Three different starting rights lead to the same `release-bot` node. A review that inspects only each identity's direct rules sees none of these arrows.

#### Abstract rule

$$
\text{Reach}(x) = \text{Rights}(x)\ \cup \bigcup_{y \in \text{Becomes}(x)} \text{Reach}(y)
$$

In words: what identity $x$ can reach is its own rights, **combined with** everything reachable by each identity $y$ it can become.

- $x$ can **become** $y$ by running a pod as $y$, reading $y$'s credential, or impersonating $y$.
- `bind` and `escalate` can enlarge $\text{Rights}(x)$ itself.
- Node access adds whatever credentials and files sit on that node.

**Invariant:** for every identity an attacker might hold, everything in $\text{Reach}(x)$ is something you intended that identity to have.

---

### First-Principles Mechanism & Misconceptions

#### Why RBAC alone does not stop this

For an ordinary request, RBAC asks: *which identity, which verb, which resource type, which namespace, and sometimes which object name?*

It does **not** ask what is written inside the object. To RBAC, a harmless pod and the `debug-helper` pod are both "create a pod in `shop`". Roles and bindings are the special case: the API server does compare their contents with the creator's rights, and `bind` and `escalate` are the exceptions to that comparison.

#### Misconception 1: "No wildcards, so no escalation"

> [!question] Predict  
> A reviewer replaces every `*` in `self-editor` with explicit names and limits the rule with `resourceNames`. Is escalation now impossible?

> [!check]- Answer & Why  
> **Refuted.** The `self-editor` role already has no wildcard and names a single object, yet its holder can write any namespaced rule into it.
>
> **Repair:** a wildcard measures how *broad* a rule is. Escalation depends on what the rule lets you *become*. For each verb-resource pair ask: does it run code, reveal a credential, change grants, or switch identity?

#### Misconception 2: "Pod-create only runs code with my own rights"

> [!question] Predict  
> `ci-runner` creates a pod and does not write `serviceAccountName`. Later it writes `serviceAccountName: release-bot`. Does either pod run as `ci-runner` just because `ci-runner` created it?

> [!check]- Answer & Why  
> **Refuted.** The first pod runs as the namespace's `default` service account. The second runs as `release-bot`. The creator's identity is not passed on to the pod.
>
> **Repair:** a pod's identity comes from **its spec**, and the creator writes the spec.

#### Boundary conditions

| Claim | Holds when | Fails or changes when |
| --- | --- | --- |
| Pod-create borrows service accounts and Secrets | They are in the **same namespace** as the pod | The stronger object lives in a namespace you cannot create workloads in |
| The borrowed identity stays local | All its bindings are in that namespace | It has a `ClusterRoleBinding` or a binding elsewhere |
| Pod-create reaches the node | The cluster accepts the node-reaching fields | Another control refuses them (verify, never assume) |
| `automountServiceAccountToken: false` on a service account protects its token | Pod specs do not override it | A pod creator writes `true`, since **the pod setting wins** |
| Scanning images for CVEs (public IDs of known software flaws) helps here | It finds flaws in images you chose | These paths need no flaw, and the attacker chooses the image |

This unit does not list every escalating right. It covers three families that you must always check.

---

### Contrasting Cases

| Case | Rule held | Path to more? | Deciding reason |
| --- | --- | --- | --- |
| A | `create` on `deployments` only, nothing on `pods` | **Yes** | The Deployment's template is a pod spec chosen by you |
| B | `create` on `daemonsets` (one pod on each eligible node) | **Yes, wider** | A node-reaching template can land on many nodes at once |
| C | `get` on `secrets`, `resourceNames: ["web-tls"]`, holding only a web certificate and key | **No new cluster identity** from this rule | Only one object is readable. The key is still sensitive: it may let someone pose as the website |
| D (non-example) | `create` on `rolebindings`, **no** `bind`, no other rights | **No** | The guard blocks attaching a role with rights the creator lacks |
| E (non-example) | `get`, `list` on `deployments` | **No**, if no password or token is written in the manifests | Reading a description runs nothing |

Compare D with the `onboarder` role: one added verb, `bind`, turns a blocked request into a takeover of the namespace.

#### Hardening worked example

**Goal:** `ci-runner` must still create workloads in `shop`, but must not reach Secrets outside `shop`.

RBAC cannot say "create pods, but not as `release-bot`." So move the powerful identity out of reach.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: {name: release-bot, namespace: ops}   # ci-runner has no rights here
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata: {name: release-bot-secrets}
subjects:
- {kind: ServiceAccount, name: release-bot, namespace: ops}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: secret-auditor}
```

Then delete the old `release-bot` account and its token Secret in `shop`, and move any workload that used them.

**Invariant:** no service account in `shop` has rights outside `shop`.

**Probe:** read every `RoleBinding` outside `shop` and every `ClusterRoleBinding`. Fail if a subject is a service account from `shop`, or a group containing them (`system:serviceaccounts`, `system:serviceaccounts:shop`, `system:authenticated`). Review any flagged group binding, because some built-in ones grant only harmless basics and may be listed as known exceptions.

**Show that the probe can fail:** run it on the old bundle. It must report `release-bot`.

**Still open:** the node path. Moving an identity does not stop a privileged pod. If such a pod lands on a node running `ops` pods, it can read their tokens. The invariant above describes bindings only, so do not report it as full containment.

#### Faded example

> [!question] Complete the trace  
> Identity `nightly` may `create` `jobs` in namespace `data`. Service account `migrator` lives in `data`. A RoleBinding in namespace `billing` allows `migrator` to `get` and `list` Secrets there.
>
> Step 1 is done: *Holds `nightly` token → create a Job → attacker's program will run in `data`.*
>
> Write step 2, step 3 and one cut point.

> [!check]- Answer & Why  
> **Step 2:** `migrator` exists in `data` and its name is known → the Job's pod template sets `serviceAccountName: migrator` and mounts its token → the attacker holds `migrator`'s credential.
>
> **Step 3:** the RoleBinding in `billing` names `migrator` → list Secrets with that token → contents of all `billing` Secrets.
>
> **Cut point:** move `migrator` to a namespace where `nightly` cannot create workloads (updating the binding's subject to match), or remove the `billing` binding if unneeded.
>
> **Why:** the binding being "in `billing`" does not protect it. What matters is where `nightly` can run code as its **subject**. No `ClusterRoleBinding` was needed to cross namespaces.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an identity with no rule about Secrets can still obtain one by creating a pod.

> [!check]- Answer & Why  
> RBAC checks the request to create a pod, not which Secrets the pod spec references. The cluster then delivers a referenced Secret from the same namespace into the container. The creator controls the program in that container, so it controls what happens to the value.

> [!question] 2. Discrimination  
> Which of these open a route to stronger cluster rights? State the condition for each.  
> (a) `create` on `cronjobs`  
> (b) `list` on `secrets`  
> (c) `create` on `roles`, without `escalate`, and no other rights  
> (d) `impersonate` on `groups`

> [!check]- Answer & Why  
> **(a) Yes, conditionally:** if the namespace holds a stronger service account or useful Secret, or the cluster accepts node-reaching fields. A CronJob creates pods on a schedule.
>
> **(b) Yes, conditionally:** if a readable Secret holds a credential that grants more than the reader has.
>
> **(c) No:** the guard prevents writing rights the creator lacks, and creating a role does not bind it to anyone.
>
> **(d) Yes:** the request must also impersonate a user, and group impersonation can select a highly privileged group such as `system:masters`. Unless the rule restricts names, treat it as full cluster control. The separate user-impersonation right is what the header pair needs, so check whether the identity holds it too. If it has no way to set a user, record that the path is blocked at that step.

> [!question] 3. Novel transfer  
> A CI workflow file tells an automation server what to run when code changes:
>
> 
>
```yaml
jobs:
  test:
    steps:
    - run: ./scripts/test.sh          # any contributor can edit this script
      env:
        KUBE_TOKEN: ${{ secrets.TESTER_TOKEN }}
```
>
> `TESTER_TOKEN` belongs to `tester`, which may `create` `deployments` in `web`. Service account `operator` lives in `web`. A `ClusterRoleBinding` gives it `create` on `rolebindings` and `bind` on `clusterroles` (no `resourceNames`).
>
> Assume edited scripts run with this token. Trace the path to another namespace, then give a cut point.

> [!check]- Answer & Why
>
| Step | Precondition | Action | Gain |
| --- | --- | --- | --- |
| 1 | Can edit `test.sh`, and the edit runs with the secret | Script sends out `KUBE_TOKEN` | `tester` credential |
| 2 | `operator` exists in `web`, name known | Create a Deployment running as `operator` | `operator` token |
| 3 | Cluster-wide `rolebindings create` and `bind` | Create a RoleBinding in any namespace, say `billing`, giving `operator` the ClusterRole `cluster-admin` | Full control of the objects in `billing` |
>
> Step 3 can be repeated in every namespace, including `kube-system`, where the cluster's own components run.
>
> **Cut options:** move `operator` out of `web`. Also restrict its `bind` rule with `resourceNames` to a weak role such as `view`, and bind it only in the namespaces it manages. Separately, do not give the token to scripts that untrusted contributors can change.
>
> **Why:** a RoleBinding to `cluster-admin` is limited to one namespace, but the right to create such bindings *anywhere* is not limited to one.

> [!question] 4. Spiral link: invariant and probe  
> From attack paths, invariants and breakout tracing: write an invariant meaning "`ci-runner` cannot use workloads to reach a node," using RBAC only. How could its probe fail, and what does it not prove?

> [!check]- Answer & Why  
> **Invariant:** no rule reaching `ci-runner` allows `create`, `update` or `patch` on pods or any object that creates pods.
>
> **Probe:** gather every binding naming `ci-runner` or its groups, expand the roles (including `*`), and fail on any match. Also fail on `bind`, `escalate` or `impersonate`, which could obtain that right. Adding `create jobs` to a test copy must make it fail.
>
> **Not proven:** it says nothing about other identities `ci-runner` might obtain through readable Secrets, other escalating rights, or software flaws. If `ci-runner` **must** create workloads, this invariant cannot hold, and RBAC has no rule that filters pod fields. Record the node path as open.

---

### Retention Anchors

**Primitives**

- Workload write = run chosen code with what the namespace can supply.
- Readable credential = possible new identity.
- `bind`, `escalate`, `impersonate` = ways past "you hold only what you were given."

**Causal edges**

- Pod spec chooses service account → token in container → that account's full reach.
- `list` or `watch` on Secrets → contents → any identity whose credential is inside.
- Node-reaching pod → node files → tokens of neighbouring pods.
- Cross-namespace binding on a local account → local right becomes wider right.

**Refuted**

- "No wildcard means safe." Explicit verbs can escalate.
- "My pod has my rights." The spec chooses its identity.
- "Read-only is harmless." Reading a credential can lead to writing.
- "A container walls off the node." The kernel is shared, and pod fields can open the rest.

Sources:

- [Kubernetes: RBAC Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices)
- [Kubernetes v1.35 snapshot: RBAC Good Practices](https://v1-35.docs.kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [Kubernetes: User Impersonation](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/)
- [Kubernetes website: v1.36 release post](https://github.com/kubernetes/website/blob/main/content/en/blog/_posts/2026/kubernetes-v1-36-release/index.md)
