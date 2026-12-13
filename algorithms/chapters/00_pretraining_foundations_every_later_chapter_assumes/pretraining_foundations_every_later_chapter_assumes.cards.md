---
deck: Learning::algorithms
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Quantifiers] Why is the negation of "for all $x$, $P(x)$" equal to "there exists $x$ with not $P(x)$" and not "for all $x$, not $P(x)$"?
A: Breaking "all" needs only one failing case, a counterexample.
Extra: "For all, not $P$" claims every case fails, which is far stronger than denying that every case works.

---

Q: [Ch0 / Implication] Negate "for all $x$, if $P(x)$ then $Q(x)$."
A: There exists an $x$ with $P(x)$ true and $Q(x)$ false.
Extra: An implication fails in exactly one situation (P true, Q false), so one such case is the whole negation.

---

Q: [Ch0 / Implication] Why is the contrapositive "if not $Q$ then not $P$" equivalent to "if $P$ then $Q$", while the converse "if $Q$ then $P$" is not?
A: The contrapositive fails in the same single case as the original ($P$ true, $Q$ false). The converse fails in a different case ($Q$ true, $P$ false).
Extra: Equivalent statements must be false in exactly the same situations.

---

Q: [Ch0 / Quantifier order] Over the integers, which is true: "for all $x$ there exists $y$ with $y > x$", or "there exists $y$ such that for all $x$, $y > x$"?
A: The first is true (take $y = x + 1$). The second is false, since no integer exceeds every integer, including itself.
Extra: Quantifiers are chosen left to right, so a later choice may depend on earlier ones.

---

Q: [Ch0 / Writing code I] A spec says "and also a further discount if...". Do you use separate `if`s or an `if / elif / else` chain?
A: Separate `if`s.
Extra: An `if / elif / else` chain runs exactly one branch, so use it only for "exactly one of several outcomes."

---

Q: [Ch0 / Writing code I] Why does an `elif` chain put the narrow condition before the broad one?
A: The first true branch wins and the rest are skipped, so a broad condition placed first would shadow the narrow one.
Extra: Example: testing `x >= 0` before `x >= 100` means the `x >= 100` branch never runs.

---

Q: [Ch0 / Writing code I] Why is `x = x + 1` sensible code even though it is false as an equation?
A: `=` means assignment, not equality. The right side is evaluated first, then the result is stored in `x`.
Extra: Reading `=` as "equals" is the standard trap when tracing state.

---

Q: [Ch0 / Sets vs sequences] Why do $\{1,2,2,3\}$ and $\{3,1,2\}$ name the same set, but the sequences $1,2,2,3$ and $3,1,2$ differ?
A: A set records only membership. A sequence gives each index its own term, so order and repeats matter.
Extra: A sequence is a function on $0,1,2,\dots$, so each position has its own value.

---

Q: [Ch0 / Sequences] For $a_n = 2a_{n-1} + 1$, why must $a_0$ be given separately?
A: There is no index before 0, so the rule cannot compute $a_0$ from an earlier term.
Extra: A rule that looks back $j$ steps needs $j$ starting values.

---

Q: [Ch0 / Notation boundary] Contrast $a_{n-1}$ with $a_n - 1$ for $a_n = n^2$ at $n = 3$.
A: $a_{n-1} = a_2 = 4$ (the term at the previous index). $a_n - 1 = 9 - 1 = 8$ (one less than the current term).
Extra: The first changes the index. The second changes the value.

---

Q: [Ch0 / Functions] May two different inputs of a function share an output? May one input have two outputs?
A: Two inputs may share an output. One input may not have two different outputs.
Extra: "Exactly one output per input" is the defining condition, and nothing forces outputs to be distinct.

---

Q: [Ch0 / Writing code II] An array has length $n$ and the loop body reads `a[i + 1]`. What is the last $i$ to visit, and what is the loop test?
A: The last $i$ is $n-2$, so the test is `i < n - 1`.
Extra: The last valid index is $n-1$, and reading one ahead pulls the last visit one index earlier.

---

