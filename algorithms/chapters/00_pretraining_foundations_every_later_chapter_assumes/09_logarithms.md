## Logarithms

### Advance Organizer

Every later chapter on algorithms asks one question over and over: *how many steps does this take as the input gets bigger?* Many of the best answers contain a strange-looking quantity: "about $\log_2 n$ steps." Searching a sorted list, splitting a problem in half again and again, and counting the bits in a number all produce it.

This unit builds that quantity from things you already own. Last unit you worked with exponents (repeated doubling). A **logarithm** is the same relationship read backwards. By the end you will be able to:

- evaluate $\log_2$ of any power of two,
- explain why repeated halving takes about $\log_2 n$ steps,
- change from one base to another and see why the base barely matters.

**Quick refresher (prerequisites).** *Integer tools:* $\lfloor x \rfloor$ rounds down, $\lceil x \rceil$ rounds up, and $a \bmod b$ is the remainder after dividing $a$ by $b$. *Exponents:* $2^k$ means $k$ twos multiplied together, and $2^a \cdot 2^b = 2^{a+b}$.

> [!question] Entry Prediction  
> You have a 1,000-page phone book with names in alphabetical order. You open to the middle, see whether your name comes before or after that page, and throw away the half that cannot contain it. You repeat this, always discarding half of what is left. Estimate: **roughly how many page-checks are needed before only 1 page remains?** Pick the closest: (a) about 5, (b) about 10, (c) about 500, (d) about 1,000.
>
> > [!check]- Answer & Why  
> > About **10**. Halving 1,000 repeatedly gives 500, 250, 125, 62, 31, 15, 7, 3, 1. That is roughly 10 halvings. Each check removes *half* of everything left, so the remaining pile shrinks by doubling-speed, and the count of checks grows very slowly compared to the pile size. Answer (c) would be correct only if each check removed a single page.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario (halving a pile)

Start with 16 cards. Halve until 1 card remains, counting each halving.

| Halvings done | Cards left |
| --- | --- |
| 0 | 16 |
| 1 | 8 |
| 2 | 4 |
| 3 | 2 |
| 4 | 1 |

It took **4** halvings. Now run it backwards: start with 1 card and *double* 4 times, and you get $1 \to 2 \to 4 \to 8 \to 16$. Halving and doubling undo each other.

#### Step 2: Representational (the same fact in exponent form)

The table says "4 doublings turn 1 into 16," which is exactly the exponent statement

$$
2^4 = 16.
$$

The question "how many halvings take 16 down to 1?" is therefore the question "**what exponent on 2 gives 16?**" We give that question a name.

#### Step 3: Abstract rule

> **Definition.** $\log_2 n$ is the exponent $k$ such that $2^k = n$.
>
> In symbols: $\log_2 n = k \iff 2^k = n$.

Read $\log_2 16$ aloud as "log base 2 of 16" and think "*the power of 2 that makes 16*." So $\log_2 16 = 4$.

A logarithm is not a new operation that appears from nowhere. It is the **inverse** of an exponent: exponentiation takes $k$ and returns $2^k$, and the logarithm takes $2^k$ and returns $k$. Each undoes the other, just as subtraction undoes addition.

#### Worked Example: evaluating logs of powers of two

**Problem:** Find $\log_2 32$.

1. Restate the question as an exponent question: "$2$ to what power equals $32$?"
2. Build up by doubling: $2^1=2,\ 2^2=4,\ 2^3=8,\ 2^4=16,\ 2^5=32$.
3. The exponent that produced 32 is $5$, so $\log_2 32 = 5$.

*Why this works:* the definition says the log *is* the exponent, so finding it means finding how many doublings reach the target.

**Faded Example 1:** Find $\log_2 64$. The 64 is reached after ___ doublings from 1.

> [!question] Faded Step  
> Complete it: what is $\log_2 64$, and what is $\log_2 1$?
>
> > [!check]- Answer & Why  
> > $\log_2 64 = 6$ because $2^6 = 64$. And $\log_2 1 = 0$ because $2^0 = 1$ (the zero-exponent rule: zero doublings leave you at 1). Zero is the correct answer, not "undefined": it matches the halving story, since a pile of 1 card needs 0 halvings to reach 1 card.

**Faded Example 2:** Find $\log_2 \tfrac{1}{8}$.

> [!question] Faded Step  
> Use the negative-exponent rule $2^{-k} = \tfrac{1}{2^k}$ to find it.
>
> > [!check]- Answer & Why  
> > $\tfrac18 = \tfrac{1}{2^3} = 2^{-3}$, so $\log_2\tfrac18 = -3$. Negative logs appear exactly when the number is below 1, because you must *halve* from 1 (go the other direction) to reach it.

