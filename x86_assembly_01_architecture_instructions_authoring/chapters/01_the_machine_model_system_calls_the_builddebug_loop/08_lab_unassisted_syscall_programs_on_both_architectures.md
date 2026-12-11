## Lab: Unassisted Syscall Programs on Both Architectures

### Advance Organizer

**Goal.** Take a one-paragraph spec ("print two strings, then exit with a computed status") and produce a working x86-32 program and a working x86-64 program, with no reference sheet. You will also predict every register value by hand before the machine shows you the real ones.

**Refresher on what you already own** (one sentence each):

- **ch01.it04:** `int 0x80` (x86-32) and `syscall` (x86-64) ask the kernel for a service. The service number goes in EAX/RAX and the arguments go in fixed registers.
- **ch01.it06:** `write(fd, buf, len)` prints bytes. A bare label such as `msg` is an address constant, and `len equ $ - msg` makes the assembler count the bytes for you.
- **ch01.it07:** In GDB, `starti`, `stepi`, `info registers`, and `x/<n><fmt>` show the machine's real state, and `objdump -d -M intel` shows the encoded bytes.

**Two ideas introduced here:**

1. **Spec-to-register planning table.** Before writing any code, list each syscall the spec needs. For each one, write the number and every argument register, plus anything the call destroys. The table is a checklist of what the registers must hold at the instant of the kernel call.
2. **Predict-run-compare loop.** Write your predicted register, stdout, and exit-status values down first. Then run the program, then step it in GDB and compare each value against your prediction.

**When to use this procedure.** Use it whenever you must write or hand-trace a routine whose only job is to talk to the kernel. It is also the discipline for every later unit.

**Defaults taken.**

- Work in `~/asm/ch01/`.
- The VM's kernel can run both 32-bit and 64-bit ELF files. If the shell refuses to execute `two32`, the VM lacks 32-bit support and you should fix that before continuing.
- Programs are strictly local lab programs.

---

> [!question] Entry Prediction  
> A teammate "ports" an x86-32 program to x86-64 by renaming registers by role: `eax→rax`, `ebx→rbx`, `ecx→rcx`, `edx→rdx`. They change `int 0x80` to `syscall`, change `-f elf32` to `-f elf64`, and keep the numbers (4 for write, 1 for exit).  
> Predict: does `Hello` appear? What goes wrong, and at which instruction does the first wrong thing happen?
>
> > [!check]- Answer & Why  
> > Nothing prints, and the first wrong thing is the first `syscall`. On x86-64, the number 4 is not `write`, because `write` is 1. The kernel also reads the file descriptor, buffer, and length from RDI, RSI, and RDX. The port put them in RBX, RCX, and RDX, so only RDX happens to be right.  
> > The trap gets worse at exit. The "exit" line loads 1, which on x86-64 means `write`, so the program never exits. It then runs off the end of the code, which most likely crashes [Inference].  
> > Renaming registers changes the names but not the roles. The syscall numbers, the argument registers, and the entry instruction all differ.

---

### Conceptual Why + Worked Example

#### Why the procedure works

The kernel never sees your source code or your comments. At the instant of `int 0x80` or `syscall`, it reads a fixed set of registers: the number first, then the arguments. Everything you wrote before that instruction only exists to put the right values into those registers. A planning table makes that explicit. You build the table from the spec, you write code that fills exactly the table's cells, and the loop checks that the registers really held what you planned.

Here is how the loop fits together:

```mermaid
flowchart TD
    A["Spec paragraph"] --> B["Planning table"]
    B --> C["Hand trace: predicted registers, stdout, exit status"]
    C --> D["Write source"]
    D --> E["nasm + ld"]
    E --> F["Run: read stdout and exit status"]
    F --> G["GDB: stepi and compare registers to prediction"]
    G -->|all match| H["Done"]
    G -->|mismatch| I["Fix the trace first, then the code"]
    I --> C
```

The loop sends a mismatch back to the **trace**, not straight to the code. A program can print the right text while your mental model is wrong, and the boundary section shows a concrete case.

#### Worked example, step 1: the spec

