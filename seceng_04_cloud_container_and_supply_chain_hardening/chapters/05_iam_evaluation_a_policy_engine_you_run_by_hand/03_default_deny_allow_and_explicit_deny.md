## Default Deny, Allow, and Explicit Deny

### Advance Organizer

So far you have studied what a process can do on a host, what a pod is permitted by its manifest, and what Kubernetes RBAC grants an identity. In this chapter the gatekeeper is the **cloud provider API**. Each time something asks to read a secret or push an image, a **policy engine** (the program that reads policy statements and answers Allow or Deny) decides.

This unit teaches you to run that engine by hand. When you review a deployment bundle, every step of an attack path that goes through the cloud API depends on one question: would this request be allowed, and which statement settles it?

**Refresher (ch05.it02):** a policy statement names a principal, a list of actions, a list of resources, and an `Effect` of `Allow` or `Deny`.

Two conventions hold throughout this unit:

- Every name is written in full. A statement **applies** to a request only when the principal is the same, the action is in its `Action` list, **and** the resource is in its `Resource` list.
- All statements shown belong to one collection that the engine reads together. Real providers can add further layers, which are covered later.

The `Sid` field in the examples is only a label for naming a statement. It has no effect on the decision.

> [!question] Entry Prediction
>
> 
>
```json
[
  { "Sid": "NoReleaseDeletes", "Effect": "Deny", "Principal": "ci-deployer",
    "Action": ["storage:DeleteObject"],
    "Resource": ["bucket/releases/v1.tar", "bucket/releases/v2.tar", "bucket/releases/v3.tar"] },
  { "Sid": "CleanupOld", "Effect": "Allow", "Principal": "ci-deployer",
    "Action": ["storage:DeleteObject"],
    "Resource": ["bucket/releases/v1.tar"] }
]
```
>
> `CleanupOld` comes last and names fewer files. What does the engine answer when `ci-deployer` asks to (X) delete `v1.tar`, and (Y) write `v1.tar`? Commit to both answers and your reasons.

> [!check]- Answer & Why  
> **X: Deny**, settled by `NoReleaseDeletes`. Both statements apply, and an applicable Deny beats an applicable Allow. Position in the list and narrowness play no part.
>
> **Y: Deny**, settled by no statement at all. Neither one mentions `storage:WriteObject`, so nothing grants it.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a workflow sends three requests

A **CI workflow** file is a YAML file listing commands that an automated build server runs when code changes. Here `cloud` is a made-up command-line tool, and each command sends one API request as the principal `ci-deployer`. How the job proves that identity is a later topic.

```yaml
name: release
on: push
jobs:
  publish:
    runs-on: build-runner
    steps:
      - run: cloud registry push repo/shop/api
      - run: cloud storage write bucket/releases/notes.txt
      - run: cloud secrets read secret/prod-db-password
```

The policy collection:

```json
[
  { "Sid": "PushRelease", "Effect": "Allow", "Principal": "ci-deployer",
    "Action": ["registry:PushImage"], "Resource": ["repo/shop/api"] },

  { "Sid": "GuardDbSecret", "Effect": "Deny", "Principal": "ci-deployer",
    "Action": ["secrets:ReadSecret"], "Resource": ["secret/prod-db-password"] },

  { "Sid": "MigrationNeedsDb", "Effect": "Allow", "Principal": "ci-deployer",
    "Action": ["secrets:ReadSecret"], "Resource": ["secret/prod-db-password"] }
]
```

#### Worked example

Judge each request on its own. (A real build server would usually stop at the first failed step, but an attacker who can edit the file can reorder the steps.)

**Request 1: push to `repo/shop/api`.**

1. Find the statements that apply. Only `PushRelease` has this action and resource.
2. Look for a Deny among them. There is none, so nothing forbids the request.
3. Look for an Allow. `PushRelease` is one, so something grants it.
4. Result: **Allow**, settled by `PushRelease`. This is an **explicit allow**: a written statement grants the request.

**Request 2: write `notes.txt`.**

1. Find the statements that apply. None lists `storage:WriteObject`.
2. There is no Deny.
3. There is also no Allow, so nothing grants the request.
4. Result: **Deny**, with no statement to name. This is an **implicit deny**: the refusal you get when nothing grants a request.

**Request 3: read the database password.**

1. Find the statements that apply. Both `GuardDbSecret` and `MigrationNeedsDb` do.
2. A Deny is present. That ends the question, even though an Allow also applies.
3. Result: **Deny**, settled by `GuardDbSecret`. This is **explicit deny precedence**: a written Deny that applies overrides every Allow.

