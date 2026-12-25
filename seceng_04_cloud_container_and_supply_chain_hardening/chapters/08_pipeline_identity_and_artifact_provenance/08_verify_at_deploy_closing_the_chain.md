## Verify at Deploy: Closing the Chain

### Advance Organizer

**Goal.** Write a deploy rule that admits only the images you expect, then show that it rejects unsigned, wrong-signer and wrong-source images.

**When to use this.** Use it whenever a cluster runs images that a pipeline built, and you need the cluster itself to refuse everything else.

**Two refreshers**

- **Admission control (ch04.it08):** the cluster API server checks an object *before* storing it, and Pod Security levels are one such check on pod settings.
- **Provenance attestation (ch08.it07):** a signed statement, tied to an image digest, that says which builder made the image from which source and inputs.

**Words used in this unit**

| Word | Plain meaning |
| --- | --- |
| Registry | The server that stores images |
| Admission webhook | The API server calling a separate service to ask "may I store this?" |
| Verifier | That separate service, which here checks signatures and provenance |
| Deployment | A manifest asking the cluster to keep a set number of copies of a pod running |

**Three new ideas**

1. **Admission-time signature and provenance rule:** a pod is stored only if each image has the expected signature *and* expected provenance.
2. **Chain of custody from commit to pod:** an unbroken series of links from source code to running process, each with evidence and someone who checks it.
3. **Fail-closed verification:** anything other than a positive "verified" means refusal.

> [!question] Entry Prediction  
> A release pipeline runs a signature check and then `kubectl apply`. The cluster has no image rule. A support engineer's account is allowed to create pods.
>
> 1. What happens when that account applies a pod using an unsigned image?
> 2. You then add a verifier, set to "ignore errors" so an outage never blocks releases. What has an attacker to do now?

> [!check]- Answer & Why
>
> 1. **The pod is created and runs.** The pipeline's check is a step inside one client of the API server. The engineer's account is another client, and it never runs that step.
> 2. **Make the verifier fail to answer**, for example by overloading it or blocking its network traffic. "Ignore errors" turns a missing answer into a yes.
>
> A check protects only the paths that are forced through it.

### Conceptual Why + Worked Example

#### Start with what the cluster does today

Illustrative output from a cluster with no image rule:

```console
$ kubectl auth can-i create pods -n payments --as=support@acme.example
yes
$ kubectl run probe -n payments --as=support@acme.example \
    --image=registry.example/acme/payments-api:hand-built
pod/probe created
```

The pipeline never saw this request. The **cut point** (the place where removing one precondition stops the path) must be somewhere every pod request passes. That place is admission.

#### The chain

```mermaid
flowchart TD
  C["Commit on protected main"] --> R["CI run calls pinned builder"]
  R --> T["Signed claims token names the builder"]
  T --> A["Image digest + signature + provenance"]
  A --> G["Registry"]
  R -->|"pipeline deploys"| API["Cluster API server"]
  H["Any other account or stolen token"] -->|"direct request"| API
  API -->|"may I store this pod?"| V["Verifier"]
  G -->|"fetch evidence for digest"| V
  V -->|"verified"| P["Pod runs that digest"]
  V -->|"anything else"| X["Refused"]
```

| Link | Evidence | Who checks it | How it breaks |
| --- | --- | --- | --- |
| Commit reaches `main` | Commit hash, review record | Branch protection | Unprotected branch |
| Run builds the commit | Pinned builder, event trigger | CI platform | Untrusted code in a privileged job |
| Run gets a signing identity | Issuer and subject claims | Certificate service (issues a short-lived signing certificate) | Wrong job may request the token |
| Image leaves the builder | Digest, signature, provenance | Verifier | Deploying by mutable tag |
| Request reaches the cluster | Pod spec | API server and verifier | A path skips the verifier |
| Pod runs | Running image digest | Your probe | Container started directly on a node |

The rule in abstract form:

$$
\text{admit} = \text{digest} \wedge \text{expected signer} \wedge \text{expected provenance}
$$

If any term is false **or unknown**, the answer is no.

#### Worked example: `payments-api`

**The situation.** Many `acme` repositories call one **reusable workflow** (a workflow file that other workflows run as a job) to build and sign. The caller looks like this:

