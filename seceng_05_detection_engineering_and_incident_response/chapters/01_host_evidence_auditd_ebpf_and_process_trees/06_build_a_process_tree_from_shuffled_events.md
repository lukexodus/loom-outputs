## Build a Process Tree From Shuffled Events

### Advance Organizer

**Goal.** Write code that turns unordered host records into a correct **process tree**, a structure where each process hangs under the process that created it. It must stay correct when a process ID is reused and when a child outlives its parent.

**What you already have**

- **How a command becomes a process (ch01.it01):** `fork` or `clone` creates a child, and `execve` then replaces the program inside that same process.
- **Reassembling one auditd event (ch01.it02):** records sharing a serial number describe one event.
- **Joining two log streams (ch00.it07):** you match records on a join key, limited by time.

**New in this unit**

| Term | Plain meaning |
| --- | --- |
| **Stable process key** | PID plus start time, which names one process for its whole life |
| **Ancestry walk** | Following "who created this?" links upward until there are no more |
| **Reparenting of orphans** | When a parent exits first, the kernel gives its still-running child (the *orphan*) a new parent |

**When to use this.** Use it whenever you have a suspicious process or connection and need to know where it came from. That answer anchors the attack timeline and the search for root cause.

---

> [!question] Entry Prediction  
> Four records from one host arrive in this order:
>
| # | Time (UTC) | Record | PID | Parent PID | Detail |
| --- | --- | --- | --- | --- | --- |
| 1 | 10:07:00.010 | execve | 4120 | 700 | `python3 backup.py` |
| 2 | 10:00:30.000 | connect | 4150 | 1 | to `203.0.113.9:443` |
| 3 | 10:00:02.010 | execve | 4120 | 4100 | `bash update.sh` |
| 4 | 10:00:05.010 | execve | 4150 | 4120 | `/tmp/.u/agent` |
>
> A script keeps one entry per PID, holding the record with the latest time. It then looks up the parent of PID 4150. What does it report, and who really created PID 4150?

> [!check]- Answer & Why  
> The script reports that **PID 1** is the parent. The latest record for 4150 is the connection, which says parent 1. PID 1 is `init`, the first process on the system.
>
> Suppose you "fix" this by taking the parent number 4120 from record 4. The script now looks up 4120, finds the latest entry, and blames **`python3 backup.py`**. That process did not exist when the agent started.
>
> The real creator is the `bash update.sh` process that held PID 4120 at 10:00.
>
> Two assumptions failed:
>
> - **"A PID identifies one process in a log dump."** It identifies one process only *at a given moment*.
> - **"A process's current parent is the one that created it."** That stops being true once the creator exits.

---

### Conceptual Why + Worked Example

#### Three reasons the method works

| Fact about Linux | Consequence for your code |
| --- | --- |
| A PID is on loan. After a process exits, its number can be issued again. | Key each process on **(PID, start time)**, never PID alone. |
| The creator is fixed at birth, but the current parent can change. | Store **creator** and **current parent** as two separate fields. |
| A record's meaning depends on what happened before it. | **Sort by time first**, then replay the records one at a time. |

*Replay* means processing records in time order while remembering which process holds each PID *right now*.

#### The raw evidence

These audit records are trimmed to the fields used here, on a 64-bit x86 host. The number after `audit(` is seconds since 1 January 1970 UTC, followed by the event serial.

```text
type=SYSCALL msg=audit(1798106402.000:5102): syscall=56 success=yes exit=4120 ppid=700 pid=4100 auid=1001 ses=12 exe="/usr/bin/bash"
type=SYSCALL msg=audit(1798106402.010:5103): syscall=59 success=yes exit=0 ppid=4100 pid=4120 auid=1001 ses=12 exe="/usr/bin/bash"
type=EXECVE  msg=audit(1798106402.010:5103): argc=2 a0="bash" a1="update.sh"
type=SYSCALL msg=audit(1798106430.000:5140): syscall=42 success=yes exit=0 ppid=1 pid=4150 auid=1001 ses=12 exe="/tmp/.u/agent"
type=SOCKADDR msg=audit(1798106430.000:5140): saddr=020001BBCB0071090000000000000000
```

