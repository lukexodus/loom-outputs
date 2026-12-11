---
deck: Learning::foundations_of_mathematics
tags: [weave, ch15]
status: draft
---

Q: [Ch15 / Sequences] Why does the arithmetic formula $a_n = a_1 + (n-1)d$ use $n-1$ rather than $n$?
A: Position $n$ is only $n-1$ steps away from position 1, and each step adds $d$.
Extra: The same count of steps explains the exponent in $a_n = a_1 r^{\,n-1}$.

---

Q: [Ch15 / Sequences] Why is an arithmetic sequence a linear function at whole numbers, while a geometric sequence is exponential?
A: A constant difference is a constant slope (linear). A constant ratio is a constant growth factor (exponential).
Extra: Only the inputs are restricted to $n=1,2,3,\dots$, so the sequence is the function sampled at whole numbers.

---

Q: [Ch15 / Sequences] What is the difference between $a_{n-1}$ and $a_n - 1$?
A: $a_{n-1}$ is the previous term in the list. $a_n - 1$ is the current term with 1 subtracted.
Extra: The subscript names a position; arithmetic outside the subscript changes the value.

---

Q: [Ch15 / Sequences] Why is the index $n$ not the same thing as the term $a_n$?
A: $n$ is the position (input) and $a_n$ is the value (output) of the sequence function at that position.
Extra: In $2, 4, 6, \dots$ the position $n=3$ gives the term $a_3=6$.

---

Q: [Ch15 / Sequences] When is a recursive rule a poor choice and an explicit rule a better one?
A: When you need a far-off term such as $a_{100}$. Recursion must build all 99 earlier terms, while an explicit rule jumps straight there.
Extra: Recursive rules are easy to state but slow to use; explicit rules are direct.

---

Q: [Ch15 / Sequences] Classify $1, 2, 4, 7, 11, \dots$ as arithmetic, geometric, or neither, and show how you decided.
A: Neither. The differences $1,2,3,4$ are not constant and the ratios $2,2,\tfrac74,\dots$ are not constant.
Extra: Test both differences and ratios before choosing a formula, because some sequences fit neither pattern.

---

Q: [Ch15 / Sequences] Find an explicit formula for $2, 6, 18, 54, \dots$.
A: $a_n = 2\cdot 3^{\,n-1}$.
Extra: The differences $4, 12, 36$ are not constant, but every ratio is 3, so the sequence is geometric with $a_1=2$.

---

Q: [Ch15 / Sigma Notation] Re-index $\sum_{k=3}^{7} a_k$ so that the index starts at 1.
A: Let $j=k-2$. Then $\sum_{k=3}^{7} a_k=\sum_{j=1}^{5} a_{j+2}$.
Extra: Both the bounds and the summand must change, so the list of terms stays the same.

---

Q: [Ch15 / Sigma Notation] Why does renaming the index ($k$ to $i$) never change the value of a sum, but shifting the index requires changing the bounds?
A: The index is only a dummy label. A shift changes how the terms are labeled, so the bounds and summand must change together to keep the same list of terms.
Extra: Re-indexing never changes the terms themselves, only their labels.

---

Q: [Ch15 / Sigma Notation] Why does $\sum_{k=1}^{n}(a_k+b_k)=\sum a_k+\sum b_k$ and $\sum c\,a_k=c\sum a_k$ hold?
A: Linearity is just the distributive property (and regrouping) applied across many terms at once.
Extra: It lets you split a complicated sum into simpler sums and pull constants out front.

---

Q: [Ch15 / Sigma Notation] Is $\sum_{k=1}^{n} a_k b_k = \left(\sum a_k\right)\left(\sum b_k\right)$? Give a counterexample if not.
A: No. With $a_1=a_2=b_1=b_2=1$ and $n=2$, the left side is 2 and the right side is $2\cdot2=4$.
Extra: The product of sums creates cross terms such as $a_1b_2$ that the sum of products leaves out.

---

