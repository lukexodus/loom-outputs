---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / JMP Displacement] A 2-byte `EB FC` sits at address `0x1000`. Where does it jump?
A: `0x0FFE`.
Extra: `0x1002 - 4`: the displacement is measured from the next instruction, because fetch has already advanced EIP/RIP.

---

Q: [Ch04 / JMP Encoding] Why does `EB FE` loop forever on itself?
A: Its displacement is -2, which exactly cancels its own 2-byte length.
Extra: Contrast `EB 00`, which lands on the next instruction.

---

Q: [Ch04 / JMP Reach] A short `jmp` starts at `0x400000`. What is the farthest forward address it can reach?
A: `0x400081`.
Extra: The next instruction is at `0x400002`, and `rel8` adds at most +127.

---

Q: [Ch04 / Indirect JMP] What differs between the targets of `jmp rax` and `jmp [rax]`?
A: `jmp rax` goes to the address in RAX. `jmp [rax]` loads the target from the memory RAX points to.
Extra: AT&T syntax writes these as `jmp *%rax` and `jmp *(%rax)`.

---

Q: [Ch04 / Jump Tables] You port `jmp [table + ecx*4]` to an x86-64 table of code addresses. What must the scale become, and why?
A: 8, because each code address is now 8 bytes.
Extra: A scale of 4 would read at the wrong offsets and splice pieces of neighboring entries.

---

Q: [Ch04 / Jump Tables] Why does `and ecx, 3` safely bound a 4-entry table index, while no single `and` mask does so for a 5-entry table?
A: Masking with 3 yields exactly 0 to 3. A mask can only produce that kind of exact range for a power-of-two size.
Extra: For 5 entries, use an unsigned check such as `cmp ecx, 4` / `ja default`.

---

Q: [Ch04 / Jcc and Flag Lifetime] You see `cmp eax, 5` / `inc ebx` / `je done`. What does `je` actually test?
A: Whether `inc ebx` produced zero.
Extra: `Jcc` reads only the current flags, and `inc` overwrote the ZF that `cmp` set.

---

Q: [Ch04 / Jcc and Flag Lifetime] Why can `mov ecx, 0` sit between a `cmp` and its `Jcc`, while `xor ecx, ecx` cannot?
A: `mov` leaves the flags alone, but `xor` rewrites them.
Extra: Both zero the register, but only `xor` would force ZF=1 here.

---

Q: [Ch04 / TEST] How do you branch when any of bits 0 or 3 of EAX is set?
A: `test eax, 9` then `jnz`.
Extra: `TEST` ANDs for flags only, so EAX is preserved.

---

Q: [Ch04 / Compare Width] RAX = `0x0000000100000000`. Why do `cmp eax, 0` and `cmp rax, 0` give different `je` outcomes?
A: EAX is zero, so `je` is taken. RAX is nonzero, so it is not.
Extra: Flags describe only the operand width being compared.

---

Q: [Ch04 / Signed vs Unsigned] EAX = `0xFFFFFFFF`. After `cmp eax, 1`, which is taken: `jl` or `jb`?
A: `jl` only.
Extra: The same bits mean -1 when signed and 4294967295 when unsigned.

---

Q: [Ch04 / Signed vs Unsigned] What decides whether you follow a `cmp` with `jg` or `ja`?
A: The intended type of the data: `jg` for signed, `ja` for unsigned.
Extra: `cmp` itself is type-blind and sets CF, ZF, SF and OF together.

---

Q: [Ch04 / JL Condition] Why does `jl` test SF≠OF instead of just SF=1?
A: Signed overflow inverts the result's sign, and OF says when to flip SF's meaning.
Extra: `js` reports only the result's top bit, not an ordering.

---

Q: [Ch04 / Signed Overflow] AL = -128 and BL = 1. After `cmp al, bl`, why is `jl` taken although `js` is not?
A: The result wraps to `0x7F`, giving SF=0 and OF=1, so SF≠OF.
Extra: The true difference, -129, does not fit in a signed byte.

---

Q: [Ch04 / Signed vs Unsigned Boundary] When can signed and unsigned orderings of two same-width operands disagree?
A: Only when their top bits differ.
Extra: With matching top bits, both interpretations rank the pair the same way.

---

Q: [Ch04 / Structured Code] You lower `if (x < y) { body }` with signed values. Which jump follows `cmp x, y`?
A: `jge` past the body.
Extra: A skipping jump uses the opposite condition, and the opposite of `<` is `>=`, not `>`.

---

Q: [Ch04 / Structured Code] Why does a `do { } while (x != 0)` back-edge use `jnz` after `test x, x`, without inverting the condition?
A: The jump repeats the loop, so it is taken exactly when the source condition is true.
Extra: Invert for jumps that skip or leave.

---

Q: [Ch04 / if-else] The `jmp .done` before `.else:` is missing. What happens when the condition is true?
A: The `then` block runs and execution falls straight into the `else` block.
Extra: A label does not stop execution.

---

Q: [Ch04 / Pre-test Loop] A `while` loop that exits only through its test runs its body 7 times. How many times does the test run?
A: 8.
Extra: The final test is the one that fails and exits.

---

Q: [Ch04 / Countdown Loop] Why does a `dec ecx` / `jnz` loop need a guard when the count can be zero?
A: The body runs first, then `dec` wraps 0 to `0xFFFFFFFF` and the loop continues.
Extra: Post-test loops always execute at least once unless guarded.

