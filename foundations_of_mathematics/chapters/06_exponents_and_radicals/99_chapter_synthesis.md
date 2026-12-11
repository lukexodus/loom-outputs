## Chapter 6 Synthesis: Exponents and Radicals

Each idea in this chapter grows from one starting point: **an exponent counts factors of a base**. Zero and negative exponents are the values that keep those counting laws true below 1. Roots are the values that keep the power-of-a-power law true for fractional exponents. Simplifying radicals is the product and quotient laws used in reverse.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["a^n = n factors of a<br/>(positive whole n)"] --> B["Product law: add exponents<br/>a^m · a^n = a^(m+n)"]
    A --> C["Quotient law: subtract exponents<br/>a^m / a^n = a^(m-n), a ≠ 0"]
    A --> D["Power of a power: multiply<br/>(a^m)^n = a^(mn)"]
    A --> E["Power of product / quotient<br/>(ab)^n = a^n b^n"]

    B -->|"keep product law true at n = 0"| F["a^0 = 1 (a ≠ 0)"]
    C -->|"let m = n"| F
    F -->|"a^n · a^(-n) must equal a^0"| G["a^(-n) = 1 / a^n<br/>reciprocal, not negative"]

    D -->|"force (a^(1/n))^n = a"| H["a^(1/n) = nth root of a"]
    H --> I["Principal root: one output<br/>even n → nonnegative"]
    I --> J["sqrt(x^2) = |x|"]
    H --> K["a^(m/n) = (nth root of a)^m<br/>a > 0"]
    G --> L["a^(-m/n) = 1 / a^(m/n)"]
    K --> L

    E -->|"run with exponent 1/n"| M["nth root of ab = nth root of a · nth root of b"]
    M --> N["Simplify: extract groups of n equal primes"]
    M --> O["Rationalize: multiply by sqrt(a)/sqrt(a) = 1"]

    P["Boundary: no law splits over + or -"] -.blocks.-> B
    P -.blocks.-> M
    Q["Boundary: base 0 breaks division"] -.blocks.-> G
    R["Boundary: even root of a negative has no real value"] -.blocks.-> H