- **Event 5102** (`syscall=56`, `clone`): process 4100 created a child. The `exit=4120` value is the **child's PID**.
- **Event 5103** (`59`, `execve`): child 4120 loaded a new program. Its PID and start time did not change.
- **Event 5140** (`42`, `connect`): the hex `saddr` decodes to `203.0.113.9`, port 443. The record says `ppid=1`.

Notice that `auid=1001` and `ses=12` survive into event 5140. Children inherit the login ID and session ID, and reparenting does not change them. They corroborate that the agent came from that login session, even though `ppid` no longer shows it.

#### Step 0: Collect the right records

| You need | Why | Sources |
| --- | --- | --- |
| Creation: `clone`, `clone3`, `fork`, `vfork` | Gives the creator and the start time | audit rule or eBPF hook |
| Program replacement: `execve`, `execveat` | Gives the program and arguments | audit rule or eBPF hook |
| Exit | Frees the PID and creates orphans | `exit_group` rule or eBPF exit hook |
| Snapshot of running processes | Covers processes older than your logs | listing taken when collection starts |

#### Step 1: Normalize to one JSON line per event

The records are still shuffled. In `fork` records, `pid` is the parent and `child` is the new process. Times are shortened to one day's clock time.

```json
{"t":"10:00:05.010","type":"exec","pid":4150,"ppid":4120,"exe":"/tmp/.u/agent"}
{"t":"10:07:00.000","type":"fork","pid":700,"child":4120}
{"t":"08:00:00.000","type":"snapshot","pid":1,"ppid":0,"exe":"/sbin/init"}
{"t":"10:00:30.000","type":"connect","pid":4150,"ppid":1,"dst":"203.0.113.9:443"}
{"t":"10:00:03.010","type":"exec","pid":4135,"ppid":4120,"exe":"/usr/bin/curl"}
{"t":"10:00:00.100","type":"fork","pid":700,"child":4100}
{"t":"10:00:06.000","type":"exit","pid":4120}
{"t":"10:00:02.000","type":"fork","pid":4100,"child":4120}
{"t":"10:07:00.010","type":"exec","pid":4120,"ppid":700,"exe":"/usr/bin/python3","args":"backup.py"}
{"t":"10:00:05.000","type":"fork","pid":4120,"child":4150}
{"t":"10:00:00.150","type":"exec","pid":4100,"ppid":700,"exe":"/usr/bin/bash"}
{"t":"08:00:05.000","type":"snapshot","pid":700,"ppid":1,"exe":"/usr/sbin/sshd"}
{"t":"10:00:04.000","type":"exit","pid":4135}
{"t":"10:00:03.000","type":"fork","pid":4120,"child":4135}
{"t":"10:00:02.010","type":"exec","pid":4120,"ppid":4100,"exe":"/usr/bin/bash","args":"update.sh"}
```

Here `sshd` is the service that accepts remote logins. For a snapshot line, `t` is the time that process started.

#### Step 2: Sort and replay

```python
import json

# If two records share a timestamp, process the cause before the effect
RANK = {"snapshot": 0, "fork": 1, "exec": 2, "connect": 3, "exit": 4}

def build(lines):
    events = [json.loads(line) for line in lines]
    events.sort(key=lambda e: (e["t"], RANK[e["type"]]))   # undo the shuffle

    nodes = {}   # (pid, start) -> facts about ONE process
    live = {}    # pid -> key of the process holding that PID right now

    def new_node(key, creator, program):
        nodes[key] = {"creator": creator, "parent_now": creator,
                      "programs": [program], "connections": []}
        live[key[0]] = key                 # a reused PID now points here

    for e in events:
        pid = e["pid"]
        if e["type"] != "snapshot" and pid not in live:
            # Creation never seen: keep a visible placeholder, do not guess
            new_node((pid, "unseen@" + e["t"]), None, "?")

        if e["type"] == "snapshot":
            new_node((pid, e["t"]), live.get(e["ppid"]), e["exe"])
        elif e["type"] == "fork":
            parent = live[pid]
            program = nodes[parent]["programs"][-1]   # child starts as a copy
            new_node((e["child"], e["t"]), parent, program)
        elif e["type"] == "exit":
            dead = live.pop(pid)                      # release the PID
            for k in live.values():                   # running children only
                if nodes[k]["parent_now"] == dead:
                    nodes[k]["parent_now"] = None     # adopter not yet observed
        else:                                         # exec or connect
            node = nodes[live[pid]]
            node["parent_now"] = live.get(e["ppid"])  # never touches "creator"
            if e["type"] == "exec":
                label = e["exe"] + " " + e.get("args", "")
                node["programs"].append(label.strip())
            else:
                node["connections"].append((e["t"], e["dst"]))
    return nodes
```

