## Chapter 8 Synthesis: Pipeline Identity and Artifact Provenance

**The chapter in one line:** control who can act as your pipeline, know what went into the build, and run only the exact bytes that pass your stated checks.

### Cross-Unit Mental Model Map

Solid arrows show the intended flow. Dotted arrows show where trust can break.

```mermaid
flowchart TD
    subgraph BUILD["What goes into the artifact"]
        SRC["Reviewed source"] --> B["Build"]
        INP["Downloaded inputs"] --> B
        MS["Build machine state"] --> B
        B --> A["Artifact, fixed by its digest"]
    end

    subgraph IDENT["Who the pipeline is"]
        J["Job allowed to request tokens"] --> T["Signed OIDC token: iss, sub, aud"]
        T --> C{"Trust condition: exact aud and sub?"}
        C -->|"no"| X1["Deny"]
        C -->|"yes"| R["Temporary role session"]
    end

    subgraph EVIDENCE["What can be said about the artifact"]
        SCAN["CVE scan: listed versions vs recorded flaws"]
        SIG["Signature: this signer, this digest"]
        PROV["Provenance: how it was produced"]
    end

    A --> SCAN
    A --> SIG
    A --> PROV
    R -->|"permits push"| REG["Registry"]
    A --> REG
    J -->|"keyless: token gets short-lived certificate"| SIG

    REG --> V{"Admission check at deploy"}
    SIG --> V
    PROV --> V
    POL["Expected signer, issuer, source, ref, workflow"] --> V
    V -->|"pass"| RUN["Run that exact digest"]
    V -->|"fail or no answer"| X2["No pod"]

    INP -.->|"moved tag or substituted package"| B
    MS -.->|"poisoned cache or reused machine"| B
    J -.->|"tampered step uses the job's permissions"| R
    B -.->|"payload added before signing"| SIG
    RUN -.->|"isolation and IAM permissions unchanged"| RISK["Remaining runtime risk"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to... | Use the second to... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Signing** vs **encryption** | Detect changes and check which key signed | Hide contents | Secrets are placed in a readable signed token |
| **`aud`** vs **`sub`** | Check which recipient the token is for | Check which workload it describes | Any matching workload gets in because only `aud` was checked |
| **Trust condition** vs **admission policy** | Decide who may assume a role | Decide what may run | A tight role is assumed to block unsigned pods |
| **SBOM** vs **provenance** | List what components are inside | Describe how the artifact was produced | An inventory is treated as proof of origin |
| **CVE scan** vs **signature** | Find recorded flaws in listed versions | Check that a signer vouched for exact bytes | "Signed" is read as safe, or "zero CVEs" as untampered |
| **Signature** vs **provenance** | Ask *who* vouched for this digest | Ask *how* and *from what* it was built | A trusted signer's build from the wrong branch is admitted |
| **Tag** vs **digest** | Give people a readable name | Fix the exact content to verify and run | You verify one image and run another |
| **Hash pin** vs **expected signer** | Accept only one exact set of bytes | Accept new bytes from an approved identity | A pinned bad file is trusted because it "never changed" |
| **Deploy-job check** vs **cluster admission** | Stop bad releases early in the pipeline | Stop bad pods from any route the rule covers | Someone creates a pod directly and skips the check |

### Interleaved Practice Set

> [!question] Problem 1: The "locked down" release role  
> A release role has this trust condition:
>
> 
>
```json
"Condition": {
  "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
  "StringLike":   { "token.actions.githubusercontent.com:sub": "repo:acme/*" }
}
```
>
> A teammate says: "It's safe. `aud` limits it to us, OIDC tokens are signed, and our image has zero CVEs."
>
> 1. Give one subject this accepts that the author probably did not intend.
> 2. What is wrong with each of the three reassurances?
> 3. What would you change, if only `main` in `acme/payments` should release?

> [!check]- Answer & Why  
> **1.** `repo:acme/sandbox:ref:refs/heads/experiment`. It is a sibling repository on an unreviewed branch, and it matches `repo:acme/*`.
>
> **2.**
>
> - `aud` names the recipient only. It does not name your repository.
> - The signature shows the claims are authentic. It does not say this workload should be let in.
> - Zero CVEs means no matches for the listed versions. It says nothing about who can assume a role.
>
> **3.**
>
> - Use `StringEquals` for both `aud` and `sub`, with the subject `repo:acme/payments:ref:refs/heads/main`.
> - Protect `main`.
> - List all code that runs in the job holding `id-token: write`.
> - Check what the role can become, including indirect paths to stronger roles.
> - Test that a wrong branch, a pull request, a sibling repository and a wrong audience are each denied.
>
> [Unverified] Some repositories may issue subjects that include numeric owner and repository IDs, or use a customized format. Read the real `sub` claim before writing the condition. If the job uses `environment:`, the subject names the environment instead of the branch.

> [!question] Problem 2: Separate jobs, valid signature  
> A **build** job runs a third-party action referenced as `@v3`, pushes an image and outputs its digest. A separate **sign** job signs that digest keylessly. The deploy job checks the expected signer and deploys by digest.
>
> The action's `v3` tag is moved to malicious code, which edits the workspace before the image is built.
>
> 1. Does deploy verification pass?
> 2. What did splitting the jobs protect?
> 3. Name one change that addresses this attack path.

> [!check]- Answer & Why  
> **1. Yes.** The payload was present before signing. The digest correctly identifies the bad image, and the expected identity really did sign it.
>
> **2.** It kept the build code away from the signing permission, provided the build job cannot request the signing token itself. It did **not** protect the image. The digest comes from the build job, so the build controls which value gets signed.
>
> **3.** Pin the action to a full commit SHA that you have reviewed. A moved tag then cannot change which action code is selected.
>
> The pin does not prove the chosen commit is good, and it does not fix other unpinned downloads made by that action. Provenance can help you investigate or reject recorded inputs, but it does not stop the injection by itself.

> [!question] Problem 3: The policy that "requires both"  
> A team uses one admission policy with two authorities: one accepts a signature from the release workflow, and the other accepts provenance from a shared builder. Their only test is that an unsigned image is denied.
>
> 1. What image might slip through?
> 2. Which parts of the provenance rule need checking?
> 3. What other coverage and test gaps would you look for?

> [!check]- Answer & Why  
> **1.** If the engine joins the authorities with **OR**, an image with only one of the two passes. For example, a correctly signed image with no acceptable provenance is admitted.
>
> [Unverified] Sigstore policy-controller treats authorities inside one policy as alternatives, and requires every matching policy to pass. Confirm this for your version, then express "both" in a way the engine joins with AND.
>
> **2.** Check the verified builder identity and issuer, the subject digest, and the **source repository, ref and workflow**. Check build inputs too. A shared builder signs for many repositories, so its signature alone does not say the image came from yours.
>
> **3.**
>
> - Include a case that **should be admitted**, plus wrong signer, wrong source and missing provenance.
> - Stop the verifier in a test cluster and confirm no pod is created.
> - Test pods on both create and update, not only Deployments.
> - Account for namespaces that are not opted in.
> - Use `kubectl auth can-i` to check whether deployers can disable the rule.

> [!question] Problem 4: The genuine old release  
> Last year's image is deployed again. It has a valid signature and good provenance. A flaw in one of its packages was recorded last month. The scan from release day showed zero CVEs.
>
> 1. Why can admission still accept it?
> 2. Why can a scan today disagree with the old scan?
> 3. What extra controls would help?

> [!check]- Answer & Why  
> **1.** Its bytes, signer and origin have not changed. Signatures and provenance do not by themselves show that an artifact is current.
>
> **2.** The database has new records. The same image compared against a newer database can produce a different result.
>
> **3.**
>
> - Rescan the digests that are released and running.
> - Compare running `imageID` digests with the release record.
> - [Inference] Add an admission rule for the currently allowed releases, or for a maximum scan or attestation age. Plan an approved path for emergency rollback, so the rule does not block recovery.

### Novel Transfer Challenge

> [!question] The self-checkout model update  
> A shop chain sends a machine-learning model file to 400 self-checkout kiosks. There are no containers or Kubernetes.
>
> - A training job downloads a base model named `latest`.
> - It runs on a reused GPU machine that experimental branches also use.
> - The job has `id-token: write`. Its cloud role trusts `repo:shop/models:*`.
> - The job uploads the model, signs it keylessly, and moves the `latest` pointer.
> - Each kiosk checks that *a valid signature exists*, then downloads `latest` again and loads it.
> - If the verification service times out, the kiosk loads the file anyway.
>
> The team says: "Our models are signed and our dependency scan is clean."
>
> 1. Trace one attack from an experimental branch to a kiosk.
> 2. Redesign the pipeline and the kiosk check.
> 3. What would still be unproven after your redesign?

> [!check]- Answer & Why  
> **1. One attack path**
>
> An attacker who can run code on an experimental branch requests a token. The `*` in the trust condition accepts that branch, so the job gets the publishing role. It uploads a bad model and moves `latest`.
>
> If the job can also sign, the signature is valid. The kiosk never asks *who* signed, so it accepts the model. The attacker does not need to steal a long-lived private key.
>
> **2. Redesign** [Inference: these apply the chapter's container controls to model files]
>
| Gap | Change | Probe that can fail |
| --- | --- | --- |
| Base model chosen by moving name | Fetch a reviewed version by digest | Change the bytes; the build must stop |
| Shared, reused build machine | Use a fresh, isolated machine for releases; do not share writable caches | Plant a marker in an experimental run; the release run must not see it |
| Broad role trust | Require exact `aud` and `sub`; protect the named branch or environment | Try from an experimental branch; it must be denied |
| Training code can reach signing | Sign and create provenance in an isolated builder or job | Request the signing identity from training; it must fail |
| Any signer accepted | Require the expected identity and issuer, then check source, ref and workflow | Offer a validly signed model from another workflow; reject it |
| Verified file differs from loaded file | Download once by digest, verify those bytes, load those same bytes | Move `latest` during the update; the loaded digest must not change |
| Timeout accepts the file | Reject the new model and keep the last verified one | Stop the verifier; no new model may load |
| Old signed model can return | Require the approved current version or a non-decreasing release number | Offer an older signed model; reject it unless rollback is authorized |
>
> Also restrict who can change the kiosk's policy, upload models or move release pointers.
>
> **3. Still unproven**
>
> - The model may behave badly because of poisoned training data or a harmful base model.
> - A compromised trusted source or builder can still produce evidence that passes.
> - [Inference] A kiosk that is already compromised can skip its own check.
> - A clean dependency scan covers only listed components and recorded flaws. [Inference] It should not be read as a test of model behavior.
>
> **The transferable chain:** limit who can act → control what enters the build → bind claims to a digest → check the expected origin → use exactly what was checked → refuse when you cannot check.
