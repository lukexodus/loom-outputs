## Write a Reactor with Per-Connection State

### Advance Organizer

**Goal.** Write, from a blank file, a single-threaded server that stays correct when bytes arrive in arbitrary pieces, and whose memory stays bounded when a client stops reading.

**Refreshers.**

- *ch05.it06, Backpressure End to End:* when a downstream stage is full, each upstream stage must stop accepting work, or the stage that keeps accepting will grow without limit.
- *ch06.it03, Non-Blocking Sockets and epoll Readiness:* a non-blocking call returns `EAGAIN` instead of waiting, and `epoll` tells you which registered descriptors are worth trying now.

**When this procedure applies.** Use it when one thread serves many TCP connections, the work per message is short, and clients may be slow.

**The failures you are fixing** (illustrative symptoms):

- A parser logs `bad message length`, but only under load.
- Large replies arrive cut short, with no error on the server.
- Server memory climbs after a phone client goes to sleep, until the process is OOM-killed.

**Terms used here.**

| Term | Plain meaning |
| --- | --- |
| **Reactor** | A program built around an event loop: wait for readiness, run a short handler, repeat |
| **Length-prefixed framing** | Each message is sent as "how many bytes follow", then those bytes. One such unit is a **frame** |
| **Per-connection state machine** | A record of how far one connection has got, plus rules for what may happen next |
| **Bounded output buffer** | A fixed-size holding area for reply bytes the kernel has not yet accepted |

### Entry Prediction

> [!question] Where does the naive handler break?  
> The client calls `send` twice, with 9 bytes each time. The server's socket is non-blocking, and this runs when `epoll` reports it readable:
>
> 
>
```c
char buf[4096], reply[65536];
ssize_t n = recv(fd, buf, sizeof buf, 0);
handle_one_message(buf, n);          // line A
size_t len = build_reply(reply);     // len is 65536
send(fd, reply, len, 0);             // line B
```
>
> 1. What values can `n` have if it is positive?
> 2. What can line B return, and what happens to the rest of the reply?
> 3. You "fix" line B by appending leftovers to a growable queue. A client sends 1,000 requests per second and never reads. Roughly how much is queued after 60 seconds?

> [!check]- Answer & Why
>
> 1. **Anything from 1 to 18.** TCP carries a stream of bytes and keeps no record of where each `send` ended. You may get half of the first message, or both glued together.
> 2. **Any count from 1 to 65536, or -1** (for example with `EAGAIN`). The kernel copies only what fits in its send buffer. The rest stays your responsibility, and this code forgets it.
> 3. About $1000 \times 65536 \times 60 \approx 3.9$ GB, less the little that kernel buffers absorb. The queue has turned a slow client into your memory problem.

### Conceptual Why + Worked Example

#### Idea 1: framing restores message boundaries

The wire format is a 4-byte length in big-endian order (most significant byte first), followed by the body. Two messages, `HELLO` and `WORLD`, occupy 18 bytes:

```text
00 00 00 05  H E L L O  00 00 00 05  W O R L D
```

The server keeps whatever it has received in `in[]`, and acts only on complete frames. Suppose the 18 bytes arrive as 3, then 9, then 6:

| `recv` returns | Bytes held | What the parser can do | Held afterwards |
| --- | --- | --- | --- |
| 3 | 3 | Length incomplete: wait | 3 |
| 9 | 12 | First frame (9 bytes) is complete: handle it. 3 bytes of the next length remain | 3 |
| 6 | 9 | Second frame is complete: handle it | 0 |

The key move is that **leftover bytes survive until the next event**. A local `buf` inside the handler cannot do that, so the buffer must live in a struct owned by the connection.

#### Idea 2: two bounded buffers carry backpressure

```mermaid
flowchart LR
    C["Client sends"] --> SR["Server kernel receive buffer"]
    SR -->|"recv only while in has room"| IN["in: 4100 bytes"]
    IN -->|"move a frame only if reply fits"| OUT["out: 16384 bytes"]
    OUT -->|"send until EAGAIN"| SS["Server kernel send buffer"]
    SS --> CR["Client kernel receive buffer"]
    CR --> R["Client reads"]
```

If the client stops reading, the stages fill from right to left: its receive buffer, your send buffer, `out`, `in`, your receive buffer. TCP flow control then stalls the client's `send`. Every stage is bounded, so there is no weak link.

#### Idea 3: the state lives in the counters

