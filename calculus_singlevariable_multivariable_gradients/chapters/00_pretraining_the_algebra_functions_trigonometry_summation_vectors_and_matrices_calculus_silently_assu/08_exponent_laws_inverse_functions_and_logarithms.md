## Exponent laws, inverse functions, and logarithms

### Advance Organizer

**Position:** Chapter 0, unit 8 of 54. This is algebra that calculus will assume you can do.

**Two refreshers:**

- **Composition:** $(f\circ g)(x)=f(g(x))$ is a pipeline in which $g$ runs first and $f$ runs on its output.
- **Fractions and radicals:** you may cancel common *factors* (things multiplied), never common *terms* (things added).

**The problem to solve:** an amount starts at 1 and doubles at every step. After how many steps does it reach 1000? That is the equation $2^x=1000$, and adding, subtracting, multiplying, or dividing will not get $x$ down out of the exponent. You need a new "undo" tool.

| Idea | Question it answers |
| --- | --- |
| Exponents | What happens when I multiply by the same number repeatedly? |
| Inverse function | How do I run a pipeline backwards? |
| Logarithm | Which exponent produced this number? |

> [!question] Entry Prediction  
> Commit to an answer and a reason before reading on.
>
> 1. Is $2^3\cdot 2^4$ equal to $2^7$ or $2^{12}$?
> 2. A machine doubles a number and then adds 3. To undo it, what do you do **first**?

> [!check]- Answer & Why
>
> 1. $2^7$. Three factors of 2 followed by four more make seven factors. Counting factors means adding.
> 2. Subtract 3 first. The "+3" happened last, so it is the outermost layer and comes off first, like removing shoes before socks.

---

### Concrete-to-Abstract Model

#### 1. Exponents: count the factors

In $2^3=2\cdot2\cdot2$, the number 2 is the **base** (what gets multiplied) and 3 is the **exponent** (how many copies). Every law below comes from counting copies.

| Concrete count | General law | Why |
| --- | --- | --- |
| $2^3\cdot2^4=(2\cdot2\cdot2)(2\cdot2\cdot2\cdot2)=2^7$ | $a^m a^n=a^{m+n}$ | $m$ copies and then $n$ more |
| $(2^3)^2=(2\cdot2\cdot2)(2\cdot2\cdot2)=2^6$ | $(a^m)^n=a^{mn}$ | $n$ groups of $m$ copies |
| $\dfrac{2^5}{2^2}=\dfrac{2\cdot2\cdot2\cdot2\cdot2}{2\cdot2}=2^3$ | $\dfrac{a^m}{a^n}=a^{m-n}$ | cancel $n$ common factors |
| $(2\cdot5)^3=(2\cdot2\cdot2)(5\cdot5\cdot5)$ | $(ab)^n=a^nb^n$ | reorder the factors |

#### 2. Zero and negative exponents

Watch the pattern. Each step down the table divides by 2.

| $x$ | 3 | 2 | 1 | 0 | −1 | −2 |
| --- | --- | --- | --- | --- | --- | --- |
| $2^x$ | 8 | 4 | 2 | 1 | $\tfrac12$ | $\tfrac14$ |

"Zero copies" or "negative one copy" cannot be counted, so we **choose** meanings that keep the product law true. Take $a\neq0$.

**Zero exponent:**

$$
a^0\cdot a^n=a^{0+n}=a^n
$$

Divide both sides by $a^n$, which gives $a^0=1$.

**Negative exponent:**

$$
a^{-n}\cdot a^n=a^{-n+n}=a^0=1
$$

Divide both sides by $a^n$, which gives $a^{-n}=\dfrac{1}{a^n}$.

So $x^{-1}=\dfrac1x$, for any $x$ except 0.

#### 3. Fractional exponents

What should $9^{1/2}$ mean? Keep the power law true:

$$
\left(9^{1/2}\right)^2=9^{\frac12\cdot2}=9^1=9
$$

