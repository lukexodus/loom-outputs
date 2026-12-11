## Logarithms as Inverse Exponentials

### Advance Organizer

**Where this fits.** The last unit studied exponential growth: start at an initial value, multiply by a growth factor again and again, and read off the result. That process answers questions like "how much after 5 hours?" This unit answers the reversed question: **"how many hours until we reach this much?"**

**The problem it solves.** In $2^x$ you choose the exponent $x$ and get a result. Often you know the result and need the exponent, such as how many doublings it takes to reach 1000 bacteria. Earlier you met the idea of an *inverse function*: a rule that undoes another rule. A logarithm is the inverse of an exponential.

**New words, defined now.**

- **Base:** the number being repeatedly multiplied, the $b$ in $b^c$.
- **Exponent:** the count (or amount) of repeated multiplication, the $c$ in $b^c$.
- **Logarithm:** a name for an exponent in a particular situation, defined below.

**What you will be able to do by the end:**

1. Translate between exponent form and log form.
2. Say which inputs a logarithm accepts, and why.
3. Sketch a log graph by reflecting an exponential graph.
4. Estimate a logarithm without a calculator.

> [!question] Entry Prediction  
> The machine $2^x$ takes an exponent and gives a result. Run it backward and fill in the blanks (decimals allowed for the last one):  
> (a) $2^{\,?} = 32$ (b) $2^{\,?} = \tfrac{1}{8}$ (c) $2^{\,?} = 10$
>
> Commit to a guess for each before opening the answer. For (c), say whether the missing number is less than 3, between 3 and 4, or more than 4.
>
> > [!check]- Answer & Why  
> > (a) **5**, because $2\cdot2\cdot2\cdot2\cdot2 = 32$.  
> > (b) **−3**, because a negative exponent means a reciprocal: $2^{-3} = \tfrac{1}{2^3} = \tfrac18$.  
> > (c) **Between 3 and 4**, because $2^3 = 8$ is too small and $2^4 = 16$ is too big. The exponent exists but is not a whole number.
> >
> > The questions all have the same shape: *what exponent on this base gives this result?* A logarithm is the name for the answer to that question.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

A culture of bacteria starts at 1 cell and **doubles every hour**. Reading forward, hours in, count out:

| Hours $h$ | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Cells $2^h$ | 1 | 2 | 4 | 8 | 16 | 32 |

Now read the same table **backward**, count in, hours out:

| Cells | 1 | 2 | 4 | 8 | 16 | 32 |
| --- | --- | --- | --- | --- | --- | --- |
| Hours needed | 0 | 1 | 2 | 3 | 4 | 5 |

The second table is the **logarithm base 2**. It takes a count and returns the number of doublings needed to reach it.

#### Stage 2: Representational (the translation)

Every fact in the tables can be written two ways:

| Exponent form (forward) | Log form (backward) | Read aloud |
| --- | --- | --- |
| $2^3 = 8$ | $\log_2 8 = 3$ | "the exponent on 2 that gives 8 is 3" |
| $2^5 = 32$ | $\log_2 32 = 5$ | "the exponent on 2 that gives 32 is 5" |
| $2^{-3} = \tfrac18$ | $\log_2 \tfrac18 = -3$ | "the exponent on 2 that gives $\tfrac18$ is $-3$" |
| $10^2 = 100$ | $\log_{10} 100 = 2$ | "the exponent on 10 that gives 100 is 2" |

The small number after "log" is the **base**. The number right after it is the **input** (the number whose exponent we want). The value of the whole expression is an **exponent**.

```mermaid
flowchart LR
  E["Exponent form: b^c = N"] -->|"Ask: which exponent c gives N?"| L["Log form: log_b(N) = c"]
  L -->|"Raise b to the answer c"| E
```

Both forms say the same thing, so a statement in one form is true exactly when the other is. That makes the translation reversible.

#### Stage 3: Abstract invariant rule

> **Definition.** For a base $b > 0$ with $b \neq 1$, and an input $N > 0$,
>
> $$
> \log_b N = c \quad\text{means exactly}\quad b^{c} = N.
> $$
>
> **A logarithm is an exponent.**

Why the base cannot be 1: $1^c = 1$ for every $c$. Then the output 1 would come from every exponent, so the exponential would not be one-to-one and could not have an inverse (you saw this requirement in the inverse-functions unit). A base of 1 also means "no growth at all," which is not interesting here.

#### Worked Example 1: Translating forms

**Task:** Write $\log_5 125 = 3$ in exponent form, and $4^2 = 16$ in log form.

