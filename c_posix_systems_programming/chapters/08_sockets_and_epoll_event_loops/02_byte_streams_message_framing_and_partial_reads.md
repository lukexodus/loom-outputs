## Byte Streams, Message Framing, and Partial Reads

### Advance Organizer

**Where this sits.** Chapter 8 is about sockets. The previous unit (ch08.it01) taught the TCP lifecycle: a server runs `socket`, `bind`, `listen`, `accept`, a client runs `connect`, and each side ends up with a file descriptor it can read and write. This unit is about what travels *through* that descriptor.

**The problem.** In ch08.it01 each side exchanged one short line, and it worked. Real programs send many *messages* over one connection.

- A **message** is one unit of meaning to your program (a command, a chat line, a record).
- A **protocol** is a written-down set of byte-level rules that both programs follow.
- The **peer** is the program at the other end.

The question: given only a flow of bytes, how does the receiver know where one message ends and the next begins?

**Two tools you already know, renamed for sockets.** `send(fd, p, n, 0)` and `recv(fd, p, cap, 0)` are the socket versions of `write` and `read`. The final `0` is a flags word we leave empty. `recv` returns the byte count, `0` when the peer has closed the connection (end of file), and `-1` with `errno` on error. Both may move fewer bytes than requested (ch06.it02) and both may be interrupted (`EINTR`). This unit assumes your `send` is already wrapped in the retry loop from ch06.it02 and studies the **receive** side.

**Three ideas you will learn:**

1. TCP stream versus message boundaries: what the network does and does not preserve.
2. Length-prefix framing: putting the boundary *inside* the bytes.
3. Accumulation buffer for partial reads: a place where half-arrived messages wait.

**Where you finish:** writing a frame reader from a blank file that parses correctly when the input arrives one byte at a time.

| Earlier unit | What returns here |
| --- | --- |
| ch06.it02 (short reads) | A short `recv` is normal. Now it can cut a *message* in half. |
| ch04.it02 (heap contract) | Check a size before you allocate or copy with it. |
| ch03.it04 (buffer discipline) | Every buffer has a capacity, and every write is bounded by it. |

> [!question] Entry Prediction  
> A client runs these two lines back to back on a connected TCP socket:
>
> 
>
```c
send(fd, "hi", 2, 0);
send(fd, "hello", 5, 0);
```
>
> The server then calls `recv(cfd, buf, 100, 0)` repeatedly until it has received everything. Commit to answers before opening the key:
>
> 1. Does this code guarantee the first `recv` returns exactly 2?
> 2. Write down at least three different sequences of `recv` return values that could happen.
> 3. What *is* guaranteed?

> [!check]- Answer & Why
>
> 1. **No.** Nothing in the code or in TCP promises it.
> 2. Any way of cutting 7 bytes into positive pieces is legal, because the buffer capacity (100) is larger than 7. Examples: `[2, 5]`, `[7]`, `[3, 4]`, `[1, 1, 1, 1, 1, 1, 1]`, `[3, 3, 1]`.
> 3. **Guaranteed:** all 7 bytes arrive, each exactly once, in order: `hihello`.
>
> *Why:* the kernel keeps one queue of bytes per connection. The sender's kernel may merge small sends into one network packet, and the network may split packets. The receiving kernel appends whatever arrives to the queue, and `recv` removes up to `cap` bytes from the front. At no point is "the first send ended here" recorded. On a quiet local machine with tiny messages you will often *see* `[2, 5]`. That is luck of timing, not a rule.

### Concrete-to-Abstract Model

#### Step 1 — Grounded case: what the code did versus what travels

