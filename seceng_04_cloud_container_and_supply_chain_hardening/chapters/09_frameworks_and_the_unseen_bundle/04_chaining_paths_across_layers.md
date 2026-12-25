## Chaining Paths Across Layers

### Advance Organizer

**Goal.** You will join pipeline, cluster, node, and cloud findings into end-to-end attack routes, cite a line for every step, and order the routes by how bad and how easy they are.

**Prerequisite refresher (ch09.it03, Inventory an Unseen Bundle):** you listed every identity, credential, and cross-file trust reference in an unfamiliar set of deployment files.

**When this applies.** Use it once the inventory exists and you have findings in more than one kind of file.

You already know three pieces of this:

| Earlier skill | What it traced | Its role here |
| --- | --- | --- |
| Tracing a Breakout Path (ch03.it01) | container to node | one stretch of a route |
| Role Chains and Reachability (ch06.it02) | role to role | another stretch |
| Channels Between Trust Levels (ch07.it07) | untrusted job to trusted job | the way in, or a bridge |

> [!question] Entry Prediction  
> Three teams each file one finding, and each rates it "low":
>
> 1. **Pipeline team:** "A job that tests pull requests may also request an identity token."
> 2. **Cluster team:** "One namespace warns about risky pods but does not block them."
> 3. **Cloud team:** "Worker machines may switch into one automation role. No wildcards anywhere."
>
> What is the worst outcome if all three are true in one system? What is wrong with rating them separately?

> [!check]- Answer & Why  
> Depending on how the names connect, an outsider who opens a pull request could end up as cloud administrator.
>
> The tempting reasoning is "three unlikely things must all happen, so the chance is tiny", like $0.1 \times 0.1 \times 0.1$. That arithmetic is for independent chance events. These are **settings**. If the lines are in the files, all the preconditions hold at the same time, every day, for every attacker. Each team also saw only where its own finding starts, not what the next team's file lets it reach.

### Conceptual Why + Worked Example

#### Why chaining works

Each attack step has the form **precondition, action, gain**. The gain of one step often satisfies the precondition of the next, even when the two steps are written in different files by different teams. An attacker does not care which team owns a file.

So you trace with one question, asked repeatedly: **"Holding this, which line lets me get something else?"**

#### The bundle (read the files first)

Labels such as `W2` are citation handles added for this lesson. They are not part of the files. The `...@<commit-hash>` entries stand for full commit hashes. A **registry** is the server that stores images.

**Pipeline workflow**

```yaml
W1   on:
W2     pull_request_target:
W3   permissions:
W4     contents: read
W5     id-token: write
W6   jobs:
W7     preview:
W8       runs-on: hosted-linux
W9       environment: ci
W10      steps:
W11        - uses: actions/checkout@<commit-hash>
W12          with:
W13            ref: ${{ github.event.pull_request.head.sha }}
W14            allow-unsafe-pr-checkout: true
W15        - run: scan-image registry.example/base/node:20 --fail-on critical
W16        - run: make test
W17        - run: ./deploy-preview.sh
```

**Containerfile**

```dockerfile
C1   FROM registry.example/base/node:20
C2   WORKDIR /app
C3   COPY . .
C4   RUN npm ci
C5   CMD ["node", "server.js"]
```

**Cluster manifests** (abbreviated)

```yaml
K1   kind: Namespace
K2   metadata:
K3     name: shop
K4     labels:
K5       pod-security.kubernetes.io/warn: restricted
     ---
K6   kind: Role
K7   metadata: {name: deployer, namespace: shop}
K8   rules:
K9   - apiGroups: ["apps"]
K10    resources: ["deployments"]
K11    verbs: ["create", "update"]
     ---
K12  kind: RoleBinding
K13  metadata: {name: deployer, namespace: shop}
K14  subjects: [{kind: User, name: "cloud:role/ci-deployer"}]
K15  roleRef: {kind: Role, name: deployer}
     ---
K16  kind: Deployment
K17  metadata: {name: shop-api, namespace: shop}
K18  # pod template, containers:
K19  - name: api
K20    image: registry.example/shop-api:stable
K21    imagePullPolicy: Always
```