**Why each choice matters**

- **Sort by timestamp, not serial number.** An audit timestamp marks when the system call *started*, while the serial is assigned later, typically as the record is written. A parent paused inside `vfork` writes its record late, so serial order can disagree with cause and effect.
- **`live` is separate from `nodes`.** `live` forgets a PID when its process exits, while `nodes` keeps every process that ever existed.
- **`exec` appends a program without making a node.** It is the same process running different code.
- **The adopter is observed, not assumed.** It is not always PID 1, so the code waits for a later record to say who it is.

#### Step 3: Print the tree and walk the ancestry

```python
def show(nodes, parent=None, depth=0):
    for key, n in nodes.items():
        if n["creator"] == parent:                     # tree follows CREATOR
            moved = n["creator"] and n["parent_now"] != n["creator"]
            tag = "  [reparented]" if moved else ""
            print("  " * depth + f"{key[0]} {n['programs'][-1]} @{key[1]}{tag}")
            show(nodes, key, depth + 1)

def ancestry(nodes, key):
    chain = []
    while key is not None:
        chain.append((key[0], nodes[key]["programs"][-1]))
        key = nodes[key]["creator"]                    # one step upward
    return chain[::-1]                                 # oldest first

nodes = build(open("events.jsonl"))
show(nodes)
print(ancestry(nodes, (4150, "10:00:05.000")))
```

`show` produces:

```text
1 /sbin/init @08:00:00.000
  700 /usr/sbin/sshd @08:00:05.000
    4100 /usr/bin/bash @10:00:00.100
      4120 /usr/bin/bash update.sh @10:00:02.000
        4135 /usr/bin/curl @10:00:03.000
        4150 /tmp/.u/agent @10:00:05.000  [reparented]
    4120 /usr/bin/python3 backup.py @10:07:00.000
```

The **ancestry walk** for the agent gives `init → sshd → bash → bash update.sh → agent`.

```mermaid
flowchart TD
    I["PID 1 init<br/>start 08:00:00"] --> S["PID 700 sshd<br/>start 08:00:05"]
    S --> B["PID 4100 bash<br/>start 10:00:00.100"]
    B --> U["PID 4120 bash update.sh<br/>start 10:00:02<br/>exit 10:00:06"]
    U --> C["PID 4135 curl<br/>start 10:00:03"]
    U --> A["PID 4150 agent<br/>start 10:00:05"]
    S --> P["PID 4120 python3 backup.py<br/>start 10:07:00"]
    I -. "adopted after 10:00:06" .-> A
```

Solid arrows mean "created". The dashed arrow means "became current parent later". The two boxes numbered 4120 are different processes.

**What you may conclude:** the agent descends from a remote login session under login ID 1001. The tree does **not** show how that login was obtained. It also does not prove `curl` wrote the agent file, because sharing a creator is not the same as passing data.

---

### Faded Example

A new log from another host, already normalized and still shuffled:

| Label | Time | Type | PID | Parent PID | Child or program |
| --- | --- | --- | --- | --- | --- |
| A | 11:00:09.000 | exit | 2200 |  |  |
| B | 11:00:01.000 | fork | 900 |  | child 2200 |
| C | 11:00:08.000 | fork | 2200 |  | child 2201 |
| D | 11:00:20.000 | exec | 2201 | 1 | `/var/tmp/sync` |
| E | 11:00:12.000 | fork | 900 |  | child 2200 |
| F | 11:00:12.010 | exec | 2200 | 900 | `/usr/bin/ls` |
| G | 11:00:01.010 | exec | 2200 | 900 | `/usr/bin/bash` |

