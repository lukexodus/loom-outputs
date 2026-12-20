## System Calls and File Descriptors

### Advance Organizer

In chapters 1-5 your programs lived entirely inside their own memory: registers, stack, heap, pointers. Inside that bubble a program can add numbers and rearrange bytes, but it cannot read a file, print a character, or learn the time. Those jobs need hardware (disk, screen, clock) that your code is not allowed to touch. This unit is the doorway out of the bubble. Every later part of this chapter (processes, pipes, sockets, `epoll`) is built on the two ideas introduced here.

Four terms, defined before use:

- **Kernel:** the always-resident core of the operating system. It is the only code allowed to talk to hardware, and it keeps records for every running program.
- **Process:** one running instance of a program, with its own memory and its own kernel-kept records.
- **System call (syscall):** a request from your program to the kernel to do something on its behalf, such as "read bytes from this file."
- **File descriptor (fd):** a small non-negative integer that you hand to the kernel to say which of your open things you mean.

Two refreshers from earlier units:

- **ch01.it03:** `call` pushes a return address on the stack and `ret` pops it back into the program counter.
- **ch04.it04:** every resource you acquire must be released exactly once on every path, and a single `goto cleanup` exit makes that checkable.

Unit goal: by the end you write a file-copy program from a blank file using only `open`, `read`, `write`, and `close`, with every return value checked.

Setup: this unit uses `strace`, a tool that prints every syscall a program makes. Install it if needed (`sudo apt install strace` on Debian or Ubuntu). Some locked-down containers block it. If yours does, the expected output is printed below and every other experiment still works.

> [!question] Entry Prediction  
> A program called `mycat` is run as `./mycat hello.txt`. The file `hello.txt` holds 13 bytes (`hello kernel` plus a newline). The plan:
>
> - open the file
> - repeatedly read up to 4096 bytes into a buffer
> - write the bytes it got to the screen
> - stop when nothing is left
> - close the file
>
> Nothing else in the program opens files. Write down two guesses before opening the answer:
>
> 1. What integer do you expect `open` to return?
> 2. How many syscalls will the open, read, write, and close steps make in total?

> [!check]- Answer & Why
>
> 1. **3.** Every process begins with three descriptors already in use: 0, 1, and 2. `open` returns the lowest unused integer, which is 3.
> 2. **5:** `open`, `read` (returns 13), `write` (13), `read` again (returns 0), `close`. Most people guess 3. The second `read` exists because the program cannot know the file is finished until a `read` returns 0 bytes. You will see all five in a real trace next.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: watch a real program talk to the kernel

Save this as `mycat.c`. It uses only syscall wrappers for file work. The `fprintf` to standard error is only for error messages.

```c
/* mycat.c - copy one file to the screen using open/read/write/close */
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

static int fail(const char *what) {
    int e = errno;                 /* copy first: later calls may change errno */
    fprintf(stderr, "%s failed, errno=%d\n", what, e);
    return 1;
}

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s FILE\n", argv[0]);
        return 2;
    }
    int fd = open(argv[1], O_RDONLY);
    if (fd == -1) {
        return fail("open");
    }
    char buf[4096];
    int status = 0;
    for (;;) {
        ssize_t n = read(fd, buf, sizeof buf);
        if (n == 0) {              /* no more bytes in the file */
            break;
        }
        if (n == -1) {
            status = fail("read");
            break;
        }
        ssize_t w = write(1, buf, (size_t)n);   /* 1 = standard output */
        if (w == -1) {
            status = fail("write");
            break;
        }
        if (w != n) {              /* errno is NOT meaningful in this branch */
            fprintf(stderr, "write returned %zd, wanted %zd\n", w, n);
            status = 1;
            break;
        }
    }
    if (close(fd) == -1) {
        status = fail("close");
    }
    return status;
}
```

Build and trace it:

```
$ gcc -Wall -Wextra -g -o mycat mycat.c
$ printf 'hello kernel\n' > hello.txt
$ strace -o trace.txt ./mycat hello.txt
hello kernel
$ tail -n 7 trace.txt
```

The last seven lines look like this. Spacing and details vary by system, and the lines before these are the C library starting up, which we skip.

```
openat(AT_FDCWD, "hello.txt", O_RDONLY) = 3
read(3, "hello kernel\n", 4096)         = 13
write(1, "hello kernel\n", 13)          = 13
read(3, "", 4096)                       = 0
close(3)                                = 0
exit_group(0)                           = ?
+++ exited with 0 +++
```

