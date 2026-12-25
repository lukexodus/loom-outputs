---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Capability Checks · Causal] A process writes to a file that ordinary permission rules already let it write. Why is no capability needed?
A: Capabilities come into play when ordinary rules would refuse the operation.
Extra: A capability is a specific slice of root's power to get past particular checks, not a ticket needed for every action.

---

Q: [Ch2 / User Namespaces · Boundary] A process holds every capability inside a child user namespace. Can it use them on a resource belonging to the parent namespace?
A: No. Those capabilities do not reach the parent's resources.
Extra: A capability check is made against a specific target, so holding the name is not enough.

---

Q: [Ch2 / UID 0 · Transfer] A container runs as host UID 0 with no capabilities and a writable host mount. Why can it still change a root-owned, owner-writable host file?
A: It passes the ordinary permission check as the file's owner, so no capability is required.
Extra: This assumes no user namespace remapping and no other layer, such as MAC policy, refusing the write.

---

Q: [Ch2 / Privileged Containers · Boundary] A manifest has both `drop: ["ALL"]` and `privileged: true`. Can you rely on the drop list?
A: No. `privileged: true` removes the protection you expected from it.
Extra: Read the running process's capability mask instead of inferring it from the drop list.

---

Q: [Ch2 / Non-root Capabilities · Contrast] In Kubernetes, how does "non-root can hold a capability" differ from "`capabilities.add` gives non-root that capability"?
A: The first is true. The second normally fails to put it in the non-root process's effective set.
Extra: Delivery at launch needs a mechanism such as ambient or file capabilities.

---

Q: [Ch2 / Runtime Defaults · Transfer] A manifest contains no capability settings. What should you expect the container to have: nothing, or something else?
A: The runtime's default capability list.
Extra: Silence in the manifest means "use defaults," so set `drop: ["ALL"]` first and add back explicitly.

---

Q: [Ch2 / Mask Decoding · Application] A mask is `0000000000000400`. Which capability number is on?
A: 10 (`CAP_NET_BIND_SERVICE`).
Extra: The `4` is at digit index $d=2$ from the right and is bit $p=2$, so $n = 4d+p = 10$.

---

Q: [Ch2 / Mask Decoding · Contrast] Which grants more capabilities: `0000000080000000` or `0000000000000007`?
A: `0000000000000007`, with three, against one.
Extra: Count the bits that are on. The numeric size of the mask says nothing about the count.

---

Q: [Ch2 / Verification · Transfer] A review says a service is hardened because its YAML drops all capabilities. What single observation could prove the claim wrong?
A: A capability outside the approved list in the service process's `CapEff`.
Extra: Read `/proc/<pid>/status` for the actual service PID, because a different shell may hold a different set.

---

Q: [Ch2 / Capability Sets · Contrast] A capability is in Permitted but not in Effective. What can the process do that it could not if the capability were absent from both?
A: Raise it into Effective and then pass the check.
Extra: Lowering an Effective bit is a reversible off switch while Permitted still holds it.

---

Q: [Ch2 / Capability Sets · Contrast] Permitted and Bounding both limit privilege. What is the difference in what they limit?
A: Permitted limits what the process may switch on now. Bounding limits what later launches can gain.
Extra: Bounding is a ceiling on launches, and being listed there does not make a capability usable now.

---

Q: [Ch2 / Ambient vs Inheritable · Transfer] A non-root process launches an ordinary program, and the new program must have a capability in Effective. Which set delivers it: Inheritable or Ambient?
A: Ambient.
Extra: Inheritable is carried across the launch but is inert by itself for an ordinary program.

---

Q: [Ch2 / UID 0 at Launch · Causal] A UID 0 process has an empty Effective set. Why can an ordinary program launch give the new program capabilities again?
A: For root, the launch builds Permitted and Effective from $\text{Inh} \cup \text{Bnd}$.
Extra: Checking only `CapEff` misses the sources that can refill it.

---

Q: [Ch2 / Launch Privilege · Contrast] A set-user-ID root binary and a binary with file capabilities both raise privilege. Which one changes the effective UID?
A: The set-user-ID root binary. File capabilities alone add specific capabilities without changing the UID.
Extra: `ls -l` does not show file capabilities, so a normal-looking mode can hide them.

---

Q: [Ch2 / Bounding Set · Boundary] The bounding and inheritable sets are empty, and a non-root user runs a set-user-ID root binary with no file capabilities. Can the effective UID still become 0?
A: Yes, unless something else blocks it, such as `no_new_privs` or a `nosuid` mount.
Extra: The bounding set limits capabilities gained, not the change of UID.