This server needs no separate `state` variable. The buffer counts already say where each connection is, so a second variable could only disagree with them.

```mermaid
stateDiagram-v2
    [*] --> NeedLength
    NeedLength --> NeedBody: 4th length byte arrives
    NeedBody --> FrameReady: last body byte arrives
    NeedBody --> Closed: length over MAX_BODY
    FrameReady --> NeedLength: reply fits, frame consumed
    FrameReady --> Blocked: reply does not fit
    Blocked --> FrameReady: send frees room
```

#### Worked example, part 1: the data and the parser

The service echoes each frame back. The code below, continued through part 4, is one file, `reactor.c`.

```c
#define _GNU_SOURCE                 /* for accept4 */
#include <arpa/inet.h>
#include <errno.h>
#include <netinet/in.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define HDR       4
#define MAX_BODY  4096
#define IN_CAP    (HDR + MAX_BODY)  /* the largest legal frame must fit */
#define OUT_CAP   16384
#define MAX_CONNS 10000

/* If one reply cannot fit in an EMPTY out buffer, it waits forever. */
_Static_assert(OUT_CAP >= HDR + MAX_BODY, "largest reply must fit");

struct conn {
    int fd;
    unsigned char in[IN_CAP];       /* received, not yet handled */
    size_t in_len;
    unsigned char out[OUT_CAP];     /* replies the kernel has not taken */
    size_t out_len;
    uint32_t interest;              /* what epoll is watching now */
};

static int live;

static int process_frames(struct conn *c) {
    size_t used = 0;
    while (c->in_len - used >= HDR) {
        uint32_t n;
        memcpy(&n, c->in + used, HDR);   /* avoids a misaligned read */
        n = ntohl(n);                    /* wire order -> host order */
        if (n > MAX_BODY) return -1;     /* reject BEFORE waiting for body */
        size_t frame = HDR + n;
        if (c->in_len - used < frame) break;       /* body incomplete */
        if (OUT_CAP - c->out_len < frame) break;   /* no room: backpressure */
        memcpy(c->out + c->out_len, c->in + used, frame);
        c->out_len += frame;
        used += frame;
    }
    memmove(c->in, c->in + used, c->in_len - used);  /* keep the leftovers */
    c->in_len -= used;
    return 0;
}
```

The room check comes **before** consuming the frame. A frame you cannot answer yet stays in `in`, where it counts against the input limit.

#### Part 2: partial writes

This is the partial-transfer rule from ch02.it06, applied to a buffer that must outlive the handler.

```c
static int flush_out(struct conn *c) {
    size_t sent = 0;
    while (sent < c->out_len) {
        /* MSG_NOSIGNAL: a closed peer gives an error, not a fatal SIGPIPE */
        ssize_t k = send(c->fd, c->out + sent, c->out_len - sent, MSG_NOSIGNAL);
        if (k > 0) { sent += (size_t)k; continue; }
        if (k < 0 && errno == EINTR) continue;
        if (k < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)) break;
        return -1;
    }
    memmove(c->out, c->out + sent, c->out_len - sent);  /* keep unsent tail */
    c->out_len -= sent;
    return 0;
}
```

A successful `send` means only that your kernel took a copy. It does not show that the client received or processed those bytes.

#### Part 3: the pump and the interest set

```c
static int pump(struct conn *c) {
    for (;;) {
        if (flush_out(c) < 0) return -1;          /* 1. make room first */
        size_t before = c->in_len;
        if (process_frames(c) < 0) return -1;     /* 2. use the room */
        if (c->in_len == before) return 0;        /* nothing consumed */
    }
}

static uint32_t wanted(const struct conn *c) {
    uint32_t ev = 0;
    if (c->in_len < IN_CAP) ev |= EPOLLIN;    /* only if we can store bytes */
    if (c->out_len > 0)     ev |= EPOLLOUT;   /* only if we have bytes to send */
    return ev;
}
```

Two points are easy to get wrong:

- **Why loop?** Sending frees room, which may unblock frames already in `in`. `epoll` cannot announce those, because they have left the kernel.
- **Why change interest?** By default `epoll` is *level-triggered*: it keeps reporting a condition while it remains true. Watching for input you will not read, or for writability with nothing to write, spins the CPU.

#### Part 4: the event handler and the loop

