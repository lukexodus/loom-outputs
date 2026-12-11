## LEA versus MOV: Addresses Without Memory Access

### Advance Organizer

**Where this fits.** Unit ch02.it03 taught that a bracketed operand holds an *effective address formula*: base + index×scale + disp, with scale 1, 2, 4, or 8 (x86-64 also has RIP-relative forms such as `[rel sym]`). Until now, every bracket you wrote was followed by a trip to memory. This unit pulls the two steps apart:

1. **Compute** the number the formula produces.
2. **Access** memory at that number.

`MOV r, [mem]` does both. `LEA` (Load Effective Address) does only step 1.

**The problem it solves.** You often need the *address itself* rather than the bytes stored there, for example a pointer to hand to `write`. You also sometimes want the *arithmetic* the formula performs, because that arithmetic is a compact way to multiply by small constants or to add two registers into a third.

**Concepts introduced here (three):**

- LEA computes the effective address and performs no memory access.
- LEA is address-formula arithmetic, e.g. `lea eax, [ebx+ebx*4]` multiplies by 5 with no multiply instruction.
- Choosing `MOV r,[mem]` (load the value) versus `LEA r,[mem]` (load the address).

> [!question] Entry Prediction  
> Pretend this is the machine state (addresses are illustrative; your VM will place `table` elsewhere):
>
| Register | Value |
| --- | --- |
| `ebx` | `0x00001000` (address of `table`) |
| `esi` | `2` |
>
| Address | Bytes (little-endian) | As a dword |
| --- | --- | --- |
| `0x1000` | `0A 00 00 00` | 10 |
| `0x1004` | `14 00 00 00` | 20 |
| `0x1008` | `1E 00 00 00` | 30 |
| `0x100C` | `28 00 00 00` | 40 |
>
> Commit to answers before reading on. After these three instructions run, what is in `eax`, `ecx`, and `edi`?
>
> 
>
```nasm
mov eax, [ebx+esi*4]
lea ecx, [ebx+esi*4]
lea edi, [esi+esi*4]
```
>
> > [!check]- Answer & Why  
> > `eax = 30 (0x1E)`, `ecx = 0x1008`, `edi = 10`.
> >
> > - The formula for the first two lines is 0x1000 + 2×4 = 0x1008. `MOV` sends 0x1008 to memory and reads the four bytes `1E 00 00 00`, which in little-endian is 0x0000001E = 30.
> > - `LEA` stops after the formula and stores the number 0x1008 itself.
> > - The third line computes 2 + 2×4 = 10. No memory is read, and nothing there needs to be an address.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the mailbox wall

Picture a wall of identical mailboxes. Box number = (number of the first box) + (row × boxes per row) + (offset). That formula is the effective address.

- **MOV** walks to the box and takes out the letter. You end up holding the letter, which is the value.
- **LEA** only writes the box number on a sticky note. You never open the box, so it doesn't matter whether the box exists, is locked, or is empty.

#### Representational: a full worked example (x86-32)

Program fragment, using the memory table from the Entry Prediction (`table` is at `0x1000`):

```nasm
mov ebx, table           ; 1
mov esi, 2               ; 2
mov eax, [ebx+esi*4]     ; 3
lea ecx, [ebx+esi*4]     ; 4
mov edx, [ecx]           ; 5
lea edi, [esi+esi*4]     ; 6
```

| # | Instruction | Formula evaluated | Effective address | Memory read? | Destination afterward | Causal reason |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `mov ebx, table` | none (no brackets) | none | No | `ebx = 0x1000` | A bare label is an address constant, so the address is loaded, not the text or data at it. |
| 2 | `mov esi, 2` | none | none | No | `esi = 2` | Immediate load. |
| 3 | `mov eax, [ebx+esi*4]` | 0x1000 + 2×4 | `0x1008` | **Yes**, 4 bytes at 0x1008–0x100B | `eax = 0x0000001E` (30) | Brackets plus `MOV` mean compute, then dereference. Bytes `1E 00 00 00` read little-endian. |
| 4 | `lea ecx, [ebx+esi*4]` | 0x1000 + 2×4 | `0x1008` | **No** | `ecx = 0x00001008` | `LEA` stores the computed number and never contacts memory. |
| 5 | `mov edx, [ecx]` | `ecx` alone | `0x1008` | **Yes** | `edx = 30` | The pointer from step 4 is now dereferenced, which yields the same value as step 3. |
| 6 | `lea edi, [esi+esi*4]` | 2 + 2×4 | `10` | **No** | `edi = 10` | The formula is just arithmetic here. |

