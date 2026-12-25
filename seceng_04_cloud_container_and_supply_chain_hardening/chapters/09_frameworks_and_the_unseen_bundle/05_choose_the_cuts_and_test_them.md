## Choose the Cuts and Test Them

### Advance Organizer

**Where you are:** Chapter 9 of 10, unit 78 of 80. You can trace attack paths and join them across files into one graph. This unit decides **what to change** and **how you know the change holds**.

**Refreshers:**

- **Zero trust** (ch09.it01) means checking every request explicitly, assuming something is already compromised, and limiting how far that compromise can spread.
- **Chaining across layers** (ch09.it04) means that what an attacker gains in one file, such as a CI workflow, can satisfy a precondition in another, such as an IAM policy.

**Spiral links:** In *Tracing a Breakout Path* (ch03.it01) you wrote chains as precondition, action, gain. In *Cut Paths and State the Invariant* (ch06.it08) you broke a path and stated what must stay true. Now several paths overlap, and you must choose among many possible changes.

**Words for this unit:** a **cut** is a change that removes one link from a path. A **cut set** is a group of cuts chosen together. A **regression** is a later change that brings a fixed weakness back.

> [!question] Entry Prediction  
> A CI build job may request a cloud identity token. The job runs code from outside pull requests with the main repository's authority, and it also installs third-party packages. A teammate changes only the trigger, so outside pull requests no longer get that authority.
>
> Is every pipeline route to the cloud role now closed? Name your reason before opening the answer.

> [!check]- Answer & Why  
> No. The trigger change removes one **entrance**. Third-party install scripts still run during builds on the main branch, inside a job that can still request the token. Both routes pass through the same later link: "this job can obtain a cloud identity." Cutting there closes both.

---

### Concrete-to-Abstract Model

#### The bundle

A `report-worker` service processes uploaded files. Its database, `reports-db`, holds current customer records. A storage bucket holds monthly record exports.

**File 1: the pod manifest, and what the running container reports**

```yaml
apiVersion: v1
kind: Pod
metadata: { name: report-worker, namespace: reports, labels: { app: report-worker } }
spec:
  hostPID: true
  containers:
    - name: worker
      image: registry.example/reports:latest
      securityContext:
        privileged: true
```

```text
$ kubectl exec -n reports report-worker -- sh -c \
    'id -u; grep -E "^(CapEff|NoNewPrivs|Seccomp):" /proc/self/status; readlink /proc/self/ns/pid'
0
CapEff:     000001ffffffffff
NoNewPrivs: 0
Seccomp:    0
pid:[4026531836]
```

The output shows root, every capability bit set, no system-call filter (`0`), and the same PID namespace as the node. From here, `nsenter -t 1 -m -u -i -n -p sh` gives a shell in the node's namespaces.

**File 2: IAM policies** (resource names shortened; the dialect is illustrative)

```json
{
  "ci-deploy permissions": [
    { "Effect": "Allow", "Action": "iam:PassRole", "Resource": "role/report-export" },
    { "Effect": "Allow", "Action": "jobs:Create",  "Resource": "queue/reports" }
  ],
  "ci-deploy trust": {
    "Effect": "Allow",
    "Principal": { "Federated": "ci-issuer.example" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": { "ci-issuer.example:aud": "cloud.example" },
      "StringLike":   { "ci-issuer.example:sub": "repo:acme/reports:*" }
    }
  },
  "report-export permissions": [
    { "Effect": "Allow", "Action": "storage:GetObject", "Resource": "customer-records/monthly" }
  ],
  "node role permissions": [
    { "Effect": "Allow", "Action": "storage:GetObject", "Resource": "customer-records/monthly" }
  ]
}
```

**File 3: the CI workflow**

```yaml
on:
  pull_request_target:          # runs with base-repository authority
  push: { branches: [main] }
permissions:
  contents: read
  id-token: write               # job may request a signed identity token
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - if: github.event_name == 'pull_request_target'
        env: { PR: "${{ github.event.pull_request.number }}" }
        run: git fetch origin "pull/$PR/head" && git checkout FETCH_HEAD
      - run: npm ci && npm run build     # runs contributor and dependency code
      - run: ./release.sh                # trades the token for role ci-deploy
```

#### The graph

```mermaid
flowchart LR
  F["Fork pull request"] -->|"a: runs with base authority"| J["Build job with token permission"]
  D["Poisoned dependency"] -->|"b: install script runs"| J
  J -->|"c: trust policy accepts token"| CI["Role ci-deploy"]
  CI -->|"d: pass role and launch job"| EX["Role report-export"]
  EX -->|"read grant"| R[("Customer records")]
  A["Bug in report-worker"] --> P["Worker container"]
  P -->|"f: privileged and host PID"| N["Root on node"]
  N -->|"g: node credentials"| NR["Node role"]
  P -->|"e: metadata endpoint open"| NR
  NR -->|"h: read grant"| R
```

