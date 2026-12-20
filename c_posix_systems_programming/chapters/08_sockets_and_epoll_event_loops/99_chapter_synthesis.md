## Chapter 8 Synthesis: Sockets and epoll Event Loops

This chapter builds one server, step by step. First you create connections (TCP lifecycle). Then you learn that the data arrives as a stream with no boundaries (framing). Then blocking calls stall everything (`O_NONBLOCK`). Then you let the kernel tell you what is ready (epoll), and finally you make teardown and edge-triggered draining correct (audit). Each unit fixes a problem the previous one exposed.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["TCP lifecycle: socket, bind, listen, accept loop"] -->|"htons and htonl for port and address"| A2["Correct sockaddr_in"]
    A -->|"accept returns a NEW fd per client"| B["Per-connection descriptor cfd"]
    B --> C["read gives a byte stream"]
    C -->|"send boundaries are not data"| D["Framing: big-endian length header"]
    D --> E["Accumulation buffer: feed, then next until 0"]
    E -->|"length comes from outside"| F["Bound the length before any use"]
    B --> G["Blocking read on a silent client"]
    G -->|"only flow of execution suspended, accept never reached"| H["O_NONBLOCK: EAGAIN means not now"]
    H -->|"tight retry loop burns 100 percent CPU"| I["epoll_wait: kernel-assisted readiness"]
    I --> J["struct conn per connection: fd, buffer, state"]
    E --> J
    J -->|"data.ptr must outlive its registration"| K["Level-triggered loop: EPOLLIN or EPOLLOUT"]
    K -->|"short send: keep leftover in struct"| P["Switch interest to EPOLLOUT"]
    P --> J
    K -->|"changes WHEN the kernel reports"| L["EPOLLET: report changes only"]
    L -->|"leftover bytes give no new event"| M["Drain loop: read until EAGAIN"]
    M -->|"read returns 0 or hard error"| N["Teardown: EPOLL_CTL_DEL, close, free, never touch c"]
    N --> O["Audit: /proc/PID/fd, LSan, Valgrind track-fds"]
