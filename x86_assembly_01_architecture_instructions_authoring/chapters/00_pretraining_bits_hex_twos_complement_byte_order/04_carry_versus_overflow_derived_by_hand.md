## Carry versus Overflow, Derived by Hand

### Advance Organizer

**Goal.** For any $n$-bit addition or subtraction, answer two *separate* yes/no questions: did an **unsigned carry/borrow** occur, and did a **signed overflow** occur? You will do this with pencil and a bit pattern. No processor, register, or flag is needed yet.

**Where this applies.** Whenever a result is stored in a fixed width (byte, word, dword, qword) and you must judge whether it is still the *true* answer.

**Refreshers.**

- *Wraparound* (ch00.it02): an $n$-bit result is kept mod $2^n$, and the carry-out bit is discarded.
- *Two's complement* (ch00.it03): the top bit has weight $-2^{n-1}$, so one bit pattern has an unsigned reading and a signed reading.

**The two ranges for width $n$:**

| Width | Unsigned range | Signed range |
| --- | --- | --- |
| 8 bits | $0 \ldots 255$ | $-128 \ldots 127$ |
| 16 bits | $0 \ldots 65535$ | $-32768 \ldots 32767$ |
| $n$ bits | $0 \ldots 2^n-1$ | $-2^{n-1} \ldots 2^{n-1}-1$ |

**Terms, defined now.**

- **True result:** the answer you would get using ordinary, unlimited integers, with no wrapping.
- **Unsigned carry** (for addition) or **borrow** (for subtraction): the true result, read unsigned, falls *outside* $0 \ldots 2^n-1$.
- **Signed overflow:** the true result, read signed, falls *outside* $-2^{n-1} \ldots 2^{n-1}-1$.

> [!question] Entry Prediction  
> Take 8-bit patterns and add them with wraparound. For each sum, guess two things: (a) is the unsigned answer wrong (too big for 0–255)? (b) is the signed answer wrong (too big or small for −128…127)?
>
> 1. `0xFF + 0x01`
> 2. `0x7F + 0x01`
>
> Many people expect both sums to be "wrong in the same way." Decide before opening the answer.
>
> > [!check]- Answer & Why
> >
> > 1. `0xFF + 0x01`: unsigned $255+1=256$ is **out** of range (carry yes). Signed $-1+1=0$ is **in** range (overflow no).
> > 2. `0x7F + 0x01`: unsigned $127+1=128$ is **in** range (carry no). Signed $127+1=128$ is **out** of the signed range (overflow yes).
> >
> > Each sum fails exactly one of the two readings. The two events ask about two different rulers, so they can disagree.

### Conceptual Why + Worked Example

**Why the steps work.** The same bit pattern is a point on two different number lines. Reading it unsigned places it on $0 \ldots 2^n-1$. Reading it signed places it on $-2^{n-1} \ldots 2^{n-1}-1$. The wrapped $n$-bit result is always correct *mod $2^n$*. But "is it the true answer?" is asked once per reading, and the two readings have different edges. That is why carry and overflow are independent.

```mermaid
flowchart TD
  A["Fix the width n"] --> B["Compute the TRUE result with unlimited integers"]
  B --> C{"Unsigned reading: true result outside 0 to 2^n - 1 ?"}
  B --> D{"Signed reading: true result outside -2^(n-1) to 2^(n-1) - 1 ?"}
  C -->|yes| E["Carry (add) or Borrow (subtract)"]
  C -->|no| F["No carry"]
  D -->|yes| G["Signed overflow"]
  D -->|no| H["No overflow"]
```

The two branches never feed each other. That is the structural core of the unit.

**Two hand shortcuts** (so you need not convert to decimal every time):

1. **Carry (add):** add the bit patterns in binary. If the sum needs an extra $(n+1)$-th bit, that carry-out of the MSB (most significant bit, the leftmost) is the unsigned carry. **Borrow (subtract $a-b$):** it occurred exactly when $a < b$ read unsigned.
2. **Overflow (add):** if both operands have the *same* MSB and the result's MSB is *opposite*, overflow occurred. Two positives cannot sum to a negative, and two negatives cannot sum to a positive. **Overflow (subtract $a-b$):** if the operands have *different* MSBs and the result's MSB differs from $a$'s, overflow occurred.

#### Worked example: four 8-bit additions

