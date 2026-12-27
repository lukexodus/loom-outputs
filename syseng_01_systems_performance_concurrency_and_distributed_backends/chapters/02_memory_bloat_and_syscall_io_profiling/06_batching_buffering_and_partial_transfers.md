## Batching, Buffering and Partial Transfers

### Advance Organizer

**Goal.** By the end you can write two loops from a blank file, one that reads exactly `n` bytes and one that writes exactly `n` bytes. You can also predict how batching changes syscall count and latency before you change any code.

**Prerequisite refreshers**

- **C basics:** you can manage a pointer into a byte array, so `p + done` means "the first byte not yet handled".
- **Syscall tracing (previous unit):** `strace` shows each request your process makes to the kernel, with its arguments and return value.

**When this applies.** Use it whenever bytes move through a file descriptor (socket, pipe or file) and the *number of bytes* matters.

| Term | Plain meaning |
| --- | --- |
| **User space** | Memory and code belonging to your program, as opposed to the kernel's |
| **Partial (short) transfer** | `read` or `write` succeeds but moves fewer bytes than you asked for |
| **User-space buffer** | An array in your program where bytes collect before or after a syscall |
| **Batched write** | One syscall that carries many small records |
| **Flush** | Send whatever the buffer currently holds |

> [!question] Entry Prediction  
> A client calls `send()` with a 4-byte header, then `send()` with a 100-byte body. The server, on a blocking TCP socket, calls `recv(fd, buf, 4096, 0)` once. What can that one call return: exactly 4, exactly 104, or something else?

> [!check]- Answer & Why  
> **Any value from 1 to 104** (ignoring errors). TCP carries a **byte stream**: an ordered run of bytes with no record of where each `send()` began or ended. A blocking `recv` returns as soon as *at least one* byte is available, and it may take everything that has arrived, up to 4096.
>
> On your own machine you will often see 4 or 104, which is why the bug survives testing.

### Conceptual Why + Worked Example: Reading

#### The failing trace

A server assumes one `recv` equals one message. `strace` shows `recv()` under the name `recvfrom` on many Linux systems. This trace is illustrative:

```text
recvfrom(5, "\0\0\0", 4096, 0, NULL, NULL)          = 3
# server decodes a 4-byte length from 3 real bytes + 1 leftover byte
recvfrom(5, "d{\"op\":\"put\""..., 4096, 0, ...)    = 41
# server treats this as a new message; its first byte belongs to the old header
```

Nothing was lost or reordered. The *program's idea of the boundaries* was wrong.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 240" role="img" font-family="sans-serif" font-size="13">  
<title>Send boundaries are not receive boundaries (svg_diagram)</title>  
<rect width="600" height="240" fill="`#ffffff`" />  
<text x="40" y="22" fill="`#111111`">Sender: 2 send() calls (not to scale)</text>  
<rect x="40" y="32" width="80" height="34" fill="`#cfe3ff`" stroke="`#1f4e99`" />  
<rect x="120" y="32" width="440" height="34" fill="`#ffe2b8`" stroke="`#99560f`" />  
<text x="48" y="54" fill="`#111111`">header 4</text>  
<text x="305" y="54" fill="`#111111`">body 100</text>  
<text x="40" y="100" fill="`#111111`">In transit: one stream of 104 bytes, no boundaries</text>  
<rect x="40" y="110" width="520" height="34" fill="`#e8e8e8`" stroke="`#555555`" />  
<text x="40" y="178" fill="`#111111`">Receiver: 3 recv() calls, one possible outcome</text>  
<rect x="40" y="188" width="60" height="34" fill="`#d9f2d9`" stroke="`#256b25`" />  
<rect x="100" y="188" width="196" height="34" fill="`#d9f2d9`" stroke="`#256b25`" />  
<rect x="296" y="188" width="264" height="34" fill="`#d9f2d9`" stroke="`#256b25`" />  
<text x="62" y="210" fill="`#111111`">3</text>  
<text x="190" y="210" fill="`#111111`">41</text>  
<text x="420" y="210" fill="`#111111`">60</text>  
<line x1="120" y1="28" x2="120" y2="228" stroke="`#c00000`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="126" y="84" fill="`#c00000`">true header/body boundary</text>  
</svg>

#### Why a loop fixes it

Your program must carry the boundaries itself. Here each message starts with a **length prefix**, a fixed-size number saying how many body bytes follow. You then need a function that keeps reading until it has exactly the count you want.

Each `read` has a few possible outcomes, and every one needs an answer:

| Return | Meaning | Action |
| --- | --- | --- |
| `r > 0` | Got `r` bytes, maybe fewer than asked | Advance and continue |
| `r == 0` | **EOF** (end of file): the peer finished sending | Stop; was it between messages or mid-message? |
| `-1`, `errno == EINTR` | A signal interrupted the call before any data moved | Retry |
| `-1`, other | Error | Report it |

