## A Disposable Linux Lab and the Shell

### Advance Organizer

**Where this sits.** This is Unit 1 of 81, the floor under everything else. You will later run containers and production services by typing commands, so you need to know what happens after you press Enter.

**What you bring.** You can work with files and folders and install software.

**What this unit solves.** It gives you a safe place to break things, and a way to work out why a command did or did not run.

Three ideas are new:

1. **Kernel vs user space**
2. **How the shell finds and runs a program**
3. **A lab computer you can snapshot and restore**

> [!question] Entry Prediction  
> You type short commands such as `cd` (change folder) and `cat` (show a file's contents) into a program called the *shell*. To find many commands, the shell searches a list of folders.
>
> Suppose that list became empty. Would `cd` still work? Would typing `cat` still work? Write down your answer and one reason.

> [!check]- Answer & Why  
> `cd` still works. Typing the bare name `cat` fails.
>
> **Why:** `cd` is part of the shell itself, so there is nothing to search for. `cat` is a separate file stored on disk. It still exists, but the shell no longer knows where to look for it.

---

### Concrete-to-Abstract Model

#### A concrete case

You open a window, type `cat note.txt`, and press Enter. The text of the file appears. Several different things cooperated:

| Actor | What it is | Its job here |
| --- | --- | --- |
| **Terminal** | The window that shows text | Carries your keystrokes in and text out |
| **Shell** | A program that reads command lines (ours is `bash`) | Works out what your line means |
| **`cat`** | A separate program stored as a file | Reads `note.txt` and sends out its text |
| **Kernel** | The core of the operating system | Controls the disk, screen, memory and processor |

#### Kernel space and user space

The terminal, the shell and `cat` all run in **user space**, the restricted area for ordinary programs. They cannot operate the disk or other hardware directly.

The kernel runs in **kernel space**, which has full control of the machine. When an ordinary program needs a file opened or text delivered, it asks the kernel. Such a request is called a **system call**.

#### How the shell decides what to run

The shell first splits your line into **words** at the spaces: `cat` and `note.txt`. The first word names the command. The rest are handed to that command.

A **built-in** is a command the shell carries out itself. `cd` must be one: a separate program could not change which folder *your shell* is working in.

For other commands, the shell uses a setting it keeps called **PATH**: an ordered list of folders to search.

```mermaid
flowchart TD
    K["You press keys"] --> T
    subgraph US["User space: ordinary programs"]
        T["Terminal carries the text"] --> S["Shell splits the line into words"]
        S --> Q1{"Shell's own command?<br/>alias, function or built-in"}
        Q1 -- "yes" --> B["Shell does it itself"]
        Q1 -- "no" --> Q2{"Does the first word contain / ?"}
        Q2 -- "yes" --> L["Use that exact location"]
        Q2 -- "no" --> Q3{"Location already remembered?"}
        Q3 -- "yes" --> L
        Q3 -- "no" --> P{"Search PATH folders, left to right"}
        P -- "found" --> L
        P -- "not found" --> N["Report: command not found"]
        RUN["Program runs, using the other words"]
    end
    subgraph KS["Kernel space"]
        KR["Kernel"]
    end
    L -- "shell asks: start this program" --> KR
    KR --> RUN
    RUN -- "system calls: open, read, write" --> KR
    B -- "system calls when needed" --> KR
    KR --> H["Disk, screen and other hardware"]
```

(An *alias* is a nickname for a command, and a *function* is a named set of commands stored in the shell. You only need to know that they are checked early.)

> **Invariant:** The shell decides *what* to run. The kernel is what starts programs and gives them access to files and hardware.

---

### Worked -> Faded Practice + Misconception Repair

#### Build the disposable lab

A **virtual machine (VM)** is a complete pretend computer run by software inside your real one. Your real computer is the **host**. A **snapshot** is a saved state of the VM that you can return to.

We use **Multipass**, a free tool from Canonical that creates Ubuntu Linux VMs. Install it from [canonical.com/multipass](https://canonical.com/multipass). We choose Ubuntu 24.04 so that the results below match.

**On the host**, in a terminal:

```bash
multipass launch 24.04 --name lab    # create the VM
multipass shell lab                  # open a shell inside it
```

Your prompt now looks like `ubuntu@lab:~$`. **Inside the VM**:

```bash
mkdir bin                        # make a folder named bin
cp /usr/bin/cat bin/mycat        # copy the cat program under a new name
cp /etc/hostname note.txt        # make a one-line text file containing: lab
exit                             # leave the VM's shell
```

`/usr/bin/cat` is the full address of a file. `bin/mycat` means "`mycat`, inside the folder `bin`, starting from where I am now". The next unit explains these addresses.

**On the host**, save the good state:

```bash
multipass stop lab
multipass snapshot lab --name clean
multipass start lab
multipass shell lab
```

Logging in again matters. At login, Ubuntu adds your `bin` folder to PATH if that folder exists.

> **If snapshots are unavailable:** on a Mac, Multipass's Apple Virtualization option does not support them; the default option (`qemu`) does. If Multipass will not run on your computer, an Ubuntu 24.04 VM in VirtualBox also offers snapshots.

#### Worked example: trace `mycat note.txt`

First inspect the inputs to the decision:

```bash
printenv PATH     # show the search list; folders are separated by colons
type cd           # ask the shell how it would treat this name
type mycat
```

Expected results (your PATH list will be longer):

```text
/home/ubuntu/bin:...:/usr/bin:...
cd is a shell builtin
mycat is /home/ubuntu/bin/mycat
```

Now run `mycat note.txt`. It prints `lab`.

| Step | What happens | Why |
| --- | --- | --- |
| 1. Split | Words are `mycat` and `note.txt` | A space separates them |
| 2. Own command? | No | `mycat` is not an alias, function or built-in |
| 3. Contains `/`? | No | So the shell has to locate it |
| 4. Search | Finds `/home/ubuntu/bin/mycat` | `bin` is in your PATH |
| 5. Start | Shell asks the kernel to start that file | Starting programs is the kernel's job |
| 6. Work | `mycat` opens and reads `note.txt`, then writes the text | Each needs a system call |

#### See the system calls

The tool `strace` records the system calls a program makes:

```bash
strace -e trace=openat,read,write mycat note.txt
```

The important lines look like this (startup and ending lines trimmed):

```text
openat(AT_FDCWD, "note.txt", O_RDONLY) = 3
read(3, "lab\n", 131072)               = 4
write(1, "lab\n", 4)                   = 4
read(3, "", 131072)                    = 0
```

Read it line by line:

- **`openat`**: "Open `note.txt`, in the current folder, for reading." The kernel answers with `3`, a ticket number for the open file.
- **`read`**: "Give me up to 131072 bytes from ticket 3." Only 4 arrive: `l`, `a`, `b` and the end-of-line mark, shown as `\n`.
- **`write`**: "Send those 4 bytes to ticket 1," which here leads to your screen. You may see `lab` mixed into the trace itself.
- **Last `read`**: `0` means nothing is left.

You do not need the ticket numbering rules yet. The point is that `mycat` **asked**, and the kernel **did the work**.

#### Faded practice: break it, explain it, restore it

Inside the VM, after running `mycat` at least once, rename the program:

```bash
mv bin/mycat bin/mycat.hidden
mycat note.txt
```

> [!question] Complete steps 3 to 5
>
> 1. Words: `mycat`, `note.txt`. *(done)*
> 2. Not the shell's own command, and no `/`. *(done)*
> 3. Which location will the shell try, and why? ______
> 4. What kind of error appears? What changes after you run `hash -r` (forget remembered locations) and try again? ______
> 5. Fill in the commands that return the VM to `clean`:
>
> 
>
```text
exit
multipass ______ lab
multipass restore --destructive ______
multipass start lab
multipass shell lab
```

> [!check]- Answer & Why  
> **Step 3:** It tries `/home/ubuntu/bin/mycat`. `bash` remembered that location from the earlier run, so it does not search again.
>
> **Step 4:** First you get `No such file or directory` for that full location. After `hash -r`, the shell searches PATH afresh, finds no `mycat`, and reports that the command was not found.
>
> **Step 5:**
>
> 
>
```text
exit
multipass stop lab
multipass restore --destructive lab.clean
multipass start lab
multipass shell lab
```
>
> **Why:** A restore needs the VM to be stopped. `lab.clean` means snapshot `clean` of VM `lab`. `--destructive` discards the current state without asking. Confirm the repair with `mycat note.txt`, which should print `lab` again.

#### Misconception repair 1: "Terminal, shell and kernel are the same thing"

They feel like one thing because you meet them in one window. Test it inside the VM:

```bash
uname -r     # show the kernel's version
sh           # start a different, simpler shell in the same window
uname -r     # same kernel version
```

The prompt changes to a bare `$`. Press the up-arrow: instead of recalling your last command, you will see odd characters such as `^[[A`. Press Enter to clear the line (ignore any "not found" message), then type `exit` to return.

| Layer | Changed when you typed `sh`? | Evidence |
| --- | --- | --- |
| Terminal | No | Same window |
| Shell | **Yes** | New prompt; up-arrow behaves differently |
| Kernel | No | Same `uname -r` result |

#### Misconception repair 2: "A built-in does not involve the kernel"

A built-in skips the **PATH search**. It does not skip the kernel. When you run `cd /tmp`, the shell itself makes a system call named `chdir` ("change directory"), asking the kernel to change its current folder.

---

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the causes  
> Trace `cd bin` and `mycat note.txt` from the pressed Enter key to the kernel. Where do the two paths differ, and what do they share?

> [!check]- Answer & Why  
> **Shared:** The terminal carries the text to the shell, and the shell splits it into words. Both commands end up relying on system calls to the kernel.
>
> **Different:** `cd` is a built-in, so the shell performs it and asks the kernel to change folder. No program file is located or started. `mycat` is not built in and has no `/`, so the shell uses a remembered location or searches PATH. It asks the kernel to start the file, and that program then makes its own requests to open, read and write.
>
> **Why the difference matters:** a PATH problem can stop `mycat` from being found, but it cannot make `cd` disappear.

> [!question] 2. New situation: the impostor `cat`  
> In a restored lab, you run `cat note.txt` successfully. In the same shell you then run `cp /usr/bin/date bin/cat`. (`date` is a program that shows the date and time.)
>
> a) What runs when you next type `cat note.txt`?  
> b) What runs after `hash -r`, and why?  
> c) How could you run the real `cat` without deleting anything?

