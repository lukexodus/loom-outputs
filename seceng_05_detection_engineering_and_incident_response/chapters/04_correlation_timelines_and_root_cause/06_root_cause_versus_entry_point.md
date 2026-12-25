## Root Cause Versus Entry Point

### Advance Organizer

**Where you are.** You can trace backward from an **anchor event** (the record you start from) to what caused it, and forward to what it affected. This unit splits "what happened?" into three questions that are easy to blur:

1. **How did the attacker get in?**
2. **Why did that way in work?**
3. **What could that access reach?**

**Refresher.** A claim is **Observed** when a record states it, **Inferred** when you reason to it from records, and **Unknown** when nothing you hold settles it.

**Why it matters.** Each question leads to a different repair. If you answer only the first, you shut out one visit, while the flaw and anything the attacker took may remain. Writing detections and ordering containment steps come later and depend on these answers.

> [!question] Entry Prediction  
> An alert fires on server `img-01`: the web service's account ran `curl` (a command-line web client) to fetch the server's cloud credentials.
>
> 1. What is the root cause: (a) `curl` is installed, (b) the attacker's IP address was allowed in, (c) `img-01` is infected, or (d) something these records do not yet show?
> 2. Is the damage limited to `img-01`? Commit to yes, no, or "can't tell", and say why.

> [!check]- Answer & Why
>
> 1. **(d).** The alert shows one action taken *after* the attacker could already run commands. Removing `curl` leaves that ability in place, and other programs can fetch the same data. Blocking one address leaves the same flaw open to every other address.
> 2. **No safe "yes" exists.** The command asked for cloud credentials. A credential works wherever the cloud accepts it, which can be far from `img-01`.

### Concrete-to-Abstract Model

#### The records

`img-01` runs `thumbd`, a web service that makes thumbnail images. All times are UTC on 2026-11-18 and already normalized. Records are simplified and decoded. A **web access log** is the web server's own list of requests it received.

```text
R1 02:14:07 web    src=203.0.113.50 GET /thumb?file=a.png%3Bbash+-c+...
R2 02:14:07 auditd pid=4102 ppid=812(thumbd) uid=33 auid=unset exe=/usr/bin/dash
                   argv: sh -c "convert /srv/in/a.png;bash -c '<reverse shell>' ..."
R3 02:14:07 auditd pid=4104 ppid=4102 uid=33 exe=/usr/bin/bash  argv: bash -i
R4 02:14:07 eBPF   pid=4104 10.0.1.20:51544 -> 198.51.100.7:443  (no TLS handshake)
R5 02:16:31 auditd pid=4188 ppid=4104 uid=33 exe=/usr/bin/curl          <- ALERT
                   argv: curl http://169.254.169.254/.../security-credentials/img-role
R6 02:20:02 cloud  ListBuckets key=ASIA…T1 (role img-role) src=198.51.100.7
R7 02:24:15 cloud  CreateAccessKey user=backup-svc key=ASIA…T1 -> new AKIA…N7
R8 02:26:40 auditd pid=4230 ppid=4104 uid=33 exe=/usr/bin/crontab  argv: crontab /tmp/.c
R9 03:05:12 cloud  ListUsers key=AKIA…N7 src=192.0.2.99 errorCode=AccessDenied
```

In plain words: a web request carried extra shell text, the server ran it, and a reverse shell connected out. The attacker then asked for the server role's credentials, used them from outside the server, made a new long-term key, and scheduled a job (`crontab` edits the list of timed commands).

#### The structure

```mermaid
flowchart TD
    W["WHY IT WORKED<br/>file name pasted into a shell command"]
    E["HOW THEY GOT IN<br/>web request R1"]
    S["Shell on img-01 as uid 33<br/>R2 to R4"]
    C["img-role temporary credential<br/>R5, R6"]
    K["New long-term key for backup-svc<br/>R7, R9"]
    J["Scheduled job on img-01<br/>R8"]
    W -->|makes usable| E
    E --> S
    S --> C
    C --> K
    S --> J
    subgraph BR["WHAT IT COULD REACH"]
        S
        C
        K
        J
    end
```

#### The three ideas

| Idea | Meaning | In this case | What you repair |
| --- | --- | --- | --- |
| **Initial access** | The first step by which the attacker gained the ability to act inside your systems | The request in R1 | Cut off the foothold it created |
| **Underlying weakness (root cause)** | The condition you control that made that step succeed | `thumbd` pastes a user's file name into a shell command | Change the code so input is never run as a command |
| **Blast radius** | Everything the gained access *could* reach, whether or not you saw it used | The host, the role's permissions, the new key's permissions, and more | Check and secure every item |