Same two `send` calls as above. The diagram shows the sender's calls, the bytes on the wire, and two different ways a receiver's `recv` calls might cut them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 280" role="img" aria-labelledby="stream-title">  
 <title id="stream-title">Seven wire bytes versus two send calls and two possible recv patterns (svg_diagram)</title>  
 <g font-family="sans-serif" font-size="13" fill="`#1f2937`">  
 <text x="8" y="44">sender calls</text>  
 <rect x="110" y="24" width="140" height="30" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
 <text x="180" y="44" text-anchor="middle">send("hi", 2)</text>  
 <rect x="250" y="24" width="350" height="30" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
 <text x="425" y="44" text-anchor="middle">send("hello", 5)</text>  
 <text x="8" y="106">wire (bytes)</text>  
 <g font-family="monospace" font-size="16" text-anchor="middle">  
 <rect x="110" y="84" width="70" height="34" fill="`#f3f4f6`" stroke="`#6b7280`" /><text x="145" y="106">h</text>  
 <rect x="180" y="84" width="70" height="34" fill="`#f3f4f6`" stroke="`#6b7280`" /><text x="215" y="106">i</text>  
 <rect x="250" y="84" width="70" height="34" fill="`#f3f4f6`" stroke="`#6b7280`" /><text x="285" y="106">h</text>  
 <rect x="320" y="84" width="70" height="34" fill="`#f3f4f6`" stroke="`#6b7280`" /><text x="355" y="106">e</text>  
 <rect x="390" y="84" width="70" height="34" fill="`#f3f4f6`" stroke="`#6b7280`" /><text x="425" y="106">l</text>  
 <rect x="460" y="84" width="70" height="34" fill="`#f3f4f6`" stroke="`#6b7280`" /><text x="495" y="106">l</text>  
 <rect x="530" y="84" width="70" height="34" fill="`#f3f4f6`" stroke="`#6b7280`" /><text x="565" y="106">o</text>  
 </g>  
 <text x="8" y="172">receiver, run A</text>  
 <rect x="110" y="152" width="490" height="30" fill="`#dcfce7`" stroke="`#15803d`" />  
 <text x="355" y="172" text-anchor="middle">recv #1 returns 7 bytes</text>  
 <text x="8" y="226">receiver, run B</text>  
 <rect x="110" y="206" width="210" height="30" fill="`#dcfce7`" stroke="`#15803d`" />  
 <text x="215" y="226" text-anchor="middle">recv #1 returns 3</text>  
 <rect x="320" y="206" width="210" height="30" fill="`#dcfce7`" stroke="`#15803d`" />  
 <text x="425" y="226" text-anchor="middle">recv #2 returns 3</text>  
 <rect x="530" y="206" width="70" height="30" fill="`#dcfce7`" stroke="`#15803d`" />  
 <text x="565" y="226" text-anchor="middle" font-size="12">#3 → 1</text>  
 <text x="320" y="268" text-anchor="middle" font-size="12">Only the 7 bytes travel; neither send boundaries nor recv cuts are in them.</text>  
 </g>  
</svg>

**Invariant 1.** A TCP connection delivers every byte, once, in order, and *nothing else*. Where a `send` ended is not data, so it never reaches the receiver.

**Boundary condition.** This describes `SOCK_STREAM` sockets (TCP), the kind you built in ch08.it01. Datagram sockets (`SOCK_DGRAM`) do keep message boundaries, but they may lose or reorder messages. They are a different tool and out of scope here.

#### Step 2 — Representational: put the boundary into the bytes

If the network will not carry the boundary, the data must. **Length-prefix framing** means each message is sent as a **frame**: a fixed-size **header** that states the message's length, followed by the **payload** (the message bytes themselves).

Our protocol: the header is 2 bytes, holding the payload length as a **big-endian** number (most significant byte first, the same network byte order as `htons` in ch08.it01):

$$
\text{plen} = 256 \cdot b_0 + b_1
$$

| Message | Header (hex) | Payload (hex) | Bytes on the wire |
| --- | --- | --- | --- |
| `"hi"` | `00 02` | `68 69` | `00 02 68 69` |
| `"hello"` | `00 05` | `68 65 6c 6c 6f` | `00 05 68 65 6c 6c 6f` |

The sender builds a frame with plain shifts, so it never depends on the host's byte order or alignment:

```c
dst[0] = (unsigned char)(plen >> 8);     /* high byte first */
dst[1] = (unsigned char)(plen & 0xFF);
memcpy(dst + 2, payload, plen);          /* dst needs 2 + plen bytes */
```

The receiver's question is now always answerable: *how many more bytes do I need?* If fewer than 2 bytes have arrived, it needs the rest of the header. Once the header is in, it needs `2 + plen` bytes in total.