**Cloud roles**

```json
D1  { "role": "ci-deployer",
D2    "trust": { "Effect": "Allow",
D3      "Principal": "issuer:https://ci.example",
D4      "Action": "identity:AssumeRoleWithToken",
D5      "Condition": { "StringEquals": {
D6        "token:aud": "cloud.example",
D7        "token:sub": "repo:acme/shop:environment:ci" } } },
D8    "permissions": [
D9      { "Effect": "Allow", "Action": "cluster:Connect", "Resource": "cluster/prod" },
D10     { "Effect": "Allow", "Action": "registry:PushImage", "Resource": "registry/shop-api" } ] }

N1  { "role": "node-role", "permissions": [
N2      { "Effect": "Allow", "Action": "registry:PullImage", "Resource": "registry/shop-api" },
N3      { "Effect": "Allow", "Action": "identity:AssumeRole", "Resource": "role/ops-automation" } ] }

O1  { "role": "ops-automation",
O2    "trust": { "Effect": "Allow", "Principal": "role/node-role", "Action": "identity:AssumeRole" },
O3    "permissions": [
O4      { "Effect": "Allow", "Action": "identity:PassRole", "Resource": "role/platform-admin" },
O5      { "Effect": "Allow", "Action": ["functions:Create", "functions:Update", "functions:Invoke"],
O6        "Resource": "function/nightly-cleanup" } ] }

A1  { "role": "platform-admin",
A2    "trust": { "Effect": "Allow", "Principal": "service:functions", "Action": "identity:AssumeRole" },
A3    "attached": "AccountAdministrator" }
```

**Facts that are not in the files** (from the platform team)

| Label | Fact |
| --- | --- |
| S1 | The repository is public, and an event policy explicitly allows `pull_request_target`. |
| S2 | Environment `ci` requires no reviewer. |
| S3 | The cluster treats cloud role X as cluster user `cloud:role/X`. |
| S4 | No network policy, no admission rule other than namespace labels, no cluster-wide pod level, node seccomp default off. |
| S5 | The registry allows a tag to be overwritten. |
| S6 | Node metadata endpoint settings: **not supplied**. |
| S7 | No guardrail, permission boundary, or explicit deny applies to these roles. |

#### What the kernel reports

The output below is illustrative, from disposable test pods matching this bundle.

```text
# copy of shop-api (C1–C5, K16–K21)
$ grep -E '^(Uid|CapEff|NoNewPrivs|Seccomp):' /proc/1/status
Uid:         0  0  0  0
CapEff:      00000000a80425fb
NoNewPrivs:  0
Seccomp:     0

# test pod in namespace shop with privileged: true
Uid:         0  0  0  0
CapEff:      000001ffffffffff
NoNewPrivs:  0
Seccomp:     0
$ readlink /proc/1/ns/mnt /proc/1/ns/pid
mnt:[4026532841]        # host shows mnt:[4026531841]
pid:[4026532844]        # host shows pid:[4026531836]
```

Read this carefully:

- **Ordinary pod:** it runs as UID 0 with no system-call filter (`Seccomp: 0`). Capability 21, `CAP_SYS_ADMIN`, is absent: the hex pair covering bits 16–23 is `04`, which is bit 18 only. These lines alone do **not** justify a breakout step.
- **Privileged pod:** its namespace numbers differ from the host's, yet it holds every capability, has no filter, and can access host devices. It can reach the host's disk and write sensitive host files.

A container is a host process using the host's kernel. Separate namespaces change what it **sees**. They do not give it its own kernel, as a virtual machine would have.

#### Trace the steps

