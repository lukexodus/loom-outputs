## exec, argv/envp, and File Descriptor Inheritance

### Advance Organizer

**Goal.** Start a different program from your C code, wait for it, and report how it ended. You will also learn what that new program inherits from you without being asked.

**Where this comes from.** In ch06.it03, `fork` duplicated a process, and `waitpid` let the parent collect the child's exit status. After `fork`, the child is still running the *same program* as the parent. This unit adds the missing piece: swapping the child's program for another one.

**New terms, pre-trained:**

- **Process image:** the program currently loaded into a process. That means its machine code, global variables, heap, and stack.
- **Environment:** a list of strings shaped like `NAME=value` (for example `HOME=/home/you`) that every process carries.
- **`argv` for a launched program:** the same array of `char *` pointers you met as `main`'s `argv` in ch03.it05, ending in a `NULL` pointer. Now *you* build it for the new program.

**When this procedure applies.** Use it when your program needs to run another program (`ls`, `gcc`, a script) and keep going afterward.

> [!question] Entry Prediction  
> The child branch below runs after `fork`. What does the terminal show, and does `finished` ever print?
>
> 
>
```c
if (pid == 0) {
    char *args[] = {"echo", "hello", NULL};
    execvp("echo", args);
    printf("finished\n");
}
```

> [!check]- Answer & Why  
> It prints `hello` and never prints `finished`. A successful `execvp` throws away the child's old code, including the `printf("finished\n")` line, and loads `echo` in its place. There is no "after" for the old program to run, because the old program no longer exists in that process. The line is reachable only if `execvp` *fails*, which is the one case where it returns.

### Conceptual Why + Worked Example

**Why two steps?** `fork` alone can only make copies of *your* program. `exec` alone would destroy your program. Together, `fork` makes a disposable process, and `exec` turns that disposable process into the new program. Your original process survives and can `waitpid`. This is the **fork-exec pattern**, and every shell uses it for every command you type.

**What `exec` is.** `execve(path, argv, envp)` is the system call. It asks the kernel to load the program at `path`, discarding the current image. The new program starts at its `main` with the `argv` and environment you supplied. `execvp(file, argv)` is a library wrapper over it that (a) searches the directories in the `PATH` environment variable for `file`, and (b) passes along your current environment. The `v` means "argv is a vector (array)". The `p` means "search PATH".

**What `exec` keeps.** The kernel keeps its bookkeeping for the process across `exec`: the **pid** (process id), the parent relationship, and the **file descriptor table** (the table from ch06.it01 mapping small integers like 0, 1, 2 to open files). Only the image is replaced. This is what makes it the same process.

