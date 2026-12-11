---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Binary & Hex] Why is converting between hex and binary a table lookup rather than arithmetic?
A: Because 16 = 2⁴, each hex digit corresponds to exactly one 4-bit nibble.
Extra: Digit boundaries in hex line up with nibble boundaries in binary, so no carrying or re-weighting is needed.

---

Q: [Ch0 / Binary & Hex] Convert `0b1101101` to hex. What is the first step and the result?
A: Group from the right and pad the left with zeros: `0110 1101` → `0x6D`.
Extra: Grouping must start at the right (least significant) end; grouping from the left misaligns every nibble.

---

Q: [Ch0 / Binary & Hex] Why can the same digits `10` mean different numbers in an assembly source file?
A: Because the base is announced only by the prefix or suffix, not by the digits themselves.
Extra: Bare `10` is decimal ten, `0x10` or `10h` is sixteen, and `0b10` is two.

---

Q: [Ch0 / Binary & Hex] What does a leading `0` mean in C, bash, and GDB versus in NASM? (e.g., `010`)
A: In C, bash, and GDB it marks octal (`010` = 8). In NASM it does not, so `010` = ten.
Extra: Carrying the leading-zero habit from C into NASM silently gives the wrong value, with no error.

---

Q: [Ch0 / Binary & Hex] Why does NASM reject `FFh` but accept `0FFh`?
A: NASM's `h` suffix form must start with a decimal digit; otherwise `FFh` is parsed as an identifier.
Extra: A leading `0` is harmless padding that tells the assembler "this is a number."

---

Q: [Ch0 / Binary & Hex] How many hex digits describe a full 64-bit pattern, and why that many?
A: Sixteen, because 64 bits ÷ 4 bits per nibble = 16 nibbles.
Extra: Each hex digit covers one nibble, so the digit count is always the bit width ÷ 4.

---

Q: [Ch0 / Binary & Hex] You see an unprefixed column like `4011a0` in an `objdump` listing. How do you read it?
A: As hexadecimal.
Extra: `objdump` address and byte columns are hex without a prefix, whereas Linux debugger output often defaults to decimal. Check the tool's default before reading digits.

---

Q: [Ch0 / Fixed-Width Integers] A byte holds `0xFF` and you add 1. What does it hold afterward, and why not `0x100`?
A: `0x00`. The byte has 8 cells and no cell for bit 8, so only the low 8 bits are stored.
Extra: The box never stretches; the stored value is the exact result mod 2⁸.

---

Q: [Ch0 / Fixed-Width Integers] What is the dword result of `0xFFFFFFFF + 2`, and what shortcut gives it?
A: `0x00000001`. Keep only the last 8 hex digits of the exact sum `0x1_00000001`.
Extra: Mod 2ⁿ = keep the last n/4 hex digits.

---

Q: [Ch0 / Fixed-Width Integers] A byte holds `0x00` and you subtract 1. What is stored, and what is the causal mechanism?
A: `0xFF`. The subtraction borrows from past the top bit, so stored = exact + 2ⁿ = −1 + 256 = 255.
Extra: A borrow out of the top bit is what makes an unsigned subtraction wrap to the high end.

---

Q: [Ch0 / Fixed-Width Integers] Why does byte `0x10 × 0x10` store `0x00`?
A: The exact product `0x100` needs 9 bits, and the bits above the width are discarded.
Extra: A multiply can produce up to 2n bits, but a same-width destination keeps only the low n.

---

Q: [Ch0 / Fixed-Width Integers] If you wrap after every step versus wrap only once at the end of a chain of adds, is the stored value different?
A: No. Both give the same value mod 2ⁿ.
Extra: Reducing mod 2ⁿ commutes with add, subtract, and multiply, so intermediate wraps lose nothing.

---

Q: [Ch0 / Fixed-Width Integers] Does a wrap from ordinary `add`/`sub`/`mul` raise an error? Which operation does fault?
A: No, they never trap. Only division faults (for example, divide by zero).
Extra: Detecting a wrap is the program's job, which is what the carry and overflow flags are for.

---

Q: [Ch0 / Fixed-Width Integers] Contrast ordinary integer `add` with SSE2 `PADDUSB` at the top of the range.
A: Ordinary add wraps mod 2ⁿ. `PADDUSB` saturates (clamps) at the unsigned maximum.
Extra: "All x86 arithmetic wraps" is false; saturation is a distinct instruction family.

---

Q: [Ch0 / Fixed-Width Integers] Why is a 16-bit quantity called a "word" on x86, so that a dword is 32 bits?
A: Historical naming from the 8086, a 16-bit CPU, and it was never renamed.
Extra: byte/word/dword/qword = 8/16/32/64 bits = 2/4/8/16 hex digits. AT&T's `l` suffix means 32 bits.

---

