## Radical and Hidden-Quadratic Equations

### Advance Organizer

**Goal.** Solve two families of equations that are not quadratics on their surface but become quadratics after one move:

1. **Radical equations** have the unknown inside a root sign, as in $\sqrt{x+7} = x - 5$. The move is to *square both sides*.
2. **Hidden-quadratic equations** (also called equations *quadratic in form*) repeat one chunk, once by itself and once squared, as in $x^4 - 13x^2 + 36 = 0$. The move is to *rename the chunk*.

You will also learn to say exactly **where false answers can enter**, and why.

**Quick refreshers (direct prerequisites).**

- *Zero Product Property (ch07.it05):* if $AB = 0$, then $A = 0$ or $B = 0$.
- *Roots and rational exponents (ch06.it03):* $\sqrt{a}$ means the **non-negative** number whose square is $a$, so $\sqrt{9} = 3$, never $-3$. Also, $x^{1/3} = \sqrt[3]{x}$.

**When this procedure applies.**

| You see… | Procedure |
| --- | --- |
| An even root ($\sqrt{\ }$, $\sqrt[4]{\ }$) containing the unknown | Isolate, square, solve, **check every candidate** |
| A chunk $C$ appearing as both $C^2$ and $C$ | Substitute $u = C$, solve for $u$, translate back |
| An odd root ($\sqrt[3]{\ }$) containing the unknown | Isolate, cube, solve (cubing never adds false answers; see Boundary Conditions) |

**Vocabulary pre-trained here.** A **radical** is an expression under a root sign. A **candidate** is a value your algebra produced that you have not yet tested. An **extraneous root** is a candidate that fails the original equation. You met extraneous solutions in rational equations (ch08.it03); this unit adds a second source of them.

---

> [!question] Entry Prediction  
> Start with an equation whose only solution is obvious: $x = 3$.  
> Square both sides to get $x^2 = 9$.  
> (a) How many solutions does $x^2 = 9$ have?  
> (b) Did squaring *keep*, *lose*, or *gain* solutions?  
> (c) Predict: if you solve $\sqrt{x+7} = x - 5$ by squaring, will every number you find actually work?

> [!check]- Answer & Why  
> (a) Two: $x = 3$ and $x = -3$.  
> (b) It **gained** one. The original equation said $x$ is $3$. The squared equation only says "$x$ is a number whose square is $9$," and $-3$ also fits that description. Squaring threw away the sign information.  
> (c) Not necessarily. Squaring may admit a stranger, just as it admitted $-3$ here. You will see below that $\sqrt{x+7} = x - 5$ produces two candidates and only one survives.

---

### Conceptual Why + Worked Example

#### Concrete: squaring forgets the sign

Suppose someone says "I squared my number and got $25$." You cannot recover the number: it was $5$ or $-5$.

| Number $a$ | $-3$ | $-2$ | $2$ | $3$ |
| --- | --- | --- | --- | --- |
| Square $a^2$ | $9$ | $4$ | $4$ | $9$ |

Two different inputs land on the same square. Squaring is a **many-to-one** step: you can always go forward, but you cannot always come back. This is the **irreversibility of squaring**.

#### Representational: the logic arrows (spiral to ch02.it02)

In ch02.it02 you separated **if-then** (one direction) from **if and only if** (both directions). Squaring is an if-then step:

$$
A = B \;\Longrightarrow\; A^2 = B^2 \qquad \text{(always true: equal numbers have equal squares)}
$$

The reverse arrow fails. Here is exactly what $A^2 = B^2$ *does* tell you, using only established tools:

$$
\begin{aligned}
A^2 = B^2 &\iff A^2 - B^2 = 0 && \text{subtract } B^2 \text{ (reversible)}\\
&\iff (A - B)(A + B) = 0 && \text{difference of squares}\\
&\iff A = B \;\text{ or }\; A = -B && \text{zero product property}
\end{aligned}
$$

So the squared equation has **two parents**: the original $A = B$ and a **partner equation** $A = -B$. Every solution of the original survives squaring, but any solution of the partner sneaks in too.