There are two high-value targets, **customer records** and **root on the node**, and five traced paths:

| Path | Links | Ends at |
| --- | --- | --- |
| P1: fork pull request | a, c, d | Records |
| P2: poisoned dependency | b, c, d | Records |
| P3: app bug, breakout | f | Node root |
| P4: breakout, then node role | f, g, h | Records |
| P5: app bug, metadata | e, h | Records |

#### The rule the bundle teaches

Let $P$ be the traced paths, each a set of links, and $S$ the links you cut.

$$
\forall p \in P:\quad p \cap S \neq \varnothing
$$

In words, **every path loses at least one link**. Three ideas complete the rule:

1. **Small cut set covering all paths:** choose few changes that together break every path. Shared links are valuable because one change breaks several paths.
2. **Second barrier on severe paths:** on the worst paths, add another control, enforced by a different mechanism, that still blocks the path if the first is undone.
3. **Invariant-to-probe traceability:** you can follow each path to a change, to the statement that must stay true, to a test that fails when it stops being true.

A cut set covers only the paths you listed. A newly found path gets a new row and a new check.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked step 1: Build a coverage table

List candidate changes, then mark which paths each one breaks.

| Candidate change | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| C1: stop fork code running with base authority (a) | ✔ |  |  |  |  |
| C2: take token permission off the build job (c) | ✔ | ✔ |  |  |  |
| C3: remove `privileged` and `hostPID` (f) |  |  | ✔ | ✔ |  |
| C4: remove the node role's records grant (h) |  |  |  | ✔ | ✔ |
| C5: block pod traffic to the metadata endpoint (e) |  |  |  |  | ✔ |
| C6: remove `PassRole` from `ci-deploy` (d) | ✔ | ✔ |  |  |  |

**Choose, with reasons:**

1. **C3 is forced**, because it is the only candidate that breaks P3.
2. **C2 comes next.** It breaks both remaining pipeline paths. C6 would too, but the release step's required calls include passing that role.
3. **C4 finishes.** C4 and C5 both break P5. C4 also adds protection on P4, and it applies however someone obtains the node role's credentials from this cluster.

The result is $S = \{C2, C3, C4\}$. Three changes cover five paths. To check that none is spare, delete each one in turn: some path reopens every time.

#### Worked step 2: Add second barriers where it hurts most

Rank by effort and damage.

| Path | Why it is severe | First cut | Second barrier |
| --- | --- | --- | --- |
| P1 | An outsider needs only a pull request | C2, in the workflow | Exact subject match, in the cloud trust policy |
| P5 | One request after an app bug | C4, in IAM | C5, a network policy |
| P3 | Controls the whole node | C3, in the manifest | Restricted-level admission, at the cluster API |

The trust policy barrier also protects P2. P4 already has two cuts, C3 and C4.

**Why the subject must name an environment:** in this dialect, a `pull_request_target` run is attached to `main`, so its subject reads `...:ref:refs/heads/main`. Matching that exact string would still admit P1. Only the release job will declare the `production` environment, which must be protected in repository settings: main branch only, with a reviewer. Real providers format subjects differently, so read the provider's format before writing the match.

#### Worked step 3: Write the changes

**Workflow (C2, plus C1 as cheap extra tidying):**

```yaml
on:
  pull_request:                  # fork code runs without base authority
  push: { branches: [main] }
permissions:
  contents: read                 # no id-token here
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - name: probe-no-cloud-token
        run: test -z "${ACTIONS_ID_TOKEN_REQUEST_URL:-}"
      - run: npm ci && npm run build
      - uses: actions/upload-artifact@<full-commit-hash>
        with: { name: app, path: dist/ }
  release:
    needs: build
    if: github.event_name == 'push'
    environment: production
    permissions: { contents: read, id-token: write }
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: actions/download-artifact@<full-commit-hash>
        with: { name: app, path: dist/ }
      - run: ./release.sh        # packages dist/ without executing it
```

**IAM:** delete the node role's `storage:GetObject` statement, so implicit deny applies (C4). Replace the trust condition:

```json
"Condition": {
  "StringEquals": {
    "ci-issuer.example:aud": "cloud.example",
    "ci-issuer.example:sub": "repo:acme/reports:environment:production"
  }
}
```

**Pod spec (C3).** Remove `hostPID`, and set:

```yaml
spec:
  automountServiceAccountToken: false   # this worker makes no cluster API calls
  containers:
    - name: worker
      image: registry.example/reports:latest   # revisited below
      securityContext:
        privileged: false
        runAsNonRoot: true
        runAsUser: 10001
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: { drop: ["ALL"] }
        seccompProfile: { type: RuntimeDefault }
```

**Cluster barriers:** label the namespace `pod-security.kubernetes.io/enforce: restricted`, and add C5:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: worker-egress, namespace: reports }
spec:
  podSelector: { matchLabels: { app: report-worker } }
  policyTypes: [Egress]
  egress:                       # anything not listed is denied, including metadata
    - to: [{ podSelector: { matchLabels: { app: reports-db } } }]
      ports: [{ protocol: TCP, port: 5432 }]
    - to: [{ namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } } }]
      ports: [{ protocol: UDP, port: 53 }, { protocol: TCP, port: 53 }]
```

#### Worked step 4: Trace each invariant to a probe

| ID | Paths | Invariant | Probe | Failure looks like |
| --- | --- | --- | --- | --- |
| I1 | P1, P2 | The build job cannot request an identity token | `probe-no-cloud-token` step | Step exits nonzero |
| I2 | P1, P2 | Only the protected `production` environment can become `ci-deploy` | Test branch tries the exchange, with and without declaring `production` | Either attempt gets credentials |
| I3 | P3, P4 | Worker has no effective capabilities, a syscall filter, and its own PID namespace | Re-run the `/proc` inspection | `CapEff` nonzero, `Seccomp` not `2`, or node's PID namespace |
| I4 | P3, P4 | The namespace rejects host-PID pods | Server dry-run of the good manifest with only `hostPID: true` added | Accepted, or rejected for an unrelated reason |
| I5 | P4, P5 | Node role cannot read records | Expected-deny permission query for `storage:GetObject` | Decision is Allow |
| I6 | P5 | Worker pods cannot reach metadata | Script below | Any answer from the endpoint, or a broken probe |

Read the table both ways. Every path appears in at least one row, and every change that blocks a path has a row.

#### Worked step 5: Make sure the probe can fail

```sh
# Run in a throwaway pod labelled app=report-worker, in namespace reports
nc -z -w 3 reports-db 5432 || { echo "BROKEN PROBE: allowed route failed"; exit 2; }
curl -s -m 3 -o /dev/null http://169.254.169.254/
rc=$?
case "$rc" in
  7|28) echo PASS ;;              # connection refused, or timed out
  *)    echo "FAIL rc=$rc"; exit 1 ;;
esac
```

The first line shows that the pod and its tools work. A missing `curl` returns 127, which counts as failure. Run each probe against the **old** configuration in a safe test copy. It should fail there. A probe that passes both before and after has told you nothing about your change.

#### Faded step: a sixth path

> [!question] Complete the cut  
> A reviewer finds **P6**. A registry push password leaks from a developer laptop. The attacker overwrites `reports:latest`. When the worker next pulls, the replaced image runs and queries `reports-db`, a route your network policy **allows**.
>
> Your release job can sign images using its workflow identity and record provenance (a signed statement of who built an artifact, from what).
>
> 1. Why is changing the leaked password not enough?
> 2. Fill in the blanks, then state one invariant and a probe for it.
>
> 
>
```yaml
image: registry.example/reports________
---
# generic admission rule (stand-in syntax)
require:
  signature:
    issuer: https://ci-issuer.example
    identity: ________
  provenance:
    source: ________
onError: ________
```

> [!check]- Answer & Why  
> **1.** It disables one credential. Any other account that can push can still overwrite the tag, and the cluster would still run whatever the tag names.
>
> **2.**
>
> 
>
```yaml
image: registry.example/reports@sha256:<released-digest>
---
require:
  signature:
    issuer: https://ci-issuer.example
    identity: acme/reports/.github/workflows/build.yml@refs/heads/main
  provenance:
    source: git+https://git.example/acme/reports