> **Spec W.** Print `Hello` and a newline to standard output (**stdout**, file descriptor 1). Then print `Bye` and a newline to stdout. Then end the program with an **exit status** (the small number the shell shows with `echo $?`) equal to the total number of bytes printed.

**Design decision and recommendation adopted:** the total is computed at assembly time with `equ`. The CPU's own arithmetic instructions arrive in a later unit. Assembler arithmetic gives the same number with no new instructions.

#### Step 2: the planning table

I write `&msg1` for "the numeric address that `msg1` names". `len1` is 6 (`Hello` is 5 bytes plus the newline byte 10), `len2` is 4, and `total` is 10.

**x86-32** (`int 0x80`):

| Call | EAX (number) | EBX (fd or status) | ECX (buffer) | EDX (length) | Destroyed by the call |
| --- | --- | --- | --- | --- | --- |
| write Hello | 4 | 1 | &msg1 | len1 | EAX (becomes the return value) |
| write Bye | 4 | 1 | &msg2 | len2 | EAX |
| exit | 1 | total | none | none | never returns |

**x86-64** (`syscall`):

| Call | RAX (number) | RDI (fd or status) | RSI (buffer) | RDX (length) | Destroyed by the call |
| --- | --- | --- | --- | --- | --- |
| write Hello | 1 | 1 | &msg1 | len1 | RAX, RCX, R11 |
| write Bye | 1 | 1 | &msg2 | len2 | RAX, RCX, R11 |
| exit | 60 | total | none | none | never returns |

Notice that **1 means `exit` on x86-32 and `write` on x86-64**. That collision is why renaming never works.

---

#### Step 3: the x86-32 source

Save as `~/asm/ch01/two32.asm`. The line numbers below are the ones the trace refers to.

```nasm
; two32.asm - x86-32 Linux: print two strings, exit with total length
section .data
msg1    db "Hello", 10
len1    equ $ - msg1
msg2    db "Bye", 10
len2    equ $ - msg2
total   equ len1 + len2

section .text
global _start
_start:
    mov eax, 4          ; write
    mov ebx, 1          ; fd 1 = stdout
    mov ecx, msg1       ; address of the text
    mov edx, len1       ; byte count
    int 0x80

    mov eax, 4
    mov ebx, 1
    mov ecx, msg2
    mov edx, len2
    int 0x80

    mov eax, 1          ; exit
    mov ebx, total      ; status
    int 0x80
```

Here are the key lines:

- **Lines 12 to 16:** the first write. Line 16 is `int 0x80`.
- **Lines 18 to 22:** the second write.
- **Lines 24 to 26:** the exit.

**Hand trace.** This is your prediction, which you write before running anything. The values are in decimal.

| Moment | EAX | EBX | ECX | EDX | Stdout so far |
| --- | --- | --- | --- | --- | --- |
| Just before line 16 | 4 | 1 | &msg1 | 6 | (nothing) |
| Just after line 16 | **6** | 1 | &msg1 | 6 | `Hello⏎` |
| Just before line 22 | 4 | 1 | &msg2 | 4 | `Hello⏎` |
| Just after line 22 | **4** | 1 | &msg2 | 4 | `Hello⏎Bye⏎` |
| Just before line 26 | 1 | 10 | &msg2 | 4 | `Hello⏎Bye⏎` |
| After line 26 | process gone |  |  |  | exit status 10 |

**Why EAX changes after each write.** The kernel puts the **return value** into EAX. For `write`, that is the number of bytes actually written. That is why the second write reloads `mov eax, 4`. [Confirmed]

---

#### Step 4: the x86-64 source

Save as `~/asm/ch01/two64.asm`. The line layout is identical, so line numbers line up with the 32-bit file.

```nasm
; two64.asm - x86-64 Linux: print two strings, exit with total length
section .data
msg1    db "Hello", 10
len1    equ $ - msg1
msg2    db "Bye", 10
len2    equ $ - msg2
total   equ len1 + len2

section .text
global _start
_start:
    mov rax, 1          ; write
    mov rdi, 1          ; fd 1 = stdout
    mov rsi, msg1       ; address of the text
    mov rdx, len1       ; byte count
    syscall

    mov rax, 1
    mov rdi, 1
    mov rsi, msg2
    mov rdx, len2
    syscall

    mov rax, 60         ; exit
    mov rdi, total      ; status
    syscall
```

