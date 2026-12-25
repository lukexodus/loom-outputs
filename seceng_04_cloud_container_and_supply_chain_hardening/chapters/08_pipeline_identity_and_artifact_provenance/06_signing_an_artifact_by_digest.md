## Signing an Artifact by Digest

### Advance Organizer

**Where you are.** You can already trace how a hostile workflow or a swapped dependency gets code into a build. This unit adds a check between "an image exists" and "we run it".

**What you bring.**

- From ch03.it07: a **tag** is a movable name, while a **digest** is a hash computed from the content.
- From ch08.it01: a private key signs, and the matching public key verifies.
- From ch08.it03: an OIDC trust condition accepts a signed token only when issuer, audience and subject match what you wrote.

**The problem.** Your release job pushes `payments:v1.4`. Later a deploy job pulls `payments:v1.4`. A **registry** (the server that stores images) lets anyone with push access change what that name points to in between.

**You will be able to** write the sign and verify steps for an image, and predict the result after a retag, a rebuild or a change of signer.

> [!question] Entry Prediction  
> On Monday your release workflow signs the image that `payments:v1.4` points to. On Tuesday someone with a stolen registry password points `v1.4` at their own image. The deploy job then verifies `payments:v1.4`, expecting your release workflow as signer.
>
> Does verification pass or fail? Write down which object you think the signature is attached to.

> [!check]- Answer & Why  
> **It fails.** The signature belongs to Monday's digest, not to the name `v1.4`. The name now leads to a different digest, and your release workflow never signed that one.
>
> It would pass if the tag were moved to some *other* image your release workflow had signed. Keep that case in mind.

### Concrete-to-Abstract Model

#### A grounded case

Digests are shortened here for reading.

```text
Monday   ghcr.io/acme/payments:v1.4  ->  sha256:aaa111   signed by release.yml on main
Tuesday  ghcr.io/acme/payments:v1.4  ->  sha256:bbb222   pushed with a stolen password
         sha256:aaa111 still exists, and its signature still refers to it
```

The digest is computed over the **image manifest**, the image's table of contents, which lists the digests of its configuration and layers. (This is not a Kubernetes manifest.) Change one byte in a layer and that layer's digest changes, so the table of contents changes, so the image digest changes.

**A signature bound to a digest** is a small record naming one digest, signed with a private key. It says: "the holder of this key vouched for exactly this content."

#### The simplest form: a key pair you keep

```bash
cosign sign   --key cosign.key ghcr.io/acme/payments@sha256:<digest>
cosign verify --key cosign.pub ghcr.io/acme/payments@sha256:<digest>
```

`cosign` is a widely used open-source signing tool. `<digest>` stands for the full 64 hexadecimal characters. The signature is stored in the registry beside the image; cosign v3 stores it as a bundle linked to the image through the registry's "referrers" feature. [docs.stacklok.com](https://docs.stacklok.com/enterprise/install/verify-artifacts)

The weakness is that `cosign.key` is a long-lived secret. Whoever copies it can sign as you.

#### Keyless signing with a workflow identity

**Keyless signing** still uses a key pair, but one that is thrown away after use:

1. The signing job asks the CI system's identity provider for a signed claims token.
2. The tool creates a temporary key pair.
3. A **certificate authority** (a service trusted to vouch for who holds a key) checks the token and issues a short-lived **certificate**: a signed statement that "this public key belongs to this workflow identity".
4. The tool signs the digest, records the event in a **transparency log** (a public, append-only list of signing events), and discards the private key.

The log entry lets a verifier confirm later that signing happened while the certificate was still valid.

For a GitHub Actions workflow, the identity in the certificate looks like this:

```text
identity: https://github.com/acme/payments/.github/workflows/release.yml@refs/heads/main
issuer:   https://token.actions.githubusercontent.com
```

It names the **repository, workflow file and branch**. It is not the same string as the `sub` claim you matched in ch08.it03, so do not paste one where the other belongs.

#### The structure

```mermaid
flowchart TD
    TAG["Tag v1.4 (movable name)"] -. "points to, for now" .-> DIG["Image digest aaa111"]
    TOK["Workflow identity token"] --> CERT["Short-lived certificate"]
    CERT --> SIG["Signature naming digest aaa111"]
    DIG --> SIG
    SIG --> VER{"Verify before deploy"}
    WANT["Digest about to be deployed"] --> VER
    POL["Expected identity and issuer"] --> VER
    VER -- "all match" --> RUN["Deploy that same digest"]
    VER -- "any mismatch" --> STOP["Stop the job"]
```

The tag has no arrow into the signature. That missing arrow explains most of this unit.

#### The invariant

An **expected-signer policy** is your written answer to "whose signature counts for this image?"

| Image repository | Accepted identity | Accepted issuer |
| --- | --- | --- |
| `ghcr.io/acme/payments` | `release.yml` in `acme/payments` at `refs/heads/main` (full URL) | GitHub Actions token issuer |

