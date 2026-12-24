---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch02]
status: draft
---

Q: [Ch02 · Capabilities / Separation from UID] A container process runs as UID 0 with one capability removed. Why can it still read files that UID 0 owns and may read?
A: Ordinary owner access does not depend on that capability.
Extra: Removing a capability blocks its matching privileged operations, so restrict both UID and capabilities.

---

Q: [Ch02 · Capabilities / Effective vs bounding] How do the effective and bounding sets differ in *when* they matter?
A: The effective set is checked now. The bounding set caps what later executed programs can gain.
Extra: Trimming the bounding set alone does not remove a capability already in the effective set.

---

Q: [Ch02 · seccomp / Order of checks] A process holds the capability an operation needs, but its seccomp filter refuses the system call. What happens?
A: The call is refused.
Extra: The filter acts first, so capabilities are never consulted.

---

Q: [Ch02 · seccomp / Syscall vs command] A filter blocks the `chmod` system call, yet the `chmod` command still works. Why?
A: The command can use a different system call that does the same job, such as `fchmodat`.
Extra: Filters match system calls, not command names or intentions.

---

Q: [Ch02 · seccomp / Inheritance] A filtered process starts a helper program hoping it will run unrestricted. What does the helper get?
A: The same filter restrictions.
Extra: Filters are inherited and cannot be removed.

---

Q: [Ch02 · Capabilities / Namespaces] Why does putting a process in new PID and mount namespaces not reduce its privilege?
A: Those namespaces change what it sees, not which capabilities it holds.
Extra: A new *user* namespace is different because it changes where capabilities apply. The kernel is still shared.

---

Q: [Ch02 · overlayfs / Copy-up] You append one line to a 2 GB file that exists only in `lower`. Why might this be slow and use much space?
A: The whole file is copied to `upper` before it is modified.
Extra: Copy-up works on files, not just changed bytes, though block sharing can reduce the physical cost.

---

Q: [Ch02 · overlayfs / Whiteout] You delete a large lower-only file in `merged`. Why is no lower-layer space freed?
A: overlayfs only adds a whiteout in `upper` that hides the name.
Extra: The lower file remains unchanged.

---

Q: [Ch02 · overlayfs / Delete after copy-up] What happens in `upper` when you delete a file that was previously copied up?
A: The upper copy is removed and replaced by a whiteout.
Extra: Without the whiteout, the lower original would reappear. An upper-only file needs none.

---

Q: [Ch02 · overlayfs / Lookup order] With `lowerdir=A:B`, a name exists in A and B but not in `upper`. Which appears in `merged`?
A: The entry from A.
Extra: Upper wins first, then lower layers from left to right.

---

Q: [Ch02 · overlayfs / Metacopy] Why might changing only a file's permissions *not* copy its data up?
A: With metacopy, only metadata may be copied up, delaying the data copy.
Extra: This is a feature-dependent exception, so do not assume it is enabled.

---

Q: [Ch02 · Manual container / Cgroup membership] You set a memory limit, but the service exceeds it without consequence. What should you verify first?
A: That the service's PID is in the cgroup with the limit.
Extra: Creating a limit does not apply it to a process outside that cgroup. Check `/proc/<PID>/cgroup`.

---

Q: [Ch02 · Manual container / PID view] A process in a new PID namespace still lists host processes. What setup step is suspect?
A: `/proc` was not mounted for the new PID namespace.
Extra: Process tools read `/proc`, so an old mount shows the old namespace's view.

---

Q: [Ch02 · Manual container / Lockdown order] Container setup fails with "Not permitted". What ordering mistake should you suspect?
A: Privileges were dropped or system calls filtered before setup finished.
Extra: The order is prepare → join → enter → lock → run.

---

Q: [Ch02 · Manual container / Teardown] Why register teardown *before* creating host resources?
A: So a failure partway through setup still triggers cleanup.
Extra: Each host-side create needs a matching remove, or a restart may fail with "already exists".

---

Q: [Ch02 · Manual container / Lifetime] The main process has exited, but a resource survives removal. What should you look for?
A: A process or name that still holds it.
Extra: Process exit is not the same as complete container teardown.

---

Q: [Ch02 · docker run / Local image] A registry tag now points to a new image, but you already have the old one under that tag. What does a default `docker run` use?
A: The local image, without rechecking the registry.
Extra: The default policy pulls only when the image is missing.

