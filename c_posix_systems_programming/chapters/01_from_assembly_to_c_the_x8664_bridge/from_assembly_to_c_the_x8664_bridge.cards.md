---
deck: Learning::c_posix_systems_programming
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / x86-64 Addressing] After `mov rax, [rbx+8]` versus `lea rax, [rbx+8]`, what does `rax` hold in each case?
A: `mov` loads the 8 bytes stored at address `rbx+8`. `lea` puts the number `rbx+8` itself into `rax`.
Extra: `lea` only computes the effective address and never touches memory, so the brackets mean "access" for `mov` and "compute" for `lea`.

---

Q: [Ch1 / x86-64 Addressing] Why does `lea rax, [rdi+rdi*4]` compute `rdi*5`, and why can one `lea` not compute `rdi*7`?
A: EA = base + index × scale, so `rdi + 4·rdi = 5·rdi`. Scale must be 1, 2, 4, or 8, so one `lea` reaches only multipliers like 3, 5, and 9 this way.
Extra: Only the index is scaled; the base is added once, which is why the multiplier is always scale + 1.

---

Q: [Ch1 / x86-64 Registers] Contrast: `rax` starts as all ones. What happens to its upper bits after `mov eax, 0` versus `mov ax, 0`?
A: `mov eax, 0` clears the upper 32 bits, so `rax` becomes 0. `mov ax, 0` clears only the low 16 bits and leaves the other 48 bits unchanged.
Extra: 32-bit writes zero-extend by rule; 16-bit and 8-bit writes merge into the old value.

---

Q: [Ch1 / x86-64 Addressing] You need to copy a value from one memory location to another. Why can't one `mov` do it, and what is the pattern?
A: `mov` allows at most one memory operand, so you load into a register first, then store from the register.
Extra: Every C statement like `*p = *q` therefore compiles to a load and a store through a register.

---

Q: [Ch1 / Control Flow] After `cmp eax, ebx`, where is the comparison "result" stored, and what reads it?
A: Only in the flags. The next conditional jump (`jcc`) is the consumer that reveals what question was being asked.
Extra: `cmp` computes `eax - ebx`, discards the number, and keeps just the flags; no register holds "true" or "false".

---

Q: [Ch1 / Control Flow] The same `cmp` can be followed by `jl` or by `jb` and branch differently. Why?
A: The flags carry both views. `jl` reads the signed combination (SF vs OF), while `jb` reads the carry flag (unsigned).
Extra: Bits carry no signedness; the jump you choose encodes the C type, so signed types use `jl`/`jg` and unsigned types use `jb`/`ja`.

---

Q: [Ch1 / Control Flow] A compiler lowers `if (x > 0) { body }`. Which condition does the jump use, and what does it jump over?
A: The opposite condition (`jle`), jumping over the body.
Extra: Falling through is the "true" path, so the branch is taken only when the body must be skipped.

---

Q: [Ch1 / Control Flow] A `while` loop is lowered with its test at the bottom. How does the back-edge jump relate to the C condition?
A: The conditional jump back to the body uses the condition as written, such as `jg` for `i > 0`.
Extra: This differs from `if` lowering, where the jump uses the negation; reading an exit jump as the loop condition is the classic trap.

---

Q: [Ch1 / Control Flow] Why can a `lea` sit between a `cmp` and its `jcc` without breaking the branch, but an `add` cannot?
A: `lea` does not modify flags, while `add` overwrites them with its own result.
Extra: Between a flag setter and its consumer, only `mov` and `lea` are safe.

---

Q: [Ch1 / Call Stack] Why do function calls need a last-in-first-out region of memory instead of one register holding the return address?
A: Calls nest, and each return must go to its own caller in reverse order. A single register would be overwritten by the first inner call.
Extra: The stack is just `rsp` plus a discipline over ordinary memory, not a separate machine.

---

Q: [Ch1 / Call Stack] What exactly do `call L` and `ret` do to `rsp` and `rip`?
A: `call L` pushes the address of the next instruction, then sets `rip = L`. `ret` pops the top word into `rip`.
Extra: `ret` takes no operand because it trusts whatever is on top of the stack, so unbalanced pushes send `rip` to garbage.

---

Q: [Ch1 / Call Stack] In a standard frame after `push rbp` and `mov rbp, rsp`, what sits at `[rbp]` and at `[rbp+8]`?
A: `[rbp]` holds the caller's saved `rbp`, and `[rbp+8]` holds the return address. Locals sit at negative offsets.
Extra: The stack grows toward lower addresses, so older data is at higher addresses.

---

Q: [Ch1 / Call Stack] Why does a frame use `rbp` rather than `rsp` to address locals at `-O0`?
A: `rsp` moves with every push and call, while `rbp` stays fixed, so each local keeps one stable offset.
Extra: Optimized code often omits the frame pointer and uses `rsp`-relative offsets, so the `[rbp±N]` layout is not guaranteed there.

---

Q: [Ch1 / Call Stack → C] Why can a returned pointer to a local variable appear to work at first and then break?
A: `ret` only raises `rsp`, so the frame bytes survive but no longer belong to anyone; the next call at that depth overwrites them.
Extra: This is the machine-level cause of a dangling pointer to a local in C.

---

Q: [Ch1 / C Types and the ABI] In `-S` output, how do you tell whether a C variable was an `int` or a `long` (or pointer)?
A: By access width and register name: `DWORD` and `eax` for a 4-byte `int`, `QWORD` and `rax` for an 8-byte `long` or pointer.
Extra: Type size determines access width, so reading the assembly tells you the C type's size.

---

Q: [Ch1 / C Types and the ABI] Contrast `long` on x86-64 Linux versus 64-bit Windows, and what does that imply for `sizeof`?
A: It is 8 bytes on Linux and 4 bytes on 64-bit Windows, so `sizeof(T)` reports a platform fact, not a language constant.
Extra: The C standard gives only minimum sizes, so check `sizeof` on the target instead of assuming.

---

Q: [Ch1 / C Types and the ABI] For `long f(long a, long b, long c)` under System V, where does `f` find `c`, and where does it leave its result?
A: `c` arrives in `rdx` (third integer argument after `rdi`, `rsi`), and the result is returned in `rax`.
Extra: The callee cannot see the caller, so separate compilation needs a fixed position-to-register agreement.

---

Q: [Ch1 / C Types and the ABI] Why does `int g(int x) { return f(x); }` need no extra moves at `-O0` beyond passing `x` along?
A: `x` arrives in `edi`, which is already where `f` expects its first argument, and `f`'s result lands in `eax`, which is also `g`'s return register.
Extra: Both sides follow the same convention, so a result can pass straight through.

---

Q: [Ch1 / C Types and the ABI] Why is the `rdi, rsi, rdx, rcx, r8, r9` table not a universal rule for compiled C?
A: It covers only System V integer and pointer arguments. Windows x64 uses `rcx`, `rdx`, `r8`, `r9`, floating-point values use `xmm` registers, and arguments beyond six go on the stack.
Extra: Learn the roles, not the table as a platform-free fact.

---

Q: [Ch1 / Reading Compiler Output] You compile with `-O2` and cannot find one of your C lines in the assembly. What is the likely cause, and what do you change to study the mapping?
A: The optimizer may merge or delete whole lines. Recompile with `-O0`, which stores every variable in memory and translates statements literally.
Extra: Predict instruction roles rather than exact lines, because choices vary by compiler version.
