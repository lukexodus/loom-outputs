## Text as bytes and the framing problem

### Advance Organizer

**Where this sits.** This is the last unit of the foundations chapter on bytes. The previous unit showed memory as numbered byte slots, where a *buffer* is a run of those slots and a *header* is named fields at fixed offsets followed by a variable-length payload. This unit asks what happens when the bytes are *text*, and when many messages are poured into one continuous stream of bytes.

**The problem it solves.** A byte is only a number from 0 to 255. Nothing inside a byte says "I am the letter A" or "I am the last byte of this message." Two things must be *agreed in advance*:

1. **Meaning:** which number stands for which character (an *encoding*).
2. **Boundaries:** where one message stops and the next starts (*framing*).

Without both, a receiver holding a pile of bytes cannot interpret them.

> [!question] Entry Prediction  
> A sender transmits the text `HELLO` in one send, then immediately transmits `WORLD` in a second send. The connection delivers bytes in order but is a plain *byte stream*. Predict: can the receiver, looking only at the bytes it gets, tell that there were two sends? Commit to yes or no and a reason before opening the answer.

> [!check]- Answer & Why  
> **No.** The receiver gets `48 45 4C 4C 4F 57 4F 52 4C 44`. That is byte-for-byte what a single send of `HELLOWORLD` would produce. A stream carries only the bytes, in order. The *act of sending* leaves no mark in them. Any boundary the receiver needs must be written into the bytes themselves. The rest of this unit is about how.

---

### Concrete-to-Abstract Model

**Concrete: text as numbers.** *ASCII* is an agreed table assigning numbers 0–127 to characters. Since $2^7 = 128$, each code fits in one byte, with the top bit always 0.

| Character | Decimal | Hex | Binary |
| --- | --- | --- | --- |
| `A` | 65 | `41` | `0100 0001` |
| `a` | 97 | `61` | `0110 0001` |
| `0` | 48 | `30` | `0011 0000` |
| space | 32 | `20` | `0010 0000` |
| LF (line feed, "newline") | 10 | `0A` | `0000 1010` |
| CR (carriage return) | 13 | `0D` | `0000 1101` |

Notice `A` and `a` differ only in bit 5 (value `0x20`). XOR with `0x20` flips the case: $\texttt{0x41} \oplus \texttt{0x20} = \texttt{0x61}$. This is the same toggle trick from earlier. LF and CR are *control characters*. They are not printed. They act as line-ending marks, and that makes them useful as delimiters.

**UTF-8: more characters, same bytes.** ASCII has no room for `é` or `€`. *UTF-8* extends it: each character has a number (its *code point*), and UTF-8 spells that number as 1 to 4 bytes. Every byte after the first is a *continuation byte* that begins `10`.

| Code point range | Bytes | Bit pattern (x = payload bits) |
| --- | --- | --- |
| 0 – 127 ($2^7$) | 1 | `0xxxxxxx` |
| 128 – 2047 ($2^{11}$) | 2 | `110xxxxx 10xxxxxx` |
| 2048 – 65535 ($2^{16}$) | 3 | `1110xxxx 10xxxxxx 10xxxxxx` |
| 65536 and up | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

Plain ASCII text is therefore already valid UTF-8. Also, every byte of a multi-byte character is `0x80` or higher. So the LF byte `0A` can never appear *inside* another character. That fact is used below.

**Invariant.** A string in memory or on a wire is *bytes plus an agreed encoding*. "Number of characters" and "number of bytes" are different quantities.

---

### Framing: three ways to mark where a message ends

```mermaid
flowchart LR
  S1["send 1: 48 45 4C 4C 4F"] --> B["byte stream: 48 45 4C 4C 4F 57 4F 52 4C 44"]
  S2["send 2: 57 4F 52 4C 44"] --> B
  B --> R1["read 1: 48 45 4C"]
  B --> R2["read 2: 4C 4F 57 4F 52 4C 44"]
  B -.->|"send boundary is not in the stream"| X["receiver needs a framing rule"]
```

The receiver's *reads* take whatever bytes have arrived so far. One send can be split across several reads, and several sends can be merged into one read. Send and read boundaries are unrelated. A *framing rule* is a way to encode the message boundary in the bytes:

| Scheme | Rule | Cost |
| --- | --- | --- |
| **Delimiter** | A reserved byte (or pair) ends each message. LF (`0A`) alone, or CRLF (`0D 0A`) as a two-byte pair. | Data must never contain the delimiter, or must be *escaped* (see below). |
| **Length prefix** | A fixed-width length field comes first, then that many payload bytes. | Needs a fixed-width header field; a wrong length corrupts everything after it. |
| **Fixed size** | Every message is exactly $N$ bytes (short ones padded). | Wastes space and caps the maximum message size. |

Each scheme answers the same question, "given the bytes so far, where is the next boundary?", but by a different method. Delimiters *scan*. Length prefixes *count*. Fixed size *divides*.

---

### Worked -> Faded Practice + Misconception Repair

**Worked example A: hand-encoding `é` in UTF-8.**

1. **Find the number.** `é` has code point 233 (written U+00E9).
2. **Pick the row.** $128 \le 233 < 2048$, so it needs the 2-byte pattern `110xxxxx 10xxxxxx`, which holds $5 + 6 = 11$ payload bits.
3. **Write 233 in binary.** $233 = 128+64+32+8+1 = \texttt{11101001}$. Pad to 11 bits: `00011101001`.
4. **Split 5 + 6.** `00011` and `101001`.
5. **Insert into the pattern.** `110`+`00011` = `11000011` = `C3`. `10`+`101001` = `10101001` = `A9`.

Result: `é` = `C3 A9`. Two bytes for one character. You can verify it in a terminal with `printf 'é' | xxd` (or `hexdump -C`).

> [!question] Faded Step: UTF-8 decode  
> Bytes `C3 B1` arrive. Step 1 is done for you: `C3` = `110 00011`, so its payload bits are `00011`. Finish it: (a) what are the payload bits of `B1`? (b) what 11-bit number results, and what is it in decimal?

> [!check]- Answer & Why  
> (a) `B1` = `1011 0001` = `10` + `110001`, so the payload bits are `110001`. (b) Concatenate: `00011` + `110001` = `00011110001` = $128+64+32+16+1 = 241$. That is `ñ`. Stripping the fixed prefixes (`110`, `10`) and joining what remains is the whole decoding rule. The prefixes exist so a decoder can tell a first byte from a continuation byte.

**Worked example B: length-prefixed framing.** Stream (1-byte length, then payload):

`02 48 49 03 59 4F 55 02 4F 4B`

| Offset | Action | Result |
| --- | --- | --- |
| 0 | read length `02` | payload is offsets 1–2: `48 49` = `HI` |
| 3 | next length `03` | payload offsets 4–6: `59 4F 55` = `YOU` |
| 7 | next length `02` | payload offsets 8–9: `4F 4B` = `OK` |
| 10 | equals buffer end | stop |

A longer message needs a wider length field, which is a multi-byte integer. A 2-byte length in network byte order (big-endian) reads `01 00` as 256, whereas little-endian would read it as 1.

**Worked example C: delimiter framing across split reads.** Messages `HI`, `YOU`, `OK`, each ended by LF. The stream is cut into reads at arbitrary points:

| Step | Receiver buffer after appending | Scan for `0A` | Emit | Keep |
| --- | --- | --- | --- | --- |
| read 1: `48 49 0A 59 4F` | `48 49 0A 59 4F` | at offset 2 | `HI` | `59 4F` |
| read 2: `55 0A 4F 4B 0A` | `59 4F 55 0A 4F 4B 0A` | at offsets 3, 6 | `YOU`, `OK` | empty |

The receiver *accumulates* bytes and only emits when it sees a complete message. A leftover partial message waits for the next read.

**Escaping.** If the data may contain the delimiter, the receiver would cut the message early. The fix is an *escape byte*: here backslash (`5C`) means "the next byte is special." The rule is `5C 6E` ("\n") stands for a literal LF, and `5C 5C` stands for a literal backslash. The backslash needs its own escape, or the receiver could not tell data from code. So the data `A`, LF, `B` is sent as `41 5C 6E 42 0A`, where only the final `0A` is a true delimiter. Because LF never occurs inside UTF-8 multi-byte characters, scanning for `0A` in UTF-8 text never cuts a character in half.

