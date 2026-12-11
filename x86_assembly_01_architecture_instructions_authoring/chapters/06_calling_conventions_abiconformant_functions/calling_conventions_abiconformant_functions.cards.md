---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Function Contracts] A C prototype gives you the *what* and *how big* of a call. Which question does it leave unanswered, and what answers it?
A: It does not say *where* each value lives (register, stack slot, which one). The calling convention answers that.
Extra: A prototype fixes only the return type, name, and ordered typed parameters. Placement is a separate platform contract.

---

Q: [Ch06 / Function Contracts] Why does `unsigned` change how you write the assembly even though it never changes a type's size?
A: It changes the *reading* of the bits: zero extension instead of sign extension, and the JB/JA family instead of JL/JG.
Extra: The `cmp` is identical either way. The data's type picks the extension and the conditional.

---

Q: [Ch06 / Function Contracts] Which common C integer type has a different size on Linux x86-64 than on Windows x64, and what are the two sizes?
A: `long`: 8 bytes under LP64 (Linux), 4 bytes under LLP64 (Windows). Pointers are 8 on both.
Extra: This is why GAS `.long` (always 4 bytes) must not be assumed to match C `long`.

---

Q: [Ch06 / x86-32 cdecl] Why does the first C argument sit at `[ebp+8]` in the callee even though a caller pushes arguments right to left?
A: The first argument is pushed *last*, so it sits at the lowest address among the arguments, nearest the return address. With the frame built, that is 8 bytes above EBP.
Extra: The stack grows toward lower addresses, so the first push becomes the last argument. `[ebp]` holds saved EBP and `[ebp+4]` the return address.

---

Q: [Ch06 / x86-32 cdecl] A caller pushes three 4-byte arguments and calls a cdecl function. What must it do after the `call`, and why?
A: `add esp, 12`: 4 × 3 bytes. Under cdecl the callee's plain `ret` pops only the return address.
Extra: The invariant is that ESP after cleanup equals ESP before the first argument push. Remember `add` rewrites the flags.

---

Q: [Ch06 / x86-32 cdecl vs stdcall] Contrast who removes the stack arguments and which `ret` form is used in cdecl versus stdcall.
A: cdecl: the caller removes them (`add esp, N`) and the callee uses plain `ret`. stdcall: the callee removes them with `ret N`.
Extra: Both push right to left and read arguments at `[ebp+8]…`. Only the cleanup responsibility differs.

---

Q: [Ch06 / stdcall] What exactly does `ret 12` do, and what is the unit of the operand?
A: It pops the return address, then adds 12 **bytes** to ESP.
Extra: The callee knows its own argument byte count, so it can encode it in `ret N` (`C2 iw`) and the caller issues no `add esp`.

---

Q: [Ch06 / Convention mismatch] A caller assumes cdecl, but the callee is stdcall with three 4-byte arguments. What goes wrong?
A: ESP ends up off by 12: the callee already removed the arguments and the caller's `add esp, 12` removes them again. A later `pop` or `ret` then reads the wrong slot.
Extra: The error surfaces far from the cause, at a later `ret` or `pop`, not at the mismatched call.

---

Q: [Ch06 / fastcall] Why can fastcall pass arguments 1 and 2 in ECX and EDX without breaking the shared x86-32 register contract?
A: ECX and EDX are scratch (caller-saved) in every x86-32 convention, so the caller already expects them to be clobbered.
Extra: The preserved set EBX, ESI, EDI, EBP is unchanged, and the EAX return register is shared across cdecl, stdcall, and fastcall.

---

Q: [Ch06 / Reading unknown x86-32 code] A function ends in plain `ret`. Why can't you conclude it is cdecl, and what do you check instead?
A: A fastcall function with at most 2 arguments, or any function with 0 arguments, also ends in plain `ret`. Check whether it reads ECX or EDX before writing them, since those reads mark them as inputs.
Extra: If only ECX is read, thiscall is the candidate. Track ESP rather than pattern-matching one instruction.

---

Q: [Ch06 / Name decoration] Why do convention mismatches link silently on Linux ELF but often not on Windows x86-32?
A: Windows toolchains decorate names (`_f@N` for stdcall, `@f@N` for fastcall), so a mismatched declaration usually produces an unresolved symbol. Linux ELF does not decorate names, so the mismatch links and fails at run time.
Extra: Silent linking moves the failure from build time to a wrong ESP at run time.

---

