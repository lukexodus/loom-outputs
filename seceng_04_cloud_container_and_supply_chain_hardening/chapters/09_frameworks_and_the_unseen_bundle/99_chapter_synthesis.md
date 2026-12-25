## Chapter 9 Synthesis: Frameworks and the Unseen Bundle

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    C["Contract: what must keep working"] --> I["Inventory the bundle"]
    I --> N["Resolve names, defaults and triggers"]
    I --> ID["Record each identity and how it is proved"]
    N --> E["Transcribe facts into edges<br/>precondition, action, gain, evidence"]
    ID --> E
    S["Choose starts and targets<br/>assume breach"] --> P["Search until the worklist is empty"]
    E --> P
    ZT["Zero trust lens<br/>does location or name grant access?"] --> E
    SL["SLSA lens<br/>what does the build guarantee, and what not?"] --> E
    P --> R["Paths ranked by damage, then effort"]
    P --> U["Unknowns and assumed edges stay open"]
    R --> CUT["Small cut set covering every traced path"]
    R --> B2["Second, different barrier on severe paths"]
    CUT --> H["Harden: replacement first, then removal"]
    B2 --> H
    H --> V1["Positive control: required behavior succeeds"]
    H --> V2["Attack probe: fails for the intended reason"]
    V1 --> REC["Record versions, residual risk, recheck triggers"]
    V2 --> REC
    U --> REC
    REC -->|"something changes"| I
```

**The chain in one sentence:** you cannot trace what you have not inventoried, cut what you have not traced, or trust a cut you have not probed.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask… | Use B when you ask… | Failure if confused |
| --- | --- | --- | --- |
| **A:** Proving identity / **B:** Granting permission | Who is this, and what evidence shows it? | What may this identity do to this resource, in this context? | A genuine but over-powered workload is treated as safe. |
| **A:** Network location / **B:** Identity boundary | Can I *narrow* who reaches this? | Who is allowed, based on checked evidence? | An `OR office_network` branch hands access to any foothold there. |
| **A:** SLSA Build L2 / **B:** Build L3 | Did the platform write and sign the record? | Can a run corrupt the signer or another run? | Signed provenance is read as proof of an untampered build. |
| **A:** Provenance check / **B:** Vulnerability scan | Where and how was this built? | Does it contain known flaws? | Neither one shows that the source or inputs were trustworthy. |
| **A:** Lockfile or digest / **B:** Review and trust decision | Is this the same content as before? | Should we run this content at all? | A malicious version gets pinned faithfully. |
| **A:** Container / **B:** Separate machine or VM | Is the process given a restricted view? | Is the kernel separate? | Separate namespaces are counted as a wall. |
| **A:** Cut / **B:** Second barrier | Which link must each path lose? | What still blocks the path if that cut is undone? | Two copies of the same mechanism fail together. |
| **A:** Admission rule / **B:** Fixing running workloads | What may be created or changed from now on? | What is already running? | An old privileged pod survives the new policy. |
| **A:** "No path found" / **B:** "No path exists" | What did this search, with these facts and starts, find? | (Rarely claimable from a file review.) | Silence is reported as safety. |

### Interleaved Practice Set

The configurations below use simplified, invented syntax. Judge them by the effects stated.

> [!question] 1. The preview comment  
> The runner is kept and reused between jobs.
>
> 
>
```yaml
# release.yml
triggers:
  - push: { branch: main }
  - comment: { text: "/preview", who: anyone }
runner: shared
job:
  token: true   # subject is "workflow:release:branch:main" on EVERY trigger
  steps:
    - checkout: pr_head_if_comment_else_main
    - run: make build
    - publish: registry.example/web:latest
