## The Filesystem Tree and Mounts

### Advance Organizer

**Where this sits:** You are still learning to read a single Linux machine. The cloud deployment files come later, and they often state which storage appears at which path and whether it can be written.

**Refresher (Users, Groups, and Permission Checks):** The kernel compares a process's numeric user and group IDs with a file's owner, group and other bits, and root (UID 0) passes read and write permission checks even when those bits would refuse other users.

**Problem solved:** Permission bits are only part of the answer to "can this process change this file?" You also need to know **which storage the path leads to** and **how that storage was attached**.

Three words to know first:

| Term | Plain meaning |
| --- | --- |
| **Directory** | A folder that holds files and other directories |
| **Filesystem** | One self-contained tree of directories and files, with its own place where the data is kept |
| **Disk partition** | A slice of a disk, with a name such as `/dev/sda1` |

> [!question] Entry Prediction  
> A file at `/srv/reports/q3.txt` is owned by root and has the bits `rw-r--r--`. The storage holding `/srv/reports` has been attached as **read-only**.
>
> 1. Root tries to add a line to the file. Does it work?
> 2. Must `/srv/reports/q3.txt` and `/etc/hostname` be on the same disk, since both paths start with `/`?
>
> Commit to both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **It fails.** The permission bits would let root write, but the read-only setting is a separate check that applies to root too.
> 2. **No.** All paths share one starting point, `/`, but different parts of the tree can come from different filesystems.

### Concrete-to-Abstract Model

#### Grounded case: ask the kernel what is attached

The kernel shows its current attachments in the file `/proc/mounts`. Here is a shortened, representative example:

```text
$ cat /proc/mounts
/dev/sda1 /            ext4  rw,relatime          0 0
proc      /proc        proc  rw,nosuid,nodev      0 0
tmpfs     /tmp         tmpfs rw,nosuid,nodev      0 0
/dev/sdb1 /srv/reports ext4  ro,relatime          0 0
```

**Attaching** a filesystem at a directory is called **mounting** it. That directory is the **mount point**, and the kernel's record of all mounts is the **mount table**.

Read each line from left to right:

| Field | Question it answers | Last line's value |
| --- | --- | --- |
| 1. Source | What supplies the files? | `/dev/sdb1`, a disk partition |
| 2. Mount point | Where do they appear? | `/srv/reports` |
| 3. Type | What kind of filesystem? | `ext4`, a common disk format |
| 4. Options | What rules apply? | `ro`, meaning read-only (`rw` means read-write) |

You can ignore the other options and the two final zeros for now.

The sources differ in an important way. `/dev/sda1` and `/dev/sdb1` are on disk. A `tmpfs` keeps its files in memory, so they vanish at reboot. The `proc` filesystem is not stored anywhere in advance, because the kernel generates its contents when you read them.

#### Path lookup: walking from `/`

`/` is called the **root directory**. It is the top of the tree. This "root" is different from the user root (UID 0).

To find `/srv/reports/q3.txt`, the kernel does **path lookup**, one name at a time:

1. Start at `/`, which here is supplied by `/dev/sda1`.
2. Enter `srv`. Nothing is mounted there, so you are still on `/dev/sda1`.
3. Enter `reports`. This is a mount point, so **switch** to the filesystem on `/dev/sdb1`.
4. Find `q3.txt` there.

If `/dev/sda1` already had files inside its `reports` directory, the mount would **hide** them. They are not deleted, but this path cannot reach them while the mount is in place.

#### Structural picture

```mermaid
flowchart TD
    R["/ : /dev/sda1, rw"]
    R --> E["/etc : still /dev/sda1"]
    R --> S["/srv : still /dev/sda1"]
    R --> T["/tmp : MOUNT POINT, tmpfs, rw"]
    R --> P["/proc : MOUNT POINT, proc, rw"]
    S --> REP["/srv/reports : MOUNT POINT, /dev/sdb1, ro"]
    REP --> Q["q3.txt : on /dev/sdb1, read-only"]
```

#### The rule that always holds

**First, find the filesystem.** As a shortcut, pick the mount point that matches the **most whole names** from the start of the path. If two lines have the same mount point, the later one is on top.

**Second, check both gates.** Changing an ordinary file needs:

$$
\text{mount allows writing} \;\textbf{and}\; \text{permission check passes}
$$

A **read-only mount** closes the first gate for every user. Creating, editing, deleting and renaming files through it are all refused, as are changes to their permission bits or owners.

Opening both gates is necessary, but other problems, such as a full disk, can still make a write fail.

**Scope of the shortcut:** This unit assumes paths contain no symbolic links (special files that redirect to another path). The shortcut also assumes no later mount has covered a parent directory. For example, mounting something new on `/srv` afterwards would hide `/srv/reports`.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Use the mount table above. In the prompt, `#` shows that the shell is running as root. The `>>` symbol adds output to the end of a file.

```text
# echo checked >> /srv/reports/q3.txt
```

