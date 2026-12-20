## epoll: Level-Triggered Event Loop With Per-Connection State

### Advance Organizer

**Goal.** Write a single-threaded server that serves many clients at once. It asks the kernel which sockets are ready, then does a small piece of work for each one. Each client gets its own heap-allocated struct that remembers where that client's conversation stands.

**You already have (one-line refresher).** From *Why Blocking Fails*: a non-blocking socket returns `EAGAIN` instead of waiting, and "readable" means "a `read` will not block right now". It does not mean "a whole message has arrived".

**New tools in this unit:**

| Name | One-line meaning |
| --- | --- |
| `epoll_create1` | Ask the kernel for a new *epoll instance*. You get back a file descriptor that stands for it. |
| `epoll_ctl` | Add, modify, or delete one descriptor in that instance's **interest list** (the descriptors you asked the kernel to watch). |
| `epoll_wait` | Sleep until at least one watched descriptor is ready. The kernel hands back an array of "this one is ready" records. |
| Level-triggered | epoll's default mode: a descriptor is reported *every time you ask* while its condition is still true. (epoll has one other mode, covered next unit.) |
| Per-connection state struct | One `struct conn` per client holding its fd, its buffer, and its progress. |

**Use this procedure when** one thread must serve many sockets and you cannot let any one of them block the rest.

> [!question] Entry Prediction  
> A client has just sent the 5 bytes `hello`, and your blocked `epoll_wait` returns `1`.  
> (a) What does `events[0]` contain?  
> (b) Your handler then calls `read(fd, buf, 2)`, consuming only `he`, and returns to the top of the loop. What does the next `epoll_wait` do?
>
> > [!check]- Answer & Why  
> > (a) `events[0]` holds a bit mask (here `EPOLLIN`, meaning "readable") and a small token you supplied when you registered the descriptor. It holds **no bytes**. `epoll_wait` reports *readiness*, so you must still call `read`. This is the "readiness versus completion" distinction from the last unit.
> >
> > (b) It returns **immediately** with the same descriptor, because 3 bytes (`llo`) are still waiting. In level-triggered mode the kernel reports *current state* ("data is waiting right now"), not *a change* ("data just arrived"). This is a safety net: if you under-read, you will be told again.

---

### Conceptual Why + Worked Example

#### Why ask the kernel instead of looping

You could keep many non-blocking sockets and loop over all of them calling `read`. Almost every call returns `EAGAIN`, and the CPU runs flat out doing nothing. epoll swaps that for one call. You hand the kernel a list of descriptors, then sleep. The kernel wakes you with only the ones that are ready.

The structure looks like this:

```mermaid
flowchart LR
  subgraph K["Kernel: one epoll instance (epfd)"]
    I["Interest list: fd 3, fd 5, fd 6 (changed only by epoll_ctl)"]
    R["Ready list: watched fds whose condition is true right now"]
  end
  N["Bytes arrive, or a send buffer drains"] -->|"kernel marks the fd ready"| R
  I -->|"only listed fds can become ready"| R
  R -->|"epoll_wait copies up to maxevents records"| E["User array events[]: mask + data.ptr"]
  E -->|"loop reads data.ptr"| C["Heap: one struct conn per client"]
  C -->|"read / send on c->fd"| D["The actual bytes move here, not in epoll_wait"]
```

The diagram shows a boundary. epoll only tells you *who* is ready. The bytes move later, through `read` and `send` on the ordinary descriptor.

#### Why each client needs its own struct

A TCP connection spans many loop iterations: a read now, a half-finished write later. The loop has no "current client" variable that survives between wake-ups. So every piece of per-client progress must live *with the client*. That is the **per-connection state struct**.

`epoll_event` has a field called `data`, a union. We store a pointer to our struct in `data.ptr`. The kernel keeps that pointer and returns it to us untouched.

That raises a trap. The pointer must stay valid across many `epoll_wait` calls, possibly for minutes.

