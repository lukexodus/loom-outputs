## Chapter 15 Synthesis: Sequences, Sums, and Deeper Proof

This chapter builds one chain of ideas. A **sequence** is a list with a rule. **Sigma notation** is a short way to write the sum of such a list. A **series** formula gives that sum in one step. **Proof** (induction, contrapositive, contradiction) shows that a formula or claim is true for all cases, not just the ones you tried.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Sequence: a function of position n"] --> B["Explicit rule: jump straight to a_n"]
    A --> C["Recursive rule: build from the previous term"]
    A --> D["Constant difference: arithmetic"]
    A --> E["Constant ratio: geometric"]
    D --> F["Linear pattern: a_n = a_1 + (n-1)d"]
    E --> G["Exponential pattern: a_n = a_1 r^(n-1)"]
    A --> H["Sigma notation: write a sum compactly"]
    H --> I["Re-index and use linearity"]
    F --> J["Arithmetic series: S_n = n(a_1 + a_n)/2"]
    G --> K["Geometric series: S_n = a(1 - r^n)/(1 - r)"]
    I --> J
    I --> K
    K --> L["Infinite geometric sum: a/(1 - r) only if |r| < 1"]
    J --> M["Formula true for every n?"]
    K --> M
    M --> N["Mathematical induction: base case + inductive step"]
    M --> O["Contrapositive: prove not Q implies not P"]
    M --> P["Contradiction: assume the negation, reach an impossibility"]
    O --> P
