## Contrapositive and Contradiction

### Advance Organizer

**Where you are.** Chapter 15 has given you sums, sequences, and induction. Induction is the right tool when a claim walks forward one integer at a time. Some true statements give you nothing useful to start from, though, and a direct proof stalls on its first line. This unit adds two indirect strategies for those cases.

**Quick refreshers.**

- *Direct proof (ch02.it04):* you assume the hypothesis about an arbitrary element, then chain justified lines until the conclusion appears.
- *Rational numbers (ch06.it03):* a number is **rational** if it equals $\frac{a}{b}$ for integers $a, b$ with $b \neq 0$. It is **irrational** if no such pair of integers exists.

**Spiral links you will use.**

- From ch02.it02, an implication "if $P$ then $Q$" has the same truth value as its **contrapositive**, "if not $Q$ then not $P$". It does *not* always share a truth value with its **converse**, "if $Q$ then $P$".
- From ch00.it04, every fraction can be reduced by its greatest common factor, so it can be written in **lowest terms**, where the numerator and denominator share no factor greater than 1.
- From the definitions of even and odd, every integer is exactly one of the two: even ($n = 2k$) or odd ($n = 2k+1$) for some integer $k$.

**One inline term.** The **negation** of a statement is its "not" version. For an integer $n$, the negation of "$n$ is even" is "$n$ is odd". The negation of "$\sqrt{2}$ is irrational" is "$\sqrt{2}$ is rational".

**The problem this unit solves.** You will be able to *choose* among direct, contrapositive, and contradiction strategies, and to rebuild, line by line, the classic proof that $\sqrt{2}$ is irrational.

> [!question] Entry Prediction  
> You want to prove: **"For every integer $n$, if $n^2$ is even, then $n$ is even."**  
> (a) A direct proof starts from $n^2 = 2k$. Predict where that start gets stuck.  
> (b) Someone instead proves "if $n$ is odd, then $n^2$ is odd." Does that prove the original claim, or a different one? Commit before opening.

> [!check]- Answer & Why  
> (a) From $n^2 = 2k$ the natural next move is $n = \sqrt{2k}$. That tells you nothing about whether $n$ is even, because a square root does not produce a form like $2(\text{integer})$. The hypothesis is about $n^2$ and the conclusion is about $n$, and going from a square back down to its root is the hard direction.  
> (b) It proves **the same claim**. "If $n$ is odd, then $n^2$ is odd" is the contrapositive: "not even" is "odd" on both sides, and the two parts swap places. Contrapositives always share a truth value with the original (ch02.it02). The start is also much better, because $n = 2k+1$ gives you a formula you can square. That is the core move of this unit: when the conclusion is easier to *start from* than the hypothesis, flip to the contrapositive.

### Concrete-to-Abstract Model

**Concrete: look at the data first.**

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $n^2$ | 1 | 4 | 9 | 16 | 25 | 36 | 49 |
| parity of $n$ | odd | even | odd | even | odd | even | odd |
| parity of $n^2$ | odd | even | odd | even | odd | even | odd |

The pattern holds in every column: $n^2$ has the same parity as $n$. A table, however long, only *checks cases*, though. It never covers every integer. A proof has to.

**Representational: three routes to the same claim "if $P$ then $Q$".**

```mermaid
flowchart TD
    C["Claim: if P then Q"] --> D["Direct: assume P, chain lines, reach Q"]
    C --> K["Contrapositive: assume not Q, chain lines, reach not P"]
    C --> X["Contradiction: assume P AND not Q, chain lines, reach an impossibility"]
    K --> KE["Valid because 'if not Q then not P' has the same truth value as 'if P then Q'"]
    X --> XE["Valid because true starting facts can never produce an impossibility, so 'not Q' must be false"]
    D --> CH{"Which start gives a usable formula?"}
    K --> CH
    X --> CH
```

**Abstract: the two invariants.**

