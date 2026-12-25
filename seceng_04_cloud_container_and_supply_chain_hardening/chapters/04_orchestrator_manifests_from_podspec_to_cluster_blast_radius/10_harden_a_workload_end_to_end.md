## Harden a Workload End to End

### Advance Organizer

**Goal.** Starting from blank files, you will write the manifests for a described service and then show that each forbidden action fails.

**Quick refreshers**

- **Hardened container (ch03.it08):** run a minimal, non-root image with only the runtime powers it needs.
- **Ordinary permissions (ch04.it07):** harmless-looking grants, such as creating workloads, can lead to more access.
- **Admission control (ch04.it08):** the cluster can reject a pod that breaks a Pod Security level before storing it.
- **Network policy (ch04.it09):** deny all traffic by default, allow only named flows, and keep pods away from the instance metadata endpoint (a local address that may hand out the machine's credentials).

**New ideas in this unit**

| Term | Meaning |
| --- | --- |
| **Least-privilege manifest set** | All the manifests for one service, where every grant traces to a written need and every important refusal has a test. |
| **Permission query for a given identity** | Asking the cluster, "May this identity do this verb on this resource?" without doing it. |
| **In-pod negative probe** | A command run inside the pod that attempts a forbidden action. It passes only if the attempt fails **for the expected reason**. |

**When to use this procedure:** you are creating a new workload, or reviewing one whose manifests you do not trust.

**Scope and defaults.** This unit covers the cluster half of a deployment bundle. Cloud permission documents and build pipeline files come in later chapters. We assume Linux nodes, a Kubernetes-style cluster whose network add-on enforces network policy, and a single bare Pod. Real deployments usually wrap the same pod settings in a controller (an object that creates and replaces pods for you).

```mermaid
flowchart TD
  N["Written needs of the service"] --> M["Manifests that grant only those needs"]
  N --> X["List of forbidden actions"]
  M --> A["Apply to the cluster"]
  A --> P["Positive test: needed actions work"]
  A --> Q["Permission queries: identity is refused"]
  X --> Q
  X --> R["In-pod negative probes: attempts fail"]
  A --> R
  P --> D{"All results as expected, for the expected reason?"}
  Q --> D
  R --> D
  D -->|"no"| M
  D -->|"yes"| E["Keep manifests and probes together"]
```

---

> [!question] Entry Prediction  
> A team applies their "hardened" pod. The cluster reports no errors and the app answers requests. To check the read-only filesystem, they run `touch /etc/test` inside the pod, which runs as UID 10001. It prints `Permission denied`.
>
> Have they shown that the root filesystem is read-only?

> [!check]- Answer & Why  
> **No.** `/etc` is normally owned by root, so ordinary permission bits already stop UID 10001 from creating files there. The same message would appear with a writable filesystem.
>
> A read-only mount produces a different error, `Read-only file system`. A refusal counts as evidence only when you know **which layer refused**. The other two observations (applied cleanly, app works) say nothing about what the pod is forbidden to do.

---

### Conceptual Why + Worked Example

#### Why the procedure works

A manifest that applies cleanly is only well formed enough to be accepted. A working app proves only that you did not remove too much. An unhardened pod passes both checks.

| Check | Unhardened pod | Hardened pod | Tells them apart? |
| --- | --- | --- | --- |
| Manifest applies | yes | yes | No (unless admission rejects) |
| App answers requests | yes | yes | No |
| Can write to program files | maybe | no | **Yes** |
| Token can list Secrets | maybe | no | **Yes** |
| Can reach the metadata endpoint | maybe | no | **Yes** |

So you write two lists first: what the service **needs**, and what it **must not** be able to do. This is the ch00.it07 rule again: every invariant (a statement that must stay true) gets a probe that can fail.

#### The service

> `report-api` runs in the cluster namespace `receipts`. It listens on TCP port 8080 for pods labelled `app: web`. It queries the database pods labelled `app: db` on TCP 5432. While running, its code re-reads one ConfigMap (a stored object for non-secret settings) named `report-settings` through the cluster API. It writes temporary files to `/tmp`. Its image is Python-based and runs as UID 10001.

TCP is the usual protocol for reliable connections. The database is reachable by the stable name `db`, which the cluster provides through a Service (one name and address that forwards to a set of pods).

#### Step 0: Turn the description into needs and refusals

| Need | Grant | Forbidden neighbour to test |
| --- | --- | --- |
| Serve `web` | Inbound 8080 from `app: web` | Inbound from any other pod |
| Query database | Outbound 5432 to `app: db` | Outbound to anything unlisted, including metadata |
| Read one setting object | `get` on that one ConfigMap | Reading Secrets, creating pods |
| Temporary files | One writable `/tmp` | Writing anywhere in the image |
| Run the program | UID 10001 | Root, capabilities, privilege gain |

**Why first:** if you write YAML first, you tend to justify whatever you typed.

#### Step 1: Namespace and identity

`00-namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: receipts
  labels:
    pod-security.kubernetes.io/enforce: restricted   # reject weak pods at admission
    pod-security.kubernetes.io/enforce-version: latest
```

`10-identity.yaml` (the `---` line separates objects in one file)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: report-api                     # its own identity, shared with no one
  namespace: receipts
automountServiceAccountToken: false    # safe default for any pod using this account
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role                             # limited to one namespace
metadata:
  name: report-api-read-settings
  namespace: receipts
rules:
  - apiGroups: [""]                    # "" means the core group of object types
    resources: ["configmaps"]
    resourceNames: ["report-settings"] # this object only
    verbs: ["get"]                     # read it; no list, no change
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: report-api-read-settings
  namespace: receipts
subjects:
  - kind: ServiceAccount
    name: report-api
    namespace: receipts
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: report-api-read-settings
```

**Why:** this is role-based access control (RBAC). A Role lists what may be done, and a binding says who may do it. If the app only needed settings at startup, you could mount the ConfigMap as files and give it no token and no Role at all.

#### Step 2: The pod

`20-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-api
  namespace: receipts
  labels:
    app: report-api                  # network rules select the pod by this label
spec:
  serviceAccountName: report-api
  automountServiceAccountToken: true # deliberate exception: the code calls the API
  securityContext:                   # applies to the whole pod
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: RuntimeDefault           # the runtime's system-call filter
  containers:
    - name: app
      image: registry.example/report-api@sha256:REPLACE_WITH_YOUR_DIGEST
      ports:
        - containerPort: 8080
      securityContext:               # applies to this container
        privileged: false
        allowPrivilegeEscalation: false   # sets no_new_privs
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      resources:
        limits:
          memory: 256Mi              # about 256 million bytes
          cpu: 500m                  # half of one processor core
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir:                      # empty scratch space, deleted with the pod
        sizeLimit: 64Mi
```

**Why:** these are your ch03.it08 runtime flags written as fields. The digest fixes exactly which image bytes run. There is no `hostPath`, and the host PID, network and IPC flags are left at their default of false.

#### Step 3: The network

`30-network.yaml`. Replace `10.0.0.10` and `6443` with your cluster API server's real address and port, shown by `kubectl get endpointslices -n default` (`kubectl` is the cluster's command-line client).

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: receipts
spec:
  podSelector: {}                    # every pod in this namespace
  policyTypes: ["Ingress", "Egress"] # inbound and outbound
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: report-api-allow
  namespace: receipts
spec:
  podSelector:
    matchLabels: {app: report-api}
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - podSelector:
            matchLabels: {app: web}
      ports: [{protocol: TCP, port: 8080}]
  egress:
    - to:                            # the database
        - podSelector:
            matchLabels: {app: db}
      ports: [{protocol: TCP, port: 5432}]
    - to:                            # DNS: turns names into IP addresses
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: kube-system}
          podSelector:
            matchLabels: {k8s-app: kube-dns}
      ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]
    - to:                            # cluster API server
        - ipBlock: {cidr: 10.0.0.10/32}   # /32 means exactly this one address
      ports: [{protocol: TCP, port: 6443}]
```

**Why:** the permission to read the ConfigMap is useless if the network blocks the API server, and every layer must permit a needed action. UDP is a second transport protocol that DNS commonly uses.

Because `default-deny` covers the whole namespace, `web` also needs an outbound allow and `db` an inbound allow. Those belong in their own manifest sets, and we assume they exist.

#### What each control cuts

```mermaid
flowchart LR
  F["Precondition: attacker runs code as the app"]
  F -->|"cut: read-only root filesystem"| A["Gain: altered program files"]
  F -->|"cut: non-root, no capabilities, no_new_privs"| B["Gain: more power inside the pod"]
  F -->|"narrowed: seccomp filter"| K["Gain: reach a kernel flaw"]
  F -->|"cut: one-object Role"| C["Gain: Secrets or new workloads"]
  F -->|"cut: default-deny egress"| D["Gain: metadata credentials"]
  F -->|"NOT cut"| E["Gain: whatever the app itself may do"]
```

The last edge matters. An attacker inside `report-api` can still query the database and read the settings. Least privilege **limits** damage; it does not remove it.

Note "narrowed" for seccomp. All containers on a node share one kernel, so a container does **not** isolate like a virtual machine (VM) with its own guest kernel. A kernel flaw reachable through an allowed system call can bypass these settings.

#### Step 4: Apply and run the positive test

```bash
kubectl apply -f 00-namespace.yaml
kubectl apply -f .
kubectl -n receipts get pod report-api     # expect Running
```

Then send a real request from `web` and confirm that the report comes back with database data. This shows you did not remove too much, and nothing more.

#### Step 5: Permission queries

`--as` asks the question on behalf of the service account. You need the `impersonate` permission to use it.

```bash
SA=system:serviceaccount:receipts:report-api
kubectl auth can-i get configmap/report-settings -n receipts --as=$SA   # yes
kubectl auth can-i get configmap/other -n receipts --as=$SA             # no
kubectl auth can-i list secrets -n receipts --as=$SA                    # no
kubectl auth can-i create pods -n receipts --as=$SA                     # no
kubectl auth can-i create deployments.apps -n receipts --as=$SA         # no
kubectl auth can-i get secrets -n kube-system --as=$SA                  # no
kubectl auth can-i --list -n receipts --as=$SA                          # read every line
```

**Why both `yes` and `no`:** the `yes` shows you are asking about the right identity. A misspelled account name would answer `no` to nearly everything and look wonderfully secure.

**Why `--list`:** individual questions test only the grants you thought of. Expect a few basic lines that every signed-in identity gets (such as asking about its own permissions), plus your ConfigMap rule. Explain anything else.

#### Step 6: In-pod negative probes

**Probe A: process privileges**

```bash
kubectl -n receipts exec report-api -- python3 -c "print(open('/proc/1/status').read())"
```

Expected lines:

```text
Uid:        10001  10001  10001  10001
CapPrm:     0000000000000000
CapEff:     0000000000000000
CapBnd:     0000000000000000
NoNewPrivs: 1
Seccomp:    2            (2 means a filter is active)
```

**Probe B: writing**

```bash
kubectl -n receipts exec report-api -- python3 -c "
for p in ('/etc/probe', '/tmp/probe'):
    try:
        open(p, 'w').close(); print(p, 'WROTE')
    except OSError as e:
        print(p, 'errno', e.errno)
"
```

Expect `/etc/probe errno 30` (read-only filesystem) and `/tmp/probe WROTE`. Error 13 (permission denied) would **not** pass.

**Probe C: the token.** This uses the pod's real credential against the real API. The numbers printed are response codes: 200 means success, 403 means the identity is known but refused.

```bash
kubectl -n receipts exec -i report-api -- python3 - <<'EOF'
import ssl, urllib.request, urllib.error
d = '/var/run/secrets/kubernetes.io/serviceaccount/'
token = open(d + 'token').read()
ctx = ssl.create_default_context(cafile=d + 'ca.crt')
base = 'https://kubernetes.default.svc/api/v1/namespaces/receipts/'
for path in ('configmaps/report-settings', 'secrets', 'pods'):
    req = urllib.request.Request(base + path, headers={'Authorization': 'Bearer ' + token})
    try:
        print(path, urllib.request.urlopen(req, context=ctx, timeout=5).status)
    except urllib.error.HTTPError as e:
        print(path, e.code)
    except OSError as e:
        print(path, 'no answer', e)
EOF
```

Expect `200`, `403`, `403`. "No answer" is not a pass: it means you never reached the permission check.

**Probe D: the network**

```bash
kubectl -n receipts exec -i report-api -- python3 - <<'EOF'
import socket
for host, port in (('db', 5432), ('169.254.169.254', 80), ('1.1.1.1', 443)):
    try:
        socket.create_connection((host, port), timeout=3).close()
        print(host, port, 'OPEN')
    except OSError as e:
        print(host, port, 'FAILED', e)
EOF
```

Expect `db` to be `OPEN` and the other two (the metadata address and a public internet address) to be `FAILED`.

Now run the same code from a **control pod** in a test namespace with no network policy (drop the `db` entry there). The forbidden targets should be `OPEN`. If they fail there too, your network has no route to them anyway, so record that invariant as **untested**, not passed.

---

### Faded Example

> `thumbnailer` runs in `receipts` as UID 10002. It takes jobs from pods labelled `app: queue` on TCP 6379, looks up names with DNS, and writes working files to `/work`. Nothing connects to it. It never calls the cluster API.

> [!question] Fill in blanks ① to ⑥
>
> 
>
```yaml
apiVersion: v1
kind: ServiceAccount
metadata: {name: thumbnailer, namespace: receipts}
automountServiceAccountToken: ____   # ①
# ② Which Role and RoleBinding do you write?
---
apiVersion: v1
kind: Pod
metadata:
  name: thumbnailer
  namespace: receipts
  labels: {app: thumbnailer}
spec:
  serviceAccountName: thumbnailer
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10002
    runAsGroup: 10002
    seccompProfile: {type: ____}       # ③
  containers:
    - name: app
      image: registry.example/thumbnailer@sha256:REPLACE_WITH_YOUR_DIGEST
      securityContext:
        # ④ write the three hardening settings
      resources:
        limits: {memory: 256Mi, cpu: 500m}
      volumeMounts:
        - {name: work, mountPath: /work}
  volumes:
    - name: work
      emptyDir: {sizeLimit: 128Mi}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: thumbnailer-allow, namespace: receipts}
spec:
  podSelector:
    matchLabels: {app: thumbnailer}
  policyTypes: ["Ingress", "Egress"]
  # ⑤ write the inbound and outbound rules
```
>
> ⑥ Name one probe that shows the pod holds no token, and the control that shows your probe can give the other answer.

> [!check]- Answer & Why  
> **① `false`.** No API calls means no token. A stolen process then has no cluster credential to steal from this pod.
>
> **② None.** The least grant is no grant. Still run `can-i --list` for this account, because a binding made to a *group* of all service accounts could give it rights you never wrote.
>
> **③ `RuntimeDefault`.** If the field is absent, you may get no filter, and `restricted` admission rejects the pod.
>
> **④**
>
> 
>
```yaml
allowPrivilegeEscalation: false
readOnlyRootFilesystem: true
capabilities:
  drop: ["ALL"]
```
>
> **⑤** Write no `ingress` entries. Listing `Ingress` in `policyTypes` with no rules allows nothing inbound.
>
> 
>
```yaml
egress:
  - to:
      - podSelector:
          matchLabels: {app: queue}
    ports: [{protocol: TCP, port: 6379}]
  - to:
      - namespaceSelector:
          matchLabels: {kubernetes.io/metadata.name: kube-system}
        podSelector:
          matchLabels: {k8s-app: kube-dns}
    ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]
```
>
> There is **no** API server rule. Copying it from `report-api` would grant a flow with no need behind it.
>
> **⑥** Inside the pod, assuming the image has Python:
>
> 
>
```bash
kubectl -n receipts exec thumbnailer -- python3 -c "import os; print(os.path.exists('/var/run/secrets/kubernetes.io/serviceaccount/token'))"
```
>
> Expect `False`. The same command in `report-api` prints `True`, so the probe can tell the two states apart.

---

### Boundary Conditions & Failure Modes

#### Controls that look present but do less than you think

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Network add-on does not enforce policy | Policies apply cleanly and block nothing | Run probe D against a control |
| A second policy selects the same pod | Allows add together, so the pod gains flows | List all policies in the namespace and probe again |
| `namespaceSelector` and `podSelector` written as two list items | Means "either one", which is much wider than "both" | Keep them in one item when you mean both |
| Pod uses the host network | Pod network rules may not apply | Keep the host network flag false |
| Another binding, or one in another namespace | Your narrow Role is not the whole story | Run `--list` and query other namespaces |
| `list` or `create` with `resourceNames` | `create` cannot be limited by object name, and `list` only in a restricted form | Treat those verbs as broad |

#### Limits of the evidence

- **A permission query checks authorization only.** It says nothing about network reach or whether admission would reject an object.
- **`restricted` admission is a floor.** It does not require a read-only root filesystem, a digest, resource limits, a narrow Role or any network policy.
- **`/tmp` is still writable.** An attacker may be able to place and run files there.
- **No interpreter in the image?** Run a short-lived *twin probe pod* with the same namespace, service account, labels and pod settings, using an image that has tools. This tests the settings, not the contents of the real image.
- **Untrusted code or hostile tenants** (separate customers who must not reach each other) may need a sandboxed runtime or a VM. No pod field gives a shared kernel VM-grade isolation.
- **A clean image scan is not a clean deployment.** A scanner that looks for publicly known flaws (often labelled CVEs) in base-image packages does not check your grants or show who built the image.
- **Things change.** A later binding or policy can undo a result, so rerun the probes after changes.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build from blank files  
> `exporter` runs in cluster namespace `shop` (already enforcing `restricted`, with a default-deny policy). It serves TCP 9100 to pods labelled `app: collector` in namespace `monitoring`. It lists the pods in `shop` through the cluster API. It writes no files. Its image is a single program with no shell and no interpreter, running as UID 10003.
>
> Without looking back, write the identity, RBAC, pod and network manifests. Then list your permission queries and negative probes, with the expected result of each.

> [!check]- Answer & Why  
> **Identity and RBAC**
>
> 
>
```yaml
apiVersion: v1
kind: ServiceAccount
metadata: {name: exporter, namespace: shop}
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: exporter-list-pods, namespace: shop}
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: exporter-list-pods, namespace: shop}
subjects:
  - {kind: ServiceAccount, name: exporter, namespace: shop}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: exporter-list-pods}
```
>
> **Pod**
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: exporter
  namespace: shop
  labels: {app: exporter}
spec:
  serviceAccountName: exporter
  automountServiceAccountToken: true
  securityContext:
    runAsNonRoot: true
    runAsUser: 10003
    runAsGroup: 10003
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: app
      image: registry.example/exporter@sha256:REPLACE_WITH_YOUR_DIGEST
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: {drop: ["ALL"]}
      resources:
        limits: {memory: 128Mi, cpu: 250m}
```
>
> **Network** (replace the API address and port)
>
> 
>
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: exporter-allow, namespace: shop}
spec:
  podSelector:
    matchLabels: {app: exporter}
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: monitoring}
          podSelector:              # same item: BOTH must match
            matchLabels: {app: collector}
      ports: [{protocol: TCP, port: 9100}]
  egress:
    - to:
        - ipBlock: {cidr: 10.0.0.10/32}
      ports: [{protocol: TCP, port: 6443}]
    - to:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: kube-system}
          podSelector:
            matchLabels: {k8s-app: kube-dns}
      ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]
```
>
> **Permission queries:** `list pods -n shop` is `yes`. `list secrets -n shop`, `create pods -n shop` and `list pods -n kube-system` are `no`. Read `--list` for extras.
>
> **Probes** (from a twin probe pod, because the real image has no tools):
>
> - `/proc/1/status` in the twin: UID 10003, empty capability sets, `NoNewPrivs: 1`, `Seccomp: 2`.
> - Write to `/etc`: error 30.
> - API with its token: pod list 200, Secret list 403.
> - Metadata and internet addresses: fail, but open from an unrestricted control.
> - Inbound: a `collector` pod in `monitoring` connects; an unlabelled pod in `monitoring` fails; a pod labelled `app: collector` elsewhere fails. The last two show that **both** conditions are enforced. Make sure those test pods' own outbound rules are not what blocks them.
>
> **Why `list` deserves attention:** it shows the full settings of every pod in `shop`, including any values written directly into them. It is needed here, but it is not harmless.

> [!question] Problem 2: a new case  
> A reviewer receives this rule, bound to a web app's service account in namespace `billing`:
>
> 
>
```yaml
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "create"]
```
>
> A Deployment is a controller that creates pods from a template. `billing` also holds a Secret `payment-key` and a service account `db-migrator` with far more rights. The namespace has no Pod Security labels and no network policy.
>
> The team says: "No wildcards (`*`), the manifests apply, the app works, and `can-i get secrets` says `no`." Trace an attack path and choose cut points. Would adding `restricted` alone fix it?

> [!check]- Answer & Why  
> **Path**
>
> 1. **Precondition:** code execution in the web app with its token mounted. **Action:** create a Deployment. **Gain:** code of the attacker's choice in a new pod.
> 2. **Precondition:** the template may name objects in `billing`. **Action:** mount `payment-key`, or set `serviceAccountName: db-migrator`. **Gain:** the key, or the migrator's rights.
> 3. **Precondition:** a way to get the result back, which the lack of network policy provides. **Action:** send it from the new pod. **Gain:** the attacker holds it.
>
> With no admission check, the template could also ask for a privileged container, opening a path to the node.
>
> **Why their evidence fails:** removing wildcards does not remove chains. `can-i get secrets` answers only about **direct** reading. The query that exposes the path is `can-i create deployments.apps -n billing`, which says `yes`.
>
> **Cuts, strongest first:** remove `create` (a web app rarely needs it). Keep sensitive Secrets and powerful accounts in a separate namespace from workloads that can create pods. Add default-deny egress and `restricted`.
>
> **`restricted` alone is not enough.** It blocks privileged pods, but still allows a pod to mount a Secret or name another service account in the same namespace. Also, a weak Deployment may be accepted with only a warning while its pods are rejected, so check the pods, not just the apply output.
>
> **Invariant and probe:** "The web app's identity cannot create workloads in `billing`." Probe: the `create` queries for pods and deployments both answer `no`, while a permission the app does need still answers `yes`.

---

### Retention Anchors

**Order of work:** needs → refusals → manifests → positive test → permission queries → negative probes.

**Decision triggers**

| When you see | Ask |
| --- | --- |
| A mounted token | Does the code call the API? |
| `create` on any workload type | Which Secrets and accounts can the new pod use? |
| An egress or ingress rule | Which written need does it serve? |
| A probe that "failed as hoped" | Which layer refused, and can this probe ever succeed? |

**Invariants to carry**

- Every grant traces to a need.
- Every important refusal has a probe and a way to show that the probe can give the other answer.
- Untested is not the same as passed.

**Error traps**

- "It applied cleanly, so it is hardened."
- "The app still works, so the hardening is verified."
- "There are no wildcards, so there is no escalation."
- "It is in a container, so it is isolated like a VM."
- "Permission denied proves the filesystem is read-only."
