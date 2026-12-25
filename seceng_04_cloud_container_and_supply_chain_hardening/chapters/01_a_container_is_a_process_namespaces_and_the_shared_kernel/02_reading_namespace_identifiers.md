## Reading Namespace Identifiers

### Advance Organizer

**Goal.** Given two running processes on one Linux machine, you will write the commands that list their namespace links and state, type by type, which views they share.

**Prerequisite refresher (ch01.it01).** A containerized process is one ordinary host process, but what it sees from inside can differ from what the host sees.

**When to use this.** Use it when someone says "that process is isolated, it's in a container" and you need evidence.

**Link to ch00.it01.** A process learns about the system by asking the kernel through system calls. Because the kernel answers, it can give two processes different answers to the same kind of question.

> [!question] Entry Prediction  
> A web server runs in a container. You compare it with a shell running directly on the host.
>
> 1. Is the container "in a namespace" (one), or in several?
> 2. Will the web server differ from the host shell in every respect the kernel can separate?

> [!check]- Answer & Why
>
> 1. **Several.** Namespaces come in separate types, and every process belongs to one namespace of each type.
> 2. **Not necessarily.** Each type is chosen independently. A process can have its own namespace of one type and use the same one as the host for another.
>
> The host shell is in namespaces too. Being in a namespace is normal for every process and does not by itself mean "isolated".

### Conceptual Why + Worked Example

#### Start with what you can see

Linux shows a folder for each process under `/proc`. Inside it, the `ns` folder holds one entry per namespace membership.

Each entry is a **symbolic link**, a file-like entry that points to a target. `ls -l` displays it as `name -> target`.

```text
net -> net:[4026531840]
```

| Part | Meaning |
| --- | --- |
| `net` (left) | Name of the entry |
| `net:` | The namespace **type** |
| `4026531840` | The **identifier** of the particular namespace |

#### The three ideas

1. A **kernel namespace** is an object inside the kernel that holds one view of one kind of system resource. For example, the `mnt` type governs which mount table a process sees.
2. The **namespace links** under `/proc/<pid>/ns` tell you which namespace of each type a process belongs to. `<pid>` stands for a process ID.
3. A view is **shared** for a type when both processes' links show the same identifier. It is **separate** when the identifiers differ.