Q: [Ch15 / Sigma Notation] How many terms does $\sum_{k=m}^{n} a_k$ have, and what does this imply for $\sum_{k=0}^{n}$?
A: It has $n-m+1$ terms, so a sum from $0$ to $n$ has $n+1$ terms, not $n$.
Extra: Counting both endpoints is the fencepost correction.

---

Q: [Ch15 / Sigma Notation] Evaluate $\sum_{k=5}^{20} 3$.
A: $48$.
Extra: The summand does not depend on $k$, so it is 16 copies of 3 ($20-5+1=16$), giving $16\cdot3$, not just 3.

---

Q: [Ch15 / Arithmetic Series] Why does pairing the first and last terms prove $S_n=\dfrac{n(a_1+a_n)}{2}$?
A: A constant difference makes every first-last, second-second-last, ... pair add to the same total $a_1+a_n$. With $n$ terms there are $n/2$ such pairs.
Extra: Equivalently, $S_n$ is the number of terms times the average of the first and last term.

---

Q: [Ch15 / Arithmetic Series] How many terms are in $7, 11, 15, \dots, 99$, and why is the answer not $(99-7)/4$?
A: $24$ terms. The steps number $(99-7)/4=23$, and the number of terms is one more than the number of steps.
Extra: General rule: $n=\dfrac{a_n-a_1}{d}+1$.

---

Q: [Ch15 / Arithmetic Series] Compute $7+11+15+\dots+99$.
A: $1272$.
Extra: There are 24 terms, so $S_{24}=\dfrac{24(7+99)}{2}=12\cdot106$; count the terms first, then pair.

---

Q: [Ch15 / Geometric Series] Why does subtracting $rS_n$ from $S_n$ give a closed form for a geometric series?
A: Multiplying by $r$ shifts every term one place, so the middle terms cancel. That leaves $S_n - rS_n = a - ar^n$.
Extra: Constant ratio is what makes the shifted list line up with the original.

---

Q: [Ch15 / Geometric Series] Why does $S_n=a\dfrac{1-r^n}{1-r}$ require $r\neq1$, and what is $S_n$ when $r=1$?
A: The derivation divides by $1-r$, which is zero when $r=1$. Then every term equals $a$, so $S_n=na$.
Extra: Handle $r=1$ as a separate case rather than plugging it into the formula.

---

Q: [Ch15 / Geometric Series] Why does an infinite geometric series settle to a finite sum exactly when $|r|<1$?
A: The gap to the limit $L=\dfrac{a}{1-r}$ is $|S_n-L|=|L||r|^n$, which shrinks toward 0 only if $|r|<1$.
Extra: For $|r|\ge1$ the gap does not shrink, so there is no finite limit.

---

Q: [Ch15 / Geometric Series] A student applies $\dfrac{a}{1-r}$ to $1+2+4+8+\cdots$ and gets $-1$. What went wrong?
A: Here $r=2$, so $|r|\ge1$ and the series diverges. The formula applies only when $|r|<1$, not merely $r\neq1$.
Extra: Check the convergence test first, then use the formula.

---

Q: [Ch15 / Geometric Series] Find $5+\tfrac53+\tfrac59+\cdots$.
A: $\tfrac{15}{2}$.
Extra: With $a=5$ and $r=\tfrac13$ the test $|r|<1$ passes, so the sum is $\dfrac{5}{1-1/3}=7.5$.

---

Q: [Ch15 / Geometric Series] If a series' terms shrink toward 0, is its sum guaranteed to be finite?
A: No. For geometric series the test $|r|<1$ is exact, but for other series shrinking terms alone do not guarantee a finite total.
Extra: Infinitely many positive terms can still have a finite sum, which is why you need a real test instead of intuition.

---

Q: [Ch15 / Induction] In the domino picture of induction, what does each part of the proof supply?
A: The base case knocks over the first domino. The inductive step guarantees that each falling domino knocks over the next.
Extra: Together they carry truth from $n=1$ to $2$ to $3$ and onward to every $n$.

---

Q: [Ch15 / Induction] Why is the base case not optional? Give a claim whose inductive step is valid but which is false.
A: Take $P(n): n=n+1$. Assuming $P(k)$, adding 1 to both sides gives $P(k+1)$, so the step is valid, yet $P(1)$ is false, so the claim fails.
Extra: Without a base case, truth has no starting point to propagate from.

