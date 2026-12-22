## What a Crash Erases

### Advance Organizer

**Refresher (ch00.it01):** *state* is the data a program remembers, such as variables and dictionaries, and a *handler* is a function that runs when a request arrives and reads or changes that state.

**The problem.** A shop's server replies "order saved." One second later it crashes. Is the order still there when it starts again? The answer depends on *where* the order was when the failure struck, and on *what kind* of failure it was.

**Where this fits.** Later units keep copies of data on several computers. Those designs rest on knowing what one computer still has after it fails.

Three ideas come first:

| Term | Plain meaning |
| --- | --- |
| **Process** | A program that is currently running. Its variables live in its private **memory** (fast, but not permanent). |
| **Durable storage** | A device that keeps data with the power off, such as a hard disk or solid-state drive. |
| **Crash vs. power loss** | A *process crash* stops one program abruptly. A *power loss* stops the whole machine. |

You will also meet the **operating system (OS)**, the software that runs your programs and controls the hardware, including storage.

---

> [!question] Entry Prediction  
> This server opens its file once, when it starts. A customer calls `place_order("A1", "tea")` and receives `"saved"`. Immediately afterwards, the process crashes. The machine stays on.
>
> 
>
```python
orders = {}
orders_file = open("orders.txt", "a")   # "a" = add to the end

def place_order(order_id, item):
    orders[order_id] = item
    orders_file.write(order_id + " " + item + "\n")
    return "saved"
```
>
> After a restart, where can order A1 be found: in `orders`, in `orders.txt`, both, or neither? Write down your answer and one reason.

> [!check]- Answer & Why  
> **Expect neither.**
>
> - `orders` lived in the memory of the process that died. The new process starts with `{}`.
> - `write` most likely placed this short line in a temporary holding area *inside that same process*. It died too.
>
> The customer was told "saved," but nothing made that true.

---

### Intuition to Formalism

#### Step 1: Follow one line of text

When your program writes to a file, the data usually moves through three places:

1. **The program's buffer.** A *buffer* is a holding area where data waits. `f.write` puts your text here, in the process's own memory.
2. **The OS cache.** `f.flush()` hands the buffer's contents to the OS, which keeps them in its own memory for now.
3. **Durable storage.** `os.fsync(...)` asks the OS to push that file's data to the storage device, and waits until the device reports that it is stored.

That third request is called **fsync** (short for "file synchronize").

```mermaid
flowchart TD
    subgraph P["Process memory: wiped by a process crash or power loss"]
        V["variables and dictionaries"]
        B["program's file buffer"]
    end
    subgraph O["OS memory: survives a process crash, wiped by power loss"]
        C["OS cache"]
    end
    subgraph D["Storage device: survives both"]
        S["durable storage"]
    end
    V -->|"f.write"| B
    B -->|"f.flush"| C
    C -->|"os.fsync"| S
```

#### Step 2: Worked example

Here is the handler again, with two lines added. Assume `orders.txt` already existed, safely stored, before the server started.

```python
import os

orders = {}
orders_file = open("orders.txt", "a")

def place_order(order_id, item):
    orders[order_id] = item
    orders_file.write(order_id + " " + item + "\n")   # line 1
    orders_file.flush()                               # line 2
    os.fsync(orders_file.fileno())                    # line 3
    return "saved"                                    # line 4
```

(`fileno()` gives the number the OS uses to identify this open file.)

Now stop the program after each line and ask what is **guaranteed** to be in the file later.

| Failure strikes just after | Where the line is known to be | Process crash | Power loss | Why |
| --- | --- | --- | --- | --- |
| line 1 (`write`) | program's buffer | Not guaranteed | Not guaranteed | The buffer dies with the process |
| line 2 (`flush`) | OS cache | **Guaranteed** | Not guaranteed | The OS outlives your process, but its memory needs power |
| line 3 (`fsync`) | durable storage | **Guaranteed** | **Guaranteed** | The line no longer depends on any memory staying alive |

Line 4 comes last for a reason. The server says "saved" only *after* the claim has become true.

**"Not guaranteed" does not mean "certainly gone."** The OS writes its cache to storage on its own schedule, so an un-fsynced line may survive a power loss. It may also vanish, or be only partly there. You cannot build a promise on it.

#### Step 3: Faded example

The first row is done for you. Complete the other two.

