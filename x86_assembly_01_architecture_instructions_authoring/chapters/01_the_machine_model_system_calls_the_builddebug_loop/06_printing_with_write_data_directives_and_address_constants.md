## Printing with write: Data Directives and Address Constants

### Advance Organizer

**Where you are:** Chapter 1 (The Machine Model, System Calls & the Build-Debug Loop), unit 12 of 57. So far your programs have only exited with a status code, so the only visible result was `echo $?`. This unit makes a program print text.

**Refresher on what you need:**

- *Assemble, link, run (ch01.it05):* a NASM file has sections and a `_start` label. You build it with `nasm` plus `ld` and run it.
- *Byte-addressed memory (ch00.it06):* every address names exactly one byte, so a multi-byte thing is found by the address of its first byte.

**The problem this unit solves:** printing needs text stored in memory and a syscall that is told where the text is and how long it is. This unit introduces four ideas:

1. `write(fd, buf, len)` is syscall **4** on x86-32 and syscall **1** on x86-64. The stream number (*descriptor*) goes in EBX or RDI.
2. `db` defines bytes in memory, and `len equ $ - label` lets the assembler count them for you.
3. A bare label such as `msg` is an **address constant**, so `mov ecx, msg` loads a location, not text.
4. The kernel needs an explicit length because it never searches for the end of the text.

> [!question] Entry Prediction  
> The assembler has placed these six bytes in memory, starting at the (illustrative) address `0x0804A000`:  
> `48 65 6C 6C 6F 0A`  
> The label `msg` names the first byte. After `mov ecx, msg` runs, what does ECX hold?  
> (a) the six characters `Hello` plus newline, (b) the number `0x0804A000`, (c) the number `0x48`.  
> Commit to one answer and say why before opening the check.

> [!check]- Answer & Why  
> **(b).** ECX is a 32-bit register, which is 4 bytes, so it cannot hold six bytes of text. The assembler replaces the name `msg` with a number, the address of the first byte, and `mov ecx, msg` copies that number like any other immediate. Option (c) would need a memory read, and no instruction here reads memory. The text stays in `.data`, untouched.

### Concrete-to-Abstract Model

**Concrete case.** Here is what `msg: db "Hello", 10` produces in memory. `db` means "define bytes". A quoted string is shorthand for its ASCII byte values, and the bare `10` is one more byte, the newline (`0x0A`).

| Address (illustrative) | Byte | Meaning |
| --- | --- | --- |
| `0x0804A000` ← `msg` | `0x48` | `H` |
| `0x0804A001` | `0x65` | `e` |
| `0x0804A002` | `0x6C` | `l` |
| `0x0804A003` | `0x6C` | `l` |
| `0x0804A004` | `0x6F` | `o` |
| `0x0804A005` | `0x0A` | newline |
| `0x0804A006` ← `$` right after |  | next free address |

Your real addresses are chosen by the linker and will differ. Endianness does not rearrange this text, because it only concerns numbers made of several bytes. Each character here is a single byte, stored in reading order.

**The length.** `len equ $ - msg` uses `$`, the assembler's "address right now" counter. At that line `$` is `0x0804A006`, so `len` becomes `0x0804A006 - 0x0804A000 = 6`. `equ` names a constant and reserves no memory.

| Source line | Bytes emitted into the file |
| --- | --- |
| `msg: db "Hello", 10` | 6 (the text bytes) |
| `len equ $ - msg` | 0 (a name for the number 6) |
| `mov ecx, msg` | one instruction whose immediate field holds the address of `msg` |
| `mov edx, len` | one instruction whose immediate field holds 6 |

**Structure.** The diagram shows what the kernel is given and what it does with it.

```mermaid
flowchart LR
  subgraph REG["Registers (x86-32)"]
    A["EAX = 4 (which service: write)"]
    B["EBX = 1 (which stream: stdout)"]
    C["ECX = address of msg"]
    D["EDX = 6 (how many bytes)"]
  end
  subgraph MEM[".data memory"]
    M0["msg+0 : 0x48 H"]
    M1["msg+1 : 0x65 e"]
    M2["msg+2 : 0x6C l"]
    M3["msg+3 : 0x6C l"]
    M4["msg+4 : 0x6F o"]
    M5["msg+5 : 0x0A newline"]
  end
  C -->|"points at the first byte"| M0
  M0 --> M1 --> M2 --> M3 --> M4 --> M5
  D -->|"kernel reads exactly this many bytes"| M5
  REG -->|"int 0x80"| K["Kernel copies bytes to descriptor 1"]
  M5 -->|"bytes in place"| K
```

**Invariant.** `write(fd, buf, len)` delivers the `len` bytes starting at address `buf` to the stream numbered `fd`. Three independent facts are required: *which stream*, *where the bytes start*, and *how many*. Descriptor 1 is standard output and descriptor 2 is standard error. Nothing in the call tells the kernel where the text ends except `len`.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: x86-32