#### Abstract: the invariant

$$
\text{Solutions of } A^2 = B^2 \;=\; \text{Solutions of } A = B \;\cup\; \text{Solutions of } A = -B
$$

That is why **checking for extraneous roots** is part of the procedure, not an optional extra. Substitution into the *original* equation is the only test that separates the two parents.

This is the same pattern as ch08.it03: multiplying both sides by a denominator that could equal zero is also a one-way move, and it too lets in values the original rejects. **Any one-way step creates a duty to check.**

The diagram below shows the two parents of one squared equation from the worked example that follows.

```mermaid
flowchart LR
    O["Original: √(x+7) = x − 5 — solution set {9}"] -- "squaring (one-way)" --> S["Squared: x + 7 = (x − 5)² — solution set {2, 9}"]
    P["Partner: √(x+7) = −(x − 5) — solution set {2}"] -- "squaring (one-way)" --> S
```

#### Worked Example 1: a radical equation

Solve $\sqrt{x+7} = x - 5$.

$$
\begin{aligned}
\sqrt{x+7} &= x - 5 && \text{radical already isolated on the left}\\
\left(\sqrt{x+7}\right)^2 &= (x-5)^2 && \text{square both sides: ONE-WAY step, so candidates must be checked}\\
x + 7 &= x^2 - 10x + 25 && \text{left: } (\sqrt{E})^2 = E;\ \text{right: square of a binomial, } (a-b)^2 = a^2 - 2ab + b^2\\
0 &= x^2 - 11x + 18 && \text{subtract } x \text{ and } 7 \text{ from both sides (reversible)}\\
0 &= (x - 2)(x - 9) && \text{sum-product: } (-2)(-9) = 18,\ (-2) + (-9) = -11\\
x = 2 &\;\text{ or }\; x = 9 && \text{zero product property; these are CANDIDATES, not answers yet}
\end{aligned}
$$

**Check each candidate in the original equation.**

| Candidate | Left: $\sqrt{x+7}$ | Right: $x - 5$ | Equal? | Verdict |
| --- | --- | --- | --- | --- |
| $x = 9$ | $\sqrt{16} = 4$ | $4$ | yes | keep |
| $x = 2$ | $\sqrt{9} = 3$ | $-3$ | no | extraneous |

**Solution set:** $\{9\}$.

**Where did $x = 2$ come from?** It solves the partner equation $\sqrt{x+7} = -(x-5) = 5 - x$: indeed $\sqrt{9} = 3 = 5 - 2$. It entered at the squaring line and nowhere else; every other line was reversible.

**Early warning sign (optional shortcut).** A principal square root is never negative, so any solution must make the right side $x - 5 \ge 0$. The candidate $x = 2$ gives $-3$, which flags it immediately. The full substitution check is still the reliable test.

#### Worked Example 2: a hidden quadratic

Solve $x^4 - 13x^2 + 36 = 0$.

The chunk $x^2$ appears by itself, and $x^4 = (x^2)^2$ is its square (power of a power). So the equation is a quadratic in disguise. **Substitution into quadratic form** means giving that chunk a new name.

$$
\begin{aligned}
\text{Let } u &= x^2. && \text{name the repeated chunk; then } x^4 = u^2\\
u^2 - 13u + 36 &= 0 && \text{rewrite: an ordinary quadratic in } u\\
(u - 4)(u - 9) &= 0 && \text{sum-product: } 4 \cdot 9 = 36,\ 4 + 9 = 13\\
u = 4 &\;\text{ or }\; u = 9 && \text{zero product property}\\
x^2 = 4 &\;\text{ or }\; x^2 = 9 && \text{translate back: replace } u \text{ by } x^2 \text{ (do not stop at } u\text{!)}\\
x = \pm 2 &\;\text{ or }\; x = \pm 3 && \text{square-root property}
\end{aligned}
$$

**Solution set:** $\{-3, -2, 2, 3\}$.

**Check one:** $x = -3$ gives $81 - 13(9) + 36 = 81 - 117 + 36 = 0$. ✓

