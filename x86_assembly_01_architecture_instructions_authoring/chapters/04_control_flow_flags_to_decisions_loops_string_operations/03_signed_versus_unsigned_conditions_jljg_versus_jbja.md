## Signed versus Unsigned Conditions: JL/JG versus JB/JA

### Advance Organizer

**Where this fits.** Chapter 4 turns flags into decisions. Unit ch04.it02 showed that a `Jcc` ("jump if condition") reads flags that already exist, then either jumps or falls through to the next instruction. It also showed that `CMP a, b` computes `a - b`, keeps the flags, and discards the result. Today's question is which of the four flags a "less than" jump should read.

**Two refreshers.**

- (ch00.it04) **Carry (CF)** means the true result fell outside the *unsigned* range. **Overflow (OF)** means it fell outside the *signed* range.
- (ch03.it01) `SUB` and `CMP` set CF, ZF, SF, and OF identically. Only `SUB` also stores the result.

**The problem.** The same bit pattern is a different number depending on how you read it: `0x80` is 128 unsigned and −128 signed. So "is `a` less than `b`?" has two different true answers for one `CMP`. x86 provides one family of jumps per reading. This unit covers single compare-and-jump decisions only. Structured code such as if/else and loops is the next unit's job.

*Default assumption:* hand traces use 8-bit `AL` because 8-bit values are easy to check by hand. The 32- and 64-bit versions apply the same rules at wider widths.

> [!question] Entry Prediction  
> `AL = 0x7F`, and the program runs `cmp al, 0x80`. Before reading on, commit to answers for these:
>
> 1. Read both bytes as **unsigned** (0..255). Is `AL` smaller than `0x80`?
> 2. Read both bytes as **signed** (−128..+127). Is `AL` smaller than `0x80`?
> 3. Can one single "jump if less" instruction be correct for both readings?

> [!check]- Answer & Why
>
> 1. Yes. Unsigned, 127 < 128.
> 2. No. Signed, `0x80` is −128, and 127 > −128.
> 3. No. The two readings give opposite answers for the same bytes, so the CPU needs two different conditions. The rest of this unit finds which flags each one reads.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one ring, two cut points

Picture all 256 byte patterns on a clock face, counting up clockwise from `0x00` at the top. An **unsigned** reader cuts the ring at the top, between `0xFF` and `0x00`, and reads 0..255. A **signed** reader cuts the ring at the bottom, between `0x7F` and `0x80`, and reads −128..+127. Crossing the top seam while subtracting is a borrow (CF). Crossing the bottom seam is a signed overflow (OF).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 370" role="img" font-family="monospace" font-size="12" fill="currentColor">  
 <title>(svg_diagram) Ring of 256 byte patterns: the unsigned seam sits between 0xFF and 0x00 (CF); the signed seam sits between 0x7F and 0x80 (OF)</title>  
 <circle cx="230" cy="190" r="110" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="230" y1="80" x2="230" y2="50" stroke="currentColor" stroke-width="4" />  
 <text x="230" y="38" text-anchor="middle">unsigned seam: FF | 00 (CF)</text>  
 <line x1="230" y1="300" x2="230" y2="330" stroke="currentColor" stroke-width="4" stroke-dasharray="6 3" />  
 <text x="230" y="348" text-anchor="middle">signed seam: 7F | 80 (OF)</text>  
 <text x="222" y="100" text-anchor="end">FF</text>  
 <text x="238" y="100">00</text>  
 <text x="222" y="288" text-anchor="end">80</text>  
 <text x="238" y="288">7F</text>  
 <text x="175" y="170" text-anchor="middle">80..FF</text>  
 <text x="175" y="188" text-anchor="middle">u 128..255</text>  
 <text x="175" y="206" text-anchor="middle">s -128..-1</text>  
 <text x="285" y="170" text-anchor="middle">00..7F</text>  
 <text x="285" y="188" text-anchor="middle">u 0..127</text>  
 <text x="285" y="206" text-anchor="middle">s 0..+127</text>  
 <text x="230" y="244" text-anchor="middle">up = clockwise</text>  
</svg>

#### Representational: the four landmark bytes

| Byte | Unsigned reading | Signed reading |
| --- | --- | --- |
| `0x00` | 0 | 0 |
| `0x7F` | 127 | +127 |
| `0x80` | 128 | −128 |
| `0xFF` | 255 | −1 |

