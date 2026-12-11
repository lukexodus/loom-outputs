## Zero and Negative Exponents

### Advance Organizer

In an expression like $a^5$, the **base** $a$ is the number being repeated, and the **exponent** $5$ counts the copies: $a\cdot a\cdot a\cdot a\cdot a$.

| You already have | Refresher |
| --- | --- |
| Exponent laws | Counting factors gives $a^m\cdot a^n=a^{m+n}$, and, for $a\neq0$ and $m>n$, $\dfrac{a^m}{a^n}=a^{m-n}$. |
| Fraction operations | Multiply tops together and bottoms together; to divide, multiply by the **reciprocal** (the number that gives a product of 1). |

**The gap:** counting copies makes sense for $a^3$, but "zero copies" or "negative three copies" has no obvious meaning. The quotient law also stops at $m>n$.

**The problem solved:** we will give $a^0$ and $a^{-3}$ meanings that let the old laws keep working. You can then move factors between the top and bottom of a fraction and justify each move.

> [!question] Entry Prediction  
> Commit to an answer for each, with a one-sentence reason.
>
> 1. $5^0$ is: $0$, $1$, $5$, or meaningless?
> 2. $2^{-3}$ is: $-8$, $-6$, $\tfrac18$, or meaningless?

> [!check]- Answer & Why  
> $5^0=1$ and $2^{-3}=\tfrac18$.
>
> - Choosing $0$ for $5^0$ treats "zero copies multiplied" like "zero copies added."
> - Choosing $-8$ or $-6$ lets the minus sign in the exponent move onto the value.
>
> The sections below show why the exponent laws leave only these two answers.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a patch of algae

A patch of pond algae doubles its area every day (a simplified model). **Today** it covers exactly 1 square meter. Let $n$ count days from today, so $n=-2$ means two days ago.

- Moving one day forward **multiplies** the area by 2.
- Moving one day back **divides** the area by 2.
- Two days ago the area was small, but it was still a positive amount.

#### Representational: the pattern

| Day $n$ | Power | Area (square meters) | Step to the next row |
| --- | --- | --- | --- |
| $3$ | $2^3$ | $8$ | $\div 2$ |
| $2$ | $2^2$ | $4$ | $\div 2$ |
| $1$ | $2^1$ | $2$ | $\div 2$ |
| $0$ | $2^0$ | $1$ | $\div 2$ |
| $-1$ | $2^{-1}$ | $\tfrac12$ | $\div 2$ |
| $-2$ | $2^{-2}$ | $\tfrac14$ | $\div 2$ |
| $-3$ | $2^{-3}$ | $\tfrac18$ |  |

