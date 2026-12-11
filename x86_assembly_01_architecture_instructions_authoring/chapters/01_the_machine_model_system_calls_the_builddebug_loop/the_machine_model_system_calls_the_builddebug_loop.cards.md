---
deck: Tech::x86-Assembly::01-Architecture-Instructions-Authoring
tags: [weave, ch01]
status: draft
---

[Ch1 / Machine Model: Fetch-Execute]  
Q: While an instruction is executing, what does `ip` hold?
A: The address of the *next* instruction to fetch.
Extra: Fetching the bytes reveals the instruction's length, so `ip` is advanced before execution finishes.

---

[Ch1 / Machine Model: Instruction Length]  
Q: Why does `ip` advance by different amounts in straight-line code, as in $ip_{k+1} = ip_k + L_k$?
A: Instruction lengths vary, so each step is that instruction's own byte length $L_k$.
Extra: x86 instructions are variable-length, so only decoding the bytes tells you where the next one starts.

---

[Ch1 / Machine Model: Assembler vs CPU]  
Q: Why can't the CPU run your `.asm` text, and what actually runs?
A: The assembler translates the text to machine-code bytes at build time, and the CPU only ever fetches and decodes those bytes.
Extra: Assembling happens before run time, so the text never exists in the running process.

---

[Ch1 / Machine Model: Disassembly]  
Q: You disassemble a binary you built from your own source. Which parts of the source can't be recovered, and why?
A: Comments (and the names of `equ` constants).
Extra: They produce no bytes, so nothing in the binary records them; the disassembler regenerates text from the bytes alone.

---

[Ch1 / Registers: Overlapping Names]  
Q: In 64-bit mode, `RAX = 0x1122334455667788` and you run `mov al, 0x12`. What is RAX afterward?
A: `0x1122334455667712`
Extra: `AL` is only the low 8-bit window of the same slot, and 8-bit writes preserve everything else.

---

[Ch1 / Registers: 32-bit Write Rule]  
Q: In x86-64, `mov ax, 1` and `mov eax, 1` both write part of RAX. How do they differ in what happens to the upper bits?
A: The 16-bit write preserves the upper bits; the 32-bit write zeroes bits 63:32.
Extra: Only 8- and 16-bit writes keep the rest of the register; a 32-bit write always clears the upper half.

---

[Ch1 / Registers: AH Boundary]  
Q: Which bits does `AH` cover, and which alias covers `EAX` bits 31:16?
A: `AH` is bits 15:8, and bits 31:16 of `EAX` have no alias.
Extra: Aliases exist only for the low word and its two bytes. The upper half of `EAX` can be reached only through shifts or rotates.

---

[Ch1 / Registers: R8–R15 Naming]  
Q: What is the name for the low 16 bits of `R12`?
A: `R12W`
Extra: The numbered registers use suffixes instead of letter changes: `D` = 32-bit, `W` = 16-bit, `B` = 8-bit.

---

[Ch1 / MOV: Operand Order]  
Q: In `mov %ebx, %eax`, which register is the destination, and what tells you the syntax?
A: `EAX` is the destination. The `%` prefix marks AT&T syntax, where the source comes first.
Extra: Data flows source to destination in both syntaxes; only the written order flips.

---

[Ch1 / MOV: AT&T Size Suffixes]  
Q: In AT&T syntax, what sizes do the suffixes `l` and `q` mean?
A: `l` is 32 bits and `q` is 64 bits.
Extra: AT&T's "word" is 16 bits, so "long" is 32; reading `l` as 64 is a classic mistake.

---

[Ch1 / MOV: Invariants]  
Q: After `mov eax, ebx`, what happens to `EBX` and to the flags?
A: `EBX` is unchanged and the flags are untouched.
Extra: `mov` copies rather than moves, so two registers now hold the value.

---

[Ch1 / Syscalls: Argument Register 4]  
Q: On x86-64 Linux, why is the fourth syscall argument passed in `R10` and not `RCX`?
A: The `syscall` instruction itself overwrites `RCX` (and `R11`), so `RCX` can't carry an argument.
Extra: Don't keep live values in `RCX` or `R11` across a `syscall`.

---

