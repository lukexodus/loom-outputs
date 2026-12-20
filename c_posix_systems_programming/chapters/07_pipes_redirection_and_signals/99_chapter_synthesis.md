## Chapter 7 Synthesis: Pipes, Redirection, and Signals

This chapter has one recurring question: **who still holds which descriptor, and what can interrupt the program while it waits?** Pipes decide whether a `read` ever sees EOF. `dup2` decides which program uses the pipe as its stdin or stdout. Signals decide whether a waiting program gets woken up, and what it may safely do when it is.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph U1["Unit 1: pipe"]
        P1["pipe creates fds[0] read end and fds[1] write end"]
        P2["fork copies descriptors"]
        P3["Write-end holders go up"]
        P4["close or process exit lowers holders"]
        P5{"Holders at 0 and buffer empty?"}
        P6["read returns 0 = EOF"]
        P7["read blocks: possible hang"]
    end

    subgraph U2["Unit 2: dup2 and pipelines"]
        D1["Child: dup2 pipe end onto fd 0 or 1"]
        D2["Child: close all original pipe ends"]
        D3["exec new program"]
        D4["Parent: close all pipe ends, waitpid every child"]
    end

    subgraph U3["Unit 3: signals"]
        S1["Signal arrives: SIGINT or SIGCHLD"]
        S2["Handler runs on main's stack"]
        S3["Handler only sets volatile sig_atomic_t flag or calls safe functions"]
        S4["Blocked read or write returns -1 with EINTR"]
        S5["main checks flag, cleans up, reaps with WNOHANG loop"]
    end

    P1 --> P2 --> P3
    P3 --> P5
    P4 --> P5
    P5 -->|yes| P6
    P5 -->|no| P7
    P2 --> D1 --> D2 --> D3
    D2 -->|lowers holders| P4
    D4 -->|lowers holders| P4
    D4 -->|missed close| P7
    S1 --> S2 --> S3
    S1 -->|if main is blocked| S4
    S4 --> S5
    S3 --> S5
    P7 -.->|Ctrl-C wakes a stuck program| S1
    S5 -->|close ends, waitpid| D4