On a number line, the values get closer to 0 as the exponent drops, and they all stay to the right of it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 140" width="100%" role="img" aria-label="Powers of 2 on a number line (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Powers of 2 on a number line (svg_diagram)</title>  
<line x1="10" y1="90" x2="630" y2="90" stroke="currentColor" stroke-width="1.5" />  
<line x1="100" y1="80" x2="100" y2="100" stroke="currentColor" stroke-width="2" />  
<text x="100" y="118" text-anchor="middle">0</text>  
<text x="48" y="118" text-anchor="middle">no powers here</text>  
<circle cx="107.75" cy="90" r="3" />  
<circle cx="115.5" cy="90" r="3" />  
<circle cx="131" cy="90" r="3" />  
<circle cx="162" cy="90" r="4" />  
<circle cx="224" cy="90" r="4" />  
<circle cx="348" cy="90" r="4" />  
<circle cx="596" cy="90" r="4" />  
<line x1="125" y1="30" x2="107.75" y2="87" stroke="currentColor" stroke-width="0.8" />  
<line x1="185" y1="50" x2="115.5" y2="87" stroke="currentColor" stroke-width="0.8" />  
<line x1="245" y1="70" x2="131" y2="88" stroke="currentColor" stroke-width="0.8" />  
<text x="128" y="30">2⁻³ = 1/8</text>  
<text x="188" y="50">2⁻² = 1/4</text>  
<text x="248" y="70">2⁻¹ = 1/2</text>  
<text x="162" y="118" text-anchor="middle">2⁰ = 1</text>  
<text x="224" y="118" text-anchor="middle">2¹ = 2</text>  
<text x="348" y="118" text-anchor="middle">2² = 4</text>  
<text x="596" y="118" text-anchor="middle">2³ = 8</text>  
</svg>

#### Abstract: let the product law decide

The table suggests an answer. To justify it for any nonzero base, we set one requirement: **$a^m\cdot a^n=a^{m+n}$ must stay true when an exponent is zero or negative.** Here $n$ is a positive whole number.

```mermaid
flowchart TD
    R["Requirement: the product law keeps holding, with a ≠ 0"]
    R --> Z["Use exponents 0 and n:<br/>a^0 · a^n = a^n"]
    Z --> Z1["Divide by a^n:<br/>a^0 = 1"]
    R --> N["Use exponents -n and n:<br/>a^(-n) · a^n = a^0"]
    Z1 --> N
    N --> N1["Divide by a^n:<br/>a^(-n) = 1 / a^n"]
```

**First, why is $a^n$ safe to divide by?** Pair every $a$ with a $\tfrac1a$:

$$
a^n\cdot\left(\tfrac1a\right)^n=\left(a\cdot\tfrac1a\right)^n=1^n=1
$$

If $a^n$ were $0$, the left side would be $0$, not $1$. So $a^n\neq0$.

**Zero exponent**

| Line | Reason |
| --- | --- |
| $a^0\cdot a^n=a^{0+n}$ | The product law is required to hold |
| $a^0\cdot a^n=a^n$ | $0+n=n$ |
| $a^0=1$ | Divide both sides by $a^n\neq 0$ |

**Negative exponent**

| Line | Reason |
| --- | --- |
| $a^{-n}\cdot a^n=a^{-n+n}$ | The product law is required to hold |
| $a^{-n}\cdot a^n=1$ | $-n+n=0$ and $a^0=1$ |
| $a^{-n}=\dfrac{1}{a^n}$ | Divide both sides by $a^n\neq0$ |

> **The rule:** for $a\neq 0$,
>
> $$
> a^0=1\qquad\text{and}\qquad a^{-n}=\frac{1}{a^n}
> $$
>
> A negative exponent means **the reciprocal of the matching positive power**.

#### Do the laws really survive?

So far we have shown: *if* the product law holds, *then* the values must be these. The converse (these values keep the laws working) needs its own check. Here are sample cases, with $a,b\neq0$:

| Expression | Using the new meanings | What the law predicts |
| --- | --- | --- |
| $a^5\cdot a^{-2}$ | $\dfrac{a^5}{a^2}=a^3$ | $a^{5+(-2)}=a^3$ |
| $a^2\cdot a^{-5}$ | $\dfrac{a^2}{a^5}=\dfrac1{a^3}$ | $a^{-3}$ |
| $a^{-2}\cdot a^{-3}$ | $\dfrac1{a^2}\cdot\dfrac1{a^3}=\dfrac1{a^5}$ | $a^{-5}$ |
| $(a^{-2})^3$ | $\left(\dfrac1{a^2}\right)^3=\dfrac1{a^6}$ | $a^{-6}$ |
| $(ab)^{-2}$ | $\dfrac1{a^2b^2}$ | $a^{-2}b^{-2}$ |

These examples illustrate the pattern; they are not a proof of every case. The general argument uses the same cancelling of factor pairs.

The laws from the last unit work for all **integers** (whole numbers and their opposites: $\ldots,-2,-1,0,1,2,\ldots$), provided no base is zero. In particular, $\dfrac{a^m}{a^n}=a^{m-n}$ no longer needs $m>n$.

#### Worked Example 1: a fraction base

Evaluate $\left(\tfrac23\right)^{-2}$.

| Step | Why this move |
| --- | --- |
| $=\dfrac{1}{(2/3)^2}$ | A negative exponent means reciprocal of the positive power |
| $=\dfrac{1}{4/9}$ | Power of a quotient: square top and bottom |
| $=1\cdot\dfrac94=\dfrac94$ | Dividing is multiplying by the reciprocal |

#### Worked Example 2: letters on both levels

Write $\dfrac{6x^{-2}y^4}{15x^3y^{-1}}$ with positive exponents, where $x,y\neq0$.

| Step | Why this move |
| --- | --- |
| $=\dfrac{6}{15}\cdot\dfrac{x^{-2}}{x^3}\cdot\dfrac{y^4}{y^{-1}}$ | Split into a product of fractions so like bases sit together |
| $=\dfrac25\cdot x^{-2-3}\cdot y^{4-(-1)}$ | Reduce by 3; apply the quotient law |
| $=\dfrac25\cdot x^{-5}y^{5}$ | Subtracting $-1$ is adding $1$ |
| $=\dfrac{2y^5}{5x^5}$ | $x^{-5}=\dfrac1{x^5}$; multiply the fractions |

**Spot check** at $x=1$, $y=2$: the original is $\dfrac{6\cdot16}{15\cdot\frac12}=\dfrac{64}{5}$, and the result is $\dfrac{2\cdot32}{5}=\dfrac{64}{5}$. They agree.

#### Faded Examples: you supply the missing steps

> [!question] Faded Example 1  
> Simplify $(5k^{-3})^{-2}$ for $k\neq0$. Fill in each box and name its reason.
>
> 1. $=5^{-2}\cdot(k^{-3})^{-2}$ (power of a product)
> 2. $=5^{-2}\cdot k^{\square}$
> 3. $=\square$, with positive exponents only

> [!check]- Answer & Why  
> 2. $k^{(-3)(-2)}=k^{6}$, by power of a power. A negative times a negative is positive.  
> 3. $\dfrac{k^6}{25}$, because $5^{-2}=\dfrac1{5^2}$. The exponent $-2$ applies to the $5$ as well as to $k^{-3}$, since both are inside the parentheses.

> [!question] Faded Example 2  
> Write $\dfrac{m^2n^{-5}}{m^{-4}n^{-2}}$ with positive exponents, where $m,n\neq0$. Your first move is to pair like bases. Finish it, giving a reason for each line.

> [!check]- Answer & Why
>
> - $m^{2-(-4)}\cdot n^{-5-(-2)}$, by the quotient law on each base.
> - $=m^6n^{-3}$, since subtracting a negative adds its opposite.
> - $=\dfrac{m^6}{n^3}$, since $n^{-3}$ is the reciprocal of $n^3$.

### First-Principles Mechanism & Misconceptions

#### Why it works

Lowering the exponent by 1 **undoes one multiplication by $a$**, which means dividing by $a$.

- **Zero exponent:** no net factors of $a$ remain. Multiplication with nothing left over gives $1$, the multiplicative identity. (Zero is the identity for *addition*.)
- **Negative exponent:** the surplus factors are on the bottom. For example, $\dfrac{a^2}{a^5}$ cancels two pairs and leaves three factors of $a$ in the denominator.

#### Boundary conditions: base zero

- **$0^{-n}$ is undefined.** It would require $\dfrac{1}{0^n}=\dfrac10$.
- **$0^0$ is not settled by this argument.** We cannot divide by $0^n$, and $0^0\cdot 0=0$ would be true whatever number $0^0$ were. This unit leaves it unassigned. Some areas of mathematics define $0^0=1$ by convention.

#### Misconception 1: "A negative exponent makes the value negative"

> [!question] Predict  
> A classmate says $4^{-2}=-16$. Test that claim by multiplying it by $4^2$. What should the product be?

> [!check]- Answer & Why  
> **Refute:** the product law requires $4^{-2}\cdot4^2=4^0=1$. The claim gives $(-16)(16)=-256$, so it is false.
>
> **Repair:** $4^{-2}=\dfrac1{16}$. The minus sign in the exponent says *take the reciprocal*. The sign of the value comes from the base and any minus sign in front. For instance, $(-4)^{-3}=-\dfrac1{64}$ is negative because the base is negative and the number of factors is odd.

#### Misconception 2: "$a^0=0$, because there are zero copies"

> [!question] Predict  
> If $7^0$ were $0$, what would $7^0\cdot 7^2$ equal? What does the product law say it must equal?

> [!check]- Answer & Why  
> **Refute:** the claim gives $0\cdot49=0$. The product law gives $7^{0+2}=49$. These disagree.
>
> **Repair:** $7^0=1$. Multiplying by $7^0$ must leave $7^2$ unchanged, and only $1$ does that.

### Contrasting Cases

An exponent applies only to what it is directly attached to. Operation precedence and parentheses decide what that is.

| Looks similar | Meaning | Looks similar | Meaning |
| --- | --- | --- | --- |
| $3x^{-2}$ | $\dfrac{3}{x^2}$ | $(3x)^{-2}$ | $\dfrac{1}{9x^2}$ |
| $3x^0$ | $3$ | $(3x)^0$ | $1$ |
| $(-2)^{-2}$ | $\dfrac14$ | $-2^{-2}$ | $-\dfrac14$ |
| $(-5)^0$ | $1$ | $-5^0$ | $-1$ |

(Every entry with $x$ assumes $x\neq0$.)

**Non-example: the rule does not split a sum.**

| Correct | Incorrect shortcut |
| --- | --- |
| $(2+3)^{-1}=\dfrac15$ | $2^{-1}+3^{-1}=\dfrac12+\dfrac13=\dfrac56$ |

The grouped sum is **one base**, so take the reciprocal of the whole sum. Since $\tfrac15\neq\tfrac56$, this counterexample shows the two expressions are not equal in general.

### Exit Check (Unassisted Production)

Work these without looking back, writing a reason beside each line.

> [!question] 1. Mechanism recall  
> Starting only from the requirement that $a^m\cdot a^n=a^{m+n}$ keeps holding, derive $a^0$ and $a^{-n}$. Say where you need $a\neq0$.

> [!check]- Answer & Why
>
> - $a^0\cdot a^n=a^n$. Dividing by $a^n$ gives $a^0=1$.
> - $a^{-n}\cdot a^n=a^0=1$. Dividing by $a^n$ gives $a^{-n}=\dfrac1{a^n}$.
>
> $a\neq0$ guarantees $a^n\neq0$, so both divisions are allowed.

> [!question] 2. Discrimination  
> Which of these equal $\tfrac19$? $\quad 3^{-2},\quad (-3)^{-2},\quad -3^{-2},\quad -3^{2},\quad \left(\tfrac13\right)^{2}$

> [!check]- Answer & Why  
> $3^{-2}$, $(-3)^{-2}$, and $\left(\tfrac13\right)^2$.
>
> - $(-3)^{-2}=\dfrac{1}{(-3)(-3)}=\dfrac19$.
> - $-3^{-2}=-\dfrac19$, because the exponent acts before the leading minus.
> - $-3^2=-9$.

> [!question] 3. Novel transfer  
> (a) A 5-gram sample loses half its mass each day (a simplified model). With $n$ days counted from today, its mass is $M=5\cdot2^{-n}$ grams. Find $M$ at $n=0$, $n=2$, and $n=-3$, and interpret the last one.
>
> (b) Solve $y=kx^{-2}$ for $k$, where $x\neq0$.

> [!check]- Answer & Why  
> **(a)**
>
> - $n=0$: $5\cdot1=5$ grams, today's mass.
> - $n=2$: $5\cdot\tfrac14=\tfrac54$ grams.
> - $n=-3$: $5\cdot 2^{-(-3)}=5\cdot 2^3=40$ grams, the mass three days ago. A negative input made the exponent positive.
>
> **(b)**
>
> - $y=\dfrac{k}{x^2}$, by the meaning of $x^{-2}$.
> - $k=yx^2$, by multiplying both sides by $x^2\neq0$, which is reversible.

> [!question] 4. Spiral link  
> For $a,b\neq0$ and a positive whole number $n$, show that $\left(\dfrac ab\right)^{-n}=\left(\dfrac ba\right)^{n}$. Use fraction division and an exponent law.

> [!check]- Answer & Why
>
| Line | Reason |
| --- | --- |
| $\left(\dfrac ab\right)^{-n}=\dfrac{1}{(a/b)^n}$ | Meaning of a negative exponent |
| $=\dfrac{1}{a^n/b^n}$ | Power of a quotient |
| $=\dfrac{b^n}{a^n}$ | Multiply 1 by the reciprocal |
| $=\left(\dfrac ba\right)^n$ | Power of a quotient, read backwards |
>
> The condition $a,b\neq0$ keeps every denominator nonzero.

### Retention Anchors

**Primitives** (for $a\neq0$)

- $a^0=1$
- $a^{-n}=\dfrac1{a^n}$

**Causal edges**

- Product law must keep holding → $a^0=1$ → $a^{-n}$ is the reciprocal of $a^n$.
- Exponent down by 1 → divide by the base once.
- Base $0$ → the division step fails → $0^{-n}$ is undefined, and this argument does not fix $0^0$.

**Refuted**

- "Negative exponent, negative value": $4^{-2}=\tfrac1{16}$.
- "Zero exponent, zero value": $7^0=1$.
- "Reciprocals split over sums": $(2+3)^{-1}\neq 2^{-1}+3^{-1}$.