onError: deny
```
>
> **First cut: the digest.** A content digest names exact bytes, so overwriting a tag changes nothing the pod pulls.
>
> **Second barrier: the admission rule.** It blocks a manifest edited to name an image your release workflow did not sign. It must fail closed. It is not enough alone with a mutable tag, because a container restart can pull again without the pod passing admission again.
>
> **Invariant:** every image in `reports` is named by digest and signed by the release workflow on `main`.
>
> **Probes:** server dry-run a compliant pod with an unsigned digest, and expect the admission rule's own denial. The released digest must be accepted. A separate manifest check fails on any image without `@sha256:`.

#### Misconception repair

**"Fixing the first link is always sufficient."** C1 removes P1's first link and leaves P2 open. C3 closes the breakout on P4, yet P5 never needed a breakout. A first-link fix works only if no other route enters later in the chain.

**"An added control counts even if it was never tested."** If the cluster's network plugin does not enforce NetworkPolicy, the API still stores your object and traffic flows as before. Another egress policy on the same pod can also add an allow. I6 detects both.

**"The hardened container is now isolated like a virtual machine."** `CapEff: 0` and `Seccomp: 2` narrow what the process can ask for. Allowed system calls still enter the node's kernel, so a kernel flaw reachable through them bypasses these boundaries. Because this worker parses hostile uploads, a sandboxed runtime or a virtual machine is a reasonable extra barrier.

**"Removing wildcards ends IAM escalation."** The `ci-deploy` policy contains no `*` in any action or resource, yet it can pass `report-export` to a new job and so read records. You find this by following can-become edges in the graph.

**"Scanning the base image for CVEs secures the build."** A scan matches listed components against known vulnerabilities. It does not examine who can request your token or move your tag, and it can miss a payload that has no CVE. Signatures and provenance have their own limit: they show origin, not that the inputs were harmless. A poisoned dependency can be built and signed by your real pipeline.

#### Where the frameworks fit

You have already used them concretely. Second barriers apply zero trust's **assume breach** idea. Digest, signature, and provenance checks connect commit to pod, which is what **supply-chain integrity frameworks** such as SLSA address. A build level describes assurance about the build and its provenance, for threats within its scope. You still need your graph to choose cuts.

---

### Exit Check (Production & Transfer)

> [!question] Part A: Explain the failure  
> A teammate reports that this probe passes inside a minimal image that has no `curl`:
>
> 
>
```sh
curl -m 3 http://169.254.169.254/ || echo PASS
```
>
> Explain why this does not support the invariant "this pod cannot reach metadata."

> [!check]- Answer & Why  
> `curl` is missing, so the shell returns an error, and `||` prints PASS. No network request was made. The probe would also print PASS with the metadata endpoint wide open, so it cannot detect a regression. Use an image that has the tool, confirm an allowed connection works, accept only the specific blocked results, and watch the probe fail against an open configuration.

> [!question] Part B: A new bundle
>
| Path | Chain |
| --- | --- |
| R1 | Issue comment text is pasted into a `run:` line → publish job → role `docs-publish` → creates a key for `backup-admin` → backups |
| R2 | A third-party action's tag is moved → the same publish job → same role and key creation → backups |
| R3 | `thumbnailer` pod mounts the container runtime socket → node root |
| R4 | `thumbnailer`'s service account may create pods → new pod runs as `backup-writer` → backups |
>
> Candidate changes:
>
> - **K1:** pass the comment through a quoted environment variable.
> - **K2:** pin the action to a full commit hash.
> - **K3:** remove key creation from `docs-publish` (publishing does not require it).
> - **K4:** remove the socket mount.
> - **K5:** remove the pod-create rule.
> - **K6:** enforce the restricted level on the namespace.
>
> Choose a smallest cut set. Add a second barrier for R1. Explain whether K6 handles R4. Write one invariant and a probe that can fail.

> [!check]- Answer & Why  
> **Cut set: K3, K4, K5.** K3 breaks both R1 and R2 at their shared link. Only K4 changes the running pod's socket mount. K5 is the only candidate that breaks R4.
>
> **Second barrier for R1: K1.** Anyone who can comment may start this path. If the grant returns, quoting still stops the comment from becoming a command. A first-link fix is a good backup even when it is not a sufficient cut set. K2 would similarly back up R2.
>
> **K6 does not break R4.** A restricted-compliant pod can still run as `backup-writer`, because the level does not judge which service account is chosen. K6 does help on R3 by rejecting **new** socket-mounting pods, but it leaves an existing pod running, so K4 is still needed.
>
> **Sample pair:** "Comment text is never executed as shell code." In a test repository, post `"; echo INJECTED-$((6*7)); "`. If the log shows `INJECTED-42`, the probe fails. The unfixed workflow should produce that failure. Another valid pair is an expected-deny query for `docs-publish` creating a key for `backup-admin`.

---

### Retention Anchors

**Core primitives**

- **Small cut set covering all paths:** every traced path loses at least one link.
- **Second barrier on severe paths:** a different mechanism still blocks the path if the first is undone.
- **Invariant-to-probe traceability:** path → change → invariant → probe → failing observation.

**Causal edges**

- A shared link lets one change break several paths.
- A later entrance defeats a first-link fix.
- A probe that fails on the old configuration shows it can detect that weakness returning.

**Boundary conditions**

- "All paths covered" means all **traced** paths.
- Admission rules judge requests as they arrive, so existing pods need their own fix.
- A network policy works only where something enforces it.
- A container shares the node's kernel even when hardened.
- A signature shows who signed, not that the content is safe.
