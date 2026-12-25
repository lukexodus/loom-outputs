## Who Really Did It: uid, euid, auid

### Advance Organizer

In the last unit (ch01.it02) you reassembled one auditd event: **lines that share a serial number describe one event**. You can now say *what* was run. An investigator's next question is *who* ran it.

| Step | Question | Unit |
| --- | --- | --- |
| Reassemble the event | What happened? | ch01.it02 |
| **Read the identity fields** | **Which account is behind it?** | **this unit** |
| Question the names | Can I trust what it calls itself? | ch01.it04 |

From ch00.it04: a **principal** is an identity that can be given permissions, a **credential** proves you are that principal, and a **permission check** decides whether an action is allowed. From ch00.it02: each running **process** carries identity numbers with it.

The problem is that one audit record carries several user IDs, and they can disagree.

> [!question] Entry Prediction  
> These two lines are one event, trimmed to the fields this unit uses. `syscall=59` is `execve` on this 64-bit Intel/AMD host. Account 0 is `root` and account 1001 is `priya`. The file `/etc/shadow` holds password data.
>
> 
>
```text
type=SYSCALL msg=audit(1798078445.140:9002): syscall=59 pid=2232 auid=1001 uid=0 euid=0 ses=12
type=EXECVE  msg=audit(1798078445.140:9002): argc=2 a0="cat" a1="/etc/shadow"
```
>
> Did somebody log in as `root`? Write down yes, no, or can't tell, and name the field you relied on.

> [!check]- Answer & Why  
> **No.** The login belongs to account 1001 (`priya`), shown by `auid=1001`. The `uid=0` and `euid=0` fields say the process was running as root when it started `cat`. They do not say how it became root. If you answered "yes", you probably read `uid` as "who logged in". The rest of this unit separates those two ideas.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one login, one command

Here is what happened on the host, in order (all times UTC, 24 December 2026).

1. At 02:12:05, someone logs in over the network with `priya`'s password.
2. At 02:14:05, that login runs `sudo cat /etc/shadow`. **`sudo`** is a command that runs another command as a different account, usually root, after checking that you are allowed to.
3. `sudo` starts `cat`, which reads the file.

The host wrote these records:

```text
type=USER_LOGIN msg=audit(1798078325.004:8950): pid=2100 uid=0 auid=1001 ses=12 msg='op=login id=1001 addr=203.0.113.50 res=success'

type=SYSCALL msg=audit(1798078445.112:9001): syscall=59 pid=2231 auid=1001 uid=1001 euid=0 ses=12
type=EXECVE  msg=audit(1798078445.112:9001): argc=3 a0="sudo" a1="cat" a2="/etc/shadow"

type=SYSCALL msg=audit(1798078445.140:9002): syscall=59 pid=2232 auid=1001 uid=0 euid=0 ses=12
type=EXECVE  msg=audit(1798078445.140:9002): argc=2 a0="cat" a1="/etc/shadow"
```

Read down the columns. `uid` and `euid` change. `auid` and `ses` do not.

#### A picture you can hold on to

Think of a building. At the front desk you get a wristband with your **name** and a **visit number**. Inside, you may be handed a master keyring. The keyring changes which doors open, but your wristband still says who came in.

| In the building | On the host |
| --- | --- |
| Name on the wristband | `auid` |
| Visit number | `ses` |
| Keyring in your hand now | `euid` |

The picture breaks in two places. A new child process gets a *copy* of the wristband, which people cannot do. Also, a process with enough privilege can rewrite it (see Boundary Conditions).

#### Representational: what is copied and what changes

```mermaid
flowchart TD
    L["Login as priya, account 1001<br/>auid=1001 and ses=12 are set here"]
    S["Command shell, PID 2200<br/>uid=1001 euid=1001<br/>auid=1001 ses=12"]
    U["sudo, PID 2231<br/>uid=1001 euid=0<br/>auid=1001 ses=12"]
    C["cat, PID 2232<br/>uid=0 euid=0<br/>auid=1001 ses=12"]
    L --> S
    S -->|"fork, then execve sudo"| U
    U -->|"fork, change IDs to 0, execve cat"| C
    B["Service started at boot<br/>no login step"]
    D["Root maintenance task, PID 3050<br/>uid=0 euid=0<br/>auid=4294967295 ses=4294967295"]
    B -->|"fork, then execve"| D
```