Going from `0x7F` to `0x80`, the unsigned value moves smoothly from 127 to 128. The signed value falls off a cliff from +127 to −128. Going from `0xFF` to `0x00`, the unsigned value wraps from 255 to 0, while the signed value moves smoothly from −1 to 0. Each reading is smooth where the other has its seam.

#### Worked Example 1: `cmp al, 0x80` with `AL = 0x7F`

1. **True differences.** Unsigned: 127 − 128 = −1. Signed: +127 − (−128) = +255. The CPU keeps only the wrapped byte, `0xFF`, and `CMP` then discards it.
2. **CF.** The unsigned true result −1 is below 0, so a borrow occurred and **CF = 1**.
3. **OF.** The signed true result +255 is outside −128..+127, so **OF = 1**. The subtraction hand test agrees. The operands have different signs (+ and −), and the result's sign (`0xFF` is negative) differs from the first operand's sign.
4. **SF and ZF.** The top bit of `0xFF` is 1, so **SF = 1**. The result is nonzero, so **ZF = 0**.
5. **Flag state:** CF=1, ZF=0, SF=1, OF=1.

Now apply the conditions from the table in the next part. `JB` reads CF=1, so it is taken. `JL` needs SF≠OF, but 1 = 1, so it is **not taken**. `JA` needs CF=0, so it is not taken. `JG` needs ZF=0 and SF=OF, so it is taken. Both families were correct for their own reading.

#### Abstract: the eight conditions

| Reading | Jcc (same-opcode aliases) | Jumps when | Flags read | After `cmp a, b` means |
| --- | --- | --- | --- | --- |
| Unsigned | `JB` (`JC`, `JNAE`) | CF=1 | CF | a < b |
| Unsigned | `JBE` (`JNA`) | CF=1 or ZF=1 | CF, ZF | a ≤ b |
| Unsigned | `JA` (`JNBE`) | CF=0 and ZF=0 | CF, ZF | a > b |
| Unsigned | `JAE` (`JNC`, `JNB`) | CF=0 | CF | a ≥ b |
| Signed | `JL` (`JNGE`) | SF≠OF | SF, OF | a < b |
| Signed | `JLE` (`JNG`) | ZF=1 or SF≠OF | ZF, SF, OF | a ≤ b |
| Signed | `JG` (`JNLE`) | ZF=0 and SF=OF | ZF, SF, OF | a > b |
| Signed | `JGE` (`JNL`) | SF=OF | SF, OF | a ≥ b |

Letter code: **B/A = below/above** (unsigned), **L/G = less/greater** (signed). `JE`/`JNE` read only ZF, so they are correct under both readings.

```mermaid
flowchart LR
  C["cmp a, b<br/>computes a - b, keeps flags"] --> F["CF  ZF  SF  OF"]
  F -->|"data is unsigned"| U["JB JBE JA JAE<br/>read CF, ZF"]
  F -->|"data is signed"| S["JL JLE JG JGE<br/>read SF, OF, ZF"]
  T["Type of the data<br/>(lives in your spec, not in the CPU)"] -.->|"you choose"| U
  T -.->|"you choose"| S
```

#### Faded Example 1 (half-filled)

`AL = 0xFF`, `cmp al, 0x01`. **Given:** the true unsigned difference is 255 − 1 = 254, the true signed difference is −1 − 1 = −2, and the wrapped byte is `0xFE`. **Your turn:** derive CF, OF, SF, and ZF, then decide `JB`, `JL`, `JA`, and `JG`.

> [!question] Faded Step  
> Fill in CF, ZF, SF, OF and the four jump outcomes (T/F).

> [!check]- Answer & Why  
> CF=0 (254 is not below 0, so no borrow), OF=0 (−2 fits in −128..+127), SF=1 (`0xFE` has its top bit set), ZF=0.  
> `JB` F, `JL` T (SF≠OF), `JA` T, `JG` F.  
> The families disagree because unsigned 255 > 1 while signed −1 < 1. The different top bits are the warning sign.

#### Faded Example 2 (only the instruction given)

`AL = 0x05`, `cmp al, 0xFB`.

> [!question] Faded Step  
> State the unsigned and signed relations first, then flags, then `JB`, `JL`, `JA`, `JG`.

