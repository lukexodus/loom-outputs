## Gaining Privilege at Program Launch

### Advance Organizer

**Where this sits.** You are in Chapter 2, taking privilege apart. So far you have read what a process holds *right now*. This unit asks what it can hold **after it starts another program**.

**Refresher on the five capability sets.** *Permitted* is what a process may switch on, *effective* is what the kernel checks now, *bounding* is a ceiling on what a program file can add, and *inheritable* and *ambient* are two ways to carry capabilities into a new program.

**Link to users and permission checks.** The kernel compares a process's user ID with a file's owner and permission bits, and UID 0 (root) gets special treatment.

**Problem solved.** An attacker with a foothold as an ordinary user looks for a program file that gives more than they already have. You will learn to find such files and derive exactly what they give.

> [!question] Entry Prediction  
> A process in a container runs as UID 1000 with no permitted or effective capabilities. Its bounding set is `00000000a80425fb`. It launches a program file owned by root whose listing reads `-rwsr-xr-x`.
>
> What user ID and capabilities can the new program use? Commit to an answer before reading on.

> [!check]- Answer & Why  
> It runs with **effective UID 0**, and its permitted and effective sets are both `00000000a80425fb`.
>
> The `s` in the listing tells the kernel to run the program with the file owner's user ID. The owner is root, and the kernel also gives root the capabilities allowed by the bounding set. The launcher's empty sets do not prevent this.

---

### Concrete-to-Abstract Model

#### Four terms first

- **Launch (`execve`)** is the system call that replaces the program inside a process. The PID stays the same, and the kernel recalculates privilege at this moment.
- **Real UID** records who the process is running for.
- **Effective UID** is the ID used for permission checks.
- A **containerfile** is the recipe used to build an image.

#### One program, three files

This lab image makes two copies of `grep`, a text-search program. **Use it only as a lab**, never in production.

```dockerfile
FROM debian:trixie-slim
RUN apt-get update && apt-get install -y libcap2-bin
RUN cp /usr/bin/grep /usr/local/bin/rootgrep && chmod 4755 /usr/local/bin/rootgrep
RUN cp /usr/bin/grep /usr/local/bin/netgrep && setcap cap_net_raw+ep /usr/local/bin/netgrep
USER 1000
```

Inspect the files. `getcap` prints capabilities stored on a file.

```text
$ ls -l /usr/bin/grep /usr/local/bin/netgrep /usr/local/bin/rootgrep
-rwxr-xr-x 1 root root ... /usr/bin/grep
-rwxr-xr-x 1 root root ... /usr/local/bin/netgrep
-rwsr-xr-x 1 root root ... /usr/local/bin/rootgrep

$ getcap /usr/bin/grep /usr/local/bin/netgrep /usr/local/bin/rootgrep
/usr/local/bin/netgrep cap_net_raw=ep
```

Notice that `ls -l` shows nothing unusual for `netgrep`.

From a shell in the container, use each copy to read its **own** status:

```text
<program> -E '^(Uid|CapPrm|CapEff|CapBnd|NoNewPrivs):' /proc/self/status
```

With the bounding set `a80425fb` (a common container default), you would see:

| Program | Real UID | Effective UID | `CapPrm` and `CapEff` |
| --- | --- | --- | --- |
| `grep` | 1000 | 1000 | `0000000000000000` |
| `rootgrep` | 1000 | **0** | `00000000a80425fb` |
| `netgrep` | 1000 | 1000 | `0000000000002000` (bit 13, `NET_RAW`) |

`NET_RAW` allows a program to read and build network packets directly.

#### The three concepts

**Set-user-ID root binary.** A *binary* is an executable program file. This one is owned by root and has the set-user-ID mode bit (the leading `4` in `4755`). Launching it makes the effective UID 0, whoever launched it.

**File capabilities.** These are capabilities stored on a file, in an *extended attribute* (labeled data kept alongside the contents). The file holds a permitted list, an inheritable list, and one effective on/off bit. In `cap_net_raw=ep`, `p` means permitted and `e` means switch it on at launch. The user ID does not change.

**`no_new_privs` flag.** This is a per-process, one-way switch. Once set, children inherit it and it cannot be cleared. It tells the kernel that a launch must not grant new privilege. Status shows it as `NoNewPrivs: 1`.

Restart the lab with the flag set, and both copies behave like plain `grep` when launched from the shell: UID 1000 and no capabilities.

#### The structure

```mermaid
flowchart TD
    A["Process calls execve on a file"] --> N{"no_new_privs set?"}
    N -- "no" --> S["Honor set-user-ID: effective UID becomes file owner"]
    N -- "yes" --> T["Ignore set-user-ID bit"]
    S --> R{"Real or effective UID is 0?"}
    T --> R
    R -- "yes" --> Y["Treat file as granting all capabilities"]
    R -- "no" --> Z["Use only capabilities stored on the file"]
    Y --> C["Compute new permitted set, applying bounding set"]
    Z --> C
    C --> K{"Stored effective bit on, but a stored permitted capability is missing?"}
    K -- "yes" --> X["Launch fails"]
    K -- "no" --> M{"no_new_privs set?"}
    M -- "yes" --> I["Remove anything not already permitted before launch"]
    M -- "no" --> E["Set effective set and start program"]
    I --> E
```

