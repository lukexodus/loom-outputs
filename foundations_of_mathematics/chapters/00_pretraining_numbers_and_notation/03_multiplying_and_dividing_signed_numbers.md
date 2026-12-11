## Multiplying and Dividing Signed Numbers

### Advance Organizer

**Quick refresher (ch00.it02):** Adding a signed number is a *movement* on the number line: positive moves right, negative moves left. Subtracting means adding the opposite, so $7 - (-3) = 7 + 3 = 10$.

**The problem this unit solves:** With whole numbers, multiplication means "groups of." For example, $3 \times 4$ is three groups of 4. That picture breaks for $(-3) \times (-4)$, because you can't have "negative three groups." So we need to extend multiplication to signed numbers **without breaking any arithmetic that already works**. This unit shows that the sign rules are *forced* by that requirement. Nobody invented them by choice. Division then comes along for free, and so does the reason $5 \div 0$ has no answer.

**Words you'll need (pre-taught):**

| Word | Plain meaning | Example |
| --- | --- | --- |
| product | the result of multiplying | the product of 3 and 4 is 12 |
| quotient | the result of dividing | in $12 \div 3 = 4$, the quotient is 4 |
| dividend | the number being divided | the 12 in $12 \div 3$ |
| divisor | the number you divide by | the 3 in $12 \div 3$ |
| inverse | an operation that *undoes* another | dividing by 3 undoes multiplying by 3 |
| undefined | has **no value at all**, which is not the same as zero | $5 \div 0$ |

**Notation:** $(-3)(-4)$ means $(-3) \times (-4)$. The parentheses only fence each minus sign onto its own number, so it isn't read as subtraction.

```mermaid
flowchart LR
  A["Whole-number arithmetic"] --> B["Signed numbers on the number line"]
  B --> C["ch00.it02: Adding and subtracting signed numbers"]
  C --> D["THIS UNIT: Multiplying and dividing signed numbers"]
  D --> E["Next: breaking whole numbers apart by multiplication"]
  E --> F["Algebra: rearranging and solving"]
  F --> G["Calculus and probability"]
```

Every equation you rearrange in algebra, and every slope you compute in calculus, depends on getting these signs right. A sign error is the single most common way a correct method gives a wrong answer.

> [!question] Entry Prediction  
> Before reading on, commit to an answer for each, and write one sentence explaining **why**. Don't just state a rule.
>
> 1. $(-3)(-4) = \ ?$
> 2. $5 \div 0 = \ ?$

> [!check]- Answer & Why
>
> 1. **$12$.** The rest of the unit shows that any other answer would break patterns and facts you already trust. If you wrote "12 because two negatives make a positive," you have the right answer but only a slogan as your reason. This unit replaces the slogan with a mechanism.
> 2. **No value (undefined).** The answer is not 0. Division asks "what number times 0 gives 5?", and no number does. If you predicted 0, keep that prediction in mind. We test it directly below.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a water tank)

A tank's water level changes by a fixed amount every hour. Time is measured from *now*: $+3$ hours means 3 hours in the future, and $-3$ hours means 3 hours ago. (We use liters as the unit; any unit works the same way.)

| Rate per hour | Time | Change in level | What happens physically |
| --- | --- | --- | --- |
| $+4$ (filling) | $+3$ (future) | $+12$ | in 3 hours it will be 12 L **higher** |
| $-4$ (draining) | $+3$ (future) | $-12$ | in 3 hours it will be 12 L **lower** |
| $+4$ (filling) | $-3$ (past) | $-12$ | 3 hours ago it **was** 12 L lower |
| $-4$ (draining) | $-3$ (past) | $+12$ | 3 hours ago it **was** 12 L higher |

The last row is the key one. A draining tank had *more* water in the past. Running a loss backward in time gives a gain. So $(-3)(-4) = +12$ is a description of something real. Nobody had to decree it.

#### Stage 2: Representational (the pattern table)

Hold the second number at $-4$ and lower the first number by 1 each row. The first four rows use **only** the familiar "groups of" picture. For example, $3 \times (-4)$ is three moves of $-4$.

| First number | Product with $-4$ | Change from row above |
| --- | --- | --- |
| $3$ | $-12$ | n/a |
| $2$ | $-8$ | up 4 |
| $1$ | $-4$ | up 4 |
| $0$ | $0$ | up 4 |
| $-1$ | **?** | up 4 |
| $-2$ | **?** | up 4 |
| $-3$ | **?** | up 4 |

