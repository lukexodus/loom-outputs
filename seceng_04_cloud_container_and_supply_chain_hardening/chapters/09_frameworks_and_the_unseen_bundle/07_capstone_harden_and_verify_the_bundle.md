## Capstone: Harden and Verify the Bundle

### Advance Organizer

**Goal.** You receive a deployment bundle you have never seen. By hand, you trace how it can be attacked, rewrite it, and show two things: **everything it must do still works**, and **every attack path you traced now fails**.

**Prerequisite refresher.** In *Capstone: Trace an Unseen Deployment* (ch09.it06), you joined findings from all the files into one attack graph, a map in which each arrow is something an attacker can do once its preconditions hold.

**When to use this procedure.** Use it when you may change the files and can test them in a non-production copy of the system.

**Three new terms**

| Term | Plain meaning | Quick example |
| --- | --- | --- |
| **Function-preserving change** | Removes authority while each required behavior still succeeds, shown by a test | Make the root filesystem read-only *and* give the app a writable scratch folder |
| **Coordinated least-privilege rewrite** | Changes all linked files as one planned set, because a removal in one often needs an addition in another | Block the node's credentials *and* give the pod its own identity |
| **Verification evidence record** | A dated table of each claim, its test, the result, the exact versions tested, and when to test again | "The pod cannot list secrets; checked against commit `abc…`" |

**Skills you are now combining**

| Earlier unit | What it contributes |
| --- | --- |
| ch03.it08, Build and Run a Hardened Container | Containerfile and runtime restrictions |
| ch04.it10, Harden a Workload End to End | Pod, cluster permissions, network rules |
| ch07.it08, Harden a Workflow From Blank | Separating untrusted and privileged pipeline work |
| ch08.it08, Verify at Deploy: Closing the Chain | Signatures, provenance, admission checks |

**The six-step procedure**

1. **Contract:** list what the system must do, and test it *before* changing anything.
2. **Trace:** write each attack path as precondition → action → gain, with evidence.
3. **Cut:** choose a small set of changes that breaks every path, plus a second barrier on severe ones.
4. **Rewrite:** change the files together, in a safe order.
5. **Verify both ways:** required behavior succeeds and attack probes fail.
6. **Record:** save the evidence and state what makes it out of date.

No vendor security-posture scanner (a product that grades your configuration for you) is needed. You will use files, the kernel's own reports, and the platform's permission queries.

---

> [!question] Entry Prediction  
> A team "hardens" a web service in one afternoon. They make the root filesystem read-only, run as a non-root user, block all outgoing network traffic, and replace every `*` action in their cloud policies with exact action names. All their attack tests now fail.
>
> Predict: (1) Is the job done? (2) Is privilege escalation in the cloud account now impossible?

> [!check]- Answer & Why  
> **(1) Not shown.** The service may be unable to write temporary files or reach its storage. An attack test also "fails" when the pod has crashed or has no network at all. Without tests of required behavior, you cannot tell a secure system from a broken one.
>
> **(2) No.** Escalation is often a chain of exactly named permissions. "You may replace the code of function X" is precise and wildcard-free, but if X runs as a powerful role, that permission hands you the role.

---

### Conceptual Why + Worked Example

#### The bundle: `orders`

The IAM (identity and access management) files use a **teaching dialect**: realistic JSON that belongs to no particular provider. The manifests use Kubernetes syntax. The workflows use GitHub-style syntax, and the `example/...` actions are invented. Treat `example/checkout` as a plain checkout with no built-in safety guard. Real products differ and change, so check the behavior of yours.

**`Containerfile`**

```dockerfile
FROM registry.example/python:3.12
COPY . /app
ARG INDEX_TOKEN
RUN pip install -r /app/requirements.txt \
    --index-url https://ci:${INDEX_TOKEN}@pkgs.example/simple
CMD ["python", "/app/server.py"]
```

**`k8s.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: orders-api, namespace: shop}
spec:
  replicas: 2
  selector: {matchLabels: {app: orders-api}}
  template:
    metadata: {labels: {app: orders-api}}
    spec:
      serviceAccountName: orders
      hostPID: true
      containers:
      - name: api
        image: registry.example/shop/orders-api:latest
        securityContext:
          capabilities: {add: ["SYS_PTRACE"]}
        volumeMounts:
        - {name: logs, mountPath: /var/log/app}
      volumes:
      - name: logs
        hostPath: {path: /var/log}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: orders, namespace: shop}
rules:
- {apiGroups: [""], resources: ["secrets"], verbs: ["get", "list"]}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: orders, namespace: shop}
subjects: [{kind: ServiceAccount, name: orders, namespace: shop}]
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: orders}
```

**`iam.json`** (three cloud roles, shown together)

