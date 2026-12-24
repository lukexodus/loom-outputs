## overlayfs: Layers and Copy-on-Write

### Advance Organizer

**Where you are.** Chapter 2, From Kernel Primitives to Production Images. You have given processes their own views of mounts, process IDs and networks, and limited their resources. This unit covers how many processes can share one set of files while each appears to have a private, writable copy.

**Two refreshers:**

- **Mount namespaces (ch01.it03):** each mount namespace has its own list of mounts, so a mount made inside a private one is invisible outside it.
- **Tree and permissions (ch00.it02):** files live in one directory tree, and each has an owner and read, write and execute bits. Root (UID 0) is used here to create mounts.

**The problem.** Suppose 20 isolated processes each need the same 1 GiB root filesystem and must be able to change it. Giving each a full copy costs $20 \times 1 = 20$ GiB, even if each changes only a few small files.

**The idea.** A **filesystem** is the kernel's system for organizing stored data into files and directories. **overlayfs** is a filesystem that combines existing directories into one view. It keeps the shared files untouched and records each user's changes separately. This is **copy-on-write**: share a file until someone needs to write to it, then make a private copy.

**Your target:** given the starting files and a list of edits and deletes, predict exactly what each directory shows.

### Entry Prediction

> [!question] Commit before reading on  
> A shared directory holds `model.bin` (100 MiB) and `app.conf` (2 lines). Through the combined view, you (A) add one line to `app.conf`, then (B) delete `model.bin`.
>
> 1. How many lines does your private change area store for `app.conf`: 1 or 3?
> 2. How much disk space does step B free?

> [!check]- Answer & Why
>
> 1. **3 lines.** overlayfs copies the whole file into the private area before the write happens.
> 2. **None.** The shared `model.bin` is never removed. overlayfs adds a small marker that hides it.
>
> If you guessed "1 line" or "100 MiB", you were reasoning about what the combined view *looks like*. This unit teaches you to reason about what is *stored*.

### Concrete-to-Abstract Model

#### A grounded case: build one

Run this in your snapshot-and-restore lab VM.

```bash
sudo unshare -m bash          # root shell in a new, private mount namespace
mkdir -p /tmp/ovl
mount -t tmpfs -o size=1G tmpfs /tmp/ovl   # tmpfs: a filesystem held in memory
cd /tmp/ovl
mkdir lower upper work merged

printf 'port=80\nmode=prod\n' > lower/app.conf    # 2 lines
echo 'hello' > lower/motd                         # 1 line
head -c 100M /dev/zero > lower/model.bin          # 100 MiB of zero bytes

mount -t overlay overlay \
  -o lowerdir=lower,upperdir=upper,workdir=work merged
```

`unshare -m` connects to ch01.it03: these mounts exist only for this shell and its children. When you type `exit` and nothing else is using the namespace, the mounts disappear.

#### The three views

| Directory | Role | Who writes to it |
| --- | --- | --- |
| `lower` | The shared starting files | Nobody, through overlayfs |
| `upper` | The record of your changes | overlayfs, when you change `merged` |
| `merged` | The combined view you work in | You |

`work` is a fourth directory that overlayfs uses as scratch space. It must be on the same filesystem as `upper`. Leave it alone.

```mermaid
flowchart TB
    P["Your process"] -->|"reads and writes"| M["merged: combined view (computed)"]
    U["upper: your changes"] -->|"takes priority"| M
    L["lower: shared files"] -->|"shows through where upper is silent"| M
    L -.->|"copied before a write"| U
```

`merged` is not a third copy of the files. The kernel works out its contents from `upper` and `lower` when you look.

#### The lookup rule

When you ask `merged` for a name, the kernel decides like this:

```mermaid
flowchart TD
    A["Look up a name in merged"] --> B{"What does upper hold under that name?"}
    B -->|"a 'deleted' marker"| C["Report: no such file"]
    B -->|"a file"| D["Show the upper file"]
    B -->|"nothing"| E{"Does lower have it?"}
    E -->|"yes"| F["Show the lower file"]
    E -->|"no"| C
```

One addition: if `upper` and `lower` both have a *directory* with the same name, `merged` normally shows the names from both, applying this rule to each.

**Invariant (always true in normal use):** changes made through `merged` are recorded in `upper`. `lower` stays as it was.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

`df -m /tmp/ovl` reports space on our temporary filesystem, in MiB. Watch its **Used** column. All the directories live on that one filesystem. Outputs below have dates and some columns trimmed.

**Step 0: look at the start.**

```text
$ ls -A upper        (prints nothing)
$ ls merged
app.conf  model.bin  motd
$ df -m /tmp/ovl     Used: 101
```

