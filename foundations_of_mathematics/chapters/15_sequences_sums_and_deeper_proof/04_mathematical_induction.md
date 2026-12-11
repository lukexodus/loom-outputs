## Mathematical Induction

### Advance Organizer

**Where this fits.** In Sigma Notation you learned to write a long sum compactly, such as $\sum_{i=1}^{n} i$. In Your First Direct Proofs you learned to prove a statement by starting from a hypothesis and chaining reasons to a conclusion. Both skills are used here.

**The problem it solves.** Suppose you notice a pattern in sums: $1 = 1$, $1+2 = 3$, $1+2+3 = 6$. Checking a hundred cases does not prove the pattern holds for *every* whole number $n$, because there are infinitely many cases. Earlier you saw two tools for "for all" claims: a counterexample (to disprove) and arbitrary-element reasoning (to prove). **Mathematical induction** is a third tool, for claims about $n = 1, 2, 3, \dots$ It proves infinitely many statements with two finite pieces of work.

**Notation.** We write $P(n)$ as a *name* for "the claim, with $n$ plugged in." For the claim $1+2+\dots+n = \frac{n(n+1)}{2}$, the statement $P(3)$ means $1+2+3 = \frac{3\cdot 4}{2}$.

### Entry Prediction

> [!question] Entry Prediction  
> A very long row of dominoes stands in a line, numbered 1, 2, 3, and so on forever. You are told two things:  
> **(a)** Domino 1 will be knocked over.  
> **(b)** Whenever any domino falls, it knocks over the next one.
>
> Predict: (i) Which dominoes fall? (ii) What if only (a) were true? (iii) What if only (b) were true?
>
> > [!check]- Answer & Why  
> > (i) *Every* domino falls. Domino 1 falls by (a). Then (b) applied to domino 1 makes domino 2 fall, (b) applied to domino 2 makes domino 3 fall, and so on, with no gaps.  
> > (ii) With only (a), domino 1 falls and nothing is promised after it. Domino 2 might stay standing.  
> > (iii) With only (b), nothing is promised at all. (b) says "*if* one falls, the next falls," but nothing ever pushes the first domino, so the whole row can stand still.
> >
> > Induction is this picture turned into a proof technique. **Both** parts are needed, and each covers a different failure.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

Add the first few whole numbers and compare with the guess $\frac{n(n+1)}{2}$.

| $n$ | Sum $1+2+\dots+n$ | $\frac{n(n+1)}{2}$ | Match? |
| --- | --- | --- | --- |
| 1 | 1 | $\frac{1\cdot 2}{2}=1$ | yes |
| 2 | 3 | $\frac{2\cdot 3}{2}=3$ | yes |
| 3 | 6 | $\frac{3\cdot 4}{2}=6$ | yes |
| 4 | 10 | $\frac{4\cdot 5}{2}=10$ | yes |
| 5 | 15 | $\frac{5\cdot 6}{2}=15$ | yes |

Five matches are evidence, not proof. Here is why that gap matters. The expression $n^2 - n + 41$ gives a prime number for every $n$ from 1 to 40. At $n = 41$ it gives $41^2 - 41 + 41 = 41^2$, which is not prime. A pattern can hold for a long stretch and then fail.

#### Stage 2: Representational

The dominoes become statements. Each statement $P(n)$ is a domino, and "falls" means "is proven true."

```mermaid
flowchart LR
  B["BASE CASE: P(1) is true (checked directly)"] -->|"inductive step with k = 1"| P2["P(2) true"]
  P2 -->|"inductive step with k = 2"| P3["P(3) true"]
  P3 -->|"inductive step with k = 3"| P4["P(4) true"]
  P4 -->|"... and so on"| PN["P(n) true for every n"]
  S["INDUCTIVE STEP (proved once, for arbitrary k): if P(k) is true, then P(k+1) is true"] -.-> P2
  S -.-> P3
  S -.-> P4
```

The inductive step is proved **once**, for a general $k$. The diagram shows that this one proof is reused at every arrow.

#### Stage 3: Abstract rule

