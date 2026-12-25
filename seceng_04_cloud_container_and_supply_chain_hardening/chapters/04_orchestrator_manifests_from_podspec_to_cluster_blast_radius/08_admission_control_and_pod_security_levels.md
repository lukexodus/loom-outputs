## Admission Control and Pod Security Levels

### Advance Organizer

**Where you are.** You can already read a Pod manifest and spot dangerous fields. This unit makes the cluster refuse them automatically.

**Refreshers.**

- A manifest can name a seccomp (system-call filter) profile, and leaving the field out can mean that no filter applies.
- Fields such as `privileged`, `hostPID` and `hostPath` connect a Pod to its node.

**Three new ideas:** the admission check, three Pod security levels, and a custom rule written as a true-or-false test.

| Word used below | Plain meaning |
| --- | --- |
| `kubectl` | The command-line client that sends requests to the cluster API server |
| Label | A key-value tag attached to a cluster object |
| Deployment | An object holding a Pod *template*. The cluster creates Pods from it through a helper object called a ReplicaSet |
| Kubelet | The agent on each node that starts containers |

Examples assume a current Kubernetes release (custom rules of this kind need 1.30 or later). Terminal output is illustrative, and exact wording varies.

> [!question] Entry Prediction  
> A Deployment in namespace `shop` is running one Pod with `privileged: true`. An administrator now sets `shop` to the strictest security level.
>
> 1. What happens to the running Pod?
> 2. What happens if that Pod is later deleted?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **It keeps running, still privileged.** The check examines requests that write to the cluster. Changing a label on the namespace does not stop any process.
> 2. **The replacement is refused.** The Deployment asks for a new Pod with the same template, and that request is checked. You are left with no Pod until the template is fixed.
>
> Tightening the level can therefore leave today's risk in place *and* cause a later outage.

### Concrete-to-Abstract Model

#### A concrete refusal

This manifest looks harmless:

```yaml
# web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: shop
spec:
  containers:
  - name: web
    image: registry.example.com/shop/web:1.4
```

Submitted to a namespace set to `restricted`:

```text
$ kubectl apply -f web.yaml
Error from server (Forbidden): ... pods "web" is forbidden:
violates PodSecurity "restricted:latest":
  allowPrivilegeEscalation != false (...),
  unrestricted capabilities (... must set capabilities.drop=["ALL"]),
  runAsNonRoot != true (...),
  seccompProfile (... "RuntimeDefault" or "Localhost")
```

Nothing dangerous was *requested*. The Pod was refused because four protections were not *stated*.

#### Idea 1: the check happens before storage

An **admission check** inspects a write request after the server knows who you are and that you are allowed to make it, but **before the object is stored**.

```mermaid
flowchart TD
    R["Manifest sent to API server"] --> A{"Authentication: who is this?"}
    A -- unknown --> X1["Refused"]
    A -- known --> B{"Authorization: may they create Pods here?"}
    B -- no --> X2["Refused"]
    B -- yes --> M["Admission part 1: may fill in or change fields"]
    M --> V{"Admission part 2: security level and custom rules"}
    V -- any check fails --> X3["Refused, nothing stored"]
    V -- all pass --> S["Object stored"]
    S --> K{"Kubelet: can this container start?"}
    K -- no --> X4["Object exists but Pod is stuck"]
    K -- yes --> P["Process runs; kernel checks each operation"]
```

**Which layer said no?** The wording and the leftover state tell you.

| Layer | Typical signal | Was the object stored? |
| --- | --- | --- |
| Authentication | `Unauthorized` | No |
| Authorization (RBAC, the role and binding rules) | `Forbidden: User ... cannot create resource "pods"` | No |
| Admission, security level | `Forbidden: ... violates PodSecurity` | No |
| Admission, custom rule | `ValidatingAdmissionPolicy ... denied request` | No |
| Kubelet | Status such as `CreateContainerConfigError` | Yes |
| Kernel | `Operation not permitted` inside the container | Yes, and running |

Both RBAC and the security level say `Forbidden`, so read the rest of the message.

#### Idea 2: three levels

