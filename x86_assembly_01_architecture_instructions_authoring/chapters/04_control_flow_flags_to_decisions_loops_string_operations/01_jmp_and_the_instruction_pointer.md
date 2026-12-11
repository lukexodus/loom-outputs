## JMP and the Instruction Pointer

### Advance Organizer

**Where you are:** this is the first unit on control flow. So far your programs have run straight from top to bottom. Here you learn the instruction that breaks that order **every time it executes**.

**What you bring:**

- **Stored-program machine:** the CPU fetches bytes at the address in EIP (32-bit) or RIP (64-bit), decodes them, and executes them.
- **Debug loop:** you predict by hand, then check with `objdump` and GDB.
- **Memory operands:** brackets, as in `[addr]`, mean "go to that address and use what is stored there."

**The problem solved:** when reading a disassembly, you must be able to say *which instruction runs next*. A **jump** (`JMP`) changes that answer by writing a new value into EIP/RIP.

> [!question] Entry Prediction  
> What is in `EBX` after the last line below? Commit to a number before reading on.
>
> 
>
```nasm
    mov ebx, 1
    jmp second
first:
    add ebx, 2
second:
    add ebx, 4
third:
    add ebx, 8
```

> [!check]- Answer & Why  
> **13.** `jmp second` skips `add ebx, 2`, so EBX goes 1 → 5. The label `third:` does not stop anything, so execution continues into it and EBX becomes 13. A label is only a name for an address. It produces no bytes and no instruction.

---

### Concrete-to-Abstract Model

#### Grounded case: watch EIP

Save as `fall.asm` (x86-32):

```nasm
global _start
section .text
_start:
    mov eax, 1
    jmp skip
    mov eax, 99        ; never runs
skip:
    add eax, 2
fall:                  ; no jmp before this label
    add eax, 10
    jmp done
    mov eax, 77        ; never runs
done:
    mov ebx, eax       ; exit status
    mov eax, 1         ; sys_exit
    int 0x80
```

This hand trace assumes `.text` starts at `0x08049000`, which is typical for GNU `ld`. You will verify that below.

| Address of instruction | Bytes | Instruction | EIP afterwards | EAX | CF ZF SF OF |
| --- | --- | --- | --- | --- | --- |
| `08049000` | `B8 01 00 00 00` | `mov eax, 1` | `08049005` | 1 | 0 0 0 0 |
| `08049005` | `EB 05` | `jmp skip` | **`0804900C`** | 1 | unchanged |
| `0804900C` | `83 C0 02` | `add eax, 2` | `0804900F` | 3 | 0 0 0 0 |
| `0804900F` | `83 C0 0A` | `add eax, 10` | `08049012` | 13 | 0 0 0 0 |
| `08049012` | `EB 05` | `jmp done` | **`08049019`** | 13 | unchanged |
| `08049019` | `89 C3` | `mov ebx, eax` | `0804901B` | 13 (EBX = 13) | unchanged |

`JMP` changes **no flags**, no general-purpose registers, and no memory. ESP stays the same. The CPU keeps no record of where it jumped from.

```bash
nasm -f elf32 fall.asm -o fall.o
ld -m elf_i386 fall.o -o fall
./fall; echo $?                 # predict first: 13
objdump -d -M intel fall        # compare addresses and bytes
gdb -q ./fall
```

```text
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/i $pc
(gdb) info registers eip eax esp eflags
(gdb) stepi
```

Repeat the last three commands (starting from `x/i $pc`) and fill in your own copy of the table.

#### The structure

```mermaid
flowchart TD
    F["Fetch bytes at the address in EIP/RIP"] --> D["Decode the instruction and its length n"]
    D --> A["Advance: EIP/RIP = EIP/RIP + n"]
    A --> Q{"What kind of instruction?"}
    Q -- "Not a jump" --> X["Execute it"]
    Q -- "Direct JMP" --> R["Add the signed distance stored in the instruction to EIP/RIP"]
    Q -- "Indirect JMP" --> I["Replace EIP/RIP with a value from a register or memory"]
    X --> F
    R --> F
    I --> F
```

