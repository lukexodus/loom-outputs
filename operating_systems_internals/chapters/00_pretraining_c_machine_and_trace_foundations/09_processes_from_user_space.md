## Processes from User Space

### Advance Organizer

**Where this sits.** This is the last stretch of pre-training. So far you have followed **one** program doing **one** thing after another. An operating system (the program that manages all other programs) can have many going at once. This unit shows what your program can see and ask for. "User space" means that side: your programs, viewed from outside the operating system's internals.

**Refreshers.**

- *Writing functions* (ch00.it03): a function takes parameters by value, does one task and returns a result.
- *Memory and pointers* (ch00.it05): `&x` is the address of `x`, and passing an address lets a function fill in your variable.
- *C from a blank file* (ch00.it02): compile with warnings on, here with `cc -Wall -Wextra prog.c -o prog`, then run `./prog`.

**The problem solved.** When you type `echo hi > out.txt`, your **shell** (the program that reads your commands) starts another program and sends its output into a file. By the end of this unit you can write that yourself and predict what comes out.

**Assumptions.** Linux or a similar POSIX system (POSIX is a shared standard for these functions). Short snippets go inside `main` and need these headers:

```c
#include <fcntl.h>      /* open */
#include <stdio.h>      /* printf, perror */
#include <sys/wait.h>   /* waitpid */
#include <unistd.h>     /* fork, exec, write, dup2, close */
```

> [!question] Entry Prediction  
> How many lines does this print, and what are they? `write(1, "one\n", 4)` sends 4 bytes to the screen. Commit to an answer before opening the next block.
>
> 
>
```c
write(1, "one\n", 4);
fork();
write(1, "two\n", 4);
return 0;
```

> [!check]- Answer & Why  
> **Three lines:** `one`, `two`, `two` (assuming `fork` succeeds).
>
> `one` is written while there is only one execution of the program. `fork` then makes a second one. Both continue from the same point, so each writes `two`. Your shell prompt may even appear before the second `two`, because nothing here makes the original wait for the new one.

### Concrete-to-Abstract Model

#### 1. Process and PID

```c
/* who.c */
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("my PID is %d\n", (int)getpid());
    return 0;
}
```

Run `./who` twice. You will typically see two different numbers, although the file `who` did not change.

- A **program** is a file holding instructions and data.
- A **process** is one live execution of a program, with its own memory, registers, program counter and stack.
- A **PID** (process identifier) is the number the operating system uses to name a process. No two processes that exist at the same moment share one.

#### 2. fork: one becomes two

`fork()` creates a new process as a copy of the one calling it. The original is the **parent** and the copy is the **child**.

```c
int x = 5;
pid_t pid = fork();                 /* pid_t: an integer type for PIDs */
if (pid < 0) { perror("fork"); return 1; }  /* perror prints why it failed */

if (pid == 0) {                     /* only the child gets 0 */
    x = x + 1;
    printf("child: x=%d\n", x);
    return 0;
}
waitpid(pid, NULL, 0);              /* parent pauses until the child ends */
printf("parent: x=%d\n", x);
return 0;
```

Output:

```text
child: x=6
parent: x=5
```

The child changed **its own copy** of `x`. If you printed `&x` in both, you would see the same address number holding different values, because each process has private memory. How that is possible comes in ch03.

This holds even on a machine with several cores. Parent and child may execute at the same time, but they do not share variables.

#### 3. exec and wait

The **exec** family of functions replaces the program inside the current process with another program. The PID stays the same. Memory is rebuilt for the new program, so after a successful exec **the old code never continues**.

```c
printf("before exec: %d\n", (int)getpid());
fflush(stdout);        /* push the text out now; explained later */
execlp("sh", "sh", "-c", "echo after exec: $$", (char *)NULL);
perror("execlp");      /* reached only if exec failed */
return 127;            /* conventional "could not run it" value */
```

`sh` is a shell, and `$$` makes it print its own PID. **Both lines show the same number.** One process ran two programs, one after the other.

In `execlp`, the first argument is the program to find. The rest are the words the new program receives, starting with its own name, and ending with `(char *)NULL`.