Two notes on reading it:

- Modern Linux implements `open` through a syscall named `openat`. `AT_FDCWD` means "interpret the path relative to the current directory", so it behaves like classic `open`.
- Each line is `name(arguments) = result`.

#### Mapping each syscall to the fd table

The kernel keeps one **fd table** per process. Slot numbers are the descriptors. Before `main` begins, slots 0, 1, and 2 are already filled and point at your terminal. By convention 0 is standard input, 1 is standard output, and 2 is standard error.

| # | Request to kernel | Returns | fd table afterward |
| --- | --- | --- | --- |
| start | (before `main`) | - | 0 → terminal, 1 → terminal, 2 → terminal |
| 1 | `open("hello.txt", O_RDONLY)` | 3 | adds 3 → record R (file `hello.txt`, position 0) |
| 2 | `read(3, buf, 4096)` | 13 | 3 → R, position now 13 |
| 3 | `write(1, buf, 13)` | 13 | unchanged; terminal shows the text |
| 4 | `read(3, buf, 4096)` | 0 | unchanged; position still 13 |
| 5 | `close(3)` | 0 | slot 3 empty again |

Why each result:

1. Slots 0-2 are taken, so the lowest free slot is 3.
2. The file has only 13 bytes, so the kernel delivers 13. The return value says how many bytes landed in `buf`, and that is the count to pass to `write`, not 4096.
3. Descriptor 1 is the terminal, so the 13 bytes appear on screen.
4. Position 13 is the end of the file, so no bytes are left. This is how a program learns the file is finished.
5. Closing empties slot 3, so the next `open` could reuse 3.

#### Representational: where everything lives

The diagram shows one `read(3, buf, 4096)` crossing from your code into the kernel.

```mermaid
flowchart TB
  subgraph USER["User space - your process mycat"]
    A["C code: read(3, buf, 4096)"]
    B["library wrapper loads registers:<br/>rax=0 (read), rdi=3, rsi=address of buf, rdx=4096"]
    E["wrapper returns 13 to your C code"]
    A --> B
  end
  B -->|"syscall instruction: CPU enters kernel mode"| T
  subgraph KERNEL["Kernel space"]
    T["fd table of THIS process<br/>0: terminal<br/>1: terminal<br/>2: terminal<br/>3: slot pointing to record R"]
    R["open-file record R<br/>file: hello.txt<br/>position: 0<br/>access: read-only"]
    D["hello.txt on disk, 13 bytes"]
    T -->|"slot 3 selects"| R
    R -->|"names the file"| D
  end
  D -->|"13 bytes copied into buf, return to user mode"| E
```

The process holds only the integer 3. The table, the record, and the file all live in kernel memory your code cannot reach directly. The record (POSIX calls it an *open file description*) is what remembers the current position.

The same request in x86-64 assembly (Intel syntax), here for `write(1, msg, 13)`:

```nasm
mov  rax, 1          ; syscall number: write (read=0, open=2, close=3)
mov  rdi, 1          ; arg 1: descriptor 1, standard output
lea  rsi, [rel msg]  ; arg 2: address of the bytes
mov  rdx, 13         ; arg 3: byte count
syscall              ; hand control to the kernel
                     ; on return: rax = bytes written, or a negative error code
```

The C library's `write()` is a small wrapper that loads these registers and executes `syscall`.

#### Abstract: the invariants

1. **Doorway.** A user-mode process reaches hardware and the fd table only through syscalls. The CPU, not your code, chooses where execution lands in the kernel.
2. **Descriptor.** An fd is an index into the calling process's fd table. `open` returns the lowest unused index, and `close` frees it.
3. **Record.** A filled slot refers to a kernel record that knows which file, the current position, and the access mode. The record advances on `read` and `write`, not the integer.
4. **Return convention.** Success returns a non-negative value. `read` returning 0 means no bytes are left, which is not an error. Failure returns -1 and sets `errno`.
5. **errno.** It is meaningful only immediately after a call that returned -1. Copy it before doing anything else.

#### The `open` arguments you need for the gate

To create a destination file, `open` takes combined flags and sometimes a third argument.

| Flag | Meaning |
| --- | --- |
| `O_RDONLY` | open for reading only |
| `O_WRONLY` | open for writing only |
| `O_CREAT` | create the file if it does not exist (then the third argument is required) |
| `O_TRUNC` | if the file exists, cut it to length 0 |