#### Representational: the same reasoning as a table and a diagram

Let $d$ be the number of applicable Deny statements and $a$ the number of applicable Allow statements.

| Request | $d$ | $a$ | Decision | Settled by |
| --- | --- | --- | --- | --- |
| Push image | 0 | 1 | Allow | `PushRelease` |
| Write notes | 0 | 0 | Deny (implicit) | no statement |
| Read secret | 1 | 1 | Deny (explicit) | `GuardDbSecret` |

```mermaid
flowchart TD
    R["Request: principal, action, resource"] --> F["Collect EVERY statement that applies"]
    F --> D{"Any applicable Deny?"}
    D -- yes --> X["Deny (explicit): name the Deny statement"]
    D -- no --> A{"Any applicable Allow?"}
    A -- yes --> Y["Allow: name the Allow statement"]
    A -- no --> Z["Deny (implicit): no statement to name"]
```

The diagram shows the order of **your questions**. The order of statements in the file does not matter.

#### Abstract: the invariant rule

$$
\text{decision} =
\begin{cases}
\text{Deny (explicit)} & \text{if } d \ge 1 \\
\text{Allow} & \text{if } d = 0 \text{ and } a \ge 1 \\
\text{Deny (implicit)} & \text{if } d = 0 \text{ and } a = 0
\end{cases}
$$

#### Faded example

A **PodSpec** describes a pod to run. For this example, take it as given that the service account `report-sa` makes cloud requests as the principal `report-runner`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-job
spec:
  serviceAccountName: report-sa
  containers:
    - name: report
      image: repo/shop/report@sha256:<digest>
```

```json
[
  { "Sid": "KeepSales", "Effect": "Deny", "Principal": "report-runner",
    "Action": ["storage:DeleteObject"],
    "Resource": ["bucket/sales/june.csv", "bucket/sales/payroll.csv"] },
  { "Sid": "ReadJune", "Effect": "Allow", "Principal": "report-runner",
    "Action": ["storage:ReadObject"], "Resource": ["bucket/sales/june.csv"] },
  { "Sid": "TidyJune", "Effect": "Allow", "Principal": "report-runner",
    "Action": ["storage:DeleteObject"], "Resource": ["bucket/sales/june.csv"] }
]
```

> [!question] Complete the trace
>
> - R1, read `june.csv`: applicable statement is `ReadJune`, so $d=0$, $a=1$, giving **Allow** by `ReadJune`. (Done for you.)
> - R2, delete `june.csv`: $d=1$, $a=1$. Give the decision and the settling statement.
> - R3, read `payroll.csv`: find $d$, $a$, the decision, and the settling statement.

> [!check]- Answer & Why  
> **R2: Deny (explicit)**, `KeepSales`. `TidyJune` applies too, but any applicable Deny overrides it.
>
> **R3:** $d=0$, $a=0$, so **Deny (implicit)** with no statement. `KeepSales` names `payroll.csv`, but only for deleting, so it does not apply to a read. A statement must fit principal, action, and resource together.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule is built this way

**Why refuse when nothing is said?** Nobody can list every harmful request in advance. If silence meant Allow, a forgotten line would leave an opening that nobody notices. With silence meaning Deny, a forgotten line usually breaks a job, and someone investigates. You saw the same design in a seccomp allowlist whose default action refuses the call.

**Why does Deny beat Allow?** Allow statements pile up over time, often from different authors. A Deny is meant to be a protection that survives the next grant. If the last statement won, anyone who could append a line could cancel it.

**Two denials, two repairs.** The caller may see a similar "access denied" error for both, so the error is only a partial clue.

| Kind of Deny | Cause | Does adding an Allow change it? |
| --- | --- | --- |
| Implicit | No Allow applies | Yes |
| Explicit | A Deny applies | No. The Deny must be changed so it no longer applies |

#### Misconception 1: "The last, or most specific, statement wins"

> [!question] Predict  
> In the workflow policy, you move `GuardDbSecret` to the end. In a second experiment, you move it to the start and give `MigrationNeedsDb` a label saying it is the narrow, approved exception. What changes for Request 3?

> [!check]- Answer & Why  
> **Refute:** nothing changes. In both experiments $d=1$ and $a=1$, so the answer is still Deny by `GuardDbSecret`.
>
> **Repair:** the engine's inputs are which statements apply and what their `Effect` is. Order, labels, and how few resources a statement names are not inputs. The "last one wins" habit comes from settings such as shell variables, where a later assignment overwrites an earlier one. Statements do not overwrite each other.

#### Misconception 2: "If no Deny applies, the request is allowed"

> [!question] Predict  
> `ci-deployer` asks to read `secret/payment-key`. No statement in the workflow policy names that secret. Allow or Deny?

> [!check]- Answer & Why  
> **Refute:** Deny. Here $d=0$, but $a=0$ as well.
>
> **Repair:** having no Deny is necessary for an Allow but not sufficient. You need at least one applicable Allow **and** no applicable Deny.

#### Boundary condition: a Deny covers a request, not an outcome

The next policy writes every name out in full. Still check what it really protects.

```json
[
  { "Sid": "NoDirectRead", "Effect": "Deny", "Principal": "ci-deployer",
    "Action": ["secrets:ReadSecret"], "Resource": ["secret/prod-db-password"] },
  { "Sid": "UpdateStartScript", "Effect": "Allow", "Principal": "ci-deployer",
    "Action": ["storage:WriteObject"], "Resource": ["bucket/deploy/start.sh"] },
  { "Sid": "AppReadsDb", "Effect": "Allow", "Principal": "app-runner",
    "Action": ["secrets:ReadSecret"], "Resource": ["secret/prod-db-password"] }
]
```

One more fact from the bundle: the application server runs as `app-runner`, and it downloads and runs `start.sh` every time it starts.

```mermaid
flowchart LR
    C["ci-deployer"] -->|"write: Allow"| S["start.sh"]
    S -->|"executed at startup as"| A["app-runner"]
    A -->|"read: Allow"| K["prod-db-password"]
    C -.->|"direct read: Deny"| K