**wait:** `waitpid(pid, &status, 0)` makes the parent pause until that child ends, then stores how it ended in `status`. You pass `&status` so the function can fill in your variable. A child's **exit status** is the small number it returns from `main` or gives to `_exit`, where 0 means success by convention.

- `WIFEXITED(status)` is true if the child ended normally.
- `WEXITSTATUS(status)` extracts its exit status.

#### 4. What order can the output appear in?

```c
write(1, "A\n", 2);
pid_t pid = fork();                 /* assume success */
if (pid == 0) { write(1, "B\n", 2); _exit(0); }   /* _exit: end now */
write(1, "C\n", 2);
waitpid(pid, NULL, 0);
write(1, "D\n", 2);
```

Draw a directed graph where an arrow means "must happen earlier".

```mermaid
flowchart TD
    A["parent writes A"] --> F["fork"]
    F --> B["child writes B"]
    F --> C["parent writes C"]
    B --> E["child ends"]
    E --> W["waitpid returns in parent"]
    C --> W
    W --> D["parent writes D"]
```

An output is possible if it respects **every arrow**. So `ABCD` and `ACBD` are both possible. `ABDC` is impossible. No arrow joins B and C, so the operating system may let either go first. Seeing `ACBD` ten times does not promise it on the eleventh.

#### 5. File descriptors

A **file descriptor** is a small integer that a process uses to refer to something it has open. Each process has its own table of them.

| Number | Name | Usually connected to |
| --- | --- | --- |
| 0 | standard input | keyboard |
| 1 | standard output | screen |
| 2 | standard error | screen |

- `open(...)` opens a file and returns the lowest unused number.
- `write(fd, bytes, count)` sends bytes to whatever `fd` refers to.
- `dup2(old, new)` makes number `new` refer to the same thing as `old`, closing what `new` referred to before.
- `close(fd)` frees the number.

**Redirection** means changing what number 1 refers to. The program keeps writing to 1 and the bytes go somewhere else.

`fork` copies the table, but both copies lead to the **same open file**, including its current writing position:

```mermaid
flowchart LR
    P["Parent table: fd 3"] --> O["One open file: s.txt, current position"]
    C["Child table: fd 3"] --> O
    O --> D["File s.txt"]
```

So if a child writes `child`, and the parent writes `parent` after waiting, the file holds both lines. The parent's write starts where the child's ended. `exec` also keeps the table, which is why redirection survives into the new program.

#### The invariants

1. One successful `fork` turns one process into two, and both continue from the return of `fork`.
2. Memory is private to each. Open files inherited through `fork` are shared.
3. `exec` changes the program, not the PID or (by default) the descriptors.
4. Everything the child did comes before everything the parent does after `waitpid` returns for that child. Without such an arrow, assume no order.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: redirect a child's output

```c
/* redir.c */
#include <fcntl.h>
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    write(1, "A\n", 2);                                   /* 1 */
    pid_t pid = fork();                                   /* 2 */
    if (pid < 0) { perror("fork"); return 1; }

    if (pid == 0) {
        int fd = open("out.txt",
                      O_WRONLY | O_CREAT | O_TRUNC, 0644); /* 3 */
        if (fd < 0) { perror("open"); _exit(1); }
        if (dup2(fd, 1) < 0) { perror("dup2"); _exit(1); } /* 4 */
        close(fd);                                        /* 5 */
        execlp("echo", "echo", "B", (char *)NULL);        /* 6 */
        perror("execlp");
        _exit(127);
    }

    int status;
    if (waitpid(pid, &status, 0) < 0) {                   /* 7 */
        perror("waitpid");
        return 1;
    }
    if (WIFEXITED(status))
        dprintf(1, "C %d\n", WEXITSTATUS(status));        /* 8 */
    return 0;
}
```

`dprintf` works like `printf` but writes straight to a descriptor.