```

**How to read the map:** the top rows are about *describing* patterns, the middle rows about *adding* them, and the bottom row about *proving* the results are always true. The last arrow shows that strategies combine: the contradiction proof for $\sqrt{2}$ reuses a lemma proved by contrapositive.

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Common failure mode |
| --- | --- | --- | --- |
| **Arithmetic vs. geometric** | Consecutive *differences* are equal (A: $a_n=a_1+(n-1)d$) | Consecutive *ratios* are equal (B: $a_n=a_1r^{n-1}$) | Choosing a formula without testing both. Some sequences are neither. |
| **Explicit vs. recursive rule** | You need a far-away term, like the 200th (A: explicit) | You want to describe how the pattern *grows* step by step (B: recursive) | Using a recursive rule to find a far-away term. It works but is slow. |
| **Sequence vs. series** | You want the list of terms $a_1,a_2,a_3,\dots$ | You want the *total* $S_n=a_1+\dots+a_n$ | Giving a single term when the question asks for a sum. |
| **Index $n$ vs. term $a_n$; $a_{n-1}$ vs. $a_n-1$** | $n$ is the *position* | $a_n$ is the *value* at that position, and $a_{n-1}$ is the *previous term* | Treating position and value as the same, or reading $a_{n-1}$ as "subtract 1 from $a_n$". |
| **Finite vs. infinite geometric sum** | Finite: $S_n=a\frac{1-r^n}{1-r}$ works for any $r\neq1$ | Infinite: $\frac{a}{1-r}$ works only when $\lvert r\rvert<1$ | Using $\frac{a}{1-r}$ with $r=2$, which gives a meaningless negative total. |
| **Sum of products vs. product of sums** | Linearity: $\sum(a_k+b_k)=\sum a_k+\sum b_k$ and $\sum ca_k=c\sum a_k$ | Products need a direct expansion. They do *not* split. | Writing $\sum a_kb_k=(\sum a_k)(\sum b_k)$. |
| **Checking cases vs. induction** | Checking: good for *spotting* a pattern or finding a counterexample | Induction: the proof that the pattern holds for *every* $n$ | Thinking "it worked for $n=1$ to $50$" is a proof. |
| **Contrapositive vs. converse** | Contrapositive: "if not $Q$ then not $P$" always has the *same truth value* as "if $P$ then $Q$" | Converse: "if $Q$ then $P$" can be true or false independently | Proving the converse and believing the original is proved. |
| **Contrapositive vs. contradiction** | Contrapositive: the goal is an "if…then…" and "not $Q$" gives you something easy to work with | Contradiction: assume "$P$ and not $Q$" and look for any impossibility, usually a built-in constraint like "lowest terms" | Contradiction with no constraint to break. Then "both even" is harmless and nothing goes wrong. |

### Interleaved Practice Set

> [!question] **Problem 1 (sequence + sigma + arithmetic series)**  
> The sequence $5, 11, 17, 23, \dots$ continues forever.  
> (a) Check whether it is arithmetic or geometric.  
> (b) Write the sum of its first 20 terms in sigma notation.  
> (c) Find that sum.

> [!check]- Answer & Why  
> (a) Differences: $11-5=6$, $17-11=6$, $23-17=6$. Ratios: $\frac{11}{5}$ and $\frac{17}{11}$ are not equal. So it is **arithmetic** with $a_1=5$, $d=6$.
>
> (b) The $k$-th term is $a_k=5+(k-1)6=6k-1$. Check: $k=1$ gives $5$ ✓. So the sum is $\displaystyle\sum_{k=1}^{20}(6k-1)$.
>
> (c) First find the last term: $a_{20}=5+19\cdot6=119$. Then  
> $S_{20}=\dfrac{20(5+119)}{2}=10\cdot124=\mathbf{1240}$.
>
> **Why:** constant difference means the pairing trick works. Each first-and-last pair adds to the same total, so the sum is the number of terms times the average of the first and last.

> [!question] **Problem 2 (geometric + re-indexing + the $|r|<1$ test)**  
> Consider $12+6+3+1.5+\cdots$ continuing forever.  
> (a) Write it as $\sum_{k=1}^{\infty}$ of something, then re-write it so the index starts at $j=0$.  
> (b) Does the infinite sum exist? If so, find it.  
> (c) Find the sum of the first 4 terms and say how far it is from the infinite sum.

> [!check]- Answer & Why  
> (a) Ratio $=\frac{6}{12}=\frac12$, so $a_k=12\left(\tfrac12\right)^{k-1}$ and the sum is $\displaystyle\sum_{k=1}^{\infty}12\left(\tfrac12\right)^{k-1}$. Let $j=k-1$. When $k=1$, $j=0$, so the sum is $\displaystyle\sum_{j=0}^{\infty}12\left(\tfrac12\right)^{j}$. The terms are the same. Only the labels changed, and **both** the bound and the summand were changed.
>
> (b) Test first: $|r|=\frac12<1$, so the infinite sum exists: $\dfrac{12}{1-\frac12}=\mathbf{24}$.
>
> (c) $S_4=12+6+3+1.5=22.5$. The gap is $24-22.5=1.5$. This matches $|L||r|^n=24\cdot\left(\tfrac12\right)^4=1.5$.
>
> **Why:** the gap shrinks by the factor $|r|$ each step, so it goes to zero exactly when $|r|<1$.

> [!question] **Problem 3 (arithmetic series + induction)**  
> The first $n$ odd numbers add up as $1+3+5+\cdots+(2n-1)$.  
> (a) Use the arithmetic-series formula to predict the sum.  
> (b) Write the base case and the inductive step to prove your prediction for every $n\ge1$.

> [!check]- Answer & Why  
> (a) $a_1=1$, $a_n=2n-1$, so $S_n=\dfrac{n(1+(2n-1))}{2}=\dfrac{n\cdot2n}{2}=\mathbf{n^2}$.
>
> (b) Let $P(n)$ be the claim "$1+3+\cdots+(2n-1)=n^2$".
>
> - **Base case:** $P(1)$: the left side is $1$ and the right side is $1^2=1$ ✓.
> - **Inductive hypothesis:** assume $P(k)$ for one arbitrary $k$: $1+3+\cdots+(2k-1)=k^2$.
> - **Inductive step:** the sum for $k+1$ is "(sum to $k$) + last term":  
>   $1+3+\cdots+(2k-1)+(2k+1)=k^2+(2k+1)=(k+1)^2$ ✓. That is exactly $P(k+1)$.
>
> **Why:** the base case gives a true starting point, and the step passes truth from each $n$ to the next. The formula in (a) was *derived* from structure. Induction is a second, independent way to confirm it.

> [!question] **Problem 4 (spot the error)**  
> Four students each made one claim. Say what is wrong in each and give the correct statement.  
> (a) "$\sum_{k=0}^{9}k^2$ has 9 terms."  
> (b) "$\sum_{k=1}^{4}(2k)(k)=(2+4+6+8)(1+2+3+4)$."  
> (c) "The formula $1+2+\cdots+n=\frac{n(n+1)}{2}$ works for $n=1,2,\dots,50$, so it is proven."  
> (d) "$1+2+4+8+\cdots=\frac{1}{1-2}=-1$."

> [!check]- Answer & Why  
> (a) From $0$ to $9$ there are $9-0+1=\mathbf{10}$ terms. A sum from $0$ to $n$ has $n+1$ terms, not $n$.
>
> (b) A sum of products does not split into a product of sums. The left side is $2+8+18+32=60$. The right side is $20\cdot10=200$. The correct move is linearity: $\sum2k^2=2\sum k^2=2(1+4+9+16)=60$.
>
> (c) Checking 50 cases leaves infinitely many unchecked. Checking can *suggest* a formula, but only a proof such as induction shows it holds for all $n$.
>
> (d) Here $r=2$, so $|r|<1$ fails and the formula $\frac{a}{1-r}$ does not apply. The terms grow without bound, so the sum does not settle on any value. Always run the $|r|<1$ test *before* using the formula.

### Novel Transfer Challenge

> [!question] **The Seating Plan**  
> A small hall has seats arranged in rows. Row 1 has 3 seats, row 2 has 7 seats, row 3 has 11 seats, and each row has 4 more seats than the row before.  
> (a) Find a rule for the number of seats in row $n$, and a formula for the total seats in the first $n$ rows.  
> (b) Prove by induction that the total for the first $n$ rows is $n(2n+1)$.  
> (c) The manager says "some row has an even number of seats." Prove by contradiction that this is impossible.

> [!check]- Answer & Why  
> (a) Differences are all $4$, so the sequence is arithmetic with $a_1=3$ and $d=4$: $a_n=3+(n-1)4=4n-1$. The total is  
> $S_n=\dfrac{n(3+(4n-1))}{2}=\dfrac{n(4n+2)}{2}=n(2n+1)$.
>
> (b) Let $P(n)$ be "$S_n=n(2n+1)$".
>
> - **Base case:** $S_1=3$ and $1\cdot(2\cdot1+1)=3$ ✓.
> - **Hypothesis:** assume $S_k=k(2k+1)$ for one arbitrary $k$.
> - **Step:** $S_{k+1}=S_k+a_{k+1}=k(2k+1)+(4(k+1)-1)=2k^2+k+4k+3=2k^2+5k+3=(k+1)(2k+3)$. Since $2(k+1)+1=2k+3$, this equals $(k+1)(2(k+1)+1)$, which is $P(k+1)$ ✓.
>
> (c) **Assume the negation:** some row $n$ (a whole number) has an even number of seats, so $4n-1=2m$ for some whole number $m$. Rearranging gives $4n-2m=1$, so $2(2n-m)=1$. The left side is even (it is 2 times a whole number) and the right side is odd. That is impossible, so the assumption is false, and **every row has an odd number of seats**.
>
> **Why this works:** (a) uses the sequence and arithmetic-series ideas, (b) uses induction to confirm the derived formula for all $n$, and (c) uses contradiction. The proof has a built-in constraint to break: $n$ and $m$ must be whole numbers, so an even number cannot equal an odd one. Each part supports the next.
