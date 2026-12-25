## Host Mounts and Control Sockets

### Advance Organizer

**Where this fits.** You can now write a breakout path as *precondition → action → gain*, with evidence for each step and a cut point. This unit applies that method to the most direct opening in a container's isolation: **a host object deliberately mounted inside it**.

**The problem it solves.** A container is an ordinary host process with a private mount table. A **bind mount** adds an entry to that table which leads to a real host file or directory. The table is private, but the object it leads to is not a copy.

You will learn three ideas:

- **Writable host path**
- **Sensitive host location**
- **Runtime control socket**

**Refreshers**

- *Mount namespaces and the container root:* each container has its own mount table and root directory, and a bind mount makes an existing host path appear inside that tree.
- *Tracing a breakout path:* list what must be true, what the attacker does and what they gain, then break the chain at a chosen step.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| **Daemon** | A long-running background process that waits for work |
| **Unix socket** | A special entry in the filesystem through which two processes on one machine exchange messages. The server listens on it and a client connects to its path |
| **Scheduler (cron)** | A host daemon that runs commands at set times, reading its task list from files such as those in `/etc/cron.d` |
| **SSH key** | A secret file (private key) that proves identity for remote login. The server keeps a list of which keys may log in |

> [!question] Entry Prediction  
> A container runs as UID 0 and has no external network. The host's container runtime socket is bind-mounted into it **read-only**. Can code inside the container take control of the host?
>
> A) No, because the mount is read-only.  
> B) No, because there is no network.  
> C) Yes.
>
> Commit to an answer and one reason.

> [!check]- Answer & Why  
> **C.** The socket is reached through a file path, not through the network, so removing the network does not remove it. "Read-only" stops changes to the filesystem, but sending a message through a socket changes no file. The process receiving the message runs on the host, often as root, and acts on the request.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

A team runs a report generator. Its launch manifest is below. Each `volumes` entry reads `host source : container target : mode`, and a missing mode means read-write.

```yaml
services:
  report-builder:
    image: report-builder
    user: "0"
    network_mode: none          # own network namespace, no external network
    volumes:
      - /srv/reports/out:/out
      - /etc:/hostetc:ro        # added "to get the time zone"
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

Here is the view from inside (illustrative output, trimmed to the three host mounts):

```text
$ cat /proc/self/mountinfo
612 590 8:1 /srv/reports/out /out             rw,relatime     - ext4  /dev/sda1 rw
613 590 8:1 /etc             /hostetc         ro,relatime     - ext4  /dev/sda1 rw
614 590 0:24 /docker.sock    /run/docker.sock ro,nosuid,nodev - tmpfs tmpfs     rw,mode=755
```

Read each line by position:

| Position | Line 613 | Meaning |
| --- | --- | --- |
| 4th field | `/etc` | Which part of the source filesystem is mounted |
| 5th field | `/hostetc` | Where it appears in the container |
| 6th field | `ro,relatime` | Options **for this mount**. Read `ro` or `rw` here |
| Last field | `rw` | Options for the whole underlying filesystem, so the host can still write |

The third target shows as `/run/docker.sock` because in this image `/var/run` is a symbolic link (a path that points to another path) to `/run`.

Now check the identity that will use these mounts:

```text
$ id
uid=0(root) gid=0(root) groups=0(root)
$ cat /proc/self/uid_map
         0          0 4294967295
