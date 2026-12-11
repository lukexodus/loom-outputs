## Deriving the Log Laws

### Advance Organizer

**Where you are.** In Chapter 13 you met exponential growth, and in the previous unit you defined the logarithm as an exponent: $\log_b x = y$ means exactly $b^y = x$ (with $b > 0$, $b \neq 1$, $x > 0$). Back in Chapter 6 you built the exponent laws by counting factors:

$$
b^m \cdot b^n = b^{m+n}, \qquad \frac{b^m}{b^n} = b^{m-n}, \qquad \left(b^m\right)^p = b^{mp}.
$$

**The problem this unit solves.** A logarithm turns a number into its exponent. So every rule about exponents should become a rule about logarithms. This unit derives four such rules (the **log laws**) instead of memorizing them:

| Law | Statement (for $M, N > 0$; $b > 0$, $b \neq 1$) |
| --- | --- |
| Log of a product | $\log_b(MN) = \log_b M + \log_b N$ |
| Log of a quotient | $\log_b\!\left(\frac{M}{N}\right) = \log_b M - \log_b N$ |
| Log of a power | $\log_b\!\left(M^p\right) = p \log_b M$ |
| Change of base | $\log_b x = \dfrac{\log_c x}{\log_c b}$ (also $c > 0$, $c \neq 1$) |

**Vocabulary, used throughout.** The **input** (also called the *argument*) of $\log_b M$ is $M$, the number inside. **Expanding** means rewriting one log of a complicated input as several logs of simpler inputs. **Condensing** is the reverse.

**Why it matters next.** In the next unit you will solve equations where the unknown sits in an exponent. These laws are the moves you will use there.

---

> [!question] Entry Prediction  
> Here are powers of 2:
>
| Exponent $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $2^k$ | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
>
> 1. Without multiplying, predict $\log_2(8 \cdot 32)$. Use only the exponents of 8 and 32.
> 2. Predict whether $\log_2(8 + 32)$ equals $\log_2 8 + \log_2 32$. Commit to yes or no and give a reason.

> [!check]- Answer & Why
>
> 1. $\log_2 8 = 3$ and $\log_2 32 = 5$. Multiplying powers of the same base adds exponents, so $8 \cdot 32 = 2^3 \cdot 2^5 = 2^{8}$, and $\log_2(8 \cdot 32) = 3 + 5 = 8$. Check: $8 \cdot 32 = 256 = 2^8$. ✓
> 2. **No.** $8 + 32 = 40$, which lies between $32 = 2^5$ and $64 = 2^6$. So $\log_2 40$ is between 5 and 6, not 8. Adding exponents goes with *multiplying* the numbers. No exponent law says what happens when you *add* powers, so there is nothing for a "sum law" to come from.

---

### Concrete-to-Abstract Model

#### 1. Concrete: multiplying by adding

Use the table above as a machine. To multiply $16 \times 16$:

1. Look up the exponents: $16 = 2^4$, so the exponent is 4 for each factor.
2. **Add** the exponents: $4 + 4 = 8$.
3. Look up the number with exponent 8: $2^8 = 256$.

You never multiplied. You added and used the table twice. Before electronic calculators, people did large multiplications this way with printed log tables. The logarithm moves you from the **number world** (where you multiply) to the **exponent world** (where you add), and back.

#### 2. Representational: two worlds and the arrows between them

Every log law is one exponent law, read through the translation "log = exponent."

```mermaid
flowchart LR
  subgraph NUM["Number world: inputs M = b^m, N = b^n"]
    A["M x N"]
    B["M / N"]
    C["M^p"]
    D["M + N"]
  end
  subgraph EXP["Exponent world: outputs of log_b"]
    E["m + n"]
    F["m - n"]
    G["p * m"]
    H["no single exponent"]
  end
  A -- "b^m * b^n = b^(m+n)" --> E
  B -- "b^m / b^n = b^(m-n)" --> F
  C -- "(b^m)^p = b^(mp)" --> G
  D -. "no exponent law for b^m + b^n" .-> H
```

The dashed arrow carries the warning of this unit. A log law exists only where an exponent law exists to support it.

#### 3. Abstract: the invariant

