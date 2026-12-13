## Exponents

### Advance Organizer

**Where this fits.** Chapter 0 collects the tools that every later chapter silently assumes. Two of them are the direct prerequisites for this unit:

- **Integer tools (ch00.it05):** powers of two (1, 2, 4, 8, ...) are the place values in binary, and "mod" gives the remainder after dividing.
- **Algebra I (ch00.it06):** multi-step rewriting means changing an expression one justified step at a time until it is simpler.

**The problem this solves.** Later you will count the steps an algorithm takes. Many of those counts double every time the input grows a little, giving numbers like $2 \times 2 \times 2 \times \dots \times 2$ with dozens of factors. You need a short way to write them, and you need a reliable way to simplify expressions such as $\frac{2^{k+1}}{2^k}$ without guessing.

**Assumptions in this unit.** Exponents are whole numbers $0, 1, 2, \dots$ until the last section, which extends them to negatives. The base (the number being multiplied) is positive, and mostly it is 2.

> [!question] Entry Prediction  
> One bacterium splits into two every hour, and every bacterium keeps splitting each hour. After 3 hours there are 8 bacteria. Before reading further, predict the count after 6 hours: 16, 64, or something else? Then say why.

> [!check]- Answer & Why  
> **64.** Hours 4, 5, 6 repeat what hours 1, 2, 3 did, so the 8 bacteria you had after 3 hours are each replaced by 8 descendants: $8 \times 8 = 64$. Doubling the *time* did not double the *count*; it multiplied the count by itself. The rest of this unit explains why.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (Concrete): count the doublings

Start with 1 bacterium. Each hour, every bacterium becomes two, so the count is multiplied by 2.

| Hours passed | Written as repeated multiplication | Short form | Value |
| --- | --- | --- | --- |
| 0 | (no doublings yet) | $2^0$ | 1 |
| 1 | $2$ | $2^1$ | 2 |
| 2 | $2 \times 2$ | $2^2$ | 4 |
| 3 | $2 \times 2 \times 2$ | $2^3$ | 8 |
| 4 | $2 \times 2 \times 2 \times 2$ | $2^4$ | 16 |

In $2^4$, the **base** is 2 (the number being multiplied) and the **exponent** is 4 (how many copies of the base are multiplied). A number of the form $2^k$ is called a **power of two**.

You can read the same idea as a short program, using the accumulator pattern from earlier:

```
result = 1
repeat k times:
    result = result * 2
```

For $k = 3$ the state goes $1 \to 2 \to 4 \to 8$. For $k = 0$ the loop body never runs, so `result` stays at its starting value, 1. That already hints at why $2^0$ equals 1.

#### Step 2 (Representational): the law is a count of twos

Take $2^3 \times 2^2$. Write each factor out and count the twos.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 165" role="img" aria-labelledby="svgt1" fill="none" stroke="currentColor" stroke-width="1.5">  
<title id="svgt1">(svg_diagram) 2^3 times 2^2 is one row of five twos, so it equals 2^5</title>  
<circle cx="50" cy="60" r="22" /><circle cx="110" cy="60" r="22" /><circle cx="170" cy="60" r="22" />  
<circle cx="250" cy="60" r="22" /><circle cx="310" cy="60" r="22" />  
<g fill="currentColor" stroke="none" font-size="20" text-anchor="middle">  
<text x="50" y="67">2</text><text x="110" y="67">2</text><text x="170" y="67">2</text>  
<text x="250" y="67">2</text><text x="310" y="67">2</text>  
<text x="80" y="66">×</text><text x="140" y="66">×</text><text x="210" y="66">×</text><text x="280" y="66">×</text>  
<text x="110" y="116" font-size="13">2³ : three 2s</text>  
<text x="280" y="116" font-size="13">2² : two 2s</text>  
<text x="180" y="156" font-size="13">together: five 2s = 2⁵</text>  
</g>  
<line x1="28" y1="96" x2="192" y2="96" /><line x1="228" y1="96" x2="332" y2="96" />  
<line x1="28" y1="134" x2="332" y2="134" />  
</svg>