**Why no extraneous roots here?** Renaming a chunk changes nothing about the numbers, and every line is an "if and only if." Checking still catches arithmetic slips, but no one-way step occurred.

---

### Faded Example

The procedure, as a map you can follow:

```mermaid
flowchart TD
    A["Equation contains an even root of the unknown"] --> B["Isolate one radical on one side"]
    B --> C["Square both sides — one-way step"]
    C --> D{"Is a radical still present?"}
    D -- "yes" --> B
    D -- "no" --> E["Solve the polynomial equation"]
    E --> F["List the candidates"]
    F --> G["Substitute each candidate into the ORIGINAL equation"]
    G --> H["True: keep it"]
    G --> I["False: reject it as extraneous"]
```

> [!question] Faded Part A — radical equation  
> Solve $\sqrt{2x+1} + 1 = x$. Fill in each blank and give the reason.
>
> 1. Isolate the radical: $\sqrt{2x+1} = \underline{\quad ? \quad}$
> 2. Square both sides: $2x + 1 = \underline{\quad ? \quad}$ (expand carefully)
> 3. Collect on one side: $x^2 - 4x = 0$
> 4. Factor and list candidates: $\underline{\quad ? \quad}$
> 5. Check each candidate in the **original** equation: $\underline{\quad ? \quad}$
> 6. Solution set: $\underline{\quad ? \quad}$

> [!check]- Answer & Why
>
> 1. $\sqrt{2x+1} = x - 1$, by subtracting $1$ from both sides. Isolating first means the square will remove the root completely.
> 2. $2x + 1 = x^2 - 2x + 1$. The right side is a binomial squared, $(x-1)^2 = x^2 - 2x + 1$, not $x^2 + 1$. This line is the one-way step.
> 3. Subtracting $2x + 1$ from both sides gives $x^2 - 4x = 0$.
> 4. $x(x - 4) = 0$, so the candidates are $x = 0$ or $x = 4$.
> 5. For $x = 4$: $\sqrt{9} + 1 = 4$, which equals $x$. ✓ For $x = 0$: $\sqrt{1} + 1 = 2$, but $x = 0$. ✗ So $0$ is extraneous.
> 6. $\{4\}$.
>
> **Why $0$ appeared:** it solves the partner $\sqrt{2x+1} = -(x - 1) = 1 - x$, since $\sqrt{1} = 1 = 1 - 0$. The squaring line could not tell the two apart.

> [!question] Faded Part B — hidden quadratic  
> Solve $2x^4 - 7x^2 - 4 = 0$.
>
> 1. Let $u = \underline{\quad ? \quad}$, so the equation becomes $2u^2 - 7u - 4 = 0$.
> 2. ac method: $ac = -8$; the pair multiplying to $-8$ and adding to $-7$ is $\underline{\quad ? \quad}$.
> 3. Factored: $(2u + 1)(u - 4) = 0$, so $u = -\tfrac{1}{2}$ or $u = 4$.
> 4. Translate back: $x^2 = -\tfrac{1}{2}$ gives $\underline{\quad ? \quad}$; $x^2 = 4$ gives $\underline{\quad ? \quad}$.
> 5. Solution set: $\underline{\quad ? \quad}$

> [!check]- Answer & Why
>
> 1. $u = x^2$, because $x^4 = (x^2)^2 = u^2$.
> 2. $-8$ and $1$, since $(-8)(1) = -8$ and $-8 + 1 = -7$.
> 3. (Given.)
> 4. $x^2 = -\tfrac12$ has **no real solution**: a real number squared is never negative. $x^2 = 4$ gives $x = \pm 2$.
> 5. $\{-2, 2\}$.
>
> **Why:** the $u$-equation had two solutions, but one of them is a value $x^2$ can never take. Translating back is where you learn which $u$-values are reachable. Check: $2(16) - 7(4) - 4 = 32 - 28 - 4 = 0$. ✓

---

### Boundary Conditions & Failure Modes

#### Failure 1: squaring a two-term side term by term