To prove "$P(n)$ is true for every whole number $n \ge 1$":

1. **Base case.** Show $P(1)$ is true by direct calculation.
2. **Inductive hypothesis.** Fix one arbitrary whole number $k \ge 1$ and *assume* $P(k)$ is true.
3. **Inductive step.** Using that assumption, prove $P(k+1)$ is true.

The inductive hypothesis and inductive step together prove the implication "if $P(k)$ then $P(k+1)$." Combined with the base case, this gives $P(n)$ for all $n \ge 1$.

#### Worked Example (every step justified)

**Claim.** For every whole number $n \ge 1$: $\displaystyle \sum_{i=1}^{n} i = \frac{n(n+1)}{2}$.

| Line | Work | Reason |
| --- | --- | --- |
| **Base case** | $\sum_{i=1}^{1} i = 1$ and $\frac{1\cdot 2}{2} = 1$ | Both sides equal 1, so $P(1)$ is true. |
| **Hypothesis** | Assume $\sum_{i=1}^{k} i = \frac{k(k+1)}{2}$ for one fixed $k \ge 1$ | We assume the claim only at $k$, not at every $n$. |
| **Goal** | Show $\sum_{i=1}^{k+1} i = \frac{(k+1)(k+2)}{2}$ | This is the formula with $n$ replaced by $k+1$. |
| 1 | $\sum_{i=1}^{k+1} i = \left(\sum_{i=1}^{k} i\right) + (k+1)$ | The sum to $k+1$ is the sum to $k$ plus its last term. |
| 2 | $= \frac{k(k+1)}{2} + (k+1)$ | Replace the bracket using the hypothesis. |
| 3 | $= (k+1)\left(\frac{k}{2} + 1\right)$ | Factor out the common factor $(k+1)$. |
| 4 | $= (k+1)\cdot\frac{k+2}{2}$ | Common denominator: $\frac{k}{2} + \frac{2}{2}$. |
| 5 | $= \frac{(k+1)(k+2)}{2}$ | This is exactly the goal, so $P(k+1)$ holds. |

**Why line 2 is the heart of the proof.** Line 1 rewrites a sum with $k+1$ terms so that it *contains* the smaller sum. Only then does the hypothesis have something to act on. Every induction proof needs this move: rewrite the $(k+1)$ case so it contains the $k$ case.

#### Faded Example

**Claim.** $\displaystyle \sum_{i=1}^{n} (2i - 1) = n^2$ (the sum of the first $n$ odd numbers).

*Base case:* $\sum_{i=1}^{1}(2i-1) = 1$ and $1^2 = 1$. ✓  
*Hypothesis:* Assume $\sum_{i=1}^{k}(2i-1) = k^2$.  
*Goal:* Show $\sum_{i=1}^{k+1}(2i-1) = (k+1)^2$.

> [!question] Faded Step 1  
> Write the sum to $k+1$ so that it contains the sum to $k$. What is the extra last term, written in terms of $k$?
>
> > [!check]- Answer & Why  
> > $\sum_{i=1}^{k+1}(2i-1) = \sum_{i=1}^{k}(2i-1) + \bigl(2(k+1)-1\bigr)$. The last term is the rule $2i - 1$ with $i = k+1$, which equals $2k+1$. Peeling off the last term is what makes the hypothesis usable.

> [!question] Faded Step 2  
> Use the hypothesis to replace the sum to $k$, then simplify to reach the goal.
>
> > [!check]- Answer & Why  
> > $k^2 + (2k+1)$ by the hypothesis. This equals $k^2 + 2k + 1 = (k+1)^2$, because $(k+1)^2$ is the square of a binomial. That is the goal, so $P(k+1)$ holds. Together with the base case, the formula is true for every $n \ge 1$.

### First-Principles Mechanism & Misconceptions

**Why two parts prove infinitely many cases.** The inductive step is a statement of the form "if $P(k)$, then $P(k+1)$." We proved it for an *arbitrary* $k$, so it is true for $k=1$, $k=2$, $k=3$, and so on. Start from the base case: $P(1)$ is true. The step with $k=1$ gives $P(2)$. The step with $k=2$ gives $P(3)$. Each result feeds the next, and no whole number is skipped. This is the same hypothesis-to-conclusion chain from your first direct proofs, repeated indefinitely.