---

Q: [Ch15 / Induction] What exactly does the inductive hypothesis assume?
A: It assumes $P(k)$ for one fixed but arbitrary $k$, and the step proves the implication $P(k)\Rightarrow P(k+1)$.
Extra: Assuming $P(n)$ for all $n$ would be assuming the conclusion.

---

Q: [Ch15 / Induction] Why isn't verifying a claim for $n=1,\dots,1000$ a proof for all $n$?
A: Infinitely many cases remain unchecked, and a pattern can fail later. Induction proves all cases at once by showing truth transfers from each case to the next.
Extra: Checking cases can refute a claim, but it can never establish a general one.

---

Q: [Ch15 / Induction] Prove $1+2+\cdots+n=\dfrac{n(n+1)}{2}$: what is the key move in the inductive step?
A: Write the sum to $k+1$ as (sum to $k$) $+\,(k+1)$, apply the hypothesis, and simplify: $\dfrac{k(k+1)}{2}+(k+1)=\dfrac{(k+1)(k+2)}{2}$.
Extra: The result is exactly $P(k+1)$, which is the target form with $n=k+1$.

---

Q: [Ch15 / Contrapositive] State the contrapositive of "if $n^2$ is even, then $n$ is even."
A: If $n$ is odd, then $n^2$ is odd.
Extra: Negate and swap the two parts; this is not the converse, and it always has the same truth value as the original.

---

Q: [Ch15 / Contrapositive] Why does proving the contrapositive of "if $P$ then $Q$" prove the original?
A: The two statements always share the same truth value, so establishing one establishes the other.
Extra: It is useful when "not $Q$" gives something easier to work with than $P$ does.

---

Q: [Ch15 / Contradiction] To prove "if $P$ then $Q$" by contradiction, what do you assume?
A: Assume $P$ and not $Q$ (the negation of the implication), then derive an impossibility.
Extra: Assuming the converse is a common mistake; the negation is what you assume.

---

Q: [Ch15 / Contradiction] Why does deriving an impossibility prove the claim true?
A: Correct steps from true statements cannot produce an impossibility, so the one added assumption (the negation) must be false.
Extra: This is why every step before the contradiction must be valid.

---

Q: [Ch15 / Contradiction] In the proof that $\sqrt2$ is irrational, why is "lowest terms" essential to the contradiction?
A: Lowest terms is the built-in constraint that gets broken: showing both $a$ and $b$ are even contradicts $\tfrac ab$ being in lowest terms.
Extra: Without that constraint, "both even" is harmless and no contradiction appears.

---

Q: [Ch15 / Contradiction] Where does the $\sqrt2$ template break when tried on $\sqrt4$, and why is that good?
A: From $a^2=4b^2$ we get $a$ even, so $a=2c$ and $c=b$, but nothing forces $b$ to be even, so no contradiction arises.
Extra: A template that fails on a case where the claim is false confirms the proof isn't proving too much.

---

Q: [Ch15 / Contradiction] How does the $\sqrt2$ irrationality proof combine two proof strategies?
A: It is a proof by contradiction that relies on a lemma proved by contrapositive: if $a^2$ is even then $a$ is even.
Extra: The lemma's contrapositive is "if $a$ is odd then $a^2$ is odd", which is easy to show directly.

---

Q: [Ch15 / Contradiction] Does a long or non-repeating-looking decimal on a calculator show that a number is irrational?
A: No. Appearance never proves rationality or irrationality; for example $0.\overline{142857}=\tfrac17$ is rational despite its long period.
Extra: Only a structural argument, such as a proof by contradiction, settles it.

---

Q: [Ch15 / Contradiction] Why is squaring both sides safe inside a proof but risky when solving an equation?
A: In a proof you only need a one-way consequence ($x=y\Rightarrow x^2=y^2$), which is always valid. Solving needs both directions, and squaring can introduce extraneous roots.
Extra: Ask whether you need "implies" or "if and only if" before squaring.