> [!check]- Answer & Why  
> **a)** The real `cat`. The shell remembers `/usr/bin/cat` from the earlier run and does not notice the new file.
>
> **b)** The copy of `date` in `bin`. The shell searches again, and `/home/ubuntu/bin` comes before `/usr/bin` in your PATH, so the first match wins. It complains that `note.txt` is an invalid date, because the file's name says `cat` but its contents are `date`.
>
> **c)** Type `/usr/bin/cat note.txt`. A word containing `/` names an exact location, so there is no search.

> [!question] 3. Produce the recovery  
> Leave the impostor in place. You have also written a new file, `report.txt`, inside the VM since the snapshot, and you want to keep it. From memory, write the host commands that restore `clean`. What happens to `report.txt`, and what would you do before restoring?

> [!check]- Answer & Why
>
> 
>
```text
multipass stop lab
multipass restore --destructive lab.clean
multipass start lab
multipass shell lab
```
>
> (If you are still inside the VM, `exit` first.)
>
> `report.txt` is lost along with the impostor, because a restore returns the **whole VM** to the saved state. It cannot pick out only the damage.
>
> Before restoring, copy the file to the host:
>
> 
>
```text
multipass transfer lab:/home/ubuntu/report.txt .
```
>
> The final `.` means "the host folder I am in now". Alternatively, leave out `--destructive`, and Multipass will ask whether to snapshot the current state first.

