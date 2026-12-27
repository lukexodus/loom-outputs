## Frame a Log Record: Length, Checksum, Sequence

### Advance Organizer

**Goal.** Design a log record byte by byte, encode and decode it in C, and predict which damage each field catches and which damage gets through.

**Prerequisites, refreshed**

- **C basics:** you can read structs, pointers and `memcpy`, then compile and run the program.
- **The Write-Ahead Rule:** make the redo record durable (`fsync` or `fdatasync`) before applying the change or acknowledging it.

**When this procedure applies.** Use it whenever bytes written now must be interpreted later by code that cannot ask the writer what it meant: a log on disk, a saved queue, or a message on a socket.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Byte, offset | A number from 0 to 255; its position counted from 0 |
| Hex | Base-16 notation; two hex digits make one byte (`0x2a` is 42) |
| Encode, decode | Turn values into bytes; turn bytes back into values |
| Little-endian | A multi-byte number is stored lowest byte first: 42 as 4 bytes is `2a 00 00 00` |
| Header, payload | Fixed fields that describe a record; the data it carries |
| **On-disk record encoding** | A written rule giving every byte's offset, width and meaning |

> [!question] Entry Prediction  
> A key-value server logs each command as a 4-byte length followed by the text. It was appending `SET user=ann` (12 bytes) when the process died after only 5 payload bytes reached the file. It restarted and appended `SET x=5` (7 bytes). The file now holds:
>
> 
>
```text
0c 00 00 00 | 53 45 54 20 75 | 07 00 00 00 | 53 45 54 20 78 3d 35
 length=12  |    "SET u"     |  length=7   |       "SET x=5"
```
>
> The `|` marks are for you only. A reader trusts each length. What does it return first, and what does it do next?

> [!check]- Answer & Why  
> It reads length 12, then takes the next 12 bytes: `SET u`, then `07 00 00 00`, then `SET`. It returns this mixture as a valid command and reports no error.
>
> It then reads the next 4 bytes, `20 78 3d 35` (the text  `x=5`), as a length: 893,220,896.
>
> **Why:** a length says where a record *should* end. It is no evidence that those bytes belong to this record. One partly written record also shifts the reader's idea of where every later record starts.

### Conceptual Why + Worked Example

#### Why a record can be partly written

A tempting belief is that a record is either entirely written or not written at all. `write` and the disk give no such promise for your record.

- `write` may accept only some of the bytes. A crash between two calls of your write loop leaves a prefix.
- Before `fsync` returns, the kernel may persist cached pages in any order. A record crossing two pages can survive a power loss with one page new and the other missing.
- The file's size may have grown while some of the new data never arrived, leaving zeros or other wrong bytes inside a record that looks full length.

`fsync` tells you the record is durable **once it returns successfully**. A crash before that point can still leave any of the states above, so the reader must be able to judge the bytes.

#### Why not write the C struct directly

```c
struct op { uint32_t len; uint64_t lsn; uint8_t type; };
write(fd, &op, sizeof op);   /* unsafe as a file format */
```

The compiler inserts **padding** (unused bytes) to align fields. I compiled this struct both ways:

| Build | `sizeof` | `lsn` offset | Padding bytes |
| --- | --- | --- | --- |
| 64-bit x86 Linux | 24 | 8 | 11 |
| 32-bit x86 Linux | 16 | 4 | 3 |

The same source gives two incompatible files. Padding contents are also unspecified, so old memory can leak into the log. A pointer field such as `char *value` would save an address, which means nothing after a restart. So you place each byte yourself.

#### Why each field exists

**CRC checksum.** A checksum is a small number computed from the data, stored with it, and recomputed by the reader. A plain sum of bytes is weak: `SET x=5` and `SET 5=x` have the same sum.

A **CRC** (cyclic redundancy check) treats the data as one long binary number and keeps the remainder of a division. The division uses XOR (bits that match give 0, bits that differ give 1) instead of subtraction. Here is a 3-bit toy, dividing `1101` by `1011` after appending three zeros:

