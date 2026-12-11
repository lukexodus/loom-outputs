## Widening Moves: MOVZX, MOVSX, and MOVSXD

### Advance Organizer

**Goal:** Given a narrow value in memory (a byte or word, or a dword in x86-64) and what it *means* (unsigned or signed), pick the instruction that widens it into a bigger register, then predict every bit of the result by hand.

**You already own:**

- Two's complement, where the same bit pattern has a signed and an unsigned reading (ch00.it03).
- Registers as overlapping windows (AL ⊂ AX ⊂ EAX ⊂ RAX; ch01.it02).
- `[brackets]` that read memory, with the operand size taken from a register or an explicit `byte`/`word`/`dword` (ch02.it02).

**This procedure applies whenever** a narrow element (`char`, `uint8_t`, `int16_t`, a `dd` entry headed for 64-bit math) must become a full register value. Typical cases are array elements, struct fields, and bytes of a string.

**New in this unit:** `MOVZX`, `MOVSX`, and `MOVSXD` (x86-64 only). Their AT&T spellings are `movzbl`, `movsbl`, `movslq`, and so on.

> [!question] Entry Prediction  
> A data byte `0xF6` sits at label `val`. The programmer knows it is a *signed* temperature, −10. The code needs it in the 32-bit register EAX.
>
> 1. Does `mov eax, bl` assemble, assuming `bl` holds that byte? Does `mov eax, byte [val]`?
> 2. If some instruction widens the byte correctly, what hex value is in EAX? Would your answer change if the byte meant "unsigned 246"?
>
> Commit to answers before expanding.
>
> > [!check]- Answer & Why
> >
> > 1. Neither is the widening you want. `mov` copies bits between operands of the *same* size, and EAX (32 bits) disagrees with BL (8 bits), so the assembler rejects `mov eax, bl`. `mov eax, byte [val]` fails for the same reason, because the stated size contradicts the register. `MOV` never decides how to fill the missing 24 bits, and that decision is the whole subject of this unit.
> > 2. Signed −10 gives `0xFFFFFFF6`. Unsigned 246 gives `0x000000F6`. Same byte, two different 32-bit registers. The *meaning* of the data picks the instruction. The bits alone cannot.

### Conceptual Why + Worked Example

#### Concrete first: one byte, two fillings

Take the byte `0xF6`:

| Bit position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 0 |

- **Unsigned reading:** $128+64+32+16+4+2 = 246$.
- **Signed reading:** the MSB has weight $-128$, so the value is $-128+118 = -10$.

Widening to 32 bits adds 24 new high bits, and what they hold decides which value the register means:

- **Zero extension** fills them with 0, giving `0x000000F6`. The unsigned reading of the whole register is 246, the same number as before.
- **Sign extension** copies the old MSB (bit 7) into all 24 new bits, giving `0xFFFFFFF6`. The signed reading of the whole register is $2^{32}-10$ with the top bit set, which is −10, the same number as before.

Each fill *preserves the value under one reading*. Zero extension of a signed byte would turn −10 into 246, and sign extension of an unsigned byte would turn 246 into −10. Neither is a bug in the CPU. It is the wrong instruction for the data's meaning.

The two fills agree only when bit 7 is 0 (for example `0x0A`, or `0x7F`), so "they give the same value for any byte" is false. They diverge for every byte from `0x80` to `0xFF`.

#### Decision procedure

```mermaid
flowchart TD
    A["Narrow element in memory"] --> B{"What does the data mean?"}
    B -->|"unsigned: counts, byte codes, uint8/uint16"| C["MOVZX dest, byte/word [mem]"]
    B -->|"signed: int8/int16, temperatures, deltas"| D{"Source width?"}
    D -->|"byte or word"| E["MOVSX dest, byte/word [mem]"]
    D -->|"dword, x86-64 only"| F["MOVSXD r64, dword [mem]"]
    B -->|"unsigned dword to qword"| G["No MOVZX form exists: see ch02.it06"]
```

#### Syntax lens: Intel versus AT&T

AT&T names *both* sizes in the mnemonic: first the source letter, then the destination letter.