---

Q: [Ch2 / `no_new_privs` · Application] A process with `no_new_privs` starts a child, which runs a set-user-ID root binary. What happens to the UID gain?
A: It is ignored.
Extra: The flag is one-way and inherited, so the child cannot clear it.

---

Q: [Ch2 / Seccomp Rules · Application] A rule names a call and allows it under an argument condition. The call is made, but the condition is false and no other rule matches. What decides?
A: The default action.
Extra: A rule applies only when both the name matches and its conditions are true.

---

Q: [Ch2 / Seccomp Outcomes · Contrast] How do `ERRNO` and `KILL_PROCESS` differ in what happens to the program?
A: With `ERRNO` it continues with an error. With `KILL_PROCESS` it ends.
Extra: In both cases the requested call does not run.

---

Q: [Ch2 / Seccomp `ALLOW` · Boundary] A profile allows a call, but the call fails. Is that a contradiction?
A: No. `ALLOW` only passes it on to normal kernel handling.
Extra: Capability, permission, or policy checks can still refuse it.

---

Q: [Ch2 / Seccomp Arguments · Transfer] Can a seccomp argument condition allow opening only files under `/data`?
A: No. It compares argument numbers and cannot read the path text behind an address.
Extra: A path restriction needs another mechanism, such as a path-based MAC rule.

---

Q: [Ch2 / Seccomp Coverage · Transfer] An allow-by-default profile blocks `open`. Why is "this container cannot open files" unjustified?
A: A sibling call such as `openat` may still get through.
Extra: A rule covers the call names it lists, not every route to the same effect.

---

Q: [Ch2 / Tracing · Causal] Why can a deny-by-default profile built from one successful trace break the program later?
A: Branches that did not run may need calls the trace never recorded.
Extra: Retrace and retest after changing the program, a library, the image, or the processor.

---

Q: [Ch2 / Probes · Application] A forbidden call fails under your new profile. What control must you run before crediting the profile?
A: Run the same call without the filter and confirm it succeeds.
Extra: Otherwise something else may have caused the refusal.

---

Q: [Ch2 / MAC · Causal] Why can't a file's owner use `chmod` to relax a MAC refusal?
A: `chmod` edits file permissions, not the administrator's LSM policy.
Extra: Both must allow the operation.

---

Q: [Ch2 / Path vs Label · Contrast] A second hard link exposes a protected file at a new path. Why might a path block list miss it while a label-based rule still applies?
A: The path rule judges the path used. The label rule judges the process and target labels, which the new path does not change.
Extra: This depends on the new path not being covered by the block list.

---

Q: [Ch2 / Profile Loading · Transfer] A PodSpec names the correct AppArmor profile. What must also be true on the node where it runs?
A: The node must have that profile loaded.
Extra: The manifest refers to a profile; naming it does not install it.

---

Q: [Ch2 / AppArmor Scope · Boundary] The Pod-level and container-level AppArmor settings name different profiles. Which applies to that container?
A: The container-level setting.
Extra: Inspect each container, because the Pod-level value may not describe all of them.

---

Q: [Ch2 / Denial Logs · Boundary] An operation fails and no policy denial appears in the node's audit log. Have you ruled out MAC?
A: No. Some policy refusals are silent.
Extra: An explicit AppArmor `deny` may refuse without logging.

---

Q: [Ch2 / Which Layer · Causal] Why is an error code alone not enough to identify the control that refused a call?
A: Different controls can produce the same error.
Extra: Treat the code as a clue, then inventory each layer's requested and live settings.

---

Q: [Ch2 / Layered Refusal · Transfer] You add the missing capability in a test copy, but the operation still fails. Why doesn't this prove the capability was irrelevant?
A: Another layer may also refuse it, and every applicable check must allow it.
Extra: Predict all possible refusals, then change one thing at a time.

---

Q: [Ch2 / Coupled Changes · Boundary] Why might adding a capability change more than the capability check?
A: The runtime's default seccomp filter may widen along with it.
Extra: Compare the live filtering behavior too, since one manifest edit can change two layers.

---

Q: [Ch2 / Isolation · Contrast] A container has no capabilities, a strict seccomp profile, and a MAC profile. What key boundary does a VM provide that this still lacks?
A: A separate guest kernel.
Extra: These controls narrow access to the shared host kernel, which also enforces them.