| Step | Work | Reason |
| --- | --- | --- |
| 1 | In $\log_5 125 = 3$, the base is 5, the input is 125, and the value is 3. | Identify the three roles. |
| 2 | The value of a log is an exponent, so 3 goes up on the 5. | The definition says log value = exponent. |
| 3 | $5^3 = 125$. | The input 125 is the result of the power. Check: $5\cdot5\cdot5 = 125$ ✓ |
| 4 | In $4^2 = 16$, the base is 4, the exponent is 2, and the result is 16. | Identify the roles again. |
| 5 | $\log_4 16 = 2$. | Base 4 goes on the log, the result 16 is the input, and the exponent 2 is the value. |

#### Worked Example 2: Evaluating by asking the exponent question

**Task:** Find $\log_2 \tfrac18$ and $\log_{25} 5$.

| Step | Work | Reason |
| --- | --- | --- |
| 1 | Let $c = \log_2 \tfrac18$. Then $2^c = \tfrac18$. | Translate to exponent form. |
| 2 | $\tfrac18 = \tfrac1{2^3} = 2^{-3}$. | A negative exponent is a reciprocal. |
| 3 | So $2^c = 2^{-3}$, giving $c = -3$. | Same base on both sides, so the exponents must be equal. |
| 4 | Let $d = \log_{25} 5$. Then $25^d = 5$. | Translate. |
| 5 | $25^{1/2} = \sqrt{25} = 5$, so $d = \tfrac12$. | A rational exponent $\tfrac12$ means a square root. |

> [!question] Faded Example A: fill in the missing steps  
> Convert $\log_3 81 = 4$ to exponent form, then verify it by multiplying out.  
> *Steps given:* base = ___, input = ___, value = ___.  
> *Your task:* write the exponent-form statement and check it.
>
> > [!check]- Answer & Why  
> > Base 3, input 81, value 4. The exponent form is $3^4 = 81$. Check: $3\cdot3\cdot3\cdot3 = 9\cdot9 = 81$ ✓. The value of the log (4) becomes the exponent, and the input (81) becomes the result of the power. Writing the three roles first prevents mixing up where each number goes.

> [!question] Faded Example B: fewer hints  
> Evaluate $\log_4 \tfrac{1}{16}$. *Hint:* set $c = \log_4\tfrac1{16}$ and translate. Then finish alone.
>
> > [!check]- Answer & Why  
> > $4^c = \tfrac1{16}$. Since $16 = 4^2$, we have $\tfrac1{16} = 4^{-2}$, so $c = -2$. A reciprocal result produces a negative exponent (the spiral link to zero and negative exponents). A result between 0 and 1 always needs a negative exponent when the base is bigger than 1.

---

### First-Principles Mechanism & Misconceptions

#### Why a log undoes an exponential

Take the exponential rule $f(x) = 2^x$: input an exponent, output a result. Its inverse $g$ must take the result back to the exponent. That is exactly what $\log_2$ does, so the two undo each other:

$$
\log_2\!\left(2^{5}\right) = 5 \qquad\text{and}\qquad 2^{\log_2 7} = 7.
$$

Reasons:

- **First equation:** $2^5$ is a number, and the exponent that gets 2 to that number is 5.
- **Second equation:** $\log_2 7$ is *by definition* the exponent that turns 2 into 7. Raising 2 to that exponent gives 7.

Two special values follow from facts you already know:

- $\log_b 1 = 0$, because $b^0 = 1$ (zero exponent).
- $\log_b b = 1$, because $b^1 = b$.

#### Boundary condition: which inputs are allowed?

**Domain of a logarithm** means the set of inputs for which the log has a value. Take base $b > 1$, say $b = 2$. Try each type of exponent $c$:

| Exponent $c$ | $2^c$ | Sign of result |
| --- | --- | --- |
| positive, like 3 | 8 | positive |
| zero | 1 | positive |
| negative, like −3 | $\tfrac18$ | positive |
| fractional, like $\tfrac12$ | $\sqrt2 \approx 1.41$ | positive |

Every exponent produces a **positive** result. So $2^c = N$ has a solution only when $N > 0$.

> **Domain of $\log_b$:** all $N > 0$. **Range** (the set of outputs): all real numbers, because every positive $N$ has an exponent that reaches it.

The same reasoning holds for any valid base: a positive base raised to any exponent stays positive.

#### Worked Example 3: Why $\log_2(-8)$ has no value

| Step | Work | Reason |
| --- | --- | --- |
| 1 | Suppose $\log_2(-8) = c$. | Assume a value exists, in order to test it. |
| 2 | Then $2^c = -8$. | Translate to exponent form. |
| 3 | But $2^c > 0$ for every real $c$. | Table above: positive, zero, negative, and fractional exponents all give positive results. |
| 4 | A positive number cannot equal $-8$. | Contradiction with step 2. |
| 5 | So no such $c$ exists, and $-8$ is outside the domain. | The assumption in step 1 fails. |