[Ch1 / Syscalls: Numbers by Architecture]  
Q: What does syscall number 1 mean on x86-32 versus x86-64 Linux?
A: On x86-32 it is `exit`; on x86-64 it is `write`.
Extra: Each architecture has its own number table and argument registers, so a port means redoing the table, not renaming registers.

---

[Ch1 / Syscalls: int 0x80 in 64-bit Code]  
Q: What goes wrong if 64-bit code uses `int 0x80`?
A: It follows the 32-bit rules (32-bit numbers and registers), so arguments are truncated to 32 bits.
Extra: A 64-bit pointer above 4 GiB would be cut down to its low 32 bits.

---

[Ch1 / Syscalls: Exit Status]  
Q: A program calls `exit` with argument 300. What status does the shell see?
A: 44
Extra: Only the low 8 bits survive, so the status is $300 \bmod 256 = 44$.

---

[Ch1 / Build Loop: 32-bit Flags]  
Q: Why does a 32-bit NASM build need both `-f elf32` and `-m elf_i386`?
A: `-f elf32` makes NASM emit a 32-bit object, and `-m elf_i386` tells `ld` to produce a 32-bit executable.
Extra: The assembler and linker each have their own target; without `-m elf_i386`, `ld` defaults to 64-bit and rejects the object.

---

[Ch1 / Build Loop: _start Must Exit]  
Q: A program with `_start` ends after its last instruction with no `exit` call. Why does it crash?
A: `_start` isn't called like a function, so there is no return address; the CPU keeps fetching whatever bytes follow.
Extra: The program must end by asking the kernel to exit.

---

[Ch1 / Build Loop: Sections]  
Q: Why is `section .text` more than a label for your code?
A: The section decides the page permissions the kernel applies, and code placed in a non-executable section can fault when run.
Extra: A build that "happens to work" can still be wrong, so check section names when a clean build crashes.

---

[Ch1 / write: Labels as Numbers]  
Q: What does `mov ecx, msg` put in `ECX` when `msg` labels a `db` string?
A: The numeric address of the string, not its characters.
Extra: A label becomes a number at build time, and the characters stay in memory.

---

[Ch1 / write: Length Constants]  
Q: Why must `len equ $ - msg` sit immediately after the `db` it measures?
A: `$` is the current address at that line, so any other placement also counts the bytes in between.
Extra: If other data must come between them, measure with `end_label - msg` instead.

---

[Ch1 / write: Return Value Clobbers Number]  
Q: On x86-32, a program prints a 1-byte string and then "works" without reloading `EAX` before the exit call. Why?
A: `write` returned 1 in `EAX`, and 1 is the x86-32 `exit` number, so it succeeded by coincidence.
Extra: Reload the syscall number after every call, because the result overwrites it.

---

[Ch1 / Debug Loop: What $pc Shows]  
Q: When GDB stops and shows the instruction at `$pc`, has it executed yet?
A: No, it is the next instruction to run.
Extra: This is the same rule as `ip`, which addresses the next instruction to fetch.

---

[Ch1 / Debug Loop: Choosing the Tool]  
Q: Which tool answers "what bytes did the assembler emit" and which answers "what happened at run time"?
A: `objdump -d -M intel` shows what was built; GDB (`starti`, then `stepi`) shows what happened at run time.
Extra: They check different layers: the build output versus the running machine.

---

[Ch1 / Debug Loop: GDB Sizes]  
Q: In GDB's `x/4xw &msg`, how many bytes does each unit `w` cover?
A: 4 bytes.
Extra: GDB's `w` is 4 bytes (`h` is 2), which differs from x86's 16-bit "word".

---

[Ch1 / Lab: Output vs Registers]  
Q: Your program prints the right text. Why still compare registers in GDB at each step?
A: Matching output can be a coincidence; a correct mental model predicts the registers at every syscall.
Extra: Fix the first point where the trace diverges from your table, then trace again.

---

[Ch1 / Lab: Porting a Syscall Program]  
Q: You must port a working x86-32 `write`+`exit` program to x86-64. What is the right method?
A: Rebuild the syscall table (numbers, argument registers, `syscall`) and the build flags from scratch.
Extra: Renaming `EAX` to `RAX` keeps the 32-bit numbers (4 and 1), which on x86-64 mean different calls or none at all.
