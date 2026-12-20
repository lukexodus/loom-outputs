## pipe(): Byte Channels, Blocking, and EOF

### Advance Organizer

**Where this fits.** In chapter 6 you learned that `fork` copies a process, including its file descriptor table, and that `exec` swaps the program but keeps the open descriptors that don't have `FD_CLOEXEC` set. Those facts are enough to build the most basic form of inter-process communication on Unix.

**The problem.** After `fork`, parent and child have separate address spaces. A variable the parent sets is invisible to the child. If two processes need to exchange data, the kernel has to carry it between them.

**The tool.** `pipe()` asks the kernel for a one-way channel of bytes. It gives you two descriptors: one end you write into and one end you read from. Because `fork` copies descriptors, a pipe created *before* the fork is shared by both processes.

**What this unit adds.** There are three ideas, and all of the later work in this chapter rests on them:

1. `pipe()` returns *two* descriptors, one per end.
2. `read` can **block** (stop and wait) and can signal **EOF** (end-of-file, meaning "no more data will ever come") by returning `0`.
3. EOF only happens if every process closes every write end it isn't using.

Idea 3 is where most first pipe programs go wrong. The program stops making progress without crashing, which is called a **hang**. By the end you will trace one, fix one, and write a clean exchange from a blank file.

---

### Entry Prediction

First, the one new function. `pipe(fds)` fills `fds[0]` with a descriptor you can only **read** from and `fds[1]` with one you can only **write** to. Bytes written to `fds[1]` come out of `fds[0]` in the same order.

Read this program (error checks are left out only to keep the page short):

```c
int fds[2];
pipe(fds);
pid_t pid = fork();
if (pid == 0) {                        /* child */
    char c;
    while (read(fds[0], &c, 1) > 0)    /* one byte at a time, stop when read returns 0 or -1 */
        write(STDOUT_FILENO, &c, 1);
    _exit(0);
}
write(fds[1], "hi\n", 3);              /* parent */
close(fds[1]);
waitpid(pid, NULL, 0);
```

> [!question] Entry Prediction  
> Commit to answers before reading on:
>
> 1. What appears on the screen?
> 2. Does the program finish by itself? If not, say which process is stuck and on which call.
> 3. The parent *did* call `close(fds[1])`. Why might that not be enough?

> [!check]- Answer & Why
>
> 1. `hi` appears. The parent's write puts 3 bytes in the pipe and the child's `read` collects them.
> 2. It **hangs**. The child is stuck inside its second `read` call (the first call that finds the pipe empty). The parent is stuck in `waitpid`, waiting for the child to exit.
> 3. The pipe's write end now has *two* descriptors pointing at it. One is the parent's `fds[1]`, which it closed. The other is the child's own copy of `fds[1]`, made by `fork`, which nobody closed. The kernel only reports EOF when *no* descriptor to the write end remains open anywhere. The child is therefore waiting for an EOF that its own unclosed descriptor prevents.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the marble chute

Picture a chute between two rooms. People in Room A drop marbles into the top opening and people in Room B catch them at the bottom. These things are true of the chute:

- Marbles arrive in the order they were dropped (first in, first out).
- The chute holds only so many marbles. If it is full, the dropper must wait.
- If the chute is empty, the catcher must wait. They can't tell "no marble yet" from "no marble ever".
- The catcher may conclude "no more marbles ever" only when **every** door on the dropping side is shut, including doors that other people forgot they were holding open.

A pipe works the same way: the chute is a kernel buffer, the marbles are bytes, and each open descriptor to the write end is a door.

One difference matters here. Reading a *regular file* at its end returns `0` immediately, because the file has a known size. A pipe has no size, so an empty pipe means "nothing right now", and `read` has to decide whether to wait or report the end.

#### Representational: tracing the parent→child exchange