```mermaid
flowchart TD
    A{"done < n ?"} -->|no| S["return 1: got all n bytes"]
    A -->|yes| R["r = read(fd, p + done, n - done)"]
    R -->|"r > 0"| P["done += r"]
    P --> A
    R -->|"-1 with EINTR"| A
    R -->|"r = 0 and done = 0"| E["return 0: clean close"]
    R -->|"r = 0 and done > 0"| T["return -1: truncated"]
    R -->|"other -1"| F["return -1: error"]
```

#### Worked code: `read_exact`

```c
#include <errno.h>
#include <unistd.h>

/* 1 = got all n bytes
   0 = EOF before the first byte
  -1 = error, or EOF part-way through */
int read_exact(int fd, void *buf, size_t n) {
    char *p = buf;            /* char* so that p + done counts bytes */
    size_t done = 0;          /* invariant: p[0..done) is filled */
    while (done < n) {
        /* ask only for what is missing, so the next message stays unread */
        ssize_t r = read(fd, p + done, n - done);   /* ssize_t can hold -1 */
        if (r > 0) { done += (size_t)r; continue; }
        if (r == 0) {
            if (done == 0) return 0;
            errno = EPROTO;   /* our choice of code for "cut off" */
            return -1;
        }
        if (errno == EINTR) continue;
        return -1;
    }
    return 1;
}
```

**Test it:** temporarily replace `n - done` with `1`. Every transfer is now as short as possible, and a correct loop still produces the same result.

### Conceptual Why + Worked Example: Writing

#### The failing trace

`write` can also move less than you asked. This server uses a **non-blocking** socket, one where a call returns immediately instead of waiting for room:

```text
write(7, "HTTP/1.1 200 OK\r\n"..., 1048576) = 219264
write(7, "HTTP/1.1 200 OK\r\n"..., 512)     = 512     # next response
```

The code ignored the first return value. The client is still waiting for 829,312 body bytes, so it reads the *next response* as part of this body.

The cause is that the kernel holds a limited **send buffer** for each socket. `write` copies bytes into it, and it may have room for only some of them. On a *blocking* socket Linux usually waits and takes everything, but a signal or send timeout after partial progress can still produce a short count. "It usually works" is not a guarantee.

#### Worked code: `write_all`

```c
/* For blocking fds. 0 = kernel accepted all n bytes, -1 = error */
int write_all(int fd, const void *buf, size_t n) {
    const char *p = buf;
    size_t done = 0;          /* invariant: p[0..done) was accepted */
    while (done < n) {
        ssize_t w = write(fd, p + done, n - done);  /* resume, never restart */
        if (w > 0) { done += (size_t)w; continue; }
        if (w == -1 && errno == EINTR) continue;
        if (w == 0) errno = EIO;   /* no progress: do not spin forever */
        return -1;
    }
    return 0;
}
```

If it returns `-1`, you don't know from the return value how much was sent. For a framed connection, **close it**. Resending from the start would duplicate bytes inside the stream.

### Conceptual Why + Worked Example: Batching

#### The slow trace

A service sends 10,000 records of 100 bytes each, one `write` per record:

```text
write(7, "{\"id\":1,..."..., 100) = 100
write(7, "{\"id\":2,..."..., 100) = 100
... 9,998 more
```

Each call pays the user-to-kernel transition and the kernel's per-call work, however few bytes it carries. A simple model is:

$$
T \approx N_{\text{calls}} \times c_{\text{call}} + B \times c_{\text{byte}}
$$

Here $B$ is total bytes. Batching shrinks $N_{\text{calls}}$ and leaves $B$ unchanged.

#### Step 1: derive the ceiling first

Assume, for illustration, $c_{\text{call}} = 2\,\mu s$ and a measured wall time of 50 ms for the whole job. Per-call overhead is $10{,}000 \times 2\,\mu s = 20$ ms, a fraction $f = 0.4$.

Even if that overhead vanished, Amdahl's limit is $1/(1-f) = 1/0.6 \approx 1.67\times$. Know this *before* writing code.

#### Step 2: predict the call count

With a 64 KiB (65,536-byte) buffer that flushes when the next record will not fit:

- Records per flush: $\lfloor 65536 / 100 \rfloor = 655$
- Flushes: $\lceil 10000 / 655 \rceil = 16$
- New per-call overhead: $16 \times 2\,\mu s = 32\,\mu s$
- New wall time: about $30 + 0.032 = 30.03$ ms, or $1.66\times$ faster

