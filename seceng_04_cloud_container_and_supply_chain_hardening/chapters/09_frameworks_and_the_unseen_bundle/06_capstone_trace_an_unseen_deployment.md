## Capstone: Trace an Unseen Deployment

### Advance Organizer

**Goal.** You receive a deployment you have never seen: container build files, cluster manifests, cloud access policies and pipeline workflows. Without a scanner (a tool that grades configurations for you), you report every route you can demonstrate for an attacker to:

- break out of a container,
- gain more cloud or cluster permissions, or
- tamper with what gets built.

You also report what you could not determine.

**Prerequisites**

- **SLSA as graded build guarantees (ch09.it02):** a SLSA build level says how much you can trust the *record of how an artifact was built*, not whether its source or dependencies are harmless.
- **Choose the cuts and test them (ch09.it05):** you pick a small set of changes that breaks every path, then pair each claimed invariant (a statement that must stay true) with a probe that can fail.

**When this applies.** Use it for any review where the files cross layers: something in the pipeline decides what runs in a container, and something in that container holds an identity.

**Two ideas are new here**

- **Unaided end-to-end review procedure:** a fixed order of work that takes you from unfamiliar files to a defensible report.
- **Residual-risk statement:** the part of the report that says what remains uncertain, why it matters and how to resolve it.

> [!question] Entry Prediction  
> A reviewer opens a bundle and notices three things: a pipeline runs a stranger's code with a cloud identity that leads to administrator; the web app's service account may create pods; and the build installs packages without checking their hashes.
>
> The reviewer traces the first item to administrator, gets it fixed, and writes: "Critical path closed. Review complete."
>
> Predict what is wrong with that conclusion.

> [!check]- Answer & Why  
> The fix removes one **starting point** and the edges that depend on it. It says nothing about the others.
>
> A stranger who finds a bug in the web app never touches the pipeline, and can still use the pod-creating permission. A package publisher also needs no pull request.
>
> Severity ranks what to fix first. It does not tell you when to stop looking.

---

### Conceptual Why + Worked Example

#### The procedure, and why each step exists

| Step | Do this | Why it cannot be skipped |
| --- | --- | --- |
| 1. **Inventory** | List the files, identities and cross-file references. Note what is referenced but missing. | Paths cross files. A missing file is a blind spot you must name. |
| 2. **Transcribe** | Turn each file into numbered facts with a location. Write what happens when a field is absent. | Absent fields often grant the most. |
| 3. **Starts and targets** | List every party who could begin an attack, and every thing worth taking. | A search only finds paths from starts you named. |
| 4. **Search** | From each start, follow edges until the worklist (nodes still to expand) is empty. | Stopping at the first target hides other routes. |
| 5. **Account** | Give every fact a disposition: used, blocked, conditional, or no path found. | This catches what your search walked past. |
| 6. **Report and cut** | Give evidence for each path, rank it, choose cuts and probes. | A claim without a location cannot be checked. |
| 7. **State residual risk** | List the unknown, the assumed and the unexamined. | "I found nothing" is a statement about your search, not about the system. |

#### The bundle: `shop`

**Pipeline files**

```yaml
# .ci/test.yaml
on: { pull_request_target: {} }
permissions: { contents: read, id-token: write }
jobs:
  test:
    runs-on: hosted-linux
    steps:
      - uses: actions/checkout@<full-commit-hash>
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          allow-unsafe-pr-checkout: true
      - run: make test
```

```yaml
# .ci/release.yaml
on: { push: { branches: [main] } }
permissions: { contents: read, id-token: write }
jobs:
  release:
    runs-on: hosted-linux
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: example/cloud-login@<full-commit-hash>
        with: { role: ci-deploy }
      - env: { PIP_TOKEN: "${{ secrets.PIP_TOKEN }}" }
        run: |
          docker build --build-arg PIP_TOKEN="$PIP_TOKEN" -t registry.example/shop/web:latest .
          docker push registry.example/shop/web:latest
```