---

Q: [Ch02 · Images / Tag vs digest] Why does a digest give repeatability that the tag `latest` cannot?
A: A digest identifies exact content, while a tag is a movable label.
Extra: `latest` is only the default tag and does not guarantee the newest image.

---

Q: [Ch02 · Images / Writable layer] Two containers start from one image. One edits a file. Why does the other not see the edit?
A: Each has its own writable layer over the shared read-only layers.
Extra: That layer is discarded when its container is removed, not merely stopped.

---

Q: [Ch02 · Runtime / runc exit] `runc` has exited but the container is still running. Which component remains as the process's parent?
A: The shim.
Extra: `runc` only creates the container, while containerd handles management.

---

Q: [Ch02 · Dockerfile / Build vs run] Why is `RUN` the wrong instruction for starting your web server?
A: `RUN` executes while the image is built, not when a container starts.
Extra: Use `ENTRYPOINT` or `CMD` for the runtime program.

---

Q: [Ch02 · Dockerfile / Argument replacement] An image has `ENTRYPOINT ["ping"]` and `CMD ["-c","4","localhost"]`. What runs for `docker run IMAGE example.com`?
A: `ping example.com`
Extra: Arguments replace the whole CMD, so `-c 4` is lost. This assumes exec-form ENTRYPOINT.

---

Q: [Ch02 · Dockerfile / CLI boundary] Why does `docker run IMAGE -p 8080:80` publish no port?
A: Everything after the image name goes to the container as arguments.
Extra: Put Docker options such as `-p` before the image name.

---

Q: [Ch02 · Dockerfile / EXPOSE vs -p] An image says `EXPOSE 8000`, but the host cannot reach it through a published port. What did `EXPOSE` fail to do?
A: It did not publish the port. Use `-p` at `docker run`.
Extra: `EXPOSE` documents the intended port as image metadata.

---

Q: [Ch02 · Dockerfile / Exec-form quoting] Why is `CMD ['python','app.py']` not treated as exec form?
A: The list needs double quotes because it must be valid JSON.
Extra: Docker treats the invalid list as shell-form text.

---

Q: [Ch02 · Build cache / Ordering] A one-line code edit reinstalls every dependency. How should you reorder the Dockerfile?
A: Copy the package list, install dependencies, then copy the code.
Extra: Within a stage, the first cache miss reruns every step below it.

---

Q: [Ch02 · Build cache / Stale RUN] Why can a `CACHED` package-download step contain old packages?
A: A `RUN` cache check does not ask whether the remote packages changed.
Extra: `RUN` is judged by command text and earlier build state, while `COPY` also depends on the files.

---

Q: [Ch02 · Build cache / Layer deletion] One `RUN` downloads a huge temporary file and a later `RUN` deletes it. Why is the image still large?
A: The earlier layer still contains the bytes.
Extra: Delete within the same `RUN`, or leave the file in an earlier build stage.

---

Q: [Ch02 · Multi-stage / Purpose] Your shipped image contains a compiler used only during the build. What structural fix applies?
A: Build in one stage and copy only the needed output into a runtime stage.
Extra: The final image contains its base plus what you explicitly put there.

---

Q: [Ch02 · Multi-stage / Runtime dependency] A binary builds successfully but fails in the runtime stage with a missing shared library. Why?
A: The library was in the build environment but not in the final stage.
Extra: A successful build does not prove that the runtime dependencies are present.

---

Q: [Ch02 · Signals / Shell as PID 1] A shell-form command leaves `/bin/sh` as PID 1. Why might `docker stop` end with SIGKILL despite the app having a SIGTERM handler?
A: The shell may not forward SIGTERM to the app.
Extra: Use exec form, or `exec` the app from the startup script.

---

Q: [Ch02 · Signals / PID 1 default] An app runs as PID 1 with no SIGTERM handler. Why does it survive SIGTERM?
A: The kernel discards a default-action signal sent from outside to a namespace's PID 1.
Extra: After the grace period, SIGKILL ends it with exit 137.

---

Q: [Ch02 · Signals / Init vs handler] A minimal init runs an app with no SIGTERM handler. Why is exit 143 quick but not graceful?
A: The forwarded SIGTERM kills the app by default action, cutting off its work.
Extra: Init forwards signals and reaps zombies but cannot write your cleanup logic.

---

