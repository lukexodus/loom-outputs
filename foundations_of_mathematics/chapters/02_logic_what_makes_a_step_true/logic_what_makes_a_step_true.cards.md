---
deck: Learning::foundations_of_mathematics
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Quantifiers] Why do many confirming examples never prove a "for all" claim?
A: Examples cover only the numbers tried, and the claim speaks about every number in the group.
Extra: Only a reason that covers every number (a proof) can establish "always"; examples can only refute.

---

Q: [Ch2 / Counterexamples] A counterexample is NOT an "exception to the rule." What does it do instead?
A: It makes the "for all" claim false.
Extra: The claim promised no failures, so one failure means the claim is false rather than "mostly true."

---

Q: [Ch2 / Quantifiers] Claim: "$x^2 > x$ for all numbers $x$." The group is "all real numbers" versus "all integers greater than 1." How does the verdict change, and why?
A: Over all reals it is false (counterexample $x = \tfrac12$); over integers greater than 1 it is true.
Extra: Changing the group of numbers changes which numbers must pass, so the same sentence can flip its verdict.

---

Q: [Ch2 / Quantifiers] An open sentence turns out true for some numbers and false for others. Which verdict word applies, versus when a reason covers every number?
A: True case plus false case gives "sometimes." A reason covering every number gives "always" or "never."
Extra: "Sometimes" needs one witness of each truth value; "always" or "never" needs an argument about the whole group.

---

Q: [Ch2 / Implication] When is $P \Rightarrow Q$ false, and why is that the only such case?
A: Only when $P$ is true and $Q$ is false.
Extra: The claim promises "if $P$ holds, $Q$ follows," so it is broken only when $P$ holds and $Q$ does not.

---

Q: [Ch2 / Implication] Why do $P \Rightarrow Q$ and its contrapositive always agree?
A: $P \Rightarrow Q$ puts the $P$-region inside the $Q$-region. Anything outside $Q$ is then outside $P$, which is the contrapositive.
Extra: Contrapositive is "swap and negate"; the region picture shows why that pair is the same fact.

---

Q: [Ch2 / Implication] Why can $P \Rightarrow Q$ and its converse disagree?
A: The converse needs the $Q$-region inside the $P$-region, which is a separate fact from $P$ inside $Q$.
Extra: Counterexample: "If $x = 3$ then $x^2 = 9$" is true, but its converse fails at $x = -3$.

---

Q: [Ch2 / Implication] How do you tell the converse from the contrapositive of $P \Rightarrow Q$?
A: Converse: swap only ($Q \Rightarrow P$). Contrapositive: swap and negate ($\text{not } Q \Rightarrow \text{not } P$).
Extra: Only the contrapositive is guaranteed to match the original; the converse must be checked separately.

---

Q: [Ch2 / Implication] Where does a counterexample to an if-then claim have to land?
A: In the broken row: the if-part is true and the then-part is false.
Extra: Any example where the if-part is false, or the then-part is true, cannot refute the claim.

---

Q: [Ch2 / Equivalence] To prove $P \Leftrightarrow Q$, what must be shown, and how do "if" and "only if" divide the work?
A: Both $P \Rightarrow Q$ and $Q \Rightarrow P$. One of "if" and "only if" gives each direction.
Extra: Proving one direction alone leaves the other open, so each must be checked on its own.

---

Q: [Ch2 / Equality] Why is a chain like $3 + 4 = 7 + 2 = 9$ a false claim even though each link might look fine?
A: A chain of equal signs claims every entry has the same value, so it claims $3 + 4 = 9$, which is false.
Extra: "$=$" is a reversible statement, not a "the answer comes next" command.

---

Q: [Ch2 / Equality] Why does $x = x + 1$ have an empty solution set?
A: As a statement it is false for every number, so no number can be a solution.
Extra: Read "$=$" as a true-or-false statement, not as assignment as in programming.

---

Q: [Ch2 / Equivalent equations] Why does the same truth in the same situations ("$\Leftrightarrow$") make two equations equivalent?
A: Both are true for exactly the same numbers, so their solution sets are identical.
Extra: Equivalent equations are defined as having exactly the same solution set.

---

Q: [Ch2 / Equivalent equations] A step $A \Rightarrow B$ holds, but $B \Rightarrow A$ does not. What does that say about the solution sets, and how do you show non-equivalence?
A: The solution set of $A$ sits inside the solution set of $B$, not equal to it. A number that solves $B$ but not $A$ shows they are not equivalent.
Extra: A one-way implication gives a subset relation only.

---

Q: [Ch2 / Equality] Why should you fix the allowed numbers before solving an equation?
A: The solution set depends on which numbers are allowed, so the same equation can have different solution sets in different groups.
Extra: For example, $x^2 = 4$ has two solutions over the integers but none over the positive-only group $\{1, 3, 5\}$.

---

Q: [Ch2 / Direct proofs] Transfer: to prove "the sum of two odd integers is even," what do you write at the start, and why use two fresh letters?
A: Let $a = 2k+1$ and $b = 2m+1$ for integers $k$ and $m$, with $a$ and $b$ arbitrary odd integers. Two fresh letters keep the proof general.
Extra: Reusing one letter would force the two integers to be equal and prove only a special case.

---

Q: [Ch2 / Direct proofs] In the odd-plus-odd proof, why is factoring out the common $2$ the key move?
A: It rewrites the sum as $2(k+m+1)$, the exact form the definition of even requires.
Extra: Each odd integer leaves one leftover, and the two leftovers make a pair, which is why the sum is even.

---

Q: [Ch2 / Direct proofs] What accepted fact justifies the line "$k+m+1$ is an integer"?
A: Integers combine (by sums and products) to integers.
Extra: Without it, the repacked definition of even would have no reason on that line.

---

Q: [Ch2 / Direct proofs] Why must the conclusion be the last line of a direct proof, not an assumption?
A: Assuming the conclusion makes the argument circular. The chain must run from the hypothesis through the definitions to the conclusion.
Extra: A reason beside every line is what makes the chain checkable.

---

Q: [Ch2 / Direct proofs] Why can checking several odd pairs, such as $3+5$ and $7+9$, never replace a proof of "odd + odd is even"?
A: Examples cover only the pairs tried, while the claim is about every pair of odd integers, negatives and zero-adjacent cases included.
Extra: The proof must use an arbitrary element, which carries no extra properties beyond the hypothesis.

---

Q: [Ch2 / Direct proofs] The definitions of even and odd are stated for which numbers, and why does that matter in a proof?
A: Integers only, including negatives and zero, not every number.
Extra: Applying "$n = 2k$" to a non-integer $n$ would give a $k$ that is not an integer, so the definition would not apply.