> [!question] Faded trace  
> A program runs these steps in order, then the **power fails**.
>
> 1. `f.write("A\n")`, `f.flush()`, `os.fsync(f.fileno())`
> 2. `f.write("B\n")`, `f.flush()`
> 3. `f.write("C\n")`
>
| Line | Furthest place it is known to have reached | Guaranteed after power loss? |
| --- | --- | --- |
| A | durable storage | Yes |
| B | ? | ? |
| C | ? | ? |
>
> Then: how would your last column change if this were a process crash?

> [!check]- Answer & Why
>
| Line | Furthest place | Power loss | Process crash |
| --- | --- | --- | --- |
| A | durable storage | Yes | Yes |
| B | OS cache | **No** | **Yes** |
| C | program's buffer | **No** | **No** |
>
> An fsync covers only what the OS had received for that file when you called it. It does not protect later writes. B was flushed, so it survives the death of the process but has no promise against losing power.

#### Step 4: Run it yourself

Save this as `crash_lab.py` in an empty folder. `os._exit(1)` ends the process immediately and skips the usual cleanup, so it stands in for a crash.

```python
import os
import sys

mode = sys.argv[1]              # "write", "flush", or "fsync"

f = open("notes.txt", "a")
f.write(mode + " was here\n")

if mode == "flush" or mode == "fsync":
    f.flush()                   # program's buffer -> OS
if mode == "fsync":
    os.fsync(f.fileno())        # OS -> storage device

os._exit(1)                     # die right now
```

> [!question] Predict, then run
>
> 
>
```plaintext
python3 crash_lab.py write
python3 crash_lab.py flush
python3 crash_lab.py fsync
cat notes.txt
```
>
> (On Windows, use `python` and `type notes.txt`.) Which lines will the file contain?

> [!check]- Answer & Why  
> When run on Linux with Python 3, the file contains:
>
> 
>
```plaintext
flush was here
fsync was here
```
>
> The `write` line was still in the dead process's buffer. The `flush` line had reached the OS, which kept running.
>
> **What this does not show:** the two surviving lines look identical, but only the `fsync` one was guaranteed against power loss. This script cannot test that difference, because the machine never loses power.

#### Step 5: The general rule

> **After a failure, you may rely only on data that had already reached a place that this failure does not wipe.**

- **Against a process crash:** the data must have reached the OS (`flush`).
- **Against a power loss:** the data must have been covered by a successful `fsync` (`flush` first, then `fsync`).

An OS crash also wipes the OS cache, so plan for it as you would for a power loss.

---

### First-Principles Mechanism & Misconceptions

#### Why are there holding areas at all?

Storage devices are much slower than memory. Collecting many small writes and sending them together saves a great deal of waiting. The price is that for a while, your data exists only in memory. `fsync` is how you choose to pay the waiting time in exchange for a guarantee.

A buffer can also empty itself early, for example when it fills up. So data you never flushed *might* survive a process crash. Again, that is luck and not a promise.

#### Misconception 1: "`write` returned, so the data is on disk"

**Predict:** `f.write("paid\n")` returns without any error. Is "paid" on the disk?

**Refute:** In the experiment above, `write` returned normally and the line never appeared in the file.

**Repair:** A returned `write` means "I accepted your data," not "I stored it permanently." Ask how far down the diagram the data has travelled.

#### Misconception 2: "A restarted process remembers what it was doing"

**Predict:** The process crashes while printing the label. After a restart, what is in `status`?

```python
status = {}

def ship(order_id):
    status["step"] = "charging card"
    charge_card(order_id)          # defined elsewhere
    status["step"] = "printing label"
    print_label(order_id)          # defined elsewhere
```

**Refute:** `status` is `{}`. A restart does not resume at the line where the crash happened. It runs the program from the top, with new memory. The new process does not even know that `ship` was called.

**Repair:** A restarted process knows only what its code and durable storage tell it. To know about earlier work, it must have saved that fact before the crash *and* read it back afterwards. Even then there can be gaps: if the crash hits after the card is charged but before "charged" is saved, the file cannot tell you that the charge happened.

#### Boundary conditions: when the guarantee breaks

| Situation | Why `fsync` is not enough |
| --- | --- |
| The disk is destroyed, stolen, or fails | The only copy is gone |
| The device lies about flushing | It reports "stored" while the data is still in its own temporary memory |
| `fsync` reports an error (Python raises `OSError`) | Nothing was promised, and simply calling it again may not repair it |
| The file is brand new | The folder's record of the file's name may also need its own fsync (true on Linux) |
| The system's `fsync` is weaker | On macOS, it does not force the drive to empty its own cache; a stronger request, `F_FULLFSYNC`, exists for that |

---

### Contrasting Cases

