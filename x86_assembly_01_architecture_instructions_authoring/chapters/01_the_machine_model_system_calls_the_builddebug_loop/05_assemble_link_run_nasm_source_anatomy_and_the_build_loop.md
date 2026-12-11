## Assemble, Link, Run: NASM Source Anatomy and the Build Loop

*Verification note: the main build commands and exit statuses in this unit were checked with NASM 2.16.01 and GNU ld 2.42 on Linux 6.18. Other versions may word their messages differently.*

### Advance Organizer

**Goal.** Take a short routine from text to a running program on x86-32 and x86-64, predict the number it leaves behind, and say what each file along the way contains.

**Prerequisites (refresh before continuing):**

- **MOV (ch01.it03):** `mov dest, src` copies the source into the destination, and the source stays unchanged.
- **System calls (ch01.it04):** a program asks the kernel for a service. On x86-32, put the call number in EAX and the first argument in EBX, then run `int 0x80`. On x86-64, use RAX, RDI and `syscall`.
- **Terminal:** you can edit files and run commands in your local Linux VM.

**When this applies:** every time you write a standalone assembly program.

**Why this order.** We need to read *one line* of source first, because a program is a stack of lines. Then we need *sections*, because they decide where each line's output lands. Only then does the *build* make sense, and after it we can inspect what the build produced.

**Two words used immediately:**

- **Exit status:** a small number a program leaves for whoever started it. In the terminal, `echo $?` prints the status of the last command.
- **Source file:** the text you type, here ending in `.asm`.

> [!question] Entry Prediction  
> `first.asm` asks the kernel to exit with status 42. You run:
>
> 
>
```bash
nasm -f elf32 first.asm -o first.o
chmod +x first.o    # mark the file "allowed to run"
./first.o
```
>
> NASM reports no errors and `first.o` contains your machine code. What happens?

