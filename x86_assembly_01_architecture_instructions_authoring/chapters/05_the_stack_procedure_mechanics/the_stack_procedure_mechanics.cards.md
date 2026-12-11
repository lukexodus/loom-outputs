---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch05]
status: draft
---

[Ch05 / PUSH order] · Causal  
Q: ESP = 0xFFFFD000. After `push eax`, why is EAX stored at 0xFFFFCFFC and not at 0xFFFFD000?
A: PUSH subtracts 4 from ESP first, then stores at the new ESP.
Extra: `[SP]` must always be the top item, so the pointer moves down before the store; storing first would overwrite the current top.

---

[Ch05 / POP vs memory] · Contrast  
Q: After `pop ebx`, what has happened to the bytes in the slot that was just popped?
A: Nothing. They stay in memory unchanged; only ESP moved up by 4.
Extra: POP never writes memory, which is why stale data and old return addresses remain readable below the stack pointer until a later push overwrites them.

---

[Ch05 / Net SP change] · Transfer  
Q: x86-64, RSP = 0x7fffffffe0a0 at entry. The routine executes 3 full-width pushes and 1 pop. What is RSP now?
A: 0x7fffffffe090.
Extra: Net change = W × (pushes − pops) = 8 × 2 = 16 bytes downward.

---

[Ch05 / Slot read vs POP] · Contrast  
Q: How does `mov rax, [rsp+8]` differ from `pop rax` in its effect on the stack?
A: The `mov` reads the second slot and leaves RSP unchanged; `pop` reads the top slot and adds 8 to RSP.
Extra: `[rsp+k]` is an ordinary load at address RSP + k. Only push, pop, call, ret, and explicit arithmetic move the pointer.

---

[Ch05 / Little-endian slot] · Transfer  
Q: x86-32: after `push 0x11223344`, which byte sits at the address ESP now holds?
A: 0x44.
Extra: Little-endian stores the least significant byte at the lowest address, and ESP is the lowest address of the slot.

---

[Ch05 / Push width in 64-bit mode] · Boundary  
Q: Why does NASM reject `push eax` in 64-bit mode?
A: 64-bit mode has no 32-bit push. Full-width pushes there are 8 bytes, so you write `push rax`.
Extra: The slot width follows the mode (4 bytes on x86-32, 8 on x86-64), and the operand must match it.

---

[Ch05 / CALL vs JMP] · Contrast  
Q: Why can't a routine reached by `jmp` end in `ret` the way a routine reached by `call` can?
A: `jmp` pushes nothing, so the top of the stack holds no return address for `ret` to pop.
Extra: `call` is `jmp` plus a push of the next instruction's address. `ret` simply pops whatever happens to be on top.

---

[Ch05 / RET trusts the pointer] · Causal  
Q: A routine does `push ebx` at entry and returns with `ret` without popping. What value ends up in EIP?
A: The caller's saved EBX value.
Extra: RET loads `[ESP]` into EIP and does not check what was stored there. One stack holds both return addresses and data.

---

[Ch05 / Silent bad return] · Boundary  
Q: Does an unbalanced `ret` always crash?
A: No. If the popped value happens to be a valid code address, execution continues silently at the wrong place.
Extra: A fault occurs only when the popped value is not executable. A wrong but valid address produces wrong behavior with no crash to warn you.

---

[Ch05 / Flags across CALL] · Boundary  
Q: `cmp eax, ebx` is followed by `call f`, and `f` consists of only `ret`. Is ZF from the `cmp` still valid after the return?
A: Yes. CALL and RET do not change flags.
Extra: Any flag-setting instruction inside a real callee body destroys those flags, so flags do not survive a call in practice.

---

[Ch05 / Nested return order] · Transfer  
Q: `main` calls `A`, and `A` calls `B`. At B's first instruction, where does the return address in `[rsp]` point?
A: Into `A`, at the instruction after A's `call B`.
Extra: Nested calls return innermost-first. The return address into `main` sits one slot higher, deeper in the stack.

---

[Ch05 / Return slot in a frame] · Transfer  
Q: x86-64, after `push rbp` / `mov rbp, rsp`: what is at `[rbp+8]`?
A: The return address.
Extra: `push rbp` placed the saved RBP at `[rbp]`, directly below the slot that `call` filled. On x86-32 the return address is at `[ebp+4]`.

---

[Ch05 / Local offsets sign] · Causal  
Q: Why are locals addressed as `[ebp-k]` and not `[ebp+k]`?
A: `sub esp, n` reserves the locals below EBP. Positive offsets reach the saved EBP, the return address, and the caller's data.
Extra: Writing a "local" at `[ebp+k]` overwrites frame bookkeeping, typically the return address at `[ebp+4]`.

---

[Ch05 / lea vs mov for buffers] · Contrast  
Q: A 32-byte buffer lives at `[rbp-32]`, and a read syscall needs its location in RSI. `lea rsi, [rbp-32]` or `mov rsi, [rbp-32]`?
A: `lea`, which computes the address. `mov` would load 8 bytes of the buffer's contents.
Extra: Anything that needs a location, such as a syscall buffer argument, needs the address, not the data stored there.

---

[Ch05 / Missed epilogue path] · Causal  
Q: A routine does `push ebp; mov ebp, esp; sub esp, 8`, and one of its two exit paths skips the epilogue before `ret`. What does `ret` pop on that path?
A: A local slot, which then becomes EIP.
Extra: At `ret`, ESP must point at the return address. Every exit path needs the full epilogue.

---

[Ch05 / Reading x dumps] · Boundary  
Q: In `x/4gx $rsp`, which address does the first value printed come from?
A: The address in RSP, which is the top of the stack and the lowest address in the dump.
Extra: Memory dumps count upward in address, while stack drawings put low addresses at the bottom, so the dump reads "upside down" relative to the drawing.

