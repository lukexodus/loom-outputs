## Substitution method: proving a guessed bound

### Advance Organizer

**Goal.** Given a recurrence (a rule that defines the cost $T(n)$ using the cost of smaller inputs), you will learn to *guess* an upper bound and then *prove* it by induction. By the end you can prove $T(n) \le c\,n\log_2 n$ for $T(n) = 2T(n/2) + n$, and you can say exactly why a "proof" that the same recurrence is $O(n)$ is invalid.

**Three things you already have:**

- **Recursion trees (ch04.it04):** a tree gives nodes per level times work per node, summed over levels, and shows which level dominates.
- **Induction (ch00.it13):** prove a base case, then show that "true for the smaller case" forces "true for the next case."
- **Big-O (ch02.it02):** $f(n) = O(g(n))$ means there exist $c$ and $n_0$ with $f(n) \le c\,g(n)$ for all $n \ge n_0$.

**When this applies.** Use it when a tree gives you a *suspected* bound and you want a proof. The name comes from the move at the heart of it: you *substitute* the guessed bound in place of the recursive cost on the right-hand side and see whether the guess reproduces itself.

**Default setting used throughout.** $T(1) = 1$, and $n$ is a power of two ($n = 1, 2, 4, 8, \dots$), so $n/2$ is always a whole number. [Inference] Floors and ceilings only add clutter for these recurrences and do not change the shape of the argument.

### Entry Prediction

First, a concrete table from the recurrence $T(1)=1$, $T(n)=2T(n/2)+n$:

| $n$ | 1 | 2 | 4 | 8 | 16 |
| --- | --- | --- | --- | --- | --- |
| $T(n)$ | 1 | 4 | 12 | 32 | 80 |
| $T(n)/n$ | 1 | 2 | 3 | 4 | 5 |

The ratio $T(n)/n$ rises by 1 each time $n$ doubles, which is the growth of $\log_2 n$. A table is evidence, not proof (tests cannot prove the absence of bugs), so we need induction.

> [!question]  
> A student guesses $T(n) \le c\,n$ and starts the inductive step. They assume the claim for the half-size input, $T(n/2) \le c\,(n/2)$, and substitute into $T(n) = 2T(n/2) + n$. **Predict:** what upper bound on $T(n)$ do they get, and can it be turned into "$\le c\,n$"?

> [!check]- Answer & Why  
> They get $T(n) \le 2\cdot c\,\tfrac{n}{2} + n = c\,n + n$. That is *bigger* than $c\,n$ by the leftover $+n$, so the step cannot close, and no choice of $c$ repairs it because $c$ cancels from both sides. The "extra" $n$ is the work done at each level of the tree, and the guess $c\,n$ has no room for it. The rest of this unit explains what this failure does and does not tell you.

### Conceptual Why + Worked Example

**Why the method works.** An inductive proof is a chain: the claim for size $n/2$ forces the claim for size $n$, and the base case starts the chain. The recurrence tells us exactly how $T(n)$ depends on $T(n/2)$. So we assume the claim for $n/2$, push it through the recurrence, and check that the result is again the claim, now at size $n$.

```mermaid
flowchart TD
  A["Draw the tree, sum the level costs"] --> B["Guess a form: T(n) at most c times g(n)"]
  B --> C["Base case: what must c satisfy?"]
  C --> D["Assume the claim at size n/2"]
  D --> E["Substitute into the recurrence and simplify"]
  E --> F{"Lands at or below c times g(n)?"}
  F -->|"yes, when c is large enough"| G["Pick ONE c meeting every requirement: done"]
  F -->|"no"| H{"Does the tree say the guess is true?"}
  H -->|"yes"| I["Strengthen the claim, then retry"]
  H -->|"no"| J["Guess too small: raise g(n), then retry"]
  I --> C
  J --> C
```

**Step 0: guess from the tree.** For $T(n) = 2T(n/2)+n$:

| Level $i$ | Nodes | Size of each | Work per node | Level total |
| --- | --- | --- | --- | --- |
| $0$ | $1$ | $n$ | $n$ | $n$ |
| $1$ | $2$ | $n/2$ | $n/2$ | $n$ |
| $i$ | $2^i$ | $n/2^i$ | $n/2^i$ | $n$ |
| $\log_2 n$ | $n$ | $1$ | base case | about $n$ |

