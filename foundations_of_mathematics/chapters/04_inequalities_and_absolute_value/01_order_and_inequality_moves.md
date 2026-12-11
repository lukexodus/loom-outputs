## Order and Inequality Moves

### Advance Organizer

In Chapter 3 you learned which moves keep an equation's solutions unchanged. An equation says two quantities are **equal**. Many questions instead ask which quantity is **smaller**, such as whether a cost is under budget.

An **inequality** is a statement that one number is smaller or larger than another. This unit asks which moves keep such a statement true.

| Where you have been | This unit | What comes next |
| --- | --- | --- |
| Number line, signed multiplication, equation moves | Moves on inequalities | Solving linear inequalities and describing their solutions |

**Refresher (ch03.it01):** a move preserves an equation's solutions when you apply it to both sides and can undo it.

**Reading the symbols**

- $a < b$ says "$a$ is less than $b$": $a$ sits to the **left** of $b$ on the number line.
- $b > a$ says "$b$ is greater than $a$". It is the same fact read from the other side.
- To **reverse** an inequality means to change $<$ into $>$, or $>$ into $<$.

This unit uses only these two symbols.

> [!question] Entry Prediction  
> Start with the true statement $2 < 5$. Apply each move to both numbers. After which moves is the first result still the smaller one?
>
> 1. Add $-3$
> 2. Multiply by $3$
> 3. Multiply by $-3$
>
> Commit to an answer and a reason before opening the next block.

> [!check]- Answer & Why  
> Moves 1 and 2 keep the order. Move 3 reverses it.
>
> 1. $-1 < 2$. Both numbers slid 3 steps left together.
> 2. $6 < 15$. Both moved 3 times as far from zero, on the same side.
> 3. $-6 > -15$. Both crossed to the other side of zero, so left and right swapped.
>
> Move 1 involves a negative number but does **not** reverse anything.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two people on a straight road

A post marks position $0$. East is positive. Ana stands at $2$ metres and Ben at $5$ metres, so Ana is west (left) of Ben.

- **Both walk 3 m west.** Ana is still west of Ben.
- **Both triple their distance from the post, staying on the same side.** Ana is still west of Ben.
- **Both jump to the mirror spot across the post.** Ben was farther east, so now he is farther **west**. Their order has swapped.

The mirror jump is taking the **opposite** of each number, which is the same as multiplying by $-1$.

#### Representational: the same moves on number lines

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 400" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Which moves keep or reverse order (svg_diagram)</title>  
<line x1="340" y1="30" x2="340" y2="385" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<text x="340" y="18" text-anchor="middle" fill="currentColor">zero (svg_diagram)</text>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="15" y1="60" x2="665" y2="60" />  
<line x1="15" y1="135" x2="665" y2="135" />  
<line x1="15" y1="210" x2="665" y2="210" />  
<line x1="15" y1="285" x2="665" y2="285" />  
<line x1="15" y1="360" x2="665" y2="360" />  
</g>  
<g fill="currentColor">  
<text x="10" y="32">Start</text>  
<text x="10" y="107">Add −3</text>  
<text x="10" y="182">Multiply by 3</text>  
<text x="10" y="257">Multiply by −1 (mirror)</text>  
<text x="10" y="332">Multiply by −3 (mirror, then stretch)</text>  
<text x="670" y="32" text-anchor="end">2 &lt; 5</text>  
<text x="670" y="107" text-anchor="end">−1 &lt; 2 : kept</text>  
<text x="670" y="182" text-anchor="end">6 &lt; 15 : kept</text>  
<text x="670" y="257" text-anchor="end">−2 &gt; −5 : reversed</text>  
<text x="670" y="332" text-anchor="end">−6 &gt; −15 : reversed</text>  
</g>  
<g fill="`#2563eb`">  
<circle cx="380" cy="60" r="6" /><circle cx="320" cy="135" r="6" /><circle cx="460" cy="210" r="6" /><circle cx="300" cy="285" r="6" /><circle cx="220" cy="360" r="6" />  
<g text-anchor="middle"><text x="380" y="48">A</text><text x="320" y="123">A</text><text x="460" y="198">A</text><text x="300" y="273">A</text><text x="220" y="348">A</text><text x="380" y="80">2</text><text x="320" y="155">−1</text><text x="460" y="230">6</text><text x="300" y="305">−2</text><text x="220" y="380">−6</text></g>  
</g>  
<g fill="`#d97706`">  
<rect x="434" y="54" width="12" height="12" /><rect x="374" y="129" width="12" height="12" /><rect x="634" y="204" width="12" height="12" /><rect x="234" y="279" width="12" height="12" /><rect x="34" y="354" width="12" height="12" />  
<g text-anchor="middle"><text x="440" y="48">B</text><text x="380" y="123">B</text><text x="640" y="198">B</text><text x="240" y="273">B</text><text x="40" y="348">B</text><text x="440" y="80">5</text><text x="380" y="155">2</text><text x="640" y="230">15</text><text x="240" y="305">−5</text><text x="40" y="380">−15</text></g>  
</g>  
</svg>

