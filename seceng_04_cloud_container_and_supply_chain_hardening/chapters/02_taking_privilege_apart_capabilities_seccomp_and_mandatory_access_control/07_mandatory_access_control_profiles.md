## Mandatory Access Control Profiles

### Advance Organizer

This chapter takes "what can this process do?" apart into separate controls.

| Control | Question it answers |
| --- | --- |
| Linux capabilities | Which root powers does this process hold? |
| Seccomp filter | Which system calls may it make, with which argument values? |
| **Mandatory access control (this unit)** | **Which particular files and other objects may it touch, and how?** |

**The problem it solves.** A seccomp rule can allow or refuse the system call that opens a file. The file name, however, reaches the kernel as a *pointer* (a memory address where the text is stored), and a seccomp filter cannot follow it. Seccomp therefore cannot say "open this file, but not that one." Mandatory access control can.

**Refreshers**

- **Filesystem tree and mounts:** every file is reached by a path from `/`, and a mount attaches a filesystem, or with a bind mount an existing directory, at a point in that tree.
- **Capabilities:** root's power is split into named pieces, and a process can hold some without holding others.

**Words used below.** *Kubernetes* is a system that runs containers across machines. A *Pod* is its unit of one or more containers run together, a *PodSpec* is the YAML describing a Pod, and a *node* is a machine that runs Pods.

> [!question] Entry Prediction  
> A container process runs as UID 0. A file in the container is owned by UID 0 with mode `-rw-------`. The process runs `cat` on it and gets `Permission denied`.
>
> Is this possible? If so, what could cause it? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **It is possible.** The permission bits say the owner may read, but they are not the only rule the kernel can consult. A second rule list, set by the system's administrator, can refuse the access even though owner, mode and UID all look right. That rule list is the subject of this unit.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete case

A reporting service needs to read its configuration and write reports. Its container also holds a signing key that this process never needs to read.

This PodSpec asks for a rule list named `report-app`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report
spec:
  containers:
  - name: app
    image: registry.example/report:1.4
    securityContext:
      appArmorProfile:
        type: Localhost              # use a profile stored on the node
        localhostProfile: report-app # its name
```

The PodSpec only **names** the profile. The rules themselves must already be loaded into the kernel on the node:

```text
#include <tunables/global>

