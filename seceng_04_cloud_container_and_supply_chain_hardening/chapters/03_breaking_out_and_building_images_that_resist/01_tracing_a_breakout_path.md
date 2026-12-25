## Tracing a Breakout Path

### Advance Organizer

**Goal:** Start from "an attacker can run code inside this container". Write the chain of steps that ends in an effect on the host, prove each step from a real setting, and mark where to break the chain.

**Prerequisite refreshers**

- **Attack paths and invariants:** an attack path is a chain of steps, each with conditions that must hold, and an invariant is a statement that must stay true, checked by a probe that can fail.
- **One kernel:** a container is an ordinary host process sharing the host kernel, so it is *not* isolated the way a virtual machine (VM) is.
- **Which layer said no:** an operation succeeds only if every applicable check (permission bits, capabilities, seccomp, security module) allows it.

**Words this unit uses**

| Term | Plain meaning |
| --- | --- |
| Orchestrator | Software that places containers on machines (here, Kubernetes) |
| Node | One of those machines, which is the host |
| Pod | The unit the orchestrator schedules (here, one container) |
| Manifest or PodSpec | The YAML file saying how the pod should be set up |
| `hostPath` volume | A bind mount of a node directory into the container |
| `securityContext` | The manifest section for user ID, capabilities and seccomp |
| Node agent | An ordinary program on the node, outside any container, that does maintenance when asked over the network |

**When to use this procedure:** you have a manifest and can inspect the running container or a test copy of it. You assume the attacker *already* runs code in the application. How they got in is a separate path.

> [!question] Entry Prediction  
> A teammate says this pod is safe: it has no capabilities, its mounts are read-only, seccomp is on, and the image has no `curl`.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-api
spec:
  containers:
    - name: app
      image: registry.example/report-api:4.2
      env:
        - name: NODE_IP            # the node's IP address
          valueFrom:
            fieldRef: { fieldPath: status.hostIP }
      securityContext:
        runAsUser: 0
        allowPrivilegeEscalation: false   # sets no_new_privs
        readOnlyRootFilesystem: true
        capabilities: { drop: ["ALL"] }
        seccompProfile: { type: RuntimeDefault }  # the runtime's standard filter
      volumeMounts:
        - { name: agent-dir, mountPath: /agent, readOnly: true }
  volumes:
    - name: agent-dir
      hostPath: { path: /var/lib/node-agent, type: Directory }
```
>
> The app reads `/agent/status.json` to show node health. Can an attacker running code in `app` affect the node? Commit to yes or no, and name the setting you think matters most.

> [!check]- Answer & Why  
> **Yes, if the mounted directory holds a credential and the node agent is reachable.** The setting that matters most is the pair `runAsUser: 0` and the `hostPath` mount. The other settings each refuse something real, but the path below never asks for any of those things. You cannot decide this from the manifest alone, which is why the next section collects evidence.

---

### Conceptual Why + Worked Example

#### Why tracing works

Container isolation is a set of specific refusals. A path built only from operations that nothing refuses needs no software bug. So for every step you ask two things: *what facts does this step rest on?* and *which layer would say no?*

**Precondition-action-gain notation** writes one step as:

$$
\{p_1,\ p_2,\ \dots\} \xrightarrow{\ \text{action}\ } \text{gain}
$$

All the preconditions $p$ must be true for the action to work. The gain then becomes a precondition of the next step.

**Evidence for each step** means every precondition carries a label:

- **[observed]**: you saw it in the running system.
- **[declared]**: a manifest, config or document says so. This shows intent, not behavior.
- **[?]**: you are assuming it.

A path containing any **[?]** is a hypothesis, not yet a finding.

A **cut point** is a change that makes at least one precondition false. You prove it with a probe that succeeds before the change and fails after it.

#### Collect the evidence

Inside the container (a test copy with a few diagnostic commands):

```console
$ id
uid=0(root) gid=0(root) groups=0(root)

$ cat /proc/self/uid_map
         0          0 4294967295

$ grep -E '^(CapEff|CapBnd|NoNewPrivs|Seccomp):' /proc/self/status
CapEff: 0000000000000000
CapBnd: 0000000000000000
NoNewPrivs:     1
Seccomp:        2

$ grep ' /agent ' /proc/self/mountinfo
731 702 8:1 /var/lib/node-agent /agent ro,relatime - ext4 /dev/sda1 rw

$ ls -ln /agent
-rw-r--r-- 1 0 0 212 Dec 20 09:14 status.json
-rw------- 1 0 0  65 Dec 20 09:14 token