```yaml
# acme/payments-api/.github/workflows/release.yml
on:
  push:
    branches: [main]
permissions: {}
jobs:
  release:
    permissions:
      contents: read
      id-token: write   # lets the job request the signed claims token
    uses: acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a
```

This matters for signing. Because the shared file does the signing, **every repository that calls it produces the same signer identity**. A signer check alone cannot tell `payments-api` from someone's sandbox.

#### Step 1: Write down what you expect

| Fact | Expected value | Why it is needed |
| --- | --- | --- |
| Image | `registry.example/acme/payments-api@sha256:…` | A digest names exact bytes |
| Issuer | `https://token.ci.example` | Says who vouched for the identity |
| Subject | `…/ci-shared/…/build-sign.yml@4f9c…` | Says which workflow signed |
| Source repository | `https://git.example/acme/payments-api` | Rejects other callers of the builder |
| Source ref (branch name) | `refs/heads/main` | Rejects unreviewed branches |
| Builder identity | Same as subject | Says which build recipe ran |

**Design decision: pin the builder by commit hash or by branch?** Use the hash. A branch lets the recipe change under an unchanged rule. The cost is that each builder upgrade needs a matching policy change.

#### Step 2: Know how the engine combines checks

The example uses the Sigstore policy controller's syntax. Other engines differ in spelling and sometimes in logic.

