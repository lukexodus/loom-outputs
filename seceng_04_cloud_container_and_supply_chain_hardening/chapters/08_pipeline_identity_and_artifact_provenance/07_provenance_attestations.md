## Provenance Attestations

### Advance Organizer

You have two tools already. From **ch08.it05**: a scan can come back clean while a build step has injected a payload. From **ch08.it06**: a signature bound to a digest shows that a particular signer vouched for those exact bytes.

One question is still open. **Where did those bytes come from?** A signature alone does not say which repository, which workflow, or which machine produced them.

| Tool | Question it helps answer |
| --- | --- |
| SBOM plus vulnerability matching | What listed components are inside, and do any have known CVEs? |
| Signature over a digest | Did the expected signer vouch for these exact bytes? |
| **Provenance attestation (this unit)** | From which inputs, through which process, and on whose builder were these bytes produced? |

An **attestation** is a signed statement about an artifact. An **artifact** is any file a build produces, such as a container image or a software package. The next unit takes the reading skill you build here and applies it at deployment.

> [!question] Entry Prediction  
> A CI job runs `./build.sh`, then writes a file saying "built from commit `9f3c` on the trusted builder", then signs that file with the job's own workflow identity. A dependency that `build.sh` installs is malicious.
>
> Later the signature verifies, and the signer is exactly the workflow you expected. Can you trust the line "built from commit `9f3c`"? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The malicious code ran inside the job that writes and signs the statement. It could change the file before signing, or obtain the signing identity and sign its own statement. The signature correctly shows that *something acting as that job* signed. It does not show that the sentence is true.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the statement itself

A deployment manifest asks for `registry.example/shop/checkout@sha256:4be1…9c2a`. Next to the image sits an attestation.

The outer layer, the **envelope**, holds a signature and a payload. The payload is usually written in **base64**, a way of spelling bytes as text characters. Base64 is not encryption, so anyone can decode it. Decoded, it looks like this (digests shortened for reading):

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    { "name": "registry.example/shop/checkout",
      "digest": { "sha256": "4be1…9c2a" } }
  ],
  "predicateType": "https://slsa.dev/provenance/v1",
  "predicate": {
    "buildDefinition": {
      "buildType": "https://ci.example/buildtypes/workflow/v1",
      "externalParameters": {
        "workflow": {
          "repository": "https://git.example/shop/checkout",
          "ref": "refs/heads/main",
          "path": ".github/workflows/release.yml"
        }
      },
      "resolvedDependencies": [
        { "uri": "git+https://git.example/shop/checkout@refs/heads/main",
          "digest": { "gitCommit": "9f3c…71ab" } },
        { "uri": "oci://registry.example/base/python",
          "digest": { "sha256": "c07d…15ee" } }
      ]
    },
    "runDetails": {
      "builder": {
        "id": "https://ci.example/shop/build-infra/.github/workflows/isolated-build.yml@a1d4…"
      },
      "metadata": { "invocationId": "https://ci.example/shop/checkout/runs/8812" }
    }
  }
}
```

#### The three new ideas

**1. Provenance statement.** A statement of how an artifact was produced. `subject` says *which bytes*. `predicateType` is a label naming the format of what follows. `predicate` is the body of claims. A **URI**, seen throughout, is an address-style name for a thing.

**2. Source and build-input references.** These record what went in:

- `externalParameters` is what was *requested*. These are the values under outside control, for example those a user sets, so you must compare them with what you expect. [raw.githubusercontent.com](https://raw.githubusercontent.com/slsa-framework/slsa/main/spec/build-provenance.md)
- `resolvedDependencies` is what was actually *fetched*, pinned by digest. A branch name can move, like a mutable tag. A commit hash does not.
- The list may have gaps, because its completeness is only best effort in this format. [gist.github.com](https://gist.github.com/mlieberman85/9412b117fe5991ae0cce793768684167)
- `oci://` marks a container image held in a registry.