$ python3 -c 'import os,socket; socket.create_connection((os.environ["NODE_IP"],7443),3); print("connected")'
connected
```

On the node, `ss -ltn` lists listening TCP ports:

```console
$ ss -ltn 'sport = :7443'
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
LISTEN  0       4096          0.0.0.0:7443       0.0.0.0:*
```

The agent's config file on the node:

```yaml
listen: 0.0.0.0:7443            # 0.0.0.0 means every address the node has
tokens:
  - file: /var/lib/node-agent/token
    allow: ["GET /v1/jobs", "POST /v1/jobs"]
jobsRunAsUser: 0                # POST /v1/jobs runs the command you send
```

**How to read it**

- The one `uid_map` line maps every ID to itself, so UID 0 inside is UID 0 on the node.
- `CapEff` and `CapBnd` of zero mean no capabilities.
- `Seccomp: 2` means a filter is active.
- In `mountinfo`, the fourth field (`/var/lib/node-agent`) is the directory on the disk, the fifth (`/agent`) is where it appears, and `ro` means read-only.

#### Write the path

**Step 1: take the token**

| Precondition | Evidence |
| --- | --- |
| Attacker runs code as the app process | given |
| That process is UID 0, the same UID 0 as the node's | [observed] `id`, `uid_map` |
| `/agent` is the node's agent directory | [observed] `mountinfo` |
| `token` is owned by UID 0, mode `0600` | [observed] `ls -ln` |

**Action:** read `/agent/token`. **Gain:** the agent's bearer credential.

*Why it works:* the process **owns** the file, so ordinary permission bits allow the read. No capability is needed, so dropping all of them changes nothing here. A read-only mount stops writes, and this step only reads.

**Step 2: become an accepted caller**

| Precondition | Evidence |
| --- | --- |
| Attacker holds the token | gain of step 1 |
| Agent listens on an address other machines can use | [observed] `ss` |
| The pod can connect to it | [observed] connection probe |
| Agent accepts this token | [declared] config |

**Action:** send `GET /v1/jobs` with the token. **Gain:** authenticated access.

*Why it works:* a bearer credential identifies whoever holds it. The pod has its own network namespace, but a separate namespace is not a block on traffic to the node's address. Seccomp allows the calls used to open, read and connect, because the app needs them too.

**Step 3: run a command on the node**

| Precondition | Evidence |
| --- | --- |
| Attacker has authenticated access | gain of step 2 |
| This token may call `POST /v1/jobs` | [declared] config |
| Jobs run as UID 0 on the node | [declared] config |

**Action:** submit a command as a job. **Gain (host effect):** command execution as root on the node.

*Why it works:* the **agent** starts the command, outside the container. The container's namespaces, capability limits and seccomp filter do not apply to it.

To upgrade the [declared] rows, submit a harmless `id` job on a test node and check that it reports `uid=0`.

```mermaid
flowchart TD
    S0["Start: code runs in the app container"]
    S1["Gain 1: node agent token"]
    S2["Gain 2: accepted by the node agent"]
    S3["Host effect: root command on the node"]
    S0 -->|"Step 1: read /agent/token<br/>needs UID 0 and token in the mount"| S1
    S1 -->|"Step 2: connect to port 7443<br/>needs network reach"| S2
    S2 -->|"Step 3: POST a job<br/>needs permission to run commands"| S3
    A["Cut A: mount only public status files"] -.->|"token not visible"| S1
    B["Cut B: run as UID 10001"] -.->|"reader not the owner"| S1
    C["Cut C: node blocks pod traffic to 7443"] -.->|"no connection"| S2
```

No step used a software flaw. Each one used a permission that somebody granted.

#### Choose the cut points

| Candidate change | Precondition made false | Cuts the path? |
| --- | --- | --- |
| Remove `curl` from the image | none | No: the app's own language opens connections |
| Remove `cat` and the shell | none | No: the app's own code reads files |
| Keep `drop: ["ALL"]` | none | No: step 1 uses ownership |
| Mount only a status-only directory | token is visible | **Yes, step 1** |
| Run as UID 10001 | reader owns the token | **Yes, step 1** |
| Node firewall blocks pod traffic to 7443 | pod can connect | **Yes, step 2** |

Removing a tool the attacker can replace leaves every precondition true.

Use more than one cut, so that one later mistake does not reopen the path. First have the agent write `status.json` into `/var/lib/node-agent/public/`, with the token staying in the parent directory. Then change the pod:

```yaml
      securityContext:
        runAsUser: 10001
        runAsGroup: 10001
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: { drop: ["ALL"] }
        seccompProfile: { type: RuntimeDefault }
      volumeMounts:
        - { name: agent-status, mountPath: /agent, readOnly: true }
  volumes:
    - name: agent-status
      hostPath: { path: /var/lib/node-agent/public, type: Directory }
