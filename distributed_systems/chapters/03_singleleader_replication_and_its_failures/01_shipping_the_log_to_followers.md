## Shipping the Log to Followers

### Advance Organizer

**Where you are.** This is the start of single-leader replication. A **replica** is a copy of the data held on a separate machine. This unit is about keeping that copy up to date.

**What you are building on:**

- **Logs and replay:** an append-only write-ahead log records changes in order, and replaying it rebuilds state.
- **Deterministic state machines:** the same starting state plus the same commands in the same order gives the same final state.
- **Three disasters:** replicas that disagree can cause stale reads, lost writes, and split-brain.

**The problem.** A shop keeps its stock count on one server. If that server's disk dies, the data is gone. You want a second machine holding the same data, even though the network between them can delay, lose, duplicate, or reorder messages, and either process can crash.

**Assumptions for this unit.** One machine has been chosen by hand to be in charge, and that choice never changes. Machines may crash and restart, but they do not lie (no Byzantine faults).

> [!question] Entry Prediction  
> The main server runs three commands in this order:
>
> 1. set apples to 10
> 2. add -3 to apples (three were sold)
> 3. set apples to 20 (someone recounted the shelf)
>
> A second server receives them in the order **1, 3, 2** and runs each one as it arrives. All three arrive. What is its apple count, and will it ever correct itself? Write down your answer and your reason.

> [!check]- Answer & Why  
> The main server has **20**. The second server has **17**: it runs 10, then 20, then 20 - 3.
>
> It will not correct itself. Every message arrived, so nothing is left to resend. The two copies received the **same commands** but ran them in a **different order**, and a deterministic state machine only promises equal results for the same order.

---

### Concrete-to-Abstract Model

#### Three new ideas

A **client** is a program that sends requests to a server. A **write** is a request that changes data. A **read** only looks.

| Idea | Meaning | In the shop |
| --- | --- | --- |
| **Leader** | The one replica that accepts writes and decides their order | Server L |
| **Follower** | A replica that copies the leader's changes and applies them in the same order. It takes no writes from clients | Server F |
| **Replication log** | The leader's ordered, append-only list of write commands, sent to followers. Each item is an **entry**, numbered 1, 2, 3, and so on. That number is its **index** | The three apple commands |
| **Follower log position** | The index of the last entry safely stored in the follower's log (0 if empty) | "I have everything up to 2" |

Why only one leader? If two machines both accepted writes, one might put "add -3" first while the other put "set 20" first. With one leader, there is one list and one order.

Sending the log's entries to followers is called **log shipping**. In the design here, the follower asks: "Send me everything after position $p$."

#### A trace with a lost message

(Diagram: log shipping when entry 2 is lost)

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Follower
    C->>L: write set apples 10
    C->>L: write add apples -3
    C->>L: write set apples 20
    F->>L: send entries after 0
    L->>F: entry 1
    L--xF: entry 2 is lost
    L->>F: entry 3
    Note over F: apply 1, ignore 3, position is 1
    F->>L: send entries after 1
    L->>F: entry 2
    L->>F: entry 3
    Note over F: apply 2 then 3, position is 3
```

The follower ignores entry 3 the first time because it is not the next one. Nothing is lost by ignoring it: the leader still has it, and the follower's next request will ask for it again.

#### The invariant

In the trace, the follower's log was `[]`, then `[1]`, then `[1, 2]`, then `[1, 2, 3]`. It was always a **prefix** of the leader's log, meaning the leader's first few entries, with no gaps, repeats, or swaps.

If the leader has $n$ entries and the follower is at position $p$:

$$
\text{follower log} = \text{leader log entries } 1 \text{ through } p, \qquad 0 \le p \le n
$$

and the follower's state is what you get by applying those $p$ entries, in order, to an empty state.

This gives two different promises:

- **Safety:** the follower's state is always a state the leader really had, possibly an older one. Reading from the follower can therefore give a stale read, but not an invented history.
- **Liveness:** if the leader stays available, the follower keeps asking, and messages and replies eventually get through while it is running, then each entry in the leader's log eventually reaches the follower.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: log shipping in code

Save this as `ship_log.py` and run `python3 ship_log.py`.

Two notes on the code. A list called `disk_log` **stands in for a file on disk**: we pretend each `append` is followed by `fsync`, so it survives a crash. `state` is ordinary memory, so a crash erases it.

```python
def apply(state, command):              # the deterministic state machine
    op, key, value = command            # split the command into its 3 parts
    if op == "set":
        state[key] = value
    elif op == "add":
        state[key] = state.get(key, 0) + value   # use 0 if key is missing
    elif op == "delete":
        state.pop(key, None)            # remove the key if it is there

def new_node():
    return {"disk_log": [], "state": {}}

def position(node):
    return len(node["disk_log"])        # number of stored entries

def leader_write(leader, command):
    leader["disk_log"].append(command)  # 1. store durably
    apply(leader["state"], command)     # 2. then change memory