```nasm
; hello32.asm : print "Hello", newline, then exit with status 0
section .data
msg:    db "Hello", 10        ; 6 bytes: 48 65 6C 6C 6F 0A
len     equ $ - msg           ; assembler computes 6; stores nothing

section .text
global _start
_start:
    mov eax, 4                ; syscall number 4 = write
    mov ebx, 1                ; fd 1 = standard output
    mov ecx, msg              ; ADDRESS of the first byte (a number)
    mov edx, len              ; byte count = 6
    int 0x80                  ; enter the kernel; EAX returns bytes written

    mov eax, 1                ; syscall number 1 = exit (x86-32)
    mov ebx, 0                ; status 0
    int 0x80
```

Build and run:

```bash
nasm -f elf32 hello32.asm -o hello32.o
ld -m elf_i386 hello32.o -o hello32
./hello32
echo $?
```

You should see `Hello` on its own line, then `0` from the `echo`. The register trace below uses the illustrative address. `?` means a value this program never relied on.

| After instruction | EAX | EBX | ECX | EDX |
| --- | --- | --- | --- | --- |
| `mov eax, 4` | 4 | ? | ? | ? |
| `mov ebx, 1` | 4 | 1 | ? | ? |
| `mov ecx, msg` | 4 | 1 | `0x0804A000` | ? |
| `mov edx, len` | 4 | 1 | `0x0804A000` | 6 |
| `int 0x80` | **6** (bytes written) | 1 | `0x0804A000` | 6 |
| `mov eax, 1` | 1 | 1 | `0x0804A000` | 6 |
| `mov ebx, 0` | 1 | 0 | `0x0804A000` | 6 |
| `int 0x80` | process ends with status 0 |  |  |  |

The kernel replaces EAX with the write's return value, the number of bytes actually written, or a negative error code on failure. That is why the program reloads EAX with `1` before exiting.

#### Worked example B: x86-64, same task

```nasm
; hello64.asm
section .data
msg:    db "Hello", 10
len     equ $ - msg

section .text
global _start
_start:
    mov rax, 1                ; syscall number 1 = write (NOT 4 here)
    mov rdi, 1                ; fd 1 = standard output (a different "1")
    mov rsi, msg              ; address of the first byte
    mov rdx, len              ; byte count
    syscall                   ; RAX = bytes written; RCX and R11 overwritten

    mov rax, 60               ; exit on x86-64 is 60, not 1
    mov rdi, 0
    syscall
```

```bash
nasm -f elf64 hello64.asm -o hello64.o
ld hello64.o -o hello64
./hello64
echo $?
```

Both `rax = 1` and `rdi = 1` appear, but they are different facts: one selects the service and the other selects the stream. They share a value only by coincidence.

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Entry instruction | `int 0x80` | `syscall` |
| Write's number (register) | 4 (EAX) | 1 (RAX) |
| Descriptor | EBX | RDI |
| Buffer address | ECX | RSI |
| Length | EDX | RDX |
| Return value | EAX | RAX |
| Extra clobbers | none | RCX, R11 |
| Exit number / status | 1 / EBX | 60 / RDI |

**AT&T (GAS) reading lens.** Source comes first, registers carry `%`, and immediates carry `$`. In the third line below, `$msg` means "the address constant itself":

```
movl $4,   %eax
movl $1,   %ebx
movl $msg, %ecx        # $msg = the address as an immediate number
movl $len, %edx
int  $0x80
```

On x86-64 the same lines use `movq` and `%rax`, `%rdi`, `%rsi`, `%rdx`, and end in `syscall`. GAS spells `db "Hello", 10` as `.ascii "Hello\n"` and spells `$ - msg` as `. - msg`, because `.` plays the role of `$`. Without the `$` prefix, `msg` would mean something different, which a later unit covers.

**Windows contrast.** Windows has no stable public syscall numbers. A program asks a DLL for service by calling `WriteFile` under the Windows x64 ABI, with arguments in RCX, RDX, R8, and R9, and it obtains a console handle from `GetStdHandle` instead of using a fixed `1`. The three ingredients are still there: which stream, where the bytes are, and how many.

> [!question] Faded Step  
> Fill the blanks so this x86-64 program writes `Oops` plus a newline to **standard error**, and say what you would see for `./oops 2>/dev/null` and for `./oops >/dev/null`. In the shell, `>/dev/null` discards descriptor 1, and `2>/dev/null` discards descriptor 2.
>
> 
>
```nasm
section .data
msg:    db "Oops", 10
len     equ $ - msg
section .text
global _start
_start:
    mov rax, ____
    mov rdi, ____
    mov rsi, ____
    mov rdx, ____
    syscall
    mov rax, 60
    mov rdi, 0
    syscall
```