**Worked example.** Run `ls -l /tmp` in a child and report how it ended.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    char *argv[] = {"ls", "-l", "/tmp", NULL};   /* NULL terminator is mandatory */

    printf("parent pid %d\n", (int)getpid());
    fflush(stdout);              /* empty the stdio buffer BEFORE fork, so the copy is empty */

    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }

    if (pid == 0) {              /* child: still a copy of this program */
        printf("child pid %d, about to exec\n", (int)getpid());
        fflush(stdout);
        execvp(argv[0], argv);   /* success: never returns */
        perror("execvp");        /* only reachable on failure */
        _exit(127);              /* leave immediately; see Boundary section */
    }

    int status;
    if (waitpid(pid, &status, 0) == -1) { perror("waitpid"); return 1; }
    if (WIFEXITED(status))
        printf("ls exited with %d\n", WEXITSTATUS(status));
    return 0;
}
```

Here is the causal trace, with the pid and fd table tracked at each step:

| Step | What happens | Why | pid of the child | Child's image | fds |
| --- | --- | --- | --- | --- | --- |
| 1 | `fork()` returns | Kernel duplicated everything, including the fd table | 4201 | copy of `runner` | 0, 1, 2 |
| 2 | `pid == 0` branch taken | `fork` returns 0 only in the child | 4201 | copy of `runner` | 0, 1, 2 |
| 3 | `execvp("ls", argv)` | Searches `PATH`, finds `/usr/bin/ls`, loads it over the child | **4201 (unchanged)** | **`ls`** | **0, 1, 2 (unchanged)** |
| 4 | `ls` runs, writes to fd 1 | fd 1 was the terminal in the parent, so it is the terminal here | 4201 | `ls` | 0, 1, 2 |
| 5 | `ls` exits with 0 | Normal end of the program | gone | gone | closed |
| 6 | Parent's `waitpid(4201, …)` returns | The pid it was waiting for is the one that ended |  |  |  |

Step 6 is the proof that `exec` created no new process. The parent waits on the pid that `fork` returned, and the pid is the same after `exec`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 280" role="img" aria-labelledby="t1">  
 <title id="t1">(svg_diagram) fork then exec: the pid and fd table survive, only the image is replaced</title>  
 <rect width="680" height="280" fill="`#ffffff`" />  
 <rect x="20" y="16" width="640" height="46" rx="4" fill="`#e8f0fe`" stroke="`#4a6fa5`" />  
 <text x="32" y="44" font-family="sans-serif" font-size="13" fill="#111">Parent: pid 4200, image: runner, blocked in waitpid(4201)</text>  
 <line x1="230" y1="62" x2="230" y2="108" stroke="#333" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="240" y="90" font-family="sans-serif" font-size="12" fill="#111">fork()</text>  
 <rect x="200" y="110" width="200" height="52" rx="4" fill="`#fff4d6`" stroke="`#a07a10`" />  
 <text x="210" y="132" font-family="sans-serif" font-size="12" fill="#111">Child: pid 4201</text>  
 <text x="210" y="150" font-family="sans-serif" font-size="12" fill="#111">image: runner (copy)</text>  
 <line x1="400" y1="136" x2="440" y2="136" stroke="#333" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="396" y="126" font-family="sans-serif" font-size="12" fill="#111">execvp</text>  
 <rect x="440" y="110" width="220" height="52" rx="4" fill="`#d9f2e0`" stroke="`#2f7d4a`" />  
 <text x="450" y="132" font-family="sans-serif" font-size="12" fill="#111">Same process: pid 4201</text>  
 <text x="450" y="150" font-family="sans-serif" font-size="12" fill="#111">image: ls (fresh)</text>  
 <line x1="640" y1="110" x2="640" y2="64" stroke="#333" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="520" y="86" font-family="sans-serif" font-size="12" fill="#111">ls exits, waitpid returns</text>  
 <rect x="200" y="182" width="460" height="38" rx="4" fill="`#eeeeee`" stroke="#666" />  
 <text x="210" y="206" font-family="sans-serif" font-size="12" fill="#111">fd table: 0 stdin, 1 stdout, 2 stderr (+ any other open fd), unchanged across exec</text>  
 <text x="20" y="250" font-family="sans-serif" font-size="12" fill="#111">Replaced by exec: code, globals, heap, stack. Kept: pid, parent, fd table.</text>  
</svg>

**Check the pid claim yourself.** In the program above, change `argv` to `{"sh", "-c", "echo shell pid is $$", NULL}`. In a shell, `$$` expands to the shell's own pid. The number it prints will equal the "child pid" line printed just before the exec.

**Seeing descriptor inheritance.** Run `echo hi > secret.txt`, then add `#include <fcntl.h>` and this line *before* the `fork`:

```c
int fd = open("secret.txt", O_RDONLY);   /* typically returns 3 */
```

Change `argv` to `{"ls", "-l", "/proc/self/fd", NULL}`. This is a Linux-specific directory that lists the open descriptors of whichever process reads it. The listing will include an entry `3 -> …/secret.txt`. The `ls` you exec'd never opened that file. It *inherited* descriptor 3 across `fork` and then across `exec`. Another entry, usually fd 4, is `ls`'s own handle on the directory it is listing.

### Faded Example

Complete the helper. It runs `argv[0]` with the given arguments and returns the program's exit status, or -1 if it could not be run or waited for.

> [!question] Fill in the three blanks
>
> 
>
```c
#include <errno.h>
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int run_command(char *const argv[]) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return -1; }

    if (pid == 0) {
        /* BLANK A: replace the child's image, searching PATH */
        /* BLANK B: what must the next two lines do, and why
           is `return -1;` the wrong choice here? */
    }

    int status;
    /* BLANK C: wait for pid; retry if interrupted (EINTR);
       any other failure -> perror and return -1 */

    if (WIFEXITED(status)) return WEXITSTATUS(status);
    return -1;
}
```