| Intent | Intel (NASM) | AT&T (GAS) |
| --- | --- | --- |
| byte → 32, unsigned | `movzx eax, byte [esi]` | `movzbl (%esi), %eax` |
| byte → 32, signed | `movsx eax, byte [esi]` | `movsbl (%esi), %eax` |
| word → 32, unsigned | `movzx eax, word [esi]` | `movzwl (%esi), %eax` |
| word → 32, signed | `movsx eax, word [esi]` | `movswl (%esi), %eax` |
| byte → 64, unsigned | `movzx rax, byte [rsi]` | `movzbq (%rsi), %rax` |
| byte → 64, signed | `movsx rax, byte [rsi]` | `movsbq (%rsi), %rax` |
| dword → 64, signed | `movsxd rax, dword [rsi]` | `movslq (%rsi), %rax` |

#### Worked example (x86-32)

Each line below is annotated with *why* that instruction was chosen. Save it as `widen32.asm`:

```nasm
global _start

section .data
bytes   db 0xF6, 0x0A          ; bytes[0] = 0xF6, bytes[1] = 0x0A
words   dw 0xFFF6              ; little-endian image in memory: F6 FF

section .text
_start:
    movzx eax, byte [bytes]    ; treat 0xF6 as unsigned 246: fill with 0s
    movsx ebx, byte [bytes]    ; treat 0xF6 as signed -10: copy bit 7
    movzx ecx, byte [bytes+1]  ; 0x0A: bit 7 is 0, so zero-extend...
    movsx edx, byte [bytes+1]  ; ...and sign-extend must agree
    movzx edi, word [words]    ; 16-bit source, unsigned reading
    movsx ebp, word [words]    ; 16-bit source, signed reading
done:
    mov eax, 1                 ; exit(0), via int 0x80
    mov ebx, 0
    int 0x80
```

**Hand-predicted registers at `done`.** These are predictions, not tool output:

| Register | Instruction | Source bits | Result | Reason |
| --- | --- | --- | --- | --- |
| EAX | `movzx … byte` | `F6` | `0x000000F6` | 24 zero bits added |
| EBX | `movsx … byte` | `F6` (bit 7 = 1) | `0xFFFFFFF6` | 24 copies of 1 |
| ECX | `movzx … byte` | `0A` | `0x0000000A` | zero fill |
| EDX | `movsx … byte` | `0A` (bit 7 = 0) | `0x0000000A` | copies of 0 equal zero fill |
| EDI | `movzx … word` | `FFF6` | `0x0000FFF6` | 16 zero bits added |
| EBP | `movsx … word` | `FFF6` (bit 15 = 1) | `0xFFFFFFF6` | 16 copies of 1 |

Note that EBX and EBP are identical even though one source was a byte and the other a word. Both sources meant −10, and sign extension preserves it. EAX and EDI differ (246 versus 65526) because zero extension preserves a *different* number.

**Run and compare:**

```bash
nasm -f elf32 widen32.asm -o widen32.o
ld -m elf_i386 widen32.o -o widen32
objdump -d -M intel widen32
gdb -q ./widen32
```

Inside GDB:

```
set disassembly-flavor intel
break *done
run
info registers eax ebx ecx edx edi ebp
```

In the `objdump` listing, look at the encoded bytes. The `movzx` forms begin with `0f b6` (byte source) or `0f b7` (word source). The `movsx` forms begin with `0f be` or `0f bf`. Check this on your own binary. It is one more way to see that these are four different machine instructions, not one instruction with options.

#### x86-32 versus x86-64

| Topic | x86-32 | x86-64 |
| --- | --- | --- |
| `movzx`/`movsx` from byte or word | to 16- or 32-bit destinations | also to 64-bit (`movsx rax, byte [rsi]`) |
| dword → qword | not needed: a dword is already full register width | `movsxd rax, dword [rsi]` for signed data |
| Memory form | absolute `[bytes]` | `[rel bytes]` or an address in a register |

This unit always names the full destination width we want. How narrower 32-bit destinations behave in 64-bit mode is the next unit's subject (ch02.it06).

### Faded Example

An x86-64 routine reads one element from each of three arrays. The extending mnemonic is blanked out on each line. Choose it from the *meaning* given in the comment, then fill in the register values at `done`.

```nasm
global _start

section .data
temps   db -5, 12, 0x80        ; int8_t temperatures (signed)
counts  db 200, 7              ; uint8_t counters (unsigned)
deltas  dd -1000, 70000, -2    ; int32_t offsets (signed)

section .text
_start:
    lea  rsi, [rel temps]
    lea  rdi, [rel counts]
    lea  r8,  [rel deltas]
    mov  rbx, 1                ; index 1, held as a full 64-bit value
    ____ rax, byte  [rsi+2]    ; step 1: temps[2]
    ____ rcx, byte  [rdi]      ; step 2: counts[0]
    ____ rdx, dword [r8]       ; step 3: deltas[0]
    ____ r9,  dword [r8+rbx*4] ; step 4: deltas[1]
done:
    mov  rax, 60               ; exit(0), via syscall
    mov  rdi, 0
    syscall
```