Q: [Ch02 · Signals / Exit 137] Why does exit code 137 alone not prove that a stop timed out?
A: It only indicates SIGKILL, which can have other causes, including an out-of-memory kill.
Extra: Check `OOMKilled` and how long the stop took.

---

Q: [Ch02 · Signals / Testing] Why is pressing Ctrl+C not a valid test of `docker stop` handling?
A: Ctrl+C sends SIGINT, while `docker stop` sends SIGTERM by default.
Extra: With `STOPSIGNAL`, handle and test the configured signal instead.

---

Q: [Ch02 · Signals / Idle client] In the one-request-at-a-time `graceful.py` server, how can a silent client defeat graceful shutdown, and what setting limits this?
A: It blocks the loop past the grace period. Set `timeout = 5` in `Hello`.
Extra: This limits each socket wait, not the total request time.

---

Q: [Ch02 · Signals / serve_forever] Why can calling `server.shutdown()` directly in a handler hang a `serve_forever()` server?
A: The handler interrupts the serving thread, then `shutdown()` waits for that same loop to exit.
Extra: Call `shutdown()` from a different thread.

---

Q: [Ch02 · Networking / localhost] An app container cannot reach a database in another container at `localhost`. Why?
A: Each has its own network namespace, so `localhost` means the app container itself.
Extra: On a shared user-defined network, connect to the database by container name.

---

Q: [Ch02 · Networking / Default vs user-defined] Two containers on the default bridge cannot resolve each other's names. What should change?
A: Attach both to the same user-defined network.
Extra: The default bridge does not provide this name resolution.

---

Q: [Ch02 · Networking / Replacement] Why should a client connect by container name instead of saving the peer's IP?
A: A replacement container can receive a new IP.
Extra: Resolve the name when connecting.

---

Q: [Ch02 · Networking / Readiness] A database's container name resolves, but the connection fails. Why is that possible?
A: Name resolution does not mean the database is ready.
Extra: Keep timeouts and retry handling in the client.

---

Q: [Ch02 · Networking / Loopback publish] What access boundary does `-p 127.0.0.1:8080:80` set compared with `-p 8080:80`?
A: It publishes only on the host's loopback, rather than by default on all host interfaces.
Extra: Containers on a shared network can still reach port 80 directly.

---

Q: [Ch02 · Storage / Volume vs backup] Why is data in a named volume safe from `docker rm` but still not backed up?
A: It lives outside the container, but is still a single copy that can be deleted or lost.
Extra: `docker volume rm`, disk failure or host loss can destroy it.

---

Q: [Ch02 · Storage / Empty bind mount] A `-v` bind mount unexpectedly appears empty. What silent mistake should you check?
A: A mistyped host path that Docker created as an empty directory.
Extra: Verify the source path on the host.

---

Q: [Ch02 · Configuration / Environment] Why does changing a container's `-e` setting require replacing the container?
A: The environment is set when the process starts, and the container's configured value is fixed at creation.
Extra: Keep persistent data in a mount so replacement does not lose it.

---

Q: [Ch02 · Configuration / Visibility] Why is an environment variable not hidden from other Docker users with inspect access?
A: `docker inspect` shows the container's environment values.
Extra: Treat access to the Docker API as highly privileged.

---

Q: [Ch02 · Hardening / Runtime user] A Dockerfile has no `USER` and inherits none. What risk follows?
A: The app runs as UID 0, which can increase damage if isolation fails.
Extra: Set a non-root `USER`, remembering that it can be overridden at run time.

---

Q: [Ch02 · Hardening / Leaked secret] A credential was copied into an image layer and deleted in a later layer. After rebuilding without it, what must still be done?
A: Revoke the credential.
Extra: Earlier images and layers may already have exposed it.

---

Q: [Ch02 · Hardening / Secret mount] Why use a build secret mount instead of copying a credential into a build stage?
A: The mount exposes it to the build step without storing the mount in a layer.
Extra: It can still leak if the command writes or logs the secret.

---

Q: [Ch02 · Hardening / Pinned vs patched] What new responsibility comes with pinning a base image by digest?
A: You must deliberately update the digest to receive fixes.
Extra: Pinned means repeatable input, not patched software.

---

Q: [Ch02 · Hardening / Minimal vs secure] Why does a minimal runtime image not by itself make an application secure?
A: It can still contain vulnerable code or run with excessive privilege.
Extra: Less software reduces patching work and available intruder tools, but is only one control.
