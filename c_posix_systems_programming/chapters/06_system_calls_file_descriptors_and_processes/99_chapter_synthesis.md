## Chapter 6 Synthesis: System Calls, File Descriptors, and Processes

This chapter has one thread running through it. Your program asks the kernel to do things, and the kernel hands back small integers and return codes. Each unit adds one more thing that those integers and return codes have to be handled carefully for.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  U["User code - cannot touch hardware"] -->|"syscall instruction"| K["Kernel"]
  K -->|"checks every fd and pointer"| BAD["Bad fd or buffer: EBADF or EFAULT, no damage"]
  K --> FT["Per-process fd table: small integer slots"]
  FT -->|"slot points to"| OF["Open-file record: file, position, access mode"]
  OF -->|"open takes lowest unused slot, close frees it"| LIFE["Create and destroy pairing: close on every exit path"]

  K --> RC["Return convention: zero or more is success, -1 means failure and sets errno"]
  RC -->|"read returns 0"| EOF["End of input: stop, success"]
  RC -->|"-1 and errno is EINTR"| RETRY["Retry the call"]
  RC -->|"count below requested"| SHORT["Short read or write"]
  SHORT --> LOOP["Loop with done counter: p plus done, n minus done"]
  RETRY --> LOOP
  EOF --> LOOP

  U -->|"fork"| FK["fork: one call, two returns"]
  FK -->|"memory: copied, then private"| MEM["Parent and child variables are independent"]
  FK -->|"fd table copied, same open-file records"| OF
  FK --> ORD["Output order is not deterministic without wait"]
  FK -->|"child ends"| ZOM["Zombie: exit record kept by kernel"]
  ZOM -->|"parent calls waitpid or wait"| REAP["Reaped: status delivered, record deleted"]
  REAP --> ORD2["Child end is ordered before parent continues"]

  FK -->|"in child"| EX["execvp or execve"]
  EX -->|"replaces code, globals, heap, stack"| IMG["New program image"]
  EX -->|"keeps pid, parent, fd table"| FT
  FT -->|"O_CLOEXEC set"| CLO["Slot closed only when exec succeeds"]
  EX -->|"returns only on failure"| FAIL["perror then _exit, never fall through"]
  FAIL --> REAP
