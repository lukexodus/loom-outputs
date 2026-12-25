## Signatures and Signed Claims

### Advance Organizer

This chapter asks how a pipeline knows **who produced something** and **whether it changed on the way**. This unit supplies the basic tool, a digital signature.

The problem looks like this. A build job writes a deployment file to shared storage, and a later deploy job reads it. Anyone who can write to that storage can change what gets deployed.

Two refreshers:

- An **identity** is who a system treats you as, a **permission** is what that identity may do, and a **credential** is what you present to prove the identity.
- A **tag** is a name that can be moved to different content, while a **digest** is computed from the content, so different content gives a different digest.

> [!question] Entry Prediction  
> A build job writes `pod.yaml` to shared storage, along with a **signature** file made with a secret that only the build job holds. The deploy job checks the signature before using the file. Predict yes or no:
>
> 1. Does signing stop someone who can read the storage from reading `pod.yaml`?
> 2. Will the check catch an edit from `privileged: false` to `privileged: true` made in storage?
> 3. Will the check catch `privileged: true` if the build job itself wrote it before signing?

> [!check]- Answer & Why
>
> 1. **No.** Signing creates a separate piece of evidence. The file stays as readable as before.
> 2. **Yes.** The bytes no longer match what was signed.
> 3. **No.** The signature faithfully covers whatever the signer was given, including dangerous settings.

### Intuition to Formalism

#### Concrete: run it

A **key pair** is two mathematically linked values, usually stored as two files:

- The **private key** makes signatures. Only the signer should hold it.
- The **public key** checks signatures. It can be handed to anyone.

The signer is whoever holds the private key. The **verifier** is whoever checks. Here is the file the build job produced:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
spec:
  containers:
    - name: api
      image: registry.example/api:1.4
      securityContext:
        privileged: false
```

The commands below use OpenSSL, a command-line tool for this kind of work.

```bash
# Once: create the private key, then derive the public key from it
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out release.key
openssl pkey -in release.key -pubout -out release.pub

# Build job: sign (needs the PRIVATE key)
openssl dgst -sha256 -sign release.key -out pod.yaml.sig pod.yaml

# Deploy job: verify (needs only the PUBLIC key)
openssl dgst -sha256 -verify release.pub -signature pod.yaml.sig pod.yaml
# Verified OK            (exit status 0)
```

Now change one setting and reuse the old signature:

```bash
sed 's/privileged: false/privileged: true/' pod.yaml > tampered.yaml
openssl dgst -sha256 -verify release.pub -signature pod.yaml.sig tampered.yaml
# Verification failure   (exit status 1, plus error detail)
```

**Signature verification** is that second kind of command: it takes a public key, some bytes, and a signature, and answers pass or fail.

#### Representational: who holds what


```mermaid
flowchart LR
    subgraph BUILD["Build job (signer)"]
        K["release.key (private)"]
        F["pod.yaml"]
        S["sign"]
        F --> S
        K --> S
    end
    subgraph STORE["Shared storage (attacker may write here)"]
        F2["pod.yaml"]
        SIG["pod.yaml.sig"]
    end
    subgraph DEPLOY["Deploy job (verifier)"]
        V{"verify"}
        A["apply to cluster"]
        R["stop"]
    end
    F --> F2
    S --> SIG
    F2 --> V
    SIG --> V
    P["release.pub, delivered by a path the attacker cannot write"] --> V
    V -->|pass| A
    V -->|fail| R