```text
1101000
1011          XOR  ->  0110000
 1011         XOR  ->  0011100
  1011        XOR  ->  0001010
   1011       XOR  ->  0000001      remainder (CRC) = 001
```

Position matters, so reordered bytes usually change the remainder. We use the 32-bit variant **CRC-32C**.

**Log sequence number (LSN).** Each record gets a number one higher than the previous record's, starting at 1 and never reused for the life of the log. A CRC asks, "Are these bytes intact?" An LSN asks, "Is this the record that belongs *here*?"

#### The format

| Offset | Width | Field | Question it answers |
| --- | --- | --- | --- |
| 0 | 4 | `length` (payload bytes) | Where does this record end? |
| 4 | 4 | `crc` | Are the bytes intact? |
| 8 | 8 | `lsn` | Is this the expected record? |
| 16 | `length` | payload | What was the command? |

All numbers are little-endian. The CRC covers `length`, `lsn` and payload. It cannot cover itself.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 185" role="img" aria-label="Byte layout of a 23-byte record: length, CRC, LSN and payload. The CRC is computed from length, LSN and payload.">  
<title>Record byte layout (svg_diagram)</title>  
<rect width="680" height="185" fill="`#ffffff`" />  
<text x="340" y="20" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="`#111111`">Record byte layout (svg_diagram): "SET x=5", LSN 42</text>  
<g stroke="`#111111`" stroke-width="1.5">  
<rect x="18" y="48" width="112" height="52" fill="`#dbeafe`" />  
<rect x="130" y="48" width="112" height="52" fill="`#fde68a`" />  
<rect x="242" y="48" width="224" height="52" fill="`#dcfce7`" />  
<rect x="466" y="48" width="196" height="52" fill="`#f3e8ff`" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="74" y="68">length</text>  
<text x="186" y="68">crc</text>  
<text x="354" y="68">lsn</text>  
<text x="564" y="68">payload</text>  
<text x="18" y="42">0</text>  
<text x="130" y="42">4</text>  
<text x="242" y="42">8</text>  
<text x="466" y="42">16</text>  
<text x="662" y="42">23</text>  
</g>  
<g font-family="monospace" font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="74" y="89">07 00 00 00</text>  
<text x="186" y="89">76 34 dd c9</text>  
<text x="354" y="89">2a 00 00 00 00 00 00 00</text>  
<text x="564" y="89">53 45 54 20 78 3d 35</text>  
</g>  
<g fill="none" stroke="`#111111`" stroke-width="1.5">  
<path d="M18 106 v8 h112 v-8" />  
<path d="M242 106 v8 h420 v-8" />  
<path d="M74 114 V142 H452 V114" />  
<path d="M186 142 V108" />  
</g>  
<path d="M181 110 L186 101 L191 110 Z" fill="`#111111`" />  
<text x="340" y="166" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">CRC input: length + LSN + payload</text>  
</svg>

#### Worked code, part 1: placing bytes and computing the CRC

```c
#include <errno.h>
#include <stddef.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>

#define HDR 16u
#define MAX_PAYLOAD (1u << 20)   /* 1 MiB: our design limit */

/* Shifting picks each byte explicitly, so the CPU's byte order is irrelevant. */
static void put_u32le(uint8_t *p, uint32_t v) {
    for (int i = 0; i < 4; i++) p[i] = (uint8_t)(v >> (8 * i));
}
static uint32_t get_u32le(const uint8_t *p) {
    uint32_t v = 0;
    for (int i = 0; i < 4; i++) v |= (uint32_t)p[i] << (8 * i);
    return v;
}
static void put_u64le(uint8_t *p, uint64_t v) {
    put_u32le(p, (uint32_t)v);              /* low half first */
    put_u32le(p + 4, (uint32_t)(v >> 32));
}
static uint64_t get_u64le(const uint8_t *p) {
    return (uint64_t)get_u32le(p) | ((uint64_t)get_u32le(p + 4) << 32);
}

/* The XOR division above, one bit at a time. 0x82F63B78 is CRC-32C's divisor,
   written in the bit order this loop uses. */
static uint32_t crc_feed(uint32_t c, const uint8_t *p, size_t n) {
    for (size_t i = 0; i < n; i++) {
        c ^= p[i];
        for (int k = 0; k < 8; k++)
            c = (c >> 1) ^ (0x82F63B78u & (0u - (c & 1u)));
    }
    return c;
}
static uint32_t record_crc(const uint8_t *rec, uint32_t len) {
    uint32_t c = 0xFFFFFFFFu;                      /* nonzero start value */
    c = crc_feed(c, rec, 4);                       /* length */
    c = crc_feed(c, rec + 8, 8 + (size_t)len);     /* lsn + payload */
    return c ^ 0xFFFFFFFFu;                        /* standard final flip */
}
```