### First-Principles Mechanism & Misconceptions

#### Why halving takes about $\log_2 n$ steps

Suppose you start with $n$ items and each step keeps half. After $k$ halvings, about $\dfrac{n}{2^k}$ items remain. You are finished when that reaches 1:

$$
\frac{n}{2^k} = 1 \;\Longrightarrow\; n = 2^k \;\Longrightarrow\; k = \log_2 n.
$$

Each arrow is just single-equation rearranging: multiply both sides by $2^k$, then apply the definition of $\log_2$.

For $n$ that is **not** a power of two, halving rounds. With 1,000 pages, $2^9 = 512 < 1000 < 1024 = 2^{10}$, so $\log_2 1000$ lies strictly between 9 and 10 (about 9.97). You cannot do 9.97 checks, so the count of checks is a whole number: **about $\lceil \log_2 n \rceil$**, which here is 10. This matches your entry prediction. Written in binary, a number with $b$ digits lies between $2^{b-1}$ and $2^b$, so $\log_2 n$ is also roughly "how many binary digits $n$ has."

```mermaid
flowchart LR
  A["n = 16 items"] -->|"halve (step 1)"| B["8"]
  B -->|"halve (step 2)"| C["4"]
  C -->|"halve (step 3)"| D["2"]
  D -->|"halve (step 4)"| E["1 (done)"]
  E -. "steps counted = 4 = log2 16" .-> A
```

#### The log laws (derived, not memorized)

Because $\log_2$ is just "the exponent," the log laws are the exponent laws in disguise. Let $\log_2 a = x$ and $\log_2 b = y$, so $a = 2^x$ and $b = 2^y$.

- **Product law.** $a \cdot b = 2^x \cdot 2^y = 2^{x+y}$, so

  $$
  \log_2(ab) = \log_2 a + \log_2 b.
  $$
- **Quotient law.** $\dfrac{a}{b} = 2^{x-y}$, so $\log_2\!\left(\dfrac{a}{b}\right) = \log_2 a - \log_2 b.$
- **Power law.** $a^m = (2^x)^m = 2^{xm}$, so $\log_2(a^m) = m\log_2 a.$

> **Check with numbers:** $\log_2(8\cdot 4) = \log_2 32 = 5$, and $\log_2 8 + \log_2 4 = 3 + 2 = 5$. ✓

#### Misconception 1: "$\log(a+b) = \log a + \log b$" [Inference: a common error from pattern-matching the product law]

> [!question] Predict  
> Test it: take $a = b = 4$. Compute $\log_2(a+b)$ and $\log_2 a + \log_2 b$. Do they match?
>
> > [!check]- Refute & Repair  
> > $\log_2(4+4) = \log_2 8 = 3$, but $\log_2 4 + \log_2 4 = 2 + 2 = 4$. They differ, so the claim is **false** (one counterexample is enough). *Repair:* the product law says logs turn **multiplication** into addition, because multiplying powers of 2 *adds exponents*. Adding the numbers themselves has no such effect on exponents. Notice instead that $\log_2(4+4) = \log_2(2\cdot 4) = 1 + 2 = 3$: you can only split a log when you first rewrite the inside as a product.

#### Change of base, and Misconception 2

Logs exist for any base $c > 1$: $\log_c n$ is the exponent on $c$ that gives $n$. To convert, let $k = \log_2 n$, so $n = 2^k$. Take $\log_c$ of both sides and use the power law:

$$
\log_c n = \log_c (2^k) = k \cdot \log_c 2 = (\log_2 n)\cdot(\log_c 2).
$$

So **changing base multiplies by a fixed constant** $\log_c 2$ that does not depend on $n$. For example, $\log_{4} n = \tfrac12 \log_2 n$, since $4^{1/2}=2$.

> [!question] Predict  
> Someone claims "$\log_{10} n$ grows much faster than $\log_2 n$, so base matters a lot for step counts." Test with $n = 1024$: compute both. Is the claim right?
>
> > [!check]- Refute & Repair  
> > $\log_2 1024 = 10$, and $\log_{10} 1024 \approx 3.01$. Their ratio is about $3.32$, and for $n = 2^{20}$ you get $20$ versus about $6.02$, the **same** ratio of about $3.32$. The logs do not grow at different *rates* in any meaningful sense: one is always a fixed constant multiple of the other. *Repair:* a base change rescales the answer, it never changes the shape of growth. This is why later chapters will write just "$\log n$" and ignore the base when only the growth pattern matters.

### Contrasting Cases