**Build file** (`requirements.txt` lists package names and versions, with no hashes)

```dockerfile
FROM registry.example/base/python:3.12
ARG PIP_TOKEN
COPY . /app
RUN pip install --index-url "https://ci:${PIP_TOKEN}@pkgs.example/simple" -r /app/requirements.txt
CMD ["python", "/app/server.py"]
```

**Cluster manifests**

```yaml
# deploy.yaml
apiVersion: v1
kind: Namespace
metadata: { name: shop }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: web, namespace: shop }
spec:
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      serviceAccountName: web
      containers:
        - { name: web, image: "registry.example/shop/web:latest" }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: web, namespace: shop }
rules:
  - { apiGroups: [""], resources: ["pods"], verbs: ["get", "list", "create"] }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: web, namespace: shop }
subjects: [{ kind: ServiceAccount, name: web, namespace: shop }]
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: Role, name: web }
```

**Cloud policies** (action names are simplified and vendor-neutral)

```json
// trust.json: who may become role ci-deploy
{"Statement":[{"Effect":"Allow",
  "Principal":{"Federated":"ci-issuer"},
  "Action":"sts:AssumeRoleWithWebIdentity",
  "Condition":{
    "StringEquals":{"ci-issuer:aud":"cloud-sts"},
    "StringLike":{"ci-issuer:sub":"repo:acme/shop:*"}}}]}

// ci-deploy.json
{"Statement":[
  {"Effect":"Allow","Action":"registry:PutImage","Resource":"registry/shop/web"},
  {"Effect":"Allow","Action":"fn:UpdateFunctionCode","Resource":"fn/nightly-report"}]}

// report-job.json
{"Statement":[{"Effect":"Allow","Action":"iam:AttachRolePolicy","Resource":"role/report-job"}]}

// node-role.json: the identity of each cluster node
{"Statement":[{"Effect":"Allow","Action":"storage:GetObject","Resource":"bucket/customer-exports/*"}]}
```

```yaml
# functions.yaml
nightly-report: { runsAs: role/report-job, schedule: "0 2 * * *" }
```

**Captured from a disposable test copy of the `web` container** (the last two lines were run on its node)

```text
$ grep -E '^(Uid|CapEff|NoNewPrivs|Seccomp):' /proc/self/status
Uid:        0   0   0   0
CapEff:     00000000a80425fb
NoNewPrivs: 0
Seccomp:    0
$ cat /proc/self/uid_map
         0          0 4294967295
$ readlink /proc/self/ns/pid /proc/self/ns/user
pid:[4026532418]
user:[4026531837]
node$ readlink /proc/self/ns/pid /proc/self/ns/user
pid:[4026531836]
user:[4026531837]
```

#### Steps 1 and 2: inventory and transcribe

**Identities:** the CI token, `ci-deploy`, `report-job`, the `web` service account and the node role. **Missing from the bundle:** branch settings, registry settings, organization guardrails, metadata-endpoint configuration and the app's source review.

| ID | Fact (evidence) | Rationale for recording it |
| --- | --- | --- |
| F1 | `test.yaml` uses `pull_request_target` | Runs with the base repository's authority |
| F2 | It checks out the PR head, opts out of the guard, runs `make test` | A stranger controls what `make` does |
| F3 | `test.yaml` grants `id-token: write` | Any code in the job can request a signed identity token |
| F4 | `trust.json` subject is `repo:acme/shop:*` | Any run context in this repo matches |
| F5 | `ci-deploy` can push `shop/web` and replace `nightly-report` code | Two outgoing edges, no wildcard |
| F6 | `nightly-report` runs as `report-job` on a schedule | New code runs without an invoke permission |
| F7 | `report-job` may attach policies to itself, no condition | It can grant itself anything attachable |
| F8 | `web` runs `:latest`; no signature rule appears | A replaced tag runs at the next pull |
| F9 | Token automount is absent (so **mounted**); Role allows `create pods` | Creating a workload is indirect access |
| F10 | Namespace `shop` has no enforcement label | Nothing shown rejects a dangerous pod |
| F11 | No NetworkPolicy | Nothing shown limits outbound traffic |
| F12 | UID 0, identity UID map, seccomp mode 0 | Root, no user-namespace remapping, no syscall filter |
| F13 | Dependencies have no hashes and install during the release build | A publisher's code runs in your build |
| F14 | `PIP_TOKEN` is a build argument used in `RUN` | Its value is exposed in layer history |
| F15 | Node role reads `customer-exports` | Node access reaches data |
| F16 | `release.yaml` can also become `ci-deploy` | A second job holding the same authority |

