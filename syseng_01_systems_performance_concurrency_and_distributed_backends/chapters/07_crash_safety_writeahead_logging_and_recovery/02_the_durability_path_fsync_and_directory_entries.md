## The Durability Path: fsync and Directory Entries

### Advance Organizer

**Where you are:** Chapter 7, Crash Safety. You are moving from *seeing* a lost record to *predicting* one from the code alone.

**What you already have:**

- **POSIX basics:** a file descriptor is the small integer you pass to `read` and `write` to name an open file or socket.
- **The missing-fsync autopsy:** a server answered "OK", lost power, and restarted without the record (an *acknowledged but lost write*).

**The problem this unit solves:** `write` returned success, so where is the data? The answer decides what a power cut destroys.

**Assumed setup:** Linux, C, and a local disk filesystem such as ext4 or XFS.

> [!question] Entry Prediction  
> `orders.log` has existed for weeks. The server runs this code, and one second later the power cord is pulled.
>
> 
>
```c
FILE *log = fopen("/var/lib/shop/orders.log", "a");
fputs("4412,PAID\n", log);
fflush(log);
fclose(log);
send(client, "OK\n", 3, 0);
```
>
> After reboot, order 4412 is (A) guaranteed present, (B) possibly missing, or (C) certainly missing. Commit to one and name the line that decided it.

> [!check]- Answer & Why  
> **B, possibly missing.** `fflush` hands the bytes to the operating system, and `fclose` releases the file. Neither one waits for the drive to store them.
>
> It is not C, because the operating system may have copied the bytes to the drive on its own. You cannot count on that. **No line** in this code makes the record safe.

### Concrete-to-Abstract Model

#### The grounded case

A **syscall** is a request from your program to the kernel (the core of the operating system). Tracing the syscalls of that server shows this:

```text
openat(AT_FDCWD, "/var/lib/shop/orders.log", O_WRONLY|O_CREAT|O_APPEND, 0666) = 3
write(3, "4412,PAID\n", 10)  = 10
close(3)                     = 0
sendto(4, "OK\n", 3, ...)    = 3
--- power cut ---
after reboot: the last line of orders.log is order 4411
```

Every call succeeded. The clue is what is **absent**: there is no `fsync` or `fdatasync` anywhere.

#### Four places a byte can be

| Depth | Place | What moves bytes there | Survives process crash? | Survives power cut? |
| --- | --- | --- | --- | --- |
| D0 | **Process buffer**: memory inside your program, managed by `FILE*` | `fwrite`, `fputs` | No | No |
| D1 | **Page cache**: the kernel's copy of file contents, held in RAM | `write`, `fflush` | Yes | No |
| D2 | **Device write cache**: small, fast memory on the drive | The kernel sending data to the drive | Yes | No, unless the drive has backup power |
| D3 | **Stable media**: flash cells or magnetic platter | A successful `fsync` or `fdatasync` | Yes | Yes |

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Cross-section with four layers. An arrow for fflush and write ends at the page cache. An arrow for fsync reaches stable media. A power-cut line erases the process buffer, page cache and device cache, leaving only stable media.](Attachments/ch07_it02_v1.jpg)
*fflush and write stop in RAM. fsync pushes through to the layer that survives a power cut.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

In the picture, everything above the **power-cut erase line** is lost. A drive with *power-loss protection* (capacitors that let it finish saving its cache) is the exception for the **device cache** layer.

A page that has changed in the page cache but has not yet been saved is called **dirty**. The kernel saves dirty pages later, on its own schedule, often within about 30 seconds by default. That process is called **writeback**.

So a depth mark means "**guaranteed** at least this deep". The data may happen to be deeper, which is why this bug appears only in some power cuts.

#### The two calls that reach D3

- **`fsync(fd)`** saves the file's changed data and its **metadata** (facts about the file, such as size and modification time). It asks the drive to empty its write cache, and returns only after the drive reports completion.
- **`fdatasync(fd)`** does the same for the data, but skips metadata that is not needed to read the data back, such as the modification time. A changed file size *is* needed, so appended data is still covered.

A reasonable default for a log file is `fdatasync`.

**Connect to the latency ladder:** `write` usually only copies into RAM, so it takes around microseconds. `fsync` waits for the bottom of the ladder, so it takes roughly tens of microseconds to milliseconds on SSDs and longer on spinning disks. Exact values depend on the hardware. A `write` that returns quickly tells you nothing about the disk.

#### A file's name is stored separately

A **directory** is itself a kind of file. Its contents are a list of entries, each pairing a name with a file number. The numbered file record (an **inode**) holds the size and the location of the data.

```mermaid
flowchart LR
    subgraph DIR["Directory /var/lib/shop"]
        E["entry: orders.log is file 8123"]
    end
    subgraph FILE["File 8123"]
        M["inode: size, block locations"]
        B["data: 4412,PAID"]
    end
    E --> M --> B
    S1["fsync on the file"] -. covers .-> FILE
    S2["fsync on the directory"] -. covers .-> DIR
```

