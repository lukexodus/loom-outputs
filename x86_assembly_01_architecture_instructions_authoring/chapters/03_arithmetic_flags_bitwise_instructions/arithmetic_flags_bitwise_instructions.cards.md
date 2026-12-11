---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / ADD & SUB flags] The same `add` produces the same bits whether the data is signed or unsigned. Why does the CPU report two separate flags, CF and OF?
A: CF says the result did not fit as an unsigned number. OF says it did not fit as a signed number.
Extra: The hardware does not know the data's type. You choose which flag to read.

---

Q: [Ch03 / ADD & SUB flags] `mov al, 0xFF` then `add al, 1`. What are CF, ZF, SF and OF?
A: Result 0x00: CF=1, ZF=1, SF=0, OF=0.
Extra: As unsigned, 255+1 wraps (CF=1). As signed, -1+1=0 fits (OF=0).

---

Q: [Ch03 / ADD & SUB flags] `mov al, 0x7F` then `add al, 1` leaves SF=1 and OF=1. Is the true signed result negative or positive?
A: Positive (+128, which does not fit in 8 bits).
Extra: When OF=1 the stored sign bit is wrong, so the true sign is the opposite of SF.

---

Q: [Ch03 / ADD & SUB flags] A program does `mov eax, 0` and then `jz done`. Why is that jump decided by an older instruction instead of the zero just moved?
A: `MOV` (and `LEA`) never write flags, so ZF still holds the result of the last flag-setting instruction.
Extra: To make ZF describe a value, use `test eax, eax`, `cmp`, or an ALU op on it.

---

Q: [Ch03 / ADD & SUB width] Does `sub eax, ecx` on x86-64 preserve RAX[63:32]? Which width are the flags judged at?
A: No, bits 63:32 are zeroed. The flags are judged at 32 bits.
Extra: A 32-bit register write always zero-extends into the full 64-bit register.

---

Q: [Ch03 / INC & DEC] After `inc eax`, CF holds a value. Where did it come from?
A: From an earlier instruction, because `INC` and `DEC` update OF, SF, ZF, AF and PF but preserve CF.
Extra: This is what lets loop-counter updates sit inside an ADC/SBB chain without destroying the carry.

---

Q: [Ch03 / INC & DEC] You want to detect that `inc eax` wrapped from 0xFFFFFFFF to 0. Why can't you test CF, and what can you test instead?
A: `INC` leaves CF untouched, so test ZF (the result is zero only after a wrap). Alternatively use `add eax, 1` and read CF.
Extra: Unsigned wrap after +1 is exactly "result is zero".

---

Q: [Ch03 / NEG] Why is CF=1 after `neg x` for every nonzero x?
A: `NEG` computes 0 − x, which needs a borrow whenever x ≠ 0. Only x = 0 gives CF=0.
Extra: So CF after `neg` is a free "was nonzero" test.

---

Q: [Ch03 / NEG boundary] What does `neg al` do to AL = 0x80, and what are CF and OF?
A: AL stays 0x80, with CF=1 and OF=1.
Extra: +128 has no 8-bit signed representation, so the most negative value is its own negation.

---

Q: [Ch03 / CMP vs SUB] `cmp eax, ebx` and `sub eax, ebx` set identical flags. What is the one difference, and why does it matter for authoring?
A: `CMP` stores nothing, so EAX survives.
Extra: Use `cmp` to decide without destroying the operand. Use `sub` when you also want the difference.

---

Q: [Ch03 / CMP] After `cmp a, b` where a is below b as unsigned values, which flag is set, and why?
A: CF=1.
Extra: The internal subtraction a − b must borrow when a < b unsigned.

---

Q: [Ch03 / TEST] What do ZF and SF describe after `test r, r`, and what are CF and OF?
A: ZF and SF describe r itself. CF=OF=0.
Extra: ANDing r with itself yields r, and AND always clears CF and OF.

---

Q: [Ch03 / AT&T syntax] In AT&T syntax, which subtraction does `cmpl %ebx, %eax` perform?
A: EAX − EBX.
Extra: AT&T puts the source first and the destination last, so the flags reflect "last operand minus first".

---

Q: [Ch03 / ADC & SBB] Why should the first link of a multi-word add normally be `ADD`, not `ADC`?
A: `ADC` would add whatever stale CF an earlier instruction left behind.
Extra: `ADD` ignores incoming CF. Alternatively write `clc` then `adc` to give every link the same shape.

---