Likewise $\log_2 0$ has no value, since $2^c$ never reaches 0.

#### Misconception 1: "log is a quantity multiplied by the number"

> [!question] Predict  
> A student reads $\log_2 8$ as "a number called log, times 8," like $5\cdot8$. If that were true, the same "log number" $L$ would multiply every input. Test it with $\log_2 8 = 3$ and $\log_2 16 = 4$. Does one $L$ work for both?
>
> > [!check]- Refute & Repair  
> > **Refute.** From $\log_2 8 = 3$ we would need $8L = 3$, so $L = \tfrac38$. From $\log_2 16 = 4$ we would need $16L = 4$, so $L = \tfrac14$. The two values differ ($\tfrac38 \neq \tfrac14$), so no single multiplier exists. This single counterexample defeats the claim.  
> > **Repair.** "log" is not a number standing alone, and there is nothing to factor out. $\log_2$ is a *function name* (like $f$ in $f(x)$), and $\log_2 8$ is that function's output at input 8. Read it as one unit: "the exponent on 2 that gives 8."

#### Misconception 2: "the log of a negative number is a negative number"

> [!question] Predict  
> Two statements are in play: "negative output means negative input" and "negative input is allowed." Which of these is true: (i) $\log_2 \tfrac12$ is negative, (ii) $\log_2(-\tfrac12)$ exists and is negative?
>
> > [!check]- Refute & Repair  
> > **Refute.** (i) is true: $2^{-1} = \tfrac12$, so $\log_2\tfrac12 = -1$. (ii) is false: $2^c$ is never negative, so $-\tfrac12$ is not in the domain.  
> > **Repair.** The student mixed up the sign of the **output** with the sign of the **input**. A *negative output* (a negative exponent) happens when the input is between 0 and 1. The *input* itself must always be positive. Remember: **negative answers are fine; negative inputs are not.**

---

### The Graph as a Reflection

For $f(x) = 2^x$, the inverse swaps each pair: the point $(c, N)$ on the exponential becomes $(N, c)$ on the log. Swapping coordinates **reflects the graph in the line $y = x$** (the reflection you learned for inverse functions).

| Point on $y = 2^x$ | Point on $y = \log_2 x$ |
| --- | --- |
| $(-2, \tfrac14)$ | $(\tfrac14, -2)$ |
| $(-1, \tfrac12)$ | $(\tfrac12, -1)$ |
| $(0, 1)$ | $(1, 0)$ |
| $(1, 2)$ | $(2, 1)$ |
| $(2, 4)$ | $(4, 2)$ |
| $(3, 8)$ | $(8, 3)$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 420" role="img" aria-label="Graphs of y = 2^x and y = log base 2 of x as mirror images across y = x (svg_diagram)" style="max-width:420px;width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title>y = 2^x and y = log2(x) as mirror images in the line y = x (svg_diagram)</title>  
 <rect x="0" y="0" width="420" height="420" fill="none" />  
   
 <line x1="10" y1="330" x2="410" y2="330" stroke="#888" stroke-width="1.5" />  
 <line x1="90" y1="10" x2="90" y2="410" stroke="#888" stroke-width="1.5" />  
   
 <line x1="10" y1="410" x2="410" y2="10" stroke="#999" stroke-width="1.5" stroke-dasharray="6 4" />  
 <text x="330" y="82" fill="#666">y = x (mirror)</text>  
   
 <polyline fill="none" stroke="`#c0392b`" stroke-width="2.5" points="10,320 30,315.9 50,310 70,301.7 90,290 110,273.4 130,250 150,216.9 170,170 190,103.7 210,10" />  
 <text x="215" y="30" fill="`#c0392b`">y = 2^x</text>  
   
 <polyline fill="none" stroke="`#1f6fb2`" stroke-width="2.5" points="100,410 104.1,390 110,370 118.3,350 130,330 146.6,310 170,290 203.1,270 250,250 316.3,230 410,210" />  
 <text x="330" y="204" fill="`#1f6fb2`">y = log2(x)</text>  
   
 <line x1="90" y1="290" x2="130" y2="330" stroke="#555" stroke-width="1" stroke-dasharray="3 3" />  
 <line x1="170" y1="170" x2="250" y2="250" stroke="#555" stroke-width="1" stroke-dasharray="3 3" />  
 <circle cx="90" cy="290" r="4" fill="`#c0392b`" /><text x="96" y="284" fill="`#c0392b`">(0,1)</text>  
 <circle cx="130" cy="330" r="4" fill="`#1f6fb2`" /><text x="134" y="348" fill="`#1f6fb2`">(1,0)</text>  
 <circle cx="170" cy="170" r="4" fill="`#c0392b`" /><text x="176" y="164" fill="`#c0392b`">(2,4)</text>  
 <circle cx="250" cy="250" r="4" fill="`#1f6fb2`" /><text x="256" y="268" fill="`#1f6fb2`">(4,2)</text>  
   
 <text x="14" y="346" fill="`#c0392b`">y = 0 asymptote</text>  
 <text x="96" y="22" fill="`#1f6fb2`">x = 0 asymptote</text>  
