## Recovery: Torn Tails, Truncation and Replay

### Advance Organizer

**Goal.** Write the startup code that turns a crashed server's log back into correct in-memory state. You will tell a harmless unfinished write from real damage, and predict what happens if the machine crashes again while recovering.

**Prerequisite refresher (ch07.it04).** Each log record carries a length (where it ends), a checksum (whether its bytes are damaged) and a log sequence number, or LSN (whether one is missing).

**When this applies.** On every startup, before serving any request. The server cannot assume the last shutdown was clean.

**New words**

| Word | Plain meaning |
| --- | --- |
| **Replay** | Apply the logged changes again, in order, to rebuild state |
| **Torn tail** | A final record that a crash left unfinished or damaged |
| **Truncation** | Cutting the file back to a shorter length, here to remove a torn tail |
| **Idempotent replay** | Running replay again, even after a half-finished run, gives the same state as one full run |

**Setup used throughout**

- A record is `[len: 4 bytes][crc: 4 bytes][lsn: 8 bytes][payload: len bytes]`. The header is 16 bytes, and the CRC (the checksum) covers `len`, `lsn` and the payload.
- LSNs start at 1 and rise by exactly 1.
- One writer handles one record at a time: **write, `fsync`, apply, reply**, and only then starts the next.

The last rule is an assumption that the whole procedure depends on.

> [!question] Entry Prediction  
> A key-value server crashes while appending its fourth record. Each payload below is 7 bytes, so each complete record is 23 bytes.
>
> 
>
```text
offset  0   lsn 1  SET x 1   intact
offset 23   lsn 2  SET y 2   intact
offset 46   lsn 3  SET x 3   intact
offset 69   lsn 4  SET y 9   only 19 of 23 bytes (file ends at 88)
```
>
> The restart code replays until the first bad record, then starts serving. It opens the file with `O_APPEND`, so every write goes to the current end of the file.
>
> A client sends `SET z 5`. The server writes it, calls `fsync` successfully and replies "OK". Then the server restarts again. **What is `z`?**

> [!check]- Answer & Why  
> **`z` does not exist. An acknowledged write is lost.**
>
> The new record was appended at offset 88, *after* the 19 leftover bytes. On the second restart, the scan reaches offset 69 and reads a header claiming 7 payload bytes. Those 7 bytes are the 3 leftover payload bytes plus the first 4 bytes of the `SET z 5` record. The checksum fails, so replay stops before ever reaching `z`.
>
> `fsync` did its job: the bytes are on disk. Recovery put them where no future scan can reach them. **Stopping at the bad record is not enough. You must also remove it before appending.**

### Conceptual Why + Worked Example

#### Why only the tail may be torn

A crash can interrupt an append at any point. The file may end partway through the record. After power loss, it can even have the full length but contain zeros or junk where the new bytes should be.

Now apply the **write-ahead rule** from ch07.it03: a change's record must be durable before the change takes effect and before the client hears "OK".

With our one-at-a-time writer, this gives two facts:

1. Every record *before* the last one had a successful `fsync` before the next append began. A crash should not damage it.
2. An unfinished last record never got past `fsync`, so no client was told it succeeded. Removing it breaks no promise.

