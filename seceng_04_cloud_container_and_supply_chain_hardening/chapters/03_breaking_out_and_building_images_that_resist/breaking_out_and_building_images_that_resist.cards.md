---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Breakout Path] Why does "no vulnerable software found" fail to show that a container cannot break out?
A: Access granted by configuration, such as a mount, socket or capability, can be enough on its own.
Extra: Each feature can work exactly as designed and still hand the container control of the host.

---

Q: [Ch3 / Breakout Path] A pod has a `hostPath` mount and `runAsUser: 0`. What identity question decides its access to root-owned host files there?
A: Whether the container's UID 0 is the node's UID 0 on that mount.
Extra: User-namespace or mount ID mapping can make the same in-container number mean a different host identity.

---

Q: [Ch3 / Breakout Path] A process shows `NoNewPrivs: 0`. Why inventory set-UID and file-capability programs?
A: Executing one may give the process a higher UID or more capabilities.
Extra: `NoNewPrivs: 1` stops `execve` from granting new privilege, but does not remove privilege already held.

---

Q: [Ch3 / Breakout Path] A team removes the tool used in a breakout demo. Why is that not yet a cut?
A: The attacker may be able to supply the same tool or do the operation another way.
Extra: A durable cut removes the access or permission the operation depends on.

---

Q: [Ch3 / Breakout Path] You find a token inside a pod. What determines whether it extends the attack path?
A: What accepts the token, with what permissions, and whether the attacker can use it from somewhere that service is reachable.
Extra: A credential that can be carried elsewhere need not be used from the pod itself.

---

Q: [Ch3 / Breakout Path] You claim a path is cut and the attack probe now fails. What else must still succeed?
A: The legitimate control action.
Extra: Together with an earlier successful attack probe, this separates a real cut from a broken test or workload.

---

Q: [Ch3 / Control Sockets] Why does mounting a runtime socket read-only not stop container-control requests?
A: Read-only blocks filesystem changes, not connecting to the socket and sending commands.
Extra: A root daemon performs the request under its own identity, so access can amount to host root.

---

Q: [Ch3 / Control Sockets] A container has no network but has a path-based runtime socket mounted. Can it still command the daemon?
A: Yes, if it has permission to connect, because the socket is reached through the filesystem.
Extra: Linux abstract-namespace sockets differ: they are scoped by network namespace.

---

Q: [Ch3 / Host Mounts] What additional condition turns a writable host path into host code execution?
A: The host, or something privileged on it, must run or trust what the container can write.
Extra: Writability gives the change; the host's use of that content gives the control.

---

Q: [Ch3 / Host Mounts] A sensitive host directory is mounted read-only. What main risk remains?
A: Disclosure of secrets that let the attacker authenticate as someone else.
Extra: That identity may have write access elsewhere, so reading can lead to writing.

---

Q: [Ch3 / Host Mounts] Why does a private mount namespace not protect a bind-mounted host directory from changes?
A: The mount list is separate, but the underlying filesystem object is the same.
Extra: A permitted write through either view changes what the other sees.

---

Q: [Ch3 / Host Mounts] All capabilities are dropped. Why might UID 0 still modify root-owned files on a writable host mount?
A: Ordinary owner permissions still grant access when it is the host's UID 0 on that mount.
Extra: Dropping capabilities removes special powers, not ownership.

---

Q: [Ch3 / Capabilities] Why does `SYS_PTRACE` become much more dangerous with a shared host PID namespace?
A: Host processes become nameable targets that the capability may let the container inspect and control.
Extra: This requires the capability to be valid over the target and no other layer to refuse.

---

Q: [Ch3 / Namespaces] With host PIDs and host UID 0 but no `SYS_PTRACE`, what risk remains?
A: Seeing host processes and signalling those that the permission check allows.
Extra: Matching UIDs can permit signals, `CAP_KILL` widens the reach, and another layer may still refuse.

---

Q: [Ch3 / Capabilities] Why can `SYS_MODULE` in the host's user namespace defeat a container's other isolation?
A: It can add code to the shared kernel, which is what enforces that isolation.
Extra: The kernel must accept the module; signature enforcement or lockdown can refuse it.

---

Q: [Ch3 / Capabilities] Why is a read-only bind mount a weak boundary against a process with effective `SYS_ADMIN`?
A: The process may be able to remount it writable.
Extra: Locked mounts, seccomp or MAC policy can still refuse the operation.

---

Q: [Ch3 / Privileged Mode] How does privileged mode differ in kind from only adding every capability?
A: It also removes other guards: seccomp, MAC confinement and device restrictions.
Extra: Capabilities grant permission, while those other layers could otherwise still refuse the operation.

---

Q: [Ch3 / Privileged Mode] How can host device access plus `SYS_ADMIN` become host code execution?
A: Mount the host disk, then write content that the host later runs.
Extra: This assumes a shared-kernel runtime where the capability and device access are valid for the host disk.

---