Each flag is its own bit, so you combine them with bitwise OR: `O_WRONLY | O_CREAT | O_TRUNC`. The third argument is the permission mode for a newly created file. `0644` is octal. A leading 0 means octal in C, and each octal digit packs three bits. Owner gets read+write (6 = 4+2), group gets read (4), others get read (4). The system may clear some of these bits through a per-process setting called umask, which we ignore here. The mode is read only when `O_CREAT` is present.

#### Faded practice

> [!question] Faded Example: complete the table  
> Only descriptors 0, 1, 2 are open, and all three files exist. Row 1 is done for you. Fill in the rest before opening the answer.
>
> 
>
```c
int a = open("a.txt", O_RDONLY);
int b = open("b.txt", O_RDONLY);
close(a);
int c = open("c.txt", O_RDONLY);
int d = open("a.txt", O_RDONLY);
```
>
| Statement | Value returned | Slots in use after (besides 0, 1, 2) |
| --- | --- | --- |
| `a = open("a.txt")` | 3 | 3 → a.txt |
| `b = open("b.txt")` | ? | ? |
| `close(a)` | ? | ? |
| `c = open("c.txt")` | ? | ? |
| `d = open("a.txt")` | ? | ? |

> [!check]- Answer & Why
>
| Statement | Value returned | Slots in use after |
| --- | --- | --- |
| `b = open("b.txt")` | 4 | 3 → a.txt, 4 → b.txt |
| `close(a)` | 0 | 4 → b.txt (slot 3 is free) |
| `c = open("c.txt")` | **3** | 3 → c.txt, 4 → b.txt |
| `d = open("a.txt")` | 5 | 3 → c.txt, 4 → b.txt, 5 → a.txt |
>
> The rule is "lowest unused slot". `close(a)` freed slot 3, so `c` reuses it. `d` gets a new slot, 5, with a brand-new record at position 0. It is unrelated to the earlier `a` record, even though the file is the same. Note that variable `a` still holds the number 3 after `close(a)`, but slot 3 now belongs to `c.txt`. Using `a` after closing would silently touch the wrong file.

### First-Principles Mechanism & Misconceptions

#### Why a boundary exists

If any program could talk to the disk directly, one buggy or hostile program could overwrite another's files or the operating system itself. So the CPU has privilege modes:

- **User mode:** instructions that reach hardware or change which memory a process may see are refused. This is where your code runs.
- **Kernel mode:** those instructions are allowed. This is where the kernel runs.

The only controlled way across is the `syscall` instruction. It differs from `call` in three ways:

- **Destination:** the jump goes to an entry point the kernel registered at boot. Your code cannot choose it.
- **Return address:** it goes into the register `rcx`, not onto your stack, and the flags register `RFLAGS` is saved in `r11`.
- **Stack:** the kernel switches to its own stack, so a bad `rsp` in user code cannot corrupt it.

The kernel then validates what you passed. It checks that the fd is in range and filled, and it checks that your `buf` pointer is valid. A bad pointer produces a failed call with `errno` set to `EFAULT`, not a kernel crash.

#### What the wrapper does with errno

On x86-64 Linux, the kernel reports failure by returning a small negative number in `rax`. A value of -2 means "error 2". The C library wrapper translates it. The following is an illustrative sketch, not the real source:

```c
ssize_t read(int fd, void *buf, size_t count) {
    long r = raw_syscall(0 /* SYS_read */, fd, buf, count);
    if (r < 0 && r >= -4095) {   /* kernel encodes failure as -errno */
        errno = (int)-r;         /* store the code */
        return -1;               /* tell the caller */
    }
    return r;                    /* success path never touches errno */
}
```

`errno` is an integer provided by `<errno.h>`. Always include that header and never declare `errno` yourself. Error codes have names, such as `ENOENT` (2, no such file) and `EBADF` (9, bad descriptor). You compare with `errno == ENOENT`.

The sketch also explains misconception 2 below: the success path never writes `errno`.

#### Misconception 1: "A file descriptor is the file"

> [!question] Predict  
> Save this as `fdexp.c`. It skips return-value checks for brevity, which you must not copy into real code.
>
> 
>
```c
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int a = open("/etc/passwd", O_RDONLY);
    int b = open("/etc/passwd", O_RDONLY);   /* the same file again */
    close(a);
    int c = open("/dev/null", O_RDONLY);     /* a different file */
    printf("a=%d b=%d c=%d\n", a, b, c);
    close(b);
    close(c);
    return 0;
}
```
>
> If a descriptor were the file itself, what would you expect for `a` and `b`, and for `a` and `c`? Predict, then compile and run, then open the answer.