---

[Ch05 / Uninitialized locals] · Boundary  
Q: Right after `sub rsp, 16`, what does the reserved slot `[rbp-8]` contain?
A: Whatever stale bytes were already there, possibly old return addresses. It is not guaranteed to be zero.
Extra: `sub` only moves the pointer and writes nothing, and POP never cleared those bytes.

---

[Ch05 / Red zone scope] · Boundary  
Q: Can an x86-32 Linux leaf routine safely keep locals below ESP without a `sub esp`?
A: No. The red zone is a Linux x86-64 allowance only.
Extra: The habit does not carry to x86-32 or to Windows x64, where memory below the stack pointer may be overwritten asynchronously.

---

[Ch05 / argv offsets at _start] · Transfer  
Q: x86-64, at the first instruction of `_start`: which slot holds the pointer to argv[1]?
A: `[rsp+16]`.
Extra: argc is at `[rsp]`, and argv[i] is at `[rsp+8+8*i]`.

---

[Ch05 / envp offset] · Transfer  
Q: x86-32, at the first instruction of `_start`, with argc = 3: where is envp[0]?
A: `[esp+20]`.
Extra: The layout is argc (0), argv[0..2] (4, 8, 12), NULL (16), then envp[0] (20), which matches 8 + 4 × argc.

---

[Ch05 / No ret from _start] · Causal  
Q: Why does `ret` at the end of `_start` fault?
A: No CALL reached `_start`, so `[rsp]` holds argc. RET loads that small integer into RIP.
Extra: The program must end with the exit syscall. Only `main` under libc has a return address, because libc's `_start` calls it.

---

[Ch05 / Slot vs string] · Contrast  
Q: At `_start` (x86-64), how do `mov rsi, [rsp+8]` and `lea rsi, [rsp+8]` differ?
A: `mov` gives the address of the argv[0] string. `lea` gives the address of the slot that holds that pointer.
Extra: Each argv slot holds a pointer. The characters themselves live elsewhere at higher addresses, NUL-terminated.

---

[Ch05 / Shifting entry offsets] · Boundary  
Q: `_start` begins with `push rbx` before reading anything. Where is argc now?
A: `[rsp+8]`.
Extra: The entry offsets are exact only at the first instruction. Every push, call, or `sub rsp` shifts all of them.

---

[Ch05 / Empty argument] · Boundary  
Q: The program is run as `./p ""`. Is argv[1] NULL?
A: No. It points to a single NUL byte; the NULL terminator is argv[2].
Extra: An empty argument is a non-NULL pointer to `"\0"`, so loops should stop on the NULL slot, not on an empty string.

---

[Ch05 / Caller-saved duty] · Contrast  
Q: A register is caller-saved under a routine's contract, and the caller needs its value after the `call`. Who must save it?
A: The caller, around the `call`.
Extra: Caller-saved means the callee may change it freely. Callee-saved registers are the ones the callee must restore before `ret`.

---

[Ch05 / LIFO restore] · Causal  
Q: A routine does `push ebx; push esi` at entry and `pop ebx; pop esi` before `ret`. What goes wrong?
A: EBX and ESI come back swapped, while `ret` still works normally.
Extra: `pop` has no address operand and always returns the most recent push, so restores must run in reverse order of the saves.

---

[Ch05 / 32-bit write clobber] · Boundary  
Q: x86-64: a callee that must preserve RBX executes `mov ebx, 5` and never touches the upper half. Has it clobbered RBX?
A: Yes. A 32-bit write zero-extends and clears bits 63:32.
Extra: A write of any width to a register counts as a clobber, and on x86-64 a 32-bit write affects all 64 bits.

---

[Ch05 / syscall clobbers] · Causal  
Q: Why does x86-64 `syscall` clobber RCX and R11 when x86-32 `int 0x80` changes only EAX?
A: The `syscall` instruction uses RCX to hold the return RIP and R11 to hold RFLAGS.
Extra: Any value you keep in RCX or R11 across a 64-bit syscall must be saved first.

---

[Ch05 / Values across recursion] · Causal  
Q: A recursive routine keeps `n` in ECX and needs it after its recursive `call`. Why does it return wrong results?
A: The inner activation overwrites ECX, because there is only one register file.
Extra: Each activation has its own frame but not its own registers. Values needed after a call belong in a frame slot.

---

[Ch05 / Recursion depth] · Transfer  
Q: A recursive routine uses 16 bytes per activation. It makes 30 calls in total, but the longest chain is 10 activations deep. What is the peak stack use?
A: 160 bytes.
Extra: Depth counts activations alive at the same time along the longest chain, not the total number of calls.

---

[Ch05 / Base-case branch] · Contrast  
Q: The base case is `n <= 1`, with `n` a signed integer and `cmp eax, 1` already done. Which jump do you use: `jle` or `jbe`?
A: `jle`.
Extra: `jbe` compares unsigned, so a negative `n` looks huge and the recursion runs far past the intended base case.

---

[Ch05 / Correct result ≠ sound stack] · Boundary  
Q: A recursive routine returns the correct value in EAX. Does that prove its stack handling is correct?
A: No. EAX can be right while some `ret` pops garbage or a preserved register is clobbered.
Extra: Audit every `ret` path, including the base case, by checking ESP at the `ret` and the restored registers.

---

[Ch05 / AT&T lens] · Transfer  
Q: Rewrite AT&T `movl 4(%esp), %eax` in NASM Intel syntax.
A: `mov eax, [esp+4]`
Extra: AT&T puts the source first and writes the offset outside the parentheses; the slot arithmetic is the same.