So $9^{1/2}$ is a number whose square is 9. Both 3 and −3 qualify, and by agreement we take the non-negative one: $9^{1/2}=\sqrt9=3$.

The same argument gives $\left(a^{1/n}\right)^n=a$, so $a^{1/n}$ is the $n$-th root of $a$. Then

$$
a^{m/n}=\left(a^{1/n}\right)^m,\qquad\text{for example}\quad 8^{2/3}=\left(8^{1/3}\right)^2=2^2=4
$$

> **Boundary:** use these laws with fractional exponents only when the base is positive. With a negative base they can break: $\left((-3)^2\right)^{1/2}=9^{1/2}=3$, but multiplying the exponents would give $(-3)^1=-3$.

#### 4. The exponential function $a^x$

In $x^2$ the input is the **base**. In $2^x$ the input is the **exponent**. A function of the second kind, $f(x)=a^x$, is called an **exponential function**. We require a positive base other than 1, because $1^x$ is always 1.

Its key behaviors:

- The output is always positive. A negative exponent makes a small fraction, not a negative number.
- If the base is greater than 1, the output rises as $x$ increases. If the base is between 0 and 1, it falls.
- It takes every positive value. We accept here that the gaps between fractional exponents fill in smoothly, and a later unit supplies the tools to justify this.

#### 5. Inverse functions: the undo-pipeline

Let $f(x)=2x+3$. It doubles, then adds 3. To go backwards, reverse the **order** and undo each **step**.

```mermaid
flowchart LR
    X1["input x = 5"] -->|"times 2"| M1["10"]
    M1 -->|"plus 3"| Y["output y = 13"]
    Y -->|"minus 3"| M2["10"]
    M2 -->|"divide by 2"| X2["recovered x = 5"]
```

The same reversal in algebra:

1. Write $y=2x+3$.
2. Subtract 3: $y-3=2x$.
3. Divide by 2: $x=\dfrac{y-3}{2}$.

This backward rule is the **inverse function**, written $f^{-1}(y)=\dfrac{y-3}{2}$. Check that the two cancel:

$$
f\left(f^{-1}(y)\right)=2\cdot\frac{y-3}{2}+3=y,\qquad f^{-1}\left(f(x)\right)=\frac{(2x+3)-3}{2}=x
$$

> **Notation trap:** $f^{-1}$ means "the inverse of $f$". It does **not** mean $\dfrac{1}{f}$, even though $x^{-1}=\dfrac1x$ for a number $x$.

#### 6. When no inverse exists

Let $g(x)=x^2$. Both $g(3)$ and $g(-3)$ equal 9. Asked to undo 9, a machine cannot know which input you used, and a function may give only one output.

A function is **one-to-one** when different inputs always give different outputs. Only one-to-one functions have inverses. On a graph, every horizontal line crosses a one-to-one function at most once.

You can repair $g$ by allowing only inputs that are zero or positive. On that restricted domain, its inverse is $\sqrt{y}$. The inputs of an inverse are exactly the outputs of the original function.

#### 7. The logarithm: inverse of an exponential

An exponential with an allowed base only rises or only falls, so it is one-to-one and has an inverse. That inverse is the **logarithm**:

$$
\log_a y = x \quad\text{means exactly}\quad a^x=y
$$

Read $\log_a y$ as "the exponent that turns base $a$ into $y$".

| Exponential statement | Logarithm statement |
| --- | --- |
| $2^3=8$ | $\log_2 8=3$ |
| $10^2=100$ | $\log_{10}100=2$ |
| $2^{-1}=\tfrac12$ | $\log_2 \tfrac12=-1$ |
| $a^0=1$ | $\log_a 1=0$ |

Because they undo each other, $\log_a(a^x)=x$ and, for positive $y$, $a^{\log_a y}=y$.