Q: [Ch03 / ADC & SBB] On x86-32, add the 64-bit value in ECX:EBX (high:low) to EDX:EAX (high:low).
A: `add eax, ebx` then `adc edx, ecx`.
Extra: The low limb goes first and its carry-out feeds the high limb through CF.

---

Q: [Ch03 / ADC & SBB] A pointer bump `add esi, 4` sits between two `adc` instructions. What breaks, and what could you use instead?
A: The `add` overwrites CF, so the carry from the previous limb is lost. Use `lea esi, [esi+4]` (no flags) or `inc`/`dec`.
Extra: Between links only `MOV`, `LEA` and `INC`/`DEC` are safe, since they leave CF alone.

---

Q: [Ch03 / ADC & SBB] After a multi-limb add chain, ZF=1. Does that mean the whole number is zero?
A: No. ZF reflects only the last (top) limb's result.
Extra: Each `ADC` overwrites ZF with its own limb. Testing the whole number requires accumulating (OR-ing) the limbs.

---

Q: [Ch03 / SBB, AT&T] In AT&T syntax, what does `sbbl %ecx, %edx` compute?
A: EDX ← EDX − ECX − CF.
Extra: The destination is the last operand, so reading it as ECX − EDX is a common slip.

---

Q: [Ch03 / MUL & IMUL] For 32-bit `mul r/m32`, which registers are read and which are written?
A: It reads EAX and r/m32, and writes EDX:EAX (high half in EDX, low half in EAX).
Extra: The destination is implicit and chosen by operand width: AX, DX:AX, EDX:EAX or RDX:RAX.

---

Q: [Ch03 / MUL & IMUL] There are two- and three-operand forms of `imul` but none of `mul`. Why is one signedness enough?
A: The low half of the product is bit-identical for signed and unsigned inputs, so a same-width result needs only one instruction.
Extra: Only the high half and CF/OF depend on signedness, which is why the one-operand forms come in both flavours.

---

Q: [Ch03 / MUL & IMUL flags] What does CF = OF = 1 mean after one-operand `mul`, and after two-operand `imul`?
A: One-operand `mul`: the high half (EDX) is significant. Two-operand `imul`: the product was truncated and bits were lost.
Extra: CF and OF are always equal after a multiply. ZF and SF carry no usable information.

---

Q: [Ch03 / MUL & IMUL flags] `imul eax, ebx` with EAX = EBX = 0xFFFFFFFF leaves CF=OF=0. Why is that useless as an unsigned-overflow check?
A: As signed values it is (−1)×(−1) = 1, which fits. As unsigned it is 4294967295², which does not.
Extra: `imul` CF/OF is a signed-overflow indicator. For unsigned overflow use one-operand `mul` and test EDX.

---

Q: [Ch03 / MUL & IMUL planning] You are preparing a syscall and need EDX/RDX to hold an argument. Where do you put a one-operand `mul` relative to loading it?
A: Do the `mul` first, then load EDX/RDX.
Extra: One-operand `mul` and `imul` overwrite EDX/RDX with the high half.

---

Q: [Ch03 / MUL & IMUL x86-64] After a 32-bit `mul` on x86-64, what happens to RAX[63:32] and RDX[63:32]? How do 8- and 16-bit forms differ?
A: Both upper halves are zeroed. The 8- and 16-bit forms preserve the upper bits.
Extra: The zero-extension rule applies only to 32-bit register writes.

---

Q: [Ch03 / DIV & IDIV] Why must you decide what is in EDX before every `div ecx`?
A: The dividend is the 64-bit pair EDX:EAX, so a stale EDX becomes the high half of the number being divided.
Extra: If EDX < divisor you get a wrong answer. If EDX ≥ divisor (unsigned) the quotient overflows and the CPU faults.

---

Q: [Ch03 / DIV & IDIV] Why is `xor edx, edx` correct before `div` but wrong before `idiv` on a negative dividend?
A: `xor` zero-extends, so a negative 32-bit value would be read as a large positive 64-bit one. Signed division needs `cdq` to sign-extend EAX into EDX.
Extra: Unsigned data: `xor edx, edx` + `div`. Signed data: `cdq` (or `cqo` for 64-bit) + `idiv`.

---

Q: [Ch03 / IDIV] What are the quotient and remainder of `idiv` for −7 ÷ 2, and what rule fixes them?
A: Quotient −3, remainder −1.
Extra: `IDIV` truncates toward zero, and the remainder takes the dividend's sign, so quotient × divisor + remainder = dividend.

---

