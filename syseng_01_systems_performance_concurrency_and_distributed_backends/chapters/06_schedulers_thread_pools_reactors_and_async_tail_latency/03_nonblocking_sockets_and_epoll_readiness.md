## Non-Blocking Sockets and epoll Readiness

### Advance Organizer

**Goal.** By the end you can predict which system calls will put your thread to sleep, tell the kernel which sockets and events you care about, and write a loop that reads a socket until the kernel says there is nothing left for now.

**Prerequisite refreshers**

- **POSIX sockets:** a connection is a file descriptor that you `read` and `write`.
- **Partial transfers (ch02.it06):** one call may move fewer bytes than you asked for.
- **Stalled event loop (ch06.it01):** one handler that waits delays every event queued behind it.

**When this applies:** one thread serves many sockets, and most of them are idle at any moment.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| Non-blocking descriptor, `EAGAIN` | A call that would have to wait returns at once with an error code meaning "try again later" |
| Readiness notification | The kernel reports which descriptors are worth trying now |
| Interest registration | You tell the kernel which descriptors and which events to report |

The traces and counts below come from running these programs on Linux 6.18 with gcc 13.3 over local sockets. Your timings, descriptor numbers and counts will differ.

> [!question] Entry Prediction  
> This single-threaded server counts newline characters sent by clients.
>
> 
>
```c
for (;;) {
    int c = accept(ls, NULL, NULL);
    char buf[4096];
    ssize_t n;
    while ((n = read(c, buf, sizeof buf)) > 0)
        for (ssize_t i = 0; i < n; i++) lines += buf[i] == '\n';
    close(c);
}
```
>
> Client A connects and sends nothing. Client B then connects, sends `temp=2`, waits 0.5 s, and sends `1` plus a newline.
>
> Does B's `connect` or `send` fail? When does the server see B's bytes? How many `read` calls return them?

> [!check]- Answer & Why  
> Nothing fails on B's side. The kernel completes the TCP connection and queues it until the program calls `accept`. B's `send` succeeds because the kernel takes the bytes, not because your program has seen them.
>
> Tracing with `strace -T` (ch02.it05; `-T` prints the time spent inside each call) shows:
>
> 
>
```text
accept(3, NULL, NULL)        = 4                    <- A
read(4, "", 4096)            = 0   <1.601154>       <- 1.6 s asleep on A
close(4)                     = 0
accept(3, NULL, NULL)        = 4                    <- only now B
read(4, "temp=21\n", 4096)   = 8   <0.000006>
```
>
> The server sleeps in `read` until A disconnects. B's two sends piled up in the kernel and came out of **one** `read`. A successful send tells B nothing about whether the record was processed.
>
> Adding a thread per connection would hide this stall, at the price of one mostly sleeping thread for each idle client.

---

### Conceptual Why + Worked Example

#### 1. Why non-blocking: never sleep on one socket

