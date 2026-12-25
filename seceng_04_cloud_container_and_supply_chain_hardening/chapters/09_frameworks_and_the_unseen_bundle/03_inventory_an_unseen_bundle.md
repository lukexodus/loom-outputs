## Inventory an Unseen Bundle

### Advance Organizer

**Goal.** You receive a *bundle* (all the files that build, deploy and grant rights to a service). Before judging anything, you list four things:

- **Entry points**, where outside input gets in
- **Identities**, the names that systems grant rights to
- **Credentials**, the things that let their holder act as an identity
- **Targets**, the things worth reaching

This includes files written in syntax you have never seen.

**Prerequisites, one line each**

| From | What you bring |
| --- | --- |
| Harden a Workload | Read a container's user, capabilities, system-call filter, mounts and namespaces. |
| Cut Paths | An IAM (identity and access management) identity can become or control another; state what must never be reachable. |
| Harden a Workflow | Triggers, permissions and contributor-controlled code decide what a CI (continuous integration) job can do. |
| Verify at Deploy | Signatures and provenance (a signed record of how something was built) link a commit to a running pod. |
| Attack Paths and Invariants | A path is a chain of preconditions; an invariant needs a probe that can fail. |
| Authorization Requests | Every request has a principal, action, resource and context. |

**When to use this.** Use it as the first pass on any system you did not build. It produces the raw material for attack paths. It does not yet join them across layers or rewrite configurations.

---

> [!question] Entry Prediction  
> Three reviewers each read one file from the same service.
>
> - **Reviewer A** (IAM policy): "Every resource is named exactly. No `*` anywhere. Pass."
> - **Reviewer B** (pod manifest): "One added capability, no privileged flag, no host folders. Minor."
> - **Reviewer C** (CI workflow): "Temporary cloud login, read-only repository contents. Pass."
>
> For each reviewer, name one thing their file cannot tell them.

> [!check]- Answer & Why
>
> - **A** cannot see what runs on the named resource. An exact name can point to a function that runs under a far stronger role. Removing wildcards narrows *which* objects you touch, not *what touching them gets you*.
> - **B** cannot see who can change the image the pod runs, or what rights the pod's service account is granted elsewhere.
> - **C** cannot see what the cloud role is allowed to do, or who else consumes what the job publishes.
>
> **Why it matters:** the files are linked by plain strings (names, tags, subject strings). Reviewing each file alone drops exactly those links.

---

### Conceptual Why + Worked Example

#### Why list before judging

An attack path starts at an entry point. It moves by picking up credentials that turn into identities, and it ends at a target. An item missing from your list cannot appear in any path you find later.

Three ideas carry this unit:

| Idea | Meaning | Test question |
| --- | --- | --- |
| **Identity and credential inventory** | A list of every identity, how it is proved, and where that proof sits | "Who can act here, and what would I need to hold to be them?" |
| **Cross-file trust reference** | A string in one place that makes something believe or use something defined elsewhere | "Who controls the thing this string names?" |
| **Translating a dialect into reference terms** | Restating unfamiliar syntax as questions you already know | "What does this line change about a process or a request?" |

A *dialect* here means one tool's way of writing configuration. Syntax differs between tools, but the things to ask about largely stay the same: processes, kernels, files, networks and authorization requests.

#### The translation sheet

| Reference question | Kubernetes PodSpec | Compose file (containers on one machine) |
| --- | --- | --- |
| Which user ID runs? | `runAsUser` | `user` |
| Which capabilities? | `capabilities` | `cap_add`, `cap_drop` |
| Can privileges grow? | `allowPrivilegeEscalation` | `security_opt: no-new-privileges` |
| Which system calls? | `seccompProfile` | `security_opt: seccomp=…` |
| Which host files? | `hostPath` volumes | `volumes` with a host path |
| Which namespaces are shared with the host? | `hostPID`, `hostNetwork`, `hostIPC` | `pid: host`, `network_mode: host`, `ipc: host` |

Translate **defaults** as well as keywords. With no seccomp line, Docker normally applies its default filter. Kubernetes runs the container unfiltered unless the node is configured otherwise.

#### The bundle: a ticket service

**File 1: `Containerfile`**

