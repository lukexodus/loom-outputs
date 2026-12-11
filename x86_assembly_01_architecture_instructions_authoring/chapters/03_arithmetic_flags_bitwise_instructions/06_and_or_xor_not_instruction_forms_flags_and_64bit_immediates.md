## AND, OR, XOR, NOT: Instruction Forms, Flags, and 64-bit Immediates

### Advance Organizer

**Goal.** By the end of this unit you can write the single instruction that isolates, sets, clears, or toggles a bit field in an 8-, 16-, 32-, or 64-bit operand. You can also predict every flag it leaves behind, and you can spot when a 64-bit mask silently turns into a different number.

**Three refreshers you will lean on:**

- **ch00.it05 (Bitwise Operators, Masks, Shifts):** AND with a 0 bit forces that bit to 0, OR with a 1 bit forces it to 1, XOR with a 1 bit flips it, and a *mask* is a constant whose 1-bits mark the positions you care about.
- **ch03.it02 (INC/DEC/NEG/CMP/TEST):** TEST is an AND that sets flags and throws the result away, and not every instruction updates every flag.
- **ch02.it06 (Partial-Register Writes):** in x86-64, writing a 32-bit register (EAX) zeroes bits 63:32 of RAX. Writing an 8- or 16-bit register (AL, AX) merges into the old value.

**When this procedure applies.** Use it whenever code manipulates *fields inside a word*: permission bits, status/flag bytes, alignment (rounding an address down), packed values, or zeroing a register. In reverse engineering you will see `and`, `or`, `xor`, `test` with constants in almost every function, so reading them precisely is a core skill.

**New terms in this unit:**

| Term | Plain meaning |
| --- | --- |
| *Immediate* (imm) | A constant written inside the instruction bytes themselves, e.g. the `0x0F` in `and eax, 0x0F` |
| *imm8 / imm32 / imm64* | An immediate stored in 1, 4, or 8 bytes of machine code |
| *Sign-extend an immediate* | Widen the stored constant by copying its top bit into every new upper bit (same rule you learned for MOVSX) |
| *PF (parity flag)* | 1 if the **low 8 bits** of the result contain an even number of 1-bits, else 0 |
| *Mask idiom* | A standard one-instruction pattern: `and` = clear/isolate, `or` = set, `xor` = toggle, `test` = check |

---

> [!question] Entry Prediction  
> x86-64. Before the instruction: `RAX = 0x1122334455667788` and `CF = 1`. The programmer wants to "keep only the low 32 bits" and writes:
>
> 
>
```nasm
and rax, 0xFFFFFFFF
```
>
> Predict (a) RAX afterward and (b) CF afterward. Commit to an answer before opening.

> [!check]- Answer & Why  
> **(a) RAX is unchanged: `0x1122334455667788`.** No `and` form takes a 64-bit constant. The constant is stored as an imm32 (`FF FF FF FF`), and the CPU *sign-extends* it to 64 bits. Its top bit is 1, so the mask becomes `0xFFFFFFFFFFFFFFFF`, and AND with all ones changes nothing.  
> **(b) CF = 0.** AND, OR, and XOR *always* clear CF and OF, whatever value they had before. Even an AND that leaves the register unchanged still rewrites the flags.  
> If you predicted "upper half cleared" or "CF still 1", you hold exactly the two misconceptions this unit corrects.

---

### Conceptual Why + Worked Example

#### Rule 1 — The flag contract (concrete first)

A bitwise operation works on each bit column independently. No column receives anything from its neighbour, so **nothing is ever carried and nothing can overflow.** The CPU therefore reports CF and OF with a fixed answer: zero.

| Instruction | CF | OF | ZF | SF | PF | AF | Writes result? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `and d, s` | **0** | **0** | result = 0 | result MSB | low byte even parity | undefined | yes |
| `or d, s` | **0** | **0** | result = 0 | result MSB | low byte even parity | undefined | yes |
| `xor d, s` | **0** | **0** | result = 0 | result MSB | low byte even parity | undefined | yes |
| `test d, s` | **0** | **0** | (d AND s) = 0 | MSB of (d AND s) | parity of (d AND s) | undefined | **no** |
| `not d` | — | — | — | — | — | — | yes |