Gluing two rows of twos end to end gives one longer row, so the **counts add**: $3 + 2 = 5$.

#### Step 3 (Abstract): the rules

For a base $b$ and whole-number exponents $m$ and $n$:

$$
b^m \cdot b^n = b^{m+n} \qquad \frac{b^m}{b^n} = b^{m-n} \ (m \ge n) \qquad (b^m)^n = b^{mn}
$$

| Operation on the powers | What happens to the copies of $b$ | Rule for the exponents |
| --- | --- | --- |
| Multiply two powers (same base) | two rows glued into one | add |
| Divide two powers (same base) | cancel $n$ twos from top and bottom | subtract |
| Raise a power to a power | $n$ rows of $m$ copies each | multiply |

### First-Principles Mechanism & Misconceptions

#### Worked Example 1: a product

**Simplify $2^3 \cdot 2^4$.**

1. **Write out the copies:** $(2\cdot2\cdot2)\cdot(2\cdot2\cdot2\cdot2)$. *Why:* the exponent is only a count of copies, so unpacking it removes all notation and leaves a plain product.
2. **Count the twos:** $3 + 4 = 7$ of them in one unbroken multiplication. *Why:* multiplication can be regrouped freely, so the brackets do not matter.
3. **Re-pack:** $2^7 = 128$.
4. **Check with numbers:** $8 \times 16 = 128$. ✓

#### Worked Example 2: the quotient from the target model

**Simplify $\dfrac{2^{k+1}}{2^k}$**, where $k$ is any whole number.

1. **Unpack the top:** $2^{k+1}$ is $k+1$ copies of 2, which is $k$ copies plus one more. So $2^{k+1} = 2^k \cdot 2$. *Why:* this is the product rule read backwards, with $2 = 2^1$.
2. **Substitute that into the fraction:** $\dfrac{2^k \cdot 2}{2^k}$.
3. **Cancel the common factor $2^k$** (it is never 0, so cancelling is allowed): the result is $2$.
4. **Check at $k = 3$:** $\frac{16}{8} = 2$. ✓

The meaning: adding one to the exponent always doubles the value, whatever the starting size.

#### Worked Example 3: a power of a power

**Simplify $(2^3)^2$.**

1. **Unpack the outer exponent:** $(2^3)^2 = 2^3 \cdot 2^3$, two copies of the block $2^3$.
2. **Count twos:** each block has three, so $3 + 3 = 6 = 3 \times 2$ twos.
3. **Re-pack:** $2^6 = 64$.
4. **Check:** $8^2 = 64$. ✓ (This matches the bacteria at 6 hours.)

#### Worked Example 4: zero and negative exponents

"Zero copies" and "negative copies" cannot be written as a row of twos, so we **choose** meanings that keep the quotient rule true.

- **Zero.** Cancelling everything: $\frac{2^3}{2^3} = 1$. The rule says $\frac{2^3}{2^3} = 2^{3-3} = 2^0$. Both are the same quantity, so we define $2^0 = 1$. This matches the loop that never runs.
- **Negative.** Cancel by hand: $\frac{2^2}{2^5} = \frac{2\cdot2}{2\cdot2\cdot2\cdot2\cdot2} = \frac{1}{2^3}$. The rule says $2^{2-5} = 2^{-3}$. So we define $2^{-3} = \frac{1}{2^3}$.

In general, $b^0 = 1$ and $b^{-n} = \dfrac{1}{b^n}$ (for $b \neq 0$). With these definitions the three rules work for every whole-number exponent, positive, zero or negative, and the "$m \ge n$" restriction disappears.

#### Faded Examples

> [!question] Faded 1: one blank  
> Simplify $\dfrac{2^{k+3}}{2^k}$.  
> Step 1: $2^{k+3} = 2^k \cdot \underline{\ \ ?\ \ }$.  
> Step 2: cancel $2^k$.  
> Step 3: state the result and check at $k = 2$.