1. **Contrapositive invariant.** "If $P$ then $Q$" and "if not $Q$ then not $P$" are true together or false together. Proving one proves the other.
2. **Contradiction invariant.** Correct reasoning from true statements can only produce true statements. So if you add an assumption and correct reasoning produces something impossible, such as "this number is both even and odd" or "$1 = 0$", the assumption you added must be false.

**How to tell them apart.** A contrapositive proof has a *target*: you must arrive at the specific statement "not $P$". A contradiction proof has *no fixed target*. Any impossibility will do, and you often don't know which one you'll hit until you get there. That flexibility is why contradiction suits claims like "$\sqrt{2}$ is irrational", which aren't if-then shaped and give you no formula to start from. The negation "$\sqrt{2} = \frac{a}{b}$" hands you exactly that formula.

**Strategy chooser.**

| Signal in the claim | Try first |
| --- | --- |
| Hypothesis gives a formula you can work with | Direct |
| Conclusion's negation gives a better formula than the hypothesis | Contrapositive |
| Claim says something *does not exist* or *cannot be*, such as "irrational", "no largest", or "no solution" | Contradiction |

### Worked -> Faded Practice + Misconception Repair

**Worked Example 1 (contrapositive).** Claim: for every integer $n$, if $n^2$ is even, then $n$ is even.

| Line | Statement | Reason |
| --- | --- | --- |
| 0 | Prove instead: if $n$ is odd, then $n^2$ is odd. | Contrapositive has the same truth value as the claim. |
| 1 | Let $n$ be an arbitrary odd integer. | Arbitrary-element reasoning: nothing special is assumed. |
| 2 | $n = 2k + 1$ for some integer $k$. | Definition of odd. |
| 3 | $n^2 = (2k+1)^2 = 4k^2 + 4k + 1$ | Square of a binomial. |
| 4 | $n^2 = 2(2k^2 + 2k) + 1$ | Factoring out a common factor of 2 from the first two terms. |
| 5 | $2k^2 + 2k$ is an integer. | Products and sums of integers are integers. |
| 6 | $n^2$ is odd. | Line 4 has the form $2(\text{integer}) + 1$, which is the definition of odd. |
| 7 | So, if $n^2$ is even, $n$ is even. | Contrapositive of lines 1–6. |

*Why it worked:* the flip changed the starting point from $n^2 = 2k$, which can't be usefully un-squared, to $n = 2k+1$, which can be squared directly.

**Worked Example 2 (contradiction): $\sqrt{2}$ is irrational.**

| Line | Statement | Reason |
| --- | --- | --- |
| 0 | Suppose, for contradiction, $\sqrt{2}$ is rational. | Assume the **negation** of the claim. |
| 1 | $\sqrt{2} = \frac{a}{b}$ with positive integers $a, b$ in lowest terms, sharing no factor greater than 1. | Definition of rational. Every fraction reduces by its GCF (ch00.it04), and $\sqrt{2} > 0$. |
| 2 | $2 = \frac{a^2}{b^2}$ | Square both sides (both sides are positive). |
| 3 | $a^2 = 2b^2$ | Multiply both sides by $b^2 \neq 0$. |
| 4 | $a^2$ is even. | Line 3 has the form $2(\text{integer})$. |
| 5 | $a$ is even. | Worked Example 1, so the contrapositive result is reused here. |
| 6 | $a = 2k$ for some integer $k$. | Definition of even. |
| 7 | $(2k)^2 = 2b^2$, so $4k^2 = 2b^2$, so $b^2 = 2k^2$. | Substitute line 6 into line 3, then divide both sides by 2. |
| 8 | $b^2$ is even, so $b$ is even. | Same reasoning as lines 4–5. |
| 9 | 2 is a common factor of $a$ and $b$. | Lines 5 and 8. |
| 10 | **Impossible:** line 1 says they share no factor greater than 1. | Lines 1 and 9 contradict each other. |
| 11 | So $\sqrt{2}$ is irrational. | The only added assumption (line 0) must be false. |