The weakness here is called **command injection**: text sent by a user gets run as part of a command. The `;` ends the intended command and starts the attacker's.

**What always holds:** initial access is an *event*, the underlying weakness is a *condition* that existed before that event, and the blast radius is a *set* of things. A process record can help you find all three, but the process itself is rarely the answer to the second or third.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the `img-01` case

**Step 1. Trace backward to initial access.**

Start at the anchor, R5, and follow parent process IDs: `4188 → 4104 → 4102 → 812 (thumbd)`. Then join R2 to R1 using both the time and the shared text `a.png;bash -c`.

*Why:* the parent chain shows the shell came from the web service. Matching text is a much stronger link than closeness in time alone.

**Initial access:** the R1 request from `203.0.113.50`. R1 and R2 are Observed. That R1 caused R2 is Inferred, with strong support.

**Step 2. Ask why it worked, then test the answer.**

R2 shows the requested file name sitting inside an `sh -c` command line. Test each candidate cause with one question: *if this condition had been different, would this step have failed?*

| Candidate | Result of the test | Verdict |
| --- | --- | --- |
| Service builds a shell command from the file name | Without this, the `;` is just part of a name | **Cause of entry** |
| `curl` is installed | Entry happened before `curl` ran | Not a cause |
| Role can read all buckets and create keys | Entry still happens, but R6 and R7 are refused | **Widened the reach** |
| Metadata service answered a plain request | A stricter mode asks for a session token first, but someone with a shell can request one too | Would not have stopped R5 |

*Why:* the test separates conditions that mattered from things that were merely present. An incident can have several weaknesses, so record which step each one enabled.

*Grade:* the records show the text reaching the shell (Observed). That the code glues strings together is Inferred until you **read the code**. Logs point to the flaw, and the code or configuration confirms it.

**Step 3. Grow the blast radius until nothing new appears.**

List what the attacker holds. For each holding, read its *permissions*. If a permission yields a new holding, add it and repeat. Suppose configuration review shows the following.

| Holding | Permits | Seen used? |
| --- | --- | --- |
| Shell as uid 33 | Read `thumbd`'s database password file, then reach the database | Unknown (file reads not recorded) |
| Shell as uid 33 | Obtain `img-role` credentials | Yes: R5 attempt, R6 use |
| `img-role` | Read every storage bucket | Listing seen (R6). Object reads Unknown (data events off) |
| `img-role` | Create a key for `backup-svc` | Yes: R7 |
| `backup-svc` key | Delete backups, read database snapshots | Unknown. R9 shows only a refused user listing |
| Scheduled job | Restart the attacker's commands later | Creation seen (R8) |

*Why read permissions?* Logs show what was recorded as **used**. Permissions show what was **reachable**. A missing record does not mean no access happened, especially when that kind of event was never logged.

#### Misconception repair

**"The process that drew attention is the root cause."** `curl` drew attention because someone chose to watch that request. It is four links down the chain in the diagram's terms: weakness, request, shell, then this command. Killing PID 4188 changes nothing about R1 working again.

**"The blast radius is only the host that alerted."** Recall *Where Host Meets Cloud*: instance role credentials can be copied and used elsewhere, as in R6. Recall *Persistence and Tampering*: some changes outlive the process that made them. Now suppose you terminate `img-01` immediately:

| Item | Effect of terminating `img-01` |
| --- | --- |
| Reverse shell and scheduled job | Gone with the host and its disk |
| Copied temporary credential | **Still valid** until it expires or its permissions are denied |
| `AKIA…N7` key | **Still valid** until disabled or deleted |
| Flawed code | **Returns** if a replacement is built from the same version |
| Evidence in memory and on disk | May be **lost** |

So termination is a poor automatic first move. Knowing the blast radius tells you which access lives outside the host.

#### Faded example: your turn

An alert fires on a mining program (software that burns processor time to earn cryptocurrency) on a virtual machine nobody recognizes.

```text
S1 09:02:11 cloud  GetCallerIdentity user=ci-deploy key=AKIA…CI src=192.0.2.44
S2 09:03:40 cloud  AssumeRole role=deploy-role key=AKIA…CI src=192.0.2.44 -> ASIA…D1
S3 09:06:02 cloud  RunInstances key=ASIA…D1 src=192.0.2.44 -> instance i-0new
S4 09:09:30 auditd host=i-0new uid=0 exe=/tmp/xm                       <- ALERT
```