Here is the correct program with the file descriptor tables at each step. Descriptors 0, 1 and 2 (standard input, output and error) are open in both processes and left out. `pipe()` returns the lowest free numbers, typically 3 and 4.

**Holders** counts how many open descriptors, across all processes, point at that end.

| Step | Event | Parent fds | Child fds | Write-end holders | Read-end holders | Effect |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | `pipe(fds)` | 3=read, 4=write | (no child yet) | 1 | 1 | Kernel buffer created, empty |
| 1 | `fork()` | 3=read, 4=write | 3=read, 4=write | **2** | 2 | Descriptors are *copied* |
| 2 | child `close(4)` | 3, 4 | 3=read | 1 | 2 | Child gave up writing |
| 3 | parent `close(3)` | 4=write | 3=read | 1 | 1 | Each side keeps one end |
| 4 | parent writes 23 bytes | 4 | 3 | 1 | 1 | Buffer holds 23 bytes; child's `read` returns them |
| 5 | child `read` again | 4 | 3 | 1 | 1 | Buffer empty, a writer exists → **child blocks** |
| 6 | parent `close(4)` | none | 3 | **0** | 1 | No writers left → child's `read` returns **0** (EOF) |
| 7 | child closes 3, exits | none | none | 0 | 0 | Parent's `waitpid` returns |

```mermaid
flowchart LR
  subgraph P["Parent fd table after step 3"]
    P4["fd 4: write end"]
  end
  subgraph K["Kernel pipe object"]
    BUF["byte buffer, first in first out"]
  end
  subgraph C["Child fd table after step 3"]
    C3["fd 3: read end"]
  end
  P4 -->|"write adds bytes"| BUF
  BUF -->|"read removes bytes"| C3
```

#### Abstract: the invariant rules

- **R1.** `pipe(fds)` creates a one-way first-in-first-out byte channel with its buffer in the kernel. `fds[0]` is the read end and `fds[1]` is the write end. It returns `-1` and sets `errno` on failure.
- **R2.** `read` on the read end behaves in one of three ways:
  - if the buffer has bytes, it returns at least 1 immediately (up to your count);
  - if the buffer is empty **and** at least one write-end descriptor is open anywhere, it **blocks**;
  - if the buffer is empty **and** no write-end descriptor is open, it returns `0`, which is EOF.
- **R3.** `fork` and `close` change the holder counts: `fork` raises them, and `close` and process exit lower them.
- **R4 (close-every-unused-end).** Each process closes the pipe ends it will not use, as early as it can.

---

### First-Principles Mechanism & Misconceptions

#### The full behavior table

| Situation | `read(r, …)` | `write(w, …)` |
| --- | --- | --- |
| Buffer has data | returns immediately with 1..count bytes | n/a |
| Buffer empty, write end open somewhere | **blocks** until data or last writer closes | n/a |
| Buffer empty, zero write ends open | returns **0** (EOF) | n/a |
| Buffer has space | n/a | copies bytes in, returns |
| Buffer full | n/a | **blocks** until a reader drains it |
| Zero read ends open | n/a | error condition; by default the kernel terminates the writer (the mechanism is a later unit) |

**Blocking** means the kernel pauses your process and runs others until the condition you wait for becomes true. It costs no CPU. A blocked process has stopped, but it is not broken.

#### Why the unclosed end forms a cycle

A process exit closes all of its descriptors automatically. A leaked write end held by a process that is about to exit therefore only delays EOF. It becomes a permanent hang when the holder is *itself waiting for that EOF*. In the worked bug, the child waits for EOF, EOF waits for the child's copy of `fds[1]` to close, and that copy closes only when the child exits. The parent in turn waits for the child to exit.

```mermaid
flowchart TD
  A["Parent waits for the child to exit"] -->|"which needs"| B["Child's read returns 0"]
  B -->|"which needs"| C["Zero write-end descriptors open"]
  C -->|"which needs"| D["Child's own fds[1] closed, but only close or exit closes it"]
  D -->|"exit is what the parent waits for"| A
```

