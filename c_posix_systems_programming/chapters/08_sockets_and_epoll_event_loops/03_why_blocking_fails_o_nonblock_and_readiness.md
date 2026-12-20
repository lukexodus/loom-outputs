## Why Blocking Fails: O_NONBLOCK and Readiness

### Advance Organizer

**Where this fits.** In `ch08.it02` you learned that TCP delivers a byte stream with no message boundaries, so a `read` may return part of a message and you keep an accumulation buffer until a length prefix says the frame is complete. Your server so far handles one client at a time from start to finish. This unit shows why that design breaks as soon as a client is slow, and gives you the first tool for fixing it.

**The problem it solves.** A real server must stay responsive to client B while client A is being slow or silent. You could `fork` a child per client (`ch07`). This chapter takes the other route: one process, one loop, many sockets. That route needs two things:

1. A way to ask "would this call get stuck?" without getting stuck. That is this unit.
2. A way to wait efficiently for many descriptors at once. That is the next unit.

**Pre-trained terms** (used throughout):

- **Blocking call:** a call that does not return until it can finish. Your program is suspended by the kernel in the meantime.
- **Iterative server:** a server that completely finishes one client before it calls `accept` for the next.
- **Receive buffer / send buffer:** bounded holding areas inside the kernel, one pair per connected socket. Bytes arriving from the network wait in the receive buffer until your program calls `read`. Bytes you `write` wait in the send buffer until the network takes them.

> [!question] Entry Prediction  
> Here is the plan: a server accepts a client and immediately calls `read(cfd, buf, sizeof buf)`, then echoes, closes, and loops back to `accept`. Client A connects but sends nothing. Client B connects *afterwards* and sends `hello\n`. Predict three things. Does B's `connect` succeed? Does B's `write` succeed? When does B get its echo?

> [!check]- Answer & Why  
> B's `connect` and B's `write` both succeed. B's echo does not arrive until A finally sends something or disconnects.  
> The kernel completes the TCP handshake on the server's behalf and queues the finished connection, so `connect` succeeds even though no program has called `accept` yet. B's `hello\n` then lands in the kernel's receive buffer for B's connection and waits there. The server program is stuck inside `read` on A, so it never reaches the next `accept`. The bytes are *in the machine* but not *in your program*.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the silent client (Worked Example, part 1)

Save this shared helper as `listen_util.h`. It is only the lifecycle you already know (`socket`, `bind`, `listen`) in one place:

```c
#ifndef LISTEN_UTIL_H
#define LISTEN_UTIL_H

#include <arpa/inet.h>
#include <netinet/in.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

/* Returns a listening socket on 127.0.0.1:port, or -1 on error. */
static int listen_on(unsigned short port) {
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) { perror("socket"); return -1; }

    int one = 1;
    /* Lets you restart the server right after stopping it. */
    if (setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one) < 0) {
        perror("setsockopt"); close(fd); return -1;
    }

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof addr);
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(port);

    if (bind(fd, (struct sockaddr *)&addr, sizeof addr) < 0) {
        perror("bind"); close(fd); return -1;
    }
    if (listen(fd, 8) < 0) { perror("listen"); close(fd); return -1; }
    return fd;
}

#endif
```

Now the iterative blocking echo server, `blocking_server.c`:

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <sys/socket.h>
#include <unistd.h>
#include "listen_util.h"