| # | Operands (hex) | Binary column sum | 9th bit (carry-out) | Wrapped result | Unsigned true | Signed true |
| --- | --- | --- | --- | --- | --- | --- |
| A | `3A + 25` | `0011 1010 + 0010 0101` = `0 0101 1111` | 0 | `5F` | $58+37=95$ | $58+37=95$ |
| B | `FF + 01` | `1111 1111 + 0000 0001` = `1 0000 0000` | **1** | `00` | $255+1=256$ | $-1+1=0$ |
| C | `7F + 01` | `0111 1111 + 0000 0001` = `0 1000 0000` | 0 | `80` | $127+1=128$ | $127+1=128$ |
| D | `80 + 80` | `1000 0000 + 1000 0000` = `1 0000 0000` | **1** | `00` | $128+128=256$ | $-128-128=-256$ |

Now apply each test with its reason:

| # | Carry? (unsigned true outside 0–255?) | Overflow? (signed true outside −128…127?) | Sign-bit shortcut agrees? |
| --- | --- | --- | --- |
| A | No (95) | No (95) | MSBs `0,0` → result MSB `0`: same, no overflow |
| B | **Yes** (256) | No (0) | MSBs `1,0`: different, so overflow is impossible |
| C | No (128) | **Yes** (128 > 127) | MSBs `0,0` → result MSB `1`: flipped, overflow |
| D | **Yes** (256) | **Yes** (−256 < −128) | MSBs `1,1` → result MSB `0`: flipped, overflow |

**Refuting the misconceptions with this table.**

- *"Carry and overflow are the same event."* Rows B and C each have exactly one of them.
- *"If one happened, the other did too."* B is carry without overflow. C is overflow without carry. A has neither and D has both, so all four combinations occur.

#### Worked subtraction (8-bit)

- `00 - 01` wraps to `FF`. Unsigned: $0 < 1$, so **borrow yes**. Signed: $0-1=-1$ is in range, so **overflow no**. The shortcut agrees: MSBs are `0,0`, the same, so no overflow.
- `80 - 01` wraps to `7F`. Unsigned: $128 \ge 1$, so **no borrow**. Signed: $-128-1=-129$ is below $-128$, so **overflow yes**. The shortcut agrees: MSBs are `1,0` (different), and the result MSB `0` differs from $a$'s `1`.

**Optional self-check in your VM terminal.** Predict the three printed values (wrapped result, carry, overflow) before running:

```bash
python3 - <<'EOF'
n = 8; a = 0x7F; b = 0x01
sg = lambda v: v - (1 << n) if v >> (n - 1) else v     # signed reading
print(hex((a + b) % (1 << n)),
      a + b > (1 << n) - 1,
      not (-(1 << (n - 1)) <= sg(a) + sg(b) <= (1 << (n - 1)) - 1))
EOF
```

### Faded Example

**Task 1 (add).** 8-bit: `C8 + 64`. Steps 1–2 are done for you.

1. Binary: `1100 1000 + 0110 0100`.
2. Column sum: `1 0010 1100`.
3. Carry-out (9th bit)? ___ Wrapped result (hex)? ___
4. Unsigned true result and verdict? ___
5. Signed readings of each operand and signed true result and verdict? ___
6. Sign-bit shortcut check? ___

> [!question] Fill in steps 3–6, then open the answer.
>
> > [!check]- Answer & Why  
> > 3. 9th bit is `1`, so carry-out yes. The wrapped result is the low 8 bits, `0010 1100` = `0x2C`.  
> > 4. $200+100=300 > 255$, so **carry yes**. This matches the carry-out.  
> > 5. `C8` has MSB 1, so it reads $200-256=-56$. `64` reads $+100$. The true signed sum is $44$, within $-128\ldots127$, so **overflow no**. The wrapped `0x2C` is $44$ signed, so the signed answer is still right.  
> > 6. MSBs are `1,0` (different), and operands of different sign can never overflow when added. So no overflow, consistent with step 5.

**Task 2 (subtract).** 8-bit: `50 - B0`. Step 1 is done: wrapped result $= (0x50-0xB0) \bmod 256$.

1. Wrapped result: `0x50 - 0xB0 = -0x60`, and $256-0x60=$ `0xA0`.
2. Unsigned: is $a<b$? ___ Borrow? ___
3. Signed readings and true signed difference? ___ Overflow? ___
4. Subtraction sign shortcut? ___