*Why squaring is safe here:* squaring can create extraneous solutions when you solve equations. Here, though, you are only drawing consequences of an assumed equality, and if $\sqrt{2} = \frac{a}{b}$ is true, then $2 = \frac{a^2}{b^2}$ is certainly true. A one-way move is all a proof needs.

> [!question] Faded Practice A (contrapositive): fill in lines 3–4  
> Claim: for every integer $n$, if $n^2$ is odd, then $n$ is odd.  
> 0. Prove instead: if $n$ is even, then $n^2$ is even.
>
> 1. Let $n$ be an arbitrary even integer.
> 2. $n = 2k$ for some integer $k$.
> 3. ___________ (reason: ___________)
> 4. ___________ (reason: ___________)

> [!check]- Answer & Why  
> 3. $n^2 = (2k)^2 = 4k^2 = 2(2k^2)$. The reason is substitution, then the power of a product, then factoring out 2.  
> 4. $n^2$ is even, because $2k^2$ is an integer and $n^2 = 2(\text{integer})$ fits the definition of even.  
> *Why the flip:* the negation of "odd" is "even" on both sides, and $n = 2k$ is a clean formula to square, while $n^2 = 2k+1$ is not one you can un-square.

> [!question] Faded Practice B (contradiction): fill in the impossibility  
> Claim: there are no integers $m, n$ with $4m + 6n = 1$.  
> 0. Suppose, for contradiction, integers $m, n$ satisfy $4m + 6n = 1$.
>
> 1. $4m + 6n = 2(2m + 3n)$, by factoring out a common factor.
> 2. ---
> 3. ___________ so the assumption is false.

> [!check]- Answer & Why  
> 2. The left side is even, since $2m + 3n$ is an integer, while the right side, 1, is odd.  
> 3. One number cannot be both even and odd, and that impossibility shows no such $m, n$ exist.  
> *Why contradiction fits:* the claim says something *does not exist*. Assuming it does exist gives you an equation to work with, and with nothing assumed you would have no line 1.

**Misconception Repair.**

| Misconception | Why it seems right | Why it is wrong | Repair |
| --- | --- | --- | --- |
| "Contradiction means assuming the converse." | Both involve rearranging $P$ and $Q$. | The converse of "if $P$ then $Q$" is "if $Q$ then $P$", a *different claim* that can be false while the original is true. Example: "if $n = 2$ then $n^2 = 4$" is true, but its converse fails at $n = -2$. Assuming it proves nothing about the original. | You assume the **negation** of what you're proving: "not (claim)". For an implication, that means "$P$ is true **and** $Q$ is false". |
| "$\sqrt{2}$ is irrational because its decimal $1.41421356\ldots$ looks long." | Irrational numbers do have decimals that never end or repeat. | Long-looking proves nothing. $\frac{1}{7} = 0.142857142857\ldots$ looks long and is rational, since it repeats. And $\frac{123456789}{100000000} = 1.23456789$ shows 9 digits and is rational. A calculator shows finitely many digits, so it can never reveal what happens forever. | Irrationality is a claim about *every* possible fraction $\frac{a}{b}$. Only a proof, such as the contradiction in Worked Example 2, covers all of them at once. |

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain (a) why reaching "$a$ and $b$ are both even" ends the $\sqrt{2}$ proof, and (b) why that ending would *not* work if line 1 had skipped "in lowest terms".

> [!check]- Answer & Why  
> (a) Line 1 assumed $a$ and $b$ share no factor greater than 1. Both being even means 2 is a shared factor. Every step after line 0 was a valid consequence, so the clash must trace back to the one unproven assumption, "$\sqrt{2}$ is rational". That assumption is false.  
> (b) Without lowest terms, "both even" contradicts nothing, because $\frac{a}{b}$ could simply be an unreduced fraction like $\frac{4}{6}$. The lowest-terms condition is what turns an ordinary fact into an impossibility. It is legitimate, not a trick, because every fraction *can* be reduced by its GCF.