**Boundary condition.** The base case is the *first* value the claim is about. If a claim is made for $n \ge 5$, the base case is $P(5)$.

> [!question] Misconception 1: Predict  
> A student says: "In the inductive hypothesis we assume the formula is true for every $n$. But that is what we are trying to prove, so induction is circular." Is the student's description of the hypothesis correct?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute.** The description is wrong. The hypothesis assumes $P(k)$ for **one fixed, arbitrary** $k$. It does not assume the claim for all $n$. If it did, there would be nothing left to prove.  
> > **Repair.** The assumption is conditional. The step proves the implication "if $P(k)$, then $P(k+1)$." We never claim $P(k)$ is true outright. The base case is what supplies one truly established statement, and the chain of implications then carries truth forward. Nothing is circular.

> [!question] Misconception 2: Predict  
> Consider the claim $P(n)$: $\sum_{i=1}^{n} i = \frac{n(n+1)}{2} + 5$. Suppose we skip the base case and prove only the step. Does the step work? Is the claim true?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **The step works.** Assume $\sum_{i=1}^{k} i = \frac{k(k+1)}{2} + 5$. Then $\sum_{i=1}^{k+1} i = \frac{k(k+1)}{2} + 5 + (k+1) = \frac{(k+1)(k+2)}{2} + 5$, which is $P(k+1)$.  
> > **The claim is false.** At $n=1$, the left side is $1$ but the right side is $\frac{1\cdot2}{2}+5 = 6$.  
> > **Refute.** "The base case is optional" is wrong. The step only says *if* one domino falls, the next does. Nothing makes the first one fall.  
> > **Repair.** The base case supplies the first true statement, and without it the chain never starts.

### Contrasting Cases

| Case | Claim | Base case | Step | Verdict |
| --- | --- | --- | --- | --- |
| **A** (valid) | $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$ | $1 = 1$ ✓ | $\frac{k(k+1)}{2} + (k+1) = \frac{(k+1)(k+2)}{2}$ ✓ | Proven for all $n \ge 1$ |
| **B** (valid) | $\sum_{i=1}^{n} 2^{i-1} = 2^n - 1$ | $1 = 2^1 - 1$ ✓ | $(2^k - 1) + 2^k = 2\cdot 2^k - 1 = 2^{k+1} - 1$ ✓ | Proven for all $n \ge 1$ |
| **Non-example 1** (base case missing) | $\sum_{i=1}^{n} i = \frac{n(n+1)}{2} + 5$ | $1 \ne 6$ ✗ | Works ✓ | **Not** proven, and false |
| **Non-example 2** (step fails) | $\sum_{i=1}^{n} i = n^2$ | $1 = 1$ ✓ | Needs $k^2 + (k+1) = (k+1)^2$, i.e. $k^2 + k + 1 = k^2 + 2k + 1$, which holds only if $k = 0$ ✗ | **Not** proven, and false |

**What to notice.**

- **Cases A and B** differ in their formulas, yet both follow the same three-part skeleton. The skeleton stays fixed and only the algebra changes.
- **Non-example 1** has a working step but a false base case. The chain never starts.
- **Non-example 2** has a true base case, since $P(1)$ really is true, but the step cannot be completed. Checking only $n = 1$ would suggest the claim is fine, yet it fails at $n = 2$, where $1 + 2 = 3 \ne 4$. A true base case alone proves nothing about the other cases.
- Valid induction requires **both** parts to succeed.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Name the three parts of an induction proof in order. For each, say what it establishes and what would go wrong if it were missing.
>
> > [!check]- Answer & Why  
> > **Base case:** shows $P(1)$ is true. Without it, nothing is ever established as true and the chain has no start (Non-example 1).  
> > **Inductive hypothesis:** assumes $P(k)$ for one arbitrary $k$ so the step has something to use. It does not assume the claim for all $n$.  
> > **Inductive step:** proves $P(k+1)$ from $P(k)$. Without it, truth at $n=1$ never passes to $n=2$, and the claim could fail later (Non-example 2).