int main(void) {
    int lfd = listen_on(9000);
    if (lfd < 0) return 1;

    for (;;) {
        int cfd = accept(lfd, NULL, NULL);
        if (cfd < 0) { perror("accept"); return 1; }
        fprintf(stderr, "server: accepted fd %d, calling read...\n", cfd);

        char buf[256];
        ssize_t n = read(cfd, buf, sizeof buf);   /* <-- can suspend us here */
        fprintf(stderr, "server: read returned %zd\n", n);

        if (n > 0) {
            /* Demo only: <=256 bytes, so one write is enough in practice.
               Real code uses the write-all loop from ch06.it02. */
            ssize_t w = write(cfd, buf, (size_t)n);
            (void)w;
        }
        close(cfd);
    }
}
```

Compile with `gcc -Wall -Wextra -g -o blocking_server blocking_server.c`, then use three terminals:

| Terminal | Command | What you observe |
| --- | --- | --- |
| 1 | `./blocking_server` | Prints `accepted fd 4, calling read...` once A connects, then nothing. |
| 2 (client A) | `nc 127.0.0.1 9000` and **type nothing** | Connected, silent. |
| 3 (client B) | `echo hello | nc 127.0.0.1 9000` | Hangs. No echo. |

Now go back to terminal 2, type `x`, and press Enter. The server prints `read returned 2`, echoes, closes A, loops to `accept`, and only now serves B. Terminal 3 finally prints `hello`.

#### Representational: the stall as a timeline

```mermaid
sequenceDiagram
    participant A as Client A (silent)
    participant S as Server (one loop)
    participant B as Client B
    A->>S: connect (handshake done by kernel)
    S->>S: accept A, call read(A)
    Note over S: read(A) suspends the whole program
    B->>S: connect (kernel queues it)
    B->>S: "hello" (sits in kernel receive buffer)
    Note over S,B: accept for B is never reached
    A->>S: "x" finally arrives
    S->>A: echo, close
    S->>B: accept, read, echo
```

**Causal chain.** Each client served one at a time means that one client's silence becomes *every other client's* latency. Nothing is wrong with B, and nothing is wrong with the server's logic. The only problem is that `read` was allowed to suspend the only flow of execution.

#### Concrete again: the same silent client, nonblocking (Worked Example, part 2)

`nb_probe.c` accepts one client, flips its socket into nonblocking mode, then calls `read` once per second:

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <sys/socket.h>
#include <unistd.h>
#include "listen_util.h"

int main(void) {
    int lfd = listen_on(9000);
    if (lfd < 0) return 1;
    int cfd = accept(lfd, NULL, NULL);   /* one-time wait for the client */
    if (cfd < 0) { perror("accept"); return 1; }

    int flags = fcntl(cfd, F_GETFL, 0);                 /* 1. read current flags */
    if (flags < 0) { perror("F_GETFL"); return 1; }
    if (fcntl(cfd, F_SETFL, flags | O_NONBLOCK) < 0) {  /* 2. add one, keep rest */
        perror("F_SETFL"); return 1;
    }

    for (int attempt = 1; attempt <= 8; attempt++) {
        char buf[256];
        ssize_t n = read(cfd, buf, sizeof buf);
        if (n > 0) {
            printf("attempt %d: read -> %zd bytes\n", attempt, n);
        } else if (n == 0) {
            printf("attempt %d: read -> 0 (EOF)\n", attempt);
            break;
        } else if (errno == EAGAIN || errno == EWOULDBLOCK) {
            printf("attempt %d: read -> -1, EAGAIN (nothing yet, not stuck)\n", attempt);
        } else {
            perror("read");
            break;
        }
        sleep(1);
    }
    close(cfd);
    close(lfd);
    return 0;
}
```

Run it, connect with `nc 127.0.0.1 9000`, stay silent for about three seconds, then type `hi` and press Enter. You should see output shaped like this (exact attempt numbers vary with your timing):

```
attempt 1: read -> -1, EAGAIN (nothing yet, not stuck)
attempt 2: read -> -1, EAGAIN (nothing yet, not stuck)
attempt 3: read -> -1, EAGAIN (nothing yet, not stuck)
attempt 4: read -> 3 bytes
attempt 5: read -> -1, EAGAIN (nothing yet, not stuck)
```

Why `flags | O_NONBLOCK` and not just `O_NONBLOCK`? `F_SETFL` *replaces* the descriptor's status flags. Passing a bare `O_NONBLOCK` would silently erase any other flag already set, so you read first and add one bit.

#### Abstract: the invariant

> **Ready** is a *state* of a descriptor for one operation: "if you call it now, it will not suspend you."  
> **O_NONBLOCK** is a *mode* that decides what a call does when the descriptor is *not* ready: return `-1` with `errno == EAGAIN` instead of suspending.

The table below says what "ready" means for each operation:

| Operation | Ready when... | Not ready, blocking mode | Not ready, `O_NONBLOCK` |
| --- | --- | --- | --- |
| `read` on a connected socket | at least 1 byte is in the receive buffer, or the peer closed (you get 0), or an error is pending | suspend | `-1`, `EAGAIN` |
| `write` on a connected socket | at least 1 byte of room is in the send buffer | suspend | `-1`, `EAGAIN` |
| `accept` on a listening socket | at least 1 finished connection is queued | suspend | `-1`, `EAGAIN` |

Note that a peer's close or an error counts as *ready*, because the call will return immediately and tell you about it.

#### Faded Example: the write path

Your server wants to send a 1,000,000-byte reply to client C, but C never calls `read`.

**Step 1 (worked).** In blocking mode, `write(cfd, data, 1000000)` copies bytes into C's send buffer. Once the buffer is full, the call suspends until C reads and frees space. The whole server freezes, which is the same stall as before, now on the output side.

**Steps 2 to 4 (yours).** Switch `cfd` to nonblocking and reason through each step before opening the key.

> [!question]  
> (2) The send buffer has room for 200,000 more bytes. What does the single call `write(cfd, data, 1000000)` return? (3) You immediately call `write` again with the remaining bytes, and the buffer is now completely full. What does it return? (4) What must your program remember between these calls so no byte is lost or sent twice?

> [!check]- Answer & Why  
> (2) It returns `200000`, a **short write**. Nonblocking mode never makes a call wait for room. It takes what fits and tells you how much that was. This is the same short-write rule from `ch06.it02`, now caused by buffer room rather than a signal. (3) It returns `-1` with `errno == EAGAIN`. The send buffer is not ready, so the call refuses to suspend you. This is a normal "try later," not a failure. (4) You must remember how many bytes were already sent, or equivalently where the unsent remainder starts, because the kernel keeps no record of your logical message. Dropping that count would lose or duplicate bytes.

### First-Principles Mechanism & Misconceptions

**Why blocking exists at all.** `read` has a contract of "give me bytes." When the receive buffer is empty, the kernel has two honest options: wait until bytes arrive, or report that none are there. Blocking mode picks the first, which is simple for a program with only one thing to do. `O_NONBLOCK` picks the second, which is what a program juggling many descriptors needs. In both modes the data arrives at the same moment, because the network decides that, not your flag.

**Boundary conditions.**

- On Linux, `O_NONBLOCK` has no useful effect on regular disk files, which are always treated as ready.
- POSIX lets `EAGAIN` and `EWOULDBLOCK` be different numbers, though on Linux they are equal. Check both so your code is portable.
- A nonblocking call in a tight retry loop never suspends, so it spins the CPU at full speed asking "ready yet?" That is why this unit is only half a solution. The next unit adds a way for the kernel to put you to sleep until a descriptor is ready.

#### Misconception 1: "Nonblocking means the data arrives faster"

> [!question]  
> **Predict.** In `nb_probe`, you typed `hi` about three seconds after connecting. If `O_NONBLOCK` sped up delivery, what would you expect about when `hi` shows up? What actually determined the moment attempt 4 got bytes?

> [!check]- Answer & Why  
> **Refute.** Attempts 1 to 3 returned `EAGAIN` because nothing had been typed yet. Attempt 4 got bytes only because you typed after about three seconds. The flag changed what the *call did while waiting*, not how long the wait was. **Repair:** arrival time is set by the sender and the network. `O_NONBLOCK` only decides whether *you* are suspended during that time.

#### Misconception 2: "EAGAIN is a fatal error"

> [!question]  
> **Predict.** A teammate writes `if (n < 0) { perror("read"); exit(1); }` in the nonblocking read path. A client connects and is silent for two seconds. What happens to the server, and to every other client?

> [!check]- Answer & Why  
> **Refute.** The first `read` on the quiet client returns `-1/EAGAIN`, the code treats that as fatal, and the process exits. Every client is dropped because one was momentarily quiet. **Repair:** a `-1` from `read` is a question to answer with `errno`, not a verdict.

| `read` returns | Meaning | Correct reaction |
| --- | --- | --- |
| `> 0` | got that many bytes | append them to your accumulation buffer |
| `0` | EOF, the peer closed | finish with this connection |
| `-1`, `EINTR` | a signal interrupted the call | retry immediately |
| `-1`, `EAGAIN`/`EWOULDBLOCK` | not ready right now | stop reading, do other work, try later |
| `-1`, anything else | real error | report it and close this connection |

