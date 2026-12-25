## Users, Groups, and Permission Checks

### Advance Organizer

**Goal.** Given the ID numbers of a process and one line of `ls -l` output, you will predict whether **read**, **write**, or **execute** (run as a program) succeeds. You will then write the command that tightens the file's permissions.

**Prerequisite refresher (ch00.it01).** A process is a running program with a process ID, and it asks the kernel to touch files by making system calls.

**When this procedure applies.** Use it whenever you need to know which processes on a Linux machine can see or change a file, such as a configuration file holding a password, or a script that another user runs.

**Scope.** Every file in this unit is an ordinary file (not a folder) that the process can already reach.

Three new ideas carry the unit:

| Idea | Plain meaning |
| --- | --- |
| Numeric user and group IDs | Numbers the kernel uses to record who a process runs as and who a file belongs to |
| Owner, group, and other permission bits | Nine on/off switches on each file |
| Root (UID 0) | The user number that skips most of these switches |

> [!question] Entry Prediction  
> A process is running as the user `mara`, who belongs to the group `devs`. It tries to **write** to this file:
>
> 
>
```
-r--rw-rw- 1 mara devs 42 Dec 25 08:00 notes.txt
```
>
> The group `devs` can write, everyone else can write, and Mara is in `devs`. Does the write succeed?

> [!check]- Answer & Why  
> **No.** Mara owns the file, so the kernel looks **only** at the owner's three characters, `r--`. There is no `w` there. The kernel does not go on to try the group or "everyone else" characters.
>
> Mara can still change the permissions, because she is the owner, and then write. That takes a separate, deliberate step. The write attempt itself fails with "Permission denied."

### Conceptual Why + Worked Example

#### The kernel compares numbers

Every user has a **user ID (UID)** and every group (a named set of users) has a **group ID (GID)**. Both are whole numbers. Each process carries these numbers, and you can read them through `/proc`:

```
$ grep -E '^(Uid|Gid|Groups):' /proc/4182/status
Uid:    1001    1001    1001    1001
Gid:    1001    1001    1001    1001
Groups: 1001 2000
```

The command prints only the three lines that matter here.

- `Uid` and `Gid` each show four copies of the ID for different internal purposes. In ordinary processes all four match. When they differ, file checks use the fourth, which nearly always equals the second (called the **effective** ID).
- `Groups` shows the extra groups the process belongs to. These are called **supplementary groups**, and they count just as much as the `Gid` line.

A process started by another process receives a copy of its starter's IDs.

#### Where names come from

Each file stores one owner UID and one group GID, as numbers. Names are a translation for humans, taken from plain-text configuration files:

```
# a line from /etc/passwd   (name : x : UID : GID : ...)
mara:x:1001:1001:Mara:/home/mara:/bin/bash

# a line from /etc/group    (name : x : GID : member names)
devs:x:2000:mara
```

`ls -l` looks up the names for you. `ls -ln` (the `n` means numeric) shows what is really stored:

```
$ ls -l db.conf
-rw-rw-rw- 1 priya devs 88 Dec 25 09:00 db.conf
$ ls -ln db.conf
-rw-rw-rw- 1 1500  2000 88 Dec 25 09:00 db.conf
```

**Misconception to drop:** "the kernel checks usernames." It compares numbers. If two computers give the number 1001 to different names, a file owned by 1001 belongs to whichever user holds 1001 on the computer reading it.

#### Reading the ten characters

Take `-rw-r-----` and cut it into four pieces:

| Position | Characters | Meaning |
| --- | --- | --- |
| 1 | `-` | Type: `-` is an ordinary file, `d` is a folder (directory) |
| 2 to 4 | `rw-` | **Owner** bits: the file's UID |
| 5 to 7 | `r--` | **Group** bits: the file's GID |
| 8 to 10 | `---` | **Other** bits: everyone else |

Each group of three is always in the order `r`, `w`, `x`. A letter means the switch is on, and `-` means it is off. The nine switches together are called the file's **mode**.

#### The check: pick one class, then stop

When a process makes the system call to open or run a file, the kernel picks **exactly one** of the three classes. The first match wins.

```mermaid
flowchart TD
    A["Process asks to read, write, or run a file"] --> B{"Process UID is 0?"}
    B -- yes --> R{"Asking to run it?"}
    R -- no --> Y["Allowed"]
    R -- yes --> X{"Is any x switched on?"}
    X -- yes --> Y
    X -- no --> N["Denied"]
    B -- no --> C{"Process UID equals file UID?"}
    C -- yes --> D["Use owner bits only"]
    C -- no --> E{"File GID in Gid or Groups?"}
    E -- yes --> F["Use group bits only"]
    E -- no --> G["Use other bits only"]
    D --> H{"Needed letter present?"}
    F --> H
    G --> H
    H -- yes --> Y
    H -- no --> N
```

The classes are never added together. This is why a file with mode `-rw----r--` can be read by a stranger but **not** by a member of the file's group: the member matches the group class, finds `---`, and the check ends there.