Q: [Ch06 / System V AMD64] A routine is called as `f(a, b, c, d)` from C on Linux x86-64. Which registers hold the four arguments, and what changes if the fourth is a `syscall` argument instead?
A: Function call: RDI, RSI, RDX, RCX. For `syscall`, argument 4 goes in R10 and the syscall number goes in RAX.
Extra: `syscall` clobbers RCX (it holds the return RIP), so RCX cannot carry an argument. Mnemonic: "Diane's Silk Dress Costs $89" gives RDI, RSI, RDX, RCX, R8, R9.

---

Q: [Ch06 / System V AMD64] A routine receives a 32-bit `int` in EDI and uses it as an array index in a 64-bit address calculation. What must you do first, and why?
A: Sign-extend it with `movsxd rdi, edi`. The upper 32 bits of RDI may hold junk, and even if they are zero, a negative `int` is wrong as a 64-bit number.
Extra: For `unsigned`, `mov edi, edi` zero-extends. For `char`/`short`, use `movsx`/`movzx` from the narrow register name.

---

Q: [Ch06 / System V AMD64] Your routine body uses `div` (or `cqo`) and also needs argument 3. What must you do before the division?
A: Move argument 3 out of RDX into another register first.
Extra: `div`/`cqo` read or write RDX. The same logic applies to a CL shift count and argument 4 in RCX.

---

Q: [Ch06 / System V AMD64] Where do stack-passed arguments start at function entry on x86-64 System V, and who removes them?
A: At `[rsp+8]`, one 8-byte slot each (`[rbp+16]` with a frame pointer). The caller removes them.
Extra: `[rsp]` holds the return address at entry. The offset is 8, not the cdecl-style 4, because the return address is now 8 bytes.

---

Q: [Ch06 / Preserved sets] On System V x86-64, a routine must keep a value alive across a `call` it makes. Where may it put the value?
A: In a callee-saved register (RBX, RBP, R12–R15), after pushing it at entry and popping it in reverse order, or in memory. Scratch registers will not survive the call.
Extra: RDI and RSI are scratch here, so carrying cdecl habits (treating them as preserved) is an error.

---

Q: [Ch06 / Stack alignment] Why is RSP ≡ 8 (mod 16) at the first instruction of an x86-64 function, and what restores alignment?
A: The caller had RSP ≡ 0 (mod 16) before `call`, and `call` pushed an 8-byte return address. One `push rbp` (or `sub rsp, 8`) restores 0 mod 16.
Extra: Frame budget rule: the bytes subtracted since entry, T, must satisfy T ≡ 8 (mod 16) before any `call`.

---

Q: [Ch06 / Stack alignment] Why does a misaligned RSP often show up as a `SIGSEGV` far from the actual mistake?
A: The fault comes from an aligned vector instruction on an `rsp`-relative address, typically deep inside a library routine, not from the instruction that misaligned the stack.
Extra: Diagnose with `p $rsp & 0xf` and `x/i $pc` at the fault. Skipping alignment may or may not fault, depending on libc and format directives.

---

Q: [Ch06 / Red zone] Why is using `[rsp-8]` as scratch safe in a leaf function but unsafe in a function that calls another?
A: `call` pushes its return address at `[rsp-8]`, overwriting whatever you stored there. A leaf makes no calls, so nothing overwrites the red zone.
Extra: The red zone is `[rsp-128 … rsp-1]` on System V x86-64 only. There is none on Windows x64 or x86-32.

---

Q: [Ch06 / Red zone] Why is the red zone exactly 128 bytes, and not "as much as you like"?
A: Signal handlers write below `rsp-128`, so only the 128 bytes above that boundary are protected from asynchronous clobbering.
Extra: The limit applies only to leaf functions that stay within the 128 bytes.

---

Q: [Ch06 / Windows x64] At callee entry on Windows x64, what is the address range of the shadow space, and where is argument 5?
A: The shadow space spans `[rsp+8]` to `[rsp+39]` (32 bytes above the return address). Argument 5 is at `[rsp+40]`.
Extra: Integer/pointer arguments 1–4 travel in RCX, RDX, R8, R9. The caller must always allocate the 32 bytes.

---

Q: [Ch06 / Windows x64] Why must a Windows x64 caller always allocate shadow space, even for a callee that takes no arguments?
A: A callee may spill to its home slots without checking. If the caller did not allocate them, the spill lands in the caller's own frame.
Extra: The callee is free to use those 32 bytes as scratch, which is why they do not hold meaningful arguments.

---

Q: [Ch06 / Windows x64 vs System V] A System V routine using `rep movsb` clobbers RDI and RSI freely. What must change when porting it to Windows x64?
A: Save and restore RDI and RSI, because they are callee-saved on Windows. For a call-free routine, parking them in unused volatile registers is also valid.
Extra: Porting by renaming registers alone is not enough. The preserved set differs between the two ABIs.