```

The attacker can touch everything in the middle box. The design works because the private key never enters that box, and the public key does not arrive through it.

#### Abstract: the rule

$$
\text{Verify}(K_{\text{public}},\ \text{bytes},\ \text{signature}) \rightarrow \text{pass or fail}
$$

**A pass means: whoever made this signature had the matching private key, and signed exactly these bytes.** This holds as long as the signing method has not been broken.

### First-Principles Mechanism & Misconceptions

#### Why it works

The `-sha256` option makes OpenSSL first compute a cryptographic hash of the file. Signing combines that hash with the private key. Verifying recomputes the hash from the bytes received and tests it against the signature using the public key.

- **Edits are detected** because changed bytes give a different hash, which the old signature does not fit.
- **Forgery is blocked** because making a fitting signature needs the private key. Working it out from the public key is computationally infeasible for properly generated keys of adequate size.

#### Conditions for a pass to mean anything

| Condition | If it is false |
| --- | --- |
| The private key is secret | An attacker signs anything, and it passes |
| The verifier's public key is the genuine one | An attacker swaps in their own key pair |
| A failure stops the pipeline | The check is only a log message |
| The bytes checked are the bytes used | The file can be replaced between check and use |

#### Signed claims tokens

A signature can cover any bytes, including a short list of statements. A **claim** is one key-value statement, such as "`may` is `push:api`". A **signed claims token** is a set of claims packaged together with a signature over them.

A widely used format is the **JSON Web Token (JWT)**. JSON is a plain-text way to write key-value maps and lists. The token has three parts separated by dots:

```text
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9 . eyJqb2IiOiJyZWxlYXNlLWFwaSIsIm1heSI6InB1c2g6YXBpIiwiZXhwIjoxNzk4MTYwNDAwfQ . HiRFl-HWPQmqYL3_PLPub-Y6...
            header                                        payload (the claims)                                          signature (shortened)
```

(The spaces around the dots are added for reading.) Each part is **base64url** encoded, which rewrites bytes as characters that are safe to put in web addresses. It uses no key, so anyone can reverse it.

| Part | Decoded | Role |
| --- | --- | --- |
| Header | `{"alg":"RS256","typ":"JWT"}` | Says which signing method was used (RS256 is RSA with SHA-256) |
| Payload | `{"job":"release-api","may":"push:api","exp":1798160400}` | The claims |
| Signature | binary data | Covers the exact text `header.payload` |

`exp` is an expiry time, counted in seconds since the start of 1970 (UTC).

#### Worked example: accepting or rejecting a token

A registry receives the token above with a request to push the `api` image. The current time is `1798158600`.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Split at the dots into three parts | The signature covers the first two exactly as written |
| 2 | Verify the signature over `header.payload` with the registry's own copy of `release.pub`, using RS256 only. **Passes** | Nothing inside the token can be believed until this passes |
| 3 | Check expiry: $1798160400 - 1798158600 = 1800$ seconds remain | Verifying a signature says nothing about the current time |
| 4 | Check the claim: `may` is `push:api`, and the request is a push of `api` | A genuine token grants only what its claims say |
| 5 | **Allow** | All checks passed |

Step 2 fixes the method in advance because the header is just text that the sender controls. A verifier that obeys it can be told to use a weaker method, or `none`, meaning no signature at all.

#### Faded example: you finish it

> [!question] Faded step 1: edited claims  
> An attacker changes `push:api` to `push:all`, re-encodes the payload, and keeps the original header and signature. Which step of the worked example rejects it, and why can't the attacker repair the signature?

> [!check]- Answer & Why  
> **Step 2 rejects it.** The signature was made over the original `header.payload` text, and that text has changed. Repairing it requires `release.key`. Encoding is reversible by anyone, but signing is not available to anyone without the private key.

> [!question] Faded step 2: copied token  
> An attacker finds the **unchanged** token in a build log and sends it at time `1798159200` to push a different, malicious `api` image. Work out steps 2 to 5.

> [!check]- Answer & Why
>
> - Step 2 **passes**, because not one byte changed.
> - Step 3 **passes**: $1798160400 - 1798159200 = 1200$ seconds remain.
> - Step 4 **passes**: the claim says `push:api`, and nothing in it says *which* image content.
> - Step 5: **allowed.**
>
> A token accepted from whoever presents it is a **bearer credential**. The signature shows who issued the claims, not who is holding them now. Short lifetimes, narrow claims, and keeping tokens out of logs limit the damage.

#### Misconception 1: "Signing something hides its contents"

> [!question] Predict  
> You have the token but no keys at all. Can you read what it permits?

> [!check]- Answer & Why  
> **Refute:** yes.
>
> 
>
```bash
printf '%s==' 'eyJqb2IiOiJyZWxlYXNlLWFwaSIsIm1heSI6InB1c2g6YXBpIiwiZXhwIjoxNzk4MTYwNDAwfQ' | base64 -d
# {"job":"release-api","may":"push:api","exp":1798160400}
```
>
> (The `==` restores padding characters that base64url usually drops.)
>
> **Repair:** a signature protects against undetected change. Hiding content takes **encryption**, a different operation that makes data unreadable without a key. A JWT of the signed kind shown here is not encrypted, so never put passwords or other secrets in its claims.

#### Misconception 2: "A valid signature means the content is safe"

> [!question] Predict  
> The build job is given this manifest fragment and signs the file containing it. What does verification report?
>
> 
>
```yaml
securityContext:
  privileged: true
