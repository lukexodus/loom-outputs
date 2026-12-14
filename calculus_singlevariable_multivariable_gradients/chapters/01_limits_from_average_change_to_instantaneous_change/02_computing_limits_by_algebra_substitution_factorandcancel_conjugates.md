## Computing limits by algebra: substitution, factor-and-cancel, conjugates

### Advance Organizer

**Goal.** By the end you can compute limits like $\lim_{x\to 3}\frac{x^2-9}{x-3}$ and $\lim_{h\to 0}\frac{\frac{1}{a+h}-\frac{1}{a}}{h}$ by hand, and justify every step.

**Notation first.** $\lim_{x\to a} f(x) = L$ is read "as $x$ gets close to $a$ (but is not $a$), $f(x)$ settles toward $L$." It describes where the outputs head, not what happens at $x=a$.

**What you already have.**

- *Speedometer problem (ch01.it01):* the average rate over $[t, t+h]$ for $s(t)=t^2$ is $\frac{(t+h)^2-t^2}{h}=2t+h$, which settles toward $2t$ as $h$ shrinks. Notice that the $h$ on top and bottom had to cancel before the answer showed itself.
- *Factoring (ch00.it04):* difference of squares and factoring quadratics by reversing expansion.
- *Fractions and radicals (ch00.it05):* common denominators, cancelling common *factors* (never common *terms*), and conjugates.

**When this procedure applies.** You have a formula $f(x)$ and a target number $a$, and you want the number $f(x)$ settles toward. Tables of values suggest an answer; this unit gives the algebra that proves it.

**Three moves**, introduced one at a time:

1. Direct substitution (when plugging in just works).
2. Factor-and-cancel (when plugging in gives $\frac{0}{0}$).
3. Conjugates and complex-fraction clean-up (when radicals or fractions-inside-fractions block factoring).

---

> [!question] Entry Prediction  
> Consider $f(x)=\dfrac{x^2-9}{x-3}$. Plugging in $x=3$ gives $\dfrac{9-9}{3-3}=\dfrac{0}{0}$. Here are some computed outputs:
>
| $x$ | 2.9 | 2.99 | 3.01 | 3.1 |
| --- | --- | --- | --- | --- |
| $f(x)$ | 5.9 | 5.99 | 6.01 | 6.1 |
>
> **Predict:** since plugging in gave $\frac{0}{0}$, does $\lim_{x\to 3} f(x)$ fail to exist? If not, what is it, and what algebra would produce that number without a table?

> [!check]- Answer & Why  
> The limit exists and equals $6$. The table shows outputs closing in on $6$ from both sides, and the limit only asks where outputs head, never what happens at $x=3$ itself. The $\frac{0}{0}$ only tells you that this formula cannot be evaluated *at* $3$. It says nothing about the neighbours of $3$. The algebra that confirms the table: $\frac{x^2-9}{x-3}=\frac{(x-3)(x+3)}{x-3}=x+3$ for every $x\neq 3$, and $x+3$ is clearly heading to $6$.

---

### Conceptual Why + Worked Example

#### Move 1: Direct substitution

**Why it works.** If a formula is built only from adding, multiplying, and dividing numbers and $x$, then nudging $x$ slightly nudges the output slightly. So near $a$, the output sits near the value you get by plugging in $a$, provided you never divide by zero. A later unit proves this carefully; for now we use it as a working rule and back it with a table.

**Worked example.** Find $\lim_{x\to 2}\dfrac{x^2+3x-1}{x+1}$.

1. **Plug in $x=2$.** The numerator is $4+6-1=9$. The denominator is $2+1=3$.
2. **Check the denominator.** It is $3\neq 0$, so the formula is well-behaved at $2$ and nothing blocks substitution.
3. **Conclude.** The limit is $\frac{9}{3}=3$.

**Sanity table:** $x=1.99$ gives $\approx 2.9867$ and $x=2.01$ gives $\approx 3.0133$. Both sides head toward $3$.

**Rule:** always try plugging in first. If you get a number, you are done.

---

#### Move 2: Factor-and-cancel for $\frac{0}{0}$

**Why it works.** A $\frac{0}{0}$ result means both the top and the bottom contain a hidden factor $(x-a)$ that is vanishing at $x=a$. For any $x\neq a$, that factor divided by itself is exactly $1$, so removing it produces a new formula that agrees with the old one at *every* $x$ except $x=a$. The limit never looks at $x=a$, so the two formulas have the same limit.