Calls fell 625×, but the job got only 1.66× faster. This assumes a 64 KiB write has the same fixed cost as a small one, with byte costs already in the unchanged 30 ms. Confirm with a before-and-after measurement.

On the latency ladder, saving 20 ms matters. Saving two calls (about 4 µs) on a request that waits 500 µs on the network does not.

#### Step 3: build the buffer

```c
#include <string.h>

struct wbuf { int fd; size_t len; char data[65536]; };  /* malloc it; set len = 0 */

int wbuf_flush(struct wbuf *b) {
    if (write_all(b->fd, b->data, b->len) == -1) return -1;  /* then close */
    b->len = 0;
    return 0;
}

int wbuf_append(struct wbuf *b, const void *rec, size_t n) {
    /* 1. make room; flushing first preserves byte order */
    if (n > sizeof b->data - b->len && wbuf_flush(b) == -1) return -1;
    /* 2. too big for any buffer: send directly */
    if (n > sizeof b->data) return write_all(b->fd, rec, n);
    /* 3. otherwise just copy: no syscall */
    memcpy(b->data + b->len, rec, n);
    b->len += n;
    return 0;
}
```

You must call `wbuf_flush` at the end of a response. Forget it and the last records never leave, while the client waits.

#### Step 4: predict the added wait

A buffered record sits still until a flush. If records arrive evenly at rate $\lambda$ and a batch holds $k$, the first record waits $(k-1)/\lambda$ for the last one.

| Arrival rate | Wait for first of 655 records |
| --- | --- |
| 1,000,000 per second | about 0.65 ms |
| 1,000 per second | about 654 ms |

So flush on **whichever comes first**: buffer full, end of response, or oldest record reaching a deadline.

A deadline checked only inside `wbuf_append` never fires on a quiet stream. The waiting loop needs a timeout, for example through `poll()`, a call that waits until a descriptor is ready or time runs out.

### Faded Example

Complete a frame reader. The sender writes a 4-byte length in **network byte order** (most significant byte first), and `ntohl` converts it to your machine's order. `body` has room for `MAX_FRAME` bytes.

> [!question] Fill blanks A to D, then predict the trace
>
> 
>
```c
#include <arpa/inet.h>
#include <stdint.h>
#define MAX_FRAME (1u << 20)

/* 1 = one whole frame, 0 = peer closed between frames, -1 = error */
int read_frame(int fd, char *body, uint32_t *len_out) {
    uint32_t net_len;
    int rc = read_exact(fd, ____ /* A */, ____ /* B */);
    if (rc != 1) return rc;
    uint32_t len = ntohl(net_len);
    if (____ /* C */) return -1;
    rc = read_exact(fd, body, len);
    if (rc != 1) return ____ /* D */;
    *len_out = len;
    return 1;
}
```
>
> The body is 100 bytes. The kernel first has 3 bytes, then 41 more arrive, then 60 more. What `read` calls appear (requested size and return value)?