#### Misconception 1: "EOF arrives when the writer finishes writing"

> [!question] Predict  
> In the correct program, the parent writes its 23 bytes and then runs `sleep(3);` **before** `close(fds[1])`. The parent never writes again. When does the child's `read` return `0`: right after the last write, or about 3 seconds later? Then say what changes if the `close` is removed entirely.

> [!check]- Answer & Why  
> About 3 seconds later, when the `close` runs. If the `close` is removed, the parent exits at the end of `main`, which closes the descriptor automatically, so the child still gets EOF then. The kernel cannot observe "finished writing", which is a thought in your head. It sees only descriptors being closed. EOF is purely the rule "buffer empty and zero write-end descriptors".

**Refute it yourself.** Add `sleep(3);` after the parent's `write_all` call and run the program under `time`:

```bash
gcc -Wall -Wextra -g pipe_hello.c -o pipe_hello
time ./pipe_hello
```

The greeting prints at once, but the command takes about 3 seconds of wall-clock time. The child sat blocked on a pipe that had nothing in it and an open write end.

**Repair.** Replace "EOF means the writer is done" with "EOF means every write-end descriptor in every process is closed and the buffer is drained."

#### Misconception 2: "A pipe preserves message boundaries"

> [!question] Predict  
> Within **one** process (no `fork`), you call `write(fds[1], "AAA", 3)` and then `write(fds[1], "BBB", 3)`. Then you call `read(fds[0], buf, 16)`. What does it return, and what is in `buf`? What would `read(fds[0], buf, 4)` return instead?

> [!check]- Answer & Why  
> `read` with a count of 16 returns **6** and `buf` holds `AAABBB`. `read` with a count of 4 returns **4**, giving `AAAB`, and the next read returns `BB`. The kernel stores a stream of bytes and does not record where each `write` began or ended. Each `read` just takes up to your requested count from the front.

Compile and run this to see it for yourself:

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int fds[2];
    char buf[16];
    if (pipe(fds) == -1) { perror("pipe"); return 1; }
    if (write(fds[1], "AAA", 3) != 3 || write(fds[1], "BBB", 3) != 3) {
        perror("write");
        return 1;
    }
    ssize_t n = read(fds[0], buf, sizeof buf);
    printf("read returned %zd: %.*s\n", n, (int)n, buf);
    close(fds[0]);
    close(fds[1]);
    return 0;
}
```

**Repair.** A pipe is a *byte stream*. If you need messages, the two sides must agree on a convention themselves. That convention is not built into `pipe`.

#### Boundary conditions (where the model applies and where it needs care)

- **Capacity.** The kernel buffer is finite (64 KiB by default on Linux). A writer that outpaces the reader blocks. Writing more data than fits is safe only because the reader drains concurrently.
- **`PIPE_BUF` atomicity.** POSIX guarantees that a single `write` of at most `PIPE_BUF` bytes is **atomic**, meaning it will not be interleaved with other writers' data on the same pipe. Larger writes may be split and mixed with other writers' bytes. The minimum guaranteed by POSIX is 512, and on Linux `getconf PIPE_BUF /` prints 4096.
- **Atomic is not the same as a boundary.** Atomicity concerns interleaving between *writers*. A reader can still receive half of an atomic write, because the stream keeps no boundary.
- **Direction.** A pipe is one-way. Two-way conversation needs two pipes.
- **Create before fork.** The pipe's ends exist only in processes that inherited them. A `pipe()` call made *after* `fork` gives each process its own private, unconnected pipe.
- **Across `exec`.** A descriptor without `FD_CLOEXEC` stays open in the new program. A stray pipe end you forgot to close survives into a program you `exec`, and it can keep EOF from ever arriving there as well.

---

### Worked Example: a clean parent→child exchange

Here is the whole program from the trace. It reuses the retry-on-`EINTR` idea from ch06.it02: `write_all` loops because `write` may write fewer bytes than asked (a short write), and the read loop retries on `EINTR`. The fork-then-branch structure comes from ch06.it03.

```c
// pipe_hello.c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