Q: [Ch0 / Accumulators] How do you choose an accumulator's start value and the loop's first index?
A: The start value is the correct answer for "nothing seen yet" (0 for a sum, 1 for a product). The first index is the first item not yet absorbed.
Extra: This makes the invariant true before the first test.

---

Q: [Ch0 / Loop invariants] What three facts must you show about a loop invariant?
A: It is true at the start, preserved by the body, and gives the goal at exit.
Extra: This is induction in loop form: base case, step, conclusion.

---

Q: [Ch0 / Loop bounds] Why derive a loop bound from the first and last index instead of flipping `<` to `<=` and re-running?
A: Flipping and re-running only reacts to symptoms and can pass a few traces while still failing at $n = 0$ or $n = 1$.
Extra: A bound derived from the first and last index is justified, so it holds for every $n$.

---

Q: [Ch0 / Integer tools] How does repeated halving produce the binary digits of $n$, and in which order do they come out?
A: $n \bmod 2$ is the lowest bit and $\lfloor n/2 \rfloor$ removes it, so bits come out lowest first and must be reversed.
Extra: Each halving peels exactly one bit off the bottom.

---

Q: [Ch0 / Floor] What is $\lfloor -1.5 \rfloor$, and what does it show about floor?
A: It is $-2$. Floor goes down to the largest integer not above $x$, not to the nearest or toward zero.
Extra: On an integer, floor equals ceiling equals $x$. Otherwise ceiling is floor $+1$.

---

Q: [Ch0 / Ceiling] Why is $\lceil n/2 \rceil = \lfloor n/2 \rfloor + (n \bmod 2)$ and not $\lfloor n/2 \rfloor + 1$?
A: An even $n$ has remainder 0, so floor and ceiling agree and nothing is added.
Extra: Only a nonzero remainder needs one extra container.

---

Q: [Ch0 / Integer tools] 23 items fit 5 per box. How many boxes are needed, and why that function?
A: $\lceil 23/5 \rceil = 5$. Four full boxes leave remainder 3, which still needs its own box.
Extra: "Boxes needed" is a ceiling because a partial group still occupies a container.

---

Q: [Ch0 / Binary] Why do $k$ bits name exactly the numbers $0$ to $2^k - 1$?
A: Each added bit doubles the number of patterns, giving $2^k$ patterns, and starting at 0 makes the largest value $2^k - 1$.
Extra: Doubling per bit is the same fact as "exponent $+1$ means value $\times 2$."

---

Q: [Ch0 / Rewriting] Why must you wrap a substituted multi-term expression in parentheses?
A: Without them, a multiplier or minus sign reaches only the first term. For example $5-(x-2) = 7-x$, but $5-x-2 = 3-x$.
Extra: Every multiplier outside a bundle must reach every term inside it.

---

Q: [Ch0 / Rewriting traps] Is $\dfrac{a}{b+c} = \dfrac{a}{b} + \dfrac{a}{c}$ valid? Give a quick refutation.
A: No. With $a=b=c=1$ the left is $\tfrac12$ and the right is $2$.
Extra: A sum in the denominator is one quantity and cannot be split.

---

Q: [Ch0 / Rewriting traps] Is $(a+b)^2 = a^2 + b^2$ valid, and what is missing?
A: No. For $a=3, b=4$, $49 \ne 25$. The cross term $2ab$ is missing.
Extra: Testing one small number on both sides is a fast legality check for any rewrite.

---

Q: [Ch0 / Rewriting] Is $\dfrac{2+n}{2} = 1 + n$ valid? What is the correct simplification?
A: No. The correct result is $1 + \tfrac{n}{2}$, and $n=4$ gives $3 \ne 5$ for the wrong version.
Extra: Only whole factors cancel. The 2 divides the whole numerator, not just one term.

---

Q: [Ch0 / Inequalities] Why is dividing both sides of an inequality by a letter dangerous?
A: Its sign is unknown. A negative value flips the direction, and zero makes the division illegal.
Extra: Multiplying or dividing by a positive number keeps the direction, and by a negative number flips it.

---