Each time the first number drops by 1, you remove one group of $-4$, so the product goes **up** by 4. Continuing the pattern gives $4, 8, 12$. Any other values would make the table suddenly change behavior at zero, with no reason for it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" aria-labelledby="sdtitle"><title id="sdtitle">(svg_diagram) Multiplying by a negative: build the size, then flip to the opposite side of zero</title><text x="320" y="28" text-anchor="middle" font-size="14" fill="currentColor">3 × (−4): three moves of −4 land at −12</text><line x1="40" y1="110" x2="600" y2="110" stroke="currentColor" stroke-width="2" /><g stroke="currentColor" stroke-width="2"><line x1="80" y1="103" x2="80" y2="117" /><line x1="160" y1="103" x2="160" y2="117" /><line x1="240" y1="103" x2="240" y2="117" /><line x1="320" y1="100" x2="320" y2="120" /><line x1="400" y1="103" x2="400" y2="117" /><line x1="480" y1="103" x2="480" y2="117" /><line x1="560" y1="103" x2="560" y2="117" /></g><g font-size="13" text-anchor="middle" fill="currentColor"><text x="80" y="136">−12</text><text x="160" y="136">−8</text><text x="240" y="136">−4</text><text x="320" y="136">0</text><text x="400" y="136">4</text><text x="480" y="136">8</text><text x="560" y="136">12</text></g><g fill="none" stroke="`#c0392b`" stroke-width="2"><path d="M320 102 Q280 55 240 102" /><path d="M240 102 Q200 55 160 102" /><path d="M160 102 Q120 55 80 102" /></g><g font-size="12" text-anchor="middle" fill="`#c0392b`"><text x="280" y="66">−4</text><text x="200" y="66">−4</text><text x="120" y="66">−4</text></g><circle cx="80" cy="110" r="6" fill="`#c0392b`" /><path d="M80 118 Q320 210 560 118" fill="none" stroke="`#2471a3`" stroke-width="2" stroke-dasharray="7 5" /><polygon points="560,112 552,126 566,124" fill="`#2471a3`" /><circle cx="560" cy="110" r="6" fill="`#2471a3`" /><text x="320" y="205" text-anchor="middle" font-size="14" fill="`#2471a3`">the first number is −3 instead of 3, so take the opposite: (−3)(−4) = 12</text></svg>

#### Stage 3: Abstract (the invariant rule)

From the table, $(-1)(-4) = 4$, which is exactly **the opposite of** $-4$. Multiplying by a negative does the same-size job as its positive partner and then **flips to the opposite side of zero**.

**Sign rule for a product of two signed numbers:**

1. **Size:** multiply the absolute values (the distances from zero).
2. **Sign:** same signs give a positive result. Different signs give a negative result.
3. **Zero:** anything times $0$ is $0$. Zero has no sign to assign.

**Worked example: $(-6)(-5)$**

- Size: $|-6| \times |-5| = 6 \times 5 = 30$. Distances multiply exactly as in whole-number arithmetic.
- Sign: $6 \times (-5) = -30$, because six moves of $-5$ land left of zero. The first number is negative, which flips that result to $+30$.
- Result: $(-6)(-5) = 30$.

> [!question] Faded Example 1  
> Hold the first number at $-3$. Fill in the products: $(-3)(2)$, $(-3)(1)$, $(-3)(0)$, $(-3)(-1)$, $(-3)(-2)$. What changes from row to row, and why?

> [!check]- Answer & Why  
> $-6,\ -3,\ 0,\ 3,\ 6$. The first two follow from order not mattering: $2 \times (-3)$ is two moves of $-3$, which gives $-6$. Each time the second number drops by 1, you remove one $-3$, so the product goes **up** by 3. Crossing zero, the pattern must continue, which gives $3$ and then $6$. Two negatives produce a positive because the pattern requires it.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule is forced: the splitting check

You already use splitting in mental math: $3 \times 12 = 3 \times 10 + 3 \times 2$. Here is what happens when we insist that splitting keeps working with negatives.

Start from $4 + (-4) = 0$. Then:

$$
(-3) \times \big(4 + (-4)\big) = (-3) \times 0 = 0
$$

Split it the usual way:

$$
(-3)(4) + (-3)(-4) = 0
$$

We know $(-3)(4) = -12$, because order doesn't matter and four moves of $-3$ land at $-12$. So:

$$
-12 + (-3)(-4) = 0
$$

The only number that brings $-12$ back to $0$ is its opposite, $12$. **Therefore $(-3)(-4)$ must be $12$.** Any other value breaks either splitting or the fact that "anything times 0 is 0."

**Boundary conditions:**

- The sign rule only decides the *sign*. The size always comes from ordinary whole-number multiplication.
- Zero is neither positive nor negative, so $(-7)(0) = 0$, never "$-0$ as a different number."

#### Division as the inverse of multiplication

Division **undoes** multiplication. $12 \div 3 = 4$ *because* $4 \times 3 = 12$. Every division is really a multiplication question:

$$
\text{dividend} \div \text{divisor} = \ ? \quad\text{means}\quad ? \times \text{divisor} = \text{dividend}
$$

**Worked examples.** Each one is answered by a multiplication you can check.

| Division | Hidden question | Answer | Check |
| --- | --- | --- | --- |
| $(-12) \div 3$ | $? \times 3 = -12$ | $-4$ | $(-4)(3) = -12$ ✓ |
| $12 \div (-3)$ | $? \times (-3) = 12$ | $-4$ | $(-4)(-3) = 12$ ✓ |
| $(-12) \div (-3)$ | $? \times (-3) = -12$ | $4$ | $(4)(-3) = -12$ ✓ |

Division ends up with **the same sign rule** as multiplication: same signs give a positive quotient, different signs give a negative one. You don't need a second rule to memorize. Because division is defined through multiplication, it inherits multiplication's sign rule.

#### Why division by zero is undefined

$5 \div 0 = \ ?$ means $? \times 0 = 5$. But **every** number times $0$ is $0$, never $5$. No number answers the question, so $5 \div 0$ is **undefined**.

$0 \div 0$ fails in the opposite way. $? \times 0 = 0$ is true for *every* number. A division must produce one definite answer, so $0 \div 0$ is also undefined.

Here is a check that your intuition points the right way. Divide 12 by shrinking divisors: $12 \div 4 = 3$, $12 \div 3 = 4$, $12 \div 2 = 6$, $12 \div 1 = 12$. As the divisor shrinks toward 0, the quotient **grows**. Nothing in that pattern drifts toward 0.

```mermaid
flowchart TD
  A["Whole-number multiplication: groups of"] --> B["Patterns and splitting must keep working"]
  B --> C["Sign rule: same signs give positive, different signs give negative"]
  D["Division asks: what number times the divisor gives the dividend?"]
  C --> E["Division gets the same sign rule"]
  D --> E
  F["Anything times 0 is 0"] --> G["No number times 0 gives 5"]
  D --> G
  G --> H["5 ÷ 0 is undefined"]
  F --> I["Every number times 0 gives 0"]
  I --> J["0 ÷ 0 has no single answer, so it is undefined"]
```

#### Misconception Refutation (Predict → Refute → Repair)

**Misconception 1: "Sign rules are arbitrary conventions."**

> [!question] Predict  
> Suppose someone declares $(-3)(-4) = -12$, as if it were a free choice like driving on the right. Predict what goes wrong.

> [!check]- Answer & Why  
> **Refute:** Three trusted facts break.
>
> - **Pattern table:** the products would go $-4, 0, -4, \dots$, rising by 4 each step and then suddenly falling for no reason.
> - **Splitting:** $(-3)(4) + (-3)(-4)$ would be $-12 + (-12) = -24$. But it must equal $(-3) \times 0 = 0$.
> - **Water tank:** a draining tank would have had *less* water 3 hours ago, which is physically false.
>
> **Repair:** A true convention, like which side of the road to drive on, could be switched without contradiction. The sign rules can't be switched that way. They are the **only** choice consistent with arithmetic that already works.

**Misconception 2: "$5 \div 0 = 0$."**

> [!question] Predict  
> If $5 \div 0$ really equaled $0$, what multiplication would have to be true? Is it?

> [!check]- Answer & Why  
> **Refute:** Division says $5 \div 0 = 0$ means $0 \times 0 = 5$. But $0 \times 0 = 0$. The check fails.
>
> **Repair:** "Undefined" means *no number answers the question*. That is completely different from "the answer is the number zero." Don't confuse it with $0 \div 5 = 0$, which **is** valid because $0 \times 5 = 0$ ✓. Zero can be divided. You just can't divide *by* zero. Calculators show "Error" for $5 \div 0$ for exactly this reason.

---

### Contrasting Cases

| Expression | Operation | Result | Why |
| --- | --- | --- | --- |
| $(-3)(-4)$ | multiply, same signs | $12$ | negative first number flips $-12$ to $12$ |
| $(-3)(4)$ | multiply, different signs | $-12$ | four moves of $-3$ |
| $(-3) + (-4)$ | **add** (non-example) | $-7$ | two leftward moves; "two negatives make a positive" does **not** apply to adding |
| $(-12) \div (-3)$ | divide, same signs | $4$ | $(4)(-3) = -12$ ✓ |
| $0 \div 5$ | divide zero | $0$ | $0 \times 5 = 0$ ✓, one answer |
| $5 \div 0$ | divide by zero | undefined | no number times 0 gives 5 |
| $0 \div 0$ | divide zero by zero | undefined | every number works, so there is no single answer |

The non-example matters. The slogan "two negatives make a positive" is a *multiplication* fact. Applied to addition, it gives the wrong answer.

