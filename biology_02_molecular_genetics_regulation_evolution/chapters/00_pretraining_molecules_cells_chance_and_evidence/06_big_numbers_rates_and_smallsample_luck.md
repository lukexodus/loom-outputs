## Big Numbers, Rates, and Small-Sample Luck

### Advance Organizer

**Goal.** By the end you can do two things without help:

1. Estimate how many rare events to expect when there are a huge number of chances.
2. Say whether a small or a large sample tends to stray further from the true proportion.

**Refresher (ch00.it05).** The probability of an outcome is the proportion of times it turns up in the long run, and for independent events you multiply probabilities to get "this AND that."

**When this procedure applies.** Use it when you know a *rate* (chance per opportunity) and a *number of opportunities*, and you want to know roughly what will happen. Later units apply it to real copying machines inside cells. Here we use a plain stand-in: a person or machine copying a long string of letters, one letter at a time.

**Three tools introduced here:**

- Powers of ten, squares, and square roots (the arithmetic shorthand).
- Expected count = opportunities × rate.
- Sampling variation (the wobble caused purely by luck of the draw).

---

> [!question] Entry Prediction  
> **(a)** A jar holds exactly half red beads and half blue beads, well mixed. Student A draws 10 beads (putting each back before the next draw). Student B draws 1,000. Whose *fraction* of red beads will probably land further from one half?
>
> **(b)** A copier makes a mistake on 1 letter in every 1,000,000. It copies a message of 3,000,000 letters. A friend says, "One in a million is so tiny that it basically never goes wrong." Roughly how many mistakes would you expect?

> [!check]- Answer & Why  
> **(a)** Student A. Ten draws are too few for the red and blue to even out, so 3 red or 7 red is unremarkable (30% or 70%). With 1,000 draws, lucky streaks get diluted by the sheer number of other draws, so the fraction stays close to 50%.
>
> **(b)** About 3 mistakes. The friend's reasoning fails because a tiny chance applied to millions of opportunities adds up. The rest of this unit makes the arithmetic exact.

---

### Conceptual Why + Worked Example

#### Tool 1: Powers of ten

Big and small numbers get unwieldy as strings of zeros. A **power of ten** counts the zeros. $10^3$ means $10 \times 10 \times 10 = 1{,}000$. A *negative* exponent means "one divided by that many tens."

| Written out | As a fraction | Power of ten | Spoken |
| --- | --- | --- | --- |
| 1,000 | 1,000 / 1 | $10^3$ | one thousand |
| 1,000,000 | 1,000,000 / 1 | $10^6$ | one million |
| 0.001 | 1/1,000 | $10^{-3}$ | one in a thousand |
| 0.000001 | 1/1,000,000 | $10^{-6}$ | one in a million |

**The one rule you need:** when you multiply powers of ten, *add the exponents*. For example, $10^6 \times 10^{-3} = 10^{3}$. A power with exponent 0 equals 1, because $10^3 \times 10^{-3} = 10^0 = 1$ (a thousand times a thousandth is one).

#### Tool 2: Expected count

If each opportunity has the same chance (the **rate**), then:

$$
\text{expected count} = \text{opportunities} \times \text{rate}
$$

This is chance-as-proportion run in reverse. If 1 in 4 opportunities produces the event in the long run, then 100 opportunities should produce about $100 \times \frac14 = 25$ events.

**Worked example 1: the copier.** A copier errs on 1 letter in 1,000,000 ($10^{-6}$). It copies 3,000,000 letters ($3 \times 10^6$).

1. *Opportunities:* each letter is one chance to err, so $3 \times 10^6$. *Why:* the count must be of chances, not of events.
2. *Rate per opportunity:* $10^{-6}$.
3. *Multiply:* $3 \times 10^6 \times 10^{-6}$. *Why this works:* the rate says "per million letters, one error," and we have three million letters, so three such batches. In symbols, $10^6 \times 10^{-6} = 10^0 = 1$, leaving $3 \times 1 = 3$.
4. *Expected count:* **3 errors**.

```mermaid
flowchart TD
  A["Count the opportunities (N)"] --> C["Multiply: N × rate"]
  B["Find the rate per opportunity"] --> C
  C --> D["Expected count = long-run average"]
  D --> E["Estimate the typical stray"]
  E --> F["Report a range, not a single promise"]
```

**Step 2 of the same example: why the friend is wrong.** One letter in a million is tiny *per letter*. But a 3,000,000-letter message hands the copier three million chances. Multiplying a small number by a very large one can give a number that is not small. That is why a tiny rate does not mean "never."

---

### Concept Check: Squares and Square Roots (Tool 3)

A **square** of a number is that number times itself: $7^2 = 49$. A **square root** undoes it: $\sqrt{49} = 7$. Useful values:

| $N$ | $\sqrt{N}$ |
| --- | --- |
| 10 | about 3.2 |
| 100 | 10 |
| 1,000 | about 31.6 |
| 10,000 | 100 |

The pattern to notice: a number 100 times bigger has a square root only 10 times bigger.

#### Sampling variation, made concrete