> [!check]- Answer & Why  
> Unsigned: 5 < 251. Signed: 5 > −5 (`0xFB` is −5).  
> The wrapped result is `0x05 − 0xFB = 0x0A`. CF=1 (5 < 251, so a borrow), OF=0 (5 − (−5) = 10 fits), SF=0, ZF=0.  
> `JB` T, `JL` F (SF=OF=0), `JA` F, `JG` T.  
> Same shape as Worked Example 1 (small positive against a top-bit-set byte), with different flags but the same pair of opposite verdicts.

#### Predict-Run-Compare Lab (local Linux VM)

> [!question] Predict Before Running  
> `probe64.asm` below ends with exit status 1 if the jump is taken and 0 if it falls through. With `AL=0x7F` and `cmp al, 0x80`, predict the status for each of `jb`, `jl`, `ja`, `jg`.

> [!check]- Answer & Why  
> `jb` → 1, `jl` → 0, `ja` → 0, `jg` → 1. This follows from Worked Example 1 (CF=1, ZF=0, SF=1, OF=1). If your runs differ, retrace the flags before suspecting the tools.

```nasm
; probe64.asm: x86-64 Linux. A probe, not a pattern to imitate.
global _start
section .text
_start:
    mov  al, 0x7F
    cmp  al, 0x80
    jb   taken            ; swap this line: jb / jl / ja / jg
    mov  edi, 0           ; reached only when the jump falls through
    jmp  quit
taken:
    mov  edi, 1           ; reached only when the jump is taken
quit:
    mov  eax, 60          ; exit (x86-64 syscall 60), status in RDI
    syscall
```

```nasm
; probe32.asm: x86-32 Linux (same logic, int 0x80 interface)
global _start
section .text
_start:
    mov  al, 0x7F
    cmp  al, 0x80
    jb   taken            ; swap: jb / jl / ja / jg
    mov  ebx, 0
    jmp  quit
taken:
    mov  ebx, 1
quit:
    mov  eax, 1           ; exit (x86-32 syscall 1), status in EBX
    int  0x80
```

```bash
nasm -f elf64 probe64.asm -o probe64.o && ld probe64.o -o probe64 && ./probe64; echo $?
nasm -f elf32 probe32.asm -o probe32.o && ld -m elf_i386 probe32.o -o probe32 && ./probe32; echo $?
objdump -d -M intel probe64        # compare the first byte of each jcc: jb=72, ja=77, jl=7c, jg=7f
gdb -q ./probe64
```

Inside GDB, run these commands in order:

```text
set disassembly-flavor intel
starti
stepi
stepi
p $eflags
x/i $pc
```

After the two `stepi` commands, `mov` and `cmp` have both executed, and `x/i $pc` shows the `jb` about to run. In the `$eflags` list, look for CF, SF, and OF set and ZF clear. Ignore PF and AF, because none of the eight conditions read them. The different first bytes in `objdump` (`72` versus `7c`) show that `JB` and `JL` are different opcodes, not alternate spellings.

### First-Principles Mechanism & Misconceptions

#### Why these flag formulas

Every condition asks one question: is the true difference d = a − b negative, zero, or positive? The CPU stores only the wrapped n-bit result, and each flag recovers part of the truth.

- **Zero.** ZF=1 exactly when d = 0, under either reading.
- **Unsigned.** Reading a and b as 0..2ⁿ−1, d < 0 exactly when the subtraction needs a borrow. So CF=1 alone means a < b. Add ZF for "or equal" and invert for "above".
- **Signed.** The wrapped sign bit SF equals the true sign of d only when OF=0. When OF=1, the wrapped result landed on the far side of the signed seam, so the true sign is the *opposite* of SF.

| OF | SF | True sign of d | a < b (signed)? |
| --- | --- | --- | --- |
| 0 | 1 | negative | yes |
| 0 | 0 | non-negative | no |
| 1 | 1 | positive (wrapped negative by mistake) | no |
| 1 | 0 | negative (wrapped positive by mistake) | yes |

The "yes" rows are exactly SF≠OF. That is why `JL` reads **both** flags.

#### Misconception 1: "JL and JB are synonyms for 'less than'"

> [!question] Predict  
> For `AL=0x7F`, `cmp al, 0x80`, a student says "both are *jump if less*, so `jb` and `jl` do the same thing." How many of the two are taken?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** Exactly one: `jb` is taken (CF=1) and `jl` is not (SF=OF=1). You can watch it in the lab by swapping the mnemonic.  
> **Repair.** `JB` answers "below" for numbers on the unsigned reading, and `JL` answers "less" for numbers on the signed reading. The names are not interchangeable, and neither is better. Choose by the data's type.

