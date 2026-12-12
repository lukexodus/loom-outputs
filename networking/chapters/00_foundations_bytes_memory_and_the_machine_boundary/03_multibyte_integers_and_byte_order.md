## Multi-byte integers and byte order

### Advance Organizer

**Where this sits:** This is the third unit of the Foundations chapter. Everything later in networking, from ports and addresses to the numbers inside messages, is built from bytes, so you first need to know how a number larger than 255 is stored and sent as bytes.

**What you already have:**

- A *byte* is 8 bits, and binary and hex are two ways to write its value (ch00.it01).
- Shifts and masks pull a piece out of a bit pattern, for example `v >> 8` and `v & 0xFF` (ch00.it02).

**The problem this unit solves:** A byte holds only 0 to 255. Port numbers, addresses, and sizes are bigger, so they span several bytes. Whenever a number spans several bytes, someone must decide which byte goes first. Two computers that decide differently will read each other's numbers wrongly, and nothing will warn them.

New terms, defined as they come up:

- **Most significant byte (MSB):** the byte holding the largest place values. In hex it is the left-hand pair of digits, so in `0x01BB` the MSB is `01`.
- **Least significant byte (LSB):** the right-hand pair, which is `BB` in `0x01BB`.

> [!question] Entry Prediction  
> Computer A and computer B both want to store the 16-bit number `0x01BB` (decimal 443) in two byte slots. Computer A puts the left-hand byte (`01`) in the first slot. Computer B puts the same two bytes in the opposite order. B sends its two bytes, unchanged and in slot order, to A. A reads them the way it reads its own numbers. **Predict which number A ends up with, and whether anything signals the mistake.**
>
> > [!check]- Answer & Why  
> > A ends up with `0xBB01`, which is 47873, and nothing signals the mistake. B's slots hold `BB 01`. A reads its first slot as the left-hand byte, so it sees `BB` then `01`. Both bytes arrived intact, and only their order was misread. Any pair of bytes is a valid number, so there is no error to detect. The rest of this unit is about preventing this silent failure.

### Concrete-to-Abstract Model

**Concrete case.** A web server listens on port 443. A *port* is a 16-bit number that tells a computer which program on it should receive an incoming message. Since $443 = 1 \cdot 256 + 187$, it needs two bytes: `01` and `BB`.

**Two layouts exist for those two bytes:**

| Name | Rule | Byte sequence for `0x01BB` |
| --- | --- | --- |
| **Big-endian** | MSB in the first slot | `01 BB` |
| **Little-endian** | LSB in the first slot | `BB 01` |

For 32 bits the rule is the same. The IPv4 address 192.168.1.10 is a 32-bit number naming a machine. Its four decimal parts are the four bytes `C0 A8 01 0A` in hex, so the number is `0xC0A8010A`.

| Name | Byte sequence for `0xC0A8010A` |
| --- | --- |
| Big-endian | `C0 A8 01 0A` |
| Little-endian | `0A 01 A8 C0` |

**Which layout do real machines use?** Neither is more correct, since it is a convention. Most laptops, servers, and phones today are little-endian, and some systems are big-endian. Check your own machine in a terminal:

```bash
python3 -c "import sys; print(sys.byteorder)"
```

**Network byte order.** Internet protocols settled the disagreement by agreeing on one order for the wire: **network byte order is big-endian**. The *wire* here means the bytes in transit between machines. Your *host* is the machine your code runs on, which uses its own native order. Dotted addresses like `192.168.1.10` already list bytes in wire order, first byte first.

Four standard functions convert at that boundary:

| Function | Meaning |
| --- | --- |
| `htons` | host to network, 16-bit |
| `htonl` | host to network, 32-bit |
| `ntohs` | network to host, 16-bit |
| `ntohl` | network to host, 32-bit |

On a big-endian host they change nothing. On a little-endian host they reverse the byte order. Code that always calls them works on both.

```mermaid
flowchart LR
  subgraph S["Sender: little-endian host"]
    S1["Number 443 = 0x01BB"] --> S2["Native layout: BB 01"]
  end
  S2 -->|"htons: reorder to network order"| W["On the wire: 01 BB"]
  W -->|"ntohs: no reorder needed, orders match"| R2
  subgraph R["Receiver: big-endian host"]
    R2["Native layout: 01 BB"] --> R1["Number 443 = 0x01BB"]
  end
```

**Invariant:** The *number* is the same everywhere, and only its *byte layout* varies by machine. The wire order is fixed by agreement, so each side converts between its own layout and that order.

**Try it.** Python lets you choose the order explicitly. `xxd -g1` prints a *hex dump*, a text listing of bytes in their stored order with a space between each byte. Ignore the counter at the start of each line and the text at the right edge.

```bash
python3 -c "import sys; sys.stdout.buffer.write((443).to_bytes(2,'big'))" | xxd -g1
python3 -c "import sys; sys.stdout.buffer.write((443).to_bytes(2,'little'))" | xxd -g1
```

The first prints `01 bb` and the second prints `bb 01`. Reading a dump left to right gives the byte sequence in order. Which number it means depends on the order you assume.

### Worked -> Faded Practice + Misconception Repair

**Worked example: write port 443 in both orders, then read it back.**