> [!check]- Answer & Why  
> Step 1: $2^{k+3} = 2^k \cdot 2^3 = 2^k \cdot 8$ (three extra copies of 2). Step 2: $\frac{2^k \cdot 8}{2^k} = 8$. Check at $k=2$: $\frac{2^5}{2^2} = \frac{32}{4} = 8$ ✓. Three more hours means $2^3$ times as many bacteria.

> [!question] Faded 2: you choose the rules  
> Simplify $\dfrac{(2^k)^2}{2^k}$ and check at $k = 3$.

> [!check]- Answer & Why  
> Power rule first: $(2^k)^2 = 2^{2k}$. Then the quotient rule: $\frac{2^{2k}}{2^k} = 2^{2k-k} = 2^k$. Check at $k=3$: $\frac{64}{8} = 8 = 2^3$ ✓. The order matters: you cannot subtract exponents until the top is a single power of 2.

> [!question] Faded 3: negatives, no scaffold  
> Evaluate $2^{-3} \cdot 2^5$ twice: once with the product rule, once with plain numbers.

> [!check]- Answer & Why  
> Rule: $2^{-3+5} = 2^2 = 4$. Numbers: $\frac{1}{8} \cdot 32 = 4$ ✓. The two routes agree because $2^{-3}$ was defined to keep the product rule valid.

#### Misconception 1: $2^a \cdot 2^b = 2^{ab}$

> [!question] Predict → Refute  
> A student claims $2^3 \cdot 2^2 = 2^{3 \times 2} = 2^6$. Test the claim with plain numbers. Then say which operation on exponents actually matches "multiply two powers."

> [!check]- Answer & Why  
> $2^3 \cdot 2^2 = 8 \cdot 4 = 32$, but $2^6 = 64$, so the claim is false. **Repair:** gluing rows adds the copy counts, giving $2^{3+2} = 2^5 = 32$. Exponents *multiply* only when a power is raised to a power, as in $(2^3)^2 = 2^6$, where you have 2 rows of 3 rather than a row of 3 beside a row of 2.

#### Misconception 2: doubling the exponent doubles the value

> [!question] Predict → Refute  
> $2^{10} = 1024$. Does $2^{20}$ equal 2048? Compute $1024 \times 1024$ and compare.

> [!check]- Answer & Why  
> $2^{20} = (2^{10})^2 = 1024 \times 1024 = 1{,}048{,}576$, nowhere near 2048. **Repair:** *adding 1* to the exponent doubles the value (Worked Example 2); *doubling* the exponent *squares* the value, because $2^{2m} = (2^m)^2$.

### Contrasting Cases

| Expression | Picture in twos | Result | Verdict |
| --- | --- | --- | --- |
| $2^3 \cdot 2^2$ | one row of 3 beside one row of 2 | $2^5 = 32$ | Example: counts add |
| $(2^3)^2$ | 2 rows of 3 twos | $2^6 = 64$ | Example: counts multiply |
| $2^5 / 2^2$ | cancel 2 twos from 5 | $2^3 = 8$ | Example: counts subtract |
| $2^{-2} \cdot 2^2$ | $\frac14 \cdot 4$ | $2^0 = 1$ | Example: negatives fit the rules |
| $2^3 + 2^2$ | $8 + 4$ | $12$ | **Non-example:** a sum is not a longer chain of multiplications, so no rule applies. 12 is not a power of 2 |
| $2^3 \cdot 3^2$ | $8 \cdot 9$ | $72$ | **Non-example:** different bases, nothing to count together. $6^5 = 7776$ is far off |

**What separates the rows:** the rules apply only to multiplying, dividing, or raising powers of the **same base**. Adding powers, or mixing bases, leaves you with ordinary arithmetic. One special sum does simplify: $2^k + 2^k = 2 \cdot 2^k = 2^{k+1}$, which is "two copies of the same thing", not "$2^{k+k}$".

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without quoting a memorized rule, explain by counting twos why $2^a \cdot 2^b = 2^{a+b}$, and explain where a *product* of exponents ($ab$) legitimately appears instead.