So a bad region that **one unfinished append could explain** is a torn tail. A bad region that it *cannot* explain is **mid-log damage**: something that should have been safe is broken.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">  
<title>Torn tail versus mid-log damage (svg_diagram)</title>  
<text x="10" y="22" fill="currentColor" font-weight="bold">A. Torn tail: cut at the last good offset</text>  
<g stroke="currentColor" stroke-width="1.5">  
<rect x="10" y="36" width="120" height="44" fill="`#2e9d5b`" fill-opacity="0.25" />  
<rect x="130" y="36" width="120" height="44" fill="`#2e9d5b`" fill-opacity="0.25" />  
<rect x="250" y="36" width="120" height="44" fill="`#2e9d5b`" fill-opacity="0.25" />  
<rect x="370" y="36" width="80" height="44" fill="`#d64545`" fill-opacity="0.3" stroke-dasharray="5 4" />  
<line x1="370" y1="28" x2="370" y2="94" stroke-width="3" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="63">lsn 1 ok</text>  
<text x="190" y="63">lsn 2 ok</text>  
<text x="310" y="63">lsn 3 ok</text>  
<text x="410" y="63">partial</text>  
<text x="370" y="110">cut here</text>  
<text x="490" y="63">end of file</text>  
</g>  
<text x="10" y="152" fill="currentColor" font-weight="bold">B. Mid-log damage: refuse to start, change nothing</text>  
<g stroke="currentColor" stroke-width="1.5">  
<rect x="10" y="166" width="120" height="44" fill="`#2e9d5b`" fill-opacity="0.25" />  
<rect x="130" y="166" width="120" height="44" fill="`#d64545`" fill-opacity="0.3" />  
<rect x="250" y="166" width="120" height="44" fill="`#2e9d5b`" fill-opacity="0.25" />  
<rect x="370" y="166" width="120" height="44" fill="`#2e9d5b`" fill-opacity="0.25" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="193">lsn 1 ok</text>  
<text x="190" y="193">bad bytes</text>  
<text x="310" y="193">lsn 3 ok</text>  
<text x="430" y="193">lsn 4 ok</text>  
<text x="310" y="234">intact records after the damage</text>  
</g>  
</svg>

#### Why you must never skip a bad record

It is tempting to skip the damaged record and keep going. Consider a bank log:

| LSN | Record | A | B | C |
| --- | --- | --- | --- | --- |
| 1 | deposit 100 into A | 100 | 0 | 0 |
| 2 | move 100 from A to B | 0 | 100 | 0 |
| 3 | move 100 from B to C | 0 | 0 | 100 |

If record 2 is damaged and skipped, replay ends with **A = 100, B = −100, C = 100**. That state never existed. Later records were decided on the basis of earlier ones, so replay is only valid on an unbroken **prefix** (everything from the start up to some point).

#### The procedure

```mermaid
flowchart TD
    S["Start at offset 0"] --> Q{"Bytes left?"}
    Q -- "no" --> F["fsync, then serve"]
    Q -- "yes" --> R{"Record intact?"}
    R -- "yes" --> L{"LSN = previous + 1?"}
    L -- "yes" --> A["Apply it, advance offset"]
    A --> Q
    L -- "no" --> X["Refuse to start"]
    R -- "no" --> T{"Could one unfinished append explain the rest?"}
    T -- "yes" --> C["Truncate to last good offset"]
    C --> F
    T -- "no" --> X
```

How do you answer "could one unfinished append explain the rest?" Use two tests:

- **Size test:** the bytes from the bad offset to the end must be no longer than the largest legal record.
- **Search test:** no intact record with a newer LSN may start anywhere inside those bytes. Search every byte position, because a damaged length field cannot tell you where the next record begins.

#### Worked example: the code

Compile with `cc -Wall -Wextra -c recover.c`, and link your program with `-lz` for zlib's `crc32`.

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <fcntl.h>
#include <stdint.h>
#include <stdlib.h>
#include <sys/stat.h>
#include <unistd.h>
#include <zlib.h>

#define HDR         16u
#define MAX_PAYLOAD 4096u              /* the writer enforces this too */
#define MAX_RECORD  (HDR + MAX_PAYLOAD)

/* Fixed byte order: least significant byte first. */
static uint32_t le32(const uint8_t *p) {
    return (uint32_t)p[0] | (uint32_t)p[1] << 8 |
           (uint32_t)p[2] << 16 | (uint32_t)p[3] << 24;
}
static uint64_t le64(const uint8_t *p) {
    return (uint64_t)le32(p) | (uint64_t)le32(p + 4) << 32;
}