**Sampling variation** is how much a result wobbles from sample to sample purely because of chance in *which* items were picked. Here is a half-red jar sampled several times. These numbers are **illustrative**, not measured, but they are typical:

| Draws per sample | Red counts in three samples | Red fractions |
| --- | --- | --- |
| 10 | 3, 6, 7 | 30%, 60%, 70% |
| 1,000 | 487, 509, 521 | 48.7%, 50.9%, 52.1% |

Both sets average near 50%. The small samples wobble a lot; the big ones barely do.

**A rule of thumb for how much.** For a half-and-half jar with $N$ draws, the red *fraction* typically strays from 0.5 by about

$$
\frac{1}{2\sqrt{N}}
$$

Roughly two out of three samples land within this distance of one half.

- $N = 10$: $\frac{1}{2 \times 3.16} \approx 0.16$, so about 34% to 66%.
- $N = 1{,}000$: $\frac{1}{2 \times 31.6} \approx 0.016$, so about 48.4% to 51.6%.

The square root explains the pattern: 100 times more draws makes the typical stray 10 times smaller.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 200" role="img" aria-labelledby="svgt1">  
<title id="svgt1">Typical range of red fraction for 10 draws versus 1,000 draws from a half-red jar (svg_diagram)</title>  
<line x1="50" y1="140" x2="550" y2="140" stroke="currentColor" stroke-width="2" />  
<line x1="50" y1="134" x2="50" y2="146" stroke="currentColor" stroke-width="2" />  
<line x1="300" y1="134" x2="300" y2="146" stroke="currentColor" stroke-width="2" />  
<line x1="550" y1="134" x2="550" y2="146" stroke="currentColor" stroke-width="2" />  
<text x="50" y="164" text-anchor="middle" fill="currentColor" font-size="13">0 (no red)</text>  
<text x="300" y="164" text-anchor="middle" fill="currentColor" font-size="13">0.5 (true mix)</text>  
<text x="550" y="164" text-anchor="middle" fill="currentColor" font-size="13">1 (all red)</text>  
<rect x="220" y="40" width="160" height="28" fill="`#e07b39`" fill-opacity="0.55" stroke="`#e07b39`" />  
<text x="300" y="30" text-anchor="middle" fill="currentColor" font-size="13">10 draws: typical range ≈ 0.34 to 0.66</text>  
<rect x="292" y="90" width="16" height="28" fill="`#3a7bd5`" fill-opacity="0.7" stroke="`#3a7bd5`" />  
<text x="300" y="82" text-anchor="middle" fill="currentColor" font-size="13">1,000 draws: ≈ 0.48 to 0.52</text>  
<line x1="300" y1="40" x2="300" y2="140" stroke="currentColor" stroke-dasharray="4 3" />  
</svg>

> [!warning] Misconception to refute: "A small sample mirrors its source just as faithfully as a large one."  
> A jar that is exactly half red does *not* hand you exactly half red every time. Small samples are noisy, and the figure above shows how much. The jar's true mix stays fixed; only the sample's faithfulness changes with size.

---

### Faded Example

**Faded Example A: the scribe.** A scribe copies 20,000 letters and slips on 1 letter in 10,000 ($10^{-4}$).

1. *Opportunities:* $20{,}000 = 2 \times 10^4$. *(Given.)*
2. *Expected count:* multiply $2 \times 10^4$ by $10^{-4}$. *(You fill in: what is the exponent after adding, and what is the expected count?)*
3. *Typical stray in the count:* for rare events, the count typically strays from its expected value by about $\sqrt{\text{expected}}$. *(You fill in: compute it, and give a range of counts that would be ordinary.)*

> [!question] Your turn  
> Complete steps 2 and 3.

> [!check]- Answer & Why  
> **Step 2:** $2 \times 10^4 \times 10^{-4} = 2 \times 10^{0} = 2$. The exponents $4$ and $-4$ cancel, leaving the 2. Expected count: **2 errors**.
>
> **Step 3:** $\sqrt{2} \approx 1.4$, so counts from about 1 to 3 (and sometimes 0 or 4) are ordinary. *Why the square root:* rare, independent events bunch up randomly, so the wobble grows only with the square root of the expected count, not in proportion to it.

**Faded Example B: bigger sample.** Jar A is sampled 40 times and Jar B is sampled 4,000 times; both are half red.

1. Compare sample sizes: $4{,}000 \div 40 = 100$. *(Given.)*
2. *You fill in:* by what factor is the typical stray of the red fraction smaller for B? Use the square-root pattern.
3. *You fill in:* compute both typical strays with $\frac{1}{2\sqrt{N}}$ (use $\sqrt{40} \approx 6.3$ and $\sqrt{4000} \approx 63.2$).

> [!question] Your turn  
> Complete steps 2 and 3.

> [!check]- Answer & Why  
> **Step 2:** $\sqrt{100} = 10$, so B's typical stray is **10 times smaller**.
>
> **Step 3:** Jar A: $\frac{1}{2 \times 6.3} \approx 0.079$ (about 8 percentage points). Jar B: $\frac{1}{2 \times 63.2} \approx 0.0079$ (under 1 percentage point). The ratio matches step 2, which confirms the pattern: multiply the sample size by 100, and the stray shrinks by 10, not by 100.