```
>
> 
>
```json
{"role": "publisher", "allow_subject": "workflow:release:branch:main"}
```
>
> 
>
```yaml
# deploy.yml
image: registry.example/web:latest
runs_as: orders-role   # reads and writes the orders database
```
>
> Trace a path from a stranger to the orders database. Which edges are proven, and which are assumed?

> [!check]- Answer & Why
>
| # | Precondition | Action | Gain | Status |
| --- | --- | --- | --- | --- |
| 1 | Anyone may comment | Open a PR and comment `/preview` | The release job checks out their code | Shown (`triggers`, `checkout`) |
| 2 | The job runs `make build` | Edit the Makefile | Code execution inside the job | Shown |
| 3 | The job can get a token, and the subject matches | Exchange the token | The `publisher` role | Shown (`token`, trust rule) |
| 4 | `publisher` can push images | Move `latest` | Control of the deployed image | **Assumed**: role permissions are not shown |
| 5 | The deploy pulls `latest` again | Wait for a restart or redeploy | Code running as `orders-role` | **Conditional** on when it pulls |
>
> **Why:** `branch:main` in the subject describes the workflow's name, not where the code came from. List every trigger that can run under that name.
>
> **Also open:** the runner is reused, so injected code might persist and affect a later legitimate release. Deleting the `publish` step is not a cut, because the attacker's code already holds the job's authority.
>
> **Cut:** contributor code runs in a separate job with no token, on a disposable runner. Release triggers only from main. **Second barrier:** deploy by digest and verify the expected signer and source.

> [!question] 2. "We are L3, so we are done"  
> A team's hosted platform signs provenance. Runs are isolated from each other, and build steps cannot read the signing key. The build script runs `curl https://tools.example/install.sh | sh`. Deployment checks for valid provenance from this platform, and **admits the image if the verifier times out**.
>
> What can they claim, and what two weaknesses remain?

> [!check]- Answer & Why  
> **Claim:** the platform properties described are consistent with Build L3. Confirming the level still needs evidence about the platform itself. Finish the sentence: *"This is Build L3, which does not address a malicious or changed input fetched by the build."*
>
> 1. **Mutable remote script:** whoever controls that URL can inject code. The provenance and signature will be genuine, because the platform really did build it.
> 2. **Fail-open check:** an attacker who can cause or wait for a timeout gets an image admitted without verification.
>
> **Fixes:** fetch the tool by a reviewed, verified digest, and reject on verifier error. Also check the expected source repository and release trigger, not only "our platform signed it."

> [!question] 3. Exact names, two doors  
> The `ci-deployer` identity has these grants, all on exact resource names:
>
> - `lambda:CreateFunction` and `lambda:InvokeFunction` on `report-*`
> - `iam:PassRole` on `report-role` and `data-admin`
> - `lambda:UpdateFunctionCode` on `report-fn` and `nightly-export`
>
> `nightly-export` already runs on a schedule as `data-admin`. Lambda is allowed to assume both roles. The deployer must keep creating and updating report functions.
>
> A colleague proposes removing `PassRole` on `data-admin`. Is that enough? Choose the cuts and probes.

> [!check]- Answer & Why  
> **Not enough.** There are two paths:
>
> - **New compute:** pass `data-admin` to a new `report-*` function, then invoke it.
> - **Existing compute:** replace the code of `nightly-export` and let the schedule run it. No `PassRole` or `InvokeFunction` is needed.
>
> **Cuts:** remove `PassRole` on `data-admin` **and** `UpdateFunctionCode` on `nightly-export`. Give any legitimate export releases to a separately trusted pipeline first.
>
> **Second barrier:** a permissions boundary on the deployer that explicitly denies both actions. The deployer must be unable to change or remove that boundary.
>
> **Probes, in a test copy:**
>
| Probe | Expected |
| --- | --- |
| Update `report-fn`, and create a report function with `report-role` | Succeeds |
| Create a `report-*` function passing `data-admin` | Access denied |
| Update `nightly-export` with harmless code | Access denied |
>
> Check that each denial is an authorization error, not a typo or a missing resource. Also inspect existing `report-*` functions that already use `data-admin`, since the new restrictions do not change them.