> [!question] Exit Check 2: Novel application  
> (a) Prove that $\sqrt{3}$ is irrational. You will first need the lemma: "for every integer $n$, if $n^2$ is a multiple of 3, then $n$ is a multiple of 3." Choose a strategy for the lemma and say why.  
> (b) Boundary test: run the same template on $\sqrt{4}$. Exactly which line fails, and why is that failure good news?

> [!check]- Answer & Why  
> **(a) Lemma, by contrapositive.** "Not a multiple of 3" gives a usable formula. Using case analysis on remainders, if $n$ is not a multiple of 3, then $n = 3k+1$ or $n = 3k+2$.
>
> - Case $n = 3k+1$: $n^2 = 9k^2 + 6k + 1 = 3(3k^2+2k) + 1$, which is not a multiple of 3.
> - Case $n = 3k+2$: $n^2 = 9k^2 + 12k + 4 = 3(3k^2+4k+1) + 1$, which is not a multiple of 3.
>
> So if $n^2$ is a multiple of 3, $n$ is too.  
> **Main proof, by contradiction.** Suppose $\sqrt{3} = \frac{a}{b}$ in lowest terms. Then $a^2 = 3b^2$, so $a^2$ is a multiple of 3, so $a$ is (by the lemma). Write $a = 3k$. Then $9k^2 = 3b^2$, so $b^2 = 3k^2$, so $b$ is a multiple of 3. Now 3 is a common factor, which is impossible in lowest terms. So $\sqrt{3}$ is irrational.  
> *Why this strategy:* the lemma's hypothesis ($n^2 = 3m$) can't be un-squared, but its negated conclusion gives two explicit forms to square. That is the same reason as in Worked Example 1.
>
> **(b)** With $\sqrt{4} = \frac{a}{b}$ you get $a^2 = 4b^2$, so $a$ is even, $a = 2k$, and $4k^2 = 4b^2$ gives $k^2 = b^2$. **The step "so $b$ is even" fails**, because nothing forces $b^2$ to be even. No contradiction appears, which is correct, since $\sqrt{4} = \frac{2}{1}$ is rational. A proof template that "worked" on $\sqrt{4}$ would be broken. Seeing exactly where it fails shows that the $\sqrt{2}$ proof depends on 2 appearing to an odd power in $a^2 = 2b^2$, not on any general feeling that roots are messy.

### Retention Anchors

**Core primitives**

- **Proof by contrapositive:** to prove "if $P$ then $Q$", prove "if not $Q$ then not $P$". The target is "not $P$".
- **Proof by contradiction:** assume the negation of the claim (for an implication, "$P$ and not $Q$"), then derive any impossibility.
- **Negation**, not converse, is what you assume.

**Causal edges**

- A contrapositive is valid → because it always shares the original's truth value.
- A contradiction is valid → because correct steps from true statements cannot produce an impossibility, so the one added assumption is false.
- In $\sqrt{2}$: rational → $\frac{a}{b}$ in lowest terms → $a^2 = 2b^2$ → $a$ even (lemma by contrapositive) → $b$ even → shared factor 2 → impossible.
- Strategies combine: the contradiction proof for $\sqrt{2}$ reuses a lemma proved by contrapositive.

**Boundary conditions**

- A contradiction proof needs a *built-in constraint* to break. For $\sqrt{2}$, that constraint is lowest terms. Without it, "both even" is harmless.
- The same template correctly fails for perfect squares like $\sqrt{4}$, so check the template on a case where the claim is false.
- Decimal appearance (length, calculator digits) never proves rationality or irrationality. Repeating decimals like $0.\overline{142857}$ are rational.
- Squaring inside a proof is safe as a one-way consequence. The extraneous-root warning applies when *solving*, where you need both directions.

**Next:** Chapter 16 opens the counting and probability on-ramp, where "show that no outcome can do X" arguments will often reuse the contradiction move from this unit.
