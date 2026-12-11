## INC, DEC, NEG, CMP, and TEST: Flag Exceptions and Flag-Only Forms

### Advance Organizer

**Where you are.** `ADD` and `SUB` write a result and set four core flags from it: **CF** (unsigned carry or borrow), **ZF** (result is zero), **SF** (result's top bit) and **OF** (signed overflow).

**The problem.** Five common instructions bend that pattern in two ways:

- **Does it change every flag?** `INC` (add 1) and `DEC` (subtract 1) leave CF alone.
- **Does it store a result?** `CMP` and `TEST` compute an answer, record facts about it in the flags, and throw the answer away.

`NEG` (arithmetic negation) stores its result but has a CF rule worth knowing by heart.

**Three terms you need first:**

- An **operand** is a thing an instruction works on: a register, a memory location, or an **immediate** (a constant written into the instruction).
- **PF** (parity flag) is 1 when the **low byte** of the result contains an even number of 1 bits.
- **AF** (auxiliary carry flag) is 1 when there is a carry or borrow between bit 3 and bit 4, that is, out of the low hex digit.

> [!question] Entry Prediction  
> Write your answers down before reading on. `MOV` changes no flags.
>
> 
>
```nasm
mov eax, 0xFFFFFFFF
mov ebx, 2
sub ebx, 1        ; EBX = 1, CF = 0
inc eax           ; (A) EAX = ?  ZF = ?  CF = ?
cmp ebx, 5        ; (B) EBX = ?  ZF = ?  CF = ?
```

> [!check]- Answer & Why  
> **(A)** EAX = `0x00000000`, ZF = 1, **CF = 0**. The value wrapped to zero, but `INC` does not write CF, so the 0 left by `SUB` survives. `add eax, 1` would have given CF = 1.
>
> **(B)** **EBX = 1**, ZF = 0, CF = 1. `CMP` works out `1 - 5`, which needs an unsigned borrow, then discards the difference.

---

### Concrete-to-Abstract Model

#### Case 1: INC and DEC skip CF

Each row starts with **CF = 0** and uses the 8-bit register AL.

| AL before | Instruction | AL after | CF | ZF | SF | OF | PF | AF |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0xFF` | `add al, 1` | `0x00` | **1** | 1 | 0 | 0 | 1 | 1 |
| `0xFF` | `inc al` | `0x00` | **0** (kept) | 1 | 0 | 0 | 1 | 1 |
| `0x7F` | `inc al` | `0x80` | 0 (kept) | 0 | 1 | **1** | 0 | 1 |
| `0x80` | `dec al` | `0x7F` | 0 (kept) | 0 | 0 | **1** | 0 | 1 |
| `0x00` | `dec al` | `0xFF` | **0** (kept) | 0 | 1 | 0 | 1 | 1 |

Apart from CF, `INC` and `DEC` set flags exactly as adding or subtracting 1 would.

#### Case 2: NEG is `0 - x`

| x | `neg` result | CF | ZF | SF | OF | PF | AF | Bit inversion of x |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x00` | `0x00` | **0** | 1 | 0 | 0 | 1 | 0 | `0xFF` |
| `0x01` | `0xFF` | 1 | 0 | 1 | 0 | 1 | 1 | `0xFE` |
| `0x05` | `0xFB` | 1 | 0 | 1 | 0 | 0 | 1 | `0xFA` |
| `0x80` | `0x80` | 1 | 0 | 1 | **1** | 0 | 0 | `0x7F` |
| `0xFF` | `0x01` | 1 | 0 | 0 | 0 | 0 | 1 | `0x00` |

- **CF:** subtracting anything nonzero from 0 needs a borrow, so CF = 1 unless x was 0.
- **OF:** signed bytes run from -128 to +127. Negating -128 (`0x80`) would need +128, which does not fit.
- **NEG is not inversion:** two's-complement negation is *invert, then add 1*. The last column shows only the first half.

#### Case 3: CMP and TEST keep only the flags

Start with EAX = 5 and EBX = 9.

| Instruction | Hidden calculation | EAX, EBX after | CF | ZF | SF | OF | PF | AF |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cmp eax, ebx` | 5 − 9 = `0xFFFFFFFC` | 5, 9 | 1 | 0 | 1 | 0 | 1 | 1 |
| `test eax, ebx` | `0101` AND `1001` = `0001` | 5, 9 | 0 | 0 | 0 | 0 | 0 | undefined |

`TEST` **always** sets CF = 0 and OF = 0. "Undefined" means the processor manual promises no value for AF, so never rely on it.

Two idioms to recognize on sight:

- `test eax, eax`: a value ANDed with itself is unchanged, so ZF says "EAX is zero" and SF says "its top bit is set".
- `test al, 4`: ZF = 1 exactly when bit 2 of AL is clear. AL is not modified.

#### Structure

```mermaid
flowchart LR
    SRC["Operand values"] --> CALC["Calculation"]
    CALC --> RES["Temporary result"]
    CALC --> FL["Flags in EFLAGS or RFLAGS"]
    RES -->|"ADD SUB INC DEC NEG"| DST["Written to destination"]
    RES -->|"CMP TEST"| DROP["Discarded"]
    FL -->|"ADD SUB NEG CMP TEST"| CF["CF is written"]
    FL -->|"INC DEC"| KEEP["CF keeps its old value"]
```

(**EFLAGS** is the 32-bit register holding the flags. **RFLAGS** is its 64-bit name.)

#### The invariant: ask two questions

| Instruction | Calculation | Stores result? | CF | OF, ZF, SF, PF | AF |
| --- | --- | --- | --- | --- | --- |
| `inc d` | d + 1 | yes | **unchanged** | from result | from result |
| `dec d` | d − 1 | yes | **unchanged** | from result | from result |
| `neg d` | 0 − d | yes | 0 if d was 0, else 1 | from result | from result |
| `cmp a, b` | a − b | **no** | from a − b | from a − b | from a − b |
| `test a, b` | a AND b | **no** | 0 | OF = 0; others from result | undefined |

**Operand forms.** At most one operand may be in memory. When no register fixes the size, state it: `inc dword [rel count]`, `cmp byte [rel flag], 0`. The first operand of `CMP` cannot be an immediate: `cmp 5, eax` will not assemble.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example (x86-64)

Save as `flags.asm`:

```nasm
section .text
global _start
_start:
    mov rax, 0xAAAAAAAA00000002   ; S1
    cmp eax, 3                    ; S2
    inc eax                       ; S3
    neg eax                       ; S4
    test eax, eax                 ; S5

    mov eax, 60                   ; exit(0)
    xor edi, edi
    syscall
```

| Step | RAX after | CF | ZF | SF | OF | PF | AF |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | `0xAAAAAAAA00000002` | (MOV changes no flags) |  |  |  |  |  |
| S2 | `0xAAAAAAAA00000002` | 1 | 0 | 1 | 0 | 1 | 1 |
| S3 | `0x0000000000000003` | **1** | 0 | 0 | 0 | 1 | 0 |
| S4 | `0x00000000FFFFFFFD` | 1 | 0 | 1 | 0 | 0 | 1 |
| S5 | `0x00000000FFFFFFFD` | 0 | 0 | 1 | 0 | 0 | undefined |

**Why each step does this:**

- **S2:** `2 - 3` borrows, so CF = 1. Nothing is written to a register, so even the upper half of RAX survives.
- **S3:** `inc eax` *does* write a 32-bit register, so bits 63:32 become zero. CF stays 1 from S2, although 2 + 1 produces no carry.
- **S4:** `0 - 3` gives `0xFFFFFFFD`. The input was nonzero, so CF = 1.
- **S5:** the AND of a value with itself is that value. Its top bit is 1 (SF = 1), it is not zero, and `TEST` clears CF.

Build it, then check your hand trace one instruction at a time:

```bash
nasm -f elf64 flags.asm -o flags.o
ld flags.o -o flags
objdump -d -M intel flags
gdb -q ./flags
```

```text
set disassembly-flavor intel
starti
x/i $pc
stepi
p/x $rax
p $eflags
```

Repeat the last four commands for each step. GDB lists the flags that are **set** by name. `IF` may appear too; it controls hardware interrupts and is not an arithmetic result.

#### x86-32 contrast

In 32-bit code, replace S1 with `mov eax, 2` and the exit sequence with:

```nasm
    mov eax, 1        ; exit
    xor ebx, ebx
    int 0x80
```

```bash
nasm -f elf32 flags32.asm -o flags32.o
ld -m elf_i386 flags32.o -o flags32
objdump -d -M intel flags32
```

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Upper half after `inc eax` | none exists | RAX bits 63:32 zeroed |
| Upper half after `cmp eax, 3` | none exists | untouched |
| Bytes for `inc eax` | `40` | `ff c0` |

The encodings differ because x86-64 reassigned bytes `0x40` to `0x4F`, which include the one-byte `INC` and `DEC` forms, to serve as **REX prefixes** (extra bytes that select 64-bit width or registers R8 to R15). Compare your two `objdump` listings.

These flag rules are CPU behavior, so they are the same on Windows x64.

#### AT&T (GAS) reading lens

| Intel (NASM) | AT&T (GAS) | Meaning |
| --- | --- | --- |
| `inc eax` | `incl %eax` | EAX + 1 |
| `neg dword [count]` | `negl count` | 0 − count |
| `cmp eax, ebx` | `cmpl %ebx, %eax` | flags of **EAX − EBX** |
| `cmp eax, 5` | `cmpl $5, %eax` | flags of **EAX − 5** |
| `test al, 4` | `testb $4, %al` | flags of AL AND 4 |

Read AT&T `cmp` **backwards**: the second operand minus the first.

#### Faded example: you fill the trace

> [!question] Complete steps F2 to F5
>
> 
>
```nasm
mov ebx, 0
mov ecx, 1
sub ebx, 1      ; F1
dec ecx         ; F2
neg ecx         ; F3
inc ebx         ; F4
cmp ebx, ecx    ; F5
```
>
| Step | EBX | ECX | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | `0xFFFFFFFF` | 1 | 1 | 0 | 1 | 0 |
| F2 | ? | ? | ? | ? | ? | ? |
| F3 | ? | ? | ? | ? | ? | ? |
| F4 | ? | ? | ? | ? | ? | ? |
| F5 | ? | ? | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| Step | EBX | ECX | CF | ZF | SF | OF | Why |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 | `0xFFFFFFFF` | 0 | **1** | 1 | 0 | 0 | `DEC` keeps F1's CF. `sub ecx, 1` would have cleared it. |
| F3 | `0xFFFFFFFF` | 0 | **0** | 1 | 0 | 0 | `NEG` of 0 needs no borrow, so it writes CF = 0. |
| F4 | 0 | 0 | **0** | 1 | 0 | 0 | `INC` wraps EBX to 0 but keeps F3's CF. |
| F5 | 0 | 0 | 0 | 1 | 0 | 0 | `0 - 0` is zero with no borrow. Neither register changes. |

#### Misconception 1: "CMP leaves the difference in its first operand"

Start with EAX = 10 and EBX = 3.

| Instruction | EAX after | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- |
| `sub eax, ebx` | **7** | 0 | 0 | 0 | 0 |
| `cmp eax, ebx` | **10** | 0 | 0 | 0 | 0 |

The flags match; the register does not. When reverse-engineering, the value you had before a `CMP` is still there after it.

#### Misconception 2: "INC and DEC are just ADD 1 and SUB 1"

They store the same result but differ in CF. If AL goes from `0xFF` to `0x00` through `inc al`, CF tells you **nothing** about that wrap. It still describes some earlier instruction.

- To detect an `INC` wrapping to zero, ZF works.
- `DEC` wrapping from 0 to all ones does **not** set ZF. If you need the borrow in CF, use `sub al, 1`.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the bug  
> A programmer replaces `add al, 1` with `inc al`, calling them identical. Later code reads CF to learn whether this byte counter passed 255. What goes wrong when AL = `0xFF` and CF happens to be 0?

> [!check]- Answer & Why  
> `inc al` produces `0x00` but leaves CF = 0, so the later code concludes that no wrap occurred. `add al, 1` would have set CF = 1. The stored values agree, but the **flag contract** (which flags the instruction promises to write) does not.

> [!question] 2. Transfer: width changes the answer (x86-64)
>
> 
>
```nasm
mov rdx, 0x1234567800000000
test edx, edx
neg rdx
```
>
> Give RDX, CF, ZF, SF and OF after each of the last two instructions. Then say what would change if the last line were `neg edx`.

> [!check]- Answer & Why
>
| Instruction | RDX after | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- |
| `test edx, edx` | `0x1234567800000000` | 0 | **1** | 0 | 0 |
| `neg rdx` | `0xEDCBA98800000000` | 1 | 0 | 1 | 0 |
| `neg edx` (instead) | `0x0000000000000000` | 0 | 1 | 0 | 0 |
>
> `TEST` examines only EDX, which is zero even though RDX is not, and it writes no register. `neg rdx` sees a nonzero 64-bit value. `neg edx` negates zero **and** writes a 32-bit register, which wipes the upper half.

> [!question] 3. Produce a standalone program (x86-64)  
> Given `balance: dd 25` and `target: dd -25` in `.data`, write a program that negates `balance` **in memory**, then compares it with `target` so that ZF = 1 when they match, without changing either value during the comparison. Exit with status 0. Predict CF, ZF, SF and OF after both key instructions, then verify in GDB.

> [!check]- Answer & Why
>
> 
>
```nasm
section .data
balance: dd 25
target:  dd -25

section .text
global _start
_start:
    neg dword [rel balance]     ; balance = -25
    mov eax, [rel balance]      ; load one side
    cmp eax, [rel target]       ; flags of -25 - (-25)

    mov eax, 60
    xor edi, edi
    syscall
```
>
| After | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- |
| `neg` | 1 | 0 | 1 | 0 |
| `cmp` | 0 | 1 | 0 | 0 |
>
> The `MOV` is required because `cmp` cannot take two memory operands. `dword` is required on `neg` because a bare address does not say how many bytes to negate.
>
> 
>
```bash
nasm -f elf64 balance.asm -o balance.o
ld balance.o -o balance
gdb -q ./balance
```
>
> 
>
```text
starti
stepi
x/dw &balance
p $eflags
stepi 2
p $eflags
x/dw &target
```
>
> On x86-32, drop `rel`, use the `int 0x80` exit, and build with `-f elf32` and `ld -m elf_i386`.

---

### Retention Anchors

**Core primitives**

- `INC` / `DEC`: store the result, update OF, SF, ZF, AF, PF, and **preserve CF**.
- `NEG`: stores `0 - x`; CF = (x ≠ 0).
- `CMP`: the flags of `SUB`, with **nothing stored**.
- `TEST`: flags from an AND, with **nothing stored**; CF = OF = 0, AF undefined.

**Causal edges**

- CF after `INC` or `DEC` → came from an **earlier** instruction.
- Nonzero input to `NEG` → borrow from 0 → CF = 1.
- `cmp a, b` with a = b → difference is zero → ZF = 1.
- `cmp a, b` with a below b as unsigned values → borrow → CF = 1.
- `test r, r` → ZF and SF describe r itself.

**Boundary conditions**

- `NEG` of the most negative value (`0x80`, `0x80000000`, and so on) returns the same pattern with OF = 1.
- `INC` sets OF only when going from the largest positive value to the most negative; `DEC` only in the reverse direction.
- On x86-64, `inc`, `dec` and `neg` on a 32-bit register zero the upper half. `cmp` and `test` write no register.
- AT&T `cmpl %ebx, %eax` means EAX − EBX.