"—" means the flag is **unchanged**. NOT is the odd one out: it inverts every bit and touches no flags at all. "MSB" means the top bit *of the operand width*: bit 7 for a byte, bit 31 for a dword, bit 63 for a qword. It is not the top bit of your mask. "Undefined" (AF) means the CPU may leave any value there, so never read it.

**Misconception refuted: "AND/OR/XOR leave CF and OF alone."** They *write* CF=0 and OF=0 every time. This matters most in a carry chain (ch03.it04). An `xor` placed between `add` and `adc` destroys the carry. `mov`, `lea`, and `not` do not.

#### Worked Example (x86-64): trace every bit and flag

```nasm
; logic64.asm — AND/OR/XOR/NOT on RAX, x86-64 Linux ELF
section .text
global _start
_start:
    mov  rax, 0x80000000000000F5 ; full 64-bit constant: only MOV r64, imm64 can carry it
    stc                          ; CF = 1 so we can watch AND erase it
    and  rax, 0x0F               ; ISOLATE low nibble: imm 0x0F -> 0x000000000000000F
    or   rax, 0x40               ; SET bit 6
    xor  rax, 0x01               ; TOGGLE bit 0
    not  rax                     ; INVERT all 64 bits; flags untouched
    and  rax, -16                ; CLEAR low 4 bits (round down to a multiple of 16)
    mov  edi, eax                ; exit status = low byte of result
    xor  eax, eax                ; ZERO idiom (also clears RAX bits 63:32)
    mov  eax, 60                 ; exit
    syscall
```

**Hand trace.** Do this first, on paper, before running anything:

| # | Instruction | RAX after | CF | ZF | SF | OF | PF | Causal rationale |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `mov rax, 0x8000…00F5` | `0x80000000000000F5` | ? | ? | ? | ? | ? | MOV changes no flags; they hold whatever the loader left |
| 2 | `stc` | same | 1 | ? | ? | ? | ? | STC sets CF only |
| 3 | `and rax, 0x0F` | `0x0000000000000005` | **0** | 0 | 0 | **0** | 1 | `F5 & 0F = 05`; the mask's zero upper bits wipe bit 63; `0x05 = 0000_0101` has two 1s (even), so PF=1 |
| 4 | `or rax, 0x40` | `0x0000000000000045` | 0 | 0 | 0 | 0 | 0 | bit 6 forced on; `0100_0101` has three 1s (odd), so PF=0 |
| 5 | `xor rax, 0x01` | `0x0000000000000044` | 0 | 0 | 0 | 0 | 1 | bit 0 flipped 1→0; `0100_0100` has two 1s, so PF=1 |
| 6 | `not rax` | `0xFFFFFFFFFFFFFFBB` | 0 | 0 | **0** | 0 | 1 | every bit inverted, **flags copied unchanged from row 5**: SF is still 0 although bit 63 is now 1 |
| 7 | `and rax, -16` | `0xFFFFFFFFFFFFFFB0` | 0 | 0 | 1 | 0 | 0 | -16 sign-extends to `0xFFFF…FFF0`; low nibble cleared; bit 63 = 1 so SF=1; `1011_0000` has three 1s, so PF=0 |
| 8 | `mov edi, eax` | same | 0 | 0 | 1 | 0 | 0 | RDI = `0x00000000FFFFFFB0` (32-bit write zero-extends) |
| 9 | `xor eax, eax` | `0x0000000000000000` | 0 | 1 | 0 | 0 | 1 | x XOR x = 0 for every bit; the 32-bit write also zeroes bits 63:32 |

Predicted exit status: the low byte of RDI is `0xB0` = **176**.

Row 6 is the trap worth remembering. After NOT, the flags describe the *previous* result. If you need flags that describe the inverted value, follow NOT with `test rax, rax`.

