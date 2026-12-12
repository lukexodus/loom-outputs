## Signed Numbers and Fractions

### Advance Organizer

**Goal.** By the end of this unit you can look at an expression such as $-3^2$ or $\tfrac{2}{3} + \tfrac{1}{4}$, predict whether the answer is positive or negative, and then compute it exactly by hand.

**What you already have.** You can add, subtract, multiply, and divide whole numbers like $0, 1, 2, 3, \dots$ Everything here builds on that.

**When this procedure applies.** Every later topic in this course (vectors, matrices, eigenvalues) is made of sums and products of numbers that can be negative or fractional. If you cannot handle $-\tfrac{3}{4} \times \tfrac{2}{5}$ cleanly, every later computation will stall on the arithmetic rather than the idea.

**Four ideas, introduced in this order:**

| Idea | Plain meaning |
| --- | --- |
| Signed-number arithmetic | Adding, subtracting, multiplying, and dividing numbers that may be below zero |
| Absolute value | How far a number is from zero, ignoring direction |
| Order of operations | The agreed order in which to carry out several operations |
| Fraction arithmetic | Adding, subtracting, multiplying, and dividing parts of a whole |

---

> [!question] Entry Prediction  
> Before reading on, commit to answers (a guess is fine):
>
> 1. Is $-3^2$ equal to $(-3)^2$?
> 2. A student computes $\tfrac{1}{2} + \tfrac{1}{3}$ by adding tops and adding bottoms. What do they get, and is it a sensible answer?
>
> > [!check]- Answer & Why
> >
> > 1. **No.** With the usual order of operations, $-3^2 = -9$, while $(-3)^2 = 9$. The first squares only the $3$ and then applies the minus; the second squares the whole $-3$.
> > 2. Tops-and-bottoms gives $\tfrac{1+1}{2+3} = \tfrac{2}{5}$. That cannot be right: $\tfrac{1}{2}$ alone is already $0.5$, and $\tfrac{2}{5} = 0.4$ is *smaller*. Adding a positive amount to $\tfrac12$ must make it bigger. The correct answer is $\tfrac{5}{6}$, derived below.

---

### Conceptual Why + Worked Example

#### Signed numbers on a number line

Picture a straight line with $0$ in the middle. Positive numbers sit to the right, negative numbers to the left. A **signed number** is just a number that carries a direction: the sign $+$ or $-$ says which side of zero it is on.

Two moves are enough to understand everything:

- **Adding** a number means walking along the line. Adding a positive walks right; adding a negative walks left.
- **Subtracting** a number means walking the opposite way. So $a - b$ is the same as $a + (-b)$.

```mermaid
flowchart LR
  A["-3"] -->|"+5 (walk right 5)"| B["2"]
  B -->|"+(-4) (walk left 4)"| C["-2"]
```

Starting at $-3$, adding $5$ lands on $2$. Adding $-4$ from there lands on $-2$. Subtracting $4$ would give the same landing spot, which is why subtraction is "add the opposite."

#### Absolute value

The **absolute value** of a number, written $|x|$, is its distance from zero. Distance has no direction, so it is never negative:

$$
|5| = 5, \qquad |-5| = 5, \qquad |0| = 0.
$$

Absolute value is the tool for the sign rules below: to multiply or divide, work with the absolute values for the *size* and decide the *sign* separately.

#### Sign rules for multiplying and dividing

| Signs of the two numbers | Sign of the result |
| --- | --- |
| same ($+,+$ or $-,-$) | positive |
| different ($+,-$ or $-,+$) | negative |

**Why "negative times negative is positive."** Multiplying by $-1$ means "flip to the other side of zero." Doing that flip twice returns you to where you started. So $(-1)\times(-1) = +1$, and in general two negatives cancel. Division follows the same sign table because division undoes multiplication.

A quick way to predict a sign for a long product: **count the negatives.** An even count gives a positive result; an odd count gives a negative result.

#### Order of operations

