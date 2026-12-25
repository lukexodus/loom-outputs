## Zero Trust, Named After the Fact

### Advance Organizer

You have already dropped capabilities, written default-deny network policies, scoped IAM roles, exchanged CI tokens for short-lived credentials, and verified signatures at admission. This unit puts a name on the idea behind many of those controls: **zero trust**.

The name gives you a way to examine a bundle you have never seen. You can ask of any request: **"Is this allowed because of who sent it, or because of where it came from?"**

The term was popularized around 2010, and NIST SP 800-207 (2020) gives a vendor-neutral description. This unit condenses the idea into three principles:

1. **Verify every request explicitly.** Decide each request from checked evidence about it.
2. **Make identity, not network location, the boundary.** An address or network position never grants access by itself.
3. **Assume breach and limit blast radius.** Design as if any one component is already the attacker's. *Blast radius* means everything that can be reached or done from that component.

The syntax below is illustrative and vendor-neutral unless it is a standard Kubernetes field.

---

> [!question] Entry Prediction  
> The `web` pod faces the internet. Here is its spec, followed by what you see inside it.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata: { name: web, namespace: shop, labels: { app: web } }
spec:
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile: { type: RuntimeDefault }
  containers:
  - name: web
    image: registry.internal/shop/web@sha256:<digest>
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: { drop: ["ALL"] }
```
>
> 
>
```text
# grep -E '^(Uid|CapEff|CapBnd|NoNewPrivs|Seccomp):' /proc/1/status
Uid:        10001  10001  10001  10001
CapEff:     0000000000000000
CapBnd:     0000000000000000
NoNewPrivs: 1
Seccomp:    2
# readlink /proc/self/ns/net /proc/self/ns/user
net:[4026532512]
user:[4026531837]
```
>
> A network policy lets only `web` pods connect to `billing` on port 8080. Default-deny policies and the needed egress allows also exist. The `billing` configuration says:
>
> 
>
```yaml
auth:
  require_token: true
  exempt_source_cidrs: ["10.0.0.0/8"]   # all addresses beginning "10."
```
>
> Pod addresses begin with `10.`. An attacker can now run commands inside `web`. **Can they create a refund without any token?** Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **Yes.**
>
> 
>
```text
# inside web, sending no token
# curl -s -o /dev/null -w '%{http_code}\n' -X POST http://billing:8080/refunds -d 'order=1001&amount=500'
201
```
>
> Every pod hardening setting is working. The process has no capabilities, cannot gain privileges, and is filtered by seccomp. None of those settings affects an ordinary network request. The network policy permits it because it comes from `web`. `billing` accepts it because of its source address. `require_token: true` looks strict, but the exemption provides a way around it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Read the grant condition

In words, `billing` currently allows a request when:

> it has a valid token **OR** it comes from a `10.` address

With "or", the weaker branch decides your security. The attacker never needs to touch the token branch.

#### Step 2: Representational. Label every request path

```mermaid
flowchart LR
    U["Internet user"] -->|"user token checked"| W["web pod"]
    W -->|"DEFECT: source address is enough"| B["billing API"]
    B -->|"billing role, named actions"| S["invoice storage"]
    B -->|"DEFECT: source address is enough"| D["orders database"]
```

The arrows are requests. Each label says what the **receiver** accepts as grounds to say yes.

#### Step 3: Abstract. The invariant

For a request $r$, let:

- $V(r)$: the caller's identity is proven, for example by a verified signed token.
- $P(r)$: that identity may perform this action on this resource in this context.
- $N(r)$: the request arrives from an expected network position.

A sound rule has this shape, where the $N$ term is optional:

$$
\text{Allow}(r) = V(r) \land P(r) \land N(r)
$$

These two shapes are defects:

$$
\text{Allow}(r) = N(r) \qquad\qquad \text{Allow}(r) = \big(V(r) \land P(r)\big) \lor N(r)
$$

**Network location may take access away. It must never give access.**

For assume breach, pick a foothold $f$ and compute its blast radius $B(f)$. This is transitive reachability: use every network path and credential $f$ has, follow every can-become edge, and repeat until nothing new appears. $B(f)$ should contain only what $f$'s job requires.

---

#### Worked Example: Repair the `web` → `billing` path

**1. What grants the request?** The source address alone is sufficient. This breaks the identity boundary.

**2. What evidence should replace it?** Give `web` a short-lived token meant only for `billing`.

```yaml
# additions to the web Pod spec
spec:
  serviceAccountName: web
  containers:
  - name: web
    volumeMounts:
    - { name: billing-token, mountPath: /var/run/billing, readOnly: true }
  volumes:
  - name: billing-token
    projected:            # places a freshly issued token into the pod as a file
      sources:
      - serviceAccountToken: { audience: billing, expirationSeconds: 600, path: token }
