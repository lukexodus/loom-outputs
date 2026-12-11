## The Initial Process Stack: argc, argv, and envp at _start

### Advance Organizer

**Where you are.** Chapter 5 is about the stack. So far you have used PUSH and POP to move ESP/RSP, used CALL and RET to save and consume a return address, and drawn frames with saved EBP/RBP and locals. This unit asks what the stack holds *before your program has executed a single instruction*.

**Quick refreshers (one line each).**

- *ch05.it01:* PUSH lowers ESP/RSP by one slot (4 or 8 bytes) and then stores. POP loads and then raises the pointer, so `[rsp]` is always the most recently pushed slot.
- *ch04.it04:* A `while` loop lowers to a test at the top that branches out, then the body, then a jump back. A sentinel loop stops when it reads a special value.
- *ch01.it06:* A bare label is an address constant. `write(fd, buf, len)` needs a *pointer* in ECX/RSI and a *length* in EDX/RDX.

**Spiral links.** From *ch01.it05* you know the build loop: `nasm -f elf64` with `ld`, or `nasm -f elf32` with `ld -m elf_i386`. Because we link with `ld` directly and no C library, the entry symbol `_start` is *your* code and nothing runs before it. From *ch00.it06* you know little-endian layout, and you will use it to read the `argc` slot byte by byte.

**The problem solved.** When you type `./echoargs hi there`, the shell splits the line into words and asks the kernel to start the program with that word list. The kernel needs some place to put the list that exists before any of your code runs. That place is the new process's stack. After this unit you can draw that stack exactly, in both modes, and walk it with a loop.

**Three new ideas (and only three):**

1. At `_start`, `[esp]`/`[rsp]` holds **argc** (the argument count). Next come the **argv** pointers, then a NULL, then the **envp** (environment) pointers, then another NULL.
2. Each of those slots is **pointer-sized**: 4 bytes on x86-32 and 8 bytes on x86-64. Each slot points to a **NUL-terminated string** stored elsewhere, higher up in the stack region.
3. `_start` **is not a function**. No CALL reached it, so there is no return address. The `main(argc, argv, envp)` view you may know from C is built later by libc startup code.

> [!question] Entry Prediction  
> You run `./prog alpha b` as a 64-bit static NASM program (built with `ld`, no libc). Stop at the very first instruction of `_start`. Commit to answers before opening the check:
>
> 1. What 8-byte value sits at `[rsp]`?
> 2. What sits at `[rsp+8]`: the characters `./prog`, or something else?
> 3. Does RDI hold the argument count?
> 4. If the first instruction of `_start` were `ret`, which address would RIP receive?

> [!check]- Answer & Why
>
> 1. **3.** The count includes the program name: `./prog`, `alpha`, `b`. The shell decided the words, and the kernel stores how many there are.
> 2. **A pointer.** `[rsp+8]` holds the 8-byte *address* of the string `./prog\0`, not the characters themselves. The strings live elsewhere, and the slot only says where.
> 3. **No.** The kernel delivers argc and argv on the stack, not in registers. RDI holds whatever the kernel left there. On current Linux that is typically 0, but nothing promises any particular value. The idea that "argc is in a register" describes `main`'s view after libc has passed the values along.
> 4. **3.** RET pops `[rsp]` into RIP, and `[rsp]` is argc. The CPU then tries to fetch an instruction from address `0x3`, which is not mapped, and the process dies with SIGSEGV. There was never a return address to pop.

### Concrete-to-Abstract Model

#### Step 1 — Concrete: one command line, one stack (x86-64)

Take the command `./echoargs hi there`. The shell produces three words, so argc = 3. The kernel builds the new stack and sets RSP to point at the count. Reading upward from RSP in 8-byte slots:

