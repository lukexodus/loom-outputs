## Tracing I/O from System Call to Device

### Advance Organizer

**Where you are.** This is Chapter 8, Block Storage and Filesystem Structures. You know which blocks one file operation can change. Now you will watch those blocks being sent to the device.

**Prerequisite refreshers.**

- *First Kernel Traces:* a trace is a timestamped log of events, and `strace` logs the system calls a program makes.
- *What One File Operation Writes:* one file operation can change data blocks and also **metadata** (the filesystem's own records, such as inodes and bitmaps).

**Problem solved.** A program says it wrote some bytes. Which device operations carried them, and when? You will answer this by lining up two traces.

**Words to learn first**

| Term | Plain meaning |
| --- | --- |
| Block layer | Kernel code between the filesystem and the device driver that handles "write these sectors" |
| Sector | The unit block traces count in, always **512 bytes** in Linux traces |
| Piece (kernel name: *bio*) | One submission to the block layer, covering consecutive sectors |
| Request | What the block layer sends to the device, made of one or more pieces |
| Writeback worker (`kworker`) | A kernel thread that sends dirty page-cache pages to the device later |

The traces in this unit are **constructed for teaching and simplified**. Real output has more lines, and your numbers will differ. Assume 4 KiB filesystem blocks and a filesystem that starts at sector 0 of the device unless stated otherwise.

---

> [!question] Entry Prediction  
> A program overwrites the first 12 KiB of an existing file with three `write()` calls of 4096 bytes each, then exits.
>
> Commit to answers before reading on:
>
> 1. How many device write requests will carry the data: exactly 3, fewer, or more?
> 2. Will they be sent before `write()` returns?
> 3. Will the trace show them under the program's PID?

> [!check]- Answer & Why
>
> 1. **The number of `write()` calls does not decide it.** If the three blocks are neighbors on disk, one 24-sector request is a common result. If they are scattered, there may be several.
> 2. **Usually not.** A normal `write()` copies bytes into the page cache, marks the pages dirty and returns.
> 3. **Usually not.** A writeback worker typically sends them later, so its name appears instead.

---

### Concrete-to-Abstract Model

#### A grounded case: one tiny write

A program changes 100 bytes at the start of an existing file, `note.txt`.

```text
time(s)     task(PID)         event
 0.000000   note(700)         openat(AT_FDCWD, "note.txt", O_WRONLY) = 3
 0.000030   note(700)         pwrite64(3, "meet at noon\n"..., 100, 0) = 100
 0.000050   note(700)         close(3) = 0
             ... the program exits; about 30 s pass ...
30.050000   kworker/u8:1(97)  Q  W  24000 + 8
30.050012   kworker/u8:1(97)  D  W  24000 + 8
30.050480   swapper(0)        C  W  24000 + 8
```

`pwrite` is `write` with the file position given as the last argument (here `0`). `strace` shows it as `pwrite64`.

#### View 1: the file I/O system-call trace

The top three lines are a **file I/O system-call trace**: the file-related calls a program made, with their arguments and results.

It tells you:

- which file each descriptor refers to (`openat` returned `3` for `note.txt`),
- how many bytes were accepted (`= 100`),
- the file position, when the call states it.

It does **not** tell you which sectors were used or when the device was contacted.

#### View 2: the block-layer trace

The last three lines are a **block-layer trace**: a log of what happened to pieces and requests inside the block layer. The tool pair `blktrace` and `blkparse` prints lines like this:

```text
  8,0  1  42  30.050012000  97  D  W  24000 + 8  [kworker/u8:1]
```

From left to right: device number, CPU, sequence number, time, PID, **action**, **W** for write, **start sector + sector count**, task name.

| Action | Meaning |
| --- | --- |
| `Q` | A piece entered the block layer |
| `M` | A piece was joined to the **end** of a waiting request (back merge) |
| `F` | A piece was joined to the **front** of a waiting request (front merge) |
| `D` | A request was issued to the device driver |
| `C` | The device reported the request complete |

So `24000 + 8` means 8 sectors starting at sector 24000, which is $8 \times 512 = 4096$ bytes.

The `C` line shows `swapper(0)`, the idle task. A completion arrives by asynchronous interrupt and is logged against whatever happened to be running on that CPU.

#### Connecting the two views

The 100-byte write produced a **4096-byte** request, because writeback sends whole filesystem blocks here. To prove the request belongs to `note.txt`, you need to know where the file lives on disk. The command `filefrag -v note.txt` lists this. Suppose it reports that file block 0 is at disk block 3000:

$$
\text{sector} = 3000 \times 8 = 24000
$$

The sector numbers match.

#### The structure

```mermaid
flowchart TD
    subgraph S["Seen in the system-call trace"]
        A["Program calls write()"] --> R["write() returns a byte count"]
    end
    A -->|"copies bytes"| P["Page cache: pages marked dirty"]
    P -.->|"later: writeback"| Q
    subgraph B["Seen in the block trace"]
        Q["Q: piece enters block layer"] --> D["D: request issued to device"]
        Q --> M["M or F: neighboring pieces merge"]
        M --> D
        D --> C["C: device reports completion"]
    end
```

#### The general rule

For a normal write through the page cache, a request can carry a `write()` call's bytes only if **both** are true:

1. Its sector range covers sectors that hold those file bytes.
2. It was issued after that `write()` began.

Call counts, byte counts and PIDs **do not** have to match. These two conditions are necessary but not always enough: a later write to the same place may have replaced the bytes before they were sent.

#### The matching procedure

1. Use `openat` to turn each file descriptor into a file name.
2. Turn the offset into a file block number: offset divided by 4096, discarding the remainder. A long write may cover several blocks.
3. Use `filefrag -v` to turn file blocks into disk blocks.
4. Convert to sectors: $\text{sector} = \text{disk block} \times 8$.
5. Find `D` lines whose ranges cover those sectors, then the `C` lines for them.

#### Request merging and reordering

**Request merging** combines work on neighboring sectors. **Reordering** means requests are issued or completed in an order different from the order of the `write()` calls.

| What you observe | Common cause |
| --- | --- |
| Many writes, one request | Neighboring data was gathered or merged |
| Two writes to one place, one request | The second replaced the first in memory before writeback |
| One write, many requests | Its blocks are scattered, or it exceeds the maximum request size |
| A request with no matching write | Filesystem metadata, or another program's activity |

Merging can happen in two places. The filesystem may gather neighboring dirty pages into **one large piece**, so you see a single big `Q` and no `M`. The block layer may also join **separate pieces**, which shows up as `M` or `F`.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: three writes, one data request

Two existing files are overwritten. `filefrag` reports:

- `a.log`: file blocks 0 and 1 are at disk blocks 9000 and 9001.
- `b.log`: file block 0 is at disk block 9002.

```text
time(s)     task(PID)         event
 0.000005   app(812)          openat(AT_FDCWD, "a.log", O_WRONLY) = 3
 0.000012   app(812)          openat(AT_FDCWD, "b.log", O_WRONLY) = 4
 0.000020   app(812)          pwrite64(3, "A"..., 4096, 0)    = 4096    [W1]
 0.000034   app(812)          pwrite64(3, "B"..., 4096, 4096) = 4096    [W2]
 0.000047   app(812)          pwrite64(4, "Z"..., 4096, 0)    = 4096    [W3]
30.100210   kworker/u8:1(97)  Q  W  72000 + 16
30.100221   kworker/u8:1(97)  Q  W  72016 + 8
30.100224   kworker/u8:1(97)  M  W  72016 + 8
30.100240   kworker/u8:1(97)  D  W  72000 + 24
30.100251   kworker/u8:1(97)  Q  W  8200 + 8
30.100260   kworker/u8:1(97)  D  W  8200 + 8
30.100900   swapper(0)        C  W  72000 + 24
30.101100   swapper(0)        C  W  8200 + 8
```

**Step 1: compute where each write lives.** We do this first because sectors are the only link between the two traces.

| Write | File, file block | Disk block | Sectors |
| --- | --- | --- | --- |
| W1 | `a.log`, 0 | 9000 | 72000–72007 |
| W2 | `a.log`, 1 | 9001 | 72008–72015 |
| W3 | `b.log`, 0 | 9002 | 72016–72023 |

**Step 2: explain the first `Q`.** `72000 + 16` covers W1 and W2. The filesystem gathered two neighboring pages of one file into one piece.

**Step 3: explain the `Q` then `M`.** `72016 + 8` is W3. It starts exactly where the first piece ends ($72000 + 16 = 72016$), so the block layer joined it at the back.

**Step 4: follow the request.** `D 72000 + 24` carries all three writes. Merging is why its size matches no single `write()`.

**Step 5: handle the leftover.** Sectors 8200–8207 belong to neither file's data. Do not force a match. This is probably a metadata update, although the trace line alone does not prove which structure it is.

**Step 6: read the timeline.** Subtract timestamps, as in *Reading a Timeline from a Trace*:

- W1 call to `D`: $30.100240 - 0.000020 = 30.100220$ s, almost all of it waiting in the page cache.
- `D` to `C` for the data: $30.100900 - 30.100240 = 660$ µs, the time the device took to report completion.

The delay of about 30 s reflects a common Linux default for how old dirty data may grow before writeback. Settings and memory pressure can change it.

#### Faded example: your turn

An existing file `data.bin` is overwritten. `filefrag` reports that file blocks 0, 1 and 2 are at disk blocks **5000, 5001 and 6200**.

```text
time(s)     task(PID)         event
 0.000010   app(900)          pwrite64(3, "C"..., 4096, 8192) = 4096   [W1]
 0.000022   app(900)          pwrite64(3, "A"..., 4096, 0)    = 4096   [W2]
 0.000031   app(900)          pwrite64(3, "c"..., 4096, 8192) = 4096   [W3]
 0.000043   app(900)          pwrite64(3, "B"..., 4096, 4096) = 4096   [W4]
30.204100   kworker/u8:1(97)  Q  W  40000 + 16
30.204109   kworker/u8:1(97)  Q  W  49600 + 8
30.204115   kworker/u8:1(97)  D  W  40000 + 16
30.204118   kworker/u8:1(97)  D  W  49600 + 8
30.204560   swapper(0)        C  W  49600 + 8
30.204900   swapper(0)        C  W  40000 + 16
```

> [!question] Fill the blanks  
> The first row is done for you.
>
| Write | Start sector | Carried by request |
| --- | --- | --- |
| W1 (`C`) | $6200 \times 8 = 49600$ | none: replaced by W3 before writeback |
| W2 (`A`) | ____ | ____ |
| W3 (`c`) | ____ | ____ |
| W4 (`B`) | ____ | ____ |
>
> Then answer: how does the issue order differ from the call order, and which request completed first?

> [!check]- Answer & Why
>
| Write | Start sector | Carried by request |
| --- | --- | --- |
| W2 (`A`) | 40000 | `40000 + 16` |
| W3 (`c`) | 49600 | `49600 + 8` |
| W4 (`B`) | 40008 | `40000 + 16` |
>
> - **Four calls, two requests.** W2 and W4 are neighbors on disk, so they travel together. Disk block 6200 is far away, so it needs its own request.
> - **W1 never reaches the device.** W1 and W3 changed the same cached page. When writeback ran, the page held only `c`.
> - **Issue order:** A and B were issued before `c`, although `c`'s position was written first (W1) and W4 came last. Here writeback walked the file by offset, not by call history.
> - **Completion order:** `49600 + 8` finished first (442 µs after its `D`), then `40000 + 16` (785 µs), although it was issued second. A device need not finish requests in issue order.

#### Misconception repair

**Wrong idea 1: "Each `write()` becomes exactly one device request."**

The traces disprove it:

- Three calls became one data request (worked example).
- Four calls became two, and one version of a block was never sent (faded example).
- One 100-byte call became a 4096-byte request (`note.txt`).

A `write()` is a request to **change file contents**. A block request is an order to **transfer sectors**. The page cache sits between them and breaks any one-to-one link.

**Wrong idea 2: "A `C` line means the data would survive a power cut."**

`C` means the device reported the request complete. The data may still be only in the device's volatile write cache, which loses its contents without power. A block trace shows requests and completions, **not what would survive a crash**.

#### When this model changes

| Condition | What changes |
| --- | --- |
| File opened with `O_DIRECT` (bypass the page cache) | Requests are normally issued during the call. Delayed writeback and in-cache replacement do not apply |
| Writeback starts early (memory pressure, the `sync` command) | The gap between `write()` and `D` shrinks |
| Filesystem is on a partition | Add the partition's start sector to your computed sector |
| Extra storage layers (RAID, encryption, volume manager) | Sector numbers are translated again |
| New file, or a filesystem that writes changes to new blocks | Look up block locations **after** writeback |
| `strace` and `blktrace` run separately | Their timestamps use different starting points, so do not subtract one from the other |

#### Optional experiment: record both views on one clock

Use a Linux test machine with root access, `trace-cmd`, and a disk-backed filesystem such as ext4 (not the in-memory `tmpfs`). Save this as `app.c`:

```c
#include <fcntl.h>
#include <string.h>
#include <unistd.h>

int main(void) {
    char buf[4096];
    memset(buf, 'A', sizeof buf);
    int a = open("a.log", O_WRONLY);
    int b = open("b.log", O_WRONLY);
    if (a < 0 || b < 0) return 1;
    if (pwrite(a, buf, 4096, 0) != 4096) return 1;
    if (pwrite(a, buf, 4096, 4096) != 4096) return 1;
    if (pwrite(b, buf, 4096, 0) != 4096) return 1;
    close(a);
    close(b);
    return 0;
}
```

```bash
gcc -Wall -Wextra app.c -o app
dd if=/dev/zero of=a.log bs=4096 count=2
dd if=/dev/zero of=b.log bs=4096 count=1
sync
sudo trace-cmd record -e block -e syscalls:sys_enter_pwrite64 sh -c './app; sleep 40'
trace-cmd report
filefrag -v a.log b.log
```

In this output, `block_bio_queue` is `Q`, `block_bio_backmerge` is `M`, `block_bio_frontmerge` is `F`, `block_rq_issue` is `D` and `block_rq_complete` is `C`. Your two files may not be neighbors on disk, in which case you should expect no merge between them.

---

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] 1. Explain the cause  
> A `write()` returns within microseconds. The matching `D` line appears 30 s later under a different PID. Explain the chain of events.

