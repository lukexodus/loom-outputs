---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Compiler Output] Why can an `-O2` build of a routine look completely different from the `-O0` build while behaving identically?
A: The compiler only has to preserve observable behavior, so register allocation and instruction selection are free to change.
Extra: Different instructions are not a different algorithm. Compare what each build reads, writes, and returns, not the instruction sequence.

---

Q: [Ch8 / Compiler Output] Why does `xor eax, eax` appear before the `cmp` that feeds a `setcc`, and never between the `cmp` and its `jcc`?
A: `xor` clobbers the flags, so it must come before the flag-setting instruction, not after it.
Extra: `setcc` writes only an 8-bit register, so the register is pre-zeroed with `xor` first. Putting `xor` after the `cmp` would destroy the flags `setcc` needs.

---

Q: [Ch8 / Compiler Output] You see `lea eax, [rdi+rdi*2]` followed later by a `cmp`. Why is the `cmp` still needed if `lea` just computed a value?
A: `lea` sets no flags, so no flag state reflects its result.
Extra: This is the same reason `lea` is attractive for arithmetic: it can add and scale without disturbing flags that are live from an earlier instruction.

---

Q: [Ch8 / Compiler Output] The code does `lea eax, [rdi-48]`, `cmp eax, 9`, `ja .not_digit`. How does one unsigned `ja` test both ends of the range 48..57?
A: Subtracting 48 wraps values below 48 around to huge unsigned numbers, so a single unsigned `> 9` test rejects both too-low and too-high inputs.
Extra: This is why the branch must be unsigned `ja`. A signed `jg` would accept the negative results from below-range input.

---

Q: [Ch8 / Compiler Output] A leaf function compiled at `-O0` stores locals at `[rsp-4]` and never executes `sub rsp, N`. What feature is it using, and where does it exist?
A: The red zone, which is guaranteed only on System V x86-64.
Extra: The 128 bytes below RSP are safe from signal handlers there. On Windows x64 or x86-32 the same code would be a bug.

---

Q: [Ch8 / Compiler Output] You must infer a C prototype from a function body only. Which four clues in the body do you read?
A: Argument registers read before being written, which registers are used as `[ ]` pointers, which jcc/cmov/setcc family is used (signedness), and which register holds the result at `ret`.
Extra: A push/pop of preserved registers also tells you which ones the body needed as scratch.

---

Q: [Ch8 / Compiler Output] A listing uses `cmp` + `ja` + an indirect `jmp [table+rax*8]`. What C construct does this idiom most likely implement?
A: A dense `switch` compiled to a jump table.
Extra: The `cmp`/`ja` is the bounds check that sends out-of-range values to `default`. The indirect jump picks the case.

---

Q: [Ch8 / Compiler Output] The same `max`-style routine uses `cmovg` in an x86-64 listing but a branch in a baseline x86-32 build. What explains the difference?
A: A baseline x86-32 target may not assume `cmov` exists, so the compiler falls back to a branch. [Inference]
Extra: Always compare against your own `gcc -S` and `objdump -d -M intel`, because output varies by gcc version and flags.

---

Q: [Ch8 / AT&T Lens] In AT&T syntax `mov $msg, %edi` versus `mov msg, %edi`: what is the difference, and what is the NASM equivalent of each?
A: `$msg` loads the address (NASM `mov edi, msg`); `msg` loads the contents at that address (NASM `mov edi, [msg]`).
Extra: Dropping the `$` still assembles, so the bug is silent. It turns an address into a memory load.

---

Q: [Ch8 / AT&T Lens] Why does `mov $1, (%rax)` require a size suffix (`movl`, `movq`, ...) while `mov $1, %eax` does not?
A: With no `%register` operand, nothing fixes the operand size, so the suffix is mandatory.
Extra: When a register is present it sets the size, so a missing suffix in objdump output does not mean "default 32-bit."

---

Q: [Ch8 / AT&T Lens] Translate AT&T `-8(%rbp,%rcx,4)` into Intel syntax.
A: `[rbp + rcx*4 - 8]`.
Extra: The general form `disp(base,index,scale)` is `[base + index*scale + disp]`, with scale limited to 1, 2, 4, or 8.

---

Q: [Ch8 / AT&T Lens] In AT&T, `cmp %ebx, %eax` followed by `jg` — which comparison does the jump test?
A: It jumps if `eax > ebx`, since AT&T `cmp a, b` sets flags from b − a.
Extra: In Intel syntax this is `cmp eax, ebx`. The flags are identical because the bytes are identical. Only the operand order in the spelling is reversed.

---

