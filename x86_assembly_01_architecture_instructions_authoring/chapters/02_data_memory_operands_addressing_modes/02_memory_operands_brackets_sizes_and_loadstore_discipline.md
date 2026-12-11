## Memory Operands: Brackets, Sizes, and Load/Store Discipline

### Advance Organizer

**Goal.** Read and write instructions that touch memory. You will decide which bytes an instruction moves and predict exactly which bytes of memory change.

**Prerequisites (one-line refreshers).**

- *ch02.it01:* `db/dw/dd/dq` place little-endian byte images in `.data`, and `resb/resw/resd/resq` reserve zero-filled space in `.bss`.
- *ch01.it03:* `mov dest, src` copies in Intel order (destination first), and the source is left unchanged.

**When this procedure applies.** Use it whenever an instruction operand names a variable or a pointer, rather than a register or a literal number.

**New ideas this unit (three):**

1. Square brackets mean *go to memory*. An instruction can carry at most one memory operand.
2. The operand size comes from a register in the instruction, or from an explicit `byte`/`word`/`dword`/`qword` word.
3. The AT&T reading uses `(%reg)`, bare labels, and the `b/w/l/q` suffixes.

---

> [!question] Entry Prediction  
> Pretend `src` is a dword at address `0x1000` holding `0x11223344`, and `dst` is a dword at `0x1004` holding 0 (these are made-up addresses, so a real run will differ).
>
> 
>
```nasm
mov eax, src
mov ebx, [src]
```
>
> (a) What do EAX and EBX hold after these two lines?  
> (b) Would `mov [dst], 7` assemble? If it does, how many bytes would it write?

> [!check]- Answer & Why  
> (a) EAX = `0x00001000`, the *address*. A bare label is an address constant, as in ch01.it06's `mov ecx, msg`. EBX = `0x11223344`, the *value*, because the brackets tell the CPU to read 4 bytes (EBX is 32 bits wide) starting at that address. The bytes in memory are `44 33 22 11`, and little-endian reading makes the lowest address the least significant byte.  
> (b) It does not assemble. Nothing in `[dst]` or in `7` says how wide the write is. `7` fits in a byte, a word, a dword, or a qword, and the assembler does not guess. NASM stops with an error about operation size. Writing `mov dword [dst], 7` fixes it and writes four bytes: `07 00 00 00`.

---

### Conceptual Why + Worked Example

#### Why brackets exist

An address is just a number. The CPU needs to be told whether you want that number *itself* or the *bytes living at that number*.

| Spelling (NASM) | Meaning | Spelling in AT&T |
| --- | --- | --- |
| `mov eax, src` | EAX gets the address constant | `movl $src, %eax` |
| `mov eax, [src]` | EAX gets 4 bytes read from that address | `movl src, %eax` |
| `mov ecx, [eax]` | ECX gets 4 bytes read from the address *held in* EAX | `movl (%eax), %ecx` |

Note the AT&T trap: `$src` is the address, and the bare `src` is the memory. Windows contrast: MASM treats a bare variable name as memory contents, while NASM needs the brackets. Moving between the two assemblers flips this habit.

A register is *not* automatically a pointer. `[eax]` uses EAX's current contents as an address. Plain `eax` is just the number.

#### Why only one memory operand

The instruction encoding has room for one memory reference. So `mov [dst], [src]` does not exist. Route the data through a register: load, then store. The string instructions that move memory to memory are a different instruction family and come later.

```mermaid
flowchart LR
  IMM["immediate (number inside the instruction)"] -->|"mov reg, imm"| REG["register"]
  IMM -->|"mov SIZE [mem], imm  (SIZE required)"| MEM["memory (brackets)"]
  REG -->|"mov reg2, reg"| REG2["register"]
  MEM -->|"LOAD: mov reg, [mem]"| REG
  REG -->|"STORE: mov [mem], reg"| MEM
  MEM -. "mov [mem], [mem] does not exist" .-> MEM2["memory"]
```

#### Where the width comes from

The width is the number of bytes the instruction moves between registers and memory.

