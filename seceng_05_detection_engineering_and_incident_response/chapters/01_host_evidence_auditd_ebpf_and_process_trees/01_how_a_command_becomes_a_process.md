## How a Command Becomes a Process

### Advance Organizer

**Where this fits.** This course starts with evidence from a single computer (the *host*), adds cloud and network evidence, and then turns that evidence into detections and response plans. This unit covers the lowest layer of the host story: what happens between typing a command and seeing a program run.

**The problem it solves.** Suppose a log says a program ran as process 4210 with parent 3100. To put that line on an attack timeline, you need to know what produced each number.

**Refresher (ch00.it02).** A *program* is a file of instructions, and a *process* is one running instance of a program, with its own process ID (PID), a parent process ID (PPID), and a user ID it runs as.

Three everyday words used below:

- The **kernel** is the core of the operating system. It manages processes and files, and ordinary programs must ask it to do those things.
- A **shell** is the program that reads what you type in a terminal and acts on it. This unit uses the shell called `bash`.
- A **built-in** is a command the shell carries out with its own code, without starting another program.

> [!question] Entry Prediction  
> Your shell is PID `3100`, and its parent is PID `3050`. The next PID the kernel hands out will be `4210`. You type these three lines:
>
> 
>
```
cd /var/log
ls -l
echo done
```
>
> Write down your prediction: how many times is a new program loaded, and what PID and PPID does each load show?

> [!check]- Answer & Why  
> **Once**, for `ls`, with PID `4210` and PPID `3100`.
>
> `cd` and `echo` are built-ins in `bash`, so the shell does that work itself. `ls` is a separate program, so the shell first makes a child process (`4210`) and that child loads `ls`. The child's parent is the shell (`3100`).

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two records for one command

Linux can record the requests that processes make to the kernel. A service called `auditd` is one tool that writes such records. The lines below use a **simplified teaching format**, not real `auditd` output, which the next unit takes up. Assume the recorder writes down every call shown.

You type `ls -l` into shell `3100`:

```
time=2026-12-25T02:14:07.101Z pid=3100 ppid=3050 call=clone  result=4210
time=2026-12-25T02:14:07.102Z pid=4210 ppid=3100 call=execve result=0    args=["ls","-l"]
```

Each line records one **system call**: a request from a running process asking the kernel to do something for it, such as create a process, load a program, or change folder. The `pid` field names **the process that asked**.

#### Worked example: from keystrokes to records

| Step | What happens | Why it happens |
| --- | --- | --- |
| 1 | The shell reads `ls -l` and splits it into `ls` and `-l`. | Programs receive separate items, not your raw line. |
| 2 | The shell sees that `ls` is not a built-in and finds its program file. | The work lives in another program. |
| 3 | The shell calls `clone`. The kernel creates a child, `4210`. | The shell wants to survive and prompt you again. |
| 4 | The child calls `execve`, naming the `ls` program and the list `["ls","-l"]`. | The child is still running shell code and must swap in `ls`. |
| 5 | `ls` runs and ends. The waiting shell shows a new prompt. | The original shell process was never replaced. |

Read the two records with those steps in mind:

- **Line 1** has `pid=3100`, so the shell asked. Its `result=4210` is the new child's PID. The child's number first appears in the *result* field, not the `pid` field.
- **Line 2** has `pid=4210`, so the child asked. Its `ppid=3100` points back to the shell. `result=0` means the load succeeded.

This example assumes `ls` has no *alias* (a shell shortcut). Many systems make `ls` stand for `ls --color=auto`, and then that extra item appears in the list even though you did not type it.

#### Representational: who does what

```mermaid
sequenceDiagram
    participant S as Shell, PID 3100
    participant K as Kernel
    participant C as Child, PID 4210
    S->>K: clone, make me a child
    K-->>S: result is 4210
    K-->>C: child now exists
    Note over C: still running bash code
    C->>K: execve ls with list ls and -l
    K-->>C: ls loaded into the same process
    Note over C: PID still 4210, parent still 3100
    C->>K: exit
    K-->>S: your child has finished
```

| Moment | PID | PPID | Program running in that process |
| --- | --- | --- | --- |
| Shell, before the command | 3100 | 3050 | `bash` |
| Child, right after `clone` | 4210 | 3100 | `bash` (a copy) |
| Child, right after `execve` | 4210 | 3100 | `ls` |