```mermaid
flowchart LR
    F["Bracket formula: base + index*scale + disp"] --> EA["Effective address: just a number"]
    EA -->|"MOV r, [mem]"| RD["Send number to memory, read bytes"]
    RD --> V["Destination receives the VALUE stored there"]
    EA -->|"LEA r, [mem]"| ST["Stop: no memory access"]
    ST --> A["Destination receives the number itself"]
```

#### Abstract: the invariant

With $EA = \text{base} + \text{index} \times \text{scale} + \text{disp}$ (computed modulo $2^n$, as all register arithmetic is):

- `MOV r, [formula]` → $r \leftarrow \text{memory}[EA]$ (width set by the register or an explicit size specifier).
- `LEA r, [formula]` → $r \leftarrow EA$ (width set by the destination register; no size specifier is needed because nothing is read).

> [!question] Faded Example 1 (x86-32)  
> Given `ebx = 0x2000`, `ecx = 3`, and dwords at `0x2000, 0x2004, 0x2008, 0x200C` equal to 5, 6, 7, 8:
>
| # | Instruction | Effective address | Memory read? | Result |
| --- | --- | --- | --- | --- |
| 1 | `lea eax, [ebx+ecx*4+4]` | 0x2000 + 12 + 4 = `0x2010` | No | `eax = 0x2010` *(done for you)* |
| 2 | `mov edx, [ebx+ecx*4]` | ? | ? | ? |
| 3 | `lea esi, [ecx+ecx*2]` | ? | ? | ? |
>
> Fill in the three `?` cells for row 2 and the row 3 line.
>
> > [!check]- Answer & Why
> >
> > - **Row 2:** EA = 0x2000 + 3×4 = `0x200C`. Memory is read, and the dword there is 8, so `edx = 8`.
> > - **Row 3:** EA formula = 3 + 3×2 = `9`. No memory is read, so `esi = 9`.
> > - **The trap in row 1:** its result `0x2010` is one past the last element. `LEA` does not care, because it never touches that address. A `MOV` from 0x2010 would read bytes that are not part of the array.

---

### First-Principles Mechanism & Misconceptions

#### Why LEA exists

Every memory-form operand makes the CPU compute an effective address first. For `MOV`, that number goes to the memory system. For `LEA`, the instruction ends there and the number is written into the destination register.

**Boundary conditions:**

- The destination must be a register. The source must be a bracketed memory-form operand. `lea eax, ebx` and `lea [eax], ebx` are both invalid.
- Results wrap modulo $2^n$ like any register arithmetic. An "address" that points nowhere is fine, because it is never used to read.
- Scale is limited to 1, 2, 4, 8. So `[ebx+ecx*3]` is invalid, but `[ebx+ebx*2]` is valid and gives 3×`ebx`.
- In x86-64 the formula uses 64-bit registers (`rbx`, `rcx`, …). All examples here use 64-bit registers in 64-bit mode.

#### Misconception 1: "LEA reads memory like MOV does"

> [!question] Predict  
> In a normal Linux user program (x86-32), nothing is mapped at address 0. What do you predict for each of these?
>
> 
>
```nasm
mov eax, [0]
lea eax, [0]
```
>
> > [!check]- Answer & Why (Refute)
> >
> > - `mov eax, [0]` attempts a read at address 0, which is unmapped, so the process receives a segmentation fault (SIGSEGV).
> > - `lea eax, [0]` completes normally with `eax = 0`. It only computes the number 0 and never asks memory for anything.
> > - If LEA read memory, both would crash. A survivable bad address is the observable proof that no access happens.

