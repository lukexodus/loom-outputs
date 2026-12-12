---
deck: Learning::networking
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Bits, bytes, bases] Why do $n$ bits give exactly $2^n$ distinct patterns?
A: Each added bit can be 0 or 1 for every existing pattern, so the count doubles.
Extra: This is why 8 bits give 256 patterns and 16 bits give 65,536.

---

Q: [Ch0 / Bits, bytes, bases] What is the largest unsigned value in 16 bits, and why is it not $2^{16}$?
A: 65,535. $2^{16}$ is the *count* of patterns, and counting starts at 0.
Extra: In general the range is $0$ to $2^n - 1$.

---

Q: [Ch0 / Bits, bytes, bases] Why is one byte always exactly two hex digits?
A: $16 = 2^4$, so one hex digit encodes 4 bits, and a byte is 8 bits.
Extra: This is why hex dumps are the natural view of byte buffers.

---

Q: [Ch0 / Bits, bytes, bases] The bytes `C0 A8` start a dotted address. What are the first two decimal numbers?
A: 192.168. `C0` = 12·16 + 0 = 192, and `A8` = 10·16 + 8 = 168.
Extra: Each byte converts on its own, with no carry between the two.

---

Q: [Ch0 / Bits, bytes, bases] The byte `0x41` could be the number 65, the letter `A`, or a set of flags. What decides which?
A: The agreed interpretation, such as a field table or an encoding. The bit pattern alone does not say.
Extra: Every later unit (headers, text, framing) is a way of agreeing on that interpretation.

---

Q: [Ch0 / Bitwise & masks] You must force bit 3 of a byte to 1 without disturbing the other bits. Which operation and which mask?
A: `OR` with `0b0000_1000` (`0x08`).
Extra: OR with a 1 forces 1 and OR with a 0 leaves the bit unchanged, so only mask positions change.

---

Q: [Ch0 / Bitwise & masks] Why does `a XOR k XOR k` always give back `a`?
A: XOR works per position. A 1 in `k` flips that bit, and flipping twice restores it. A 0 never changes it.
Extra: This undo property is why XOR appears in toggles and the `seq` bit.

---

Q: [Ch0 / Bitwise & masks] The first byte of an IPv4 header is `0x45`: high nibble is the version, low nibble is the header length. Extract both.
A: Version = `(0x45 AND 0xF0) >> 4` = 4. Length = `0x45 AND 0x0F` = 5.
Extra: The high field needs the shift because its lowest bit is at position 4. The low field's lowest bit is at position 0, so it needs none.

---

Q: [Ch0 / Bitwise & masks] After `x AND mask` isolates a field, why must you shift right by the field's lowest bit position?
A: AND keeps the bits at their original place values. The shift moves the field down so it reads as a number starting at $2^0$.
Extra: Skipping the shift gives the right bits with the wrong place values.

---

Q: [Ch0 / Bitwise & masks] In C, why is `x & 0x80 == 0` a bug, and what is the fix?
A: `==` binds tighter than `&`, so it parses as `x & (0x80 == 0)`. Write `(x & 0x80) == 0`.
Extra: Parenthesize `&` against comparisons and shifts every time.

---

Q: [Ch0 / Byte order] Contrast how big-endian and little-endian store `0x01BB` in memory or on the wire.
A: Big-endian: `01 BB` (MSB first). Little-endian: `BB 01` (LSB first).
Extra: The value is the same. Only the order of the bytes differs.

---

Q: [Ch0 / Byte order] Why does sending a raw multi-byte integer between machines of different byte order cause a silent bug?
A: The receiver assigns place values in the opposite order and gets a different number, such as `01 BB` (443) read as `BB 01` (47,873). Nothing flags the error.
Extra: The bytes arrive intact, so no error is raised. They are simply misread.

---

Q: [Ch0 / Byte order] A hex dump of a header shows port bytes `1F 90` in wire order. What is the port?
A: 8080. Wire order is big-endian, so the value is `0x1F90` = 4096 + 3840 + 144.
Extra: Hex dumps do not label byte order. On the network the convention is big-endian.

---

Q: [Ch0 / Byte order] Why does fixing one wire order (big-endian) simplify networking code?
A: Each side converts only at its own boundary, and neither needs to know the other's native order.
Extra: Without a fixed order, every pair of machine types would need its own conversion.

---

Q: [Ch0 / Byte order] Why call `htons` even on a big-endian host where it does nothing?
A: The code stays correct when compiled for a little-endian host. On big-endian hosts the call is a no-op.
Extra: Choose `htons` for 16-bit values such as ports and `htonl` for 32-bit values.

---

Q: [Ch0 / Byte order] After `htons(port)`, why shouldn't you do arithmetic on the result?
A: It holds bytes arranged for sending, not the host's numeric value.
Extra: Do the math in host order, then convert once at the boundary.

---

Q: [Ch0 / Byte order] Why does a single byte like `0x12` need no byte-order conversion?
A: Byte order is the order of bytes within a multi-byte value. A single byte has no internal order, and the bits inside it are laid out identically everywhere.
Extra: Endianness changes byte order, not bit order.

---