| Step | Who | What happens | Why it is there |
| --- | --- | --- | --- |
| 1 | parent | `A` to screen | Happens once, before there is a child |
| 2 | parent | child is created | The parent must survive to report the result |
| 3 | child | `out.txt` opened as fd 3 | The flags are bit masks joined with OR: write only, create if missing, empty it first |
| 4 | child | fd 1 now leads to `out.txt` | Done in the child, so the parent's fd 1 is untouched |
| 5 | child | fd 3 closed | fd 1 is enough; the extra number is clutter |
| 6 | child | process now runs `echo` | `echo` writes to fd 1 and lands in the file |
| 7 | parent | waits | Creates the "child before C" arrow |
| 8 | parent | `C 0` to screen | Reports the child's exit status |

(`0644` is a base-8 permission code: you may read and write the new file, others may only read it.)

**Prediction:** two processes (`echo` is *not* a third one). The screen shows `A` then `C 0`. The file `out.txt` holds `B`.

#### Faded example

> [!question] Fill the three blanks, then predict
>
> 
>
```c
pid_t pid = fork();
if (pid < 0) { perror("fork"); return 1; }
if (pid == 0) {
    int fd = open("greet.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) { perror("open"); _exit(1); }
    if (dup2(____, ____) < 0) { perror("dup2"); _exit(1); }  /* (a) */
    close(fd);
    execlp(____, ____, "hello", (char *)NULL);               /* (b) */
    perror("execlp");
    _exit(127);
}
if (____(pid, NULL, 0) < 0) { perror("wait"); return 1; }    /* (c) */
write(1, "done\n", 5);
return 0;
```
>
> Goal: `hello` goes into `greet.txt`, then `done` appears on screen. What would happen if the two arguments in (a) were swapped?

> [!check]- Answer & Why
>
> - (a) `dup2(fd, 1)`: the first argument is the thing you want, the second is the number that should lead to it.
> - (b) `"echo", "echo"`: first the program to find, then the name it receives.
> - (c) `waitpid`.
>
> There are two processes. `greet.txt` holds `hello` and the screen shows `done`.
>
> **Swapped, `dup2(1, fd)`:** `fd` is redirected to the screen and fd 1 is unchanged. `echo` prints `hello` on screen, then `done` follows. `greet.txt` is created but stays empty.

#### Misconception 1: "fork returns once"

`fork` is **called once** and, on success, **returns twice**: once in each process. The child does not restart at the top of `main`. That is why `one` appeared once in your Entry Prediction.

| Where you are | What `fork` returned |
| --- | --- |
| Parent | the child's PID (a positive number) |
| Child | 0 (not its PID; use `getpid()` for that) |
| Parent, on failure | -1, and no child exists |

A consequence: two `fork()` calls in a row, with no `if`, give four processes, because **both** processes reach the second call. In general, $n$ such successful calls give $2^n$ processes.

#### Misconception 2: "A process is its program file"

| Evidence | What it shows |
| --- | --- |
| Running `./who` twice gives different PIDs | One file, many processes |
| `fork` produces two PIDs | Two processes can execute the same program |
| The `$$` experiment keeps one PID | One process can change programs |

The file is like a written recipe. A process is one occasion of cooking it, with its own ingredients and its own place in the steps.

#### Where prediction breaks: printf holds text back

`printf` first puts text in a **buffer**, a holding area in the process's own memory. On a screen it is normally sent out at each newline. When output is redirected to a file, it is normally kept until the buffer fills or the program ends normally.

Because the buffer is memory, **`fork` copies any text still waiting in it**, and both processes may later send it out. `write` has no such buffer. To stay safe with `printf`, call `fflush(stdout)` (send the waiting text now) before `fork` or `exec`.

### Exit Check (Production & Transfer)

> [!question] 1. Predict processes and output
>
> 
>
```c
int fd = open("log.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
pid_t a = fork();
if (a == 0) { write(fd, "1\n", 2); _exit(0); }
pid_t b = fork();
if (b == 0) {
    dup2(fd, 1);
    execlp("echo", "echo", "2", (char *)NULL);
    _exit(127);
}
write(1, "3\n", 2);
waitpid(a, NULL, 0);
waitpid(b, NULL, 0);
write(fd, "4\n", 2);
return 0;
```
>
> Assume every call succeeds. How many processes exist in total? What appears on screen? What are all the possible contents of `log.txt`? Explain why.