The lower branch is a **service**: a program the system starts and keeps running on its own, with nobody logging in. Its record looks like this:

```text
type=SYSCALL msg=audit(1798078500.300:9010): syscall=59 pid=3050 auid=4294967295 uid=0 euid=0 ses=4294967295
type=EXECVE  msg=audit(1798078500.300:9010): argc=2 a0="gzip" a1="/srv/reports/daily.csv"
```

The number 4294967295 is not an account. It is the largest value the field can hold, reserved to mean **unset**. Some tools print it as `unset`.

#### The three new ideas, stated exactly

| Field | Name | Question it answers | Changed by `sudo`? |
| --- | --- | --- | --- |
| `uid` | real user ID | Which account does this process belong to? | Yes, for the command it runs |
| `euid` | **effective user ID** | Whose permissions are being checked right now? | Yes |
| `auid` | **audit login ID** | Which account logged in to start this chain? | No |
| `ses` | **login session ID** | Which particular login was it? | No |

> **Invariant.** The login step sets `auid` and `ses`. Every child process inherits them. Switching accounts changes `uid` and `euid`, and leaves `auid` and `ses` alone.

---

### First-Principles Mechanism & Misconceptions

#### Why `euid` exists

Some tasks need more power than the person asking has. Changing your own password, for example, means updating a protected file.

Linux handles this with a mark on certain program files called **set-user-ID**. When anyone runs a marked file, the new process gets the *file owner's* ID as its effective ID. The `sudo` program is owned by root and carries this mark.

So the record for starting `sudo` shows `uid=1001 euid=0`: it is still `priya`'s process, but the kernel (the core of the operating system) now checks permissions as root. The record reflects the IDs *after* the new program has started.

`sudo` then checks its own rules to decide whether `priya` may do this. If so, it uses system calls to set the IDs to 0 before running `cat`. An audit rule that selects only `execve` does not record those ID-changing calls. You see their effect in the next record.

#### Why `auid` survives

`auid` is stored separately from the IDs used for permission checks. The login step writes it once. `fork`/`clone` copies it to each child, and `execve` keeps it. `sudo` changes permission IDs and has no need to touch it. The `su` command, which switches your shell to another account, normally leaves it alone too.

The login session ID works the same way. The kernel hands out a new number when a login sets `auid`, and children inherit it. That makes `ses` a **join key**: it collects everything that descended from one login, including the login record with its source IP address.

#### Misconception 1: "`uid=0` means someone logged in as root"

**Predict.** A search returns 500 records with `uid=0`. How many root logins is that?

**Refute.** It could be zero. Services run as root without logging in, and `sudo` produces `uid=0` from ordinary logins.

**Repair.** `uid=0` describes the process. Read `auid` to learn about the login:

- `auid=0`: the `root` account itself logged in.
- `auid=1001`: account 1001 logged in and later became root.
- `auid=4294967295`: no login was recorded for this process.

#### Misconception 2: "Switching with `sudo` erases who you were"

**Predict.** After `sudo`, `uid` and `euid` are both 0. Is `priya` still anywhere in the record?

**Refute.** Yes. Record 9002 above has `auid=1001`.

**Repair.** `sudo` replaces the *power* a process runs with. It does not replace the record of which login the process came from.

#### Boundary Conditions

These limit what you may claim in an incident report.

- **An account is not a person.** `auid=1001` means `priya`'s account was used. A thief with her password produces the same value.
- **Unset does not mean no human was involved.** If an administrator asks the system to restart a service, the system starts it, and the new service process has no `auid` from that administrator.
- **Set does not prove someone was typing.** Some scheduled-job runners record a login on an account's behalf.
- **It depends on the login step.** If a way of getting in does not set `auid`, its processes show unset.
- **It is strong evidence, not proof.** A process holding the audit-control privilege, which root usually has, can change `auid` unless the system is configured to lock it.
- **`ses` is local.** Numbering restarts at reboot. Join on host, boot period, *and* `ses`.

---

### Worked Example: Trace Record 9002 to Its Origin

**Step 1. Reassemble.** Both lines carry serial 9002, so the identity fields and the argument list describe the same event.

**Step 2. Read the power.** `euid=0`, so `cat` ran with root's permissions. That is why it was able to read the password data.