Configuration facts:

- `ci-deploy` is the build system's long-term key, accepted from any address. The address `192.0.2.44` is not yours.
- `deploy-role` can start servers, read the `release-artifacts` bucket, and replace the code of a cloud function `billing-export` (a small program the provider runs for you under its own role).
- That function's role can read the customer database export.
- Object-level (data event) logging is off.

**Step 1, done for you.** Trace backward: S4 is on the instance created by S3. S3 used the key issued by S2. S2 and S1 share the same long-term key and source.

> [!question] Complete steps 2 and 3  
> State (a) the initial access, (b) the underlying weakness, with what is Observed and what is Unknown, and (c) the blast radius, split into seen and reachable.

> [!check]- Answer & Why  
> **(a) Initial access:** use of the `ci-deploy` key from `192.0.2.44`, first seen at S1. Check all earlier retained records for this key, because an earlier use from a foreign address would move the start back. The miner is a late consequence.
>
> **(b) Weakness:** a long-lived key that works from anywhere (Observed in configuration). Had the role assumption been allowed only from the build system's addresses, S2 would have been refused. **How the attacker obtained the key is Unknown.** A code repository, a laptop, or the build system are competing hypotheses. Do not pick one without evidence.
>
> **(c) Seen:** the key use, the role assumption, the new instance, and the miner. **Reachable:** other servers the role can start, `release-artifacts` (reads Unknown), the `billing-export` code, and **through that code, the customer export**. Replacing a function's code lets you act with the function's role, so the closure goes one hop further than the role's direct permissions. Check whether the code was changed.

### Exit Check (Production & Transfer)

```text
X1 22:40:12 sshd   ci-02 Accepted publickey for deploy from 203.0.113.80 (key K1)
                   login session ses=88, auid=1007
X2 22:41:03 auditd ci-02 auid=1007 uid=0 ses=88 exe=/usr/bin/bash
X3 22:43:50 auditd ci-02 auid=1007 uid=0 ses=88 exe=/usr/bin/tee            <- ALERT
                   wrote /root/.ssh/authorized_keys
```

Configuration facts: key K1 opens the `deploy` account on `ci-02`, `db-01`, and `db-02`. On all three, `deploy` can become root without a password. The private half of K1 is supposed to exist only on the build service, and `203.0.113.80` is not that service.

> [!question] Produce and transfer
>
> 1. Explain in two or three sentences why `tee` (a command that writes its input to a file) is not the root cause.
> 2. Give the initial access, the underlying weakness, and the blast radius, with honest evidence grades.
> 3. A teammate says, "Terminate `ci-02` and we're done." What survives?

> [!check]- Answer & Why  
> **1.** `tee` only carried out a write that the session was already permitted to make. The access existed from the SSH login at X1, and replacing `tee` with any other writing tool would give the same result. The shared `auid` and session ID tie X3 back to that login even though the user ID changed to root.
>
> **2. Initial access:** the K1 login at X1, the earliest in these records (search further back). **Weakness:** how the private key left the build service is **Unknown**. Configuration shows that one key, usable from this outside address, opens three hosts and leads to root on each. Restricting where K1 is accepted from would have refused X1. Passwordless root did not let the attacker in, but it widened the reach.
>
> **Blast radius:** all three hosts with root access, the data on them, and any credentials or internal services reachable from them. Activity on `ci-02` is Observed. Use of `db-01` and `db-02` is Unknown until you check their login and audit records.
>
> **3.** K1 still opens `db-01` and `db-02`. Any copied data or credentials remain with the attacker, and any changes already made on other hosts remain. The unexplained key theft can also happen again. Terminating `ci-02` may destroy evidence about all of these.

### Retention Anchors

**Core ideas**

- **Initial access** answers *how they got in* and is an event.
- **Underlying weakness** answers *why it worked* and is a condition you can change.
- **Blast radius** answers *what could be reached* and is a set that includes more than what you saw used.

**Causal links**

- Weakness → makes initial access succeed → yields a foothold → permissions yield more holdings → blast radius.
- Test a cause: *if this were different, would that step have failed?*
- Build the reach: holding → permissions → new holding, repeated until nothing new appears.

**Boundary conditions**

- The alerting process marks where you **noticed**, which may be far from where things **started**.
- An incident can have several weaknesses: some allow entry and others widen reach.
- The earliest record found is only the earliest within what you searched and kept.
- "No record of use" means Unknown when that activity was not logged.
- Terminating a host does not cancel credentials or keys that already left it.