**Invariant:** when an instruction executes, EIP/RIP already points to the *next* instruction. A jump changes that value.

#### Direct jumps: the bytes hold a distance

A **direct** jump names its target in the code (`jmp skip`). The machine code stores a **displacement**: a signed (two's-complement) distance from the next instruction to the target.

$$
\text{target} = \underbrace{(\text{address of JMP} + \text{length of JMP})}_{\text{address of next instruction}} + \text{sign-extended displacement}
$$

The first byte is the **opcode**, which tells the CPU what operation this is. It also determines how big the displacement is.

| Form | NASM spelling | Opcode | Displacement | Total length | Reach from next instruction |
| --- | --- | --- | --- | --- | --- |
| **Short** (`rel8`) | `jmp short x` | `EB` | 1 byte | 2 | $-128$ to $+127$ |
| **Near** (`rel32`) | `jmp near x` | `E9` | 4 bytes, little-endian | 5 | $-2^{31}$ to $2^{31}-1$ |

Here "rel" means *relative*. If you write plain `jmp x`, NASM with its default optimization picks the short form when the target is in range.

#### Indirect jumps: the target comes from a register or memory

An **indirect** jump does not carry a distance. It obtains a **full address** while the program runs.

| NASM (Intel) | New EIP is... | AT&T (GAS) |
| --- | --- | --- |
| `jmp case_a` | the address of `case_a` (direct) | `jmp case_a` |
| `jmp eax` | the number in EAX | `jmp *%eax` |
| `jmp [eax]` | the 4 bytes in memory at address EAX | `jmp *(%eax)` |
| `jmp dword [table + ecx*4]` | the 4 bytes at `table + ECX*4` | `jmp *table(,%ecx,4)` |

**AT&T lens:** the `*` means "indirect." With only one operand, there is no source/destination order to swap. In `objdump -M intel`, expect `DWORD PTR [...]` where NASM source says `dword [...]`.

#### x86-32 versus x86-64

| Behaviour | x86-32 | x86-64 |
| --- | --- | --- |
| Register rewritten | EIP | RIP |
| Direct forms | `EB rel8`, `E9 rel32` | Same bytes; displacement is sign-extended to 64 bits |
| Register-indirect | `jmp eax` | `jmp rax` (`jmp eax` cannot be encoded) |
| Address stored in memory | 4 bytes (`dd`) | 8 bytes (`dq`) |
| Indexed table of addresses | `jmp [table + ecx*4]` | `lea rbx, [rel table]` then `jmp [rbx + rcx*8]` |

The last row differs because RIP-relative addressing cannot also use an index register, so you first put the table's address in a register.

On Windows x64, these `JMP` encodings and their effects are the same, because the CPU defines them rather than the operating system.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: decode the displacement

Take the two jumps in `fall.asm`. Both are `EB 05`.

| Step | First jump | Second jump | Why |
| --- | --- | --- | --- |
| 1. Address of JMP | `08049005` | `08049012` | Where its first byte sits |
| 2. Add length (2) | `08049007` | `08049014` | EIP has advanced past the jump |
| 3. Read displacement | `05` = +5 | `05` = +5 | Signed byte |
| 4. Target | `0804900C` | `08049019` | Next address + displacement |

Identical bytes reach different targets, so the bytes **cannot** contain an absolute address.

**Backward case:** suppose `EB F4` sits at `08049030`.

1. The next instruction is at `08049032`.
2. `F4` has its top bit set, so it is negative: $\text{F4}_{16} = 244$, and $244 - 256 = -12$.
3. The target is `08049032 - 0x0C = 08049026`.

#### Predict the sizes

Save as `sizes.asm`. `nop` is a one-byte instruction (`90`) that does nothing; here it only creates distance.

```nasm
global _start
section .text
_start:
    jmp short first
first:
    jmp near second
second:
    jmp third
    times 200 nop
third:
    mov eax, 1
    xor ebx, ebx
    int 0x80
```

> [!question] Faded Example A  
> With `_start` at `08049000`, write the bytes of all three jumps and the address of `third`.

> [!check]- Answer & Why
>
| Address | Bytes | Reason |
| --- | --- | --- |
| `08049000` | `EB 00` | The target is the next instruction, so the distance is 0 |
| `08049002` | `E9 00 00 00 00` | `near` forces 4 displacement bytes even for 0 |
| `08049007` | `E9 C8 00 00 00` | 200 exceeds +127, so NASM must use `rel32`; 200 = `0xC8`, little-endian |
>
> `third` = `0804900C + 0xC8` = **`080490D4`**.

```bash
nasm -f elf32 sizes.asm -o sizes.o && ld -m elf_i386 sizes.o -o sizes
objdump -d -M intel sizes
```

Then change `jmp third` to `jmp short third` and assemble again. NASM should reject it as out of range.

#### Worked Example 2: indirect jump through a table (x86-32)

A **jump table** is an array of code addresses. Save as `tab.asm`:

```nasm
global _start
section .data
table:  dd case_a, case_b
section .text
_start:
    mov ecx, 5
    and ecx, 1                 ; force the index into 0..1
    jmp dword [table + ecx*4]
case_a:
    mov ebx, 10
    jmp done
case_b:
    mov ebx, 20                ; falls into done
done:
    mov eax, 1
    int 0x80
```

| Step | State | Why |
| --- | --- | --- |
| `mov ecx, 5` | ECX = 5 | Chooses a raw index |
| `and ecx, 1` | ECX = 1; CF=0 ZF=0 SF=0 OF=0 | The mask keeps the index inside the 2-entry table |
| Compute slot address | `table + 4` | Each entry is 4 bytes |
| Load slot | address of `case_b` | Brackets read memory |
| Jump | EIP = address of `case_b` | Flags and ESP unchanged |
| Finish | EBX = 20 | `case_b` falls through to `done` |

```mermaid
flowchart LR
    C["ECX = 1"] --> S["Slot at table + 4, in .data"]
    S -- "holds an address" --> T["case_b, in .text"]
    T --> E["EIP = address of case_b"]
```

```bash
nasm -f elf32 tab.asm -o tab.o && ld -m elf_i386 tab.o -o tab
objdump -d -M intel tab
objdump -s -j .data tab        # -j limits the dump to one section
gdb -q ./tab
```

```text
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/2wx &table
(gdb) stepi
(gdb) stepi
(gdb) x/i $pc
(gdb) stepi
(gdb) x/i $pc
(gdb) info registers eip ecx esp eflags
```

#### Faded Example B: the x86-64 version

Save as `col.asm`:

```nasm
global _start
section .data
table:  dq red, green, blue, white
section .text
_start:
    mov ecx, 14
    and ecx, 3
    lea rbx, [rel table]
    jmp qword [rbx + rcx*8]
red:
    mov edi, 11
    jmp finish
green:
    mov edi, 22
    jmp finish
blue:
    mov edi, 33
white:
    add edi, 4
finish:
    mov eax, 60                ; sys_exit
    syscall
```

> [!question] Fill in before running
>
> 1. RCX after `and` = ____
> 2. Slot read = `table +` ____ bytes
> 3. Label reached by the indirect jump = ____
> 4. Exit status = ____

> [!check]- Answer & Why
>
> 1. **2.** $14 = 1110_2$, and keeping the low two bits gives $10_2$. The 32-bit write also clears the upper half of RCX.
> 2. **16.** Each x86-64 address is 8 bytes, so $2 \times 8 = 16$.
> 3. **`blue`**, the third entry (indexes start at 0).
> 4. **37.** `blue` sets EDI to 33, then runs straight into `white`, which adds 4. No jump separates them.

```bash
nasm -f elf64 col.asm -o col.o && ld col.o -o col
./col; echo $?
objdump -d -M intel col
gdb -q ./col
```

```text
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/4gx &table
(gdb) break *blue
(gdb) continue
(gdb) info registers rip rcx rbx rdi eflags
```

#### Misconception Repair

**Misconception 1: "A label ends a block, so execution stops or skips there."**

It does not. In `fall.asm`, EIP moved from `0804900C` to `0804900F` across `fall:` like any other pair of instructions. In `col.asm`, `blue` ran into `white`. If one block must not run into the next, **you** write the `jmp`. If nothing redirects or exits at the end of your code, the CPU keeps decoding whatever bytes come next.

**Misconception 2: "A jump instruction contains the target's address."**

For direct jumps (`EB`, `E9`), it contains a distance. Indirect jumps are different: the register or memory slot supplies an **absolute address**. In 32-bit `tab.asm`, the instruction contains the absolute address of the *table*, and the table contains absolute addresses of *code*.

**A related trap:** `jmp table` without brackets is a direct jump **to the data itself**. The CPU would try to run address bytes as instructions, which leads to a crash or unpredictable behaviour. You meant `jmp [table]`, which reads the address stored there. The AT&T equivalents are `jmp table` and `jmp *table`.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain and decode  
> a. In x86-64, the bytes `E9 DB FF FF FF` begin at `0x401020`. What is the target?  
> b. The bytes `EB 0E` are copied from `0x08049000` to `0x08049100`. Where does each copy jump?  
> c. Why is the displacement added to the address of the *next* instruction?  
> d. What does `EB FE` do?

> [!check]- Answer & Why  
> a. **`0x401000`.** The length is 5, so the next address is `0x401025`. The little-endian value is `0xFFFFFFDB`, which is $-37$ (`-0x25`). It is sign-extended to 64 bits before the addition.
>
> b. **`0x08049010` and `0x08049110`.** Each is its own address + 2 + 14. The distance travels with the bytes, while the destination depends on where they are.
>
> c. The CPU advances EIP/RIP by the instruction's length before the jump takes effect, so the value being adjusted is already the next address.
>
> d. It jumps to itself forever: $(A + 2) - 2 = A$. In GDB, press Ctrl-C to interrupt it.

> [!question] 2. Write it unaided  
> Write a standalone x86-32 NASM program that meets all of these conditions:
>
> - The blocks appear in the file in this order: `finish`, `second`, `first`, `_start`.
> - They execute in this order: `_start`, `first`, `second`, `finish`.
> - The hop from `second` to `finish` is indirect, through a register.
> - The exit status is 42.
>
> Before assembling, predict whether the direct displacements are positive or negative. Then check with `objdump -f` and `objdump -d -M intel`.

> [!check]- Answer & Why  
> One valid solution:
>
> 
>
```nasm
global _start
section .text
finish:
    mov eax, 1          ; EBX already holds the status
    int 0x80
second:
    add ebx, 2
    mov ecx, finish     ; the address, not the bytes stored there
    jmp ecx
first:
    mov ebx, 40
    jmp second
_start:
    jmp first
```
>
> 
>
```bash
nasm -f elf32 order.asm -o order.o && ld -m elf_i386 order.o -o order
./order; echo $?
objdump -f order
objdump -d -M intel order
```
>
> Both direct displacements are **negative**, because each target sits at a lower address than the jump. Execution starts at the ELF entry point (`_start`), even though `_start` is last in the file. `jmp [ecx]` would be wrong: it would read the first 4 instruction bytes of `finish` and treat them as an address.

---

### Retention Anchors

**Core primitives**

- Direct: `EB rel8` (2 bytes) and `E9 rel32` (5 bytes).
- Indirect: `jmp reg` uses the register's value; `jmp [mem]` uses the value stored in memory.
- AT&T marks indirect jumps with `*`.

**Causal edges**

- Fetch and decode advance EIP/RIP, so direct displacements are measured from the next instruction.
- Negative displacement means a backward jump; positive means forward.
- No jump (or other redirection) means execution continues straight through labels.
- `JMP` changes the instruction pointer, while flags, general-purpose registers, and the stack stay as they were.

**Boundary conditions**

- Short reach is $-128$ to $+127$ from the next instruction.
- `EB 00` goes to the next instruction; `EB FE` goes to itself.
- Code-address entries are 4 bytes in x86-32 and 8 bytes in x86-64.
- A table index must stay in range. A mask such as `and ecx, 3` works when the table size is a power of two (here, 4).

**Coming next:** jumps that use the flags to decide whether to redirect execution.