```

### Side-by-Side Discrimination Table

| Pair | Use / meaning of A | Use / meaning of B | Failure mode if confused |
| --- | --- | --- | --- |
| **Listening fd (`lfd`) vs accepted fd (`cfd`)** | `lfd`: lives as long as the service, only used with `accept` | `cfd`: one per connection, used for `read`/`write`, closed exactly once | Calling `read` on `lfd` (no peer), or never closing `cfd` (descriptor leak) |
| **Server vs client call sequence** | Server: `socket`, `bind`, `listen`, `accept` loop | Client: `socket`, `connect` (never binds or listens) | Client that binds or listens, or server that skips `listen` |
| **`read` returns `0` vs `-1`/`EAGAIN`** | `0`: peer closed, so tear down (not an error) | `-1`/`EAGAIN`: nothing right now, try later (not fatal) | Treating `EAGAIN` as fatal drops healthy clients. Ignoring `0` spins forever on a dead socket |
| **Ready vs complete** | Ready: the next call won't suspend you | Complete: the whole frame or reply has arrived | Assuming one ready event means one full message. Framing must decide completeness |
| **Blocking vs `O_NONBLOCK`** | Blocking: the single flow of execution waits, so one silent client stalls everyone | Nonblocking: returns `-1/EAGAIN` immediately, so you can move on | Blocking in an event loop freezes it. Nonblocking in a tight loop wastes 100% CPU (epoll fills that gap) |
| **Level-triggered vs edge-triggered** | Level: keeps reporting while data is left over, so partial reads are forgiven | Edge (`EPOLLET`): reports changes only, so you must drain to `EAGAIN` | Edge-triggered with a single `read` leaves bytes behind: no new event, a stalled client, and no EOF so it is never torn down |
| **`EPOLLIN` vs `EPOLLOUT` interest** | `EPOLLIN`: buffer empty, waiting for the peer to send | `EPOLLOUT`: unsent bytes pending after a short `send` | Leaving `EPOLLIN` on while data sits unsent. Interest must match the buffer |
| **`epoll_wait` result vs data** | Readiness: which fd you may act on | Data: only obtained by calling `read` | Expecting `epoll_wait` to hand you bytes |
| **Implicit `close` cleanup vs explicit `EPOLL_CTL_DEL`** | `close` removes the registration only if it closes the *last* fd for that socket | Explicit `DEL` first removes that dependency | With `dup`/`fork`/missing `FD_CLOEXEC`, events can still carry a freed pointer |

### Interleaved Practice Set

> [!question]  
> **Problem 1: The silent client.** An edge-triggered server (`EPOLLET`) reads with a 128-byte buffer, calling `read` **once** per event and feeding the bytes to its frame reader. A client sends one 300-byte message and then waits for a reply. The server never replies, and `epoll_wait` never reports that client again. Explain what happened and fix it. Also say what else must be true about the accepted socket for your fix to be safe.

> [!check]- Answer & Why  
> The single `read` took 128 bytes, leaving 172 in the kernel buffer. Edge-triggered mode reports *changes*, not leftovers. Nothing new arrived, so there is no new event and the client stalls (and with no EOF, it is never torn down either).
>
> **Fix:** in the handler, loop `read` until it returns `-1` with `EAGAIN`, calling `feed` for each chunk and `next` until it returns `0`. Retry on `EINTR`. Treat `0` as "peer finished" and tear down.
>
> **Also required:** the accepted socket must be `O_NONBLOCK`. Otherwise the final "read until EAGAIN" call would *block* instead of returning `EAGAIN`, freezing the whole event loop. Edge-triggered mode needs both nonblocking fds and complete draining.

> [!question]  
> **Problem 2: Two bugs, one code review.** A new server fills `struct sockaddr_in a;` with `a.sin_port = 8080;` (no `memset`, no `htons`) and binds. Clients connecting to port 8080 are refused. After the author "fixes" that, the server runs but crashes after the first client's handler returns. The accept code does this:
>
> 
>
```c
struct conn c;            // local in the accept handler
c.fd = cfd;
ev.data.ptr = &c;
epoll_ctl(ep, EPOLL_CTL_ADD, cfd, &ev);
```
>
> Name each bug, what it causes, and the correct approach.

> [!check]- Answer & Why  
> **Bug 1 (byte order):** `8080` is stored as bytes `90 1F` on a little-endian machine, but the network reads those bytes as `0x901F` = 36895. The server is quietly listening on the wrong port, which is why 8080 is refused. Fix: zero the struct first (`memset`), then `a.sin_port = htons(8080)`. Use `htonl` for a 32-bit address, or `inet_pton` for dotted text, which already gives wire order.
>
> **Bug 2 (lifetime):** the registered pointer refers to a stack variable that dies when the handler returns, so later events carry a dangling `data.ptr`. Fix: allocate the connection on the heap in `conn_new`, set `O_NONBLOCK` on `cfd`, register it, and free it only via `conn_close` (`EPOLL_CTL_DEL`, `close`, `free`), so the pointer outlives its registration.

> [!question]  
> **Problem 3: The hostile header.** A client's bytes arrive in two events. Event 1 delivers 3 of the 4 header bytes. Event 2 delivers the 4th, which completes the header `FF FF FF FF`. The server's frame reader is `feed`/`next` as in the chapter. What does `next` return after each event, and what should the server do after the second one? Why is "the socket was ready" not enough to process a message after event 1?

> [!check]- Answer & Why  
> After event 1, `next` returns `0` ("need more bytes"). The header is incomplete, so a frame is not ready. **Ready means the call won't block, not that the message has fully arrived.** The frame reader decides completeness.
>
> After event 2, the length is `0xFFFFFFFF` (about 4 GB), far above the maximum allowed length, so `next` returns `-1` (illegal length). The length comes from outside, so it must be bounded *before* any copy, `malloc`, or wait target. The server must not wait for 4 GB. It should tear down that connection with `conn_close`: `EPOLL_CTL_DEL`, `close`, `free`, then `return` immediately without touching `c` again.

> [!question]  
> **Problem 4: The creeping descriptor count.** After a day of traffic, the server fails with "too many open files." `ls /proc/PID/fd | wc -l` grows by about one for each client that disconnects abruptly, even though the code does handle `read` returning `0`. Leak tools also report one heap block lost per such client. What is the most likely cause, and how do you fix and verify it?

> [!check]- Answer & Why  
> The most likely cause is that the **hard-error path** (for example `ECONNRESET` from `read`) returns without running teardown. That skips `close(cfd)` (leaked descriptor) *and* `free(c)` (leaked struct), which matches both symptoms. The `0` path works, so only the error path is wrong.
>
> **Fix:** make every exit (EOF, hard error, illegal frame) go through the single destroyer, `conn_close`, which does `EPOLL_CTL_DEL`, `close`, `free`, in that order. `EAGAIN` and `EINTR` are *not* errors and must not tear the connection down.
>
> **Verify:** watch `/proc/PID/fd` stay flat across connect/abrupt-disconnect cycles, and run under LSan or Valgrind (`--track-fds=yes`) and confirm no leftover sockets or lost blocks at exit. Since the only remaining pointer was held inside epoll, leak tools reported it as a direct leak.

### Novel Transfer Challenge

> [!question]  
> **A sensor log collector.** You must write a single-threaded server for 5,000 temperature sensors. Each sensor connects over TCP and sends text lines such as `TEMP 21.5\n`. Nothing in the chapter mentions this protocol, but its parts all appear in the chapter. Real sensors misbehave in these ways:
>
> 1. Many sensors send a line in two or three small pieces.
> 2. Some send several lines in one burst.
> 3. One faulty sensor sends megabytes with no newline.
> 4. One sensor loses power in the middle of a line, and its connection closes.
>
> Using edge-triggered epoll, describe (a) what per-connection state you keep, (b) what each event handler does, and (c) how the server handles cases 1 to 4.

> [!check]- Answer & Why  
> **(a) State:** a heap-allocated `struct conn` per sensor, with `fd`, a fixed-size accumulation buffer `buf`, and `len`. It is created only by `conn_new`, destroyed only by `conn_destroy` (reached through `conn_close`), and registered via `data.ptr`. This is the "remember anything between events" rule from the epoll unit. A newline-delimited protocol uses the same buffer as length-prefix framing, but the reader scans for `\n` instead of decoding a length.
>
> **(b) Handler:** on a readable event, loop `read` into the free part of `buf` until `-1/EAGAIN` (retry on `EINTR`). After each read, extract every complete line (scan for `\n`), process it, and `memmove` the leftover bytes to the front, adjusting `len` correctly. The listener also uses an accept loop until `EAGAIN`, and every accepted socket gets `O_NONBLOCK`. Edge-triggered mode requires complete draining.
>
> **(c) Cases:**
>
> 1. **Pieces:** `recv` chunking is arbitrary and boundaries are not data. A partial line just stays in `buf`, and "no newline yet" means wait, like `next` returning `0`.
> 2. **Bursts:** one read can contain many lines, so loop extracting lines until none is complete (the drain loop).
> 3. **No newline:** the delimiter scheme has the same bound problem as a length prefix. If `buf` fills with no newline, the maximum line length has been exceeded. Treat this as illegal: `conn_close` that sensor, so one faulty client cannot consume unbounded memory or stall the rest.
> 4. **Power loss:** `read` returns `0` while `len > 0`. That is a *truncated* line, an error (log or discard it), not a clean finish. Either way, tear down via `EPOLL_CTL_DEL`, `close`, `free`, and never touch `c` again.
>
> The design is correct because no handler blocks, every connection owns its state, every exit goes through one teardown path, and each unit's invariant guards a different failure.