Q: [Ch0 / Memory & headers] A buffer starts at address `0x1000`. Where is the field at offset 12, and which byte is "the 3rd byte"?
A: Offset 12 is at `0x100C`. "The 3rd byte" is offset 2.
Extra: address = start + offset, and offsets count from 0.

---

Q: [Ch0 / Memory & headers] Why do fixed-width header fields let a parser jump straight to any field?
A: Every field's offset is the sum of the widths before it, computed in advance rather than discovered while parsing.
Extra: This is why variable-length data is placed last, after the header.

---

Q: [Ch0 / Memory & headers] A header is 8 bytes and its `length` field (payload length) holds 20. At what offset does the message end?
A: Offset 28, which is header size + length.
Extra: This assumes `length` counts the payload only. Check what a given protocol's length field covers.

---

Q: [Ch0 / Memory & headers] What is a packet actually on the wire, and what makes it parseable?
A: A buffer of bytes, interpreted using a field table (offset, width, name) that both ends already hold.
Extra: It is not a structured object, and the structure lives in the shared agreement.

---

Q: [Ch0 / Memory & headers] Bytes `45 00 00 3C ...` begin a buffer with a 2-byte big-endian length field at offset 2. What is its value?
A: 60. Offsets 2–3 are `00 3C` = `0x003C`.
Extra: This combines offset counting from 0 with big-endian reading.

---

Q: [Ch0 / Text & framing] Why must framing be written into the bytes of a stream protocol?
A: A stream carries only bytes in order, so the sender's message boundaries are lost in transit.
Extra: Delimiters, length prefixes, or fixed sizes are the three ways to put boundaries back.

---

Q: [Ch0 / Text & framing] Why can't a receiver treat one `read` as one message?
A: Reads can split one message across calls or merge several into one.
Extra: The receiver accumulates bytes in a buffer and emits only complete messages.

---

Q: [Ch0 / Text & framing] A delimiter-framed protocol's data may contain the delimiter byte. What fixes it, and what rule applies to the fix?
A: Escape it with an escape byte. The escape byte must itself be escapable.
Extra: Otherwise a data byte equal to the escape byte is ambiguous.

---

Q: [Ch0 / Text & framing] Contrast the failure modes of delimiter framing and length-prefix framing.
A: A delimiter breaks if data contains an unescaped delimiter. A length prefix breaks if the length field is corrupted, which damages every later message.
Extra: A length prefix avoids scanning and escaping, but it trusts the count.

---

Q: [Ch0 / Text & framing] What are the two limits of fixed-size framing?
A: Padding wastes space for short messages, and a message larger than $N$ cannot be sent in one frame.
Extra: The receiver needs no delimiter or length field, because it just divides.

---

Q: [Ch0 / Text & framing] The text "café" is sent in UTF-8 with a length prefix. What should the length field hold?
A: 5. It counts bytes: `c`, `a`, `f` are one byte each and `é` is two (`C3 A9`).
Extra: Length fields count bytes, never characters.

---

Q: [Ch0 / Text & framing] Why is LF (`0x0A`) safe as a delimiter in UTF-8 text but not in arbitrary binary data?
A: UTF-8 continuation bytes are all ≥ `0x80`, so `0x0A` never appears inside a multi-byte character. Arbitrary binary data can contain `0x0A` as an ordinary value.
Extra: A delimiter is safe only if data cannot contain it unescaped.

---

Q: [Ch0 / Text & framing] Which single bit differs between `A` (`0x41`) and `a` (`0x61`), and what operation flips the case?
A: Bit 5 (`0x20`). XOR with `0x20` flips the case.
Extra: XOR toggles exactly the bit named in the mask.

---

Q: [Ch0 / Text & framing] A 2-byte big-endian length prefix is `01 00`. How many bytes follow?
A: 256. `0x0100` = 1·256 + 0.
Extra: Reading it as little-endian would give 1, so the same bytes read in the wrong order break the framing.

---

Q: [Ch0 / Kernel boundary] Why does a program need a system call to send bytes over the network?
A: Hardware access is off-limits in user mode, and a system call is the only doorway into the kernel, which drives the network card.
Extra: The application never writes straight to the network card.

---

Q: [Ch0 / Kernel boundary] Why does the kernel copy data across the user/kernel boundary instead of trusting the caller's pointer?
A: Copying lets it validate the data, and it protects both sides: the kernel from bad pointers and the process from later interference.
Extra: This copy is a real cost that networking performance work later tries to reduce.

---

Q: [Ch0 / Kernel boundary] `write(fd, buf, 1000)` returns 600. What happened and what should the program do?
A: The kernel accepted only 600 bytes. The program should call `write` again for the remaining 400, starting at `buf + 600`.
Extra: The return value reports what actually happened, not what was requested.

---

Q: [Ch0 / Kernel boundary] What is a file descriptor, if not "the file"?
A: A small integer indexing a per-process table of kernel records. Each record holds the target and the current position.
Extra: The integer stays constant while the position inside the record changes.

---

Q: [Ch0 / Kernel boundary] Two processes both use address `0x7000`. Do they see the same bytes?
A: No. Each process has a private address space, so the same address names different bytes.
Extra: This is why data must be passed through the kernel rather than by sharing pointers.

