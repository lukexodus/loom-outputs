## Algebra I: multi-step rewriting

### Advance Organizer

**Goal.** By the end of this unit you can take a formula like $T(n) = 2T(n/2) + n$, replace one piece of it with a different expression, and simplify the result one small, justified step at a time.

**What you already have.**

- *Rearranging a single equation for one unknown:* you can move terms across an equals sign (doing the same thing to both sides) until one variable stands alone.
- *Sets, functions, and sequences (ch00.it03):* a function is a rule that turns an input into an output, so $T(n)$ means "the output of the rule $T$ when the input is $n$." A sequence is a function whose inputs are $0, 1, 2, \dots$

**Three new tools.**

1. **Expanding and factoring.** Expanding turns a product like $3(x+2)$ into a sum $3x + 6$. Factoring runs it backwards: $3x + 6$ becomes $3(x+2)$.
2. **Substituting an expression for a symbol.** Replace a symbol with a whole expression, wrapped in parentheses.
3. **Simplifying fractions and nested fractions.** Combine, cancel, and flatten fractions.

**When this procedure applies.** Whenever a formula describes a quantity in terms of a *smaller version of itself* and you want to see what happens after unrolling it once or twice. Later chapters rely on this constantly. Algorithm running times are often written exactly this way, and you will derive them by repeated substitution.

---

> [!question] Entry Prediction  
> A function is given by the rule $f(x) = 2f(x/2) + x$, and you are told that $f(x/2) = 2f(x/4) + x/2$ (the same rule, applied to the input $x/2$). A student replaces $f(x/2)$ in the first formula and writes:
>
> $f(x) = 2 \cdot 2f(x/4) + x/2 + x$
>
> Is this correct? What is wrong, if anything?
>
> > [!check]- Answer & Why  
> > It is **not** correct. The student dropped the parentheses. The symbol $f(x/2)$ is being multiplied by $2$, and the replacement is a *sum* of two terms, so the multiplication must apply to *both* terms. The correct substitution is
> >
> > $$
> > f(x) = 2\big(2f(x/4) + x/2\big) + x.
> > $$
> >
> > The student's version multiplies only the first term by $2$, which silently loses a factor of 2 on $x/2$. The habit to build: **a substituted expression always goes in parentheses**, and you only remove the parentheses by expanding.

---

### Conceptual Why + Worked Example

#### Why substitution is legal

If two things are equal, you may swap one for the other anywhere. This is the same rule you used when rearranging equations. If we know $T(n/2) = 2T(n/4) + n/2$, then in any formula containing $T(n/2)$ we may erase that symbol and write the right-hand side in its place. Nothing about the *value* changes, only how it is written.

The parentheses matter because the symbol $T(n/2)$ acted as **one single object**. When you replace it with an expression of several terms, the parentheses keep those terms bundled together as one object, so everything the symbol was being multiplied or divided by still applies to the whole bundle.

#### Why expanding is legal

Expanding rests on one fact, the **distributive law**: multiplying a bundle by a number is the same as multiplying each item in the bundle by that number.

Concrete check with numbers: $3 \times (4 + 5) = 3 \times 9 = 27$, and $3\times 4 + 3 \times 5 = 12 + 15 = 27$. ✓

In symbols: $a(b + c) = ab + ac$.

#### Representational step: tracking pieces in a table

Before using letters only, watch the pieces of one substitution in a table. We start with $T(n) = 2T(n/2) + n$ and want to rewrite it using $T(n/2) = 2T(n/4) + n/2$.

| Piece of the formula | What it is | What happens to it |
| --- | --- | --- |
| $2$ (front) | multiplier | stays, applies to the *whole* bundle |
| $T(n/2)$ | symbol to replace | replaced by $\big(2T(n/4) + n/2\big)$ |
| $+\,n$ | leftover term | untouched, just carried along |

#### Complete worked example

**Task.** Starting from

$$
T(n) = 2T(n/2) + n \qquad (1)
$$

substitute the same rule for $T(n/2)$, and simplify.

**Step 1: Write the rule for the smaller input.** Rule (1) works for *any* input, so replace $n$ everywhere by $n/2$:

$$
T(n/2) = 2T\!\left(\frac{n/2}{2}\right) + \frac{n}{2}.
$$

*Rationale:* a function rule is a rule for every input. Feeding it $n/2$ means writing $n/2$ wherever $n$ appeared. Note the new inner input $\frac{n/2}{2}$ is a **nested fraction**, a fraction whose numerator is itself a fraction.

**Step 2: Simplify the nested fraction.** Dividing by 2 is the same as multiplying by $\tfrac12$:

$$
\frac{n/2}{2} = \frac{n}{2}\cdot\frac{1}{2} = \frac{n}{4}.
$$