Q: [Ch8 / AT&T Lens] You read `call %rax` versus `call *%rax` in AT&T. Which is valid, and why?
A: `call *%rax` is the form for an indirect call through a register. The `*` marks an indirect target for `jmp`/`call` with a register or memory operand.
Extra: Without `*`, the assembler expects a direct symbol or address as the target.

---

Q: [Ch8 / AT&T Lens] Decode `movzbl`, `movsbq`, and `cltq`.
A: `movzbl`: zero-extend byte to long (32-bit). `movsbq`: sign-extend byte to quad (64-bit). `cltq` is `cdqe`, which sign-extends EAX into RAX.
Extra: For `movz`/`movs` the letters read source size then destination size. `cltd` ↔ `cdq`, `cqto` ↔ `cqo`.

---

Q: [Ch8 / AT&T Lens] When does `gcc -S` emit `movabs` rather than plain `mov`?
A: Only when a 64-bit constant does not fit a sign-extended imm32.
Extra: Seeing `movabs` tells you the constant is large or a full 64-bit address, and that you must not paste it into NASM unchanged.

---

Q: [Ch8 / AT&T Lens] Why is it unsafe to paste `objdump -d -M intel` output straight into NASM?
A: It uses objdump-specific spellings such as `DWORD PTR`, `[rip+0x...]`, and `movabs`, which are not NASM source syntax.
Extra: The machine code is the same, but objdump's Intel dialect is a display format, not an assembler dialect. Rewrite sizes as `dword`, symbols as labels, and so on.

---

Q: [Ch8 / AT&T Lens] You get an unfamiliar listing with no indication of syntax. Which syntax do you assume first, and what do you locate before reading further?
A: Assume AT&T, since objdump, GDB, and `gcc -S` default to it. Find the destination at the right-hand end first.
Extra: Guessing Intel order on an AT&T listing swaps source and destination in every instruction.

---

Q: [Ch8 / Hand-Tracing] You are handed an unseen routine. What do you write down before building the four-column trace?
A: A specification hypothesis, formed from skimming reads, writes, saved registers, and loop shape.
Extra: The hypothesis gives you something to test the trace against. A trace without a prediction cannot reveal a misreading.

---

Q: [Ch8 / Hand-Tracing] Why is skimming a routine not a substitute for tracing it?
A: A one-word difference, such as `movsx` versus `movzx`, changes the result and is easy to read past.
Extra: Only an explicit row-by-row trace exposes sign-extension, flag, and width effects that a skim treats as equivalent.

---

Q: [Ch8 / Hand-Tracing] In x86-32 code, you count `[esp+k]` offsets to find arguments. What mistake do you avoid?
A: Forgetting to count every `push` since entry, since each one moves ESP and shifts every later offset by 4.
Extra: At entry the first argument is at `[esp+4]`. After `push ebx`, the same argument is at `[esp+8]`.

---

Q: [Ch8 / Hand-Tracing] After `dec ecx`, can you reuse the carry flag from an earlier `cmp`?
A: Yes, because `inc`/`dec` preserve CF. But they rewrite ZF, SF, and OF, so those must be recomputed.
Extra: This is why a "flag copied forward" trace row is a classic error. Only CF survives.

---

Q: [Ch8 / Hand-Tracing] In x86-64, what happens to bits 63:32 of RAX when you execute `mov eax, ecx`, and why does it matter in a trace?
A: They are zeroed, since any 32-bit register write clears the upper half.
Extra: So `mov eax, ecx` already zero-extends. An extra `mov eax, eax` is redundant, while a 16- or 8-bit write does not zero the upper bits.

---

Q: [Ch8 / Hand-Tracing] A routine traced with one input gave the right answer. Why is that not proof of correctness, and what do you add?
A: That input took only one path. State the preconditions (such as n ≥ 1) and trace a second input that takes a different path.
Extra: A loop traced only with n ≥ 1 never exercises the zero-iteration path, which is where many bugs sit.

---

Q: [Ch8 / Hand-Tracing] You compare your trace's addresses to GDB's and they differ. What should you compare instead?
A: Deltas and values rather than absolute addresses.
Extra: Stack and load addresses vary between runs because of ASLR and environment size, but offsets and contents stay fixed.

---

Q: [Ch8 / Hand-Tracing] You have two builds of one routine that give different results. What is the efficient trace strategy?
A: Trace both and find the first row where their state differs.
Extra: The first divergence points at the instruction or width that causes the bug, rather than at a later symptom.

---