| Step | Action | Why |
| --- | --- | --- |
| 1 | Write out the full path: `/srv/reports/q3.txt` | Lookup depends on every name from `/` onward |
| 2 | Find matching mount points: `/` and `/srv/reports` | Both are whole-name beginnings of the path |
| 3 | Choose `/srv/reports`, supplied by `/dev/sdb1` | It is the deeper match, so lookup switches there |
| 4 | Read the options: `ro` | This gate is checked separately from permission bits |
| 5 | Conclude that the write fails | Root can pass the permission gate, but not the read-only gate |

The shell reports:

```text
bash: /srv/reports/q3.txt: Read-only file system
```

The message points to the mount or filesystem. `Permission denied` would point you toward a permission check instead.

#### Faded practice

Here is a different machine:

```text
/dev/nvme0n1p2 /            ext4  rw,relatime     0 0
tmpfs          /run         tmpfs rw,nosuid,nodev 0 0
/dev/sdc1      /var/archive ext4  ro,relatime     0 0
```

A process with UID 1000 wants to add a line to this file. The command `ls -ln` shows its numeric owner and group:

```text
-rw-r--r-- 1 1000 1000 52 Dec 20 09:00 /var/archive-staging/today.log
```

> [!question] Complete the steps
>
> - Step 1, full path (done for you): `/var/archive-staging/today.log`
> - Step 2, names in order (done for you): `var`, then `archive-staging`, then `today.log`
> - Step 3: Which mount supplies the file?
> - Step 4: What does that mount allow?
> - Step 5: Does the permission gate pass, and what is the result?
>
> Then decide what happens if **root** adds a line to `/var/archive/today.log`, assuming that file exists.

> [!check]- Answer & Why
>
> - **Step 3:** The `/` mount, from `/dev/nvme0n1p2`. The name `archive-staging` is not the name `archive`. Matching letters is not enough; the whole name must match.
> - **Step 4:** `rw`, so the mount gate is open.
> - **Step 5:** UID 1000 is the owner, and the owner bits `rw-` include write. Assuming the process can also pass through the parent directories, the write is allowed.
> - **Root and `/var/archive/today.log`:** The write fails. This path enters the `/var/archive` mount, which is `ro`.

#### Misconception repair

**"Every path lives on one disk."** A single tree does not mean a single disk. In the first table, `/etc/hostname` is on `/dev/sda1`, `/srv/reports/q3.txt` is on `/dev/sdb1`, and files under `/tmp` are in memory. You can check which mount serves a path with `findmnt -T /srv/reports/q3.txt`.

**"Root can write through a read-only mount."** Root's special treatment on permission bits does not switch off `ro`. Running `chmod 777` does not help either, because changing the bits is itself a refused change.

There is an important limit to this protection. A root process with full system powers can often **change the mount itself** to read-write and then write. So `ro` tells you that a write through this mount fails **now**. It does not prove that root can never arrange another way.

### Exit Check (Production & Transfer)

> [!question] Explain and apply
>
> 
>
```text
/dev/sda1 /                  ext4  rw 0 0
/dev/sdb1 /srv/reports       ext4  ro 0 0
tmpfs     /srv/reports/cache tmpfs rw 0 0
/dev/sdb1 /mnt/maint         ext4  rw 0 0
```
>
> Assume both `/dev/sdb1` lines show that filesystem's whole tree.
>
> 1. Root creates `/srv/reports/cache/run.tmp`. Which filesystem serves it, and does the read-only setting on `/srv/reports` stop it?
> 2. Root edits `/srv/reports/q3.txt`. What happens?
> 3. A colleague says, "`q3.txt` is mounted read-only, so its contents cannot change." Test this claim against the table.
> 4. In two or three sentences, explain why a path and permission bits alone cannot tell you whether a write will succeed.

> [!check]- Answer & Why
>
> 1. **The `tmpfs` serves it, and the write is allowed.** It is the deepest match. Its own `rw` setting applies, even though its mount point sits inside a read-only tree.
> 2. **It fails with a read-only error.** The deepest matching mount is `/srv/reports`, which is `ro`. The `cache` mount does not match this path.
> 3. **The claim is false.** The same filesystem is also mounted `rw` at `/mnt/maint`. Root can edit `/mnt/maint/q3.txt`, and the change will show at `/srv/reports/q3.txt` because both paths reach the same file. To judge whether data can change, inspect every mount that reaches it, not only one path.
> 4. **A sound explanation:** The mount table determines which filesystem a path reaches and whether that mount permits writing. Permission bits are a second check. An `rw` mount can still refuse a user through permissions, and an `ro` mount refuses changes even when the bits allow them.

### Retention Anchors

**Core primitives**

- **Path lookup:** walk name by name, starting at `/`.
- **Mount point:** a directory where a filesystem is attached.
- **Mount table:** the record of what is attached where, with which options.
- **Read-only mount:** refuses changes to files and directories reached through it.

**Causal chain**

path → deepest visible mount → mount options → permission check → result

**Boundary conditions**

- `/srv/reports` does not match `/srv/reports-old`.
- A mount inside another mount has its own options.
- A later mount can hide files or earlier mounts beneath its mount point.
- `rw` does not guarantee that a write succeeds.
- `ro` on one path does not protect the same data reached through an `rw` mount.
- Special files, such as device files, are an exception: writing to a device can work even when its file sits on a read-only mount.
