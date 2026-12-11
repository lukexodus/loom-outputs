## Your First Direct Proofs

### Advance Organizer

**Where you are.** Chapter 2 is about what makes a step in mathematics *true*. So far you can state claims precisely, use "for all" and "there exists," and refute a claim with a single counterexample. This unit gives you the matching tool for the other direction: showing a claim is true for *every* case.

**What you already have.**

- **Implication (ch02.it02):** "If P, then Q" says that whenever P is true, Q is true. To show it, you assume P and reach Q.
- **The Justification Ledger (ch01.it05):** every line of work gets a reason written beside it.

**The problem this unit solves.** Try $3+5=8$, $7+9=16$, $11+(-3)=8$. Every sum is even. But there are infinitely many pairs of odd integers, and you cannot test them all. A **proof** is a chain of justified lines, starting from what you are given and ending at what you want, that covers all the cases at once.

**New ideas (three):**

1. Precise **definitions** of *even* and *odd*.
2. **Arbitrary-element reasoning:** working with a stand-in that could be any odd integer.
3. The **hypothesis-to-conclusion chain:** the shape of a direct proof.

Throughout, an **integer** means a whole number, its opposite, or zero: $\dots,-2,-1,0,1,2,\dots$ We also accept one plain fact: adding, subtracting, or multiplying integers always gives an integer.

> [!question] Entry Prediction  
> Take two odd integers, such as $3$ and $5$, or $7$ and $11$. Their sum keeps coming out even. **Before reading on, predict *why* it must always be even.** What feature of "odd" would force the sum to be even, no matter which odd integers you pick?

> [!check]- Answer & Why  
> An odd integer is "some pairs plus one leftover." Add two odd integers and you have all the pairs from both, plus **two** leftovers. Two leftovers form one more pair, so nothing is left over and the total is even. The next section turns this picture into exact definitions, which lets us write it as a proof.

### Concrete-to-Abstract Model

**Concrete case.** Group dots into pairs and see what is left over.

| Number | Dots grouped in pairs | Pairs | Leftover |
| --- | --- | --- | --- |
| $7$ | ●● ●● ●● **●** | 3 | 1 |
| $11$ | ●● ●● ●● ●● ●● **●** | 5 | 1 |
| $7+11=18$ | all 8 pairs, plus the two leftovers as a new pair | $3+5+1=9$ | 0 |

**Making it exact.** "Pairs" means copies of $2$, so we turn the picture into definitions with a letter for "how many pairs":

- An integer $n$ is **even** if there exists an integer $k$ with $n = 2k$. (Two is a *factor* of $n$.)
- An integer $n$ is **odd** if there exists an integer $k$ with $n = 2k+1$.

These work for negative integers too. For example, $-3 = 2(-2)+1$, so $-3$ is odd.

**Arbitrary-element reasoning.** We want a statement about *all* odd integers $a$ and $b$. So we do not pick $a=7$. We write "let $a$ and $b$ be odd integers" and use *only* what the definition tells us. Nothing special about $7$ can sneak in, so whatever we conclude holds for every odd integer.

**The invariant (the shape every direct proof has):**

```mermaid
flowchart TD
H["Hypothesis: a and b are odd"] --> D["Unpack the definition: a = 2k+1 and b = 2m+1"]
D --> A["Rearrange with justified algebra: a+b = 2(k+m+1)"]
A --> R["Repack the definition: a+b is 2 times an integer"]
R --> C["Conclusion: a+b is even"]
```

The chain starts at the hypothesis and ends at the conclusion. Each arrow is a reason you can write beside the line. The conclusion is **never** an input to the chain.

### Worked -> Faded Practice + Misconception Repair

**Worked example.** *Claim:* if $a$ and $b$ are odd integers, then $a+b$ is even.

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Let $a$ and $b$ be odd integers. | Hypothesis: they are arbitrary odd integers. |
| 2 | $a = 2k+1$ for some integer $k$. | Definition of odd, applied to $a$. |
| 3 | $b = 2m+1$ for some integer $m$. | Definition of odd, applied to $b$. |
| 4 | $a+b = (2k+1)+(2m+1)$ | Substitute lines 2 and 3 (equality is chainable). |
| 5 | $a+b = 2k+2m+2$ | Commutative and associative properties; combine the like terms $1+1$. |
| 6 | $a+b = 2(k+m+1)$ | Factor out the common factor $2$ (distribution read backwards). |
| 7 | $k+m+1$ is an integer. | Adding integers gives an integer. |
| 8 | $a+b$ is even. | Line 6 writes $a+b$ as $2\cdot(\text{an integer})$, which is the definition of even. |

**Why two letters?** Line 3 uses $m$, not $k$. Reusing $k$ would force $a=b$, and we would have proved the claim only for pairs like $3+3$. Two different letters let $a$ and $b$ be any two odd integers.

**Sanity link to the dots:** with $a=7$ and $b=11$, we get $k=3$, $m=5$, and $2(3+5+1)=18$. The "extra $+1$" in line 6 is the pair made by the two leftovers.

