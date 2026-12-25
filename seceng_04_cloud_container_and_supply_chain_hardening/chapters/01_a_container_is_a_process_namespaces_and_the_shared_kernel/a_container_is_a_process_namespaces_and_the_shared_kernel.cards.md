---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Process Model] You run `docker run` on an image. What actually causes a process to exist on the host?
A: The runtime turns the image and your request into system calls, and the host kernel creates the process.
Extra: The image is only stored files and default settings, so it never executes by itself (the programs inside it do).

---

Q: [Ch1 / Image vs Container] You rebuild an image with a patched library. Why can the running service still be vulnerable?
A: Containers created from the old image keep using it until they are replaced.
Extra: Rebuilding produces a new image but does not rewrite existing containers or their loaded processes.

---

Q: [Ch1 / Two Views] Two containers run identical commands as the same user number. How do you find which host process belongs to one of them?
A: Ask the runtime for that container's host PIDs, then confirm the entry in `/proc`.
Extra: A command and user number fingerprint narrows the candidates but need not be unique.

---

Q: [Ch1 / Namespace Identifiers] Two processes on one kernel show the same `net:[…]` identifier but different `pid:[…]` identifiers. What can you conclude?
A: They share a network view and have separate PID views.
Extra: Each namespace type needs its own verdict, because a container is not one all-or-nothing boundary.

---

Q: [Ch1 / Namespace Identifiers] Your namespace listing for one PID fails or prints nothing. What verdict do you record?
A: Unknown.
Extra: Missing evidence shows neither sharing nor separation, so check the PID and your privileges and probe again.

---

Q: [Ch1 / PID Namespaces] A process in a child PID namespace runs `kill` on the number of a process that exists only in the parent. Why can it fail with `No such process`?
A: The number is looked up in the caller's own PID namespace, where the parent's process has no PID.
Extra: If that number happens to exist in the child namespace, the signal targets that other process instead.

---

Q: [Ch1 / Namespace Init] From inside a container, `kill -9 1` returns no error but PID 1 survives. Why?
A: The kernel discards SIGKILL sent to a namespace's init from inside that namespace.
Extra: PID 1 also ignores other signals from inside its namespace when it has installed no handler for them.

---

Q: [Ch1 / Namespace Init] What happens to the other processes when the host sends SIGKILL to a container's PID 1?
A: Every process in that PID namespace and its descendants is killed.
Extra: SIGKILL from an ancestor namespace gets through, and a PID namespace cannot outlive its init.

---

Q: [Ch1 / PID Sharing] A pod sets `hostPID: true`. What isolation is lost?
A: The separate PID view, so the pod's processes can see and name host processes.
Extra: Naming a process is not permission to signal it, which still depends on user IDs and capabilities.

---

Q: [Ch1 / Mount Setup] Why must a runtime make the copied mount table private before building the container's filesystem?
A: So that later mounts and unmounts do not propagate back to the host.
Extra: A new mount namespace starts as a copy, and shared propagation would still link it to the original.

---

Q: [Ch1 / Container Root] After switching to the image's root filesystem, why must the old root also be detached?
A: To remove the remaining route to host paths that were not deliberately mounted.
Extra: A different `mnt` identifier alone does not tell you which files are reachable.

---

Q: [Ch1 / Bind Mounts] A container can write to a bind-mounted host directory containing scripts that a host root job runs. What is the risk?
A: The container can alter a script and get its code executed as root on the host.
Extra: The path needs all three: a writable mount, permission to write, and a host program that trusts the file.

---

Q: [Ch1 / Read-Only Mounts] A host credentials directory is mounted `ro` into a container. Which risk remains?
A: Any credential the process has permission to read can still be stolen.
Extra: `ro` blocks writes through that mount, not reads or host-side changes, and submounts may remain writable.

---

Q: [Ch1 / Write Destinations] Why does a write to a host bind path outlive removal of the container, unlike an ordinary write to an image path?
A: The bind write changes host files, while the image-path write goes to the container's own layer.
Extra: Check where a path is mounted from before assuming that deleting the container undoes a change.

---

Q: [Ch1 / Network Namespace] A node service listens only on `127.0.0.1`. Why can a `hostNetwork: true` pod reach it?
A: The pod shares the node's network namespace, including its loopback interface.
Extra: `localhost` means the current network namespace, so weakly protected node-local services become exposed.

---

Q: [Ch1 / Unix Sockets] Which boundary controls access to abstract Unix sockets, as opposed to file-path Unix sockets?
A: Abstract sockets follow the network namespace, while file-path sockets depend on which paths the mount view exposes.
Extra: A private network namespace does not protect a host socket file that is mounted into the container.