> **Invariant.** Name the exponents first ($M = b^m$, $N = b^n$), apply an exponent law, then read off the new exponent. That reading-off *is* the log law.

---

#### Derivation 1: Log of a product (a direct proof)

This proof uses the Chapter 2 pattern: start from the hypotheses, write one justified line at a time, and reach the conclusion. $M$ and $N$ are **arbitrary** positive numbers, so the result holds for all positive $M$ and $N$.

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Let $m = \log_b M$ and $n = \log_b N$. | Name the exponents (they exist because $M, N > 0$). |
| 2 | $b^m = M$ and $b^n = N$ | Definition of logarithm |
| 3 | $MN = b^m \cdot b^n$ | Substitution from line 2 |
| 4 | $MN = b^{m+n}$ | Product law for exponents |
| 5 | $\log_b(MN) = m + n$ | Definition of logarithm: $m+n$ is the exponent on $b$ that gives $MN$ |
| 6 | $\log_b(MN) = \log_b M + \log_b N$ | Substitution from line 1 ∎ |

Line 5 relies on there being **only one** exponent that works. That holds because $y \mapsto b^y$ is one-to-one when $b \neq 1$.

#### Derivations 2 and 3: quotient and power

Both use the same three moves: name the exponents, apply an exponent law, read off the exponent.

- **Quotient:** $\dfrac{M}{N} = \dfrac{b^m}{b^n} = b^{m-n}$ (quotient law for exponents), so $\log_b\!\left(\dfrac{M}{N}\right) = m - n = \log_b M - \log_b N$.
- **Power:** $M^p = \left(b^m\right)^p = b^{mp}$ (power of a power), so $\log_b(M^p) = mp = p\log_b M$. Here $p$ can be any real number, including fractions such as $\tfrac12$ (since $\sqrt{M} = M^{1/2}$) and negatives (since $\tfrac{1}{M} = M^{-1}$).

---

#### Derivation 4: Change of base

**Problem.** Calculators usually have only one log key. An unlabeled $\log$ means base 10. How do you find $\log_3 20$?

The trick is to rewrite the old base $b$ as a power of the new base $c$. Since $\log_c b$ is, by definition, the exponent on $c$ that gives $b$:

$$
b = c^{\log_c b}.
$$

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Let $y = \log_b x$, so $b^y = x$. | Definition of logarithm |
| 2 | $x = \left(c^{\log_c b}\right)^y$ | Replace $b$ by $c^{\log_c b}$ |
| 3 | $x = c^{\,y \cdot \log_c b}$ | Power of a power |
| 4 | $\log_c x = y \cdot \log_c b$ | Definition of logarithm (read off the exponent on $c$) |
| 5 | $y = \dfrac{\log_c x}{\log_c b}$ | Divide both sides by $\log_c b$, which is nonzero because $b \neq 1$ |
| 6 | $\log_b x = \dfrac{\log_c x}{\log_c b}$ | Substitution from line 1 ∎ |

Line 5 is a **nonzero-divisor condition**. If $b$ were 1, then $\log_c 1 = 0$ and the division would be undefined. That matches the rule that 1 can never be a log base.

**Mnemonic for the shape:** the old input goes on top and the old base goes on the bottom.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: Expanding

Expand $\log_2\!\left(\dfrac{8x^3}{y}\right)$, where $x > 0$ and $y > 0$.

**Strategy.** Work from the outside in. The *last* operation in the input is division, so apply the quotient law first.

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | $\log_2(8x^3) - \log_2 y$ | Quotient law ($8x^3 > 0$, $y > 0$) |
| 2 | $\log_2 8 + \log_2(x^3) - \log_2 y$ | Product law on $8 \cdot x^3$ |
| 3 | $3 + \log_2(x^3) - \log_2 y$ | $2^3 = 8$ (definition of logarithm) |
| 4 | $3 + 3\log_2 x - \log_2 y$ | Power law |

**Verify by substitution.** Take $x = 2$ and $y = 4$. The original input is $\dfrac{8 \cdot 8}{4} = 16$, and $\log_2 16 = 4$. The result gives $3 + 3(1) - 2 = 4$. ✓

#### Worked Example B: Condensing