> [!question] Fill in steps 2–4, then open the answer.
>
> > [!check]- Answer & Why  
> > 2. $80 < 176$, so **borrow yes**. The true unsigned result is $-96$, below 0.  
> > 3. `B0` reads $176-256=-80$, so the true signed difference is $80-(-80)=160 > 127$: **overflow yes**. The wrapped `0xA0` reads as $-96$ signed, which is wrong. The true answer was $+160$.  
> > 4. MSBs are `0` and `1` (different), and the result MSB `1` differs from $a$'s `0`: overflow. Borrow and overflow both occurred here, but they were decided independently.

### Boundary Conditions & Failure Modes

| Trap | Why it fails | Correct move |
| --- | --- | --- |
| Judging by the result's sign bit alone ("`0x80` looks negative, so overflow") | `7F + 01` overflows, but `FF + 81` gives `80` with no overflow ($-1+(-127)=-128$ fits) | Compare the *operand* MSBs to the result MSB |
| Testing carry with the wrong width | Verdicts are relative to $n$. In 32-bit dwords, `FFFFFFFF + 1` carries. In 64-bit qwords, `00000000FFFFFFFF + 1` does not, because $2^{32}$ fits | Fix $n$ first, always |
| Asking "is the answer wrong?" without naming a reading | Carry only matters if the data is unsigned, overflow only if it is signed. The bits are the same either way | State which reading the data has |
| Applying the "negate and add" trick to subtraction | $-(-128)$ is $-128$ again in 8 bits, so the trick misjudges `00 - 80` | Use the dedicated subtract rules above |

**x86-32 versus x86-64 note.** A 32-bit routine typically works in dwords ($n=32$) and a 64-bit routine in qwords ($n=64$). The rules do not change, only $n$ does. The same operand values can carry in one width and not in the other. Later units will show the processor reporting these two answers separately for you.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> 16-bit words: compute `7FFF + 7FFF`. Give the wrapped result in hex, then decide carry and overflow with a reason for each. Then do `0000 - 0001` in 16 bits and decide borrow and overflow.
>
> > [!check]- Answer & Why  
> > **Add:** $32767+32767=65534$. In binary the sum is `0 FFFE`, so the 17th bit is 0. The wrapped result is `0xFFFE`. Unsigned $65534 \le 65535$, so **no carry**. Signed true $65534 > 32767$, so **overflow yes**. The shortcut agrees: MSBs `0,0` give result MSB `1`.  
> > **Subtract:** wrapped result is `0xFFFF`. Unsigned $0<1$, so **borrow yes**. Signed $0-1=-1$ is in range, so **overflow no**. Operand MSBs are both 0, which cannot overflow.

> [!question] Transfer: a new width  
> Use **4-bit** values (a nibble, which we reuse as a tiny width). Unsigned range is 0–15 and signed range is −8…7. Compute `9 + 9` (hex digits). Does it carry? Does it overflow? Then find one 4-bit addition with **carry but no overflow**.
>
> > [!check]- Answer & Why  
> > `1001 + 1001 = 1 0010`, so wrapped `0x2`, carry-out 1: **carry yes** ($9+9=18>15$). Signed: `1001` reads $-7$, so the true sum is $-14 < -8$: **overflow yes** (MSBs `1,1`, result MSB `0`).  
> > A carry-without-overflow example: `F + 1` gives `1 0000`. Unsigned 16 > 15 so carry yes. Signed $-1+1=0$ fits so overflow no (MSBs differ). The method works unchanged at any width because it uses only $n$ and the two ranges.

### Retention Anchors

**Decision triggers**

- Start with "what is $n$?" and "which reading does this data have?"
- Carry/borrow asks about the **unsigned** range. Overflow asks about the **signed** range.
- Add: carry = 9th bit (the carry-out of the MSB). Overflow = same-sign operands, opposite-sign result.
- Subtract $a-b$: borrow = $a<b$ unsigned. Overflow = different-sign operands, result sign $\ne$ $a$'s sign.

**Invariants**

- The wrapped $n$-bit result is always correct mod $2^n$. Only the *meaning* can be wrong.
- All four carry/overflow combinations occur, so neither implies the other.
- Operands of different sign never overflow on addition. Operands of the same sign never overflow on subtraction.

**Common error traps**

- Reading the result's sign bit in isolation.
- Forgetting that the verdict changes with width.
- Treating "carry" and "overflow" as synonyms.
