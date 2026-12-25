## Chapter 1 Synthesis: Host Evidence: auditd, eBPF, and Process Trees

The chapter comes down to one chain: **something happens, a sensor may record it, and you work out what the records support.** Each unit guards one link in that chain.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Input: typed command or outside request"] --> B["Process: clone creates, execve changes the program"]
    B --> C{"Does a hook or rule cover it?"}
    C -->|"No"| G["Coverage gap: not seen"]
    C -->|"Yes"| D{"Room in the buffer?"}
    D -->|"No"| L["Event loss: not delivered"]
    D -->|"Yes"| E["Records: group by stamp, decode hex"]
    T["Tampering: rules removed or logs changed"] -.->|"undermines"| E
    E --> I["Identity: euid for power, auid for origin, ses for login"]
    E --> N["Naming: comm and argv are claims, check exe and hash"]
    E --> P["Lineage: PID plus start time, creator fixed at birth"]
    I --> J["Judgment: compare with the baseline"]
    N --> J
    P --> J
    W["Wiring: fds 0, 1, 2 and network flows"] --> J
    J --> S["Persistence: stored change, reader, trigger"]
    S -->|"later, possibly a new session"| B
```

The loop at the bottom matters. Persistence can start a new process with **no parent link and no shared login** with the intrusion that planted it.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to answer | Use the second to answer | Failure if you mix them up |
| --- | --- | --- | --- |
| `clone` vs `execve` | Who created this process? | What program did it switch to? | You draw one process as two nodes |
| Creator vs current `ppid` | Who started it? | Who is its parent now? | Adopted processes appear to come from PID 1 |
| `euid` vs `auid` | What power did it have? | Which login account did it come from? | You blame `root` for a user's `sudo` action |
| `comm`/`argv` vs `exe` | What does it call itself? | Which file was loaded? | A renamed tool passes as normal |
| `exe` path vs file hash | Where was it loaded from? | Which exact bytes were they? | You trust a replaced file, or miss a moved one |
| `SYSCALL a0` vs `EXECVE a0` | Raw system call value | First argument string | Merged records overwrite each other |
| Coverage gap vs event loss | Could the sensor select it? | Was a selected event delivered? | You fix filters when the problem is load, or the reverse |
| Exec record vs file-write watch | What program was loaded? | Who opened this path for writing? | You miss changes made by shell built-ins |
| Host record vs flow record | Which process did what? | What crossed the network? | You present an inferred process link as observed |

### Interleaved Practice Set

The records below are trimmed and made up for practice.

> [!question] Problem 1: Two events, mixed lines
>
> 
>
```
type=EXECVE  msg=audit(1800000000.200:901): argc=3 a0="logrotate" a1="-c" a2=69643B20756E616D65202D61
type=SYSCALL msg=audit(1800000000.150:900): syscall=59 success=yes ppid=4100 pid=4150 auid=1001 uid=0 euid=0 ses=7 comm="cp" exe="/usr/bin/cp"
type=SYSCALL msg=audit(1800000000.200:901): syscall=59 success=yes ppid=4100 pid=4151 auid=1001 uid=0 euid=0 ses=7 comm="logrotate" exe="/tmp/.cache/logrotate"
type=EXECVE  msg=audit(1800000000.150:900): argc=3 a0="cp" a1="/bin/bash" a2="/tmp/.cache/logrotate"
```
>
> (`syscall=59` is `execve` on x86-64.) What ran, with what power, and from which login? Is the second program really Bash?

> [!check]- Answer & Why  
> **Group first.** Event 900 is `cp /bin/bash /tmp/.cache/logrotate`. Event 901 is `logrotate -c "id; uname -a"`, after decoding `a2` from hex.
>
> **Identity.** Both ran with root's power (`euid=0`) and trace to the login of account 1001 (`auid`), session 7. This does not show which person was at the keyboard.
>
> **Naming.** `exe` shows that the second program was loaded from `/tmp/.cache/logrotate`, not from a usual system location.
>
> **Is it Bash?** That is a strong inference, not yet proven. `success=yes` means the `execve` of `cp` worked. It does not show that the copy finished successfully. Compare the file's hash with that of the system's Bash. Even a match describes the file at the time you hash it, which may differ from the time it ran.

> [!question] Problem 2: The shell with an odd parent  
> PID 800 is `/usr/bin/node`, a web service started at boot. Times are simplified.
>
> 
>
```
t=10.4  exit     pid=5200
t=10.2  clone    pid=5200 result=5201
t=10.0  clone    pid=800  result=5200
t=10.5  connect  pid=5201 dst=203.0.113.50:4444
t=10.1  execve   pid=5200 ppid=800  uid=33 auid=4294967295 exe=/usr/bin/dash
t=10.6  execve   pid=5201 ppid=1    uid=33 auid=4294967295 exe=/usr/bin/bash argv="bash -i"
t=95.0  clone    pid=1200 result=5200
t=10.3  execve   pid=5201 ppid=5200 uid=33 auid=4294967295 exe=/usr/bin/python3.12
```
>
> A descriptor snapshot of the Bash process shows fds 0, 1 and 2 on the TCP connection to `203.0.113.50:4444`.
>
> 1. Draw the tree.
> 2. Is this a reverse shell?
> 3. Would a rule that records only logged-in users (`auid` set) have seen it?

> [!check]- Answer & Why  
> **1. Tree** (sorted by time):
>
> 
>
```
node (800)
 └─ 5200 [born t=10.0]: dash, exits t=10.4
     └─ 5201 [born t=10.2]: python3.12 → bash   (adopted by PID 1 after t=10.4)
