## Counting with Switches: Binary Place Value

### Advance Organizer

**Goal:** Convert a number between ordinary decimal and a row of on/off switches, in both directions. Then predict how many different settings a row of switches allows, and what the biggest number is that it can show.

**Refresher you will use:** Division with a remainder. For example, $13 \div 2 = 6$ remainder $1$, because $2 \times 6 + 1 = 13$.

**New terms, defined now:**

- A **bit** is one switch with exactly two settings, off and on. We write off as `0` and on as `1`.
- A **bit pattern** is the row of 0s and 1s you get from a row of bits, such as `1101`.
- **Unsigned** means "no minus sign": we only count from 0 upward.

**When this procedure applies:** Any time a row of bits is being used to hold an ordinary counting number (0, 1, 2, ...). The last section explains when that is *not* the case.

> [!question] Entry Prediction  
> A friend says: "Four switches can count up to 16, since there are $2^4 = 16$ patterns." Two parts of that sentence sound related, but one of them is wrong. Before reading on, decide which part you trust and which you doubt. If `0000` is the number zero, what is the biggest number four switches can show?

> [!check]- Answer & Why  
> The number of **patterns** is 16, and that part is correct. But the patterns start counting at 0, and zero uses up one of them. So the numbers shown are 0 through 15, and the biggest is **15**, not 16. The mistake is confusing "how many patterns exist" with "what is the biggest value". They differ by exactly one because of the zero.

### Conceptual Why + Worked Example

#### Step 0: Decimal columns (what you already do)

When you read `305`, each column has a *weight*, and the weights grow by a factor of ten as you move left:

| Column | hundreds | tens | ones |
| --- | --- | --- | --- |
| Weight | 100 | 10 | 1 |
| Digit | 3 | 0 | 5 |
| Adds | 300 | 0 | 5 |

The value is the sum of the "adds" row: $300 + 0 + 5 = 305$. Each column holds a digit from 0 to 9, which is ten choices, so each step left is worth ten times more.

A switch has only **two** choices, so each step left is worth **two** times more. That is the entire idea of binary place value. The weights are $1, 2, 4, 8, 16, \dots$

#### Why the weights *must* double

Suppose you build up a bank one switch at a time:

- Only the weight-1 switch: you can make 0 or 1. That covers 0 to 1.
- Add a weight-2 switch: you can now make 0, 1, 2, 3. That covers 0 to 3.
- Add a weight-4 switch: you can now make 0 to 7.
- Add a weight-8 switch: you can now make 0 to 15.

Each new weight is exactly **one more than the total of all the earlier weights** ($1+2+4 = 7$, so the next weight is $8$). A smaller weight would leave a gap (some number unreachable). A larger one would leave a hole. Doubling is the only choice that covers every number once, with no gaps and no repeats.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 210" width="480" role="img" aria-label="(svg_diagram) Four switches with weights 8, 4, 2, 1 set to 1, 1, 0, 1 contribute 8, 4, 0, 1, which sum to 13">  
<title>(svg_diagram) Switch bank 1101: weights, settings, contributions</title>  
<g font-family="sans-serif" font-size="15" fill="currentColor" stroke="none">  
<text x="8" y="38">weight</text>  
<text x="8" y="82">setting</text>  
<text x="8" y="140">adds</text>  
<g text-anchor="middle">  
<text x="160" y="38">8</text><text x="250" y="38">4</text><text x="340" y="38">2</text><text x="430" y="38">1</text>  
<text x="160" y="84" font-size="22">1</text><text x="250" y="84" font-size="22">1</text><text x="340" y="84" font-size="22">0</text><text x="430" y="84" font-size="22">1</text>  
<text x="160" y="140">8</text><text x="250" y="140">4</text><text x="340" y="140">0</text><text x="430" y="140">1</text>  
<text x="295" y="190" font-size="17">8 + 4 + 0 + 1 = 13</text>  
</g>  
</g>  
<g stroke="currentColor" stroke-width="2">  
<rect x="125" y="52" width="70" height="40" fill="currentColor" fill-opacity="0.2" />  
<rect x="215" y="52" width="70" height="40" fill="currentColor" fill-opacity="0.2" />  
<rect x="305" y="52" width="70" height="40" fill="none" />  
<rect x="395" y="52" width="70" height="40" fill="currentColor" fill-opacity="0.2" />  
</g>  
</svg>

*The shaded boxes are switches that are on (1). Only those weights are added.*

#### Worked Example A: binary pattern → decimal

**Task:** What number does `10110` show?

1. **Write weights under the columns, starting from the right with 1.** The pattern has five bits, so the weights are $16, 8, 4, 2, 1$. *Why start from the right:* the right-hand column is the weight-1 column, just as ones are on the right in decimal.
2. **Line up the digits.**

