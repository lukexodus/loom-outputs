## File Descriptors, Pipes, and /proc

### Advance Organizer

**Where you are.** You know that the shell starts programs, that a running program is a process with a PID, and that processes form a tree through fork and exec.

- **Refresher on ch00.it02:** every file has a path in one tree, and UIDs plus read, write, and execute bits decide who may use it.
- **Refresher on ch00.it03:** a parent process forks a copy of itself, the copy execs a new program, and that program ends with an exit status or is ended by a signal.

**The problem this unit solves.** A service misbehaves on a server. Where did its error messages go? Which files does it have open? Which user is it running as? You can answer all three without stopping it or changing its code. Later, container logs will build directly on this.

**Lab setup.** Use your snapshot lab VM with the `bash` shell, and make a scratch directory:

```bash
mkdir fd-lab
cd fd-lab
```

In the sample output, the user is `sam`. Your PIDs, dates, and other numbers will differ.

> [!question] Entry Prediction  
> The symbol `>` sends a command's output into a file. `ls` lists files, and `/nope` does not exist.
>
> 
>
```bash
ls /etc/hostname /nope > out.txt
```
>
> Write down (1) what appears on your screen and (2) what `out.txt` contains.

> [!check]- Answer & Why  
> The screen shows the error:
>
> 
>
```
ls: cannot access '/nope': No such file or directory
```
>
> `out.txt` contains only `/etc/hostname`.
>
> **Why:** a program has two separate output routes, one for results and one for complaints. A plain `>` moves only the results route. If you predicted that both would land in the file, the next section repairs exactly that.

---

### Concrete-to-Abstract Model

#### The concrete case: three numbered slots

When `ls` wants to print, it does not locate your screen. It asks the kernel to "write these bytes to number 1." A request like this from a program to the kernel is called a **system call**.

That number is a **file descriptor** (**fd**): a small number a process uses to refer to something it has open. The kernel keeps a table for each process that records what each number points to.

By convention, three descriptors are set up before a program starts:

| fd | Name | Used for | Default in your shell |
| --- | --- | --- | --- |
| 0 | standard input (**stdin**) | bytes coming in | keyboard |
| 1 | standard output (**stdout**) | normal results | screen |
| 2 | standard error (**stderr**) | errors and diagnostics | screen |

Slots 1 and 2 both lead to the screen by default, so they *look* like one stream. They are two.

Your terminal window has a path too, such as `/dev/pts/0`. Reading from it gets keystrokes, and writing to it puts text on screen.

**Redirection** means changing what a slot points to. Here is `ls` during `ls /etc/hostname /nope > out.txt`:

*Diagram: descriptor table of `ls` with fd 1 redirected*

```mermaid
flowchart LR
    KB["terminal keyboard"] --> F0
    subgraph T["Kernel: descriptor table of the ls process"]
        F0["fd 0"]
        F1["fd 1"]
        F2["fd 2"]
    end
    F1 -->|results| OUT["out.txt"]
    F2 -->|errors| SC["terminal screen"]
```

#### Who fills the slots?

The shell does, using the fork and exec steps you already know:

1. The shell forks a child, which starts with a copy of the shell's descriptor table.
2. The child, still running shell code, opens `out.txt` and puts it in slot 1.
3. The child execs `ls`. Open descriptors stay in place across exec.
4. `ls` writes to 1 and 2 as usual. It needs no special code to be redirected.

The `>` and `out.txt` are instructions to the shell. `ls` never receives them.

#### The redirection operators

| You type | Effect |
| --- | --- |
| `> f` | fd 1 goes to file `f`, which is **emptied first** |
| `>> f` | fd 1 goes to the end of `f` (**append**) |
| `2> f` | fd 2 goes to `f` (`2>>` appends) |
| `< f` | fd 0 reads from `f` |
| `2>&1` | make fd 2 point where fd 1 points **right now** |

A special path, `/dev/null`, throws away whatever is written to it.

#### Order matters

The shell applies redirections **from left to right**. `2>&1` copies a destination. It does not tie the two slots together for the future.

`> out.txt 2>&1`

| Step | fd 1 | fd 2 |
| --- | --- | --- |
| start | screen | screen |
| `> out.txt` | out.txt | screen |
| `2>&1` | out.txt | **out.txt** |

`2>&1 > out.txt`