### Contrasting Cases

| # | Descriptor mode | Descriptor state | `read` result | Why |
| --- | --- | --- | --- | --- |
| 1 | blocking | silent client | **suspends** | not ready, and the mode says wait |
| 2 | nonblocking | silent client | `-1`, `EAGAIN` | not ready, and the mode says refuse to wait |
| 3 | nonblocking | 3 of the 8 header bytes arrived | `3` | **ready but not complete**: the call fills what exists and the rest is still on the wire |
| 4 | blocking | 40 bytes already waiting (*non-example*) | `40` immediately | not blocked because it was **ready**, not because of any flag |
| 5 | nonblocking | peer has closed (*non-example*) | `0` | EOF is a *ready* answer, and it is not `EAGAIN` |

**What to take from the table.** Rows 1 and 2 differ only in mode and show what `O_NONBLOCK` changes. Rows 4 and 5 show that "the call didn't block" and "O_NONBLOCK is set" are different facts. Row 3 is the boundary of this whole unit: **readiness means the call will not block, not that the whole message has arrived.** Your length-prefix accumulation buffer from `ch08.it02` is still what decides when a frame is complete.

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** In your own words, trace why client B waited in the blocking server experiment, naming where B's bytes were sitting the whole time.

> [!check]- Answer & Why  
> The server called `read` on A's socket, which was not ready, so the kernel suspended the only flow of execution. The server therefore never reached `accept` for B. The kernel had already completed B's handshake and put `hello\n` into B's receive buffer, so those bytes sat in kernel memory, unread. One blocked call made the whole server unavailable.

> [!question]  
> **Discrimination.** On a nonblocking socket, `read` returns each of the following in different situations: `12`, `0`, `-1/EINTR`, `-1/EAGAIN`, `-1/ECONNRESET`. For each, state what your code should do next.

> [!check]- Answer & Why  
> `12`: append the 12 bytes and keep going. `0`: the peer closed, so finish with this connection (never mistake it for "no data yet"). `-1/EINTR`: retry now, since a signal interrupted the call and data may be waiting. `-1/EAGAIN`: stop reading and do other work, because retrying immediately would just spin. `-1/ECONNRESET`: a real error for this connection, so report it and close it, but keep the rest of the server alive. Each outcome has a different cost, and treating them all alike is how servers either crash or spin.

> [!question]  
> **Novel transfer.** You set `O_NONBLOCK` on the *listening* socket and call `accept` when no client is waiting. What happens? What would "the listening socket is ready" mean?

> [!check]- Answer & Why  
> `accept` returns `-1` with `errno == EAGAIN`, so the server can go do something else instead of freezing in `accept`. A listening socket is ready when at least one finished connection is queued, so `accept` would return immediately with a new descriptor. This is the same mode-versus-state rule applied to a third operation.

> [!question]  
> **Boundary and spiral link (`ch08.it02`).** A nonblocking client socket is ready to read. You read and get 5 bytes, but the frame header says the payload is 20 bytes long. Is the descriptor "ready"? Is the message "complete"? What do you do with the 5 bytes?

> [!check]- Answer & Why  
> It was ready, because the call returned instantly with data. The message is **not** complete. Append the 5 bytes to that connection's accumulation buffer and wait for more. Readiness is a statement about whether the *next call will block*. Framing is what tells you whether you have a *whole message*.

> [!question]  
> **Spiral link (`ch06.it02`).** `EINTR` and `EAGAIN` both appear as `-1` from `read`. In one sentence each, say why the right reaction to `EINTR` is "retry now" while the right reaction to `EAGAIN` is "go away and come back later."

> [!check]- Answer & Why  
> `EINTR` means a signal handler interrupted the call, but the descriptor may well still be ready, so an immediate retry is likely to succeed. `EAGAIN` means the descriptor genuinely has nothing for you, so retrying immediately gets the same answer and only burns CPU.