**Test before trusting:** CRC-32C of the text `123456789` must be `0xE3069283`.

#### Worked code, part 2: encode and decode

```c
/* Returns the record size, or 0 if the input is not allowed. */
size_t record_encode(uint8_t *out, size_t cap, uint64_t lsn,
                     const void *payload, uint32_t len) {
    if (len == 0 || len > MAX_PAYLOAD || cap < HDR + (size_t)len) return 0;
    put_u32le(out, len);
    put_u64le(out + 8, lsn);
    memcpy(out + HDR, payload, len);
    put_u32le(out + 4, record_crc(out, len));   /* last: its inputs now exist */
    return HDR + (size_t)len;
}

typedef enum { REC_OK, REC_INCOMPLETE, REC_BAD_LENGTH,
               REC_BAD_CRC, REC_BAD_LSN } rec_status;

rec_status record_decode(const uint8_t *buf, size_t avail,
                         uint64_t want_lsn, uint32_t *len_out) {
    if (avail < HDR) return REC_INCOMPLETE;        /* header is readable? */
    uint32_t len = get_u32le(buf);
    if (len == 0 || len > MAX_PAYLOAD)             /* length is sane? */
        return REC_BAD_LENGTH;
    if (avail - HDR < len) return REC_INCOMPLETE;  /* payload is all here? */
    if (get_u32le(buf + 4) != record_crc(buf, len))
        return REC_BAD_CRC;                        /* bytes are intact? */
    if (get_u64le(buf + 8) != want_lsn)
        return REC_BAD_LSN;                        /* right record? */
    *len_out = len;                                /* payload is buf + HDR */
    return REC_OK;
}
```

The order is the point: **each check makes the next one safe or meaningful.** Bound the length before using it to read memory. Verify the CRC before believing the LSN.

```mermaid
flowchart TD
    S["Bytes at the current offset"] --> H{"16 header bytes available?"}
    H -- no --> I["INCOMPLETE"]
    H -- yes --> L{"Length from 1 to the maximum?"}
    L -- no --> BL["BAD_LENGTH"]
    L -- yes --> P{"All payload bytes available?"}
    P -- no --> I
    P -- yes --> C{"Stored CRC equals computed CRC?"}
    C -- no --> BC["BAD_CRC"]
    C -- yes --> N{"LSN equals expected LSN?"}
    N -- no --> BN["BAD_LSN"]
    N -- yes --> OK["OK: use payload"]
```

#### Worked code, part 3: append, then acknowledge

```c
int write_all(int fd, const uint8_t *p, size_t n) {
    while (n > 0) {                       /* write may take only part */
        ssize_t w = write(fd, p, n);
        if (w < 0) { if (errno == EINTR) continue; return -1; }
        p += w;
        n -= (size_t)w;
    }
    return 0;
}
```

The caller encodes, runs `write_all`, runs `fdatasync`, and only then acknowledges. If either call fails, stop the process. Appending more records after a failed one would build on a file in an unknown state. This assumes the log file and its directory entry were already made durable.

This is the partial-transfer loop from *Batching, Buffering and Partial Transfers*. The loop finishes a short write while the process lives. It cannot finish one after a crash.