| Edge | Precondition (evidence) | Action | Gain |
| --- | --- | --- | --- |
| E1 | Fork PR starts a base-authority job (W2, S1) that checks out PR code (W13, W14) and runs it (W16) | Open a PR with a changed `Makefile` | Code running in the CI job |
| E2 | Job may request a signed token (W5), runs in `ci` (W9, S2), and the role accepts that exact subject (D3–D7) | Request the token and exchange it (the exchange often called OIDC, OpenID Connect) | `ci-deployer` credentials |
| E3 | Role may connect (D9), cluster maps it to a user (S3), user may create deployments (K9–K15) | Connect to the cluster | Ability to run pods in `shop` |
| E4 | Namespace only warns (K5), and nothing else blocks (S4) | Deploy a privileged pod | **Node root** |

Three details matter:

- W11 pins the checkout action to a commit hash. That fixes which **action** runs, not which **code** it fetches.
- The scan at W15 passes or fails on known vulnerabilities in the base image. The attacker's `Makefile` is not in that image and has no CVE identifier.
- `id-token: write` covers the whole job. It does not matter that the deploy script comes after `make test`.

#### Keep going: the other edges

| Edge | Precondition (evidence) | Action | Gain |
| --- | --- | --- | --- |
| E5 | No egress policy (S4). **Assumed:** metadata answers pods (S6) | Query metadata from an ordinary pod | `node-role` credentials |
| E6 | Attacker already has node root (E4) | Query metadata as the node itself | `node-role` credentials |
| E7 | N3 grants the switch and O2 trusts the caller | Assume the role | `ops-automation` |
| E8 | O4 passes the admin role, O5–O6 create or update and invoke a function, A2 lets the function service use that role | Run own code in a function as `platform-admin` | **Cloud administrator** (A3) |
| E9 | Role may push (D10), tag can be overwritten (S5), production pulls that tag (K20, K21), no signature rule (S4) | Push an attacker image as `shop-api:stable` | Code in production at the next pod replacement |

Notice that **no policy here contains a wildcard**. Every action, resource, and subject is named exactly. The role chain still reaches administrator, because reachability follows what each named permission **lets you become or control**.

#### Draw it

```mermaid
flowchart TD
  X["Outsider with a fork"]
  subgraph PIPE["Pipeline"]
    J["Code in CI job"]
  end
  subgraph CLOUD1["Cloud"]
    D["ci-deployer"]
  end
  subgraph CLUSTER["Cluster"]
    P["Run pods in shop"]
    R["Code in shop-api pod"]
  end
  subgraph NODE["Node"]
    NR["Node root"]
  end
  subgraph CLOUD2["Cloud"]
    NO["node-role"]
    OPS["ops-automation"]
    ADM["platform-admin"]
  end
  X -->|"E1: W2 W13 W14 W16 S1"| J
  J -->|"E2: W5 W9 D2-D7 S2"| D
  D -->|"E3: D9 K9-K15 S3"| P
  D -->|"E9: D10 K20 K21 S4 S5"| R
  P -->|"E4: K5 S4"| NR
  P -.->|"E5: S4, S6 assumed"| NO
  R -.->|"E5: S4, S6 assumed"| NO
  NR -->|"E6: node position"| NO
  NO -->|"E7: N3 O2"| OPS
  OPS -->|"E8: O4-O6 A2 A3"| ADM
```

Now the names for what you just built:

- **Unified attack graph:** one graph for the whole bundle. Each node is something the attacker **controls** (a job, a role, a pod, a machine). Each arrow is one precondition-action-gain step with its evidence.
- **Layer-crossing edge:** an arrow that starts in one layer and ends in another, such as E2 (pipeline to cloud) or E3 (cloud to cluster). Its proof usually needs **both halves of a cross-file reference**: W9 must match D7, and K14 must match the role named at D1. One half alone proves nothing.

#### Rank the paths

**Path ranking by effort and damage** orders routes so the worst, easiest ones come first.

- **Damage:** what the final node controls. Here, the cloud account outranks one node, which outranks one application.
- **Effort:** what the attacker needs to start, whether they must wait for someone else, and any special skill or luck. Step count matters least.

Rank by damage, then by effort. Mark unproven edges instead of silently keeping or dropping them.