```json
{
  "role/node-role": [
    {"Effect": "Allow", "Action": ["registry:GetImage"],
     "Resource": ["repo/shop/orders-api"]},
    {"Effect": "Allow", "Action": ["storage:GetObject", "storage:PutObject"],
     "Resource": ["bucket/orders-templates/*", "bucket/orders-receipts/*"]},
    {"Effect": "Allow", "Action": ["functions:UpdateCode"],
     "Resource": ["function/report-job"]}
  ],
  "role/report-admin (function/report-job runs as this)": [
    {"Effect": "Allow", "Action": ["iam:AttachRolePolicy"],
     "Resource": ["role/report-admin"]}
  ],
  "role/ci-deploy trust policy": [
    {"Effect": "Allow", "Principal": {"Federated": "oidc/ci.example"},
     "Action": "sts:AssumeRoleWithToken",
     "Condition": {"StringLike": {"ci.example:sub": "repo:shop/orders:*"}}}
  ]
}
```

`role/ci-deploy` may push the `orders-api` image and update its Deployment.

Recall that **OIDC** (OpenID Connect) lets a pipeline job present a short-lived signed token instead of a stored password. The `sub` (subject) claim says which job is asking. The `aud` (audience) claim says whom the token is meant for.

**`ci.yaml`**

```yaml
name: ci
on:
  pull_request_target:
  push: {branches: [main]}
permissions: write-all
jobs:
  build:
    runs-on: self-hosted
    steps:
    - uses: example/checkout@v4
      with: {ref: "${{ github.event.pull_request.head.sha }}"}
    - run: echo "Building ${{ github.event.pull_request.title }}"
    - run: pip install -r requirements.txt && pytest
    - uses: example/cloud-login@v2
      with: {role: role/ci-deploy}
    - run: ./release.sh
      env:
        INDEX_TOKEN: ${{ secrets.INDEX_TOKEN }}
```

The team's scan of the base image reports **no known critical vulnerabilities**. Keep that in mind.

---

#### Step 1: Write the function contract

**Why first?** You cannot preserve behavior you never wrote down. A test run on the *original* system also proves that the test itself can pass.

| ID | Required behavior | Test |
| --- | --- | --- |
| F1 | Service is healthy on port 8080 | `GET /healthz` returns 200 |
| F2 | An order reads a template and writes a receipt | `POST /orders` succeeds *and* the receipt object exists |
| F3 | Operators can see one log line per order | Find the test order in the collected logs |
| F4 | Outside contributors get test results | A fork pull request reports pass or fail |
| F5 | A merge to `main` reaches the cluster | The running image matches the newly built one |

Facts learned from the owner: the app can write logs to standard output, uses `/tmp` for scratch files, can exchange a token file for cloud credentials, and never calls the cluster API. The private package index only copies public packages.

#### Step 2: Inspect, then trace

Look at what the kernel actually grants. These outputs come from the test copy.

```text
node$      cat /proc/sys/kernel/random/boot_id
9c1e4b7a-…-51d2
container$ cat /proc/sys/kernel/random/boot_id
9c1e4b7a-…-51d2

node$      sudo readlink /proc/1/ns/pid /proc/1/ns/net /proc/1/ns/user
pid:[4026531836]
net:[4026531840]
user:[4026531837]

container$ readlink /proc/self/ns/pid /proc/self/ns/net /proc/self/ns/user
pid:[4026531836]      <- same as node: SHARED
net:[4026532711]      <- different: separate
user:[4026531837]     <- same as node: SHARED

container$ grep -E '^(Uid|CapEff|CapBnd|NoNewPrivs|Seccomp):' /proc/self/status
Uid:        0  0  0  0
CapEff:     00000000a80c25fb
CapBnd:     00000000a80c25fb
NoNewPrivs: 0
Seccomp:    0

container$ cat /proc/self/attr/current
unconfined
```

**Read them causally**

- The **boot ID** is a random value the kernel creates at startup. The node and container report the same one because there is **only one kernel**. A container is not a virtual machine.
- A shared PID namespace means the container can see the node's processes. A shared user namespace means its root is the node's root identity.
- In `a80c25fb`, the fifth digit from the right is `c`, which is bits 18 and 19. Bit 19, worth $2^{19}$, is `SYS_PTRACE`: permission to inspect and control other processes.
- `Seccomp: 0` means no system-call filter. `unconfined` means no Linux Security Module profile will refuse the access either.

**The paths**

