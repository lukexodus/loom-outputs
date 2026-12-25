## Writing a Deny-by-Default Profile From a Trace

### Advance Organizer

**Goal.** Start from a blank file, write the list of system calls a program may make, then prove two things: the work it needs still succeeds, and something it should never do fails.

**Refreshers**

- **Attack paths and testable invariants:** an invariant is a statement that must stay true, and you trust it only if a probe could have shown it false.
- **Reading a seccomp profile:** the default action applies to every call that no per-call rule matches, and a rule may add an argument condition.

**When this applies.** You can run the program, and you want a filter fitted to it.

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| **System-call tracing** | Recording each system call a running process makes. The Linux tool used here is `strace`. |
| **Allowlist construction** | Building a filter that refuses everything, then permits named calls you can justify. |
| **Code-path coverage gap** | A part of the program that your traced runs never executed, so its calls are missing from the trace. |

**The loop**

1. State what must work and what must fail.
2. Trace the program doing its work.
3. Write the allowlist.
4. Run the work and a forbidden probe under it.
5. Find the paths you did not run, then repeat from step 2.

> [!question] Entry Prediction  
> A program writes a report into a directory called `out/`. You trace one successful run and allow exactly the calls you saw.
>
> 1. It passes on your laptop. Must it also work in a freshly started container?
> 2. A colleague instead writes "allow everything, but block `mkdir`." Can code inside the process still create a directory?

> [!check]- Answer & Why
>
> 1. **No.** A trace records only what that run did. If your laptop already had `out/`, the code that creates it never ran.
> 2. **Yes.** Linux offers a second call, `mkdirat`, with the same effect. Blocking one name leaves the other open. The worked example shows both results.

### Conceptual Why + Worked Example

A program cannot create files or open network connections by itself. It must ask the kernel through system calls. A filter on those calls therefore limits what the process can ask for, **including code an attacker manages to run inside it**.

The outputs below come from real runs on x86_64 Linux with gcc 13.3, glibc 2.39 and strace 6.8. Use a disposable Linux machine to repeat them. You need `gcc` with static libraries, `strace`, `python3` and `libseccomp`.

#### Step 1: The program

Save as `app.c`. You do not need to write C; follow the comments.

```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/stat.h>
#include <unistd.h>

static int probe(void) {   /* stands in for attacker code */
    if (mkdirat(AT_FDCWD, "planted", 0755) == 0) puts("mkdirat: ALLOWED");
    else perror("mkdirat");
    if (socket(AF_INET, SOCK_STREAM, 0) >= 0) puts("socket: ALLOWED");
    else perror("socket");             /* socket = a network endpoint */
    return 0;
}

int main(int argc, char **argv) {
    if (argc > 1 && strcmp(argv[1], "probe") == 0) return probe();

    if (access("out", F_OK) != 0) {    /* does out/ exist? */
        if (mkdir("out", 0755) != 0) { perror("mkdir"); return 1; }
    }
    int fd = open("out/report.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) { perror("open"); return 1; }
    if (write(fd, "status=ok\n", 10) != 10) { perror("write"); return 1; }
    close(fd);
    puts("report written");
    return 0;
}
```

```bash
gcc -static -Wall -o app app.c
```

`-static` packs the C standard library (the code that turns `puts` and friends into system calls) into the one program file. That keeps the trace short.

#### Step 2: State the claims first

- **Needed:** `./app` prints `report written`.
- **Forbidden:** the process cannot create an internet socket.

Writing these first stops you from redefining success to match whatever the profile happens to do.

#### Step 3: Trace

On this developer machine, `out/` is left over from earlier testing.

```bash
mkdir -p out
strace -f -o run1.trace ./app | cat
```

`-f` also traces any child processes and threads. `-o` saves the trace to a file. `| cat` sends the program's output into a pipe instead of a terminal, which is closer to how container logs are collected.

The trace, with long values shortened:

```text
23123 execve("./app", ["./app"], ...)   = 0
23123 brk(NULL)                         = 0x35a92000
23123 brk(0x35a92d00)                   = 0x35a92d00
23123 arch_prctl(ARCH_SET_FS, ...)      = 0
23123 set_tid_address(...)              = 23123
23123 set_robust_list(...)              = 0
23123 rseq(...)                         = 0
23123 prlimit64(0, RLIMIT_STACK, ...)   = 0
23123 readlinkat(..."/proc/self/exe"...) = 80
23123 getrandom(..., 8, GRND_NONBLOCK)  = 8
23123 brk(...)                          (three more)
23123 mprotect(..., PROT_READ)          = 0
23123 access("out", F_OK)               = 0
23123 openat(AT_FDCWD, "out/report.txt", ...) = 3
23123 write(3, "status=ok\n", 10)       = 10
23123 close(3)                          = 0
23123 fstat(1, ...)                     = 0
23123 write(1, "report written\n", 15)  = 15
23123 exit_group(0)                     = ?
```