> [!check]- Answer & Why (Refute)  
> Output: `a=3 b=4 c=3`.
>
> - `a` and `b` name the **same file** but get **different** numbers. They are separate slots with separate records, each with its own position.
> - `a` and `c` hold the **same number** but name **different files**, because slot 3 was freed and reused.
>
> If the number were the file, neither result could happen. The number identifies a slot in one process's table, and what the slot points to changes over time.

**Repair.** A descriptor is like a coat-check ticket. The number is not the coat, and numbers are reused after you collect. Unlike a real ticket, it is only meaningful inside your own process. Process A's 3 and process B's 3 are unrelated. The kernel hands out small integers instead of pointers so it can validate every use (is the slot in range, is it filled?) without trusting your code with its memory.

#### Misconception 2: "errno is reset to 0 on success"

> [!question] Predict  
> Save as `errdemo.c`. Make sure `no_such_file.txt` does not exist in your directory.
>
> 
>
```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int bad = open("no_such_file.txt", O_RDONLY);   /* fails */
    int errno_after_fail = errno;
    int good = open("/dev/null", O_RDONLY);         /* succeeds */
    int errno_after_ok = errno;
    printf("bad=%d errno_after_fail=%d good=%d errno_after_ok=%d\n",
           bad, errno_after_fail, good, errno_after_ok);
    if (good != -1) {
        close(good);
    }
    return 0;
}
```
>
> Predict all four numbers. In particular, what is `errno_after_ok`: 0, 2, or something else?

> [!check]- Answer & Why (Refute)  
> On Linux with glibc you will almost certainly see `bad=-1 errno_after_fail=2 good=3 errno_after_ok=2`.
>
> - Failure stored 2 (`ENOENT`).
> - The successful `open` did not reset it, because the wrapper's success path never touches `errno`.
>
> The stale 2 looks like a pattern, but the standards promise nothing about `errno` after success. No library function sets it to 0, and a successful call is even allowed to change it. Code that treats a leftover value as meaningful is relying on luck.

**Repair.** Decide success or failure from the **return value**. Only after `-1` do you read `errno`, and you copy it before calling anything else, because `fprintf` and friends may change it:

```c
if (r == -1) {
    int e = errno;          /* first statement after the failure */
    /* ... report e, clean up ... */
}
```

Never write `if (errno != 0)` to detect failure.

#### Boundary conditions

- The fd table is per process and has a limit (commonly 1024, shown by `ulimit -n`). Forgetting to `close` is a real leak. When the table fills, `open` fails with `EMFILE`. The kernel does close everything when the process ends, so the harm shows up in long-running programs.
- Table slots can refer to things other than disk files. Slots 0-2 already point at a terminal, and later units add more kinds.
- A syscall costs far more than an ordinary function call. Reading 1 byte per `read` would cross the boundary 13 times for `hello.txt`, so we use a 4096-byte buffer.
- In this unit, a `write` that returns anything other than the count you asked for is treated as failure. The next unit shows that this rule is too crude.

### Contrasting Cases

Five calls, side by side. The last one is the non-example for misconception 1.

| Call | Returns | Is `errno` meaningful? | fd table afterward |
| --- | --- | --- | --- |
| `open("hello.txt", O_RDONLY)`, file exists | 3 | No (success) | slot 3 filled |
| `open("nofile.txt", O_RDONLY)`, file missing | -1 | Yes: `ENOENT` (2) | unchanged |
| `read(3, buf, 4096)` with position at end | 0 | No (not an error) | unchanged |
| `close(3)` | 0 | No (success) | slot 3 freed |
| `write(99, "x", 1)`, never opened | -1 | Yes: `EBADF` (9) | unchanged |

What to notice:

- Three different return shapes: positive means bytes or a descriptor, 0 means no bytes left, and -1 means failure.
- Only the -1 rows have a meaningful `errno`. A `read` returning 0 is a normal result, not a failure, so there is nothing to look up.
- The last row is the non-example. Hard-coding a number such as 99 without `open` fails, because a descriptor must be a filled slot in your table, not a name for a file. A fresh process also has no slot 3 filled until you open something.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> From memory, describe in order what happens from the C statement `n = read(3, buf, 4096);` until the next C statement runs. Name the wrapper, the `rax` value, the `syscall` instruction, the fd table lookup, and what you get back on a failure.