| Path | Preconditions | Action → gain | Evidence |
| --- | --- | --- | --- |
| **A. Pipeline** | Anyone can open a fork pull request. The privileged trigger checks out and runs their code. | Code runs with secrets on a reused runner → assumes `ci-deploy` → replaces the image | `pull_request_target`, head checkout, `pytest`, subject `*` |
| **A2. Title** | The title is pasted into shell text before the shell runs | A crafted title becomes a command, with the same gain as A | `echo "…${{ … title }}"` |
| **B. Breakout** | Code in pod, root, shared PIDs, `SYS_PTRACE`, no filter or profile | Controls a node process → root on the node | Inspect output above |
| **C. Cloud** | Code in pod can reach the instance metadata endpoint | Gets `node-role` → replaces `report-job` code → runs as `report-admin` → attaches an administrator policy to itself | `iam.json`, no network policy |
| **D. Secrets** | Code in pod, service account token mounted by default | Lists secrets in `shop` | Role and RoleBinding |

For path C, a probe confirmed that the metadata endpoint answers from inside the pod.

Look at path C again. **No action in it contains a wildcard**, and the two escalation statements name exact resources. Removing `*` would not cut it.

Now look at the clean base-image scan. It compares listed software against *known* flaws. It says nothing about any of these five paths.

#### The unified graph and where to cut it

```mermaid
flowchart TD
  PR["Fork pull request: code or title"] -->|"C1: no secrets, no privilege"| CI["Privileged CI job"]
  CI -->|"C1: exact sub and aud"| DEP["Role ci-deploy"]
  DEP -->|"C6: digest plus signature rule"| POD["Attacker code in orders pod"]
  POD -->|"C2: non-root, no host PID, no capabilities"| NODE["Root on node"]
  POD -->|"C3: block metadata, own identity"| NR["Role node-role"]
  NODE --> NR
  POD -->|"C5: no token, no binding"| SEC["Secrets in shop"]
  NR -->|"C3: remove UpdateCode"| FN["Role report-admin"]
  FN -->|"C4: remove attach, add guardrail"| ADM["Account administrator"]
```

#### Step 3: Choose the cuts

Cuts **C1, C2, C3, and C5** break each path near its entrance. **C4 and C6** are second barriers on the most damaging routes.

Why add second barriers? The service has its own code and dependencies, so attacker code could reach the pod through a bug no configuration file reveals. Assume it can, and limit what follows.

---

#### Step 4: Rewrite the files together

**Containerfile (C2, plus build safety)**

```dockerfile
FROM registry.example/python:3.12@sha256:BUILD_DIGEST AS build
WORKDIR /src
COPY requirements.lock .
RUN --mount=type=secret,id=index_token \
    PIP_INDEX_URL="https://ci:$(cat /run/secrets/index_token)@pkgs.example/simple" \
    pip install --require-hashes --only-binary=:all: \
    --prefix=/install -r requirements.lock

FROM registry.example/python-minimal:3.12@sha256:RUN_DIGEST
COPY --from=build /install /usr/local
COPY server.py /app/server.py
USER 10001:10001
CMD ["python", "/app/server.py"]
```

| Change | Causal reason |
| --- | --- |
| Base images named by digest | The bytes cannot change behind a tag |
| Secret mount replaces `ARG` | The token is not stored in layer history |
| Hashes required | A substituted package file is rejected |
| Only "wheels" (pre-built packages) | Package setup scripts do not run at install time |
| Copy only needed files | Stray local secrets stay out of the image |
| Numeric non-root user | The process cannot rewrite its root-owned code |

**Deployment (C2, C3, C5)**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels: {pod-security.kubernetes.io/enforce: restricted}
---
apiVersion: v1
kind: ServiceAccount
metadata: {name: orders, namespace: shop}
automountServiceAccountToken: false
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: orders-api, namespace: shop}
spec:
  replicas: 2
  selector: {matchLabels: {app: orders-api}}
  template:
    metadata: {labels: {app: orders-api}}
    spec:
      serviceAccountName: orders
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile: {type: RuntimeDefault}
      containers:
      - name: api
        image: registry.example/shop/orders-api@sha256:IMAGE_DIGEST
        env:
        - {name: LOG_DEST, value: stdout}
        - {name: CLOUD_ROLE, value: role/orders-runtime}
        - {name: CLOUD_TOKEN_FILE, value: /var/run/cloud/token}
        resources:
          limits: {memory: 256Mi, cpu: 500m}
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities: {drop: ["ALL"]}
        volumeMounts:
        - {name: tmp, mountPath: /tmp}
        - {name: cloud-token, mountPath: /var/run/cloud, readOnly: true}
      volumes:
      - name: tmp
        emptyDir: {sizeLimit: 64Mi}
      - name: cloud-token
        projected:
          sources:
          - serviceAccountToken:
              audience: sts.cloud.example
              expirationSeconds: 3600
              path: token