> [!check]- Answer & Why
>
> 
>
```c
/* BLANK A */
execvp(argv[0], argv);

/* BLANK B */
perror(argv[0]);
_exit(127);

/* BLANK C */
while (waitpid(pid, &status, 0) == -1) {
    if (errno != EINTR) { perror("waitpid"); return -1; }
}
```
>
> - **A:** `execvp` is the right variant. The caller passes a bare name like `"ls"`, so `PATH` search is needed, and the child should keep the parent's environment.
> - **B:** Code after `execvp` runs only if the exec *failed* (typically a missing file or no permission). Report it with `perror`, then end the child at once with `_exit(127)`. A `return -1` would be wrong because the child is a full copy of your program. Returning would send it back into the caller's code, so *two* processes would continue running your program. `_exit` ends a process immediately without running cleanup such as flushing stdio buffers, so the child never emits the parent's buffered output a second time. The code 127 is the shell convention for "command not found".
> - **C:** `waitpid` can return -1 with `errno == EINTR` when it is interrupted before the child ends. That is not a real failure, so the loop retries. Any other error, such as `ECHILD`, means the wait genuinely failed.

### Boundary Conditions & Failure Modes

**`exec` returns only on failure.** The return value is -1 and `errno` says why (`ENOENT` no such file, `EACCES` not permitted, `ENOEXEC` not a runnable format). The failure path must always end the child (`_exit`), never fall through.