| Step | Action | Why |
| --- | --- | --- |
| 1 | $443 >> 8 = 1$, so the high byte is `0x01`. | A right shift by 8 discards the low byte and leaves the high byte. |
| 2 | $443 \mathbin{\&} \texttt{0xFF} = 187 = \texttt{0xBB}$, so the low byte is `0xBB`. | The mask keeps only the low 8 bits. |
| 3 | MSB = `01`, LSB = `BB`. | Naming them fixes which byte is which before any ordering decision. |
| 4 | Big-endian: `01 BB`. Little-endian: `BB 01`. | Big-endian puts the MSB first, and little-endian puts the LSB first. |
| 5 | Read `BB 01` as little-endian: the first byte is the LSB, so the value is `0x01BB` = 443. Read it as big-endian: the first byte is the MSB, so the value is `0xBB01` = 47873. | The same two bytes give different numbers under different assumptions, and this is the silent failure from the Entry Prediction. |

**Faded step.** Do this for port 8080.

> [!question] Faded Practice  
> Port 8080. Steps 1 to 3 are done: $8080 >> 8 = 31 = \texttt{0x1F}$ and $8080 \mathbin{\&} \texttt{0xFF} = 144 = \texttt{0x90}$, so MSB = `1F` and LSB = `90`. Complete steps 4 and 5. (a) Write the big-endian and little-endian byte sequences. (b) If bytes sent in little-endian order are misread as big-endian, what number results?
>
> > [!check]- Answer & Why  
> > (a) Big-endian is `1F 90`, and little-endian is `90 1F`. The MSB goes first in big-endian and the LSB goes first in little-endian. (b) The misreading takes the first byte `90` as the MSB, giving `0x901F` = $144 \cdot 256 + 31 = 36895$. The intended value was 8080. A reader on the wrong port would never reach the right program.

**Misconception 1: "Endianness reverses the bits inside each byte."**

It reverses the *order of the bytes*. Each byte's internal bit pattern is untouched.

|  | Bytes in order | Bits of the first byte |
| --- | --- | --- |
| Big-endian `0x1234` | `12 34` | `12` = `0001 0010` |
| Little-endian `0x1234` | `34 12` | `12` is the second byte, still `0001 0010` |

If bits were reversed, `12` would become `0100 1000` = `48`. That never happens. Byte order and bit order are separate things.

**Misconception 2: "Machines with different byte orders can exchange raw integers."**

They can send the bytes, but they cannot recover the number unless both sides agree on a wire order. Sending each side's native layout unchanged gives the 443 to 47873 and 8080 to 36895 failures above. The fix is to convert to network byte order on send and back on receive.

**A subtlety.** On a little-endian host, `htons(443)` returns the number `0xBB01`. Check it:

```bash
python3 -c "import socket; print(hex(socket.htons(443)))"
```

That looks scrambled, but it is intentional. The function returns a number whose *native memory layout* is `01 BB`, which is exactly the wire order. Do not do arithmetic on a value after `htons`. Treat it as "bytes ready to send".

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part 1 (causal explanation).** In your own words, explain why a little-endian sender and a big-endian receiver misread each other's raw 16-bit numbers even when every byte arrives intact. Also say what network byte order does to prevent this.
>
> **Part 2 (novel application).** A hex dump of four bytes received from the network shows `c0 a8 00 07`. These bytes are an IPv4 address in network byte order. (a) What is the dotted address? (b) What 32-bit number does the address represent? (c) What number would a little-endian program get if it reinterpreted those four bytes as its own native 32-bit integer without converting?
>
> > [!check]- Answer & Why  
> > **Part 1.** The number is the same on both machines, but the order of its bytes in storage differs. The sender emits bytes in its native slot order, and the receiver assigns place values assuming its own order, so the bytes get the wrong place values. Any byte pair is a valid number, so no error appears. Network byte order fixes one order for the wire, big-endian, so each side converts between its native layout and that order, and the number is recovered exactly.
> >
> > **Part 2.**  
> > (a) The bytes are in network order, first byte first, so the address is `c0`=192, `a8`=168, `00`=0, `07`=7, giving **192.168.0.7**.  
> > (b) Reading big-endian, the number is `0xC0A80007` = $3221225472 + 11010048 + 0 + 7 = 3232235527$.  
> > (c) A little-endian program treats the first byte as the LSB, so the bytes `c0 a8 00 07` become `0x0700A8C0` = $117440512 + 43008 + 192 = 117483712$. This is the wrong number, and `ntohl` is what recovers 3232235527.

### Retention Anchors

**Core primitives**

- A multi-byte integer is stored as an ordered sequence of bytes, with the MSB holding the largest place values and the LSB the smallest.
- **Big-endian** puts the MSB first (`0x01BB` is `01 BB`). **Little-endian** puts the LSB first (`BB 01`).
- **Network byte order** is big-endian. `htons`/`htonl` convert host to network, and `ntohs`/`ntohl` convert network to host. The `s` versions are for 16 bits and the `l` versions for 32 bits.
- Dotted addresses and port values read from a hex dump are in wire order, first byte first.

**Causal edges**

- Different machines choose different layouts, so raw integers sent between them get the wrong place values, and the wrong number arrives with no error.
- A fixed wire order means each side only needs to convert at its own boundary, and neither side needs to know the other's order.
- Endianness changes *byte order*, not *bit order*, so a byte such as `0x12` is identical in both layouts.

**Boundary conditions**

- A single byte has no order, so nothing needs converting for 8-bit values.
- On a big-endian host the conversion functions change nothing. Call them anyway so the code stays portable.
- A value after `htons`/`htonl` is "bytes ready to send", not a number for arithmetic.
- A hex dump alone does not say which order was intended. You have to know the convention in use, and on the network it is big-endian.