The snapshot holds `init` (PID 1, start 08:00:00) and `sshd` (PID 900, parent 1, start 08:00:05).

> [!question] Fill the gaps  
> **Part 1: replay by hand.** Put the labels in order, then fill each `?`.
>
| After record | `live[2200]` | 2201's creator | 2201's current parent |
| --- | --- | --- | --- |
| B | ? | not born | not born |
| G | unchanged | not born | not born |
| C | unchanged | ? | ? |
| A | ? | unchanged | ? |
| E | ? | unchanged | unchanged |
| F | unchanged | unchanged | unchanged |
| D | unchanged | unchanged | ? |
>
> **Part 2: complete the code.**
>
> 
>
```python
events.sort(key=lambda e: (______, ______))       # gap 1
new_node((______, ______), parent, program)       # gap 2: in the fork branch
key = nodes[key][______]                          # gap 3: in the ancestry walk
```

> [!check]- Answer & Why  
> **Order:** B, G, C, A, E, F, D.
>
| After record | `live[2200]` | 2201's creator | 2201's current parent |
| --- | --- | --- | --- |
| B | (2200, 11:00:01.000) | not born | not born |
| G | unchanged | not born | not born |
| C | unchanged | (2200, 11:00:01.000) | (2200, 11:00:01.000) |
| A | empty | unchanged | unknown (`None`) |
| E | (2200, 11:00:12.000) | unchanged | unchanged |
| F | unchanged | unchanged | unchanged |
| D | unchanged | unchanged | (1, 08:00:00) |
>
> **Code:**
>
> 1. `e["t"], RANK[e["type"]]` puts records in time order and breaks ties with cause first.
> 2. `e["child"], e["t"]` is the new process's stable key. Using `e["pid"]` would name the parent.
> 3. `"creator"` answers where a process came from. `"parent_now"` would jump to `init` and lose the `bash` process.
>
> **The trap in record D:** `sync` ran `execve` only *after* its creator had exited, so its only `execve` record says parent 1. A collector that logs `execve` alone would conclude that `init` launched it. The `fork` record C is what preserves the truth.
>
> The ancestry is `init → sshd → bash (11:00:01) → sync`. The `ls` process merely received the same PID later.

---

### Boundary Conditions & Failure Modes

#### When the records are incomplete

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| Events lost under load, or a rule omits a creation call | Creator is unknown. If both an exit and a creation are lost, records attach to the *old* process. | Keep "unseen" placeholders. Flag a parent PID that changes with no recorded parent exit. |
| Only `execve` is logged | No true start time; children that never call `execve` are invisible; the recorded parent may be an adopter. | Label the links as inferred. |
| Process killed by a signal | It makes no exit system call, so an `exit_group` rule sees nothing. | Use a kernel exit hook, and let a later creation replace the PID. |
| Process already running at snapshot | Its snapshot parent may already be an adopter. | Treat snapshot links as *current* parent, with creator unconfirmed. |

Collecting ten times more `execve` records does not repair any of these gaps. The tree needs the right *event types* with consistent fields.

#### When the numbers mislead

- **Threads.** A *thread* is an extra line of execution inside one process, and `clone` creates threads too. Counting them as processes adds false nodes. For `clone`, check the thread flag (`CLONE_THREAD`). `clone3` passes its flags indirectly, so a basic audit record does not show them, while an eBPF sensor can.
- **Containers.** A process in a container can have one PID inside and another on the host. The `exit=` value of `clone` is the number *the caller sees*, which may not match the host `pid=` field in later records. Map the two before linking.
- **Many hosts or reboots.** Extend the key to (host, boot ID, PID, start time). The boot ID is a value that changes at every restart.
- **Two sensors.** One may report the `fork` record time and another the kernel's own start time. Do not require the two to be exactly equal.

#### When the method itself has limits

