## Persistence and Tampering: What Outlives the Process

> **[Unverified] This label covers the whole unit.** The hosts and log records are constructed, trimmed teaching data, not captured from a real system, and the rules here have not been run. Cited statements come from documentation. Uncited statements about Linux behavior are general knowledge that was not checked for this unit, so test them on your own distribution.

### Advance Organizer

**Where you are.** You can rebuild one `auditd` event from its records and walk a process tree from a web service to a reverse shell.

- **ch01.it07 refresher:** a web service spawning a shell that connects outward is an anomalous parent-child lineage.
- **ch01.it02 refresher:** records that share a serial number describe one event.

**The problem.** You found the shell and killed it. Can the attacker still run code on this host, or get back in?

**The order of ideas, and why:**

1. **Persistence mechanisms** come first, because you cannot record changes to places you don't know about.
2. **File-write watch rules** come second, because they record changes to those places.
3. **Log tampering** comes last, because it is an attack on that recording.

> [!question] Entry Prediction  
> An analyst kills a reverse shell and every process below it at 10:02. At 10:05 a new process connects to the same outside address. Nobody has attacked the web service again.
>
> Write down **two** different things that could have started it.

> [!check]- Answer & Why  
> Good candidates:
>
> - A **scheduled job** that the attacker added.
> - A **background service** that the attacker registered.
> - A **process that was not in the tree you killed**, for example one already started by some other launcher.
>
> The common cause is that killing a process ends that running instance only. It does not delete instructions saved on disk, and it does not stop the legitimate programs that read those instructions.

### Concrete-to-Abstract Model

#### The case: host `web01`, 24 December 2026, all times UTC

