---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Lane order] Why does a whole-register hex dump of an XMM register print lane 0 on the right?
A: Lane 0 holds the lowest bits, and numbers print their most significant digits on the left, so the low end lands on the right.
Extra: Little-endian memory puts lane 0 at the lowest address, so a memory dump lists it first (left) while a register dump lists it last.

---

Q: [Ch07 / Lane order] In GDB's `v4_int32 = {a, b, c, d}`, which element holds bits 31:0 of the register?
A: `a`, which is lane 0.
Extra: GDB lists lanes by index from 0, not high-to-low, so it reads opposite to a hex dump of the whole register.

---

Q: [Ch07 / Float bit patterns] Why is the dword for float 3.0 `0x40400000` and not `0x00000003`?
A: A float's bits are sign, exponent and mantissa fields, not an integer in binary. 3.0 = 1.1₂ × 2¹ gives exponent field 128 (`0x80`) and a leading mantissa bit of 1.
Extra: Integer 3 and float 3.0 are different bit patterns, and the register carries no type to tell them apart.

---

Q: [Ch07 / Lane views] The dword `0x3F800000` is float 1.0. What number is it if the instruction reads it as a signed int32?
A: 1065353216.
Extra: The register has no type. The instruction you run (`addps` vs `paddd`) decides which reading applies.

---

Q: [Ch07 / Float fields] Why do double 1.0 (`3FF0…`) and float 1.0 (`3F80…`) start with different hex digits?
A: The exponent bias and field width differ. A double has 11 exponent bits with bias 1023 (`0x3FF`), and a float has 8 bits with bias 127 (`0x7F`).
Extra: 1.0 has exponent field equal to the bias and a zero mantissa. Only the bias and the field position change between the two formats.

---

Q: [Ch07 / Float fields] How do you negate all four floats in an XMM register using only bit logic?
A: XOR with a mask of `0x80000000` in every dword (`xorps xmm0, [signmask]`).
Extra: Negation flips only the sign bit. A legacy-SSE memory operand like `[signmask]` must also be 16-byte aligned.

---

Q: [Ch07 / MOVD vs MOVQ] Which instruction moves a 64-bit GPR into an XMM register, and what restricts it?
A: `movq xmm, r64`, and the GPR form exists only in x86-64.
Extra: `movd` moves only 32 bits, so using it on a double or other 64-bit value silently drops the upper half. In x86-32, load 64 bits with `movq xmm, [mem]`.

---

Q: [Ch07 / MOVSS reg vs mem] Why does `movss xmm0, [mem]` produce `(0,0,0,x)` while `movss xmm0, xmm1` leaves lanes 1–3 of xmm0 intact?
A: A memory-source `movss` zeroes bits 127:32 of the destination. The register-source form merges and changes only lane 0.
Extra: The register form is a blend, not a move, so it cannot give you a clean scalar by itself.

---

Q: [Ch07 / MOVSS reg vs mem] How do you get `(0,0,0,x)` in xmm0 from a float in xmm1, using scalar moves?
A: `xorps xmm0, xmm0`, then `movss xmm0, xmm1`.
Extra: The merge form keeps the destination's upper lanes, so the earlier zeroing supplies the zeros. Reversing the order would wipe the value you just moved.

---

Q: [Ch07 / MOVSD trap] You need a full 128-bit register copy. Why is `movsd xmm0, xmm1` wrong, and what is right?
A: Register-source `movsd` copies only lane 0 and preserves lane 1 of the destination. Use `movaps xmm0, xmm1`.
Extra: Register-to-register `movaps` involves no memory address, so it never faults on alignment.

---

Q: [Ch07 / MOVQ vs MOVSD] How does `movq xmm0, xmm1` differ from `movsd xmm0, xmm1` in the upper lane?
A: `movq` zeroes bits 127:64 of the destination, while register-source `movsd` preserves them.
Extra: Both move 64 bits, so `movq` is not a drop-in stand-in for `movsd` whenever lane 1 of the destination matters.

---