Q: [Ch8 / Hand-Tracing] A Linux-written routine uses EDX as scratch. Why does it break when ported unchanged to Windows x64?
A: On Windows x64 the first two arguments are in RCX and RDX, so writing EDX destroys argument 2.
Extra: On System V, argument 2 is in RSI and RDX is argument 3. Port by re-mapping the argument registers, not by editing individual lines.

---

Q: [Ch8 / Hand-Tracing] Which two checks should hold just before `ret` in any traced routine?
A: ESP/RSP equals its value at entry, and the return value is in EAX/RAX.
Extra: A mismatched stack pointer means an unbalanced push/pop or `ret N` problem, and `ret` would jump to a wrong address.

---

Q: [Ch8 / Authoring] Before writing the first instruction of a routine from a prototype, what do you write down?
A: The argument/return register map for the target ABI.
Extra: Committing to which register holds each argument first prevents mid-routine clobbering and ABI-mixing mistakes.

---

Q: [Ch8 / Authoring] A parameter is `size_t n` on x86-64. Why write `test rdx, rdx` rather than `test edx, edx`?
A: A `size_t` is 64 bits, and `test edx, edx` ignores the upper 32, so a count like 2^32 would be treated as zero.
Extra: Porting a 32-bit width (`ecx`, `edx`) into a 64-bit `size_t` test is a common authoring bug.

---

Q: [Ch8 / Authoring] On x86-64 a 32-bit `int` index arrives in EDI. What must you do before using RDI in an address, and does it differ for signed versus unsigned?
A: Signed: `movsxd rdi, edi`. Unsigned: `mov edi, edi`, which zero-extends.
Extra: The upper 32 bits of RDI are not guaranteed by the ABI to be anything meaningful for a 32-bit argument.

---

Q: [Ch8 / Authoring] Why decide whether byte data is signed or unsigned first when authoring a routine?
A: That decision picks `movzx` versus `movsx` and the entire Jcc family (`jb/ja` versus `jl/jg`).
Extra: Deciding later means rewriting both the extension and every conditional jump.

---

Q: [Ch8 / Authoring] A routine's count may be zero. Why choose a pre-test loop with `test`/`jz` at the top rather than a bottom-test loop?
A: A bottom-test loop always executes the body once, which reads or writes memory when the count is 0.
Extra: The `do-while` shape is shorter but only valid when n ≥ 1 is guaranteed.

---

Q: [Ch8 / Authoring] In `mem_cmp`, what invariant holds at the top of each loop lap?
A: The first `n_original − ECX` bytes of each buffer are equal, and ECX counts the bytes remaining.
Extra: This states both what is done and what is left, so each lap's exit conditions can be checked against it.

---

Q: [Ch8 / Authoring] Why must `inc` or `dec` never sit between a flag-setting instruction and its Jcc?
A: They overwrite ZF, SF, and OF, so the Jcc would test the wrong result.
Extra: Reorder so the flag-setting instruction is the last one before the jump, or recompute the condition.

---

Q: [Ch8 / Authoring] What hidden bug does an early `ret` introduce in a routine that saves registers in its prologue?
A: It can skip the epilogue pops, leaving the stack unbalanced and preserved registers corrupted.
Extra: Jump to a single shared epilogue instead of duplicating `ret` at each exit.

---

Q: [Ch8 / Authoring] What goes wrong if a stdcall routine ending in `ret 8` is called by a cdecl caller?
A: The callee pops the arguments and the caller pops them again, leaving the stack off by 8 bytes.
Extra: The caller and callee must agree on who cleans up. With cdecl the caller cleans and the routine ends in plain `ret`.

---

Q: [Ch8 / Authoring] Your routine passes its happy-path test. Which inputs should you try next?
A: `0`, `-1`, `0xFF`, the last byte of a buffer, and an odd address.
Extra: A passing happy path says nothing about boundary values, sign extension, or alignment, which are where most hand-written assembly fails.

---

Q: [Ch8 / Authoring] A routine uses no string instructions (`movs`, `cmps`). What must be true about DF?
A: DF stays clear and untouched.
Extra: The ABI requires DF clear at call and return. A routine that sets it without clearing it can break any later string operation.

---

Q: [Ch8 / Authoring] Moving a routine to a new ABI, why walk a six-row divergence checklist instead of patching the old code?
A: Patching leaves residual assumptions about argument registers, stack layout, preserved registers, and cleanup. The checklist forces each one to be re-decided.
Extra: Missed ABI differences, such as Windows x64 shadow space, do not show up on a happy-path test.

---

Q: [Ch8 / Authoring] A test fails. What is the efficient way to find the cause?
A: Triage by symptom, then find the first row of your trace table where GDB's state disagrees.
Extra: The first disagreement localizes the faulty instruction, rather than the later symptom.

