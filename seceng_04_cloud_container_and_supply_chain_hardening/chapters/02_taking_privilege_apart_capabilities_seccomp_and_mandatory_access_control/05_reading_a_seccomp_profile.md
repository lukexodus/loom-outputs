## Reading a Seccomp Profile

### Advance Organizer

**Where you are.** Linux capabilities control which *privileged operations* a process may perform. This unit adds a different control, on which *requests to the kernel* a process may make at all.

**What you bring**

- **System calls (ch00.it01):** a program asks the kernel for things such as opening a file or creating a network connection by making a system call, a named request with arguments.
- **JSON (ch00.it04):** `{ }` holds a key-value map, `[ ]` holds a list, and numbers are written in ordinary decimal.
- **One shared kernel (ch01.it08):** every container on a machine sends its system calls to the same kernel. A container is not a virtual machine (VM) with a kernel of its own.

**The problem solved.** Linux offers several hundred system calls, and one program typically needs only some of them. Each call it can reach is kernel code an intruder can try to abuse. A filter can stop a call before the kernel carries it out.

**What you will be able to do:** given a profile and a call, predict whether the call passes the filter, returns an error, or kills the process.

This unit assumes 64-bit Intel/AMD Linux (`x86_64`) and the JSON profile style that common container runtimes accept.

> [!question] Entry Prediction  
> A filter has one rule about `openat` (the usual system call for opening a file): **allow it, with no conditions**.
>
> A process running as UID 1000 calls `openat` to read `/etc/shadow`. The file is owned by root, belongs to group `shadow`, and has mode `0640`. The process is not in that group.
>
> 1. Does the file open?
> 2. Could you edit the filter so that `openat` works for files under `/app` but not under `/etc`?
>
> Write down yes or no, plus a reason, for each.

> [!check]- Answer & Why
>
> 1. **No.** The filter lets the request through, and then the kernel checks the permission bits as usual. UID 1000 is neither the owner nor in the group, and "other" has no read bit.
> 2. **No.** The filter cannot read the path text. The model below shows why.

### Concrete-to-Abstract Model

#### Start with what you can observe

Inside a running container, you inspect its first process:

```console
$ grep -E 'CapEff|NoNewPrivs|Seccomp' /proc/1/status
CapEff:          00000000a80425fb
NoNewPrivs:      0
Seccomp:         2
Seccomp_filters: 1
```

You already know the capability line and the `no_new_privs` flag. `Seccomp: 2` means **a filter is in force** (`0` means none). It does not tell you what the filter allows. For that, you read the profile.

#### Concept 1: the system-call filter (seccomp)

**Seccomp** (short for "secure computing") is a kernel feature that examines each system call a process makes, *before* the kernel does the requested work. The description of the filter, written as a JSON file, is called a **profile**.

In Kubernetes (software that runs containers across machines), the YAML describing a group of containers (a *PodSpec*) can point to a profile:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-worker
spec:
  containers:
    - name: app
      image: registry.example/report-worker:1.4
      securityContext:
        seccompProfile:
          type: Localhost          # use a profile file stored on the machine
          localhostProfile: profiles/report-worker.json
```

The other values of `type` are `RuntimeDefault` (the container runtime's built-in profile) and `Unconfined` (no filter). If nothing is set, the result is normally `Unconfined`, unless the cluster administrator has changed that default.

The runtime installs the filter before your program starts. Child processes inherit it, and a process cannot remove it.

#### Concept 2: the default action

Here is a small profile:

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 1,
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    { "names": ["read", "write"], "action": "SCMP_ACT_ALLOW" }
  ]
}
```

`architectures` names the processor types the profile is written for. The **default action**, `defaultAction`, applies to every call that no rule matches. Here, anything other than a matching `read` or `write` gets it.

An **action** is the filter's verdict. These are the ones you need:

| Action | Does the call run? | What happens to the program |
| --- | --- | --- |
| `SCMP_ACT_ALLOW` | It proceeds to the kernel | Gets the kernel's normal result, success or failure |
| `SCMP_ACT_ERRNO` | No | Receives an error number and keeps running |
| `SCMP_ACT_KILL_PROCESS` | No | The whole process is ended, with no chance to react |

An **error number** (*errno*) is the code saying why a call failed. `1` is named `EPERM` and usually prints as "Operation not permitted". `defaultErrnoRet` chooses the number for the default action, and `errnoRet` does the same inside a rule. If omitted, it is `1`.

You may also see `SCMP_ACT_KILL` or `SCMP_ACT_KILL_THREAD`. Both end only the calling *thread* (one line of execution inside a process), so a program with several threads can keep running. Other action names exist but are not used here.

#### Concept 3: the per-call rule

Each entry in `syscalls` is a **rule**: a list of call `names`, an `action`, and sometimes conditions.

A rule matches **exact call names**, not activities. A rule for `mkdir` (make a directory) says nothing about `mkdirat`, a separate call that also makes directories.

#### Concept 4: the argument condition

A rule can also test the values passed with a call. The call `socket(domain, type, protocol)` creates a network endpoint. Its first argument, `domain`, is a number choosing the kind of network: `2` means IPv4, the common form of IP addressing.