</svg>

**What the reflection teaches:**

- The exponential's **horizontal asymptote** $y = 0$ (the curve gets close but never touches) becomes the log's **vertical asymptote** $x = 0$. This is why inputs can approach 0 but never reach it or go below it. The reflection shows the domain restriction visually.
- The exponential's range (all positive numbers) becomes the log's domain; the exponential's domain (all real numbers) becomes the log's range.
- The exponential passes through $(0, 1)$. The log passes through $(1, 0)$, consistent with $\log_b 1 = 0$.
- Both curves rise, because the base 2 is bigger than 1. The log rises slowly: you must go from 4 to 8 on the input to gain just 1 unit of output.

---

### Estimating Logs Without a Calculator

Strategy: **bracket the input between two known powers of the base**, then refine with a half-step if needed. Half-steps use rational exponents you already know.

#### Worked Example 4: Estimate $\log_2 10$

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $2^3 = 8$ and $2^4 = 16$. | Nearby known powers of 2. |
| 2 | $8 < 10 < 16$, so $3 < \log_2 10 < 4$. | The exponential is increasing, so ordering of results matches ordering of exponents. |
| 3 | Test the midpoint exponent: $2^{3.5} = 2^3\cdot 2^{1/2} = 8\sqrt2 \approx 8(1.41) \approx 11.3$. | Rational exponents; $\sqrt2\approx1.41$. |
| 4 | $10 < 11.3$, so $\log_2 10 < 3.5$. | 10 sits below the midpoint result. |
| 5 | **Conclusion:** $3 < \log_2 10 < 3.5$, so about 3.3. | A rough answer, not exact. A calculator gives about 3.32. |

**Application to doubling.** Starting from 1 bacterium, $\log_2 10 \approx 3.3$ means 10 cells appear about 3.3 hours in. At 3 hours there are only 8, and at 4 hours there are 16, which fits.

> [!question] Faded Example C: estimate  
> Estimate $\log_{10} 450$. *Steps given:* (1) bracket with powers of 10; (2) test $10^{2.5} = 100\sqrt{10}$, using $\sqrt{10}\approx3.16$. Finish by comparing 450 with your midpoint value.
>
> > [!check]- Answer & Why  
> > $10^2 = 100 < 450 < 1000 = 10^3$, so the log is between 2 and 3. Midpoint: $10^{2.5} = 100\sqrt{10} \approx 316$. Since $450 > 316$, the log is above 2.5. So $2.5 < \log_{10} 450 < 3$, about 2.65. Comparing against the half-step splits the interval and gives one extra digit of accuracy with only one calculation.

> [!question] Faded Example D: estimate with less support  
> Estimate $\log_3 50$ and decide whether it is above or below 3.5. *Hint:* you need $3^3$, $3^4$, and $3^{3.5} = 27\sqrt3$ with $\sqrt3\approx1.73$.
>
> > [!check]- Answer & Why  
> > $3^3 = 27 < 50 < 81 = 3^4$, so the log is between 3 and 4. Midpoint: $27\sqrt3 \approx 27(1.73) \approx 46.7$. Since $50 > 46.7$, the log is above 3.5. So $3.5 < \log_3 50 < 4$, close to 3.6. The 50 is only slightly above the half-step value, so the answer sits just above 3.5.

---

### Contrasting Cases

| Expression | Base | Input | Value | Why |
| --- | --- | --- | --- | --- |
| $\log_2 32$ | 2 | 32 | **5** | $2^5 = 32$. Typical whole-number case. |
| $\log_{10} 0.001$ | 10 | 0.001 | **−3** | $10^{-3} = \tfrac1{1000}$. Input in $(0,1)$ gives a negative value. |
| $\log_{25} 5$ | 25 | 5 | **$\tfrac12$** | $25^{1/2} = 5$. Value need not be a whole number. |
| $\log_7 1$ | 7 | 1 | **0** | $7^0 = 1$. Works for every valid base. |
| $\log_2(-8)$ | 2 | −8 | **undefined** | $2^c$ is never negative. Input outside the domain. |
| $\log_2 0$ | 2 | 0 | **undefined** | $2^c$ is never 0. Input outside the domain. |
| $\log_1 7$ | 1 | 7 | **undefined** | Base 1 is not allowed: $1^c = 1$ can never equal 7, and base 1 has no inverse. |

