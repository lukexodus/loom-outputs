## Reading x86-64: Registers, mov, lea, and Addressing

### Advance Organizer

**Goal.** By the end you can read a short sequence of x86-64 integer instructions written in Intel syntax and predict the final value of every register and every touched memory location, without running anything.

**What you already have.**

- *Memory as a byte-addressed array (ch00.it02):* memory is a long row of numbered byte slots, and a multi-byte value occupies consecutive addresses, low byte first (little-endian).
- *Registers and the fetch-decode-execute cycle (ch00.it04):* the CPU keeps a few values in tiny named storage slots called registers, and each instruction reads some of them, computes, and writes a result back.

**What you will learn.** Three things:

1. The 16 general-purpose registers and their names.
2. The memory operand `[base + index*scale + disp]`, which describes an address.
3. The difference between `mov` (copies a value) and `lea` (computes an address and keeps the address itself).

**When this applies.** Any time you read compiler output, a disassembly, or a debugger window. Only integer instructions are covered. Floating-point and SIMD registers are out of scope.

> [!question] Entry Prediction  
> Suppose register `rbx` holds `0x1000`. Memory holds four-byte numbers at consecutive addresses: `0x1000` holds 10, `0x1004` holds 20, and `0x1008` holds 30. Two instructions run:
>
> 
>
```
mov eax, DWORD PTR [rbx+4]
lea rdx, [rbx+4]
```
>
> What do you predict `eax` and `rdx` contain afterward? Write both before opening the answer.

> [!check]- Answer & Why  
> `eax = 20` and `rdx = 0x1004`. The brackets in `mov` mean "go to the address inside and read the bytes there", so it reads the four bytes at `0x1004`, which hold 20. `lea` uses the same bracket text, but it only does the address arithmetic `0x1000 + 4` and stores that result. It never visits memory. If you predicted `rdx = 20`, you made the central mistake of this unit: treating `lea` as a memory read.

---

### Conceptual Why + Worked Example

#### Concept 1: Registers have names, and one register has several widths

A register is a fixed-size slot inside the CPU. In 64-bit mode the general-purpose ones are 64 bits (8 bytes) wide. The same physical register can be named at several widths:

| 64-bit | 32-bit | 16-bit | 8-bit (low byte) |
| --- | --- | --- | --- |
| `rax` | `eax` | `ax` | `al` |
| `rbx` | `ebx` | `bx` | `bl` |
| `rcx` | `ecx` | `cx` | `cl` |
| `rdx` | `edx` | `dx` | `dl` |
| `rsi` | `esi` | `si` | `sil` |
| `rdi` | `edi` | `di` | `dil` |
| `r8`…`r15` | `r8d`…`r15d` | `r8w`…`r15w` | `r8b`…`r15b` |

The table has 14 rows' worth of registers. Two more, `rsp` and `rbp`, complete the set of 16, but they have special jobs introduced later, so **this unit never uses them**.

In **Intel syntax**, the destination comes first: `mov rax, rbx` means "copy `rbx` into `rax`". Read it as `rax = rbx`.

#### Concept 2: A memory operand is a recipe for an address

The general form is:

$$
\text{EA} = \text{base} + \text{index} \times \text{scale} + \text{disp}
$$

EA stands for *effective address*, the final byte address. Each part is optional.

- **base** and **index** are registers.
- **scale** is a constant that must be 1, 2, 4, or 8.
- **disp** (displacement) is a constant, possibly negative.

Why this shape? An array of elements that are each 4 bytes wide starts at some address (the base). Element number $i$ lives at `base + i*4`. The hardware computes that whole expression as part of a single instruction.

```mermaid
flowchart LR
  B["base register<br/>rbx = 0x1000"] --> SUM(("+"))
  I["index register<br/>rcx = 3"] --> M["multiply by scale<br/>x 4 = 12"] --> SUM
  D["displacement<br/>constant, here 0"] --> SUM
  SUM --> EA["effective address<br/>0x100C"]
  EA --> MOV["mov: go to memory at 0x100C<br/>and copy the bytes found there"]
  EA --> LEA["lea: stop here<br/>keep the number 0x100C itself"]
```

The diagram shows the key fork. Both instructions build the same effective address. `mov` then **dereferences** it (follows the address to the bytes stored there), while `lea` stops and keeps the address as a plain number.

> [!warning] Misconception to refute: "brackets are just math grouping"  
> In algebra, `(a + b*4)` only groups terms. In x86 Intel syntax, `[a + b*4]` means *the memory at that address*. With `mov`, the brackets trigger a memory access. With `lea`, the brackets only delimit the address expression, and no access happens. Never read `[...]` as "the value of the expression".

#### Concept 3: `mov` copies a value, `lea` computes an address

- `mov dst, src` copies `src` into `dst`. If either side is bracketed, bytes move to or from memory.
- `lea dst, [expr]` ("load effective address") writes the effective address number into `dst`. It reads and writes **no memory**.
- `add dst, src` computes `dst = dst + src`. It updates the status flags (zero, sign, carry, overflow) from the result. `lea` leaves all flags untouched.