---

Q: [Ch8 / Syscall Programs] A spec for a small systems program asks for "average line length." Why is it a spec gap to leave out the zero-line case?
A: An empty input would cause a division by zero, so the spec needs an explicit exit-code row for that case.
Extra: Fill the four spec slots (inputs, outputs, errors, exit codes) before coding, and treat any empty slot as a missing requirement.

---

Q: [Ch8 / Syscall Programs] A syscall just returned. What three-way branch comes before you use the value?
A: Negative (error), zero (EOF or nothing), positive (success with a count).
Extra: Treating zero as success is how a `write` returning 0 turns into an infinite loop.

---

Q: [Ch8 / Syscall Programs] Why does a `write` loop test with `jle` rather than `js` after the call?
A: `js` catches only negatives, so a return of 0 would loop forever without making progress. `jle` catches 0 too.
Extra: A separate `jz` to a failure path also works. The point is that zero progress must exit the loop.

---

Q: [Ch8 / Syscall Programs] Why is one `read` followed by one `write` incorrect for copying input to output?
A: `read` may return fewer bytes than requested and `write` may be partial, so the program needs an outer read-until-0 loop and an inner write-until-drained loop.
Extra: Inside the write loop, `p + remaining` stays equal to the end of the current chunk.

---

Q: [Ch8 / Syscall Programs] Which registers can hold loop state across an x86-64 Linux `syscall`, and why?
A: Any except RAX, RCX, and R11.
Extra: `syscall` returns its result in RAX and the kernel uses RCX and R11 to save RIP and RFLAGS.

---

Q: [Ch8 / Syscall Programs] On x86-32 `int 0x80`, which register is destroyed by a syscall, and what must you do with EBX/ECX/EDX each time?
A: EAX is overwritten by the return value, and EBX/ECX/EDX should be reloaded before each call.
Extra: Keep loop state in registers the kernel does not touch, such as ESI and EDI, and reload the argument registers explicitly.

---

Q: [Ch8 / Syscall Programs] What goes wrong using x86-64 syscall numbers in an `int 0x80` program?
A: The numbers differ (x86-64: read 0, write 1, exit 60; x86-32: read 3, write 4, exit 1), so you invoke the wrong syscall.
Extra: The calling convention and number table go together. Mixing them runs a different syscall or fails with an error.

---

Q: [Ch8 / Syscall Programs] Why use `test rax, rax` rather than `test eax, eax` on a 64-bit syscall result?
A: A 64-bit result can have a nonzero upper half that the 32-bit test ignores. `test rax, rax` is correct for the full value.
Extra: Using `eax` happens to work for small counts, which is why it persists as a fragile habit.

---

Q: [Ch8 / Syscall Programs] Why must you check `argc` (or test for the NULL terminator) before dereferencing `argv[i]`?
A: Past the end, `argv[i]` is NULL or out of bounds, so dereferencing it faults.
Extra: `argv` ends with a NULL pointer, so either bound works. Use an unsigned compare such as `jb`/`ja` on counts.

---

Q: [Ch8 / Syscall Programs] `echo $?` shows 139 after your program runs. What does that tell you, and what is your first GDB step?
A: A value of 128 or more means a signal killed it (139 = 128 + 11, SIGSEGV). Reproduce under GDB and start with `x/i $pc`.
Extra: Reading the faulting instruction tells you whether the crash was a bad dereference or a bad control transfer.

---

Q: [Ch8 / Syscall Programs] In GDB, `x/i $pc` says it cannot read memory at that address. What should you suspect?
A: A `ret` or `jmp` target, not the last arithmetic instruction, since the program counter itself points at unmapped memory.
Extra: A corrupted return address or unbalanced stack is the usual cause. Check the stack for the value `ret` would pop.

---

Q: [Ch8 / Syscall Programs] Why does `_start` never execute `ret`, yet helpers must restore RSP before theirs?
A: `_start` has no caller to return to, so it ends with `exit`. A helper's `ret` pops a return address, so RSP must equal its entry value just before it.
Extra: Executing `ret` from `_start` pops `argc` and jumps to that value, which crashes.

---

Q: [Ch8 / Syscall Programs] For a byte range check on an input character (say `'0'..'9'`), why use `sub` then a single unsigned compare, not a signed `jl`?
A: The unsigned compare after the subtraction rejects both too-low and too-high values through wraparound, while a signed `jl` misreads the wrapped negatives.
Extra: This is the same trick seen in compiler output, and it works only with an unsigned Jcc.
