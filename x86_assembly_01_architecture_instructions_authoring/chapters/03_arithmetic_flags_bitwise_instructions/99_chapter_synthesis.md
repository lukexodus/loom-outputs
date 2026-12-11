## Chapter 3 Synthesis: Arithmetic, Flags & Bitwise Instructions

[Unverified] **This label covers the whole sheet.** I ran the core code for the practice and transfer problems on an x86-64 machine, and the register values and flags matched. The diagram, the table and the general rules come from your unit anchors and my own synthesis. I did not check them against the processor manual, and the divide-fault follow-up was not run.

### Cross-Unit Mental Model Map

The one idea to start from: **a register holds a fixed number of bits.** Most of this chapter deals with what happens when a result doesn't fit, or when you work on the bits directly.

```mermaid
flowchart TD
    W["A register holds a fixed number of bits"]
    W --> AS["ADD / SUB / NEG: result may not fit"]
    AS --> CF["CF: unsigned carry or borrow"]
    AS --> OF["OF: signed overflow"]
    AS --> ZS["ZF and SF: describe the result"]
    FO["CMP / TEST: set flags, store nothing"] --> CF
    FO --> ZS
    CF --> CH["ADC / SBB: carry feeds the next piece"]
    KEEP["MOV / LEA / INC / DEC preserve CF"] -->|safe inside a chain| CH
    LOG["AND / OR / XOR / TEST force CF=0, OF=0"] -->|break a chain| CH
    LOG --> MASK["Masks: keep, clear, set, flip bits"]
    W --> SH["Shifts and rotates: move bits between positions"]
    SH -->|last bit out or wrapped| CF
    SH --> SDIV["SAR plus bias: signed divide by 2^k"]
    W --> MUL["MUL / one-operand IMUL: double-width product"]
    MUL --> PAIR["High:low pair such as EDX:EAX"]
    PAIR --> DIV["DIV / IDIV: the pair is the dividend"]
    PREP["Narrow dividend: zero EDX, or CDQ if signed"] --> DIV
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if swapped |
| --- | --- | --- | --- |
| **CF** vs **OF** | Data is unsigned | Data is signed | You miss a real overflow or report a false one |
| `ADD` vs `ADC` | First piece of a number | Every later piece | `ADD` drops the carry; `ADC` first picks up an old CF |
| `ADD r,1` vs `INC r` | You need CF from this step | You need CF from an earlier step kept | `INC` leaves CF stale |
| `SUB` vs `CMP` | You need the difference | You only need to compare | `SUB` overwrites your value |
| `AND` vs `TEST` | You want to change the value | You only want to check bits | `AND` destroys the other bits |
| `IMUL r, r/m` vs one-operand `MUL`/`IMUL` | Same-width result is enough | You need the full product | The high half is lost |
| `xor edx,edx` + `DIV` vs `CDQ` + `IDIV` | Unsigned, dividend fits in EAX | Signed, dividend fits in EAX | Wrong quotient or divide fault |
| `SHR` vs `SAR` | Unsigned right shift | Signed right shift | The sign is lost, or a large unsigned value gets 1s filled in |
| `SAR k` vs `IDIV` by 2^k | You want rounding down | You want rounding toward zero | Off by one on some negative values |
| `SHL`/`SHR` vs `ROL`/`ROR` | Bits may be discarded | Every bit must survive | Data is lost, or unwanted bits wrap around |
| `NOT` vs `NEG` | Flip every bit, keep flags | Compute 0 − x | Result differs by 1 (for the same input) |

### Interleaved Practice Set

**Before you start**, check that you can say what CF, OF, ZF and SF each mean, and that EDX:EAX means "EDX is the high 32 bits, EAX is the low 32 bits". A **limb** is one register-sized piece of a bigger number. The problems go roughly from simpler to harder. Write your answer down before opening each one.

> [!question] Problem 1: Follow the flags
>
> 
>
```nasm
mov  eax, 0x7FFFFFFF
mov  ebx, 0xFFFFFFFF
add  eax, ebx
inc  eax
inc  eax
test eax, eax
```
>
> Give CF, ZF, SF and OF after the `add`, after the second `inc`, and after the `test`.

> [!check]- Answer & Why
>
| After | EAX | CF | ZF | SF | OF |
| --- | --- | --- | --- | --- | --- |
| `add` | `0x7FFFFFFE` | 1 | 0 | 0 | 0 |
| second `inc` | `0x80000000` | 1 | 0 | 1 | 1 |
| `test` | `0x80000000` | 0 | 0 | 1 | 0 |
>
> - `add` carries out of bit 31, so CF=1. The operands have different signs, so OF=0.
> - `inc` preserves CF, so that 1 still comes from the `add`. The second `inc` crosses from the largest positive value to the most negative, so OF=1.
> - `test` clears CF and OF and describes EAX through ZF and SF.

> [!question] Problem 2: The careful programmer's bug  
> The goal is unsigned `(100000 × 100000) / 1000`.
>
> 
>
```nasm
mov eax, 100000
mov ebx, 100000
mov ecx, 1000
mul ebx
xor edx, edx     ; "always clear EDX before div"
div ecx
```
>
> What ends up in EAX? Fix the code. Then say what the fixed code does if ECX is 2.

> [!check]- Answer & Why
>
> - The product is 10,000,000,000, which needs more than 32 bits. After `mul`, EDX=2 and EAX holds the low half, 1,410,065,408.
> - `xor edx, edx` throws away the high half, so EAX ends up as **1,410,065** instead of 10,000,000.
> - **Fix:** delete the `xor`. `mul` has already set up EDX:EAX as the dividend.
> - **With ECX=2:** the quotient would be 5,000,000,000, which doesn't fit in EAX. Since EDX (2) ≥ divisor (2), you get a divide error (`SIGFPE` on Linux).
>
> The better rule is "**know what is in EDX**", not "always clear it".

> [!question] Problem 3: Four answers from −17  
> Each snippet starts with `mov eax, -17`. Predict the result as a signed number.
>
> - **A:** `sar eax, 3`
> - **B:** `cdq` / `mov ecx, 8` / `idiv ecx` (give EAX and EDX)
> - **C:** `mov edx, eax` / `sar edx, 31` / `shr edx, 29` / `add eax, edx` / `sar eax, 3`
> - **D:** `and eax, 7`

> [!check]- Answer & Why
>
> - **A: −3.** `SAR` rounds down, and −2.125 rounds down to −3.
> - **B: EAX=−2, EDX=−1.** `IDIV` rounds toward zero, and the remainder takes the dividend's sign.
> - **C: −2.** The bias adds 7 to negative inputs, giving −10, and `sar` by 3 then gives −2. This matches `IDIV`.
> - **D: 7.** This is the remainder that pairs with **A**, since −17 = (−3 × 8) + 7. It is not the `IDIV` remainder.

> [!question] Problem 4: Negating a two-limb number  
> EDX:EAX holds a 64-bit signed value. Two people write a negation:
>
> 
>
```nasm
; Version P          ; Version Q
neg eax              ; neg eax
adc edx, 0           ; neg edx
neg edx
```
>
> Trace both for EDX=0, EAX=5. Then find a kind of input where Q happens to be right.

> [!check]- Answer & Why  
> **P:** `neg eax` gives `0xFFFFFFFB` with CF=1. `adc edx, 0` makes EDX=1, and `neg edx` gives `0xFFFFFFFF`. The result is `FFFFFFFF_FFFFFFFB`, which is −5. Correct.
>
> **Q:** EDX stays 0 after `neg edx`, giving `00000000_FFFFFFFB`, a large positive number. Wrong.
>
> **Q is right when the low limb is 0.** Then `neg eax` leaves CF=0, so there is no borrow to pass up. A test that only used such values would miss the bug.

### Novel Transfer Challenge

> [!question] A function with no branches  
> A **branch** is a jump that chooses which code runs next. This code makes a choice without one. `a` is in EAX and `b` is in EBX, both unsigned.
>
> 
>
```nasm
sub eax, ebx
sbb edx, edx
and eax, edx
add eax, ebx
```
>
> 1. What can EDX be after line 2? Work this out first.
> 2. Trace (a=3, b=10) and (a=10, b=3). What does the function compute?
> 3. Someone inserts `test eax, eax` after line 1 "to check the difference". What changes?
> 4. Does it work for signed inputs a=−1, b=1?

> [!check]- Answer & Why
>
> 1. `sbb edx, edx` computes EDX − EDX − CF, which is −CF. So EDX is either **0** or **`0xFFFFFFFF`**, a ready-made mask. The old value of EDX doesn't matter.
> 2. For **(3, 10)**, `sub` borrows, so CF=1 and the mask is all ones. `and` keeps `a − b`, and adding `b` gives **3**. For **(10, 3)**, there is no borrow, so the mask is 0. `and` gives 0, and adding `b` gives **3**. It computes the **unsigned minimum**.
> 3. `test` forces CF=0, so the mask is always 0 and the function **always returns b**. For (3, 10) it returns 10.
> 4. **No.** −1 is the bit pattern `0xFFFFFFFF`, the largest unsigned value, so the code returns 1. The signed minimum is −1. CF answers the unsigned question only.
>
> **The chain of ideas:** `SUB` records "a < b" in CF, `SBB` turns CF into a mask, `AND` keeps or removes the difference, and `ADD` rebuilds the answer.

**Checkpoint before moving on:** without looking, explain why Problem 2 and Transfer part 3 both fail. [Inference] If you can say what value one instruction left behind and which later instruction destroyed it, you have the main thread of this chapter. If not, revisit the MUL/DIV unit for Problem 2, or the ADC/SBB and logic units for part 3.