**Worked example.** Find $\lim_{x\to 3}\dfrac{x^2-9}{x-3}$.

1. **Plug in.** $\frac{3^2-9}{3-3}=\frac{0}{0}$. This is the signal to simplify first, not an answer.
2. **Factor the top** (difference of squares): $x^2-9=(x-3)(x+3)$.
3. **Rewrite:** $\dfrac{(x-3)(x+3)}{x-3}$.
4. **Cancel the common factor** $(x-3)$. This is legal for $x\neq 3$, which is exactly the set of inputs the limit examines. We get $x+3$.
5. **Plug in again** on the simplified formula: $3+3=6$.

$$
\lim_{x\to 3}\frac{x^2-9}{x-3}=6
$$

**What the picture says.** The simplified formula $x+3$ is a straight line. The original formula is that same line with a single point removed, a "hole" at $x=3$. The limit is the height the line is heading toward at the hole.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 220" role="img" style="max-width:320px">  
<title>(svg_diagram) Graph of (x^2-9)/(x-3): the line y = x+3 with a hole at (3, 6)</title>  
<line x1="30" y1="190" x2="285" y2="190" stroke="currentColor" stroke-width="1.5" />  
<line x1="30" y1="190" x2="30" y2="5" stroke="currentColor" stroke-width="1.5" />  
<line x1="30" y1="130" x2="270" y2="10" stroke="currentColor" stroke-width="2" />  
<line x1="30" y1="70" x2="150" y2="70" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
<line x1="150" y1="70" x2="150" y2="190" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
<circle cx="150" cy="70" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="10" y="74" font-size="12" fill="currentColor">6</text>  
<text x="146" y="206" font-size="12" fill="currentColor">3</text>  
<text x="165" y="62" font-size="12" fill="currentColor">hole at (3, 6)</text>  
<text x="215" y="40" font-size="12" fill="currentColor">y = x + 3</text>  
</svg>

**Cancel factors, never terms.** You may cancel $(x-3)$ because it multiplies the *whole* top and the *whole* bottom. You may *not* cancel a piece that is added or subtracted inside a sum.

---

#### Two misconceptions, refuted

**Misconception 1: "$\frac{0}{0}$ means the limit does not exist."** Compare two formulas that both give $\frac{0}{0}$ at $x=1$:

| Formula | After cancelling $(x-1)$ | Limit as $x\to 1$ |
| --- | --- | --- |
| $\dfrac{5(x-1)}{x-1}$ | $5$ | $5$ |
| $\dfrac{(x-1)^2}{x-1}$ | $x-1$ | $0$ |

Same $\frac{0}{0}$, different answers. So $\frac{0}{0}$ carries no verdict at all. It only tells you to simplify.

**Misconception 2: "In $\frac{x^2-4}{x-2}$ I can cancel the $x^2$ against the $x$."** The wrong move removes one $x$ from each, leaving $\frac{x-4}{-2}$. Test with a number, $x=3$:

- True value: $\frac{9-4}{3-2}=5$.
- Wrongly "cancelled" value: $\frac{3-4}{-2}=0.5$.

They disagree, so the cancellation is false. The legal route is $\frac{(x-2)(x+2)}{x-2}=x+2$, giving $\lim_{x\to 2}=4$. The wrong route would claim $\frac{2-4}{-2}=1$.

---

#### Move 3: Conjugates (radicals) and complex fractions

**Why conjugates work.** Factoring cannot expose a hidden $(x-a)$ when the vanishing piece is a square root. The conjugate trick uses difference of squares in reverse: $(\sqrt{u}-c)(\sqrt{u}+c)=u-c^2$. The root disappears, and what is left is usually the factor you wanted. Multiplying top and bottom by the same nonzero thing is multiplying by $1$, so the value is unchanged.

**Worked example.** Find $\lim_{x\to 4}\dfrac{\sqrt{x}-2}{x-4}$.

1. **Plug in:** $\frac{2-2}{4-4}=\frac{0}{0}$, so simplify.
2. **Conjugate of the top** $\sqrt{x}-2$ is $\sqrt{x}+2$. Multiply top and bottom by it. This is multiplication by $\frac{\sqrt{x}+2}{\sqrt{x}+2}=1$, valid because $\sqrt{x}+2>0$.
3. **Top becomes** $(\sqrt{x})^2-2^2=x-4$.
4. **Rewrite:** $\dfrac{x-4}{(x-4)(\sqrt{x}+2)}$.
5. **Cancel** $(x-4)$ for $x\neq 4$: $\dfrac{1}{\sqrt{x}+2}$.
6. **Plug in:** $\frac{1}{2+2}=\frac14$.