#### Root is a number

The user with **UID 0** is called **root**. On an ordinary Linux system, root can read and write a file whatever its mode says. To run a file, root needs at least one `x` switched on somewhere in the nine.

The power belongs to the number 0. A user *named* `admin` with UID 0 is root. A user named `root` with UID 1000 is an ordinary user. Membership in group 0 does not make a process root.

#### Writing a mode as three digits

Give each letter a value: `r` = 4, `w` = 2, `x` = 1. Add within each class.

| Letters | Sum | Digit |
| --- | --- | --- |
| `rwx` | $4+2+1$ | 7 |
| `rw-` | $4+2$ | 6 |
| `r-x` | $4+1$ | 5 |
| `r--` | $4$ | 4 |
| `---` | nothing on | 0 |

Two commands change a file's protection:

- `chmod` changes the mode. Only the file's owner or root may run it. Having `w` on a file does **not** allow you to change its mode.
- `chown` changes the owner and group (`chown UID:GID file`). Giving a file to a different user requires root.

#### Worked example: a password file

**Situation.** `db.conf` holds a database password. The background program that uses it is process 4182, shown earlier (UID 1001, groups 1001 and 2000).

```
-rw-rw-rw- 1 1500 2000 88 Dec 25 09:00 db.conf
```

**Requirement.** The maintainer (UID 1500) reads and edits it. The program only reads it, through group 2000. Nobody else gets any access.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Get the process numbers | UID 1001; groups 1001, 2000 | These are what the kernel compares |
| 2. Get the file numbers | UID 1500, GID 2000 | `ls -ln` avoids being misled by names |
| 3. Root? | No, 1001 is not 0 | Root would skip the class rules |
| 4. Pick the class | 1001 ≠ 1500, but 2000 is in `Groups`, so **group** | First match wins |
| 5. Read that class | `rw-`: read yes, write yes, run no | Other classes are ignored |
| 6. Compare with the requirement | The program can write (too much). Every other user can read and write (far too much) | A stranger could copy or replace the password |
| 7. Build the digits | Owner `rw-` = 6, group `r--` = 4, other `---` = 0 | Translate each sentence of the requirement into one digit |

The command, run by UID 1500 or root:

```
chmod 640 db.conf
```

An equivalent form spells out the classes, where `u` is the owner, `g` the group, and `o` other:

```
chmod u=rw,g=r,o= db.conf
```

**Verify** by looking at the new line and repeating the check for each kind of process:

```
-rw-r----- 1 1500 2000 88 Dec 25 09:00 db.conf
```

| Process | Class | Read | Write |
| --- | --- | --- | --- |
| UID 1500 | owner | yes | yes |
| UID 1001, in group 2000 | group | yes | **no** |
| UID 3333, not in group 2000 | other | **no** | **no** |

Checking the users who should be **refused** matters as much as checking the ones who should succeed. A mode of 666 would pass every "can it read?" test.

### Faded Example

> [!question] Fill in the blanks  
> `rotate.sh` is a script (a text file of shell commands):
>
> 
>
```
-rwxrwxrwx 1 1002 3000 210 Dec 25 09:30 rotate.sh
```
>
> Three processes exist:
>
| Process | UID | All group IDs |
| --- | --- | --- |
| A | 1002 | 1002, 3000 |
| B | 1007 | 1007, 3000 |
| C | 1010 | 1010 |
>
> **Requirement:** the owner can read, edit, and run it. Group 3000 can read and run it. Nobody else gets access.
>
> 1. A uses the **owner** class. (Given, because $1002 = 1002$.)
> 2. B uses the ______ class, because ______.
> 3. Right now, can C change the script? ______
> 4. The command is `chmod ______ rotate.sh`, and the new first ten characters are ______.
> 5. After the change, can B write? Can C read?
> 6. Can B run the `chmod` command itself? ______

> [!check]- Answer & Why  
> 2. **Group.** 1007 is not the owner, and 3000 is among B's group IDs.  
> 3. **Yes.** C matches "other", which currently has `rwx`. Anyone could add commands that A or B later runs under their own IDs.  
> 4. `chmod 750 rotate.sh`, giving `-rwxr-x---`. Owner $4+2+1=7$, group $4+1=5$, other 0.  
> 5. **B cannot write** (group is `r-x`). **C cannot read** (other is `---`).  
> 6. **No.** B is neither the owner nor root. Group membership never grants the right to change a mode.

### Boundary Conditions & Failure Modes

The nine bits answer one question at one moment. These cases change the answer or limit what it tells you.