```c
static void drop(struct conn *c) { close(c->fd); free(c); live--; }

static void on_event(int ep, struct conn *c, uint32_t ev) {
    if (ev & (EPOLLERR | EPOLLHUP)) { drop(c); return; }

    /* One recv per event, so one busy client cannot hog the loop.
       The room test matters: recv with length 0 returns 0, like EOF. */
    if ((ev & EPOLLIN) && c->in_len < IN_CAP) {
        ssize_t k = recv(c->fd, c->in + c->in_len, IN_CAP - c->in_len, 0);
        if (k > 0) c->in_len += (size_t)k;
        else if (k == 0 || (errno != EAGAIN && errno != EWOULDBLOCK
                            && errno != EINTR)) { drop(c); return; }
    }
    if (pump(c) < 0) { drop(c); return; }

    uint32_t w = wanted(c);
    if (w != c->interest) {
        struct epoll_event e = { .events = w, .data.ptr = c };
        if (epoll_ctl(ep, EPOLL_CTL_MOD, c->fd, &e) < 0) { drop(c); return; }
        c->interest = w;
    }
}

static void accept_one(int ep, int ls) {
    int fd = accept4(ls, NULL, NULL, SOCK_NONBLOCK);
    if (fd < 0) return;
    /* Bounded memory per connection needs a bounded connection count. */
    struct conn *c = live < MAX_CONNS ? calloc(1, sizeof *c) : NULL;
    if (!c) { close(fd); return; }
    c->fd = fd;
    c->interest = EPOLLIN;
    struct epoll_event e = { .events = EPOLLIN, .data.ptr = c };
    if (epoll_ctl(ep, EPOLL_CTL_ADD, fd, &e) < 0) { close(fd); free(c); return; }
    live++;
}

int main(void) {
    int ls = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, 0);
    int one = 1;
    setsockopt(ls, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(9000),
                             .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    if (bind(ls, (struct sockaddr *)&a, sizeof a) < 0 || listen(ls, 128) < 0) {
        perror("bind/listen"); return 1;
    }
    int ep = epoll_create1(0);
    struct epoll_event e = { .events = EPOLLIN, .data.ptr = NULL };  /* listener */
    if (ep < 0 || epoll_ctl(ep, EPOLL_CTL_ADD, ls, &e) < 0) {
        perror("epoll"); return 1;
    }
    for (;;) {
        struct epoll_event evs[64];
        int n = epoll_wait(ep, evs, 64, -1);
        if (n < 0) { if (errno == EINTR) continue; perror("epoll_wait"); return 1; }
        for (int i = 0; i < n; i++) {
            if (!evs[i].data.ptr) accept_one(ep, ls);
            else on_event(ep, evs[i].data.ptr, evs[i].events);
        }
    }
}
```

#### Stepping through a client that stops reading

The client keeps sending frames with 1,000-byte bodies (1,004 bytes each) and reads nothing.

| Stage | `in_len` | `out_len` | Watching |
| --- | --- | --- | --- |
| Kernel still accepts replies | small | 0 after each event | IN |
| `send` first hits `EAGAIN` | small | above 0 | IN and OUT |
| `out` cannot take another frame | growing | 15,381 to 16,384 | IN and OUT |
| `in` fills | 4,100 | 15,381 to 16,384 | **OUT only** |
| Kernel buffers toward the client fill | 4,100 | unchanged | OUT only, no events |

On x86-64 with GCC, `sizeof(struct conn)` is **20,512 bytes**. That is the user-space ceiling per connection, however long the client stalls. At 10,000 connections:

$$
10{,}000 \times 20{,}512 = 205{,}120{,}000 \text{ bytes} \approx 196 \text{ MiB}
$$

Kernel socket buffers are extra memory, limited by kernel settings.

#### Verify it yourself

Compile with `gcc -std=c11 -O2 -Wall -Wextra -o reactor reactor.c`, run it, then run this stalled client:

```python
import socket, struct
s = socket.create_connection(("127.0.0.1", 9000))
frame = struct.pack(">I", 1000) + b"a" * 1000
s.settimeout(2)
try:
    while True:
        s.sendall(frame)
except TimeoutError:          # Python 3.10+
    print("send stalled: backpressure reached the client")
    input("inspect the server, then press Enter")
```

In one Linux loopback test of this server, the client's sends stopped after about 8.6 MB, held mostly in kernel buffers, and the stalled server used no measurable CPU over one second. Your byte count will differ.

### Faded Example