Compare the last two rows. **Only the program changed.**

#### Abstract: the invariant

> **`fork`/`clone` creates a child.** The child gets a new PID, its PPID is the caller's PID, and it starts out running the same program as the caller.
>
> **`execve` replaces the program.** The process keeps its PID and PPID. The call names the program to load and carries the **argument list**, the items of text handed to that program.
>
> **To predict the PID and PPID at `execve`,** ask which process is making the call and who created that process.

`fork` and `clone` are two names you will meet for child creation. Programs often request a "fork", and on common Linux systems the record shows `clone`.

#### Faded example: you fill the gaps

> [!question] Complete the trace  
> Shell `3100` (parent `3050`) runs `grep "failed login" app.log`, which searches a file for a phrase. The next PID is `4375`. Fill in the three blanks.
>
> 
>
```
pid=____ ppid=3050 call=clone  result=4375
pid=4375 ppid=____ call=execve result=0  args=[____]
```

> [!check]- Answer & Why
>
> 
>
```
pid=3100 ppid=3050 call=clone  result=4375
pid=4375 ppid=3100 call=execve result=0  args=["grep","failed login","app.log"]
```
>
> - The shell asks for the child, so the first `pid` is `3100`.
> - The child asks to load `grep`, and the shell created that child, so its `ppid` is `3100`.
> - The list has **three** items. The shell uses the quotes to keep `failed login` together, then removes them. The list shows what the program received, which can differ from what was typed.

---

### First-Principles Mechanism & Misconceptions

#### Why two calls instead of one?

If the shell called `execve` itself, `ls` would replace the shell. When `ls` ended, nothing would be left to prompt you. Creating a child first gives the new program a process it can take over.

The gap between the two calls is also useful. The child can change its own settings before the new program starts, without disturbing the shell.

The same separation explains why `cd` **must** be a built-in. A child that changes folder changes only its own current folder. If `cd` ran in a child, your shell would stay where it was. The shell therefore makes the folder-changing system call (`chdir`) itself.

#### Misconception 1: "`execve` creates a new process"

> [!question] Predict  
> The built-in `exec` tells the shell to call `execve` **itself**, with no child first. In a shell with PID `3100`, you type `exec sleep 30` (`sleep 30` just waits 30 seconds). What PID does `sleep` have? Does shell `3100` give you another prompt afterwards?

> [!check]- Answer & Why  
> **Refute:** `sleep` has PID `3100`, and that shell never prompts again. If `execve` created a new process, `bash` would still exist beside `sleep`. It does not, because its program was replaced.
>
> **Repair:** `clone` answers "is there a new process?" and `execve` answers "which program is this process running?"
>
> **Check it safely:** type `bash` to start a disposable inner shell, then `echo $$` to print its PID. Run `exec sleep 30`. In a second terminal, run `ps -o pid,ppid,args -p NUMBER`, using that PID. You will see `sleep 30` under the old number. When it ends, the prompt you see belongs to your outer shell.

#### Misconception 2: "Every command I type produces an `execve` record"

> [!question] Predict  
> In `bash`, you run `echo hello` and then `/bin/echo hello`. Both print `hello`. Does each produce an `execve` record?

> [!check]- Answer & Why  
> **Refute:** only the second does. `echo hello` uses the shell's built-in. Writing the file's full location, `/bin/echo`, asks for the separate program, so the shell creates a child that calls `execve`.
>
> **Repair:** an `execve` record shows that a **program was loaded**, not that a line was typed. In `bash`, `type echo` or `type cd` tells you whether a name is a built-in.

**Why an investigator cares.** A list of `execve` records is not a list of typed commands. `cd /tmp` leaves no `execve`, while one line such as `ls; whoami` loads two programs. Any program can also make these calls, so a record alone does not show that a person typed anything.

#### Boundary conditions

- **Other call names.** Child creation may appear as `clone`, `clone3`, `fork`, or `vfork`.
- **`clone` has other uses.** With different settings it creates a *thread* (another line of execution inside the same process), not a child process.
- **A failed `execve` replaces nothing.** The record shows an error result, and the old program keeps running.
- **A shell may skip the child.** When `bash` is started just to run one simple command and then end, it usually calls `execve` directly, because it has nothing to return to.

---

### Contrasting Cases

In every row, you type into shell `3100`, whose parent is `3050`.

