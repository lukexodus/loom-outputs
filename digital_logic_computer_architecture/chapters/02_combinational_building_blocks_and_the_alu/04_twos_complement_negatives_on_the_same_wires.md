## Two's Complement: Negatives on the Same Wires

### Advance Organizer

**Goal.** By the end you can read a 4-bit pattern two ways, negate a number, and tell from the top bits whether a signed sum came out wrong.

**Prerequisite refresher (ch02.it03).** A ripple-carry adder is a chain of full adders that adds two bit patterns column by column from the right, passing each carry to the left.

**Two words for this unit:**

- **Unsigned** reading: the pattern stands for zero or a positive number. This is the binary place value from ch00.it01.
- **Signed** reading: the pattern may stand for a negative number. The standard scheme is called **two's complement**.

**When this applies.** Use it whenever a fixed number of bits must hold negative values. The adder circuit does not change. Only your interpretation of the bits changes.

> [!question] Entry Prediction  
> Suppose you guess that the leftmost bit of `1011` is a minus sign, and the other bits `011` are the size. That makes it $-3$.
>
> Feed `1011` and `0011` (which is $+3$) into your 4-bit ripple-carry adder. If the guess is right, the result should be `0000`. What actually comes out?

> [!check]- Answer & Why  
> The adder produces `1110`, not `0000`.
>
> Column by column from the right: $1+1$ gives 0 carry 1, then $1+1+1$ gives 1 carry 1, then $0+0+1$ gives 1 carry 0, then $1+0$ gives 1.
>
> So on this adder, `1011` does not behave like $-3$. The top bit is **not** a minus sign stuck onto an ordinary number. The next section shows what `1011` really is.

### Conceptual Why + Worked Example

#### 1. Start with a wheel

Four bits give $2^4 = 16$ patterns. Place them around a circle in counting order. Adding 1 means moving one step clockwise. After `1111` you arrive back at `0000`, because the adder's 4 result bits cannot hold 16.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 560" width="100%" style="max-width:520px" role="img">  
<title>16-position number wheel (svg_diagram)</title>  
<g fill="currentColor" font-family="monospace" font-size="14" text-anchor="middle">  
<text x="260" y="24">16-position number wheel (svg_diagram)</text>  
<text x="260" y="157">0</text><text x="309" y="167">1</text><text x="351" y="195">2</text><text x="378" y="236">3</text><text x="388" y="285">4</text><text x="378" y="334">5</text><text x="351" y="376">6</text><text x="309" y="403">7</text><text x="260" y="413">8</text><text x="211" y="403">9</text><text x="170" y="376">10</text><text x="142" y="334">11</text><text x="132" y="285">12</text><text x="142" y="236">13</text><text x="170" y="195">14</text><text x="211" y="167">15</text>  
<g font-weight="bold">  
<text x="260" y="119">0000</text><text x="324" y="132">0001</text><text x="377" y="168">0010</text><text x="413" y="222">0011</text><text x="426" y="285">0100</text><text x="413" y="349">0101</text><text x="377" y="402">0110</text><text x="324" y="438">0111</text><text x="260" y="451">1000</text><text x="196" y="438">1001</text><text x="143" y="402">1010</text><text x="107" y="349">1011</text><text x="94" y="285">1100</text><text x="107" y="222">1101</text><text x="143" y="168">1110</text><text x="196" y="132">1111</text>  
</g>  
<text x="260" y="79">0</text><text x="339" y="95">+1</text><text x="406" y="139">+2</text><text x="450" y="206">+3</text><text x="466" y="285">+4</text><text x="450" y="364">+5</text><text x="406" y="431">+6</text><text x="339" y="475">+7</text>  
<g fill="`#d9480f`"><text x="260" y="491">−8</text><text x="181" y="475">−7</text><text x="114" y="431">−6</text><text x="70" y="364">−5</text><text x="54" y="285">−4</text><text x="70" y="206">−3</text><text x="114" y="139">−2</text><text x="181" y="95">−1</text></g>  
<text x="260" y="262">inner: unsigned</text>  
<text x="260" y="282">outer: signed</text>  
<text x="260" y="306">+1 = clockwise</text>  
<text x="260" y="52">unsigned seam: 15 | 0</text>  
<text x="260" y="530" fill="`#d9480f`">signed seam: +7 | −8</text>  
</g>  
<line x1="238" y1="172" x2="216" y2="60" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="282" y1="388" x2="304" y2="501" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="5 4" />  
</svg>

The signed reading keeps the same patterns and the same clockwise stepping. It only **relabels the left half** as negative. So `1111`, one step before zero, is $-1$.

A **seam** is a place where stepping by 1 makes the value jump instead of changing by 1. Each reading has its own seam.

#### 2. The top bit has a negative weight

The **most significant bit** (the top bit) counts as $-8$ instead of $+8$. The other weights stay the same.