---

Q: [Ch04 / Countdown Addressing] ECX counts from n down to 1 over a dword array at EBX. What address reaches the matching element?
A: `[ebx + ecx*4 - 4]`
Extra: Valid indices are n-1 down to 0, one less than the counter.

---

Q: [Ch04 / SETcc] After `cmp ecx, edx` / `setl al`, why is it unsafe to use all of EAX as the 0/1 result?
A: `setl` writes only AL, so bits 31:8 keep stale data.
Extra: Widen with `movzx eax, al`, or zero EAX before the `cmp`.

---

Q: [Ch04 / SETcc] Why must `xor eax, eax` come before the `cmp`, not between the `cmp` and `setcc`?
A: `xor` would overwrite the flags that `setcc` needs.
Extra: This pre-zeroing works only if EAX is not an input to the comparison.

---

Q: [Ch04 / CMOVcc] Starting from `mov eax, edi`, how do you finish computing the unsigned maximum of EDI and ESI?
A: `cmp edi, esi` then `cmovb eax, esi`.
Extra: The default is already in the destination; `cmovl` would be the signed choice.

---

Q: [Ch04 / CMOVcc vs Branch] Why can't `cmovnz eax, [rbx]` safely guard against RBX being null?
A: The memory source is read even when the condition is false, so it still faults.
Extra: A guarded load needs a branch that skips the access.

---

Q: [Ch04 / CMOVcc in x86-64] RAX has nonzero upper bits and `cmovz eax, ecx` runs with ZF=0. What is in bits 63:32 afterward?
A: Zero.
Extra: A 32-bit `CMOVcc` zero-extends its destination whether or not the condition holds.

---

Q: [Ch04 / Clamp] Why does clamping to both a low and a high bound need a second `cmp`?
A: Each bound is a separate comparison, and `CMOVcc` does not update the flags.
Extra: Without it, the second `CMOVcc` still reads the low-bound result.

---

Q: [Ch04 / REP STOS] You fill a 64-byte buffer with `rep stosd`. What count goes in ECX?
A: 16.
Extra: ECX counts elements, not bytes.

---

Q: [Ch04 / REP Count] Why can `mov cl, 10` before `rep movsb` copy far more than 10 bytes?
A: The upper bits of the count register keep their old value.
Extra: `mov ecx, 10` writes the full count, and also clears bits 63:32 in 64-bit mode.

---

Q: [Ch04 / Direction Flag] You shift `buf[0..n-1]` right by one byte with `rep movsb`. Why copy descending?
A: Ascending would overwrite source bytes before they are read.
Extra: Use `std` with RSI and RDI at the last source and destination bytes, then `cld`.

---

Q: [Ch04 / Direction Flag] Why must `std` be undone with `cld` before calling compiled code?
A: The ABI lets compiled code assume DF=0.
Extra: Its string operations would otherwise walk backward through the wrong memory.

---

Q: [Ch04 / SCAS] `repne scasb` finds the target byte. How do you get its zero-based index from EDI and the start address?
A: `EDI - start - 1`
Extra: EDI advances after each comparison, including the matching one (assuming DF=0).

---

Q: [Ch04 / SCAS Result] After `repne scasb`, ECX = 0. Why can't you conclude the byte was absent?
A: It may have matched on the last element, so check ZF.
Extra: ECX records how much count remains, not whether a match occurred.

---

Q: [Ch04 / REP Boundary] `repne scasb` starts with ECX = 0. Why is a following `je found` dangerous?
A: No comparison runs, so `je` reads a stale ZF.
Extra: A zero count changes no state, so handle empty input explicitly.

---

Q: [Ch04 / Raw Syscalls] After a raw x86-64 Linux `syscall`, how is a failure reported?
A: RAX holds `-errno`, in the range -4095 to -1.
Extra: The `-1` plus `errno` convention belongs to the C library wrapper.

---

Q: [Ch04 / read Loop] You request 4096 bytes and `read` returns 100. How many bytes should you process?
A: Exactly 100, then call `read` again.
Extra: A short read is not EOF; only a return of 0 is.

---

Q: [Ch04 / write Loop] `write` returns a positive count smaller than requested. What must change before retrying?
A: Advance the pointer and reduce the remaining length by that count.
Extra: Pointer plus bytes left must stay equal to the end of the valid data.

---

Q: [Ch04 / Filter State] A word-counting filter has an `in_word` flag. Where must it be initialized?
A: Once, before the `read` loop.
Extra: Resetting it per chunk would count a word split across two reads twice.

---

Q: [Ch04 / DIV Loop] Why must EDX be set before every 32-bit unsigned `div`, not just the first?
A: The dividend is EDX:EAX, and the previous `div` left its remainder in EDX.
Extra: Stale high bits give a wrong quotient or raise a divide error.

---

Q: [Ch04 / Syscall Clobbers] A loop counter kept in RCX goes wrong after a `write` syscall. Why?
A: The `syscall` instruction overwrites RCX.
Extra: It saves the return RIP in RCX and RFLAGS in R11, while RAX receives the result.

---

Q: [Ch04 / Testing Filters] Why run a filter with a deliberately tiny buffer?
A: It forces input to span many reads, exposing state wrongly reset between chunks.
Extra: One short sample that fits in a single chunk can hide these bugs.
