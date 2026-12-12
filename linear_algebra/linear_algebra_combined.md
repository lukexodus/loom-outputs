# Linear Algebra

## Syllabus

### Foundations: Algebra, Geometry, and Reasoning
- Signed Numbers and Fractions
- Variables, Powers, and Distribution
- Solving One Linear Equation
- Points, Axes, and Lines
- Two Equations, Two Unknowns
- Area, Square Roots, and Pythagoras
- Angles, Cosine, and Sine
- Quadratic Equations
- Functions and Composition
- Subscripts and Summation
- From Examples to Derivations
- Readiness Gate: Unaided Mixed Practice

### Vectors: Arrows First, Numbers Second
- Vectors as Movements
- Adding, Scaling, and Subtracting
- Deriving Vector Algebra Rules
- Length and Unit Vectors
- The Dot Product as a Shadow
- Deriving the Component Formula
- Unaided Vector Workshop

### Reachability: Span, Independence, and Basis
- Linear Combinations and Span
- Linear Independence
- Basis and Coordinates
- Three Dimensions and Beyond
- Unaided Reachability Workshop

### Matrices as Motions of Space
- Linear Transformations
- Matrix-Vector Multiplication
- A Gallery of Motions
- Matrix Sums, Multiples, and Identity
- Unaided: Motion to Matrix and Back

### Combining Motions: Matrix Operations
- Multiplication as Composition
- Products of Compatible Shapes
- Which Algebra Rules Survive
- Transpose and Symmetry
- Unaided Matrix Operations Workshop

### Undoing and Collapsing: Determinants, Inverses, and Systems
- Determinant as Area Scaling
- Inverse Matrices
- Gaussian Elimination
- Null Space, Column Space, and Rank
- 3×3 Determinants
- Unaided Synthesis: When Can a Motion Be Undone?

### Eigenvalues and Eigenvectors
- Directions That Do Not Turn
- Deriving the Characteristic Equation
- Finding Eigenvectors
- Trace and Determinant Checks
- Missing and Repeated Eigen-Directions
- 3×3 Eigen-Problems
- Unaided Eigen Workshop

### Eigen-Decomposition
- Change of Basis
- Diagonalization
- Matrix Powers and Long-Run Behavior
- Orthonormal Bases and Orthogonal Matrices
- Symmetric Matrices
- Capstone: Decompose from a Blank Page

---

# Foundations: Algebra, Geometry, and Reasoning

## Signed Numbers and Fractions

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

## Variables, Powers, and Distribution

## Variables, Powers, and Distribution

### Advance Organizer

**Goal.** By the end of this unit you will be able to take an expression like $3(x - 2y) - (x + y)$, open up the brackets, merge the pieces that belong together, and arrive at a shorter expression that means the same thing. Here that expression is $2x - 7y$. Then you will **test** your answer by plugging in numbers.

**Refresher from ch00.it01 (Signed Numbers and Fractions).** A negative times a negative is positive, a negative times a positive is negative, and subtracting a number is the same as adding its opposite: $a - b = a + (-b)$.

**New vocabulary, defined before use:**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Variable** | A letter standing in for a number we have not fixed yet. It is a placeholder, like an empty box. Inside one expression, the same letter always means the same number. | In $3x + x$, both $x$'s are the same number. |
| **Expression** | A recipe of numbers, letters, and operations, with no "=" sign. | $3(x - 2y)$ |
| **Term** | One piece of an expression, separated from the others by $+$ or $-$. The sign in front belongs to the term. | $2x - 7y$ has terms $2x$ and $-7y$. |
| **Coefficient** | The number multiplying the letters in a term. | In $-7y$, the coefficient is $-7$. |
| **Power** | $x^n$ means $n$ copies of $x$ multiplied together. $n$ is the **exponent**. | $x^3 = x \cdot x \cdot x$ |
| **Like terms** | Terms with exactly the same letters raised to exactly the same powers. | $3x^2$ and $-5x^2$ are like; $3x^2$ and $3x$ are not. |
| **Distributive property** | Multiplying a bracket means multiplying *every* term inside it. | $a(b + c) = ab + ac$ |

*Scope default:* this unit uses whole-number exponents $1, 2, 3, \dots$ only. Zero and negative exponents are left for later.

**When this procedure applies:** whenever an expression has brackets multiplied by something (including an invisible $-1$), or has repeated letters that could be merged. Later in this course, vector expressions like $3(\mathbf{u} - 2\mathbf{v}) - (\mathbf{u} + \mathbf{v})$ will simplify by exactly the same moves. That is why we drill this now.

---

> [!question] Entry Prediction  
> A classmate simplifies $3(x - 2y) - (x + y)$ and gets $2x - 5y$.  
> **Before reading on:** do you think that is right? If you think it is wrong, where would you guess the slip happened? Commit to a guess.

> [!check]- Answer & Why  
> It is **wrong**. The correct result is $2x - 7y$. The classmate treated $-(x + y)$ as $-x + y$, so the minus sign changed only the first term in the bracket. That gives $3x - 6y - x + y = 2x - 5y$.  
> The minus in front of a bracket is really "multiply by $-1$," and multiplication reaches **every** term inside: $-(x + y) = -x - y$.  
> **Number test with $x = 5,\ y = 2$:** the original is $3(5 - 4) - (5 + 2) = 3 - 7 = -4$. The classmate's answer is $10 - 10 = 0$, which does not match. The correct answer is $10 - 14 = -4$, which matches.

---

### Conceptual Why + Worked Example

#### Step 1. Concrete: why distribution works

You have **3 boxes**. Each box holds 10 pencils, and then 4 are removed from each box. Count the pencils two ways:

- **Box by box:** each box has $10 - 4 = 6$, so the total is $3 \times 6 = 18$.
- **Totals first:** $3 \times 10 = 30$ pencils went in, $3 \times 4 = 12$ came out, so the total is $30 - 12 = 18$.

The two counts must agree, so $3(10 - 4) = 3\cdot 10 - 3\cdot 4$. The multiplier "3" had to reach **both** the 10 and the 4. Missing either one would give a wrong count.

#### Step 2. Representational: a multiplication grid

Write the outside multiplier on the left and the terms inside the bracket across the top. Every cell is one product you must include.

| $\times$ | $x$ | $-2y$ |
| --- | --- | --- |
| $3$ | $3x$ | $-6y$ |

So $3(x - 2y) = 3x - 6y$. The grid makes it impossible to "forget" a cell.

#### Step 3. Abstract: the rule

$$
a(b + c) = ab + ac \qquad a(b - c) = ab - ac
$$

A bare minus in front of a bracket is a hidden $-1$: $\;-(b + c) = (-1)(b + c) = -b - c$.

#### Why like terms combine

$3x + 5x$ means "3 copies of the number $x$, plus 5 more copies," which is $8$ copies: $8x$. You can only count copies of **the same thing**. So $3x + 5y$ cannot be merged, and neither can $x + x^2$, because $x$ and $x^2$ are different quantities (try $x = 3$: one is $3$, the other is $9$).

#### Why powers multiply by adding exponents

$x^2 \cdot x^3 = (x \cdot x)(x \cdot x \cdot x)$, which is 5 copies of $x$ multiplied together, so it equals $x^5$. Count the factors and you get $x^m \cdot x^n = x^{m+n}$.

A spiral link to signed numbers: $(-3)^2 = (-3)(-3) = 9$, but $-3^2 = -(3 \cdot 3) = -9$. Order of operations says the exponent acts **before** the minus unless brackets say otherwise.

---

#### The procedure

```mermaid
flowchart TD
    A["Expression with brackets"] --> B{"Is there a multiplier or a minus sign in front of a bracket?"}
    B -- "Yes" --> C["Distribute: multiply EVERY term inside, signs included"]
    B -- "No" --> D["Group like terms: same letters, same powers"]
    C --> D
    D --> E["Add coefficients of like terms"]
    E --> F["Spot-test: plug in numbers (avoid 0, 1, and equal values) into original AND result"]
    F -- "Values match" --> G["Accept (one match is evidence, not proof)"]
    F -- "Values differ" --> H["Error exists: recheck each sign in step C"]
    H --> C
```

#### Worked Example: simplify $3(x - 2y) - (x + y)$

| Step | Work | Why this step is allowed |
| --- | --- | --- |
| 1 | $3(x - 2y) = 3x - 6y$ | Distribute the 3 to **both** terms: $3 \cdot x$ and $3 \cdot (-2y) = -6y$ (positive × negative = negative). |
| 2 | $-(x + y) = -x - y$ | The minus is $-1$; distribute it to **both** terms: $(-1)x = -x$ and $(-1)y = -y$. |
| 3 | $3x - 6y - x - y$ | Write all the terms in one line, each carrying its own sign. |
| 4 | $(3x - x) + (-6y - y)$ | Group like terms: $x$-terms together, $y$-terms together. Reordering is safe because each sign travels with its term. |
| 5 | $2x - 7y$ | Add coefficients: $3 - 1 = 2$; $-6 - 1 = -7$. Note $-y$ has a hidden coefficient of $-1$. |

**Spot-test with $x = 5,\ y = 2$:**

- Original: $3(5 - 2\cdot 2) - (5 + 2) = 3(1) - 7 = -4$
- Result: $2(5) - 7(2) = 10 - 14 = -4$ ✓

**Why avoid 0, 1, and equal values?** Choosing $y = 0$ would erase every $y$-term, so a wrong $y$-coefficient would slip through. Choosing $x = y$ cannot catch swapped letters. Choosing 1 hides power mistakes, since $1^2 = 1^3 = 1$.

---

#### Worked Example 2: refuting $(a + b)^2 = a^2 + b^2$

**Numbers first.** Take $a = 2,\ b = 3$. Then $(2 + 3)^2 = 5^2 = 25$, but $2^2 + 3^2 = 4 + 9 = 13$. Since $25 \ne 13$, the claim is false.

**Why it fails.** The square means "the whole bracket times itself": $(a + b)^2 = (a + b)(a + b)$. Distribute twice, letting every term in the first bracket meet every term in the second:

| $\times$ | $a$ | $b$ |
| --- | --- | --- |
| $a$ | $a^2$ | $ab$ |
| $b$ | $ba$ | $b^2$ |

Adding all four cells: $a^2 + ab + ba + b^2 = a^2 + 2ab + b^2$. Here $ab$ and $ba$ are like terms, because multiplication order does not matter.

The naive answer keeps only the diagonal cells and drops the two **cross terms** $2ab$.

**Re-test:** $4 + 2(2)(3) + 9 = 4 + 12 + 9 = 25$ ✓

---

### Faded Example

Simplify $4(2m - n) - 3(m - 2n)$. Some steps are done for you; fill in the blanks.

| Step | Work | Why |
| --- | --- | --- |
| 1 | $4(2m - n) = 8m - 4n$ | Distribute 4 to both terms. |
| 2 | $-3(m - 2n) = \;\boxed{\;?\;}$ | Distribute $-3$ to **both** terms, minding signs. |
| 3 | $8m - 4n + \boxed{\;?\;}$ | Line up all the terms. |
| 4 | $\boxed{\;?\;}$ | Combine like terms. |
| 5 | Test with $m = 3,\ n = 2$: original $= \boxed{?}$, result $= \boxed{?}$ | Both must match. |

> [!question] Fill the four blanks  
> What goes in Step 2, Step 4, and the two values in Step 5?

> [!check]- Answer & Why  
> **Step 2:** $-3m + 6n$. Here $(-3)(m) = -3m$ and $(-3)(-2n) = +6n$, because a negative times a negative is positive. Writing $-3m - 6n$ is the "minus reaches only the first term" error in disguise.  
> **Step 4:** $8m - 4n - 3m + 6n = (8 - 3)m + (-4 + 6)n = 5m + 2n$.  
> **Step 5:** original $= 4(6 - 2) - 3(3 - 4) = 16 - 3(-1) = 16 + 3 = 19$. Result $= 15 + 4 = 19$ ✓. Notice the test itself exercised signed-number arithmetic: $-3 \cdot (-1) = +3$.

> [!question] Faded power step  
> Simplify $2x^2 \cdot 3x^3 - x^5$. The first move is done: $2 \cdot 3 \cdot x^2 \cdot x^3$. Finish it.

> [!check]- Answer & Why  
> $2 \cdot 3 = 6$ and $x^2 \cdot x^3 = x^{2+3} = x^5$ (count the factors: 2 + 3 = 5 copies of $x$). That gives $6x^5 - x^5 = 5x^5$, since these are like terms with the same letter and the same power.  
> Test with $x = 2$: $2(4)\cdot 3(8) - 32 = 192 - 32 = 160$, and $5 \cdot 32 = 160$ ✓.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Correct handling |
| --- | --- | --- |
| Minus before a bracket | Changing only the first sign | $-(p - q + r) = -p + q - r$. Flip **every** sign inside. |
| Exponent on a sum | $(a + b)^2 \to a^2 + b^2$ | Powers do **not** distribute over $+$ or $-$. Write the bracket out twice and distribute. |
| Exponent on a product | (this one is safe) | $(ab)^2 = ab \cdot ab = a^2b^2$, by reordering the factors. Powers *do* spread over multiplication. |
| Exponent scope | $2x^2$ read as $(2x)^2$ | $2x^2 = 2 \cdot x \cdot x$, while $(2x)^2 = 4x^2$. An exponent touches only what is immediately to its left. |
| Distributing over multiplication | $3(xy) \to 3x \cdot 3y$ | Distribution is for brackets with $+$ or $-$ inside. $3(xy) = 3xy$, with the 3 used once. |
| Unlike terms | $x + x^2 \to x^3$, or $2x + 3y \to 5xy$ | Leave them alone. Merging needs the same letters **and** the same powers. |
| Fractions (spiral to ch00.it01) | $\dfrac{2}{x + y} \to \dfrac{2}{x} + \dfrac{2}{y}$ | Splitting works on a **numerator**: $\dfrac{x + y}{2} = \dfrac{x}{2} + \dfrac{y}{2}$. It does **not** work on a denominator. Test with $x = 1, y = 3$: $\tfrac{2}{4} = 0.5$, but $2 + \tfrac{2}{3} \approx 2.67$. |
| The spot-test itself | A match at one point can be luck | A **mismatch** proves an error. A match is strong evidence, not proof. Test at a second, different pair of values when the stakes are high, and avoid 0, 1, and equal values. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Simplify $2(3a - b) - 4(a - 2b) + a$. Then spot-test your answer with $a = 2,\ b = 3$.

> [!check]- Answer & Why  
> Distribute: $6a - 2b - 4a + 8b + a$. The $-4$ reaches $-2b$, giving $+8b$.  
> Combine: $a$-terms $6 - 4 + 1 = 3$; $b$-terms $-2 + 8 = 6$. **Result: $3a + 6b$.**  
> Test: original $= 2(6 - 3) - 4(2 - 6) + 2 = 6 - 4(-4) + 2 = 6 + 16 + 2 = 24$. Result $= 6 + 18 = 24$ ✓.  
> If you got $3a - 10b$, the $-4$ never reached the $-2b$. If you got $a + \dots$, you dropped the lone $+a$, which has a hidden coefficient of $1$.

> [!question] Transfer 1: a squared difference  
> Expand $(x - 3)^2$. Before you start, predict whether the answer is $x^2 - 9$. Then expand and test with $x = 5$.

> [!check]- Answer & Why  
> The answer is **not** $x^2 - 9$; that keeps only the diagonal again. Write the bracket out twice: $(x - 3)(x - 3)$. The grid cells are $x^2,\ -3x,\ -3x,\ (+9)$, and $(-3)(-3) = +9$.  
> **Result: $x^2 - 6x + 9$.**  
> Test: $(5 - 3)^2 = 4$, and $25 - 30 + 9 = 4$ ✓. The wrong guess gives $25 - 9 = 16$, which does not match.

> [!question] Transfer 2: diagnose someone else's work  
> A student writes $-(2a - 3b + c) = -2a - 3b + c$.  
> Find every error, give the correct expansion, and prove the student is wrong with one numerical test.

> [!check]- Answer & Why  
> Only the first sign was flipped. Distributing $-1$ to each term gives $(-1)(2a) = -2a$, $(-1)(-3b) = +3b$, and $(-1)(c) = -c$.  
> **Correct: $-2a + 3b - c$.** The student made two errors: the $b$-term and the $c$-term.  
> Test with $a = 2, b = 3, c = 4$: original $= -(4 - 9 + 4) = -(-1) = 1$. Student's version $= -4 - 9 + 4 = -9$, which does not match. Correct version $= -4 + 9 - 4 = 1$ ✓.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A number or letter touching a bracket | Distribute it to **every** term inside. |
| A bare minus before a bracket | Treat it as $-1$ and flip **every** sign inside. |
| A bracket with an exponent, like $(\ldots)^2$ | Write the bracket out that many times; never square term by term. |
| Several terms with matching letters **and** powers | Add their coefficients (a lone $x$ has coefficient $1$; a lone $-x$ has $-1$). |
| A finished simplification | Spot-test the original and the result at the same numbers, avoiding 0, 1, and equal values. |

**Invariants (always true)**

- Simplifying never changes an expression's value. Original and result agree for **every** choice of numbers.
- $a(b + c) = ab + ac$, and the multiplier reaches each term.
- $x^m \cdot x^n = x^{m+n}$, because you are counting factors.
- $(ab)^n = a^n b^n$, but $(a + b)^n \ne a^n + b^n$ in general.

**Error traps**

1. $-(x + y) \to -x + y$: the minus stopped after one term.
2. $(a + b)^2 \to a^2 + b^2$: the cross terms $2ab$ vanished.
3. $-3^2 \to 9$: the exponent binds before the minus, so $-3^2 = -9$.
4. $x + x^2 \to x^3$: unlike terms were merged.
5. Testing with $0$ or $1$ and trusting a "match" that those values could not have caught.

## Solving One Linear Equation

## Solving One Linear Equation

### Advance Organizer

**Goal.** By the end you can take an equation with one unknown, isolate the unknown, say why each step leaves the answer unchanged, and prove your answer is right.

**Refreshers (one sentence each).**

- *Variables, Powers, and Distribution (ch00.it02):* a letter such as $x$ is a placeholder for a number, and distributing means $a(b + c) = ab + ac$.
- *Rearranging a single equation:* you have already rewritten an equation so a chosen letter stands alone, and here you learn why that works.

**Words used here.**

- An **equation** is two expressions joined by $=$. It claims they have the same value.
- The **unknown** is the letter standing for a number we don't know yet.
- A **solution** is a number that makes the equation true when it replaces the unknown.
- A **linear equation** is one where the unknown is only added, subtracted, multiplied by a number, or divided by a number. It is never raised to a power such as $x^2$.

**Three new ideas.**

1. **Equation as balance.** Both sides hold equal value, like two pans of a scale.
2. **Inverse operations.** Adding and subtracting undo each other, and so do multiplying and dividing.
3. **Check by substitution.** You put your answer back into the original equation to test it.

**Use this procedure when** there is one unknown and it appears only to the first power.

> [!question] Entry Prediction  
> Sam solves $x + 3 = 7$ by "moving the 3 over" and writes $x = 7 + 3$, so $x = 10$.  
> Predict: is $10$ a solution? Whatever you answer, say what Sam's move got wrong.

> [!check]- Answer & Why  
> No. Replace $x$ with $10$ in the original: $10 + 3 = 13$, and $13 \neq 7$. Sam's rewrite looked like a rule, but the rule has a reason. The $3$ is **added** to $x$ on the left, so undoing it means **subtracting** $3$, and that has to happen on both sides. The correct result is $x = 7 - 3 = 4$. The sign flip is not a separate trick. It is what "undo" means. The rest of this unit explains why.

### Conceptual Why + Worked Example

#### Concrete, then picture

A closed box holds an unknown number of pencils. Next to the box sit $3$ loose pencils. Together they balance exactly against a pile of $7$ pencils. To find what is in the box, you could take $3$ pencils off the left pan. The scale would tip, unless you also take $3$ pencils off the right pan. Then the box balances $4$ pencils.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 220" role="img" font-family="sans-serif" font-size="14" fill="none" stroke="currentColor" stroke-width="2">  
<title>(svg_diagram) Balance scale: left pan holds x and 3, right pan holds 7, so x + 3 = 7</title>  
<line x1="60" y1="60" x2="460" y2="60" />  
<line x1="260" y1="60" x2="260" y2="170" />  
<line x1="220" y1="170" x2="300" y2="170" />  
<line x1="60" y1="60" x2="60" y2="150" />  
<line x1="200" y1="60" x2="200" y2="150" />  
<line x1="60" y1="150" x2="200" y2="150" />  
<line x1="320" y1="60" x2="320" y2="150" />  
<line x1="460" y1="60" x2="460" y2="150" />  
<line x1="320" y1="150" x2="460" y2="150" />  
<rect x="75" y="110" width="50" height="40" />  
<text x="100" y="136" text-anchor="middle" stroke="none" fill="currentColor">x</text>  
<rect x="135" y="110" width="50" height="40" />  
<text x="160" y="136" text-anchor="middle" stroke="none" fill="currentColor">3</text>  
<rect x="350" y="110" width="80" height="40" />  
<text x="390" y="136" text-anchor="middle" stroke="none" fill="currentColor">7</text>  
<text x="130" y="176" text-anchor="middle" stroke="none" fill="currentColor">x + 3</text>  
<text x="390" y="176" text-anchor="middle" stroke="none" fill="currentColor">7</text>  
<text x="260" y="208" text-anchor="middle" stroke="none" fill="currentColor">Balanced: x + 3 = 7. Remove 3 from both pans to get x = 4.</text>  
</svg>

#### Abstract: why the steps are safe

The scale rule is the whole idea. **If the pans balance, they still balance after you do the same thing to both.** Adding $5$ to both pans, taking $2$ off both, doubling both, and halving both all keep the balance.

A second fact matters just as much. Each of those moves can be **undone**. Add $5$ and you can later subtract $5$ to return to where you were. Because every step can be undone, no number that was a solution gets lost, and no false solution sneaks in. The new equation and the old one have exactly the same solutions.

Here is what "moving a term across the equals sign" really is:

| Shortcut people say | What actually happened |
| --- | --- |
| $x + 3 = 7 \;\to\; x = 7 - 3$ | Subtract $3$ from **both** sides. On the left, $3 - 3 = 0$, so only $x$ remains. On the right, $7 - 3$ appears. |
| $x - 3 = 7 \;\to\; x = 7 + 3$ | Add $3$ to **both** sides. On the left, $-3 + 3 = 0$. On the right, $7 + 3$ appears. |

The term did not travel. It cancelled on one side and the same operation showed up on the other. The sign "flips" because the **inverse** (opposite) operation was used.

#### Worked Example 1: $3x - 5 = 16$

**Plan.** Building $3x - 5$ from $x$ takes two moves in order: multiply by $3$, then subtract $5$. You undo them in **reverse order**, the way you take off shoes before socks. That means undoing the subtraction first and the multiplication second. This is the order of operations run backwards.

1. **Add $5$ to both sides.**

   $$
   3x - 5 + 5 = 16 + 5 \;\Rightarrow\; 3x = 21
   $$

   *Why:* subtracting $5$ is undone by adding $5$. The left side's $-5 + 5$ is $0$. Doing it to both sides keeps the balance.
2. **Divide both sides by $3$.**

   $$
   \frac{3x}{3} = \frac{21}{3} \;\Rightarrow\; x = 7
   $$

   *Why:* $x$ is multiplied by $3$, and dividing by $3$ undoes that. On the left, $\frac{3}{3} = 1$, leaving $1 \cdot x = x$.
3. **Check by substitution in the original equation.**

   $$
   3(7) - 5 = 21 - 5 = 16 \;\checkmark
   $$

   *Why:* the check uses the **original** equation so that any slip in steps 1 and 2 would show up.

#### Worked Example 2: unknown on both sides, $5x + 4 = 2x + 13$

When the unknown is on both sides, first gather its terms on one side. This is the like-terms idea from ch00.it02.

1. **Subtract $2x$ from both sides.**

   $$
   5x + 4 - 2x = 2x + 13 - 2x \;\Rightarrow\; 3x + 4 = 13
   $$

   *Why:* $5x - 2x$ are like terms and combine to $3x$. On the right, $2x - 2x = 0$.
2. **Subtract $4$ from both sides.** $\;3x = 9$  
   *Why:* it undoes the "$+4$".
3. **Divide both sides by $3$.** $\;x = 3$
4. **Check.** Left side: $5(3) + 4 = 19$. Right side: $2(3) + 13 = 19$. Both sides match. $\checkmark$

#### The procedure as a path

```mermaid
flowchart TD
  A["Start: one equation, one unknown x"] --> B["Simplify each side: distribute, combine like terms"]
  B --> C["Gather x-terms on one side: add or subtract the same x-term on both sides"]
  C --> D["Undo adding or subtracting: do the opposite on both sides"]
  D --> E["Undo multiplying or dividing: do the opposite on every term of both sides"]
  E --> F["Result: x equals a number"]
  F --> G["Check: substitute into the ORIGINAL equation"]
  G -->|"both sides equal"| H["Done: solution confirmed"]
  G -->|"sides differ"| B
```

### Faded Example

Solve $2(x + 4) - 3 = 15$. Steps 1 and 5 are shown. Fill in the blanks for steps 2 to 4.

1. Distribute: $2x + 8 - 3 = 15$
2. Combine like terms: $2x + \_\_\_ = 15$
3. Undo the added number on both sides: $2x = ___$
4. Undo the multiplication on both sides: $x = \_\_\_$
5. Check in the original: $2(___ + 4) - 3 = ___$

> [!question] Fill the blanks  
> Complete steps 2 to 4 and the check. For each step, say which operation you did to **both** sides.

> [!check]- Answer & Why  
> 2. $8 - 3 = 5$, so $2x + 5 = 15$. The numbers $8$ and $-3$ are like terms (plain numbers) and combine.  
> 3. Subtract $5$ from both sides: $2x = 10$. Subtracting undoes the "$+5$".  
> 4. Divide both sides by $2$: $x = 5$. Dividing undoes the multiplication by $2$.  
> 5. Check: $2(5 + 4) - 3 = 2(9) - 3 = 18 - 3 = 15$. $\checkmark$
>
> Distributing first matters because it turns the parentheses into plain terms you can combine. The alternative is to divide by $2$ first, but then every term must be divided, which is easier to get wrong.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| **Operation on one side only** | $x + 3 = 7$, subtract $3$ from the left only, giving $x = 7$. Check: $7 + 3 = 10 \neq 7$. The scale tipped. | Do every operation to **both** sides. |
| **Wrong inverse** | $x + 3 = 7$, add $3$ to both sides, giving $x + 6 = 10$. Nothing was undone. | Pair them: add with subtract, multiply with divide. |
| **Operation skips a term** | $3x + 6 = 15$, divide only $3x$ by $3$, giving $x + 6 = 15$ and $x = 9$. Check: $3(9) + 6 = 33 \neq 15$. | Divide **every** term: $x + 2 = 5$, so $x = 3$. Or undo the $+6$ first. |
| **Negative multiplier** | In $-x = 4$, the unknown is not alone. $-x$ means $-1 \cdot x$. | Divide both sides by $-1$: $x = -4$. |
| **Checking the wrong equation** | Substituting into your rewritten equation hides an earlier slip. | Always substitute into the **original**. |
| **Zero multiplier** | Never divide by $0$, and never multiply both sides by $0$, because that step cannot be undone. If the number multiplying the unknown becomes $0$, this procedure cannot isolate it. | Stop. That case is outside this unit. |
| **Unknown with a power** | In an equation like $x^2 = 9$, the unknown is not only added, subtracted, multiplied, or divided. Undoing a power is not among the inverse operations here. | Outside this unit. This procedure covers first-power unknowns only. |

One more limit: a passing check proves your number works. It does not prove the number was found the **right** way, so a lucky wrong path can still pass. A failing check always means something went wrong.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A (unassisted)  
> Solve $4(x - 2) = 2x + 6$. Show every step, state the operation done to both sides, and check in the original equation.

> [!check]- Answer & Why
>
> 1. Distribute: $4x - 8 = 2x + 6$.
> 2. Subtract $2x$ from both sides: $2x - 8 = 6$. This gathers the unknown on one side.
> 3. Add $8$ to both sides: $2x = 14$. It undoes the "$-8$".
> 4. Divide both sides by $2$: $x = 7$.
> 5. Check: left side $4(7 - 2) = 4 \cdot 5 = 20$. Right side $2(7) + 6 = 20$. $\checkmark$
>
> The order is always: simplify, gather the unknown, undo adding or subtracting, then undo multiplying or dividing.

> [!question] Problem B (transfer to a new setting)  
> Plan A charges 150 pesos plus 5 pesos per text message. Plan B charges 100 pesos plus 7 pesos per text message. Let $t$ be the number of text messages. Write one equation saying the two plans cost the same, solve it, and check it.

> [!check]- Answer & Why  
> Plan A costs $150 + 5t$ and Plan B costs $100 + 7t$. "Same cost" gives:
>
> $$
> 150 + 5t = 100 + 7t
> $$
>
> 1. Subtract $5t$ from both sides: $150 = 100 + 2t$.
> 2. Subtract $100$ from both sides: $50 = 2t$.
> 3. Divide both sides by $2$: $25 = t$, which says the same as $t = 25$.
> 4. Check: Plan A is $150 + 5(25) = 275$ and Plan B is $100 + 7(25) = 275$. $\checkmark$
>
> Nothing about the procedure changed. Only the story is new. Subtracting the **smaller** unknown term ($5t$) keeps the remaining multiplier positive, which avoids a negative multiplier. Subtracting $7t$ instead also works and gives $-2t = -50$.

### Retention Anchors

**Decision triggers**

| If you see... | Do this |
| --- | --- |
| Parentheses | Distribute first, then combine like terms. |
| The unknown on both sides | Subtract one side's unknown term from both sides. |
| A number added to or subtracted from the unknown's term | Do the opposite on both sides. |
| A number multiplying or dividing the unknown | Do the opposite to every term on both sides. |
| A finished answer | Substitute into the **original** equation. |

**Invariants**

- Every step does the same operation to both sides, so the scale stays balanced.
- Every step can be undone, so the solutions never change.
- Undo operations in the reverse of the order they were applied.

**Error traps**

- "Moving" a term means cancelling it on one side and applying the opposite operation on the other. The sign changes because the operation is inverted.
- Dividing or multiplying only some terms.
- Checking in a rewritten equation instead of the original.
- Reading $-x$ as if it were $x$.

**Looking ahead.** The next unit puts equations like these into a picture, so you can see what a solution looks like.

## Points, Axes, and Lines

## Points, Axes, and Lines

### Advance Organizer

**Where you are:** Foundations, Unit 4. Linear algebra relies heavily on pictures, and this unit builds the grid they are drawn on.

**What you bring:** In ch00.it03 you solved equations such as $2x + 1 = 7$ by applying inverse operations to both sides, then checked the answer by substitution (putting the number back in).

**The new problem:** The equation $y = 2x + 1$ has *two* letters. One number can't answer it, because you need a value for $x$ **and** a value for $y$. This unit shows how to record such an answer and how to draw all the answers at once.

> [!question] Entry Prediction  
> Look at $y = 2x + 1$. Commit to an answer for each before reading on.
>
> 1. How many choices of $x$ and $y$ make it true: exactly one, just a few, or more than you could ever list?
> 2. If you marked each choice as a dot on grid paper, would you see a scattered cloud, a straight line, or a curve?
> 3. Do "$x = 2, y = 5$" and "$x = 5, y = 2$" both work?

> [!check]- Answer & Why
>
> 1. **More than you could ever list.** You may pick *any* number for $x$, and the equation then tells you the matching $y$.
> 2. **A straight line.** Each time $x$ goes up by 1, $y$ goes up by the same amount, 2.
> 3. **Only the first.** $2(2) + 1 = 5$ is true. But $2(5) + 1 = 11$, which is not 2. Each number has its own job.

### Concrete-to-Abstract Model

#### 1. A concrete case: walking from a fountain

Picture a town square paved with square tiles, with a fountain in the middle. To describe a spot, you give two instructions:

- **First:** how many tiles to walk east (a negative number means west).
- **Second:** how many tiles to walk north (a negative number means south).

"2, then 5" means 2 east and 5 north. "5, then 2" means 5 east and 2 north. You end up on a different tile.

#### 2. The picture: axes and origin

On paper, draw one number line running left to right and another running up and down, crossing at their zeros.

- These two number lines are the **axes** (one is an *axis*). The left-right one is the **$x$-axis**, and the up-down one is the **$y$-axis**.
- The spot where they cross is the **origin**. It plays the role of the fountain: every walk starts there.

#### 3. The notation: ordered pair

We write a spot as $(x, y)$, for example $(2, 5)$. This is an **ordered pair**: two numbers where the order carries meaning. The first says how far to step right (or left), and the second how far to step up (or down). These two numbers are called the point's **coordinates**. The origin is $(0, 0)$.

To **plot** a point means to mark it on the grid.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 340" width="340" role="img" aria-label="The points (2, 5) and (5, 2) are in different places (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Order matters: (2, 5) and (5, 2) (svg_diagram)</title>  
<path d="M20 40V320M100 40V320M140 40V320M180 40V320M220 40V320M260 40V320M300 40V320M20 40H300M20 80H300M20 120H300M20 160H300M20 200H300M20 240H300M20 320H300" stroke="currentColor" stroke-opacity="0.15" fill="none" />  
<path d="M20 280H310M60 320V30" stroke="currentColor" stroke-width="2" fill="none" />  
<g fill="currentColor" font-size="12">  
<text x="316" y="284">x</text><text x="57" y="22">y</text>  
<text x="96" y="296">1</text><text x="136" y="296">2</text><text x="176" y="296">3</text><text x="216" y="296">4</text><text x="256" y="296">5</text><text x="296" y="296">6</text>  
<text x="46" y="244">1</text><text x="46" y="204">2</text><text x="46" y="164">3</text><text x="46" y="124">4</text><text x="46" y="84">5</text><text x="46" y="44">6</text>  
<text x="14" y="296">origin</text>  
</g>  
<circle cx="60" cy="280" r="4" fill="currentColor" />  
<path d="M60 80H140V280" stroke="`#2f7ed8`" stroke-width="2" stroke-dasharray="5 4" fill="none" />  
<path d="M60 200H260V280" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="5 4" fill="none" />  
<circle cx="140" cy="80" r="6" fill="`#2f7ed8`" />  
<circle cx="260" cy="200" r="6" fill="`#d9730d`" />  
<text x="148" y="74" font-size="14" fill="`#2f7ed8`">(2, 5)</text>  
<text x="268" y="194" font-size="14" fill="`#d9730d`">(5, 2)</text>  
</svg>

#### 4. A rule that picks out spots

Now give the walker a rule: **"The north number must be one more than twice the east number."** In symbols, $y = 2x + 1$.

A pair that makes the equation true is called a **solution** of the equation. Choose some values of $x$ and calculate $y$:

| $x$ (you choose) | $2x + 1$ | Solution $(x, y)$ |
| --- | --- | --- |
| $-2$ | $-3$ | $(-2, -3)$ |
| $-1$ | $-1$ | $(-1, -1)$ |
| $0$ | $1$ | $(0, 1)$ |
| $1$ | $3$ | $(1, 3)$ |
| $2$ | $5$ | $(2, 5)$ |
| $3$ | $7$ | $(3, 7)$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 420" width="300" role="img" aria-label="Solutions of y = 2x + 1 lie on one straight line; the point (3, 2) is off it (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>The line y = 2x + 1 (svg_diagram)</title>  
<path d="M30 40V400M60 40V400M90 40V400M150 40V400M180 40V400M210 40V400M240 40V400M30 40H240M30 70H240M30 100H240M30 130H240M30 160H240M30 190H240M30 220H240M30 250H240M30 310H240M30 340H240M30 370H240M30 400H240" stroke="currentColor" stroke-opacity="0.15" fill="none" />  
<path d="M30 280H250M120 400V30" stroke="currentColor" stroke-width="2" fill="none" />  
<g fill="currentColor" font-size="11">  
<text x="256" y="284">x</text><text x="117" y="22">y</text>  
<text x="53" y="294">-2</text><text x="83" y="294">-1</text><text x="147" y="294">1</text><text x="177" y="294">2</text><text x="207" y="294">3</text>  
<text x="108" y="224">2</text><text x="108" y="164">4</text><text x="108" y="104">6</text><text x="104" y="344">-2</text>  
</g>  
<path d="M45 400L225 40" stroke="`#2f7ed8`" stroke-width="2.5" fill="none" />  
<g fill="`#2f7ed8`"><circle cx="60" cy="370" r="5" /><circle cx="90" cy="310" r="5" /><circle cx="120" cy="250" r="5" /><circle cx="150" cy="190" r="5" /><circle cx="180" cy="130" r="5" /><circle cx="210" cy="70" r="5" /></g>  
<g fill="currentColor" font-size="12">  
<text x="52" y="374" text-anchor="end">(-2, -3)</text><text x="82" y="308" text-anchor="end">(-1, -1)</text><text x="128" y="256">(0, 1)</text><text x="158" y="196">(1, 3)</text><text x="188" y="136">(2, 5)</text><text x="218" y="76">(3, 7)</text>  
</g>  
<circle cx="210" cy="220" r="5" fill="none" stroke="`#d9730d`" stroke-width="2.5" />  
<text x="218" y="224" font-size="12" fill="`#d9730d`">(3, 2) off</text>  
</svg>

#### 5. Why it is straight, and the invariant

Replace $x$ with $x + 1$ and use the distributive property:

$$
2(x + 1) + 1 = 2x + 3 = (2x + 1) + 2
$$

So one step right *always* means two steps up, wherever you start. A climb that never changes makes a straight path.

The gaps between dots count too. For $x = \frac{1}{2}$, we get $y = 2$, and $(\frac{1}{2}, 2)$ sits right on the line.

> **A line is the picture of all solutions of its equation.** A point is on the line exactly when its coordinates make the equation true.

"Exactly when" works in both directions: true means on the line, and false means off it. The drawing continues past the edges of your paper.

```mermaid
flowchart TD
    A["A point (x, y) and an equation"] --> B["Put the first number in place of x<br/>and the second in place of y"]
    B --> C["Work out each side"]
    C --> D{"Are the two sides equal?"}
    D -->|Yes| E["The point is ON the line"]
    D -->|No| F["The point is OFF the line"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Task:** Plot $3x + 2y = 6$, then decide whether $(4, -3)$ and $(3, -1)$ are on it.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Choose $x = 0$ | $2y = 6$, so $y = 3$. Point $(0, 3)$ | Zero removes the $x$ term, leaving an easy equation. This point is on the $y$-axis. |
| 2. Choose $y = 0$ | $3x = 6$, so $x = 2$. Point $(2, 0)$ | The same shortcut for the other letter. This point is on the $x$-axis. |
| 3. Find a third point: $x = -2$ | $-6 + 2y = 6$, so $2y = 12$ and $y = 6$. Point $(-2, 6)$ | Two points fix a straight line. The third catches mistakes: if it doesn't line up, recheck. |
| 4. Draw | Plot all three, lay a ruler through them, and extend past the end dots | The solutions don't stop at the points you calculated. |
| 5. Test $(4, -3)$ | $3(4) + 2(-3) = 12 - 6 = 6$ ✓ | Both sides match, so it is **on** the line. |
| 6. Test $(3, -1)$ | $3(3) + 2(-1) = 9 - 2 = 7 \neq 6$ ✗ | The sides differ (the symbol $\neq$ means "is not equal to"), so it is **off** the line. |

#### Faded example 1: you finish it

> [!question] Complete the plot of $x - 2y = 4$  
> The first point is done: choosing $x = 0$ gives $-2y = 4$, so $y = -2$, giving $(0, -2)$.
>
> 1. Choose $y = 0$. What is the point?
> 2. Choose $x = 2$ as a check. What is the point?
> 3. Draw the line. Does it rise or fall as you move right?

> [!check]- Answer & Why
>
> 1. $x - 2(0) = 4$, so $x = 4$. The point is $(4, 0)$.
> 2. $2 - 2y = 4$. Subtract 2 from both sides: $-2y = 2$. Divide by $-2$: $y = -1$. The point is $(2, -1)$.
> 3. It **rises**. Going from $(0, -2)$ to $(2, -1)$ to $(4, 0)$, each 2 steps right brings 1 step up.

#### Faded example 2: less support

> [!question] Plot and test  
> For $y = -x + 3$, find three points and draw the line. Then decide whether $(5, -2)$ and $(-2, 1)$ are on it.

> [!check]- Answer & Why  
> Possible points are $(0, 3)$, $(1, 2)$ and $(3, 0)$. Yours may differ and still lie on the same line.
>
> - $(5, -2)$: the right side is $-5 + 3 = -2$, which matches $y$. **On.**
> - $(-2, 1)$: the right side is $-(-2) + 3 = 5$, but $y = 1$. **Off.** Watch the two negative signs.

#### Misconception repair: "The order inside $(x, y)$ doesn't matter"

**Why it is tempting:** Order doesn't matter in $2 + 5 = 5 + 2$, so a pair of numbers can look the same way.

**Why it is wrong:** The comma is not an addition. The first position always means left-right and the second always means up-down. Swapping the numbers swaps the instructions. For $3x + 2y = 6$, the point $(2, 0)$ is on the line, but testing $(0, 2)$ gives $4$, not $6$.

> [!question] A tricky case  
> Both $(1, 4)$ and $(4, 1)$ satisfy $x + y = 5$. Does this show they are the same point?

> [!check]- Answer & Why  
> **No.** One is 1 right and 4 up; the other is 4 right and 1 up. They are two different dots on the same line. This happens here because $x$ and $y$ play matching roles in this equation. A swapped pair can sometimes work, but you must test it. The swapped pair is the same point only when both numbers are equal, as in $(3, 3)$.

### Exit Check (Production & Transfer)

Try these without looking back.

> [!question] 1. Explain the cause  
> A classmate draws $y = 3x - 2$ and says, "$(4, 11)$ looks like it's on my line, so it is." How would you settle this, and why is your method more trustworthy than the drawing?

> [!check]- Answer & Why  
> Substitute $x = 4$: $3(4) - 2 = 10$, not $11$. The point is **off** the line, one step above $(4, 10)$.
>
> The line is *defined* as the picture of all pairs that make the equation true, so substitution tests membership directly. A hand drawing has thick strokes and small errors that can hide a near miss.

> [!question] 2. Find the missing number  
> The point $(6, ?)$ lies on $4x - 3y = 12$. Find the missing number. Then decide whether the swapped pair is also on the line.

> [!check]- Answer & Why  
> Being on the line means the equation is true, so $24 - 3y = 12$. Then $-3y = -12$ and $y = 4$. The point is $(6, 4)$.
>
> Swapped, $(4, 6)$ gives $16 - 18 = -2 \neq 12$, so it is **off** the line.

> [!question] 3. New setting  
> Pens cost $2 each and notebooks cost $3 each. You spend exactly $18. Let $x$ be the number of pens and $y$ the number of notebooks.
>
> 1. Write the equation.
> 2. Which describes a valid purchase: $(3, 4)$ or $(4, 3)$?
> 3. Is every point on the drawn line a possible purchase?

> [!check]- Answer & Why
>
> 1. $2x + 3y = 18$, since pen cost plus notebook cost equals the total.
> 2. $(3, 4)$: $6 + 12 = 18$ ✓. But $(4, 3)$ gives $8 + 9 = 17$ ✗. The first position counts pens and the second counts notebooks.
> 3. **No.** You can't buy $-3$ pens or half a notebook. The equation gives a whole line, and the real situation allows only the points with whole numbers that are zero or more.

> [!question] 4. Stretch: a missing letter  
> On the same grid, what does $x = 3$ look like? Is $(3, -7)$ on it? Is $(-7, 3)$?

> [!check]- Answer & Why  
> It is a **straight up-and-down line** crossing the $x$-axis at $(3, 0)$. The equation requires the first number to be 3 and places no limit on the second. So $(3, -7)$ is on it, and $(-7, 3)$ is not.

### Retention Anchors

**Core primitives**

- **Axes and origin:** two number lines, left-right ($x$) and up-down ($y$), crossing at $(0, 0)$.
- **Ordered pair $(x, y)$:** right or left first, then up or down.
- **Line of an equation:** the picture of all its solutions.

**Causal edges**

- Choose one value → the equation determines the other → you get a point.
- Equal steps in $x$ produce equal changes in $y$ → the points form a straight line.
- Substitution makes the equation true ↔ the point is on the line.

**Boundary conditions**

- Straight lines come from equations where $x$ and $y$ are only multiplied by fixed numbers and added or subtracted, with at least one of the two present. By contrast, $y = x^2$ passes through $(0, 0)$, $(1, 1)$ and $(2, 4)$, which are not in a straight line.
- $x = \text{number}$ is up-and-down; $y = \text{number}$ is left-to-right.
- A real situation may allow only some points on the line.

**Next:** ch00.it05, *Two Equations, Two Unknowns*, puts two of these rules on the table together.

## Two Equations, Two Unknowns

## Two Equations, Two Unknowns

### Advance Organizer

**Goal.** By the end you will be able to do two things:

1. Sketch two lines and predict whether they share one point, no point, or every point.
2. Compute that shared point by hand with two methods, **substitution** and **elimination**.

**What you already have.**

- From *Solving One Linear Equation*: you can isolate an unknown with inverse operations and confirm the result by substituting it back.
- From *Points, Axes, and Lines*: an ordered pair $(x, y)$ is a point, and the line of an equation is the picture of every pair that makes the equation true.

**Four new ideas, in plain words.**

- **Simultaneous solution:** an ordered pair that makes *both* equations true at the same time ("simultaneous" means "at once").
- **Substitution method:** use one equation to say what an unknown equals, then swap that into the other equation.
- **Elimination method:** combine the two equations so one unknown cancels out ("eliminate" means "remove").
- **Zero or infinitely many solutions:** sometimes no pair works, and sometimes every pair on a line works.

**When this applies.** Both equations look like (number)$x$ + (number)$y$ = (number). The number multiplying an unknown is its **coefficient**. These are called **linear** equations because their pictures are straight lines.

> [!question] Entry Prediction  
> Two equations share the same two unknowns:
>
> $x + y = 10$ and $x + y = 12$
>
> How many ordered pairs $(x, y)$ make **both** true at once: none, exactly one, or infinitely many? Commit to a guess, and say what the two lines would look like.
>
> > [!check]- Answer & Why  
> > **None.** One pair of numbers cannot add up to 10 and to 12 at the same time.
> >
> > Each equation alone has infinitely many solutions, such as $(10,0)$, $(5,5)$ and $(4,6)$ for the first. So each one is a whole line. These two lines run in the same direction but sit in different places, so they never meet.
> >
> > The lesson is that "two equations, two unknowns" does *not* promise exactly one answer. The rest of this unit shows when it does, and how to tell before you compute.

### Conceptual Why + Worked Example

#### Why the answer must sit on both lines

Start with a concrete puzzle: *two numbers add to 10, and the first is 2 more than the second*. In symbols:

$$
(1)\; x + y = 10 \qquad (2)\; x - y = 2
$$

List some pairs that satisfy (1) and see what $x - y$ does for each:

| $x$ | $y$ | $x + y$ (always 10) | $x - y$ |
| --- | --- | --- | --- |
| 10 | 0 | 10 | 10 |
| 8 | 2 | 10 | 6 |
| 7 | 3 | 10 | 4 |
| **6** | **4** | 10 | **2** |
| 5 | 5 | 10 | 0 |

Only $(6, 4)$ gives $x - y = 2$. It lies on the line of (1) because $6 + 4 = 10$, and on the line of (2) because $6 - 4 = 2$. So a simultaneous solution is a point that lies on both lines at once, which means a point where the lines meet.

Two different straight lines can share at most one point. That leaves only three pictures:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 265" width="100%" role="img" aria-label="(svg_diagram) Three ways two lines can meet" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Three ways two lines can meet: cross once, run parallel, or coincide</title>  
<g fill="currentColor" stroke="currentColor">  
<g transform="translate(0,0)">  
<line x1="10" y1="115" x2="210" y2="115" stroke-width="1" opacity="0.5" />  
<line x1="110" y1="10" x2="110" y2="220" stroke-width="1" opacity="0.5" />  
<text x="214" y="119" stroke="none">x</text>  
<text x="114" y="16" stroke="none">y</text>  
<line x1="30" y1="190" x2="190" y2="40" stroke="`#2b6cb0`" stroke-width="3" />  
<line x1="30" y1="40" x2="190" y2="150" stroke="`#c53030`" stroke-width="3" />  
<circle cx="122" cy="104" r="5" stroke="none" />  
<text x="192" y="36" fill="`#2b6cb0`" stroke="none">(1)</text>  
<text x="192" y="164" fill="`#c53030`" stroke="none">(2)</text>  
<text x="110" y="250" text-anchor="middle" stroke="none">Cross: exactly 1 solution</text>  
</g>  
<g transform="translate(240,0)">  
<line x1="10" y1="115" x2="210" y2="115" stroke-width="1" opacity="0.5" />  
<line x1="110" y1="10" x2="110" y2="220" stroke-width="1" opacity="0.5" />  
<text x="214" y="119" stroke="none">x</text>  
<text x="114" y="16" stroke="none">y</text>  
<line x1="30" y1="190" x2="190" y2="90" stroke="`#2b6cb0`" stroke-width="3" />  
<line x1="30" y1="130" x2="190" y2="30" stroke="`#c53030`" stroke-width="3" />  
<text x="192" y="94" fill="`#2b6cb0`" stroke="none">(1)</text>  
<text x="192" y="30" fill="`#c53030`" stroke="none">(2)</text>  
<text x="110" y="250" text-anchor="middle" stroke="none">Parallel: 0 solutions</text>  
</g>  
<g transform="translate(480,0)">  
<line x1="10" y1="115" x2="210" y2="115" stroke-width="1" opacity="0.5" />  
<line x1="110" y1="10" x2="110" y2="220" stroke-width="1" opacity="0.5" />  
<text x="214" y="119" stroke="none">x</text>  
<text x="114" y="16" stroke="none">y</text>  
<line x1="30" y1="190" x2="190" y2="90" stroke="`#2b6cb0`" stroke-width="7" opacity="0.45" />  
<line x1="30" y1="190" x2="190" y2="90" stroke="`#c53030`" stroke-width="2" stroke-dasharray="6 5" />  
<text x="150" y="70" stroke="none">(1) and (2)</text>  
<text x="110" y="250" text-anchor="middle" stroke="none">Same line: infinitely many</text>  
</g>  
</g>  
</svg>

**Parallel** means "running in the same direction, never meeting." The third picture happens when both equations describe the same line, so every point on it is shared.

#### Why each method is allowed

- **Substitution** works because if $y$ and $2x - 1$ are the same number, swapping one for the other cannot change whether an equation is true.
- **Elimination** works because of the balance idea. If $A = B$ and $C = D$, then adding equal amounts to equal amounts gives $A + C = B + D$. You may add the left sides together and the right sides together and the result is still true.

#### Worked Example 1: Elimination

System: $(1)\; x + y = 10$, $(2)\; x - y = 2$.

**Step 0, sketch and predict.**

- Line (1) passes through $(10, 0)$ and $(0, 10)$, so $y$ falls as $x$ grows.
- Line (2) passes through $(2, 0)$ and $(0, -2)$, so $y$ rises as $x$ grows.
- They run in different directions, so they cross exactly once. **Prediction: one solution.**

**Step 1, add the equations.** Add left to left and right to right:

$$
(x + y) + (x - y) = 10 + 2
$$

*Why:* equal amounts added to equal amounts stay equal.

**Step 2, simplify with like terms.** The $y$ and $-y$ cancel, which is the elimination. That leaves $2x = 12$.

**Step 3, solve the one-unknown equation.** Divide both sides by 2 to get $x = 6$.

**Step 4, back-substitute.** This means putting the found value into an original equation. In (1), $6 + y = 10$, so $y = 4$.

**Step 5, check in both equations.** $6 + 4 = 10$ ✓ and $6 - 4 = 2$ ✓.

The solution is $(6, 4)$, the same pair the table found.

#### Worked Example 2: Substitution

System: $(1)\; y = 2x - 1$, $(2)\; 3x + y = 14$.

**Step 0, sketch and predict.**

- Line (1) passes through $(0,-1)$ and $(1,1)$, so it rises.
- Line (2) passes through $(0,14)$ and $(2,8)$, so it falls.
- Different directions mean one crossing. **Prediction: one solution.**

**Step 1, swap.** Equation (1) already says what $y$ equals, so replace $y$ in (2) with $2x - 1$. Put it in brackets so the whole expression travels together:

$$
3x + (2x - 1) = 14
$$

*Why:* $y$ and $2x - 1$ are the same number, so the swap keeps (2) true.

**Step 2, simplify.** Like terms give $5x - 1 = 14$.

**Step 3, solve.** Add 1 to both sides to get $5x = 15$, then divide by 5 to get $x = 3$.

**Step 4, back-substitute.** Use (1): $y = 2(3) - 1 = 5$.

**Step 5, check in both.** (1): $5 = 6 - 1$ ✓. (2): $9 + 5 = 14$ ✓.

The solution is $(3, 5)$.

#### Choosing a method

```mermaid
flowchart TD
    A["Two equations in x and y"] --> B["Sketch: find two points on each line"]
    B --> C{"Predict: cross, parallel, or same line?"}
    C --> D{"Is one unknown already alone on one side?"}
    D -->|yes| E["Substitution: swap it into the OTHER equation"]
    D -->|no| F["Elimination: scale so one unknown has opposite amounts, then add"]
    E --> G{"What is left?"}
    F --> G
    G -->|"x equals a number"| H["Back-substitute for y, then check BOTH equations"]
    G -->|"0 equals 0"| I["Same line: infinitely many solutions"]
    G -->|"0 equals a nonzero number"| J["Parallel: no solution"]
```

### Faded Example

> [!question] Faded Example: Elimination with scaling  
> System: $(1)\; 3x + 2y = 16$, $(2)\; x - y = 2$. Fill every blank $\square$ before opening the answer.
>
> 1. **Sketch.** Line (2) passes through $(2, 0)$ and $(4, \square)$. Line (1) passes through $(0, 8)$ and $(4, \square)$. Prediction: $\square$ solution(s).
> 2. **Match.** Adding (1) and (2) as they stand gives $4x + y = 18$, which still has both unknowns. Multiply **every term** of (2) by 2: $2x - 2y = \square$.
> 3. **Add** this new equation to (1): $(3x + 2y) + (2x - 2y) = 16 + \square$, so $\square x = \square$.
> 4. **Solve:** $x = \square$.
> 5. **Back-substitute** into (2): $\square - y = 2$, so $y = \square$.
> 6. **Check** the pair in both original equations.
>
> > [!check]- Answer & Why
> >
> > 1. $(4, 2)$ on line (2) since $4 - 2 = 2$. $(4, 2)$ on line (1) since $12 + 4 = 16$. **One solution.** Both lines pass through $(4,2)$, so that is already the meeting point.
> > 2. $2x - 2y = 4$. Every term gets multiplied, including the right side. This keeps the balance and uses the distributive property.
> > 3. $16 + 4 = 20$, so $5x = 20$. The $2y$ and $-2y$ cancel, which is why you scaled by 2.
> > 4. $x = 4$.
> > 5. $4 - y = 2$, so $y = 2$.
> > 6. $3(4) + 2(2) = 16$ ✓ and $4 - 2 = 2$ ✓.
> >
> > The solution is $(4, 2)$, matching the sketch.

### Boundary Conditions & Failure Modes

#### When elimination or substitution ends in a surprise

Sometimes **all** the unknowns vanish. What is left tells you which picture you are in:

| Picture | Where the algebra ends | Count |
| --- | --- | --- |
| Lines cross | $x = $ a number | exactly 1 |
| Parallel | $0 = $ a nonzero number (false) | 0 |
| Same line | $0 = 0$ (always true) | infinitely many |

**Same line.** For $x + y = 10$ and $2x + 2y = 20$, multiply (1) by $-2$ to get $-2x - 2y = -20$, then add (2):

$$
0 = 0
$$

The second equation is the first with every term doubled, so it adds no new information. Every pair $(x, 10 - x)$ works. For example $(3, 7)$ gives $6 + 14 = 20$ ✓.

**Parallel.** For $x + y = 10$ and $2x + 2y = 24$, the same steps give $0 = 4$. That is false, so no pair works. The second equation is really $x + y = 12$ in disguise.

Read $0 = 0$ and $0 = 4$ as *answers*, not as arithmetic mistakes.

#### Common failures

| Mistake | What goes wrong | Fix |
| --- | --- | --- |
| Stopping after finding $x$ | The answer is an ordered **pair** | Back-substitute to get $y$ |
| Scaling only one term, or only the left side | Breaks the balance | Multiply every term on both sides |
| Subtracting equations but flipping only the first sign of the second | $(3x + 2y) - (x - y)$ is $3x + 2y - x + y$ | Distribute the minus over every term |
| Checking in only one equation | $(2, 8)$ satisfies $x + y = 10$ but $2 - 8 = -6 \neq 2$ | Check in **both** originals |
| Substituting $y = 2x - 1$ back into itself | You get $2x - 1 = 2x - 1$, true for everything, so no information | Swap into the *other* equation |
| Assuming "two equations, two unknowns" means one answer | Misses the parallel and same-line cases | Sketch first, and watch for $0 = \ldots$ |

**Limit of this unit.** If an unknown is raised to a power like $x^2$, or two unknowns are multiplied together, the picture is a curve. Then "at most one shared point" no longer holds, and these steps need extending.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Solve $(1)\; 3x + y = 5$, $(2)\; x + 2y = 0$.
>
> First find two points on each line and predict how many solutions there are. Then compute with either method, and check in both equations.
>
> > [!check]- Answer & Why  
> > **Predict.**
> >
> > - Line (1) passes through $(0, 5)$ and $(1, 2)$, so it falls steeply.
> > - Line (2) passes through $(0, 0)$ and $(2, -1)$, so it falls gently.
> > - Different directions mean they cross once.
> >
> > **Substitution.**
> >
> > - From (1), $y = 5 - 3x$.
> > - Put that into (2): $x + 2(5 - 3x) = 0$, so $x + 10 - 6x = 0$, so $-5x = -10$ and $x = 2$.
> > - Then $y = 5 - 6 = -1$.
> >
> > **Elimination.**
> >
> > - Multiply (1) by 2 to get $6x + 2y = 10$.
> > - Subtract (2) from it, distributing the minus over every term: $5x = 10$, so $x = 2$. This agrees with substitution.
> >
> > **Check.** (1): $6 + (-1) = 5$ ✓. (2): $2 + 2(-1) = 0$ ✓.
> >
> > The solution is $(2, -1)$.

> [!question] Transfer: receipts that may disagree  
> A shop's receipts say that 2 teas and 1 cake cost 150 pesos, and that 4 teas and 2 cakes cost 320 pesos. Let $t$ be the price of a tea and $k$ the price of a cake.
>
> (a) Predict, then test, whether any prices $(t, k)$ fit both receipts.  
> (b) What changes if the second receipt says 300 pesos instead?
>
> > [!check]- Answer & Why  
> > **(a)** The equations are $2t + k = 150$ and $4t + 2k = 320$.
> >
> > - Doubling the first gives $4t + 2k = 300$.
> > - Subtracting this from the second gives $0 = 20$, which is false.
> > - **No prices fit.** The lines are parallel, and the receipts contradict each other (one is probably misrecorded).
> >
> > **(b)** The second equation becomes the first doubled, so elimination gives $0 = 0$.
> >
> > - The lines coincide, so there are infinitely many consistent prices. Any tea price $t$ with $k = 150 - 2t$ works, for example $t = 40, k = 70$ or $t = 50, k = 50$.
> > - The receipts agree but do not pin the prices down. You would need a differently shaped third receipt, such as 1 tea and 3 cakes.

### Retention Anchors

**Decision triggers**

- Two equations, two unknowns: sketch first by finding two points on each line, then predict one, zero, or infinitely many.
- An unknown is already alone on one side: **substitute** it into the *other* equation.
- Otherwise: scale whole equations until one unknown has opposite amounts, then **add**.
- When the unknowns vanish: $0 = 0$ means same line, and $0 = $ a nonzero number means parallel.

**Invariants**

- A simultaneous solution lies on **both** lines, so every step must keep both equations balanced.
- Two different lines meet in 0 or 1 points, or are the same line. The count is never exactly two.
- A solution is an ordered pair, and it is only confirmed after checking **both** original equations.

**Error traps**

- Stopping at $x$.
- Scaling only part of an equation.
- Dropping a minus sign when subtracting.
- Substituting into the equation the expression came from.
- Treating $0 = 4$ as a mistake instead of "no solution".

**Spiral link.** Everything here rests on one idea from *Points, Axes, and Lines*: an equation's line is the set of all pairs that satisfy it. Solving two equations together is just asking where two such sets overlap.

The next unit moves from lines and equations to measuring shapes.

## Area, Square Roots, and Pythagoras

## Area, Square Roots, and Pythagoras

### Advance Organizer

**Where you are:** Chapter 0, Unit 6 of 53. Linear algebra often needs to answer "How long is this?" and "How far apart are these?" This unit builds the tool for both.

**The problem:** On a grid, distance straight across or straight up is easy to count. A slanted distance is not.

**What you need first:**

- **Powers and distribution:** $a^2$ means $a \times a$, and distribution gives $(a+b)^2 = a^2 + 2ab + b^2$.
- **Points and axes:** an ordered pair such as $(4, 6)$ means 4 along the horizontal axis and 6 along the vertical axis.

**The path:** area → square root → Pythagorean theorem → distance. Each step uses the one before it.

> [!question] Entry Prediction  
> You walk 3 blocks east, then 4 blocks north. A straight path across a field joins your start to your finish. Is that path **7 blocks, more than 7, or less than 7**? Choose, and give a reason.

> [!check]- Answer & Why  
> It is **less than 7**. The walk of $3 + 4 = 7$ blocks takes a detour through a corner, while the straight path goes directly. Its exact length is 5 blocks, and the area picture below shows why.

### Concrete-to-Abstract Model

#### Step 1: Area is counting squares

**Area** is the number of unit squares (squares 1 long and 1 wide) needed to cover a flat shape, with no gaps or overlaps.

A floor 4 wide and 3 tall holds 3 rows of 4 tiles:

| Row | Tiles | Running total |
| --- | --- | --- |
| 1 | ■ ■ ■ ■ | 4 |
| 2 | ■ ■ ■ ■ | 8 |
| 3 | ■ ■ ■ ■ | 12 |

So **area of a rectangle = width × height**. A square is a rectangle with equal sides, so a square with side $s$ has area $s^2$. This is why the power of 2 is read "squared."

#### Step 2: A triangle is half of a rectangle

A **right triangle** is a triangle with one square corner, like the corner of a sheet of paper.

Cut the 4 by 3 rectangle from one corner to the opposite corner. You get two identical right triangles, so each has area $12 \div 2 = 6$.

For other triangles, pick one side as the **base**. The **height** is the straight distance from the opposite corner to the base, meeting it at a square corner. When that height line lands on the base, it splits the triangle into two right triangles. Each is half of its own small rectangle, so together:

$$
\text{area of a triangle} = \frac{\text{base} \times \text{height}}{2}
$$

The same formula also holds when the top corner leans out past the end of the base.

> [!question] Checkpoint 1  
> Find the area of a triangle with base 10 and height 4. Why is there a division by 2?

> [!check]- Answer & Why  
> $\frac{10 \times 4}{2} = 20$. The product $10 \times 4$ counts a whole rectangle, and the triangle fills half of it.

#### Step 3: Square root takes you from area back to side

A square has side 5, so its area is $25$. Now reverse the question: a square has area 25, so how long is its side? The answer is 5.

The **square root** of a number $A$, written $\sqrt{A}$, is the number that is zero or positive and gives $A$ when squared. So $\sqrt{25} = 5$.

- $(-5)^2$ is also 25, but $\sqrt{25}$ means only $5$. A side length cannot be negative.
- Not every square root is a whole number. Since $4^2 = 16$ and $5^2 = 25$, $\sqrt{20}$ is between 4 and 5. Writing $\sqrt{20}$ is an exact answer.

> [!question] Checkpoint 2  
> What is $\sqrt{49}$? Between which two neighboring whole numbers is $\sqrt{30}$?

> [!check]- Answer & Why  
> $\sqrt{49} = 7$ because $7^2 = 49$. $\sqrt{30}$ is between 5 and 6 because $5^2 = 25$ is below 30 and $6^2 = 36$ is above it.

#### Step 4: The area picture

In a right triangle, the two sides that form the square corner are the **legs**. The side across from that corner is the **hypotenuse**, which is the longest side.

Take four copies of a right triangle with legs 3 and 4. Place them inside a $7 \times 7$ square in two different ways.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" width="100%" role="img" font-family="sans-serif" font-size="15">  
<title>Two arrangements of four triangles in equal squares (svg_diagram)</title>  
<text x="146" y="16" text-anchor="middle" fill="currentColor">Arrangement 1</text>  
<text x="454" y="16" text-anchor="middle" fill="currentColor">Arrangement 2</text>  
<g stroke="currentColor" stroke-width="1.5">  
<polygon points="128,40 272,148 164,292 20,184" fill="`#e8a33d`" fill-opacity="0.45" />  
<g fill="`#4a90d9`" fill-opacity="0.35">  
<polygon points="20,40 128,40 20,184" />  
<polygon points="128,40 272,40 272,148" />  
<polygon points="272,148 272,292 164,292" />  
<polygon points="164,292 20,292 20,184" />  
<polygon points="436,40 580,40 580,148" />  
<polygon points="436,40 436,148 580,148" />  
<polygon points="328,148 436,148 436,292" />  
<polygon points="328,148 328,292 436,292" />  
</g>  
<g fill="`#e8a33d`" fill-opacity="0.45">  
<rect x="328" y="40" width="108" height="108" />  
<rect x="436" y="148" width="144" height="144" />  
</g>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="74" y="34">3</text>  
<text x="200" y="34">4</text>  
<text x="10" y="117">4</text>  
<text x="10" y="243">3</text>  
<text x="146" y="171">c² = 25</text>  
<text x="382" y="34">3</text>  
<text x="508" y="34">4</text>  
<text x="382" y="99">a² = 9</text>  
<text x="508" y="225">b² = 16</text>  
<text x="146" y="316">7 by 7</text>  
<text x="454" y="316">7 by 7</text>  
</g>  
</svg>

Here $a = 3$ and $b = 4$ are the legs, and $c$ is the hypotenuse.

**Why the middle shape in Arrangement 1 is a square:**

1. All four of its sides are hypotenuses, so they have equal length.
2. A right triangle has two sharp corners. Two copies fit together into a rectangle, which shows that one of each sharp corner together fills one square corner.
3. A straight edge has room for two square corners. At each point on the big square's edge, the two sharp corners use up one, leaving exactly one square corner for the middle shape.

**Why the orange areas match:**

|  | Arrangement 1 | Arrangement 2 |
| --- | --- | --- |
| Big square | 49 | 49 |
| Four triangles, 6 each | 24 | 24 |
| Orange area left over | $49 - 24 = 25$ | $49 - 24 = 25$ |
| What the orange is | one square, $c^2$ | two squares, $9 + 16$ |

So $c^2 = 9 + 16 = 25$, and $c = \sqrt{25} = 5$.

#### From numbers to the rule

Now let $a$ and $b$ stand for the legs of any right triangle. The big square has side $a + b$. Arrangement 1 says its area is the middle square plus four triangles:

$$
(a+b)^2 = c^2 + 4 \cdot \frac{ab}{2} = c^2 + 2ab
$$

Distribution, from your earlier unit, expands the left side:

$$
a^2 + 2ab + b^2 = c^2 + 2ab
$$

Subtract $2ab$ from both sides to keep the equation balanced:

$$
\boxed{a^2 + b^2 = c^2}
$$

This is the **Pythagorean theorem** (a *theorem* is a statement shown true by reasoning). In a right triangle, the squares on the two legs have the same total area as the square on the hypotenuse.

#### Step 5: Distance between two points

How far is it from $(1, 2)$ to $(4, 6)$? Draw a horizontal leg and a vertical leg. The slanted segment becomes a hypotenuse.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 320" width="320" style="max-width:100%;height:auto" role="img" font-family="sans-serif" font-size="14">  
<title>Distance as the hypotenuse of a right triangle on a grid (svg_diagram)</title>  
<path d="M80 20V300 M120 20V300 M160 20V300 M200 20V300 M240 20V300 M280 20V300 M40 260H280 M40 220H280 M40 180H280 M40 140H280 M40 100H280 M40 60H280 M40 20H280" stroke="currentColor" stroke-opacity="0.15" fill="none" />  
<path d="M40 20V300H280" stroke="currentColor" stroke-width="1.5" fill="none" />  
<path d="M80 220H200V60" stroke="`#4a90d9`" stroke-width="3" fill="none" />  
<path d="M80 220L200 60" stroke="`#e8a33d`" stroke-width="3" fill="none" />  
<path d="M188 220V208H200" stroke="currentColor" fill="none" />  
<g fill="currentColor">  
<circle cx="80" cy="220" r="4" />  
<circle cx="200" cy="60" r="4" />  
<text x="76" y="239" text-anchor="end">(1, 2)</text>  
<text x="208" y="55">(4, 6)</text>  
<text x="208" y="237">(4, 2)</text>  
<text x="140" y="238" text-anchor="middle">3</text>  
<text x="210" y="145">4</text>  
<text x="125" y="132">5</text>  
<text x="284" y="304">x</text>  
<text x="30" y="18">y</text>  
</g>  
</svg>

The horizontal leg is $4 - 1 = 3$. The vertical leg is $6 - 2 = 4$. The distance is $\sqrt{3^2 + 4^2} = 5$.

For points $(p, q)$ and $(r, s)$, with the same unit length on both axes:

$$
\text{distance} = \sqrt{(r-p)^2 + (s-q)^2}
$$

A difference may come out negative. A leg's length is its absolute value, and squaring gives the same result either way: $(-3)^2 = 3^2 = 9$.

```mermaid
flowchart LR
    A["Two points"] --> B["Subtract matching coordinates:<br/>two leg lengths"]
    B --> C["Square each leg:<br/>two areas"]
    C --> D["Add:<br/>area on the hypotenuse"]
    D --> E["Square root:<br/>area back to length"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: distance with negative coordinates

Find the distance from $(-2, 3)$ to $(4, -5)$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Horizontal difference | $4 - (-2) = 6$ | Gives the horizontal leg |
| 2. Vertical difference | $-5 - 3 = -8$ | Gives the vertical leg, of length 8 |
| 3. Square each | $6^2 = 36$, $(-8)^2 = 64$ | The theorem adds areas, not lengths |
| 4. Add | $36 + 64 = 100$ | This is the area of the square on the hypotenuse |
| 5. Square root | $\sqrt{100} = 10$ | Turns the area back into a side length |

**Sense check:** 10 is longer than either leg (6 and 8) and shorter than the detour $6 + 8 = 14$.

#### Worked example 2: finding a missing leg

A right triangle has hypotenuse 13 and one leg 5. Find the other leg, $b$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Write the theorem | $5^2 + b^2 = 13^2$ | 13 goes alone because it is the hypotenuse |
| 2. Evaluate powers | $25 + b^2 = 169$ | Order of operations |
| 3. Subtract 25 from both sides | $b^2 = 144$ | Isolates $b^2$ |
| 4. Square root | $b = 12$ | A length is not negative |

#### Faded example: your turn

> [!question] Complete the steps  
> Find the distance from $(2, -1)$ to $(-3, 11)$.
>
> 1. Horizontal difference: $-3 - 2 = -5$
> 2. Vertical difference: ______
> 3. Squares: ______ and ______
> 4. Sum: ______
> 5. Distance: ______

> [!check]- Answer & Why  
> 2. $11 - (-1) = 12$. Subtracting a negative adds.  
> 3. $(-5)^2 = 25$ and $12^2 = 144$. Squaring removes the sign.  
> 4. $25 + 144 = 169$. This is the area on the hypotenuse.  
> 5. $\sqrt{169} = 13$. This converts the area to a length.

#### Misconception repair: "$\sqrt{a^2 + b^2} = a + b$"

This is **false** whenever $a$ and $b$ are both positive. Test it with 3 and 4:

| Expression | Order of work | Result |
| --- | --- | --- |
| $\sqrt{3^2 + 4^2}$ | square, **add**, then root | $\sqrt{25} = 5$ |
| $\sqrt{3^2} + \sqrt{4^2}$ | square, root, then add | $3 + 4 = 7$ |

The square root sign groups everything under it, so you add *before* taking the root.

**The area reason:** a square with side $a + b$ has area $a^2 + b^2 + 2ab$. The $2ab$ is two $a \times b$ rectangles that the false rule adds in without saying so. In the picture, that is the area of the four triangles.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> Without calculating a specific example, use the area picture to explain why the hypotenuse $c$ is shorter than $a + b$.

> [!check]- Answer & Why  
> A square of side $a + b$ holds the square of side $c$ **plus** four triangles. The triangles take up positive area, so $c^2$ is less than $(a+b)^2$. For positive lengths, a smaller square has a shorter side, so $c < a + b$.

> [!question] B. Apply it to a new case  
> A robot is at $(1, 1)$. Charger A is at $(7, 9)$ and charger B is at $(-11, 1)$.
>
> 1. Which charger is closer in a straight line?
> 2. Which is closer if the robot can move only horizontally and vertically?
> 3. Explain why the answers agree or differ.

> [!check]- Answer & Why
>
> 1. **A.** Its distance is $\sqrt{6^2 + 8^2} = 10$. B's distance is $\sqrt{(-12)^2 + 0^2} = 12$.
> 2. **B.** The route to A is $6 + 8 = 14$, while the route to B is $12 + 0 = 12$.
> 3. The route to A has two nonzero legs, so moving along them is longer than cutting straight across. B is directly to the side, so its straight path is already horizontal and nothing is saved.

**Ready to move on** means you can answer A in your own words and get all three parts of B. If A is difficult, revisit Step 4. If the arithmetic in B is difficult, revisit Worked example 1.

### Retention Anchors

**Core primitives**

| Idea | Rule | Meaning |
| --- | --- | --- |
| Rectangle area | width × height | count of unit squares |
| Triangle area | base × height ÷ 2 | half of a rectangle |
| Square root | $\sqrt{A}$ | side of a square with area $A$ |
| Pythagorean theorem | $a^2 + b^2 = c^2$ | leg squares fill the hypotenuse square |
| Distance | $\sqrt{(r-p)^2 + (s-q)^2}$ | the theorem applied to grid legs |

**Causal chain:** equal big squares → remove equal triangles → equal leftover areas → $a^2 + b^2 = c^2$ → distance between points.

**Boundary conditions**

- $a^2 + b^2 = c^2$ is used here for **right** triangles, with $c$ as the hypotenuse.
- $\sqrt{A}$ is zero or positive. For a signed number $a$, $\sqrt{a^2} = |a|$.
- The distance formula assumes both axes use the same unit length.
- If one leg is zero, the distance is simply the length of the other leg.

## Angles, Cosine, and Sine

## Angles, Cosine, and Sine

### Advance Organizer

**Where this fits.** In the last unit you used the Pythagorean theorem to find the distance between two points. In this unit you will use that distance idea on one special circle to turn "how far have I turned?" into two ordinary signed numbers. Later chapters need this whenever something is described by a direction and a length.

**The problem it solves.** On a graph, a point is located by two numbers, an ordered pair. Often the natural description is instead "go this far, turned by this much." We need a reliable bridge between the two descriptions.

**New terms, in plain words:**

- **Angle:** the amount of turning between two straight lines that meet at a point. We measure it in **degrees**, written $^\circ$. One full turn is $360^\circ$, a half turn is $180^\circ$, and a quarter turn is $90^\circ$.
- **Unit circle:** the circle of radius 1 centered at the origin. The **radius** is the distance from the center to any point on the circle.
- **$\theta$ (theta):** a Greek letter we use as a name for an angle, just as $x$ is a placeholder for a number.

> [!question] Entry Prediction  
> A point starts at $(1, 0)$ on the unit circle and slides **counterclockwise** (the direction opposite to clock hands, so it first moves upward). Without calculating, predict its coordinates after a quarter turn ($90^\circ$) and after a half turn ($180^\circ$).
>
> > [!check]- Answer & Why  
> > After $90^\circ$ the point is at the very top, $(0, 1)$. After $180^\circ$ it is at the far left, $(-1, 0)$. The circle has radius 1, so the point is always exactly 1 unit from the origin. A quarter turn puts it straight up, 1 unit above the origin. A half turn puts it straight left, 1 unit to the left, so its across number is **negative**. Keep that negative number in mind, because it is the key to this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Picture a clock hand exactly 1 unit long, pinned at the origin. At the start it points right, along the positive across axis (the horizontal axis). Now turn it counterclockwise by some angle $\theta$. The tip of the hand lands somewhere on the unit circle.

Every tip position is an ordered pair, so it has an **across** number and an **up** number. We give those two numbers names:

- $\cos\theta$ ("cosine of theta") is the **across** coordinate of the tip.
- $\sin\theta$ ("sine of theta") is the **up** coordinate of the tip.

So the tip is at $(\cos\theta,\ \sin\theta)$. That is the whole definition. Nothing else is hidden inside the words "cosine" and "sine."

#### Step 2: Representational picture

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 320" role="img" aria-labelledby="t1" style="max-width:360px;width:100%;height:auto;font-family:sans-serif">  
 <title id="t1">(svg_diagram) Unit circle with the tip at 30 degrees, showing cos as the across coordinate, sin as the up coordinate, and the sign of each in the four quadrants</title>  
 <line x1="20" y1="160" x2="300" y2="160" stroke="currentColor" stroke-width="1.5" />  
 <line x1="160" y1="300" x2="160" y2="20" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="160" cy="160" r="100" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="160" y1="160" x2="246.6" y2="110" stroke="currentColor" stroke-width="2" />  
 <line x1="160" y1="160" x2="246.6" y2="160" stroke="currentColor" stroke-width="3" stroke-dasharray="6 3" />  
 <line x1="246.6" y1="160" x2="246.6" y2="110" stroke="currentColor" stroke-width="3" stroke-dasharray="6 3" />  
 <circle cx="246.6" cy="110" r="4" fill="currentColor" />  
 <path d="M200 160 A40 40 0 0 0 194.6 140" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="206" y="153" font-size="13" fill="currentColor">θ</text>  
 <text x="252" y="104" font-size="13" fill="currentColor">tip = (cos θ, sin θ)</text>  
 <text x="188" y="177" font-size="12" fill="currentColor">cos θ (across)</text>  
 <text x="252" y="140" font-size="12" fill="currentColor">sin θ</text>  
 <text x="252" y="153" font-size="12" fill="currentColor">(up)</text>  
 <text x="196" y="60" font-size="13" fill="currentColor">(+, +)</text>  
 <text x="62" y="60" font-size="13" fill="currentColor">(−, +)</text>  
 <text x="62" y="265" font-size="13" fill="currentColor">(−, −)</text>  
 <text x="196" y="265" font-size="13" fill="currentColor">(+, −)</text>  
 <text x="262" y="176" font-size="11" fill="currentColor">1</text>  
 <text x="166" y="50" font-size="11" fill="currentColor">1</text>  
</svg>

Read the picture like this. The dashed across segment and the dashed up segment are the two numbers that locate the tip. The pair in each corner shows the signs (across, up) that a tip has when it lands in that quarter of the graph.

#### Step 3: Abstract rule

> **Rule.** For any angle $\theta$ measured counterclockwise from the positive across axis, the point on the unit circle at that angle is $(\cos\theta,\ \sin\theta)$.
>
> - $\cos\theta$ is positive when the tip is right of the up axis and negative when it is left.
> - $\sin\theta$ is positive when the tip is above the across axis and negative when it is below.

---

### First-Principles Mechanism & Misconceptions

#### Why the numbers are tied together

The tip is always exactly 1 unit from the origin. By the distance rule from the Pythagorean theorem, the distance from the origin to $(x, y)$ is $\sqrt{x^2 + y^2}$. Setting that equal to 1 and squaring both sides gives, for the tip,

$$
(\cos\theta)^2 + (\sin\theta)^2 = 1.
$$

This is the Pythagorean theorem applied to the right triangle formed by the two dashed segments and the hand. The hand is the longest side and has length 1. This fact is the engine of the unit: if you know one of the two numbers, the other is forced up to a sign.

#### Where the key values come from

**$0^\circ$, $90^\circ$, $180^\circ$, $270^\circ$, $360^\circ$.** These are the tip on an axis, so they are read directly off the picture. For example, $270^\circ$ is straight down, $(0, -1)$. A full turn of $360^\circ$ returns to $(1, 0)$.

**$45^\circ$.** The hand sits exactly halfway between the across and up axes, so across equals up. Call that shared number $a$. Then $a^2 + a^2 = 1$, so $2a^2 = 1$ and $a^2 = \tfrac12$. Taking the positive square root, $a = \tfrac{1}{\sqrt2} = \tfrac{\sqrt2}{2} \approx 0.707$.

**$30^\circ$ and $60^\circ$.** Draw the tip at $30^\circ$ and its mirror image across the across axis, at $-30^\circ$. The two hands make a $60^\circ$ angle at the origin and both have length 1. In a triangle the three angles add to $180^\circ$, and two equal sides force two equal angles, so the other two angles are each $\tfrac{180^\circ - 60^\circ}{2} = 60^\circ$. All three angles are $60^\circ$, so all three sides are 1. The short side joining the two tips has length 1, and it is cut in half by the across axis. So the up number at $30^\circ$ is $\tfrac12$. Then $\cos^2 30^\circ = 1 - \tfrac14 = \tfrac34$, so $\cos 30^\circ = \tfrac{\sqrt3}{2} \approx 0.866$. At $60^\circ$ the roles swap, because the tip is as far from the up axis as $30^\circ$ is from the across axis.

| $\theta$ | $\cos\theta$ | $\sin\theta$ |
| --- | --- | --- |
| $0^\circ$ | $1$ | $0$ |
| $30^\circ$ | $\tfrac{\sqrt3}{2}$ | $\tfrac12$ |
| $45^\circ$ | $\tfrac{\sqrt2}{2}$ | $\tfrac{\sqrt2}{2}$ |
| $60^\circ$ | $\tfrac12$ | $\tfrac{\sqrt3}{2}$ |
| $90^\circ$ | $0$ | $1$ |
| $180^\circ$ | $-1$ | $0$ |
| $270^\circ$ | $0$ | $-1$ |
| $360^\circ$ | $1$ | $0$ |

#### Worked Example: the angle $150^\circ$

**Goal:** find $\cos 150^\circ$ and $\sin 150^\circ$.

1. **Locate the tip.** $150^\circ$ is between $90^\circ$ (straight up) and $180^\circ$ (straight left), so the tip is in the upper-left region. Across is negative, up is positive.
2. **Find a known partner.** $150^\circ$ is $30^\circ$ short of a half turn ($180^\circ - 150^\circ = 30^\circ$). Its tip is therefore the mirror image, across the up axis, of the $30^\circ$ tip.
3. **Apply the mirror.** Mirroring across the up axis flips the sign of the across number and leaves the up number alone. The $30^\circ$ tip is $\left(\tfrac{\sqrt3}{2}, \tfrac12\right)$.
4. **Result.** $\cos 150^\circ = -\tfrac{\sqrt3}{2}$ and $\sin 150^\circ = \tfrac12$.
5. **Check.** $\left(-\tfrac{\sqrt3}{2}\right)^2 + \left(\tfrac12\right)^2 = \tfrac34 + \tfrac14 = 1$. ✓

#### Faded Example 1: the angle $120^\circ$

> [!question] Your turn  
> $120^\circ$ is $60^\circ$ short of a half turn. Use the same mirror idea (across the up axis) with the $60^\circ$ tip $\left(\tfrac12, \tfrac{\sqrt3}{2}\right)$ to find $(\cos 120^\circ,\ \sin 120^\circ)$, and check it with the squares rule.
>
> > [!check]- Answer & Why  
> > The mirror flips only the across sign, so $(\cos 120^\circ, \sin 120^\circ) = \left(-\tfrac12, \tfrac{\sqrt3}{2}\right)$. Check: $\tfrac14 + \tfrac34 = 1$ ✓. The tip is in the upper-left region, so across negative and up positive is exactly what we expect.

#### Faded Example 2: the angle $330^\circ$

> [!question] Your turn  
> $330^\circ$ is $30^\circ$ short of a full turn. In which region is the tip, what are the signs, and what is $(\cos 330^\circ,\ \sin 330^\circ)$?
>
> > [!check]- Answer & Why  
> > Reaching $330^\circ$ means going nearly all the way around, so the tip is in the lower-right region: across positive, up negative. It is the mirror image, across the across axis, of the $30^\circ$ tip. That mirror flips only the up sign. So $(\cos 330^\circ, \sin 330^\circ) = \left(\tfrac{\sqrt3}{2}, -\tfrac12\right)$. Check: $\tfrac34 + \tfrac14 = 1$ ✓.

---

#### Misconception: "Cosine and sine are never negative"

**Predict.** Many learners guess that $\cos\theta$ and $\sin\theta$ can never be negative, because they have seen them as the lengths of triangle sides, and a length cannot be negative. Under that belief, what would $\cos 180^\circ$ be?

> [!question] Commit first  
> Under that belief, would the tip at $180^\circ$ still be at $(-1, 0)$? Decide, then reveal.
>
> > [!check]- Answer & Why  
> > The belief fails. The tip at $180^\circ$ is at $(-1, 0)$, 1 unit **left** of the origin, so its across coordinate, $\cos 180^\circ$, is $-1$. An across coordinate is negative whenever the point is left of the up axis, and that happens for many angles.

**Refute.** The coordinates of a point can be negative, as you learned with axes and ordered pairs. Since $\cos\theta$ and $\sin\theta$ are defined as coordinates, they inherit signs. The earlier "length" idea hides the sign.

**Repair.** The triangle you draw with the two dashed segments does have positive side lengths. Those lengths are $|\cos\theta|$ and $|\sin\theta|$ (absolute values). The sign is added back by asking which side of each axis the tip is on.

**Boundary conditions.**

- $\cos\theta$ and $\sin\theta$ always stay between $-1$ and $1$, because the tip never leaves a circle of radius 1.
- A single sign pair does not identify one angle. Many angles share the same region.

---

### Contrasting Cases

| Case | Point | On the unit circle? | Reads as $(\cos\theta, \sin\theta)$? | Why |
| --- | --- | --- | --- | --- |
| A: $45^\circ$ | $\left(\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}\right)$ | Yes: $\tfrac12 + \tfrac12 = 1$ | Yes | Equal across and up, both positive |
| B: $225^\circ$ | $\left(-\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}\right)$ | Yes: $\tfrac12 + \tfrac12 = 1$ | Yes | Same magnitudes as A, both signs flipped (tip is in the lower-left region) |
| C: $120^\circ$ | $\left(-\tfrac12, \tfrac{\sqrt3}{2}\right)$ | Yes: $\tfrac14 + \tfrac34 = 1$ | Yes | Across negative, up positive, upper-left region |
| **Non-example** | $(3, 4)$ | **No:** $\sqrt{9+16} = 5$, not 1 | **No** | Its distance from the origin is 5, so it lies on a bigger circle. It is **not** $(\cos\theta, \sin\theta)$ for any $\theta$. |

**What varies and what stays.** The angles and signs vary across A, B, and C. What stays fixed is that the squares add to 1. The non-example breaks that one rule, and nothing else is needed to rule it out.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, what do $\cos\theta$ and $\sin\theta$ each mean on the unit circle, and why must $(\cos\theta)^2 + (\sin\theta)^2 = 1$?
>
> > [!check]- Answer & Why  
> > $\cos\theta$ is the across coordinate and $\sin\theta$ is the up coordinate of the tip of a hand of length 1 turned by $\theta$ counterclockwise from the positive across axis. The squares add to 1 because the distance from the origin to the tip is $\sqrt{(\cos\theta)^2 + (\sin\theta)^2}$ by the Pythagorean theorem, and the tip is always 1 unit from the origin. Squaring both sides gives the result.

> [!question] 2. Discrimination  
> Which of these can be $(\cos\theta, \sin\theta)$ for some angle: $(0.6, 0.8)$, $(0.6, 0.6)$, $(-0.8, 0.6)$, $(1, 1)$? For each one that can, name the region the tip is in.
>
> > [!check]- Answer & Why  
> > Test whether the squares add to 1.
> >
> > - $(0.6, 0.8)$: $0.36 + 0.64 = 1$ ✓. Both positive, so the upper-right region.
> > - $(0.6, 0.6)$: $0.36 + 0.36 = 0.72 \ne 1$ ✗.
> > - $(-0.8, 0.6)$: $0.64 + 0.36 = 1$ ✓. Across negative, up positive, so the upper-left region.
> > - $(1, 1)$: $1 + 1 = 2 \ne 1$ ✗ (the distance from the origin is $\sqrt2$).

> [!question] 3. Novel transfer  
> An angle $\theta$ has $\cos\theta = -\tfrac12$ and its tip is above the across axis. Find $\sin\theta$ and give the angle $\theta$ from the key-values table.
>
> > [!check]- Answer & Why  
> > From the squares rule, $\sin^2\theta = 1 - \tfrac14 = \tfrac34$, so $\sin\theta = \pm\tfrac{\sqrt3}{2}$. "Above the across axis" means up is positive, so $\sin\theta = \tfrac{\sqrt3}{2}$. A tip at $\left(-\tfrac12, \tfrac{\sqrt3}{2}\right)$ is the $120^\circ$ point from the faded example. The sign information picks the single correct square root.

> [!question] 4. Spiral link (points, axes, distance)  
> Consider the point $(-0.6, 0.8)$. (a) Use the distance between two points, with the origin as the second point, to decide whether it lies on the unit circle. (b) If it does, between which two key angles on the table does its angle lie?
>
> > [!check]- Answer & Why  
> > (a) The distance to the origin is $\sqrt{(-0.6)^2 + 0.8^2} = \sqrt{0.36 + 0.64} = \sqrt1 = 1$, so it is on the unit circle. This is the Pythagorean distance from the last unit, restated as "$\cos^2 + \sin^2 = 1$." (b) The across number is negative and the up number is positive, so the tip is in the upper-left region, between $90^\circ$ and $180^\circ$.

---

### Retention Anchors

- **Primitives.** The angle $\theta$ is measured counterclockwise from the positive across axis, with $360^\circ$ for a full turn. The unit circle has radius 1. $(\cos\theta, \sin\theta)$ is the tip of a length-1 hand turned by $\theta$.
- **Causal edges.**
  - Tip on a circle of radius 1 → distance from the origin is 1 → $(\cos\theta)^2 + (\sin\theta)^2 = 1$.
  - Region of the tip → signs of across and up → signs of $\cos\theta$ and $\sin\theta$.
  - Mirror of a known tip across an axis → flip one sign only.
- **Key values to hold.** $\left(\tfrac{\sqrt3}{2}, \tfrac12\right)$ at $30^\circ$, $\left(\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}\right)$ at $45^\circ$, $\left(\tfrac12, \tfrac{\sqrt3}{2}\right)$ at $60^\circ$, and the four axis points.
- **Refuted misconception.** "Cosine and sine are never negative" is false. Triangle side *lengths* are positive, but $\cos\theta$ and $\sin\theta$ are signed coordinates, and the triangle's sides have lengths $|\cos\theta|$ and $|\sin\theta|$.

## Quadratic Equations

## Quadratic Equations

### Advance Organizer

**Goal:** Solve equations such as $x^2 - 5x + 6 = 0$, where the unknown is multiplied by itself. You will find every real root and verify each one.

**Terms used in this unit:**

- A **quadratic equation** is one where the highest power of the unknown is $x^2$. Its standard form is $ax^2 + bx + c = 0$. Here $a$, $b$, $c$ are fixed numbers called **coefficients** (the number multiplying each piece), and $a \neq 0$. If $a$ were $0$, the $x^2$ piece would vanish and you would have a linear equation.
- A **root** is a value of $x$ that makes the equation true. It is another word for a solution.
- A number is **real** if it sits on the ordinary number line. Negatives, fractions, zero, and square roots of positive numbers are all real.

**Prerequisite refreshers:**

- *Solving one linear equation (ch00.it03):* you isolate $x$ by applying inverse operations to both sides, and you confirm by substituting back. Every quadratic here is reduced to linear equations of this kind or to a square root.
- *Area, square roots, and Pythagoras (ch00.it06):* $\sqrt{n}$ is the non-negative number whose square is $n$, so $\sqrt{25} = 5$. The same unit gave you rectangle area and $a^2 + b^2 = c^2$, both of which produce quadratic equations below.

**When this applies:** $x^2$ is the highest power and you want every $x$ that works.

> [!question] Entry Prediction  
> **Part A.** Solve $x(x-5) = 0$ by reasoning aloud. Which values of $x$ work?
>
> **Part B.** A student solves $(x-2)(x-3) = 6$ the same way: "One bracket must equal $6$, so $x - 2 = 6$, giving $x = 8$." Predict what happens when you substitute $x = 8$ into the original equation.
>
> > [!check]- Answer & Why  
> > **A.** $x = 0$ and $x = 5$. A product can be zero only when at least one factor is zero.
> >
> > **B.** Substituting gives $(8-2)(8-3) = 6 \cdot 5 = 30$, not $6$. The shortcut fails because many pairs multiply to $6$ ($1\cdot 6$, $2\cdot 3$, $(-1)(-6)$, and more), so knowing a product is $6$ tells you nothing about any single factor. Zero is the only target where this shortcut works.
> >
> > The fix is to get $0$ on one side first. $(x-2)(x-3) = 6$ becomes $x^2 - 5x + 6 = 6$, then $x^2 - 5x = 0$, which is $x(x-5) = 0$, the equation from Part A. The true roots are $0$ and $5$. Check $x = 0$: $(-2)(-3) = 6$ ✓. Check $x = 5$: $(3)(2) = 6$ ✓.

### Conceptual Why + Worked Example

#### Idea 1: The zero-product property

**Zero-product property:** when a product of numbers equals $0$, at least one of the numbers is $0$.

*Why it holds:* multiplying two nonzero numbers never gives zero. For example, $3 \times (-4) = -12$, and no signed-number combination of nonzero values lands on $0$. So if a product is $0$, a factor must be $0$.

This splits one hard equation into easy ones. $(x-2)(x-3) = 0$ means $x - 2 = 0$ or $x - 3 = 0$, and each is a linear equation from ch00.it03.

#### Idea 2: Factoring

**Factoring** means rewriting a sum of pieces as a product of brackets. It is the distributive property run backwards. First run it forward:

$$
(x+2)(x+3) = x\cdot x + 3x + 2x + 6 = x^2 + 5x + 6
$$

$$
(x-4)(x+1) = x\cdot x + x - 4x - 4 = x^2 - 3x - 4
$$

Compare the numbers in the brackets with the result:

| Brackets contain | Their sum | Their product | Result |
| --- | --- | --- | --- |
| $+2$ and $+3$ | $5$ | $6$ | $x^2 + \mathbf{5}x + \mathbf{6}$ |
| $-4$ and $+1$ | $-3$ | $-4$ | $x^2 \,\mathbf{-3}x\, \mathbf{-4}$ |

The pattern holds when the $x^2$ has no number in front of it. The middle coefficient is the **sum** of the two bracket numbers, and the last number is their **product**. To factor, you run the search backwards: find two numbers with the right product and sum.

#### Worked Example 1: $x^2 - 5x + 6 = 0$

1. **Zero on one side?** Yes. The zero-product property needs this, as the entry prediction showed.
2. **Find the pair.** We need product $6$ and sum $-5$.

| Pair | Product | Sum |
| --- | --- | --- |
| $1, 6$ | $6$ | $7$ |
| $2, 3$ | $6$ | $5$ |
| $-1, -6$ | $6$ | $-7$ |
| $-2, -3$ | $6$ | $-5$ ✓ |
3. **Factor:** $(x-2)(x-3) = 0$.
4. **Apply zero-product:** $x - 2 = 0$ or $x - 3 = 0$.
5. **Solve each:** $x = 2$ or $x = 3$.
6. **Check by substitution:** $2^2 - 5(2) + 6 = 4 - 10 + 6 = 0$ ✓ and $3^2 - 5(3) + 6 = 9 - 15 + 6 = 0$ ✓.

#### Worked Example 2: A garden (spiral link to rectangle area)

A rectangular garden is $3$ m longer than it is wide, and its area is $40$ m². Find the width $w$.

1. **Translate.** Area is width times length, so $w(w+3) = 40$.
2. **Distribute** (ch00.it02): $w^2 + 3w = 40$.
3. **Subtract $40$ from both sides** so one side is zero: $w^2 + 3w - 40 = 0$.
4. **Find the pair** with product $-40$ and sum $3$. A negative product means one number is positive and one is negative. The pair $-5$ and $8$ gives product $-40$ and sum $3$ ✓. (Others like $-4, 10$ give sum $6$, and $-8, 5$ gives $-3$.)
5. **Factor:** $(w-5)(w+8) = 0$, so $w = 5$ or $w = -8$.
6. **Check both in the equation:** $25 + 15 - 40 = 0$ ✓ and $64 - 24 - 40 = 0$ ✓.
7. **Check against the situation.** A width cannot be negative, so we reject $-8$. The width is $5$ m, the length is $8$ m, and $5 \times 8 = 40$ ✓.

Both numbers are roots of the equation. The situation, not the algebra, rules one out.

#### Idea 3: When no neat pair exists, the quadratic formula

Take $x^2 - 4x + 1 = 0$. Whole-number pairs with product $1$ are $(1,1)$ and $(-1,-1)$, with sums $2$ and $-2$, never $-4$. Factoring with whole numbers fails here. The **quadratic formula** works for every quadratic equation $ax^2 + bx + c = 0$:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

The symbol $\pm$ means "plus or minus": compute once with $+$ and once with $-$ to get the two roots. Deriving the formula needs a technique we have not met yet, so here we establish trust by testing. For $x^2 - 5x + 6 = 0$ we have $a = 1$, $b = -5$, $c = 6$:

$$
x = \frac{5 \pm \sqrt{25 - 24}}{2} = \frac{5 \pm 1}{2} = 3 \text{ or } 2
$$

This matches the factoring answer. Every root you get from the formula is also checked by substitution, which is the real guarantee.

#### Worked Example 3: $2x^2 - 7x + 3 = 0$

1. **Read the coefficients, keeping signs:** $a = 2$, $b = -7$, $c = 3$.
2. **Compute $b^2$:** $(-7)^2 = 49$. The brackets matter, because order of operations would otherwise make $-7^2 = -49$.
3. **Compute $4ac$:** $4 \cdot 2 \cdot 3 = 24$.
4. **Subtract:** $49 - 24 = 25$, and $\sqrt{25} = 5$.
5. **Fill in the formula:** $-b = -(-7) = 7$ and $2a = 4$, so $x = \dfrac{7 \pm 5}{4}$.
6. **Two roots:** $\dfrac{12}{4} = 3$ and $\dfrac{2}{4} = \dfrac{1}{2}$.
7. **Check:** $2(9) - 21 + 3 = 0$ ✓ and $2\left(\tfrac14\right) - \tfrac72 + 3 = \tfrac12 - \tfrac72 + 3 = 0$ ✓.

#### Idea 4: The discriminant predicts the number of real roots

The **discriminant** is the expression under the square root, $b^2 - 4ac$. Its sign decides how many real roots exist, before you finish solving.

| Discriminant | What the formula does | Real roots | Example |
| --- | --- | --- | --- |
| Positive | $\pm$ gives two different values | **Two** | $x^2 - 5x + 6$: $25 - 24 = 1$ |
| Zero | $\pm 0$ changes nothing | **One** | $x^2 - 6x + 9$: $36 - 36 = 0$, so $x = \frac{6}{2} = 3$ |
| Negative | $\sqrt{\text{negative}}$ is not real | **None** | $x^2 + 2x + 5$: $4 - 20 = -16$ |

*Why a negative discriminant means no real roots:* a square root asks for a number whose square is the value inside. A positive times a positive is positive, a negative times a negative is positive, and $0 \times 0 = 0$. So no real number squares to a negative.

*The spatial picture:* the set of all pairs $(x, y)$ satisfying $y = ax^2 + bx + c$ is a U-shaped curve, the same way a line was all solutions of a linear equation. A root of $ax^2 + bx + c = 0$ is an $x$ where $y = 0$, which is where the curve meets the horizontal axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 200" width="660" role="img" aria-labelledby="disc-title">  
<title id="disc-title">Three ways a U-shaped curve meets the x-axis: two crossings, one touch, no contact (svg_diagram)</title>  
<line x1="10" y1="110" x2="190" y2="110" stroke="currentColor" stroke-width="1" />  
<path d="M40 20 Q100 270 160 20" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="68" cy="110" r="4" fill="currentColor" />  
<circle cx="132" cy="110" r="4" fill="currentColor" />  
<text x="100" y="172" text-anchor="middle" font-size="13" fill="currentColor">b² − 4ac &gt; 0</text>  
<text x="100" y="190" text-anchor="middle" font-size="13" fill="currentColor">two real roots</text>  
<line x1="230" y1="110" x2="410" y2="110" stroke="currentColor" stroke-width="1" />  
<path d="M260 20 Q320 200 380 20" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="320" cy="110" r="4" fill="currentColor" />  
<text x="320" y="172" text-anchor="middle" font-size="13" fill="currentColor">b² − 4ac = 0</text>  
<text x="320" y="190" text-anchor="middle" font-size="13" fill="currentColor">one real root</text>  
<line x1="450" y1="110" x2="630" y2="110" stroke="currentColor" stroke-width="1" />  
<path d="M480 20 Q540 120 600 20" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="540" y="172" text-anchor="middle" font-size="13" fill="currentColor">b² − 4ac &lt; 0</text>  
<text x="540" y="190" text-anchor="middle" font-size="13" fill="currentColor">no real roots</text>  
</svg>

The horizontal line in each panel is the x-axis, and the dots mark the roots. The panels show a U that opens upward. If the U opens downward, the counts stay the same.

#### Worked Example 4: $x^2 - 4x + 1 = 0$

1. $a = 1$, $b = -4$, $c = 1$.
2. **Discriminant first:** $(-4)^2 - 4(1)(1) = 16 - 4 = 12$. It is positive, so expect **two** real roots.
3. $\sqrt{12} \approx 3.464$ (not a whole number, which is why factoring failed).
4. $x = \dfrac{4 \pm 3.464}{2}$, so $x \approx 3.732$ or $x \approx 0.268$.
5. **Check (approximately, since we rounded):** $3.732^2 - 4(3.732) + 1 \approx 13.928 - 14.928 + 1 = 0.000$ ✓. And $0.268^2 - 4(0.268) + 1 \approx 0.072 - 1.072 + 1 = 0.000$ ✓.

#### Procedure map

```mermaid
flowchart TD
    A["Highest power of x is 2"] --> B["Move all terms to one side so the other side is 0"]
    B --> C{"Leading number is 1 and a whole-number pair has product c and sum b?"}
    C -- "Yes" --> D["Factor into two brackets, set each bracket to 0, solve"]
    C -- "No or unsure" --> E["Compute discriminant b squared minus 4ac"]
    E --> F{"Sign of discriminant"}
    F -- "Negative" --> G["No real roots: stop"]
    F -- "Zero" --> H["One root: minus b over 2a"]
    F -- "Positive" --> I["Two roots from the formula"]
    D --> J["Check each root by substitution"]
    H --> J
    I --> J
```

### Faded Example

**Faded Example 1: factoring.** Solve $x^2 + 2x = 15$.

Step 1 (given): Move everything to one side: $x^2 + 2x - 15 = 0$.

Step 2: We need two numbers with product ____ and sum ____.

Step 3: Factor: $(x + \_\_)(x + \_\_) = 0$.

Step 4: Apply the zero-product property and solve for both roots.

Step 5: Check each root in the *original* equation $x^2 + 2x = 15$.

> [!question] Fill in Steps 2–5, then open the answer.
>
> > [!check]- Answer & Why  
> > **Step 2:** product $-15$, sum $2$. **Step 3:** the pair $5$ and $-3$ works ($5 \cdot (-3) = -15$ and $5 + (-3) = 2$), so $(x+5)(x-3) = 0$. **Step 4:** $x = -5$ or $x = 3$. **Step 5:** $(-5)^2 + 2(-5) = 25 - 10 = 15$ ✓ and $3^2 + 2(3) = 9 + 6 = 15$ ✓.
> >
> > *Why the negative product:* a negative last number forces the two bracket numbers to have opposite signs, and the larger one in size takes the sign of the middle coefficient.

**Faded Example 2: formula.** Solve $3x^2 + 2x - 1 = 0$.

Step 1 (given): $a = 3$, $b = 2$, $c = -1$.

Step 2: Discriminant: $b^2 - 4ac = 4 - 4(3)(-1) = 4 + \_\_ = \_\_$.

Step 3: $x = \dfrac{-2 \pm \sqrt{\_\_}}{\_\_}$.

Step 4: Compute both roots and check them.

> [!question] Fill in Steps 2–4, then open the answer.
>
> > [!check]- Answer & Why  
> > **Step 2:** $4 + 12 = 16$. The $-4ac$ term becomes positive because $c$ is negative, and a negative times a negative is positive. The discriminant is positive, so expect two roots. **Step 3:** $x = \dfrac{-2 \pm 4}{6}$, since $2a = 6$. **Step 4:** $x = \dfrac{2}{6} = \dfrac13$ or $x = \dfrac{-6}{6} = -1$. Check: $3\left(\tfrac19\right) + \tfrac23 - 1 = \tfrac13 + \tfrac23 - 1 = 0$ ✓ and $3(1) - 2 - 1 = 0$ ✓.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Correct move |
| --- | --- | --- |
| Product equals a nonzero number, as in $(x-2)(x-3) = 6$ | Zero-product reasoning gives false roots, like $x = 8$ | Expand and move terms until one side is $0$, then factor |
| $x^2 = 5x$ and you divide both sides by $x$ | You get $x = 5$ and silently lose the root $x = 0$ | Subtract: $x^2 - 5x = 0$, so $x(x-5) = 0$, giving $0$ and $5$ |
| $a = 0$, such as $0x^2 + 3x - 6 = 0$ | It is not quadratic, and the formula divides by $2a = 0$ | Solve it as a linear equation (ch00.it03) |
| Leading number is not $1$, such as $2x^2 - 7x + 3$ | The sum-and-product pair search no longer applies directly | Use the formula, as in Worked Example 3 |
| No whole-number pair found | This does **not** mean no solution | Compute the discriminant. If it is positive, roots exist (Worked Example 4) |
| Discriminant is negative | $\sqrt{\text{negative}}$ is not a real number | Stop and report no real roots |
| Sign slips in the formula | Writing $-7^2 = -49$ instead of $(-7)^2 = 49$, or $-b = -7$ when $b = -7$ | Put signed numbers in brackets, and note $-b = +7$ when $b = -7$ |
| Dividing only part of the numerator by $2a$ | Wrong roots | The whole top, $-b \pm \sqrt{\cdot}$, is divided by $2a$ |
| A real-world root is negative or meaningless | The equation accepts it, but the situation does not | Check each root against the context, as with $w = -8$ |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> **Part 1.** Solve $x^2 + 4x = 21$ and verify each root in the original equation.
>
> **Part 2.** Without solving, state how many real roots each equation has:  
> (i) $x^2 - 6x + 10 = 0$ (ii) $x^2 + 4x + 4 = 0$ (iii) $3x^2 + x - 2 = 0$
>
> > [!check]- Answer & Why  
> > **Part 1.** Move the terms: $x^2 + 4x - 21 = 0$. We need product $-21$ and sum $4$, which is $7$ and $-3$. So $(x+7)(x-3) = 0$ and $x = -7$ or $x = 3$. Check: $(-7)^2 + 4(-7) = 49 - 28 = 21$ ✓ and $3^2 + 4(3) = 9 + 12 = 21$ ✓. Moving to $0$ first was required, because the right side was $21$, not $0$.
> >
> > **Part 2.** (i) $36 - 40 = -4$ is negative, so **no** real roots. (ii) $16 - 16 = 0$, so **one** real root (it is $x = -2$). (iii) $1 - 4(3)(-2) = 1 + 24 = 25$ is positive, so **two** real roots. They are $\dfrac{-1 \pm 5}{6}$, which gives $\dfrac23$ and $-1$. The discriminant's sign alone is enough to count roots.

> [!question] Transfer Problem (spiral link to Pythagoras)  
> A right triangle has one leg $7$ cm longer than the other, and a hypotenuse of $13$ cm. Find both legs. Verify with the Pythagorean theorem.
>
> > [!check]- Answer & Why  
> > Let the shorter leg be $x$, so the longer is $x + 7$. The Pythagorean theorem gives $x^2 + (x+7)^2 = 13^2$.
> >
> > Expand with the distributive property: $(x+7)^2 = x^2 + 14x + 49$. So $2x^2 + 14x + 49 = 169$, and subtracting $169$ gives $2x^2 + 14x - 120 = 0$.
> >
> > Dividing both sides by $2$ (a safe inverse operation, since $2 \neq 0$) gives $x^2 + 7x - 60 = 0$. We need product $-60$ and sum $7$, which is $12$ and $-5$. So $(x+12)(x-5) = 0$, giving $x = -12$ or $x = 5$.
> >
> > A length cannot be negative, so reject $-12$. The legs are $5$ cm and $12$ cm. Check: $5^2 + 12^2 = 25 + 144 = 169 = 13^2$ ✓.
> >
> > Cross-check with the discriminant: $49 - 4(1)(-60) = 289$ and $\sqrt{289} = 17$, so $x = \dfrac{-7 \pm 17}{2} = 5$ or $-12$, the same two roots.

### Retention Anchors

**Decision triggers**

- See $x^2$ as the highest power: get $0$ on one side first.
- A whole-number pair has the right product and sum: factor, then use zero-product.
- Pair-hunting stalls or the leading number is not $1$: compute $b^2 - 4ac$ and read its sign.
- Always finish by substituting every root, and by testing each root against any real-world context.

**Invariants**

- Zero-product works **only** when the product equals $0$.
- Discriminant positive, zero, negative means two, one, no real roots.
- A quadratic equation has at most two real roots.

**Error traps**

- Treating $(x-2)(x-3) = 6$ as "a factor equals $6$".
- Dividing by $x$ and losing the root $x = 0$.
- Writing $-7^2$ when you mean $(-7)^2$, or forgetting that $-b$ flips the sign of $b$.
- Dividing only the square root by $2a$ instead of the whole numerator.
- Concluding "no solution" because factoring failed, rather than checking the discriminant.

## Functions and Composition

## Functions and Composition

### Advance Organizer

You have been using *placeholders* (variables like $x$) and *rules* (like "multiply by 2, then add 3"). Later in this course, a matrix will act as a rule that takes in a vector and gives back another vector, and you will often apply one such rule right after another. Before that, you need to be certain about one thing: **when two rules are applied in a row, which one acts first, and does the order matter?**

Quick refresher from the Variables, Powers, and Distribution unit: a variable stands in for a number, a power like $x^2$ means "$x$ times $x$," and distribution lets you write $2(x+3)$ as $2x + 6$.

This unit introduces three ideas:

1. **Function:** a rule that turns an input into an output.
2. **Composition:** feeding the output of one function in as the input of another.
3. **Order of composition:** which function touches the input first, and why swapping them can change the answer.

> [!question] Entry Prediction  
> Two machines sit on a table. Machine D **doubles** whatever you give it. Machine A **adds 3** to whatever you give it. You drop the number 5 into D, then drop D's result into A. A friend does it the other way: 5 into A first, then A's result into D. Do you expect both of you to end with the same number? Commit to a guess (same or different) before opening the answer.
>
> > [!check]- Answer & Why  
> > **Different.** You get $5 \to 10 \to 13$. Your friend gets $5 \to 8 \to 16$. Doubling after adding 3 doubles the 3 as well, but adding 3 after doubling leaves the 3 alone. The order changed what the second machine received, so the final answer changed.

### Intuition to Formalism (Concreteness Fading)

**Step 1: Concrete.** A function is a machine with one input slot and one output slot. Put in one number, get out exactly one number. Put in the same number again, and you get the same output again.

**Step 2: Representational.** Here is the earlier experiment as a trace, with each machine given a letter name:

| Stage | Order "D then A" | Order "A then D" |
| --- | --- | --- |
| Start | 5 | 5 |
| First machine | double: 10 | add 3: 8 |
| Second machine | add 3: **13** | double: **16** |

```mermaid
flowchart LR
  S1["input 5"] --> D1["double"] --> M1["10"] --> A1["add 3"] --> E1["13"]
  S2["input 5"] --> A2["add 3"] --> M2["8"] --> D2["double"] --> E2["16"]
```

**Step 3: Abstract.** Mathematicians name functions with letters and write the rule using a placeholder:

$$
f(x) = 2x \qquad g(x) = x + 3
$$

Read $f(x)$ aloud as "**f of x**." It does **not** mean $f$ times $x$. It means "run the rule named $f$ on the input $x$." To evaluate $f(5)$, replace the placeholder with 5 everywhere: $f(5) = 2 \cdot 5 = 10$.

**Composition** means using one function's output as the next function's input. We write it by nesting:

$$
f(g(x))
$$

Read it as "f of (g of x)." The rule is: **evaluate the innermost parentheses first.** The function nearest the input touches the input first.

So $f(g(5))$ means: compute $g(5) = 8$, then compute $f(8) = 16$. That matches your friend's run above.

### First-Principles Mechanism & Misconceptions

**Why the inside goes first.** A function cannot run until it has an input. In $f(g(5))$, the machine $f$ is waiting for a number, and the only way to produce that number is to finish evaluating $g(5)$. The nesting is a dependency: $f$'s input *is* the result of $g$.

```mermaid
flowchart LR
  X["x"] -->|"input to g"| G["g runs first"]
  G -->|"g(x) becomes the input of f"| F["f runs second"]
  F --> R["f(g(x))"]
```

**Boundary condition.** The output of the inner function must be something the outer function accepts. Let $h(x) = \dfrac{12}{x}$ and $g(x) = x - 4$. Then $g(4) = 0$, and $h(0) = \dfrac{12}{0}$ has no value. The machine $h$ refuses a 0 input. So $h(g(4))$ is undefined, even though $g(4)$ and $h(\text{other numbers})$ are fine on their own.

**Misconception: predict, refute, repair.**

> [!question] Predict  
> A learner says: "In $f(g(x))$, the function $f$ acts first, because $f$ is written first." With $f(x) = 2x$ and $g(x) = x + 3$, what number would this learner compute for $f(g(5))$, and what is the correct value?
>
> > [!check]- Answer & Why  
> > The learner would double 5 first (getting 10), then apply $g$ (getting 13). The correct value is **16**.
> >
> > **Refute:** $f$ cannot act first, because $f$'s input slot is filled by $g(5)$, and that number does not exist until $g$ has run. Left-to-right *writing* order is not the same as *time* order.
> >
> > **Repair:** Read composition from the inside out. The function closest to $x$ acts first, and the one on the outside acts last.

### Worked Examples

**Worked Example 1 (numbers).** Let $f(x) = x^2$ and $g(x) = x + 1$. Compute $f(g(3))$ and $g(f(3))$.

*Compute $f(g(3))$:*

1. Innermost first: $g(3) = 3 + 1 = 4$. (Substitute 3 for the placeholder in $g$'s rule.)
2. That 4 is now the input to $f$: $f(4) = 4^2 = 16$.

*Compute $g(f(3))$:*

1. Innermost first: $f(3) = 3^2 = 9$.
2. That 9 is now the input to $g$: $g(9) = 9 + 1 = 10$.

Result: $f(g(3)) = 16$ but $g(f(3)) = 10$. The order changed the answer.

**Worked Example 2 (placeholder).** Let $f(x) = 2x$ and $g(x) = x + 3$. Find a formula for each composition.

*Find $f(g(x))$:*

1. Replace $g(x)$ by its rule: $f(g(x)) = f(x + 3)$.
2. $f$'s rule says "double the input." The input here is the whole expression $x + 3$, so we must double all of it: $2(x + 3)$.
3. Distribute: $2x + 6$.

*Find $g(f(x))$:*

1. Replace $f(x)$ by its rule: $g(f(x)) = g(2x)$.
2. $g$'s rule says "add 3 to the input": $2x + 3$.

Result: $f(g(x)) = 2x + 6$ and $g(f(x)) = 2x + 3$. The two formulas are different. Check by substitution at $x = 5$: $2(5) + 6 = 16$ ✓ and $2(5) + 3 = 13$ ✓, matching the machines.

### Faded Examples

**Faded Example 1 (numbers).** Let $f(x) = 3x$ and $g(x) = x - 2$. Compute $f(g(4))$ and $g(f(4))$.

*Given:* $g(4) = 4 - 2 = 2$, so $f(g(4)) = f(2) = \_\_$.

> [!question] Finish the first composition, then do $g(f(4))$ yourself.
>
> > [!check]- Answer & Why  
> > $f(2) = 3 \cdot 2 = 6$, so $f(g(4)) = 6$.
> >
> > For the other order, the inside is $f(4) = 3 \cdot 4 = 12$. That 12 feeds $g$: $g(12) = 12 - 2 = 10$. So $g(f(4)) = 10$.
> >
> > The outputs differ (6 versus 10) because subtracting 2 *before* tripling shrinks what gets tripled, while subtracting 2 *after* tripling does not.

**Faded Example 2 (placeholder).** Let $f(x) = x^2$ and $g(x) = x - 2$.

*Given:* $f(g(x)) = f(x - 2) = (x - 2)^2 = (x - 2)(x - 2)$.

> [!question] Expand $(x-2)(x-2)$ using distribution and like terms. Then find $g(f(x))$ and say whether the two formulas agree.
>
> > [!check]- Answer & Why  
> > Distribute: $(x-2)(x-2) = x \cdot x - 2x - 2x + 4 = x^2 - 4x + 4$. So $f(g(x)) = x^2 - 4x + 4$.
> >
> > For the other order: $g(f(x)) = g(x^2) = x^2 - 2$.
> >
> > They disagree. Squaring after subtracting squares the 2 along with $x$ (creating the $-4x$ and $+4$ terms), but subtracting after squaring touches only the final number.

### Contrasting Cases

| Case | $f$ | $g$ | $f(g(x))$ | $g(f(x))$ | Same? |
| --- | --- | --- | --- | --- | --- |
| A | $2x$ | $x + 3$ | $2x + 6$ | $2x + 3$ | No |
| B | $x + 3$ | $x + 5$ | $(x+5)+3 = x + 8$ | $(x+3)+5 = x + 8$ | **Yes** |
| C | $x^2$ | $x + 1$ | $(x+1)^2 = x^2 + 2x + 1$ | $x^2 + 1$ | No |
| **Not composition** | $2x$ | $x + 3$ | $f(x) \cdot g(x) = 2x(x+3) = 2x^2 + 6x$ | (nothing is fed forward) | n/a |

**What to notice:**

- **Case B** shows order is not *always* important. Both steps only add a number, and adding numbers in either order gives the same total. So the safe claim is "the order *can* matter," not "it always does."
- **Cases A and C** show the typical situation: one step (doubling, squaring) acts on whatever the other step added, so the order changes what it acts on.
- The **non-example** multiplies the two outputs, both computed from the *same* $x$. Nothing is fed from one function to the other, so it is not composition. The test is: *does one function's output become the other's input?*

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Explain in your own words why, in $f(g(7))$, the function $g$ must run before $f$. Then compute $f(g(7))$ for $f(x) = x - 5$ and $g(x) = 2x$.
>
> > [!check]- Answer & Why  
> > $f$ needs an input, and its input is the *result* of $g(7)$, which does not exist until $g$ finishes. Compute $g(7) = 14$, then $f(14) = 14 - 5 = 9$.
> >
> > Running $f$ first would give $f(7) = 2$ and then $g(2) = 4$, which is the value of $g(f(7))$, a different composition.

> [!question] Discrimination  
> Let $f(x) = x + 1$ and $g(x) = 2x$. Which expression equals $2x + 2$, and which equals $2x + 1$: $f(g(x))$ or $g(f(x))$? Which of the following is *not* a composition: $f(g(x))$, $g(f(x))$, $f(x) \cdot g(x)$?
>
> > [!check]- Answer & Why  
> > $f(g(x)) = f(2x) = 2x + 1$. $g(f(x)) = g(x + 1) = 2(x + 1) = 2x + 2$.
> >
> > The product $f(x) \cdot g(x)$ is not a composition. Both functions get the same input $x$, and neither output is fed into the other.

> [!question] Novel transfer  
> A store sells an item at half price, and then adds a flat $10 shipping fee. Let $h(p) = \dfrac{p}{2}$ (halving) and $s(p) = p + 10$ (adding shipping). For an item with list price $p = 40$, write the total cost using $h$ and $s$ in one nested expression, and compute it. Then compute the total if the order of the two steps were reversed, and say which scenario the shopper would prefer.
>
> > [!check]- Answer & Why  
> > "Half price, *then* shipping" means $h$ acts first, so the expression is $s(h(40))$. Compute $h(40) = 20$, then $s(20) = 30$. The total is **$30**.
> >
> > Reversed order: $h(s(40)) = h(50) = 25$, a total of **$25**. The shopper would prefer this one, because the shipping fee also gets halved.
> >
> > Note that the step described *first* in words is the *innermost* function in the written expression.

> [!question] Spiral link (variables, powers, distribution)  
> Let $f(x) = 3x$ and $g(x) = x^2$. Find formulas for $f(g(x))$ and $g(f(x))$, simplifying each. How do the two results differ?
>
> > [!check]- Answer & Why  
> > $f(g(x)) = f(x^2) = 3x^2$: square first, then triple.
> >
> > $g(f(x)) = g(3x) = (3x)^2 = (3x)(3x) = 9x^2$: triple first, then square.
> >
> > The second is 3 times larger than the first for every $x$ except 0. When the tripling happens *inside* the square, the 3 gets squared too (becoming 9). When it happens *outside*, the 3 stays 3.

### Retention Anchors

**Primitives**

- A function is a rule with one input and one output, and the same input always gives the same output.
- $f(x)$ reads "f of x." It is *not* $f$ times $x$.
- Composition $f(g(x))$ means: run $g$ on $x$, then run $f$ on that result.

**Causal edges**

- The nesting is a dependency. $f$ cannot run until its input exists, and that input is $g(x)$, so the inner function runs first.
- The order matters because the second function acts on whatever the first one produced. Different intermediate values lead to different final values.
- The inner output must be acceptable to the outer function (for example, $\frac{12}{0}$ is refused).

**Refuted misconceptions**

- *"The function written first acts first."* False. Read from the inside out.
- *"Order never matters."* False in general. It matters in Cases A and C, and it does not matter in Case B, where both steps only add.
- *"Two functions applied to the same input is composition."* False. Composition requires one output to become the other's input.

## Subscripts and Summation

## Subscripts and Summation

> **Refresher (ch00.it02, Variables, Powers, and Distribution):** a variable is a placeholder for one number, a raised exponent like $x^2$ means repeated multiplication ($x \cdot x$), and distribution means $c(p+q) = cp + cq$.

### Advance Organizer

Linear algebra works with many numbers at once: lists of measurements, and grids of coefficients like the ones you used in the elimination method. Giving every number its own letter ($a, b, c, d, \dots$) stops working after about 26 numbers. This unit adds three tools that let one letter name a whole family of numbers, and that let you write "add all of these" in a single symbol.

| You already know | This unit extends it to |
| --- | --- |
| **Variable as placeholder:** $x$ stands for one number | **Indexed name:** $x_1, x_2, x_3$ are one family that holds many numbers |
| **Ordered pair:** $(3, 2)$, where order matters | **Double subscript:** $a_{32}$, where order also matters, but it means *row* 3, *column* 2 |
| **Integer powers:** $x^2$, a small number written *high*, means arithmetic | **Subscript:** $x_2$, a small number written *low*, is only a label and means no arithmetic |
| **Distributive property:** $2(p+q) = 2p + 2q$ | Pulling a common factor out of a long sum written with $\Sigma$ |

> [!question] Entry Prediction  
> (a) You record three daily temperatures and want to call all of them "$t$". How could you tell them apart in writing?  
> (b) A grid of numbers has rows (horizontal lines) and columns (vertical lines). Someone writes $a_{23}$ for one number in it. Before reading on, predict which of the two small numbers picks the row.

> [!check]- Answer & Why  
> (a) Attach a small position number below and to the right: $t_1, t_2, t_3$. The letter names the family and the small number says which member you mean.  
> (b) The **first** small number, 2, picks the **row**, and the second, 3, picks the column. If you guessed the opposite, that is common, because the ordered pair $(x, y)$ trained you to read "across first." Grids reverse that habit, and this unit returns to that clash directly in the Discriminative Contrast section.

### Chunked Structure & Dual Coding

#### Chunk 1: Indexed names

An **indexed name** is a letter plus a **subscript**, a small number written low that says *which one*. The number in the subscript is called the **index**.

| Written | Read aloud | Means |
| --- | --- | --- |
| $x_1$ | "x sub one" | the 1st member of family $x$ |
| $x_3$ | "x sub three" | the 3rd member of family $x$ |
| $x_i$ | "x sub i" | member number $i$, with $i$ not yet chosen (a placeholder for a position) |

Example: scores 72, 85, 90 become $x_1 = 72,\ x_2 = 85,\ x_3 = 90$. Here $x_2$ is just the name of 85. It is **not** $x \cdot x$.

#### Chunk 2: Row–column double subscript

A rectangular grid of numbers is called a **matrix**. This unit encloses matrices in round brackets and counts from 1 at the top-left. Each entry gets **two** subscripts:

$$
A = \begin{pmatrix} 4 & -1 & 7 \\ 0 & 3 & 5 \end{pmatrix}
$$

| Symbol | Meaning |
| --- | --- |
| $a_{ij}$ | the entry of $A$ in row $i$, column $j$ (a lowercase letter names an entry of the matching capital-letter matrix) |
| $i$ (first) | **row** number, counted **down** from the top |
| $j$ (second) | **column** number, counted **across** from the left |
| size $2 \times 3$ | 2 rows × 3 columns, in the same order as the subscripts |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 210" role="img" aria-labelledby="svgt"><title id="svgt">(svg_diagram) Locating a_23 in matrix A: row 2 first, then column 3</title><rect x="95" y="110" width="210" height="50" fill="`#3b82f6`" fill-opacity="0.15" /><rect x="235" y="60" width="70" height="100" fill="`#f59e0b`" fill-opacity="0.2" /><g fill="none" stroke="currentColor" stroke-width="1"><rect x="95" y="60" width="210" height="100" /><line x1="165" y1="60" x2="165" y2="160" /><line x1="235" y1="60" x2="235" y2="160" /><line x1="95" y1="110" x2="305" y2="110" /></g><rect x="235" y="110" width="70" height="50" fill="none" stroke="currentColor" stroke-width="3" /><g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle"><text x="130" y="45">j = 1</text><text x="200" y="45">j = 2</text><text x="270" y="45">j = 3</text><text x="55" y="90">i = 1</text><text x="55" y="140">i = 2</text><text x="130" y="90">4</text><text x="200" y="90">−1</text><text x="270" y="90">7</text><text x="130" y="140">0</text><text x="200" y="140">3</text><text x="270" y="140" font-weight="bold">5</text><text x="180" y="190" font-size="13">a₂₃ = 5: go DOWN to row 2, then ACROSS to column 3</text></g></svg>

**Worked Example 1: locate $a_{23}$ and $a_{12}$ in $A$.**

1. Read the first subscript of $a_{23}$, which is 2. It is the row, so count down to the second horizontal line: $0, 3, 5$. *Why: the first index always selects the row.*
2. Read the second subscript, which is 3. Count across that row to the third entry: $5$. So $a_{23} = 5$.
3. For $a_{12}$: row 1 is $4, -1, 7$, and its 2nd entry is $-1$. So $a_{12} = -1$.

#### Chunk 3: The summation sign $\Sigma$

$\Sigma$ is the Greek capital letter sigma, the Greek "S," which stands for **S**um. It is an instruction: *add up copies of a pattern.*

| Part of $\displaystyle\sum_{i=1}^{4} x_i$ | Role |
| --- | --- |
| $\Sigma$ | add up |
| $i = 1$ (below) | the index's name and its **start** value |
| $4$ (above) | the **stop** value; the index rises by 1 each time until it reaches this |
| $x_i$ (right) | the **body**, the pattern each term follows |

**Expansion recipe:** (1) list the index values, (2) substitute each one into the body, (3) join the results with $+$, (4) compute.

$$
\sum_{i=1}^{4} x_i = x_1 + x_2 + x_3 + x_4
$$

**Worked Example 2: $\displaystyle\sum_{i=1}^{4} (2i - 1)$.**

1. The index values are $1, 2, 3, 4$.
2. Substituting each one gives $(2\cdot1-1), (2\cdot2-1), (2\cdot3-1), (2\cdot4-1)$, which is $1, 3, 5, 7$. *Why: the body is a function of $i$, so each term is that rule's output for one input.*
3. Joining and computing: $1 + 3 + 5 + 7 = 16$.

**Worked Example 3: $\displaystyle\sum_{j=1}^{3} a_{2j}$ for matrix $A$.**

1. Only $j$ changes, and the row number stays at 2. *Why: the index named under $\Sigma$ is the one that moves, and every other number stays fixed.*
2. Expanding gives $a_{21} + a_{22} + a_{23}$, which is a walk **across row 2**.
3. Computing: $0 + 3 + 5 = 8$.

**Worked Example 4 (spiral to distribution): $\displaystyle\sum_{i=1}^{3} 2x_i$ with $x_1 = 1,\ x_2 = 4,\ x_3 = -2$.**

1. Expanding gives $2x_1 + 2x_2 + 2x_3 = 2 + 8 - 4 = 6$.
2. Distribution run backwards gives $2(x_1 + x_2 + x_3) = 2(1 + 4 - 2) = 6$. Both routes agree, which shows that a factor shared by every term can be pulled outside the sum.

#### Faded practice

> [!question] Faded 1: one step is left for you  
> $\displaystyle\sum_{k=1}^{3} k^2$. The index values are $1, 2, 3$, and they are substituted into the body. Write the three terms and the total.

> [!check]- Answer & Why  
> The terms are $1^2 + 2^2 + 3^2 = 1 + 4 + 9 = 14$. The exponent 2 is real arithmetic here because it is written **high**. The index $k$ supplies the number being squared.

> [!question] Faded 2: two steps are left for you  
> $\displaystyle\sum_{i=1}^{2} a_{i3}$ for matrix $A$. Which index moves, what is the expansion, and what is the total?

> [!check]- Answer & Why  
> Here $i$ (the row) moves and the column stays at 3, so the expansion is $a_{13} + a_{23} = 7 + 5 = 12$. This is a walk **down column 3**, because the moving index sits in the row position.

> [!question] Faded 3: work it unassisted  
> $\displaystyle\sum_{i=3}^{6} 2$

> [!check]- Answer & Why  
> The index values are $3, 4, 5, 6$, which gives 4 terms. The body contains no $i$, so every term is 2, and the total is $2 + 2 + 2 + 2 = 8$. The number of terms is stop − start + 1, which is $6 - 3 + 1 = 4$, not 6.

### Discriminative Contrast

| Twin A | Twin B | How to tell them apart |
| --- | --- | --- |
| $a_{23} = 5$ in $A$ | $a_{32}$ in $A$ | $a_{32}$ would need a 3rd row, and $A$ has only 2, so **$a_{32}$ does not exist in $A$**. Swapping the subscripts gives a different entry, or no entry at all. |
| Ordered pair $(3, 2)$ | Entry $a_{32}$ | The pair means 3 **across**, then 2 **up**. The entry means row 3 (counted **down**), then column 2 (counted **across**). The first number does a different job in each. |
| $x_2$ (low) | $x^2$ (high) | Low means a label with no arithmetic. High means a power, $x \cdot x$. |
| $\sum_{j} a_{2j}$ (row 2 sum $= 8$) | $\sum_{i} a_{i2}$ (column 2 sum $= -1 + 3 = 2$) | Look at which position the moving index occupies. In the first slot it walks down a column, and in the second slot it walks across a row. |
| $\sum_{i=1}^{4} i = 10$ | $\sum_{i=1}^{4} 1 = 4$ | If the body contains the index, the terms change from one to the next. If it doesn't, the same number is repeated. |

**Refuting the misconception "the first subscript names the column."** [Inference] This error probably carries over from $(x, y)$ coordinates, where the horizontal direction comes first. Test the misconception on $A$. Reading $a_{23}$ as "column 2, row 3" sends you to a third row that $A$ does not have, so it fails. The size label shows the same order: $A$ is $2 \times 3$, meaning **rows first**. The subscripts follow the same rule: **row, then column**, every time.

### Exit Check (Retrieval & Discrimination)

Use $B = \begin{pmatrix} 2 & 9 \quad  -4 & 1 \quad  6 & 0 \end{pmatrix}$ for Q1–Q3.

> [!question] Q1: Locate  
> Give $b_{21}$ and $b_{32}$. Is $b_{23}$ defined?

> [!check]- Answer & Why  
> $b_{21} = -4$ (row 2, then column 1), and $b_{32} = 0$ (row 3, then column 2). $b_{23}$ is **not** defined: $B$ is $3 \times 2$, so there is no column 3. Swapping the subscripts doesn't give the same entry back.

> [!question] Q2: Which index moves?  
> Compute $\displaystyle\sum_{i=1}^{3} b_{i1}$ and $\displaystyle\sum_{j=1}^{2} b_{3j}$.

> [!check]- Answer & Why  
> In the first sum, $i$ sits in the row slot, so the walk goes down column 1: $2 + (-4) + 6 = 4$. In the second sum, $j$ sits in the column slot, so the walk goes across row 3: $6 + 0 = 6$.

> [!question] Q3: Diagnose the error  
> A student says: "In matrix $A$, $a_{31} = 7$, because 7 is in column 3, row 1." What is wrong?

> [!check]- Answer & Why  
> The student read the first subscript as the column. The number 7 sits at row 1, column 3, so it is $a_{13}$. $a_{31}$ would need a 3rd row, and $A$ has only 2, so $a_{31}$ does not exist.

> [!question] Q4: Expand and count  
> Expand $\displaystyle\sum_{k=2}^{5} k$. How many terms are there?

> [!check]- Answer & Why  
> The sum is $2 + 3 + 4 + 5 = 14$. It has $5 - 2 + 1 = 4$ terms. The start value is 2, so 1 is not included.

> [!question] Q5: Subscript versus power  
> Let $x_1 = 3,\ x_2 = -2,\ x_3 = 5$. Compute $\displaystyle\sum_{i=1}^{3} x_i^2$.

> [!check]- Answer & Why  
> The sum is $3^2 + (-2)^2 + 5^2 = 9 + 4 + 25 = 38$. The low subscript chooses **which** number, and the high exponent **squares** it. $(-2)^2 = 4$ because the sign is inside the bracket that gets squared.

> [!question] Q6: Constant body  
> Compute $\displaystyle\sum_{i=1}^{5} 4$.

> [!check]- Answer & Why  
> The sum has 5 terms and each one is 4, because the body has no $i$ in it. The total is $5 \times 4 = 20$.

> [!question] Q7: Produce a Σ  
> Write $3 + 6 + 9 + 12$ using $\Sigma$.

> [!check]- Answer & Why  
> $\displaystyle\sum_{k=1}^{4} 3k$. Each term is 3 times its position, so the body is $3k$, with $k$ running from 1 to 4. Any index letter works, so $\sum_{i=1}^{4} 3i$ is the same instruction.

### Retention Anchors

- **Low = label, high = power:** $x_2$ is a name, and $x^2$ means $x \cdot x$.
- **$a_{ij}$ means row, then column:** count **down** to the row, then **across** to the column.
- **Size order equals subscript order:** $m \times n$ means $m$ rows and $n$ columns.
- **Clash to remember:** $(x, y)$ goes across first, but $a_{ij}$ goes down first.
- **$a_{23} \neq a_{32}$:** swapping the subscripts changes the entry, or points outside the grid.
- **Reading a $\Sigma$:** start (below) → stop (above) → body (right), then substitute each value and add.
- **Number of terms** = stop − start + 1.
- **No index in the body:** $\sum_{i=1}^{n} c = n \cdot c$.
- **The moving index's slot sets the direction:** $\sum_j a_{2j}$ walks across row 2, and $\sum_i a_{i2}$ walks down column 2.
- **A shared factor can be pulled out of a sum:** $\sum 2x_i = 2\sum x_i$ (distribution, run backwards).

*Up next (ch00.it11, From Examples to Derivations):* worked examples like the ones in this unit become the starting point for deriving results step by step.

## From Examples to Derivations

## From Examples to Derivations

### Advance Organizer

**Where this fits.** Chapter 0 has covered the tools: arithmetic, equations, graphs, powers, and the distributive property. Every chapter after this one asks you to *derive* results rather than memorize them. This unit teaches the rules of that game: how to show a statement is always true, and how to show it is false.

**What problem it solves.** You will often meet a rule that "seems to work." Linear algebra has many rules that look plausible and are wrong. For example, some ways of multiplying behave differently depending on the order you multiply in. You need two dependable moves:

| Your goal | The tool | Size of the job |
| --- | --- | --- |
| Show a claim is true for **every** case | A **general argument with symbols**: a chain of lines, each one justified | One argument covers infinitely many cases |
| Show a claim is **false** | A **counterexample**: one specific case where the claim fails | One case is enough |

**Two vocabulary words before we start** (pre-training):

- **Claim**: a statement that is either true or false, such as "$(a+b)^2 = a^2 + b^2$ for all numbers $a, b$."
- **Integer**: a whole number that may be positive, negative, or zero ($\dots,-2,-1,0,1,2,\dots$). In this unit, "number" means any number you already know how to compute with, including fractions, unless the text says "integer."

> [!question] Entry Prediction  
> Consider the claim: *"For every positive integer $n$, the number $n^2 - n + 41$ is prime."* (A **prime** is an integer greater than 1 whose only positive divisors are 1 and itself, such as 2, 3, 5, 7, 41.)
>
> Someone checks $n = 1, 2, 3, \dots, 40$. Every single result is prime. Before reading on, commit to one answer: (A) the claim is now proven, (B) the claim is very likely true but not proven, or (C) we cannot tell yet.

> [!check]- Answer & Why  
> **(C), and the claim is in fact false.** Try $n = 41$:
>
> $$
> 41^2 - 41 + 41 = 41^2 = 41 \times 41 = 1681.
> $$
>
> Since $1681 = 41 \times 41$, it has a divisor other than 1 and itself, so it is not prime. Forty successes did not prove the claim, and one failure disproved it. The claim speaks about *infinitely many* values of $n$, and forty checks leave infinitely many unchecked. If you chose (B), notice that a long run of successes *feels* like evidence, but it can never close the gap. This lopsidedness is the core of the unit: confirming a claim takes an argument that covers every case, while refuting it takes only one case.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete. Testing a tempting rule

A student "simplifies" $(a+b)^2$ to $a^2 + b^2$. We can test this with actual numbers:

| $a$ | $b$ | $(a+b)^2$ | $a^2 + b^2$ | Equal? |
| --- | --- | --- | --- | --- |
| 0 | 5 | $25$ | $0 + 25 = 25$ | ✓ |
| 3 | 0 | $9$ | $9 + 0 = 9$ | ✓ |
| 1 | 1 | $4$ | $1 + 1 = 2$ | ✗ |
| 2 | 3 | $25$ | $4 + 9 = 13$ | ✗ |

The first two rows "work" only because one of the numbers is zero. The third row is a **counterexample**: specific values that satisfy the claim's setup but make its conclusion false. That single row settles it. The rule $(a+b)^2 = a^2 + b^2$ is false as a general rule.

#### Stage 2: Representational. Why the rule fails, seen as area

The area model below shows a square of side $a + b$ (the area of a rectangle is width times height). It splits into four rectangles, not two.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 240" role="img" aria-labelledby="t1"><title id="t1">(svg_diagram) Area model: a square of side a+b splits into a², ab, ab, b²</title><rect x="40" y="20" width="120" height="120" fill="none" stroke="currentColor" stroke-width="2" /><rect x="160" y="20" width="80" height="120" fill="none" stroke="currentColor" stroke-width="2" /><rect x="40" y="140" width="120" height="80" fill="none" stroke="currentColor" stroke-width="2" /><rect x="160" y="140" width="80" height="80" fill="none" stroke="currentColor" stroke-width="2" /><text x="100" y="85" text-anchor="middle" font-size="18" fill="currentColor">a²</text><text x="200" y="85" text-anchor="middle" font-size="18" fill="currentColor">ab</text><text x="100" y="185" text-anchor="middle" font-size="18" fill="currentColor">ab</text><text x="200" y="185" text-anchor="middle" font-size="18" fill="currentColor">b²</text><text x="100" y="14" text-anchor="middle" font-size="14" fill="currentColor">a</text><text x="200" y="14" text-anchor="middle" font-size="14" fill="currentColor">b</text><text x="28" y="85" text-anchor="middle" font-size="14" fill="currentColor">a</text><text x="28" y="185" text-anchor="middle" font-size="14" fill="currentColor">b</text></svg>

The wrong rule keeps only the two corner squares ($a^2$ and $b^2$) and forgets the two $ab$ rectangles. When $a = 0$ or $b = 0$, those rectangles have zero area, which is exactly why the first two rows of the table "worked."

#### Stage 3: Abstract. A general argument with symbols

The picture suggests the correct rule. Now we **derive** it for *all* numbers at once, writing a reason beside every line:

| Line | Statement | Justification |
| --- | --- | --- |
| 1 | $(a+b)^2 = (a+b)(a+b)$ | **Definition** of squaring: $x^2$ means $x \cdot x$ |
| 2 | $= a(a+b) + b(a+b)$ | Distributive property (distribute the second factor over $a + b$) |
| 3 | $= a^2 + ab + ba + b^2$ | Distributive property again, and $a \cdot a = a^2$ by definition |
| 4 | $= a^2 + 2ab + b^2$ | $ba = ab$ (the order of multiplying does not matter), then combine like terms |

Because $a$ and $b$ are **placeholders** for any numbers, this single argument covers every case. No table could do that.

---

### Intuition to Formalism, continued: Definitions vs. Consequences

Look at the justifications in the table above. They come in two kinds:

- A **definition** is an agreement about what a word or symbol *means*. It is not proven. It is chosen. Example: "$x^2$ means $x \cdot x$."
- A **consequence** is a statement that *follows* from definitions and already-accepted rules by a justified chain of lines. It must be proven. Example: "$(a+b)^2 = a^2 + 2ab + b^2$."

**Definition used next.** An integer $n$ is **even** if it can be written as $n = 2k$ for some integer $k$. It is **odd** if it can be written as $n = 2k + 1$ for some integer $k$.

#### Worked Example 1: Prove "the sum of two even integers is even"

*Causal plan:* The goal is "even," and the definition of even is "equals $2 \times$ (an integer)." So the argument must end in the form $2 \times (\text{integer})$.

| Line | Statement | Justification |
| --- | --- | --- |
| 1 | Let $m$ and $n$ be any even integers. | Setup. "Any" means we do not pick numbers, so the argument covers them all. |
| 2 | $m = 2j$ and $n = 2k$ for some integers $j, k$ | Definition of even. Two different letters are needed, because $m$ and $n$ need not be equal. |
| 3 | $m + n = 2j + 2k$ | Substitute line 2 into $m + n$ |
| 4 | $= 2(j + k)$ | Distributive property, used in reverse (factoring out 2) |
| 5 | $j + k$ is an integer | Adding two integers gives an integer |
| 6 | So $m + n$ is even. | Lines 4–5 match the definition of even exactly |

**A common slip:** writing $m = 2k$ and $n = 2k$ with the *same* $k$. That quietly assumes $m = n$, so the argument would cover only pairs like $6 + 6$, not $6 + 10$.

#### Worked Example 2: Disprove "the sum of two odd integers is odd"

*Causal plan:* To disprove an "every case" claim, find one case that meets the setup (both numbers odd) and breaks the conclusion.

- Choose $1$ and $3$. Both are odd, since $1 = 2(0) + 1$ and $3 = 2(1) + 1$.
- Their sum is $1 + 3 = 4 = 2(2)$, which is even, not odd.
- Therefore the claim is false. One case is a complete disproof.

---

### First-Principles Mechanism & Misconceptions

#### Why the lopsidedness exists

A claim like "for every integer $n$, …" is really infinitely many claims bundled together: one for $n = 1$, one for $n = 2$, and so on. Checking examples confirms some members of the bundle and leaves infinitely many unchecked. A symbolic argument works on a *placeholder*, which stands for all members at once. A single false member makes the bundle false, because "every" allows no exceptions.

```mermaid
flowchart TD
    C["Claim: for EVERY case in a set, P holds"] --> Q{"Is the set finite and small?"}
    Q -- "Yes" --> E["Check every case: a complete proof by exhaustion"]
    Q -- "No (infinitely many)" --> D{"Which do you want to show?"}
    D -- "True" --> G["General argument on placeholders, every line justified"]
    D -- "False" --> X["ONE counterexample: meets the setup, breaks the conclusion"]
    G -. "examples can suggest the argument, never replace it" .-> X
```

**Boundary condition.** If a claim covers only a few cases, for example "for $n = 1, 2, 3$, $n^2 < 10$," then checking all three cases *is* a full proof ($1, 4, 9$). Checking examples fails only when cases remain unchecked.

#### Misconception 1: "A few working examples prove a rule." [Inference: common novice pattern]

> [!question] Predict  
> A student checks $2n + 1$ for $n = 1, 2, 3$, gets $3, 5, 7$ (all prime), and concludes "$2n + 1$ is always prime." Is the conclusion justified? If not, how would you settle it?

> [!check]- Answer & Why  
> **Refute:** Try $n = 4$: $2(4) + 1 = 9 = 3 \times 3$, which is not prime. Three successes said nothing about $n = 4$.
>
> **Repair:** Treat examples as *ways to generate guesses*, not as proof. To keep a guess, write a general argument. To kill it, hunt for a counterexample. Good places to hunt are $0$, $1$, negative numbers, fractions, and values that line up with a constant in the formula, the way $n = 41$ did in the entry prediction.

#### If-then statements and their converses

An **if-then statement** "if $A$, then $B$" has a **hypothesis** $A$ (the "if" part, the setup) and a **conclusion** $B$ (the "then" part). It promises that whenever $A$ holds, $B$ holds too. Its **converse** swaps the two parts: "if $B$, then $A$." The converse is a *different claim* and needs its own argument.

| Statement | Converse | Is the converse true? |
| --- | --- | --- |
| If $x = 3$, then $x^2 = 9$. | If $x^2 = 9$, then $x = 3$. | **False.** Counterexample: $x = -3$. |
| If a shape is a square, then it is a rectangle. | If a shape is a rectangle, then it is a square. | **False.** Counterexample: a $2 \times 5$ rectangle. |
| If a triangle has a right angle with legs $a, b$ and hypotenuse $c$, then $a^2 + b^2 = c^2$. | If a triangle's sides satisfy $a^2 + b^2 = c^2$, then it has a right angle opposite $c$. | **True.** But this is a separate theorem with its own proof. Its truth does not follow from the original. |

The nested sets below show why a converse can fail: every square is a rectangle, but not every rectangle is a square.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 170" role="img" aria-labelledby="t2"><title id="t2">(svg_diagram) Squares sit inside rectangles; the arrow runs only one way</title><ellipse cx="150" cy="85" rx="135" ry="72" fill="none" stroke="currentColor" stroke-width="2" /><ellipse cx="110" cy="95" rx="55" ry="35" fill="none" stroke="currentColor" stroke-width="2" /><text x="110" y="100" text-anchor="middle" font-size="14" fill="currentColor">squares</text><text x="210" y="45" text-anchor="middle" font-size="14" fill="currentColor">rectangles</text><text x="225" y="110" text-anchor="middle" font-size="12" fill="currentColor">2×5 lives here:</text><text x="225" y="126" text-anchor="middle" font-size="12" fill="currentColor">rectangle, not square</text></svg>

#### Misconception 2: "If 'A implies B' is true, then 'B implies A' is true." [Inference: common novice pattern]

> [!question] Predict  
> True statement: "If $n$ is divisible by 6, then $n$ is divisible by 3." (Here "divisible by 3" means $n = 3k$ for some integer $k$.) Does it follow that every number divisible by 3 is divisible by 6?

> [!check]- Answer & Why  
> **Refute:** $n = 9 = 3 \times 3$ is divisible by 3. But $9 \div 6 = 1.5$ is not an integer, so 9 is not divisible by 6. The converse is false.
>
> **Repair:** Before using any "if-then," say out loud which side is the hypothesis. The original statement only guarantees the trip *from* "divisible by 6" *to* "divisible by 3." The "divisible by 3" group is larger, like the rectangles in the diagram above.

---

### Contrasting Cases

| Case | What was done | Valid? | Why |
| --- | --- | --- | --- |
| **A.** General argument | Let $m = 2j$ and $n = 2k$; then $mn = 4jk = 2(2jk)$, so the product of two evens is even. | ✓ Proof | Placeholders cover every even pair, and every line has a reason. |
| **B.** Counterexample | To refute "$x^2 > x$ for every number $x$," use $x = \tfrac12$: $\tfrac14 > \tfrac12$ is false. | ✓ Disproof | $\tfrac12$ is a number (it meets the setup), and the conclusion fails. |
| **C.** Non-example: proof by examples | "$n^2 + n$ is even: $2, 6, 12, 20$… all even, so it's always even." | ✗ Not a proof | The claim happens to be *true*, but this is not why. Proof: $n^2 + n = n(n+1)$, and one of two neighboring integers is even. |
| **D.** Non-example: fake counterexample | To refute "if $n$ is even, then $n^2$ is divisible by 4," someone offers $n = 3$, since $9$ is not divisible by 4. | ✗ Not a counterexample | $3$ is odd, so it does not meet the hypothesis. A counterexample must satisfy the "if" part and break the "then" part. (The claim is true: $(2k)^2 = 4k^2$.) |
| **E.** Non-example: converse swap | "If $x = 4$ then $x^2 = 16$; so $x^2 = 16$ means $x = 4$." | ✗ Invalid step | The converse was assumed, not proven. $x = -4$ breaks it. |

Cases C and D share a lesson: a claim can be true while the reasoning offered for it is broken. Judge the reasoning, not just the verdict.

---

### Faded Practice: Worked to Unassisted

> [!question] Faded Example 1 (two lines removed)  
> Prove that $(a+b)(a-b) = a^2 - b^2$ for all numbers $a, b$. Fill in lines 2 and 3, each with its justification.
>
> 1. $(a+b)(a-b)$: start from the left side.
> 2. $= \;?$ (justification: ?)
> 3. $= \;?$ (justification: ?)
> 4. $= a^2 - b^2$: the terms $-ab$ and $+ab$ cancel (combine like terms).

> [!check]- Answer & Why  
> 2. $= a(a-b) + b(a-b)$ by the distributive property, distributing $(a-b)$ over $a + b$.  
> 3. $= a^2 - ab + ba - b^2$ by the distributive property again, with $a \cdot a = a^2$ and $b \cdot b = b^2$ by the definition of squaring. Then $ba = ab$, because the order of multiplying does not matter. That is what lets line 4 cancel the middle terms. If you skipped writing $ba = ab$, you used a fact without naming it, and every line should be traceable.

> [!question] Faded Example 2 (only the plan given)  
> Prove: *the product of two odd integers is odd.* Plan: write each odd integer using the definition (use two different letters), multiply, then rearrange into the form $2(\text{integer}) + 1$.

> [!check]- Answer & Why  
> Let $m = 2j + 1$ and $n = 2k + 1$ (definition of odd).
>
> $$
> mn = (2j+1)(2k+1) = 4jk + 2j + 2k + 1 \quad \text{(distributive property, twice)}
> $$
>
>
>
> $$
> = 2(2jk + j + k) + 1 \quad \text{(factor 2 out of the first three terms)}
> $$
>
> Since $2jk + j + k$ is an integer, $mn$ matches the definition of odd. The planned target form, decided *before* computing, is what guided the factoring step.

> [!question] Unassisted  
> Decide whether this claim is true or false, then prove or disprove it: *"For all numbers $a$ and $b$, $\sqrt{a^2 + b^2} = a + b$."*

> [!check]- Answer & Why  
> **False.** Take $a = 3$ and $b = 4$: $\sqrt{9 + 16} = \sqrt{25} = 5$, but $a + b = 7$. Geometrically, $\sqrt{a^2 + b^2}$ is the hypotenuse of a right triangle with legs $a$ and $b$ (Pythagorean theorem). The rule would say the hypotenuse equals the two legs laid end to end, which is the long way around the corner. Like the $(a+b)^2$ error, it works only when $a = 0$ or $b = 0$ (and, with $\sqrt{\phantom{x}}$, only for non-negative values).

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why one counterexample can disprove a claim about all integers, while one thousand confirming examples cannot prove it.

> [!check]- Answer & Why  
> A claim about all integers is a bundle of infinitely many individual claims, and "all" allows no exceptions. One failing case makes the bundle false. A thousand confirmed cases still leave infinitely many unchecked, and any of them might fail, as $n = 41$ did. Only an argument on a placeholder covers every case at once.

> [!question] 2. Discrimination: definition or consequence?  
> Label each statement as a **definition** or a **consequence**, and say what you would need to prove the consequences.  
> (a) $a^3$ means $a \cdot a \cdot a$.  
> (b) $a^2 \cdot a^3 = a^5$.  
> (c) An integer is odd if it equals $2k + 1$ for some integer $k$.  
> (d) The square of an odd integer is odd.

> [!check]- Answer & Why  
> (a) Definition: an agreement about notation. (c) Definition: an agreement about what "odd" means.  
> (b) Consequence. Unpack it using definition (a): $(a \cdot a)(a \cdot a \cdot a)$ has five factors of $a$, which is $a^5$ by definition.  
> (d) Consequence. Write $(2k+1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, which is odd by definition (c).  
> Test for telling them apart: if asking "why is this true?" has the answer "because we agreed that is what it means," it is a definition.

> [!question] 3. Discrimination: valid counterexample?  
> To refute "If $x > 2$, then $x^2 > 4$," a student offers $x = -3$, noting $(-3)^2 = 9$. Is this a counterexample? Then state the converse of the claim and decide whether the converse is true.

> [!check]- Answer & Why  
> **Not a counterexample.** $-3$ is not greater than 2, so it fails the hypothesis. The original claim is in fact true for every $x > 2$.  
> **Converse:** "If $x^2 > 4$, then $x > 2$." This is **false**, and $x = -3$ *is* a counterexample to the converse: it meets the converse's hypothesis ($9 > 4$) and breaks its conclusion ($-3 > 2$ is false). The same number can be useless against one claim and decisive against its converse.

> [!question] 4. Novel transfer  
> Decide whether each claim is true or false. Prove the true one with a justified line-by-line argument, and disprove the false one with one specific case.  
> (a) For every integer $n$, $n^2 - n$ is even.  
> (b) For all positive numbers $a, b$, $\dfrac{1}{a+b} = \dfrac{1}{a} + \dfrac{1}{b}$.

> [!check]- Answer & Why  
> (a) **True.** $n^2 - n = n(n-1)$ (factor out $n$). The numbers $n - 1$ and $n$ are neighboring integers, so one of them is even. If $n$ is even, $n = 2k$ and the product is $2\big(k(n-1)\big)$. If $n - 1$ is even, $n - 1 = 2k$ and the product is $2(nk)$. Either way the product has the form $2 \times (\text{integer})$, so it is even. This splits the argument into two cases, and each case still uses placeholders.  
> (b) **False.** Take $a = b = 1$: the left side is $\tfrac12$, the right side is $1 + 1 = 2$. Like $(a+b)^2 \ne a^2 + b^2$, this is a "distribute over everything" error. The distributive property is a rule about *multiplication* over addition, and it says nothing about reciprocals or squares.

> [!question] 5. Spiral link (ch00.it02 and ch00.it03)  
> Solve $2(x + 3) = 14$, writing a justification beside every line. Then answer: the solving chain proves "if $2(x+3) = 14$, then $x = 4$." Which direction does checking by substitution prove, and why is it worth doing?

> [!check]- Answer & Why  
> $2x + 6 = 14$ (distributive property, ch00.it02). Then $2x = 8$ (subtract 6 from both sides: inverse operation, equation as balance, ch00.it03). Then $x = 4$ (divide both sides by 2).  
> Substitution, $2(4 + 3) = 2 \cdot 7 = 14$ ✓, proves the **converse**: "if $x = 4$, then $2(x+3) = 14$." For steps that can be undone, like adding, subtracting, or dividing by a non-zero number, the converse comes for free. Some steps cannot be undone. Squaring both sides is one: $x = 3$ gives $x^2 = 9$, but going back from $x^2 = 9$ also allows $-3$. So the substitution check confirms the trip back, which the solving chain alone does not guarantee.

---

### Retention Anchors

**Primitives**

- **Definition:** an agreed meaning, chosen rather than proven (e.g., even means $2k$, and $x^2$ means $x \cdot x$).
- **Consequence:** follows from definitions and accepted rules through a chain of lines, each with a stated reason.
- **General argument:** works on placeholders, so one argument covers every case. Use a new letter for each independent quantity.
- **Counterexample:** one specific case that *meets the hypothesis* and *breaks the conclusion*.
- **If $A$ then $B$:** $A$ is the hypothesis, $B$ the conclusion. The **converse** is "if $B$ then $A$," a separate claim.

**Causal edges**

- "Every" allows no exceptions → one failure is enough to disprove.
- Infinitely many cases → finite checking is never enough → a placeholder argument is needed.
- Finitely many cases → checking all of them is a complete proof.
- Squaring is not reversible ($\pm$) → its converse direction can fail → check by substitution.

**Refuted misconceptions**

- ✗ "It worked for many examples, so it's true." Counterexamples: $n^2 - n + 41$ at $n = 41$, and $2n + 1$ at $n = 4$.
- ✗ "If $A \Rightarrow B$, then $B \Rightarrow A$." Counterexamples: $x^2 = 9$ with $x = -3$, and 9 divisible by 3 but not by 6.
- ✗ "$(a+b)^2 = a^2 + b^2$." Correct form: $a^2 + 2ab + b^2$ (the area model shows the two missing $ab$ rectangles).

## Readiness Gate: Unaided Mixed Practice

## Readiness Gate: Unaided Mixed Practice

Every earlier unit told you which tool to use. This one does not. Here you meet unlabeled problems on a blank page, choose a tool, solve, and verify. It is the last unit of Chapter 0, so it checks that your foundations are ready before Chapter 1 begins.

### Advance Organizer

**Where you are.** You now own a toolbox: equation-solving, geometry, trigonometry, functions and notation. Chapter 1 will ask you to combine these tools in new settings. Combining them only works if you can choose them yourself.

**One-sentence refreshers of the tools you will need:**

| Unit | The tool in one sentence |
| --- | --- |
| ch00.it05 | Two equations with two unknowns have one pair of values that makes both true, found by substitution or elimination. |
| ch00.it07 | Cosine and sine give the horizontal and vertical position of the point at a given angle on the unit circle (radius 1). |
| ch00.it08 | A quadratic equation can be solved by factoring or by the quadratic formula, and the discriminant $b^2 - 4ac$ tells you how many solutions to expect. |
| ch00.it09 | A function is an input-output rule, and composition feeds one rule's output into another, with the order mattering. |
| ch00.it10 | Subscripts name items in a list, and $\Sigma$ means "add up the listed terms." |
| ch00.it11 | You can prove a general claim with symbols, refute one with a counterexample, and the converse of "if P then Q" is "if Q then P." |

**The problem this unit solves.** Understanding a solution when you read it is a different skill from producing one. This unit introduces two skills that close that gap:

- **Method selection:** reading the cues in a problem (what is unknown, how many conditions, what shape the expressions have) and matching them to a tool you already own.
- **Self-checking:** testing your answer against the *original* conditions of the problem, not against your own earlier steps, before you call it finished.

### Entry Prediction

> [!question] Entry Prediction  
> Suppose you read a fully worked solution to $x^2 - 5x + 6 = 0$, and every line made sense. Tomorrow a page shows $x^2 - 4x + 1 = 0$ with no title telling you what kind of problem it is.
>
> Commit to answers before opening the check:
>
> 1. What decision must you make tomorrow that the worked solution never asked of you?
> 2. Will you succeed? Say yes or no, and give one reason.

> [!check]- Answer & Why
>
> 1. **Choosing the method.** In a worked solution, someone else already made the first and most important decision. When you read, you only verify that each line follows from the one before. When you produce, you must look at the bare problem and decide what to do first.
> 2. Whatever you committed to, notice the trap. If you memorized "find two numbers that multiply to 6 and add to $-5$" as a *procedure*, it breaks tomorrow, because $x^2 - 4x + 1$ has no such integer pair. Only someone who chose factoring *because of a cue* knows to switch tools when the cue is missing. [Inference] Most learners overestimate their success here, because reading a correct solution feels the same as knowing it.

### Concrete-to-Abstract Model

**Grounded case.** Two numbers $x$ and $y$ add up to 5, and $x$ is 1 more than $y$. Written as equations:

$$
x + y = 5, \qquad x - y = 1.
$$

Each equation is a line (every point on it is a pair that satisfies that equation). A pair satisfying both conditions must lie on both lines, so it is where they cross.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 290 230" width="380" role="img" aria-label="(svg_diagram) Two lines crossing at the point (3, 2)">  
<title>(svg_diagram) The lines x + y = 5 (solid) and x − y = 1 (dashed) cross at (3, 2)</title>  
<line x1="40" y1="200" x2="255" y2="200" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="200" x2="40" y2="15" stroke="currentColor" stroke-width="1.5" />  
<text x="262" y="204" font-size="12" fill="currentColor">x</text>  
<text x="44" y="14" font-size="12" fill="currentColor">y</text>  
<g font-size="10" fill="currentColor" text-anchor="middle">  
<text x="70" y="214">1</text><text x="100" y="214">2</text><text x="130" y="214">3</text><text x="160" y="214">4</text><text x="190" y="214">5</text><text x="220" y="214">6</text>  
</g>  
<g font-size="10" fill="currentColor" text-anchor="end">  
<text x="35" y="173">1</text><text x="35" y="143">2</text><text x="35" y="113">3</text><text x="35" y="83">4</text><text x="35" y="53">5</text>  
</g>  
<line x1="40" y1="50" x2="190" y2="200" stroke="currentColor" stroke-width="2" />  
<line x1="70" y1="200" x2="220" y2="50" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="130" cy="140" r="4" fill="currentColor" />  
<text x="142" y="168" font-size="12" fill="currentColor">(3, 2)</text>  
<text x="52" y="40" font-size="11" fill="currentColor">x + y = 5</text>  
<text x="226" y="46" font-size="11" fill="currentColor">x − y = 1</text>  
</svg>

**Solving it.** Adding the two equations cancels $y$: $2x = 6$, so $x = 3$, and then $y = 2$.

**Checking it.** Substitute into the **original** equations, not into your derived line $2x = 6$:

- $3 + 2 = 5$ ✓
- $3 - 2 = 1$ ✓

**Choosing the method.** The diagram below is the decision structure for this chapter's tools. Each branch starts from something you can *see* in the problem.

```mermaid
flowchart TD
  A[Read the problem - what is unknown and what is given] --> B{What shape is it}
  B -->|Two equations and two unknowns| C{Is one unknown already alone or has coefficient 1}
  C -->|Yes| D[Substitution]
  C -->|No| E[Elimination - add or subtract to cancel one unknown]
  B -->|One unknown with a squared term| F[Compute the discriminant first]
  F -->|Negative| G[No solution among the numbers you know]
  F -->|Zero or positive| H{Do integer factors fit}
  H -->|Yes| I[Factor then zero-product property]
  H -->|No or unsure| J[Quadratic formula]
  B -->|Two points and how far apart| K[Pythagorean theorem]
  B -->|Angle given and position wanted| L[Cosine and sine key values]
  B -->|One rule feeding another| M[Composition - inside rule first]
  B -->|A claim of the form if P then Q| N{Do you think it is true}
  N -->|Probably false| O[Search for a counterexample]
  N -->|Probably true| P[General argument with symbols]
  D --> Q[Check in the ORIGINAL conditions]
  E --> Q
  G --> Q
  I --> Q
  J --> Q
  K --> Q
  L --> Q
  M --> Q
  O --> Q
  P --> Q
```

**The invariant.** A solution is a thing that satisfies *every original condition*. The self-check tests exactly that, and nothing in your own working can substitute for it.

### Worked -> Faded Practice + Misconception Repair

**Worked example (every decision shown).** Problem as it appears on the page: *Find all $x$ with $x^2 - 5x + 6 = 0$.*

1. **Read the cues.** There is one unknown, it appears squared, and one side is 0. *Why this matters:* that combination is the signature of a quadratic, so the quadratic toolkit applies.
2. **Predict before solving.** The discriminant is $(-5)^2 - 4(1)(6) = 25 - 24 = 1$. *Why:* a positive discriminant promises exactly two different solutions. Now you have something to check against later.
3. **Choose between factoring and the formula.** Look for two integers that multiply to $6$ and add to $-5$. The pair $-2$ and $-3$ works. *Why:* when such a pair exists, factoring is the shortest route.
4. **Solve.** $(x-2)(x-3) = 0$. By the zero-product property, $x = 2$ or $x = 3$.
5. **Self-check, three ways.**
   - *Original equation:* $2^2 - 10 + 6 = 0$ ✓ and $3^2 - 15 + 6 = 0$ ✓.
   - *Count:* two solutions, as the discriminant predicted ✓.
   - *Second route:* the formula gives $x = \frac{5 \pm 1}{2} = 3$ or $2$ ✓.

**Faded step (you finish it).**

> [!question] Faded Practice  
> Find all $x$ with $x^2 - 4x + 1 = 0$. The first step is done for you:
>
> 1. *Cues:* one unknown, squared, equal to 0, so this is a quadratic. ✔
> 2. Compute the discriminant. How many solutions should you expect?
> 3. Does an integer pair multiply to $1$ and add to $-4$? Based on that, which method do you use?
> 4. Solve.
> 5. Check one solution by substituting it into the original equation.

> [!check]- Answer & Why  
> 2. $(-4)^2 - 4(1)(1) = 16 - 4 = 12 > 0$, so expect **two** different solutions.  
> 3. The only integer pairs multiplying to $1$ are $1 \cdot 1$ and $(-1)(-1)$, which add to $2$ and $-2$, never $-4$. Factoring with integers fails, so use the **quadratic formula**.  
> 4. $x = \frac{4 \pm \sqrt{12}}{2} = \frac{4 \pm 2\sqrt{3}}{2} = 2 \pm \sqrt{3}$.  
> 5. For $x = 2 + \sqrt{3}$: $x^2 = 7 + 4\sqrt{3}$, and $-4x = -8 - 4\sqrt{3}$. So $x^2 - 4x + 1 = (7 + 4\sqrt{3}) + (-8 - 4\sqrt{3}) + 1 = 0$ ✓.
>
> *Why this is the point of the exercise:* the move that worked in the example (factoring) was wrong here, and only the cue check in step 3 told you so.

**Misconception repair.**

> [!warning] Misconception: "If I can follow a worked solution, I can produce it myself."  
> **Refutation.** A worked solution presents the steps *after* the method has been chosen and the dead ends removed. Reading it exercises only one skill, checking that each line follows from the last. Producing it also requires choosing the first move from cues alone, and abandoning a move that fails, as factoring did above.
>
> [Inference] The reason this misconception persists is that following a correct argument feels fluent, and fluency is easy to mistake for ability. This is a reasoned explanation, not a measurement of your own performance. The reliable test is the one this unit applies: close the page and try.

### Exit Check (Production & Transfer)

> [!question] Exit Check, Part 1: Causal Explanation  
> In the grounded case, you verified $x = 3, y = 2$ by substituting into $x + y = 5$ and $x - y = 1$ rather than into $2x = 6$. Explain why checking against the original equations catches mistakes that checking against your latest line would miss.

> [!check]- Answer & Why  
> Your latest line was *produced by your own steps*. If an earlier step contained an error, such as a sign slip when adding, every later line inherits it, and the final line will still look consistent with the earlier ones. The original equations are the only fixed record of what the problem demands. A candidate that satisfies them is correct regardless of how you found it. A candidate that fails them is wrong no matter how clean the working looked.

> [!question] Exit Check, Part 2: Unaided Mixed Practice  
> Four unlabeled problems. Close the page above, pick a method for each, solve, and run at least one self-check. Write one sentence per problem naming the cue that made you choose your method.
>
> 1. Find all $x$ with $x^2 + 2x + 5 = 0$.
> 2. Find $x$ and $y$ if $2x + 3y = 12$ and $y = x - 1$.
> 3. How far apart are the points $P(-1, 3)$ and $Q(5, -5)$?
> 4. True or false: "If a whole number is even, then it is a multiple of 4." If false, say so with evidence, then state the converse and decide whether the converse is true.

> [!check]- Answer & Why
>
> 1. **Cue:** squared unknown equal to 0. The discriminant is $2^2 - 4(1)(5) = 4 - 20 = -16 < 0$, so **no solution among the numbers you know**. Trying to factor first would waste time. The negative discriminant is the self-check, because it tells you not to expect an answer.
> 2. **Cue:** $y$ is already alone in one equation, so use substitution. Then $2x + 3(x - 1) = 12$ gives $5x - 3 = 12$, so $x = 3$ and $y = 2$. *Check in both originals:* $6 + 6 = 12$ ✓ and $2 = 3 - 1$ ✓.
> 3. **Cue:** two points and a distance wanted, so the Pythagorean theorem applies. The horizontal gap is $|5 - (-1)| = 6$ and the vertical gap is $|-5 - 3| = 8$. Then $\sqrt{6^2 + 8^2} = \sqrt{100} = 10$. *Sanity check:* the distance is positive, and it exceeds each gap, as a hypotenuse must.
> 4. **Cue:** a claim of the form "if P then Q." The statement is **false**, and the counterexample is $2$: it is even but not a multiple of 4. The converse, "if a whole number is a multiple of 4, then it is even," is **true**. A general argument with symbols: a multiple of 4 is $4k = 2(2k)$, which is even. *Lesson:* a statement and its converse can have different truth values.

### Retention Anchors

**Core primitives**

- **Method selection:** read the cues (number of unknowns, number of conditions, the shape of the expressions) and match them to a tool you own.
- **Self-checking:** test the answer against the *original* conditions, then against any prediction you made, ideally by a second route.

**Causal edges**

- Reading a solution does not make the choice of method, so it cannot train the choice. Only attempting unlabeled problems does.
- The discriminant, computed *before* solving, turns the check from "does this look right?" into "does this match what I predicted?"
- Checking against the original problem catches errors that checking against your own working cannot, because the working inherits its own mistakes.

**Boundary conditions**

- A tool that worked on a previous problem can fail on the next one (factoring on $x^2 - 4x + 1$), so cues must be re-read each time.
- A negative discriminant means "no solution among the numbers you know," not "you made an error."
- A counterexample refutes an "if-then" claim, but examples alone never prove one. Proof needs a general argument with symbols.
- Next: Chapter 1, Unit 1 (ch01.it01) begins from pictures of movement, using the same habit of deciding what you are looking at before you reach for a tool.

## Chapter 0 Synthesis: Foundations: Algebra, Geometry, and Reasoning

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U1["Signed numbers and fractions<br/>sign rules, order of operations"]
    U2["Variables, powers, distribution<br/>simplifying never changes value"]
    U3["One linear equation<br/>same operation to both sides"]
    U4["Points, axes, lines<br/>a line is the set of all solutions"]
    U5["Two equations, two unknowns<br/>a solution lies on both lines"]
    U6["Area, square roots, Pythagoras<br/>distance between two points"]
    U7["Angles, cosine, sine<br/>signed coordinates on the unit circle"]
    U8["Quadratic equations<br/>zero-product and discriminant"]
    U9["Functions and composition<br/>the inside function runs first"]
    U10["Subscripts and summation<br/>row then column, then add"]
    U11["Examples to derivations<br/>general argument vs counterexample"]
    U12["Readiness gate<br/>choose a method, check the original"]
    CH1["Chapter 1<br/>pictures of movement"]

    U1 -->|"sign and fraction habits"| U2
    U2 -->|"distribute and combine first"| U3
    U3 -->|"each solution becomes a point"| U4
    U4 -->|"overlap of two solution sets"| U5
    U4 -->|"grid steps become triangle legs"| U6
    U1 -->|"squares of negatives are positive"| U6
    U6 -->|"radius 1 forces cos squared plus sin squared equals 1"| U7
    U2 -->|"expanding a bracket squared"| U8
    U3 -->|"balance both sides, get 0 alone"| U8
    U6 -->|"square roots give plus or minus"| U8
    U2 -->|"substitute expressions into rules"| U9
    U2 -->|"label low vs power high; factor out of a sum"| U10
    U4 -->|"across-first vs down-first clash"| U10
    U2 -->|"a plus b squared trap refuted"| U11
    U8 -->|"squaring is not reversible"| U11
    U5 --> U12
    U7 --> U12
    U8 --> U12
    U9 --> U12
    U10 --> U12
    U11 --> U12
    U12 --> CH1
    U5 -->|"systems of equations"| CH1
    U7 -->|"direction as a pair of numbers"| CH1
    U10 -->|"grids of entries"| CH1
```

The chapter has one spine and two branches. The spine runs from arithmetic to algebra to equations to pictures of equations: *an equation's line is the set of all pairs that satisfy it*, and solving a system means finding where those sets overlap. The geometry branch turns grid steps into right-triangle legs, which gives distance, and distance 1 from the origin gives cosine and sine. The reasoning branch (functions, subscripts, derivations) supplies the language Chapter 1 will use: a rule acting on an input, a labeled grid of numbers, and the habit of proving rather than trusting examples.

### Side-by-Side Discrimination Table

| Looks like… | …but differs from | How to tell them apart | Failure mode if confused |
| --- | --- | --- | --- |
| $-3^2 = -9$ | $(-3)^2 = 9$ | Do parentheses wrap the minus? Only then is the minus squared. | In the discriminant with $b=-7$, writing $-7^2=-49$ instead of $(-7)^2 = 49$. |
| $x_2$ (a label) | $x^2$ (a power) | Low means a name, high means repeated multiplication. | Multiplying $x_2$ by itself, or treating $x^2$ as "the second $x$". |
| Point $(x, y)$ | Entry $a_{ij}$ | A point goes **across** first. An entry goes **down** to row $i$ first. | Reading $a_{23}$ as "column 2, row 3". |
| $a(b + c) = ab + ac$ and $(ab)^n = a^n b^n$ | $(a + b)^n \ne a^n + b^n$ | Multiplication spreads over addition. Powers spread over multiplication, **not** over addition. | Dropping the $2ab$ cross term when squaring a bracket. |
| Substitution | Elimination | An unknown already alone means substitute it into the **other** equation. Otherwise scale until one unknown has opposite amounts, then add. | Substituting back into the equation the expression came from gives $0 = 0$ and no information. |
| $0 = 0$ | $0 =$ nonzero (e.g. $0 = 4$) | Both lose the unknowns. A true leftover means the same line (infinitely many solutions). A false one means parallel lines (none). | Calling $0 = 4$ a mistake instead of the answer "no solution". |
| Factoring + zero-product | Discriminant / quadratic formula | Use factoring when the product side equals $0$ **and** a whole-number pair works. Use the discriminant when the pair hunt stalls or the leading number is not $1$. | Using $(x-2)(x-3) = 6$ as "a factor equals 6", or concluding "no solution" because factoring failed. |
| Linear equation (one root) | Quadratic equation (up to two roots) | Is the highest power $x$ or $x^2$? | Dividing both sides by $x$ and losing $x = 0$. |
| $f(g(x))$ | $g(f(x))$ | Read from the inside out: the innermost function runs first. | Running the function that is *written* first, which usually changes the answer. |
| $f(x)$, function notation | $f \cdot x$, multiplication | $f$ names a rule, not a number. | "Distributing" $f$ over $x + 1$. |
| Triangle side lengths | $\cos\theta$, $\sin\theta$ | Lengths are never negative. Cosine and sine are signed coordinates, and the sides have lengths $\lvert\cos\theta\rvert$ and $\lvert\sin\theta\rvert$. | Dropping minus signs for tips outside the first region. |
| $\sqrt{a^2} = \lvert a\rvert$ | Solving $x^2 = a^2$ gives $x = \pm a$ | The $\sqrt{\ }$ symbol returns one non-negative number. *Solving* has to undo squaring in both directions. | Losing the negative root. |
| $\sum_j a_{2j}$ | $\sum_i a_{i2}$ | The slot that moves sets the direction: a moving second slot walks **across** row 2, a moving first slot walks **down** column 2. | Adding the wrong line of the grid. |
| Many examples that agree | A proof / one counterexample | "Every" over infinitely many cases needs a placeholder argument. One case that meets the hypothesis and breaks the conclusion disproves it. | Trusting $n^2 - n + 41$ until $n = 41$. |
| If $A$ then $B$ | Its converse, if $B$ then $A$ | Swap hypothesis and conclusion and test the result as a **separate** claim. | "$x = 3 \Rightarrow x^2 = 9$, so $x^2 = 9 \Rightarrow x = 3$", which forgets $x = -3$. |

### Interleaved Practice Set

> [!question] Problem 1: Where the Lines Cross, and How Far Away  
> Two lines are given by $x + y = 5$ and $2x - y = 1$.
>
> (a) Before solving, find two points on each line and predict whether the lines meet in 0, 1, or infinitely many points.  
> (b) Find the intersection point $P$.  
> (c) Find the distance from $P$ to the point $Q = (-1, -1)$.

> [!check]- Answer & Why  
> **(a)** $x + y = 5$ passes through $(0, 5)$ and $(5, 0)$. $2x - y = 1$ passes through $(0, -1)$ and $(1, 1)$. One line falls from left to right and the other rises, so they cross. **Prediction: exactly one point.**
>
> **(b)** No unknown is alone, but the $y$ amounts are already opposite ($+y$ and $-y$), so add the equations:
>
> $$
> 3x = 6 \quad\Rightarrow\quad x = 2.
> $$
>
> Substituting into $x + y = 5$ gives $y = 3$, so $P = (2, 3)$. Check **both** originals: $2 + 3 = 5$ ✓ and $2(2) - 3 = 1$ ✓.
>
> **(c)** The legs are $2 - (-1) = 3$ and $3 - (-1) = 4$. Subtracting a negative means adding.
>
> $$
> PQ = \sqrt{3^2 + 4^2} = \sqrt{25} = 5.
> $$
>
> **Why this blends units:** systems (*Two Equations*), the meaning of a point (*Points, Axes, Lines*), sign rules (*Signed Numbers*), and the distance formula (*Pythagoras*). The most common slip is computing $2 - (-1) = 1$, which gives the wrong leg.

> [!question] Problem 2: Composition Meets a Quadratic  
> Let $f(x) = x^2 - 5x$ and $g(x) = x + 1$.
>
> (a) Write $f(g(x))$ in simplified form.  
> (b) Solve $f(g(x)) = 6$, and check every root.  
> (c) Without fully solving, say how many real solutions $g(f(x)) = 6$ has.

> [!check]- Answer & Why  
> **(a)** The inside runs first, so $f$ receives $x + 1$ as its input:
>
> $$
> f(x+1) = (x+1)^2 - 5(x+1) = x^2 + 2x + 1 - 5x - 5 = x^2 - 3x - 4.
> $$
>
> There are two traps here. $(x+1)^2$ is **not** $x^2 + 1$, and the $-5$ must reach **both** terms in the bracket.
>
> **(b)** Get $0$ on one side first: $x^2 - 3x - 10 = 0$. The pair with product $-10$ and sum $-3$ is $-5$ and $2$:
>
> $$
> (x - 5)(x + 2) = 0 \quad\Rightarrow\quad x = 5 \text{ or } x = -2.
> $$
>
> Check in the **original** composition. For $x = 5$: $g(5) = 6$, and $f(6) = 36 - 30 = 6$ ✓. For $x = -2$: $g(-2) = -1$, and $f(-1) = 1 + 5 = 6$ ✓.
>
> **(c)** $g(f(x)) = x^2 - 5x + 1$, so the equation becomes $x^2 - 5x - 5 = 0$. The discriminant is $(-5)^2 - 4(1)(-5) = 25 + 20 = 45 > 0$, so there are **two real roots**. They are $x = \frac{5 \pm \sqrt{45}}{2}$, which are not whole numbers, so factoring would have stalled.
>
> **Why this blends units:** composition order (*Functions*), expanding brackets (*Distribution*), zero-product and the discriminant (*Quadratics*), and checking in the original (*Readiness Gate*). Parts (b) and (c) have different answers, which is concrete evidence that order matters.

> [!question] Problem 3: Reading a Grid of Fractions
>
> $$
> A = \begin{pmatrix} \tfrac12 & -\tfrac13 & 2 \\[4pt] -\tfrac34 & \tfrac56 & -1 \end{pmatrix}
> $$
>
> (a) What is the size of $A$? What are $a_{23}$ and $a_{32}$?  
> (b) Compute $\displaystyle\sum_{j=1}^{3} a_{2j}$ and $\displaystyle\sum_{i=1}^{2} a_{i2}$.  
> (c) Compute $\displaystyle\sum_{j=1}^{3} 6a_{1j}$ two ways.

> [!check]- Answer & Why  
> **(a)** $A$ has 2 rows and 3 columns, so it is $2 \times 3$. For $a_{23}$, go down to row 2, then across to column 3: $a_{23} = -1$. $a_{32}$ **does not exist**, because there is no row 3. Swapping subscripts can point outside the grid.
>
> **(b)** The moving index $j$ is in the column slot, so the first sum walks **across row 2**. Use the common bottom 12:
>
> $$
> -\tfrac34 + \tfrac56 - 1 = -\tfrac{9}{12} + \tfrac{10}{12} - \tfrac{12}{12} = -\tfrac{11}{12}.
> $$
>
> The moving index $i$ is in the row slot, so the second sum walks **down column 2**:
>
> $$
> -\tfrac13 + \tfrac56 = -\tfrac26 + \tfrac56 = \tfrac36 = \tfrac12.
> $$
>
> **(c)** Term by term: $6 \cdot \tfrac12 + 6 \cdot (-\tfrac13) + 6 \cdot 2 = 3 - 2 + 12 = 13$. Pulling the factor out first: $6\left(\tfrac12 - \tfrac13 + 2\right) = 6 \cdot \tfrac{13}{6} = 13$. The two routes agree, which is distribution run backwards.
>
> **Why this blends units:** subscripts and summation, fraction addition with a common bottom (*Signed Numbers and Fractions*), and distribution. A frequent error is adding $\tfrac12 + \tfrac13$ as $\tfrac25$, or walking the wrong direction through the grid.

> [!question] Problem 4: A Tidy-Looking Wrong Argument  
> A student is told that $\cos\theta = \tfrac12$ for some angle $\theta$ between $0^\circ$ and $360^\circ$, and writes:
>
> "$(\sin\theta)^2 = 1 - \left(\tfrac12\right)^2 = \tfrac34$, so $\sin\theta = \sqrt{\tfrac34} = \tfrac{\sqrt3}{2}$. Since $\cos 60^\circ = \tfrac12$, it follows that if $\cos\theta = \tfrac12$, then $\theta = 60^\circ$."
>
> (a) Find the algebra flaw. (b) Find the logic flaw and give a counterexample. (c) List every possible tip $(\cos\theta, \sin\theta)$.

> [!check]- Answer & Why  
> **(a)** Solving $(\sin\theta)^2 = \tfrac34$ undoes squaring, which is not reversible, so $\sin\theta = \pm\tfrac{\sqrt3}{2}$. The $\sqrt{\ }$ symbol alone gives only the non-negative value.
>
> **(b)** The true statement is "if $\theta = 60^\circ$, then $\cos\theta = \tfrac12$". The student used its **converse**, which is a separate claim. Counterexample: $\theta = 300^\circ$. Its tip is the mirror of the $60^\circ$ tip across the across-axis, so only the up-coordinate flips sign: $\left(\tfrac12, -\tfrac{\sqrt3}{2}\right)$. It meets the hypothesis ($\cos\theta = \tfrac12$) and breaks the conclusion ($\theta \ne 60^\circ$).
>
> **(c)** The tips are $\left(\tfrac12, \tfrac{\sqrt3}{2}\right)$ at $60^\circ$ and $\left(\tfrac12, -\tfrac{\sqrt3}{2}\right)$ at $300^\circ$. Check the second: $\tfrac14 + \tfrac34 = 1$ ✓, so it is on the unit circle.
>
> **Why this blends units:** the unit-circle identity and signed coordinates (*Angles*), square roots giving $\pm$ (*Pythagoras*, *Quadratics*), and converse vs. counterexample (*Derivations*). The argument fails at exactly the point where sign information was thrown away.

### Novel Transfer Challenge

> [!question] The Rover and the Sensor Ring  
> A sensor sits at the origin of a grid in which both axes use the same unit. It detects anything **exactly 5 units** away, which forms a ring. A rover drives along the line $y = x + 1$, moving in the direction of increasing $x$. Nobody has taught you how a line meets a ring, so build the method from tools you already own.
>
> (a) Write the condition "the point $(x, y)$ is 5 units from the origin" as an equation. Is its picture a straight line?  
> (b) Combine it with the rover's path into one equation in $x$. Before solving, predict how many times the rover touches the ring.  
> (c) Find the contact points, check them, and say which point is the entry and which is the exit.  
> (d) How far does the rover travel inside the ring?  
> (e) Shrink the entry point's coordinates by a factor of 5. Show that the result lies on the unit circle, give $\cos\theta$ and $\sin\theta$ for its direction, and name the region it lies in.  
> (f) A second rover drives along $y = x + 10$. Will the sensor ever detect it?

> [!check]- Answer & Why  
> **(a)** The distance formula gives $\sqrt{x^2 + y^2} = 5$, so $x^2 + y^2 = 25$. This is **not** a straight line, because $x$ and $y$ are squared. (The boundary condition from *Points, Axes, Lines* applies, and the picture is a circle.)
>
> **(b)** The rover's equation already has $y$ alone, so substitute it:
>
> $$
> x^2 + (x + 1)^2 = 25 \;\Rightarrow\; 2x^2 + 2x + 1 = 25 \;\Rightarrow\; 2x^2 + 2x - 24 = 0 \;\Rightarrow\; x^2 + x - 12 = 0.
> $$
>
> Divide **every** term by 2. The discriminant is $1^2 - 4(1)(-12) = 49 > 0$. **Prediction: two contact points.**
>
> **(c)** $(x + 4)(x - 3) = 0$, so $x = -4$ or $x = 3$. Using $y = x + 1$ gives the points $(-4, -3)$ and $(3, 4)$. Check **both** original conditions. For $(-4,-3)$: $16 + 9 = 25$ ✓ and $-3 = -4 + 1$ ✓. For $(3, 4)$: $9 + 16 = 25$ ✓ and $4 = 3 + 1$ ✓. Since $x$ increases along the route, the rover **enters at $(-4, -3)$ and exits at $(3, 4)$**.
>
> **(d)** The legs are $3 - (-4) = 7$ and $4 - (-3) = 7$, so the distance is $\sqrt{49 + 49} = \sqrt{98} \approx 9.9$ units.
>
> **(e)** The shrunk point is $\left(-\tfrac45, -\tfrac35\right)$, and $\tfrac{16}{25} + \tfrac{9}{25} = 1$ ✓. Here is a general argument for why shrinking works: if $x^2 + y^2 = 25$, then $\left(\tfrac{x}{5}\right)^2 + \left(\tfrac{y}{5}\right)^2 = \tfrac{25}{25} = 1$. So $\cos\theta = -\tfrac45$ and $\sin\theta = -\tfrac35$. Both are negative, so the direction lies in the region between $180^\circ$ and $270^\circ$, down and to the left of the sensor.
>
> **(f)** $x^2 + (x + 10)^2 = 25$ becomes $2x^2 + 20x + 75 = 0$, whose discriminant is $400 - 600 = -200 < 0$. There are **no real contact points**, so this path misses the ring entirely. The negative discriminant is the answer, not a mistake.
>
> **Why this is synthesis:** a new question ("line meets ring") is answered by chaining tools that were each learned separately:
>
> - the distance formula turns a geometric condition into an equation;
> - substitution, from systems, merges the two conditions into one;
> - the bracket expansion $(x+1)^2 \ne x^2 + 1$ comes from *Distribution*;
> - the discriminant predicts the outcome before any solving happens;
> - the ordered-pair answers are checked against both originals;
> - a short placeholder argument shows why scaling lands on the unit circle;
> - signed cosine and sine give the direction.
>
> This is the Readiness Gate habit in action: read the cues, pick the tool, predict, and then confirm.


# Vectors: Arrows First, Numbers Second

## Vectors as Movements

## Vectors as Movements

### Advance Organizer

**Where this fits.** This course runs from arrows to numbers to operations to matrices to eigen-decomposition. This unit lays the first brick: what a *vector* is, and how one arrow and one pair of numbers can describe the same thing.

**The problem it solves.** How do you describe a movement so that two people (or a computer) agree on it, no matter where each starts?

**Prerequisites, checked before we begin:**

| Needed skill | One-sentence refresher |
| --- | --- |
| Points, axes, ordered pairs (ch00.it04) | A point $(x, y)$ sits $x$ steps right of the origin (left if negative) and $y$ steps up (down if negative). |
| Unaided signed arithmetic (ch00.it12) | You can subtract signed numbers, such as $2 - 5$, without help. |

> [!question] Prerequisite Check  
> Compute $2 - 5$ and $-3 - (-7)$.

> [!check]- Answer & Why  
> $2 - 5 = -3$ and $-3 - (-7) = -3 + 7 = 4$. Subtracting a negative number turns into adding its positive. This unit's main skill is "end minus start", so if either answer felt shaky, revisit signed-number subtraction first.

**New terms, defined as we go:**

- **Displacement:** the net change from where you start to where you finish, ignoring the route taken.
- **Tail and tip:** the starting end and the arrowhead end of an arrow.

---

> [!question] Entry Prediction  
> Alex starts at home and walks 3 blocks east, then 2 blocks north. Maya starts at the library, which is a different spot, and also walks 3 blocks east, then 2 blocks north. Did Alex and Maya make the **same movement** or **different movements**? Commit to an answer before reading on.

> [!check]- Answer & Why  
> They made the **same movement**. Their starting places and ending places differ, but the instruction "3 east, 2 north" is identical. A movement is defined by how far you shift in each direction, not by where you begin. The rest of this unit makes that precise.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Three people walk on a city grid. Each makes the same walk: **3 blocks right, 2 blocks up**.

| Walker | Start (tail) | Walk | End (tip) |
| --- | --- | --- | --- |
| Alex | $(0, 0)$ | 3 right, 2 up | $(3, 2)$ |
| Maya | $(1, 3)$ | 3 right, 2 up | $(4, 5)$ |
| Sam | $(4, 0)$ | 3 right, 2 up | $(7, 2)$ |

#### Stage 2: Representational diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 280" role="img" aria-label="(svg_diagram) Three arrows with different tails, all showing 3 right and 2 up" width="380" height="280">  
 <title>(svg_diagram) Three arrows with different tails, all showing the same movement: 3 right, 2 up</title>  
 <rect x="40" y="40" width="320" height="200" fill="url(#g)" stroke="currentColor" stroke-opacity="0.15" />  
 <line x1="40" y1="240" x2="365" y2="240" stroke="currentColor" />  
 <line x1="40" y1="240" x2="40" y2="30" stroke="currentColor" />  
 <g font-size="11" fill="currentColor" text-anchor="middle" font-family="sans-serif">  
 <text x="40" y="256">0</text><text x="80" y="256">1</text><text x="120" y="256">2</text>  
 <text x="160" y="256">3</text><text x="200" y="256">4</text><text x="240" y="256">5</text>  
 <text x="280" y="256">6</text><text x="320" y="256">7</text><text x="360" y="256">8</text>  
 <text x="368" y="236" text-anchor="start">x</text>  
 <text x="46" y="28" text-anchor="start">y</text>  
 </g>  
 <g font-size="11" fill="currentColor" text-anchor="end" font-family="sans-serif">  
 <text x="30" y="204">1</text><text x="30" y="164">2</text>  
 <text x="30" y="124">3</text><text x="30" y="84">4</text><text x="30" y="44">5</text>  
 </g>  
 <g stroke="`#1f6feb`" stroke-width="2.5" marker-end="url(#ah)">  
 <line x1="40" y1="240" x2="158" y2="162" />  
 <line x1="80" y1="120" x2="198" y2="42" />  
 <line x1="200" y1="240" x2="318" y2="162" />  
 </g>  
 <g fill="`#1f6feb`">  
 <circle cx="40" cy="240" r="3" /><circle cx="80" cy="120" r="3" /><circle cx="200" cy="240" r="3" />  
 </g>  
 <g font-size="11" fill="currentColor" font-family="sans-serif">  
 <text x="108" y="214">Alex</text>  
 <text x="148" y="94">Maya</text>  
 <text x="268" y="214">Sam</text>  
 <text x="166" y="156">(3,2)</text>  
 <text x="206" y="48">(4,5)</text>  
 <text x="326" y="164">(7,2)</text>  
 <text x="48" y="116" text-anchor="start">tail (1,3)</text>  
 <text x="206" y="232">tail (4,0)</text>  
 <text x="200" y="18" text-anchor="middle">Same movement: 3 right, 2 up</text>  
 </g>  
</svg>

The three arrows sit in different places, but each is the other two slid sideways without turning.

#### Stage 3: Abstract rule

A **vector** (in this unit) is a displacement, a movement from one place to another. It is drawn as an arrow and described by two numbers called its **components**:

- **First component:** the horizontal change. Right is positive, left is negative.
- **Second component:** the vertical change. Up is positive, down is negative.

We write the components stacked in a column, so they are not confused with a point:

$$
\vec{v} = \begin{pmatrix} a \\ b \end{pmatrix}
$$

The two directions of conversion are:

```mermaid
flowchart LR
  A["Arrow: a tail point and a tip point"] -- "tip minus tail, one coordinate at a time" --> B["Components: a, b"]
  B -- "from ANY chosen tail, move a across and b up" --> C["Arrow drawn at that tail"]
```

In symbols, with tail $(x_0, y_0)$ and tip $(x_1, y_1)$:

$$
a = x_1 - x_0, \qquad b = y_1 - y_0
$$

**Vector equality (the definition):** two vectors are equal exactly when their first components match **and** their second components match.

$$
\begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} c \\ d \end{pmatrix} \iff a = c \text{ and } b = d
$$

Notice that the tail is not part of the definition. Where the arrow starts is a drawing choice.

---

#### Worked Example 1: Draw an arrow from its components

**Task:** Draw $\begin{pmatrix} -2 \quad  3 \end{pmatrix}$ with its tail at $(1, 1)$.

1. **Read the first component, $-2$.** It is negative, so the movement is 2 units *left*. From $x = 1$ we land at $x = 1 + (-2) = -1$.
2. **Read the second component, $3$.** It is positive, so the movement is 3 units *up*. From $y = 1$ we land at $y = 1 + 3 = 4$.
3. **The tip is $(-1, 4)$.** Draw the arrow from $(1, 1)$ to $(-1, 4)$.
4. **Check by substitution:** tip minus tail is $(-1 - 1,\ 4 - 1) = (-2,\ 3)$. ✓

#### Worked Example 2: Recover components from an arrow

**Task:** An arrow has tail $(2, 5)$ and tip $(6, 3)$. Find its components.

1. **Horizontal change:** $6 - 2 = 4$. The arrow goes 4 right, so $a = 4$.
2. **Vertical change:** $3 - 5 = -2$. The arrow goes 2 down, so $b = -2$.
3. **Result:** $\begin{pmatrix} 4 \quad  -2 \end{pmatrix}$.
4. **Why "tip minus tail":** you always compute *where you ended minus where you started*, which is the change.
5. **Sanity check:** the tip is to the right of and below the tail, so a positive first component and a negative second component make sense. ✓

#### Faded Example 1: Recover components (negatives involved)

> [!question] Your turn, with the first step shown  
> An arrow has tail $(4, -1)$ and tip $(-2, 3)$.  
> **Step 1 (given):** The first component is tip $x$ minus tail $x$.  
> **Step 2:** Compute the first component, $-2 - 4$.  
> **Step 3:** Compute the second component, $3 - (-1)$.  
> **Step 4:** Write the vector and check that the tip is where the components say it should be.

> [!check]- Answer & Why  
> First component: $-2 - 4 = -6$ (6 units left). Second component: $3 - (-1) = 3 + 1 = 4$ (4 units up). The vector is $\begin{pmatrix} -6 \quad  4 \end{pmatrix}$.  
> Check: starting at $(4, -1)$, moving $-6$ in $x$ gives $-2$, and moving $4$ in $y$ gives $3$, which is the tip $(-2, 3)$. ✓  
> Subtracting a negative number (the $-1$) is where errors hide, which is why this example includes one.

#### Faded Example 2: Recover the tail

> [!question] Your turn, with less support  
> A vector $\begin{pmatrix} 3 \quad  -1 \end{pmatrix}$ is drawn so that its **tip** is at $(5, 2)$. Where is its tail? Hint: the vector says how far the tail was moved to reach the tip. Check your answer by substitution.

> [!check]- Answer & Why  
> Going from tail to tip, $x$ increased by 3 and $y$ changed by $-1$. Undo that from the tip: tail $x = 5 - 3 = 2$, tail $y = 2 - (-1) = 3$. The tail is $(2, 3)$.  
> Check: $(2 + 3,\ 3 + (-1)) = (5, 2)$ ✓.  
> This works because "tip minus tail equals components" can be rearranged (one equation, inverse operation) to "tail equals tip minus components".

---

### First-Principles Mechanism & Misconceptions

**Why the tail does not matter.** Each component records a *change*: how much $x$ changed and how much $y$ changed. A change is the difference of two coordinates, such as $x_1 - x_0$. If we shift both the tail and the tip right by the same amount, $x_1$ and $x_0$ both grow by that amount, so their difference does not move. The same holds vertically. So sliding an arrow without turning it cannot change its components.

**Boundary conditions.**

- **Order matters.** $\begin{pmatrix} 3 \quad  2 \end{pmatrix}$ means 3 across and 2 up, and $\begin{pmatrix} 2 \quad  3 \end{pmatrix}$ means 2 across and 3 up. They are different vectors.
- **Direction of subtraction matters.** Tail minus tip gives numbers that describe the trip *backwards*. For Example 2 it would give $\begin{pmatrix} -4 \quad  2 \end{pmatrix}$.
- **Zero is allowed.** $\begin{pmatrix} 0 \quad  0 \end{pmatrix}$ means no movement (tail and tip coincide), and $\begin{pmatrix} 0 \quad  5 \end{pmatrix}$ is a purely vertical movement.

#### Misconception 1: "The same arrow drawn from a different start is a different vector."

[Inference] Learners often think this, because the arrows sit in different places on the page.

> [!question] Predict  
> Alex's arrow runs from $(0, 0)$ to $(3, 2)$. Maya's runs from $(1, 3)$ to $(4, 5)$. Predict: are these the same vector or different vectors? Then test your prediction by computing tip minus tail for each.

> [!check]- Answer & Why  
> **Refute.** Alex: $(3 - 0,\ 2 - 0) = (3, 2)$. Maya: $(4 - 1,\ 5 - 3) = (3, 2)$. The components are identical, so by the definition of equality the vectors are **equal**.  
> **Repair.** The starting point is a choice about where to draw the arrow, not part of the vector. "Go 3 east and 2 north" is a valid instruction from any corner of the city.

#### Misconception 2: "A vector is a location rather than a movement."

[Inference] This confusion is common because points and vectors are both written with two numbers.

> [!question] Predict  
> Sam's arrow has components $\begin{pmatrix} 3 \quad  2 \end{pmatrix}$ and tip $(7, 2)$. Predict: does the vector's pair "3, 2" tell you where Sam *is*?

> [!check]- Answer & Why  
> **Refute.** Sam is at $(7, 2)$, not $(3, 2)$. The numbers 3 and 2 tell you how Sam *moved*, not where Sam ended up.  
> **Repair.** A point answers "where?" and a vector answers "how did you move?". They look alike only when the tail is the origin, because then tip minus tail is tip minus $(0, 0)$, which is just the tip's own coordinates. That is a special case caused by the starting choice, not a sign that vectors are points.

---

### Contrasting Cases

Compare each case with **Case A**, whose vector is $\begin{pmatrix} 3 \quad  2 \end{pmatrix}$.

| Case | Tail | Tip | Tip minus tail | Same vector as A? |
| --- | --- | --- | --- | --- |
| A | $(0, 0)$ | $(3, 2)$ | $(3,\ 2)$ | (reference) |
| B | $(-2, 4)$ | $(1, 6)$ | $(3,\ 2)$ | **Yes.** Different start, same changes |
| C | $(5, -1)$ | $(2, 1)$ | $(-3,\ 2)$ | **No.** The first component has the opposite sign, so this arrow goes left |
| D | $(0, 0)$ | $(2, 3)$ | $(2,\ 3)$ | **No.** The components are swapped |
| **Non-example** | the *point* $(3, 2)$ | — | — | **Not a vector at all.** It is a location, with no start, end, or movement |

**What to notice.**

- A and B look different on paper but are equal, because equality compares components only.
- C and D both start near A's tail or tip, yet they differ, because one component is wrong.
- The non-example shows that the same two numbers can name a *place* or a *movement*. Ask which one you mean.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, state (a) what the tail and tip of an arrow are, (b) how to find components from a tail and a tip, and (c) how to draw an arrow from components and a chosen tail.

> [!check]- Answer & Why  
> (a) The tail is the starting end and the tip is the arrowhead end. (b) Subtract coordinate by coordinate: first component is tip $x$ minus tail $x$, second is tip $y$ minus tail $y$. (c) From the tail, move the first component horizontally (right if positive, left if negative) and the second vertically (up if positive, down if negative); you arrive at the tip.  
> Both rules rest on one idea: components record the *change* between tail and tip.

> [!question] 2. Discrimination  
> Which of these arrows show the **same vector**? (a) tail $(0, 0)$, tip $(4, 1)$. (b) tail $(2, 2)$, tip $(6, 3)$. (c) tail $(3, 1)$, tip $(4, 5)$. (d) tail $(-1, 0)$, tip $(3, 1)$.

> [!check]- Answer & Why  
> Compute tip minus tail: (a) $(4, 1)$; (b) $(6 - 2,\ 3 - 2) = (4, 1)$; (c) $(4 - 3,\ 5 - 1) = (1, 4)$; (d) $(3 - (-1),\ 1 - 0) = (4, 1)$.  
> So **(a), (b), and (d)** are the same vector. Arrow (c) has the components in the opposite order, so it is a different vector even though it uses the same digits.

> [!question] 3. Novel transfer  
> A drone flies from $(-2, 6)$ to $(3, 2)$. (a) Find its displacement vector. (b) A second drone starts at $(0, 0)$ and makes the *same movement*. Where does it end? (c) Is the second drone's movement the same vector as the first's?

> [!check]- Answer & Why  
> (a) $(3 - (-2),\ 2 - 6) = (5, -4)$, so the vector is $\begin{pmatrix} 5 \quad  -4 \end{pmatrix}$ (5 right, 4 down).  
> (b) From $(0, 0)$: $(0 + 5,\ 0 + (-4)) = (5, -4)$.  
> (c) Yes. Same movement means same components, and starting places do not matter. Check: $(5 - 0,\ -4 - 0) = (5, -4)$ ✓.

> [!question] 4. Spiral link (Points, Axes, and Lines)  
> From earlier work, a point is written as an ordered pair measured from the origin. An arrow starts at the origin and ends at the point $(-4, 5)$. (a) What are its components? (b) Why does this match the point's coordinates, and why does it *not* mean a vector is a point?

> [!check]- Answer & Why  
> (a) Tip minus tail is $(-4 - 0,\ 5 - 0) = (-4, 5)$, so the vector is $\begin{pmatrix} -4 \quad  5 \end{pmatrix}$.  
> (b) The match happens only because the tail is $(0, 0)$, and subtracting zero changes nothing. Draw the same vector from tail $(1, 1)$ and the tip is $(-3, 6)$, a different place with the same components. The point depends on where you start. The vector does not.

---

### Retention Anchors

**Lean primitives**

- **Vector:** a displacement (a movement), drawn as an arrow.
- **Components:** two numbers, horizontal change first and vertical change second. Right and up are positive.
- **Equality:** equal components, nothing else.

**Causal edges**

- Components are *differences* of coordinates, so shifting the tail and tip together leaves them unchanged.
- Arrow to numbers: tip minus tail. Numbers to arrow: tail plus components gives the tip.
- Changing the tail changes where the arrow sits and never what it says.

**Refuted misconceptions**

- Same arrow, different start: it is the **same** vector, because components match.
- Vector as a location: **false**. A vector says *how you moved*, and a point says *where you are*. They only share numbers when the tail is the origin.

## Adding, Scaling, and Subtracting

## Adding, Scaling, and Subtracting

### Advance Organizer

**Where you are:** Chapter 1 treats vectors as arrows first and numbers second. You can already draw a vector as a movement and read off its components. This unit is the first time you *combine* vectors.

**Refreshers:**

- A vector is an arrow recording a movement, and $(3,1)$ means "3 right, 1 up". Two arrows with the same components are the same vector wherever they start.
- Signed numbers: a negative number means the opposite direction, and subtracting a negative number adds, so $2-(-1)=3$.

**Problem solved:** Two movements in a row should collapse into one equivalent movement. A movement should be stretchable, shrinkable, or reversible. Two movements should be comparable by asking "what move turns one into the other?" This unit names the three operations: **tip-to-tail addition**, **scalar multiplication**, and **vector subtraction**.

Two pieces of vocabulary: the **tail** of an arrow is where it starts, and the **tip** is where it ends. A **scalar** is an ordinary number used to scale an arrow, such as $2$, $-1$, or $\tfrac12$.

> [!question] Entry Prediction  
> You walk $\mathbf{u}=(3,1)$ (3 east, 1 north), then immediately walk $\mathbf{v}=(1,2)$ (1 east, 2 north). Predict the single straight arrow from your start to your finish. What are its components, and how would you compute them without drawing?
>
> > [!check]- Answer & Why  
> > The arrow is $(4,3)$. East movements add ($3+1=4$) and north movements add ($1+2=3$), because each walk contributes its own east and north distance to the total trip. Keep this prediction in mind. The next section confirms it with a drawing.

### Concrete-to-Abstract Model

**Grounded case.** Slide the second arrow so its tail sits on the tip of the first. This is allowed because an arrow keeps its components when moved. The arrow from the very first tail to the very last tip is the combined movement.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 240" width="420" role="img">  
<title>(svg_diagram) Tip-to-tail: u = (3,1), then v = (1,2), gives u + v = (4,3)</title>  
<line x1="40" y1="200" x2="260" y2="200" stroke="currentColor" stroke-width="1" />  
<line x1="40" y1="200" x2="40" y2="20" stroke="currentColor" stroke-width="1" />  
<line x1="40" y1="200" x2="160" y2="160" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#ahb)" />  
<line x1="160" y1="160" x2="200" y2="80" stroke="`#16a34a`" stroke-width="2.5" marker-end="url(#ahg)" />  
<line x1="40" y1="200" x2="200" y2="80" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="6 4" marker-end="url(#ahr)" />  
<text x="26" y="214" font-size="12" fill="currentColor">O</text>  
<text x="92" y="186" font-size="13" fill="`#2563eb`">u</text>  
<text x="186" y="128" font-size="13" fill="`#16a34a`">v</text>  
<text x="96" y="122" font-size="13" fill="`#dc2626`">u + v</text>  
<text x="166" y="178" font-size="11" fill="currentColor">(3,1)</text>  
<text x="206" y="76" font-size="11" fill="currentColor">(4,3)</text>  
</svg>

The solid arrows are the two walks, with $\mathbf{v}$ moved to start at the tip of $\mathbf{u}$. The dashed arrow is the shortcut, and it ends at $(4,3)$, matching your prediction.

**Invariant for addition.** Place the tail of $\mathbf{v}$ on the tip of $\mathbf{u}$, and $\mathbf{u}+\mathbf{v}$ is the arrow from the tail of $\mathbf{u}$ to the tip of $\mathbf{v}$. The components confirm it:

$$
(3,1)+(1,2)=(3+1,\;1+2)=(4,3).
$$

**Scalar multiplication.** Multiplying by a scalar $c$ stretches or shrinks the arrow. Each component is multiplied by $c$. With $\mathbf{u}=(3,1)$:

| Scalar $c$ | Picture | $c\,\mathbf{u}$ |
| --- | --- | --- |
| $2$ | same direction, twice as long | $(6,2)$ |
| $\tfrac12$ | same direction, half as long | $(\tfrac32,\tfrac12)$ |
| $-1$ | reversed, same size | $(-3,-1)$ |
| $-2$ | reversed, twice as long | $(-6,-2)$ |

A positive scalar keeps the direction. A negative scalar flips it, just as a negative number flips the side of zero you land on.

**Subtraction.** Define $\mathbf{u}-\mathbf{v}$ as $\mathbf{u}+(-1)\mathbf{v}$: reverse $\mathbf{v}$, then add. Subtraction is built from the other two operations.

```mermaid
flowchart LR
  v["v"] -->|"scale by -1"| nv["-v"]
  u["u"] --> add(("add tip-to-tail"))
  nv --> add
  add --> r["u - v"]
```

Placing $\mathbf{u}$ and $\mathbf{v}$ at the same starting point, $\mathbf{u}-\mathbf{v}$ is the arrow from the **tip of $\mathbf{v}$ to the tip of $\mathbf{u}$**. It answers: "what move takes me from $\mathbf{v}$'s endpoint to $\mathbf{u}$'s endpoint?"

### Worked → Faded Practice + Misconception Repair

**Worked example.** Let $\mathbf{u}=(3,1)$ and $\mathbf{v}=(1,2)$. Find $\mathbf{u}-\mathbf{v}$.

1. **Sketch first.** From the same start, the tip of $\mathbf{v}$ is at $(1,2)$ and the tip of $\mathbf{u}$ is at $(3,1)$. Going from $(1,2)$ to $(3,1)$ means 2 right and 1 down.
2. **Confirm with components.** $(3-1,\;1-2)=(2,-1)$. This matches the sketch: 2 right, 1 down.
3. **Self-check by adding back.** $\mathbf{v}+(\mathbf{u}-\mathbf{v})=(1,2)+(2,-1)=(3,1)=\mathbf{u}$. Walking to $\mathbf{v}$'s tip and then taking the difference arrow lands on $\mathbf{u}$'s tip.

**Faded step.** Let $\mathbf{u}=(1,2)$ and $\mathbf{v}=(4,-1)$. Find $\mathbf{u}-\mathbf{v}$.

> [!question] Your turn  
> (a) Sketch both arrows from the same start. Which tip is the difference arrow's tail, and which is its head? From $(4,-1)$ to $(1,2)$, how far horizontally and vertically? (b) Compute with components, and take care with the second component. (c) Check by adding $\mathbf{v}$ back.
>
> > [!check]- Answer & Why  
> > (a) The tail is $\mathbf{v}$'s tip $(4,-1)$ and the head is $\mathbf{u}$'s tip $(1,2)$. The move is 3 left and 3 up. (b) $(1-4,\;2-(-1))=(-3,\,3)$. The second component is $2-(-1)=2+1=3$, because subtracting a negative adds. This agrees with the sketch. (c) $(4,-1)+(-3,3)=(1,2)=\mathbf{u}$ ✓. The sketch and the arithmetic must agree, so a mismatch signals an arithmetic or sign slip.

**Misconception to refute:** *"The length of $\mathbf{u}+\mathbf{v}$ is the sum of the two lengths."*

Test it with $\mathbf{u}=(3,0)$ and $\mathbf{v}=(0,4)$. The arrows are 3 and 4 units long, so the sum of lengths is $7$. But $\mathbf{u}+\mathbf{v}=(3,4)$, and by the Pythagorean theorem its length is $\sqrt{3^2+4^2}=5$. The tip-to-tail path takes a detour, east then north, and the sum arrow is the straight shortcut across it. Lengths add only when the arrows point the same way: $(3,0)+(2,0)=(5,0)$, and $3+2=5$. When they point in different directions, the shortcut is shorter than the detour.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part 1 (causal).** Explain in two or three sentences why $\mathbf{u}-\mathbf{v}$ is the arrow from the tip of $\mathbf{v}$ to the tip of $\mathbf{u}$. Use the definition $\mathbf{u}-\mathbf{v}=\mathbf{u}+(-1)\mathbf{v}$ or the add-back check.
>
> **Part 2 (transfer).** A drone flies $\mathbf{a}=(-2,3)$ km, then $\mathbf{b}=(4,1)$ km. (i) Find its net displacement from the start. (ii) Find the single move that returns it to the start. (iii) A colleague says the drone is "$\sqrt{13}+\sqrt{17}\approx 7.73$ km from the start." Decide whether that is right, using $\sqrt{20}\approx 4.47$.
>
> > [!check]- Answer & Why  
> > **Part 1.** The difference arrow is the one move that, added to $\mathbf{v}$, gives $\mathbf{u}$: $\mathbf{v}+(\mathbf{u}-\mathbf{v})=\mathbf{u}$. Starting at $\mathbf{v}$'s tip and taking that move must land at $\mathbf{u}$'s tip, so the arrow runs from tip of $\mathbf{v}$ to tip of $\mathbf{u}$.
> >
> > **Part 2.** (i) $\mathbf{a}+\mathbf{b}=(-2+4,\;3+1)=(2,4)$. (ii) The return move reverses this: $(-1)(2,4)=(-2,-4)$. Check: $(2,4)+(-2,-4)=(0,0)$, meaning no net movement. (iii) The colleague is wrong. $\sqrt{13}+\sqrt{17}$ is the total distance *flown*, the detour. The drone's straight-line distance from the start is the length of $(2,4)$, which is $\sqrt{2^2+4^2}=\sqrt{20}\approx 4.47$ km. The two flights point in different directions, so their lengths do not add.

### Retention Anchors

**Core primitives**

- Tip-to-tail sum: place $\mathbf{v}$'s tail on $\mathbf{u}$'s tip, and $\mathbf{u}+\mathbf{v}$ runs from $\mathbf{u}$'s tail to $\mathbf{v}$'s tip. Components: $(u_1+v_1,\;u_2+v_2)$.
- Scalar multiple: $c\,\mathbf{u}$ scales every component by $c$. The sign of $c$ sets the direction and the size of $c$ sets the stretch.
- Difference: $\mathbf{u}-\mathbf{v}=\mathbf{u}+(-1)\mathbf{v}$, which is the arrow from tip of $\mathbf{v}$ to tip of $\mathbf{u}$ when both start together.

**Causal edges**

- Moving an arrow without changing its components does not change the vector, which is why tip-to-tail placement is legal.
- Negative scalar → reversal. Subtraction → reversal followed by addition.
- Difference arrow + $\mathbf{v}$ = $\mathbf{u}$, which gives you a built-in check for every subtraction.

**Boundary conditions**

- The length of $\mathbf{u}+\mathbf{v}$ equals the sum of the lengths only when the arrows point the same way. Otherwise the sum arrow is the shortcut across the detour.
- Sign slips happen when a component of $\mathbf{v}$ is negative: $2-(-1)=3$, not $1$.
- Always sketch first, compute second, and check that the two agree.

## Deriving Vector Algebra Rules

## Deriving Vector Algebra Rules

### Advance Organizer

In the last two units you learned three moves with arrows: adding them tip-to-tail, stretching them by a number (scalar multiplication), and subtracting them. So far each move was something you *did* to particular arrows.

This unit asks a different question: **which rules are always true, whatever arrows you pick?** If you know a rule is always true, you can rearrange vector expressions with confidence, the way you rearrange equations with numbers.

You will meet three ideas:

- **Commutativity of addition:** *commutative* means "order doesn't matter." For vectors the claim is $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$.
- **Distributivity of scaling:** scaling "distributes" over addition. The claim is $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$.
- **Component-wise derivation:** a proof method that works on *one position of the components at a time*, so ordinary number rules do the work.

**Notation used here.** A vector's components are written as a column, $\mathbf{u}=\begin{bmatrix}u_1\quad u_2\end{bmatrix}$. Here $u_1$ is the horizontal move and $u_2$ is the vertical move (indexed names). From the previous unit, adding vectors means adding matching components, and scaling by $c$ multiplies each component by $c$.

> [!question] Entry Prediction  
> Walker A goes 3 steps east and 1 north, *then* 1 east and 2 north. Walker B starts at the same spot and does the same two trips in the *opposite order*: first 1 east and 2 north, then 3 east and 1 north. Will they end at the same place? Commit to a guess, and to a reason, before opening the answer.
>
> > [!check]- Answer & Why  
> > Yes. Each trip is a displacement, and the finishing spot only depends on the *total* east and the *total* north. Walker A goes $3+1=4$ east and $1+2=3$ north. Walker B goes $1+3=4$ east and $2+1=3$ north. The order of the trips changed, but the totals are sums of ordinary numbers, and ordinary numbers can be added in either order.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (the walkers)

Take $\mathbf{u}=\begin{bmatrix}3\quad 1\end{bmatrix}$ and $\mathbf{v}=\begin{bmatrix}1\quad 2\end{bmatrix}$. Walker A follows $\mathbf{u}$ then $\mathbf{v}$. Walker B follows $\mathbf{v}$ then $\mathbf{u}$.

#### Step 2: Representational (picture and table)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 190" role="img" aria-labelledby="t1">  
 <title id="t1">(svg_diagram) Parallelogram showing u+v and v+u reaching the same tip</title>  
 <g stroke="currentColor" fill="none" stroke-width="2" color="#444">  
 <line x1="40" y1="160" x2="156" y2="122" marker-end="url(#ah)" />  
 <line x1="160" y1="120" x2="196" y2="42" marker-end="url(#ah)" />  
 <line x1="40" y1="160" x2="78" y2="84" stroke-dasharray="5 3" marker-end="url(#ah)" />  
 <line x1="80" y1="80" x2="196" y2="42" stroke-dasharray="5 3" marker-end="url(#ah)" />  
 <line x1="40" y1="160" x2="196" y2="44" stroke-width="3" color="`#c0392b`" stroke="`#c0392b`" marker-end="url(#ah)" />  
 </g>  
 <g font-size="12" fill="currentColor" font-family="sans-serif">  
 <text x="22" y="176">start</text>  
 <text x="95" y="150">u</text>  
 <text x="182" y="88">v</text>  
 <text x="48" y="112">v</text>  
 <text x="130" y="52">u</text>  
 <text x="205" y="36">end</text>  
 <text x="108" y="110" fill="`#c0392b`">u+v = v+u</text>  
 </g>  
</svg>

Solid path: $\mathbf{u}$ then $\mathbf{v}$. Dashed path: $\mathbf{v}$ then $\mathbf{u}$. Both paths reach the same tip, and the red arrow from the start to that tip is the sum.

|  | East total | North total |
| --- | --- | --- |
| $\mathbf{u}+\mathbf{v}$ | $3+1=4$ | $1+2=3$ |
| $\mathbf{v}+\mathbf{u}$ | $1+3=4$ | $2+1=3$ |

The table shows what the picture hides: each column is just a number addition, and number addition doesn't care about order.

#### Step 3: Abstract (symbols for any vectors)

Let $\mathbf{u}=\begin{bmatrix}u_1\quad u_2\end{bmatrix}$ and $\mathbf{v}=\begin{bmatrix}v_1\quad v_2\end{bmatrix}$ be *any* two vectors.

$$
\mathbf{u}+\mathbf{v}
=\begin{bmatrix}u_1+v_1\\u_2+v_2\end{bmatrix}
=\begin{bmatrix}v_1+u_1\\v_2+u_2\end{bmatrix}
=\mathbf{v}+\mathbf{u}.
$$

| Step | Reason |
| --- | --- |
| First equality | Definition of vector addition: add matching components |
| Second equality | Number addition is commutative, applied *separately* in each position |
| Third equality | Definition of vector addition again, read right to left |

This is a **component-wise derivation**: reduce a vector claim to one claim per position, then settle each with a number rule. Because $u_1,u_2,v_1,v_2$ are placeholders for any numbers, the argument covers every pair of vectors at once. That is a **general argument with symbols**, in the sense of ch00.it11.

### First-Principles Mechanism & Misconceptions

#### Distributivity of scaling, derived the same way

Now the second rule. Let $c$ be any number and $\mathbf{u},\mathbf{v}$ any vectors.

$$
\begin{aligned}
c(\mathbf{u}+\mathbf{v})
&= c\begin{bmatrix}u_1+v_1\\u_2+v_2\end{bmatrix} && \text{definition of addition}\\
&= \begin{bmatrix}c(u_1+v_1)\\c(u_2+v_2)\end{bmatrix} && \text{definition of scaling: multiply each component by } c\\
&= \begin{bmatrix}cu_1+cv_1\\cu_2+cv_2\end{bmatrix} && \text{distributive property of numbers, in each position}\\
&= \begin{bmatrix}cu_1\\cu_2\end{bmatrix}+\begin{bmatrix}cv_1\\cv_2\end{bmatrix} && \text{definition of addition, read backwards}\\
&= c\mathbf{u}+c\mathbf{v} && \text{definition of scaling, read backwards}
\end{aligned}
$$

The only number rule needed was the distributive property you met in ch00.it02. Everything else was unpacking definitions.

#### The picture of distributivity

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 220 190" role="img" aria-labelledby="t2">  
 <title id="t2">(svg_diagram) Doubling u, v, and u+v with c = 2 keeps the parallelogram shape, scaled</title>  
 <g stroke="currentColor" fill="none" stroke-width="2" color="#444">  
 <line x1="30" y1="170" x2="78" y2="146" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="54" y2="122" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="103" y2="97" stroke="#2a7" color="#2a7" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="128" y2="122" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
 <line x1="128" y1="122" x2="178" y2="22" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="78" y2="72" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="178" y2="22" stroke="`#c0392b`" color="`#c0392b`" stroke-width="3" marker-end="url(#ah2)" />  
 </g>  
 <g font-size="12" fill="currentColor" font-family="sans-serif">  
 <text x="62" y="165">u</text>  
 <text x="30" y="132">v</text>  
 <text x="108" y="108" fill="#2a7">u+v</text>  
 <text x="100" y="146">2u</text>  
 <text x="40" y="84">2v</text>  
 <text x="118" y="60" fill="`#c0392b`">2(u+v) = 2u+2v</text>  
 </g>  
</svg>

Doubling $\mathbf{u}$ and $\mathbf{v}$ doubles both sides of the small parallelogram, and the whole shape grows to twice its size. So its diagonal, $\mathbf{u}+\mathbf{v}$, is also doubled. Either way you reach the same red arrow.

#### Misconception: "One numeric check proves the rule"

> [!question] Predict → Refute → Repair  
> **Predict.** A classmate tests "$\mathbf{u}-\mathbf{v}=\mathbf{v}-\mathbf{u}$" with $\mathbf{u}=\mathbf{v}=\begin{bmatrix}2\quad 2\end{bmatrix}$ and finds both sides equal $\begin{bmatrix}0\quad 0\end{bmatrix}$. They conclude the rule is true. Is this safe? Try to find a pair that breaks it.
>
> > [!check]- Answer & Why  
> > **Refute.** Not safe. Take $\mathbf{u}=\begin{bmatrix}3\quad 1\end{bmatrix}$ and $\mathbf{v}=\begin{bmatrix}1\quad 2\end{bmatrix}$. Then $\mathbf{u}-\mathbf{v}=\begin{bmatrix}2\quad -1\end{bmatrix}$ but $\mathbf{v}-\mathbf{u}=\begin{bmatrix}-2\quad 1\end{bmatrix}$. These are different arrows, pointing in opposite directions. That one pair is a **counterexample**, and one counterexample kills a rule.
> >
> > **Repair.** A passing example only shows the rule isn't broken *by that pair*. Here the test pair was special, because equal vectors make both sides zero. To *prove* a rule you need a symbol argument that works for every pair. To *disprove* one, a single counterexample is enough. Examples are for discovering and for disproving. Derivations are for proving.

### Contrasting Cases

| Case | Statement | Passes the pair $\mathbf{u}=\begin{bmatrix}3\quad 1\end{bmatrix},\ \mathbf{v}=\begin{bmatrix}1\quad 2\end{bmatrix}$? | Always true? | Why |
| --- | --- | --- | --- | --- |
| A | $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ | Yes: both $\begin{bmatrix}4\quad 3\end{bmatrix}$ | **Yes** | Number addition commutes in each position |
| B | $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ | Yes with $c=2$: both $\begin{bmatrix}8\quad 6\end{bmatrix}$ | **Yes** | Number distribution in each position |
| C (non-example) | $\mathbf{u}-\mathbf{v}=\mathbf{v}-\mathbf{u}$ | No: $\begin{bmatrix}2\quad -1\end{bmatrix}\ne\begin{bmatrix}-2\quad 1\end{bmatrix}$ | **No** | Number subtraction doesn't commute: $3-1\ne 1-3$ |
| D (non-example) | $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+\mathbf{v}$ | Passes with $c=1$, fails with $c=2$ | **No** | Scaling must reach *both* vectors, and the equal-looking case $c=1$ hides this |

The rule that holds and the rule that fails can look equally plausible. What separates them is whether a component-wise argument goes through. For C, the position-by-position step "$u_1-v_1=v_1-u_1$" is false for numbers. For D, the step "$c(u_1+v_1)=cu_1+v_1$" is false for numbers.

**Boundary conditions.** The derivations never used the sign or size of $c$. They hold for $c=0$, negative $c$ and fractional $c$. Nothing used the fact that there are two components either: a vector with three components gets one more matching line in each step, and the argument is otherwise identical.

### Worked-to-Faded Practice

**Worked example.** Check $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ for $c=-3$, $\mathbf{u}=\begin{bmatrix}2\quad -1\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}4\quad 5\end{bmatrix}$.

- Left side: $\mathbf{u}+\mathbf{v}=\begin{bmatrix}6\quad 4\end{bmatrix}$, so $-3(\mathbf{u}+\mathbf{v})=\begin{bmatrix}-18\quad -12\end{bmatrix}$.
- Right side: $-3\mathbf{u}=\begin{bmatrix}-6\quad 3\end{bmatrix}$, $-3\mathbf{v}=\begin{bmatrix}-12\quad -15\end{bmatrix}$, so the sum is $\begin{bmatrix}-18\quad -12\end{bmatrix}$.

The sides agree. Remember that this only confirms the rule for this one input. The derivation above is what guarantees it for all inputs.

> [!question] Faded Example 1  
> Use the component-wise method to show $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ for $\mathbf{u}=\begin{bmatrix}-2\quad 7\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}5\quad -4\end{bmatrix}$. Fill in the blank: $\mathbf{u}+\mathbf{v}=\begin{bmatrix}-2+5\quad 7+(-4)\end{bmatrix}=\begin{bmatrix}\ ?\quad  \ ?\end{bmatrix}$, and $\mathbf{v}+\mathbf{u}=\begin{bmatrix}5+(-2)\quad -4+7\end{bmatrix}=\begin{bmatrix}\ ?\quad  \ ?\end{bmatrix}$.
>
> > [!check]- Answer & Why  
> > Both equal $\begin{bmatrix}3\quad 3\end{bmatrix}$. In each position the same two numbers are added, just listed in a different order, so the results must match. Signed-number arithmetic confirms it: $-2+5=3$ and $5+(-2)=3$; $7+(-4)=3$ and $-4+7=3$.

> [!question] Faded Example 2  
> Complete the derivation for general symbols:  
> $c(\mathbf{u}+\mathbf{v})=\begin{bmatrix}c(u_1+v_1)\quad c(u_2+v_2)\end{bmatrix}=\begin{bmatrix}\ \_\_\ \quad  \_\_\ \end{bmatrix}=c\mathbf{u}+c\mathbf{v}$.  
> Which number rule fills the blank step?
>
> > [!check]- Answer & Why  
> > The blank is $\begin{bmatrix}cu_1+cv_1\quad cu_2+cv_2\end{bmatrix}$, obtained by the **distributive property of numbers** in each position. Then splitting that column into two columns (adding matching components in reverse) gives $c\mathbf{u}+c\mathbf{v}$.

### Exit Check (Unassisted Production)

> [!question] Mechanism Recall  
> In your own words, why does a component-wise derivation prove $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ for *every* pair of vectors, when computing one example does not?
>
> > [!check]- Answer & Why  
> > The derivation uses placeholders $u_1,u_2,v_1,v_2$ that stand for any numbers, and each step uses either a definition or a rule that holds for all numbers. So nothing about the chosen pair is assumed. An example only tests one pair, and there are infinitely many others that were not tested.

> [!question] Discrimination  
> For each statement, decide whether it is **always true** or **false (give a counterexample)**:  
> (a) $2(\mathbf{u}-\mathbf{v})=2\mathbf{u}-2\mathbf{v}$ (b) $\mathbf{u}+\mathbf{v}=\mathbf{u}-\mathbf{v}$ (c) $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+\mathbf{v}$
>
> > [!check]- Answer & Why  
> > (a) Always true: in each position $2(u_i-v_i)=2u_i-2v_i$ by the number distributive property. (b) False: with $\mathbf{u}=\begin{bmatrix}1\quad 1\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}1\quad 1\end{bmatrix}$, the left side is $\begin{bmatrix}2\quad 2\end{bmatrix}$ and the right side is $\begin{bmatrix}0\quad 0\end{bmatrix}$. (It would only hold when $\mathbf{v}$ is the zero vector.) (c) False: with $c=2$, $\mathbf{u}=\begin{bmatrix}1\quad 0\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}0\quad 1\end{bmatrix}$, the left side is $\begin{bmatrix}2\quad 2\end{bmatrix}$ and the right side is $\begin{bmatrix}2\quad 1\end{bmatrix}$.

> [!question] Novel Transfer  
> Using the component-wise method with general symbols, derive $c(\mathbf{u}-\mathbf{v})=c\mathbf{u}-c\mathbf{v}$. Write each step with a reason.
>
> > [!check]- Answer & Why  
> > $c(\mathbf{u}-\mathbf{v})=c\begin{bmatrix}u_1-v_1\quad u_2-v_2\end{bmatrix}$ (definition of subtraction: subtract matching components) $=\begin{bmatrix}c(u_1-v_1)\quad c(u_2-v_2)\end{bmatrix}$ (scaling multiplies each component) $=\begin{bmatrix}cu_1-cv_1\quad cu_2-cv_2\end{bmatrix}$ (number distributive property) $=c\mathbf{u}-c\mathbf{v}$ (definition of subtraction and scaling read backwards). The new rule needed no new idea: only the same three-step pattern of unpacking, using a number rule per position, and repacking.

> [!question] Spiral Link  
> In ch00.it02 you used the distributive property on a *number* expression like $c(a+b)$, and in ch00.it11 you learned that an example is not a derivation. How do these two ideas combine in today's proof of $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$?
>
> > [!check]- Answer & Why  
> > The vector rule is built *on top of* the number rule: the distributive property for numbers is what makes each position work. The proof is a derivation (symbols, justified steps) rather than an example, so it covers all vectors. This is the pattern of the course: **turn a new kind of object into numbers position by position, then let old number rules prove the new rule.**

### Retention Anchors

- **Primitives:** vector addition = add matching components; scaling by $c$ = multiply every component by $c$.
- **Rule 1:** $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$, because number addition commutes in each position. Picture: both orders of tip-to-tail reach the same corner of a parallelogram.
- **Rule 2:** $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$, because number multiplication distributes over addition in each position. Picture: scaling a parallelogram scales its diagonal.
- **Causal edge:** vector claim → one number claim per position → old number rule → vector claim proven for all vectors.
- **Refuted misconception:** one passing numeric pair does **not** prove a rule. A symbol derivation proves it, and a single counterexample disproves it.
- **Non-example to remember:** $\mathbf{u}-\mathbf{v}\ne\mathbf{v}-\mathbf{u}$ in general, because number subtraction doesn't commute.
- **Next up (ch01.it04):** measuring how long a single arrow is.

## Length and Unit Vectors

## Length and Unit Vectors

### Advance Organizer

**Goal.** By the end of this unit you will be able to do three things by hand: compute the *length* of a vector, rescale any nonzero vector so that its length is exactly 1, and predict how multiplying a vector by a number $c$ changes its length.

**What you already have.**

- From *Adding, Scaling, and Subtracting*: a vector is a displacement arrow with components, and scaling by $c$ multiplies every component by $c$.
- From *Area, Square Roots, and Pythagoras*: in a right triangle with legs $a$ and $b$, the hypotenuse $h$ satisfies $h^2 = a^2 + b^2$, so $h = \sqrt{a^2 + b^2}$.

**When this procedure applies.** Any time you need to know "how long is this arrow?" or "give me an arrow pointing the same way but of length exactly 1."

**New words, defined now.**

- **Length (also called norm)**: how far the arrow reaches from tail to tip. For a vector $\vec v$, we write it $\|\vec v\|$.
- **Unit vector**: a vector whose length is exactly 1.
- **Normalization**: the procedure of turning a nonzero vector into a unit vector pointing the same way.

---

> [!question] Entry Prediction  
> The vector $\vec v = (3, 4)$ points 3 units right and 4 units up. Someone suggests its length is $3 + 4 = 7$ because "you walk 3 then 4." Before reading on, decide: is the arrow's length 7, more than 7, or less than 7? Then guess: if you scale $\vec v$ by $-2$, what happens to the length?

> [!check]- Answer & Why  
> The length is **less than 7**. Walking 3 right then 4 up is a two-leg trip, but the arrow itself is the shortcut straight across. A straight line is shorter than a detour, so the arrow's length is below $3 + 4 = 7$. (The true value is 5, as you will compute below.)
>
> For scaling by $-2$: the length becomes **double**, not negative. The minus sign flips the arrow's direction, but a length measures how far something reaches, which can never be negative. The arrow now points the opposite way and is twice as long.

---

### Conceptual Why + Worked Example

#### Why the length formula works

Take a vector $\vec v = (a, b)$. Drawn from the origin, its tail sits at $(0,0)$ and its tip at $(a, b)$. Now draw a horizontal segment from the tail to $(a, 0)$, then a vertical segment up to the tip. Those two segments meet at a right angle, so the arrow is the hypotenuse of a right triangle whose legs have lengths $|a|$ and $|b|$.

(svg_diagram) Right triangle for the length of $(3,4)$:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 240" role="img" aria-label="(svg_diagram) Vector (3,4) as hypotenuse of a right triangle with legs 3 and 4">  
 <line x1="30" y1="200" x2="300" y2="200" stroke="currentColor" stroke-width="1" />  
 <line x1="30" y1="200" x2="30" y2="20" stroke="currentColor" stroke-width="1" />  
 <line x1="30" y1="200" x2="210" y2="200" stroke="currentColor" stroke-width="3" />  
 <line x1="210" y1="200" x2="210" y2="80" stroke="currentColor" stroke-width="3" />  
 <line x1="30" y1="200" x2="210" y2="80" stroke="currentColor" stroke-width="3" stroke-dasharray="6 4" />  
 <polyline points="196,200 196,186 210,186" fill="none" stroke="currentColor" stroke-width="1" />  
 <text x="108" y="220" font-size="14" fill="currentColor">leg = 3</text>  
 <text x="218" y="145" font-size="14" fill="currentColor">leg = 4</text>  
 <text x="80" y="125" font-size="14" fill="currentColor">length = ?</text>  
 <text x="14" y="214" font-size="12" fill="currentColor">O</text>  
 <text x="214" y="74" font-size="12" fill="currentColor">(3, 4)</text>  
</svg>

By the Pythagorean theorem, the hypotenuse squared equals the sum of the legs squared. Squaring also erases signs (because $(-3)^2 = 3^2$), so we can drop the absolute values:

$$
\|\vec v\| = \sqrt{a^2 + b^2}
$$

#### The three-step procedure

1. **Square** each component.
2. **Add** the squares.
3. **Take the square root** of the sum (the positive root, since a length is not negative).

#### Worked Example 1: compute a length

Find $\|\vec v\|$ for $\vec v = (3, 4)$.

| Step | Work | Why |
| --- | --- | --- |
| Square each component | $3^2 = 9$, $4^2 = 16$ | These are the squared leg lengths of the right triangle. |
| Add | $9 + 16 = 25$ | This is the hypotenuse squared, $h^2$. |
| Square root | $\sqrt{25} = 5$ | Undoes the squaring to recover $h$ itself. |

So $\|\vec v\| = 5$. Check against the entry prediction: $5 < 7$, as the shortcut argument said.

#### Why scaling by $c$ multiplies length by $|c|$

Scale $\vec v = (a, b)$ by $c$ to get $c\vec v = (ca, cb)$. Using the formula:

$$
\|c\vec v\| = \sqrt{(ca)^2 + (cb)^2} = \sqrt{c^2a^2 + c^2b^2} = \sqrt{c^2(a^2 + b^2)} = \sqrt{c^2}\,\sqrt{a^2+b^2} = |c|\,\|\vec v\|
$$

The key step is factoring $c^2$ out of the sum (the distributive property in reverse). The step $\sqrt{c^2} = |c|$ is where the sign disappears: the square root always returns the non-negative value, so $\sqrt{(-2)^2} = \sqrt{4} = 2$, not $-2$. This is exactly why scaling by $-2$ cannot produce a negative length.

> **Rule:** $\|c\vec v\| = |c|\,\|\vec v\|$.

#### Worked Example 2: scaling by a negative number

Let $\vec v = (3, 4)$ and compute the length of $-2\vec v$.

1. Scale: $-2\vec v = (-6, -8)$. *Each component is multiplied by $-2$.*
2. Square: $(-6)^2 = 36$, $(-8)^2 = 64$. *Squaring turns both negatives positive.*
3. Add: $36 + 64 = 100$.
4. Root: $\sqrt{100} = 10$.

So $\|-2\vec v\| = 10 = |-2| \cdot 5$. The arrow reversed direction and doubled in length; the length is positive.

#### Normalization: building a unit vector

We want an arrow with the *same direction* as $\vec v$ but length 1. Scaling by a positive number keeps the direction, and scaling by $c$ multiplies length by $|c|$. So choose $c$ to make the new length 1:

$$
|c|\,\|\vec v\| = 1 \quad\Longrightarrow\quad c = \frac{1}{\|\vec v\|} \quad(\text{positive, so direction is kept})
$$

This requires $\|\vec v\| \neq 0$, because we cannot divide by zero. The **normalized vector** is

$$
\hat v = \frac{1}{\|\vec v\|}\,\vec v
$$

(The small "hat" on $\hat v$ is the usual way to mark a unit vector.)

#### Worked Example 3: normalize $(3, 4)$

1. Length: $\|\vec v\| = 5$ (from Example 1).
2. Scale factor: $c = \frac{1}{5}$. *Positive, so the direction is unchanged.*
3. Scale each component: $\hat v = \left(\frac{3}{5}, \frac{4}{5}\right)$.
4. **Check by substitution** (always do this): $\left(\frac35\right)^2 + \left(\frac45\right)^2 = \frac{9}{25} + \frac{16}{25} = \frac{25}{25} = 1$, and $\sqrt{1} = 1$. ✓

---

### Faded Example

Normalize $\vec w = (5, -12)$. Parts of the solution are blank; fill them in before opening the answer.

1. Square each component: $5^2 = 25$ and $(-12)^2 = \;\_\_\_\_$.
2. Add: $25 + ____ = ____$.
3. Root: $\|\vec w\| = \sqrt{\_\_\_\_} = \_\_\_\_$.
4. Scale factor: $c = \_\_\_\_$.
5. Normalized vector: $\hat w = (\_\_\_\_,\ \_\_\_\_)$.
6. Check: the squares of the new components should add to $\_\_\_\_$.

> [!question] Fill in the blanks  
> Complete all six steps, then open the answer to compare.

> [!check]- Answer & Why
>
> 1. $(-12)^2 = 144$. *The negative sign vanishes when squaring, so the downward direction does not shrink the length.*
> 2. $25 + 144 = 169$.
> 3. $\|\vec w\| = \sqrt{169} = 13$.
> 4. $c = \frac{1}{13}$.
> 5. $\hat w = \left(\frac{5}{13}, -\frac{12}{13}\right)$. *The second component stays negative: the scale factor is positive, so the arrow still points down and to the right.*
> 6. $\frac{25}{169} + \frac{144}{169} = \frac{169}{169} = 1$ ✓.
>
> The most common slip is dropping the minus sign on the second component of $\hat w$. Normalizing never changes direction, so signs of components must be preserved.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $\vec v = (0, 0)$ | $\|\vec v\| = 0$, so $\frac{1}{\|\vec v\|}$ means dividing by zero. The zero vector has no direction to preserve. | Normalization is **undefined**. Say so and stop. |
| Forgetting the root | You get $\|\vec v\|^2$ (25 instead of 5), and $\frac{1}{25}\vec v$ has length $\frac15$, not 1. | Always take the root; verify with the check step. |
| $\sqrt{a^2+b^2} = a + b$ | False in general. Example: $\sqrt{9+16} = 5 \neq 7$. Square roots do not distribute over sums. | Add the squares *first*, then take one root. |
| Scaling by negative $c$ and expecting negative length | Length is never negative. The $-$ flips direction only. | Use $\|c\vec v\| = |c|\,\|\vec v\|$. |
| Normalizing with a negative factor | $-\frac{1}{5}(3,4)$ has length 1 but points the *opposite* way. | Use the **positive** factor $\frac{1}{\|\vec v\|}$ to keep direction. |

(svg_diagram) Decision flow for normalization:

```mermaid
flowchart TD
    A["Given vector v"] --> B["Compute length: square, add, root"]
    B --> C{"Is length 0?"}
    C -- "Yes" --> D["Zero vector: cannot normalize"]
    C -- "No" --> E["Multiply v by 1 / length"]
    E --> F["Check: squares of new components add to 1"]
```

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A (unassisted)  
> Let $\vec u = (-8, 6)$.
>
> 1. Find $\|\vec u\|$.
> 2. Find the unit vector $\hat u$ pointing the same way as $\vec u$, and verify it has length 1.
> 3. Without recomputing from components, state $\|{-3}\vec u\|$.

> [!check]- Answer & Why
>
> 1. $(-8)^2 + 6^2 = 64 + 36 = 100$, so $\|\vec u\| = 10$.
> 2. $c = \frac{1}{10}$, so $\hat u = \left(-\frac{8}{10}, \frac{6}{10}\right) = \left(-\frac45, \frac35\right)$. Check: $\frac{16}{25} + \frac{9}{25} = 1$ ✓.
> 3. $\|{-3}\vec u\| = |{-3}|\cdot 10 = 30$. The arrow flips direction and triples in length; the length is positive.
>
> Why: parts 1 and 2 apply the three-step length procedure and the positive scale factor; part 3 uses the rule $\|c\vec v\| = |c|\,\|\vec v\|$ directly, which is faster than recomputing.

> [!question] Problem B (transfer)  
> A vector $\vec p$ has length 7 and points in some direction. You scale it to get $\vec q = -\frac{3}{7}\vec p$.
>
> 1. What is $\|\vec q\|$?
> 2. Is $\vec q$ a unit vector? If not, what single number should you multiply $\vec q$ by (keeping its direction) to make it one?
>
> You are not given the components of $\vec p$.

> [!check]- Answer & Why
>
> 1. $\|\vec q\| = \left|-\frac37\right|\cdot 7 = \frac37 \cdot 7 = 3$.
> 2. No, since $3 \neq 1$. Multiply by $\frac{1}{3}$ (positive, to keep direction): the result has length $\frac13\cdot 3 = 1$.
>
> Why: the scaling rule needs only the length of $\vec p$, not its components. This is the power of the rule: you can reason about lengths without ever writing a coordinate. The positive factor $\frac13$ preserves the direction that $\vec q$ already has (opposite to $\vec p$).

---

### Retention Anchors

**Decision triggers**

- "How long is this arrow?" → square each component, add, take the root.
- "Make it length 1 / same direction" → divide by the length (multiply by the *positive* $\frac{1}{\|\vec v\|}$).
- "What does scaling by $c$ do to length?" → multiply the length by $|c|$.

**Invariants**

- Length is never negative, and it equals 0 only for the zero vector.
- Normalizing keeps direction and signs of components; only the size changes.
- A correct unit vector always passes the check: squared components sum to 1.

**Common error traps**

- Adding components instead of squares ($3+4$ instead of $\sqrt{9+16}$).
- Stopping before the square root.
- Letting a negative scale factor leak into "length" (it flips direction, not length).
- Trying to normalize the zero vector.

**Spiral links.** The length formula is the Pythagorean theorem from *Area, Square Roots, and Pythagoras* wearing a vector costume, and the absolute value $|c|$ in the scaling rule is the same absolute value from *Signed Numbers and Fractions*: it keeps the size and discards the sign. Next unit, you will see how length and direction combine in the dot product.

## The Dot Product as a Shadow

## The Dot Product as a Shadow

### Advance Organizer

**Where this fits.** In this chapter you have treated a vector as an arrow. You can add arrows tip to tail, stretch them by a number, subtract them, and measure how long they are. Every one of those operations takes arrows in and gives an arrow (or a length) back.

**The problem this unit solves.** Suppose you hold two arrows and ask, "How much does one arrow point along the other?" You need a single number that is large and positive when they lean the same way, zero when they are at right angles, and negative when they lean in opposite ways. That number is the **dot product**, written $u \cdot v$.

**Quick refreshers from earlier units:**

- The *length* of a vector $v$, written $|v|$, is the distance from its tail to its tip (found with the Pythagorean theorem). It is never negative.
- On the unit circle, the *cosine* of an angle is the horizontal coordinate of the point at that angle. In a right triangle it equals adjacent side divided by hypotenuse. $\cos 60^\circ = \tfrac12$, $\cos 90^\circ = 0$, and cosine is negative for angles between $90^\circ$ and $180^\circ$.

**New terms, in plain words (three in all):**

- **Projection (shadow):** the arrow you get when light shines straight onto a line from the side and an arrow casts its shadow on that line.
- **Dot product:** one number built from two arrows using the shadow.
- **Perpendicularity test:** a quick check, using the dot product, for whether two arrows meet at a right angle.

---

> [!question] Entry Prediction  
> Draw the horizontal axis as a "ground line." Let $u$ be the arrow from the origin to the point $(-2, 3)$. A lamp shines straight down onto the ground line, so its light rays are vertical. Predict, before reading on:  
> (a) Where does the tip of $u$'s shadow land on the ground line?  
> (b) Does the shadow point right or left?  
> (c) Would you call the "overlap" between $u$ and a rightward arrow positive or negative?
>
> > [!check]- Answer & Why  
> > (a) The tip lands at $(-2, 0)$. Vertical light rays do not change the horizontal position of a point, so the tip slides straight down to the ground line.  
> > (b) The shadow points **left**, because it runs from the origin to $(-2,0)$.  
> > (c) It should be **negative**: $u$ leans against a rightward arrow, and the shadow, which is the part of $u$ that lies along the ground, points the opposite way. The rest of this unit turns that intuition into a precise number.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (a lamp and a ground line)

Imagine arrow $v$ lying along the ground, pointing right, and arrow $u$ sticking up and to the right. A lamp is directly overhead, with rays perpendicular to the ground. The tip of $u$ casts a dot of shadow on the ground. The arrow from the origin to that dot is the **shadow of $u$ on $v$** (its projection).

Two details matter:

- The shadow lands on the whole *line* through $v$, not just on the arrow $v$. Even if $v$ is short, its line extends forever in both directions. So **the direction of $v$ matters here, but its length does not.**
- The rays always hit the line at a right angle. That is why this works as a "straight-down" shadow.

#### Step 2: Representational (the picture)

In the diagram, the orange arrow is the shadow. The dashed segment is the light ray. The small square marks the right angle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 175" role="img" aria-labelledby="shadowTitle" style="max-width:100%;height:auto">  
 <title id="shadowTitle">Shadow of u on the line of v: positive, zero, and negative cases (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="2" font-family="sans-serif">  
   
 <line x1="20" y1="120" x2="170" y2="120" marker-end="url(#arr)" />  
 <line x1="20" y1="120" x2="100" y2="52" marker-end="url(#arr)" />  
 <line x1="100" y1="52" x2="100" y2="120" stroke-dasharray="4 4" stroke-width="1.5" />  
 <path d="M92 120 V112 H100" stroke-width="1.5" />  
 <line x1="20" y1="120" x2="98" y2="120" stroke="`#d9822b`" stroke-width="5" />  
   
 <line x1="240" y1="120" x2="390" y2="120" marker-end="url(#arr)" />  
 <line x1="240" y1="120" x2="240" y2="42" marker-end="url(#arr)" />  
 <path d="M240 112 H248 V120" stroke-width="1.5" />  
 <circle cx="240" cy="120" r="4" fill="`#d9822b`" stroke="`#d9822b`" />  
   
 <line x1="500" y1="120" x2="600" y2="120" marker-end="url(#arr)" />  
 <line x1="500" y1="120" x2="415" y2="120" stroke-dasharray="2 4" stroke-width="1.5" />  
 <line x1="500" y1="120" x2="440" y2="52" marker-end="url(#arr)" />  
 <line x1="440" y1="52" x2="440" y2="120" stroke-dasharray="4 4" stroke-width="1.5" />  
 <path d="M448 120 V112 H440" stroke-width="1.5" />  
 <line x1="500" y1="120" x2="442" y2="120" stroke="`#d9822b`" stroke-width="5" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="172" y="115">v</text><text x="86" y="46">u</text>  
 <text x="20" y="150">shadow points with v: positive</text>  
 <text x="392" y="115">v</text><text x="250" y="48">u</text>  
 <text x="226" y="150">shadow is a single point: zero</text>  
 <text x="602" y="115">v</text><text x="428" y="46">u</text>  
 <text x="420" y="150">shadow points against v: negative</text>  
 </g>  
</svg>

#### Step 3: Abstract (the rule)

Give the shadow a **signed length**:

- positive if the shadow points the same way as $v$,
- negative if it points the opposite way,
- zero if the shadow collapses to a point.

**Definition.** The dot product of $u$ with $v$ is

$$
u \cdot v = (\text{signed length of the shadow of } u \text{ on the line of } v) \times |v|.
$$

Because $|v| \ge 0$, the sign of $u\cdot v$ always comes from the shadow.

```mermaid
flowchart TD
  A["Two arrows u and v with tails together"] --> B["Drop a perpendicular from the tip of u onto the line through v"]
  B --> C["Shadow arrow: tail at origin, tip at the foot of the perpendicular"]
  C --> D{"Which way does the shadow point?"}
  D -->|"same way as v"| E["Signed length is positive"]
  D -->|"opposite way"| F["Signed length is negative"]
  D -->|"it is just a point"| G["Signed length is zero"]
  E --> H["Multiply signed length by the length of v"]
  F --> H
  G --> H
  H --> I["One single number: u dot v"]
```

---

#### Worked Example 1: shadow onto a horizontal arrow

**Problem.** Let $u = (3, 2)$ and $v = (4, 0)$. Find $u \cdot v$.

1. **Find the line of $v$.** $v$ has no vertical part, so it lies along the horizontal axis. *Why:* the shadow always lands on the line through $v$, so we need that line first.
2. **Drop the perpendicular from the tip of $u$.** The tip is $(3,2)$. Light rays are perpendicular to a horizontal line, so they are vertical, and the tip lands at $(3, 0)$. *Why:* a vertical drop keeps the horizontal position and removes the height.
3. **Read the shadow.** It is the arrow from $(0,0)$ to $(3,0)$. It points right, the same way as $v$. *Why:* the sign depends only on direction, so we compare directions.
4. **Signed length.** $+3$.
5. **Multiply by $|v|$.** $|v| = 4$, so $u \cdot v = 3 \times 4 = 12$.

**Result:** $u\cdot v = 12$, a single positive number. Sketch check: $u$ leans rightward along $v$, so positive is what we predicted.

#### Worked Example 2: a negative case

**Problem.** Let $u = (-2, 3)$ and $v = (4, 0)$. Find $u \cdot v$.

1. **Line of $v$:** the horizontal axis, as before.
2. **Drop the perpendicular** from $(-2,3)$. The foot is $(-2, 0)$.
3. **Read the shadow:** the arrow from $(0,0)$ to $(-2,0)$ points left, opposite to $v$. *Why:* the signed length records "against $v$" as a minus sign.
4. **Signed length:** $-2$.
5. **Multiply:** $u\cdot v = (-2)\times 4 = -8$.

Notice that the height $3$ of $u$ never entered the answer. Vertical rays erase it.

#### Worked Example 3: when you know an angle instead of coordinates

Sometimes a sketch gives you the angle between the arrows rather than coordinates. The right triangle formed by $u$, its shadow, and the dashed ray has hypotenuse $|u|$, and the shadow is the side next to the angle. By the right-triangle cosine from the earlier unit, the **signed shadow length is $|u|\cos(\text{that angle})$**, and past $90^\circ$ the unit circle gives a negative cosine, matching the "against $v$" picture.

**Problem.** $|u| = 6$, $|v| = 5$, and the angle between them is $60^\circ$.

1. Shadow: $6 \cos 60^\circ = 6 \times \tfrac12 = 3$. *Why:* $\cos 60^\circ = \tfrac12$ from the key angle values.
2. Multiply by $|v|$: $3 \times 5 = 15$.

**Result:** $u \cdot v = 15$. The same pair at $120^\circ$ gives shadow $6\cos 120^\circ = 6 \times (-\tfrac12) = -3$, so $u\cdot v = -15$.

---

#### Faded Example A (one step is yours)

**Problem.** $u = (-5, 2)$ and $v = (0, 3)$. Here $v$ points straight up, so its line is the vertical axis. Light rays are therefore horizontal.

Steps 1 and 2 are done: the tip $(-5,2)$ slides horizontally onto the vertical axis and lands at $(0, 2)$. The shadow is the arrow from $(0,0)$ to $(0,2)$.

> [!question] Finish it  
> What is the signed length of the shadow, what is $|v|$, and what is $u\cdot v$?
>
> > [!check]- Answer & Why  
> > The shadow points up, the same way as $v$, so its signed length is $+2$. $|v| = 3$, so $u \cdot v = 2 \times 3 = 6$. The $-5$ (how far $u$ sits to the left) vanished because horizontal light rays remove it, just as the height vanished in Example 1.

#### Faded Example B (more is yours)

**Problem.** $u = (4, -6)$ and $v = (-5, 0)$.

> [!question] Do all of it  
> (a) Which axis is the line of $v$? (b) Where does the tip of $u$ land? (c) Does the shadow point with or against $v$? (d) Compute $u\cdot v$.
>
> > [!check]- Answer & Why  
> > (a) The horizontal axis, since $v$ has no vertical part. (b) $(4, 0)$, by a vertical drop. (c) The shadow points **right**, but $v$ points **left** (it has $-5$), so it is **against** $v$: signed length $-4$. (d) $|v| = 5$, so $u\cdot v = (-4)\times 5 = -20$. The trap is judging the sign by the shadow alone. You must compare the shadow's direction with $v$'s direction.

---

### First-Principles Mechanism & Misconceptions

**Why a shadow?** A shadow keeps exactly the part of $u$ that lies along $v$'s line and throws away the part sideways to it. The dot product asks how much of $u$ is "in the direction of $v$," so a shadow gives the right answer. The sideways part carries no information about agreement with $v$.

**Why multiply by $|v|$?** The shadow depends only on $v$'s *line*. Multiplying by $|v|$ makes the result scale with $v$. If you double $v$, the shadow of $u$ is unchanged but $|v|$ doubles, so $u\cdot v$ doubles.

**Why the sign tells you the picture.** The sign comes entirely from the shadow's direction:

- shadow with $v$: $u \cdot v > 0$
- shadow a point: $u \cdot v = 0$
- shadow against $v$: $u \cdot v < 0$

#### Misconception Refutation: "The dot product is another vector"

> [!question] Predict  
> A classmate says: "Adding two vectors gives a vector, scaling gives a vector, so $u \cdot v$ must give a vector too, probably the shadow." Using $u=(3,2)$ and $v=(4,0)$ from Example 1, what would you say?
>
> > [!check]- Answer & Why  
> > **Refute:** The shadow *is* an arrow, namely $(3,0)$, but we did not report that arrow. We reported $3 \times 4 = 12$, a single number. A vector in the plane needs two components, and $12$ has no direction.  
> > **Repair:** Say it like this: the dot product takes **two arrows in and returns one number out**. The shadow is a *step* in finding it, and the final answer measures that shadow's signed length scaled by $|v|$. Arrows in, number out.

**Boundary conditions:**

- If $v$ is the zero vector, it has no direction, so there is no line to cast a shadow on. By the definition's multiplication, $u \cdot v = 0$ anyway, but this "zero" says nothing about perpendicularity.
- The perpendicularity test, stated carefully:
  - **If** $u$ and $v$ are perpendicular, **then** $u\cdot v = 0$ (the shadow is a point).
  - **Converse:** **if** $u \cdot v = 0$ for two *nonzero* arrows, **then** they are perpendicular (the only way to get zero is a zero-length shadow, and that happens only when the tip drops straight onto the origin).
  - Both directions hold, so for nonzero arrows, $u\cdot v = 0$ **if and only if** $u \perp v$.

> [!question] Check the converse's condition  
> Why does the converse need "nonzero"?
>
> > [!check]- Answer & Why  
> > If $u$ were the zero vector, then $u\cdot v = 0$ for every $v$, including ones that are not perpendicular to anything in particular. Zero arrows have no direction, so "perpendicular" is meaningless for them. Requiring both arrows to be nonzero keeps the converse true.

---

### Contrasting Cases

| Case | Picture | Shadow of $u$ on $v$'s line | $u\cdot v$ | Reading |
| --- | --- | --- | --- | --- |
| **A** $u=(3,2)$, $v=(4,0)$ | $u$ leans along $v$ | $+3$ (with $v$) | $+12$ | positive: agreeing directions |
| **B** $u=(0,5)$, $v=(4,0)$ | $u$ straight up, $v$ right | point at origin, $0$ | $0$ | perpendicular |
| **C** $u=(-2,3)$, $v=(4,0)$ | $u$ leans back | $-2$ (against $v$) | $-8$ | negative: opposing directions |
| **Non-example 1:** the shadow arrow $(3,0)$ in Case A | an arrow, two components | n/a | not a dot product | it is a *vector*; the dot product is a *number* |
| **Non-example 2:** $u+v$ for Case A, $(7,2)$ | tip-to-tail sum | n/a | not a dot product | adding arrows gives an arrow, a different operation |

**What varies and what stays fixed:** in all three genuine cases the *height* of $u$ above the line of $v$ differs (2, 5, 3) but never appears in the result. Only the signed shadow length and $|v|$ matter. The non-examples look related because they also come from $u$ and $v$, but they return vectors.

> [!question] Discriminate  
> For each, say whether it is a dot product (number) or not: (i) $12$ from Case A; (ii) the arrow $(3,0)$; (iii) $u - v$.
>
> > [!check]- Answer & Why  
> > (i) Yes, it is the dot product. (ii) No, it is the shadow, a vector. (iii) No, subtraction returns an arrow. The test is the output type: one number versus an arrow with two components.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, give the steps for finding $u\cdot v$ from a sketch, and say which step decides the sign.
>
> > [!check]- Answer & Why  
> > (1) Find the line through $v$. (2) Drop a perpendicular from the tip of $u$ onto that line, which gives the shadow arrow. (3) Give the shadow a signed length: positive if it points the same way as $v$, negative if the opposite way, zero if it is a point. (4) Multiply by $|v|$. Step 3 decides the sign, because $|v|$ is never negative.

> [!question] 2. Discrimination  
> Without computing, give the sign of $u\cdot v$ in each sketch: (a) $u$ and $v$ are $30^\circ$ apart; (b) $u$ and $v$ are $90^\circ$ apart; (c) $u$ and $v$ are $150^\circ$ apart. Then say which of these statements is false: "$u\cdot v$ is a number," "$u\cdot v=0$ for nonzero arrows means perpendicular," "$u\cdot v$ is an arrow along $v$."
>
> > [!check]- Answer & Why  
> > (a) positive, since the shadow is with $v$ ($\cos30^\circ>0$). (b) zero, since the shadow is a point. (c) negative, since $\cos150^\circ<0$ and the shadow is against $v$. The false statement is "$u\cdot v$ is an arrow along $v$": it is a number. The other two are true.

> [!question] 3. Novel transfer  
> Let $u=(5,-7)$ and $v=(0,-2)$. Find $u\cdot v$ by sketching and using shadows. Then say whether $u=(0,-9)$ is perpendicular to $w=(7,0)$.
>
> > [!check]- Answer & Why  
> > $v$ points straight down, so its line is the vertical axis and the light rays are horizontal. The tip $(5,-7)$ slides to $(0,-7)$. The shadow points down, the same way as $v$, so its signed length is $+7$. $|v|=2$, so $u\cdot v = 7\times2 = 14$. For the second part, the tip of $(0,-9)$ dropped onto the horizontal line through $w$ lands at the origin, so the shadow is a point and the dot product is $0$. Both arrows are nonzero, so they are perpendicular.

> [!question] 4. Spiral link (angles, cosine, sine)  
> $|u|=10$, $|v|=2$, and the angle between them is $150^\circ$. Find $u\cdot v$. What does the sign tell you about the sketch?
>
> > [!check]- Answer & Why  
> > The signed shadow length is $10\cos150^\circ = 10\times\left(-\tfrac{\sqrt3}{2}\right) = -5\sqrt3$. Multiplying by $|v|=2$ gives $u \cdot v = -10\sqrt3$. The negative sign says the shadow points against $v$, so $u$ leans away from $v$. That is expected for an angle past $90^\circ$, where the unit-circle cosine is negative.

---

### Retention Anchors

- **Primitives:** projection = shadow of $u$ on the line through $v$, found by a perpendicular drop; signed length = $+$, $-$, or $0$ by direction; $u\cdot v$ = (signed shadow length) $\times$ $|v|$.
- **Causal edges:**
  - the shadow throws away the sideways part, so only agreement with $v$'s direction remains;
  - $|v|\ge0$, so the shadow's direction alone fixes the sign;
  - a point-shadow means a right angle, so $u\cdot v=0$ goes with perpendicular for nonzero arrows.
- **Sign reading:** positive = leaning together, zero = perpendicular, negative = leaning apart.
- **Refuted misconception:** the dot product is **not** a vector. Two arrows go in, one number comes out; the shadow is only a step along the way.
- **Looking ahead:** the next unit derives a way to compute this number directly from the components of the two vectors, without drawing the shadow.

## Deriving the Component Formula

## Deriving the Component Formula

### Advance Organizer

**Where you are:** Chapter 1 (Vectors: Arrows First, Numbers Second), Unit 18 of 53. You can already add, scale, and subtract arrows, find lengths, and compute a dot product *geometrically*.

**Two quick refreshers:**

- **ch01.it05 (Dot Product as a Shadow):** $\vec u \cdot \vec v$ = (signed length of $\vec u$'s shadow on the line of $\vec v$) × $\|\vec v\|$. The sign is positive if the shadow points the same way as $\vec v$, negative if it points backward, and zero if $\vec u \perp \vec v$.
- **ch01.it03 (Deriving Vector Algebra Rules):** We proved rules like $c(\vec u + \vec w) = c\vec u + c\vec w$ by checking them piece by piece. Today we prove rules for the dot product the same way, except the "pieces" are shadows.

**The problem this unit solves:** The shadow definition needs an *angle* or a careful drawing. In practice you usually have only components, such as $\vec u = (3, 4)$ and $\vec v = (4, 3)$, and no protractor. By the end of this unit you will:

1. Derive $\vec u \cdot \vec v = u_1 v_1 + u_2 v_2$ *from* the shadow picture.
2. Run it backward to get $\cos\theta$, the angle between two arrows.
3. Compute projections from components alone.

**New terms (4):** standard unit vectors, symmetry and linearity of the dot product, the component formula, and the cosine of the angle between vectors.

---

> [!question] Entry Prediction  
> Split $\vec u = (3, 4)$ into an **east piece** $(3, 0)$ and a **north piece** $(0, 4)$. Do the same to $\vec v = (4, 3)$: east piece $(4, 0)$, north piece $(0, 3)$.  
> If you "dot" every piece of $\vec u$ with every piece of $\vec v$, you get four products: east·east, east·north, north·east, north·north. **Predict which of the four are zero, and why.** Then predict the total.

> [!check]- Answer & Why  
> **east·north and north·east are zero.** An east arrow and a north arrow are perpendicular, so each one's shadow on the other's line is a single point, which has length 0.  
> The survivors are east·east, $(3,0)\cdot(4,0) = 3 \times 4 = 12$ (the arrows lie on the same line, so the shadow *is* the arrow), and north·north, $(0,4)\cdot(0,3) = 4 \times 3 = 12$.  
> **Predicted total: 24.** The rest of this unit justifies the step you just took on faith: that you are *allowed* to split arrows into pieces and add up the dot products.

---

### Concrete-to-Abstract Model

#### Stage 1: The concrete case

You walk a displacement $\vec u = (3, 4)$ metres (3 east, 4 north). A straight path runs in direction $\vec v = (4, 3)$. **How many metres of progress did you make along the path?** That progress is the shadow of $\vec u$ on the path's line, and the shadow definition gives it as $(\vec u \cdot \vec v) / \|\vec v\|$. To compute $\vec u \cdot \vec v$ we still need either an angle or a formula. The steps below build the formula.

#### Stage 2: New concept — the cosine of the angle between vectors

Let $\theta$ be the angle between $\vec u$ and $\vec v$ when both start at the same point. It ranges from $0^\circ$ to $180^\circ$.

Rotate the picture so that $\vec v$'s line is horizontal. The tip of $\vec u$ now sits on a circle of radius $\|\vec u\|$, at angle $\theta$ from the direction of $\vec v$. That circle is the unit circle scaled by $\|\vec u\|$, so the tip is at $\|\vec u\|(\cos\theta, \sin\theta)$. Its shadow on the horizontal line is the first coordinate:

$$
\text{signed shadow length of } \vec u \text{ on } \vec v\text{'s line} = \|\vec u\| \cos\theta
$$

The sign takes care of itself. When $\theta > 90^\circ$, $\cos\theta < 0$, and the shadow points backward. Multiplying by $\|\vec v\|$ gives the **angle form**:

$$
\vec u \cdot \vec v = \|\vec u\|\,\|\vec v\| \cos\theta
$$

This is still the shadow definition, written with a cosine.

#### Stage 3: Three building blocks

**(a) Standard unit vectors.** Name the two length-1 arrows along the axes:

$$
\vec i = (1, 0) \text{ (one step east)}, \qquad \vec j = (0, 1) \text{ (one step north)}
$$

By scalar multiplication and tip-to-tail addition, both of which you already know, any arrow is $u_1$ copies of $\vec i$ followed by $u_2$ copies of $\vec j$:

$$
\vec u = (u_1, u_2) = u_1\vec i + u_2\vec j
$$

Their dot products come straight from the shadow picture:

| Product | Shadow reasoning | Value |
| --- | --- | --- |
| $\vec i \cdot \vec i$ | $\vec i$ lies on its own line, so its shadow has length 1, times $\|\vec i\| = 1$ | $1$ |
| $\vec j \cdot \vec j$ | same reasoning | $1$ |
| $\vec i \cdot \vec j$, $\vec j \cdot \vec i$ | perpendicular, so the shadow is a point | $0$ |

**(b) Symmetry: $\vec u \cdot \vec v = \vec v \cdot \vec u$.** In the angle form, $\|\vec u\|\,\|\vec v\|\cos\theta$, the angle between the two arrows is the same whichever one you measure from, and multiplying numbers is commutative. So swapping the roles of $\vec u$ and $\vec v$ does not change the value. *Shadow of u on v* times $\|\vec v\|$ always equals *shadow of v on u* times $\|\vec u\|$.

**(c) Linearity of the dot product: shadows scale and add.**

- **Scaling rule:** $(c\vec u)\cdot\vec v = c(\vec u \cdot \vec v)$. Stretching $\vec u$ by a factor $c$ stretches its shadow by the same factor $c$. If $c < 0$, the arrow flips and so does its shadow, so the sign flips too.
- **Adding rule:** $(\vec u + \vec w)\cdot\vec v = \vec u\cdot\vec v + \vec w\cdot\vec v$. Place $\vec w$ tip-to-tail after $\vec u$. The shadows also land tip-to-tail on $\vec v$'s line, so the shadow of the sum is the sum of the shadows:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" role="img" aria-label="Shadows add tip-to-tail (svg_diagram)">  
<title>Shadows add tip-to-tail (svg_diagram)</title>  
<line x1="20" y1="220" x2="400" y2="220" stroke="currentColor" stroke-width="1" />  
<text x="330" y="212" font-size="12" fill="currentColor">line of v</text>  
<line x1="40" y1="220" x2="150" y2="140" stroke="currentColor" stroke-width="2" marker-end="url(#ah18)" />  
<text x="78" y="168" font-size="14" fill="currentColor">u</text>  
<line x1="150" y1="140" x2="300" y2="90" stroke="currentColor" stroke-width="2" marker-end="url(#ah18)" />  
<text x="220" y="105" font-size="14" fill="currentColor">w</text>  
<line x1="40" y1="220" x2="300" y2="90" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2,3" marker-end="url(#ah18)" />  
<text x="185" y="168" font-size="13" fill="currentColor">u + w</text>  
<line x1="150" y1="140" x2="150" y2="220" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" />  
<line x1="300" y1="90" x2="300" y2="220" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" />  
<line x1="40" y1="232" x2="150" y2="232" stroke="currentColor" stroke-width="4" />  
<line x1="150" y1="242" x2="300" y2="242" stroke="currentColor" stroke-width="4" />  
<text x="60" y="258" font-size="12" fill="currentColor">shadow of u</text>  
<text x="190" y="262" font-size="12" fill="currentColor">shadow of w</text>  
<text x="20" y="20" font-size="12" fill="currentColor">Shadow of (u + w) = shadow of u, then shadow of w, laid end to end</text>  
</svg>

If $\vec w$ pointed backward along the line, its shadow would be negative and would subtract. The rule still holds because the lengths are *signed*. Symmetry then carries both rules over to the second slot: $\vec u\cdot(c\vec v) = c(\vec u\cdot\vec v)$ and $\vec u\cdot(\vec v + \vec w) = \vec u\cdot\vec v + \vec u\cdot\vec w$.

#### Stage 4: The derivation

Write both arrows as pieces and use the adding and scaling rules in each slot:

$$
\vec u\cdot\vec v = (u_1\vec i + u_2\vec j)\cdot(v_1\vec i + v_2\vec j)
$$

Expanding gives four terms, laid out as a grid:

|  | $v_1\vec i$ | $v_2\vec j$ |
| --- | --- | --- |
| $u_1\vec i$ | $u_1v_1(\vec i\cdot\vec i) = u_1v_1 \cdot 1$ | $u_1v_2(\vec i\cdot\vec j) = 0$ |
| $u_2\vec j$ | $u_2v_1(\vec j\cdot\vec i) = 0$ | $u_2v_2(\vec j\cdot\vec j) = u_2v_2 \cdot 1$ |

The off-diagonal terms are zero because $\vec i \perp \vec j$. The diagonal terms are plain products because $\vec i$ and $\vec j$ have length 1. This gives the **component formula**:

$$
\boxed{\vec u\cdot\vec v = u_1v_1 + u_2v_2}
$$

```mermaid
flowchart TD
  A["Shadow definition: u·v = signed shadow of u on v's line × ‖v‖"] --> B["Angle form: u·v = ‖u‖ ‖v‖ cos θ"]
  A --> C["Unit-vector table: i·i = 1, j·j = 1, i·j = 0"]
  B --> D["Symmetry: u·v = v·u"]
  A --> E["Linearity: shadows scale and add"]
  F["Components: u = u1 i + u2 j"] --> G["Component formula: u·v = u1v1 + u2v2"]
  C --> G
  D --> G
  E --> G
  G --> H["cos θ = u·v / (‖u‖ ‖v‖)"]
  B --> H
  G --> I["Projection of u onto v = (u·v / ‖v‖²) v"]
```

**Invariant:** The component formula introduces nothing new. It is the shadow definition, calculated piece by piece. Every route through the diagram leads back to the top box.

#### Stage 5: Running the formula backward

| Want | Formula | Where it comes from |
| --- | --- | --- |
| Angle between arrows | $\cos\theta = \dfrac{\vec u\cdot\vec v}{\|\vec u\|\,\|\vec v\|}$ | Solve the angle form for $\cos\theta$ |
| Signed shadow length of $\vec u$ on $\vec v$ | $\dfrac{\vec u\cdot\vec v}{\|\vec v\|}$ | Shadow definition, divided by $\|\vec v\|$ |
| Projection (shadow as an arrow) | $\dfrac{\vec u\cdot\vec v}{\|\vec v\|^2}\,\vec v$ | Shadow length × unit vector $\dfrac{\vec v}{\|\vec v\|}$ |

**Back to the walk:** $\vec u\cdot\vec v = 3(4) + 4(3) = 24$, and $\|\vec u\| = \|\vec v\| = 5$. So $\cos\theta = \tfrac{24}{25} = 0.96$, and your progress along the path is $\tfrac{24}{5} = 4.8$ metres.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: $\vec u = (5, 1)$, $\vec v = (2, 3)$

Find the angle between the arrows and the projection of $\vec u$ onto $\vec v$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Dot product | $5(2) + 1(3) = 13$ | Component formula. Pair east with east and north with north; the cross terms are already gone. |
| 2. Lengths | $\|\vec u\| = \sqrt{26}$, $\|\vec v\| = \sqrt{13}$ | Pythagorean theorem on the components |
| 3. Cosine | $\cos\theta = \dfrac{13}{\sqrt{26}\sqrt{13}} = \dfrac{13}{\sqrt{338}} = \dfrac{13}{13\sqrt 2} = \dfrac{1}{\sqrt2}$ | Angle form solved for $\cos\theta$; $338 = 169 \times 2$ |
| 4. Angle | $\theta = 45^\circ$ | Key angle value: $\cos 45^\circ = \tfrac{1}{\sqrt2}$ |
| 5. Projection | $\dfrac{13}{13}(2,3) = (2, 3)$ | $\|\vec v\|^2 = 13$; the shadow happens to equal $\vec v$ exactly |
| 6. Self-check | $\vec u - \text{proj} = (3, -2)$; $(3,-2)\cdot(2,3) = 6 - 6 = 0$ ✓ | The part of $\vec u$ left over after removing the shadow must be perpendicular to $\vec v$. The perpendicularity test confirms it. |

#### Faded example: $\vec u = (-3, 1)$, $\vec v = (2, 1)$

Given: $\|\vec u\| = \sqrt{10}$ and $\|\vec v\| = \sqrt5$.

> [!question] Faded Step  
> Complete steps 1, 3, 4, 5, and 6 from the worked example. Before you calculate, predict: is $\theta$ acute or obtuse? Look at which way $\vec u$ points compared with $\vec v$.

> [!check]- Answer & Why  
> **Prediction:** $\vec u$ points mostly west and $\vec v$ points mostly east, so the shadow points backward and $\theta$ is obtuse.
>
> 1. $\vec u\cdot\vec v = (-3)(2) + (1)(1) = -5$. The negative sign is the backward shadow showing up in the numbers.
> 2. $\cos\theta = \dfrac{-5}{\sqrt{10}\sqrt5} = \dfrac{-5}{\sqrt{50}} = \dfrac{-5}{5\sqrt2} = -\dfrac{1}{\sqrt2}$
> 3. $\theta = 135^\circ$, because $\cos 135^\circ = -\tfrac{1}{\sqrt2}$.
> 4. Projection $= \dfrac{-5}{5}(2,1) = (-2, -1)$. It points *against* $\vec v$, as a negative shadow should.
> 5. Check: $\vec u - \text{proj} = (-1, 2)$, and $(-1,2)\cdot(2,1) = -2 + 2 = 0$ ✓

#### Misconception repair

> **Misconception [Inference]:** "The component formula $u_1v_1 + u_2v_2$ is a separate number-crunching rule that has nothing to do with the shadow picture."

**Why it's tempting:** The formula contains no angles and no drawings, so it looks like a different operation that happens to share the name "dot product."

**Refutation using the walk example:** Calculate $\vec u = (3,4)$ dotted with $\vec v = (4,3)$ in three ways.

- **Pieces of the shadow:** $\vec u$'s east piece $(3,0)$ contributes $(3,0)\cdot(4,3) = 3 \times 4 = 12$. By symmetry, this is the shadow of $\vec v$ on the east axis (length 4) times the length of $(3,0)$, which is 3. The north piece $(0,4)$ contributes $4 \times 3 = 12$. Added tip-to-tail, the shadows give 24.
- **Component formula:** $3(4) + 4(3) = 24$. This is the same two contributions, written in one line.
- **Protractor:** $\vec u$ sits about $53^\circ$ above east and $\vec v$ about $37^\circ$, so $\theta \approx 16^\circ$. Then $5 \times 5 \times \cos 16^\circ \approx 25 \times 0.96 = 24$.

All three agree because they are one calculation. Each term $u_kv_k$ is the contribution of one axis-piece's shadow. The formula is the shadow picture with the perpendicular cross terms already removed.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **(a) Causal explanation.** In two or three sentences, say which property of $\vec i$ and $\vec j$ makes the cross terms vanish, and which property turns the diagonal terms into plain products $u_1v_1$ and $u_2v_2$. If $\vec i\cdot\vec j$ were $\tfrac12$ instead of 0, what would happen to the formula?
>
> **(b) Novel application.** A ramp runs in direction $\vec v = (4, 3)$. A box is pushed with $\vec u = (2, 9)$. Find (i) $\cos\theta$, (ii) the signed shadow length of the push along the ramp, (iii) the projection vector, and (iv) a check that confirms your answer.
>
> **(c) Transfer.** Find the number $k$ for which $(k, 2)$ is perpendicular to $(3, -6)$.

> [!check]- Answer & Why  
> **(a)** The cross terms vanish because $\vec i \perp \vec j$: each one's shadow on the other's line is a point, so $\vec i\cdot\vec j = 0$. The diagonal terms become plain products because $\vec i$ and $\vec j$ have length 1, so $\vec i\cdot\vec i = \vec j\cdot\vec j = 1$. If $\vec i\cdot\vec j$ were $\tfrac12$, the off-diagonal cells of the grid would survive and the formula would gain an extra term $\tfrac12(u_1v_2 + u_2v_1)$. The short formula depends on perpendicular, unit-length axis arrows.
>
> **(b)** $\vec u\cdot\vec v = 2(4) + 9(3) = 35$, $\|\vec v\| = 5$, $\|\vec u\| = \sqrt{85}$.  
> (i) $\cos\theta = \dfrac{35}{5\sqrt{85}} = \dfrac{7}{\sqrt{85}} \approx 0.76$. This is positive, so the angle is acute and the push helps along the ramp.  
> (ii) Shadow length $= \tfrac{35}{5} = 7$.  
> (iii) Projection $= \tfrac{35}{25}(4,3) = (5.6,\ 4.2)$.  
> (iv) $\vec u - \text{proj} = (-3.6,\ 4.8)$, and $(-3.6)(4) + (4.8)(3) = -14.4 + 14.4 = 0$ ✓. The leftover part is perpendicular to the ramp. As a second check, $\|(5.6, 4.2)\| = \sqrt{31.36 + 17.64} = \sqrt{49} = 7$, which matches (ii).
>
> **(c)** Perpendicular means the dot product is 0: $3k + 2(-6) = 0$, so $3k = 12$ and $k = 4$. Check: $(4,2)\cdot(3,-6) = 12 - 12 = 0$ ✓. The component formula turns a geometric condition (perpendicular) into one equation you can rearrange.

---

### Retention Anchors

**Core primitives**

- $\vec i = (1,0)$, $\vec j = (0,1)$, and $\vec u = u_1\vec i + u_2\vec j$.
- $\vec i\cdot\vec i = \vec j\cdot\vec j = 1$ and $\vec i\cdot\vec j = 0$.
- Angle form: $\vec u\cdot\vec v = \|\vec u\|\,\|\vec v\|\cos\theta$.
- Component formula: $\vec u\cdot\vec v = u_1v_1 + u_2v_2$.

**Causal edges**

- Shadow on the scaled unit circle → $\|\vec u\|\cos\theta$ → angle form → symmetry.
- Shadows stretch with the arrow and add tip-to-tail → the scaling and adding rules (linearity of the dot product).
- Symmetry + linearity + the unit-vector table → the four-term grid, in which the cross terms die → component formula.
- Component formula run backward → $\cos\theta$, shadow length, projection.
- Perpendicularity test on $\vec u - \text{proj}$ → a built-in self-check for every projection.

**Boundary conditions**

- The short formula relies on the axis arrows being perpendicular *and* length 1. Remove either fact and extra or rescaled terms appear.
- $\cos\theta$ and the projection are undefined when either vector (for projection, $\vec v$) is the zero vector, because the denominator is 0 and the zero arrow has no direction.
- $\theta$ lies between $0^\circ$ and $180^\circ$. The sign of $\vec u\cdot\vec v$ tells you whether the angle is acute (+), right (0), or obtuse (−).
- The dot product is a **number**. The projection is an **arrow**. Don't mix them up.

**Next:** ch01.it07, Unaided Vector Workshop. You will apply everything from Chapter 1 without worked scaffolds.

## Unaided Vector Workshop

## Unaided Vector Workshop

### Advance Organizer

**Goal.** Take a picture or a word problem, decide which vector operation answers it, compute by hand, and then use a rough sketch to catch any answer that cannot be right.

**What you already own.** Add, scale, and subtract arrows (ch01.it02). Length and unit vectors (ch01.it04). The component formula from ch01.it06, in one sentence: $\mathbf{u}\cdot\mathbf{v}=u_1v_1+u_2v_2$, and this number equals $\|\mathbf{u}\|\,\|\mathbf{v}\|\cos\theta$, where $\theta$ is the angle between the arrows.

**Two new skills.**

1. *Choosing an operation from a geometric question*: reading "how far?", "how much along?", "are they perpendicular?" and matching each to one tool you already have.
2. *Sketch-based sanity check*: a rough drawing, made *before* computing, used to reject answers that are impossible. A sketch cannot prove a number is exactly right. It can prove a number is wrong.

**When this applies.** Any time a problem hands you arrows, points, directions, or "how much of this pushes that way," and you have to pick a formula yourself.

> [!question] Entry Prediction  
> A student must find the length of the shadow that the arrow $\mathbf{p}=(3,4)$ casts onto the direction $\mathbf{d}=(2,0)$. She computes $\mathbf{p}\cdot\mathbf{d}=3\cdot 2+4\cdot 0=6$ and reports "the shadow is 6 long."  
> Without computing anything else, sketch $\mathbf{p}$ and $\mathbf{d}$. What should the shadow length be, and can 6 possibly be right?
>
> > [!check]- Answer & Why  
> > Sketch $\mathbf{p}$ going 3 right and 4 up. Its shadow on the horizontal direction is what remains when you drop it straight down: it reaches 3 to the right. So the shadow length is **3**.  
> > Six is impossible for a second reason too: $\mathbf{p}$ itself has length $\sqrt{3^2+4^2}=5$, and a shadow can never be longer than the arrow that casts it.  
> > The formula was a real one, applied to the wrong ingredient. The shadow recipe from ch01.it05 needs a **unit** direction. $\mathbf{d}=(2,0)$ has length 2, so the dot product came out doubled. Normalizing first gives $\hat{\mathbf{d}}=(1,0)$, and $\mathbf{p}\cdot\hat{\mathbf{d}}=3$.

### Conceptual Why + Worked Example

**Why the steps work.** Each vector operation answers exactly one kind of geometric question. If you can name the question, the operation is not a guess.

| The question in words | What it is asking | Operation |
| --- | --- | --- |
| Net result of two moves in a row | Arrows joined tip to tail | Add components |
| From point $P$ to point $Q$ | Arrow starting at $P$, ending at $Q$ | $Q-P$ (end minus start) |
| How long / how far | Size of an arrow | Length $\sqrt{x^2+y^2}$ |
| Same way, but size 1 | Direction only | Divide by the length |
| How much of $\mathbf{p}$ points along $\mathbf{d}$ | Shadow length | $\mathbf{p}\cdot\hat{\mathbf{d}}$ |
| Are they at right angles | Angle is $90^\circ$ | Dot product equals 0 |
| What angle between them | $\theta$ | $\cos\theta=\dfrac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$ |

**Why a sketch earns its place.** A formula carries no warning label. It will happily return 6 when the truth is 3. A sketch gives three free tests:

- **Direction test:** does the answer arrow point into the right region of the picture?
- **Size test:** is the answer too big or too small to fit? (A shadow is never longer than its arrow.)
- **Sign test:** arrows that mostly point the same way give a positive dot product, mostly opposite ways give a negative one, and exactly perpendicular arrows give zero.

**Worked example.** *A push of $\mathbf{p}=(5,5)$ acts on a cart that can only roll up a ramp in direction $\mathbf{d}=(3,4)$. How much of the push acts along the ramp, as a length and as an arrow?*

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 290" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Sketch of p=(5,5), ramp direction d=(3,4), and the shadow s of p on the ramp direction</title>  
<line x1="40" y1="260" x2="310" y2="260" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<line x1="40" y1="260" x2="40" y2="15" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<line x1="40" y1="260" x2="160" y2="100" stroke="currentColor" stroke-opacity="0.5" stroke-width="2" marker-end="url(#ah)" />  
<text x="166" y="112" fill="currentColor">d = (3, 4)</text>  
<line x1="40" y1="260" x2="240" y2="60" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="246" y="68" fill="currentColor">p = (5, 5)</text>  
<line x1="40" y1="260" x2="208" y2="36" stroke="`#1f6feb`" stroke-width="3" marker-end="url(#ahb)" />  
<text x="150" y="28" fill="`#1f6feb`">shadow s</text>  
<line x1="240" y1="60" x2="208" y2="36" stroke="currentColor" stroke-dasharray="4 3" stroke-width="1.5" />  
<polyline points="203.2,42.4 209.6,47.2 214.4,40.8" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="300" y="276" fill="currentColor">x</text>  
<text x="46" y="22" fill="currentColor">y</text>  
</svg>

**Step 0: sketch first.** $\mathbf{p}$ points up-right at $45^\circ$. $\mathbf{d}$ is steeper, about $53^\circ$. The two are close, so the shadow should be *almost as long as $\mathbf{p}$* and point the same way as $\mathbf{d}$. Predictions: shadow length a little under $\|\mathbf{p}\|\approx 7.07$, direction up-right and steep.

**Step 1: choose the operation.** "How much of $\mathbf{p}$ acts along $\mathbf{d}$" is the shadow question, so: normalize $\mathbf{d}$, then dot.

**Step 2: normalize.** $\|\mathbf{d}\|=\sqrt{9+16}=5$, so $\hat{\mathbf{d}}=\left(\tfrac35,\tfrac45\right)$. *Rationale:* the dot product only measures a shadow when the direction it is measured against has length 1.

**Step 3: shadow length.** $\mathbf{p}\cdot\hat{\mathbf{d}}=5\cdot\tfrac35+5\cdot\tfrac45=3+4=7$.

**Step 4: shadow arrow.** Scale the unit direction by that length: $\mathbf{s}=7\left(\tfrac35,\tfrac45\right)=\left(\tfrac{21}{5},\tfrac{28}{5}\right)=(4.2,\,5.6)$.

**Step 5: check against the sketch.** Length 7 is a little under 7.07 ✓. $\mathbf{s}$ is a positive multiple of $\mathbf{d}$, so it points up-right and steep ✓.

**Step 6: check by an independent route.** The leftover part is $\mathbf{p}-\mathbf{s}=(0.8,\,-0.6)$. Its dot product with $\mathbf{d}$ is $2.4-2.4=0$, so the dashed segment in the sketch really is perpendicular ✓. Pythagoras agrees: $7^2+1^2=50=\|\mathbf{p}\|^2$ ✓ (the leftover has length $\sqrt{0.64+0.36}=1$).

### Faded Example

*A skier glides in direction $\mathbf{a}=(1,1)$. A cliff edge runs in direction $\mathbf{c}=(0,5)$. What angle do the two directions make?*

Fill in each blank before opening the answer.

1. **Sketch.** $\mathbf{a}$ points toward ______; $\mathbf{c}$ points toward ______. My estimate of the angle: ______.
2. **Choose.** The question is "what angle," so the tool is ______.
3. **Compute.** $\mathbf{a}\cdot\mathbf{c}=$ ______. $\|\mathbf{a}\|=$ ______. $\|\mathbf{c}\|=$ ______.
4. **Finish.** $\cos\theta=$ ______, so $\theta=$ ______.
5. **Check.** Does $\theta$ match the estimate from step 1? Is $\cos\theta$ allowed to have this value?

> [!question] Faded Example: fill the blanks  
> Complete steps 1 to 5 on paper, then compare.
>
> > [!check]- Answer & Why
> >
> > 1. $\mathbf{a}$ points up-right, exactly between east and north. $\mathbf{c}$ points straight north. The gap is half of a right angle, so about $45^\circ$.
> > 2. The formula $\cos\theta=\dfrac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$.
> > 3. $\mathbf{a}\cdot\mathbf{c}=1\cdot0+1\cdot5=5$. $\|\mathbf{a}\|=\sqrt2$. $\|\mathbf{c}\|=5$.
> > 4. $\cos\theta=\dfrac{5}{\sqrt2\cdot5}=\dfrac1{\sqrt2}$, which is the cosine of $45^\circ$, so $\theta=45^\circ$.
> > 5. Matches the sketch ✓. The value $\tfrac{1}{\sqrt2}\approx0.71$ lies between $-1$ and $1$ ✓, and it is positive, as the sign test predicts for arrows that mostly point the same way.
> >
> > *Why the lengths are in the denominator:* the dot product grows when either arrow is stretched, but the angle does not. Dividing by both lengths removes the stretching and leaves only the angle.

### Boundary Conditions & Failure Modes

The procedure "sketch, choose, compute, check" breaks in these places:

| Failure | What goes wrong | Sketch catches it? |
| --- | --- | --- |
| Dotting with a non-unit direction | Shadow is multiplied by the direction's length (the entry prediction) | Yes: size test |
| Subtracting in the wrong order ($P-Q$ for "from $P$ to $Q$") | Arrow points backward | Yes: direction test |
| Normalizing or finding an angle with $\mathbf{0}=(0,0)$ | Division by length 0 is impossible, and the zero arrow has no direction | No: there is nothing to draw. Notice it in the numbers. |
| Getting $\cos\theta$ above 1 or below $-1$ | Arithmetic slip somewhere | Yes: no angle gives such a value |
| A negative shadow length | Not an error: the push points *against* the ramp direction | Yes: sign test tells you to expect it |

**Limits of the sketch.** A hand sketch separates 3 from 6. It cannot separate 7 from 7.1. After the sketch passes, use a numeric check as well: a perpendicular leftover (dot equals 0), or Pythagoras on the pieces, as in Step 6.

**Limits of the method.** If the problem gives *no* geometric question you can name, do not guess a formula. Re-read until you can say it as "how long," "how much along," "at what angle," or "from here to there."

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part 1: Unassisted problem  
> A sailboat's heading is $\mathbf{h}=(4,3)$. The wind pushes with $\mathbf{w}=(1,7)$.  
> (a) Sketch first: roughly how big should the along-heading part of the wind be compared with $\|\mathbf{w}\|$?  
> (b) Find the length of the part of the wind that acts along the heading.  
> (c) Find that part as an arrow, and check the leftover part with a dot product.
>
> > [!check]- Answer & Why  
> > (a) $\mathbf{w}$ points almost straight up, $\mathbf{h}$ points right and up at about $37^\circ$. The angle between them is large (about $45^\circ$), so the shadow should be noticeably shorter than $\|\mathbf{w}\|=\sqrt{50}\approx7.07$. Something around 5 is plausible.  
> > (b) Shadow question, so normalize $\mathbf{h}$ first: $\|\mathbf{h}\|=5$, $\hat{\mathbf{h}}=(0.8,\,0.6)$. Then $\mathbf{w}\cdot\hat{\mathbf{h}}=0.8+4.2=\mathbf{5}$.  
> > (c) $\mathbf{s}=5(0.8,0.6)=\mathbf{(4,3)}$. Leftover: $\mathbf{w}-\mathbf{s}=(-3,\,4)$. Check: $(-3,4)\cdot(4,3)=-12+12=0$ ✓ perpendicular. Pythagoras: $5^2+5^2=50=\|\mathbf{w}\|^2$ ✓.
> >
> > *Why this works:* the wind splits into one part along the heading and one part at a right angle to it. Only the first part drives the boat forward.

> [!question] Part 2: Transfer (new situation)  
> Three buoys sit at $P=(1,1)$, $Q=(5,4)$, and $R=(-2,5)$.  
> (a) Is the path from $P$ to $Q$ at a right angle to the path from $P$ to $R$?  
> (b) How far apart are $Q$ and $R$? Give the answer two ways, one using subtraction and length, and one using your answer to (a).
>
> > [!check]- Answer & Why  
> > (a) "From $P$ to $Q$" means end minus start: $Q-P=(4,3)$ and $R-P=(-3,4)$. The test is the dot product: $4(-3)+3(4)=-12+12=0$. **Yes, perpendicular.** The sketch agrees: one arrow leans right and up, the other leans left and up, and the corner looks square.  
> > (b) First way: $R-Q=(-7,\,1)$, length $\sqrt{49+1}=\sqrt{50}=5\sqrt2$. Second way: the two paths from $P$ have lengths $5$ and $5$ and meet at a right angle, so the Pythagorean theorem gives $\sqrt{25+25}=\sqrt{50}$ ✓.
> >
> > *Why two ways agree:* the dot-product test and the Pythagorean theorem are two views of the same right angle. When they agree, you have independent confirmation. If they ever disagree, one of them has an arithmetic slip, and the sketch helps you find which.

### Retention Anchors

**Decision triggers (question word → tool).**

- "From here to there" → end minus start.
- "How long / how far" → length.
- "Which way, size 1" → divide by length.
- "How much along" → normalize the direction, then dot.
- "Right angle?" → dot product equals 0.
- "What angle?" → dot over product of lengths, then match a cosine value.

**Invariants (true no matter the numbers).**

- A shadow is never longer than the arrow casting it.
- A shadow arrow is a multiple of the direction it lies along. Its multiplier is positive if the two arrows mostly agree and negative if they mostly oppose.
- Original arrow $=$ shadow $+$ leftover, and the leftover is perpendicular to the direction.
- $\cos\theta$ always lies between $-1$ and $1$.

**Common error traps.**

- Dotting with a direction you did not normalize.
- Subtracting in the wrong order.
- Trusting a formula because it is familiar. The formula is only as good as the ingredients you feed it, and the sketch is how you audit them.
- Skipping the sketch because "it's just arithmetic." The sketch takes ten seconds and is the only check that is independent of the formula you chose.

## Chapter 1 Synthesis: Vectors: Arrows First, Numbers Second

This sheet ties the whole chapter together. The units you studied one at a time are really one toolkit, and the practice set below mixes them on purpose so you have to decide which tool a question needs.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Vector = a movement (arrow)<br/>components = tip minus tail"]
    B["Add, scale, subtract<br/>tip-to-tail, c times each component"]
    C["Algebra rules<br/>commute, distribute<br/>proved one position at a time"]
    D["Length<br/>square, add, square root<br/>(Pythagoras)"]
    E["Unit vector<br/>divide by length<br/>direction kept, size = 1"]
    F["Dot product as a shadow<br/>signed shadow length times length of v"]
    G["Component formula<br/>u1 v1 + u2 v2"]
    H["Answers without drawing<br/>perpendicular test, angle,<br/>projection, how much along"]
    I["Sketch check<br/>independent audit of every answer"]

    A -->|"movements can be combined"| B
    B -->|"number rules carry over per position"| C
    A -->|"components give the legs of a right triangle"| D
    D -->|"scaling by 1/length"| E
    B -->|"shadows stretch and add like arrows"| F
    D -->|"length of v scales the shadow"| F
    F -->|"symmetry + linearity + i, j table"| G
    C -->|"justifies the algebra in the grid"| G
    E -->|"direction of v for shadows"| H
    G -->|"run backward"| H
    H -->|"always compare against"| I
    I -.->|"catches wrong order, unnormalized direction"| A
```

**How to read the map:** everything starts with the arrow-and-numbers idea in the top box. Length and the dot product are two different measurements built on top of it. The component formula is what turns the dot product from a picture into a fast calculation. Finally, the sketch loops back to check everything.

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Vector** vs **point** | A: the question is about a *movement* ("how far and which way did I go?") | B: the question is about a *location* ("where am I?") | Treating a vector as a place. The two share numbers only when the tail is the origin, so a shifted arrow looks like a "different" vector when it is the same one. |
| **$\mathbf{u}-\mathbf{v}$** vs **$\mathbf{v}-\mathbf{u}$** | A: you want the arrow from the tip of $\mathbf{v}$ to the tip of $\mathbf{u}$ | B: you want the arrow from the tip of $\mathbf{u}$ to the tip of $\mathbf{v}$ (the opposite arrow) | Subtracting in the wrong order flips the direction. Check: difference $+$ the subtracted vector must give the other one. |
| **Scaling by $c$** vs **length of $c\mathbf{u}$** | A: you want the new *arrow*, with every component multiplied by $c$ (a negative $c$ reverses it) | B: you want the new *length*, which is $\lvert c\rvert$ times the old length | Letting a negative sign leak into length. Length is never negative. |
| **Length** vs **unit vector** | A: the question asks "how long?" and the answer is one non-negative number | B: the question asks "which way, size 1?" and the answer is an arrow | Stopping at the length when an arrow was asked for, or forgetting that the zero vector cannot be normalized. |
| **Sum of lengths** vs **length of the sum** | A: you want the total distance walked (add the lengths) | B: you want the straight-line distance from start to finish (add the vectors, then take the length) | Assuming they are equal. They match only when the arrows point the same way. Otherwise the sum is the shortcut. |
| **Dot product** vs **projection** | A: you want a single *number* that reports agreement between two directions | B: you want an *arrow* lying along $\mathbf{v}$ that is the shadow of $\mathbf{u}$ | Writing an arrow as the answer to a dot product, or a number as the answer to a projection. |
| **Dot with $\mathbf{v}$** vs **dot with the unit vector of $\mathbf{v}$** | A: you want the shadow length *scaled by* $\lvert\mathbf{v}\rvert$ | B: you want the plain signed shadow length ("how much along") | Dotting with an un-normalized direction gives an answer that is too big by a factor of $\lvert\mathbf{v}\rvert$. |
| **Angle form** vs **component formula** | A: you know the lengths and the angle ($\lvert\mathbf{u}\rvert\lvert\mathbf{v}\rvert\cos\theta$) | B: you know the components ($u_1v_1+u_2v_2$) | Using the short formula on arrows that are not measured along perpendicular unit axes, or trying to compute the angle form without knowing $\theta$. |

### Interleaved Practice Set

Each problem below mixes ideas from different units, so before computing, ask yourself: *which question word am I looking at, and which tool does it call for?* Sketch first, then compute.

> [!question]  
> **Problem 1: The hiker's leg.** A hiker walks from point $A(2,5)$ to point $B(5,1)$.  
> (a) Write the movement as a vector.  
> (b) How long is the movement?  
> (c) Give the unit vector pointing the same way, and check that it really has length 1.

> [!check]- Answer & Why  
> (a) Tip minus tail: $(5-2,\;1-5)=(3,-4)$. Right 3, down 4 (down is negative).
>
> (b) Square, add, root: $\sqrt{3^2+(-4)^2}=\sqrt{9+16}=\sqrt{25}=5$.
>
> (c) Divide by the length: $\left(\tfrac{3}{5},\,-\tfrac{4}{5}\right)$. Check: $\tfrac{9}{25}+\tfrac{16}{25}=\tfrac{25}{25}=1$ ✓.
>
> **Why:** "From here to there" means end minus start, "how long" means length, and "same way, size 1" means divide by the length. The unit vector keeps the signs of the components (right and down) because dividing by a positive number never flips direction.

> [!question]  
> **Problem 2: Subtract, then interpret.** Let $\mathbf{u}=(2,1)$ and $\mathbf{v}=(-1,3)$.  
> (a) Compute $\mathbf{u}-\mathbf{v}$ and verify it by adding $\mathbf{v}$ back.  
> (b) Compute $\mathbf{u}\cdot\mathbf{v}$. What does its sign tell you about the angle between the arrows?  
> (c) Is the length of $\mathbf{u}+\mathbf{v}$ equal to $\lvert\mathbf{u}\rvert+\lvert\mathbf{v}\rvert$? Explain without a long calculation.

> [!check]- Answer & Why  
> (a) $\mathbf{u}-\mathbf{v}=(2-(-1),\;1-3)=(3,-2)$. Check: $(3,-2)+(-1,3)=(2,1)=\mathbf{u}$ ✓. A common slip is $2-(-1)=1$, but it is $3$.
>
> (b) $\mathbf{u}\cdot\mathbf{v}=2(-1)+1(3)=-2+3=1$. It is positive, so the arrows lean together and the angle is acute (less than $90^\circ$).
>
> (c) No. $\mathbf{u}+\mathbf{v}=(1,4)$ has length $\sqrt{17}\approx4.12$, while $\lvert\mathbf{u}\rvert+\lvert\mathbf{v}\rvert=\sqrt5+\sqrt{10}\approx2.24+3.16=5.40$. The arrows do not point the same way, so the sum arrow is the shortcut across the detour and is shorter.
>
> **Why:** subtraction has a built-in check (difference plus the subtracted vector), the sign of a dot product reports the angle type, and lengths only add when the arrows are perfectly aligned.

> [!question]  
> **Problem 3: Two students, two claims.** Student A says: "The arrow from $(1,1)$ to $(4,3)$ and the arrow from $(0,0)$ to $(3,2)$ are different vectors, because they start in different places." Student B says: "I tested $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ with $\mathbf{u}=(1,2)$, $\mathbf{v}=(3,4)$, $c=2$ and both sides matched, so the rule is proven." Decide whether each student is right, and explain why.

> [!check]- Answer & Why  
> **Student A is wrong.** First arrow: $(4-1,\;3-1)=(2,2)$... let us compute carefully: $(4-1,\;3-1)=(3,2)$. Second arrow: $(3-0,\;2-0)=(3,2)$. The components match, so it is the **same** vector, just drawn in two places. Equality means equal components and nothing else.
>
> **Student B is wrong about the proof, though the rule itself is true.** One passing example cannot prove a rule for all vectors (a single failing example *would* disprove one). The proof is symbolic: in each position, $c(u_i+v_i)=cu_i+cv_i$ by the ordinary number rule, so the vector statement holds for every $\mathbf{u}$, $\mathbf{v}$, and $c$.
>
> **Why:** a vector is a movement, so its starting place does not matter. A derivation proves, and an example only illustrates.

> [!question]  
> **Problem 4: How much along, and is the leftover sideways?** Let $\mathbf{u}=(7,1)$ and $\mathbf{v}=(3,4)$.  
> (a) How much of $\mathbf{u}$ lies *along* $\mathbf{v}$ (the signed shadow length)?  
> (b) Write the projection of $\mathbf{u}$ onto $\mathbf{v}$ as an arrow, then find the leftover arrow $\mathbf{u}-\text{proj}$.  
> (c) Show that the leftover is perpendicular to $\mathbf{v}$, and find the angle between $\mathbf{u}$ and $\mathbf{v}$.

> [!check]- Answer & Why  
> (a) "How much along" means normalize the direction, then dot. $\lvert\mathbf{v}\rvert=\sqrt{9+16}=5$, so the direction is $\left(\tfrac35,\tfrac45\right)$. Then $\mathbf{u}\cdot\left(\tfrac35,\tfrac45\right)=\tfrac{21}{5}+\tfrac{4}{5}=5$. The shadow has signed length $5$ (positive, so the arrows lean together). Dotting with $\mathbf{v}$ directly would give $25$, which is too big by a factor of $\lvert\mathbf{v}\rvert=5$.
>
> (b) Projection $=5\cdot\left(\tfrac35,\tfrac45\right)=(3,4)$. Leftover $=(7,1)-(3,4)=(4,-3)$.
>
> (c) $(4,-3)\cdot(3,4)=12-12=0$ ✓, so the leftover is perpendicular to $\mathbf{v}$. For the angle: $\cos\theta=\dfrac{\mathbf{u}\cdot\mathbf{v}}{\lvert\mathbf{u}\rvert\lvert\mathbf{v}\rvert}=\dfrac{25}{\sqrt{50}\cdot5}=\dfrac{5}{5\sqrt2}=\dfrac{1}{\sqrt2}$, so $\theta=45^\circ$.
>
> **Why:** original arrow $=$ shadow $+$ leftover, and the leftover is perpendicular to the direction. Also, the shadow length $5$ is less than $\lvert\mathbf{u}\rvert=\sqrt{50}\approx7.07$, as a shadow always must be.

### Novel Transfer Challenge

> [!question]  
> **The scout's walk.** A scout leaves a camp located at the point $(2,1)$ on a map grid (units are kilometers; east and north are positive). She walks two legs: first $\mathbf{a}=(3,4)$, then $\mathbf{b}=(4,-3)$.
>
> (a) Where does she end up (give a point)?  
> (b) How far has she *walked* in total, and how far is she in a straight line from camp? Which is smaller, and why?  
> (c) Are her two legs at a right angle to each other?  
> (d) She wants to walk straight back to camp. Give the return movement as a vector and the unit vector of her return direction (round to two decimals).  
> (e) How much of her total trip points due east, and how does that relate to the idea of a shadow?

> [!check]- Answer & Why  
> (a) First find the total movement by adding vectors tip-to-tail: $\mathbf{a}+\mathbf{b}=(3+4,\;4+(-3))=(7,1)$. Then use "tail plus components gives the tip": $(2,1)+(7,1)=(9,2)$. She ends at the **point** $(9,2)$. Notice that $(7,1)$ is the *movement* and $(9,2)$ is the *location*. They differ because the tail is not the origin.
>
> (b) Walked: $\lvert\mathbf{a}\rvert=\sqrt{9+16}=5$ and $\lvert\mathbf{b}\rvert=\sqrt{16+9}=5$, so $5+5=10$ km. Straight line: $\lvert\mathbf{a}+\mathbf{b}\rvert=\sqrt{49+1}=\sqrt{50}\approx7.07$ km. The straight-line distance is smaller because the legs do not point the same way, so the sum arrow is the shortcut across the detour.
>
> (c) $\mathbf{a}\cdot\mathbf{b}=3(4)+4(-3)=12-12=0$, so yes, the legs are perpendicular. This also matches the shortcut in (b): the three arrows form a right triangle with legs $5$ and $5$ and hypotenuse $\sqrt{25+25}=\sqrt{50}$.
>
> (d) Return movement $=-(\mathbf{a}+\mathbf{b})=(-7,-1)$ (the same length, reversed; the camp minus the finish point, $(2,1)-(9,2)=(-7,-1)$, agrees). Its length is $\sqrt{50}$, so the unit vector is $\dfrac{(-7,-1)}{\sqrt{50}}\approx(-0.99,\,-0.14)$. Check: $0.99^2+0.14^2\approx0.98+0.02=1$ ✓.
>
> (e) "How much along" means dot with the normalized direction. Due east is $(1,0)$, which already has length 1, so $(7,1)\cdot(1,0)=7$. About 7 km of her net movement points east, which is the shadow of her trip on the east-west line (and she also gained 1 km north).
>
> **Why:** this problem uses every unit. Components and tip-minus-tail handle the movements, addition gives the net trip, length and the "sum is a shortcut" boundary compare the distances, the dot product tests the right angle, normalizing gives the direction, and the shadow idea gives the eastward share. A quick sketch confirms each answer.


# Reachability: Span, Independence, and Basis

## Linear Combinations and Span

## Linear Combinations and Span

### Advance Organizer

In Chapter 1 you learned to *do* things with arrows. You added two tip to tail, stretched or flipped one with a number (scalar multiplication), and subtracted one from another. In every case you were handed the arrows and asked for the result.

Chapter 2 turns the question around: **if you are only allowed to use certain arrows as moves, which destinations can you reach?**

This matters because a picture can answer "is this destination reachable?" before you solve any equation. It also tells you when an equation has no solution, so you do not waste effort looking for one.

**Notation used in this unit:**

- An arrow is written with square brackets, $[2,\,1]$: 2 across, 1 up. Its tip, when the tail sits at the origin, is the point $(2,1)$.
- A **scalar** is an ordinary number such as $3$, $-2$, or $\tfrac12$.
- "The plane" means the whole flat sheet of the $x$-$y$ axes, extending forever in every direction.

> [!question] Entry Prediction  
> You start at the origin. You have two kinds of move, and you may use each as many times as you like, backwards or forwards, even in fractions of a move.
>
> **Case 1:** move $\mathbf{a}=[1,\,0]$ (one step east) and move $\mathbf{b}=[0,\,1]$ (one step north). Can you reach $(3,-2)$?
>
> **Case 2:** move $\mathbf{c}=[1,\,2]$ and move $\mathbf{d}=[2,\,4]$. Can you reach $(3,0)$?
>
> Commit to a yes or no for each, with a one-line reason, before you read on.

> [!check]- Answer & Why  
> **Case 1: yes.** Use $\mathbf a$ three times forward and $\mathbf b$ twice backward: $3[1,0] + (-2)[0,1] = [3,-2]$.
>
> **Case 2: no.** The arrow $\mathbf d$ is just $\mathbf c$ stretched by 2, so it points the same way and adds no new direction. Any mix $s\mathbf c + t\mathbf d$ equals $(s+2t)\,\mathbf c$, a single number times $\mathbf c$. Every reachable point has the form $(m, 2m)$, and $(3,0)$ is not of that form because $0 \neq 2\cdot 3$.
>
> The lesson is that what you can reach depends on the *directions* of your arrows, not on how many arrows you have.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a crane with two knobs

A crane on a warehouse floor starts at the origin and has two knobs.

- Knob 1 moves the hook by $\mathbf u = [2,\,1]$ per full turn.
- Knob 2 moves it by $\mathbf v = [-1,\,1]$ per full turn.

Turning a knob backwards reverses the move, and half a turn gives half the move. Where can the hook end up?

If you turn knob 1 by $s$ turns and knob 2 by $t$ turns, the hook's displacement is $s\mathbf u + t\mathbf v$. This is scalar multiplication (stretching or flipping each arrow) followed by tip-to-tail addition.

#### Representational: a table and a picture

| Knob 1 turns $s$ | Knob 2 turns $t$ | Displacement $s[2,1]+t[-1,1]$ | Hook ends at |
| --- | --- | --- | --- |
| 1 | 0 | $[2,1]$ | $(2,1)$ |
| 0 | 1 | $[-1,1]$ | $(-1,1)$ |
| 1 | 1 | $[1,2]$ | $(1,2)$ |
| $\tfrac12$ | 0 | $[1,\tfrac12]$ | $(1,\tfrac12)$ |
| $-1$ | 2 | $[-4,1]$ | $(-4,1)$ |
| 0 | 0 | $[0,0]$ | $(0,0)$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 300" width="320" role="img">  
 <title>Destinations reachable from the origin using u=[2,1] and v=[-1,1] with weights -1, 0, 1 (svg_diagram)</title>  
 <line x1="0" y1="150" x2="300" y2="150" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <line x1="150" y1="0" x2="150" y2="300" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <line x1="150" y1="150" x2="198" y2="126" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="150" y1="150" x2="127" y2="126" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="200" y1="125" x2="175" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
 <line x1="125" y1="125" x2="175" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
 <circle cx="125" cy="200" r="3" fill="currentColor" />  
 <circle cx="100" cy="175" r="3" fill="currentColor" />  
 <circle cx="75" cy="150" r="3" fill="currentColor" />  
 <circle cx="175" cy="175" r="3" fill="currentColor" />  
 <circle cx="150" cy="150" r="3" fill="currentColor" />  
 <circle cx="125" cy="125" r="3" fill="currentColor" />  
 <circle cx="225" cy="150" r="3" fill="currentColor" />  
 <circle cx="200" cy="125" r="3" fill="currentColor" />  
 <circle cx="175" cy="100" r="3" fill="currentColor" />  
 <text x="206" y="120" font-size="13" fill="currentColor">u</text>  
 <text x="108" y="120" font-size="13" fill="currentColor">v</text>  
 <text x="180" y="94" font-size="13" fill="currentColor">u+v</text>  
 <text x="154" y="165" font-size="12" fill="currentColor">O</text>  
 <text x="288" y="144" font-size="12" fill="currentColor">x</text>  
 <text x="154" y="12" font-size="12" fill="currentColor">y</text>  
</svg>

*Each grid line is 1 unit (25 px). The nine dots are the destinations when both weights are $-1$, $0$, or $1$. They form a tilted grid, and the dashed edges complete the parallelogram for $\mathbf u+\mathbf v$.*

Whole-number turns give a tilted grid of dots. Fractional turns fill in the spaces between the dots, so the real question is whether *every* point of the plane gets filled.

#### Abstract: the definitions

A scalar used in this way is called a **weight**.

- A **linear combination** of arrows $\mathbf u$ and $\mathbf v$ is any arrow of the form $s\mathbf u + t\mathbf v$, where the weights $s$ and $t$ can be any numbers: positive, negative, zero, or fractional.
- The **span** of $\mathbf u$ and $\mathbf v$ is the set of *all* their linear combinations. Geometrically, it is every point the tip can reach from the origin. We write it $\operatorname{span}\{\mathbf u,\mathbf v\}$.

#### Worked Example 1: computing one combination

**Task:** For $\mathbf u=[2,1]$ and $\mathbf v=[-1,1]$, compute $3\mathbf u - 2\mathbf v$.

1. **Rewrite subtraction as a combination.** $3\mathbf u - 2\mathbf v = 3\mathbf u + (-2)\mathbf v$, so the weights are $s=3$ and $t=-2$. This puts it in the form $s\mathbf u + t\mathbf v$.
2. **Scale each arrow component by component.** $3\mathbf u=[6,3]$ and $(-2)\mathbf v=[2,-2]$. The negative weight flips $\mathbf v$ and doubles its length.
3. **Add tip to tail, component by component.** $[6,3]+[2,-2]=[8,1]$.

**Result:** the hook ends at $(8,1)$.

#### Worked Example 2: predict first, then confirm

**Task:** Can $\mathbf u=[2,1]$ and $\mathbf v=[-1,1]$ reach $(5,4)$? If so, with what weights?

1. **Predict from the picture.** $\mathbf u$ climbs gently to the right, while $\mathbf v$ climbs steeply to the left. They point along different lines, so by the parallelogram picture they should be able to steer anywhere. Prediction: yes.
2. **Translate to equations.** We need $s[2,1]+t[-1,1]=[5,4]$. Matching components gives $2s-t=5$ and $s+t=4$.
3. **Eliminate $t$.** Adding the equations cancels $t$, since $-t+t=0$. This gives $3s=9$, so $s=3$.
4. **Back-substitute.** $3+t=4$, so $t=1$.
5. **Check by substitution.** $3[2,1]+1[-1,1]=[6,3]+[-1,1]=[5,4]$ ✓.

**The same steps work for any target** $(a,b)$. Adding $2s-t=a$ and $s+t=b$ gives $3s=a+b$, so $s=\tfrac{a+b}{3}$. Then $t=b-s=\tfrac{2b-a}{3}$. Check: $2s-t=\tfrac{2a+2b-2b+a}{3}=a$ ✓ and $s+t=\tfrac{a+b+2b-a}{3}=b$ ✓. These weights exist for every $a$ and $b$, so $\operatorname{span}\{\mathbf u,\mathbf v\}$ is the **entire plane**.

#### Faded Example 1: finish the solution

> [!question] Faded Example 1  
> Arrows $\mathbf p=[1,1]$ and $\mathbf q=[1,-1]$, target $(5,1)$. The component equations are already set up: $s+t=5$ and $s-t=1$. Finish: find $s$ and $t$, then check by substitution.

> [!check]- Answer & Why  
> Add the equations. The $t$ terms cancel, leaving $2s=6$, so $s=3$. Then $3+t=5$ gives $t=2$.
>
> Check: $3[1,1]+2[1,-1]=[3+2,\;3-2]=[5,1]$ ✓.
>
> Adding was the right move because the coefficients of $t$ were $+1$ and $-1$, which cancel exactly.

#### Faded Example 2: more steps yours

> [!question] Faded Example 2  
> Arrows $\mathbf a=[3,1]$ and $\mathbf b=[1,2]$, target $(7,-1)$.  
> (i) Predict from directions alone whether it is reachable.  
> (ii) Set up the two component equations.  
> (iii) Solve for the weights and check.

> [!check]- Answer & Why  
> (i) $\mathbf a$ is shallow and $\mathbf b$ is steep, so they point in different directions. Prediction: reachable.
>
> (ii) $3s+t=7$ and $s+2t=-1$.
>
> (iii) Double the first equation: $6s+2t=14$. Subtract the second: $5s=15$, so $s=3$. Then $t=7-9=-2$.
>
> Check: $3[3,1]+(-2)[1,2]=[9,3]+[-2,-4]=[7,-1]$ ✓.
>
> The prediction made the algebra a confirmation instead of a hunt. Different directions guarantee that a solution exists.

### First-Principles Mechanism & Misconceptions

#### Why a combination reaches where it does

Think of each weight as a dial controlling one direction.

- With only $\mathbf u$, the tip of $s\mathbf u$ slides back and forth along one line through the origin, in both directions, because $s$ can be negative.
- Adding a second arrow $\mathbf v$ in a *different* direction lets you step off that line.

**Why two different directions fill the whole plane.** Pick any target $T$. Draw the line through the origin along $\mathbf u$, and the line through $T$ along $\mathbf v$. Two lines in the plane that are not parallel (parallel means running along the same direction, whether pointing the same way or opposite ways) cross at exactly one point $P$. This is the same fact as "one simultaneous solution" for two lines.

- $P$ lies on the first line, so $P=s\mathbf u$ for some weight $s$.
- The step from $P$ to $T$ lies along the second line, so $T-P=t\mathbf v$ for some weight $t$.
- Hence $T=s\mathbf u+t\mathbf v$.

**When this breaks.** If $\mathbf v$ is along the same line as $\mathbf u$, the two lines are parallel or identical. They never meet in exactly one point, and the argument has nothing to land on.

```mermaid
flowchart TD
    A["Two arrows u and v"] --> B{"Are both the zero arrow?"}
    B -- "yes" --> P["Span is a single point: the origin"]
    B -- "no" --> C{"Is one arrow a scalar multiple of the other?"}
    C -- "yes" --> L["Span is a line through the origin"]
    C -- "no" --> Q["Span is the whole plane"]
```

The zero arrow counts as a scalar multiple of every arrow, because $[0,0]=0\cdot\mathbf v$. This is why a zero arrow paired with a nonzero one gives a line.

#### Boundary conditions

- **The origin is always in the span.** Setting both weights to $0$ gives $[0,0]$.
- **A single nonzero arrow gives a full line, not a ray.** For $\mathbf w=[2,-1]$ the tips include $(2,-1)$, $(-2,1)$, $(1,-\tfrac12)$, and $(0,0)$, running off in both directions.
- **The only arrow whose span is a point** is the zero arrow, since every multiple of $[0,0]$ is $[0,0]$.

#### Misconception refutation: Predict, Refute, Repair

> [!question] Predict  
> A classmate says: "Any two arrows span the whole plane, because two arrows make a grid." Test this with $\mathbf c=[1,2]$ and $\mathbf d=[-2,-4]$. What do you predict the span is, and can they reach $(1,0)$?

> [!check]- Answer & Why  
> **Prediction:** a line only, and $(1,0)$ is not reachable.
>
> **Refute.** Notice $\mathbf d=-2\mathbf c$. Then $s\mathbf c+t\mathbf d=s\mathbf c-2t\mathbf c=(s-2t)\,\mathbf c$, which is one number times $\mathbf c$.
>
> Suppose $(s-2t)\,[1,2]=[1,0]$. Writing $m=s-2t$, the first components give $m=1$ and the second give $2m=0$. These contradict each other, so $(1,0)$ is unreachable. This single counterexample defeats the claim.
>
> **Repair.** Two arrows span the plane exactly when neither is a scalar multiple of the other, that is, when they point in genuinely different directions. Having two arrows is not enough; the *directions* must differ.

Length is irrelevant to this test. Arrows $[1,2]$ and $[3,6]$ look different, but $[3,6]=3[1,2]$, so they span only a line.

### Contrasting Cases

| Pair of arrows | Is one a scalar multiple of the other? | Span | What you can say by looking |
| --- | --- | --- | --- |
| $[2,1]$ and $[-1,1]$ | No | Whole plane | Different slopes, so the tilted grid fills the plane |
| $[1,0]$ and $[0,1]$ | No | Whole plane | East and north, so the usual grid |
| $[1,2]$ and $[1,2.1]$ | No ($k=1$ forced, but $2\ne2.1$) | Whole plane | Nearly parallel, yet different directions, so reach is still everywhere (large weights needed) |
| $[1,2]$ and $[-2,-4]$ | Yes: $[-2,-4]=-2[1,2]$ | Line $\{(m,2m)\}$ | Opposite ways along one line |
| $[1,2]$ and $[3,6]$ | Yes: $[3,6]=3[1,2]$ | Line $\{(m,2m)\}$ | Different lengths, same line |
| $[0,0]$ and $[3,1]$ | Yes: $[0,0]=0\cdot[3,1]$ | Line through $(3,1)$ | The zero arrow adds nothing |
| $[0,0]$ and $[0,0]$ | Yes | Single point $(0,0)$ | No move available |

**Non-example, side by side.** "Two arrows of different lengths span more than one arrow." This is false: $[1,2]$ and $[3,6]$ have different lengths but span only a line. The reverse trap is also false: arrows that look almost identical, such as $[1,2]$ and $[1,2.1]$, can still span the whole plane. Only direction matters.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, define "linear combination" and "span" for two arrows $\mathbf u,\mathbf v$. Then compute $2\mathbf a-3\mathbf b$ for $\mathbf a=[1,4]$ and $\mathbf b=[2,-1]$.

> [!check]- Answer & Why  
> A linear combination is any arrow $s\mathbf u+t\mathbf v$ with weights $s,t$ that can be any numbers. The span is the set of all such arrows, which is every point the tip can reach from the origin.
>
> $2\mathbf a-3\mathbf b=2\mathbf a+(-3)\mathbf b=[2,8]+[-6,3]=[-4,11]$. The weights are $2$ and $-3$. Subtracting is adding a negatively weighted arrow, so it is still a linear combination.

> [!question] 2. Discrimination  
> Without solving any equations, say whether the span is a point, a line, or the whole plane:  
> (a) $[4,-6]$ and $[-2,3]$  
> (b) $[3,1]$ and $[1,3]$  
> (c) $[5,5]$ and $[0,0]$  
> (d) Is $(2,5)$ reachable using the arrows in (a)?

> [!check]- Answer & Why  
> (a) **Line.** $[4,-6]=-2[-2,3]$, so one is a scalar multiple of the other.
>
> (b) **Whole plane.** $[3,1]$ is shallow and $[1,3]$ is steep, and neither is a multiple of the other.
>
> (c) **Line.** $[0,0]=0\cdot[5,5]$, so only the direction $[5,5]$ is available, giving the line $y=x$.
>
> (d) **No.** The span in (a) is all multiples of $[-2,3]$, so every point has the form $(-2m,\,3m)$. Matching $x=2$ forces $m=-1$, which gives $y=-3\ne5$.

> [!question] 3. Novel transfer  
> Arrows $\mathbf e=[1,1]$ and $\mathbf f=[1,2]$. (i) Predict whether $(4,7)$ is reachable. (ii) Find weights $s,t$ with $s\mathbf e+t\mathbf f=[4,7]$ and check them.

> [!check]- Answer & Why  
> (i) $\mathbf e$ has slope 1 and $\mathbf f$ has slope 2, so they point in different directions. Prediction: reachable.
>
> (ii) The equations are $s+t=4$ and $s+2t=7$. Subtracting the first from the second gives $t=3$, and then $s=1$.
>
> Check: $1[1,1]+3[1,2]=[1,1]+[3,6]=[4,7]$ ✓.

> [!question] 4. Spiral link (Chapter 1, Adding, Scaling, and Subtracting)  
> In Chapter 1 you computed $\mathbf a+\mathbf b$ and $\mathbf a-\mathbf b$ for $\mathbf a=[3,1]$ and $\mathbf b=[1,2]$. Rewrite each as a linear combination, giving the weights, and state the result.

> [!check]- Answer & Why  
> $\mathbf a+\mathbf b=1\mathbf a+1\mathbf b$, with weights $1$ and $1$, and equals $[4,3]$.
>
> $\mathbf a-\mathbf b=1\mathbf a+(-1)\mathbf b$, with weights $1$ and $-1$, and equals $[2,-1]$.
>
> The Chapter 1 operations are special cases of linear combinations with particular weights. Linear combinations let you choose *any* weights, and the span collects every result.

### Retention Anchors

**Primitives**

- **Weight** = any scalar attached to an arrow in a combination.
- **Linear combination** of $\mathbf u,\mathbf v$ = $s\mathbf u+t\mathbf v$ with any weights.
- **Span** = the set of all linear combinations = every point reachable from the origin.
- **Span has three possible shapes** (for the arrows in this unit): a point (both arrows zero), a line through the origin, or the whole plane.

**Causal edges**

- Each weight dials how far you slide along one arrow's direction, so two dials give two independent slides.
- Different directions → the two lines (one through the origin along $\mathbf u$, one through the target along $\mathbf v$) cross at exactly one point → every target is reachable → span is the plane.
- Same line (one arrow is a scalar multiple of the other) → the second arrow only slides you along the line you already had → span is a line (or a point if both are zero).
- Predict from directions first, then solve; the algebra confirms the weights.

**Refuted misconception**

- ✗ "Any two arrows span the whole plane."
- ✓ Two arrows span the plane only when neither is a scalar multiple of the other. The counterexample $[1,2]$ and $[-2,-4]$ reaches only the line $\{(m,2m)\}$, and $(1,0)$ is unreachable. Length is irrelevant; direction decides.

The next unit sharpens "different direction" into a precise test for when an extra arrow adds something new.

## Linear Independence

## Linear Independence

### Advance Organizer

**Where you are.** In the last unit you built *linear combinations* (scale some arrows, then add them tip-to-tail) and the *span* (every point you can reach that way). A span can be a single point, a line, or a whole plane.

**The problem this unit solves.** Suppose you are handed two arrows. Are both of them really helping you reach new places, or is one just repeating the other? Answering this by looking at a picture is quick but unreliable. Answering it by algebra is slower but certain. You will learn both, and how to make them agree.

**Tools you already have.**

- *Span* tells you which points are reachable.
- *Elimination and substitution* (from Two Equations, Two Unknowns) solve two equations for two unknowns. A pair of equations can have exactly one solution or infinitely many solutions, and that distinction is exactly what this unit uses.

**New terms, defined as we go.**

- **Redundant vector:** a vector you could delete without shrinking the span, because the remaining vectors already reach everything it reaches.
- **Linearly dependent / linearly independent:** a pair of vectors is *dependent* if one of them is redundant, and *independent* if neither is.
- **Zero-combination test:** an algebra test that settles dependence using the equation $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$.

All vectors in this unit have two components, like $(2,1)$.

> [!question] Entry Prediction  
> Take $\mathbf{a} = (1,2)$ and $\mathbf{b} = (3,6)$. Sketch both from the origin. If you build every linear combination $c_1\mathbf{a} + c_2\mathbf{b}$, will the span be a point, a line, or the whole plane? Does $\mathbf{b}$ add anything that $\mathbf{a}$ alone could not reach?
>
> > [!check]- Answer & Why  
> > The span is a **line**, and $\mathbf{b}$ adds nothing. Since $\mathbf{b} = (3,6) = 3\cdot(1,2) = 3\mathbf{a}$, the arrow $\mathbf{b}$ points along the same line as $\mathbf{a}$ and is just a stretched copy of it. Any combination $c_1\mathbf{a} + c_2\mathbf{b} = (c_1 + 3c_2)\,\mathbf{a}$ is still a scalar multiple of $\mathbf{a}$, so the second vector never leaves $\mathbf{a}$'s line. Having two arrows did not give two independent directions of travel.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case

Imagine walking on a flat field where you may only take two kinds of moves. Move $\mathbf{a}$ is "1 step east, 2 steps north." Move $\mathbf{b}$ is "3 steps east, 6 steps north." You can repeat each move any number of times, or run it backward (a negative scale).

Because $\mathbf{b}$ is exactly three copies of $\mathbf{a}$, you can only ever walk along one straight road. Now replace $\mathbf{b}$ with $\mathbf{c} = (1,3)$. That move points off the road, and mixing $\mathbf{a}$ and $\mathbf{c}$ lets you leave the road and reach other places.

#### Step 2: The structural picture

The left panel shows a **dependent** pair (both arrows on one line). The right panel shows an **independent** pair (two different directions).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto">  
 <title id="t1">Dependent versus independent pair of vectors (svg_diagram)</title>  
 <desc id="d1">Left: a=(1,2) and b=(3,6) lie along one line through the origin. Right: u=(2,1) and v=(1,3) point in different directions.</desc>  
 <g fill="none" stroke="currentColor" stroke-width="1" opacity="0.5">  
 <line x1="30" y1="240" x2="260" y2="240" /><line x1="80" y1="270" x2="80" y2="20" />  
 <line x1="350" y1="240" x2="610" y2="240" /><line x1="400" y1="270" x2="400" y2="20" />  
 </g>  
 <line x1="80" y1="240" x2="140" y2="120" stroke="currentColor" stroke-dasharray="4 4" opacity="0.35" />  
 <line x1="140" y1="120" x2="170" y2="60" stroke="currentColor" stroke-dasharray="4 4" opacity="0.35" />  
 <line x1="80" y1="240" x2="110" y2="180" stroke="`#c0392b`" stroke-width="3" marker-end="url(#arrA)" />  
 <line x1="80" y1="240" x2="170" y2="60" stroke="`#2471a3`" stroke-width="2" marker-end="url(#arrB)" />  
 <text x="118" y="190" fill="`#c0392b`" font-size="14">a = (1,2)</text>  
 <text x="176" y="70" fill="`#2471a3`" font-size="14">b = (3,6) = 3a</text>  
 <text x="40" y="282" fill="currentColor" font-size="13">Dependent: b sits on a's line</text>  
 <line x1="400" y1="240" x2="460" y2="210" stroke="`#c0392b`" stroke-width="3" marker-end="url(#arrA)" />  
 <line x1="400" y1="240" x2="430" y2="150" stroke="`#2471a3`" stroke-width="3" marker-end="url(#arrB)" />  
 <text x="466" y="212" fill="`#c0392b`" font-size="14">u = (2,1)</text>  
 <text x="436" y="150" fill="`#2471a3`" font-size="14">v = (1,3)</text>  
 <text x="360" y="282" fill="currentColor" font-size="13">Independent: different directions</text>  
</svg>

#### Step 3: The invariant (the zero-combination test)

The picture suggests an algebra test. Ask: **can I scale the two vectors and add them to land exactly back at the origin, $\mathbf{0} = (0,0)$?**

You can always do this by the *trivial* choice $c_1 = 0$, $c_2 = 0$ (scale both by zero). That choice tells you nothing. The question is whether a **nontrivial** choice exists, meaning at least one of $c_1, c_2$ is not zero.

- In the dependent picture, "3 copies of $\mathbf{a}$ forward, then $\mathbf{b}$ backward" returns to the origin: $3\mathbf{a} - \mathbf{b} = \mathbf{0}$. A nontrivial return trip exists.
- In the independent picture, the only way to return to the origin is to do nothing.

> **Definition (zero-combination test).** Two vectors $\mathbf{v}_1, \mathbf{v}_2$ are **linearly independent** if the *only* solution of $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$ is $c_1 = c_2 = 0$. They are **linearly dependent** if some solution has $c_1 \neq 0$ or $c_2 \neq 0$.

Why this matches "redundant": if $c_1 \neq 0$, you can rearrange $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$ into $\mathbf{v}_1 = -\tfrac{c_2}{c_1}\mathbf{v}_2$. Then $\mathbf{v}_1$ is just a scalar multiple of $\mathbf{v}_2$, so it is redundant. If instead $c_2 \neq 0$, the same move makes $\mathbf{v}_2$ redundant.

```mermaid
flowchart TD
    A["Two vectors v1, v2"] --> B["Write c1*v1 + c2*v2 = 0 as two equations in c1, c2"]
    B --> C["Solve by elimination or substitution"]
    C --> D{"Only c1 = 0, c2 = 0 works?"}
    D -- "Yes: exactly one solution" --> E["INDEPENDENT: neither vector is redundant"]
    D -- "No: infinitely many solutions" --> F["DEPENDENT: pick any nonzero solution; one vector is a scalar multiple of the other"]
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: An independent pair

**Question.** Are $\mathbf{u} = (2,1)$ and $\mathbf{v} = (1,3)$ independent?

**Step 1: Write the zero-combination equation.** Scale each vector and add component by component:

$$
c_1(2,1) + c_2(1,3) = (0,0).
$$

*Why:* the test asks whether any scaling other than zero-and-zero returns to the origin.

**Step 2: Split into one equation per component.** First components: $2c_1 + c_2 = 0$. Second components: $c_1 + 3c_2 = 0$. *Why:* two vectors are equal only when their components are equal, so one vector equation becomes two ordinary equations, the kind you solved earlier.

**Step 3: Solve by substitution.** From the first equation, $c_2 = -2c_1$. Put that into the second: $c_1 + 3(-2c_1) = c_1 - 6c_1 = -5c_1 = 0$. So $c_1 = 0$, and then $c_2 = -2(0) = 0$. *Why:* dividing by $-5$ forces $c_1 = 0$, and the first equation then forces $c_2 = 0$.

**Step 4: Check by substitution.** $0\cdot(2,1) + 0\cdot(1,3) = (0,0)$ ✓. The solution is unique.

**Conclusion.** Only the trivial solution exists, so $\mathbf{u}$ and $\mathbf{v}$ are **independent**. This agrees with the picture: they point in visibly different directions.

#### Worked Example 2: A dependent pair

**Question.** Are $\mathbf{a} = (1,2)$ and $\mathbf{b} = (3,6)$ independent?

**Step 1: Equations.** $c_1(1,2) + c_2(3,6) = (0,0)$ gives

$$
c_1 + 3c_2 = 0, \qquad 2c_1 + 6c_2 = 0.
$$

**Step 2: Eliminate.** Subtract 2 times the first equation from the second: $(2c_1 + 6c_2) - 2(c_1 + 3c_2) = 0 - 0$, which simplifies to $0 = 0$. *Why:* the second equation is just double the first, so it contains no new information. This is the "infinitely many solutions" situation from two-equations-two-unknowns, where two equations describe the same line.

**Step 3: Describe the solutions.** Only one real equation remains, $c_1 = -3c_2$. Choose $c_2 = 1$ to get $c_1 = -3$.

**Step 4: Check by substitution.** $-3(1,2) + 1\cdot(3,6) = (-3,-6) + (3,6) = (0,0)$ ✓. A **nontrivial** solution exists.

**Conclusion.** $\mathbf{a}$ and $\mathbf{b}$ are **dependent**, and $\mathbf{b} = 3\mathbf{a}$ is the redundant vector.

> [!note] Two equations, two possible outcomes  
> The zero-combination equations always have the trivial solution $(0,0)$. So there are only two possibilities: that is the *only* solution (independent), or there are *infinitely many* (dependent). "No solution" can never happen here.

#### Faded Practice 1

Test $\mathbf{p} = (2,-1)$ and $\mathbf{q} = (-4,2)$. The equations are $2c_1 - 4c_2 = 0$ and $-c_1 + 2c_2 = 0$.

> [!question] Fill in the missing steps
>
> 1. Multiply the second equation by $2$. What do you notice about the result compared with the first equation?
> 2. Choose $c_2 = 1$ and find $c_1$.
> 3. Verify by substituting, and decide: dependent or independent?
>
> > [!check]- Answer & Why
> >
> > 1. Multiplying $-c_1 + 2c_2 = 0$ by $2$ gives $-2c_1 + 4c_2 = 0$, which is the first equation multiplied by $-1$. The equations are the same line, so only one real constraint remains.
> > 2. From $-c_1 + 2c_2 = 0$ we get $c_1 = 2c_2$, so $c_2 = 1$ gives $c_1 = 2$.
> > 3. $2(2,-1) + 1\cdot(-4,2) = (4,-2) + (-4,2) = (0,0)$ ✓. A nontrivial solution exists, so the pair is **dependent**. Indeed $\mathbf{q} = -2\mathbf{p}$: the arrows point in exactly opposite directions along one line. Opposite arrows are still dependent, because the scalar can be negative.

#### Faded Practice 2

Test $\mathbf{r} = (3,1)$ and $\mathbf{s} = (1,2)$. This time, set up the equations yourself.

> [!question] Decide independence by the zero-combination test  
> Write the two equations, solve them, and state your conclusion.
>
> > [!check]- Answer & Why  
> > The equations are $3c_1 + c_2 = 0$ and $c_1 + 2c_2 = 0$. From the first, $c_2 = -3c_1$. Substituting into the second gives $c_1 - 6c_1 = -5c_1 = 0$, so $c_1 = 0$ and $c_2 = 0$. The trivial solution is the only one, so $\mathbf{r}$ and $\mathbf{s}$ are **independent**. Sanity check with a sketch: $(3,1)$ is shallow and $(1,2)$ is steep, so they clearly do not share a line.

#### Misconception Repair

> [!warning] Misconception: "If two vectors are not perpendicular, they must be dependent."  
> **Why it feels right:** perpendicular vectors look like the most "different" pair, so people assume anything less is "too similar."
>
> **Refutation by counterexample.** Take $(1,0)$ and $(1,1)$. Their dot product is $1\cdot 1 + 0\cdot 1 = 1 \neq 0$, so they are **not** perpendicular. Yet the equations $c_1 + c_2 = 0$ and $c_2 = 0$ force $c_2 = 0$ and then $c_1 = 0$. They are **independent**. Also, the example $\mathbf{u} = (2,1)$, $\mathbf{v} = (1,3)$ above has dot product $2 + 3 = 5 \neq 0$ and is independent.
>
> **What independence really needs.** Only that the vectors do **not lie on the same line through the origin**. Any angle other than $0^\circ$ or $180^\circ$ works, not just $90^\circ$.
>
> **What is true.** The converse direction does hold: two nonzero perpendicular vectors are always independent. If $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$, take the dot product of both sides with $\mathbf{v}_1$. The perpendicular term vanishes, leaving $c_1|\mathbf{v}_1|^2 = 0$, so $c_1 = 0$. The same argument gives $c_2 = 0$. Perpendicular is *sufficient* for independence, not *necessary*, which is a standard if-then versus converse trap.

> [!warning] Special case: the zero vector  
> If one of the two vectors is $\mathbf{0} = (0,0)$, the pair is always dependent. Take $\mathbf{v}_1 = \mathbf{0}$: then $1\cdot\mathbf{v}_1 + 0\cdot\mathbf{v}_2 = \mathbf{0}$ is a nontrivial solution. The zero vector adds nothing to any span.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words, explain **why** finding a nonzero solution to $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$ means one of the vectors is redundant (does not enlarge the span).
>
> > [!check]- Answer & Why  
> > Suppose a solution has $c_1 \neq 0$. Rearranging gives $\mathbf{v}_1 = -\tfrac{c_2}{c_1}\mathbf{v}_2$, so $\mathbf{v}_1$ is a scalar multiple of $\mathbf{v}_2$ and lies on its line. Any combination $a\mathbf{v}_1 + b\mathbf{v}_2$ then equals $\left(b - a\tfrac{c_2}{c_1}\right)\mathbf{v}_2$, a multiple of $\mathbf{v}_2$ alone. Deleting $\mathbf{v}_1$ therefore loses nothing: $\mathbf{v}_1$ was redundant. (If instead $c_2 \neq 0$, the same argument shows $\mathbf{v}_2$ is redundant.) The key causal step is that a nonzero coefficient lets you solve for that vector in terms of the other.

> [!question] Novel application  
> The vectors $\mathbf{w}_1 = (1,k)$ and $\mathbf{w}_2 = (2,6)$ depend on a number $k$. For which value of $k$ are they dependent? For all other values, what is true? Defend your answer with both the algebra and a picture.
>
> > [!check]- Answer & Why  
> > **Algebra.** The equations are $c_1 + 2c_2 = 0$ and $kc_1 + 6c_2 = 0$. From the first, $c_1 = -2c_2$. Substituting into the second gives $-2kc_2 + 6c_2 = (6 - 2k)c_2 = 0$. A nonzero $c_2$ is allowed exactly when $6 - 2k = 0$, i.e. $k = 3$. Check: $-2(1,3) + 1\cdot(2,6) = (-2,-6) + (2,6) = (0,0)$ ✓.
> >
> > **Picture.** For $k = 3$, $\mathbf{w}_1 = (1,3)$ and $\mathbf{w}_2 = (2,6) = 2\mathbf{w}_1$ lie on the same line, so the pair is dependent. For any other $k$, $\mathbf{w}_1$ points in a different direction from $\mathbf{w}_2$.
> >
> > **Conclusion.** The pair is dependent **only** when $k = 3$. For every other $k$, we must have $c_2 = 0$ and then $c_1 = 0$, so the pair is **independent**. The algebra and the picture agree.

---

### Retention Anchors

**Core primitives**

- **Redundant vector:** one that already lies in the span of the others, so deleting it does not shrink the span.
- **Dependent pair:** one vector is a scalar multiple of the other (they lie on one line through the origin).
- **Independent pair:** neither is a scalar multiple of the other (different directions).
- **Zero-combination test:** solve $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{0}$. Only $c_1 = c_2 = 0$ means independent. Any nonzero solution means dependent.

**Causal edges**

- Vector equation $\rightarrow$ two component equations $\rightarrow$ solve by elimination or substitution.
- Equations that collapse to one (e.g., $0 = 0$ appears) $\Rightarrow$ infinitely many solutions $\Rightarrow$ dependent.
- A nonzero coefficient lets you solve for that vector in terms of the other $\Rightarrow$ that vector is redundant.
- For a dependent pair, the span is a line (or a point if both vectors are zero), not a larger region.

**Boundary conditions**

- The trivial solution $c_1 = c_2 = 0$ **always** works, so it proves nothing. Look for the *nontrivial* one.
- A pair containing the zero vector is always dependent.
- Opposite arrows (negative scalar multiples) are dependent.
- Not perpendicular does **not** imply dependent. Perpendicular and nonzero **does** imply independent, but the reverse fails.
- This unit tests only **two vectors with two components each**. The next unit uses independent vectors to describe locations precisely.

## Basis and Coordinates

## Basis and Coordinates

### Advance Organizer

**Where you are.** Chapter 2 asks what a collection of arrows can *reach*. You have seen that a **linear combination** (scale some vectors, then add them) reaches a set of points called the **span**. You have also seen that a vector is **redundant** if the others already reach it.

**Refresher (one sentence).** Vectors are *linearly independent* when the only way to combine them into the zero vector is to scale every one of them by $0$, so none of them is redundant.

**The problem this unit solves.** Knowing a set of vectors *can* reach a target is not enough. We want a reliable **address** for every point: one list of numbers that says exactly how to get there. That needs a choice of "building-block steps" with no waste and no gaps.

Three new terms, each defined where it first appears:

- **Basis:** a set of building-block vectors that reaches everything and wastes nothing.
- **Coordinates relative to a basis:** the scaling amounts that rebuild a vector from those blocks.
- **Dimension:** how many blocks a basis needs.

**Defaults used here.** We stay in the flat plane (vectors with two components). A basis is an *ordered* pair, so the first coordinate always goes with the first block vector.

### Entry Prediction

> [!question] Entry Prediction  
> The arrow $\mathbf v$ runs from the origin to the point $(4,5)$. Now someone redraws the grid so its two basic steps are $\mathbf b_1 = (2,1)$ and $\mathbf b_2 = (-1,1)$. These steps are tilted relative to the usual horizontal and vertical ones. They then describe $\mathbf v$ as "some number of $\mathbf b_1$ steps plus some number of $\mathbf b_2$ steps."
>
> Commit to one: **(a)** the arrow moves, but its numbers stay $(4,5)$; **(b)** the arrow stays exactly where it is, but its numbers change; **(c)** both stay the same.

> [!check]- Answer & Why  
> **(b).** The arrow is a displacement: "go from the origin to that spot." Redrawing the grid does not move the spot. It changes only the *language* we use to describe the trip. Different building blocks need different amounts, so the numbers change. You will compute them exactly below.

### Concrete-to-Abstract Model

#### Step 1. Concrete: the grid you already use

When you read $\mathbf v = (4,5)$, you are using this recipe:

$$
\mathbf v = 4\,\mathbf e_1 + 5\,\mathbf e_2, \qquad \mathbf e_1=(1,0),\ \mathbf e_2=(0,1).
$$

"Four steps right, five steps up." The numbers $4$ and $5$ are the scaling amounts for the **standard unit vectors**. You have been using a basis all along. It was just so familiar that it was invisible.

Now suppose the available steps are tilted: $\mathbf b_1=(2,1)$ and $\mathbf b_2=(-1,1)$. To reach the same spot, you walk along $\mathbf b_1$ for a while, then along $\mathbf b_2$. The next section works out how far.

#### Step 2. Representational: same arrow, new route

The solid arrow is $\mathbf v$. The dashed path is one way to reach its tip using the tilted steps: $3$ copies of $\mathbf b_1$, then $2$ copies of $\mathbf b_2$ (computed in the worked example).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 290" width="100%" role="img" style="max-width:520px;font-family:sans-serif;font-size:12px">  
<title>(svg_diagram) One arrow v = (4,5) reached by 3 steps of b1 then 2 steps of b2</title>  
<line x1="30" y1="250" x2="390" y2="250" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<line x1="50" y1="270" x2="50" y2="12" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<text x="38" y="264" fill="currentColor">O</text>  
<line x1="50" y1="250" x2="130" y2="210" stroke="`#1a73e8`" stroke-width="2.5" marker-end="url(#ab)" />  
<text x="128" y="228" fill="`#1a73e8`">b₁</text>  
<line x1="50" y1="250" x2="10" y2="210" stroke="`#188038`" stroke-width="2.5" marker-end="url(#ag)" />  
<text x="8" y="202" fill="`#188038`">b₂</text>  
<line x1="50" y1="250" x2="210" y2="50" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="198" y="40" text-anchor="end" fill="currentColor">v = (4,5)</text>  
<line x1="50" y1="250" x2="290" y2="130" stroke="`#1a73e8`" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#ab)" />  
<text x="205" y="200" fill="`#1a73e8`">3 steps of b₁</text>  
<line x1="290" y1="130" x2="210" y2="50" stroke="`#188038`" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#ag)" />  
<text x="268" y="84" fill="`#188038`">2 steps of b₂</text>  
</svg>

*Caption: $\mathbf b_1=(2,1)$, $\mathbf b_2=(-1,1)$. The dashed path ends at $(6,3)+(-2,2)=(4,5)$, exactly the tip of the solid arrow. The arrow never moved. Only the route description changed.*

#### Step 3. Abstract: the definitions

| Term | Meaning | In this example |
| --- | --- | --- |
| **Basis** | Two vectors (in the plane) that are linearly independent *and* whose span is the whole plane | $\mathbf b_1=(2,1)$, $\mathbf b_2=(-1,1)$ |
| **Coordinates relative to** a basis $B$ | The scalars $c_1, c_2$ with $\mathbf v = c_1\mathbf b_1 + c_2\mathbf b_2$ | $c_1=3,\ c_2=2$ |
| **Notation** | $[\mathbf v]_B=(c_1,c_2)$, read "$\mathbf v$ relative to $B$" | $[\mathbf v]_B=(3,2)$ |

**The invariant.** For a fixed basis, every vector has *exactly one* coordinate pair. Here is the general argument with symbols. Suppose two recipes gave the same vector:

$$
c_1\mathbf b_1+c_2\mathbf b_2 = d_1\mathbf b_1+d_2\mathbf b_2 .
$$

Subtracting gives $(c_1-d_1)\mathbf b_1+(c_2-d_2)\mathbf b_2=\mathbf 0$. By the zero-combination test, independence forces $c_1-d_1=0$ and $c_2-d_2=0$. So the recipes were the same. *Independence is what makes the address unique. Spanning is what makes the address exist.*

#### Step 4. What makes a pair a basis? (and what "dimension" means)

```mermaid
flowchart TD
  A["Two candidate steps b1, b2 in the plane"] --> B{"Independent? zero-combination test"}
  B -- "No: one is redundant" --> C["Not a basis: span is only a line or a point"]
  B -- "Yes" --> D["Span is the whole plane: b1, b2 is a basis"]
  D --> E["Every vector has exactly one coordinate pair"]
  E --> F["Find the pair by solving two equations"]
```

**Why independence gives a full plane.** Writing $c_1\mathbf b_1+c_2\mathbf b_2=\mathbf v$ component by component gives two equations in the unknowns $c_1,c_2$. Each equation is a line. Independent steps give lines that are not parallel, so they cross at exactly one point, and that point is the coordinate pair. Dependent steps give parallel lines, which have zero or infinitely many crossings. That is the "zero or infinitely many solutions" case from the two-equations unit.

**Dimension.** Count the vectors in a basis:

- One vector spans only a point or a line, so it cannot reach the whole plane.
- Three vectors in the plane always include a redundant one: two independent vectors already reach everything, so the third is in their span.
- Every basis of the plane therefore has exactly **2** vectors. We say the plane has **dimension 2**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example (every step explained)

**Task.** Find $[\mathbf v]_B$ for $\mathbf v=(4,5)$ and $B=\{\mathbf b_1=(2,1),\ \mathbf b_2=(-1,1)\}$.

1. **State the goal.** Find $c_1,c_2$ with $c_1(2,1)+c_2(-1,1)=(4,5)$. *Why:* coordinates are, by definition, the recipe that rebuilds $\mathbf v$ from the basis.
2. **Match components.** Two vectors are equal exactly when their components are equal:

   $$
   2c_1 - c_2 = 4 \qquad\text{(first components)}
   $$

   $$
   c_1 + c_2 = 5 \qquad\text{(second components)}
   $$
3. **Eliminate.** Add the equations. *Why:* the $c_2$ terms are $-c_2$ and $+c_2$, so they cancel. This gives $3c_1=9$, so $c_1=3$.
4. **Substitute back.** In $c_1+c_2=5$: $3+c_2=5$, so $c_2=2$.
5. **Check by substitution.** $3(2,1)+2(-1,1)=(6,3)+(-2,2)=(4,5)$ ✓
6. **Interpret.**

| Basis | Building blocks | Recipe | Coordinates |
| --- | --- | --- | --- |
| Standard | $\mathbf e_1,\mathbf e_2$ | $4\mathbf e_1+5\mathbf e_2$ | $(4,5)$ |
| Tilted $B$ | $\mathbf b_1,\mathbf b_2$ | $3\mathbf b_1+2\mathbf b_2$ | $(3,2)$ |

Same arrow, two address books.

#### Faded practice

**Faded step 1** (setup given, you finish). Basis $\mathbf b_1=(1,1)$, $\mathbf b_2=(1,-1)$, target $\mathbf v=(5,1)$. The component equations are $c_1+c_2=5$ and $c_1-c_2=1$.

> [!question] Solve for $c_1$ and $c_2$, then check by substitution.

> [!check]- Answer & Why  
> Adding the equations cancels $c_2$: $2c_1=6$, so $c_1=3$. Then $3+c_2=5$ gives $c_2=2$, so $[\mathbf v]_B=(3,2)$. Check: $3(1,1)+2(1,-1)=(3,3)+(2,-2)=(5,1)$ ✓. Adding worked because the $c_2$ coefficients were opposite, the same cue as in the worked example.

**Faded step 2** (you set it up too). Basis $\mathbf b_1=(1,2)$, $\mathbf b_2=(3,1)$, target $\mathbf v=(7,4)$.

> [!question] Write the two component equations, solve them (try substitution this time), and check.

> [!check]- Answer & Why  
> Equations: $c_1+3c_2=7$ and $2c_1+c_2=4$. From the first, $c_1=7-3c_2$. Substituting into the second gives $14-6c_2+c_2=4$, so $-5c_2=-10$ and $c_2=2$. Then $c_1=7-6=1$, so $[\mathbf v]_B=(1,2)$. Check: $1(1,2)+2(3,1)=(1,2)+(6,2)=(7,4)$ ✓. Neither elimination nor substitution is "the" method here. Pick whichever cancels or isolates a variable most cheaply.

#### Misconception repair

**Tempting belief** [Inference]: *a vector's coordinates are the same in every basis.*

**Refutation by counterexample.** The same arrow $\mathbf v$ has coordinates $(4,5)$ relative to the standard basis and $(3,2)$ relative to $B$. One arrow with two different number pairs settles it.

**Why the belief feels true.** The standard basis is so common that we read $(4,5)$ as *being* the arrow. Strictly, those numbers are the arrow's address relative to the standard blocks. Always ask, "coordinates relative to *which* basis?" Order matters too. Swapping $\mathbf b_1$ and $\mathbf b_2$ swaps the coordinates to $(2,3)$.

**Two boundary traps.**

- **The dot-product shortcut fails here.** Dotting $\mathbf v$ with $\mathbf b_1$ gives $4\cdot2+5\cdot1=13\neq3$. The shadow-reading trick from the component formula works when the basis vectors are unit length and perpendicular. Here $\mathbf b_1\cdot\mathbf b_2=-2+1=-1\neq0$, and $\mathbf b_1$ is not unit length. For tilted, non-perpendicular blocks, solve the two equations.
- **Not every pair is a basis.** Take $(1,2)$ and $(2,4)$. The equations are $c_1+2c_2=x$ and $2c_1+4c_2=y$. The second is twice the left side of the first, so they are parallel lines. Solutions exist only when $y=2x$. The vector $(1,0)$ is unreachable, so this pair is not a basis.

### Exit Check (Production & Transfer)

> [!question] **1. Causal explanation.** A classmate says: "$\mathbf v$ is $(4,5)$ in one grid and $(3,2)$ in another, so the vector must have changed." Write a two-sentence reply that explains what stayed fixed, what changed, and why.

> [!check]- Answer & Why  
> The arrow (the displacement from the origin to a particular spot) stayed fixed. What changed is the set of building-block steps, so the scaling amounts needed to rebuild the same arrow changed. Coordinates describe the arrow *relative to a chosen basis*. They are not a property of the arrow alone, just as "two blocks east" and "one block northeast, then one north" can describe the same trip.

> [!question] **2. Novel application (reverse direction).** Relative to $B=\{(1,2),(3,1)\}$, a vector has coordinates $[\mathbf w]_B=(2,-1)$. Find the vector's ordinary components (its coordinates relative to the standard basis).

> [!check]- Answer & Why  
> Coordinates are a recipe, so rebuild: $2(1,2)+(-1)(3,1)=(2,4)+(-3,-1)=(-1,3)$. Going from basis coordinates to ordinary components needs only scaling and adding, with no equations. Going the other way (the worked example) needs solving. Sketch check: two steps of $\mathbf b_1$ go up and right, and one step of $\mathbf b_2$ backwards pulls left and down, which plausibly lands left of the vertical axis.

> [!question] **3. Basis or not?** Is $\{(2,3),(4,6)\}$ a basis for the plane? Justify with the zero-combination test and say what it means for reachability.

> [!check]- Answer & Why  
> No. $2\cdot(2,3)-1\cdot(4,6)=(0,0)$ uses nonzero scalars, so the vectors are dependent and $(4,6)$ is redundant. Their span is just the line through $(2,3)$, so most points (such as $(1,0)$) cannot be reached and have no coordinates relative to this pair. A basis needs both independence and full reach.

> [!question] **4. Dimension.** Why can no basis of the plane contain three vectors, and why can none contain just one?

> [!check]- Answer & Why  
> One vector spans only a point or a line, so it cannot reach the whole plane. Among any three vectors in the plane, a basis-quality pair already reaches everything, so the third lies in their span, which makes it redundant and breaks independence. Both obstacles disappear at exactly two vectors, so the plane has dimension $2$.

### Retention Anchors

**Core primitives**

- **Basis:** independent vectors whose span is everything (here, the plane).
- **Coordinates relative to a basis:** the unique scalars $c_1,c_2$ in $\mathbf v=c_1\mathbf b_1+c_2\mathbf b_2$, written $[\mathbf v]_B$.
- **Dimension:** the number of vectors in a basis. The plane has dimension $2$.

**Causal edges**

- Spanning $\Rightarrow$ every vector *has* a recipe.
- Independence $\Rightarrow$ that recipe is *unique* (a second recipe would produce a nonzero zero-combination).
- Changing the basis changes the blocks, so the scalars change, while the arrow stays put.
- Finding coordinates means matching components, which gives two equations, solved by elimination or substitution. Always check by substitution.

**Boundary conditions**

- Coordinates always carry the phrase "relative to a basis," and the basis is ordered.
- Dependent pairs (like $(1,2),(2,4)$) fail: their equations are parallel lines, so some targets have no recipe.
- The dot-product shortcut for reading coordinates needs perpendicular unit-length blocks. For tilted, non-perpendicular blocks, solve the equations.
- This unit stays in the plane. The next unit (ch02.it04) asks what changes when there is more room to move.

## Three Dimensions and Beyond

## Three Dimensions and Beyond

### Advance Organizer

**Where you are.** Chapter 2 asks one question: *which points can I reach by scaling and adding the vectors I'm given?* So far you have answered it on a flat sheet of paper, using span, redundancy, basis, and coordinates. This unit takes those ideas off the page into a room, and then into spaces too big to draw.

**Two refreshers.**

- *Basis and coordinates (ch02.it03):* a basis is a set of non-redundant vectors whose span is the whole space, the number of vectors in it is the dimension, and coordinates relative to the standard unit vectors are just the components.
- *Component formula (ch01.it06):* in 2D, $\mathbf u\cdot\mathbf v = u_1v_1+u_2v_2$, and it equals $0$ exactly when the arrows are perpendicular.

**The problem this unit solves.** A point in a room needs three numbers. A record with five measurements needs five. Two questions follow:

1. Do the 2D rules for adding, scaling, length, and the dot product still work with more components?
2. In a room, what do spans look like, and when do three vectors fail to fill it?

**New terms, defined as they arrive.**

- An *n-component vector* is an ordered list of $n$ numbers. Here $n$ is a placeholder for "however many."
- A *line* or *plane* in 3D, in the sense used here, is the span of one or two vectors.
- *Length* and *dot product* in $n$ components extend the 2D formulas.

> [!question] Entry Prediction  
> In 2D, the length of $(x,y)$ is $\sqrt{x^2+y^2}$. Predict the length of the 3D vector $(2,3,6)$ before reading further. Which is most plausible, and why?  
> (a) $2+3+6=11$ (b) $\sqrt{2^2+3^2}+6$ (c) $\sqrt{2^2+3^2+6^2}$

> [!check]- Answer & Why  
> Choice (c), which gives $\sqrt{49}=7$.
>
> - Option (a) adds the three edge lengths. That is the length of a walk along the edges of a box, which is longer than the straight arrow from the corner to the tip.
> - Option (b) correctly finds the floor shadow $\sqrt{2^2+3^2}$, but then adds $6$ as if the height were along the same direction. The height is at a right angle to the floor, so a right triangle is needed, not a sum.
> - The next section shows that option (c) is the Pythagorean theorem applied twice.

### Concrete-to-Abstract Model

#### Step 1 (Concrete): the corner of a room

Stand in a corner of a room and call it the origin. Let $x$ run along one floor edge, $y$ along the other floor edge, and $z$ straight up. An arrow from the corner to a point $2$ m along, $3$ m across, and $6$ m up is the vector $(2,3,6)$.

Everything you did in 2D is still done one component at a time. Tip-to-tail addition and stretching an arrow still apply, and the component-wise derivation works exactly as before with one more slot.

| Operation | Example | Result |
| --- | --- | --- |
| Add | $(1,2,3)+(4,0,-1)$ | $(5,2,2)$ |
| Subtract | $(1,2,3)-(4,0,-1)$ | $(-3,2,4)$ |
| Scale | $2\,(1,2,3)$ | $(2,4,6)$ |

#### Step 2 (Representational): length as two right triangles

The diagram shows the vector $\mathbf v=(x,y,z)$ from the origin $O$ to its tip. Its shadow on the floor runs from $O$ to $(x,y,0)$. The height $z$ rises at a right angle to the floor.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 290" width="100%" style="max-width:480px" role="img" aria-labelledby="svg3d-title">  
<title id="svg3d-title">(svg_diagram) Length of a 3D vector as two right triangles: floor shadow d, then height z</title>  
<polygon points="80,250 220,250 280,215 140,215" fill="currentColor" fill-opacity="0.07" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="4 3" />  
<line x1="80" y1="250" x2="280" y2="215" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="280" y1="215" x2="280" y2="65" stroke="currentColor" stroke-width="1.5" />  
<line x1="80" y1="250" x2="280" y2="65" stroke="currentColor" stroke-width="2.5" marker-end="url(#arr)" />  
<path d="M270 217 L270 207 L280 207" fill="none" stroke="currentColor" />  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="60" y="262">O</text>  
<text x="145" y="268">x</text>  
<text x="258" y="240">y</text>  
<text x="172" y="228">d</text>  
<text x="290" y="145">z</text>  
<text x="215" y="112" text-anchor="end">‖v‖</text>  
<text x="290" y="212">(x, y, 0)</text>  
<text x="290" y="62">tip (x, y, z)</text>  
</g>  
</svg>

*Reading the diagram:*

- The dashed floor shadow has length $d$ with $d^2=x^2+y^2$, from the Pythagorean theorem on the floor.
- The shadow and the vertical segment meet at a right angle, so the vector itself is the long side of a second right triangle: $\|\mathbf v\|^2=d^2+z^2$.

Substituting the first equation into the second gives

$$
\|\mathbf v\|=\sqrt{x^2+y^2+z^2}.
$$

For $(2,3,6)$ this is $\sqrt{4+9+36}=\sqrt{49}=7$, which confirms the entry prediction.

The 3D dot product uses the same component pattern as in 2D:

$$
\mathbf u\cdot\mathbf v=u_1v_1+u_2v_2+u_3v_3.
$$

Dotting a vector with itself gives $\mathbf v\cdot\mathbf v=x^2+y^2+z^2=\|\mathbf v\|^2$, so length and dot product are tied together just as in 2D.

#### Step 3 (Abstract): $n$ components

You cannot draw four or five perpendicular directions, but the pattern continues: one more component means one more term under the root.

| $n$ | Example vector | Length |
| --- | --- | --- |
| 2 | $(3,4)$ | $\sqrt{9+16}=5$ |
| 3 | $(2,3,6)$ | $\sqrt{4+9+36}=7$ |
| 4 | $(1,2,2,4)$ | $\sqrt{1+4+4+16}=5$ |
| 5 | $(3,0,4,0,12)$ | $\sqrt{9+16+144}=13$ |

In general, with the summation sign $\Sigma$:

$$
\|\mathbf v\|=\sqrt{\sum_{i=1}^{n}v_i^2},\qquad \mathbf u\cdot\mathbf v=\sum_{i=1}^{n}u_iv_i .
$$

**Definition versus consequence.**

- In 2D and 3D the length formula is a *consequence* of the Pythagorean theorem.
- For $n\ge 4$ there is no picture to derive it from, so it is a *definition* we adopt because it continues the pattern.
- Two things justify the choice. The identity $\mathbf v\cdot\mathbf v=\|\mathbf v\|^2$ still holds, and the cosine formula $\cos\theta=\dfrac{\mathbf u\cdot\mathbf v}{\|\mathbf u\|\|\mathbf v\|}$ can serve as the meaning of "angle." In particular, $\mathbf u\cdot\mathbf v=0$ is what "perpendicular" means in any dimension.

Normalizing also works the same way. Dividing $(1,2,2,4)$ by its length $5$ gives the unit vector $(\tfrac15,\tfrac25,\tfrac25,\tfrac45)$. This follows from the 2D normalization rule, since scaling by $\frac{1}{\|\mathbf v\|}$ gives length $1$.

**Invariant:** the rules you know (component-wise operations, length from squares, dot product from products) do not change with $n$. Only the number of terms changes.

#### Step 4: lines, planes, and span in 3D

Every span contains the origin, because you can choose all coefficients to be $0$. So in 3D the possible spans are:

- **A line through the origin:** the span of one nonzero vector. For example, the span of $(1,2,3)$ is every point $(t,2t,3t)$.
- **A plane through the origin:** the span of two vectors where neither is a multiple of the other. For example, the span of $(1,0,0)$ and $(0,1,0)$ is every point $(x,y,0)$, which is the floor.
- **All of 3D:** the span of three vectors when none of them is redundant. By the dimension fact from ch02.it03, $(1,0,0),(0,1,0),(0,0,1)$ is the standard example, since $(x,y,z)=x\,\mathbf e_1+y\,\mathbf e_2+z\,\mathbf e_3$.

```mermaid
flowchart LR
  A["1 nonzero vector"] --> L["span = line through origin"]
  B["2 vectors, neither a multiple of the other"] --> P["span = plane through origin"]
  C["2 vectors, one a multiple of the other"] --> L
  D["3 vectors, none buildable from the other two"] --> S["span = all of 3D"]
  E["3 vectors, one buildable from the other two"] --> F["span = plane or line, never all of 3D"]
```

A shifted plane such as $z=1$ is not a span, since it misses the origin.

#### Step 5: spotting redundancy by inspection

When the numbers are small you can often *see* that a vector is redundant:

| Look for | Example | What it tells you |
| --- | --- | --- |
| One vector is a multiple of another | $(2,4,6)=2\,(1,2,3)$ | The multiple adds nothing |
| One vector is a sum or combination of the others | $(1,1,0)=(1,0,0)+(0,1,0)$ | The sum adds nothing |
| Every vector has $0$ in the same slot | $(1,0,2),(0,0,5),(3,0,1)$ all have $y=0$ | Every combination has $y=0$, so the span is stuck in that coordinate plane |

These checks can *confirm* dependence when it is visible. Finding none of these patterns does not prove the vectors are independent. That needs more than a glance, and later units make it reliable.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: length and perpendicularity in 3D

*Question:* Find $\|\mathbf v\|$, $\|\mathbf w\|$, and $\mathbf v\cdot\mathbf w$ for $\mathbf v=(2,3,6)$ and $\mathbf w=(3,-6,2)$. Are they perpendicular?

1. **Length of $\mathbf v$.** $\sqrt{2^2+3^2+6^2}=\sqrt{49}=7$. We square first so that signs cannot cancel.
2. **Length of $\mathbf w$.** $\sqrt{3^2+(-6)^2+2^2}=\sqrt{9+36+4}=\sqrt{49}=7$. Squaring removes the minus sign on $-6$.
3. **Dot product.** $2(3)+3(-6)+6(2)=6-18+12=0$. Here signs *should* matter, because the positive and negative products compete.
4. **Conclusion.** The dot product is $0$, so $\mathbf v\perp\mathbf w$. Both have length $7$. Since $\cos\theta=\frac{0}{49}=0$, the angle is $90^\circ$.

#### Faded Example 1: the same moves in 4D

Let $\mathbf u=(1,2,2,4)$ and $\mathbf v=(2,1,-2,0)$. Step 1 is done for you: $\|\mathbf u\|=\sqrt{1+4+4+16}=5$.

> [!question] Your turn (faded step)  
> Finish the job: (a) find $\|\mathbf v\|$, (b) find $\mathbf u\cdot\mathbf v$, (c) decide whether $\mathbf u\perp\mathbf v$, and (d) write the unit vector in the direction of $\mathbf u$.

> [!check]- Answer & Why  
> (a) $\|\mathbf v\|=\sqrt{4+1+4+0}=3$. The zero component contributes nothing to a sum of squares.  
> (b) $\mathbf u\cdot\mathbf v=1(2)+2(1)+2(-2)+4(0)=2+2-4+0=0$.  
> (c) Yes. The dot product is $0$, and that is the definition of perpendicular in any dimension. No picture was needed.  
> (d) $\tfrac15\mathbf u=(\tfrac15,\tfrac25,\tfrac25,\tfrac45)$. Dividing by the length $5$ gives length $1$. As a check, $\tfrac1{25}+\tfrac4{25}+\tfrac4{25}+\tfrac{16}{25}=1$.

#### Worked Example 2: three nonzero vectors that do *not* fill 3D

*Question:* Describe the span of $\mathbf a=(1,0,0)$, $\mathbf b=(0,1,0)$, $\mathbf c=(1,1,0)$. Can $(0,0,5)$ be reached?

1. **Look for redundancy.** $\mathbf c=\mathbf a+\mathbf b$, so $\mathbf c$ is buildable from the other two and adds no new reach.
2. **Test the reachable points.** A general combination is $s\mathbf a+t\mathbf b+u\mathbf c=(s+u,\;t+u,\;0)$. The third component is always $0$ because every vector has $0$ there. Therefore a combination can never lift off the floor.
3. **Answer the target question.** $(0,0,5)$ has third component $5\neq 0$, so it cannot be reached.
4. **Describe the span.** It is the floor plane, all points $(x,y,0)$. This is the span of $\mathbf a$ and $\mathbf b$ alone.

#### Faded Example 2: find the redundancy yourself

Let $\mathbf a=(1,0,1)$, $\mathbf b=(0,1,1)$, $\mathbf c=(1,1,2)$.

> [!question] Your turn (faded step)  
> (a) Which vector is redundant, and why? (b) Show that every combination $s\mathbf a+t\mathbf b+u\mathbf c$ satisfies "third component $=$ first component $+$ second component." (c) Use that to show $(0,0,1)$ is unreachable.

> [!check]- Answer & Why  
> (a) $\mathbf c=\mathbf a+\mathbf b$, since $(1,0,1)+(0,1,1)=(1,1,2)$. So $\mathbf c$ is redundant.  
> (b) $s\mathbf a+t\mathbf b+u\mathbf c=(s+u,\;t+u,\;s+t+2u)$. The third entry equals $(s+u)+(t+u)$, which is the sum of the first two.  
> (c) For $(0,0,1)$ the first two components are $0$, so the third would have to be $0+0=0$, not $1$. It is unreachable. The span is the plane $z=x+y$, not all of 3D.  
> The method is the same as in Worked Example 2: find the redundancy, then use it to find a rule every reachable point obeys.

#### Misconception repair: "any three nonzero vectors span all of 3D"

**Why it is tempting.** In 2D, two non-parallel vectors fill the sheet, so it seems natural that *as many vectors as dimensions* is enough. The count matches the dimension, so it feels like the job is done.

**Why it is false.** The count is necessary but not sufficient. Worked Example 2 is a direct counterexample: $(1,0,0),(0,1,0),(1,1,0)$ are three nonzero vectors that span only the floor. An even starker one is $(1,2,3),(2,4,6),(-1,-2,-3)$. Each is a multiple of $(1,2,3)$, so the span is a single line.

**The repaired statement.** Three vectors fill 3D only if none of them is buildable from the other two. A basis needs the right number of vectors *and* no redundancy.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1 (explain the cause)  
> A classmate says, "$(1,0,0)$, $(0,1,0)$, $(5,7,0)$ are three nonzero vectors in 3D, so they span 3D." Explain precisely what is wrong. Name one point that cannot be reached and say what the span actually is.

> [!check]- Answer & Why  
> The third vector is $5(1,0,0)+7(0,1,0)$, so it is redundant. Every vector in the set has third component $0$, so every combination has third component $0$. For example, $(0,0,1)$ is unreachable. The span is the floor plane $\{(x,y,0)\}$. The claim fails because the *count* of vectors matched the dimension, but one vector added no new direction.

> [!question] Exit Check 2 (transfer to $n=5$)  
> Let $\mathbf u=(3,0,4,0,12)$ and $\mathbf w=(4,0,-3,0,0)$. Compute $\|\mathbf u\|$, $\|\mathbf w\|$, and $\mathbf u\cdot\mathbf w$. Are they perpendicular? Then write the unit vector in the direction of $\mathbf u$.

> [!check]- Answer & Why  
> $\|\mathbf u\|=\sqrt{9+0+16+0+144}=\sqrt{169}=13$ and $\|\mathbf w\|=\sqrt{16+0+9+0+0}=5$.  
> $\mathbf u\cdot\mathbf w=3(4)+0+4(-3)+0+12(0)=12-12=0$, so they are perpendicular, by the definition of perpendicular for any $n$.  
> The unit vector is $\tfrac1{13}\mathbf u=(\tfrac3{13},0,\tfrac4{13},0,\tfrac{12}{13})$.  
> Nothing about the method changed from 2D. There were just more terms, and zero components contributed nothing.

> [!question] Exit Check 3 (spot redundancy in 3D)  
> Consider $(1,2,0)$, $(0,0,1)$, $(2,4,5)$. By inspection, do they span 3D? If not, describe the span and give one unreachable point.

> [!check]- Answer & Why  
> No. $(2,4,5)=2(1,2,0)+5(0,0,1)$, so the third vector is redundant. The span of the other two is every point $s(1,2,0)+t(0,0,1)=(s,2s,t)$, which is the plane $y=2x$. Every reachable point has its second component equal to twice its first. So $(0,1,0)$ is unreachable, because $1\neq 2\cdot 0$. The redundancy here was not visible as a shared zero. It had to be spotted as a combination.

### Retention Anchors

**Core primitives**

- An $n$-component vector is a list $(v_1,\dots,v_n)$. Addition, subtraction, and scaling act one component at a time.
- $\|\mathbf v\|=\sqrt{v_1^2+\cdots+v_n^2}$ and $\mathbf u\cdot\mathbf v=u_1v_1+\cdots+u_nv_n$, with $\mathbf v\cdot\mathbf v=\|\mathbf v\|^2$.
- In 3D, spans through the origin are a line (one vector), a plane (two non-multiples), or everything (three non-redundant vectors).

**Causal edges**

- Pythagoras on the floor, then Pythagoras on the vertical triangle, gives the 3D length. One more component adds one more squared term.
- A redundant vector adds no new direction, so it cannot enlarge the span. This is why a redundancy caps the reach.
- A shared zero slot in every vector traps the span inside that coordinate plane.

**Boundary conditions**

- For $n\ge4$ the length formula is a definition, not a derivation from a picture. It is justified because it continues the pattern and keeps $\mathbf v\cdot\mathbf v=\|\mathbf v\|^2$.
- Spans always contain the origin. A shifted line or plane is not a span.
- Spotting a redundancy proves the vectors fall short. Not spotting one does not prove they succeed.

**Spiral links.** Length and unit vectors (ch01.it04) extended to $n$ terms. The component formula (ch01.it06) extended to $n$ products. Linear independence (ch02.it02) appears here as redundancy you can see by eye.

**Next.** ch02.it05 is the Unaided Reachability Workshop, where you practice these moves without worked scaffolds.

## Unaided Reachability Workshop

## Unaided Reachability Workshop

*Chapter 2 of 8 · Unit 24 of 53 · capstone of the chapter on reachability (what you can reach by combining vectors)*

### Advance Organizer

**Where you are.** Over the last four units you built a toolkit, one piece at a time, each with its own prompt:

| Unit | Tool | Question it answers |
| --- | --- | --- |
| ch02.it01 | Linear combination, span | "Which points can I reach by scaling and adding these vectors?" |
| ch02.it02 | Independence, zero-combination test | "Is any vector a wasted ingredient?" |
| ch02.it03 | Basis, coordinates | "What is the smallest kit that still reaches everything, and what recipe hits a given target?" |
| ch02.it04 | 3D and *n* components | Quick refresher: the same ideas work with 3, 4, or *n* components, and a span can be a point, a line, a plane, or more, always through the origin. |

**The problem this unit solves.** Until now each tool came with its own prompt, such as "test independence here." Real problems hand you a pile of vectors with no instructions. This unit turns the four tools into one routine you run on your own. It introduces two named ideas:

1. **Span-and-independence diagnosis.** This is a fixed routine you run on any unfamiliar set of vectors. *Diagnosis* here simply means working out what is going on before anyone tells you.
2. **Defending a claim with picture and algebra.** Every conclusion must come with two kinds of evidence, a geometric reason and a calculation, and the two must agree.

**Why it matters next.** In Chapter 3 space itself starts to move. The questions "what can be reached?" and "what is redundant?" come back in a new form, and you will need to answer them without help.

---

> [!question] Entry Prediction  
> In the plane, take $\mathbf{u}=(1,2)$, $\mathbf{v}=(3,6)$, $\mathbf{w}=(2,1)$, $\mathbf{z}=(5,5)$. Build the set up one vector at a time: $\{\mathbf{u}\}$, then $\{\mathbf{u},\mathbf{v}\}$, then $\{\mathbf{u},\mathbf{v},\mathbf{w}\}$, then $\{\mathbf{u},\mathbf{v},\mathbf{w},\mathbf{z}\}$.  
> **Predict** the span at each stage (point, line, or whole plane). Which of the three additions actually make the span bigger? Commit to an answer before opening.

> [!check]- Answer & Why
>
> - $\{\mathbf{u}\}$: a **line** through the origin in direction $(1,2)$.
> - $\{\mathbf{u},\mathbf{v}\}$: the **same line**. Since $\mathbf{v}=3\mathbf{u}$, $\mathbf{v}$ points along a direction you already had.
> - $\{\mathbf{u},\mathbf{v},\mathbf{w}\}$: the **whole plane**. $\mathbf{w}=(2,1)$ is not a multiple of $(1,2)$, so it adds a genuinely new direction.
> - $\{\mathbf{u},\mathbf{v},\mathbf{w},\mathbf{z}\}$: still the **whole plane**. The plane is already everything, so there is no room left to grow.
>
> Only **one** of the three additions enlarged the span. The cause is this: a new vector enlarges the span only when it points somewhere you could not already reach. If you predicted "each new vector adds something," keep that in mind. The misconception section below takes it apart.

---

### Concrete-to-Abstract Model

#### Concrete: sliders on a robot arm

Picture a robot arm with several **sliders**. Each slider pushes the hand along one fixed direction, by any amount, forward or backward. The places the hand can reach form the **span** of the slider directions.

Now suppose you install a new slider whose direction can already be produced by combining the old ones. The arm reaches no new places. The new slider is **redundant**, which means it duplicates reach you already had. In algebra terms, the set of slider directions is now **dependent**.

#### Representational: the entry example drawn

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 330 300" width="330" height="300" role="img" aria-labelledby="svgt1">  
<title id="svgt1">Redundant versus new direction in the plane (svg_diagram)</title>  
<line x1="20" y1="260" x2="310" y2="260" stroke="currentColor" stroke-width="1" />  
<line x1="40" y1="285" x2="40" y2="15" stroke="currentColor" stroke-width="1" />  
<text x="300" y="276" font-size="11" fill="currentColor">x</text>  
<text x="46" y="22" font-size="11" fill="currentColor">y</text>  
<line x1="28" y1="284" x2="160" y2="20" stroke="`#7f8c8d`" stroke-width="1.5" stroke-dasharray="6,4" />  
<text x="165" y="28" font-size="11" fill="`#7f8c8d`">span{u, v} is a line</text>  
<line x1="40" y1="260" x2="145" y2="50" stroke="`#2471a3`" stroke-width="5" opacity="0.45" marker-end="url(#ah2)" />  
<text x="152" y="58" font-size="12" fill="`#2471a3`">v = (3,6) = 3u, redundant</text>  
<line x1="40" y1="260" x2="75" y2="190" stroke="`#c0392b`" stroke-width="2.5" marker-end="url(#ah1)" />  
<text x="80" y="195" font-size="12" fill="`#c0392b`">u = (1,2)</text>  
<line x1="40" y1="260" x2="110" y2="225" stroke="`#1e8449`" stroke-width="2.5" marker-end="url(#ah3)" />  
<text x="116" y="230" font-size="12" fill="`#1e8449`">w = (2,1), leaves the line</text>  
<text x="150" y="250" font-size="11" fill="currentColor">adding w fills the plane</text>  
</svg>

What the drawing shows is the **structure**. $\mathbf{v}$ lies on the dashed line, so it adds nothing. $\mathbf{w}$ leaves the line, so it adds a dimension.

#### Abstract: the invariant

An **invariant** is a fact that stays true however you rearrange the work. This is the one that drives the whole unit:

$$
\text{dimension of the span} = \text{number of genuinely new directions} = \text{size of any basis of the span}
$$

It is the same number whichever order you list the vectors in, and whichever redundant ones you discard. Counting new directions therefore tells you the shape of the span: 0 means a point, 1 a line, 2 a plane, 3 all of 3D, and so on up to $n$ for all of $n$-space.

---

### The Diagnosis Routine

The **keep-or-drop sweep** puts the invariant into practice. Walk through the vectors in order and keep each one only if it **cannot** be built from the vectors you have already kept. The zero vector is always dropped, because it adds no direction.

```mermaid
flowchart TD
  A["Given: vectors v1..vk with n components, plus an optional target t"] --> B["Take the next vector in the list"]
  B --> C{"Can it be built from the vectors already kept?"}
  C -- "yes: dependent" --> D["Drop it. The span is unchanged."]
  C -- "no: new direction" --> E["Keep it. The dimension goes up by 1."]
  D --> F{"More vectors left?"}
  E --> F
  F -- yes --> B
  F -- no --> G["Kept vectors = a basis of the span. Count = dimension."]
  G --> H{"Target t: does t = x1 b1 + x2 b2 + ... have a solution?"}
  H -- "consistent" --> I["Coordinates (x1, x2, ...) relative to the basis"]
  H -- "inconsistent" --> J["t lies outside the span"]
  I --> K["Defend every claim: picture and algebra must agree"]
  J --> K
```

**The defense contract.** Each claim type has its own geometric reason and its own **certificate**, a small piece of algebra anyone can check in seconds.

| Claim | Picture evidence | Algebra certificate |
| --- | --- | --- |
| "The set is **dependent**." | One arrow lies in the line or plane of the others. | A zero combination that is not all zeros, e.g. $\mathbf{c}-2\mathbf{a}-3\mathbf{b}=\mathbf{0}$. |
| "The set is **independent**." | Each arrow leaves the span of the ones before it. | The zero-combination test forces every coefficient to be 0. |
| "The span is a line, a plane, or all of space." | Count the arrows that point in genuinely new directions. | Count the vectors kept in the sweep. |
| "$\mathbf{t}$ has coordinates $(x_1,x_2,\dots)$." | Tip-to-tail path to $\mathbf{t}$. | Substitute the coordinates back in and check they reproduce $\mathbf{t}$. |
| "$\mathbf{t}$ is **outside** the span." | $\mathbf{t}$ sticks out of the line or plane. | The equations contradict each other, or a perpendicular witness (defined below) gives a nonzero dot product. |

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example (every step explained)

**Given:** in 3D, $\mathbf{a}=(1,0,2)$, $\mathbf{b}=(0,1,1)$, $\mathbf{c}=(2,3,7)$, with targets $\mathbf{t}=(3,1,7)$ and $\mathbf{s}=(1,1,4)$. No instructions come with them.

**Step 1: Sweep $\mathbf{a}$.** $\mathbf{a}\neq\mathbf{0}$, so **keep** it. *Why:* any single nonzero vector adds one direction.

**Step 2: Sweep $\mathbf{b}$.** Could $\mathbf{b}$ be a multiple of $\mathbf{a}$, say $\mathbf{b}=k\mathbf{a}$? The first components give $0=k\cdot 1$, so $k=0$. But the second components give $1=k\cdot0=0$, which is impossible. So **keep** $\mathbf{b}$. *Why:* with only two vectors, "dependent" means exactly "one is a multiple of the other" (ch02.it02).

**Step 3: Sweep $\mathbf{c}$.** Try $\mathbf{c}=x\mathbf{a}+y\mathbf{b}$:

$$
x(1,0,2)+y(0,1,1)=(x,\;y,\;2x+y)=(2,3,7)
$$

The first two components force $x=2$ and $y=3$. The third component is the real test: $2(2)+3=7$. ✓ So $\mathbf{c}=2\mathbf{a}+3\mathbf{b}$, and we **drop** $\mathbf{c}$. *Why:* the first two components decide $x$ and $y$, and the third either agrees or it doesn't. Here it agrees.

**Step 4: Conclude.** The set $\{\mathbf{a},\mathbf{b},\mathbf{c}\}$ is **dependent**, with certificate $\mathbf{c}-2\mathbf{a}-3\mathbf{b}=\mathbf{0}$. The basis of the span is $\{\mathbf{a},\mathbf{b}\}$, the dimension is 2, and so the span is a **plane through the origin**, not all of 3D.

**Step 5: Coordinates of $\mathbf{t}=(3,1,7)$.** Solve $(x,y,2x+y)=(3,1,7)$. This gives $x=3$, $y=1$, and the third-component check is $6+1=7$ ✓. So $\mathbf{t}=3\mathbf{a}+1\mathbf{b}$, with coordinates $(3,1)$ relative to $\{\mathbf{a},\mathbf{b}\}$.

**Step 6: Target $\mathbf{s}=(1,1,4)$.** The first two components force $x=1$, $y=1$, but then the third gives $2+1=3\neq4$. ✗ So $\mathbf{s}$ is **outside** the span.

#### Step 7: Defend with a picture (a second, independent check)

A **perpendicular witness** is a vector $\mathbf{n}$ that is perpendicular to both basis vectors. It is not a new tool, only a dot-product calculation you already know. It works because of linearity: if $\mathbf{n}\cdot\mathbf{a}=0$ and $\mathbf{n}\cdot\mathbf{b}=0$, then for every combination,

$$
\mathbf{n}\cdot(x\mathbf{a}+y\mathbf{b})=x(\mathbf{n}\cdot\mathbf{a})+y(\mathbf{n}\cdot\mathbf{b})=0.
$$

In words: **everything in the plane has dot product 0 with $\mathbf{n}$.** So if some vector has a nonzero dot product with $\mathbf{n}$, it cannot be in the plane.

**Finding $\mathbf{n}=(n_1,n_2,n_3)$:**

- $\mathbf{n}\cdot\mathbf{a}=0$ gives $n_1+2n_3=0$.
- $\mathbf{n}\cdot\mathbf{b}=0$ gives $n_2+n_3=0$.
- Choose $n_3=1$. Then $n_1=-2$ and $n_2=-1$, so $\mathbf{n}=(-2,-1,1)$.

**Testing each vector against $\mathbf{n}$:**

| Vector | Dot product with $\mathbf{n}$ | Verdict | Agrees with algebra? |
| --- | --- | --- | --- |
| $\mathbf{c}$ | $-4-3+7=0$ | flat in the plane | ✓ |
| $\mathbf{t}$ | $-6-1+7=0$ | flat in the plane | ✓ |
| $\mathbf{s}$ | $-2-1+4=1\neq0$ | tilts out of the plane | ✓ |

Both lines of evidence agree, so every claim is defended.

> [!note] Default stated  
> When a problem names no order for the vectors, sweep them in the order listed. A different order may keep different vectors, but the **dimension** comes out the same every time, because that is the invariant.

#### Faded Example: you finish the steps

**Given:** $\mathbf{p}=(1,1,0)$, $\mathbf{q}=(0,1,1)$, $\mathbf{r}=(1,0,1)$, with target $\mathbf{t}=(2,3,1)$.

**Done for you:** the zero-combination test sets $x\mathbf{p}+y\mathbf{q}+z\mathbf{r}=\mathbf{0}$, which gives

$$
(x+z,\;x+y,\;y+z)=(0,0,0).
$$

> [!question] Faded step 1: Independent or dependent?  
> Solve the three equations $x+z=0$, $x+y=0$, $y+z=0$. Is $x=y=z=0$ the **only** solution?

> [!check]- Answer & Why  
> The first equation gives $x=-z$. The second gives $y=-x=z$. Substituting into the third gives $z+z=0$, so $z=0$, and then $x=0$ and $y=0$.
>
> Because all zeros is the only solution, the set is **independent**. *Why this settles it:* a dependent set always has some zero combination with at least one nonzero coefficient (ch02.it02). Here no such combination exists.

> [!question] Faded step 2: Span and dimension?  
> Using your result from step 1, what is the span of $\{\mathbf{p},\mathbf{q},\mathbf{r}\}$? Is the set a basis of something?

> [!check]- Answer & Why  
> There are three independent vectors in 3D, so the dimension is 3 and the span is **all of 3D**. The set is a **basis of 3D**. *Why:* each vector the sweep keeps adds one dimension, and 3D has room for exactly 3.

> [!question] Faded step 3: Coordinates of $\mathbf{t}=(2,3,1)$  
> Solve $x+z=2$, $x+y=3$, $y+z=1$. Hint: add all three equations together first.

> [!check]- Answer & Why  
> Adding all three gives $2(x+y+z)=6$, so $x+y+z=3$. Subtract each original equation from this:
>
> - Subtract $x+y=3$: $z=0$.
> - Subtract $x+z=2$: $y=1$.
> - Subtract $y+z=1$: $x=2$.
>
> **Substitution check:** $2(1,1,0)+1(0,1,1)+0(1,0,1)=(2,3,1)$ ✓. The coordinates are $(2,1,0)$. *Why the hint works:* each variable appears in exactly two of the equations, so the sum treats all three variables evenly.

> [!question] Faded step 4: Defend the claim "span = all of 3D" with a picture  
> Describe the geometric evidence that matches your algebra.

> [!check]- Answer & Why  
> $\mathbf{p}$ and $\mathbf{q}$ span a plane. A witness perpendicular to both is $\mathbf{n}=(1,-1,1)$; check: $1-1+0=0$ and $0-1+1=0$. Now $\mathbf{r}\cdot\mathbf{n}=1-0+1=2\neq0$, so $\mathbf{r}$ tilts **out** of that plane and adds a third direction.
>
> *Picture:* two arrows lie in a flat sheet, and the third stands off the sheet. *Algebra:* only the all-zeros combination gives $\mathbf{0}$. Both agree on 3 dimensions.

#### Misconception Repair: "Adding more vectors always enlarges the span" [Inference: a common pattern]

**Why it feels true.** In the early examples each new vector usually did add a direction: one arrow gives a line, two give a plane. The habit "more ingredients means more dishes" carries over without being checked.

**The counterexamples you have already computed:**

- Adding $\mathbf{c}$ to $\{\mathbf{a},\mathbf{b}\}$: the span stayed the same plane, because $\mathbf{c}=2\mathbf{a}+3\mathbf{b}$.
- Adding $\mathbf{z}=(5,5)$ in the entry prediction: the span stayed the whole plane.
- Adding $\mathbf{m}=(4,4,4)$ to $\{\mathbf{p},\mathbf{q},\mathbf{r}\}$: since $\mathbf{p}+\mathbf{q}+\mathbf{r}=(2,2,2)$, we have $\mathbf{m}=2\mathbf{p}+2\mathbf{q}+2\mathbf{r}$. The span is still all of 3D. It **cannot** grow, because 3D has no fourth direction to offer.

**The general argument** (it works for every case, not just these). Suppose $\mathbf{v}_{\text{new}}=c_1\mathbf{s}_1+\dots+c_k\mathbf{s}_k$. Then any combination that uses $\mathbf{v}_{\text{new}}$ can be rewritten without it:

$$
\alpha_1\mathbf{s}_1+\dots+\alpha_k\mathbf{s}_k+\beta\mathbf{v}_{\text{new}}=(\alpha_1+\beta c_1)\mathbf{s}_1+\dots+(\alpha_k+\beta c_k)\mathbf{s}_k
$$

This uses only substitution and the distributive property. So every point you can reach with $\mathbf{v}_{\text{new}}$, you could already reach without it.

**The corrected rule:**

> Adding a vector enlarges the span **if and only if** the vector lies **outside** the current span.
>
> - Adding a vector **never shrinks** the span: give it coefficient 0 and you keep all of your old reach.
> - In $n$-space, any set of **more than $n$** vectors is dependent, so from that point on, additions cannot enlarge the span at all.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal explanation  
> A classmate says: "I had two independent vectors in 3D, added a third, and the span didn't grow. I must have made an arithmetic mistake." In two or three sentences, explain the condition under which the span would **not** grow, and give one quick test that decides it.

> [!check]- Answer & Why  
> There need not be any mistake. The span stays the same exactly when the third vector **already lies in the plane** of the first two, meaning it is a combination of them.
>
> **Quick test:** find a perpendicular witness $\mathbf{n}$ for the first two vectors and dot it with the third. A result of 0 means the third vector is in the plane and the span does not grow. A nonzero result means the third vector leaves the plane and the span becomes all of 3D.
>
> *Why this is the right cause:* the span grows if and only if the new vector is outside the current span. The number of vectors listed does not matter.

> [!question] Exit 2: Novel application in 4D (no prompts)  
> Vectors with four components: $\mathbf{e}=(1,0,1,0)$, $\mathbf{f}=(0,1,0,1)$, $\mathbf{g}=(1,1,1,1)$, $\mathbf{h}=(1,-1,1,-1)$. A peer claims: "Four vectors in 4D, so they span all of 4D."  
> Run the full diagnosis: span, independence, basis, dimension, the coordinates of $(3,2,3,2)$, and whether $(1,0,0,0)$ is reachable. Defend each claim with both a picture and algebra.

> [!check]- Answer & Why  
> **Sweep:**
>
> - Keep $\mathbf{e}$, since it is nonzero.
> - Keep $\mathbf{f}$: it is not a multiple of $\mathbf{e}$, because $\mathbf{e}$ has a 0 where $\mathbf{f}$ has a 1.
> - Drop $\mathbf{g}$, since $\mathbf{g}=\mathbf{e}+\mathbf{f}$.
> - Drop $\mathbf{h}$, since $\mathbf{h}=\mathbf{e}-\mathbf{f}$.
>
> **Verdict:** the set is **dependent**, with certificates $\mathbf{g}-\mathbf{e}-\mathbf{f}=\mathbf{0}$ and $\mathbf{h}-\mathbf{e}+\mathbf{f}=\mathbf{0}$. The basis is $\{\mathbf{e},\mathbf{f}\}$ and the dimension is **2**, so the span is a plane inside 4D. The peer's claim fails: having four vectors is not the same as having four directions.
>
> **Algebra picture:** every combination has the form $x\mathbf{e}+y\mathbf{f}=(x,y,x,y)$. Reachable points always have **1st component = 3rd** and **2nd component = 4th**.
>
> **Targets:**
>
> - $(3,2,3,2)$ matches that pattern with $x=3$, $y=2$. The coordinates are $(3,2)$. Check: $3\mathbf{e}+2\mathbf{f}=(3,2,3,2)$ ✓.
> - $(1,0,0,0)$ has 1st component $1$ but 3rd component $0$, so it breaks the pattern and is **unreachable**. As a witness check, $\mathbf{n}=(1,0,-1,0)$ is perpendicular to both $\mathbf{e}$ and $\mathbf{f}$, while $\mathbf{n}\cdot(1,0,0,0)=1\neq0$. This confirms the target lies outside the span.
>
> *Transfer point:* the routine worked unchanged in a dimension you cannot draw. The "picture" became a pattern that every reachable vector obeys.

---

### Retention Anchors

**Core primitives**

| Primitive | One-line meaning |
| --- | --- |
| Keep-or-drop sweep | Keep a vector only if the already-kept vectors cannot build it. |
| Dimension | The number of kept vectors, which equals the number of genuinely new directions. |
| Certificate | A small checkable calculation that proves a claim. |
| Perpendicular witness | A vector with dot product 0 against every basis vector. A nonzero dot product against $\mathbf{t}$ proves $\mathbf{t}$ is outside the span. |

**Causal edges**

- New vector outside the span → the span grows by one dimension.
- New vector inside the span → the set becomes dependent → the span is unchanged.
- Kept vectors → independent and spanning → a basis → unique coordinates for each reachable target.
- Inconsistent equations, or a nonzero witness dot product → the target is unreachable.

**Boundary conditions**

- A span is always a point, line, plane, or higher flat piece **through the origin**. It never shrinks when you add vectors.
- In $n$-space there are at most $n$ independent vectors. Any $n$ independent vectors span all of $n$-space. Fewer than $n$ vectors cannot span all of it.
- The zero vector in a set makes the set dependent automatically.
- Coordinates are defined **only** relative to a basis. A dependent set gives a target more than one recipe.
- Defense rule: when the picture and the algebra disagree, you have made an error. Recheck before claiming anything.

## Chapter 2 Synthesis: Reachability: Span, Independence, and Basis

This chapter keeps asking two questions about a set of arrows: **what can I reach**, and **is there only one way to get there?** Span answers the first. For a target you can reach, independence settles the second.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Vectors with n components"] --> B["Linear combinations: choose weights"]
    B --> C["Span: everything reachable from the origin"]
    A --> D["Keep-or-drop sweep"]
    D -->|"already buildable"| E["Redundant: span unchanged"]
    D -->|"not buildable"| F["Kept: span grows by one dimension"]
    E --> G["Original set is dependent"]
    F --> H["Kept vectors are independent"]
    H --> I["Basis of their span"]
    C --> I
    I --> J["Unique coordinates for each reachable target"]
    I --> K["Dimension: number of basis vectors"]
    G --> L["Reachable targets have many recipes"]
    C --> M["Target outside the span: no recipe"]
    M --> N["Certificate: inconsistent equations or witness"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Linear combination** vs **span** | You mean one point built from chosen weights | You mean the set of all such points | Treating one successful combination as a description of the whole reach |
| **Span** vs **basis** | You ask what is reachable | You want an independent set that reaches it with no waste | Calling any spanning set a basis |
| **Independent** vs **spanning** | You ask whether any vector is redundant | You ask whether every target in a stated space is reachable | One nonzero vector in the plane is independent but does not span it |
| **Dependent** vs **unreachable** | You are describing the set of vectors | You are describing a particular target | Assuming a dependent set cannot reach anything |
| **Independent** vs **perpendicular** | You need unique recipes | You want the dot-product shortcut (this also needs unit length) | Using the shortcut on tilted vectors |
| **Weights** vs **coordinates** | Any combination, possibly one of many | The weights relative to an ordered basis, which are unique | Writing "the coordinates" for a dependent set |
| **Redundancy** vs **falling short** | Some vector adds nothing new | Fewer than $n$ independent directions remain in $n$-space | With 4 vectors in 3D, one can be redundant while the rest still span everything |

The last row sharpens a boundary condition from the 3D unit. A redundancy proves the vectors fall short when you have **at most $n$** of them in $n$-space. With more than $n$, finish the sweep before deciding.

### Interleaved Practice Set

> [!question] Problem 1  
> Let $\mathbf v_1=(1,0,2)$, $\mathbf v_2=(0,1,-1)$, $\mathbf v_3=(2,3,1)$, $\mathbf v_4=(1,1,0)$. A classmate says, "$\mathbf v_3$ is redundant, so these cannot fill 3D space." Are they right?

> [!check]- Answer & Why  
> **No.** Run the keep-or-drop sweep.
>
> - Keep $\mathbf v_1$ and $\mathbf v_2$, since neither is a multiple of the other.
> - Drop $\mathbf v_3$, because $\mathbf v_3=2\mathbf v_1+3\mathbf v_2$.
> - Test $\mathbf v_4$: $a\mathbf v_1+b\mathbf v_2=(a,\,b,\,2a-b)$. Matching $(1,1,0)$ forces $a=b=1$, but then the third component is $1$, not $0$. Keep $\mathbf v_4$.
>
> Three vectors are kept, so the dimension is $3$ and the span is all of 3D. The set of four is dependent **and** spanning.

> [!question] Problem 2  
> Let $\mathbf b_1=(2,1)$, $\mathbf b_2=(-1,1)$ and $\mathbf v=(4,5)$. Someone computes $\mathbf v\cdot\mathbf b_1=13$ and $\mathbf v\cdot\mathbf b_2=1$, then reports $[\mathbf v]_B=(13,1)$. Check the claim and find the correct coordinates.

> [!check]- Answer & Why  
> **The claim fails the substitution check:** $13\mathbf b_1+1\mathbf b_2=(25,14)\ne(4,5)$.
>
> The shortcut needs perpendicular unit vectors. Here $\mathbf b_1\cdot\mathbf b_2=-1$, and neither vector has length $1$.
>
> The vectors are not multiples of each other, so they form a basis. Solve $2c_1-c_2=4$ and $c_1+c_2=5$. Adding gives $c_1=3$, so $c_2=2$.
>
> $[\mathbf v]_B=(3,2)$, and $3(2,1)+2(-1,1)=(4,5)$.

> [!question] Problem 3  
> Let $\mathbf a=(3,k)$ and $\mathbf b=(6,4)$.
>
> 1. For which $k$ is the pair dependent?
> 2. At that $k$, can you reach $(9,6)$? In how many ways?
> 3. At that $k$, can you reach $(1,0)$?

> [!check]- Answer & Why
>
> 1. $\mathbf b=2\mathbf a$ requires $4=2k$, so $k=2$.
> 2. Yes, in infinitely many ways. $s(3,2)+t(6,4)=(9,6)$ only requires $s+2t=3$. For example, $(s,t)=(3,0)$ or $(1,1)$.
> 3. No. Every combination has the form $(3m,2m)$. A second component of $0$ forces $m=0$, which gives $(0,0)$.
>
> Dependence does not decide whether a target is reachable. It means that **if** a target is reachable, its recipe is not unique.

> [!question] Problem 4  
> Let $\mathbf u=(1,1,0)$ and $\mathbf w=(0,1,1)$. Decide whether $(2,5,3)$ and $(2,1,3)$ are in their span, and give a certificate for each. You may test the vector $\mathbf n=(1,-1,1)$.

> [!check]- Answer & Why  
> **$(2,5,3)$ is in the span.** The certificate is the recipe $2\mathbf u+3\mathbf w=(2,5,3)$.
>
> **$(2,1,3)$ is outside it.** First, $\mathbf n\cdot\mathbf u=0$ and $\mathbf n\cdot\mathbf w=0$, so every combination of $\mathbf u,\mathbf w$ also has dot product $0$ with $\mathbf n$. But $\mathbf n\cdot(2,1,3)=4\ne0$.
>
> A reachable target is certified by weights. An unreachable one can be certified by a witness.

### Novel Transfer Challenge

> [!question] The smoothie bar  
> A shop blends three premixes. Each scoop is listed as (sugar g, acid g, fibre g):
>
> $$
> P=(2,1,1),\quad Q=(1,2,1),\quad R=(4,5,3)
> $$
>
> Scoop amounts can be fractions but **cannot be negative**. Customers order $T=(7,8,5)$, $U=(5,1,2)$ and $V=(3,3,3)$.
>
> 1. How many genuinely different premixes does the shop have?
> 2. Which orders can be made?
> 3. The owner adds pure fibre, $S=(0,0,1)$. Which failed orders does this fix?

> [!check]- Answer & Why  
> **1. Two.** $R=P+2Q$, so $R$ adds convenience but no new direction. The span is a plane in 3D.
>
> **2. Only $T$.**
>
> - $T=2P+3Q$, with nonnegative scoops. Because the set including $R$ is dependent, there are other recipes, such as $P+Q+R$.
> - $U=3P-Q$ is in the span but needs negative scoops. Using $R$ does not help: the general recipe has $Q$ amount $b=-1-2c$, where $c\ge0$ is the amount of $R$. So $b$ is always negative.
> - $V$ is outside the span. The witness $\mathbf n=(-1,-1,3)$ gives $0$ against $P$ and $Q$, but $\mathbf n\cdot V=3\ne0$.
>
> **3. It fixes $V$ but not $U$.**
>
> - $V=P+Q+S$, all nonnegative.
> - $\{P,Q,S\}$ is a basis of 3D, so $U$ has exactly one recipe in it: $(3,-1,0)$. It still needs a negative scoop. Keeping $R$ as well changes nothing, since $\mathbf n\cdot U=0$ while $\mathbf n\cdot S=3$ forces the amount of $S$ to be zero.
>
> **The synthesis:** "in the span" is a statement about **any** real weights. A real-world limit such as no negative scoops is an extra condition, so check it after solving.


# Matrices as Motions of Space

## Linear Transformations

## Linear Transformations

### Advance Organizer

You already know two big ideas that this unit welds together. From Chapter 0 (Functions and Composition), a **function** is an input-output rule: feed in an input, get exactly one output. From Chapter 2 (Linear Combinations and Span, and the Unaided Reachability Workshop), you know how to build vectors as combinations like $a\vec{u} + b\vec{v}$ and decide which vectors are reachable.

This unit asks: **what if the input and the output are both vectors?** A rule that takes a vector and returns a vector moves every arrow in the plane, so it moves the whole plane. Chapter 3 is about these "motions of space."

The problem this solves is that most motions are hopeless to predict, since knowing where a few arrows land tells you nothing about the rest. A special family, the **linear** ones, is perfectly predictable: once you know where the two basis vectors $\vec{e}_1 = (1,0)$ and $\vec{e}_2 = (0,1)$ land, you know where *every* vector lands. You get that from the linear-combination thinking you already have.

```mermaid
flowchart LR
  F["Function (ch00): input → output"] --> T["Transformation: vector in → vector out"]
  LC["Linear combination (ch02): a·u + b·v"] --> L["Linearity: T respects + and scalar ×"]
  T --> L
  L --> P["Prediction: know T(e1), T(e2) ⇒ know T of everything"]
  P --> N["Next unit: compact notation for this prediction"]
```

**Default taken:** everything here lives in the 2D plane, where pictures are easy to draw. The definitions work word-for-word in $n$ dimensions.

> [!question] Entry Prediction  
> A rule moves every point of the plane. You are told only two facts: the arrow $(1,0)$ lands at $(2,1)$, and the arrow $(0,1)$ lands at $(-1,3)$. Commit to a guess **before reading on**: (a) Can you say where $(3,2)$ lands, or is it impossible without more information? (b) If you think you can, what is your guess?

> [!check]- Answer & Why  
> (a) **For a general rule, it is impossible.** A rule could do anything at all to $(3,2)$. **For a linear rule, it is possible.** Since $(3,2) = 3(1,0) + 2(0,1)$, a linear rule must send it to $3(2,1) + 2(-1,3) = (6,3) + (-2,6) = (4,9)$.  
> (b) $(4,9)$, *if* the rule is linear. If you guessed "impossible," you were right about general rules. If you guessed $(4,9)$, you used linearity before we named it. This unit explains exactly when that move is allowed.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: a rubber sheet with graph paper on it

Imagine graph paper printed on a stretchy rubber sheet, with a pin pushed through the origin. You grab the sheet and pull, tilt, or squash it, then let a photograph record where each grid crossing ended up. That before-and-after picture *is* a motion of space, and each crossing point (a vector, read as an arrow from the origin) has moved to a new spot.

Some pulls keep the grid tidy: the lines stay straight, stay parallel, and stay evenly spaced, and the pinned origin stays put. Other pulls warp the paper: lines bend, spacing bunches up, or the whole sheet slides off the pin.

#### Stage 2 — Representational: the before-and-after grid

The three panels below show the same grid under three different motions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 245" role="img" aria-label="(svg_diagram) Before-and-after grids: original grid, a linear motion keeping origin fixed and lines parallel and evenly spaced, and a slide that moves the origin">  
<title>(svg_diagram) Original grid vs. linear motion vs. sliding the plane</title>  
<g stroke="#999" stroke-width="1" fill="none">  
<line x1="40" y1="50" x2="40" y2="170" /><line x1="70" y1="50" x2="70" y2="170" /><line x1="100" y1="50" x2="100" y2="170" /><line x1="130" y1="50" x2="130" y2="170" /><line x1="160" y1="50" x2="160" y2="170" />  
<line x1="40" y1="50" x2="160" y2="50" /><line x1="40" y1="80" x2="160" y2="80" /><line x1="40" y1="110" x2="160" y2="110" /><line x1="40" y1="140" x2="160" y2="140" /><line x1="40" y1="170" x2="160" y2="170" />  
<line x1="230" y1="200" x2="290" y2="80" /><line x1="260" y1="185" x2="320" y2="65" /><line x1="290" y1="170" x2="350" y2="50" /><line x1="320" y1="155" x2="380" y2="35" /><line x1="350" y1="140" x2="410" y2="20" />  
<line x1="230" y1="200" x2="350" y2="140" /><line x1="245" y1="170" x2="365" y2="110" /><line x1="260" y1="140" x2="380" y2="80" /><line x1="275" y1="110" x2="395" y2="50" /><line x1="290" y1="80" x2="410" y2="20" />  
<line x1="530" y1="20" x2="530" y2="140" /><line x1="560" y1="20" x2="560" y2="140" /><line x1="590" y1="20" x2="590" y2="140" /><line x1="620" y1="20" x2="620" y2="140" /><line x1="650" y1="20" x2="650" y2="140" />  
<line x1="530" y1="20" x2="650" y2="20" /><line x1="530" y1="50" x2="650" y2="50" /><line x1="530" y1="80" x2="650" y2="80" /><line x1="530" y1="110" x2="650" y2="110" /><line x1="530" y1="140" x2="650" y2="140" />  
</g>  
<g stroke-width="2.5">  
<line x1="100" y1="110" x2="130" y2="110" stroke="`#d1495b`" /><line x1="100" y1="110" x2="100" y2="80" stroke="`#2e86ab`" />  
<line x1="320" y1="110" x2="350" y2="95" stroke="`#d1495b`" /><line x1="320" y1="110" x2="335" y2="80" stroke="`#2e86ab`" />  
</g>  
<circle cx="100" cy="110" r="4" fill="#222" /><circle cx="320" cy="110" r="4" fill="#222" />  
<circle cx="560" cy="110" r="5" fill="none" stroke="#222" stroke-width="2" /><circle cx="590" cy="80" r="4" fill="#222" />  
<line x1="563" y1="107" x2="587" y2="83" stroke="#222" stroke-dasharray="3,3" />  
<g font-family="sans-serif" font-size="12" fill="#444" text-anchor="middle">  
<text x="100" y="200">Before: e₁ (red), e₂ (blue)</text>  
<text x="320" y="225">Linear: origin pinned, lines straight,</text>  
<text x="320" y="240">parallel, evenly spaced</text>  
<text x="590" y="175">Slide: origin moved</text>  
<text x="590" y="190">(hollow = old origin)</text>  
<text x="590" y="205">NOT linear</text>  
</g>  
</svg>

The middle panel was made by a rule that sends $(1,0)$ to $(1, 0.5)$ and $(0,1)$ to $(0.5, 1)$. Here is a table of a few inputs and outputs for that same rule, $T(x,y) = (x + 0.5y,\; 0.5x + y)$:

| Input $\vec{v}$ | Written as combination | Output $T(\vec{v})$ | Same combination of landing spots? |
| --- | --- | --- | --- |
| $(1,0)$ | $1\vec{e}_1$ | $(1, 0.5)$ | — (this is a landing spot) |
| $(0,1)$ | $1\vec{e}_2$ | $(0.5, 1)$ | — (this is a landing spot) |
| $(1,1)$ | $\vec{e}_1 + \vec{e}_2$ | $(1.5, 1.5)$ | $(1,0.5)+(0.5,1) = (1.5,1.5)$ ✓ |
| $(2,0)$ | $2\vec{e}_1$ | $(2, 1)$ | $2(1,0.5) = (2,1)$ ✓ |
| $(0,0)$ | $0\vec{e}_1 + 0\vec{e}_2$ | $(0,0)$ | ✓ origin stays put |

Every row says the same thing: **the output of a combination equals the same combination of the outputs.**

#### Stage 3 — Abstract: the invariant rule

**Transformation of vectors.** A *transformation* $T$ is a function whose inputs and outputs are vectors. We write $T(\vec{v})$ for where $\vec{v}$ lands, and call $T(\vec{v})$ the **image** of $\vec{v}$ (the image is simply the output).

**Linearity (definition).** $T$ is **linear** when, for *all* vectors $\vec{u}, \vec{v}$ and every number $c$:

$$
T(\vec{u} + \vec{v}) = T(\vec{u}) + T(\vec{v}) \qquad \text{(sum rule)}
$$

$$
T(c\,\vec{u}) = c\,T(\vec{u}) \qquad \text{(scalar rule)}
$$

In words, it makes no difference whether you add or scale before the motion or after it.

**Fixed origin and evenly spaced grid (consequence, not definition).** In the plane, a linear transformation always keeps the origin fixed and turns the grid into lines that are straight, parallel, and evenly spaced. The grid may also be crushed flat onto a line or a point. Recall *definition versus consequence*: the two rules are the definition, and the grid picture is what they force.

**The prediction formula (consequence).** Any $\vec{v} = (a,b)$ equals $a\vec{e}_1 + b\vec{e}_2$. Applying the sum rule and then the scalar rule gives:

$$
T(a\vec{e}_1 + b\vec{e}_2) = a\,T(\vec{e}_1) + b\,T(\vec{e}_2)
$$

### First-Principles Mechanism & Misconceptions

#### Why the origin must stay fixed

Take any vector $\vec{u}$ and use the scalar rule with $c = 0$:

$$
T(\vec{0}) = T(0\cdot\vec{u}) = 0\cdot T(\vec{u}) = \vec{0}.
$$

So **every linear transformation sends the origin to the origin**. There is no choice about it. This gives a cheap first test: if $T(\vec 0) \ne \vec 0$, stop, because the rule is not linear. The converse does not hold, though. Fixing the origin is necessary but not sufficient (a counterexample appears in Contrasting Cases).

#### Why grid lines stay straight, parallel, and evenly spaced

A vertical grid line is the set of points $k\vec{e}_1 + t\vec{e}_2$ as $t$ runs through all numbers, for a fixed whole number $k$. Under a linear $T$, those points land at

$$
k\,T(\vec{e}_1) + t\,T(\vec{e}_2).
$$

That expression is a starting point $k\,T(\vec{e}_1)$ plus all multiples of one fixed direction $T(\vec{e}_2)$, which is a straight line. Every vertical line ($k = \dots,-1,0,1,2,\dots$) gets the *same* direction $T(\vec{e}_2)$, so the image lines are **parallel**. Their starting points step by exactly $T(\vec{e}_1)$ each time, so they are **evenly spaced**. The same argument works for horizontal lines.

**Boundary condition (collapse):** if $T(\vec{e}_1)$ and $T(\vec{e}_2)$ are linearly *dependent* (they point along one line, or one of them is $\vec 0$), the "parallel lines" all pile onto that line. The plane squashes flat, and the rule is still linear. This is the span idea from Chapter 2: the image of the whole plane is $\text{span}\{T(\vec{e}_1), T(\vec{e}_2)\}$, which can be a plane, a line, or just the point $\vec 0$.

#### Worked Example 1 — checking linearity with symbols

**Claim:** $T(x,y) = (x + 2y,\; 3y)$ is linear.

1. **Sum rule.** Let $\vec u = (u_1,u_2)$ and $\vec v = (v_1,v_2)$. Then $\vec u + \vec v = (u_1+v_1,\, u_2+v_2)$, so  
   $T(\vec u + \vec v) = \big((u_1+v_1) + 2(u_2+v_2),\; 3(u_2+v_2)\big)$.  
   *Why:* substitute the sum's components into the rule.
2. Distribute and regroup: $= \big((u_1+2u_2) + (v_1+2v_2),\; 3u_2 + 3v_2\big) = T(\vec u) + T(\vec v)$. ✓  
   *Why:* the distributive property and like terms split each output component into a $\vec u$-part plus a $\vec v$-part.
3. **Scalar rule.** $T(c\vec u) = (cu_1 + 2cu_2,\; 3cu_2) = c\,(u_1+2u_2,\; 3u_2) = c\,T(\vec u)$. ✓  
   *Why:* factor $c$ out of each component.

Both rules hold for *all* inputs, so $T$ is linear. Note the pattern: each output component is "number × $x$ + number × $y$" with no constant term, no powers, and no products like $xy$.

#### Worked Example 2 — predicting from landing spots

Given only $T(\vec e_1) = (2,1)$ and $T(\vec e_2) = (-1,3)$ for a linear $T$, find $T(-1, 4)$.

1. Write the input as a combination: $(-1,4) = -1\,\vec e_1 + 4\,\vec e_2$. *Why:* components are the coefficients on the standard unit vectors.
2. Apply the prediction formula: $T(-1,4) = -1\,(2,1) + 4\,(-1,3)$. *Why:* linearity lets the same coefficients pass through to the images.
3. Compute: $(-2,-1) + (-4,12) = (-6, 11)$.
4. **Self-check by sketch:** the coefficient 4 on $T(\vec e_2) = (-1,3)$ dominates, so the answer should point mostly up-and-left. $(-6,11)$ does. ✓

#### Faded Example — your turn, scaffold partly removed

> [!question] Faded Step  
> A linear $T$ has $T(\vec e_1) = (1,4)$ and $T(\vec e_2) = (2,-1)$. Find $T(-2, 5)$.  
> Step 1 (given): $(-2,5) = -2\,\vec e_1 + 5\,\vec e_2$.  
> Step 2: write $T(-2,5)$ as a combination of the landing spots.  
> Step 3: compute the result, then sanity-check its direction.

> [!check]- Answer & Why  
> Step 2: $T(-2,5) = -2\,(1,4) + 5\,(2,-1)$, because linearity carries the coefficients $-2$ and $5$ straight through to the images.  
> Step 3: $(-2,-8) + (10,-5) = (8,-13)$. Sanity check: the larger coefficient 5 multiplies $(2,-1)$, which points right-and-down, and the answer $(8,-13)$ points right-and-down. ✓ If you got $(-2+2,\, -8+... )$-style mixtures, you probably paired a coefficient with the wrong landing spot. Coefficient $a$ always goes with $T(\vec e_1)$, and $b$ with $T(\vec e_2)$.

#### Misconception Refutation: "Sliding the whole plane sideways is linear"

> [!question] Predict  
> Consider the slide $S(x,y) = (x+3,\; y)$, which moves every point 3 units right. The grid stays straight, parallel, and evenly spaced, and nothing gets tilted or stretched. Is $S$ linear? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** Even though the slide looks tidy, it fails linearity in two ways.  
> **Refute (origin test):** $S(0,0) = (3,0) \neq (0,0)$. Every linear rule must fix the origin, as shown above.  
> **Refute (sum rule, concrete counterexample):** let $\vec u = \vec v = (1,0)$. Then $S(\vec u + \vec v) = S(2,0) = (5,0)$, but $S(\vec u) + S(\vec v) = (4,0) + (4,0) = (8,0)$. The results don't match, because the "+3" gets added once on the left but twice on the right.  
> **Repair:** "Grid stays tidy" is only half the picture test. The full test is: **origin stays pinned AND** grid lines stay straight, parallel, and evenly spaced. A slide passes the second part and fails the first. *Why the idea is tempting:* in everyday speech, "linear" suggests "straight lines," and a slide does keep lines straight. In linear algebra, "linear" means *respects addition and scaling*, and a constant shift breaks addition.

### Contrasting Cases

| Rule $T(x,y)$ | $T(\vec 0)$ | Sum rule? | Grid after motion | Verdict |
| --- | --- | --- | --- | --- |
| $(3x - y,\; x)$ | $(0,0)$ | ✓ each component is "number·$x$ + number·$y$" | straight, parallel, evenly spaced | **Linear** |
| $(2x + 4y,\; x + 2y)$ | $(0,0)$ | ✓ | everything lands on one line (the second output is always half the first) | **Linear** (collapses the plane to a line) |
| $(x + 3,\; y)$ | $(3,0)$ | ✗ (shown above) | tidy grid, but origin moved | **Not linear** (slide) |
| $(x^2,\; y)$ | $(0,0)$ | ✗: $T(2,0) = (4,0)$ but $2\,T(1,0) = (2,0)$ | vertical lines at $x=1,2,3$ land at $1,4,9$, so spacing bunches unevenly | **Not linear** despite the fixed origin |
| $(xy,\; y)$ | $(0,0)$ | ✗: $T(2\cdot(1,1)) = (4,2)$ but $2\,T(1,1) = (2,2)$ | horizontal lines fan out at different tilts | **Not linear** |

The two middle-row non-examples matter most. The slide shows that a tidy grid is not enough when the origin moves, and $(x^2, y)$ shows that a fixed origin is not enough when the spacing warps. Linearity needs both.

```mermaid
flowchart TD
  A["Rule or before/after grid"] --> B{"Does 0 land on 0?"}
  B -- "No" --> N["Not linear (e.g. a slide)"]
  B -- "Yes" --> C{"Sum rule AND scalar rule hold for ALL inputs? (picture: lines straight, parallel, evenly spaced)"}
  C -- "No" --> N2["Not linear (e.g. x², xy)"]
  C -- "Yes" --> L["Linear ⇒ T(a·e1 + b·e2) = a·T(e1) + b·T(e2)"]
```

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism Recall  
> Without looking back, prove in one line that every linear transformation sends $\vec 0$ to $\vec 0$. Which of the two linearity rules did you use?

> [!check]- Answer & Why  
> $T(\vec 0) = T(0\cdot\vec u) = 0\cdot T(\vec u) = \vec 0$. This uses the **scalar rule** with $c = 0$. Alternatively, the sum rule gives $T(\vec 0) = T(\vec 0 + \vec 0) = T(\vec 0) + T(\vec 0)$, and subtracting $T(\vec 0)$ from both sides leaves $\vec 0 = T(\vec 0)$. Either route shows the fixed origin is forced by the definition rather than assumed separately.

> [!question] 2. Discrimination  
> Classify each as linear or not, giving a one-line reason: (a) $T(x,y) = (0,0)$; (b) $T(x,y) = (y,\; |x|)$; (c) $T(x,y) = (5y,\; -x + y)$; (d) $T(x,y) = (x,\; y - 2)$.

> [!check]- Answer & Why  
> (a) **Linear.** Both rules hold trivially ($\vec 0 + \vec 0 = \vec 0$ and $c\vec 0 = \vec 0$), and the whole plane collapses to the origin, which is the boundary case of a crushed grid.  
> (b) **Not linear.** The scalar rule fails with $c = -1$: $T(-1,0) = (0,1)$, but $-T(1,0) = (0,-1)$. Absolute value ignores sign, so it can't pass a negative scalar through.  
> (c) **Linear.** Each output component is "number·$x$ + number·$y$" with no constant, so the sum and scalar rules split the components cleanly (same algebra as Worked Example 1).  
> (d) **Not linear.** $T(0,0) = (0,-2)$, so it is a slide (downward this time) and fails the origin test.

> [!question] 3. Novel Transfer  
> A linear $T$ is described with a *different* pair of arrows: $T(1,1) = (3,1)$ and $T(1,-1) = (1,5)$. Find $T(1,0)$, then find $T(4,2)$.

> [!check]- Answer & Why  
> First write $(1,0)$ as a combination of $(1,1)$ and $(1,-1)$: $(1,0) = \tfrac12(1,1) + \tfrac12(1,-1)$. Check: $(\tfrac12+\tfrac12,\; \tfrac12-\tfrac12) = (1,0)$ ✓.  
> Linearity then gives $T(1,0) = \tfrac12(3,1) + \tfrac12(1,5) = (2,3)$.  
> For $(4,2)$, solve $a(1,1) + b(1,-1) = (4,2)$: $a + b = 4$ and $a - b = 2$, so by elimination $a = 3$, $b = 1$. Then $T(4,2) = 3(3,1) + 1(1,5) = (10,8)$.  
> *Why this works:* the prediction formula does not need $\vec e_1, \vec e_2$ specifically. It works for **any basis**, because any input can be written as a combination of basis vectors (coordinates relative to a basis), and linearity carries those coefficients through.

> [!question] 4. Spiral Link (Functions & Span)  
> (a) In Chapter 0 language, what are the inputs and outputs of a plane transformation $T$? (b) A linear $T$ sends $\vec e_1$ to $(2,-4)$ and $\vec e_2$ to $(-1,2)$. Use Chapter 2's span ideas to describe the set of *all* outputs of $T$, and say what happens to the grid.

> [!check]- Answer & Why  
> (a) $T$ is a function whose inputs are 2-component vectors and whose outputs are 2-component vectors. Each input arrow gets exactly one output arrow, just like any function.  
> (b) Every output has the form $a(2,-4) + b(-1,2)$, so the set of outputs is $\text{span}\{(2,-4),(-1,2)\}$. Since $(2,-4) = -2\,(-1,2)$, the two vectors are **dependent** (one is redundant), so the span is a **line** through the origin in direction $(-1,2)$. The grid collapses: all the image grid lines pile onto that single line. $T$ is still linear, and this is the "crushed grid" boundary case.

### Retention Anchors

**Lean primitives**

- **Transformation:** a function from vectors to vectors, which moves the whole plane at once.
- **Linearity (definition):** $T(\vec u + \vec v) = T(\vec u) + T(\vec v)$ and $T(c\vec u) = c\,T(\vec u)$ for all inputs.
- **Fixed origin and evenly spaced grid (consequence):** origin pinned, and grid lines straight, parallel, and evenly spaced, or collapsed onto a line or point.

**Causal edges**

- Scalar rule with $c = 0$ ⟶ $T(\vec 0) = \vec 0$.
- Sum rule + scalar rule ⟶ $T(a\vec e_1 + b\vec e_2) = a\,T(\vec e_1) + b\,T(\vec e_2)$ ⟶ two landing spots determine everything.
- Grid line = start + multiples of one direction ⟶ image is start + multiples of one *image* direction ⟶ straight, parallel, evenly spaced.
- Landing spots dependent ⟶ image of the plane is a line or a point (span from Chapter 2).

**Refuted misconceptions**

- ✗ "Sliding the plane is linear." ✓ A slide moves the origin, and the constant gets double-counted in the sum rule.
- ✗ "Origin fixed ⇒ linear." ✓ $(x^2, y)$ fixes the origin but warps the spacing.
- ✗ "Linear means lines stay straight." ✓ Linear means the rule respects addition and scaling, and straight lines are one consequence of that.

**Next unit (ch03.it02, Matrix-Vector Multiplication):** you now know that $T(\vec e_1)$ and $T(\vec e_2)$ pin down a linear transformation completely. The next unit gives that pair of landing spots a compact notation and turns the prediction formula into a fast computation.

## Matrix-Vector Multiplication

## Matrix-Vector Multiplication

### Advance Organizer

**Where you are.** This is the second unit of Chapter 3. In the last unit you met *linear transformations*: rules that move every vector in the plane while keeping the origin fixed and the grid lines straight and evenly spaced. Three earlier skills are needed here:

- **Linear transformation (ch03.it01):** a linear rule $T$ satisfies $T(x\mathbf{u} + y\mathbf{w}) = xT(\mathbf{u}) + yT(\mathbf{w})$.
- **Subscripts and summation (ch00.it10):** a name like $a_{12}$ says *which* number it is by its row and column position.
- **Component formula (ch01.it06):** $\mathbf{p}\cdot\mathbf{q} = p_1q_1 + p_2q_2$.

**The problem this unit solves.** A transformation moves infinitely many vectors, so how could you describe it with a short list of numbers? And once you have that list, how do you find where a particular vector lands? The answer has two parts. Two arrows are enough to describe the whole motion. Those arrows are stored in a table of numbers called a **matrix**, and a short recipe computes the landing place of any vector.

**Three vocabulary items.**

- A **matrix** is a rectangular table of numbers. Here it has 2 rows (horizontal lines of numbers) and 2 columns (vertical lines of numbers), so we call it a *2×2 matrix*.
- We write vectors as columns, with the two components stacked vertically.
- $A\mathbf{v}$ is read "$A$ applied to $\mathbf{v}$". The matrix goes on the left and the vector on the right.

> [!question] Entry Prediction  
> A linear transformation $T$ sends the standard unit vector $\mathbf{e}_1 = \begin{bmatrix}1\quad 0\end{bmatrix}$ to $\begin{bmatrix}2\quad 1\end{bmatrix}$ and sends $\mathbf{e}_2 = \begin{bmatrix}0\quad 1\end{bmatrix}$ to $\begin{bmatrix}-1\quad 3\end{bmatrix}$. You are told nothing else about $T$. Predict where $T$ sends $\mathbf{v} = \begin{bmatrix}2\quad 1\end{bmatrix}$, and say what fact about $T$ you are relying on.
>
> > [!check]- Answer & Why  
> > $T(\mathbf{v}) = \begin{bmatrix}3\quad 5\end{bmatrix}$. First write $\mathbf{v}$ as a combination of the basis: $\mathbf{v} = 2\mathbf{e}_1 + 1\mathbf{e}_2$. Linearity says a combination goes to the same combination of the landing places: $T(\mathbf{v}) = 2\begin{bmatrix}2\quad 1\end{bmatrix} + 1\begin{bmatrix}-1\quad 3\end{bmatrix} = \begin{bmatrix}4-1\quad 2+3\end{bmatrix} = \begin{bmatrix}3\quad 5\end{bmatrix}$. The two landing places were all the information needed. Linearity is what makes that true.

### Concrete-to-Abstract Model

**Step 1: a grounded case.** The picture below follows the prediction above. The grey arrows are the original basis. The blue and orange arrows show where $\mathbf{e}_1$ and $\mathbf{e}_2$ land. The green arrow is where $\mathbf{v}$ lands, built tip-to-tail from $2$ copies of the blue arrow and $1$ copy of the orange arrow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 250" role="img" aria-label="(svg_diagram) Basis vectors landing at the columns of A, and Av built tip-to-tail">  
<title>(svg_diagram) Landing places of e1 and e2, and Av built tip-to-tail</title>  
<line x1="20" y1="210" x2="240" y2="210" stroke="`#888888`" stroke-width="1" />  
<line x1="60" y1="235" x2="60" y2="20" stroke="`#888888`" stroke-width="1" />  
<line x1="60" y1="210" x2="90" y2="210" stroke="`#888888`" stroke-width="2.5" marker-end="url(#mg)" />  
<line x1="60" y1="210" x2="60" y2="180" stroke="`#888888`" stroke-width="2.5" marker-end="url(#mg)" />  
<text x="84" y="224" font-size="10" fill="`#888888`">e₁</text>  
<text x="44" y="186" font-size="10" fill="`#888888`">e₂</text>  
<line x1="60" y1="210" x2="120" y2="180" stroke="`#2b6cb0`" stroke-width="2.5" marker-end="url(#mb)" />  
<text x="124" y="192" font-size="10" fill="`#2b6cb0`">Ae₁ = (2, 1)</text>  
<line x1="60" y1="210" x2="30" y2="120" stroke="`#dd6b20`" stroke-width="2.5" marker-end="url(#mo)" />  
<text x="2" y="112" font-size="10" fill="`#dd6b20`">Ae₂ = (−1, 3)</text>  
<line x1="60" y1="210" x2="180" y2="150" stroke="`#2b6cb0`" stroke-width="1.5" stroke-dasharray="4 3" />  
<text x="186" y="152" font-size="10" fill="`#2b6cb0`">2·Ae₁</text>  
<line x1="180" y1="150" x2="150" y2="60" stroke="`#dd6b20`" stroke-width="1.5" stroke-dasharray="4 3" />  
<text x="174" y="108" font-size="10" fill="`#dd6b20`">+1·Ae₂</text>  
<line x1="60" y1="210" x2="150" y2="60" stroke="`#2f855a`" stroke-width="3" marker-end="url(#mv)" />  
<text x="156" y="56" font-size="11" fill="`#2f855a`">Av = (3, 5)</text>  
</svg>

**Step 2: the structural idea.** Write the two landing arrows side by side, each as a column. We call the result the matrix $A$:

$$
A = \begin{bmatrix} 2 & -1 \\ 1 & 3 \end{bmatrix}
$$

Its **first column** is where $\mathbf{e}_1$ lands. Its **second column** is where $\mathbf{e}_2$ lands. This is the first new idea of the unit: *the columns of a matrix are the landing places of the basis vectors.*

**Step 3: the invariant, in symbols.** Let $A = \begin{bmatrix} a & b \quad  c & d \end{bmatrix}$, so $\mathbf{e}_1 \mapsto \begin{bmatrix}a\quad c\end{bmatrix}$ and $\mathbf{e}_2 \mapsto \begin{bmatrix}b\quad d\end{bmatrix}$. Any vector can be written $\mathbf{v} = x\mathbf{e}_1 + y\mathbf{e}_2$, where $x$ and $y$ are its components. Linearity then gives

$$
A\mathbf{v} = x\begin{bmatrix}a\\c\end{bmatrix} + y\begin{bmatrix}b\\d\end{bmatrix}.
$$

This is the second idea: *the product $A\mathbf{v}$ is a linear combination of the columns of $A$, with the components of $\mathbf{v}$ as the weights.*

Now combine the two scaled columns into one vector, one component at a time:

$$
A\mathbf{v} = \begin{bmatrix} ax + by \\ cx + dy \end{bmatrix}.
$$

Look at the top entry, $ax + by$. By the component formula it equals $\begin{bmatrix}a\quad b\end{bmatrix}\cdot\begin{bmatrix}x\quad y\end{bmatrix}$, which is the dot product of the matrix's first *row* with $\mathbf{v}$. The bottom entry is the second row dotted with $\mathbf{v}$. This is the third idea, the **row-dot-column shortcut**. Each output component is a row of $A$ dotted with $\mathbf{v}$ (the vector $\mathbf{v}$ is itself a column).

```mermaid
flowchart TD
  L["Linearity: v = x·e1 + y·e2 goes to x·(landing of e1) + y·(landing of e2)"]
  C["Columns of A = landing places of e1 and e2"]
  W["Way 1: Av = x·(column 1) + y·(column 2)"]
  R["Way 2: component i of Av = (row i of A) · v"]
  S["Same numbers ax+by and cx+dy, grouped differently"]
  L --> C
  C --> W
  W -->|"collect components of the combination"| R
  W --> S
  R --> S
```

**Why the two ways agree.** Both ways compute the same four products, $ax$, $cx$, $by$ and $dy$. Way 1 groups them by *column* (the $x$-terms together, then the $y$-terms) and adds the two column vectors. Way 2 groups them by *row*, so each output component is finished in one dot product. Only the grouping differs, so the totals match.

|  | Way 1: combination of columns | Way 2: row-dot-column |
| --- | --- | --- |
| What you read | Columns of $A$ | Rows of $A$ |
| What it tells you | *Why* the answer is right (the landing places) | A fast way to get each component |
| Output built | Whole vector at once | One component at a time |

### Worked -> Faded Practice + Misconception Repair

**Worked example.** Compute $A\mathbf{v}$ for $A = \begin{bmatrix} 3 & 1 \quad  -1 & 2 \end{bmatrix}$ and $\mathbf{v} = \begin{bmatrix} 2 \quad  -1 \end{bmatrix}$, both ways.

*Way 1 (columns).*

1. Read the columns: column 1 is $\begin{bmatrix}3\quad -1\end{bmatrix}$, so $\mathbf{e}_1$ lands there. Column 2 is $\begin{bmatrix}1\quad 2\end{bmatrix}$, so $\mathbf{e}_2$ lands there.
2. The components of $\mathbf{v}$ are the weights: $x = 2$, $y = -1$.
3. Combine: $2\begin{bmatrix}3\quad -1\end{bmatrix} + (-1)\begin{bmatrix}1\quad 2\end{bmatrix} = \begin{bmatrix}6\quad -2\end{bmatrix} + \begin{bmatrix}-1\quad -2\end{bmatrix} = \begin{bmatrix}5\quad -4\end{bmatrix}$.

*Way 2 (rows).*

1. Top: row 1 is $(3, 1)$, and $(3,1)\cdot(2,-1) = 6 + (-1) = 5$.
2. Bottom: row 2 is $(-1, 2)$, and $(-1,2)\cdot(2,-1) = -2 + (-2) = -4$.
3. Result: $\begin{bmatrix}5\quad -4\end{bmatrix}$.

The two answers agree. That is the self-check: if they ever differ, one of the arithmetic steps has a sign slip.

**Faded step.** The first way is set up for you. Finish it, then do the second way as a check.

> [!question] Compute $A\mathbf{v}$ for $A = \begin{bmatrix} 2 & 5 \quad  -1 & 3 \end{bmatrix}$ and $\mathbf{v} = \begin{bmatrix} 4 \quad  -2 \end{bmatrix}$.  
> Way 1 is started: $4\begin{bmatrix}2\quad -1\end{bmatrix} + (-2)\,\underline{\hspace{1.5cm}}$. Fill in the blank, finish the sum, then confirm with row-dot-column.
>
> > [!check]- Answer & Why  
> > The blank is the **second column**, $\begin{bmatrix}5\quad 3\end{bmatrix}$, because the weight $-2$ is $\mathbf{v}$'s second component and multiplies where $\mathbf{e}_2$ lands.
> >
> > Way 1: $\begin{bmatrix}8\quad -4\end{bmatrix} + \begin{bmatrix}-10\quad -6\end{bmatrix} = \begin{bmatrix}-2\quad -10\end{bmatrix}$.
> >
> > Way 2: $(2,5)\cdot(4,-2) = 8 - 10 = -2$ and $(-1,3)\cdot(4,-2) = -4 - 6 = -10$. Both ways give $\begin{bmatrix}-2\quad -10\end{bmatrix}$.

**Misconception repair.** A tempting belief is: *"The rows of a matrix show where the basis vectors land."* It is tempting because the shortcut makes you read across rows, so rows feel like the main objects.

> [!question] A classmate says that for $A = \begin{bmatrix} 2 & -1 \quad  1 & 3 \end{bmatrix}$, the first row $(2,-1)$ is where $\mathbf{e}_1$ lands. Find a decisive test, and explain what the rows actually do.
>
> > [!check]- Answer & Why  
> > **Test.** Compute $A\mathbf{e}_1$ with the shortcut: $(2,-1)\cdot(1,0) = 2$ and $(1,3)\cdot(1,0) = 1$. So $A\mathbf{e}_1 = \begin{bmatrix}2\quad 1\end{bmatrix}$. This is the first *column*, not the first row $(2,-1)$. In the Concrete-to-Abstract picture, the blue arrow ends at $(2,1)$.
> >
> > **What rows do.** Dotting a row with $\mathbf{e}_1 = (1,0)$ picks out that row's *first entry*, and dotting with $\mathbf{e}_2$ picks out its second. So the first entries of the rows, stacked, form the first column. Each row builds *one component of the output* for every input. It does not give one landing arrow.

### Exit Check (Production & Transfer)

> [!question] A linear transformation sends $\mathbf{e}_1$ to $\begin{bmatrix}1\quad -2\end{bmatrix}$ and $\mathbf{e}_2$ to $\begin{bmatrix}3\quad 1\end{bmatrix}$.
>
> **(a)** Write its matrix $A$, then compute $A\mathbf{v}$ for $\mathbf{v} = \begin{bmatrix}-2\quad 3\end{bmatrix}$ both ways.
>
> **(b)** In one or two sentences, explain *why* the column method and the row-dot-column method must always agree.
>
> **(c)** Another matrix has columns $\begin{bmatrix}1\quad 2\end{bmatrix}$ and $\begin{bmatrix}2\quad 4\end{bmatrix}$. Using the idea that $A\mathbf{v}$ is a combination of the columns, describe the set of all possible outputs $A\mathbf{v}$.
>
> > [!check]- Answer & Why  
> > **(a)** The landing places become the columns, so $A = \begin{bmatrix}1 & 3\quad -2 & 1\end{bmatrix}$.  
> > Columns: $-2\begin{bmatrix}1\quad -2\end{bmatrix} + 3\begin{bmatrix}3\quad 1\end{bmatrix} = \begin{bmatrix}-2\quad 4\end{bmatrix} + \begin{bmatrix}9\quad 3\end{bmatrix} = \begin{bmatrix}7\quad 7\end{bmatrix}$.  
> > Rows: $(1,3)\cdot(-2,3) = -2 + 9 = 7$ and $(-2,1)\cdot(-2,3) = 4 + 3 = 7$. Both give $\begin{bmatrix}7\quad 7\end{bmatrix}$.
> >
> > **(b)** Both methods add up the same four products ($ax$, $by$, $cx$, $dy$). The column method groups them by which component of $\mathbf{v}$ they use, and the row method groups them by which output component they feed. Regrouping a sum does not change it.
> >
> > **(c)** $A\mathbf{v} = x\begin{bmatrix}1\quad 2\end{bmatrix} + y\begin{bmatrix}2\quad 4\end{bmatrix} = (x + 2y)\begin{bmatrix}1\quad 2\end{bmatrix}$, because the second column is $2$ times the first. Every output is a multiple of $\begin{bmatrix}1\quad 2\end{bmatrix}$, so the outputs fill only the line through the origin in that direction. This is the *span* of the columns, and here it is a line, not the whole plane, since the columns are linearly dependent.

### Retention Anchors

**Core primitives**

- The columns of a 2×2 matrix are the landing places of $\mathbf{e}_1$ (column 1) and $\mathbf{e}_2$ (column 2).
- $A\mathbf{v} = x\,(\text{column 1}) + y\,(\text{column 2})$, where $x$ and $y$ are the components of $\mathbf{v}$.
- Row-dot-column shortcut: component $i$ of $A\mathbf{v}$ is (row $i$ of $A$) $\cdot\ \mathbf{v}$. For the $2\times2$ matrix above this gives $\begin{bmatrix}ax+by\quad cx+dy\end{bmatrix}$.

**Causal edges**

- Linearity (fixed origin, evenly spaced grid) means the landing places of two basis vectors determine the landing place of every vector. That is why two columns are enough.
- Both methods sum the same four products, grouped differently, so they must agree. If they disagree, look for an arithmetic slip.
- Rows produce output *components*. They do not produce landing arrows. Dotting a row with $\mathbf{e}_1$ returns that row's first entry, and these entries make up column 1.

**Boundary conditions**

- The column recipe depends on the transformation being linear. A rule that moves the origin or bends grid lines has no such matrix.
- Order matters in how we write it: the matrix sits on the left and the vector on the right ($A\mathbf{v}$).
- In this unit we stay in the plane, with two columns and two-component vectors. The outputs $A\mathbf{v}$ always lie in the span of the columns. That span may be the whole plane or only a line, as in Exit Check (c).

## A Gallery of Motions

## A Gallery of Motions

### Advance Organizer

**Where you are.** This is Chapter 3, *Matrices as Motions of Space*. Last unit you learned that a matrix times a vector is a combination of the matrix's columns:

$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix}\begin{pmatrix} x \\ y \end{pmatrix} = x\begin{pmatrix} a \\ c \end{pmatrix} + y\begin{pmatrix} b \\ d \end{pmatrix}.
$$

The columns are the landing places of the standard unit vectors $\mathbf e_1=(1,0)$ and $\mathbf e_2=(0,1)$. From Chapter 0 you also know that the point on the unit circle at angle $\theta$ is $(\cos\theta,\sin\theta)$. Angles are measured *counterclockwise* (against the way clock hands turn) from the positive $x$-axis. We use that convention throughout, and matrices act on column vectors.

**The problem this unit solves.** Right now a matrix is four numbers plus a rule. You will learn to *see* a matrix as a motion of the plane, and to *write down* the matrix for one motion, the rotation, from the unit circle. Four ideas are new: **scaling**, **shear**, the **rotation matrix**, and **reflection and projection**. Each is defined where it first appears.

**A probe for any matrix: the unit square.** The *unit square* has corners $(0,0)$, $(1,0)$, $(1,1)$, $(0,1)$, and its two edges from the origin are $\mathbf e_1$ and $\mathbf e_2$. A linear transformation keeps the origin fixed and keeps the grid evenly spaced. So once you know where $\mathbf e_1$ and $\mathbf e_2$ land, you know where every grid point lands. The corner $(1,1)=\mathbf e_1+\mathbf e_2$ lands at column 1 plus column 2, by tip-to-tail addition. The square's image is a *parallelogram*, a four-sided shape whose opposite sides are parallel. Its shape tells you the matrix's whole story.

> [!question] Entry Prediction  
> Take $A=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$. Before reading further, commit to answers on paper:
>
> 1. Where do the corners $(0,1)$ and $(1,1)$ of the unit square land?
> 2. Sketch the image. Does the square's right angle at the origin survive? Does the side that started as $\mathbf e_2$ keep its length?

> [!check]- Answer & Why  
> The columns are $(1,0)$ and $(1,1)$, so $\mathbf e_1$ stays put and $\mathbf e_2=(0,1)$ lands at $(1,1)$. The corner $(1,1)$ lands at $(1,0)+(1,1)=(2,1)$. The square leans over into a slanted parallelogram with corners $(0,0)$, $(1,0)$, $(2,1)$, $(1,1)$.
>
> The side that started as $\mathbf e_2$ is now the arrow to $(1,1)$, with length $\sqrt{1^2+1^2}=\sqrt2\neq1$. The right angle is gone: $(1,0)\cdot(1,1)=1\neq0$, so the two sides are no longer perpendicular. Many people predict "it just tilts, so nothing changes", and this unit shows why that is wrong.

### Concrete-to-Abstract Model

#### Grounded case: following four corners

Apply $A=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ to each corner, using "product = combination of columns" with column 1 $=(1,0)$ and column 2 $=(1,1)$.

| Corner | Combination of columns | Lands at |
| --- | --- | --- |
| $(0,0)$ | $0\cdot(1,0)+0\cdot(1,1)$ | $(0,0)$ |
| $(1,0)$ | $1\cdot(1,0)+0\cdot(1,1)$ | $(1,0)$ |
| $(0,1)$ | $0\cdot(1,0)+1\cdot(1,1)$ | $(1,1)$ |
| $(1,1)$ | $1\cdot(1,0)+1\cdot(1,1)$ | $(2,1)$ |

The pattern: every point keeps its height $y$ and slides right by an amount equal to that height. Points on the $x$-axis do not move. A motion that slides each point sideways in proportion to its height is called a **shear**.

#### Structural diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 200" width="420" role="img">  
<title>(svg_diagram) Unit square (dashed) and its image under the shear with columns (1,0) and (1,1)</title>  
<line x1="30" y1="150" x2="240" y2="150" stroke="currentColor" stroke-width="1" />  
<line x1="50" y1="172" x2="50" y2="40" stroke="currentColor" stroke-width="1" />  
<text x="244" y="154" font-size="12" fill="currentColor">x</text>  
<text x="54" y="40" font-size="12" fill="currentColor">y</text>  
<polygon points="50,150 110,150 170,90 110,90" fill="currentColor" fill-opacity="0.15" stroke="currentColor" stroke-width="1.5" />  
<polygon points="50,150 110,150 110,90 50,90" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
<line x1="50" y1="150" x2="108" y2="150" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah1)" />  
<line x1="50" y1="150" x2="108" y2="92" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah1)" />  
<text x="14" y="168" font-size="12" fill="currentColor">(0,0)</text>  
<text x="100" y="167" font-size="12" fill="currentColor">(1,0)</text>  
<text x="14" y="94" font-size="12" fill="currentColor">(0,1)</text>  
<text x="76" y="82" font-size="12" fill="currentColor">(1,1)</text>  
<text x="176" y="88" font-size="12" fill="currentColor">(2,1)</text>  
<text x="20" y="192" font-size="11" fill="currentColor">dashed: unit square · shaded: its image · thick arrows: the columns</text>  
</svg>

#### The invariant

> **Columns rule for pictures.** The image of the unit square is the parallelogram with sides along the two columns. The corner $(1,1)$ lands at their sum. Every other point follows, because the origin is fixed and the grid stays evenly spaced.

#### The gallery

Reading a matrix is now a three-step routine: **read the columns, plot the landing places of $\mathbf e_1$ and $\mathbf e_2$, complete the parallelogram.**

| Motion | Matrix | Columns | Unit square becomes | Lengths and angles kept? |
| --- | --- | --- | --- | --- |
| **Scaling**: stretch or shrink by $s$ along $x$ and $t$ along $y$ (a negative factor also flips direction) | $\begin{pmatrix}s&0\quad 0&t\end{pmatrix}$ | $(s,0)$, $(0,t)$ | rectangle, $s$ wide and $t$ tall | lengths change unless $s,t$ are $\pm1$ |
| **Shear**: slide sideways in proportion to height | $\begin{pmatrix}1&k\quad 0&1\end{pmatrix}$ | $(1,0)$, $(k,1)$ | slanted parallelogram | both change (if $k\ne0$) |
| **Rotation** by $\theta$ | derived below | $(\cos\theta,\sin\theta)$, $(-\sin\theta,\cos\theta)$ | the same square, turned | both kept |
| **Reflection** across the $x$-axis: each point jumps to its mirror twin | $\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ | $(1,0)$, $(0,-1)$ | the square flipped below the axis | both kept |
| **Projection** onto the $x$-axis: each point drops straight down to its shadow | $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ | $(1,0)$, $(0,0)$ | a flat segment from $(0,0)$ to $(1,0)$ | neither: the plane is flattened |

Two quick checks. For the shear, $x(1,0)+y(k,1)=(x+ky,\,y)$, which is exactly "slide right by $k$ times the height." For the projection, $x(1,0)+y(0,0)=(x,0)$. This equals $(\mathbf v\cdot\mathbf e_1)\,\mathbf e_1$, the *shadow* of $\mathbf v=(x,y)$ on the $x$-axis from the dot-product unit. So projection is the dot-product shadow, now performed by a matrix.

#### Deriving the rotation matrix from the unit circle

A rotation about the origin keeps the origin fixed and the grid evenly spaced, so the columns rule applies. We only need to find where $\mathbf e_1$ and $\mathbf e_2$ land.

**Column 1.** $\mathbf e_1=(1,0)$ is the unit-circle point at angle $0^\circ$. Rotating by $\theta$ moves it to the unit-circle point at angle $\theta$. By the definition of cosine and sine, that is $(\cos\theta,\sin\theta)$.

**Column 2.** $\mathbf e_2$ sits a quarter turn ($90^\circ$) counterclockwise from $\mathbf e_1$, and the rotation keeps that relationship. So its landing place is a quarter turn counterclockwise from $(\cos\theta,\sin\theta)$. What does a quarter turn do to a general point $(p,q)$? It sends $\mathbf e_1=(1,0)$ to $(0,1)$ and $\mathbf e_2=(0,1)$ to $(-1,0)$. By the columns rule,

$$
(p,q)\;\mapsto\; p\,(0,1)+q\,(-1,0)=(-q,\,p).
$$

Applying this to $(\cos\theta,\sin\theta)$ gives $(-\sin\theta,\cos\theta)$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 240" width="440" role="img">  
<title>(svg_diagram) Unit circle with e1 and e2 rotated by theta (drawn for 30 degrees), showing the columns of the rotation matrix</title>  
<circle cx="140" cy="120" r="90" fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.5" />  
<line x1="30" y1="120" x2="250" y2="120" stroke="currentColor" stroke-width="1" />  
<line x1="140" y1="228" x2="140" y2="14" stroke="currentColor" stroke-width="1" />  
<line x1="217.9" y1="75" x2="217.9" y2="120" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<line x1="95" y1="42.1" x2="95" y2="120" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<line x1="140" y1="120" x2="216" y2="76" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah2)" />  
<line x1="140" y1="120" x2="96" y2="44" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah2)" />  
<path d="M170 120 A30 30 0 0 0 166 105" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="174" y="113" font-size="12" fill="currentColor">θ</text>  
<text x="224" y="70" font-size="12" fill="currentColor">(cos θ, sin θ)</text>  
<text x="100" y="26" font-size="12" text-anchor="end" fill="currentColor">(−sin θ, cos θ)</text>  
<text x="222" y="102" font-size="11" fill="currentColor">sin θ</text>  
<text x="165" y="135" font-size="11" fill="currentColor">cos θ</text>  
<text x="91" y="85" font-size="11" text-anchor="end" fill="currentColor">cos θ</text>  
<text x="96" y="135" font-size="11" fill="currentColor">sin θ</text>  
<text x="236" y="136" font-size="11" fill="currentColor">e₁</text>  
<text x="146" y="22" font-size="11" fill="currentColor">e₂</text>  
</svg>

The second arrow's dashed triangle is the first one turned a quarter turn: its legs swap roles, and the horizontal leg now points left, hence the minus sign. Placing the landing places as columns gives the **rotation matrix**:

$$
R_\theta=\begin{pmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{pmatrix}.
$$

**Checks.**

- At $\theta=0^\circ$ the columns are $(1,0)$ and $(0,1)$, so nothing moves, as it should.
- At $\theta=90^\circ$ they are $(0,1)$ and $(-1,0)$, matching the quarter turn above.
- Each column has length $\sqrt{\cos^2\theta+\sin^2\theta}=1$.
- The columns' dot product is $-\cos\theta\sin\theta+\sin\theta\cos\theta=0$.

So the unit square stays a unit square, only turned. That is the reason rotation preserves lengths and angles.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: does a shear keep lengths and angles?

Let $B=\begin{pmatrix}1&2\quad 0&1\end{pmatrix}$. We test the unit square's two sides from the origin.

1. **Read the columns.** Column 1 is $(1,0)$ and column 2 is $(2,1)$. These are where $\mathbf e_1$ and $\mathbf e_2$ land, so they are the two sides of the new parallelogram at the origin.
2. **Compare lengths.** $|(1,0)|=1$, unchanged. $|(2,1)|=\sqrt{2^2+1^2}=\sqrt5\approx2.24$, while $\mathbf e_2$ had length $1$. The side was stretched.
3. **Test the angle.** The dot product is $(1,0)\cdot(2,1)=1\cdot2+0\cdot1=2$. The sides were perpendicular (dot product $0$), and now the dot product is not $0$. Equivalently, $\cos(\text{angle})=\dfrac{2}{1\cdot\sqrt5}\approx0.894$, whereas a right angle has cosine $0$.
4. **Conclude.** The shear changed a length and destroyed the right angle.

#### Worked Example 2: applying a rotation matrix

Rotate $\mathbf v=(2,2)$ by $60^\circ$.

1. **Fill in the formula.** $\cos60^\circ=\tfrac12$ and $\sin60^\circ=\tfrac{\sqrt3}{2}$, so the columns are $\left(\tfrac12,\tfrac{\sqrt3}2\right)$ and $\left(-\tfrac{\sqrt3}2,\tfrac12\right)$.
2. **Combine columns.**

   $$
   2\left(\tfrac12,\tfrac{\sqrt3}2\right)+2\left(-\tfrac{\sqrt3}2,\tfrac12\right)=(1,\sqrt3)+(-\sqrt3,1)=(1-\sqrt3,\;1+\sqrt3).
   $$
3. **Self-check by length.** Before: $\sqrt{4+4}=\sqrt8$. After: $(1-\sqrt3)^2+(1+\sqrt3)^2=(4-2\sqrt3)+(4+2\sqrt3)=8$. The cross terms cancel and the length is kept.
4. **Self-check by sketch.** $(2,2)$ points at $45^\circ$. Adding $60^\circ$ gives $105^\circ$, in the upper left, and indeed $(1-\sqrt3,1+\sqrt3)\approx(-0.73,\,2.73)$.

#### Faded Example 1: reflection and projection

Let $\mathbf v=(3,4)$, let $F$ be the reflection with columns $(1,0),(0,-1)$, and let $P$ be the projection with columns $(1,0),(0,0)$.

*Done for you:* $F\mathbf v=3(1,0)+4(0,-1)=(3,-4)$.

> [!question]  
> Compute $P\mathbf v$ as a combination of columns. Then compare the lengths $|\mathbf v|$, $|F\mathbf v|$, $|P\mathbf v|$. Which motion kept the length, and what does $P\mathbf v$ look like next to the dot product $\mathbf v\cdot\mathbf e_1$?

> [!check]- Answer & Why  
> $P\mathbf v=3(1,0)+4(0,0)=(3,0)$. The lengths are $|\mathbf v|=\sqrt{9+16}=5$, $|F\mathbf v|=\sqrt{9+16}=5$, and $|P\mathbf v|=3$.
>
> Reflection moves each point to its mirror twin, the same distance from the axis on the other side, so length is kept. Projection throws away the $y$-part, so the vector shrinks to its shadow. The shadow's length $3$ equals $\mathbf v\cdot\mathbf e_1=3\cdot1+4\cdot0$, the dot-product shadow from earlier.

#### Faded Example 2: a quarter-turn, mostly on your own

Rotate $\mathbf v=(3,1)$ by $90^\circ$ counterclockwise.

> [!question]  
> (a) Write the matrix $R_{90^\circ}$ from the formula. (b) Compute $R_{90^\circ}\mathbf v$. (c) Use the dot product to confirm that the result is perpendicular to $\mathbf v$.

> [!check]- Answer & Why  
> (a) $\cos90^\circ=0$ and $\sin90^\circ=1$, so $R_{90^\circ}=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$, with columns $(0,1)$ and $(-1,0)$.
>
> (b) $3(0,1)+1(-1,0)=(-1,3)$. This matches the quarter-turn rule $(p,q)\mapsto(-q,p)$.
>
> (c) $(3,1)\cdot(-1,3)=-3+3=0$, so the vectors are perpendicular, as a $90^\circ$ turn requires. The lengths also agree: $\sqrt{10}$ before and after.

#### Misconception repair

> [!warning] Misconception: "Every linear transformation preserves lengths and angles."  
> **Why it tempts.** Rotations and reflections are the motions we meet first. The grid stays evenly spaced and the origin stays fixed, and that *feels* rigid.
>
> **Why it is false.** One counterexample refutes "every". Worked Example 1 already supplies one: the shear $B$ stretched $\mathbf e_2$ from length $1$ to $\sqrt5$ and turned a right angle into a non-right angle. Scaling by $s=2$ doubles lengths. Projection sends $\mathbf e_2$ to length $0$.
>
> **What linearity actually promises.** Only that the origin is fixed and straight, evenly spaced grid lines stay straight and evenly spaced. Keeping lengths and angles is an *extra* property. In this unit's examples it appears exactly when the two columns have length $1$ and are perpendicular, so the unit square stays a unit square.
>
> **Direction of the implication.** "If a matrix is a rotation, then it keeps lengths" is true. The converse, "if it keeps lengths, then it is a rotation," is false, because reflections keep lengths too.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** The columns of $R_\theta$ are $(\cos\theta,\sin\theta)$ and $(-\sin\theta,\cos\theta)$. Explain, using what happens to the unit square, *why* a rotation keeps every length and angle, and *why* the same argument fails for the shear $\begin{pmatrix}1&k\quad 0&1\end{pmatrix}$ with $k\neq0$.
>
> **Novel application.** Consider $M=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$, which is not in the gallery. (a) Where do $\mathbf e_1$ and $\mathbf e_2$ land, and what does the unit square become? (b) Compute $M(3,1)$ and compare lengths. (c) Does $M$ keep lengths and angles? Is it a rotation? Give a reason.

> [!check]- Answer & Why  
> **Causal explanation.** The rotation's columns each have length $\sqrt{\cos^2\theta+\sin^2\theta}=1$, and their dot product is $0$. So the unit square lands as a unit square, merely turned. Since the grid is evenly spaced, every grid square becomes a congruent turned copy, so distances and angles are unchanged. For the shear, column 2 is $(k,1)$ with length $\sqrt{k^2+1}>1$, and its dot product with column 1 is $k\neq0$. The square becomes a slanted parallelogram, so the argument breaks at both the length and the perpendicularity requirements.
>
> **(a)** $\mathbf e_1\mapsto(0,1)$ and $\mathbf e_2\mapsto(1,0)$. The corners $(1,0)$ and $(0,1)$ swap, while $(0,0)$ and $(1,1)$ stay. The unit square lands on itself. This is a **reflection** across the line $y=x$, and points on that line do not move.
>
> **(b)** $M(3,1)=3(0,1)+1(1,0)=(1,3)$. Both vectors have length $\sqrt{10}$.
>
> **(c)** Yes, lengths and angles are kept: the columns have length $1$ and their dot product is $0\cdot1+1\cdot0=0$. But it is **not** a rotation. A rotation with first column $(0,1)$ needs $\cos\theta=0$ and $\sin\theta=1$, which forces column 2 to be $(-1,0)$, not $(1,0)$. Another telltale sign is that a reflection reverses the turning direction. Before, going from $\mathbf e_1$ to $\mathbf e_2$ was a counterclockwise quarter turn. Afterward, going from $(0,1)$ to $(1,0)$ is clockwise. This is the converse failure from the misconception repair: length-keeping does not imply rotation.

### Retention Anchors

**Core primitives**

- A matrix's columns are the landing places of $\mathbf e_1$ and $\mathbf e_2$. The unit square's image is the parallelogram on those columns, with $(1,1)$ landing at their sum.
- Gallery: scaling $\begin{pmatrix}s&0\quad 0&t\end{pmatrix}$, shear $\begin{pmatrix}1&k\quad 0&1\end{pmatrix}$, rotation $R_\theta=\begin{pmatrix}\cos\theta&-\sin\theta\quad \sin\theta&\cos\theta\end{pmatrix}$, reflection (mirror twin), projection (shadow).

**Causal edges**

- Fixed origin and evenly spaced grid $\Rightarrow$ the two columns determine the whole motion $\Rightarrow$ the unit square is a complete probe.
- Unit circle: $\mathbf e_1\mapsto(\cos\theta,\sin\theta)$. A quarter turn sends $(p,q)\mapsto(-q,p)$, so $\mathbf e_2\mapsto(-\sin\theta,\cos\theta)$.
- Unit-length, perpendicular columns $\Rightarrow$ the unit square stays a unit square $\Rightarrow$ lengths and angles are kept (rotations, reflections).
- Projection is the dot-product shadow, performed by a matrix, and it flattens the plane.

**Boundary conditions**

- Preserving lengths and angles is **not** a property of all linear transformations. Scaling, shear, and projection each break it.
- Rotation implies length-keeping, but length-keeping does not imply rotation (reflections keep lengths too).
- $R_\theta$ assumes counterclockwise angles from the positive $x$-axis and column vectors.
- Next unit (ch03.it04): sums and multiples of matrices.

## Matrix Sums, Multiples, and Identity

## Matrix Sums, Multiples, and Identity

### Advance Organizer

**Goal.** By the end you will be able to:

- read the shape of a matrix;
- add matrices and scale them by hand;
- build the identity matrix;
- show that for a square matrix $A$, a number $c$, and a vector $v$,

$$
(A - cI)\,v \;=\; Av - cv.
$$

**What you already have.**

- *Matrix-vector multiplication* (ch03.it02): $Av$ is the combination of $A$'s columns weighted by the components of $v$. Each column is where a basis vector lands.
- *Three dimensions and beyond* (ch02.it04): vectors can have $n$ components, and the add-and-scale rules work the same way in every size.

**When this applies.** Use these operations whenever you combine two motions of space into one matrix, or want a matrix that "does $A$, then pulls back by a multiple of the input." That second use is the key result above, and later units rely on it.

**New ideas (three).**

1. *Shape* $m \times n$.
2. *Entry-wise* addition and scaling.
3. The *identity matrix*.

> [!question] Entry Prediction  
> Let $A=\begin{bmatrix}3&1\quad 2&4\end{bmatrix}$ and $v=\begin{bmatrix}2\quad 1\end{bmatrix}$. A classmate wants to compute "$A-2I$" by **subtracting 2 from every entry** of $A$, giving $N=\begin{bmatrix}1&-1\quad 0&2\end{bmatrix}$.
>
> The goal is for $A-2I$ to act on $v$ exactly like $Av-2v$. Compute $Av-2v$, then compute $Nv$. Do they agree?

> [!check]- Answer & Why  
> $Av=\begin{bmatrix}3\cdot2+1\cdot1\quad 2\cdot2+4\cdot1\end{bmatrix}=\begin{bmatrix}7\quad 8\end{bmatrix}$ and $2v=\begin{bmatrix}4\quad 2\end{bmatrix}$, so $Av-2v=\begin{bmatrix}3\quad 6\end{bmatrix}$.
>
> But $Nv=\begin{bmatrix}1\cdot2+(-1)\cdot1\quad 0\cdot2+2\cdot1\end{bmatrix}=\begin{bmatrix}1\quad 2\end{bmatrix}$. **They disagree.**
>
> So "subtract $c$ from every entry" is not what $A-cI$ means. The rest of this unit shows what it does mean: $c$ comes off only some entries, and you will see why.

---

### Conceptual Why + Worked Example

#### Concrete: a table of numbers

Two stores record sales over three days. Rows are stores and columns are days:

$$
S=\begin{bmatrix}4&2&5\\1&3&2\end{bmatrix}\ \text{(week 1)},\qquad T=\begin{bmatrix}3&0&1\\2&2&2\end{bmatrix}\ \text{(week 2)}.
$$

The table $S$ has **2 rows and 3 columns**, so its **shape** is $2\times3$. The row count always comes first: an $m\times n$ matrix has $m$ rows and $n$ columns. A single entry is $a_{ij}$, the number in row $i$, column $j$ (the double subscript you already know).

- **Total sales over both weeks.** Add the numbers sitting in the *same position*: store 1, day 1 is $4+3=7$, and so on:

  $$
  S+T=\begin{bmatrix}7&2&6\\3&5&4\end{bmatrix}.
  $$
- **Value in pesos at ₱10 per sale.** Multiply *every* entry:

  $$
  10S=\begin{bmatrix}40&20&50\\10&30&20\end{bmatrix}.
  $$

In symbols, **entry-wise** rules mean $(A+B)_{ij}=a_{ij}+b_{ij}$ and $(cA)_{ij}=c\,a_{ij}$. This is exactly how you added and scaled vectors in ch01.it02, with a grid in place of a single column. Subtraction is addition of $(-1)$ times a matrix, so $A-B$ subtracts position by position.

Adding needs the two matrices to have the **same shape**, so that every entry has a partner.

#### Representational: what a sum does to a vector

Think of each matrix as a motion whose columns are where the basis vectors land. If $A$ has columns $\mathbf a_1,\mathbf a_2$ and $B$ has columns $\mathbf b_1,\mathbf b_2$, then $A+B$ has columns $\mathbf a_1+\mathbf b_1$ and $\mathbf a_2+\mathbf b_2$. For $v=(x,y)$, using "product as a combination of columns":

$$
(A+B)v = x(\mathbf a_1+\mathbf b_1)+y(\mathbf a_2+\mathbf b_2) = (x\mathbf a_1+y\mathbf a_2)+(x\mathbf b_1+y\mathbf b_2)=Av+Bv.
$$

In the same way, $(cA)v=c\,(Av)$. So adding matrices adds what they do, and scaling a matrix scales what it does.

#### Abstract: the identity matrix

Some motion should do *nothing*: every vector lands where it started. Its columns must be the standard unit vectors, because each basis vector stays put:

$$
I=\begin{bmatrix}1&0\\0&1\end{bmatrix}\quad(\text{columns } \mathbf e_1,\ \mathbf e_2).
$$

This is the **identity matrix**. Then $Iv=x\mathbf e_1+y\mathbf e_2=v$. It must be **square** ($n\times n$), with 1s exactly where row number equals column number (the *diagonal*) and 0s elsewhere. In 3D it is the $3\times3$ matrix with $\mathbf e_1,\mathbf e_2,\mathbf e_3$ as columns.

Scaling it by $c$ gives

$$
cI=\begin{bmatrix}c&0\\0&c\end{bmatrix},\qquad (cI)v=c\,v,
$$

a motion that stretches everything by $c$. Now **$A-cI$** means $A+(-1)(cI)$. Because $cI$ has zeros off the diagonal, the subtraction changes only the diagonal entries:

$$
A-cI=\begin{bmatrix}a_{11}-c & a_{12}\\ a_{21} & a_{22}-c\end{bmatrix}.
$$

This is exactly why the classmate's version failed: it also changed $a_{12}$ and $a_{21}$.

#### Why the key result holds

Take $A=\begin{bmatrix}a&b\quad d&e\end{bmatrix}$ and $v=\begin{bmatrix}x\quad y\end{bmatrix}$. Then

$$
(A-cI)v=\begin{bmatrix}(a-c)x+by\\ dx+(e-c)y\end{bmatrix}
=\begin{bmatrix}ax+by-cx\\ dx+ey-cy\end{bmatrix}
=Av-cv.
$$

Both routes land in the same place:

```mermaid
flowchart LR
  v["v"] -->|"apply A - cI"| R1["(A - cI)v"]
  v -->|"apply A"| Av["Av"]
  v -->|"scale by c"| cv["cv"]
  Av -->|"subtract"| R2["Av - cv"]
  cv -->|"subtract"| R2
  R1 -. "same vector" .- R2
```

#### Worked example (every step explained)

Let $A=\begin{bmatrix}3&1\quad 2&4\end{bmatrix}$, $c=2$, $v=\begin{bmatrix}2\quad 1\end{bmatrix}$ (the entry-prediction numbers).

1. **Build $2I$.** Scale the identity: $2I=\begin{bmatrix}2&0\quad 0&2\end{bmatrix}$. *Why:* the 1s become 2s and the zeros stay zero.
2. **Subtract entry by entry.** $A-2I=\begin{bmatrix}3-2&1-0\quad 2-0&4-2\end{bmatrix}=\begin{bmatrix}1&1\quad 2&2\end{bmatrix}$. *Why:* only the diagonal meets a nonzero entry of $2I$.
3. **Apply to $v$** (row-dot-column): $(A-2I)v=\begin{bmatrix}1\cdot2+1\cdot1\quad 2\cdot2+2\cdot1\end{bmatrix}=\begin{bmatrix}3\quad 6\end{bmatrix}$.
4. **Cross-check with the other route.** $Av-2v=\begin{bmatrix}7\quad 8\end{bmatrix}-\begin{bmatrix}4\quad 2\end{bmatrix}=\begin{bmatrix}3\quad 6\end{bmatrix}$. ✓ *Why:* this is the check by substitution, and it matches the prediction answer.

A second sum-and-multiple drill: with $B=\begin{bmatrix}1&-2\quad 0&5\end{bmatrix}$,

$$
A+B=\begin{bmatrix}4&-1\\2&9\end{bmatrix},\qquad 2A-B=\begin{bmatrix}6-1&2-(-2)\\4-0&8-5\end{bmatrix}=\begin{bmatrix}5&4\\4&3\end{bmatrix}.
$$

Scale first, then subtract, and watch the signs.

---

### Faded Example

Let $A=\begin{bmatrix}5&2\quad 1&4\end{bmatrix}$, $c=3$, $v=\begin{bmatrix}1\quad 2\end{bmatrix}$. Show that $(A-3I)v=Av-3v$.

> [!question] Fill in the blanks  
> **Step 1 (done).** $3I=\begin{bmatrix}3&0\quad 0&3\end{bmatrix}$.
>
> **Step 2.** $A-3I=\begin{bmatrix}\ ?&\ ?\quad \ ?&\ ?\end{bmatrix}$.
>
> **Step 3.** $(A-3I)v=\ ?$
>
> **Step 4.** $Av=\ ?$, $3v=\ ?$, so $Av-3v=\ ?$
>
> **Step 5.** Do Steps 3 and 4 agree?

> [!check]- Answer & Why  
> **Step 2.** Only the diagonal changes: $A-3I=\begin{bmatrix}2&2\quad 1&1\end{bmatrix}$ (the off-diagonal 2 and 1 stay).
>
> **Step 3.** $(A-3I)v=\begin{bmatrix}2\cdot1+2\cdot2\quad 1\cdot1+1\cdot2\end{bmatrix}=\begin{bmatrix}6\quad 3\end{bmatrix}$.
>
> **Step 4.** $Av=\begin{bmatrix}5+4\quad 1+8\end{bmatrix}=\begin{bmatrix}9\quad 9\end{bmatrix}$ and $3v=\begin{bmatrix}3\quad 6\end{bmatrix}$, so $Av-3v=\begin{bmatrix}6\quad 3\end{bmatrix}$.
>
> **Step 5.** Yes, both give $\begin{bmatrix}6\quad 3\end{bmatrix}$. This is not luck: the general argument above shows it for any $A$, $c$, $v$.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Adding a $2\times2$ to a $2\times3$ | Some entries have no partner, so the sum is **undefined** | Check shapes first; only same-shape matrices add |
| Writing "$A-c$" with $c$ a plain number | A matrix minus a number is not defined | Write $A-cI$; the $I$ turns $c$ into a matrix |
| Treating $I$ as a grid of all 1s | $Iv$ would mix components instead of leaving $v$ alone | 1s on the diagonal **only**, 0s elsewhere |
| $A$ not square (e.g. $2\times3$) | $cI$ is square, so its entries cannot pair up with $A$'s | Use $A-cI$ only when $A$ is $n\times n$ |
| Computing $Av-c$ | Subtracting a number from a vector is undefined | It is $Av-c\,v$: scale the **vector**, then subtract vectors |

[Inference] A common slip is subtracting $c$ from the *whole* matrix because "$I$ is just 1." The test vector from the entry prediction catches this in one line.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Let $A=\begin{bmatrix}1&-2\quad 3&0\end{bmatrix}$, $B=\begin{bmatrix}-1&4\quad 2&5\end{bmatrix}$, $v=\begin{bmatrix}2\quad -1\end{bmatrix}$.  
> (a) State the shape of $A$ and compute $2A-B$.  
> (b) Compute $A-3I$ and then $(A-3I)v$.  
> (c) Confirm (b) by computing $Av-3v$.

> [!check]- Answer & Why  
> (a) Shape $2\times2$. $2A=\begin{bmatrix}2&-4\quad 6&0\end{bmatrix}$, so $2A-B=\begin{bmatrix}3&-8\quad 4&-5\end{bmatrix}$. (Note $-4-4=-8$ and $0-5=-5$.)
>
> (b) $A-3I=\begin{bmatrix}-2&-2\quad 3&-3\end{bmatrix}$, so $(A-3I)v=\begin{bmatrix}-4+2\quad 6+3\end{bmatrix}=\begin{bmatrix}-2\quad 9\end{bmatrix}$.
>
> (c) $Av=\begin{bmatrix}2+2\quad 6+0\end{bmatrix}=\begin{bmatrix}4\quad 6\end{bmatrix}$, $3v=\begin{bmatrix}6\quad -3\end{bmatrix}$, so $Av-3v=\begin{bmatrix}-2\quad 9\end{bmatrix}$ ✓.
>
> Only the diagonal entries ($1\to-2$ and $0\to-3$) changed in $A$; the off-diagonal $-2$ and $3$ stayed.

> [!question] Transfer: three dimensions  
> Let $A=\begin{bmatrix}2&1&0\quad 0&2&1\quad 1&0&2\end{bmatrix}$, $c=2$, $v=\begin{bmatrix}1\quad 2\quad 3\end{bmatrix}$.  
> Write the $3\times3$ identity, compute $A-2I$, and check that $(A-2I)v=Av-2v$.

> [!check]- Answer & Why  
> $I=\begin{bmatrix}1&0&0\quad 0&1&0\quad 0&0&1\end{bmatrix}$, so $A-2I=\begin{bmatrix}0&1&0\quad 0&0&1\quad 1&0&0\end{bmatrix}$. All three diagonal 2s become 0, and every other entry is untouched.
>
> $(A-2I)v=\begin{bmatrix}2\quad 3\quad 1\end{bmatrix}$. On the other route, $Av=\begin{bmatrix}2+2\quad 4+3\quad 1+6\end{bmatrix}=\begin{bmatrix}4\quad 7\quad 7\end{bmatrix}$ and $2v=\begin{bmatrix}2\quad 4\quad 6\end{bmatrix}$, so $Av-2v=\begin{bmatrix}2\quad 3\quad 1\end{bmatrix}$ ✓.
>
> The argument did not depend on size: one $-c$ lands on each diagonal slot, and the matching component of $cv$ is what it removes.

---

### Retention Anchors

**Decision triggers**

- Two matrices to combine: check that the shapes match, then work position by position.
- "$A-cI$" appears: build $cI$ first (diagonal $c$, zeros elsewhere), then subtract.
- Unsure of a result: test it on one vector and compare with $Av-cv$.

**Invariants**

- An $m\times n$ matrix has $m$ rows and $n$ columns, in that order.
- $Iv=v$ for every $v$. $I$ is square, with 1s on the diagonal only.
- $(A-cI)v=Av-cv$ for every square $A$, number $c$, and vector $v$.

**Error traps**

- ✗ Subtracting $c$ from every entry. Subtract it from the **diagonal** only.
- ✗ Reading $I$ as all 1s.
- ✗ Writing $Av-c$ instead of $Av-cv$.
- ✗ Adding matrices of different shapes.

Next, in ch03.it05, you will practice going unaided between a described motion and its matrix.

## Unaided: Motion to Matrix and Back

## Unaided: Motion to Matrix and Back

### Advance Organizer

**Where you are:** this is the "do it from a blank page" unit of Chapter 3, *Matrices as Motions of Space*.

**What you bring:**

- *A Gallery of Motions:* scaling, shear, rotation, reflection and projection can each be written as a matrix.
- *Matrix Sums, Multiples, and Identity:* matrices add and scale entry by entry, and the identity matrix leaves every vector where it is.

**The problem solved:** you will turn a sentence such as "mirror everything across this line" into a matrix, check it, and turn an unfamiliar matrix back into a picture.

**Conventions:** vectors are written as columns when multiplied, $\mathbf{e}_1=(1,0)$, $\mathbf{e}_2=(0,1)$, and rotations are counterclockwise.

> [!question] Entry Prediction  
> A hidden $2\times2$ matrix sends $(1,0)$ to $(0,1)$. A friend says, "So it is the quarter turn." How many different $2\times2$ matrices could it be: one, two, or infinitely many? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Infinitely many.** The input $(1,0)$ reveals only the first column. The matrix has the form
>
> $$
> \begin{pmatrix}0&b\\1&d\end{pmatrix}
> $$
>
> and $b$ and $d$ can be any numbers. The quarter turn is just the choice $b=-1$, $d=0$.

### Concrete-to-Abstract Model

#### Concrete: a quarter turn

Picture a unit square on grid paper, pinned at the origin. Turn the paper a quarter turn.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 220" width="100%" style="max-width:540px" role="img">  
<title>Quarter turn before and after (svg_diagram)</title>  
<rect x="0" y="0" width="540" height="220" fill="`#ffffff`" />  
<g stroke="`#999999`" stroke-width="1"><line x1="55" y1="150" x2="240" y2="150" /><line x1="120" y1="40" x2="120" y2="185" /><line x1="320" y1="150" x2="500" y2="150" /><line x1="400" y1="40" x2="400" y2="185" /></g>  
<polygon points="120,150 160,150 160,110 120,110" fill="`#cccccc`" fill-opacity="0.5" />  
<polygon points="400,150 400,110 360,110 360,150" fill="`#cccccc`" fill-opacity="0.5" />  
<g stroke-width="3"><line x1="120" y1="150" x2="160" y2="150" stroke="`#1f6feb`" /><line x1="120" y1="150" x2="120" y2="110" stroke="`#d9730d`" /><line x1="400" y1="150" x2="400" y2="110" stroke="`#1f6feb`" /><line x1="400" y1="150" x2="360" y2="150" stroke="`#d9730d`" /></g>  
<g fill="`#1f6feb`"><polygon points="160,150 151,145 151,155" /><polygon points="400,110 395,119 405,119" /></g>  
<g fill="`#d9730d`"><polygon points="120,110 115,119 125,119" /><polygon points="360,150 369,145 369,155" /></g>  
<g stroke="`#8250df`" stroke-dasharray="5 4" stroke-width="2"><line x1="120" y1="150" x2="200" y2="110" /><line x1="400" y1="150" x2="360" y2="70" /></g>  
<g fill="`#8250df`"><circle cx="200" cy="110" r="5" /><circle cx="360" cy="70" r="5" /></g>  
<g fill="`#222222`" font-family="sans-serif" font-size="13"><text x="150" y="168">e1</text><text x="97" y="112">e2</text><text x="206" y="108">(2,1)</text><text x="406" y="112">e1 lands</text><text x="338" y="168">e2 lands</text><text x="318" y="68">(-1,2)</text><text x="95" y="210">Before (svg_diagram)</text><text x="385" y="210">After</text></g>  
</svg>

The arrow $\mathbf{e}_1$ now points up, at $(0,1)$. The arrow $\mathbf{e}_2$ now points left, at $(-1,0)$. Those two landing places are the columns:

$$
R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}
$$

#### Representational: the two-way procedure

A **test vector** is an extra input you use to check your matrix. You predict where it lands from the words alone, then see whether the matrix agrees.

```mermaid
flowchart TD
    A["Motion described in words"] --> B{"Origin fixed, grid lines straight and evenly spaced?"}
    B -- No --> C["No 2x2 matrix does this"]
    B -- Yes --> D["Find where e1 and e2 land"]
    D --> E["Write the landing places as columns"]
    E --> F["Predict a test vector from the words"]
    F --> G["Multiply the matrix by the test vector"]
    G --> H{"Same result?"}
    H -- No --> I["Recheck the columns and the prediction"]
    H -- Yes --> J["Spot check passed"]
```

For the quarter turn, take $(2,1)$, which means "2 right, 1 up". After turning, that becomes "2 up, 1 left", or $(-1,2)$. The matrix gives the same:

$$
R\begin{pmatrix}2\\1\end{pmatrix}=\begin{pmatrix}0(2)+(-1)(1)\\1(2)+0(1)\end{pmatrix}=\begin{pmatrix}-1\\2\end{pmatrix}
$$

#### Abstract: the invariant

For any matrix $A$ and any input $(x,y)$:

$$
A\begin{pmatrix}x\\y\end{pmatrix}=x\,(A\mathbf{e}_1)+y\,(A\mathbf{e}_2)
$$

Two landing places decide where **every** point goes. If a motion moves the origin, such as "slide everything right by 2", no $2\times2$ matrix can produce it, because a matrix always sends $(0,0)$ to $(0,0)$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: words to matrix

**Motion:** mirror every point across the line $y=-x$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Can it be a matrix? | The origin is on the mirror, so it stays put; mirroring keeps the grid evenly spaced. | Both conditions are needed. |
| 2. Land $\mathbf{e}_1$ | $(1,0)\to(0,-1)$ | This gives column 1. |
| 3. Land $\mathbf{e}_2$ | $(0,1)\to(-1,0)$ | This gives column 2. |
| 4. Assemble | $F=\begin{pmatrix}0&-1\quad -1&0\end{pmatrix}$ | Landing places go in as columns, not rows. |

**Step 5, test with $(3,1)$.** Predict without using $F$. Split the arrow into a part along the mirror and a part perpendicular to it:

$$
(3,1)=(1,-1)+(2,2)
$$

The mirror keeps $(1,-1)$ and reverses $(2,2)$, giving $(1,-1)+(-2,-2)=(-1,-3)$.

Now use the row-dot-column shortcut: $F(3,1)=(0\cdot3+(-1)\cdot1,\;(-1)\cdot3+0\cdot1)=(-1,-3)$. They match.

#### Worked example B: unseen matrix to sketch

$$
M=\begin{pmatrix}2&1\\0&1\end{pmatrix}
$$

1. **Read the columns:** $\mathbf{e}_1$ lands at $(2,0)$ and $\mathbf{e}_2$ lands at $(1,1)$, because columns are landing places.
2. **Add them for the far corner:** $(1,1)$ lands at $(2,0)+(1,1)=(3,1)$, because of linearity.
3. **Join the four corners:** $(0,0)$, $(2,0)$, $(3,1)$, $(1,1)$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 180" width="100%" style="max-width:480px" role="img">  
<title>Unit square moved by M (svg_diagram)</title>  
<rect x="0" y="0" width="480" height="180" fill="`#ffffff`" />  
<g stroke="`#999999`"><line x1="30" y1="130" x2="170" y2="130" /><line x1="60" y1="40" x2="60" y2="150" /><line x1="230" y1="130" x2="460" y2="130" /><line x1="260" y1="40" x2="260" y2="150" /></g>  
<polygon points="60,130 120,130 120,70 60,70" fill="`#cccccc`" fill-opacity="0.5" stroke="`#555555`" />  
<polygon points="260,130 380,130 440,70 320,70" fill="`#cccccc`" fill-opacity="0.5" stroke="`#555555`" />  
<g stroke-width="3"><line x1="60" y1="130" x2="120" y2="130" stroke="`#1f6feb`" /><line x1="60" y1="130" x2="60" y2="70" stroke="`#d9730d`" /><line x1="260" y1="130" x2="380" y2="130" stroke="`#1f6feb`" /><line x1="260" y1="130" x2="320" y2="70" stroke="`#d9730d`" /></g>  
<g fill="`#1f6feb`"><polygon points="120,130 111,125 111,135" /><polygon points="380,130 371,125 371,135" /></g>  
<g fill="`#d9730d`"><polygon points="60,70 55,79 65,79" /><polygon points="320,70 316.4,80.6 309.4,73.6" /></g>  
<g fill="`#222222`" font-family="sans-serif" font-size="13"><text x="105" y="148">(1,0)</text><text x="64" y="62">(0,1)</text><text x="365" y="148">(2,0)</text><text x="300" y="62">(1,1)</text><text x="430" y="62">(3,1)</text><text x="40" y="172">Before (svg_diagram)</text><text x="330" y="172">After</text></g>  
</svg>

**In words:** the bottom edge doubles in length, and the top edge stays at height 1 while sliding right.

#### Your turn: faded steps

> [!question] Faded A: words to matrix  
> **Motion:** project every point onto the line $y=x$ (take its perpendicular shadow on that line).  
> Given: $(1,0)$ casts its shadow at $(\tfrac12,\tfrac12)$.  
> Find where $(0,1)$ lands, write the matrix, and test it with $(3,1)$.

> [!check]- Answer & Why  
> $(0,1)$ also lands at $(\tfrac12,\tfrac12)$, because it sits at the same angle to the line, on the other side.
>
> $$
> P=\begin{pmatrix}\tfrac12&\tfrac12\\ \tfrac12&\tfrac12\end{pmatrix}
> $$
>
> **Prediction from the shadow formula:** with $\mathbf{d}=(1,1)$, the shadow of $(3,1)$ is $\frac{(3,1)\cdot\mathbf{d}}{\mathbf{d}\cdot\mathbf{d}}\,\mathbf{d}=\frac42(1,1)=(2,2)$.  
> **Matrix:** $P(3,1)=(2,2)$. They match. The columns are equal because both unit arrows cast the same shadow.

> [!question] Faded B: matrix to sketch  
> For $N=\begin{pmatrix}1&0\quad -1&1\end{pmatrix}$, list the four corners the unit square moves to and describe the motion in one sentence.

> [!check]- Answer & Why  
> The columns give $\mathbf{e}_1\to(1,-1)$ and $\mathbf{e}_2\to(0,1)$. Their sum is $(1,0)$, so the corners are $(0,0)$, $(1,-1)$, $(1,0)$, $(0,1)$.  
> In general $N(x,y)=(x,\,y-x)$: each point keeps its horizontal position and shifts vertically by $-x$. This is a **vertical shear**. Points right of the vertical axis move down, and points left of it move up.

#### Misconception repair: "one test vector is enough"

**It is not.** Compare the quarter turn $R$ with the mirror across $y=x$, which is $S=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$.

| Input | $R$ (turn) | $S$ (mirror) |
| --- | --- | --- |
| $(1,0)$ | $(0,1)$ | $(0,1)$ |
| $(0,1)$ | $(-1,0)$ | $(1,0)$ |
| $(2,1)$ | $(-1,2)$ | $(1,2)$ |

A "less simple" input does not rescue a single test. The wrong matrix $B=\begin{pmatrix}0&-1\quad 0&2\end{pmatrix}$ also sends $(2,1)$ to $(-1,2)$, yet sends $(1,0)$ to $(0,0)$.

**What does pin it down:** two **linearly independent** inputs (neither is a multiple of the other). Suppose $A$ and $C$ agree on independent $\mathbf{u}$ and $\mathbf{v}$. These form a basis, so any input is $a\mathbf{u}+b\mathbf{v}$, and

$$
A(a\mathbf{u}+b\mathbf{v})=aA\mathbf{u}+bA\mathbf{v}=aC\mathbf{u}+bC\mathbf{v}=C(a\mathbf{u}+b\mathbf{v})
$$

So $A$ and $C$ move every point identically. By contrast, testing $(1,0)$ and then $(3,0)$ adds nothing, since linearity already forces the second result.

**Choosing a spot-check vector:** use two nonzero, unequal entries, such as $(2,1)$. The input $(1,1)$ cannot detect swapped columns, because it simply adds the two columns in either order. A failed test proves something is wrong; one passed test does not prove everything is right.

### Exit Check (Production & Transfer)

Work on blank paper before opening any answer.

> [!question] 1. Explain the cause  
> A classmate checks a matrix for "stretch horizontally by 3" using only the input $(0,1)$, and it passes. Give a wrong matrix that also passes, and explain why the test missed the error.

> [!check]- Answer & Why  
> The identity $\begin{pmatrix}1&0\quad 0&1\end{pmatrix}$ passes, since the correct matrix $\begin{pmatrix}3&0\quad 0&1\end{pmatrix}$ also leaves $(0,1)$ fixed.  
> The input $(0,1)$ equals $0\,\mathbf{e}_1+1\,\mathbf{e}_2$, so it uses none of column 1. An error there is invisible to this test.

> [!question] 2. Build from a blank page  
> Every point keeps its height and slides left by twice its height. Write the matrix and verify it.

> [!check]- Answer & Why  
> $(1,0)$ has height 0, so it stays. $(0,1)$ slides left by 2, to $(-2,1)$.
>
> $$
> \begin{pmatrix}1&-2\\0&1\end{pmatrix}
> $$
>
> **Test $(3,1)$:** the words give $(3-2,\,1)=(1,1)$, and the matrix gives the same. This is a horizontal shear to the left.

> [!question] 3. Transfer: neither input is a standard unit vector  
> An unknown matrix $A$ sends $(1,1)\to(3,1)$ and $(1,-1)\to(1,-1)$. Find $A$, and say why your answer is the only one.

> [!check]- Answer & Why  
> Write the standard unit vectors using the two inputs: $\mathbf{e}_1=\tfrac12[(1,1)+(1,-1)]$ and $\mathbf{e}_2=\tfrac12[(1,1)-(1,-1)]$.  
> By linearity, $A\mathbf{e}_1=\tfrac12[(3,1)+(1,-1)]=(2,0)$ and $A\mathbf{e}_2=\tfrac12[(3,1)-(1,-1)]=(1,1)$.
>
> $$
> A=\begin{pmatrix}2&1\\0&1\end{pmatrix}
> $$
>
> It is the only one because $(1,1)$ and $(1,-1)$ are independent, so they decide where every input goes. This is the matrix $M$ from worked example B.

> [!question] 4. Sketch an unseen matrix  
> Sketch the effect of $\begin{pmatrix}0&2\quad 1&0\end{pmatrix}$ on the unit square. Then explain why the outline alone does not identify the motion.

> [!check]- Answer & Why  
> $\mathbf{e}_1\to(0,1)$ and $\mathbf{e}_2\to(2,0)$. The corners are $(0,0)$, $(0,1)$, $(2,1)$, $(2,0)$: a rectangle 2 wide and 1 tall.  
> The horizontal stretch $\begin{pmatrix}2&0\quad 0&1\end{pmatrix}$ draws the **same outline**, but sends $\mathbf{e}_1$ to $(2,0)$ instead. Label where each arrow lands. The outline shows the region covered, not which point went where.

### Retention Anchors

**Core primitives**

- Column 1 is where $(1,0)$ lands; column 2 is where $(0,1)$ lands.
- A test vector's landing place should be predicted from the words, independently of the matrix.

**Causal edges**

- Linearity → two landing places determine every output.
- Two independent matching inputs → the matrix is uniquely fixed.
- One input, or two on the same line through the origin → part of the matrix remains undetermined.

**Boundary conditions**

- A motion that moves the origin or bends or unevenly spaces the grid has no $2\times2$ matrix.
- Any independent pair can identify a matrix; $\mathbf{e}_1$ and $\mathbf{e}_2$ are the most convenient because their outputs are the columns.
- A sketch needs labeled arrows, not only an outline.

## Chapter 3 Synthesis: Matrices as Motions of Space

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    LIN["Linearity: T(u+v) = T(u) + T(v) and T(cu) = cT(u)"]
    LIN --> ORI["Origin pinned; grid lines straight, parallel, evenly spaced"]
    LIN --> SPLIT["T(a·e1 + b·e2) = a·T(e1) + b·T(e2)"]
    SPLIT --> TWO["Two landing spots T(e1), T(e2) determine every output"]
    TWO --> COL["Matrix columns = landing spots: col 1 = T(e1), col 2 = T(e2)"]
    COL --> MV["Column view: Av = x·(col 1) + y·(col 2)"]
    MV --> ROW["Row view: component i = (row i) · v; same four products, regrouped"]
    COL --> SQ["Unit square becomes the parallelogram on the columns"]
    SQ --> GAL["Gallery: scale, shear, rotate, reflect, project"]
    GAL --> KEEP["Unit-length, perpendicular columns: lengths and angles kept (rotation, reflection)"]
    COL --> DEP["Dependent columns: whole plane lands on a line or a point"]
    GAL -->|projection| DEP
    COL --> ARITH["Sums and multiples: same shape, position by position"]
    ID["Identity I: columns e1, e2, so Iv = v"] --> SHIFT["(A - cI)v = Av - cv"]
    ARITH --> SHIFT
    TWO --> UNA["Unaided: words to predicted landing spots to matrix; two independent inputs fix it"]
    BAD["Slides, curved or uneven warps"] -.->|break linearity| NOMAT["No 2x2 matrix exists"]
```

### Side-by-Side Discrimination Table

| Confusable pair | It's **A** when... | It's **B** when... | Fast test | Typical failure |
| --- | --- | --- | --- | --- |
| **Linear** vs. **"looks tidy but isn't"** (slides, $(x^2, y)$) | The origin stays put *and* the grid stays evenly spaced | The origin moves, or the spacing stretches unevenly | Check $T(\vec 0)$ first, then check whether $T(2\vec v) = 2T(\vec v)$ | Calling a slide linear because grid lines stay straight and parallel |
| **Column view** vs. **row shortcut** for $A\vec v$ | You want to *see* the motion: combine the landing arrows | You want *numbers* fast: each output component is a row dotted with $\vec v$ | Both must give the same answer, since they add the same four products | Treating a row as a landing arrow (rows give components, columns give arrows) |
| **Rotation** vs. **reflection** | Column 2 is column 1 turned a quarter-turn counterclockwise: $(p,q) \to (-q,p)$ | Column 2 is $(q,-p)$, the opposite quarter-turn, giving a mirror twin | Both keep lengths, so check the column-2 pattern, or look for a whole line of vectors that stays fixed (reflection) | "Unit-length, perpendicular columns, so it must be a rotation" |
| **Shear** vs. **scaling** | One axis stays fixed while the other slides sideways in proportion: $\begin{bmatrix}1&k\quad 0&1\end{bmatrix}$ | Each axis is stretched along itself: $\begin{bmatrix}s&0\quad 0&t\end{bmatrix}$ | Off-diagonal entry nonzero means shear; only diagonal entries means scaling | Calling any slanted picture a rotation |
| **Projection** vs. **invertible motion** | The columns are dependent, so the plane flattens onto a line | The columns are independent, so the image is the whole plane | Is one column a multiple of the other (or zero)? | Expecting to recover the original vector from its shadow |
| **$A - cI$** vs. **"subtract $c$ everywhere"** | Subtract $c$ from the **diagonal only** | Never correct for $A - cI$ | Test one vector: does $(A-cI)\vec v$ equal $A\vec v - c\vec v$? | Writing $A\vec v - c$ instead of $A\vec v - c\vec v$ |
| **Identity $I$** vs. **all-ones matrix** | 1s on the diagonal, 0s elsewhere, so every vector stays put | All entries 1, which squashes the plane onto the line $y=x$ | Apply it to $\mathbf e_1$: $I$ returns $(1,0)$, all-ones returns $(1,1)$ | Reading "identity" as "all ones" |
| **Enough data** vs. **not enough** to pin a matrix | Two inputs not on the same line through the origin | Only one input, or two inputs on the same line | Is one input a multiple of the other? | Concluding a unique matrix from a single match |

### Interleaved Practice Set

> [!question] Problem 1: Build it, compute it twice, then shift it  
> A linear transformation $T$ sends $\mathbf e_1 \mapsto (2, 1)$ and $\mathbf e_2 \mapsto (-1, 3)$.  
> (a) Write its matrix $A$.  
> (b) Compute $T(3, -2)$ with the column view, then check it with the row shortcut.  
> (c) Build $A - 2I$ and verify $(A - 2I)\vec v = A\vec v - 2\vec v$ for $\vec v = (3,-2)$.

> [!check]- Answer & Why  
> **(a)** The columns are the landing spots, so
>
> $$
> A = \begin{bmatrix} 2 & -1 \\ 1 & 3 \end{bmatrix}.
> $$
>
> **(b)** Column view: $3\begin{bmatrix}2\quad 1\end{bmatrix} + (-2)\begin{bmatrix}-1\quad 3\end{bmatrix} = \begin{bmatrix}6\quad 3\end{bmatrix} + \begin{bmatrix}2\quad -6\end{bmatrix} = \begin{bmatrix}8\quad -3\end{bmatrix}$.  
> Row shortcut: $(2,-1)\cdot(3,-2) = 6 + 2 = 8$ and $(1,3)\cdot(3,-2) = 3 - 6 = -3$. The answers agree, as they must, because both methods add the same four products.  
> **(c)** $2I$ has 2s on the diagonal only, so $A - 2I = \begin{bmatrix} 0 & -1 \quad  1 & 1 \end{bmatrix}$. Then $(A-2I)\vec v = (0 + 2,\ 3 - 2) = (2, 1)$. Separately, $A\vec v - 2\vec v = (8,-3) - (6,-4) = (2,1)$. ✓  
> **Why it matters:** this problem uses Unit 2 (columns and two computation methods) and Unit 4 (identity and $A - cI$), and the final check is the "test it on one vector" habit from Unit 4.

> [!question] Problem 2: "That's a shear, right?"  
> A classmate says the rule $S(x, y) = (x + 1,\ y)$ is a shear, because grid lines stay straight and parallel.  
> (a) Is $S$ linear? Give the fastest reason.  
> (b) Write the matrix for a real horizontal shear that sends $\mathbf e_2$ to $(1,1)$, and find where the unit square's four corners land.  
> (c) Use your matrix to find where $(2, 3)$ lands.

> [!check]- Answer & Why  
> **(a)** No. $S(0,0) = (1,0)$, so the origin moves. A slide also fails the sum rule, because the $+1$ gets counted twice: $S(\vec u + \vec v)$ adds 1 once, while $S(\vec u) + S(\vec v)$ adds it twice. Straight, parallel grid lines are a *consequence* of linearity, not the definition of it, and a slide has no $2\times 2$ matrix.  
> **(b)** $\mathbf e_1$ stays put and $\mathbf e_2 \mapsto (1,1)$, so $A = \begin{bmatrix} 1 & 1 \quad  0 & 1 \end{bmatrix}$. The corners land at $(0,0) \to (0,0)$, $(1,0) \to (1,0)$, $(0,1) \to (1,1)$, and $(1,1) \to$ column 1 + column 2 $= (2,1)$. The unit square becomes a slanted parallelogram with the same base and height.  
> **(c)** $2(1,0) + 3(1,1) = (5, 3)$. Row check: $(1,1)\cdot(2,3) = 5$ and $(0,1)\cdot(2,3) = 3$. ✓  
> **Why it matters:** this problem uses Unit 1 (linearity test), Unit 3 (shear and the unit-square probe), and Unit 2 (computation).

> [!question] Problem 3: Two length-keepers, added  
> Let $M = \begin{bmatrix} 0 & 1 \quad  1 & 0 \end{bmatrix}$ and let $R$ be the 90° counterclockwise rotation.  
> (a) A student says $M$ is a rotation because its columns have length 1 and are perpendicular. Is it? Decide using a test vector.  
> (b) Compute $M + R$. Does the sum keep lengths? What does it do to the plane?

> [!check]- Answer & Why  
> **(a)** No. $M$ is the reflection across the line $y = x$. Use the test vector $(1,1)$: $M(1,1) = (1,1)$, so it stays fixed. A 90° rotation moves every nonzero vector, and indeed $R(1,1) = (-1,1)$. You can also use the column pattern: column 1 is $(p,q) = (0,1)$, and column 2 is $(1,0) = (q,-p)$, which is the mirror pattern, not the rotation pattern $(-q,p) = (-1,0)$. Both rotations and reflections keep lengths, so keeping lengths alone does not tell you which one you have.  
> **(b)** $R = \begin{bmatrix} 0 & -1 \quad  1 & 0 \end{bmatrix}$, and adding position by position gives
>
> $$
> M + R = \begin{bmatrix} 0 & 0 \\ 2 & 0 \end{bmatrix}.
> $$
>
> The columns are $(0,2)$ and $(0,0)$, which are dependent, so the whole plane collapses onto the $y$-axis. It does not keep lengths: $\mathbf e_2$ (length 1) lands at length 0.  
> **Why it matters:** this problem uses Unit 3 (gallery, length-keeping boundary), Unit 4 (matrix sums), and Units 1–2 (dependent columns mean the image is a line). Adding two length-keeping motions does not give a length-keeping motion.

> [!question] Problem 4: Is one clue enough?  
> A linear transformation $T$ sends $(1,1) \mapsto (2,2)$. A friend concludes $A = 2I$.  
> (a) Give two *other* matrices consistent with this single clue.  
> (b) You learn one more fact: $T(1,-1) = (0,0)$. Find $A$ exactly, and describe what it does to the plane.

> [!check]- Answer & Why  
> **(a)** Any matrix whose columns add to $(2,2)$ works, because $A(1,1) = \text{col 1} + \text{col 2}$. For example, $\begin{bmatrix} 0 & 2 \quad  2 & 0 \end{bmatrix}$ or $\begin{bmatrix} 1 & 1 \quad  1 & 1 \end{bmatrix}$. One input leaves part of the matrix undetermined.  
> **(b)** The inputs $(1,1)$ and $(1,-1)$ are not on the same line through the origin, so they fix the matrix. Use linearity to recover the basis landings:  
> $\mathbf e_1 = \tfrac12(1,1) + \tfrac12(1,-1)$, so $T(\mathbf e_1) = \tfrac12(2,2) + \tfrac12(0,0) = (1,1)$.  
> $\mathbf e_2 = \tfrac12(1,1) - \tfrac12(1,-1)$, so $T(\mathbf e_2) = \tfrac12(2,2) - \tfrac12(0,0) = (1,1)$.
>
> $$
> A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}.
> $$
>
> This is the all-ones matrix, not $I$. Its columns are equal, so the plane flattens onto the line $y = x$. Check: $A(1,-1) = (1,1) - (1,1) = (0,0)$. ✓  
> **Why it matters:** this problem uses Unit 5 (when the data fixes a matrix), Unit 1 (linearity to split vectors), Unit 4 (identity vs. all-ones), and Unit 3 (flattening motions).

### Novel Transfer Challenge

> [!question] The animator's "motion arrows" panel  
> An animation app has a panel that, for any motion $A$, draws an arrow at each point $\vec v$ from $\vec v$ to where it lands. The arrow is the displacement $\vec d(\vec v) = A\vec v - \vec v$.  
> (a) Explain why the displacement rule $\vec d$ is itself linear, and write its matrix in terms of $A$.  
> (b) The app's "italic" effect pushes each point right by half its height: $(x, y) \mapsto (x + \tfrac12 y,\ y)$. Find $A$, the displacement matrix, and the set of points whose arrow has length zero. Which direction do all the arrows point?  
> (c) For the 90° counterclockwise rotation, find the displacement matrix and the arrows at $\mathbf e_1$ and $\mathbf e_2$. Does any nonzero point have a zero arrow?  
> (d) A user asks for a "slide everything right by 3" effect in the same panel, with its own displacement matrix. Explain why that request cannot be met.

> [!check]- Answer & Why  
> **(a)** From Unit 4, $A\vec v - \vec v = A\vec v - 1\cdot\vec v = (A - I)\vec v$. So $\vec d$ is multiplication by the matrix $A - I$, and every matrix rule is linear. In plain terms, the arrow at a sum is the sum of the arrows, and doubling a point doubles its arrow.  
> **(b)** $\mathbf e_1 \mapsto (1,0)$ and $\mathbf e_2 \mapsto (\tfrac12, 1)$, so $A = \begin{bmatrix} 1 & \tfrac12 \quad  0 & 1 \end{bmatrix}$, a shear. Then
>
> $$
> A - I = \begin{bmatrix} 0 & \tfrac12 \\ 0 & 0 \end{bmatrix}, \qquad \vec d(x,y) = (\tfrac12 y,\ 0).
> $$
>
> The arrow is zero exactly when $y = 0$, so every point on the $x$-axis stays put. The columns of $A - I$ are $(0,0)$ and $(\tfrac12, 0)$, which are dependent, so every arrow lies along the $x$-axis: all arrows are horizontal, longer the higher the point sits, and they point left below the axis.  
> **(c)** $R = \begin{bmatrix} 0 & -1 \quad  1 & 0 \end{bmatrix}$, so $R - I = \begin{bmatrix} -1 & -1 \quad  1 & -1 \end{bmatrix}$. The arrow at $\mathbf e_1$ is column 1, $(-1, 1)$, which matches $(0,1) - (1,0)$. The arrow at $\mathbf e_2$ is column 2, $(-1,-1)$, which matches $(-1,0) - (0,1)$. These two columns are independent, so the only vector with a zero arrow is $\vec 0$. This fits the picture: a rotation moves every point except the center.  
> **(d)** A slide's displacement is $(3,0)$ at *every* point, including the origin. But any matrix sends $\vec 0$ to $\vec 0$, so a displacement matrix must give the origin a zero arrow. The slide itself moves the origin, so it fails linearity (Unit 1) and has no $2\times2$ matrix (Unit 5 boundary). The panel would have to handle slides with a separate "add a constant" mechanism.  
> **Synthesis used:** linearity and the origin test (Unit 1), columns as landing spots and the column view (Unit 2), shear and rotation from the gallery (Unit 3), $A - cI$ with $c = 1$ (Unit 4), and building a matrix from a verbal description (Unit 5). Dependent vs. independent columns explains why the shear's arrows share one direction while the rotation's do not.


# Combining Motions: Matrix Operations

## Multiplication as Composition

## Multiplication as Composition

### Advance Organizer

In Chapter 3 you learned that a matrix is a **machine**: it takes any arrow $\mathbf v$ and moves it to a new arrow $A\mathbf v$. Its two columns record the **landing places** of the standard arrows $\mathbf e_1 = (1,0)$ and $\mathbf e_2 = (0,1)$.

Chapter 4 asks what happens when you chain two machines. Suppose a graphics program must stretch a drawing and then turn it. It could push each of a thousand points through both machines. It would be far cheaper to build one matrix that does both jobs at once.

This unit shows how to build that single matrix. Following one transformation with another is called **composing** them, and the composed matrix is written $AB$. You will use the "function as input-output rule" and "composition" ideas from earlier chapters, with matrices as the rules.

```mermaid
flowchart LR
  v["arrow v"] -->|"first: apply B"| Bv["Bv"]
  Bv -->|"then: apply A"| ABv["A(Bv)"]
  v -.->|"one combined machine: AB"| ABv
```

*Refresher on prerequisites.* A function composition $f(g(x))$ runs $g$ first and $f$ second. A matrix times a vector, $A\mathbf v$, is $v_1$ times column 1 of $A$ plus $v_2$ times column 2 of $A$.

> [!question] Entry Prediction  
> Take the arrow $\mathbf e_1 = (1,0)$. Consider two moves: a **stretch** that doubles every $x$-coordinate (and leaves $y$ alone), and a **turn** of a quarter-circle counterclockwise.
>
> (a) Where does $\mathbf e_1$ end up if you stretch first, then turn?  
> (b) Where does it end up if you turn first, then stretch?  
> (c) Do the two orders give the same landing place? Commit to a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > (a) The stretch sends $(1,0)\to(2,0)$. The turn then sends $(2,0)\to(0,2)$.  
> > (b) The turn sends $(1,0)\to(0,1)$. The stretch doubles the $x$-coordinate, which is $0$, so the arrow stays $(0,1)$.  
> > (c) No: $(0,2)$ versus $(0,1)$. Each step acts on whatever the previous step produced, so swapping the steps changes what each step sees. This unit turns that observation into a method.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a grid printed on a rubber sheet

Picture a square grid printed on a rubber sheet, pinned at the origin. Machine $B$ stretches the sheet sideways to double its width. Machine $A$ then turns the sheet a quarter-turn counterclockwise. Both machines keep the origin fixed and keep the grid lines straight and evenly spaced.

The result is still a grid with a fixed origin and even spacing. So the two-step trip behaves like a single machine of the Chapter 3 kind. Such a machine is fully described by where $\mathbf e_1$ and $\mathbf e_2$ land.

Convention used in this unit: vectors are columns, and turns are counterclockwise.

#### Representational: track the two basis arrows

We use $B=\begin{pmatrix}2&0\quad 0&1\end{pmatrix}$ (the stretch) and $A=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ (the quarter-turn).

| Arrow | After $B$ (stretch) | After $A$ (turn) = final landing |
| --- | --- | --- |
| $\mathbf e_1=(1,0)$ | $(2,0)$ | $(0,2)$ |
| $\mathbf e_2=(0,1)$ | $(0,1)$ | $(-1,0)$ |

The final column of landing places is the combined machine. Here is the same bookkeeping as a picture:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 200" role="img" aria-label="(svg_diagram) Landing places of e1 and e2 after B then A" style="max-width:420px;width:100%;height:auto;font-family:sans-serif">  
 <title>(svg_diagram) Tracking e1 and e2 through B (stretch) then A (quarter-turn)</title>  
 <line x1="30" y1="160" x2="285" y2="160" stroke="currentColor" stroke-opacity="0.45" />  
 <line x1="110" y1="188" x2="110" y2="25" stroke="currentColor" stroke-opacity="0.45" />  
 <text x="272" y="154" font-size="10" fill="currentColor">x</text>  
 <text x="116" y="32" font-size="10" fill="currentColor">y</text>  
 <path d="M155,160 Q177,134 198,158" fill="none" stroke="`#2a6fdb`" stroke-width="2" marker-end="url(#ab1)" />  
 <text x="172" y="136" font-size="11" fill="`#2a6fdb`">B</text>  
 <path d="M200,160 Q200,70 114,70" fill="none" stroke="`#2a6fdb`" stroke-width="2" marker-end="url(#ab1)" />  
 <text x="196" y="100" font-size="11" fill="`#2a6fdb`">A</text>  
 <path d="M110,115 Q65,115 65,156" fill="none" stroke="`#d9731a`" stroke-width="2" marker-end="url(#ab2)" />  
 <text x="76" y="108" font-size="11" fill="`#d9731a`">A</text>  
 <circle cx="155" cy="160" r="3.5" fill="`#2a6fdb`" />  
 <circle cx="200" cy="160" r="3.5" fill="`#2a6fdb`" />  
 <circle cx="110" cy="70" r="3.5" fill="`#2a6fdb`" />  
 <circle cx="110" cy="115" r="3.5" fill="`#d9731a`" />  
 <circle cx="65" cy="160" r="3.5" fill="`#d9731a`" />  
 <text x="124" y="178" font-size="10" fill="currentColor">e₁ (1,0)</text>  
 <text x="186" y="178" font-size="10" fill="currentColor">(2,0)</text>  
 <text x="118" y="66" font-size="10" fill="currentColor">(0,2)</text>  
 <text x="116" y="122" font-size="10" fill="currentColor">e₂ (0,1)</text>  
 <text x="30" y="178" font-size="10" fill="currentColor">(−1,0)</text>  
</svg>

*Blue is the path of $\mathbf e_1$. Orange is the path of $\mathbf e_2$, which $B$ leaves in place and $A$ then turns to $(-1,0)$.*

#### Abstract: the rule that makes the table work

The columns of the combined machine are $(0,2)$ and $(-1,0)$, so

$$
AB=\begin{pmatrix}0&-1\\2&0\end{pmatrix}.
$$

Look at where the numbers came from. The first column is $A(B\mathbf e_1)$. Since $B\mathbf e_1$ is the first column of $B$, call it $\mathbf b_1$, this equals $A\mathbf b_1$. In general:

$$
AB=\big(\,A\mathbf b_1\ \ A\mathbf b_2\,\big),\qquad (AB)\mathbf v=A(B\mathbf v).
$$

**The columns of $AB$ are $A$ applied to the columns of $B$.** The right-hand equation fixes the order: $B$ acts first and $A$ second, so you read the product **right to left**.

For symbols, let $A=\begin{pmatrix}a&b\quad c&d\end{pmatrix}$ and $B=\begin{pmatrix}p&q\quad r&s\end{pmatrix}$. Then $A\mathbf b_1=p\begin{pmatrix}a\quad c\end{pmatrix}+r\begin{pmatrix}b\quad d\end{pmatrix}$, and similarly for $\mathbf b_2$. This gives

$$
AB=\begin{pmatrix}ap+br & aq+bs\\ cp+dr & cq+ds\end{pmatrix}.
$$

You do not need to memorize this. The column method regenerates it whenever you need it.

---

### Worked Example (Complete)

**Goal:** Find $BA$ for the same $A$ and $B$, meaning turn first, then stretch. Then verify both products with a test vector.

1. **Find the landing places after $A$ (it acts first in $BA$).** These are the columns of $A$: $A\mathbf e_1=(0,1)$ and $A\mathbf e_2=(-1,0)$. *Why:* in $BA$, the matrix next to the arrow is $A$.
2. **Push each one through $B$.** $B(0,1)=0\cdot(2,0)+1\cdot(0,1)=(0,1)$. $B(-1,0)=-1\cdot(2,0)=(-2,0)$. *Why:* the second machine acts on what the first machine produced.
3. **Assemble the columns.** $BA=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}$.
4. **Verify with $\mathbf v=(1,1)$.**
   - $AB\mathbf v$: $B\mathbf v=(2,1)$, then $A(2,1)=(-1,2)$. The matrix $AB$ gives $(0\cdot1-1\cdot1,\ 2\cdot1+0)=(-1,2)$. ✓
   - $BA\mathbf v$: $A\mathbf v=(-1,1)$, then $B(-1,1)=(-2,1)$. The matrix $BA$ gives $(0-2,\ 1+0)=(-2,1)$. ✓

Both checks match the two-step trips, and $AB\neq BA$.

---

### First-Principles Mechanism & Misconceptions

#### Why right to left?

Read $AB\mathbf v$ as $A(B\mathbf v)$. The only product you can compute at the start is $B\mathbf v$, a matrix times a vector. That makes a new arrow, and only then can $A$ act on it. This is the same convention as $f(g(x))$, where $g$ sits next to $x$ and acts first. Matrices are written the way functions are, with the machine next to the input going first.

*Definition versus consequence:* "$B$ acts first" is a convention, chosen so matrices compose like functions. "The columns of $AB$ are $A\mathbf b_1, A\mathbf b_2$" is a consequence of that convention plus the fact that a combined machine is determined by where $\mathbf e_1, \mathbf e_2$ land.

**Boundary condition.** This works because both machines keep the origin fixed and keep the grid evenly spaced. Following one such machine by another preserves both properties, so a single matrix can stand in for the pair.

#### Misconception 1: "$AB$ means apply $A$ first, then $B$."

> [!question] Predict  
> Suppose this claim were true for our $A$ and $B$. Where would $\mathbf e_1$ land, and does that agree with the first column of $AB$ computed above, $(0,2)$?
>
> > [!check]- Answer & Why (Refute)  
> > Under the false reading, $\mathbf e_1\to A\mathbf e_1=(0,1)\to B(0,1)=(0,1)$. That is the first column of $BA$, not of $AB$. The "A first" reading produces the wrong matrix. Also, $A(B\mathbf v)$ has $B\mathbf v$ inside the brackets, so $B$ must finish first.

**Repair:** the matrix touching the vector goes first. Read right to left.

#### Misconception 2: "$AB=BA$, as with numbers."

> [!question] Predict  
> For our $A$ and $B$, do $AB$ and $BA$ match? How many differing columns would it take to settle the question?
>
> > [!check]- Answer & Why (Refute)  
> > $AB=\begin{pmatrix}0&-1\quad 2&0\end{pmatrix}$ and $BA=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}$, so they differ. One mismatched column is enough. A single counterexample defeats a claim of "always equal."

**Repair:** with numbers, each "machine" just scales a line, so order cannot matter. Matrices can turn and shear, so the order often matters.

---

### Contrasting Cases

Here is the swap-safe test. Track $\mathbf e_1$ and $\mathbf e_2$ through both orders. If both orders give the same landing places, the products are equal. One difference means they are not.

Let $R_{90}$ and $R_{180}$ be turns by $90°$ and $180°$, $T=\begin{pmatrix}3&0\quad 0&3\end{pmatrix}$ a uniform scaling, $H=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ a shear, and $F=\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ a reflection in the $x$-axis.

| Pair | Product, first one on the left | Swapped | Equal? | Reason |
| --- | --- | --- | --- | --- |
| $R_{90}$ and $R_{180}$ | $R_{90}R_{180}=\begin{pmatrix}0&1\quad -1&0\end{pmatrix}$ | same matrix | Yes | Turns add up in either order: $90°+180°=270°$. |
| $T$ and $H$ | $HT=\begin{pmatrix}3&3\quad 0&3\end{pmatrix}$ | same matrix | Yes | Scaling every arrow by 3 before or after $H$ is the same, by linearity. |
| $F$ and $H$ | $HF=\begin{pmatrix}1&-1\quad 0&-1\end{pmatrix}$ | $FH=\begin{pmatrix}1&1\quad 0&-1\end{pmatrix}$ | **No** | $\mathbf e_2$ goes to $(-1,-1)$ in one order and $(1,-1)$ in the other. |

**Non-example: adding is not composing.** Using $H+F=\begin{pmatrix}2&1\quad 0&0\end{pmatrix}$ sends $\mathbf e_1$ to $(2,0)$. That is the *sum* of two separate trips, $(1,0)+(1,0)$. The composition $HF$ sends $\mathbf e_1$ to $(1,0)$, which is one trip followed by another. The matrix $H+F$ does not do "reflect, then shear".

**Prediction heuristic.** Expect an order swap to be safe when both machines are pure turns about the origin, or when one is a uniform scaling. Two shears in the same direction also swap safely. Otherwise expect a difference, and let the tracking test decide.

---

### Faded Practice

#### Faded Example 1 (second half is yours)

Compute $HR$, where $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ is the quarter-turn and $H=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ is the shear. Turn first, then shear.

**Given:** $R\mathbf e_1=(0,1)$, then $H(0,1)=1\cdot(1,0)\cdot0+1\cdot(1,1)=(1,1)$. So column 1 of $HR$ is $(1,1)$.

> [!question] Your turn  
> Find column 2 of $HR$, assemble $HR$, and verify with the test vector $(1,2)$.
>
> > [!check]- Answer & Why  
> > $R\mathbf e_2=(-1,0)$. Then $H(-1,0)=-1\cdot(1,0)=(-1,0)$. So $HR=\begin{pmatrix}1&-1\quad 1&0\end{pmatrix}$.  
> > Verify: $R(1,2)=(-2,1)$, then $H(-2,1)=(-2+1,\,1)=(-1,1)$. The matrix gives $(1\cdot1-1\cdot2,\ 1\cdot1+0)=(-1,1)$. ✓ *Why it works:* each column of the product is the second machine applied to a column the first machine produced.

#### Faded Example 2 (you do all the steps)

> [!question] Your turn  
> Let $A=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$ (reflection in the line $y=x$) and $B=\begin{pmatrix}1&2\quad 0&1\end{pmatrix}$ (a shear). First, by tracking only $\mathbf e_1$ in both orders, predict whether $AB=BA$. Then compute $AB$.
>
> > [!check]- Answer & Why  
> > *Prediction:* in $AB$, $B\mathbf e_1=(1,0)$ and $A(1,0)=(0,1)$. In $BA$, $A\mathbf e_1=(0,1)$ and $B(0,1)=(2,1)$. The first columns differ, so $AB\neq BA$.  
> > *Computation:* column 1 is $A(1,0)=(0,1)$. Column 2: $B\mathbf e_2=(2,1)$, then $A(2,1)=(1,2)$. So $AB=\begin{pmatrix}0&1\quad 1&2\end{pmatrix}$. (For reference, $BA=\begin{pmatrix}2&1\quad 1&0\end{pmatrix}$.)

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two sentences, state (a) which of $A$ and $B$ acts first on $\mathbf v$ in $(AB)\mathbf v$, and (b) how to build the columns of $AB$.
>
> > [!check]- Answer & Why  
> > (a) $B$ acts first, because $(AB)\mathbf v=A(B\mathbf v)$ and $B\mathbf v$ is computed inside the brackets. (b) Column $j$ of $AB$ is $A$ applied to column $j$ of $B$, which is where the two-step trip lands $\mathbf e_j$. *Why:* the combined machine is determined by where $\mathbf e_1$ and $\mathbf e_2$ land, and $B$'s columns are exactly where the first step lands them.

> [!question] 2. Discrimination  
> Without computing any product, say which pairs you expect to give the same matrix in either order: (i) a $45°$ turn and a $10°$ turn; (ii) a shear and a quarter-turn; (iii) a uniform scaling by 2 and a reflection.
>
> > [!check]- Answer & Why  
> > (i) and (iii) are swap-safe. Turns about the origin simply add angles, and uniform scaling by 2 gives the same result before or after any linear machine. (ii) is not: for the shear $H$ and the quarter-turn $R$ above, $HR=\begin{pmatrix}1&-1\quad 1&0\end{pmatrix}$, but $RH=\begin{pmatrix}0&-1\quad 1&1\end{pmatrix}$.

> [!question] 3. Novel transfer  
> A program reflects the drawing in the $x$-axis, $F=\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$, and then turns it a quarter-turn counterclockwise, $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$. Write the single matrix for "reflect, then turn" in the correct order and compute it. Verify with $\mathbf v=(2,1)$.
>
> > [!check]- Answer & Why  
> > The product is $RF$, since $F$ acts first and sits next to $\mathbf v$. $F\mathbf e_1=(1,0)$ and $R(1,0)=(0,1)$. $F\mathbf e_2=(0,-1)$ and $R(0,-1)=(1,0)$. So $RF=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$.  
> > Verify: $F(2,1)=(2,-1)$, then $R(2,-1)=(0\cdot2+(-1)(-1),\ 2+0)=(1,2)$. The matrix gives $(0\cdot2+1\cdot1,\ 1\cdot2+0)=(1,2)$. ✓ (The swapped order $FR$ gives $\begin{pmatrix}0&-1\quad -1&0\end{pmatrix}$, a different matrix.)

> [!question] 4. Spiral link (functions)  
> Let $f(x)=x^2$ and $g(x)=x+1$. Compute $f(g(4))$ and $g(f(4))$. Which of these corresponds to "$AB\mathbf v$" if $f$ plays $A$ and $g$ plays $B$, and why is the difference unsurprising?
>
> > [!check]- Answer & Why  
> > $f(g(4))=f(5)=25$ and $g(f(4))=g(16)=17$. The first matches $AB\mathbf v$, because $g$ (like $B$) sits next to the input and acts first. Order already mattered for ordinary functions. Matrices are just functions on arrows, so a difference between $AB$ and $BA$ is expected.

---

### Retention Anchors

**Primitives**

- $AB$ is the single machine that does $B$ first, then $A$.
- Columns of $AB$ are $A\mathbf b_1$ and $A\mathbf b_2$: the second machine applied to the first machine's landing places.
- Read $AB\mathbf v$ right to left: $A(B\mathbf v)$.

**Causal edges**

- Both machines fix the origin and keep the grid even, so their composition does too, and one matrix can replace the pair.
- A machine is determined by where $\mathbf e_1$ and $\mathbf e_2$ land, so tracking those two arrows builds the product.
- The first step's output is the second step's input, so swapping the order usually changes the landing places.

**Refuted misconceptions**

- "$AB$ means $A$ first": false. $B$ acts first, because $B\mathbf v$ is inside the brackets.
- "$AB=BA$ always": false. A single counterexample (stretch and turn) refutes it. Swap-safe pairs exist, such as turns with turns or a uniform scaling with anything, but they are special.

## Products of Compatible Shapes

## Products of Compatible Shapes

### Advance Organizer

**Goal.** Given two matrices, you will be able to:

1. say whether their product exists,
2. predict its shape before calculating,
3. compute any single entry without computing the rest.

**Three words used throughout**

| Term | Meaning |
| --- | --- |
| **Entry** | One number inside a matrix |
| **Shape** $m \times n$ | $m$ rows (across) by $n$ columns (down), always in that order |
| **Undefined** | The expression has no value, so there is nothing to calculate |

**Refreshers**

- **Multiplication as composition:** $AB$ means "do $B$ first, then $A$", and the columns of $AB$ are $A$ applied to the columns of $B$.
- **Matrix sums:** addition works entry by entry on two matrices of the same shape.
- **Summation:** $\sum_{k=1}^{3} x_k$ means $x_1 + x_2 + x_3$.

**When this procedure applies.** Use it whenever two matrices are written side by side, as in $AB$.

### Entry Prediction

> [!question] Entry Prediction  
> These two matrices have the same shape, $2 \times 3$:
>
> $$
> A=\begin{bmatrix}1&2&0\\-1&3&4\end{bmatrix} \qquad M=\begin{bmatrix}2&1&1\\0&5&2\end{bmatrix}
> $$
>
> Can you compute the product $AM$? Decide, and give a reason in terms of "do $M$ first, then $A$".

> [!check]- Answer & Why  
> **No. $AM$ is undefined.**
>
> $M$ has 2 rows, so each of its outputs has 2 components. $A$ has 3 columns, so it needs an input with 3 components, one number to scale each column. The output of $M$ cannot be fed into $A$.
>
> [Inference] A tempting answer is "yes, multiply matching entries", because addition works that way. A product of matrices means one motion followed by another, and matching entries does not carry that out.

### Conceptual Why + Worked Example

#### Why the shapes must fit

An $m \times n$ matrix takes in a vector with $n$ components and gives out a vector with $m$ components.

So let $A$ be $m \times n$ and $B$ be $n \times p$. In $AB$, matrix $B$ acts first.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 180" role="img" aria-label="Shape flow through B then A (svg_diagram)">  
<title>Shape flow through B then A (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="180" fill="`#ffffff`" />  
<text x="360" y="22" text-anchor="middle" font-size="15" fill="`#000000`">Shape flow through B, then A (svg_diagram)</text>  
<g fill="`#f3f3f3`" stroke="`#555555`">  
<rect x="10" y="55" width="120" height="50" rx="20" />  
<rect x="290" y="55" width="140" height="50" rx="20" />  
<rect x="590" y="55" width="120" height="50" rx="20" />  
</g>  
<rect x="160" y="50" width="100" height="60" fill="`#9fc5e8`" stroke="`#222222`" />  
<rect x="460" y="50" width="100" height="60" fill="`#ffd966`" stroke="`#222222`" />  
<g stroke="`#222222`" stroke-width="2">  
<line x1="130" y1="80" x2="154" y2="80" />  
<line x1="260" y1="80" x2="284" y2="80" />  
<line x1="430" y1="80" x2="454" y2="80" />  
<line x1="560" y1="80" x2="584" y2="80" />  
</g>  
<g fill="`#222222`">  
<polygon points="160,80 150,75 150,85" />  
<polygon points="290,80 280,75 280,85" />  
<polygon points="460,80 450,75 450,85" />  
<polygon points="590,80 580,75 580,85" />  
</g>  
<g text-anchor="middle" font-size="14" fill="`#000000`">  
<text x="70" y="85">p numbers</text>  
<text x="210" y="76">B</text>  
<text x="210" y="96">n × p</text>  
<text x="360" y="85">n numbers</text>  
<text x="510" y="76">A</text>  
<text x="510" y="96">m × n</text>  
<text x="650" y="85">m numbers</text>  
<text x="360" y="158">Whole trip AB: p numbers in, m numbers out, so AB is m × p</text>  
</g>  
<path d="M160 122 L160 132 L560 132 L560 122" fill="none" stroke="`#222222`" />  
</svg>

This gives **shape compatibility**. Write the two shapes next to each other:

$$
(m \times \underbrace{n)\,(n}_{\text{must match}} \times p) \;\longrightarrow\; m \times p
$$

- The **inner numbers** (columns of the left, rows of the right) must be equal.
- The **outer numbers** give the shape of the answer.

#### Why rows meet columns

You already know two facts:

1. Column $j$ of $AB$ is $A$ applied to column $j$ of $B$.
2. When $A$ is applied to a vector, component $i$ of the result is (row $i$ of $A$) · (that vector).

Put them together and you get the **row-by-column rule**:

$$
\text{entry in row } i, \text{ column } j \text{ of } AB = (\text{row } i \text{ of } A)\cdot(\text{column } j \text{ of } B)
$$

The row comes from the **left** matrix and the column from the **right** matrix. Their lengths are both $n$, which is the inner-number condition again.

#### Worked Example

Compute $AB$ for

$$
A=\begin{bmatrix}1&2&0\\-1&3&4\end{bmatrix} \qquad B=\begin{bmatrix}2&1\\0&-2\\5&3\end{bmatrix}
$$

**Step 1: check the shapes.** $(2 \times 3)(3 \times 2)$. The inner numbers are $3$ and $3$, so the product exists.  
*Why first:* if they differ, any later arithmetic is meaningless.

**Step 2: draw the empty answer.** The outer numbers give $2 \times 2$.  
*Why:* you now know there are exactly four entries to find.

**Step 3: fill each position with one row and one column.** The position tells you which to use.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 450 230" role="img" aria-label="Row 2 of A meets column 1 of B (svg_diagram)">  
<title>Row 2 of A meets column 1 of B (svg_diagram)</title>  
<rect x="0" y="0" width="450" height="230" fill="`#ffffff`" />  
<text x="225" y="24" text-anchor="middle" font-size="14" fill="`#000000`">Row 2 of A meets column 1 of B (svg_diagram)</text>  
<rect x="20" y="110" width="120" height="40" fill="`#ffd966`" />  
<rect x="190" y="50" width="40" height="120" fill="`#9fc5e8`" />  
<rect x="340" y="110" width="40" height="40" fill="`#b6d7a8`" />  
<g fill="none" stroke="`#333333`">  
<path d="M20 70H140V150H20Z M20 110H140 M60 70V150 M100 70V150" />  
<path d="M190 50H270V170H190Z M190 90H270 M190 130H270 M230 50V170" />  
<path d="M340 70H420V150H340Z M340 110H420 M380 70V150" />  
</g>  
<g text-anchor="middle" font-size="15" fill="`#000000`">  
<text x="40" y="95">1</text><text x="80" y="95">2</text><text x="120" y="95">0</text>  
<text x="40" y="135">−1</text><text x="80" y="135">3</text><text x="120" y="135">4</text>  
<text x="210" y="75">2</text><text x="250" y="75">1</text>  
<text x="210" y="115">0</text><text x="250" y="115">−2</text>  
<text x="210" y="155">5</text><text x="250" y="155">3</text>  
<text x="360" y="95">2</text><text x="400" y="95">−3</text>  
<text x="360" y="135">18</text><text x="400" y="135">5</text>  
<text x="165" y="115">×</text><text x="305" y="115">=</text>  
<text x="80" y="190">A: 2 × 3</text><text x="230" y="190">B: 3 × 2</text><text x="380" y="190">AB: 2 × 2</text>  
<text x="225" y="218">(−1)(2) + (3)(0) + (4)(5) = 18</text>  
</g>  
</svg>

| Position | Row of $A$ | Column of $B$ | Calculation | Entry |
| --- | --- | --- | --- | --- |
| $(1,1)$ | $(1,2,0)$ | $(2,0,5)$ | $2+0+0$ | $2$ |
| $(1,2)$ | $(1,2,0)$ | $(1,-2,3)$ | $1-4+0$ | $-3$ |
| $(2,1)$ | $(-1,3,4)$ | $(2,0,5)$ | $-2+0+20$ | $18$ |
| $(2,2)$ | $(-1,3,4)$ | $(1,-2,3)$ | $-1-6+12$ | $5$ |

$$
AB=\begin{bmatrix}2&-3\\18&5\end{bmatrix}
$$

**Step 4: self-check one column another way.** Column 1 of $AB$ should be a combination of the columns of $A$, weighted by $(2,0,5)$:

$$
2\begin{bmatrix}1\\-1\end{bmatrix}+0\begin{bmatrix}2\\3\end{bmatrix}+5\begin{bmatrix}0\\4\end{bmatrix}=\begin{bmatrix}2\\18\end{bmatrix}
$$

It matches.

#### The entry formula with Σ

Write $a_{ik}$ for the entry of $A$ in row $i$, column $k$, and $(AB)_{ij}$ for the entry of $AB$ in row $i$, column $j$. For $A$ of shape $m \times n$ and $B$ of shape $n \times p$:

$$
(AB)_{ij}=\sum_{k=1}^{n} a_{ik}\,b_{kj}
$$

| Symbol | Job | Range |
| --- | --- | --- |
| $i$ | Picks the row of $A$; stays fixed during the sum | $1$ to $m$ |
| $j$ | Picks the column of $B$; stays fixed during the sum | $1$ to $p$ |
| $k$ | Walks along the row and down the column together | $1$ to $n$ |

For the highlighted entry:

$$
(AB)_{21}=\sum_{k=1}^{3}a_{2k}b_{k1}=a_{21}b_{11}+a_{22}b_{21}+a_{23}b_{31}=18
$$

This is the component formula for the dot product that you derived earlier, $u_1v_1+u_2v_2$, extended to $n$ components. Here $u$ is a row of $A$ and $v$ is a column of $B$.

#### Why not entry by entry?

Take the matrix that reflects the plane across the line $y=x$:

$$
R=\begin{bmatrix}0&1\\1&0\end{bmatrix}
$$

Reflecting twice returns every point to where it started, so $RR$ must be the identity matrix.

| Method | Result for $RR$ | What it claims |
| --- | --- | --- |
| Row-by-column | $\begin{bmatrix}1&0\quad 0&1\end{bmatrix}$ | Two reflections change nothing (correct) |
| Entry by entry | $\begin{bmatrix}0&1\quad 1&0\end{bmatrix}$ | Two reflections equal one reflection (false) |

This one counterexample is enough to rule out the entry-by-entry method.

### Faded Example

Compute $AB$ for

$$
A=\begin{bmatrix}2&-1\\0&3\\4&1\end{bmatrix} \qquad B=\begin{bmatrix}1&0&-2\\5&2&1\end{bmatrix}
$$

> [!question] Part 1: Shape  
> Fill the blanks: $A$ is ___ × ___, $B$ is ___ × ___. The inner numbers are ___ and ___, so $AB$ is ___ × ___. Each entry is a sum of ___ terms.

> [!check]- Answer & Why  
> $A$ is $3\times2$ and $B$ is $2\times3$. The inner numbers are $2$ and $2$, so $AB$ is $3\times3$. Each entry has **2 terms**.
>
> *Why:* the number of terms is the shared inner number, because a row of $A$ and a column of $B$ each hold 2 numbers. The outer numbers do not affect the length of the sum.

**Shown for you:** $(AB)_{11} = (2)(1)+(-1)(5) = -3$

> [!question] Part 2: Missing entries  
> First complete: $(AB)_{12} = (2)(\_\_) + (-1)(\_\_) = \_\_$
>
> Then find the three entries marked "?" with no template:
>
> $$
> AB=\begin{bmatrix}-3&(AB)_{12}&-5\\15&6&?\\?&2&?\end{bmatrix}
> $$

> [!check]- Answer & Why
>
> - $(AB)_{12}=(2)(0)+(-1)(2)=-2$, using row 1 of $A$ and column 2 of $B$.
> - $(AB)_{23}=(0)(-2)+(3)(1)=3$, using row 2 and column 3.
> - $(AB)_{31}=(4)(1)+(1)(5)=9$, using row 3 and column 1.
> - $(AB)_{33}=(4)(-2)+(1)(1)=-7$, using row 3 and column 3.
>
> $$
> AB=\begin{bmatrix}-3&-2&-5\\15&6&3\\9&2&-7\end{bmatrix}
> $$
>
> *Why this works:* the two subscripts of the answer are an address. The first names the row of the left matrix, and the second names the column of the right matrix.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Inner numbers differ | $AB$ is undefined | Stop and state the mismatch |
| Same shape, but not square (such as $2\times3$ twice) | Undefined, although addition would work | Apply the inner-number test, not the "same shape" test |
| Square, same size ($n\times n$ twice) | Defined, and the answer is $n\times n$ | Still use row-by-column |
| Right matrix is a single column ($n\times1$) | The answer is $m\times1$ | This is the familiar matrix-times-vector calculation |
| Asked for $(AB)_{ij}$ with $i>m$ or $j>p$ | That entry does not exist | Check the answer's shape first |

**Do not repair a mismatch.** Adding zeros, dropping a row, or swapping the written order changes the question into a different one.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem
>
> $$
> C=\begin{bmatrix}1&0&2&-1\\3&1&0&2\\-2&4&1&3\end{bmatrix} \qquad D=\begin{bmatrix}1&2\\0&-1\\4&3\\2&5\end{bmatrix}
> $$
>
> 1. What is the shape of $CD$?
> 2. Compute $(CD)_{32}$ and $(CD)_{21}$ only.
> 3. Does $(CD)_{42}$ exist?
> 4. Is $CC$ defined?

> [!check]- Answer & Why
>
> 1. $(3\times4)(4\times2)$ gives $3\times2$. The inner 4s match, and the outer numbers are 3 and 2.
> 2. Row 3 of $C$ with column 2 of $D$: $(-2)(2)+(4)(-1)+(1)(3)+(3)(5)=10$.  
>    Row 2 of $C$ with column 1 of $D$: $(3)(1)+(1)(0)+(0)(4)+(2)(2)=7$.
> 3. **No.** $CD$ has only 3 rows.
> 4. **No.** $(3\times4)(3\times4)$ has inner numbers $4$ and $3$. The output of the first motion has 3 components, but the second needs 4.

> [!question] Transfer: a very thin pair
>
> $$
> u=\begin{bmatrix}2\\-1\\3\end{bmatrix} \qquad w=\begin{bmatrix}1&4&-2\end{bmatrix}
> $$
>
> Here $u$ is $3\times1$ and $w$ is $1\times3$. Is $uw$ defined? If so, compute it. Then describe the span of its columns.

> [!check]- Answer & Why  
> $(3\times1)(1\times3)$ has matching inner 1s, so $uw$ is defined and is $3\times3$.
>
> Each row of $u$ holds one number, and so does each column of $w$. Every entry is therefore a one-term sum:
>
> $$
> uw=\begin{bmatrix}2&8&-4\\-1&-4&2\\3&12&-6\end{bmatrix}
> $$
>
> The columns are $1u$, $4u$ and $-2u$. Their span is the **line** through the origin in the direction of $u$.
>
> *Why:* $w$ acts first and turns a 3-component vector into a single number. Then $u$ scales itself by that number, so every output lies along $u$.

### Retention Anchors

**Decision triggers**

- You see $AB$: write both shapes before any arithmetic.
- You need one entry: take that row from the left and that column from the right.

**Invariants (always true when $AB$ is defined)**

- $(m\times n)(n\times p)$ gives $m\times p$.
- Each entry is a sum of exactly $n$ products.
- $(AB)_{ij}=\sum_{k=1}^{n}a_{ik}b_{kj}$, where the repeated index $k$ is the one that moves.

**Error traps**

| Trap | Correction |
| --- | --- |
| Multiplying matching entries | Rows of the left meet columns of the right |
| "Same shape, so I can multiply" | Only the inner numbers decide |
| Taking the row from the right matrix | Row from the left, column from the right |
| Reading $m\times n$ as columns by rows | Rows first, then columns |

**Coming next:** now that you can compute products, you will test which familiar algebra rules still hold for them.

## Which Algebra Rules Survive

## Which Algebra Rules Survive

### Advance Organizer

**Where this fits.** In Chapter 4 you learned that a matrix is a motion of the plane, and that a product $AB$ means "do $B$ first, then $A$." Two refreshers from earlier units:

- The columns of $AB$ are $A$ applied to the columns of $B$.
- A single **counterexample** (one concrete case where a claim fails) disproves a claim. Proving a claim for *all* cases needs an argument written with symbols.

**The problem this unit solves.** Your algebra habits were all built on numbers. Some of them still work for matrices, and some quietly break. If you use a broken habit, you get wrong answers that look reasonable. This unit sorts the habits using four ideas, each defined here:

| Term | Plain meaning |
| --- | --- |
| **Associativity** | Moving the brackets in a product of three things does not change the result. |
| **Distributivity** | Multiplication spreads over addition. |
| **Commute** | Two things *commute* if swapping their order changes nothing. *Non-commutativity* means order can matter. |
| **Cancel** | Dropping a common factor from both sides of an equation, as in going from $ab = ac$ to $b = c$. |

**Status of claims.** Everything below is established mathematics, and every numerical claim is backed by a hand computation shown on the page. The only labeled item is a guess about what learners tend to expect, marked **[Inference]**.

> [!question] Entry Prediction  
> Here are five habits from number algebra. Before reading on, commit to a guess for each. Will it **always hold**, or **fail sometimes**, when the letters are 2×2 matrices?
>
> 1. $ab = ba$
> 2. $(ab)c = a(bc)$
> 3. $a(b + c) = ab + ac$
> 4. If $ab = ac$ and $a \neq 0$, then $b = c$
> 5. If $ab = 0$, then $a = 0$ or $b = 0$

> [!check]- Answer & Why  
> Habits **2 and 3 survive**. Habits **1, 4 and 5 fail**. The survivors hold because a matrix product is *composition of motions*, and composition has structure that does not depend on the particular numbers. The failures hold only for numbers, because numbers have special properties that matrices lack. Numbers always commute, and a nonzero number can always be divided out. The rest of this unit explains each verdict with a computation.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: order of everyday actions

Put on socks, then shoes. Now put on shoes, then socks. Same two actions, very different outcomes. Matrix motions are the same: the *order* is part of the recipe.

You already met this with functions. Let $f(x) = x + 1$ and $g(x) = 2x$, and start from 3:

- Double first, then add 1: $f(g(3)) = f(6) = 7$.
- Add 1 first, then double: $g(f(3)) = g(4) = 8$.

A matrix is a function that moves vectors, so we should expect the same behavior.

#### Step 2. Representational: trace one vector

Let $R$ rotate the plane 90° counterclockwise, with columns $(0,1)$ and $(-1,0)$. Let $D$ stretch horizontally by 2, with columns $(2,0)$ and $(0,1)$:

$$
R = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad D = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}.
$$

Track the vector $e_1 = (1,0)$ through both orders:

| Product | First motion | Second motion | Where $e_1$ lands |
| --- | --- | --- | --- |
| $DR$ (rotate, then stretch) | $R e_1 = (0,1)$ | $D(0,1) = (0,1)$ | $(0,1)$ |
| $RD$ (stretch, then rotate) | $D e_1 = (2,0)$ | $R(2,0) = (0,2)$ | $(0,2)$ |

The same starting vector lands in two different places, so $DR \neq RD$.

#### Step 3. Abstract: the rule

> **Non-commutativity.** For matrices, $AB = BA$ is *not* a law. For some pairs it happens to be true, and for others it fails.

One counterexample like the one above is enough to refute "always equal." It does not say the two are *never* equal, as the Contrasting Cases section shows.

---

#### Worked Example 1. Compute both products in full

Compute $DR$ and $RD$ as matrices. Each column of a product is the left matrix applied to a column of the right matrix.

**Computing $DR$.** The columns of $R$ are $(0,1)$ and $(-1,0)$.

- $D(0,1) = (0,1)$, because the stretch does not touch the second component.
- $D(-1,0) = (-2,0)$.
- So $DR = \begin{pmatrix} 0 & -2 \quad  1 & 0 \end{pmatrix}$.

**Computing $RD$.** The columns of $D$ are $(2,0)$ and $(0,1)$.

- $R(2,0) = (0,2)$, since the rotation sends $(1,0)$ to $(0,1)$ and this vector is twice as long.
- $R(0,1) = (-1,0)$.
- So $RD = \begin{pmatrix} 0 & -1 \quad  2 & 0 \end{pmatrix}$.

The matrices differ, and the first column of each matches the table above.

> [!question] Faded Example 1  
> Let $S = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$ (a shear) and $P = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ (flatten every vector onto the $x$-axis). I will give you $SP = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$. Compute $PS$, then say whether $S$ and $P$ commute.

> [!check]- Answer & Why  
> The columns of $S$ are $(1,0)$ and $(1,1)$. Applying $P$ to each:
>
> - $P(1,0) = (1,0)$
> - $P(1,1) = (1,0)$, since $P$ keeps only the first component.
>
> So $PS = \begin{pmatrix} 1 & 1 \quad  0 & 0 \end{pmatrix}$. This is not equal to $SP$, so they do not commute. Geometrically, in $PS$ the shear moves $e_2$ to $(1,1)$ before the flattening, so $e_2$ ends at $(1,0)$. In $SP$ the flattening sends $e_2$ to the origin first, and the shear leaves the origin alone.

---

### First-Principles Mechanism & Misconceptions

#### Associativity: why the brackets do not matter

Take three matrices $A$, $B$, $C$ and any vector $v$. Because a product means "do the right one first":

$$
((AB)C)\,v = (AB)(Cv) = A\big(B(Cv)\big), \qquad (A(BC))\,v = A\big((BC)v\big) = A\big(B(Cv)\big).
$$

Both bracketings turn into the same instruction: **apply $C$, then $B$, then $A$**. The brackets only decide which two steps get bundled into one matrix first.

Two matrices that send *every* vector to the same place are equal. In particular they send $e_1$ and $e_2$ to the same places, so their columns agree. Therefore:

$$
(AB)C = A(BC).
$$

```mermaid
flowchart LR
  v([v]) --> C[C first]
  C --> B[B second]
  B --> A[A third]
  A --> w([same result either way])
  X["(AB)C bundles A and B"] -.-> B
  X -.-> A
  Y["A(BC) bundles B and C"] -.-> C
  Y -.-> B
```

The diagram shows one chain of three steps. The two bracketings are two ways of grouping that chain, not two different chains.

#### Worked Example 2. Confirm associativity on numbers

Use $A = S$ (shear), $B = R$ (rotation), $C = D$ (stretch). We already have $RD = \begin{pmatrix} 0 & -1 \quad  2 & 0 \end{pmatrix}$.

**Left grouping, $S(RD)$.** The columns of $RD$ are $(0,2)$ and $(-1,0)$.

- $S(0,2) = (0+2, 2) = (2,2)$.
- $S(-1,0) = (-1,0)$.
- So $S(RD) = \begin{pmatrix} 2 & -1 \quad  2 & 0 \end{pmatrix}$.

**Right grouping, $(SR)D$.** First, $SR$: the columns of $R$ are $(0,1)$ and $(-1,0)$.

- $S(0,1) = (1,1)$ and $S(-1,0) = (-1,0)$.
- So $SR = \begin{pmatrix} 1 & -1 \quad  1 & 0 \end{pmatrix}$.

Now apply $SR$ to the columns of $D$:

- $(SR)(2,0) = 2\cdot(1,1) = (2,2)$.
- $(SR)(0,1) = (-1,0)$.
- So $(SR)D = \begin{pmatrix} 2 & -1 \quad  2 & 0 \end{pmatrix}$.

The two groupings agree, as the argument predicted. Note that the *order* of the letters never changed. Associativity moves brackets, not letters.

---

#### Distributivity: two versions, because order matters

Multiplication spreads over addition, but since $AB \neq BA$ in general, a factor on the left and a factor on the right are different statements:

$$
A(B + C) = AB + AC, \qquad (B + C)A = BA + CA.
$$

**Why the left version holds.** For any vector $v$:

$$
\big(A(B+C)\big)v = A\big((B+C)v\big) = A(Bv + Cv) = A(Bv) + A(Cv) = (AB + AC)v.
$$

- The second equality holds because adding matrices entry by entry adds their columns, so $(B+C)v = Bv + Cv$.
- The third equality is linearity of $A$ (it respects addition of vectors).

**Why the right version holds.**

$$
\big((B+C)A\big)v = (B+C)(Av) = B(Av) + C(Av) = (BA + CA)v.
$$

In both cases the two sides agree on every vector, so they are equal matrices.

#### Worked Example 3. Distributivity with shadows

Let $P = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ (shadow on the $x$-axis) and $Q = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$ (shadow on the $y$-axis). The two shadows add back to the whole vector, so $P + Q = I$.

Check $S(P+Q) = SP + SQ$:

- Left side: $S(P+Q) = SI = S = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$.
- $SP = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ (computed earlier).
- $SQ$: the columns of $Q$ are $(0,0)$ and $(0,1)$, and $S(0,1) = (1,1)$, so $SQ = \begin{pmatrix} 0 & 1 \quad  0 & 1 \end{pmatrix}$.
- Sum: $SP + SQ = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix} = S$. ✓

> [!question] Faded Example 2  
> Check the *right* version, $(P+Q)S = PS + QS$. You already know $PS = \begin{pmatrix} 1 & 1 \quad  0 & 0 \end{pmatrix}$. Compute $QS$, add, and compare with $(P+Q)S$.

> [!check]- Answer & Why  
> The columns of $S$ are $(1,0)$ and $(1,1)$. Applying $Q$ (which keeps only the second component):
>
> - $Q(1,0) = (0,0)$
> - $Q(1,1) = (0,1)$
>
> So $QS = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$, and $PS + QS = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$. Since $P + Q = I$, the left side is $IS = S$, which is the same matrix. ✓ The rule holds because $P$ and $Q$ each process the *same* motion $S$ first and their outputs are then added.

---

#### Misconception 1. "If $AB = 0$, then $A = 0$ or $B = 0$"

**[Inference]** Many learners expect this rule to carry over from numbers. It is the habit behind solving $(x-1)(x-2) = 0$ by setting each factor to zero. The prediction below is based on how that habit usually transfers.

> [!question] Predict  
> Take $P = \begin{pmatrix} 1 & 0 \quad  0 & 0 \end{pmatrix}$ and $Q = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$. Neither is the zero matrix. Is $PQ$ the zero matrix?

> [!check]- Answer & Why  
> Yes. The columns of $Q$ are $(0,0)$ and $(0,1)$. Applying $P$: $P(0,0) = (0,0)$, and $P(0,1) = (0,0)$ because $P$ keeps only the first component and this vector has none. So $PQ = \begin{pmatrix} 0 & 0 \quad  0 & 0 \end{pmatrix}$, even though neither factor is zero.

**Refute.** The picture explains it. $Q$ sends every vector onto the $y$-axis, since $Q(x,y) = (0,y)$. $P$ sends every vector onto the $x$-axis and sends the whole $y$-axis to the origin. First squash onto the $y$-axis, then squash the $y$-axis to a point, and everything ends at the origin. This one pair is a counterexample, and it refutes the rule.

**Repair.** The same shape of argument rescues the quadratic habit. For numbers, $(x-1)(x-2) = 0$ forces $x = 1$ or $x = 2$. For matrices, let $M = \begin{pmatrix} 1 & 0 \quad  0 & 2 \end{pmatrix}$. Then $M - I = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$ and $M - 2I = \begin{pmatrix} -1 & 0 \quad  0 & 0 \end{pmatrix}$, and their product is the zero matrix. Using distributivity and $MI = IM = M$, that product expands to $M^2 - 3M + 2I$, so $M$ satisfies the quadratic. Yet $M \neq I$ and $M \neq 2I$. The number rule "one factor must be zero" does **not** transfer.

What *is* true is the **converse direction**: if $A = 0$ or $B = 0$, then $AB = 0$. The "if" holds, but its converse fails.

#### Misconception 2. Cancelling a common matrix

For numbers, $ab = ac$ with $a \neq 0$ lets us conclude $b = c$ by dividing by $a$. For matrices, we have no safe matrix version of that step.

**Worked counterexample.** Keep $P$ and take

$$
B = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}, \qquad C = \begin{pmatrix} 1 & 2 \\ 7 & -9 \end{pmatrix}.
$$

- Columns of $B$: $(1,3)$ and $(2,4)$. Applying $P$ gives $(1,0)$ and $(2,0)$, so $PB = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$.
- Columns of $C$: $(1,7)$ and $(2,-9)$. Applying $P$ gives $(1,0)$ and $(2,0)$, so $PC = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$.

So $PB = PC$ and $P \neq 0$, but $B \neq C$.

**Why.** $P$ discards the second component. Whatever differences $B$ and $C$ have in their bottom rows are erased before the result is written down, so the output cannot reveal them. Cancelling is only safe when the matrix never sends two different vectors to the same place. Later units show how to test for that. Until you have checked it, treat cancelling as unavailable.

> [!question] Faded Example 3  
> With the same $P$ and $B = \begin{pmatrix} 1 & 2 \quad  3 & 4 \end{pmatrix}$, build a different matrix $C \neq B$ with $PB = PC$. Explain your choice in one sentence.

> [!check]- Answer & Why  
> One answer is $C = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$. $P$ keeps only each column's first component, and $C$ has the same first components as $B$ (1 and 2) in its top row, so $PC = \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix} = PB$. Any matrix with top row $(1, 2)$ and *any* bottom row works, because $P$ erases the bottom row.

---

### Contrasting Cases

**Do these pairs commute?** (Computed by hand with the column rule.)

| Pair | $AB$ | $BA$ | Commute? |
| --- | --- | --- | --- |
| Rotation by 90° ($R$) and rotation by 180° ($-I$) | $\begin{pmatrix} 0 & 1 \quad  -1 & 0 \end{pmatrix}$ | $\begin{pmatrix} 0 & 1 \quad  -1 & 0 \end{pmatrix}$ | **Yes** |
| Scaling by 2 ($2I$) and shear $S$ | $\begin{pmatrix} 2 & 2 \quad  0 & 2 \end{pmatrix}$ | $\begin{pmatrix} 2 & 2 \quad  0 & 2 \end{pmatrix}$ | **Yes** |
| Stretch $D$ and rotation $R$ (non-example) | $DR = \begin{pmatrix} 0 & -2 \quad  1 & 0 \end{pmatrix}$ | $RD = \begin{pmatrix} 0 & -1 \quad  2 & 0 \end{pmatrix}$ | **No** |

**Lesson.** Two rotations about the same point commute because turning by 90° then 180° ends in the same orientation as 180° then 90°. Scaling by 2 commutes with everything because it just doubles each output. Commuting is a coincidence of *particular* pairs, never something to assume.

**Cancellation, side by side.**

| Matrix $A$ | Does $AB = AC \Rightarrow B = C$? | Reason |
| --- | --- | --- |
| $2I$ | **Yes** | $2B = 2C$ entry by entry, so halve every entry. |
| $P$ (flatten onto the $x$-axis) | **No** | $P$ sends different vectors to the same place; the earlier example shows $PB = PC$ with $B \neq C$. |

**Common thread.** Associativity and distributivity hold for every choice of matrices, because they follow from "a product is a composition and acts on every vector." Commuting, cancelling, and the zero-product rule depend on the particular matrices, so they cannot be used as general laws.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why $(AB)C = A(BC)$ for all matrices. Your answer should name the shared instruction both sides reduce to, and explain why agreeing on every vector is enough to make two matrices equal.

> [!check]- Answer & Why  
> Both sides, applied to a vector $v$, reduce to "apply $C$, then $B$, then $A$," so they send every vector to the same place. The brackets only decide which two steps are bundled into one matrix first. Two matrices that agree on every vector agree on $e_1$ and $e_2$, so their columns match, and matrices with the same columns are equal.

> [!question] 2. Discrimination  
> Which of these hold for **all** 2×2 matrices?  
> (a) $(AB)C = A(BC)$ (b) $AB = BA$ (c) $(B+C)A = BA + CA$ (d) if $AB = AC$ and $A \neq 0$, then $B = C$ (e) if $AB = 0$, then $A = 0$ or $B = 0$ (f) if $A = 0$, then $AB = 0$

> [!check]- Answer & Why  
> Exactly **(a), (c) and (f)**.
>
> - (a) and (c) follow from composition and linearity.
> - (f) holds because the zero matrix sends every vector to the origin, so anything applied after it stays there.
> - (b) fails for $D$ and $R$.
> - (d) fails for $P$ with different bottom rows in $B$ and $C$.
> - (e) fails for $PQ = 0$.

> [!question] 3. Novel transfer: a nonzero matrix that squares to zero  
> Find a 2×2 matrix $N \neq 0$ with $NN = 0$. Verify it by computing columns, and say what $N$ does geometrically.

> [!check]- Answer & Why  
> Take $N = \begin{pmatrix} 0 & 1 \quad  0 & 0 \end{pmatrix}$, with columns $(0,0)$ and $(1,0)$.
>
> - First column of $NN$: $N(0,0) = (0,0)$.
> - Second column of $NN$: $N(1,0) = (0,0)$, since $(1,0)$ is $e_1$ and the first column of $N$ is zero.
>
> So $NN = 0$ while $N \neq 0$. Geometrically, $N$ sends $e_2 \to e_1$ and $e_1 \to$ origin, so applying it twice sends $e_2 \to e_1 \to$ origin. Even "$x^2 = 0 \Rightarrow x = 0$" fails for matrices.

> [!question] 4. Novel transfer: expanding a square  
> For numbers, $(a+b)^2 = a^2 + 2ab + b^2$. For matrices, expand $(A+B)(A+B)$ using only the rules that survive. State which rule justifies each step, and say what changes about the middle term.

> [!check]- Answer & Why  
> $(A+B)(A+B) = A(A+B) + B(A+B)$ by right distributivity, then $= AA + AB + BA + BB$ by left distributivity. The middle terms are $AB + BA$, which equals $2AB$ only if $A$ and $B$ commute. For example, with $A = P$ and $B = S$ from earlier: $(P+S)^2 = \begin{pmatrix} 4 & 3 \quad  0 & 1 \end{pmatrix}$, and $P^2 + PS + SP + S^2$ gives the same matrix, but $P^2 + 2PS + S^2 = \begin{pmatrix} 4 & 4 \quad  0 & 1 \end{pmatrix}$ does not.

> [!question] 5. Spiral link (quadratics and factoring)  
> Solve $x^2 - 7x + 12 = 0$ by factoring and the zero-product property. Then show that $M = \begin{pmatrix} 3 & 0 \quad  0 & 4 \end{pmatrix}$ satisfies $M^2 - 7M + 12I = 0$ even though $M$ is neither $3I$ nor $4I$.

> [!check]- Answer & Why  
> For numbers: $(x-3)(x-4) = 0$, so $x = 3$ or $x = 4$, because a product of two numbers is zero only if one factor is. For the matrix, $M - 3I = \begin{pmatrix} 0 & 0 \quad  0 & 1 \end{pmatrix}$ and $M - 4I = \begin{pmatrix} -1 & 0 \quad  0 & 0 \end{pmatrix}$. Their product is the zero matrix, and by distributivity (with $MI = IM = M$) that product equals $M^2 - 7M + 12I$. But $M \neq 3I$ and $M \neq 4I$, so the zero-product step that finishes the number problem is exactly the step that is unavailable for matrices.

---

### Retention Anchors

**Lean primitives**

- A product $AB$ is a *composition*: do $B$, then $A$.
- Two matrices that agree on every vector (equivalently, on $e_1$ and $e_2$) are equal.

**Causal edges**

- Composition of three steps is one chain, so brackets only choose a grouping, which gives **associativity**.
- Matrix addition adds columns and matrices respect vector addition, so multiplication spreads over addition, which gives **distributivity** (left and right are separate statements).
- Order of motions matters (socks, then shoes), so **non-commutativity** is the default, and commuting is a coincidence of particular pairs.
- A matrix like $P$ sends different vectors to the same place, so its output cannot reveal what differed, which gives **failure of cancellation**.

**Refuted misconceptions**

- ✗ "$AB = BA$": refuted by $DR \neq RD$.
- ✗ "$AB = AC$, $A \neq 0 \Rightarrow B = C$": refuted by $PB = PC$.
- ✗ "$AB = 0 \Rightarrow A = 0$ or $B = 0$": refuted by $PQ = 0$ (and by $NN = 0$).
- ✓ What remains true: if $A = 0$ or $B = 0$, then $AB = 0$.

## Transpose and Symmetry

## Transpose and Symmetry

### Advance Organizer

**Where you are.** Chapter 4 builds the algebra of matrices. You can already add matrices, scale them, and multiply compatible shapes. This unit adds one new operation, flipping a matrix so that its rows become its columns, and then asks how that flip interacts with multiplication.

**Two one-line refreshers.**

- *Products of compatible shapes (ch04.it02):* an $m\times n$ matrix times an $n\times p$ matrix gives an $m\times p$ matrix, and entry $(i,j)$ of $AB$ is row $i$ of $A$ dotted with column $j$ of $B$, so $(AB)_{ij}=\sum_{k} A_{ik}B_{kj}$.
- *Component formula (ch01.it06):* $u\cdot v = u_1v_1+u_2v_2+\dots+u_nv_n$. You multiply matching components and add the results.

**The problems this unit solves.**

1. The dot product combines two vectors and the matrix product combines two matrices. Transpose lets you write the dot product *as* a matrix product, so you work in a single language.
2. Some matrices come out unchanged when you flip them. These **symmetric** matrices show up constantly, for example in distance tables and in products like $A^{\mathsf T}A$.
3. When you flip a *product*, the factors have to come back in some order. The answer is the reverse order, and this unit derives why.

**Convention used here.** Every vector is written as a column, which is an $n\times 1$ matrix. The symbol $A^{\mathsf T}$ is read "$A$ transpose."

> [!question] Entry Prediction  
> $A$ is $2\times 3$ and $B$ is $3\times 4$, so $AB$ is $2\times 4$. Flipping $AB$ (rows ↔ columns) gives a $4\times 2$ matrix. Flipping $A$ gives a $3\times 2$ matrix, and flipping $B$ gives a $4\times 3$ matrix.  
> Which product could possibly equal the flipped $AB$: $A^{\mathsf T}B^{\mathsf T}$ or $B^{\mathsf T}A^{\mathsf T}$? Commit to an answer, and say what it suggests about order.

> [!check]- Answer & Why  
> $A^{\mathsf T}B^{\mathsf T}$ is $(3\times 2)(4\times 3)$. Its inner sizes are $2$ and $4$, which don't match, so the product **isn't even defined**. $B^{\mathsf T}A^{\mathsf T}$ is $(4\times 3)(3\times 2) = 4\times 2$, which is exactly the shape the flipped $AB$ has. Shape bookkeeping alone forces the **reversed** order. The rest of this unit shows that the entries agree as well, not just the shapes.

---

### Concrete-to-Abstract Model

#### Concrete: a gradebook turned sideways

A teacher's gradebook lists students as rows and quizzes as columns:

|  | Quiz 1 | Quiz 2 | Quiz 3 |
| --- | --- | --- | --- |
| Ana | 1 | 2 | 3 |
| Ben | 4 | 5 | 6 |

A colleague wants the same data with quizzes as rows:

|  | Ana | Ben |
| --- | --- | --- |
| Quiz 1 | 1 | 4 |
| Quiz 2 | 2 | 5 |
| Quiz 3 | 3 | 6 |

Nothing was computed and nothing was lost. Ana's *row* became Ana's *column*. Every number kept its meaning ("Ana's Quiz 2 score is 2") and only its address changed.

#### Representational: a mirror across the main diagonal

As matrices:

$$
A=\begin{bmatrix}1&2&3\\4&5&6\end{bmatrix}\qquad A^{\mathsf T}=\begin{bmatrix}1&4\\2&5\\3&6\end{bmatrix}
$$

The **main diagonal** is the set of entries whose row number equals their column number ($A_{11}, A_{22}, \dots$). Transposing reflects every entry across that diagonal like a mirror. The entry in row $i$, column $j$ moves to row $j$, column $i$, and diagonal entries stay where they are. Trace two of them: the $2$ at position $(1,2)$ lands at $(2,1)$, and the $6$ at $(2,3)$ lands at $(3,2)$.

#### Abstract: the definition

$$
\boxed{(A^{\mathsf T})_{ij} = A_{ji}}\qquad\text{an } m\times n \text{ matrix becomes } n\times m.
$$

Three **consequences** follow from applying the definition entry by entry:

- $(A^{\mathsf T})^{\mathsf T}=A$, because flipping twice returns every entry to its original seat.
- $(A+B)^{\mathsf T}=A^{\mathsf T}+B^{\mathsf T}$.
- $(cA)^{\mathsf T}=cA^{\mathsf T}$.

**Invariant:** transposing never changes a number, only its address. Keep this in mind for the product rule below.

---

#### Symmetric matrices

A matrix is **symmetric** when flipping it changes nothing: $A^{\mathsf T}=A$. Entry by entry, that means $A_{ij}=A_{ji}$ for every $i, j$. A symmetric matrix must be **square**, because an $m\times n$ matrix can only equal its $n\times m$ flip when $m=n$.

*Concrete case:* a road-distance chart between towns P, Q, and R. The distance from P to Q equals the distance from Q to P, so the chart mirrors across its diagonal of zeros:

$$
S=\begin{bmatrix}0&5&8\\5&0&3\\8&3&0\end{bmatrix}
$$

*Non-example:* the shear $\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ has a $2$ above the diagonal but a $0$ in the mirrored spot below it.

> [!question] Quick Sort  
> Which of these are symmetric?  
> (a) $\begin{bmatrix}2&-4\quad -4&7\end{bmatrix}$ (b) $\begin{bmatrix}1&2&3\quad 2&1&2\end{bmatrix}$ (c) $\begin{bmatrix}0&1\quad -1&0\end{bmatrix}$

> [!check]- Answer & Why  
> **Only (a).** In (a), the $-4$ above the diagonal matches the $-4$ below it.  
> (b) is $2\times 3$, and its transpose is $3\times 2$. Different shapes can never be equal.  
> (c) has $1$ above the diagonal and $-1$ below. The *sizes* match but the *signs* don't, and symmetry needs exact equality.

#### Dot product as a matrix product (spiral to ch01.it06)

Treat a column vector $u$ as an $n\times 1$ matrix. Then $u^{\mathsf T}$ is a $1\times n$ row, and

$$
u^{\mathsf T}v:\ (1\times n)(n\times 1)\ \to\ 1\times 1.
$$

That single entry is the row of $u^{\mathsf T}$ dotted with the column $v$, which is $\sum_k u_kv_k$, exactly the component formula. Agreeing to treat a $1\times 1$ matrix as the number inside it gives:

$$
\boxed{u\cdot v = u^{\mathsf T}v}
$$

*Example:* with $u=\begin{bmatrix}2\quad -1\quad 3\end{bmatrix}$ and $v=\begin{bmatrix}4\quad 0\quad 1\end{bmatrix}$:

$$
u^{\mathsf T}v=\begin{bmatrix}2&-1&3\end{bmatrix}\begin{bmatrix}4\\0\\1\end{bmatrix}=8+0+3=11.
$$

**Boundary:** $uv^{\mathsf T}$ is $(n\times 1)(1\times n)=n\times n$. That is a whole table of products, not a number, so the placement of the $\mathsf T$ matters.

---

#### Structural derivation: $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$

Let $A$ be $m\times n$ and $B$ be $n\times p$. Pick any position $(i,j)$ and compute both sides.

**Left side.**

1. Definition of transpose: $\big((AB)^{\mathsf T}\big)_{ij}=(AB)_{ji}$.
2. Entry formula: $(AB)_{ji}=\sum_{k=1}^{n}A_{jk}B_{ki}$. This is row $j$ of $A$ dotted with column $i$ of $B$.

**Right side.**

3. Entry formula: $(B^{\mathsf T}A^{\mathsf T})_{ij}=\sum_{k}(B^{\mathsf T})_{ik}(A^{\mathsf T})_{kj}$.
4. Definition of transpose, applied twice: $=\sum_k B_{ki}A_{jk}$.

**Close.** Each term $B_{ki}A_{jk}$ equals $A_{jk}B_{ki}$ because *ordinary numbers* commute. The two sums match term for term at every position $(i,j)$, so the matrices are equal.

```mermaid
flowchart LR
  L1["Entry (i,j) of (AB)ᵀ"] -->|"definition of transpose"| L2["Entry (j,i) of AB"]
  L2 -->|"row-by-column rule"| M["Σ_k A_jk · B_ki<br/>row j of A · column i of B"]
  R1["Entry (i,j) of BᵀAᵀ"] -->|"row-by-column rule"| R2["Σ_k (Bᵀ)_ik · (Aᵀ)_kj"]
  R2 -->|"definition of transpose, twice"| R3["Σ_k B_ki · A_jk"]
  R3 -->|"numbers commute"| M
```

**Causal picture.** In $AB$, $A$ supplies the *rows* and $B$ supplies the *columns*. Transposing turns columns into rows, so the material that used to supply columns (from $B$) must now supply rows. That means $B^{\mathsf T}$ has to stand on the **left**.

Notice where commutativity entered: only between the *numbers* $A_{jk}$ and $B_{ki}$, never between the matrices themselves.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: verify $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$ by hand

$$
A=\begin{bmatrix}1&0&2\\-1&3&1\end{bmatrix}\ (2\times 3),\qquad B=\begin{bmatrix}2&1\\0&-1\\1&4\end{bmatrix}\ (3\times 2)
$$

| Step | Computation | Why |
| --- | --- | --- |
| 1. Shapes | $AB$: $(2\times3)(3\times2)=2\times2$ | Inner sizes match, so the product exists. |
| 2. $AB$ | $(1,0,2)\cdot(2,0,1)=4$; $(1,0,2)\cdot(1,-1,4)=9$; $(-1,3,1)\cdot(2,0,1)=-1$; $(-1,3,1)\cdot(1,-1,4)=0$ | Row-by-column rule. |
| 3. Result | $AB=\begin{bmatrix}4&9\quad -1&0\end{bmatrix}$, so $(AB)^{\mathsf T}=\begin{bmatrix}4&-1\quad 9&0\end{bmatrix}$ | Mirror across the diagonal: the $9$ and the $-1$ swap. |
| 4. Flip factors | $B^{\mathsf T}=\begin{bmatrix}2&0&1\quad 1&-1&4\end{bmatrix}$, $A^{\mathsf T}=\begin{bmatrix}1&-1\quad 0&3\quad 2&1\end{bmatrix}$ | Each row of the original becomes a column. |
| 5. $B^{\mathsf T}A^{\mathsf T}$ | $(2,0,1)\cdot(1,0,2)=4$; $(2,0,1)\cdot(-1,3,1)=-1$; $(1,-1,4)\cdot(1,0,2)=9$; $(1,-1,4)\cdot(-1,3,1)=0$ | $(2\times3)(3\times2)=2\times2$. |
| 6. Compare | $B^{\mathsf T}A^{\mathsf T}=\begin{bmatrix}4&-1\quad 9&0\end{bmatrix}=(AB)^{\mathsf T}$ ✓ | Every entry matches, as the derivation predicted. |

Look at step 5: the dot products are **the same pairs of lists** as in step 2, just landing in mirrored positions. That is the invariant at work, since transposing moves numbers without changing them.

#### Faded Example

$$
A=\begin{bmatrix}1&2\\3&0\end{bmatrix},\qquad B=\begin{bmatrix}0&1\\-1&4\end{bmatrix}
$$

The following steps are already done:

- $AB=\begin{bmatrix}-2&9\quad 0&3\end{bmatrix}$, so $(AB)^{\mathsf T}=\begin{bmatrix}-2&0\quad 9&3\end{bmatrix}$.
- $B^{\mathsf T}=\begin{bmatrix}0&-1\quad 1&4\end{bmatrix}$ and $A^{\mathsf T}=\begin{bmatrix}1&3\quad 2&0\end{bmatrix}$.
- The top row of $B^{\mathsf T}A^{\mathsf T}$ is $(0,-1)\cdot(1,2)=-2$ and $(0,-1)\cdot(3,0)=0$.

> [!question] Your Step  
> Compute the **bottom row** of $B^{\mathsf T}A^{\mathsf T}$ and decide whether it matches $(AB)^{\mathsf T}$.

> [!check]- Answer & Why  
> The bottom row of $B^{\mathsf T}$ is $(1,4)$.
>
> - Against column 1 of $A^{\mathsf T}$: $(1,4)\cdot(1,2)=1+8=9$.
> - Against column 2 of $A^{\mathsf T}$: $(1,4)\cdot(3,0)=3+0=3$.
>
> So $B^{\mathsf T}A^{\mathsf T}=\begin{bmatrix}-2&0\quad 9&3\end{bmatrix}$, which matches $(AB)^{\mathsf T}$. The $9$ came from the same pairing ($(1,2)$ with $(1,4)$) that produced the $9$ in $AB$, only moved to the mirrored seat.

> [!question] Your Step (tempting shortcut)  
> Using the same $A$ and $B$, compute $A^{\mathsf T}B^{\mathsf T}$. Does it equal $(AB)^{\mathsf T}$?

> [!check]- Answer & Why  
> Rows of $A^{\mathsf T}$: $(1,3)$ and $(2,0)$. Columns of $B^{\mathsf T}$: $(0,1)$ and $(-1,4)$.
>
> - $(1,3)\cdot(0,1)=3$
> - $(1,3)\cdot(-1,4)=11$
> - $(2,0)\cdot(0,1)=0$
> - $(2,0)\cdot(-1,4)=-2$
>
> So $A^{\mathsf T}B^{\mathsf T}=\begin{bmatrix}3&11\quad 0&-2\end{bmatrix}\neq\begin{bmatrix}-2&0\quad 9&3\end{bmatrix}$. Keeping the original order pairs the wrong rows with the wrong columns, so even the individual dot products come out different.

---

#### Misconception Repair: "$(AB)^{\mathsf T}=A^{\mathsf T}B^{\mathsf T}$"

**Why it's tempting.** Transpose passes straight through sums, $(A+B)^{\mathsf T}=A^{\mathsf T}+B^{\mathsf T}$, and through scaling. It feels natural to extend that pattern to products and keep the order.

**Refutation 1: shape.** In the worked example, $A^{\mathsf T}B^{\mathsf T}$ is $(3\times2)(2\times3)=3\times 3$, while $(AB)^{\mathsf T}$ is $2\times 2$. Matrices of different shapes cannot be equal.

**Refutation 2: a square counterexample**, where both products exist. Take $A=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ and $B=\begin{bmatrix}1&0\quad 1&1\end{bmatrix}$. Then

$$
AB=\begin{bmatrix}2&1\\1&1\end{bmatrix}\ \Rightarrow\ (AB)^{\mathsf T}=\begin{bmatrix}2&1\\1&1\end{bmatrix},\qquad A^{\mathsf T}B^{\mathsf T}=\begin{bmatrix}1&0\\1&1\end{bmatrix}\begin{bmatrix}1&1\\0&1\end{bmatrix}=\begin{bmatrix}1&1\\1&2\end{bmatrix}.
$$

These differ at position $(1,1)$, where one has $2$ and the other has $1$. A single counterexample is enough to kill a general claim.

**Refutation 3: the entry formula.** Compare the two at position $(i,j)$:

- $(A^{\mathsf T}B^{\mathsf T})_{ij}=\sum_k A_{ki}B_{jk}$ pairs *column* $i$ of $A$ with *row* $j$ of $B$. Those are the wrong pieces.
- $\big((AB)^{\mathsf T}\big)_{ij}=\sum_k A_{jk}B_{ki}$ pairs row $j$ of $A$ with column $i$ of $B$. Those are the pieces a product actually uses.

**Repair rule:** transposing a product **reverses the order**, just as the shapes in the Entry Prediction demanded.

---

### Exit Check (Production & Transfer)

> [!question] 1 · Causal Explanation  
> In your own words, explain *why* the order must reverse in $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$, using the idea of which factor supplies rows and which supplies columns. Then predict $(ABC)^{\mathsf T}$.

> [!check]- Answer & Why  
> In $AB$, every entry is a row of $A$ dotted with a column of $B$. Transposing turns the result's columns into rows. The columns of $AB$ were built from $B$'s columns, so after flipping, $B$'s material supplies the rows. A row-supplier must sit on the left of a product, so $B^{\mathsf T}$ goes first.
>
> For three factors, group them as $(AB)C$ using associativity. Then
>
> $$
> \big((AB)C\big)^{\mathsf T}=C^{\mathsf T}(AB)^{\mathsf T}=C^{\mathsf T}B^{\mathsf T}A^{\mathsf T}.
> $$
>
> The full list reverses.

> [!question] 2 · Novel Application: $M^{\mathsf T}M$  
> (a) Use the product rule to show that $M^{\mathsf T}M$ is symmetric for **any** matrix $M$.  
> (b) Check this by computing $M^{\mathsf T}M$ for $M=\begin{bmatrix}1&2\quad 0&1\quad 3&-1\end{bmatrix}$.

> [!check]- Answer & Why  
> **(a)** $(M^{\mathsf T}M)^{\mathsf T}=M^{\mathsf T}(M^{\mathsf T})^{\mathsf T}=M^{\mathsf T}M$. The product rule reverses the factors, and flipping twice gives back $M$. A matrix equal to its own transpose is symmetric by definition.
>
> **(b)** $M^{\mathsf T}=\begin{bmatrix}1&0&3\quad 2&1&-1\end{bmatrix}$, and $M^{\mathsf T}M$ is $(2\times3)(3\times2)=2\times2$:
>
> - Position $(1,1)$: $1+0+9=10$.
> - Position $(1,2)$: $(1,0,3)\cdot(2,1,-1)=2+0-3=-1$.
> - Position $(2,1)$: also $-1$, from the same two lists in the other order.
> - Position $(2,2)$: $4+1+1=6$.
>
> So $M^{\mathsf T}M=\begin{bmatrix}10&-1\quad -1&6\end{bmatrix}$, which is symmetric.
>
> **Deeper why:** entry $(i,j)$ of $M^{\mathsf T}M$ is column $i$ of $M$ dotted with column $j$ of $M$. Since the dot product is symmetric, $u\cdot v = v\cdot u$, the table mirrors across its diagonal.

> [!question] 3 · Transfer: Moving a Matrix Across a Dot Product  
> Rewrite $(Au)\cdot v$ using $u^{\mathsf T}v$ notation, and show that it equals $u\cdot(A^{\mathsf T}v)$.  
> Then check it with $A=\begin{bmatrix}1&2\quad 0&3\end{bmatrix}$, $u=\begin{bmatrix}1\quad 1\end{bmatrix}$, $v=\begin{bmatrix}2\quad -1\end{bmatrix}$.

> [!check]- Answer & Why  
> **General argument:**
>
> $$
> (Au)\cdot v=(Au)^{\mathsf T}v=(u^{\mathsf T}A^{\mathsf T})v=u^{\mathsf T}(A^{\mathsf T}v)=u\cdot(A^{\mathsf T}v).
> $$
>
> The steps are, in order: the dot product as $u^{\mathsf T}v$, the product rule (a vector is an $n\times1$ matrix, so the rule applies to it), associativity, and the dot product as $u^{\mathsf T}v$ again.
>
> **Numeric check:**
>
> - Left side: $Au=\begin{bmatrix}3\quad 3\end{bmatrix}$, so $(Au)\cdot v=6-3=3$.
> - Right side: $A^{\mathsf T}=\begin{bmatrix}1&0\quad 2&3\end{bmatrix}$, so $A^{\mathsf T}v=\begin{bmatrix}2\quad 1\end{bmatrix}$ and $u\cdot(A^{\mathsf T}v)=2+1=3$. ✓
>
> A matrix can "hop" to the other side of a dot product, but it arrives transposed.

---

### Retention Anchors

| Type | Anchor |
| --- | --- |
| **Core primitive** | $(A^{\mathsf T})_{ij}=A_{ji}$. The matrix is mirrored across its main diagonal, so $m\times n$ becomes $n\times m$. |
| **Core primitive** | A matrix is symmetric when $A^{\mathsf T}=A$, which means $A_{ij}=A_{ji}$ and the matrix is square. |
| **Core primitive** | $u\cdot v=u^{\mathsf T}v$, a $(1\times n)(n\times 1)$ product that gives a single number. |
| **Core primitive** | $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$, and more generally $(ABC)^{\mathsf T}=C^{\mathsf T}B^{\mathsf T}A^{\mathsf T}$. |
| **Causal edge** | Transposing moves numbers without changing them, so the same dot products reappear in mirrored seats. |
| **Causal edge** | Whoever supplies columns in $AB$ (that is, $B$) supplies rows after flipping, so $B^{\mathsf T}$ goes on the left. |
| **Causal edge** | The only commuting step in the derivation is between *numbers* ($A_{jk}B_{ki}=B_{ki}A_{jk}$), never between matrices. |
| **Causal edge** | Because $(M^{\mathsf T}M)^{\mathsf T}=M^{\mathsf T}M$, the matrix $M^{\mathsf T}M$ is always symmetric, and its entries are dot products of the columns of $M$. |
| **Boundary** | $A^{\mathsf T}B^{\mathsf T}$ may be undefined or have the wrong shape, and even when it is defined it generally differs from $(AB)^{\mathsf T}$. |
| **Boundary** | $u^{\mathsf T}v$ is a number, but $uv^{\mathsf T}$ is an $n\times n$ table. |
| **Boundary** | A non-square matrix can never be symmetric. |

**Next:** ch04.it05, the *Unaided Matrix Operations Workshop*, where you'll combine sums, products, and transposes on your own without worked scaffolds.

## Unaided Matrix Operations Workshop

## Unaided Matrix Operations Workshop

### Advance Organizer

**Goal.** Starting from a blank page, evaluate an expression such as $SR - 2I$ or $(AB)^{\mathsf T} + 3C$ by hand, then check your result against the motions (or tables) it came from.

**What you already have**

- **Which algebra rules survive (ch04.it03):** you may regroup brackets and distribute, but you may not swap factors or cancel them.
- **Transpose and symmetry (ch04.it04):** transposing turns rows into columns, and $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$.
- **Earlier links:** a matrix's columns are where the basis vectors land (ch03.it05), a product $AB$ means "do $B$, then $A$" (ch04.it01), and the inner sizes of a product must match (ch04.it02).

**When this procedure applies:** any time an expression combines two or more of multiplying, adding, scaling and transposing.

**One term to learn first.** A **test vector** is a small vector that you choose and feed through your final matrix and, separately, through the original expression. If the two outputs differ, something is wrong.

> [!question] Entry Prediction  
> Let $S=\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ (a shear), $R=\begin{bmatrix}0&-1\quad 1&0\end{bmatrix}$ (a quarter turn counterclockwise) and $v=\begin{bmatrix}3\quad 1\end{bmatrix}$.
>
> You need $SRv$. A classmate says, "Shearing first is easier, so I'll shear $v$ and then turn it." Predict: will they get the right vector?

> [!check]- Answer & Why  
> **No.** $SRv$ means turn first, then shear, because the factor next to $v$ acts first.
>
> - Correct: $Rv=\begin{bmatrix}-1\quad 3\end{bmatrix}$, then $S(Rv)=\begin{bmatrix}5\quad 3\end{bmatrix}$.
> - Classmate: $Sv=\begin{bmatrix}5\quad 1\end{bmatrix}$, then $R(Sv)=\begin{bmatrix}-1\quad 5\end{bmatrix}$.
>
> They computed $RSv$, which answers a different question. Shearing before turning and turning before shearing are different motions.

### Conceptual Why + Worked Example

#### Why the method works

A product is a **composition** (one motion followed by another). So there are always two ways to find where a vector ends up:

1. **Build, then apply:** combine everything into one matrix $M$, then compute $Mv$.
2. **Apply step by step:** push $v$ through the original factors one at a time, rightmost first.

The rules guarantee that these agree. For example, $(SR-2I)v = S(Rv) - 2v$. Route 2 never uses your matrix-times-matrix work, so it can expose mistakes in that work.

#### The four moves

| Move | Ask yourself | Why it comes here |
| --- | --- | --- |
| 1. **Shapes** | What is each size $m\times n$? What size is the answer? | An impossible expression is caught before any arithmetic. |
| 2. **Order** | Which brackets do I compute first? Which motion acts first? | Brackets may move; factors keep their left-to-right order. |
| 3. **Compute** | Products, then scaling, then adding (unless brackets say otherwise). | This is the usual order of operations. |
| 4. **Test** | Does a test vector give the same output by both routes? | This compares the answer with what it is supposed to do. |

Moves 1 and 2 together are **planning shapes and order**. Move 4 is **checking a product with test vectors**.

```mermaid
flowchart TD
    E["Expression SR - 2I and a test vector v"] --> P["Plan shapes and order"]
    P --> A["Route 1: build M = SR - 2I"]
    A --> B["Compute Mv"]
    P --> C["Route 2: compute Rv, then apply S"]
    C --> D["Subtract 2v"]
    B --> Q{"Same output?"}
    D --> Q
    Q -- "no" --> F["An error exists: locate it"]
    Q -- "yes" --> G["Passes this test"]
```

#### Worked example: find $M = SR - 2I$

**Move 1, shapes.** $S$ is $2\times2$ and $R$ is $2\times2$, so $SR$ is $2\times2$. We subtract $2I$, with $I$ the $2\times2$ identity, because only matrices of the same shape can be subtracted.

**Move 2, order.** $R$ acts first and $S$ second. The product is written $SR$ and stays that way.

**Move 3, compute.** Each entry is a row of $S$ dotted with a column of $R$:

$$
SR=\begin{bmatrix}(1)(0)+(2)(1) & (1)(-1)+(2)(0)\\ (0)(0)+(1)(1) & (0)(-1)+(1)(0)\end{bmatrix}=\begin{bmatrix}2&-1\\1&0\end{bmatrix}
$$

$$
M=\begin{bmatrix}2&-1\\1&0\end{bmatrix}-\begin{bmatrix}2&0\\0&2\end{bmatrix}=\begin{bmatrix}0&-1\\1&-2\end{bmatrix}
$$

Only the diagonal changes, because $2I$ is zero everywhere else.

**Move 4, test** with $v=\begin{bmatrix}3\quad 1\end{bmatrix}$.

- Route 1: $Mv=\begin{bmatrix}-1\quad 1\end{bmatrix}$.
- Route 2: $S(Rv)-2v=\begin{bmatrix}5\quad 3\end{bmatrix}-\begin{bmatrix}6\quad 2\end{bmatrix}=\begin{bmatrix}-1\quad 1\end{bmatrix}$. The routes agree.

#### How much does a test prove?

Suppose you had slipped and written $W=\begin{bmatrix}-1&0\quad 1&-2\end{bmatrix}$ (wrong top row).

| Test vector | Correct $Mv$ | Wrong $Wv$ | Error caught? |
| --- | --- | --- | --- |
| $(0,0)$ | $(0,0)$ | $(0,0)$ | No: every matrix sends zero to zero |
| $(1,1)$ | $(-1,-1)$ | $(-1,-1)$ | **No: a coincidence** |
| $(3,1)$ | $(-1,1)$ | $(-3,1)$ | Yes |

(Vectors are written as pairs here to save space.)

So **one test vector can reveal an error, but it cannot prove the matrix correct.** For proof, test every standard basis vector: $e_1=(1,0)$ and $e_2=(0,1)$ in this case. $Me_1$ is the first column of $M$ and $Me_2$ is the second. If both match Route 2, every column is right, so the whole matrix is right.

Here Route 2 gives $S(Re_1)-2e_1=(0,1)$ and $S(Re_2)-2e_2=(-1,-2)$. These are exactly the columns of $M$. ✓

**Practical default:** use one vector with different nonzero entries as a quick check, and all basis vectors when you need certainty.

### Faded Example

> [!question] Fill the blanks  
> Let $A=\begin{bmatrix}1&2\quad 3&0\end{bmatrix}$, $B=\begin{bmatrix}0&1\quad 2&-1\end{bmatrix}$, $C=\begin{bmatrix}1&1\quad 0&-1\end{bmatrix}$. Find $N=(AB)^{\mathsf T}+3C$.
>
> 1. **Shapes:** every matrix is $2\times2$, so $N$ is $\boxed{\ ?\ }$.
> 2. **Product:** $AB=\begin{bmatrix}4&-1\quad  \boxed{?}&\boxed{?}\end{bmatrix}$
> 3. **Transpose:** $(AB)^{\mathsf T}=\boxed{\ ?\ }$
> 4. **Scale and add:** $N=\boxed{\ ?\ }$
> 5. **Test** with $v=\begin{bmatrix}2\quad 1\end{bmatrix}$. Route 1: $Nv=\boxed{\ ?\ }$
> 6. Route 2, without using $AB$: $(AB)^{\mathsf T}v = \boxed{?}^{\mathsf T}\big(\boxed{?}^{\mathsf T}v\big)$. Then add $3(Cv)$.

> [!check]- Answer & Why
>
> 1. $2\times2$. Transposing a square matrix keeps its size.
> 2. $AB=\begin{bmatrix}4&-1\quad 0&3\end{bmatrix}$. The second row of $A$, $(3,0)$, is dotted with each column of $B$.
> 3. $(AB)^{\mathsf T}=\begin{bmatrix}4&0\quad -1&3\end{bmatrix}$. Rows become columns.
> 4. $N=\begin{bmatrix}4&0\quad -1&3\end{bmatrix}+\begin{bmatrix}3&3\quad 0&-3\end{bmatrix}=\begin{bmatrix}7&3\quad -1&0\end{bmatrix}$. Every entry of $C$ is scaled by 3.
> 5. $Nv=\begin{bmatrix}17\quad -2\end{bmatrix}$.
> 6. $B^{\mathsf T}(A^{\mathsf T}v)$. We have $A^{\mathsf T}v=\begin{bmatrix}5\quad 4\end{bmatrix}$, then $B^{\mathsf T}\begin{bmatrix}5\quad 4\end{bmatrix}=\begin{bmatrix}8\quad 1\end{bmatrix}$. Adding $3(Cv)=\begin{bmatrix}9\quad -3\end{bmatrix}$ gives $\begin{bmatrix}17\quad -2\end{bmatrix}$. ✓
>
> **Why the order flips in step 6:** this is the proven rule $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$. It does not give permission to swap factors in general. It also makes Route 2 independent: it checks both your product and your transpose.

### Boundary Conditions & Failure Modes

#### "Can't I reorder the factors to make it easier?"

No. You may **regroup** (move brackets), but you may not **reorder** (swap factors).

(svg_diagram) **Same vector, same two motions, different order, different landing point**

<svg viewBox="0 0 380 230" width="100%" style="max-width:480px" role="img" aria-label="Turn then shear sends (3,1) to (5,3). Shear then turn sends (3,1) to (-1,5).">  
 <title>(svg_diagram) Order of motions changes the result</title>  
 <g stroke="currentColor" stroke-width="1" opacity="0.35">  
 <line x1="40" y1="200" x2="340" y2="200" />  
 <line x1="120" y1="215" x2="120" y2="25" />  
 </g>  
 <g fill="none" stroke-width="2">  
 <line x1="120" y1="200" x2="210" y2="170" stroke="currentColor" />  
 <path d="M210 170 L90 110 L270 110" stroke="`#2f7fd6`" />  
 <path d="M210 170 L270 170 L90 50" stroke="`#d2691e`" stroke-dasharray="6 4" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="210" cy="170" r="4" />  
 <circle cx="90" cy="110" r="3" />  
 <circle cx="270" cy="170" r="3" />  
 </g>  
 <circle cx="270" cy="110" r="6" fill="`#2f7fd6`" />  
 <rect x="84" y="44" width="12" height="12" fill="`#d2691e`" />  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="196" y="190">v (3,1)</text>  
 <text x="30" y="114">Rv (−1,3)</text>  
 <text x="278" y="174">Sv (5,1)</text>  
 <text x="278" y="106">SRv (5,3)</text>  
 <text x="100" y="42">RSv (−1,5)</text>  
 <text x="120" y="224">solid: turn, then shear · dashed: shear, then turn</text>  
 </g>  
</svg>

Some special pairs do give the same result in either order (anything paired with $I$, for instance). That has to be shown for the particular pair; it is never assumed.

**Regrouping is the legal shortcut.** If $A$ is $2\times3$, $B$ is $3\times2$ and $v$ is $2\times1$:

| Bracketing | Multiplications needed | Same answer? |
| --- | --- | --- |
| $(AB)v$ | $12+4=16$ | Yes |
| $A(Bv)$ | $6+6=12$ | Yes, and less work |
| $BAv$ (reordered) | Not allowed: $A$ would receive a vector of size 2 but needs size 3 | No |

#### Other places the procedure breaks

| Trap | What goes wrong | Repair |
| --- | --- | --- |
| Inner sizes differ | The product does not exist. | Stop at Move 1 and re-read the problem. |
| Writing $SR-2$ | A number cannot be subtracted from a matrix. | Write $SR-2I$ if that is what is meant. |
| Cancelling a factor | $AB=AC$ does not guarantee $B=C$. | Compute both sides. |
| $(A+B)^2=A^2+2AB+B^2$ | $AB$ and $BA$ may differ. | Write $A^2+AB+BA+B^2$. |
| Route 2 reuses your product | The same mistake appears on both sides. | Start Route 2 from the original factors. |
| One test passes | An error may be hidden. | Test all basis vectors for certainty. |

### Exit Check (Unassisted Problem & Transfer)

Work on blank paper and write all four moves before opening an answer.

> [!question] Unassisted problem  
> Let $A=\begin{bmatrix}1&-1&0\quad 2&0&1\end{bmatrix}$, $B=\begin{bmatrix}1&0\quad 2&1\quad 0&3\end{bmatrix}$, $C=\begin{bmatrix}0&1\quad 1&0\end{bmatrix}$.
>
> Compute $Q=CAB-2I$. State all shapes first, and check your answer with $v=\begin{bmatrix}1\quad 2\end{bmatrix}$.

> [!check]- Answer & Why  
> **Shapes:** $(2\times2)(2\times3)(3\times2)$ gives $2\times2$, so $I$ is $2\times2$.
>
> **Order:** $B$ acts first, then $A$, then $C$.
>
> **Compute:** $AB=\begin{bmatrix}-1&-1\quad 2&3\end{bmatrix}$. Then $C(AB)=\begin{bmatrix}2&3\quad -1&-1\end{bmatrix}$, since this $C$ swaps the two rows. So $Q=\begin{bmatrix}0&3\quad -1&-3\end{bmatrix}$.
>
> **Test, Route 1:** $Qv=\begin{bmatrix}6\quad -7\end{bmatrix}$.
>
> **Test, Route 2:** $Bv=(1,4,6)$, then $A(Bv)=(-3,8)$, then $C$ gives $(8,-3)$. Subtracting $2v=(2,4)$ gives $(6,-7)$. ✓
>
> **If you got** $\begin{bmatrix}-3&-1\quad 3&0\end{bmatrix}$, you computed $ABC-2I$. Its output on $v$ is $(-5,3)$, so the test catches it. The shapes could not warn you, because $ABC$ is also $2\times2$.

> [!question] Transfer: a bakery's three-day cost
>
> - $T=\begin{bmatrix}3&1\quad 1&2\end{bmatrix}$: units of ingredient per item. Rows are flour and sugar; columns are bread and cake.
> - $O=\begin{bmatrix}2&0&4\quad 1&5&2\end{bmatrix}$: items ordered. Rows are bread and cake; columns are Monday, Tuesday and Wednesday.
> - $p=\begin{bmatrix}2&3\end{bmatrix}$: price per unit of flour and of sugar.
>
> Find the cost for each day. Then check the three-day total by a second route, using a test vector. Explain why $OT$ is not an option.

> [!check]- Answer & Why  
> **Plan by meaning and shape:** orders become ingredients, and ingredients become cost. That is $pTO$, with shapes $(1\times2)(2\times2)(2\times3)=1\times3$, one cost per day.
>
> **Compute:** $TO=\begin{bmatrix}7&5&14\quad 4&10&8\end{bmatrix}$, so $p(TO)=\begin{bmatrix}26&40&52\end{bmatrix}$.
>
> **Check:** the test vector $s=(1,1,1)$ means "add up all three days". Apply it one factor at a time: $Os=(6,8)$, then $T(6,8)=(26,22)$, then $p$ gives $2(26)+3(22)=118$. Route 1 gives $26+40+52=118$. ✓
>
> **Why not $OT$:** the shapes are $(2\times3)(2\times2)$, and the inner sizes 3 and 2 differ. In meaning, $O$ expects a quantity for each day, but $T$ produces a quantity for each ingredient.
>
> **Limit of this check:** a total would not notice two days' costs written in each other's places. To check each day separately, use $s=(1,0,0)$, $(0,1,0)$ and $(0,0,1)$.

### Retention Anchors

**Decision triggers**

- You see a matrix expression → write the shapes under it before doing any arithmetic.
- You want less work → move the brackets, often by applying matrices to the vector one at a time.
- You have a final matrix → send a test vector through it and, separately, through the original expression.
- You need proof rather than a spot check → test every standard basis vector.

**Invariants (always true when the shapes fit)**

- $(AB)v=A(Bv)$: the rightmost factor acts first.
- $(AB)C=A(BC)$: regrouping is safe.
- $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$: transposing reverses the order.

**Error traps**

- Swapping factors for convenience.
- Treating "the shapes still fit" as "the answer is still right".
- Trusting a test with the zero vector, or treating one passing test as proof.

**One sentence to carry forward:** *plan the shapes, keep the order, compute, then make the matrix prove that it does what the expression says.*

## Chapter 4 Synthesis: Combining Motions: Matrix Operations

You started the chapter by asking what happens when one machine feeds into another. You now have a full toolkit: a product is a composition, shapes decide what is allowed, only some algebra rules survive, transposing reverses order, and any answer can be checked by running a test vector through it. This sheet ties those pieces together and then makes you use them in mixed order, because real problems don't arrive sorted by unit.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["A matrix is a machine: fixes the origin, keeps the grid even"] --> B["Machine is fixed by where e1 and e2 land"]
    B --> C["Composition: AB does B first, then A"]
    C --> D["Columns of AB are A applied to columns of B"]
    D --> E["Entry rule: row from the left, column from the right"]
    E --> F["Shape rule: inner numbers match, result is m by p"]
    C --> G["Three steps form one chain: associativity"]
    C --> H["Output of step 1 is input of step 2: order matters, so AB is usually not BA"]
    B --> I["Addition adds columns: multiplication spreads over addition"]
    A --> J["Some machines flatten the grid: P sends different vectors to the same place"]
    J --> K["Cancellation fails and zero products can come from nonzero matrices"]
    E --> L["Transpose mirrors entries: same dot products in mirrored seats"]
    L --> M["Transposing reverses order: (AB) transpose is B transpose times A transpose"]
    L --> N["M transpose times M is always symmetric"]
    G --> O["Regroup brackets to apply matrices to a vector one at a time"]
    F --> P["Plan shapes before arithmetic"]
    H --> Q["Keep the order of factors"]
    O --> R["Verify: send a test vector through the final matrix and the original expression"]
    P --> R
    Q --> R
    K --> R
```

**How to read the map:** the top of the map is the geometry (machines, composition). The middle is the bookkeeping that follows from it (entry rule, shapes, which rules survive). The bottom is the workshop habit (plan shapes, keep order, verify). If a rule ever feels arbitrary, trace it back up the arrows to the motion it came from.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Typical failure mode |
| --- | --- | --- | --- |
| $AB$ vs $BA$ | You mean "do $B$, then $A$" | You mean "do $A$, then $B$" | Assuming they are equal. Swap-safe pairs (turn with turn, uniform scaling with anything) are special coincidences |
| Entry rule vs matching-entries rule | Computing $(AB)_{ij}$: row $i$ of the left, column $j$ of the right, $n$ products added | Never for matrix products | Multiplying entry by entry, or taking the row from the right matrix |
| "Shapes fit" vs "answer is right" | Deciding whether a product is *defined*: $(m\times n)(n\times p)$ | Deciding whether it is *correct*: test vectors, basis vectors | Treating a defined product as a correct one after you swapped factors for convenience |
| Regrouping $(AB)C = A(BC)$ vs reordering $AB \to BA$ | You want less work: move brackets only | Almost never | Regrouping is always safe. Reordering usually changes the answer |
| $(AB)^{\mathsf T}$ vs $A^{\mathsf T}B^{\mathsf T}$ | Transposing a product: $B^{\mathsf T}A^{\mathsf T}$, reversed | Never as a rewrite of $(AB)^{\mathsf T}$ | Forgetting to reverse. The result may be undefined or the wrong shape, and when defined it generally differs |
| $u^{\mathsf T}v$ vs $uv^{\mathsf T}$ | You want a single number (the dot product) | You want an $n\times n$ table | Mixing up which side the transposed vector goes on |
| Real-number cancellation vs matrix cancellation | $AB = AC$ with a matrix that keeps all information | Never assume it | Concluding $B = C$ when $A$ flattens vectors, or $AB = 0 \Rightarrow A=0$ or $B=0$ |
| Symmetric vs merely square | Checking $A^{\mathsf T}=A$, that is, $A_{ij}=A_{ji}$ | Checking only that rows equals columns in count | Calling every square matrix symmetric, or expecting a non-square one to be |
| One passing test vs proof | A quick spot check for catching errors | Testing $\mathbf e_1$ and $\mathbf e_2$ (every basis vector) | Trusting a test with the zero vector, or one lucky vector |

### Interleaved Practice Set

Do these in order without looking back at the unit pages. Each one pulls from more than one unit.

> [!question] **Problem 1: Stretch and turn**  
> Let $A=\begin{pmatrix}2&0\quad 0&1\end{pmatrix}$ stretch horizontally by 2, and let $B=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ turn the plane 90° counterclockwise.
>
> (a) Build $AB$ by tracking where $\mathbf e_1$ and $\mathbf e_2$ land. Then build $BA$ the same way.  
> (b) Check $AB$ with $\mathbf v=(1,1)$ by computing it two ways: $AB\mathbf v$ directly, and $A(B\mathbf v)$.  
> (c) In one sentence, what does your result say about "$AB=BA$"?
>
> > [!check]- Answer & Why  
> > (a) For $AB$, the turn $B$ acts first. $\mathbf e_1=(1,0)$ turns to $(0,1)$, then the stretch leaves it at $(0,1)$. $\mathbf e_2=(0,1)$ turns to $(-1,0)$, then the stretch sends it to $(-2,0)$. So $AB=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}$.  
> > For $BA$, the stretch acts first. $\mathbf e_1$ stretches to $(2,0)$, then turns to $(0,2)$. $\mathbf e_2$ stays $(0,1)$, then turns to $(-1,0)$. So $BA=\begin{pmatrix}0&-1\quad 2&0\end{pmatrix}$.
> >
> > (b) $B\mathbf v=(-1,1)$, then $A(B\mathbf v)=(-2,1)$. Directly, $AB\mathbf v=\begin{pmatrix}0&-2\quad 1&0\end{pmatrix}\begin{pmatrix}1\quad 1\end{pmatrix}=(-2,1)$. They match, which is expected, since $AB$ is *defined* as the single machine that does $B$ then $A$.
> >
> > (c) $AB\neq BA$ here, so one counterexample refutes "always equal." The first step's output is the second step's input, so swapping the order changes what each machine receives.

> [!question] **Problem 2: Plan the shapes first**  
> $A$ is $2\times3$, $B$ is $3\times4$, and $\mathbf v$ is $4\times1$.
>
> (a) Is $AB\mathbf v$ defined? What shape is it?  
> (b) Count the multiplications for $(AB)\mathbf v$ versus $A(B\mathbf v)$. Which grouping is cheaper, and is it allowed?  
> (c) Is $A^{\mathsf T}B^{\mathsf T}$ defined?  
> (d) What shape is $(AB\mathbf v)^{\mathsf T}$, and what product of transposes equals it?
>
> > [!check]- Answer & Why  
> > (a) $(2\times3)(3\times4)$ gives $2\times4$, and $(2\times4)(4\times1)$ gives $2\times1$. Defined, with shape $2\times1$.
> >
> > (b) $(AB)\mathbf v$: forming $AB$ takes $2\cdot3\cdot4=24$ products, then applying it takes $2\cdot4=8$, total **32**. $A(B\mathbf v)$: $B\mathbf v$ is $3\times1$ and takes $3\cdot4=12$ products, then $A$ times that takes $2\cdot3=6$, total **18**. The second is cheaper, and it is allowed because regrouping is safe (associativity). Nothing was reordered.
> >
> > (c) $A^{\mathsf T}$ is $3\times2$ and $B^{\mathsf T}$ is $4\times3$. The inner numbers are $2$ and $4$, which do not match, so it is **undefined**. Same-looking shapes aren't enough, and only the inner numbers decide.
> >
> > (d) $(AB\mathbf v)^{\mathsf T}$ is $1\times2$. It equals $\mathbf v^{\mathsf T}B^{\mathsf T}A^{\mathsf T}$, with shapes $(1\times4)(4\times3)(3\times2)=1\times2$. The order is reversed, as the transpose rule requires.

> [!question] **Problem 3: A tempting cancellation**  
> Let $P=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ (it flattens everything onto the horizontal axis), $B=\begin{pmatrix}1&2\quad 3&4\end{pmatrix}$, and $C=\begin{pmatrix}1&2\quad 5&6\end{pmatrix}$.
>
> (a) Compute $PB$ and $PC$. A classmate says, "$PB=PC$ and $P\neq 0$, so $B=C$." Is that right?  
> (b) Let $Q=\begin{pmatrix}0&0\quad 0&1\end{pmatrix}$. Compute $PQ$. What does it say about "$AB=0$ means $A=0$ or $B=0$"?  
> (c) Explain in motion language why $P$ causes this trouble.
>
> > [!check]- Answer & Why  
> > (a) $PB=\begin{pmatrix}1&2\quad 0&0\end{pmatrix}$ and $PC=\begin{pmatrix}1&2\quad 0&0\end{pmatrix}$. They are equal, but $B\neq C$ because their bottom rows differ. The classmate is wrong: cancellation fails.
> >
> > (b) $PQ=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}\begin{pmatrix}0&0\quad 0&1\end{pmatrix}=\begin{pmatrix}0&0\quad 0&0\end{pmatrix}$, yet neither $P$ nor $Q$ is the zero matrix. So that claim is false. What *is* true is the reverse direction: if $A=0$ or $B=0$, then $AB=0$.
> >
> > (c) $P$ sends different vectors to the same place, namely any two vectors that differ only in height. Its output cannot reveal what differed, so you cannot undo it by "dividing." Here $B$ and $C$ differ only in the bottom row, which controls the vertical part of the landing places, and $P$ throws that part away.

> [!question] **Problem 4: Reversing under the transpose**  
> Let $A=\begin{pmatrix}1&2\quad 0&1\end{pmatrix}$ and $B=\begin{pmatrix}1&0\quad 3&1\end{pmatrix}$.
>
> (a) Compute $AB$ and then $(AB)^{\mathsf T}$.  
> (b) Compute $B^{\mathsf T}A^{\mathsf T}$ and $A^{\mathsf T}B^{\mathsf T}$. Which one matches (a)?  
> (c) Is $AB$ symmetric?  
> (d) Without computing any entries: for any $3\times2$ matrix $M$, what shape does $M^{\mathsf T}M$ have, and what special property does it always have?
>
> > [!check]- Answer & Why  
> > (a) $AB=\begin{pmatrix}1\cdot1+2\cdot3&1\cdot0+2\cdot1\quad 0\cdot1+1\cdot3&0\cdot0+1\cdot1\end{pmatrix}=\begin{pmatrix}7&2\quad 3&1\end{pmatrix}$, so $(AB)^{\mathsf T}=\begin{pmatrix}7&3\quad 2&1\end{pmatrix}$.
> >
> > (b) $B^{\mathsf T}=\begin{pmatrix}1&3\quad 0&1\end{pmatrix}$ and $A^{\mathsf T}=\begin{pmatrix}1&0\quad 2&1\end{pmatrix}$. Then $B^{\mathsf T}A^{\mathsf T}=\begin{pmatrix}7&3\quad 2&1\end{pmatrix}$, which **matches** (a). And $A^{\mathsf T}B^{\mathsf T}=\begin{pmatrix}1&3\quad 2&7\end{pmatrix}$, which does not. The transpose reverses the order.
> >
> > (c) No. The $(1,2)$ entry is $2$ and the $(2,1)$ entry is $3$, so $A_{ij}\neq A_{ji}$.
> >
> > (d) $(2\times3)(3\times2)$ gives $2\times2$. It is always symmetric because $(M^{\mathsf T}M)^{\mathsf T}=M^{\mathsf T}(M^{\mathsf T})^{\mathsf T}=M^{\mathsf T}M$. Its entries are dot products of the columns of $M$, and each dot product appears in two mirrored seats.

### Novel Transfer Challenge

> [!question] **The sprite pipeline**  
> A small game applies three steps, in this order, to every point of a sprite (a character drawing):
>
> 1. $F=\begin{pmatrix}-1&0\quad 0&1\end{pmatrix}$ flips the sprite left-to-right.
> 2. $S=\begin{pmatrix}1&0\quad 0&3\end{pmatrix}$ stretches it vertically by 3.
> 3. $H=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ slants it (each point's $x$ gets its height $y$ added).
>
> The programmer must process 10,000 points and wants a single matrix.
>
> (a) Write the single matrix $M$ in the right factor order, and compute it.  
> (b) Check $M$ using the point $(2,1)$ by running it step by step through $F$, $S$, $H$, and separately through $M$.  
> (c) A teammate suggests two "speed-ups": swap $F$ and $S$, or swap $S$ and $H$. Which swap, if either, is safe? Use $\mathbf e_2$ or a matrix computation as evidence.  
> (d) The drawing library stores points as *rows*, $\mathbf v^{\mathsf T}$, and multiplies on the right. What single matrix $N$ should you give it so that $\mathbf v^{\mathsf T}N$ equals $(M\mathbf v)^{\mathsf T}$?
>
> > [!check]- Answer & Why  
> > (a) The first step acts first, so it sits rightmost: $M=HSF$. Compute $SF=\begin{pmatrix}1&0\quad 0&3\end{pmatrix}\begin{pmatrix}-1&0\quad 0&1\end{pmatrix}=\begin{pmatrix}-1&0\quad 0&3\end{pmatrix}$. Then $M=H(SF)=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}\begin{pmatrix}-1&0\quad 0&3\end{pmatrix}=\begin{pmatrix}-1&3\quad 0&3\end{pmatrix}$. Regrouping as $H(SF)$ is safe by associativity, and $M$ replaces three passes per point with one.
> >
> > (b) Step by step: $F(2,1)=(-2,1)$, then $S$ gives $(-2,3)$, then $H$ gives $(-2+3,\,3)=(1,3)$. With $M$: $\begin{pmatrix}-1&3\quad 0&3\end{pmatrix}\begin{pmatrix}2\quad 1\end{pmatrix}=(-2+3,\,3)=(1,3)$. They match. One passing test is a good sign but not proof, so for a proof you would check $\mathbf e_1$ and $\mathbf e_2$ too.
> >
> > (c) **Swapping $F$ and $S$ is safe.** $FS=\begin{pmatrix}-1&0\quad 0&3\end{pmatrix}=SF$, because both matrices are diagonal (one only changes $x$, the other only changes $y$). This is one of the special swap-safe cases, not a general rule.  
> > **Swapping $S$ and $H$ is not safe.** Applying $H$ before $S$ gives $SHF=\begin{pmatrix}1&1\quad 0&3\end{pmatrix}\begin{pmatrix}-1&0\quad 0&1\end{pmatrix}=\begin{pmatrix}-1&1\quad 0&3\end{pmatrix}\neq M$. With $\mathbf e_2$: the true pipeline gives $F\mathbf e_2=(0,1)\to(0,3)\to(3,3)$, while the swapped one gives $(0,1)\to(1,1)\to(1,3)$. Different landing places mean a different machine, because the stretch changes what the slant receives.
> >
> > (d) $(M\mathbf v)^{\mathsf T}=\mathbf v^{\mathsf T}M^{\mathsf T}$, so $N=M^{\mathsf T}=(HSF)^{\mathsf T}=F^{\mathsf T}S^{\mathsf T}H^{\mathsf T}=\begin{pmatrix}-1&0\quad 3&3\end{pmatrix}$. Note that the transposes appear in the *reverse* order from $HSF$, so in row convention the first step is again leftmost, next to the point. Check with $\mathbf v^{\mathsf T}=(2,1)$: $\begin{pmatrix}2&1\end{pmatrix}\begin{pmatrix}-1&0\quad 3&3\end{pmatrix}=(-2+3,\,0+3)=(1,3)$, the same landing place as before. Shapes: $(1\times2)(2\times2)=1\times2$.


# Undoing and Collapsing: Determinants, Inverses, and Systems

## Determinant as Area Scaling

## Determinant as Area Scaling

### Advance Organizer

You already know that a $2\times2$ matrix moves every point of the plane, and that its **columns** say where the two basis arrows $(1,0)$ and $(0,1)$ land. You have seen stretches, shears, rotations, reflections and projections.

This unit asks one question about any of those motions: **what happens to area?** A single number answers it, called the **determinant** and written $\det M$.

| You already have | This unit adds |
| --- | --- |
| Columns are the landing places of the basis arrows | How much area those two arrows enclose |
| A gallery of motions | A number that sorts them: grows, shrinks, flips or flattens |
| Linear dependence (arrows on one line) | A quick numerical test for it with two arrows |

**Refreshers**

- **Matrix operations:** $M\mathbf{x}$ is a combination of the columns of $M$, weighted by the entries of $\mathbf{x}$.
- **Area:** a rectangle has area width × height, and a triangle has area ½ × base × height.

**Two terms before we start**

- A **parallelogram** is a four-sided shape whose opposite sides are parallel (a "slanted rectangle").
- **Counterclockwise** is the turning direction opposite to a clock's hands. Throughout, $x$ points right and $y$ points up.

> [!question] Entry Prediction  
> A $1\times1$ square sits on the grid. The matrix $M=\begin{bmatrix}3&1\quad 1&2\end{bmatrix}$ moves the plane. What is the area of the shape the square becomes: **3, 5, 6 or 7**? Commit to one and note your reason.

> [!check]- Answer & Why  
> **5.** A common guess is $6 = 3\times2$, using only the diagonal entries. That would be right for a pure stretch, where the new shape is a rectangle. Here the other two entries tilt both sides, so the shape is a parallelogram and all four entries matter.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete

Picture a square sticker, 1 cm by 1 cm, on a stretchy sheet. The sheet is deformed by $M$:

- the bottom edge, arrow $(1,0)$, becomes $\mathbf{u}=(3,1)$
- the left edge, arrow $(0,1)$, becomes $\mathbf{v}=(1,2)$

The square becomes the parallelogram with sides $\mathbf{u}$ and $\mathbf{v}$. To find its area, draw the smallest upright box around it and **subtract the leftover pieces**, since those are only rectangles and right triangles.

#### Step 2: Representational

**Figure 1 (svg_diagram): the parallelogram inside its box. Numbers in the outer pieces are their areas.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 250" width="400" role="img">  
<title>Parallelogram inside a 4 by 3 box with six leftover pieces (svg_diagram)</title>  
<rect x="0" y="0" width="320" height="250" fill="`#ffffff`" />  
<rect x="40" y="40" width="240" height="180" fill="`#e5e7eb`" stroke="`#374151`" stroke-width="1.5" />  
<polygon points="40,220 220,160 280,40 100,100" fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="2.5" />  
<path d="M220,220 L220,160 L280,160 M100,40 L100,100 L40,100" fill="none" stroke="`#374151`" stroke-width="1" stroke-dasharray="4 3" />  
<g font-family="sans-serif" font-size="13" fill="`#111827`" text-anchor="middle">  
<text x="165" y="206">1.5</text>  
<text x="250" y="195">1</text>  
<text x="262" y="122">1</text>  
<text x="160" y="64">1.5</text>  
<text x="70" y="75">1</text>  
<text x="58" y="145">1</text>  
<text x="160" y="134" font-weight="bold">area = ?</text>  
<text x="212" y="148" text-anchor="end">u = (3,1)</text>  
<text x="108" y="97" text-anchor="start">v = (1,2)</text>  
<text x="278" y="30">(4,3)</text>  
<text x="30" y="236">(0,0)</text>  
</g>  
</svg>

| Piece | How many | Area each | Total |
| --- | --- | --- | --- |
| Whole box, $4\times3$ | 1 | 12 | 12 |
| Triangles with legs 3 and 1 | 2 | 1.5 | 3 |
| Triangles with legs 1 and 2 | 2 | 1 | 2 |
| Corner rectangles $1\times1$ | 2 | 1 | 2 |

Parallelogram area $= 12-3-2-2 = \mathbf{5}$.

#### Step 3: Abstract

Replace the numbers with letters:

$$
M=\begin{bmatrix}a&b\\c&d\end{bmatrix},\qquad \mathbf{u}=(a,c),\quad \mathbf{v}=(b,d)
$$

Take $a,b,c,d$ positive, with $\mathbf{v}$ counterclockwise from $\mathbf{u}$, as in Figure 1.

| Action | Result | Why |
| --- | --- | --- |
| Area of the box | $(a+b)(c+d)$ | Width is $a+b$, height is $c+d$ |
| Remove two triangles with legs $a,c$ | $-\,ac$ | $2\times\tfrac12 ac$ |
| Remove two triangles with legs $b,d$ | $-\,bd$ | $2\times\tfrac12 bd$ |
| Remove two corner rectangles | $-\,2bc$ | Each is $b$ by $c$ |

$$
(a+b)(c+d)-ac-bd-2bc \;=\; (ac+ad+bc+bd)-ac-bd-2bc \;=\; ad-bc
$$

> **The determinant of a $2\times2$ matrix**
>
> $$
> \det\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc
> $$

Read it as "main diagonal product minus the other diagonal product."

### First-Principles Mechanism & Misconceptions

#### Why the formula works for any signs

The box picture used positive entries. This argument covers every case.

1. Use $\mathbf{u}$ as the base. A parallelogram splits into two equal triangles, so its area is base × height.
2. Rotate $\mathbf{u}$ by $90^\circ$ counterclockwise to get $\mathbf{n}=(-c,a)$. It is perpendicular to $\mathbf{u}$ and has the same length.
3. The height is the length of the shadow of $\mathbf{v}$ on $\mathbf{n}$. The **signed** shadow is $\dfrac{\mathbf{v}\cdot\mathbf{n}}{\lVert\mathbf{u}\rVert}$.
4. Compute the dot product:

$$
\mathbf{v}\cdot\mathbf{n}=b(-c)+d(a)=ad-bc
$$

So $ad-bc$ is **base × signed height** (when $\mathbf{u}$ is the zero arrow, both area and $ad-bc$ are 0).

- Its **size** $\lvert ad-bc\rvert$ is the area.
- It is **positive** when $\mathbf{v}$ is on the counterclockwise side of $\mathbf{u}$.
- It is **negative** when $\mathbf{v}$ is on the clockwise side.
- It is **zero** when $\mathbf{v}$ has no height above the line of $\mathbf{u}$.

#### Orientation flip

**Orientation** means which way you turn to get from the first arrow to the second, taking the turn smaller than $180^\circ$. For the original basis arrows, that turn is counterclockwise. If the matrix makes it clockwise, the plane has been **flipped over**, like a sheet of paper turned onto its back.

**Figure 2 (svg_diagram): swapping the two columns keeps the area and reverses the turn.** Solid arrow = first column, dashed arrow = second column.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" width="600" role="img">  
<title>Unit square, an unflipped image and a flipped image (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="220" fill="`#ffffff`" />  
<polygon points="30,170 65,170 65,135 30,135" fill="`#e5e7eb`" />  
<polygon points="230,170 335,135 370,65 265,100" fill="`#bfdbfe`" />  
<polygon points="430,170 465,100 570,65 535,135" fill="`#fed7aa`" />  
<g stroke="`#1d4ed8`" stroke-width="2.5" marker-end="url(#det-head1)">  
<line x1="30" y1="170" x2="65" y2="170" />  
<line x1="230" y1="170" x2="335" y2="135" />  
<line x1="430" y1="170" x2="465" y2="100" />  
</g>  
<g stroke="`#c2410c`" stroke-width="2.5" stroke-dasharray="6 3" marker-end="url(#det-head2)">  
<line x1="30" y1="170" x2="30" y2="135" />  
<line x1="230" y1="170" x2="265" y2="100" />  
<line x1="430" y1="170" x2="535" y2="135" />  
</g>  
<g font-family="sans-serif" font-size="12" fill="`#111827`">  
<text x="68" y="174">1st</text>  
<text x="20" y="128">2nd</text>  
<text x="339" y="139">1st (3,1)</text>  
<text x="222" y="94">2nd (1,2)</text>  
<text x="422" y="94">1st (1,2)</text>  
<text x="528" y="153">2nd (3,1)</text>  
<text x="20" y="195">Start: area 1</text>  
<text x="20" y="211">counterclockwise</text>  
<text x="220" y="195">det = +5</text>  
<text x="220" y="211">counterclockwise: no flip</text>  
<text x="420" y="195">det = −5</text>  
<text x="420" y="211">clockwise: flipped</text>  
</g>  
</svg>

#### Why one square tells you about every shape

A matrix keeps grid lines straight, parallel and evenly spaced. A tiny square of side $h$ becomes a parallelogram with both sides scaled by $h$, so its area is $h^2\lvert\det M\rvert$. Its old area was $h^2$.

Every tiny square is therefore multiplied by the **same factor**. Fill any region with tiny squares, and its total area is multiplied by that factor too. (Smaller squares fit curved edges better. Making that limit fully rigorous belongs to calculus.)

> **Area scale factor:** new area $= \lvert\det M\rvert \times$ old area.

#### Zero determinant as collapse

If $ad-bc=0$, the two columns lie on one line: they are linearly dependent. Every output is a combination of those columns, so the **whole plane is squeezed onto a line**, or onto a point if both columns are zero. All areas become 0.

#### Predict the sign, then compute

```mermaid
flowchart TD
    A["Sketch column 1, then column 2"] --> B{"Do they lie on one line,<br/>or is either one zero?"}
    B -- "Yes" --> Z["Predict det = 0<br/>plane collapses"]
    B -- "No" --> C{"Short turn from<br/>column 1 to column 2?"}
    C -- "Counterclockwise" --> P["Predict det > 0<br/>no flip"]
    C -- "Clockwise" --> N["Predict det < 0<br/>flip"]
    Z --> D["Compute ad − bc and compare"]
    P --> D
    N --> D
```

#### Worked Example A: positive

$M=\begin{bmatrix}2&-1\quad 1&3\end{bmatrix}$. A region of area 4 is moved by $M$. Find its new area.

| Step | Work | Reason |
| --- | --- | --- |
| 1. Read columns | $(2,1)$ and $(-1,3)$ | These are the images of the basis arrows |
| 2. Predict sign | Positive | From $(2,1)$, turn counterclockwise to reach $(-1,3)$ |
| 3. Compute | $(2)(3)-(-1)(1)=7$ | $ad-bc$, keeping the signs |
| 4. Apply | $7\times4=28$ | Every region scales by $\lvert\det M\rvert$ |

#### Worked Example B: negative

$N=\begin{bmatrix}1&4\quad 2&3\end{bmatrix}$. Find the area of the image of the unit square.

| Step | Work | Reason |
| --- | --- | --- |
| 1. Read columns | $(1,2)$ and $(4,3)$ | First column is the steeper arrow |
| 2. Predict sign | Negative | Going from steep to shallow is a clockwise turn |
| 3. Compute | $(1)(3)-(4)(2)=-5$ | Agrees with the prediction |
| 4. Apply | Area $=\lvert-5\rvert=5$, flipped | Size gives area, sign gives flip |

> [!question] Faded Example 1  
> $P=\begin{bmatrix}2&3\quad 3&1\end{bmatrix}$ moves a region of area 2.
>
> 1. Columns: $(2,3)$ and $(3,1)$
> 2. Predicted sign: ______
> 3. $\det P = (2)(\_\_) - (3)(\_\_) = \_\_$
> 4. New area: ______

> [!check]- Answer & Why  
> 2. **Negative**, because turning from $(2,3)$ to the shallower $(3,1)$ is clockwise.  
> 3. $(2)(1)-(3)(3)=-7$.  
> 4. $\lvert-7\rvert\times2=14$. The minus sign reports a flip and does not make the area negative.

> [!question] Faded Example 2  
> For $Q=\begin{bmatrix}4&-6\quad -2&3\end{bmatrix}$, predict the sign, compute, and describe what happens to the plane. No steps are given.

> [!check]- Answer & Why  
> The columns are $(4,-2)$ and $(-6,3)$. The second is $-\tfrac32$ times the first, so they lie on one line: predict 0. Check: $(4)(3)-(-6)(-2)=12-12=0$. The whole plane collapses onto the line through $(4,-2)$ and the origin.

#### Misconception 1: "Area is positive, so a determinant cannot be negative"

> [!question] Predict  
> What is $\det\begin{bmatrix}1&0\quad 0&-1\end{bmatrix}$, the reflection across the $x$-axis?

> [!check]- Answer & Why  
> **Refute:** $(1)(-1)-(0)(0)=-1$.
>
> **Repair:** the determinant is a **signed** scale factor and carries two facts. $\lvert-1\rvert=1$ says areas are unchanged. The minus sign says the plane was flipped. Area is $\lvert\det M\rvert$, which is never negative.

#### Misconception 2: "$\det(A+B)=\det A+\det B$"

> [!question] Predict  
> Let $A=\begin{bmatrix}1&0\quad 0&0\end{bmatrix}$ and $B=\begin{bmatrix}0&0\quad 0&1\end{bmatrix}$. Predict $\det(A+B)$ before adding.

> [!check]- Answer & Why  
> **Refute:** $\det A=0$ and $\det B=0$, but $A+B$ is the identity matrix, with $\det=1$.
>
> **Repair:** each matrix alone flattens the plane, yet adding them gives columns that point in two different directions and enclose area. The formula **multiplies** entries, and multiplying sums creates cross terms. For example, $(a+e)(d+h)$ contains $ah$ and $ed$, which belong to neither separate determinant. Add the matrices first, then take the determinant.

### Contrasting Cases

| Motion | Matrix | $\det$ | Area | Flip? | What to notice |
| --- | --- | --- | --- | --- | --- |
| Stretch | $\begin{bmatrix}2&0\quad 0&3\end{bmatrix}$ | $6$ | ×6 | No | Two stretch factors multiply |
| Shear | $\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ | $1$ | Same | No | Shape slants, base and height stay |
| Rotation by $90^\circ$ | $\begin{bmatrix}0&-1\quad 1&0\end{bmatrix}$ | $1$ | Same | No | Same number as the shear, very different motion |
| Reflection | $\begin{bmatrix}0&1\quad 1&0\end{bmatrix}$ | $-1$ | Same | Yes | Swaps the two basis arrows |
| Projection onto $x$-axis | $\begin{bmatrix}1&0\quad 0&0\end{bmatrix}$ | $0$ | 0 | Collapse | No area left to orient |
| **Non-example of a flip** | $\begin{bmatrix}-1&0\quad 0&-1\end{bmatrix}$ | $+1$ | Same | **No** | Negative entries, but it is a $180^\circ$ rotation |

**Boundaries to keep in mind**

- The determinant describes **area and flip only**. It does not tell you the shape, lengths or angles.
- $\det M=1$ does not mean that nothing moved.
- The formula $ad-bc$ is for $2\times2$ matrices. A $2\times3$ matrix has no determinant.

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> For $\mathbf{u}=(4,1)$ and $\mathbf{v}=(2,3)$, draw the box, subtract the leftover pieces, and compare your result with $ad-bc$. Say why each piece is removed.

> [!check]- Answer & Why  
> The box is $6\times4=24$. Two triangles with legs 4 and 1 total 4. Two triangles with legs 2 and 3 total 6. Two corner rectangles, each $2\times1$, total 4. Area $=24-4-6-4=10$, and $ad-bc=(4)(3)-(2)(1)=10$.
>
> The removed pieces are exactly the parts of the box outside the parallelogram, so what remains is its area.

> [!question] 2. Discrimination  
> Predict each sign from a sketch, **then** compute:  
> $R=\begin{bmatrix}0&2\quad 3&0\end{bmatrix},\quad S=\begin{bmatrix}-2&0\quad 0&-3\end{bmatrix},\quad T=\begin{bmatrix}2&4\quad 3&6\end{bmatrix}$

> [!check]- Answer & Why
>
> - $R$: from up $(0,3)$ to right $(2,0)$ is clockwise, so negative. $\det R=0-6=-6$.
> - $S$: from left $(-2,0)$ to down $(0,-3)$ is counterclockwise, so positive. $\det S=6-0=6$. Negative entries alone do not decide the sign.
> - $T$: $(4,6)=2\cdot(2,3)$, so the columns share a line. $\det T=12-12=0$.

> [!question] 3. Refute a claim  
> A classmate says $\det(A+B)=4$ for $A=\begin{bmatrix}2&0\quad 0&1\end{bmatrix}$ and $B=\begin{bmatrix}1&0\quad 0&2\end{bmatrix}$ because $2+2=4$. What is correct, and why?

> [!check]- Answer & Why  
> $A+B=\begin{bmatrix}3&0\quad 0&3\end{bmatrix}$, so $\det(A+B)=9$. The sum stretches **both** directions by 3, and area is the product of the two stretches. Adding the separate determinants misses the cross terms.

> [!question] 4. Novel transfer  
> A triangle has corners $(1,1)$, $(5,2)$ and $(2,4)$.
>
> - (a) Find its area using a determinant.
> - (b) The matrix $\begin{bmatrix}1&2\quad 3&1\end{bmatrix}$ moves it. Find the new area without computing the new corners, and say whether it flips.

> [!check]- Answer & Why  
> (a) Subtract $(1,1)$ to get the edge arrows $(4,1)$ and $(1,3)$. Their determinant is $12-1=11$. A triangle is half the parallelogram, so its area is $5.5$.
>
> (b) The matrix has $\det=1-6=-5$. The new area is $\lvert-5\rvert\times5.5=27.5$, and the triangle flips. This works because every region scales by the same factor.

> [!question] 5. Work backward  
> For which $k$ does $\begin{bmatrix}k&6\quad 2&3\end{bmatrix}$ collapse the plane? Check your answer with the columns.

> [!check]- Answer & Why  
> Collapse means $\det=0$, so $3k-12=0$ and $k=4$. The columns are then $(4,2)$ and $(6,3)=\tfrac32(4,2)$, which lie on one line.

> [!question] 6. Spiral link  
> The rotation matrix is $\begin{bmatrix}\cos\theta&-\sin\theta\quad \sin\theta&\cos\theta\end{bmatrix}$. Predict its determinant from the motion, then prove it.

> [!check]- Answer & Why  
> Turning a shape changes neither its area nor its orientation, so predict $+1$. Proof: $\cos^2\theta-(-\sin\theta)(\sin\theta)=\cos^2\theta+\sin^2\theta=1$. The last step is the Pythagorean theorem on the unit circle.

### Retention Anchors

**Primitives**

- $\det\begin{bmatrix}a&b\quad c&d\end{bmatrix}=ad-bc$
- $\lvert\det M\rvert$ is the **area scale factor**
- Negative sign means **orientation flip**
- Zero means **collapse** onto a line or point

**Causal edges**

- Columns are where the basis arrows land → they form the image of the unit square
- Box minus leftovers → $ad-bc$
- Evenly spaced grid → every region scales by the same factor
- Columns on one line → no height → zero determinant

**Refuted**

- ~~A determinant cannot be negative.~~ Area is $\lvert\det M\rvert$; the sign records a flip.
- ~~$\det(A+B)=\det A+\det B$.~~ Two matrices with determinant 0 can add to one with determinant 1.

**One-line habit:** sketch the columns, call the sign, then compute.

## Inverse Matrices

## Inverse Matrices

### Advance Organizer

**Where you are.** In the last unit you learned that a matrix transforms the plane, and that its determinant tells you how much area is scaled (and whether orientation flips). This unit asks the next natural question: **can a transformation be reversed?**

**Three things you already know, in one line each:**

- **Determinant as area scaling:** for $A=\begin{pmatrix}a&b\quad c&d\end{pmatrix}$, $\det A = ad-bc$ is the factor by which areas change, and $0$ means the plane collapsed.
- **Multiplication as composition:** $AB$ means "do $B$ first, then $A$," and the columns of $AB$ are $A$ applied to the columns of $B$.
- **Two equations, two unknowns:** elimination finds the one pair of numbers that satisfies both equations. We will use this to build the inverse.

**The problem this unit solves.** If a matrix $A$ moves a vector $v$ to $Av$, we want a second matrix that takes $Av$ back to $v$. We need to find that matrix and to know when it exists.

**Three new ideas:** *inverse as undo*, the *2×2 inverse formula*, and the *invertibility condition*.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> **(a)** The matrix $D=\begin{pmatrix}2&0\quad 0&3\end{pmatrix}$ stretches $x$-distances by 2 and $y$-distances by 3. Write a matrix you think undoes $D$.
>
> **(b)** The matrix $P=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ sends every point $(x,y)$ to $(x,0)$, flattening the plane onto the $x$-axis. Do you think any matrix can undo $P$? Why or why not?

> [!check]- Answer & Why  
> **(a)** $\begin{pmatrix}\tfrac12&0\quad 0&\tfrac13\end{pmatrix}$. Stretching by 2 is undone by shrinking to $\tfrac12$ of the size, and the same holds for 3 and $\tfrac13$. Check: $\begin{pmatrix}\tfrac12&0\quad 0&\tfrac13\end{pmatrix}\begin{pmatrix}2&0\quad 0&3\end{pmatrix}=I$.
>
> **(b)** No. $P$ sends both $(3,1)$ and $(3,5)$ to $(3,0)$. An undoing matrix would have to send $(3,0)$ back to *both* places at once, and a transformation gives each input exactly one output. Information was destroyed, so nothing can restore it. The rest of the unit makes this precise.

### Concrete-to-Abstract Model

#### Concrete: undoing a shear

The shear $S=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ has columns $(1,0)$ and $(1,1)$, so it sends:

- $(1,0)\mapsto(1,0)$
- $(0,1)\mapsto(1,1)$

An undoing transformation must run these arrows backwards. Call it $S^{-1}$. It must send $(1,0)\mapsto(1,0)$ and $(1,1)\mapsto(0,1)$.

We still need where $S^{-1}$ sends $(0,1)$. Since linearity lets us split vectors, write $(0,1)=(1,1)-(1,0)$. Then

$$
S^{-1}(0,1)=S^{-1}(1,1)-S^{-1}(1,0)=(0,1)-(1,0)=(-1,1).
$$

The columns of $S^{-1}$ are where the basis vectors land, so

$$
S^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}.
$$

**Check by composition:** $S^{-1}S=\begin{pmatrix}1&-1\quad 0&1\end{pmatrix}\begin{pmatrix}1&1\quad 0&1\end{pmatrix}=\begin{pmatrix}1&0\quad 0&1\end{pmatrix}=I$. Doing $S$ and then $S^{-1}$ changes nothing.

#### Representational: the undo loop

```mermaid
flowchart LR
    V["vector v"] -->|"apply A"| W["landing point Av"]
    W -->|"apply A⁻¹"| V2["v again"]
    V2 -.->|"same as doing nothing: I"| V
```

Reading the diagram: the whole round trip $A^{-1}A$ must equal the **identity matrix** $I$, which leaves every vector unchanged. This is the definition.

> **Definition.** A matrix $B$ is an **inverse** of $A$ when $BA=I$ and $AB=I$. We write $B=A^{-1}$ and call $A$ **invertible** (a matrix that can be undone). The $-1$ is a *name*, not an exponent you can compute with ordinary arithmetic: $A^{-1}$ does **not** mean "$1/A$."

#### Abstract: deriving the 2×2 formula from $AB=I$

Let $A=\begin{pmatrix}a&b\quad c&d\end{pmatrix}$ and look for $B=\begin{pmatrix}p&q\quad r&s\end{pmatrix}$ with $AB=I$. The columns of $AB$ are $A$ applied to the columns of $B$, and the columns of $I$ are $(1,0)$ and $(0,1)$. So $AB=I$ splits into **two small systems**, one per column of $B$.

**First column of $B$:** $A\binom{p}{r}=\binom10$

$$
ap+br=1,\qquad cp+dr=0.
$$

*Eliminate $r$:* multiply the first equation by $d$ and the second by $b$, then subtract. This gives $(ad-bc)\,p=d$.  
*Eliminate $p$:* multiply the first by $c$ and the second by $a$, then subtract the first from the second. This gives $(ad-bc)\,r=-c$.

**Second column of $B$:** $A\binom{q}{s}=\binom01$, which gives $aq+bs=0$ and $cq+ds=1$. The same eliminations give $(ad-bc)\,q=-b$ and $(ad-bc)\,s=a$.

Every unknown is multiplied by the same quantity, $\Delta=ad-bc$, which is the determinant. We found

$$
\Delta p=d,\quad \Delta q=-b,\quad \Delta r=-c,\quad \Delta s=a.
$$

**If $\Delta\neq0$**, divide by it:

$$
\boxed{A^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}}
$$

In words: **swap the diagonal entries, negate the off-diagonal entries, divide everything by the determinant.**

**Verify it works** (derivation alone is not proof that it works; test it):

$$
A\cdot\tfrac1\Delta\begin{pmatrix}d&-b\\-c&a\end{pmatrix}=\tfrac1\Delta\begin{pmatrix}ad-bc&-ab+ba\\cd-dc&-cb+da\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}.
$$

Multiplying in the other order, $BA$, gives $I$ the same way, so $B$ undoes $A$ both ways.

#### The invariant: when does an inverse exist?

**If $\Delta=0$**, the equations above read $0=d,\ 0=-b,\ 0=-c,\ 0=a$. That forces $A$ to be the zero matrix, and the zero matrix times anything is the zero matrix, never $I$. So no $B$ can exist.

> **Invertibility condition.** A 2×2 matrix is invertible exactly when $\det A\neq0$.

The picture matches the algebra. A zero determinant means the plane collapsed onto a line (or a point), so many inputs share one output:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 230" role="img" font-family="sans-serif" font-size="13">  
 <title>Collapse cannot be undone (svg_diagram)</title>  
 <text x="40" y="18" fill="currentColor">Input plane</text>  
 <line x1="50" y1="190" x2="220" y2="190" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
 <line x1="50" y1="190" x2="50" y2="30" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
 <circle cx="125" cy="165" r="5" fill="currentColor" />  
 <text x="133" y="169" fill="currentColor">(3, 1)</text>  
 <circle cx="125" cy="65" r="5" fill="currentColor" />  
 <text x="133" y="69" fill="currentColor">(3, 5)</text>  
 <text x="320" y="18" fill="currentColor">Output: everything lands on the x-axis</text>  
 <line x1="320" y1="190" x2="520" y2="190" stroke="currentColor" stroke-width="3" marker-end="url(#arr)" />  
 <circle cx="395" cy="190" r="6" fill="currentColor" />  
 <text x="375" y="215" fill="currentColor">(3, 0)</text>  
 <line x1="132" y1="167" x2="388" y2="188" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,3" marker-end="url(#arr)" />  
 <line x1="132" y1="68" x2="388" y2="185" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,3" marker-end="url(#arr)" />  
 <text x="225" y="120" fill="currentColor">two inputs,</text>  
 <text x="225" y="137" fill="currentColor">one output</text>  
</svg>

An undo rule would have to send $(3,0)$ to two different places, which no transformation can do.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: invert $A=\begin{pmatrix}4&3\quad 2&2\end{pmatrix}$ and use it

| Step | Action | Why |
| --- | --- | --- |
| 1 | $\Delta=4\cdot2-3\cdot2=8-6=2$ | The inverse exists only if $\Delta\ne0$. Here $2\neq0$, so we may proceed. |
| 2 | Swap the diagonal: $4\leftrightarrow2$, giving $\begin{pmatrix}2&\cdot\quad \cdot&4\end{pmatrix}$ | This is the $d$ and $a$ in the formula. |
| 3 | Negate the off-diagonal: $3\to-3$, $2\to-2$, giving $\begin{pmatrix}2&-3\quad -2&4\end{pmatrix}$ | This is the $-b$ and $-c$ in the formula. |
| 4 | Divide by $\Delta=2$: $A^{-1}=\begin{pmatrix}1&-\tfrac32\quad -1&2\end{pmatrix}$ | The $\tfrac1\Delta$ in front of the matrix. |
| 5 | **Check:** row 1 of $A$ with column 1 of $A^{-1}$: $4(1)+3(-1)=1$. Row 1 with column 2: $4(-\tfrac32)+3(2)=0$. Row 2 with column 1: $2(1)+2(-1)=0$. Row 2 with column 2: $2(-\tfrac32)+2(2)=1$. | The result is $I$, as required. |

**Using the undo.** Suppose $A$ sent some unknown vector $v$ to $(7,4)$. Applying the undo gives

$$
v=A^{-1}\binom74=\binom{7-\tfrac32\cdot4}{-7+2\cdot4}=\binom{1}{1}.
$$

Test: $A\binom11=\binom{4+3}{2+2}=\binom74$. ✓ (This is the same answer elimination would give for "which $(x,y)$ satisfies $4x+3y=7$ and $2x+2y=4$?")

#### Faded example: your turn

> [!question] Faded Step  
> Invert $M=\begin{pmatrix}5&2\quad 3&1\end{pmatrix}$.
>
> **Step 1 (done for you):** $\Delta=5\cdot1-2\cdot3=-1$. This is negative, which means orientation flips, but it is *not zero*, so an inverse exists.
>
> **Steps 2–4 (you):** Swap the diagonal, negate the off-diagonal, then divide by $\Delta$. Then check one entry of $MM^{-1}$ of your choice.

> [!check]- Answer & Why  
> Swap the diagonal: $\begin{pmatrix}1&\cdot\quad \cdot&5\end{pmatrix}$. Negate the off-diagonal: $\begin{pmatrix}1&-2\quad -3&5\end{pmatrix}$. Divide by $-1$ (which flips every sign):
>
> $$
> M^{-1}=\begin{pmatrix}-1&2\\3&-5\end{pmatrix}.
> $$
>
> Full check: row 1 of $M$ times column 1: $5(-1)+2(3)=1$; row 1 times column 2: $5(2)+2(-5)=0$; row 2 times column 1: $3(-1)+1(3)=0$; row 2 times column 2: $3(2)+1(-5)=1$. That gives $I$. The key idea is that a negative determinant does *not* block the inverse. Only $\Delta=0$ does.

> [!question] Faded Step: collapse diagnosis  
> Let $N=\begin{pmatrix}2&6\quad 1&3\end{pmatrix}$. Compute $\det N$. Then find two *different* input vectors that $N$ sends to the same output, to show no undo can exist.

> [!check]- Answer & Why  
> $\det N=2\cdot3-6\cdot1=0$, so $N$ is not invertible. The columns $(2,1)$ and $(6,3)$ point along the same line, so every output lies on that line. Concretely, $N\binom30=3\binom21=\binom63$ and $N\binom01=\binom63$. Two different inputs, $(3,0)$ and $(0,1)$, land on the same point $(6,3)$. An undo would have to send $(6,3)$ to both, which is impossible. This is the same collapse as in the picture, and it shows why the formula's division by $\Delta$ must fail when $\Delta=0$.

#### Misconception repair: "just take the reciprocal of each entry"

A tempting idea: the reciprocal of $4$ is $\tfrac14$, so build the inverse by replacing each entry with its reciprocal. Test it on $A=\begin{pmatrix}4&3\quad 2&2\end{pmatrix}$:

$$
R=\begin{pmatrix}\tfrac14&\tfrac13\\\tfrac12&\tfrac12\end{pmatrix},\qquad \text{row 1 of }A\text{ times column 1 of }R:\ 4\cdot\tfrac14+3\cdot\tfrac12=\tfrac52\neq1.
$$

So $AR\neq I$ and the idea fails at the first entry. There is a second, structural reason: the shear $S=\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ has a $0$ entry, and $\tfrac10$ does not exist, yet $S$ has the inverse $\begin{pmatrix}1&-1\quad 0&1\end{pmatrix}$.

**Why the idea feels right.** For the stretch $D=\begin{pmatrix}2&0\quad 0&3\end{pmatrix}$ the inverse really is diagonal with $\tfrac12,\tfrac13$. But that works only because each axis is handled *separately*. In general, every output coordinate mixes both input coordinates, so undoing must untangle the mixing, which is what swapping, negating, and dividing by $\Delta$ accomplish.

### Exit Check (Production & Transfer)

> [!question] Explain  
> In your own words, explain *why* a matrix with $\det=0$ cannot have an inverse. Use both the picture (what happens to the plane) and the algebra (what happens in the formula).

> [!check]- Answer & Why  
> **Picture:** $\det=0$ means the plane is collapsed onto a line or a point, so different inputs land on the same output. An undo would have to return that single output to several different places, but a transformation gives each input exactly one result. The information about where each point started is gone.
>
> **Algebra:** The inverse formula divides by $ad-bc$, and dividing by zero is undefined. Our derivation made this unavoidable: solving $AB=I$ gave $(ad-bc)p=d$, $(ad-bc)q=-b$, and so on. If $ad-bc=0$, these force $a=b=c=d=0$, and then $AB=0\ne I$.
>
> Both explanations say the same thing: zero determinant means irreversible loss.

> [!question] Apply (new situation)  
> **(a)** The rotation by $90^\circ$ counterclockwise is $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$. Use the formula to find $R^{-1}$, and say what transformation it is.
>
> **(b)** For which value of $k$ is $T=\begin{pmatrix}k&2\quad 3&6\end{pmatrix}$ *not* invertible? Describe what $T$ does to the plane at that value.

> [!check]- Answer & Why  
> **(a)** $\det R=0\cdot0-(-1)(1)=1\neq0$. Swap the diagonal (both entries are $0$, so nothing changes) and negate the off-diagonal: $\begin{pmatrix}0&1\quad -1&0\end{pmatrix}$. Dividing by $1$ changes nothing, so $R^{-1}=\begin{pmatrix}0&1\quad -1&0\end{pmatrix}$. This sends $(1,0)\mapsto(0,-1)$ and $(0,1)\mapsto(1,0)$, which is the rotation by $90^\circ$ *clockwise*. That is exactly what undoing a counterclockwise quarter turn should be, so the algebra agrees with the geometry.
>
> **(b)** $\det T=6k-6$. This is zero when $k=1$. Then $T=\begin{pmatrix}1&2\quad 3&6\end{pmatrix}$ has columns $(1,3)$ and $(2,6)$, and the second is twice the first. Every output lies on the line through $(1,3)$, so the plane collapses onto that line and cannot be restored.

### Retention Anchors

**Core primitives**

- **Inverse:** $A^{-1}$ is the matrix with $A^{-1}A=AA^{-1}=I$. It is the undo transformation.
- **2×2 formula:** $\begin{pmatrix}a&b\quad c&d\end{pmatrix}^{-1}=\dfrac{1}{ad-bc}\begin{pmatrix}d&-b\quad -c&a\end{pmatrix}$. In words: swap the diagonal, negate the off-diagonal, divide by the determinant.
- **Invertibility condition:** the inverse exists exactly when $ad-bc\neq0$.

**Causal edges**

- $AB=I$ splits into two "two equations, two unknowns" problems, one per column of $B$. Elimination makes $ad-bc$ appear in every answer, which is why it is the determinant that governs invertibility.
- Zero determinant $\Rightarrow$ collapse $\Rightarrow$ different inputs share an output $\Rightarrow$ no undo is possible.
- Always check a computed inverse by multiplying: you should get $I$.

**Boundary conditions**

- The inverse is **not** the entry-by-entry reciprocal. The notation $A^{-1}$ does not mean $1/A$.
- A *negative* determinant is fine: orientation flips, but nothing is lost.
- The swap-negate-divide recipe is for **2×2 matrices only**. Larger matrices need a more systematic step-by-step method, which is the topic of the next unit, *Gaussian Elimination*.

## Gaussian Elimination

## Gaussian Elimination

### Advance Organizer

**Goal.** Take a system of equations, simplify it without changing its solutions, and write down *all* of those solutions.

**What you already have**

- **Two equations, two unknowns:** the elimination method combines equations to remove an unknown, and the result can be one solution, none, or infinitely many.
- **Row-by-column rule:** a row of coefficients (the numbers multiplying the unknowns) times a column of unknowns gives the left side of one equation, so each row of numbers can stand for one equation.

**When this procedure applies.** Use it on **linear** equations, where each unknown is only multiplied by a number and then added to the others. Terms such as $x^2$ or $xy$ are not allowed. It works for any number of equations and unknowns.

**Gaussian elimination** is the elimination method run in a fixed, organized order, so that it still works when there are many unknowns.

> [!question] Entry Prediction  
> You solve this system by subtracting 2 times the first equation from the second:
>
> $$
> x + y = 2
> $$
>
>
>
> $$
> 2x + 2y = 4
> $$
>
> The second equation becomes $0 = 0$. Does the system have no solution, one solution, or infinitely many? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Infinitely many.** The statement $0 = 0$ is true no matter what $x$ and $y$ are, so it rules nothing out. The only remaining condition is $x + y = 2$, which is a whole line of points. Choosing $y = t$ (any number) gives $x = 2 - t$.
>
> If you answered "no solution", watch for the difference between $0 = 0$ (always true) and something like $0 = 5$ (never true).

### Conceptual Why + Worked Example

#### Start concrete: the same steps, written two ways

An **augmented matrix** is a system written as a grid of numbers: one row per equation, one column per unknown, then a vertical bar and one extra column for the right-hand sides. The bar stands where the equals signs were.

| Step | As equations | As an augmented matrix |
| --- | --- | --- |
| Start | $x + y = 3$   $2x - y = 0$ | $\left[\begin{array}{rr:r} 1 & 1 & 3 \quad  2 & -1 & 0 \end{array}\right]$ |
| Subtract 2 × equation 1 from equation 2, to remove $x$ | $x + y = 3$   $-3y = -6$ | $\left[\begin{array}{rr:r} 1 & 1 & 3 \quad  0 & -3 & -6 \end{array}\right]$ |

The second row now says $-3y = -6$, so $y = 2$. Putting that into row 1 gives $x = 1$. Solving from the bottom row upward like this is called **back-substitution**.

#### See it: one line changes, the meeting point stays

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 340" width="100%" style="max-width:480px" role="img" aria-label="(svg_diagram) Row replacement keeps the intersection point">  
<title>(svg_diagram) A row replacement trades one line for another through the same solution point</title>  
<line x1="30" y1="300" x2="280" y2="300" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<line x1="60" y1="20" x2="60" y2="330" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<text x="270" y="316" font-size="13" fill="currentColor">x</text>  
<text x="44" y="30" font-size="13" fill="currentColor">y</text>  
<line x1="42" y1="102" x2="258" y2="318" stroke="`#2563eb`" stroke-width="2.5" />  
<line x1="48" y1="324" x2="192" y2="36" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="7 5" />  
<line x1="36" y1="180" x2="264" y2="180" stroke="`#16a34a`" stroke-width="2.5" />  
<circle cx="120" cy="180" r="5" fill="currentColor" />  
<text x="130" y="171" font-size="13" fill="currentColor">(1, 2)</text>  
<line x1="285" y1="60" x2="309" y2="60" stroke="`#2563eb`" stroke-width="2.5" />  
<text x="315" y="64" font-size="13" fill="currentColor">x + y = 3 (kept)</text>  
<line x1="285" y1="85" x2="309" y2="85" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="7 5" />  
<text x="315" y="89" font-size="13" fill="currentColor">2x − y = 0 (old)</text>  
<line x1="285" y1="110" x2="309" y2="110" stroke="`#16a34a`" stroke-width="2.5" />  
<text x="315" y="114" font-size="13" fill="currentColor">y = 2 (new)</text>  
</svg>

The dashed line is replaced by a flat one. The new line is different, but it passes through the same point where the old pair met. Elimination trades awkward lines for simple ones while keeping the shared points.

#### The three row operations, and why they are safe

A **row operation** is one of these three moves. Here $R_2$ means "row 2" and $\leftarrow$ means "is replaced by".

| Row operation | Example | How to undo it |
| --- | --- | --- |
| Swap two rows | $R_1 \leftrightarrow R_2$ | Swap them again |
| Multiply a row by a **nonzero** number | $R_2 \leftarrow 5R_2$ | $R_2 \leftarrow \tfrac{1}{5}R_2$ |
| Add a multiple of one row to a **different** row | $R_2 \leftarrow R_2 - 2R_1$ | $R_2 \leftarrow R_2 + 2R_1$ |

**Why the solutions stay exactly the same** takes two directions:

1. **No solution is lost.** Suppose some values make every old equation true. Reordering them, multiplying both sides by a number, or adding equal amounts to both sides keeps the equations true. So those values solve the new system.
2. **No false solution is gained.** Every operation can be undone by an operation of the same kind. Apply direction 1 to the undoing step: any solution of the new system also solves the old one.

Multiplying by $0$ is banned because it cannot be undone. It turns $x = 2$ into $0 = 0$, which suddenly allows every value of $x$.

#### Where to stop: echelon form, pivots, free variables

A matrix is in **echelon form** (a staircase shape) when:

- any row made entirely of zeros is at the bottom, and
- the first nonzero entry of each row is strictly to the right of the first nonzero entry in the row above.

That first nonzero entry in a row is a **pivot**. An unknown whose column contains a pivot is a **pivot variable**. An unknown whose column has no pivot is a **free variable**: it may take any value, and the pivot variables then adjust to match.

**The routine**

1. Find the leftmost column that has a nonzero entry among the rows you are still working on.
2. If needed, swap so that a nonzero entry is at the top of those rows. This is your pivot.
3. Subtract multiples of the pivot row to make every entry *below* the pivot zero.
4. Set that row aside and repeat on the rows underneath.

#### Worked example: three unknowns

$$
x + 2y + z = 4
$$

$$
2x + 4y + 3z = 11
$$

$$
3x + 6y + 4z = 15
$$

**Step 1. Write the augmented matrix.** The columns stand for $x$, $y$, $z$, then the right side.

$$
\left[\begin{array}{rrr|r} 1 & 2 & 1 & 4 \\ 2 & 4 & 3 & 11 \\ 3 & 6 & 4 & 15 \end{array}\right]
$$

**Step 2. Clear below the first pivot** (the $1$ at top left). The multipliers $2$ and $3$ are chosen to cancel the $2$ and $3$ underneath it.

$$
\xrightarrow{\substack{R_2 \leftarrow R_2 - 2R_1 \\ R_3 \leftarrow R_3 - 3R_1}} \left[\begin{array}{rrr|r} 1 & 2 & 1 & 4 \\ 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 3 \end{array}\right]
$$

**Step 3. Move to the next usable column.** The $y$ column has only zeros below row 1, so no pivot can go there. Skip to the $z$ column and clear below its pivot.

$$
\xrightarrow{R_3 \leftarrow R_3 - R_2} \left[\begin{array}{rrr|r} 1 & 2 & 1 & 4 \\ 0 & 0 & 1 & 3 \\ 0 & 0 & 0 & 0 \end{array}\right]
$$

**Step 4. Read the staircase.** Pivots are in the $x$ and $z$ columns, so $y$ is free. The zero row says $0 = 0$: the third equation added no new condition (it was equation 1 plus equation 2).

**Step 5. Back-substitute.** Set $y = t$, where $t$ stands for any number. Row 2 gives $z = 3$. Row 1 gives $x + 2t + 3 = 4$, so $x = 1 - 2t$.

**Step 6. Write all solutions as vectors.** Separate the fixed part from the part that scales with $t$:

$$
\begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \\ 3 \end{bmatrix} + t\begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix}
$$

Geometrically, this is a line in 3D: start at $(1, 0, 3)$ and slide any distance along $(-2, 1, 0)$. All three equations describe flat planes, and this line lies in all of them.

**Step 7. Check in an original equation.** In equation 2: $2(1 - 2t) + 4t + 3(3) = 11$. ✓ The $t$ terms cancel, as they must. The other two check the same way.

#### Reading any echelon form

```mermaid
flowchart TD
    A["Augmented matrix in echelon form"] --> B{"Any row with all zeros left of the bar<br/>and a nonzero number right of it?"}
    B -- Yes --> C["No solution"]
    B -- No --> D{"Does every unknown's column<br/>have a pivot?"}
    D -- Yes --> E["Exactly one solution"]
    D -- No --> F["Infinitely many solutions<br/>one letter for each free variable"]
```

### Faded Example

Solve the system below. The first move is done for you.

$$
y + z = 5
$$

$$
x + y + z = 6
$$

$$
2x + 3y + z = 11
$$

Row 1 has a $0$ in the $x$ column, so it cannot supply the first pivot. Swap:

$$
\left[\begin{array}{rrr|r} 0 & 1 & 1 & 5 \\ 1 & 1 & 1 & 6 \\ 2 & 3 & 1 & 11 \end{array}\right] \xrightarrow{R_1 \leftrightarrow R_2} \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & 1 & 1 & 5 \\ 2 & 3 & 1 & 11 \end{array}\right]
$$

> [!question] Fill in the missing steps
>
> 1. Which operation clears the $2$ in row 3, and what is the new row 3?
> 2. Which operation then finishes the echelon form?
> 3. Which variables are pivot variables, and which are free?
> 4. Back-substitute to find the solution.

> [!check]- Answer & Why
>
> 1. $R_3 \leftarrow R_3 - 2R_1$ gives $[\,0,\ 1,\ -1 \mid -1\,]$. The right side changes too ($11 - 12 = -1$), because the operation acts on the whole equation.
> 2. $R_3 \leftarrow R_3 - R_2$ gives $[\,0,\ 0,\ -2 \mid -6\,]$. Use row 2 here: using row 1 again would bring back a nonzero $x$ entry.
> 3. $x$, $y$, and $z$ all have pivots, so there are **no free variables** and the solution is unique.
> 4. $-2z = -6$ gives $z = 3$. Then $y + 3 = 5$ gives $y = 2$. Then $x + 2 + 3 = 6$ gives $x = 1$. The solution is $(1, 2, 3)$.
>
> Check in the third original equation: $2 + 6 + 3 = 11$ ✓

### Boundary Conditions & Failure Modes

#### A row of zeros does not mean "no solution"

Read the **whole row**, including the entry right of the bar.

| Bottom row | What it says | What it tells you |
| --- | --- | --- |
| $[\,0,\ 0,\ 0 \mid 0\,]$ | $0 = 0$, always true | This row adds no condition. Judge the system by the other rows. |
| $[\,0,\ 0,\ 0 \mid 5\,]$ | $0 = 5$, never true | No solution |
| $[\,0,\ 0,\ 5 \mid 0\,]$ | $5z = 0$ | An ordinary equation: $z = 0$ |

A zero row also does **not** guarantee infinitely many solutions. Add the equation $3x = 3$ to the two lines in the picture above. Reduction produces a zero row, yet both unknowns have pivots, so the single solution $(1, 2)$ remains. **Free variables, not zero rows, create infinitely many solutions** (provided there is no contradiction).

#### Moves that break the method

- **Multiplying a row by 0** erases a condition. Take care with unknown constants too: multiplying or dividing by $k$ is only safe when $k \neq 0$.
- **Replacing two rows using each other at once.** Doing $R_1 \leftarrow R_1 - R_2$ and $R_2 \leftarrow R_2 - R_1$ from the same old rows makes the new rows negatives of each other, so a condition is lost. Apply operations one at a time.
- **Leaving out a zero.** A missing unknown has coefficient $0$ and still needs its place in the column.
- **Applying it to nonlinear terms.** A grid of coefficients has no way to record $xy$ or $x^2$ as a combination of $x$ and $y$.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **(a)** Find all solutions, written as a fixed vector plus multiples of other vectors:
>
> $$
> x + 2y + z + w = 4
> $$
>
>
>
> $$
> 2x + 4y + 3z + w = 9
> $$
>
>
>
> $$
> x + 2y + 2z = 5
> $$
>
> **(b)** Pick one row operation you used and explain why it neither lost nor added solutions.

> [!check]- Answer & Why  
> **(a)** The columns are $x, y, z, w$. The third equation has coefficient $0$ for $w$.
>
> $$
> \left[\begin{array}{rrrr|r} 1 & 2 & 1 & 1 & 4 \\ 2 & 4 & 3 & 1 & 9 \\ 1 & 2 & 2 & 0 & 5 \end{array}\right] \xrightarrow{\substack{R_2 \leftarrow R_2 - 2R_1 \\ R_3 \leftarrow R_3 - R_1}} \left[\begin{array}{rrrr|r} 1 & 2 & 1 & 1 & 4 \\ 0 & 0 & 1 & -1 & 1 \\ 0 & 0 & 1 & -1 & 1 \end{array}\right] \xrightarrow{R_3 \leftarrow R_3 - R_2} \left[\begin{array}{rrrr|r} 1 & 2 & 1 & 1 & 4 \\ 0 & 0 & 1 & -1 & 1 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]
> $$
>
> Pivot variables are $x$ and $z$. Free variables are $y = s$ and $w = t$. Row 2 gives $z = 1 + t$. Row 1 gives $x = 4 - 2s - (1 + t) - t = 3 - 2s - 2t$.
>
> $$
> \begin{bmatrix} x \\ y \\ z \\ w \end{bmatrix} = \begin{bmatrix} 3 \\ 0 \\ 1 \\ 0 \end{bmatrix} + s\begin{bmatrix} -2 \\ 1 \\ 0 \\ 0 \end{bmatrix} + t\begin{bmatrix} -2 \\ 0 \\ 1 \\ 1 \end{bmatrix}
> $$
>
> Two free variables give two independent directions: a flat, plane-like set inside 4-component space.
>
> **(b)** For example, $R_2 \leftarrow R_2 - 2R_1$. Any solution of the old rows satisfies the new row, since equal amounts were subtracted from both sides. The step is undone by $R_2 \leftarrow R_2 + 2R_1$, so any solution of the new rows also satisfies the old ones.

> [!question] Transfer: choose the right-hand side  
> For which values of $k$ does this system have no solution, exactly one solution, or infinitely many? Give all solutions whenever they exist.
>
> $$
> x + y + z = 2
> $$
>
>
>
> $$
> x + 2y + 3z = 5
> $$
>
>
>
> $$
> 2x + 3y + 4z = k
> $$

> [!check]- Answer & Why  
> Apply $R_2 \leftarrow R_2 - R_1$, then $R_3 \leftarrow R_3 - 2R_1$, then $R_3 \leftarrow R_3 - R_2$:
>
> $$
> \left[\begin{array}{rrr|r} 1 & 1 & 1 & 2 \\ 0 & 1 & 2 & 3 \\ 0 & 0 & 0 & k - 7 \end{array}\right]
> $$
>
> - **$k \neq 7$:** the last row says $0 = \text{nonzero number}$, so there is no solution.
> - **$k = 7$:** the last row is $0 = 0$, and $z = t$ is free. Then $y = 3 - 2t$ and $x = -1 + t$:
>
>
>   $$
>   \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} -1 \\ 3 \\ 0 \end{bmatrix} + t\begin{bmatrix} 1 \\ -2 \\ 1 \end{bmatrix}
>   $$
> - **Exactly one solution:** impossible for any $k$. The $z$ column never gets a pivot, and changing the right side cannot change where the pivots fall on the left.
>
> This is the three-dimensional version of parallel lines versus identical lines: the left sides are redundant, and the right side decides whether the redundancy agrees or contradicts.

### Retention Anchors

**Decision triggers**

- Several linear equations to solve together: write the augmented matrix.
- Zero where you want a pivot: swap with a row below. If every candidate is zero, move to the next column.
- Echelon form reached: look for a contradiction first, then for free variables.

**Invariant**

- Row operations change the equations but **never the set of solutions**, because each one can be undone.

**Error traps**

- $0 = 0$ is harmless; $0 = \text{nonzero}$ means no solution.
- Apply every operation to the entire row, including the right side.
- The column right of the bar is not an unknown and is never "free".
- An answer with free variables must include all of them, not just one sample solution.
- Check your answer in the **original** equations.

**Say it from memory:** reduce to a staircase, check for contradictions, name the free variables, back-substitute, verify.

## Null Space, Column Space, and Rank

## Null Space, Column Space, and Rank

### Advance Organizer

Three ideas from earlier units carry this one:

- **Gaussian elimination** uses row operations to reach echelon form, where each pivot marks a column that brings a new equation and each free variable marks a column that doesn't.
- **Determinant as area scaling** says that a zero determinant squashes the plane flat.
- **Linear independence** asks whether some combination of vectors with weights not all zero can make the zero vector.

A matrix is a machine that takes an input arrow and produces an output arrow. Two questions about any such machine are:

1. **Which inputs get flattened to the zero vector?** Nothing is left of them in the output.
2. **Which outputs can the machine ever produce?**

The **null space** answers the first question and the **column space** answers the second. The **rank** is one number that measures how much of the output the machine fills. The determinant told us *whether* a collapse happens. This unit describes *what* collapses and *what* survives.

> [!question] Entry Prediction  
> Take $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$. Its columns are $(1,2)$ and $(2,4)$. Picture the unit square being sent through $A$ (the grid is carried along, as in earlier units).
>
> 1. What shape does the square land on?
> 2. Is there a nonzero input arrow that $A$ sends to $(0,0)$? If so, guess one.

> [!check]- Answer & Why
>
> 1. The square lands on a flat sliver along the line through $(1,2)$, because both columns point along that line. This matches the determinant $1\cdot4-2\cdot2=0$ (area scale factor 0).
> 2. Yes. The input $(-2,1)$ works, because $-2\cdot(1,2)+1\cdot(2,4)=(0,0)$. Parallel columns let one cancel the other. If you didn't find it, don't worry; the next section computes it.

### Intuition to Formalism (Concreteness Fading)

**Concrete: probe the machine.** Feed $A$ several inputs $v=(x,y)$. The output is $Av=(x+2y,\;2x+4y)$.

| Input $v$ | Output $Av$ | Comment |
| --- | --- | --- |
| $(1,0)$ | $(1,2)$ | column 1 |
| $(0,1)$ | $(2,4)$ | column 2 |
| $(1,1)$ | $(3,6)$ | on the line through $(1,2)$ |
| $(-2,1)$ | $(0,0)$ | killed |
| $(4,-2)$ | $(0,0)$ | killed (twice the previous input) |

Every output is a multiple of $(1,2)$. The killed inputs are all multiples of $(-2,1)$.

**Representational: the picture.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 230" width="440" role="img" aria-label="(svg_diagram) A sends the input plane onto one line; one input line lands on the origin">  
<title>(svg_diagram) Left: input plane with the null line. Right: output plane with the column-space line.</title>  
<g stroke="currentColor" stroke-opacity="0.4" stroke-width="1">  
<line x1="20" y1="110" x2="200" y2="110" /><line x1="110" y1="20" x2="110" y2="200" />  
<line x1="240" y1="110" x2="420" y2="110" /><line x1="330" y1="20" x2="330" y2="200" />  
</g>  
<line x1="30" y1="70" x2="190" y2="150" stroke="`#d9480f`" stroke-width="3" />  
<line x1="290" y1="190" x2="370" y2="30" stroke="`#1c7ed6`" stroke-width="3" />  
<line x1="205" y1="110" x2="235" y2="110" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle">  
<text x="220" y="100">A</text>  
<text x="110" y="14">Input plane</text>  
<text x="330" y="14">Output plane</text>  
<text x="110" y="218" fill="`#d9480f`">Null space: line along (−2, 1)</text>  
<text x="330" y="218" fill="`#1c7ed6`">Column space: line along (1, 2)</text>  
</g>  
</svg>

Every point on the orange input line lands on the origin of the output plane. Every other input lands somewhere on the blue line, and nothing lands off it.

**Abstract: the definitions.** Let $A$ be an $m\times n$ matrix, so it takes inputs with $n$ components and gives outputs with $m$ components.

- **Null space** (*null* means zero): all inputs $v$ with $Av=\mathbf 0$. It lives in the *input* space and always contains $\mathbf 0$, since $A\mathbf 0=\mathbf 0$.
- **Column space**: all outputs $Av$. Since $Av=x_1(\text{col }1)+\dots+x_n(\text{col }n)$ (the product as a combination of columns), the column space is the **span of the columns of $A$**. It lives in the *output* space.
- **Rank**: the dimension of the column space, which is the number of independent columns, which is the number of pivots.
- **Nullity** (a helper word): the dimension of the null space, which is the number of free variables.

Because every column of $A$ either holds a pivot or is free, **rank + nullity = $n$**, the number of columns.

**The hand procedure:**

1. Row-reduce $A$ to echelon form and note which columns hold pivots.
2. *Null space:* give each free variable a name, solve for the pivot variables, and write $v$ as a combination of direction vectors.
3. *Column space:* take the columns of the **original** $A$ in the pivot positions.
4. *Rank:* count the pivots.

Step 3 says "original" because row operations mix rows. They keep the weights that cancel the columns to zero (the null space), but they change the columns themselves, so they change the column space. The next example shows this.

### Worked Example 1: the full procedure on $A$

$A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$.

**Step 1: reduce.** Apply $R_2\leftarrow R_2-2R_1$ to get $\begin{bmatrix}1&2\quad 0&0\end{bmatrix}$. Row 2 was twice row 1, so it carried no new information. The pivot is in column 1, so $y$ is free.

**Step 2: null space.** Row 1 says $x+2y=0$, so $x=-2y$. Then

$$
v=\begin{bmatrix}-2y\\y\end{bmatrix}=y\begin{bmatrix}-2\\1\end{bmatrix}.
$$

The null space is the line along $(-2,1)$, and the nullity is 1. Check: $A(-2,1)=(-2+2,\,-4+4)=(0,0)$ ✓.

**Step 3: column space.** The pivot is in column 1, so use column 1 of the *original* $A$, which is $(1,2)$. The column space is the line along $(1,2)$. The echelon form's column 1 is $(1,0)$, which is a *different* line and not the column space. Column 2 is $2\cdot(1,2)$, so it adds nothing.

**Step 4: rank.** One pivot gives rank 1. Check the count: rank 1 + nullity 1 = 2 columns ✓. A 2D plane was squashed onto a 1D line, so one dimension survived and one was lost.

### Worked Example 2: more columns than rows

$B=\begin{bmatrix}1&0&1\quad 0&1&1\end{bmatrix}$ takes 3-component inputs to 2-component outputs. It is already in echelon form, with pivots in columns 1 and 2, so $z$ is free.

- **Null space:** The rows say $x+z=0$ and $y+z=0$, so $x=-z$ and $y=-z$. Then $v=z\,(-1,-1,1)$. Check: $B(-1,-1,1)=(-1+0+1,\;0-1+1)=(0,0)$ ✓. This is a line in 3D, so the nullity is 1.
- **Column space:** The pivot columns of $B$ are $(1,0)$ and $(0,1)$, and they span the whole plane. The rank is 2.
- **Count:** $2+1=3$ columns ✓.

The output space is only 2D, so the rank can never exceed 2 here, no matter how many columns there are.

### Faded Example: you finish it

$C=\begin{bmatrix}1&2&3\quad 0&1&1\quad 1&3&4\end{bmatrix}$. Row 3 equals row 1 plus row 2.

> [!question] Step 1: reduce  
> Row-reduce $C$. How many pivots do you expect, and which variable is free?

> [!check]- Answer & Why  
> $R_3\leftarrow R_3-R_1$ gives $(0,1,1)$, and then $R_3\leftarrow R_3-R_2$ gives $(0,0,0)$. The echelon form is $\begin{bmatrix}1&2&3\quad 0&1&1\quad 0&0&0\end{bmatrix}$. There are 2 pivots (columns 1 and 2), and $z$ is free. The zero row appears because row 3 was built from rows 1 and 2.

> [!question] Step 2: null space  
> Write the null space as $z$ times a direction vector.

> [!check]- Answer & Why  
> From row 2, $y=-z$. From row 1, $x=-2y-3z=2z-3z=-z$. So $v=z\,(-1,-1,1)$. Check: row 1 gives $-1-2+3=0$, row 2 gives $0-1+1=0$, and row 3 gives $-1-3+4=0$ ✓.

> [!question] Step 3: column space and rank  
> Which columns of $C$ span the column space? What is the rank? Then read the null vector as a recipe: what does $(-1,-1,1)$ say about the columns?

> [!check]- Answer & Why  
> The pivots are in columns 1 and 2, so the column space is the plane spanned by $(1,0,1)$ and $(2,1,3)$, and the rank is 2. The null vector says $-\text{col}_1-\text{col}_2+\text{col}_3=\mathbf 0$. Check: $(-1-2+3,\;0-1+1,\;-1-3+4)=(0,0,0)$ ✓. Column 3 is the sum of the first two, which is why it adds no new direction. Rank 2 + nullity 1 = 3 ✓.

### First-Principles Mechanism & Misconceptions

**Why a null vector is a recipe.** $Av=x_1\text{col}_1+\dots+x_n\text{col}_n$, so $Av=\mathbf 0$ means the entries of $v$ are weights that combine the columns into the zero vector. This is the zero-combination test from the independence unit. The null space is the complete list of zero-making recipes. If it holds only $\mathbf 0$, the columns are independent. If it holds anything else, some column is redundant. That is why the free columns are exactly the ones that add no new direction, and why rank counts pivots.

**Why the null space is a line or plane through the origin.** If $Au=\mathbf 0$ and $Aw=\mathbf 0$, then $A(u+w)=Au+Aw=\mathbf 0$ and $A(cu)=c\,Au=\mathbf 0$ by linearity. Sums and multiples of killed inputs are killed too.

**Boundary:** the rank is at most the number of rows and at most the number of columns.

**Misconception: "A matrix that isn't all zeros sends only the zero vector to zero."**

> [!question] Predict  
> $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$ is clearly not the zero matrix. Does it send any *nonzero* vector to zero? Say yes or no before opening.

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** Yes. $A(-2,1)=(0,0)$ and $A(4,-2)=(0,0)$, as computed above. **Repair:** "Not all zeros" only guarantees that *some* input survives (at least one column is nonzero). Killing *only* the zero vector is a much stronger demand: it needs every column to bring a new direction. At the other extreme, the zero matrix kills every input, so its null space is the entire input space and its rank is 0.

**A second trap: inputs versus outputs.** The null space lives among inputs and the column space among outputs. For $A$, the vector $(1,2)$ is *in* the column space because $A(1,0)=(1,2)$. It is *not* in the null space, because $A(1,2)=(5,10)\ne\mathbf 0$.

### Contrasting Cases

| Matrix | What it does | Null space | Column space | Rank |
| --- | --- | --- | --- | --- |
| $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$ | squashes the plane onto a slanted line | line along $(-2,1)$ | line along $(1,2)$ | 1 |
| $P=\begin{bmatrix}1&0\quad 0&0\end{bmatrix}$ (projection onto the $x$-axis) | drops each point straight down onto the $x$-axis | the $y$-axis, along $(0,1)$ | the $x$-axis, along $(1,0)$ | 1 |
| $S=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ (shear) | slides the grid sideways without collapsing it | only $\mathbf 0$ | the whole plane | 2 |
| $B=\begin{bmatrix}1&0&1\quad 0&1&1\end{bmatrix}$ | 3D inputs to a 2D output plane | line along $(-1,-1,1)$ | the whole plane | 2 |
| *Non-example:* the vector $(1,2)$ as a null vector of $A$ | confuses an output with an input | not in the null space, since $A(1,2)=(5,10)$ | — | — |

**What to notice.**

- $A$ and $P$ both have rank 1, but they lose different directions. $P$ kills the perpendicular direction, while $A$ kills a slanted one.
- $S$ has det $1\cdot1-1\cdot0=1\neq0$ and keeps everything, so its null space is only $\mathbf 0$.
- $B$ has rank 2, the most its 2D output space allows, even though it has 3 columns.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A matrix $M$ has columns $c_1,c_2,c_3$, and $(2,-1,1)$ is in its null space. Write the equation among the columns that this says. Then say whether the columns are independent.

> [!check]- Answer & Why  
> $Mv=2c_1-c_2+c_3=\mathbf 0$, since the entries of $v$ are the weights in a combination of the columns. The weights are not all zero, so the columns are **dependent**. Any column with a nonzero weight can be written using the others.

> [!question] 2. Discrimination  
> A student row-reduces $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$ to $\begin{bmatrix}1&2\quad 0&0\end{bmatrix}$ and says the column space is the line along $(1,0)$. What is wrong, and what is the correct column space?

> [!check]- Answer & Why  
> Row operations change the columns, so the echelon form's columns are not the outputs of $A$. They keep only the *pivot positions*. Take the pivot column from the original $A$. The column space is the line along $(1,2)$, because $A(1,0)=(1,2)$ is an actual output.

> [!question] 3. Novel transfer  
> Find the null space, column space, and rank of $D=\begin{bmatrix}1&2&0\quad 2&4&1\end{bmatrix}$.

> [!check]- Answer & Why  
> $R_2\leftarrow R_2-2R_1$ gives $\begin{bmatrix}1&2&0\quad 0&0&1\end{bmatrix}$. The pivots are in columns 1 and 3, so $y$ is free. The rows say $z=0$ and $x=-2y$, so the null space is the line $y\,(-2,1,0)$. Check: $D(-2,1,0)=(-2+2+0,\,-4+4+0)=(0,0)$ ✓. The pivot columns of the original $D$ are $(1,2)$ and $(0,1)$. They are independent, so they span the whole plane. The rank is 2, and $2+1=3$ columns ✓.

> [!question] 4. Spiral link (determinant, span, independence)  
> $E=\begin{bmatrix}3&1\quad 6&2\end{bmatrix}$. Use the determinant to predict whether $E$ has a nonzero null vector and what its rank is. Then compute the null space and column space to confirm.

> [!check]- Answer & Why  
> $\det E=3\cdot2-1\cdot6=0$, so the plane collapses and the rank must be below 2. $E$ is not the zero matrix, so the rank is 1. Computing: $R_2\leftarrow R_2-2R_1$ gives $\begin{bmatrix}3&1\quad 0&0\end{bmatrix}$, so $y$ is free and $3x+y=0$, giving $v=y(-\tfrac13,1)$, or equivalently multiples of $(1,-3)$. Check: $E(1,-3)=(3-3,\,6-6)=(0,0)$ ✓. The pivot is in column 1, so the column space is the span of $(3,6)$, the line along $(1,2)$. Column 1 is $3\times$ column 2, which is the dependence that the null vector records.

### Retention Anchors

- **Null space:** all inputs with $Av=\mathbf 0$. It is a line or plane through the origin in the input space.
- **Column space:** all outputs $Av$, which is the span of the columns of $A$.
- **Rank** is the dimension of the column space, which equals the number of pivots. **Nullity** is the dimension of the null space, which equals the number of free variables.
- **Count:** rank + nullity = number of columns.
- **Causal edge:** a null vector holds the weights that make the columns cancel to $\mathbf 0$, so a nonzero null space means dependent columns.
- **Causal edge:** row operations keep the null space but change the column space, so read the column space from the *original* pivot columns.
- **Refuted:** "a nonzero matrix sends only $\mathbf 0$ to zero." For example, $A(-2,1)=\mathbf 0$ even though $A\ne 0$.
- **Refuted:** "(1,2) is a null vector of $A$." Inputs and outputs live in different places, and $A(1,2)=(5,10)$.

## 3×3 Determinants

## 3×3 Determinants

### Advance Organizer

**Goal.** Compute the determinant of a 3×3 matrix by hand, explain where each sign comes from, and spot some answers before calculating.

**What you already have:**

- **2×2 determinant:** for $\begin{bmatrix}p&q\quad r&s\end{bmatrix}$, the number $ps-qr$ is the signed area scale factor, where a minus sign means the picture was flipped.
- **Three dimensions:** three arrows that don't lie in one plane span all of 3D space, while three arrows in one plane are linearly dependent.
- **Matrix columns:** the columns of a matrix are where the basis arrows $\mathbf e_1,\mathbf e_2,\mathbf e_3$ land.

**When this applies:** only to square 3×3 matrices, which move 3D space to 3D space.

**From area to volume.** The matrix with columns $(2,0,0)$, $(0,3,0)$, $(0,0,4)$ turns a cube of side 1 into a box measuring $2\times3\times4$. The volume goes from $1$ to $24$.

In general the cube becomes a **slanted box** (mathematicians call it a *parallelepiped*) whose three edges are the columns $\mathbf u,\mathbf v,\mathbf w$. Because the evenly spaced grid stays evenly spaced, every small cube is changed in the same way, so all volumes are multiplied by the same number.

> **Volume scale factor:** the number that every volume gets multiplied by. The **determinant** is this factor with a sign attached.

We write it as $\det[\mathbf u,\mathbf v,\mathbf w]$, meaning the determinant of the matrix with those columns. The sign is $+$ if $\mathbf u,\mathbf v,\mathbf w$ can be matched, in order, by the thumb, index and middle finger of your right hand (as $\mathbf e_1,\mathbf e_2,\mathbf e_3$ can). It is $-$ if you need your left hand, which means space has been mirrored.

> [!question] Entry Prediction  
> Let $\mathbf u=(1,2,0)$, $\mathbf v=(0,1,3)$ and $\mathbf w=\mathbf u+\mathbf v=(1,3,3)$. Without any formula, predict $\det[\mathbf u,\mathbf v,\mathbf w]$.

> [!check]- Answer & Why  
> **It is 0.** Adding $\mathbf u$ and $\mathbf v$ tip to tail never leaves the plane they span. All three edges lie in one flat sheet, so the "box" has no thickness and no volume.
>
> Keep this example. Any correct method must give 0 for it, and a very tempting wrong method does not.

### Conceptual Why + Worked Example

#### Step 1: Volume is base area times height

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 265" role="img" aria-label="Slanted box with edges u, v, w and its height (svg_diagram)" style="max-width:440px;width:100%;background:`#ffffff`">  
<title>Slanted box: base area times height (svg_diagram)</title>  
<polygon points="80,225 260,225 340,175 160,175" fill="`#cfe3ff`" />  
<g stroke="`#555555`" stroke-width="1.5" fill="none">  
<path d="M260,225 L340,175 L390,45 L210,45 L130,95 L310,95 L260,225" />  
<path d="M310,95 L390,45" />  
<path d="M160,175 L340,175 M160,175 L210,45" stroke-dasharray="5,4" />  
</g>  
<line x1="80" y1="225" x2="160" y2="175" stroke="`#7b2cbf`" stroke-width="3" stroke-dasharray="7,4" />  
<polygon points="160,175 147,177 153,187" fill="`#7b2cbf`" />  
<line x1="80" y1="225" x2="260" y2="225" stroke="`#1b7f3b`" stroke-width="3" />  
<polygon points="260,225 248,219 248,231" fill="`#1b7f3b`" />  
<line x1="80" y1="225" x2="130" y2="95" stroke="`#c1121f`" stroke-width="3" />  
<polygon points="130,95 120,104 131,109" fill="`#c1121f`" />  
<line x1="130" y1="95" x2="130" y2="208" stroke="`#111111`" stroke-width="2" stroke-dasharray="3,3" />  
<path d="M130,198 L140,198 L140,208" stroke="`#111111`" fill="none" />  
<g font-family="sans-serif" font-size="15" fill="`#111111`">  
<text x="88" y="150" fill="`#c1121f`" font-weight="bold">u</text>  
<text x="190" y="244" fill="`#1b7f3b`" font-weight="bold">v</text>  
<text x="150" y="195" fill="`#7b2cbf`" font-weight="bold">w</text>  
<text x="136" y="140">height</text>  
<text x="225" y="205">base</text>  
<text x="10" y="20">Volume = base area × height (svg_diagram)</text>  
</g>  
</svg>

Think of a stack of playing cards. Pushing the stack sideways makes it slant, but the volume stays the same. So only the **height** straight above the base matters.

#### Step 2: Linearity in each column

Hold $\mathbf v$ and $\mathbf w$ fixed, so the base is fixed. Count height as positive on one side of the base and negative on the other.

- If you stretch $\mathbf u$ by a factor $c$, its height is multiplied by $c$.
- If you build $\mathbf u$ tip to tail from two arrows, their heights add.

So:

$$
\det[c\,\mathbf u,\mathbf v,\mathbf w]=c\det[\mathbf u,\mathbf v,\mathbf w]
$$

$$
\det[\mathbf u_1+\mathbf u_2,\mathbf v,\mathbf w]=\det[\mathbf u_1,\mathbf v,\mathbf w]+\det[\mathbf u_2,\mathbf v,\mathbf w]
$$

This is **linearity in each column**. Any pair of edges can serve as the base, so it works for whichever column you choose, **one column at a time**.

Two consequences follow.

1. **Dependent columns give zero.** Two equal columns make a flat box. If $\mathbf w=s\mathbf u+t\mathbf v$, then $\det[\mathbf u,\mathbf v,\mathbf w]=s\det[\mathbf u,\mathbf v,\mathbf u]+t\det[\mathbf u,\mathbf v,\mathbf v]=0+0$.
2. **Swapping two columns flips the sign.** Put $\mathbf u+\mathbf v$ in both of the first two slots. The result is 0. Expanding it gives $0=\det[\mathbf u,\mathbf v,\mathbf w]+\det[\mathbf v,\mathbf u,\mathbf w]$, because the other two pieces have repeated columns.

#### Step 3: Split the first column

Name the entries:

$$
A=\begin{bmatrix}a&b&c\\d&e&f\\g&h&i\end{bmatrix}
$$

The first column is $a\mathbf e_1+d\mathbf e_2+g\mathbf e_3$. Linearity splits the volume into three simpler ones, where $\mathbf v,\mathbf w$ are columns 2 and 3:

$$
\det A=a\det[\mathbf e_1,\mathbf v,\mathbf w]+d\det[\mathbf e_2,\mathbf v,\mathbf w]+g\det[\mathbf e_3,\mathbf v,\mathbf w]
$$

Look at the first piece. Any part of $\mathbf v$ or $\mathbf w$ pointing along $\mathbf e_1$ contributes nothing, because it produces a repeated column. So we may replace $b$ and $c$ with 0. Now $\mathbf v$ and $\mathbf w$ lie flat in a plane, and $\mathbf e_1$ sticks straight out of it with height 1. The volume is just a **2×2 area**.

The same happens for $\mathbf e_2$ and $\mathbf e_3$. To get each sign, test the easiest case, where the flat 2×2 determinant equals $+1$. The sign depends on how the plane sits relative to $\mathbf e_1$, $\mathbf e_2$ or $\mathbf e_3$, so one test settles it.

| Piece | Rows left for the area | Test case | Value of the piece |
| --- | --- | --- | --- |
| $\det[\mathbf e_1,\mathbf v,\mathbf w]$ | 2 and 3 | $\det[\mathbf e_1,\mathbf e_2,\mathbf e_3]=+1$ | $+(ei-fh)$ |
| $\det[\mathbf e_2,\mathbf v,\mathbf w]$ | 1 and 3 | $\det[\mathbf e_2,\mathbf e_1,\mathbf e_3]=-1$ (one swap) | $-(bi-ch)$ |
| $\det[\mathbf e_3,\mathbf v,\mathbf w]$ | 1 and 2 | $\det[\mathbf e_3,\mathbf e_1,\mathbf e_2]=+1$ (two swaps) | $+(bf-ce)$ |

Putting them together:

$$
\det A = a(ei-fh)\;-\;d(bi-ch)\;+\;g(bf-ce)
$$

This is **cofactor expansion** down column 1.

- The **minor** of an entry is the 2×2 determinant left after crossing out that entry's row and column.
- The **cofactor** is the minor with its position sign attached.

To expand down column 2, swap it to the front. That one swap flips all three signs. Column 3 needs two swaps to reach the front while keeping the other columns in order, so its signs flip twice. The result is a checkerboard of **position signs**:

$$
\begin{bmatrix}+&-&+\\-&+&-\\+&-&+\end{bmatrix}
$$

#### Worked example

$$
A=\begin{bmatrix}2&1&3\\1&4&0\\3&2&1\end{bmatrix}
$$

**Expand down column 1**, which has entries $2,1,3$ and position signs $+,-,+$.

| Entry | Cross out | Minor | Signed term | Why this sign |
| --- | --- | --- | --- | --- |
| $2$ | row 1, col 1 | $4\cdot1-0\cdot2=4$ | $+2(4)=8$ | position is $+$ |
| $1$ | row 2, col 1 | $1\cdot1-3\cdot2=-5$ | $-1(-5)=5$ | position is $-$ |
| $3$ | row 3, col 1 | $1\cdot0-3\cdot4=-12$ | $+3(-12)=-36$ | position is $+$ |

$$
\det A=8+5-36=-23
$$

**Meaning:** every volume is multiplied by $23$, and space is mirrored.

**Self-check down column 2** (signs $-,+,-$):

$$
-1(1)+4(-7)-2(-3)=-1-28+6=-23\ ✓
$$

Two different columns agree, which is a good test of your arithmetic.

#### Triangular shortcut

A matrix is **triangular** if all entries on one side of the main diagonal (top-left to bottom-right) are 0.

- **Zeros below:** expanding down column 1 leaves only $a(ei-f\cdot0)=aei$.
- **Zeros above:** column 3 is $(0,0,i)$, so only $+i(ae-0\cdot d)=aei$ survives.

In both cases, **the determinant is the product of the diagonal entries.** For example:

$$
\det\begin{bmatrix}2&7&-4\\0&3&9\\0&0&5\end{bmatrix}=2\cdot3\cdot5=30
$$

The off-diagonal numbers slant the box but don't change its volume.

#### Choosing your route

```mermaid
flowchart TD
    A["3×3 matrix"] --> B{"Can you see that one column<br/>is built from the others?"}
    B -- Yes --> Z["det = 0"]
    B -- "No or unsure" --> C{"Triangular?"}
    C -- Yes --> D["Multiply the main diagonal"]
    C -- No --> E["Pick the column with the most zeros"]
    E --> F["For each entry: position sign × entry × minor"]
    F --> G["Add the three terms"]
    G --> H["Check using another column"]
```

### Faded Example

$$
B=\begin{bmatrix}1&2&4\\3&0&2\\2&1&5\end{bmatrix}
$$

> [!question] Fill in the missing steps  
> We expand down **column 2** because it contains a zero.
>
> 1. The position signs for column 2 are: ___, ___, ___
> 2. Minor of the entry $2$ (cross out row 1, column 2): $3\cdot5-2\cdot2=11$
> 3. The middle term is zero because: ___
> 4. Minor of the entry $1$ (cross out row 3, column 2): ___
> 5. $\det B=$ ___
> 6. What happens to volume and orientation? ___

> [!check]- Answer & Why
>
> 1. $-,+,-$. Column 2 needs one swap to reach the front, which flips the column 1 pattern.
> 2. Given: $11$.
> 3. Its entry is $0$. Zero times any minor is zero, so you don't need to compute that minor.
> 4. The remaining block is $\begin{bmatrix}1&4\quad 3&2\end{bmatrix}$, so the minor is $1\cdot2-4\cdot3=-10$.
> 5. $\det B=-(2)(11)+0-(1)(-10)=-22+10=-12$.
> 6. Volumes are multiplied by $12$, and the negative sign means space is mirrored.

### Boundary Conditions & Failure Modes

#### "Every term gets a plus sign" is false

Go back to the flat box from your prediction:

$$
M=\begin{bmatrix}1&0&1\\2&1&3\\0&3&3\end{bmatrix}
$$

Down column 1, the minors of $1$ and $2$ are $-6$ and $-3$, and the third entry is $0$.

| Method | Calculation | Result |
| --- | --- | --- |
| All plus (**wrong**) | $1(-6)+2(-3)$ | $-12$ |
| Position signs (**right**) | $1(-6)-2(-3)$ | $0$ |

The wrong method claims that a completely flat box has volume 12. The minus sign comes from the mirroring found in the $\mathbf e_2$ piece, so it cannot be dropped.

#### Other traps

- **Mixing up the signs.** The position sign is separate from the entry's own sign. A $-3$ in a minus position contributes $-(-3)=+3$ times its minor.
- **Using the shortcut on the wrong diagonal.** In the matrix below, the main diagonal product is $0$, but the matrix is not triangular. It is the identity with columns 1 and 3 swapped, so its determinant is $-1$.

$$
\begin{bmatrix}0&0&1\\0&1&0\\1&0&0\end{bmatrix}
$$

- **Scaling the whole matrix.** $\det(2A)=8\det A$, because each of the three columns contributes a factor of $2$.
- **Adding whole matrices.** Linearity applies to one column while the other two stay fixed. In general, $\det(A+B)\ne\det A+\det B$. With $I$ as the identity matrix, $\det(I+I)=8$, while $\det I+\det I=2$.
- **Looking only for equal columns.** Dependence can be hidden, as in $\mathbf w=\mathbf u+\mathbf v$.
- **Non-square matrices.** A 3×2 matrix has no determinant. It sends a flat 2D input into 3D, so there is no 3D volume scale factor to measure.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> Compute $\det C$. Then say what the matrix does to a solid of volume $2$.
>
> $$
> C=\begin{bmatrix}1&0&2\\-2&3&1\\0&4&5\end{bmatrix}
> $$

> [!check]- Answer & Why  
> Expand down column 1, since it contains a zero:
>
> $$
> \det C=+1(3\cdot5-1\cdot4)-(-2)(0\cdot5-2\cdot4)+0
> $$
>
>
>
> $$
> =11+2(-8)=-5
> $$
>
> The solid ends up with volume $2\times|-5|=10$ and is mirrored. Volume uses the absolute value, and the sign reports orientation.

> [!question] 2. Transfer  
> An animation program moves 3D objects using the matrix below, where $k$ is a setting you can adjust.
>
> $$
> D=\begin{bmatrix}1&0&1\\2&1&4\\0&3&k\end{bmatrix}
> $$
>
> For which $k$ does every solid object get squashed flat? Confirm your answer by describing how the columns are related.

> [!check]- Answer & Why  
> "Squashed flat" means the volume scale factor is $0$. Expand down column 1:
>
> $$
> \det D=1(k-12)-2(0\cdot k-1\cdot3)+0=k-12+6=k-6
> $$
>
> So $\det D=0$ exactly when $k=6$.
>
> **Confirmation:** column 3 is then $(1,4,6)$, which equals (column 1) $+\,2\,$(column 2): $(1,2,0)+(0,2,6)=(1,4,6)$. The third edge lies in the plane of the first two, so the box has no height.

### Retention Anchors

**Decision triggers**

- A column is visibly built from the others: the answer is $0$.
- All zeros are on one side of the main diagonal: multiply the diagonal.
- Otherwise: expand down the column with the most zeros.

**Invariants**

- $|\det|$ is the volume scale factor.
- A negative sign means mirrored, and zero means flattened.
- Every column choice gives the same value.
- Swapping two columns flips the sign.

**Error traps**

- Forgetting the checkerboard of signs.
- Confusing a position sign with an entry's sign.
- Crossing out the wrong row or column.
- Assuming $\det(2A)=2\det A$.

**One-line rebuild:** split one column into basis arrows, and each piece becomes a signed 2×2 area.

**Next:** you will combine these tools, unaided, to decide when a motion can be undone.

## Unaided Synthesis: When Can a Motion Be Undone?

## Unaided Synthesis: When Can a Motion Be Undone?

### Advance Organizer

**Where this fits.** This chapter has given you four tools for looking at a square matrix $A$:

- the determinant, which tells you how $A$ scales area or volume,
- the inverse, which undoes $A$,
- the null space, which holds the inputs that $A$ sends to the zero vector, and
- the column space, which holds every output $A$ can produce.

This unit shows that these are four views of one fact about $A$. After it, a single computation (a determinant, or a row reduction) answers many questions at once.

**The problem it solves.** You are given a machine $A$ (a matrix acting on vectors) and a target vector $b$. You want an input $x$ with $Ax = b$. Two questions follow:

1. **Reachability:** is $b$ among the outputs $A$ can produce at all?
2. **Count:** if it is, how many inputs lead there?

**Two words, defined now.**

- A vector $b$ is **reachable** by $A$ if some input $x$ gives $Ax = b$. Reachable vectors are exactly the column space.
- A matrix is **square** if it has as many rows as columns ($n \times n$). Everything here is about square matrices, and the final section shows what breaks otherwise.

---

### Entry Prediction

> [!question] Commit before you read on  
> Let $A = \begin{pmatrix} 1 & 2 \quad  2 & 4 \end{pmatrix}$. Its determinant is $1\cdot 4 - 2\cdot 2 = 0$. Predict how many solutions $Ax = b$ has for each target:  
> (a) $b = (3, 6)$ (b) $b = (3, 5)$  
> Choose from "none", "exactly one", or "infinitely many" for each.

> [!check]- Answer & Why  
> (a) **Infinitely many.** (b) **None.** A zero determinant does not mean "no solution ever". It means $A$ flattens the plane onto a line. Targets on that line are reachable in many ways, and targets off it are not reachable. The next section shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a machine that flattens

Feed $x = (x_1, x_2)$ into the machine $A$ from above. The output is a combination of its columns:

$$
Ax = x_1\begin{pmatrix}1\\2\end{pmatrix} + x_2\begin{pmatrix}2\\4\end{pmatrix} = (x_1 + 2x_2)\begin{pmatrix}1\\2\end{pmatrix}.
$$

Every output is a multiple of $(1,2)$. The machine takes the whole plane and squashes it onto one line. Two things follow:

- Many inputs share an output. Both $(1,1)$ and $(3,0)$ give $(3,6)$.
- Most targets cannot be hit, because anything off the line is out of reach.

#### Representational: table and picture

Compare $A$ with an invertible machine $B = \begin{pmatrix} 2 & 1 \quad  1 & 3 \end{pmatrix}$ (determinant $2\cdot3 - 1\cdot1 = 5$).

| Input $x$ | $Ax$ (flattening) | $Bx$ (invertible) |
| --- | --- | --- |
| $(1,0)$ | $(1,2)$ | $(2,1)$ |
| $(0,1)$ | $(2,4)$ | $(1,3)$ |
| $(1,1)$ | $(3,6)$ | $(3,4)$ |
| $(3,0)$ | $(3,6)$ | $(6,3)$ |
| $(2,-1)$ | $(0,0)$ | $(3,-1)$ |

Reading the table: $A$ sends different inputs, $(1,1)$ and $(3,0)$, to the same output $(3,6)$. It also sends a nonzero input, $(2,-1)$, to the zero vector. $B$ never repeats an output in this table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" role="img" aria-label="Column space of A is the line y equals 2x">  
<title>(svg_diagram) Column space of A is the line y = 2x: b = (3,6) lies on it, b = (3,5) does not</title>  
<line x1="40" y1="250" x2="260" y2="250" stroke="#888" stroke-width="1" />  
<line x1="60" y1="270" x2="60" y2="20" stroke="#888" stroke-width="1" />  
<text x="262" y="254" font-size="12" fill="#888">x₁</text>  
<text x="64" y="20" font-size="12" fill="#888">x₂</text>  
<line x1="60" y1="250" x2="165" y2="40" stroke="`#2563eb`" stroke-width="1" stroke-dasharray="4 3" />  
<text x="168" y="40" font-size="12" fill="`#2563eb`">column space: line y = 2x</text>  
<line x1="60" y1="250" x2="88" y2="194" stroke="`#2563eb`" stroke-width="2" marker-end="url(#ah)" />  
<line x1="60" y1="250" x2="118" y2="134" stroke="`#2563eb`" stroke-width="2" marker-end="url(#ah)" />  
<text x="98" y="200" font-size="12" fill="`#2563eb`">(1,2)</text>  
<text x="128" y="140" font-size="12" fill="`#2563eb`">(2,4)</text>  
<circle cx="150" cy="70" r="4" fill="`#16a34a`" />  
<text x="158" y="74" font-size="12" fill="`#16a34a`">b = (3,6) reachable</text>  
<circle cx="150" cy="100" r="4" fill="`#dc2626`" />  
<text x="158" y="104" font-size="12" fill="`#dc2626`">b = (3,5) not reachable</text>  
</svg>

#### Abstract: the invariant rule

For any matrix $A$ and target $b$:

1. $Ax = b$ is solvable **exactly when $b$ is a combination of the columns of $A$**, because $Ax$ is a combination of the columns with weights $x_1, \dots, x_n$.
2. If it is solvable, the full solution set is **one particular solution plus anything from the null space**.

Fact 2 holds because $A(x_p + n) = Ax_p + An = b + 0 = b$ whenever $An = 0$. So the count of solutions is decided by the null space: a null space of only $\{0\}$ gives one solution, and any nonzero null vector gives infinitely many.

---

#### Worked Example 1 (fully explained): row-reducing the flattening machine

We solve $Ax = b$ for general $b = (b_1, b_2)$ with $A = \begin{pmatrix} 1 & 2 \quad  2 & 4 \end{pmatrix}$. Write the **augmented matrix** (the matrix with $b$ attached as an extra column):

$$
\left(\begin{array}{cc|c} 1 & 2 & b_1 \\ 2 & 4 & b_2 \end{array}\right)
$$

**Step 1.** Replace row 2 by row 2 minus 2 times row 1. *Why:* this row operation keeps the same solutions and clears the entry below the first pivot.

$$
\left(\begin{array}{cc|c} 1 & 2 & b_1 \\ 0 & 0 & b_2 - 2b_1 \end{array}\right)
$$

**Step 2.** Read the bottom row: $0 = b_2 - 2b_1$. *Why:* no choice of $x$ can change $0$, so a solution exists only if $b_2 = 2b_1$. That is exactly "$b$ lies on the line $y = 2x$", the column space.

**Step 3.** Count solutions when $b_2 = 2b_1$. Column 2 has no pivot, so $x_2$ is a free variable, say $x_2 = t$. Then $x_1 = b_1 - 2t$.

**Step 4.** Test with $b = (3,6)$. The condition $6 = 2\cdot 3$ holds, so the solutions are $(3 - 2t, t)$, infinitely many. With $b = (3,5)$, the bottom row says $0 = 5 - 6 = -1$, which is impossible, so there are none. This matches the entry prediction.

#### Worked Example 2 (fully explained): the invertible machine

Solve $Bx = (4,7)$ with $B = \begin{pmatrix} 2 & 1 \quad  1 & 3 \end{pmatrix}$.

**Step 1.** Augment, then replace row 2 by row 2 minus $\tfrac12$ row 1:

$$
\left(\begin{array}{cc|c} 2 & 1 & 4 \\ 1 & 3 & 7 \end{array}\right) \to \left(\begin{array}{cc|c} 2 & 1 & 4 \\ 0 & \tfrac52 & 5 \end{array}\right).
$$

*Why:* now both columns have pivots, so there are no free variables and no condition on $b$.

**Step 2.** Back-substitute: $\tfrac52 x_2 = 5$ gives $x_2 = 2$, and $2x_1 + 2 = 4$ gives $x_1 = 1$.

**Step 3.** Check by substitution: $2(1) + 1(2) = 4$ ✓ and $1(1) + 3(2) = 7$ ✓.

**Step 4.** Cross-check with the inverse formula. $B^{-1} = \tfrac15\begin{pmatrix} 3 & -1 \quad  -1 & 2\end{pmatrix}$, and $B^{-1}(4,7) = \tfrac15(12 - 7,\,-4 + 14) = (1,2)$ ✓. The pivots multiply to $2\cdot\tfrac52 = 5 = \det B$, as the triangular shortcut predicts.

---

#### Faded Example A: you do the last steps

Let $C = \begin{pmatrix} 1 & 2 \quad  3 & 4 \end{pmatrix}$ and $b = (5,6)$.

> [!question] Step 1  
> Compute $\det C$. What does it tell you about the number of solutions of $Cx = b'$ for **any** target $b'$?

> [!check]- Answer & Why  
> $\det C = 1\cdot4 - 2\cdot3 = -2 \ne 0$. A nonzero determinant means the columns are independent, so $C$ does not flatten the plane. Every target is reachable, and each one in exactly one way.

> [!question] Step 2  
> Solve $Cx = (5,6)$ and check your answer.

> [!check]- Answer & Why  
> Using $C^{-1} = \tfrac{1}{-2}\begin{pmatrix} 4 & -2 \quad  -3 & 1\end{pmatrix}$:  
> $x = -\tfrac12(20 - 12,\,-15 + 6) = -\tfrac12(8,-9) = (-4,\ \tfrac92)$.  
> Check: $-4 + 2\cdot\tfrac92 = 5$ ✓ and $3(-4) + 4\cdot\tfrac92 = -12 + 18 = 6$ ✓.

#### Faded Example B: a $3\times3$ machine

Let $M = \begin{pmatrix} 1 & 0 & 1 \quad  0 & 1 & 1 \quad  1 & 1 & 2 \end{pmatrix}$. Its columns are $u = (1,0,1)$, $v = (0,1,1)$, $w = (1,1,2)$.

> [!question] Step 1  
> Spot a relationship among $u, v, w$. Use it to predict $\det M$, and name a nonzero vector in the null space.

> [!check]- Answer & Why  
> $w = u + v$, so $u + v - w = 0$ is a zero-combination with nonzero weights. The columns are dependent, so $\det M = 0$. The weights give a null vector, $(1,1,-1)$. Check: $M(1,1,-1) = (1+0-1,\ 0+1-1,\ 1+1-2) = (0,0,0)$ ✓. Cofactor expansion along row 1 agrees: $1(2-1) - 0 + 1(0-1) = 0$.

> [!question] Step 2  
> Row-reduce the augmented matrix $\left(M \mid b\right)$ and state which $b = (b_1,b_2,b_3)$ are reachable.

> [!check]- Answer & Why  
> Row 3 minus row 1 gives $(0,1,1 \mid b_3 - b_1)$. Subtracting row 2 then gives $(0,0,0 \mid b_3 - b_1 - b_2)$. A solution exists only when $b_3 = b_1 + b_2$. That is the plane spanned by $u$ and $v$, the column space.

> [!question] Step 3  
> How many solutions does $Mx = (2,3,5)$ have? And $Mx = (2,3,6)$?

> [!check]- Answer & Why  
> For $(2,3,5)$: $5 = 2 + 3$, so it is reachable, and $x_3$ is free. The solutions are $(2 - t,\ 3 - t,\ t)$, infinitely many. For $(2,3,6)$: $6 \ne 5$, so the bottom row reads $0 = 1$ and there are no solutions.

---

### First-Principles Mechanism & Misconceptions

#### The chain of links, each justified

For a **square** $n \times n$ matrix $A$, these statements stand or fall together:

| # | Statement |
| --- | --- |
| (a) | $\det A \neq 0$ |
| (b) | the columns are independent |
| (c) | the null space contains only $0$ |
| (d) | there are $n$ pivots (no free variables) |
| (e) | every $b$ is reachable (column space is everything, rank $n$) |
| (f) | each $b$ has at most one solution |
| (g) | $A^{-1}$ exists |

```mermaid
flowchart TD
  a["(a) det A is nonzero: the box of columns has area or volume"] <--> b["(b) columns independent"]
  b <--> c["(c) null space is only the zero vector"]
  c <--> d["(d) n pivots, no free variables"]
  d <--> e["(e) every b reachable"]
  c <--> f["(f) at most one solution per b"]
  e --> g["(g) A inverse exists"]
  f --> g
  g --> e
  g --> f
```

**Why each link holds**

- **(a)⇔(b), via area scaling.** The determinant is the signed area (or volume) of the box that the columns span. Dependent columns lie in a line or plane, so the box is flat and its area is zero. Independent columns give a box with real area.
- **(b)⇔(c), via the definition of $Ax$.** $Ax = x_1\,\text{col}_1 + \dots + x_n\,\text{col}_n$. A null-space vector is a list of weights making that combination zero. The zero-combination test says the columns are independent exactly when the only such weights are all zero.
- **(c)⇔(d), via free variables.** A free variable can be chosen at will, which produces a nonzero null vector. With no free variables, every column holds a pivot.
- **(d)⇔(e), via counting.** A square matrix has $n$ rows. If there are $n$ pivots, every row has one, so echelon form has no all-zero row and no leftover "$0 = \text{something}$" condition on $b$. If a zero row exists, it imposes a condition on $b$ (Example 1), so some $b$ are unreachable.
- **(c)⇔(f), via the difference argument.** If $Ax = b$ and $Ay = b$, then $A(x - y) = 0$, so $x - y$ lies in the null space. With only $0$ there, $x = y$. Conversely, a nonzero null vector $n$ gives infinitely many solutions $x + tn$.
- **(e) and (f) ⇔ (g).** Together they say every $b$ has exactly one $x$, and "give me $b$, return that $x$" is an undo rule. It respects addition and scaling: if $Ax = b$ and $Ay = c$, then $A(x+y) = b + c$, and scaling works the same way. So the undo rule is a linear map, which is a matrix, namely $A^{-1}$. Conversely, if $A^{-1}$ exists, then $x = A^{-1}b$ solves the system and is forced.

**Boundary condition: squareness.** The counting step (d)⇔(e) needs rows $=$ columns. Without it, "every $b$ is reachable" and "at most one solution" can come apart (see the non-example below).

#### Misconception refutation

> [!question] Predict  
> A classmate says: "$\det A = 0$ means the system $Ax = b$ is broken, so it never has a solution." Using $A = \begin{pmatrix}1&2\quad 2&4\end{pmatrix}$, find a $b$ that makes the claim false. Then say what a zero determinant really removes.

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** Take $b = (3,6)$, which is $3\times$ column 1. Then $x = (3,0)$ works: $A(3,0) = (3,6)$ ✓. So solutions can exist.  
> **Repair.** A zero determinant takes away two guarantees, not all solutions:
>
> - the guarantee of reachability for every $b$, since the column space shrinks to a line or plane, and
> - the guarantee of uniqueness, since the null space is nonzero.
>
> What survives is a test: $b$ must lie in the column space. If it does, there are infinitely many solutions. If not, there are none. "Never" is never the right word, and "always exactly one" is only right when $\det A \ne 0$.

> [!question] Predict  
> Another student says: "$Ax = 0$ always has the solution $x = 0$, so every matrix has a unique solution to $Ax = 0$." What is wrong?

> [!check]- Answer & Why  
> $x = 0$ is always *a* solution, since $A0 = 0$. The real question is whether it is the *only* one. For the flattening $A$, the vector $(2,-1)$ also gives $A(2,-1) = 0$. "Null space is only $\{0\}$" is a strong condition, and it is equivalent to nonzero $\det A$ for square matrices.

---

### Contrasting Cases

| Case | Matrix and target | $\det$ | Null space | Is $b$ reachable? | Solutions |
| --- | --- | --- | --- | --- | --- |
| 1. Invertible | $B = \begin{pmatrix}2&1\quad 1&3\end{pmatrix}$, $b = (4,7)$ | $5$ | $\{0\}$ | yes, for every $b$ | exactly one: $(1,2)$ |
| 2. Collapse, on target | $A = \begin{pmatrix}1&2\quad 2&4\end{pmatrix}$, $b = (3,6)$ | $0$ | line through $(2,-1)$ | yes (on line $y=2x$) | infinitely many |
| 3. Collapse, off target | same $A$, $b = (3,5)$ | $0$ | line through $(2,-1)$ | no | none |
| 4. 3D collapse | $M$ from Example B, $b = (2,3,5)$ | $0$ | line through $(1,1,-1)$ | yes (plane $b_3 = b_1 + b_2$) | infinitely many |

**What to notice.** Cases 2 and 3 share one matrix and one determinant. They differ only in whether $b$ is on the column space. The determinant alone decides the *guarantees*. The target decides *which* outcome occurs when the guarantees fail.

**Non-example: the equivalence needs a square matrix.** Let $P = \begin{pmatrix}1&0&1\quad 0&1&1\end{pmatrix}$ ($2$ rows, $3$ columns).

- Its first two columns are $(1,0)$ and $(0,1)$, which span the whole plane. So **every** $b$ in 2D is reachable.
- The vector $(1,1,-1)$ gives $P(1,1,-1) = (0,0)$, so the null space is nonzero. Solutions are **never** unique.

Here "every $b$ reachable" is true while "unique solutions" is false. For non-square matrices these separate. Only for square matrices does the count of pivots tie them together. A determinant is not even defined for $P$.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Explain in your own words why a null space of only $\{0\}$ guarantees that $Ax = b$ has *at most one* solution. Then explain why, for a square matrix, it also guarantees that a solution *exists* for every $b$.

> [!check]- Answer & Why  
> **At most one:** if $x$ and $y$ both solve $Ax = b$, then $A(x - y) = b - b = 0$. So $x - y$ is in the null space. If that space is $\{0\}$, then $x = y$.  
> **Existence:** no nonzero null vector means no free variables, so all $n$ columns have pivots. A square matrix has only $n$ rows, so every row has a pivot. No row reduces to $0 = (\text{condition on } b)$, which means no target is blocked.

> [!question] Discrimination  
> For $b = (1,2)$, say how many solutions $Mx = b$ has for each matrix, without solving fully:  
> (i) $M_1 = \begin{pmatrix}3&1\quad 6&2\end{pmatrix}$ (ii) $M_2 = \begin{pmatrix}0&1\quad 1&0\end{pmatrix}$ (iii) $M_3 = \begin{pmatrix}2&0\quad 0&5\end{pmatrix}$  
> Also: how many solutions does $M_1 x = (1,3)$ have?

> [!check]- Answer & Why  
> (i) $\det M_1 = 6 - 6 = 0$. The columns $(3,6)$ and $(1,2)$ both lie on $y = 2x$, and $b = (1,2)$ is on that line, so there are **infinitely many** solutions: $x_2 = 1 - 3x_1$.  
> (ii) $\det M_2 = -1 \ne 0$, so there is **exactly one**: $M_2 x = (x_2, x_1)$, so $x = (2,1)$.  
> (iii) $\det M_3 = 10 \ne 0$, so there is **exactly one**: $x = (\tfrac12, \tfrac25)$.  
> For $M_1$ with $b = (1,3)$: $3 \ne 2\cdot 1$, so $b$ is off the line, and there are **none**.

> [!question] Novel transfer  
> Let $A_k = \begin{pmatrix}1&2\quad 3&k\end{pmatrix}$.  
> (a) For which $k$ is $A_k$ invertible?  
> (b) For the bad value of $k$, which targets $b = (b_1,b_2)$ are reachable, and how many solutions does each have?

> [!check]- Answer & Why  
> (a) $\det A_k = k - 6$, so $A_k$ is invertible exactly when $k \ne 6$.  
> (b) For $k = 6$, row 2 minus $3\times$ row 1 gives $(0,\ 0 \mid b_2 - 3b_1)$. A solution exists only if $b_2 = 3b_1$, which is the line through the column $(1,3)$. On that line there is a free variable, so there are infinitely many solutions. Off it there are none. This is the same structure as Example 1, with a different line.

> [!question] Spiral link  
> The unit square (corners $(0,0)$, $(1,0)$, $(0,1)$, $(1,1)$) is sent by $A = \begin{pmatrix}1&2\quad 2&4\end{pmatrix}$ to a shape. What is the shape, what is its area, and how does this single picture connect the zero determinant, the zero-combination test, and the unreachable targets?

> [!check]- Answer & Why  
> The square goes to the parallelogram spanned by the columns $(1,2)$ and $(2,4)$. Since $(2,4) = 2(1,2)$, that parallelogram is a **segment on the line $y = 2x$**, with area $0 = \det A$ (area scaling, ch05.it01).  
> Dependence shows up as a zero-combination: $2\cdot\text{col}_1 - \text{col}_2 = 0$ with nonzero weights, so $(2,-1)$ is in the null space (ch05.it04, ch02.it02).  
> All outputs sit on one line, so any $b$ off that line is unreachable. The three ideas are one fact seen three ways.

---

### Retention Anchors

**Lean primitives**

- $Ax = b$ asks: *is $b$ a combination of the columns of $A$?* (reachability)
- The solutions are one particular solution $+$ the null space.
- For a square matrix, these are equivalent: $\det \ne 0$, independent columns, null space $=\{0\}$, $n$ pivots, every $b$ reachable, unique solutions, and an inverse exists.

**Causal edges**

- Flat box $\Rightarrow$ zero area $\Rightarrow$ $\det = 0$; independent columns $\Rightarrow$ a box with real area.
- A null vector is a zero-combination of the columns, so it exists exactly when the columns are dependent.
- No free variable $\Rightarrow$ $n$ pivots $\Rightarrow$ a pivot in every row (squareness) $\Rightarrow$ no condition on $b$ $\Rightarrow$ every $b$ reachable.
- Two solutions differ by a null vector, so a null space of $\{0\}$ means at most one solution.
- Unique solution plus guaranteed existence $\Rightarrow$ an undo rule, which is the inverse matrix.

**Refuted misconceptions**

- ✗ "$\det A = 0$ means $Ax = b$ never has a solution." ✓ It means no *guarantee*: solutions exist only for $b$ in the column space, and then there are infinitely many.
- ✗ "$Ax = 0$ always has a unique solution because $x = 0$ works." ✓ $x = 0$ always works, but the question is whether it is the only one.
- ✗ "The equivalence list holds for any matrix." ✓ It needs square shape; a $2\times3$ matrix reaches everything yet never gives unique solutions.

## Chapter 5 Synthesis: Undoing and Collapsing: Determinants, Inverses, and Systems

This chapter has one story told six ways. A matrix moves space around. Either the move keeps all information (the box keeps its area, the columns stay independent, nothing is lost) or it **collapses** something (the area goes to zero, a null vector appears, and different inputs share an output). Determinants, inverses, elimination, null space, column space, and rank are different ways of asking *which of those two cases are we in?*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Matrix A moves space<br/>(columns = where basis arrows land)"] --> B["Unit square becomes a parallelogram"]
    B --> C["det = signed area scale factor<br/>(3x3: volume scale factor)"]
    C --> D{"det = 0?"}
    D -->|"No: box has real area"| E["Columns independent<br/>Null space = only 0"]
    D -->|"Yes: box is flat"| F["Columns dependent<br/>A nonzero null vector exists"]
    E --> G["n pivots, no free variables<br/>(Gaussian elimination)"]
    G --> H["Every b reachable<br/>Unique solution to Ax = b"]
    H --> I["Undo rule exists:<br/>inverse A^-1, with A^-1 A = I"]
    F --> J["Fewer than n pivots,<br/>free variables appear"]
    J --> K["rank + nullity = number of columns<br/>Column space is smaller than whole space"]
    K --> L["Ax = b: solvable only if b is in the column space.<br/>If solvable, particular solution + null space (infinitely many)"]
    L --> M["Different inputs share an output,<br/>so no inverse"]
    N["Elimination: row operations<br/>never change the solution set"] -.->|"the tool used to find pivots, free variables, inverses of big matrices"| G
    N -.-> J
```

### Side-by-Side Discrimination Table

| Question you are facing | Tool A | Tool B | How to choose | Failure mode |
| --- | --- | --- | --- | --- |
| **"Is this motion reversible?"** | Determinant: $\det\neq0$? | Pivot count: are there $n$ pivots? | $2\times2$ or a visibly structured $3\times3$: use the determinant. Large or messy matrix: eliminate and count pivots. | Concluding "negative determinant means not invertible." A negative sign is only a flip; **only zero** blocks the undo. |
| **"Find $A^{-1}$"** | Swap-negate-divide formula | Gaussian elimination on $[A\mid I]$ | The formula works for **$2\times2$ only**. Anything larger needs elimination. | Taking the reciprocal of each entry, or using the $2\times2$ recipe on a $3\times3$. Always check that $A^{-1}A=I$. |
| **"Solve $Ax=b$"** | Multiply by $A^{-1}$ | Row-reduce the augmented matrix $[A\mid b]$ | If $A^{-1}$ is already known, multiply. Otherwise eliminate, which also handles non-square or singular $A$. | Using $A^{-1}$ when $\det A=0$ (it does not exist). Forgetting to apply operations to the right-hand side. |
| **"What does $A$ reach?" vs. "What does $A$ crush?"** | Column space (outputs $Av$) | Null space (inputs with $Av=\mathbf0$) | Reachability of $b$ is a column-space question. Uniqueness of solutions is a null-space question. | Mixing up where vectors live: a null vector is an *input*, so $(1,2)$ is not a null vector just because $A(1,2)$ looks interesting. |
| **"How many solutions?"** | Contradiction row ($0=\text{nonzero}$) | Free variables (pivot-less columns) | Check for a contradiction **first**. If none, count free variables: none means unique, some means infinitely many. | Treating $0=0$ as "no solution", or treating the column right of the bar as a free variable. |
| **"Compute a $3\times3$ determinant"** | Spot a shortcut (dependent column, triangular shape) | Cofactor expansion down the column with the most zeros | Look for shortcuts first. Otherwise expand along the zero-richest column. | Forgetting the checkerboard of position signs, or assuming $\det(2A)=2\det A$ (for $3\times3$ it scales by $2^3$). |
| **"Combine matrices"** | $\det(AB)$: determinants multiply, since scalings compose | $\det(A+B)$: no rule | Composing motions multiplies the scale factors; adding matrices does not combine areas. | Assuming $\det(A+B)=\det A+\det B$. |

### Interleaved Practice Set

> [!question] **Problem 1: Sketch, sign, solve**  
> Let $A=\begin{pmatrix}2&1\quad 4&2\end{pmatrix}$ and $b=\begin{pmatrix}3\quad 6\end{pmatrix}$.  
> (a) Without computing, sketch the columns. What do you expect the determinant to be?  
> (b) Confirm by computing it.  
> (c) Does $Ax=b$ have a solution? If so, how many?  
> (d) Your friend says "$\det A=0$, so $Ax=b$ has no solution." What is wrong with that?

> [!check]- Answer & Why  
> (a) The second column $(1,2)$ is half of the first column $(2,4)$, so both columns lie on one line. The box is flat, so expect $\det=0$.  
> (b) $\det A=2\cdot2-1\cdot4=0$. ✓  
> (c) Row-reduce $[A\mid b]$: $R_2\to R_2-2R_1$ gives $\begin{pmatrix}2&1&\mid&3\quad 0&0&\mid&0\end{pmatrix}$. The bottom row is $0=0$, harmless, so there is no contradiction. There is one pivot and one free variable, so there are **infinitely many** solutions: $2x_1+x_2=3$. Here $b=(3,6)$ is a multiple of the column $(2,4)$, so it lies in the column space.  
> (d) Zero determinant means there is no *guarantee* of a solution, not that none exists. Solutions exist exactly when $b$ is in the column space, and then there are infinitely many. If $b$ had been, say, $(3,7)$, the bottom row would read $0=1$ and there would be no solution.

> [!question] **Problem 2: Count the pieces**  
> A $3\times4$ matrix $A$ row-reduces to a form with **2 pivots**.  
> (a) What are its rank and nullity?  
> (b) Is $Ax=b$ solvable for every $b$ in $\mathbb R^3$?  
> (c) If $Ax=b$ is solvable for some $b$, can the solution be unique?  
> (d) Which matrix columns should you use as a basis for the column space: the original pivot columns or the reduced ones?

> [!check]- Answer & Why  
> (a) Rank = number of pivots = 2. Nullity = number of free variables = $4-2=2$. This matches rank + nullity = number of columns = 4.  
> (b) No. The column space has dimension 2 but $\mathbb R^3$ has dimension 3, so some $b$ are unreachable. There is a zero row in the reduced form, which puts a condition on $b$.  
> (c) No. With 2 free variables, any solution can be shifted by any null vector (a 2-dimensional family), so solutions come in infinite families.  
> (d) The **original** pivot columns. Row operations keep the null space but change the column space, so the reduced columns do not describe what $A$ can actually reach.

> [!question] **Problem 3: Undo it, or explain why you can't**  
> (a) Find $B^{-1}$ for $B=\begin{pmatrix}3&1\quad 5&2\end{pmatrix}$ and verify it.  
> (b) Use $B^{-1}$ to solve $Bx=\begin{pmatrix}1\quad 3\end{pmatrix}$.  
> (c) The matrix $C=\begin{pmatrix}1&2\quad 3&6\end{pmatrix}$ sends both $(2,0)$ and $(0,1)$ to the same output. Show this, and explain what it means for $C^{-1}$.

> [!check]- Answer & Why  
> (a) $\det B=3\cdot2-1\cdot5=1$. Swap the diagonal, negate the off-diagonal, divide by 1: $B^{-1}=\begin{pmatrix}2&-1\quad -5&3\end{pmatrix}$. Check: $B^{-1}B=\begin{pmatrix}2\cdot3-1\cdot5 & 2\cdot1-1\cdot2\quad  -5\cdot3+3\cdot5 & -5\cdot1+3\cdot2\end{pmatrix}=\begin{pmatrix}1&0\quad 0&1\end{pmatrix}$ ✓  
> (b) $x=B^{-1}\begin{pmatrix}1\quad 3\end{pmatrix}=\begin{pmatrix}2-3\quad -5+9\end{pmatrix}=\begin{pmatrix}-1\quad 4\end{pmatrix}$. Check in the original: $3(-1)+1(4)=1$ ✓ and $5(-1)+2(4)=3$ ✓.  
> (c) $C(2,0)=(2,6)$ and $C(0,1)=(2,6)$. Same output from different inputs, so no rule can recover which input was used. Consistent with $\det C=1\cdot6-2\cdot3=0$: the transformation collapses the plane onto a line, so $C^{-1}$ does not exist.

> [!question] **Problem 4: Volume, flips, and scaling**  
> Let $M$ be a $3\times3$ matrix with $\det M=-4$.  
> (a) What does $M$ do to volumes, and what does the sign tell you?  
> (b) What is $\det$ of the matrix you get by swapping two columns of $M$?  
> (c) A classmate says "$\det(2M)=-8$." Do you agree?  
> (d) Does $M$ have an inverse? How many pivots does it have, and what is its null space?

> [!check]- Answer & Why  
> (a) Volumes are scaled by $|{-4}|=4$. The negative sign means space is mirrored (orientation flipped), but nothing is flattened.  
> (b) Swapping two columns flips the sign: $\det=+4$.  
> (c) No. Doubling a $3\times3$ matrix doubles all three columns, scaling volume by $2\times2\times2=8$, so $\det(2M)=8\cdot(-4)=-32$. The classmate applied the rule "multiply the determinant by 2", which is wrong.  
> (d) Yes. A nonzero determinant (negative is fine) means $M$ is invertible, so it has 3 pivots, no free variables, and null space $=\{\mathbf 0\}$. Every $b$ is reachable and solutions are unique.

### Novel Transfer Challenge

> [!question] **The Mixing Station**  
> A lab has three stock solutions. Each liter of Stock 1, Stock 2, and Stock 3 contains the following amounts (in grams) of ingredients X, Y, Z:
>
|  | Stock 1 | Stock 2 | Stock 3 |
| --- | --- | --- | --- |
| X | 1 | 2 | 3 |
| Y | 0 | 1 | 1 |
| Z | 2 | 1 | $k$ |
>
> A chemist mixes $s_1,s_2,s_3$ liters to hit a target recipe $b=(x,y,z)$ grams, so the mixing is $Ax=b$ with the columns above.
>
> (a) For which value(s) of $k$ is the mixing process **not** guaranteed to hit every target recipe?  
> (b) For that $k$, the chemist wants the target $b=(3,1,4)$. Is it reachable? If so, describe all the ways to make it.  
> (c) For a *different* $k$ (say $k=0$), explain without further computation why every recipe is reachable by exactly one mixture, and what the "undo rule" represents physically.  
> (d) The chemist adds a fourth stock so the table becomes $3\times4$. Can the equivalence list ("unique solutions, every $b$ reachable, ...") still hold? Why or why not?

> [!check]- Answer & Why  
> **(a)** Guarantees fail exactly when $\det A=0$. Expand down column 1 (entries $1,0,2$; the zero helps):  
> $\det A = 1\cdot\det\begin{pmatrix}1&1\quad 1&k\end{pmatrix} - 0 + 2\cdot\det\begin{pmatrix}2&3\quad 1&1\end{pmatrix}$  
> $=(k-1)+2(2-3)=k-1-2=k-3$.  
> So $\det A=0$ exactly when $k=3$. For $k=3$, Stock 3 $=(3,1,3)$ is Stock 1 $+$ Stock 2 $=(1,0,2)+(2,1,1)=(3,1,3)$. ✓ The third column is built from the others: the columns are dependent, the box is flat.
>
> **(b)** With $k=3$, reachable targets are exactly the combinations of Stocks 1 and 2 (the column space, a plane). Is $(3,1,4)$ in it? Solve $s_1(1,0,2)+s_2(2,1,1)=(3,1,4)$: the Y row gives $s_2=1$; the X row gives $s_1+2=3$, so $s_1=1$; the Z row gives $2+1=3\neq4$. **Contradiction**, so $(3,1,4)$ is **not reachable**.  
> (If the target were reachable, e.g. $(3,1,3)$, the answer would be one particular mixture plus any multiple of the null vector $(1,1,-1)$, which says "1 L of Stock 1 plus 1 L of Stock 2 minus 1 L of Stock 3 gives nothing". Infinitely many mixtures would work, though negative amounts would be physically impossible.)
>
> **(c)** For $k=0$, $\det A=-3\neq0$ (negative is fine: orientation flipped, nothing lost). Nonzero determinant means independent columns, 3 pivots, no free variables, a pivot in every row, so no condition on $b$: every recipe is reachable, and since the null space is $\{\mathbf 0\}$, any two mixtures giving the same recipe would differ by a null vector, so there is exactly one. The inverse matrix $A^{-1}$ is the undo rule: feed it a desired recipe and it returns the unique volumes of each stock to pour. (Physical caveat: the answer might require negative liters, which the math allows but the lab cannot.)
>
> **(d)** No. The equivalence list needs a **square** matrix. A $3\times4$ matrix has at most 3 pivots, so there is at least 1 free variable (rank + nullity = 4). If it has 3 pivots, every $b$ is reachable, but solutions are never unique: there is always a null vector to add. Reachability and uniqueness cannot both hold, so "the list" breaks apart.


# Eigenvalues and Eigenvectors

## Directions That Do Not Turn

## Directions That Do Not Turn

### Advance Organizer

**Where this fits.** In Chapters 3 to 5 you learned to read a matrix as a motion of the plane and to ask when that motion can be undone. Most arrows turn when a matrix acts on them. This chapter asks the opposite question: **are there arrows that do not turn?**

**The problem it solves.** A motion such as a stretch, a flip, or a squash can look complicated as a grid of numbers. If you can find the lines it leaves in place, you can describe the whole motion with one stretch factor per line. The later units use this to make hard computations easy.

**Refreshers.** From *A Gallery of Motions* (ch03.it03): scalings, reflections, projections, shears, and rotations are each a matrix, and its columns are where the standard unit vectors $\mathbf{e}_1=(1,0)$ and $\mathbf{e}_2=(0,1)$ land. From *When Can a Motion Be Undone?* (ch05.it06): a motion that squashes some nonzero arrow onto the origin cannot be undone, because that arrow's original is lost.

**New words, introduced in this unit:**

| Term | Plain meaning (made precise below) |
| --- | --- |
| **eigenvector** | a *nonzero* arrow that the matrix sends onto its own line through the origin |
| **eigenvalue** | the stretch factor that goes with that arrow (it can be negative or zero) |

("Eigen" is German for "own" or "characteristic": the matrix's own special directions.)

> [!question] Entry Prediction  
> The matrix $S=\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$ stretches the horizontal direction by 3 and the vertical direction by 2. Without computing, guess: when $S$ acts on each of the arrows $(1,0)$, $(0,1)$, and $(1,1)$, which one ends up pointing in a *different direction* than it started?
>
> > [!check]- Answer & Why  
> > Only $(1,1)$ changes direction. It is the sum of a horizontal piece and a vertical piece, and those pieces are stretched by *different* amounts (3 and 2), so the result tilts. $(1,0)$ and $(0,1)$ each have only one piece, so they are stretched evenly and keep their direction. You will confirm the arithmetic next.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (scalings)

Apply $S$ to three arrows. Each output is a combination of the columns $(3,0)$ and $(0,2)$:

- $S\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}3\quad 0\end{pmatrix}$. This is the same arrow, 3 times as long, on the same line.
- $S\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad 2\end{pmatrix}$. It is on the same line, 2 times as long.
- $S\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}3\quad 2\end{pmatrix}$. The slope changed from 1 to $\tfrac23$, so the arrow left its line.

**Why this happens (causal rationale).** $S$ stretches the whole horizontal axis by 3 and the whole vertical axis by 2. An arrow lying *on* an axis only feels one stretch, so it stays on its line. An arrow between the axes feels two different stretches at once and gets bent.

#### Stage 2: Representational (the three surprising motions)

The picture shows one preserved arrow (solid) and where its image lands (dashed) for three motions. Notice that the image always lies on the same line through the origin as the original.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" role="img" aria-label="Three motions: scaling stretches an arrow by 3, reflection flips an arrow to the opposite side by factor negative 1, projection collapses an arrow to the origin by factor 0 (svg_diagram)">  
 <title>Preserved lines and stretch factors (svg_diagram)</title>  
 <g stroke="#888" stroke-width="1">  
 <line x1="10" y1="100" x2="190" y2="100" /><line x1="100" y1="10" x2="100" y2="190" />  
 <line x1="210" y1="100" x2="390" y2="100" /><line x1="300" y1="10" x2="300" y2="190" />  
 <line x1="410" y1="100" x2="590" y2="100" /><line x1="500" y1="10" x2="500" y2="190" />  
 </g>  
 <g stroke="`#d9822b`" stroke-width="3" stroke-dasharray="6 4">  
 <line x1="100" y1="100" x2="175" y2="100" />  
 <line x1="300" y1="100" x2="300" y2="125" />  
 </g>  
 <g stroke="`#2b6cd9`" stroke-width="3">  
 <line x1="100" y1="100" x2="125" y2="100" />  
 <line x1="300" y1="100" x2="300" y2="75" />  
 <line x1="500" y1="100" x2="500" y2="75" />  
 </g>  
 <circle cx="500" cy="100" r="5" fill="`#d9822b`" />  
 <g font-family="sans-serif" font-size="13" fill="currentColor" text-anchor="middle">  
 <text x="100" y="30">Scaling (x-stretch 3)</text>  
 <text x="100" y="208">arrow (1,0) → (3,0): λ = 3</text>  
 <text x="300" y="30">Reflection in x-axis</text>  
 <text x="300" y="208">arrow (0,1) → (0,−1): λ = −1</text>  
 <text x="500" y="30">Projection onto x-axis</text>  
 <text x="500" y="208">arrow (0,1) → origin: λ = 0</text>  
 </g>  
</svg>

#### Stage 3: Abstract (the definition)

> **Definition.** Let $A$ be a matrix. A **nonzero** arrow $\mathbf{v}$ is an **eigenvector** of $A$ if $A\mathbf{v}$ lies on the same line through the origin as $\mathbf{v}$. That is, there is a number $\lambda$ with
>
> $$
> A\mathbf{v}=\lambda\,\mathbf{v}.
> $$
>
> The number $\lambda$ (the Greek letter lambda, just a placeholder name for a number) is the **eigenvalue** belonging to $\mathbf{v}$. It is the stretch factor along that preserved line.

Read $\lambda$ like this:

| Value of $\lambda$ | What the motion does to the arrow |
| --- | --- |
| $\lambda>1$ | stretches it, same direction |
| $0<\lambda<1$ | shrinks it, same direction |
| $\lambda=1$ | leaves it exactly in place |
| $\lambda<0$ | flips it through the origin onto the *opposite* side of the same line, and stretches or shrinks by $\lvert\lambda\rvert$ |
| $\lambda=0$ | squashes it onto the origin |

### Worked Examples

#### Worked Example A: reflection (a negative stretch factor)

$R=\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ reflects the plane in the $x$-axis. Find its preserved lines and stretch factors.

1. **Look at the picture first.** A mirror along the $x$-axis leaves points *on* the mirror alone and swaps each point above with the one below. Guess two candidate directions: along the mirror and across it.
2. **Test $(1,0)$.** $R\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}1\quad 0\end{pmatrix}=1\cdot\begin{pmatrix}1\quad 0\end{pmatrix}$. It is preserved, so $\lambda=1$. This arrow is the only kind that is "completely unchanged".
3. **Test $(0,1)$.** $R\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad -1\end{pmatrix}=-1\cdot\begin{pmatrix}0\quad 1\end{pmatrix}$. The image is on the same line, pointing the opposite way, so $\lambda=-1$.
4. **Why the second counts.** The definition asks only that the image stay on the *line* through the origin, not that it point the same way. A flip stays on the line.
5. **Sanity check with a third arrow.** $R\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}1\quad -1\end{pmatrix}$, which is on a different line (slope 1 became slope $-1$), so $(1,1)$ is *not* an eigenvector.

#### Worked Example B: projection (a zero stretch factor)

$P=\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ casts every arrow's shadow onto the $x$-axis.

1. **Picture.** Anything on the $x$-axis is its own shadow. Anything on the $y$-axis has a shadow of length zero, namely the origin.
2. **Test $(1,0)$.** $P\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}1\quad 0\end{pmatrix}$, so $\lambda=1$.
3. **Test $(0,1)$.** $P\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad 0\end{pmatrix}=0\cdot\begin{pmatrix}0\quad 1\end{pmatrix}$, so $\lambda=0$.
4. **Interpret.** The arrow $(0,1)$ *is* an eigenvector, because it is nonzero and the equation $P\mathbf{v}=\lambda\mathbf{v}$ holds with $\lambda=0$. An eigenvalue of 0 means "this nonzero arrow gets squashed to the origin". This is the same collapse you met when a motion could not be undone.

### First-Principles Mechanism & Misconceptions

**The mechanism in one sentence.** For most arrows, the matrix pushes the pieces along different columns by different amounts, which bends the arrow. An eigenvector is an arrow whose pieces are all pushed by *the same* factor, so it only slides along its own line.

The decision procedure for any candidate arrow:

```mermaid
flowchart TD
    A["Pick a candidate arrow v"] --> B{"Is v the zero vector?"}
    B -->|yes| X["Never an eigenvector"]
    B -->|no| C["Compute Av by columns"]
    C --> D{"Is Av a multiple of v?<br/>(same line through origin)"}
    D -->|no| Y["Not an eigenvector"]
    D -->|yes| E["v is an eigenvector;<br/>the multiplier is the eigenvalue λ"]
```

#### Misconception 1: "An eigenvector is always left completely unchanged."

> [!question] Predict  
> In Worked Example A, the arrow $(0,1)$ was sent to $(0,-1)$. Is $(0,1)$ an eigenvector? In Example B, $(0,1)$ was sent to $(0,0)$. Is that one an eigenvector too?
>
> > [!check]- Refute & Repair  
> > **Refute.** Yes to both. Neither arrow is left unchanged. One is flipped and one is crushed. The definition requires only that the image lie on the same line through the origin as the original arrow.
> >
> > **Repair.** "Unchanged" is only the special case $\lambda=1$. In general the matrix may stretch ($\lambda>1$), shrink ($0<\lambda<1$), flip ($\lambda<0$), or crush ($\lambda=0$) the arrow. What is *preserved* is the line, not the arrow.

#### Misconception 2: "The zero vector counts as an eigenvector."

> [!question] Predict  
> For *any* matrix $A$, compute $A\begin{pmatrix}0\quad 0\end{pmatrix}$. Because the answer is a multiple of $\begin{pmatrix}0\quad 0\end{pmatrix}$, should $\begin{pmatrix}0\quad 0\end{pmatrix}$ be an eigenvector?
>
> > [!check]- Refute & Repair  
> > **Refute.** No. $A\mathbf{0}=\mathbf{0}$ for every matrix, so $A\mathbf{0}=\lambda\mathbf{0}$ holds for *every* number $\lambda$ at once. If $\mathbf{0}$ counted, every number would be an eigenvalue of every matrix, and the idea would say nothing about the motion. The zero vector also has no direction, so it cannot point along a preserved line.
> >
> > **Repair.** The word *nonzero* in the definition is essential. Be careful to keep apart two different things: an **eigenvector** must be nonzero, but an **eigenvalue** may be zero (as in Example B).

#### Boundary condition

Some motions have no preserved line at all. A quarter-turn rotation $\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ sends $(1,0)$ to $(0,1)$, and every arrow turns by 90°, so none stays on its own line. Eigenvectors are a *property of the motion*, and some motions simply do not have them.

### Faded Examples (Worked to Unassisted)

> [!question] Faded Example 1: projection onto the $y$-axis  
> $Q=\begin{pmatrix}0&0\quad 0&1\end{pmatrix}$ casts shadows onto the $y$-axis. Step 1 is done for you: the arrows to test are $(1,0)$ and $(0,1)$, one along the mirror line and one across it. **Complete the rest:** compute $Q\mathbf{v}$ for each, and state each eigenvalue.
>
> > [!check]- Answer & Why  
> > $Q\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}0\quad 0\end{pmatrix}=0\cdot\begin{pmatrix}1\quad 0\end{pmatrix}$, so $\lambda=0$. $Q\begin{pmatrix}0\quad 1\end{pmatrix}=\begin{pmatrix}0\quad 1\end{pmatrix}$, so $\lambda=1$. This is Example B with the axes swapped: the arrow lying on the target line is kept, and the arrow perpendicular to it is crushed.

> [!question] Faded Example 2: a diagonal mirror  
> $M=\begin{pmatrix}0&1\quad 1&0\end{pmatrix}$ reflects the plane in the line $y=x$. Step 1 (picture): points on the line $y=x$ should stay put, and the arrow perpendicular to it, $(1,-1)$, should be swapped to the opposite side. **Complete the rest:** test $(1,1)$ and $(1,-1)$, and state each eigenvalue.
>
> > [!check]- Answer & Why  
> > $M\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}1\quad 1\end{pmatrix}$, so $\lambda=1$. $M\begin{pmatrix}1\quad -1\end{pmatrix}=\begin{pmatrix}-1\quad 1\end{pmatrix}=-1\cdot\begin{pmatrix}1\quad -1\end{pmatrix}$, so $\lambda=-1$. The picture predicted both answers before any arithmetic: a mirror keeps the arrows along it ($\lambda=1$) and flips the arrows across it ($\lambda=-1$). This works for a mirror in any direction, not just along an axis.

> [!question] Faded Example 3: unassisted  
> Let $B=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$. Decide whether $(1,1)$, $(1,-1)$, and $(1,0)$ are eigenvectors. If they are, give the eigenvalue.
>
> > [!check]- Answer & Why  
> > $B\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}3\quad 3\end{pmatrix}=3\begin{pmatrix}1\quad 1\end{pmatrix}$, so eigenvector with $\lambda=3$. $B\begin{pmatrix}1\quad -1\end{pmatrix}=\begin{pmatrix}1\quad -1\end{pmatrix}$, so eigenvector with $\lambda=1$. $B\begin{pmatrix}1\quad 0\end{pmatrix}=\begin{pmatrix}2\quad 1\end{pmatrix}$, and $(2,1)$ is not a multiple of $(1,0)$ because its second component is nonzero, so this is not an eigenvector. Each test asks only whether *both* components of the output are scaled by the same number.

### Contrasting Cases

| Motion | Matrix | Preserved lines and factors | Notable feature |
| --- | --- | --- | --- |
| Scaling | $\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$ | $x$-axis: $\lambda=3$; $y$-axis: $\lambda=2$ | two different positive stretches |
| Reflection | $\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$ | $x$-axis: $\lambda=1$; $y$-axis: $\lambda=-1$ | **negative** factor: flip along the line |
| Projection | $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$ | $x$-axis: $\lambda=1$; $y$-axis: $\lambda=0$ | **zero** factor: collapse to the origin |
| Shear | $\begin{pmatrix}1&1\quad 0&1\end{pmatrix}$ | $x$-axis only: $\lambda=1$ | $(0,1)\mapsto(1,1)$ leaves its line, so only one preserved line |
| **Non-example:** 90° rotation | $\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$ | none | every arrow turns |

What separates the first four from the last is not whether the motion is "big" or "small". It is whether some line through the origin is sent onto itself. The shear shows that a motion can move almost everything and still preserve one line.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the definition of eigenvector and eigenvalue in your own words, including what must be true of the arrow. Then explain why $\mathbf{0}$ is excluded.
>
> > [!check]- Answer & Why  
> > A *nonzero* arrow $\mathbf{v}$ is an eigenvector of $A$ if $A\mathbf{v}=\lambda\mathbf{v}$ for some number $\lambda$, meaning $A\mathbf{v}$ stays on the line through the origin containing $\mathbf{v}$. The number $\lambda$ is the eigenvalue, the stretch factor along that line. $\mathbf{0}$ is excluded because $A\mathbf{0}=\lambda\mathbf{0}$ holds for every $\lambda$, so it would give no information about the motion.

> [!question] 2. Discrimination  
> For each case, say whether the arrow is an eigenvector of the given matrix, and if so give $\lambda$: (a) $(0,5)$ for the reflection $\begin{pmatrix}1&0\quad 0&-1\end{pmatrix}$; (b) $(0,0)$ for the projection $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$; (c) $(1,1)$ for $\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$; (d) $(0,1)$ for the projection $\begin{pmatrix}1&0\quad 0&0\end{pmatrix}$.
>
> > [!check]- Answer & Why  
> > (a) Yes. $(0,5)\mapsto(0,-5)=-1\cdot(0,5)$, so $\lambda=-1$. It lies on the $y$-axis, which is flipped along itself. (b) No. It is the zero vector, which is never an eigenvector. (c) No. $(1,1)\mapsto(3,2)$ leaves its line. (d) Yes. $(0,1)\mapsto(0,0)=0\cdot(0,1)$, so $\lambda=0$. The arrow is nonzero, so it qualifies even though it is crushed.

> [!question] 3. Novel transfer  
> The matrix $T=\begin{pmatrix}-2&0\quad 0&\tfrac12\end{pmatrix}$ stretches the $x$-direction by $-2$ and the $y$-direction by $\tfrac12$. Without a long computation, name two eigenvectors with their eigenvalues. Then describe in words what $T$ does to the arrow $(1,0)$ and to the arrow $(0,4)$.
>
> > [!check]- Answer & Why  
> > $(1,0)$ with $\lambda=-2$ and $(0,1)$ with $\lambda=\tfrac12$, read off from the columns because each column is a multiple of its own standard vector. $T(1,0)=(-2,0)$: the arrow flips to the other side of the origin and becomes twice as long. $T(0,4)=(0,2)$: the arrow stays on the $y$-axis and shrinks to half its length.

> [!question] 4. Spiral link (span and the gallery of motions)  
> Let $S=\begin{pmatrix}3&0\quad 0&2\end{pmatrix}$ again. Write $(2,5)$ as a linear combination of $\mathbf{e}_1$ and $\mathbf{e}_2$, then use the eigenvalues to find $S(2,5)$ *without* multiplying the matrix by the arrow. Why does this work?
>
> > [!check]- Answer & Why  
> > $(2,5)=2\mathbf{e}_1+5\mathbf{e}_2$. Since $S\mathbf{e}_1=3\mathbf{e}_1$ and $S\mathbf{e}_2=2\mathbf{e}_2$, linearity gives $S(2,5)=2\cdot3\,\mathbf{e}_1+5\cdot2\,\mathbf{e}_2=(6,10)$. It works because each piece of the combination lies on a preserved line and is only stretched, so the combination is rebuilt from the stretched pieces. Each preserved line is also the span of one eigenvector.

### Retention Anchors

- **Primitives.** Eigenvector: a *nonzero* arrow with $A\mathbf{v}=\lambda\mathbf{v}$. Eigenvalue: the number $\lambda$, the stretch factor along that preserved line.
- **Causal edge.** An arrow stays on its line exactly when all its pieces are scaled by the *same* factor. A scaling or reflection along the axes does this for arrows on the axes, and bends everything else.
- **Reading $\lambda$.** $\lambda>1$ stretches, $0<\lambda<1$ shrinks, $\lambda=1$ leaves the arrow in place, $\lambda<0$ flips it to the opposite side of the line, and $\lambda=0$ crushes it to the origin.
- **Refuted:** "Eigenvectors are unchanged." (Only $\lambda=1$ leaves them unchanged. In general only the *line* is kept.)
- **Refuted:** "$\mathbf{0}$ is an eigenvector." (It satisfies the equation for every $\lambda$ and has no direction. Eigenvectors are nonzero, though eigenvalues may be zero.)
- **Boundary.** Some motions, such as a 90° rotation, have no preserved line, so they have no eigenvectors.

## Deriving the Characteristic Equation

## Deriving the Characteristic Equation

### Advance Organizer

**Where you are:** Chapter 6 of 8, second unit. You know what an eigenvector is. Now you will find the eigenvalues of a given matrix.

**The problem:** The equation $A\mathbf v=\lambda\mathbf v$ has two unknowns, the vector $\mathbf v$ and the number $\lambda$ (read "lambda"). This unit removes $\mathbf v$, so you can solve for $\lambda$ first.

**What you will reuse:**

- **Eigenvectors:** an eigenvector is a **nonzero** vector with $A\mathbf v=\lambda\mathbf v$, and $\lambda$ is its eigenvalue.
- **Identity matrix:** $I$ leaves every vector unchanged ($I\mathbf v=\mathbf v$), and matrices add, subtract and scale entry by entry.
- **Undoing a motion:** a square matrix can be undone (is invertible) exactly when its determinant is not zero.
- **Quadratic equations:** you can solve them by factoring or with the quadratic formula.

> [!question] Entry Prediction  
> A matrix $M$ sends some **nonzero** vector $\mathbf v$ to the zero vector $\mathbf 0$. Predict whether $\det M$ is zero or nonzero. Why?

> [!check]- Answer & Why  
> $\det M=0$. Every matrix sends $\mathbf 0$ to $\mathbf 0$. If $M$ also sends a nonzero $\mathbf v$ to $\mathbf 0$, two different inputs share one output. No "undo" matrix could know which input to return, so $M$ is not invertible, and its determinant is zero.

### Concrete-to-Abstract Model

#### A grounded case: measure the gap

Take

$$
A=\begin{bmatrix}4&1\\2&3\end{bmatrix}
$$

For a chosen number $\lambda$, compare two arrows: where $A$ sends $\mathbf v$, and where plain scaling by $\lambda$ sends it. The **gap** between them is $A\mathbf v-\lambda\mathbf v$. You want a nonzero $\mathbf v$ whose gap is zero.

The matrix that produces this gap is $A-\lambda I$ (justified below). It subtracts $\lambda$ from the diagonal entries only. Try some values:

| $\lambda$ | $A-\lambda I$ | $\det(A-\lambda I)$ | Can a nonzero $\mathbf v$ have zero gap? |
| --- | --- | --- | --- |
| $1$ | $\begin{bmatrix}3&1\quad 2&2\end{bmatrix}$ | $4$ | No |
| $2$ | $\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$ | $0$ | **Yes** |
| $3$ | $\begin{bmatrix}1&1\quad 2&0\end{bmatrix}$ | $-2$ | No |
| $5$ | $\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$ | $0$ | **Yes** |

#### The picture: collapse makes it possible

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 280" width="100%" style="max-width:500px" role="img" aria-label="Unit square under A minus lambda I for lambda 1 and lambda 2 (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Area versus collapse under A − λI (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.5">  
<line x1="25" y1="220" x2="220" y2="220" /><line x1="40" y1="235" x2="40" y2="45" />  
<line x1="285" y1="220" x2="480" y2="220" /><line x1="300" y1="235" x2="300" y2="45" />  
</g>  
<polygon points="40,220 160,140 200,60 80,140" fill="`#3b82f6`" fill-opacity="0.25" stroke="`#3b82f6`" />  
<g stroke-width="3" fill="none">  
<line x1="40" y1="220" x2="160" y2="140" stroke="`#3b82f6`" />  
<line x1="40" y1="220" x2="80" y2="140" stroke="`#f97316`" />  
<line x1="300" y1="220" x2="420" y2="100" stroke="`#888888`" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="300" y1="220" x2="380" y2="140" stroke="`#3b82f6`" stroke-width="6" />  
<line x1="300" y1="220" x2="340" y2="180" stroke="`#f97316`" stroke-width="3" />  
</g>  
<circle cx="160" cy="140" r="5" fill="`#3b82f6`" /><circle cx="80" cy="140" r="5" fill="`#f97316`" />  
<circle cx="380" cy="140" r="5" fill="`#3b82f6`" /><circle cx="340" cy="180" r="5" fill="`#f97316`" />  
<g fill="currentColor">  
<text x="40" y="25">λ = 1: area remains (det = 4)</text>  
<text x="285" y="25">λ = 2: collapse (det = 0)</text>  
<text x="165" y="150">(3, 2)</text><text x="48" y="132">(1, 2)</text>  
<text x="388" y="148">(2, 2)</text><text x="348" y="192">(1, 1)</text>  
<text x="40" y="265">Blue: first column. Orange: second. (svg_diagram)</text>  
</g>  
</svg>

At $\lambda=2$, the two columns lie on one line, and the square is flattened. The first column is twice the second, so $1(\text{column }1)-2(\text{column }2)=\mathbf 0$. A nonzero input really is sent to $\mathbf 0$.

#### The invariant: derive it for any square matrix

| Step | Statement | Why it is allowed |
| --- | --- | --- |
| 1 | $A\mathbf v=\lambda\mathbf v,\ \mathbf v\neq\mathbf 0$ | Definition of an eigenvector |
| 2 | $A\mathbf v-\lambda\mathbf v=\mathbf 0$ | Subtract $\lambda\mathbf v$ from both sides |
| 3 | $A\mathbf v-(\lambda I)\mathbf v=\mathbf 0$ | $\lambda\mathbf v=\lambda(I\mathbf v)=(\lambda I)\mathbf v$ |
| 4 | $(A-\lambda I)\mathbf v=\mathbf 0$ | Distributivity: factor out $\mathbf v$ on the right |
| 5 | $A-\lambda I$ is not invertible | See below |
| 6 | $\det(A-\lambda I)=0$ | Not invertible means zero determinant |

**Why step 5 holds:** suppose $A-\lambda I$ had an inverse. Applying it to both sides of step 4 would give $\mathbf v=\mathbf 0$. That contradicts $\mathbf v\neq\mathbf 0$.

**Why it also works backwards:** if $\det(A-\lambda I)=0$, the columns of $A-\lambda I$ are linearly dependent. So some combination of them, with weights not all zero, gives $\mathbf 0$. Those weights form a nonzero $\mathbf v$ with $(A-\lambda I)\mathbf v=\mathbf 0$, which means $A\mathbf v=\lambda\mathbf v$.

Therefore:

$$
\lambda \text{ is an eigenvalue of } A \iff \det(A-\lambda I)=0
$$

The symbol $\iff$ means each side guarantees the other.

#### Two names

A **polynomial** is a sum of terms made of numbers times whole-number powers of a variable, such as $\lambda^2-7\lambda+10$.

- The expression $\det(A-\lambda I)$ is the **characteristic polynomial** of $A$.
- The equation $\det(A-\lambda I)=0$ is the **characteristic equation**. Its solutions are the eigenvalues.

For a $2\times2$ matrix:

$$
\det\begin{bmatrix}a-\lambda&b\\c&d-\lambda\end{bmatrix}=(a-\lambda)(d-\lambda)-bc
$$

The product $(a-\lambda)(d-\lambda)$ contains $\lambda^2$, so you get a quadratic. For the matrix $A$ above:

$$
(4-\lambda)(3-\lambda)-2=\lambda^2-7\lambda+10=(\lambda-2)(\lambda-5)
$$

The solutions are $\lambda=2$ and $\lambda=5$, matching the two collapses in the table.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Find the eigenvalues of $B=\begin{bmatrix}1&2\quad 3&2\end{bmatrix}$.

| Step | Work | Reason |
| --- | --- | --- |
| Subtract on the diagonal | $B-\lambda I=\begin{bmatrix}1-\lambda&2\quad 3&2-\lambda\end{bmatrix}$ | $\lambda I$ has zeros off the diagonal |
| Take the determinant | $(1-\lambda)(2-\lambda)-(2)(3)=0$ | A collapse is required |
| Expand | $2-3\lambda+\lambda^2-6=0$ | Distributive property |
| Combine like terms | $\lambda^2-3\lambda-4=0$ | Standard quadratic form |
| Factor | $(\lambda-4)(\lambda+1)=0$ | Product $-4$, sum $-3$ |
| Solve | $\lambda=4$ or $\lambda=-1$ | Zero-product property |

**Self-check:** substitute each value back into the matrix.

- $B-4I=\begin{bmatrix}-3&2\quad 3&-2\end{bmatrix}$ has determinant $6-6=0$.
- $B-(-1)I=\begin{bmatrix}2&2\quad 3&3\end{bmatrix}$ has determinant $6-6=0$.

#### Faded example 1: finish the calculation

> [!question] Complete the steps  
> For $C=\begin{bmatrix}5&2\quad 2&2\end{bmatrix}$, the setup is $(5-\lambda)(2-\lambda)-4=0$. Expand, solve, and check one answer.

> [!check]- Answer & Why  
> Expanding gives $10-7\lambda+\lambda^2-4=0$, so $\lambda^2-7\lambda+6=0$.
>
> Factoring gives $(\lambda-1)(\lambda-6)=0$, so $\lambda=1$ or $\lambda=6$.
>
> Check $\lambda=1$: $C-I=\begin{bmatrix}4&2\quad 2&1\end{bmatrix}$, with determinant $4-4=0$. The collapse confirms that $1$ is an eigenvalue.

#### Faded example 2: set it up yourself

> [!question] Find both eigenvalues  
> $D=\begin{bmatrix}2&1\quad 1&1\end{bmatrix}$. Choose a method for solving the quadratic.

> [!check]- Answer & Why  
> $\det(D-\lambda I)=(2-\lambda)(1-\lambda)-1=\lambda^2-3\lambda+1$.
>
> This does not factor with whole numbers, so use the quadratic formula. The discriminant is $(-3)^2-4(1)(1)=5$, giving
>
> $$
> \lambda=\frac{3+\sqrt5}{2}\quad\text{or}\quad\lambda=\frac{3-\sqrt5}{2}
> $$
>
> Eigenvalues do not have to be whole numbers. The characteristic equation still finds them.

#### Misconception repair: "$A\mathbf v-\lambda\mathbf v=(A-\lambda)\mathbf v$"

[Inference] This is a tempting slip because it looks like ordinary factoring. However, $A-\lambda$ asks you to subtract a single number from a $2\times2$ matrix. Matrix subtraction needs two matrices of the same shape, so the expression is undefined.

> [!question] Test the tempting repair  
> Someone reads $A-2$ as "subtract $2$ from **every** entry." Using $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$ and $\mathbf v=(1,0)$, compare that result with the true value of $A\mathbf v-2\mathbf v$.

> [!check]- Answer & Why  
> The true value is $A\mathbf v-2\mathbf v=(4,2)-(2,0)=(2,2)$.
>
> Subtracting from every entry gives $\begin{bmatrix}2&-1\quad 0&1\end{bmatrix}\mathbf v=(2,0)$, which is **wrong**.
>
> The correct matrix is $A-2I=\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$, and it gives $(2,2)$.
>
> Scaling by $2$ is the matrix $2I=\begin{bmatrix}2&0\quad 0&2\end{bmatrix}$. Its off-diagonal zeros leave those entries of $A$ unchanged.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without calculating, explain why an eigenvalue must make $\det(A-\lambda I)$ zero. Say where $\mathbf v\neq\mathbf 0$ is used.

> [!check]- Answer & Why  
> Rewrite $A\mathbf v=\lambda\mathbf v$ as $(A-\lambda I)\mathbf v=\mathbf 0$. Because $\mathbf v\neq\mathbf 0$, the matrix $A-\lambda I$ sends a nonzero input to the same place as the zero input. That cannot be undone, so its determinant is zero.
>
> Without the nonzero condition there is no conclusion: $(A-\lambda I)\mathbf 0=\mathbf 0$ is true for every $\lambda$.

> [!question] 2. Work in reverse  
> Find $k$ so that $E=\begin{bmatrix}k&2\quad 3&1\end{bmatrix}$ has $4$ as an eigenvalue.

> [!check]- Answer & Why  
> The number $4$ is an eigenvalue exactly when $\det(E-4I)=0$:
>
> $$
> \det\begin{bmatrix}k-4&2\\3&-3\end{bmatrix}=-3(k-4)-6=6-3k=0
> $$
>
> So $k=2$. Here $\lambda$ was known and a matrix entry was unknown, but the collapse condition is the same.

> [!question] 3. Connect to undoing  
> A $2\times2$ matrix $F$ cannot be undone. Name one eigenvalue it must have, and justify it.

> [!check]- Answer & Why  
> It must have the eigenvalue $0$. Since $F$ is not invertible, $\det F=0$. Also $F-0I=F$, so $\det(F-0I)=0$. This means some nonzero $\mathbf v$ satisfies $F\mathbf v=0\mathbf v=\mathbf 0$.

### Retention Anchors

**Core primitives**

- $A\mathbf v=\lambda\mathbf v$ with $\mathbf v\neq\mathbf 0$
- $A-\lambda I$: subtract $\lambda$ from the diagonal entries only
- Characteristic polynomial: $\det(A-\lambda I)$
- Characteristic equation: $\det(A-\lambda I)=0$

**Causal chain**

Zero gap for a nonzero vector → $(A-\lambda I)\mathbf v=\mathbf 0$ → not invertible → determinant zero → solve for $\lambda$

**Boundary conditions**

- $A$ must be square, so that $A-\lambda I$ is defined for the equation $A\mathbf v=\lambda\mathbf v$.
- The vector $\mathbf v$ cannot be zero, but the number $\lambda$ can be zero.
- Set $\det(A-\lambda I)$ to zero, not $\det A$.
- Solving the characteristic equation gives eigenvalues. Finding the matching eigenvectors comes in the next unit.

## Finding Eigenvectors

## Finding Eigenvectors

### Advance Organizer

**Goal.** Given a 2×2 matrix $A$ and one of its eigenvalues $\lambda$, find *every* eigenvector that belongs to $\lambda$. Then check each one with $A\mathbf{v} = \lambda\mathbf{v}$.

**What you already have.**

- From the last unit, the eigenvalues are the roots of $\det(A - \lambda I) = 0$. That condition is what lets $(A - \lambda I)\mathbf{v} = \mathbf{0}$ have a nonzero solution.
- From the unit on rank, the **null space** of a matrix $M$ is the set of all vectors $\mathbf{v}$ with $M\mathbf{v} = \mathbf{0}$. It is found by row-reducing, and a column without a pivot gives a free variable.

**When to use this procedure.** Use it whenever you hold a matrix and a number $\lambda$ you believe is one of its eigenvalues, and you want the vectors that $A$ merely stretches, flips, or flattens to zero instead of turning.

**New ideas in this unit (three).**

1. The *null space of $A - \lambda I$*, which is where eigenvectors live.
2. The *eigenspace*, the name for that whole collection.
3. *Freedom of scale*, the fact that one eigenvector always comes with many.

> [!question] Entry Prediction  
> Take $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$, which has eigenvalue $\lambda = 5$. Substituting $\lambda = 5$ into $(A - \lambda I)\mathbf{v} = \mathbf{0}$ gives two equations in two unknowns $x, y$:
>
> $$
> -x + y = 0, \qquad 2x - 2y = 0
> $$
>
> A pair of equations with two unknowns usually has exactly one solution. Predict how many solutions this pair has, and what they look like.
>
> > [!check]- Answer & Why  
> > Infinitely many. The second equation is $-2$ times the first, so it carries no new information. Both equations say the same thing, $y = x$. Every vector $(t, t)$ solves them, which is a whole line through the origin.
> >
> > The usual "two equations, two unknowns, one answer" expectation only holds when the equations are independent. Here $\lambda = 5$ was chosen so that $\det(A - 5I) = 0$, and a zero determinant means the rows depend on each other. The dependence is not an accident or an error. It is exactly what makes a nonzero eigenvector possible.

### Conceptual Why + Worked Example

**Why the steps work.** An eigenvector satisfies $A\mathbf{v} = \lambda\mathbf{v}$. Moving everything to one side gives $(A - \lambda I)\mathbf{v} = \mathbf{0}$. So **the eigenvectors for $\lambda$ are exactly the nonzero vectors in the null space of $A - \lambda I$.** Finding them is a null-space computation, the same Gaussian elimination you already know, applied to the matrix $A - \lambda I$.

The procedure has five moves:

```mermaid
flowchart TD
  A["Start: eigenvalue lambda of A"] --> B["Build A minus lambda I<br/>subtract lambda from the diagonal only"]
  B --> C["Row-reduce A minus lambda I<br/>expect a row of zeros"]
  C --> D{"Free variable<br/>present?"}
  D -- "yes" --> E["Set free variable = t<br/>solve for the others"]
  D -- "no: two pivots" --> F["Only v = 0 solves it<br/>lambda or arithmetic is wrong"]
  E --> G["Write v = t times a direction<br/>pick any nonzero t"]
  G --> H["Check: A v equals lambda v"]
```

**Worked example.** Find all eigenvectors of $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$.

**Step 0: eigenvalues (from the last unit).**

$$
\det(A - \lambda I) = (4-\lambda)(3-\lambda) - (1)(2) = \lambda^2 - 7\lambda + 10 = (\lambda - 5)(\lambda - 2).
$$

So $\lambda = 5$ and $\lambda = 2$. We handle each one separately, because each has its own $A - \lambda I$ and its own null space.

**Step 1: case $\lambda = 5$. Build $A - 5I$.** Subtract 5 from the diagonal entries only, since $I$ has zeros off the diagonal:

$$
A - 5I = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix}.
$$

**Step 2: row-reduce.** Replace $R_2$ with $R_2 + 2R_1$:

$$
\begin{pmatrix} -1 & 1 \\ 0 & 0 \end{pmatrix}.
$$

The zero row is the dependence from the entry prediction. There is one pivot (the $x$ column) and one free variable ($y$).

**Step 3: solve.** The remaining equation is $-x + y = 0$. Let the free variable be $y = t$. Then $x = t$, so

$$
\mathbf{v} = t\begin{pmatrix} 1 \\ 1 \end{pmatrix}.
$$

**Step 4: choose a member.** Taking $t = 1$ gives $\mathbf{v} = (1, 1)$.

**Step 5: check by substitution.**

$$
A\begin{pmatrix}1\\1\end{pmatrix} = \begin{pmatrix}4+1\\2+3\end{pmatrix} = \begin{pmatrix}5\\5\end{pmatrix} = 5\begin{pmatrix}1\\1\end{pmatrix}. \checkmark
$$

Try $t = 3$ as well: $A(3,3) = (15, 15) = 5\,(3,3)$. ✓

### Worked Example, Second Eigenvalue, and the Picture

**Case $\lambda = 2$.**

$$
A - 2I = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \xrightarrow{R_2 - R_1} \begin{pmatrix} 2 & 1 \\ 0 & 0 \end{pmatrix}.
$$

The one remaining equation is $2x + y = 0$, so $y = -2x$. This time the free variable is $x$, since its column has no pivot. Setting $x = t$ gives

$$
\mathbf{v} = t\begin{pmatrix} 1 \\ -2 \end{pmatrix}.
$$

Check with $t = 1$:

$$
A\begin{pmatrix}1\\-2\end{pmatrix} = \begin{pmatrix}4-2\\2-6\end{pmatrix} = \begin{pmatrix}2\\-4\end{pmatrix} = 2\begin{pmatrix}1\\-2\end{pmatrix}. \checkmark
$$

**The picture.** Each eigenvalue picks out one line through the origin. $A$ moves every vector on a line along that same line, scaling it by that line's $\lambda$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 310" role="img" aria-labelledby="eig-title" style="max-width:360px;width:100%;height:auto">  
 <title id="eig-title">Two eigenspaces of A, each a line through the origin (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="1" opacity="0.45">  
 <line x1="20" y1="170" x2="285" y2="170" />  
 <line x1="100" y1="305" x2="100" y2="8" />  
 </g>  
 <line x1="25" y1="245" x2="250" y2="20" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,4" />  
 <line x1="50" y1="70" x2="162" y2="295" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2,3" />  
 <g stroke="currentColor" stroke-width="2.5" fill="none" marker-end="url(#arr)">  
 <line x1="100" y1="170" x2="123" y2="147" />  
 <line x1="100" y1="170" x2="123" y2="218" />  
 </g>  
 <g stroke="currentColor" stroke-width="1.5" fill="none" marker-end="url(#arr)" opacity="0.7">  
 <line x1="127" y1="143" x2="223" y2="47" />  
 <line x1="127" y1="222" x2="148" y2="266" />  
 </g>  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="128" y="132">v = (1,1)</text>  
 <text x="207" y="38">Av = (5,5)</text>  
 <text x="60" y="235">w = (1,−2)</text>  
 <text x="153" y="285">Aw = (2,−4)</text>  
 <text x="200" y="110">eigenspace of 5</text>  
 <text x="30" y="62">eigenspace of 2</text>  
 <text x="104" y="184">0</text>  
 </g>  
</svg>

Both $\mathbf{v}$ and $A\mathbf{v}$ sit on the same line, and so do $\mathbf{w}$ and $A\mathbf{w}$. The matrix never knocks either vector off its line.

### Three New Ideas, Named

| Idea | Plain meaning | In our example |
| --- | --- | --- |
| **Null space of $A - \lambda I$** | All vectors $\mathbf{v}$ with $(A-\lambda I)\mathbf{v} = \mathbf{0}$ | For $\lambda = 5$: all $(t,t)$ |
| **Eigenspace** | The null space of $A - \lambda I$, viewed as "everything $A$ treats as a pure $\lambda$-stretch." It includes $\mathbf{0}$, but $\mathbf{0}$ is never called an eigenvector. | The line $y = x$ for $\lambda = 5$; the line $y = -2x$ for $\lambda = 2$ |
| **Freedom of scale** | If $\mathbf{v}$ is an eigenvector for $\lambda$, so is $c\mathbf{v}$ for every nonzero number $c$ | $(1,1)$, $(3,3)$, $(-2,-2)$ all work for 5 |

**Why freedom of scale is guaranteed.** Suppose $A\mathbf{v} = \lambda\mathbf{v}$ and $c$ is any number. By linearity of the transformation, $A(c\mathbf{v}) = c\,(A\mathbf{v}) = c\,(\lambda\mathbf{v}) = \lambda\,(c\mathbf{v})$. So $c\mathbf{v}$ is again stretched by exactly $\lambda$. This is a general argument with symbols, so no single test number can contradict it.

**Refuting a tempting belief.** It is easy to say "each eigenvalue has exactly one eigenvector." The example above is a counterexample, since $\lambda = 5$ owns $(1,1)$, $(3,3)$, $(-2,-2)$, and infinitely more. The accurate statement for these 2×2 examples is that each eigenvalue owns one **line** of eigenvectors. Any nonzero vector on that line is a correct answer, and the standard way to present it is the formula $t\,(\text{direction})$ together with one chosen member.

### Faded Example

Let $A = \begin{pmatrix} 3 & 2 \quad  1 & 2 \end{pmatrix}$. Part of the solution is done for you.

**Done:** $\det(A - \lambda I) = (3-\lambda)(2-\lambda) - 2 = \lambda^2 - 5\lambda + 4$.

> [!question] Fill in the missing steps  
> **(a)** Factor the polynomial to find the two eigenvalues.
>
> **(b)** For the larger eigenvalue, write $A - \lambda I$, row-reduce it, name the free variable, and write the eigenvectors as $t\,(\ldots)$.
>
> **(c)** Do the same for the smaller eigenvalue.
>
> **(d)** Check one vector from each eigenspace with $A\mathbf{v} = \lambda\mathbf{v}$.
>
> > [!check]- Answer & Why  
> > **(a)** $\lambda^2 - 5\lambda + 4 = (\lambda - 4)(\lambda - 1)$, so $\lambda = 4$ and $\lambda = 1$.
> >
> > **(b)** $\lambda = 4$:
> >
> > $$
> > A - 4I = \begin{pmatrix} -1 & 2 \\ 1 & -2 \end{pmatrix} \xrightarrow{R_2 + R_1} \begin{pmatrix} -1 & 2 \\ 0 & 0 \end{pmatrix}.
> > $$
> >
> > The zero row confirms $\lambda = 4$ is a true eigenvalue. The equation $-x + 2y = 0$ gives $x = 2y$. The $y$ column has no pivot, so $y = t$ is free and $\mathbf{v} = t\,(2, 1)$.
> >
> > **(c)** $\lambda = 1$:
> >
> > $$
> > A - I = \begin{pmatrix} 2 & 2 \\ 1 & 1 \end{pmatrix} \xrightarrow{R_1 - 2R_2} \begin{pmatrix} 0 & 0 \\ 1 & 1 \end{pmatrix}.
> > $$
> >
> > The equation $x + y = 0$ gives $y = -x$. With $x = t$ free, $\mathbf{v} = t\,(1, -1)$.
> >
> > **(d)** $A(2,1) = (6+2,\ 2+2) = (8, 4) = 4\,(2,1)$ ✓. $A(1,-1) = (3-2,\ 1-2) = (1,-1) = 1\cdot(1,-1)$ ✓.
> >
> > Notice that each reduction produced a row of zeros. That is your built-in alarm: no zero row means something upstream is wrong.

### Boundary Conditions & Failure Modes

**1. Two pivots means a wrong $\lambda$.** If row reduction of $A - \lambda I$ leaves two pivots, the only solution is $\mathbf{v} = \mathbf{0}$. That cannot be an eigenvector, so either the eigenvalue or an arithmetic step is wrong. Recheck $\det(A-\lambda I)$ and the subtraction on the diagonal.

**2. The zero vector is not an eigenvector.** $\mathbf{0}$ solves $(A-\lambda I)\mathbf{v}=\mathbf{0}$ for every $\lambda$, which is why the definition demands a *nonzero* vector. Always choose $t \neq 0$ for your final answer.

**3. Subtract $\lambda$ from the diagonal only.** Writing $A - \lambda$ and subtracting from every entry is a common slip. Only $\lambda I$ is subtracted, which touches just the diagonal.

**4. The free variable is not always $y$.** Consider $B = \begin{pmatrix} 3 & 1 \quad  0 & 2 \end{pmatrix}$ with $\lambda = 3$:

$$
B - 3I = \begin{pmatrix} 0 & 1 \\ 0 & -1 \end{pmatrix} \longrightarrow y = 0, \text{ with } x \text{ free}.
$$

The eigenvectors are $t\,(1, 0)$. A learner who always "sets $y = t$" would wrongly conclude $x = 0$ and then have only the zero vector. Look at which column lacks a pivot.

**5. One chosen vector is a sample, not "the" eigenvector.** Answers like $(1,1)$ and $(2,2)$ are both correct for the same eigenvalue. Different-looking answers can describe the same eigenspace, so compare directions, not raw numbers.

**6. Different eigenvalues give different lines.** Do not reuse a vector across eigenvalues. In our worked example $(1,1)$ is stretched by 5 and $(1,-2)$ by 2, and neither works for the other eigenvalue. Check: $A(1,1) = (5,5) \neq 2\,(1,1)$.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> Let $A = \begin{pmatrix} 5 & -2 \quad  1 & 2 \end{pmatrix}$. Find both eigenvalues, then for each one find all eigenvectors in the form $t\,(\ldots)$, and verify one vector from each with $A\mathbf{v} = \lambda\mathbf{v}$.
>
> > [!check]- Answer & Why  
> > **Eigenvalues.** $\det(A-\lambda I) = (5-\lambda)(2-\lambda) - (-2)(1) = \lambda^2 - 7\lambda + 12 = (\lambda - 3)(\lambda - 4)$, so $\lambda = 3, 4$.
> >
> > **$\lambda = 4$.** $A - 4I = \begin{pmatrix} 1 & -2 \quad  1 & -2 \end{pmatrix} \to \begin{pmatrix} 1 & -2 \quad  0 & 0 \end{pmatrix}$. Then $x = 2y$, so $\mathbf{v} = t\,(2, 1)$. Check: $A(2,1) = (10-2,\ 2+2) = (8,4) = 4\,(2,1)$ ✓.
> >
> > **$\lambda = 3$.** $A - 3I = \begin{pmatrix} 2 & -2 \quad  1 & -1 \end{pmatrix} \to \begin{pmatrix} 1 & -1 \quad  0 & 0 \end{pmatrix}$. Then $x = y$, so $\mathbf{v} = t\,(1, 1)$. Check: $A(1,1) = (3, 3) = 3\,(1,1)$ ✓.
> >
> > Each reduction gave a zero row, one free variable, and one line of eigenvectors, as the procedure predicts.

> [!question] Problem 2 (transfer)  
> Let $M = \begin{pmatrix} 2 & 4 \quad  1 & 2 \end{pmatrix}$.
>
> **(a)** Find its eigenvalues and all eigenvectors for each. One eigenvalue is zero, so ask what $A - \lambda I$ becomes when $\lambda = 0$.
>
> **(b)** A classmate says: "For the nonzero eigenvalue, $(2,1)$ is the eigenvector, so $(6,3)$ must be wrong because it is a different vector." Decide who is right and defend it with a symbolic argument.
>
> > [!check]- Answer & Why  
> > **(a)** $\det(M - \lambda I) = (2-\lambda)^2 - 4 = \lambda^2 - 4\lambda = \lambda(\lambda - 4)$, so $\lambda = 0$ and $\lambda = 4$.
> >
> > For $\lambda = 0$, $M - 0\cdot I = M$ itself, so the eigenspace is the ordinary null space of $M$: $\begin{pmatrix} 2 & 4 \quad  1 & 2 \end{pmatrix} \to \begin{pmatrix} 1 & 2 \quad  0 & 0 \end{pmatrix}$, giving $x = -2y$ and $\mathbf{v} = t\,(-2, 1)$. Check: $M(-2,1) = (-4+4,\ -2+2) = (0,0) = 0\cdot(-2,1)$ ✓. The vector is sent to zero, which is allowed, because the *vector* must be nonzero but the *eigenvalue* may be zero.
> >
> > For $\lambda = 4$: $M - 4I = \begin{pmatrix} -2 & 4 \quad  1 & -2 \end{pmatrix} \to \begin{pmatrix} 1 & -2 \quad  0 & 0 \end{pmatrix}$, so $x = 2y$ and $\mathbf{v} = t\,(2,1)$. Check: $M(2,1) = (8, 4) = 4\,(2,1)$ ✓.
> >
> > **(b)** The classmate is wrong. $(6,3) = 3\,(2,1)$, and by freedom of scale $M(3\mathbf{v}) = 3M\mathbf{v} = 3\cdot 4\mathbf{v} = 4\,(3\mathbf{v})$. Direct check: $M(6,3) = (12+12,\ 6+6)$ would be wrong arithmetic. The correct computation is $M(6,3) = (12+12,\ 6+6)$ only if the entries were $2\cdot6+4\cdot3 = 24$ and $1\cdot 6 + 2\cdot 3 = 12$, so $M(6,3) = (24, 12) = 4\,(6,3)$ ✓. Both $(2,1)$ and $(6,3)$ lie on the same eigenspace line.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| "Find the eigenvectors for $\lambda$" | Build $A - \lambda I$ and find its null space |
| A zero row after elimination | Good sign: a free variable is coming |
| No zero row (two pivots) | Stop: recheck $\lambda$ and the diagonal subtraction |
| A final answer is needed | Give $t\,(\text{direction})$ plus one nonzero example |
| Any candidate vector | Test it: $A\mathbf{v}$ must equal $\lambda\mathbf{v}$ |

**Invariants (always true)**

- Eigenvectors for $\lambda$ = nonzero vectors in the null space of $A - \lambda I$.
- Scaling an eigenvector by any nonzero $c$ gives another eigenvector with the same $\lambda$, because $A(c\mathbf{v}) = \lambda(c\mathbf{v})$.
- Each eigenvalue in these 2×2 examples owns one line of eigenvectors, and different eigenvalues own different lines.
- $\mathbf{0}$ is in every eigenspace but is never an eigenvector.

**Common error traps**

- Believing "one eigenvalue, one eigenvector." The truth is one eigenvalue, one line of eigenvectors.
- Subtracting $\lambda$ from every entry instead of only the diagonal.
- Always taking $y$ as the free variable instead of finding the column with no pivot.
- Reporting $\mathbf{v} = \mathbf{0}$ as the answer.
- Skipping the substitution check, which catches every one of the slips above.

The next unit gives you faster ways to sanity-check the eigenvalues you feed into this procedure.

## Trace and Determinant Checks

## Trace and Determinant Checks

### Advance Organizer

**Where you are.** Chapter 6, Unit 44 of 53. In Unit 42 (ch06.it02) you rewrote $A\mathbf{v} = \lambda\mathbf{v}$ as $(A - \lambda I)\mathbf{v} = \mathbf{0}$. You then reasoned that a nonzero $\mathbf{v}$ can exist only if $\det(A - \lambda I) = 0$. That equation is the **characteristic equation**, and its left side is the **characteristic polynomial**.

**What you already have.**

- From ch00.it08: the quadratic formula $x = \dfrac{-B \pm \sqrt{B^2 - 4C}}{2}$ for $x^2 + Bx + C = 0$, and the discriminant $B^2 - 4C$.
- From ch05.it01: $\det A$ is the factor by which $A$ scales area, and its sign records whether orientation flips.

**What problem this unit solves.** Solving the characteristic equation has many places to slip: a sign in $-bc$, a factoring mistake, or a dropped minus in the quadratic formula. Two fast checks catch most of these. Both come straight out of the characteristic polynomial:

| Check | Statement (2×2) | Catches |
| --- | --- | --- |
| Sum check | $\lambda_1 + \lambda_2 = a + d$ (the **trace**) | sign flips, wrong roots |
| Product check | $\lambda_1 \lambda_2 = ad - bc$ (the **determinant**) | the "diagonal entries" guess, wrong constants |

**Scope (stated default).** Every matrix in this unit is 2×2 and has two *different* real eigenvalues. Unit 45 (ch06.it05) looks at what happens when that setup breaks.

---

> [!question] Entry Prediction  
> The matrix $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$ has eigenvalues $5$ and $2$.  
> Without computing anything new, predict:  
> (a) Which simple combination of the four entries $4, 1, 2, 3$ equals $5 + 2 = 7$?  
> (b) Which combination equals $5 \cdot 2 = 10$?  
> (c) A classmate says "the eigenvalues are just $4$ and $3$, the numbers on the diagonal." Is that right?

> [!check]- Answer & Why  
> (a) $4 + 3 = 7$. You add the two entries running from top-left to bottom-right.  
> (b) $4\cdot 3 - 1\cdot 2 = 10$. This is exactly $\det A$.  
> (c) No. The eigenvalues are $5$ and $2$, not $4$ and $3$. Notice that $4$ and $3$ still *add* to $7$, which is why the guess looks plausible. However, $4\cdot 3 = 12 \neq 10$. The off-diagonal entries $1$ and $2$ change the product, so they change the eigenvalues. The rest of the unit explains why (a) and (b) are not coincidences.

---

### Concrete-to-Abstract Model

#### Stage 1 — Concrete: one matrix, one picture

**New term: main diagonal.** In a square matrix, the main diagonal is the run of entries from top-left to bottom-right. Those are the entries with the same row and column index: $a_{11}, a_{22}$.

**New term: trace.** The **trace** of a square matrix is the sum of its main-diagonal entries. It is written $\operatorname{tr}(A)$. For $A = \begin{pmatrix} a & b \quad  c & d \end{pmatrix}$:

$$
\operatorname{tr}(A) = a + d.
$$

Take $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$ again. Finding the null spaces of $A - 5I$ and $A - 2I$ gives eigen-directions $\mathbf{v}_1 = (1,1)$ and $\mathbf{v}_2 = (1,-2)$. The matrix stretches $\mathbf{v}_1$ by $5$ and $\mathbf{v}_2$ by $2$:

$$
A\mathbf{v}_1 = (4+1,\ 2+3) = (5,5) = 5\mathbf{v}_1, \qquad A\mathbf{v}_2 = (4-2,\ 2-6) = (2,-4) = 2\mathbf{v}_2.
$$

Now look at the parallelogram built on $\mathbf{v}_1$ and $\mathbf{v}_2$:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 255" role="img" aria-labelledby="eigparTitle">  
<title id="eigparTitle">(svg_diagram) Parallelogram on the eigen-directions is stretched by 5 along one side and 2 along the other, so its area multiplies by 10, which equals det A</title>  
<line x1="20" y1="150" x2="360" y2="150" stroke="currentColor" stroke-width="1" />  
<line x1="100" y1="10" x2="100" y2="245" stroke="currentColor" stroke-width="1" />  
<polygon points="100,150 200,50 240,130 140,230" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,3" />  
<polygon points="100,150 120,130 140,170 120,190" fill="currentColor" fill-opacity="0.35" stroke="currentColor" stroke-width="1.5" />  
<text x="104" y="124" font-size="11" fill="currentColor">v₁ = (1, 1)</text>  
<text x="84" y="205" font-size="11" fill="currentColor">v₂ = (1, −2)</text>  
<text x="205" y="48" font-size="11" fill="currentColor">Av₁ = (5, 5) = 5v₁</text>  
<text x="148" y="242" font-size="11" fill="currentColor">Av₂ = (2, −4) = 2v₂</text>  
<text x="215" y="185" font-size="11" fill="currentColor">original area 3</text>  
<text x="215" y="200" font-size="11" fill="currentColor">image area 30</text>  
<text x="215" y="215" font-size="11" fill="currentColor">factor 10 = 5 · 2 = det A</text>  
</svg>

The original parallelogram has area $|1\cdot(-2) - 1\cdot 1| = 3$. One side is stretched by $5$ and the other by $2$, so the area grows by $5 \cdot 2 = 10$. From ch05.it01, the area scale factor of *any* region under $A$ is $\det A = 4\cdot3 - 1\cdot2 = 10$. **The geometry forces the product of the stretches to equal the determinant.**

The sum is harder to see in a picture. Here is one reading of $a + d$. Column 1 is where $\mathbf{e}_1$ lands, and its first entry $a$ is how much of $\mathbf{e}_1$'s own direction survives. Likewise, $d$ is how much of $\mathbf{e}_2$'s own direction survives. Algebra will show that this total equals $\lambda_1 + \lambda_2$.

#### Stage 2 — Representational: the derivation chain

```mermaid
flowchart TD
    A["A = [a b ; c d]"] --> B["det(A − λI) = (a − λ)(d − λ) − bc"]
    B --> C["Expand: λ² − (a + d)λ + (ad − bc)<br/>name T = a + d, Δ = ad − bc<br/>so p(λ) = λ² − Tλ + Δ"]
    C --> D["Quadratic formula with B = −T, C = Δ<br/>λ = (T ± √D) / 2, where D = T² − 4Δ"]
    D --> E["ADD the two roots<br/>the ±√D parts cancel<br/>λ₁ + λ₂ = T = trace"]
    D --> F["MULTIPLY the two roots<br/>(T + √D)(T − √D) / 4 = (T² − D) / 4<br/>λ₁ λ₂ = Δ = det A"]
```

#### Stage 3 — Abstract: the derivation, step by step

**Step 1 — Expand the characteristic polynomial.**

$$
\det(A - \lambda I) = \det\begin{pmatrix} a-\lambda & b \\ c & d-\lambda \end{pmatrix} = (a-\lambda)(d-\lambda) - bc.
$$

Distribute: $(a-\lambda)(d-\lambda) = ad - a\lambda - d\lambda + \lambda^2$. Collecting like terms gives

$$
p(\lambda) = \lambda^2 - (a+d)\lambda + (ad - bc) = \lambda^2 - T\lambda + \Delta,
$$

where $T = \operatorname{tr}(A)$ and $\Delta = \det A$. **The trace and determinant are already sitting in the polynomial as its coefficients.**

**Step 2 — Solve it with the quadratic formula.** Use $B = -T$ and $C = \Delta$, and write $D = T^2 - 4\Delta$ for the discriminant:

$$
\lambda_1 = \frac{T + \sqrt{D}}{2}, \qquad \lambda_2 = \frac{T - \sqrt{D}}{2}.
$$

**Step 3 — Add the roots.**

$$
\lambda_1 + \lambda_2 = \frac{(T + \sqrt{D}) + (T - \sqrt{D})}{2} = \frac{2T}{2} = T.
$$

**Step 4 — Multiply the roots.** Distributing gives $(T+\sqrt{D})(T-\sqrt{D}) = T^2 - D$, because the cross terms $\pm T\sqrt{D}$ cancel. So

$$
\lambda_1 \lambda_2 = \frac{T^2 - D}{4} = \frac{T^2 - (T^2 - 4\Delta)}{4} = \frac{4\Delta}{4} = \Delta.
$$

**The invariants (for every 2×2 matrix in this unit's scope):**

$$
\boxed{\lambda_1 + \lambda_2 = \operatorname{tr}(A) = a + d} \qquad \boxed{\lambda_1 \lambda_2 = \det A = ad - bc}
$$

These are *consequences*, not definitions. The trace and determinant are defined from the entries. That they equal the sum and product of the eigenvalues had to be proved, and Steps 1–4 are that proof.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1 (fully annotated)

**Task.** Find the eigenvalues of $A = \begin{pmatrix} 1 & 2 \quad  3 & 2 \end{pmatrix}$ and check them.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Compute the checks first | $T = 1 + 2 = 3$, $\Delta = 1\cdot 2 - 2\cdot 3 = -4$ | Compute these directly from the matrix *before* solving. They are your answer key. |
| 2. Write the polynomial | $p(\lambda) = \lambda^2 - 3\lambda - 4$ | Step 1 of the derivation: the coefficients are $-T$ and $\Delta$. |
| 3. Factor | $(\lambda - 4)(\lambda + 1) = 0$ | Look for two numbers with product $-4$ and sum $-3$: these are $-4$ and $+1$. |
| 4. Zero-product property | $\lambda_1 = 4$, $\lambda_2 = -1$ | A product is zero only if a factor is zero. |
| 5. Sum check | $4 + (-1) = 3 = T$ ✓ | Must match the trace. |
| 6. Product check | $4 \cdot (-1) = -4 = \Delta$ ✓ | Must match the determinant. |
| 7. Geometric sanity check | $\det A < 0$, and exactly one eigenvalue is negative | A negative product needs one positive and one negative factor. The negative eigenvalue reverses one eigen-direction, and that reversal is the orientation flip that $\det A < 0$ signals (ch05.it01). |

#### Worked Example 2 — an error hunt

A student solves the same matrix differently. The student factors $\lambda^2 - 3\lambda - 4$ as $(\lambda + 4)(\lambda - 1)$ and reports eigenvalues $-4$ and $1$.

- Product check: $(-4)(1) = -4 = \Delta$ ✓, so this check is passed.
- Sum check: $-4 + 1 = -3 \neq 3$ ✗, so the error is caught.

**Diagnosis.** Swapping the signs of both roots keeps their product but negates their sum. That is why the sum check caught this mistake and the product check could not. **Run both checks; each one is blind to some errors.**

#### Faded Example — you finish the steps

**Task.** Find and check the eigenvalues of $A = \begin{pmatrix} 2 & 3 \quad  4 & 1 \end{pmatrix}$.

Step 1 is given: $T = 2 + 1 = 3$.

> [!question] Faded Step A  
> Compute $\Delta = \det A$ directly from the entries.

> [!check]- Answer & Why  
> $\Delta = 2\cdot 1 - 3\cdot 4 = 2 - 12 = -10$. It is computed from the matrix itself, not from any polynomial you might have written wrong. That keeps the check independent of the work it is checking.

Step 2 is given: $p(\lambda) = \lambda^2 - 3\lambda - 10$.

> [!question] Faded Step B  
> Factor $p(\lambda)$, find both eigenvalues, then run both checks.

> [!check]- Answer & Why  
> You need two numbers with product $-10$ and sum $-3$: these are $-5$ and $+2$. So $p(\lambda) = (\lambda - 5)(\lambda + 2)$, giving $\lambda_1 = 5$ and $\lambda_2 = -2$.  
> Sum: $5 + (-2) = 3 = T$ ✓. Product: $5 \cdot (-2) = -10 = \Delta$ ✓.  
> Sanity check: $\Delta < 0$ goes with one negative eigenvalue (an orientation flip). Both checks pass, and for a 2×2 matrix that settles it. Two numbers with a known sum $T$ and product $\Delta$ must be the roots of $\lambda^2 - T\lambda + \Delta$, which is exactly $p(\lambda)$.

#### Misconception Repair: "The eigenvalues are always the diagonal entries."

**Why it feels right.** The diagonal entries *always* pass the sum check, because they add to the trace by definition. So a learner who only checks sums will never notice the error.

**Refutation by counterexample.** For $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$, the diagonal guess is $\{4, 3\}$. Its product is $12$, but $\det A = 10$, so the product check fails. The true eigenvalues are $\{5, 2\}$.

**The causal reason.** The product of the diagonal entries is $ad$. The determinant is $ad - bc$. The diagonal guess matches the determinant only when $bc = 0$. Any nonzero off-diagonal "cross-talk" $bc$ shifts the constant term of $p(\lambda)$, and that moves its roots.

**The boundary where the belief is true.** If $b = 0$ or $c = 0$, the matrix is triangular. Then $p(\lambda) = (a-\lambda)(d-\lambda) - 0$, and the roots really are $a$ and $d$. This is the eigenvalue version of the triangular shortcut for determinants. "Diagonal entries = eigenvalues" is a special case, not a rule.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1 — Causal explanation  
> In two or three sentences, explain *why* the product of the eigenvalues of a 2×2 matrix must equal its determinant. Point to where the determinant appears in the characteristic polynomial, and to what happens when you multiply the two quadratic-formula roots.

> [!check]- Answer & Why  
> Expanding $\det(A - \lambda I)$ gives $\lambda^2 - T\lambda + \Delta$, so $\det A$ sits there as the constant term. The two roots are $(T \pm \sqrt{D})/2$. Multiplying them cancels the cross terms and leaves $(T^2 - D)/4$. Since $D = T^2 - 4\Delta$, this simplifies to $\Delta$.  
> Geometric version: area along the two eigen-directions is stretched by $\lambda_1$ and by $\lambda_2$. The total area factor is therefore $\lambda_1\lambda_2$, and the total area factor is $\det A$.  
> A strong answer names the constant term *and* the cancellation. Saying only "it's a formula" misses the cause.

> [!question] Exit 2 — Find a missing eigenvalue without solving  
> $A = \begin{pmatrix} 7 & -6 \quad  2 & 0 \end{pmatrix}$ has one eigenvalue $\lambda_1 = 3$. Find $\lambda_2$ using one check, then confirm it with the other check.

> [!check]- Answer & Why  
> $T = 7 + 0 = 7$, so $\lambda_2 = 7 - 3 = 4$.  
> Confirm: $\Delta = 7\cdot 0 - (-6)(2) = 12$, and $3 \cdot 4 = 12$ ✓.  
> The sum check *produced* the answer, and the independent product check *verified* it. Note that the diagonal guess $\{7, 0\}$ fails the product check ($0 \neq 12$), even though $A$ has a $0$ on its diagonal.

> [!question] Exit 3 — Transfer to a collapsing matrix  
> $A = \begin{pmatrix} 2 & 4 \quad  1 & 2 \end{pmatrix}$. Find both eigenvalues using only the trace and determinant. Then explain what the zero eigenvalue means geometrically.

> [!check]- Answer & Why  
> $\Delta = 2\cdot2 - 4\cdot1 = 0$ and $T = 4$. A product of $0$ forces one eigenvalue to be $0$ (zero-product property). The sum then gives the other: $0 + \lambda_2 = 4$, so $\lambda_2 = 4$.  
> Cross-check: $p(\lambda) = \lambda^2 - 4\lambda = \lambda(\lambda - 4)$ ✓.  
> Geometrically, $\det A = 0$ means $A$ collapses the plane onto a line (ch05). An eigenvalue of $0$ names the direction that gets crushed to the origin. A matrix with zero determinant always has $0$ as an eigenvalue, and this is the same fact seen from two sides.

> [!question] Exit 4 — Judge a claim  
> A classmate claims the eigenvalues of $\begin{pmatrix} 5 & 4 \quad  1 & 2 \end{pmatrix}$ are $6$ and $1$. Decide using only the two checks, and say whether passing both is enough.

> [!check]- Answer & Why  
> $T = 7$ and $6 + 1 = 7$ ✓. $\Delta = 10 - 4 = 6$ and $6 \cdot 1 = 6$ ✓.  
> For a 2×2 matrix, passing both checks *is* enough. The pair is then the root pair of $\lambda^2 - 7\lambda + 6 = (\lambda - 6)(\lambda - 1)$, which is exactly the characteristic polynomial. Passing only *one* check would not be enough: Worked Example 2 and the diagonal guess both passed a single check while wrong.

---

### Retention Anchors

**Core primitives**

- **Trace:** $\operatorname{tr}(A) = a + d$, the sum of the main-diagonal entries.
- **Characteristic polynomial (2×2):** $p(\lambda) = \lambda^2 - \operatorname{tr}(A)\,\lambda + \det A$.
- **Sum check:** $\lambda_1 + \lambda_2 = \operatorname{tr}(A)$.
- **Product check:** $\lambda_1\lambda_2 = \det A$.

**Causal edges**

- Expanding $\det(A - \lambda I)$ → trace and determinant become the coefficients → quadratic formula → $\pm\sqrt{D}$ cancels in the sum, and $T^2$ cancels in the product.
- Area is stretched by $\lambda_1$ along one eigen-direction and by $\lambda_2$ along the other → the area factor is $\lambda_1\lambda_2$ → this equals $\det A$ (ch05.it01).
- $\det A < 0$ → the eigenvalues have opposite signs → orientation flip. $\det A = 0$ → $0$ is an eigenvalue → collapse.

**Boundary conditions**

- The diagonal entries are the eigenvalues **only** when $bc = 0$ (triangular). Otherwise they pass the sum check and fail the product check.
- Each check alone is blind to some errors: the sum check misses the diagonal guess, and the product check misses a double sign flip. **Always run both.**
- Compute $T$ and $\Delta$ fresh from the matrix entries, never from your own (possibly wrong) polynomial.
- This unit proved the checks for 2×2 matrices with two different real eigenvalues. Unit 45 examines cases outside that setup.

## Missing and Repeated Eigen-Directions

## Missing and Repeated Eigen-Directions

### Advance Organizer

**Refresher (ch06.it03, Finding Eigenvectors):** once you have an eigenvalue $\lambda$, its eigenvectors are the nonzero vectors in the null space of $A - \lambda I$, and that null space is the eigenspace for $\lambda$.

So far every example has behaved nicely. You found the characteristic polynomial, it had two different real roots, each root gave one line of eigenvectors, and you ended with two independent eigen-directions. This unit covers the two ways that pattern breaks for a 2×2 matrix:

1. **The roots are not real numbers.** The quadratic has no real solution, so there is no real eigenvalue and no real eigen-direction at all.
2. **The two roots are the same number.** One eigenvalue gets counted twice. That can give *every* direction, or it can give *only one*.

These are not exotic edge cases. They are three motions you met in ch03.it03 (A Gallery of Motions): **rotation, uniform scaling, and shear.** The problem this unit solves is diagnosis. Given a 2×2 matrix, you should be able to say in advance how many independent eigen-directions it has, and then confirm it with algebra. The next unit carries the same diagnosis into 3×3 problems.

> [!question] Entry Prediction  
> Picture three motions of the plane:
>
> - **R:** rotate everything $90^\circ$ counterclockwise.
> - **S:** scale everything by 2 (uniform scaling).
> - **H:** shear right, so $(x, y) \mapsto (x + y,\ y)$.
>
> An eigen-direction is a line through the origin that the motion keeps on itself. For each motion, predict how many independent eigen-directions it has: 0, 1, 2, or "infinitely many lines." Commit before reading on.
>
> > [!check]- Answer & Why
> >
> > - **R: 0.** A $90^\circ$ turn moves every arrow off its own line, so no line through the origin stays put.
> > - **S: every line.** Doubling an arrow keeps it on its line, whatever its direction. You can pick any two non-parallel arrows as independent eigenvectors.
> > - **H: exactly 1.** Arrows along the $x$-axis slide along themselves, since $(x, 0) \mapsto (x, 0)$. Any arrow with $y \neq 0$ gets tilted.
> >
> > S and H both turn out to have a repeated eigenvalue, but they land at opposite extremes. That contrast is the main idea of this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: watch what each motion does to arrows

Draw a few arrows from the origin and apply each motion. Then ask a single question: **does any arrow stay on its own line?**

(svg_diagram) Three motions, with eigen-directions shown as thick lines  
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" font-family="sans-serif" font-size="12">

<title>(svg_diagram) Rotation, uniform scaling, and shear: which lines survive</title>  
<g transform="translate(100,110)">  
<line x1="-80" y1="0" x2="80" y2="0" stroke="#999" /><line x1="0" y1="-80" x2="0" y2="80" stroke="#999" />  
<line x1="0" y1="0" x2="50" y2="-20" stroke="#36c" stroke-width="2" />  
<line x1="0" y1="0" x2="20" y2="-50" stroke="#c33" stroke-width="2" stroke-dasharray="4,3" />  
<text x="-60" y="-90">R: rotate 90°</text>  
<text x="-75" y="100">blue → red: line changes</text>  
</g>  
<g transform="translate(300,110)">  
<line x1="-80" y1="80" x2="80" y2="-80" stroke="#2a2" stroke-width="4" />  
<line x1="-80" y1="0" x2="80" y2="0" stroke="#2a2" stroke-width="4" />  
<line x1="0" y1="-80" x2="0" y2="80" stroke="#2a2" stroke-width="4" />  
<line x1="-80" y1="-30" x2="80" y2="30" stroke="#2a2" stroke-width="4" />  
<text x="-55" y="-90">S: scale by 2</text>  
<text x="-70" y="100">every line survives</text>  
</g>  
<g transform="translate(500,110)">  
<line x1="-80" y1="0" x2="80" y2="0" stroke="#2a2" stroke-width="4" />  
<line x1="0" y1="0" x2="0" y2="-50" stroke="#36c" stroke-width="2" />  
<line x1="0" y1="0" x2="50" y2="-50" stroke="#c33" stroke-width="2" stroke-dasharray="4,3" />  
<text x="-50" y="-90">H: shear</text>  
<text x="-70" y="100">only the x-axis survives</text>  
</g>  
</svg>

#### Representational: the characteristic polynomial for each motion

| Motion | Matrix $A$ | $\det(A - \lambda I)$ | Roots |
| --- | --- | --- | --- |
| R: rotate $90^\circ$ | $\begin{pmatrix} 0 & -1 \quad  1 & 0 \end{pmatrix}$ | $\lambda^2 + 1$ | none real |
| S: scale by 2 | $\begin{pmatrix} 2 & 0 \quad  0 & 2 \end{pmatrix}$ | $(2-\lambda)^2$ | $2, 2$ |
| H: shear | $\begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$ | $(1-\lambda)^2$ | $1, 1$ |

To get R's entry, write $\det\begin{pmatrix} -\lambda & -1 \quad  1 & -\lambda \end{pmatrix} = \lambda^2 - (-1)(1) = \lambda^2 + 1$.

The table already separates R from the other two. S and H have the *same kind* of polynomial, a single root repeated, yet the pictures show they behave completely differently. So the root count alone cannot tell you the direction count. You also have to look inside $A - \lambda I$.

#### Abstract: three new terms

- **No real eigenvalues:** the characteristic polynomial has no real roots. With no real $\lambda$, there is no real nonzero $v$ with $Av = \lambda v$, so no line through the origin is kept on itself.
- **Repeated eigenvalue:** a root that appears twice in the characteristic polynomial. "$(2 - \lambda)^2$" means the root 2 is counted twice.
- **Defective matrix:** a matrix that has *fewer* independent eigenvectors than its size, counting only eigenvalues that are real numbers. For 2×2, defective means a repeated real eigenvalue that gives only one eigen-direction. H is defective. S is not.

*Scope note:* the roots of $\lambda^2 + 1$ do exist as numbers outside the real line. Later courses work with them. This unit uses real numbers only, so for us R simply has no eigen-directions.

---

### First-Principles Mechanism & Misconceptions

#### Why the discriminant decides everything for 2×2

For any 2×2 matrix $A = \begin{pmatrix} a & b \quad  c & d \end{pmatrix}$, expanding $\det(A - \lambda I)$ gives

$$
\lambda^2 - (\text{tr}A)\,\lambda + \det A = 0,
$$

where $\text{tr}A = a + d$. This is an ordinary quadratic, which links straight back to ch00.it08, Quadratic Equations. Its discriminant is

$$
\Delta = (\text{tr}A)^2 - 4\det A.
$$

- **$\Delta > 0$:** two different real eigenvalues. Each gives at least one eigen-direction, and the two directions *must* differ. If one arrow sat on both lines, $A$ would scale it by two different numbers at once, which is impossible for a nonzero arrow. So you always get two independent directions.
- **$\Delta < 0$:** no real eigenvalues, so no real eigen-directions.
- **$\Delta = 0$:** one repeated eigenvalue $\lambda = \tfrac{\text{tr}A}{2}$. Now you have to look closer.

#### Why a repeated eigenvalue splits into two outcomes

At the repeated $\lambda$, the matrix $A - \lambda I$ has zero determinant, so its rank is 0 or 1. There are only two possibilities:

- **Rank 0:** every entry of $A - \lambda I$ is zero. Then $A = \lambda I$, which is uniform scaling. Every vector solves $(A - \lambda I)v = 0$, so the eigenspace is the whole plane.
- **Rank 1:** one independent row remains, which imposes one real equation on $v$. The solutions form one line, giving one eigen-direction. The matrix is **defective**.

**The 2×2 invariant:** if $A$ has a repeated eigenvalue $\lambda$, then $A$ has two independent eigen-directions *exactly when* $A = \lambda I$. Otherwise it is defective.

```mermaid
flowchart TD
  A["2×2 matrix A"] --> B["Δ = (tr A)² − 4 det A"]
  B -->|"Δ > 0"| C["Two different real λ → two independent directions"]
  B -->|"Δ < 0"| D["No real λ → no real directions (rotation-like)"]
  B -->|"Δ = 0"| E["Repeated λ = tr A / 2"]
  E --> F{"Is A − λI the zero matrix?"}
  F -->|"yes: A = λI"| G["Every direction (uniform scaling)"]
  F -->|"no: rank 1"| H["One direction → defective (shear-like)"]
```

#### Misconception 1

> [!question] Predict  
> "Every 2×2 matrix has two independent real eigenvectors. You just have to solve hard enough to find them." True?
>
> > [!check]- Answer & Why  
> > **Refute:** the $90^\circ$ rotation gives $\lambda^2 + 1 = 0$, so $\lambda^2 = -1$, and no real number squares to a negative. There is no real $\lambda$ to plug in, so there are zero eigenvectors. The shear does have a real eigenvalue, but solving $(A - I)v = 0$ gives only the $x$-axis line, which is one direction, not two.
> >
> > **Repair:** two independent real eigen-directions are guaranteed only when $\Delta > 0$, or when $A = \lambda I$. A missing direction reflects the geometry of the motion. It is not a calculation mistake.

#### Misconception 2

> [!question] Predict  
> "A repeated eigenvalue always means there is only one eigenvector direction." True?
>
> > [!check]- Answer & Why  
> > **Refute:** for S $= 2I$, the eigenvalue 2 is repeated, and $A - 2I$ is the zero matrix. Every nonzero vector solves $0 \cdot v = 0$, so every direction is an eigen-direction.
> >
> > **Repair:** the root count says how many times $\lambda$ appears in the polynomial. The direction count is the dimension of the null space of $A - \lambda I$. These two numbers can differ. A repeated root gives either the whole plane (when $A = \lambda I$) or a single line (defective).

---

### Contrasting Cases

#### Worked Example: the shear, fully explained

$H = \begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$

1. **Trace and determinant.** $\text{tr}H = 2$ and $\det H = 1$. *Why:* these fix the quadratic without expanding anything.
2. **Discriminant.** $\Delta = 2^2 - 4(1) = 0$, so there is one repeated root, $\lambda = 2/2 = 1$. *Check:* the sum $1 + 1 = 2$ matches the trace, and the product $1 \cdot 1 = 1$ matches the determinant.
3. **Build $A - \lambda I$.** $H - I = \begin{pmatrix} 0 & 1 \quad  0 & 0 \end{pmatrix}$. This is not the zero matrix, so we expect one direction.
4. **Solve.** $(H - I)\begin{pmatrix} x \quad  y \end{pmatrix} = \begin{pmatrix} y \quad  0 \end{pmatrix} = 0$ forces $y = 0$, with $x$ free. The eigenspace is the $x$-axis, spanned by $\begin{pmatrix} 1 \quad  0 \end{pmatrix}$.
5. **Check by substitution.** $H\begin{pmatrix} 1 \quad  0 \end{pmatrix} = \begin{pmatrix} 1 \quad  0 \end{pmatrix} = 1 \cdot \begin{pmatrix} 1 \quad  0 \end{pmatrix}$ ✓. Also try $\begin{pmatrix} 0 \quad  1 \end{pmatrix} \mapsto \begin{pmatrix} 1 \quad  1 \end{pmatrix}$, which is not a multiple of the original, so that direction is not kept.

**Verdict:** H is defective, with one eigen-direction.

#### Faded Example: a scaled shear

$K = \begin{pmatrix} 3 & 2 \quad  0 & 3 \end{pmatrix}$

> [!question] Step 1–2: Find $\Delta$ and the eigenvalue(s).
>
> > [!check]- Answer & Why  
> > $\text{tr}K = 6$ and $\det K = 9$, so $\Delta = 36 - 36 = 0$. The repeated eigenvalue is $\lambda = 3$. A zero discriminant means one root counted twice.

> [!question] Step 3–4: Is $K - 3I$ zero? Find the eigenspace.
>
> > [!check]- Answer & Why  
> > $K - 3I = \begin{pmatrix} 0 & 2 \quad  0 & 0 \end{pmatrix}$, which is not zero. Solving gives $2y = 0$, so $y = 0$. The only eigen-direction is the $x$-axis, so $K$ is **defective**. Scaling a shear by 3 does not repair it, because $K - 3I$ still has a nonzero entry.

#### Side-by-side

| Matrix | Motion | $\Delta$ | Eigenvalues | $A - \lambda I$ zero? | Directions |
| --- | --- | --- | --- | --- | --- |
| $\begin{pmatrix} 0 & -1 \quad  1 & 0 \end{pmatrix}$ | rotate $90^\circ$ | $-4$ | none real | n/a | 0 |
| $\begin{pmatrix} -1 & 0 \quad  0 & -1 \end{pmatrix}$ | rotate $180^\circ$ | $0$ | $-1, -1$ | yes | every |
| $\begin{pmatrix} 2 & 0 \quad  0 & 2 \end{pmatrix}$ | uniform scale | $0$ | $2, 2$ | yes | every |
| $\begin{pmatrix} 1 & 1 \quad  0 & 1 \end{pmatrix}$ | shear | $0$ | $1, 1$ | no | 1 (defective) |
| $\begin{pmatrix} 3 & 1 \quad  0 & 2 \end{pmatrix}$ | stretch + tilt | $1$ | $3, 2$ | n/a | 2 |

**Non-example of "rotations have no eigenvectors":** the $180^\circ$ rotation equals uniform scaling by $-1$, because every arrow flips onto its own line. So "rotation" by itself does not decide the answer. The angle does.

**For the last row:** $A - 2I = \begin{pmatrix} 1 & 1 \quad  0 & 0 \end{pmatrix}$, which gives $x + y = 0$, so the direction is $\begin{pmatrix} 1 \quad  -1 \end{pmatrix}$. The other eigenvalue, 3, gives $\begin{pmatrix} 1 \quad  0 \end{pmatrix}$. That is two independent directions, as $\Delta > 0$ guarantees.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two sentences why a 2×2 matrix with a repeated eigenvalue $\lambda$ has either every direction or exactly one direction, and never something in between.
>
> > [!check]- Answer & Why  
> > The matrix $A - \lambda I$ has zero determinant, so its rank is 0 or 1. Rank 0 means $A = \lambda I$, so the null space is the whole plane. Rank 1 leaves one real equation, so the null space is a single line. A 2×2 rank can only take those values, so no third outcome is possible.

> [!question] 2. Discrimination  
> Classify each matrix as: no real directions, every direction, one direction (defective), or two directions.  
> (a) $\begin{pmatrix} 4 & 0 \quad  0 & 4 \end{pmatrix}$ (b) $\begin{pmatrix} 4 & 2 \quad  0 & 4 \end{pmatrix}$ (c) $\begin{pmatrix} 0 & 1 \quad  -1 & 0 \end{pmatrix}$ (d) $\begin{pmatrix} 1 & 2 \quad  3 & 2 \end{pmatrix}$
>
> > [!check]- Answer & Why  
> > (a) **Every direction.** $\Delta = 64 - 64 = 0$, and $A - 4I = 0$.  
> > (b) **Defective.** $\Delta = 0$, but $A - 4I$ has a 2 in it, so only the $x$-axis works.  
> > (c) **None.** $\text{tr} = 0$ and $\det = 1$, so $\Delta = -4 < 0$. This is a $90^\circ$ clockwise rotation.  
> > (d) **Two.** $\text{tr} = 3$ and $\det = 2 - 6 = -4$, so $\Delta = 9 + 16 = 25 > 0$. The eigenvalues are $\tfrac{3 \pm 5}{2} = 4$ and $-1$.

> [!question] 3. Novel transfer  
> $M = \begin{pmatrix} 2 & 1 \quad  -1 & 0 \end{pmatrix}$ does not look like a shear. Diagnose it fully: find the eigenvalue(s), the eigen-direction(s), and whether it is defective. Check your vector by substitution.
>
> > [!check]- Answer & Why  
> > $\text{tr} = 2$ and $\det = 0 - (-1) = 1$, so $\Delta = 4 - 4 = 0$ and $\lambda = 1$, repeated.  
> > $M - I = \begin{pmatrix} 1 & 1 \quad  -1 & -1 \end{pmatrix}$ is not zero. Both rows say $x + y = 0$, so the direction is $\begin{pmatrix} 1 \quad  -1 \end{pmatrix}$.  
> > Check: $M\begin{pmatrix} 1 \quad  -1 \end{pmatrix} = \begin{pmatrix} 2 - 1 \quad  -1 + 0 \end{pmatrix} = \begin{pmatrix} 1 \quad  -1 \end{pmatrix}$ ✓.  
> > $M$ is **defective**. It is a shear in disguise: you cannot spot one from the entries, but the test of $\Delta = 0$ plus $A - \lambda I \neq 0$ finds it.

> [!question] 4. Spiral link (ch00.it08 Quadratic Equations, ch03.it03 Gallery of Motions)  
> The rotation by angle $\theta$ is $\begin{pmatrix} \cos\theta & -\sin\theta \quad  \sin\theta & \cos\theta \end{pmatrix}$. Use the discriminant to find every angle in $0^\circ \le \theta < 360^\circ$ for which the rotation has a real eigen-direction.
>
> > [!check]- Answer & Why  
> > $\text{tr} = 2\cos\theta$ and $\det = \cos^2\theta + \sin^2\theta = 1$. So $\Delta = 4\cos^2\theta - 4 = -4\sin^2\theta$.  
> > This is never positive, and it equals zero only when $\sin\theta = 0$, that is, at $\theta = 0^\circ$ or $180^\circ$.  
> > At those angles the matrix is $I$ or $-I$. Both are uniform scalings, so every direction works.  
> > At every other angle there are no real eigen-directions. The quadratic's discriminant says exactly what the picture says: a genuine turn moves every line.

---

### Retention Anchors

- **Primitive:** for a 2×2 matrix, the characteristic polynomial is $\lambda^2 - (\text{tr}A)\lambda + \det A$, and its discriminant $\Delta = (\text{tr}A)^2 - 4\det A$ sorts every case.
- **Causal edge:** if $\Delta > 0$, there are two different eigenvalues and so two independent directions. One arrow cannot be scaled by two different numbers.
- **Causal edge:** if $\Delta < 0$, there are no real eigenvalues and no real eigen-directions. This is the rotation signature.
- **Causal edge:** if $\Delta = 0$, the eigenvalue is repeated. Then $A - \lambda I = 0$ gives every direction (uniform scaling), and $A - \lambda I \neq 0$ gives one direction, which makes the matrix **defective** (the shear signature).
- **Invariant:** a 2×2 matrix with a repeated eigenvalue has two independent directions exactly when $A = \lambda I$.
- **Refuted:** "every 2×2 matrix has two independent real eigenvectors." The rotation has 0 and the shear has 1.
- **Refuted:** "a repeated eigenvalue means one direction." Uniform scaling has a repeated eigenvalue and every direction.
- **Remember the three motions:** rotation means *none*, uniform scaling means *all*, and shear means *one*.

## 3×3 Eigen-Problems

## 3×3 Eigen-Problems

### Advance Organizer

**Goal:** Given a 3×3 matrix whose characteristic cubic factors by hand, find every eigenvalue and a basis for each eigenspace, without multiplying the cubic out.

**Quick refreshers (one line each):**

- *Finding Eigenvectors:* for an eigenvalue $\lambda$, the eigenvectors are the nonzero solutions of $(A-\lambda I)v=0$, which is the null space of $A-\lambda I$.
- *3×3 Determinants:* cofactor expansion along any row or column uses the sign pattern $\begin{smallmatrix}+&-&+\quad -&+&-\quad +&-&+\end{smallmatrix}$, and every zero in the line you expand along removes a term.
- *Gaussian Elimination:* row operations reduce a system to echelon form, which shows the pivots and the free variables.

**When this applies:** you are given a 3×3 matrix and asked for "all eigenvalues and eigenvectors." It is cheapest when the matrix has zeros to exploit.

**Three new ideas:** the 3×3 *characteristic polynomial*, *keeping it in factored form*, and *eigenspaces in 3D*.

> [!question] Entry Prediction  
> Let $A=\begin{bmatrix}3&2&0\quad 1&2&0\quad 1&1&5\end{bmatrix}$.
>
> (a) Each diagonal entry of $A-\lambda I$ contains $\lambda$. What is the highest power of $\lambda$ in $\det(A-\lambda I)$, and so what is the largest number of eigenvalues $A$ can have?
>
> (b) A classmate multiplies out the whole determinant and gets $-\lambda^3+10\lambda^2-29\lambda+20$. They are stuck. Predict why, and what they could have done at the moment they started expanding.

> [!check]- Answer & Why  
> (a) The power is $\lambda^3$. One term of the determinant multiplies the three diagonal entries, giving $(3-\lambda)(2-\lambda)(5-\lambda)$, which contains $(-\lambda)^3$. A cubic has at most 3 zeros, so $A$ has at most 3 eigenvalues.
>
> (b) We have a formula for the roots of a quadratic, but no comparably simple one for a cubic, so the classmate is reduced to guessing roots. The cofactor expansion had already produced a product of factors, and multiplying it out destroys exactly the structure that makes the roots visible. The fix is to keep the factors and set each one to zero.

### Conceptual Why + Worked Example

#### Why the steps work

**Concrete.** The third column of $A$ is $(0,0,5)$, and columns are where the basis vectors land. So $A$ sends the arrow $(0,0,1)$ to $(0,0,5)$. It stays on its own line and is only stretched, which makes it an eigenvector with $\lambda=5$.

**Representational.** The flow below is the whole procedure.

```mermaid
flowchart TD
  A["Matrix A, 3x3"] --> B["Form A - lambda I"]
  B --> C["Expand the determinant along a row or column with zeros"]
  C --> D["Keep the factors: p(lambda) = product of factors"]
  D --> E["Set each factor to 0 (zero-product property): eigenvalues"]
  E --> F["For each eigenvalue: row-reduce A - lambda I"]
  F --> G["Free variables give a basis of that eigenspace"]
```

**Abstract.** The *characteristic polynomial* is $p(\lambda)=\det(A-\lambda I)$. For a 3×3 matrix it has degree 3. A number $\lambda$ is an eigenvalue exactly when $A-\lambda I$ squashes some nonzero arrow to zero. That collapses 3D volume, so $p(\lambda)=0$.

If $p$ is written as a product of factors, the zero-product property gives its zeros at once. Multiplying out replaces that product with a sum, and the zeros are hidden again.

**Eigenspaces in 3D.** The *eigenspace* for $\lambda$ is the null space of $A-\lambda I$. Its shape depends on the number of free variables:

| Free variables | Eigenspace is | Basis size |
| --- | --- | --- |
| 1 | a line through the origin | 1 vector |
| 2 | a plane through the origin | 2 vectors |
| 3 | all of 3D (only when $A=\lambda I$) | 3 vectors |

An eigenvalue always has at least one free variable, because $\det(A-\lambda I)=0$ guarantees a nonzero solution.

#### Worked example

Find the eigenvalues of $A=\begin{bmatrix}3&2&0\quad 1&2&0\quad 1&1&5\end{bmatrix}$ and a basis for each eigenspace.

**Step 1: Form $A-\lambda I$.** Subtract $\lambda$ from each diagonal entry:

$$
A-\lambda I=\begin{bmatrix}3-\lambda&2&0\\1&2-\lambda&0\\1&1&5-\lambda\end{bmatrix}
$$

**Step 2: Expand along column 3.** Its only nonzero entry is $5-\lambda$, at position (3,3). That position has sign $+$. Deleting row 3 and column 3 leaves a 2×2 block:

$$
p(\lambda)=(5-\lambda)\det\begin{bmatrix}3-\lambda&2\\1&2-\lambda\end{bmatrix}
$$

*Rationale:* the zeros killed two of the three terms, and the factor $(5-\lambda)$ came out already isolated.

**Step 3: Factor the small block.**

$$
(3-\lambda)(2-\lambda)-2=\lambda^2-5\lambda+4=(\lambda-1)(\lambda-4)
$$

Two numbers that multiply to $4$ and add to $-5$ are $-1$ and $-4$.

**Step 4: Stop at the factored form.**

$$
p(\lambda)=(5-\lambda)(\lambda-1)(\lambda-4)
$$

By the zero-product property, $\lambda=5,\ 1,\ 4$. We never multiplied out.

**Step 5: Sanity check.** The trace is $3+2+5=10$, and $1+4+5=10$ ✓. The determinant of $A$ is $5\cdot(6-2)=20$, and $1\cdot4\cdot5=20$ ✓.

**Step 6: Eigenspaces.** Row-reduce $A-\lambda I$ for each eigenvalue.

*$\lambda=1$:* $\begin{bmatrix}2&2&0\quad 1&1&0\quad 1&1&4\end{bmatrix}$. Halve row 1 to get $[1,1,0]$. Then $R_2-R_1$ gives a zero row, and $R_3-R_1$ gives $[0,0,4]$. So $z=0$ and $x=-y$. Only $y$ is free. Taking $y=1$ gives $(-1,1,0)$.

*$\lambda=4$:* $\begin{bmatrix}-1&2&0\quad 1&-2&0\quad 1&1&1\end{bmatrix}$. $R_2+R_1$ gives a zero row, and $R_3+R_1$ gives $[0,3,1]$. So $y=-z/3$ and $x=2y$. Only $z$ is free. Taking $z=-3$ gives $y=1$ and $x=2$, so the vector is $(2,1,-3)$.

*$\lambda=5$:* $\begin{bmatrix}-2&2&0\quad 1&-3&0\quad 1&1&0\end{bmatrix}$. The third column is all zeros, so $z$ is free. The first two columns force $x=y=0$. The basis vector is $(0,0,1)$.

**Result:** three eigenvalues, each with a one-dimensional eigenspace (a line):

| $\lambda$ | Basis of eigenspace |
| --- | --- |
| 1 | $\{(-1,1,0)\}$ |
| 4 | $\{(2,1,-3)\}$ |
| 5 | $\{(0,0,1)\}$ |

Check one by substitution: $A(2,1,-3)=(6+2,\ 2+2,\ 2+1-15)=(8,4,-12)=4(2,1,-3)$ ✓.

### Faded Example

Now a matrix where the same factor appears twice: $A=\begin{bmatrix}4&0&1\quad 2&3&2\quad 1&0&4\end{bmatrix}$.

**Given:** $A-\lambda I=\begin{bmatrix}4-\lambda&0&1\quad 2&3-\lambda&2\quad 1&0&4-\lambda\end{bmatrix}$. Column 2 has a single nonzero entry, $3-\lambda$, at position (2,2), which has sign $+$.

> [!question] Your turn, part 1: eigenvalues  
> Expand along column 2, factor completely without multiplying out, and list the eigenvalues. Then check with the trace and the determinant of $A$.

> [!check]- Answer & Why  
> Deleting row 2 and column 2 leaves $\begin{bmatrix}4-\lambda&1\quad 1&4-\lambda\end{bmatrix}$, so
>
> $$
> p(\lambda)=(3-\lambda)\big[(4-\lambda)^2-1\big]=(3-\lambda)(4-\lambda-1)(4-\lambda+1)=(3-\lambda)^2(5-\lambda).
> $$
>
> The difference of squares gave the factors directly. The eigenvalues are $\lambda=3$, which appears twice, and $\lambda=5$.
>
> Trace check: $4+3+4=11$ and $3+3+5=11$ ✓. Determinant check: $3\cdot(16-1)=45$ and $3\cdot3\cdot5=45$ ✓.

> [!question] Your turn, part 2: eigenspaces  
> Row-reduce $A-3I=\begin{bmatrix}1&0&1\quad 2&0&2\quad 1&0&1\end{bmatrix}$ and $A-5I=\begin{bmatrix}-1&0&1\quad 2&-2&2\quad 1&0&-1\end{bmatrix}$. Give a basis for each eigenspace, say whether it is a line or a plane, and verify one vector by substitution.

> [!check]- Answer & Why  
> *$\lambda=3$:* $R_2-2R_1$ and $R_3-R_1$ both give zero rows, so only $x+z=0$ remains. One pivot leaves **two** free variables, $y$ and $z$. Then $v=y(0,1,0)+z(-1,0,1)$, so a basis is $\{(0,1,0),\,(-1,0,1)\}$. This eigenspace is a **plane**. Every arrow in it is stretched by 3.
>
> *$\lambda=5$:* $R_2+2R_1$ gives $[0,-2,4]$ and $R_3+R_1$ gives a zero row. So $y=2z$ and $x=z$. One free variable gives the basis $\{(1,2,1)\}$, a **line**.
>
> Check: $A(1,2,1)=(4+1,\ 2+6+2,\ 1+4)=(5,10,5)=5(1,2,1)$ ✓.
>
> The factor $(3-\lambda)$ appeared twice, and here the eigenspace really is two-dimensional. The next section shows this does not always happen.

### Boundary Conditions & Failure Modes

The procedure rests on the cubic splitting into factors you can read off, and on elimination being done carefully. Here is where it strains:

| Situation | Example and outcome | What to do |
| --- | --- | --- |
| **A quadratic factor with negative discriminant** | $R=\begin{bmatrix}0&-1&0\quad 1&0&0\quad 0&0&2\end{bmatrix}$ has $p=(2-\lambda)(\lambda^2+1)$. The discriminant of $\lambda^2+1$ is $-4$, so that factor has no zeros. | Report only $\lambda=2$, with eigenspace $\{(0,0,1)\}$. Geometrically, $R$ spins the $xy$-plane by 90°, so no arrow in it keeps its direction. Only the rotation axis does. |
| **A repeated factor, but a smaller eigenspace** | $B=\begin{bmatrix}2&0&0\quad 1&3&1\quad 0&1&3\end{bmatrix}$ has $p=(2-\lambda)^2(4-\lambda)$. But $B-2I$ reduces to $x=0,\ y=-z$, which has one free variable. | The eigenspace for 2 is only the line $\{(0,1,-1)\}$. This is a *defective* case. Always count free variables; never copy the factor count. |
| **No zeros to exploit** | The expansion gives a cubic with no visible factor. | Beyond this unit's scope. Problems here are chosen so a zero row or column, or a common factor, shows up. |
| **Sign slip in expansion** | Using $+$ at position (2,1) instead of $-$. | Write the checkerboard $+\,-\,+\ /\ -\,+\,-\ /\ +\,-\,+$ before expanding. |
| **Submitting the zero vector** | Calling $(0,0,0)$ an eigenvector. | Eigenvectors are nonzero. The eigenspace contains $0$, but its basis never does. |

An eigenvalue's eigenspace is never larger than the number of times its factor appears (stated here without proof). It is always at least one-dimensional.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Let $M=\begin{bmatrix}2&1&1\quad 0&3&0\quad 0&1&2\end{bmatrix}$. Find all eigenvalues and a basis for each eigenspace. Verify the trace and determinant. Then state how many linearly independent eigenvectors you found in total, and what their span looks like.

> [!check]- Answer & Why  
> Row 2 has a single nonzero entry, so expand along it, with sign $+$ at (2,2):
>
> $$
> p(\lambda)=(3-\lambda)\det\begin{bmatrix}2-\lambda&1\\0&2-\lambda\end{bmatrix}=(3-\lambda)(2-\lambda)^2.
> $$
>
> The eigenvalues are $3$ and $2$ (twice). Trace: $2+3+2=7=3+2+2$ ✓. Determinant: $3\cdot4=12=3\cdot2\cdot2$ ✓.
>
> *$\lambda=3$:* $M-3I=\begin{bmatrix}-1&1&1\quad 0&0&0\quad 0&1&-1\end{bmatrix}$ gives $y=z$ and $x=2y$, so a basis is $\{(2,1,1)\}$.
>
> *$\lambda=2$:* $M-2I=\begin{bmatrix}0&1&1\quad 0&1&0\quad 0&1&0\end{bmatrix}$. Row 3 equals row 2, so $R_3-R_2$ is a zero row and $R_1-R_2$ gives $z=0$. Then $y=0$, and only $x$ is free, so a basis is $\{(1,0,0)\}$.
>
> The factor $(2-\lambda)$ appears twice but gives only a **line**. This is the defective pattern from the Boundary section. In total there are only **two** independent eigenvectors, and their span is a plane, not all of 3D.

> [!question] Transfer: reading a factored polynomial  
> A 3×3 matrix $C$ is described only by $\det(C-\lambda I)=-\lambda(\lambda-2)(\lambda+3)$. Without knowing any entries of $C$, state its eigenvalues, its trace, and its determinant. Say whether $C$ is invertible, and what shape the eigenspace for $\lambda=0$ must have.

> [!check]- Answer & Why  
> Setting each factor to zero gives eigenvalues $0,\ 2,\ -3$.
>
> The trace is the sum of eigenvalues, $0+2-3=-1$. The determinant is their product, $0\cdot2\cdot(-3)=0$.
>
> Since $\det C=0$, $C$ is **not invertible**. It collapses 3D volume to zero, and the arrows it squashes to zero are exactly the eigenvectors for $\lambda=0$.
>
> The factor $\lambda$ appears once, so the eigenspace for $0$ is at least one-dimensional (because the determinant vanishes) and at most one-dimensional (the factor appears once). It is exactly a **line** through the origin, which is the null space of $C$.

### Retention Anchors

**Decision triggers**

- A row or column with zeros: expand along it and look for a leftover factor.
- A product of factors in hand: *stop*. Set each factor to zero, and do not multiply out.
- A leftover quadratic factor: check its discriminant before expecting two eigenvalues from it.
- A confirmed eigenvalue: row-reduce $A-\lambda I$ and count the free variables.

**Invariants**

- The eigenvalues sum to the trace, and their product equals the determinant. Use both as a quick check.
- Every eigenspace is a line, a plane, or all of 3D through the origin, with dimension equal to the number of free variables.
- Each eigenvalue has at least one eigenvector, and a factor appearing $k$ times gives an eigenspace of dimension between 1 and $k$.

**Common error traps**

| Trap | Why it fails | Remedy |
| --- | --- | --- |
| Multiplying out the cubic first | It hides the factors and leaves a root-guessing problem | Keep the factored form |
| Assuming a repeated factor means a plane | The eigenspace can be a line (defective) | Count free variables from the row reduction |
| Dropping a quadratic factor's meaning | A negative discriminant means no eigenvalues from it, not a mistake | Report only the surviving eigenvalues |
| Sign error in the cofactor expansion | One wrong sign changes the polynomial | Write the sign grid before expanding |
| Skipping the check | Arithmetic slips go unnoticed | Verify trace and determinant, then substitute one vector |

The next unit gives you more of these problems with less scaffolding.

## Unaided Eigen Workshop

## Unaided Eigen Workshop

### Advance Organizer

**Goal.** Given a square matrix you have never seen, find its eigenvalues and eigenvectors with no template, and *prove* your answer is right before you move on.

**Prerequisites in one line each:**

- **Trace and determinant checks (ch06.it04):** the eigenvalues must add up to the trace and multiply to the determinant.
- **Missing and repeated eigen-directions (ch06.it05):** a matrix may have no real eigenvalues, or a repeated eigenvalue with fewer independent directions than its repeat count suggests.
- **3×3 eigen-problems (ch06.it06):** for 3×3 matrices, keep the characteristic polynomial in factored form so the eigenvalues can be read off.

**Two terms for this unit.**

- An **eigenpair** is an eigenvalue $\lambda$ together with one of its eigenvectors $v$ (a nonzero vector with $Av = \lambda v$).
- To **verify** an eigenpair means to compute $Av$ and $\lambda v$ separately, then compare them component by component.

**When this applies.** Use it whenever someone hands you a square matrix and asks "what are its eigen-directions?" All numbers below are chosen to factor cleanly. Real problems will not always do that, and the workflow is the same either way.

> [!question] Entry Prediction  
> A student wants to simplify $A = \begin{pmatrix} 1 & 2 \quad  3 & 4 \end{pmatrix}$ before finding its eigenvalues. They row-reduce with $R_2 \to R_2 - 3R_1$ and get $\begin{pmatrix} 1 & 2 \quad  0 & -2 \end{pmatrix}$. Because this is triangular, they read the eigenvalues off the diagonal: $1$ and $-2$.
>
> Before reading on, use the trace to decide whether this can be right.

> [!check]- Answer & Why  
> It is wrong. The original matrix has trace $1 + 4 = 5$, so its eigenvalues must add to $5$. The student's pair adds to $1 + (-2) = -1$.
>
> The true eigenvalues come from $\lambda^2 - 5\lambda - 2 = 0$, which gives $\lambda = \frac{5 \pm \sqrt{33}}{2} \approx 5.37$ and $-0.37$. The row-reduced matrix is a *different matrix* with different eigenvalues. The trace check caught this in one line, without solving anything.

### Conceptual Why + Worked Example

**Picture first.** An eigenvector is a direction that the matrix does not turn. Everything on that line gets stretched, flipped, or squashed along the *same line*. The eigenvalue is the stretch factor. All the work below is about finding those lines and proving they behave that way.

**Why the student's shortcut fails.** The equation $Av = \lambda v$ ties the output of $A$ to the input $v$. A row operation is multiplication by some invertible matrix $E$, so the new matrix is $EA$. Then $(EA)v = E(Av) = \lambda\,(Ev)$, and $Ev$ is generally not $v$. The special direction is gone. So **row-reducing $A$ itself does not preserve eigenvalues** (I verified this above with a concrete counterexample, not just an argument).

**Why row-reducing $A - \lambda I$ is fine.** There we only ask *which $v$ satisfy $(A-\lambda I)v = 0$*. For invertible $E$, $E M v = 0$ exactly when $Mv = 0$, because $E^{-1}$ undoes $E$. Row operations keep the solution set, which is the only thing this step needs.

| Row-reduce this... | Eigenvalues kept? | Null space kept? |
| --- | --- | --- |
| $A$ itself | No | Not the relevant question |
| $A - \lambda I$ (with $\lambda$ already fixed) | Not asked | Yes, which is what you want |

**The blank-page workflow:**

```mermaid
flowchart TD
  A["Square matrix A"] --> B["1. Predict: trace t and determinant d"]
  B --> C["2. Solve the characteristic equation"]
  C --> D{"Sum equals t and product equals d?"}
  D -- no --> C
  D -- yes --> E["3. For each eigenvalue: row-reduce A minus lambda I"]
  E --> F["4. Pick a nonzero v from the null space"]
  F --> G{"5. Does A times v equal lambda times v?"}
  G -- no --> E
  G -- yes --> H["6. Count directions found against expected"]
```

**Worked example.** Let $A = \begin{pmatrix} 4 & 1 \quad  2 & 3 \end{pmatrix}$.

**Step 1: predict.** Trace $= 4 + 3 = 7$. Determinant $= 4\cdot 3 - 1\cdot 2 = 10$. So the eigenvalues must sum to $7$ and multiply to $10$.

**Step 2: characteristic equation.** $\det(A - \lambda I) = (4-\lambda)(3-\lambda) - 2 = \lambda^2 - 7\lambda + 10$. The middle coefficient is minus the trace and the constant is the determinant, which matches Step 1. Factor: $(\lambda - 2)(\lambda - 5) = 0$, so $\lambda = 2$ or $5$. Check: $2 + 5 = 7$ ✓ and $2 \cdot 5 = 10$ ✓.

**Step 3 and 4, for $\lambda = 5$.**

$$
A - 5I = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix}
$$

The first row says $-x + y = 0$, so $y = x$. The second row is $-2$ times the first, so it adds nothing new, which is why a free variable exists. Take $x = 1$: $v = (1, 1)$.

**Step 5, verify.**

- $Av = (4\cdot 1 + 1\cdot 1,\; 2\cdot 1 + 3\cdot 1) = (5, 5)$.
- $5v = (5, 5)$. ✓

**Steps 3 to 5, for $\lambda = 2$.**

$$
A - 2I = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix}
$$

Both rows say $2x + y = 0$, so $y = -2x$. Take $x = 1$: $v = (1, -2)$.

- $Av = (4 - 2,\; 2 - 6) = (2, -4)$.
- $2v = (2, -4)$. ✓

**Step 6, count.** Two eigenvalues and two independent directions were found for a 2×2 matrix, so nothing is missing.

### Faded Example

Now you fill in the gaps. Let $A = \begin{pmatrix} 2 & 3 \quad  1 & 4 \end{pmatrix}$.

> [!question]  
> Complete these steps by hand before opening the key.
>
> 1. Trace $t = $ ___ and determinant $d = $ ___.
> 2. Characteristic equation: $\lambda^2 - \_\_\lambda + \_\_ = 0$. Factor it and list the eigenvalues.
> 3. For the *smaller* eigenvalue, write $A - \lambda I$, solve for the null space, and choose a nonzero $v$.
> 4. Verify by computing $Av$ and $\lambda v$ separately.
> 5. Do the same for the larger eigenvalue.

> [!check]- Answer & Why
>
> 1. $t = 2 + 4 = 6$, $d = 8 - 3 = 5$.
> 2. $\lambda^2 - 6\lambda + 5 = (\lambda - 1)(\lambda - 5)$, so $\lambda = 1, 5$. Check: $1 + 5 = 6$ ✓ and $1\cdot 5 = 5$ ✓.
> 3. For $\lambda = 1$: $A - I = \begin{pmatrix} 1 & 3 \quad  1 & 3 \end{pmatrix}$, so $x + 3y = 0$ and $x = -3y$. Take $y = -1$: $v = (3, -1)$.
> 4. $Av = (6 - 3,\; 3 - 4) = (3, -1)$ and $1\cdot v = (3, -1)$ ✓.
> 5. For $\lambda = 5$: $A - 5I = \begin{pmatrix} -3 & 3 \quad  1 & -1 \end{pmatrix}$, so $x = y$ and $v = (1, 1)$. Then $Av = (2 + 3,\; 1 + 4) = (5, 5) = 5v$ ✓.
>
> **Why the steps work:** the trace and determinant fixed the polynomial before you did any algebra, so a wrong factorization would have shown up immediately. Any nonzero multiple of $v$ is equally valid, which is why $(-3, 1)$ would have been accepted too.

### Boundary Conditions & Failure Modes

The workflow reports problems honestly if you read its checks.

- **No real eigenvalues.** For $R = \begin{pmatrix} 0 & -1 \quad  1 & 0 \end{pmatrix}$ (a quarter-turn), $t = 0$ and $d = 1$, so $\lambda^2 + 1 = 0$. No real number solves this. Step 2 stops, and the right report is "no real eigen-directions": every vector gets turned.
- **Repeated eigenvalue, missing direction.** For $\begin{pmatrix} 2 & 1 \quad  0 & 2 \end{pmatrix}$, the polynomial is $(\lambda - 2)^2$. Then $A - 2I = \begin{pmatrix} 0 & 1 \quad  0 & 0 \end{pmatrix}$ forces $y = 0$, giving only the line through $(1, 0)$. Step 5 passes for that vector, but Step 6 fails: one direction was found for a double root.
- **No free variable in Step 3.** If $A - \lambda I$ row-reduces to a full set of pivots, the only solution is $v = 0$, which is not an eigenvector. Your $\lambda$ was wrong, so return to Step 2.
- **Step 5 fails.** If $Av$ is not a multiple of $v$, the arithmetic in Step 3 or 4 is off.
- **Step 2 sum or product check fails.** The error is in the polynomial or the factoring, so do not proceed.
- **3×3 matrices.** The same workflow applies, but the trace check covers all three eigenvalues and the determinant check is their triple product. Keep the characteristic polynomial factored when you can.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** Let $A = \begin{pmatrix} 3 & -2 \quad  1 & 0 \end{pmatrix}$. Run the full workflow, with no hints: both eigenvalues, one eigenvector for each, and a written verification of each pair.

> [!check]- Answer & Why  
> Trace $= 3$ and determinant $= 0\cdot 3 - (-2)(1) = 2$. The polynomial is $\lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$, so $\lambda = 1, 2$. Check: $1 + 2 = 3$ ✓ and $1\cdot 2 = 2$ ✓.
>
> - $\lambda = 1$: $A - I = \begin{pmatrix} 2 & -2 \quad  1 & -1 \end{pmatrix}$ gives $x = y$, so $v = (1, 1)$. Then $Av = (3 - 2,\; 1) = (1, 1) = 1\cdot v$ ✓.
> - $\lambda = 2$: $A - 2I = \begin{pmatrix} 1 & -2 \quad  1 & -2 \end{pmatrix}$ gives $x = 2y$, so $v = (2, 1)$. Then $Av = (6 - 2,\; 2) = (4, 2) = 2v$ ✓.
>
> Two eigenvalues and two independent directions, so the count is complete. Any nonzero multiples of these vectors are also correct.

> [!question]  
> **Novel case: audit someone else's answer.** A classmate claims that $B = \begin{pmatrix} 1 & 4 \quad  2 & 3 \end{pmatrix}$ has the eigenpairs $\lambda = 5$ with $v = (1, 1)$ and $\lambda = -1$ with $v = (1, -1)$. Without redoing the whole problem, decide which claim (if any) is wrong, and repair it.

> [!check]- Answer & Why  
> **Cheap check first.** Trace $= 4$ and determinant $= 3 - 8 = -5$. The claimed eigenvalues give $5 + (-1) = 4$ ✓ and $5\cdot(-1) = -5$ ✓. So the *eigenvalues* are plausible, and any error must be in a vector.
>
> **Verify each pair.**
>
> - $\lambda = 5$: $Bv = (1 + 4,\; 2 + 3) = (5, 5) = 5v$ ✓.
> - $\lambda = -1$: $Bv = (1 - 4,\; 2 - 3) = (-3, -1)$. But $-1\cdot(1, -1) = (-1, 1)$. These differ, so the second pair is wrong. ✗
>
> **Repair.** $B + I = \begin{pmatrix} 2 & 4 \quad  2 & 4 \end{pmatrix}$ gives $2x + 4y = 0$, so $x = -2y$. Take $y = -1$: $v = (2, -1)$. Then $Bv = (2 - 4,\; 4 - 3) = (-2, 1) = -1\cdot(2, -1)$ ✓.
>
> **Lesson:** the trace and determinant checks confirm eigenvalues only. Each eigenvector needs its own $Av$ versus $\lambda v$ comparison.

### Retention Anchors

**Decision triggers**

- A square matrix arrives and you must find eigen-directions: start with trace and determinant, then the characteristic equation.
- You need an eigenvector for a fixed $\lambda$: row-reduce $A - \lambda I$, never $A$.
- You have a candidate pair: compute $Av$ and $\lambda v$ separately and compare.

**Invariants**

- Eigenvalues sum to the trace and multiply to the determinant.
- Row operations on $A - \lambda I$ preserve its null space. Row operations on $A$ do not preserve its eigenvalues.
- An eigenvector is nonzero, and any nonzero multiple of it is equally valid.
- A repeated eigenvalue does not guarantee a repeated set of independent directions.

**Common error traps**

- Row-reducing $A$ and reading the diagonal as eigenvalues (the Entry Prediction trap).
- Accepting an eigenvector because its eigenvalue was correct, without checking $Av = \lambda v$.
- Treating $v = 0$ as a solution when the null space turns out trivial.
- Skipping the Step 6 count, which is the only step that exposes a missing direction.

**Next up (ch07.it01):** you now have a reliable way to produce eigenpairs. The next unit asks what you can *build* from them.

## Chapter 6 Synthesis: Eigenvalues and Eigenvectors

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Eigenvector: nonzero v where Av = λv<br/>(the line is preserved, λ is the stretch)"]
    B["Rewrite as (A - λI)v = 0<br/>with v nonzero"]
    C["A - λI is not invertible<br/>so det(A - λI) = 0"]
    D["Characteristic equation<br/>gives the eigenvalues λ"]
    E["Trace and determinant checks<br/>sum = tr(A), product = det(A)"]
    F["Discriminant sorts 2x2 cases<br/>rotation: none, shear: one, scaling: all"]
    G["3x3 case: expand, keep factors,<br/>set each factor to zero"]
    H["For each λ: row-reduce A - λI<br/>null space = eigenvectors"]
    I["Count free variables<br/>(line, plane, or missing direction)"]
    J["Verify: compute Av and λv<br/>and compare"]
    K["Next: build something from eigenpairs (Ch 7)"]

    A --> B --> C --> D
    D --> E
    D --> F
    D --> G
    E --> H
    F --> H
    G --> H
    H --> I --> J --> K
    J -. "mismatch: recheck λ and diagonal subtraction" .-> D
```

**Key Points**

- The whole chapter is one pipeline: *definition → rewrite → determinant → eigenvalues → null space → eigenvectors → verify*.
- The trace and determinant checks, the discriminant, and the free-variable count are three safety nets on that pipeline. Each catches a different kind of mistake.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Eigenvalue** vs **eigenvector** | You need the stretch factor $\lambda$ (a number) | You need the preserved direction $\mathbf v$ (a nonzero arrow) | Reporting a number when asked for a direction, or the reverse |
| **$\det A = 0$** vs **$\det(A-\lambda I)=0$** | Asking whether $A$ itself collapses space (then $0$ is an eigenvalue) | Finding *all* eigenvalues | Setting $\det A=0$ and calling the result "the eigenvalues" |
| **Row-reduce $A$** vs **row-reduce $A-\lambda I$** | Solving $A\mathbf x=\mathbf b$ | Finding eigenvectors for a known $\lambda$ | Reading eigenvalues off a reduced $A$, which row operations change |
| **Sum check** vs **product check** | Catching a wrong or missing eigenvalue by the total | Catching sign errors and the "diagonal guess" | Running only one check, so a specific error slips through |
| **Zero eigenvalue** vs **zero eigenvector** | $\lambda=0$ is allowed (it means collapse) | $\mathbf v=\mathbf 0$ is never allowed | Rejecting $\lambda=0$ or accepting $\mathbf v=\mathbf 0$ |
| **Repeated eigenvalue** vs **repeated direction** | $\Delta=0$ tells you the *number* repeats | Counting free variables tells you how many *directions* exist | Assuming a repeated eigenvalue gives a full plane (shear has only one line) |
| **Two real eigenvalues** vs **none** | $\Delta>0$: two independent lines | $\Delta<0$: no real eigen-directions (rotation) | Hunting for eigenvectors that do not exist |
| **Characteristic equation** vs **eigenvector step** | You are solving for $\lambda$ | You already have $\lambda$ and need $\mathbf v$ | Trying to find $\mathbf v$ before $\lambda$, or stopping after $\lambda$ |

**Key Points**

- When two ideas feel similar, ask: "Is this a number or a direction? Is it about $A$ or about $A-\lambda I$?"
- Every failure mode above is caught by the final substitution check $A\mathbf v=\lambda\mathbf v$.

### Interleaved Practice Set

> [!question]  
> **Problem 1 (checks + eigenvectors).** A student says the matrix $A=\begin{pmatrix}4&1\quad 2&3\end{pmatrix}$ has eigenvalues $4$ and $3$ because those are the diagonal entries. (a) Use the sum and product checks to test this claim. (b) Find the correct eigenvalues. (c) Find an eigenvector for the larger one.

> [!check]- Answer & Why  
> (a) The trace is $4+3=7$ and the determinant is $4\cdot3-1\cdot2=10$. The claimed values sum to $7$ (passes), but multiply to $12\neq10$ (fails). The diagonal only gives eigenvalues when the off-diagonal product is zero, and here $1\cdot 2\neq 0$.
>
> (b) $\lambda^2-7\lambda+10=0$ factors as $(\lambda-5)(\lambda-2)=0$, so $\lambda=5$ and $\lambda=2$.
>
> (c) For $\lambda=5$: $A-5I=\begin{pmatrix}-1&1\quad 2&-2\end{pmatrix}$, which reduces to the single condition $x=y$. An eigenvector is $\mathbf v=(1,1)$, and every nonzero multiple works. Check: $A(1,1)=(5,5)=5(1,1)$. ✓
>
> This is why you run **both** checks: the sum check alone would have let the wrong answer through.

> [!question]  
> **Problem 2 (the three motions).** Without finding eigenvectors, say how many independent eigen-directions each matrix has, and why:  
> $P=\begin{pmatrix}3&1\quad 0&3\end{pmatrix}$, $Q=\begin{pmatrix}3&0\quad 0&3\end{pmatrix}$, $R=\begin{pmatrix}0&-1\quad 1&0\end{pmatrix}$.  
> A classmate claims "a repeated eigenvalue always means one direction." Which matrix refutes that?

> [!check]- Answer & Why
>
> - **$P$:** trace $6$, determinant $9$, so $\Delta=36-36=0$ and $\lambda=3$ is repeated. $P-3I=\begin{pmatrix}0&1\quad 0&0\end{pmatrix}\neq0$, so there is only **one** direction, $(1,0)$. This is a shear, and it is defective.
> - **$Q$:** the same repeated $\lambda=3$, but $Q-3I=0$, so **every** direction is an eigenvector. This is uniform scaling.
> - **$R$:** trace $0$, determinant $1$, so $\Delta=-4<0$. There are **no** real eigen-directions. This is a 90° rotation.
>
> $Q$ refutes the classmate: it has a repeated eigenvalue *and* every direction. The rule is that a repeated eigenvalue gives two directions exactly when the matrix equals $\lambda I$.

> [!question]  
> **Problem 3 (3×3 with a missing direction).** Let $A=\begin{pmatrix}2&0&0\quad 0&3&1\quad 0&0&3\end{pmatrix}$. (a) Find the eigenvalues. (b) Check them with trace and determinant. (c) How many independent eigenvectors belong to $\lambda=3$?

> [!check]- Answer & Why  
> (a) Expanding along the first column leaves the factored form $(2-\lambda)(3-\lambda)^2=0$. Do not multiply it out. Setting each factor to zero gives $\lambda=2$ and $\lambda=3$ (appearing twice).
>
> (b) Trace $=2+3+3=8$, and the eigenvalues sum to $2+3+3=8$. ✓ Determinant $=2\cdot3\cdot3=18$, and the eigenvalues multiply to $2\cdot3\cdot3=18$. ✓
>
> (c) $A-3I=\begin{pmatrix}-1&0&0\quad 0&0&1\quad 0&0&0\end{pmatrix}$. This gives $x=0$ and $z=0$, with $y$ free. There is one free variable, so the eigenspace is a single line spanned by $(0,1,0)$. The factor $(3-\lambda)$ appears twice, but only **one** direction exists, so the matrix is defective. Eigenspace dimension lies between 1 and the number of times the factor repeats, and here it lands at 1.

> [!question]  
> **Problem 4 (zero is allowed, sometimes).** For $A=\begin{pmatrix}1&2\quad 2&4\end{pmatrix}$, a student says "$0$ cannot be an eigenvalue, because eigenvectors must be nonzero." (a) Is the student right? (b) Find both eigenvalues and an eigenvector for each. (c) What does the zero eigenvalue say about the motion?

> [!check]- Answer & Why  
> (a) No. The *vector* must be nonzero, but the *number* $\lambda$ may be zero.
>
> (b) Trace $=5$, determinant $=4-4=0$, so $\lambda^2-5\lambda=0$ and $\lambda=0$ or $\lambda=5$.
>
> - For $\lambda=0$: solve $A\mathbf v=\mathbf 0$, which gives $x+2y=0$, so $\mathbf v=(2,-1)$.
> - For $\lambda=5$: $A-5I=\begin{pmatrix}-4&2\quad 2&-1\end{pmatrix}$ gives $y=2x$, so $\mathbf v=(1,2)$. Check: $A(1,2)=(5,10)=5(1,2)$. ✓
>
> (c) $\det A=0$ means a zero eigenvalue, which means a collapse. Arrows along $(2,-1)$ are crushed to the origin, and everything else is squashed onto the line along $(1,2)$.

### Novel Transfer Challenge

> [!question]  
> Two towns, **A** and **B**, trade residents each year. Of the people living in A, $90\%$ stay and $10\%$ move to B. Of the people living in B, $50\%$ stay and $50\%$ move to A. Let $(a,b)$ be the numbers of people in A and B. One year of movement is
>
> $$
> \begin{pmatrix}a_{\text{new}}\\ b_{\text{new}}\end{pmatrix}=M\begin{pmatrix}a\\ b\end{pmatrix},\qquad M=\begin{pmatrix}0.9&0.5\\0.1&0.5\end{pmatrix}.
> $$
>
> (a) Find the eigenvalues of $M$ and check them. (b) Find a population split that does **not change** from year to year, and say what fraction of people live in each town. (c) Another direction has an eigenvalue below $1$. What happens to that part of the population as years pass?

> [!check]- Answer & Why  
> (a) Trace $=0.9+0.5=1.4$ and determinant $=0.45-0.05=0.4$. So $\lambda^2-1.4\lambda+0.4=0$, which factors as $(\lambda-1)(\lambda-0.4)=0$. The eigenvalues are $\lambda=1$ and $\lambda=0.4$. Check: the sum is $1.4$ ✓ and the product is $0.4$ ✓.
>
> (b) A split that never changes is an arrow with $M\mathbf v=1\cdot\mathbf v$, so it is an eigenvector for $\lambda=1$. Then $M-I=\begin{pmatrix}-0.1&0.5\quad 0.1&-0.5\end{pmatrix}$ gives $a=5b$, so $\mathbf v=(5,1)$. Check: $M(5,1)=(4.5+0.5,\,0.5+0.5)=(5,1)$. ✓ Out of every $6$ people, $5$ live in A and $1$ lives in B, so the steady split is $\tfrac56$ in A and $\tfrac16$ in B. Any multiple of $(5,1)$ is the same split with a different total population.
>
> (c) For $\lambda=0.4$, $M-0.4I=\begin{pmatrix}0.5&0.5\quad 0.1&0.1\end{pmatrix}$ gives $a=-b$, so $\mathbf v=(1,-1)$. Check: $M(1,-1)=(0.4,-0.4)=0.4(1,-1)$. ✓ This direction is the *imbalance* between towns. Since $0<0.4<1$, it **shrinks** by a factor of $0.4$ each year (the "shrinks" case from the first unit), so any lopsided starting split drifts toward the steady $5:1$ split.
>
> **Why this synthesis works:** the characteristic equation and both checks give the eigenvalues, null spaces give the directions, and reading $\lambda$ (stay, shrink) turns the numbers into a story about the towns.

**Next Steps**

- Before Chapter 7, redo Problem 3 without looking, using only the decision triggers: stop at the factored form, count free variables, and verify with trace and determinant.
- Chapter 7 starts from a reliable eigenpair procedure and asks what you can *build* from the pairs.


# Eigen-Decomposition

## Change of Basis

## Change of Basis

### Advance Organizer

**Where this fits.** In earlier units you described a motion (a matrix $A$) using the standard grid, where every address is "so many steps along $\mathbf{e}_1$, so many along $\mathbf{e}_2$". You also learned that any basis can serve as a grid (*Basis and Coordinates*), and that the inverse of a matrix undoes it (*Inverse Matrices*). This unit joins those two ideas.

**The problem it solves.** The same motion can look messy in one grid and simple in another. Before we can pick a better grid, we need a reliable way to:

1. translate a vector's address from one grid to the other, and
2. rewrite a matrix so that it works on addresses in the new grid.

The next unit (ch07.it02) uses this translation tool to ask which grid makes a matrix easiest to read. Here we build the tool and practice it until it is reliable.

**Jargon check.** "Standard coordinates" means addresses on the usual grid, built from $\mathbf{e}_1=(1,0)$ and $\mathbf{e}_2=(0,1)$. "$B$-coordinates" means addresses on the grid built from a basis $B=\{\mathbf{b}_1,\mathbf{b}_2\}$. We write $[\mathbf{v}]_B$ for the $B$-coordinates of $\mathbf{v}$. **The order of the basis vectors matters**, so we always list them as $\mathbf{b}_1$ first, $\mathbf{b}_2$ second.

> [!question] Entry Prediction  
> Take the basis $\mathbf{b}_1=(2,1)$, $\mathbf{b}_2=(1,1)$. A vector $\mathbf{v}$ has $B$-coordinates $[\mathbf{v}]_B=(3,-2)$, meaning "three copies of $\mathbf{b}_1$, then two copies of $\mathbf{b}_2$ backwards."
>
> Before reading on, predict: what are the standard coordinates of $\mathbf{v}$? And can you think of one matrix, built only from $\mathbf{b}_1$ and $\mathbf{b}_2$, that would do this conversion for any recipe?

> [!check]- Answer & Why  
> $\mathbf{v}=3\mathbf{b}_1-2\mathbf{b}_2=3(2,1)-2(1,1)=(6-2,\,3-2)=(4,1)$.
>
> The conversion is a linear combination of $\mathbf{b}_1$ and $\mathbf{b}_2$, which is exactly what "matrix times vector = combination of columns" computes. So the matrix with $\mathbf{b}_1$ and $\mathbf{b}_2$ as its columns does the job. That matrix is $P$, defined below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to give directions

Imagine a city with a regular street grid. You tell a friend where a café is: "4 blocks east, 1 block north." Another friend uses two main roads instead. Road 1 climbs 2 blocks north for every 1... more simply, step along Road 1 by $(2,1)$ and along Road 2 by $(1,1)$. This friend says: "3 steps along Road 1, then 2 steps backwards along Road 2."

Both directions reach the **same café**. Only the *recipe* differs. Translating between the two recipes does not move the café.

#### Representational: the picture and the table

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 190" role="img" width="100%" style="max-width:420px">  
<title>One point, two routes: standard coordinates and B-coordinates (svg_diagram)</title>  
<line x1="30" y1="150" x2="290" y2="150" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="150" x2="30" y2="10" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="150" x2="240" y2="45" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<line x1="240" y1="45" x2="170" y2="115" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#ah)" />  
<line x1="30" y1="150" x2="170" y2="115" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="110" y="78" font-size="11" fill="currentColor">3·b₁</text>  
<text x="215" y="95" font-size="11" fill="currentColor">−2·b₂</text>  
<text x="175" y="132" font-size="11" fill="currentColor">v = (4, 1)</text>  
<text x="34" y="164" font-size="10" fill="currentColor">origin</text>  
</svg>

The thick arrow is $\mathbf{v}$ itself. The solid-then-dashed route is the $B$-recipe: three $\mathbf{b}_1$-steps, then two backwards $\mathbf{b}_2$-steps. The arrow is the same; only the route to it changes.

|  | Standard grid | $B$-grid |
| --- | --- | --- |
| Recipe for $\mathbf{v}$ | $(4,1)$ | $(3,-2)$ |
| Meaning | $4\mathbf{e}_1+1\mathbf{e}_2$ | $3\mathbf{b}_1-2\mathbf{b}_2$ |

#### Abstract: the rule

Put the basis vectors in the columns of the **basis matrix**:

$$
P=\begin{bmatrix}\mathbf{b}_1 & \mathbf{b}_2\end{bmatrix}=\begin{bmatrix}2&1\\1&1\end{bmatrix}
$$

Because a matrix times a vector is a combination of the matrix's columns,

$$
P\,[\mathbf{v}]_B=\mathbf{v}\qquad\text{(recipe in, vector out in standard coordinates).}
$$

Since $\mathbf{b}_1,\mathbf{b}_2$ are independent, $\det P\neq 0$, so $P^{-1}$ exists and undoes $P$:

$$
[\mathbf{v}]_B=P^{-1}\mathbf{v}.
$$

So $P^{-1}$ is the **coordinate translator**: it takes a standard address and returns the recipe in the $B$-grid.

---

#### Worked Example 1: translating a vector both ways

**Goal.** Convert $\mathbf{v}=(4,1)$ into $B$-coordinates, then back.

**Step 1: find $P^{-1}$.** For $2\times2$ matrices, $\det P=2\cdot1-1\cdot1=1$, and the inverse formula swaps the diagonal, negates the off-diagonal entries, and divides by the determinant:

$$
P^{-1}=\frac{1}{1}\begin{bmatrix}1&-1\\-1&2\end{bmatrix}.
$$

*Why:* we want the undo-machine for $P$, and this formula produces it.

**Step 2: translate to $B$.**

$$
P^{-1}\begin{bmatrix}4\\1\end{bmatrix}=\begin{bmatrix}1\cdot4-1\cdot1\\-1\cdot4+2\cdot1\end{bmatrix}=\begin{bmatrix}3\\-2\end{bmatrix}.
$$

*Why:* this reproduces the recipe $(3,-2)$ from the entry prediction, as it must.

**Step 3: translate back (check).**

$$
P\begin{bmatrix}3\\-2\end{bmatrix}=\begin{bmatrix}2\cdot3+1\cdot(-2)\\1\cdot3+1\cdot(-2)\end{bmatrix}=\begin{bmatrix}4\\1\end{bmatrix}.\ \checkmark
$$

---

### First-Principles Mechanism & Misconceptions

#### From vectors to motions: "translate, act, translate back"

A matrix $A$ is a motion described in standard coordinates: it takes standard addresses in and returns standard addresses out. Suppose we hold a vector as a $B$-recipe $[\mathbf{v}]_B$ and want the $B$-recipe of the moved vector, $[A\mathbf{v}]_B$. We cannot feed a $B$-recipe straight into $A$, because $A$ expects standard addresses. So we use three machines in order:

1. **Translate** the recipe into standard coordinates: apply $P$.
2. **Act**: apply $A$.
3. **Translate back** into a $B$-recipe: apply $P^{-1}$.

Matrices act right to left, as in *Multiplication as Composition*. Machine 1 is written rightmost:

$$
A_B \;=\; P^{-1}\,A\,P.
$$

Here $A_B$ is the **same motion described in $B$-coordinates**. It takes $[\mathbf{v}]_B$ in and returns $[A\mathbf{v}]_B$ out.

```mermaid
flowchart LR
  V["v in standard coordinates"] -->|"apply A"| AV["Av in standard coordinates"]
  VB["[v]_B in B-coordinates"] -->|"P: build the vector"| V
  AV -->|"P inverse: read the recipe"| AVB["[Av]_B in B-coordinates"]
  VB -.->|"A_B = P inverse A P, the whole trip"| AVB
```

The solid path goes up through $P$, across through $A$, and back down through $P^{-1}$. The dotted arrow is that whole trip packed into one matrix.

#### Worked Example 2: the quarter-turn seen from the $B$-grid

Let $A=\begin{bmatrix}0&-1\quad 1&0\end{bmatrix}$ (rotation by $90^\circ$) and use the same $P$.

**Step 1: compute $AP$ (act on the basis vectors).** Each column of $AP$ is $A$ applied to a column of $P$:

$$
A\mathbf{b}_1=A(2,1)=(-1,2),\qquad A\mathbf{b}_2=A(1,1)=(-1,1),\qquad AP=\begin{bmatrix}-1&-1\\2&1\end{bmatrix}.
$$

**Step 2: translate the result back with $P^{-1}$.**

$$
A_B=P^{-1}(AP)=\begin{bmatrix}1&-1\\-1&2\end{bmatrix}\begin{bmatrix}-1&-1\\2&1\end{bmatrix}=\begin{bmatrix}-3&-2\\5&3\end{bmatrix}.
$$

**Step 3: verify with a test vector.** Take the recipe $[\mathbf{v}]_B=(1,0)$, which is the vector $\mathbf{b}_1=(2,1)$. Rotating gives $(-1,2)$. Its $B$-recipe is $P^{-1}(-1,2)=(-1-2,\;1+4)=(-3,5)$. The first column of $A_B$ is $(-3,5)$. $\checkmark$

**Why this works as a second reading.** Column $j$ of $A_B$ is the $B$-recipe of $A\mathbf{b}_j$. That is the same "columns are landing places" idea as before, with landings reported in $B$-addresses.

**Sanity check.** The original $A$ has trace $0$ and determinant $1$. So does $A_B$: $-3+3=0$ and $(-3)(3)-(-2)(5)=1$. A motion keeps these numbers whichever grid describes it, so this is a quick way to catch arithmetic slips.

#### Faded Example: a shear in the $B$-grid

Let $S=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ and use the same $P$ and $P^{-1}$.

**Step 1 (done for you).** $S\mathbf{b}_1=(3,1)$ and $S\mathbf{b}_2=(2,1)$, so $SP=\begin{bmatrix}3&2\quad 1&1\end{bmatrix}$.

> [!question] Step 2 (yours)  
> Compute $S_B=P^{-1}(SP)$.

> [!check]- Answer & Why
>
> $$
> S_B=\begin{bmatrix}1&-1\\-1&2\end{bmatrix}\begin{bmatrix}3&2\\1&1\end{bmatrix}=\begin{bmatrix}3-1&2-1\\-3+2&-2+2\end{bmatrix}=\begin{bmatrix}2&1\\-1&0\end{bmatrix}.
> $$
>
> Each column is the $B$-recipe of $S$ applied to a basis vector. This is the translate-back step done on both columns at once.

> [!question] Step 3 (yours)  
> Verify $S_B$ using the test recipe $(0,1)$, which is the vector $\mathbf{b}_2$. Compute $S\mathbf{b}_2$, convert it to a $B$-recipe, and compare with the second column of $S_B$.

> [!check]- Answer & Why  
> $S\mathbf{b}_2=(2,1)$, which is exactly $\mathbf{b}_1$, so its $B$-recipe is $(1,0)$. Computing it: $P^{-1}(2,1)=(2-1,\,-2+2)=(1,0)$. The second column of $S_B$ is $(1,0)$. $\checkmark$
>
> A match between the two routes shows that the arithmetic and the order of the three machines are both right.

#### Misconception: "P converts standard coordinates into $B$-coordinates"

> [!question] Predict  
> A classmate says: "$P$ holds the new basis, so $P$ turns a standard address into a $B$-address." Test this on $\mathbf{b}_1$ itself. In standard coordinates $\mathbf{b}_1=(2,1)$, and its $B$-recipe should obviously be $(1,0)$ (one $\mathbf{b}_1$, zero $\mathbf{b}_2$). What does $P(2,1)$ give?

> [!check]- Refute & Repair  
> **Refute.** $P(2,1)=(2\cdot2+1\cdot1,\;1\cdot2+1\cdot1)=(5,3)\neq(1,0)$. The claim fails on the simplest possible test.
>
> **Repair.** $P$ works in the other direction. Feed it the recipe $(1,0)$ and it returns the first column, $\mathbf{b}_1=(2,1)$. So $P$ turns $B$-recipes into standard addresses. The conversion the classmate wanted is $P^{-1}$: $P^{-1}(2,1)=(1\cdot2-1\cdot1,\;-2+2)=(1,0)$. $\checkmark$
>
> **Memory aid.** $P$ *builds* the vector from its recipe, and $P^{-1}$ *reads* the recipe off the vector.

**Boundary conditions.**

- If the columns of $P$ were dependent, for instance $(1,2)$ and $(2,4)$, then $\det P=0$, no $P^{-1}$ exists, and recipes would not be unique. We need a genuine basis.
- If $B$ is the standard basis, $P=I$ and nothing changes.
- Swapping the order of $\mathbf{b}_1,\mathbf{b}_2$ swaps the columns of $P$ and changes every recipe accordingly.

---

### Contrasting Cases

| Case | Motion $A$ | Basis | Computation | Result in new grid |
| --- | --- | --- | --- | --- |
| 1 | Quarter-turn | $B=\{(2,1),(1,1)\}$ | $P^{-1}AP$ | $\begin{bmatrix}-3&-2\quad 5&3\end{bmatrix}$ |
| 2 | Shear $S$ | $B$ (same) | $P^{-1}SP$ | $\begin{bmatrix}2&1\quad -1&0\end{bmatrix}$ |
| 3 | Quarter-turn | $C=\{(1,0),(1,1)\}$, so $P=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ | $P^{-1}AP$ | $\begin{bmatrix}-1&-2\quad 1&1\end{bmatrix}$ |
| Non-example 1 | Quarter-turn | $B$ | $P\,A\,P^{-1}$ (wrong order) | $\begin{bmatrix}3&-5\quad 2&-3\end{bmatrix}$ |
| Non-example 2 | Any | $\{(1,2),(2,4)\}$ | $P^{-1}$ | does not exist ($\det P=0$) |

**What to notice.**

- **Cases 1 and 3** describe the *same* quarter-turn in two different grids and produce two different matrices. A matrix is a description of a motion relative to a grid, not the motion itself.
- **Cases 1 and 2** share the grid but change the motion, so the matrices differ.
- **Non-example 1 fails the test vector.** If $PAP^{-1}$ were $A_B$, then recipe $(1,0)$ should map to $(-3,5)$. Instead it gives $(3,2)$. The wrong order puts $P^{-1}$ first, which feeds a $B$-recipe into a machine that expects a standard address and reads it backwards.
- **Non-example 2** fails before any multiplication: the vectors do not form a basis.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> With $B=\{(2,1),(1,1)\}$, say in words what $P$ does and what $P^{-1}$ does, and then write $A_B$ in terms of $A$, $P$, and $P^{-1}$. Which of the three machines acts first when $A_B$ is applied to a $B$-recipe?

> [!check]- Answer & Why  
> $P$ turns a $B$-recipe into standard coordinates. $P^{-1}$ turns standard coordinates into a $B$-recipe. $A_B=P^{-1}AP$. In a product, the rightmost matrix acts first, so $P$ acts first: the recipe must become a standard address before $A$, which only understands standard addresses, can use it. $P^{-1}$ acts last to report the answer as a recipe again.

> [!question] Discrimination  
> A vector has standard coordinates $(5,3)$. A student computes $P(5,3)$ and reports $(13,8)$ as its $B$-coordinates. Is that right? Find the correct $B$-coordinates and check your answer.

> [!check]- Answer & Why  
> No. The student used $P$ where $P^{-1}$ is needed (the same error as the misconception above). Correct: $P^{-1}(5,3)=(1\cdot5-1\cdot3,\;-5+2\cdot3)=(2,1)$. Check by rebuilding: $2(2,1)+1(1,1)=(5,3)$. $\checkmark$ The reported $(13,8)$ is the standard address of the vector with $B$-recipe $(5,3)$, which is a different vector.

> [!question] Novel transfer  
> Use the new basis $D=\{(1,1),(0,1)\}$, so $P=\begin{bmatrix}1&0\quad 1&1\end{bmatrix}$, and the horizontal shear $A=\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$.  
> (a) Find $P^{-1}$. (b) Compute $A_D=P^{-1}AP$. (c) Verify it with the test recipe $(1,0)$.

> [!check]- Answer & Why  
> (a) $\det P=1$, so $P^{-1}=\begin{bmatrix}1&0\quad -1&1\end{bmatrix}$.
>
> (b) $AP$ has columns $A(1,1)=(3,1)$ and $A(0,1)=(2,1)$, so $AP=\begin{bmatrix}3&2\quad 1&1\end{bmatrix}$. Then
>
> $$
> A_D=\begin{bmatrix}1&0\\-1&1\end{bmatrix}\begin{bmatrix}3&2\\1&1\end{bmatrix}=\begin{bmatrix}3&2\\-2&-1\end{bmatrix}.
> $$
>
> (c) Recipe $(1,0)$ is the vector $(1,1)$. Then $A(1,1)=(3,1)$, and $P^{-1}(3,1)=(3,\,-3+1)=(3,-2)$. The first column of $A_D$ is $(3,-2)$. $\checkmark$
>
> Quick extra check: trace $=3-1=2$ and determinant $=-3+4=1$, matching $A$.

> [!question] Spiral link  
> (From *Multiplication as Composition* and *Inverse Matrices*.) Explain in one or two sentences why $P^{-1}AP$ is a composition of three transformations, and why the inverse is exactly the right "undo" for the first one. Then say what you would expect $P^{-1}AP$ to equal if $A=I$ (the motion that does nothing), and why.

> [!check]- Answer & Why  
> Each of $P$, $A$, $P^{-1}$ is a transformation of the plane, and multiplying matrices composes them right to left. $P^{-1}$ is the exact undo of $P$ because $P^{-1}P=I$, so translating to standard coordinates and then back leaves a recipe unchanged.
>
> For $A=I$: $P^{-1}IP=P^{-1}P=I$. Doing nothing looks like doing nothing in every grid, so the identity matrix describes it in every basis.

---

### Retention Anchors

**Lean primitives**

- $P=[\mathbf{b}_1\ \mathbf{b}_2]$: the basis vectors sit in the columns, in the chosen order.
- $P$: $B$-recipe → standard coordinates. $P^{-1}$: standard coordinates → $B$-recipe.
- $A_B=P^{-1}AP$ is the same motion written for $B$-recipes.

**Causal edges**

- $A$ only understands standard addresses, so a recipe must first go through $P$ → this is why $P$ is the rightmost factor.
- The output of $A$ is a standard address, and we want a recipe → this is why $P^{-1}$ comes last, on the left.
- Column $j$ of $A_B$ is the $B$-recipe of $A\mathbf{b}_j$ → a second, independent way to compute or check $A_B$.
- A true basis means $\det P\neq0$ → $P^{-1}$ exists and recipes are unique.
- Trace and determinant are the same for $A$ and $A_B$ in all our examples → a fast sanity check on arithmetic.

**Refuted misconception**

- *"$P$ converts standard coordinates into new-basis coordinates."* False: $P(2,1)=(5,3)$, not $(1,0)$. $P$ builds vectors from recipes; $P^{-1}$ reads recipes from vectors.
- *"$PAP^{-1}$ and $P^{-1}AP$ are interchangeable."* False: the wrong order fails the test vector (it gives $(3,2)$ instead of $(-3,5)$).

**Next:** ch07.it02 uses this translation to ask which grid makes a motion's matrix simplest to read.

## Diagonalization

## Diagonalization

### Advance Organizer

**Where this sits.** This is chapter 7 (Eigen-Decomposition), unit 2. You can already find eigenvalues and eigenvectors. This unit packs them into one equation that rewrites the matrix itself. Everything uses real numbers.

**What you are bringing:**

- **Change of Basis (ch07.it01):** a matrix $P$ whose columns form a basis turns coordinates in that basis into standard coordinates, and $P^{-1}$ translates back.
- **Finding Eigenvectors (ch06.it03):** for each root $\lambda$ of the characteristic polynomial, the eigenvectors are the nonzero vectors in the null space of $A-\lambda I$.
- **Missing and Repeated Eigen-Directions (ch06.it05):** a repeated eigenvalue can give fewer independent eigenvectors than its repeat count (a defective matrix), and a rotation can give none.

**The problem.** Most matrices mix coordinates: each output entry depends on several input entries, so the motion is hard to picture. A **diagonal matrix** is a square matrix whose entries off the main diagonal (top-left to bottom-right) are all zero. It mixes nothing and simply scales each coordinate on its own. This unit shows when a matrix $A$ can be rewritten as a diagonal matrix wrapped in a change of basis, and gives a recipe whose last step rebuilds $A$ as a check.

**New ideas (three):** diagonal matrix, the matching equation $AP=PD$, and the diagonalizability condition.

> [!question] Entry Prediction  
> $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$ satisfies $A\begin{bmatrix}1\quad 1\end{bmatrix}=5\begin{bmatrix}1\quad 1\end{bmatrix}$ and $A\begin{bmatrix}1\quad -2\end{bmatrix}=2\begin{bmatrix}1\quad -2\end{bmatrix}$. Place these two eigenvectors side by side as the columns of $P$.
>
> 1. Without multiplying $A$ into $P$ entry by entry, predict column 1 and column 2 of $AP$.
> 2. Predict a very simple matrix $M$ for which $PM$ equals $AP$.
>
> Commit to both guesses before opening the answer.

> [!check]- Answer & Why  
> Column 1 of $AP$ is $A$ applied to column 1 of $P$, which is $5v_1=(5,5)$. Column 2 is $2v_2=(2,-4)$. So $AP=\begin{bmatrix}5&2\quad 5&-4\end{bmatrix}$, which is $P$'s own columns, each scaled by its eigenvalue.
>
> The matrix $M=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$ works. The columns of $PM$ are $P$ applied to the columns of $M$, so $P(5,0)=5v_1$ and $P(0,2)=2v_2$. A matrix with zeros everywhere except the eigenvalues on its diagonal gives "5 copies of column 1" and "2 copies of column 2". That is exactly what the eigenvector equations produce.

### Concrete-to-Abstract Model

#### Grounded case: the stretch you can see

Use the same $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$ with eigenpairs $\lambda_1=5,\ v_1=(1,1)$ and $\lambda_2=2,\ v_2=(1,-2)$. Geometrically, $A$ stretches the line through $v_1$ by a factor of 5 and the line through $v_2$ by a factor of 2. The two vectors are independent, so they form a basis of the plane. Every vector is a combination of them, and linearity says $A$'s action on any vector follows from those two stretches.

Take $x=(3,0)$ and do three moves by hand:

| Move | What happens | Result |
| --- | --- | --- |
| 1. Split | Write $x$ as a combination of $v_1,v_2$: $(3,0)=2v_1+1v_2$ | coordinates $(2,1)$ |
| 2. Stretch | Multiply each coordinate by its own eigenvalue | $(2\cdot5,\ 1\cdot2)=(10,2)$ |
| 3. Recombine | $10v_1+2v_2=(10,10)+(2,-4)$ | $(12,6)$ |

Direct check: $A(3,0)=(4\cdot3,\ 2\cdot3)=(12,6)$ ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 310" width="100%" style="max-width:560px" role="img" aria-label="Splitting x = (3,0) along the two eigen-directions, stretching each piece, and recombining (svg_diagram)" font-family="sans-serif" font-size="11" fill="currentColor">  
<title>Split x along the two eigen-directions, stretch each piece, recombine (svg_diagram)</title>  
<line x1="20" y1="210" x2="300" y2="210" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="30" y1="5" x2="30" y2="300" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="30" y1="210" x2="70" y2="290" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="2 4" />  
<line x1="30" y1="210" x2="70" y2="170" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<line x1="70" y1="170" x2="90" y2="210" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<line x1="30" y1="210" x2="230" y2="10" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<line x1="230" y1="10" x2="270" y2="90" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<circle cx="90" cy="210" r="2.5" />  
<circle cx="270" cy="90" r="2.5" />  
<text x="50" y="164">2v₁</text>  
<text x="92" y="186">v₂</text>  
<text x="96" y="228">x = (3,0)</text>  
<text x="210" y="24" text-anchor="end">10v₁</text>  
<text x="258" y="52">2v₂</text>  
<text x="276" y="92">Ax = (12,6)</text>  
<text x="276" y="106">= 10v₁ + 2v₂</text>  
<text x="120" y="130">line of v₁, λ = 5</text>  
<text x="76" y="288">line of v₂, λ = 2</text>  
<text x="200" y="262">thin arrows: x = 2v₁ + v₂</text>  
<text x="200" y="278">thick arrows: stretched pieces, 10v₁ + 2v₂</text>  
</svg>

The thin path reaches $x$ by going $2v_1$ then $v_2$. The thick path keeps the same recipe but stretches each piece along its own line, and it lands on $Ax$.

#### From three moves to three matrices

Each move is a matrix multiplication you already know:

- **Split** is multiplication by $P^{-1}$, the coordinate translator. $P^{-1}(3,0)=(2,1)$.
- **Stretch** is multiplication by $D=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$, a diagonal matrix. It sends $(c_1,c_2)\mapsto(5c_1,\,2c_2)$, so no coordinate touches another.
- **Recombine** is multiplication by $P$, the translator back to standard coordinates.

```mermaid
flowchart LR
    X["x<br/>standard coordinates"] -->|"P⁻¹ : split into eigenvector coordinates"| C["c = P⁻¹x<br/>(2, 1) for x = (3, 0)"]
    C -->|"D : scale each coordinate"| S["Dc<br/>(10, 2)"]
    S -->|"P : recombine"| Y["Ax<br/>(12, 6)"]
    X -.->|"A : the same motion in one step"| Y
```

Spiral link, Multiplication as Composition (ch04.it01): a composition applies its rightmost matrix first, so the three moves read as $A=P\,D\,P^{-1}$. This is the "same motion in new coordinates" idea from ch07.it01, with the new basis chosen so the motion becomes diagonal.

#### Why the matching equation holds

Let $A$ be $n\times n$ with eigenpairs $Av_j=\lambda_jv_j$ for $j=1,\dots,n$. Put the eigenvectors in the columns of $P$, and put the eigenvalues on the diagonal of $D$ in the **same order**. Compare the two products column by column.

- **Column $j$ of $AP$:** $A$ applied to column $j$ of $P$, so $Av_j=\lambda_jv_j$.
- **Column $j$ of $PD$:** $P$ applied to column $j$ of $D$, which is $\lambda_je_j$. Since $Pe_j=v_j$, this gives $P(\lambda_je_j)=\lambda_jv_j$.

Every column agrees, so

$$
AP=PD
$$

If $P$ is invertible, multiply on the right by $P^{-1}$:

$$
A=PDP^{-1}\qquad\text{equivalently}\qquad P^{-1}AP=D
$$

> **Invariant.** Column $j$ of $P$ and diagonal entry $j$ of $D$ always come from one eigenpair, and $P$ must be invertible.

#### The diagonalizability condition

$A$ is **diagonalizable** when some invertible $P$ and diagonal $D$ satisfy $A=PDP^{-1}$.

**Condition:** an $n\times n$ matrix $A$ is diagonalizable exactly when it has $n$ linearly independent eigenvectors. Equivalently, the eigenspace dimensions, summed over the distinct eigenvalues, total $n$.

- **Needed:** $AP=PD$ forces every column of $P$ to be an eigenvector (column $j$ says $Ap_j=d_jp_j$). $P$ is invertible, so its $n$ columns are independent.
- **Enough:** $n$ independent vectors in $n$ dimensions form a basis, so the matrix holding them as columns is invertible.

**Shortcut, with a symbolic argument.** Suppose $v_1,v_2$ belong to different eigenvalues $\lambda_1\neq\lambda_2$, and suppose $v_2=cv_1$. Applying $A$ gives $\lambda_2cv_1=c\lambda_1v_1$, so $c(\lambda_2-\lambda_1)v_1=0$. Since $v_1\neq 0$ and $\lambda_2\neq\lambda_1$, this forces $c=0$, which makes $v_2=0$. That is impossible for an eigenvector. So different eigenvalues give independent eigenvectors. In general, if $A$ has $n$ distinct eigenvalues, then $A$ is diagonalizable. The converse is false, as the misconception repair below shows.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: diagonalize $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$, then rebuild it

**Step 1: Eigenvalues.** For a 2×2 matrix the characteristic polynomial is $\lambda^2-(\text{trace})\lambda+\det$. Here the trace is $7$ and the determinant is $4\cdot3-1\cdot2=10$:

$$
\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)
$$

*Why:* eigenvalues are the $\lambda$ that make $A-\lambda I$ collapse (determinant zero), so they are the roots. *Check:* $5+2=7$ (trace) and $5\cdot2=10$ (determinant).

**Step 2: Eigenvectors, one eigenvalue at a time.** Take the null space of $A-\lambda I$.

- $\lambda=5$: $\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$ gives $-x+y=0$, so $v_1=(1,1)$.
- $\lambda=2$: $\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$ gives $2x+y=0$, so $v_2=(1,-2)$.

*Why:* each matrix has dependent rows, which is the signature of a nonzero null space.

**Step 3: Fix one order and build $P$ and $D$ from the same list.**

| Slot | Eigenvalue | Eigenvector | Used as |
| --- | --- | --- | --- |
| 1 | 5 | $(1,1)$ | column 1 of $P$ and diagonal entry 1 of $D$ |
| 2 | 2 | $(1,-2)$ | column 2 of $P$ and diagonal entry 2 of $D$ |

$$
P=\begin{bmatrix}1&1\\1&-2\end{bmatrix},\qquad D=\begin{bmatrix}5&0\\0&2\end{bmatrix}
$$

*Why one list:* in $AP=PD$, entry $d_j$ scales column $j$ of $P$, so each slot must hold a single eigenpair.

**Step 4: Check the matching equation.**

$$
AP=\begin{bmatrix}A(1,1)\mid A(1,-2)\end{bmatrix}=\begin{bmatrix}5&2\\5&-4\end{bmatrix},\qquad PD=\begin{bmatrix}5\cdot(1,1)\mid 2\cdot(1,-2)\end{bmatrix}=\begin{bmatrix}5&2\\5&-4\end{bmatrix}\ ✓
$$

*Why:* right-multiplying by $D$ scales the columns of $P$. This is the quick way to compute $PD$.

**Step 5: Invert $P$.** Use the 2×2 formula $\frac{1}{ad-bc}\begin{bmatrix}d&-b\quad -c&a\end{bmatrix}$. Here $\det P=1\cdot(-2)-1\cdot1=-3$, which is nonzero, so $P$ is invertible:

$$
P^{-1}=\frac{1}{-3}\begin{bmatrix}-2&-1\\-1&1\end{bmatrix}=\frac13\begin{bmatrix}2&1\\1&-1\end{bmatrix}
$$

**Step 6: Rebuild $A$.** Since $PD=AP$, compute $(PD)P^{-1}$:

$$
\begin{bmatrix}5&2\\5&-4\end{bmatrix}\cdot\frac13\begin{bmatrix}2&1\\1&-1\end{bmatrix}=\frac13\begin{bmatrix}12&3\\6&9\end{bmatrix}=\begin{bmatrix}4&1\\2&3\end{bmatrix}=A\ ✓
$$

Getting $A$ back confirms the eigenpairs, the order, and the inverse together.

#### Faded Practice

Let $A=\begin{bmatrix}1&2\quad 0&3\end{bmatrix}$. Its characteristic polynomial is $(1-\lambda)(3-\lambda)$ by the triangular shortcut, so the eigenvalues are $1$ and $3$. For $\lambda=1$, $A-I=\begin{bmatrix}0&2\quad 0&2\end{bmatrix}$ gives $v_1=(1,0)$.

> [!question]  
> **Faded step 1.** Find the eigenvector for $\lambda=3$. Then write $P$ and $D$ so that slot 1 is $\lambda=1$ and slot 2 is $\lambda=3$.

> [!check]- Answer & Why  
> $A-3I=\begin{bmatrix}-2&2\quad 0&0\end{bmatrix}$ gives $-2x+2y=0$, so $x=y$ and $v_2=(1,1)$. The row of zeros means $y$ is free, which confirms a nonzero null space.
>
> $$
> P=\begin{bmatrix}1&1\\0&1\end{bmatrix},\qquad D=\begin{bmatrix}1&0\\0&3\end{bmatrix}
> $$
>
> Column 1 pairs with $\lambda=1$ and column 2 pairs with $\lambda=3$, one list for both matrices.

> [!question]  
> **Faded step 2.** Verify $AP=PD$ by computing both sides. Then compute $P^{-1}$ and rebuild $A$ as $(PD)P^{-1}$.

> [!check]- Answer & Why  
> $A(1,0)=(1,0)$ and $A(1,1)=(1+2,\ 3)=(3,3)$, so $AP=\begin{bmatrix}1&3\quad 0&3\end{bmatrix}$. Scaling the columns of $P$ by $1$ and $3$ gives the same $PD$ ✓.  
> $\det P=1$, so $P^{-1}=\begin{bmatrix}1&-1\quad 0&1\end{bmatrix}$. Then
>
> $$
> \begin{bmatrix}1&3\\0&3\end{bmatrix}\begin{bmatrix}1&-1\\0&1\end{bmatrix}=\begin{bmatrix}1&2\\0&3\end{bmatrix}=A\ ✓
> $$
>
> The rebuild matching $A$ is the proof that the pairing and the inverse are both right.

#### Misconception Repair 1: "The order in $D$ doesn't have to match the order of the eigenvectors in $P$"

> [!question]  
> Keep $P=\begin{bmatrix}1&1\quad 1&-2\end{bmatrix}$ from the worked example, but write $D=\begin{bmatrix}2&0\quad 0&5\end{bmatrix}$ (eigenvalues swapped, columns not). Predict whether $PDP^{-1}$ is still $A$, then compute it.

> [!check]- Answer & Why  
> It is not $A$. $PD$ scales column 1 of $P$ by $2$ and column 2 by $5$:
>
> $$
> PD=\begin{bmatrix}2&5\\2&-10\end{bmatrix},\qquad PDP^{-1}=\frac13\begin{bmatrix}2&5\\2&-10\end{bmatrix}\begin{bmatrix}2&1\\1&-1\end{bmatrix}=\begin{bmatrix}3&-1\\-2&4\end{bmatrix}\neq A
> $$
>
> This swapped version claims $(1,1)$ is stretched by $2$ and $(1,-2)$ by $5$, which describes a different matrix. Entry $d_j$ scales column $j$ of $P$, so it must be that column's own eigenvalue.  
> **Order is free only if you move both together.** Take $P'=\begin{bmatrix}1&1\quad -2&1\end{bmatrix}$ (columns $v_2,v_1$) and $D'=\operatorname{diag}(2,5)$. Then $P'D'P'^{-1}=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}=A$ ✓. Many valid pairs exist, but each one must keep its pairing.

#### Misconception Repair 2: "Only matrices with distinct eigenvalues can be diagonalized"

> [!question]  
> $C=\begin{bmatrix}2&0&0\quad 1&3&0\quad 0&0&2\end{bmatrix}$ has the eigenvalue $2$ twice. Count its independent eigenvectors and decide whether it is diagonalizable.

> [!check]- Answer & Why  
> It is diagonalizable. The eigenvalues are $2,3,2$ by the triangular shortcut.
>
> - $\lambda=2$: $C-2I=\begin{bmatrix}0&0&0\quad 1&1&0\quad 0&0&0\end{bmatrix}$ has rank 1, so its null space has dimension 2. The vectors $(1,-1,0)$ and $(0,0,1)$ span it.
> - $\lambda=3$: $C-3I$ has rank 2, so the null space has dimension 1. It is spanned by $(0,1,0)$.
>
> The dimensions total $2+1=3=n$, so $P=\begin{bmatrix}1&0&0\quad -1&0&1\quad 0&1&0\end{bmatrix}$ (nonzero determinant) and $D=\operatorname{diag}(2,2,3)$ work. Columns 1 and 2 pair with $2$, and column 3 pairs with $3$.  
> Distinct eigenvalues are enough for diagonalizability, but they are not necessary. The true condition is the count of independent eigenvectors. The converse of "distinct implies diagonalizable" fails.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** (a) From $AP=PD$ alone, explain why every column of $P$ must be an eigenvector of $A$. (b) Explain why swapping two diagonal entries of $D$, without swapping the matching columns of $P$, rebuilds a different matrix.

> [!check]- Answer & Why  
> (a) Column $j$ of $AP$ is $Ap_j$, and column $j$ of $PD$ is $d_jp_j$, because $D$'s column $j$ is $d_je_j$ and $Pe_j=p_j$. So $Ap_j=d_jp_j$. That is the eigenvector equation. $P$ is invertible, so $p_j\neq0$ and $d_j$ is its eigenvalue.  
> (b) Diagonal entry $d_j$ scales exactly column $j$ of $P$. Swapping entries makes $PDP^{-1}$ stretch each direction by the other direction's eigenvalue. The result is a different matrix, as in $\begin{bmatrix}3&-1\quad -2&4\end{bmatrix}$ above.

> [!question]  
> **Novel application: rebuild.** $P=\begin{bmatrix}2&1\quad 1&1\end{bmatrix}$ has eigenvectors as columns, with eigenvalue $3$ for column 1 and $-1$ for column 2. Compute $A=PDP^{-1}$, then verify using the trace, the determinant, and one eigenvector.

> [!check]- Answer & Why  
> $D=\operatorname{diag}(3,-1)$. Also $\det P=2-1=1$, so $P^{-1}=\begin{bmatrix}1&-1\quad -1&2\end{bmatrix}$. Scale the columns: $PD=\begin{bmatrix}6&-1\quad 3&-1\end{bmatrix}$. Then
>
> $$
> A=\begin{bmatrix}6&-1\\3&-1\end{bmatrix}\begin{bmatrix}1&-1\\-1&2\end{bmatrix}=\begin{bmatrix}7&-8\\4&-5\end{bmatrix}
> $$
>
> Checks:
>
> - Trace $7-5=2=3+(-1)$.
> - Determinant $-35+32=-3=3\cdot(-1)$.
> - $A(2,1)=(14-8,\ 8-5)=(6,3)=3(2,1)$ ✓.
>
> Each check tests a different part of the rebuild: the diagonal entries, the pairing, and the inverse.

> [!question]  
> **Novel application: diagnose.** Decide whether each matrix is diagonalizable, with a reason. (a) $E=\begin{bmatrix}2&1&0\quad 0&2&0\quad 0&0&5\end{bmatrix}$. (b) $F=\begin{bmatrix}1&5&7\quad 0&2&9\quad 0&0&3\end{bmatrix}$. If one is, say what you still would need to compute to write $P$.

> [!check]- Answer & Why  
> (a) **Not diagonalizable.** The eigenvalues are $2,2,5$. $E-2I=\begin{bmatrix}0&1&0\quad 0&0&0\quad 0&0&3\end{bmatrix}$ forces $y=0$ and $z=0$ with $x$ free, so the null space has dimension 1. The eigenvalue $5$ adds another 1, for a total of $2<3$. It is defective, so no invertible $P$ exists.  
> (b) **Diagonalizable.** It is triangular, so the eigenvalues are $1,2,3$, three distinct values. Distinct eigenvalues give independent eigenvectors, so there are three of them with no further counting. To write $P$ you would still compute the three null spaces of $F-\lambda I$, then use $D=\operatorname{diag}(1,2,3)$ in the matching order.

### Retention Anchors

**Core primitives**

- Diagonal matrix: zeros off the main diagonal. It scales each coordinate independently, and $De_j=d_je_j$.
- Matching equation: $AP=PD$. Column $j$ of $P$ is an eigenvector and entry $d_j$ is its eigenvalue.
- Factorization: $A=PDP^{-1}$, read right to left as translate in, scale, translate out.
- Recipe: eigenvalues, then eigenvectors, then $P$ and $D$ from one ordered list, then check $AP=PD$, then rebuild $A$.

**Causal edges**

- The eigenvector equation $Av_j=\lambda_jv_j$ gives matching columns, so $AP=PD$. An invertible $P$ then gives $A=PDP^{-1}$.
- Right-multiplying by $D$ scales columns, so entry $d_j$ acts on column $j$. This is why pairing and order must agree.
- $n$ independent eigenvectors give an invertible $P$, because they form a basis.

**Boundary conditions**

- The condition is $n$ independent eigenvectors. Distinct eigenvalues are sufficient but not necessary.
- A repeated eigenvalue can still work (the 3×3 matrix $C$ above) or can fail (the defective matrices $E$ above and $\begin{bmatrix}3&1\quad 0&3\end{bmatrix}$). Count the null-space dimension to tell which.
- A matrix with no eigenvector at all, such as a 90° rotation of the plane, cannot be diagonalized.
- Order is free only when you reorder columns of $P$ and entries of $D$ together.

**Next:** ch07.it03 puts this factorization to work on matrix powers and long-run behavior.

## Matrix Powers and Long-Run Behavior

## Matrix Powers and Long-Run Behavior

### Advance Organizer

**Where we are:** Chapter 7, Eigen-Decomposition, unit 3 of 4. So far you can find eigenvectors and eigenvalues, and you can rewrite a matrix as $A = PDP^{-1}$.

**Refresher (ch07.it02):** If $A$ has enough independent eigenvectors, then $P$ holds them as columns, $D$ is diagonal with the matching eigenvalues, and $A = PDP^{-1}$. This unit assumes $A$ is diagonalizable, and $n$ is a whole number.

**The problem this unit solves:** Many situations apply the same transformation again and again, and $A^n$ means exactly that: $A$ applied $n$ times. Multiplying $A$ by itself 50 times by hand is hopeless, and it hides the answer to the real question: *what does the vector look like after a very long time?* Eigen-decomposition gives both a shortcut and a prediction.

**New ideas (four):**

- the formula $A^n = PD^nP^{-1}$
- the **dominant eigenvalue**: the eigenvalue with the largest absolute value
- **growth and decay**: whether vectors get longer or shorter over time
- the **steady direction**: the line a vector settles onto, even while its length keeps changing

> [!question] Entry Prediction  
> Suppose a matrix $A$ has two special vectors: $A\mathbf{u} = 5\mathbf{u}$ and $A\mathbf{w} = 2\mathbf{w}$. You start with $\mathbf{x} = \mathbf{u} + \mathbf{w}$, so the two pieces begin at equal weight. After applying $A$ ten times, how do the sizes of the $\mathbf{u}$-piece and the $\mathbf{w}$-piece compare? Commit to a rough ratio before opening the answer.

> [!check]- Answer & Why  
> Each application multiplies the $\mathbf{u}$-piece by 5 and the $\mathbf{w}$-piece by 2, so after ten steps the pieces are $5^{10}\mathbf{u} = 9{,}765{,}625\,\mathbf{u}$ and $2^{10}\mathbf{w} = 1{,}024\,\mathbf{w}$. The $\mathbf{u}$-piece is about 9,500 times larger. The ratio is $(5/2)^{10}$, because repeated multiplication compounds. The starting equal weights are almost forgotten, and the result points almost exactly along $\mathbf{u}$. The rest of the unit makes this precise.

### Concrete-to-Abstract Model

**Concrete case.** Take

$$
A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}.
$$

Its eigen-data (found with the blank-page workflow from earlier units):

- $\lambda_1 = 5$ with eigenvector $\mathbf{v}_1 = (1,1)$
- $\lambda_2 = 2$ with eigenvector $\mathbf{v}_2 = (1,-2)$

Check: the trace is $4+3 = 7 = 5+2$ and the determinant is $12-2 = 10 = 5\cdot 2$. Start at $\mathbf{x}_0 = (1,0)$ and apply $A$ over and over, with $\mathbf{x}_n = A^n\mathbf{x}_0$:

| $n$ | $\mathbf{x}_n$ | $y/x$ | $x_n / x_{n-1}$ |
| --- | --- | --- | --- |
| 0 | $(1,0)$ | 0 | — |
| 1 | $(4,2)$ | 0.50 | 4.00 |
| 2 | $(18,14)$ | 0.78 | 4.50 |
| 3 | $(86,78)$ | 0.91 | 4.78 |
| 4 | $(422,406)$ | 0.96 | 4.91 |

Two patterns stand out. The ratio $y/x$ climbs toward 1, so the arrow is turning toward the line $y = x$, which is the line through $\mathbf{v}_1$. The growth factor per step climbs toward 5, which is $\lambda_1$.

**Representational view.** Here only the *direction* of each $\mathbf{x}_n$ is drawn, as a unit-length arrow from the origin:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 230" width="300" height="230" role="img" aria-label="Direction of A to the n times x0 settling onto the eigenvector line y equals x (svg_diagram)">  
 <title>Direction of Aⁿx₀ settling onto the eigenvector line (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="1.5">  
 <line x1="40" y1="200" x2="240" y2="200" />  
 <line x1="40" y1="200" x2="40" y2="30" />  
 <line x1="40" y1="200" x2="174" y2="66" stroke-dasharray="5 4" />  
 <line x1="40" y1="200" x2="190" y2="200" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="174" y2="133" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="158" y2="108" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="151" y2="99" stroke-width="2.5" />  
 <line x1="40" y1="200" x2="148" y2="96" stroke-width="2.5" />  
 </g>  
 <g fill="currentColor" font-size="11" font-family="sans-serif">  
 <text x="194" y="216">n=0, along (1,0)</text>  
 <text x="180" y="138">n=1</text>  
 <text x="164" y="116">n=2</text>  
 <text x="176" y="62">dashed: line through (1,1)</text>  
 <text x="156" y="88">n=3, n=4 …</text>  
 </g>  
</svg>

Each arrow lands closer to the dashed eigenvector line than the one before. That line is the **steady direction**.

### Deriving the Shortcut

Start from $A = PDP^{-1}$. Square it using associativity, so the middle factors can be grouped:

$$
A^2 = (PDP^{-1})(PDP^{-1}) = PD\,(P^{-1}P)\,DP^{-1} = PD\,I\,DP^{-1} = PD^2P^{-1}.
$$

The inner $P^{-1}P$ cancels to the identity because $P^{-1}$ undoes $P$. Multiplying by one more $A$ cancels the same way, and so on:

$$
\boxed{A^n = PD^nP^{-1}}
$$

Only one $P$ and one $P^{-1}$ survive, at the two ends. The rest of the work is $D^n$. Multiplying two diagonal matrices just multiplies matching diagonal entries, because every off-diagonal term is zero. So

$$
D = \begin{bmatrix}\lambda_1 & 0\\ 0 & \lambda_2\end{bmatrix} \implies D^n = \begin{bmatrix}\lambda_1^n & 0\\ 0 & \lambda_2^n\end{bmatrix}.
$$

The same idea reads as a pipeline that translates, scales, and translates back:

```mermaid
graph LR
  X["x in standard coordinates"] -->|"P⁻¹ translates"| C["c = coordinates along eigenvectors"]
  C -->|"Dⁿ scales coordinate i by λᵢⁿ"| S["Dⁿc"]
  S -->|"P translates back"| Y["Aⁿx"]
```

**The invariant.** In eigenvector coordinates, each coordinate evolves on its own: coordinate $i$ is multiplied by $\lambda_i$ at every step. Writing $\mathbf{x}_0 = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$ gives

$$
A^n\mathbf{x}_0 = c_1\lambda_1^n\mathbf{v}_1 + c_2\lambda_2^n\mathbf{v}_2 = \lambda_1^n\Big[c_1\mathbf{v}_1 + c_2\Big(\tfrac{\lambda_2}{\lambda_1}\Big)^n\mathbf{v}_2\Big].
$$

If $|\lambda_1| > |\lambda_2|$, then $|\lambda_2/\lambda_1| < 1$, so $(\lambda_2/\lambda_1)^n$ shrinks to 0. Only the $\mathbf{v}_1$ piece is left in the bracket. That is why $\lambda_1$ is called **dominant**.

### Worked → Faded Practice + Misconception Repair

**Worked example: find $A^n$ for $A = \begin{bmatrix}4&1\quad 2&3\end{bmatrix}$.**

*Step 1: assemble $P$ and $D$.* Eigenvectors become columns, and eigenvalues go on the diagonal in the same order:

$$
P = \begin{bmatrix}1&1\\1&-2\end{bmatrix},\quad D = \begin{bmatrix}5&0\\0&2\end{bmatrix}.
$$

*Step 2: find $P^{-1}$.* The determinant of $P$ is $(1)(-2)-(1)(1) = -3$. Use the 2×2 inverse formula (swap the diagonal, negate the off-diagonal, divide by the determinant):

$$
P^{-1} = \tfrac{1}{3}\begin{bmatrix}2&1\\1&-1\end{bmatrix}.
$$

Check: row 1 of $P$ times column 1 of $P^{-1}$ gives $\tfrac13(2+1) = 1$, and row 1 times column 2 gives $\tfrac13(1-1) = 0$. ✓

*Step 3: compute $PD^n$.* Multiplying by a diagonal matrix on the right scales the *columns* of $P$: column 1 by $5^n$ and column 2 by $2^n$:

$$
PD^n = \begin{bmatrix}5^n & 2^n\\ 5^n & -2\cdot 2^n\end{bmatrix}.
$$

*Step 4: multiply by $P^{-1}$* using the row-by-column rule:

$$
A^n = \tfrac13\begin{bmatrix}2\cdot5^n + 2^n & 5^n - 2^n\\ 2\cdot 5^n - 2\cdot 2^n & 5^n + 2\cdot 2^n\end{bmatrix}.
$$

*Step 5: check by substitution.* At $n=1$ the formula gives $\tfrac13\begin{bmatrix}12&3\quad 6&9\end{bmatrix} = \begin{bmatrix}4&1\quad 2&3\end{bmatrix} = A$ ✓. At $n=0$ it gives $\tfrac13\begin{bmatrix}3&0\quad 0&3\end{bmatrix} = I$ ✓, as every matrix to the zero power should. At $n=2$ it gives $\begin{bmatrix}18&7\quad 14&11\end{bmatrix}$, which matches direct multiplication $A\cdot A$ ✓.

*Step 6: read off the long run.* For large $n$, $5^n$ dwarfs $2^n$, so $A^n \approx \tfrac{5^n}{3}\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$. Every column is a multiple of... wait, check the shape: column 1 is $(2,2)$ and column 2 is $(1,1)$, both multiples of $(1,1)$. So every starting vector is sent to the line through $(1,1)$ and stretched by about 5 per step, matching the table above.

**Faded example.** Now you do the later steps. Take $M = \begin{bmatrix}3&2\quad 1&2\end{bmatrix}$. Steps 1 and 2 are done for you: the eigenpairs are $\lambda_1 = 4$ with $(2,1)$ and $\lambda_2 = 1$ with $(1,-1)$, so

$$
P = \begin{bmatrix}2&1\\1&-1\end{bmatrix},\quad D = \begin{bmatrix}4&0\\0&1\end{bmatrix},\quad P^{-1} = \tfrac13\begin{bmatrix}1&1\\1&-2\end{bmatrix}.
$$

> [!question]  
> (a) Compute $M^2 = PD^2P^{-1}$. (b) Verify it by multiplying $M\cdot M$ directly. (c) Name the dominant eigenvalue and the steady direction.

> [!check]- Answer & Why  
> (a) $D^2 = \begin{bmatrix}16&0\quad 0&1\end{bmatrix}$, so $PD^2 = \begin{bmatrix}32&1\quad 16&-1\end{bmatrix}$. Multiplying by $P^{-1}$ gives $\tfrac13\begin{bmatrix}33&30\quad 15&18\end{bmatrix} = \begin{bmatrix}11&10\quad 5&6\end{bmatrix}$. (b) Directly, $M\cdot M = \begin{bmatrix}9+2 & 6+4\quad  3+2 & 2+4\end{bmatrix} = \begin{bmatrix}11&10\quad 5&6\end{bmatrix}$ ✓. The two routes agree, which confirms $P$, $D$, and $P^{-1}$ are correct. (c) The dominant eigenvalue is 4, since $|4| > |1|$. The steady direction is the line through $(2,1)$. Vectors grow by roughly 4 per step. The eigenvalue 1 does not decay, but its piece stays at constant size while the other piece grows by 4 each step, so its share still vanishes.

**Misconception repair: "$A^n$ means raise every entry to the $n$th power."**

For $A$ above, that rule gives $\begin{bmatrix}4^2&1^2\quad 2^2&3^2\end{bmatrix} = \begin{bmatrix}16&1\quad 4&9\end{bmatrix}$. The true $A^2$ is $\begin{bmatrix}18&7\quad 14&11\end{bmatrix}$. Every entry is different, so that is a counterexample.

The cause is the row-by-column rule. Each entry of $A^2$ is a *sum of products* of different entries, such as $4\cdot 4 + 1\cdot 2 = 18$. Squaring entries alone drops the cross term $1\cdot2$. This is the same trap as $(a+b)^2 \neq a^2 + b^2$, where the missing piece is $2ab$ (ch00.it02). The entry-wise rule is correct for exactly one kind of matrix: a **diagonal** one, because there every cross term is zero. That is why $D^n$ is easy, and why we move to eigen-coordinates to get there.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In the concrete case, the $\mathbf{v}_2 = (1,-2)$ piece of $A^n\mathbf{x}_0$ also grows, since $2^n$ increases. Explain in two or three sentences why the direction of $A^n\mathbf{x}_0$ still settles onto the line through $(1,1)$.

> [!check]- Answer & Why  
> Direction depends on the *share* each piece has, not on whether a piece grows. The $\mathbf{v}_1$ piece grows like $5^n$ and the $\mathbf{v}_2$ piece like $2^n$. Their size ratio is $(2/5)^n$, which shrinks toward 0. The second piece keeps growing but is eventually negligible next to the first, so the sum points along $\mathbf{v}_1$.

> [!question]  
> **Novel application (decay).** Let $K = \begin{bmatrix}3/4 & -1/4\quad  1/2 & 0\end{bmatrix}$ and $\mathbf{x}_0 = (1,0)$. (a) Find the eigenvalues and an eigenvector for each. (b) Predict the long-run behavior: growth or decay, and the steady direction. (c) Use $\mathbf{x}_0 = 2\mathbf{v}_1 - \mathbf{v}_2$ to compute $K^3\mathbf{x}_0$ by the eigen-formula, then confirm by multiplying by $K$ three times.

> [!check]- Answer & Why  
> (a) The characteristic polynomial is $\lambda^2 - \tfrac34\lambda + \tfrac18 = 0$. The discriminant is $\tfrac{9}{16} - \tfrac12 = \tfrac1{16}$, so $\lambda = \tfrac{3/4 \pm 1/4}{2}$, giving $\lambda_1 = \tfrac12$ and $\lambda_2 = \tfrac14$. Null space of $K - \tfrac12 I$ gives $\mathbf{v}_1 = (1,1)$; null space of $K - \tfrac14 I$ gives $\mathbf{v}_2 = (1,2)$. (b) The dominant eigenvalue is $\tfrac12$, and $|\tfrac12| < 1$, so this is **decay**: vectors shrink toward the origin, about half as long each step. The steady direction is the line through $(1,1)$. (c) $K^3\mathbf{x}_0 = 2(\tfrac12)^3(1,1) - (\tfrac14)^3(1,2) = (\tfrac14,\tfrac14) - (\tfrac1{64},\tfrac2{64}) = (\tfrac{15}{64},\tfrac{14}{64})$. Repeated multiplication gives $(\tfrac34,\tfrac12) \to (\tfrac7{16},\tfrac6{16}) \to (\tfrac{15}{64},\tfrac{14}{64})$ ✓. The two ways agree, and the nearly equal components show the vector is already close to the line $y = x$.

> [!question]  
> **Boundary case.** A matrix has eigenvalues $-3$ and $2$. Which eigenvalue is dominant, and what happens to the vector at each step along the steady direction?

> [!check]- Answer & Why  
> Dominance uses absolute value, so $|-3| = 3 > 2$ makes $-3$ dominant. The vector grows by a factor of about 3 per step, but the negative sign flips it to the opposite side of the origin each step. It alternates sides while staying on the same line, so the line is the steady direction even though the arrow itself keeps reversing.

### Retention Anchors

**Core primitives**

- $A^n = PD^nP^{-1}$, where $D^n$ raises each diagonal entry (and only those) to the $n$th power.
- The dominant eigenvalue is the one with the largest absolute value.
- Steady direction: the line through the dominant eigenvector.
- Growth: $|\lambda_1| > 1$. Decay: $|\lambda_1| < 1$. Steady size: $|\lambda_1| = 1$.

**Causal edges**

- Inner $P^{-1}P$ pairs cancel to $I$, so the translators appear only once, at the ends.
- Each eigen-coordinate is multiplied by its own $\lambda_i$ per step, so the coordinates never interact.
- The ratio $(\lambda_2/\lambda_1)^n \to 0$ is why the dominant piece takes over the direction.
- Entry-wise powering fails because row-by-column products are sums, so they have cross terms.

**Boundary conditions**

- A tie in absolute value, such as $\lambda = 2$ and $\lambda = -2$, has no single dominant piece, so no single settling direction is guaranteed.
- If $\mathbf{x}_0$ has $c_1 = 0$ (no component along $\mathbf{v}_1$), the dominant piece is absent and the next eigenvalue takes over.
- A negative dominant eigenvalue flips the vector each step along the steady line.
- The shortcut requires $A$ to be diagonalizable, so that $P$ has an inverse.

**Next Steps:** In ch07.it04, the focus is how the choice of the basis matrix $P$ can make $P^{-1}$ much cheaper to obtain than the determinant-and-swap formula used here.

## Orthonormal Bases and Orthogonal Matrices

## Orthonormal Bases and Orthogonal Matrices

### Advance Organizer

**Where you are.** In this chapter you learned that a basis matrix $P$ lets you describe the same motion in new coordinates, and that $P^{-1}$ translates ordinary coordinates into the new ones. That translation has a price: finding $P^{-1}$ means running the 2×2 inverse formula or row operations (or, in 3D, much more).

**Three refreshers.**

- *Change of basis:* if the columns of $P$ are a basis, the coordinates $c$ of a vector $v$ satisfy $v = Pc$, so $c = P^{-1}v$.
- *Transpose:* $A^{T}$ swaps rows and columns, so row $i$ of $A^{T}$ is column $i$ of $A$.
- *Component formula:* $u\cdot v = |u||v|\cos\theta$, so perpendicular vectors have dot product $0$, and $u\cdot u = |u|^2$.

**The problem this unit solves.** For most bases you must pay the inverse price. For one special kind of basis, $P^{-1}$ is simply $P^{T}$ (swap rows and columns). That is free, and the coordinates become a handful of dot products.

**Three new ideas** (each defined where it first appears):

1. **Orthonormal basis**: a basis of unit vectors that are pairwise perpendicular.
2. **Coordinates by dot products**: $c_k = v\cdot u_k$.
3. **Orthogonal matrix**: a square matrix $Q$ with $Q^{T} = Q^{-1}$.

The next unit studies symmetric matrices in eigen-decomposition and uses the tools built here.

> [!question] Entry Prediction  
> Take a 2×2 matrix $Q$ whose two columns, $u_1$ and $u_2$, each have length $1$ and are perpendicular to each other. Predict what $Q^{T}Q$ equals. *Hint:* entry $(i,j)$ of $Q^{T}Q$ is "row $i$ of $Q^{T}$ dotted with column $j$ of $Q$." Commit to an answer and a one-sentence reason before opening the check.

> [!check]- Answer & Why  
> $Q^{T}Q = I$, the identity matrix. Row $i$ of $Q^{T}$ is column $i$ of $Q$, so entry $(i,j)$ of $Q^{T}Q$ is $u_i\cdot u_j$. On the diagonal that is $u_i\cdot u_i = |u_i|^2 = 1$ (unit length). Off the diagonal it is $u_i\cdot u_j = 0$ (perpendicular). Ones on the diagonal and zeros elsewhere is exactly $I$.

### Concrete-to-Abstract Model

#### Step 1 (concrete): a tilted pair of axes

Take $u_1 = \left(\tfrac35, \tfrac45\right)$ and $u_2 = \left(-\tfrac45, \tfrac35\right)$.

- Length: $u_1\cdot u_1 = \tfrac{9}{25}+\tfrac{16}{25} = 1$ and $u_2\cdot u_2 = \tfrac{16}{25}+\tfrac{9}{25} = 1$.
- Perpendicular: $u_1\cdot u_2 = -\tfrac{12}{25}+\tfrac{12}{25} = 0$.

Both have length 1 and they are perpendicular, so they form an **orthonormal basis**. "Ortho" comes from a Greek word for "right-angled," and "normal" here means "normalized to length 1." (Perpendicular unit vectors are automatically independent. The same dot trick you are about to see proves it: if $c_1u_1+c_2u_2=0$, dotting with $u_1$ gives $c_1=0$, and dotting with $u_2$ gives $c_2=0$.) Two independent vectors in 2D are a basis.

#### Step 2 (representational): coordinates are shadows

Take $w = (2,1)$. For a *unit* vector $u$, the dot product $w\cdot u$ is the signed length of the shadow of $w$ on the line through $u$. Compute:

$$
w\cdot u_1 = \tfrac{6}{5}+\tfrac{4}{5} = 2, \qquad w\cdot u_2 = -\tfrac{8}{5}+\tfrac{3}{5} = -1.
$$

The diagram drops perpendicular shadows from the tip of $w$ onto each tilted axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 250" width="420" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto;color:inherit">  
 <title id="t1">(svg_diagram) Coordinates of w from perpendicular shadows on the u1 and u2 axes</title>  
 <desc id="d1">Two perpendicular tilted axes through the origin. The vector w = (2,1) casts perpendicular dashed shadows onto them, landing at 2 u1 on the first axis and at minus 1 u2 on the second axis.</desc>  
 <line x1="75" y1="230" x2="210" y2="50" stroke="currentColor" stroke-opacity=".35" />  
 <line x1="200" y1="230" x2="40" y2="110" stroke="currentColor" stroke-opacity=".35" />  
 <line x1="120" y1="170" x2="150" y2="130" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
 <line x1="120" y1="170" x2="80" y2="140" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
 <line x1="120" y1="170" x2="220" y2="120" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
 <line x1="220" y1="120" x2="180" y2="90" stroke="currentColor" stroke-dasharray="4 3" />  
 <line x1="220" y1="120" x2="160" y2="200" stroke="currentColor" stroke-dasharray="4 3" />  
 <circle cx="180" cy="90" r="3" fill="currentColor" />  
 <circle cx="160" cy="200" r="3" fill="currentColor" />  
 <text x="154" y="126" font-size="11" fill="currentColor">u₁</text>  
 <text x="62" y="136" font-size="11" fill="currentColor">u₂</text>  
 <text x="226" y="118" font-size="11" fill="currentColor">w = (2, 1)</text>  
 <text x="186" y="86" font-size="11" fill="currentColor">2·u₁</text>  
 <text x="166" y="208" font-size="11" fill="currentColor">−1·u₂</text>  
 <text x="104" y="184" font-size="11" fill="currentColor">0</text>  
</svg>

The shadows land at $2u_1$ and $-1u_2$, so $w = 2u_1 - u_2$. Check by components: $2u_1 - u_2 = \left(\tfrac65+\tfrac45,\ \tfrac85-\tfrac35\right) = (2,1)$ ✓.

This works only because the axes are perpendicular. With slanted axes, a perpendicular shadow does not land where the parallelogram corner of the coordinates is.

#### Step 3 (abstract): why $c_k = v\cdot u_k$ always works

Let $u_1,\dots,u_n$ be an orthonormal basis and write $v = c_1u_1+\dots+c_nu_n$. Dot both sides with $u_k$. By linearity of the dot product:

$$
v\cdot u_k = \sum_{j=1}^{n} c_j\,(u_j\cdot u_k).
$$

Orthonormality gives $u_j\cdot u_k = 0$ when $j\ne k$ and $u_k\cdot u_k = 1$. Every term vanishes except $j=k$, so

$$
\boxed{c_k = v\cdot u_k}.
$$

No system to solve and no inverse to compute. Each coordinate is one dot product.

#### Step 4 (matrix form): $Q^{T}Q = I$

Put the basis vectors in the columns of $Q = [\,u_1\ \cdots\ u_n\,]$. Entry $(i,j)$ of $Q^{T}Q$ is column $i$ of $Q$ dotted with column $j$ of $Q$:

$$
(Q^{T}Q)_{ij} = \sum_{k} Q_{ki}Q_{kj} = u_i\cdot u_j = \begin{cases}1 & i=j\\ 0 & i\neq j\end{cases}
$$

So $Q^{T}Q = I$. The matrix $Q^{T}$ multiplies $Q$ to give the identity, so it undoes $Q$: $Q^{T} = Q^{-1}$. A square matrix with this property is an **orthogonal matrix**.

```mermaid
flowchart LR
  A["Each column has length 1: ui . ui = 1"] --> C["Entry (i,j) of Q^T Q is ui . uj"]
  B["Columns pairwise perpendicular: ui . uj = 0 for i not equal j"] --> C
  C --> D["Q^T Q = I"]
  D --> E["Q^T undoes Q: Q^T = Q^-1"]
  E --> F["Coordinates c = Q^T v, row k is uk, so ck = uk . v"]
```

In our example $Q = \begin{pmatrix}\tfrac35 & -\tfrac45\quad  \tfrac45 & \tfrac35\end{pmatrix}$, and $Q^{T}w = (2,-1)$ reproduces the shadows.

**Invariant:** *unit-length columns and perpendicular columns are both required, and together they are equivalent to $Q^{T}Q = I$.* Because "orthogonal matrix" really means orthonormal columns, the name is a historical quirk. Plain "perpendicular columns" is not enough, as the next section shows.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: coordinates without solving

**Problem.** Show that $u_1=\left(\tfrac5{13},\tfrac{12}{13}\right)$ and $u_2=\left(-\tfrac{12}{13},\tfrac5{13}\right)$ are an orthonormal basis, then find the coordinates of $v=(1,5)$.

1. **Check lengths.** $u_1\cdot u_1=\tfrac{25+144}{169}=1$ and $u_2\cdot u_2=\tfrac{144+25}{169}=1$. *Why:* these are the diagonal entries of $Q^{T}Q$.
2. **Check perpendicularity.** $u_1\cdot u_2=\tfrac{-60+60}{169}=0$. *Why:* this is the off-diagonal entry. Both conditions pass, so the dot-product formula is licensed.
3. **Coordinates by dot products.**  
   $c_1 = v\cdot u_1 = \tfrac5{13}+\tfrac{60}{13}=\tfrac{65}{13}=5$, and $c_2 = v\cdot u_2=-\tfrac{12}{13}+\tfrac{25}{13}=\tfrac{13}{13}=1$. *Why:* each is the shadow of $v$ on one axis.
4. **Check by rebuilding.** $5u_1+1u_2=\left(\tfrac{25-12}{13},\tfrac{60+5}{13}\right)=(1,5)$ ✓.
5. **Sanity sketch.** $v$ leans steeply upward, like $u_1$, so a large positive $c_1$ is plausible. $u_2$ points up and to the left, only partly aligned with $v$, so a small positive $c_2$ is plausible ✓.

#### Faded step

> [!question] Your turn  
> Let $u_1=\left(\tfrac8{17},\tfrac{15}{17}\right)$ and $u_2=\left(-\tfrac{15}{17},\tfrac8{17}\right)$, and let $v=(0,17)$.
>
> Step 1 (done for you): $u_1\cdot u_1=\tfrac{64+225}{289}=1$.  
> Step 2: compute $u_2\cdot u_2$ and $u_1\cdot u_2$.  
> Step 3: compute the coordinates $c_1,c_2$ of $v$.  
> Step 4: verify by rebuilding $v$ from $c_1u_1+c_2u_2$.

> [!check]- Answer & Why  
> Step 2: $u_2\cdot u_2=\tfrac{225+64}{289}=1$ and $u_1\cdot u_2=\tfrac{-120+120}{289}=0$, so the basis is orthonormal.  
> Step 3: $c_1=v\cdot u_1=17\cdot\tfrac{15}{17}=15$ and $c_2=v\cdot u_2=17\cdot\tfrac{8}{17}=8$.  
> Step 4: $15u_1+8u_2=\left(\tfrac{120-120}{17},\tfrac{225+64}{17}\right)=(0,17)$ ✓.  
> *Why it works:* Step 2 is what makes Step 3 legal, because the dot-product formula needs both unit length and perpendicularity. Step 4 is the same test-vector habit you used to check matrix products.

#### Misconception repair: "perpendicular columns are enough"

**The tempting claim:** *if the columns of a matrix are perpendicular, it is orthogonal.*

**Counterexample.** Take $N=\begin{pmatrix}3&-4\quad 4&3\end{pmatrix}$ with columns $b_1=(3,4)$ and $b_2=(-4,3)$.

- They are perpendicular: $b_1\cdot b_2 = -12+12 = 0$.
- But each has length $5$, and $N^{T}N=\begin{pmatrix}25&0\quad 0&25\end{pmatrix}=25I\neq I$.

So $N^{T}\neq N^{-1}$. In fact $N^{-1}=\tfrac1{25}N^{T}$.

The shortcut also fails. For $w=(2,1)$, the dot products are $w\cdot b_1=10$ and $w\cdot b_2=-5$. The true coordinates relative to $b_1,b_2$ are $\left(\tfrac25,-\tfrac15\right)$, since $\tfrac25b_1-\tfrac15b_2=(2,1)$. The dot products are too big by exactly $b_k\cdot b_k=25$. In the derivation, the surviving term was $c_k(b_k\cdot b_k)$, not $c_k\cdot 1$.

| Property of the columns | Entries of $Q^{T}Q$ it controls | If it fails |
| --- | --- | --- |
| Pairwise perpendicular | Off-diagonal entries $=0$ | $Q^{T}Q$ has nonzero off-diagonal entries |
| Each has length 1 | Diagonal entries $=1$ | Diagonal entries are $b_k\cdot b_k\neq 1$ (here $25$) |

**Repair:** normalize each column by dividing it by its length. Here $b_1/5=u_1$ and $b_2/5=u_2$ recover the orthonormal basis from Step 1 above. The statement "$Q^{T}Q=I$ $\iff$ columns are orthonormal" holds in both directions, because the entries of $Q^{T}Q$ literally *are* those dot products.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In the derivation of $c_k = v\cdot u_k$, identify the exact step where $u_k\cdot u_k=1$ is used and the exact step where $u_j\cdot u_k=0$ is used. What does the formula become if the basis is perpendicular but each $u_k$ has length $\ell_k$?

> [!check]- Answer & Why  
> After dotting $v=\sum_j c_ju_j$ with $u_k$, the sum is $\sum_j c_j(u_j\cdot u_k)$. The fact $u_j\cdot u_k=0$ for $j\ne k$ wipes out every term except $j=k$. The fact $u_k\cdot u_k=1$ then turns the surviving term $c_k(u_k\cdot u_k)$ into plain $c_k$. If $|u_k|=\ell_k$, the surviving term is $c_k\ell_k^2$, so $c_k=\dfrac{v\cdot u_k}{\ell_k^2}$. This is exactly the "divide by $25$" correction in the counterexample above, and the correction disappears when $\ell_k=1$.

> [!question] Novel application (3D)  
> Let $Q=\tfrac13\begin{pmatrix}1&2&-2\quad 2&1&2\quad 2&-2&-1\end{pmatrix}$ and $v=(3,6,0)$.  
> (a) How many dot products must you check to confirm that the columns are orthonormal?  
> (b) Find the coordinates of $v$ relative to the columns of $Q$ without solving any system, and verify by rebuilding $v$.  
> (c) Compare $c_1^2+c_2^2+c_3^2$ with $v\cdot v$.

> [!check]- Answer & Why  
> The columns are $u_1=\tfrac13(1,2,2)$, $u_2=\tfrac13(2,1,-2)$, $u_3=\tfrac13(-2,2,-1)$.  
> (a) Three lengths plus three perpendicular pairs ($u_1u_2$, $u_1u_3$, $u_2u_3$) make 6 dot products. For example, $u_1\cdot u_1=\tfrac{1+4+4}{9}=1$ and $u_1\cdot u_3=\tfrac{-2+4-2}{9}=0$. The remaining four checks come out the same way, so $Q^{T}Q=I$ and $Q^{T}=Q^{-1}$.  
> (b) $c_1=v\cdot u_1=\tfrac{3+12+0}{3}=5$, $c_2=v\cdot u_2=\tfrac{6+6+0}{3}=4$, and $c_3=v\cdot u_3=\tfrac{-6+12+0}{3}=2$. Rebuild: $5u_1+4u_2+2u_3=\tfrac13(5+8-4,\ 10+4+4,\ 10-8-2)=(3,6,0)$ ✓.  
> (c) $c_1^2+c_2^2+c_3^2=25+16+4=45$ and $v\cdot v=9+36=45$. The match is not a coincidence. Expanding $v\cdot v=\sum_{j,k}c_jc_k(u_j\cdot u_k)$ leaves only $\sum_k c_k^2$, because orthonormality kills the cross terms. Coordinates in an orthonormal basis keep the vector's length, which is a handy self-check.

### Retention Anchors

**Core primitives**

- **Orthonormal basis:** basis vectors with $u_i\cdot u_i=1$ and $u_i\cdot u_j=0$ for $i\ne j$.
- **Coordinates by dot products:** $c_k=v\cdot u_k$, the signed shadow of $v$ on the unit vector $u_k$.
- **Orthogonal matrix:** a square $Q$ with orthonormal columns, equivalently $Q^{T}Q=I$, equivalently $Q^{T}=Q^{-1}$.

**Causal edges**

- Entry $(i,j)$ of $Q^{T}Q$ equals $u_i\cdot u_j$, so unit columns set the diagonal to 1 and perpendicular columns set the off-diagonal to 0.
- $Q^{T}Q=I$ means $Q^{T}$ undoes $Q$, so $c=Q^{-1}v=Q^{T}v$, and row $k$ of $Q^{T}$ is $u_k$.
- Dotting $v=\sum c_ju_j$ with $u_k$ keeps only $j=k$, because of orthonormality.
- Orthonormal coordinates preserve length: $\sum c_k^2=v\cdot v$.

**Boundary conditions**

- Perpendicular alone is not enough. Perpendicular columns of length $\ell_k$ give $Q^{T}Q$ with $\ell_k^2$ on the diagonal, and the coordinate formula becomes $c_k=\dfrac{v\cdot u_k}{\ell_k^2}$.
- Normalizing each column (divide by its length) repairs a perpendicular set.
- Since $Q^{T}=Q^{-1}$, also $QQ^{T}=I$, so the *rows* of an orthogonal matrix are orthonormal as well.
- The definition requires a square matrix. Orthonormal columns that aren't a full basis don't give an inverse.

## Symmetric Matrices

## Symmetric Matrices

### Advance Organizer

**Where you are.** This is Chapter 7 of 8, unit 52 of 53. In *Diagonalization* you wrote $A = PDP^{-1}$, where the columns of $P$ are eigenvectors and $D$ is a diagonal matrix of eigenvalues. In *Orthonormal Bases and Orthogonal Matrices* you met $Q$, a matrix whose columns are perpendicular unit vectors, so that $Q^T = Q^{-1}$.

**The problem this unit solves.** Diagonalizing a general matrix has two costs:

- The eigenvalues might not be real numbers. A 90° rotation has none (*Directions That Do Not Turn*).
- You must compute $P^{-1}$ by hand.

For one family of matrices, both costs disappear.

**Definition.** A matrix is **symmetric** when $A^T = A$. Row $i$, column $j$ holds the same number as row $j$, column $i$, so the table of numbers is a mirror image across the main diagonal. For example, $\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$ is symmetric, and $\begin{pmatrix}1&1\quad 0&2\end{pmatrix}$ is not.

**Four new ideas, each with a reason:**

1. **Real eigenvalues:** a symmetric $2\times2$ matrix always has real eigenvalues, because its discriminant cannot be negative.
2. **Perpendicular eigenvectors:** eigenvectors with different eigenvalues are at right angles to each other.
3. **$A = QDQ^T$:** $Q^{-1}$ becomes a free transpose.
4. **Circle to ellipse:** the unit circle becomes an ellipse whose axes lie along the eigenvectors.

> [!question] Entry Prediction  
> Let $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$. By hand, $A\begin{pmatrix}1\quad 1\end{pmatrix}=\begin{pmatrix}3\quad 3\end{pmatrix}$ and $A\begin{pmatrix}1\quad -1\end{pmatrix}=\begin{pmatrix}1\quad -1\end{pmatrix}$, so each direction is only stretched, never turned.
>
> Before reading on, commit to two predictions:  
> (a) What is the angle between the directions $(1,1)$ and $(1,-1)$?  
> (b) The unit circle is made of all vectors of length 1. What shape do you expect $A$ to turn it into, and along which directions is it longest and shortest?

> [!check]- Answer & Why  
> (a) The dot product is $1\cdot1+1\cdot(-1)=0$, so the directions are **perpendicular**. The rest of the unit shows this is no coincidence.
>
> (b) The circle becomes an **ellipse** (an oval). It is stretched by 3 along $(1,1)$ and by 1 along $(1,-1)$, so the long axis points along $(1,1)$ and the short axis along $(1,-1)$. A matrix moves every point on a line through the origin by the same stretch factor. The two special directions are where that factor is simplest, so they should set the ellipse's axes.

### Concrete-to-Abstract Model

#### Step 1: The grounded case

For $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$ we found two eigenvector directions:

| Direction | $A\cdot$direction | Eigenvalue |
| --- | --- | --- |
| $(1,1)$ | $(3,3)$ | $3$ |
| $(1,-1)$ | $(1,-1)$ | $1$ |

Test a direction that is not special: $A(1,0)=(2,1)$, which has length $\sqrt5\approx2.24$. That lies between the shortest stretch (1) and the longest (3), as an ellipse would require.

#### Step 2: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300" width="400" role="img" aria-labelledby="ellipse-title">  
 <title id="ellipse-title">Unit circle mapped to an ellipse by the symmetric matrix with rows (2,1) and (1,2) (svg_diagram)</title>  
 <line x1="20" y1="150" x2="380" y2="150" stroke="currentColor" stroke-opacity="0.25" />  
 <line x1="200" y1="20" x2="200" y2="280" stroke="currentColor" stroke-opacity="0.25" />  
 <circle cx="200" cy="150" r="40" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <ellipse cx="200" cy="150" rx="120" ry="40" fill="none" stroke="currentColor" stroke-width="2" transform="rotate(-45 200 150)" />  
 <line x1="200" y1="150" x2="283" y2="67" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="200" y1="150" x2="226" y2="176" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <path d="M209.9 140.1 L219.8 150 L209.9 159.9" fill="none" stroke="currentColor" />  
 <text x="290" y="62" font-size="13" fill="currentColor">3 · q₁ (direction (1,1))</text>  
 <text x="234" y="196" font-size="13" fill="currentColor">1 · q₂ (direction (1,−1))</text>  
 <text x="14" y="26" font-size="12" fill="currentColor">dashed: unit circle</text>  
 <text x="14" y="44" font-size="12" fill="currentColor">solid: its image under A</text>  
</svg>

The small square marks the right angle between the two axes. The ellipse is the circle stretched by 3 along $q_1$ and by 1 along $q_2$. Here $q_1,q_2$ are the unit-length versions of the eigenvectors.

#### Step 3a: Why the eigenvalues are real

Take any symmetric $A=\begin{pmatrix}a&b\quad b&d\end{pmatrix}$. Its characteristic polynomial is

$$
\det(A-\lambda I)=(a-\lambda)(d-\lambda)-b^2=\lambda^2-(a+d)\lambda+(ad-b^2).
$$

Whether this quadratic has real roots depends on its discriminant:

$$
(a+d)^2-4(ad-b^2)=a^2-2ad+d^2+4b^2=(a-d)^2+4b^2.
$$

Both terms are squares, so the sum is never negative, and the roots are always real.

The mirror symmetry is what makes this work. For a general matrix $\begin{pmatrix}a&b\quad c&d\end{pmatrix}$ the discriminant is $(a-d)^2+4bc$. A rotation by 90° has $b=-1$ and $c=1$, so $4bc=-4$, and the discriminant is negative. Symmetry forces $c=b$, which turns $4bc$ into $4b^2$ and cannot go negative.

#### Step 3b: Why the eigenvectors are perpendicular

Let $Av=\lambda v$ and $Aw=\mu w$, with $\lambda\neq\mu$. Compute the number $(Av)\cdot w$ in two ways.

- **Way 1:** $(Av)\cdot w=\lambda\,(v\cdot w)$, because $Av=\lambda v$.
- **Way 2:** Write the dot product as $u^Tw$ and use the transpose of a product:  
  $(Av)\cdot w=(Av)^Tw=v^TA^Tw=v^TAw=v\cdot(Aw)=\mu\,(v\cdot w).$  
  The step $A^T=A$ is where symmetry is used.

Setting the two ways equal gives $\lambda(v\cdot w)=\mu(v\cdot w)$, so $(\lambda-\mu)(v\cdot w)=0$. By the zero-product property, and since $\lambda-\mu\neq0$, we get $v\cdot w=0$.

**Repeated eigenvalue.** For a symmetric $2\times2$ matrix, the discriminant $(a-d)^2+4b^2$ is zero only if $a=d$ and $b=0$. That means $A=aI$, where every vector is an eigenvector, so you may simply pick two perpendicular ones. Either way you get a perpendicular pair.

#### Step 4: Assembling $A = QDQ^T$

Normalize the two perpendicular eigenvectors into unit vectors $q_1,q_2$. Put them in the columns of $Q$, and put the eigenvalues on the diagonal of $D$. From diagonalization, $AQ=QD$. Because the columns of $Q$ are orthonormal, $Q^{-1}=Q^T$, and multiplying by $Q^T$ on the right gives

$$
A=QDQ^T.
$$

```mermaid
flowchart LR
  X["vector x"] --> QT["Qᵀ: coordinates along q₁, q₂ (dot products)"]
  QT --> D["D: scale coordinate 1 by λ₁, coordinate 2 by λ₂"]
  D --> Q["Q: rebuild the vector from the new coordinates"]
  Q --> AX["Ax"]
```

Read the product right to left: $Q^T$ acts first. This is the "same motion in new coordinates" idea from *Diagonalization*, but now the translator $Q^T$ is just a transpose.

#### Step 5: From circle to ellipse

A point on the unit circle can be written $x=c_1q_1+c_2q_2$, where $c_1=x\cdot q_1$ and $c_2=x\cdot q_2$ are its coordinates in the $q$-frame. Because $q_1,q_2$ are orthonormal, $c_1^2+c_2^2=1$ is exactly the circle condition.

Then $Ax=\lambda_1c_1q_1+\lambda_2c_2q_2$. The new coordinates are $(u,v)=(\lambda_1c_1,\lambda_2c_2)$, so

$$
\left(\frac{u}{\lambda_1}\right)^2+\left(\frac{v}{\lambda_2}\right)^2=1,
$$

which is an ellipse with semi-axes $|\lambda_1|$ and $|\lambda_2|$ along $q_1$ and $q_2$.

**Invariant:** a symmetric matrix is a perpendicular pair of pure stretches. A negative eigenvalue also flips the direction along its axis.

### Worked → Faded Practice + Misconception Repair

#### Worked example: full decomposition of $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$

1. **Characteristic polynomial.** $\det(A-\lambda I)=(2-\lambda)^2-1=(1-\lambda)(3-\lambda)$. *Why:* we need the $\lambda$ that make $A-\lambda I$ collapse. Keeping the factored form shows the roots at once.
2. **Eigenvalues.** $\lambda=1$ and $\lambda=3$. *Check:* the trace is $4=1+3$ and the determinant is $3=1\cdot3$.
3. **Eigenvector for $\lambda=3$.** $A-3I=\begin{pmatrix}-1&1\quad 1&-1\end{pmatrix}$ gives $-x+y=0$, so $v=(1,1)$.
4. **Eigenvector for $\lambda=1$.** $A-I=\begin{pmatrix}1&1\quad 1&1\end{pmatrix}$ gives $x+y=0$, so $w=(1,-1)$.
5. **Perpendicular check.** $v\cdot w=1-1=0$. *Why we expect this:* $3\neq1$ and $A$ is symmetric.
6. **Normalize.** Each has length $\sqrt2$, so $q_1=\tfrac1{\sqrt2}(1,1)$ and $q_2=\tfrac1{\sqrt2}(1,-1)$.
7. **Assemble.** $Q=\tfrac1{\sqrt2}\begin{pmatrix}1&1\quad 1&-1\end{pmatrix}$ and $D=\begin{pmatrix}3&0\quad 0&1\end{pmatrix}$.
8. **Verify.** $QD=\tfrac1{\sqrt2}\begin{pmatrix}3&1\quad 3&-1\end{pmatrix}$, and multiplying by $Q^T=Q$ gives $\tfrac12\begin{pmatrix}4&2\quad 2&4\end{pmatrix}=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$ ✓.
9. **Ellipse check.** $A(1,0)=(2,1)$ has $q$-coordinates $u=\tfrac3{\sqrt2}$ and $v=\tfrac1{\sqrt2}$. Then $(u/3)^2+v^2=\tfrac12+\tfrac12=1$ ✓.

#### Faded example: $B=\begin{pmatrix}3&2\quad 2&0\end{pmatrix}$

Steps 1 and 2 are done for you. $\det(B-\lambda I)=(3-\lambda)(-\lambda)-4=\lambda^2-3\lambda-4=(\lambda-4)(\lambda+1)$, so the eigenvalues are $4$ and $-1$. The trace is $3=4+(-1)$ and the determinant is $-4=4\cdot(-1)$ ✓.

> [!question] Faded Step  
> Finish the job:  
> (a) Find an eigenvector for each eigenvalue and confirm the two are perpendicular.  
> (b) Normalize them and write $Q$ and $D$.  
> (c) Describe the image of the unit circle. What does the negative eigenvalue do?

> [!check]- Answer & Why  
> (a) For $\lambda=4$, $B-4I=\begin{pmatrix}-1&2\quad 2&-4\end{pmatrix}$ gives $-x+2y=0$, so $v=(2,1)$. For $\lambda=-1$, $B+I=\begin{pmatrix}4&2\quad 2&1\end{pmatrix}$ gives $2x+y=0$, so $w=(1,-2)$. The dot product is $2\cdot1+1\cdot(-2)=0$ ✓. Test: $B(2,1)=(8,4)=4(2,1)$ and $B(1,-2)=(-1,2)=-1\cdot(1,-2)$.
>
> (b) Both have length $\sqrt5$. So $Q=\tfrac1{\sqrt5}\begin{pmatrix}2&1\quad 1&-2\end{pmatrix}$ and $D=\begin{pmatrix}4&0\quad 0&-1\end{pmatrix}$.
>
> (c) The result is an ellipse with semi-axis 4 along $(2,1)$ and semi-axis 1 along $(1,-2)$. The $-1$ sends $c_2q_2$ to $-c_2q_2$, so each point lands on the opposite side of the long axis. The outline is the same ellipse as for $|{-1}|=1$, but the plane is flipped, which matches $\det B=-4<0$.

#### Misconception repair

> [!question] "Every matrix has perpendicular eigenvectors."  
> A student claims this after seeing the examples above. Disprove it with $C=\begin{pmatrix}1&1\quad 0&2\end{pmatrix}$, then say exactly which step of the Step 3b argument breaks.

> [!check]- Answer & Why  
> $\det(C-\lambda I)=(1-\lambda)(2-\lambda)$, so $\lambda=1$ or $\lambda=2$.
>
> - For $\lambda=1$: $C-I=\begin{pmatrix}0&1\quad 0&1\end{pmatrix}$ gives $y=0$, so $v=(1,0)$.
> - For $\lambda=2$: $C-2I=\begin{pmatrix}-1&1\quad 0&0\end{pmatrix}$ gives $x=y$, so $w=(1,1)$.
>
> Then $v\cdot w=1\neq0$, so the eigenvectors are not perpendicular, and the claim is false.
>
> The step that breaks is $v^TA^Tw=v^TAw$, which needs $A^T=A$. Here $C^T\neq C$, so $(Cv)\cdot w$ and $v\cdot(Cw)$ are different numbers, and no zero-product conclusion follows. Perpendicularity is a **consequence of symmetry**, not a property of eigenvectors in general.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In your own words, explain why a symmetric matrix with eigenvalues $5$ and $-2$ must have perpendicular eigenvectors. Name the single fact about the matrix that carries the argument, and say where in the argument it is used.

> [!check]- Answer & Why  
> Take eigenvectors $v$ for $5$ and $w$ for $-2$, and compute $(Av)\cdot w$ two ways. Using $Av=5v$ gives $5(v\cdot w)$. Moving $A$ across the dot product gives $v\cdot(Aw)=-2(v\cdot w)$. So $7(v\cdot w)=0$, which forces $v\cdot w=0$.
>
> The fact that carries it is $A^T=A$. It is used in the step that moves $A$ from one side of the dot product to the other, since $(Av)^Tw=v^TA^Tw=v^TAw$. Without it, the two sides differ and nothing forces $v\cdot w=0$.

> [!question] Novel Application  
> A symmetric $2\times2$ matrix $A$ has eigenvector $(1,2)$ with eigenvalue $5$, and its other eigenvalue is $-1$.  
> (a) Find a direction for the second eigenvector and justify it.  
> (b) Write $A$ as a single matrix with numbers.  
> (c) Describe the image of the unit circle.

> [!check]- Answer & Why  
> (a) The eigenvalues $5$ and $-1$ differ and $A$ is symmetric, so the second eigenvector is perpendicular to $(1,2)$. Take $(2,-1)$, since $1\cdot2+2\cdot(-1)=0$.
>
> (b) Both vectors have length $\sqrt5$, so $Q=\tfrac1{\sqrt5}\begin{pmatrix}1&2\quad 2&-1\end{pmatrix}$ and $D=\begin{pmatrix}5&0\quad 0&-1\end{pmatrix}$. Then $QD=\tfrac1{\sqrt5}\begin{pmatrix}5&-2\quad 10&1\end{pmatrix}$, and multiplying by $Q^T=Q$ gives
>
> $$
> A=\tfrac15\begin{pmatrix}1&12\\12&19\end{pmatrix}=\begin{pmatrix}\tfrac15&\tfrac{12}5\\[2pt]\tfrac{12}5&\tfrac{19}5\end{pmatrix}.
> $$
>
> Checks: $A$ is symmetric; the trace is $\tfrac{20}5=4=5+(-1)$; the determinant is $\tfrac{19-144}{25}=-5=5\cdot(-1)$; and $A(1,2)=(5,10)=5(1,2)$ ✓.
>
> (c) An ellipse with semi-axis 5 along $(1,2)$ and semi-axis 1 along $(2,-1)$, with points flipped across the long axis by the $-1$.

### Retention Anchors

**Core primitives**

- Symmetric means $A^T=A$, a mirror image across the diagonal.
- For $\begin{pmatrix}a&b\quad b&d\end{pmatrix}$, the discriminant is $(a-d)^2+4b^2\ge0$.
- $A=QDQ^T$ reads right to left: coordinates by dot products, then stretch, then rebuild.
- The unit circle becomes an ellipse with semi-axes $|\lambda_1|,|\lambda_2|$ along $q_1,q_2$.

**Causal edges**

- Symmetry gives $v^TA^Tw=v^TAw$, which gives $(\lambda-\mu)(v\cdot w)=0$, which gives perpendicular eigenvectors.
- Symmetry also gives $c=b$ in the discriminant $(a-d)^2+4bc$, so $4bc=4b^2\ge0$ and the eigenvalues are real.
- Perpendicular unit eigenvectors make $Q$ orthogonal, so $Q^{-1}=Q^T$ and the inverse costs nothing.

**Boundary conditions**

- Symmetric implies perpendicular eigenvectors; the claim does not hold for non-symmetric matrices, as $C=\begin{pmatrix}1&1\quad 0&2\end{pmatrix}$ shows.
- The proof needs $\lambda\neq\mu$. A repeated eigenvalue in a symmetric $2\times2$ matrix means $A=aI$, where you choose a perpendicular pair yourself.
- A negative eigenvalue gives the same ellipse outline as its absolute value, but flips orientation, so $\det A<0$.
- The decomposition needs real, perpendicular unit eigenvectors, so a rotation by 90° (not symmetric, no real eigenvalues) has no such form.

## Capstone: Decompose from a Blank Page

## Capstone: Decompose from a Blank Page

### Advance Organizer

**Where you are.** This is the last unit of the curriculum. You have met every tool already. Here you use them together, with no hints about which one to reach for.

**Two ideas to refresh.**

- *Matrix powers (ch07.it03):* if $A = PDP^{-1}$ with $D$ diagonal, then $A^n = PD^nP^{-1}$. Repeated multiplication becomes raising a few numbers to a power.
- *Symmetric matrices (ch07.it05):* if $A^T = A$, the eigenvalues are real and the eigenvectors can be chosen perpendicular. This gives $A = QDQ^T$, where $Q$ is an orthogonal matrix (its columns are perpendicular unit vectors, so $Q^T = Q^{-1}$).

**The problem this unit solves.** Someone hands you an unseen square matrix. You must decide which decomposition fits, or whether none does. Then you must derive it by hand, verify it, and explain what the matrix does to the plane. This unit introduces two skills:

1. **Choosing a decomposition:** a short decision procedure that uses the matrix's structure.
2. **End-to-end derivation and verification:** a complete pipeline that ends in a check and a geometric sentence, not in a calculation.

> [!question] Entry Prediction  
> Two matrices both have trace 6 and determinant 9:
>
> $$
> S=\begin{bmatrix}3&0\\0&3\end{bmatrix},\qquad T=\begin{bmatrix}3&1\\0&3\end{bmatrix}.
> $$
>
> Without computing anything else, predict: can both be written as $PDP^{-1}$? Commit to a yes or no, and say which quantity you would need to look at.

> [!check]- Answer & Why  
> **Only $S$ can.** Both have characteristic polynomial $(\lambda-3)^2$, so both have the single eigenvalue 3 repeated. The polynomial cannot tell them apart, so you must count independent eigenvectors.
>
> - For $S$: $S-3I$ is the zero matrix, so every vector is an eigenvector. The eigenspace is 2-dimensional. $S$ is already diagonal.
> - For $T$: $T-3I=\begin{bmatrix}0&1\quad 0&0\end{bmatrix}$. Solving gives $y=0$, so the only eigenvectors are multiples of $(1,0)$. That is one direction, and $P$ needs two independent columns. $T$ is defective.
>
> Eigenvalues alone do not decide diagonalizability. The size of each eigenspace does.

---

### Concrete-to-Abstract Model

#### Grounded case

Take $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$. Feed it a few test vectors:

| Input | Output | What happened |
| --- | --- | --- |
| $(1,1)$ | $(5,5)$ | Same direction, stretched ×5 |
| $(1,-2)$ | $(2,-4)$ | Same direction, stretched ×2 |
| $(1,0)=\mathbf e_1$ | $(4,2)$ | Direction changed |

Two special directions survive unturned. Every other vector gets pulled toward them. These special directions are the eigenvectors. The picture below shows them.

#### Representational picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 300" width="340" role="img">  
<title>Eigen-directions of A = [[4,1],[2,3]] (svg_diagram)</title>  
<line x1="10" y1="150" x2="290" y2="150" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="150" y1="10" x2="150" y2="290" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="30" y1="270" x2="270" y2="30" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="90" y1="30" x2="210" y2="270" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="150" y1="150" x2="180" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<line x1="150" y1="150" x2="270" y2="90" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="262" y="22" text-anchor="end" font-size="11" fill="currentColor">stretch ×5 along (1,1)</text>  
<text x="160" y="288" font-size="11" fill="currentColor">stretch ×2 along (1,−2)</text>  
<text x="176" y="168" font-size="11" fill="currentColor">e₁</text>  
<text x="275" y="95" font-size="11" fill="currentColor">Ae₁ = (4,2)</text>  
</svg>

The dashed lines are the eigen-directions. The arrow $\mathbf e_1$ lies on neither line, and its image $A\mathbf e_1$ lands somewhere new. Along each dashed line, though, $A$ acts as a simple stretch.

#### Abstract structure: the choice procedure

```mermaid
flowchart TD
  S["Square matrix A"] --> Q1{"Is A symmetric? (Aᵀ = A)"}
  Q1 -- "yes" --> R1["Use A = Q D Qᵀ. Real eigenvalues and perpendicular eigenvectors are guaranteed"]
  Q1 -- "no" --> Q2{"Does the characteristic polynomial have only real roots?"}
  Q2 -- "no" --> R2["No real eigen-decomposition (rotation-like)"]
  Q2 -- "yes" --> Q3{"Do the eigenspaces supply n independent eigenvectors?"}
  Q3 -- "yes" --> R3["Use A = P D P⁻¹"]
  Q3 -- "no" --> R4["Defective: no diagonalization"]
```

**Invariant.** Every decomposition is a change of coordinates in which the motion becomes pure stretching. The choice depends on two questions. Do enough independent stretch directions exist? Can they be made perpendicular? Symmetry guarantees both answers are yes. For other matrices you must check.

---

### Worked -> Faded Practice + Misconception Repair

#### Fully worked example: $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$

**Step 0, choose.** $A^T=\begin{bmatrix}4&2\quad 1&3\end{bmatrix}\neq A$, so $A$ is not symmetric. We follow the "no" branch and plan for $PDP^{-1}$, provided real roots and enough eigenvectors exist.

**Step 1, eigenvalues.** The trace is $4+3=7$ and the determinant is $4\cdot3-1\cdot2=10$. So $\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)=0$, giving $\lambda=5$ and $\lambda=2$. Both are real and distinct, which guarantees two independent eigenvectors.

**Step 2, eigenvectors.** Find the null space of $A-\lambda I$ for each eigenvalue.

- $\lambda=5$: $\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$ gives $-x+y=0$, so $\mathbf v_1=(1,1)$.
- $\lambda=2$: $\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$ gives $2x+y=0$, so $\mathbf v_2=(1,-2)$.

**Step 3, assemble.** Put the eigenvectors in the columns of $P$ and the eigenvalues, in the same order, on the diagonal of $D$:

$$
P=\begin{bmatrix}1&1\\1&-2\end{bmatrix},\quad D=\begin{bmatrix}5&0\\0&2\end{bmatrix},\quad \det P=-3,\quad P^{-1}=\tfrac13\begin{bmatrix}2&1\\1&-1\end{bmatrix}.
$$

**Step 4, verify.** Check $AP=PD$, which avoids using $P^{-1}$:

$$
AP=\begin{bmatrix}5&2\\5&-4\end{bmatrix}=PD.\ \checkmark
$$

As a second check, compute $A^3$ two ways. Directly, $A^2=\begin{bmatrix}18&7\quad 14&11\end{bmatrix}$ and $A^3=\begin{bmatrix}86&39\quad 78&47\end{bmatrix}$. Via the decomposition, $PD^3P^{-1}=\tfrac13\begin{bmatrix}258&117\quad 234&141\end{bmatrix}=\begin{bmatrix}86&39\quad 78&47\end{bmatrix}$. The two results agree. $\checkmark$

**Step 5, say the geometry.** $A$ stretches by 5 along the line through $(1,1)$ and by 2 along the line through $(1,-2)$. Areas scale by $5\cdot2=10=\det A$. The sign is positive, so there is no flip. The two stretch directions are not perpendicular, because $(1,1)\cdot(1,-2)=-1$. That is why $Q^T$ cannot replace $P^{-1}$ here.

#### Faded example: a symmetric matrix

> [!question] Faded Step  
> Let $M=\begin{bmatrix}5&2\quad 2&2\end{bmatrix}$. The choice and the eigenvalues are done for you.
>
> - **Step 0:** $M^T=M$, so use $M=QDQ^T$.
> - **Step 1:** trace 7 and determinant 6 give $\lambda=6$ and $\lambda=1$.
> - **Step 2a:** for $\lambda=6$, an eigenvector is $(2,1)$.
>
> **Your turn:** (a) find an eigenvector for $\lambda=1$, (b) normalize both to unit length, (c) write $Q$ and $D$, (d) verify one eigenpair, (e) state the geometry in one sentence.

> [!check]- Answer & Why  
> (a) $M-I=\begin{bmatrix}4&2\quad 2&1\end{bmatrix}$ gives $4x+2y=0$, so $(1,-2)$. Check: $(2,1)\cdot(1,-2)=0$. The eigenvectors are perpendicular, as symmetry guarantees.  
> (b) Both have length $\sqrt5$, so divide each by $\sqrt5$.  
> (c) $Q=\tfrac1{\sqrt5}\begin{bmatrix}2&1\quad 1&-2\end{bmatrix}$ and $D=\begin{bmatrix}6&0\quad 0&1\end{bmatrix}$. This $Q$ happens to equal its own transpose. That is a coincidence of this example, not a rule.  
> (d) $M(1,-2)=(5-4,\,2-4)=(1,-2)=1\cdot(1,-2)$. $\checkmark$  
> (e) $M$ stretches by 6 along $(2,1)$ and leaves the perpendicular direction $(1,-2)$ unchanged in length. The unit circle becomes an ellipse with semi-axes 6 and 1 lying along those two directions, and areas scale by 6.

#### Faded method selection

> [!question] Faded Step  
> For each matrix, follow the choice procedure and name the outcome. Do not compute full eigenvectors.
>
> $$
> \text{(i) }\begin{bmatrix}1&2\\2&1\end{bmatrix}\qquad\text{(ii) }\begin{bmatrix}0&-1\\1&0\end{bmatrix}\qquad\text{(iii) }\begin{bmatrix}3&1\\0&3\end{bmatrix}
> $$

> [!check]- Answer & Why  
> (i) Symmetric, so use $QDQ^T$. The eigenvalues are 3 and $-1$, with perpendicular eigenvectors $(1,1)$ and $(1,-1)$.  
> (ii) Not symmetric. The characteristic polynomial is $\lambda^2+1$, which has no real roots. This is a 90° rotation, so no real direction is left unturned. No real decomposition exists.  
> (iii) Not symmetric. The roots are real, but $\lambda=3$ is repeated with only a one-dimensional eigenspace. It is defective, so no $PDP^{-1}$ exists.

#### Misconception repair

**The tempting belief:** "If my arithmetic is right and $AP=PD$ checks out, I understand the matrix."

> [!question] Diagnose the Claim  
> A student correctly finds $D=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$ for the matrix $A$ above and verifies $AP=PD$. They then write: "So $A$ stretches the $x$-direction by 5 and the $y$-direction by 2." The arithmetic is flawless. What is wrong, and how can you test it with one vector?

> [!check]- Answer & Why  
> The claim describes $D$, not $A$. $D$ acts in *eigen-coordinates*, the coordinates measured along $\mathbf v_1$ and $\mathbf v_2$. The standard axes are not the stretch directions of $A$. Test: if $A$ stretched the $x$-axis by 5, then $A\mathbf e_1$ would be $(5,0)$. It is actually $(4,2)$. A correct calculation only certifies the numbers. Understanding the geometry means saying which directions are stretched, by how much, and in which coordinate system.

---

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In one or two sentences, explain why a symmetric matrix lets you use $Q^T$ in place of $P^{-1}$, and what geometric fact makes this possible.

> [!check]- Answer & Why  
> For a symmetric matrix the eigenvectors can be chosen perpendicular. Scaled to length 1, they form an orthonormal basis, so the matrix $Q$ of these columns satisfies $Q^TQ=I$. That means $Q^T=Q^{-1}$, and the costly inverse reduces to a transpose. For a non-symmetric matrix the eigenvectors are generally not perpendicular, so $P^TP\neq I$ and the shortcut fails.

> [!question] Novel Application  
> Let $B=\begin{bmatrix}1&4\quad 0&3\end{bmatrix}$.  
> (a) Which decomposition does the choice procedure select, and why?  
> (b) Find $P$ and $D$.  
> (c) Write $B^n\begin{bmatrix}0\quad 1\end{bmatrix}$ in closed form. Describe what happens to its direction as $n$ grows.

> [!check]- Answer & Why  
> (a) $B^T\neq B$, so $QDQ^T$ is off the table. The characteristic polynomial is $(1-\lambda)(3-\lambda)$, which has real, distinct roots 1 and 3. That guarantees two independent eigenvectors, so use $PDP^{-1}$.  
> (b) For $\lambda=1$: $B-I=\begin{bmatrix}0&4\quad 0&2\end{bmatrix}$ gives $y=0$, so $(1,0)$. For $\lambda=3$: $B-3I=\begin{bmatrix}-2&4\quad 0&0\end{bmatrix}$ gives $x=2y$, so $(2,1)$. Then $P=\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ and $D=\begin{bmatrix}1&0\quad 0&3\end{bmatrix}$.  
> (c) Write $(0,1)$ in eigen-coordinates: $(0,1)=-2(1,0)+1(2,1)$. Each eigen-direction scales by its own eigenvalue power, so $B^n(0,1)=-2\cdot1^n(1,0)+3^n(2,1)=(2\cdot3^n-2,\;3^n)$. Check at $n=1$: $B(0,1)=(4,3)$ and the formula gives $(6-2,\,3)=(4,3)$. $\checkmark$ As $n$ grows, the $3^n$ term dominates. The vector's direction approaches the dominant eigenvector $(2,1)$, while its length grows without bound.

---

### Retention Anchors

**Core primitives**

- Eigenpair: $A\mathbf v=\lambda\mathbf v$ with $\mathbf v\neq\mathbf 0$. Find it from $\det(A-\lambda I)=0$, then take the null space of $A-\lambda I$.
- $PDP^{-1}$ needs $n$ independent eigenvectors. $QDQ^T$ needs symmetry.
- Verify with $AP=PD$ or an eigenpair test, and add a second check such as $A^n$ or $\det A=\prod\lambda$.

**Causal edges**

- Symmetry $\Rightarrow$ real eigenvalues and perpendicular eigenvectors $\Rightarrow$ $Q^T=Q^{-1}$.
- Enough independent eigenvectors $\Rightarrow$ $P$ is invertible $\Rightarrow$ $A^n=PD^nP^{-1}$ $\Rightarrow$ dominant eigenvalue controls the long-run direction.
- $D$ describes the motion in eigen-coordinates. $P$ and $P^{-1}$ translate to and from standard coordinates.

**Boundary conditions**

- Repeated eigenvalue: look at the eigenspace size, not just the root. $S$ passes and $T$ fails in the entry example.
- No real roots (rotation-like): there is no real decomposition.
- Non-symmetric: the stretch directions need not be perpendicular, so do not use $Q^T$.
- A correct calculation is not the finish line. End every derivation with a geometric sentence naming the directions, the factors, and the area scale $\det A$.

## Chapter 7 Synthesis: Eigen-Decomposition

This chapter has one main idea. A matrix can look complicated in standard coordinates and simple in a well-chosen basis. Change of basis gives the translator. Diagonalization finds the basis where the motion is pure scaling. Matrix powers exploit that scaling. Orthonormal bases make the translator cheap. Symmetric matrices guarantee the cheap translator exists. The capstone runs the whole pipeline from a blank page.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    CB["Change of Basis: A_B = P^-1 A P"] -->|"ask which basis makes A_B simplest"| EIG["Eigenpairs: det(A - lambda I) = 0, then null space"]
    EIG -->|"n independent eigenvectors as columns of P"| DIAG["Diagonalization: AP = PD, so A = P D P^-1"]
    EIG -->|"repeated root with small null space"| FAIL["Defective: no full eigenbasis, no P^-1"]
    EIG -->|"no real roots, rotation-like"| NOREAL["No real decomposition"]
    DIAG -->|"inner P^-1 P pairs cancel"| POW["Powers: A^n = P D^n P^-1"]
    POW -->|"ratio of eigenvalues to the n goes to 0"| LONG["Long run: dominant eigenvalue sets direction and growth or decay"]
    POW -->|"cost: P^-1 by formula"| COST["Inverse is the bottleneck"]
    COST -->|"choose orthonormal columns"| ORTH["Orthogonal Q: Q^T Q = I, so Q^-1 = Q^T"]
    ORTH -->|"coordinates become dot products"| DOT["c_k = v dot u_k"]
    SYM["Symmetric: A^T = A"] -->|"discriminant (a-d)^2 + 4b^2 >= 0"| REAL["Real eigenvalues"]
    SYM -->|"(lambda - mu)(v dot w) = 0"| PERP["Perpendicular eigenvectors"]
    PERP -->|"normalize each column"| ORTH
    REAL --> SPEC["A = Q D Q^T: dot products, stretch, rebuild"]
    ORTH --> SPEC
    SPEC -->|"unit circle maps to ellipse"| GEO["Geometry: axes q_i, semi-axes abs(lambda_i), area scale det A"]
    DIAG --> CAP["Capstone: decompose, verify AP = PD, second check, geometric sentence"]
    SPEC --> CAP
    LONG --> CAP
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode if mixed up |
| --- | --- | --- | --- |
| $P$ vs $P^{-1}$ | You have a $B$-recipe and need a standard vector: $P$ builds vectors from recipes. | You have a standard vector and need its $B$-recipe: $P^{-1}$ reads recipes. | You report $(5,3)$ as a recipe when it is actually the built vector. |
| $A_B = P^{-1}AP$ vs $A = PA_BP^{-1}$ | You know $A$ and want the motion written in the new basis. | You know the motion in the new basis (for example, "double $\mathbf b_1$, flip $\mathbf b_2$") and want standard $A$. | The wrong order fails a test vector. Always check $A\mathbf b_j$ against what column $j$ promises. |
| Distinct eigenvalues vs independent eigenvectors | Distinct eigenvalues: a quick *sufficient* test that guarantees diagonalizability. | Repeated eigenvalue: you must count the null-space dimension of $A-\lambda I$. | Declaring $\begin{bmatrix}3&1\quad 0&3\end{bmatrix}$ diagonalizable because "it has eigenvalue 3." Its eigenspace is only a line. |
| $PDP^{-1}$ vs $QDQ^T$ | Any diagonalizable matrix, including non-symmetric ones with slanted eigenvectors. | Symmetric matrices only, with eigenvectors normalized to unit length. | Using $P^T$ as an inverse when the columns are not orthonormal gives $P^TP\neq I$. |
| Perpendicular vs orthonormal columns | Perpendicular only: coordinates need dividing by length squared, $c_k = \dfrac{v\cdot u_k}{\ell_k^2}$. | Orthonormal: coordinates are plain dot products, $c_k = v\cdot u_k$. | Coordinates come out scaled by $\ell_k^2$, too big or too small. |
| $D^n$ vs entry-wise $A^n$ | Powering a diagonal matrix: raise each diagonal entry, which is legitimate. | Powering a general matrix: go through $PD^nP^{-1}$ or multiply out. | Squaring each entry of $A$ ignores the cross terms in row-by-column sums. |
| Unique dominant eigenvalue vs a tie in absolute value | $\lvert\lambda_1\rvert$ strictly largest: one steady direction emerges. | $\lvert\lambda_1\rvert = \lvert\lambda_2\rvert$ (such as $1$ and $-1$): no single settling direction is guaranteed. | Predicting a steady direction for a vector that actually alternates forever. |
| Eigenvalue size vs sign | $\lvert\lambda\rvert$ controls growth, decay, and ellipse semi-axes. | The sign controls flipping. A negative eigenvalue flips along its line, and $\det A<0$ means orientation reverses. | Two matrices with the same ellipse picture get treated as the same motion. |

### Interleaved Practice Set

> [!question] Problem 1: Shadows, then powers  
> Let $A=\begin{bmatrix}2&1\quad 1&2\end{bmatrix}$ and $\mathbf v=(3,1)$.  
> (a) Write $A = QDQ^T$.  
> (b) Find the coordinates of $\mathbf v$ in the eigenbasis **using only dot products**.  
> (c) Compute $A^5\mathbf v$ without multiplying $A$ by itself, and describe the long-run behavior of $A^n\mathbf v$.

> [!check]- Answer & Why  
> **(a)** $A$ is symmetric, so the eigenvalues are real and the eigenvectors are perpendicular. The trace is 4 and the determinant is 3, so $\lambda^2-4\lambda+3=(\lambda-3)(\lambda-1)$. That gives $\lambda_1=3$ with $\mathbf q_1=\tfrac{1}{\sqrt2}(1,1)$, and $\lambda_2=1$ with $\mathbf q_2=\tfrac{1}{\sqrt2}(1,-1)$. So $Q=\tfrac{1}{\sqrt2}\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}$ and $D=\begin{bmatrix}3&0\quad 0&1\end{bmatrix}$.
>
> **(b)** Orthonormal columns turn coordinates into shadows. $c_1=\mathbf v\cdot\mathbf q_1=\tfrac{4}{\sqrt2}=2\sqrt2$ and $c_2=\mathbf v\cdot\mathbf q_2=\tfrac{2}{\sqrt2}=\sqrt2$. As a length check, $c_1^2+c_2^2=8+2=10=\mathbf v\cdot\mathbf v$. ✓
>
> **(c)** Each eigen-coordinate is multiplied by its own eigenvalue each step:  
> $A^5\mathbf v = 2\sqrt2\cdot3^5\,\mathbf q_1+\sqrt2\cdot1^5\,\mathbf q_2 = 486(1,1)+(1,-1)=(487,\,485).$  
> The dominant eigenvalue is 3, which is greater than 1, so the vector **grows** and its direction approaches the line through $(1,1)$. The $(1,-1)$ piece stays size 1 while the other piece explodes, since $(1/3)^n\to0$.
>
> *Units blended:* orthonormal coordinates, symmetric decomposition, matrix powers.

> [!question] Problem 2: Debug a classmate's decomposition  
> For $A=\begin{bmatrix}4&1\quad 2&3\end{bmatrix}$, a classmate writes:  
> $P=\begin{bmatrix}1&1\quad 1&-2\end{bmatrix},\quad D=\begin{bmatrix}2&0\quad 0&5\end{bmatrix},\quad A=PDP^{T}.$  
> Find **every** error, then give a correct decomposition with a verification and a second check.

> [!check]- Answer & Why  
> First, find the eigenpairs. The trace is 7 and the determinant is 10, so $(\lambda-5)(\lambda-2)=0$.
>
> - For $\lambda=5$: $A-5I=\begin{bmatrix}-1&1\quad 2&-2\end{bmatrix}$, which gives $\mathbf v_1=(1,1)$.
> - For $\lambda=2$: $A-2I=\begin{bmatrix}2&1\quad 2&1\end{bmatrix}$, which gives $\mathbf v_2=(1,-2)$.
>
> **Error 1, a pairing mismatch.** Column 1 of $P$ is the eigenvector for 5, but $D$ lists 2 first. Then $PD=\begin{bmatrix}2&5\quad 2&-10\end{bmatrix}$, while $AP=\begin{bmatrix}5&2\quad 5&-4\end{bmatrix}$. They don't match. Reordering is allowed only when the columns of $P$ and the entries of $D$ move together.
>
> **Error 2, the wrong inverse.** $A$ is not symmetric, so its eigenvectors need not be perpendicular: $(1,1)\cdot(1,-2)=-1\neq0$. Then $P^TP=\begin{bmatrix}2&-1\quad -1&5\end{bmatrix}\neq I$, so $P^T$ is not $P^{-1}$.
>
> **Correct version.** Use $D=\begin{bmatrix}5&0\quad 0&2\end{bmatrix}$ and $P^{-1}=\tfrac{1}{-3}\begin{bmatrix}-2&-1\quad -1&1\end{bmatrix}=\tfrac13\begin{bmatrix}2&1\quad 1&-1\end{bmatrix}$.
>
> - Verification: $AP=PD=\begin{bmatrix}5&2\quad 5&-4\end{bmatrix}$. ✓
> - Second check: $D$ has trace 7 and determinant 10, matching $A$. ✓
>
> **Geometric sentence:** $A$ stretches the $(1,1)$ direction by 5 and the $(1,-2)$ direction by 2. These directions are slanted, not perpendicular, and areas scale by 10.
>
> *Units blended:* diagonalization recipe, orthogonal-matrix boundary, change-of-basis invariants.

> [!question] Problem 3: Build a matrix from a description  
> Let $\mathbf b_1=(1,1)$ and $\mathbf b_2=(1,-1)$. A motion **doubles** $\mathbf b_1$ and **reverses** $\mathbf b_2$.  
> (a) Write the motion in the $B$-basis, $A_B$.  
> (b) Find the standard matrix $A$, and say which order of $P$ and $P^{-1}$ you need and why.  
> (c) Describe what $A$ does to the unit circle, including orientation and area.

> [!check]- Answer & Why  
> **(a)** Column $j$ of $A_B$ is the $B$-recipe of $A\mathbf b_j$. Since $A\mathbf b_1=2\mathbf b_1$ and $A\mathbf b_2=-\mathbf b_2$, we get $A_B=\begin{bmatrix}2&0\quad 0&-1\end{bmatrix}$.
>
> **(b)** Here we go *from* recipes *to* standard, so we rearrange $A_B=P^{-1}AP$ into $A=PA_BP^{-1}$. Read right to left: read the recipe, scale it, rebuild the vector. With $P=\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}$ and $P^{-1}=\tfrac12\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}$:  
> $A=\begin{bmatrix}2&-1\quad 2&1\end{bmatrix}\cdot\tfrac12\begin{bmatrix}1&1\quad 1&-1\end{bmatrix}=\begin{bmatrix}0.5&1.5\quad 1.5&0.5\end{bmatrix}.$
>
> - Test: $A(1,1)=(2,2)$ ✓ and $A(1,-1)=(-1,1)$ ✓.
> - $A$ came out symmetric. That is no accident, because $\mathbf b_1\perp\mathbf b_2$.
>
> **(c)** The unit circle becomes an ellipse with semi-axis 2 along $(1,1)$ and semi-axis 1 along $(1,-1)$. Since $\det A=0.25-2.25=-2$, the motion reverses orientation (from the $-1$ eigenvalue) and scales area by 2. The trace is $1=2+(-1)$. ✓
>
> *Units blended:* change of basis, diagonalization read backwards, symmetric-matrix geometry.

> [!question] Problem 4: Sort the matrices  
> For each matrix, decide: (i) Is it diagonalizable over the reals? (ii) Does it have a $QDQ^T$ form? (iii) Does $A^n\mathbf x_0$ settle into a single direction for a typical starting vector?
>
> $$
> M_1=\begin{bmatrix}3&1\\0&3\end{bmatrix},\quad M_2=\begin{bmatrix}0&1\\1&0\end{bmatrix},\quad M_3=\begin{bmatrix}0&-1\\1&0\end{bmatrix},\quad M_4=\begin{bmatrix}2&0\\0&2\end{bmatrix}
> $$

> [!check]- Answer & Why  
> **$M_1$:** (i) No. The only eigenvalue is 3, and $M_1-3I=\begin{bmatrix}0&1\quad 0&0\end{bmatrix}$ has a null space of dimension 1. That is one eigenvector line, not two. (ii) No, since it is not symmetric. (iii) The shortcut $PD^nP^{-1}$ is unavailable, so this question is outside our tools.
>
> **$M_2$:** (i) Yes. (ii) Yes, because it is symmetric with $\lambda=1$ along $(1,1)$ and $\lambda=-1$ along $(1,-1)$. (iii) **No.** The tie $\lvert1\rvert=\lvert-1\rvert$ means no dominant piece. For example, $(1,0)\to(0,1)\to(1,0)\to\cdots$ alternates forever at a steady size.
>
> **$M_3$:** (i) No. Here $\lambda^2+1=0$ has no real roots, because a 90° rotation leaves no direction unchanged. (ii) No. (iii) No; the vector keeps rotating.
>
> **$M_4$:** (i) Yes, since it is already diagonal. (ii) Yes. *Every* nonzero vector is an eigenvector, so *any* orthonormal pair works for $Q$. (iii) There is no single settling direction, because the eigenvalues tie. Every vector simply keeps its own direction and doubles each step.
>
> *Lesson:* "Repeated eigenvalue" decides nothing on its own ($M_1$ fails, $M_4$ passes), and "diagonalizable" does not guarantee a settling direction ($M_2$).
>
> *Units blended:* diagonalizability boundary, symmetric matrices, long-run behavior.

### Novel Transfer Challenge

> [!question] The rubber sheet  
> A sheet of rubber is stretched by a linear map $A$. An engineer reports three facts:
>
> 1. Drawn circles become ellipses whose axes are the **45° line** and the **−45° line**, with semi-axes **4** and **1** respectively.
> 2. A marker at $(1,1)$ lands at $(4,4)$.
> 3. The stretch **preserves orientation**: clockwise stays clockwise.
>
> You have not seen a problem quite like this before. Use the chapter's tools to:  
> (a) Explain why facts 1–3 together pin down the eigenvalues completely, including their signs, and reconstruct $A$.  
> (b) Find the matrix that **undoes** the stretch, without using the $2\times2$ inverse formula.  
> (c) The "undo" machine is applied over and over to the point $(2,0)$. Where does it end up in the long run, and why is this different from repeatedly applying $A$?

> [!check]- Answer & Why  
> **(a)** Perpendicular ellipse axes point to a symmetric $A=QDQ^T$, with $\mathbf q_1=\tfrac1{\sqrt2}(1,1)$ and $\mathbf q_2=\tfrac1{\sqrt2}(1,-1)$. The semi-axes give only $\lvert\lambda_1\rvert=4$ and $\lvert\lambda_2\rvert=1$, so the signs are still unknown.
>
> - Fact 2 says $A(1,1)=4(1,1)$, so $\lambda_1=+4$.
> - Fact 3 says $\det A=\lambda_1\lambda_2>0$, so $\lambda_2=+1$.
>
> Without fact 2, the pair $(-4,-1)$ would also pass fact 3, so all three facts are needed. The reconstruction is:  
> $A=QDQ^T=\begin{bmatrix}2.5&1.5\quad 1.5&2.5\end{bmatrix}.$
>
> - Check: $A(1,1)=(4,4)$ ✓, $A(1,-1)=(1,-1)$ ✓, $\det A=6.25-2.25=4=4\cdot1$ ✓.
>
> **(b)** Undoing a stretch means un-stretching each eigen-direction. Keep the same $Q$ and replace each $\lambda$ with $1/\lambda$:  
> $A^{-1}=Q\begin{bmatrix}1/4&0\quad 0&1\end{bmatrix}Q^T=\begin{bmatrix}5/8&-3/8\quad -3/8&5/8\end{bmatrix}.$
>
> - Check: row 1 of $A$ times column 1 is $\tfrac{12.5-4.5}{8}=1$, and row 1 times column 2 is $\tfrac{-7.5+7.5}{8}=0$. ✓
> - Why this works: $A^{-1}$ is just the power formula with $n=-1$, and $Q^T=Q^{-1}$ means no inverse computation is needed at all.
>
> **(c)** Split the starting point along the eigenvectors: $(2,0)=1\cdot(1,1)+1\cdot(1,-1)$. Then  
> $A^{-n}(2,0)=(1/4)^n(1,1)+1^n(1,-1)\;\longrightarrow\;(1,-1).$
>
> Under $A$, the dominant eigenvalue is 4, so points race outward along $(1,1)$. Under $A^{-1}$, the dominance **swaps**: the largest eigenvalue in absolute value is now $1$, which belongs to the $(1,-1)$ direction. And because that eigenvalue is exactly 1, the point does not just settle into a *direction*. It settles at the *point* $(1,-1)$ itself, the shadow of $(2,0)$ on the unstretched axis. The $(1,1)$ piece shrinks away at rate $(1/4)^n$.
>
> **Geometric sentence:** The undo map squeezes the 45° direction by a factor of 4 and leaves the −45° direction alone. It shrinks areas to $\tfrac14$, preserves orientation, and repeated use collapses every point onto the −45° line.
>
> *Units synthesized:* symmetric decomposition and its geometry, the determinant sign, orthogonal inverses, powers (extended to $n=-1$), and the dominant-eigenvalue boundary.