> [!check]- Answer & Why  
> Fill the blanks with `1`, `2`, `msg`, and `len`. RAX = 1 still selects write. RDI = 2 selects standard error. RSI holds the address constant, and RDX holds the byte count of 5 (four letters plus the newline).  
> With `2>/dev/null` nothing appears, because the text went to descriptor 2 and the shell discarded it. With `>/dev/null` the text still appears, because only descriptor 1 was discarded. The stream choice lives entirely in RDI.

#### Misconception repair

**Misconception 1: "`mov ecx, msg` copies the string's characters into the register."** This fails on size alone, since ECX is 4 bytes and `Hello` plus newline is 6. It also fails on mechanism: `msg` becomes an immediate number when the program is built, just like the 4 in `mov eax, 4`. The characters never move, and the kernel reads them directly from memory at the address you supplied.

**Misconception 2: "The kernel finds the end of the text itself."** `write` has no notion of a string. It copies exactly `len` bytes.

> [!question] Predict  
> You change `len equ $ - msg` to `len equ 3`. What prints, and where does your shell prompt appear afterward?

> [!check]- Answer & Why  
> It prints `Hel` with no newline, so the next shell prompt appears on the same line right after it. The kernel obeyed the three bytes you asked for. It did not look at the text at all, so it could not know a newline was intended.  
> A length that is too large is also not detected. The kernel would send extra bytes that follow your text in memory. [Inference] In this tiny program those would most likely be zero padding that a terminal does not visibly draw, but in a larger program they could be other data.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation and transfer  
> This x86-64 data section is assembled with the same code as `hello64.asm`, which loads `rsi` with `msg` and `rdx` with `len`:
>
> 
>
```nasm
section .data
msg:    db "OK", 10
pad:    db "XYZ"
len     equ $ - msg
```
>
> (a) What are the value of `len`, what bytes does the kernel write, and what does RAX hold right after the `syscall`, assuming the write succeeds? (b) Explain causally why the kernel prints more than "OK". (c) Give two different one-line fixes.

> [!check]- Answer & Why  
> (a) `len` is 6, because `$` is the address after `XYZ` and `msg` is 6 bytes earlier (`OK` + newline + `XYZ`). The kernel writes `4F 4B 0A 58 59 5A`, which shows as `OK`, a newline, then `XYZ`. RAX holds 6, the number of bytes written.  
> (b) `$` means "the address at this line", not "the end of `msg`". The kernel copies exactly `len` bytes starting at `rsi` and knows nothing about the label `pad`.  
> (c) Either move `len equ $ - msg` to directly after the `msg` line, or write `len equ pad - msg`, which measures from `msg` to the next label.

> [!question] Exit Check 2: Unassisted production  
> Write a complete x86-32 NASM program that prints `Ok` plus a newline to standard error and then exits with status 3. Give the build commands and the command that shows the exit status.

> [!check]- Answer & Why
>
> 
>
```nasm
section .data
msg:    db "Ok", 10
len     equ $ - msg          ; 3
section .text
global _start
_start:
    mov eax, 4               ; write
    mov ebx, 2               ; stderr
    mov ecx, msg
    mov edx, len
    int 0x80
    mov eax, 1               ; exit
    mov ebx, 3               ; status 3
    int 0x80
```
>
> 
>
```bash
nasm -f elf32 ok.asm -o ok.o
ld -m elf_i386 ok.o -o ok
./ok
echo $?
```
>
> The exit status is read from the shell afterward and should be 3. Each choice follows from the invariant: the syscall number in EAX is 4, the stream is 2, the address constant goes in ECX, and the length of 3 goes in EDX.

### Retention Anchors

**Core primitives**

- `write(fd, buf, len)` is syscall 4 on x86-32 (`int 0x80`; EBX, ECX, EDX) and syscall 1 on x86-64 (`syscall`; RDI, RSI, RDX).
- `db "text", 10` emits bytes, `equ` emits none, and `$` is the current address.
- A bare label used as an operand is an address constant, a number.

**Causal edges**

- A label becomes a number at build time, so `mov reg, label` copies an address and the characters stay in memory.
- The kernel has no way to detect the end of text, so you must supply `len`, and `$ - label` makes the assembler count it.
- The stream number selects where the bytes go. Descriptor 1 is stdout and descriptor 2 is stderr.
- A successful `write` leaves the byte count in EAX/RAX, which overwrites the syscall number.

**Boundary conditions**

- `len equ $ - msg` is correct only when placed immediately after the `db` it measures. Otherwise use `later_label - msg`.
- The x86-32 and x86-64 numbers differ for both write (4 vs 1) and exit (1 vs 60).
- x86-64 `syscall` overwrites RCX and R11, so do not keep live values in them across it.
- Next unit, ch01.it07, turns this program-checking habit into a debug loop with GDB and objdump.