> [!check]- Answer & Why
>
> 1. The wrapper loads `rax` = 0 (read), `rdi` = 3, `rsi` = address of `buf`, `rdx` = 4096.
> 2. It executes `syscall`. The CPU switches to kernel mode, saves the return address in `rcx` and the flags in `r11`, and jumps to the kernel's entry point.
> 3. The kernel looks up slot 3 in the calling process's fd table. An empty or out-of-range slot yields a negative `EBADF`. Otherwise it follows the slot to the record, reads from the record's position, copies bytes into `buf`, and advances the position.
> 4. It returns to user mode with the result in `rax`.
> 5. On failure, `rax` holds a negative error code. The wrapper stores its negation in `errno` and returns -1. On success it returns the count without touching `errno`.

> [!question] Discrimination  
> Which of these handle `errno` correctly, and what is wrong with the others? Assume `report(int)` and `cleanup()` do ordinary work such as printing.
>
> 
>
```c
/* A */ n = read(fd, buf, 64);
        if (n == -1) { int e = errno; cleanup(); report(e); }
/* B */ n = read(fd, buf, 64);
        if (errno != 0) { report(errno); }
/* C */ n = read(fd, buf, 64);
        if (n == -1) { fprintf(stderr, "read failed\n"); if (errno == EBADF) { /* ... */ } }
```

> [!check]- Answer & Why  
> Only **A** is correct: it tests the return value, then copies `errno` first.
>
> - **B** tests `errno` instead of the return value. `errno` may hold a stale non-zero value from an earlier failure, and success never clears it, so B can "detect" an error that did not happen.
> - **C** tests the right thing but reads `errno` after `fprintf`. Nothing promises that `fprintf` leaves `errno` alone.

> [!question] Novel transfer  
> Only 0, 1, 2 are open. `a.txt`, `c.txt`, `d.txt` exist and `missing.txt` does not.
>
> 
>
```c
int a = open("a.txt", O_RDONLY);
int b = open("missing.txt", O_RDONLY);
int c = open("c.txt", O_RDONLY);
close(a);
int d = open("d.txt", O_RDONLY);
int e = open("a.txt", O_RDONLY);
```
>
> What does each variable hold? Right after the `b` line, which value of `errno` is trustworthy, and what is it? What about right after the `c` line?

> [!check]- Answer & Why  
> `a = 3`, `b = -1`, `c = 4`, `d = 3`, `e = 5`.
>
> - The failed `open` consumed no slot, so `c` takes 4.
> - `close(a)` frees slot 3, so `d` reuses it.
> - Slot 4 is still held by `c`, so `e` gets 5.
> - Right after `b`, `errno` is trustworthy and equals `ENOENT` (2), because the call returned -1.
> - After `c` succeeded, the value of `errno` is not meaningful. It will probably still be 2, but you must not rely on it.

> [!question] Spiral link (ch01.it03 and ch04.it04)  
> (a) A normal x86-64 System V function call passes the fourth argument in `rcx`, but the syscall convention uses `r10`. Why can't `rcx` be used? (b) In a program that opens a source file and then a destination file, the second `open` fails. Which resource must the cleanup path release, and how does the code know it must not call `close` on the destination?

> [!check]- Answer & Why  
> (a) The `syscall` instruction itself overwrites `rcx` (with the return address) and `r11` (with the flags), so an argument placed in `rcx` would be destroyed. `r10` stands in for it. This is the same "registers carry arguments" idea as before, with a different register set.  
> (b) The source descriptor is a resource acquired by `open` and must be released by `close`, exactly like `malloc`/`free`. Initializing both descriptors to -1 gives a "not open" sentinel, because -1 is never a valid descriptor. The cleanup path then closes only the ones that are not -1.

> [!question] Unaided gate: write `mycp` from blank  
> Close this page. In a new empty file `mycp.c`, write `./mycp SRC DST` using only `open`, `read`, `write`, and `close` for file access (`fprintf` to standard error is allowed for messages). Requirements:
>
> - Check `argc` and print a usage message.
> - Open `SRC` with `O_RDONLY`. Open `DST` with `O_WRONLY | O_CREAT | O_TRUNC` and mode `0644`.
> - Copy through a 4096-byte buffer. Pass `write` the byte count `read` returned, not the buffer size.
> - Check the return value of every call.
> - Save `errno` immediately after any `-1`, and read `errno` only when the call returned -1.
> - Use one `goto cleanup` exit that closes whichever descriptors are open, and return 0 only if everything succeeded.
>
> Then test it:
>
> 
>
```
$ gcc -Wall -Wextra -g -o mycp mycp.c
$ ./mycp hello.txt copy.txt && cmp hello.txt copy.txt && echo identical
$ ./mycp missing.txt copy.txt; echo $?
$ head -c 100000 /dev/urandom > big.bin
$ ./mycp big.bin big2.bin && cmp big.bin big2.bin && echo identical
$ valgrind --track-fds=yes ./mycp hello.txt copy.txt
```
>
> The `big.bin` run exercises the loop many times. Valgrind's `--track-fds=yes` reports any descriptor above 2 still open at exit.