def entries_after(leader, pos):
    batch = []
    for index in range(pos + 1, position(leader) + 1):   # pos+1 up to the end
        command = leader["disk_log"][index - 1]          # lists count from 0
        batch.append((index, command))                   # send index WITH command
    return batch

def receive(follower, index, command):
    if index != position(follower) + 1: # not the very next entry?
        return "ignored"
    follower["disk_log"].append(command)
    apply(follower["state"], command)
    return "applied"

def deliver(follower, message):
    index, command = message
    result = receive(follower, index, command)
    print("got entry", index, "->", result,
          "| position", position(follower), "| state", follower["state"])

leader = new_node()
follower = new_node()
leader_write(leader, ("set", "apples", 10))
leader_write(leader, ("add", "apples", -3))
leader_write(leader, ("set", "apples", 20))

# Round 1: entry 2 is lost, entry 3 arrives, entry 1 is duplicated.
batch = entries_after(leader, position(follower))
deliver(follower, batch[0])   # entry 1
deliver(follower, batch[2])   # entry 3
deliver(follower, batch[0])   # entry 1 again

# Round 2: the follower asks again from wherever it now is.
for message in entries_after(leader, position(follower)):
    deliver(follower, message)
```

Output:

```text
got entry 1 -> applied | position 1 | state {'apples': 10}
got entry 3 -> ignored | position 1 | state {'apples': 10}
got entry 1 -> ignored | position 1 | state {'apples': 10}
got entry 2 -> applied | position 2 | state {'apples': 7}
got entry 3 -> applied | position 3 | state {'apples': 20}
```

#### Why each rule is there

| Step | What it does | What breaks without it |
| --- | --- | --- |
| Send the index with each command | Lets the follower tell where an entry belongs | The follower cannot detect a gap or a repeat |
| Accept only `position + 1` | Rejects early entries and duplicates | Early entries leave gaps. A repeated "add" counts twice |
| Leader stores before sending | A shipped entry survives a leader crash | After power loss, the leader could reuse that index for a different command, and the follower would not notice |
| Compute position from the log | The position cannot disagree with the log | A separately saved number could be ahead of or behind the log |

Why does the invariant always hold? This is induction over the steps. It is true at the start, when the follower's log is empty. An ignored message changes nothing. An accepted message adds exactly the leader's next entry, so a prefix stays a prefix, one longer.

#### Faded step: resume after a restart

The follower process now crashes. Its memory is gone, but its disk log remains.

> [!question] Fill the three blanks, then predict the output  
> Add this to the **bottom** of your script. Predict both new output lines before running it.
>
> 
>
```python
def restart(follower):
    follower["state"] = {}                  # the crash erased memory
    for command in ______(1)______:
        apply(______(2)______, command)

restart(follower)
print("after restart | position", position(follower), "| state", follower["state"])

leader_write(leader, ("add", "apples", -5))
for message in entries_after(leader, ______(3)______):
    deliver(follower, message)
```

> [!check]- Answer & Why
>
> 1. `follower["disk_log"]`
> 2. `follower["state"]`
> 3. `position(follower)`
>
> 
>
```text
after restart | position 3 | state {'apples': 20}
got entry 4 -> applied | position 4 | state {'apples': 15}
```
>
> **Why replay into an empty state?** Each stored entry then takes effect exactly once. Replaying "add" commands on top of state that already included them would count them twice.
>
> **Why ask from `position(follower)`?** The disk log records what the follower already has, so it needs only what comes after. It does not have to download everything again.

Here is why the restart works wherever the crash happens while handling entry 4:

| Crash happens | Disk log after crash | What restart does |
| --- | --- | --- |
| Before entry 4 is stored | 1 to 3 | Replays 3 entries, then asks for 4 again |
| After storing, before applying | 1 to 4 | Replay applies entry 4 once |
| After applying | 1 to 4 | Memory is erased, so replay again applies entry 4 once |

#### Misconception 1: "Order does not matter if every entry arrives"

**This is false.** Your entry prediction is the counterexample: the same three commands gave 20 in one order and 17 in another. "Set" followed by "add" differs from "add" followed by "set".

A follower may **receive** entries in any order. It must **apply** them with the same effect as log order. Our code does this the simplest way, by ignoring early entries. Holding early entries aside until the gap is filled would also be correct.

**Boundary:** swapping two commands is harmless only when both orders provably give the same result, such as adding to apples and adding to pears in this program. Do not assume that without showing it.

#### Misconception 2: "We have replicas, so we don't need backups"

> [!question] Predict before reading on  
> Someone deletes the apple record by mistake. Add this below your restart code. What do the leader and follower hold afterward?
>
> 
>
```python
leader_write(leader, ("delete", "apples", None))   # a mistake
for message in entries_after(leader, position(follower)):
    deliver(follower, message)