#### Step 3 — Abstract: the accumulation buffer and its invariants

Because `recv` may return half a frame, or one and a half frames, the receiver needs somewhere to park bytes it cannot use yet. That place is the **accumulation buffer**: an array plus a count of how many bytes it currently holds. It is a container, like the ones in ch04, so it has invariants.

| # | Invariant | Why it matters |
| --- | --- | --- |
| 1 | `buf[0 .. len)` holds received-but-unconsumed bytes, in stream order | Order is the only thing TCP guarantees, so we must not reorder |
| 2 | `buf[0]` is always the first byte of a frame header (when `len > 0`) | The parser can always find the header at a fixed place |
| 3 | `len <= sizeof buf` | Writes stay inside the array (ch03.it04) |
| 4 | `sizeof buf == HDR_LEN + MAX_PAYLOAD` and a header with `plen > MAX_PAYLOAD` is rejected | A full buffer always holds a *complete* frame, never a stuck partial one |

The usage rhythm is: **feed bytes in, take frames out, repeat until nothing more comes out.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: the reader

`MAX_PAYLOAD` is tiny (64) so tests can reach the limit easily. Real protocols pick a limit from what messages legitimately need.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define HDR_LEN     2u    /* length prefix: 2 bytes, big-endian */
#define MAX_PAYLOAD 64u   /* protocol limit */

struct frame_reader {
    unsigned char buf[HDR_LEN + MAX_PAYLOAD];
    size_t len;           /* bytes stored in buf; invariant: len <= sizeof buf */
};

void fr_init(struct frame_reader *r)
{
    r->len = 0;
}

/* Append up to n bytes from src. Returns how many were accepted. */
size_t fr_feed(struct frame_reader *r, const void *src, size_t n)
{
    size_t space = sizeof r->buf - r->len;
    if (n > space)
        n = space;                       /* never write past the end */
    memcpy(r->buf + r->len, src, n);
    r->len += n;
    return n;
}

/* 1 = frame copied to out (needs room for MAX_PAYLOAD bytes),
   0 = need more bytes, -1 = illegal length: abandon the connection */
int fr_next(struct frame_reader *r, unsigned char *out, size_t *out_len)
{
    if (r->len < HDR_LEN)
        return 0;                                        /* header incomplete */
    size_t plen = ((size_t)r->buf[0] << 8) | r->buf[1];  /* decode big-endian */
    if (plen > MAX_PAYLOAD)
        return -1;                                       /* untrusted: reject */
    size_t total = HDR_LEN + plen;
    if (r->len < total)
        return 0;                                        /* payload incomplete */

    memcpy(out, r->buf + HDR_LEN, plen);
    *out_len = plen;

    memmove(r->buf, r->buf + total, r->len - total);     /* shift leftover down */
    r->len -= total;
    return 1;
}
```

Why each guard exists:

- **`len < HDR_LEN`:** reading `buf[0]` or `buf[1]` now would read bytes that never arrived, an uninitialized read.
- **Shift-based decode:** it reads one byte at a time, so it is safe at any alignment and on any byte order.
- **`plen > MAX_PAYLOAD` before anything else:** the length is a claim from outside. Misconception 2 below shows why.
- **`len < total` returns 0 and touches nothing:** the half-frame stays parked. Invariant 1 holds.
- **`memmove`, not `memcpy`:** `memmove` is `memcpy`'s sibling that is defined even when source and destination ranges overlap. When the leftover is longer than the frame just removed (for example 7 leftover bytes moved down by 4), the ranges overlap, and `memcpy` there is undefined behavior. ASan reports it as `memcpy-param-overlap`.

```mermaid
flowchart TD
  A["fr_next called"] --> B{"len < 2 ?"}
  B -- yes --> N0["return 0: need header bytes"]
  B -- no --> C["plen = 256*buf0 + buf1"]
  C --> D{"plen > MAX_PAYLOAD ?"}
  D -- yes --> E["return -1: abandon connection"]
  D -- no --> F{"len < 2 + plen ?"}
  F -- yes --> N1["return 0: need payload bytes"]
  F -- no --> G["copy payload out; memmove leftover to front; len -= 2 + plen"]
  G --> H["return 1: caller calls fr_next again"]