#### Misconception 2: "JL depends only on the sign flag"

> [!question] Predict  
> Two cases: (a) `AL=0x7F`, `cmp al, 0x80` gives SF=1. (b) `AL=0x80`, `cmp al, 0x01` gives SF=0. If `JL` just meant "SF is set", which case would take `jl`? Check against the signed truth.

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** The SF-only story predicts (a) taken and (b) not taken. The signed truth is the opposite. In (a), +127 > −128, so `jl` is correctly not taken (SF=1, OF=1). In (b), −128 < 1, so `jl` is correctly taken (SF=0, OF=1 because −128 − 1 = −129 overflows).  
> **Repair.** `JL` is "SF differs from OF". OF flags the cases where SF lies. Use `JS`/`JNS` only when you truly want the sign bit of a result, not an ordering between two operands.

### Contrasting Cases

#### Three examples and one equality

| # | `AL`, imm | Unsigned / signed truth | CF ZF SF OF | `JB` | `JL` | `JA` | `JG` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `0x7F`, `0x80` | u: 127<128 · s: +127>−128 | 1 0 1 1 | T | F | F | T |
| 2 | `0x80`, `0x01` | u: 128>1 · s: −128<1 | 0 0 0 1 | F | T | T | F |
| 3 | `0x03`, `0x0A` | u: 3<10 · s: 3<10 | 1 0 1 0 | T | T | F | F |
| 4 | `0x05`, `0x05` | equal | 0 1 0 0 | F | F | F | F |

In case 4, `JE`, `JBE`, `JAE`, `JLE`, and `JGE` are all taken. In every row, the one `CMP` is identical for both families. Only the jump you pick changes.

**Diagnostic shortcut.** The families can disagree only when the two operands have different top bits (cases 1 and 2). When the top bits match (cases 3 and 4), signed and unsigned ordering coincide.

**Non-example: `JS` is not "signed less".** After case 1, `js` would be taken (SF=1), but the signed relation is +127 > −128. After case 2, `js` would not be taken (SF=0), but −128 < 1. `JS` reports the top bit of the wrapped result, which is a different question from an ordering.

#### Same CMP, different Jcc: choose by data type

| What the bits represent | Family | Why |
| --- | --- | --- |
| Byte counts, lengths, sizes, addresses | Unsigned (`JB`/`JA`) | They cannot be negative. `0xFFFFFFF0` is a huge size, not −16. |
| Raw bytes and character codes (e.g., `cmp al, 'z'`) | Unsigned | Byte `0xC3` is above `'z'` (0x7A), not negative. |
| Balances, temperatures, differences, C `int` | Signed (`JL`/`JG`) | Negative values carry meaning, and ordering must respect them. |
| Equal / not equal only | `JE`/`JNE` | ZF alone, so no choice is needed. |

A compiler makes the same choice from the declared C type (`unsigned` versus `int`). In hand-written assembly, you make it from the specification.

#### x86-32 versus x86-64: the width decides what "sign" means

The eight conditions, the flag bit meanings, and the opcodes are the same in both modes. What changes is the operand width of the `CMP`: the flags describe the *top bit of that width*.

| Code (x86-64) | Wrapped result | CF | ZF | SF | OF | `JL` | `JB` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `mov eax, 0xFFFFFFFF` then `cmp eax, 0` | `0xFFFFFFFF` | 0 | 0 | 1 | 0 | T (−1 < 0) | F |
| same, then `cmp rax, 0` | `0x00000000FFFFFFFF` | 0 | 0 | 0 | 0 | F (+4294967295) | F |

In x86-64, writing `EAX` zero-extends into `RAX`. So `RAX` holds +4294967295 as a 64-bit signed value, while `EAX` alone is −1. On x86-32 only the first row exists, because there is no `RAX`. Match the compare width to the width of your data.

#### AT&T (GAS) lens

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `cmp eax, ebx` | `cmp %ebx, %eax` |
| `cmp al, 0x80` | `cmpb $0x80, %al` |
| `jl target` | `jl target` |

AT&T lists the source first, so the *second* operand is the one being compared. `cmp %ebx, %eax` computes `eax - ebx`, and `jl` is taken when `eax < ebx`, exactly as in Intel. Reading it as "ebx versus eax" flips every signed and unsigned verdict.

#### Windows x64 contrast