> [!check]- Answer & Why  
> The call copied the bytes into the page cache, marked the pages dirty and returned. No device transfer was needed for it to return. Later, a writeback worker found the dirty data and submitted it to the block layer, so the worker's PID appears. The delay is time spent waiting in memory, not time the device spent working.

> [!question] 2. Match a new trace  
> `filefrag` reports:
>
> - `db.bin`: file blocks 0–3 are at disk blocks 2000, 2001, 2600, 2601.
> - `idx.bin`: file block 0 is at disk block 1999.
>
> 
>
```text
time(s)     event
 0.000010   pwrite64(3</db.bin>,  ..., 16384, 0)  = 16384   [W1]
 0.000030   pwrite64(4</idx.bin>, ..., 200, 0)    = 200     [W2]
 0.000044   pwrite64(3</db.bin>,  ..., 50, 4096)  = 50      [W3]
30.300000   Q  W  16000 + 16
30.300006   Q  W  20800 + 16
30.300015   Q  W  15992 + 8
30.300018   F  W  15992 + 8
30.300030   D  W  15992 + 24
30.300034   D  W  20800 + 16
30.300400   C  W  20800 + 16
30.300750   C  W  15992 + 24
```
>
> (The name after `3<` shows which file the descriptor refers to.)
>
> Produce a table mapping each write to its request or requests. Explain the `F` line, and give the `D`-to-`C` time of each request.