> [!question] Complete the DOUBLE service  
> New protocol: a **2-byte** big-endian length, with a body of at most 1,000 bytes. The reply is one frame whose body is the request body **twice**. `HDR` is 2, `MAX_BODY` is 1000, `IN_CAP` is `HDR + MAX_BODY`, and `OUT_CAP` is 8192.
>
> Type out A to E, then write F without looking back.
>
> 
>
```c
static int process_frames(struct conn *c) {
    size_t used = 0;
    while (c->in_len - used >= HDR) {
        const unsigned char *p = c->in + used;
        size_t n = ((size_t)p[0] << 8) | p[1];
        /* A: reject an illegal length */
        /* B: stop if the body is incomplete */
        size_t reply = /* C */;
        /* D: stop if there is no room */
        unsigned char *q = c->out + c->out_len;
        q[0] = (unsigned char)((2 * n) >> 8);
        q[1] = (unsigned char)(2 * n);
        memcpy(q + HDR, p + HDR, n);
        memcpy(q + HDR + n, p + HDR, n);
        c->out_len += reply;
        used += HDR + n;
    }
    /* E: keep the leftovers */
    return 0;
}

static int flush_out(struct conn *c) {
    /* F: the whole body */
}
```
>
> **G:** How many buffer bytes can one stalled connection hold?

> [!check]- Answer & Why
>
> 
>
```c
/* A */ if (n > MAX_BODY) return -1;
/* B */ if (c->in_len - used < HDR + n) break;
/* C */ size_t reply = HDR + 2 * n;
/* D */ if (OUT_CAP - c->out_len < reply) break;
/* E */ memmove(c->in, c->in + used, c->in_len - used);
        c->in_len -= used;
```
>
> - **A** stops a peer from announcing a frame that `in` can never hold, which would stall that connection for good.
> - **B** and **D** use *different sizes*. B asks about the request (`HDR + n`), and D asks about the reply (`HDR + 2n`). Using the request size in D can write past the end of `out`.
> - **E** uses `memmove` because source and destination can overlap.
> - **F** matches part 2 of the worked example. Check that you advance by the returned count, stop on `EAGAIN`, retry on `EINTR`, and keep the unsent tail.
> - **G:** $1002 + 8192 = 9194$ bytes, plus the struct's small bookkeeping fields.
>
> The build-time check must change too: `OUT_CAP >= HDR + 2 * MAX_BODY`.

### Boundary Conditions & Failure Modes

| What goes wrong | What you see | Fix |
| --- | --- | --- |
| Largest reply exceeds `OUT_CAP` | One connection stalls forever | Stream the reply in pieces (see Exit Check) |
| `EPOLLIN` left on while `in` is full | 100% CPU with no progress | Remove it from the interest set |
| `EPOLLOUT` left on while `out` is empty | 100% CPU on idle connections | Remove it from the interest set |
| Frames not rechecked after `send` frees room | A queued request never gets a reply | Run the parser again after flushing |
| Client stalls and never closes | Connection slots run out | Add a no-progress deadline, then close |
| Client half-closes (stops sending, still reads) | This code discards queued replies | Record EOF, drain `out` and `in`, then close |
| Handler does long computation | Every connection waits (head-of-line blocking) | Hand CPU-bound work to a bounded worker pool |

**Edge-triggered mode changes the rules.** With `EPOLLET`, `epoll` reports changes and not standing conditions. "One `recv` per event" can then strand unread bytes. Stay level-triggered unless you redesign the handler for it.

**Cost of `memmove`.** Shifting leftovers is simple but copies bytes repeatedly. If a profile shows it is hot, use circular buffers.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: replies larger than the buffer  
> Write this from the worked example's skeleton without copying its logic.
>
> **Request:** 8 bytes, made of a 4-byte length (always 4) and a 4-byte number `k`, from 1 to 1,048,576. **Reply:** a 4-byte length `k`, then `k` bytes of `'x'`.
>
> `IN_CAP` is 4096 and `OUT_CAP` is 16384. Clients may send many requests without waiting for replies. One event must generate at most `OUT_CAP` bytes of reply.
>
> 1. A naive server builds every reply on arrival. A client sends 512 requests for 1 MiB each and reads nothing. How much is queued?
> 2. Add any state you need, then write `process_frames`, `pump` and `wanted`.
> 3. Why would the worked example's `wanted` be wrong for your design?