| Moment | RAX | RDI | RSI | RDX | RCX and R11 |
| --- | --- | --- | --- | --- | --- |
| Just before line 16 | 1 | 1 | &msg1 | 6 | not relied on |
| Just after line 16 | **6** | 1 | &msg1 | 6 | **overwritten by the CPU** |
| Just before line 22 | 1 | 1 | &msg2 | 4 | not relied on |
| Just after line 22 | **4** | 1 | &msg2 | 4 | overwritten |
| Just before line 26 | 60 | 10 | &msg2 | 4 | not relied on |
| After line 26 | process gone |  |  |  | exit status 10 |

The `syscall` instruction itself saves the return address in RCX and the flags in R11. That is why those two registers are listed as destroyed. [Confirmed]

#### Step 5: build, run, compare

```bash
cd ~/asm/ch01
nasm -f elf32 two32.asm -o two32.o && ld -m elf_i386 two32.o -o two32
nasm -f elf64 two64.asm -o two64.o && ld two64.o -o two64
./two32; echo $?
./two64; echo $?
```

You should see `Hello` and `Bye` on separate lines, then the status printed by `echo $?`. Your prediction says that status is 10. If any line of the output or the status differs, go back to the trace before touching the code.

Now compare registers, not just output. For the 32-bit program:

```gdb
set disassembly-flavor intel
starti
stepi 4
x/i $pc
info registers eax ebx ecx edx
x/6xb $ecx
stepi
info registers eax ebx ecx edx
```

- The first `info registers` should match the "just before line 16" row.
- The `x/6xb` shows the six bytes at the address in ECX. They should be the ASCII bytes of `Hello` and 0x0a.
- After the last `stepi` runs `int 0x80`, EAX should match the "just after" row.

For the 64-bit program, use the same shape, swapping in `rax rdi rsi rdx` and `$rsi`. After the final `stepi`, also inspect `rcx r11` and note that they changed. Do not predict their exact values; just record that they changed.

Two further cross-checks:

- `objdump -d -M intel two32` should show `cd 80` for `int 0x80`.
- `objdump -d -M intel two64` should show `0f 05` for `syscall`.

Also confirm that the immediate in `mov ecx, msg1` equals the `.data` address in `objdump -h two32`. `msg1` is the first item in `.data`, so the two numbers should match. [Inference]

#### The AT&T lens

The Intel lines translate by reversing operand order, adding `%` and `$`, and adding a size suffix: `l` for 32-bit registers, `q` for 64-bit ones. The `$` in front of a label means the same thing as the bare label in Intel: the address constant.

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov eax, 4` | `movl $4, %eax` |
| `mov ecx, msg1` | `movl $msg1, %ecx` |
| `int 0x80` | `int $0x80` |
| `mov rax, 1` | `movq $1, %rax` |
| `mov rsi, msg1` | `movq $msg1, %rsi` |
| `syscall` | `syscall` |

---

### Faded Example

> [!question] Faded Example: stdout and stderr  
> **Spec F.** Print `Go` and a newline to stdout (fd 1). Then print `Stop` and a newline to **stderr** (the error stream, file descriptor 2). Then exit with a status equal to the total number of bytes printed.
>
> Both programs use these data lines:
>
> 
>
```nasm
go      db "Go", 10
golen   equ $ - go
stop    db "Stop", 10
stoplen equ $ - stop
total   equ golen + stoplen
```
>
> **Part 1.** Fill the blanks in both planning tables.
>
| x86-32 | EAX | EBX | ECX | EDX |
| --- | --- | --- | --- | --- |
| write Go | 4 | ___ | ___ | ___ |
| write Stop | ___ | 2 | ___ | ___ |
| exit | ___ | ___ | none | none |
>
| x86-64 | RAX | RDI | RSI | RDX |
| --- | --- | --- | --- | --- |
| write Go | ___ | 1 | &go | ___ |
| write Stop | 1 | ___ | ___ | stoplen |
| exit | ___ | ___ | none | none |
>
> **Part 2.** Complete the x86-64 code:
>
> 
>
```nasm
section .text
global _start
_start:
    mov rax, ____      ; write
    mov rdi, ____      ; stdout
    mov rsi, ____
    mov rdx, ____
    syscall

    mov rax, ____      ; what must be true before this line?
    mov rdi, ____      ; stderr
    mov rsi, ____
    mov rdx, ____
    syscall

    mov rax, ____      ; exit
    mov rdi, ____
    syscall