> [!check]- Answer & Why  
> Reference solution:
>
> 
>
```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

#define BUF_SIZE 4096

int main(int argc, char *argv[]) {
    int in_fd = -1;
    int out_fd = -1;
    int status = 1;                    /* failure until proven otherwise */
    char buf[BUF_SIZE];

    if (argc != 3) {
        fprintf(stderr, "usage: %s SRC DST\n", argv[0]);
        return 2;
    }

    in_fd = open(argv[1], O_RDONLY);
    if (in_fd == -1) {
        int e = errno;                 /* copy before any other call */
        fprintf(stderr, "open %s failed, errno=%d\n", argv[1], e);
        goto cleanup;
    }

    out_fd = open(argv[2], O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (out_fd == -1) {
        int e = errno;
        fprintf(stderr, "open %s failed, errno=%d\n", argv[2], e);
        goto cleanup;
    }

    for (;;) {
        ssize_t n = read(in_fd, buf, sizeof buf);
        if (n == -1) {
            int e = errno;
            fprintf(stderr, "read failed, errno=%d\n", e);
            goto cleanup;
        }
        if (n == 0) {
            break;                     /* nothing left to copy */
        }
        ssize_t w = write(out_fd, buf, (size_t)n);
        if (w == -1) {
            int e = errno;
            fprintf(stderr, "write failed, errno=%d\n", e);
            goto cleanup;
        }
        if (w != n) {                  /* errno is NOT meaningful here */
            fprintf(stderr, "write returned %zd, wanted %zd\n", w, n);
            goto cleanup;
        }
    }
    status = 0;

cleanup:
    if (out_fd != -1 && close(out_fd) == -1) {
        int e = errno;
        fprintf(stderr, "close %s failed, errno=%d\n", argv[2], e);
        status = 1;
    }
    if (in_fd != -1 && close(in_fd) == -1) {
        int e = errno;
        fprintf(stderr, "close %s failed, errno=%d\n", argv[1], e);
        status = 1;
    }
    return status;
}
```
>
> Self-check against the rubric:
>
> - Both descriptors start at -1, so cleanup knows what is open.
> - `write` gets `(size_t)n`, not `BUF_SIZE`. Passing the buffer size would append garbage after the last real bytes.
> - `errno` is read only in the `== -1` branches.
> - `close` on the destination is checked, because a problem writing can surface there.
> - Every `goto` reaches the single exit.
>
> One known gap: `./mycp a a` opens the file with `O_TRUNC` before reading it and destroys the data. Guarding against that is a good extension.
>
> If you deliberately delete the `close(in_fd)` block, Valgrind's `--track-fds=yes` report flags the leaked descriptor. That shows an fd leak is the same kind of bug as a `malloc` without a `free`.

### Retention Anchors

**Lean primitives**

- **Syscall:** a controlled request from user mode into the kernel via the `syscall` instruction.
- **Descriptor:** a small integer index into the calling process's kernel-held fd table.
- **Open-file record:** the kernel object a slot points to, holding the file, the position, and the access mode.
- **Return convention:** success is non-negative, `read` returning 0 means no bytes are left, and failure is -1 with `errno` set.

**Causal edges**

- User code cannot touch hardware, so every file operation must cross the kernel boundary.
- `open` returns the lowest unused slot, so closing a slot makes its number reusable for a different file.
- The wrapper writes `errno` only on its failure branch, so `errno` after success is stale or undefined.
- The kernel validates each descriptor and pointer on every call, so a bad number or buffer fails cleanly with `EBADF` or `EFAULT` instead of damaging anything.
- Descriptors are acquired by `open` and released by `close`, so they need the same create/destroy pairing and single-exit cleanup as heap memory.

**Refuted misconceptions**

- "A file descriptor is the file." It is an index into a per-process table. The same file can get two numbers, and one number can name different files over time.
- "`errno` is reset to 0 on success." It is not. Test the return value first, and read `errno` only after -1, copying it immediately.