```dockerfile
FROM registry.example/base/python:3.13
COPY . /app
RUN pip install -r /app/requirements.txt
CMD ["python", "/app/server.py"]
```

**File 2: `deploy.yaml`.** A `Service` of type `LoadBalancer` gives pods an address reachable from outside the cluster. An *annotation* is a free-form note on an object that other software may act on.

```yaml
kind: ServiceAccount
metadata:
  name: tickets
  namespace: support
  annotations: {cloud.example/role: tickets-runtime}   # placeholder key
---
kind: Deployment
metadata: {name: tickets, namespace: support}
spec:
  selector: {matchLabels: {app: tickets}}
  template:
    metadata: {labels: {app: tickets}}
    spec:
      serviceAccountName: tickets
      containers:
      - name: web
        image: registry.example/support/tickets:latest
        securityContext:
          capabilities: {add: ["SYS_PTRACE"]}
---
kind: Service
metadata: {name: tickets, namespace: support}
spec:
  type: LoadBalancer
  selector: {app: tickets}
  ports: [{port: 443, targetPort: 8080}]
---
kind: RoleBinding
metadata: {name: tickets-read, namespace: support}
subjects: [{kind: ServiceAccount, name: tickets, namespace: support}]
roleRef: {kind: ClusterRole, name: view-secrets, apiGroup: rbac.authorization.k8s.io}
---
kind: ClusterRole
metadata: {name: view-secrets}
rules:
- {apiGroups: [""], resources: ["secrets"], verbs: ["get", "list"]}
```

**File 3: `iam.json`.** This uses Amazon Web Services (AWS) style, condensed so that trust and permissions sit together. An *ARN* is the full unique name of a cloud resource. A *function* is code the cloud runs on demand under its own role. *OIDC* (OpenID Connect) is a standard for signed identity tokens.

```json
[
 {"role": "tickets-runtime",
  "trust": {"Principal": {"Federated": "CLUSTER_ISSUER"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {"StringEquals": {
      "CLUSTER_ISSUER:sub": "system:serviceaccount:support:tickets"}}},
  "allow": [{"Action": "lambda:UpdateFunctionCode",
    "Resource": "arn:aws:lambda:eu-west-1:111122223333:function:nightly-export"}]},
 {"role": "tickets-release",
  "trust": {"Principal": {"Federated": "token.actions.githubusercontent.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {"StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub":
        "repo:acme@123456/tickets@456789:ref:refs/heads/main"}}},
  "allow": [{"Action": "eks:DescribeCluster",
    "Resource": "arn:aws:eks:eu-west-1:111122223333:cluster/support"}]}
]
```

The `@123456` digits are not noise. GitHub repositories created after July 15, 2026 put permanent owner and repository ID numbers into the token's subject. [blog.github.com](https://blog.github.com/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/)

**File 4: `.github/workflows/release.yml`**

```yaml
on:
  push: {branches: [main]}
  pull_request_target:
permissions: {contents: read, id-token: write}
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v7
      with:
        ref: ${{ github.event.pull_request.head.sha || github.sha }}
        allow-unsafe-pr-checkout: true
    - uses: some-org/cloud-login@v2
      with: {role: "arn:aws:iam::111122223333:role/tickets-release"}
    - env: {REG_TOKEN: "${{ secrets.REGISTRY_TOKEN }}"}
      run: echo "$REG_TOKEN" | docker login registry.example -u ci --password-stdin
    - run: docker build -t registry.example/support/tickets:latest .
    - run: docker push registry.example/support/tickets:latest
```

**File 5: `worker.compose.yaml`** (a background indexer on a separate machine)

```yaml
services:
  indexer:
    image: registry.example/support/tickets:latest
    command: ["python", "/app/index.py"]
    volumes: ["/var/run/docker.sock:/var/run/docker.sock"]
    environment: {DB_PASSWORD: "${DB_PASSWORD}"}
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
```

#### Step 1: List entry points

Ask: *whose bytes does this system process or execute?*