#### Run it and compare

```bash
nasm -f elf64 logic64.asm -o logic64.o && ld logic64.o -o logic64
./logic64; echo $?
objdump -d -M intel logic64
```

Predict-run-compare in GDB:

```text
gdb -q ./logic64
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/12i $pc
(gdb) stepi
(gdb) p/x $rax
(gdb) p $eflags
```

Repeat `stepi`, `p/x $rax`, and `p $eflags` after each instruction. `p $eflags` lists the names of the flags that are currently set (e.g. `CF`, `ZF`, `PF`). Check each list against your table. Across the `not` step the list must not change at all.

#### Rule 2 — Mask idioms as instructions

| Goal | Instruction | Mask meaning | Example (bit 5 of AL) |
| --- | --- | --- | --- |
| **Test** bit(s) | `test x, M` | 1s mark bits to check; ZF=1 ⇔ all checked bits are 0 | `test al, 0x20` |
| **Isolate** field | `and x, M` | 1s mark bits to **keep** | `and al, 0x20` → AL is 0 or 0x20 |
| **Clear** bit(s) | `and x, ~M` | 0s mark bits to clear | `and al, ~0x20` (= `0xDF`) |
| **Set** bit(s) | `or x, M` | 1s mark bits to force on | `or al, 0x20` |
| **Toggle** bit(s) | `xor x, M` | 1s mark bits to flip | `xor al, 0x20` |
| **Zero** register | `xor r32, r32` | x XOR x = 0 | `xor eax, eax` |

In NASM, `~M` and `1<<k` are **assembler-time arithmetic**. NASM computes the constant before any machine code exists, so no shift instruction is involved. `~0x20` is the number -33, whose byte image is `0xDF`.

**Why `xor eax, eax` is the zeroing idiom:** its encoding (`31 C0`, two bytes) is shorter than `mov eax, 0` (`B8 00 00 00 00`, five bytes). On x86-64 it also zeroes all of RAX, because it is a 32-bit write. Its cost: it **writes flags** (ZF=1, PF=1, CF=OF=SF=0). Inside a carry chain, or anywhere flags must survive, use `mov eax, 0` instead.

Width matters for what survives. `and al, 0x0F` changes only bits 7:0 of RAX (8-bit write merges). `and eax, 0x0F` clears bits 63:4 (32-bit write zero-extends). `and rax, 0x0F` also clears bits 63:4, this time through the mask.

#### Rule 3 — Immediates in x86-64: imm32, sign-extended

The ALU instructions (`and`, `or`, `xor`, `test`, and also `add`, `sub`, `cmp`) have no 8-byte immediate field. Their constant is stored as an **imm8 or imm32** and then **sign-extended** to the operand width:

| Encoded imm32 | Becomes as 64-bit mask | Did you mean that? |
| --- | --- | --- |
| `0x0000000F` | `0x000000000000000F` | yes |
| `0xFFFFFFF0` (= -16) | `0xFFFFFFFFFFFFFFF0` | yes, round-down mask |
| `0xFFFFFE3F` (= ~0x1C0) | `0xFFFFFFFFFFFFFE3F` | yes, clear bits 8:6 |
| `0xFFFFFFFF` | `0xFFFFFFFFFFFFFFFF` | **no**, if you wanted "low 32 bits" |
| `0x80000000` | `0xFFFFFFFF80000000` | **no**, if you wanted "bit 31 only" |

**The exact test:** a 64-bit constant K fits an imm32 if and only if bits 63:31 of K are all equal (all 0s or all 1s). Equivalently, K lies in $[-2^{31},\ 2^{31}-1]$ as a signed number.

**Only `mov r64, imm64`** carries a full 8-byte constant: `48 B8+r` followed by 8 bytes, which AT&T spells `movabs`. For any other 64-bit mask, load it into a scratch register first, then use the register form: `mov rcx, K` / `and rax, rcx`.