When an expression mixes operations, everyone must evaluate in the same order or the same expression would have different answers. The agreed order, from first to last:

1. Anything inside **parentheses**
2. **Exponent-style operations** (here, squaring written as a small raised $2$)
3. **Multiplication and division**, left to right
4. **Addition and subtraction**, left to right

A leading minus sign in front of something like $3^2$ is *not* part of the $3$. It means "take the opposite of the whole result," and that happens after the squaring. This is the whole reason $-3^2 = -(3\cdot 3) = -9$, whereas $(-3)^2 = (-3)(-3) = 9$.

#### Fractions: why a common bottom is needed

A **fraction** $\tfrac{a}{b}$ means "$a$ pieces, where each piece is one $b$-th of a whole." The bottom number $b$ names the *size of the piece*; the top number $a$ counts the pieces.

You can only add things you count in the same unit. Adding $\tfrac12$ (one half-sized piece) and $\tfrac13$ (one third-sized piece) is like adding "1 apple + 1 orange": you must first re-cut both into the same size piece. Cut everything into sixths:

$$
\frac{1}{2} = \frac{3}{6}, \qquad \frac{1}{3} = \frac{2}{6}, \qquad \text{so } \frac{1}{2}+\frac{1}{3} = \frac{3}{6}+\frac{2}{6} = \frac{5}{6}.
$$

This also refutes tops-and-bottoms: adding the bottoms would change the *size* of the pieces, which makes no sense.

The rules:

- **Add/subtract:** rewrite with a common bottom, then add or subtract the tops, keeping the bottom: $\dfrac{a}{c}+\dfrac{b}{c}=\dfrac{a+b}{c}$.
- **Multiply:** multiply tops together and bottoms together: $\dfrac{a}{b}\times\dfrac{c}{d}=\dfrac{ac}{bd}$. (Taking "$\tfrac{c}{d}$ of" a quantity that is already cut into $b$-ths cuts it into $bd$ smaller pieces and keeps $ac$ of them.)
- **Divide:** flip the second fraction and multiply: $\dfrac{a}{b}\div\dfrac{c}{d}=\dfrac{a}{b}\times\dfrac{d}{c}$. (Dividing by $\tfrac{c}{d}$ asks "how many $\tfrac{c}{d}$-sized pieces fit?" and flipping gives that count.)
- **Simplify** at the end by dividing top and bottom by any whole number that goes into both.

#### Complete worked example

**Problem.** Compute

$$
-\frac{3}{4} \times \frac{2}{5} \;+\; \frac{1}{2}.
$$

**Step 0: predict the sign.** The product has one negative factor, so it is negative; $\tfrac12$ is positive. The product's size is about $0.75 \times 0.4 = 0.3$, which is smaller than $0.5$. So the total should be a *small positive* number.

**Step 1: do the multiplication first** (order of operations: multiplication before addition). Signs differ, so the product is negative. Multiply sizes:

$$
-\frac{3}{4}\times\frac{2}{5} = -\frac{3\cdot 2}{4\cdot 5} = -\frac{6}{20}.
$$

**Step 2: simplify.** Both $6$ and $20$ divide by $2$:

$$
-\frac{6}{20} = -\frac{3}{10}.
$$

**Step 3: get a common bottom for the addition.** We need $-\tfrac{3}{10} + \tfrac{1}{2}$. The bottoms are $10$ and $2$; since $2\times 5 = 10$, rewrite $\tfrac12$ as $\tfrac{5}{10}$.

**Step 4: add the tops, keep the bottom.**

$$
-\frac{3}{10}+\frac{5}{10} = \frac{-3+5}{10} = \frac{2}{10} = \frac{1}{5}.
$$

**Step 5: check against the prediction.** $\tfrac15 = 0.2$ is small and positive. ✓

---

### Faded Example

**Problem.** Compute

$$
\frac{2}{3} - \frac{5}{6} \times \left(-\frac{3}{5}\right).
$$