Legal `mov` shapes: register←register, register←constant, register←memory, memory←register, memory←constant. **Memory←memory is not allowed** in one `mov`.

Operand size comes from a register operand (`eax` means 4 bytes, `rax` means 8). When no register fixes the size, you must say it: `mov DWORD PTR [rdx], 5` (`DWORD` = 4 bytes, `QWORD` = 8 bytes). NASM writes this as `dword [rdx]`, without `PTR`.

#### Worked example: tracing a five-instruction snippet

**Starting state.** `rbx = 0x1000`, `rcx = 3`, `rax = 0`, `rdx = 0`. Memory holds five 4-byte numbers:

| Address | `0x1000` | `0x1004` | `0x1008` | `0x100C` | `0x1010` |
| --- | --- | --- | --- | --- | --- |
| Value | 10 | 20 | 30 | 40 | 50 |

**Snippet and trace.** Follow each step's rationale.

| # | Instruction | Reasoning | Result |
| --- | --- | --- | --- |
| 1 | `mov eax, DWORD PTR [rbx+rcx*4]` | EA = `0x1000 + 3*4` = `0x100C`. `mov` dereferences: read 4 bytes there, which hold 40. Writing a 32-bit register also clears the upper 32 bits of `rax`. | `rax = 40` |
| 2 | `lea rdx, [rbx+rcx*4]` | Same EA, `0x100C`. `lea` keeps the address and reads nothing. | `rdx = 0x100C` |
| 3 | `add eax, 5` | Plain arithmetic on a register: 40 + 5. | `rax = 45` |
| 4 | `mov DWORD PTR [rdx], eax` | The destination is bracketed, so this is a store. EA is just `rdx = 0x100C`. Write the 4 bytes of 45 (`0x2D`) there, low byte first. | bytes at `0x100C`–`0x100F` are `2D 00 00 00` |
| 5 | `lea rdi, [rcx+rcx*2+1]` | EA = 3 + 3*2 + 1 = 10. No memory is involved. `lea` is being used purely as an arithmetic shortcut. | `rdi = 10` |

**Final state.** `rax = 45`, `rdx = 0x100C`, `rdi = 10`, and the number at `0x100C` is now 45 instead of 40. Nothing else in memory changed, including `0x1010`, which still holds 50.

Step 5 shows why `lea` is popular: one instruction computes `rcx*3 + 1` using the address-arithmetic hardware. It doesn't touch the flags, and the result is simply a number. Like all 64-bit arithmetic, it wraps around modulo $2^{64}$ if it overflows.

---

### Faded Example

Here the first two steps are solved for you and you complete the rest.

**Starting state.** `rbx = 0x2000`, `rsi = 2`, `rdi = 0`. Memory holds 8-byte numbers:

| Address | `0x2000` | `0x2008` | `0x2010` | `0x2018` | `0x2020` |
| --- | --- | --- | --- | --- | --- |
| Value | 100 | 200 | 300 | 400 | 500 |

| # | Instruction | Result |
| --- | --- | --- |
| 1 | `mov rax, QWORD PTR [rbx+rsi*8]` | EA = `0x2000 + 16` = `0x2010`, so `rax = 300` (solved) |
| 2 | `lea rdi, [rbx+rsi*8+8]` | EA = `0x2018`, so `rdi = 0x2018` (solved) |
| 3 | `mov rcx, QWORD PTR [rdi]` | ? |
| 4 | `add rax, rcx` | ? |
| 5 | `mov QWORD PTR [rdi], rax` | ? |

> [!question] Your turn  
> Fill in the results of steps 3–5. Then state the final values of `rax`, `rcx`, `rdi`, and the numbers at `0x2010` and `0x2018`.

> [!check]- Answer & Why
>
> - **Step 3:** `rdi` holds `0x2018`, and the brackets dereference it. `rcx = 400`.
> - **Step 4:** `rax = 300 + 400 = 700`.
> - **Step 5:** the bracketed destination makes this a store, so the 8 bytes at `0x2018` become 700.
>
> Final: `rax = 700`, `rcx = 400`, `rdi = 0x2018`, memory at `0x2018` = 700, and memory at `0x2010` is still 300. The common slip is changing `0x2010`: step 1 only *read* it, and no step stores there. Another is giving `rdi` a value of 400. `rdi` holds an address, and `mov rcx, [rdi]` is what turned that address into 400, in `rcx`.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Rule |
| --- | --- | --- |
| `mov [rax], [rbx]` | Illegal: one `mov` cannot go from memory to memory. | Go through a register: load, then store. |
| `lea rax, [rbx+rcx*3]` | Illegal: scale must be 1, 2, 4, or 8. | Use two instructions (see the Exit Check transfer). |
| `mov DWORD PTR [rdx], 5` vs `mov [rdx], 5` | The second is ambiguous because nothing says 1, 2, 4, or 8 bytes. | Name the size when no register supplies it. |
| Writing `eax` vs `ax` or `al` | Writing a **32-bit** register clears the upper half of the 64-bit register. Writing a 16-bit or 8-bit part leaves the other bits alone. | Track the full 64-bit register when you trace. |
| Reading `lea` as a load | You predict a memory value where the answer is an address. | Ask: "does this instruction have a bracketed *operand that it reads from or writes to*?" For `lea`, the answer is always no. |
| Scale applied to the wrong register | Only the **index** is scaled, never the base or the displacement. | `[rbx*4 + rcx]` is a different expression from `[rbx + rcx*4]`. |