> [!question] 2. Discrimination  
> A student proves $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$ by checking $n = 1, 2, 3, 4, 5, 6, 7$ and finding a match every time. Another student writes "assume the formula holds for all $n$, so it holds for $n+1$." Does either argument prove the claim? Say what is missing or wrong in each.
>
> > [!check]- Answer & Why  
> > Neither does. The first student checked only finitely many cases, and the $n^2 - n + 41$ example shows patterns can fail later. The second student assumed the conclusion, which *is* circular. A correct proof assumes only $P(k)$ for one arbitrary $k$, adds a base case, and proves the implication to $P(k+1)$.

> [!question] 3. Novel transfer  
> Prove by induction that for every whole number $n \ge 1$: $\displaystyle \sum_{i=1}^{n} (3i - 2) = \frac{n(3n-1)}{2}$.
>
> > [!check]- Answer & Why  
> > **Base case.** Left side: $3(1) - 2 = 1$. Right side: $\frac{1\cdot 2}{2} = 1$. ✓  
> > **Hypothesis.** Assume $\sum_{i=1}^{k}(3i-2) = \frac{k(3k-1)}{2}$.  
> > **Step.** Peel off the last term, which is $3(k+1) - 2 = 3k+1$:  
> > $\sum_{i=1}^{k+1}(3i-2) = \frac{k(3k-1)}{2} + (3k+1)$ (hypothesis)  
> > $= \frac{3k^2 - k + 6k + 2}{2}$ (common denominator, then expand)  
> > $= \frac{3k^2 + 5k + 2}{2} = \frac{(3k+2)(k+1)}{2}$ (factor using the ac method).  
> > The goal is $\frac{(k+1)(3(k+1)-1)}{2} = \frac{(k+1)(3k+2)}{2}$, which matches. ✓ The claim holds for all $n \ge 1$.

> [!question] 4. Spiral link (implication and direct proof)  
> In Non-example 1, the inductive step is a correctly proved implication "if $P(k)$ then $P(k+1)$." Yet the claim is false. Using what you know about implications, explain why a true implication does not make the conclusion true. Then say which earlier proof idea the step itself uses.
>
> > [!check]- Answer & Why  
> > An implication "if $A$ then $B$" is true whenever $A$ is false, and it also says nothing about whether $A$ is actually true. In Non-example 1, $P(1)$ is false, so the implication never delivers a true statement to pass along. A true conclusion needs a true hypothesis *and* a valid implication, which is what the base case supplies. The step itself is a direct proof: it takes an arbitrary $k$, assumes the hypothesis $P(k)$, and chains justified lines to the conclusion $P(k+1)$. Proving the *converse* ("if $P(k+1)$ then $P(k)$") would not help, because the converse is a different implication and would not carry truth upward from $P(1)$.

### Retention Anchors

**Lean primitives**

- $P(n)$ is a name for the claim with $n$ plugged in.
- **Base case:** $P(1)$ checked directly (the first value the claim covers).
- **Inductive hypothesis:** assume $P(k)$ for **one** arbitrary $k$.
- **Inductive step:** prove $P(k+1)$ from $P(k)$.
- Key move: rewrite the $(k+1)$ sum as "(sum to $k$) + last term," then use the hypothesis.

**Causal edges**

- Base case true → step passes truth from $n=1$ to $n=2$ → to $n=3$ → … → every $n$.
- No base case → no starting truth (the chain never begins).
- No valid step → truth cannot travel (a true $P(1)$ does not give $P(2)$).
- Checking many cases ≠ proving, because infinitely many cases remain.

**Refuted misconceptions**

- ✗ "The hypothesis assumes the claim for every $n$." ✓ It assumes $P(k)$ for one fixed arbitrary $k$, and the step proves an implication.
- ✗ "The base case is optional." ✓ Without it, a false claim can have a perfectly valid step (Non-example 1).