/* Total size of the record at p if it is intact, otherwise 0. */
static size_t intact_record(const uint8_t *p, size_t avail) {
    if (avail < HDR) return 0;                    /* header cut off   */
    uint32_t len = le32(p);
    if (len == 0 || len > MAX_PAYLOAD) return 0;  /* impossible size  */
    if (avail - HDR < len) return 0;              /* payload cut off  */
    uLong c = crc32(0L, Z_NULL, 0);
    c = crc32(c, p, 4);                           /* len              */
    c = crc32(c, p + 8, 8 + len);                 /* lsn and payload  */
    return (uint32_t)c == le32(p + 4) ? HDR + len : 0;
}

static int is_torn_tail(const uint8_t *buf, size_t size,
                        size_t bad, uint64_t last) {
    if (size - bad > MAX_RECORD) return 0;        /* size test        */
    for (size_t p = bad + 1; p + HDR <= size; p++)  /* search test    */
        if (intact_record(buf + p, size - p) && le64(buf + p + 8) > last)
            return 0;
    return 1;
}

static int read_full(int fd, uint8_t *buf, size_t n) {
    size_t got = 0;
    while (got < n) {
        ssize_t r = read(fd, buf + got, n - got);
        if (r < 0 && errno == EINTR) continue;    /* interrupted: retry */
        if (r <= 0) return -1;
        got += (size_t)r;                         /* partial read: loop */
    }
    return 0;
}

typedef void (*apply_fn)(void *state, const uint8_t *payload, uint32_t len);

/* state must be empty on entry. Returns an fd ready for appending,
   or -1, meaning: do not serve. */