volumes:
  - name: host
    hostPath:
      path: /
```

> [!check]- Answer & Why  
> **Refute:** `Verified OK`. The pod asks for a privileged container and exposes the host's whole filesystem as a volume, and the signature over it is perfectly valid.
>
> **Repair:** verification answers "which key, and which bytes?" It cannot answer "are these bytes harmless?" or "was the signer honest, careful, or uncompromised?" Those need separate controls, such as an admission check that rejects `privileged: true` and `hostPath` before the object is stored.

### Contrasting Cases

In every row, the attacker can write to shared storage.

| Case | What happens | Result | Lesson |
| --- | --- | --- | --- |
| A. Edit | `pod.yaml` changed, old signature kept | **Fail** | Changed bytes are detected |
| B. Re-sign, genuine public key | Attacker signs the edit with their own private key | **Fail** | The wrong private key is detected |
| C. Re-sign, public key read from storage | Attacker also replaces `release.pub` there | **Pass** | A check against an attacker's key is worthless |
| D. Rollback | An older, genuinely signed, vulnerable `pod.yaml` and its signature are restored | **Pass** | Old signatures stay valid for old bytes |
| E. Non-example: digest file | Attacker edits `pod.yaml` and recomputes `pod.yaml.sha256` beside it | **Match** | A digest needs no secret, so it is not a signature |

#### A hardened verify step

This is a CI step in GitHub-style workflow syntax:

```yaml
- name: Verify manifest, then apply
  run: |
    set -eu
    cp /shared/pod.yaml /shared/pod.yaml.sig "$RUNNER_TEMP"/
    openssl dgst -sha256 -verify /etc/release/release.pub \
      -signature "$RUNNER_TEMP/pod.yaml.sig" "$RUNNER_TEMP/pod.yaml"
    kubectl apply -f "$RUNNER_TEMP/pod.yaml"