```

| Precondition | Action | Gain |
| --- | --- | --- |
| Control of the CI job | Overwrite `start.sh` with attacker commands | Code that will run as `app-runner` |
| Server restarts | Script reads the secret | The database password, which the script can send elsewhere |

Every individual decision is correct, and the Deny works. The engine evaluates **one request from one principal** at a time, so it does not see the chain. Spelling out every name does not remove it. You must trace the chain yourself and cut it, for example by removing `UpdateStartScript`.

#### Where the engine's view ends

The engine knows nothing about kernels. Suppose inspecting a pod's first process shows this:

```text
$ grep CapEff /proc/1/status
CapEff: 000001ffffffffff
```

That is a very broad capability set, typical of a privileged container. Containers share the host kernel and are not VM-grade isolation. An attacker in such a pod may reach the node itself, or its instance metadata endpoint, and obtain the node's credential. Later requests then arrive as a **different principal**, and a Deny written for the pod's principal does not apply to them.

The same limit applies to the build. Scanning a base image (the starting image of a build) for publicly known flaws says nothing about who is allowed to push to `repo/shop/api`. A clean scan does not stop `ci-deployer`, once hijacked, from pushing a harmful image.

---

### Contrasting Cases

All rows concern one principal asking to **read** `report.pdf`.

| Case | Statements present | $d$ | $a$ | Decision | Lesson |
| --- | --- | --- | --- | --- | --- |
| A | Allow read; Deny read | 1 | 1 | Deny, explicit | Deny overrides |
| B | Allow read; a second Allow read | 0 | 2 | Allow | Removing just one Allow revokes nothing |
| C | Deny read only | 1 | 0 | Deny, explicit | Adding an Allow later will not help |
| D | Allow read; Deny **delete** | 0 | 1 | Allow | A Deny for another action is irrelevant |
| E | Allow **write** only | 0 | 0 | Deny, implicit | A grant for another action grants nothing here |

#### Non-example: Linux permission bits

```text
$ ls -l notes.txt
----r--r-- 1 alice staff 12 Dec 25 09:00 notes.txt
```

Alice owns this file. The group and other users can read it, yet Alice (assuming she is not root) is refused. The kernel picks the **one** class that fits her, the owner class, and looks only at those bits.

IAM evaluation does not pick one winning statement by closeness of fit. It gathers every applicable statement, and one that does not apply takes nothing away from the others.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state the three possible outcomes and when each occurs. Then explain why reordering statements can never change a result.

> [!check]- Answer & Why
>
> - Any applicable Deny gives an explicit deny.
> - No applicable Deny and at least one applicable Allow gives Allow.
> - Neither gives an implicit deny.
>
> Reordering changes neither which statements apply nor their effects. So it cannot change whether a Deny or an Allow exists among them.

> [!question] 2. Discrimination  
> All statements are for `build-bot`.
>
| Sid | Effect | Action | Resources |
| --- | --- | --- | --- |
| `PushApi` | Allow | `registry:PushImage` | `repo/shop/api` |
| `PushBoth` | Allow | `registry:PushImage` | `repo/shop/api`, `repo/shop/web` |
| `FreezeWeb` | Deny | `registry:PushImage` | `repo/shop/web` |
| `KeepApi` | Deny | `registry:DeleteImage` | `repo/shop/api` |
>
> Decide, and name what settles each: (1) push `api`, (2) push `web`, (3) delete `web`.

> [!check]- Answer & Why
>
> 1. **Allow**, by `PushApi` and `PushBoth`. Either one is enough. `KeepApi` concerns deletion, so it does not apply.
> 2. **Deny, explicit**, by `FreezeWeb`, which overrides `PushBoth`.
> 3. **Deny, implicit.** No Allow covers deletion, and `KeepApi` names only `api`.

> [!question] 3. Novel transfer: harden and verify  
> The required invariant: `ci-deployer` can neither delete nor overwrite `bucket/releases/v1.tar`, but can still write `v2.tar`. A teammate removed an Allow called `Cleanup`, yet delete requests still succeed. These statements remain:
>
> 
>
```json
[
  { "Sid": "Publish", "Effect": "Allow", "Principal": "ci-deployer",
    "Action": ["storage:WriteObject"],
    "Resource": ["bucket/releases/v1.tar", "bucket/releases/v2.tar"] },
  { "Sid": "Maintain", "Effect": "Allow", "Principal": "ci-deployer",
    "Action": ["storage:DeleteObject"],
    "Resource": ["bucket/releases/v1.tar"] }
]
```
>
> Explain the failure, write the fix, and give probes that could show your fix is wrong.

> [!check]- Answer & Why  
> **Failure:** `Maintain` is a second route to the same grant. Also, `Publish` allows overwriting `v1.tar`, which can destroy its contents without any delete request.
>
> **Fix:** remove `Maintain`, and remove `v1.tar` from `Publish`. That gives least privilege through implicit deny. To protect `v1.tar` against a future Allow as well, add:
>
> 
>
```json
{ "Sid": "ProtectV1", "Effect": "Deny", "Principal": "ci-deployer",
  "Action": ["storage:DeleteObject", "storage:WriteObject"],
  "Resource": ["bucket/releases/v1.tar"] }
