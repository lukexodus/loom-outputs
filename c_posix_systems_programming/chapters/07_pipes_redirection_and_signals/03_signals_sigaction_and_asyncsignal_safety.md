## Signals, sigaction, and Async-Signal Safety

### Advance Organizer

**Where you are.** In this chapter you have learned to start processes (`fork`, `execve`), wait for them (`waitpid`), and rewire their file descriptors (`pipe`, `dup2`). In all of that, things happened *when your code asked for them*. This unit covers events that arrive *when your code did not ask*: the user presses Ctrl-C, or a child process you forked finishes.

**Prerequisites, one line each.**

- **ch07.it02:** `dup2` edited one slot in a per-process table that the kernel keeps for you. The kernel also keeps a per-process table of *signal handlers*, and `sigaction` fills it in.
- **ch02.it03:** the optimizer compiles your code assuming you obey the language's rules. A variable changed in a way the compiler cannot see breaks that contract.

**The problem this unit solves.** Two jobs that every long-running program has:

1. Exit *cleanly* on Ctrl-C: free memory, finish writing output, return a normal exit status.
2. Never leave zombies (finished children nobody has waited for) when children finish at unpredictable moments.

**Vocabulary, defined now.**

- A **signal** is a small numbered notification the kernel delivers to a process. **SIGINT** (number 2) is what Ctrl-C sends to the *foreground* process, the one currently reading your keyboard. **SIGCHLD** means "one of your children changed state," for example by exiting.
- Every signal has a **default action**. For SIGINT it is "terminate the process." For SIGCHLD it is "ignore."
- A **handler** is a function you register to run *instead of* the default action.

