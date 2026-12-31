## Powers, Brackets and the Small-Change Shortcut

### Advance Organizer

During 2022, the US central bank raised its target interest rate from near zero to a range of 4.25%–4.50%, a move of about 425 basis points. In March 2023, Silicon Valley Bank failed. Later chapters examine how a rate move can damage a bank.

This unit gives you one warning from arithmetic: **a shortcut that is excellent for a 1 basis point change can miss by a lot for a 425 basis point change.**

**Goal.** You will multiply out $(1+x)^n$ and $1/(1+x)$, decide which pieces are small enough to drop, and predict when dropping them is unsafe.

**Refresher.** In the previous unit you wrote your own row rules (formulas applied row by row in a table).

**When this applies.** Use it when something is multiplied or divided by "1 plus a small change." Here $x$ is that change written as a decimal, so 1 basis point is $x = 0.0001$ and 425 basis points is $x = 0.0425$.

> [!question] Entry Prediction  
> A square plate is 1 metre on each side. Each side is made longer by 0.1 metre.
>
> 1. A colleague says the new area is $1 + 0.1^2$ square metres. Is that right? ($0.1^2$ means $0.1 \times 0.1$.)
> 2. Another colleague uses "new area $\approx 1 + 2x$" and finds it nearly perfect when $x = 0.0001$. Will it be nearly perfect when $x = 1$?

> [!check]- Answer & Why
>
> 1. **No.** The area is $1.1 \times 1.1 = 1.21$, not $1.01$. The colleague kept the tiny piece ($0.01$) and lost the large one ($0.20$).
> 2. **No.** At $x = 1$ the side is 2 and the true area is 4, but the shortcut says 3. The piece it ignores, $x \times x$, is tiny only when $x$ is tiny.

### Conceptual Why + Worked Example

#### Exponents: short writing for repeated multiplication

In $a^n$, the **base** $a$ is the number being multiplied, and the **exponent** $n$ says how many copies of it are multiplied together.

$$
1.1^2 = 1.1 \times 1.1 \qquad x^3 = x \times x \times x
$$

So $x^2$ does not mean $2x$. Multiplying a small number by itself makes it much smaller:

| Change | $x$ | $x^2$ | $x^3$ |
| --- | --- | --- | --- |
| 1 basis point | 0.0001 | 0.00000001 | 0.000000000001 |
| 100 basis points | 0.01 | 0.0001 | 0.000001 |
| 425 basis points | 0.0425 | about 0.0018 | about 0.000077 |
| 10,000 basis points | 1 | 1 | 1 |

#### Brackets: see it, then write it