Q: [Ch07 / Width mismatch] What goes wrong when `movss` is used to load a double?
A: It moves only 32 bits, so the double's upper half is lost and the result is garbage. Use `movsd` for doubles.
Extra: Float vs double is a width choice you make at every mnemonic, because the hardware does not track types.

---

Q: [Ch07 / Aligned moves] A `movaps xmm0, [rbx]` raises SIGSEGV and `si_addr` is 0. Does that prove rbx is NULL?
A: No. Check `rbx mod 16` first. A misaligned `movaps` can fault with a zero address.
Extra: The CPU raises a general-protection fault with no faulting address, so the kernel reports `si_addr` as 0 with RIP on the instruction.

---

Q: [Ch07 / Aligned moves] When must you choose `movups`/`movdqu` over `movaps`/`movdqa`?
A: Whenever you cannot prove the effective address is ≡ 0 mod 16.
Extra: A wrongly assumed alignment is a hard fault, while the unaligned form only costs a little speed.

---

Q: [Ch07 / Stack alignment] What is RSP mod 16 at the first instruction of an x86-64 function, and what is ESP mod 16 on x86-32 under the 16-byte-call convention?
A: RSP mod 16 is 8 and ESP mod 16 is 12.
Extra: Both start from the caller's 16-aligned stack before `call`, minus the pushed return address (8 bytes vs 4).

---

Q: [Ch07 / Stack alignment] System V x86-64 function, no pushes, needs one 16-byte-aligned XMM spill slot and also makes a `call`. What should the `sub rsp, N` be?
A: N = 24 (any 16k + 8), with the slot at `[rsp]`.
Extra: Entry RSP ≡ 8, so `sub rsp, 16` leaves RSP ≡ 8, which misaligns both the slot and the call.

---

Q: [Ch07 / Alignment directives] You wrote `align 16` before a data label but `movaps` still faults. What do you check?
A: The section's own alignment, for example `section .data align=16`, verified with `objdump -h`.
Extra: `align` pads relative to the section start, so it only works if the loader places the section at an alignment of at least 16.

---

Q: [Ch07 / Zeroing idiom] What is the preferred idiom to clear an XMM register, and why?
A: `xorps xmm, xmm`, because its encoding is shorter than `pxor` (no 66 prefix).
Extra: Both clear the whole 128 bits and are equivalent in effect. `xorps` is just the smaller instruction.

---

Q: [Ch07 / Scalar lane preservation] With xmm0 = (lane1 = 7.0, lane0 = 1.0) and xmm1 = (lane1 = 9.0, lane0 = 2.0), what is xmm0 after `addsd xmm0, xmm1`?
A: (lane1 = 7.0, lane0 = 3.0).
Extra: An `sd` op changes only lane 0. It neither sums nor clears lane 1, which is copied forward untouched.

---

Q: [Ch07 / Scalar lane preservation] Which destination bits does `mulss` preserve compared with `mulsd`?
A: `mulss` preserves bits 127:32, and `mulsd` preserves bits 127:64.
Extra: Each scalar op rewrites only its own operand width at the bottom of the register and leaves everything above it.

---

Q: [Ch07 / Conversion] Which instruction implements C `(int)d` for a double, and how does it round?
A: `cvttsd2si`, which truncates toward zero (3.99 → 3, −3.99 → −3).
Extra: The extra `t` means truncate. Plain `cvtsd2si` rounds per the MXCSR mode, which is nearest-even by default, and would give 4 for 3.99.

---

Q: [Ch07 / Conversion] What source register width does `(double)x` need for `long x`, on Linux x86-64 vs Windows x64?
A: Linux (LP64) uses a 64-bit source such as `rax`. Windows uses a 32-bit source such as `eax`, because `long` is 4 bytes there.
Extra: The width of `cvtsi2sd`'s integer source follows the C type's size, not the machine's register size.

---

Q: [Ch07 / Flags] Why can't you branch directly on the result of `addsd` or `cvtsi2sd`?
A: SSE arithmetic and conversions never write EFLAGS, so only a compare such as `ucomisd` can feed a conditional jump.
Extra: A `jz` right after `addsd` tests flags left over from some earlier instruction.