> [!question]  
> A tempting first version declares `struct conn c;` *inside* the `for (;;)` body of the accept path and registers `&c`. What does `data.ptr` point at when that client's next event arrives, and why is the compiler not going to warn you?
>
> > [!check]- Answer & Why  
> > `&c` is a pointer to an automatic (stack) object. Its storage ends when the block ends (the "dangling pointers to stack objects" bug from the heap unit). On the next event the kernel returns that stale address, and your code reads and writes memory that other calls are reusing. This is undefined behavior. The compiler sees only a valid pointer being copied into a struct field, so it has nothing to warn about. ASan may catch it as stack-use-after-scope, but the real fix is lifetime: use `calloc` so the struct lives until *you* free it. The kernel holds the pointer; **you** own the memory.

#### Worked code, part 1: types and helpers

The struct comes first, with the lifetime rule written into it.

```c
/* echo_epoll.c
 * build: gcc -Wall -Wextra -g -fsanitize=address -o echo_epoll echo_epoll.c */
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <netinet/in.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define BUF_CAP    4096
#define MAX_EVENTS 64

struct conn {
    int      fd;           /* the socket this struct describes             */
    int      is_listener;  /* 1 = listening socket, 0 = a client           */
    uint32_t events;       /* interest last registered: EPOLLIN or EPOLLOUT*/
    size_t   len;          /* bytes currently held in buf                  */
    size_t   off;          /* how many of those were already sent back     */
    char     buf[BUF_CAP];
};

static int live = 0;       /* struct conn objects currently allocated */

static void conn_close(int ep, struct conn *c);   /* defined later (faded) */
```

Layout check, using padding and alignment from earlier units. Offsets are `fd` 0, `is_listener` 4, `events` 8, then 4 bytes of padding, `len` 16, `off` 24, `buf` 32. So `sizeof(struct conn)` is $32 + 4096 = 4128$ bytes. One hundred clients cost $100 \times 4128 = 412{,}800$ bytes, about 400 KB, which is small.

The rest of part 1 is the create/destroy pair and two helpers.

```c
static int set_nonblock(int fd)
{
    int fl = fcntl(fd, F_GETFL, 0);
    if (fl < 0) return -1;
    return fcntl(fd, F_SETFL, fl | O_NONBLOCK);
}

static struct conn *conn_new(int fd, int is_listener)
{
    struct conn *c = calloc(1, sizeof *c);   /* zeroed: len = off = 0 */
    if (c == NULL) return NULL;
    c->fd = fd;
    c->is_listener = is_listener;
    live++;
    return c;
}

static void conn_destroy(struct conn *c)     /* pairs with conn_new */
{
    live--;
    free(c);
}

/* op is EPOLL_CTL_ADD or EPOLL_CTL_MOD. Stores c in data.ptr. */
static int register_conn(int ep, int op, struct conn *c, uint32_t events)
{
    struct epoll_event ev;
    memset(&ev, 0, sizeof ev);
    ev.events   = events;
    ev.data.ptr = c;
    if (epoll_ctl(ep, op, c->fd, &ev) < 0) return -1;
    c->events = events;
    return 0;
}

static int make_listener(unsigned short port)   /* lifecycle from ch08.it01 */
{
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) return -1;
    int yes = 1;
    setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes); /* quick restarts */
    struct sockaddr_in a;
    memset(&a, 0, sizeof a);
    a.sin_family      = AF_INET;
    a.sin_addr.s_addr = htonl(INADDR_ANY);
    a.sin_port        = htons(port);
    if (bind(fd, (struct sockaddr *)&a, sizeof a) < 0 ||
        listen(fd, 128) < 0 || set_nonblock(fd) < 0) {
        close(fd);
        return -1;
    }
    return fd;
}
```

#### Worked code, part 2: the three handlers

The design rule is that **the interest list always names the one thing this connection can make progress on.**