| Weight | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- |
| Bit | 1 | 0 | 1 | 1 | 0 |
| Adds | 16 | 0 | 4 | 2 | 0 |

   *Why:* a switch that is on contributes its full weight; a switch that is off contributes nothing.
3. **Add the "adds" row:** $16 + 0 + 4 + 2 + 0 = 22$.

**Answer:** `10110` is 22 *when read as an unsigned counting number*.

#### Worked Example B: decimal → binary

**Task:** Show 13 on a bank of four switches (weights 8, 4, 2, 1).

1. **Start at the heaviest weight.** Does 8 fit into 13? Yes, $13 - 8 = 5$ left. Switch 8 is **on** (`1`). *Why:* every number from 8 to 15 needs the weight-8 switch, because the lighter switches only total $4+2+1 = 7$.
2. **Next weight, 4.** Does 4 fit into 5? Yes, $5 - 4 = 1$ left. Switch 4 is **on** (`1`).
3. **Next weight, 2.** Does 2 fit into 1? No. Switch 2 is **off** (`0`). Nothing is subtracted.
4. **Last weight, 1.** Does 1 fit into 1? Yes, $1 - 1 = 0$ left. Switch 1 is **on** (`1`).
5. **Check:** the remainder is 0, and the pattern is `1101`, matching the diagram above.

**Cross-check with division by 2** (using the refresher):

| Divide | Quotient | Remainder |
| --- | --- | --- |
| $13 \div 2$ | 6 | 1 |
| $6 \div 2$ | 3 | 0 |
| $3 \div 2$ | 1 | 1 |
| $1 \div 2$ | 0 | 1 |

Read the remainders **from bottom to top**: `1101`.

*Why this works:* the remainder of dividing by 2 says whether the weight-1 switch is on (an odd number needs it). The quotient is what is left for the columns to the left, each of which has been halved down by one step. The first remainder you get is the rightmost column, so the list comes out backwards and you read it from the bottom.

### How Many Patterns, and What Is the Biggest Value?

Each extra switch can be off or on. So every pattern you already had now appears **twice**: once with the new switch off, once with it on. Adding one switch doubles the patterns.

```mermaid
flowchart LR
  A["1 bit<br/>2 patterns<br/>values 0 to 1"] -->|"add a bit: x2"| B["2 bits<br/>4 patterns<br/>values 0 to 3"]
  B -->|"add a bit: x2"| C["3 bits<br/>8 patterns<br/>values 0 to 7"]
  C -->|"add a bit: x2"| D["4 bits<br/>16 patterns<br/>values 0 to 15"]
```

In general, with $n$ bits:

$$
\text{patterns} = 2^n \qquad\qquad \text{largest unsigned value} = 2^n - 1
$$

| Bits $n$ | Patterns $2^n$ | Largest value $2^n - 1$ |
| --- | --- | --- |
| 1 | 2 | 1 |
| 2 | 4 | 3 |
| 3 | 8 | 7 |
| 4 | 16 | 15 |
| 5 | 32 | 31 |
| 10 | 1024 | 1023 |

> [!warning] Misconception refuted: "$n$ bits count up to $2^n$"  
> The count of *patterns* is $2^n$. The biggest *value* is one less, $2^n - 1$, because the all-zeros pattern is used for the number 0. Check it with 2 bits: the patterns are `00, 01, 10, 11`, which show 0, 1, 2, 3. There are 4 patterns, but the number 4 never appears.

### Faded Example

**Task:** Show 37 on six switches (weights $32, 16, 8, 4, 2, 1$). Steps 1 and 2 are done for you. Finish the rest.

1. Does 32 fit into 37? Yes, $37 - 32 = 5$ left. Bit for weight 32 = `1`.
2. Does 16 fit into 5? No. Bit for weight 16 = `0`. Still 5 left.
3. Does 8 fit into 5? ___ Bit = ___. Left = ___.
4. Does 4 fit into the amount left? ___ Bit = ___. Left = ___.
5. Does 2 fit? ___ Bit = ___. Left = ___.
6. Does 1 fit? ___ Bit = ___. Left = ___.

Write the final six-bit pattern, then convert it back to decimal to check yourself.

> [!question] Your turn  
> Fill in steps 3 to 6, write the pattern, and verify it by adding the weights.

