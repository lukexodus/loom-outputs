## Induction: weak, strong, well-ordering

### Advance Organizer

**Goal.** You will learn to prove a claim of the form "for every whole number $n$ from some starting value on, ..." using induction. Each proof labels the **base case**, the **induction hypothesis**, and the exact line where that hypothesis is used. You will do this for a sum formula, a power inequality, and the statement "every integer $\ge 2$ is a product of primes."

**Notation.** A claim that depends on $n$ is written $P(n)$. For example, $P(n)$ might be "$1+2+\dots+n = \frac{n(n+1)}{2}$." Then $P(5)$ is the same claim with $5$ substituted for $n$. Each $P(n)$ is a single statement that is either true or false.

**Refreshers (one sentence each).**

- *Inequalities and thresholds (ch00.it07):* multiplying both sides of $\ge$ by a positive number keeps its direction, and a claim may hold only from a starting value $n_0$ on.
- *Exponents (ch00.it08):* $2^{k+1} = 2\cdot 2^k$, meaning one more doubling.
- *Summation (ch00.it10):* $\sum_{i=1}^{k+1} i$ is the sum up to $k$ plus one extra last term.
- *Direct proof and contradiction (ch00.it12):* a direct proof assumes the hypothesis and derives the conclusion. A contradiction proof assumes the opposite of the conclusion and reaches something impossible.

**Why this matters for algorithms.** Read this short program:

```
total = 0
for i = 1 to n:
    total = total + i
```

After pass number $n$, `total` holds $1+2+\dots+n$. A claim like "the total is $\frac{n(n+1)}{2}$" covers infinitely many values of $n$, and you cannot test them all. Induction is the tool that proves it for every $n$ at once. One more pass of the loop plays the role of one induction step.

**When this procedure applies.** Use it when both of these hold:

1. The claim is a for-all over whole numbers starting at some $n_0$.
2. A bigger case visibly contains smaller cases (a sum with one more term, a power with one more doubling, a number that splits into smaller numbers).

**Defaults used here.** All claims are over integers, and $n_0$ is stated every time. For prime factorization we prove the *existence* half only. The "only one way, up to order" half needs further tools and is not proved here.

---

### Entry Prediction

> [!question] Entry Prediction  
> A friend wants to prove $P(n)$: "$1+2+\dots+n = \frac{n(n+1)}{2}$ for every positive integer $n$." She runs a computer check for $n = 1, 2, \dots, 1000$, and every case is true.
>
> 1. Does this prove the claim for all $n$? Why or why not?
> 2. Suppose you could prove the rule "whenever $P(k)$ is true, $P(k+1)$ is also true," but you never checked $P(1)$. What can you conclude?
> 3. Suppose you proved $P(1)$ and also that rule. What do you predict follows?

> [!check]- Answer & Why
>
> 1. **No.** A thousand true cases say nothing about case $1001$. The whole numbers never run out, so no finite check covers them all. You need a *reason* that carries truth from one case to the next.
> 2. **Nothing.** The rule only says "if true here, then true next." With no case known to be true, the rule never gets switched on. A row of dominoes that are all ready to fall does nothing until the first one is pushed.
> 3. **$P(n)$ is true for every $n \ge 1$.** $P(1)$ is true. The rule turns that into $P(2)$, then $P(3)$, then $P(4)$, and so on. This push-plus-chain structure is induction. The rest of the unit shows why it is airtight and how to write it down.

---

### Conceptual Why + Worked Example

#### Concrete: a pattern you can see

Test the sum formula by hand:

| $n$ | $1+\dots+n$ | $\frac{n(n+1)}{2}$ |
| --- | --- | --- |
| 1 | 1 | 1 |
| 2 | 3 | 3 |
| 3 | 6 | 6 |
| 4 | 10 | 10 |
| 5 | 15 | 15 |

Look at how each row relates to the one above it. The sum for $n=5$ is the sum for $n=4$ plus $5$, so $10 + 5 = 15$. Each row is the previous row plus one new term. That link between neighbouring cases is the engine of induction.