*Why:* `upper` has no entries, so every name shows through from `lower`. The 101 MiB is essentially `model.bin`.

**Step 1: read a file.**

```text
$ cat merged/app.conf
port=80
mode=prod
$ ls -A upper        (still nothing)
```

*Why:* reading needs no private copy. The kernel serves the lower file.

**Step 2: append one line.** (`>>` means "add to the end of this file".)

```text
$ echo 'workers=4' >> merged/app.conf
$ ls -l upper
-rw-r--r--  root root  28  app.conf
$ cat upper/app.conf          $ cat lower/app.conf
port=80                       port=80
mode=prod                     mode=prod
workers=4
```

This is **copy-up**: copying a lower file into `upper` so that it can be changed. The sequence is:

1. Your shell asks to open `app.conf` for writing.
2. overlayfs sees that the file exists only in `lower`.
3. It copies the **whole file**, with its owner and permissions, into `upper`.
4. Your write goes to the upper copy.
5. From now on, the lookup rule finds the upper file first.

The trigger is asking for write access, which comes before any byte changes. [kernel](https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html)

**Step 3: delete the big file.**

```text
$ rm merged/model.bin
$ ls -l upper
-rw-r--r--  root root    28  app.conf
c---------  root root  0, 0  model.bin
$ ls merged
app.conf  motd
$ ls lower
app.conf  model.bin  motd
$ df -m /tmp/ovl     Used: 101
```

*Why:* overlayfs cannot remove `model.bin` from `lower`, so it records the deletion in `upper` with a **whiteout**, a marker meaning "treat this name as deleted".