Creating a file changes **two** things: the new file and the directory's list. `fsync` on the file does not promise that the list was saved. After a power cut, the data could be on the media with no name leading to it.

To save the name, open the directory and call `fsync` on that descriptor:

```c
int dfd = open("/var/lib/shop", O_RDONLY | O_DIRECTORY);
if (dfd < 0) die("open dir");
if (fsync(dfd) != 0) die("fsync dir");
```

Here `die` means "print the error and stop the process". Some filesystems happen to save the name when you sync the file, but the interface does not promise it.

#### When fsync fails

`fsync` can return `-1`, for example with the error `EIO` (an input/output error from the storage layer). On Linux, the kernel may then mark the unsaved pages **clean**, meaning "nothing left to save", even though they never reached the media.

| Step | Event | Page cache | Stable media |
| --- | --- | --- | --- |
| 1 | `write` succeeds | New bytes, dirty | Old contents |
| 2 | Saving to the drive fails | New bytes, marked clean | Old contents |
| 3 | `fsync` returns `-1` | Error reported to you | Old contents |
| 4 | `fsync` again returns `0` | Nothing dirty to send | Old contents |
| 5 | Power cut | Erased | **Record gone** |

The exact behavior varies by filesystem and kernel version. A 2020 study (Rebello et al., USENIX ATC) found that ext4, XFS and Btrfs all marked pages clean after a failed `fsync`.

The safe rule is that **a failed `fsync` or `fdatasync` is fatal**. Log it, call `abort()`, and send no success reply. This drops other requests too, but a client can see a dead connection. It cannot see that an "OK" was false.

#### The invariant

> After a power cut, you can count on a record only if a successful sync covered its **data**, and, for a new file, a successful directory sync covered its **name**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: save a record in a brand-new file

`openat(dfd, name, ...)` opens `name` inside the directory that `dfd` already refers to.

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

static void die(const char *what) { perror(what); abort(); }

static void write_all(int fd, const char *p, size_t n) {
    while (n > 0) {
        ssize_t w = write(fd, p, n);
        if (w < 0) {
            if (errno == EINTR) continue;   /* interrupted: try the write again */
            die("write");
        }
        p += w;                             /* handle a partial write */
        n -= (size_t)w;
    }
}

static void save_new(const char *dir, const char *name, const char *rec) {
    int dfd = open(dir, O_RDONLY | O_DIRECTORY);
    if (dfd < 0) die("open dir");

    int fd = openat(dfd, name, O_WRONLY | O_CREAT | O_EXCL, 0644);  /* step 1 */
    if (fd < 0) die("openat");

    write_all(fd, rec, strlen(rec));                                /* step 2 */
    if (fdatasync(fd) != 0) die("fdatasync");                       /* step 3 */
    if (fsync(dfd) != 0) die("fsync dir");                          /* step 4 */

    if (close(fd) != 0) die("close");
    if (close(dfd) != 0) die("close dir");
}

int main(void) {
    save_new(".", "orders.log", "4412,PAID\n");
    puts("OK");
    return 0;
}
```

Mark the data and the name separately after each step:

| After step | Data is guaranteed at | Name is guaranteed on media? | A power cut now can destroy |
| --- | --- | --- | --- |
| 1: create | No data yet | No | The file itself |
| 2: write | D1, page cache | No | Name and data |
| 3: `fdatasync` | D3, stable media | No | The name, leaving the data unreachable |
| 4: `fsync` directory | D3, stable media | Yes | Neither |

**Why each step is there:**

1. `O_EXCL` makes creation fail if the file already exists, so you know this is a new name.
2. `write_all` uses `write` directly, so no process buffer (D0) is involved.
3. `fdatasync` moves the data from D1 through D2 to D3. Its result is checked, with no retry.
4. The directory changed in step 1, so the directory needs its own sync.

Confirm the call order by running this in an empty directory:

```text
gcc -Wall -Wextra durable.c -o durable
strace -e trace=openat,write,fdatasync,fsync,close ./durable
```

#### Faded step: your turn

The server starts a second file and appends one record to it. The directory's own name is already safely on media.

```c
int fd = openat(dfd, "orders-0002.log", O_WRONLY | O_CREAT | O_APPEND, 0644);
if (fd < 0) die("openat");
write_all(fd, rec, len);
if (________(fd) != 0) die("sync data");
if (________(____) != 0) die("sync name");
```

> [!question] Fill and predict
>
> 1. Fill the three blanks.
> 2. If the last line were deleted, what could a power cut destroy?
> 3. A second record is appended to the same file later, after all of the above succeeded. Which sync calls does it need?

> [!check]- Answer & Why
>
> 1. `fdatasync(fd)`, then `fsync(dfd)`. `fsync(fd)` is also correct in the first blank.
> 2. The **whole file** could vanish from the directory, even though its data reached D3. A file you cannot find by name is lost to your server.
> 3. Only `fdatasync(fd)`. The data and size changed, but the directory's list did not. This relies on the earlier directory sync having succeeded.

#### Misconception repair 1: "`fclose()` or `fflush()` makes it durable"

| Call | What it really does | Depth reached |
| --- | --- | --- |
| `fflush(f)` | Empties the process buffer into the kernel | D1 |
| `close(fd)` | Releases the descriptor; on a local disk it does not force a save | No change |
| `fclose(f)` | `fflush`, then `close` | D1 |

The belief survives because testing often seems to confirm it. If you stop the server with `kill -9` after `fflush`, the record is still there. A process crash destroys D0 only, and the page cache belongs to the kernel. A power cut also destroys D1 and usually D2, so **a passing process-crash test says nothing about power loss**.

#### Misconception repair 2: "A failed `fsync` can be retried until it works"

```c
while (fsync(fd) != 0)      /* BUG */
    sleep(1);
