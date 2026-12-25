---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch09]
status: draft
---

Q: [Ch09 / Zero Trust] An IAM policy allows a request if it has a valid role OR comes from the office network. Why does this break zero trust?
A: The network branch grants access by itself, so any foothold in that location inherits it.
Extra: Location may narrow access (an AND condition) but should never grant it.

---

Q: [Ch09 / Zero Trust] A breached service authenticates with its own genuine identity. Why can explicit verification still fail to contain it?
A: If that identity has broad permissions, its abusive requests are still authorized.
Extra: Authentication proves who is asking; narrow authorization limits what a breached caller can do.

---

Q: [Ch09 / Zero Trust] How do you apply "assume breach" to one workload during a review?
A: Treat it as a foothold, compute what it can reach, and cut what its job does not need.
Extra: The exercise is about blast radius, whether or not you think that workload is likely to be breached.

---

Q: [Ch09 / Escalation] A role can pass an admin role and launch compute, with every action and resource named exactly. Why is it still a possible path to admin?
A: It may launch code that runs as the admin role.
Extra: It stays "possible" until trust policy, conditions, and the ability to run chosen code are checked.

---

Q: [Ch09 / Escalation] A subject can create pods in a namespace but cannot read a privileged ServiceAccount's token. What edge must you still check?
A: Whether it can start a pod that runs as that ServiceAccount and use its token from inside.
Extra: Permission over compute can become permission over the identity that compute runs as.

---

Q: [Ch09 / SLSA] What does Build L2 guarantee about provenance that L1 does not?
A: A hosted build platform generates and signs it.
Extra: At L1 there is a record, but it may be incomplete or easily forged.

---

Q: [Ch09 / SLSA] Build L2 vs L3: what additional threat does L3 address?
A: Build steps interfering during the build, by reaching signing material or affecting other runs.
Extra: L2 mainly protects provenance from tampering after the build.

---

Q: [Ch09 / SLSA] A job script writes its own provenance and signs it with a key the job can read. Why does the valid signature not establish L2?
A: The provenance was produced by the job, not by the build platform.
Extra: Signed does not mean platform-generated.

---

Q: [Ch09 / SLSA] A mutable build action runs injected code inside a job holding the release identity. Why can signature verification still pass?
A: The legitimate identity signs whatever that compromised job produced.
Extra: A signature shows who signed, not that the inputs or content were trustworthy.

---

Q: [Ch09 / SLSA] Every dependency is pinned by a lockfile with hashes. What question remains unanswered?
A: Whether the pinned code is safe.
Extra: A lockfile fixes identity, not intent.

---

Q: [Ch09 / SLSA] Why can pipeline YAML disprove Build L3 more easily than prove it?
A: One visible exposure of signing material to build steps refutes it, but proof also needs platform isolation the YAML cannot show.
Extra: An absent weakness in one file is not evidence of a platform guarantee.

---

Q: [Ch09 / Inventory] A pod spec has no `automountServiceAccountToken` field. Why must you not record "no token"?
A: The default mounts one unless the pod or its ServiceAccount disables it.
Extra: Look up the default before writing "none".

---

Q: [Ch09 / Inventory] A cloud trust rule accepts only the subject for branch `main`. Why is this not yet proof that only reviewed `main` code can get the role?
A: Other triggers can run under that subject and may process outside input, so each one must be checked.
Extra: For example, `issue_comment` or `workflow_run` jobs can run in the default branch's context.

---

Q: [Ch09 / Inventory] Each file in a deployment bundle passed its own review. What has not yet been reviewed?
A: The links between files, such as which job's subject matches which role and what that role can change.
Extra: Paths often cross file boundaries, so per-file passes do not compose into a bundle pass.

---

Q: [Ch09 / Inventory] An unfamiliar platform uses a security keyword you have never seen. How do you assess it?
A: Determine what it changes about a process or a request.
Extra: Translate by effect; new syntax does not imply a new security model.

---

Q: [Ch09 / Chaining] Why can several low-severity static settings combine into a severe path?
A: They hold at the same time, so the gain from one can satisfy the precondition of the next.
Extra: Rate the chain by what its end reaches, not by its individual findings.

---

Q: [Ch09 / Chaining] One edge in your attack path depends on a setting not present in the bundle. How should the report treat it?
A: Keep the edge, label it assumed, and leave it open until evidence closes it.
Extra: Silently dropping it or treating it as proven both overstate what you know.