**3. Builder identity.** This names who is trusted to run the build and write the record. In this format, `builder.id` stands for everything trusted to run the build faithfully and record the provenance. [slsa](https://slsa.dev/provenance/v1)

The important catch is that `builder.id` is **a string inside the statement**. Whoever writes the statement can type any string. You learn who really signed from **signature verification**, then check that the string agrees.

#### The workflow that produced it

The application repository only *calls* the builder. A **reusable workflow** is a whole workflow file that another workflow can call.

```yaml
# shop/checkout : .github/workflows/release.yml
on:
  push:
    branches: [main]
jobs:
  release:
    uses: shop/build-infra/.github/workflows/isolated-build.yml@a1d4…  # full hash in real use
    permissions:
      contents: read
      packages: write
      id-token: write    # the most the called workflow may use
```

```yaml
# shop/build-infra : .github/workflows/isolated-build.yml  (the builder)
on: workflow_call
jobs:
  build:
    runs-on: ephemeral-runner          # fresh machine, discarded after one job
    permissions: { contents: read, packages: write }   # no id-token
    outputs:
      digest: ${{ steps.push.outputs.digest }}
      base:   ${{ steps.push.outputs.base }}
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - id: push
        run: ./build-and-push.sh       # runs repository code; reports both digests

  attest:
    needs: build
    runs-on: ephemeral-runner          # a different fresh machine
    permissions: { id-token: write, packages: write }
    steps:                             # no checkout, no repository code
      - uses: shop/sign-provenance@<full-commit-hash>
        with:
          subject-digest: ${{ needs.build.outputs.digest }}
          reported-base-digest: ${{ needs.build.outputs.base }}
```

`id-token: write` lets a job request a signed claims token naming its workflow. The signing step uses that token for keyless signing. In this CI system, a job defined in the builder's file is identified as the **builder**, not as the caller. The token also carries the caller's repository, ref, and commit.

#### Representational: who can influence what

```mermaid
flowchart LR
  subgraph B["Build job: runs repository and dependency code"]
    I["Source, packages, base image"] --> S["Build steps"]
  end
  subgraph A["Attest job: separate machine, holds signing identity"]
    F["Token claims: repository, ref, commit, run"] --> P["Provenance statement"]
    P --> E["Signed envelope"]
  end
  S -->|"output digest and base digest: build-controlled"| P
  E --> R["Reviewer: verify signer, then compare claims"]
```

| Field | Source in this design | Can build steps falsify it? |
| --- | --- | --- |
| Signer identity | Identity provider, via the token | No, they cannot obtain the token |
| `builder.id` | Fixed by the signing step | No |
| Repository, ref, starting commit, run ID | Token claims | No |
| `subject.digest` | Build job output | **Build chooses which bytes get named** |
| Base image entry | Build job output | **Yes** |

Even a good builder signs some values it merely received. Its statement means "the run that started from commit `9f3c` handed me these bytes."

#### Abstract: the invariant

Let $D$ be the digest you will deploy, $B$ the expected builder, $S$ the expected source, and $W$ the expected workflow.

$$
\text{accept the origin claim} \iff \text{signer}=B \;\land\; \text{subject}=D \;\land\; \text{source}=S \;\land\; \text{workflow}=W
$$

This rule rests on one condition that the statement cannot prove about itself: **no step running contributor or dependency code can act as $B$.** You establish that by reading the builder's configuration.

#### Worked example: judging the checkout attestation

Your expectations are written down **before** you read: repository `shop/checkout`, branch `main`, workflow `release.yml`, builder `isolated-build.yml` at `a1d4…`.

| Step | Observation | Why this step matters |
| --- | --- | --- |
| 1. Verify the signature | Valid over the payload | Unverified claims could be typed by anyone |
| 2. Read the signer from verification | `isolated-build.yml@a1d4…` | This, not the JSON string, identifies who vouched |
| 3. Compare `builder.id` | Matches the signer | A mismatch means a borrowed name |
| 4. Compare `subject.digest` | `4be1…9c2a`, same as the manifest | A genuine statement about other bytes is irrelevant |
| 5. Compare `externalParameters` | Repository, ref, path all match; no extra parameters | The right builder can still build the wrong thing on request |
| 6. Check the commit | Confirm `9f3c…` is on protected `main` | Ties a movable branch name to fixed content |
| 7. Check other inputs | Base digest equals the one in the `FROM` line at `9f3c…` | This value was build-reported, so cross-check it |
| 8. Audit the builder once | `build` lacks `id-token`; `attest` runs no repository code | Supports the condition behind the rule |

**Verdict:** accept that this image came out of a run of the expected builder, started from the expected commit. Note that step 7 shows consistency with the source. It does not prove the build used only that base image.

#### Faded example

A second attestation has a valid signature, the right subject digest, and the same JSON body as above. Verification reports this signer:

`https://ci.example/shop/checkout/.github/workflows/release.yml@refs/heads/main`

> [!question] Complete steps 3 and 8  
> Steps 1, 4, and 5 pass. What does step 3 show? What must have been true of the job that signed? What is your verdict?

> [!check]- Answer & Why  
> **Step 3 fails.** The signer is the application's own workflow, while `builder.id` claims the isolated builder. The string is borrowed.
>
> **Step 8:** some job in `release.yml` could obtain an identity token. You cannot assume it was isolated from repository code.
>
> **Verdict: reject.** The repository and ref values may even be accurate, but this statement gives you no trustworthy reason to believe them.

---

### First-Principles Mechanism & Misconceptions

#### Why placement decides trust

A signature protects a statement **after** signing. It does nothing about who shaped the statement **before** signing. So the trust question is: *which code could have touched the claims or the signing identity?*

The provenance format itself says the accuracy of the build description is implied by the builder identity. In plain words, the claims are only as good as the party that recorded them. [raw.githubusercontent.com](https://raw.githubusercontent.com/slsa-framework/slsa/main/spec/build-provenance.md)

#### Misconception 1: "Build-script provenance is as good as builder provenance"

**Predict.** This job produces a correctly formatted statement and a valid signature. What could a malicious install script change?

```yaml
jobs:
  release:
    permissions: { contents: read, packages: write, id-token: write }
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - run: npm ci && ./build.sh          # npm ci installs locked dependencies
      - run: ./write-provenance.sh > provenance.json
      - run: sign-tool attest --predicate provenance.json "$IMAGE@$DIGEST"
```

**Refute.** It can change everything in the statement:

| Precondition | Action | Gain |
| --- | --- | --- |
| Install script runs in this job | Leaves a background process, or edits `write-provenance.sh` | Control over the claims |
| Job holds `id-token: write` | Requests a token from inside any step | Ability to sign as this workflow |
| Verifier expects this workflow | Presents the forged statement | False origin accepted |

A lockfile with hashes does not stop this if the malicious version is the one that was locked.

**Repair.** Cut the path: the code that builds must not hold the identity that signs. Splitting into two jobs helps only if the **channel** between them stays narrow. This is **ch07.it07** again. If the signing job downloads `provenance.json` from the build job and signs it, the build still writes every claim.

State the invariant with a probe that can fail. Run this as a step inside the build job on a test run:

```bash
if [ -n "${ACTIONS_ID_TOKEN_REQUEST_TOKEN:-}" ]; then
  echo "FAIL: build job can request an identity token"; exit 1
fi
echo "PASS: no token request credential in this job"
```

A pass closes this one route. You still have to inspect shared caches, passed artifacts, and runner reuse.

#### Misconception 2: "Provenance shows the source is free of flaws"

**Predict.** A contributor's backdoor passes code review and merges into `main`. The isolated builder builds it. Which of the eight checks fails?

**Refute.** None. The source, workflow, builder, and digest are all exactly as expected. The provenance is accurate, and the image is backdoored.

**Repair.** Read provenance as a statement of **origin**, and use other controls for **quality**:

| Problem | What addresses it |
| --- | --- |
| Flawed or malicious source | Code review, branch protection, hostile-input tests |
| Known-vulnerable component | SBOM and database matching |
| Image swapped or built somewhere unexpected | Signature and provenance checks |
| Unsafe runtime settings, such as a privileged container | Manifest and IAM review |

This also shows why scanning a base image for CVEs does not secure a build. The scan inspects listed components. It says nothing about which steps ran or who could alter their output.

#### Boundary conditions

- **A compromised builder** can sign false claims. Provenance moves your trust to the builder; it does not remove the need for trust.
- **Shared kernel.** If build steps and the signer sit in two containers on one host, they share a kernel. A privileged build container that breaks out can reach the signer. Containers do not give virtual-machine-grade isolation.
- **Persistent runners.** A process left by the build can wait for the signing job on the same machine.
- **Extra fetching.** The commit claim says where the run *started*. Build steps can still download other code, and it may not appear in `resolvedDependencies`.

---

### Contrasting Cases

|  | A: Isolated builder | B: Signed inside the build job | C: Right builder, wrong request | Non-example: image label |
| --- | --- | --- | --- | --- |
| What you see | Signer is the builder; all values match | Signer is the app workflow | Signer is the builder; `ref` is `refs/heads/experiment` | `revision=9f3c` set with `--label` |
| Signed? | Yes | Yes | Yes | No |
| Who wrote the claim | Builder, with marked build-reported values | Any code in the job could have | Builder, accurately | Whoever ran the build command |
| Judgment | Accept origin | Treat as a self-report | Reject: true statement, unwanted origin | Not an attestation |

An SBOM is also a different thing. It lists *components*. Even a signed SBOM does not by itself say which builder or commit produced the artifact.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can't you identify the builder by reading `builder.id`?

> [!check]- Answer & Why  
> It is data inside the statement, so its author chooses it. Identity comes from verifying the signature and matching the signer against your expected builder. Only then do you check that `builder.id` agrees.

> [!question] 2. Discrimination  
> An isolated builder's statement lists starting commit `9f3c…` and a base image digest reported by the build job. A malicious build step is present. Which claim can it falsify, and why only that one?

> [!check]- Answer & Why  
> It can falsify the **base image digest**, because that value crosses from the build job. The starting commit comes from the token claims, which the build step cannot write. It can also choose the output bytes, and it can fetch other code after starting, so the true commit claim does not mean only that commit's content was built.

> [!question] 3. Novel transfer  
> Review this unseen Python package release. List the routes to false or misleading provenance, then give a hardened design.
>
> 
>
```yaml
on: [push]
jobs:
  build:
    runs-on: self-hosted          # one long-lived machine
    permissions: { contents: read }
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt && python -m build
      - run: ./collect-meta.sh > dist/meta.json
      - uses: actions/upload-artifact@<full-commit-hash>
        with: { name: dist, path: dist/ }
  attest:
    needs: build
    runs-on: self-hosted          # same machine
    permissions: { id-token: write }
    steps:
      - uses: actions/download-artifact@<full-commit-hash>
        with: { name: dist, path: dist }
      - run: sign-tool attest --predicate dist/meta.json dist/*.whl
```

> [!check]- Answer & Why  
> **Routes:**
>
> 1. The signing job signs `meta.json` as written by the build job, so build code controls every claim.
> 2. Both jobs share a persistent machine. A leftover process can tamper with the signing job or take its identity.
> 3. `dist/*.whl` signs whatever wheel files (Python package files) arrive, including an extra planted one.
> 4. `on: [push]` runs for every branch. Anyone who can push a branch can also edit this workflow there.
> 5. `checkout@v4` is a movable tag, and the requirements are installed without enforced hashes.
>
> **Hardened design:** trigger only on pushes to protected `main`. Call a builder workflow kept in a separate repository and pinned by full commit hash. Run build and signing on separate fresh machines. Give the build job no `id-token`. Fill source fields from token claims, never from a build file. Pass only the expected package's digest to the signer. Pin every action by hash and use `pip install --require-hashes -r requirements.txt`.
>
> The build still chooses the package bytes. Isolation protects the record of the run, not the honesty of the build steps.

> [!question] 4. Spiral link (ch08.it01 and ch07.it07)  
> What does a valid signature on a claim establish? Name the channel in a split build that carries lower-trust data into the higher-trust signer.

> [!check]- Answer & Why  
> It establishes that the holder of the signing key or identity signed those exact claims, and that they have not changed since. It does not establish that they are true. The channel is the job output (or passed artifact) from build to attest. Keep it narrow, and label everything crossing it as build-controlled.

---

### Retention Anchors

**Primitives**

- **Provenance statement:** subject digest, plus claims about how it was produced.
- **Builder identity:** who is trusted to run the build and record it, confirmed by the verified signer.
- **Source and build-input references:** what was requested, and what was fetched by digest.

**Causal edges**

- Build code can reach the signer → claims can be forged → a valid signature proves little about origin.
- Verify signature → match signer → match subject → match source and workflow → check inputs.
- A value crosses from the build job → the build controls it, even inside a trusted builder's statement.

**Refuted misconceptions**

- "A signed build-script statement equals builder provenance." The writer's isolation decides its worth.
- "Good provenance means good code." It describes origin, not the absence of flaws.
