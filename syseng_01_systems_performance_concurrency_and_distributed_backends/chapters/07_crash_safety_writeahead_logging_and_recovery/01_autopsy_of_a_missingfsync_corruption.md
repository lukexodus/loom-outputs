## Autopsy of a Missing-fsync Corruption

A wallet service accepts a top-up, saves it to a file and replies `OK`. Two seconds later the machine loses power. After reboot the customer still has the `OK` receipt, but the file has no record of the top-up.

The team files this as "file corruption". By the end of this unit you will be able to name it more precisely and predict when it happens. The title names a missing step, which the next unit teaches. This unit shows why a step is missing at all.

### Advance Organizer

**Where this fits.** So far you have diagnosed backends that are slow, bloated or stuck. This chapter turns to backends that **forget**. A service can be fast, race-free and memory-stable, and still lose data it promised to keep.

**What you already have:**

- **Trace autopsy (ch01.it01):** you separate the symptom (what was seen) from the root cause (the mechanism that produced it).
- **I/O waits (ch02.it07):** the **page cache** is the kernel's in-memory copy of file data, which lets many file operations finish without waiting for the device.

**Three words used throughout:**

- **Acknowledge:** the server tells the client "done", here by sending `OK`.
- **Volatile:** contents vanish when power is lost. RAM is volatile.
- **Stable storage:** the part of a storage device that keeps its contents without power.

> [!question] Entry Prediction  
> The server calls `write()` to append a 16-byte line to a file. `write()` returns `16`, and the server sends `OK`. Ten milliseconds later, one of two things happens:
>
> - **A.** The server process is killed with `kill -9`. The machine stays on.
> - **B.** The power cord is pulled.
>
> In each case, after restarting, is the line in the file? Commit to "yes", "no" or "cannot be sure" for both.

> [!check]- Answer & Why  
> **A: yes.** `write()` handed the bytes to the kernel, and the kernel is still running after your process dies.
>
> **B: cannot be sure, and very likely no.** The bytes may still have been only in RAM. Nothing in a successful `write()` says they reached stable storage.
>
> If you answered the same for A and B, this unit is aimed at exactly that gap.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: the concrete incident

Here is the handler. `write_all` is a helper that loops until every byte has been accepted, so partial writes are already handled.

```c
int handle_topup(int file_fd, int client_fd, const char *line, size_t len) {
    if (write_all(file_fd, line, len) < 0)
        return -1;
    return write_all(client_fd, "OK\n", 3);
}
```

A syscall trace (`strace -tt -T`) from just before the outage shows:

```text
14:02:11.000120 write(7, "top-up 001 +500\n", 16) = 16 <0.000006>
14:02:11.000151 write(9, "OK\n", 3)              = 3  <0.000011>
```

Nothing failed. The file write returned all 16 bytes, and then the reply went out.

Notice the duration of the first call: 6 microseconds. On your latency ladder, that is in the range of copying memory and is faster than a round trip to most storage devices. This is a hint rather than a proof, but it points to the right layer.

#### Stage 2: the picture

A byte on its way to a file can be in several places.

```mermaid
flowchart LR
  subgraph RAM["RAM: emptied by power loss"]
    subgraph PROC["Server process: dies in a process crash"]
      U["User-space buffer"]
    end
    subgraph KERN["Kernel: outlives the process"]
      P["Page cache"]
    end
  end
  subgraph DEV["Storage device"]
    C["Drive cache, often volatile"]
    S["Stable storage"]
  end
  U -->|"write()"| P
  P -->|"writeback, later"| C
  C -->|"drive decides when"| S
```

`write()` moves bytes **one hop**, from your process into the page cache. A cached page that has changed but has not yet been copied to the device is called **dirty**. The kernel copies dirty pages out later, on its own schedule. That copying is called **writeback**.

The incident, in time order:

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server process
  participant K as Page cache
  participant D as Stable storage
  C->>S: top-up 001 +500
  S->>K: write 16 bytes
  K-->>S: returns 16
  S-->>C: OK
  Note over C,D: Power cut before writeback
  Note over K: Contents gone
  Note over D: Never received the 16 bytes
