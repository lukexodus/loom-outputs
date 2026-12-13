## Lower bound for comparison sorting

### Advance Organizer

**Where you are.** Chapter 5 is Divide and Conquer. Merge sort, built earlier in this chapter, splits a list, sorts both halves, and merges them with a loop invariant. Its recurrence is $T(n) = 2T(n/2) + \Theta(n)$, which gives $\Theta(n \log n)$. A natural question follows: is there a cleverer algorithm that sorts in $\Theta(n)$ or $\Theta(n \log\log n)$ time? This unit shows that for a large and important family of algorithms, the answer is no, and the proof does not examine any single algorithm.

**Prerequisites in one line each.**

- *Merge sort (ch05.it02):* it is a sorting algorithm that gets its order information by comparing two elements at a time.
- *Geometric series and bounding sums (ch00.it11):* you can bound a sum or product from below by keeping only its large terms and discarding the rest.
- *Discrete probability (ch00.it15):* a sample space is the list of all possible outcomes. Here the outcomes will be the possible orderings of the input.

**Problem solved.** We want a floor on the worst-case number of steps for every algorithm of a certain kind, including algorithms nobody has invented yet.

**Two terms, defined now.**

- A **comparison sort** is an algorithm that learns about its input *only* by asking yes/no questions of the form "is $x_i < x_j$?" It may move elements around freely, but it may not look at their values in any other way.
- To keep the counting clean, we assume all $n$ elements are **distinct**. If the claim holds for distinct inputs, it holds for the harder problem that includes repeats.

> [!question] Entry Prediction  
> You must sort 3 distinct cards $a, b, c$ using only questions like "is $a < b$?". In the **worst case**, what is the fewest questions that always suffices: 2 or 3? Commit to an answer and give a reason based on *how many different answers the questions can produce* before you open the answer.

> [!check]- Answer & Why  
> It is **3**. Each question has 2 possible answers, so after 2 questions there are at most $2 \times 2 = 4$ different combinations of answers. But 3 cards can be arranged in $3! = 6$ different orders, and each order needs its own distinct output. Four answer combinations cannot label six orderings, so two different orderings would be treated identically, and at least one would be sorted wrongly. Three questions give $2^3 = 8 \ge 6$ combinations, which is enough room.

### Concrete-to-Abstract Model

#### Step 1: Concrete case, 3 cards

The six possible orderings of $a, b, c$ (the "sample space" of inputs) are:

| # | Ordering (smallest → largest) |
| --- | --- |
| 1 | $a < b < c$ |
| 2 | $a < c < b$ |
| 3 | $b < a < c$ |
| 4 | $b < c < a$ |
| 5 | $c < a < b$ |
| 6 | $c < b < a$ |

#### Step 2: Representation, the decision tree

A **decision tree** is a branching map of every run an algorithm could ever make. Each diamond is one comparison. Each arrow is one possible answer. Each rectangle at the bottom (a **leaf**) is the final output the algorithm announces. Here is one correct algorithm for 3 cards:

```mermaid
flowchart TD
  Q1{"a < b ?"}
  Q1 -- yes --> Q2{"b < c ?"}
  Q1 -- no --> Q5{"a < c ?"}
  Q2 -- yes --> L1["output: a b c"]
  Q2 -- no --> Q3{"a < c ?"}
  Q3 -- yes --> L2["output: a c b"]
  Q3 -- no --> L3["output: c a b"]
  Q5 -- yes --> L4["output: b a c"]
  Q5 -- no --> Q6{"b < c ?"}
  Q6 -- yes --> L5["output: b c a"]
  Q6 -- no --> L6["output: c b a"]
```

How to read it:

- **A run on one input is one path** from the top diamond down to a leaf. The number of diamonds on that path is the number of comparisons made on that input.
- **The worst case is the longest path.** That length is called the tree's **height**. Here the height is 3.
- The tree has 6 leaves, exactly $3!$.

Why can any algorithm be drawn this way? Before any question is answered, the algorithm knows nothing, so its first comparison is the same for every input. That is the top diamond. After one answer, what it does next depends only on that answer, which gives the next diamond on each branch, and so on. A loop or recursion just means the tree is unrolled.

### Concrete-to-Abstract Model (continued)

#### Step 3: The abstract argument, in three links

**Link 1: at least $n!$ leaves.** Suppose two *different* orderings $P$ and $Q$ of the input reached the *same* leaf. The algorithm sees identical answers to every question along that path, so it cannot tell $P$ from $Q$ and must announce one fixed output. But $P$ and $Q$ need different outputs, so the algorithm is wrong on at least one of them. A correct algorithm must therefore send each of the $n!$ orderings to its own leaf, so the tree has $\ge n!$ leaves. (It may have extra leaves that no input reaches, which is why the count is "at least".)

**Link 2: a short tree has few leaves.** Each diamond has 2 outgoing answers, so the number of possible paths can at most double with each additional question:

| Height $h$ | 0 | 1 | 2 | 3 | $h$ |
| --- | --- | --- | --- | --- | --- |
| Max leaves | 1 | 2 | 4 | 8 | $2^h$ |