- **Creator is not the same as requester.** If a process asks an already-running service to start a program, the tree shows the service as creator. You need that service's own logs to find the requester.
- **Live streams.** You cannot sort a stream that never ends. Hold records briefly in a time window, replay them in order, and set late arrivals aside for correction. A longer window tolerates more delay but slows your answer.
- **Killing too early.** Killing a suspect parent reparents its running children, so a live process listing no longer shows they were its children. Record the live processes and connections before anyone decides what to stop.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: reconstruct without help  
> Snapshot:
>
| Start | PID | Parent PID | Program |
| --- | --- | --- | --- |
| 07:00:00 | 1 | 0 | `/sbin/init` |
| 07:00:02 | 450 | 1 | `/usr/local/bin/supervisor` |
| 07:00:09 | 500 | 450 | `/usr/local/bin/job-runner` |
>
> Events, shuffled:
>
| Time | Type | PID | Parent PID | Detail |
| --- | --- | --- | --- | --- |
| 14:05:00.000 | connect | 620 | 450 | to `198.51.100.7:8443` |
| 14:00:00.000 | fork | 500 |  | child 610 |
| 14:03:00.000 | fork | 500 |  | child 610 |
| 14:00:01.000 | fork | 610 |  | child 620 |
| 14:00:01.010 | exec | 620 | 610 | `/dev/shm/k` |
| 14:00:00.010 | exec | 610 | 500 | `bash fetch.sh` |
| 14:00:02.000 | exit | 610 |  |  |
| 14:03:00.010 | exec | 610 | 500 | `gzip report.csv` |
>
> 1. Give the stable key of the process that made the connection, and its full ancestry.
> 2. Why does the connection record show parent 450?
> 3. Is `gzip` involved in creating that process?

> [!check]- Answer & Why
>
> 1. The key is **(620, 14:00:01.000)**. The ancestry is `init → supervisor → job-runner → bash fetch.sh (610, 14:00:00) → /dev/shm/k`.
> 2. Its creator exited at 14:00:02, so the kernel reparented it. Linux hands an orphan to the nearest living ancestor that has asked to adopt orphans (called a **subreaper**), and otherwise to PID 1. The evidence shows that the supervisor, PID 450, adopted it. It did not create it.
> 3. **No.** `gzip` is (610, 14:03:00.000), born after process 620. A creator must already exist when its child is born. It shares only the number 610 with `bash fetch.sh`.

> [!question] Transfer: attribute connections from a second stream  
> A separate connection collector on the same host records only time, PID, and destination. Your tree knows these two processes:
>
| Process | Start | Exit | Program |
| --- | --- | --- | --- |
| X | 09:00:00 | 09:00:40 | `python3 report.py` |
| Y | 09:26:00 | still running | `/tmp/.cache/upd` |
>
> Both had PID 3050. Attribute each connection:
>
| Connection | Time | PID | Destination |
| --- | --- | --- | --- |
| c1 | 09:00:39.500 | 3050 | `198.51.100.20:443` |
| c2 | 09:26:03.000 | 3050 | `203.0.113.9:443` |
| c3 | 09:14:00.000 | 3050 | `203.0.113.9:443` |
>
> State the join rule you used.

> [!check]- Answer & Why  
> **Rule:** same PID (the join key), *and* connection time falls between that process's start and exit (the time bound). A running process has no upper limit yet.
>
> - **c1 → X.**
> - **c2 → Y.**
> - **c3 → neither.** No known process held PID 3050 at 09:14. Report it as unattributed and investigate the gap. A third process may have held the number, or a clock or record may be wrong.
>
> Sharing a destination with c2 is a lead worth following, but it does not make c3 belong to Y. Joining on PID alone would have matched all three connections to both processes.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A PID used to link two records | Ask which process held it *at that time* |
| `ppid=1`, or an unexpected parent | Look for the `fork` record and a parent exit |
| Shuffled or merged logs | Sort by event time, then replay |
| A record with no known creation | Mark it unseen |

**Invariants** (statements that must always hold in a correct tree)

- One node per (PID, start time), within one host and boot.
- A creator starts no later than its child and never changes.
- `execve` changes the program, not the process.
- Only the *current* parent can change.

**Error traps**

- Keeping `table[pid]` and letting the newest record overwrite it.
- Building the tree from each record's latest `ppid`.
- Treating audit serial order as cause-and-effect order.
- Guessing a missing link and presenting it as observed.

**One-sentence model:** name each process by PID and start time, link it to its creator at birth, and record later adoption separately.