```

The Role and RoleBinding are **deleted**, because the app never calls the cluster API.

Three changes exist only to **preserve function**:

- `emptyDir` is a scratch folder that lasts as long as the pod. It keeps `/tmp` writable.
- `LOG_DEST: stdout` keeps logs collectable without mounting a node folder.
- The **projected token** is a short-lived identity file the cluster writes into the pod. Its audience is the cloud token service, so the cluster API will not accept it.

**Network policy (C3, second layer)**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: orders-api, namespace: shop}
spec:
  podSelector: {matchLabels: {app: orders-api}}
  policyTypes: [Ingress, Egress]
  ingress:
  - from: [{podSelector: {matchLabels: {app: gateway}}}]
    ports: [{port: 8080}]
  egress:
  - to:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
      podSelector: {matchLabels: {k8s-app: kube-dns}}
    ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]
  - to: [{ipBlock: {cidr: 10.20.0.0/24}}]   # storage and token service
    ports: [{port: 443}]
```

The first outgoing rule allows name lookups (DNS). The second allows only the private range holding the two cloud services. The metadata address is not listed, so it is denied.

**Cloud roles (C3, C4)**

```json
{
  "role/node-role": [
    {"Effect": "Allow", "Action": ["registry:GetImage"],
     "Resource": ["repo/shop/orders-api"]}
  ],
  "role/orders-runtime": [
    {"Effect": "Allow", "Action": ["storage:GetObject"],
     "Resource": ["bucket/orders-templates/*"]},
    {"Effect": "Allow", "Action": ["storage:PutObject"],
     "Resource": ["bucket/orders-receipts/*"]}
  ],
  "role/orders-runtime trust policy": [
    {"Effect": "Allow", "Principal": {"Federated": "oidc/cluster.example"},
     "Action": "sts:AssumeRoleWithToken",
     "Condition": {"StringEquals": {
       "cluster.example:sub": "system:serviceaccount:shop:orders",
       "cluster.example:aud": "sts.cloud.example"}}}
  ],
  "role/report-admin": [],
  "organization guardrail": [
    {"Effect": "Deny", "Action": ["iam:AttachRolePolicy"],
     "Resource": ["role/report-admin"],
     "Condition": {"StringNotEquals": {"request:principal": "role/security-admin"}}}
  ]
}
```

`orders-runtime` can no longer *write* templates. The old policy allowed that, although no required behavior used it. The explicit deny still holds if someone later re-adds the attach permission.

**Pipeline identities (C1)**

| Role | Allowed actions | Exact `sub` required | Exact `aud` |
| --- | --- | --- | --- |
| `ci-build` | Push `orders-api` | `repo:shop/orders:ref:refs/heads/main` | `sts.cloud.example` |
| `ci-deploy` | Update `orders-api` Deployment | `repo:shop/orders:environment:production` | `sts.cloud.example` |

Both use `StringEquals`. Claim formats vary between providers, so read the claims your platform actually issues.

**Workflows (C1)**

`pr-test.yaml`, where untrusted code runs with nothing to steal:

```yaml
name: pr-test
on: pull_request
permissions:
  contents: read
jobs:
  test:
    runs-on: hosted-ephemeral   # fresh machine, discarded after one job
    steps:
    - uses: example/checkout@CHECKOUT_COMMIT
      with: {persist-credentials: false}
    - env:
        PR_TITLE: ${{ github.event.pull_request.title }}
      run: printf 'Testing %s\n' "$PR_TITLE"
    - run: pip install --require-hashes --only-binary=:all: -r requirements-test.lock
    - run: pytest
```

`release.yaml`, where only reviewed code on `main` gets authority:

```yaml
name: release
on:
  push: {branches: [main]}
permissions: {}
jobs:
  build:
    runs-on: hosted-ephemeral
    permissions: {contents: read, id-token: write}
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
    - uses: example/checkout@CHECKOUT_COMMIT
      with: {persist-credentials: false}
    - uses: example/cloud-login@LOGIN_COMMIT
      with: {role: role/ci-build, audience: sts.cloud.example}
    - id: push
      env:
        INDEX_TOKEN: ${{ secrets.INDEX_TOKEN }}
      run: ./build-and-push.sh      # passes the token as a build secret
    - uses: example/sign-and-attest@SIGN_COMMIT
      with: {digest: "${{ steps.push.outputs.digest }}"}
  deploy:
    needs: build
    runs-on: hosted-ephemeral
    environment: production         # protected: main branch only
    permissions: {contents: read, id-token: write}
    steps:
    - uses: example/checkout@CHECKOUT_COMMIT
      with: {persist-credentials: false}
    - uses: example/cloud-login@LOGIN_COMMIT
      with: {role: role/ci-deploy, audience: sts.cloud.example}
    - env:
        DIGEST: ${{ needs.build.outputs.digest }}
      run: ./deploy.sh "$DIGEST"
```

Words in capitals such as `CHECKOUT_COMMIT` stand for real full commit hashes.

**Admission rule (C6)**, in teaching syntax:

```yaml
match: {namespace: shop, kind: Pod}
require:
  imageReference: by-digest
  signature:
    issuer: https://ci.example
    signer: "shop/orders release workflow on refs/heads/main"
  provenance:
    source: "shop/orders, refs/heads/main"
    builder: hosted-ephemeral
onError: deny
```

The signature answers *who vouched for these exact bytes*. The **provenance** statement answers *which builder made them from which source*.

#### Roll out in a safe order

**Add the replacement, test it, then remove the old authority.**

| Order | Action | Gate before continuing |
| --- | --- | --- |
| 1 | Disable the old workflow, rebuild the runner, rotate `INDEX_TOKEN` | Old token is refused |
| 2 | Add the new pipeline roles and workflows. Create `orders-runtime` | Fork test and signed build work |
| 3 | Deploy the new image and pod settings by digest | F1, F2, F3, F5 pass |
| 4 | Apply network policy, delete the live Role and RoleBinding | F1, F2 still pass |
| 5 | Trim `node-role` and `report-admin`, add the guardrail | F2 passes, permission checks deny |
| 6 | Turn on admission enforcement and remove old `ci-deploy` trust | Signed image admitted, unsigned refused |

Step 1 matters because hardening does not revoke what may already have leaked. Step 4 has a trap: removing an object from a file does not necessarily remove it from the running cluster. Delete it explicitly and query to confirm.

---

#### Step 5: Verify both ways

First rerun F1 to F5. Then attack. A good probe has a **positive control**: a matching case that *should* succeed, showing that the probe can detect success.

The minimal image has no `curl` or `readlink`. A "command not found" error is **not** a blocked attack, so these probes use Python, which the image has.

```bash
# Run against the test copy
kubectl exec -n shop deploy/orders-api -- python -c \
  "print(open('/proc/self/status').read())"
# Expect: Uid 10001, CapEff 0, CapBnd 0, NoNewPrivs 1, Seccomp 2

kubectl exec -n shop deploy/orders-api -- python -c \
  "import os; print(os.readlink('/proc/self/ns/pid'))"
# Expect: NOT the node's pid:[4026531836]

kubectl exec -n shop deploy/orders-api -- python -c \
  "import urllib.request as u; u.urlopen('http://169.254.169.254/', timeout=3)"
# Expect: timeout or connection failure.
# ANY HTTP reply, even 401 or 403, means the endpoint was reached.

kubectl auth can-i list secrets -n shop \
  --as=system:serviceaccount:shop:orders
# Expect: no
```

Other probes:

- **Cloud:** ask the policy evaluator whether `node-role` may update `report-job`, and whether `report-admin` may attach a policy. Expect denial for both.
- **Fork:** submit a pull request titled `"; echo CANARY; "` (a canary is a harmless marker). Add a test reporting only *whether* a secret or identity-token request variable exists. Expect the title printed as text and both absent.
- **Trust:** from a scratch branch, request `ci-deploy`. Expect refusal. The real release is the positive control.
- **Admission:** submit a **Pod** using an unsigned image, and another with `hostPID: true`. Expect both refused. A signed, compliant Pod must be admitted.

#### Step 6: Record the evidence

The values below are **illustrative** of a passing run.

| Claim | Probe and control | Observed | Tested against | Recheck when |
| --- | --- | --- | --- | --- |
| Orders still work | F2 | Receipt created | commit `4af…`, image `sha256:b21…` | Every release |
| Pod has no capabilities | Status file; baseline showed `a80c25fb` | All zeros | Same | Manifest, image, or node change |
| Metadata unreachable | URL probe; baseline got a reply | Timeout | Network policy `v7` | Network plugin or policy change |
| Node cannot update function | Policy query; image pull allowed | Implicit deny | Policy version `12` | Any policy or role change |
| Fork code gets no authority | Canary pull request; release job has token access | None present | Workflow commit `4af…` | Any workflow change |
| Unsigned image refused | Unsigned and signed Pods | Deny, admit | Admission rule `v3` | Rule or signer change |

The full record also carries the date, the tester, and a row for every remaining claim.

**A check describes one moment.** Suppose next month another team gives `orders-runtime` permission to update a privileged function. Your files and last week's table are unchanged, yet the claim "cannot reach administrator" is now false. Rerun probes on every relevant change and on a schedule.

**Residual-risk statement** (what you have *not* eliminated):

> Attacker code in the pod can still read templates, write false receipts, and copy its short-lived token. The pod shares the node's kernel, so a kernel flaw could permit escape. A malicious reviewed commit or locked dependency would still be built and signed. Branch protection and roles outside this bundle need separate evidence.

If that kernel risk is unacceptable, use a sandboxed runtime or a separate virtual machine. A stricter manifest does not create a second kernel.

#### Now name the principles