**Link 3: combine.** We need $2^h \ge$ (number of leaves) $\ge n!$. Taking $\log_2$ of both sides, which preserves the inequality because $\log_2$ is increasing, gives

$$
h \ge \log_2(n!).
$$

Because $h$ is a whole number of questions, $h \ge \lceil \log_2(n!) \rceil$.

**Quantifier check.** We proved: for *every* comparison-sorting algorithm, *there exists* an input (the one on the longest path) needing at least $\log_2(n!)$ comparisons. The argument never used any detail of the algorithm beyond "its questions are yes/no."

### Concrete-to-Abstract Model (the size of $\log_2(n!)$)

$\log_2(n!)$ is a bound, but is it big like $n$, or like $n \log n$? We borrow the technique from bounding sums: **keep only the large terms and throw the rest away.**

$$
n! = n \cdot (n-1) \cdot (n-2) \cdots 2 \cdot 1.
$$

Consider only the **top half** of the factors, those from $\lceil n/2 \rceil$ up to $n$. There are $\lfloor n/2 \rfloor + 1 \ge n/2$ of them, and each is at least $n/2$. All the remaining factors are $\ge 1$, so discarding them can only shrink the product (for $n \ge 2$, where $n/2 \ge 1$):

$$
n! \;\ge\; \left(\frac n2\right)^{n/2}.
$$

Take $\log_2$ and use the log law $\log(x^k) = k\log x$:

$$
\log_2(n!) \;\ge\; \frac n2 \log_2\frac n2 \;=\; \frac n2\,(\log_2 n - 1).
$$

For $n \ge 4$ we have $\log_2 n \ge 2$, so $\log_2 n - 1 \ge \tfrac12 \log_2 n$. Therefore

$$
\log_2(n!) \;\ge\; \frac n4 \log_2 n \qquad (n \ge 4).
$$

This matches the Big-Omega definition with witnesses $c = \tfrac14$ and $n_0 = 4$, so $\log_2(n!) = \Omega(n \log n)$.

**Sanity check against actual values:**

| $n$ | $\log_2(n!)$ (approx.) | Proven floor $\frac n4\log_2 n$ | $n\log_2 n$ |
| --- | --- | --- | --- |
| 4 | 4.58 | 2 | 8 |
| 8 | 15.30 | 6 | 24 |
| 16 | 44.25 | 16 | 64 |

The floor is always below the true value, as it must be, and it grows at the same $n \log n$ rate.

**Conclusion.** Every comparison sort needs $\Omega(n \log n)$ comparisons in the worst case. Merge sort uses $O(n \log n)$, so merge sort is **asymptotically optimal** among comparison sorts: the upper and lower bounds match, which is a $\Theta(n \log n)$ statement about the problem itself.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: how many comparisons for 4 items?

**Question.** What is the least number of comparisons that could possibly suffice, in the worst case, to sort 4 distinct items?

1. **Count the leaves needed.** There are $4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24$ orderings, each needing its own leaf, so the tree has $\ge 24$ leaves. *(Why: Link 1. A shared leaf would force a wrong output.)*
2. **Find the smallest height with enough room.** A tree of height $h$ has at most $2^h$ leaves.
   - $h = 4$: $2^4 = 16 < 24$, so too few.
   - $h = 5$: $2^5 = 32 \ge 24$, so enough.  
     *(Why we test whole numbers: height counts questions, which cannot be fractional.)*
3. **Conclude.** Every comparison sort needs at least **5** comparisons on some 4-item input. This agrees with $\lceil \log_2 24 \rceil = \lceil 4.58 \rceil = 5$.
4. **Cross-check with the top-half bound.** For $n=4$ the top half is $4 \cdot 3 \ge 2^2 = 4$ (twice, so $12 \ge 4$), giving $\log_2 24 \ge \log_2 4 \cdot 2 / \ldots$, but we only need the proven floor $\frac n4 \log_2 n = 2$. Since $5 \ge 2$, nothing contradicts. The general bound is a valid but loose floor, while the exact counting argument is sharper for small $n$.

*Note: the lower bound says "at least 5". It does not by itself prove that 5 comparisons are enough.* That would require exhibiting an algorithm.

#### Faded example: 5 items

> [!question]  
> Complete the argument for $n = 5$.
>
> 1. Number of orderings: $5! = $ ___.
> 2. Test heights: $2^6 = $ ___ and $2^7 = $ ___. Which is the smallest height with enough leaves?
> 3. State the lower bound on worst-case comparisons for 5 items, and say which step (counting leaves, or capacity of a height-$h$ tree) is the reason the bound is not smaller.

> [!check]- Answer & Why
>
> 1. $5! = 5\cdot4\cdot3\cdot2\cdot1 = 120$.
> 2. $2^6 = 64 < 120$ (too few leaves); $2^7 = 128 \ge 120$ (enough). The smallest workable height is **7**.
> 3. Every comparison sort needs at least **7** comparisons in the worst case on 5 items. The bound cannot be 6 because of the *capacity* step: a tree of height 6 has at most 64 leaves, but 120 distinct orderings each need their own leaf. Two orderings would share a leaf and one would be sorted wrongly.