**Misconception refuted: "`and rax, 0xFFFFFFFF` clears the upper 32 bits."** It leaves RAX unchanged and only rewrites the flags. The correct "keep low 32 bits" instruction is **`mov eax, eax`**, which uses the zero-extension rule from ch02.it06. `and eax, 0xFFFFFFFF` also works, for the same reason: the 32-bit write zeroes the top half.

```mermaid
flowchart TD
    A["Need: and/or/xor/test on a 64-bit register with constant K"] --> B{"Are bits 63:31 of K all equal?"}
    B -- "yes" --> C["Write the immediate directly: imm32 sign-extends back to exactly K"]
    B -- "no" --> D{"Is the goal 'keep only the low 32 bits'?"}
    D -- "yes" --> E["mov r32, r32: the 32-bit write zeroes bits 63:32"]
    D -- "no" --> F{"Do you only need bit 31 or lower, and are you only testing?"}
    F -- "yes" --> G["Use the 32-bit form, e.g. test ecx, 0x80000000: no extension to 64 bits"]
    F -- "no" --> H["mov rcx, K (the only imm64 form), then op rax, rcx"]
```

#### The surprise, traced

```nasm
; imm64.asm — sign-extension surprises, x86-64
section .text
global _start
_start:
    mov  rax, 0x1122334455667788
    mov  rbx, rax
    mov  rcx, rax
    and  rax, 0xFFFFFFFF      ; WRONG "keep low 32"
    mov  ebx, ebx             ; RIGHT "keep low 32"
    test rcx, 0x80000000      ; WRONG "is bit 31 set?"
    test ecx, 0x80000000      ; RIGHT for bit 31
    mov  rdx, 1<<40           ; imm64 MOV: the only way to hold bit 40 as a constant
    test rcx, rdx             ; RIGHT for bit 40
    xor  edi, edi
    mov  eax, 60
    syscall
```

| Instruction | Effective mask | Result / tested value | ZF | Correct? |
| --- | --- | --- | --- | --- |
| `and rax, 0xFFFFFFFF` | `0xFFFFFFFFFFFFFFFF` | RAX = `0x1122334455667788` | 0 | no, nothing cleared |
| `mov ebx, ebx` | — | RBX = `0x0000000055667788` | (unchanged) | yes |
| `test rcx, 0x80000000` | `0xFFFFFFFF80000000` | `0x1122334400000000` | **0** | no, claims bit 31 is set |
| `test ecx, 0x80000000` | `0x80000000` (32-bit) | `0x00000000` | **1** | yes: `0x5…` = `0101…`, bit 31 clear |
| `test rcx, rdx` | `0x0000010000000000` | nonzero | 0 | yes: byte 5 is `0x33`, its bit 0 (= bit 40) is 1 |

```bash
nasm -f elf64 imm64.asm -o imm64.o && ld imm64.o -o imm64
objdump -d -M intel imm64
```

Read what NASM prints when it assembles the two "WRONG" lines. A diagnostic about a value exceeding signed-dword bounds is expected [Unverified: the exact wording, and whether it is a warning or an error, depends on the NASM version]. A warning still produces a binary, so never treat it as harmless. In the `objdump` bytes, find the immediate field of `and rax, 0xFFFFFFFF`. It holds `FF FF FF FF`, or a single `FF` if NASM chose the imm8 form. Either way it is sign-extended to all ones.

**x86-32 contrast.** In 32-bit mode the largest ALU operand is 32 bits and the immediate is also 32 bits, so a dword mask is never stretched. `and eax, 0xFFFFFFFF` is a harmless no-op on the value. The imm8 short form (`83 /4 ib`) is still sign-extended, to 32 bits: `and eax, -16` stores only `F0` and means `0xFFFFFFF0`, which is exactly what you want. A 64-bit mask in x86-32 is two separate 32-bit operations, one on each half (see the Exit Check transfer case).

**Windows x64 contrast.** These instruction forms are ISA rules (the instruction set the CPU itself defines), so they are identical under Windows x64 and MSVC/ml64. The imm32 sign-extension trap is the same. What Windows changes is which registers you may use as the scratch register for `mov r64, imm64` without saving it, and that belongs to the calling-convention chapter.