- If `buf` is empty, we want input, so we watch `EPOLLIN`.
- If `buf` holds unsent bytes, we want output, so we watch `EPOLLOUT` and stop watching input.

Without that rule, a level-triggered `EPOLLIN` would keep firing while we could not safely read, because the buffer is still full. We would either spin the CPU or overwrite unsent data.

```c
static void on_accept(int ep, struct conn *lc)
{
    int fd = accept(lc->fd, NULL, NULL);
    if (fd < 0) {                       /* EAGAIN etc.: nothing to do now */
        if (errno != EAGAIN && errno != EWOULDBLOCK && errno != EINTR)
            perror("accept");
        return;
    }
    if (set_nonblock(fd) < 0) { close(fd); return; }
    struct conn *c = conn_new(fd, 0);
    if (c == NULL) { close(fd); return; }                 /* unwind in reverse */
    if (register_conn(ep, EPOLL_CTL_ADD, c, EPOLLIN) < 0) {
        perror("epoll_ctl add");
        close(fd);
        conn_destroy(c);
        return;
    }
}

/* Send what is pending. Switch interest to match what remains. */
static void flush(int ep, struct conn *c)
{
    while (c->off < c->len) {
        /* MSG_NOSIGNAL: a vanished peer gives EPIPE, not a fatal SIGPIPE */
        ssize_t n = send(c->fd, c->buf + c->off, c->len - c->off, MSG_NOSIGNAL);
        if (n < 0) {
            if (errno == EINTR) continue;
            if (errno == EAGAIN || errno == EWOULDBLOCK) {   /* short write */
                if (c->events != EPOLLOUT &&
                    register_conn(ep, EPOLL_CTL_MOD, c, EPOLLOUT) < 0) {
                    perror("epoll_ctl mod");
                    conn_close(ep, c);
                }
                return;                                      /* resume on EPOLLOUT */
            }
            conn_close(ep, c);                               /* real error */
            return;
        }
        c->off += (size_t)n;
    }
    c->len = 0;                                  /* everything sent: buffer empty */
    c->off = 0;
    if (c->events != EPOLLIN &&
        register_conn(ep, EPOLL_CTL_MOD, c, EPOLLIN) < 0) {
        perror("epoll_ctl mod");
        conn_close(ep, c);
    }
}

/* Only called while len == off == 0, because that is the only time we watch EPOLLIN. */
static void on_readable(int ep, struct conn *c)
{
    ssize_t n = read(c->fd, c->buf, BUF_CAP);
    if (n > 0) {
        c->len = (size_t)n;
        c->off = 0;
        flush(ep, c);
    } else if (n == 0) {
        conn_close(ep, c);                      /* EOF: peer is done */
    } else if (errno != EAGAIN && errno != EWOULDBLOCK && errno != EINTR) {
        conn_close(ep, c);
    }
}
```

The listener needs only a single `accept` per wake-up. If more clients are queued, the listener is still ready, and the next `epoll_wait` reports it again. That follows directly from level-triggered behavior.

#### Worked code, part 3: setup, with rationale

```c
int lfd = make_listener(9000);
if (lfd < 0) { perror("listener"); return 1; }

int ep = epoll_create1(EPOLL_CLOEXEC);        /* new epoll instance; returns a fd */
if (ep < 0) { perror("epoll_create1"); return 1; }

struct conn *lc = conn_new(lfd, 1);           /* the listener gets a struct too   */
if (lc == NULL || register_conn(ep, EPOLL_CTL_ADD, lc, EPOLLIN) < 0) {
    perror("setup"); return 1;
}
struct epoll_event events[MAX_EVENTS];        /* epoll_wait fills this array      */
```

`EPOLL_CLOEXEC` applies the close-on-exec rule from the fork/exec units to the epoll descriptor itself. Giving the listener its own `struct conn` means **every** `data.ptr` has the same type. The loop never has to guess which kind of pointer it holds.

#### Trace: two clients, step by step