| Pattern `1011` | bit 3 | bit 2 | bit 1 | bit 0 | Total |
| --- | --- | --- | --- | --- | --- |
| Bit value | 1 | 0 | 1 | 1 |  |
| Unsigned weights | $8$ | $4$ | $2$ | $1$ | $8+2+1 = 11$ |
| Signed weights | $-8$ | $4$ | $2$ | $1$ | $-8+2+1 = -5$ |

So `1011` is $-5$. The lower bits `011` add $+3$ **upward from** $-8$. They are not the size of the negative number.

In general, for bits $b_3 b_2 b_1 b_0$:

$$
\text{signed value} = -8b_3 + 4b_2 + 2b_1 + b_0
$$

A top bit of 1 still tells you the number is negative, so it is often called the **sign bit**. But it carries a weight, like every other bit.

#### 3. Why the same adder works

Compare the two readings of one pattern. They are either equal (top bit 0) or exactly 16 apart (top bit 1), because $+8$ became $-8$.

The adder's **carry-out**, the carry leaving the leftmost full adder, is worth 16. When you keep only 4 result bits, you drop multiples of 16. On the wheel, 16 steps is one full turn, which lands you where you started.

So the 4 kept bits are correct for either reading, **as long as the true answer fits in that reading's range**.

#### 4. Negating: invert, then add one

To **negate** a number means to turn $x$ into $-x$. The recipe is to flip every bit (apply NOT to each one), then add 1.

**Worked example: negate $+5$.**

| Step | Pattern | Why |
| --- | --- | --- |
| Start | `0101` | This is $+5$. |
| Invert every bit | `1010` | Each column of `0101` + `1010` now holds exactly one 1. |
| (Check that sum) | `1111` | No carries occur, and `1111` is $-1$. So inverted $x$ equals $-1 - x$. |
| Add 1 | `1011` | $(-1 - x) + 1 = -x$. |

The result `1011` is $-5$, matching section 2. Now `0101` + `1011` gives `0000` with a carry-out of 1. The kept bits are zero, as $5 + (-5)$ should be.

The same recipe turns $-5$ back into $+5$: invert `1011` to get `0100`, then add 1 to get `0101`.

#### 5. Carry-out and signed overflow are different questions

**Signed overflow** means the true signed answer lies outside $-8$ to $+7$, so the 4 kept bits read as the wrong number. The two numbers being added are called the **operands**.

**Worked trace A: $(-2) + (-3)$, which is `1110` + `1101`.**

| Column | a | b | carry in | sum bit | carry out |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 1 | 1 | 1 | 1 | **1** |

The kept bits are `1011`, which is $-5$. **There is a carry-out, and the signed answer is correct.**

**Worked trace B: $5 + 4$, which is `0101` + `0100`.**

| Column | a | b | carry in | sum bit | carry out |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | **0** |

The kept bits are `1001`, which is $-7$. **There is no carry-out, and the signed answer is wrong.** Stepping 4 clockwise from $+5$ crossed the signed seam.

All four combinations can happen:

| Addition | Signed meaning | Carry-out | Kept bits read as | Signed overflow? |
| --- | --- | --- | --- | --- |
| `0010` + `0011` | $2 + 3$ | 0 | $5$ | No |
| `1110` + `1101` | $-2 + (-3)$ | 1 | $-5$ | No |
| `0101` + `0100` | $5 + 4$ | 0 | $-7$ | **Yes** |
| `1010` + `1011` | $-6 + (-5)$ | 1 | $+5$ | **Yes** |

#### The overflow rule, and why it holds

**Signed overflow happens exactly when both operands have the same top bit and the result's top bit is different.**

- Two operands with top bit 0 have a true sum from 0 to 14. If it passes 7, the pattern lands in `1000` to `1110`, which reads as negative.
- Two operands with top bit 1 have a true sum from $-16$ to $-2$. If it drops below $-8$, the pattern lands in `0000` to `0111`, which reads as zero or positive.
- One of each gives a true sum from $-8$ to $+6$. That always fits.

```mermaid
flowchart TD
    A["Add two 4-bit patterns"] --> B{"Which reading?"}
    B -->|Unsigned| C{"Carry-out is 1?"}
    C -->|Yes| D["Wrong: true sum is above 15"]
    C -->|No| E["Result is correct"]
    B -->|Signed| F{"Operand top bits equal?"}
    F -->|No| G["Result is correct"]
    F -->|Yes| H{"Result top bit matches them?"}
    H -->|Yes| G
    H -->|No| I["Signed overflow: result is wrong"]
```

### Faded Example