#### Representational: the chain

```mermaid
flowchart LR
  A["Base case: P(1) checked directly"] --> B["P(1) true"]
  B -->|"step with k = 1"| C["P(2) true"]
  C -->|"step with k = 2"| D["P(3) true"]
  D -->|"step with k = 3"| E["P(4) true"]
  E -->|"and so on"| F["P(n) true for every n"]
```

The diagram has two ingredients. The **base case** is the first push, a direct check of the smallest case. The **inductive step** is one reusable argument. It is written once, with a stand-in number $k$, and it supplies every arrow in the chain.

#### Abstract: the recipe (weak induction)

To prove $P(n)$ for all integers $n \ge n_0$:

1. **Base case.** Show $P(n_0)$ directly.
2. **Inductive step.** Let $k \ge n_0$ be *one* arbitrary but fixed integer (a single unknown number, not "all numbers").
   - **Induction hypothesis (IH):** assume $P(k)$ is true.
   - Prove $P(k+1)$.
3. **Mark** the line where you use the IH, then conclude.

The step proves the *implication* "$P(k)$ implies $P(k+1)$" for a generic $k$, using a direct proof: assume the hypothesis, derive the conclusion. You are not claiming $P(k)$ is true. You are proving an "if."

---

#### Worked Example 1: $1+2+\dots+n = \frac{n(n+1)}{2}$

**Claim $P(n)$:** $\displaystyle\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$ for every integer $n \ge 1$. Here $n_0 = 1$.

**Base case ($n=1$).**

- Left side: $\sum_{i=1}^{1} i = 1$.
- Right side: $\frac{1\cdot 2}{2} = 1$.
- They match, so $P(1)$ is true. *(Direct check, no hypothesis needed.)*

**Induction hypothesis.** Fix an integer $k \ge 1$ and assume

$$
\sum_{i=1}^{k} i = \frac{k(k+1)}{2}.
$$

**Goal.** Substitute $k+1$ for $n$ on both sides of $P(n)$. This tells us exactly what to reach:

$$
\sum_{i=1}^{k+1} i = \frac{(k+1)(k+2)}{2}.
$$

**Step, line by line.**

$$
\sum_{i=1}^{k+1} i \;=\; \Big(\sum_{i=1}^{k} i\Big) + (k+1)
$$

*Rationale: split off the last term. The bracket is now exactly the left side of the IH.*

$$
=\; \frac{k(k+1)}{2} + (k+1) \qquad \leftarrow \textbf{IH used here}
$$

*Rationale: replace the bracket by what the IH says it equals. This is the only line that connects case $k$ to case $k+1$.*

$$
=\; \frac{k(k+1)}{2} + \frac{2(k+1)}{2}
$$

*Rationale: write $k+1$ over the common denominator $2$.*

$$
=\; \frac{(k+1)(k+2)}{2}
$$

*Rationale: factor out the shared $(k+1)$. This matches the goal.*

**Conclusion.** The base case holds and the step holds for every $k \ge 1$, so $P(n)$ is true for all $n \ge 1$.

> **Sanity test for any induction proof.** Circle the line where you use the IH. If you cannot find one, nothing links $k$ to $k+1$, and the argument is suspect.

---

#### Why the two parts reach every $n$: well-ordering

The chain picture is convincing, but "and so on" hides something. Here is the exact reason it works.

**Well-ordering principle.** Every non-empty collection of positive integers has a smallest member. Equivalently, you cannot descend forever through positive integers: from $n$, a strictly decreasing list such as $7 > 4 > 2 > 1$ must stop after at most $n$ entries.

**Why base + step proves everything (proof by contradiction).**