Setup: listener fd 3, epoll fd 4. `L`, `A`, and `B` are the heap structs for the listener and clients A and B.

| Step | Event | `epoll_wait` returns | Interest list after | Conn buffer state |
| --- | --- | --- | --- | --- |
| 0 | startup, ADD listener | (not called yet) | {3:IN→L} | none |
| 1 | nobody has connected | blocks (sleeping, 0% CPU) | {3:IN→L} | none |
| 2 | A connects; kernel marks fd 3 ready | `[{IN, L}]` → `on_accept`: accept gives fd 5, `calloc` A, ADD | {3:IN, 5:IN→A} | A: len 0, off 0 |
| 3 | B connects | `[{IN, L}]` → accept gives fd 6, `calloc` B, ADD | {3:IN, 5:IN, 6:IN→B} | B: len 0, off 0 |
| 4 | A sends `hi\n` (3 bytes) | `[{IN, A}]`; B is idle, so it is absent | unchanged | read 3: len 3. `send` takes 3: off 3, reset to 0/0 |
| 5 | B sends 4096 bytes; its send buffer has room for only 1800 | `[{IN, B}]` | {3:IN, 5:IN, **6:OUT**→B} | len 4096, off 1800 (short write, then `EAGAIN`) |
| 6 | A sends `yo\n` while B is stuck | `[{IN, A}]` only; B is not watched for input | unchanged | A echoes normally. B's `buf` is untouched |
| 7 | B's client drains; fd 6 becomes writable | `[{OUT, B}]` → `flush` sends the other 2296 bytes | {3:IN, 5:IN, **6:IN**} | off 4096 = len, reset to 0/0 |
| 8 | A closes; fd 5 is readable and `read` returns 0 | `[{IN, A}]` → `conn_close` | {3:IN, 6:IN} | A freed, `live` = 2 (listener + B) |

Steps 5 and 6 are the point of per-connection state. B and A progress independently with no thread per client, because their progress is stored in their structs and not on the loop's stack.

---

### Faded Example

Finish the program. Setup (part 3) is already written. The handlers from part 2 are assumed. Fill in `TODO 1` to `TODO 4`.