Now track the **gap**, meaning second number minus first number. A positive gap says the second number is to the right.

| Move | First | Second | Gap | Order |
| --- | --- | --- | --- | --- |
| Start | $2$ | $5$ | $3$ | $2 < 5$ |
| Add $-3$ | $-1$ | $2$ | $3$ | kept |
| Multiply by $3$ | $6$ | $15$ | $9$ | kept |
| Multiply by $-1$ | $-2$ | $-5$ | $-3$ | reversed |
| Multiply by $-3$ | $-6$ | $-15$ | $-9$ | reversed |

#### Abstract: the invariant rule

**Order as position**, written in algebra:

$$
a < b \quad \text{means} \quad b - a \text{ is positive}
$$

Starting at $a$, you must move right by $b - a$ to reach $b$.

| Move on both sides of $a < b$ | Result | Name |
| --- | --- | --- |
| Add or subtract **any** number $c$ | $a + c < b + c$ | Order-preserving |
| Multiply or divide by a **positive** $k$ | $ka < kb$ | Order-preserving |
| Multiply or divide by a **negative** $k$ | $ka > kb$ | Order-reversing |

For division, the results are $\frac{a}{k}$ and $\frac{b}{k}$, compared with the same symbol as in that row.

---

### First-Principles Mechanism & Misconceptions

#### Why the rules hold for all numbers

The pictures show particular numbers. These lines cover **every** $a$ and $b$ with $a < b$. In each case, ask whether the new gap is positive or negative.

**Adding $c$**

| Line | Reason |
| --- | --- |
| $(b + c) - (a + c)$ | new gap |
| $= b - a$ | $c$ and its opposite add to $0$ |
| which is positive | given $a < b$ |

So $a + c < b + c$. The sign of $c$ never mattered. Subtraction is adding the opposite, so it is covered too.

**Multiplying by $k$**

| Line | Reason |
| --- | --- |
| $kb - ka$ | new gap |
| $= k(b - a)$ | factor out the common factor |
| sign is (sign of $k$) × (positive) | $b - a$ is positive |

If $k$ is positive, the new gap is positive, so the order is kept. If $k$ is negative, the new gap is negative, so $kb$ is **left** of $ka$.

**Dividing by $k$** is multiplying by $\frac{1}{k}$. Since $k \cdot \frac{1}{k} = 1$ is positive, $\frac{1}{k}$ has the same sign as $k$.

#### Boundary conditions

- **Multiplying by $0$** turns $2 < 5$ into $0 < 0$, which is false. It is not a usable move.
- **A letter of unknown sign** cannot be used as a multiplier or divisor yet. You do not know whether to keep or reverse.
- **Swapping the two sides** turns $4 > x$ into $x < 4$. The symbol turns because the sides traded places. No number changed.
- **Other operations** are not covered by these rules. For example, $-3 < 2$, but squaring gives $9 > 4$.

#### Misconception: "A negative number is in sight, so flip"

**Predict.** In $3x < -12$, you divide both sides by $3$. Should the symbol reverse?

**Refute.** Suppose you reverse it and write $x > -4$. Test $x = -5$ in the original: $3(-5) = -15$, and $-15 < -12$ is true. So $-5$ is a solution, yet $-5 > -4$ is false. The reversed answer loses a real solution.

**Repair.** Look only at the number you are multiplying or dividing **by**. Here it is $+3$, so the result is $x < -4$. The $-12$ is just a number being divided.

[Inference] This mistake likely comes from remembering "negative means flip" without remembering **which** negative the rule refers to.

```mermaid
flowchart TD
    M["What move am I applying to both sides?"] --> AS["Add or subtract a number"]
    M --> MD["Multiply or divide by k"]
    AS --> KEEP["Keep the symbol"]
    MD --> S["What is the sign of k itself?"]
    S -->|positive| KEEP
    S -->|negative| REV["Reverse the symbol"]
    S -->|zero| BAD["Not a usable move"]
    S -->|unknown| STOP["Stop: find the sign first"]
```

#### Worked Example

Rewrite $-4x + 3 > 19$ so that $x$ stands alone.

| Line | Reason | Why this move |
| --- | --- | --- |
| $-4x + 3 > 19$ | given |  |
| $-4x > 16$ | subtract $3$; symbol kept | undoes the outer $+3$ |
| $x < -4$ | divide by $-4$; symbol **reversed** | undoes the factor $-4$ |

Each move can be undone. For instance, multiplying $x < -4$ by $-4$ reverses the symbol back to $-4x > 16$. So the first and last lines are **equivalent inequalities**: they have the same solution set.

**Spot check:** $x = -5$ gives $23 > 19$ (true). $x = -3$ gives $15 > 19$ (false). This matches $x < -4$. A spot check catches errors, while the reversible moves justify the result for every number.