```

- `set -eu` stops the script when a command fails, so a failed verification never reaches `kubectl apply`, the command that sends the file to the cluster.
- The file is copied first, so the copy that is checked is the copy that is applied.
- `/etc/release/release.pub` must not be writable by anyone who can write `/shared`.

**Invariant:** the deploy job applies only bytes that pass verification under `release.pub`.  
**Probe that can fail:** in a test run, put an edited `pod.yaml` with the old signature in `/shared`. The step must exit with an error and apply nothing. Adding `|| true` after the verify command would ignore the failure, and this probe would expose it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can the deploy job verify signatures without being able to create them, and why does that matter if the deploy job is compromised?

> [!check]- Answer & Why  
> It holds only the public key, which checks signatures but cannot produce them. An attacker who takes over the deploy job can skip its checks and misuse whatever that job can already do, but gains no ability to sign files that *other* verifiers will accept.

> [!question] 2. Discrimination  
> The verifier uses the genuine public key. Which of these cause verification to fail?
>
> a. The image line is changed from `api:1.4` to `api:1.5` after signing.  
> b. `pod.yaml` is renamed to `prod-pod.yaml`, contents untouched.  
> c. One space is added at the end of a line after signing.  
> d. The build script adds a `hostPath` volume before signing.

> [!check]- Answer & Why  
> **a and c fail.**
>
> - a: the bytes changed.
> - b **passes**: the signature covers the file's contents, not its name. A signed staging file could be passed off as the production one.
> - c: any byte counts, even one with no effect on meaning.
> - d **passes**: the signature was made after the harmful change.

> [!question] 3. Spiral link: tags and digests  
> A signed `pod.yaml` says `image: registry.example/api:1.4`. An attacker with registry access moves tag `1.4` to a malicious image. Does verification fail? How would you change the file?

> [!check]- Answer & Why  
> **It passes.** The signature protects the text `api:1.4`, and that text did not change. What the tag points to did. Write the image reference as `registry.example/api@sha256:<digest of the reviewed image>`, then sign that file. The digest fixes *which content*, and the signature shows that the holder of the key approved *that reference*.

> [!question] 4. Novel transfer  
> Trace the worst attack path as precondition → action → gain, then harden the workflow. A **fork** is someone else's copy of the repository, from which they can propose changes.
>
> 
>
```yaml
on: pull_request_target   # runs with the base repository's authority
jobs:
  build-and-sign:
    runs-on: ubuntu-latest
    env:
      SIGNING_KEY: ${{ secrets.RELEASE_SIGNING_KEY }}
      REPO_URL: ${{ github.event.repository.clone_url }}
      PR_NUMBER: ${{ github.event.number }}
    steps:
      - run: |
          git clone "$REPO_URL" .
          git fetch origin "pull/$PR_NUMBER/head"
          git checkout FETCH_HEAD
      - run: ./scripts/build.sh
      - run: |
          printf '%s' "$SIGNING_KEY" > key.pem
          openssl dgst -sha256 -sign key.pem -out image.tar.sig image.tar
```

> [!check]- Answer & Why  
> **Path**
>
| Precondition | Action | Gain |
| --- | --- | --- |
| Anyone can open a pull request from a fork | Edit `scripts/build.sh` | Their code is queued to run |
| The workflow checks out that code with base-repository authority | `build.sh` runs on the runner | Code execution in a trusted job |
| `SIGNING_KEY` is set for the whole job | The script sends the variable to the attacker | **The private key** |
| Verifiers trust the matching public key | Attacker signs any file, anywhere | Signatures that pass verification |
>
> Even without stealing the key, the attacker's build output gets signed by the final step.
>
> **Hardening**
>
> - Build pull requests with a restricted `pull_request` run that has no signing key.
> - Sign only in a separate release job, triggered by reviewed commits on a protected branch, behind a protected deployment environment.
> - Give the key only to the signing step of that job, and run no contributor-controlled scripts there.
> - If the key may already have been exposed, replace the key pair and make every verifier stop trusting the old public key. Changing the workflow alone does not take back a copied key.
>
> **Invariant:** code from an unreviewed pull request never runs in a job that can read the private key. **Probe:** open a test pull request whose build script reports only whether `SIGNING_KEY` is non-empty (never its value). The expected result is empty.

### Retention Anchors

**Primitives**

- **Private key:** makes signatures. Keep it secret.
- **Public key:** checks signatures. Get it from a path the attacker cannot write.
- **Verification:** key + bytes + signature → pass or fail.
- **Signed claims token:** readable claims plus a signature over them.

**Causal edges**

- Bytes change → old signature fails.
- Private key leaks → attacker's signatures pass.
- Public key is substituted → the check proves nothing useful.
- Genuine old file or copied token is reused → the signature still passes.
- Harmful content is signed → it passes, and is still harmful.

**Refuted**

- ✗ "Signed means hidden." Signing detects change; encryption hides.
- ✗ "Valid means safe." Valid means these bytes were signed with that key, and nothing about the signer's honesty.
