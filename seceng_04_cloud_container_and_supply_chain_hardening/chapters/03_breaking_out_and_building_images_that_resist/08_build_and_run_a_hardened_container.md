## Build and Run a Hardened Container

### Advance Organizer

**Goal.** Starting from a blank file, you will package a program, start it with tight limits, and prove that each limit is in force.

**When to use this.** Use it whenever you control how an image is built and started. If you must run hostile code from strangers, these steps are not enough on their own, because the container still shares the host kernel.

**What you already have (one-line refreshers):**

- **Privilege at program launch:** a set-user-ID file or file capabilities can give a new program more power, and `no_new_privs` blocks that gain.
- **Deny-by-default profile:** you trace the system calls a program makes, allow those, and refuse the rest.
- **Privileged mode:** one switch turns off many guards at once.
- **Secrets in layers:** a secret written during a build can remain readable in a layer or the build history.
- **Tags and digests:** a tag can be moved to different content, while a digest names exact content.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Multi-stage build** | One containerfile with several `FROM` sections. Later sections copy only chosen files from earlier ones. |
| **Minimal non-root runtime image** | The final image holds only what the program needs to run, and starts it as a UID other than 0 by default. |
| **Runtime restriction flags** | Options given when the container *starts*, which tell the runtime what limits to place on the process. |

**Setup assumed here:** the Docker command line on a Linux x86-64 host, with the Bash shell. Other container engines offer similar controls under their own syntax.

> [!question] Entry Prediction  
> An image contains a single program, no shell, and the line `USER 10001`. A colleague starts it with `docker run --user 0 ...`.
>
> 1. Which UID does the program get?
> 2. An attacker takes control of the running program. Does the missing shell stop it from making system calls?

> [!check]- Answer & Why
>
> 1. **UID 0.** `USER` records a *default* in the image. Whoever starts the container can replace it.
> 2. **No.** System calls go from a process straight to the kernel, and no shell is involved. An attacker running code inside your program can use anything that process is allowed to use.
>
> So a small image reduces the tools lying around, but the limits on the *process* come from how it is run.

---

### Conceptual Why + Worked Example

#### Why two separate jobs

The containerfile decides **what is inside** the container. The run settings decide **what the process may do**. You need both, because neither one does the other's job.

```mermaid
flowchart LR
    subgraph B["Build stage: left behind"]
        S["Source file"] --> C["Compiler, shell, caches"]
        C --> A["Finished program"]
    end
    subgraph R["Final stage: the image"]
        I["Program, one data folder, default UID 10001"]
    end
    A -->|"COPY --from=build takes only named files"| I
    I -->|"run command adds restriction flags"| P["Host process with limits"]
    P -->|"system calls"| K["Shared host kernel"]
```

The goal is an inventory you can check, in the style of ch03.it01: for each breakout precondition, name the **cut point** that removes it.

#### Step 0: Write the invariants before the configuration

An invariant is only useful if its probe can fail.

| ID | Must stay true | Control | Probe | Broken if you see |
| --- | --- | --- | --- | --- |
| I1 | Process is not UID 0 | `--user` | `Uid` line | `0` |
| I2 | No capability can be gained from the bounding set | `--cap-drop=ALL` | `CapBnd` line | any nonzero digit |
| I3 | Launching a program cannot raise privilege | `no-new-privileges` | `NoNewPrivs` line | `0` |
| I4 | Unlisted system calls are refused | seccomp profile | change mode on a file the process owns | success |
| I5 | Image filesystem cannot be written | `--read-only` | write into a folder the process owns | success |

*Why "owns" matters in I4 and I5:* ownership removes other reasons for refusal. If the probe still fails, you know which layer said no (ch02.it08).

#### Step 1: A program that can test itself

A tiny image has no `cat`, `grep` or shell, so this Go program carries its own probe. Started normally, it is a small web server. Started with the word `probe`, it reports on its own limits.

Save as `main.go`:

```go
package main

import (
	"fmt"
	"net/http"
	"os"
	"strings"
)

func try(name string, err error) {
	if err == nil {
		fmt.Println(name + ": ok")
	} else {
		fmt.Println(name+":", err)
	}
}

func probe() {
	status, _ := os.ReadFile("/proc/self/status")
	for _, line := range strings.Split(string(status), "\n") {
		for _, key := range []string{"Uid:", "CapEff:", "CapBnd:", "NoNewPrivs:", "Seccomp:"} {
			if strings.HasPrefix(line, key) {
				fmt.Println(line)
			}
		}
	}
	try("state write", os.WriteFile("/state/probe", []byte("x"), 0o600))
	try("tmp write", os.WriteFile("/tmp/probe", []byte("x"), 0o600))
	try("chmod", os.Chmod("/tmp/probe", 0o400))
}

func main() {
	if len(os.Args) > 1 && os.Args[1] == "probe" {
		probe()
		return
	}
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "hello")
	})
	fmt.Println(http.ListenAndServe(":8080", nil))
	os.Exit(1)
}
```

#### Step 2: The multi-stage containerfile

Save as `Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

# Stage 1: has a compiler and shell. It does not become the final image.
FROM golang:1.26@sha256:<BUILDER_DIGEST> AS build
WORKDIR /src
# Copy by name, so stray files in the build context stay out
COPY main.go .
# CGO_ENABLED=0 makes a self-contained ("static") program
RUN CGO_ENABLED=0 go build -o /out/app main.go
RUN mkdir /out/state

# Stage 2: "scratch" is the reserved name for an empty starting image
FROM scratch
# The program stays owned by root, so UID 10001 cannot rewrite it
COPY --from=build /out/app /app
# One folder the app user owns, used by the I5 probe
COPY --from=build --chown=10001:10001 /out/state /state
# A default only; the run command states it again
USER 10001:10001
# The fixed command; words after the image name are added to it
ENTRYPOINT ["/app"]
```

Replace `<BUILDER_DIGEST>` with the value printed by `docker buildx imagetools inspect golang:1.26`. The digest fixes *which* builder you use. It does not prove that the builder is trustworthy, and you must update it on purpose to receive fixes.

*Why a numeric UID:* the empty image has no account file to translate a name into a number.

#### Step 3: The system-call filter

Save as `seccomp.json`. Everything not listed returns error number 1, "Operation not permitted". The mode-changing calls (`chmod` and its relatives) are absent on purpose, because this server does not need them.

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 1,
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [{
    "action": "SCMP_ACT_ALLOW",
    "names": [
      "accept4", "arch_prctl", "bind", "brk", "clock_gettime", "clone",
      "clone3", "close", "close_range", "epoll_create1", "epoll_ctl",
      "epoll_pwait", "epoll_wait", "eventfd2", "execve", "exit",
      "exit_group", "fcntl", "fstat", "fstatfs", "futex", "getdents64",
      "getpeername", "getpid", "getppid", "getrandom", "getsockname",
      "getsockopt", "gettid", "listen", "madvise", "mmap", "mprotect",
      "munmap", "nanosleep", "newfstatat", "openat", "openat2", "pipe2",
      "prctl", "pread64", "prlimit64", "read", "readlinkat",
      "restart_syscall", "rseq", "rt_sigaction", "rt_sigprocmask",
      "rt_sigreturn", "sched_getaffinity", "sched_yield",
      "set_robust_list", "set_tid_address", "setsockopt", "shutdown",
      "sigaltstack", "socket", "statfs", "statx", "tgkill", "uname",
      "write", "writev"
    ]
  }]
}
```

`[Unverified]` This list is a starting point that has not been run against your setup. The exact set depends on the processor, kernel, Go version and runtime version. The runtime also makes a few calls of its own after loading the filter.

If the container fails to start or the server misbehaves, close the coverage gap this way:

1. In a test environment only, change `defaultAction` to `SCMP_ACT_LOG`, which allows unlisted calls but records them.
2. Start the container and exercise every feature.
3. Find the records with `sudo journalctl -k | grep type=1326`. If your host runs an audit service, search its audit log for `SECCOMP` instead.
4. Review each call number, add the ones you can justify, and restore `SCMP_ACT_ERRNO`.

#### Step 4: Run with restriction flags

```bash
docker build -t hello:hard .