| Step | fd 1 | fd 2 |
| --- | --- | --- |
| start | screen | screen |
| `2>&1` | screen | screen (copy of fd 1) |
| `> out.txt` | out.txt | **screen** |

#### Pipes: one process's output becomes another's input

A **pipe**, written `|`, is a one-way channel held in kernel memory. The shell starts both commands as separate processes. It points the left command's fd 1 into the pipe and the right command's fd 0 out of it. No file is created on disk.

The command `wc -l` counts the lines it receives. So in `ls /etc | wc -l`, the names go to `wc` instead of your screen, and you see only a count.

**The pipe carries fd 1 only**, unless you say otherwise. Error messages from the left command still go to the screen.

#### /proc: asking the kernel what is true now

`/proc` looks like a directory of files. It is a **virtual filesystem**: the kernel generates the contents when you read them, from its own records.

*Diagram: two kinds of read*

```mermaid
flowchart TD
    C["cat asks the kernel to read a path"] --> K{"What holds this path?"}
    K -->|"ordinary file such as /etc/hostname"| D["Kernel returns saved bytes"]
    K -->|"anything under /proc"| G["Kernel builds the text from its current records"]
```

Each running process has a directory named after its PID:

| Path | Answers |
| --- | --- |
| `/proc/PID/status` | Who is it, what state is it in, who is its parent? |
| `/proc/PID/cmdline` | What command and arguments started it? |
| `/proc/PID/cwd` | Which directory is it working in? |
| `/proc/PID/fd/` | What does each descriptor point to? |

`/proc/self` is a shortcut meaning "the process that is reading this right now."

> **Invariant:** a program reads and writes *numbers*. The kernel's table says where each number leads. The shell can set that table before the program starts, and `/proc/PID/fd` lets you see it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: trace every byte

```bash
ls /etc/hostname /etc/passwd /nope 2> errors.txt | wc -l
```

**Step 1. Split at the pipe.** There are two processes: `ls ...` on the left and `wc -l` on the right. *Why first:* each has its own descriptor table.

**Step 2. Connect the pipe.** `ls` fd 1 goes into the pipe, and `wc` fd 0 comes out of it. *Why before step 3:* the shell sets up the pipe before it applies each command's own redirections.

**Step 3. Apply redirections.** `2> errors.txt` moves fd 2 of `ls` only. *Why:* it is written on the left side of the `|`.

**Step 4. Route the bytes.**

*Diagram: byte routes through the pipeline*

```mermaid
flowchart LR
    LS["ls process"] -->|"fd 1: two good names"| P["pipe in kernel memory"]
    LS -->|"fd 2: the /nope error"| E["errors.txt"]
    P -->|"fd 0"| W["wc -l process"]
    W -->|"fd 1: the count"| S["terminal screen"]
```

**Result:** the screen shows `2`, and `errors.txt` holds the one error line.

**Step 5. See the pipe for yourself.** Here `ls` lists *its own* descriptor table:

```bash
ls -l /proc/self/fd | cat
```

`cat` with no file name copies its input to its output. Sample output:

```
total 0
lrwx------ 1 sam sam 64 Dec 24 10:00 0 -> /dev/pts/0
l-wx------ 1 sam sam 64 Dec 24 10:00 1 -> pipe:[48213]
lrwx------ 1 sam sam 64 Dec 24 10:00 2 -> /dev/pts/0
lr-x------ 1 sam sam 64 Dec 24 10:00 3 -> /proc/4310/fd
```

- The `->` marks a **symbolic link**, an entry that points to something else.
- Slot 1 is a pipe. The number in brackets identifies which pipe.
- The `r` and `w` letters show whether that descriptor is open for reading, writing, or both.
- Slot 3 is the directory that `ls` itself opened in order to list it. Descriptors are not limited to 0, 1, and 2.

To see the other end, run `echo hi | ls -l /proc/self/fd` and look at slot 0. (`echo` prints the words you give it.)

#### Worked example 2: inspect a running process

`sleep 300` waits for 300 seconds, which gives you time to look. A final `&` starts it **in the background**, so you get your prompt back. The shell then prints a job number and the PID.

```bash
sleep 300 > out.txt 2> err.txt &
```

```
[1] 4242
```

**Open files.** *Why look:* this shows where its output would go.

```bash
ls -l /proc/4242/fd
```

```
lrwx------ ... 0 -> /dev/pts/0
l-wx------ ... 1 -> /home/sam/fd-lab/out.txt
l-wx------ ... 2 -> /home/sam/fd-lab/err.txt
```