| ID | Entry point | Evidence |
| --- | --- | --- |
| E1 | Network requests, port 443 to 8080 in `web` | `Service` |
| E2 | A pull request, including from a fork: its `Containerfile` and files get built | `pull_request_target` plus head checkout |
| E3 | A push to `main` | `push` trigger |
| E4 | Other people's code: base image, Python packages, two actions named by movable tags | Files 1 and 4 |

**Why E4 is an entry point:** this code executes inside your build or your service without ever connecting over the network. A scan of the base image for known CVEs (catalogued vulnerabilities) covers only part of E4. It says nothing about E2, about package install-time scripts, or about an action whose tag is moved.

**Why E2 needs a note:** two recent protections touch it. `actions/checkout` v7 refuses by default to fetch fork code under `pull_request_target`, but this file switches that refusal off. Since December 2, 2026, GitHub also blocks this trigger by default in public repositories unless an event policy allows it. The bundle shows neither the repository's visibility nor its policy. Record E2 and mark it "depends on an outside setting". [computingforgeeks](https://computingforgeeks.com/github-actions-pull-request-target-blocked/)[blog.github.com](https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)

#### Step 2: Gather kernel evidence for the running identity

File 1 has no `USER` line, so the user is inherited from a base image you do not have. The row says **UNKNOWN** until evidence arrives. From a throwaway test deployment:

```console
# inside the web container
$ grep -E '^(Uid|CapEff|CapBnd|NoNewPrivs|Seccomp):' /proc/1/status
Uid:        0  0  0  0
CapEff:     00000000a80c25fb
CapBnd:     00000000a80c25fb
NoNewPrivs: 0
Seccomp:    0
$ readlink /proc/1/ns/pid /proc/1/ns/user
pid:[4026532611]
user:[4026531837]

# same readlink on the node, for process 1
pid:[4026531836]
user:[4026531837]
```

| Observation | Meaning |
| --- | --- |
| `Uid: 0` and identical `user` links | Container root is UID 0 in the node's own user namespace. |
| Fifth hex digit from the right is `c` (binary 1100) | Bits 18 and 19 are set. Bit 19 is `SYS_PTRACE`. |
| Different `pid` links | Tracing is limited to processes visible in this PID namespace. |
| `Seccomp: 0`, `NoNewPrivs: 0` | No system-call filter, and set-user-ID programs can still raise privileges. |

**Why the node stays a target:** a separate PID view is not a separate kernel. This process calls the same kernel as its neighbors, so a kernel flaw reachable through its system calls crosses the boundary. A container does not give virtual-machine-grade isolation.

#### Step 3: List identities and credentials, including silent ones

Silence in a file is still a setting. Ask what each component receives **by default**.

| Identity | Credential, and where it sits | Written or silent? |
| --- | --- | --- |
| `web` process, UID 0 | Holding code execution in the container | UID silent; confirmed by probe |
| ServiceAccount `support/tickets` | Token file inside the pod | **Silent**: automount is on by default |
| Cloud role `tickets-runtime` | Temporary session obtained with the pod's identity token | Written |
| Node instance role | Metadata endpoint, if reachable from the pod | **In no file.** No network policy blocks it. |
| Cloud role `tickets-release` | Job's ability to request an OIDC token, then a session in the runner | Written |
| Automatic repository token | Held by the job, limited by `permissions` | Written limit, silent issue |
| Registry user `ci` | `REGISTRY_TOKEN`, a stored secret with no visible expiry | Written |
| Worker process | Access to the runtime socket; `DB_PASSWORD` in its environment | Written |

**The worker row is the dialect test.** `cap_drop: ALL` and `no-new-privileges` translate to real restrictions. But the `volumes` line translates to *runtime control socket*. Whoever controls that process can ask the runtime to start a privileged container. Compose syntax changes nothing about that.

#### Step 4: List targets

| ID | Target | Why it matters |
| --- | --- | --- |
| T1 | Secrets in cluster namespace `support` | `get` and `list` return their contents |
| T2 | Whatever role `nightly-export` runs as | Replacing its code means acting as that role |
| T3 | The tag `tickets:latest` | Decides what code runs |
| T4 | The cluster node and the worker machine | Host control |
| T5 | The database behind `DB_PASSWORD` | Data |