---

Q: [Ch1 / IPC vs Mounts] A container has its own IPC namespace but bind-mounts the host's `/dev/shm`. Can it still reach POSIX shared memory there?
A: Yes, subject to file permissions.
Extra: POSIX shared memory objects are files under `/dev/shm`, so the mount decides what is visible.

---

Q: [Ch1 / UTS Namespace] A process shares the host's UTS namespace. Why can it read the node name but not necessarily change it?
A: Sharing exposes the name, but renaming needs extra privilege.
Extra: A namespace decides which object you see, and capability checks decide what you may do to it.

---

Q: [Ch1 / UID Mapping] With the map line `0 100000 65536`, which host UID owns a file created by container UID 1000, on an ordinary (not ID-mapped) mount?
A: 101000.
Extra: Use host start + (inside ID − inside start), only after checking that the ID falls within the range.

---

Q: [Ch1 / User Namespaces] Container root in a separate user namespace opens a bind-mounted file owned by unmapped host root, mode `0600`. Why is it denied?
A: Its root power does not apply to that file, and the ordinary permission bits grant it no access.
Extra: Mode `0644` would still be readable, and without a separate user namespace container root would be host UID 0.

---

Q: [Ch1 / Shared ID Ranges] Why can two containers with separate user namespaces still access each other's files on a shared volume?
A: If their maps use the same host range, matching inside UIDs become the same host UID.
Extra: A user namespace separates numbering, but only distinct host ranges give containers distinct identities on shared files.

---

Q: [Ch1 / ID-Mapped Volumes] Why can a permission prediction based on a file's on-disk owner be wrong for an ID-mapped volume?
A: The mount translates ownership, so the kernel compares against a different owner ID.
Extra: Apply the mount's mapping before judging whether the process is owner, group or other.

---

Q: [Ch1 / Namespaces vs Cgroups] A workload must be stopped from creating unlimited processes. Do you need a PID namespace or a cgroup?
A: A cgroup with `pids.max`.
Extra: Namespaces limit what a process sees, while cgroups limit what it uses up.

---

Q: [Ch1 / unshare] Why does `unshare --pid` need `--fork` to put your shell into the new PID namespace?
A: `unshare` itself stays in the old PID namespace, and only children created afterwards enter the new one.
Extra: The first child becomes PID 1, and once it exits no more processes can be created in that namespace.

---

Q: [Ch1 / Procfs] After `unshare --pid --fork`, `$$` is 1 but `ps -e` still shows host processes. What is missing?
A: A fresh `/proc` for the new PID namespace, which `--mount-proc` provides.
Extra: `ps` reads `/proc`, so the old mount keeps presenting the old namespace's view.

---

Q: [Ch1 / Cgroup Setup] Why should the launching shell join the cgroup before it `exec`s into `unshare`?
A: The cgroup membership carries through `exec` and is inherited by every child, so the whole workload is capped from the start.
Extra: Processes forked before the move would stay in the original cgroup.

---

Q: [Ch1 / Cgroup Setup] On a fresh machine, your new cgroup has no `pids.max` file. What should you check?
A: Whether the `pids` controller is enabled in the parent's `cgroup.subtree_control`.
Extra: A child cgroup gets a controller's limit files only after its parent delegates that controller.

---

Q: [Ch1 / Proving Isolation] Why plant a marker outside before testing that the sandbox cannot see it?
A: A failed lookup is meaningful only if the target is known to exist.
Extra: Likewise, a resource cap is proven only by exceeding it and checking the events file.

---

Q: [Ch1 / Shared Kernel] Every namespace type is separate. Why can a kernel takeover from the container still compromise the host?
A: The flaw is in the one kernel that enforces those namespaces and serves the host too.
Extra: Matching boot IDs inside and outside are evidence of the shared kernel in a standard runtime.

---

Q: [Ch1 / Container vs VM] After a guest-kernel takeover in a VM, what more does an attacker generally need to control the host?
A: A further flaw in the virtualization boundary or an access path deliberately left open.
Extra: A second kernel adds a barrier, but it does not revoke mounted data or credentials.

---

Q: [Ch1 / Sandboxed Runtimes] A team must run untrusted code next to sensitive workloads. What does a sandboxed runtime add beyond namespaces?
A: A kernel-like layer (a small VM or a substitute kernel) between the workload and the host kernel.
Extra: It reduces direct host-kernel attack surface, but mounts and credentials still need their own review.