1. Suppose the base case and the step are both proved, but $P(n)$ fails for some $n \ge 1$.
2. Collect all failing values into a collection $F$. It is non-empty, so by well-ordering it has a smallest member $m$.
3. $m \ne 1$, because the base case says $P(1)$ is true. So $m \ge 2$, and $m-1$ is a positive integer smaller than $m$.
4. Since $m$ is the *smallest* failure, $m-1$ is not a failure. So $P(m-1)$ is true.
5. Apply the step with $k = m-1$. It gives $P(m)$ true. But $m \in F$ says $P(m)$ is false. This is a contradiction.

So $F$ is empty, and no failure exists. The induction proof is valid because the whole numbers cannot descend forever.

> **Boundary note.** This reasoning *needs* well-ordering. It fails for positive fractions: $1 > \tfrac12 > \tfrac13 > \cdots$ descends forever and has no smallest member. Induction is a tool for whole numbers, not for fractions or real numbers.

---

#### Strong induction: when the step reaches further back

Weak induction hands you only $P(k)$ when proving $P(k+1)$. Some claims need more. Take this one:

> **$Q(n)$:** $n$ is a product of primes, for every integer $n \ge 2$.

**Terms.** A **prime** is an integer $\ge 2$ whose only positive divisors are $1$ and itself. A single prime counts as a product of one prime. An integer $\ge 2$ that is not prime is **composite**. It has a divisor $a$ with $1 < a < n$, so $n = a \cdot b$ where $b = n/a$ is a whole number. Since $a > 1$ we get $b < n$, and since $a < n$ we get $b > 1$. So **both factors lie strictly between $1$ and $n$.**

**Why weak induction is awkward.** Take $n = 12 = 3 \times 4$. The pieces $3$ and $4$ are far below $11$, and knowing $Q(11)$ does not help, because $11$ is prime and unrelated to $12$. The pieces can be *any* smaller sizes.

**Strong induction recipe.** To prove $P(n)$ for all $n \ge n_0$:

1. **Base case(s):** prove the first one or more cases directly.
2. **Step:** fix $k$ beyond the base cases. The **strong IH** is that $P(m)$ is true for *every* $m$ with $n_0 \le m < k$. Prove $P(k)$.

The word *strong* means the hypothesis is bigger. It is still only the cases *below* $k$, never $k$ itself and never anything above.

---

#### Worked Example 2: every integer $n \ge 2$ is a product of primes

**Claim $Q(n)$:** $n$ is a product of primes, for all integers $n \ge 2$. Here $n_0 = 2$.

**Base case ($n = 2$).** $2$ is prime, so it is a product of one prime.

**Strong IH.** Fix an integer $k \ge 3$ and assume $Q(m)$ is true for every integer $m$ with $2 \le m < k$.

**Goal.** Show $Q(k)$. Split on whether $k$ is prime, since every integer $\ge 2$ is one or the other.

- **Case 1: $k$ is prime.** Then $k$ is a product of one prime. *(The IH is not needed here.)*
- **Case 2: $k$ is composite.** Then $k = a \cdot b$ with $2 \le a < k$ and $2 \le b < k$, as shown above.
  - Both $a$ and $b$ lie in the range $2 \le m < k$, so the **strong IH applies to each** $\leftarrow$ **IH used here, twice**. So $a = p_1 p_2 \cdots p_r$ and $b = q_1 q_2 \cdots q_s$ with every $p_i$ and $q_j$ prime.
  - Then $k = p_1 \cdots p_r \, q_1 \cdots q_s$, a product of primes.

**Conclusion.** The base case holds and the step holds for every $k \ge 3$, so $Q(n)$ is true for all $n \ge 2$.

```mermaid
flowchart TD
  K["Want Q(k): k composite, so k = a times b with 2 <= a, b < k"] --> A["Q(a) true by strong IH: a is a product of primes"]
  K --> B["Q(b) true by strong IH: b is a product of primes"]
  A --> C["Join both lists of primes: k is a product of primes"]
  B --> C
```

---

#### Same engine, third phrasing: smallest counterexample

The same proof can be written with well-ordering directly.

Suppose some integer $\ge 2$ is *not* a product of primes. By well-ordering, there is a smallest such integer $m$.