Q: [Ch0 / Two's Complement] How are bit weights assigned in an n-bit two's-complement number?
A: The MSB has weight −2ⁿ⁻¹, and every other bit i keeps +2ⁱ.
Extra: This makes signed range −2ⁿ⁻¹ … 2ⁿ⁻¹−1, versus unsigned 0 … 2ⁿ−1.

---

Q: [Ch0 / Two's Complement] What is `0b1000_0001` as a signed byte?
A: −127 (−128 + 1).
Extra: Only the MSB carries the negative weight; the remaining bits add positively on top of −128.

---

Q: [Ch0 / Two's Complement] A byte pattern has MSB = 1. How do you convert its unsigned value to the signed reading? Apply it to `0xF0`.
A: signed = unsigned − 2ⁿ, so `0xF0` = 240 − 256 = −16.
Extra: The bit pattern never changes between readings; only the weight of the MSB does.

---

Q: [Ch0 / Two's Complement] Why does "flip every bit, then add 1" produce the negative of x?
A: x + flip(x) = all ones ≡ −1 mod 2ⁿ, so flip(x) + 1 satisfies x + (flip(x)+1) ≡ 0.
Extra: This works because wraparound arithmetic is exact mod 2ⁿ.

---

Q: [Ch0 / Two's Complement] What happens when you negate `0x80` in a byte, and why?
A: It stays `0x80` (−128 negates to −128).
Extra: The signed range has no +128. Zero is the only other value that negates to itself.

---

Q: [Ch0 / Two's Complement] You widen byte `0xFF` to 16 bits. What do sign extension and zero extension give?
A: Sign extension gives `0xFFFF` (−1). Zero extension gives `0x00FF` (+255).
Extra: Choosing the wrong extension silently changes the value; it should match whether the data is signed or unsigned.

---

Q: [Ch0 / Two's Complement] Why does sign extension preserve the signed value?
A: The old MSB's weight changes from −2ⁿ⁻¹ to +2ⁿ⁻¹ (a change of +2ⁿ), and the new upper 1-bits add exactly −2ⁿ, cancelling it.
Extra: Zero extension is trivially correct for unsigned data because added zeros contribute no weight.

---

Q: [Ch0 / Two's Complement] A hex value at nibble-aligned width starts with the digit `A`. What can you conclude about its signed reading?
A: The MSB is 1, so it reads as negative when interpreted as signed.
Extra: Leading hex digits 8–F all have bit 3 set, which is the MSB at nibble-aligned widths.

---

Q: [Ch0 / Carry vs Overflow] Which range does carry/borrow ask about, and which does overflow ask about?
A: Carry/borrow asks about the unsigned range. Overflow asks about the signed range.
Extra: They are separate questions about one wrapped pattern, so neither implies the other.

---

Q: [Ch0 / Carry vs Overflow] Byte `0x7F + 0x01 = 0x80`. Is there a carry? Is there an overflow?
A: No carry (127+1=128 fits unsigned). Overflow yes (127+1=128 exceeds signed max 127).
Extra: Operands have the same sign (both positive) but the result's sign bit is set.

---

Q: [Ch0 / Carry vs Overflow] Byte `0xFF + 0x01 = 0x00`. Carry? Overflow?
A: Carry yes (255+1=256 exceeds unsigned). Overflow no (−1+1=0 is valid signed).
Extra: Operands have different signs, so the signed sum cannot leave the range.

---

Q: [Ch0 / Carry vs Overflow] Byte `0x80 + 0x80 = 0x00`. Carry? Overflow?
A: Both. Unsigned 256 exceeds 255, and signed −128 + −128 = −256 is below −128.
Extra: This shows both flags can fire together; all four carry/overflow combinations occur.

---

Q: [Ch0 / Carry vs Overflow] State the add-overflow test, and explain why operands of different sign never overflow on add.
A: Overflow iff both operands have the same sign and the result has the opposite sign. With different signs, the exact sum lies between the operands, so it stays in range.
Extra: Carry for add is the carry-out of the MSB (the 9th bit at byte width).

---

Q: [Ch0 / Carry vs Overflow] Byte `0x80 − 0x01`: what are the borrow and overflow verdicts?
A: No borrow (128 ≥ 1 unsigned), but overflow (−128 − 1 = −129 is below the signed minimum).
Extra: Subtract-overflow means operands of different sign and result sign ≠ a's sign. Same-sign operands can never overflow on subtraction.

---

Q: [Ch0 / Carry vs Overflow] `0xFF + 0x01` carries in a byte. Does it carry as a word (`0x00FF + 0x0001`)?
A: No. The result `0x0100` fits in 16 bits.
Extra: Every carry/overflow verdict depends on the width n, so always ask "what is n?" first.

---

Q: [Ch0 / Bitwise & Shifts] You want bits 7:4 of byte `0xB7`. Write the extraction and result.
A: `(x & 0xF0) >> 4` = `0xB`.
Extra: Mask first to isolate the field, then shift it down. Shifting first would drag in unwanted neighbor bits.

---

Q: [Ch0 / Bitwise & Shifts] Give the mask formula for a w-bit field at position p, and compute it for a 3-bit field at bit 5.
A: `((1<<w)-1)<<p`. For w=3, p=5: `7<<5` = `0xE0`.
Extra: `(1<<w)-1` makes w ones; the shift places them at the field position.

---

Q: [Ch0 / Bitwise & Shifts] Which operation clears the low nibble of a byte without touching the high nibble?
A: AND with the inverted mask: `x & ~0x0F` (`& 0xF0` at byte width).
Extra: AND forces 0s where the mask is 0; OR forces 1s; XOR flips. Columns never affect each other.

---

Q: [Ch0 / Bitwise & Shifts] Why must you clear a field before OR-ing in a new value? Replace bits 5:4 of `0xFF` with `01`.
A: OR can only set bits, so old 1s would remain. Clear first: `(0xFF & ~0x30) | (0x1<<4)` = `0xDF`.
Extra: Skipping the clear gives `0xFF | 0x10` = `0xFF`, which is the unchanged old field, not the new value.

---

Q: [Ch0 / Bitwise & Shifts] Why does `x ^ mask ^ mask` return x, and where is that useful?
A: XOR with the same bit twice flips it twice, back to the original, column by column.
Extra: Useful for toggling flag bits reversibly and for simple symmetric masking.

---

Q: [Ch0 / Bitwise & Shifts] What is byte `0x81 << 1`, and what does it show about left shifts?
A: `0x02`. The high bit shifts out and is lost.
Extra: A left shift by k multiplies by 2ᵏ mod 2ⁿ, so bits pushed past the width vanish.

---

Q: [Ch0 / Bitwise & Shifts] Contrast logical and arithmetic right shift by 2 on byte `0xF0`.
A: Logical gives `0x3C` (zeros enter on the left). Arithmetic gives `0xFC` (copies of the MSB enter).
Extra: Use arithmetic for signed values (floor-divide preserving sign) and logical for unsigned values or extracted fields.

---

Q: [Ch0 / Bitwise & Shifts] Why does `~x = -x - 1` hold in two's complement?
A: Negation is flip + 1, so −x = ~x + 1, which rearranges to ~x = −x − 1.
Extra: For a byte, ~5 = `0xFA` = −6.

---

Q: [Ch0 / Bitwise & Shifts] What is the width trap in writing `~0x0F`?
A: The result depends on width: `0xF0` in a byte but `0xFFFFFFF0` in a dword.
Extra: The inverted mask has ones in all the upper bits you did not write, so always decide the width before inverting.

---

Q: [Ch0 / Bitwise & Shifts] `0b0110 & 0b1001` is 0 even though both operands are nonzero. What does this say about `&`?
A: `&` works per bit column, not as a whole-number true/false test.
Extra: Write both numbers in binary to predict a bitwise result; don't treat `&`/`|` like logical `&&`/`||`.

---

Q: [Ch0 / Memory & Endianness] Dword `0x12345678` is stored little-endian at address A. What byte values sit at A, A+1, A+2, A+3?
A: `78 56 34 12`.
Extra: Little-endian puts the low byte at the low address, so offset i has weight 256ⁱ.

---

Q: [Ch0 / Memory & Endianness] Does little-endian reverse the hex digits or bits within each byte?
A: No. It reorders whole bytes only; each byte still reads the same (`0x12` stays `12`).
Extra: The byte is the smallest addressable unit, so the byte order is the only thing a layout rule can change.

---

Q: [Ch0 / Memory & Endianness] Memory holds dword `0x12345678` at address A. What does a one-byte read at A return, and why?
A: `0x78`, the low part of the value.
Extra: The same start address with fewer bytes yields the low-order portion in little-endian.

---

Q: [Ch0 / Memory & Endianness] Bytes `01 02` sit at consecutive addresses. What word value results under little-endian versus big-endian?
A: Little-endian: `0x0201`. Big-endian: `0x0102`.
Extra: The same bytes mean different values depending on the layout description used to read them.

---

Q: [Ch0 / Memory & Endianness] What are the bytes for the NUL-terminated string `"Hi"`, and does endianness reverse them?
A: `48 69 00` (3 bytes = length + 1). Characters stay in reading order; they are not reversed.
Extra: Endianness applies to multi-byte numeric values, not to a sequence of single-byte characters.

---

Q: [Ch0 / Memory & Endianness] Using Unit 5's tools, how do you extract byte i (0 = least significant) from a value x?
A: `(x >> 8*i) & 0xFF`.
Extra: On little-endian x86, byte i of the value is the byte stored at address A + i.