**Repair:** Read brackets in two layers. The brackets always mean "this is a formula." Whether the *instruction* dereferences the result depends on the mnemonic: `MOV` yes, `LEA` no.

#### Misconception 2: "LEA is only for addresses of variables"

> [!question] Predict  
> `ebx = 7`, with no pointer anywhere. What does `lea eax, [ebx+ebx*4]` leave in `eax`?
>
> > [!check]- Answer & Why (Refute)  
> > `eax = 35`: 7 + 7×4 = 35. The CPU does not track which numbers are "pointers." The formula is just integer arithmetic, so LEA multiplies by 5 without a multiply instruction.

**Repair:** LEA is a general adder with a built-in shifter-by-scale and a *separate destination register*, so it can combine two registers and a constant into a third register without modifying either source.

| Goal | One LEA |
| --- | --- |
| ×2, ×3, ×5, ×9 of `x` | `[x+x]`, `[x+x*2]`, `[x+x*4]`, `[x+x*8]` |
| `a + b` into a third register | `lea eax, [ebx+ecx]` |
| `a + b + 5` | `lea eax, [ebx+ecx+5]` |
| `a − 5` | `lea eax, [ebx-5]` |
| ×10 (two steps) | `lea eax,[ebx+ebx*4]` then `lea eax,[eax+eax]` |

You will see this constantly in `objdump -d -M intel` output of compiled code.

#### The AT&T (GAS) lens

The bracket formula becomes `disp(base,index,scale)`. Operand order flips (source first), and a size suffix may appear.

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov eax, [ebx+esi*4]` | `movl (%ebx,%esi,4), %eax` |
| `lea ecx, [ebx+esi*4]` | `leal (%ebx,%esi,4), %ecx` |
| `lea eax, [ebx+ebx*4]` | `leal (%ebx,%ebx,4), %eax` |
| `lea rbx, [rbx+rcx*8+8]` | `leaq 8(%rbx,%rcx,8), %rbx` |
| `lea rsi, [rel msg]` | `leaq msg(%rip), %rsi` |

The memory operand is spelled the same in AT&T for `mov` and `lea`. Only the mnemonic tells you whether it loads a value or an address.

---

### Contrasting Cases

All cases use `ebx = 0x1000`, `esi = 2`, `ecx = 5`, with the `table` memory from above.

| Case | Instruction | Reads memory? | Result in `eax` | Why |
| --- | --- | --- | --- | --- |
| A (load value) | `mov eax, [ebx+esi*4]` | Yes | `30` | Dereferences 0x1008. |
| B (address) | `lea eax, [ebx+esi*4]` | No | `0x1008` | Same formula, no dereference. |
| C (bare label) | `mov eax, table` | No | `0x1000` | No brackets, so an address constant, equal to `lea eax, [table]` in x86-32. |
| D (pure arithmetic) | `lea eax, [ebx+ecx*8+3]` | No | `0x1000 + 40 + 3 = 0x102B` | Any numbers will do. |
| **Non-example 1** | `lea eax, ebx` | invalid | — | No memory-form operand. Use `mov eax, ebx`. |
| **Non-example 2** | `lea eax, [ebx+ecx*3]` | invalid | — | Scale must be 1, 2, 4, or 8. Use `[ecx+ecx*2]` for ×3. |

**Why Case C needs LEA anyway:** `mov eax, table+esi` is not legal, because an immediate cannot contain a register. The only single-instruction way to get "label + register" into a register is `lea eax, [table+esi]`.

#### x86-32 versus x86-64: getting a data address

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Registers in formula | `ebx`, `esi`, … | `rbx`, `rsi`, … |
| Address of label | `mov ecx, msg` or `lea ecx, [msg]` | `lea rsi, [rel msg]` (RIP-relative, the standard idiom) |
| Load text bytes instead | `mov ecx, [msg]` | `mov rsi, [rel msg]` |

> **Windows x64 contrast.** `LEA` itself is identical. The difference is where the pointer goes afterward. Linux's System V convention puts early pointer arguments in `RDI`/`RSI`/`RDX`/`RCX`. Windows x64 uses `RCX`/`RDX`/`R8`/`R9`, so `WriteFile`'s buffer (the second argument) would be loaded with `lea rdx, [rel buf]`. Windows also has no stable public syscall numbers, so programs call DLL functions rather than using `syscall` directly.

> [!question] Faded Example 2 (x86-64)  
> Given `rbx = 0x4000`, `rcx = 3`, and qwords (8 bytes each) at `0x4000, 0x4008, 0x4010, 0x4018` equal to 100, 200, 300, 400:
>
| # | Instruction | Effective address | Memory read? | Result |
| --- | --- | --- | --- | --- |
| 1 | `mov rax, [rbx+rcx*8]` | 0x4000 + 24 = `0x4018` | Yes | `rax = 400` *(done for you)* |
| 2 | `lea rdx, [rbx+rcx*8+8]` | ? | ? | ? |
| 3 | `lea rsi, [rcx+rcx*8]` | ? | ? | ? |
>
> Then write the AT&T form of row 2.
>
> > [!check]- Answer & Why
> >
> > - **Row 2:** EA = 0x4000 + 24 + 8 = `0x4020`. No read, so `rdx = 0x4020`. This is one slot past the end of the array and is safe, because LEA never dereferences it.
> > - **Row 3:** 3 + 3×8 = `27`, so `rsi = 27`. Plain arithmetic again.
> > - **AT&T for row 2:** `leaq 8(%rbx,%rcx,8), %rdx`.

#### Predict-Run-Compare lab (local VM only)

Save as `lea32.asm`:

```nasm
global _start
section .data
table: dd 10, 20, 30, 40
section .text
_start:
    mov ebx, table
    mov esi, 2
    mov eax, [ebx+esi*4]
    lea ecx, [ebx+esi*4]
    mov edx, [ecx]
    lea edi, [esi+esi*4]
    mov ebx, eax            ; exit status = value loaded in step 3
    mov eax, 1              ; exit (x86-32 syscall number)
    int 0x80