5200 [born t=95.0]: a different process, created by PID 1200
```
>
> Python and Bash are **one node**, because `execve` changes the program only. `ppid=1` reflects adoption, not creation. The second 5200 is PID reuse.
>
> **2.** Yes, the evidence supports it. The victim opened the connection, and all three standard streams of a shell are wired to it. The descriptors survived the `execve`. The records shown do **not** prove which web request triggered this, so check the web server's logs.
>
> **3.** No. The service started at boot, so `auid` is unset and was inherited by every child. That filter would have hidden the whole chain.

> [!question] Problem 3: "Nothing ran, so it's a false positive"  
> A watch on `/home/deploy/.ssh/authorized_keys` fires:
>
> 
>
```
type=SYSCALL msg=audit(1800000500.010:1200): syscall=257 success=yes ppid=3000 pid=3012 auid=1003 uid=0 euid=0 ses=9 comm="bash" exe="/usr/bin/bash" key="ssh_keys"
type=PATH    msg=audit(1800000500.010:1200): name="/home/deploy/.ssh/authorized_keys"
```
>
> (`syscall=257` is `openat`.) The exec log has nothing at that moment. A colleague closes the alert because "Bash just sat there." Do you agree?

> [!check]- Answer & Why  
> **No.** A built-in with a redirect, such as `echo ... >> authorized_keys`, makes the shell open the file itself. No `execve` happens, so a quiet exec log is expected. An editor built into the shell is not needed for the file to change.
>
> Apply the three questions:
>
> - **Stored:** possibly a new SSH key. The watch does not show contents, so read the file and compare it with a known good copy.
> - **Reader:** the SSH server, `sshd`.
> - **Trigger:** a later login using the matching private key.
>
> The record shows that a root shell, traced to account 1003's login, opened the file for writing. The key name `ssh_keys` only says which rule matched. An approved key rotation would look similar, so check for one.

> [!question] Problem 4: Four reasons for silence  
> A flow record shows the host sent 40 MB to `198.51.100.20` between 02:00 and 02:10. Your host logs show no upload program. The only intended rule records `execve`. Classify each possible finding as a **coverage gap**, **event loss**, or **tampering**.
>
> - A. A backup agent that started weeks before the logs begin made the transfer.
> - B. The `lost` counter in `auditctl -s` jumped during the window, soon after a broad `openat` rule was added.
> - C. An already open Bash shell sent the data using only built-ins and `/dev/tcp`.
> - D. A record shows the `execve` rule removed at 01:59 and restored at 02:11.

> [!check]- Answer & Why
>
> - **A: coverage gap.** Its start is outside your logs, and nothing records its connections.
> - **B: event loss.** Qualifying events may have arrived with no room for them. The counter does not say *which* events were lost.
> - **C: coverage gap.** No `execve` occurs for the transfer.
> - **D: tampering**, if the change was not authorized. It affects what was recorded. Find out who made it.
>
> Until you know which applies, write: "A transfer is visible in flow records. The responsible process has not been identified." Do not write "nothing ran."

### Novel Transfer Challenge

> [!question] The agent nobody remembers installing  
> A server rebooted on Wednesday. On Thursday, you investigate regular outbound connections to `198.51.100.9:443`, seen only in flow records.
>
> **Before the reboot (Tuesday):**
>
> - A write watch on `/etc/systemd/system/` shows `/usr/bin/tee` opening `metrics-agent.service` for writing: `auid=1004 uid=0 ses=23`.
> - In the same session: `execve` of `systemctl enable metrics-agent.service`.
>
> **After the reboot (Thursday):**
>
> - A process snapshot shows PID 912, `ppid=1`, `uid=0`, `auid=4294967295`, `comm="agent"`, `exe=/usr/local/lib/metrics/agent`.
> - A new login by account 1007 also has `ses=23`.
>
> Which account, if any, can you connect to PID 912? State what is observed, what is inferred, and what you would collect next.

> [!check]- Answer & Why  
> **The tree will not solve this.** PID 912 descends from PID 1 and has no login. The possible link to Tuesday is a **stored file**, not process ancestry.
>
> **Observed**
>
> - On Tuesday, a root-powered `tee` from account 1004's login opened the unit file for writing.
> - That session ran the command to enable the unit.
> - On Thursday, PID 912 is running from `/usr/local/lib/metrics/agent`.
> - Connections to the address appear in flow records.
>
> **Inferred, pending checks**
>
> - *The unit started PID 912.* Read the unit's `ExecStart`, and check systemd's journal and the process's service group (cgroup) for `metrics-agent.service`.
> - *Account 1004 set up this return path.* This holds if the unit names that binary and no later change explains its current contents. The chain is then: stored unit → systemd reads it → boot triggers it → new process.
> - *PID 912 made the connections.* Match a live socket or a `connect` event on addresses, ports and time.
>
> **The trap:** account 1007's `ses=23` is from a different boot. Session numbers are not comparable across boots, so it is no evidence of a link.
>
> **Collect next:** the unit file, the binary and its hash, journal entries, socket details, any audit rule changes, and whether this agent is an approved deployment. The records shown do not tell you who placed the binary, since the watch did not cover `/usr/local/lib`. They also do not show that the activity is malicious.
>
> **Report sentence:** "Account 1004's login is linked to writing and enabling a unit that may have started this agent; the unit contents and network attribution remain to be confirmed."
