---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Signatures] An attacker can overwrite both a release file and the public key used to verify it. Why is a passing check worthless?

A: The attacker can sign the new file with their own private key and substitute the matching public key.

Extra: Verification is only as trustworthy as the path that delivers the public key.

---

Q: [Ch08 / Signatures] How does signing differ from encryption in what it protects?

A: Signing makes changes detectable; encryption hides content.

Extra: Claims in a signed token can be read by whoever holds it.

---

Q: [Ch08 / Signatures] An attacker serves last year's genuine, signed, vulnerable release. Why does signature verification pass?

A: The old bytes and their signature are unchanged and still match.

Extra: A signature alone does not establish freshness; a policy has to check which release is acceptable.

---

Q: [Ch08 / OIDC Federation] A token from a shared CI issuer has a valid signature. Why is that not enough to grant your cloud role?

A: The issuer also signs tokens for other people's workloads, so you must restrict which subject is accepted.

Extra: The signature authenticates the claims; the trust condition decides whether that workload is yours.

---

Q: [Ch08 / OIDC Federation] In a workload token, what different questions do `sub` and `aud` answer?

A: `sub` says which workload the token is about; `aud` says which recipient it is meant for.

Extra: A correct audience says nothing about which repository requested the token.

---

Q: [Ch08 / OIDC Federation] A job has `id-token: write` for its deploy step, but also runs a third-party build tool. What can that tool do?

A: Request an OIDC token itself and attempt the role exchange.

Extra: The permission is granted to the job, not to one intended step.

---

Q: [Ch08 / OIDC Federation] The OIDC token has expired, but it was already exchanged. Can the cloud role session still work?

A: Yes, until the session's own expiry or until it is otherwise cut off.

Extra: The token and the session have separate lifetimes, and both are bearer credentials.

---

Q: [Ch08 / Trust Conditions] A role trusts `sub` with `StringLike: repo:acme/web*`. Which unintended kind of caller does this admit?

A: A sibling repository whose name starts with `web`, such as `acme/web-test`.

Extra: A trailing wildcard accepts every matching string, including names created later.

---

Q: [Ch08 / Trust Conditions] A role checks `aud` exactly but has no `sub` condition. What can another repository on the same issuer do?

A: Request a token with that audience and pass the check.

Extra: `aud` names the recipient, not the caller.

---

Q: [Ch08 / Trust Conditions] The accepted subject names `environment:prod`. What must you inspect to know which branches can reach the role?

A: The deployment branch rules on the `prod` environment.

Extra: An environment-based subject does not by itself prove the run came from `main`.

---

Q: [Ch08 / Trust Conditions] Both `aud` and `sub` use `StringEquals`. Why can the accepted job still end up with more power than the role's direct permissions suggest?

A: The role may be able to assume or modify something that leads to a stronger role.

Extra: Exact trust limits who gets in, not what they can become afterwards.

---

Q: [Ch08 / Trust Conditions] Why test a new trust policy with a wrong branch, pull request, sibling repository and wrong audience, not just the intended job?

A: A successful intended run cannot show that unintended contexts are denied.

Extra: An overly broad policy passes the positive test too.

---

Q: [Ch08 / Vulnerability Scans] A scanner reports zero CVEs for an image. What is the strongest conclusion you can draw?

A: No recorded flaw matched the component versions the scanner listed.

Extra: Unlisted components and unrecorded flaws never enter the comparison.

---

Q: [Ch08 / Vulnerability Scans] The image digest is unchanged, yet today's scan shows a new finding. Why is this expected?

A: The vulnerability database or matching data changed.

Extra: A scanner update can change results too; a scan is a dated comparison, not a property of the image.

---

Q: [Ch08 / SBOM] You have a complete SBOM for an image. Why can it not tell you who built the image?

A: An SBOM is a component inventory, not a record of origin.

Extra: Origin questions need provenance from a trusted builder.

---

Q: [Ch08 / Compromised Build] Source review and CVE scan both pass, but a moved action tag ran attacker code that edited the workspace. Which comparison was never made?

A: The built artifact against the reviewed source.

Extra: Reviewed source is only one input to the build.

---

Q: [Ch08 / Dependency Inputs] A build searches a private and a public package index with no exact version or hash. How can a public upload replace an internal package?

A: A same-named public package with a higher version can be selected.

Extra: Exact version and hash pinning fixes the bytes; it does not show they were trustworthy when pinned.

---

Q: [Ch08 / Build Isolation] Why can a trusted build be compromised by an earlier, less trusted job even when its own source is clean?

A: A shared cache or reused machine can carry the earlier job's writes into the trusted build.

Extra: Build machine state is an input to the artifact.