```
>
> **Probes:** use a permission query, so that a broken policy does not destroy the file during testing.
>
| Query as `ci-deployer` | Required answer |
| --- | --- |
| Delete `v1.tar` | Deny |
| Write `v1.tar` | Deny |
| Write `v2.tar` | Allow |
>
> The third probe matters because a fix that refuses everything would pass the first two and break the release. These probes cover only this principal's direct requests. You would still need to trace chains through other principals.

> [!question] 4. Spiral link: RBAC (ch04.it06)  
> In Kubernetes, one RoleBinding lets a service account `get` secrets in a cluster namespace. A teammate adds a second RoleBinding to a Role with no secret rules, hoping to restrict it. What happens, and how does RBAC differ from the engine in this unit?

> [!check]- Answer & Why  
> The service account can still get secrets. RBAC has implicit deny and explicit allows, but **no Deny rules**. Grants only add up, so a second binding cannot subtract anything. To revoke, you must remove or narrow **every** rule and binding that grants the access. The IAM rule in this unit offers that option and also an explicit Deny that overrides grants.

---

### Retention Anchors

**Primitives**

- **Implicit deny:** no applicable Allow or Deny, so the request is refused.
- **Explicit allow:** an applicable Allow grants the request, provided no Deny applies.
- **Explicit deny precedence:** any applicable Deny settles the request.

**Causal edges**

- Collect all applicable statements → check for Deny → check for Allow → otherwise refuse.
- Several applicable Allows → removing one leaves access in place.
- A correct Deny on one request → other principals and other actions may still reach the same outcome.

**Refuted misconceptions**

- "The last or most specific statement wins." Order and narrowness are not inputs.
- "No Deny means Allow." An Allow must exist.
- "Fully spelled-out names prevent escalation." Exact grants can still chain.
- "The container or a clean image scan covers the gap." Neither one changes what a credential is permitted to do.

**One line to keep:** Deny if any Deny applies; otherwise Allow only if some Allow applies.
