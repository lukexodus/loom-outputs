## Crash-Safe Application Updates

### Advance Organizer

**Goal.** Replace a file's contents so that after a crash you find the complete old version or the complete new version, and, once your function reports success, the new one. You will write this yourself and name the failure each omitted step permits.

**Three refreshers.**

- *Processes from user space:* your program asks the kernel for file work through system calls on file descriptors, and `-1` means the call failed, with the reason in `errno`.
- *Tracing I/O:* `write()` normally copies bytes into the page cache, and they travel to the block layer and device later.
- *Journaling modes:* ordered mode writes file data before committing the metadata that refers to it, while writeback mode does not promise that order.

**When this applies.** You are rewriting the *whole* contents of a modest file, such as a configuration or a saved state.

**Two words that must stay separate.**

| Word | Plain meaning | Question it answers |
| --- | --- | --- |
| **Atomic** | All or nothing | Can anyone see a half-done version? |
| **Durable** | Survives power loss once reported done | Can a finished update disappear? |

**Where your bytes are.**

```mermaid
flowchart LR
  A["Your buffer<br/>RAM, lost on power cut"] -->|"write()"| B["Page cache<br/>RAM, lost on power cut"]
  B -->|"writeback"| C["Device write cache<br/>usually lost on power cut"]
  C -->|"flush"| D["Stable storage<br/>survives power cut"]
```

> [!question] Entry Prediction  
> `config.txt` holds `limit=10`. This code updates it (`O_TRUNC` means "cut the file to zero bytes when opening it"):
>
> 
>
```c
int fd = open("config.txt", O_WRONLY | O_TRUNC);
write(fd, "limit=250\n", 10);
close(fd);
```
>
> 1. Power fails at an unknown moment. What might you find after reboot?
> 2. `close` returned 0, and power fails one second later. Is `limit=250` guaranteed?

> [!check]- Answer & Why
>
> 1. The old contents, an empty file, part of the new contents, the full new contents, or, under some journaling settings, a file of the new length with wrong bytes. Truncating destroys the old version before the new one is safe.
> 2. No. `close` releases the descriptor. It does not force the page cache or the device cache to stable storage. With delayed writeback, the bytes may still be only in RAM.

### Conceptual Why + Worked Example

An update touches several things on disk: data blocks, the inode (size and block pointers), the directory entry (name to inode), and allocation bitmaps. From crash-state enumeration, you know that writes with no required order can survive in various subsets. The procedure works by **never damaging the old version** and by **forcing the order that matters**.

#### Idea 1: fsync durability

`fsync(fd)` asks the kernel to push this file's changed data, and the metadata needed to read it back, to stable storage, including a device flush. It waits until that finishes. A return of `0` is your evidence of durability, provided the filesystem and hardware honour flushes.

A return of `-1` means you **do not know** what is on disk. A common error code is `EIO` (input/output error).

**Misconception: "If fsync fails, I call it again until it works."**

```text
write(4, "limit=250\n", 10) = 10
fsync(4)                    = -1 EIO
fsync(4)                    = 0        <- NOT proof the data is safe
```

Linux reports a writeback error to an open file once. On several common filesystems, the pages that failed are then marked clean, so the second `fsync` has nothing left to write and can return `0`. Details vary by filesystem and kernel version.

The correct response is to abandon that attempt and keep the old file. You may run the **whole** procedure again, writing from your own buffer into a fresh file. PostgreSQL met this problem in 2018 and changed to stop and recover from its own log instead of retrying `fsync`.

#### Idea 2: write-then-rename replacement