Each case records a high score, then fails.

| Case | What the code does | Survives process crash? | Survives power loss? | Deciding feature |
| --- | --- | --- | --- | --- |
| **A** | `scores["ana"] = 90` | No | No | Never left process memory |
| **B** | `write`, then `close` | Yes | Not guaranteed | `close` hands the buffer to the OS |
| **C** | `write`, `flush`, `fsync` | Yes | Yes | Reached durable storage |
| **D** | `write`, `fsync`, no `flush` | Not guaranteed | Not guaranteed | `fsync` ran while the data was still in the program's buffer |

**Non-example:** B *looks* like saving to disk, because closing a file feels final. But `close` is not `fsync`.

**Compare C and D:** both call `fsync`. Only C first moved the data to where `fsync` could act on it.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any answer.

> [!question] 1. Mechanism recall  
> Name the three places a written line passes through, the call that moves it at each step, and which failures wipe each place.

> [!check]- Answer & Why
>
> 1. `f.write` puts it in the **program's buffer**, wiped by a process crash or a power loss.
> 2. `f.flush` moves it to the **OS cache**, which survives a process crash but not a power loss.
> 3. `os.fsync` moves it to **durable storage**, which survives both, if the disk is intact and honest.
>
> The reason is ownership of memory: the buffer belongs to your process, and the cache belongs to the OS.

> [!question] 2. Discrimination  
> A booking server runs: `write`, `flush`, **reply "booked"**, `fsync`. Each of these failures strikes after the reply but before the `fsync`. In which is the booking guaranteed to survive?
>
> (a) The process crashes. (b) The power fails.

> [!check]- Answer & Why  
> **(a) only.** The data had reached the OS, which keeps running after a process crash. In (b) the OS cache is wiped, and the customer may hold a confirmation for a booking that no longer exists. The repair is to call `fsync` *before* replying.

> [!question] 3. Novel transfer  
> A fitness tracker saves each workout with `write`, `flush`, `fsync`, then shows a checkmark. The battery dies right after the checkmark. The workout is missing after recharging. The file already existed, and `fsync` reported no error. Give one explanation consistent with this unit, and one explanation that this evidence rules out if the hardware is honest and intact.

> [!check]- Answer & Why  
> **Consistent:** the storage hardware reported "stored" while the data was still in its own temporary memory, or the storage was damaged. A system whose `fsync` does not empty the drive's cache would also fit.
>
> **Ruled out:** "the line was still in the OS cache." With honest hardware and a full-strength `fsync` that succeeded before the checkmark, the data had to be in durable storage.

> [!question] 4. Spiral link: state and handlers
>
> 
>
```python
state = {"visits": 0}

def handle_visit():
    state["visits"] = state["visits"] + 1
    return state["visits"]
```
>
> (a) The handler has returned 5, and the process then restarts. What does the next call return?  
> (b) Describe the changes needed so that every visit already reported survives a power loss. Assume `visits.txt` already exists and the disk is sound.

> [!check]- Answer & Why  
> **(a) It returns 1.** The dictionary is rebuilt from the code, starting at 0.
>
> **(b)** Two changes are needed, one for saving and one for reading back.
>
> 
>
```python
import os

state = {"visits": open("visits.txt").read().count("\n")}   # read back at startup
visits_file = open("visits.txt", "a")

def handle_visit():
    visits_file.write("visit\n")
    visits_file.flush()
    os.fsync(visits_file.fileno())      # durable before anyone is told
    state["visits"] = state["visits"] + 1
    return state["visits"]
```
>
> Saving alone is not enough, because nothing loads a file into your variables automatically. After a crash, the count may include a visit that was saved but never reported. That still satisfies the requirement, which was to keep every *reported* visit.

---

### Retention Anchors

**Primitives**

- **Process:** a running program with its own memory.
- **Durable storage:** keeps data without power.
- **fsync:** asks for a file's data to be put on durable storage, and waits for the answer.

**Causal edges**

- `write` → program's buffer
- `flush` → OS cache → safe against a **process crash**
- `fsync` (after `flush`) → durable storage → safe against a **power loss**
- Reply only *after* the data is as safe as your reply claims.
- Restart → code runs from the top → only durable data can be read back.

**Refuted**

- ~~`write` returned, so it is on disk.~~
- ~~A restarted process remembers what it was doing.~~
- ~~`close` is the same as `fsync`.~~

**Limits:** the guarantee assumes a successful `fsync`, an intact disk, honest hardware, and a file whose name is itself durably recorded.