**Identity and state.** *Why look:* this shows who it is and who started it.

```bash
cat /proc/4242/status
```

```
Name:   sleep
State:  S (sleeping)
Pid:    4242
PPid:   4100
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
```

This is trimmed to the lines you need. `PPid` is the parent's PID, here your shell. `Uid` and `Gid` show four variants of the ID, which normally all match. To pull out one line, use `grep`, which prints lines containing a word: `grep State /proc/4242/status`.

**Command line and working directory.**

```bash
cat -v /proc/4242/cmdline
ls -l /proc/4242/cwd
```

The first prints `sleep^@300^@`. Each `^@` is how `-v` displays the invisible zero byte that separates arguments. The second shows a link to `/home/sam/fd-lab`.

**End it and look again.**

```bash
kill 4242
ls /proc/4242
```

`kill` sends SIGTERM by default. The second command reports `No such file or directory`: once the process has ended and its parent shell has collected its exit status, its `/proc` directory is gone.

#### Faded step A: you fill the table

> [!question] Predict all three slots
>
> 
>
```bash
sleep 300 < /etc/hostname >> log.txt 2>&1 &
```
>
> What will `ls -l /proc/PID/fd` show for 0, 1, and 2? What will `PPid` in `status` refer to?

> [!check]- Answer & Why
>
| fd | Target | Why |
| --- | --- | --- |
| 0 | `/etc/hostname` | `<` replaces the keyboard as input |
| 1 | `.../fd-lab/log.txt` | `>>` opens it for appending, so old content survives |
| 2 | `.../fd-lab/log.txt` | `2>&1` copies where fd 1 points at that moment, which is already the log |
>
> `PPid` is your shell's PID, because the shell forked the child that became `sleep`. Run it to confirm, then use `kill` on the PID.

#### Faded step B: complete the command

> [!question] Fill the blank  
> You want *both* results and errors from `ls /etc/hostname /nope` to be counted by `wc -l`.
>
> 
>
```bash
ls /etc/hostname /nope ______ | wc -l
```

> [!check]- Answer & Why  
> `2>&1`, and the screen shows `2`.
>
> The pipe is connected first, so fd 1 of `ls` already points into it. `2>&1` then copies that destination to fd 2. Both lines travel through the pipe.

#### Misconception repair 1: "`>` captures everything, errors included"

Test it:

```bash
ls /nope > out.txt
wc -c out.txt
```

The error appears on screen, and `wc -c`, which counts bytes, reports `0 out.txt`. **`>` means `1>`.** It never touches fd 2. To capture both, write `> out.txt 2>&1`.

In production, this mistake gives you a log file that looks clean while the failures went somewhere else.

The command still fails, too. Redirecting its messages does not change its exit status.

#### Misconception repair 2: "`/proc` holds ordinary files saved on disk"

Run these:

```bash
ls -l /proc/version
wc -c /proc/version
cat /proc/uptime
cat /proc/uptime
```

| Observation | What it shows |
| --- | --- |
| `ls -l` reports size `0` | No stored length is being reported |
| `wc -c` still counts many bytes | Content appears when it is read |
| The first number in `uptime` (seconds since boot) increases | Each read gets a fresh answer, though nobody edited a file |
| `/proc/4242` disappeared | The entry existed because the process did |

`/proc` uses file paths as an **interface**, so tools such as `cat` and `grep` can query the kernel.

#### Boundary conditions: where the model needs care

| Situation | What happens |
| --- | --- |
| A program prints errors to fd 1 | `2>` will not catch them. The 0/1/2 roles are conventions that the program chooses to follow. |
| A program opens `/dev/tty` (its terminal) directly | Its text bypasses your redirection. Password prompts often do this. |
| `sort data.txt > data.txt` | The data is lost: the shell empties the file *before* `sort` reads it. |
| `> f 2> f` | The file is opened twice with separate write positions, so outputs can overwrite each other. Use `> f 2>&1`. |
| The reader of a pipe is slow | The pipe has limited space. When it fills, the writer waits. |
| The reader exits early, as in `yes | head -n 1` | `yes` prints `y` endlessly and `head -n 1` takes one line. The next write sends `yes` the signal **SIGPIPE**, which ends it. |
| A pipeline's exit status | By default it is the rightmost command's, so an earlier failure can be hidden. |
| Another user's process | Listing its `fd/` normally requires root. |