> [!check]- Answer & Why  
> The shell refuses with `cannot execute binary file: Exec format error`, and `echo $?` shows 126 (the shell's "could not execute" status).
>
> `first.o` is an **object file**. It holds machine code, but it is not yet laid out as a program: no final memory address has been assigned and no starting point has been chosen. A second tool, the **linker**, does that. `chmod` changes permission to try, not what is inside the file.

### Conceptual Why + Worked Example

#### Step 1: Read the program line by line

Create `first32.asm`:

```nasm
; first32.asm - exit with status 42
section .text           ; what follows is program instructions
global _start           ; let the linker see the name _start
_start:                 ; a name for this position
    mov eax, 1          ; call number 1 = exit (x86-32)
    mov ebx, 42         ; argument 1 = exit status
    int 0x80            ; ask the kernel
```

A NASM line has up to four parts, each of them optional:

```text
label:    mnemonic    operands    ; comment
```

| Part | Meaning | Example |
| --- | --- | --- |
| **Label** | A name for a position in the program | `_start:` |
| **Mnemonic** | The readable name of a CPU instruction | `mov`, `int` |
| **Operands** | What the instruction works on, separated by commas | `ebx, 42` |
| **Comment** | Everything after `;`, ignored by NASM | `; argument 1` |

Two lines above are not CPU instructions. `section` and `global` are **directives**: orders to the assembler that do not become instructions.

- `_start` is the name the linker looks for to decide where execution begins.
- `global _start` makes that name visible outside this file's private list of names. Without it, the linker cannot find it.

#### Step 2: Know the three sections

A **section** is a named container in the output file. Each kind gets different treatment when the program is loaded.

| Section | Holds | Writable? | Executable? | Takes file space? |
| --- | --- | --- | --- | --- |
| `.text` | Instructions | No | **Yes** | Yes |
| `.data` | Variables with starting values | Yes | No | Yes |
| `.bss` | Variables that start as zero | Yes | No | No, only a size is recorded |

You will declare variables in a later unit. For now, all your instructions go in `.text`. The names are exact, lowercase and begin with a dot.

> [!question] Checkpoint 1  
> In `done: mov ecx, eax ; keep a copy`, name the four parts. Which register changes?

> [!check]- Answer & Why  
> Label `done`, mnemonic `mov`, operands `ecx, eax`, comment `; keep a copy`. Only ECX changes, because Intel order puts the destination first. The label names the position and changes no register.

#### Step 3: Trace by hand before building

`?` means "we do not care yet". **EIP** is the register holding the address of the next instruction. It is shown as bytes past `_start`.

| After | EAX | EBX | EIP | EFLAGS | Stack |
| --- | --- | --- | --- | --- | --- |
| start | ? | ? | +0 | not used | not used |
| `mov eax, 1` | 1 | ? | +5 | unchanged | unchanged |
| `mov ebx, 42` | 1 | 42 | +10 | unchanged | unchanged |
| `int 0x80` | kernel ends the program with status 42 |  |  |  |  |

Why it works: MOV only prepares registers. Nothing leaves the program until `int 0x80`, when the kernel reads EAX to learn *which* service and EBX to learn *with what value*.

The x86-64 version, `first64.asm`:

```nasm
section .text
global _start
_start:
    mov eax, 60         ; call number 60 = exit (x86-64); also clears upper RAX
    mov edi, 42         ; argument 1; also clears upper RDI
    syscall
```

| After | RAX | RDI | RIP | RFLAGS | Stack |
| --- | --- | --- | --- | --- | --- |
| start | ? | ? | +0 | not used | not used |
| `mov eax, 60` | `0x000000000000003C` | ? | +5 | unchanged | unchanged |
| `mov edi, 42` | `0x000000000000003C` | `0x000000000000002A` | +10 | unchanged | unchanged |
| `syscall` | kernel ends the program with status 42 |  |  |  |  |

`syscall` overwrites RCX and R11. That cannot matter here because exit never returns.

#### Step 4: Run the build loop

```mermaid
flowchart LR
  A["first64.asm<br/>your text"] -->|"nasm -f elf64<br/>translates"| B["first64.o<br/>machine code,<br/>no final address"]
  B -->|"ld<br/>assigns addresses,<br/>picks the start"| C["first64<br/>ELF executable"]
  C -->|"./first64<br/>kernel loads it"| D["running program"]
  D -->|"exit call"| E["echo $? shows status"]
```

**ELF** is the file format Linux uses for object files and executables.

```bash
# x86-32
nasm -f elf32 first32.asm -o first32.o && ld -m elf_i386 first32.o -o first32
./first32
echo $?

# x86-64
nasm -f elf64 first64.asm -o first64.o && ld first64.o -o first64
./first64
echo $?
```

Both programs report 42. The reason for each piece:

- `-f elf32` or `-f elf64` chooses the object format.
- `-o` names the output file.
- `-m elf_i386` tells `ld` to make a 32-bit program. On an x86-64 system its default is 64-bit.
- `&&` runs the linker only if NASM succeeded, so you do not link a stale `.o` by mistake.

#### Step 5: See the translation

A **listing** shows each source line beside the bytes it became:

```bash
nasm -f elf32 -l first32.lst first32.asm -o first32.o
cat first32.lst
```

Look for these:

| Instruction | Bytes | Reading |
| --- | --- | --- |
| `mov eax, 1` | `B8 01 00 00 00` | `B8` = "load EAX", then 1 in 4 bytes |
| `mov ebx, 42` | `BB 2A 00 00 00` | `BB` = "load EBX", then `0x2A` |
| `int 0x80` | `CD 80` | `CD` = "int", then `0x80` |

This is little-endian layout from ch00.it06: `0x0000002A` is stored low byte first. The lengths, 5 + 5 + 2 = 12 bytes, explain the EIP offsets in your trace.

#### Step 6: Take the loader's view

The **loader** is the part of the kernel that places an executable into memory. Compare the object file with the executable:

```bash
objdump -f first64.o first64    # file header: type and start address
objdump -h first64.o first64    # section table: size, address, properties
readelf -lW first64             # what gets mapped, with R, W, E permissions
```

| Look for | `first64.o` | `first64` |
| --- | --- | --- |
| Type flags | no `EXEC_P` | `EXEC_P` (executable) |
| Start address | 0 | the **entry point**: address of `_start` |
| `.text` address (VMA) | 0, not yet assigned | a real address (`0x401000` in my build) |
| `.text` size | `0x0c` = 12 bytes | `0x0c` = 12 bytes |

In `objdump -h`, `CODE` marks instructions and `READONLY` means not writable.

Memory is handed out in fixed-size blocks called **pages** (4096 bytes here). Each page has its own read (R), write (W) and execute (E) permissions. The executable groups its contents into **segments**, which are the chunks the loader maps into pages. `readelf` lists them as `LOAD`.

```mermaid
flowchart LR
  H["ELF headers<br/>in the file"] --> P0["LOAD segment: R<br/>page at 0x400000"]
  T[".text, 12 bytes"] --> P1["LOAD segment: R E<br/>page at 0x401000"]
  N["entry point 0x401000"] -->|"first value of RIP"| P1
```

So the three artifacts contain:

| File | Contains |
| --- | --- |
| `.asm` | Your text: names, mnemonics, comments |
| `.o` | Machine code in sections, plus names for the linker |
| Executable | Machine code at assigned addresses, an entry point, and loading instructions with permissions |

#### Step 7: Prove that section names matter

> [!question] Checkpoint 2  
> Change only `section .text` to `section .data` in `first64.asm`, then rebuild. Do NASM and `ld` fail? What happens when you run it?

> [!check]- Answer & Why  
> Both tools succeed. Running it gives a **segmentation fault** (the kernel kills a program for an illegal memory access), and `echo $?` shows 139.
>
> The bytes are identical, but they now sit in a page marked read and write, **not execute**. The CPU's very first instruction fetch is refused. The 139 is not your 42: it is the shell's report of 128 + 11, where 11 is the segmentation fault signal.
>
> A section name is not a note to the reader. It decides the permissions of the bytes.

**An x86-32 divergence that can fool you.** The same experiment on `first32.asm` may still exit with 42, and it did in my test. Linux has a compatibility rule that applies to 32-bit processes lacking a `PT_GNU_STACK` marker (a header stating whether the stack should be executable). Under it, every readable user mapping becomes executable, apart from files on filesystems that forbid execution. To switch the relaxation off: [lore.kernel.org](https://lore.kernel.org/kernel-hardening/20190423181210.GA2443@beast/t/)[lkml.iu.edu](https://lkml.iu.edu/hypermail/linux/kernel/2004.2/06197.html)

```bash
nasm -f elf32 first32.asm -o first32.o && ld -m elf_i386 -z noexecstack first32.o -o first32
```

With `.data` in the source, this build crashes with 139.

#### AT&T reading lens

The GNU assembler (GAS) writes the same x86-32 program like this:

```gas
# att.s
.section .text
.globl _start
_start:
    movl $1, %eax
    movl $42, %ebx
    int  $0x80
```

```bash
as --32 att.s -o att.o && ld -m elf_i386 att.o -o att
```

Source comes first, registers take `%`, constants take `$`, and the `l` suffix means 32 bits. Comments here start with `#`. The linker step is the same.

#### Side by side

|  | x86-32 | x86-64 |
| --- | --- | --- |
| NASM format | `-f elf32` | `-f elf64` |
| Link | `ld -m elf_i386` | `ld` |
| Exit call number | EAX = 1 | RAX = 60 |
| Status argument | EBX | RDI (writing EDI is enough here) |
| Kernel entry | `int 0x80` | `syscall` |

**Windows x64 contrast:** Windows uses a different executable format (PE), and a program ends by calling the DLL function `ExitProcess`, not by using a Linux-style system call number.

### Faded Example

**Task:** an x86-64 program that places `0x1234` in R12, passes it on, and exits. Fill blanks 1 to 6, then predict the status.

```nasm
section _____           ; (1)
_____ _start            ; (2)
_start:
    mov r12d, 0x1234
    mov edi, _____      ; (3)
    mov eax, _____      ; (4)
    _____               ; (5)
```

```bash
nasm -f _____ park.asm -o park.o && ld park.o -o park    # (6)
./park
echo $?
```

> [!question] Faded Step  
> Complete the blanks. What number does `echo $?` print, and why is it not 4660 (the decimal value of `0x1234`)?

> [!check]- Answer & Why
>
> 1. `.text`, so the bytes are executable.
> 2. `global`, so `ld` can find the start.
> 3. `r12d`. It matches EDI's 32-bit width.
> 4. `60`, the x86-64 exit number.
> 5. `syscall`.
> 6. `elf64`.
>
> It prints **52**. An exit status keeps only the low 8 bits: `0x1234` ends in `0x34`, which is 52. This is the same "keep the result mod 2^n" idea you met with wraparound, here with n = 8.

### Boundary Conditions & Failure Modes

| What you see | Cause | Fix |
| --- | --- | --- |
| `ld` says i386 input is incompatible with x86-64 output | Missing `-m elf_i386` | Add it |
| `Exec format error` | You ran the `.o` file | Link, then run the executable |
| `ld` warns it cannot find `_start` | Missing `global _start` or a misspelled label | Fix the source, even if the program happens to run |
| Crash after your last instruction | No exit call; the CPU keeps fetching whatever follows | End with the exit sequence |
| Builds cleanly, crashes at once | Code in `.data`, or a wrong name such as `.txt` or `.TEXT` | Use exactly `.text` |
| NASM warns of a "label alone on a line without a colon" | A misspelled instruction such as `syscal` was read as a label | Treat this warning as an error |
| Output is not ELF | `-f` omitted; NASM defaults to a raw binary | Give `-f elf32` or `-f elf64` |
| Status differs from your value by a multiple of 256 | Only the low 8 bits are reported | Predict `value mod 256` |
| Second `echo $?` prints 0 | It reports the first `echo` | Read it immediately after the program |

**A trap that appears to work:** `first32.asm` assembled with `-f elf64` still exited with 42 in my test, because `int 0x80` reaches the 32-bit system call interface even from a 64-bit program. Do not rely on this. Match the format, registers, numbers and entry instruction.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it unaided  
> Write both an x86-32 and an x86-64 program. Put `0xDEADBEEF` in EDX (32-bit) or R8D (64-bit), move it **from that register** into the status argument, and exit. Before building, write the register trace and predict the status. Then build, run and check it with `objdump -f`.

> [!check]- Answer & Why
>
> 
>
```nasm
; x86-32
section .text
global _start
_start:
    mov edx, 0xDEADBEEF
    mov ebx, edx
    mov eax, 1
    int 0x80
```
>
> 
>
```nasm
; x86-64
section .text
global _start
_start:
    mov r8d, 0xDEADBEEF
    mov edi, r8d
    mov eax, 60
    syscall
```
>
> 
>
```bash
nasm -f elf32 p32.asm -o p32.o && ld -m elf_i386 p32.o -o p32
nasm -f elf64 p64.asm -o p64.o && ld p64.o -o p64
```
>
| After | x86-32 state | x86-64 state |
| --- | --- | --- |
| first mov | EDX = `0xDEADBEEF` | R8 = `0x00000000DEADBEEF` |
| second mov | EBX = `0xDEADBEEF` | RDI = `0x00000000DEADBEEF` |
| third mov | EAX = 1 | RAX = 60 |
>
> Status is **239** (`0xEF`), the low byte. The flags and stack are untouched. `objdump -f` should show `EXEC_P` and a nonzero start address.

> [!question] Problem 2: transfer to a broken build  
> A teammate builds this with `nasm -f elf64` and `ld`:
>
> 
>
```nasm
section .txt
_start:
    mov edi, -1
    mov eax, 60
    syscall
```
>
> `ld` warns that it cannot find `_start`, and the program exits with 139. Find both defects. If only `global _start` is added, does it work? What status appears once both are fixed?

> [!check]- Answer & Why  
> **Defect 1:** `.txt` is not `.text`. NASM treats it as an unfamiliar section that is neither executable nor writable. `objdump -h` shows `READONLY, DATA` and no `CODE`.
>
> **Defect 2:** `_start` is not global. With no `.text` section to fall back on, `ld` set no start address, so `objdump -f` shows 0.
>
> Adding only `global _start` fixes the entry point, but execution then begins in a non-executable page and still crashes.
>
> With both fixed, the status is **255**. `-1` in 32 bits is `0xFFFFFFFF` (two's complement), so RDI is `0x00000000FFFFFFFF`, and the low byte is `0xFF`.

**Ready to move on?** You should be able to explain, without looking, why `.o` files do not run and why `.data` code crashes. If either is shaky, redo Step 6 before continuing.

### Retention Anchors

**Decision triggers**

- Writing instructions: put them under `section .text`.
- Building 32-bit: `-f elf32` **and** `-m elf_i386`.
- Predicting a status: take the argument value mod 256.
- Crash with a clean build: check the section name, the entry point and the exit call.

**Invariants**

- NASM translates; `ld` assigns addresses and the entry point; the kernel loads and enforces permissions.
- `_start` is not called like a function, so it must end by asking the kernel to exit.
- The section decides page permissions, subject to the 32-bit compatibility rule above.

**Error traps**

- An object file is not a program.
- A section name is not a comment.
- A program that "happens to work" can still be built wrongly.

**Next:** ch01.it06 makes your program print text.