Q: [Ch0 / Upper bounds] Show $1 + n + n^2 \le 3n^2$ for $n \ge 1$ using a bound chain.
A: For $n \ge 1$, $1 \le n^2$ and $n \le n^2$, so $1 + n + n^2 \le n^2 + n^2 + n^2 = 3n^2$.
Extra: In an upper-bound chain, every replacement must be the same size or bigger.

---

Q: [Ch0 / Thresholds] Why is the first $n$ where a claim is true not necessarily its threshold $n_0$?
A: A threshold requires the claim to hold for every $n \ge n_0$, and a claim can be true once and then fail again.
Extra: Name one $n_0$, then argue for all $n \ge n_0$.

---

Q: [Ch0 / Bounds] If your bound chain fails to prove a claim, does that show the claim is false?
A: No. It only shows the replacements were too loose.
Extra: The claim may still be true, so tighten the chain or change the method.

---

Q: [Ch0 / Exponents] Why do exponents add when you multiply powers of the same base?
A: $b^m \cdot b^n$ glues a row of $m$ copies to a row of $n$ copies, giving $m+n$ copies.
Extra: This needs the same base and a product. $2^3 + 2^2 = 12 \ne 2^5 = 32$.

---

Q: [Ch0 / Exponents] Why define $2^0 = 1$ and $b^{-n} = 1/b^n$?
A: They are chosen so the exponent rules keep working. Since $2^{k+1}/2^k = 2$, going down from $2^1$ gives $2^0 = 2/2 = 1$.
Extra: Each step down in exponent divides by the base.

---

Q: [Ch0 / Exponents] Does doubling an exponent double the value of $2^k$?
A: No. It squares the value: $2^{2k} = (2^k)^2$.
Extra: Exponent $+1$ multiplies the value by 2, so doubling the exponent compounds that effect.

---

Q: [Ch0 / Logarithms] Why does $\log(ab) = \log a + \log b$ hold?
A: Multiplying numbers adds their exponents, and the log is the exponent.
Extra: This is the exponent law $2^x \cdot 2^y = 2^{x+y}$ read in reverse. Similarly $\log(a^m) = m \log a$.

---

Q: [Ch0 / Logarithms] Why does $\log(a+b) = \log a + \log b$ fail? Give a counterexample.
A: Logs split only over products, quotients, and powers. For $a=b=4$ in base 2, $\log_2 8 = 3 \ne 4 = \log_2 4 + \log_2 4$.
Extra: Addition of numbers has no matching exponent law.

---

Q: [Ch0 / Logarithms] How many halvings take $n = 20$ down to 1, and how many binary digits does 20 have?
A: $\lceil \log_2 20 \rceil = 5$ halvings, and $\lfloor \log_2 20 \rfloor + 1 = 5$ bits.
Extra: $2^4 = 16 < 20 \le 32 = 2^5$, so the log is not an integer and gets rounded.

---

Q: [Ch0 / Logarithms] Why does the choice of log base never change growth shape?
A: $\log_c n = (\log_2 n)(\log_c 2)$, a constant multiplier independent of $n$.
Extra: Different bases differ by a fixed factor, not by a different rate of growth.

---

Q: [Ch0 / Summation] How many terms does $\sum_{i=a}^{b}$ have, and what is the count for $i = 3$ to $10$?
A: $b - a + 1$ terms, so $8$ terms for $i=3$ to $10$.
Extra: Counting $b - a$ is the classic off-by-one, and it matches the fencepost error in loops.

---

Q: [Ch0 / Summation] Why does writing $1+\dots+n$ forwards and backwards give $\sum_{i=1}^{n} i = \tfrac{n(n+1)}{2}$?
A: Adding the two lists gives $n$ columns, each summing to $n+1$, so $2S = n(n+1)$.
Extra: Equivalent idea: pair first with last, second with second-to-last, and so on.

---

Q: [Ch0 / Summation] How do you compute $\sum_{i=k}^{n} i$ when the sum does not start at 1?
A: Subtract the missing head: $\tfrac{n(n+1)}{2} - \tfrac{(k-1)k}{2}$.
Extra: The formula $\tfrac{n(n+1)}{2}$ assumes a start at 1.