| Address | Contents (8 bytes each) | Meaning |
| --- | --- | --- |
| `rsp+0` | `3` | argc |
| `rsp+8` | pointer → `"./echoargs\0"` | argv[0] |
| `rsp+16` | pointer → `"hi\0"` | argv[1] |
| `rsp+24` | pointer → `"there\0"` | argv[2] |
| `rsp+32` | `0` | NULL: end of argv |
| `rsp+40` | pointer → e.g. `"HOME=/home/user\0"` | envp[0] |
| … | more pointers | envp[1], envp[2], … |
| … | `0` | NULL: end of envp |
| higher | auxiliary-vector pairs, padding, then the string bytes themselves | (beyond this unit) |

The actual addresses change from run to run, because Linux randomizes where the stack is placed. For that reason this unit always speaks in **offsets from RSP**, never in absolute addresses.

The argv strings are copied high in the stack region. They usually sit back to back: `./echoargs\0hi\0there\0`, followed by the environment strings. Your code should not depend on that adjacency. It should always follow the pointers.

#### Step 2 — The same command in x86-32

The order of slots is identical, but every slot is 4 bytes wide:

| Item | x86-32 offset | x86-64 offset |
| --- | --- | --- |
| argc | `[esp+0]` | `[rsp+0]` |
| argv[0] | `[esp+4]` | `[rsp+8]` |
| argv[i] | `[esp+4+4*i]` | `[rsp+8+8*i]` |
| argv NULL | `[esp+4+4*argc]` | `[rsp+8+8*argc]` |
| envp[0] | `[esp+8+4*argc]` | `[rsp+16+8*argc]` |

On x86-64 argc still occupies a full 8-byte slot, even though the count is small. Because of little-endian layout (ch00.it06), the 8 bytes of the count 3 are `03 00 00 00 00 00 00 00`. That means `mov eax, [rsp]`, which reads only the low 4 bytes, also yields 3.

#### Step 3 — Structural diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 470" font-family="monospace" font-size="13">  
<title>(svg_diagram) x86-64 initial stack at _start for ./echoargs hi there: pointer slots near RSP point to NUL-terminated strings at higher addresses</title>  
<text x="60" y="25" fill="currentColor">lower addresses (RSP points here)</text>  
<g fill="none" stroke="currentColor">  
<rect x="60" y="40" width="260" height="34" /><rect x="60" y="74" width="260" height="34" /><rect x="60" y="108" width="260" height="34" /><rect x="60" y="142" width="260" height="34" /><rect x="60" y="176" width="260" height="34" /><rect x="60" y="210" width="260" height="34" /><rect x="60" y="244" width="260" height="34" /><rect x="60" y="278" width="260" height="34" /><rect x="60" y="312" width="260" height="34" />  
<rect x="420" y="320" width="220" height="30" /><rect x="420" y="352" width="220" height="30" /><rect x="420" y="384" width="220" height="30" /><rect x="420" y="416" width="220" height="30" />  
</g>  
<g fill="currentColor">  
<text x="5" y="62">rsp→</text>  
<text x="70" y="62">+0 argc = 3</text>  
<text x="70" y="96">+8 argv[0] ptr</text>  
<text x="70" y="130">+16 argv[1] ptr</text>  
<text x="70" y="164">+24 argv[2] ptr</text>  
<text x="70" y="198">+32 0 (argv NULL)</text>  
<text x="70" y="232">+40 envp[0] ptr</text>  
<text x="70" y="266">... more envp ptrs</text>  
<text x="70" y="300"> 0 (envp NULL)</text>  
<text x="70" y="334"> auxv, padding ...</text>  
<text x="430" y="340">"./echoargs\0"</text>  
<text x="430" y="372">"hi\0"</text>  
<text x="430" y="404">"there\0"</text>  
<text x="430" y="436">"HOME=...\0"</text>  
<text x="420" y="310">string area (higher addresses)</text>  
<text x="60" y="465">higher addresses ↓ (each slot = 8 bytes; on x86-32 the same layout uses 4-byte slots)</text>  
</g>  
<g stroke="currentColor" fill="none" marker-end="url(#ah)">  
<line x1="320" y1="91" x2="420" y2="335" /><line x1="320" y1="125" x2="420" y2="367" /><line x1="320" y1="159" x2="420" y2="399" /><line x1="320" y1="227" x2="420" y2="431" />  
</g>  
</svg>