```
>
> **Part 3.** Predict RAX right after each of the first two `syscall` lines, and the final exit status. Then say what you would see from `./f64 >/dev/null` and from `./f64 2>/dev/null`.
>
> > [!check]- Answer & Why  
> > **Completed x86-32 table:**
> >
> > | x86-32 | EAX | EBX | ECX | EDX |
> > | --- | --- | --- | --- | --- |
> > | write Go | 4 | 1 | &go | golen |
> > | write Stop | 4 | 2 | &stop | stoplen |
> > | exit | 1 | total | none | none |
> >
> > **Completed x86-64 table:**
> >
> > | x86-64 | RAX | RDI | RSI | RDX |
> > | --- | --- | --- | --- | --- |
> > | write Go | 1 | 1 | &go | golen |
> > | write Stop | 1 | 2 | &stop | stoplen |
> > | exit | 60 | total | none | none |
> >
> > **Completed x86-64 code:**
> >
> > 
> >
> > ```nasm
> > _start:
> >     mov rax, 1
> >     mov rdi, 1
> >     mov rsi, go
> >     mov rdx, golen
> >     syscall
> >
> >     mov rax, 1          ; RAX held the byte count (3), so reload the number
> >     mov rdi, 2
> >     mov rsi, stop
> >     mov rdx, stoplen
> >     syscall
> >
> >     mov rax, 60
> >     mov rdi, total
> >     syscall
> > ```
> >
> > **Predictions.** RAX is 3 after the first write (`Go` plus newline) and 5 after the second (`Stop` plus newline). The exit status is $3 + 5 = 8$.
> >
> > **Stream separation.** `./f64 >/dev/null` hides stdout, so only `Stop` appears. `./f64 2>/dev/null` hides stderr, so only `Go` appears. If both lines appear in the terminal, nothing is wrong: the terminal shows both streams.
> >
> > **Why the second `mov rax` is needed.** After the first `syscall`, RAX holds 3. Left alone, the second `syscall` would request syscall number 3, which is not `write`.
> >
> > **The x86-32 differences.** Only the numbers, the argument registers, and the entry instruction change. The data lines and the reload-the-number rule stay the same. [Confirmed]

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "If the output looks right, my register trace was right"

> [!question] Looks right, is it right?  
> A learner writes the x86-32 program like this, omitting `mov eax, 4` before the second write:
>
> 
>
```nasm
msg1    db "Hi!", 10
len1    equ $ - msg1
...
    mov eax, 4
    mov ebx, 1
    mov ecx, msg1
    mov edx, len1
    int 0x80
    mov ecx, msg2      ; EAX not reloaded
    mov edx, len2
    int 0x80