> [!question] Fill in  
> For each of the four steps, name the instruction (Intel and AT&T) and give the full 64-bit hex value of the destination at `done`. Hint for step 3: $2^{32}-1000 = \texttt{0xFFFFFC18}$ as a dword. Hint for step 4: $70000 = \texttt{0x11170}$.
>
> > [!check]- Answer & Why
> >
> > | Step | Instruction | AT&T | Source bits | Result |
> > | --- | --- | --- | --- | --- |
> > | 1 | `movsx rax, byte [rsi+2]` | `movsbq 2(%rsi), %rax` | `80` (−128) | `0xFFFFFFFFFFFFFF80` |
> > | 2 | `movzx rcx, byte [rdi]` | `movzbq (%rdi), %rcx` | `C8` (200) | `0x00000000000000C8` |
> > | 3 | `movsxd rdx, dword [r8]` | `movslq (%r8), %rdx` | `FFFFFC18` (−1000) | `0xFFFFFFFFFFFFFC18` |
> > | 4 | `movsxd r9, dword [r8+rbx*4]` | `movslq (%r8,%rbx,4), %r9` | `00011170` (+70000) | `0x0000000000011170` |
> >
> > **Why:**
> >
> > - Step 1: `temps` is declared signed, and `0x80` has bit 7 set, so sign extension copies 1s and keeps −128. Zero extension would silently change it to +128.
> > - Step 2: `counts` is unsigned, so 200 must not become −56. Use `MOVZX`.
> > - Steps 3 and 4: both are signed dwords going to 64 bits, so `MOVSXD`. There is no `movsx` byte/word shortcut for this width, and `MOVZX` has no dword-source form.
> > - Step 4 shows the two ideas combine independently. The element address uses scale 4 (a dword is 4 bytes), and the widening is chosen by the data's meaning. A *positive* signed value happens to look the same as a zero-extended one, which is why the sign of the data matters.
> > - Check with `gdb`: `break *done`, `run`, `p/x $rax $rcx $rdx $r9`.
> >
> > Build with `nasm -f elf64 faded64.asm -o faded64.o && ld faded64.o -o faded64`.

### Boundary Conditions & Failure Modes

**Where the procedure breaks or is rejected:**

- **Same-size or narrowing moves.** `movzx eax, ebx` and `movsx eax, ebx` are invalid, because the source must be narrower than the destination (byte or word source). `movsxd` is the dword-source form, and only in x86-64.
- **Missing size.** `movzx eax, [bytes]` is ambiguous. The register EAX does not say how many bytes to read, so you must write `byte` or `word`.
- **Immediate sources.** `movzx eax, 0xF6` is invalid. Widening applies to registers and memory. For a constant, load the constant at the destination width.
- **In-place widening is valid.** `movzx eax, al` and `movsx eax, al` widen a value already in a register.

**Wrong-instruction failures (the code assembles and gives the wrong answer):**

- **`movzx` on signed data** turns −10 into 246. Later signed logic sees a positive number.
- **`movsx` on unsigned data** turns a byte like 200 into a negative number.
- **Skipping the widening.** Writing `mov al, [bytes]` replaces only the AL window and leaves the other bits of EAX holding whatever earlier code left there, so the register is not cleanly `0x000000F6`. How such partial writes behave is formalized in ch02.it06. For now, the rule is that whenever you want a full-width value from a narrow element, widen it with `movzx`/`movsx` rather than loading into AL.

**Misconception refuted: "`MOV` widens automatically."** Because `mov` requires matching sizes, `mov eax, bl` is rejected rather than quietly widened. Widening has *two* correct answers, so the choice must come from you.

**Windows x64 contrast.** The widening instructions are the same on Windows. Two ABI facts change *which* one you need:

- In Windows x64's LLP64 model, a C `long` is 32 bits, while on Linux x86-64 (LP64) it is 64 bits. A `long` array element on Windows needs `movsxd` before use as a 64-bit index. On Linux x86-64 it is already a qword.
- Neither the System V AMD64 nor the Windows x64 ABI promises clean upper bits for a `char`/`short` argument. A callee that needs a full-width value should widen it itself.