#### Step 4 — Who reads this stack, and when

```mermaid
flowchart LR
  A[shell splits command line into words] --> B[execve asks kernel to start program]
  B --> C[kernel copies strings + builds argc / argv / NULL / envp / NULL on new stack]
  C --> D[RSP/ESP points at argc; jump to ELF entry point _start]
  D --> E{who owns _start?}
  E -->|ld only, no libc| F[your _start reads the slots directly and must exit via syscall]
  E -->|gcc + libc| G[libc's _start reads the slots, then calls main with argc, argv, envp]
  G --> H[main has a real return address because libc CALLed it]
```

#### Step 5 — The invariant

> **At process entry, the stack pointer points at argc. Directly above it is an array of argc pointer-sized slots ending in a NULL slot. Directly above that NULL is the envp array, which ends in its own NULL. Every non-NULL slot points to a NUL-terminated string. No return address exists anywhere in this picture.**

**Windows contrast.** A Windows x64 process does not receive argc/argv on its entry stack. The entry routine supplied by the C runtime (for example `mainCRTStartup`) gets the command line as *one* string through the `GetCommandLine` API. The C runtime splits that string into words and only then calls `main`. The "argv array on the stack" picture in this unit is specific to Linux (and other System V-style) ELF startup.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example (x86-64): print every argument, one per line

**Specification.** Print each argv string followed by a newline, then exit with status 0. Stop at the NULL slot rather than counting with argc, because the NULL sentinel bounds the loop even if argc were unusual.

**Register plan** (a spec-to-register table, as in earlier units):

| Role | Register | Why |
| --- | --- | --- |
| pointer to the current argv *slot* | R13 | `syscall` clobbers RCX and R11, and RAX/RDI/RSI/RDX are consumed by `write`, so R13 survives every syscall here |
| the string pointer read from the slot | RSI | this is exactly where `write` wants `buf` |
| string length | RDX | this is exactly where `write` wants `len` |
| syscall number / fd | RAX / RDI | `write` = 1, `exit` = 60 |

```nasm
; echoargs64.asm — print each argv string on its own line (x86-64 Linux, no libc)
        global  _start

        section .data
nl:     db      10                  ; one newline byte

        section .text
_start:
        lea     r13, [rsp+8]        ; (1) r13 = ADDRESS of the argv[0] slot (LEA: no memory read)
next_arg:
        mov     rsi, [r13]          ; (2) rsi = CONTENTS of the slot = pointer to a string
        test    rsi, rsi            ; (3) NULL slot? (TEST rsi,rsi sets ZF iff rsi == 0)
        jz      done                ;     yes -> end of argv
        xor     edx, edx            ; (4) rdx = 0 (32-bit write zeroes bits 63:32)
.len:
        cmp     byte [rsi+rdx], 0   ; (5) reached the NUL terminator?
        je      .write
        inc     rdx                 ;     length++
        jmp     .len
.write:
        mov     eax, 1              ; (6) write(1, rsi, rdx)
        mov     edi, 1
        syscall                     ;     clobbers rcx, r11; rax = bytes written or -errno
        mov     eax, 1              ; (7) write(1, nl, 1)
        mov     edi, 1
        lea     rsi, [rel nl]
        mov     edx, 1
        syscall
        add     r13, 8              ; (8) advance one 8-byte slot
        jmp     next_arg
done:
        mov     eax, 60             ; (9) exit(0)
        xor     edi, edi
        syscall                     ;     never returns: _start has no caller to return to
```

**Causal annotations.**