static int write_all(int fd, const char *buf, size_t len) {
    size_t done = 0;
    while (done < len) {
        ssize_t n = write(fd, buf + done, len - done);
        if (n == -1) {
            if (errno == EINTR) continue;
            return -1;
        }
        done += (size_t)n;
    }
    return 0;
}

int main(void) {
    int fds[2];                        /* fds[0] = read end, fds[1] = write end */
    if (pipe(fds) == -1) {
        perror("pipe");
        return 1;
    }

    pid_t pid = fork();
    if (pid == -1) {
        perror("fork");
        close(fds[0]);
        close(fds[1]);
        return 1;
    }

    if (pid == 0) {                    /* child: the reader */
        close(fds[1]);                 /* (A) child never writes */
        char buf[64];
        for (;;) {
            ssize_t n = read(fds[0], buf, sizeof buf);
            if (n == -1) {
                if (errno == EINTR) continue;
                perror("read");
                _exit(1);
            }
            if (n == 0) break;         /* EOF: buffer empty, no write ends open */
            if (write_all(STDOUT_FILENO, buf, (size_t)n) == -1) {
                perror("write");
                _exit(1);
            }
        }
        close(fds[0]);
        _exit(0);
    }

    close(fds[0]);                     /* (B) parent never reads */
    const char *msg = "hello through the pipe\n";
    int rc = 0;
    if (write_all(fds[1], msg, strlen(msg)) == -1) {
        perror("write");
        rc = 1;
    }
    close(fds[1]);                     /* (C) tells the child: no more data */
    if (waitpid(pid, NULL, 0) == -1) {
        perror("waitpid");
        rc = 1;
    }
    return rc;
}
```

**Why each marked line is there**, matching the trace rows:

- **(A)** is step 2. Without it the write-end holder count stays at 1 after (C), the child blocks, and the parent waits forever.
- **(B)** is step 3. It keeps the read-end holder count honest and avoids leaking a descriptor. It does not affect EOF.
- **(C)** is step 6. It is the only line that actually *delivers* EOF to the child.

**Run the hang yourself.** Copy the file to `pipe_hang.c`, comment out line (A), compile it, and run it in the background:

```bash
gcc -Wall -Wextra -g pipe_hang.c -o pipe_hang
./pipe_hang &
ls -l /proc/$!/fd                      # parent's descriptors
ls -l /proc/$(pgrep -P $!)/fd          # child's descriptors
kill $(pgrep -P $!) $!                 # clean up
```

In both listings you will see `pipe:[NNNN]` entries with the *same number*, which is the same kernel pipe. The child's listing includes a `l-wx` entry, the write end it forgot to close. That entry is the one keeping EOF from arriving.

---

### Faded Example: find the missing close

Now the roles are reversed: the child writes and the parent reads. This program prints nothing and never returns to the shell prompt.

```c
// pipe_ping.c  (excerpt after pipe() and fork() succeed)
if (pid == 0) {                              /* child: the writer */
    close(fds[0]);
    const char *msg = "ping from child\n";
    if (write_all(fds[1], msg, strlen(msg)) == -1) {
        perror("write");
        _exit(1);
    }
    close(fds[1]);
    _exit(0);
}
/* parent: the reader */
char buf[64];
size_t total = 0;
for (;;) {
    ssize_t n = read(fds[0], buf, sizeof buf);
    if (n == -1) {
        if (errno == EINTR) continue;
        perror("read");
        return 1;
    }
    if (n == 0) break;
    total += (size_t)n;
}
printf("parent read %zu bytes\n", total);
close(fds[0]);
waitpid(pid, NULL, 0);
return 0;
```

Work through it in the same steps as the worked trace.

> [!question] Faded Step 1: Fill in the table  
> Right after `fork`, which descriptors does each process hold? After the child's `close(fds[0])` and its own `close(fds[1])`, how many write-end holders remain, and in which process?

> [!check]- Answer & Why  
> After `fork`, both processes hold `fds[0]` (read) and `fds[1]` (write), so there are 2 write-end holders. After the child's two closes there is **1** write-end holder left: the **parent's** `fds[1]`. Descriptor numbers are the same in both processes (typically 3 and 4), but the ends belong to different tables. A close in one process doesn't change the other's table.

> [!question] Faded Step 2: Explain the hang  
> The child exits after writing. The parent's first `read` returns 16 bytes. Say what the parent's *second* `read` does and why. Why does the program print nothing?

> [!check]- Answer & Why  
> The buffer is empty, but the parent's own `fds[1]` is still open, so write-end holders is 1, not 0. By rule R2 the read **blocks**. The parent is waiting for EOF that only the parent itself can cause, and it never gets to run `close(fds[1])`. The `printf` sits after the loop, so it never runs.

> [!question] Faded Step 3: Repair it  
> Write the single line that fixes the program and state exactly where it goes. Then say whether putting it *after* the loop would help.

> [!check]- Answer & Why  
> Add `close(fds[1]);` at the start of the parent branch, before the `for` loop. Putting it after the loop does not help, because the loop is the part that is waiting. The close must happen before the first `read` that can block. This is rule R4 applied: the parent will never write, so it closes its write end immediately.

---

### Contrasting Cases

| Case | Setup | Closes performed | Result | Why |
| --- | --- | --- | --- | --- |
| **A. Parent→child (correct)** | `pipe`, then `fork` | child closes write end; parent closes read end, then write end after sending | Terminates | Write-end holders reach 0 when the parent closes |
| **B. Child→parent (correct, mirrored)** | `pipe`, then `fork` | child closes read end, then write end after sending; parent closes write end before reading | Terminates | Same rule with roles swapped |
| **C. Non-example: reader keeps write end** | as A, but the child never closes `fds[1]` | parent closes write end | **Hangs** | Child's own descriptor keeps holders at 1 (the trace bug) |
| **D. Non-example: `pipe()` after `fork`** | each process calls `pipe()` itself | everyone closes what they like | **Hangs**, no data crosses | Two separate pipes; the child's read end has no writer except the child itself |
| **E. Harmless omission** | as A, but the parent never closes `fds[0]` | parent closes write end after sending | Terminates | EOF depends only on *write* ends; this is a leaked descriptor, not a hang |

**What stays constant across A, B and E:** EOF is a function of write-end holders alone. **What changes in C and D:** an extra write-end holder exists, in C because a copy was never closed and in D because the two processes never shared one pipe. Case E is still sloppy: it leaks a descriptor, and it would stop a writer from noticing that its reader had gone away (a later unit shows why).

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State, without looking back, the three conditions under which `read` on a pipe's read end blocks, returns data, or returns `0`. Then state what a process must do to make the third happen for another process.

> [!check]- Answer & Why  
> Returns data if the buffer is non-empty (1 up to count bytes). Blocks if the buffer is empty and at least one write-end descriptor is open anywhere. Returns `0` if the buffer is empty and **zero** write-end descriptors are open anywhere. To cause EOF for a reader, every process that holds a write-end descriptor, including the reader itself if it inherited one, must `close` it or exit. The kernel counts descriptors and has no notion of "finished".

> [!question] 2. Discrimination: which versions finish?  
> In each variant the parent writes `"data"`, then waits; the child reads until `0`. Say whether each **terminates** or **hangs**, and why.
>
> - (a) Child closes `fds[1]`; parent closes `fds[0]` and, after writing, `fds[1]`.
> - (b) As (a), but the parent forgets to close `fds[1]` after writing.
> - (c) As (a), but the child forgets `close(fds[1])`.
> - (d) As (a), but the parent forgets `close(fds[0])`.

> [!check]- Answer & Why  
> (a) Terminates: write-end holders drop to 0. (b) **Hangs**: the parent's `fds[1]` stays open and the parent is in `waitpid`, so it waits for a child that waits for the parent's close. (c) **Hangs**: the child's own `fds[1]` keeps holders at 1. This is the trace bug. (d) Terminates: the child's EOF depends only on write ends. The extra read-end descriptor is a leak and nothing more here.

> [!question] 3. Boundary: two writers  
> Two child processes write to the *same* pipe, one writing 100-byte lines and the other 8000-byte lines, each with a single `write` call per line. The parent reads and prints. Which writer's lines are guaranteed not to be mixed with the other's bytes? Can the parent's `read` still return half of a 100-byte line?

> [!check]- Answer & Why  
> The 100-byte writer's lines are guaranteed intact, because 100 is at most `PIPE_BUF` (4096 on Linux) and such writes are atomic. The 8000-byte writer exceeds `PIPE_BUF`, so its data may be split and interleaved with the other writer's. Yes, the parent's `read` can return half of a 100-byte line if its buffer is small, for instance `read(fd, buf, 50)`. Atomicity concerns interleaving among writers. It does not create a read-side boundary.

> [!question] 4. Novel transfer: two children  
> A parent creates a pipe, forks child **A** (which writes a message to the pipe) and then forks child **B** (which reads until EOF). Each child closes the end it does not use. The parent closes nothing and calls `waitpid` on B. What happens? List every `close` the parent should add, and where.

> [!check]- Answer & Why  
> It **hangs**. The parent is not a participant in the exchange, but it still holds both ends that it inherited from its own `pipe()` call. A exits and its write end closes, but the parent's `fds[1]` remains open, so B never sees EOF, and the parent is blocked waiting for B. The fix is for the parent to close **both** `fds[0]` and `fds[1]` *after the second `fork`*, before any `waitpid`. Closing before the second fork would leave B without its read end. Note that B also inherited the write end from the parent, so B must close `fds[1]` itself, as the question stated.

> [!question] 5. Spiral link: ch06.it02 and ch06.it03  
> (a) The parent wrote 100 bytes with a single `write`, and the child's `read(fds[0], buf, 100)` returned `37`. Is that a bug? How should the reader handle it? (b) If the parent in the worked example never called `waitpid`, what would the finished child become, and does that change when the pipe's EOF arrives?

> [!check]- Answer & Why  
> (a) Not a bug. A `read` may return fewer bytes than requested, which is the short-read rule from ch06.it02. For a pipe it returns what is available *now*. The reader loops, accumulating, until it has the bytes it needs or gets `0`. (b) The child would remain a **zombie** (finished but not yet reaped) until the parent exits or waits. It would not change EOF timing, because process exit already closed the child's descriptors. EOF depends on descriptors, and reaping depends on `wait`.

#### Unaided Gate: write it from a blank file

> [!question] 6. Unaided Production  
> Open an empty file `pipe_count.c` and write the following **without looking at the worked example**. The parent creates a pipe and forks. The parent sends exactly **200000 bytes** (the letter `x`, in 200 chunks of 1000 bytes). The child reads until EOF, counts the bytes, and prints `child received N bytes`. Both processes must terminate cleanly every time. Requirements: check every return value; handle `EINTR` in the read loop; handle short writes. Compile with `gcc -Wall -Wextra -g -fsanitize=address,undefined` and run it 5 times. Then **explain, in one sentence per `close`, why each one is needed**.

> [!check]- Answer & Why  
> One correct solution:
>
> 
>
```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