| Form | Width comes from | Bytes touched |
| --- | --- | --- |
| `mov [dst], ebx` | EBX | 4 |
| `mov [dst], bx` | BX | 2 |
| `mov [dst], bl` | BL | 1 |
| `mov dword [dst], 5` | the word `dword` | 4, bytes `05 00 00 00` |
| `mov word [dst], 5` | the word `word` | 2, bytes `05 00` |
| `mov byte [dst], 5` | the word `byte` | 1, byte `05` |
| `mov [dst], 5` | nothing | error |
| `mov byte [dst], ebx` | conflict (byte vs 32-bit register) | error |

The loads work the same way. `mov ebx, [src]` reads 4 bytes, and `mov bx, [src]` reads 2 bytes (`44 33`, giving `0x3344`).

---

#### Worked example (x86-32): trace registers and memory together

```nasm
; mem32.asm
section .data
src:  dd 0x11223344      ; pretend 0x1000..0x1003 : 44 33 22 11
dst:  dd 0               ; pretend 0x1004..0x1007 : 00 00 00 00
half: dw 0xFFFF          ; pretend 0x1008..0x1009 : FF FF

section .text
global _start
_start:
    mov eax, src             ; (1)
    mov ebx, [src]           ; (2)
    mov [dst], ebx           ; (3)
    mov word [half], 0x0102  ; (4)
    mov byte [src], 0xAA     ; (5)
    mov ecx, [eax]           ; (6)
    mov eax, 1               ; exit(0): syscall number 1
    mov ebx, 0
    int 0x80
```

| After line | EAX | EBX | ECX | `src` (4 bytes) | `dst` (4 bytes) | `half` (2 bytes) |
| --- | --- | --- | --- | --- | --- | --- |
| start | — | — | — | 44 33 22 11 | 00 00 00 00 | FF FF |
| (1) | `0x00001000` | — | — | same | same | same |
| (2) | same | `0x11223344` | — | same | same | same |
| (3) | same | same | — | same | **44 33 22 11** | same |
| (4) | same | same | — | same | same | **02 01** |
| (5) | same | same | — | **AA** 33 22 11 | same | same |
| (6) | same | same | `0x112233AA` | same | same | same |

**Rationale for the rows that matter:**

- **(1)** copies the address constant into a register, so no memory is touched.
- **(2)** is a *load*. Memory is unchanged, and EBX now holds a *copy*.
- **(3)** is a *store* of all 4 bytes, so `dst` becomes a copy of `src`.
- **(4)** writes 2 bytes. The word `0x0102` lands little-endian as `02 01`.
- **(5)** changes exactly one byte, and the other three stay. EBX still says `0x11223344`, because a register copy does not follow later changes to memory.
- **(6)** goes through the pointer in EAX. EAX holds `0x1000`, so this reads `src`. It sees the *new* byte, giving `0x112233AA`.

**AT&T reading of the same lines** (`objdump -d` prints this by default, and `objdump -M intel` gives Intel):

```
movl $src, %eax        # (1) $ = address
movl src, %ebx         # (2) bare label = memory
movl %ebx, dst         # (3) size from %ebx
movw $0x0102, half     # (4) w suffix supplies the size
movb $0xAA, src        # (5) b suffix
movl (%eax), %ecx      # (6) parentheses = dereference
```

#### The x86-64 contrast

Pointers are 64-bit, so register pointers inside brackets are RAX, RSI, and so on. A `qword` variable pairs with a 64-bit register for a full-width load or store. (The default address spelling is used here, and other spellings arrive in ch02.it03.)

```nasm
; mem64.asm
section .data
src: dq 0x1122334455667788   ; bytes: 88 77 66 55 44 33 22 11
dst: dq 0

section .text
global _start
_start:
    mov rax, src                 ; address constant, 64-bit register
    mov rbx, [src]               ; load 8 bytes (size from RBX)
    mov [dst], rbx               ; store 8 bytes
    mov dword [src], 0xAABBCCDD  ; store ONLY the 4 low-address bytes
    mov rcx, [rax]               ; load through the pointer
    mov rax, 60                  ; exit syscall number on x86-64
    mov rdi, 0
    syscall
```

Hand trace of memory after the `dword` store: `src` = `DD CC BB AA 44 33 22 11`. The upper four bytes were not touched, because a store changes only as many bytes as its width says. So RCX = `0x11223344AABBCCDD`. `dst` still holds the *old* value `88 77 66 55 44 33 22 11`, since it was copied before the overwrite.