- **(1) vs (2).** Here the MOV-versus-LEA choice decides correctness. `lea r13, [rsp+8]` stores *where the slot is*. `mov rsi, [r13]` loads *what the slot contains*, which is itself an address. Two levels of indirection are in play: the slot address leads to the string address, which leads to the characters.
- **(3).** The loop is a pre-test (top-tested) loop with a sentinel. It runs once per argv entry and stops on the NULL slot at `[rsp+8+8*argc]`.
- **(5).** `byte` is required because neither operand tells NASM the size: one is memory and the other is an immediate.
- **(8).** The step must be exactly the slot width. Using `add r13, 4` here would read half of one pointer joined to half of the next, which is a classic bug when porting from x86-32.
- **(9).** The program ends with `exit`, not `ret`. See Misconception 2 below.

**Build and run** (the build loop from ch01.it05):

```bash
nasm -f elf64 echoargs64.asm -o echoargs64.o
ld echoargs64.o -o echoargs64
./echoargs64 hi there
./echoargs64 "two words" x
```

By the program's logic, the first run prints `./echoargs64`, `hi`, and `there`, each on its own line. The second run prints three lines, and its second line is `two words`. The shell, not the kernel or your code, removed the quotes and kept the two words together as one argument.

**Predict-run-compare in GDB.** Make your prediction first, then check it:

```bash
gdb -q --args ./echoargs64 hi there
```

```
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/gx $rsp                 # predict: 0x3
(gdb) x/8xb $rsp                # predict: 03 00 00 00 00 00 00 00  (little-endian)
(gdb) x/5gx $rsp                # argc, three pointers, then 0
(gdb) x/s *(char **)($rsp+8)    # predict: "./echoargs64" (GDB may show the full path it ran)
(gdb) x/s *(char **)($rsp+16)   # predict: "hi"
(gdb) x/gx $rsp+32              # predict: 0x0  (argv NULL)
(gdb) x/s *(char **)($rsp+40)   # first environment string
(gdb) info registers rdi rsi    # NOT argc / argv
```

`starti` stops on the very first instruction, before anything has moved RSP. That is the only moment when these offsets are exact.

**AT&T lens.** The same loads in GAS syntax are `leaq 8(%rsp), %r13` / `movq (%r13), %rsi` / `cmpb $0, (%rsi,%rdx)` / `addq $8, %r13`. In x86-32 they become `leal 4(%esp), %esi` / `movl (%esi), %ecx` / `addl $4, %esi`. The source comes first, and the `b/l/q` suffix carries the size that NASM expresses with `byte`/`dword`/`qword`.

#### Faded Example (x86-32): you fill the blanks

In this version **ESI** walks the argv slots, **ECX** carries the string pointer (where `write` wants `buf` under `int 0x80`), and **EDX** is the length. `int 0x80` changes only EAX, so ESI survives each call.

```nasm
; echoargs32.asm — x86-32 Linux, no libc
        global  _start
        section .data
nl:     db      10
        section .text
_start:
        lea     esi, [esp + ___A___]    ; address of the argv[0] slot
next_arg:
        mov     ecx, [esi]              ; string pointer
        test    ecx, ecx
        jz      done
        xor     edx, edx
.len:
        cmp     byte [ecx+edx], 0
        je      .write
        inc     edx
        jmp     .len
.write:
        mov     eax, ___B___            ; write
        mov     ebx, 1
        int     0x80
        mov     eax, 4
        mov     ebx, 1
        mov     ecx, ___C___            ; address of the newline byte
        mov     edx, 1
        int     0x80
        add     esi, ___D___            ; next slot
        jmp     next_arg
done:
        mov     eax, 1                  ; exit
        xor     ebx, ebx
        int     0x80
```

Build with `nasm -f elf32 echoargs32.asm -o echoargs32.o && ld -m elf_i386 echoargs32.o -o echoargs32`.