**Step 3. Read the origin.** `auid=1001` is a real account number, so this chain began with a login by `priya`'s account.

**Step 4. Find that login.** Join on `ses=12` within the same host and boot. Record 8950 shows the login at 02:12:05 from `203.0.113.50`. Its `uid=0` belongs to the root-owned login program that wrote the record.

**Step 5. State the claim and its limit.** "`priya`'s account, logged in from `203.0.113.50` at 02:12:05, used `sudo` to read `/etc/shadow` as root at 02:14:05." The records do not show who held the password.

### Faded Example: Two Switches

Account 1002 is `sam`.

```text
type=USER_LOGIN msg=audit(1798080000.250:9400): pid=4990 uid=0 auid=1002 ses=31 msg='op=login id=1002 addr=198.51.100.7 res=success'

type=SYSCALL msg=audit(1798080042.100:9411): syscall=59 pid=5001 auid=1002 uid=1002 euid=0 ses=31
type=EXECVE  msg=audit(1798080042.100:9411): argc=2 a0="su" a1="priya"

type=SYSCALL msg=audit(1798080070.500:9420): syscall=59 pid=5010 auid=1002 uid=1001 euid=0 ses=31
type=EXECVE  msg=audit(1798080070.500:9420): argc=3 a0="sudo" a1="cat" a2="/etc/shadow"

type=SYSCALL msg=audit(1798080070.530:9421): syscall=59 pid=5011 auid=1002 uid=0 euid=0 ses=31
type=EXECVE  msg=audit(1798080070.530:9421): argc=2 a0="cat" a1="/etc/shadow"
```

Step 1 is done for you: event 9421 ran `cat` with `euid=0`.

> [!question] Complete the trace  
> 2. Which account's login does event 9421 come from?  
> 3. Where did that login come from?  
> 4. Why does event 9420 show `uid=1001`?  
> 5. Which accounts' passwords would you now treat as suspect?

> [!check]- Answer & Why  
> 2. **`sam` (1002).** `auid` stayed 1002 through both switches.  
> 3. **`198.51.100.7`**, found by joining on `ses=31` to record 9400.  
> 4. The `su priya` step had switched the shell to `priya`, so `sudo` was started by a process whose real user ID was 1001. That is also why `priya`'s `sudo` rights applied.  
> 5. **Both.** `sam`'s account was used to log in. By default, `su` from an ordinary account asks for the target's password, so `priya`'s was probably known too **[Inference]**. A local configuration can change that, so check it.
>
> Blaming `priya` because "her `sudo` ran it" would miss the account that actually got in.

---

### Contrasting Cases

| Case | `auid` | `uid` | `euid` | `ses` | Reading |
| --- | --- | --- | --- | --- | --- |
| Command run through `sudo` | 1001 | 0 | 0 | 12 | `priya`'s login, now root |
| Direct root login | 0 | 0 | 0 | 15 | The `root` account logged in |
| Root service task | unset | 0 | 0 | unset | Root, with no recorded login |
| Set-user-ID program running | 1002 | 1002 | 0 | 31 | `sam`'s process, using root's permissions now |
| Root service acting with less power | unset | 0 | 33 | unset | Permissions checked as account 33 (the web server account here) for now |
| **Non-example:** ordinary command | 1001 | 1001 | 1001 | 12 | No privilege change at all |

The third and first rows share `uid=0` and have completely different origins. The fourth row shows why filtering on `uid=0` alone misses processes that hold root's permissions.

#### Applying it: a rule that does not bury the analyst

A detection rule is a filter condition applied to each event as it arrives. This short program reads one reassembled event per line. Assume `events`, `alert`, and `service_queue` are already set up.

```python
UNSET = 4294967295          # "no login recorded"
ADMINS = {1001}             # accounts approved to use root

for line in events:                 # one event per line, as JSON
    e = json.loads(line)            # turn the line into a dictionary
    if e["euid"] != 0:              # not using root's permissions
        continue                    # skip it
    if e["auid"] == UNSET:          # no login behind it
        service_queue.append(e)     # keep it for separate service checks
    elif e["auid"] not in ADMINS:   # a login not approved for root
        alert(e)
```