- It only checks namespaces that opt in with the label `policy.sigstore.dev/include: "true"`. [pkg.go.dev](https://pkg.go.dev/github.com/sigstore/policy-controller@v0.2.1)
- Every policy that matches an image must pass, while the authorities (accepted sources of proof) inside one policy are alternatives. [pkg.go.dev](https://pkg.go.dev/github.com/sigstore/policy-controller@v0.2.1)
- An image matching no policy is rejected unless the `no-match-policy` setting says otherwise. [pkg.go.dev](https://pkg.go.dev/github.com/sigstore/policy-controller@v0.4.3)
- It also resolves tags, so the image that runs is the one that was checked. [pkg.go.dev](https://pkg.go.dev/github.com/sigstore/policy-controller@v0.4.3)

So "signature **and** provenance" must be **two policies**. Two authorities in one policy would mean "signature **or** provenance".

#### Step 3: Write the two policies

`git.example` and `token.ci.example` are placeholders. A real certificate service must be configured to trust your CI's issuer.

```yaml
apiVersion: policy.sigstore.dev/v1beta1
kind: ClusterImagePolicy
metadata:
  name: payments-signature
spec:
  images:
    - glob: "registry.example/acme/payments-api@*"   # this repository only
  authorities:
    - name: shared-builder
      keyless:
        url: https://fulcio.sigstore.dev             # certificate service
        identities:
          - issuer: https://token.ci.example         # exact, not a pattern
            subject: https://git.example/acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a
---
apiVersion: policy.sigstore.dev/v1beta1
kind: ClusterImagePolicy
metadata:
  name: payments-provenance
spec:
  images:
    - glob: "registry.example/acme/payments-api@*"
  authorities:
    - name: shared-builder-provenance
      keyless:
        url: https://fulcio.sigstore.dev
        identities:                                  # who signed the statement
          - issuer: https://token.ci.example
            subject: https://git.example/acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a
      attestations:
        - name: from-payments-main
          predicateType: https://example.org/provenance/v1   # placeholder: copy your builder's exact string
          policy:                                    # what the statement must say
            type: cue                                # a small rule language
            data: |
              predicateType: "https://example.org/provenance/v1"
              predicate: {
                buildDefinition: externalParameters: workflow: {
                  repository: "https://git.example/acme/payments-api"
                  ref:        "refs/heads/main"
                }
                runDetails: builder: id: "https://git.example/acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a"
              }
```

The glob ends in `@*` for a reason. A trailing `**` would also match look-alike repositories such as `payments-api-scratch`.

#### Step 4: Make it fail closed

There are four separate ways to fail open. Close each one.

| Failure | Closing setting |
| --- | --- |
| API server cannot reach the verifier | `failurePolicy: Fail` |
| Verifier cannot fetch or check evidence | Verifier answers deny (test this) |
| No policy matches the image | `no-match-policy: deny` |
| Verifier is never asked | Cover every namespace and every way of adding a container |

The API server reads a **registration object** to learn when to call the verifier. This generic one shows the fields that matter. The policy controller installs its own, so inspect that one rather than adding a second.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: image-verify
webhooks:
  - name: verify.images.example
    failurePolicy: Fail          # no answer means no
    timeoutSeconds: 10           # a slow answer counts as no answer
    sideEffects: None
    admissionReviewVersions: ["v1"]
    clientConfig:
      service: {namespace: image-verify, name: verifier, path: /validate}
    namespaceSelector:           # check all namespaces except these two
      matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: NotIn
          values: ["kube-system", "image-verify"]
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods", "pods/ephemeralcontainers"]
```

- **Why match pods?** Deployments, scheduled jobs and hand-typed commands all end by creating a pod.
- **Why the second resource?** An *ephemeral container* is a debugging container added to a running pod, and it brings its own image.
- **Init containers** (which run before the main ones) are part of the pod spec, so the verifier must check them too.
- **Why exclude the verifier's namespace?** Otherwise a dead verifier blocks its own replacement pods. Restrict who can write to the excluded namespaces, because they are unchecked. Run several verifier copies.

For the policy controller, label the namespace. Keep the Pod Security level beside it, since the two checks answer different questions.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: payments
  labels:
    policy.sigstore.dev/include: "true"
    pod-security.kubernetes.io/enforce: restricted
```

#### Step 5: Protect the gate itself

Anyone who can edit the rule can remove it. Query the identities that deploy:

```console
$ ID=system:serviceaccount:ci:deployer
$ kubectl auth can-i patch namespaces --as=$ID
no
$ kubectl auth can-i update clusterimagepolicies.policy.sigstore.dev --as=$ID
no
$ kubectl auth can-i delete validatingwebhookconfigurations --as=$ID
no
```

Also check write access to the verifier's own workload and settings. Repeat for human roles.

#### Step 6: Show that it refuses

`kubectl apply --dry-run=server -f pod.yaml` sends the request through admission without storing the pod.

| # | Case | Expected | Refused by |
| --- | --- | --- | --- |
| 1 | Released `payments-api` digest | **Admit** | none |
| 2 | Pushed by hand, unsigned | Deny | Both policies |
| 3 | Signed by another workflow | Deny | Signer identity |
| 4 | Shared builder, called from `acme/sandbox` | Deny | Source repository |
| 5 | Built from a feature branch | Deny | Source ref |
| 6 | `docker.io/library/nginx` | Deny | No matching policy |
| 7 | Good main image, unsigned init container | Deny | Signature |
| 8 | Good image, verifier stopped (test cluster only) | Deny | `failurePolicy` |
| 9 | Provenance with the repository field missing | Deny | Provenance rule |

Case 1 matters: a rule that rejects everything would pass all the deny cases.

Illustrative refusals for cases 4 and 8:

```console
Error from server (BadRequest): admission webhook "policy.sigstore.dev" denied the request:
  validation failed: failed policy: payments-provenance: spec.containers[0].image ...

Error from server (InternalError): failed calling webhook "policy.sigstore.dev":
  no endpoints available for service "webhook"
```

Read *which* policy refused. A case 4 refusal from the signature policy would mean you tested the wrong thing.

[Inference] Case 9 deserves care. CUE combines the policy with the statement, so a missing field may be filled in by the policy's value instead of rejected. Newer CUE has a `field!:` marker for required fields. [Unverified] Whether your verifier version honors it must be shown by running case 9.

Finally, close the last link by reading what is actually running:

```console
$ kubectl get pods -n payments \
    -o jsonpath='{.items[*].status.containerStatuses[*].imageID}'
```

Compare each digest with your release record.

### Faded Example

> [!question] Fill the blanks for `ledger-worker`  
> Requirement: only images built by the same pinned shared builder, from `https://git.example/acme/ledger-worker`, on branch `release`, may run. `BUILDER` below stands for the full subject string from the worked example.
>
> 
>
```yaml
# Policy 1: ledger-signature
images:
  - glob: "______(A)______"
authorities:
  - keyless:
      identities:
        - issuer: https://token.ci.example
          subject: ______(B)______
---
# Policy 2 fragment: provenance rule
workflow: {
  repository: "______(C)______"
  ref:        "______(D)______"
}
---
# Registration fragment
failurePolicy: ______(E)______
resources: ["pods", "______(F)______"]
```
>
> **(G)** A teammate merges both checks into one policy with two authorities. Which single test case exposes the mistake?

> [!check]- Answer & Why
>
> - **(A)** `registry.example/acme/ledger-worker@*`. It names one repository and leaves only the digest open.
> - **(B)** `BUILDER`, written out exactly. A pattern such as "anything under `acme`" lets any workflow in the organization sign.
> - **(C)** `https://git.example/acme/ledger-worker`. This is the only thing separating it from other callers of the builder.
> - **(D)** `refs/heads/release`. Copying `main` from the example would refuse every real release. That is safe but broken.
> - **(E)** `Fail`. No answer must mean no.
> - **(F)** `pods/ephemeralcontainers`. Without it, a debugging container can bring an unchecked image into a verified pod.
> - **(G)** Case 4: signed by the shared builder, built from another repository. The signature authority alone succeeds, and authorities are alternatives, so the pod is admitted. An unsigned image would still be refused and would hide the bug.

### Boundary Conditions & Failure Modes

#### The rule proves origin, not safety

| Check | Question it answers | What it misses |
| --- | --- | --- |
| Base-image CVE scan | Does it contain listed, known vulnerabilities? | Who built it, from what, and any unlisted payload |
| Signature | Did the expected identity sign this digest? | What source went in |
| Provenance rule | Did the expected builder use the expected source? | Whether that source or builder is honest |

A clean scan does **not** secure the build. An injected payload usually has no CVE identifier. The reverse also holds: a malicious change merged into `main` gets a perfectly valid signature and provenance. An old release with a now-known vulnerability also still passes.

#### Where admission is not asked

- **Pods already running.** Admission acts on requests, so installing a rule does not remove older pods.
- **Node-level starts.** A *static pod* (read by the node's agent from a local file) or a direct command to the container runtime runs without admission approval.

#### No wildcards, yet the gate falls

```json
{
  "Statement": [{
    "Effect": "Allow",
    "Action": ["iam:UpdateRoleTrust"],
    "Resource": ["role/cluster-operator"]
  }]
}
```

Suppose `role/cluster-operator` maps to a cluster identity that may patch namespaces.

| Precondition | Action | Gain |
| --- | --- | --- |
| Holds the statement above | Rewrites the role's trust policy to name itself | Can become `cluster-operator` |
| Is `cluster-operator`; checking is opt-in by label | Removes the label from `payments` | Namespace is unchecked |
| Namespace is unchecked | Creates a pod from an unsigned image | Runs chosen code |

Both the action and the resource are exact names. Removing wildcards did not remove the chain. Cut it at the trust-changing permission or the namespace permission.

#### A verified container is still a process on a shared kernel

A signed image deployed with `privileged: true` might show:

```console
$ kubectl exec payments-api-7d4 -- grep -E 'CapEff|NoNewPrivs|Seccomp:' /proc/1/status
CapEff:     000001ffffffffff
NoNewPrivs: 0
Seccomp:    0
```

All capabilities are effective and no system-call filter is on. A hardened pod shows `CapEff: 0000000000000000`, `NoNewPrivs: 1` and `Seccomp: 2`. Even then it shares the host kernel, unlike a virtual machine with its own. Signature checks change none of this.

#### The price of failing closed

If the verifier or registry is down, new pods are refused, including replacements after a node fails. Plan for this with several verifier copies and alerts. If there is an emergency bypass, limit who can use it and record every use.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the `billing` bundle  
> **Requirement:** only images built by the pinned shared builder from `acme/billing` `main` may run in the cluster. The pipeline only needs to read, create and patch Deployments in the `billing` namespace. The `ClusterRole` is bound cluster-wide to the pipeline's account. The webhook is this cluster's hand-written registration (excerpt).
>
> Find every path that runs an unexpected image, cite file and line, and write the fix.
>
> `policy/images.yaml`
>
> 
>
```yaml
apiVersion: policy.sigstore.dev/v1beta1
kind: ClusterImagePolicy
metadata:
  name: billing-images
spec:
  images:
    - glob: "registry.example/acme/billing**"
  authorities:
    - name: org-signature
      keyless:
        url: https://fulcio.sigstore.dev
        identities:
          - issuer: https://token.ci.example
            subjectRegExp: "https://git.example/acme/.*"
    - name: provenance
      keyless:
        url: https://fulcio.sigstore.dev
        identities:
          - issuer: https://token.ci.example
            subject: https://git.example/acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a
      attestations:
        - name: has-provenance
          predicateType: https://example.org/provenance/v1
```
>
> `k8s/webhook.yaml`
>
> 
>
```yaml
webhooks:
  - name: verify.images.example
    failurePolicy: Ignore
    timeoutSeconds: 2
    namespaceSelector:
      matchLabels:
        policy.sigstore.dev/include: "true"
    rules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["deployments"]
```
>
> `k8s/rbac.yaml`
>
> 
>
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: billing-deployer
rules:
  - apiGroups: [""]
    resources: ["pods", "namespaces"]
    verbs: ["create", "patch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "create", "patch"]
```
>
> `.github/workflows/release.yml`
>
> 
>
```yaml
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: ./verify-signature.sh "$IMAGE"
      - run: kubectl apply -f k8s/deploy.yaml
```

> [!check]- Answer & Why
>
| Path | Location | Why it works |
| --- | --- | --- |
| Any workflow in `acme` signs an image | `images.yaml` lines 9–15 | Broad subject, and that authority is enough alone |
| Shared builder called from another repository or branch | `images.yaml` lines 21–23 | With no `policy` block, only existence of the statement is checked |
| Look-alike repository gets this policy's lenient checks | `images.yaml` line 7 | `**` matches more than one repository |
| Create a bare pod, or update a Deployment's image | `webhook.yaml` lines 9–12 | Neither request is sent to the verifier |
| Overload or block the verifier | `webhook.yaml` lines 3–4 | No answer is treated as yes, and 2 seconds is easy to exceed |
| Unlabel a namespace, or create an unlabeled one | `rbac.yaml` lines 7–8, `webhook.yaml` lines 5–7 | Coverage depends on a label the deployer controls |
>
> `release.yml` lines 8–9 cut **none** of these. They run only when the pipeline is the one deploying.
>
> **Fixed policies** (two, so both must pass):
>
> 
>
```yaml
apiVersion: policy.sigstore.dev/v1beta1
kind: ClusterImagePolicy
metadata: {name: billing-signature}
spec:
  images: [{glob: "registry.example/acme/billing@*"}]
  authorities:
    - name: builder
      keyless: &builder
        url: https://fulcio.sigstore.dev
        identities:
          - issuer: https://token.ci.example
            subject: https://git.example/acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a
---
apiVersion: policy.sigstore.dev/v1beta1
kind: ClusterImagePolicy
metadata: {name: billing-provenance}
spec:
  images: [{glob: "registry.example/acme/billing@*"}]
  authorities:
    - name: builder-provenance
      keyless:
        url: https://fulcio.sigstore.dev
        identities:
          - issuer: https://token.ci.example
            subject: https://git.example/acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a
      attestations:
        - name: from-billing-main
          predicateType: https://example.org/provenance/v1
          policy:
            type: cue
            data: |
              predicateType: "https://example.org/provenance/v1"
              predicate: {
                buildDefinition: externalParameters: workflow: {
                  repository: "https://git.example/acme/billing"
                  ref:        "refs/heads/main"
                }
                runDetails: builder: id: "https://git.example/acme/ci-shared/.github/workflows/build-sign.yml@4f9c2a1e8b7d6c5a4f3e2d1c0b9a8f7e6d5c4b3a"
              }
```
>
> (`&builder` is only a YAML label on that block and has no effect here.)
>
> **Fixed webhook fields:**
>
> 
>
```yaml
failurePolicy: Fail
timeoutSeconds: 10
namespaceSelector:
  matchExpressions:
    - {key: kubernetes.io/metadata.name, operator: NotIn, values: ["kube-system", "image-verify"]}
rules:
  - apiGroups: [""]
    apiVersions: ["v1"]
    operations: ["CREATE", "UPDATE"]
    resources: ["pods", "pods/ephemeralcontainers"]
```
>
> **Fixed permissions**, as a `Role` bound only in `billing`:
>
> 
>
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: billing-deployer, namespace: billing}
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "create", "patch"]
```
>
> Remove the old `ClusterRole` and its binding, or the old grants remain. Then run all nine test cases.

> [!question] Transfer: a function service instead of a cluster  
> A cloud runs uploaded code packages as *functions*. No pods are involved. The platform's rules are:
>
> - `fn:CreateFunction`, `fn:UpdateCode` and `fn:AttachLayer` (adds an extra code package) each put code into a function.
> - The context keys `artifact:Signer` and `artifact:SourceRepo` exist **only** when the platform verified the evidence. If its verifier is down, both are absent.
> - `StringEquals` and `StringNotEquals` are **false** on an absent key. `Null: true` is true when the key is absent.
> - All conditions in one statement must be true for it to apply.
>
> This organization guardrail sits above ordinary allows:
>
> 
>
```json
{
  "Statement": [{
    "Effect": "Deny",
    "Action": ["fn:CreateFunction", "fn:UpdateCode"],
    "Resource": ["function/payments-*"],
    "Condition": {
      "StringNotEquals": {"artifact:Signer": "acme-shared-packager"}
    }
  }]
}
```
>
> Only packages from repository `acme/payments-fn`, signed by `acme-shared-packager`, should run. List the failures and rewrite it.

> [!check]- Answer & Why  
> **Failures**
>
> 1. **Unsigned package:** the signer key is absent, the comparison is false, the deny does not apply.
> 2. **Verifier outage:** same result. The guardrail fails open.
> 3. **Wrong source:** the shared packager signs for many repositories, and the repository is never checked.
> 4. **Layers:** `fn:AttachLayer` adds code and is not listed.
>
> **Fix:** four separate deny statements, because putting the conditions together would require all of them at once.
>
> 
>
```json
{
  "Statement": [
    {"Effect": "Deny",
     "Action": ["fn:CreateFunction", "fn:UpdateCode", "fn:AttachLayer"],
     "Resource": ["function/payments-*"],
     "Condition": {"Null": {"artifact:Signer": "true"}}},
    {"Effect": "Deny",
     "Action": ["fn:CreateFunction", "fn:UpdateCode", "fn:AttachLayer"],
     "Resource": ["function/payments-*"],
     "Condition": {"StringNotEquals": {"artifact:Signer": "acme-shared-packager"}}},
    {"Effect": "Deny",
     "Action": ["fn:CreateFunction", "fn:UpdateCode", "fn:AttachLayer"],
     "Resource": ["function/payments-*"],
     "Condition": {"Null": {"artifact:SourceRepo": "true"}}},
    {"Effect": "Deny",
     "Action": ["fn:CreateFunction", "fn:UpdateCode", "fn:AttachLayer"],
     "Resource": ["function/payments-*"],
     "Condition": {"StringNotEquals": {"artifact:SourceRepo": "acme/payments-fn"}}}
  ]
}
```
>
> The idea carries over from the cluster: check at the point every request passes, require signer **and** source, and treat "unknown" as no. You must also restrict who can edit this guardrail.

### Retention Anchors

**Decision triggers**

- "The pipeline already verifies it" → Ask who else can create a pod.
- A shared builder signs for many repositories → Check source repository and ref, not only signer.
- Two requirements must both hold → Find out whether your engine joins them with AND or OR.
- A verifier setting mentions errors, timeouts or no match → Confirm each one ends in refusal.

**Invariants, each with a probe that can fail**

| Invariant | Probe |
| --- | --- |
| Only expected artifacts are admitted | The nine-case table, including one admit |
| No answer means no pod | Stop the verifier in a test cluster |
| Every app namespace is covered | For label opt-in: `kubectl get ns -l 'policy.sigstore.dev/include!=true'` and account for every result |
| Deployers cannot disable the rule | `kubectl auth can-i` on policies, webhooks, namespaces and the verifier |
| Running code matches releases | Compare running `imageID` digests with the release record |

**Common error traps**

- Putting signature and provenance as alternative authorities.
- Checking that provenance exists without checking what it says.
- Matching Deployments but not pods, or create but not update.
- Reading "verified" as "vulnerability-free" or "isolated".
- Testing only the deny cases.