You have built these ideas concretely. Here are their general names.

| Principle (zero-trust design) | What you did |
| --- | --- |
| Verify every request explicitly | Exact `sub` and `aud`; admission checks each new Pod |
| Assume breach and limit the damage | Narrow runtime role, non-root pod, guardrail |
| Identity, not network location, is the boundary | Pod got its own identity instead of borrowing the node's |

**SLSA** (Supply-chain Levels for Software Artifacts) is a framework for grading how trustworthy a build's provenance is. Higher build levels make it harder to forge. It does not certify that source code or dependencies are harmless.

[Inference] In our design, a step inside the build job produces the attestation, so a compromised job might falsify it. Do not claim the level that requires unforgeable provenance (Build L3) without confirming that your platform keeps signing out of reach of build steps.

---

### Faded Example

A service called `thumb` needs you to finish the work.

**Contract**

- T1: an image placed in `bucket/uploads` produces a thumbnail in `bucket/thumbs`.
- T2: the converter needs scratch space at `/var/cache/thumb`.

The worker currently asks the node's container runtime to start a converter container for each image.

```yaml
# Pod spec excerpt
serviceAccountName: thumb
containers:
- name: worker
  image: registry.example/media/thumb:v3
  securityContext: {runAsUser: 0}
  volumeMounts:
  - {name: sock, mountPath: /run/containerd/containerd.sock}
volumes:
- name: sock
  hostPath: {path: /run/containerd/containerd.sock}
```

```json
{
  "role/thumb": [
    {"Effect": "Allow", "Action": ["storage:GetObject"],
     "Resource": ["bucket/uploads/*"]},
    {"Effect": "Allow", "Action": ["storage:PutObject"],
     "Resource": ["bucket/thumbs/*"]},
    {"Effect": "Allow", "Action": ["iam:PassRole"],
     "Resource": ["role/batch-runner"]},
    {"Effect": "Allow", "Action": ["compute:RunInstance"], "Resource": ["*"]}
  ],
  "role/batch-runner": [
    {"Effect": "Allow", "Action": ["iam:CreateCredential"],
     "Resource": ["user/ops-admin"]}
  ]
}
```

**Done for you, path A:** code in the worker → sends requests to the runtime socket → starts a privileged container with node folders mounted → root on the node.

> [!question] Fill Step 1: Replace the socket  
> Which change cuts path A, preserves T1, and grants the least authority?
>
> 1. Mount the socket read-only.
> 2. Let the worker's service account create a cluster Job per image.
> 3. Put the converter in the worker image and run it as a child process.

> [!check]- Answer & Why  
> **Option 3.** It needs no control over the runtime or the cluster. It requires a code and image change, so the owner must accept it and T1 must pass.
>
> Option 1 fails because a read-only mount protects filesystem contents. It does not stop a process connecting to a socket and sending requests. Option 2 swaps runtime control for workload creation, which is indirect access to whatever those workloads may use.

> [!question] Fill Step 2: Trace and cut path B  
> Trace the cloud path. Would narrowing `RunInstance` from `*` to one named instance type cut it? Propose a first cut and a second barrier.

> [!check]- Answer & Why  
> **Path:** code with `role/thumb` → launches compute and passes it `batch-runner` → runs as that role → creates a credential for `ops-admin` → acts as the operations administrator.
>
> **Narrowing the instance type does not cut it.** The attacker can launch the allowed type with the same powerful role.
>
> **First cut:** remove both `PassRole` and `RunInstance`, since no required behavior launches compute. **Second barrier:** a guardrail that explicitly denies `iam:CreateCredential` on `user/ops-admin` except for the security administrator. Check whether `batch-runner` has a legitimate use of that action before changing its policy.

> [!question] Fill Step 3: Harden and preserve  
> Write the security settings and volumes so that the `restricted` level admits the pod and T2 still works. Assume the service account gets a narrow cloud identity.

> [!check]- Answer & Why
>
> 
>
```yaml
automountServiceAccountToken: false
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  seccompProfile: {type: RuntimeDefault}
containers:
- name: worker
  image: registry.example/media/thumb@sha256:IMAGE_DIGEST
  securityContext:
    allowPrivilegeEscalation: false
    readOnlyRootFilesystem: true
    capabilities: {drop: ["ALL"]}
  volumeMounts:
  - {name: cache, mountPath: /var/cache/thumb}
  - {name: cloud-token, mountPath: /var/run/cloud, readOnly: true}
volumes:
- {name: cache, emptyDir: {sizeLimit: 256Mi}}
- name: cloud-token
  projected:
    sources:
    - serviceAccountToken: {audience: sts.cloud.example, path: token}
```
>
> Non-root and capability settings reduce what a compromised process can do. `emptyDir` preserves T2. The token preserves T1 without node credentials, provided you also add the role trust, app setting, and network access.

