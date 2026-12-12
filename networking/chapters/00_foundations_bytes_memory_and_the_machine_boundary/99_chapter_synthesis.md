## Chapter 0 Synthesis: Foundations: Bytes, Memory, and the Machine Boundary

Everything in this chapter rests on one idea: **a network carries only bytes, and the meaning of those bytes comes from agreements** about order, layout, text, framing, timing, and behavior. A program reaches those bytes only through the kernel's doorway. The practice below mixes the units on purpose, so you learn to recognize which idea a situation calls for, not just apply the idea you just read about.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Bits, bytes, bases<br/>n bits = 2^n patterns"]
    B["Bitwise ops and masks<br/>AND keep, OR set, XOR flip"]
    C["Multi-byte integers<br/>byte order, network = big-endian"]
    D["Buffers and header layouts<br/>fields at offsets, payload last"]
    E["Text as bytes<br/>encoding table, UTF-8 varies in length"]
    F["Framing<br/>delimiter, length prefix, fixed size"]
    G["Processes and system calls<br/>kernel copies bytes, return value is truth"]
    H["Units, rates, delay<br/>time = amount / rate"]
    I["State machines<br/>state + event gives action + next state"]
    J["Abstraction and contracts<br/>needs, promises, silences"]
    K["Clock arithmetic and one-way operations<br/>mod wraps, reverse search is huge"]

    A -->|"fields smaller than a byte"| B
    A -->|"more than 8 bits"| C
    B -->|"extract fields by shift and mask"| D
    C -->|"wire order of multi-byte fields"| D
    A -->|"bytes need meaning"| E
    D -->|"length field tells where payload ends"| F
    E -->|"length counts bytes, not characters"| F
    F -->|"buffers you read and write"| G
    G -->|"reads split and merge"| I
    H -->|"timeouts need real durations"| I
    B -->|"seq bit flipped with XOR"| I
    A -->|"fixed width wraps at 2^n"| K
    H -->|"search time = guesses / rate"| K
    C -.->|"byte order leaks"| J
    G -.->|"partial writes leak"| J
    H -.->|"timing leaks"| J
    I -.->|"failure windows leak"| J
