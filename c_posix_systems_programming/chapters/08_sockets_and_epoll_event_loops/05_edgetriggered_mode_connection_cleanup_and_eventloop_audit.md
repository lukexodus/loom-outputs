## Edge-Triggered Mode, Connection Cleanup, and Event-Loop Audit

### Advance Organizer

**Where you are.** In ch08.it04 you built an echo server around `epoll_wait` in *level-triggered* mode, with one heap-allocated `struct conn` per client. Level-triggered means epoll keeps reporting a socket for as long as unread bytes remain. From ch05.it04, an ASan report tells you the access type and the allocation site, and its leak checker (LeakSanitizer, "LSan") prints unfreed memory when the program exits.

**Problems this unit solves.**

1. **Edge-triggered mode.** Here epoll reports a socket once per *change*, not continuously. This is a trade: fewer wakeups for a stricter contract, and many production servers stay level-triggered. We learn it because it exposes the difference between *readiness* (the kernel says "something happened") and *completion* (you finished the work), and because its failure mode is silent.
2. **Connection teardown.** A server runs for weeks, so every client that comes and goes must leave no trace: no open file descriptor, no epoll registration, no heap memory.
3. **Audit of a running server.** You will observe leaks in a live process instead of reading code and hoping.

**Defaults used in this unit.** Port 9000 on loopback. A 16-byte read buffer, deliberately tiny so that partial reads are easy to trigger (real servers use 4096 or more). The listening socket stays level-triggered, and mixing modes in one epoll set is legal. If a write would block, the server drops that client; output queues need `EPOLLOUT`, which is out of scope here.

> [!question] Entry Prediction  
> A client sends 100 bytes in one burst. The connection is registered with `EPOLLIN | EPOLLET`, and the handler runs `read(fd, buf, 16)` **once**, echoes those 16 bytes, and returns to the loop.
>
> 1. What does the next `epoll_wait` do?
> 2. How many echoed bytes does the client eventually receive?
>
> Commit to both answers before opening the key.

> [!check]- Answer & Why
>
> 1. It **blocks**. 84 bytes are still unread, but nothing *new* happened to the socket, and edge-triggered epoll reports new happenings, not leftovers.
> 2. **16 bytes**, then silence. A level-triggered loop would have returned immediately because the buffer was still non-empty, which is why the same handler works there. Under edge-triggered mode the handler must keep reading until the kernel says "nothing more right now."

### Concrete-to-Abstract Model

**Concrete.** Level-triggered is a lamp on your mailbox that stays lit while any letter is inside. Edge-triggered is a doorbell that rings once per delivery. If you take out one letter of three and walk away, the lamp keeps shining but the bell stays silent.

**Representational.** The same 100-byte burst, step by step:

| Step | Bytes unread in the socket | Level-triggered `epoll_wait` | Edge-triggered `epoll_wait` |
| --- | --- | --- | --- |
| 100 bytes arrive | 100 | returns the socket | returns the socket |
| handler reads 16 | 84 | returns it again (still non-empty) | **blocks** |
| 20 more bytes arrive | 104 | returns it | returns it |

The last row is the trap. Edge-triggered code that reads once per event appears to work whenever messages are small and arrive one at a time. It breaks only when a burst leaves leftovers, so light-load tests pass and the hang shows up in production.

**Abstract: the edge-triggered contract.**

- Register with `EPOLLET`.
- Make the fd nonblocking (`O_NONBLOCK`).
- On every event, call `read` in a loop until it returns `-1` with `errno == EAGAIN`, meaning "nothing available right now." Only then have you completed the work the readiness announced.

The nonblocking requirement matters because the *last* read of every drain returns "nothing right now." On a blocking socket that read would sleep, and your single loop would stall on one client, the problem from ch08.it03.

Boundary: the precise rule for which arrivals queue a new event is a kernel detail. The drain-to-`EAGAIN` contract is safe whatever that rule is, so design to the contract.

### The Connection Lifecycle and Teardown

A connection owns three things, and `close` releases only some of them.