$ ls -l /run/docker.sock
srw-rw---- 1 root 998 0 Dec 25 08:00 /run/docker.sock
```

- The `uid_map` line shows that container UID 0 **is** host UID 0. No user-namespace remapping is in effect.
- The leading `s` in `srw-rw----` means "socket".
- The owner, `root`, has read and write permission, so this process may connect.

#### Stage 2: Representation

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 430" width="100%" role="img" aria-label="Three host mounts and their gains (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Three host mounts and their gains (svg_diagram)</title>  
<rect x="0" y="0" width="760" height="430" fill="`#ffffff`" />  
<text x="380" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">Three mounts, three different gains (svg_diagram)</text>  
<rect x="10" y="40" width="240" height="375" rx="8" fill="`#eef4fb`" stroke="`#1f4e79`" />  
<rect x="340" y="40" width="410" height="375" rx="8" fill="`#f4f4f4`" stroke="`#555555`" />  
<text x="130" y="65" text-anchor="middle" font-weight="bold" fill="`#111111`">Container (UID 0)</text>  
<text x="130" y="83" text-anchor="middle" fill="`#333333`">private mount table</text>  
<text x="545" y="70" text-anchor="middle" font-weight="bold" fill="`#111111`">Host</text>  
<rect x="25" y="110" width="210" height="46" fill="`#ffffff`" stroke="`#1f4e79`" />  
<text x="130" y="138" text-anchor="middle" fill="`#111111`">/out (rw)</text>  
<rect x="360" y="110" width="370" height="46" fill="`#ffffff`" stroke="`#555555`" />  
<text x="545" y="138" text-anchor="middle" fill="`#111111`">/srv/reports/out: report files only</text>  
<rect x="25" y="190" width="210" height="46" fill="`#ffffff`" stroke="`#1f4e79`" />  
<text x="130" y="218" text-anchor="middle" fill="`#111111`">/hostetc (ro)</text>  
<rect x="360" y="190" width="370" height="46" fill="`#fff3d6`" stroke="`#9a6700`" />  
<text x="545" y="218" text-anchor="middle" fill="`#111111`">/etc: password records, keys, tokens</text>  
<rect x="25" y="270" width="210" height="46" fill="`#ffffff`" stroke="`#1f4e79`" />  
<text x="130" y="298" text-anchor="middle" fill="`#111111`">/run/docker.sock (ro)</text>  
<rect x="360" y="270" width="120" height="46" fill="`#fde2e2`" stroke="`#a11d1d`" />  
<text x="420" y="298" text-anchor="middle" fill="`#111111`">socket</text>  
<rect x="520" y="270" width="210" height="46" fill="`#fde2e2`" stroke="`#a11d1d`" />  
<text x="625" y="298" text-anchor="middle" fill="`#111111`">runtime daemon (root)</text>  
<rect x="520" y="350" width="210" height="50" fill="`#fde2e2`" stroke="`#a11d1d`" />  
<text x="625" y="371" text-anchor="middle" fill="`#111111`">new container with</text>  
<text x="625" y="389" text-anchor="middle" fill="`#111111`">host / mounted rw</text>  
<line x1="235" y1="133" x2="358" y2="133" stroke="`#222222`" stroke-width="1.5" marker-end="url(#arrow_mnt)" />  
<text x="295" y="125" text-anchor="middle" font-size="11" fill="`#111111`">write reports</text>  
<line x1="360" y1="213" x2="237" y2="213" stroke="`#222222`" stroke-width="1.5" marker-end="url(#arrow_mnt)" />  
<text x="295" y="205" text-anchor="middle" font-size="11" fill="`#111111`">secrets read</text>  
<line x1="235" y1="293" x2="358" y2="293" stroke="`#222222`" stroke-width="1.5" marker-end="url(#arrow_mnt)" />  
<text x="295" y="285" text-anchor="middle" font-size="11" fill="`#111111`">API requests</text>  
<line x1="480" y1="293" x2="518" y2="293" stroke="`#222222`" stroke-width="1.5" marker-end="url(#arrow_mnt)" />  
<line x1="625" y1="316" x2="625" y2="348" stroke="`#222222`" stroke-width="1.5" marker-end="url(#arrow_mnt)" />  
</svg>

#### Stage 3: Abstract rule

A **writable host path** is host-backed storage that the container can actually change. The mount must be `rw` **and** the normal permission checks must allow the write. It leads to host control when the host later **runs or trusts** what was written.

A **sensitive host location** is a path whose contents control the host or prove identity to it.