Graphically, undoing swaps input and output: the point $(2,4)$ becomes $(4,2)$. The two graphs are therefore mirror images across the line $y=x$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 360" width="360" role="img">  
<title>(svg_diagram) Graphs of 2^x and log base 2 of x mirrored across the line y = x</title>  
<line x1="12" y1="264" x2="348" y2="264" stroke="currentColor" stroke-width="1" />  
<line x1="96" y1="12" x2="96" y2="348" stroke="currentColor" stroke-width="1" />  
<line x1="12" y1="348" x2="348" y2="12" stroke="gray" stroke-width="1" stroke-dasharray="6 4" />  
<polyline fill="none" stroke="`#2f7ed8`" stroke-width="2.5" points="12,260.5 40,257 68,250 96,236 110,224.4 124,208 138,184.8 152,152 166,105.6 180,40" />  
<polyline fill="none" stroke="`#d9622b`" stroke-width="2.5" points="99.5,348 103,320 110,292 124,264 135.6,250 152,236 175.2,222 208,208 254.4,194 320,180" />  
<line x1="152" y1="152" x2="208" y2="208" stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" />  
<circle cx="152" cy="152" r="4" fill="`#2f7ed8`" />  
<circle cx="208" cy="208" r="4" fill="`#d9622b`" />  
<text x="112" y="150" font-size="12" fill="currentColor">(2, 4)</text>  
<text x="214" y="223" font-size="12" fill="currentColor">(4, 2)</text>  
<text x="188" y="44" font-size="13" fill="`#2f7ed8`">y = 2^x</text>  
<text x="266" y="172" font-size="13" fill="`#d9622b`">y = log₂ x</text>  
<text x="308" y="28" font-size="12" fill="gray">y = x</text>  
<text x="340" y="280" font-size="12" fill="currentColor">x</text>  
<text x="82" y="20" font-size="12" fill="currentColor">y</text>  
<text x="12" y="16" font-size="11" fill="currentColor">(svg_diagram)</text>  
</svg>

> **Boundary:** $a^x$ only ever outputs positive numbers, so $\log_a$ only accepts positive inputs. In real numbers, $\log_a 0$ and $\log_a(-5)$ do not exist. The *output* of a log may be negative.

#### 8. Deriving the two log laws

**Concrete case:** $\log_2(8\cdot4)=\log_2 32=5$, and $\log_2 8+\log_2 4=3+2=5$.

**Product law.** Take positive $M$ and $N$.

1. Name the exponents: $p=\log_a M$ and $q=\log_a N$.
2. Translate: $a^p=M$ and $a^q=N$.
3. Multiply: $MN=a^pa^q=a^{p+q}$.
4. Read off the exponent: $\log_a(MN)=p+q=\log_a M+\log_a N$.

**Power law.** Keep $a^p=M$.

1. Raise both sides to the power $k$: $M^k=(a^p)^k=a^{pk}$.
2. Read off the exponent: $\log_a(M^k)=pk=k\log_a M$.

**A consequence:** $\dfrac{M}{N}=MN^{-1}$, so $\log_a\dfrac{M}{N}=\log_a M-\log_a N$.

#### 9. Solving the opening problem

Solve $2^x=1000$. A calculator's `log` key uses base 10.

1. Both sides are positive, so take $\log_{10}$ of each: $\log_{10}(2^x)=\log_{10}1000$.
2. The power law brings $x$ down: $x\log_{10}2=3$.
3. Divide: $x=\dfrac{3}{\log_{10}2}\approx\dfrac{3}{0.30103}\approx 9.97$.

Sanity check: $2^{10}=1024$, slightly above 1000, so 9.97 is sensible.

The same steps solve $a^x=b$ whenever $b>0$ and $a$ is an allowed base:

$$
x=\frac{\log b}{\log a}
$$

Any base works for these two logs, provided you use the same one for both.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: simplify powers

Simplify $\dfrac{x^{1/2}\cdot x^2}{x^{-1}}$ for positive $x$.

