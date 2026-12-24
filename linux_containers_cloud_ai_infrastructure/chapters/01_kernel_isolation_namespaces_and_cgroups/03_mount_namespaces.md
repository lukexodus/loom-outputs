## Mount Namespaces

### Advance Organizer

**Where you are.** A container is an ordinary host process with a scoped view of some things. In your last unit, `unshare` gave a process its own hostname. This unit gives a process its own view of **which storage is attached at which directory**.

**What you already have.** Linux shows all files in one directory tree starting at `/`, and permission bits control who may read or change them.

**The problem solved.** Two programs on one machine may need different things at the same path, such as their own temporary space, without disturbing each other. To use this safely, you must know exactly what stays hidden and what does not.

> [!question] Entry Prediction  
> You start a shell in a new mount namespace. Inside it, you:
>
> 1. attach a new, empty storage area at the existing directory `/srv/mntlab/box`
> 2. write `secret.txt` into `/srv/mntlab/box`
> 3. write `plain.txt` into `/srv/mntlab`, one level up
>
> Which of the two files can a normal host shell see? Write down your answer and your reason.

> [!check]- Answer & Why  
> Only `plain.txt`. `secret.txt` went into storage that is attached only in the new namespace's view. `plain.txt` went into storage that the host and the namespace both use. The namespace changes **what is attached where**. It does not give you a private copy of the files.

### Concrete-to-Abstract Model

#### Step 1: Mounting onto a directory

A **filesystem** is a self-contained collection of files and directories with its own storage. A disk partition holds one, and so does a USB stick.

To use a filesystem, Linux attaches it to an existing directory. This is **mounting**, and that directory is the **mount point**. While the mount is in place, the path shows the new filesystem's contents. Whatever was in the directory before is **covered, not deleted**. Unmounting uncovers it.

This is how separate storage devices all fit into your one directory tree.

```mermaid
flowchart LR
    subgraph Before["Before mounting"]
        P1["path /srv/mntlab/box"] --> D1["directory on main disk: old.txt"]
    end
    subgraph After["After mounting"]
        P2["path /srv/mntlab/box"] --> T["new filesystem: empty"]
        D2["old.txt still on main disk, covered"]
    end
    Before -->|mount| After
    After -->|unmount| Before
```

This unit mounts **tmpfs**, a filesystem that keeps its files in memory instead of on disk. It is handy for experiments because it starts empty and needs no spare device.

#### Step 2: A mount namespace is a private list of mounts

The kernel keeps a list saying which filesystem is attached at which path. This is the **mount table**, and the `findmnt` command prints it.

A **mount namespace** is a separate mount table for a group of processes. When one is created, the kernel **copies the creator's table**. It copies the list of attachments, not the files. Both lists point at the same underlying filesystems.

After that, a new mount can be added to one list without appearing in the other.

```mermaid
flowchart LR
    H["Host mount table"] -->|"/"| M["Main disk filesystem"]
    N["New namespace mount table (copy)"] -->|"/"| M
    N -->|"/srv/mntlab/box"| T["tmpfs"]
```

#### Step 3: Mount propagation

Should a mount made later in one table also appear in the other? Each mount carries a setting for this, called **mount propagation**.

| Setting on the parent mount | New mount on the host appears inside? | New mount inside appears on the host? |
| --- | --- | --- |
| `private` | No | No |
| `shared` | Yes | Yes |
| `slave` (receive only) | Yes | No |

The **parent mount** is the existing mount you are attaching something under. Here, `/srv/mntlab/box` sits inside the mount at `/`, so the setting on `/` decides.

Many Linux distributions set `/` to `shared` at startup. The `unshare --mount` command therefore switches the **copy** to `private` by default.

Propagation controls only **mount and unmount events**. It has no say over ordinary file writes.

#### The rule to carry forward