**What separates the valid cases from the non-examples:** the first four satisfy $N > 0$ and a valid base, so a matching exponent exists. In the last three, no exponent can produce the input. Notice that a value can be negative, zero, or fractional while the *input* must always be positive.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, state what $\log_b N = c$ means, and write the equivalent exponent-form equation. Then explain in one sentence why the value $c$ can be negative while $N$ cannot.
>
> > [!check]- Answer & Why  
> > $\log_b N = c$ means "$c$ is the exponent on $b$ that gives $N$," which is $b^c = N$. A negative $c$ is a negative exponent, which means a reciprocal, so the result $N$ is a small positive number. Because $b^c$ is positive for *every* exponent (positive base), $N$ must be positive; only the exponent $c$ is free to be negative.

> [!question] 2. Discrimination  
> Which of these has a value, and what is it? (a) $\log_3 27$ (b) $\log_5(-25)$ (c) $\log_4 \tfrac1{64}$ (d) $\log_{-2} 4$  
> Explain each rejection.
>
> > [!check]- Answer & Why  
> > (a) $=3$, since $3^3 = 27$. (c) $= -3$, since $4^{-3} = \tfrac1{64}$. (b) is undefined because the input $-25$ is negative and $5^c$ is never negative. (d) is undefined because the base is negative, and the definition requires $b > 0$. A negative base would make the exponential jump between positive and negative values for different exponents, so it does not give a smooth, invertible function.

> [!question] 3. Novel transfer  
> A pond plant triples in area every week, starting at 1 square metre. (a) Write in log form the statement "after 4 weeks the area is 81." (b) Without a calculator, say between which two whole numbers of weeks the area first reaches 50, and decide whether it is more or less than 3.5 weeks.
>
> > [!check]- Answer & Why  
> > (a) $3^4 = 81$ becomes $\log_3 81 = 4$. (b) $3^3 = 27 < 50 < 81 = 3^4$, so between 3 and 4 weeks. Midpoint: $3^{3.5} = 27\sqrt3 \approx 46.7 < 50$, so the area reaches 50 *after* 3.5 weeks. This is the same bracketing strategy as the worked examples, applied to a new growth factor and context.

> [!question] 4. Spiral link (zero and negative exponents; inverse functions)  
> (a) Evaluate $\log_5 \tfrac1{125}$ and $\log_9 1$, and say which exponent rule justifies each. (b) Simplify $\log_6(6^{4})$ and $6^{\log_6 11}$.
>
> > [!check]- Answer & Why  
> > (a) $\log_5\tfrac1{125} = -3$, since $5^{-3} = \tfrac1{125}$ (negative exponent = reciprocal). $\log_9 1 = 0$, since $9^0 = 1$ (zero exponent). (b) $\log_6(6^4) = 4$ and $6^{\log_6 11} = 11$. Each function undoes the other, which is exactly what inverse functions do: the log gives back the exponent, and the exponential rebuilds the number.

---

### Retention Anchors

**Primitives**

- $\log_b N = c \iff b^c = N$. **A logarithm is an exponent.**
- Valid base: $b > 0$, $b \neq 1$. Valid input: $N > 0$. The value can be any real number.
- Two fixed points: $\log_b 1 = 0$ and $\log_b b = 1$.

**Causal edges**

- Positive base raised to any exponent is positive, so the input of a log must be positive.
- Exponential and log are inverses, so $\log_b(b^c) = c$ and $b^{\log_b N} = N$.
- Swapping input and output reflects the graph in $y = x$, so the horizontal asymptote $y=0$ becomes the vertical asymptote $x=0$.
- Bracketing between two known powers of $b$ (then testing the half-step) estimates a log without a calculator.

**Refuted misconceptions**

- ✗ "log is a number multiplied by the input." Counterexample: $\tfrac38 \neq \tfrac14$. $\log_b$ is a function name.
- ✗ "The log of a negative number is a negative number." Negative *outputs* are fine (inputs between 0 and 1); negative *inputs* have no value.

**Next:** Unit ch13.it03, *Deriving the Log Laws*, builds on the fact that logs are exponents to see how exponent rules turn into rules for logs.