```

| Invariant | Probe inside the pod | Expected after the fix |
| --- | --- | --- |
| The token is not visible | `test ! -e /agent/token` | succeeds |
| The app is not root | `id -u` | `10001` |
| The agent is unreachable | the connection probe above | fails (needs cut C) |
| Control: the app still works | `test -r /agent/status.json` | succeeds |

Run each probe on the old pod first, to see that it can give the bad result. Cut A also hides whether cut B works, so test B on a copy that keeps the old mount and expect `Permission denied`.

---

### Faded Example

A `billing-worker` pod, with the relevant lines only:

```yaml
      securityContext:
        runAsUser: 10001
        capabilities: { drop: ["ALL"] }
        # allowPrivilegeEscalation is not set, so no_new_privs is not requested
      volumeMounts:
        - { name: backup, mountPath: /backup, readOnly: true }
  volumes:
    - name: backup
      hostPath: { path: /opt/backup-agent }
```

```console
$ id
uid=10001 gid=10001 groups=10001
$ cat /proc/self/uid_map
         0          0 4294967295
$ grep -E '^(CapBnd|NoNewPrivs):' /proc/self/status
CapBnd: 0000000000000000
NoNewPrivs:     0
$ ls -ln /usr/local/bin/as-root
-rwsr-xr-x 1 0 0 17232 Nov  3 11:02 /usr/local/bin/as-root
$ ls -ln /backup
-r-------- 1 0 0 65 Nov  3 11:02 api.key
```

Team notes say `as-root` is a debugging helper that runs any command given to it. The backup agent's documentation says it listens on node port 9000, and that a holder of `api.key` can "restore" files to any node path as root.

**Step 1 (done for you)**

- **Preconditions:** code execution (given). `NoNewPrivs` is 0 [observed]. `as-root` is set-UID, owned by root and executable by others [observed]. It runs any command [declared].
- **Action:** run a command through `as-root`.
- **Gain:** code running as UID 0 in the container.

> [!question] Fill in the rest
>
> 1. Write step 2 as preconditions, action and gain.
> 2. Write step 3. Which precondition is still **[?]**, and what probe settles it?
> 3. Name one manifest line that cuts step 1.
> 4. Deleting `cat` does not cut this path. Would deleting `as-root` cut it? Why is that different?

> [!check]- Answer & Why
>
> 1. **Preconditions:** UID 0 (gain of step 1). `api.key` is owned by UID 0, mode `0400` [observed]. It is visible at `/backup` [observed]. UID 0 is not remapped [observed]. **Action:** read it through `as-root`. **Gain:** the backup agent credential. The empty `CapBnd` does not help, because the owner bit allows the read.
> 2. **Preconditions:** the credential (gain of step 2). The pod can connect to node port 9000 **[?]**. The key permits restores as root [declared]. **Action:** request a restore of attacker-chosen content. **Gain:** a file written anywhere on the node as root. No connection test or `ss` output was given, so run a connection probe from the pod. Until then this is a hypothesis.
> 3. `allowPrivilegeEscalation: false`. With `no_new_privs` set, the set-UID bit no longer changes the user ID.
> 4. **Yes, for this route.** The attacker can bring their own file reader, but cannot *create* a set-UID root program without already being root. Ask of any removed item: **can the attacker supply it themselves?** Setting `no_new_privs` is still the stronger change, because it also covers set-UID programs you failed to notice. Also remove the key from the mounted directory.

---

### Boundary Conditions & Failure Modes

**1. The same setting can give a different result.** A user namespace maps container UID 0 to an unprivileged node UID. On a plain bind mount with no ID translation, a node-root file then shows as owner `65534` ("nobody"), and mode `0600` refuses the read.

Kubernetes turns this on with `hostUsers: false`, a feature that became generally available in version 1.36. For volumes, though, it uses ID-mapped mounts, which translate file ownership at mount time. A container's root therefore still sees node-root files as its own. In the worked example, `hostUsers: false` **alone would not cut step 1**. Trust `ls -ln` inside the pod over the name of a setting. [kubernetes](https://kubernetes.io/blog/2026/04/23/kubernetes-v1-36-userns-ga/)

**2. A network rule may not cover the path.** A Kubernetes `NetworkPolicy` is the manifest object for allowing or blocking pod traffic. It cannot be your cut C here, because a pod and its own node can always exchange traffic regardless of the policy. Put the block on the node, and probe it. [kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies)

**3. There may be a second route.** A copy of the token in an environment variable or another mount gives the same gain. A gain is cut only when *every* route to it is cut. "I found no path" means only that none appeared in the evidence you collected.

**4. Some steps do need a flaw.** Containers share the node's kernel, so a kernel bug can cross the boundary even with careful settings. That precondition cannot be read from a manifest. Its cuts are different: patch the kernel, narrow the seccomp filter, or add a sandboxed runtime or VM.

**5. Evidence goes stale.** File modes, agent config and running pods change. Rerun the probes after every change.

**6. A cut can break the workload.** Always pair it with a control probe showing that the legitimate job still works.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem
>
> 
>
```yaml
      # image: no shell, no curl
      securityContext:
        runAsUser: 10001
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
          add: ["DAC_READ_SEARCH"]   # bypasses permission checks for reading
        seccompProfile: { type: RuntimeDefault }
      volumeMounts:
        - { name: agent, mountPath: /host-agent, readOnly: true }
  volumes:
    - name: agent
      hostPath: { path: /var/lib/deploy-agent }