**Table check:** at $x=4.01$, $\frac{\sqrt{4.01}-2}{0.01}\approx 0.2498$. ✓

---

**Complex fractions (fraction inside a fraction).** Here the vanishing piece hides inside a difference of fractions. The cure is a common denominator, which turns the inner difference into one fraction whose top contains the hidden factor.

**Worked example (concrete, $a=2$).** Find $\lim_{h\to 0}\dfrac{\frac{1}{2+h}-\frac{1}{2}}{h}$.

1. **Plug in $h=0$:** $\frac{\frac12-\frac12}{0}=\frac{0}{0}$.
2. **Common denominator** $2(2+h)$ for the inner difference:

   $$
   \frac{1}{2+h}-\frac12=\frac{2-(2+h)}{2(2+h)}=\frac{-h}{2(2+h)}.
   $$
3. **Divide by $h$** (multiply by $\frac1h$):

   $$
   \frac{-h}{2(2+h)}\cdot\frac1h=\frac{-1}{2(2+h)}\quad(h\neq 0).
   $$
4. **Plug in $h=0$:** $\frac{-1}{2\cdot 2}=-\frac14$.

**Table check:** $h=0.1$ gives $\approx-0.2381$ and $h=0.01$ gives $\approx-0.2488$. ✓

**Generalize.** Replace $2$ by any $a\neq 0$ and the same steps run symbolically:

$$
\frac{1}{a+h}-\frac1a=\frac{a-(a+h)}{a(a+h)}=\frac{-h}{a(a+h)}\ \Rightarrow\ \frac{-1}{a(a+h)}\ \xrightarrow{\,h\to 0\,}\ -\frac{1}{a^2}.
$$

This has the same average-rate shape as the speedometer problem: (output at $a+h$ minus output at $a$) divided by $h$, here for the rule $\frac1x$. Later units will say what the number $-\frac{1}{a^2}$ means. For now it is the number the average rate settles toward.

---

#### Choosing a move

```mermaid
flowchart TD
  A["Plug x = a into the formula"] --> B{"What comes out?"}
  B -->|"a number (denominator not zero)"| C["That number is the limit"]
  B -->|"0 over 0"| D{"What blocks you?"}
  B -->|"nonzero over 0"| E["No number: outputs grow without bound. Stop."]
  D -->|"polynomials"| F["Factor, cancel (x - a), plug in again"]
  D -->|"square root"| G["Multiply top and bottom by the conjugate, cancel, plug in again"]
  D -->|"fraction inside a fraction"| H["Common denominator, divide by h, cancel, plug in again"]
  F --> A
  G --> A
  H --> A
```

---

### Faded Example

**Part 1: factor-and-cancel.** Find $\lim_{x\to -2}\dfrac{x^2+x-2}{x+2}$.

> [!question] Fill in the blanks
>
> 1. Plug in $x=-2$: top $=(-2)^2+(-2)-2=\;\_\_$, bottom $=\;\_\_$. What does this signal?
> 2. Factor $x^2+x-2=(x+2)(\;\_\_\;)$ by finding two numbers with product $-2$ and sum $1$.
> 3. Cancel the common factor and write the simplified formula.
> 4. Plug in again to get the limit.

> [!check]- Answer & Why
>
> 1. Top $=4-2-2=0$ and bottom $=0$, so it is $\frac00$. This signals a hidden $(x+2)$ in the top.
> 2. The numbers are $2$ and $-1$ (product $-2$, sum $1$), so $x^2+x-2=(x+2)(x-1)$. Check by expanding: $x^2-x+2x-2$ ✓.
> 3. $\dfrac{(x+2)(x-1)}{x+2}=x-1$ for $x\neq -2$.
> 4. $(-2)-1=-3$. The limit is $-3$.
>
> *Why:* the vanishing top told us $(x+2)$ must divide it, which is why factoring was worth trying. The cancellation is legal because the limit never examines $x=-2$ itself.

**Part 2: conjugate.** Find $\lim_{h\to 0}\dfrac{\sqrt{1+h}-1}{h}$.

> [!question] Fill in the blanks
>
> 1. Plug in $h=0$. What do you get?
> 2. Multiply top and bottom by the conjugate $\;\_\_\;$.
> 3. Simplify the top using $(\sqrt{u}-1)(\sqrt{u}+1)=u-1$ with $u=1+h$.
> 4. Cancel and plug in.