| Case | Expression | Value | Why |
| --- | --- | --- | --- |
| Example A | $\log_2 256$ | $8$ | $2^8 = 256$ |
| Example B | $\log_2 \tfrac12$ | $-1$ | $2^{-1} = \tfrac12$ |
| Example C | $\log_2 (8 \cdot 16)$ | $3 + 4 = 7$ | product law: $8\cdot16=128=2^7$ |
| **Non-example** | $\log_2 (8 + 16)$ | not $3+4$ | $\log_2 24 \approx 4.58$; the inside is a *sum*, so no splitting rule applies |
| **Non-example** | $\log_2 20$ treated as a whole number | not an integer | $20$ is not a power of 2; it lies between $2^4=16$ and $2^5=32$ |

What separates the rows: the laws apply when the inside is a **product, quotient, or power**. They do not apply to sums or differences.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from $n$ items and halving each step, derive in two or three lines why about $\log_2 n$ steps are needed.
>
> > [!check]- Answer & Why  
> > After $k$ halvings about $n/2^k$ remain. Set $n/2^k = 1$, giving $n = 2^k$, so $k = \log_2 n$ by the definition of the log. The reasoning works because "halving $k$ times" and "dividing by $2^k$" are the same thing, and the log is the inverse of $2^k$. For non-powers of two, round up: $\lceil \log_2 n\rceil$.

> [!question] 2. Discrimination  
> Which of these are true? (i) $\log_2 40 = \log_2 8 + \log_2 5$; (ii) $\log_2 40 = \log_2 20 + \log_2 20$; (iii) $\log_2 (2^7) = 7$.
>
> > [!check]- Answer & Why  
> > (i) **True**: $8 \cdot 5 = 40$, a product, so the product law applies. (ii) **False**: that adds the logs of two numbers whose *sum* is 40, but the law needs their *product* to be 40 (it would give $\log_2 400$). (iii) **True**: $\log_2$ undoes $2^{(\cdot)}$.

> [!question] 3. Novel transfer  
> A program doubles a variable `x` starting from `x = 1` until `x >= 1_000_000`. Using powers of two, about how many loop iterations does it run? Then, how does the count change if the loop instead triples `x`?
>
> > [!check]- Answer & Why  
> > After $k$ iterations `x` equals $2^k$. We need $2^k \ge 1{,}000{,}000$. Since $2^{19}=524{,}288 < 10^6 < 1{,}048{,}576 = 2^{20}$, the loop runs **20** iterations ($\lceil\log_2 10^6\rceil$). Tripling needs $3^k \ge 10^6$, i.e. $k = \lceil\log_3 10^6\rceil = 13$. By change of base, $\log_3 n = \log_2 n \cdot \log_3 2 \approx 0.63\,\log_2 n$, a constant factor smaller, so same shape, fewer steps.

> [!question] 4. Spiral link (integer tools and exponents)  
> A positive integer $n$ is written in binary with exactly $b$ digits. Using $\lfloor\cdot\rfloor$ and $\log_2$, express $b$ in terms of $n$. Test it on $n = 37$.
>
> > [!check]- Answer & Why  
> > A $b$-digit binary number satisfies $2^{b-1} \le n < 2^{b}$, so $b - 1 \le \log_2 n < b$, which means $b = \lfloor \log_2 n \rfloor + 1$. For $n = 37$: $2^5 = 32 \le 37 < 64 = 2^6$, so $\lfloor\log_2 37\rfloor = 5$ and $b = 6$. Check: $37 = 100101_2$, which has 6 digits. ✓

### Retention Anchors

**Primitives**

- $\log_2 n = k \iff 2^k = n$: the log is the *exponent*, the inverse of doubling.
- $\log_2 n$ = number of halvings from $n$ down to 1 (rounded up if $n$ is not a power of 2).
- $\log_2 1 = 0$; $\log_2 2^k = k$; $\log_2 \tfrac{1}{2^k} = -k$.

**Causal edges**

- Exponent laws ⟹ log laws: *multiplying* numbers = *adding* exponents ⟹ $\log(ab)=\log a+\log b$; powers become multipliers: $\log(a^m)=m\log a$.
- Change of base: $\log_c n = (\log_2 n)(\log_c 2)$, a **constant** factor independent of $n$ ⟹ the base never changes growth shape.
- Binary digits of $n$: $\lfloor\log_2 n\rfloor + 1$.

**Refuted misconceptions**

- $\log(a+b) \ne \log a + \log b$ (counterexample $a=b=4$: $3 \ne 4$); logs split only over products, quotients, and powers.
- Different bases do **not** grow at different rates; they differ by a fixed multiplier.