Q: [Ch03 / DIV & IDIV faults] Name the two signed-division cases that raise SIGFPE (exit status 136).
A: A zero divisor, and the most negative value divided by −1.
Extra: The second quotient (+2³¹) does not fit in 32 bits. Status 136 is 128 + 8, where 8 is SIGFPE.

---

Q: [Ch03 / Bitwise] To check whether a bit is set, why prefer `test eax, mask` over `and eax, mask`?
A: `TEST` sets the same flags but writes no result, so EAX is preserved.
Extra: ZF=1 means every masked bit was clear.

---

Q: [Ch03 / Bitwise x86-64] Why does `and rax, 0xFFFFFFFF` leave RAX unchanged, and what keeps the low 32 bits?
A: The imm32 is sign-extended to 0xFFFFFFFFFFFFFFFF, an all-ones mask. Use `mov eax, eax`.
Extra: Only `mov r64, imm64` can carry a full 64-bit constant. ALU immediates are imm32 sign-extended.

---

Q: [Ch03 / Bitwise x86-64] Why does `test rax, 0x80000000` not test just bit 31?
A: The immediate sign-extends to 0xFFFFFFFF80000000, so it tests bits 63:31.
Extra: Use `test eax, 0x80000000` for bit 31 alone, or load the 64-bit mask with `mov rcx, K` first.

---

Q: [Ch03 / Bitwise] `xor eax, eax` and `mov eax, 0` both zero EAX. When must you choose `mov`?
A: When flags must survive, such as an incoming carry in an ADC chain.
Extra: `xor` sets ZF=1 and clears CF and OF. `mov` touches no flags.

---

Q: [Ch03 / Bitwise] After `not eax`, can you branch on SF or ZF to test the result?
A: No. `NOT` changes no flags, so they are stale.
Extra: Add an explicit `test eax, eax` if you need flags describing the result.

---

Q: [Ch03 / Bitwise width] How does `and al, 0x0F` differ from `and eax, 0x0F` on RAX's upper bits?
A: The 8-bit form merges into AL and leaves bits 63:8 alone. The 32-bit form zeroes bits 63:32.
Extra: The destination width decides what survives: 8/16-bit writes merge, 32-bit writes zero-extend.

---

Q: [Ch03 / Shifts] Why does `shr` on a negative signed value produce a huge positive number, and which instruction do you want instead?
A: `SHR` fills the top bits with zeros. For signed data use `SAR`, which replicates the sign bit.
Extra: Choose by data type: unsigned right shift is `SHR`, signed is `SAR`, and left shift is `SHL` for both.

---

Q: [Ch03 / Shifts vs IDIV] Why does `sar eax, 1` on −1 give −1, while `idiv` by 2 gives 0?
A: `SAR` floors (rounds toward −∞), whereas `IDIV` truncates toward zero.
Extra: They agree for non-negative values or exact multiples of 2^k.

---

Q: [Ch03 / Shifts transfer] Write signed EAX ÷ 8 that rounds like C and `idiv`.
A: `mov edx, eax` / `sar edx, 31` / `shr edx, 29` / `add eax, edx` / `sar eax, 3`.
Extra: The first two steps give −1 for negative inputs and 0 otherwise. `shr 29` turns −1 into 7 (2³−1), a bias that makes the floor behave like truncation.

---

Q: [Ch03 / Shifts] Why does `shl eax, 32` leave EAX unchanged?
A: The count is masked mod 32 for 8/16/32-bit operands (mod 64 for 64-bit), giving 0.
Extra: A masked count of 0 changes the flags too.

---

Q: [Ch03 / Shifts flags] AL = 0b00001011 and you run `shr al, 2`. What are the result and CF?
A: The result is 0b00000010 and CF=1.
Extra: After a shift, CF is the last bit shifted out. For `SHR` that is original bit k−1, here bit 1.

---

Q: [Ch03 / Rotates] You rotate a register and then branch on ZF. What is the trap?
A: Rotates do not update SF, ZF or PF, so ZF still reflects an older instruction.
Extra: Rotates change only CF (the wrapped bit) and, for count 1, OF. Add `test` if you need flags for the result.

---

Q: [Ch03 / Shifts vs rotates] You are mixing the bits of a hash and must not lose any. Why `ROL` instead of `SHL`?
A: `ROL` wraps the outgoing bits back into the other end, so no information is lost.
Extra: `SHL` discards the bits shifted out (only the last survives, in CF).

---

Q: [Ch03 / Shifts] Where must a variable shift count live?
A: In `CL`.
Extra: Count operands are either an immediate or CL. No other register works.