Write the new contents into a **temporary file** (a scratch file under another name) in the same directory. Then call `rename(temp, real)`, which makes the real name refer to the new inode in one step.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" role="img" font-family="sans-serif" font-size="13" width="100%">  
<title>Rename repoints a directory entry (svg_diagram)</title>  
<g fill="none" stroke="currentColor">  
<rect x="10" y="40" width="105" height="34" /><rect x="10" y="120" width="105" height="34" />  
<rect x="165" y="40" width="130" height="34" /><rect x="165" y="120" width="130" height="34" />  
<rect x="340" y="40" width="105" height="34" /><rect x="495" y="40" width="135" height="34" stroke-dasharray="5 4" /><rect x="495" y="120" width="135" height="34" />  
<line x1="115" y1="57" x2="163" y2="57" marker-end="url(#ah)" /><line x1="115" y1="137" x2="163" y2="137" marker-end="url(#ah)" />  
<line x1="445" y1="65" x2="493" y2="128" marker-end="url(#ah)" />  
<line x1="320" y1="10" x2="320" y2="180" stroke-dasharray="3 5" />  
</g>  
<g fill="currentColor">  
<text x="10" y="22">Before rename (svg_diagram)</text><text x="340" y="22">After rename</text>  
<text x="22" y="62">config.txt</text><text x="15" y="142">.replace.tmp</text>  
<text x="175" y="62">inode 12: limit=10</text><text x="173" y="142">inode 31: limit=250</text>  
<text x="352" y="62">config.txt</text><text x="503" y="62">inode 12: no name</text><text x="503" y="142">inode 31: limit=250</text>  
</g>  
</svg>

Running programs see the old file or the new one under `config.txt`, never a missing or half-written one. Common journaling filesystems also keep the name change all-or-nothing across a crash.

**Misconception: "rename is atomic, so the new contents are safe."** `rename` changes a *name*. It does not promise that the new file's *data* has reached storage. Treat the data (D) and the name change (N) as two writes with no required order, giving $2^2 = 4$ crash states:

| D on disk? | N on disk? | What `config.txt` gives you |
| --- | --- | --- |
| no | no | old contents |
| yes | no | old contents |
| yes | yes | new contents |
| no | yes | **empty or wrong contents** |

Calling `fsync` on the temporary file *before* `rename` makes D durable first, which eliminates the last row. Ordered mode, or ext4's `auto_da_alloc` option (a safety net for programs that skip this `fsync`), may protect you in practice. `rename` itself promises neither.

#### Idea 3: directory fsync

A directory is stored data too: its list of name-to-inode entries. `rename` changes that list, usually in RAM first. `fsync` on the *file* does not guarantee that the *directory entry* is durable. You must open the directory and `fsync` it. Otherwise a crash can bring the old name binding back after you reported success.

#### Worked example

`openat`, `renameat` and `unlinkat` work like `open`, `rename` and `unlink` (remove a name), but look up names inside an already-open directory, given by its descriptor.

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

/* write() may accept fewer bytes than requested: a "short write". */
static int write_all(int fd, const char *buf, size_t len)
{
    while (len > 0) {
        ssize_t n = write(fd, buf, len);
        if (n < 0) {
            if (errno == EINTR) continue;  /* interrupted before writing: retry */
            return -1;
        }
        buf += n;                          /* skip what was accepted */
        len -= (size_t)n;
    }
    return 0;
}

/*  0: new contents are durable
   -1: failed, the old file is still in place
   -2: name shows the new file, but it might not survive a crash */
int replace_file(const char *dir, const char *name,
                 const char *buf, size_t len)
{
    const char *tmp = ".replace.tmp";

    int dfd = open(dir, O_RDONLY | O_DIRECTORY);               /* S1 */
    if (dfd < 0) return -1;

    /* O_CREAT: create it. O_EXCL: fail if it already exists. */
    int fd = openat(dfd, tmp, O_WRONLY | O_CREAT | O_EXCL, 0644); /* S2 */
    if (fd < 0) { close(dfd); return -1; }

    if (write_all(fd, buf, len) < 0 ||                         /* S3 */
        fsync(fd) < 0) {                                       /* S4 */
        close(fd);
        goto discard;              /* jump to the cleanup lines below */
    }
    if (close(fd) < 0) goto discard;                           /* S5 */
    if (renameat(dfd, tmp, dfd, name) < 0) goto discard;       /* S6 */

    int result = fsync(dfd) < 0 ? -2 : 0;                      /* S7 */
    close(dfd);
    return result;

discard:
    unlinkat(dfd, tmp, 0);
    close(dfd);
    return -1;
}