| Host path | What lives there | Danger if readable | Danger if writable |
| --- | --- | --- | --- |
| `/` | Everything | All secrets | Full control |
| `/etc` | Accounts, scheduled tasks, service definitions | Password records, service tokens | Add a task or account that the host honors |
| `/root`, `/home` | Users' files and SSH material | Private keys | Add a key to the allowed-login list |
| `/run`, `/var/run` | Sockets of host daemons | A socket inside still accepts connections | The same, plus changing files there |
| `/var/lib/docker` | Runtime data, including other containers' files and settings | Their data and secrets | Tamper with other containers |
| `/usr`, `/opt` | Programs the host may run | Configuration or embedded secrets | Replace a program that root runs |

A **runtime control socket** is the Unix socket through which clients command the container runtime, for example `/var/run/docker.sock`, `/run/containerd/containerd.sock` or `/run/crio/crio.sock`. For a root-run runtime with default access control, **being able to connect means being able to command a root daemon**.

> **Invariant:** nothing reachable through the container's mount table lets it (1) change what the host runs or trusts, (2) read what authenticates someone to the host, or (3) command a host process more powerful than itself.

---

### First-Principles Mechanism & Misconceptions

#### Why a bind mount crosses the boundary

A mount namespace controls **which names a process can look up**. A bind mount gives the process a name that resolves to a host object.

Once lookup succeeds, the shared kernel applies its usual checks to that object: owner and permission bits, capabilities and security-module policy. The namespace adds no extra "this belongs to the host" refusal. A virtual machine has its own guest kernel; a container does not.

#### Why a socket is worse than a file

A file holds data. A socket leads to a **process that performs actions**.

The daemon does the work with **its own** identity and its own view of the host. The container's mount table, capabilities and system-call filter restrict the container's processes. They do not restrict what the daemon does on request.

#### Misconception 1: "Mounting the socket read-only stops API requests"

> [!question] Predict  
> On the read-only socket mount, which command fails?
>
> 1. `chmod 666 /run/docker.sock`
> 2. `curl --unix-socket /run/docker.sock http://localhost/version`
>
> (`curl` sends a web-style request. `--unix-socket` sends it through the socket instead of the network.)

> [!check]- Answer & Why  
> **Only command 1 fails**, with `Read-only file system`. Changing permission bits modifies the filesystem. Command 2 connects to a listening process and exchanges messages, which modifies nothing on the filesystem. It returns the daemon's version information.

**Refute.** To connect, the kernel requires write *permission* on the socket, meaning the permission bits must allow it. Its read-only *filesystem* refusal covers changes to stored files and directories, not traffic through a socket.

With the same access, a client can send a `POST` request (one that asks the server to create or do something) to `/containers/create` with a body like this:

```json
{
  "Image": "report-builder",
  "HostConfig": { "Binds": ["/:/host"] }
}
```

After a second request starts it, the new container has the **entire host filesystem** mounted read-write. The `:ro` on the old socket mount has no effect on the mounts the daemon creates.

**Repair.** `:ro` describes filesystem changes, not requests. To cut this path, **remove the socket mount**.

#### Misconception 2: "A read-only host mount is harmless"

> [!question] Predict  
> `/hostetc` is read-only and the container has no external network. Can this mount still cause harm? Name the route.

> [!check]- Answer & Why  
> **Yes, through disclosure.** UID 0 here can read root-owned secrets. It can then copy them into `/out`, which is a host directory that other people or programs may read. Having no network blocks a direct login from this container, but it does not undo the disclosure. A stolen credential also works from wherever it is later used.

**Refute.** Read-only protects **integrity** (nothing gets changed). It does nothing for **confidentiality** (who can read).

**Repair.** Judge a read-only mount by what it reveals. Also check **every** mountinfo line below it. A *submount*, meaning a separate mount nested inside the directory, may remain `rw`, depending on the runtime, its version and the kernel.

#### Boundary conditions

| Change | Effect on the paths above |
| --- | --- |
| User namespace maps container UID 0 to an unprivileged host UID | Root-only files and the `root`-owned socket normally refuse access. World-readable files remain readable |
| Container runs as a non-root UID | Same benefit, **unless** its UID or one of its groups matches the file or socket |
| All capabilities dropped, still UID 0 | UID 0 still **owns** root's files and this socket, so owner permissions still apply |
| Runtime itself runs without root | Socket control yields that host user's power rather than root |
| Security-module policy denies access | The path is blocked at that step; confirm it in the denial audit log |