> [!question] Fill Step 4: Design evidence  
> Give a probe for "the worker cannot control the runtime", with a positive control. What else must be shown?

> [!check]- Answer & Why  
> From inside the worker, try connecting to the socket path with a small program in an available language. It should fail because the path is absent. Run the **same program** on the original test copy, where the connection succeeds. That proves the program works.
>
> Also inspect the live pod for any other host mount under a different path, and run T1 and T2. Record the image digest, manifest commit, results, date, and recheck triggers.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure can mislead | What to do |
| --- | --- | --- |
| Network plugin ignores NetworkPolicy, or pod uses the host network | A correct-looking file may not restrict traffic | Probe the live connection |
| Admission enforces only on Pods | A Deployment may be accepted while its Pods are refused | Check Pod creation and rollout status |
| Pods started before a new admission rule | The rule does not evict them | Replace and recheck them |
| Signed image, changed command or arguments | A signature covers image bytes, not every Pod field, so a signed interpreter could run other code | Restrict who edits workloads; add rules for command and identity |
| Exact `main` branch subject | Any workflow on `main` able to request a token may match | Protect workflow changes, or bind to a workflow identity claim if supported |
| Custom system-call allowlist | A rare code path may need an untraced call | Test monthly, error, and shutdown paths |
| Provider adds actions under an existing pattern | The policy grants more without a file edit | Recompute what patterns match |
| Missing roles or resource policies | Your attack graph is incomplete | Collect them or list them as unverified |
| Weak function contract | An untested behavior can break unnoticed | Involve the owner and add the missing test |
| You cannot change the application | A safe replacement may be impossible today | Add surrounding limits and record the open path and its owner |

A function test that passes does not show security. A blocked attack does not show function. You need both, from the **same versions**.

---

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem

> [!question] Harden `exporter`  
> Each night it must **find** yesterday's invoices in `bucket/invoices`, write temporary files under `/work`, and save one result to `bucket/exports`. Merges to `main` must release it. It never calls the cluster API.
>
> 
>
```dockerfile
FROM registry.example/node:22
ADD . /srv
RUN cd /srv && npm install
CMD ["node", "/srv/export.js"]
```
>
> 
>
```yaml
# CronJob (scheduled job) container excerpt
image: registry.example/billing/exporter:latest
securityContext: {privileged: true}
env:
- {name: CLOUD_SECRET_KEY, value: "long-lived-key-for-role-exporter"}
```
>
> 
>
```json
{"role/exporter": [
  {"Effect": "Allow", "Action": ["storage:*"],
   "Resource": ["bucket/invoices", "bucket/invoices/*", "bucket/exports/*"]},
  {"Effect": "Allow", "Action": ["iam:UpdateTrustPolicy"],
   "Resource": ["role/billing-admin"]}
]}
```
>
> 
>
```yaml
on: [push]
jobs:
  ship:
    runs-on: self-hosted
    steps:
    - uses: example/checkout@v4
    - run: echo "${{ github.event.head_commit.message }}"
    - run: npm install && ./ship.sh
      env:
        DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
```
>
> Produce: the paths, the rewrite, function tests, attack probes with controls, a rollout order, and residual risk. Write your answer before opening the key.