| Time | What the records show |
| --- | --- |
| 09:41 | Reverse shell: `bash`, PID 4312, user `www-data` (the web service's account) |
| 09:44 | 4312 runs `sudo`, which leads to `bash`, PID 4350, running as root |
| 09:46 to 09:49 | Three files change |
| 10:02 | Analyst kills the shell tree |

`sudo` is a program that lets a permitted user run commands as another user, often root. Here a badly written `sudo` setting let the web account become root.

The three changed files are three different ways back. Take them one at a time.

#### Way back 1: cron

A **daemon** is a program that runs in the background waiting for work. **cron** is a daemon that runs commands on a schedule. A **crontab** is the text file holding the schedule.

The attacker created `/etc/cron.d/logrotate-helper` with this line:

```plaintext
*/5 * * * * root /usr/local/bin/.hc
```

Read it as: every 5 minutes, as `root`, run `/usr/local/bin/.hc`. The harmless-sounding filename is a disguise.

On Debian-style systems, cron reads `/etc/crontab`, `/etc/cron.d/`, and per-user files under `/var/spool/cron/crontabs`. Other distributions place the per-user files elsewhere under `/var/spool/cron`. Changes are picked up without restarting cron. [manpages.debian.org](https://manpages.debian.org/trixie/cronie/cron.8.en.html)[manpages.debian.org](https://manpages.debian.org/wheezy/cron/cron.8.en.html)

#### Way back 2: a systemd unit

**systemd** is the program that starts and supervises background services on many Linux systems. It runs as PID 1. A **unit file** is a text file telling systemd what to run.

The attacker created `/etc/systemd/system/netcheck.service`:

```plaintext
[Service]
ExecStart=/usr/local/bin/.hc
Restart=always

[Install]
WantedBy=multi-user.target
```

- `ExecStart` is the program to run.
- `Restart=always` tells systemd to start it again if it exits.
- `WantedBy` says which startup stage should include it.

The attacker then ran `systemctl enable --now netcheck.service`. **Enable** means "start this automatically at boot", and it works by creating a pointer file (a *symbolic link*). `--now` also starts it immediately.

The new service process is a child of **PID 1**. It was never below the reverse shell, so killing the shell tree does not touch it.

#### Way back 3: an SSH key

**SSH** is encrypted remote login. With key login, you hold a secret **private key**, and the server holds the matching **public key**. By default the server looks for public keys in `~/.ssh/authorized_keys` and `~/.ssh/authorized_keys2`, where `~` is the account's home folder. [man.openbsd.org](https://man.openbsd.org/sshd)

The attacker appended their own public key to `/root/.ssh/authorized_keys`. Nothing needs to run on the host now. The attacker can connect later from any machine that can reach the SSH port and holds the private key.

> [!question] Checkpoint 1  
> Which of the three brings back code **without the attacker doing anything**, and which needs the attacker to act?

> [!check]- Answer & Why  
> cron and the systemd unit **relaunch** code on their own, triggered by a schedule, a boot, or a process exit. The SSH key allows **re-entry**: it waits until the attacker connects. So a quiet host after the kill says nothing about whether a key was planted.

#### The structure

```mermaid
flowchart TD
    subgraph KILLED["Running processes killed at 10:02"]
        A["4312 bash, www-data, reverse shell"] --> S["4348 sudo"]
        S --> B["4350 bash, root"]
    end
    B -->|"writes via tee"| C[("cron.d/logrotate-helper")]
    B -->|"writes via cp"| U[("netcheck.service")]
    B -->|"appends itself"| K[("root authorized_keys")]
    C -->|"read by"| CR["cron daemon"]
    U -->|"read by"| SD["systemd, PID 1"]
    K -->|"read by"| SH["sshd, the SSH server"]
    CR -->|"on schedule"| N1["new process"]
    SD -->|"start and restart"| N2["new process"]
    X["attacker connects from outside"] --> SH
    SH -->|"key accepted"| N3["new login session"]
```

Now the general idea. **Persistence** is a stored change that lets an attacker run code again, or get back in, after the current process is gone. Each example has three parts:

$$
\text{return path} = \text{stored change} + \text{trusted reader} + \text{trigger}
$$

| Mechanism | Stored change | Trusted reader | Trigger | Evidence that it was **used** |
| --- | --- | --- | --- | --- |
| cron | schedule line | cron | clock | program start whose ancestry leads to cron |
| systemd unit | unit file and link | systemd | boot, start, restart | program start under PID 1, `SERVICE_START` record |
| SSH key | line in `authorized_keys` | `sshd` | attacker connects | `sshd` "Accepted publickey" log line |

These three are common examples, **not the full list**. The same three-part question finds others.

#### Recording the change: the file-write watch rule

A **file-write watch rule** is an audit rule that records an event when something opens a chosen file or folder to change it, or changes its attributes (such as owner or permissions).

```plaintext
-a always,exit -F arch=b64 -F dir=/etc/cron.d/          -F perm=wa -F key=persist_cron
-a always,exit -F arch=b64 -F dir=/etc/systemd/system/  -F perm=wa -F key=persist_systemd
-a always,exit -F arch=b64 -F dir=/root/.ssh/           -F perm=wa -F key=persist_ssh
```

| Piece | Meaning |
| --- | --- |
| `-a always,exit` | record an event when a matching system call finishes |
| `-F arch=b64` | apply to 64-bit system calls |
| `-F dir=` | this folder and what is under it (`path=` names one file) |
| `-F perm=wa` | **w**rite or **a**ttribute change |
| `-F key=` | your own label, so you can search for hits |

A folder rule covers the whole tree beneath it, except folders that are mount points (places where another storage volume is attached). You may also see the shorter `-w /etc/cron.d/ -p wa -k persist_cron`. That form is deprecated, kept for compatibility at a cost in performance. [manpages.debian.org](https://manpages.debian.org/testing/auditd/audit.rules.7.en.html)

Here is the hit for the cron file. It is one event, four of its records shown plus one for the parent folder, all with serial 8812:

```plaintext
type=SYSCALL msg=audit(1798105572.104:8812): arch=c000003e syscall=257 success=yes exit=3 a0=ffffff9c a2=241 ppid=4350 pid=4361 auid=4294967295 uid=0 euid=0 ses=4294967295 comm="tee" exe="/usr/bin/tee" key="persist_cron"
type=CWD     msg=audit(1798105572.104:8812): cwd="/tmp"
type=PATH    msg=audit(1798105572.104:8812): item=0 name="/etc/cron.d/" nametype=PARENT
type=PATH    msg=audit(1798105572.104:8812): item=1 name="/etc/cron.d/logrotate-helper" nametype=CREATE
type=PROCTITLE msg=audit(1798105572.104:8812): proctitle=746565002F6574632F63726F6E2E642F6C6F67726F746174652D68656C706572
```

- **Who:** `SYSCALL` shows `tee` (a program that copies its input into a file), PID 4361, child of 4350, effective user root.
- **What:** `PATH` with `nametype=CREATE` shows a new file.
- **Command:** the hex `PROCTITLE` decodes to `tee /etc/cron.d/logrotate-helper`.
- **Lineage:** `auid=4294967295` means no login ID was ever set. That fits a chain that began in a boot-started service.

The record does **not** show the text that was written. To learn that, read the file, and save a copy before changing anything.

> [!question] Checkpoint 2  
> The SSH key was added with `echo "ssh-ed25519 AAAA..." >> /root/.ssh/authorized_keys` typed into shell 4350. `echo` is built into the shell. A sensor records only program starts (`execve`). What does it show for this step?

> [!check]- Answer & Why  
> **Nothing.** No new program starts, because the shell (PID 4350) opens the file and writes it itself. A file-write watch records it, with `exe="/usr/bin/bash"` and `pid=4350`.
>
> This is a sensor coverage gap. An eBPF sensor has the same gap if it hooks program starts but no file-opening calls. An empty process tree does not mean an unchanged disk.

#### Attacking the recorder: log tampering

**Log tampering** is changing what gets recorded, or what was already recorded, to hide activity. With root, an attacker has several options:

| Tampering | What may reveal it |
| --- | --- |
| Remove or change audit rules | `CONFIG_CHANGE` record |
| Stop the audit daemon | `DAEMON_END` or `SERVICE_STOP` record, then silence |
| Edit or empty log files | watch hit on `/var/log/`, mismatch with a copy held elsewhere |
| Overload the sensor | lost-event counters, gaps in coverage |

Audit uses `CONFIG_CHANGE` for configuration modifications and `DAEMON_END` for a successful daemon stop. For example: [docs.redhat.com](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/security_guide/sec-audit_record_types)

```plaintext
type=CONFIG_CHANGE msg=audit(1798105803.551:8902): auid=4294967295 ses=4294967295 op=remove_rule key="persist_cron" list=4 res=1
```

The cron watch was removed at 09:50:03. After that moment, "no cron hits" tells you nothing.

Two defenses help, and each has a limit:

- **Lock the rules** with `-e 2`, placed last in the rules file. Attempts to change the configuration are then recorded and refused, until a reboot. This does not by itself protect log files already on disk. [manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/jammy/man8/auditctl.8.html)
- **Send records to another machine** promptly. Root on `web01` cannot edit a copy it has no access to. Records not yet sent can still be lost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: find every return path on `web01`

Watch hits for the day (collected before 09:50):

| Time | PID (parent) | Program | File | `auid` |
| --- | --- | --- | --- | --- |
| 08:15:02 | 3900 (3880) | `dpkg` | `/etc/cron.d/sysstat.dpkg-new` | 1000 |
| 09:46:12 | 4361 (4350) | `tee` | `/etc/cron.d/logrotate-helper` | unset |
| 09:47:30 | 4370 (4350) | `cp` | `/etc/systemd/system/netcheck.service` | unset |
| 09:48:55 | 4350 (4348) | `bash` | `/root/.ssh/authorized_keys` | unset |

**Step 1. Define the intrusion's process set:** 4312 and all its descendants.  
*Why:* this separates the attacker's writes from normal administration. Match on PID **plus start time**, because PIDs get reused.

**Step 2. Keep the watch hits written by that set.** The last three qualify. The 08:15 hit is the package installer `dpkg`, run by a logged-in administrator, outside the set.  
*Why:* a hit means "this file changed", not "this is malicious". Lineage supplies the difference. Still confirm the package install was expected.

**Step 3. For each file, name the reader and trigger.** cron and clock; systemd and boot or restart; `sshd` and an incoming connection.  
*Why:* this tells you where to look for use, since the new processes will not descend from 4312.

**Step 4. Read the files, then follow what they point to.** Both cron and the unit point to `/usr/local/bin/.hc`.  
*Why:* the program is also part of the attack, yet it sits outside all three watched folders. Attackers can put it almost anywhere. The reader's configuration is the dependable place to watch.

**Step 5. Look for use.**

```plaintext
10:05:01  execve  pid=4702  "/bin/sh -c /usr/local/bin/.hc"   parent: cron child     auid=0 ses=61
10:20:41  sshd[5120]: Accepted publickey for root from 203.0.113.50 port 51514 ssh2: ED25519 SHA256:(trimmed)
```

*Why:* the 10:05 process has no ancestry, `auid`, or session link to 4312. On many distributions cron gives each job a fresh login ID and session. **The stored file is the bridge** between the old tree and the new one.

Also check 09:50, 09:55 and 10:00, since a 5-minute job had chances to run before the kill.

**Step 6. Check the recorder.** The 09:50:03 `CONFIG_CHANGE` removed the cron watch.  
*Why:* later cron changes would be invisible, so inspect the current files directly instead of trusting the absence of hits.

**Step 7. State the conclusion at its real strength.**

- **Observed:** three writes by descendants of the reverse shell, one later cron launch of `.hc`, one rule removal, one root key login.
- **[Inference]** The 10:20 login used the planted key. To confirm it, compare the fingerprint in the log with the fingerprint of the added key.

#### Misconception repair: "Killing the malicious process removes the attacker"

| Action | What it ends | What survives |
| --- | --- | --- |
| Kill 4312 only | one shell | children (reparented), all three files, the service |
| Kill the whole shell tree | that tree | all three files, the service process under PID 1 |
| Kill the service process too | one instance | systemd restarts it because of `Restart=always` |
| Reboot | running processes | the enabled unit, the cron file, the key |
| Block 203.0.113.50 | that source address | every return path, usable with a different address |

A safer habit is to **preserve evidence, list every return path, then disable them in one coordinated action**, including live processes and sessions. Killing or rebooting first can destroy live evidence, such as what is in memory and which connections are open. If damage is actively happening, you may need to cut it off at once, and accept that loss knowingly.

#### Why not watch everything?

Suppose a week produces 200 hits on persistence paths, and 3 are malicious. Alerting on all of them gives a precision of $3/200 = 1.5\%$.

Alerting only when `auid` is unset (no login behind the change) might leave 6 hits including all 3, giving $3/6 = 50\%$. These numbers are made up to show the tradeoff.

The filter has a cost. An attacker who logs in with a stolen password or key **has** an `auid`, so this alert would miss them. Keep recording all hits, and narrow only what wakes someone up.

#### Faded practice: host `db02`

The attacker controls the account `deploy` and **has no root**. Only the three rules shown earlier are loaded. You find these changes by inspecting the disk:

| Changed file | Trusted reader | Trigger | Folder to watch |
| --- | --- | --- | --- |
| `/var/spool/cron/crontabs/deploy` | cron | schedule | `/var/spool/cron/` |
| `/home/deploy/.config/systemd/user/sync.service` | ? | ? | ? |
| `/home/deploy/.ssh/authorized_keys` | ? | ? | ? |

> [!question] Complete the table  
> Fill the six blanks. Then answer: how many of these three changes did the loaded rules record?

> [!check]- Answer & Why
>
| Changed file | Trusted reader | Trigger | Folder to watch |
| --- | --- | --- | --- |
| user unit | the systemd instance for `deploy` | that user's login, start, or restart | `/home/deploy/.config/systemd/user/` |
| SSH key | `sshd` | attacker connects | `/home/deploy/.ssh/` |
>
> **Zero were recorded.** The rules cover system-wide and root locations only. Persistence does not require root.
>
> systemd also reads user units from `~/.config/systemd/user/`. A setting called *lingering* lets a user's services run without that user being logged in, so check whether it is enabled. No hits here means "not watched", not "not changed". [manpages.debian.org](https://manpages.debian.org/bookworm/systemd/systemd.unit.5.en.html)

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A colleague says: "I walked the whole process tree from the reverse shell. There is nothing after the kill, so we're clean." In three or four sentences, explain why the tree cannot support that claim, and what links a later relaunch to the original intrusion.

> [!check]- Answer & Why  
> A process tree records which process created which. A cron job or service is created by cron or systemd, so it does not appear under the reverse shell. An SSH key creates no process at all until someone connects.
>
> The link is the **stored change**: an intrusion process wrote the file, and a trusted program later read it.

> [!question] Apply it to a new case  
> Host `files03` has watch rules on the cron and systemd folders, but none on any `.ssh` folder.
>
> - 02:14: `CONFIG_CHANGE ... op=remove_rule key="persist_cron"`
> - 02:14 to 03:00: no watch hits
> - 03:00: `Accepted publickey for backup from 198.51.100.23`, a new address for this account
>
> State (a) what you can conclude, (b) what you cannot, and (c) what you would check next.

> [!check]- Answer & Why  
> **(a)** A cron watch was removed at 02:14. At 03:00 someone holding an accepted private key logged in as `backup`.
>
> **(b)** You cannot conclude that no persistence was added after 02:14. Cron changes were no longer watched, and `.ssh` never was. You also cannot yet say the login is malicious, because a new address has innocent explanations.
>
> **(c)** Check the following:
>
> - Who removed the rule: its `auid`, session, and the related process events.
> - The fingerprint of the accepted key, and whether the key's owner is known and expected.
> - The current contents of `authorized_keys`, cron files, and unit files for all accounts.
> - Records already sent to another machine.
> - What session opened at 03:00 did next.
>
> A file's modification time is a useful lead but not proof, since it can be altered. Ending the 03:00 session alone would leave the key in place.

### Retention Anchors

**Core primitives**

- **Persistence:** a stored change that gives code or access a way back.
- **File-write watch:** records who opened a watched location to change it, not what was written.
- **Log tampering:** changing what is recorded or what was recorded.

**Causal edges**

- Intrusion process → writes file → trusted reader → trigger → new process or session
- Rule removed or daemon stopped → missing hits → absence stops being informative

**Three questions for any suspected return path**

1. What was stored?
2. Who will read it?
3. What triggers it?

**Boundary conditions**

- Watches see only the paths you listed, from the time they were loaded.
- Watch the reader's configuration, because the launched program can be almost anywhere.
- Non-root accounts can persist too.
- cron, systemd units, and SSH keys are not the complete list.