> [!check]- Answer & Why
>
| Write | Sectors holding its bytes' blocks | Request(s) |
| --- | --- | --- |
| W1 | 16000–16015 and 20800–20815 | **both** `15992 + 24` and `20800 + 16` |
| W2 | 15992–15999 | `15992 + 24` |
| W3 | 16008–16015 | `15992 + 24` |
>
> - **W1 is split** because its file blocks are not all neighbors on disk.
> - **W3 adds no request.** It changed part of a page that W1 had already dirtied, so one transfer carries the combined contents.
> - **`F`:** the piece `15992 + 8` ends where the waiting request begins ($15992 + 8 = 16000$), so it joined at the front.
> - **Times:** `15992 + 24` took 720 µs and `20800 + 16` took 366 µs.

> [!question] 3. Transfer to a new limit  
> A program makes **one** `write()` of 8 MiB into a new file. The largest request this device queue allows is 1 MiB. What is the fewest write requests that can carry the data? Can the trace's final `C` line tell you the data would survive a power cut?

> [!check]- Answer & Why  
> **At least 8**, because $8 \text{ MiB} / 1 \text{ MiB} = 8$. Each full request covers 2048 sectors. There may be more if the file's blocks are scattered or writeback sends it in smaller pieces.
>
> **No.** The final `C` shows only that the device reported completion. The data could still be in its volatile cache.

**Ready to move on** if you can build the mapping table in question 2 from sector arithmetic, without matching by call count or PID.

---

### Retention Anchors

**Core primitives**

- **System-call trace:** what the program asked for (file, offset, byte count, result).
- **Block trace:** what was transferred (`Q`, `M`/`F`, `D`, `C`, start sector + count).
- **Sector link:** $\text{sector} = \text{disk block} \times 8$, for 4 KiB blocks, plus any partition start.

**Causal edges**

- `write()` → dirty page → return → later writeback → `Q` → `D` → `C`.
- Neighboring sectors → possible merge → fewer requests.
- Rewrite before writeback → only the latest contents are sent.
- Scattered blocks or a size limit → one write, several requests.

**Boundaries**

- Match by **sectors and time order**, never by counting calls.
- The delayed-writeback story applies to normal page-cache writes, not `O_DIRECT`.
- Completion is **not** proof of survival after power loss.
