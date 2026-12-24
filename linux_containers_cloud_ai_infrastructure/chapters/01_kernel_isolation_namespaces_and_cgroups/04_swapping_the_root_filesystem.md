## Swapping the Root Filesystem

### Advance Organizer

**Goal.** You will build a tiny directory tree, make it the whole filesystem that a process sees, and explain why container runtimes (the programs that set up and start containers) do this with `pivot_root` inside a mount namespace.

**What you already have.**

- **Mount namespaces:** a process can have its own private list of what is mounted where, so mounting and unmounting there need not affect the host.
- **Shell scripts:** a file of commands that can stop at the first failure when you use strict mode (`set -euo pipefail`).

**When this applies.** Use this procedure when a process must see a different set of files from the host, such as its own programs, libraries and configuration.

**Terms you need first**

| Term | Plain meaning |
| --- | --- |
| **Root filesystem** | The directory tree a process sees starting at `/` |
| System call | A request from a program to the kernel |
| Shared library | A separate file of code that many programs load when they start |
| Loader | The small program that finds and loads those libraries |
| Statically linked | A program that carries its library code inside itself |
| Bind mount | Making an existing directory appear at a mount point (`mount --bind`) |

A root filesystem is ordinary files and directories. What makes it "root" is that path lookup for a process starts there.

> [!question] Entry Prediction  
> You create an empty directory `box`, copy `/bin/bash` to `box/bin/bash`, and run `sudo chroot box /bin/bash`. The `chroot` command means "run this program with `box` as its `/`." What happens?

> [!check]- Answer & Why  
> It fails with `No such file or directory`, although `box/bin/bash` exists.
>
> On a typical Linux system, `bash` is not statically linked. Starting it requires the loader and shared libraries, at paths such as `/lib...`. Those paths are now looked up inside `box`, where they do not exist. The "missing file" in the message is usually the loader, not `bash`.
>
> **The lesson:** a new root must contain everything the program needs.

### Conceptual Why + Worked Example

Run everything here in your **snapshot lab VM**, never on a machine you care about. The examples assume Ubuntu.

#### Step 1: Assemble a minimal root

`busybox` is one program that behaves as many common tools, depending on the name used to start it. The static version needs no libraries.

```bash
sudo apt install -y busybox-static build-essential
mkdir -p ~/lab/rootfs/bin ~/lab/rootfs/etc
cd ~/lab
cp "$(command -v busybox)" rootfs/bin/busybox
for name in sh ls cat uname mkdir rmdir umount; do
  ln -s busybox "rootfs/bin/$name"   # a symbolic link: a second name pointing to busybox
done
echo 'PRETTY_NAME="MiniLab Linux"' > rootfs/etc/os-release
```

The link target is the relative name `busybox`, so it still resolves after `rootfs` becomes `/`.

#### Step 2: Try `chroot`

`chroot` is both a command and a system call. It changes **where path lookup starts** for one process, and its children inherit that setting. It does not change what is mounted.

```console
$ sudo chroot rootfs /bin/sh
/ # ls /
bin  etc
/ # cat /etc/os-release
PRETTY_NAME="MiniLab Linux"
/ # uname -r
6.8.0-51-generic
/ # exit
$ uname -r
6.8.0-51-generic
```

Your version number will differ, but the two `uname -r` results will match.

**Misconception refuted: "a container's root filesystem supplies its own kernel."** The files now say "MiniLab", yet the running kernel is the host's. A root filesystem supplies **user-space files**. Even a kernel file copied into it would be just a file, because nothing boots it. A virtual machine is different: it boots its own kernel.

#### Step 3: Break out of `chroot`

The `chroot` **system call** moves the process's root but leaves its current directory where it was. A root process can use this to end up with its current directory *outside* its root. Save this as `~/lab/escape.c`:

```c
#include <sys/stat.h>
#include <unistd.h>

int main(void) {
    mkdir("inner", 0755);                 /* make a throwaway subdirectory       */
    if (chroot("inner") != 0) return 1;   /* root moves down; we stay above it   */
    for (int i = 0; i < 64; i++)
        chdir("..");                      /* climb; our root is not on this path */
    chroot(".");                          /* adopt the top as our root           */
    execl("/bin/sh", "sh", (char *)NULL); /* start a shell there                 */
    return 1;
}
```

Normally `..` stops when it reaches your root. Here you start above that root, so climbing never meets it.

Build it as a static program, then run it under `chroot`, even inside a new mount namespace:

```console
$ gcc -static -o rootfs/bin/escape escape.c
$ sudo unshare --mount chroot rootfs /bin/sh
/ # /bin/escape
# cat /etc/os-release        <- shows Ubuntu: you are out
# exit
/ # exit
```

**Misconception refuted: "`chroot` is a security boundary."** It only changes a starting point for lookups. The host tree is still mounted in this process's namespace, so there is something to climb back into. A private copy of the mount list does not help while that copy still contains the host tree.

#### Step 4: Remove the old tree with `pivot_root`

`pivot_root NEW PUT_OLD` is a system call (with a command of the same name) that rearranges **mounts**. `NEW` becomes the root mount, and the previous root mount is moved to the directory `PUT_OLD`. You can then unmount the old one.

```mermaid
flowchart TB
  subgraph A["1. Before: private mount namespace"]
    A1["/ = host tree"] --> A2["lab/rootfs, bind mounted on itself"]
  end
  subgraph B["2. After pivot_root"]
    B1["/ = rootfs"] --> B2["/.oldroot = host tree"]
  end
  subgraph C["3. After lazy unmount"]
    C1["/ = rootfs"] --> C2["host tree not attached"]
  end
  A --> B --> C
```

Save this as `~/lab/enter.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail                 # any failure stops the script
R="$(realpath "$1")"              # full path of the new root

mount --make-rprivate /           # 1. no mount changes shared with the host
mkdir -p "$R/.oldroot"            # 2. parking place for the old root
mount --bind "$R" "$R"            # 3. turn the new root into a mount point
cd "$R"                           # 4. step onto that new mount
pivot_root . .oldroot             # 5. swap roots
cd /                              # 6. stand in the new root
umount -l /.oldroot               # 7. detach the host tree
rmdir /.oldroot                   # 8. remove the empty parking place
exec /bin/sh                      # 9. replace bash with the new root's shell
```

#### Why each line is there

| Line | Causal reason |
| --- | --- |
| 1 | `pivot_root` refuses certain shared mounts. `unshare` normally makes them private already; this states it explicitly. |
| 3 | `pivot_root` requires the new root to be a mount point separate from the current root. |
| 4 | Must come **after** line 3. An earlier `cd` would leave you on the directory underneath the new mount. |
| 7 | `-l` (lazy) removes the tree from view now and finishes cleanup when its last user lets go. The running `bash` still uses files from it, so a plain unmount reports "busy". |
| 9 | `exec` replaces `bash`, releasing those old files. |

Run it and repeat the attack:

```console
$ chmod +x enter.sh
$ sudo unshare --mount ./enter.sh rootfs
/ # /bin/escape
/ # ls /
bin    etc    inner
/ # echo $$
4812
```

The program still runs, but climbing reaches only `rootfs`. The host tree has been removed from this namespace.

#### It is still a process

Leave that shell open. In a second host terminal, use your own number in place of `4812`:

```console
$ sudo ls /proc/4812/root/
bin  etc  inner
```

The host sees an ordinary process whose root differs. This is the "a container is a process" idea again. When you `exit` and no process remains in the namespace, its mounts disappear.

**The general rule:** `chroot` changes where one process *starts looking*. `pivot_root` plus unmounting changes what *exists to be found* in the mount namespace. The mount namespace keeps that change away from the host.

### Faded Example

You must start a statically linked service, `/bin/hello`, from `/srv/hello/root`. Fill blanks 1 to 4, then answer question 5.

```bash
# launched with:  _____(1)_____ ./enter-hello.sh
set -euo pipefail
R=/srv/hello/root
mount --make-rprivate /
mkdir -p "$R/.put_old"
mount _____(2)_____
cd "$R"
pivot_root . _____(3)_____
cd /
umount _____(4)_____ /.put_old
rmdir /.put_old
exec /bin/hello
```

> [!question] Faded steps  
> 5. The new root contains only `/bin/hello`. Which line fails first after `pivot_root`, and why?

> [!check]- Answer & Why
>
> 1. `sudo unshare --mount`: the swap must happen in a private mount namespace, so that it affects only this process and its children.
> 2. `--bind "$R" "$R"`: this makes the directory a mount point, which `pivot_root` requires.
> 3. `.put_old`: the parking place must be inside the new root.
> 4. `-l`: `bash` is still using files from the old tree.
> 5. The `umount` line fails with "command not found". After the swap, commands are searched for in the **new** tree. Add static `busybox` with `umount` and `rmdir` links to `/srv/hello/root/bin`. Strict mode stops the script there, so the service never starts with the host tree attached.

### Boundary Conditions & Failure Modes