- $m$ is not prime, since a prime is a product of one prime. So $m = a \cdot b$ with $2 \le a, b < m$.
- Both $a$ and $b$ are smaller than the smallest failure, so both are products of primes.
- Joining them makes $m$ a product of primes. This contradicts $m$ being a failure.

So no failure exists. In this phrasing, the "IH" is "everything smaller than the smallest failure is fine."

| Phrasing | You assume | You prove | Best when |
| --- | --- | --- | --- |
| Weak induction | $P(k)$ only | $P(k+1)$ | case $k+1$ contains case $k$ directly |
| Strong induction | $P(m)$ for all $m<k$ | $P(k)$ | case $k$ splits into smaller cases of unpredictable size, or reaches back more than one step |
| Smallest counterexample | $P$ fails somewhere; take the smallest failure | a contradiction | you can show a failure must have a smaller failure |

---

### Faded Example

> [!question] Faded Example 1 (weak induction): $2^n > n$  
> **Claim:** for every integer $n \ge 0$, $2^n > n$.
>
> **Base case ($n = 0$):** $2^0 =$ **(1)**, and $0$ is smaller than that, so $P(0)$ is true.
>
> **IH:** fix an integer $k \ge 0$ and assume **(2)**.
>
> **Goal:** show **(3)**.
>
> **Step:** $2^k$ and $k$ are whole numbers, so $2^k > k$ means $2^k \ge$ **(4)**. Then
>
> $$
> 2^{k+1} = 2\cdot 2^k \ge \text{(5)} = 2k+2 > k+1,
> $$
>
> where the last inequality holds because **(6)**.
>
> **Which line uses the IH?** **(7)**

> [!check]- Answer & Why
>
> 1. **$1$.** Any number to the power $0$ is $1$, and $0 < 1$.
> 2. **$2^k > k$.** This is $P(k)$, the claim with $n$ replaced by $k$.
> 3. **$2^{k+1} > k+1$.** Replace $n$ by $k+1$ everywhere, including the exponent.
> 4. **$k+1$.** No whole number lies strictly between $k$ and $k+1$, so "bigger than $k$" means "at least $k+1$." Without this move, $2\cdot 2^k > 2k$ would give only $2k$, which is too weak when $k = 0$.
> 5. **$2(k+1)$.** Multiplying both sides of $2^k \ge k+1$ by the positive number $2$ keeps the direction.
> 6. **$k+1 > 0$ because $k \ge 0$.** Subtract $k+1$ from both sides of $2k+2 > k+1$ to get $k+1 > 0$, which holds.
> 7. **The line "$2^k > k$ means $2^k \ge k+1$."** That is where $P(k)$ is invoked. Everything after it is algebra on the result. The IH links the two cases because $2^{k+1}$ is made from $2^k$ by one more doubling.

> [!question] Faded Example 2 (strong induction, several base cases): stamps  
> **Claim:** every amount of $n \ge 12$ cents can be paid exactly using only 4-cent and 5-cent stamps.
>
> **Base cases:** $12 = 4\cdot 3$; $13 =$ **(1)**; $14 =$ **(2)**; $15 =$ **(3)**.
>
> **Strong IH:** fix $k \ge 16$ and assume every amount $m$ with $12 \le m < k$ can be paid.
>
> **Step:** consider the amount $k - 4$. Check that **(4)**. Then pay $k-4$ by the IH and **(5)** to get $k$.
>
> **Why is the single base case $12$ not enough?** **(6)**