static int write_all(int fd, const char *buf, size_t len) {
    size_t done = 0;
    while (done < len) {
        ssize_t n = write(fd, buf + done, len - done);
        if (n == -1) {
            if (errno == EINTR) continue;
            return -1;
        }
        done += (size_t)n;
    }
    return 0;
}

int main(void) {
    int fds[2];
    if (pipe(fds) == -1) { perror("pipe"); return 1; }

    pid_t pid = fork();
    if (pid == -1) {
        perror("fork");
        close(fds[0]);
        close(fds[1]);
        return 1;
    }

    if (pid == 0) {                       /* child: reader */
        close(fds[1]);
        char buf[4096];
        size_t total = 0;
        for (;;) {
            ssize_t n = read(fds[0], buf, sizeof buf);
            if (n == -1) {
                if (errno == EINTR) continue;
                perror("read");
                _exit(1);
            }
            if (n == 0) break;
            total += (size_t)n;
        }
        close(fds[0]);
        printf("child received %zu bytes\n", total);
        fflush(stdout);                   /* _exit does not flush stdio */
        _exit(0);
    }

    close(fds[0]);                        /* parent: writer */
    char chunk[1000];
    memset(chunk, 'x', sizeof chunk);
    int rc = 0;
    for (int i = 0; i < 200; i++) {
        if (write_all(fds[1], chunk, sizeof chunk) == -1) {
            perror("write");
            rc = 1;
            break;
        }
    }
    close(fds[1]);
    if (waitpid(pid, NULL, 0) == -1) {
        perror("waitpid");
        rc = 1;
    }
    return rc;
}
```
>
> Expected output every run: `child received 200000 bytes`. Because 200000 exceeds the 64 KiB default capacity, the parent's `write` blocks partway through and resumes as the child drains, which shows the pipe works as a concurrent channel.
>
> **Why each close:**
>
> - **Child `close(fds[1])`:** without it the child holds a write end and waits for an EOF that it is itself preventing (the self-deadlock from the trace).
> - **Parent `close(fds[1])` after the loop:** this is the line that delivers EOF to the child. It must happen before `waitpid`.
> - **Parent `close(fds[0])`:** the parent never reads. This does not change EOF timing, but it avoids a leaked descriptor and lets a failing reader be noticed by the writer.
> - **Child `close(fds[0])`:** the child is done with the pipe. It is hygiene, since exit would close it anyway.
>
> **Self-check:** pipe created before `fork`; every process closed the end it doesn't use; the parent closed its write end before it waited; `read` loop distinguishes `-1`, `0` and positive; ASan and UBSan produced no report.

---

### Retention Anchors

**Lean primitives**

- `pipe(fds)`: `fds[0]` is the read end, `fds[1]` is the write end. It is a one-way, first-in-first-out byte channel buffered in the kernel.
- `read` on an empty pipe blocks while any write end is open, and returns `0` (EOF) once none are.
- `write` on a full pipe blocks until a reader drains it.
- A write of at most `PIPE_BUF` bytes is atomic with respect to other writers.
- Create the pipe **before** `fork`, then each process closes the ends it doesn't use.

**Causal edges**

- `fork` copies descriptors → write-end holders go up → EOF is delayed.
- `close` or process exit → holders go down → when holders reach 0 and the buffer is empty, `read` returns `0`.
- A holder that is itself waiting for EOF → a cycle → a hang.
- The reader's unclosed write end or the parent's unclosed write end → no EOF → a hang.
- Missing close of a *read* end → a leaked descriptor, not a hang.

**Refuted misconceptions**

- "EOF arrives when the writer finishes writing": **false**. EOF arrives only when every write-end descriptor is closed and the buffer is drained.
- "A pipe preserves message boundaries": **false**. A pipe is a byte stream, and the reader must impose any boundaries itself. Atomic writes (at most `PIPE_BUF` bytes) prevent interleaving but do not make reads message-sized.

**Next unit.** ch07.it02 starts making a program's standard input and output come from a pipe end, so that you can connect two programs.