#### Worked damage: apply the decoder

Start with the 23-byte record in the figure and expect LSN 42.

| Damage | Verdict | Reason |
| --- | --- | --- |
| None | `OK` | All checks pass |
| Last byte `35` → `34` (one bit) | `BAD_CRC` | Computed CRC changes from `c9dd3476` to `3bb6b775` |
| Length `07` → `06` | `BAD_CRC` | Plausible length, wrong contents |
| Only 20 bytes exist | `INCOMPLETE` | Header promises 7 payload bytes, 4 exist |
| Full size, payload all zeros | `BAD_CRC` | The length check alone would accept it |
| Intact old record with LSN 17 | `BAD_LSN` | Valid bytes, wrong place |
| All 23 bytes zero | `BAD_LENGTH` | Length 0 is forbidden |

### Faded Example

New requirement: add a 1-byte operation type (`2` means SET) between the LSN and the payload. `length` still counts payload bytes only. Encode `SET x=5` with LSN 43.

> [!question] Faded Step 1: Layout  
> Type sits at offset 16. What is the new `HDR`, where does the payload start, and how long is this record?

> [!check]- Answer & Why  
> `HDR` is 17, the payload starts at offset 17, and the record is $17 + 7 = 24$ bytes. The header grows by the width of the new field, while `length` stays 7 because its meaning did not change.
>
> 
>
```text
07 00 00 00 | 11 17 ae 75 | 2b 00 00 00 00 00 00 00 | 02 | 53 45 54 20 78 3d 35
```

> [!question] Faded Step 2: CRC coverage  
> Fill in the blank. The encoder also needs to write `out[16] = type` before this runs.
>
> 
>
```c
c = crc_feed(c, rec, 4);
c = crc_feed(c, rec + 8, ________);
```

> [!check]- Answer & Why  
> `8 + 1 + (size_t)len`: LSN, type, then payload.
>
> If you leave it as `8 + len`, the last payload byte is unprotected. Intact records still decode as `OK`, because encoder and decoder share the same mistake. Only a test that damages that last byte exposes it.

> [!question] Faded Step 3: Decoder guards  
> Fill in both guards. Then give the verdict if the type byte changes from `02` to `03`.
>
> 
>
```c
if (avail < ____) return ________;
/* read and bound len */
if (avail - ____ < len) return ________;
```

> [!check]- Answer & Why  
> Both numbers are 17 and both returns are `REC_INCOMPLETE`. With 16 in the second guard, a buffer one byte short would pass, and the CRC step would read past its end.
>
> The changed type byte gives `REC_BAD_CRC`. This relies on Step 2: a field is protected only if the CRC is fed that field.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| A record never reached the file at all | No field can report something absent | Acknowledge only after durable |
| Buggy code encodes a wrong value | CRC is computed over the wrong value: `OK` | Validate before encoding; test invariants |
| Someone edits a record and recomputes the CRC | `OK` | A CRC is not security; tampering needs a keyed cryptographic check |
| CRC starts at 0 with no final flip | 12 zero bytes give CRC 0, matching a stored 0 | Keep the standard CRC-32C settings and reject length 0 |
| LSNs restart at 1 in a reused file | An old record can carry the expected number | Never reuse LSNs |
| A reader trusts `length` for `malloc` | Damage can request gigabytes, risking an OOM kill | Bound it first |
| The format changes, such as adding `type` | Old and new readers disagree; this design has no version field | Plan format versioning before changing it |

**How strong is the CRC?** With the length field intact and records this small, CRC-32C detects every error of 1, 2 or 3 flipped bits, and every error confined to 32 consecutive bits. Other random damage slips through with a chance of about $2^{-32}$. This is strong detection, not proof. It also cannot repair anything.

**Concurrency trap.** Suppose two threads take LSNs 5 and 6, and thread 6 writes first. The reader expects 5, finds 6 and rejects it. Their `write_all` chunks could also interleave. Make LSN assignment and appending one critical section, or give both to a single writer thread.