---

Q: [Ch06 / Windows x64] A Windows x64 function is entered at RSP ≡ 8 (mod 16) and will make a call that needs 32 bytes of shadow space. What `sub rsp, N` keeps the stack aligned before the `call`?
A: `sub rsp, 40` (or 40 plus any multiple of 16). Subtracting only 32 leaves RSP ≡ 8 (mod 16).
Extra: The shadow space, stack arguments, and padding together must total a value ≡ 8 (mod 16) to return RSP to 0 mod 16.

---

Q: [Ch06 / Windows x64 vs x86-32] A Windows x64 function takes six integer arguments. Which "who cleans up" trick from x86-32 stdcall is unavailable, and who removes the stack arguments?
A: `ret N` is unavailable, as there is no stdcall/fastcall split on x64. The caller cleans up.
Extra: Each stack argument occupies an 8-byte slot, and there is no red zone to fall back on either.

---

Q: [Ch06 / Calling libc] Why must a NASM program linked with `gcc` define `main` rather than `_start`?
A: `gcc` links in `crt1.o`, which supplies `_start`. A second `_start` typically causes a duplicate-symbol link error.
Extra: `crt1.o`'s `_start` sets things up and then calls `main`.

---

Q: [Ch06 / Calling libc] Why does `main` begin with RSP ≡ 8 (mod 16) on x86-64, and what does that imply before your own call to `printf`?
A: `main` is entered via a `call`, which pushed an 8-byte return address. One `push` or `sub rsp, 8` re-aligns the stack before your `call`.
Extra: On x86-32 the entry state is ESP ≡ 12 (mod 16), and argument pushes also count toward alignment.

---

Q: [Ch06 / Variadic calls] Why does the x86-64 caller of `printf` execute `xor eax, eax` first, and why is the stack cleanup different from x86-32?
A: Before a variadic call, AL conveys how many vector registers carry arguments, so zero means none. On x86-32 only the caller knows the variadic argument count, so it cleans the stack (`add esp, N`).
Extra: The caller always cleans up for variadic functions. x86-32 pushes arguments right to left.

---

Q: [Ch06 / Calling libc] Your `main` calls `printf` and then returns. Why might the program's exit status be wrong, and what is the fix?
A: `printf` returns the number of characters printed in EAX/RAX, and that value becomes `main`'s exit status. Move your own status into EAX (for example `xor eax, eax`) before `ret`.
Extra: Bypassing libc's exit path with a raw `exit` syscall can also lose buffered `printf` output when stdout is not a terminal.

---

Q: [Ch06 / Calling libc] What happens at `call printf wrt ..plt`, and why is the call target not libc's address directly?
A: `call` lands on a PLT stub, which jumps through a GOT slot. The loader fills that slot with libc's address, at startup or at first call.
Extra: In 32-bit code, absolute addresses such as `push dword fmt` need `-no-pie`. 64-bit `[rel sym]` and `wrt ..plt` work in both modes.

---

Q: [Ch06 / Lab method] What is the order of work before writing the first instruction of an ABI-conformant routine, and why count live values early?
A: Spec → prototype → argument map → register plan → body. Counting live values against scratch registers early shows whether you will have to save callee-saved registers.
Extra: Discovering a register shortage mid-body forces a rewrite of prologue, epilogue, and every use.

---

Q: [Ch06 / Lab method] Your routine passes the C harness you wrote. Why is that insufficient evidence of ABI conformance, and what two checks add the missing evidence?
A: Your own callers may happen to tolerate the clobbers. Run a second caller that dirties registers (`other_caller`, `call_dirty`) and compare callee-saved registers and RSP/ESP at `ret` against their values at entry.
Extra: "The caller doesn't use ESI/RBX" is a trap, since you cannot see every caller. Save what you touch.

---

Q: [Ch06 / Lab traps] A `dec ecx` / `jnz` loop receives a count of 0. What happens, and what guard prevents it?
A: ECX wraps to 0xFFFFFFFF and the loop runs about 2³² times. Guard the entry with `test ecx, ecx` / `jz`.
Extra: Always test the empty-input case. Also avoid clobbering flags between a `cmp` and its `jcc`.

---

Q: [Ch06 / Lab traps] You compare two `uint32_t` values and pick `jg` after `cmp`. Why is that wrong, and what is the fix?
A: `jg` interprets the result as signed. For unsigned data use `ja`/`jae`/`jb`/`cmova`.
Extra: The `cmp` is identical either way. The conditional alone encodes signedness.