```
>
> The output is correct. Is the program correct? What single edit to `msg1` exposes the bug?
>
> > [!check]- Answer & Why  
> > It is not correct. `"Hi!", 10` is 4 bytes, so after the first `int 0x80` EAX holds the return value 4, which happens to equal the number for `write`. The program works by coincidence.  
> > Change `"Hi!"` to `"Hello"` and the length becomes 6. The second `int 0x80` then runs with EAX = 6, which is `close` on x86-32, not `write`. [Unverified: confirm the number against a syscall table before relying on it.]  
> > The same trap exists on x86-64 when the first string is exactly 1 byte, since RAX becomes 1. This is why the loop checks registers with GDB and not only output.

#### Misconception 2: "Porting x86-32 to x86-64 only means renaming e-registers to r-registers"

The entry prediction already refuted this. Here is the full divergence table:

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Enter the kernel | `int 0x80` | `syscall` |
| `write` number | 4 | 1 |
| `exit` number | 1 | 60 |
| Argument registers | EBX, ECX, EDX | RDI, RSI, RDX |
| Return value | EAX | RAX |
| Also destroyed | nothing else in this lab | RCX, R11 |
| `nasm` format | `-f elf32` | `-f elf64` |
| `ld` flags | `-m elf_i386` | none |
| AT&T suffix | `l` | `q` |

A related hazard: a 64-bit program that still executes `int 0x80` may be accepted on kernels with 32-bit compatibility enabled. It then uses the 32-bit numbers and 32-bit arguments, so it appears to work for low addresses by accident. That is not a port. [Inference: depends on kernel configuration.]

**Windows contrast.** Windows has no stable public syscall numbers. A Windows program calls DLL functions (for example `WriteFile`) and never issues a raw syscall. Windows x64 function calls use RCX, RDX, R8, and R9 for the first integer arguments, which is a different convention from the Linux syscall registers in this unit.

#### Failure-mode checklist

| Symptom or trap | Cause | Fix | Label |
| --- | --- | --- | --- |
| Second write fails or does the wrong thing | RAX/EAX still holds the previous return value | Reload the number before every syscall | [Confirmed] |
| Text is cut short, or extra bytes print | A hand-typed length no longer matches the string | Use `len equ $ - label` right after the string | [Confirmed] |
| Length is too big | Another `db` sits between the string and its `equ` | Put `equ` immediately after the string it measures | [Confirmed] |
| Exit status looks wrong for big totals | Only the low 8 bits survive: $300 \bmod 256 = 44$ | Keep demo totals under 256 | [Confirmed] |
| Program crashes after printing | No exit syscall, so execution runs off the end of the code | Always finish with exit | [Confirmed] |
| Linker complains about architecture mismatch | `elf32` object linked without `-m elf_i386` | Match `nasm -f` with the `ld` flags | [Inference] |

A final scope note: these programs never touch the stack. That is why none of the stack-related 32-vs-64 differences, such as 16-byte alignment or the red zone, matter yet.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: Unassisted production  
> No reference material. Close the tables above.
>
> **Spec X.** Print `Ping` and a newline to stdout. Then print `Pong!` and a newline to **stderr**. Then exit with a status equal to the length of the stderr line plus 20.
>
> Do all of these, in order:
>
> 1. Write the planning table for both architectures.
> 2. Hand-trace RAX/EAX after each write and the final exit status.
> 3. Write both complete programs.
> 4. Build and run both, and use `echo $?` and stream redirection to confirm your predictions.
> 5. Step each in GDB and compare registers to your trace.
>
> > [!check]- Answer & Why  
> > **Planning facts.** `Ping⏎` is 5 bytes and `Pong!⏎` is 6 bytes. The status is $6 + 20 = 26$. After the first write RAX/EAX is 5, and after the second it is 6.
> >
> > | x86-32 | EAX | EBX | ECX | EDX |
> > | --- | --- | --- | --- | --- |
> > | write Ping | 4 | 1 | &ping | pinglen |
> > | write Pong | 4 | 2 | &pong | ponglen |
> > | exit | 1 | status | none | none |
> >
> > | x86-64 | RAX | RDI | RSI | RDX |
> > | --- | --- | --- | --- | --- |
> > | write Ping | 1 | 1 | &ping | pinglen |
> > | write Pong | 1 | 2 | &pong | ponglen |
> > | exit | 60 | status | none | none |
> >
> > 
> >
> > ```nasm
> > ; x86-32
> > section .data
> > ping    db "Ping", 10
> > pinglen equ $ - ping
> > pong    db "Pong!", 10
> > ponglen equ $ - pong
> > status  equ ponglen + 20
> >
> > section .text
> > global _start
> > _start:
> >     mov eax, 4
> >     mov ebx, 1
> >     mov ecx, ping
> >     mov edx, pinglen
> >     int 0x80
> >     mov eax, 4
> >     mov ebx, 2
> >     mov ecx, pong
> >     mov edx, ponglen
> >     int 0x80
> >     mov eax, 1
> >     mov ebx, status
> >     int 0x80
> > ```
> >
> > 
> >
> > ```nasm
> > ; x86-64 (same data section)
> > section .text
> > global _start
> > _start:
> >     mov rax, 1
> >     mov rdi, 1
> >     mov rsi, ping
> >     mov rdx, pinglen
> >     syscall
> >     mov rax, 1
> >     mov rdi, 2
> >     mov rsi, pong
> >     mov rdx, ponglen
> >     syscall
> >     mov rax, 60
> >     mov rdi, status
> >     syscall
> > ```
> >
> > **Checks.** `./p; echo $?` should end with 26. `./p 2>/dev/null` should show only `Ping`. `./p >/dev/null` should show only `Pong!`.
> >
> > **Why each part is there.** The two `mov` lines that reload the number are not optional. The status line is assembler arithmetic, so no CPU arithmetic instruction is needed.

> [!question] Part B: Novel case, trace an unseen routine  
> Trace this x86-32 fragment by hand (the data lines are above it). Predict stdout and the exit status. Then state what changes if `"Hi!"` becomes `"Hello"`. For this question only, you may use this given fact: x86-32 syscall number 6 is `close`, taking a descriptor in EBX.
>
> 
>
```nasm
section .data
a    db "Hi!", 10
alen equ $ - a
b    db "Ok", 10
blen equ $ - b