> [!question]  
> **Unaided gate: write from a blank file.** Without looking above, write `nbio.c` containing (1) `int set_nonblocking(int fd)`, which returns `0` on success and `-1` on failure, and must not clobber other flags; and (2) `ssize_t read_available(int fd, char *buf, size_t cap, int *eof)`, which reads repeatedly into `buf`, never writes past `cap` bytes, and stops at `EAGAIN`. It must retry on `EINTR`, set `*eof` to `1` only on a real EOF, return the byte count, and return `-1` on a real error. Then add a small `main` that accepts one client, sets it nonblocking, and calls `read_available` with a 16-byte buffer once per second for eight attempts. Compile with `gcc -Wall -Wextra -g -fsanitize=address,undefined` and run it with a silent client, then a client that sends 40 bytes at once. Finally, explain in two or three sentences what it means when `read_available` returns with `*eof == 0`.

> [!check]- Answer & Why
>
> 
>
```c
#include <errno.h>
#include <fcntl.h>
#include <stddef.h>
#include <sys/types.h>
#include <unistd.h>

int set_nonblocking(int fd) {
    int flags = fcntl(fd, F_GETFL, 0);
    if (flags < 0) return -1;
    if (fcntl(fd, F_SETFL, flags | O_NONBLOCK) < 0) return -1;
    return 0;
}

ssize_t read_available(int fd, char *buf, size_t cap, int *eof) {
    size_t total = 0;
    *eof = 0;
    while (total < cap) {
        ssize_t n = read(fd, buf + total, cap - total);
        if (n > 0) {
            total += (size_t)n;
            continue;
        }
        if (n == 0) { *eof = 1; break; }
        if (errno == EINTR) continue;
        if (errno == EAGAIN || errno == EWOULDBLOCK) break;
        return -1;
    }
    return (ssize_t)total;
}
```
>
> **Why each choice matters.** `flags | O_NONBLOCK` keeps the existing flags. Setting `*eof = 0` first avoids the caller reading an uninitialized variable. The loop condition `total < cap` guarantees `cap - total` never underflows and that `buf + total` stays inside the buffer. It also ensures `read` is never called with length `0`, which would return `0` and be mistaken for EOF. The `(size_t)n` cast is safe only because `n > 0` was just checked. On a real error after some bytes were read, this simple version returns `-1` and the caller closes the connection anyway, so those bytes are not needed.  
> **With the 16-byte buffer:** the silent client gives `0` bytes with `eof == 0` on each attempt. The 40-byte client gives `16` bytes (buffer full), then `16`, then `8`, across successive calls, because the loop stops when `cap` is reached.  
> **Explanation.** `*eof == 0` means "I took everything the kernel had right now (or filled your buffer) and the peer has not closed." The descriptor was *ready* for as long as there were bytes, and it is now *not ready*. It does not mean a complete message arrived, and it does not mean more is coming soon. Whether you hold a whole frame is decided by your framing logic from `ch08.it02`.

### Retention Anchors

**Lean primitives**

- Blocking call: suspends the single flow of execution until it can finish.
- `O_NONBLOCK`: a mode set with `fcntl(F_GETFL)` then `F_SETFL` with `flags | O_NONBLOCK`.
- `EAGAIN`/`EWOULDBLOCK`: "not ready now, try later". It is not an error.
- Ready: the next call on this descriptor will not suspend you.
- Complete: the whole message or reply is done. Readiness never implies this.

**Causal edges**

- Silent client + blocking `read` → the only flow of execution is suspended → `accept` for the next client is never reached → one slow client delays everyone.
- Not ready + `O_NONBLOCK` → `-1/EAGAIN` immediately → the program can move on.
- Ready read → some bytes (or EOF) → append to the accumulation buffer → framing decides completeness.
- Full send buffer + nonblocking `write` → short write or `EAGAIN` → you must track which bytes are still unsent.
- Nonblocking call in a tight loop → no suspension, but 100% CPU. That gap is what the next unit fills with a kernel-assisted wait.

**Refuted misconceptions**

- "Nonblocking makes data arrive faster." It only changes whether *you* are suspended while you wait.
- "EAGAIN is fatal." It is a normal "not now"; only `errno` values outside the table above end a connection.

**Boundary:** ready means "the call won't block," not "the message has arrived in full."