---

Q: [Ch07 / UCOMISD flags] After `ucomisd a, b`, why does `jl` never fire?
A: `jl` tests SF ≠ OF, but `ucomisd` always clears SF and OF, so they are always equal.
Extra: `ucomisd` reports through ZF/PF/CF, so use the unsigned-style jumps (`ja`, `jb`, …).

---

Q: [Ch07 / UCOMISD flags] What do `ucomisd` flags look like for unordered (NaN) operands, and which common jumps then misfire?
A: ZF=PF=CF=1, so `je` and `jb` both fire on NaN.
Extra: Only `ja`/`jae` (which require CF=0) are NaN-safe. For anything else, test `jp` first.

---

Q: [Ch07 / UCOMISD flags] Write the branch to `L` that is taken only if double a (xmm0) < b (xmm1), and is false on NaN.
A: `ucomisd xmm1, xmm0` followed by `ja L`.
Extra: Swapping the operands turns "less" into "above" (CF=0 and ZF=0), which is false when unordered. `jb` after `ucomisd xmm0, xmm1` would wrongly fire on NaN.

---

Q: [Ch07 / UCOMISD flags] How do you branch to `eq` only when doubles a and b are equal, with NaN counted as not equal?
A: `ucomisd xmm0, xmm1` / `jp skip` / `je eq` / `skip:`
Extra: Unordered sets ZF=1 as well as PF=1, so the `jp` check must filter out NaN before `je` is trusted.

---

Q: [Ch07 / ABI classes] Where do the arguments of `double f(int a, double b, int c)` arrive in System V x86-64 vs Windows x64?
A: System V: `edi`, `xmm0`, `esi`. Windows x64: `ecx`, `xmm1`, `r8d`.
Extra: System V keeps independent integer and float counters. Windows uses one positional slot counter, so unused registers appear as holes.

---

Q: [Ch07 / ABI preservation] In System V, why must a `double` that is live across a `call` be spilled to the stack?
A: Every XMM register is caller-saved in System V, so the callee may overwrite any of them.
Extra: Windows x64 differs, since XMM6–XMM15 are callee-saved there. A value kept in `xmm6` survives a call on Windows but not on System V.

---

Q: [Ch07 / ABI preservation] A Windows x64 function wants to use `xmm6` as scratch. What must it do?
A: Save it in the prologue and restore it in the epilogue, because XMM6–XMM15 are callee-saved.
Extra: Saving it with `movaps` needs a 16-byte-aligned stack slot, which ties back to the alignment rules for aligned moves.

---

Q: [Ch07 / Return values] Where does a function return a `double` in System V and Windows x64, and which bits are the value?
A: In `xmm0`, and the value is bits 63:0 only.
Extra: Do not assume the upper lane is zero or meaningful. In x86-32 cdecl a double returns in x87 `st0` instead.

---

Q: [Ch07 / Variadic calls] What must you set besides `xmm0` before `call printf` with one `%f` argument on System V x86-64?
A: `AL` = number of XMM registers used (here 1), for example `mov eax, 1`.
Extra: A variadic callee cannot see argument types. `AL` tells its prologue how many vector registers to save, so too low a value breaks `%f`.

---

Q: [Ch07 / Variadic calls] How is a `double` passed to `printf` on Windows x64 vs x86-32 cdecl?
A: Windows x64 puts it in both the XMM register and the integer register of the same slot (for slot 1, `xmm1` and `rdx`). x86-32 pushes it as two dwords and the caller cleans the stack.
Extra: Windows mirrors the value so a variadic callee can find it in the integer registers without an `AL` count. x86-32 has no register arguments at all.

---

Q: [Ch07 / Stack alignment] Why can a `printf("%f")` call segfault inside libc even though your own code never uses `movaps`?
A: If RSP is not ≡ 0 mod 16 immediately before `call`, libc's own aligned XMM saves can fault.
Extra: With `AL` ≠ 0, the callee's prologue stores XMM args with aligned moves. A misaligned call stack therefore crashes inside `printf`, not in your code.