#### Faded Example

> [!question] Finish the chain
>
| Line | Reason |
| --- | --- |
| $5 - 2x < 11$ | given |
| $-2x < 6$ | subtract $5$; symbol kept |
| $x \;\square\; \square$ | ? |
>
> Fill in the last line and its reason, then spot check one number.

> [!check]- Answer & Why  
> $x > -3$, because you divide by $-2$, which is negative, so the symbol reverses.
>
> Check $x = 0$: $5 < 11$ is true, and $0 > -3$ is true. Check $x = -4$: $13 < 11$ is false, and $-4 > -3$ is false. The two statements agree both times.

---

### Contrasting Cases

| Start | Move | The number doing the work | Result |
| --- | --- | --- | --- |
| $3x < -12$ | divide by $3$ | positive | $x < -4$ (kept) |
| $-3x < 12$ | divide by $-3$ | negative | $x > -4$ (reversed) |
| $x - 7 > -2$ | add $7$ | addition | $x > 5$ (kept) |
| $x + 7 > 2$ | add $-7$ | addition of a negative | $x > -5$ (kept) |
| $\frac{x}{-2} > 3$ | multiply by $-2$ | negative | $x < -6$ (reversed) |

**Non-example:** from $x < 4$, writing $mx < 4m$ with nothing known about $m$ is not justified.

- With $m = 2$, the line $mx < 4m$ follows.
- With $m = -2$, the symbol must be reversed.
- With $m = 0$, the line says $0 < 0$, which is false.

---

### Exit Check (Unassisted Production)

Close the notes above and write your answers before opening any block.

> [!question] 1. Mechanism recall  
> Using a number line, explain why multiplying both sides of $a < b$ by $-1$ reverses the symbol.

> [!check]- Answer & Why  
> Multiplying by $-1$ sends each number to its opposite: the same distance from zero, on the other side. This mirrors the whole line, so the point that was farther left ends up farther right. Therefore $-a > -b$.
>
> In algebra, the new gap is $(-b) - (-a) = -(b - a)$, which is negative.

> [!question] 2. Discrimination  
> For each, give the new statement and say whether a negative multiplier or divisor forced a reversal.
>
> 1. $x + (-6) > 1$, add $6$
> 2. $5x > -20$, divide by $5$
> 3. $-x < 7$, multiply by $-1$
> 4. $\frac{x}{-3} > -2$, multiply by $-3$
> 5. $4 > x$, write with $x$ on the left

> [!check]- Answer & Why
>
> 1. $x > 7$. No reversal, since this is addition.
> 2. $x > -4$. No reversal, since the divisor $5$ is positive.
> 3. $x > -7$. Reversed, since the multiplier is $-1$.
> 4. $x < 6$. Reversed, since the multiplier is $-3$.
> 5. $x < 4$. The symbol turns because the sides swapped. No multiplier or divisor is involved.

> [!question] 3. Novel transfer  
> Maria and Jun each start with ₱500. Maria buys $a$ notebooks and Jun buys $b$ notebooks at ₱30 each, with $a < b$. Prove who has more money left, writing a reason beside every line.

> [!check]- Answer & Why
>
| Line | Reason |
| --- | --- |
| $a < b$ | given |
| $-30a > -30b$ | multiply by $-30$; reverse |
| $500 - 30a > 500 - 30b$ | add $500$; keep |
>
> Maria has more left. Buying fewer notebooks leaves more money, and the reversal is the algebra of that fact. For example, $a = 2$ and $b = 5$ give ₱440 and ₱350.

> [!question] 4. Spiral link  
> Multiply both sides of the equation $x = 4$ by $0$. Then multiply both sides of $x < 4$ by $0$. What happens to each solution set, and what do the two moves have in common?

> [!check]- Answer & Why
>
> - $x = 4$ becomes $0 = 0$, which is true for every $x$. Extra solutions appear.
> - $x < 4$ becomes $0 < 0$, which is false for every $x$. All solutions are lost.
>
> Both moves are irreversible: multiplying by $0$ erases the information about $x$, and no division can recover it.

---

### Retention Anchors

**Primitives**

- $a < b$: $a$ is left of $b$, so $b - a$ is positive.
- Adding slides both points together.
- Multiplying by a positive number stretches or shrinks distances from zero without changing sides.
- Multiplying by a negative number mirrors across zero, with any stretching or shrinking.

**Causal edges**

- Same slide → same gap → order kept.
- Positive multiplier → gap stays positive → order kept.
- Negative multiplier → gap changes sign → order reversed.

**Refuted misconceptions**

- "Any negative in sight flips the symbol." Only multiplying or dividing **by** a negative does.
- "Multiply by any letter, just as in an equation." You need to know its sign first.

**Next:** ch04.it02 uses these moves to solve linear inequalities and to describe all of their solutions.
