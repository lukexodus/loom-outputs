## The Debug Loop: GDB and objdump as Ground Truth

### Advance Organizer

**Goal.** You will take a routine you have traced by hand, run it one instruction at a time, and find the first instruction where the machine disagrees with you.

**You need:**

- **Build loop:** `nasm` turns source into an object file, `ld` links it into a program, and `echo $?` shows its exit status.
- **Printing:** `write` takes a number, a descriptor (1 is the screen's standard output), an address and a length.

**Use this when** a program prints the wrong thing, prints nothing, crashes, or appears to work and you want proof.

| Term | Plain meaning |
| --- | --- |
| Disassembler (`objdump`) | Reads a program **file** and turns its bytes back into mnemonics |
| Debugger (`gdb`) | Runs a program under your control and lets you look inside it |
| Process | A program while it is running |
| Breakpoint | A marked address where the debugger pauses the process |
| Immediate | A constant stored inside the instruction itself, like the `4` in `mov eax, 4` |
| Flags, `EFLAGS` | Single-bit status indicators, held together in one register. `mov` changes none of them |

### Entry Prediction

The comments below state what the author **planned**. One line does not do what its comment says. Save it as `trace32.asm`.

```nasm
; trace32.asm: plan is to print "Hey!" and exit with status 0
section .data
msg:    db "Hey!", 10
len     equ $ - msg

section .text
global _start
_start:
    mov esi, 1          ; keep stdout's descriptor (1) in ESI
    mov eax, 4          ; syscall number for write
    mov esi, ebx        ; copy the descriptor into EBX
    mov ecx, msg        ; address of the text
    mov edx, len        ; length, 5
    int 0x80
    mov eax, 1          ; syscall number for exit
    mov ebx, 0          ; status 0
    int 0x80
```

> [!question] Entry Prediction
>
> 1. In a normal terminal this program prints `Hey!` and exits with status 0. Does that show it is correct?
> 2. You pause it before the first instruction in GDB and type `step`. How far does it go?
> 3. You run `objdump -d trace32` with no other options. Which operand is the destination in each line?

> [!check]- Answer & Why
>
> 1. **No.** Output shows an end result, not that every register held what you planned. This program has a real bug.
> 2. **To the end of the program.** `step` moves by **source lines**, using line information stored in the file. This build has none, so GDB says it is single stepping until exit from function `_start` and runs on. The instruction-level command is `stepi`.
> 3. **The last one.** `objdump` prints AT&T syntax by default (source first). Add `-M intel` to get destination first.

### Conceptual Why + Worked Example

#### Why this works

Each instruction changes a small, known set of things. If your predicted state matches before an instruction and differs after it, that instruction is where to look. Either the code does not say what you meant, or your idea of what the instruction does is wrong. Later mismatches are often just consequences of the first.

The two tools answer different questions:

| Question | Tool | Looks at |
| --- | --- | --- |
| What bytes did I actually build, and where will they go? | `objdump` | The file on disk |
| What did the CPU actually do with them? | `gdb` | The running process |

```mermaid
flowchart TD
    A["Write down the state you expect after each instruction"] --> B["Build with nasm and ld"]
    B --> C["objdump: check instructions, addresses, data bytes"]
    C --> D["gdb starti: paused, nothing has run"]
    D --> E["x/i $pc: read the instruction about to run"]
    E --> F["stepi: run exactly one instruction"]
    F --> G{"Does the actual state match?"}
    G -- "yes, more to run" --> E
    G -- "yes, finished" --> I["No divergence seen on this run"]
    G -- "no" --> H["First divergence: fix the code or your rule"]
    H --> B
```

#### Step 1: Build

```bash
nasm -f elf32 trace32.asm -o trace32.o
ld -m elf_i386 trace32.o -o trace32
```

#### Step 2: Cross-check the file

```bash
objdump -d -M intel trace32      # -d: disassemble the code
objdump -s -j .data trace32      # -s: raw bytes; -j: only this section
```

The addresses here come from NASM 2.16 and GNU ld 2.42. If yours differ, use yours.

| Address | Bytes | Instruction |
| --- | --- | --- |
| `0x08049000` | `be 01 00 00 00` | `mov esi,0x1` |
| `0x08049005` | `b8 04 00 00 00` | `mov eax,0x4` |
| `0x0804900a` | `89 de` | `mov esi,ebx` |
| `0x0804900c` | `b9 00 a0 04 08` | `mov ecx,0x804a000` |
| `0x08049011` | `ba 05 00 00 00` | `mov edx,0x5` |
| `0x08049016` | `cd 80` | `int 0x80` |

Three things to notice:

- The label `msg` is gone. It became the constant `0x0804a000`, because a bare label is an address.
- That address appears as `00 a0 04 08`. This is **little-endian**: the lowest byte is stored first.
- `.data` shows `48 65 79 21 0a`, which is `Hey!` and a newline.

**AT&T lens.** Without `-M intel`, line three reads `mov %ebx,%esi`: source `%ebx`, destination `%esi`. It is the same instruction. In AT&T, `%` marks a register and `$` marks an immediate (`mov $0x4,%eax`).

#### Step 3: Write the planned trace

Values are the state **after** each instruction. This table follows the comments, which is how a quick first trace often goes wrong.

| # | Instruction | EAX | EBX | ECX | EDX | ESI | EIP |
| --- | --- | --- | --- | --- | --- | --- | --- |
| start | (nothing yet) | 0 | 0 | 0 | 0 | 0 | `0x08049000` |
| 1 | `mov esi, 1` | 0 | 0 | 0 | 0 | 1 | `0x08049005` |
| 2 | `mov eax, 4` | 4 | 0 | 0 | 0 | 1 | `0x0804900a` |
| 3 | `mov esi, ebx` | 4 | 1 | 0 | 0 | 1 | `0x0804900c` |
| 4 | `mov ecx, msg` | 4 | 1 | `0x0804a000` | 0 | 1 | `0x08049011` |
| 5 | `mov edx, len` | 4 | 1 | `0x0804a000` | 5 | 1 | `0x08049016` |
| 6 | `int 0x80` | 5 | 1 | `0x0804a000` | 5 | 1 | `0x08049018` |

`EIP` holds the address of the **next** instruction to fetch. After `int 0x80`, the kernel puts the result in `EAX`. For `write`, that is the number of bytes written.

Linux starts this kind of program with these registers at zero. You can observe that, but do not build your code on it.

#### Step 4: Replay in GDB

```bash
gdb -q ./trace32
```

```text
set disassembly-flavor intel
starti
x/i $pc
info registers eax ebx ecx edx esi eip
p $eflags
stepi
info registers eax ebx ecx edx esi eip
```

| Command | What it does | Why you use it |
| --- | --- | --- |
| `set disassembly-flavor intel` | Shows Intel syntax | GDB also defaults to AT&T |
| `starti` | Starts and pauses before the first instruction | You see the starting state |
| `x/i $pc` | Shows the instruction at the current position (`$pc` means EIP here) | It has **not run yet** |
| `stepi` | Runs one instruction | One change at a time |
| `info registers ...` | Shows registers, in hex and then decimal for these | Compare with your row |
| `p $eflags` | Lists the names of the flags that are 1 | Check flag state |

Press Enter on an empty line to repeat `stepi`. Here `p $eflags` shows `[ IF ]` throughout. `IF` is a system flag that is normally on, and nothing in this program changes it.

#### Step 5: Compare, row by row

| After instruction | Planned | Actual | Verdict |
| --- | --- | --- | --- |
| 1 | ESI = 1 | ESI = 1 | match |
| 2 | EAX = 4 | EAX = 4 | match |
| 3 | EBX = 1, ESI = 1 | **EBX = 0, ESI = 0** | **first divergence** |

Instruction 3 copied EBX **into** ESI, which is backwards. It destroyed the saved 1 and left EBX at 0.

So why did `Hey!` appear? The program wrote to descriptor 0 (standard input). In an interactive terminal, descriptor 0 is usually the same terminal, opened for both reading and writing. Take that accident away:

```bash
./trace32 < /dev/null     # prints nothing, yet exit status is still 0
```

Change line three to `mov ebx, esi`, rebuild, and repeat the check. Now the text appears even with `< /dev/null`.

#### Looking at memory

The command `x` means "examine memory". Its form is `x/<count><format><size> address`.

| Command | Shows |
| --- | --- |
| `x/5xb &msg` | 5 bytes in hex: `0x48 0x65 0x79 0x21 0x0a` |
| `x/s &msg` | Text up to the first zero byte |
| `x/1wx &msg` | 4 bytes read as one number: `0x21796548` |
| `x/5xb 0x08049000` | The first instruction's bytes: `0xbe 0x01 0x00 0x00 0x00` |

`&msg` means "the address of `msg`". Plain `x/s msg` fails here because GDB has no type information for the label.

Compare `x/1wx` with `objdump -s`. `objdump -s` lists bytes in address order (`48657921`), while `x/1wx` reassembles them little-endian (`0x21796548`). The last row of the table shows that your instructions are also just bytes in memory, the same bytes `objdump` read from the file.

### Faded Example

This program should print two lines and exit with status 0. It prints only the first.

```nasm
; faded32.asm
section .data
m1:     db "ready", 10
n1      equ $ - m1
m2:     db "go", 10
n2      equ $ - m2

section .text
global _start
_start:
    mov eax, 4
    mov ebx, 1
    mov ecx, m1
    mov edx, n1
    int 0x80            ; first write
    mov ecx, m2
    mov edx, n2
    int 0x80            ; second write
    mov eax, 1
    mov ebx, 0
    int 0x80
```

Done for you:

```bash
nasm -f elf32 faded32.asm -o faded32.o
ld -m elf_i386 faded32.o -o faded32
objdump -d -M intel faded32
gdb -q ./faded32
```

> [!question] Fill the gaps  
> **A.** Using the `objdump` listing, write the GDB commands that run to just **before** the first `int 0x80`. Use `break *ADDRESS`, then `run`.
>
> **B.** Predict these before and after one `stepi`:
>
|  | EAX | EBX | EIP |
| --- | --- | --- | --- |
| Before | ? | ? | ? |
| After | ? | ? | ? |
>
> **C.** Set a second breakpoint on the second `int 0x80` and type `continue` (run until the next breakpoint). What is in EAX, and what is the program really asking for? Syscall 6 is `close`, which shuts the descriptor in EBX.
>
> **D.** Name the instruction where the plan and the machine first diverge, then fix the program.

> [!check]- Answer & Why  
> **A.** `break *0x08049014`, then `run`. The `*` means "this exact address". The pause happens before that instruction runs.
>
> **B.**
>
|  | EAX | EBX | EIP |
| --- | --- | --- | --- |
| Before | 4 | 1 | `0x08049014` |
| After | **6** | 1 | `0x08049016` |
>
> `write` returned 6, the byte count of `ready` plus newline. `int 0x80` is 2 bytes long.
>
> **C.** `break *0x08049020`, then `continue`. EAX is still 6, so this call is `close(1)`, not `write`. After `stepi`, EAX is 0, meaning the close succeeded.
>
> **D.** The first divergence is the **first** `int 0x80`: the author expected EAX to stay 4. The visible symptom comes at the second one. Add `mov eax, 4` before the second `int 0x80`. The registers that carry arguments survive `int 0x80`, but EAX receives the result.

### Boundary Conditions & Failure Modes

#### The debugger can change what you see

On x86-64, `syscall` overwrites RCX with the address of the next instruction and R11 with a copy of the flags. GDB can disturb these:

- **Breakpoint on the `syscall` itself, then step:** GDB may run a copy of the instruction at another address (called *displaced stepping*). RCX then holds an address near that copy, and later behavior can differ from a normal run.
- **Safer:** arrive there with `stepi`, or break on the instruction **after** it. `set displaced-stepping off` also avoids this.
- **R11 under `stepi`:** it includes the bit GDB uses to single-step, so it can differ from a free run.

#### Other traps

| Situation | What happens | What to do |
| --- | --- | --- |
| `run` with no breakpoint | The program runs to the end | Use `starti`, or set a breakpoint first |
| Breakpoint in the middle of an instruction | GDB's temporary patch corrupts that instruction | Take addresses from the start of `objdump` lines |
| Source edited, not rebuilt | You debug the old program | Rerun both `nasm` and `ld` |
| `exit` missing | The CPU runs bytes you never wrote, often ending in `SIGSEGV` (a memory-access crash) | `x/i $pc` shows where you ended up |
| Reading `w` in `x/1wx` | In GDB `w` is **4** bytes; in x86 and NASM a "word" is **2** | GDB sizes: `b`=1, `h`=2, `w`=4, `g`=8 |
| Reading `<_start+10>` | The offset is decimal | `+10` means `0x0a` |
| GDB says `exited with code 064` | GDB prints exit codes in octal (base 8) | `064` is decimal 52 |

`nexti` is like `stepi`, except that it treats a `call` (an instruction that runs a subroutine, covered later) as a single step. With no `call`, the two behave the same.

#### Architecture and platform differences

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Build | `-f elf32`, `ld -m elf_i386` | `-f elf64`, `ld` |
| Inspect | `eax`, `ebx`, `eip`, `esp` | `rax`, `rbx`, `rip`, `rsp` |
| System call | `int 0x80` | `syscall` |
| Overwritten by the call | EAX (result) | RAX (result), RCX, R11 |

**Windows x64 contrast:** you normally call a DLL function instead of issuing `syscall` yourself. Its first four integer arguments go in RCX, RDX, R8 and R9, and the function may overwrite RAX, RCX, RDX and R8 to R11. The habit is the same: after control leaves your code, check which registers may have changed.

### Exit Check (Unassisted Problem & Transfer)

Write your predictions before running anything.

```nasm
; exit32.asm
section .data
tag:    db "ELF!", 10

section .text
global _start
_start:
    mov edx, 0x2A
    mov ecx, edx
    mov edx, tag
    mov ebx, ecx
    mov eax, 1
    int 0x80
```

> [!question] Problem 1 (unassisted, x86-32)  
> The entry point is `0x08049000` and `.data` starts at `0x0804a000`. Use the instruction lengths you saw earlier.
>
> 1. What bytes will `objdump -d` show for the first instruction?
> 2. Paused just before `int 0x80`, what are EAX, EBX, ECX, EDX and EIP?
> 3. What will `x/4xb &tag` and `x/1wx &tag` show?
> 4. What will `echo $?` print?
>
> Then build it and verify each answer with your own commands.

> [!check]- Answer & Why
>
> 1. `ba 2a 00 00 00`: one byte that selects "move an immediate into EDX", then the 32-bit constant, low byte first.
> 2. EAX = 1, EBX = `0x2a`, ECX = `0x2a`, EDX = `0x0804a000`, EIP = `0x08049013`. The lengths before `int 0x80` are 5 + 2 + 5 + 2 + 5 = 19 = `0x13`. ECX kept its copy when EDX was overwritten, because `mov` copies and does not link registers.
> 3. `0x45 0x4c 0x46 0x21`, then `0x21464c45`. The same four bytes, shown first in address order and then as one little-endian number.
> 4. `42`, which is `0x2a`.
>
> Check with `objdump -d -M intel exit32`, then in GDB `break *0x08049013`, `run`, `info registers`, and the two `x` commands.

Now a new case. The plan is to print `ok` and exit with status 7.

```nasm
; transfer64.asm
section .data
msg:    db "ok", 10
len     equ $ - msg

section .text
global _start
_start:
    mov rcx, 7          ; save the exit status for later
    mov rax, 1          ; write
    mov rdi, 1
    mov rsi, msg
    mov rdx, len
    syscall
    mov rdi, rcx        ; exit status
    mov rax, 60         ; exit
    syscall
```

```bash
nasm -O0 -f elf64 transfer64.asm -o transfer64.o
ld transfer64.o -o transfer64
objdump -d -M intel transfer64
```

`-O0` tells NASM not to substitute shorter encodings, so the listing keeps your 64-bit register names. `objdump` calls a `mov` with a full 64-bit immediate `movabs`.

> [!question] Problem 2 (transfer, x86-64)  
> The first `syscall` is at `0x401032` and is 2 bytes long. The shell shows only the low 8 bits of an exit status.
>
> 1. What will `echo $?` print after a normal run?
> 2. Which instruction is the first divergence from the plan?
> 3. Which GDB commands would show it without disturbing RCX?
> 4. Fix the program.

> [!check]- Answer & Why
>
> 1. **52.** `syscall` puts the next instruction's address, `0x401034`, into RCX. That goes into RDI, and the low byte `0x34` is 52.
> 2. The first `syscall`. RCX is 7 before it and `0x401034` after it. RAX also changes, to 3 (bytes written), which is expected. The later `mov rdi, rcx` only passes the damage on.
> 3. `starti`, then `stepi 5` (five instructions) to reach the `syscall`. Run `info registers rax rcx rip`, then `stepi`, then check again. This avoids a breakpoint on the `syscall` itself.
> 4. Delete `mov rcx, 7` and use `mov rdi, 7` after the first `syscall`. Keeping the value in a register that the call preserves, such as RBX, also works.
>
> The idea transfers from the 32-bit case: **a system call changes some registers**. Which ones depends on the mechanism.

### Retention Anchors

**Decision triggers**

| When you... | Do this |
| --- | --- |
| Doubt what was built | `objdump -d -M intel`, and `objdump -s` for data |
| Doubt what happened at run time | `starti`, then `stepi` and compare |
| Have a long stretch you already trust | `break *addr`, then `continue` |
| Doubt memory contents | `x/<n><fmt><size> &label` |

**Invariants**

- The instruction shown at `$pc` has not run yet.
- `stepi` and `nexti` move by instruction; `step` and `next` move by source line.
- `objdump` and GDB show AT&T unless you ask for Intel.
- Fix the **first** divergence, then trace again.

**Error traps**

- "It printed the right thing, so it is right."
- Trusting your comment instead of reading the operands.
- Expecting a register to keep its old value across a system call without checking.
- Reading GDB's `w` as a 2-byte word.