Here is the plate from your prediction, with the added length drawn large so you can see it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 400" width="100%" style="max-width:460px" role="img" aria-label="A square with side 1 plus x split into four pieces with areas 1, x, x and x squared">  
<title>Area of (1 + x) squared (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="400" fill="`#ffffff`" />  
<text x="230" y="24" text-anchor="middle" font-size="15" fill="`#111111`">(1 + x) × (1 + x) as area (svg_diagram)</text>  
<rect x="80" y="60" width="220" height="220" fill="`#cfe2ff`" stroke="`#111111`" />  
<rect x="300" y="60" width="80" height="220" fill="`#ffe0a3`" stroke="`#111111`" />  
<rect x="80" y="280" width="220" height="80" fill="`#ffe0a3`" stroke="`#111111`" />  
<rect x="300" y="280" width="80" height="80" fill="`#f4b6b6`" stroke="`#111111`" />  
<g font-size="18" fill="`#111111`" text-anchor="middle">  
<text x="190" y="176">area 1</text>  
<text x="340" y="176">area x</text>  
<text x="190" y="326">area x</text>  
<text x="340" y="326">area x²</text>  
<text x="190" y="50">side 1</text>  
<text x="340" y="50">x</text>  
<text x="50" y="176">side 1</text>  
<text x="60" y="326">x</text>  
</g>  
<text x="230" y="386" text-anchor="middle" font-size="13" fill="`#111111`">Not to scale: x is enlarged</text>  
</svg>

A **term** is a piece that gets added to other pieces. To **expand** brackets, multiply every term in one bracket by every term in the other:

$$
(1+x)(1+x) = 1 + x + x + x^2 = 1 + 2x + x^2
$$

The four products are the four pieces of the square. The two strips are the part that $1 + x^2$ leaves out.

To **factor** is to go the other way: rewrite a sum as a multiplication. Both terms of $2x + x^2$ contain $x$, so

$$
2x + x^2 = x(2 + x)
$$

Expanding the right side gets you back to the left, which is how you check a factoring.

#### The shortcut, and why it works

A **small-change approximation** keeps the 1 and the $x$ term and drops the rest:

$$
(1+x)^2 \approx 1 + 2x
$$

The sign $\approx$ means "is close to." The gap is exactly $x^2$. Compared with the part you kept, $2x$, the gap is $x^2 / 2x = x/2$. At $x = 0.01$, you miss only half of one percent of the change.

#### Division by $1 + x$

You want the number that $1/(1+x)$ stands for. Try $1 - x$ and test it by multiplying by $(1+x)$:

$$
(1-x)(1+x) = 1 + x - x - x^2 = 1 - x^2
$$

The result falls short of 1 by $x^2$. So $1 = (1-x)(1+x) + x^2$. Divide both sides by $(1+x)$:

$$
\frac{1}{1+x} = 1 - x + \frac{x^2}{1+x}
$$

This is exact for every $x$ except $-1$, where you would be dividing by zero. For tiny $x$ the last piece is about $x^2$, so

$$
\frac{1}{1+x} \approx 1 - x
$$

#### Worked example: same formula, two sizes of change

A figure of $10,000,000 is to be multiplied by $(1+x)^2$. Your **tolerance** (the largest miss you will accept) is $1,000. Test the shortcut at 1 and at 425 basis points.

| Step | $x$ = 1 basis point | $x$ = 425 basis points | Why this step |
| --- | --- | --- | --- |
| 1. Write as a decimal | 0.0001 | 0.0425 | The formula needs $x$ as a number, not as "425" |
| 2. Expand | $1 + 2x + x^2$ | $1 + 2x + x^2$ | Shows every piece before any is dropped |
| 3. Shortcut $1 + 2x$ | 1.0002 | 1.085 | Keeps the two largest pieces |
| 4. Dropped piece $x^2$ | 0.00000001 | 0.00180625 | This is the whole error |
| 5. Error in money | $0.10 | $18,062.50 | Multiply by the amount; a small decimal can be a large sum |
| 6. Compare with $1,000 | **Accept** | **Reject** | The tolerance decides what is negligible |

**Negligible** means too small to matter for the decision in front of you. It depends on $x$, on the amount and on the tolerance.

For division at 425 basis points, the error is $x^2/(1+x) = 0.00180625 / 1.0425 \approx 0.001733$, or about $17,330 on the same amount. That also fails.

### Faded Example

> [!question] Fill the gaps  
> A figure of $5,000,000 is multiplied by $(1+x)^3$ with $x = 0.02$. Tolerance: $2,000.
>
> **Step 1 (given).** $(1+x)^3 = (1+x)^2(1+x) = (1 + 2x + x^2)(1+x)$. Expanding one pair at a time keeps the work manageable.
>
> **Step 2.** Multiply every term by 1, then every term by $x$, and combine: $1 + \_\_\,x + \_\_\,x^2 + x^3$.
>
> **Step 3.** The shortcut keeps 1 and the $x$ term. Its value is ___.
>
> **Step 4.** The exact value is ___, so the error in money is ___.
>
> **Step 5.** Accept or reject? If you reject, keep one more term and test again.

> [!check]- Answer & Why  
> **Step 2:** $1 + 3x + 3x^2 + x^3$. There are two ways to make an $x$ term twice over (from $2x \times 1$ and $1 \times x$, giving $3x$) and likewise $x^2 \times 1$ plus $2x \times x$ gives $3x^2$.
>
> **Step 3:** $1 + 3(0.02) = 1.06$.
>
> **Step 4:** $1.02^3 = 1.061208$. The gap is $0.001208$, which is $6,040.
>
> **Step 5:** **Reject.** Keeping $3x^2 = 0.0012$ gives $1.0612$. The gap is now $x^3 = 0.000008$, or $40, which passes. A failed shortcut can often be repaired by keeping the next term.

### Boundary Conditions & Failure Modes

#### Failure 1: the change is large

| $x$ | Exact $1/(1+x)$ | Shortcut $1 - x$ | Gap |
| --- | --- | --- | --- |
| 0.01 | 0.9901 | 0.99 | about 0.0001 |
| 0.05 | 0.9524 | 0.95 | about 0.0024 |
| 0.20 | 0.8333 | 0.80 | about 0.033 |
| 1 | 0.5 | 0 | 0.5 |
| −0.5 | 2 | 1.5 | 0.5 |

Passing a test at a tiny $x$ says nothing about a large one. Near $x = -1$ the exact value becomes enormous and the shortcut misses it badly.

#### Failure 2: $x$ is small, but there are many brackets

When you expand $(1+x)^n$, each product takes either 1 or $x$ from each of the $n$ brackets:

- There are $n$ ways to take exactly one $x$.
- There are $n(n-1)/2$ ways to take exactly two, one way for each pair of brackets.

$$
(1+x)^n = 1 + nx + \frac{n(n-1)}{2}x^2 + \text{higher powers}
$$

So $(1+x)^n \approx 1 + nx$. Test it with your row-rule skill at $x = 0.01$. The exact column multiplies the previous row by 1.01; the shortcut column adds 0.01.

| Row $n$ | Exact | Shortcut | Gap |
| --- | --- | --- | --- |
| 1 | 1.0100 | 1.01 | 0 |
| 2 | 1.0201 | 1.02 | 0.0001 |
| 10 | 1.1046 | 1.10 | 0.0046 |
| 30 | 1.3478 | 1.30 | 0.0478 |

The same $x$ becomes less safe as $n$ grows. A quick warning gauge is the first dropped term divided by the kept change:

$$
\frac{\text{first dropped term}}{nx} = \frac{(n-1)x}{2}
$$

At $n = 2$ and $x = 0.01$, this is 0.5%. At $n = 30$, it is already 14.5%. The gauge is itself an estimate, and a large reading means you should compute exactly.

#### Failure 3: the $x$ terms cancel

Multiply by $(1+x)$ and then by $(1-x)$:

$$
(1+x)(1-x) = 1 - x^2
$$

"Keep only the $x$ terms" says nothing changed. In fact, the $x^2$ term is now the **entire** change, so you cannot drop it. Remember this when later chapters use one position to offset another: cancelling the first-order piece need not cancel everything.

```mermaid
flowchart TD
    A["Expression built from 1 + x"] --> B["Write x as a decimal"]
    B --> C["Expand to see the terms"]
    C --> D{"Do the x terms cancel?"}
    D -->|Yes| E["Keep the x squared term or compute exactly"]
    D -->|No| F["Try keeping 1 and the x term"]
    F --> G["Size the error on the actual amount"]
    G --> H{"Within tolerance?"}
    H -->|Yes| I["Use the shortcut and state its error"]
    H -->|No| J["Keep more terms or compute exactly"]
```

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> A figure of $20,000,000 is multiplied by $(1+x)^4$. Your tolerance is $5,000.
>
> Expand the expression. Then decide whether $1 + 4x$ is acceptable at (a) 50 basis points and (b) 300 basis points.

> [!check]- Answer & Why  
> $(1+x)^4 = 1 + 4x + 6x^2 + 4x^3 + x^4$. There are 4 brackets and $4 \times 3 / 2 = 6$ pairs.
>
> **(a)** $x = 0.005$. Exact is about $1.0201505$ and the shortcut is $1.02$. The gap is about $0.0001505$, or about $3,010. **Accept.**
>
> **(b)** $x = 0.03$. Exact is about $1.1255088$ and the shortcut is $1.12$. The gap is about $0.0055088$, or about $110,176. **Reject.**
>
> The change became 6 times larger, but the error became about 37 times larger. The main dropped term contains $x^2$, so it grows roughly with the square of the change.

> [!question] Problem 2: transfer  
> A figure of $1,000,000 is divided by $(1+x)$ **twice**.
>
> (a) Use the small-change idea to build a shortcut with a single $x$ term.  
> (b) Test it at $x = 0.10$. Is it too high or too low, and by how much money?  
> (c) A colleague says, "It matched to within a dollar at 1 basis point, so it is verified." Reply in one or two sentences.

> [!check]- Answer & Why  
> **(a)** Each division is about multiplication by $(1-x)$, so the result is about $(1-x)^2 = 1 - 2x + x^2$. Dropping $x^2$ gives $1 - 2x$. (The pieces already dropped from each division are also of $x^2$ size, so keeping this $x^2$ alone would not give full $x^2$ accuracy.)
>
> **(b)** Exact is $1/1.1^2 = 1/1.21 \approx 0.826446$. The shortcut gives $0.80$. It is **too low** by about $26,446.
>
> **(c)** The test covered only a tiny change. The error grows roughly with $x^2$, so it must be checked again at the size of change you actually face.

### Retention Anchors

**Decision triggers**

- You see "1 plus a small change": expand, keep the $x$ term, then size what you dropped.
- The change or the number of brackets gets larger: test again.
- The $x$ terms cancel: look at $x^2$.

**Invariants**

- $(1+x)^2 = 1 + 2x + x^2$, exactly.
- $\dfrac{1}{1+x} = 1 - x + \dfrac{x^2}{1+x}$, exactly, when $x \neq -1$.
- $(1+x)^n \approx 1 + nx$ is an approximation that needs $x$ small and $(n-1)x/2$ small.

**Common error traps**

- Writing $(1+x)^2 = 1 + x^2$, which loses both strips of the square.
- Entering 425 basis points as $x = 425$ or $x = 4.25$. It is $x = 0.0425$.
- Calling a decimal error negligible before multiplying by the amount.
- Trusting a large-change result because the shortcut passed a small-change test.