The eight conditions belong to the instruction set, not to an ABI, so Windows x64 behaves identically. What can differ is the width the compiler chooses. C `long` is 32-bit on Windows x64 and 64-bit on Linux x86-64, so equivalent source can compile to `cmp eax, …` on one and `cmp rax, …` on the other. As the table above showed, the width changes which bit counts as the sign.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: which flags does each of `JB`, `JA`, `JL`, `JG` read? In one sentence, why does `JL` need OF?

> [!check]- Answer & Why  
> `JB`: CF. `JA`: CF and ZF. `JL`: SF and OF. `JG`: ZF, SF, and OF.  
> SF is the sign of the *wrapped* result and equals the true sign of a − b only when OF=0. When OF=1 it is the opposite, so "true negative" is SF≠OF.

> [!question] 2. Discrimination  
> Choose `JB/JA` or `JL/JG` for each: (a) a 32-bit file length in `EAX` against a 32-bit limit in `EBX`; (b) a signed 32-bit temperature difference in `EAX` against 0; (c) a byte in `AL` against the character `'z'`.

> [!check]- Answer & Why  
> (a) Unsigned: lengths cannot be negative, and a length ≥ 2³¹ must still be "large".  
> (b) Signed: negative differences matter and must sort below zero.  
> (c) Unsigned: bytes are 0..255, and a byte such as `0xC3` is above `'z'`, not negative.  
> The type of the data decides, never the `CMP`.

> [!question] 3. Novel transfer  
> (a) x86-32: `EAX = 0x7FFFFFFF`, then `cmp eax, -1`. Derive CF, ZF, SF, OF and the outcomes of `JB`, `JL`, `JA`, `JG`.  
> (b) x86-64: the same value is in `RAX` (`0x000000007FFFFFFF`), and the code runs `cmp rax, -1`. Do the four outcomes change? Do the flags?

> [!check]- Answer & Why  
> (a) The immediate is `0xFFFFFFFF`. Unsigned: 2147483647 < 4294967295, so CF=1. Signed: +2147483647 − (−1) = +2147483648, which is out of range, so OF=1. The wrapped result is `0x80000000`, so SF=1 and ZF=0. `JB` T, `JL` F (SF=OF), `JA` F, `JG` T. This is Worked Example 1 widened to 32 bits.  
> (b) In 64 bits, +2147483648 fits in the signed range, so OF=0, and the result `0x0000000080000000` has SF=0. CF is still 1 (the unsigned value is far below `0xFFFF…FFFF`) and ZF=0. The four outcomes are unchanged (`JB` T, `JL` F, `JA` F, `JG` T), but SF and OF changed from 1,1 to 0,0. Different flags can still lead to the same verdict.

> [!question] 4. Spiral link (ch00.it04 and ch03.it01)  
> `mov al, 0x80`, then `sub al, 0x7F`, then `jl L`. Derive CF and OF with the carry/overflow tests, give the final `AL` and SF, and say whether the jump is taken. Why can `jl` be taken when the stored result is positive?

> [!check]- Answer & Why  
> `AL` becomes `0x01`. Unsigned: 128 − 127 = 1 fits, so CF=0. Signed: −128 − 127 = −255 is out of range, so OF=1. SF=0 (`0x01`) and ZF=0.  
> SF≠OF, so `jl` **is** taken. The stored result `0x01` is the wrong sign because the subtraction crossed the signed seam. `SUB` sets the same flags as `CMP` and then also overwrites `AL`.

### Retention Anchors

- **Primitives:** one `CMP` leaves CF, ZF, SF, OF. Unsigned jumps `JB/JBE/JA/JAE` read CF and ZF. Signed jumps `JL/JLE/JG/JGE` read SF, OF, and ZF.
- **Causal edges:**
  - CF = crossed the unsigned seam (borrow).
  - OF = crossed the signed seam.
  - `JL` = SF≠OF because OF flips SF's meaning when it lies.
  - Different top bits on the operands are the only way the two families can disagree.
  - The data's type, not the `CMP`, selects the family.
- **Refuted misconceptions:**
  - `JL` and `JB` are not synonyms. Same flags, opposite verdicts in cases 1 and 2.
  - `JL` is not "SF set". `JS` reports the top bit of the result, not an ordering.
- **Width reminder:** the flags describe the top bit of the `CMP`'s operand width (`cmp eax,…` versus `cmp rax,…`).
