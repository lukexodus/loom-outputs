---
deck: Learning::algorithms
tags: [weave, ch01]
status: draft
---

[Algorithms / Ch1 / Problems: postcondition design]  
Q: For "find the largest entry of an array," why must the postcondition say both "the output is an entry of the input" and "the output is ≥ every entry"?
A: Each clause alone lets wrong outputs through. "≥ every entry" accepts a number that isn't in the array (say, 10⁹), and "is an entry" accepts any entry, not just the largest.
Extra: "Ties to the input" plus "extreme among the input" together pin down exactly the correct outputs.

---

[Algorithms / Ch1 / Problems: precondition]  
Q: Why does "find the largest entry" need the precondition "the array is nonempty"?
A: For an empty array, no value can be both an entry and ≥ all entries, so no correct output exists.
Extra: A precondition should exclude an input exactly when no correct output could exist for it, and no more than that.

---

[Algorithms / Ch1 / Problems: converse trap]  
Q: A correct algorithm returns nonsense on some input. What should you suspect first, and why?
A: That the input violates the precondition (contrapositive of "legal input ⇒ correct output").
Extra: "Pre ⇒ Post" promises nothing about illegal inputs, so "correct algorithm, bad output" points at the input.

---

[Algorithms / Ch1 / Problems: algorithm vs program]  
Q: The same procedure is written once in Python and once in C. What is the same, and what is different?
A: The algorithm is the same (the language-independent procedure), but they are two different programs (language-specific text).
Extra: The algorithm is whatever survives translation, so "an algorithm is a program" is false.

---

[Algorithms / Ch1 / Problems: specification vs method]  
Q: A statement reads "repeatedly swap adjacent out-of-order entries until none remain." Is it a problem specification? How can you tell?
A: No, it names a method. A different correct method (e.g., merge sort) would contradict the statement as written.
Extra: A true specification is silent on method, which is why many algorithms can solve one problem.

---

[Algorithms / Ch1 / Problems: levels of abstraction]  
Q: Order these by how many of each can exist for one problem: problem, algorithm, program.
A: One problem has many algorithms, and each algorithm has many programs.
Extra: This follows because the specification doesn't fix a method and an algorithm doesn't fix a language.

---

[Algorithms / Ch1 / Cost model: primitive operations]  
Q: Why can't "sort the array" be charged as one primitive step?
A: Its cost grows with the data, so charging it 1 would hide the real work.
Extra: A primitive operation is valid only while its cost doesn't grow with the data.

---

[Algorithms / Ch1 / Cost model: why T(n)]  
Q: Why count steps, T(n), instead of reporting seconds?
A: Seconds = steps × seconds-per-step. The machine controls only the second factor, so T(n) isolates the algorithm's contribution.
Extra: T(n) belongs to the algorithm. Wall-clock time mixes the algorithm with the hardware.

---

[Algorithms / Ch1 / Cost model: size of a number]  
Q: What is the input size, in bits, of N = 1000, and why is bits the right unit?
A: ⌊log₂ 1000⌋ + 1 = 9 + 1 = 10 bits. Bits measure how much there is to write down.
Extra: Each extra bit doubles the value, so a cost that grows with the value can be exponential in the size.

---

[Algorithms / Ch1 / Cost model: stating the convention]  
Q: Why is "T(n) = 3n + 4" an incomplete claim without more context?
A: The constants depend on which operations are charged as steps, so you must state the counting convention.
Extra: Both `total` (3n+4) and `zero_fill` (3n+3) are convention-dependent counts, and only the convention makes them comparable.

---

[Algorithms / Ch1 / Loops: nested, dependent bound]  
Q: How many times does the body of `for i in range(n): for j in range(i):` run, and why is it not n·n?
A: n(n−1)/2. The inner count depends on i, so you sum 0 + 1 + … + (n−1) instead of multiplying.
Extra: Check with n = 3: 0 + 1 + 2 = 3 = 3·2/2.

---

[Algorithms / Ch1 / Loops: sum vs multiply]  
Q: When does a nested loop's total come from multiplying the bounds, and when from summing?
A: Multiply when the inner count is the same every pass. Sum when the inner count mentions the outer variable.
Extra: Count the inner loop first, then wrap that count in the outer sum.

---

[Algorithms / Ch1 / Loops: off-by-one in sums]  
Q: A loop runs i = 1, 2, …, n and the body costs i steps. What is the total, and how does it relate to 0 + … + (n−1)?
A: n(n+1)/2, which is exactly n more than n(n−1)/2.
Extra: The two sums differ only in the extra last term n (the 0 term adds nothing).

---

[Algorithms / Ch1 / Loops: doubling]  
Q: For `i = 1; while i < n: i *= 2`, how many iterations occur for n = 5, and why?
A: 3 iterations (i = 1, 2, 4), which is ⌈log₂ 5⌉. After k doublings i = 2ᵏ, and the loop stops at the first k with 2ᵏ ≥ n.
Extra: Sanity-check by listing the iterations for n = 1, 2, 3 before trusting a formula.

---

[Algorithms / Ch1 / Loops: ceiling vs floor]  
Q: Why does a doubling loop (1 up to n) take ⌈log₂ n⌉ iterations, while a halving loop (n down to 1) takes ⌊log₂ n⌋?
A: Doubling overshoots n and stops at the first power of 2 that is ≥ n, so it rounds up. Integer halving drops the remainder each time, and the number of halvings to reach 1 is (bits − 1), so it rounds down.
Extra: For n = 10 halving gives 10→5→2→1, which is 3 = ⌊log₂ 10⌋.

---

[Algorithms / Ch1 / Cases: why a summary is needed]  
Q: Why must you say "best," "worst," or "average" when stating an algorithm's cost?
A: A data-dependent early exit means instances of the same size can have different costs, so "the cost" is ambiguous until you choose a summary.
Extra: C(I) is a cost per instance, while B(n), W(n), and A(n) are three different summaries of it.

---

[Algorithms / Ch1 / Cases: linear search]  
Q: Why is A(n) = (n+1)/2 comparisons for linear search, and what does it assume?
A: Finding the target at position k costs k comparisons, and the average of 1…n is (n+1)/2. This assumes the target is present and every position is equally likely.
Extra: With no stated distribution there is no average, so A(n) is meaningless on its own.

---

[Algorithms / Ch1 / Cases: distribution shift]  
Q: If the target is almost always the first element, which of B(n), W(n), A(n) change for linear search?
A: Only A(n) changes, dropping toward 1. B(n) = 1 and W(n) = n stay the same.
Extra: B and W depend only on the set of allowed instances, while A also depends on the distribution.

---

[Algorithms / Ch1 / Cases: worst case ≠ rare]  
Q: A routine hits its worst case on one input in a million. Why should you still check W(n) against a hard deadline?
A: W(n) is a guarantee over all instances of size n, however rarely each one occurs.
Extra: "Can this be too slow?" is answered by W(n), not by how likely the bad input is.

---

[Algorithms / Ch1 / Cases: best case misconception]  
Q: Linear search's best case is 1 comparison at n = 1000. Why is "best case means smallest n" wrong?
A: n is held fixed, and the instance varies. The best case is the cheapest instance of that size (target in the first position).
Extra: B(n), W(n), and A(n) all range over instances of one fixed size.