---

### Contrasting Cases

|  | A: Hidden socket | B: Writable task folder | C: Non-example |
| --- | --- | --- | --- |
| Mount | `/var/run:/host-run:ro` | `/etc/cron.d:/jobs` | `/srv/reports/in:/in:ro` |
| What is exposed | Every socket under the directory | The host scheduler's task files | Report inputs only, no secrets, sockets or submounts |
| Route (UID 0, no remap) | Connect to `/host-run/docker.sock` | Write a task file; the host runs it as root | Read the data the job is meant to read |
| Host control? | **Yes** | **Yes** | **No** |
| Decision | Remove | Remove | Keep |

**Case A is easy to miss** because the manifest never says "docker". Mountinfo can mislead too:

```text
620 590 0:24 / /host-run ro,nosuid,nodev - tmpfs tmpfs rw,mode=755
```

The `/` in the 4th field means the top of **that `tmpfs` filesystem** (the host's `/run`), not the host's root directory. Search inside the mount with `find /host-run -type s`, where `-type s` selects sockets.

**Writable does not automatically mean host control.** `/out` is a writable host path. If people only read its PDF files, the gain is tampering with reports. If a host root task runs `/srv/reports/out/publish.sh`, the same mount becomes a route to root.

#### Worked Example: review `report-builder`

**Step 1. Inventory the host mounts.** Mountinfo shows `/out` (rw), `/hostetc` (ro) and `/run/docker.sock` (ro).  
*Why first:* you cannot judge an opening you have not listed.

**Step 2. Establish identity.** UID 0, unremapped.  
*Why:* the same mount has a different effect under a different identity.

**Step 3. Ask what each mount can change, reveal or command.**

- `/out` changes report files. Assume you confirmed that the host never executes them.
- `/hostetc` reveals host secrets.
- The socket commands a root daemon.

**Step 4. Trace the worst path.**

| Precondition | Action | Gain | Evidence |
| --- | --- | --- | --- |
| Attacker runs code in the container | Connect to the socket | Access to the runtime API | `ls -l` output and a `/version` reply |
| API accepts create and start | Request a container with host `/` mounted | Read and write any host file | Default runtime access control (confirm no authorization restriction is configured) |

**Step 5. Cut.** Remove the socket mount. Replace all of `/etc` with the single file the job needs.

```yaml
services:
  report-builder:
    image: report-builder
    user: "10001:10001"         # second layer, not the main cut
    network_mode: none
    volumes:
      - /srv/reports/in:/in:ro
      - /srv/reports/out:/out   # host directory must be writable by 10001
      - /etc/localtime:/etc/localtime:ro
```

The `/in` mount is how the job receives its inputs. Recreate the container so that the new mount table takes effect.

**Step 6. Probe the invariant.**

```bash
awk '{print $5, $6}' /proc/self/mountinfo   # every target and mode is on your approved list
find / -type s 2>/dev/null                  # no runtime socket appears
touch /in/probe                             # expected: Read-only file system
```

Run the first two probes against the **old** container as well. They should expose the problem there; a probe that cannot fail proves nothing. If the old container may already have been compromised, removing the mount does not reverse changes made through it.

**If a service truly needs runtime information,** keep the socket outside its container. A small separate broker process can hold the socket and answer only the specific read request required. The broker then becomes powerful and needs its own review.

#### Faded Example: your turn

```yaml
services:
  log-shipper:
    image: log-shipper
    user: "0"
    volumes:
      - /var/log/app:/logs:ro
      - /run:/host/run:ro
      - /opt/agent:/agent
```

Facts: no user namespace; the host runs a root-run Docker daemon; host root executes `/opt/agent/update.sh` hourly; the application logs contain no secrets.

**Given step:** the inventory is `/logs` (ro), `/host/run` (ro) and `/agent` (rw).

> [!question] Complete the review
>
> 1. Which mounts give host control?
> 2. Write each path as precondition → action → gain.
> 3. Which mounts must go?

> [!check]- Answer & Why  
> **`/host/run`:** UID 0 runs code → connects to `/host/run/docker.sock` → commands the root daemon. The `:ro` does not stop requests.
>
> **`/agent`:** UID 0 can write → changes `update.sh` → host root executes it within the hour.
>
> **Remove both.** If the shipper needs a configuration file from `/opt/agent`, mount only that file read-only, after checking that it holds no host-level secrets. **Keep `/logs`** because it matches the service's job and, under the stated facts, meets the invariant.
>
> Fixing only one mount leaves a complete second path.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a read-only socket mount does not stop API requests.

> [!check]- Answer & Why  
> The read-only setting blocks changes to the filesystem. Connecting to a socket and sending requests changes no file; it passes messages to a listening process. Connection still depends on permission bits and policy, and the daemon then acts with its own power.

> [!question] 2. Discrimination  
> All containers run as UID 0 without a user namespace. Which mounts give a route to host control?
>
> a) `/srv/site:/site:ro`, public web pages only, no submounts  
> b) `/root/.ssh:/keys:ro`, holding a private key allowed to log in as host root; the container can reach the host's login port  
> c) `/srv/cache:/cache`, read only by this container  
> d) `/etc/systemd/system:/units`, where the host's service manager loads service definitions