| Symptom or situation | Cause | Response |
| --- | --- | --- |
| `No such file or directory` for a program that exists | Loader or library missing in the new root | Use a static program or copy its dependencies |
| `pivot_root`: `Device or resource busy` | New root is still on the current root mount, from a missing bind mount or `cd` done too early | Bind mount first, then `cd` |
| `pivot_root`: `Invalid argument` | Commonly a shared mount, or a new root that is not a mount point | Check lines 1 and 3 |
| Host files visible under `/.oldroot` | Old root was never unmounted | Unmount it before starting the workload |
| Names fail to resolve, IP addresses work | New root lacks DNS settings such as `/etc/resolv.conf` | Supply the file in the new root |
| Tools that need `/proc` or `/dev` fail | Your tree does not provide those contents | Expected for this minimal root |

#### Where the model stops

- **The host started from a temporary in-memory root (initramfs).** `pivot_root` cannot move that initial root. Runtimes offer another method for this case, such as `runc`'s `--no-pivot` option.
- **`chroot` remains useful.** It suits trusted tasks such as repairing an installed system from rescue media or testing a build against another set of libraries.
- **`pivot_root` is not complete security.** It closes the climbing route shown above. Your process is still real root on the shared host kernel, with other ways to affect the host.
- **Never experiment with `pivot_root` outside a new mount namespace.** It acts on the namespace's mount tree, so a successful swap on the host would affect other processes there.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Close the examples above. A teammate runs this as root. `/srv/app` already holds a working static `busybox` tree.
>
> 
>
```bash
unshare --mount bash -c '
  cd /srv/app
  mount --bind /srv/app /srv/app
  mkdir -p .old
  pivot_root . .old
  cd /
  exec /bin/sh
'
```
>
> 1. Predict what the resulting shell sees at `/`, and explain why.
> 2. Find every defect.
> 3. Write a corrected script from a blank file.
> 4. Name one command that shows your script worked.

> [!check]- Answer & Why  
> **1.** The shell sees the **host** tree. `cd` happened before the bind mount, so `.` refers to the directory underneath it, on the root mount. `pivot_root` fails with "busy". Without strict mode, the script carries on and starts a host shell.
>
> **2.** Three defects:
>
> - `cd` comes before the bind mount.
> - There is no `set -euo pipefail`, so failure is ignored.
> - The old root is never unmounted, so even a successful swap would leave the host at `/.old`.
>
> **3.**
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
R=/srv/app
mount --make-rprivate /
mkdir -p "$R/.old"
mount --bind "$R'' ''$R"
cd "$R"
pivot_root . .old
cd /
umount -l /.old
rmdir /.old
exec /bin/sh
```
>
> Launch it with `sudo unshare --mount ./script.sh`. It needs `umount` and `rmdir` inside `/srv/app`.
>
> **4.** `ls /` should show only the contents of `/srv/app`. `ls /.old` should report that it does not exist.

> [!question] Transfer to a new case  
> A build service runs customers' scripts as root using `chroot` into an Alpine Linux directory tree on an Ubuntu host. A colleague says: "It is safe because of `chroot`. Also, a kernel flaw was announced, and updating the Alpine files will fix it because the builds run on Alpine's kernel."
>
> Evaluate both claims and state what you would change first.

> [!check]- Answer & Why  
> **Safety claim: false.** A root process can escape `chroot` by leaving its current directory outside its new root. Use a private mount namespace, `pivot_root`, and unmount the old root. That removes this route but does not make untrusted root code safe, since it still has root power on a shared kernel. Do not describe the result as a security boundary on its own. Running customers' code as non-root, or in separate virtual machines, would be a substantially stronger design.
>
> **Kernel claim: false.** The Alpine directory provides user-space files only. The scripts make system calls to the Ubuntu host's running kernel. Patch the **host kernel** and put the fixed kernel into service, normally by rebooting.

### Retention Anchors

**Decision triggers**

- "This process needs different files" → assemble a root filesystem.
- "It must not find the host tree" → mount namespace, then `pivot_root`, then unmount the old root.
- "This is a trusted repair or build task" → `chroot` may be enough.
- "There is a kernel problem" → look at the host.

**Invariants**

- A new root must contain whatever its programs load or read.
- The order is: private mounts → bind → `cd` → pivot → `cd /` → unmount → `exec`.
- Changing the root filesystem never changes the running kernel.

**Common error traps**

- Reading `No such file or directory` as proof the program itself is missing.
- Changing directory before the bind mount.
- Pivoting but leaving the old root attached.
- Treating `chroot`, or `pivot_root` alone, as complete security.