> [!question] Fill A–D, then answer: in GDB after `starti`, which single command shows argv[1] as text?

> [!check]- Answer & Why
>
> - **A = 4.** argc occupies the 4-byte slot at `[esp]`, so argv[0]'s slot starts 4 bytes higher.
> - **B = 4.** `write` is syscall 4 under `int 0x80` (it is 1 only under x86-64 `syscall`).
> - **C = `nl`.** A bare label is an address constant, and `write` needs the address, not the byte. On x86-32 an absolute address is fine, so no `rel` is needed.
> - **D = 4.** On x86-32 pointer slots are 4 bytes. Using 8 would skip every other argument and could step right past the NULL sentinel into envp.
> - **GDB:** `x/s *(char **)($esp+8)`. argv[1] is at `[esp+4+4*1]`, and dereferencing that slot gives the string's address, which `x/s` then prints as text.

#### Misconception Repair

**Misconception 1: "argc and argv arrive in registers at `_start`."**  
This belief comes from C, where `main` appears to receive `argc` and `argv` as ordinary parameters. That view is real, but it is produced *later* by libc's startup code, which reads the stack slots and hands them on through the calling convention covered in upcoming units. At `_start` itself, the kernel has written the values into memory only.

**Test it yourself.** Run `starti` followed by `info registers rdi rsi` (or `edi esi` in 32-bit mode). The values will not equal argc and a pointer to the argv array; on current Linux they are typically zero. Then run `x/gx $rsp` and see 3. The correct mental model is that the data lives *at* the stack pointer, not *in* the registers.

**Misconception 2: "`_start` is called like a function, so it can just `ret`."**  
A function has a return address because a CALL pushed one. Nothing CALLed `_start`. The kernel set RIP to the ELF entry point and RSP to argc. Trace `ret` as the first instruction of the 32-bit program, run as `./p a b`:

| Step | ESP | `[esp]` | EIP after |
| --- | --- | --- | --- |
| before `ret` | S | `3` (argc) | address of `ret` |
| `ret` pops | S+4 | (argv[0] ptr) | `0x00000003` |
| fetch at `0x3` | — | — | page not mapped → **SIGSEGV** |

The x86-64 version is identical except for the slot width: RIP becomes 3, and the process faults.

The cure is the `exit` syscall: `mov eax,1 / xor ebx,ebx / int 0x80` on x86-32, or `mov eax,60 / xor edi,edi / syscall` on x86-64. Compare this with a C `main`. Its `return` works because libc's `_start` did CALL it, and after `main` returns, libc itself issues the exit.

**Bonus mix-up: "the strings are in the argv slots."** The slots hold *addresses*. A long argument such as `"two words"` does not make its slot any wider. Every slot is exactly 4 or 8 bytes, which is why scaled offsets like `4*i` and `8*i` work.

### Exit Check (Production & Transfer)

> [!question] 1 — Causal explanation  
> Explain in 2–3 sentences why `add r13, 4` in the x86-64 walker produces garbage pointers, while `add esi, 4` in the x86-32 walker is correct. Use the words *slot width* and *little-endian*.

> [!check]- Answer & Why  
> On x86-64 each argv slot is 8 bytes, so advancing by 4 lands in the middle of a pointer. The next 8-byte load then combines the high 4 bytes of one pointer with the low 4 bytes of the next, giving a nonsense address that is likely to fault or print garbage. On x86-32 the slot width is 4 bytes, so `+4` lands exactly on the next pointer. Little-endian order explains *what* the bad load contains: the high half of pointer i lands in the low bytes of the register, and the low half of pointer i+1 lands in the high bytes. The rule to keep is that the step must equal the slot width for the mode.

> [!question] 2 — Novel application (x86-64)  
> Write a `_start` that exits with a status equal to the number of environment variables, so the shell can show it with `echo $?`. Do not print anything. Then predict the output of `env -i A=1 B=2 ./countenv; echo $?`.