> [!check]- Answer & Why  
> **Paths**
>
> - A privileged pod has a route to node root through broad capabilities and device access.
> - Anyone who reads the manifest or pod settings gets a lasting cloud key.
> - That role can rewrite `billing-admin` trust to admit itself, then request that role. This assumes no ceiling or deny blocks it, which you must check.
> - A crafted commit message can run a command. Any branch push reaches a job with the deploy key on a reused runner. Package setup scripts also run there.
>
> **Containerfile**
>
> 
>
```dockerfile
FROM registry.example/node:22@sha256:BUILD_DIGEST AS build
WORKDIR /srv
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts --omit=dev
FROM registry.example/node-minimal:22@sha256:RUN_DIGEST
COPY --from=build /srv/node_modules /srv/node_modules
COPY export.js /srv/export.js
USER 10001:10001
CMD ["node", "/srv/export.js"]
```
>
> This assumes no dependency needs a setup script and the minimal image starts with `node`. Test both.
>
> **CronJob pod settings**
>
> 
>
```yaml
automountServiceAccountToken: false
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  seccompProfile: {type: RuntimeDefault}
containers:
- name: export
  image: registry.example/billing/exporter@sha256:IMAGE_DIGEST
  securityContext:
    allowPrivilegeEscalation: false
    readOnlyRootFilesystem: true
    capabilities: {drop: ["ALL"]}
  volumeMounts:
  - {name: work, mountPath: /work}
  - {name: cloud-token, mountPath: /var/run/cloud, readOnly: true}
volumes:
- {name: work, emptyDir: {sizeLimit: 1Gi}}
- name: cloud-token
  projected:
    sources:
    - serviceAccountToken: {audience: sts.cloud.example, path: token}
```
>
> Delete the static key setting. Point the app at the token file and new role. Trust only the exact `exporter` service account and audience. Enforce `restricted`, and deny network traffic except name lookup and the two cloud services.
>
> **IAM:** allow `storage:ListObjects` on `bucket/invoices`, `storage:GetObject` on `bucket/invoices/*`, and `storage:PutObject` on `bucket/exports/*`. Remove trust editing and add a guardrail protecting `billing-admin`. Listing is easy to miss: the old `storage:*` hid it, and the verb "find" requires it.
>
> **Pipeline:** test pull requests and non-main branches without secrets on ephemeral runners. Release only from `main` through a protected environment. Set minimum permissions, pin actions to full commits, use exact OIDC claims instead of `DEPLOY_KEY`, and pass the commit message as a quoted environment variable or omit it. Sign the digest and verify signature and provenance at admission.
>
> **Function tests:** trigger a test run with known invoices, including multiple results pages; check the export's contents; confirm a scheduled run and a release.
>
> **Probes:** status file shows no effective capabilities and filtering active; policy queries deny trust editing while allowing invoice reads; metadata is unreachable while storage is reachable; a canary commit message prints as text; a scratch branch cannot assume the release role; an unsigned Pod is refused and a signed one admitted.
>
> **Rollout:** contain the old pipeline and runner; create and test the new identity and release; deploy; then remove old permissions and **revoke** the old keys. Deleting a key from a file does not invalidate it.
>
> **Residual risk:** compromised exporter code can still read invoices and write false exports. Shared kernel, reviewed malicious code, and unseen policies remain.

#### Transfer to an unfamiliar dialect

> [!question] "We use virtual machines, so it's safe"  
> A new platform uses this format:
>
> 
>
```toml
[task]
isolation = "vm-per-task"
image = "reg.example/resize:stable"
user = "root"
cloud_role = "role/resize"      # read and write every bucket

[pipeline.on_merge_request]
execute = "source-branch"
secrets = ["REGISTRY_PUSH"]
```
>
> The base-image scan is clean. Required behavior: resize objects from one bucket into another, and test proposed changes. Which risks did the virtual machine address, which remain, and how would you prove your changes?

> [!check]- Answer & Why  
> **Translate first:** `vm-per-task` claims a separate guest kernel. `execute` plus `secrets` means proposed code runs with registry write authority. Confirm both meanings in the platform's documentation.
>
> **Addressed:** a kernel flaw inside one task has another boundary before reaching the host or other tasks. This reduces risk without making escape impossible.
>
> **Remaining path:** merge request code → steals push authority → overwrites `stable` → a later task runs it → reads or changes every bucket. The VM faithfully runs the attacker's image with its assigned role. The clean base-image scan does not cover this chain.
>
> **Changes:** test without secrets; publish only from reviewed code; deploy by digest; verify signer and provenance before launch, failing closed (refuse if the check cannot run); limit the role to reading the source bucket and writing the destination; run non-root.
>
> **Evidence:** a resize succeeds; access to an unrelated bucket is denied while the source read succeeds; proposed code sees no secret; unsigned images do not launch while signed ones do. Test the isolation claim by comparing kernel boot IDs of two tasks **confirmed to be on the same host**. Different values support separate kernels. Without confirmed placement, the comparison proves little.
>
> **Recheck** after changes to the platform, isolation setting, pipeline, role, signer rule, or image.

---

### Retention Anchors

**Decision triggers**

| When you see… | Ask… |
| --- | --- |
| A permission you want to remove | Which required behavior uses it, and what replaces it? |
| Exact IAM names with no wildcard | What identity or code can this action let me become? |
| A pipeline running contributor code | What secrets, tokens, or reusable machine can that code touch? |
| A clean vulnerability scan | Who can change the source, build, or final image? |
| "It's in a container" | Which kernel, namespaces, capabilities, filters, and mounts apply? |
| A failing attack probe | Did the boundary stop it, or was the probe broken? |

**Invariants to carry forward**

- Required behavior succeeds **and** traced attack paths fail on the same versions.
- Untrusted code receives no release authority.
- Each workload has its own identity with only the calls it needs.
- What runs is named by digest and checked against an expected signer and provenance.
- Every security claim has a probe, a positive control, and a recheck trigger.

**Common error traps**

- Removing access before its replacement works.
- Treating a crashed service as a secured service.
- Editing a file and assuming the live system changed.
- Hardening forward while leaving leaked credentials valid.
- Treating last month's passing check as today's proof.

**One line to remember:** *Contract, trace, cut, rewrite, verify both ways, record, and recheck.*