#### AT&T (GAS) reading lens

| Intel (NASM / `objdump -M intel`) | AT&T (GAS / default `objdump`) |
| --- | --- |
| `and eax, 0x0F` | `andl $0xf, %eax` |
| `or rax, rcx` | `orq %rcx, %rax` |
| `xor eax, eax` | `xorl %eax, %eax` |
| `not rax` | `notq %rax` |
| `test byte [rel flags], 0x04` | `testb $0x4, flags(%rip)` |
| `mov rax, 0x1122334455667788` | `movabs $0x1122334455667788, %rax` |

The source comes first, and the size suffix (`b/w/l/q`) replaces NASM's `byte/word/dword/qword`. `movabs` is the AT&T name for the imm64 MOV. `objdump -M intel` also prints the mnemonic `movabs` for that encoding, which makes it easy to spot.

**Reference encodings** (from the Intel opcode map; confirm them yourself with `objdump -d -M intel`):

| Instruction | Bytes | Note |
| --- | --- | --- |
| `and eax, 0x0F` | `83 E0 0F` | imm8 sign-extended to 32 |
| `and rax, 0x0F` | `48 83 E0 0F` | `48` = REX.W prefix (makes it 64-bit) |
| `or rax, 0x40` | `48 83 C8 40` | `/1` in the ModRM byte selects OR |
| `xor eax, eax` | `31 C0` | zero idiom |
| `not rax` | `48 F7 D0` | `F7 /2` |
| `mov rax, 0x1122334455667788` | `48 B8 88 77 66 55 44 33 22 11` | imm64, little-endian |

---

### Faded Example

**Part A (x86-32, memory byte).** A device status byte at `status` starts at `0xA6` (`1010_0110`). Fill in the blanks. Line 1 is done for you.

```nasm
; fade32.asm — build: nasm -f elf32 fade32.asm -o fade32.o && ld -m elf_i386 fade32.o -o fade32
section .data
status db 0xA6
section .text
global _start
_start:
    or    byte [status], 0x01   ; (given) set bit 0      -> 0xA7  CF0 ZF0 SF1 OF0 PF0
    ______________________      ; (1) clear bit 5        -> ?     flags?
    ______________________      ; (2) toggle bit 7       -> ?     flags?
    test  byte [status], ____   ; (3) check bit 2        -> ZF = ?
    movzx ebx, byte [status]
    mov   eax, 1
    int   0x80
```

> [!question] Fill steps (1)–(3), the byte value after each, and the flags. Then predict `echo $?`.  
> Hint for the given line: `0xA7 = 1010_0111` has bit 7 = 1, so SF=1 for a *byte* operand. Its five 1-bits make PF=0.

> [!check]- Answer & Why  
> **(1)** `and byte [status], ~0x20` (or `0xDF`) → `1000_0111` = **0x87**. CF0 ZF0 **SF1** OF0 PF1 (four 1s, even). AND with a 0 in bit 5 forces bit 5 off and keeps every bit that has a 1 in the mask. NASM accepts `~0x20` for a byte because its value, -33, fits a signed byte.  
> **(2)** `xor byte [status], 0x80` → `0000_0111` = **0x07**. CF0 ZF0 SF0 OF0 PF0 (three 1s). XOR with 1 flips bit 7 from 1 to 0.  
> **(3)** `test byte [status], 0x04` → `0x07 AND 0x04 = 0x04`, which is nonzero, so **ZF = 0** (bit 2 is set). PF=0 (a single 1-bit), CF=OF=0, SF=0. The byte in memory stays `0x07`, because TEST discards its result.  
> **Exit status: 7.** `byte` is mandatory on every memory line. Without it NASM cannot tell whether you mean 1, 2, 4, or 8 bytes and refuses to assemble.

**Part B (x86-64, a mask above bit 31).** Clear bit 35 of RBX without touching any other bit.