```

`web` sends this token with each call. On **each** request, `billing` checks the signature, issuer, expiry, audience `billing`, and subject `system:serviceaccount:shop:web`. It removes the address exemption. A request that fails any check is denied.

**3. Assume `web` is breached anyway.** The attacker can read the token and use it. Verification proves an identity, not good intentions. So `billing` must limit what that identity can do: `web` may request a refund only for an order owned by the signed-in user. `billing` verifies the user's signed token too, so it does not accept a user ID that `web` merely typed into the request. This is caller binding, the repair for a confused deputy. An attacker in `web` can still misuse the sessions of users whose tokens pass through it, but cannot invent refunds for any order.

**4. State the invariant and a probe that can fail.** *No refund is created without a valid `web` token and a matching user's order.* From inside `web`, send no token (expect 401), then send a valid `web` token with a mismatched user and order (expect 403). Any 201 falsifies the invariant.

The network policy **stays**. It is the optional $N(r)$ term and it shrinks blast radius.

#### Name what you already built

| Control | Principle it serves | What it does not do |
| --- | --- | --- |
| Default-deny network policy | Limits blast radius | Does not authenticate or authorize requests |
| Blocking the metadata endpoint | Limits blast radius | Does not narrow the node role itself |
| Dropped capabilities, seccomp, non-root | Limits blast radius | Does not give the pod a separate kernel |
| Scoped IAM role, permission boundary | Limits blast radius | Does not prove who holds a stolen credential |
| Caller-binding condition | Explicit verification | Does not narrow what a legitimate caller may do |
| Exact subject and audience match | Identity as boundary, explicit verification | Does not prove the job's steps are honest |
| Signature and provenance at admission | Explicit verification | Does not prove the source or build tools are benign |

---

#### The same questions on the delivery path

A pipeline also makes requests: for credentials, to upload an image, and to create a pod.

```yaml
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write            # the job may request a signed claims token
jobs:
  release:
    runs-on: [self-hosted, build-net]
    environment: production
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: acme/setup-tools@v3
      - run: ./build-push-sign.sh
```

The cloud role that receives the job's token checks who issued it and what it claims:

```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "ci-issuer.example" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": { "StringEquals": {
    "ci-issuer.example:sub": "repo:acme/shop:environment:production",
    "ci-issuer.example:aud": "cloud.example"
  } }
}
```

Here `Federated` means the identity is vouched for by an outside identity provider.

```mermaid
flowchart LR
    C["commit on main"] --> J["release job"]
    J -->|"signed token: issuer, subject, audience"| X["short-lived cloud credential"]
    X -->|"upload"| R["registry: image digest"]
    J -->|"signature and provenance for that digest"| R
    R --> A["admission rule"]
    A -->|"signer, builder, source match; else deny"| P["pod"]