section .text
global _start
_start:
    mov eax, 4
    mov ebx, 1
    mov ecx, a
    mov edx, alen
    int 0x80
    mov ecx, b
    mov edx, blen
    int 0x80
    mov eax, 1
    mov ebx, alen
    int 0x80
```
>
> > [!check]- Answer & Why  
> > **As written.** `alen` is 4, so after the first `int 0x80` EAX is 4, EBX is still 1, and the second write works. Stdout is `Hi!⏎Ok⏎` and the exit status is 4.
> >
> > **With `"Hello"`.** `alen` becomes 6, so EAX is 6 when the second `int 0x80` runs. That is `close(1)`, which closes stdout. Only `Hello⏎` appears, and the exit status is 6. Output seems right on the first line, but the second write silently never happens.
> >
> > **Why.** The correct program needs `mov eax, 4` before the second `int 0x80`. The first version only worked because the byte count equalled the syscall number. [Inference: verify the `close` behavior with `stepi` and `info registers eax` in GDB.]

---

### Retention Anchors

**Decision triggers**

| If the spec says... | Do this |
| --- | --- |
| "print X" | One `write` row in the table: number, fd, `&X`, length |
| "then exit with status N" | An exit row: number, N in the first-argument register |
| "write to stderr" | Use fd 2 in EBX/RDI |
| "port to the other architecture" | Redo the table. Do not rename. |
| "output looks right" | Still compare registers in GDB |

**Invariants**

- The kernel reads the number and the arguments at the instant of the trap.
- After any syscall, EAX/RAX holds the return value, so reload the number.
- On x86-64, RCX and R11 are also destroyed by the call.
- 1 is `exit` on x86-32 and `write` on x86-64.
- `len equ $ - label` must sit immediately after its string.
- Exit status is only the low 8 bits.
- A matching mental model means matching registers at every step, not just matching output.

**Common error traps**

- Forgetting to reload the number after a write, which works by coincidence when the byte count equals the syscall number.
- Typing a length by hand.
- Mixing numbers or argument registers between architectures.
- Forgetting `-m elf_i386` for 32-bit linking.
- Trusting output instead of the trace.

**Spiral links**

- **ch01.it03:** operand order and the AT&T lens. You used both in the translation table above.
- **ch01.it05:** the assemble-link-run loop. You ran it twice here, once per architecture.

**Next:** ch02.it01. Today's programs only ever loaded addresses and never read the bytes at them. The next unit looks at defining data more richly and at memory operands.