---

Q: [Ch08 / Build vs Release] A pipeline separates the build job from the credentialed release job. What does this not protect against?

A: A compromised build handing a malicious artifact to the release job.

Extra: The split protects the release credential, not the integrity of the image.

---

Q: [Ch08 / Digest Signing] Why sign an image digest instead of a tag?

A: A digest identifies exact content, while a tag can be moved to other content.

Extra: A signature on a digest does not follow the tag when it moves.

---

Q: [Ch08 / Digest Signing] A deploy job verifies `app:v2`, then deploys `app:v2` by tag. Where is the gap?

A: The tag can move between verification and pulling the image.

Extra: Resolve the tag once, then verify and deploy that same digest.

---

Q: [Ch08 / Expected Signer] An image has a cryptographically valid signature from an unexpected workflow identity. Admit or deny?

A: Deny.

Extra: Policy must match the expected identity and issuer, not merely confirm that someone signed.

---

Q: [Ch08 / Keyless Signing] In keyless signing, what connects the temporary signing key to the workflow's identity?

A: A short-lived certificate issued on the basis of the workflow's OIDC token.

Extra: The signing event is logged; a public log can expose repository and workflow names.

---

Q: [Ch08 / Signature Limits] A build step injects a payload before the image is signed. Why does correct signature verification still admit it?

A: The signature faithfully covers the already compromised content.

Extra: Valid means signed by the expected identity, not safe.

---

Q: [Ch08 / Provenance] What question does provenance help answer that a bare artifact signature does not?

A: How the artifact was produced, including claimed source and build inputs.

Extra: The claims are only as reliable as the builder that recorded them.

---

Q: [Ch08 / Provenance] A build script writes its own provenance and can also reach the signing identity. Why is the valid signature weak evidence of origin?

A: Compromised build code can write false claims and get them signed.

Extra: Provenance strength depends on isolating the recorder and signer from the build.

---

Q: [Ch08 / Provenance] A trusted builder's statement includes a value reported by the build job. Who should you treat as controlling that value?

A: The build job.

Extra: Passing through a trusted builder does not make a build-supplied value independently verified.

---

Q: [Ch08 / Provenance Matching] Provenance has a valid signature from the expected builder, but its subject digest differs from the image being deployed. Admit or deny?

A: Deny.

Extra: The statement describes a different artifact.

---

Q: [Ch08 / Shared Builder] A builder signs provenance for many repositories. Why is matching only the builder identity insufficient?

A: Another repository can obtain genuine provenance from the same builder, so source repository and ref must also match.

Extra: This is the shared OIDC issuer problem again: authentic does not mean yours.

---

Q: [Ch08 / Enforcement Point] Only the deploy job verifies signatures. How can an unsigned image still run?

A: Someone with permission to create workloads can submit a pod directly to the cluster.

Extra: A rule must sit on a path that every pod creation has to cross, such as admission.

---

Q: [Ch08 / Policy Logic] Signature and provenance are listed as alternative authorities. Why does this fail to require both?

A: Alternatives are joined by OR, so satisfying either one is enough.

Extra: In Sigstore policy-controller, authorities within a policy are OR, while all matching policies must pass.

---

Q: [Ch08 / Fail Closed] The verifier times out during pod admission. What result keeps the admission invariant intact?

A: The pod is refused.

Extra: Test this by stopping the verifier in a test cluster; this trades availability for enforcement.

---

Q: [Ch08 / Namespace Coverage] Enforcement is opt-in by namespace label. Why can a perfect image policy still miss an application?

A: Its namespace may lack the opt-in label.

Extra: Account for every unlabeled namespace, and restrict who can change the labels.

---

Q: [Ch08 / Policy Tampering] All deny tests pass, but deployers can edit the admission webhook. Why is the control not secure against them?

A: They can disable or weaken the rule before deploying.

Extra: Check permissions on policies, webhooks, namespaces and the verifier with `kubectl auth can-i`.

---

Q: [Ch08 / Admission Testing] Why must an admission test table include at least one image that should be admitted?

A: A broken policy that rejects everything would pass all the deny cases.

Extra: The positive case shows that the accept path actually works.

---

Q: [Ch08 / Runtime Check] Admission is configured correctly now. Why still compare running `imageID` digests with the release record?

A: Pods may be running that were never checked under the current rule.

Extra: For multi-platform images, compare index or platform digests at the same level.

---

Q: [Ch08 / Weave] A verified image is compromised through a runtime flaw. Why does verification not limit access to cloud resources?

A: The workload still holds its role and every access path that role can reach.

Extra: Admission verification controls what starts; isolation and IAM control the damage afterwards.