```

How to read the map: solid arrows mean "this idea is needed to understand that one." Dotted arrows go to **contracts**, because the three questions from that unit (what does it need, what does it promise, where is it silent?) apply to every other box.

### Side-by-Side Discrimination Table

| Confusable pair | Reach for the first when… | Reach for the second when… | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **AND vs OR vs XOR** | AND: keep some positions and discard the rest, or read a field. OR: force positions to 1. | XOR: flip positions and be able to undo it (`a XOR k XOR k = a`). | Using OR to "flip" can only turn bits on. Using AND to "set" erases bits. `1 XOR 1` is 0, not 1. |
| **Big-endian vs little-endian** | Big-endian: anything on the wire (network byte order). `0x01BB` is `01 BB`. | Little-endian: a host's own memory on many machines. `0x01BB` is `BB 01`. | The wrong number arrives with no error. Port 443 becomes 47,873. Fix it with `htons`/`htonl` on send and `ntohs`/`ntohl` on receive. |
| **Count vs largest value ($2^n$ vs $2^n-1$)** | $2^n$: how many patterns n bits can make. | $2^n - 1$: the largest number they can hold when counting from 0. | Off-by-one errors, such as thinking 8 bits can hold 256. |
| **Address vs offset** | Offset: a position inside one buffer, counted from 0. The 3rd byte is offset 2. | Address: a position in the whole memory, equal to buffer start + offset. | Reading the wrong byte, or mixing numbers that are only meaningful inside one buffer with numbers that are global. |
| **Delimiter vs length prefix vs fixed size** | Delimiter: text with a byte that data never contains, or that you can escape. | Length prefix: arbitrary data, because the receiver counts instead of scanning. Fixed size: every message is the same size. | A delimiter inside data splits one message in two. A corrupted length damages everything after it. Fixed size wastes padding and cannot carry anything larger than N. |
| **Bytes vs characters** | Bytes: lengths on the wire, offsets, and framing. | Characters: what a human reads, and only after decoding with the agreed encoding. | In UTF-8, `°` is 1 character but 2 bytes. A length field that counts characters cuts the message short. |
| **Mbit/s vs MB/s; transmission vs propagation** | Mbit/s (bits): link rates. Transmission delay = bits ÷ rate: how long to put the data on the wire. | MB/s (bytes): file sizes and disk rates. Propagation delay = distance ÷ signal speed: how long one bit takes to travel. | An 8× error from mixing bits and bytes. Upgrading the link rate does not shorten propagation, because it does not make the signal travel faster. |
| **File descriptor vs file; request vs return value** | Descriptor: a small integer naming a kernel-held record, with a position and a target. | The return value of the system call: what actually happened. | Assuming a descriptor is the file, or that a `write` of 3,000,000 bytes wrote 3,000,000 bytes. |
| **State vs event (and TIMEOUT)** | State: the machine's memory of its history. | Event: something that just happened, including silence, which a timer turns into TIMEOUT. | With no TIMEOUT row, one lost message leaves the sender stuck in WAITING forever. Blank cells are undecided behavior. |
| **Interface vs contract; hidden vs unobservable** | Interface: what you can call. | Contract: what it needs, promises, and does not promise. | "Reliable" does not mean fast or failure-free. A hidden detail such as byte order, timing, or a failure window still shows through. |
| **XOR vs modular exponentiation; one-way vs secret** | XOR: reversible with the same key. | $g^x \bmod p$: cheap forward, with no known shortcut backward at large sizes. | Treating a one-way operation as undoable by repeating it. Also, "one-way" does not mean "secret": the algorithm is public, and only the inversion is infeasible. |

### Interleaved Practice Set

**Problem 1: A stream arrives in pieces.** A receiver's buffer starts at address `0x1000`. Each message is a 2-byte big-endian length followed by that many bytes of ASCII text. The bytes received so far are:

`00 05 48 65 6C 6C 6F 00 03 68 69`

> [!question]  
> (a) What complete message can the receiver emit, and what does it say?  
> (b) What is the address of the second message's length field?  
> (c) What should the receiver do with the leftover bytes?  
> (d) What would go wrong if the receiver (mistakenly) read the first length in little-endian order?

> [!check]- Answer & Why  
> (a) `00 05` read big-endian is 5. The next 5 bytes are `48 65 6C 6C 6F`, which is the ASCII text "Hello". The first message occupies offsets 0–6 (2 header bytes + 5 payload bytes).
>
> (b) The second message starts at offset 7, so its address is $\texttt{0x1000} + 7 = \texttt{0x1007}$.
>
> (c) The second length is `00 03`, so 3 payload bytes are expected, but only `68 69` ("hi") has arrived. The receiver should **keep these 4 bytes in the buffer, emit nothing, and wait for more**. Reads split messages arbitrarily, so a receiver emits only complete messages.
>
> (d) `00 05` read little-endian is `0x0500` = 1,280. The receiver would wait for 1,280 payload bytes and stall, with no error to warn it.
>
> *Units used: byte order, offsets and addresses, framing, text as bytes.*

**Problem 2: One byte, three fields, one bit that flips.** A frame's first byte is `0xB6`. Bits 7–5 are the message *type*. Bits 4–1 are the *channel*. Bit 0 is the *seq* bit. A sender is in WAITING, having sent this frame.

> [!question]  
> (a) Write `0xB6` in binary, then extract *type*, *channel*, and *seq* as numbers. Give the mask and shift for *channel*.  
> (b) A fresh ACK arrives. What first byte does the sender use for its next frame, and what operation produces it?  
> (c) Instead, the timer fires. What does the sender send, and why does the table need a TIMEOUT row?

> [!check]- Answer & Why  
> (a) `0xB6` = `1011 0110` (bits 7 to 0: 1,0,1,1,0,1,1,0).
>
> - *type* = bits 7–5 = `101` = 5.
> - *channel* = bits 4–1 = `1011` = 11. The mask has 1s at positions 4, 3, 2, 1, so it is `0001 1110` = `0x1E`. $(\texttt{0xB6} \text{ AND } \texttt{0x1E}) = \texttt{0x16}$ (22), and the shift is 1 (the field's lowest bit position), so $22 \gg 1 = 11$.
> - *seq* = bit 0 = 0.
>
> (b) Flip *seq* with XOR: $\texttt{0xB6} \oplus \texttt{0x01} = \texttt{0xB7}$. The other fields are untouched because the mask has 0s there. XOR is also self-undoing, so the same flip restores the old value.
>
> (c) On TIMEOUT it resends the **same** byte `0xB6`, with *seq* unchanged. The receiver can then tell a retransmission from a new frame. Without a TIMEOUT row, a lost frame or ACK would leave the sender in WAITING forever, because silence would be an event the table never handles.
>
> *Units used: binary, masks and shifts, XOR, state machines.*

**Problem 3: "Send the whole file."** A program calls `write` once on a socket, asking to send a 3 MB file (3,000,000 bytes). The link runs at 100 Mbit/s over 2,000 km of fibre, with signals at about $2 \times 10^8$ m/s. Assume the advertised rate is the rate you actually get, and ignore protocol overhead.

> [!question]  
> (a) How long does it take to put all the bits on the wire?  
> (b) About how long after the first bit leaves does the last bit arrive?  
> (c) What happens to (b) if the link is upgraded to 1 Gbit/s?  
> (d) `write` returns 65,536. What does that mean, and what should the code do next?  
> (e) The connection is described as "reliable". Does that promise your answer to (b)?

> [!check]- Answer & Why  
> (a) 3,000,000 bytes × 8 = 24,000,000 bits. $24{,}000{,}000 \div 100{,}000{,}000 = 0.24$ s.
>
> (b) Propagation: $2 \times 10^6 \text{ m} \div 2 \times 10^8 \text{ m/s} = 0.01$ s. The last bit leaves at 0.24 s and travels 0.01 s, so it arrives about **0.25 s** after the first bit left.
>
> (c) Transmission falls to 0.024 s, but propagation stays 0.01 s, so the total is about 0.034 s. A faster link puts bits on the wire faster. It does not make the signal travel faster.
>
> (d) The kernel accepted only 65,536 bytes. The return value reports what actually happened, not what was requested. The remaining $3{,}000{,}000 - 65{,}536 = 2{,}934{,}464$ bytes still need sending, so the code must loop: call `write` again on the unsent remainder until everything is accepted.
>
> (e) No. "Reliable" promises that the bytes arrive intact and in order, if they arrive. It is silent on how fast. The 0.25 s is a best-case estimate, and real throughput is usually lower than the advertised rate.
>
> *Units used: unit and delay arithmetic, system calls and return values, contracts.*

**Problem 4: Wrap-around and one-way.** A protocol uses a 16-bit sequence counter, sent in network byte order, that is currently `0xFFFE` on a little-endian host. Separately, an attacker must find a 40-bit exponent $x$ from the public value $g^x \bmod p$ by trying every candidate, at $10^9$ guesses per second.

> [!question]  
> (a) What 2 bytes go on the wire for the next three packets?  
> (b) What arithmetic operation explains the third value?  
> (c) How long does the worst-case search take? What if the exponent were 64 bits?  
> (d) Why can't the attacker just "repeat the operation with the key" to undo it, as with XOR?

> [!check]- Answer & Why  
> (a) The counter goes `0xFFFE`, `0xFFFF`, then `0x0000`. In wire (big-endian) order, the bytes are `FF FE`, then `FF FF`, then `00 00`. The host's own memory layout (`FE FF` for the first) is hidden by `htons`.
>
> (b) $(\texttt{0xFFFF} + 1) \bmod 2^{16} = 0$. Sixteen bits hold $2^{16} = 65{,}536$ patterns, with a largest value of 65,535, so the counter wraps like a clock.
>
> (c) $2^{40} \approx 1.1 \times 10^{12}$ guesses, and $1.1 \times 10^{12} \div 10^9 \approx 1{,}100$ s, which is about 18 minutes. Each added bit doubles the work. For 64 bits, $2^{64} \approx 1.8 \times 10^{19}$ guesses ÷ $10^9$ gives about $1.8 \times 10^{10}$ s, roughly 580 years. This is the same *time = amount ÷ rate* equation as delay arithmetic, with guesses in place of bits.
>
> (d) XOR has a key that exactly cancels it. Modular exponentiation has no such key, and no known shortcut for the reverse direction at large sizes. That hardness is believed, not proven. Note that the algorithm is public, so "one-way" does not mean "secret".
>
> *Units used: byte order, bit width and $2^n$, modular arithmetic, delay arithmetic.*

### Novel Transfer Challenge

A greenhouse has sensors that send readings to a gateway over a slow serial radio link: **9,600 bit/s**, about 300 m, with signals at $2 \times 10^8$ m/s. It is a byte stream, with no message boundaries. Each frame is:

- **Byte 0:** bits 7–6 = message *type*, bits 5–1 = *sensor id*, bit 0 = *seq*.
- **Bytes 1–2:** payload length in **bytes**, big-endian.
- **Payload:** UTF-8 text.

The gateway's reads return these pieces, in this order:

- Read 1: `5B 00 05 32 31`
- Read 2: `C2 B0 43 5A 00 02 4F`
- Read 3: `4B`

> [!question]  
> (a) After each read, what does the gateway emit and what does it hold in its buffer? Decode each emitted frame's *type*, *sensor id*, *seq*, and text.  
> (b) The first payload has 4 characters. Why does the length field say 5?  
> (c) The sensor uses stop-and-wait with the *seq* bit. It sent byte 0 as `0x5B` and gets a fresh ACK. What is byte 0 of its next frame, and how is it computed? What does it send if the timer fires first?  
> (d) A frame is 8 bytes. How long does it take to transmit, and how long does the signal take to travel? Is a 1 ms timeout sensible?  
> (e) The gateway's designer says "the byte stream is reliable." Name one thing that promise does not cover, and what the gateway should do about it.

> [!check]- Answer & Why  
> (a) First decode byte 0 of each frame: `0x5B` = `0101 1011`, so *type* = `01` = 1, *sensor id* = bits 5–1 = `01101` = 13, *seq* = 1.
>
> - **Read 1** (5 bytes): the header says the payload length is 5, but only 2 payload bytes (`32 31`) are here. A complete frame needs 8 bytes, so **emit nothing, hold all 5 bytes**.
> - **Read 2** (7 more bytes): the buffer has 12 bytes. The first 8 form a complete frame, so **emit frame 1**: type 1, sensor 13, seq 1, payload `32 31 C2 B0 43` = "21°C" (`C2 B0` is the 2-byte UTF-8 encoding of `°`). **Hold the 4 leftover bytes** `5A 00 02 4F`. That header (`0x5A` = `0101 1010`: type 1, sensor 13, seq 0) wants 2 payload bytes, and only 1 has arrived.
> - **Read 3**: `4B` completes the frame. **Emit frame 2**: type 1, sensor 13, seq 0, payload `4F 4B` = "OK".
>
> (b) UTF-8 characters vary in length, and `°` takes 2 bytes. The stream carries bytes and the receiver counts bytes, so a length field always counts bytes, never characters: 2 + 1 + 1 + 1 = 5 bytes for 4 characters.
>
> (c) After a fresh ACK, the sender flips *seq* with XOR: $\texttt{0x5B} \oplus \texttt{0x01} = \texttt{0x5A}$, which is the first byte of frame 2. On TIMEOUT it resends `0x5B` unchanged, so the gateway can recognize a duplicate and a stale ACK can be told apart from a fresh one.
>
> (d) 8 bytes × 8 = 64 bits, and $64 \div 9{,}600 \approx 6.7$ ms to transmit. Propagation is $300 \div (2 \times 10^8) = 1.5\ \mu\text{s}$, which is negligible. The slow rate dominates, not distance. A 1 ms timeout would fire before the frame has even finished leaving the sensor, causing needless retransmissions. A sensible timeout must exceed the send time plus the ACK's return time plus processing, so tens of milliseconds is more reasonable.
>
> (e) Several answers are valid. For example, the contract says nothing about **timing** (see (d)), nor about what happens if a **length field is corrupted**: the gateway would misparse every later frame in the stream, because the framing depends on that field being right. A defensive gateway should also treat loss, duplicates, and timeouts as ordinary events with their own table rows, and should check that each length is plausible before waiting on it.
>
> *Units used: masks and shifts, byte order, text as bytes, framing and buffering, state machines with XOR, unit and delay arithmetic, contracts.*