> **To predict a write:** find which filesystem the path leads to in the writer's mount table. The host sees the write only if the host can reach that same filesystem, with nothing covering the file.
>
> **To predict a mount:** check the propagation setting of the parent mount.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the default, private case

Use your lab VM and take a snapshot first. Open two terminals: **H** stays on the host, and **N** will enter the new namespace.

**1. Prepare a directory with a file in it (terminal H).**

```bash
findmnt -o TARGET,PROPAGATION /        # expect: shared
sudo mkdir -p /srv/mntlab/box
echo under | sudo tee /srv/mntlab/box/old.txt   # tee saves the text to the file
readlink /proc/self/ns/mnt             # note this ID
```

If the first command says `private`, run `sudo mount --make-rshared /` so your lab matches this unit. The file `old.txt` lets you see whether a directory is covered.

**2. Create the namespace (terminal N).**

```bash
sudo unshare --mount bash
readlink /proc/self/ns/mnt     # different ID from terminal H
ls /srv/mntlab/box             # old.txt
```

The new ID proves this is a separate namespace. Seeing `old.txt` proves that it began with a copy of the host's mounts.

**3. Mount and write (terminal N).**

```bash
mount -t tmpfs tmpfs /srv/mntlab/box   # type tmpfs, label "tmpfs", mount point
ls /srv/mntlab/box                     # prints nothing: old.txt is covered
echo secret > /srv/mntlab/box/secret.txt
echo plain  > /srv/mntlab/plain.txt
findmnt -o TARGET,FSTYPE,PROPAGATION /srv/mntlab/box
```

```text
TARGET          FSTYPE PROPAGATION
/srv/mntlab/box tmpfs  private
```

The two writes look alike, but they land in different filesystems: `secret.txt` in the tmpfs, `plain.txt` on the main disk.

**4. Observe from the host (terminal H).**

```bash
ls /srv/mntlab/box          # old.txt
cat /srv/mntlab/plain.txt   # plain
findmnt /srv/mntlab/box     # prints nothing: no mount here on the host
```

The host's table has no tmpfs entry, so the path still leads to the main disk.

**5. Clean up.** Type `exit` in N, then run `sudo rm /srv/mntlab/plain.txt` in H. When the last process leaves this namespace, its private tmpfs is discarded, along with `secret.txt`.

#### Misconception repair

| Tempting belief | What you observed | Correct model |
| --- | --- | --- |
| "A new mount namespace starts with an empty filesystem." | Step 2 listed `old.txt`. | It starts with a **copy of the mount table**, so the same files are visible. |
| "Anything written inside a mount namespace is hidden from the host." | Step 4 read `plain.txt`. | Only writes into filesystems the host cannot reach are hidden. |

The second mistake can destroy data. Deleting an inherited file inside the namespace deletes the real file that the host uses.

#### Faded example: change one setting

Repeat the lab, but keep the copied propagation settings unchanged. Start terminal N like this:

```bash
sudo unshare --mount --propagation unchanged bash
mount -t tmpfs tmpfs /srv/mntlab/box
echo secret > /srv/mntlab/box/secret.txt
```

> [!question] Fill in the blanks before running it  
> The host's `/` is `shared`.
>
> 1. In terminal H, `ls /srv/mntlab/box` prints ______.
> 2. In terminal H, `findmnt /srv/mntlab/box` prints ______.
> 3. After you type `exit` in terminal N, the host's `box` directory shows ______.

> [!check]- Answer & Why
>
> 1. `secret.txt`. The parent mount `/` stayed `shared`, so the new mount was passed on to the host.
> 2. One line showing a `tmpfs` at `/srv/mntlab/box`. The host's own table gained an entry.
> 3. Still `secret.txt`. The host now holds its own mount of that tmpfs, so ending the namespace does not remove it.
>
> Clean up in terminal H with `sudo umount /srv/mntlab/box`. After that, `ls` shows `old.txt` again.

#### Boundary conditions