```
>
> Observed on a test copy (`getcap` lists a file's capabilities):
>
> 
>
```console
Uid:    10001
CapEff: 0000000000000000
CapBnd: 0000000000000004
NoNewPrivs:     0
$ cat /proc/self/uid_map
         0          0 4294967295
$ getcap /usr/local/bin/pack
/usr/local/bin/pack cap_dac_read_search=ep
$ ls -ln /host-agent
-rw------- 1 0 0 65 Oct  8 16:40 token
```
>
> Documentation says `pack` archives any named file to its output. The node shows a listener on `0.0.0.0:8200`, and a connection from the pod succeeds. The agent config says this token may call `POST /v1/deploy`, which runs a supplied script as root.
>
> Decode `CapBnd`. Write the full path with evidence labels. Give two independent cuts and one probe. Do the missing shell and the read-only settings matter?

> [!check]- Answer & Why  
> **Decode:** hex `4` is binary `0100`, so only bit 2 is set, which is `CAP_DAC_READ_SEARCH`. The app's `CapEff` is empty, but executing `pack` can grant the capability: the file carries it, the bounding set permits it, and `NoNewPrivs` is 0.
>
> **Path**
>
> 1. {code execution (given); `pack` has the file capability [observed]; bit 2 in bounding set [observed]; `NoNewPrivs` 0 [observed]; token mounted [observed]; `pack` outputs any named file [declared]} → run `pack` on the token → **agent token**.
> 2. {token; agent listening [observed]; pod can connect [observed]; agent accepts token [declared]} → authenticate → **accepted caller**.
> 3. {accepted caller; token may deploy [declared]; scripts run as root [declared]} → submit a script → **root execution on the node**.
>
> **Cuts (any two that are independent):**
>
> - Stop mounting the token.
> - Set `allowPrivilegeEscalation: false`, so executing `pack` confers no capability.
> - Remove the `add` line, so the bounding set no longer permits it (`pack` itself will then fail to run).
> - Block port 8200 on the node.
>
> If `pack` is needed for legitimate files, make those files readable by the app's group and then remove the capability.
>
> **Probe:** run `pack /host-agent/token`. It succeeds before a step 1 cut and must fail after it. The control is that the intended files are still shipped.
>
> **Shell and read-only:** neither cuts anything. The app's code can execute `pack` directly, and every step before the host effect only reads or connects. UID 10001 also did not help, because a capability supplied what ownership did not.

> [!question] Transfer: two proposals for the original `report-api`  
> Judge each one on its own.
>
> - **A.** Keep the manifest, but run the pod in a sandboxed runtime: a VM with its own guest kernel. The same directory is shared in, and the node's IP stays reachable.
> - **B.** Keep the runtime, but make the node agent listen only on `127.0.0.1`.
>
> Which proposal cuts the path, at which step, and on what assumption?

> [!check]- Answer & Why  
> **A does not cut it.** [Inference] If the runtime preserves the directory's ownership and leaves networking unchanged, all three steps still hold. A VM boundary resists attacks on the shared kernel, and this path never attacks the kernel. What you deliberately pass through a boundary (a directory, a network route) is not stopped by it.
>
> **B cuts step 2.** The pod's `127.0.0.1` belongs to the pod's own network namespace, so it cannot reach the node's loopback listener. This assumes the pod keeps its own network namespace. The setting `hostNetwork: true` would put it in the node's network namespace and reopen the step. Also confirm that legitimate remote callers do not need the agent, and probe from the pod.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| `hostPath` or a bind mount | What is in that directory, and who can read it? |
| `runAsUser: 0` | Is it the node's UID 0 on this mount? |
| `NoNewPrivs: 0` | Which set-UID or file-capability programs are present? |
| A token or key | What accepts it, and can the pod reach that? |
| A program that acts on request | Under whose identity does the action run, and where? |

**Invariants to keep**

- No credential for a node service is visible inside an application container.
- An application process has no route to UID 0 or to extra capabilities.
- Every claimed cut has a probe that once succeeded, now fails, and leaves the control working.

**Error traps**

- "Breakout needs a vulnerability." Granted access can be enough.
- "We removed the tool." Check whether the attacker can supply it.
- "Read-only, so safe." Reading a credential can lead to writing somewhere else.
- "The manifest says so." That is [declared], not [observed].
- "It is a container, so it is contained." It shares the node's kernel, and whatever you hand into it.