===END_MERMAID_DIAGRAM===
```

**How to read it:** Every route to "EOF" goes through the holder count. Every route to "hang" is a holder you forgot. Signals are the outside event that can wake a blocked program, but only the flag pattern lets `main` act on that wake-up safely.

### Side-by-Side Discrimination Table

| Confusable pair | Reach for **A** when… | Reach for **B** when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Read end vs write end** (`fds[0]` vs `fds[1]`) | A: a process consumes data, so keep `fds[0]` and close `fds[1]`. | B: a process produces data, so keep `fds[1]` and close `fds[0]`. | A reader that keeps `fds[1]` open never sees EOF, so it hangs. A stray read end is only a leaked descriptor. |
| **"Writer finished" vs "EOF"** | A: you want to know the writer is done writing. | B: EOF is only the kernel saying zero write ends are open and the buffer is drained. | Waiting for EOF while some process (even you) still holds a write end gives a hang. |
| **Byte stream vs message** | A: you read bytes and count or delimit them yourself (length prefix, newline). | B: you assume one `write` equals one `read`. A pipe never promises this. | Reads return partial or merged "messages". `PIPE_BUF` only stops interleaving between writers. |
| **`dup2` in the child before `exec` vs after** | A: call `dup2` and `close` before `exec`, because the new program inherits the slots. | B: code after a successful `exec` never runs. | A `dup2` after `exec` does nothing, so the program uses the wrong stdin or stdout. |
| **`_exit` vs `return` after failed `exec`** | A: in the child, call `_exit` if `exec` fails. | B: `return` is for `main`'s normal flow. | A returning child becomes a second copy of your program. |
| **Parent closes pipe ends vs keeps them** | A: after forking every stage, the parent closes all of its copies. | B: keep an end only if the parent really reads or writes it. | A leftover parent write end means the last stage never gets EOF. |
| **Pipeline status vs every stage's status** | A: for the final result, use the last stage's status, as a shell does. | B: `waitpid` every child anyway, and inspect earlier statuses if you care. | A failed early stage can hide behind a "successful" exit. Unreaped children linger. |
| **Plain `int` flag vs `volatile sig_atomic_t`** | A: a variable only `main` touches. | B: a variable a handler writes and `main` reads. | With a plain `int`, the compiler may cache it in a register, so the loop never ends. |
| **`write` vs `printf` in a handler** | A: `write` is async-signal-safe, so it is fine in a handler. | B: `printf`, `malloc`, and `free` touch library state that `main` may have paused halfway through. | Corrupted state or deadlock, at random and hard to reproduce. |
| **One `waitpid` vs `WNOHANG` loop in a SIGCHLD handler** | A: one `waitpid` is enough only if exactly one child exited. | B: standard signals don't queue, so loop `waitpid(-1, …, WNOHANG)` until it returns `0` or `-1`. | Zombies pile up when several children exit at once. |
| **Catchable vs uncatchable signals** | A: SIGINT and SIGCHLD can be handled with `sigaction`. | B: SIGKILL and SIGSTOP cannot be caught or handled. | Registering a handler for B fails, so plan cleanup around other signals. |

### Interleaved Practice Set

> [!question] **Problem 1: The pipeline that never ends**  
> A student builds `ls | wc -l`. They create the pipe, fork two children, and in each child run `dup2` onto fd 0 or fd 1, `close` both original pipe ends, and `exec`. The parent then calls `waitpid` on both children **without closing its own copies** of `fds[0]` and `fds[1]`. `ls` finishes and exits, but `wc` never prints a number. Explain why. Name the exact descriptor responsible and the one-line fix.

> [!check]- Answer & Why  
> The parent still holds `fds[1]`, the pipe's write end. When `ls` exits, the holder count drops, but it doesn't reach 0, because the parent is a holder. The buffer drains, yet `wc`'s `read` blocks instead of returning `0`. Meanwhile the parent sits in `waitpid` for `wc`, and `wc` waits for EOF that only the parent can cause. That is a cycle, and it hangs.
>
> **Fix:** after forking both children and before `waitpid`, the parent must `close(fds[0])` and `close(fds[1])`.
>
> **Why it matters:** "the writer finished" is not EOF. EOF means zero write ends open in any process, and `fork` multiplied the holders.

> [!question] **Problem 2: Three children, one signal**  
> A parent runs a 4-stage pipeline (so 3 pipes and 4 children) and has a SIGCHLD handler:
>
> 
>
```c
int done = 0;
void on_chld(int s) {
    printf("child finished\n");
    waitpid(-1, NULL, 0);
    done++;
}
```
>
> Three children exit at nearly the same moment. Name **four** separate problems with this handler, and write the corrected version.

> [!check]- Answer & Why
>
> 1. **`printf` is not async-signal-safe.** `main` may be paused inside `printf` or `malloc`, so the handler can corrupt library state or deadlock. Use `write` instead.
> 2. **One `waitpid` for many exits.** Standard signals don't queue, so one SIGCHLD may stand for three exits. Two children stay zombies. Reap in a `WNOHANG` loop.
> 3. **Blocking `waitpid(…, 0)`.** If nothing is left to reap, the handler hangs `main`. `WNOHANG` returns immediately instead.
> 4. **`int done` should be `volatile sig_atomic_t`**, and `errno` should be saved and restored, because `waitpid` can overwrite the `errno` that `main` was about to check.
>
> 
>
```c
volatile sig_atomic_t reaped = 0;
void on_chld(int s) {
    int saved = errno;
    while (waitpid(-1, NULL, WNOHANG) > 0)
        reaped++;
    errno = saved;
}
```
>
> Register it with a zeroed `struct sigaction`. Also remember that reaping inside a handler doesn't change the rule that the parent must close its pipe ends.

> [!question] **Problem 3: Ctrl-C at the wrong moment**  
> A parent forks a child that writes log lines into a pipe, and the parent loops `read(fds[0], buf, n)` until EOF. The parent has a SIGINT handler (`sa_flags = 0`) that sets `volatile sig_atomic_t stop = 1`. The user presses Ctrl-C while the parent is blocked in `read`. (a) What does `read` return? (b) Why does the program need the `stop` flag at all? (c) The loop is `while ((n = read(...)) > 0) { ... }`. Why might the program exit its loop without cleaning up or noticing the interrupt?

> [!check]- Answer & Why  
> **(a)** The handler runs, and because `sa_flags = 0` the blocked `read` returns `-1` with `errno == EINTR`. That is not EOF, which is `0`.
>
> **(b)** The handler may only do safe, tiny work, so it sets the flag and `main` does the real cleanup afterward (close descriptors, `waitpid` the child). The flag is the handler-to-main note.
>
> **(c)** `-1 > 0` is false, so the loop ends. But the code treats "loop ended" as if it meant EOF. Fix it by checking after `read` returns:
>
> 
>
```c
if (n < 0 && errno == EINTR && stop) { /* interrupted: clean up */ }
else if (n == 0) { /* real EOF */ }
```
>
> `-1`/`EINTR` and `0`/EOF are different events with different meanings.
>
> **Boundary condition:** if SIGINT arrives *between* checking `stop` and entering `read`, the wake-up is missed and `read` blocks. Fixing that needs signal masking, which is beyond this chapter. Keep it in mind as a known gap.

> [!question] **Problem 4: The "successful" pipeline**  
> A program runs the equivalent of `grep foo missing.txt | wc -l`. It prints `0`, and the parent reports "pipeline succeeded" because it checked only the status of the last child. Meanwhile the `grep` child's code was written as:
>
> 
>
```c
if (fork() == 0) {
    dup2(fds[1], 1);
    close(fds[0]); close(fds[1]);
    execlp("grep", "grep", "foo", "missing.txt", NULL);
    return 1;
}
```
>
> Identify two distinct issues: one about what the parent reports, one about the child code.

> [!check]- Answer & Why  
> **Reporting:** the pipeline's status is the last stage's status, and `wc -l` succeeded (it counted zero lines). `grep` actually failed because the file doesn't exist, but its status was never examined. A pipeline that "succeeds" can hide a failed earlier stage. The parent should `waitpid` **every** child and check each status if the earlier stages matter.
>
> **Child code:** `return 1` after a failed `exec` is wrong. The child would continue out of this block as a duplicate of the parent program. Use `_exit(127)` (or any code) there. In this scenario `exec` itself succeeded and `grep` ran and failed, but the `return` is still a latent bug for the day `exec` fails.
>
> Notice also that the child correctly does `dup2` and `close` **before** `exec`, which is the right order.

### Novel Transfer Challenge

> [!question] **A sorting helper**  
> You are writing a small program that must sort a large block of text by running the external program `sort`. Your program **feeds the text to `sort`'s stdin** and then **reads `sort`'s stdout** back into memory. It is a long-running tool, so the user may press Ctrl-C at any time, and it must exit cleanly (no zombie child, no leaked descriptors).
>
> (a) How many pipes do you need, and which ends go where in the parent and the child?  
> (b) Write the order of operations in the child and in the parent.  
> (c) The first version hangs forever even though `sort` is running correctly. The parent writes all the text and then starts reading, but never receives EOF on the output. Which single `close` is almost certainly missing?  
> (d) How should Ctrl-C be handled so the program cleans up without doing anything unsafe in the handler?

> [!check]- Answer & Why  
> **(a)** Two pipes, because a pipe is one-way: `in` carries data parent → `sort`, `out` carries data `sort` → parent.
>
> - Child: reads from `in[0]`, writes to `out[1]`.
> - Parent: writes to `in[1]`, reads from `out[0]`.
>
> **(b) Order of operations:**
>
> 1. Parent creates **both** pipes before forking.
> 2. `fork`.
> 3. **Child:** `dup2(in[0], 0)`, `dup2(out[1], 1)`, then `close` **all four** original ends, then `execlp("sort", "sort", NULL)`, and `_exit` if `exec` fails.
> 4. **Parent:** `close(in[0])` and `close(out[1])` (ends it never uses).
> 5. Parent writes the text into `in[1]`, then **closes `in[1]`**.
> 6. Parent reads from `out[0]` until `read` returns `0`.
> 7. Parent closes `out[0]` and calls `waitpid` on the child.
>
> **(c)** The most likely culprit is `close(in[1])` in the parent (step 5). `sort` cannot produce output until its stdin reaches EOF, and its stdin only reaches EOF when every write end of `in` is closed. If the parent keeps `in[1]` open, `sort` waits forever for more input while the parent waits for `sort`'s output, which is a cycle. (A second possibility is the parent not closing `out[1]`, which would stop the *parent* from ever seeing EOF on the output. Both are "an unclosed write end somewhere".)
>
> **(d)** Register a SIGINT handler with `sigaction` (zeroed struct, `sa_flags = 0`) that only sets a `volatile sig_atomic_t stop` flag. Because `sa_flags = 0`, a blocked `read` or `write` returns `-1` with `EINTR`. After each of those calls, `main` checks `stop`, closes the pipe ends, and `waitpid`s the child. Keeping all cleanup in `main` avoids calling `printf`, `free`, or similar functions inside the handler.
>
> **Why this is the synthesis:** the pipe rules (holder counts, EOF), the redirection recipe (`dup2` then `close` then `exec`, and the parent closing its copies), and the signal rules (tiny handler, a flag, `EINTR` in `main`) all apply at once. Remember also the known gap: a signal arriving just before a blocking call can still be missed until masking is covered.