```nasm
    ______________________      ; (4) load the 64-bit mask
    and  rbx, rcx               ; (given) apply it
```

> [!question] What goes in (4)? Why does the shorter `and rbx, ~(1<<35)` fail?

> [!check]- Answer & Why  
> **(4)** `mov rcx, ~(1<<35)`. This encodes as `mov r64, imm64` with the constant `0xFFFFFFF7FFFFFFFF`.  
> **Why the shortcut fails:** bits 63:31 of `0xFFFFFFF7FFFFFFFF` are not all equal (bit 35 is 0), so no imm32 sign-extends to it. AND has no imm64 form. The assembler can only report a diagnostic or fit the value into 32 bits. If it fits it into 32 bits, the kept pattern `0xFFFFFFFF` sign-extends to all ones, and the instruction quietly does nothing [Unverified: the exact NASM handling is version-dependent; check the bytes in `objdump -d`]. Either way, the register form is the only correct encoding.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Correct move |
| --- | --- | --- |
| 64-bit mask with bits 63:31 not all equal | imm32 is sign-extended to a different mask | `mov rcx, K` (imm64), then `op rax, rcx` |
| "Keep low 32 bits" with `and rax, 0xFFFFFFFF` | no-op on the value | `mov eax, eax` |
| "Test bit 31" with `test rax, 0x80000000` | tests bits 63:31, gives false "set" answers | `test eax, 0x80000000` |
| Reading SF/ZF right after `not` | flags describe the *previous* result | `test r, r` after `not` |
| `xor`/`and`/`or` between `add` and `adc` | CF forced to 0, so the carry is lost | keep logic ops out of the chain; `mov`/`lea`/`not` are safe |
| Zeroing a register where flags must survive | `xor r, r` writes flags | `mov r32, 0` |
| `xor al, al` meant to zero RAX | 8-bit write merges, so bits 63:8 survive | `xor eax, eax` |
| Memory operand with no register and no size (`and [x], 0xF`) | NASM cannot infer a width and rejects the line | `and dword [x], 0xF` |
| Reading AF after a logic op | AF is undefined | never depend on it |
| SF assumed to follow the mask's top bit | SF is the operand-width MSB of the *result* | `and eax, 0x80` on 0x80 gives SF=0 (bit 31 of the result is 0) |

One identity worth keeping: XOR with the same mask twice restores the original ($x \oplus m \oplus m = x$). Toggling is reversible; clearing and setting are not.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem (x86-64)  
> A 64-bit permission word is stored as `perm dq 0x00000004000001ED`. Write a complete NASM x86-64 Linux program that:
>
> 1. clears bits 8:6 (mask `0x1C0`),
> 2. sets bit 33,
> 3. toggles bit 0,
> 4. stores the result back to `perm` (use `[rel perm]`),
> 5. exits with the low byte of the result as the status.
>
> Then answer: (a) the final 64-bit value, (b) `echo $?`, (c) CF ZF SF OF PF right after the toggle, and (d) for each immediate, whether it can be written directly or needs `mov r64, imm64`.

> [!check]- Answer & Why
>
> 
>
```nasm
; perm64.asm — nasm -f elf64 perm64.asm -o perm64.o && ld perm64.o -o perm64
section .data
perm dq 0x00000004000001ED
section .text
global _start
_start:
    mov  rax, [rel perm]
    and  rax, ~0x1C0        ; ~0x1C0 = 0xFFFF...FE3F: bits 63:31 all 1 -> fits imm32, extension is exact
    mov  rcx, 1<<33         ; 0x200000000: bits 63:31 not all equal -> needs imm64 MOV
    or   rax, rcx
    xor  rax, 1             ; toggle bit 0
    mov  [rel perm], rax
    mov  edi, eax           ; exit status = low byte
    mov  eax, 60
    syscall
```
>
> **(a)** `0x1ED & ~0x1C0 = 0x02D`; set bit 33 gives `0x000000060000002D`; toggle bit 0 gives **`0x000000060000002C`**.  
> **(b)** Low byte `0x2C` = **44**.  
> **(c)** After `xor rax, 1`: **CF0 OF0** (always, for XOR), ZF0 (nonzero), **SF0** (bit 63 is 0), **PF0** (`0x2C = 0010_1100` has three 1s, odd).  
> **(d)** `~0x1C0` → direct (sign-extension reproduces it exactly). `1<<33` → needs `mov r64, imm64`. `1` → direct (imm8).  
> If you wrote `or rax, 1<<33`, the assembler had to report a diagnostic or fit the value into 32 bits, and bit 33 is never set. Check the bytes with `objdump -d -M intel perm64`.