int recover(const char *path, apply_fn apply, void *state,
            uint64_t *next_lsn) {
    int fd = open(path, O_RDWR | O_APPEND);
    if (fd < 0) return -1;

    uint8_t *buf = NULL;
    struct stat st;
    if (fstat(fd, &st) != 0) goto fail;
    size_t size = (size_t)st.st_size;       /* assumes log fits in RAM */
    buf = malloc(size ? size : 1);
    if (!buf || read_full(fd, buf, size) != 0) goto fail;

    size_t off = 0;                         /* end of the good prefix  */
    uint64_t last = 0;
    while (off < size) {
        size_t n = intact_record(buf + off, size - off);
        if (n == 0) break;                  /* stop; never skip        */
        if (le64(buf + off + 8) != last + 1) goto fail;  /* gap/repeat */
        apply(state, buf + off + HDR, (uint32_t)(n - HDR));
        last++;
        off += n;
    }

    if (off < size) {
        if (!is_torn_tail(buf, size, off, last)) goto fail; /* untouched */
        if (ftruncate(fd, (off_t)off) != 0) goto fail;
    }
    if (fsync(fd) != 0) goto fail;          /* always, before serving  */

    free(buf);
    *next_lsn = last + 1;
    return fd;
fail:
    free(buf);
    close(fd);
    return -1;
}
```

#### Why each step is there

| Step | Causal reason |
| --- | --- |
| Check the length before using it | A junk length could send you reading far past the buffer |
| `break` at the first bad record | Only an unbroken prefix is a state that really existed |
| Refuse on an LSN gap or repeat | The bytes are intact, so this is not a half-written record |
| Classify *before* truncating | Truncation destroys evidence and cannot be undone |
| Truncate before any append | Otherwise new records land behind junk, as in your prediction |
| `fsync` even without truncation | See below |

The unconditional `fsync` covers a subtle case. After a **process** crash (not power loss), a complete record may sit only in the volatile page cache: written, never synced. Recovery reads it and applies it. If the server then shows that value to a client and power fails, the value could vanish. Syncing first makes everything you are about to serve durable.

Keeping such a record is fine even though its client never got a reply. The client was promised nothing. But once you serve its effect, it must stay.

#### Worked trace on the opening log

| Scan position | Check | Action |
| --- | --- | --- |
| 0, 23, 46 | intact, LSN 1, 2, 3 | apply; `x=3`, `y=2` |
| 69 | header says 7 bytes, only 3 present | stop |
| size test | $88 - 69 = 19 \le 4112$ | passes |
| search test | positions 70–72 hold no intact record | torn tail |
| finish | `ftruncate` to 69, `fsync` | `next_lsn = 4` |

`SET z 5` now lands at offset 69 and survives later restarts.

#### Recovery can crash too

"Recovery runs only once" is false. Power can fail during recovery, and the next startup runs it again from the beginning.

| Second crash happens | What the next run sees | Result |
| --- | --- | --- |
| During the scan | The same file | Same state |
| After `ftruncate`, before `fsync` | Old length or new length | Both converge: a leftover tail is cut again |
| After `fsync`, before serving | A clean log | Same state |

This works because `state` lives **only in memory**. A crash erases it, and replay rebuilds it from empty.

Suppose instead the state is also saved on disk, and a record says "add 50":

```text
disk balance = 100, log holds "ADD 50"
run 1: apply -> save 150 -> power fails
run 2: apply the same record again -> save 200      WRONG
```

With disk-resident state you need repeatable records. Logging the **result**, "SET balance 150", works when you replay in order from the start and serve nothing until finished. Replay may briefly move a value backward, then ends at the latest one. The write-ahead rule helps here: saved state never holds a change that is missing from the log.

Another option is to save the last applied LSN with the state and skip records at or below it. That is only safe if the two are updated as one indivisible step, which is a separate problem.

### Faded Example

An inventory service uses the same code. State is in memory, and payloads are binary-encoded.

| Offset | `len` | LSN | Change | CRC |
| --- | --- | --- | --- | --- |
| 0 | 20 | 1 | widgets = 10 | pass |
| 36 | 24 | 2 | gadgets = 4 | pass |
| 76 | 20 | 3 | widgets = 7 | pass |
| 112 | 30 | 4 | gadgets = 0 | file ends at 140 |

> [!question] Fill the missing steps
>
> 1. *(Done for you)* Records at 0, 36 and 76 are intact, so apply them. Offsets advance to 36, 76, 112.
> 2. *(Done for you)* At 112, the record needs $16 + 30 = 46$ bytes but only 28 remain, so the scan stops.
> 3. Size test: ______. Search test: ______. Verdict: ______.
> 4. System calls, in order: ______.
> 5. Final state: ______. `next_lsn`: ______. File length: ______.
> 6. **Variant:** the file is the same, but the CRC at offset **36** fails. What happens, and which test decides it?

> [!check]- Answer & Why  
> 3. Size: $140 - 112 = 28 \le 4112$, so it passes. Search: no intact record starts after 112. It is a **torn tail**.  
> 4. `ftruncate(fd, 112)`, then `fsync(fd)`. The cut must be durable before new appends rely on it.  
> 5. widgets = 7, gadgets = 4, `next_lsn = 4`, length 112. LSN 4 is reused because the old record 4 never counted.  
> 6. **Refuse to start.** The size test *passes* ($140 - 36 = 104$), so it cannot save you. The search test finds an intact record at 76 with LSN 3, newer than 1. A single unfinished append cannot leave a complete later record behind it. The file stays exactly as found.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The last record was synced and acknowledged, then its bytes changed on the device | It looks just like a torn tail, so an acknowledged write is cut | The log alone cannot tell; you need another copy or extra evidence |
| Several records can be written but not yet synced | A later one may survive while an earlier one is torn, and recovery refuses | Redesign the tail rule before changing the writer |
| The log file is pre-filled with zeros to reserve space | The long zero region fails the size test | Define and check an explicit end-of-log rule |
| A payload happens to contain bytes that look like a newer record | A real torn tail may be refused | This errs on the safe side: nothing is destroyed |
| `apply` reads the clock or uses random numbers | Each replay produces different state | Choose the value *before* logging and store it in the record |
| `apply` sends email or charges a card | Every replay repeats the action | Keep outside actions out of `apply` |
| `fsync` or `ftruncate` fails | The file's durable contents are uncertain | Treat it as fatal and do not serve |

A checksum makes accidental damage very unlikely to pass unnoticed, not impossible. The procedure also assumes the storage device really persists data when `fsync` succeeds.

First-boot creation of the log (including the directory `fsync`) belongs outside `recover`. A log that is unexpectedly missing should raise an alarm, not silently become an empty one.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> `MAX_PAYLOAD` is 64. Each payload is 8 bytes, so each record is 24 bytes. Balances start at 0 and live in memory.
>
| Offset | LSN | Change | On disk |
| --- | --- | --- | --- |
| 0 | 1 | add 10 to a | complete |
| 24 | 2 | add 5 to a | complete |
| 48 | 3 | set b to 1 | complete |
| 72 | 4 | add 5 to a | complete |
| 96 | 5 | add 9 to b | 14 bytes; file ends at 110 |
>
> 1. Give the balances, file length and `next_lsn` after recovery.
> 2. Power fails after `ftruncate` but before `fsync`, and the file comes back at 110 bytes. What does the next recovery produce?
> 3. A teammate now saves balances to disk during replay. Power fails after the effects of LSN 1 and 2 are durable. The next run replays from offset 0 *on top of* the saved balances. What are `a` and `b`? Propose a fix.

> [!check]- Answer & Why
>
> 1. `a = 20`, `b = 1`, length 96, `next_lsn = 5`. The last 14 bytes are shorter than a header, within the 80-byte maximum record, and contain no intact record.
> 2. **Exactly the same result.** Memory was wiped, so replay starts from zero, finds the same tail and cuts it again. "Add" records are harmless here because nothing they changed survived.
> 3. The disk holds `a = 15`, `b = 0`. Replaying all four intact records gives $15 + 10 + 5 + 5 = 35$, so **`a = 35`, `b = 1`**. The correct value of `a` is 20.  
>    Fix: keep state in memory only, or log results (`a=10`, `a=15`, `b=1`, `a=20`) so that replay overwrites instead of accumulating.

> [!question] Transfer: the 3 a.m. job queue  
> A job server will not start. Its log reads: LSN 1 "enqueue job 7: email the invoice"; LSN 2 "job 7 done" (**CRC fails**); LSN 3 "enqueue job 8" (intact).
>
> One colleague says, "Change `break` to `continue` past the bad record." Another says, "Just truncate at record 2." Predict the outcome of each. What would you do?

> [!check]- Answer & Why  
> **Skip:** job 7 looks unfinished, so the invoice is emailed again. Job 8 is queued. And if the damaged field were `len`, you could not even locate record 3 reliably by jumping ahead.
>
> **Truncate:** job 7 is emailed again **and** job 8, which was acknowledged, is permanently erased.
>
> **Do instead:** keep the server refusing to start, copy the damaged file aside, and restore from a known-good copy or repair it with evidence about what record 2 contained. Downtime is visible and recoverable. Silently wrong state spreads.

### Retention Anchors

**Decision triggers**

- Server starting? Run recovery before accepting any request.
- Bad record, explainable by one unfinished append? Truncate, sync, continue.
- Bad record with a newer intact record after it, or too much data after it? Refuse and preserve the file.

**Invariants**

- Replay only an unbroken prefix with consecutive LSNs.
- Never append behind junk.
- Sync before serving replayed state.
- Recovery interrupted at any point must be safe to run again.

**Error traps**

- "Skip it and carry on" builds a state that never existed.
- "Stop at the bad record" without truncating hides future acknowledged writes.
- "Always truncate at the first bad record" can erase good data.
- "Recovery only runs once" breaks on the second crash.
- The torn-tail rule is only as valid as the writer's one-record-at-a-time discipline.

**Next:** that discipline costs one `fsync` per record. The next unit, on group commit, looks at how to share that cost.