HARD="--user 10001:10001
  --cap-drop=ALL
  --security-opt no-new-privileges=true
  --security-opt seccomp=$PWD/seccomp.json
  --read-only
  --tmpfs /tmp:rw,noexec,nosuid,nodev,size=16m,mode=1777"

docker run -d --name web $HARD \
  --pids-limit=100 --memory=128m \
  -p 127.0.0.1:8080:8080 hello:hard
```

| Flag | Why it is there |
| --- | --- |
| `--user` | States the UID at launch, so a changed image default does not silently apply. |
| `--cap-drop=ALL` | This server needs no capability. Port 8080 is an ordinary, unreserved port. |
| `no-new-privileges` | Set-user-ID files and file capabilities cannot raise privilege. |
| `seccomp=` | Shrinks the part of the shared kernel the process can reach. |
| `--read-only` | An attacker cannot alter the image's files while it runs. |
| `--tmpfs /tmp` | Gives a small memory-backed scratch area. `noexec` blocks directly launching files stored there. |
| `--pids-limit`, `--memory` | Control group limits against resource exhaustion. They do not block breakout. |
| `-p 127.0.0.1:...` | Publishes the port to this host only. |

#### Step 5: Test each invariant

First check that the program still works. A hardened program that cannot serve requests is a failed build.

```bash
curl -s http://127.0.0.1:8080/        # expect: hello
docker run --rm $HARD hello:hard probe
```

Expected probe output:

```text
Uid:	10001	10001	10001	10001
CapEff:	0000000000000000
CapBnd:	0000000000000000
NoNewPrivs:	1
Seccomp:	2
state write: open /state/probe: read-only file system
tmp write: ok
chmod: chmod /tmp/probe: operation not permitted
```

Then check the real server from outside:

```bash
PID=$(docker inspect -f '{{.State.Pid}}' web)
sudo grep -E '^(Uid|CapBnd|NoNewPrivs|Seccomp):' /proc/$PID/status
sudo grep ' / ' /proc/$PID/mounts     # options should begin with ro
```

#### Step 6: Prove that the probes can fail

Run the probe again with **one** flag removed each time.

| Removed | What changes | Trap it exposes |
| --- | --- | --- |
| `--cap-drop=ALL` | `CapBnd` becomes `00000000a80425fb` (Docker's usual set) | `CapEff` stays zero for a non-root user, so it cannot test this flag. |
| `no-new-privileges` | `NoNewPrivs: 0` |  |
| `seccomp=` | `chmod: ok` | `Seccomp: 2` **stays**, because Docker attaches its own built-in filter. |
| `--read-only` | `state write: ok` | If you see "permission denied" here, the folder's ownership is wrong and the probe proves nothing. |
| `--user` | Nothing | The image default still applies. |

Now replace `--user 10001:10001` with `--user 0:0`. The `Uid` line shows 0. **The image's `USER` did not prevent this.**

---

### Faded Example

A batch job reads no network data and writes reports into `/data`, backed by the host folder `/srv/reports`. It needs 32 MB of temporary space and no capabilities. It runs as UID 10002. Its filter file has already been built from a trace.

> [!question] Fill blanks 1 to 9
>
> 
>
```dockerfile
FROM golang:1.26@sha256:<BUILDER_DIGEST> AS build
WORKDIR /src
COPY report.go .
RUN CGO_ENABLED=0 go build -o /out/report report.go

FROM ___(1)___
COPY ___(2)___ /out/report /report
USER ___(3)___
ENTRYPOINT ["/report"]
```
>
> 
>
```bash
# (4) create the host folder so only the job's UID and group can use it
___(4)___

docker run --rm --user 10002:10002 \
  ___(5)___ \
  --security-opt ___(6)___ \
  --security-opt seccomp="$PWD/report-seccomp.json" \
  ___(7)___ \
  ___(8)___ \
  --network ___(9)___ \
  --mount type=bind,src=/srv/reports,dst=/data \
  report:hard