Q: [Ch3 / Privileged Mode] How does a writable cgroup v1 release-agent route differ from a host-disk route?
A: It asks the host kernel to run a program, without first mounting the host disk.
Extra: The mechanism is specific to cgroup v1 and still depends on the needed access and permissions.

---

Q: [Ch3 / Privileged Mode] When does keeping one guard in place break a particular breakout chain?
A: Only when that guard refuses a step the chain actually requires.
Extra: Review note: the unit's "any one retained guard" wording is too broad; device restrictions do not stop a route that never opens a device.

---

Q: [Ch3 / Privileged Mode] What changes about the reach of `privileged` under a VM-backed runtime?
A: It normally applies against a guest kernel, not directly against the real host kernel.
Extra: Devices or host paths deliberately shared into the VM can still expose host resources.

---

Q: [Ch3 / Build Context] A pipeline writes a credential file into the context before `COPY . .`. What keeps it out of that step?
A: An ignore rule that matches it, or keeping it outside the build context.
Extra: Inspect the context after earlier pipeline steps, including hidden files, not only the clean source checkout.

---

Q: [Ch3 / Build Context] Why might `*.pem` in `.dockerignore` miss `config/key.pem`?
A: The pattern matches only at the context root; `**/*.pem` covers nested folders.
Extra: This differs from the recursive behaviour many people expect from `.gitignore`.

---

Q: [Ch3 / Containerfile Identity] A Containerfile has no `USER`. What determines the default user?
A: The base image's configuration; if it sets none, expect UID 0.
Extra: The launcher can override this default either way.

---

Q: [Ch3 / Containerfile Identity] `USER 10001` has no matching passwd entry and no group. What GID should you expect?
A: GID 0.
Extra: Set both values, such as `USER 10001:10001`, to avoid an unintended root group.

---

Q: [Ch3 / File Ownership] Why keep program files root-owned when the application runs as non-root?
A: So a compromised process cannot modify its own code, given no other write permission.
Extra: `COPY` defaults to 0:0; using `--chown` for the app user can remove this protection.

---

Q: [Ch3 / Layer Secrets] Why does deleting a secret in a later build step not remove it from the image?
A: The earlier layer that saved it is still part of the image.
Extra: Deletion hides the file in the combined view without erasing the earlier bytes.

---

Q: [Ch3 / Build Secrets] Why use a secret mount instead of a build argument for a token?
A: The mounted secret file is not saved, while a used build argument can appear in image history.
Extra: The step can still leak the mounted secret by copying, printing or sending it.

---

Q: [Ch3 / Leaked Secrets] A real token was pushed inside an image layer. What action ends its usefulness?
A: Revoke it.
Extra: Rebuilding or deleting a tag cannot recall copies someone may already have.

---

Q: [Ch3 / Secret Probes] A canary string is not found in an image. What has the probe established?
A: Only that this exact string was not found in the places searched in this image.
Extra: Transformed copies, other secrets, unsearched metadata and other images need separate checks.

---

Q: [Ch3 / Tags and Digests] What is the essential difference between referencing a base by tag and by digest?
A: A tag can be re-aimed; a digest names specific content.
Extra: A precise-looking tag is fixed only if something outside your Containerfile prevents moving it.

---

Q: [Ch3 / Tags and Digests] A base is pinned by full digest. Why is that not evidence that it is safe?
A: The digest identifies the content but does not evaluate it.
Extra: A pin also keeps old vulnerabilities until you deliberately update it.

---

Q: [Ch3 / Reproducibility] Why can two builds from the same base digest produce different images?
A: Later build inputs or outputs can differ, such as newly downloaded packages or timestamps.
Extra: Pinning the base fixes only that one input.

---

Q: [Ch3 / Multi-stage Builds] Why use separate build and final stages when building requires compilers?
A: The final image can receive the needed artifacts without the build tools.
Extra: A smaller image does not by itself limit the process's permissions or mounts.

---

Q: [Ch3 / Hardened Runtime] A program fails after hardening. What should you do before loosening a setting?
A: Identify which layer refused which operation.
Extra: This allows a narrow fix instead of removing unrelated protections.

---

Q: [Ch3 / Runtime Evidence] Why is `CapEff: 0` insufficient evidence that capabilities were dropped?
A: The bounding set, `CapBnd`, may still allow capabilities to be gained at execution.
Extra: A non-root process can have an empty effective set even when the launch did not drop the bounding set.

---

Q: [Ch3 / Runtime Evidence] `Seccomp: 2` appears. How can you test that your custom profile is the one in effect?
A: Try an operation your profile refuses but the runtime's default permits, and compare the results.
Extra: Mode 2 shows that filtering is active, not which filter was loaded.

---

Q: [Ch3 / Runtime Evidence] A write fails under `--read-only`. What shows that the flag caused it?
A: A read-only filesystem error, plus success of the same write without the flag.
Extra: A permission error could come from ownership or MAC policy instead.

---

Q: [Ch3 / Image vs Launch] An image declares a non-root `USER`. Why recheck it under a new launcher?
A: The launcher can override the image's user.
Extra: Image settings are defaults; observe the running process to establish its actual UID and GID.