```json
{
  "names": ["socket"],
  "action": "SCMP_ACT_ALLOW",
  "args": [
    { "index": 0, "value": 2, "op": "SCMP_CMP_EQ" }
  ]
}
```

Read it as: "allow `socket` **only if** argument number 0 equals 2."

- `index` is the argument's position, counting from **0**.
- `value` is the number to compare against.
- `op` is the comparison: `SCMP_CMP_EQ` is "equals" and `SCMP_CMP_NE` is "does not equal".

If the condition is false, **the rule does not match**. The call is then judged by any other matching rule, or by the default action.

Conditions on different argument positions in one rule must all be true. Two conditions on the same position are a special case (the widely used runtime `runc` treats them as either-or), so this unit avoids them.

#### The structure

```mermaid
flowchart TD
    A["Process makes a system call:<br/>name plus argument numbers"] --> B{"Is there a rule with this name<br/>whose conditions are true?"}
    B -- Yes --> C["Take the rule's action"]
    B -- No --> D["Take defaultAction"]
    C --> E{"Which action?"}
    D --> E
    E -- ALLOW --> F["Kernel handles the call<br/>and applies its normal checks"]
    F --> G["Success"]
    F --> H["Failure from a normal check"]
    E -- ERRNO --> I["Call does not run;<br/>program gets an error number"]
    E -- KILL_PROCESS --> J["Call does not run;<br/>process ends"]
```

**Invariant:** the filter's verdict depends only on the profile, which call is made (including the processor type), and the raw argument numbers. It does not depend on which file a path names, what permission bits say, or who the user is.