Condense $2\log_3 x + \log_3 5 - \log_3 y$ into a single log ($x, y > 0$).

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | $\log_3(x^2) + \log_3 5 - \log_3 y$ | Power law, read right-to-left: a coefficient becomes an exponent on the input |
| 2 | $\log_3(5x^2) - \log_3 y$ | Product law, right-to-left |
| 3 | $\log_3\!\left(\dfrac{5x^2}{y}\right)$ | Quotient law, right-to-left |

Equality is reversible, so each law can be read in either direction. Coefficients must be moved into the exponent *first*. The product and quotient laws only apply to logs that have no coefficient in front.

#### Worked Example C: Change of base

1. **Exact:** $\log_8 32 = \dfrac{\log_2 32}{\log_2 8} = \dfrac{5}{3}$. Check: $8^{5/3} = \left(8^{1/3}\right)^5 = 2^5 = 32$. ✓
2. **Calculator:** $\log_3 20 = \dfrac{\log 20}{\log 3} \approx \dfrac{1.3010}{0.4771} \approx 2.727$. Reasonableness check: $3^2 = 9$ and $3^3 = 27$, and 20 lies between them, so the answer should be between 2 and 3. ✓

---

> [!question] Faded Step  
> Expand $\log_5\!\left(\dfrac{25a^4}{\sqrt{b}}\right)$ for $a, b > 0$. Fill each blank.
>
| Line | Statement | Reason |
| --- | --- | --- |
| 1 | $\log_5(25a^4) - \log_5\sqrt{b}$ | **(i) ______** |
| 2 | $\log_5 25 + \log_5(a^4) - \log_5\!\left(b^{1/2}\right)$ | Product law, and **(ii) ______** |
| 3 | **(iii) ______** | Definition of log; power law (twice) |
>
> Then verify with $a = 5$, $b = 25$.

> [!check]- Answer & Why  
> **(i)** Quotient law. Division is the outermost operation, so it gets undone first.  
> **(ii)** Rational exponents: $\sqrt{b} = b^{1/2}$. Rewriting the root as a power is what makes the power law usable.  
> **(iii)** $2 + 4\log_5 a - \tfrac12\log_5 b$, because $5^2 = 25$, $\log_5(a^4) = 4\log_5 a$, and $\log_5(b^{1/2}) = \tfrac12\log_5 b$.
>
> **Verify.** Input: $\dfrac{25 \cdot 625}{5} = 3125 = 5^5$, so the log is 5. Expression: $2 + 4(1) - \tfrac12(2) = 5$. ✓

---

#### Misconception Repair

**Misconception 1: $\log(a + b) = \log a + \log b$.**

As a "for all" claim, this needs only one counterexample to fail. Take $a = b = 4$ in base 2:

$$
\log_2(4 + 4) = \log_2 8 = 3, \qquad \log_2 4 + \log_2 4 = 2 + 2 = 4.
$$

Since $3 \neq 4$, the claim is false.

*Why it fails:* the product law came from $b^m \cdot b^n = b^{m+n}$. There is no matching law for $b^m + b^n$; for example, $2^2 + 2^2 = 8 = 2^3$, and the exponent 3 does not come from adding 2 and 2. Logs split **products**, not sums.

*Warning about choosing counterexamples:* $a = b = 2$ happens to satisfy the false claim, because $2 + 2 = 2 \cdot 2$. A single agreeing case never proves a "for all" statement.

**Misconception 2: $(\log x)^2 = 2\log x$.**

Counterexample in base 10 with $x = 1000$: $(\log 1000)^2 = 3^2 = 9$, but $2\log 1000 = 6$.

*Why it fails:* the power law is about a power on the **input**: $\log(x^2) = 2\log x$. In $(\log x)^2$ the power is applied to the **output**, which is a different expression. Ask where the exponent sits. Is it inside the log, on $x$, or outside, on the whole log?

**A related trap from change of base:** $\dfrac{\log_b M}{\log_b N}$ is **not** $\log_b\!\left(\dfrac{M}{N}\right)$. For example, $\dfrac{\log_2 8}{\log_2 2} = \dfrac{3}{1} = 3$, but $\log_2\!\left(\dfrac{8}{2}\right) = \log_2 4 = 2$. A quotient *of* logs is a change of base. A log *of* a quotient is a difference of logs.

