## Robust I/O: Short Reads, Short Writes, and EINTR

### Advance Organizer

**Goal.** Write two small helper functions, `read_full` and `write_full`. They keep going until every requested byte has been moved, or until a real error or the end of the input happens. Then you use them in a copy program.

**Quick refreshers.**

- *System calls and file descriptors (ch06.it01):* `read(fd, buf, n)` and `write(fd, buf, n)` ask the kernel to move bytes between your memory and a file descriptor. They return a count, or `-1` with the reason stored in `errno`.
- *Strings and buffers (ch03.it04):* a `char` buffer filled by `read` is raw bytes with no NUL terminator. Only the count that `read` returns says how many bytes are valid.

**New terms, defined once.**

- `ssize_t` is a *signed* integer type for byte counts. It is signed so it can hold `-1`. Print it with `%zd`.
- A **short count** is a return value smaller than the number of bytes you asked for.
- **EINTR** is an `errno` value meaning "the kernel abandoned this call because something outside your program interrupted it." The call failed, but nothing is wrong with your arguments, so asking again is correct. (What causes the interruption is a later chapter's topic. Here you only need the retry rule.)

**When this procedure applies.** Use it whenever you must move an exact number of bytes, or all bytes until the input ends. Examples are copying data, reading a fixed-size header, or writing a complete message.

---

### Entry Prediction

Suppose a test harness replaces `write` with a stand-in that accepts at most **4 bytes per call**, and your program does this:

```c
write(1, "ABCDEFGHIJ\n", 11);
return 0;
```

> [!question] Predict
>
> 1. What text reaches the screen?
> 2. What does that one `write` call return?
> 3. Does the program report anything wrong?
>
> > [!check]- Answer & Why
> >
> > 1. Only `ABCD` reaches the screen.
> > 2. The call returns `4`, the number of bytes actually accepted.
> > 3. Nothing is reported. The program never looks at the return value, and the call did not fail. It succeeded *partially*, so seven bytes vanish silently.
> >
> > The mistake is treating `write` as all-or-nothing. Its contract is "I accepted *this many* bytes, up to what you asked for." Nothing promises that the number equals what you requested.

---

### Conceptual Why + Worked Example

#### Why counts can be short

`read` and `write` report how many bytes moved **right now**. They do not promise to wait until your whole request is satisfied.

| Situation | What happens | How common |
| --- | --- | --- |
| Reading data that another program is still producing (shell `|`) | `read` returns whatever has arrived so far | Routine |
| Reading from a keyboard | `read` returns one typed line at a time | Routine |
| Reading from network connections (a later chapter) | `read` returns whatever has arrived so far | Routine |
| Reading a regular file | Usually the full count, but only the bytes that remain near the end | Rare, except at the end of the file |
| Writing when the disk is full or a size limit is hit | `write` accepts part of the data | Uncommon |
| A call interrupted *after* some bytes moved | Returns the partial count | Uncommon |
| Interrupted *before* any byte moved | Returns `-1` with `errno == EINTR` | Uncommon |

Your code must handle every row. A program that passes every test on regular files can still lose data when it reads from a shell pipe.

> [!warning] Misconception 1: "`write()` writes everything it is given, or fails"  
> **False.** There are three outcomes, not two: all bytes accepted, *some* bytes accepted, or failure (`-1`). The middle outcome is a success return, so no error is reported. Only your loop can notice it.

#### See a short read happen

Save as `readdemo.c`. It reads repeatedly and reports each count. The buffer is never printed as a string, since it is not one.

```c
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    char buf[64];

    for (;;) {
        ssize_t r = read(0, buf, sizeof buf);
        if (r < 0) { perror("read"); return 1; }
        if (r == 0) { fprintf(stderr, "end of input\n"); return 0; }
        fprintf(stderr, "read returned %zd\n", r);
    }
}
```

```bash
gcc -Wall -Wextra -g -o readdemo readdemo.c
(printf 'hello '; sleep 1; printf 'world\n') | ./readdemo
```

Expected output (timing-dependent in principle, but this is what you will see in practice):

```
read returned 6
read returned 6
end of input
```

The buffer had room for 64 bytes. Each `read` returned only what had arrived so far, which is a short count.

#### Misconception 2: "`read()` returning 0 means an error"

Try the two failure-looking cases:

```bash
./readdemo < /dev/null     # prints "end of input"; exit status 0
./readdemo <&-             # closes descriptor 0 first
                           # prints "read: Bad file descriptor"; exit status 1
echo $?
```

> [!warning] Refuted  
> `read` returns **`0` when no more data will ever come**. This is called end of file (EOF), and it is a normal, successful outcome. A *failure* is always `-1`, with `errno` explaining why. Never treat `0` as an error, and never treat `-1` as the end of the data.

---

#### The loop that fixes it: tracing `write_full`

The rule is to keep a counter `done` of bytes already accepted. Each pass asks for only the *remaining* bytes, starting at the *right offset*.

```mermaid
flowchart TD
    A["done = 0"] --> B{"done < n ?"}
    B -- no --> Z["return done"]
    B -- yes --> C["w = write(fd, p + done, n - done)"]
    C --> D{"w < 0 ?"}
    D -- yes --> E{"errno == EINTR ?"}
    E -- yes --> B
    E -- no --> F["return -1"]
    D -- no --> G["done += w"]
    G --> B
```

Save as `write_full.c`:

```c
#include <errno.h>
#include <unistd.h>
#include <sys/types.h>

ssize_t write_full(int fd, const void *buf, size_t n)
{
    const char *p = buf;               /* char* so p + done moves by whole bytes */
    size_t done = 0;                   /* bytes accepted so far */

    while (done < n) {
        ssize_t w = write(fd, p + done, n - done);  /* resume at the offset, ask for the rest */
        if (w < 0) {
            if (errno == EINTR)        /* nothing was written; asking again is correct */
                continue;
            return -1;                 /* real error: errno already says which */
        }
        done += (size_t)w;             /* safe cast: w >= 0 here */
    }
    return (ssize_t)done;
}
```

Why each line is shaped this way:

- `p + done` is pointer arithmetic scaled by `sizeof(char)`, which is 1. This is why the cast from `void *` to `const char *` is needed. Arithmetic on `void *` has no defined step size.
- `w < 0` is tested *before* `w` is added to a `size_t`. If you add first, the usual arithmetic conversions turn `-1` into a huge unsigned value and `done` wraps around.
- `n - done` shrinks every pass. That is the loop's progress guarantee.

#### Trace with a fake writer

Create `demo_short.c`. The `#define write chunky_write` line changes the meaning of the word `write` during preprocessing, but only inside the included file.

```c
#include <errno.h>
#include <stdio.h>
#include <unistd.h>

static ssize_t chunky_write(int fd, const void *buf, size_t n);

#define write chunky_write          /* write_full.c will now call the fake */
#include "write_full.c"
#undef write                        /* below this line, write is the real one */

static ssize_t chunky_write(int fd, const void *buf, size_t n)
{
    static int calls = 0;
    calls++;
    if (calls % 3 == 0) {           /* every 3rd call: pretend interrupted */
        errno = EINTR;
        return -1;
    }
    size_t k = n < 4 ? n : 4;       /* accept at most 4 bytes */
    return write(fd, buf, k);
}

int main(void)
{
    ssize_t r = write_full(1, "ABCDEFGHIJ\n", 11);
    fprintf(stderr, "write_full returned %zd\n", r);
    return 0;
}
```

```bash
gcc -Wall -Wextra -g -o demo_short demo_short.c && ./demo_short
```

| call | `done` before | requested (`n - done`) | fake result | `done` after | new bytes on screen |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 11 | 4 | 4 | `ABCD` |
| 2 | 4 | 7 | 4 | 8 | `EFGH` |
| 3 | 8 | 3 | `-1`, EINTR | 8 | none |
| 4 | 8 | 3 | 3 | 11 | `IJ` and newline |

You see `ABCDEFGHIJ` followed by `write_full returned 11`. Call 3 shows the EINTR rule: nothing was written, `done` did not change, and the loop simply tried again.

---

### Reporting errors: `perror` and `strerror`

`errno` holds a number. These two functions turn it into readable text.

```c
if (write_full(1, buf, n) < 0)
    perror("write");                         /* prints: write: Bad file descriptor */

if (read_full(fd, buf, n) < 0)
    fprintf(stderr, "reading %s: %s\n", path, strerror(errno));
```

- `perror("text")` prints your text, a colon, a space, and the system's message to standard error.
- `strerror(errno)` returns a pointer to the message text so you can build your own message. The string is not yours, so **never `free` it**.
- Both are only meaningful **immediately after a call that reported failure**. Other library calls, including `fprintf`, may change `errno`. If you must do something else first, save it with `int saved = errno;`.

---

### Faded Example

Finish `read_full`. It reads until `n` bytes have arrived **or** the input ends, and returns how many bytes it got. Here is the rule for errors: any real error returns `-1`, even if some bytes were already read. This is the simplest defensible choice, and the Boundary section discusses its cost.

```c
ssize_t read_full(int fd, void *buf, size_t n)
{
    char *p = buf;
    size_t done = 0;

    while (done < n) {
        ssize_t r = read(fd, p + done, /* BLANK 1: how many bytes are still wanted */);
        if (r < 0) {
            if (/* BLANK 2: the retry condition */)
                continue;
            return -1;
        }
        if (r == 0)
            /* BLANK 3: the input has ended; leave the loop */;
        done += /* BLANK 4: add r, with the right type */;
    }
    return /* BLANK 5: how many bytes did we get, as ssize_t? */;
}
```

> [!question] Fill in the five blanks  
> Then say what the function returns when 10 bytes are available and `n` is 16.
>
> > [!check]- Answer & Why
> >
> > 1. `n - done`. Each pass asks only for the remainder.
> > 2. `errno == EINTR`. It is the only failure that means "try again".
> > 3. `break;`. `r == 0` is EOF, not an error. Looping again would just return `0` forever, which is an infinite loop.
> > 4. `(size_t)r`. The `r < 0` case was already handled, so the cast is safe, and it avoids mixing signed and unsigned in the addition.
> > 5. `(ssize_t)done`.
> >
> > With 10 bytes available and `n == 16`, the function returns `10`. After `break`, `done` is 10, which is fewer than 16. A caller can therefore tell "input ended early" (a count below `n`) from "error" (`-1`).

---

### Boundary Conditions & Failure Modes

**Where the model holds.** `read_full` and `write_full` give correct behavior for regular files, shell pipes, keyboards, and network connections. Regular files rarely produce short counts, which is why bugs here hide during testing.

**Where it breaks or needs care:**

1. **Stale `errno`.** If `read_full` returns less than `n` because of EOF, no system call failed. Calling `perror` then prints an old, unrelated message. Only call `perror` after a `-1`.
2. **Data lost on error.** Our `read_full` returns `-1` even when it already collected some bytes. Those bytes sit in the caller's buffer, but the caller can't tell how many. A more careful design reports the partial count. Choose deliberately.
3. **`write` returning 0.** For a nonzero request, a return of `0` should not happen, but if it did, our loop would spin forever. Production libraries guard against this. For now, know the risk.
4. **Waiting for a full buffer.** `read_full(0, buf, 4096)` does not return until 4096 bytes arrive or the input ends. This is wrong for a program that must react to each keystroke or each message. There you use a single `read` with an EINTR retry.
5. **Reading as a string.** `read` does not add a terminating NUL byte. To use the data as a string, copy exactly `got` bytes (`memcpy` with the count), then add the `'\0'` yourself and size the buffer for it.
6. **Writing too much.** If you call `write_full(1, buf, sizeof buf)` after reading only `got` bytes, Valgrind reports `Syscall param write(buf) points to uninitialised byte(s)`. Write `got`, not `sizeof buf`.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Starting from a **blank file** `copy.c`, write:
>
> - `read_full` and `write_full` (as `static` functions in the same file),
> - a `main` that copies standard input (descriptor 0) to standard output (descriptor 1) in 4096-byte chunks, reports any error with `perror`, and returns `1` on error.
>
> Build with `gcc -Wall -Wextra -g -fsanitize=address,undefined -o copy copy.c`, then test:
>
> 
>
```bash
(printf 'abc'; sleep 1; printf 'defg\n') | ./copy | wc -c      # expect 8
head -c 1000000 /dev/urandom > in.bin
cat in.bin | ./copy | cmp - in.bin                              # expect no output
./copy <&-                                                      # expect an error message
echo $?                                                         # expect 1
valgrind ./copy < in.bin > /dev/null                            # expect no errors
```
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > #include <errno.h>
> > #include <stdio.h>
> > #include <unistd.h>
> > #include <sys/types.h>
> >
> > static ssize_t read_full(int fd, void *buf, size_t n)
> > {
> >     char *p = buf;
> >     size_t done = 0;
> >     while (done < n) {
> >         ssize_t r = read(fd, p + done, n - done);
> >         if (r < 0) {
> >             if (errno == EINTR)
> >                 continue;
> >             return -1;
> >         }
> >         if (r == 0)
> >             break;
> >         done += (size_t)r;
> >     }
> >     return (ssize_t)done;
> > }
> >
> > static ssize_t write_full(int fd, const void *buf, size_t n)
> > {
> >     const char *p = buf;
> >     size_t done = 0;
> >     while (done < n) {
> >         ssize_t w = write(fd, p + done, n - done);
> >         if (w < 0) {
> >             if (errno == EINTR)
> >                 continue;
> >             return -1;
> >         }
> >         done += (size_t)w;
> >     }
> >     return (ssize_t)done;
> > }
> >
> > int main(void)
> > {
> >     char buf[4096];
> >     ssize_t got;
> >
> >     while ((got = read_full(0, buf, sizeof buf)) > 0) {
> >         if (write_full(1, buf, (size_t)got) < 0) {
> >             perror("write");
> >             return 1;
> >         }
> >     }
> >     if (got < 0) {
> >         perror("read");
> >         return 1;
> >     }
> >     return 0;
> > }
> > ```
> >
> > **Why it is shaped this way:**
> >
> > - The loop ends when `read_full` returns `0`. The last chunk may be short, and the call after it returns `0`.
> > - `write_full` is given `got`, not `sizeof buf`. This keeps Valgrind quiet and avoids writing garbage.
> > - A one-megabyte pipe input forces many short reads, and the output still matches byte for byte.
> > - `./copy <&-` fails in `read` with `Bad file descriptor`. The `perror("read")` runs immediately, so `errno` is still valid.
> > - No heap memory is used, so there is nothing to leak. The sanitizer and Valgrind runs check that the buffer handling is sound.

> [!question] Novel case  
> You are reading a binary file that must start with a **16-byte header**. Using only `read_full`, write `int read_exact(int fd, void *buf, size_t n)` that returns `0` if all `n` bytes arrived, `1` if the input ended early, and `-1` on a system error. Then explain which of the three return values should be followed by a call to `perror`, and why.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > int read_exact(int fd, void *buf, size_t n)
> > {
> >     ssize_t got = read_full(fd, buf, n);
> >     if (got < 0)
> >         return -1;                 /* real error: errno is valid */
> >     if ((size_t)got < n)
> >         return 1;                  /* truncated input: nothing failed */
> >     return 0;
> > }
> > ```
> >
> > The cast `(size_t)got` comes after the `got < 0` test, so comparing it with `n` is safe.
> >
> > Only the `-1` result gets `perror`. A truncated header (`1`) is a *data* problem, not a system-call failure. `errno` would hold a stale value from some earlier call, and `perror` would print a misleading message. For the `1` case, print your own message instead, for example "file too short for header".

---

### Retention Anchors

**Decision triggers**

- Moving a known number of bytes? Use a loop with a `done` counter.
- Each pass: pointer `p + done`, length `n - done`.
- Return value `< 0`: check `errno == EINTR` and retry, otherwise fail.
- `read` returned `0`: the input has ended. Stop and treat it as success.
- A count below `n` from `read_full` means early EOF, not an error.

**Invariants**

- `0 <= done <= n` throughout the loop.
- `done` increases only by a non-negative return value, so the loop makes progress or exits.
- Test `r < 0` before any arithmetic with `size_t`.
- Only the first `got` bytes of a buffer are valid data. The buffer is not a string.

**Common error traps**

- Believing one `write` call always writes everything.
- Treating `read() == 0` as an error, or `-1` as the end of the data.
- Calling `perror` after a call that did not fail, which prints a stale message.
- Writing `sizeof buf` instead of the count `read` gave you.
- Forgetting EINTR, so a rare interruption is reported as a failure.
- Testing only on regular files. Always test with piped input too.

**Next:** ch06.it03 builds on this by creating and managing separate processes.