```

The role never asks for the runner's address. That is identity as the boundary. Two concerns remain:

- `setup-tools@v3` is a mutable tag, and it runs in a job that can request the token.
- The runner persists between jobs, so one compromised job can affect a later one.

Both are assume-breach problems. Pin the action to a full commit hash, use a runner that is discarded after each job, and run the untrusted build apart from the privileged release. This assumes `main` is branch-protected and the `production` environment accepts deployments only from `main`.

---

#### Faded Example: the database path

```text
# orders database access rules (PostgreSQL-style)
# type   database   user   source        method
host     orders     all    10.0.0.0/8    trust
```

`trust` here means "accept the claimed user name with no proof". A network policy allows only `billing` pods to reach the database.

**Given (question 1):** The database itself grants by $N(r)$ alone.

> [!question] Complete steps 2 to 4  
> What evidence should the database require? What should the identity be limited to if `billing` is breached? What probe could fail?

> [!check]- Answer & Why  
> **Evidence:** require proof of identity, such as a client certificate (a signed statement of identity whose private key the client holds) or a short-lived credential. Replace `all` with the single `billing` database user. Keep the network policy and narrow the source range as a filter.
>
> **Blast radius:** give that user only the operations `billing` needs on the tables it needs. It should not own the tables or administer the database.
>
> **Probe:** from a pod that *is* allowed to connect (a `billing` pod), attempt a login without the credential. It must be refused. Also attempt a forbidden operation with the credential. It must be denied.
>
> **Why probe from an allowed position:** a failed connection from some other pod only tests the network policy. It tells you nothing about whether the database verifies identity.

---

### First-Principles Mechanism & Misconceptions

#### Why location is weak evidence

A source address tells the receiver which network position sent a packet. It does not tell the receiver which code is controlling that position, or what that code is permitted to do. An attacker with a foothold inherits the position. Credentials can also be stolen, but they can be scoped to one audience and action and set to expire.

Zero trust does not mean trusting nothing. You still trust token issuers, the components that check policy, their keys, and the kernels they run on. It means you do not grant trust merely because of position, and you write down what each decision rests on. A check that cannot be completed should fail closed.

#### Misconception 1: "Zero trust is a product you install"

**Predict:** You add a traffic-encryption product that gives every pod a signed identity. Its rule is "accept any pod with an identity". Is `billing` now safe from a breached `web` or any other pod?

**Refute:** No. Every pod passes $V(r)$, and nothing tests $P(r)$. A breached image-resizing pod, if it can connect, can request refunds with its perfectly genuine identity.

**Repair:** A product can supply identities and enforcement. Zero trust is a property of your design: for **each** request path, the right identity is verified and only the needed action is permitted.

#### Misconception 2: "Traffic inside the cluster is trustworthy"

**Predict:** `billing` is private and only `web` may connect. Is its traffic therefore legitimate?

**Refute:** The entry probe returned 201 from inside that boundary. Network policies also often select pods by label. Anyone who can create a pod labelled `app: web` in `shop` can obtain the same network path. Enforcement also depends on the cluster's network plugin supporting network policies.

**Repair:** Keep the network policy to limit who can try. Require identity and permission to decide who succeeds.

#### Misconception 3: "A hardened container isolates like a virtual machine"

**Predict:** `web` shows zero capabilities and `Seccomp: 2`. Is a breach contained as well as in a separate VM?

**Refute:** No. Namespaces change what the process sees, but every container on the node calls the same kernel. A kernel flaw reachable through an *allowed* system call can bypass those boundaries. In the output above, `net` is a separate namespace for the pod, but `user:[4026531837]` is the host's initial user namespace. UID 10001 inside is UID 10001 to the host.

**Repair:** Keep the hardening, since it narrows the attack surface. Then assume escape. For high-risk code, use a sandboxed runtime, VM isolation, or dedicated nodes, and keep the node's cloud role small.

#### Misconception 4: "No wildcards means no transitive escalation"

**Predict:** The `billing` role includes these statements, with no `*` anywhere. Can it delete the invoice bucket if only `report-admin` has that permission?

```json
[
  { "Effect": "Allow", "Action": "iam:PassRole",
    "Resource": "role/report-admin" },
  { "Effect": "Allow",
    "Action": ["compute:CreateFunction", "compute:InvokeFunction"],
    "Resource": "function/monthly-report" }
]
```

`report-admin` has this trust policy:

```json
{ "Effect": "Allow",
  "Principal": { "Service": "compute.cloud.example" },
  "Action": "sts:AssumeRole" }
```

**Refute:** Yes, assuming no guardrail, boundary, or explicit deny blocks a step. `billing` creates a function that runs as `report-admin`, then invokes it with its own code.

```mermaid
flowchart LR
    B["billing role"] -->|"can-become: pass role, create, invoke"| A["report-admin role"]
    A -->|"can-control: delete"| S["invoice bucket"]