**Performance.** The bit-by-bit CRC is written for clarity. Table-driven code, or the x86 SSE4.2 `crc32` instruction, is much faster. Profile before deciding that the CRC is your hot path.

**What the verdict does not decide.** `BAD_CRC` cannot say *why* the bytes are wrong. What recovery should do with each verdict belongs to the next unit.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Without looking above, design the record for a bank transfer: `from` (u32), `to` (u32), `cents` (u64). Use LSN 7, `from=1`, `to=2`, `cents=500`.
>
> 1. Write the three C statements that fill a 16-byte payload `p`.
> 2. Write the full record in hex, using `cc cc cc cc` for the CRC.
> 3. Give the decoder's verdict for each case:
>    - (a) The byte at offset 24 changes from `f4` to `f5`.
>    - (b) Only 30 bytes exist.
>    - (c) The byte at offset 3 changes from `00` to `40`.
>    - (d) An exact copy of record 7 sits where record 8 is expected.
>    - (e) A bug set `cents=50000` before encoding.

> [!check]- Answer & Why
>
> 
>
```c
put_u32le(p, from);
put_u32le(p + 4, to);
put_u64le(p + 8, cents);
```
>
> The record is 32 bytes. Its real CRC bytes are `ba c2 77 a5`, which you can use to test your code.
>
> 
>
```text
10 00 00 00                  length = 16
cc cc cc cc                  crc
07 00 00 00 00 00 00 00      lsn = 7
01 00 00 00                  from = 1
02 00 00 00                  to = 2
f4 01 00 00 00 00 00 00      cents = 500
```
>
> - (a) `BAD_CRC`: the payload changed.
> - (b) `INCOMPLETE`: 32 bytes are needed.
> - (c) `BAD_LENGTH`: the length becomes 1,073,741,840, over the limit, so nothing is read or allocated from it.
> - (d) `BAD_LSN`: the copy is intact but carries 7.
> - (e) `OK`: the format faithfully preserves a wrong value. Detection starts at encoding.

> [!question] Transfer: the same bytes on a socket  
> Your reactor from *Write a Reactor with Per-Connection State* now receives these records over TCP and calls `record_decode` on each connection's input buffer. What should it do on `INCOMPLETE`, and how does that differ from reading a log file after a restart? What about `BAD_LENGTH` or `BAD_CRC`? How large must the input buffer limit be?

> [!check]- Answer & Why
>
> - **`INCOMPLETE` on a socket:** keep the bytes in the connection's buffer and return to the event loop. More may arrive. If the peer closes first, the record is rejected.
> - **`INCOMPLETE` in a log after restart:** reading has reached the end of the file. Waiting will not produce the missing bytes, so this is a final verdict.
> - **`BAD_LENGTH` or `BAD_CRC` on a socket:** do not process the record. Close the connection, because you can no longer trust where the next record begins.
> - **Buffer limit:** at least `HDR + MAX_PAYLOAD`. A smaller limit means a legal large record can never become complete.
>
> **Why:** the decoder reports facts about the bytes. The caller chooses the action, based on whether more bytes can still arrive.

### Retention Anchors

**Decision triggers**

- Bytes will outlive the code that wrote them: specify every offset, width and byte order.
- A number from the file controls a read or an allocation: bound it first.
- You add a field: update the layout, header size, CRC coverage and damage tests together.

**Invariants**

- Every byte of a record is either covered by the CRC or is the CRC.
- LSNs increase by exactly 1 in file order and are never reused.
- Order of checks: header, length bound, payload present, CRC, LSN.
- Order of actions: encode, write all, make durable, acknowledge.

**Error traps**

- "It was one `write`, so it is all there or not there."
- "The struct is the format."
- "The length fits, so the record is good."
- "The CRC passed, so the value is correct."

**One-line model:** length finds the boundary, CRC tests the bytes, LSN tests the position, and none of them can reveal a record that never arrived.