---

### Exit Check (Production & Transfer)

Answer all four on paper before opening any key. Then test the commands in your lab VM. You pass when your predictions and reasons both match.

> [!question] 1. Trace a new combination
>
> 
>
```bash
ls /etc/hostname /nope 2>&1 > out.txt | wc -l
```
>
> What appears on screen, what is in `out.txt`, and why?

> [!check]- Answer & Why  
> The screen shows `1`. `out.txt` contains `/etc/hostname`.
>
| Step for `ls` | fd 1 | fd 2 |
| --- | --- | --- |
| pipe connected | pipe | screen |
| `2>&1` | pipe | pipe |
| `> out.txt` | out.txt | pipe |
>
> The one line `wc` counts is the **error**. Moving fd 1 afterward does not move fd 2, because fd 2 received its own copy of the destination.

> [!question] 2. Write it from a blank line  
> Run `ls /etc/hostname /nope` so that results replace the contents of `good.txt`, errors are added to the end of `errors.log`, and neither appears on screen.

> [!check]- Answer & Why
>
> 
>
```bash
ls /etc/hostname /nope > good.txt 2>> errors.log
```
>
> `>` empties `good.txt` and takes fd 1. `2>>` takes fd 2 and keeps earlier errors. Adding `2>&1` would be wrong, because the two streams need different destinations. Run it twice and check: `good.txt` has one line, while `errors.log` has two.

> [!question] 3. Explain the cause  
> A program was written with no knowledge of files or pipes. Why can its output still be sent to either one?

> [!check]- Answer & Why  
> The program only writes to fd 1. The shell forks, the child changes what slot 1 points to, and then the child execs the program. The open descriptors survive exec. The kernel delivers the bytes to whatever the slot refers to, so the program's code does not change.
>
> A complete answer names all three: **the numbered slot, the change between fork and exec, and the kernel doing the delivery.**

> [!question] 4. Transfer: the log that would not go away  
> A disk is nearly full. A colleague deleted a huge log with `rm`, but the free space did not increase. The service that writes it is still running as PID 812. You see:
>
> 
>
```
$ sudo ls -l /proc/812/fd
l-wx------ ... 1 -> /var/log/reportd.log (deleted)
l-wx------ ... 2 -> /var/log/reportd.log (deleted)
$ grep Uid /proc/812/status
Uid:    998     998     998     998
```
>
> (`sudo` runs one command as root.) Where are new log lines going? Why is the space still used? How could you save a copy of the log, and what would free the space? Assume no other process has the file open.

> [!check]- Answer & Why  
> **Where the lines go:** into the same file. A descriptor refers to the opened file itself, and the path was only how it was found. `rm` removed the name.
>
> **Why space stays used:** the kernel keeps a file's data while any descriptor still has it open, even with no name left.
>
> **Save a copy first**, to a disk that has enough room:
>
> 
>
```bash
sudo cat /proc/812/fd/1 > /path/with/space/recovered.log
```
>
> `sudo` is needed because the process runs as UID 998, not as you. Note that your own shell performs the `>`, with your permissions, so the destination must be writable by you.
>
> **Free the space:** have the service close the file, for example by restarting it in a controlled way. A SIGTERM lets a well-behaved service shut down cleanly, but it also stops the service, so confirm that something will start it again. Recover the log *before* this, because closing the last descriptor discards the data.

---

### Retention Anchors

**Core primitives**

- A **file descriptor** is a number in a per-process table kept by the kernel: 0 is input, 1 is results, 2 is errors.
- `>` changes fd 1, `2>` changes fd 2, `<` changes fd 0.
- `|` connects the left fd 1 to the right fd 0 through kernel memory.
- `/proc/PID/` is the kernel's live answer about one process: `status`, `cmdline`, `cwd`, `fd/`.

**Causal edges**

- Shell forks → child rearranges descriptors → exec → program writes to numbers.
- Pipe first → then redirections, left to right → `2>&1` copies the *current* destination of fd 1.
- Process holds a file open → deleting the name does not release the data.

**Boundary conditions**

- A plain `>` leaves errors alone.
- `>` empties its file before the program runs.
- `/proc` output is generated when read, and it can be out of date a moment later.

**One-sentence recall:** to find where a byte goes, ask which descriptor it was written to, then ask what that slot points to.