Kubernetes defines three cumulative levels. Baseline is a minimal restriction that blocks known privilege escalations, and Restricted is a heavy restriction that follows current Pod hardening practice. Privileged imposes no restrictions at all. [kubernetes](https://www.kubernetes.io/docs/concepts/security/pod-security-standards)

You apply a level by labelling a namespace:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
```

The label names a *mode*. `enforce` rejects a violating Pod, while `audit` only adds a note to the server's activity log. `warn` shows the user a warning and lets the request through. Pinning a version number instead of `latest` keeps results repeatable across upgrades. A namespace with no label behaves as `privileged` unless the cluster's own configuration sets another default. [kubernetes](https://kubernetes.io/docs/concepts/security/pod-security-admission/?WT.mc_id=ravikirans)[kubernetes](https://www.kubernetes.io/docs/concepts/security/pod-security-admission/)

**Naming trap:** the `privileged` *level* means "check nothing". The `privileged: true` *field* asks for a powerful container.

This table covers the fields you will meet most. It is not the full specification.

| Manifest has | privileged | baseline | restricted |
| --- | --- | --- | --- |
| `privileged: true` | admit | reject | reject |
| `hostPID`, `hostIPC` or `hostNetwork: true` | admit | reject | reject |
| A `hostPath` volume | admit | reject | reject |
| Added capability `SYS_ADMIN` | admit | reject | reject |
| Seccomp `Unconfined` | admit | reject | reject |
| Seccomp field absent | admit | **admit** | reject |
| `runAsNonRoot: true` absent | admit | **admit** | reject |
| `allowPrivilegeEscalation: false` absent | admit | **admit** | reject |
| Capabilities `drop: ["ALL"]` absent | admit | **admit** | reject |
| `readOnlyRootFilesystem` absent | admit | admit | **admit** |

**The pattern.** Baseline mostly says "you must not ask for this." Restricted adds "you must say this explicitly."

Restricted also limits which volume types may be used and forbids `runAsUser: 0`. The only capability it lets you add back is `NET_BIND_SERVICE`. Init containers (which run first) and ephemeral containers (added later for debugging) are checked too. [docs.kubernetes.io](https://v1-32.docs.kubernetes.io/docs/concepts/security/pod-security-standards/)

**Invariant:** under `enforce`, no newly submitted, non-exempt Pod that violates the level gets stored.

**Probe that can fail:** submit a known-bad Pod with `kubectl apply --dry-run=server -f bad-pod.yaml`. A server dry run performs the checks without storing anything. If the Pod is accepted, your invariant is false.

#### Idea 3: a rule is a true-or-false test

A manifest is a tree of key-value maps and lists. A **policy rule** asks one question about that tree. **True passes. False rejects.**

Kubernetes writes these questions in CEL (Common Expression Language):

| CEL | Meaning |
| --- | --- |
| `object` | The manifest being submitted |
| `object.spec.x` | Follow the keys `spec`, then `x` |
| `has(object.spec.x)` | Is the key `x` present? |
| `&&`, `||`, `!` | and, or, not |
| `list.all(c, test)` | The test is true for every item, called `c` |

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: predict all three levels

```yaml
apiVersion: v1
kind: Pod
metadata: { name: metrics, namespace: shop }
spec:
  serviceAccountName: deployer
  securityContext:
    runAsNonRoot: true
    seccompProfile: { type: RuntimeDefault }
  containers:
  - name: agent
    image: downloads.example.net/tools/agent:latest
    securityContext:
      allowPrivilegeEscalation: false
      capabilities: { drop: ["ALL"] }
```

1. **Privileged level:** admit, because nothing is checked.
2. **Baseline:** admit. There is no host access, added capability or `Unconfined` profile.
3. **Restricted:** admit. All four required statements are present. `runAsNonRoot` and seccomp are set for the whole Pod, and the other two on its only container.

**Now trace the risk that remains.** Assume `deployer` is bound to a role that can read Secrets, and token mounting has not been turned off.

| Precondition | Action | Gain |
| --- | --- | --- |
| Attacker controls what `latest` points to | Publishes a malicious image, pulled at a later start | Code running in the Pod |
| Code in the Pod, token file mounted | Sends the token to the API server | Acts as `deployer` |
| `deployer` may read Secrets | Reads them | Stolen credentials |

**Misconception repair: "Restricted also vets RBAC and image origin."** It does neither. This Pod passes the strictest level while carrying a complete attack path. The level did not evaluate what `deployer` may do, or who built the image. You need separate cut points: a narrower binding, no token mount, and a rule on images.

#### Faded example 1: you finish the prediction

> [!question] Predict each level
>
> 
>
```yaml
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile: { type: RuntimeDefault }
  initContainers:
  - name: setup
    image: registry.example.com/shop/setup:2
    securityContext:
      capabilities: { add: ["CHOWN"] }
  containers:
  - name: app
    image: registry.example.com/shop/app:2
    securityContext:
      allowPrivilegeEscalation: false
      capabilities: { drop: ["ALL"] }
```
>
> - privileged: admit, because nothing is checked.
> - baseline: ______ because ______
> - restricted: ______ because ______

> [!check]- Answer & Why
>
> - **Baseline: admit.** `CHOWN` is on baseline's short list of capabilities that may be added, and nothing else is forbidden.
> - **Restricted: reject**, for three reasons, all in the init container: `allowPrivilegeEscalation: false` is missing, `drop: ["ALL"]` is missing, and `CHOWN` may not be added.
>
> The clean `app` container does not rescue the Pod. One failing container fails the whole manifest.

#### Misconception repair: "Tightening the level fixes running workloads"

```text
$ kubectl label --overwrite ns shop \
    pod-security.kubernetes.io/enforce=restricted
Warning: existing pods in namespace "shop" violate the new
PodSecurity enforce level "restricted:latest"
Warning: debug-7d9: privileged, ...
namespace/shop labeled

# kubectl exec runs a command inside an existing container
$ kubectl exec -n shop debug-7d9 -- grep CapEff /proc/1/status
CapEff: 000001ffffffffff
```

Changing the enforce label tests the existing Pods and reports violations as warnings. The label still changes, and the capability mask shows the process still holds its broad powers. [kubernetes](https://www.kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-namespace-labels/)

Deployments add a second surprise. `warn` and `audit` check workload objects such as Deployments, but `enforce` checks only the resulting Pods. So a bad Deployment can be **accepted and stored** while every Pod it tries to create is refused. Look for the refusal in the ReplicaSet's events (its recent activity messages). [docs.kubernetes.io](https://v1-35.docs.kubernetes.io/docs/concepts/security/pod-security-admission/)

A safe rollout runs in this order:

1. Preview with the label command plus `--dry-run=server`.
2. Fix the Pod templates.
3. Enforce the level.
4. Replace the old Pods, then inspect the new ones.

#### Worked example 2: a custom rule

**Requirement:** every Pod in `shop` must turn off automatic token mounting. No level checks this.

**Step 1: write the test that is true for a good manifest.**

```text
has(object.spec.automountServiceAccountToken) &&
object.spec.automountServiceAccountToken == false
```

The `has` part matters because a missing field must fail here. Leaving it out normally means the token *is* mounted.

**Step 2: wrap the test in a policy, then bind it.** The policy says *what* to test. The binding says *where* and *what to do on failure*.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-no-token
spec:
  failurePolicy: Fail          # cannot evaluate -> refuse
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["pods"]
  validations:
  - expression: >-
      has(object.spec.automountServiceAccountToken) &&
      object.spec.automountServiceAccountToken == false
    message: "Set automountServiceAccountToken: false"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-no-token-shop
spec:
  policyName: require-no-token
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: shop
```

**Step 3: probe all three cases** with a server dry run. Use Pods that already satisfy `restricted`, so that only the token field varies.

| Field in the Pod | Test result | Outcome |
| --- | --- | --- |
| absent | false | rejected |
| `true` | false | rejected |
| `false` | true | admitted |

**Limit:** this rule tests one field, not every route to a token. A manifest could still declare its own volume that projects a token into the Pod. Closing that route needs a second test.

#### Faded example 2: restrict images

> [!question] Fill the blanks  
> Every main and init container must use an image from your `shop` area of the registry, pinned by content digest.
>
> 
>
```yaml
validations:
- expression: >-
    object.spec.containers.all(c,
      c.image.startsWith("registry.example.com/shop/")
      ____ c.image.contains("@sha256:"))
- expression: >-
    !has(object.spec.initContainers) ____
    object.spec.initContainers.all(c, ______)
```
>
> Then predict: does `registry.example.com.evil.net/shop/app@sha256:...` pass?

> [!check]- Answer & Why
>
> - First blank: `&&`, because the source **and** the pinning are both required.
> - Second blank: `||`. Read it as "there are no init containers, **or** all of them pass." With `&&`, every Pod without init containers would be refused.
> - Third blank: the same two-part test used for main containers.
> - The look-alike image **fails**. After `.com` it has `.`, while the required prefix has `/`. A prefix without that trailing slash would have let it through.
>
> A complete rule must also cover ephemeral containers: add a similar test and list `pods/ephemeralcontainers` under `resources`. A digest fixes *which bytes* run. It does not prove who built them or that they are safe.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A team enforces `restricted`, applies a privileged **Deployment** as a test, and sees `created` with a warning. They conclude that enforcement is broken. Explain what happened and give a better probe.

> [!check]- Answer & Why  
> `enforce` judges Pod objects, not the Deployment holding the template. The Deployment was stored, but creation of its Pods should be refused. The warning came from warning-mode behavior, or a server default for it, not from a rejection.
>
> A better probe is a server dry run of a bare bad **Pod**, which must be rejected. To check the Deployment itself, confirm that no Pod appeared and read the ReplicaSet's events.

> [!question] 2. Apply it to a new bundle  
> Namespace `build` has `enforce: baseline` and `warn: restricted`.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata: { name: builder, namespace: build }
spec:
  shareProcessNamespace: true   # containers see each other's processes
  containers:
  - name: builder
    image: registry.example.com/ci/builder:2
    securityContext:
      runAsUser: 0
      seccompProfile: { type: Unconfined }
```
>
> a. Is it admitted as written, and why?  
> b. You delete the `seccompProfile` line. What happens now, and what filtering can you count on?  
> c. Write a CEL test that forbids process-namespace sharing.  
> d. You bind that rule with `Deny`. What happens to a `builder` Pod that was already running with sharing on?

> [!check]- Answer & Why  
> **a. Rejected** by baseline, because seccomp is explicitly `Unconfined`. Running as UID 0 is allowed at baseline.
>
> **b. Admitted**, with `restricted` warnings (including root user and missing seccomp). Baseline accepts an absent profile, so you cannot count on any filter unless you know the node applies one by default. Stating `RuntimeDefault` removes that doubt.
>
> **c.**
>
> 
>
```text
!has(object.spec.shareProcessNamespace) ||
object.spec.shareProcessNamespace == false
```
>
> Here an absent field is safe, because sharing is off by default. That is why this test begins with `!has ... ||`, while the token test used `has ... &&`. No built-in level checks this field.
>
> **d. It keeps running.** The rule acts on later write requests. You must replace the Pod with a corrected one and then verify it.

### Retention Anchors

**Core primitives**

- **Admission check:** a gate on write requests, before storage.
- **Levels:** `privileged` checks nothing, `baseline` blocks known escalations, `restricted` also demands explicit hardening.
- **Rule:** a manifest question where true passes and false rejects.

**Causal edges**

- Refused at admission → the object is not stored.
- Enforce on a namespace → bad new Pods are refused, while running Pods continue.
- Bad Deployment template → Deployment stored, Pods refused.
- Absent field → may pass baseline, and fails restricted for the four required statements.

**Boundary conditions**

- A level does not judge RBAC permissions, image origin or read-only root filesystem.
- Admission reads the manifest. It does not inspect the image contents or the rules inside a `Localhost` seccomp file.
- An admitted `restricted` Pod still shares the node's kernel. It does not gain the isolation of a virtual machine.
- Cluster administrators can configure exemptions, and exempt requests skip all three modes. Check for them when a probe behaves unexpectedly. [kubernetes](https://kubernetes.io/docs/concepts/security/pod-security-admission/?WT.mc_id=ravikirans)
- Newer releases may relax some non-root checks for Pods that use user namespaces, so check your version's specification.