| You type | New child from this shell? | `execve`? | PID / PPID at `execve` | What to notice |
| --- | --- | --- | --- | --- |
| `ls -l` | Yes | One | child / 3100 | The usual pattern |
| `cd /tmp` (non-example) | No | None | none | A system call happens, but no program loads |
| `(cd /tmp)` | Yes | None | none | Parentheses make a child copy of the shell: a child without `execve` |
| `exec ls` | No | One | 3100 / 3050 | `execve` without a child |
| `bash -c "ls"` | Yes, one | Usually two | same child / 3100, both times | One process runs `bash`, then `ls` |

In the last row, `-c` means "run the following text as a command". The first `execve` loads a new `bash` into the child. That `bash` then loads `ls` into the same process.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A shell normally uses two system calls to run a separate program. Name them, say which process makes each, and say what each changes.

> [!check]- Answer & Why
>
> 1. The shell calls `fork`/`clone`. A new child process appears, with a new PID and the shell as its parent.
> 2. The child calls `execve`. The program in the child is replaced and receives the argument list. PID and PPID stay the same.
>
> Keeping the two effects separate is what lets you assign the right numbers to each record.

> [!question] 2. Discrimination
>
> 
>
```
pid=7001 ppid=6000 call=execve result=0 args=["bash","-c","whoami"]
pid=7001 ppid=6000 call=execve result=0 args=["whoami"]
```
>
> A colleague says, "`bash` started a child called `whoami`." (`whoami` prints the current user's name.) Is that right?

> [!check]- Answer & Why  
> **No.** Both records have PID `7001` and PPID `6000`. This is one process that ran `bash` and then replaced it with `whoami`. A child would have a **different** PID and `ppid=7001`.

> [!question] 3. Novel transfer  
> A web server, PID `880`, produced these records. `sh` is another shell, `id` prints user details, and `uname -a` prints system details.
>
> 
>
```
pid=880  ppid=1    call=clone  result=5120
pid=5120 ppid=880  call=execve result=0    args=["sh","-c","id; uname -a"]
pid=5120 ppid=880  call=clone  result=5121
pid=5121 ppid=5120 call=execve result=0    args=["id"]
pid=5120 ppid=880  call=execve result=0    args=["uname","-a"]
```
>
> How many new processes were created? Which programs did each run? Can you conclude that a person typed `uname -a` at a terminal?

> [!check]- Answer & Why  
> **Two new processes**, `5120` and `5121`.
>
> 
>
```
880  web server
└── 5120  ran sh, then uname -a
    └── 5121  ran id
```
>
> - Count successful child creations, not `execve` records. There are two `clone` lines and three `execve` lines.
> - `5120` made a child for `id` because it still had work to do afterwards. For the final command, it loaded `uname` into itself.
> - **No**, you cannot conclude a person typed it. The records show that process `880` created a child that was handed this text. They do not show where the web server got the text.

> [!question] 4. Spiral link to ch00.it02  
> In the `ls -l` example, pause after `clone` but before `execve`. How many processes are running `bash`? How many different programs is that? What user ID does the child have?

> [!check]- Answer & Why  
> **Two processes** (`3100` and `4210`) are running **one program** (`bash`). The child has the **same user ID** as the shell, because a new child starts with its parent's user ID.
>
> This is the program-versus-process distinction at work: one program can run in several processes, and `execve` lets one process move from one program to another.

**Optional observation.** If `strace` (a tool that prints a process's system calls) is installed, run `strace -f -e trace=%process bash -c 'ls; ls'`. Look for which PID calls each `execve`, and whether a child was created first. The exact pattern can vary between shell versions.

---

### Retention Anchors

**Primitives**

- **System call:** a process asking the kernel to do something.
- **`fork`/`clone`:** creates a child process.
- **`execve`:** replaces the program in the calling process and passes it an argument list.

**Causal edges**

- Typed separate program → shell creates a child → child calls `execve` → record shows the child's PID and the shell as PPID.
- Typed built-in → shell does the work itself → no `execve` for that command.
- `clone` record → `pid` is the parent, `result` is the child.

**Refuted misconceptions**

- ~~`execve` creates a process.~~ It changes the program inside one that already exists.
- ~~Each typed command gives one `execve`.~~ A line can give none, one, or several.

**Next:** *Reassembling One auditd Event* moves from this teaching format to what `auditd` actually writes.