---

Q: [Ch0 / Units & delay] How long does it take to send 50 MB over a 100 Mbit/s link?
A: 4 s. 50 MB = 400 Mbit, and 400 Mbit ÷ 100 Mbit/s = 4 s.
Extra: Convert bytes to bits first, because Mbit/s and MB/s differ by 8×.

---

Q: [Ch0 / Units & delay] A 1250-byte packet goes onto a 10 Mbit/s link. What is the transmission time?
A: 1 ms. 1250 × 8 = 10,000 bits, and 10,000 ÷ 10⁷ bit/s = 0.001 s.
Extra: Check that the units cancel to seconds before trusting the number.

---

Q: [Ch0 / Units & delay] Does upgrading a link from 100 Mbit/s to 1 Gbit/s make a signal arrive sooner across 2000 km of fibre?
A: No. Propagation takes about 2×10⁶ m ÷ 2×10⁸ m/s = 10 ms either way.
Extra: The rate sets how fast bits are put on the wire. The medium sets how fast the signal travels.

---

Q: [Ch0 / Units & delay] A link has "0.5% loss." What fraction of packets is that, and what question should you ask first?
A: 0.005 of packets. Ask "percent of what?" and write the ratio out before using it.
Extra: Reading 0.5% as 0.5 is a 100× error.

---

Q: [Ch0 / State machines] Why does a stop-and-wait sender need separate states such as IDLE and WAITING_FOR_ACK?
A: The same event (an ACK arriving) requires different responses depending on history, so the history must be stored as distinct states.
Extra: State is the system's compact memory of its past.

---

Q: [Ch0 / State machines] What goes wrong if the sender's table has no TIMEOUT row for the WAITING state?
A: A lost message leaves the sender stuck in WAITING forever.
Extra: A timer started by an earlier action turns silence into an event the table can handle.

---

Q: [Ch0 / State machines] What does the `seq` bit (flipped by XOR) let a stop-and-wait sender do?
A: Distinguish a fresh ACK from a stale or duplicate one, by comparing the ACK's number to the current `seq`.
Extra: Flipping with `seq XOR 1` is cheap, and XOR twice restores it.

---

Q: [Ch0 / State machines] What does a blank cell in a transition table mean, and why does it matter?
A: An undecided behavior for that (state, event) pair, since the design never says what happens.
Extra: Loss, duplicates, and timeouts are ordinary events, so they need rows too.

---

Q: [Ch0 / State machines] A sender must give up after 3 retransmissions. How do you add that to the state machine?
A: Add states that count attempts (for example `WAIT_TRY1`, `WAIT_TRY2`, `WAIT_TRY3`), with TIMEOUT moving to the next and the last leading to FAILED.
Extra: To remember "how many times," add states.

---

Q: [Ch0 / Abstraction & contracts] Why doesn't "reliable delivery" in an interface promise speed or failure-free operation?
A: A name is not the contract. The contract states what it needs and promises, and is usually silent on timing and failure windows.
Extra: Ask of every component: what does it need, what does it promise, where is it silent?

---

Q: [Ch0 / Abstraction & contracts] Why do hidden details like byte order or timing still show through an interface?
A: The interface is smaller than the implementation, so the contract is silent somewhere, and silent places leak.
Extra: Hidden is not unobservable. Code that relies on a leak breaks when the implementation changes.

---

Q: [Ch0 / Clock arithmetic] Compute 7·8 mod 5 by wrapping first, and say why that is allowed.
A: (7 mod 5)(8 mod 5) = 2·3 = 6, and 6 mod 5 = 1. It works because $(a\cdot b) \bmod n = ((a \bmod n)(b \bmod n)) \bmod n$.
Extra: Wrapping at each step keeps numbers small, which keeps the forward cost low.

---

Q: [Ch0 / Clock arithmetic] Why is $g^x \bmod p$ cheap to compute even when $x$ is about a million?
A: Repeated squaring takes about as many steps as $x$ has bits (about 20 for a million), not $x$ steps.
Extra: The cost grows with the *bit length* of $x$, not its size.

---

Q: [Ch0 / Clock arithmetic] Contrast undoing XOR with undoing modular exponentiation.
A: XOR is undone by repeating it with the same key. Modular exponentiation has no such key, and the reverse is a huge search with no known shortcut.
Extra: Hardness at large sizes is believed, not proven.

---

Q: [Ch0 / Clock arithmetic] Does "one-way" mean the algorithm is secret?
A: No. It means inversion is infeasible even when the algorithm is public, and only at large sizes, since a small $p$ can be reversed by listing every power.
Extra: The security rests on the cost of the reverse search, not on hiding the method.

---

Q: [Ch0 / Clock arithmetic] How long does a search of $2^{40}$ guesses take at $10^9$ guesses per second?
A: About 1,100 s (roughly 18 minutes), since $2^{40} \approx 1.1\times10^{12}$ and $1.1\times10^{12} \div 10^9 \approx 1{,}100$.
Extra: This is the same time = size ÷ rate equation as delay arithmetic, with guesses in place of bits.