---

### Exit Check (Production & Transfer)

> [!question] Production: Explain the cause  
> Starting only from the definition of logarithm and the exponent laws, explain in 3–4 sentences why $\log_b(MN) = \log_b M + \log_b N$ is true. Then explain why there is no comparable rule for $\log_b(M + N)$.

> [!check]- Answer & Why  
> Write $M = b^m$ and $N = b^n$, so that $m = \log_b M$ and $n = \log_b N$. Multiplying gives $MN = b^m b^n = b^{m+n}$ by the exponent product law. By the definition of logarithm, $m + n$ is then the exponent on $b$ that produces $MN$, so $\log_b(MN) = m + n$.
>
> For a sum, $M + N = b^m + b^n$, and no exponent law rewrites that as a single power with a predictable exponent. With nothing to read off, there is no sum law.
>
> **Why this is the target answer:** it follows the invariant (name exponents → apply exponent law → read off). It also places the missing sum law where it actually comes from: the missing exponent law.

> [!question] Transfer: Apply in new situations
>
> 1. Given $\log 2 \approx 0.3010$ and $\log 3 \approx 0.4771$ (base 10), find $\log 72$ and $\log 1.5$ without a log key.
> 2. Show that $\log_4 9 = \log_2 3$ exactly.
> 3. A student writes $\log_3(x^2 - 9) = 2\log_3 x - \log_3 9$. Name the error, then give a correct expansion and the condition on $x$ that it needs.

> [!check]- Answer & Why
>
> 1. $72 = 8 \cdot 9 = 2^3 \cdot 3^2$, so $\log 72 = 3\log 2 + 2\log 3 \approx 0.9030 + 0.9542 = 1.8572$ (product law, then power law). For the second, $1.5 = \tfrac{3}{2}$, so $\log 1.5 = \log 3 - \log 2 \approx 0.1761$ (quotient law). Prime factorization is what makes this work: write the input as a product of powers before using any law.
> 2. Change to base 2: $\log_4 9 = \dfrac{\log_2 9}{\log_2 4} = \dfrac{\log_2(3^2)}{2} = \dfrac{2\log_2 3}{2} = \log_2 3$. Change of base followed by the power law gives an exact result with no decimals.
> 3. **Error:** the input $x^2 - 9$ is a *difference*. The student treated subtraction inside the log as if it were division, which is the sum/difference misconception in another form. **Correct:** factor first, since $x^2 - 9 = (x - 3)(x + 3)$ by difference of squares. Then $\log_3(x^2 - 9) = \log_3(x - 3) + \log_3(x + 3)$, valid when $x > 3$, so that both new inputs are positive. A factored form is a product, and the product law applies to products.

---

### Retention Anchors

**Core primitives**

| Exponent law (Ch. 6) | becomes | Log law (this unit) |
| --- | --- | --- |
| $b^m b^n = b^{m+n}$ | → | $\log_b(MN) = \log_b M + \log_b N$ |
| $b^m / b^n = b^{m-n}$ | → | $\log_b(M/N) = \log_b M - \log_b N$ |
| $(b^m)^p = b^{mp}$ | → | $\log_b(M^p) = p\log_b M$ |
| $b = c^{\log_c b}$ plus power of a power | → | $\log_b x = \dfrac{\log_c x}{\log_c b}$ |

**Causal edges**

- Log = exponent, so every log law is an exponent law read through that translation.
- To derive a law: name the exponents ($M = b^m$), apply an exponent law, then read off the exponent.
- Expanding works from the outside in, guided by the last operation in the input. Condensing moves coefficients into exponents first.

**Boundary conditions**

- The laws apply only to **products, quotients, and powers inside** the log. Sums and differences inside a log do not split; factor them first if possible.
- Exponent position matters: $\log(x^2) = 2\log x$, but $(\log x)^2$ is something else.
- Every log written must have a positive input, and bases must be positive and $\neq 1$. In change of base, $b \neq 1$ keeps the denominator $\log_c b$ nonzero.
- To test a claimed log identity, substitute numbers. A single counterexample is enough to disprove it, and a single agreeing case proves nothing.