---

Q: [Ch0 / Summation boundary] Is $\sum a_i b_i = \left(\sum a_i\right)\left(\sum b_i\right)$? When can you pull a factor out of a sum?
A: No, the product of sums also contains cross terms $a_i b_j$ with $i \ne j$. You can pull out a factor only if it does not depend on $i$.
Extra: A sum of products and a product of sums are different objects.

---

Q: [Ch0 / Geometric series] Why does multiply-by-$r$-and-subtract solve a geometric sum?
A: Shifting the series by one place makes all middle terms identical, so they cancel and only the first and last terms survive.
Extra: The closed form divides by $r - 1$, so it fails at $r = 1$, where the sum is just the term count times the term.

---

Q: [Ch0 / Geometric series] Bound $1 + 2 + 4 + \dots + 2^k$.
A: The sum is $2^{k+1} - 1 < 2 \cdot 2^k$, within a constant factor of the last term.
Extra: The sum is not about $k \cdot 2^k$. For ratio $r>1$ the last term controls, and for $r<1$ the first term controls.

---

Q: [Ch0 / Bounding sums] "Terms shrink to zero, so the sum is bounded." What is the standing counterexample?
A: The harmonic sum $H_n = \sum_{i=1}^{n} \tfrac1i$, which grows like $\log n$ without bound.
Extra: $H_{2^m} \ge 1 + \tfrac m2$ and $H_n \le 1 + \log_2 n$.

---

Q: [Ch0 / Bounding sums] Why does each group of terms $\tfrac1i$ for $2^j \le i < 2^{j+1}$ sum to at most 1?
A: There are $2^j$ terms and each is at most $\tfrac{1}{2^j}$, so the group sum is at most 1.
Extra: There are at most $1 + \log_2 n$ groups, which gives $H_n \le 1 + \log_2 n$.

---

Q: [Ch0 / Proof strategy] When you believe a "for all" claim is false, what exactly must your counterexample satisfy?
A: It must satisfy the hypothesis and violate the conclusion.
Extra: Satisfying only one of the two proves nothing, since the implication fails only when $P$ is true and $Q$ is false.

---

Q: [Ch0 / Proof strategy] Why can checking many examples never prove a "for all" claim?
A: The claim covers every case, and finitely many passes leave open an untested counterexample.
Extra: Examples are for finding conjectures or refuting them, not for proving.

---

Q: [Ch0 / Proof strategy] When should you choose contradiction over a direct proof?
A: When the conclusion says "no", "not", or "there is no...", or when it is hard to construct directly.
Extra: Assume the opposite, then derive an impossibility. The negation of $x > 3$ is $x \le 3$, not $x < 3$.

---

Q: [Ch0 / Proof pitfalls] Why must the impossible result in a contradiction proof come from the assumption?
A: If it is derived independently of the assumption, the assumption was never shown to be the cause of the clash.
Extra: Every step must follow from the assumption, a definition, an established fact, or algebra.

---

Q: [Ch0 / Induction] Why does assuming $P(n)$ for all $n$ in the inductive step make a proof worthless?
A: It assumes the claim you are proving, so the step "proves itself" circularly.
Extra: Weak induction assumes only $P(k)$. Strong induction assumes $P(m)$ for $n_0 \le m < k$.

---

Q: [Ch0 / Induction] The step "if $k^2 + k$ is odd then $(k+1)^2 + (k+1)$ is odd" is valid. Why is the claim "$n^2 + n$ is odd" still false?
A: The base case fails: $1^2 + 1 = 2$ is even. A valid step with no true base case proves nothing.
Extra: The base case must be proved directly and first.

---

Q: [Ch0 / Induction choice] When do you reach for strong induction instead of weak induction?
A: When a number splits into smaller parts of unpredictable size, or the step reaches back more than one place.
Extra: If the step reaches back $j$ places, you need at least $j$ base cases.

---

Q: [Ch0 / Induction scope] Why do induction and well-ordering not apply to fractions or reals?
A: They rely on a smallest starting case and a next case, and those exist for integers $\ge n_0$ but not for the reals or fractions.
Extra: Well-ordering says every nonempty set of whole numbers has a least element, which is what a smallest counterexample uses.