> [!question] Faded Example 2  
> Compute $(-42) \div 6$. Step 1 is done for you: the hidden question is $? \times 6 = -42$. Finish it and check.

> [!check]- Answer & Why  
> $-7$. Size: $42 \div 6 = 7$. Sign: a positive number times 6 stays positive, so to land on $-42$ the missing number must be negative. Check: $(-7)(6) = -42$ ✓.

> [!question] Faded Example 3 (no scaffolding)  
> Evaluate $9 \div 0$ and $0 \div 9$, and justify each with a multiplication check.

> [!check]- Answer & Why  
> $9 \div 0$ is **undefined**: it would need $? \times 0 = 9$, but anything times 0 is 0. $0 \div 9 = 0$, since $0 \times 9 = 0$ ✓. The position of the zero decides everything. A zero dividend is fine. A zero divisor is not.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism Recall  
> Without quoting "same signs give positive," explain why $(-2)(-5) = 10$. Use either the pattern argument or the splitting argument.

> [!check]- Answer & Why  
> **Pattern:** $2(-5) = -10$, $1(-5) = -5$, $0(-5) = 0$. Each step removes one $-5$, so the product rises by 5. Continuing gives $(-1)(-5) = 5$ and $(-2)(-5) = 10$.  
> **Splitting:** $(-2)\big(5 + (-5)\big) = (-2)(0) = 0$, so $-10 + (-2)(-5) = 0$. That forces $(-2)(-5) = 10$.  
> Either argument works because it shows the result is *forced* by arithmetic you already trust.

> [!question] 2. Discrimination  
> Which of these are positive? (a) $(-8) + (-2)$ (b) $(-8)(-2)$ (c) $(-8) - (-2)$ (d) $(-8) \div (-2)$

> [!check]- Answer & Why  
> Only **(b) $= 16$** and **(d) $= 4$**. (a) is $-10$, from two leftward moves. (c) is $-8 + 2 = -6$, because subtracting means adding the opposite. The sign rule for products and quotients doesn't govern sums. Telling the operation apart comes first.

> [!question] 3. Novel Transfer  
> (i) Find the sign and value of $(-1)(-2)(-3)$, working left to right.  
> (ii) A classmate says: "$0 \div 0 = 1$, because any number divided by itself is 1." Evaluate the claim.

> [!check]- Answer & Why  
> (i) $(-1)(-2) = 2$, then $2 \times (-3) = -6$. Each negative is one flip. Three flips put you on the opposite side from where you started, so the result is negative.  
> (ii) The claim fails. "Divided by itself is 1" is true only when the hidden check has *one* answer: $7 \div 7 = 1$ because $1 \times 7 = 7$. For $0 \div 0$, the check $? \times 0 = 0$ is satisfied by 1, by 5, by $-30$, and by every other number. With no single answer, it is undefined.

> [!question] 4. Spiral Link (ch00.it02)  
> Compute $(-1)(-5)$ and the opposite of $-5$. Then explain how these connect to the step $7 - (-5) = 7 + 5$ from the previous unit.

> [!check]- Answer & Why  
> Both equal $5$. Multiplying by $-1$ *is* taking the opposite. Subtracting $-5$ means adding the opposite of $-5$, which is $5$. The same idea runs through both units: **the opposite of an opposite is the original number**. In subtraction it turns $-(-5)$ into $+5$. In multiplication it turns two flips into no flip.

---

### Retention Anchors

**Lean primitives**

- A product's **size** comes from multiplying absolute values. Its **sign** comes from counting flips: same signs give positive, different signs give negative.
- Multiplying by $-1$ gives the opposite.
- $\text{dividend} \div \text{divisor} = ?$ means $? \times \text{divisor} = \text{dividend}$.
- $n \div 0$ is undefined for every $n$. $0 \div n = 0$ for any nonzero $n$.

**Causal edges**

- Patterns and splitting must keep working, which **forces** $(-3)(-4) = 12$.
- Division is defined by multiplication, which **gives** division the same sign rule.
- Anything times 0 is 0, so no number satisfies $? \times 0 = 5$, **so** $5 \div 0$ is undefined.
- The opposite of an opposite is the original number. This **links** $7 - (-5) = 7 + 5$ to $(-1)(-5) = 5$.

**Refuted misconceptions**

- ✗ "Sign rules are arbitrary." ✓ Any other choice contradicts the pattern table, splitting, and physical reality.
- ✗ "$5 \div 0 = 0$." ✓ The check $0 \times 0 = 5$ fails. Undefined means no answer, not the answer zero.
- ✗ "Two negatives always make a positive." ✓ That holds only for multiplying and dividing. $(-3) + (-4) = -7$.

*Next unit (ch00.it04):* breaking whole numbers apart into the numbers that multiply to make them. The multiplication fluency you built here carries straight into it.