> [!question]
>
> 
>
```c
int main(void)
{
    /* ... setup from part 3 ... */
    for (;;) {
        int n = epoll_wait(ep, events, MAX_EVENTS, -1);
        if (n < 0) {
            if (errno == EINTR) continue;
            perror("epoll_wait");
            return 1;
        }
        for (int i = 0; i < n; i++) {
            struct conn *c  = events[i].data.ptr;
            uint32_t     ev = events[i].events;

            /* TODO 1: if c is the listener, accept and move on        */
            /* TODO 2: if ev has EPOLLERR, drop the connection         */
            /* TODO 3: EPOLLOUT -> continue sending; else read         */
        }
    }
}

static void conn_close(int ep, struct conn *c)
{
    /* TODO 4: three steps: deregister, close the socket, free struct.
       Which order, and why? */
}
```
>
> Hint for TODO 3: we register exactly one of `EPOLLIN` / `EPOLLOUT` at a time. For TODO 4, ask which later step still needs `c->fd`.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> >             if (c->is_listener) {                     /* TODO 1 */
> >                 on_accept(ep, c);
> >                 continue;
> >             }
> >             if (ev & EPOLLERR) {                      /* TODO 2 */
> >                 conn_close(ep, c);
> >                 continue;
> >             }
> >             if (ev & EPOLLOUT)                        /* TODO 3 */
> >                 flush(ep, c);
> >             else if (ev & (EPOLLIN | EPOLLHUP))
> >                 on_readable(ep, c);
> > ```
> >
> > 
> >
> > ```c
> > static void conn_close(int ep, struct conn *c)        /* TODO 4 */
> > {
> >     epoll_ctl(ep, EPOLL_CTL_DEL, c->fd, NULL);        /* 1: deregister */
> >     close(c->fd);                                     /* 2: close fd   */
> >     conn_destroy(c);                                  /* 3: free last  */
> > }
> > ```
> >
> > **Why this shape:**
> >
> > - **TODO 1.** Listener events mean "a client is waiting", not "bytes to read". Calling `read` on a listening socket would fail. `continue` skips the client logic.
> > - **TODO 2.** `EPOLLERR` (and `EPOLLHUP`) are always delivered even if you did not request them, so you must handle them or you will be handed the same dead descriptor repeatedly.
> > - **TODO 3.** Because we register only one interest at a time, `else if` is enough. `EPOLLHUP` goes to `on_readable`, where `read` returns 0 or an error and the return value decides what to do. The handlers may free `c`, so *nothing in this loop touches `c` after the call*.
> > - **TODO 4.** `DEL` needs a valid fd number, so it comes before `close`. `free` comes last because the first two steps read `c->fd`. Reading a field of freed memory is use-after-free. Every handler path that calls `conn_close` must immediately `return`. The same rule applies if `conn_new` succeeded but a later step failed (see `on_accept`).
> > - **Why freeing inside the loop is safe:** one `epoll_wait` result contains each registered descriptor at most once, so no later `events[j]` in the same batch can point at the struct you just freed.

Assemble it as `echo_epoll.c`: parts 1 and 2, the faded `conn_close`, and `main`, with setup placed before the `for (;;)`.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Why / fix |
| --- | --- | --- |
| Socket left in blocking mode | One slow `read` freezes every client | Readiness says "a call will not block", but only if you *also* set `O_NONBLOCK`. |
| `EPOLLIN` stays registered while `buf` holds unsent bytes | CPU spins at 100%, or unsent data gets overwritten | Level-triggered keeps reporting. Switch interest to match what you can do next. |
| `struct conn` on the stack, or freed while still registered | Undefined behavior on the next event | The kernel stores the pointer you give it. Heap allocate, free only after `DEL`. |
| Using `c` after `conn_close(ep, c)` | Use-after-free | `return`/`continue` immediately. |
| Expecting `epoll_wait` to carry data | Empty `buf`, wrong logic | It returns readiness only. |
| One handler does heavy computation | All clients stall | Still one thread. Event loops need short handlers. |
| Registering a regular file | `epoll_ctl` fails with `EPERM` | Regular files are always "ready", so epoll refuses them. |
| `EINTR` from `epoll_wait` | Loop exits by mistake | Signals can interrupt the wait. Retry, as with `read`. |

**Portability boundary.** `epoll` is **Linux-specific**. The loop *shape* is universal: register interest, wait for readiness, dispatch to per-connection state, perform non-blocking I/O. Only the calls change.

| System | Wait call | Note |
| --- | --- | --- |
| Linux | `epoll_wait` | Interest list lives in the kernel. Cost depends on how many are *ready*. |
| BSD / macOS | `kqueue` / `kevent` | Same idea, different API. |
| Any POSIX | `poll` | You pass the **whole** array every call, and the kernel scans all of it. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem (write from a blank file).** Write `echo_epoll.c`, a single-threaded epoll echo server on port 9000 that meets these requirements:
>
> 1. All sockets are non-blocking. One `struct conn` per client is created with `calloc` and freed exactly once.
> 2. It handles short writes without losing or reordering bytes, and without overwriting unsent data.
> 3. It handles EOF and errors by deregistering, closing, and freeing.
> 4. It keeps a `live` counter and prints it to stderr on each accept and close.
>
> Build with `-Wall -Wextra -fsanitize=address,undefined` and run it. In a second shell, test with 100 simultaneous clients:
>
> 
>
```bash
for i in $(seq 1 100); do
  ( exec 3<>/dev/tcp/127.0.0.1/9000
    echo "client $i'' >&3; sleep 1; read -r line <&3; echo ''$line" ) &
