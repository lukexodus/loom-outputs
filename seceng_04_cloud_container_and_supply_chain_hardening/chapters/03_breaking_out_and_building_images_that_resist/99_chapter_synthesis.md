## Chapter 3 Synthesis: Breaking Out, and Building Images That Resist

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph BUILD["Build: sets contents and defaults"]
        CTX["Build context and COPY"] --> LAYERS["Image layers and history"]
        SEC["Secrets in files or build args"] -->|"survive later deletion"| LAYERS
        REF["Image reference: tag or digest"] -->|"FROM selects the base"| LAYERS
        LAYERS --> IMG["Image"]
        USERD["USER default"] --> IMG
    end

    subgraph LAUNCH["Launch: sets limits"]
        PRIV["Privileged mode"] -->|"grants all"| CAPS["Capabilities"]
        PRIV -->|"exposes host devices"| REACH["Reachable objects"]
        PRIV -->|"unconfines"| FILTERS["Seccomp and MAC"]
        MOUNTS["Host mounts and control sockets"] --> REACH
        NS["Shared host namespaces"] --> REACH
    end

    IMG -->|"defaults can be overridden"| PROC["Running process and its identity"]
    CAPS --> PROC
    FILTERS --> PROC
    REACH --> PROC

    PROC --> Q{"Can it change, reveal or command something trusted?"}
    Q -->|"every step allowed"| WIN["Host control or borrowed identity"]
    Q -->|"one required step refused"| CUT["This path is cut"]
    CUT --> PROBE["Probe: worked before, fails now, control still works"]

    LAYERS -->|"leaked token with push rights"| PUSH["Attacker pushes content"]
    PUSH -->|"can re-aim a tag, not a digest"| REF