**Reading F12.** `CapEff` ends in `a80425fb`. The hex digit covering bits 20 to 23 is `0`, so bit 21 (`CAP_SYS_ADMIN`, broad administration) is absent. The PID namespace numbers differ from the node's, so the process view is separate. The user namespace numbers match, so container root is the same UID as node root.

This is the point from ch01.it08: separate views, **one kernel**. A container is not a virtual machine.

#### Step 3: starts and targets

| Starts | Targets |
| --- | --- |
| **S1** a stranger who opens a pull request from a fork | **T1** cloud administrator |
| **S2** a publisher of any installed package | **T2** customer exports |
| **S3** an internet user who finds a bug in `web` (**assumed**) | **T3** attacker code running as `web` |

S3 is an assumption you make deliberately: you cannot prove the app has a bug, so you ask what one would be worth.

#### Step 4: search until the worklist is empty

Trace from S1. Take one node, add everything it reaches, repeat.

| Expand | Evidence | Newly added |
| --- | --- | --- |
| S1 | F1, F2 | CI test job |
| CI test job | F3, F4 | `ci-deploy` |
| `ci-deploy` | F5, F6 | `nightly-report`, `web` container (**T3**) |
| `nightly-report` | F6 | `report-job` |
| `report-job` | F7 | **T1** |
| `web` container | F9, F10 | new pod mounting the node's root directory, so **node root** |
| node root | F15 | **T2** |
| (empty) |  | stop |

We reached T1 at row five and **kept going**. Rows six and seven are a different disaster.

S2 enters at the `web` container through F13 and F8. S3 enters there directly. Both inherit rows six and seven.

Note one edge that does **not** exist: S2's code runs inside the build container, which can see `PIP_TOKEN` but is not automatically handed the job's identity-token request. [Inference: this assumes default build isolation.]

```mermaid
flowchart LR
  S1([S1 fork author]) -->|F1 F2| CI[CI test job]
  CI -->|F3 F4| DEP[ci-deploy]
  DEP -->|F5| FN[nightly-report]
  FN -->|F6| REP[report-job]
  REP -->|F7| T1{{T1 cloud admin}}
  DEP -->|F5 F8| WEB[T3 web container]
  S2([S2 package publisher]) -->|F13 F8| WEB
  S3([S3 assumed app bug]) --> WEB
  WEB -->|F9 F10| NODE[node root]
  NODE -->|F15| T2{{T2 customer exports}}
  WEB -.->|C1 metadata settings unknown| T2
```

Solid edges are supported by the files. The dotted edge is **conditional**: it exists only if something outside the bundle is true.

#### Step 5: account for every fact

F1 to F10, F13 and F15 are used in paths. The rest need a written disposition.

| Fact | Disposition |
| --- | --- |
| F11 | **Conditional C1:** `web` may reach the node's credentials through the metadata endpoint, depending on its settings. |
| F12 | **No direct breakout demonstrated.** Checked: capabilities are the runtime default, no host paths, no host namespace flags, no privileged field. Root with no syscall filter still leaves a wide kernel surface. |
| F14 | **Conditional C2:** anyone who can pull the image can read the token. If it can publish packages, it feeds S2. Its scope is unknown. |
| F16 | **No path found from S1 to S3:** actions are pinned and only pushes to `main` trigger it. This depends on branch protection, which is not shown. |