---

Q: [Ch09 / Chaining] Path A takes five automatic steps; Path B takes two steps but needs a maintainer's approval. Why can't step count rank their effort?
A: Effort depends on what each step requires of the attacker, not on how many there are.
Extra: Rank by damage first, then effort.

---

Q: [Ch09 / Chaining] Two workloads sit in separate namespaces on one node. Which assumption of isolation is wrong?
A: That they are on separate machines; they share the node's kernel.
Extra: Namespaces and hardening narrow access but do not give VM-grade isolation.

---

Q: [Ch09 / Isolation] A container runs as part of a CI job and mounts the host's container runtime socket. Why does "it's in a container" offer little protection?
A: Control of the socket lets it command the runtime and typically take over the host.
Extra: Check mounts and privileges, not just the presence of a container.

---

Q: [Ch09 / Cuts] Why can one well-chosen change break several attack paths?
A: The paths share a link, and removing it severs each path that depends on it.
Extra: Shared links are candidates for a small cut set, provided every traced path still loses at least one link.

---

Q: [Ch09 / Cuts] You fix only the first link of a path by blocking its entry trigger. How can the path survive?
A: A different or later entrance can join it beyond your fix.
Extra: Severe paths warrant a second barrier deeper in the chain.

---

Q: [Ch09 / Cuts] What makes a second barrier on a severe path independent enough to count?
A: It uses a different mechanism that still blocks the path if the first is undone.
Extra: Two settings that fail through the same mistake are one barrier in practice.

---

Q: [Ch09 / Cuts] A new admission rule rejects privileged pods. Why might a privileged pod still be running?
A: Admission judges incoming requests; it does not evict pods already admitted.
Extra: Existing workloads need their own fix and verification.

---

Q: [Ch09 / Cuts] A NetworkPolicy is accepted by the cluster. Why is that insufficient evidence that traffic is blocked?
A: It has effect only if the network layer enforces it.
Extra: Verify with a connection probe, not just by reading the object.

---

Q: [Ch09 / Verification] Why should an attack probe be run against the old, vulnerable configuration as well?
A: To show that the probe can detect the weakness.
Extra: A probe that can never report failure proves nothing when it passes.

---

Q: [Ch09 / Verification] An attack probe times out after hardening. What must you rule out before crediting the new boundary?
A: That the probe itself, its target, or an unrelated outage caused the failure.
Extra: A positive control on the same route separates "blocked" from "broken".

---

Q: [Ch09 / Verification] All attack probes now fail, but the service no longer completes its required requests. Why is hardening not done?
A: Success requires required behavior to work and attack paths to fail on the same versions.
Extra: A crashed service is not a secured service.

---

Q: [Ch09 / Verification] You want to remove a permission that a running job still uses. What must happen before removal?
A: A working replacement for the required behavior must be in place and tested.
Extra: Cutting first trades a security finding for an outage and invites a rushed rollback.

---

Q: [Ch09 / Verification] A leaking path has been closed. Why might the attacker still have access?
A: Credentials already leaked can stay valid until revoked or expired.
Extra: Fixing the path forward does not undo what already left through it.

---

Q: [Ch09 / Verification] Why does a corrected file in the repository not close a finding?
A: The live system may not have applied it or may differ from it.
Extra: Probe the deployed version and record which version was tested.

---

Q: [Ch09 / Verification] Deployment checks a signature but proceeds when the verification service is unreachable. What property is missing?
A: Fail-closed behavior.
Extra: A check that can be skipped by breaking it is not a reliable barrier.

---

Q: [Ch09 / Trace] You have found one critical path. Why must you continue searching the worklist?
A: Severity sets priority, not completeness.
Extra: Stopping at the first critical path leaves other routes to the target uncut.

---

Q: [Ch09 / Trace] A search returns no path from a fork PR to administrator. What must accompany that statement?
A: What was searched and what was not, including the facts and starting points used.
Extra: An empty result is only as strong as the graph behind it.

---

Q: [Ch09 / Recheck] Last month's probes passed. Why do they need recheck triggers?
A: Later changes to code, permissions, or platform can invalidate the result.
Extra: A passing probe is evidence about the versions tested, not a permanent guarantee.
