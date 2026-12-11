---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Defining Data] `dd 0x12345678` is assembled and you run `x/4xb &v` in GDB. Which bytes appear, and why?
A: `78 56 34 12`.
Extra: x86 is little-endian, so the least significant byte of a multi-byte number sits at the lowest address. `x/4xb` shows storage order.

---

Q: [Ch2 / Defining Data] `x/4xb &v` and `x/xw &v` show different-looking output for the same `dd 0x12345678`. What does each command actually display?
A: `x/4xb` shows the bytes in storage order (`78 56 34 12`). `x/xw` shows the reassembled 32-bit value (`0x12345678`).
Extra: The bytes in memory are the same either way. Only the unit GDB groups them into changes.

---

Q: [Ch2 / Defining Data] Two separate items, `db 1` then `db 2`, are stored. Are they reversed by little-endian storage?
A: No. They are stored in source order (`01 02`).
Extra: Little-endian reverses the bytes *within* one multi-byte number, never the order of separate items.

---

Q: [Ch2 / Defining Data] A `.bss` buffer is written to stdout with `write`, and `od` shows the output. What do you see, and why?
A: `00` bytes, not printable text.
Extra: The loader zero-fills `.bss`, and `write` sends raw bytes. NUL bytes have no printable form.

---

Q: [Ch2 / Defining Data] Why does `.bss` add no bytes to the executable file, yet the buffer starts as all zeros?
A: `.bss` is only a size record. The loader allocates the space and zero-fills it at load time.
Extra: This is also why `.bss` accepts no initial values. Use `.data` for non-zero starting contents.

---

Q: [Ch2 / Defining Data] How many bytes does `resd 4` reserve, and what is the common miscounting trap?
A: 16 bytes (4 × 4).
Extra: Reserve counts are in *units* of the directive's width, not in bytes. Reading `resd 4` as 4 bytes under-allocates by 4×.

---

Q: [Ch2 / Defining Data] Transfer: you need to store the string "Hi" and write it with a 3-byte `write`. How do you declare the data, and why is the third byte there?
A: `msg db "Hi", 0` (or an explicit `10` instead of the NUL if you want a newline).
Extra: `db "text"` stores only the characters. Any terminator byte, and any length you pass to `write`, must be made explicit.

---

Q: [Ch2 / Defining Data] The same `.data` section is assembled for x86-32 and for x86-64. Which parts of the program differ?
A: Only the syscall plumbing in `.text` differs: `int 0x80` with `EAX/EBX/ECX/EDX` versus `syscall` with `RAX/RDI/RSI/RDX`. The data bytes are identical.
Extra: `db/dw/dd/dq` emit fixed widths, so the memory image doesn't depend on the CPU mode.

---

Q: [Ch2 / Memory Operands] Contrast: `mov eax, msg` versus `mov eax, [msg]` in NASM. What does each load?
A: The first loads the *address* of `msg`. The second loads the first 4 bytes stored *at* that address.
Extra: In NASM, a bare label is an address and brackets mean memory access. In AT&T this reads as `$msg` (address) versus `msg` (memory).

---

Q: [Ch2 / Memory Operands] Why does `mov [x], 5` fail to assemble?
A: There is no register to imply a width, and an immediate has no default size. The assembler cannot tell how many bytes to store.
Extra: Write `mov dword [x], 5` (or `byte`/`word`/`qword`). The specifier fixes the store width.

---

Q: [Ch2 / Memory Operands] How do you copy one memory variable into another with `mov`, and why is a single instruction impossible?
A: Go through a register: `mov eax, [src]` then `mov [dst], eax`.
Extra: `mov` allows at most one memory operand, so a memory-to-memory form does not exist.

---

Q: [Ch2 / Memory Operands] Memory at `x` holds `dd 0x11223344`. After `mov byte [x], 0xFF`, what does `x` hold, and why?
A: `0x112233FF`.
Extra: A store changes exactly as many bytes as its width, starting at the address. With little-endian storage, the lowest byte at `x` is the one overwritten, and the neighbouring bytes stay unchanged.

---

Q: [Ch2 / Memory Operands] You load `mov eax, [x]`, then later change the memory at `x`. Does EAX change?
A: No. EAX holds a copy of the value from the moment of the load.
Extra: A register has no link back to the memory it was loaded from. Reload to see the update.

---

Q: [Ch2 / Memory Operands] A hand-traced memory table says `x` ends up as `0x...`, and the program says otherwise. What is the recommended check?
A: Run it under GDB with `stepi`, then `x/<n>xb &label` and `info registers`, and compare each step to your trace.
Extra: The trace is a prediction and the debugger is the ground truth. Trusting the table over the machine hides the first wrong step.

---