*Rationale:* "divide by 2" means "multiply by the reciprocal." The two denominators multiply, giving $2 \cdot 2 = 4$. Now

$$
T(n/2) = 2T\!\left(\frac n4\right) + \frac n2. \qquad (2)
$$

**Step 3: Substitute (2) into (1), with parentheses.**

$$
T(n) = 2\cdot\Big(2T\!\left(\tfrac n4\right) + \tfrac n2\Big) + n.
$$

*Rationale:* the bundle replaces the single symbol $T(n/2)$, so it sits inside parentheses, with the $2$ still in front.

**Step 4: Expand using the distributive law.**

$$
T(n) = 2\cdot 2T\!\left(\tfrac n4\right) + 2\cdot\tfrac n2 + n.
$$

*Rationale:* the front $2$ multiplies each term of the bundle: first $2T(n/4)$, then $n/2$.

**Step 5: Simplify each product.**

- $2 \cdot 2 T(n/4) = 4T(n/4)$.
- $2 \cdot \dfrac n2 = n$ (the $2$s cancel).

$$
T(n) = 4T\!\left(\tfrac n4\right) + n + n.
$$

**Step 6: Combine like terms.** $n + n = 2n$ (one $n$ plus one $n$ is two $n$'s):

$$
\boxed{T(n) = 4T\!\left(\tfrac n4\right) + 2n}.
$$

**Pattern to notice.** After one substitution the multiplier doubled ($2 \to 4$), the input halved again ($n/2 \to n/4$), and the leftover term became $2n$. Every step was justified by one of: *same rule for a new input*, *simplify a nested fraction*, *distribute*, *combine like terms*.

```mermaid
flowchart TD
    A["T(n) = 2·T(n/2) + n"] --> B["Rule for n/2: T(n/2) = 2·T(n/4) + n/2"]
    B --> C["Substitute with parentheses: 2·( 2·T(n/4) + n/2 ) + n"]
    C --> D["Expand: 4·T(n/4) + n + n"]
    D --> E["Combine: 4·T(n/4) + 2n"]
```

---

#### Fractions: the three moves you need

Nested fractions and sums of fractions appear constantly when unrolling formulas. These three moves cover everything in this unit.

| Move | Rule | Example |
| --- | --- | --- |
| Divide by a number = multiply by its reciprocal | $\dfrac{a/b}{c} = \dfrac{a}{b\,c}$ | $\dfrac{n/2}{2} = \dfrac{n}{4}$ |
| Cancel a common factor top and bottom | $\dfrac{k\,a}{k\,b} = \dfrac ab$ (for $k \neq 0$) | $\dfrac{4n}{8} = \dfrac n2$ |
| Add fractions with a common denominator | $\dfrac ac + \dfrac bc = \dfrac{a+b}{c}$ | $\dfrac n4 + \dfrac n4 = \dfrac{2n}{4} = \dfrac n2$ |

If denominators differ, first rewrite one so they match: $\dfrac n2 + \dfrac n4 = \dfrac{2n}{4} + \dfrac n4 = \dfrac{3n}{4}$.

#### Factoring: expanding in reverse

Factoring pulls out something common to every term, which helps when you want to see structure. For example,

$$
n + n + n = 3n, \qquad 4n + 2n = 2n\,(2 + 1) = 6n, \qquad 6T + 9 = 3(2T + 3).
$$

To check any factoring, expand it again and see whether you recover the original.

---

### Faded Example

**Task.** Continue the unrolling. Starting from the result of the worked example,

$$
T(n) = 4T\!\left(\tfrac n4\right) + 2n, \qquad (3)
$$

substitute the rule for $T(n/4)$ and simplify.

I'll do the first steps; you fill in the blanks.

**Step 1 (given): Rule for the input $n/4$.** Replace $n$ by $n/4$ in rule (1):

$$
T\!\left(\tfrac n4\right) = 2T\!\left(\tfrac{n/4}{2}\right) + \tfrac n4.
$$

**Step 2 (you):** Simplify the nested fraction $\dfrac{n/4}{2}$.

**Step 3 (you):** Substitute the resulting formula for $T(n/4)$ into (3), writing the bundle in parentheses.

**Step 4 (you):** Expand, simplify each product, and combine like terms. Give the final form $T(n) = \square\, T(\tfrac{n}{\square}) + \square\, n$.

> [!question] Fill in Steps 2 to 4  
> Work them on paper first, then open the key.
>
> > [!check]- Answer & Why  
> > **Step 2:** $\dfrac{n/4}{2} = \dfrac n4 \cdot \dfrac12 = \dfrac n8$. So $T(n/4) = 2T(n/8) + n/4$.
> >
> > **Step 3:** $T(n) = 4\Big(2T\!\left(\tfrac n8\right) + \tfrac n4\Big) + 2n$. The $4$ multiplies the *whole* bundle, which is why the parentheses are needed.
> >
> > **Step 4:** Expand: $4\cdot 2T(n/8) + 4\cdot\tfrac n4 + 2n = 8T(n/8) + n + 2n$. The product $4 \cdot \tfrac n4$ simplifies to $n$ because the $4$s cancel. Combine: $n + 2n = 3n$.
> >
> > $$
> > T(n) = 8\,T\!\left(\tfrac n8\right) + 3n.
> > $$
> >
> > **Why this matters:** compare the three forms. After 1 substitution: $2T(n/2) + n$; after 2: $4T(n/4) + 2n$; after 3: $8T(n/8) + 3n$. The multiplier and the denominator are always equal, and the coefficient of $n$ counts the substitutions done. Spotting such a pattern is the point of careful, step-by-step rewriting. (This is a pattern observed from three cases, not yet a proof. Proving it holds for every number of substitutions is a later skill.)

---

### Boundary Conditions & Failure Modes

Rewriting is only as safe as each individual step. These are the places it breaks, with the two most common false "rules" first.

**Failure 1: splitting a sum in the denominator.** It is tempting to write

$$
\frac{a}{b+c} \;\overset{?}{=}\; \frac ab + \frac ac. \quad \text{(FALSE)}
$$

*Refutation by numbers:* take $a = 1$, $b = 1$, $c = 1$. The left side is $\dfrac{1}{1+1} = \dfrac12$. The right side is $\dfrac11 + \dfrac11 = 2$. Since $\tfrac12 \neq 2$, the "rule" is false.  
*What is true:* you may split a sum in the **numerator**: $\dfrac{b+c}{a} = \dfrac ba + \dfrac ca$. Dividing a bundle by $a$ divides each item. But a sum in the **denominator** is one indivisible quantity.

**Failure 2: squaring a sum term by term.** It is tempting to write

$$
(a+b)^2 \;\overset{?}{=}\; a^2 + b^2. \quad \text{(FALSE)}
$$

*Refutation by numbers:* take $a = 3$, $b = 4$. The left side is $7^2 = 49$. The right side is $9 + 16 = 25$.  
*What is true:* "squared" means "multiplied by itself," so expand the product with the distributive law, every term times every term:

$$
(a+b)(a+b) = a\cdot a + a\cdot b + b\cdot a + b\cdot b = a^2 + 2ab + b^2.
$$

Check: $9 + 24 + 16 = 49$ ✓. The middle term $2ab$ is exactly what the false rule misses.

**Failure 3: dropping parentheses on substitution.** This is the error from the Entry Prediction. Substituting a multi-term expression without parentheses changes what the surrounding multiplier or minus sign applies to. A minus sign is the nastiest case: $5 - (x - 2) = 5 - x + 2$, not $5 - x - 2$. Distributing the minus flips *both* signs inside.

**Failure 4: cancelling terms instead of factors.** You may cancel something that multiplies the *entire* top and the *entire* bottom:

$$
\frac{2n + 4}{2} = \frac{2(n+2)}{2} = n + 2 \quad\checkmark \qquad \text{but} \qquad \frac{2 + n}{2} \neq 1 + n \;\;\text{(the 2s are terms, not factors).}
$$

Numeric check of the second: $n = 4$ gives $\dfrac{6}{2} = 3$, but $1 + 4 = 5$. If in doubt, factor first, then cancel.

**Failure 5: substituting into the wrong place.** The rule $T(n/2) = \dots$ replaces only the symbol $T(n/2)$. It does not replace a bare $n$, and it does not replace $T(n)$ on the left side. Match the *whole* symbol, input included.

**Safety net for every step:** plug in a small number (such as $n = 8$) before and after a rewrite. If the two sides disagree, the rewrite was wrong. Agreement on one number does not prove a rewrite right, but disagreement proves it wrong, and that is a cheap, powerful check.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> A function satisfies the rule
>
> $$
> S(n) = 3S(n/3) + 2n.
> $$
>
> (a) Write the rule for the input $n/3$, and simplify the nested fraction that appears.  
> (b) Substitute it into the original rule, using parentheses, then expand and combine like terms.  
> (c) Check your final formula with the number $n = 9$, assuming the rule gives $S(3) = 3S(1) + 6$ and $S(9) = 3S(3) + 18$.
>
> > [!check]- Answer & Why  
> > **(a)** Replace $n$ by $n/3$: $S(n/3) = 3S\!\left(\tfrac{n/3}{3}\right) + 2\cdot\tfrac n3$. The nested fraction is $\dfrac{n/3}{3} = \dfrac n9$. So $S(n/3) = 3S(n/9) + \dfrac{2n}{3}$.
> >
> > **(b)** $S(n) = 3\Big(3S\!\left(\tfrac n9\right) + \tfrac{2n}{3}\Big) + 2n = 9S\!\left(\tfrac n9\right) + 3\cdot\tfrac{2n}{3} + 2n = 9S\!\left(\tfrac n9\right) + 2n + 2n$, which combines to
> >
> > $$
> > S(n) = 9\,S\!\left(\tfrac n9\right) + 4n.
> > $$
> >
> > The $3$ in front multiplied *both* terms of the bundle, and $3\cdot\frac{2n}{3}$ simplified to $2n$ because the $3$s cancel.
> >
> > **(c)** With $n = 9$ the new formula says $S(9) = 9S(1) + 36$. The original rules give $S(9) = 3S(3) + 18 = 3\big(3S(1) + 6\big) + 18 = 9S(1) + 18 + 18 = 9S(1) + 36$. ✓ Both routes agree, which is evidence (not proof) that the rewriting is right. If you had dropped the parentheses in (b), you would get $9S(n/9) + \tfrac{2n}{3} + 2n$, and the $n = 9$ check would give $9S(1) + 6 + 18 = 9S(1) + 24 \neq 9S(1) + 36$, which catches the error.

> [!question] Problem 2: Transfer (a different shape of formula)  
> A quantity obeys $R(n) = R(n/2) + 4$ (no multiplier in front, and a constant instead of $n$).  
> (a) Substitute the rule for $R(n/2)$ and simplify to get a formula in terms of $R(n/4)$.  
> (b) Do it once more to get a formula in terms of $R(n/8)$. What pattern do you see in the constant term?  
> (c) A classmate says the pattern after $k$ substitutions should be $R(n) = R(n/2^k) + 4k$ and concludes it from the two cases you computed. Is a conclusion from two cases fully justified?
>
> > [!check]- Answer & Why  
> > **(a)** $R(n/2) = R(n/4) + 4$. Substituting: $R(n) = \big(R(n/4) + 4\big) + 4 = R(n/4) + 8$. (Parentheses are harmless here because there is no multiplier, but keeping the habit costs nothing.)
> >
> > **(b)** $R(n/4) = R(n/8) + 4$, so $R(n) = \big(R(n/8) + 4\big) + 8 = R(n/8) + 12$. The constant goes $4, 8, 12$: it grows by $4$ per substitution.
> >
> > **(c)** The classmate's formula matches the observed cases ($k = 1$: $+4$; $k=2$: $+8$; $k=3$: $+12$). But two or three matching cases are a **pattern, not a proof**. [Inference] The pattern is very likely true here, because each substitution visibly adds the same $4$. Making that airtight for every $k$ requires a proof technique you have not met yet, so for now treat the formula as a well-supported conjecture.
> >
> > **Why this transfers:** the *method* (rule for the smaller input, simplify the nested fraction, substitute in parentheses, expand, combine) is identical even though the formula has a different shape. Only the bookkeeping differs: here nothing multiplies, so the leftover constants simply add up.

---

### Retention Anchors

**Decision triggers (when you see X, do Y)**

- *You see a formula with a smaller version of itself inside* → write the rule for the smaller input first, **in a separate line**, then substitute.
- *You are replacing a symbol with a multi-term expression* → wrap it in **parentheses** immediately.
- *You see a fraction on top of a number (or a fraction inside a function's input)* → turn "divide by $c$" into "multiply by $\tfrac1c$," then multiply the denominators.
- *You are unsure a rewrite is legal* → test it with one small number on both sides.

**Invariants (what must stay true through every rewrite)**

- Both sides stay equal to the *original* formula for every input.
- Every multiplier outside a bundle reaches **every** term inside it.
- Only whole factors cancel, never lone terms.

**Common error traps**

| Trap | Why it fails | Quick refutation |
| --- | --- | --- |
| $\dfrac{a}{b+c} = \dfrac ab + \dfrac ac$ | A sum in the denominator is one quantity | $a=b=c=1$: $\tfrac12 \ne 2$ |
| $(a+b)^2 = a^2 + b^2$ | Misses the cross term $2ab$ | $a=3,b=4$: $49 \ne 25$ |
| Substituting without parentheses | Multiplier or minus sign reaches only the first term | $5-(x-2) \ne 5-x-2$ |
| $\dfrac{2+n}{2} = 1 + n$ | Cancelled a term, not a factor | $n=4$: $3 \ne 5$ |

**Spiral link (ch00.it03).** In that unit, a function was a rule from inputs to outputs, and a sequence was a function on $0,1,2,\dots$ Here you used that rule *repeatedly*: the same rule applied to the new inputs $n/2$, $n/4$, $n/8$. Next unit (ch00.it07, Algebra II) will give you tools for comparing sizes and bounding expressions, which you will need once you want to say *how big* these rewritten formulas get.