| Step | Result | Why |
| --- | --- | --- |
| 1. Combine the top | $x^{5/2}$ | same base multiplied, so add $\tfrac12+2$ |
| 2. Divide | $x^{5/2-(-1)}=x^{7/2}$ | subtract the bottom exponent, keeping its sign |
| 3. Test at $x=4$ | original: $\dfrac{2\cdot16}{1/4}=128$; result: $2^7=128$ | a substitution check catches sign slips |

> [!question] Faded Step A  
> Simplify $(8x^6)^{-1/3}$ for positive $x$. First step given: apply the outer exponent to **each factor**, giving $8^{-1/3}\cdot(x^6)^{-1/3}$. Finish it.

> [!check]- Answer & Why  
> $8^{-1/3}=\dfrac{1}{8^{1/3}}=\dfrac12$, because the minus sign means reciprocal and the $\tfrac13$ means cube root. $(x^6)^{-1/3}=x^{-2}$, because a power of a power multiplies exponents. The result is $\dfrac{1}{2x^2}$.

#### Worked Example B: undo a pipeline containing an exponential

Let $f(x)=5\cdot2^x+3$. Solve $f(x)=43$.

The forward order is: raise 2 to $x$, multiply by 5, add 3. Undo from the outside in.

| Undo step | Equation | Why |
| --- | --- | --- |
| Subtract 3 | $5\cdot 2^x=40$ | "+3" was applied last |
| Divide by 5 | $2^x=8$ | isolate the exponential before using a log |
| Take $\log_2$ | $x=3$ | $\log_2$ undoes "2 to the power" |
| Check | $5\cdot8+3=43$ | confirms the original equation |

For a general output $y$, the same steps give $f^{-1}(y)=\log_2\dfrac{y-3}{5}$. This needs $\dfrac{y-3}{5}$ to be positive, so $y$ must be greater than 3.

> [!question] Faded Step B  
> Let $F(x)=4\cdot10^x-8$. Solve $F(x)=392$. The first move is to add 8, giving $4\cdot10^x=400$. Finish, then explain why $F(x)=-8$ has no solution.

> [!check]- Answer & Why  
> Divide by 4 to get $10^x=100$, then take $\log_{10}$ to get $x=2$. Check: $4\cdot100-8=392$.
>
> $F(x)=-8$ would require $10^x=0$. An exponential with a positive base never outputs 0, so $\log_{10}0$ does not exist.

#### Misconception Repair 1: "$a^m\cdot a^n=a^{mn}$"

**Why it tempts:** you see multiplication, so you multiply the exponents.

**Counterexample:** $2^2\cdot2^3=4\cdot8=32=2^5$, but $2^{2\cdot3}=64$.

**Repair:** multiplying powers *joins two lists of factors*, so their lengths add. Exponents multiply for a power of a power, $(a^m)^n$, where you repeat a whole list.

**Testing caution:** $m=n=2$ hides the error because $2+2=2\cdot2$. One lucky test does not prove an identity.

#### Misconception Repair 2: "$\log(a+b)=\log a+\log b$"

**Why it tempts:** it looks like the distributive law. But $\log$ is the name of a function, not a number multiplying a bracket.

**Counterexample:** $\log_{10}(10+10)=\log_{10}20\approx1.301$, but $\log_{10}10+\log_{10}10=2$.

**Repair:** a sum of logs comes from a **product** inside: $\log a+\log b=\log(ab)$. There is no comparable general law for $\log(a+b)$.

---

### Exit Check (Production & Transfer)

Work on paper with the sections above hidden.

> [!question] 1. Explain the cause  
> In your own words, why does a logarithm turn multiplication into addition? Start from what a logarithm *is*.

> [!check]- Answer & Why  
> A logarithm reports an exponent. Multiplying powers of the same base adds their exponents, because the two lists of factors are joined. So the exponent reported for $MN$ is the exponent for $M$ plus the exponent for $N$. A complete answer links "log means exponent" to "exponents add under multiplication". Quoting the law alone is not an explanation.