**Step 0 (sign prediction).** Inside the product there are two negatives: the subtraction sign is *not* part of the product, so look only at $\tfrac56 \times (-\tfrac35)$, which has one negative. Its sign is ______.

**Step 1.** Do the multiplication first. $\dfrac{5}{6}\times\left(-\dfrac{3}{5}\right) = $ ______ (simplify fully).

**Step 2.** Now the expression is $\dfrac{2}{3} - (\text{your Step 1 result})$. Subtracting a negative means ______.

**Step 3.** Common bottom, then combine, then simplify.

> [!question] Fill in the blanks and find the final value
>
> > [!check]- Answer & Why  
> > **Step 0:** negative, because exactly one factor is negative.
> >
> > **Step 1:** $\dfrac{5}{6}\times\left(-\dfrac{3}{5}\right) = -\dfrac{15}{30} = -\dfrac{1}{2}$. (Multiply tops and bottoms, then divide both by $15$.)
> >
> > **Step 2:** Subtracting a negative is the same as adding its opposite (walk the opposite way along the line twice), so $\dfrac{2}{3} - \left(-\dfrac12\right) = \dfrac{2}{3}+\dfrac12$.
> >
> > **Step 3:** Common bottom $6$: $\dfrac{4}{6}+\dfrac{3}{6} = \dfrac{7}{6}$. This cannot be simplified further ($7$ and $6$ share no factor besides $1$).
> >
> > **Answer: $\dfrac{7}{6}$.** Sanity check: $0.67 + 0.5 \approx 1.17$, and $\tfrac76 \approx 1.17$. ✓

---

### Boundary Conditions & Failure Modes

The procedure is reliable, but it breaks in specific, predictable places.

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| **Leading minus before a squared number**, as in $-3^2$ | Treating the minus as part of the $3$ and getting $+9$ | Squaring comes first, then the opposite: $-3^2=-9$. Use parentheses, $(-3)^2 = 9$, when you mean the negative number itself. |
| **Adding tops and bottoms** | $\tfrac12+\tfrac13 = \tfrac25$, which is smaller than $\tfrac12$ | Re-cut into a common bottom first. Always sanity-check: a sum of positives must exceed each part. |
| **Zero in the bottom** | $\tfrac{a}{0}$ has no meaning: no number of zero-sized pieces ever makes a whole | Division by zero is *undefined*; stop and re-examine the problem. |
| **Dividing by a fraction without flipping** | $\tfrac12\div\tfrac14$ computed as $\tfrac18$ | Ask "how many quarters fit in a half?" The answer is $2$, which equals $\tfrac12\times\tfrac41$. |
| **Subtracting a negative** | $5-(-2)$ computed as $3$ | Subtracting a negative walks *right*: $5+2=7$. |
| **Sign lost when simplifying** | $-\tfrac{6}{20}$ simplified to $\tfrac{3}{10}$ | Dividing top and bottom by $2$ changes neither value nor sign. Carry the minus through every line. |
| **Left-to-right ties** | $8 - 3 + 2$ computed as $8-5=3$ | Equal-rank operations go left to right: $(8-3)+2=7$. |