The leading `c` marks a *character device*, a special file type normally used to represent hardware. Here no hardware is involved: overlayfs uses the reserved device number 0/0 as its signal. The marker hides both the lower file and itself from `merged`. [docs.kernel.org](https://docs.kernel.org/6.12/filesystems/overlayfs.html)

**State after step 3:**

| Name | `lower` | `upper` | `merged` |
| --- | --- | --- | --- |
| `app.conf` | 2 lines | 3 lines | 3 lines |
| `model.bin` | 100 MiB | whiteout | absent |
| `motd` | `hello` | nothing | `hello` |

#### Misconception repair

> **"Deleting a lower-layer file from `merged` frees its space."**  
> False. Step 3 left **Used** at 101 MiB. The delete *added* a marker to `upper` and removed nothing from `lower`.

> **"Editing one line of a lower-layer file stores only that line."**  
> False. You added one line, yet `upper/app.conf` holds all three. overlayfs works with files here, not lines: by default all of the file's contents are duplicated into `upper`. One byte appended to a 1 GiB lower file costs about another 1 GiB. [kernel](https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html)

#### Faded practice: you finish the trace

> [!question] Continue from the state after step 3  
> Apply these in order. `>` means "replace the file's contents, creating it if needed".
>
> 
>
```bash
echo x > merged/tmp.txt ; rm merged/tmp.txt     # F1
rm merged/app.conf                              # F2
echo 'port=9000' > merged/app.conf              # F3
```
>
> After **each** step, what does `upper` hold under the affected name, and what does `merged` show? After F3, what is in `lower/app.conf`?

> [!check]- Answer & Why
>
| Step | `upper` | `merged` | Why |
| --- | --- | --- | --- |
| F1 | nothing for `tmp.txt` | no `tmp.txt` | The file existed only in `upper`, so removing it is enough. There is nothing in `lower` to hide, so no whiteout. |
| F2 | whiteout for `app.conf` | no `app.conf` | The upper copy is removed. A whiteout is still needed, or the old 2-line lower file would reappear. |
| F3 | 1-line file `app.conf` | `port=9000` | The new file replaces the whiteout. It does not bring back `mode=prod` or `workers=4`. |
>
> `lower/app.conf` still holds `port=80` and `mode=prod`.

#### More than one lower directory

`lowerdir` can list several directories separated by colons. These stacked directories are the **layers**. The **leftmost is on top**, and the lookup rule searches from top to bottom after checking `upper`.

> [!question] Predict  
> `base` holds files `a` and `b`, each containing `base`. `mid` holds only `b`, containing `mid`. With `lowerdir=mid:base` and an empty `upper`, what do `merged/a` and `merged/b` contain? If you then delete `merged/a`, what changes on disk?

> [!check]- Answer & Why  
> `a` contains `base` because only `base` has it. `b` contains `mid` because `mid` sits above `base`. Deleting `a` puts a whiteout in `upper`. Both lower directories stay unchanged.

#### Where the simple model needs care

| Situation | What differs |
| --- | --- |
| Changing only permissions or owner (`chmod`, `chown`) | This also triggers copy-up, including file data by default. With an option called *metacopy* enabled, the contents are not duplicated until a later write. [kernel](https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html) |
| The underlying filesystem can share data blocks between files (some Btrfs and XFS setups) | The upper file still appears complete, but copy-up may initially use much less space. Our tmpfs lab makes a full copy. |
| You delete a lower directory, then recreate it with the same name | The new upper directory is marked **opaque**, a directory form of hiding: old lower contents do not show through. |
| You edit `lower` or `upper` directly while mounted | Do not do this. The kernel documentation makes no promise about the resulting behaviour. [kernel](https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html) |

Some editing tools write a complete new file and rename it over the old one. The route differs from copy-up, but `upper` still ends with a complete file, not a list of changed lines.

### Exit Check (Production & Transfer)

Work these without looking back. Write your answers before opening any key.

> [!question] 1. Predict a new system  
> `lower` holds `serve.conf` (containing `threads=4`), `weights.bin` (200 MiB) and a directory `cache/` containing `old.idx`. `upper` is empty. **Used** reads about 201 MiB.
>
> 
>
```bash
printf 'X' >> merged/weights.bin                 # a
echo 'threads=8' > merged/serve.conf             # b
rm merged/weights.bin                            # c
rm -r merged/cache ; mkdir merged/cache          # d
echo n > merged/cache/new.idx                    # e
```
>
> Give: (i) **Used** after a and after c, and (ii) the final contents of `lower`, `upper` and `merged`.

> [!check]- Answer & Why  
> **Space**
>
> - After a: about **401 MiB**. Appending one byte copied up all 200 MiB.
> - After c: about **201 MiB**. The delete removed the *upper* copy, freeing its space, and left a whiteout. The lower 200 MiB remains.
>
> **Final views**
>
| Name | `lower` | `upper` | `merged` |
| --- | --- | --- | --- |
| `serve.conf` | `threads=4` | `threads=8` | `threads=8` |
| `weights.bin` | 200 MiB | whiteout | absent |
| `cache/` | `old.idx` | opaque directory with `new.idx` | only `new.idx` |
>
> The key distinction at c: deleting can free space that *upper* was using, but never space used by *lower*.
>
> To test your answer, recreate these starting files in your lab before mounting, then run the steps.

> [!question] 2. Explain the cause  
> A teammate says: "I deleted a 5 GiB file in `merged` to free disk space. It vanished, but usage did not drop. The kernel must be holding a stale number." The file came from `lower` and had never been written. Explain what happened and what would actually reclaim the space.

> [!check]- Answer & Why  
> The number is correct. `lower` is not modified through overlayfs, so the delete only created a whiteout in `upper`. The 5 GiB is still stored.
>
> To reclaim it, the file must be removed from the lower data itself. Unmount first, confirm that no other overlay mount or user still needs the file, then remove it. An alternative is to prepare a new lower directory without the file, switch to it, and retire the old one once nothing uses it.

> [!question] 3. Transfer: a surprising failure  
> A lower file is 2 GiB. The filesystem holding `upper` has 1,964 MiB free. A program tries to change **one byte** of that file through `merged` and gets `No space left on device`. Why? Assume default settings and no block sharing.

> [!check]- Answer & Why  
> Opening the file for writing triggers copy-up first, which needs room for the whole file: about $2 \times 1024 = 2048$ MiB. Only 1,964 MiB is free, so the copy cannot be completed and the write never starts. The size of the *edit* is irrelevant. The size of the *file* sets the cost.
>
> The fix is to provide enough space where `upper` lives, or to arrange for large files that will be changed to be stored outside the overlay.

### Retention Anchors

**Core primitives**

- **lower:** existing files, read but not changed through overlayfs.
- **upper:** your changes.
- **merged:** the computed view. Upper wins, then lower layers from left to right.
- **Copy-up:** a whole lower file is copied to `upper` before modification.
- **Whiteout:** an upper marker that hides a lower name.

**Causal edges**

- Open a lower file for writing → copy-up → the upper copy takes over.
- Delete a lower file → whiteout → it is hidden, with no lower space freed.
- Delete an upper-only file → it is removed, with no whiteout.
- Delete a copied-up file → the upper space is freed and a whiteout hides the lower original.

**Boundary conditions**

- Metacopy can delay data copying for permission or ownership changes.
- Block sharing can reduce the physical cost of copy-up.
- Do not alter `lower` or `upper` directly while the overlay is mounted.

**One question to ask every time:** "What is stored in each layer, and which entry does the lookup find first?"