> [!check]- Answer & Why
>
> 1. $\frac{\sqrt1-1}{0}=\frac00$.
> 2. The conjugate is $\sqrt{1+h}+1$.
> 3. The top becomes $(1+h)-1=h$, so we have $\dfrac{h}{h(\sqrt{1+h}+1)}$.
> 4. Cancel $h$ (valid for $h\neq 0$): $\dfrac{1}{\sqrt{1+h}+1}\to\dfrac{1}{1+1}=\dfrac12$.
>
> *Why:* the conjugate converted the root into the plain factor $h$, which then cancelled the $h$ in the denominator. Table check: $h=0.01$ gives $\approx 0.4988$ ✓.

---

### Boundary Conditions & Failure Modes

**1. Cancellation changes the function only at $x=a$.** The simplified formula and the original agree everywhere else, and the limit only looks everywhere else. So even if someone *defined* $f(3)=100$ for the formula above, the limit would still be $6$. The value at the point and the limit are different questions.

**2. Nonzero over zero is a different animal.** Consider $\lim_{x\to 1}\dfrac{x+1}{x-1}$. Plugging in gives $\frac{2}{0}$. There is no hidden factor $(x-1)$ in the top, so there is nothing to cancel. The table shows what happens:

| $x$ | 0.9 | 0.99 | 1.01 | 1.1 |
| --- | --- | --- | --- | --- |
| $\dfrac{x+1}{x-1}$ | $-19$ | $-199$ | $201$ | $21$ |

The outputs grow in size without bound, and they flip sign across $x=1$. They do not settle toward any number, so there is no limit to compute. No amount of algebra will rescue this case, and trying to "simplify" it is a warning sign that you misread the plug-in result.

**3. Zero over nonzero is fine.** $\lim_{x\to 3}\frac{x^2-9}{x+3}$ plugs in to $\frac{0}{6}=0$. This is just Move 1, and the limit is $0$.

**4. Still $\frac00$ after one round?** Check for a second hidden factor and repeat. Also, tables are sanity checks, not proofs: a table can mislead if you sample too few points.

**5. Conjugate side-condition.** The factor you multiply by must be nonzero near $a$, as $\sqrt{x}+2$ was. Otherwise you are multiplying by $\frac00$, not by $1$.

---

### Bridge: one variable at a time (preview for gradients and the chain rule)

Machine learning and physics deal with quantities that depend on several inputs. The first step toward handling them is a trick you already own: **freeze all inputs but one, then take an ordinary one-variable limit.**

Let $f(x,y)=x^2y$, with $f(2,3)=4\cdot 3=12$.

**Move only $x$ (hold $y=3$):**

$$
\frac{f(2+h,3)-f(2,3)}{h}=\frac{3(2+h)^2-12}{h}=\frac{12h+3h^2}{h}=12+3h\ \xrightarrow{\,h\to 0\,}\ 12.
$$

Plugging in $h=0$ gave $\frac00$, and factoring out $h$ resolved it.

**Move only $y$ (hold $x=2$):**

$$
\frac{f(2,3+h)-f(2,3)}{h}=\frac{4(3+h)-12}{h}=\frac{4h}{h}=4\ \xrightarrow{\,h\to 0\,}\ 4.
$$

So at the point $(2,3)$, nudging $x$ changes the output at rate $12$ per unit, and nudging $y$ changes it at rate $4$ per unit. Packaging those two numbers as the vector $(12, 4)$ is exactly the idea later units will name and use for optimization. Every such number you will ever compute starts as a limit like these. The tools here (plug in, factor, cancel, conjugate, common denominator) are the same tools applied one input at a time.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted): factor-and-cancel  
> Compute $\lim_{x\to 5}\dfrac{x^2-25}{x^2-3x-10}$, showing the plug-in check, the factoring, the cancellation, and the final substitution.

> [!check]- Answer & Why  
> Plug in: top $=0$, bottom $=25-15-10=0$, so $\frac00$. Factor: top $=(x-5)(x+5)$ and bottom $=(x-5)(x+2)$ (numbers with product $-10$ and sum $-3$ are $-5$ and $2$). Cancel $(x-5)$: $\dfrac{x+5}{x+2}$. Plug in: $\dfrac{10}{7}$.
>
> *Why:* both top and bottom vanished, which told us both contained $(x-5)$. Cancelling a shared *factor* is legal; the limit never examines $x=5$.