```

### Side-by-Side Discrimination Table

| Confusable pair | A means / use when | B means / use when | Typical failure | 10-second test |
| --- | --- | --- | --- | --- |
| $a^{-n}$ vs. $-a^n$ | $a^{-n}=\tfrac{1}{a^n}$, a **reciprocal**. The sign of the exponent tells you whether to flip. | $-a^n$ is the **opposite** of $a^n$. The sign is outside the power. | Reading $4^{-2}$ as $-16$. | $4^{-2}\cdot 4^{2}$ must equal $4^0=1$. Only $\tfrac1{16}$ works. |
| $a^{1/n}$ vs. $a^{-n}$ | A fractional exponent takes a **root**: $9^{1/2}=3$. | A negative exponent takes a **reciprocal**: $9^{-2}=\tfrac1{81}$. | Treating $9^{1/2}$ as $\tfrac19$ or $\tfrac92$. | Ask what you raise to the 2nd power to get back 9. |
| $-3^2$ vs. $(-3)^2$ | An exponent binds only to its immediate base: $-3^2=-(3^2)=-9$. | Parentheses make the base $-3$: $(-3)^2=9$. | Squaring the sign when no parentheses are present. | Circle the base that sits directly under the exponent. |
| $(ab)^n$ vs. $(a+b)^n$ | A product gets the exponent on each factor: $(2\cdot5)^2=4\cdot25$. | A sum must be **evaluated inside first**: $(2+5)^2=49$. | Writing $(a+b)^2=a^2+b^2$, which drops the cross rectangles. | Plug in $a=b=1$: $4\neq2$. |
| $\sqrt{ab}$ vs. $\sqrt{a+b}$ | You may split a product (or quotient) under a root, for $a,b\ge0$. | A sum or difference under a root stays together. Evaluate it first. | $\sqrt{9+16}=3+4=7$. | The true value is $\sqrt{25}=5$. |
| $\sqrt{9}$ vs. solving $x^2=9$ | $\sqrt{9}=3$ only. The symbol is a function with one principal output. | The equation $x^2=9$ has **two** solutions, $x=\pm3$. | Writing $\sqrt9=\pm3$, which chains to $3=-3$. | Ask: is this a symbol to evaluate or an equation to solve? |
| $\sqrt{x^2}$ vs. $(\sqrt{x})^2$ | $\sqrt{x^2}=\lvert x\rvert$ for **every** real $x$. | $(\sqrt x)^2=x$, defined only when $x\ge0$. | Writing $\sqrt{(-5)^2}=-5$. | Compute inside out: $\sqrt{25}=5$. |
| $a^0$ vs. $0^n$ | $a^0=1$ for $a\neq0$. The zero exponent gives an **empty product**. | $0^n=0$ for positive $n$, and $0^{-n}$ is **undefined**. | $7^0=0$, or $0^{-2}=0$. | For $7^0$, use $7^3/7^3=1$. For $0^{-2}$, it would be $\tfrac{1}{0^2}=\tfrac{1}{0}$, so stop. |
| $\sqrt[3]{-8}$ vs. $\sqrt{-4}$ | An odd root of a negative is real: $-2$, because $(-2)^3=-8$. | An even root of a negative has **no real value**. | Saying $\sqrt{-4}=-2$. | $(-2)^2=4\neq-4$. |
| Product law vs. "same base first" | $a^m a^n=a^{m+n}$ needs **one** base. | With different bases, rewrite first ($8=2^3$) or evaluate. | $2^3\cdot3^2=6^5$. | $72\neq7776$. |

### Interleaved Practice Set

> [!question] Problem 1 — One expression, three units  
> Simplify to a single whole number, without a calculator:
>
> $$
> \frac{2^5\cdot 2^{-3}}{4^{1/2}}
> $$

> [!check]- Answer & Why  
> **Answer: $2$**
>
> 1. **Numerator (product law plus negative exponents).** It has the same base, so add the exponents: $2^{5+(-3)}=2^2=4$. As a check, $2^{-3}=\tfrac18$, and $32\cdot\tfrac18=4$.
> 2. **Denominator (rational exponents).** $4^{1/2}=\sqrt4=2$, the principal root. Another route is to rewrite the base: $4^{1/2}=(2^2)^{1/2}=2^{1}$ by the power-of-a-power law.
> 3. **Quotient:** $\tfrac{4}{2}=2$, or in exponent form $2^{2-1}=2^1$.
>
> **Discrimination point:** $4^{1/2}$ is a root, not a reciprocal. Reading it as $\tfrac14$ gives $16$, which is wrong.

> [!question] Problem 2 — Absolute value meets simplification  
> Simplify $\sqrt{50x^2}$ for **any** real number $x$. Then evaluate your answer at $x=-3$ and check it against a direct computation.

> [!check]- Answer & Why  
> **Answer: $5\lvert x\rvert\sqrt2$**
>
> 1. **Prime-factor the radicand (Simplifying Radicals):** $50x^2 = 2\cdot5\cdot5\cdot x\cdot x$.
> 2. **Extract pairs.** The index is 2, so the group size is 2. The pair $5\cdot5$ exits as $5$. The pair $x\cdot x$ exits as $\sqrt{x^2}=\lvert x\rvert$, from the Roots unit. The lone $2$ stays inside.
> 3. **Check at $x=-3$.**
>    - Formula: $5\cdot3\cdot\sqrt2=15\sqrt2\approx21.21$.
>    - Direct: $\sqrt{50\cdot9}=\sqrt{450}\approx21.21$. ✓
>    - Without the absolute value you would get $-15\sqrt2<0$, but a principal square root is never negative.

> [!question] Problem 3 — Rationalize, then convert  
> Rewrite $\dfrac{6}{\sqrt{12}}$ with no radical in the denominator. Fully simplify it, then express the result as a power of a single prime.

> [!check]- Answer & Why  
> **Answer: $\sqrt3 = 3^{1/2}$**
>
> 1. **Simplify the radical first.** $\sqrt{12}=\sqrt{2\cdot2\cdot3}=2\sqrt3$. This gives $\dfrac{6}{2\sqrt3}=\dfrac{3}{\sqrt3}$.
> 2. **Rationalize by multiplying by $\tfrac{\sqrt3}{\sqrt3}=1$:** $\dfrac{3\sqrt3}{3}=\sqrt3$. Both the top and the bottom were multiplied.
> 3. **Convert:** $\sqrt3=3^{1/2}$.
> 4. **Exponent-only cross-check:** $\dfrac{3}{3^{1/2}}=3^{1-1/2}=3^{1/2}$. This uses the quotient law, which carries over to rational exponents for positive bases.
> 5. **Decimal check:** $6/\sqrt{12}\approx6/3.464\approx1.732\approx\sqrt3$. ✓
>
> **Spiral link:** Reducing $\tfrac{6}{2}$ to $3$ is the common-factor move from ch00.it05.

> [!question] Problem 4 — Error audit  
> A student hands in this work. Find the error in each line and give the correct value.
>
> 1. $(9+16)^{1/2}=9^{1/2}+16^{1/2}=7$
> 2. $8^{-2/3}=-4$
> 3. $(-2)^0 + 0^{3} = 0$

> [!check]- Answer & Why
>
> 1. **Error:** the exponent was distributed over a **sum**, but no law permits that. **Correct:** $25^{1/2}=5$.
> 2. **Error:** the negative exponent was read as a negative value. **Correct:** $8^{-2/3}=\dfrac{1}{8^{2/3}}=\dfrac{1}{(\sqrt[3]8)^2}=\dfrac{1}{2^2}=\dfrac14$. This combines the Zero-and-Negative unit (reciprocal) with the Rational Exponents unit (root, then power).
> 3. **Error:** $(-2)^0$ was treated as $0$. The base is nonzero, so $(-2)^0=1$, while $0^3=0$. **Correct:** $1+0=1$.
>
> **Pattern:** Each mistake applies a rule outside its boundary. The fix each time is to write out what the exponent counts or undoes.

### Novel Transfer Challenge

> [!question] The paper that keeps its shape  
> International paper sizes (A0, A1, A2, ...) are built on one rule: **cutting a sheet in half across its long side gives a sheet with exactly the same shape.** That forces
>
> $$
> \frac{\text{long side}}{\text{short side}}=\sqrt2 .
> $$
>
> Sheet A0 has an area of exactly $1\ \text{m}^2$. Each sheet A$(n+1)$ is sheet A$n$ cut in half.
>
> **(a)** Find the short and long sides of A0, in metres, as powers of $2$.  
> **(b)** Each cut makes every side length shrink by the same factor. Find that factor as a power of 2.  
> **(c)** Use (a) and (b) to find the sides of **A4** as powers of 2. Convert them to millimetres with a decimal estimate. (Use $2^{1/4}\approx1.189$.)

> [!check]- Answer & Why  
> **(a) A0 dimensions**
>
> Let the short side be $S$ and the long side $L=\sqrt2\,S=2^{1/2}S$.
>
> - The area is $L\cdot S=2^{1/2}S^2=1$, so $S^2=\dfrac{1}{2^{1/2}}=2^{-1/2}$. The reciprocal became a negative exponent.
> - Then $S=(2^{-1/2})^{1/2}=2^{-1/4}$. Since $S>0$, take the principal root, and the power-of-a-power law multiplies $-\tfrac12\cdot\tfrac12$.
> - Finally $L=2^{1/2}\cdot2^{-1/4}=2^{1/4}$, using the product law with the same base.
>
> **Check:** $L\cdot S=2^{1/4}\cdot2^{-1/4}=2^0=1$ ✓. Also $L/S=2^{1/4-(-1/4)}=2^{1/2}=\sqrt2$ ✓.
>
> **(b) Scale factor per cut**
>
> Halving the area while keeping the shape means each length is multiplied by $k$, with $k^2=\tfrac12$. So $k=2^{-1/2}=\dfrac{1}{\sqrt2}=\dfrac{\sqrt2}{2}$, where the last form is the rationalized one.
>
> **(c) A4 is four cuts after A0**
>
> The total factor is $(2^{-1/2})^4=2^{-2}=\tfrac14$.
>
> - Short side: $2^{-1/4}\cdot2^{-2}=2^{-9/4}\ \text{m}$. Since $2^{-1/4}=\tfrac{1}{1.189}\approx0.841$, this is $\approx0.841/4\approx0.210\ \text{m}=\mathbf{210\ mm}$.
> - Long side: $2^{1/4}\cdot2^{-2}=2^{-7/4}\ \text{m}\approx1.189/4\approx0.297\ \text{m}=\mathbf{297\ mm}$.
>
> These are the real A4 dimensions, $210\times297$ mm.
>
> **What you had to combine:**
>
> - Negative exponents, for the reciprocal $1/2^{1/2}$.
> - Rational exponents and principal roots, for $S=(2^{-1/2})^{1/2}$ with $S>0$.
> - The product, quotient, and power-of-a-power laws, which keep working with fractional exponents when the base is positive.
> - Rationalizing, to see that $\tfrac{1}{\sqrt2}$ and $\tfrac{\sqrt2}{2}$ are the same scale factor.
>
> **Common trap:** taking $\sqrt{S^2}$ to be $\pm S$. A length must be the principal (nonnegative) root.