C2 is the payoff of this step. No search from your three starts would have surfaced it.

#### Step 6: report, cut and probe

| Rank | Path | Effort and damage |
| --- | --- | --- |
| **P1** | S1 → CI → `ci-deploy` → function → `report-job` → T1 | One pull request (plus a wait until 02:00); total cloud control |
| **P2** | S1 → CI → `ci-deploy` → image → T3 → node → T2 | One pull request plus a pod restart; customer data |
| **P3** | S3 → T3 → node → T2 | Needs an app bug; customer data |
| **P4** | S2 → build → image → T3 → node → T2 | Needs a hostile package release; customer data |

**P1 has no wildcard in any action or resource name after the trust pattern.** Fix F4's `*` alone and, as ch06.it07 showed, the chain of exact grants behind it is untouched.

| Cut | Breaks | Probe that can fail |
| --- | --- | --- |
| **K1** `test.yaml`: use `pull_request`, drop `id-token: write` and the head override | P1, P2 | From a test fork, check `ACTIONS_ID_TOKEN_REQUEST_URL`; it must be unset |
| **K2** remove `create` from the `web` Role | P2, P3, P4 to T2 | `kubectl auth can-i create pods --as=system:serviceaccount:shop:web -n shop` must print `no` |
| **K3** hash-locked dependencies, installed with hash checking required | P4 substitution | Alter one hash in a test branch; the build must fail |
| **K4** remove self-attach from `report-job` (second barrier on P1) | P1 | A permission query for that action on that role must return deny |
| **K5** enforce `baseline` on `shop` (second barrier on the tail) | P2 to P4 to T2 | A server-side dry run of a `hostPath` pod must be rejected |

K5 uses `baseline` because `restricted` would also reject the current root-running `web` pod.

K2 keeps attackers away from T2, but **not** out of `web`. P3's app bug lies outside these files, so it can only be contained. K3 does not help if the package was already hostile when you recorded its hash.

#### Step 7: the residual-risk statement

A good entry names **the gap, what it could change and how to close it**.

| Kind | Gap | Could change | Resolve by |
| --- | --- | --- | --- |
| Unknown | Metadata endpoint settings | C1 becomes a path that survives K2 and K5 | Probe from a test pod |
| Unknown | Scope of `PIP_TOKEN` | C2 may give a way to start P4 | Read the package index's permissions |
| Unknown | Guardrails or permission boundaries | P1 may be capped | Get the effective policy of `report-job` |
| Unknown | Event policy, branch protection, token subject format | P1, P2 or the release job's safety | Export settings; decode one real token |
| Assumed | An administrator-level policy exists to attach | P1's final step | List attachable policies |
| Assumed | `web` has an exploitable bug | P3's likelihood, not its impact | Application review and testing |
| Not examined | Kernel and runtime vulnerabilities, app source, base image contents, insiders | Unlisted paths | Separate work; do not imply coverage |

**Unknown is not safe.** Keep P1 in the report even though a platform setting might block it, and say which setting.

---

### Faded Example

Bundle `reports`. Steps 1 to 3 are partly done; you finish the search and the account.

```yaml
# .ci/preview.yaml
on: { issue_comment: { types: [created] } }
permissions: { contents: read, pull-requests: read, id-token: write }
jobs:
  preview:
    if: startsWith(github.event.comment.body, '/preview')
    runs-on: hosted-linux
    environment: preview
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - env: { GH_TOKEN: "${{ github.token }}" }
        run: gh pr checkout ${{ github.event.issue.number }}
      - run: |
          echo "Requested: ${{ github.event.comment.body }}"
          make preview
```