> [!check]- Answer & Why
>
> 1. **$13 = 4\cdot 2 + 5$.** One 5-cent stamp and two 4-cent stamps.
> 2. **$14 = 4 + 5\cdot 2$.** One 4-cent stamp and two 5-cent stamps.
> 3. **$15 = 5\cdot 3$.** Three 5-cent stamps.
> 4. **$12 \le k-4 < k$.** Since $k \ge 16$, we get $k-4 \ge 12$. And $k-4 < k$ is obvious. Both facts put $k-4$ inside the range where the strong IH applies.
> 5. **Add one more 4-cent stamp.** Paying $k-4$ and then adding $4$ pays exactly $k$.
> 6. **The step reaches back by $4$.** It only proves $k$ when $k-4$ is already inside the claim, that is, when $k \ge 16$. For $k = 13, 14, 15$ it would use $9, 10, 11$, which are below $12$, so the IH says nothing about them. (In fact $11$ cannot be paid at all.) Each of $13, 14, 15$ must be checked directly. A step that jumps back $j$ places needs $j$ base cases.

---

### Boundary Conditions & Failure Modes

**Failure 1: a valid step with no base case proves nothing.**  
Let $P(n)$ be "$n^2 + n$ is odd." Suppose $n^2+n$ is odd for some $k$. Then

$$
(k+1)^2 + (k+1) = (k^2 + k) + (2k+2),
$$

which is odd plus even, so odd. The step is genuinely correct. But $P(1)$ says $1 + 1 = 2$ is odd, which is false, and in fact $n^2+n$ is *always* even. With no true first case, the chain never starts. This is why the base case is not optional.

**Failure 2 (misconception: "the step may assume $P(n)$ for all $n$").**  
This is circular. Assuming $P(n)$ for *all* $n$ assumes the conclusion. You would be able to "prove" anything, because the hypothesis already says it. In weak induction you assume $P(k)$ for **one** fixed $k$. In strong induction you assume $P(m)$ only for the values $m$ **below** $k$.

**Failure 3 (misconception: "one base case always suffices").**  
The number of base cases must match how far back the step reaches. Stamps with a jump of $4$ needed four base cases. A step that reaches back to $k-2$ needs two base cases. When you write a step, ask: what is the *smallest* $k$ for which this argument works? Every case below that must be a base case.

**Failure 4: using the IH outside its range.**  
In the stamp proof, applying the IH to $k-4$ when $k = 14$ means using $P(10)$, but $10 < 12$ lies outside the claim. Always verify $n_0 \le (\text{the case you cite}) < k$.

**Failure 5: whole numbers only.**  
Positive fractions have no smallest member and can descend forever ($1, \tfrac12, \tfrac13, \dots$), so the well-ordering argument breaks. Induction "one step at a time" never reaches $\tfrac12$ from $1$.

**Failure 6: confusing verifying with discovering.**  
Induction can *confirm* a formula you already have. It does not tell you what the formula should be. Use earlier tools (pairing, multiply-and-subtract) to find a formula, then induction to certify it.

**Failure 7: sloppy goal.**  
Write out $P(k+1)$ by substituting $k+1$ for $n$ *everywhere*, including inside exponents and sum bounds, before you start the step. Without the goal written down, algebra wanders.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A (unassisted)  
> Prove by induction, labeling the **base case**, the **induction hypothesis**, the **goal**, and the line where the **IH is used**:
>
> $$
> \sum_{i=0}^{n} 2^i = 2^{n+1} - 1 \quad \text{for every integer } n \ge 0.
> $$

> [!check]- Answer & Why  
> **Claim $P(n)$:** $\sum_{i=0}^{n} 2^i = 2^{n+1} - 1$, with $n_0 = 0$.
>
> **Base case ($n=0$):** left side $= 2^0 = 1$; right side $= 2^1 - 1 = 1$. They match.
>
> **IH:** fix $k \ge 0$ and assume $\sum_{i=0}^{k} 2^i = 2^{k+1} - 1$.
>
> **Goal:** $\sum_{i=0}^{k+1} 2^i = 2^{k+2} - 1$.
>
> **Step:**
>
> $$
> \sum_{i=0}^{k+1} 2^i = \Big(\sum_{i=0}^{k} 2^i\Big) + 2^{k+1} = (2^{k+1} - 1) + 2^{k+1} \;\leftarrow\; \text{IH used} = 2\cdot 2^{k+1} - 1 = 2^{k+2} - 1.
> $$
>
> **Why it works:** splitting off the last term exposes the smaller sum. The IH replaces that smaller sum with a closed form. The exponent law $2\cdot 2^{k+1} = 2^{k+2}$ finishes the job. This is the same formula you derived earlier by multiply-and-subtract. That method *found* it, and induction *certifies* it.