Q: [Ch2 / Effective Addresses] Why must you write `[arr + i*4]` and not `[arr + i]` for a dword array indexed by element number `i`?
A: Brackets count in bytes, and the scale converts an element number into a byte offset.
Extra: `[arr + i]` reads at byte offset `i`. For `i = 2` that is the middle of element 0, not element 2.

---

Q: [Ch2 / Effective Addresses] Which scale factors does the hardware allow in `base + index*scale + disp`?
A: Exactly 1, 2, 4 and 8.
Extra: These match the element sizes of byte, word, dword and qword. Anything else (e.g. a 12-byte record stride) needs a multiply or an `lea` first.

---

Q: [Ch2 / Effective Addresses] Transfer: you have an array of 12-byte records. How do you reach field at offset 4 of record `i`?
A: Compute `i*12` first (e.g. `lea ecx,[i+i*2]`, then scale by 4), then use `[base + ecx*4 + 4]`. A scale of 12 does not exist.
Extra: Using the element size as the scale fails when the stride is not 1, 2, 4 or 8. The general form is `[base + i_reg*stride + offset]` only when the stride is a legal scale.

---

Q: [Ch2 / Effective Addresses] Does computing an address such as `[rbx + rcx*8]` modify RBX or RCX?
A: No. Address calculation reads base and index and changes neither.
Extra: Only an explicit instruction (like `lea`, `add`, or `inc`) alters a register. The formula is evaluated on the side.

---

Q: [Ch2 / Effective Addresses] How is a single global variable written in x86-64 versus x86-32 NASM, and why do they differ?
A: x86-64: `[rel x]`. x86-32: `[x]`.
Extra: x86-64 favours RIP-relative addressing, where the displacement is a distance from the *next* instruction. x86-32 uses an absolute 32-bit address.

---

Q: [Ch2 / Effective Addresses] RIP-relative displacement is measured from which point?
A: From the address of the *next* instruction, not from the start of the current one.
Extra: By the time the CPU computes the address, RIP has already advanced past the current instruction.

---

Q: [Ch2 / Effective Addresses] Why can't you write `[rel table + rcx*8]` for an indexed global array in x86-64?
A: RIP-relative addressing cannot be combined with an index register. Load the array address into a register first, then index from it.
Extra: Use `lea rbx,[rel table]` followed by `[rbx + rcx*8]`.

---

Q: [Ch2 / Effective Addresses] An address expression assembles without error. Does that show the address is right?
A: No. Assembly checks syntax and operand sizes, not intent.
Extra: Predict the effective address first, then compare it with GDB (`x/…` or `info registers`).

---

Q: [Ch2 / LEA vs MOV] Brackets in `mov eax,[ebx+4]` and `lea eax,[ebx+4]` hold the same formula. What is the difference?
A: `mov` sends the computed address to memory and returns the value stored there. `lea` stops at the address and keeps the number.
Extra: Both compute the same effective address. Only `mov` performs the dereference.

---

Q: [Ch2 / LEA vs MOV] `lea eax,[0]` runs fine, but `mov eax,[0]` crashes. What does this show?
A: LEA never touches memory, so it never faults on a bad address.
Extra: This refutes "LEA reads memory". The address is just treated as a number.

---

Q: [Ch2 / LEA vs MOV] Transfer: how do you multiply EBX by 5 with no `imul`, and without disturbing EBX?
A: `lea eax, [ebx + ebx*4]`.
Extra: LEA does not care whether the number is a pointer. The formula is arithmetic, and the destination is separate from both sources.

---

Q: [Ch2 / LEA vs MOV] What is the x86-64 idiom to put a label's address in RSI, and what goes wrong with `mov rsi, [rel msg]`?
A: `lea rsi, [rel msg]` gives the address. `mov rsi,[rel msg]` loads the first 8 bytes of the text as a number.
Extra: A `write` call needs a pointer, so the `mov` version passes a bogus "address" made from character bytes.

---

Q: [Ch2 / LEA vs MOV] State two operand limits of LEA.
A: The destination must be a register, and the source must be a memory-form operand with a scale of 1, 2, 4, or 8.
Extra: There is no immediate or register source, and no memory destination.

---

Q: [Ch2 / LEA vs MOV] In AT&T syntax `leal 4(%ebx,%ecx,2), %eax` and `movl 4(%ebx,%ecx,2), %eax` have the same operand. What tells you one is an address and the other a load?
A: The mnemonic. The operand text is identical.
Extra: The `disp(base,index,scale)` form describes a formula in both. `movl` dereferences it and `leal` does not.

---

Q: [Ch2 / Widening Moves] A `uint8_t` in memory must go into EAX. Which instruction, and why not `mov`?
A: `movzx eax, byte [p]`. A plain `mov` cannot widen, so it either mismatches sizes or leaves the upper bits uncontrolled.
Extra: Zero extension preserves the *unsigned* value, which is what a `uint8_t` represents.