---

Q: [Ch0 / Recursion] Why write the base case before the recursive rule?
A: Every chain of calls must stop, and writing the base case first ensures it can.
Extra: Then check reachability: every call gets a strictly smaller, still-allowed input.

---

Q: [Ch0 / Recursion] What is wrong with the base value `fact(0) = 0`?
A: The base value must be neutral for the operation. For products it is 1, and 0 would make every result 0.
Extra: Correctness is an induction: the base case matches the base case, and trusting the smaller call is the induction hypothesis.

---

Q: [Ch0 / Recursion] Unfold $T(n) = T(n-1) + 1$, $T(0)=0$ to find $T(n)$.
A: After $k$ substitutions $T(n) = T(n-k) + k$. Setting $n-k = 0$ gives $k=n$, so $T(n) = n$.
Extra: Solve "$n-k$ = base argument" for $k$ to know when to stop unfolding.

---

Q: [Ch0 / Call stack] Contrast "one shared `n` that changes" with how recursive calls actually store `n`.
A: Each call has its own frame with its own variables, and the stack is the path from the root of the call tree to the running call.
Extra: Repeated boxes in a call tree are separate computations, not one shared result.

---

Q: [Ch0 / Recursion] Is "smaller input" always $n-1$?
A: No. A digit sum recurses on `n // 10` and a bit count on `n // 2`.
Extra: What matters is that the input strictly shrinks within the allowed domain and reaches a base case.

---

Q: [Ch0 / Probability] Two fair coin flips: why list HT and TH as separate outcomes, and what is $P(\text{exactly one head})$?
A: They are different complete results, so the finest-level sample space is $\{HH, HT, TH, TT\}$ and the probability is $2/4 = 1/2$.
Extra: Merging HT and TH into one outcome makes the outcomes unequally likely, so $|E|/|S|$ no longer applies.

---

Q: [Ch0 / Probability] When is $P(E) = |E|/|S|$ legitimate?
A: Only when the outcomes are equally likely, which needs a reason to be checked before dividing.
Extra: Otherwise use weights: $P(E) = \sum_{\omega \in E} P(\omega)$ with all weights summing to 1.

---

Q: [Ch0 / Independence] Why does independence give $P(A \text{ and } B) = P(A)P(B)$?
A: $B$'s share is unchanged inside $A$, so you take a fraction ($P(B)$) of a fraction ($P(A)$).
Extra: Independent events can both happen. Independence is about shares, not exclusion.

---

Q: [Ch0 / Independence] Why are mutually exclusive events with positive probability dependent?
A: If $A$ happens, $B$ cannot, so $B$'s share inside $A$ is 0, which differs from $P(B) > 0$.
Extra: Independence requires $P(B \mid A) = P(B)$.

---

Q: [Ch0 / Expectation] Give the four-step recipe for the expected value of a count.
A: Name the count, split it into indicators, find each indicator's probability, then add.
Extra: This works because $E[I_A] = \Pr(A)$ and expectation is linear.

---

Q: [Ch0 / Expectation] A random permutation of $n$ items: what is the expected number of fixed points?
A: Each position is a fixed point with probability $1/n$, so by linearity $n \cdot \tfrac1n = 1$.
Extra: The indicators are dependent, but linearity of sums needs no independence.

---

Q: [Ch0 / Expectation boundary] Does $E[XY] = E[X]E[Y]$ in general? Give a counterexample.
A: No. For a fair 0/1 bit $X$, $E[X \cdot X] = E[X] = \tfrac12$ but $E[X]^2 = \tfrac14$.
Extra: Sums split without independence, but products do not.

---

Q: [Ch0 / Expectation] Must $E[X]$ be a value $X$ can take, and does it tell you how far runs stray from it?
A: No to both. A fair die has $E[X] = 3.5$, which it never rolls, and the mean says nothing about spread.
Extra: Expectation is a probability-weighted average only, and this unit's definition is for finite sample spaces.
