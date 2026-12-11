## ADD and SUB: Results and the Four Core Flags

### Advance Organizer

**Goal.** For any `ADD` or `SUB` at 8, 16, 32 or 64 bits, predict the result and four yes/no facts about it by hand, then confirm them in GDB.

**What you already have** (one-line refreshers):

- **Carry versus overflow, by hand:** carry/borrow asks whether the *unsigned* answer fit, and overflow asks whether the *signed* (two's-complement) answer fit.
- **The debug loop:** you predict, step one instruction in GDB, and compare, while `objdump` shows what was really assembled.
- **Memory operands:** `[address]` means the bytes at that address, the size must be known, and one instruction takes at most one memory operand.

**When this procedure applies.** Use it every time an `ADD` or `SUB` runs, such as when you total a count, move an offset, or check how much room is left in a buffer.

**New term: flag.** A flag is a single bit the CPU uses to record a yes/no fact about an operation. The flags live together in one register, called **EFLAGS** in x86-32 and **RFLAGS** in x86-64.

### Entry Prediction

> [!question] What are CF, ZF, SF and OF at the end?
>
> 
>
```nasm
mov al, 0x7F
add al, 1
mov ebx, 0
```
>
> CF is the carry flag, ZF the zero flag, SF the sign flag and OF the overflow flag. Write down four bits before opening the answer. The last instruction produces a zero. Does that matter?

> [!check]- Answer & Why  
> **AL = 0x80, CF=0, ZF=0, SF=1, OF=1.**
>
> - `0x7F + 1 = 0x80` fits in unsigned 8 bits (128), so CF=0.
> - As signed values, 127 + 1 should be 128, which does not fit in −128..127, so OF=1.
> - The top bit of `0x80` is 1, so SF=1.
> - `mov ebx, 0` **does not touch any flag**. ZF still describes the `add`, whose result was not zero.

### Conceptual Why + Worked Example

#### Start concrete: one byte, bit by bit

Let `AL = 0xF0` and run `add al, 0x20`.

```text
bit:               7 6 5 4   3 2 1 0
carries:       1   1 1 0 0   0 0 0 0
AL = 0xF0          1 1 1 1   0 0 0 0
     0x20        + 0 0 1 0   0 0 0 0
                   -----------------
result             0 0 0 1   0 0 0 0   = 0x10
```

The leftmost `1` fell out of bit 7, the **most significant bit (MSB)**. AL cannot hold it, so the CPU records it in CF.

One bit pattern has two readings:

| Reading | Calculation | Did it fit? | Flag |
| --- | --- | --- | --- |
| Unsigned | 240 + 32 = 272 | No, the maximum is 255 | CF=1 |
| Signed | −16 + 32 = 16 | Yes | OF=0 |

The CPU does not know which reading you meant. It does one addition and records **both** verdicts.

#### The rules

`add dst, src` stores `dst + src` in `dst`. `sub dst, src` stores `dst − src` in `dst`. Both keep only the operand's width, and both set all four flags.

| Flag | Question it answers | `ADD` | `SUB` |
| --- | --- | --- | --- |
| **CF** | Did the unsigned answer leave the range? | 1 if there is a carry out of the MSB | 1 if a borrow is needed (`dst < src`, unsigned) |
| **ZF** | Are all result bits 0? | 1 if yes | 1 if yes |
| **SF** | What is the result's MSB? | copy of MSB | copy of MSB |
| **OF** | Did the signed answer leave the range? | 1 if `dst` and `src` have the **same** sign and the result's sign differs | 1 if `dst` and `src` have **different** signs and the result's sign differs from `dst` |

Here `dst` in the OF and CF rules means its value **before** the instruction.

```mermaid
flowchart TD
    A["Original dst and src"] --> B["ADD or SUB at n bits"]
    B --> R["n-bit result stored in dst"]
    A --> C["CF: unsigned carry or borrow?"]
    R --> Z["ZF: all result bits zero?"]
    R --> S["SF: copy of result top bit"]
    A --> O["OF: compare operand signs with result sign"]
    R --> O
```

**Hex shortcut for wide values:** if the top hex digit is `8` through `F`, the MSB is 1 (negative in the signed reading).

#### Where the flags sit

**EFLAGS low bits (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 100" role="img" aria-label="EFLAGS bits 11 down to 0, with OF at bit 11, SF at bit 7, ZF at bit 6, CF at bit 0 (svg_diagram)">  
 <rect x="0" y="0" width="640" height="100" fill="`#ffffff`" />  
 <g font-family="monospace" font-size="14" text-anchor="middle" fill="`#222222`">  
 <text x="45" y="25">11</text><text x="95" y="25">10</text><text x="145" y="25">9</text><text x="195" y="25">8</text><text x="245" y="25">7</text><text x="295" y="25">6</text><text x="345" y="25">5</text><text x="395" y="25">4</text><text x="445" y="25">3</text><text x="495" y="25">2</text><text x="545" y="25">1</text><text x="595" y="25">0</text>  
 <g stroke="`#555555`">  
 <g fill="`#ffd54f`"><rect x="20" y="35" width="50" height="40" /><rect x="220" y="35" width="50" height="40" /><rect x="270" y="35" width="50" height="40" /><rect x="570" y="35" width="50" height="40" /></g>  
 <g fill="`#e6e6e6`"><rect x="70" y="35" width="50" height="40" /><rect x="120" y="35" width="50" height="40" /><rect x="170" y="35" width="50" height="40" /><rect x="320" y="35" width="50" height="40" /><rect x="370" y="35" width="50" height="40" /><rect x="420" y="35" width="50" height="40" /><rect x="470" y="35" width="50" height="40" /><rect x="520" y="35" width="50" height="40" /></g>  
 </g>  
 <text x="45" y="60">OF</text><text x="95" y="60">DF</text><text x="145" y="60">IF</text><text x="195" y="60">TF</text><text x="245" y="60">SF</text><text x="295" y="60">ZF</text><text x="345" y="60">0</text><text x="395" y="60">AF</text><text x="445" y="60">0</text><text x="495" y="60">PF</text><text x="545" y="60">1</text><text x="595" y="60">CF</text>  
 </g>  
</svg>

Your four masks are CF = `0x001`, ZF = `0x040`, SF = `0x080` and OF = `0x800`. RFLAGS uses the same positions.

GDB shows flags two ways:

- `p $eflags` lists the **names of the flags that are 1**, in brackets. A missing name means 0.
- `p/x $eflags` shows the raw number. For example, `0xa82` = `0x800` (OF) + `0x200` (IF) + `0x080` (SF) + `0x002` (a fixed 1 bit).

You may also see PF, AF and IF. Ignore them in this unit.

#### Complete worked example (x86-64)

Save as `addsub64.asm`:

```nasm
global _start
section .text
_start:
    mov  eax, 0x000012F0    ; 1  set up
    add  al, 0x20           ; 2  8-bit carry
    mov  ebx, 0             ; 3  a zero, but no flag change
    add  al, 0x70           ; 4  signed overflow
    lea  ecx, [rbx+8]       ; 5  arithmetic, but no flag change
    sub  al, 0x90           ; 6  borrow
    sub  al, 0xF0           ; 7  zero result
    mov  eax, 0xFFFFFFFF    ; 8
    add  eax, 1             ; 9  judged at 32 bits
    mov  eax, 0xFFFFFFFF    ; 10
    add  rax, 1             ; 11 judged at 64 bits
    mov  eax, 60            ; exit(0)
    mov  edi, 0
    syscall
```

Predicted state **after** each line:

| # | Working | RAX | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | load | `0x00000000000012F0` | 0 | 0 | 0 | 0 |
| 2 | F0+20 = **1**10 | `0x0000000000001210` | 1 | 0 | 0 | 0 |
| 3 | no flag update | `0x0000000000001210` | 1 | **0** | 0 | 0 |
| 4 | 10+70 = 80 | `0x0000000000001280` | 0 | 0 | 1 | 1 |
| 5 | no flag update | `0x0000000000001280` | 0 | 0 | 1 | 1 |
| 6 | 80−90, borrow | `0x00000000000012F0` | 1 | 0 | 1 | 0 |
| 7 | F0−F0 = 00 | `0x0000000000001200` | 0 | 1 | 0 | 0 |
| 8 | load | `0x00000000FFFFFFFF` | 0 | 1 | 0 | 0 |
| 9 | 32-bit wrap | `0x0000000000000000` | 1 | 1 | 0 | 0 |
| 10 | load | `0x00000000FFFFFFFF` | 1 | 1 | 0 | 0 |
| 11 | fits in 64 bits | `0x0000000100000000` | 0 | 0 | 0 | 0 |

Row 1 assumes the usual starting state, with all four flags clear.

#### Why each key row happens

- **Row 2:** the carry out of AL goes to CF. It does **not** ripple into AH, which stays `0x12`.
- **Row 4:** two non-negative bytes (16 and 112) gave a result with MSB 1, so OF=1.
- **Row 6:** unsigned 128 − 144 is below zero, so CF=1 and the result wraps to `0xF0`. Signed, it is −128 − (−112) = −16, which fits, so OF=0.
- **Rows 9 and 11:** the starting bits are identical. The operand width decides where the carry is judged.

#### Refute two traps with this trace

**Trap 1: "`mov eax, 0` sets ZF."** It does not. `MOV` copies and `LEA` computes an address formula. Neither updates flags. Rows 3, 5, 8 and 10 keep the previous verdicts.

**Trap 2: "SF=1 means the answer is negative."** SF is only a copy of the top bit. After row 4, AL = `0x80`. If your program treats that byte as unsigned, it is **128**. SF=1 is still set, but it carries no "negative" meaning for your data.

#### Run it and compare

```bash
nasm -f elf64 addsub64.asm -o addsub64.o
ld addsub64.o -o addsub64
objdump -d -M intel addsub64
gdb -q ./addsub64
```

Inside GDB:

```text
set disassembly-flavor intel
starti
x/i $pc
stepi
p/x $rax
p $eflags
p/x $eflags
```

`x/i $pc` shows the instruction **about to** run. Repeat the last five commands for each row, writing your prediction before each `stepi`.

#### x86-32 versus x86-64

| Point | x86-32 | x86-64 |
| --- | --- | --- |
| Widest register operand here | 32 bits (`eax`) | 64 bits (`rax`) |
| After `add eax, ...` | no upper half exists | bits 63:32 of RAX become 0 |
| Flags after `add eax, ...` | judged at 32 bits | judged at 32 bits |
| After `add al, ...` | rest of EAX preserved | rest of RAX preserved |

The processor defines these flag rules, so they are the same on Windows x64. The operating-system interface is what differs, including the `syscall` exit sequence used here.

#### AT&T (GAS) reading lens

AT&T puts the **source first** and the destination last.

| Intel | AT&T | Meaning |
| --- | --- | --- |
| `add al, 0x20` | `addb $0x20, %al` | al = al + 0x20 |
| `sub eax, ebx` | `subl %ebx, %eax` | eax = eax − ebx |
| `add rax, 1` | `addq $1, %rax` | rax = rax + 1 |

Read `subl %ebx, %eax` as "subtract EBX **from** EAX". Reversing it changes both the result and CF.

### Faded Example

This one is x86-32. Save it as `faded32.asm`:

```nasm
global _start
section .text
_start:
    mov  eax, 0x7FFFFFF0
    mov  ebx, 0x20
    add  eax, ebx        ; A
    sub  eax, 0x11       ; B
    mov  ecx, 0          ; C
    sub  ebx, 0x21       ; D
    mov  eax, 1          ; exit(0)
    mov  ebx, 0
    int  0x80
```

> [!question] Fill in the blanks
>
| Step | Result | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- |
| A (worked) | EAX = `0x80000010` | 0 | 0 | 1 | 1 |
| B (partly worked) | EAX = `0x7FFFFFFF` | ? | ? | ? | ? |
| C | ECX = ? | ? | ? | ? | ? |
| D | EBX = ? | ? | ? | ? | ? |
>
> Step A: both inputs have MSB 0 and the result has MSB 1, so OF=1. Nothing left bit 31, so CF=0.

> [!check]- Answer & Why
>
| Step | Result | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- |
| B | EAX = `0x7FFFFFFF` | 0 | 0 | 0 | 1 |
| C | ECX = `0x00000000` | 0 | 0 | 0 | 1 |
| D | EBX = `0xFFFFFFFF` | 1 | 0 | 1 | 0 |
>
> - **B:** `dst` is negative, `src` is positive and the result is positive. The signs differ and the result left `dst`'s sign, so OF=1. Unsigned, `dst` is the larger value, so there is no borrow.
> - **C:** `MOV` changes no flags, even when it writes zero.
> - **D:** `0x20 < 0x21`, so a borrow occurs. Signed, 32 − 33 = −1 fits, so OF=0.

Verify it with the 32-bit pipeline, using `p/x $eax`, `p/x $ebx` and `p $eflags` in GDB:

```bash
nasm -f elf32 faded32.asm -o faded32.o
ld -m elf_i386 faded32.o -o faded32
gdb -q ./faded32
```

### Boundary Conditions & Failure Modes

#### CF and OF are independent

All four combinations occur with 8-bit `ADD`:

| Operation | Result | CF | OF | ZF | SF |
| --- | --- | --- | --- | --- | --- |
| `0x01 + 0x01` | `0x02` | 0 | 0 | 0 | 0 |
| `0xFF + 0x01` | `0x00` | 1 | 0 | 1 | 0 |
| `0x7F + 0x01` | `0x80` | 0 | 1 | 0 | 1 |
| `0x80 + 0x80` | `0x00` | 1 | 1 | 1 | 0 |

#### Where hand methods break

- **SUB as "invert, add 1, then add":** this gives the right result bits, but for a nonzero `src` its carry-out is the **opposite** of x86's CF. For `SUB`, ask directly whether `dst < src` unsigned.
- **SUB as "flip the sign of src, then use the ADD test":** this fails for the most negative value, because negating `0x80` in 8 bits gives `0x80` again. For `0x00 − 0x80`, the result is `0x80` with CF=1, SF=1, OF=1. Use the `SUB` rule in the table.
- **Judging at the wrong width:** `add al, ...` is judged at bit 7, even if EAX has plenty of room.
- **Reading stale flags:** the next `ADD` or `SUB` replaces all four. Record them before stepping further.
- **Memory destinations:** `add byte [rel total], al` updates memory in x86-64 and sets flags by the same 8-bit rules. In x86-32, write `add byte [total], al`.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted trace

> [!question] Give RAX and CF, ZF, SF, OF after A, B and C (x86-64)
>
> 
>
```nasm
mov  rax, 0x7FFFFFFFFFFFFFFF
mov  ebx, 1
add  rax, rbx     ; A
sub  eax, 1       ; B
add  rax, rax     ; C
```

> [!check]- Answer & Why
>
| Step | RAX | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- |
| A | `0x8000000000000000` | 0 | 0 | 1 | 1 |
| B | `0x00000000FFFFFFFF` | 1 | 0 | 1 | 0 |
| C | `0x00000001FFFFFFFE` | 0 | 0 | 0 | 0 |
>
> - **A:** two non-negative values produced MSB 1, so there is signed overflow. There is no carry out of bit 63.
> - **B:** the operation sees only EAX, which is `0x00000000`. So 0 − 1 borrows. Writing EAX then **clears the upper half** of RAX, removing the `0x80000000` that was there.
> - **C:** at 64 bits, `0xFFFFFFFF + 0xFFFFFFFF` fits easily. Bit 31 carrying into bit 32 is not CF.

#### Transfer: a size check in a local lab

> [!question] Author, run and interpret  
> A synthetic lab program has a buffer with `0x10` bytes of room. A request asks for `0x80000020` bytes. Both are **unsigned**.
>
> 1. Write a complete x86-64 NASM program, `room.asm`, that computes `room − request` in EAX and exits with the low byte of the result as its status.
> 2. Predict the result, all four flags and `echo $?`.
> 3. Which flag shows that the request did not fit?
> 4. On paper, repeat with room `0xF0000000` and request `0x10`. Would SF have been a safe test in either case?

> [!check]- Answer & Why
>
> 
>
```nasm
global _start
section .text
_start:
    mov  eax, 0x10
    sub  eax, 0x80000020
    mov  edi, eax        ; status; flags unchanged
    mov  eax, 60         ; flags unchanged
    syscall
```
>
> 
>
```bash
nasm -f elf64 room.asm -o room.o
ld room.o -o room
./room
echo $?
gdb -q ./room
```
>
> **First case:** EAX = `0x7FFFFFF0`, CF=1, ZF=0, SF=0, OF=0. The status is `0xF0` = 240.
>
> **Second case:** `0xF0000000 − 0x10 = 0xEFFFFFF0`, CF=0, ZF=0, SF=1, OF=0.
>
> **CF is the correct test** because the quantities are unsigned, and CF=1 means `request > room`.
>
> SF is wrong both times. It is 0 for the request that is far too large and 1 for the request that fits. Using the wrong flag in a size check can let an oversized request through.

### Retention Anchors

**Decision triggers**

- Unsigned data (sizes, counts, addresses): ask about **CF**.
- Signed data: ask about **OF**, and read the sign from SF only when OF=0. When OF=1, the true sign is the opposite of SF.
- "Is the result exactly zero at this width?": ask about **ZF**.

**Invariants**

- `ADD` and `SUB` write the destination and set CF, ZF, SF and OF.
- `MOV` and `LEA` leave those flags alone.
- Flags are judged at the operand's width.

**Four-step hand routine**

1. Note the width and the original `dst` and `src`.
2. Compute the result and trim it to that width.
3. Read ZF and SF from the result.
4. Get CF from carry or borrow, and OF from the signs.

**Error traps**

- "A zero was moved, so ZF=1."
- "SF=1, so my unsigned value is negative."
- "CF and OF mean the same thing."
- "`sub eax, ...` keeps the top half of RAX."