Out of scope for this unit: other addressing forms (such as addressing relative to the program counter) and anything involving `rsp` or `rbp`.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> **Starting state.** `rbx = 0x3000`, `rcx = 1`, `rdx = 0`, `rsi = 0`, `rdi = 0`, `rax = 0`. Memory holds 4-byte numbers:
>
| Address | `0x3000` | `0x3004` | `0x3008` | `0x300C` |
| --- | --- | --- | --- | --- |
| Value | 7 | 9 | 11 | 13 |
>
> 
>
```
1  mov eax, DWORD PTR [rbx]
2  lea rsi, [rbx+rcx*4+4]
3  mov edx, DWORD PTR [rsi]
4  add eax, edx
5  lea rcx, [rcx+rcx*2]
6  mov DWORD PTR [rbx+rcx*4], eax
7  mov edi, DWORD PTR [rbx+4]
8  lea rax, [rax+rdi*2]
```
>
> Predict the final values of `rax`, `rcx`, `rdx`, `rsi`, `rdi`, and all four memory numbers.

> [!check]- Answer & Why
>
| Step | Effect |
| --- | --- |
| 1 | EA `0x3000`, read 7, so `rax = 7` |
| 2 | EA = `0x3000 + 4 + 4` = `0x3008`, so `rsi = 0x3008` (no read) |
| 3 | read at `0x3008`, so `rdx = 11` |
| 4 | `rax = 7 + 11 = 18` |
| 5 | `rcx = 1 + 1*2 = 3` |
| 6 | EA = `0x3000 + 3*4` = `0x300C`, store 18 there (overwrites 13) |
| 7 | EA `0x3004`, read 9, so `rdi = 9` |
| 8 | `rax = 18 + 9*2 = 36` |
>
> Final: `rax = 36`, `rcx = 3`, `rdx = 11`, `rsi = 0x3008`, `rdi = 9`. Memory: `0x3000` = 7, `0x3004` = 9, `0x3008` = 11, `0x300C` = 18.
>
> The two traps are step 2, where `rsi` is an address and not 11, and step 6, which replaces 13 at `0x300C`. Step 5 also changes `rcx`, so the address in step 6 uses the *new* value 3, not the original 1.

> [!question] Transfer  
> An array starts at the address in `rbx`, and each element is **12 bytes** wide. `rcx` holds the element number. Write instructions that put the address of element `rcx` into `rax`. Why can't it be done in one `lea`?

> [!check]- Answer & Why
>
> 
>
```
lea rdx, [rcx+rcx*2]     ; rdx = rcx * 3
lea rax, [rbx+rdx*4]     ; rax = rbx + (rcx*3)*4 = rbx + rcx*12
```
>
> The needed multiplier is 12, but the scale field only allows 1, 2, 4, or 8, and an address expression has just one index register. Splitting $12 = 3 \times 4$ lets two `lea`s build it: the first makes $\times 3$ from `index + index*2`, and the second supplies $\times 4$ as the scale. Neither instruction reads memory. The result is an address, ready to be used inside brackets by a later `mov`.

---

### Retention Anchors

**Decision triggers**

- See `[ ... ]` next to `mov`: memory is accessed (a read or a write, depending on which side the brackets are on).
- See `[ ... ]` next to `lea`: compute the address, keep the number, touch no memory.
- Need `x*3`, `x*5`, or `x*9` quickly: `lea r, [x+x*2]`, `[x+x*4]`, `[x+x*8]`.

**Invariants**

- Intel syntax: **destination first**.
- EA = base + index × scale + disp, and scale ∈ {1, 2, 4, 8}.
- Only the index is scaled.
- `mov` never moves memory to memory.
- A 32-bit register write clears the upper 32 bits. A write to a 16-bit or 8-bit part does not.
- `lea` does not change flags, and `add` does.

**Common error traps**

- Predicting a data value where `lea` produces an address.
- Forgetting that a later instruction sees the *updated* register value, as with `rcx` in step 5 above.
- Reading brackets as ordinary parentheses.

**Source to check against.** The Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 2 (instruction entries for `MOV`, `LEA`, and `ADD`) and Volume 1 (the chapter on operand addressing). I give no section numbers here, because I have not re-verified them: [Unverified] for any specific section number.