```

> [!check]- Answer & Why
>
> 1. `scratch`. A static program needs no base system.
> 2. `--from=build`. Only the finished program crosses the stage boundary.
> 3. `10002:10002`. A numeric, non-root default.
> 4. `sudo install -d -o 10002 -g 10002 -m 0750 /srv/reports`. Ownership grants access without opening the folder to everyone, as mode 0777 would.
> 5. `--cap-drop=ALL`. The job needs no capability.
> 6. `no-new-privileges=true`. This blocks gain at program launch.
> 7. `--read-only`. It protects the image filesystem. It does **not** make `/data` read-only, because that is a separate mount.
> 8. `--tmpfs /tmp:rw,noexec,nosuid,nodev,size=32m,mode=1777`. This is bounded scratch space.
> 9. `none`. The job gets its own network namespace with only the internal loopback connection.
>
> `/data` is now a writable host path, which you learned to treat as a breakout precondition. It is acceptable here only because it is a dedicated folder. Nothing on the host should execute or trust its contents without checking them.

---

### Boundary Conditions & Failure Modes

#### When the build or app breaks

| Symptom | Likely cause | Fix without weakening everything |
| --- | --- | --- |
| "no such file or directory" for a program that exists | It needs shared library files that the empty image lacks | Build it static, or use a small base that has the libraries |
| Outgoing HTTPS fails certificate checks | No CA certificates (the list of trusted certificate issuers) | Copy the certificate file from the build stage |
| "read-only file system" | The program writes somewhere you did not plan for | Mount that one path as writable |
| "operation not permitted" | A filter or capability refusal is likely, but the code is only a partial clue | Check the audit log and capability lines before changing anything |

#### When the protection is weaker than it looks

- **The flags are not stored in the image.** Start `hello:hard` elsewhere with a bare `docker run`, and your filter, read-only root and capability drop are all absent.
- **The launcher outranks the image.** Anyone who controls the runtime can change the user, add `--privileged`, or enter the container with `docker exec -u 0`.
- **Privileged mode defeats this design.** Do not combine it with these flags.
- **Mounts stay as dangerous as before.** A runtime control socket or sensitive host path can offer a way out even from a tiny image.
- **`--read-only` covers the root filesystem, not every mount.** Temporary mounts, data mounts and the shared-memory folder `/dev/shm` can still be writable.
- **This is not virtual-machine isolation.** A flaw in an allowed kernel operation can cross the boundary. For hostile code, use a virtual machine or sandboxed runtime.
- **A clean flaw scan is not a secure supply chain.** Scanners compare image contents with catalogues of publicly known flaws (often called CVEs). A clean result does not show that your source code, build machine or builder image was not tampered with.

#### When the test method changes

- With user namespace remapping, the host shows a *mapped* UID, such as 110001, instead of 10001.
- With Docker Desktop on macOS or Windows, containers run inside a Linux virtual machine. The host `/proc` commands will not work from your desktop shell, so use the probe mode.
- On Arm processors, the architecture name and call list in the filter must change.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Rebuild from blank  
> Close the worked example. Replace this containerfile and run command.
>
> 
>
```dockerfile
FROM golang:latest
ARG REGISTRY_TOKEN
WORKDIR /src
COPY . .
RUN ./fetch-deps.sh "$REGISTRY_TOKEN" && go build -o /usr/local/bin/gateway .
CMD ["gateway"]
```
>
> 
>
```bash
docker run -d --privileged -p 80:80 \
  -v /var/run/docker.sock:/var/run/docker.sock gateway:latest
```
>
> Facts:
>
> - The program listens on the port named in the `PORT` setting.
> - It makes outgoing HTTPS calls.
> - It keeps a disposable cache in `/var/cache/gateway`.
> - The socket mount served a feature that has been removed.
> - The fetch script can also read the token from a file path.
>
> Write both replacements, trace one breakout path in the original, and name a probe for each invariant.

> [!check]- Answer & Why
>
> 
>
```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.26@sha256:<BUILDER_DIGEST> AS build
WORKDIR /src
COPY . .
RUN --mount=type=secret,id=regtoken ./fetch-deps.sh /run/secrets/regtoken
RUN CGO_ENABLED=0 go build -o /out/gateway .