#### The derivation rules

In these formulas, $P$ is the process before launch, $F$ is the file's grant, $B$ is the bounding set, and a prime ($'$) means after launch. $\cap$ means "in both" and $\cup$ means "in either".

1. **Flag.** If `no_new_privs` is set, treat the set-user-ID bit as absent.
2. **UID.** Otherwise, a set-user-ID file changes the effective UID to the file's owner.
3. **File grant.** If the real or effective UID is 0, treat $F_{prm}$ and $F_{inh}$ as "all". The effective bit counts as on if the effective UID is 0. For other users, use what is stored on the file.
4. **Ambient.** $A'$ is empty if the file has file capabilities or changes the user or group ID. Otherwise $A' = A$.
5. **Permitted.**

   $$
   P'_{prm} = (P_{inh} \cap F_{inh}) \cup (F_{prm} \cap B) \cup A'
   $$
6. **Safety check.** If the file's stored effective bit is on and a stored permitted capability did not arrive, the launch fails.
7. **Flag limit.** With `no_new_privs`, keep only $P'_{prm} \cap P_{prm}$.
8. **Effective.** If the effective bit is on, $P'_{eff} = P'_{prm}$. Otherwise $P'_{eff} = A'$.

**Invariant.** With `no_new_privs` set, a launch never adds a capability to the permitted set, and a set-user-ID bit never changes the UID.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: "non-root" with everything dropped

A *PodSpec* is the part of a Kubernetes manifest that says how to run containers. The image below still contains `rootgrep`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-worker
spec:
  containers:
    - name: app
      image: registry.example/report:1.4
      securityContext:
        runAsUser: 1000
        runAsNonRoot: true
        capabilities:
          drop: ["ALL"]
```

An attacker controls a shell in this container and launches `rootgrep`.

| Step | Result | Why |
| --- | --- | --- |
| Before | UID 1000; permitted, bounding, inheritable, ambient all empty | Non-root user, and `ALL` was dropped |
| Flag | `NoNewPrivs: 0` | Nothing in the spec sets it |
| UID | Effective UID becomes **0** | The file is set-user-ID and owned by root |
| File grant | "All" | The effective UID is now 0 |
| Permitted | Empty | "All" limited by an empty bounding set is empty |
| Effective | Empty | It copies the empty permitted set |

**Result: UID 0 with no capabilities.** That is still a gain. The program now passes owner checks on root-owned files, so it can read `/etc/shadow`, the file of password hashes. A set-user-ID program that can write could change other root-owned files, unless something else such as a read-only mount stops it.

`runAsNonRoot: true` checks the user the container **starts** as. It does not govern later launches.

**Repair.** Add one line under `securityContext`:

```yaml
        allowPrivilegeEscalation: false   # sets no_new_privs
```

Now step 1 ignores the set-user-ID bit, so the effective UID stays 1000.

Also remove the files in the containerfile, before the final `USER` line:

```dockerfile
RUN find / -xdev -type f -perm /6000 -exec chmod a-s {} +
RUN rm -f /usr/local/bin/netgrep
```

`/6000` matches set-user-ID files and their group-ID counterparts (set-group-ID). `-xdev` keeps the search from crossing into other mounts.

Finally, pair the invariant "the image ships no privilege-granting files" with a probe that can fail. This is a step in a CI (automated build) workflow:

```yaml
- name: Reject privilege-granting files
  run: |
    docker run --rm --user 0 report:candidate sh -ec '
      ids=$(find / -xdev -type f -perm /6000)
      caps=$(getcap -r /)
      test -z "$ids$caps" || { echo "$ids"; echo "$caps"; exit 1; }'