> [!question] Fill in the blanks  
> **Part A: negate $+6$.**
>
> 1. Start: `0110`
> 2. Invert every bit: `____`
> 3. Add 1: `____`
> 4. Check with signed weights: `____`
>
> **Part B: add `1100` + `1011`.**
>
> 1. Signed operands: `____` and `____`
> 2. Carry-out and 4 kept bits: `____` and `____`
> 3. Signed reading of the kept bits: `____`
> 4. Compare the three top bits. Signed overflow? `____`
> 5. Unsigned reading: is the 4-bit result correct? `____`

> [!check]- Answer & Why  
> **Part A.** Invert to get `1001`, then add 1 to get `1010`. The check is $-8 + 2 = -6$. Inverting gives $-1 - 6 = -7$, and adding 1 gives $-6$.
>
> **Part B.**
>
> 1. The operands are $-4$ and $-5$.
> 2. The carry-out is 1 and the kept bits are `0111`.
> 3. The kept bits read as $+7$.
> 4. Yes, overflow. Both operands have top bit 1 and the result has top bit 0. The true answer, $-9$, is below $-8$.
> 5. No. Unsigned, this is $12 + 11 = 23$, but the kept bits say 7. The carry-out of 1 reports the missing 16.
>
> Here both readings fail at once. Trace A showed that a carry-out can also occur with a correct signed answer, so the carry-out alone cannot decide the signed case.

### Boundary Conditions & Failure Modes

**$-8$ has no positive partner.** There are 8 patterns with top bit 1, all negative. The 8 patterns with top bit 0 include zero, leaving only 7 positive numbers. So the range is $-8$ to $+7$.

Watch the recipe on $-8$: invert `1000` to get `0111`, then add 1 to get `1000`. You get $-8$ back. The last step, $7 + 1$, is a signed overflow, because $+8$ does not fit.

**Zero is its own negative, correctly.** Invert `0000` to get `1111`, then add 1 to get `0000` with a carry-out. There is only one pattern for zero.

**The width must be stated.** In 4 bits, `1011` is $-5$. Written as the 8-bit byte `00001011`, it is $+11$, because the top bit is now a different bit. For $n$ bits:

- The top weight is $-2^{n-1}$.
- The range is $-2^{n-1}$ to $2^{n-1} - 1$.

**The bits do not record which reading you meant.** `1011` is 11 or $-5$ depending on how the circuit's user or the program treats it.

**These rules are only for two's complement.** Some other number formats really do keep a separate sign bit beside a size. Do not apply invert-and-add-one to them.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (4 bits)
>
> 1. Read `1101` as unsigned and as signed.
> 2. Negate `1101`.
> 3. For `1001` + `1101`, give the kept bits, the carry-out, and whether signed overflow occurred.
> 4. Do the same for `0111` + `1010`.

> [!check]- Answer & Why
>
> 1. Unsigned it is $8+4+1 = 13$. Signed it is $-8+4+1 = -3$.
> 2. Invert to get `0010`, then add 1 to get `0011`, which is $+3$.
> 3. The kept bits are `0110` with carry-out 1. **Overflow occurred**: both operands have top bit 1 and the result has top bit 0. The true sum is $-7 + (-3) = -10$, which does not fit.
> 4. The kept bits are `0001` with carry-out 1. **No overflow**: the operands have different top bits. The sum $7 + (-6) = 1$ is correct despite the carry.

> [!question] Transfer: 8-bit temperatures  
> A device stores temperatures as signed 8-bit bytes in two's complement.
>
> 1. One stored byte is hex `F6`. What temperature is it?
> 2. A program adds the bytes for 100 and 50 and keeps 8 bits. What signed value results, what is the carry-out, and what went wrong?

> [!check]- Answer & Why
>
> 1. `F6` is `1111 0110`. With a top weight of $-128$, the value is $-128+64+32+16+4+2 = -10$.
> 2. `0110 0100` + `0011 0010` = `1001 0110`. The signed value is $-128+16+4+2 = -106$, and the carry-out is 0. This is signed overflow: two operands with top bit 0 produced a result with top bit 1. The true sum, 150, exceeds the 8-bit limit of $+127$.
>
> The method carries over from 4 bits unchanged. Only the top weight and the range grow.

### Retention Anchors

**Decision triggers**

- "What number is this pattern?" First ask for the width and whether it is signed.
- "I need $-x$." Invert every bit, then add 1.
- "Is this sum right?" For unsigned, check the carry-out. For signed, compare the three top bits.

**Invariants**

- In 4 bits the signed weights are $-8, 4, 2, 1$.
- A pattern plus its inverse is all ones, which is $-1$ when signed.
- Operands with different top bits never cause signed overflow.

**Common traps**

- Reading `1011` as $-3$. It is $-8 + 3 = -5$.
- Treating every carry-out as a signed error. $(-2) + (-3)$ carries out and is correct.
- Treating no carry-out as proof of success. $5 + 4$ does not carry and is wrong.
- Expecting $-(-8)$ to be $+8$ in 4 bits.