FROM scratch
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /out/gateway /gateway
USER 10003:10003
ENTRYPOINT ["/gateway"]
```
>
> 
>
```bash
docker build --secret id=regtoken,src="$HOME/.regtoken" -t gateway:hard .

docker run -d --name gateway --user 10003:10003 \
  --cap-drop=ALL \
  --security-opt no-new-privileges=true \
  --security-opt seccomp="$PWD/gateway-seccomp.json" \
  --read-only \
  --tmpfs /var/cache/gateway:rw,noexec,nosuid,nodev,size=64m,uid=10003,gid=10003,mode=0700 \
  -e PORT=8080 -p 80:8080 \
  gateway:hard
```
>
> **Why these choices:**
>
> - The token is supplied through a secret mount, not a build argument. **Replace the old token too**, since the old image's history may expose it.
> - Use a `.dockerignore` file (paths left out of the build context) to keep local secret files out of `COPY . .`.
> - The filter must come from *this* program's trace, including its outgoing connections. The server filter above would not do.
>
> **One original path:**
>
| Precondition | Action | Gain |
| --- | --- | --- |
| Attacker runs code in the gateway, as root, with the runtime socket mounted | Asks the runtime to start a privileged container that mounts the host's files | Control of the host |
>
> The cut point is removing the socket mount. Removing `--privileged` closes a separate path through host devices.
>
> **Probes:**
>
> - Read `Uid`, `CapBnd`, `NoNewPrivs` and `Seccomp` from the server's host `/proc` status.
> - Check that the root mount shows `ro`.
> - Behaviorally test the filter and read-only root with a probe mode or test build run under the same flags. For the write test, use a folder that UID 10003 owns in the image.
> - For each, remove the matching flag and confirm that the result changes.
> - Confirm that an outgoing HTTPS request still succeeds.

> [!question] Problem 2: A new case  
> An operator runs your hardened image like this, to "fix a permission error":
>
> 
>
```bash
docker run --user 0 --cap-drop=ALL --read-only \
  -v /etc:/state hello:hard
```
>
> The operator says, "All capabilities are dropped and the root is read-only, so the host is safe." Assume no Linux Security Module policy blocks access and no user namespace remapping is used. If an attacker controls the program, what can they gain? Which single change would you make?

> [!check]- Answer & Why  
> **The operator is wrong.**
>
| Precondition | Action | Gain |
| --- | --- | --- |
| Process is UID 0, and host `/etc` is mounted writable at `/state` | Edits root-owned account or scheduled-task files | Likely host root when the host later uses those files |
>
> - Writing a file you **own** needs no capability. The owner permission bits allow it.
> - `--read-only` covers the root filesystem, not this separate bind mount.
> - `--user 0` overrode the image's `USER 10001`.
> - No custom filter or `no-new-privileges` was given. Even your stricter filter would allow ordinary file writes.
>
> **Best single change:** remove the `/etc` mount. If the program needs a folder, mount a dedicated one owned by UID 10001. Then restore `--user 10001:10001` and the full set of flags.

---

### Retention Anchors

**Decision triggers**

- When the image contains build tools, split it into build and final stages.
- When a program fails under hardening, identify the refusing layer before loosening anything.
- When you see a mount, ask what the process could change through it.
- When the image moves to a new launcher, check the run settings again.

**The sentence to keep**

> The image sets **contents and defaults**; the launch sets **limits**; a probe supplies **evidence**.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "The image is tiny, so it cannot break out." | Process permissions and mounts still decide what is reachable. |
| "`USER` guarantees non-root." | The launcher can override it. |
| "`CapEff` is zero, so capabilities were dropped." | Check `CapBnd` too. |
| "`Seccomp: 2`, so my profile loaded." | It shows that *a* filter is active. Test a call that yours refuses. |
| "The write failed, so the root is read-only." | Check for the read-only error and run the comparison without the flag. |
| "Hardened means isolated like a virtual machine." | The host kernel is still shared. |