Each line reads: process ID, call name, arguments, `=` result.

Notice two things:

- Most lines come from C library startup, not from your source. You cannot write this list by reading `app.c`.
- The source says `open`, but the kernel received `openat`. **The filter sees the kernel's names, so trust the trace for names.**

#### Step 4: Write the allowlist from a blank file

First, pull out the distinct names. This removes the process ID, keeps the word before `(`, and drops duplicates.

```bash
sed -E 's/^[0-9]+ +//' run1.trace | grep -oE '^[a-z0-9_]+\(' | tr -d '(' | sort -u
```

You get 16 names. Read each one and ask why the program needs it:

| Purpose | Calls |
| --- | --- |
| Start the program | `execve` |
| Library startup and memory | `arch_prctl`, `brk`, `getrandom`, `mprotect`, `prlimit64`, `readlinkat`, `rseq`, `set_robust_list`, `set_tid_address` |
| Do the job | `access`, `openat`, `write`, `close`, `fstat` |
| Finish | `exit_group` |

Now type `v1.json`:

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "syscalls": [
    {
      "names": ["access", "arch_prctl", "brk", "close", "execve",
                "exit_group", "fstat", "getrandom", "mprotect", "openat",
                "prlimit64", "readlinkat", "rseq", "set_robust_list",
                "set_tid_address", "write"],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

`SCMP_ACT_ERRNO` as the default means an unlisted call is refused and the program is told it failed.

#### Step 5: A small test harness

A harness is a helper used only for testing. Save this as `confine.py`. It installs the profile on itself, then replaces itself with your program, which keeps the filter.

```python
#!/usr/bin/env python3
"""Usage: confine.py PROFILE.json PROGRAM [ARGS...]   (tested on x86_64)"""
import ctypes, json, sys

class Cond(ctypes.Structure):          # one argument condition
    _fields_ = [("arg", ctypes.c_uint), ("op", ctypes.c_int),
                ("a", ctypes.c_uint64), ("b", ctypes.c_uint64)]

# ERRNO here answers "Operation not permitted"
ACT = {"SCMP_ACT_ALLOW": 0x7fff0000, "SCMP_ACT_ERRNO": 0x00050001}
sc = ctypes.CDLL("libseccomp.so.2")
libc = ctypes.CDLL(None)
sc.seccomp_init.restype = ctypes.c_void_p

profile = json.load(open(sys.argv[1]))
ctx = ctypes.c_void_p(sc.seccomp_init(ACT[profile["defaultAction"]]))
for rule in profile["syscalls"]:
    conds = [Cond(c["index"], {"SCMP_CMP_EQ": 4}[c["op"]], c["value"], 0)
             for c in rule.get("args", [])]
    array = (Cond * len(conds))(*conds)
    for name in rule["names"]:
        number = sc.seccomp_syscall_resolve_name(name.encode())
        assert number >= 0, f"unknown call name: {name}"
        assert sc.seccomp_rule_add_array(ctx, ACT[rule["action"]], number,
                                         len(conds), array) == 0, name

argv = (ctypes.c_char_p * (len(sys.argv) - 1))(
    *[a.encode() for a in sys.argv[2:]], None)
assert sc.seccomp_load(ctx) == 0       # also sets no_new_privs
libc.execv(argv[0], argv)              # so execve must be allowed
sys.exit("exec failed: is execve on the list?")
```

#### Step 6: Test both directions

```text
$ python3 confine.py v1.json ./app
report written

$ python3 confine.py v1.json ./app probe
mkdirat: Operation not permitted
socket: Operation not permitted

$ ./app probe                      # control: same code, no filter
mkdirat: ALLOWED
socket: ALLOWED
```

The control matters. Without it, you could not tell whether the filter or something else caused the refusal. (The control creates `planted/`; delete it with `rmdir planted`.)

#### Step 7: Why blocking dangerous calls is not the same

Save `deny.json`, a **denylist** (allow by default, refuse named calls):

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "syscalls": [
    { "names": ["mkdir", "mount", "unshare", "ptrace", "reboot"],
      "action": "SCMP_ACT_ERRNO" }
  ]
}
```

```text
$ python3 confine.py deny.json ./app probe
mkdirat: ALLOWED
socket: ALLOWED

$ python3 confine.py deny.json /usr/bin/grep -E 'Seccomp:|NoNewPrivs' /proc/self/status
NoNewPrivs:     1
Seccomp:        2
```

`Seccomp: 2` confirms that a filter really was attached. It simply did not cover these routes.

| Question | Denylist | Allowlist |
| --- | --- | --- |
| A sibling call you forgot (`mkdirat`) | Passes | Refused unless listed |
| A call added by a newer kernel | Passes | Refused unless listed |
| What you must know | Every harmful route | What your program needs |
| Typical mistake | Silent hole | Visible breakage |

#### Step 8: The fresh start exposes a gap

A new container has no leftover `out/`.

```text
$ rm -rf out
$ python3 confine.py v1.json ./app
mkdir: Operation not permitted
```

```mermaid
flowchart TD
    A["start"] --> B{"does out/ exist?"}
    B -- "yes: the traced run" --> D["openat, write, close"]
    B -- "no: fresh container" --> C["mkdir: absent from run1.trace"]
    C --> D
    D --> E["report written, exit_group"]
```

Trace again in the fresh state, then compare the name lists:

```text
$ strace -f -o run2.trace ./app | cat
report written
$ grep -E 'access|mkdir' run2.trace
23158 access("out", F_OK)   = -1 ENOENT (No such file or directory)
23158 mkdir("out", 0755)    = 0
```

The only new name is `mkdir`. Add it, save as `v2.json`, and **rerun every test**:

```text
$ rm -rf out
$ python3 confine.py v2.json ./app        # fresh start
report written
$ python3 confine.py v2.json ./app        # out/ now exists
report written
$ python3 confine.py v2.json ./app probe
mkdirat: Operation not permitted
socket: Operation not permitted
```

Read the result honestly. `v2` supports "no internet socket can be created." It does **not** support "no directory can be created," because `mkdir` is now allowed for any code in the process.

#### Attaching it in a cluster

In a Kubernetes PodSpec, the profile file must already be on the node. The path below is relative to the node's seccomp profile directory, by default `/var/lib/kubelet/seccomp`.

```yaml
securityContext:
  seccompProfile:
    type: Localhost
    localhostProfile: profiles/report-v2.json
  allowPrivilegeEscalation: false   # sets no_new_privs
  capabilities:
    drop: ["ALL"]
```

The harness does not reproduce a container runtime exactly. A runtime may need extra calls between installing the filter and starting your program, so repeat both tests under the real runtime.

### Faded Example

`beat.c` appends one 20-byte line per run, and rotates its log when the log grows large.

```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/stat.h>
#include <unistd.h>

int main(int argc, char **argv) {
    if (argc > 1 && strcmp(argv[1], "probe") == 0) {
        if (socket(AF_INET, SOCK_STREAM, 0) >= 0) puts("socket: ALLOWED");
        else perror("socket");
        return 0;
    }
    struct stat st;
    if (stat("beat.log", &st) == 0 && st.st_size > 100) {
        if (rename("beat.log", "beat.log.old") != 0) { perror("rename"); return 1; }
    }
    int fd = open("beat.log", O_WRONLY | O_CREAT | O_APPEND, 0644);
    if (fd < 0) { perror("open"); return 1; }
    if (write(fd, "heartbeat recorded.\n", 20) != 20) { perror("write"); return 1; }
    close(fd);
    return 0;
}
```

Tracing the **first** run, with no log present, gives these names:

```text
arch_prctl brk close execve exit_group getrandom mprotect newfstatat
openat prlimit64 readlinkat rseq set_robust_list set_tid_address write
```

> [!question] Fill the gaps
>
> 1. On which run number does an untraced line of source first execute?
> 2. Complete the list: the 15 names above, plus `________`.
> 3. Which trace line would confirm your guess?
> 4. Write the three commands that test the needed work, the forbidden action, and the control.

> [!check]- Answer & Why
>
> 1. **Run 7.** Before run *n*, the log holds $20(n-1)$ bytes. The test `> 100` first passes when $20(n-1) = 120$, so $n = 7$.
> 2. Add **`rename`**. Note that the source's `stat` already appears under the kernel name `newfstatat`.
> 3. Delete the log, run six times, then trace the seventh:
>
>    
>
   ```bash
   rm -f beat.log*
   for i in 1 2 3 4 5 6; do ./beat; done
   strace -f -o run7.trace ./beat
   grep rename run7.trace
   ```
>
>    The result is `rename("beat.log", "beat.log.old") = 0`.
> 4. With your profile saved as `beat.json`:
>
>    
>
   ```bash
   rm -f beat.log*
   for i in 1 2 3 4 5 6 7 8; do python3 confine.py beat.json ./beat; done
   python3 confine.py beat.json ./beat probe   # socket: Operation not permitted
   ./beat probe                                # socket: ALLOWED
   ```
>
>    **Why eight runs:** one successful run would pass even without `rename`. With the 15-name list, runs 1 to 6 succeed and run 7 prints `rename: Operation not permitted`.

### Boundary Conditions & Failure Modes

**Where coverage gaps hide**

| Trigger rarely seen in testing | Example |
| --- | --- |
| First start | Creating a missing directory |
| Thresholds and timers | Log rotation, a daily cleanup |
| Failures | A remote service is down, a disk is full |
| Stopping | Code that runs on `SIGTERM`, the kernel's notice asking a process to stop |
| Extra programs | A health check run inside the same container |

No number of traces proves that you covered everything. Use the source, the documentation and deliberately forced failures to choose your runs. **[Inference]** For large programs, expect to revise the profile after further testing.

**Other ways the procedure breaks**

- **Different build.** Another C library, library version or language runtime can use different calls. Trace the same program files you will deploy.
- **Different processor.** 64-bit ARM has no `access`, `mkdir`, `open` or `rename` calls; it uses sibling forms such as `mkdirat`. Build and trace for each processor type.
- **Silent failure.** If `write` is refused, the program cannot even print the error. Check exit status and results, not only messages.
- **Untrustworthy trace.** A trace records what happened, not what should happen. Malicious code that runs during tracing puts its calls in your list.
- **Coarse control.** Allowing `openat` allows opening any file that the process's identity may open. Argument conditions compare numbers; they cannot inspect the path text a call points to.
- **Not a virtual machine.** Every allowed call still reaches the shared host kernel. The filter shrinks that attack surface but gives the container no kernel of its own.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it from a blank file  
> `note.c` sends a message to a local collector. Write a complete `note.json` that:
>
> - lets the program do its job whether or not the collector is running,
> - allows only **local** sockets (`AF_UNIX`, number 1), not internet sockets (`AF_INET`, number 2),
> - comes with probes and a control.
>
> 
>
```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <unistd.h>

int main(int argc, char **argv) {
    if (argc > 1 && strcmp(argv[1], "probe") == 0) {
        if (socket(AF_INET, SOCK_STREAM, 0) >= 0) puts("internet socket: ALLOWED");
        else perror("internet socket");
        return 0;
    }
    char msg[64];
    int in = open("msg.txt", O_RDONLY);
    ssize_t n = read(in, msg, sizeof msg);
    close(in);

    int s = socket(AF_UNIX, SOCK_DGRAM, 0);
    struct sockaddr_un to = { .sun_family = AF_UNIX, .sun_path = "collector.sock" };
    if (sendto(s, msg, n, 0, (struct sockaddr *)&to, sizeof to) < 0) {
        /* collector is down: keep the message on disk */
        int out = open("unsent.txt", O_WRONLY | O_CREAT | O_TRUNC, 0600);
        if (write(out, msg, n) != n || fsync(out) != 0) { perror("save"); return 1; }
        close(out);
    }
    close(s);
    return 0;
}
```
>
> Trace taken **with the collector running**:
>
> 
>
```text
execve("./note", ...)            brk(...)               arch_prctl(...)
set_tid_address(...)             set_robust_list(...)   rseq(...)
prlimit64(...)                   readlinkat(...)        getrandom(...)
mprotect(...)
openat(AT_FDCWD, "msg.txt", O_RDONLY)            = 3
read(3, "disk almost full\n", 64)                = 17
close(3)                                         = 0
socket(AF_UNIX, SOCK_DGRAM, 0)                   = 3
sendto(3, "disk almost full\n", 17, ...)         = 17
close(3)                                         = 0
exit_group(0)                                    = ?
```
>
> To run a stand-in collector, save this as `coll.py` and start it with `python3 coll.py &`. Remove `collector.sock` to simulate an outage.
>
> 
>
```python
import os, socket
if os.path.exists("collector.sock"): os.unlink("collector.sock")
s = socket.socket(socket.AF_UNIX, socket.SOCK_DGRAM)
s.bind("collector.sock")
while True: s.recv(100)
```

> [!check]- Answer & Why
>
> 
>
```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "syscalls": [
    { "names": ["arch_prctl", "brk", "close", "execve", "exit_group",
                "fsync", "getrandom", "mprotect", "openat", "prlimit64",
                "read", "readlinkat", "rseq", "sendto",
                "set_robust_list", "set_tid_address", "write"],
      "action": "SCMP_ACT_ALLOW" },
    { "names": ["socket"],
      "action": "SCMP_ACT_ALLOW",
      "args": [ { "index": 0, "value": 1, "op": "SCMP_CMP_EQ" } ] }
  ]
}
```
>
> **Why `fsync` and `write`:** neither appears in the trace. They belong to the outage path. Building `note` with `gcc -static -Wall -o note note.c` and tracing with the collector down reveals both.
>
> **Why `socket` has its own rule:** adding it to the first list would allow every socket type. The first argument (index 0) must equal 1.
>
> **Tests and expected results**
>
| Test | Expected |
| --- | --- |
| Collector up: `confine.py note.json ./note` | Exit status 0, message received |
| Collector down, same command | Exit status 0, `unsent.txt` holds the message |
| `confine.py note.json ./note probe` | `internet socket: Operation not permitted` |
| `./note probe` (control) | `internet socket: ALLOWED` |
>
> `echo $?` prints the exit status.
>
> **The trap:** with a profile built only from the trace shown, the outage run exits with status 1, leaves `unsent.txt` empty, and prints nothing. The probe also prints nothing, because `write` is refused. Silence is not proof of refusal.

> [!question] Problem 2: transfer  
> A team generates its profile automatically. Find at least four reasons it is wrong. Include at least one that makes it **too wide** and one that makes it **too narrow**.
>
> CI workflow (steps a service runs automatically on each code change):
>
> 
>
```yaml
name: make-seccomp-profile
on: push
jobs:
  profile:
    runs-on: ubuntu-24.04            # x86_64
    steps:
      - uses: actions/checkout@v5
      - run: sudo apt-get update && sudo apt-get install -y strace
      - run: strace -f -o all.trace make test   # tests fake the network
      - run: ./trace-to-profile.sh all.trace > api.json