```

**Trace 1: one message split across two `recv` calls.** The stream is the 11 bytes from the Step 2 table: `00 02 68 69 | 00 05 68 65 6c 6c 6f`. Suppose `recv #1` returns 8 bytes and `recv #2` returns 3, so `"hello"` is cut after `"he"`.

| Step | Event | `buf[0..len)` after the event (hex) | `len` | `fr_next` returns |
| --- | --- | --- | --- | --- |
| 0 | `fr_init` | (empty) | 0 | n/a |
| 1 | feed `recv #1` (8 bytes) | `00 02 68 69 00 05 68 65` | 8 | n/a |
| 2 | `fr_next`: `plen=2`, `total=4`, `8 ≥ 4` → emit `"hi"`, move 4 leftover bytes down | `00 05 68 65` | 4 | **1** |
| 3 | `fr_next`: `plen=5`, `total=7`, `4 < 7` → wait | `00 05 68 65` | 4 | **0** |
| 4 | feed `recv #2` (3 bytes) | `00 05 68 65 6c 6c 6f` | 7 | n/a |
| 5 | `fr_next`: `total=7`, `7 ≥ 7` → emit `"hello"`, move 0 bytes | (empty) | 0 | **1** |
| 6 | `fr_next`: `len < 2` | (empty) | 0 | **0** |

**Trace 2: two `send` calls arriving as one `recv`.** Feed all 11 bytes at once (`len = 11`). Then `fr_next` returns 1 with `"hi"` (`len` becomes 7), then 1 with `"hello"` (`len` becomes 0), then 0.

The rule is to call `fr_next` in a loop until it returns 0. A loop that parses once per `recv` leaves `"hello"` sitting in the buffer. It is handled only when more bytes arrive, which may never happen if the peer is waiting for a reply to that very message.

**Trace 3: the extreme, one byte at a time.**

| Byte fed | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `len` after feed | 1 | 2 | 3 | 4 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| `fr_next` | 0 | 0 | 0 | **1** `"hi"` | 0 | 0 | 0 | 0 | 0 | 0 | **1** `"hello"` |

The same code handles all three cases. The output depends only on the *bytes*, never on how they were chunked.

**Run it.** Save the code above plus this driver in one file, `frame.c`:

```c
int main(int argc, char **argv)
{
    static const unsigned char stream[] = {
        0x00, 0x02, 'h', 'i',
        0x00, 0x05, 'h', 'e', 'l', 'l', 'o'
    };
    size_t chunk = argc > 1 ? (size_t)strtoul(argv[1], NULL, 10) : 1;
    if (chunk == 0)
        chunk = 1;

    struct frame_reader r;
    fr_init(&r);
    unsigned char out[MAX_PAYLOAD];
    size_t off = 0;

    while (off < sizeof stream) {
        size_t want = sizeof stream - off;
        if (want > chunk)
            want = chunk;
        off += fr_feed(&r, stream + off, want);

        size_t n;
        int rc;
        while ((rc = fr_next(&r, out, &n)) == 1)
            printf("frame (%zu): [%.*s]\n", n, (int)n, out);
        if (rc < 0) {
            fprintf(stderr, "protocol error\n");
            return 1;
        }
    }
    if (r.len != 0)
        fprintf(stderr, "truncated: %zu stray bytes\n", r.len);
    return 0;
}
```

```bash
gcc -Wall -Wextra -g -fsanitize=address,undefined frame.c -o frame
for k in 1 3 5 8 100; do ./frame $k; done
```

Every chunk size prints the same two lines:

```text
frame (2): [hi]
frame (5): [hello]
```

**Wiring it to a socket.** The reader plugs in where your ch06 read loop was. Note `EINTR` retry, EOF handling, and draining:

```c
unsigned char tmp[256], out[MAX_PAYLOAD];
struct frame_reader r;
fr_init(&r);
for (;;) {
    ssize_t n = recv(fd, tmp, sizeof tmp, 0);
    if (n < 0) { if (errno == EINTR) continue; perror("recv"); goto fail; }
    if (n == 0) break;                                  /* peer closed */
    size_t off = 0;
    while (off < (size_t)n) {
        off += fr_feed(&r, tmp + off, (size_t)n - off);
        size_t olen;
        int rc;
        while ((rc = fr_next(&r, out, &olen)) == 1)
            handle_message(out, olen);
        if (rc < 0) goto fail;                          /* bad length */
    }
}
if (r.len != 0) goto fail;                              /* EOF mid-frame */
```

The inner `while (off < n)` cannot spin forever. After `fr_next` returns 0 the buffer always has free space, by invariant 4.

#### Faded step: complete the buffer advance

Here is `fr_next` with the last part removed. Everything above the gap is unchanged.

> [!question] Faded Step
>
> 
>
```c
    memcpy(out, r->buf + HDR_LEN, plen);
    *out_len = plen;

    /* YOUR CODE: remove the consumed frame, keep the leftover bytes at the front */

    return 1;
```
>
> The buffer currently holds both frames from Trace 2 (`len == 11`) and we just copied out `"hi"` (`total == 4`).
>
> 1. Write the two statements that go in the gap.
> 2. After they run, what is `len`, and what are the first bytes of `buf`?
> 3. A classmate writes `r->len -= total;` *first* and then `memmove(r->buf, r->buf + total, r->len - total);`. Predict what goes wrong, with `len == 11` and again with `len == 4`.

> [!check]- Answer & Why
>
> 1. 
>
   ```c
   memmove(r->buf, r->buf + total, r->len - total);
   r->len -= total;
   ```
> 2. `len == 7`. The first bytes are `00 05 68 65 6c 6c 6f`, which is the start of the next frame's header. That restores invariant 2, so `buf[0]` begins a header again.
> 3. After `r->len -= total`, `len` is already reduced, so `r->len - total` subtracts `total` **twice**.
>    - With `len == 11`: `len` becomes 7, and the move length is `7 - 4 = 3` instead of 7. Four leftover bytes are silently lost, and the next frame is parsed from garbage.
>    - With `len == 4` (a frame exactly filling the buffer): `len` becomes 0, and `0 - 4` wraps around to a huge `size_t` (unsigned wraparound is defined, ch01). `memmove` then runs far past the buffer, and ASan reports an overflow.
>
>    Rule: use the old `len` to size the move, then update `len`.

#### Misconception repair 1: "One `send()` corresponds to exactly one `recv()`"

**Why it feels true:** on one machine with tiny messages and quiet timing, you often *do* see matching counts, so the bug survives testing.

**Why it is false:** the entry prediction showed seven bytes cut as `[2, 5]`, `[7]`, `[3, 3, 1]`, and so on. `recv` returns whatever is in the kernel's queue, up to your capacity. That is a property of timing and buffer sizes, not of your messages.

**Repair:** never count `recv` calls as messages. Treat each `recv` as "some bytes that extend the stream". Use the framing header to find messages, and prove your parser with the test from the run above: the same stream fed with chunk sizes 1, 3, 5, 8, 100 must produce identical output.

**Boundary:** the guarantee you *can* rely on is order and completeness. The guarantee you *cannot* rely on is chunking.

#### Misconception repair 2: "A length field from the network can be trusted for allocation"

**Why it feels true:** the header is part of *your* protocol, so it seems like your own data.

**Why it is false:** the peer's program may be buggy or hostile. Also, once a stream is out of step (an earlier parse error, a dropped assumption), "header" bytes may actually be payload bytes. Any value from `0` to `65535` can appear in those two bytes.

Here is a receiver that copies using the claimed length (the buffer already holds the header `00 C8`, which means 200):

```c
static unsigned char buf[300] = { 0x00, 0xC8 };   /* header claims 200 bytes */
unsigned char msg[64];
size_t plen = ((size_t)buf[0] << 8) | buf[1];
memcpy(msg, buf + 2, plen);                        /* trusts the network */
```

Built with `-fsanitize=address`, the report begins:

```text
ERROR: AddressSanitizer: stack-buffer-overflow on address 0x...
WRITE of size 200 at 0x...
  ...
    [32, 96) 'msg' (line 7) <== Memory access at offset 96 overflows this variable
```