| Failure | Symptom | Cause | Fix |
| --- | --- | --- | --- |
| Child falls through after failed exec | Parent's output appears twice, or the program seems to run in two copies | Child is still a copy of your program | `perror` + `_exit(127)` straight after `exec` |
| `argv` lacks the final `NULL` | Garbage arguments, or a crash in the new program | `exec` reads pointers until it finds `NULL`, so it reads past your array (UB, as in ch03's bounds rules) | Always end the array with `NULL` |
| `execve("ls", …)` fails with `ENOENT` | "No such file or directory" though `ls` exists | `execve` does no `PATH` search; `"ls"` means a file named `ls` in the current directory | Use `execvp`, or pass a full path such as `"/bin/ls"` |
| Unflushed `printf` text vanishes | Text printed before `exec` never appears | stdio buffers live in the heap, which `exec` discards | `fflush(stdout)` before `exec` |
| Unexpected extra descriptors in the new program | A log file or other resource is open inside `ls` | Open fds survive `exec` by default (inheritance) | Open with `O_CLOEXEC` |
| Exit status 127 is ambiguous | A program that itself exits 127 looks like a failed exec | Both produce the same number | With only these tools, treat 127 plus the `perror` text on stderr as the signal [Inference: a fully reliable report needs a mechanism not yet introduced] |

**The two misconceptions, refuted:**

1. *"`exec` creates a new process."* It does not. The pid, the parent, and the fd table are the same before and after. Only the image changes, and `fork` is the only step that makes a new process.
2. *"Code after a successful `exec` runs when the new program exits."* It does not. The old code was discarded. When the new program ends, the *process* ends, and it is the *parent's* `waitpid` that wakes up.

**`FD_CLOEXEC`.** This is a per-descriptor flag meaning "close this descriptor automatically when `exec` succeeds". Set it atomically when opening:

```c
int fd = open("secret.txt", O_RDONLY | O_CLOEXEC);
```

Re-run the `/proc/self/fd` experiment with this change. The `secret.txt` entry disappears, because the kernel closed it during the exec. `ls`'s own directory handle now takes fd 3. The older way is `fcntl(fd, F_SETFD, FD_CLOEXEC)` after the `open`. It works, but it takes two calls with a gap between them, and a single call has no gap.

**The flag acts only at the moment of a successful exec.** In the child between `fork` and `execvp`, the descriptor is still open. If `exec` fails, the flag never fires.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: write from a blank file  
> Write `runner.c`, with no skeleton, so that:
>
> 1. `int run_command(char *const argv[])` forks, execs `argv[0]` (searching `PATH`), waits, and returns the child's exit status. It returns -1 if `fork` or `waitpid` fails or the child did not exit normally. If the exec fails, the child prints a message naming the program and ends with status 127.
> 2. `main` requires at least one argument, opens `runner.log` for writing so that the descriptor is **not** inherited by programs it runs, calls `run_command(&argv[1])`, and prints `exit status: N`.
>
> Compile with `gcc -Wall -Wextra -fsanitize=address,undefined runner.c -o runner`. Then verify four runs: `./runner ls -l`, `./runner sh -c 'exit 3'`, `./runner nosuchprog`, and `./runner ls -l /proc/self/fd` (the log must not appear in the listing).

> [!check]- Answer & Why
>
> 
>
```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int run_command(char *const argv[]) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return -1; }
    if (pid == 0) {
        execvp(argv[0], argv);
        perror(argv[0]);          /* reached only if exec failed */
        _exit(127);
    }
    int status;
    while (waitpid(pid, &status, 0) == -1) {
        if (errno != EINTR) { perror("waitpid"); return -1; }
    }
    if (WIFEXITED(status)) return WEXITSTATUS(status);
    return -1;
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "usage: %s command [args...]\n", argv[0]);
        return 2;
    }
    int log_fd = open("runner.log", O_WRONLY | O_CREAT | O_APPEND | O_CLOEXEC, 0644);
    if (log_fd == -1) { perror("open"); return 1; }

    int code = run_command(&argv[1]);   /* argv[argc] is NULL, so the slice is terminated */
    printf("exit status: %d\n", code);

    close(log_fd);
    return 0;
}
```
>
> **Why each piece is there:**
>
> - `&argv[1]` is the pointer-array slice from ch03.it05. It is already `NULL`-terminated because `main`'s `argv[argc]` is `NULL`.
> - `_exit(127)` after `perror` keeps a failed-exec child from running the rest of `main`.
> - The `while` loop around `waitpid` handles `EINTR` without treating it as a failure.
> - `O_CLOEXEC` closes `log_fd` inside the child at successful exec, so the `/proc/self/fd` run shows only 0, 1, 2 and `ls`'s own directory handle.
> - Expected results: the first run lists files and prints `exit status: 0`. The second prints `exit status: 3`. The third prints `nosuchprog: No such file or directory` followed by `exit status: 127`.

> [!question] Transfer: a novel case  
> A teammate writes the child branch below. `ls` is installed and on `PATH`. What happens, and what are two valid fixes?
>
> 
>
```c
char *args[] = {"ls", "-l", NULL};
char *envp[] = {"LANG=C", NULL};
execve("ls", args, envp);
perror("execve");
_exit(127);
```

> [!check]- Answer & Why  
> The output is `execve: No such file or directory`, and the child exits with 127. `execve` is the raw system call and performs no `PATH` search, so `"ls"` is treated as a file named `ls` in the current directory, which does not exist. The tiny environment `envp` has no `PATH` entry either, so even a `PATH`-searching wrapper (using `envp`) would have nothing to search. Two valid fixes:
>
> 1. Pass a full path: `execve("/bin/ls", args, envp);`. On some systems the path is `/usr/bin/ls`.
> 2. Use `execvp("ls", args);`, which searches `PATH` and passes the caller's environment, if the custom environment is not actually needed.
>
> The failure path (`perror` then `_exit`) is what turned this bug into a readable message and exit code 127 instead of a silent duplicated process.

### Retention Anchors

**Decision triggers**

- Need to run another program and continue afterward → `fork`, then `execvp` in the child, then `waitpid` in the parent.
- Bare command name like `"ls"` → `execvp`. Explicit path or custom environment → `execve`.
- Writing the child branch → the very next lines after `exec` are `perror` and `_exit`.
- Opening any descriptor in a program that also launches other programs → add `O_CLOEXEC`.

**Invariants**

- `exec` replaces the image (code, globals, heap, stack). It keeps the pid, the parent, and the fd table.
- `argv` and `envp` are `NULL`-terminated arrays of strings. `argv[0]` is the name the new program sees for itself.
- `exec` returns only on failure, with -1 and `errno` set.
- Descriptors survive `fork` and `exec` unless marked close-on-exec, and the flag acts only when `exec` succeeds.

**Common error traps**

- Falling through after a failed `exec`, so two copies of your program run.
- Forgetting the trailing `NULL` in `argv`.
- Expecting `execve` to search `PATH`.
- Expecting unflushed `printf` output to survive an `exec`.
- Assuming a child exit code of 127 always means the exec failed.