> **Invariant:** the deploy job deploys a digest only if that exact digest carries a valid signature from the expected identity and issuer.
>
> **Probe that can fail:** run the verify step against an image signed by a different workflow. It must return a non-zero **exit status** (a command's result number, where 0 means success).

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build, sign, verify, deploy

Replace each `<full-commit-hash>` with a reviewed commit of that action. Cluster login is omitted.

```yaml
name: release
on:
  push:
    branches: [main]
permissions: {}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    outputs:
      image: ${{ steps.push.outputs.image }}
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - env: { TOKEN: "${{ secrets.GITHUB_TOKEN }}" }
        run: echo "$TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
      - id: push
        run: |
          docker buildx build --push --metadata-file meta.json \
            -t ghcr.io/acme/payments:v1.4 .
          digest=$(jq -r '."containerimage.digest"' meta.json)
          echo "image=ghcr.io/acme/payments@$digest" >> "$GITHUB_OUTPUT"

  sign:
    needs: build
    runs-on: ubuntu-latest
    permissions: { packages: write, id-token: write }
    steps:
      - uses: sigstore/cosign-installer@<full-commit-hash>
      - env: { TOKEN: "${{ secrets.GITHUB_TOKEN }}" }
        run: echo "$TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
      - env:
          IMAGE: ${{ needs.build.outputs.image }}
        run: cosign sign --yes "$IMAGE"

  deploy:
    needs: [build, sign]
    runs-on: ubuntu-latest
    permissions: { packages: read }
    steps:
      - uses: sigstore/cosign-installer@<full-commit-hash>
      - env: { TOKEN: "${{ secrets.GITHUB_TOKEN }}" }
        run: echo "$TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
      - env:
          IMAGE: ${{ needs.build.outputs.image }}
        run: |
          cosign verify \
            --certificate-identity "https://github.com/acme/payments/.github/workflows/release.yml@refs/heads/main" \
            --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
            "$IMAGE"
          kubectl set image deployment/payments app="$IMAGE"
```

| Choice | Causal reason |
| --- | --- |
| Digest taken from the build's own output | Looking up the tag later could return someone else's image. |
| `id-token: write` only on `sign` | Install-time scripts run during `build`. Without this permission they cannot request a signing identity. |
| `cosign sign` on `...@sha256:...` | You choose the content being vouched for. |
| Both `--certificate-...` flags | They are the expected-signer policy. For keyless checks, cosign v3 refuses to verify without an identity and an issuer. |
| Same `$IMAGE` verified and deployed | What was checked is what runs. |
| Verify runs first, unpiped | A failure stops the script before `kubectl`. Appending `|| true`, or piping into another command without `pipefail`, can hide the failure. [stephane-robert](https://www.stephane-robert.info/en/docs/devsecops/supply-chain/cosign/) |

The resulting PodSpec carries the digest:

```yaml
containers:
  - name: app
    image: ghcr.io/acme/payments@sha256:<digest>
```

#### Misconception 1: "Signing a tag protects the image behind it"

It does not. A tag given to `cosign sign` is first looked up, and the digest found **at that moment** is what gets signed. Two consequences follow:

- Moving the tag afterwards leaves the signature on the old digest. Nothing stops the move.
- Moving the tag *between push and sign* makes you sign the attacker's image with your own identity.

Cosign warns that signing by tag is due to be removed in a future release. Verifying by tag has a similar gap: the tag can move after the check and before the node pulls. [chainguard](https://www.chainguard.dev/docs/open-source/sigstore/cosign/how-to-sign-a-container-with-cosign)

#### Misconception 2: "Any valid signature is good enough to deploy"

An attacker can run their own workflow, obtain a genuine certificate and sign a malicious image. The mathematics checks out. It proves that *the attacker* vouched for it.

Loose patterns cause the same failure. Checking only GitHub's issuer accepts a certificate from any public repository on GitHub. A pattern such as `github.com/acme/` passed to `--certificate-identity-regexp` accepts every workflow on every branch of every `acme` repository. Prefer the exact identity. If you must use a pattern, anchor it with `^` and `$` and escape the dots. [tech-insider](https://tech-insider.org/cosign-container-image-signing-keyless-kyverno-13-steps-2026/)

#### Related trap: "We scan the base image, so the supply chain is covered"

A scan matches package versions against known vulnerabilities. A swapped image containing a new backdoor, with up-to-date packages, can scan clean. The scan asks "is anything known to be vulnerable?" The signature check asks "did the expected signer vouch for these exact bytes?" Neither answers the other.

#### Faded step 1: complete the configuration

> [!question] Fill the four blanks  
> `acme/reports` releases from `publish.yml` on the branch `release`. The build job outputs only the digest (`sha256:...`).
>
> 
>
```yaml
permissions:
  packages: write
  ________: write
env:
  IMAGE: ghcr.io/acme/reports____${{ needs.build.outputs.digest }}
```
>
> 
>
```bash
cosign verify \
  --certificate-identity "____________" \
  --certificate-oidc-issuer "____________" \
  "$IMAGE"
```

> [!check]- Answer & Why
>
> 1. `id-token`: without it the job cannot request the token that becomes its signing identity.
> 2. `@`: `repository@sha256:...` names content, while `:` introduces a tag.
> 3. `https://github.com/acme/reports/.github/workflows/publish.yml@refs/heads/release`: repository, file and branch must all be the ones that really sign.
> 4. `https://token.actions.githubusercontent.com`: it fixes which identity provider's claims you believe.

#### Faded step 2: predict the results

> [!question] Pass or fail?  
> The policy is the `payments` row above. Each case verifies whatever the stated reference leads to.
>
> 1. The signed image gets a second tag, `stable`. You verify `:stable`.
> 2. The same commit is rebuilt and pushed to `v1.4`, but not signed.
> 3. `release.yml` is edited on branch `hotfix` to run there, and it signs a new image.
> 4. A stranger adds their own signature to your correctly signed digest.
> 5. `v1.4` is moved back to last month's image, which `release.yml` on `main` signed and which has a serious known vulnerability.

> [!check]- Answer & Why
>
> 1. **Pass.** A new name does not change the content or its digest.
> 2. **Fail**, assuming the rebuild produced a new digest, as ordinary builds usually do because of timestamps or newly fetched packages. A bit-for-bit identical rebuild would keep the digest, and the old signature would still apply.
> 3. **Fail.** The signature is valid, but the identity ends in `refs/heads/hotfix`.
> 4. **Pass.** Your signature is still there, and one signature that satisfies the policy is enough. The stranger's neither helps nor hurts.
> 5. **Pass.** This is a rollback. The signature says who vouched for the content, not that it is the newest or still safe. Deploying the digest recorded by the intended release avoids trusting the tag.

### Exit Check (Production & Transfer)

> [!question] An unseen bundle  
> A deploy job runs:
>
> 
>
```bash
cosign verify \
  --certificate-identity-regexp "github.com/initech/" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  registry.example/initech/ledger:prod
kubectl apply -f pod.yaml    # image: registry.example/initech/ledger:prod
```
>
> The real signer is `release.yml` on `main` in `initech/ledger`. An attacker holds a leaked push password for the `ledger` image repository and can push branches to `initech/wiki`.
>
> 1. Write the attack path as precondition, action, gain.
> 2. Write the corrected verify command and image line.
> 3. Give one probe that would expose the original flaw.
> 4. Explain why fixing only the identity is not enough.

> [!check]- Answer & Why  
> **1. Attack path**
>
| Precondition | Action | Gain |
| --- | --- | --- |
| Can push to `initech/wiki` | Add a workflow with `id-token: write` | A genuine identity under `github.com/initech/` |
| Holds the registry password | That workflow pushes a malicious image as `ledger:prod` and signs its digest | A valid signature on attacker content |
| The pattern matches any `initech` workflow | Deploy job verifies and applies | Attacker code runs as the ledger workload |
>
> **2. Fix.** Take `<digest>` from the intended release's build output.
>
> 
>
```bash
cosign verify \
  --certificate-identity "https://github.com/initech/ledger/.github/workflows/release.yml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  "registry.example/initech/ledger@sha256:<digest>"
```
>
> 
>
```yaml
image: registry.example/initech/ledger@sha256:<digest>
```
>
> **3. Probe.** Sign a harmless test image from a `wiki` workflow and run the verify step on its digest. It must fail. Under the original pattern it succeeds.
>
> **4. Why both fixes.** An exact identity rejects the wrong signer. But verifying `:prod` and then applying `:prod` involves two separate tag lookups. The attacker can move the tag between them, or before a later pod restart pulls again, so the content that runs may never have been verified. The digest ties the check to the content that runs.

### Retention Anchors

**Core primitives**

- **Signature bound to a digest:** vouches for exact content, never for a name.
- **Expected-signer policy:** which identity and issuer count, for which image.
- **Keyless signing:** a workflow token yields a short-lived certificate, a temporary key signs, and the event is logged.

**Causal edges**

- Content changes → digest changes → old signatures do not apply.
- Tag moves → the name leads elsewhere → signatures stay where they were.
- Signer changes → identity mismatch → verification fails, even though the signature is valid.
- Digest verified = digest deployed → no gap for a swap.

**Boundary conditions**

- A signature does not show that content is safe, current or built from any particular source. If a build step injects a payload before signing, or controls which digest is handed to the signing job, verification still passes.
- The check above lives in the deploy job. Someone who can create a pod directly in the cluster never runs it.
- A verified image gets no stronger isolation: its container still shares the host kernel, unlike a virtual machine.
- It also removes no IAM path. The workload keeps its role, including any transitive escalation that survives after wildcards are gone.
- With a public transparency log, repository and workflow names in your identity become visible to others.

**One sentence to keep:** sign the digest, name the signer you expect, and run exactly what you verified.

**Next:** a signature says who vouched for an image. The next unit takes up how to record the way it was made.