```

**Repair:** Remove the ability to pass this role. If a report job is needed, have it already deployed, let `billing` only invoke it, and give it a narrow role. Then recompute $B(\text{billing})$. Exact names limit each edge's target but do not remove the edge.

#### Misconception 5: "Scanning the base image for CVEs secures the build"

**Predict:** The base-image scan reports no known vulnerabilities. Is the released image safe?

**Refute:** A scan matches identified software against known vulnerability records. A hijacked `setup-tools@v3` can inject new code during the build. That code need not have any CVE. The legitimate job may then sign the result, and its provenance can truthfully name the expected builder and commit. Admission passes.

**Repair:** Keep scanning for known flaws. Also pin actions by commit hash, lock dependencies with hashes, limit what each job holds, and verify signature and provenance at admission. Each control answers a different question.

---

### Contrasting Cases

| Rule | Grant shape | Verdict |
| --- | --- | --- |
| **A.** Storage allows `Principal: "*"` to read invoices if source is in `10.0.0.0/8` | $N$ | **Location trust.** Any caller in the range is accepted. |
| **B.** Storage allows the `billing` role to read invoices if source is in `10.0.0.0/8` | $V \land P \land N$ | **Sound shape.** Location only narrows. |
| **C.** `billing` accepts any correctly signed cluster token | $V$ only, and weakly | **Non-example.** No audience or permission check, despite using identity. |
| **D.** Admission allows any image whose name starts `registry.internal/` | "Where it is stored" | **Location trust in another form.** A name does not show who built it. |
| **E.** Admission requires a digest, a signature bound to it from the expected workflow, and matching provenance | Verified evidence | **Explicit verification** of who released this exact artifact. |

In A, the policy JSON may look scoped because it names one action and one resource path. The defect is in who qualifies.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does a default-deny network policy with one explicit allow not satisfy explicit verification? Which principle does it serve?

> [!check]- Answer & Why  
> It decides which network connections may be made, using pod selectors, addresses, and ports. It does not check proof of identity on each request or whether that identity may perform the requested action. A breached allowed pod keeps the path.
>
> It serves **assume breach**: a foothold in any other pod cannot use that connection, so its blast radius is smaller.

> [!question] 2. Discrimination  
> Which rules trust network position? Which have a different flaw?
>
> - **R1:** valid token for audience `billing` AND subject is `web` AND source is a pod address.
> - **R2:** valid token OR source is a node address.
> - **R3:** network policy admits `app: monitor`; the application checks nothing.
> - **R4:** any valid service account token for audience `billing` may call every operation.

> [!check]- Answer & Why
>
> - **R1** has a sound shape, because all conditions are joined by AND. Its operations still need to be limited.
> - **R2** trusts position, because the address alone is enough.
> - **R3** trusts position. The pod label controls network reachability, but the receiver verifies no identity.
> - **R4** has a different flaw. It authenticates the caller but authorizes too much. Every service account that can get such a token and reach the API can use every operation.

> [!question] 3. Novel transfer  
> A registry accepts uploads with no credential from `build-net`. Jobs from several repositories run on that network. Admission allows any image named `registry.internal/...`. The `web` Deployment (the manifest that creates `web` pods) uses `registry.internal/shop/web:latest`.
>
> Trace an attack from another repository's compromised job to a `shop` pod. Then give hardened rules and probes.

> [!check]- Answer & Why  
> **Path (precondition → action → gain):**
>
> 1. Attacker controls a job on `build-net` → uploads to `shop/web:latest` → controls what that tag names.
> 2. A new `web` pod is created and pulls the tag → admission accepts the name prefix → attacker code runs in `shop`.
> 3. That code runs as the `web` pod → uses its mounted identity and network paths → gains $B(\text{web})$.
>
> **Hardened rules:**
>
> - The registry requires an authenticated identity for every upload. Only the `acme/shop` release role may upload to `shop/web`.
> - The Deployment references a digest.
> - Admission requires a signature bound to that digest, the expected signer, and matching builder and source in provenance. Verification errors deny.
>
> **Probes:** from another repository's job on `build-net`, attempt an upload to `shop/web` (must be refused). Attempt to create a `shop` pod from an unsigned image stored in the internal registry (must be rejected). Success in either falsifies the invariant.
>
> **Why both repairs:** upload authorization limits who can write. Admission checks the artifact even if someone gets around that restriction.

> [!question] 4. Spiral link  
> Compare the instance metadata endpoint with a confused deputy. What does each receiver fail to establish, and what repairs help?

> [!check]- Answer & Why  
> **Metadata endpoint:** in the basic reachability-based design, whoever can reach it can obtain the node role's credentials. It does not establish which workload is asking. Block pod access, use per-workload cloud identities, and keep the node role small.
>
> **Confused deputy:** the deputy's identity may be genuine, but the receiver does not establish *on whose behalf* the request is made. A caller-binding condition ties the request to the right customer or source.
>
> **Why they differ:** the first substitutes position for identity. The second checks identity but leaves necessary request context unverified.

---

### Retention Anchors

**Primitives**

- Explicit verification: each request is decided from checked evidence about identity, action, resource, and context.
- Identity boundary: location may narrow access, never grant it.
- Assume breach: choose a foothold, compute what it reaches, and cut what its job does not need.

**Causal edges**

- Location in an OR branch → a foothold inherits access.
- Genuine identity without narrow permission → a breached workload abuses broad access.
- Pass role plus launch compute → possible can-become edge, even without wildcards.
- Mutable build step plus release identity → injected code can receive valid signatures and provenance.

**Refuted**

- ✗ Zero trust is a product. It is a property you check on each request path.
- ✗ Internal traffic is trustworthy. A foothold can be internal.
- ✗ Containers give VM-grade isolation. They share a kernel.
- ✗ Removing wildcards removes escalation. Exact permissions can still chain.
- ✗ Base-image scanning secures the build. It looks for known flaws.