---

Q: [Ch2 / Widening Moves] The byte `0xF0` is widened into EAX. What do `movzx` and `movsx` leave in EAX?
A: `movzx` gives `0x000000F0`. `movsx` gives `0xFFFFFFF0`.
Extra: The two fills differ exactly when the source MSB is 1. For bytes below `0x80` both give the same result.

---

Q: [Ch2 / Widening Moves] You use `movzx` on an `int8_t` element holding −1. What happens?
A: It assembles, runs, and produces 255 instead of −1.
Extra: The error shows only later, as a wrong number. Match the instruction to the element's signedness when you choose it.

---

Q: [Ch2 / Widening Moves] What does the `byte`/`word`/`dword` keyword name in `movzx eax, byte [p]`, and what names the result width?
A: The keyword names the *source* width. The destination register (`eax`) names the result width.
Extra: The source in memory has no register to imply a size, so the keyword is required.

---

Q: [Ch2 / Widening Moves] In x86-64, when do you need `movsxd` and why is there no `movzxd`?
A: `movsxd` is for sign-extending a signed 32-bit value to 64 bits, such as a signed `int` index in a 64-bit address. No `movzx` exists for a dword source because a 32-bit write already zero-extends.
Extra: `mov eax, ebx` zeroes bits 63:32, so unsigned dword → qword is free. Sign extension must be requested.

---

Q: [Ch2 / Widening Moves] Decode the AT&T mnemonic `movsbl`.
A: `mov` + **s**ign-extend + source **b**yte + destination **l**ong: sign-extend a byte to a 32-bit long.
Extra: Read the two suffix letters as source then destination. `movzbl` is the zero-extending counterpart.

---

Q: [Ch2 / Partial-Register Writes] In x86-64, `mov eax, 0xFFFFFFFF` follows a state with `RAX = 0x1122334455667788`. What is RAX afterwards?
A: `0x00000000FFFFFFFF`.
Extra: A 32-bit write in 64-bit mode zeroes bits 63:32. This is the opposite of what 8- and 16-bit writes do.

---

Q: [Ch2 / Partial-Register Writes] With `RAX = 0x1122334455667788`, `mov al, 0xFF` is executed. What is RAX afterwards, and why?
A: `0x11223344556677FF`.
Extra: 8- and 16-bit writes *merge*, so they change only the named bits and keep the rest. This holds in both modes.

---

Q: [Ch2 / Partial-Register Writes] Contrast how a 32-bit register write behaves in x86-32 versus x86-64.
A: In x86-32, it writes the whole register. In x86-64, it writes bits 31:0 and zeroes bits 63:32.
Extra: The x86-64 zeroing makes 32-bit forms like `mov eax, ebx` and `xor edi, edi` produce clean 64-bit registers.

---

Q: [Ch2 / Partial-Register Writes] Why is `xor eax, eax` the preferred way to zero RAX in 64-bit code?
A: It is 2 bytes (versus 5 for `mov eax, 0`) and the 32-bit write zeroes the upper half too.
Extra: There is no need for `xor rax, rax`, which adds a REX prefix without extra effect.

---

Q: [Ch2 / Partial-Register Writes] Transfer: you do `mov bl, [p]` and then use `[arr + rbx]`. What can go wrong, and what is the fix?
A: The upper bits of RBX are stale, so the address is wrong. Use `movzx ebx, byte [p]` (or `movzx eax, bl`) so the whole register is clean.
Extra: An 8-bit write merges and leaves the old upper bytes in place. A 32-bit destination clears bits 63:32 for free.

---

Q: [Ch2 / Partial-Register Writes] True or false: "Writing EAX in 64-bit mode leaves the upper half of RAX unchanged." Give the refutation.
A: False. The write zeroes bits 63:32 of RAX.
Extra: Only 8- and 16-bit writes preserve the other bits. People mix the two cases up because both are "partial" writes.

---

Q: [Ch2 / Partial-Register Writes] True or false: "Writing AL clears the rest of EAX." Give the refutation.
A: False. AL merges, so bits 31:8 of EAX stay as they were.
Extra: Clearing requires a wider write, such as `movzx eax, al` or a 32-bit `mov`.

---

Q: [Ch2 / Cross-Concept] A signed 32-bit index sits in ECX and you need `[rbx + rcx*4]` to index a dword array in x86-64. What must be done first, and which earlier lesson covers the wrong shortcut?
A: Run `movsxd rcx, ecx` first. A bare 32-bit write only zero-extends, which breaks negative indexes.
Extra: This joins widening moves and partial-register rules. Zero extension preserves the unsigned value, so negative indexes would become large positive offsets.