**Misconception repair.**

> [!question] Misconception Check  
> (1) "If I send a message in one go, the receiver gets it in one read." (2) "A string is a sequence of characters, so `é` is one unit of storage." Refute each using bytes from this unit.

> [!check]- Answer & Why  
> (1) **False.** The stream keeps only byte order. Example C showed one message (`YOU`) split across two reads, and two messages (`YOU`, `OK`) arriving together in one buffer. Message boundaries exist only if the framing rule puts them in the bytes. (2) **False.** Stored bytes are numbers. `C3 A9` is two bytes that mean `é` *only under UTF-8*. A different agreed table (for example Latin-1, one byte per character) would read the same two bytes as two characters. The characters appear only after the sender and receiver agree on an encoding. Length prefixes therefore count *bytes*: `é` counts as 2.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part 1 (explain).** Why can a receiver of a bare byte stream never recover message boundaries from the bytes alone, however carefully it reads?
>
> **Part 2 (apply).** A sender uses a 1-byte length prefix and sends the UTF-8 text `café`. (a) What length byte, in hex, is correct? (b) Suppose the sender mistakenly counts characters (`04`). Trace what the receiver does with the bytes after the 4th.
>
> **Part 3 (apply).** Under the LF-delimiter-plus-backslash-escape rule above, write the hex bytes (including the final delimiter) for the message `a\b`, meaning `a`, backslash, `b`.

> [!check]- Answer & Why  
> **Part 1.** The stream holds only byte values, and every byte value (even `0A`) can also be ordinary data. Send and read events leave no mark in the bytes, so the same byte sequence can come from many different sequences of sends. Only a rule agreed in advance and encoded in the bytes (delimiter, length, or fixed size) tells the receiver where a message ends.
>
> **Part 2.** (a) `c`=`63`, `a`=`61`, `f`=`66`, `é`=`C3 A9`: five bytes, so the frame is `05 63 61 66 C3 A9`. (b) With `04` the receiver takes `63 61 66 C3` and stops, leaving `A9` behind. It then reads `A9` (decimal 169) as the *next length* and tries to take 169 bytes, so every later message is misparsed. Meanwhile `63 61 66 C3` is an incomplete character. The error comes from counting characters when the framing counts bytes.
>
> **Part 3.** `a` = `61`, backslash = `5C` (escaped as `5C 5C`), `b` = `62`, then the true delimiter `0A`: `61 5C 5C 62 0A`. Doubling the backslash lets the receiver tell "escape start" from "literal backslash." Without it, `5C 62` would be ambiguous.

---

### Retention Anchors

**Core primitives**

- Byte = number 0–255. Encoding = agreed table from characters to bytes. ASCII: 1 byte each, codes 0–127. UTF-8: 1–4 bytes, ASCII-compatible, continuation bytes start `10`.
- LF = `0A`, CR = `0D`, CRLF = `0D 0A`. `A` ⊕ `0x20` = `a`.
- Framing schemes: delimiter (scan), length prefix (count, a fixed-width header field), fixed size (divide).
- Escape byte: marks the next byte as data, and must itself be escapable.

**Causal edges**

- Stream carries only bytes in order → send boundaries are lost → framing must be written into the bytes.
- Reads split and merge arbitrarily → receiver must accumulate in a buffer and emit only complete messages.
- Data may contain the delimiter → escape it; or avoid scanning by using a length prefix.
- UTF-8 characters vary in byte length → length fields count bytes, never characters.
- Multi-byte length fields reuse byte order: big-endian `01 00` = 256 (spiral to ch00.it03).

**Boundary conditions**

- Delimiters work only if data cannot contain them unescaped. LF is safe inside UTF-8 text, because continuation bytes are all ≥ `0x80`.
- A corrupted length field damages every later message in the stream.
- Fixed size wastes padding and cannot carry a message larger than $N$.
- Same bytes under a different encoding give different text.

**Next:** ch00.it06 moves from these byte buffers to how a running program actually reaches the machine to read and write them.