**Misconception:** "$(a + b)^2 = a^2 + b^2$." Numbers refute it at once: $(3+4)^2 = 49$, but $3^2 + 4^2 = 25$. The missing piece is the cross term $2ab$ (the two rectangles in the area picture of $(a+b)^2$).

Watch it ruin a real equation, $\sqrt{x+5} = 1 + \sqrt{x}$:

| Wrong (term by term) | Right (binomial square) |
| --- | --- |
| $x + 5 = 1 + x$ | $x + 5 = 1 + 2\sqrt{x} + x$ |
| $5 = 1$: "no solution" | $4 = 2\sqrt{x}$, so $\sqrt{x} = 2$ |
| (false conclusion) | $x = 4$; check: $\sqrt{9} = 3 = 1 + 2$ ✓ |

The wrong method *lost* a true solution. Note the right method needed a second round: after the first squaring a radical remained, so the procedure loops back to "isolate."

#### Failure 2: believing squaring preserves the solution set

**Misconception:** "Squaring both sides is just doing the same thing to both sides, so it's safe." Doing the same operation to both sides keeps every old solution, but it is an *equivalence* only if the operation can be undone uniquely. Squaring cannot (both $3$ and $-3$ square to $9$). Counterexample: $x = 3$ has solution set $\{3\}$; $x^2 = 9$ has $\{-3, 3\}$.

#### Other failure modes

| Failure | What goes wrong | Repair |
| --- | --- | --- |
| Squaring before isolating | $\sqrt{x} + 2 = x$ squared gives $x + 4\sqrt{x} + 4 = x^2$; the root survives | Isolate first: $\sqrt{x} = x - 2$ |
| Checking in the squared equation | Every candidate satisfies the squared equation, so this proves nothing | Check in the **original** |
| Checking with rounded decimals | Rounding can make a false equality look true | Check with exact values |
| Several squarings | Each round is a new one-way step | Collect all candidates, then check each at the end |
| Stopping at $u$ | $u$-values are not $x$-values | Always translate back |

#### Failure 3: forgetting what the chunk can equal

If $u$ stands for $\sqrt{x}$ or $x^2$, then $u$ can never be negative. Example: $x + \sqrt{x} - 6 = 0$. Let $u = \sqrt{x}$, so $u^2 = x$:

$$
u^2 + u - 6 = 0 \;\Rightarrow\; (u + 3)(u - 2) = 0 \;\Rightarrow\; u = -3 \text{ or } u = 2.
$$

$\sqrt{x} = -3$ is impossible (principal roots are non-negative), so reject it. $\sqrt{x} = 2$ gives $x = 4$. Check: $4 + 2 - 6 = 0$. ✓ Solution set $\{4\}$.

#### Where the procedure is safe: odd roots

Cubing **is** reversible: cubes keep the sign of the number, and different real numbers have different cubes. So $\sqrt[3]{x - 1} = -2$ gives $x - 1 = -8$, $x = -7$, with no partner equation to worry about. Still check, but only to catch slips. *Extraneous roots come from even powers, not from odd ones.*

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit 1 — unassisted  
> Solve $\sqrt{3x + 10} = x + 2$. Show every line with a reason, and state the solution set.

> [!check]- Answer & Why
>
> $$
> \begin{aligned}
> 3x + 10 &= (x + 2)^2 = x^2 + 4x + 4 && \text{square (one-way); binomial square}\\
> 0 &= x^2 + x - 6 && \text{subtract } 3x + 10\\
> 0 &= (x + 3)(x - 2) && \text{sum-product}\\
> x = -3 &\;\text{ or }\; x = 2 && \text{candidates}
> \end{aligned}
> $$
>
> Check $x = 2$: $\sqrt{16} = 4$ and $2 + 2 = 4$. ✓ Check $x = -3$: $\sqrt{1} = 1$ but $-3 + 2 = -1$. ✗  
> **Solution set $\{2\}$.** The value $-3$ solves the partner $\sqrt{3x+10} = -(x+2)$ and entered at the squaring line.

