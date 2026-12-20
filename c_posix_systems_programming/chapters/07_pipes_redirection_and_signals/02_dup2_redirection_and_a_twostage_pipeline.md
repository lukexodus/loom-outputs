## dup2 Redirection and a Two-Stage Pipeline

### Advance Organizer

**Goal.** By the end you can write, from a blank file, a C program that runs two commands joined by a pipe, like the shell's `a | b`. Every file descriptor is closed, both children are reaped, and the program exits with the right status.

**You already have:**

- `pipe()` gives two descriptors: `fds[0]` reads, `fds[1]` writes (ch07.it01).
- A read returns end-of-file (EOF) only when every write end of the pipe is closed (ch07.it01).
- `fork` copies the descriptor table, and `exec` keeps it (ch06.it04).

**New here (three ideas):**

1. `dup2`, which rewires one slot of the descriptor table.
2. Building `a | b` out of pipe, fork, dup2, close, and exec.
3. Exit-status propagation: which child's status the pipeline reports.

**When this applies.** Use this procedure whenever one program's standard output must become another program's standard input, or whenever a program's output must go to a file instead of the terminal. Both are "change what fd 0, 1, or 2 points at, then exec."

> [!question] Entry Prediction  
> A beginner writes this and runs it in an interactive terminal. It creates a pipe, starts both programs, and waits for them.
>
> 
>
```c
int fds[2];
pipe(fds);
if (fork() == 0) { execlp("ls", "ls", NULL);        _exit(127); }
if (fork() == 0) { execlp("wc", "wc", "-l", NULL);  _exit(127); }
wait(NULL); wait(NULL);
```
>
> What appears on screen, and does the program finish by itself?
>
> > [!check]- Answer & Why  
> > The file listing from `ls` prints straight to the terminal, and `wc -l` sits waiting for you to type. The program does not finish until you press Ctrl-D (end of input) at the keyboard, and then `wc` prints 0.
> >
> > The pipe was created but nobody uses it. `ls` writes to descriptor 1 and `wc` reads from descriptor 0, and both still point at the terminal. A program started by `exec` knows nothing about `fds[0]` or `fds[1]`. It only uses 0, 1, and 2. Something must rewire those slots before `exec`, and that something is `dup2`.

### Conceptual Why + Worked Example

#### Three facts that make the procedure work

1. **A descriptor is a slot pointing at a kernel record.** Each process has a table of numbered slots (ch06.it01). Each slot points at an **open file description**, which is the kernel's record of one open file, terminal, or pipe end. Two slots can point at the same record.
2. **`fork` copies the slots, not the records.** The child gets its own table with the same pointers. Changing the child's table never changes the parent's.
3. **`exec` keeps the table.** The new program starts with whatever the slots point at. That is the only channel we have to "tell" `ls` where to write.

`dup2(oldfd, newfd)` (from `<unistd.h>`) makes slot `newfd` point at the same record as slot `oldfd`. If `newfd` was already open, it is closed first, in one step. It returns `newfd`, or -1 with `errno` set.

> **Misconception refuted: "dup2 copies the file contents."** No bytes are read, written, or copied. Only one pointer in one table changes, as if you re-pointed a speed-dial button at a different phone number. `dup2` also clears the duplicate's close-on-exec flag (ch06.it04), so descriptor 1 survives the later `exec`.

#### Trace: `ls | wc -l`