done; wait
```
>
> You should see 100 lines `client 1` to `client 100` (any order). After all clients have exited, the last `live` value printed by the server should be `1` (just the listener), and the sanitizers should report nothing.
>
> > [!check]- Answer & Why  
> > **Self-review checklist (each item maps to a failure from this unit):**
> >
> > - The listener is in the interest list with `EPOLLIN`, and `accept` is called once per wake-up. More queued clients simply trigger another report.
> > - Every `data.ptr` is a heap `struct conn`, never `&local`.
> > - `on_readable` runs only when the buffer is empty. A short `send` triggers `EPOLL_CTL_MOD` to `EPOLLOUT`, and finishing triggers `MOD` back to `EPOLLIN`.
> > - `send` uses `MSG_NOSIGNAL`, and `EINTR` is retried.
> > - `read` returning `0` leads to `conn_close`. `conn_close` is `DEL`, then `close`, then free, and the caller never touches `c` afterward.
> > - Every error path in `on_accept` unwinds in reverse order of acquisition (close fd, free struct).
> >
> > **Why the test is shaped this way.** The `sleep 1` keeps all 100 sockets open at the same moment, so the server really is serving 100 concurrent connections from one thread. The `live` counter returning to `1` is evidence that the number of `conn_new` calls matches the number of `conn_destroy` calls.

> [!question]  
> **Transfer.** A teammate rewrites `struct conn` to hold `char *buf` and grows it with `realloc` when a client sends large bursts. Separately, someone proposes storing all connections in one array `struct conn *pool = malloc(...)` and, when it fills, `realloc`-ing the whole array while registering `&pool[i]` as `data.ptr`.  
> (a) Is growing the per-client `buf` with `realloc` safe with epoll? (b) Is the realloc-the-pool plan safe? Why or why not?
>
> > [!check]- Answer & Why  
> > (a) **Safe.** The kernel holds a pointer to the `struct conn`, not to `buf`. `realloc` of `c->buf` moves only the buffer and updates `c->buf` itself, so the registered `data.ptr` is still valid. Handle `realloc` failure with a temporary variable, so a failure does not lose the old pointer (the leak pattern from the ownership unit).
> >
> > (b) **Unsafe.** `realloc` may move the whole array, and every `&pool[i]` the kernel stored becomes a dangling pointer. The next event hands back a stale address. This is the same "realloc and pointer invalidation" hazard from the heap unit, now hidden inside the kernel. Fixes: allocate each `struct conn` separately (as this unit does), or register a stable index or fd in `data` (for example `data.u32`) and look the struct up in the array each time.

---

### Retention Anchors

**Decision triggers**

- Many sockets, one thread, none allowed to stall the others → non-blocking sockets plus an epoll loop.
- Handler needs to remember anything between events → it belongs in the connection's `struct`, not a local variable.
- A `send` came up short → keep the leftover in the struct and switch interest to `EPOLLOUT`.

**Invariants to check every time**

- `epoll_wait` gives **readiness**, never data.
- Every pointer in `data.ptr` outlives its registration: heap-allocated, freed only after `EPOLL_CTL_DEL`.
- Interest matches the buffer: empty buffer means `EPOLLIN`, pending bytes mean `EPOLLOUT`.
- Each `struct conn` has exactly one creator (`conn_new`) and one destroyer (`conn_destroy`), reached through `conn_close`.
- After `conn_close(ep, c)`, `c` is dead. Return immediately.

**Error traps**

- Stack-allocated connection struct whose address is registered.
- Using `c->fd` after `free(c)`, or calling `close` before `DEL`.
- Leaving `EPOLLIN` registered while unsent bytes sit in the buffer.
- Forgetting `O_NONBLOCK` on the accepted socket (it is not inherited from the listener in a way you can rely on).
- Ignoring `EINTR` from `epoll_wait`.

**Next unit preview.** *Edge-Triggered Mode, Connection Cleanup, and Event-Loop Audit* revisits this server. It changes when the kernel reports a descriptor, examines teardown more carefully, and audits the running server for leaks.
