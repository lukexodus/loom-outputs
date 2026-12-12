## Detecting corrupted frames: parity, checksums, and CRC

### Advance Organizer

**Goal.** By the end you can do three things:

1. Compute a toy CRC by hand using XOR long division.
2. Verify a received frame by checking that the remainder is zero.
3. Predict what an Ethernet receiver does with a frame that fails the check: it drops the frame silently, and the loss shows up only as an interface counter and as retransmissions from a higher layer.

**Prerequisites (one-line refreshers).**

- *Ethernet frame anatomy (ch03.it02):* a frame is a header (destination MAC, source MAC, EtherType) followed by a payload.
- *Bitwise operations (ch00.it02):* XOR flips a bit wherever the other operand has a 1, so $a \oplus k \oplus k = a$.

We need the XOR refresher first because every step of CRC arithmetic is built from it.

**New terms (three):** *error detection vs error correction*, *frame check sequence (FCS)*, and *CRC*.

**When this applies.** Use it whenever you ask "did these bits arrive as sent?" That covers reading an interface's CRC error counter and explaining why a flaky cable produces slowness rather than error messages.

**Default taken.** To keep hand computation short, the toy examples use a 6-bit message and a 3-bit remainder. Real Ethernet uses a 32-bit remainder with the same method.

> [!question] Entry Prediction  
> Noise flips one bit of a frame in transit, and the frame arrives at a receiving Ethernet interface. Predict two things before reading on. What does the receiver do with the frame? Does the sender ever learn that something went wrong at the link layer?

> [!check]- Answer & Why  
> The receiver **discards the frame and says nothing**. It sends no resend request and no error message, so the sender learns nothing at the link layer.
>
> - **Why discard?** Delivering a frame with unknown damage upward could hand wrong data (or a wrong destination MAC) to the next layer as if it were good.
> - **Why silent?** Ethernet promises a best-effort delivery attempt, not guaranteed delivery. Recovery is left to higher layers, such as TCP noticing missing data through a timeout.
> - **The only trace** is a counter on the receiver's interface.

---

### Conceptual Why + Worked Example

#### Detection vs correction

**Error detection** tells you *that* bits are wrong. **Error correction** tells you *which* bits are wrong and repairs them. Think of a smoke alarm (detects, does nothing else) vs a sprinkler (detects and acts).

Both work by **redundancy**. The sender adds extra bits computed from the data, and the receiver recomputes them and compares. Correction needs far more extra bits per frame than detection. Ethernet chooses detection only. On a healthy wired link, noise rarely flips bits (recall attenuation, noise, and SNR from ch02.it02), so paying the correction overhead on every frame is not worth it.

#### Rung 1: parity (the simplest redundancy)

**Even parity** adds one bit so the total count of 1s is even.

| Step | Bits | Count of 1s |
| --- | --- | --- |
| Data | `1011001` | 4 |
| Parity bit chosen | `0` | stays 4 (even) |
| Sent | `10110010` | 4 |
| One bit flipped | `10110110` | 5 → odd → **detected** |
| Two bits flipped | `11010010` | 4 → even → **missed** |

Parity catches any odd number of flips and misses every even number.

#### Rung 2: checksum (add the bytes)

Add the data bytes and keep the sum modulo 256. For example, $\texttt{0x45} + \texttt{0x0A} + \texttt{0xF3} = 322$, and $322 \bmod 256 = 66 = \texttt{0x42}$. The sender transmits `0x42` as the check value.

This catches more than parity, but addition ignores *position*. Swapping `0x0A` and `0xF3` leaves the sum unchanged. So does raising one byte by 1 while lowering another by 1. Both errors go unnoticed.

We want a check where position matters. That is CRC.

---

#### Rung 3: CRC as a remainder, starting in decimal

Here is the idea with ordinary numbers. Take the message `52` and the rule "the final number must divide evenly by 7."

1. Make room: $52 \to 520$.
2. Find the leftover: $520 = 7 \times 74 + 2$, so the remainder is 2.
3. Append $7 - 2 = 5$, giving $525 = 7 \times 75$.
4. The receiver divides by 7. If the remainder is anything but 0, something changed (for example, $535 \bmod 7 = 3$).

CRC does the same thing in binary, with one simplification. Because XOR has no carries, "adding the fix" is just XOR-ing the remainder into the padding. That is exactly the $a \oplus k \oplus k = a$ cancellation: the padded message XOR its own remainder leaves nothing.