> [!check]- Answer & Why
>
> 
>
```nasm
; countenv.asm — x86-64
        global  _start
        section .text
_start:
        mov     rcx, [rsp]              ; argc
        lea     rbx, [rsp+rcx*8+16]     ; envp[0] slot = rsp + 8 + 8*argc + 8
        xor     edi, edi                ; count = 0 (also exit status register)
.loop:
        cmp     qword [rbx], 0          ; envp NULL?
        je      .done
        inc     edi
        add     rbx, 8
        jmp     .loop
.done:
        mov     eax, 60                 ; exit(count)
        syscall
```
>
> Build: `nasm -f elf64 countenv.asm -o countenv.o && ld countenv.o -o countenv`.
>
> **Why `+16`:** 8 bytes skip argc, `8*argc` skips the argv pointers, and 8 more bytes skip the argv NULL. `env -i A=1 B=2` starts the program with an environment of exactly two strings, so the status printed is **2**. Exit statuses are reduced mod 256 (modular wraparound), so very large environments would wrap. `qword` is required because the immediate 0 has no size of its own. The x86-32 version uses `lea ebx, [esp+ecx*4+8]`, `cmp dword [ebx], 0`, and `add ebx, 4`, then exits with `mov eax, 1` and the count in EBX.

> [!question] 3 — Transfer trace (x86-32)  
> The command is `./p "" z`, where the first argument is an empty string. Give argc, the contents of `[esp+8]`, the length your x86-32 walker computes for argv[1], and what it prints for that argument.

> [!check]- Answer & Why  
> **argc = 3.** An empty string is still a word that the shell passes, so it counts. `[esp+8]` is argv[1]: a **non-NULL pointer** to a string whose first byte is the NUL terminator. The walker's `test ecx, ecx` sees a nonzero pointer and continues. The length loop finds the NUL immediately, so the length is **0**. `write` sends 0 bytes and then the newline, producing a blank line. The case shows why the loop's stop test checks the *pointer* (for the NULL slot) and the length loop checks the *byte* (for the NUL terminator). An empty string and the end of the array are different things.

### Retention Anchors

**Core primitives**

- At entry, `[esp]`/`[rsp]` = argc, followed by argv[0..argc-1], then NULL, then envp[0..], then NULL.
- Slot width is 4 bytes on x86-32 and 8 bytes on x86-64. Offsets: argv[i] at `[esp+4+4*i]` or `[rsp+8+8*i]`, and envp[0] at `[esp+8+4*argc]` or `[rsp+16+8*argc]`.
- Each slot holds a *pointer*. The characters are NUL-terminated and sit at higher addresses.

**Causal edges**

- The shell splits the words, the kernel copies the strings and builds the pointer arrays, and RSP/ESP is left pointing at argc before the jump to `_start`.
- No CALL reached `_start`, so no return address exists, so `ret` pops argc into RIP/EIP and faults. The program must end with the exit syscall.
- libc's `_start` reads these slots and calls `main`. That CALL is why `main` alone gets a return address and its parameters.
- `lea` gives the slot's address, `mov [slot]` gives the string's address, and `byte [ptr+len]` reads a character.

**Boundary conditions**

- The offsets are exact only at the first instruction. Any PUSH, CALL, or `sub rsp` before you read them shifts every offset.
- Stack addresses change between runs because of randomization. Reason in offsets from RSP/ESP and never hard-code addresses.
- Stop on the NULL slot rather than trusting argc alone. An empty argument is a non-NULL pointer to `"\0"`, which is not the end of the array.
- Do not assume the strings are adjacent in memory. Follow the pointers.
- Windows does not use this layout: the C runtime obtains one command-line string through `GetCommandLine` and splits it itself.

**Next unit (ch05.it05):** Clobbered registers and preservation contracts. Once one routine calls another, which registers can each side trust to survive the call?