An unchecked length can hurt in three different ways:

| Use of the unchecked `plen` | Failure |
| --- | --- |
| Size of a `memcpy` into a fixed array | Buffer overflow (above) |
| Argument to `malloc(plen)` | The peer chooses your memory use; a 4-byte header could ask for about 4 GiB. An unchecked `NULL` return then crashes you (ch04.it02) |
| Number of bytes to wait for | The reader waits for a frame it can never hold, and the connection stalls |

**Repair:**

1. Compare `plen` to `MAX_PAYLOAD` *before any other use*. Check first, then add `HDR_LEN`, so the sum cannot wrap.
2. On violation, stop and close the connection. You cannot re-synchronize, because you no longer know where the next frame starts.
3. Choose the limit from what real messages need. The cap, not the field width, is the defense: a wider field just allows a bigger lie.

**Boundary:** this applies to *every* number that arrives from outside, not only lengths. Length `0` is legal and must still consume its header, or the parser loops forever on the same two bytes.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> A teammate's command loop is:
>
> 
>
```c
char buf[256];
ssize_t n = recv(cfd, buf, sizeof buf, 0);
if (n > 0) {
    buf[n] = '\0';
    handle_command(buf);
}
```
>
> It passes every test on localhost.
>
> 1. Name **three distinct ways** it can fail. Two must come from what TCP does not guarantee, and one from buffer discipline.
> 2. In three sentences, redesign it using this unit's tools.

> [!check]- Answer & Why
>
> 1. **Merge:** two commands can arrive in one `recv`. `handle_command` sees them glued together and the second is misparsed or ignored. Nothing marks where the first ended.
>
>    **Split:** one command can arrive across two `recv` calls. `handle_command` runs on half a command, then again on the other half.
>
>    **Off-by-one write:** if `n == 256` (a full buffer), `buf[n] = '\0'` writes one byte past the array. The terminator needs a slot, so the receive capacity should be `sizeof buf - 1` (ch03.it04).
> 2. Give every command a length-prefixed frame. Receive into an accumulation buffer and call the handler only when `fr_next` returns 1, looping until it returns 0. Reject any length above a protocol maximum before using it, and close the connection if it is exceeded.
>
> *Why this is the right fix:* every failure above comes from treating chunks as messages. The redesign makes message boundaries come from the data, and makes capacity a checked limit instead of an assumption.

> [!question] Unaided Gate: write from a blank file  
> Without looking at the listing above, create `gate.c` from scratch (a new file).
>
> **Protocol (different from the worked one):** a frame is a **1-byte** length `N` followed by `N` payload bytes. `N` may be `0`. The reader's limit is `MAX_PAYLOAD = 100`.
>
> **Required:** a `struct reader` holding an accumulation buffer, plus `feed` and `next` functions that behave like `fr_feed` and `fr_next` (return `1`, `0`, or `-1`).
>
> **Driver:** a `main` that takes an optional chunk size `k` from `argv[1]` (default 1) and feeds this 9-byte stream to the reader `k` bytes at a time, draining with `next` after each feed:
>
> 
>
```text
03 'a' 'b' 'c'   00   02 'o' 'k'   65
```
>
> **Required output, identical for `k = 1`, `k = 4`, and `k = 9`:**
>
> 
>
```text
frame 3: [abc]
frame 0: []
frame 2: [ok]
protocol error
```
>
> It must compile with `-Wall -Wextra -fsanitize=address,undefined` with no warnings and no sanitizer reports, and exit with status 1 on the protocol error.
>
> Before opening the key, answer: *which invariant guarantees that `feed` never writes past the end of the buffer, and why does the stream end in an error?*

> [!check]- Answer & Why
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define HDR_LEN     1u
#define MAX_PAYLOAD 100u

struct reader {
    unsigned char buf[HDR_LEN + MAX_PAYLOAD];
    size_t len;
};

size_t feed(struct reader *r, const void *src, size_t n)
{
    size_t space = sizeof r->buf - r->len;
    if (n > space)
        n = space;
    memcpy(r->buf + r->len, src, n);
    r->len += n;
    return n;
}