```

#### Stage 3: the rule

Two kinds of crash destroy different places.

| Where the only copy is | Process crash | Power loss |
| --- | --- | --- |
| User-space buffer | **Lost** | **Lost** |
| Page cache | Survives | **Lost** |
| Volatile drive cache | Survives | **Not safe** |
| Stable storage | Survives | Survives |

- A **process crash** ends your program while the kernel keeps running: a segfault, `kill -9`, or an OOM kill.
- A **power loss** takes the whole machine's memory with it. For this unit, a kernel panic or hard reset belongs in the same group, because the page cache cannot be relied on afterwards.

> **The survival rule:** a byte survives a crash only if at least one copy of it is in a place that the crash does not destroy.

An **acknowledged but lost write** is data that the server reported as done and that is missing after the crash. That is the precise name for the wallet incident.

### First-Principles Mechanism & Misconceptions

#### Why the kernel behaves this way

Copying 16 bytes into RAM is far cheaper than sending them to a device. By returning as soon as the page cache has the data, the kernel lets your program continue at memory speed. It can also combine many small changes to one page into a single device write.

The price is a window of time in which the newest data exists only in volatile memory. This is the **volatile page cache** problem. It is normal, intended behaviour, not a kernel bug.

On default Linux settings, dirty data is usually written back within some tens of seconds, and sooner under memory pressure. These are tunable habits, not a promise to your program.

#### Worked example: which bytes survive?

Each line in the file is exactly 16 bytes. Line 1 (bytes 0–15) was saved long ago and is on stable storage. The file itself was also created long ago.

*Model simplification:* each line is either fully present or fully absent. Real crashes can be messier, which later units handle.

| Step | Event | Newest state |
| --- | --- | --- |
| t1 | `write()` line 2 returns | bytes 16–31 in page cache |
| t2 | `OK` sent for line 2 | client believes line 2 is saved |
| t3 | writeback runs; assume the drive makes it stable | bytes 16–31 also on stable storage |
| t4 | `write()` line 3 returns | bytes 32–47 in page cache only |
| t5 | `OK` sent for line 3 | client believes line 3 is saved |
| t6 | **crash** | depends on the kind |

Work through it with three questions.

1. **Where are the copies at t6?** Bytes 0–31 are on stable storage (and may also be cached). Bytes 32–47 are only in the page cache.
2. **What does this crash destroy?** A process crash destroys only process memory. A power loss destroys all the volatile places.
3. **What is left?**
   - Process crash: **bytes 0–47**. The restarted server reads all three lines.
   - Power loss: **bytes 0–31**. Line 3 is an acknowledged but lost write.

Lines 2 and 3 were handled by identical code. Line 2 survived the power cut only because writeback happened to run first.

#### Faded example: your turn

This server uses C's `stdio`, which keeps its own buffer inside your process. Line A (bytes 0–15) is already on stable storage.

| Step | Event |
| --- | --- |
| e1 | `fprintf` line B (bytes 16–31) into the `stdio` buffer |
| e2 | `fflush` calls `write()`, which succeeds |
| e3 | `fprintf` line C (bytes 32–47) into the `stdio` buffer |
| e4 | `OK` sent for both B and C |
| e5 | **crash**, with no writeback since e2 and no further flush |

> [!question] Fill in the blanks  
> Step 1 is done for you: A is on stable storage, B is in the page cache, and C is in the user-space buffer.
>
> 2. A process crash destroys: ____. A power loss destroys: ____.
> 3. Surviving bytes after a process crash: ____. After a power loss: ____.

> [!check]- Answer & Why  
> 2. A process crash destroys **process memory**, including the `stdio` buffer. A power loss destroys **process memory and the page cache**.  
> 3. Process crash: **bytes 0–31**. Power loss: **bytes 0–15**.
>
> Line C is lost even in the milder crash, because it never left your process. `fflush` moves bytes from your buffer to the kernel, which is one hop and no further.

#### Misconception: "`write()` succeeded, so the data is on disk"

> [!question] Predict  
> A teammate says: "We check the return value of `write()`, handle partial writes and then `close()` the file. After that the data is on disk." What happens if power fails right after `close()` returns?

> [!check]- Answer & Why  
> **Refute:** the data can still be lost. A successful `write()` means the kernel accepted the bytes. The Linux manual pages for `write` and `close` both warn that success does not guarantee the data has reached disk. Closing a descriptor does not wait for writeback.
>
> **Repair:** read the return value as "the kernel has these bytes now". That covers a crash of your process. It does not cover a crash of the machine.
>
> Checking return values and handling partial writes are still necessary. They answer a different question: did the kernel accept all the bytes?

**You can watch the gap.** On a disk-backed filesystem on Linux, run:

```bash
dd if=/dev/zero of=testfile bs=1M count=100
grep -E '^(Dirty|Writeback):' /proc/meminfo
```

`dd` reports success, yet `Dirty` or `Writeback` will often show much of that data still on its way to the device. Exact numbers vary with timing and settings.

#### Boundary conditions

- **"Not guaranteed" differs from "definitely lost".** After a power cut, dirty data may be present because writeback got there first. Your program cannot assume it.
- **Do not assume a neat prefix.** The kernel does not promise to write pages back in the order you wrote them.
- **Leaving the page cache is not the finish line.** A drive with a volatile cache can hold the data in its own memory for a while.
- **TCP does not help here.** A delivered `OK` shows that the reply reached the client. It says nothing about where the server's file data is.

### Contrasting Cases

The same top-up in five situations:

| Case | What happens | `OK` sent? | Line after restart | Acknowledged but lost? |
| --- | --- | --- | --- | --- |
| 1 | `write()`, `OK`, then segfault | Yes | Present | No |
| 2 | `write()`, `OK`, power cut 10 ms later | Yes | Not guaranteed, likely gone | Yes, if gone |
| 3 | `write()`, `OK`, power cut 10 min later on an otherwise healthy default setup | Yes | Very likely present | No, but no `write()` promise protected it |
| 4 | `fprintf` without flush, `OK`, then `kill -9` | Yes | Gone | Yes |
| 5 (non-example) | Crash before `write()` and before `OK` | No | Gone | **No** |

Case 5 loses data but breaks no promise. The client never heard "done", so it knows the outcome is unconfirmed.

Cases 2 and 3 run the same code. Only the timing differs, which is why this bug can stay hidden for months.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why data accepted by `write()` survives a process crash but may not survive a power loss.

> [!check]- Answer & Why  
> After `write()` returns, the bytes are in the page cache, which belongs to the kernel. A process crash leaves the kernel and its cache running, so later reads see the data and writeback can still happen. A power loss erases RAM, including dirty pages that were never made stable.

> [!question] 2. Discrimination  
> Which of these leave you with an acknowledged but lost write, or a real risk of one?
>
> - (a) `write()`, `OK`, then the process is OOM-killed.
> - (b) `write()`, `OK`, then a kernel panic one second later.
> - (c) `write()`, then a power cut before `OK` is sent.
> - (d) Line still in a user-space buffer, `OK`, then segfault.

> [!check]- Answer & Why  
> **(b) is a real risk, and (d) is a certain loss.**
>
> - (a) is safe: an OOM kill is a process crash, and the page cache remains.
> - (b) takes down the kernel that holds the dirty page.
> - (c) may lose data, but nothing was acknowledged.
> - (d) never reached the kernel, so even a process crash erases it.

> [!question] 3. Novel transfer  
> A sensor gateway replies "stored" after each successful `write()`. The team ran `kill -9` on it 1,000 times under load and lost no acknowledged readings. They declare it safe against power cuts. What did the test show, and what did it miss?

> [!check]- Answer & Why  
> It showed that acknowledged readings survive **process crashes** in the situations tested. It says nothing about power loss, because `kill -9` never erases the page cache. All 1,000 runs exercised the same surviving layer, so repeating them adds no evidence about the other failure.

> [!question] 4. Transfer to replicas  
> Three replicas each reply "accepted" right after `write()`. The system reports success once two of the three reply. All three share one power supply, which fails a moment later. Does majority overlap save the data?

> [!check]- Answer & Why  
> **Not necessarily.** Majority overlap ensures that any two majorities share a member. It helps only if that member still **remembers** the data. Here every copy may have been in a page cache, and one event can erase all of them. Separate machines protect against independent failures; a shared power failure is not independent.

> [!question] 5. Spiral link  
> Apply your autopsy habit from ch01.it01 and your I/O layers from ch02.it07 to the wallet incident. State the symptom, the root cause, and why the 6-microsecond `write()` fits.

> [!check]- Answer & Why
>
> - **Symptom:** a top-up with an `OK` receipt is missing after reboot.
> - **Root cause:** the server acknowledged on the strength of `write()` returning, while the only copy could still be in volatile memory.
> - **Timing:** 6 microseconds fits a copy into the page cache. The device work had been postponed, which made the call fast and left the window open.

### Retention Anchors

**Primitives**

- **Process crash:** your program dies; the kernel and page cache carry on.
- **Power loss:** volatile memory is erased, including the page cache.
- **Volatile page cache:** accepted file data can wait in RAM before reaching the device.
- **Acknowledged but lost write:** the server said "done", and the data is gone.

**Causal edges**

- `write()` succeeds → the kernel has the bytes → they can outlive your process.
- Writeback still pending → power fails → the bytes can disappear.
- `OK` sent during that window → a broken promise becomes possible.

**Refuted beliefs**

- "`write()` succeeded, so it is on disk." It may be only in the page cache.
- "`close()` or `fflush` finishes the job." Neither guarantees stable storage.
- "It passed `kill -9`, so it survives power cuts." That test never erases the page cache.

**Next:** the durability path, which is how a program waits until its bytes have actually reached stable storage.
