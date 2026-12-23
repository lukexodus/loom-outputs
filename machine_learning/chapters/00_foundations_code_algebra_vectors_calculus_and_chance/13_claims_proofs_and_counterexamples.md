## Claims, Proofs and Counterexamples

### Advance Organizer

In later units you will derive algorithms line by line and test them with code. You therefore need to answer two questions about any statement:

- **Is it always true?** To show this, you need a proof.
- **Is it ever false?** To show this, you need one failing case.

You will practise both on one small fact: distances above and below an average cancel out.

**Refresher from ch00.it03:** $\sum_{i=1}^{n} x_i$ means $x_1 + x_2 + \dots + x_n$. The letter $i$ is the index, which counts through the items. Linearity lets you split a sum: $\sum (a_i - b_i) = \sum a_i - \sum b_i$.

> [!question] Entry Prediction  
> Commit to both answers in writing before reading on.
>
> 1. The average of $1, 1, 10$ is $4$. How many of these numbers are above $4$, and how many are below? Do "above" and "below" still balance in some sense?
> 2. Which would show that the balance holds for **every** list: (a) three lists checked by hand, (b) a million lists checked by computer, or (c) something else?

> [!check]- Answer & Why
>
> 1. One number is above and two are below, so the **counts** do not match. The **total distances** do: $6$ above, and $3 + 3 = 6$ below.
> 2. (c). There are infinitely many lists, so any number of checked lists leaves some unchecked. You need an argument that works for a list whose numbers you have not chosen yet.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete scene

Ana, Ben and Cy hold $2$, $4$ and $9$ coins. They pool all $15$ and share equally, so each gets $5$.

Cy gives up $4$ coins. Ana receives $3$ and Ben receives $1$. Coins only moved between people, so the amount given must equal the amount received.

#### Step 2: The same scene as a table and a picture

| Friend | Coins held | Equal share | Held minus share |
| --- | --- | --- | --- |
| Ana | $2$ | $5$ | $-3$ |
| Ben | $4$ | $5$ | $-1$ |
| Cy | $9$ | $5$ | $+4$ |
| **Total** | $15$ | $15$ | $0$ |