int main(void)
{
    const char *s = "limit=250\n";
    int r = replace_file(".", "config.txt", s, strlen(s));
    printf("result = %d\n", r);
    return r != 0;
}
```

**Run it** on Linux x86-64:

```text
gcc -Wall -Wextra replace.c -o replace
strace -e trace=openat,write,fsync,close,renameat,renameat2 ./replace
```

The relevant part of the trace looks like this (abbreviated; your libc may show `renameat2`):

```text
openat(AT_FDCWD, ".", O_RDONLY|O_DIRECTORY)                = 3
openat(3, ".replace.tmp", O_WRONLY|O_CREAT|O_EXCL, 0644)   = 4
write(4, "limit=250\n", 10)                                = 10
fsync(4)                                                   = 0    <- data durable
close(4)                                                   = 0
renameat(3, ".replace.tmp", 3, "config.txt")               = 0    <- name switched
fsync(3)                                                   = 0    <- switch durable
```

**What a crash leaves behind**, assuming rename is all-or-nothing and flushes are honoured:

| Power fails | `config.txt` after reboot |
| --- | --- |
| Before S6 | old (a leftover temp file may exist) |
| After S6, before S7 finishes | old **or** new, never a mix |
| After S7 returns 0 | new |

**What each omission permits:**

| Omitted or wrong | Failure |
| --- | --- |
| Temp file (overwrite in place) | empty, partial or mixed contents |
| `O_EXCL` | silently reuses a leftover temp; without truncation, old bytes can remain at its end |
| Short-write loop | a truncated file gets installed, even with no crash |
| File `fsync` | name can point to empty or wrong contents |
| Checking `fsync`'s result | installs data that may never have reached storage |
| Temp in the same directory | if it lands on another filesystem, `rename` fails with `EXDEV` (cross-device) |
| Directory `fsync` | old contents can return after success was reported |

### Faded Example

> [!question] Fill the five blanks  
> Save scores to `data/scores.txt`. `write_all` is the function above.
>
> 
>
```c
int save_scores(const char *buf, size_t len)
{
    int fd = open("data/scores.tmp", O_WRONLY | /* A */, 0644);
    if (fd < 0) return -1;
    if (write_all(fd, buf, len) < 0 || /* B */ < 0) {
        close(fd);
        unlink("data/scores.tmp");
        return -1;
    }
    if (close(fd) < 0 || /* C */ < 0) {
        unlink("data/scores.tmp");
        return -1;
    }
    int dfd = open(/* D */, O_RDONLY | O_DIRECTORY);
    if (dfd < 0) return -2;
    int r = /* E */ < 0 ? -2 : 0;
    close(dfd);
    return r;
}
```
>
> Also explain why a failed directory `open` returns `-2` and not `-1`.

> [!check]- Answer & Why
>
> - **A:** `O_CREAT | O_EXCL`. You get a new, empty scratch file, or an error.
> - **B:** `fsync(fd)`. The data must be durable before any name points to it.
> - **C:** `rename("data/scores.tmp", "data/scores.txt")`. This is the switch.
> - **D:** `"data"`. It is the directory whose entry changed.
> - **E:** `fsync(dfd)`. This makes the switch durable.
>
> The `-2` is needed because the rename has **already happened**. Readers now see the new file, so "old file untouched" would be false. Only its survival is uncertain.

### Boundary Conditions & Failure Modes

- **Platform guarantees.** [Unverified] for any particular machine: guarantees vary with filesystem, mount options and whether the hardware honours flushes. POSIX's atomic `rename` rule concerns running programs and does not by itself promise crash behaviour. Network filesystems need separate checking.
- **Process crash versus power loss.** If only your process dies, data already accepted by `write` stays in the page cache. Temp-plus-rename protects against a half-finished update here. The two `fsync` calls matter for kernel crashes and power loss.
- **Leftover temp files.** A crash can leave `.replace.tmp`, after which `O_EXCL` fails with "file exists". With one writer per directory, remove it at startup, before any update. Multiple writers need unique temp names.
- **Concurrent updates.** Rename provides no mutual exclusion. Two processes that each read, modify and replace the file can lose one update. Use a lock around the whole sequence.
- **File attributes.** The new inode does not inherit the old file's permissions or owner. Set them on the temp file if they matter. If the real name is a symbolic link (a name that points to another name), rename replaces the link, not its target.
- **New directories.** If you just created `dir`, its own entry lives in its parent, so the parent needs an `fsync` too.
- **Cost.** Every update rewrites the whole file and waits for flushes. This is a poor fit for large files or very frequent small changes.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Write it from a blank page  
> Close the code above. Replace `todo.txt` in directory `notes` with `len` bytes from `buf`, using C or a numbered list of system calls with their error handling.
>
> Then answer:
>
> 1. What failure does omitting each of these permit: the temp file, the file `fsync`, the directory `fsync`?
> 2. The temp file's `fsync` returns `EIO`. What do you do?

> [!check]- Answer & Why  
> **Order:** open `notes` → create the temp file there with `O_CREAT|O_EXCL` → write all bytes in a loop → `fsync` the file → `close` → `rename` over `todo.txt` → `fsync` the directory → close it. Check every result. Before the rename, a failure removes the temp and reports "old file intact". After it, a failure reports "durability unknown".
>
> 1. No temp file: a crash can leave a damaged `todo.txt` with no old copy. No file `fsync`: the name change can survive without the data. No directory `fsync`: the old version can reappear after reported success.
> 2. Do not call `fsync` again and do not rename. Close and remove the temp, leaving `todo.txt` alone. Report the error. Any later attempt starts over, writing from `buf` into a new file.

> [!question] B. Transfer: two files that must agree  
> A program keeps records in `users.db` and their positions in `users.idx`. A developer updates both with `replace_file`, one after the other. Both calls are correct.
>
> 1. Which bad crash state remains?
> 2. Design a fix using only the ideas in this unit and transactions with commit records.

> [!check]- Answer & Why
>
> 1. A crash between the two replacements leaves a **new** `users.db` with an **old** `users.idx`. Each file is intact, but the invariant "the index describes this data" is broken. Atomic per file does not mean atomic for the pair.
> 2. Write `users.db.8` and `users.idx.8` under new names. `fsync` both, then `fsync` the directory. Only then use `replace_file` to change a small file, `current`, from `7` to `8`. Readers read `current` first and open the matching pair.
>
> The replacement of `current` acts as the **commit record**: before it, version 7 is in force, and after it, version 8. Delete version 7 only after that call returns `0` (and no reader still needs to open it). If it returns `-2`, keep both versions, because a crash could restore either value of `current`.

### Retention Anchors

**Decision trigger:** "I am overwriting a file whose old contents I cannot afford to lose" means replace it, never truncate it.

**The order:** temp file → write all → **fsync file** → rename → **fsync directory**.

**Invariant:** the real name never refers to contents that are not yet durable.

| Trap | Correction |
| --- | --- |
| "`close` saved it" | `close` does not force data to storage |
| "`rename` is atomic, so it is durable" | All-or-nothing and survives-power-loss are different properties |
| "Retry the failed `fsync`" | Abandon the attempt; rewrite from your own buffer |
| "File `fsync` covers the name" | The directory needs its own `fsync` |
| "Each file is safe, so the set is safe" | Related files need one shared commit point |