Plain `char` is signed in GCC and MSVC on x86, so loading a plain `char` normally calls for `movsx`, while `unsigned char` calls for `movzx`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (x86-32 hand trace)  
> Given:
>
> 
>
```nasm
section .data
d   db 0x7F, 0x80, 0xFF
section .text
    movsx eax, byte [d]
    movzx ebx, byte [d+1]
    movsx ecx, byte [d+2]
    movzx edx, byte [d+2]
```
>
> Give EAX, EBX, ECX, and EDX in hex. Then write the AT&T form of the last line. Finally, state in one sentence why the first and second bytes make a good test of "sign and zero extension give the same value for any byte."
>
> > [!check]- Answer & Why
> >
> > - EAX = `0x0000007F`. Bit 7 of `7F` is 0, so sign extension copies 0s.
> > - EBX = `0x00000080`. `movzx` always fills with 0s, even though bit 7 is 1.
> > - ECX = `0xFFFFFFFF`. Bit 7 of `FF` is 1 and is copied 24 times, which is −1.
> > - EDX = `0x000000FF`. The same byte `FF` widened with a zero fill is 255.
> > - AT&T: `movzbl d+2, %edx` (absolute symbol form).
> >
> > `7F` and `80` are the boundary pair: the largest byte with bit 7 = 0 and the smallest with bit 7 = 1. The two extensions agree only for bytes up to `0x7F` and differ for `0x80`–`0xFF`.

> [!question] Problem 2 (transfer, new context)  
> **(a)** On x86-32, a `uint16_t`/`int16_t` slot `x` contains `0x8001`. Write the single instruction that loads it into ECX *as a signed value*, and give ECX in hex and in decimal.
>
> **(b)** On x86-64, `rsi` points to an array of 4-byte elements, and a signed `int` index at `[idx]` holds −1 (`0xFFFFFFFF`). The program wants the address of element −1, which is `rsi - 4`. Write the load of the index that makes the scaled address `[rsi + rax*4]` correct. Then explain what address would result if the index were instead treated as the unsigned value 4,294,967,295.
>
> > [!check]- Answer & Why  
> > **(a)** `movsx ecx, word [x]`. Bit 15 is 1, so the upper 16 bits become `FFFF`, giving ECX = `0xFFFF8001`. Signed value: $\texttt{0x8001} - 2^{16} = 32769 - 65536 = -32767$. Using `movzx` would give `0x00008001` = 32769, the wrong number for signed data.
> >
> > **(b)** `movsxd rax, dword [idx]` gives RAX = `0xFFFFFFFFFFFFFFFF` = −1, so `[rsi + rax*4]` is `rsi - 4`, the intended address. If the index were treated as 4,294,967,295 (`0x00000000FFFFFFFF`), the scaled offset would be $4294967295 \times 4 = 17179869180$ bytes, a wild address roughly 16 GiB past the array. The signed index must be sign-extended to 64 bits *before* it takes part in 64-bit address arithmetic.

### Retention Anchors

**Decision triggers**

- "Narrow thing → bigger register" → ask *signed or unsigned?* before picking an instruction.
- Unsigned (`uint8_t`, byte codes, counters) → `MOVZX`. Signed (`int8_t`, `int16_t`, plain `char`) → `MOVSX`.
- Signed **dword → qword** (x86-64 only) → `MOVSXD`. There is no `MOVZX` for a dword source.
- AT&T: read it as `mov` + **s**ource letter + **d**estination letter: `movsbl` = sign-extend byte to long.

**Invariants**

- Zero extension preserves the *unsigned* value. Sign extension preserves the *signed* value.
- The two fills differ exactly when the source MSB is 1 (bytes `0x80`–`0xFF`, words `0x8000`–`0xFFFF`).
- The destination register names the width of the result. The `byte`/`word`/`dword` keyword names the width of the source.

**Error traps**

- `mov eax, bl` does not widen. It is rejected as a size mismatch.
- Writing a signed element with `movzx` (or an unsigned one with `movsx`) assembles fine and fails only later, as a wrong number.
- Leaving a narrow element in AL or AX and then using EAX or RAX leaves the other bits uncontrolled.
- A signed 32-bit index used in a 64-bit address needs `movsxd` first.
- Predict, then run: write the expected hex for each destination before GDB shows it, and investigate every mismatch.

**Next:** ch02.it06 formalizes what a write to a narrow or 32-bit register does to the rest of the register in each mode.