> [!question] 2. Build an inverse  
> Let $h(x)=\log_2(x-1)+4$. Which inputs does $h$ accept? Find $h^{-1}(y)$, evaluate $h^{-1}(7)$, and check it.

> [!check]- Answer & Why  
> The log needs $x-1$ to be positive, so $x$ must be greater than 1.
>
> Undo from the outside in: subtract 4 to get $y-4=\log_2(x-1)$. Raise 2 to each side, which undoes the log: $2^{y-4}=x-1$. Add 1: $h^{-1}(y)=2^{y-4}+1$.
>
> $h^{-1}(7)=2^3+1=9$. Check: $h(9)=\log_2 8+4=7$.

> [!question] 3. New situation  
> Each layer of a tinted film passes 80% of the light reaching it. What is the smallest whole number of layers that leaves 5% or less of the original light? Use $\log_{10}0.05\approx-1.3010$ and $\log_{10}0.8\approx-0.0969$.

> [!check]- Answer & Why  
> Each layer multiplies the light by 0.8, so $n$ layers give $0.8^n$. Repeated multiplication is what signals an exponential.
>
> Set $0.8^n=0.05$. Then $n\log_{10}0.8=\log_{10}0.05$, so $n\approx\dfrac{-1.3010}{-0.0969}\approx13.43$.
>
> Layers are whole, so test the neighbors: $0.8^{13}\approx0.055$ (still too bright) and $0.8^{14}\approx0.044$. The answer is **14**.

> [!question] 4. Find every valid solution  
> Solve $\log_{10}x+\log_{10}(x-3)=1$.

> [!check]- Answer & Why  
> The product law gives $\log_{10}\big(x(x-3)\big)=1$, so $x(x-3)=10$. Then $x^2-3x-10=0$, which factors as $(x-5)(x+2)=0$. The candidates are $5$ and $-2$.
>
> Check the **original** equation. $x=5$ gives $\log_{10}5+\log_{10}2=\log_{10}10=1$, so it works. $x=-2$ asks for the log of a negative number, so reject it.
>
> The false candidate appeared because the combined form accepts it: $(-2)(-5)=10$ is positive even though each factor is negative. The product law applies only when each factor is positive.

---

### Retention Anchors

**Core primitives**

- $a^ma^n=a^{m+n}$ and $(a^m)^n=a^{mn}$
- $a^0=1$, $a^{-n}=\dfrac{1}{a^n}$, $a^{1/n}=$ the $n$-th root of $a$
- $f(f^{-1}(y))=y$
- $\log_a y=x$ means $a^x=y$
- $\log(MN)=\log M+\log N$ and $\log(M^k)=k\log M$

**Causal edges**

- Counting factors produces the exponent laws.
- Keeping those laws true fixes the meaning of zero, negative, and fractional exponents.
- Different inputs giving different outputs makes undoing possible.
- Undoing an exponential gives the logarithm.
- Adding exponents becomes the log product law.

**Boundary conditions**

- Fractional-exponent laws: positive base.
- Negative exponents: nonzero base.
- Exponential and log bases: positive and not 1.
- Log inputs: positive.
- Inverses: the function must be one-to-one on its domain.

**Bridge forward to Physics 02 and Machine Learning**

Consider a function with two inputs, $L(u,v)=\log_{10}(uv)=\log_{10}u+\log_{10}v$, for positive $u$ and $v$. Hold $v=10$ and change $u$ from 10 to 100. The output rises from 2 to 3, and only the $u$ term changes.

Later, the **gradient** will record how an output responds to each input separately, and the **chain rule** will track change through a pipeline one step at a time. Neither is taught here. What to carry forward is the habit of separating inputs and identifying the order of steps. Logs are also how Machine Learning turns long products into easier sums, and exponentials describe physical quantities that change by a constant factor over equal time steps.