send(client, "OK\n", 3, 0);
```

This assumes the unsaved data is still waiting to be saved. It may not be: the second call can return `0` because nothing is marked dirty. Success then means "I found nothing to do", not "your record is on the media".

Reading the file back does not rescue you. On ext4 and XFS, the study above found that reads can still return the new bytes from the page cache, although the media never got them.

```c
if (fdatasync(fd) != 0)
    die("fdatasync");       /* no retry, no "OK" */
```

Restarting the process does not clear the page cache either. Rebuilding trustworthy state after such a failure is a separate problem from detecting it.

### Exit Check (Production & Transfer)

> [!question] 1. Production: explain the causal chain  
> A teammate says: "We call `fflush` and then `fclose`. We killed the server with `kill -9` a thousand times and never lost a record, so it is durable." Explain why both the code and the test fail to support that claim.

> [!check]- Answer & Why  
> **The code:** `fflush` moves the record only to the page cache (D1), and `fclose` adds no save to the drive. Nothing guarantees D3.
>
> **The test:** `kill -9` ends the process but leaves the kernel running. The page cache stays intact and can still be written back later. The test never removes the layer where the record is exposed, so running it a thousand times adds no evidence about power cuts.

> [!question] 2. Transfer: a photo upload service  
> `/data/uploads` is already safely on media. Find every way a power cut after the reply could cost the user the photo, then write the corrected sequence.
>
> 
>
```c
mkdir("/data/uploads/2026-12-28", 0755);
FILE *f = fopen("/data/uploads/2026-12-28/cat.jpg", "wb");
fwrite(buf, 1, len, f);
fsync(fileno(f));          /* fileno gives the descriptor behind f */
fclose(f);
send_ok(client);
```

> [!check]- Answer & Why  
> There are three gaps.
>
> 1. **No `fflush` before `fsync`.** `fsync` covers only what the kernel already has. Bytes still in the process buffer (D0) are skipped, then `fclose` moves them only to D1. The end of the photo could be missing.
> 2. **The name `cat.jpg` is not synced.** The day's directory needs `fsync`.
> 3. **The name `2026-12-28` is not synced.** The parent, `/data/uploads`, needs `fsync` too.
>
> Here `sync_dir(path)` opens the directory, calls `fsync`, treats failure as fatal, and closes it. `day_dir` and `path` hold the two paths above.
>
> 
>
```c
if (mkdir(day_dir, 0755) != 0 && errno != EEXIST) die("mkdir");
FILE *f = fopen(path, "wb");
if (!f) die("fopen");
if (fwrite(buf, 1, len, f) != len) die("fwrite");
if (fflush(f) != 0) die("fflush");             /* D0 to D1 */
if (fsync(fileno(f)) != 0) die("fsync file");  /* D1 to D3 */
if (fclose(f) != 0) die("fclose");
sync_dir(day_dir);                             /* name: cat.jpg */
sync_dir("/data/uploads");                     /* name: 2026-12-28 */
send_ok(client);
```
>
> Sync the parent even when `mkdir` reports that the directory already exists. Another request may have just created it and not synced it yet.

### Retention Anchors

**Core primitives**

- `fflush`: process buffer to page cache.
- `fsync` / `fdatasync`: a file's data to stable media.
- `fsync` on a directory: its list of names to stable media.
- A failed sync: fatal.

**Causal edges**

- Data left in RAM → a power cut erases it.
- New file without a directory sync → the name may disappear.
- Failed sync → pages may be marked clean → a retry can report false success.

**Boundary conditions**

- A process crash and a power cut destroy different layers.
- "Not synced" means *may* be lost, not *will* be lost.
- These guarantees depend on the drive honestly emptying its cache when asked. Some hardware and virtual disks may not.
- On macOS, `fsync` does not force the drive to empty its cache; Apple provides `F_FULLFSYNC` for that.
- A RAM-backed filesystem such as `tmpfs` loses its files at power cut, whatever you call.

**One habit to keep:** next to each I/O call, write the depth the data is guaranteed to have reached, and mark the name separately.