Here are made-up counts for one day: 20,000 root-permission `execve` events, of which 10 are the attacker's. Six of those come from an unapproved login and four from a broken-into service.

| Rule | Alerts | True positives | Precision | Recall |
| --- | --- | --- | --- | --- |
| Alert on every `euid=0` | 20,000 | 10 | 0.05% | 100% |
| The program above | 40 | 6 | 15% | 60% |

$$
\text{precision} = \frac{TP}{TP + FP} = \frac{6}{6 + 34} = 15\%
$$

The second rule is far easier to work through, and it has stated blind spots. It does not alert on the four service events, and it would miss an attacker using an approved account. This is why unset events are **queued, not discarded**: "no login" is not the same as "harmless". The 34 false positives can include ordinary users running legitimate set-user-ID programs, such as a password change.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a command run through `sudo` can show `uid=0` and `auid=1001` at the same time.

> [!check]- Answer & Why  
> The login step set `auid=1001`, and each child process inherited it. `sudo`, a set-user-ID root program, gained root's effective ID and then set the command's user IDs to 0. Those changes affect the IDs that describe the current process and its power. They do not rewrite the login ID.

> [!question] 2. Discrimination
>
| Record | `auid` | `uid` | `euid` | `ses` |
| --- | --- | --- | --- | --- |
| W | 4294967295 | 0 | 0 | 4294967295 |
| X | 0 | 0 | 0 | 40 |
| Y | 1002 | 1002 | 0 | 41 |
| Z | 1002 | 0 | 0 | 41 |
>
> Which show (a) a login by the `root` account, (b) no recorded login, and (c) account 1002's login using root's permissions?

> [!check]- Answer & Why  
> (a) **X**, because `auid=0`. (b) **W**, because both `auid` and `ses` are unset. (c) **Y and Z**. Both have `auid=1002` and `euid=0`. Y is easy to miss because its `uid` is not 0.

> [!question] 3. Novel transfer  
> Account 33 runs the web server. You find:
>
> 
>
```text
type=SYSCALL msg=audit(1798081200.010:9600): syscall=59 pid=6100 auid=4294967295 uid=33 euid=0 ses=4294967295
```
>
> What can you state, what can you not state, and should you go through administrators' logins to find the source?

> [!check]- Answer & Why  
> **You can state** that a process belonging to the web server account, with no recorded login, is running with root's permissions just after an `execve`.
>
> **You cannot state** a person, a login, or a login source address. You also cannot tell from this line how the permissions were gained. A set-user-ID program is one likely route **[Inference]**.
>
> **Start with the web service, not the administrators' logins.** Nothing in the record links it to a login. A web server account gaining root's permissions deserves urgent attention unless you know of a legitimate reason on this host.

> [!question] 4. Join trap  
> Two records from one host both show `ses=12`. One is from before a reboot and one from after. Are they the same login?

> [!check]- Answer & Why  
> **Not on that evidence.** Session numbers restart at reboot, so the same number can be given to unrelated logins. Bound the join by host and by time within one boot.

> [!question] 5. Spiral link (ch00.it02 and ch00.it04)  
> For record 9002, which field names the principal used in the permission check to read `/etc/shadow`? Which names the principal whose login started the chain? Why can one process carry both?

> [!check]- Answer & Why  
> `euid=0` names **root**, used for the permission check. `auid=1001` names **`priya`**, whose credential was accepted at login. A program is a file, while a process is that program running, with its own identity numbers. Those numbers are separate fields, so one can change while another stays.

---

### Retention Anchors

**Primitives**

- `uid`: whose process it is.
- `euid`: whose permissions are checked now.
- `auid`: which account logged in. 4294967295 means unset.
- `ses`: which login, valid within one host and one boot.

**Causal edges**

- Login → sets `auid` and `ses` → copied to every child.
- Set-user-ID program → `euid` becomes the file owner's ID.
- `sudo` or `su` → changes `uid`/`euid` → `auid` and `ses` stay.
- No login step → `auid` unset.

**Refuted**

- ~~`uid=0` means someone logged in as root.~~ Check `auid`.
- ~~`sudo` erases the original identity.~~ `auid` carries it forward.
- ~~Unset means harmless.~~ It means no login was recorded.

**The trace in one line:** `euid` for power, `auid` for origin, `ses` to find the login, then state what the records cannot show.
