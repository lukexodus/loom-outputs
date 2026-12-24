## One Directory Tree, Users, and Permissions

### Advance Organizer

**Where you are:** Chapter 0, Unit 2. In the last unit (A Disposable Linux Lab and the Shell) you built a lab machine you can snapshot and restore, and learned to run commands in it.

**The problem this solves:** a program on a server fails with `Permission denied`, although the file it wants looks readable. By the end of this unit you can predict that failure from two pieces of evidence: the output of `ls -l`, and the user's ID numbers.

**Three ideas, in order:**

1. Every file has a path in one tree.
2. Every user is a number.
3. Three kinds of permission bit (read, write, execute) decide what that number may do.

> [!question] Entry Prediction  
> A user named `erin` **owns** a file, and the file says its owner may read and write it. The file sits in a folder that belongs to someone else. That folder gives `erin` no permissions at all.
>
> Can `erin` read her own file? Commit to yes or no, and to one reason, before opening the answer.

> [!check]- Answer & Why  
> **No.** To reach a file, Linux must pass through every folder on the way to it, and each folder has its own permission check. The file's settings are never consulted if an earlier folder refuses. You will run this exact case below.

---

### Concrete-to-Abstract Model

#### 1. One tree, and paths through it

Here is part of the lab you are about to build. A **directory** is what desktop systems call a folder.

```mermaid
flowchart TD
    R["/"] --> E["etc/"]
    R --> S["srv/"]
    S --> L["lab/"]
    L --> P["reports/"]
    P --> Q["q4.txt"]
    E --> H["hostname"]
```

Linux has **one** tree, starting at `/`, called the *root directory*. There are no separate drive letters such as `C:` and `D:`. An extra disk is **mounted**, meaning attached so that its contents appear at some directory inside this same tree.

A **path** is the route to an item:

| Kind | Example | Starts from |
| --- | --- | --- |
| Absolute path | `/srv/lab/reports/q4.txt` | `/`, because it begins with a slash |
| Relative path | `reports/q4.txt` | your current directory (here, `/srv/lab`) |

In a path, `.` means "this directory" and `..` means "the directory above".

#### 2. Users are numbers

Each user has a **UID** (user ID number). Each **group**, a named set of users, has a **GID** (group ID number). A user has one primary group and may belong to more.

```text
$ id dana
uid=1501(dana) gid=1501(dana) groups=1501(dana),1600(ops)
```

Read this as: UID 1501, primary GID 1501, also a member of group 1600. The words in parentheses are labels for people. **The kernel decides using the numbers.**

UID 0 is the **superuser**, conventionally named `root`. (This is a different "root" from the root directory `/`.) The command `sudo` runs one command as root, and `sudo -u dana` runs one command as `dana`.

#### 3. Reading one line of `ls -l`

```text
-rw-r----- 1 erin ops 3 Dec 24 13:58 q4.txt
│└┬┘└┬┘└┬┘   └─┬┘ └┬┘
│ │  │  │      │   └── owning group (stored as a GID)
│ │  │  │      └────── owning user (stored as a UID)
│ │  │  └───────────── others: everyone else     ---
│ │  └──────────────── group members             r--
│ └─────────────────── owner                     rw-
└───────────────────── type: - ordinary file, d directory
```

The columns holding `1` and `3` (a link count and the size) do not affect permissions.

The same letters mean different things on files and directories:

| Bit | On a file | On a directory |
| --- | --- | --- |
| `r` read | view the contents | list the names inside |
| `w` write | change the contents | add, remove, or rename entries (also needs `x`) |
| `x` execute | run it as a program | **search**: pass through it and reach an item by name |

A `-` means that permission is absent.

You will also see permissions written as three digits. Add `r = 4`, `w = 2`, `x = 1` for each of owner, group, others. So `rw- r-- ---` is `640`, and `rwx r-x ---` is `750`.

#### 4. The invariant

An **invariant** is a rule that holds every time. First, the kernel picks **exactly one** set of three bits for you:

```mermaid
flowchart TD
    A{"Is your UID the owner's UID?"}
    A -- yes --> O["Use OWNER bits only"]
    A -- no --> B{"Is any of your GIDs the item's GID?"}
    B -- yes --> G["Use GROUP bits only"]
    B -- no --> T["Use OTHERS bits only"]
```

It stops at the first match. If the owner bits refuse you, it does **not** go on to try the group or others bits.

Then it walks the path, for any user other than root:

```mermaid
flowchart TD
    S["Request on an absolute path"] --> D{"Next directory: x in your set?"}
    D -- "no" --> N["Permission denied"]
    D -- "yes, more directories" --> D
    D -- "yes, that was the last" --> F{"Target: needed bit in your set?"}
    F -- "no" --> N
    F -- "yes" --> Y["Allowed"]
```

The set is picked again **for every item**. You can be "others" on one directory and "owner" on the file inside it.

---

### Worked -> Faded Practice + Misconception Repair

Take a snapshot of your lab VM first. The outputs below were captured on Ubuntu 24.04. Your dates will differ, and where `vm` appears you will see your machine's name.

#### Worked example: two users, one file

**Step 1. Create a group and two users.** `dana` joins `ops`; `erin` does not. (`-u` sets the UID, `-U` makes a group with the user's name, `-G` adds extra groups, `-M` skips making a home directory.)

```bash
sudo groupadd -g 1600 ops
sudo useradd -M -u 1501 -U -G ops dana
sudo useradd -M -u 1502 -U erin
```

**Step 2. Build the tree.** `chown user:group` sets who owns an item, and `chmod` sets its bits. Copying `/etc/hostname` is just an easy way to get a file with some text in it.

```bash
sudo mkdir -p /srv/lab/reports
sudo cp /etc/hostname /srv/lab/reports/q4.txt
sudo chmod 755 /srv/lab
sudo chown root:ops /srv/lab/reports
sudo chmod 750 /srv/lab/reports
sudo chown erin:ops /srv/lab/reports/q4.txt
sudo chmod 640 /srv/lab/reports/q4.txt
```

**Step 3. Look at every item on the path.** `namei -l` prints one permission line per step.

```text
$ namei -l /srv/lab/reports/q4.txt
f: /srv/lab/reports/q4.txt
drwxr-xr-x root root /
drwxr-xr-x root root srv
drwxr-xr-x root root lab
drwxr-x--- root ops  reports
-rw-r----- erin ops  q4.txt
```

**Step 4. Trace `dana` reading the file** (UID 1501, GIDs 1501 and 1600).

| Item | Which set, and why | Needed | Has | Result |
| --- | --- | --- | --- | --- |
| `/`, `srv`, `lab` | others: not owner, not in group `root` | `x` | `r-x` | pass |
| `reports` | group: she is in `ops` | `x` | `r-x` | pass |
| `q4.txt` | group: owner is `erin`, but group is `ops` | `r` | `r--` | **allowed** |

**Step 5. Same user, now writing.** The walk is identical. Only the last row changes: writing needs `w`, and the group set is `r--`.

```text
$ sudo -u dana cat /srv/lab/reports/q4.txt
vm
$ sudo -u dana cp /etc/hostname /srv/lab/reports/q4.txt
cp: cannot create regular file '/srv/lab/reports/q4.txt': Permission denied
```

**Step 6. Trace `erin` reading her own file** (UID 1502, GID 1502). At `reports` she is not the owner (`root`) and not in `ops`, so the others set applies: `---`. No `x`, so the walk stops there. The owner bits on `q4.txt` are never reached.

```text
$ sudo -u erin cat /srv/lab/reports/q4.txt
cat: /srv/lab/reports/q4.txt: Permission denied
```

> [!warning] Misconception: "If the file is readable, I can read it"  
> Step 6 refutes this. Read permission on the file is **necessary but not sufficient**. You also need `x` on every directory the path passes through. When you debug, check the whole path with `namei -l`, not only the last line.

#### Faded practice: a drop box

Now a directory with unusual bits. Run the setup:

```bash
sudo mkdir /srv/lab/drop
sudo chown root:ops /srv/lab/drop
sudo chmod 730 /srv/lab/drop
sudo cp /etc/hostname /srv/lab/drop/note.txt
sudo chmod 604 /srv/lab/drop/note.txt
```

```text
$ ls -ld /srv/lab/drop
drwx-wx--- 2 root ops 4096 Dec 24 13:58 /srv/lab/drop
$ ls -l /srv/lab/drop/note.txt
-rw----r-- 1 root root 3 Dec 24 13:58 /srv/lab/drop/note.txt
```

(`ls -ld` shows the directory's own line instead of its contents.) The directories above `drop` are the same as before, and `dana` and `erin` pass them.

> [!question] Fill in the set and the result for each request before running anything
>
| Request | Set used on `drop` | Set used on `note.txt` | Allowed? |
| --- | --- | --- | --- |
| `dana` lists `drop` with `ls` | ? | not needed | ? |
| `dana` reads `drop/note.txt` | ? | ? | ? |
| `dana` creates `drop/new.txt` | ? | not needed | ? |
| `erin` reads `drop/note.txt` | ? | ? | ? |

> [!check]- Answer & Why
>
| Request | `drop` | `note.txt` | Result |
| --- | --- | --- | --- |
| `dana` lists | group `-wx` | not needed | **Denied**: listing names needs `r` |
| `dana` reads | group `-wx` | others `r--` | **Allowed**: `x` lets her reach a name she already knows |
| `dana` creates | group `-wx` | not needed | **Allowed**: adding an entry needs `w` and `x` |
| `erin` reads | others `---` | never reached | **Denied** at the directory |
>
> Confirm it:
>
> 
>
```bash
sudo -u dana ls /srv/lab/drop
sudo -u dana cat /srv/lab/drop/note.txt
sudo -u dana touch /srv/lab/drop/new.txt
sudo -u erin cat /srv/lab/drop/note.txt
```
>
> `touch` creates an empty file and prints nothing when it succeeds. The key distinction: **`r` on a directory reveals names; `x` lets you use them.**

#### Misconception: "Linux recognizes users by name"

Test it. Give `dana` a private file, delete her account, then give her old number to a new person.

```bash
sudo cp /etc/hostname /srv/lab/memo.txt
sudo chown dana:dana /srv/lab/memo.txt
sudo chmod 640 /srv/lab/memo.txt
sudo userdel dana
```

> [!question] Predict  
> Next you will run `sudo useradd -M -u 1501 -U mallory`. Who will `ls -l` show as the owner of `memo.txt`, and can `mallory` read it?

> [!check]- Answer & Why  
> `mallory` is shown as owner and **can read it**.
>
> 
>
```text
$ ls -l /srv/lab/memo.txt        # after userdel
-rw-r----- 1 1501 1501 3 Dec 24 13:58 /srv/lab/memo.txt
$ sudo useradd -M -u 1501 -U mallory
$ ls -l /srv/lab/memo.txt
-rw-r----- 1 mallory mallory 3 Dec 24 13:58 /srv/lab/memo.txt
$ sudo -u mallory cat /srv/lab/memo.txt
vm
```
>
> The file stores **1501**, not "dana". `ls` looks up a name for the number each time it prints; `ls -ln` shows the raw numbers. So reusing a UID hands the new account the old account's files.

#### Root: bypasses most checks, not all

Make a copy of the `whoami` program, which prints the current user's name, with no `x` bit anywhere. (`env` simply launches the program here, giving a clear error message.)

```bash
sudo cp /usr/bin/whoami /srv/lab/whoami
sudo chmod 644 /srv/lab/whoami
```

> [!question] Predict  
> Can root run `sudo env /srv/lab/whoami`? What if you first run `sudo chmod u+x /srv/lab/whoami`, which adds `x` for the owner (`u`) only? After that change, can `erin` run it?

> [!check]- Answer & Why
>
> 
>
```text
$ sudo env /srv/lab/whoami        # mode 644
env: '/srv/lab/whoami': Permission denied
$ sudo chmod u+x /srv/lab/whoami
$ sudo env /srv/lab/whoami        # mode 744
root
$ sudo -u erin env /srv/lab/whoami
env: '/srv/lab/whoami': Permission denied
```
>
> Root may run an ordinary file only if **at least one** of the three `x` bits is set. This stops a plain data file from being run by accident. `erin` is in the others set (`r--`), so she is still refused.

| Situation | Does root get through? |
| --- | --- |
| Read or write a file whose bits are `000` | Yes |
| Enter or change a directory whose bits are `000` | Yes |
| Run a file with no `x` bit at all | **No** |
| Write to a disk mounted read-only | **No** |
| Change a file flagged *immutable* (a separate "do not change" flag) | **No**, until the flag is removed |

#### Where this model stops

The rwx model is the first layer, not the whole story.

- **Access control lists (ACLs)** are extra per-user or per-group rules. A `+` after the permission letters in `ls -l` signals them, and then the nine bits alone can mislead you.
- **Security modules** such as AppArmor or SELinux are additional kernel rule sets that can refuse what the bits allow.
- **Relative paths** are checked from your current directory downward. Directories above it are not checked again.
- **Sticky bit:** in shared directories such as `/tmp` (shown as a final `t`), having `w` and `x` is not enough to remove another user's file.
- **Owners can change bits:** the owner of an item may `chmod` it without having `w` on it, provided they can reach it.
- **New group membership** applies to new logins, not to sessions already open.
- **Restricted root:** some environments, including many containers (covered later), remove some of UID 0's powers.

---

### Exit Check (Production & Transfer)

Answer without scrolling up or running commands.

> [!question] 1. Explain the cause  
> A teammate says: "The config file is `-rw-r--r--`, so every user can read it. The `Permission denied` must be a bug." In three or four sentences, explain why this reasoning fails, and name the command you would run to find the real cause.

> [!check]- Answer & Why  
> A good answer contains these links:
>
> - The file's bits only govern the last step of the path.
> - The kernel first requires `x` on every directory along an absolute path, choosing one permission set per directory from the user's UID and GIDs.
> - A single directory without `x` for that user produces the same `Permission denied`, however open the file is.
> - `namei -l /full/path` shows every step; `id username` shows the numbers to compare.
>
> If you only said "check the folder", add *which bit* (`x`) and *which directories* (all of them).

> [!question] 2. Apply it to a new service  
> A web service runs as this user:
>
> 
>
```text
uid=990(web) gid=990(web) groups=990(web),1700(deploy)
```
>
> These are the items involved. `/` and `/opt` are `drwxr-xr-x root root`. Assume none of the limits in "Where this model stops" applies.
>
> 
>
```text
drwx--x--- root web    /opt/app
drwxr-x--- root deploy /opt/app/conf
-rw-r----- root web    /opt/app/conf/app.conf
-r--rw---- web  web    /opt/app/conf/local.conf
drwxr-x--- root web    /opt/app/logs
-rw-r--r-- root root   /opt/app/start          (a program)
```
>
> Predict each, with the deciding item and bit:
>
> 1. `web` reads `app.conf`.
> 2. `web` changes the contents of `local.conf`.
> 3. `web` lists `/opt/app`.
> 4. `web` creates `/opt/app/logs/today.log`.
> 5. Root runs `/opt/app/start`.
>
> Then: a teammate proposes `chmod 777` (everything for everyone) to fix the logging and startup failures. Give narrower changes that let `web` create logs and run `start`.

> [!check]- Answer & Why
>
| # | Result | Why |
| --- | --- | --- |
| 1 | **Allowed** | `x` on `app` through group `web`; `x` on `conf` through the extra group `deploy`; `r` on the file through group `web` |
| 2 | **Denied** | `web` is the owner, so only `r--` applies. The group's `rw-` is never consulted |
| 3 | **Denied** | group set on `app` is `--x`: she can pass through but cannot list |
| 4 | **Denied** | group set on `logs` is `r-x`: no `w` |
| 5 | **Denied** | no `x` bit in any set, so even root cannot run it |
>
> **Narrower fix:**
>
> 
>
```bash
sudo chmod g+w /opt/app/logs
sudo chown root:web /opt/app/start
sudo chmod 750 /opt/app/start
```
>
> The first gives group `web` (`g`) write access to the log directory only. The other two let group `web` run the program while root stays the owner, so `web` cannot rewrite the program's contents through these bits. `777` would let any user on the machine add, remove, or replace entries in that directory.
>
> **If you missed #2**, revisit "exactly one set". **If you missed #1 or #3**, revisit directory `r` versus `x`.

---

### Retention Anchors

**Core primitives**

- One tree from `/`; a path is a route through it.
- Identity = a UID plus a list of GIDs. Names are labels.
- Each item has an owner UID, a group GID, and `rwx` bits for owner, group, others.

**Causal edges**

- Your UID and GIDs → select **one** set per item: owner, else group, else others.
- `x` on every directory → lets you reach the target → then the target's bit decides.
- Directory `r` → see names. Directory `x` → use names. Directory `w` + `x` → create, delete, rename.
- Stored numbers, not names → a reused UID inherits old files.

**Boundary conditions**

- UID 0 skips most checks, but cannot run a file that has no `x` bit, write to a read-only disk, or change an immutable file while it is flagged.
- ACLs and security modules can change the answer that the nine bits suggest.

**One debugging routine:** run `id <user>`, then `namei -l <path>`, then walk from the top and stop at the first item that lacks the needed bit.