```

```bash
nasm -f elf32 lea32.asm -o lea32.o
ld -m elf_i386 lea32.o -o lea32
./lea32; echo $?
objdump -d -M intel lea32
objdump -s -j .data lea32
```

**Predictions to check:** the exit status should be 30, `.data` should show the dword bytes `0a000000 14000000 1e000000 28000000`, and the disassembly should show one `lea` per `lea` you wrote.

```gdb
gdb -q ./lea32
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) p/x &table
(gdb) stepi 4
(gdb) info registers eax ebx ecx esi
(gdb) x/4dw &table
(gdb) stepi 2
(gdb) info registers edx edi
```

Compare your table's `ecx` with `table + 8` from the `p/x &table` line. If any value differs from your trace, find the instruction where your hand state first diverged.

**64-bit variant** (`lea64.asm`), which prints the text via an address:

```nasm
global _start
section .data
msg: db "LEA!", 10
len equ $ - msg
section .text
_start:
    mov rax, 1              ; write
    mov rdi, 1              ; stdout
    lea rsi, [rel msg]      ; address of the text
    mov rdx, len
    syscall
    mov rax, 60             ; exit
    mov rdi, 0
    syscall
```

```bash
nasm -f elf64 lea64.asm -o lea64.o
ld lea64.o -o lea64
./lea64
```

Predict that `LEA!` prints. Then change the `lea` line to `mov rsi, [rel msg]` and predict again: RSI now holds the first eight *bytes* as a number, with its low five bytes `4C 45 41 21 0A`, which is not a usable pointer. [Inference] Nothing is printed and `write` reports a bad-address error, but verify with `strace ./lea64` if it is installed, or inspect `rax` after the first `syscall` in GDB.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Name the two things the CPU does for `mov eax, [ebx+esi*4]`. Say which one `lea eax, [ebx+esi*4]` skips, and what ends up in the destination in each case.
>
> > [!check]- Answer & Why  
> > It (1) computes the effective address ebx + esi×4, then (2) reads memory at that address. `LEA` skips step 2. `MOV` leaves the *value stored there* in `eax`. `LEA` leaves the *address number itself*. The formula is identical, so only the mnemonic decides which result you get.

> [!question] 2. Discrimination  
> `ebx = 0x3000`, `ecx = 4`. The dword at `0x3010` is `0x55`, and the dword at `0x3014` is `0x66`. Give `eax` after each separate instruction:  
> (a) `mov eax, [ebx+ecx*4]` (b) `lea eax, [ebx+ecx*4]` (c) `mov eax, [ebx+ecx*4+4]` (d) `lea eax, [ebx+ecx*4+4]`
>
> > [!check]- Answer & Why  
> > The base formula is 0x3000 + 16 = 0x3010.
> >
> > - (a) `0x55`: reads 0x3010.
> > - (b) `0x3010`: the address.
> > - (c) `0x66`: EA is 0x3014, which is read.
> > - (d) `0x3014`: the address.
> >
> > Pairs (a)/(b) and (c)/(d) share a formula and differ only in value versus address.

> [!question] 3. Novel transfer  
> With `ebx = 3`, use only `lea` instructions (no multiply, no shift) to set `eax = 10*ebx + 7`. Give the final value, then write the 64-bit instruction that puts the address of label `buf` into `rdi`.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```nasm
> > lea eax, [ebx+ebx*4]    ; 3 + 3*4 = 15
> > lea eax, [eax+eax+7]    ; 15 + 15 + 7 = 37
> > ```
> >
> > Final value: `37` (10×3+7). The first LEA multiplies by 5, and the second doubles and adds the constant. For the pointer: `lea rdi, [rel buf]`. This is the same pattern as `lea rsi, [rel msg]` in the lab.

> [!question] 4. Spiral link (ch02.it02 operand sizes; ch01.it03 AT&T)  
> (a) Why does `mov [ebx+ecx*4+8], 5` need a `dword` specifier, while `lea eax, [ebx+ecx*4+8]` never does? (b) With `ebx = 0x100` and `ecx = 3`, translate `leal 8(%ebx,%ecx,4), %eax` to Intel and give `eax`.
>
> > [!check]- Answer & Why  
> > (a) Storing the immediate 5 into memory has no register to set the width, so the specifier tells the CPU how many bytes to write. `LEA` reads and writes no memory, and its destination register already fixes the result width.  
> > (b) `lea eax, [ebx+ecx*4+8]`, so `eax = 0x100 + 12 + 8 = 0x114`. Remember that AT&T puts the source first and moves the displacement outside the parentheses.

---

### Retention Anchors

- **Primitive:** brackets define a formula. `MOV` dereferences the result and `LEA` does not.
- **Causal edge:** formula → effective address (a number) → either "send to memory, get value" (`MOV`) or "stop, keep number" (`LEA`).
- **Arithmetic edge:** because LEA ignores whether the number is a pointer, `[x+x*4]` is ×5, `[a+b+k]` is a three-input add, and the destination is separate from both sources.
- **Limits:** scale is 1, 2, 4, or 8. The destination must be a register, and the source must be memory-form. LEA never faults on a bad address.
- **x86-64 idiom:** `lea rsi, [rel msg]` gets a label's address, whereas `mov rsi, [rel msg]` loads text bytes as a number.
- **AT&T:** `leal`/`leaq` with `disp(base,index,scale)`. The operand looks the same as `movl`'s, so the mnemonic carries the meaning.
- **Refuted:** "LEA reads memory" (`lea eax,[0]` survives where `mov eax,[0]` crashes). "LEA is only for variable addresses" (`lea eax,[ebx+ebx*4]` is ×5 on any number).
- **Next:** ch02.it05, widening moves (`MOVZX`, `MOVSX`, `MOVSXD`), which return to loading *values* from memory.