int next(struct reader *r, unsigned char *out, size_t *out_len)
{
    if (r->len < HDR_LEN)
        return 0;
    size_t plen = r->buf[0];
    if (plen > MAX_PAYLOAD)
        return -1;
    size_t total = HDR_LEN + plen;
    if (r->len < total)
        return 0;
    memcpy(out, r->buf + HDR_LEN, plen);
    *out_len = plen;
    memmove(r->buf, r->buf + total, r->len - total);
    r->len -= total;
    return 1;
}

int main(int argc, char **argv)
{
    static const unsigned char stream[] = {
        0x03, 'a', 'b', 'c', 0x00, 0x02, 'o', 'k', 0x65
    };
    size_t chunk = argc > 1 ? (size_t)strtoul(argv[1], NULL, 10) : 1;
    if (chunk == 0)
        chunk = 1;
    struct reader r = { .len = 0 };
    unsigned char out[MAX_PAYLOAD];
    size_t off = 0;
    while (off < sizeof stream) {
        size_t want = sizeof stream - off;
        if (want > chunk)
            want = chunk;
        off += feed(&r, stream + off, want);
        size_t n;
        int rc;
        while ((rc = next(&r, out, &n)) == 1)
            printf("frame %zu: [%.*s]\n", n, (int)n, out);
        if (rc < 0) {
            puts("protocol error");
            return 1;
        }
    }
    return 0;
}
```
>
> **Self-check answer:** `feed` clamps `n` to the free space, so it can never write past the end, whatever its caller passes. Combined with the length check, a full buffer always contains a complete frame. `next` then drains it and frees space, so the caller's loop always makes progress. The final byte `0x65` is 101, which exceeds `MAX_PAYLOAD`, so `next` returns `-1`.
>
> **Grade yourself against these five points:**
>
> 1. It never reads `buf[0]` when `len == 0`.
> 2. It checks `plen > MAX_PAYLOAD` before computing `total` or comparing against `len`.
> 3. It uses `memmove`, and sizes it with the *old* `len`.
> 4. The driver drains with a `while` loop. With `k = 9` all three good frames arrive in one feed, so a single `if` would print only the first.
> 5. The zero-length frame `00` is emitted and its one header byte is consumed, so the loop does not stall.
>
> If any point failed, rerun with `k = 1`, `4`, `9` and compare the output. The differing `k` isolates a chunking bug.

### Retention Anchors

**Core primitives**

- **Byte stream:** ordered, complete, boundary-free bytes. `send` and `recv` call counts are not part of the data.
- **Frame:** header plus payload. Here the header is a big-endian length, decoded with shifts.
- **Accumulation buffer:** `buf` plus `len`, with invariants 1 to 4 (unconsumed prefix, `buf[0]` starts a header, `len <= sizeof buf`, full buffer implies complete frame).
- **Reader protocol:** `feed` bytes in, then call `next` until it returns 0. Results: `1` frame ready, `0` need more bytes, `-1` illegal length.

**Causal edges**

- Send boundaries are not data, so `recv` chunking is arbitrary, so message boundaries must travel *inside* the data, so the receiver needs a length (framing).
- `recv` may return part of a frame or several frames, so the receiver needs an accumulation buffer and a drain loop.
- The length comes from outside, so bound it before any use (copy, `malloc`, wait target).
- Leftover bytes overlap the consumed frame, so use `memmove`, and update `len` *after* sizing the move.

**Boundary conditions**

- The model applies to `SOCK_STREAM` (TCP). Datagram sockets preserve boundaries but not reliability.
- Length-prefix is one framing scheme. A delimiter scheme (for example, a newline ends each message) uses the same accumulation buffer, scans it for the delimiter, and has the same bound problem: a maximum line length.
- End of file with `len > 0` means a truncated frame. That is an error, not a clean finish.
- After `-1`, abandon the connection. Do not try to find the next frame.
- A zero-length frame is legal. A wider length field does not make the cap unnecessary.

**Next:** ch08.it03 (*Why Blocking Fails*). Today's reader depends only on the *order* of bytes, not on when they arrive, which is what lets it carry over unchanged.