**Naming trick.** A bit string can be read as a *polynomial*, where each bit is the coefficient of a power of $x$. For example, `1011` is $x^3 + x + 1$. Here the polynomial is only a label for the bit pattern, and we never plug in a value for $x$. The agreed divisor is called the **generator**. We use $G = \texttt{1011}$, which has degree 3, so every remainder fits in 3 bits.

```mermaid
flowchart LR
  A["Sender: header + payload"] --> B["Pad with zeros, divide by generator G, keep remainder R"]
  B --> C["On the wire: header + payload + FCS (the remainder R)"]
  C --> D["Receiver: divide the whole frame by G"]
  D -->|"remainder is 0"| E["Accept: pass payload up"]
  D -->|"remainder is not 0"| F["Discard silently, add 1 to CRC error counter"]
  F -.-> H["No message to sender. A higher layer notices missing data later"]
```

#### Worked example: send message `101101` with $G = \texttt{1011}$

**Step 1. Pad.** Append three zeros (the generator's degree): `101101000`. This reserves room for the remainder without touching message bits.

**Step 2. Divide by XOR.** Read left to right. When the leading bit is 1, XOR the generator under it. When it is 0, slide on. XOR replaces subtraction, with no borrows, which is why hardware can do it bit by bit.

```
101101000   message + 000
1011        leading 1 at position 0 → XOR G
-------
000001000
     1011   next leading 1 at position 5 → XOR G
-------
000000011   last 3 bits = remainder 011
```

**Step 3. Attach.** Replace the padding with the remainder: `101101` + `011` = `101101011`. This is the frame's trailer.

**Step 4. Receiver checks (clean arrival).** Divide all 9 bits:

```
101101011
1011
-------
000001011
     1011
-------
000000000   remainder 000 → accept
```

**Step 5. Receiver checks (bit 2 flipped).** The frame arrives as `100101011`:

```
100101011
1011
-------
001001011
  1011
-------
000010011
    1011
-------
000000101   remainder 101 ≠ 000 → corrupted, discard
```

Why it works: the sent frame is exactly divisible by $G$. Any error pattern that $G$ does not divide leaves a nonzero remainder.

---

#### Ethernet's real version

The remainder is the **frame check sequence (FCS)**, a 4-byte (32-bit) trailer at the end of every Ethernet frame. It covers the destination MAC, source MAC, EtherType, and payload. The 64-byte minimum frame size you met earlier includes these 4 bytes.

Real Ethernet uses a 32-bit generator, written in hexadecimal as `04C11DB7` (the top $x^{32}$ term is implied). It also adds details such as a preset starting value, bit ordering, and complementing the result, which I leave out here. They don't change the idea: pad, divide by XOR, attach the remainder, and check for zero.

---

### Faded Example

Same generator $G = \texttt{1011}$, new message `110111`. The first two rows are done. **Complete the rest:** continue the division through every remaining leading 1, find the remainder, write the frame you would send, and say what the receiver's final remainder should be.

```
110111000   message + 000
1011        position 0
-------
011011000
 1011       position 1
-------
???????????   ← your turn: continue from here
```

> [!question] Fill in the missing rows, the remainder, the transmitted frame, and the receiver's expected remainder.

> [!check]- Answer & Why
>
> 
>
```
110111000
1011
-------
011011000
 1011
-------
001101000
  1011
-------
000110000
   1011
-------
000011100
    1011
-------
000001010
     1011
-------
000000001   remainder = 001
```
>
> **Transmitted frame:** `110111` + `001` = `110111001`.
>
> **Why the receiver ends at 000:** the sent frame equals (a multiple of $G$) XOR the remainder, with the remainder XOR-ed in twice, which cancels. Dividing `110111001` by `1011` gives 000.
>
> **Common slip:** XOR-ing the generator under a 0 bit. Only a leading 1 triggers an XOR. On a 0, slide right.

---

### Boundary Conditions & Failure Modes

| Failure | Why it happens | What it means for you |
| --- | --- | --- |
| **Blind spot** | Some error patterns are exactly divisible by $G$, so the remainder is 0 despite damage | See the demonstration below. A well-chosen 32-bit generator makes this about 1 in $2^{32}$ for random-looking corruption |
| **Not tamper-proof** | The generator is public and there is no secret key, so anyone can alter the payload and recompute the FCS | A passing CRC says nothing about an attacker. Protection against deliberate changes needs keyed mechanisms at higher layers (the TLS unit) |
| **Hop-by-hop only** | The link header changes at each router hop, so each hop computes a fresh FCS | A frame corrupted inside a device *after* the check gets a new, valid FCS. The CRC cannot guarantee end-to-end integrity |
| **Detects, never repairs** | No correcting information is included | The frame is gone, and recovery is someone else's job |
| **Silent discard** | The failing frame is dropped without notifying the sender | The evidence is the receiver's counter. A capture tool may never see the frame, so absence in a capture does not prove the frame never arrived on the wire |

**Blind-spot demonstration (toy $G$).** Flip bits 0 and 7 of `101101011`. This gives `001101001`:

```
001101001
  1011
-------
000110001
   1011
-------
000011101
    1011
-------
000001011
     1011
-------
000000000   remainder 000 → damaged frame ACCEPTED
```

The toy 3-bit CRC guarantees only single-bit errors and bursts up to 3 bits long. This error spans 8 bits, so the guarantee does not cover it.

**Two misconceptions, refuted.**

- *"A matching CRC proves nobody altered the data."* It proves only that the bits are consistent with the FCS. An attacker recomputes the FCS.
- *"Ethernet retransmits frames that fail the check."* It does not. The frame is dropped, and any resend comes from a higher layer such as TCP.

**Spiral link (channel limits and media).** Noise and weak signal raise the bit-error rate. Bit errors surface as rising CRC counters. A rising counter points you toward cable, connector, or transceiver, and you can isolate by swapping each one.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] **Unassisted problem.** With $G = \texttt{1011}$:  
> (a) Compute the 3-bit CRC for message `101011` and write the frame to send.  
> (b) A receiver gets `101001010`. Does it accept the frame? Show the final remainder.