- **Not a security wall.** A root process in a new mount namespace can still change host files through inherited mounts. Permission bits apply as usual, and UID 0 passes most of those checks.
- **Hidden is not secret.** A host administrator can use `nsenter --target <PID> --mount` to enter the namespace and read its private mounts.
- **The private default belongs to the `unshare` command.** The kernel's own copy keeps each mount's propagation setting. With other tools, check with `findmnt -o TARGET,PROPAGATION` instead of assuming.

### Exit Check (Production & Transfer)

Answer both without running anything.

> [!question] 1. Explain the cause  
> A process in a new mount namespace writes two files that sit in neighbouring directories. The host sees one and not the other. Explain how this is possible, using the words *mount table* and *filesystem*.

> [!check]- Answer & Why  
> The namespace has its own **mount table**, which began as a copy of the host's. One directory has an extra mount in that table only, so writes there go into a **filesystem** the host has not attached. The neighbouring directory still leads to a filesystem that both tables attach, so the host sees that write.
>
> A complete answer names **where each write lands**. "The namespace isolates files" is not enough, because it wrongly predicts that both files are hidden.

> [!question] 2. Apply it to a new case  
> The host's `/` is `shared`. A teammate runs `sudo unshare --mount bash`. **After that**, a host administrator mounts a USB stick at `/mnt/usb`, which was until then an ordinary empty directory. The teammate then runs, inside the namespace:
>
> 
>
```bash
rm /srv/app/data/old.db                      # (a)
mount -t tmpfs tmpfs /srv/app/cache
echo x > /srv/app/cache/a.tmp                # (b)
echo done > /srv/app/report.txt              # (c)
echo note > /mnt/usb/note.txt                # (d)
```
>
> Assume there are no other mounts on these paths. For (a) to (d), what does the host see? Where is `note.txt`?

> [!check]- Answer & Why
>
> - **(a) The file is gone on the host.** The path leads to the shared main disk, so this removed the real file.
> - **(b) The host does not see `a.tmp`.** It is in a tmpfs mounted only in the namespace's private table.
> - **(c) The host sees `report.txt`.** It is on the main disk.
> - **(d) `note.txt` is on the main disk, not on the USB stick.** The namespace's copy is `private`, so the later USB mount never appeared inside. There, `/mnt/usb` is still the ordinary directory.
>
> On the host, the USB mount **covers** that directory, so `note.txt` cannot be seen at `/mnt/usb` yet. It appears there once the stick is unmounted. The file is neither on the stick nor lost.

> [!question] 3. Change the setting  
> In question 2, what changes for (b) and (d) if the teammate had used `--propagation unchanged`?

> [!check]- Answer & Why
>
> - **(b)** The tmpfs mount would propagate to the host, so the host would see `a.tmp`. The mount would remain after the namespace shell exits.
> - **(d)** The USB mount would propagate into the namespace, so `note.txt` would be written to the stick and visible on the host.
>
> Both follow from `/` being `shared`, which passes mount events in both directions. (a) and (c) do not change, because file writes do not depend on propagation.

**Exit gate:** move on when you can answer all three with reasons. If (d) caught you out, redraw the two mount tables and add each mount in the order it happened.

### Retention Anchors

**Core primitives**

- **Mount:** attaches a filesystem at a directory and covers what was there.
- **Mount namespace:** its own mount table, starting as a copy of the creator's.
- **Propagation:** decides whether later mount and unmount events cross between tables.

**Causal edges**

- Same filesystem reachable by both → writes and deletions are visible to both.
- New mount under a `private` parent → hidden from the host.
- New mount under a `shared` parent → appears on the host and can outlive the namespace.

**Boundary conditions**

- A mount namespace alone does not protect host files from a root process inside it.
- `unshare --mount` defaults to `private`. Do not assume other tools do.

**One question to ask every time:** *Which filesystem does this path lead to, in this process's mount table?*