| Rank | Path | End | What makes it harder |
| --- | --- | --- | --- |
| 1 | A: E1, E2, E3, E4, E6, E7, E8 | Cloud admin | Nothing. No waiting, every edge evidenced. |
| 2 | B: E1, E2, E3, E5, E7, E8 | Cloud admin | E5 is assumed. Test it with an in-pod probe. |
| 3 | C: E1, E2, E9, E5, E7, E8 | Cloud admin | E5 is assumed, and a pod must be replaced. |

The longest path ranks first, because all of its steps are available on demand. The missing `USER` instruction (C1–C5) is a real finding, but none of these edges depends on it. Say so rather than padding a path with it.

> [!question] Quick Prediction  
> Someone adds `pod-security.kubernetes.io/enforce: baseline` to namespace `shop`. Which of paths A, B, and C remain?

> [!check]- Answer & Why  
> **B and C remain.** The baseline level refuses privileged pods, so E4 disappears and A with it. B only needs an ordinary pod, which baseline allows. C never asks the cluster API for anything: it changes what the existing Deployment pulls. Fixing the most dramatic step does not remove every route to the same target.

#### Now connect to the frameworks

- **Zero trust** says identity, not network location, should be the boundary, and to assume breach and limit the blast radius. In this graph, D7 verifies *which job context* holds a token, not *which code* is inside it. The damage column is the blast radius.
- **Supply-chain integrity levels** (such as SLSA build levels) describe how trustworthy the build record is. They do not describe what a stolen push permission can reach. A clean base-image scan covers even less.

### Faded Example

A second bundle. All subjects and resources are exact names.

```yaml
# pr-build workflow
B1   on: pull_request
B2   permissions: {contents: read}
B3   # job "build":
B4   - uses: actions/checkout@<commit-hash>
B5   - run: make dist
B6   - uses: actions/upload-artifact@<commit-hash>
B7     with: {name: dist, path: dist/}

# release workflow
R1   on:
R2     workflow_run:
R3       workflows: [pr-build]
R4       types: [completed]
R5   permissions: {actions: read, id-token: write}
R6   # job "publish":
R7   - uses: actions/download-artifact@<commit-hash>
R8     with: {name: dist, run-id: "${{ github.event.workflow_run.id }}", github-token: "${{ github.token }}"}
R9   - run: build-and-push registry.example/billing:latest ./dist
R10  - run: sign-image --keyless "$PUSHED_DIGEST"
```

```text
Q1  Admission: registry.example/billing must be signed by repo acme/billing, release workflow, main
Q2  Deployment image: registry.example/billing:latest
Q3  Deployment serviceAccountName: billing
Q4  Service account billing maps to cloud role billing-runtime
M1  billing-runtime: Allow identity:CreateAccessKey on user/breakglass-admin
M2  user/breakglass-admin has AccountAdministrator attached
T1  Fork PR runs need approval only for first-time contributors
T2  The release job's token is accepted by a role that can push registry/billing
```

**F1 (given):** precondition B1, B4, B5, T1. Action: a returning contributor opens a PR. Gain: code in the build job, with a read-only token and no secrets.

**F5 (given):** precondition M1, M2. Action: create a key for the admin user. Gain: cloud administrator.

> [!question] Fill in F2, F3, and F4  
> For each, give precondition (with lines), action, and gain. Then say which edges cross layers, whether the signature rule at Q1 stops the path, and what adds effort.