**Three new ideas (this unit's whole budget):**

1. Signals and `sigaction` handlers.
2. Async-signal-safe functions (the short list of calls allowed inside a handler).
3. The flag-and-handle pattern with `volatile sig_atomic_t`.

> [!question] Entry Prediction  
> A program calls `malloc(4096)` into `buf`, then runs `for (int i = 0; i < 10; i++)`, printing a line and calling `sleep(1)` each time. After the loop it prints `"done"` and calls `free(buf)`. It sets up **no** signal handling. You start it in a terminal and press Ctrl-C about 2.5 seconds in.
>
> (a) Does `"done"` print? (b) Does `free(buf)` run? (c) What does `echo $?` show right afterward? Commit to answers and a reason for each before opening the key.

> [!check]- Answer & Why  
> (a) No. (b) No. (c) `130`.
>
> **Why:** with no handler registered, SIGINT's default action is "terminate the process." The *kernel* carries that out directly. It never returns to your code, so no further instruction of yours executes, including the ones after the loop. The kernel reclaims the process's memory, so nothing is lost at the operating-system level. But anything that depended on *your* cleanup code is gone. If `stdout` were redirected to a file, lines still sitting in the stdio buffer would be lost too, because the process never flushed them. The shell reports a process killed by a signal as 128 + the signal number. SIGINT is 2, so the status is 130.
>
> The rest of this unit is about running *your* code in that moment instead.

### Concrete-to-Abstract Model

#### Concrete case: a loop that survives Ctrl-C

Read this program completely before the diagram. The bracketed labels `[1]` to `[8]` are referenced in the trace.

```c
#define _POSIX_C_SOURCE 200809L
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

static volatile sig_atomic_t got_sigint = 0;   /* [1] the mailbox          */

static void on_sigint(int signo)               /* [2] the handler          */
{
    (void)signo;
    got_sigint = 1;                            /*     its ONLY job         */
}

int main(void)
{
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);                 /* [3] zero unused fields   */
    sa.sa_handler = on_sigint;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    if (sigaction(SIGINT, &sa, NULL) == -1) {  /* [4] register handler     */
        perror("sigaction");
        return 1;
    }

    char *buf = malloc(4096);
    if (buf == NULL) { perror("malloc"); return 1; }

    unsigned long iter = 0;
    while (!got_sigint) {                      /* [5] poll the mailbox     */
        iter++;
        snprintf(buf, 4096, "iteration %lu", iter);
        puts(buf);
        sleep(1);                              /* [6] blocked in kernel    */
    }
    printf("caught SIGINT after %lu iterations, cleaning up\n", iter);
    free(buf);                                 /* [7] cleanup in main      */
    return 0;                                  /* [8] exit status 0        */
}
```

Build it with `gcc -std=c11 -Wall -Wextra -g -o sig sig.c`. The `#define _POSIX_C_SOURCE` line at the top makes `sigaction` and `sleep` visible under strict `-std=c11`.

#### Structural picture

The diagram shows who is running at each moment when Ctrl-C lands during `sleep`.

```mermaid
sequenceDiagram
    participant U as User
    participant K as Kernel
    participant M as main
    participant H as on_sigint
    M->>K: sleep(1), process blocked in kernel
    U->>K: Ctrl-C, SIGINT marked pending
    K->>M: wake sleep, save registers and PC in a signal frame
    K->>H: set PC to handler, run it on main's own stack
    H->>H: got_sigint = 1
    H->>K: return, kernel restores saved registers
    K->>M: sleep returns early
    M->>M: loop test sees got_sigint is 1
    M->>M: free(buf), return 0
```

#### The invariant

You already know that `call` pushes a return address and `ret` pops it. Signal delivery is the same mechanism, started by the kernel instead of by an instruction in `main`:

> **A signal handler is an uninvited function call.** The kernel pauses the program at an arbitrary point, saves the registers (including the program counter), runs the handler on top of the existing stack, and resumes the program only after the handler returns.

Two consequences drive everything below.

1. **Main is frozen mid-task while the handler runs.** Whatever `main` was halfway through (a heap update, a half-filled buffer) stays half-done.
2. **The only safe channel is a variable main polls.** The handler leaves a note, and `main` reads it later at a point *it* chose.

### Worked -> Faded Practice + Misconception Repair

#### Worked trace: Ctrl-C at t = 2.5 s

| Step | Event | Who runs | `got_sigint` | Why it happens |
| --- | --- | --- | --- | --- |
| 1 | `[4]` `sigaction` call | main | 0 | Kernel stores "SIGINT → `on_sigint`" in this process's handler table. |
| 2 | t = 0 s, 1 s, 2 s: print, then `[6]` `sleep` | main, then kernel | 0 | During `sleep`, main is not on the CPU. Screen shows iterations 1, 2, 3. |
| 3 | t = 2.5 s: Ctrl-C | terminal driver, kernel | 0 | Kernel marks SIGINT **pending** (delivery requested, not yet performed). |
| 4 | Kernel wakes the process | kernel | 0 | Before returning to user mode it checks for pending signals. It finds one with a handler. |
| 5 | Kernel builds a signal frame | kernel | 0 | Saves main's registers and PC on the stack, then points the PC at `on_sigint`. |
| 6 | `[2]` handler runs | `on_sigint` | 0 → **1** | One plain store. Returning triggers the kernel's restore step. |
| 7 | `sleep` returns early | main | 1 | Main resumes at the exact instruction it left. `sleep` reports the unslept time. |
| 8 | `[5]` loop test | main | 1 | `!got_sigint` is false, so the loop ends. |
| 9 | `[7]`, `[8]` | main | 1 | Cleanup runs in `main`, which is in a known-consistent state. |

Observable result: iterations 1 to 3, then `caught SIGINT after 3 iterations, cleaning up`. `echo $?` prints `0`.

Run `valgrind --leak-check=full ./sig`, press Ctrl-C, and check the summary. It should report that all heap blocks were freed. Compare that with the entry prediction, where the kill left no chance to run cleanup.

#### Why each ingredient of `[1]`–`[4]` exists

| Ingredient | What it is | What breaks without it |
| --- | --- | --- |
| `sigaction` | The reliable registration call. Its struct has `sa_handler` (the function, `void f(int)`), `sa_mask` (extra signals held back while the handler runs; the signal being handled is held back automatically), and `sa_flags` (option bits). | The older `signal()` call behaves differently across systems, so use `sigaction`. |
| `memset(&sa, 0, …)` | Zeroes fields you did not set. | Garbage in `sa_flags` is an uninitialized read (ch02.it03). |
| `sa_flags = 0` (no `SA_RESTART`) | A blocked `read` or `sleep` is *interrupted* by the signal. `read` returns -1 with `errno == EINTR`, the case from ch06.it02. | With `SA_RESTART`, the kernel silently resumes a blocked `read`, and `main` would not see the flag until data arrived. |

#### Why `volatile sig_atomic_t`

Try this, since the optimizer is part of the story. Compile the tiny file below with `gcc -O2 -S` and read the assembly.

```c
int flag = 0;                 /* NOT volatile */
void spin(void) { while (!flag) { } }
```

[Inference: the exact output varies by compiler version.] Typically, gcc loads `flag` **once** and then jumps to itself forever. The compiler reasons that nothing in the loop writes `flag`, so its value cannot change. That is the ch02.it03 contract in action: the optimizer assumes no one modifies your variables behind its back. A handler *is* that someone.

- **`volatile`** tells the compiler that every read must really go to memory, and none may be skipped or cached in a register.
- **`sig_atomic_t`** is an integer type whose reads and writes are guaranteed to happen as one indivisible step, so `main` can never see a half-written value. Only plain reads and plain writes carry that guarantee. `flag++` does not.

This pair is the standard-guaranteed way to share a value between a handler and `main`. It is not a general recipe for sharing data in other situations; later units cover those.

#### What a handler may call

**Async-signal-safe** means "safe to call at any moment, including while the program is paused in the middle of anything." ("Async" means the event arrives at a time the program did not choose.) POSIX publishes the list in `man 7 signal-safety`.

| Safe inside a handler (examples) | Not safe inside a handler (examples) |
| --- | --- |
| `write`, `read`, `close`, `dup2`, `_exit`, `waitpid`, `kill`, `getpid`, `sigaction` | `printf`, `fprintf`, `puts`, `snprintf`, `perror`, `strerror` |
| Plain reads and writes of a `volatile sig_atomic_t` | `malloc`, `calloc`, `realloc`, `free` |
| Local variables of the handler itself | `exit` (use `_exit`), `fopen`, anything that takes or modifies library-internal state |

Rule of thumb: if a function uses a buffer, a lock, or the heap *internally*, it is not on the list. Note that `snprintf` is **not** safe even though it prints nothing. When in doubt, check the man page.

#### Misconception repair

> [!question] Misconception 1: "The handler runs in a separate thread, so main keeps going while it runs."  
> A *thread* (a topic for a later unit) would be a second line of execution running at the same time as main. Using gdb, find evidence for or against that claim. Run `gdb ./sig`, then type `run`, press Ctrl-C (gdb stops the program), then `break on_sigint`, then `signal SIGINT`, then `bt`. What shape does the backtrace have, and what does it say about where the handler runs?

> [!check]- Answer & Why  
> Typical shape (function names differ across libc versions):
>
> 
>
```
#0  on_sigint (signo=2) at sig.c:10
#1  <signal handler called>
#2  0x... in clock_nanosleep ...
#3  0x... in sleep ...
#4  0x... in main () at sig.c:33
```
>
> The handler's frame sits **on top of main's frames in the same stack**. `<signal handler called>` marks the kernel's signal frame, the saved registers from step 5 of the trace. There is no second stack and no second line of execution. Main is *frozen* at the `sleep` call until the handler returns. That freeze is exactly why unsafe calls are dangerous: the handler can run while main is in the middle of anything.

> [!question] Misconception 2: "It's fine to call `printf` or `free` inside a handler. It worked when I tried it."  
> For each row, say what goes wrong. Main was interrupted:  
> (i) inside `malloc`, midway through relinking a free-list node; the handler calls `malloc` or `free`;  
> (ii) inside `printf`, with its buffer half-filled; the handler calls `printf`;  
> (iii) just after `free(p)` ran; the handler calls `free(p)`.

> [!check]- Answer & Why  
> (i) The allocator's internal list is a chain of `next` links, like the containers you audited. The handler walks a list that is in a half-updated state, which corrupts the heap. Alternatively, the allocator guards itself with an internal **lock** (a do-not-disturb sign meaning "one caller at a time"). Frozen `main` holds that lock and cannot release it until the handler returns, while the handler waits for the lock. Neither can proceed. That is a **deadlock**.
>
> (ii) The handler's text lands in the wrong place in the buffer, producing garbled or lost output, or the same lock problem occurs. Which one you get depends on the C library.
>
> (iii) A double free, which you know from ch05 is undefined behavior.
>
> "It worked when I tried" proves nothing. The dangerous window is a few instructions wide, and undefined behavior (ch02.it03) does not promise a crash. **Fix:** the handler sets a flag, and `main`, once it sees the flag, does the `printf`/`free` itself. At that point main is at a known place, not mid-update.

#### Faded practice: finish a SIGCHLD reaper

A **reaper** collects the exit status of finished children so they do not stay zombies. A parent forks three children that each `sleep(2)` and then `_exit(0)`, so all three finish at almost the same moment. Here is the handler skeleton and the registration:

```c
#include <errno.h>
#include <sys/wait.h>

static void on_sigchld(int signo)
{
    int saved_errno = errno;
    (void)signo;
    /* TODO 1: reap every child that has already exited, without blocking */
    /* TODO 2: restore errno */
}

/* in main: */
struct sigaction sc;
memset(&sc, 0, sizeof sc);
sc.sa_handler = on_sigchld;
sigemptyset(&sc.sa_mask);
sc.sa_flags = SA_RESTART;
sigaction(SIGCHLD, &sc, NULL);
```

Design note: SIGINT uses `sa_flags = 0` because we *want* blocked calls to wake up. SIGCHLD is bookkeeping, so we use `SA_RESTART` to keep unrelated `read` calls from failing with `EINTR`. (`sleep` returns early on any handled signal regardless, which is harmless in a loop.)

> [!question] Fill in TODO 1 and TODO 2. Hints: `waitpid(-1, &status, WNOHANG)` means "any child; return immediately if none has exited yet." It returns the child's pid on success, `0` if children exist but none has exited, and `-1` if there are no children. Then answer: why a `while` loop instead of one `waitpid` call? And why save and restore `errno`?

> [!check]- Answer & Why
>
> 
>
```c
while (waitpid(-1, NULL, WNOHANG) > 0) { }   /* TODO 1 */
errno = saved_errno;                          /* TODO 2 */
```
>
> **Why a loop:** standard signals do **not queue**. Pending is a yes/no bit, not a counter. If three children exit while SIGCHLD is already pending, the handler may run only *once*. A single `waitpid` would reap one child and leave two zombies forever. The loop drains everything that is ready.
>
> **Why `WNOHANG`:** a handler must never block. Without it, `waitpid` would wait for a child that is still running, and `main` would be frozen the whole time.
>
> **Why the loop ends correctly:** it stops on `0` (children exist but none ready) or `-1` with `ECHILD` (no children left).
>
> **Why save and restore `errno`:** `waitpid` sets `errno` (the final `ECHILD`, for example). If `main` had just failed a call and was about to read `errno`, the handler would have silently overwritten it. Saving at entry and restoring at exit makes the handler invisible to `main`.

### Exit Check (Production & Transfer)

> [!question] Question 1 (causal explanation)  
> A teammate's SIGTERM handler is shown below. `table` is a global pointer to heap memory that `main` uses continuously.
>
> 
>
```c
static void on_sigterm(int signo)
{
    printf("shutting down\n");
    free(table);
    exit(0);
}
```
>
> Name at least three distinct problems, and explain in one sentence why "it never crashed in our tests" is not evidence of safety. Then describe the corrected design.

> [!check]- Answer & Why
>
> 1. **`printf`** is not async-signal-safe: it may be interrupting `main` inside its own `printf`, with the stdio buffer or lock in a half-finished state.
> 2. **`free(table)`** is unsafe for two reasons. It may interrupt `main` inside `malloc` or `free`. And even if it does not, `main` may be using `table` at that very instant, so it becomes a dangling pointer, or a double free when `main` later frees it too.
> 3. **`exit(0)`** runs exit-time cleanup and flushes stdio buffers, none of which is safe at an arbitrary point. `_exit` is on the safe list, though skipping cleanup is rarely what you want here.
>
> **"It never crashed" proves nothing** because the bad window is only a few instructions wide and the contract is undefined behavior: the program is allowed to work a thousand times and fail on the next.
>
> **Corrected design:** the handler does only `got_sigterm = 1;` (declared `volatile sig_atomic_t`). `main` polls it, then prints, frees `table`, and returns normally from a point where it knows its own state.

> [!question] Question 2 (unaided production gate)  
> **Close this page and write from a blank file** `gate.c`:
>
> - On **SIGINT**, the program must stop its main loop, free its resources, and return exit status 0.
> - On **SIGCHLD**, it must reap all finished children.
> - Handlers may call only async-signal-safe functions.
>
> Required behavior: `malloc` a 4096-byte buffer; install both handlers with `sigaction`; fork three children that each `sleep(2)` then `_exit(0)`; then loop once per second (`snprintf` into the buffer, `puts`, `sleep(1)`) until SIGINT is flagged. Free the buffer through a single exit path.
>
> **Verify:**
>
> 1. Run `./gate`. After 3 seconds, in a second terminal run `ps -o pid,stat,cmd --ppid $(pgrep -o gate)`. No process should show state `Z` (`pgrep -o` picks the oldest match, which is the parent).
> 2. Comment out the SIGCHLD registration and rerun. The finished children should now appear as `Z` (`<defunct>`). This is the zombie from ch06.it03, caused by exactly this missing line.
> 3. Press Ctrl-C and check `echo $?` is `0`.
> 4. Run under `valgrind --leak-check=full ./gate`. Expect "All heap blocks were freed."

> [!check]- Answer & Why  
> One correct solution:
>
> 
>
```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/wait.h>
#include <unistd.h>

static volatile sig_atomic_t got_sigint = 0;

static void on_sigint(int signo) { (void)signo; got_sigint = 1; }

static void on_sigchld(int signo)
{
    int saved_errno = errno;
    (void)signo;
    while (waitpid(-1, NULL, WNOHANG) > 0) { }
    errno = saved_errno;
}

static int install(int signo, void (*fn)(int), int flags)
{
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = fn;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = flags;
    return sigaction(signo, &sa, NULL);
}

int main(void)
{
    char *buf = NULL;
    unsigned long tick = 0;
    int rc = 1;

    if (install(SIGINT, on_sigint, 0) == -1 ||
        install(SIGCHLD, on_sigchld, SA_RESTART) == -1) {
        perror("sigaction");
        return 1;
    }
    buf = malloc(4096);
    if (buf == NULL) { perror("malloc"); return 1; }

    for (int i = 0; i < 3; i++) {
        pid_t pid = fork();
        if (pid == -1) { perror("fork"); goto out; }
        if (pid == 0) { sleep(2); _exit(0); }
    }
    while (!got_sigint) {
        snprintf(buf, 4096, "tick %lu", ++tick);
        puts(buf);
        sleep(1);
    }
    puts("SIGINT: shutting down");
    rc = 0;
out:
    free(buf);
    return rc;
}
```
>
> **Rubric (what each part earns):**
>
> - Both handlers touch only `got_sigint`, `waitpid`, and `errno`, all on the safe list. `puts`, `snprintf`, and `free` run in `main` only.
> - `got_sigint` is `volatile sig_atomic_t`, so the loop test cannot be hoisted out by the optimizer.
> - The SIGCHLD handler uses a `WNOHANG` loop (signals do not queue) and saves and restores `errno`.
> - SIGINT uses `sa_flags = 0`, so blocked calls wake. SIGCHLD uses `SA_RESTART`, so bookkeeping does not disturb other calls.
> - Children use `_exit`, not `exit`, so they do not flush a duplicated copy of the parent's stdio buffer.
> - Handlers are inherited across `fork`, so children also have a SIGINT handler that only sets a flag. They finish their 2-second sleep instead of dying on Ctrl-C, which is harmless here.
> - Single exit path (`goto out`) frees the buffer on every route.
>
> **Boundary to know about:** if SIGINT arrives *after* the loop test but *before* `sleep` begins, the program sleeps its full second before noticing the flag. In this program the worst case is a one-second delay. Closing that window completely needs signal masking, which this unit does not cover.

### Retention Anchors

**Core primitives**

- **Signal:** a numbered kernel notification. SIGINT is Ctrl-C, SIGCHLD means a child changed state.
- **`sigaction`:** registers a handler (`sa_handler`, `sa_mask`, `sa_flags`). Zero the struct first.
- **Handler:** an uninvited function call that borrows `main`'s stack.
- **`volatile sig_atomic_t`:** the standard-guaranteed variable type for handler-to-main notes.
- **Async-signal-safe:** the list in `man 7 signal-safety` (`write`, `waitpid`, `_exit`, …).

**Causal edges**

- Signal arrives → kernel pauses the program at an arbitrary instruction → handler runs on the same stack → main resumes only after return.
- Main paused mid-update → library state is half-finished → `printf`, `malloc`, and `free` inside a handler can corrupt it or deadlock.
- Optimizer assumes no outside writer → a plain `int` flag may be cached in a register → loop never ends → use `volatile`.
- Standard signals do not queue → one SIGCHLD may stand for many exits → reap in a `WNOHANG` loop.
- Handler calls a function that sets `errno` → `main`'s pending `errno` is clobbered → save and restore.
- `sa_flags = 0` → blocked calls return `EINTR` (ch06.it02) → main wakes up and checks the flag.

**Boundary conditions**

- The flag pattern has a small window between the flag check and entering a blocking call. A full fix needs signal masking, which is not covered here.
- SIGKILL and SIGSTOP cannot be caught or handled.
- `volatile sig_atomic_t` is for handler-to-main notes. It is not a general tool for sharing data elsewhere.
- A handler must be short and must never block.
- Absence of a crash is not evidence of safety, since this is undefined behavior (ch02.it03).

**Spiral links**

- ch02.it03: the optimizer's assumptions are why `volatile` exists.
- ch06.it02: `EINTR` and `SA_RESTART` are two answers to the same question, "what happens to a blocked call when a signal arrives?"
- ch06.it03: SIGCHLD plus a `WNOHANG` loop is how a long-running parent avoids zombies without blocking in `waitpid`.

**Looking ahead:** the next chapter builds programs that wait on outside events for long periods. The habits from this unit carry over: wait in a blocking call, wake on interruption, check a flag, and do cleanup from `main`, never from inside the handler.