The bug is that the thread sleeps inside a call about **one** connection while others have work. Setting the `O_NONBLOCK` flag on a descriptor changes that. If a `read` would have to wait, it fails on a non-blocking socket with `EAGAIN` (POSIX also permits the name `EWOULDBLOCK`, so check both). [man.archlinux.org](https://man.archlinux.org/man/read.2.en)

| Call | Blocking descriptor, nothing available | Non-blocking descriptor, nothing available |
| --- | --- | --- |
| `accept` | Sleeps until a connection arrives | `-1`, `EAGAIN` |
| `read` on a socket | Sleeps until bytes, close or error | `-1`, `EAGAIN` |
| `send`, kernel send buffer full | Sleeps until there is room | `-1`, `EAGAIN` |
| `read` on a disk file not in the page cache | Waits for the device | **Still waits** |

For a socket `read`, the return value has four meanings:

- **Positive:** that many bytes arrived. It may be fewer than you asked for.
- **Zero:** the peer finished sending (end of file).
- **`-1` with `EAGAIN`:** nothing right now. The connection is healthy.
- **`-1` with another error:** `EINTR` means a signal interrupted the call, so retry. Otherwise close.

#### 2. Why readiness: know when to try again

Non-blocking calls alone give you a bad choice: retry every socket in a tight loop and burn a CPU core. `epoll` solves this. It keeps an interest list of descriptors you registered and a ready list of those that can do I/O. Your thread sleeps in one place, `epoll_wait`, until the ready list has something. [manpages.debian.org](https://manpages.debian.org/testing/manpages/epoll.7.en.html)

An event says "try now on this descriptor". It carries **no data**. Your program still calls `read`.

```mermaid
sequenceDiagram
    participant B as Client B
    participant K as Kernel
    participant S as Server loop
    S->>K: epoll_ctl ADD fd 6 for EPOLLIN
    S->>K: epoll_wait (sleeps)
    B->>K: send "temp=2"
    K-->>S: fd 6 is readable (no bytes)
    S->>K: read fd 6
    K-->>S: 6 bytes
    S->>K: read fd 6
    K-->>S: EAGAIN
    S->>K: epoll_wait (sleeps)
    B->>K: send "1" and newline
    K-->>S: fd 6 is readable
    S->>K: read fd 6
    K-->>S: 2 bytes
```

#### 3. Interest registration

`epoll_ctl` edits the interest list: `ADD` a descriptor, `MOD` its event mask, or `DEL` it.

- `EPOLLIN`: tell me when a `read` (or, on a listening socket, an `accept`) is worth trying.
- `EPOLLOUT`: tell me when a `write` is worth trying.
- `EPOLLERR` and `EPOLLHUP` (error, hang-up) are reported even if you did not ask. [manpages.debian.org](https://manpages.debian.org/testing/manpages-dev/epoll_ctl.2.en.html)

**Register only what you can act on.** An idle socket almost always has room to send, so `EPOLLOUT` with nothing to send fires continuously. In a 100 ms probe on an idle socket, `EPOLLIN` produced 0 events and `EPOLLOUT` produced 380,423.

#### 4. Worked example: the ingest server

Shared setup, `common.h`:

```c
#define _GNU_SOURCE
#include <errno.h>
#include <fcntl.h>
#include <netinet/in.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

static void die(const char *w) { perror(w); exit(1); }

static int listener(int flags) {
    int ls = socket(AF_INET, SOCK_STREAM | flags, 0), one = 1;
    if (ls < 0) die("socket");
    setsockopt(ls, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(9000),
                             .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    if (bind(ls, (struct sockaddr *)&a, sizeof a) < 0) die("bind");
    if (listen(ls, 128) < 0) die("listen");
    return ls;
}
```

The server, `ingest.c`:

```c
#include "common.h"
static long lines;   /* one global count, so split records do not matter */

static void watch(int ep, int fd) {
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = fd };
    if (epoll_ctl(ep, EPOLL_CTL_ADD, fd, &ev) < 0) die("epoll_ctl");
}

static void accept_all(int ep, int ls) {
    for (;;) {
        /* the new socket must be made non-blocking explicitly */
        int c = accept4(ls, NULL, NULL, SOCK_NONBLOCK);
        if (c >= 0) { watch(ep, c); continue; }
        if (errno == EAGAIN || errno == EWOULDBLOCK) return;  /* queue empty */
        if (errno == EINTR || errno == ECONNABORTED) continue;
        die("accept4");
    }
}

static void drain(int fd) {
    char buf[4096];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof buf);
        if (n > 0) {                       /* use only the n bytes received */
            for (ssize_t i = 0; i < n; i++) lines += buf[i] == '\n';
            continue;                      /* there may be more */
        }
        if (n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)) return;
        if (n < 0 && errno == EINTR) continue;
        if (n < 0) perror("read");
        close(fd);      /* also drops it from epoll: no duplicate fds here */
        printf("lines=%ld\n", lines); fflush(stdout);
        return;
    }
}

int main(void) {
    int ls = listener(SOCK_NONBLOCK);
    int ep = epoll_create1(0);             /* the epoll instance */
    if (ep < 0) die("epoll_create1");
    watch(ep, ls);
    for (;;) {
        struct epoll_event evs[64];
        int k = epoll_wait(ep, evs, 64, -1);        /* the only place to sleep */
        if (k < 0) { if (errno == EINTR) continue; die("epoll_wait"); }
        for (int i = 0; i < k; i++) {
            if (evs[i].data.fd == ls) accept_all(ep, ls);
            else drain(evs[i].data.fd);
        }
    }
}
```

The accepted socket needs its own flag because on Linux it does not inherit `O_NONBLOCK` from the listener. [manpages.debian.org](https://manpages.debian.org/testing/manpages-dev/accept4.2.en.html)

#### 5. Proof from the trace: two misconceptions

Same two clients, trimmed output:

```text
epoll_wait(4, [{events=EPOLLIN, data={u32=6}}], 64, -1) = 1
read(6, "temp=2", 4096)          = 6
read(6, 0x7ffd548889d0, 4096)    = -1 EAGAIN
epoll_wait(4, [{events=EPOLLIN, data={u32=6}}], 64, -1) = 1   <0.499966>
read(6, "1\n", 4096)             = 2
read(6, 0x7ffd548889d0, 4096)    = -1 EAGAIN
```

**"epoll reads for me" is false.** `epoll_wait` returned an event flag and the number you stored in `data`. The bytes appear only in the `read` lines.

**"An event means a whole message arrived" is false.** The first event delivered `temp=2`, which is half a record. TCP is a stream of bytes with no record boundaries. The blocking trace merged two sends into one read, and this trace split one record across two.

A was connected and silent throughout, and it delayed nobody.

#### 6. Level-triggered and edge-triggered

These are two rules for when an event is reported.

- **Level-triggered (default):** reported as long as the condition holds, for example while unread bytes remain.
- **Edge-triggered (`EPOLLET`):** reported when something changes, such as new data arriving.

A probe sent 10,000 bytes once and did only **one** 512-byte `read` per event:

| Mode | Events | Bytes consumed |
| --- | --- | --- |
| Level-triggered | 20 | 10,000 |
| Edge-triggered | 1 | 512 |

With edge triggering, 9,488 bytes sat unread and no further event came. The manual's rule is to use non-blocking descriptors, and wait again only after `read` or `write` returns `EAGAIN`. [manpages.debian.org](https://manpages.debian.org/bullseye/manpages/epoll.7.en.html)

---

### Faded Example

A sensor collector uses plain `accept` and edge-triggered client sockets. Fill blanks 1 to 6. `main` matches `ingest.c`, except that it calls `set_nonblocking(ls)` on the listener, which stays level-triggered.

```c
static long bytes;

static void set_nonblocking(int fd) {
    int flags = fcntl(fd, F_GETFL, 0);
    if (flags < 0) die("F_GETFL");
    if (fcntl(fd, F_SETFL, /* (1) */) < 0) die("F_SETFL");
}

static void on_listener(int ep, int ls) {
    for (;;) {
        int c = accept(ls, NULL, NULL);
        if (c < 0) {
            if (/* (2) */) return;
            if (errno == EINTR || errno == ECONNABORTED) continue;
            die("accept");
        }
        /* (3) */
        struct epoll_event ev = { .events = /* (4) */, .data.fd = c };
        if (epoll_ctl(ep, EPOLL_CTL_ADD, c, &ev) < 0) die("epoll_ctl");
    }
}

static void on_client(int fd) {
    char buf[512];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof buf);
        if (n > 0) { bytes += n; /* (5) */ }
        if (n < 0 && errno == EINTR) continue;
        if (/* (6) */) return;
        close(fd);
        printf("bytes=%ld\n", bytes); fflush(stdout);
        return;
    }
}
```

> [!question] Fill the six blanks  
> Then predict: if blank 5 were `return;`, what would a client see after sending 10,000 bytes and staying connected?

> [!check]- Answer & Why
>
> 1. `flags | O_NONBLOCK`. Writing only `O_NONBLOCK` would overwrite the other status flags.
> 2. `errno == EAGAIN || errno == EWOULDBLOCK`. The pending-connection queue is empty, which is normal.
> 3. `set_nonblocking(c);`. Without it, the second `read` on a quiet client sleeps and freezes the loop.
> 4. `EPOLLIN | EPOLLET`. You have nothing to send, so no `EPOLLOUT`.
> 5. `continue;`. Keep reading until the kernel says `EAGAIN`.
> 6. `n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)`. The connection stays open.
>
> With `return;` at blank 5, the server reads 512 bytes and waits for a change that may never come. The other 9,488 bytes stay in the kernel. A client waiting for a reply would wait with it. The completed program counted all 10,000 bytes in the test run.

---

### Boundary Conditions & Failure Modes

#### Where readiness does not help

- **Regular files.** `epoll_ctl` refuses them with `EPERM`. The `open(2)` text, as quoted on a kernel list, says `O_NONBLOCK` has no effect for regular files and block devices. A slow disk read inside your loop stalls every client. [man7](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html?from_theconsensus=1)[lore.kernel.org](https://lore.kernel.org/all/7c57da7d-6ac9-6a63-62fd-42453f7bedf9@gmail.com/)
- **CPU-heavy handlers.** `epoll` removes waiting, not computing. A long calculation causes head-of-line blocking. Send that work to a bounded worker pool.

#### Where the loop itself breaks

- **Readiness is a hint.** A pending connection can be gone before you call `accept`, and a blocking listener would then sleep. The `select(2)` manual likewise warns of spurious readiness and suggests `O_NONBLOCK`. Always handle `EAGAIN`. [man7](https://man7.org/linux/man-pages/man2/accept4.2.html)[manpages.debian.org](https://manpages.debian.org/jessie/manpages-dev/select.2.en.html)
- **One greedy sender.** Draining until `EAGAIN` may run for a very long time if a client sends as fast as you read. With level triggering, you can cap reads per event and be told again. With edge triggering, a cap strands data unless you keep your own list of unfinished descriptors.
- **Out of descriptors.** When `accept4` fails with `EMFILE`, the connection stays queued and the level-triggered listener stays ready. A probe got an event and the same failure on every pass. `ingest.c` simply exits. A server that keeps running should drop `EPOLLIN` interest on the listener until a descriptor is freed, or it will spin.
- **Writing to a closed peer.** This can raise the `SIGPIPE` signal and kill the process. Use `send` with `MSG_NOSIGNAL` and handle the returned error.
- **Duplicated descriptors.** `close` removes a registration only once every descriptor for the same open socket is closed. After `dup` or `fork`, use `EPOLL_CTL_DEL` explicitly. [manpages.debian.org](https://manpages.debian.org/testing/manpages/epoll.7.en.html)

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the frozen gateway  
> The listener is blocking and registered for `EPOLLIN`. This runs for each event:
>
> 
>
```c
if (fd == ls) {
    int c = accept4(ls, NULL, NULL, 0);
    struct epoll_event ev = { .events = EPOLLIN | EPOLLOUT, .data.fd = c };
    epoll_ctl(ep, EPOLL_CTL_ADD, c, &ev);
} else {
    ssize_t n = read(fd, buf, sizeof buf);
    if (n > 0) handle(buf, n);
    else close(fd);
}
```
>
> A client connects and stays silent.
>
> 1. What happens, and why?
> 2. A teammate changes only the `accept4` flag to `SOCK_NONBLOCK`. What happens now?
> 3. They also ignore `EAGAIN` instead of closing. What happens now?
> 4. Write the full fix without looking back.

> [!check]- Answer & Why
>
> 1. **The whole server freezes.** The new socket is writable, so `EPOLLOUT` fires at once. The code calls `read` without checking the event type, and the blocking socket sleeps.
> 2. **The healthy client is disconnected.** `read` returns `-1` with `EAGAIN`, and `n <= 0` is treated as fatal.
> 3. **The CPU spins.** Level-triggered `EPOLLOUT` stays true. A test run counted 748,088 wake-ups in about 300 ms.
> 4. Register clients for `EPOLLIN` only, accept with `SOCK_NONBLOCK`, make the listener non-blocking, and use `accept_all` and `drain` from the worked example. With `EPOLLOUT` removed, the test run showed 0 wake-ups for the silent client.
>
> Each partial fix exposed the next defect. Blocking mode, error handling and interest mask must all be right.

> [!question] Transfer: the slow replica  
> A leader must send a 4 MiB snapshot to one follower over a non-blocking socket, already registered for `EPOLLIN` to receive replies. The current code is:
>
> 
>
```c
while (off < len) {
    ssize_t n = send(fd, snap + off, len - off, MSG_NOSIGNAL);
    if (n > 0) off += n;
}
```
>
> 1. What goes wrong when the follower is slow?
> 2. Rewrite it so the loop can serve other sockets while waiting. State exactly when `EPOLLOUT` is on.
> 3. When `off == len`, has the follower applied the snapshot?

> [!check]- Answer & Why
>
> 1. Once the kernel send buffer fills, `send` returns `-1` with `EAGAIN` repeatedly. The loop burns CPU and serves nobody else.
> 2. Call `pump` once to start, then on each `EPOLLOUT` event.
>
> 
>
```c
static void want(int ep, int fd, uint32_t events) {
    struct epoll_event ev = { .events = events, .data.fd = fd };
    if (epoll_ctl(ep, EPOLL_CTL_MOD, fd, &ev) < 0) die("mod");
}
static void pump(int ep, int fd) {       /* snap, len, off are file-scope */
    while (off < len) {
        ssize_t n = send(fd, snap + off, len - off, MSG_NOSIGNAL);
        if (n >= 0) { off += (size_t)n; continue; }
        if (errno == EINTR) continue;
        if (errno == EAGAIN || errno == EWOULDBLOCK) {
            want(ep, fd, EPOLLIN | EPOLLOUT);   /* blocked: ask to be told */
            return;
        }
        die("send");            /* a real service drops only this follower */
    }
    want(ep, fd, EPOLLIN);      /* finished: stop asking */
}
```
>
> `EPOLLOUT` is on only while bytes remain **and** the kernel has refused them. In a test over a local socket pair with a deliberately slow reader, the first call placed 219,264 bytes before `EAGAIN`, and 21 waits completed the transfer.
>
> 3. **No.** It means the local kernel accepted the bytes. A successful send gives no indication that delivery succeeded. To know the snapshot was applied, the follower's program must send back an acknowledgement after applying it.  
>    [man.archlinux.org](https://man.archlinux.org/man/send.2.en.txt)  
>    With many followers, each needs its own `off`. ch06.it04 builds that.

---

### Retention Anchors

**Decision triggers**

| You see | Think |
| --- | --- |
| Trace shows a long `read` or `accept` while other clients wait | Blocking descriptor in a shared loop |
| CPU at 100% with idle clients | `EPOLLOUT` left on, or an error that leaves readiness true |
| Client sent everything, server stopped partway | Edge-triggered without draining to `EAGAIN` |
| Healthy clients disconnected at random | `EAGAIN` treated as failure |
| Records occasionally garbled or cut | Code assumed one read equals one message |

**Invariants**

1. Every socket in the loop is non-blocking, including each accepted one.
2. The loop intends to sleep in exactly one place: `epoll_wait`.
3. An event is permission to try. The call's return value is the truth.
4. `EAGAIN` means keep the connection and wait.
5. Interest matches what you can act on now.

**Common traps:** expecting `epoll` to deliver data, expecting one event per message, expecting it to make disk or CPU work non-blocking, and treating a successful `send` as proof of processing.

**Sources checked:** [epoll(7)](https://manpages.debian.org/testing/manpages/epoll.7.en.html), [epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html), [accept(2)](https://man7.org/linux/man-pages/man2/accept4.2.html), [read(2)](https://man.archlinux.org/man/read.2.en), [send(2)](https://man.archlinux.org/man/send.2.en.txt), [select(2)](https://manpages.debian.org/jessie/manpages-dev/select.2.en.html), [open(2) quoted on lore.kernel.org](https://lore.kernel.org/all/7c57da7d-6ac9-6a63-62fd-42453f7bedf9@gmail.com/).