The profiles here never give one call two conflicting actions. In other profiles, do not assume that the first rule from the top wins.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Treat this as the complete profile. It is shortened for reading; a real program would need many more calls just to start.

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 1,
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": ["read", "write", "openat", "close", "exit_group"],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["socket"],
      "action": "SCMP_ACT_ALLOW",
      "args": [{ "index": 0, "value": 2, "op": "SCMP_CMP_EQ" }]
    },
    {
      "names": ["mount"],
      "action": "SCMP_ACT_KILL_PROCESS"
    }
  ]
}
```

**The procedure, applied to `socket(17, 3, 0)`** (domain `17` asks for raw access to network packets):

1. **Name the call:** `socket`. Rules are chosen by name first.
2. **Find rules listing that name:** the second rule.
3. **Test its conditions:** is argument 0 equal to `2`? It is `17`, so no. The rule does not match.
4. **Fall back:** no other rule names `socket`, so the default applies.
5. **State the outcome:** `SCMP_ACT_ERRNO` with `1`. No socket is created, and the program receives `EPERM`.

The same procedure on other calls:

| Call | Matching rule | Outcome | Why |
| --- | --- | --- | --- |
| `socket(2, 1, 0)` | `socket` rule | Passes the filter | Argument 0 equals 2 |
| `mkdir("/tmp/x", 0755)` | None | Error 1 | `mkdir` is not listed, so the default applies |
| `mount(...)` | `mount` rule | Process killed | The rule's action applies, whatever the user or capabilities |
| `openat(..., "/etc/shadow", ...)` | First rule | Passes the filter | The name is listed with no conditions |

"Passes the filter" is deliberately different from "succeeds".

If the killed process is the container's PID 1, the container stops with it.

#### Faded step: you finish it

Some arguments pack several on/off choices into one number, one bit per choice. The `unshare` call you used to create namespaces takes such a number as argument 0. The bit meaning "new user namespace" is `0x10000000`, which is `268435456` in decimal.

```json
{
  "names": ["unshare"],
  "action": "SCMP_ACT_ALLOW",
  "args": [
    { "index": 0, "value": 268435456, "valueTwo": 0, "op": "SCMP_CMP_MASKED_EQ" }
  ]
}
```

`SCMP_CMP_MASKED_EQ` means: keep only the bits that are set in `value` (the *mask*), then check whether the result equals `valueTwo`. Here it asks, "is the user-namespace bit off?"

Assume this is the only rule for `unshare`, and the default is error 1.

**Done for you:** `unshare(0x40000000)` asks for a new network namespace. The leading hex digits are `4` (`0100`) in the argument and `1` (`0001`) in the mask. No bit is shared, so the result is `0`. The condition is true and the call **passes the filter**.

> [!question] Complete the trace  
> What does the filter do with `unshare(0x50000000)`? Show the bits, say whether the rule matches, and name the outcome.

> [!check]- Answer & Why  
> The leading digit `5` is `0101`, and the mask's `1` is `0001`. The shared bit gives `0x10000000`, which is not `0`. The condition is false, so the rule does not match and the **default returns error 1**.
>
> The call asked for a network namespace *and* a user namespace. The whole call is refused; the filter does not strip out one bit and run the rest.
>
> This rule governs only `unshare`. Other calls, such as `clone`, can also create namespaces and need their own judgment.

#### Misconception repair 1: "Seccomp can restrict which file paths a program opens"

Look at what `openat` passes:

`openat(directory, pathname, flags, mode)`

`pathname` is not the text `/etc/shadow`. It is a **memory address**, a number saying where in the program's memory that text is stored. The filter sees the address but cannot go there and read the text.

So a condition on `index: 1` could only compare addresses. The same path can sit at different addresses, and the same address can hold different text later. Such a condition protects no file.

The filter *can* test arguments that are themselves the meaningful number, such as the `flags` of `openat` or the `domain` of `socket`. To limit which files are reachable, use things that work on files: what the root filesystem and mount table expose, read-only mounts, and permission bits.

#### Misconception repair 2: "If the filter allows a call, the call is permitted"

`ALLOW` means only that **the filter does not object**. The kernel then handles the call as it normally would. Each of these can pass the filter and still fail:

| Call that passes the filter | Circumstance | Result |
| --- | --- | --- |
| `openat` to read `/etc/shadow` | UID 1000, no applicable read bit or overriding capability | `EACCES` (13), "Permission denied" |
| `openat` to write a file | The file is on a read-only mount | `EROFS` (30), "Read-only file system" |
| `chown` to give a file to another user | No `CAP_CHOWN` | `EPERM` (1), "Operation not permitted" |

The reverse matters too: a capability does not get a call past the filter. A root process holding the relevant capability is still killed by the `mount` rule above.

**Spiral link:** seccomp shrinks the set of requests that reach the shared kernel. It does not give the container its own kernel. A flaw in an *allowed* call is still a flaw in the one kernel everyone on that machine shares.

### Exit Check (Production & Transfer)

> [!question] Part A: explain the cause  
> A teammate proposes: "Add a condition to `openat` so the app can only open files under `/app/config`. And since `write` is allowed, we know the app can save its settings there."
>
> Explain what is wrong with each sentence in two or three sentences of your own.

> [!check]- Answer & Why  
> **First sentence:** the path argument is a memory address, and the filter cannot read the text stored there. No argument condition can express "under `/app/config`".
>
> **Second sentence:** allowing `write` only lets that call past the filter. Saving also requires opening the file, and it can fail because of permission bits, a read-only mount, or other normal kernel conditions.

> [!question] Part B: apply it to a new profile  
> This profile has the opposite shape from the worked example.
>
> 
>
```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": ["socket"],
      "action": "SCMP_ACT_ERRNO",
      "errnoRet": 13,
      "args": [{ "index": 0, "value": 2, "op": "SCMP_CMP_NE" }]
    },
    { "names": ["mkdir"], "action": "SCMP_ACT_ERRNO" },
    { "names": ["reboot"], "action": "SCMP_ACT_KILL_PROCESS" }
  ]
}
```
>
> Predict the filter's outcome for each call:
>
> 1. `socket(2, 1, 0)`
> 2. `socket(10, 1, 0)` (`10` means IPv6, the newer form of IP addressing)
> 3. `mkdir("/tmp/out", 0755)`
> 4. `mkdirat(..., "/tmp/out", 0755)`
> 5. `reboot(...)` from a process without the capability that rebooting requires
>
> Then write one invariant about `socket` and a probe that could prove it false.

> [!check]- Answer & Why
>
| Call | Outcome | Why |
| --- | --- | --- |
| 1 | Passes the filter | `2 ≠ 2` is false, so the deny rule does not match and the default allows |
| 2 | Error 13 | `10 ≠ 2` is true, so the rule matches |
| 3 | Error 1 | The rule matches, and an omitted `errnoRet` means 1 |
| 4 | Passes the filter | `mkdirat` is a different name, so the default allows |
| 5 | Process killed | The filter acts before the kernel's capability check is reached |
>
> **Invariant:** "The `socket` call cannot create a socket for any domain other than IPv4."
>
> **Probe:** from inside the container, call `socket(10, 1, 0)`. The expected result is error 13. If a socket is returned, the invariant is false.
>
> **Why the wording is narrow:** the invariant is about the `socket` call, not all sockets. For example, `socketpair` also creates sockets, and this profile's default lets it through. Likewise, call 4 shows that blocking `mkdir` does not block directory creation. In a default-allow profile, every unnamed call passes.

### Retention Anchors

**Core primitives**

| Primitive | Question it answers |
| --- | --- |
| System-call filter (seccomp) | Is this request stopped before the kernel does it? |
| Default action | What happens when no rule matches? |
| Per-call rule | What happens to this exactly named call? |
| Argument condition | Does the rule apply for these argument numbers? |

**Causal edges**

- Name listed **and** conditions true → the rule's action.
- Otherwise → the default action.
- `ALLOW` → normal kernel handling → success **or** failure.
- `ERRNO` → call does not run; program continues with an error.
- `KILL_PROCESS` → call does not run; process ends.

**Boundary conditions**

- Argument conditions compare numbers. They cannot read path text behind an address.
- A rule covers the names it lists, not every way to achieve the same effect.
- Passing the filter is necessary for the call to run, but does not guarantee success.
- A filtered container still shares the host's kernel.

**Reading routine:** *name → rule → conditions → action → outcome.* If the outcome is "passes", ask separately what the kernel will do next.

The next unit moves from reading profiles to writing one that refuses by default.