> [!question] Problem B (transfer): a new coin system  
> A shop sells only 3-cent and 5-cent stamps. Claim: every amount $n \ge 8$ cents can be paid exactly.
>
> 1. How many base cases does your step need, and why?
> 2. Prove the claim by strong induction.
> 3. Give a counterexample showing the threshold cannot be lowered to $n_0 = 7$.

> [!check]- Answer & Why  
> **1. Three base cases: $8, 9, 10$.** The natural step uses $k-3$ (add one 3-cent stamp). It reaches back $3$, so it works only when $k - 3 \ge 8$, that is, $k \ge 11$. The amounts $8, 9, 10$ would reach down to $5, 6, 7$, outside the claim, so they must be checked directly.
>
> **2. Proof.**
>
> - *Base cases:* $8 = 3 + 5$; $9 = 3\cdot 3$; $10 = 5\cdot 2$.
> - *Strong IH:* fix $k \ge 11$ and assume every $m$ with $8 \le m < k$ can be paid.
> - *Step:* $k \ge 11$ gives $k - 3 \ge 8$, and $k - 3 < k$. So the IH applies to $k-3$ $\leftarrow$ **IH used here**. Pay $k-3$, then add one 3-cent stamp to pay exactly $k$.
> - Base cases plus the step cover every $n \ge 8$.
>
> **3. Counterexample: $n = 7$.** Using $5$ leaves $2$, which no 3-cent stamp can pay. Using no 5-cent stamp needs $7$ to be a multiple of $3$, and it is not. So $7$ cannot be paid, and the claim is false from $7$ on. A single counterexample refutes a for-all claim, so the true threshold is exactly $n_0 = 8$.

---

### Retention Anchors

**Decision triggers** (when you see this, reach for that):

- *"For all integers $n \ge n_0$," and the sum or power for $n+1$ visibly contains the one for $n$* $\to$ **weak induction**.
- *A number or structure splits into smaller parts of unpredictable size, or the step reaches back $j > 1$ places* $\to$ **strong induction**.
- *You can show a smallest failure would force an even smaller failure* $\to$ **well-ordering / smallest counterexample**.
- *The set is not whole numbers (fractions, reals)* $\to$ **these tools do not apply**.

**Invariants (must hold in every correct proof):**

- The base case is proved **directly** and **first**.
- The step is proved for a **generic** $k$, never for specific values only.
- Weak IH $= P(k)$. Strong IH $= P(m)$ for all $m$ with $n_0 \le m < k$. Never "all $n$."
- Every use of the IH cites a case that is **$\ge n_0$ and $< k$** (or exactly $k$ in weak induction).
- Number of base cases $\ge$ how far back the step reaches.
- You can **circle the line** where the IH is used.

**Common error traps:**

| Trap | Symptom | Fix |
| --- | --- | --- |
| Assume $P$ for all $n$ | the step "proves" itself | assume only $P(k)$, or only the cases below $k$ |
| Skip or weaken base case | step is valid but the claim is false (like $n^2+n$ odd) | prove the first case directly |
| Too few base cases | the step cites cases outside the claim | list what $k$ the step needs, base-case the rest |
| IH never used | proof has no link between $k$ and $k+1$ | find the line connecting smaller to larger |
| Goal not written | algebra drifts | write $P(k+1)$ by full substitution first |
| Treating checked examples as proof | "true for 1000 values" | examples never replace a step |

**One-line memory:** *push the first domino, prove each domino knocks the next, and remember the dominoes line up because whole numbers cannot descend forever.*

The next unit looks at the same "smaller cases feed bigger cases" shape from the other direction.