The Windows x64 contrast is limited here: bracket semantics are the same, and the differences appear in calling conventions, which come in later units.

#### Verify it yourself (predict first, then compare)

```bash
nasm -f elf32 mem32.asm -o mem32.o
ld -m elf_i386 mem32.o -o mem32
nm mem32                              # real addresses of src, dst, half
objdump -s -j .data mem32             # initial bytes of .data
objdump -d -M intel mem32             # compare line (1) with line (2)
gdb -q ./mem32
```

Inside GDB:

```
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/10xb &src
(gdb) stepi
(gdb) x/i $pc
(gdb) info registers eax ebx ecx
(gdb) x/10xb &src
```

Repeat `stepi` and `x/10xb &src`, and check each step against your table. In the disassembly, lines (1) and (2) have different operand shapes. (1) holds a plain number, while (2) shows a memory reference (typically displayed with a `ds:` prefix). If `x/10xb &src` is rejected on your GDB, use the address printed by `nm`, such as `x/10xb 0x<address>`. For x86-64, use `-f elf64`, plain `ld`, and `info registers rax rbx rcx`.

---

### Faded Example

x86-32 again, with pretend addresses: `a` at `0x2000` and `b` at `0x2004`.

```nasm
section .data
a: dd 0x000000FF      ; 0x2000..0x2003 : FF 00 00 00
b: dd 0x12345678      ; 0x2004..0x2007 : 78 56 34 12

section .text
global _start
_start:
    mov esi, b               ; (1)
    mov eax, [a]             ; (2)
    mov [esi], eax           ; (3)
    mov byte [a], 0x7F       ; (4)
    mov word [esi], 0x1234   ; (5)
    mov edx, [esi]           ; (6)
```

| After line | Register change | Memory change |
| --- | --- | --- |
| (1) | ESI = `0x00002004` | none |
| (2) | EAX = `0x000000FF` (bytes `FF 00 00 00`, little-endian) | none |
| (3) | ? | ? |
| (4) | ? | ? |
| (5) | ? | ? |
| (6) | ? | ? |

Fill rows (3)–(6). Then translate lines (3), (4), and (5) to AT&T.

> [!question] Complete rows (3)–(6) and the AT&T translation.

> [!check]- Answer & Why
>
| After line | Register change | Memory change |
| --- | --- | --- |
| (3) | none | `b` = `FF 00 00 00`. The store writes all 4 bytes of EAX to the address in ESI, replacing `78 56 34 12`. |
| (4) | none | `a` = `7F 00 00 00`. Only the first byte changes. EAX still holds `0x000000FF`, since it is a stale copy. |
| (5) | none | `b` = `34 12 00 00`. Only 2 bytes are written, so the upper two bytes keep the zeros left by (3). |
| (6) | EDX = `0x00001234` | none. The load reads `34 12 00 00` as little-endian. |
>
> AT&T: (3) `movl %eax, (%esi)`; (4) `movb $0x7F, a`; (5) `movw $0x1234, (%esi)`. The size is either a suffix (`b`, `w`) or implied by the register (`%eax`). The `$` marks literal numbers. A pointer register goes in parentheses with no `$`.

---

### Boundary Conditions & Failure Modes

| Symptom | Cause | Fix |
| --- | --- | --- |
| `mov [dst], [src]` rejected | two memory operands | load into a register, then store |
| `mov [dst], 5` rejected | width unknown | `mov dword [dst], 5` (or `word`/`byte`) |
| `mov byte [dst], ebx` rejected | specifier and register disagree | use `bl`, or `mov dword [dst], ebx` |
| Program runs, but prints or tests garbage | `mov ecx, [msg]` loaded the first 4 bytes of the text, not its address | `mov ecx, msg` |
| Crash (SIGSEGV) at a load or store | the register used as a pointer holds an unmapped address, such as 0 | trace the pointer's value first |
| Register disagrees with memory | register is a copy made earlier | reload after the memory change |
| 64-bit: odd failure through a 32-bit pointer | a 32-bit register used as a pointer | use the 64-bit register, such as `[rax]` |