Every level costs about $n$ and there are $\log_2 n + 1$ levels, so we guess $T(n) \le c\,n\log_2 n$.

### Worked Example: proving $T(n) \le c\,n\log_2 n$

**Claim $P(n)$:** $T(n) \le c\,n\log_2 n$ for every power of two $n \ge 2$. We have not chosen $c$ yet, so it stays a symbol and we will collect requirements on it.

**Step 1: base case at $n = 2$, not $n = 1$.**

- $T(2) = 2T(1) + 2 = 4$.
- The claim needs $4 \le c\cdot 2\cdot\log_2 2 = 2c$, so **requirement: $c \ge 2$**.
- *Why not $n=1$?* Because $\log_2 1 = 0$, the right side is $0$ while $T(1) = 1$, so no $c$ could work. This is the "claims true from some point on" idea: we use $n_0 = 2$.

**Step 2: inductive step.** Take a power of two $n \ge 4$ and assume $P(n/2)$. This is legal because $n/2 \ge 2$ lies inside the range we claim.

$$
T(n) = 2T(n/2) + n \;\le\; 2\cdot c\,\tfrac n2\log_2\tfrac n2 + n
$$

*Why the inequality survives:* we replaced $T(n/2)$ by something at least as large, and multiplying by $2 > 0$ keeps the direction.

**Step 3: simplify.** Use the log law $\log_2(n/2) = \log_2 n - 1$:

$$
2\cdot c\,\tfrac n2(\log_2 n - 1) + n = c\,n\log_2 n - c\,n + n = c\,n\log_2 n - (c-1)\,n.
$$

**Step 4: compare with the target.** We want this to be $\le c\,n\log_2 n$. That holds exactly when $(c-1)n \ge 0$, so **requirement: $c \ge 1$**.

**Step 5: choose $c$ once.** The requirements are $c \ge 2$ and $c \ge 1$. Take $c = 2$, fixed from here on. Then $T(n) \le 2\,n\log_2 n$ for all powers of two $n \ge 2$, so $T(n) = O(n\log n)$ with witnesses $c = 2$, $n_0 = 2$ (on powers of two).

*Sanity check, not proof:* $T(8) = 32 \le 2\cdot 8\cdot 3 = 48$ ✓.

### Why one fixed $c$ matters: exposing the fake $O(n)$ proof

Here is the tempting "proof" that $T(n) = 2T(n/2)+n$ is $O(n)$:

> "Assume $T(n/2) \le c\,(n/2)$. Then $T(n) \le c\,n + n = (c+1)\,n$, which is $O(n)$. ∎"

**Where it breaks.** The induction hypothesis says "$T(m) \le c\,m$ **with this same $c$**." To finish, the step must produce "$T(n) \le c\,n$" with that same $c$, but it produced $(c+1)\,n$. The "proof" quietly traded $c$ for $c+1$. Every level of the induction would raise the constant by 1, so after about $\log_2 n$ levels the constant has grown to about $\log_2 n$, which is not a constant at all. Writing "$=O(n)$" at the end hides this, because Big-O absorbs a constant only when the constant is fixed *before* you start.

**The conclusion is also false, not just badly proved.** Induction (assume the formula at $n/2$, substitute) gives the exact value $T(n) = n\log_2 n + n$: check $2\big[\tfrac n2(\log_2 n - 1) + \tfrac n2\big] + n = n\log_2 n + n$ ✓. Once $\log_2 n > c$, we have $T(n) > c\,n$ for any fixed $c$, so $T(n)$ is not $O(n)$.

> **Rule:** $c$ (and $n_0$) are chosen once, before the induction. Inside the step you may *solve for what $c$ must satisfy*, but you may never *change* $c$.

### Faded Example

Prove an upper bound for $T(1)=1$, $T(n)=2T(n/2)+n^2$ (powers of two).

**Given, tree guess.** Level $i$ has $2^i$ nodes, each of size $n/2^i$ with work $(n/2^i)^2$, so its total is $n^2/2^i$. The level totals $n^2,\ n^2/2,\ n^2/4,\dots$ shrink by ratio $\tfrac12 < 1$, so the first term controls. **Guess:** $T(n) \le c\,n^2$ for all powers of two $n \ge 1$.