| Situation | What happens | What to do |
| --- | --- | --- |
| The line starts with `d` | `r`, `w`, `x` mean different things for folders | Do not apply the file meanings |
| Deleting or renaming a file | Decided by the permissions of the folder holding it | A file with no `w` is not safe from removal |
| The file is already open | Tightening the mode does not take back access the process already has | Restart that process, and replace any secret that was exposed |
| A user was just added to a group | Processes already running keep their old group numbers | Start a new login or restart the program |
| Running a script | The shell must **read** the file as well as run it, so `--x` is not enough | Grant `r` and `x` together |
| Removing `x` from a script | Anyone with `r` can still run it with `sh script.sh`, which only reads it | Remove `r` to stop them using this copy |
| `s` appears where `x` would be | A special switch: the program can run with the file owner's or group's ID instead of the caller's | Treat it as a warning to investigate, especially if the owner is UID 0 |
| `+` appears after the ten characters | Extra per-user or per-group rules exist | Inspect them with `getfacl`; the nine bits are not the full story |

Passing this check does not guarantee success. Linux has other protections that can still refuse an action. Root's ability to skip the bits can also be trimmed, so "UID 0" describes the ordinary default.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A process shows:
>
> 
>
```
Uid:    998    998    998    998
Gid:    998    998    998    998
Groups: 998 4000
```
>
> It sees these files (`ls -ln`):
>
> 
>
```
-r--rw-r-- 1  998 4000 120 Dec 25 10:00 token.txt
-rw----rw- 1 1200 4000 300 Dec 25 10:00 app.log
-rw-r--rwx 1    0 5000  64 Dec 25 10:00 hook.sh
```
>
> 1. Can it **write** `token.txt`? Can it **read** `app.log`? Can it **write** `hook.sh`?
> 2. Root runs `hook.sh` every night. Why does your answer about `hook.sh` matter?
> 3. Write commands meeting these requirements, and say who can run each one:
>    - `token.txt`: the owner reads; nobody else gets anything.
>    - `app.log`: the owner reads and writes; group 4000 only writes; others get nothing.
>    - `hook.sh`: the owner reads, writes, and runs; group 5000 only reads; others get nothing.

> [!check]- Answer & Why  
> **1.**
>
> - `token.txt`: **no write.** The process is the owner, so only `r--` applies. The group's `rw-` is irrelevant.
> - `app.log`: **no read.** The process is not the owner but is in group 4000, so `---` applies. Strangers can read it while this process cannot.
> - `hook.sh`: **yes, it can write.** It is not UID 0, not the owner, and not in group 5000, so other (`rwx`) applies.
>
> **2.** Process 998 can put any command into `hook.sh`, and root will run it that night with UID 0. An ordinary user's write access becomes control with root's power. The file being *owned* by root gives no protection when others can write it.
>
> **3.**
>
| Command | Result | Who can run it |
| --- | --- | --- |
| `chmod 400 token.txt` | `-r--------` | UID 998 (owner) or root |
| `chmod 620 app.log` | `-rw--w----` | UID 1200 or root |
| `chmod 740 hook.sh` | `-rwxr-----` | root only |
>
> Process 998 cannot run the last two, because it does not own those files. For `hook.sh`, also **inspect the contents** before the next nightly run. Fixing the mode does not undo edits already made.

> [!question] Transfer: a disk moves to another computer  
> On computer A, the user `ci` has UID 1001 and owns this file:
>
> 
>
```
-rw------- 1 ci ci 64 Dec 25 11:00 secrets.env
```
>
> The disk is moved to computer B, where UID 1001 (and GID 1001) belongs to a user named `guest`.
>
> 1. What names will `ls -l` show on B, and can `guest`'s processes read the file?
> 2. Why is tightening the mode not enough, and what command fixes it? UID 1500 is the intended owner.
> 3. B also has a user named `root2` with UID 0. Do the mode bits stop that user from reading it?

> [!check]- Answer & Why  
> **1.** It shows `guest guest`, and **yes**, they can read it. The file stores 1001, not `ci`. B translates 1001 using its own configuration files.
>
> **2.** `guest` is the owner as far as the kernel is concerned. Even `chmod 000` would fail to hold, because an owner can switch the bits back on. Change the numbers instead, as root:
>
> 
>
```
chown 1500:1500 secrets.env
```
>
> The mode stays `600`, which now protects the file for UID 1500. If `guest` may have read it already, replace the secrets inside.
>
> **3.** **No.** The name `root2` is irrelevant. UID 0 is root and can read the file.

### Retention Anchors

**Decision triggers**

- "Can this process touch this file?" Collect the process's UID and all its GIDs, then run `ls -ln`.
- Then ask in order: **UID 0? Owner? Group? Otherwise other.**
- "Tighten this file." Write one sentence each for owner, group, and other, turn each into a digit, then `chmod`.

**Invariants (always true for the basic mode check)**

- The kernel compares numbers, not names.
- For a non-root process, exactly one class applies.
- Only the owner or root can change a mode.
- UID 0 reads and writes regardless of the bits.

**Common error traps**

- Adding the classes together ("the owner also gets the group's rights").
- Assuming "other" is the weakest class. It can be more generous than owner or group.
- Judging safety by the owner's name, especially "it's owned by root", while others have `w`.
- Testing only that the right process succeeds, never that the wrong one fails.
- Believing `chmod` takes back access or secrets that were already obtained.