profile report-app {
  #include <abstractions/base>   # what ordinary programs need in order to start

  /usr/bin/*          rix,       # read and run the system tools
  /srv/app/config/*   r,         # read configuration
  /srv/app/out/*      rw,        # read and write finished reports
}
```

This is a trimmed teaching profile; a real one needs testing against the real program. In `rix`, `r` means read and `ix` means "run it, and keep the new program under this same profile."

**Inspect the running process from the node.** Suppose the container's main process has PID 4312 as the node sees it:

```console
node# cat /proc/4312/attr/current
report-app (enforce)

node# grep -E '^(Uid|CapEff)' /proc/4312/status
Uid:    0       0       0       0
CapEff: 00000000a80425fb
```

`enforce` means refusals really happen. The process is root, and its effective set includes `CAP_DAC_OVERRIDE` (bit 1), the capability that overrides most permission-bit checks.

**Probe it.** `kubectl exec` starts a command inside a running container. Both files below are `-rw------- root root`.

```console
$ kubectl exec report -c app -- cat /srv/app/config/db.conf
db_host=10.0.4.12

$ kubectl exec report -c app -- cat /srv/app/keys/signing.key
cat: /srv/app/keys/signing.key: Permission denied
```

The two files have the same owner and mode. Only the path differs, and no rule in the profile covers `/srv/app/keys/`.

#### Step 2: Representation

| Access by the confined process | Owner and mode allow? | Profile rule | Result |
| --- | --- | --- | --- |
| Read `config/db.conf` | Yes | `config/* r` | Allowed |
| Read `keys/signing.key` | Yes | none | **Refused** |
| Write `config/db.conf` | Yes | only `r` | **Refused** |
| Write `out/today.txt` (root-owned, `0600`) | Yes | `out/* rw` | Allowed |

(Paths are shortened; all sit under `/srv/app/`.)

```mermaid
flowchart TD
    A["Process asks to open a file"] --> B{"Owner, mode and<br/>capability checks pass?"}
    B -- No --> X["Refused.<br/>Policy is not consulted"]
    B -- Yes --> C{"Mandatory policy<br/>permits it?"}
    C -- No --> Y["Refused.<br/>Policy can record it"]
    C -- Yes --> Z["Access granted"]
```

#### Step 3: The abstract rule

A **Linux Security Module (LSM) policy** is a rule list that the kernel consults at fixed checkpoints built into its own code (called *hooks*). AppArmor and SELinux are two such modules. A process running under restrictive rules is said to be **confined**.

The policy is *mandatory*: the administrator sets it, and the confined process cannot opt out. Permission bits are *discretionary*: the file's owner chooses them.

> **Invariant:** for a confined process, a mandatory policy can only take access away. An access succeeds only if the ordinary checks allow it **and** the policy does not refuse it.

### First-Principles Mechanism & Misconceptions

#### Why ownership cannot undo it

The kernel keeps the loaded policy separately from the files' owner and mode fields. `chmod` and `chown` edit those fields. They do not edit the policy, so they cannot change its answer.

> [!question] Predict: the owner opens everything up  
> An administrator working outside the profile runs `chmod 777 /srv/app/keys/signing.key` in the container. The confined process then reads the file again. What happens?

> [!check]- Answer & Why  
> **Still refused.**
>
> - **Refute:** "The owner can relax the restriction." The new mode makes the ordinary check pass, but that check already passed. The refusal came from the profile, which still has no rule for this path.
> - **Repair:** to permit the read, someone with authority over the policy must change the profile and reload it. Owning the file does not give that authority.

#### Why the profile does not replace the other checks

> [!question] Predict: the profile says yes  
> A process runs as UID 1000 with an empty effective capability set, under `report-app`. `/srv/app/config/admin.conf` is `-rw------- root root`. The profile says `/srv/app/config/* r`. Can the process read it?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** "The profile now decides access, so permission bits no longer matter." A rule such as `config/* r` means the policy will not object. It does not hand out access.
> - **Repair:** the permission bits refuse UID 1000, and it has no capability to override them. The profile cannot reverse that.

The same applies to capabilities. An AppArmor profile also lists which capabilities the confined process may **use**, with lines such as `capability chown,`. `report-app` lists none. `CapEff` still shows the bits as held, but an attempt to use one is refused. A capability line in turn grants nothing to a process that does not hold that capability.

#### Path-based and label-based rules

The two common modules identify files differently.

- **Path-based (AppArmor):** rules name **paths**. The question is "what name is this process using to reach the file?"
- **Label-based (SELinux):** every process and file carries a **label**, a tag stored by the system (for files, usually as an extra attribute saved with the file). Rules say which process labels may act on which file labels.

An SELinux label has four colon-separated fields, `user:role:type:level`. Two fields matter here:

1. **Type.** A rule must allow the process's type to act on the file's type. Simplified: `allow container_t container_file_t:file { read write open getattr };`
2. **Categories**, the `c123,c456` part of the level. The process's categories must include all of the file's categories. This is how two containers with the same type are kept apart.

**Worked example.** The process label is `system_u:system_r:container_t:s0:c123,c456`. Assume owner and mode allow every read.

| File label (last two fields shown) | Type rule? | Categories covered? | Read |
| --- | --- | --- | --- |
| `container_file_t:s0:c123,c456` | Yes | Yes, same pair | Allowed |
| `container_file_t:s0:c789,c1000` | Yes | No | **Refused** |
| `shadow_t:s0` (the password-hash file's type) | No | Yes, none required | **Refused** |
| `container_file_t:s0` | Yes | Yes, none required | Allowed |

To predict a result, check the type first and then the categories. Both must pass.

In a PodSpec, the label parts are requested like this:

```yaml
securityContext:
  seLinuxOptions:
    type: container_t
    level: "s0:c123,c456"
```

A given node normally enforces one of the two systems, AppArmor or SELinux, so check which before writing the field. For AppArmor, the field is accepted for a whole Pod as well as for a single container, and where both are set, the container's own setting wins. [docs.kubernetes.io](https://v1-34.docs.kubernetes.io/docs/tutorials/clusters/apparmor/)[kubernetes](https://kubernetes.io/docs/tutorials/security/apparmor)

#### The denial audit log

A **denial audit log** is the kernel's record of accesses that the policy refused. You read it on the node, through the kernel log or the audit service's log file. One AppArmor record, wrapped for reading:

```text
audit: type=1400 audit(1798171322.412:88): apparmor="DENIED" operation="open"
  class="file" profile="report-app" name="/srv/app/keys/signing.key"
  pid=4390 comm="cat" requested_mask="r" denied_mask="r" fsuid=0 ouid=0
```

| Field | Meaning |
| --- | --- |
| `profile` | Which rule list refused |
| `name` | The path that was refused |
| `pid`, `comm` | Process ID as the node sees it, and command name |
| `requested_mask`, `denied_mask` | Access asked for, and the part refused |
| `fsuid`, `ouid` | User ID used for the file check, and the file owner's user ID |

`fsuid=0 ouid=0` shows root being refused access to a root-owned file.

An SELinux record is marked `avc: denied` and reports the two labels: `scontext` (the process) and `tcontext` (the target).

#### Boundary conditions

- **A missing log line proves little.** An explicit AppArmor `deny` rule refuses without logging unless written `audit deny`. SELinux `dontaudit` rules also silence records, and a flood of records can be rate-limited.
- **Logging is not always blocking.** AppArmor *complain* mode and SELinux *permissive* mode record violations and let them proceed (explicit AppArmor `deny` rules still block). Check for `(enforce)` or `permissive=0`.
- **Unconfined means unrestricted by this system.** `type: Unconfined` removes the AppArmor profile.
- **A default profile is general-purpose.** `type: RuntimeDefault` applies the container runtime's stock profile. It knows nothing about your signing key.
- **This is not a virtual machine.** The shared kernel enforces the policy. A flaw that lets an attacker control that kernel bypasses the profile. A container with a profile still has no guest kernel of its own.

### Contrasting Cases

#### Case A and Case B: allow only, or block some

`report-app` lists what is allowed. The profile below allows broadly and then blocks one directory:

```text
#include <tunables/global>

profile report-loose {
  #include <abstractions/base>
  file,                          # all file access
  capability,                    # all capabilities the process holds
  deny /srv/app/keys/** rw,      # except reading or writing here
}
```

`*` matches names within one directory. `**` also reaches into subdirectories.

Suppose the same key directory is also bind-mounted at `/mnt/backup/`.

```mermaid
flowchart LR
    P1["/srv/app/keys/signing.key"] --> F["One file,<br/>one stored label"]
    P2["/mnt/backup/signing.key"] --> F
```

| Policy | Read via `/srv/app/keys/` | Read via `/mnt/backup/` | Why |
| --- | --- | --- | --- |
| `report-loose` (path, block list) | Refused | **Allowed** | The `deny` line names only the first path; `file,` covers the second |
| `report-app` (path, allow list) | Refused | Refused | Neither path has an allow rule |
| SELinux, key labeled with other categories | Refused | Refused | Both paths reach the same label |

For path rules, prefer listing what is needed over listing what is forbidden.

#### Non-example

Running `chmod 600` on the key is **not** mandatory access control. The owner can reverse it, and `CAP_DAC_OVERRIDE` can bypass it. It is still worth doing, but it is a different control.

#### Faded example

A process runs as UID 1000 with no capabilities under this profile:

```text
profile job {
  #include <abstractions/base>
  /usr/bin/*            rix,
  /var/lib/job/in/*     r,
  /var/lib/job/out/**   w,
}
```

Unless stated otherwise, files and directories are owned by UID 1000 and their modes let the owner do what is asked.

> [!question] Complete the last four rows
>
| # | Access | Result and reason |
| --- | --- | --- |
| 1 | Read `in/a.csv` | *Worked:* bits allow (owner), `in/*` gives `r`, so **allowed** |
| 2 | Read `in/old/b.csv` | ? |
| 3 | Create `out/2026/r.txt` | ? |
| 4 | Read `in/secret.csv` (owned by root, `0600`) | ? |
| 5 | Read `out/2026/r.txt` after creating it | ? |

> [!check]- Answer & Why  
> 2. **Refused by the profile.** `in/*` does not cross into the `old/` subdirectory.  
> 3. **Allowed.** `**` reaches the subdirectory, `w` includes creating, and the bits allow it.  
> 4. **Refused by permission bits.** The profile's `r` does not grant what ownership and mode withhold.  
> 5. **Refused by the profile.** The rule gives `w` only. Owning a file you created does not add `r` to the profile.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a root process can be refused a file that it owns, and why `chmod` does not fix this.

> [!check]- Answer & Why  
> The kernel consults a mandatory policy in addition to the ownership, mode and capability checks. That policy is set by the administrator and can only take access away. `chmod` changes the file's mode, which the ordinary check reads. It does not change the policy, so the policy's refusal stands.

> [!question] 2. Discrimination and spiral link: the filesystem tree  
> An administrator renames `/srv/app/keys/signing.key` to `/srv/app/config/signing.key` on the same filesystem. Owner and mode are unchanged and allow root to read.
>
> (a) Can a process under `report-app` read it now?  
> (b) Under SELinux, if its original label carried categories the process lacks, can the process read it now?

> [!check]- Answer & Why  
> (a) **Yes.** The new path matches `/srv/app/config/* r`. Path rules judge the name used to reach the file.  
> (b) **No.** A rename within one filesystem keeps the file's label, so the category check still fails.
>
> A path rule protects a location, while a label rule follows the labeled file.

> [!question] 3. Novel transfer
>
> 
>
```yaml
spec:
  securityContext:
    appArmorProfile:
      type: Localhost
      localhostProfile: report-app
  containers:
  - name: app
    image: registry.example/report:1.4
  - name: helper
    image: registry.example/helper:2.0
    securityContext:
      appArmorProfile:
        type: Unconfined
```
>
> Which profile applies to each container? Write the fix, then state one isolation invariant and a probe that could fail.

> [!check]- Answer & Why  
> `app` inherits `report-app`. `helper` is **unconfined**, because its container-level setting overrides the Pod-level one. Reading only the top of the file would mislead you.
>
> **Fix:** give `helper` a profile written for its own needs. As an interim step, remove its override so it inherits `report-app`, then test that it still works.
>
> **Sample invariant:** "Every container in this Pod runs under an enforced profile."  
> **Probe:** from the node, read `/proc/<pid>/attr/current` for each container's processes. The check fails if any shows `unconfined` or lacks `(enforce)`. To test `report-app` itself, pair a config read that must succeed with a key read that must fail.

> [!question] 4. Reading the evidence  
> A teammate says: "There are no `DENIED` lines, so the profile refused nothing." Give two reasons this does not follow.

> [!check]- Answer & Why  
> Any two of these:
>
> - An explicit `deny` rule refuses silently unless marked `audit deny`.
> - Records can be rate-limited.
> - The teammate may be searching the wrong place, such as inside the container instead of the node's logs.
>
> An empty log is weak evidence. A probe that attempts the access and observes the result is stronger.

> [!question] 5. Spiral link: users, groups and capabilities  
> Under `report-app`, a UID 0 process holding `CAP_DAC_OVERRIDE` tries to write `/srv/app/out/x.txt`. The file is owned by UID 1000 with mode `0600`. The path rule says `rw`. What happens?

> [!check]- Answer & Why  
> **Refused.** UID 0 is not the owner, and mode `0600` gives others nothing, so the write depends on using `CAP_DAC_OVERRIDE`. The process holds it, but `report-app` has no `capability dac_override,` line, so it may not use it. The path rule alone is not enough.
>
> The least-privilege repair is usually to run the process as the UID that owns the output, rather than to add the capability.

### Retention Anchors

**Primitives**

- **LSM policy:** an administrator-set rule list that the kernel consults at hooks.
- **Path-based rule:** judges the path used.
- **Label-based rule:** judges the process label against the target label.
- **Denial audit log:** the node-side record of policy refusals.

**Causal edges**

- Ordinary checks pass → policy consulted → policy may refuse.
- Second path to a file → a path block list may miss it.
- Same label through any path → same label decision.
- PodSpec names a profile → the node must have it loaded.
- Container-level AppArmor setting → overrides the Pod-level one.

**Refuted misconceptions**

- "The owner can relax it." `chmod` and `chown` do not edit the policy.
- "The profile replaces permissions and capabilities." A profile grants neither; those checks still apply.
- "No log means no denial." Some refusals are silent.
- "A confined container is as isolated as a VM." It still shares the kernel that does the enforcing.