> [!question]  
> Fill in the blanks.
>
> 1. **Base case $n=1$.** $T(1) = 1 \le c\cdot 1^2$ requires $c \ge$ ____.
> 2. **Substitute.** Assuming $P(n/2)$: $T(n) \le 2\cdot c\left(\tfrac n2\right)^2 + n^2 =$ ____.
> 3. **Simplify** to the form $(\ \_\_\_\ )\,n^2$.
> 4. **Requirement.** $(\ \_\_\_\ )\,n^2 \le c\,n^2$ holds exactly when $c \ge$ ____.
> 5. **Choose one $c$** that meets both requirements, and check $T(2)$ against the final bound.

> [!check]- Answer & Why
>
> 1. $c \ge 1$.
> 2. $2c\cdot\tfrac{n^2}{4} + n^2 = \tfrac c2\,n^2 + n^2$.
> 3. $\left(\tfrac c2 + 1\right)n^2$.
> 4. $\tfrac c2 + 1 \le c \iff c \ge 2$.
> 5. $c = 2$ satisfies $c\ge1$ and $c \ge 2$. Check: $T(2) = 2\cdot1 + 4 = 6 \le 2\cdot 2^2 = 8$ ✓.
>
> **Why it works:** the leftover $\tfrac c2 n^2$ is only *half* of the target $c\,n^2$, so the half that is missing must be paid by the $+n^2$ term, which forces $c/2 \ge 1$. Notice $c$ appeared only as an unknown to solve for, never as something we changed mid-proof.

### Boundary Conditions & Failure Modes

**1. A failed attempt does not prove the guess false.** Take $T(1)=1$, $T(n) = 2T(n/2) + 1$.

*Tree:* level $i$ has $2^i$ nodes each costing $1$, so the totals are $1, 2, 4, \dots, n$. The ratio is above 1, so the last term controls and the total is about $2n$. **Guess:** $T(n) \le c\,n$.

*Plain attempt:* $T(n) \le 2\cdot c\tfrac n2 + 1 = c\,n + 1$, which is not $\le c\,n$. This looks exactly like the failure in the Entry Prediction, **but the guess is true** (in fact $T(n) = 2n-1$).

**Strengthen the hypothesis.** Claim the *stronger* statement $T(n) \le c\,n - d$ for some $d > 0$:

$$
T(n) \le 2\left(c\tfrac n2 - d\right) + 1 = c\,n - 2d + 1 \;\le\; c\,n - d \iff d \ge 1.
$$

Base case: $T(1) = 1 \le c - d$ requires $c \ge 1 + d$. Choose $d = 1$, $c = 2$ once, giving $T(n) \le 2n - 1$ ✓.

*Why this works:* the hypothesis is used **twice** (two recursive calls), so the subtracted amount doubles to $2d$ while the claim only needs $d$. The surplus $d$ absorbs the stray $+1$. A stronger claim gives a stronger hypothesis, which is more fuel for the step.

**2. When strengthening cannot help.** Try the same trick on $T(n)=2T(n/2)+n$ with the guess $c\,n - d$: the step gives $c\,n - 2d + n$, which needs $n \le d$. No *fixed* $d$ absorbs a leftover that grows with $n$. This agrees with the tree: the guess $O(n)$ was too small.

**3. How to tell the cases apart.** The failed attempt alone cannot decide; the tree does. If the tree says the guess is true and only a lower-order leftover blocks the step, strengthen. If the tree says the level costs add up to something larger, raise the guess.

**4. Other traps.**

- Using the hypothesis outside its range (a step at $n=2$ would call the claim at $n/2=1$, which we never claimed).
- Ending at "$=O(\dots)$" without landing on the *exact* form $c\,g(n)$ you assumed.
- Letting a table of values stand in for the induction.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Part A (unassisted).** Let $T(1) = 1$, $T(n) = 4T(n/2) + n$ for powers of two $n \ge 2$. Use the tree to guess an upper bound, then prove it by induction with one fixed set of constants. Start with the plain guess; if it fails, say what that failure does and does not tell you, and repair it.