#### Misconception repair

**Misconception 1: "The $\Omega(n \log n)$ bound applies to every sorting algorithm."**

The proof used one assumption: the *only* way the algorithm learns about the input is through yes/no comparisons. That assumption is what makes each step at most a 2-way branch. An algorithm that reads values another way breaks it. For example, to sort $n$ integers known to lie in $0, 1, \dots, 9$, you can loop once through the input and add 1 to a counter at `counts[x]` for each element $x$, using $x$ itself as an array index. Then you print each value as many times as its counter says. That takes $\Theta(n)$ time and never compares two elements. Each step there branches 10 ways on the *value*, not 2 ways on a comparison, so the 2-way capacity argument does not apply. The bound is a statement about comparison sorts only.

**Misconception 2: "A lower bound proof must analyze one specific algorithm."**

An upper bound ("this algorithm takes at most $n\log n$") is about one algorithm. A lower bound is a **for-all** claim about *every* algorithm in the family, including ones not yet invented. The decision tree is the tool that makes this possible. Every comparison sort, however clever, becomes some tree, and every tree obeys the same two facts: it needs $\ge n!$ leaves and a height-$h$ tree has $\le 2^h$ leaves. You never need to know what the questions were.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** In your own words, explain why a comparison sort cannot get away with fewer than $n!$ leaves in its decision tree. Then explain why this forces the worst case to be about $n \log n$ rather than something like $n$. Your answer should mention what goes wrong when two orderings share a leaf, and which fact limits the number of leaves of a short tree.

> [!check]- Answer & Why  
> If two different orderings ended at the same leaf, the algorithm would have received the same answer to every question along its path, so it could not tell them apart and would output the same arrangement for both. Two different orderings need two different outputs, so one answer would be wrong. A correct algorithm therefore needs one leaf per ordering, at least $n!$ leaves. Each question has only 2 possible answers, so a tree of height $h$ has at most $2^h$ leaves. Together, $2^h \ge n!$, so $h \ge \log_2(n!)$. Keeping only the top half of the factors of $n!$ shows $n! \ge (n/2)^{n/2}$, so $\log_2(n!) \ge \frac n2\log_2\frac n2 = \Omega(n\log n)$. A height of order $n$ would give only about $2^n$ leaf capacity at best, but the tree needs $n!$, which grows faster than $2^n$ and demands a height closer to $n \log n$.

> [!question]  
> **Novel application.** A colleague says they have a comparison-based algorithm that sorts any 6 distinct numbers using at most 9 comparisons. Use the decision-tree argument to decide whether this is possible. Then say what the argument tells you about the smallest number that *could* work, and whether it proves that number is achievable.

> [!check]- Answer & Why  
> It is **impossible**. Six items have $6! = 720$ orderings, so the tree needs $\ge 720$ leaves. A tree built from 9 comparisons has height $\le 9$ and at most $2^9 = 512$ leaves, and $512 < 720$. Two orderings would therefore share a leaf and the algorithm would be wrong on one of them. The next candidate is $h = 10$, where $2^{10} = 1024 \ge 720$, so the counting argument leaves room for 10 comparisons but rules out anything smaller. However, this only shows that 10 is a *lower bound*. The argument counts leaves; it does not construct an algorithm that actually achieves 10. Showing that would require writing one (or finding one) and verifying its tree has height 10.

### Retention Anchors

**Core primitives**

- **Comparison sort:** learns about the input *only* through yes/no questions "is $x_i < x_j$?"
- **Decision tree:** a branching map of every possible run; a path is one run, a leaf is a final output, the height is the worst-case number of comparisons.
- **Counting facts:** at least $n!$ leaves are needed (one per ordering), and a height-$h$ tree has at most $2^h$ leaves.
- **Resulting bound:** $h \ge \log_2(n!)$ and $\log_2(n!) \ge \frac n4\log_2 n$ for $n \ge 4$, hence $\Omega(n\log n)$.

**Causal edges**

- Different orderings need different outputs → they cannot share a leaf → $\ge n!$ leaves.
- Each question has 2 answers → leaf count at most doubles per level → $\le 2^h$ leaves.
- Needing $n!$ leaves but having $\le 2^h$ → $h \ge \log_2(n!)$.
- Keeping only the top-half factors (each $\ge n/2$) → $n! \ge (n/2)^{n/2}$ → $\log_2(n!) = \Omega(n\log n)$.
- Lower bound $\Omega(n\log n)$ + merge sort's upper bound $O(n\log n)$ → comparison sorting is $\Theta(n\log n)$.

**Boundary conditions**

- The bound covers **comparison sorts only**. Algorithms that use element values directly (such as using a value as an array index) are outside it.
- It is a **worst-case, for-all-algorithms** statement. It is proved from the tree structure, not from any one algorithm's code.
- It says "at least". It does not by itself show that $\lceil\log_2(n!)\rceil$ comparisons are *achievable*.
- We assumed **distinct elements** to keep the leaf count at exactly $n!$; repeats only make the problem no easier.