> [!question] Problem 2 (unassisted): conjugate  
> Compute $\lim_{x\to 0}\dfrac{\sqrt{x+9}-3}{x}$.

> [!check]- Answer & Why  
> Plug in: $\frac{3-3}{0}=\frac00$. Multiply top and bottom by $\sqrt{x+9}+3$. The top becomes $(x+9)-9=x$. So we get $\dfrac{x}{x(\sqrt{x+9}+3)}=\dfrac{1}{\sqrt{x+9}+3}$ for $x\neq0$. Plug in: $\dfrac{1}{3+3}=\dfrac16$.
>
> *Why:* the conjugate turned the root into the plain factor $x$, matching the $x$ below it.

> [!question] Problem 3 (transfer): complex fraction with $x\to a$  
> The target here is a number $a=3$ rather than $h\to 0$. Compute $\lim_{x\to 3}\dfrac{\frac1x-\frac13}{x-3}$.

> [!check]- Answer & Why  
> Plug in: $\frac{\frac13-\frac13}{0}=\frac00$. Common denominator $3x$: $\frac1x-\frac13=\frac{3-x}{3x}$. Divide by $(x-3)$: $\dfrac{3-x}{3x}\cdot\dfrac{1}{x-3}$. Since $3-x=-(x-3)$, this is $\dfrac{-1}{3x}$ for $x\neq 3$. Plug in: $-\dfrac19$.
>
> *Why:* the sign flip $3-x=-(x-3)$ is the key move. It exposes the hidden factor even though it was written "backwards." The answer matches the earlier pattern $-\frac1{a^2}$ with $a=3$.

> [!question] Problem 4 (transfer): classify before computing  
> Without any simplifying, decide what each plug-in tells you, then give the limit if it exists:  
> (a) $\lim_{x\to 3}\dfrac{x^2-9}{x+3}$ (b) $\lim_{x\to 3}\dfrac{x+3}{x^2-9}$

> [!check]- Answer & Why  
> (a) Plugging in gives $\frac{0}{6}=0$, a number with a nonzero denominator. By Move 1 the limit is $0$.  
> (b) Plugging in gives $\frac{6}{0}$, which is nonzero over zero. The top has no factor $(x-3)$ to cancel with, so the outputs grow in size without settling. The limit does not exist as a number.
>
> *Why:* the *position* of the zero matters. A zero on top is harmless; a zero on the bottom with a nonzero top is a blow-up, not a puzzle to simplify.

> [!question] Problem 5 (transfer): one variable at a time  
> Let $g(x,y)=xy^2$ and $g(1,2)=4$. Hold $x=1$ and nudge $y$: compute $\lim_{h\to 0}\dfrac{g(1,2+h)-g(1,2)}{h}$.

> [!check]- Answer & Why  
> $g(1,2+h)=(2+h)^2=4+4h+h^2$. Subtract $4$: $4h+h^2$. Divide by $h$: $4+h$ for $h\neq 0$. Limit as $h\to0$: $4$.
>
> *Why:* plugging in $h=0$ first gives $\frac00$, the signal to expand and factor out $h$. This is the same algebra as the single-variable cases, with the frozen variable acting like a constant.

---

### Retention Anchors

**Decision triggers**

- Always plug in first. A number with a nonzero denominator means you are done.
- $\frac00$ means "simplify, don't conclude." Choose the tool by shape: polynomial → factor; square root → conjugate; fraction inside a fraction → common denominator.
- Nonzero over $0$ means no limit as a number. Stop simplifying.

**Invariants**

- Cancellation changes the function only at $x=a$, and the limit ignores $x=a$.
- You may cancel *factors* that multiply an entire top and an entire bottom, never *terms* inside sums.
- Multiplying top and bottom by the same nonzero quantity changes nothing. That is the legal basis of the conjugate trick.

**Common error traps**

- Reading $\frac00$ as "does not exist" (refuted: $\frac{5(x-1)}{x-1}\to 5$ and $\frac{(x-1)^2}{x-1}\to 0$).
- Cancelling $x^2$ against $x$ in $\frac{x^2-4}{x-2}$ (refuted by testing $x=3$: $5$ versus $0.5$).
- Missing a sign flip such as $3-x=-(x-3)$.
- Trusting a table alone. Use it to *check* algebra, not replace it.

**Looking ahead.** So far, "settles toward" has been judged by tables and by eye. The next unit makes that phrase precise by turning it into a challenge-and-response game.