> [!question] Transfer: the same job on x86-32  
> Write the x86-32 version. There is no 64-bit register, so `perm` is declared as two dwords. Which dword holds bit 33, and which bit inside it? Predict `echo $?`.

> [!check]- Answer & Why
>
> 
>
```nasm
; perm32.asm — nasm -f elf32 perm32.asm -o perm32.o && ld -m elf_i386 perm32.o -o perm32
section .data
perm dd 0x000001ED, 0x00000004   ; little-endian: low dword at perm, high dword at perm+4
section .text
global _start
_start:
    and  dword [perm],   ~0x1C0  ; bits 8:6 live in the low dword
    or   dword [perm+4], 1<<1    ; bit 33 = bit (33-32) = bit 1 of the HIGH dword
    xor  dword [perm],   1       ; toggle bit 0
    mov  ebx, [perm]
    mov  eax, 1
    int  0x80
```
>
> **Why:** little-endian layout puts bits 31:0 at the lower address, so bit 33 is bit 1 of the dword at `perm+4`. Every immediate here is 32-bit against a 32-bit operand, so no sign-extension surprise can occur. That is the general x86-32 vs x86-64 contrast: 32-bit code splits wide masks across halves, while 64-bit code must route wide masks through `mov r64, imm64`. **Exit status: 44**, the same answer reached by a different method.

> [!question] Flag spot-check  
> x86-64: `mov eax, 0x80` then `and eax, 0x80`. What are SF and RAX bits 63:32 afterward?

> [!check]- Answer & Why  
> **SF = 0.** The result `0x00000080` has bit 31 = 0. SF comes from the operand width's MSB, not from the highest bit in the mask. **Bits 63:32 = 0**, because the 32-bit write zero-extends. CF=OF=0, ZF=0, PF=0 (a single 1-bit).

---

### Retention Anchors

**Decision triggers**

- *Check a bit* → `test`. *Keep a field* → `and M`. *Kill bits* → `and ~M`. *Force bits on* → `or M`. *Flip bits* → `xor M`. *Zero a register* → `xor r32, r32`, or `mov r32, 0` if flags must survive.
- 64-bit constant in an ALU op → ask "are bits 63:31 all equal?" If not, use `mov rcx, K` first.
- "Keep the low 32 bits of RAX" → `mov eax, eax`.

**Invariants**

- AND/OR/XOR/TEST: **CF = 0, OF = 0** always; ZF, SF, PF from the result; AF undefined.
- NOT: **no flags change.**
- x86-64 ALU immediates are imm8/imm32, **sign-extended** to the operand width. Only `mov r64, imm64` (AT&T `movabs`) carries 8 bytes.
- Destination width decides what survives: 8/16-bit writes merge; 32-bit writes zero bits 63:32.

**Error traps**

- `and rax, 0xFFFFFFFF` → no-op on the value (the mask becomes all ones).
- `test rax, 0x80000000` → tests bits 63:31, not bit 31 alone.
- `xor` inside an `add`/`adc` chain → carry destroyed.
- Trusting SF right after `not` → the flags are stale.
- Forgetting `byte`/`dword` on a memory-plus-immediate operand → assembler error.

**Coming next (ch03.it07):** shifts and rotates, which move bits *between* positions. That is the one thing this unit's per-column operations cannot do.