> [!check]- Answer & Why  
> **Three processes.** The first child ends inside its `if`, so it never reaches the second `fork`.
>
> **Screen:** `3`. The second child's `echo` goes to the file, because its fd 1 was redirected.
>
> **`log.txt`:** lines `1, 2, 4` or `2, 1, 4`.
>
> - No arrow joins the two children's writes. Creating `a` first does not mean `a` writes first.
> - `4` is last because the parent waited for both children.
> - Nothing is overwritten, because all three processes share one open file and its position.

> [!question] 2. Write it from a blank file  
> Write a program that runs `echo first`, and only after it finishes runs `echo second`. Both outputs must end up in `both.txt`. Then print `ok` on screen only if both exited with status 0. Put the repeated work in a function. Compile with warnings and check the file.

> [!check]- Answer & Why
>
> 
>
```c
#include <fcntl.h>
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

static int run_echo(const char *word, int out) {
    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return -1; }
    if (pid == 0) {
        if (dup2(out, 1) < 0) { perror("dup2"); _exit(1); }
        close(out);
        execlp("echo", "echo", word, (char *)NULL);
        perror("execlp");
        _exit(127);
    }
    int status;
    if (waitpid(pid, &status, 0) < 0) { perror("waitpid"); return -1; }
    if (!WIFEXITED(status) || WEXITSTATUS(status) != 0) return -1;
    return 0;
}

int main(void) {
    int out = open("both.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (out < 0) { perror("open"); return 1; }
    if (run_echo("first", out) != 0) return 1;
    if (run_echo("second", out) != 0) return 1;
    close(out);
    write(1, "ok\n", 3);
    return 0;
}
```
>
> **Why it works:** waiting inside `run_echo` puts the first child entirely before the second. Opening the file **once** in the parent gives both children one shared position. If each child opened it separately with `O_TRUNC`, the second would erase the first child's line.

> [!question] 3. Transfer: same program, different output
>
> 
>
```c
printf("go\n");
pid_t pid = fork();
if (pid > 0) waitpid(pid, NULL, 0);
return 0;
```
>
> How many times does `go` appear with `./p`, and in `f.txt` after `./p > f.txt`? Give the cause and a one-line fix.

> [!check]- Answer & Why  
> **Screen: once. File: twice.**
>
> On a screen, the newline normally sends `go` out before `fork`. With a file, `go` is still in the buffer at `fork`, so the child gets a copy and each process sends its own when it ends. `printf` was called only once; the **waiting text** was duplicated.
>
> **Fix:** add `fflush(stdout);` before `fork()`.

### Retention Anchors

**Core primitives**

| Primitive | One-line meaning |
| --- | --- |
| Process, PID | One execution of a program, and its number |
| `fork` | One process becomes two |
| `exec` | Same process, new program |
| `waitpid` | Parent pauses for a child and collects how it ended |
| File descriptor | Per-process number that refers to something open |
| `dup2` | Point one descriptor number where another points |

**Causal edges**

- `fork` → private copies of memory → changes in one are invisible to the other.
- `fork` → copied descriptor table → shared open file and position.
- `dup2` then `exec` → the new program's output is redirected without changing its code.
- `waitpid` → an ordering arrow from child to parent.
- Unsent `printf` text plus `fork` → possible duplicate output.

**Boundary conditions**

- Always check for failure: `fork`, `open`, `dup2` and `waitpid` return -1; `exec` returns only if it failed. Some short snippets above skip checks to stay readable.
- `waitpid(pid, ...)` orders you after **that child only**, not after processes the child created itself.
- Sharing a position requires a shared open file. Two separate `open` calls get separate positions and can overwrite each other.
- A descriptor can be marked to close automatically on `exec`; the ones in this unit are not.
- This model says which orders are *allowed*, not which one you will get. How the operating system carries these operations out and chooses among processes belongs to ch01, ch03 and ch04.