print("leader:", leader["state"], "| follower:", follower["state"])
```

> [!check]- Answer & Why
>
> 
>
```text
got entry 5 -> applied | position 5 | state {}
leader: {} | follower: {}
```
>
> **Both lose the record.** To the replication rules, a mistaken delete is an ordinary valid entry. The follower's job is to copy it faithfully, and it does.

In this toy program you can still recover the old value, because the log keeps every entry. `[:4]` means "the first four entries":

```python
recovered = {}
for command in follower["disk_log"][:4]:
    apply(recovered, command)
print(recovered)          # {'apples': 15}
```

What saved you here is **retained history**, not the second copy's current data. Real systems often discard old log entries to save space, and a bug or an operator can destroy a log.

A **backup** is a copy of the data as it was at a past moment, stored apart, where later commands cannot change it. A replica follows the present. A backup preserves the past. You generally need both, and you should test that the backup can actually be restored.

---

### Exit Check (Production & Transfer)

Answer all three without scrolling up. Write full sentences before opening each key.

> [!question] 1. Explain the cause  
> A follower is at position 7. Messages arrive carrying entry 9, then entry 8, then entry 9 again. What happens to each? Why is it safe to throw away the first copy of entry 9?

> [!check]- Answer & Why
>
> - First 9: **ignored**, because the next index must be 8.
> - Entry 8: **applied**, and the position becomes 8.
> - Second 9: **applied**, and the position becomes 9.
>
> Ignoring the first copy keeps the follower's log a prefix of the leader's (safety). The entry is not gone, since the leader still has it. Even with no second copy in flight, the follower's next request "after 8" would fetch it (liveness, provided messages eventually get through).

> [!question] 2. Break a proposed design  
> A teammate changes the follower to keep its position as a separate number in its own file. It saves and fsyncs the new number **first**, then appends the entry to the log. It uses that number both to ask for entries and to decide what to accept.
>
> The leader's entries are: set 10, add -3, set 20, add -5, add 2. Give a crash that makes the follower permanently wrong. Then say whether reversing the two writes fixes it.

> [!check]- Answer & Why  
> **Number first:** the follower holds entries 1 to 3. It saves "4", then crashes before appending entry 4. After restart, its state is 20 and it asks for entries after 4. It accepts entry 5. Its count is 22, but the leader's is 17. Entry 4 is never requested again.
>
> **Log first:** it appends entry 4, then crashes before saving "4". After restart, replay gives 15, but the saved number says 3. It asks after 3, accepts entry 4 **again**, and applies "add -5" twice, giving 10.
>
> **Why:** two separate writes can be split by a crash, so either order leaves a moment when they disagree. The fix is to derive the position from the log itself. Storing both in one atomic transaction would also work.

> [!question] 3. Face a hostile reviewer in a new setting  
> A library runs a leader and two followers in three buildings. A manager says: "Three copies means we can cancel nightly backups." At 02:00 a faulty script marks every borrowed book as returned. Staff notice at 09:00.
>
> (a) What do the followers contain? (b) What do the copies still protect against? (c) What would you need to recover, and what makes recovery tricky?

> [!check]- Answer & Why  
> **(a)** Any follower that has received the script's entries has applied them, so it shows the same wrong records. A follower that is behind might not yet, but that is luck, and it will apply them when they arrive.
>
> **(b)** Losing a leader's machine, disk, or building. A follower still holds every entry it had already received. It does not protect against valid commands that do the wrong thing.
>
> **(c)** You need a backup taken before 02:00, a record of its log position, and the log entries from that position up to just before the first bad entry. Restore into a separate copy and replay up to that point.
>
> **The tricky part** is the real loans made between 02:00 and 09:00. Stopping the replay before the script leaves them out. Some may have been decided using wrong data, such as lending a book that was wrongly marked as returned. They must be reviewed and reapplied, not blindly replayed.

---

### Retention Anchors

**Core primitives**

- **Leader:** accepts writes and fixes their order.
- **Follower:** copies the leader's log and applies it.
- **Replication log:** numbered, ordered, append-only commands.
- **Follower log position:** index of the last entry durably stored.

**Causal edges**

- One leader → one order of writes.
- Same commands in the same order → same state.
- Accept only `position + 1` → no gaps or double application → the follower's log stays a prefix.
- Position derived from the durable log → restart replays, then resumes at the right place.
- Faithful copying → mistakes are copied too → replication does not replace backups.

**Boundary conditions: when this model holds**

- There is exactly one leader, and it never changes. Replacing a failed leader is not handled here.
- The leader stores an entry durably before sending it, and never rewrites an index. The follower checks only the index, so it trusts this completely.
- Commands are deterministic. If a write needs the current time or a random number, the leader chooses the value and logs the value, not the instruction to choose one.
- Each disk append is all or nothing. A real system must also detect and discard a half-written last entry.
- This unit does not settle when the leader may tell a client "OK". Storing on the leader alone does not show that any follower has the write.