> [!check]- Answer & Why  
> 3. 8 does not fit into 5 → bit `0`, left 5.  
> 4. 4 fits into 5 → bit `1`, left $5 - 4 = 1$.  
> 5. 2 does not fit into 1 → bit `0`, left 1.  
> 6. 1 fits into 1 → bit `1`, left 0.
>
> Pattern: `100101`.  
> **Check:** $32 + 0 + 0 + 4 + 0 + 1 = 37$ ✓.
>
> *Why this is the right check:* converting back uses the *other* direction of the procedure, so an error in one direction will show up as a mismatch. Also, a final "left" of 0 tells you the switches were enough. A nonzero leftover would mean the number does not fit.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The number is too big for the switches (for example, 20 on four switches) | After the weight-1 step, the amount left is still not 0. | Stop. Four switches top out at 15, so you need a fifth switch (weight 16). |
| Leading zeros (`0101` vs `101`) | They look different but have the same value, 5. | Zeros on the left add nothing. They only show how many switches exist. |
| Weights written left-to-right as $1, 2, 4, 8$ | You get the wrong value. | In this unit's convention the weight-1 column is on the **right**. Always write the weights first, from the right. |
| Off-by-one: using $2^n$ as the biggest value | Off by one, as in the entry prediction. | The biggest value is $2^n - 1$. |
| Negative numbers or fractions | This procedure cannot show them. | It is *unsigned* only. Other ways of reading bit patterns exist and come in later units. |

> [!warning] Misconception refuted: "The pattern `1010` inherently means ten"  
> `1010` is only ten if we have *agreed* to read the row as an unsigned number with weights $8, 4, 2, 1$. That agreement is called an **encoding**: a rule that says what a pattern stands for. A control panel could instead treat `1010` as "lamps 1 and 3 are lit" or as a code for "kitchen". The switches are the same; the meaning changes with the rule. **A bit pattern has no meaning until an encoding is chosen.** Everything in this unit is one particular encoding, unsigned binary place value.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> No looking back at the examples.
>
> 1. Convert `101101` to decimal.
> 2. Convert 50 to binary using six switches.
> 3. You have 6 bits. How many patterns exist, and what is the biggest unsigned value?
> 4. You add 3 more switches to a bank of 4. How many patterns does the bigger bank have, and what is its biggest unsigned value?

> [!check]- Answer & Why
>
> 1. Weights $32, 16, 8, 4, 2, 1$ over `1 0 1 1 0 1` give $32 + 0 + 8 + 4 + 0 + 1 = $ **45**.
> 2. 32 fits (left 18) → `1`; 16 fits (left 2) → `1`; 8 does not → `0`; 4 does not → `0`; 2 fits (left 0) → `1`; 1 does not → `0`. Pattern **`110010`**. Check: $32 + 16 + 2 = 50$ ✓.
> 3. $2^6 = $ **64 patterns**; biggest value $64 - 1 = $ **63**.
> 4. Seven switches in total. Each added switch doubles the patterns, three times over: $16 \times 2 \times 2 \times 2 = 16 \times 8 = $ **128 patterns**, which equals $2^7$. The biggest value is $128 - 1 = $ **127**.
>
> *Why:* parts 1 and 2 test both directions. Parts 3 and 4 test the "patterns versus biggest value" distinction, which is the most common slip.

> [!question] Transfer problem (novel case)  
> A technician's panel has four switches, but its labels read **left to right** as $1, 2, 4, 8$ (the opposite of our convention). The switches are set to `1010`, reading left to right. What number does this panel show? Is it the same as `1010` read with our usual weights? What does this tell you about the pattern on its own?

> [!check]- Answer & Why  
> Left to right the weights are 1, 2, 4, 8, and the settings are on, off, on, off. So the panel shows $1 + 0 + 4 + 0 = $ **5**. With our usual weights (8, 4, 2, 1), the same `1010` is $8 + 0 + 2 + 0 = 10$. They are **not** the same. The same four physical switch settings produce different numbers under different weight labelings. This is why a bit pattern alone says nothing; you must also know the encoding (here, which column has which weight).

### Retention Anchors

**Decision triggers**

- Reading a pattern? → Write weights $\dots, 8, 4, 2, 1$ from the right, then add the weights above every `1`.
- Writing a number as bits? → Go heaviest weight to lightest, asking "does it fit?" and subtracting when it does. The leftover must end at 0.
- Asked "how many"? → Patterns are $2^n$. Largest value is $2^n - 1$.

**Invariants (always true in this unit)**

- Each weight is double the one on its right.
- Each new weight is one more than the sum of all lighter weights.
- Adding one bit doubles the number of patterns.

**Common error traps**

- Saying $n$ bits count to $2^n$ (off by one, because of zero).
- Reading the pattern with weights running left-to-right as $1, 2, 4, \dots$
- Believing `1010` "is" ten without any agreed encoding.
- Forgetting to check that the leftover reached 0.

**Next:** Long bit patterns are tedious to write and easy to misread. The next unit introduces a compact way to write them.