```
>
> Deployment (the service accepts TCP connections and saves data when told to stop):
>
> 
>
```yaml
spec:
  nodeSelector:
    kubernetes.io/arch: arm64
  containers:
    - name: api
      image: registry.example/api:1.4
      livenessProbe:                 # periodic health check
        exec:
          command: ["/app/healthcheck"]
      securityContext:
        seccompProfile:
          type: Localhost
          localhostProfile: profiles/api.json
```

> [!check]- Answer & Why
>
| Flaw | Effect | Why | Repair |
| --- | --- | --- | --- |
| Traces `make test`, not the service | Too wide | The list absorbs calls made by `make`, shells, compilers and test tools | Trace the deployed program only |
| Tests fake the network | Too narrow | Calls that accept real connections may never run | Send real requests during tracing |
| `/app/healthcheck` is never run | Too narrow | A command run inside the container gets the same filter, so a healthy service can fail its check | Trace the health check and include its calls |
| Stop handling is never run | Too narrow | The data-saving path is a coverage gap | Send `SIGTERM` during a traced run and verify the saved data |
| Traced on x86_64, deployed on arm64 | Wrong names | The processor types offer different calls | Trace on arm64 |
| Runner environment differs from the image | Unreliable | Libraries and startup calls may differ | Trace inside the deployed image |
| Profile is regenerated and never reviewed | Possibly too wide | Harmful code executed by a test would add its own calls | Review every added name before accepting it |
>
> The workflow also contains **no forbidden-action probe**, so it can never show that the profile refuses anything. Add one that runs under the profile, plus its control.

### Retention Anchors

**Decision triggers**

| When you notice... | Do this |
| --- | --- |
| "I traced it once" | List the branches that run did not take |
| A rule that allows by default | Ask which sibling or new call gets through |
| A call name in source code | Confirm the kernel name in the trace |
| A changed program, library, image or processor | Trace and test again |
| A probe that was refused | Run the control |

**Invariant to keep:** *under this exact profile, the needed work succeeds on every path I exercised, and this named forbidden call fails while the same call succeeds without the filter.* Claim no more than that.

**Common traps**

- A passing run shows only that its own path works.
- A blocked dangerous name is not a blocked capability to do the thing.
- Every line you allow needs a reason, including lines a tool collected for you.
- An allowlist narrows what reaches the shared kernel; it does not replace a separate kernel.