```

**How to read the map:** every arrow out of the kernel box is a result you must check. The fd table is the connecting piece. `fork` copies it, `exec` keeps it, and `O_CLOEXEC` is how you choose which slots survive.

### Side-by-Side Discrimination Table

| Pair | Use the first when… | Use the second when… | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **File descriptor** vs **open-file record** | You mean the integer your code holds (`3`, `4`). | You mean the kernel object with the position and access mode. | Thinking the number *is* the file. Two numbers can name one file, and one number can name different files over time. Forked processes share one record, so they share one offset. |
| **`read` returns `0`** vs **`read` returns `-1`** | The input has ended. Stop and treat it as success. | The call failed. Check `errno` (retry on `EINTR`, otherwise fail). | Treating `0` as an error prints a stale `perror` message. Treating `-1` as the end silently drops data. |
| **`errno` after failure** vs **`errno` after success** | The return value was `-1`. Read `errno` and copy it right away. | The call succeeded. Do not read it. | `errno` is not reset on success, so you print or act on an old, unrelated error. |
| **One `write` call** vs **`write_all` loop** | Never rely on this for a known byte count. | You must move exactly `n` bytes. Loop with `done`, pointer `p + done`, length `n - done`. | A short write loses the tail of your data without any error. |
| **`fork`** vs **`exec`** | You need a *new process* that keeps running your code. | You need the *current process* to become another program. | `exec` alone destroys your program. `fork` alone gives you two copies of the same program. |
| **`execvp`** vs **`execve`** | You have a bare name like `"ls"` and want `PATH` searched. | You have an explicit path or a custom environment (`envp`). | `execve("ls", …)` fails with `ENOENT` because it does not search `PATH`. |
| **`wait`** vs **`waitpid`** | Any child ending will do. | You need one specific child (give its pid). | Using `wait` when you need a particular child's status can hand you a different child's result. |
| **`_exit`** vs **`exit` / return from `main`** | In a forked child that should stop right after a failed `exec`. | In the parent or a normal program finishing up. | Without `_exit`, the child falls into the parent's code, and processes multiply. `exit` in the child flushes a buffer it copied from the parent, so text is duplicated. |
| **`O_CLOEXEC` set** vs **not set** | The descriptor is yours alone (a log, a config file). | The new program is *meant* to inherit it (for example, as its stdin). | A leaked descriptor stays open in the launched program. A flag set on the wrong slot closes something the new program needed. |
| **Running child** vs **zombie child** | The child is still executing. | The child has ended but nobody has waited for it. | Never reaping leaves exit records piling up in the kernel. |

### Interleaved Practice Set

Try each problem before opening the answer. They mix units on purpose, so you have to decide which idea applies instead of knowing it from the heading.

> [!question] **Problem 1: The mystery of the missing "Starting"**  
> A program's `stdout` is piped (not a terminal). It runs this:
>
> 
>
```c
printf("Starting");            /* no newline, no fflush */
pid_t pid = fork();
if (pid == 0) {
    execvp("ls", (char *[]){"ls", NULL});
    perror("execvp");
    _exit(127);
}
waitpid(pid, NULL, 0);
```
>
> (a) If `ls` runs successfully, how many times does `Starting` appear in the output, and where? (b) What would change if the `perror` and `_exit` lines were missing and `execvp` failed?

> [!check]- Answer & Why  
> **(a)** Once, and *after* the `ls` output. The child's copy of the unflushed `"Starting"` is thrown away when `exec` replaces its memory, because the buffer lived in the old image. The parent's own copy survives. It is flushed only when the parent exits, which happens after `waitpid` returns, which is after `ls` has finished.
>
> **(b)** The child would fall through into the parent's code. It would skip the `if`, call `waitpid` on a pid it did not create (getting an error), reach the end of `main`, and exit normally. That flushes its *copied* buffer. So `Starting` would be printed twice, and you would have two copies of your program running.
>
> **Units combined:** buffered output copied by `fork`, `exec` replacing the image, `wait` ordering, and the "never fall through after a failed exec" rule.

> [!question] **Problem 2: Where did stdin go?**  
> A program does this before launching `wc`:
>
> 
>
```c
close(0);
int fd = open("data.txt", O_RDONLY);   /* what number does fd get? */
pid_t pid = fork();
if (pid == 0) {
    execvp("wc", (char *[]){"wc", NULL});
    perror("execvp");
    _exit(127);
}
waitpid(pid, NULL, 0);
```
>
> (a) What value does `fd` get, and what does `wc` end up reading? (b) Now the `open` call is changed to `O_RDONLY | O_CLOEXEC`. What does `wc` do now?

> [!check]- Answer & Why  
> **(a)** `fd` is `0`. `open` returns the lowest unused slot, and you just freed slot 0. The fd table survives both `fork` and `exec`, so `wc` starts with `data.txt` as its standard input and counts that file.
>
> **(b)** With `O_CLOEXEC`, the kernel closes slot 0 when `exec` *succeeds*. `wc` then starts with no stdin, and its `read(0, …)` returns `-1` with `EBADF`, so it reports an error instead of counting. The flag is for descriptors you want to keep *away* from the new program. Here the new program needed it, so the flag causes the bug.
>
> **Units combined:** lowest-unused-slot rule, descriptor inheritance across `fork` and `exec`, close-on-exec, and the kernel's `EBADF` check.

> [!question] **Problem 3: Spot all the bugs**  
> This function is meant to copy a file to standard output. List every problem you can find.
>
> 
>
```c
int show(const char *path) {
    int fd = open(path, O_RDONLY);
    char buf[4096];
    ssize_t r = read(fd, buf, sizeof buf);
    if (r == 0) {
        perror("read");
        return 1;
    }
    write(1, buf, sizeof buf);
    return 0;
}
```

> [!check]- Answer & Why
>
> 1. **`open` is not checked.** If it returns `-1`, the later `read` fails with `EBADF`.
> 2. **`r == 0` treated as an error.** `0` means end of input (here, an empty file). It is success, and `perror` would print a stale message.
> 3. **`r < 0` is never checked.** A real failure, or `EINTR`, goes undetected.
> 4. **Only one `read`.** A file bigger than 4096 bytes, or a pipe that delivers a short read, is only partly copied. It needs a loop that continues until `read` returns `0`.
> 5. **`write(1, buf, sizeof buf)`** writes the whole 4096 bytes, including garbage. It should write `r` bytes, the count `read` gave you.
> 6. **The `write` result is ignored.** It may be short, so use a `write_all` loop that retries on `EINTR`.
> 7. **`fd` is never closed**, on any path. Descriptors need the same create/destroy pairing as heap memory, so use a single exit that calls `close`.
>
> **Units combined:** the return convention, the robust I/O loop invariants, and descriptor lifecycle.

> [!question] **Problem 4: Three workers, eight processes?**
>
> 
>
```c
for (int i = 0; i < 3; i++) {
    if (fork() == 0) {
        do_work(i);          /* prints "worker i done" */
    }
}
while (wait(NULL) > 0) { }
```
>
> (a) How many processes exist in total, counting the original? (b) What one line fixes the program so that exactly 3 children exist? (c) Can you predict the order of the "worker done" lines? (d) Why does the `wait` loop eventually stop?

> [!check]- Answer & Why  
> **(a)** 8. A child that finishes `do_work` falls back into the `for` loop and keeps forking, so each process creates more. The count doubles each iteration (1 → 2 → 4 → 8).
>
> **(b)** Add `_exit(0);` right after `do_work(i);`, inside the `if` block. The child then never reaches the loop again.
>
> **(c)** No. Without synchronization the scheduler decides the order, and the order can change from run to run. `wait` only guarantees that a child's end happens before the parent continues past it. It does not order siblings relative to each other.
>
> **(d)** `wait` returns `-1` with `ECHILD` once no children remain, which ends the loop. In real code you would also retry if `errno` is `EINTR`, because that `-1` is not the end.
>
> **Units combined:** `fork`'s two returns, the missing-`_exit` trap, non-deterministic ordering, and the `wait`/`ECHILD`/`EINTR` rules.

### Novel Transfer Challenge

> [!question] **The logged launcher**  
> You are asked to write `int run_logged(const char *cmd, int logfd)`. It must start the program `cmd` (a bare name like `"date"`), wait for it, and write one line to a log file describing what happened, for example `date: exited 0` or `nosuchprog: exec failed: No such file or directory`.
>
> The log file is opened once by the caller, and you want to be sure that **no launched program ever inherits it**. Describe your design step by step. Say which calls you use, where each one goes, and what you check after each. Address these four points:
>
> 1. How should the caller open the log file?
> 2. What does the child do, and what must it do if the program cannot be started?
> 3. What does the parent do to learn the outcome safely?
> 4. How do you build and write the log line without a short-write bug, a wrong length, or a lost `errno`?
>
> Also say whether an exit code of `127` in the log would prove that the exec failed.

> [!check]- Answer & Why  
> **1. Opening the log.** `logfd = open("launcher.log", O_WRONLY | O_CREAT | O_TRUNC | O_CLOEXEC, 0644);` and check for `-1`. `O_CLOEXEC` means the launched program does not get the log descriptor. The flag acts only when `exec` succeeds, so the child can still use `logfd` itself if the exec fails.
>
> **2. The child.** Call `fork()` and check for `-1` (no child exists, so log the failure and return an error). In the child (`pid == 0`), call `execvp(cmd, argv)`, where `argv` is `{cmd, NULL}`. `execvp` is the right choice because `cmd` is a bare name that needs a `PATH` search, and `argv` must end with `NULL`. The very next lines are the failure path: save `int e = errno;`, write a line such as `"<cmd>: exec failed: <strerror(e)>\n"` to `logfd`, then `_exit(127)`. The child uses `_exit`, never `return` or `exit`, so it cannot fall into the parent's code or flush copied buffers. The parent and child share one open-file record and therefore one offset, so the child's line and the parent's later lines do not overwrite each other.
>
> **3. The parent.** Call `waitpid(pid, &status, 0)` in a loop that retries when it returns `-1` with `errno == EINTR`. Any other `-1` is a real failure. Then decode: if `WIFEXITED(status)`, the code is `WEXITSTATUS(status)`. `waitpid` also reaps the child, so no zombie is left. It also orders the child's end before the parent writes its summary line.
>
> **4. Writing the line.** Build it with `snprintf` into a buffer and keep the length it returns. Hand `write_all(logfd, line, len)` that length, not `sizeof line`, because only the first `len` bytes are valid and the buffer is not a string for the kernel's purposes. `write_all` uses a `done` counter and retries on `EINTR`. Copy `errno` into a local *before* any other call (such as the logging `write`), because a later call may change it, and read it only after a `-1` return.
>
> **Does `127` prove the exec failed?** No. The program you launched could itself exit with 127 for its own reasons. The child's "exec failed" line in the log is the evidence, since only the failure branch writes it.
>
> **How the units combine:** descriptor ownership and `O_CLOEXEC` (Unit 1), return-value and `errno` discipline plus `write_all` (Units 1–2), `fork` and `waitpid` with `EINTR` and zombie reaping (Unit 3), and `execvp`, `NULL`-terminated `argv`, and the `perror`/`_exit` failure branch (Unit 4).