> [!check]- Answer & Why  
> **1.** About 512 MiB, caused by only 4 KiB of input ($512 \times 8$ bytes). A limit on input alone does not limit output.
>
> **2.** Add `size_t remaining;` to `struct conn`: the body bytes still owed for the current reply. Define `REQ` as 8 and `MAX_REPLY` as `1u << 20`. Keep `HDR` as 4.
>
> 
>
```c
static int process_frames(struct conn *c) {
    size_t used = 0;
    for (;;) {
        if (c->remaining > 0) {              /* finish this reply first */
            size_t room = OUT_CAP - c->out_len;
            size_t k = c->remaining < room ? c->remaining : room;
            memset(c->out + c->out_len, 'x', k);
            c->out_len += k;
            c->remaining -= k;
            if (c->remaining > 0) break;     /* out is full */
        }
        if (c->in_len - used < REQ) break;
        if (OUT_CAP - c->out_len < HDR) break;
        uint32_t len, want;
        memcpy(&len, c->in + used, 4);
        memcpy(&want, c->in + used + 4, 4);
        if (ntohl(len) != 4) return -1;
        uint32_t size = ntohl(want);
        if (size == 0 || size > MAX_REPLY) return -1;
        memcpy(c->out + c->out_len, &want, HDR);  /* already wire order */
        c->out_len += HDR;
        c->remaining = size;
        used += REQ;
    }
    memmove(c->in, c->in + used, c->in_len - used);
    c->in_len -= used;
    return 0;
}

static int pump(struct conn *c) {            /* one round, no loop */
    if (flush_out(c) < 0) return -1;
    if (process_frames(c) < 0) return -1;
    return flush_out(c);
}

static uint32_t wanted(const struct conn *c) {
    uint32_t ev = 0;
    if (c->in_len < IN_CAP) ev |= EPOLLIN;
    if (c->out_len > 0 || c->remaining > 0 || c->in_len >= REQ)
        ev |= EPOLLOUT;                      /* any unfinished work */
    return ev;
}
```
>
> **3.** The last flush can empty `out` while `remaining` is above 0 or whole requests still sit in `in`. Testing only `out_len` would leave `EPOLLOUT` off. No input event is guaranteed to arrive, and if `in` is full nothing is watched at all, so the connection stalls forever.
>
> One round per event keeps a fast reader from monopolizing the loop. Level-triggered `EPOLLOUT` brings you back while the socket can accept more. Memory stays at the two fixed buffers plus a few counters.

> [!question] Problem 2 (transfer): a price feed  
> A server pushes price updates to 500 subscribers at 200 kB/s each. Subscribers send nothing after connecting. One stops reading.
>
> 1. Does removing `EPOLLIN` for that subscriber help?
> 2. With an unbounded queue, how much accumulates in one hour?
> 3. With a 1 MiB cap, about how long until that queue fills once the kernel stops accepting? What is the worst case for all 500 queues?
> 4. What may you do when it is full, and what must you never do?

> [!check]- Answer & Why
>
> 1. **No.** The data comes from the feed, not from the subscriber's input. Pausing the feed would hold back the other 499.
> 2. $200{,}000 \times 3600 = 720$ MB.
> 3. $1{,}048{,}576 / 200{,}000 \approx 5.2$ s. All queues together are capped at 500 MiB.
> 4. Choose a drop policy that suits the data: discard whole unsent updates, keep only the newest price per symbol, or disconnect the subscriber. **Never discard the unsent tail of a partly sent frame.** The receiver would read the next frame's bytes as the rest of the old body, and framing would be lost.
>
> The lesson to carry over: pausing input works when input *causes* output (ch05.it06). When something else produces the output, the bound needs an explicit policy.

### Retention Anchors

**Decision triggers**

- "One `recv` equals one message" in any code: add framing.
- A `send` result that is ignored or only checked for -1: add a saved unsent tail.
- A queue that grows per connection: name its cap and its full-queue action.
- Replies much larger than requests: bound the output and track what is still owed.

**Invariants**

- Every byte is in exactly one known place: handled, held in `in`, or held in `out`.
- The largest frame fits an empty buffer, or is streamed in pieces.
- Watch for input only when you can store it.
- Unfinished work always has an event that will resume it.
- Per-connection cap × connection cap = the user-space memory ceiling for connections.

**Error traps**

- TCP does **not** preserve message boundaries.
- A non-blocking write does **not** send everything or nothing.
- A successful `send` does **not** mean the peer processed anything.
- A local buffer does **not** remember partial input between events.