The last total is zero because the two totals before it are the same: $15 - 15 = 0$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="100%" role="img" aria-label="Balance around the mean (svg_diagram)">  
<title>Balance around the mean (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="15" fill="currentColor">Balance around the mean (svg_diagram)</text>  
<line x1="60" y1="160" x2="580" y2="160" stroke="currentColor" stroke-width="2" />  
<line x1="320" y1="45" x2="320" y2="170" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="320" y1="70" x2="520" y2="70" stroke="`#d9730d`" stroke-width="4" />  
<polygon points="528,70 516,64 516,76" fill="`#d9730d`" />  
<text x="424" y="60" text-anchor="middle" font-size="14" fill="currentColor">+4</text>  
<line x1="320" y1="100" x2="172" y2="100" stroke="`#2f80ed`" stroke-width="4" />  
<polygon points="164,100 176,94 176,106" fill="`#2f80ed`" />  
<text x="220" y="90" text-anchor="middle" font-size="14" fill="currentColor">−3</text>  
<line x1="320" y1="130" x2="276" y2="130" stroke="`#2f80ed`" stroke-width="4" />  
<polygon points="268,130 280,124 280,136" fill="`#2f80ed`" />  
<text x="294" y="120" text-anchor="middle" font-size="14" fill="currentColor">−1</text>  
<circle cx="164" cy="160" r="6" fill="`#2f80ed`" />  
<circle cx="268" cy="160" r="6" fill="`#2f80ed`" />  
<circle cx="528" cy="160" r="6" fill="`#d9730d`" />  
<text x="164" y="185" text-anchor="middle" font-size="14" fill="currentColor">2</text>  
<text x="268" y="185" text-anchor="middle" font-size="14" fill="currentColor">4</text>  
<text x="320" y="185" text-anchor="middle" font-size="14" fill="currentColor">mean 5</text>  
<text x="528" y="185" text-anchor="middle" font-size="14" fill="currentColor">9</text>  
<text x="320" y="210" text-anchor="middle" font-size="14" fill="currentColor">Left lengths 3 + 1 = 4. Right length 4.</text>  
</svg>

#### Step 3: Name the parts of an argument

| Part | Plain meaning | In our example |
| --- | --- | --- |
| **Definition** | An agreed meaning for a word or symbol | "Mean" is the total divided by how many numbers there are |
| **Assumption** | A condition taken as given, which sets where the argument applies | The list has at least one number |
| **Claim** | A statement asserted to be true, which still needs support | Differences from the mean add to zero |

Written precisely:

- **Assumption:** $x_1, \dots, x_n$ is a list of real numbers (ordinary number-line numbers), and $n$ is a whole number with $n \ge 1$.
- **Definition (mean):** $\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$. Read $\bar{x}$ as "x bar".
- **Definition (deviation):** the deviation of $x_i$ is $x_i - \bar{x}$, a difference that keeps its sign.
- **Claim:** for **every** such list, $\sum_{i=1}^{n}(x_i - \bar{x}) = 0$.

#### Worked Example: a direct proof

A **direct proof** starts from the definitions and assumptions. Each line then follows by a stated reason until you reach the claim. Once proved, a claim is often called a **theorem**.

| Line | Statement | Why it is allowed |
| --- | --- | --- |
| 1 | $\sum (x_i - \bar{x}) = \sum x_i - \sum \bar{x}$ | Linearity of sums |
| 2 | $\sum \bar{x} = n\bar{x}$ | $\bar{x}$ is the same for every $i$, so it is added $n$ times |
| 3 | $n\bar{x} = n \cdot \frac{1}{n}\sum x_i$ | Definition of the mean |
| 4 | $n \cdot \frac{1}{n}\sum x_i = \sum x_i$ | $n \cdot \frac{1}{n} = 1$, which needs $n \neq 0$ |
| 5 | $\sum (x_i - \bar{x}) = \sum x_i - \sum x_i = 0$ | Put lines 2 to 4 into line 1 |

All sums run from $i = 1$ to $n$. This completes the proof, often marked $\blacksquare$.

The diagram shows what each line depends on.

```mermaid
flowchart TD
    A["Assumption: n real numbers, n at least 1"] --> D["Definition: mean is total divided by n"]
    R["Earlier rule: linearity of sums"] --> L1["Line 1: split the sum"]
    L1 --> L2["Line 2: same number added n times"]
    L2 --> L3["Line 3: substitute the mean"]
    D --> L3
    L3 --> L4["Line 4: n times 1 over n is 1"]
    A --> L4
    L4 --> C["Line 5: total minus total is zero"]
```

#### Faded Example: you supply the reasons

> [!question] Faded Proof  
> **Assumption:** the same kind of list, and $c$ is a number with $\sum (x_i - c) = 0$.  
> **Claim:** $c = \bar{x}$.
>
> Give the reason for each arrow, and say where $n \ge 1$ is used.
>
> 1. $\sum (x_i - c) = 0$
> 2. $\rightarrow \sum x_i - \sum c = 0$, because ______
> 3. $\rightarrow \sum x_i - nc = 0$, because ______
> 4. $\rightarrow c = \frac{1}{n}\sum x_i$, because ______
> 5. $\rightarrow c = \bar{x}$, because ______

> [!check]- Answer & Why
>
> - **Line 2:** linearity of sums.
> - **Line 3:** $c$ does not change with $i$, so adding it $n$ times gives $nc$.
> - **Line 4:** add $nc$ to both sides, then divide by $n$. Division needs $n \neq 0$, which $n \ge 1$ guarantees.
> - **Line 5:** definition of the mean.
>
> So the mean is the **only** number whose deviations sum to zero.

### First-Principles Mechanism & Misconceptions

#### Why letters cover every list

The proof never asks what $x_1$ is. It uses only properties that every list satisfying the assumption has. You can replace the letters with any such numbers and every line stays true.

This also shows what the proof does **not** need: the numbers may be negative, fractional, repeated or unsorted.

| Situation | Does the theorem apply? |
| --- | --- |
| Any finite list of real numbers with $n \ge 1$ | Yes |
| Empty list, $n = 0$ | No. The mean would require dividing by zero |
| A different center in place of $\bar{x}$ | No. The only center that works is the mean |
| Computer decimals, which are stored with rounding | Only approximately |

#### Misconception 1: "It worked several times, so it is proved"

> [!question] Predict  
> Let the **halfway point** be $(\text{smallest} + \text{largest}) / 2$. A student claims: "For every list, deviations from the halfway point sum to zero." It works for $[1,2,3]$, $[2,6]$, $[4,4,4]$ and $[10,20,30]$. Is it proved? What will happen with $[2,4,9]$?

> [!check]- Answer & Why  
> It is not proved. For $[2,4,9]$ the halfway point is $5.5$, and the deviations sum to $-3.5 - 1.5 + 3.5 = -1.5$. The claim is **false**. The four chosen lists were all evenly balanced around their halfway points, so they could not expose the problem.

**Refute it by running it.**

```python
def mean(xs):
    total = 0
    for x in xs:
        total += x
    return total / len(xs)

def deviation_sum(xs, center):
    total = 0
    for x in xs:
        total += x - center
    return total

def halfway(xs):
    return (min(xs) + max(xs)) / 2

for xs in [[1, 2, 3], [2, 6], [4, 4, 4], [10, 20, 30]]:
    assert deviation_sum(xs, halfway(xs)) == 0   # all four pass

xs = [2, 4, 9]
print(deviation_sum(xs, mean(xs)))      # 0.0
print(deviation_sum(xs, halfway(xs)))   # -1.5

xs = [0.1, 0.1, 0.1]
print(deviation_sum(xs, mean(xs)))      # -4.163336342344337e-17
```

The last output is a tiny nonzero number (`e-17` means "times $10^{-17}$"). The computer rounds most decimals, while the proof is about exact numbers. For numbers of this size, a check such as `assert abs(result) < 1e-9` allows for the rounding.

**Repair:** examples can suggest a claim, catch mistakes and disprove it. They cannot prove a claim covering infinitely many cases. The one exception to "examples are not proof" is a claim about finitely many cases where you check **every** one.

A passing central finite-difference check is the same kind of evidence: it supports your derivative at the points tested, and does not prove it everywhere.

#### Counterexamples: one is enough

A **counterexample** to a "for every" claim is a case that:

1. satisfies **all** the assumptions, and
2. makes the conclusion **false**.

**Worked case.** Claim: "Every list has as many numbers above its mean as below." This sounds like the theorem, but it speaks about counts instead of totals.

| Stage | Work on $[1,1,10]$ | Reason |
| --- | --- | --- |
| Check assumptions | Three real numbers, so $n = 3 \ge 1$ | The case must be in scope |
| Compute | $\bar{x} = 12/3 = 4$ | Definition of the mean |
| Test conclusion | $1$ above, $2$ below | The counts differ, so the claim is false |

> [!question] Faded Counterexample  
> Claim: "Every list contains at least one number equal to its mean." The list $[1,2]$ is offered. Complete the three stages: check the assumptions, compute, and test the conclusion.

> [!check]- Answer & Why
>
> - **Assumptions:** two real numbers, so $n = 2 \ge 1$.
> - **Compute:** $\bar{x} = 1.5$.
> - **Test:** neither $1$ nor $2$ equals $1.5$, so the claim is false.
>
> Nothing more is needed, because "every" promises there are no exceptions and you have produced one.

#### Misconception 2: "A statement and its converse say the same thing"

An "if P, then Q" statement has a **converse**: "if Q, then P". The two parts swap places.

> [!question] Predict  
> Statement: "If every number in a list equals $5$, then the mean is $5$." This is true. Write its converse. Is the converse true?

> [!check]- Answer & Why  
> Converse: "If the mean is $5$, then every number equals $5$." It is **false**. The list $[2,4,9]$ has mean $5$, yet none of its numbers is $5$. Equal entries are one way to get mean $5$, but not the only way.

**Repair:** prove or disprove each direction separately. A converse can be true. You proved one in the Faded Proof:

| Direction | Statement | Status |
| --- | --- | --- |
| Original | If $c$ is the mean, then deviations from $c$ sum to zero | True, by the Worked Example |
| Converse | If deviations from $c$ sum to zero, then $c$ is the mean | True, by the Faded Proof |

Both are true here because each has its own proof.

### Contrasting Cases

| Case | Claim | Support offered | Verdict and reason |
| --- | --- | --- | --- |
| A | For every whole number $k$, the deviations of $[k-1, k, k+1]$ sum to zero | The mean is $3k/3 = k$, so the deviations are $-1, 0, 1$, which sum to $0$ | **Proof.** The letter $k$ covers every case |
| B | Same as A | It works for $k = 1, 10, 1000$ | **Not a proof**, although the claim is true |
| C | If all entries are positive, the mean is positive | A sum of positive numbers is positive, and dividing by $n \ge 1$ keeps it positive | **Proof** |
| D | If the mean is positive, all entries are positive | $[-1, 5]$ has mean $2$ and contains $-1$ | **Disproof** of the converse of C |
| Non-example E | The zero-sum theorem is false | "Try the empty list" | **Not a counterexample.** It breaks the assumption $n \ge 1$ |
| Non-example F | The zero-sum theorem is false | "Try $[1,1,10]$, where the counts are unequal" | **Not a counterexample.** The deviations $-3, -3, 6$ still sum to $0$ |

A striking version of case B: a **prime** is a whole number above $1$ divisible only by $1$ and itself. The expression $m^2 + m + 41$ gives a prime for every $m$ from $0$ to $39$. At $m = 40$ it gives $1681 = 41 \times 41$, which is not prime. Forty successes did not prevent the next case from failing.

### Exit Check (Unassisted Production)

Close the material above and answer on a blank page before opening any key.

> [!question] 1. Mechanism recall  
> State the assumption, the definition of the mean and the zero-sum claim. Prove the claim with a reason on every line. Mark where you use $n \ge 1$, and where you use that $\bar{x}$ does not change with $i$.

> [!check]- Answer & Why  
> **Assumption:** $n \ge 1$ real numbers $x_1, \dots, x_n$. **Definition:** $\bar{x} = \frac{1}{n}\sum x_i$. **Claim:** $\sum (x_i - \bar{x}) = 0$ for every such list.
>
> $\sum (x_i - \bar{x})$  
> $= \sum x_i - \sum \bar{x}$ (linearity)  
> $= \sum x_i - n\bar{x}$ ($\bar{x}$ does not change with $i$)  
> $= \sum x_i - \sum x_i$ (definition of the mean, and $n \cdot \frac{1}{n} = 1$)  
> $= 0$.
>
> $n \ge 1$ makes $\frac{1}{n}$ meaningful. If your proof used particular numbers, it shows only that one case.

> [!question] 2. Discrimination  
> Judge each argument as valid or invalid, and say why.
>
> - (i) "My assert passed on 10,000 lists from a seeded random generator, so the theorem is proved."
> - (ii) "If all entries are $0$, their sum is $0$. So if a sum is $0$, all entries are $0$."
> - (iii) "$[-3, 3]$ shows that 'if a sum is $0$, all entries are $0$' is false."

> [!check]- Answer & Why
>
> - (i) **Invalid.** A seed makes the run repeatable, but the lists tested are still only some of all possible lists.
> - (ii) **Invalid.** It assumes the converse follows from the original statement.
> - (iii) **Valid.** The sum is $0$, so the "if" part holds. The entries are not all $0$, so the conclusion fails.

> [!question] 3. Novel transfer  
> Prove or disprove each claim about every list with $n \ge 1$.
>
> - (a) Adding the same number $k$ to every entry leaves every deviation unchanged.
> - (b) The mean of the squared entries equals the square of the mean.

> [!check]- Answer & Why  
> **(a) True.** The new mean is
>
> $$
> \frac{1}{n}\sum (x_i + k) = \frac{1}{n}\left(\sum x_i + nk\right) = \bar{x} + k
> $$
>
> The new deviation is $(x_i + k) - (\bar{x} + k) = x_i - \bar{x}$. The shift moves the entries and their mean together.
>
> **(b) False.** For $[1,3]$, the mean of the squares is $(1+9)/2 = 5$, while the square of the mean is $2^2 = 4$. The claim does hold for $[4,4]$, so a poorly chosen test could miss the failure.

> [!question] 4. Spiral link to ch00.it03: sums and squares  
> Prove that for every list with $n \ge 1$ and every number $c$:
>
> $$
> \sum (x_i - c)^2 = \sum (x_i - \bar{x})^2 + n(\bar{x} - c)^2
> $$
>
> Start from $x_i - c = (x_i - \bar{x}) + (\bar{x} - c)$. Then state which value of $c$ makes the left side smallest, and why.

> [!check]- Answer & Why  
> Square the starting expression and sum over $i$:
>
> $$
> \sum (x_i - c)^2 = \sum (x_i - \bar{x})^2 + 2(\bar{x} - c)\sum (x_i - \bar{x}) + n(\bar{x} - c)^2
> $$
>
> - The factor $2(\bar{x} - c)$ moves outside the sum because it does not change with $i$.
> - The remaining middle sum is $0$ by the theorem you proved, so the whole middle term vanishes.
>
> On the right, the first term does not involve $c$. The second is never negative, and it is zero only when $c = \bar{x}$. So the left side is smallest **exactly at the mean**.
>
> Check with $[2,4,9]$ and $c = 0$: the left side is $4 + 16 + 81 = 101$, and the right side is $26 + 3 \cdot 25 = 101$. This check catches slips, while the algebra above is the proof.
>
> Calculus agrees: the derivative of the left side with respect to $c$ is $-2\sum (x_i - c)$, which is zero exactly when $c = \bar{x}$, by the Faded Proof.

### Retention Anchors

**Primitives**

- A **definition** fixes meaning, an **assumption** sets scope, and a **claim** needs support.
- A **direct proof** goes from definitions and assumptions to the claim, with a reason at every step.
- A **counterexample** satisfies the assumptions and breaks the conclusion.
- A **converse** swaps the "if" and "then" parts.

**Causal edges**

- The mean is the total divided by $n$, so $n$ copies of the mean rebuild the total, and the deviations cancel.
- Letters stand for any allowed numbers, so one argument covers every allowed list.
- "For every" allows no exceptions, so one counterexample defeats it.
- A zero middle sum lets a squared expression split into two simple parts.

**Refuted misconceptions**

- "Many passing examples prove it." They leave the unchecked cases open.
- "The converse is automatically true." It needs its own proof or counterexample.
- "Deviations cancel, so counts above and below match." Totals balance, but counts need not.