```json
// trust for preview-role: sub must EQUAL "repo:acme/reports:environment:preview"

// preview-role.json
{"Statement":[
  {"Effect":"Allow","Action":["fn:CreateFunction","fn:InvokeFunction"],"Resource":"fn/preview-runner"},
  {"Effect":"Allow","Action":"iam:PassRole","Resource":"role/etl"},
  {"Effect":"Allow","Action":"storage:PutObject","Resource":"bucket/release/*"},
  {"Effect":"Deny","Action":"storage:PutObject","Resource":"bucket/release/*"}]}

// etl.json (etl's trust policy lets the function service use it)
{"Statement":[{"Effect":"Allow","Action":"iam:CreateAccessKey","Resource":"user/ops-admin"}]}

// ops-admin is an administrator
```

```yaml
# logship.yaml (a DaemonSet runs one copy on every node)
apiVersion: apps/v1
kind: DaemonSet
metadata: { name: logship, namespace: reports }
spec:
  selector: { matchLabels: { app: logship } }
  template:
    metadata: { labels: { app: logship } }
    spec:
      containers:
        - name: logship
          image: registry.example/vendor/logship:stable
          securityContext:
            runAsUser: 0
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: rt, mountPath: /run/containerd/containerd.sock, readOnly: true }
      volumes:
        - { name: rt, hostPath: { path: /run/containerd/containerd.sock } }
```

**Filled in for you, path R1:** any commenter writes `/preview` followed by shell syntax on a pull request. The expression is pasted into the script before the shell reads it, so the commenter's text runs on the runner. The job requests a token whose subject matches exactly, then becomes `preview-role`.

> [!question] Complete the review
>
> 1. Finish R1 to its target.
> 2. Find a second, independent way to run code on the same runner.
> 3. Give a disposition for the two `bucket/release/*` statements.
> 4. Trace from a start of your choice through `logship`. Which security fields cut the path?
> 5. Write three residual-risk entries.

> [!check]- Answer & Why  
> **1. R1:** `preview-role` creates `preview-runner` with its own code, passes it `role/etl`, and invokes it. The code runs as `etl`, creates an access key for `ops-admin`, and the attacker is administrator. **Why:** creating compute plus passing a role lets you act as that role. No wildcard is needed.
>
> **2. R2:** `gh pr checkout` brings in the fork's code and `make preview` runs it. Anyone may post the triggering comment. **Why it survives:** quoting the comment body fixes R1 only. A guard inside the checkout action does not apply to a command-line checkout.
>
> **3. No edge.** An explicit deny overrides the allow. Record it as *blocked by the Deny statement*, so a later reader knows you checked it.
>
> **4. R3:** whoever can move the `:stable` tag, or exploit a bug in `logship`, can call the runtime socket, start a privileged container and take the node. **None of the fields cuts it:**
>
> - `readOnly: true` stops changes to the mounted file, not connecting to a socket and sending requests.
> - Dropping capabilities does not matter if UID 0 owns the socket. [Assumption: the usual root ownership.]
> - A read-only root filesystem and no privilege escalation do not restrict what the runtime does on request.
>
> **5. Examples:**
>
> - Protection rules on the `preview` environment are not shown. Required reviewers would gate R1 and R2; check the settings.
> - Guardrails on `preview-role` and `etl` are not shown and could cap R1; query effective permissions.
> - The node's cloud identity is not in the bundle, so R3's damage beyond the node is unknown; obtain that policy.

---

### Boundary Conditions & Failure Modes

#### Where the procedure breaks

| Failure | Symptom | Response |
| --- | --- | --- |
| Referenced file is missing | A role or action has no definition | Mark the edge conditional; never assume it is empty |
| Generated or templated configuration | The files differ from what gets applied | Review the rendered output, or say you did not |
| Running state has drifted | Inspect output contradicts the manifest | Report both; the running system decides today's risk |
| Unfamiliar dialect | You skip fields you cannot read | Translate to principal, action, resource and condition; list what you could not translate |
| Very large bundle | The worklist is never finished | State which starts and files you completed |
| Flaw in code or kernel | No configuration fact reveals it | Say it is outside the method |

#### Platform defaults move

A file can look exploitable while a platform default blocks it, or look safe to someone who trusts a default that does not reach their case. Current GitHub examples:

- Version 7 of the checkout action rejects fork pull request code under `pull_request_target` unless the workflow opts out. The protection has gaps: command-line fetches and downloaded artifacts fall outside it. [github](https://github.blog/changelog/2026-06-18-safer-pull_request_target-defaults-for-GitHub-actions-checkout/)[docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- Public repositories with no event policy of their own were due to have this trigger blocked, with enforcement set for December 2, 2026 for those on the default policy. [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- A name-only subject pattern like F4 may not match newer repositories, because those created after July 15, 2026 put numeric owner and repository IDs in the subject. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)

None of these settings is visible in the `shop` files. That is why they appear in its residual-risk statement.

#### Two tempting shortcuts

- **"The scan is clean and the provenance is signed."** A vulnerability scan matches known identifiers against listed components. Provenance records how something was built. A hostile build step can pass both (ch08.it05).
- **"I found no path."** The accurate sentence is: *no path was found in the graph built from these facts, under these assumptions.* A forgotten start, a missing file or a mistaken default can each hide one.

---

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem: bundle `billing`

Do all seven steps on paper before opening the answer. Treat the repository as public and accepting fork pull requests.

```yaml
# runners.yaml
builder-1: { type: self-hosted, reset_between_jobs: false }

# .ci/test.yaml
on: { pull_request: {} }
permissions: { contents: read }
jobs:
  test:
    runs-on: [builder-1]
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - run: make test

# .ci/release.yaml
on: { push: { branches: [main] } }
permissions: { contents: read, id-token: write }
jobs:
  release:
    runs-on: [builder-1]
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: example-org/build-push@v2          # outputs the image digest
      - run: sign --key cloud://key/release "$DIGEST"
      - run: ./deploy.sh "$DIGEST"               # patches deployment/billing-api
```

```dockerfile
FROM registry.example/base/go@sha256:<digest>
RUN curl -fsSL https://get.tools.example/install.sh | sh
COPY . /src
RUN cd /src && make build
USER 10001
CMD ["/src/bin/api"]
```

```yaml
# cluster.yaml (excerpts)
namespace billing:
  labels: { pod-security.kubernetes.io/enforce: restricted }
deployment billing-api:
  serviceAccountName: billing-api
  automountServiceAccountToken: false
  image: registry.example/billing/api@sha256:<digest>
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    allowPrivilegeEscalation: false
    readOnlyRootFilesystem: true
    capabilities: { drop: ["ALL"] }
    seccompProfile: { type: RuntimeDefault }
signature admission webhook:
  requires: signature by key/release for registry.example/billing/*
  failurePolicy: Ignore
identity mapping:
  billing/billing-api: role/billing-api
```

```text
trust for release-role : sub EQUALS repo:acme/billing:ref:refs/heads/main, aud EQUALS cloud-sts
release-role           : registry:PutImage billing/api; signing:Sign key/release;
                         cluster:PatchDeployment billing/billing-api
billing-api role       : secrets:GetSecretValue secret/billing/db
```

> [!question] Report  
> Give every demonstrable path with evidence, every blocked or conditional item, a cut for each path with one probe, and your residual-risk statement.

> [!check]- Answer & Why  
> **Targets:** the database secret, and control of the code running as `billing-api`.
>
> **Shared tail:** an image is signed, deployed and admitted; it runs as `billing-api`; the workload identity mapping gives it the cloud role; it reads `secret/billing/db`. Turning off the cluster token does not remove this separate cloud identity.
>
| Path | Start and entry | Evidence |
| --- | --- | --- |
| **X1** | Fork author's `make test` leaves a process on `builder-1`, which waits for the release job, then uses its authority or alters its build | `pull_request` runs on `builder-1`; no reset; release job shares it |
| **X2** | Controller of `example-org/build-push` moves `v2`; their code runs in the release job | mutable action tag; `id-token: write` |
| **X3** | Controller of the install URL runs code during the image build, which alters the binary | `curl ... | sh`; the pipeline then signs the result |
>
> **Why the exact subject match does not stop X1 or X2:** the token is requested by the real release job on the real branch. **Why the signature does not stop any of them:** the legitimate signer signs the hostile image (and in X1 and X2 the attacker may control the signer).
>
> **Blocked:** patching the Deployment to add a host path or privileged mode is rejected by `restricted` enforcement.
>
> **No breakout found** from `billing-api`: non-root, no capabilities, runtime default filter. It still shares the node's kernel.
>
> **Conditional:** `failurePolicy: Ignore` fails open. If the verifier is unreachable, unsigned images are admitted. It adds little to X1 to X3, which can already pass the check, but matters for anyone who can deploy and cannot sign. Set it to `Fail`.
>
> **Cuts and probes** (each path needs its own, because the app needs its secret [assumption]):
>
> - X1: run fork tests on a throwaway runner. Probe: a test PR writes a marker file; a later job must not find it.
> - X2: pin the action to a full commit hash. Probe: a review rule that fails on any tag reference, tested with one deliberately added.
> - X3: fetch the tool as a file and verify its expected digest before running it. Probe: change the expected digest; the build must fail.
>
> **Residual risk:** fork-approval settings (they gate X1 but do not reset the runner); branch protection on `main`; what else `builder-1` stores or can reach; whether `builder-1` is already compromised; code inside the pinned checkout action and the base image; no network policy shown, so exfiltration may be unrestricted; app source and kernel flaws not examined.
>
> **If you reported only X1:** fixing the runner leaves two complete routes to the same secret.

#### Transfer: judge someone else's conclusion

> [!question] A new situation  
> A colleague reports on a system you have not seen: "We run pods in a sandboxed runtime, removed every wildcard from IAM, the base image scan is clean, and we verify SLSA Build L3 provenance. There are no attack paths." Which conclusions follow? Rewrite the last sentence.

> [!check]- Answer & Why
>
| Evidence offered | What it supports | What it does not |
| --- | --- | --- |
| Sandboxed runtime | A narrower route from the workload to the host kernel | Protection from API permissions, mounted secrets or cloud identities |
| No wildcards | Grants name specific things | That exact grants cannot chain into administrator |
| Clean base scan | No matched known vulnerabilities in what was listed | That build steps or later dependencies are benign |
| Build L3 provenance, verified against expected values | Strong evidence of where and how the artifact was built | That the source or dependencies are not hostile |
>
> **None supports "there are no attack paths."**
>
> A defensible rewrite: "We have not yet traced paths across pipeline, cluster and cloud identities. These four controls narrow specific steps. Until we name starts and targets and search from each, we cannot report which paths remain."
>
> **Why:** a control answers "can this step happen?" A review asks "can anyone get from a start to a target by any route?"

---

### Retention Anchors

**Order of work:** inventory → transcribe → starts and targets → search to empty → account for every fact → report and cut → residual risk.

**Decision triggers**

| When you see | Ask |
| --- | --- |
| A field is absent | What does the platform do by default? |
| Code from outside runs in a job | What can that job become, and what does it leave behind? |
| Create, update or patch on compute | Which identity will the new code run as? |
| A mutable tag | Who can move it? |
| A signature or provenance check | Who can cause a legitimate signature, and does the check fail closed? |
| A path reaches its target | What is still on the worklist? |

**Invariants of a finished review**

- Every step of every path points to a file and line, or is labelled as assumed or conditional.
- Every fact has a disposition.
- Every path is covered by a cut, and every cut has a probe that can fail.
- "No path found" always travels with what was searched and what was not.

**Error traps**

- **First-critical stop:** severity sets priority, not completeness.
- **Silence as safety:** an empty result is limited by your facts and starts.
- **Container as wall:** separate namespaces still share one kernel.
- **Exact as harmless:** grants without wildcards still chain.
- **Scanned as secured:** a base-image scan does not check what your build executes.

In the next unit, you take a report like this and harden and verify the bundle.