**Why T2 survives "no wildcards":** `UpdateFunctionCode` on one exact ARN is still a can-become edge (holding one identity lets you obtain another's powers). The function's role is outside the bundle, so write **UNKNOWN**, never "harmless".

#### Step 5: Resolve every cross-file reference

For each name, record who holds the string, what it names and **who can change the named thing**. Arrows below start where the string is written. They are references, not proven attacks.

```mermaid
flowchart LR
  W["release.yml job"] -->|"role ARN"| RR["role tickets-release"]
  RR -->|"trust: subject string"| W
  W -->|"pushes"| IMG[("tag tickets:latest")]
  P["deploy.yaml pod"] -->|"image"| IMG
  C["compose indexer"] -->|"image"| IMG
  P -->|"serviceAccountName"| SA["ServiceAccount tickets"]
  SA -->|"role annotation"| RT["role tickets-runtime"]
  RT -->|"trust: subject string"| SA
  B["RoleBinding"] -->|"subject"| SA
  B -->|"roleRef"| CR["ClusterRole view-secrets"]
  RT -->|"function ARN"| FN["nightly-export"]
  FN -.->|"runs as"| U["UNKNOWN role"]
```

Two findings appear only across files:

1. **One tag, three consumers.** The workflow writes `tickets:latest`; the pod and worker read it. Through E2, contributor code can be published under the name that production pulls at its next start. No signature or digest check intervenes.
2. **A trust pin is not a workflow review.** `tickets-release` pins `main`, yet `pull_request_target` runs on the default branch. One 2026 write-up reports that GitHub does not document which subject this trigger emits. **[Unverified]** Do not assume the pin excludes it. Decode the claims in a test run, without printing the raw token. [dzhuneyt](https://dzhuneyt.com/post/what-oidc-in-github-actions-doesnt-protect-you-from)

#### Step 6: Close with an unknowns list and a completeness check

**Unknowns:** base image contents; package list and hashes; repository visibility and event policy; branch protection; registry push rights; `nightly-export`'s role; what `tickets-release` may do inside the cluster; organization guardrails; source of `DB_PASSWORD`.

**Invariant:** every name in every file is either matched to a definition or written on the unknowns list.

**Probe that can fail:** pick each role, account, image, function and secret name in turn and find its row. A name without a row fails the check.

#### What this is in framework terms

*Zero trust* asks you to verify every request explicitly and to treat identity, not network position, as the boundary. Each cross-file reference is a place where something is believed, so ask what verifies it. *Supply-chain integrity frameworks* such as SLSA (Supply-chain Levels for Software Artifacts) ask how an artifact's origin is proven. This bundle produces no provenance. Even a high build level would not make a contributor's code safe if your own workflow chooses to build and publish it.

---

### Faded Example

A new team uses a different CI tool (GitLab-style) and a different cloud (Google-style). The first rows are done. Fill blanks ① to ⑥.

```yaml
# .gitlab-ci.yml
deploy:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  image: registry.example/tools/cloud-cli:latest
  id_tokens:
    CLOUD_TOKEN: {aud: "https://cloud.example/deploy"}
  tags: [shared-shell]          # selects which runner machines may take the job
  script:
    - ./scripts/deploy.sh "$CI_MERGE_REQUEST_TITLE"
```

```yaml
# bindings.yaml (condensed): "members" receive "role" on "resource"
- resource: serviceAccount:deployer
  role: roles/iam.workloadIdentityUser
  members: ["principalSet://…/attribute.project_path/acme/billing"]
- resource: project:billing-prod
  role: roles/run.developer          # deploy and update hosted services
  members: ["serviceAccount:deployer"]
- resource: serviceAccount:invoice-runner
  role: roles/iam.serviceAccountUser # attach this account to services
  members: ["serviceAccount:deployer"]
```

| Line | Reference term |
| --- | --- |
| `rules` | Event trigger: merge requests (pull requests) and `main` |
| `id_tokens` | Permission to get a signed token with a set audience |
| `image` | ① |
| First binding | ② |
| Second binding | Identity-attached permission to replace running code |
| Third binding | ③ |

> [!question] Fill the blanks
>
> - ①, ②, ③: translate the three lines.
> - ④: Which entry point lets a branch author run code in this job? Is the quoted title the problem?
> - ⑤: What is wrong with, or missing from, the trust on `deployer`?
> - ⑥: Name the far target and two unknowns.

> [!check]- Answer & Why  
> **① Third-party code under a mutable tag.** It is the environment the job runs in, so whoever can move the tag can read the job's token.
>
> **② Role trust policy.** It says who may become `deployer`. Here the word "role" names a bundle of permissions, while the service account is the identity. In AWS, "role" names an identity. Same word, different thing.
>
> **③ Passing a role to a service.** `deployer` may launch compute that runs as `invoice-runner`.
>
> **④** `./scripts/deploy.sh` comes from the commit being built, so in a merge request pipeline its author writes that script. The quoted title arrives as one argument and is not expanded as shell code by this line. The script could still misuse it. **Why:** quoting protects the line you can see, not the file it calls.
>
> **⑤** The member matches the whole project, with no branch or environment binding. A merge request pipeline within the project therefore appears to qualify. An attribute condition on the identity provider could narrow this, but it is not in the bundle.
>
> **⑥** The target is whatever `invoice-runner` can access, reached by updating a service to run new code as it. Unknowns include: that account's permissions; whether fork merge requests run with this project's identity; provider conditions; whether the `shared-shell` runner keeps files between jobs; what protects `main`.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Response |
| --- | --- | --- |
| Files differ from the live system | Someone changed a setting by hand | Label findings "as declared"; query actual permissions where you have access |
| Controls live outside the bundle | Guardrails, permission boundaries, event policies or admission rules may block a request | List them as unknown. Do not assume they exist or are absent. |
| Defaults change | An action or platform upgrade alters behavior with no change to your lines | Record versions and the date you checked |
| False friends | "Role", "namespace" and "tag" mean different things in different places | Translate by effect, never by spelling |
| Templates and variables | The real value appears only after rendering | Inventory the rendered output, or mark unknown |
| A keyword you cannot map | Guessing turns ignorance into a "pass" | Read that tool's documentation; until then, mark unknown and assume it may grant access |

A row in your inventory is **not** proof of an exploit. It is a place a path may use. Testing and joining preconditions comes afterwards.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A colleague says: "The base image scan shows zero CVEs and the cluster checks signatures, so the supply chain is covered."
>
> Produce the entry points, identities, credentials, targets, cross-file references and unknowns. Then answer the colleague.
>
> 
>
```yaml
# ci.yml
on:
  push: {branches: [main]}
  issue_comment: {types: [created]}
permissions: {contents: read, id-token: write, packages: write}
jobs:
  ship:
    runs-on: [self-hosted, linux]
    steps:
    - uses: actions/checkout@3f9c2a7b5e1d4c8a9b0f6e2d7c1a5b4e8d9f0a12
    - run: echo "Note: ${{ github.event.comment.body }}"
    - run: ./build.sh && ./push.sh   # pushes registry.example/analytics/reports:stable
    - run: ./sign.sh                 # keyless signature on the pushed digest
---
# admission.yaml
verifyImages:
- match: "registry.example/analytics/*"
  signer:
    issuer: https://token.actions.githubusercontent.com
    identity: https://github.com/acme/reports/.github/workflows/ci.yml@refs/heads/main
  onFailure: Audit
---
# pod.yaml
kind: Pod
metadata: {name: reports, namespace: analytics}
spec:
  automountServiceAccountToken: false
  containers:
  - name: app
    image: registry.example/analytics/reports:stable
    securityContext:
      runAsNonRoot: true
      runAsUser: 10001
      allowPrivilegeEscalation: false
      capabilities: {drop: ["ALL"]}
    volumeMounts: [{name: logs, mountPath: /hostlogs}]
  volumes:
  - name: logs
    hostPath: {path: /var/log}
```

> [!check]- Answer & Why  
> **Entry points**
>
> - Issue and pull request comments. The comment text is substituted into the script *before* the shell runs, so a crafted comment becomes commands.
> - Pushes to `main`.
> - Code that `build.sh` downloads.
> - Requests to the app: **unknown**, since no listening port or exposure is declared.
>
> **Identities and credentials**
>
| Identity | Credential |
| --- | --- |
| Workflow identity used for signing | Ability to request an OIDC token (`id-token: write`) |
| Automatic repository token | Can publish packages (`packages: write`) |
| Self-hosted runner's machine account | Whatever files and keys sit on that machine |
| Registry publisher | Not shown; `push.sh` gets it from somewhere |
| App process, UID 10001 | Code execution in the container |
| Node instance role | Metadata endpoint, unless blocked; no policy is shown |
>
> No service account token is mounted, so do not list one as present in the pod. That does not remove the node role.
>
> **Targets:** the signing identity, the `reports:stable` tag, the runner machine, the node's `/var/log` (a writable host path, since `readOnly` is absent; file permissions still limit what UID 10001 can write), and the node kernel. No seccomp profile is declared.
>
> **Cross-file references**
>
> - The image name links `push.sh`'s output to the pod.
> - The signer `identity` links admission to `ci.yml`. It identifies the workflow and branch, not an innocent run. A comment-triggered run uses the default branch, so injected commands can publish an image and have it signed under the expected identity.
> - `onFailure: Audit` records a failed check but does not reject it. Verification is not fail-closed.
>
> **Unknowns:** repository visibility and who may comment; contents of the three scripts; whether the runner is persistent; registry credentials and push rights; base image; network policies; node seccomp default; branch protection.
>
> **To the colleague:** a CVE scan looks for known flaws in listed components. It does not detect injected build commands. A signature shows which identity signed a digest, not that the build was honest. Here the check does not even block.

> [!question] Transfer: a syntax you have never seen  
> "Kiln" is an invented platform. Translate each line, state how confident you can be, and list what you must look up.
>
> 
>
```text
job "thumbnailer" {
  run_as        = "root"
  isolation     = "process"        # other option: "microvm"
  kernel_perms  = ["NET_ADMIN"]
  mount "/run/kiln/agent.sock" "/agent.sock"
  cloud_role    = "media-writer"
  listen        = 9000 public
  artifact      = "builds/thumbnailer:current"
}
grant media-writer: function.replace_code on fn/report-mailer
```

> [!check]- Answer & Why
>
| Line | Reference translation | Confidence and open question |
| --- | --- | --- |
| `run_as` | UID 0 | Is there a user namespace mapping it to an unprivileged host ID? |
| `isolation="process"` | Probably a shared kernel, like a container **[Inference]** | Confirm. `microvm` would suggest a separate guest kernel, which still leaves network and cloud rights in place. |
| `kernel_perms` | `NET_ADMIN` capability | Over which network namespace, the job's or the host's? |
| `mount …agent.sock` | Possibly a runtime control socket | What can the agent be asked to do? Treat as host control until documented otherwise. |
| `cloud_role` | Per-workload cloud identity mapping | Where is the trust side, and how does the credential reach the job? |
| `listen … public` | Entry point | What authentication applies? |
| `artifact` | Image name, apparently a mutable tag **[Inference]** | Who can write `builds/`? Is anything verified? |
| `grant` | Replacing code that runs as another identity | What is `report-mailer`'s role? |
>
> **Silent items:** system-call filter default, privilege-growth setting, host mounts by default, outbound network and metadata access.
>
> **Why this works:** none of the answers depends on knowing Kiln. Each line is turned into a question about a process, kernel, file, network or request. Exact names in the `grant` line, with no wildcard, still lead to another identity.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A name, tag, ARN or subject string | Ask who defines it and who can change it |
| A missing setting | Look up the default before writing "none" |
| An unfamiliar keyword | Ask what it changes about a process or request |
| Permission to update, launch or attach compute | Record the identity that compute runs as |
| A trust rule naming a workflow or branch | List **every trigger** that can run under that name |

**Invariants**

- Every name is resolved or listed as unknown.
- Every identity has a row showing how it is proved.
- Every "unknown" stays open until evidence closes it.

**Error traps**

- *"Each file passed, so the bundle passes."* The links between files were never reviewed.
- *"New syntax, new security model."* Translate by effect.
- *"It's in a container."* The kernel is still shared.
- *"No wildcards."* Exact grants can still chain.
- *"The base image scanned clean."* Triggers, build steps, actions and publishing rights remain.