> [!question] 4. The probe "failed"  
> After adding an admission rule against privileged pods, an engineer submits a privileged test pod. It is rejected with `error parsing YAML: bad indentation`. The ticket is closed. A privileged `log-agent` pod has been running for months, and its access token was found printed in shared logs.
>
> What is wrong with closing the ticket?

> [!check]- Answer & Why
>
> - **The probe was broken.** A parse error happens before the rule can show anything. Submit a valid manifest and confirm the rejection cites the intended rule.
> - **No positive control.** A valid unprivileged pod must be accepted.
> - **The running pod is untouched.** Admission judges incoming requests. Replace `log-agent` with a least-privilege version, confirm logging still works, then remove the old one.
> - **The leaked token may still be valid.** Revoke or rotate it, and check how it was used. Stop it being printed again.
> - **Hardening is not VM isolation.** Even the new pod shares the node's kernel.
>
> **Record** the versions tested, and recheck when the rule, the workload or the cluster's enforcement changes.

### Novel Transfer Challenge

> [!question] The warehouse robot update line  
> You have never seen this system. `pool-a` and `pool-b` are separate machines, and each `release` run gets a fresh one.
>
> 
>
```yaml
# stagehand.yml
jobs:
  check:
    runs_on: pool-a
    when: [any_submission]        # anyone may submit
    cache: { key: deps, mode: read-write }
    steps: ["run: submitter/tests.sh"]
  release:
    runs_on: pool-b
    when: [merge_to_main]
    cache: { key: deps, mode: read-write }
    steps: ["run: build --use-cache"]
    sign: platform                # steps cannot read the key
robots:
  accept: { signed_by: platform }
  support_shell:
    allow_if:
      any_of:
        - source_net: office
        - cert: support-team
```
>
> 1. Trace the paths to control of a robot, and mark assumptions.
> 2. Finish the SLSA sentence.
> 3. Choose cuts, a second barrier and probes.
> 4. Name what remains unknown.

> [!check]- Answer & Why  
> **1. Paths**
>
> - **A, supply chain:** submit → `tests.sh` runs → poisons cache `deps` → `release` reads it → platform signs the result → robots accept it. This assumes that the same key means the same cache across pools. Confirm that default.
> - **B, support access:** foothold on the office network → `support_shell` allows it without a certificate → robot control.
>
> Separate, fresh machines do not help with path A, because the state travels through the cache.
>
> **2. SLSA:** if the cache really is shared, one run can influence another, so this **does not meet Build L3**. It could be at most L2, assuming the platform generates and signs provenance, which `sign: platform` alone does not prove. *"This is at most Build L2, which does not address cache poisoning during the build."*
>
> **3. Cuts**
>
| Path | Cut | Second barrier | Probe that can fail | Positive control |
| --- | --- | --- | --- | --- |
| A | Give `check` its own cache that `release` never reads | `release` verifies every cached dependency against reviewed lockfile digests | `check` writes a harmless marker; `release` must not see it. Separately, plant a mismatched test dependency; the build must reject it | `release` builds with valid cached dependencies |
| B | Require the support certificate; office location may only be an *additional* condition | A different control, such as time-limited approval enforced by the robot | From the office without a certificate: refused | Approved support staff can still connect |
>
> Run the marker probe on the old configuration in a test copy. If it cannot see the marker there, the probe proves nothing. Test each barrier on its own, since the first can hide whether the second works.
>
> **Also clean up:** purge the old cache, and identify and rebuild releases that may have consumed it. Changing the YAML does not fix firmware already on robots.
>
> **4. Unknowns**
>
> - What `check` can reach by default: tokens, secrets, network.
> - Who can approve a merge to main, and who can edit `stagehand.yml`.
> - Whether robots reject updates when verification errors, and whether they accept older signed firmware.
> - How support certificates are issued and revoked.
> - What the support shell lets a user do, and what one robot can reach.
>
> **Why this transfers:** no familiar product name was needed. You asked who can write shared state, who trusts it, and which identity or signature the result receives.