| Resource | Lives in | Released by |
| --- | --- | --- |
| File descriptor (a small integer naming the open socket) | kernel | `close(fd)` |
| epoll registration (the entry in epoll's *interest list*, its list of watched sockets) | kernel | `EPOLL_CTL_DEL`, or `close` of the *last* fd for the socket |
| `struct conn` | heap | `free(c)` only |

Closing a socket frees nothing on the heap. Your `malloc`/`free` pairing from ch04 applies unchanged.

```mermaid
flowchart TD
  A["accept: new fd"] --> B["set O_NONBLOCK, calloc conn"]
  B --> C["epoll_ctl ADD with EPOLLIN, EPOLLRDHUP, EPOLLET"]
  C --> D["epoll_wait reports conn"]
  D --> E["drain loop: read"]
  E -->|"n > 0"| F["echo bytes, read again"]
  F --> E
  E -->|"EAGAIN"| D
  E -->|"n == 0 (peer sent FIN)"| G["teardown"]
  E -->|"hard error, e.g. ECONNRESET"| G
  F -->|"write failed"| G
  G --> H["1 epoll_ctl DEL, 2 close fd, 3 free conn"]
```

Every arrow into "teardown" is a way a connection's life can end, and each must reach all three steps. That is the ownership discipline of ch04.it04, applied to a connection instead of a buffer.

**What `EPOLLRDHUP` adds.** When a peer finishes sending, it emits a **FIN** (a packet meaning "I'm done sending"). A peer that aborts emits an **RST** (reset), and your next `read` fails with `ECONNRESET`. If you request `EPOLLRDHUP`, epoll flags the FIN without needing a `read`. `EPOLLHUP` and `EPOLLERR` are always reported. Bytes sent *before* the FIN may still be unread, so these flags are a hint to run the drain loop, not a command to close. The loop meets `n == 0` at the end and tears down then. Default used here: when the peer finishes, we echo what remains and close both directions.

**Shared-fd boundary.** The registration belongs to the kernel's record of the open socket (its *open file description*), not to your fd number. `dup` and `fork` create extra fd numbers for the same record. Closing one number leaves the registration alive while another number remains. So `EPOLL_CTL_DEL` comes *before* `close`, always.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the hang, then the fix

Save this as `echo_et.c`. It is the complete server with the **single-read bug** deliberately in `on_readable`.

```c
#define _GNU_SOURCE
#include <errno.h>
#include <fcntl.h>
#include <netinet/in.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define PORT 9000
#define MAX_EVENTS 64

struct conn { int fd; unsigned long echoed; };   /* 4 + 4 padding + 8 = 16 bytes */

static volatile sig_atomic_t g_stop = 0;
static void on_sigint(int sig) { (void)sig; g_stop = 1; }

static int set_nonblocking(int fd)
{
    int fl = fcntl(fd, F_GETFL, 0);
    if (fl < 0) return -1;
    return fcntl(fd, F_SETFL, fl | O_NONBLOCK);
}

static int write_all(int fd, const char *p, size_t len)
{
    while (len > 0) {
        ssize_t n = write(fd, p, len);
        if (n < 0) {
            if (errno == EINTR) continue;
            return -1;                 /* includes EAGAIN: drop slow client */
        }
        p += n;
        len -= (size_t)n;
    }
    return 0;
}

static struct conn *conn_new(int fd)
{
    struct conn *c = calloc(1, sizeof *c);
    if (c == NULL) return NULL;
    c->fd = fd;
    return c;
}

static void conn_close(int ep, struct conn *c)
{
    epoll_ctl(ep, EPOLL_CTL_DEL, c->fd, NULL);   /* 1: unregister */
    close(c->fd);                                /* 2: release the fd */
    free(c);                                     /* 3: release the heap state */
}

static void on_readable(int ep, struct conn *c)  /* BUG: one read per event */
{
    char buf[16];
    ssize_t n = read(c->fd, buf, sizeof buf);
    if (n > 0) {
        if (write_all(c->fd, buf, (size_t)n) < 0) conn_close(ep, c);
        else c->echoed += (unsigned long)n;
    } else if (n == 0) {
        conn_close(ep, c);
    } else if (errno != EAGAIN && errno != EWOULDBLOCK && errno != EINTR) {
        conn_close(ep, c);
    }
}

static void accept_all(int ep, int lfd)
{
    for (;;) {
        int fd = accept(lfd, NULL, NULL);
        if (fd < 0) {
            if (errno == EINTR) continue;
            if (errno != EAGAIN && errno != EWOULDBLOCK) perror("accept");
            return;
        }
        if (set_nonblocking(fd) < 0) { close(fd); continue; }
        struct conn *c = conn_new(fd);
        if (c == NULL) { close(fd); continue; }
        struct epoll_event ev = { .events = EPOLLIN | EPOLLRDHUP | EPOLLET, .data.ptr = c };
        if (epoll_ctl(ep, EPOLL_CTL_ADD, fd, &ev) < 0) {
            perror("epoll_ctl add");
            free(c);
            close(fd);
        }
    }
}

int main(void)
{
    struct sigaction sa = {0};
    sigemptyset(&sa.sa_mask);
    sa.sa_handler = on_sigint;
    sigaction(SIGINT, &sa, NULL);
    sa.sa_handler = SIG_IGN;                 /* dead peers must not kill us via SIGPIPE */
    sigaction(SIGPIPE, &sa, NULL);

    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    if (lfd < 0) { perror("socket"); return 1; }
    int yes = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
    struct sockaddr_in addr = {0};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    addr.sin_port = htons(PORT);
    if (bind(lfd, (struct sockaddr *)&addr, sizeof addr) < 0 ||
        listen(lfd, 128) < 0 || set_nonblocking(lfd) < 0) {
        perror("setup");
        close(lfd);
        return 1;
    }

    int ep = epoll_create1(0);
    if (ep < 0) { perror("epoll_create1"); close(lfd); return 1; }
    struct epoll_event lev = { .events = EPOLLIN, .data.ptr = NULL };  /* listener: level-triggered */
    if (epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &lev) < 0) { perror("epoll_ctl"); close(ep); close(lfd); return 1; }

    struct epoll_event evs[MAX_EVENTS];
    while (!g_stop) {
        int n = epoll_wait(ep, evs, MAX_EVENTS, 500);  /* timeout so g_stop is rechecked */
        if (n < 0) {
            if (errno == EINTR) continue;
            perror("epoll_wait");
            break;
        }
        for (int i = 0; i < n; i++) {
            if (evs[i].data.ptr == NULL) accept_all(ep, lfd);
            else on_readable(ep, evs[i].data.ptr);
        }
    }
    close(ep);
    close(lfd);
    return 0;
}
```

**Step 1: build and start.**

```
gcc -std=c11 -Wall -Wextra -g -fsanitize=address,undefined -o echo_et echo_et.c
./echo_et &
```

**Step 2: send 100 bytes and count what comes back** (bash's `/dev/tcp` acts as a client):

```
bash -c 'exec 3<>/dev/tcp/127.0.0.1/9000; head -c 100 /dev/zero | tr "\0" x >&3; timeout 2 cat <&3 | wc -c'
```

Output: `16`. This matches the prediction.

**Step 3: diagnose.** The 100 bytes arrived as one burst, so there was one event. One `read` took 16 bytes. The other 84 produced no new event, so the loop slept and the connection stalled. When the client later disconnects, the server wakes, reads 16 *more* bytes, and returns again. It never reaches `read() == 0`, so the connection is never torn down. The hang is also a leak.

**Step 4: fix by replacing `on_readable` with the drain loop.**

```c
static void on_readable(int ep, struct conn *c)
{
    char buf[16];
    for (;;) {
        ssize_t n = read(c->fd, buf, sizeof buf);
        if (n > 0) {                                   /* data: echo it, then ask again */
            if (write_all(c->fd, buf, (size_t)n) < 0) { conn_close(ep, c); return; }
            c->echoed += (unsigned long)n;
            continue;
        }
        if (n == 0) { conn_close(ep, c); return; }     /* FIN seen and everything before it drained */
        if (errno == EINTR) continue;                  /* interrupted by a signal: retry */
        if (errno == EAGAIN || errno == EWOULDBLOCK)
            return;                                    /* drained: now the next arrival will ring the bell */
        conn_close(ep, c);                             /* hard error such as ECONNRESET */
        return;
    }
}
```

Each exit does a specific job.

- `continue` after data: the bytes just read prove nothing yet says the socket is empty.
- `EAGAIN` return: the only exit that leaves the connection alive.
- `n == 0`, write failure, and hard error: the three ways a connection ends. Each reaches `conn_close`, and each then `return`s so `c` is never touched after `free`.

Rebuild, restart, rerun Step 2. Output: `100`.

> [!question] Faded Step: Find the leak in a seeded server  
> A teammate "improved" the last branch of `on_readable` and shipped this:
>
> 
>
```c
        if (errno == EINTR) continue;
        if (errno == EAGAIN || errno == EWOULDBLOCK) return;
        perror("read");
        return;
```
>
> You start the ASan build and note its fd count: `ls /proc/$PID/fd | wc -l` prints `5`. You run 3 clean clients (send, close politely) and 1 client that aborts with an RST:
>
> 
>
```
python3 -c "import socket,struct;s=socket.create_connection(('127.0.0.1',9000));s.setsockopt(socket.SOL_SOCKET,socket.SO_LINGER,struct.pack('ii',1,0));s.send(b'hi');s.close()"
```
>
> The fd count is now `6`. After `kill -INT $PID`, LSan prints (addresses shortened):
>
> 
>
```
Direct leak of 16 byte(s) in 1 object(s) allocated from:
    #0 0x7f... in calloc
    #1 0x55... in conn_new echo_et.c:34
    #2 0x55... in accept_all echo_et.c:79
    #3 0x55... in main echo_et.c:127
```
>
> (a) Which resources leaked? (b) Why did only the aborting client leak? (c) The report shows an allocation site but no free site, so how do you locate the bug? (d) State the fix and how you would verify it.

> [!check]- Answer & Why  
> (a) **Two**: one fd (count 5 → 6) and one 16-byte `struct conn`. One missing teardown causes both, because teardown is three steps and the branch skipped all of them.
>
> (b) The clean clients end with `read() == 0` and reach `conn_close`. The RST client makes `read` fail with `ECONNRESET`, which lands in the `perror; return` branch. The error is reported, but nothing releases anything.
>
> (c) A leak report only tells you where memory was born. To find the missing death, list every way a connection's life can end: EOF, write failure, hard read error. Then check that each reaches `conn_close`. The hard-error branch doesn't. This is also why the leak counts as "direct" (Valgrind's "definitely lost" in ch05.it03): after the handler returns, the only remaining pointer to `c` was inside the kernel's epoll entry, which no tool can see from your program's memory.
>
> (d) Replace `perror("read"); return;` with `conn_close(ep, c); return;` (keep `perror` first if you want the log line). Verify by rerunning the same 3+1 clients: the fd count returns to `5`, and the shutdown prints no LSan report.

#### Misconception repair

**"Edge-triggered mode redelivers the event until the data is read."**

- *Why it feels right:* level-triggered does exactly that, and your it04 server relied on it.
- *Evidence:* the `16` in Step 2. 84 bytes sat unread and `epoll_wait` stayed silent.
- *Repair:* edge-triggered reports a change. If you leave bytes behind, you own them until something *new* happens, which may be never. The fix is a loop, not a retry later.

**"Closing the socket is enough to free the connection's heap state."**

- *Why it feels right:* the connection "ends" at `close`, so it feels like the end of everything.
- *Evidence:* the seeded server above, where `close` was the missing half of the cleanup and the struct leaked anyway. Even the fd leaked once `close` was skipped.
- *Repair:* `close` returns a kernel resource. `free` returns a heap resource. Teardown is one function that does both, in order: DEL, close, free.

### Exit Check (Production & Transfer)

> [!question] Production: write teardown from a blank file  
> In a new file `conn.c`, write from scratch a `struct conn` with `int fd` and `char *label`. Give it a `conn_new(int fd)` that stores `strdup("client")` as the label, plus a `conn_close(int ep, struct conn *c)`. Handle every failure inside `conn_new` so it never leaks, and never use `c` after releasing it.

> [!check]- Answer & Why
>
> 
>
```c
#define _GNU_SOURCE
#include <stdlib.h>
#include <string.h>
#include <sys/epoll.h>
#include <unistd.h>

struct conn { int fd; char *label; };

struct conn *conn_new(int fd)
{
    struct conn *c = calloc(1, sizeof *c);
    if (c == NULL) return NULL;
    c->label = strdup("client");
    if (c->label == NULL) { free(c); return NULL; }   /* undo the first allocation */
    c->fd = fd;
    return c;
}

void conn_close(int ep, struct conn *c)
{
    epoll_ctl(ep, EPOLL_CTL_DEL, c->fd, NULL);   /* read c->fd while c is still valid */
    close(c->fd);
    free(c->label);                              /* inner allocation first, then the struct */
    free(c);
}
```
>
> The struct now owns two heap blocks, so teardown frees both. If it freed `c` first, `c->label` would be unreachable, a leak. If `strdup` fails, the already-allocated struct must be freed on that path, the same error-path cleanup as ch04.it04. The caller still owns `fd` on failure and closes it, as `accept_all` does.

> [!question] Transfer: the "shortcut" review  
> A reviewer says: "`EPOLL_CTL_DEL` is redundant because `close` removes the fd from epoll. Delete it to save a syscall." Your server also forks a helper with `fork` + `execve` (ch06) that inherits the client socket because nobody set `FD_CLOEXEC`. Predict what happens when the parent runs `close(c->fd); free(c);` without the DEL, and name two things the sanitizer or the client will observe.

> [!check]- Answer & Why  
> The child still holds a second fd number for the same open socket, so the registration is **not** removed. Two observable consequences follow:
>
> 1. The client never receives the server's FIN, because the socket is not really closed until the helper's copy closes. The client hangs waiting.
> 2. When data or an error later arrives, epoll still returns `data.ptr`, which points at the freed `struct conn`. ASan reports `heap-use-after-free` inside `on_readable`, with the free site in `conn_close`.
>
> The shortcut is only valid when exactly one fd refers to the socket. Explicit DEL makes correctness independent of that assumption. Setting `FD_CLOEXEC` also prevents the helper from inheriting the socket in the first place, so the two defenses complement each other.

> [!question] Unaided Gate: convert and stress  
> Start from your own **level-triggered** echo server from ch08.it04. Without looking at the code above:
>
> 1. Make accepted sockets nonblocking and register them with `EPOLLIN | EPOLLRDHUP | EPOLLET`.
> 2. Convert the read path to drain-until-`EAGAIN`.
> 3. Make every connection end go through one `conn_close` (DEL, close, free).
> 4. Install the `SIGINT` flag handler and ignore `SIGPIPE`.
> 5. Build with `-fsanitize=address,undefined`, start the server, and record `ls /proc/$PID/fd | wc -l`.
> 6. Run 200 concurrent clients, each sending 5000 bytes and reading the echo, then run a few RST clients (like the Python line above). Stress script:
>
> 
>
```
{ for i in $(seq 200); do
    bash -c 'exec 3<>/dev/tcp/127.0.0.1/9000; head -c 5000 /dev/zero | tr "\0" x >&3; timeout 1 cat <&3 | wc -c' &
  done; wait; } | sort | uniq -c
```
>
> **Pass criteria, all four:** the stress prints exactly `200 5000`; the fd count equals the starting count after all clients are gone; `kill -INT $PID; wait $PID` prints no ASan or UBSan report; and an unsanitized build run under `valgrind --leak-check=full --track-fds=yes` shows no definitely-lost blocks and no open sockets at exit (only inherited fds 0, 1, 2).

> [!check]- Answer & Why  
> **Reading failures:**
>
| Symptom | Cause |
| --- | --- |
| Stress prints lines other than `200 5000` (e.g. `200 16`) | read path is not draining; a burst left leftovers |
| Server stalls on one client, others hang | an fd is still blocking, so the last read of a drain sleeps |
| fd count stays higher after clients leave | some connection end skips `close`; look for a branch that returns without `conn_close` |
| LSan "Direct leak ... conn_new" | some connection end skips `free`; list every end of a connection's life and check each |
| `heap-use-after-free` in `on_readable` | `c` used after `conn_close`, or the registration survived `free` (shared fd, missing DEL) |
| Server dies mid-stress | `SIGPIPE` not ignored: a write to a vanished peer killed it |
>
> If LSan reports it cannot run (common inside restricted containers that block debugging calls), the Valgrind run is the substitute. `--track-fds=yes` makes it list any socket still open at exit with the stack that created it.

### Retention Anchors

**Core primitives**

- `EPOLLET`: report changes, not leftovers.
- Drain loop: `read` until `-1`/`EAGAIN`; `EINTR` means retry; `0` means peer finished.
- `EPOLLRDHUP`: an early hint that the peer sent FIN. Drain first, then tear down.
- Teardown: `EPOLL_CTL_DEL`, `close`, `free`, in that order, then never touch `c`.
- Audit observations: fd count via `/proc/PID/fd`, LSan or Valgrind leak report at exit, `--track-fds` for leftover sockets.

**Causal edges**

- Leftover bytes → no new change → no new event → stalled client (and no EOF, so never torn down).
- Hard read error → skipped teardown → leaked fd *and* leaked heap struct.
- Pointer held only inside epoll → invisible to leak tools → reported as a direct leak.
- `dup`/`fork`/missing `FD_CLOEXEC` → extra fd for the same socket → `close` doesn't unregister → events carry a freed pointer.

**Boundary conditions**

- Edge-triggered requires nonblocking fds *and* complete draining. Drop either and the loop hangs or stalls.
- `close` removes the registration only when it closes the *last* fd for that socket; explicit DEL removes the dependency on that fact.
- Free only the connection whose event you are handling. Freeing another connection mid-batch can leave a stale entry later in the same `evs[]` array.
- The listener's accept loop follows the same drain discipline (until `EAGAIN`) even though it stays level-triggered here.
- Output queuing with `EPOLLOUT` is out of scope: this server drops clients whose writes would block.
- The next unit, ch09.it01, moves from one process's event loop to code that runs in several places at once, where the lifetime questions you practiced here become sharper.