> [!check]- Answer & Why
>
| Edge | Precondition | Action | Gain |
| --- | --- | --- | --- |
| F2 | Build uploads its output (B6, B7). Release runs after it completes (R2–R4) and downloads that run's artifact (R7, R8) | Put attacker content in `dist/` | Control over the privileged job's input |
| F3 | Release packages, pushes, and signs that input (R9, R10, T2) | Wait for the automatic release run | A signed attacker image |
| F4 | Signature matches the expected signer (Q1), production uses the tag (Q2), pod identity maps to a role (Q3, Q4) | Wait for a pod replacement | Code in the pod, then `billing-runtime` |
>
> **Layer-crossing edges:** F3 (pipeline to registry and into what the cluster will accept) and F4 (cluster to cloud). F2 crosses a **trust level** inside the pipeline, the channel pattern from ch07.it07.
>
> **Why Q1 does not stop it:** the signature is genuine. The expected workflow really did sign that digest. A signature binds a signer to a digest; it does not say the signer's *inputs* were trustworthy. A provenance statement naming this builder would be equally genuine, so check which source and build inputs it records and whether anything enforces them.
>
> **Why the B2 restriction is not enough:** the build job is correctly powerless. Its output is what travels.
>
> **Effort:** one earlier accepted contribution (T1) and waiting for a pod replacement. Neither needs a stolen secret. Damage is the whole account, so this ranks high.

### Boundary Conditions & Failure Modes

**1. Platform behavior is part of the evidence, and it changes.** For GitHub-hosted workflows as of December 2026:

- Public repositories now have `pull_request_target` blocked unless a policy permits it, which is why the worked example needed S1. [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- The checkout action gained a refusal to fetch fork code in `pull_request_target` and `workflow_run` jobs in mid-2026, including older major versions. That is why W14 matters. [superci](https://superci.dev/blog/actions-checkout-v7)
- Triggers such as `issue_comment` fall outside that checkout guard. Downloading an artifact, as in F2, is not a checkout either. [wiz](https://www.wiz.io/blog/github-actions-security-pwn-request-reckoning)
- Low-trust triggers that run in the default branch's context now get read-only cache access by default. Do not draw a cache-poisoning edge without checking this and any override. [github](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/)
- Newer repositories (created after July 15, 2026) put owner and repository ID numbers into the subject claim. Match the real subject string, not the one you expect. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)

Other pipeline systems and self-managed versions may differ. Check the version in front of you.

**2. Absent lines need care.** "No `USER`" or "no `enforce` label" is evidence only if nothing else supplies the control. Cite the block where the line would be, and state what default you relied on.

**3. Some edges have no configuration line.** A kernel flaw could turn an ordinary shared-kernel container into node access. The graph built from files cannot show it, so "no drawn edge" never means "isolated like a virtual machine".

**4. Conditions and ceilings remove edges.** An explicit deny, a guardrail, a permission boundary, or a condition key can make an arrow false. Without S7, E7 and E8 would be assumptions.

**5. Graphs loop and grow.** Use worklist search: take one reached node, add what it can newly reach, and never revisit a node already processed.

### Exit Check (Unassisted Problem & Transfer)

**Unassisted problem bundle**

```yaml
# triage workflow
X1  on: {issue_comment: {types: [created]}}
X2  permissions: {contents: read}
X3  # job runs-on: [self-hosted, build-1]
X4  - run: echo "Comment: ${{ github.event.comment.body }}"

# release workflow
Y1  on: {push: {branches: [main]}}
Y2  permissions: {contents: read, id-token: write}
Y3  # job runs-on: [self-hosted, build-1]
Y4  - run: ./release.sh
```

```text
Z1  Role release trusts token subject exactly "repo:acme/tool:ref:refs/heads/main"
Z2  Role release: Allow functions:UpdateCode on function/reporter
Z3  Function reporter runs hourly as role/reporter-role
Z4  reporter-role: Allow identity:AttachPolicy on role/reporter-role
U1  Repository is public
U2  build-1 is a persistent machine
U3  The runner's job user can use the host's runtime control socket
U4  No guardrail or deny applies; token audience checks are satisfied by release.sh's normal exchange
```

> [!question] Unassisted Problem  
> Trace the most damaging path from an outsider to its end. Cite lines for every edge, mark the layer-crossing edges, and rank this path against stopping at control of `build-1`.

> [!check]- Answer & Why
>
| Edge | Evidence | Gain |
| --- | --- | --- |
| 1 | Anyone can comment (U1, X1); comment text is substituted before the shell runs (X4) | Commands on `build-1` |
| 2 | Job user can use the runtime socket (U3) | Root on `build-1` |
| 3 | Machine persists and later runs the release job (U2, Y1–Y3) | That job's token request ability |
| 4 | Role accepts the release subject (Z1, U4) | Role `release` |
| 5 | Role may replace code that runs as another role (Z2, Z3) | Code running as `reporter-role` |
| 6 | That role may attach policies to itself (Z4, U4) | Cloud administrator |
>
> **Layer-crossing:** edge 1 (outside text into a machine's shell) and edge 4 (machine into cloud). Edge 3 crosses trust levels through the shared machine. Edge 5 is a *can-control* edge inside the cloud.
>
> **Why the exact subject at Z1 does not help:** the token is requested by the genuine release job. The attacker controls the machine underneath it.
>
> **Why no `PassRole` is needed:** the function already has its role. Replacing its code is enough.
>
> **Ranking:** the administrator path ranks above stopping at the machine. It needs one extra event, a push to `main`, which is routine, and the hourly schedule runs the replaced code.

**Transfer case: a setup you have not seen.** A **controller** here is a program in the cluster that keeps applying files from a repository.

```text
G1  An update bot opens a PR for each new package version and auto-merges when tests pass
G2  main requires one review; the update bot and the pipeline token are exempt
G3  Release job on push to main has permissions contents: write
G4  That job runs npm ci with a hash-locked file; install scripts are enabled
H1  A controller applies every manifest under deploy/ on main
H2  The controller's service account is bound cluster-wide to the cluster administrator role
H3  No pod level is enforced
```

A colleague says: "We have no wildcards, a hash lockfile, and a clean base-image scan. No outsider can fork us, because the repository is private."

> [!question] Transfer  
> Starting from someone who has taken over one upstream package's publishing account, can you reach node root? Trace it, and test each of the colleague's reassurances.

> [!check]- Answer & Why
>
| Edge | Evidence | Gain |
| --- | --- | --- |
| 1 | A new version triggers a bot PR that merges with no human (G1, G2), assuming tests still pass | Attacker's package version on `main` |
| 2 | The release job installs it and runs its script (G3, G4) | Code with repository write access |
| 3 | The pipeline token may push straight to `main` (G2, G3) | Control of files in `deploy/` |
| 4 | The controller applies them with cluster-wide rights (H1, H2) | Cluster administrator |
| 5 | Nothing refuses a privileged pod (H3) | Node root |
>
> **The reassurances:**
>
> - **No wildcards:** H2 is one named binding, and it grants everything this path needs.
> - **Hash lockfile:** hashes prove you received the version recorded in the file. The bot recorded the malicious one.
> - **Base-image scan:** the payload arrives through a dependency at build time. A newly published payload need not have any vulnerability identifier.
> - **Private repository:** this path starts upstream and never needs a fork.
>
> **The new idea to translate:** the repository is a **channel** into the cluster. Edge 4 is a layer-crossing edge even though no pipeline job ever calls the cluster API. Edge 1 is conditional: it needs a bot run and passing tests, so record that as effort, not as protection.

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| A job that runs outside code | What can the whole job request or write? |
| A token subject or role name | Where is the matching half in the other file? |
| A role or pod you now control | What can it become, control, or publish? |
| A shared tag, artifact, cache, machine, or branch | Who writes it, and who trusts it? |
| A missing line | What default applies, and did I confirm it? |

**Invariants**

- Every edge has precondition, action, gain, and cited evidence. Unproven edges are marked as assumed.
- A non-reachability claim ("no path from a fork PR to administrator") covers **all** routes in the graph, so it needs a probe that can fail on each step you rely on.
- Rank by damage, then effort. Step count is not effort.

**Error traps**

- "Each finding is low, so the chain is low." Static settings hold together.
- "Pipeline, cluster, and cloud are separate reviews." The worst steps live between their files.
- "Separate namespaces mean a separate machine." The kernel is shared.
- "No wildcards means no escalation." Named permissions chain.
- "The image was scanned and signed, so the build is safe." Neither proves the inputs were trustworthy.