> [!check]- Answer & Why  
> **b and d.**
>
> - **b:** reading is enough, because the key authenticates as root.
> - **d:** the container can change a service definition that the host later runs as root. It takes effect only after a reload, restart or reboot, which is a precondition to record.
> - **a:** it reveals only public content.
> - **c:** it is writable, but nothing on the host runs or trusts its contents.

> [!question] 3. Novel transfer  
> A colleague says this is safe: "It isn't root, it has no capabilities, and the socket is read-only." (`group_add` gives the process an extra group.) Evaluate the claim and state the fix.
>
> 
>
```yaml
services:
  dashboard:
    image: dashboard
    user: "2000:2000"
    group_add: ["998"]
    cap_drop: ["ALL"]
    volumes:
      - /run/docker.sock:/var/run/docker.sock:ro
```
>
> On this host the socket is `root:998` with mode `0660`, and the daemon runs as root.

> [!check]- Answer & Why  
> **It is not safe.** Group 998 has read and write permission, so the process may connect without being UID 0 or holding any capability. `:ro` does not filter requests. The process can ask the root daemon to start a container with host `/` mounted.
>
> **Fix:** remove the socket mount and the extra group. If the dashboard needs a container list, provide it through a narrow broker.
>
> **Probe:** inside the new container, no runtime socket appears, and group 998 is absent from `id`.

> [!question] 4. Spiral link: filesystem tree and mount namespaces
>
> 
>
```text
701 650 8:1 /home /backup-src ro,relatime - ext4 /dev/sda1 rw
```
>
> a) Can the container write through this mount? Can the host still write?  
> b) The container has a private mount table. Why can it still read the host's files?

> [!check]- Answer & Why  
> **a)** The container cannot write through this mount because its per-mount option is `ro`. The host can still write: the underlying filesystem is `rw`.
>
> **b)** A private mount table separates the list of mounts, not the files behind them. Path lookup under `/backup-src` reaches the same files as the host's `/home`, subject to permission and policy checks. Private keys there are a disclosure risk.

---

### Retention Anchors

**Primitives**

- **Writable host path:** the container can change host-backed storage.
- **Sensitive host location:** its contents control the host or authenticate to it.
- **Runtime control socket:** a path that accepts commands for the runtime daemon.

**Causal edges**

- Writable path + host runs or trusts the content → host code execution or control
- Readable secret + a way to carry or use it → authentication as someone else
- Connectable socket + root daemon → host root
- Private mount table + bind mount → separate list of mounts, **same host object**

**Refuted misconceptions**

- "A read-only socket mount blocks requests." It blocks filesystem changes only.
- "A read-only host mount is harmless." It can disclose credentials.
- "Dropping capabilities neutralizes the mount." Ownership and group permissions still apply.
- "No network means no socket access." A path-based Unix socket is reached through the filesystem.

**Review order:** list mounts → check identity → ask *change, reveal, command?* → trace → remove or narrow → probe.