> [!check]- Answer & Why  
> **Tree.** Level $i$ has $4^i$ nodes, each of size $n/2^i$ with work $n/2^i$, so the level total is $4^i\cdot n/2^i = n\,2^i$. The totals double each level, so the last level controls. At level $\log_2 n$ the total is $n\cdot 2^{\log_2 n} = n^2$. **Guess:** $T(n) \le c\,n^2$.
>
> **Plain attempt fails:** $T(n) \le 4c\left(\tfrac n2\right)^2 + n = c\,n^2 + n$, which exceeds $c\,n^2$. The tree says $n^2$ is right, so the failure means "this hypothesis is too weak," not "the bound is false."
>
> **Strengthen:** claim $T(n) \le c\,n^2 - d\,n$. Then  
> $T(n) \le 4\left(c\tfrac{n^2}{4} - d\tfrac n2\right) + n = c\,n^2 - 2d\,n + n \le c\,n^2 - d\,n \iff d \ge 1.$  
> Base case $n=1$: $1 \le c - d$, so $c \ge 1 + d$. Choose $d = 1$, $c = 2$ once: $T(n) \le 2n^2 - n$, so $T(n) = O(n^2)$.
>
> **Why subtract $d\,n$ and not a constant $d$:** with a constant, the step needs $n \le 3d$, which fails for large $n$. The subtracted term must be the same order as the stray term $n$. Check: $T(2) = 4 + 2 = 6 = 2\cdot4 - 2$ ✓.

> [!question]  
> **Part B (transfer, audit a proof).** A student writes: "Claim: $T(n) \le c\,n\log_2 n$ for all powers of two $n \ge 1$, where $T(1)=1$, $T(n) = 2T(n/2)+n$. *Base case $n=1$:* true for large enough $c$. *Step:* [correct, as in the worked example]." Find the flaw, and give the minimal repair, including what the step is allowed to assume.

> [!check]- Answer & Why  
> **Flaw:** at $n=1$ the right side is $c\cdot1\cdot\log_2 1 = 0$, but $T(1) = 1$. Since $c\cdot 0 = 0$ for every $c$, **no** constant makes the base case true. "Large enough $c$" is vacuous here.
>
> **Repair:** restrict the claim to $n \ge 2$ (so $n_0=2$) and verify $T(2) = 4 \le 2c$ directly, giving $c \ge 2$. The inductive step then runs only for $n \ge 4$, so the hypothesis is only ever invoked at $n/2 \ge 2$, inside the claimed range. A step at $n = 2$ would invoke the claim at size $1$, which is not part of the claim. Combined with the step's requirement $c\ge1$, the single choice $c=2$ completes the proof.

### Retention Anchors

**Decision triggers**

- You have a recurrence and a tree-based suspicion → guess $c\,g(n)$, then run the substitution check.
- The step leaves a small leftover ("$c\,n + 1$", "$c\,n^2 + n$") and the tree says the guess is right → **strengthen** by subtracting a lower-order term of the same order as the leftover.
- The step leaves a leftover that *grows* faster than any fixed correction can absorb → the guess is too small; return to the tree.

**Invariants of every valid proof**

- $c$ (and any $d$, $n_0$) is chosen **once**, from requirements collected at the base case and the step.
- The step must end at *exactly* the assumed form, at the larger size, with the same constants.
- The hypothesis is only used at sizes inside the claimed range.

**Error traps**

| Trap | Symptom | Fix |
| --- | --- | --- |
| Constant drift | "$(c+1)n$, which is $O(n)$" | Same $c$ must reappear |
| Failure read as falsity | "Step failed, so bound is wrong" | Check the tree; maybe strengthen |
| Base case at $n=1$ with $\log_2 n$ | RHS is $0$ | Use $n_0 = 2$ |
| Table as proof | "It fits up to $n=16$" | Induct |

**Spiral links.** This is induction (ch00.it13) with a *parameterized* claim, and its conclusion is a Big-O statement with explicit witnesses $c$ and $n_0$ (ch02.it02). **Next unit (ch04.it06):** turning the tree-summing you did in Step 0 into a general pattern.