> [!check]- Answer & Why
>
> - **A:** `&net_len`, because the bytes must land in that variable.
> - **B:** `sizeof net_len`, so exactly the header is consumed.
> - **C:** `len > MAX_FRAME`. The length comes from the peer, so without this check it can overflow `body`.
> - **D:** `-1`. Here `read_exact` may return `0` (EOF before the first *body* byte), but the *frame* is already half read, so this is truncation and not a clean close.
>
> Calls, assuming each is made after the stated bytes are available:
>
| Requested | Returned | Why |
| --- | --- | --- |
| 4 | 3 | Only 3 had arrived |
| 1 | 1 | Ask only for the missing header byte |
| 100 | 40 | 40 of the 41 new bytes remain after the header |
| 60 | 60 | The rest of the body |
>
> That is four syscalls for one frame. It is correct, and a user-space *read* buffer could reduce the count.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Non-blocking fd | `-1` with `EAGAIN` or `EWOULDBLOCK` means "not now"; the loops above treat it as failure and lose `done` | Save `done` per connection and resume when `poll()` says ready. Do not spin, which burns CPU |
| Peer has closed | Writing can raise `SIGPIPE`, a signal that kills the process by default | Ignore it and handle `EPIPE`, or use `send` with `MSG_NOSIGNAL` |
| Silent or slow peer | `read_exact` can wait indefinitely | Set an overall deadline. A per-call timeout restarts each time one byte trickles in |
| Two threads write one fd | Their partial writes can interleave and corrupt frames | Give each connection one writer |
| Many connections | 10,000 × 64 KiB is 625 MiB of buffers | Size buffers deliberately, or borrow from a fixed-capacity pool |
| Header and body as separate small TCP sends | TCP may hold back the second until the first is acknowledged (Nagle's algorithm), causing latency stalls | Combine them in your buffer, or use `writev`, one syscall taking several buffers (it can also be partial) |

#### Success does not mean processed

A successful `write_all` means **your kernel accepted the bytes**. It does not mean the peer's program read them, acted on them or saved them. TCP's acknowledgments come from the peer's kernel, not its application.

If the peer crashes after receiving but before processing, the request can be lost. To know it was processed, require an application-level reply sent *after* processing. A missing reply is still ambiguous: the work may or may not have happened.

A crash on *your* side also discards anything still in your user-space buffer. Never acknowledge work as durable merely because you appended or wrote it; durability needs further steps, covered with write-ahead logging.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Work without looking above.
>
> 1. Write `int send_all(int fd, const void *buf, size_t n)` using `send`, so that a closed peer produces an error and not a signal. Assume a blocking socket.
> 2. A job sends 5,000 responses of 200 bytes. Each currently costs two calls (header, then body). You batch whole responses into a 16 KiB buffer. Predict the old and new call counts.
> 3. At $3\,\mu s$ per call and 80 ms total wall time, find the speedup ceiling and the predicted speedup.
> 4. Responses are produced at 2,000 per second. How long does the first response in a full batch wait?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```c
#include <errno.h>
#include <sys/socket.h>

int send_all(int fd, const void *buf, size_t n) {
    const char *p = buf;
    size_t done = 0;
    while (done < n) {
        ssize_t w = send(fd, p + done, n - done, MSG_NOSIGNAL);
        if (w > 0) { done += (size_t)w; continue; }
        if (w == -1 && errno == EINTR) continue;
        if (w == 0) errno = EIO;
        return -1;
    }
    return 0;
}
```
>
> Check that you advance **both** the pointer and the remaining length.
>
> **2.** Old: 10,000 calls. New: $\lfloor 16384/200 \rfloor = 81$ responses per flush, so $\lceil 5000/81 \rceil = 62$ calls, assuming no partial sends.
>
> **3.** Old overhead is 30 ms, so $f = 0.375$ and the ceiling is $1.6\times$. New overhead is 0.186 ms, total 50.186 ms, a speedup of about $1.59\times$.
>
> **4.** $(81-1)/2000 = 40$ ms. If the latency target is tighter, add a deadline flush. That trades more syscalls for less waiting.

> [!question] Transfer: a protocol with no length prefix  
> A log collector reads newline-terminated lines from a pipe, using `n = read(fd, buf, sizeof buf); handle_line(buf, n);`. Two reads return `"GET a\nGET b\nGE"` and then `"T c\n"`.
>
> What does the current code handle? Redesign it, and name the case your design must reject.

> [!check]- Answer & Why  
> The current code handles **two "lines"**: a fused, truncated chunk and a fragment. There are really three lines. Pipes are byte streams too.
>
> You cannot ask for an exact count because the length is unknown. Read a chunk, extract every complete line, and **keep the leftover** for the next read:
>
> 
>
```c
char buf[4096];
size_t len = 0;                          /* unprocessed bytes */
for (;;) {
    ssize_t r = read(fd, buf + len, sizeof buf - len);
    if (r == -1 && errno == EINTR) continue;
    if (r <= 0) break;                   /* 0 = EOF, -1 = error */
    len += (size_t)r;

    size_t start = 0;
    char *nl;
    while ((nl = memchr(buf + start, '\n', len - start)) != NULL) {
        handle_line(buf + start, (size_t)(nl - (buf + start)));
        start = (size_t)(nl - buf) + 1;
    }
    len -= start;
    memmove(buf, buf + start, len);      /* regions may overlap */
    if (len == sizeof buf) break;        /* line too long: reject */
}
/* len > 0 here: an unfinished line, report it */
```
>
> After the first read, `GE` (2 bytes) is carried over and becomes `GET c`. The case to reject is a line that fills the buffer with no newline. Without that check, the next `read` asks for 0 bytes and its `0` result looks like EOF.

### Retention Anchors

**Decision triggers**

- You know the byte count: use a **read-exact** or **write-all** loop.
- You are looking for a delimiter: **buffer, extract, keep the leftover**.
- A trace shows many tiny calls: compute the **ceiling**, then predict the batched count.
- You are adding a buffer: decide the **size limit, flush deadline and end-of-response flush**.

**Invariants**

- `done` bytes are finished; the next call starts at `p + done` and asks for `n - done`.
- Appended bytes leave in the order they arrived.
- Every length received from a peer is checked before use.

**Error traps**

- "One `send` equals one `recv`." TCP preserves byte order, not message boundaries.
- "`write` sends everything." Check the count it returns.
- "625× fewer syscalls means 625× faster." Only the improved fraction of wall time shrinks.
- "`write_all` succeeded, so the peer processed it." Only a reply sent after processing tells you that.