```

The image needs `getcap` installed. If it is missing, the step fails instead of passing silently.

#### Faded practice: you finish the derivation

> [!question] Complete the launch of `netgrep`  
> The caller is a UID 1000 shell with empty permitted, inheritable and ambient sets, and `NoNewPrivs: 0`. The file has `cap_net_raw=ep`.
>
> Steps 1 to 4 are done for you: no UID change, the stored grant applies, and $A'$ is empty.
>
> - **Case A:** $B$ = `00000000a80425fb`. Find the new permitted and effective sets.
> - **Case B:** $B$ = `00000000a80405fb` (bit 13 removed). What happens?

> [!check]- Answer & Why  
> **Case A:** both sets are `0000000000002000`. The stored permitted list `NET_RAW` is inside $B$, so it arrives. The stored effective bit switches it on.
>
> **Case B:** the **launch fails** with "Operation not permitted". $F_{prm} \cap B$ is empty, yet the file's effective bit is on. The kernel refuses to start a program that may assume it has the capability. The bounding set blocked the gain.

#### Misconception repair

**"Running as non-root guarantees there is no way back to root."** False. Non-root describes the process now. A set-user-ID root binary changes the effective UID at the next launch. Dropping capabilities limits what that root identity gets but does not stop the UID change.

**"`no_new_privs` strips privileges the process already holds."** False. Here is a container that runs as root with the flag set:

```text
Uid:         0  0  0  0
CapPrm:      00000000a80425fb
CapEff:      00000000a80425fb
NoNewPrivs:  1
```

The flag limits **gains at launch**. It removes neither UID 0 nor held capabilities. A process already holding the capability to change user IDs (`SETUID`) can still do so by calling the system call directly. To reduce current privilege, change the user and drop capabilities.

**Two wider traps.**

- A container is not a virtual machine. Without a user namespace, the UID 0 gained here is UID 0 to the kernel shared with the host, restricted by the container's other limits.
- A clean *CVE scan* (matching installed software against a list of publicly known flaws) says little about this risk. Your own set-user-ID helper can have no listed flaw and still hand out root.

---

### Exit Check (Production & Transfer)

> [!question] Explain and repair  
> A team deploys a packet checker with this setting:
>
> 
>
```yaml
securityContext:
  runAsUser: 1000
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
    add: ["NET_RAW"]
```
>
> A start script's shell (its `CapPrm` is zero) launches `/usr/local/bin/pktprobe`, which has `cap_net_raw=ep`. The program starts, then gets "permission denied" when opening the network. The image also contains a set-user-ID root `/usr/local/bin/backup-helper`.
>
> 1. Explain causally why `pktprobe` has no `NET_RAW`.
> 2. A teammate changes `allowPrivilegeEscalation` to `true`. What does each of the two programs now get?
> 3. Write a narrower repair and state how you would test it.

> [!check]- Answer & Why  
> **1.** The bounding set contains `NET_RAW`, so the safety check passes and the program starts. The flag then removes anything the calling shell did not already have permitted. The shell had nothing, so `pktprobe` gets nothing. Adding a capability to the PodSpec did not put it in this non-root shell's permitted set.
>
> **2.** `pktprobe` keeps UID 1000 and gets `NET_RAW` (`0x2000`) in permitted and effective. `backup-helper` gets **effective UID 0 plus `NET_RAW`**. The change fixes the checker and also reopens the route to root.
>
> **3.** Keep UID 1000, `drop: ["ALL"]` and `add: ["NET_RAW"]`. Set `allowPrivilegeEscalation: true`, and remove the set-user-ID bit from `backup-helper` and every other such file in the image. `pktprobe` should be the only file with stored capabilities.
>
> Test three things:
>
> - A file search finds no set-user-ID or set-group-ID files.
> - `getcap -r /` lists only `pktprobe` with `cap_net_raw=ep`.
> - The running checker shows UID 1000 and `CapEff: 0000000000002000`.
>
> The probe from the worked example must be adjusted to allow exactly that one capability entry and nothing else.
>
> **The trade-off:** the flag is now off, so protection depends on the image contents and the small bounding set. Also check mounted directories, which `-xdev` skips.
>
> An alternative is to run as UID 0 with only `NET_RAW` and keep the flag on. That works because the caller already holds the capability, but it gives the whole application root's file ownership. Also, if `backup-helper` really needs its bit to work, redesign that task before removing it.

---

### Retention Anchors

**Core primitives**

- A set-user-ID root binary changes the **effective UID** to 0 at launch.
- File capabilities add **specific capabilities** without changing the UID, and `ls -l` does not show them.
- `no_new_privs` is a one-way, inherited limit on **gains at launch**.

**Causal edges**

- Set-user-ID root → effective UID 0 → root's "all" grant → limited by the bounding set (plus any inheritable capabilities).
- File capability → stored list limited by the bounding set → new permitted set.
- `no_new_privs` → set-user-ID ignored, and the new permitted set cannot exceed the old one.

**Boundary conditions**

- An empty bounding set does not stop a change to UID 0.
- The "before" process is whoever calls `execve`. A container runtime starting your **first** program may still hold capabilities that a later shell does not, so inspect the running process.
- A set-user-ID root file that *also* has file capabilities, run by a non-root user, gets only the stored ones.
- A mount with the `nosuid` option ignores both mechanisms, and Linux ignores both on scripts.
- Inside a user namespace, the gained root identity is relative to that namespace.
- Kubernetes treats `allowPrivilegeEscalation` as true for `privileged: true` containers (a switch granting very broad access) and those given `SYS_ADMIN`.
- These rules assume the kernel's default special treatment of root, which a rarely changed per-process setting can turn off.
