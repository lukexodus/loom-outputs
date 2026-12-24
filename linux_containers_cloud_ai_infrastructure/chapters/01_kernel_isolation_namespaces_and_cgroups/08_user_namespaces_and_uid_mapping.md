## User Namespaces and UID Mapping

### Advance Organizer

Your earlier namespaces changed what a process **sees**: hostname, mounts, process IDs, network. A **user namespace** changes **who the process is**: which user ID numbers it has, and what those numbers mean to the rest of the machine.

It solves a real conflict. Much server software expects to run as **root** (UID 0, the administrator account), but running it as the machine's real root is risky.

Two refreshers:

- `unshare` starts a program inside a new namespace.
- Every file records an owner UID, a group ID (GID) and read/write/execute bits. UID 0 is allowed past most of those checks.

> [!question] Entry Prediction  
> Alice is an ordinary user with UID 1000. Without `sudo`, she runs `unshare --user --map-root-user`. The new shell's `id` command says `uid=0(root)`.
>
> In that shell she runs `touch note.txt` (create an empty file) and `cat /etc/shadow` (read the system's password-hash file, which belongs to root and is closed to ordinary users).
>
> 1. From a normal terminal, who owns `note.txt`?
> 2. Does the `cat` succeed?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Alice owns it.** "root" is the name her identity has *inside* the namespace. On the host she is still UID 1000.
> 2. **No, it fails with `Permission denied`.** `/etc/shadow` belongs to the host's real root, and Alice's namespace gives her no extra power over it.

### Intuition to Formalism (Concreteness Fading)

Picture a visitor badge that reads "Manager" inside one meeting room. Everyone in that room calls you Manager. The building's door locks still read your real employee number.

#### Worked Example: watch the badge being made

Use your snapshot lab VM. The outputs assume your UID is 1000. Check with `id -u` and substitute your own number if it differs. Dates and some other details will differ.

> **Ubuntu note:** since release 23.10, Ubuntu has restricted by default the creation of user namespaces by ordinary users. If you see `unshare: write failed /proc/self/uid_map: Operation not permitted`, that restriction is the likely cause. On a **disposable lab VM only**, turn it off until the next reboot with `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`. (`sysctl` changes a running kernel setting.) [bugs.launchpad.net](https://bugs.launchpad.net/bugs/2046477)

**Step 1: a new user namespace with no map.**

```text
alice$ mkdir -p ~/userns-lab && cd ~/userns-lab
alice$ unshare --user
$ id
uid=65534(nobody) gid=65534(nogroup) groups=65534(nogroup)
$ exit
```

**Why:** the new namespace has its own ID numbering, but nothing yet says how its numbers relate to the host's. The kernel shows a stand-in number, **65534** ("nobody"), for any ID it cannot translate.

**Step 2: a new user namespace with a map.**

```text
alice$ unshare --user --map-root-user
# id
uid=0(root) gid=0(root) groups=0(root),65534(nogroup)
# cat /proc/self/uid_map
         0       1000          1
# cat /proc/self/gid_map
         0       1000          1
```

**Why:** a **UID map** is the translation table. Each line has three numbers:

| First ID inside | First ID on the host | How many IDs in a row |
| --- | --- | --- |
| `0` | `1000` | `1` |

So "inside UID 0 is host UID 1000, and that is the only UID translated". The GID map does the same for groups. Any other groups Alice belongs to have no translation, so they appear as `nogroup`.

**Step 3: create a file and look from both sides.**

```text
# touch note.txt
# ls -l note.txt
-rw-rw-r-- 1 root  root  0 Dec 24 10:00 note.txt
# exit
alice$ ls -l note.txt
-rw-rw-r-- 1 alice alice 0 Dec 24 10:00 note.txt
```

**Why:** there is one file with one stored owner, host UID 1000. Inside, `ls` translates 1000 back to 0 and prints `root`. Outside, no translation is needed.

**Step 4: try two things only the real root may do.**

```text
alice$ unshare --user --map-root-user
# cat /etc/shadow
cat: /etc/shadow: Permission denied
# hostname lab
hostname: you must be root to change the host name
# exit
```

**Why:** the file and the machine's hostname both belong to the host. For them, this shell is just UID 1000.

#### The same thing as a picture

```mermaid
flowchart TD
    A["Process inside: I am UID 0"] -->|"uid_map line: 0 1000 1"| B["Kernel identifies it as host UID 1000"]
    B --> C{"Does the target belong to this user namespace?"}
    C -->|"Yes: file with mapped owner and group, or a namespace it created"| D["Root powers apply"]
    C -->|"No: host root's files, host hostname, host network, system clock"| E["Only what host UID 1000 could already do"]
```

#### The rule

**1. Translate.** For a map line (`inside_start`, `host_start`, `count`), an inside ID $u$ is covered when

$$
\text{inside\_start} \le u < \text{inside\_start} + \text{count}
$$

and then

$$
\text{host ID} = \text{host\_start} + (u - \text{inside\_start})
$$

An ID covered by no line is **unmapped**.

**2. Check.** The kernel stores file ownership and checks permissions in host terms. The inside number is a local name.

**3. Scope.** Root inside has root powers only over:

- files whose owner **and** group are both mapped into the namespace
- other namespaces created within this user namespace (each namespace records which user namespace owns it)

Everywhere else, it can do only what its host identity could do. This is **root inside, unprivileged outside**.

### First-Principles Mechanism & Misconceptions

#### Why the hostname behaves this way

Step 4 failed because the shell still used the host's hostname namespace, which is owned by the host's original user namespace. Now ask for a user namespace **and** a new UTS (hostname) namespace together:

```text
alice$ unshare --user --map-root-user --uts
# hostname lab
# hostname
lab
# exit
```

This succeeds. The new UTS namespace is owned by Alice's new user namespace, so her inside-root has power over it. The host's name is unchanged.

This is why an unprivileged user can build mount, PID and network namespaces, provided a user namespace is created with them or first.

#### Misconception 1: "Root inside a user namespace has root power over the whole host"

- **Predict:** if this were true, Step 4's `cat /etc/shadow` would print the file.
- **Refute:** it printed `Permission denied`, although `id` said `uid=0`.
- **Repair:** `id` reports the *local name*. Power depends on the host identity and on who owns the target.

#### Misconception 2: "Without a user namespace, container root is still unrelated to host root"

A container is a host process. Having private mounts, PIDs or hostname does not change its user ID.

> [!question] Predict  
> You run the command below. It creates a new UTS namespace but **no** user namespace. What does the map show, and who owns the file on the host?
>
> 
>
```text
alice$ sudo unshare --uts sh -c 'cat /proc/self/uid_map; touch made_by_uts'
alice$ ls -ln made_by_uts
```

> [!check]- Answer & Why
>
> 
>
```text
         0          0 4294967295
-rw-r--r-- 1 0 0 0 Dec 24 10:05 made_by_uts
```
>
> (`ls -ln` prints ID numbers instead of names.)
>
> The map says every ID equals the same ID on the host. Inside UID 0 **is** host UID 0, so the file is owned by real root.

**Repair:** UID 0 in a container without a user namespace is the host's UID 0. Other restrictions may limit what it can reach, but they do not change who it is. If a host directory containing sensitive files is made visible inside, that process accesses them as root. Docker's default setup does not use a user namespace.

#### Boundary conditions

| Situation | What happens |
| --- | --- |
| You want to change a map later | Not possible. Each map of a namespace can be written only once. |
| An ordinary user writes a map directly | Only one line of length 1, for their own ID. |
| Software needs several UIDs | A trusted helper program (`newuidmap`) writes a range, limited to the IDs reserved for you in `/etc/subuid`. |
| A host file is readable by everyone | Inside-root can read it, because any user can. |
| A host group of yours grants access | The access still works, even though the group displays as `nogroup`. |
| Your own private files | Inside-root can reach them. It is *you*, so this does not protect your data from the program. |
| A kernel bug | The namespace may not contain it, because the kernel is shared with the host. |

### Contrasting Cases

#### Same words, different reach

| How the shell was started | `uid_map` | New file's host owner | Reads `/etc/shadow`? | `hostname lab` |
| --- | --- | --- | --- | --- |
| A: `unshare -U -r` | `0 1000 1` | 1000 | No | Fails |
| B: `unshare -U -r -u` | `0 1000 1` | 1000 | No | Changes a private name |
| Non-example: `sudo unshare -u` | `0 0 4294967295` | **0** | **Yes** | Changes a private name |

`-U`, `-r` and `-u` are short for `--user`, `--map-root-user` and `--uts`. All three shells say `uid=0`. B and the non-example even treat `hostname` alike. The **map** tells them apart.

#### Worked Example: a range of IDs

A web server starts as root, then switches to UID 33 to serve requests. With the map `0 1000 1`, UID 33 does not exist, so the switch fails. Rootless container tools (run by ordinary users) typically build a two-line map:

```text
0     1000        1
1   100000    65536
```

Who owns, on the host, a file created by inside UID 33?

1. **Find the line.** Line 1 covers only 0. Line 2 covers 1 through 65536, so it includes 33.
2. **Find the offset.** $33 - 1 = 32$.
3. **Add it to the host start.** $100000 + 32 = 100032$.

The file belongs to host UID **100032**, which in a well-configured system is no real person's account. Inside-root also has root powers over that file, provided its group is mapped too.

#### Faded Example

> [!question] Complete the missing steps  
> Bob has UID 2000. His namespace's UID map is:
>
> 
>
```text
0     2000        1
1   200000    65536
```
>
> (a) Inside UID 999 creates a file. Line 2 applies and the offset is $999 - 1 = 998$. Host owner = ____
>
> (b) A host file is owned by UID 200004. Inside, its owner appears as ____
>
> (c) A host file is owned by UID 0. Inside, its owner appears as ____
>
> (d) Inside-root runs `chown 70000 data.txt` (give the file to UID 70000). Result: ____

> [!check]- Answer & Why  
> (a) **200998**, from $200000 + 998$.
>
> (b) **5**. Run the translation backwards: offset $200004 - 200000 = 4$, then $1 + 4 = 5$.
>
> (c) **65534 (`nobody`)**. No line covers host UID 0. The stored owner is still 0; only the display uses the stand-in.
>
> (d) **It fails with `Invalid argument`.** The map covers inside IDs 0 through 65536. UID 70000 has no host equivalent, so the kernel has no owner it could store.

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Explain in your own words how one shell can report `uid=0`, create files owned by Alice, and still be refused `/etc/shadow`.

> [!check]- Answer & Why  
> A complete answer has three links:
>
> 1. The UID map says inside 0 means host 1000.
> 2. The kernel stores ownership and checks access using the host ID, so new files belong to Alice.
> 3. Root powers inside cover only things belonging to the namespace. `/etc/shadow` has an unmapped owner, so the request is judged as ordinary UID 1000.

> [!question] 2. Discrimination  
> Three shells each say `uid=0`. Their UID maps (GID maps match) are:
>
> - P: `0 0 4294967295`
> - Q: `0 1000 1`
> - R: `0 500000 65536`
>
> Each creates a file in a directory anyone may write to. For each, give the file's host owner. Which can read a file owned by host UID 1000 and group 1000, with permissions `rw-------`?

> [!check]- Answer & Why
>
| Shell | Host owner of new file | Reads the private file? | Why |
| --- | --- | --- | --- |
| P | 0 | Yes | It is the real root. |
| Q | 1000 | Yes | It is host UID 1000, the file's owner. |
| R | 500000 | No | R covers host IDs 500000 to 565535. UID 1000 is outside, so no root powers apply, and the file gives others no access. |
>
> Q succeeds because of *who it is on the host*, not because it is called root.

> [!question] 3. Novel transfer  
> Alice runs `unshare --user --map-root-user --net`. Predict success or failure for each, and say why:
>
> - (a) create a veth pair (a virtual cable with two interface ends) inside
> - (b) move one end into the host's network namespace
> - (c) start a server on port 80 inside (ports below 1024 normally require root)

> [!check]- Answer & Why  
> (a) **Succeeds.** The new network namespace is owned by her new user namespace.
>
> (b) **Fails with `Operation not permitted`.** This changes the host's network, which her inside-root has no power over.
>
> (c) **Succeeds**, on the private port 80 of the new namespace. With no connection to the host, host clients cannot reach it. An unprivileged user can build a network here but cannot, by these steps alone, plug it into the host's.

> [!question] 4. Spiral link: files and directories  
> The directory `shared/` is owned by Alice with permissions `rwxr-xr-x`. Inside it, `report.txt` is owned by host root (UID 0, GID 0) with `rw-r--r--`.
>
> From `unshare --user --map-root-user`, can she (a) read it, (b) edit its contents, (c) change its permissions, (d) delete it?

> [!check]- Answer & Why  
> (a) **Yes.** The "others" read bit allows any user.
>
> (b) **No.** She is not the owner on the host, "others" have no write bit, and root powers skip files with unmapped owners.
>
> (c) **No.** Only the owner, or a root with power over the file, may change permissions.
>
> (d) **Yes.** Deleting removes a name from the *directory*, so it needs write and execute permission on `shared/`. Alice owns that directory. Ordinary file rules still apply in full.

### Retention Anchors

**Primitives**

- **User namespace:** a private numbering of users and groups, with its own scope for root powers.
- **UID/GID map:** `inside-start host-start count`.
- **Unmapped ID:** displays as 65534 (`nobody`/`nogroup`).

**Causal edges**

- Map translates inside ID → host ID → that host ID owns new files.
- Target belongs to the namespace → inside-root powers apply.
- Target belongs to the host → only the host user's ordinary rights apply.
- New user namespace plus another new namespace → inside-root has power over that new one.

**Refuted**

- ✗ "Inside-root is host root." With map `0 1000 1`, it is host UID 1000.
- ✗ "Container root is automatically separate from host root." Without a user namespace, it *is* host UID 0.

**One-line test:** when a shell says `root`, read `/proc/self/uid_map` before believing what that means.