You can picture each process as carrying a key-value map: the key is the type, and the value is the identifier. Your job is to compare two maps, key by key.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" width="100%" role="img" aria-label="Two processes pointing to namespace objects (svg_diagram)">  
<title>Shared versus separate views (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="290" fill="`#ffffff`" />  
<text x="320" y="22" font-size="14" text-anchor="middle" fill="#111" font-family="sans-serif">Shared versus separate views (svg_diagram)</text>  
<rect x="10" y="50" width="140" height="220" rx="8" fill="`#eef2ff`" stroke="#333" />  
<text x="80" y="155" font-size="13" text-anchor="middle" fill="#111" font-family="sans-serif">Host shell</text>  
<text x="80" y="175" font-size="12" text-anchor="middle" fill="#111" font-family="sans-serif">PID 1200</text>  
<rect x="490" y="50" width="140" height="220" rx="8" fill="`#fff4e5`" stroke="#333" />  
<text x="560" y="155" font-size="13" text-anchor="middle" fill="#111" font-family="sans-serif">Web server</text>  
<text x="560" y="175" font-size="12" text-anchor="middle" fill="#111" font-family="sans-serif">PID 4821</text>  
<text x="320" y="64" font-size="12" text-anchor="middle" fill="#111" font-family="sans-serif">mnt: two objects = separate</text>  
<rect x="180" y="72" width="120" height="34" fill="`#eef2ff`" stroke="#333" />  
<text x="240" y="93" font-size="11" text-anchor="middle" fill="#111" font-family="monospace">mnt:[4026531841]</text>  
<rect x="340" y="72" width="120" height="34" fill="`#fff4e5`" stroke="#333" />  
<text x="400" y="93" font-size="11" text-anchor="middle" fill="#111" font-family="monospace">mnt:[4026532610]</text>  
<line x1="150" y1="89" x2="180" y2="89" stroke="#333" marker-end="url(#arr09)" />  
<line x1="490" y1="89" x2="460" y2="89" stroke="#333" marker-end="url(#arr09)" />  
<text x="320" y="139" font-size="12" text-anchor="middle" fill="#111" font-family="sans-serif">net: two objects = separate</text>  
<rect x="180" y="147" width="120" height="34" fill="`#eef2ff`" stroke="#333" />  
<text x="240" y="168" font-size="11" text-anchor="middle" fill="#111" font-family="monospace">net:[4026531840]</text>  
<rect x="340" y="147" width="120" height="34" fill="`#fff4e5`" stroke="#333" />  
<text x="400" y="168" font-size="11" text-anchor="middle" fill="#111" font-family="monospace">net:[4026532615]</text>  
<line x1="150" y1="164" x2="180" y2="164" stroke="#333" marker-end="url(#arr09)" />  
<line x1="490" y1="164" x2="460" y2="164" stroke="#333" marker-end="url(#arr09)" />  
<text x="320" y="214" font-size="12" text-anchor="middle" fill="#111" font-family="sans-serif">user: one object = shared</text>  
<rect x="255" y="222" width="130" height="34" fill="`#e8f7e8`" stroke="#333" />  
<text x="320" y="243" font-size="11" text-anchor="middle" fill="#111" font-family="monospace">user:[4026531837]</text>  
<line x1="150" y1="239" x2="255" y2="239" stroke="#333" marker-end="url(#arr09)" />  
<line x1="490" y1="239" x2="385" y2="239" stroke="#333" marker-end="url(#arr09)" />  
</svg>

The type names are only **labels** for now. You do not need to know what each one controls in order to compare them.

#### Worked example: host shell versus containerized web server

All sample output in this unit is **[Unverified]**: it was constructed for teaching and not captured from a real machine. Your numbers will differ.

**Step 1: Find the PIDs, from the host.**

```console
$ ps -e -o pid,user,args
    PID USER     COMMAND
   1200 alex     -bash
   4821 root     web-server --port 8080
```

*Why:* the container's process is an ordinary host process, so the host's process list includes it. Taking both PIDs from the same list ensures they are numbered the same way.

**Step 2: List the reference process's links.**

`sudo` runs a command as root. `$$` is shorthand for the current shell's own PID, here 1200. Leading columns are trimmed below.

```console
$ sudo ls -l /proc/$$/ns
cgroup -> cgroup:[4026531835]
ipc -> ipc:[4026531839]
mnt -> mnt:[4026531841]
net -> net:[4026531840]
pid -> pid:[4026531836]
pid_for_children -> pid:[4026531836]
time -> time:[4026531834]
time_for_children -> time:[4026531834]
user -> user:[4026531837]
uts -> uts:[4026531838]
```

*Why:* "shared" and "separate" are comparisons, so you need something to compare against.

**Step 3: List the target's links.**

```console
$ sudo ls -l /proc/4821/ns
cgroup -> cgroup:[4026532685]
ipc -> ipc:[4026532612]
mnt -> mnt:[4026532610]
net -> net:[4026532615]
pid -> pid:[4026532613]
pid_for_children -> pid:[4026532613]
time -> time:[4026531834]
time_for_children -> time:[4026531834]
user -> user:[4026531837]
uts -> uts:[4026531838]
```

*Why root:* the process belongs to another user (root), and Linux restricts who may read these links.

Look closely at the last line. It matters in Step 4.

**Step 4: Pair the rows by name and compare the full identifiers.**

| Type | Host shell 1200 | Web server 4821 | Verdict |
| --- | --- | --- | --- |
| cgroup | 4026531835 | 4026532685 | separate |
| ipc | 4026531839 | 4026532612 | separate |
| mnt | 4026531841 | 4026532610 | separate |
| net | 4026531840 | 4026532615 | separate |
| pid | 4026531836 | 4026532613 | separate |
| time | 4026531834 | 4026531834 | **shared** |
| user | 4026531837 | 4026531837 | **shared** |
| uts | 4026531838 | 4026531838 | **shared** |

*Why skip the `_for_children` rows:* they are not extra types. They say which namespace the process's **new child processes** will be placed in. Note any mismatch with the main row, but don't count them as additional views.

**Step 5: State the result precisely.**

"Process 4821 has views separate from shell 1200 for cgroup, ipc, mnt, net and pid, and shares time, user and uts."

This disproves two common beliefs:

- **"A container is one namespace."** The output shows one membership *per type*.
- **"A container is separated from the host in every type by default."** This one shares three.

**[Inference]** Common runtime setups often leave `time` and `user` shared, but defaults depend on the runtime, its version and its configuration. The `uts` result here describes only this example. Read the links instead of assuming.

A separate identifier means a separate *view* of one kind of resource. Both processes still make system calls to the **same kernel**.

#### Turn a claim into a probe

**Invariant:** "Process 4821 does not share the `net` view with the host shell."

```console
$ sudo readlink /proc/$$/ns/net /proc/4821/ns/net
net:[4026531840]
net:[4026532615]
```

`readlink` prints only a link's target. The probe **passes** if there are two lines and they differ. It **fails** if they match. With fewer than two lines, the result is **unknown**.

### Faded Example

A second process, `batch-worker` with PID 5307, runs in a container. Use the same host shell (PID 1200) as the reference.

> [!question] Fill the blanks  
> **(a)** Write the command that lists the worker's namespace links.
>
> 
>
```console
$ ________________________________
```
>
> **(b)** Fill in every verdict.
>
| Type | Shell 1200 | Worker 5307 | Verdict |
| --- | --- | --- | --- |
| cgroup | 4026531835 | 4026532790 | ___ |
| ipc | 4026531839 | 4026532839 | ___ |
| mnt | 4026531841 | 4026532718 | ___ |
| net | 4026531840 | 4026531840 | ___ |
| pid | 4026531836 | 4026532721 | ___ |
| time | 4026531834 | 4026531834 | ___ |
| user | 4026531837 | 4026531837 | ___ |
| uts | 4026531838 | 4026532719 | ___ |
>
> **(c)** Write a one-line probe for the invariant "the worker has a separate `mnt` view from the shell".

> [!check]- Answer & Why  
> **(a)** `sudo ls -l /proc/5307/ns`. The path selects the process, and root is needed to read another user's links.
>
> **(b)** Shared: **net, time, user**. Separate: **cgroup, ipc, mnt, pid, uts**.
>
> - `ipc` ends in `839` for both, but the full numbers differ (`4026531839` and `4026532839`). Compare every digit.
> - `net` is shared here although it was separate for the web server. Being containerized does not fix the answer for any type.
>
> **(c)** `sudo readlink /proc/$$/ns/mnt /proc/5307/ns/mnt`  
> It passes only if it prints two different lines.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| You read without enough permission | You get an error or no output | Record **unknown**, then retry as root |
| `readlink` fails | It usually prints no error message, and two empty results can look "equal" | Require two non-empty values |
| The process exits between steps | The PID disappears, or is later reused by another program | Re-check the PID and command with `ps` |
| You compare readings from different machines or boots | The numbers have no common meaning | Read both on the same running kernel, at about the same time |
| Your reference shell is itself in a container | "Shared" means shared with that container, not with the host | Confirm where the reference runs |
| You check one process and describe the whole container | Other processes in it may have different memberships | Probe each process your claim covers |
| Older kernel | Some entries, such as `time`, may be absent | Record "not present" |
| You judge from one number | An identifier alone does not say "host" or "container" | Always compare with a reference |

These links show **membership only**. They do not show what each view contains, or what the process is permitted to do.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> Your host shell has PID 2210. A process called `report-job` has PID 6644 and runs as another user.
>
> First, write the two listing commands. Then give a verdict for each type from these readings.
>
| Type | Shell 2210 | Job 6644 |
| --- | --- | --- |
| cgroup | 4026531835 | 4026532905 |
| ipc | 4026531839 | *(nothing printed)* |
| mnt | 4026531841 | 4026532901 |
| net | 4026531840 | 4026532904 |
| pid | 4026531836 | 4026531836 |
| time | 4026531834 | 4026531834 |
| user | 4026531837 | 4026531837 |
| uts | 4026531838 | 4026532902 |

> [!check]- Answer & Why
>
> 
>
```console
$ sudo ls -l /proc/2210/ns
$ sudo ls -l /proc/6644/ns
```
>
> - **Separate:** cgroup, mnt, net, uts.
> - **Shared:** pid, time, user.
> - **Unknown:** ipc. A missing value is no evidence of either sharing or separation. Re-read it, and check that the process still exists.

> [!question] 2. Transfer: two containers compared with each other  
> An **orchestrator** (software that decides how and where containers run) started two containers together. You read one process from each.
>
| Type | Host shell | Process A | Process B |
| --- | --- | --- | --- |
| ipc | 4026531839 | 4026533003 | 4026533003 |
| mnt | 4026531841 | 4026533010 | 4026533020 |
| net | 4026531840 | 4026533001 | 4026533001 |
| pid | 4026531836 | 4026533011 | 4026533021 |
| user | 4026531837 | 4026531837 | 4026531837 |
>
> Which of these views do A and B share with each other? Which does each share with the host? A colleague says, "Each container is its own namespace." What is wrong with that?

> [!check]- Answer & Why
>
> - **A with B:** ipc, net and user are shared. mnt and pid are separate.
> - **A with host, and B with host:** only user is shared.
> - **The error:** a container is not a single namespace. Membership is per type, and two containers can share one type while being separate in another. Sharing with each other is also a different question from sharing with the host.

> [!question] 3. Transfer: from a configuration file to evidence  
> A **PodSpec** is a configuration that describes containers to run together, used by the Kubernetes orchestrator. It is often written in YAML, a text format that uses indentation to nest maps and lists.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
spec:
  hostPID: true
  containers:
    - name: app
      image: example.com/app:1.0
```
>
> Which row do you expect to read **shared** with the host? How would you verify it, if the app's host PID is 8123? Does this line tell you the verdicts for the other types?

> [!check]- Answer & Why
>
> - **Expected:** `pid`. `hostPID: true` requests the host's namespace of that type.
> - **Probe**, run on the machine hosting the container:  
>   `sudo readlink /proc/$$/ns/pid /proc/8123/ns/pid`  
>   Two identical lines confirm that the view is shared.
> - **Other types:** this line does not settle them. Other settings and runtime behavior matter, so read each link.
>
> The file states what was **requested**. The links show what the running process **has**.

### Retention Anchors

**Decision triggers**

- Someone says "it's in a container, so it's isolated": ask "separate in which types, compared with which process?"
- A configuration mentions sharing something with the host: find the matching row and probe it.

**Procedure**

1. Find both PIDs on the host.
2. Run `sudo ls -l /proc/<pid>/ns` for each.
3. Pair the rows by type and compare the full identifiers.
4. Record **shared**, **separate** or **unknown** for each type.

**Invariants**

- Same kernel, same type, same identifier means a shared view.
- Same type with a different identifier means a separate view.
- A verdict for one type tells you nothing certain about another.

**Error traps**

- "A container is one namespace."
- "Containers are separate from the host in every type by default."
- "No output means they match."
- "A separate view means a separate kernel."