---

### Boundary Conditions & Failure Modes

> [!warning] Misconception to refute: "A tiny rate means the event essentially never happens."  
> The rate is *per opportunity*. The expected count multiplies it by the number of opportunities, so a rate of $10^{-9}$ across $3 \times 10^9$ opportunities gives an expected count of 3. Tiny rate and large expected count coexist whenever the opportunities are numerous.

**Failure mode 1: an expected count is not a promise.** It is a *long-run average*. With a rate of 1 in 100 and 100 letters, the expected count is $100 \times 0.01 = 1$. Using the AND rule (each letter is correct with probability 0.99, and all 100 must be correct), the chance of *zero* errors is $0.99^{100} \approx 0.37$. A calculator confirms it. Roughly, the whole story is:

| Result | Approximate probability |
| --- | --- |
| Exactly 0 errors | 0.37 |
| Exactly 1 error | 0.37 |
| 2 or more errors | 0.26 |

So "expected 1" gives exactly 1 only about 37% of the time.

**Failure mode 2: the procedure assumes equal, independent chances.** If errors are more likely at some positions, or one error makes another more likely, then $\text{opportunities} \times \text{rate}$ and the $\sqrt{\ }$ rule become unreliable.

**Failure mode 3: the size of the stray depends on what you measure.** In a half-red jar, the *count* of red beads strays more with 1,000 draws (about $\frac{\sqrt{1000}}{2} \approx 16$ beads) than with 10 draws (about 1.6 beads). The *fraction* strays less. Always say which quantity you mean.

**Failure mode 4: chance is not aimed.** The rate says how often errors happen, not that they happen where they would be useful or needed. A copier does not err because the message "needs" improving. Later units return to this point when we discuss changes in living things.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A machine copies a book of $5 \times 10^6$ letters. Its error rate is $4 \times 10^{-7}$ per letter.
>
> **(a)** What is the expected number of errors? Show the powers-of-ten step.  
> **(b)** Give a range of error counts that would be ordinary.  
> **(c)** A colleague says, "4 in ten million is so small, the book will almost surely have none." Respond.

> [!check]- Answer & Why  
> **(a)** $(5 \times 10^6) \times (4 \times 10^{-7}) = (5 \times 4) \times (10^6 \times 10^{-7}) = 20 \times 10^{-1} = 2$. Expected count: **2 errors**. *Why:* multiply the plain numbers together, then add the exponents ($6 + (-7) = -1$).
>
> **(b)** $\sqrt{2} \approx 1.4$, so about 1 to 3 errors is ordinary. 0 or 4 would not be shocking.
>
> **(c)** The colleague is judging the rate and ignoring the number of opportunities. Five million letters at 4 errors per ten million letters gives an expected 2 errors. Zero errors would happen only some of the time (very roughly one book in seven), so "almost surely none" is wrong.

> [!question] Transfer: a new setting  
> Two people each flip a fair coin and report the fraction of heads (the coin is 50% heads in the long run). Person X flips 16 times and gets 11 heads. Person Y flips 1,600 times and gets 832 heads. Whose result is *more surprising* as a departure from luck's usual wobble? Use $\frac{1}{2\sqrt{N}}$ and compare each gap to its own typical stray.

> [!check]- Answer & Why  
> **Person X:** $11/16 = 0.6875$, a gap of $0.1875$ from 0.5. Typical stray: $\frac{1}{2 \times 4} = 0.125$. The gap is about $0.1875 / 0.125 = 1.5$ typical strays.
>
> **Person Y:** $832/1600 = 0.52$, a gap of $0.02$. Typical stray: $\frac{1}{2 \times 40} = 0.0125$. The gap is about $0.02 / 0.0125 = 1.6$ typical strays.
>
> The two are about equally surprising, and neither is alarming. The lesson: Person X's 69% looks dramatic and Person Y's 52% looks tame, but each must be judged against *its own sample size's* wobble. A big-looking gap in a small sample can be ordinary luck, and a tiny-looking gap in a large sample can be just as ordinary.

---

### Retention Anchors

| Type | Anchor |
| --- | --- |
| **Decision trigger** | "Rare event, many opportunities" → multiply opportunities × rate before concluding anything. |
| **Decision trigger** | "Small sample" → expect a large wobble; "large sample" → expect a small wobble. |
| **Invariant** | Multiplying powers of ten adds exponents: $10^6 \times 10^{-7} = 10^{-1}$. |
| **Invariant** | 100× the sample size means about 10× less typical stray in the fraction ($\sqrt{100} = 10$). |
| **Invariant** | Expected count = long-run average; actual counts scatter around it by roughly $\sqrt{\text{expected}}$ for rare events. |
| **Error trap** | Treating a tiny *rate* as a tiny *expected count*. |
| **Error trap** | Treating an expected count as a guaranteed count for one trial. |
| **Error trap** | Treating a small sample's fraction as the source's true mix. |
| **Error trap** | Mixing up "count strays more" with "fraction strays more" for larger samples. |

**Bridge.** The next unit builds on these numbers by asking how a guess about the world gets tested against what actually happens.