**Faded practice.** The same chain proves a different claim: *if $a$ is even and $b$ is odd, then $a+b$ is odd.* Lines 1 to 4 are done for you. Write lines 5 to 7.

> [!question]
>
| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Let $a$ be even and $b$ be odd. | Hypothesis. |
| 2 | $a = 2k$ for some integer $k$. | Definition of even. |
| 3 | $b = 2m+1$ for some integer $m$. | Definition of odd. |
| 4 | $a+b = 2k+(2m+1)$ | Substitution. |
| 5 | ? | ? |
| 6 | ? | ? |
| 7 | ? | ? |

> [!check]- Answer & Why
>
| Line | Statement | Reason |
| --- | --- | --- |
| 5 | $a+b = 2k+2m+1 = 2(k+m)+1$ | Associative property, then factor out $2$ from the two terms that have it. The $+1$ stays outside the grouping. |
| 6 | $k+m$ is an integer. | Adding integers gives an integer. |
| 7 | $a+b$ is odd. | Line 5 writes $a+b$ as $2\cdot(\text{an integer})+1$, which is the definition of odd. |
>
> The final line must match a definition *exactly*. Odd means "$2\cdot(\text{integer})+1$," so the goal in line 5 is to reach that exact shape.

**Misconception repair 1: "Checking examples counts as a proof."**  
Examples support a claim, but they cannot establish a "for all" statement. You met this in ch02.it01: a "for all" claim can be *refuted* by one counterexample, but never *confirmed* by a finite list. A proof works with an arbitrary $a$ and $b$, so it covers every case at once.

**Misconception repair 2: "A proof may start by assuming its conclusion."**  
Here is a tempting but invalid attempt:

> "Suppose $a+b = 2n$ for some integer $n$. Then $a+b$ is even. ∎"

This assumes line 8 of the worked example on line 1, so nothing was shown. It would "prove" false claims too, such as "the sum of two odd integers is odd," by starting with "suppose $a+b=2n+1$." In a direct proof the conclusion appears only at the **end**, and only because the lines before it force it.

### Exit Check (Production & Transfer)

> [!question]  
> **Part A (causal).** In the worked example, a student writes $a = 2k+1$ and $b = 2k+1$, using the same letter $k$. Explain what goes wrong with the proof, even though every algebra line would still be correct.

> [!check]- Answer & Why  
> Using the same $k$ for both means $a = b$. The proof would then cover only sums like $3+3$ or $7+7$, not a general pair like $7+11$. Arbitrary-element reasoning only works if the stand-ins are free to be *any* odd integers, so each unpacked definition needs its own fresh letter.

> [!question]  
> **Part B (transfer).** On a blank page, prove: *if $a$ and $b$ are odd integers, then $a-b$ is even.* Write each line with its reason. (Hint: subtraction is adding the opposite.)

> [!check]- Answer & Why
>
| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Let $a$, $b$ be odd integers. | Hypothesis. |
| 2 | $a = 2k+1$ and $b = 2m+1$ for integers $k$, $m$. | Definition of odd, with a fresh letter for each. |
| 3 | $a-b = (2k+1)-(2m+1)$ | Substitution. |
| 4 | $a-b = 2k+1-2m-1$ | Subtraction is adding the opposite; the opposite of $2m+1$ is $-2m-1$. |
| 5 | $a-b = 2k-2m$ | Combine like terms: $1-1=0$. |
| 6 | $a-b = 2(k-m)$ | Factor out the common factor $2$. |
| 7 | $k-m$ is an integer. | Subtracting integers gives an integer. |
| 8 | $a-b$ is even. | Line 6 has the form $2\cdot(\text{an integer})$: the definition of even. |
>
> Both leftovers still cancel, this time by subtraction instead of pairing up. Your wording may differ, but every line needs a reason and the conclusion must come only at the end.

### Retention Anchors

**Core primitives**

- **Even:** $n=2k$ for some integer $k$. **Odd:** $n=2k+1$ for some integer $k$.
- **Arbitrary element:** a letter standing for *any* object that meets the hypothesis, with no extra properties assumed.
- **Hypothesis-to-conclusion chain:** the hypothesis, then the unpacked definitions, then justified algebra, then the repacked definition, then the conclusion.

**Causal edges**

- Each odd integer leaves one leftover, and two leftovers make a pair. That is *why* the sum is even.
- Fresh letters for each unpacked definition keep the proof general.
- Factoring out the common $2$ is what turns the sum into the exact form that the definition of even asks for.
- A reason beside every line is what makes the chain checkable.

**Boundary conditions**

- Examples can refute a "for all" claim but cannot prove one.
- The conclusion may never appear as an assumption; it is the last line, not the first.
- The definitions apply to *integers*, including negative integers and zero, not to every number.
- The accepted fact "integers combine to integers" is what justifies the "is an integer" lines. Without it, line 7 would have no reason.