> [!question] Exit 2 — transfer (a chunk that is itself a polynomial)  
> Solve $(x^2 - 2x)^2 - 11(x^2 - 2x) + 24 = 0$. Then say whether any candidate can be extraneous, and why.

> [!check]- Answer & Why  
> Let $u = x^2 - 2x$. Then $u^2 - 11u + 24 = 0$, so $(u - 3)(u - 8) = 0$ and $u = 3$ or $u = 8$.
>
> Translate back:
>
> - $x^2 - 2x = 3 \Rightarrow x^2 - 2x - 3 = 0 \Rightarrow (x - 3)(x + 1) = 0 \Rightarrow x = 3$ or $x = -1$.
> - $x^2 - 2x = 8 \Rightarrow x^2 - 2x - 8 = 0 \Rightarrow (x - 4)(x + 2) = 0 \Rightarrow x = 4$ or $x = -2$.
>
> **Solution set $\{-2, -1, 3, 4\}$.** Check $x = -2$: $x^2 - 2x = 8$, and $64 - 88 + 24 = 0$. ✓
>
> **No extraneous roots are possible:** substitution, factoring, and the zero product property are all "if and only if" steps. Nothing was squared, so no partner equation exists. The chunk need not be a single power of $x$; it only has to appear as both $C$ and $C^2$.

> [!question] Exit 3 — diagnose where a false root entered  
> A student writes:
>
> $$
> \sqrt{x} = x - 2 \;\Rightarrow\; x = x^2 - 4x + 4 \;\Rightarrow\; x^2 - 5x + 4 = 0 \;\Rightarrow\; x = 1 \text{ or } x = 4.
> $$
>
> "Answer: $\{1, 4\}$." Which answer is wrong, at which arrow did it enter, and which equation does it actually solve?

> [!check]- Answer & Why  
> Check: $x = 4$ gives $\sqrt{4} = 2 = 4 - 2$. ✓ $x = 1$ gives $\sqrt{1} = 1$, but $1 - 2 = -1$. ✗ So $1$ is extraneous and the correct solution set is $\{4\}$.
>
> It entered at the **first arrow** (squaring), the only one-way step; the later arrows are reversible. The value $1$ solves the partner equation $\sqrt{x} = -(x - 2) = 2 - x$, since $\sqrt{1} = 1 = 2 - 1$. The student's error was skipping the check, not the algebra.

---

### Retention Anchors

**Decision triggers**

| Trigger | Action |
| --- | --- |
| Unknown under an even root | Isolate → square → (repeat if a root remains) → solve → check in original |
| One side has two terms and you are squaring it | Use $(a \pm b)^2 = a^2 \pm 2ab + b^2$; never square term by term |
| The same chunk appears as $C^2$ and $C$ | Let $u = C$, solve for $u$, translate back |
| $u$ stands for $\sqrt{\ \cdot\ }$ or an even power | Reject negative $u$-values when translating back |
| Unknown under an odd root | Raise to that odd power; no extraneous roots arise from it |

**Invariants**

- $A = B \Rightarrow A^2 = B^2$, but $A^2 = B^2 \iff (A = B \text{ or } A = -B)$.
- The squared equation's solutions are the original's solutions **plus** the partner's solutions.
- False roots enter only at **one-way steps**: squaring (this unit) and multiplying by a possibly-zero expression (ch08.it03). Name the step whenever you reject a candidate.
- A principal square root is never negative, so in $\sqrt{E} = R$ any solution must make $R \ge 0$.

**Common error traps**

1. Treating squaring as reversible and reporting every candidate.
2. Writing $(1 + \sqrt{x})^2 = 1 + x$.
3. Checking in the squared equation instead of the original.
4. Reporting $u$-values as final answers.
5. Accepting $x^2 = \text{negative}$ or $\sqrt{x} = \text{negative}$ as solvable.

**Looking ahead:** the next unit (ch09.it04) turns from equations to nonlinear *inequalities*, where the question becomes on which stretches of the number line an expression is positive or negative.