```

Read it in three questions:

1. **What is inside the image?** (context, layers, secrets, base)
2. **What can the process reach and do?** (identity, mounts, namespaces, capabilities, filters)
3. **What proves the answer?** (a probe with a working control)

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when | Think of B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** `USER` in the image **B:** user set at launch | setting a safe default | finding what actually runs | A launcher runs the "non-root image" as UID 0 |
| **A:** `CapEff` **B:** `CapBnd` | asking what the process can use now | asking what it could gain through `execve` | Zero effective capabilities is mistaken for none available |
| **A:** dropping capabilities **B:** `no_new_privs` | removing kernel powers | stopping gains through set-UID or file capabilities | One is assumed to do the other's job |
| **A:** read-only root filesystem **B:** read-only host mount | stopping changes to the container's own filesystem | stopping changes through one mounted path | A writable mount stays writable despite a read-only root |
| **A:** read-only file mount **B:** read-only socket mount | file contents must not change | a socket is involved, so **remove it or control the requests** | Commands still go through the socket |
| **A:** shared host PIDs **B:** `SYS_PTRACE` | asking which processes can be named | asking what may be done to them | Visibility and permission are treated as the same thing |
| **A:** one added capability **B:** privileged mode | tracing one specific operation | several guards are off together | "Not privileged" is read as "safe" |
| **A:** ignore file **B:** multi-stage build | keeping files out of the build context | keeping build tools and leftovers out of the final image | A secret copied into the final stage still ships |
| **A:** build argument **B:** secret mount | the value is public, such as a version number | the value is a credential | The credential is recorded in history |
| **A:** tag **B:** digest | you want to follow updates | you need exactly this content | The base changes silently, or a pinned base never gets fixes |
| **A:** deleting a secret **B:** revoking it | tidying future builds | the secret has already been exposed | The old copy still works |

### Interleaved Practice Set

> [!question] Problem 1: The "cleaned up" build  
> A teammate says this file is safe because `.env` is removed and the app is non-root. There is no ignore file, and the folder contains a real `.env`. What is wrong, and what is already right?
>
> 
>
```dockerfile
FROM python:3.12-slim
WORKDIR /app
ARG PIP_TOKEN
COPY . .
RUN pip install --extra-index-url "https://build:${PIP_TOKEN}@pkgs.example.internal/simple" -r requirements.txt
RUN rm -f .env
USER 10001
CMD ["python", "app.py"]
```

> [!check]- Answer & Why  
> **Problems**
>
> - `.env` was saved by `COPY`. The later `rm` hides it, but it is **still recoverable** from the earlier layer.
> - `PIP_TOKEN` is used by a `RUN` step, so its value can be read from the image history.
> - `USER 10001` gives no group. If the image has no account entry for 10001, the GID is 0.
> - `python:3.12-slim` is a tag, so the base can change between builds.
>
> **Already right:** the copied files are owned by 0:0, because there is no `--chown`. With ordinary permissions, UID 10001 cannot modify its own program files. Keep that.
>
> **Fix**
>
> - Add `**/.env` to the ignore file.
> - Pass the token with a secret mount:
>
>   
>
  ```dockerfile
  RUN --mount=type=secret,id=pip_token \
      pip install --extra-index-url "https://build:$(cat /run/secrets/pip_token)@pkgs.example.internal/simple" -r requirements.txt
  ```
> - Use `USER 10001:10001`.
> - Pin the base by digest, and plan how you will update it.
> - If the old image was shared or pushed, **revoke** the token and every credential in `.env`.

> [!question] Problem 2: The locked-down monitor  
> A monitoring container runs as UID 10001 with all capabilities dropped and no network. It mounts the runtime control socket read-only. The process belongs to the socket's group, which may read and write it. The runtime daemon runs as root. If the process is compromised, is the host safe?

> [!check]- Answer & Why  
> **No.** Trace the path:
>
> 1. The socket is reachable through the filesystem, so having no network does not matter.
> 2. Group permission allows the connection, so having no capabilities does not matter.
> 3. The read-only mount blocks filesystem changes, not requests sent through the socket.
> 4. The daemon acts **as root, on the host**, on whatever it accepts. It could be asked to start a container with the host filesystem mounted.
>
> **Cut:** remove the socket mount. If the monitor truly needs runtime data, give it a narrow service that accepts only the required queries.
>
> **Probe:** before the change, a harmless query such as asking for the daemon version succeeds. After it, the same query fails. The control is that monitoring still reports what it needs to.

> [!question] Problem 3: Zero capabilities, supposedly  
> A debug container is launched with `--pid=host --cap-add=SYS_PTRACE --user 10001:10001`. Its image contains a set-UID-root program that can be made to run other commands. You observe:
>
> 
>
```plaintext
CapEff:     0000000000000000
CapBnd:     00000000a80c25fb
NoNewPrivs: 0
Seccomp:    2
```
>
> A reviewer says, "Effective capabilities are zero and seccomp is on, so this is fine." Do you agree?

> [!check]- Answer & Why  
> **Disagree.**
>
> - `CapEff` describes the process **now**.
> - `CapBnd` includes bit 19 (`SYS_PTRACE`), so that capability can still be gained.
> - `NoNewPrivs: 0` means the set-UID program can raise the process to UID 0 and gain capabilities from the bounding set.
> - The shared host PID namespace then lets it name host processes.
> - `Seccomp: 2` shows that *a* filter is active. It does not show that the filter refuses the calls this path needs.
>
> Whether the last step succeeds also depends on the MAC policy, which this output does not show. State that as **unverified**, not as safe.
>
> **Cuts:** remove `--pid=host` and the added capability, drop all capabilities, set `no-new-privileges`, and remove the set-UID program. Removing only `SYS_PTRACE` is incomplete: the process could still become UID 0 and signal host processes unless another layer refuses.

> [!question] Problem 4: A good image, a new launcher  
> Your image is small, pinned by digest and ends with `USER 10001:10001`. Another team deploys it with `runAsUser: 0` and a writable `hostPath` for `/var/log/apps`. No user namespace remapping is used. Which protections survive?

> [!check]- Answer & Why
>
> - **Survives:** the digest still identifies the same image contents. Tools you left out of the image are still not in it, although an attacker may be able to supply their own.
> - **Lost:** the non-root default. The launcher overrides `USER`.
> - **New exposure:** UID 0 in the container is the node's UID 0 on this mount. The process can change root-owned files there.
>
> This is **not yet** proof of host takeover. Ask what on the node reads, runs or trusts files in `/var/log/apps`, and what sensitive data the directory already holds.
>
> **Cut:** run as a non-zero UID and GID, and give that identity write access only to its own log directory. If logs can go to standard output, remove the mount.
>
> **Probe:** observe the UID inside the running container. Try writing a harmless marker to a root-owned test file in the mount: it should succeed before and fail after. The control is that normal logging still works.

### Novel Transfer Challenge

> [!question] The log shipper on every node  
> Your company runs an in-house log shipper on every node. You find:
>
> - Nodes pull it by the tag `shipper:stable`, and pull again at every restart.
> - It mounts the node's `/var/lib` **read-only**. That tree includes the node agent's private key, owned by root with mode 0600.
> - It runs as UID 0, with all capabilities dropped, `no-new-privileges`, a read-only root filesystem and no privileged flag.
> - It may connect to any internet address.
> - Its image history shows a registry token passed as a build argument. The token can push to the repository holding `shipper`.
> - Many developers can pull the image.
>
> Trace the most serious path. Which settings fail to cut it? What do you do first?

> [!check]- Answer & Why  
> **The path**
>
> 1. Someone who can pull the image reads the token from its history.
> 2. They push different content and point `shipper:stable` at it.
> 3. Nodes run that content at their next restart.
> 4. As UID 0, it **owns** the key file, so it can read it without any capability.
> 5. It sends the key over the network.
> 6. The attacker authenticates as the node agent, limited by what that identity may do.
>
> No kernel vulnerability and no classic breakout is needed.
>
> **Settings that do not cut this path**
>
> - Dropped capabilities: ownership permissions still allow the read.
> - `no-new-privileges`: the process needs no further privilege.
> - Read-only root and read-only mount: the attack only needs to **read**.
> - Not privileged: the sensitive object was handed in directly.
>
> **Order of work**
>
> 1. **Revoke the token.**
> 2. **Check whether the tag already moved.** Compare its current digest with the digest from a trusted build record, and check what nodes are actually running. Pinning the current digest without this check could pin the attacker's image.
> 3. **Deploy a trusted digest** instead of the tag.
> 4. **Narrow the mount** to the log directories the shipper needs, after checking that they hold no credentials.
> 5. **Restrict outbound connections** to the log destination.
> 6. **Rebuild** using a secret mount.
> 7. If there is any sign of misuse, **replace the node credentials** and investigate.
>
> **Probes and controls**
>
| Cut | Should now fail | Should still work |
| --- | --- | --- |
| Token revoked | A registry login with the old token | The pipeline with its new credential |
| Narrow mount | Reading a canary file placed elsewhere in `/var/lib` | Reading logs |
| Egress limit | Connecting to a test address you control | Delivering logs |
| Digest pin | Moving a test tag changes nothing that is deployed | A deliberate digest update rolls out |
>
> **The lesson that joins the chapter:** a build mistake became a supply chain problem, and a launch mistake turned it into a node credential theft. Either cut helps, but each one leaves something for the other to fix.