> [!check]- Answer & Why  
> $2^a$ is a row of $a$ twos and $2^b$ is a row of $b$ twos. Multiplying them puts the rows end to end, giving $a + b$ twos. A product $ab$ appears for $(2^a)^b$: $b$ rows of $a$ twos each, which is $b \times a$ twos in total.

> [!question] 2. Discrimination  
> Which of these equal $2^{10}$? (a) $2^5 \cdot 2^5$ (b) $2^5 + 2^5$ (c) $(2^5)^2$ (d) $2^{20}/2^2$ (e) $2^2 \cdot 2^5$

> [!check]- Answer & Why  
> **(a) and (c).** (a): $5+5 = 10$. (c): $5 \times 2 = 10$. (b): $2^5 + 2^5 = 2 \cdot 2^5 = 2^6$, since adding is not multiplying. (d): $20 - 2 = 18$, giving $2^{18}$. (e): $2 + 5 = 7$, giving $2^7$.

> [!question] 3. Novel transfer  
> A program's work is $c(n) = 2^n$ steps for an input of size $n$. (i) By what factor does the work grow when $n$ goes from 10 to 13? (ii) By what factor when $n$ goes from 10 to 20? (iii) How many steps for $n = 0$?

> [!check]- Answer & Why  
> (i) $\frac{2^{13}}{2^{10}} = 2^3 = 8$. Adding 3 to the input size multiplies the work by $2^3$. (ii) $\frac{2^{20}}{2^{10}} = 2^{10} = 1024$. Doubling the input size *squares* the work rather than doubling it. (iii) $2^0 = 1$ step, the loop-that-never-runs starting value.

> [!question] 4. Spiral link (ch00.it05: integer tools)  
> In binary, $2^3$ is `1000` and $2^5$ is `100000`. Write $2^5$ as $2^3$ times another power of two, and use it to state the remainder of $2^5$ divided by $2^3$ and the quotient as a power of two.

> [!check]- Answer & Why  
> $2^5 = 2^3 \cdot 2^2$, so dividing by $2^3$ gives exactly $2^2 = 4$ with remainder 0. In binary, `100000` divided by `1000` drops three trailing zeros and leaves `100`, which is 4, so the two views agree. In general, $2^a$ divides $2^b$ whenever $a \le b$.

> [!question] 5. Spiral link (ch00.it06: multi-step rewriting)  
> Simplify $\dfrac{2^{n+2} - 2^n}{2^n}$ for any whole number $n$, justifying each step.

> [!check]- Answer & Why  
> (1) Unpack: $2^{n+2} = 2^n \cdot 2^2 = 4 \cdot 2^n$. (2) Factor the numerator: $4 \cdot 2^n - 2^n = (4-1) \cdot 2^n = 3 \cdot 2^n$. (3) Cancel $2^n$: the result is $3$. Check at $n=1$: $\frac{8-2}{2} = 3$ ✓.

### Retention Anchors

**Primitives**

- $b^k$ means $k$ copies of $b$ multiplied together. The exponent is a *count*.
- $2^0 = 1$ is the loop's starting value, and $b^{-n} = 1/b^n$. Both are chosen so the rules keep working.

**Causal edges**

- Multiply same-base powers → rows glued → counts **add**.
- Divide same-base powers → cancel copies → counts **subtract**.
- Power of a power → rows of rows → counts **multiply**.
- Exponent $+1$ → value $\times 2$ (so $\frac{2^{k+1}}{2^k} = 2$).

**Refuted misconceptions**

- $2^a \cdot 2^b \neq 2^{ab}$. It equals $2^{a+b}$.
- Doubling an exponent does not double the value. It **squares** it.
- The rules need the **same base** and multiplication or division, not addition: $2^3 + 2^2 \neq 2^5$.