**Refuting the first misconception.** Does `mov eax, [msg]` load "the string"? Suppose `msg: db "Hello"`. Its bytes are `48 65 6C 6C 6F`. Then `mov eax, [msg]` reads the first four bytes (`48 65 6C 6C`), and little-endian gives EAX = `0x6C6C6548`. It reads neither the whole string nor its address. The `write` syscall from ch01.it06 needs the *address*, so it uses `mov ecx, msg`.

**Refuting the second misconception.** `5` fits in 8, 16, 32, and 64 bits, so there is no single right width. Each width changes a different number of memory bytes:

| Instruction | Bytes written to `dst` (initially `AA AA AA AA`) |
| --- | --- |
| `mov byte [dst], 5` | `05 AA AA AA` |
| `mov word [dst], 5` | `05 00 AA AA` |
| `mov dword [dst], 5` | `05 00 00 00` |

The immediate never picks the width. The register or the specifier does.

Uninitialized storage is not an exception. A `.bss` variable reserved with `resd 1` reads as zero until you store to it, but the width still has to be stated.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (x86-64, from scratch)
>
> 
>
```nasm
section .data
a: dq 0x0102030405060708
b: dq 0
```
>
> Write the instructions that: (i) copy all 8 bytes of `a` into `b` through a register; (ii) set the 4 low-address bytes of `b` to zero; (iii) set the lowest-addressed byte of `b` to `0xFF`. Then list the final 8 bytes of `b` in address order. You may assume `_start`, the sections, and the exit code are written.

> [!check]- Answer & Why
>
> 
>
```nasm
mov rax, [a]            ; load 8 bytes (size from RAX)
mov [b], rax            ; store 8 bytes
mov dword [b], 0        ; zero the 4 low-address bytes only
mov byte [b], 0xFF      ; change the first byte only
```
>
> `a` is stored as `08 07 06 05 04 03 02 01`. After the copy, `b` has the same bytes. After the dword store, `b` = `00 00 00 00 05 04 03 02 01`'s first eight... precisely: `00 00 00 00 04 03 02 01` (bytes 0–3 zeroed, bytes 4–7 untouched). After the byte store, `b` = **`FF 00 00 00 04 03 02 01`**. The memory-to-memory copy had to go through RAX, and each narrower store changed only the bytes its width covers. AT&T: `movq a, %rax`, `movq %rax, b`, `movl $0, b`, `movb $0xFF, b`.

> [!question] Transfer (x86-32): three bugs  
> The intent: print the text at `msg` with `write`, copy the dword `src` into `dst`, then mark the byte `flag` as 1.
>
> 
>
```nasm
mov ecx, [msg]
mov [dst], [src]
mov [flag], 1
```
>
> Name the bug in each line and give a corrected version.

> [!check]- Answer & Why
>
> 1. `mov ecx, [msg]` loads the first four *characters* as a number, but `write` needs the buffer's *address*. Fix: `mov ecx, msg`.
> 2. Two memory operands. Fix: `mov eax, [src]` then `mov [dst], eax`.
> 3. The width is not stated, since `1` fits every size. Since `flag` is a byte, write `mov byte [flag], 1`. A wider store would also overwrite neighbouring bytes.

---

### Retention Anchors

**Decision triggers**

- Saw a label with no brackets: it is an **address**. Saw brackets: it is **memory**.
- Writing a store with no register: **state the size** (`byte`/`word`/`dword`/`qword`).
- Need a memory-to-memory move: **go through a register**.
- In AT&T, `$name` is an address, a bare `name` is memory, and `(%reg)` dereferences.

**Invariants**

- At most one memory operand per `mov`.
- The width equals the register width or the specifier. A store changes exactly that many bytes, little-endian, starting at the address.
- A register loaded from memory is a copy and does not follow later changes to memory.
- x86-32 pointers are 32-bit registers, and x86-64 pointers are 64-bit registers.

**Error traps**

- `mov eax, msg` and `mov eax, [msg]` load different things (address versus first bytes).
- `mov [x], 5` has no default width.
- A narrow store leaves the neighbouring bytes of a wider variable unchanged.
- Check a hand trace with `stepi`, `x/<n>xb &label`, and `info registers`, not by trusting the table.