> **Note on "[Inference]" misconceptions.** Two errors are especially common: that $-3^2$ and $(-3)^2$ agree, and that fractions add top-to-top and bottom-to-bottom. The table above shows each one breaks against a simple reality check (a sign flip, or a sum that came out smaller than a piece).

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: Unassisted problem  
> Without a calculator, first predict the sign, then compute exactly:
>
> $$
> \frac{3}{4} - \left(-\frac{1}{6}\right)\times\frac{3}{2} \;-\; 2^2 \cdot \frac{1}{8}.
> $$
>
> (Here $2^2$ means $2\times 2$.)
>
> > [!check]- Answer & Why  
> > **Prediction.** The middle product has one negative, and it is *subtracted*, so it contributes a positive. The last term $2^2\cdot\tfrac18 = 4\cdot\tfrac18=\tfrac12$ is positive and subtracted. Roughly: $0.75 + 0.25 - 0.5 = 0.5$, so expect a small positive.
> >
> > **Step 1: squaring first.** $2^2=4$, so the last term is $4\times\tfrac18=\tfrac{4}{8}=\tfrac12$.
> >
> > **Step 2: the other product.** $\left(-\tfrac16\right)\times\tfrac32 = -\tfrac{3}{12} = -\tfrac14$.
> >
> > **Step 3: rewrite.** $\tfrac34 - \left(-\tfrac14\right) - \tfrac12 = \tfrac34+\tfrac14-\tfrac12$.
> >
> > **Step 4: combine.** $\tfrac34+\tfrac14=\tfrac44=1$, and $1-\tfrac12=\tfrac12$.
> >
> > **Answer: $\tfrac12$.** This matches the prediction. The key moves were: do squaring before multiplying, and turn "subtract a negative" into "add."

> [!question] Part B: Transfer (a new kind of question)  
> A temperature starts at $-\tfrac{7}{2}$ degrees. It changes by $+\tfrac{5}{4}$ degrees, then by $-\tfrac{3}{8}$ degrees. Finally the *total change* is doubled and applied from the start instead. (a) What is the temperature after the first two changes? (b) What would the temperature be if the total change were doubled? Give both as exact fractions.
>
> > [!check]- Answer & Why  
> > **(a)** Use a common bottom of $8$: $-\tfrac72=-\tfrac{28}{8}$, $\tfrac54=\tfrac{10}{8}$, $-\tfrac38$ stays.
> >
> > $$
> > -\tfrac{28}{8}+\tfrac{10}{8}-\tfrac{3}{8}=\tfrac{-28+10-3}{8}=-\tfrac{21}{8}.
> > $$
> >
> > Sanity check: $-3.5+1.25-0.375=-2.625$, and $-\tfrac{21}{8}=-2.625$. ✓
> >
> > **(b)** The total change is $\tfrac{10}{8}-\tfrac{3}{8}=\tfrac{7}{8}$. Doubled: $2\times\tfrac78=\tfrac{14}{8}=\tfrac74$. Applied from the start: $-\tfrac{28}{8}+\tfrac{14}{8}=-\tfrac{14}{8}=-\tfrac{7}{4}$.
> >
> > **Why this transfers:** the same toolkit (number-line walking, common bottoms, multiplication of a fraction by a whole number) handles a physical setting. Nothing new was needed, only careful sign tracking.

---

### Retention Anchors

**Decision triggers (ask these before computing):**

- *Is there a minus sign directly before a squared number?* → square first, then take the opposite, unless parentheses wrap the minus.
- *Am I adding or subtracting fractions?* → stop and find a common bottom first.
- *Am I multiplying or dividing signed numbers?* → count the negatives: even → positive, odd → negative.
- *Is a fraction being divided by a fraction?* → flip the second and multiply.
- *Am I about to subtract a negative?* → rewrite it as adding a positive.

**Invariants (always true):**

- $|x|\ge 0$ for every number; distance is never negative.
- Multiplying or dividing by $-1$ flips the side of zero; doing it twice undoes itself.
- A fraction's value is unchanged if you multiply or divide its top and bottom by the same nonzero whole number.
- A sum of two positives is larger than each of them; if your answer is smaller, something went wrong.

**Common error traps:**

| Trap | Reality |
| --- | --- |
| $-3^2 = 9$ | $-3^2=-9$; only $(-3)^2=9$ |
| $\tfrac12+\tfrac13=\tfrac25$ | $\tfrac12+\tfrac13=\tfrac56$ |
| $5-(-2)=3$ | $5-(-2)=7$ |
| $\tfrac12\div\tfrac14=\tfrac18$ | $\tfrac12\div\tfrac14=2$ |

**Looking ahead.** The next unit (ch00.it02) introduces variables, powers, and distribution. Those ideas lean directly on the sign, order-of-operations, and fraction habits you built here.