Each table row lists what slots 0–4 point at (`tty` is the terminal, `R` and `W` are the pipe's read and write ends). The recipe is: pipe, fork twice, rewire and close in each child, close in the parent, then wait.

| Moment | Process | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- | --- |
| after `pipe(fds)` | parent | tty | tty | tty | R | W |
| after both `fork`s | each child starts as a copy of this row | tty | tty | tty | R | W |
| child 1 after `dup2(4, 1)` | child 1 | tty | **W** | tty | R | W |
| child 1 after `close(3); close(4)`, then `exec ls` | child 1 | tty | W | tty | — | — |
| child 2 after `dup2(3, 0)` | child 2 | **R** | tty | tty | R | W |
| child 2 after `close(3); close(4)`, then `exec wc` | child 2 | R | tty | tty | — | — |
| parent after `close(3); close(4)` | parent | tty | tty | tty | — | — |

Exactly one write end remains open: child 1's slot 1. When `ls` exits, the kernel closes its slots, no write end is left, and `wc` sees EOF, prints its count, and exits.

```mermaid
flowchart LR
  subgraph K["Kernel"]
    P[("pipe buffer")]
  end
  C1["child 1: ls<br/>slot 1 = write end"] -->|"bytes"| P
  P -->|"bytes"| C2["child 2: wc -l<br/>slot 0 = read end"]
  PAR["parent: no pipe ends open<br/>only waits"] -.->|"waitpid"| C1
  PAR -.->|"waitpid"| C2
```

> **Misconception refuted: "the shell itself carries the data between the programs."** In the diagram, the parent's arrows are only `waitpid`. The bytes travel through the kernel's pipe buffer from `ls` to `wc`, and the parent is not in that path. It could be suspended and the data would still flow.

#### The complete program

Default assumptions, stated rather than asked: descriptors 0, 1, and 2 are open when the program starts, so `pipe` returns slots 3 and 4 or higher. Commands are found on `PATH` using `execvp`, which is `execve` plus a `PATH` search.

```c
// pipeline2.c — runs: ls | wc -l   and exits with wc's status
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

// Wait for one child; return its exit code (0-255).
// If it did not exit normally, report 1 (the reasons come in later units).
static int wait_status(pid_t pid)
{
    int st;
    pid_t r;
    do { r = waitpid(pid, &st, 0); } while (r == -1 && errno == EINTR);
    if (r == -1) { perror("waitpid"); return 1; }
    return WIFEXITED(st) ? WEXITSTATUS(st) : 1;
}

int main(void)
{
    char *left[]  = { "ls", NULL };
    char *right[] = { "wc", "-l", NULL };
    int fds[2];

    if (pipe(fds) == -1) { perror("pipe"); return 1; }          // 1: make the channel first

    pid_t p1 = fork();
    if (p1 == -1) { perror("fork"); close(fds[0]); close(fds[1]); return 1; }
    if (p1 == 0) {                                               // child 1
        if (dup2(fds[1], STDOUT_FILENO) == -1) { _exit(126); }   // 2: slot 1 -> write end
        close(fds[0]);                                           // 3: drop both originals
        close(fds[1]);
        execvp(left[0], left);                                   // 4: rewire BEFORE exec
        perror("execvp left");                                   // only reached if exec failed
        _exit(127);                                              // _exit: no duplicate stdio flush
    }

    pid_t p2 = fork();
    if (p2 == -1) {
        perror("fork");
        close(fds[0]); close(fds[1]);
        (void)wait_status(p1);                                   // still reap child 1
        return 1;
    }
    if (p2 == 0) {                                               // child 2
        if (dup2(fds[0], STDIN_FILENO) == -1) { _exit(126); }    // slot 0 -> read end
        close(fds[0]);
        close(fds[1]);                                           // child 2 must NOT keep a write end
        execvp(right[0], right);
        perror("execvp right");
        _exit(127);
    }

    close(fds[0]);                                               // 5: parent closes both ends
    close(fds[1]);                                               //    BEFORE waiting
    (void)wait_status(p1);                                       // 6: reap both children
    return wait_status(p2);                                      // 7: pipeline status = last stage
}
```

Build and audit it:

```bash
gcc -Wall -Wextra -g -o pipeline2 pipeline2.c
./pipeline2; echo "$?"
valgrind --track-fds=yes --leak-check=full ./pipeline2
```

A clean run prints the file count, then `0`. Valgrind reports no leaks and only the three standard descriptors open at exit (the exact wording varies by version). Valgrind follows only the forked copies up to `exec`; the exec'd `ls` and `wc` run on their own.

#### Exit-status propagation

A shell reports the status of the **last** stage as the pipeline's status. We copy that: `return wait_status(p2)`. We still wait for `p1`, because an un-waited child becomes a zombie (ch06.it03).

> [!question] Quick Prediction  
> Suppose the left command does not exist (`"nosuchcmd"` instead of `ls`). What does the program print, and what exit code does it return?
>
> > [!check]- Answer & Why  
> > Child 1 prints an `execvp left` error and `_exit(127)`s. Its write end closes, so `wc -l` reads EOF immediately, prints `0`, and exits 0. The program returns **0**.
> >
> > The failure is real, but it sits in a stage we do not report. This is the same behavior as a shell pipeline without `pipefail`, a bash option that makes the pipeline report any stage's failure. To see every stage's status, keep both values from `wait_status` instead of discarding the first.

### Faded Example

Extend the plan to three stages, `ls | sort | head -3`, using two pipes. Pipe `p` is slots 3 (read) and 4 (write). Pipe `q` is slots 5 (read) and 6 (write). Both pipes are created before any `fork`. Fill in each `?`.

| Process | `dup2` calls | `close` calls | then |
| --- | --- | --- | --- |
| child 1 (`ls`) | `dup2(?, 1)` | `?` | exec |
| child 2 (`sort`) | `dup2(?, 0)` and `dup2(?, 1)` | `?` | exec |
| child 3 (`head`) | `dup2(?, 0)` | `?` | exec |
| parent | none | `?` | `waitpid` ×3 |

> [!question] Fill in the table  
> Write the missing slot numbers, and say how many pipe ends exist in total for an N-stage pipeline.
>
> > [!check]- Answer & Why
> >
> > - **child 1:** `dup2(4, 1)`, so `ls` writes into pipe `p`.
> > - **child 2:** `dup2(3, 0)` reads from `p`, and `dup2(6, 1)` writes into `q`.
> > - **child 3:** `dup2(5, 0)` reads from `q`.
> > - **Every child closes 3, 4, 5, and 6.** After the `dup2`s, the originals are redundant, and any stray write end held by a reader stops EOF from ever arriving. Child 2 holds ends of both pipes, so it closes all four.
> > - **The parent closes 3, 4, 5, and 6** after forking all three children and before the first wait.
> >
> > N stages need N−1 pipes, which is 2(N−1) ends. The rule is that **every process closes every pipe end it does not use as its own stdin or stdout.** The count for each process differs, but the rule does not.

### Boundary Conditions & Failure Modes

The procedure works on POSIX systems, with every process in the pipeline started by your program. It breaks in these ways:

| Mistake | Symptom | Cause |
| --- | --- | --- |
| Parent forgets `close(fds[1])` | `wc` hangs forever | The parent still holds a write end, so the reader never sees EOF. |
| Child 2 forgets `close(fds[1])` | `wc` hangs forever | `wc` holds a write end of its own input pipe and waits on itself. |
| Parent calls `waitpid` before closing | Program hangs | The parent holds a write end while waiting for the reader, which never gets EOF. |
| Waiting for child 1 to finish before even forking child 2 | Hangs on large output | The pipe buffer fills (commonly 64 KiB on Linux), the writer blocks, and nobody is reading. |
| `dup2` placed after `exec` | Redirection never happens | `exec` replaces the program. Code after it runs only if `exec` failed. |
| `return` or `exit` after a failed `exec` in the child | Two copies of your program keep running | The child continues into the parent's code. Use `_exit(127)`. |
| `printf` output not flushed before `fork` | Text appears twice | The unflushed stdio buffer is copied into each child. Call `fflush(stdout)` first. |
| Only waiting for the last child | Zombie left behind | An un-waited child keeps its table entry until reaped. |
| `dup2(x, x)` followed by `close(x)` | The slot you just wired is closed | When `old == new`, `dup2` does nothing, so the close removes your wiring. This happens if the program started with stdin or stdout closed. Guard with `if (fds[1] != 1) close(fds[1]);`. |

> [!question] Boundary Prediction  
> In the worked program, you delete only `close(fds[1])` from child 2. `ls` finishes quickly. Does the program finish? Where exactly is everything stuck?
>
> > [!check]- Answer & Why  
> > It hangs. `ls` exits and its write end disappears, but child 2 (`wc`) still has its own copy of the write end in slot 4. The kernel counts one remaining writer, so `wc`'s `read` blocks instead of returning 0. The parent blocks in `wait_status(p2)`, so all of them wait on a writer that is `wc` itself. Valgrind's `--track-fds=yes` shows slot 4 open in the child.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: write from a blank file  
> Create `pipe2.c` with **no** reference to the worked program. It must run `echo hello world | wc -w` using `pipe`, `fork`, `dup2`, `close`, and `execvp`. It must close every unused descriptor in all three processes, reap both children, and exit with `wc`'s status.
>
> Test it:
>
> 
>
```bash
gcc -Wall -Wextra -g -o pipe2 pipe2.c
./pipe2; echo "$?"                                  # expect: 2, then 0
valgrind --track-fds=yes --leak-check=full ./pipe2  # expect: only the 3 std fds open
```
>
> Then change the right command to `grep zzz`. Predict the new exit code before running it.
>
> > [!check]- Answer & Why  
> > A reference solution that factors the repeated child setup into a helper:
> >
> > 
> >
> > ```c
> > #define _POSIX_C_SOURCE 200809L
> > #include <errno.h>
> > #include <stdio.h>
> > #include <unistd.h>
> > #include <sys/wait.h>
> >
> > static int wait_status(pid_t pid) {
> >     int st; pid_t r;
> >     do { r = waitpid(pid, &st, 0); } while (r == -1 && errno == EINTR);
> >     if (r == -1) { perror("waitpid"); return 1; }
> >     return WIFEXITED(st) ? WEXITSTATUS(st) : 1;
> > }
> >
> > // in_fd/out_fd == -1 means "leave that stream alone"
> > static pid_t spawn(char *const argv[], int in_fd, int out_fd, int c1, int c2) {
> >     pid_t pid = fork();
> >     if (pid != 0) return pid;                       // parent, or -1 on failure
> >     if (in_fd  != -1 && dup2(in_fd,  STDIN_FILENO)  == -1) _exit(126);
> >     if (out_fd != -1 && dup2(out_fd, STDOUT_FILENO) == -1) _exit(126);
> >     close(c1); close(c2);
> >     execvp(argv[0], argv);
> >     _exit(127);
> > }
> >
> > int main(void) {
> >     char *left[]  = { "echo", "hello", "world", NULL };
> >     char *right[] = { "wc", "-w", NULL };
> >     int fds[2];
> >     if (pipe(fds) == -1) { perror("pipe"); return 1; }
> >     pid_t a = spawn(left,  -1,     fds[1], fds[0], fds[1]);
> >     pid_t b = (a == -1) ? -1 : spawn(right, fds[0], -1, fds[0], fds[1]);
> >     close(fds[0]); close(fds[1]);                   // before any wait
> >     int rc = 1;
> >     if (b != -1) rc = wait_status(b);
> >     if (a != -1) (void)wait_status(a);
> >     return rc;
> > }
> > ```
> >
> > **Why each piece is there:**
> >
> > - The helper does `dup2`, then `close`, then `exec`, so the rewiring happens before the program is replaced.
> > - The parent closes both ends before waiting, so the reader can see EOF.
> > - Both children are reaped even if one `fork` fails.
> > - The status returned is the right stage's.
> >
> > With `grep zzz` there are no matches, so `grep` prints nothing and exits 1, and your program exits **1**. Nothing in the pipeline "failed." Exit code 1 from `grep` just means "no match," and it passes straight through.

> [!question] Transfer: redirection order  
> A child has `int fd = open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);` and wants to run a program that prints some text to stdout and some to stderr. Write the `dup2` sequence for each shell form, and say where stderr's text goes in each:
>
> 1. `cmd > out.txt 2>&1`
> 2. `cmd 2>&1 > out.txt`
>
> > [!check]- Answer & Why
> >
> > 1. `dup2(fd, 1); dup2(1, 2); close(fd);`. Slot 1 now points at the file, then slot 2 is made to match slot 1. Both streams go to `out.txt`.
> > 2. `dup2(1, 2); dup2(fd, 1); close(fd);`. Slot 2 is made to match slot 1 while slot 1 still points at the terminal. Then slot 1 moves to the file. Stdout goes to `out.txt`, but **stderr still goes to the terminal**.
> >
> > `dup2` takes a snapshot of where `oldfd` points at that moment. It does not link the two slots, and it does not copy data. This is the same mechanism as the pipeline, so the order of the calls matters. Both sequences also run before `exec`.

### Retention Anchors

**Decision triggers**

- Output of A feeds input of B → `pipe`, then fork both, then `dup2`, `close`, and `exec` in each child.
- Output must go to a file → `open`, `dup2(fd, 1)`, `close(fd)`, `exec`, all in the child.
- Many stages → N−1 pipes, created before any fork.

**Invariants**

- A reader sees EOF only when **zero** write ends are open **in any process**.
- The recipe is always pipe → fork → (child: dup2 → close all pipe ends → exec) → (parent: close all pipe ends) → wait for every child.
- `dup2` re-points one slot. It never moves data.
- Pipeline status is the last stage's status. Reap every child anyway.

**Error traps**

- Not closing the parent's copies, or a child's extra copy, means a hang.
- Calling `dup2` after `exec` does nothing, because that code never runs.
- A child that returns after a failed `exec` becomes a duplicate of your program. Use `_exit`.
- A pipeline that "succeeds" can hide a failed earlier stage.

Spiral links: slots and tables (ch06.it01), inheritance across `exec` (ch06.it04), and EOF rules for `pipe` (ch07.it01) all feed this recipe. Next, ch07.it03 covers what happens when a pipeline process is interrupted from outside.