---

### Retention Anchors

**Core primitives**

- **Terminal:** carries text.
- **Shell:** interprets the command line.
- **Kernel:** starts programs and controls files and hardware.
- **System call:** a user-space program's request to the kernel.
- **Snapshot:** a saved VM state you can return to.

**Causal chain**

Line typed → split into words → the shell's own command, or a program located → kernel starts the program → program makes system calls → kernel does the work.

**Boundary conditions**

| Rule of thumb | Where it changes |
| --- | --- |
| Spaces separate words | Quotes and symbols such as `$`, `*`, `|` and `>` add rules covered later |
| The shell searches PATH | Not for built-ins, aliases, functions or words containing `/` |
| The first PATH match wins | A remembered location can be used until `hash -r` or a new shell |
| One name means one command | `echo` and `pwd` exist as built-ins and as files; try `type -a echo` |
| A snapshot gets you back | It is a weak backup, since it sits on the same disk as the VM |

**Next:** how those folder addresses fit into one tree, and who is allowed to do what with the files.

**Sources:** [Multipass snapshots](https://canonical.com/multipass/docs/latest/explanation/snapshot/) · [`restore` command](https://canonical.com/multipass/docs/latest/reference/command-line-interface/restore/) · [Multipass drivers](https://canonical.com/multipass/docs/latest/explanation/driver/)