> [!check]- Answer & Why  
> **(a)** Pad to `101011000`:
>
> 
>
```
101011000
1011
-------
000111000
   1011
-------
000010100
    1011
-------
000000010   remainder = 010
```
>
> The frame is `101011` + `010` = `101011010`.
>
> **(b)** `101001010` differs from the sent frame in bit 4:
>
> 
>
```
101001010
1011
-------
000101010
   1011
-------
000000110   remainder = 110
```
>
> The remainder is not 000, so the receiver **discards** the frame.
>
> **Why:** a single-bit flip is always detected, because $G$ has more than one term and so cannot divide a lone $x^k$.

> [!question] **Transfer.** You run a Linux command that shows interface error counters. A simplified output is below. The numbers are illustrative, not from a real machine.
>
> 
>
```
RX errors:  length    crc  frame   fifo overrun
                 0    412      0      0       0
```
>
> The same host's TCP connection is slow, and its retransmission count is growing. (1) What does the `crc` counter say happened? (2) Did Ethernet resend those 412 frames? (3) Does this prove someone tampered with the traffic? (4) What is a sensible first isolation step?

> [!check]- Answer & Why
>
> 1. **412 received frames failed the FCS check** and were discarded. The data was altered or damaged in transit, for example by noise.
> 2. **No.** Ethernet does not retransmit. TCP noticed missing data (through timeouts) and resent it, which explains the slowness and the growing retransmission count.
> 3. **No.** Random damage and tampering both fail the check, but an attacker could recompute the FCS and pass it. A rising CRC counter points to a physical or signal problem, not an attacker.
> 4. **Swap one suspect at a time:** the cable first, then the port or transceiver, and watch whether the counter keeps climbing. This is the same isolation approach from the physical-layer unit.
>
> **Why the counter is the clue:** the discard is silent toward the sender, so the receiver's interface statistics are the only link-layer evidence.

---

### Retention Anchors

**Decision triggers**

| If you see... | Think... |
| --- | --- |
| CRC / FCS counter rising | Frames are being damaged and silently discarded. Suspect media, connectors, or transceivers |
| Slowness plus TCP retransmissions, no error messages | Silent link-layer loss recovered by a higher layer |
| "Passed the CRC, so it's authentic" | No. A CRC has no secret key |
| Frame missing from a capture | The interface may have dropped it before your tool saw it. Check counters |

**Invariants**

- The sender pads, divides by XOR, and attaches the remainder. The receiver divides the whole frame and wants remainder **0**.
- The remainder width equals the generator's degree (3 bits in the toy, 32 bits in Ethernet's FCS).
- Detection triggers a **drop**, never a repair or a resend, at the link layer.
- The FCS is recomputed hop by hop and cannot prove end-to-end integrity.

**Error traps**

- XOR-ing the generator under a **0** bit (only a leading 1 triggers it).
- Forgetting to pad with zeros before dividing at the sender.
- Dividing only the message at the receiver instead of the message **plus** remainder.
- Concluding "retransmission happened at the link" when a higher layer did it.
