---
deck: Learning::algorithms
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Specifications] Why is a program that never halts partially correct for every contract?
A: Partial correctness only promises "if it halts, the result is right," and a non-halting program never triggers that promise.
Extra: This is why termination must be argued separately; otherwise "correct" would include programs that solve nothing.

---

Q: [Ch3 / Specifications] Why can passing many tests never certify that an algorithm is correct?
A: Correctness is a "for all valid inputs" claim, and finitely many tests leave other inputs unchecked.
Extra: The tests may also share a hidden assumption, as they did for `largest`. One valid failing input refutes correctness; no number of passes proves it.

---

Q: [Ch3 / Specifications] A function returns the right answer whenever it returns, but hangs on the empty array. Which of partial correctness, termination, and total correctness hold?
A: Partial correctness holds, termination fails, so total correctness fails.
Extra: Total correctness = partial correctness + termination, so one hanging valid input breaks it.

---

Q: [Ch3 / Specifications] When a `while` loop exits, what fact do you get for free, and what does using it assume?
A: The guard is false. Using it assumes the loop actually stopped.
Extra: Termination is its own obligation, so the guard-false fact cannot be used until you have argued the loop halts.

---

Q: [Ch3 / Specifications → Invariants] Why doesn't the false exit guard alone explain why `best` is the maximum in `largest`?
A: The guard only says the counter reached the end. It says nothing about how `best` relates to the data.
Extra: This gap motivates the loop invariant, which carries the relationship between accumulator and processed part.

---

Q: [Ch3 / Invariants] Map the three invariant obligations onto induction. Which is the base case, which is the step, and what does exit do?
A: Initialization is the base case and maintenance is the inductive step. Exit combines the invariant with the failed guard to yield the postcondition.
Extra: The inductive hypothesis is used in maintenance: assume the invariant at a test with the body running, then prove it at the next test.

---

Q: [Ch3 / Invariants] Why is the invariant required only at the loop test and not after every line of the body?
A: Mid-body, the code is in the middle of updating several variables, so the invariant can be temporarily false.
Extra: Maintenance only needs it restored by the time control returns to the test.

---

Q: [Ch3 / Invariants] Why is using the postcondition itself as the invariant usually wrong?
A: Before the first iteration nothing has been processed, so "the whole job is done" is false and initialization fails.
Extra: The fix is to generalize the postcondition to the processed prefix, so that it holds trivially at the start.

---

Q: [Ch3 / Invariants] A loop runs `while i < n` with `i += 1`. Which counter bounds belong in the invariant so that exit gives $i = n$?
A: $0 \le i \le n$.
Extra: A failed guard gives only $i \ge n$. The upper bound $i \le n$ turns that inequality into the value $i = n$.

---

Q: [Ch3 / Invariants] The loop body contains `if … else …`. How do you check maintenance?
A: Check each branch separately; every path must restore the invariant at the next test.
Extra: Checking only the branch you were thinking of is the classic way to prove a false loop correct.

---

Q: [Ch3 / Invariants vs Variants] What does the invariant establish and what does the variant establish, and what do they give together?
A: The invariant gives partial correctness and the variant gives termination. Together they give total correctness.
Extra: An invariant alone never shows the loop stops, so a true invariant on a non-halting loop is still consistent.

---

Q: [Ch3 / Deriving invariants] What repeatable step turns a postcondition into a candidate invariant?
A: Replace the constant meaning "everything" (such as $n$) with the loop variable, giving a claim about the processed prefix.
Extra: At the start the prefix is empty, so initialization is usually trivial, and at exit the loop variable equals the constant, recovering the postcondition.

---

Q: [Ch3 / Deriving invariants] What is the invariant for linear search, and why does it prove "not found" at exit?
A: `A[0..i-1]` contains no `x`. At exit with $i = n$ it says the whole array has no `x`.
Extra: Initially the prefix is empty, so the claim is vacuously true.

---

Q: [Ch3 / Deriving invariants] Why must the array-maximum invariant say `m` is an element of `A[0..i-1]`, not just that `m` is at least every element there?
A: "At least every element" alone is satisfied by a number larger than anything in the array. Exit would then fail to show `m` is actually the maximum.
Extra: The maximum needs both parts: membership and upper bound.

---

Q: [Ch3 / Deriving invariants] Why is "the prefix is sorted" too weak as the selection-sort invariant?
A: Maintenance fails: the next element placed could be smaller than something already in the prefix, breaking sortedness.
Extra: Strengthen it with "every prefix element is $\le$ every element of the rest," which was exactly the fact the failing example revealed.

---

Q: [Ch3 / Deriving invariants] When maintenance gets stuck, what should you do to the invariant?
A: Strengthen it: look at the failing example and add the missing fact, usually relating the processed part to the unprocessed part.
Extra: Invariants come from a procedure plus repair, not from inspiration.

---

Q: [Ch3 / Deriving invariants] An invariant mentions only the counter, such as $0 \le i \le n$. Why can't it prove the postcondition?
A: The postcondition is about the data, so at exit the invariant says nothing about the answer.
Extra: A useful invariant must tie the accumulator to the data in the processed prefix.

---

Q: [Ch3 / Deriving invariants] For `s=0; i=0; while i<n: s+=A[i]; i+=1`, what is the invariant and what does exit give?
A: $s = \sum A[0..i-1]$ and $0 \le i \le n$. At exit $i = n$, so $s$ is the sum of the whole array.
Extra: Initialization: the empty sum is 0 when $i = 0$.

---

Q: [Ch3 / Variants] Why do "nonnegative integer" and "strictly decreases" together force a loop to terminate?
A: An infinite run would give an infinite strictly decreasing sequence of nonnegative integers, which well-ordering forbids.
Extra: The proof is by contradiction, and both properties are needed: the floor and the forced drop.

---

Q: [Ch3 / Variants] Why does a strictly decreasing real-valued measure not prove termination?
A: Reals can shrink forever without hitting the exit; for example, $x$ halves each time yet stays positive.
Extra: Use integers, or require a guaranteed minimum drop per iteration.

---

Q: [Ch3 / Variants] Why can `while i != n` with `i += 2` break the variant $n - i$?
A: The counter can step over $n$, so $n - i$ goes negative while the guard is still true.
Extra: The variant must be nonnegative whenever the guard is true; a `<` guard avoids stepping over the boundary.

---

Q: [Ch3 / Variants] The body has two branches and one of them leaves the variant unchanged. What follows?
A: The variant proof fails, and the loop may genuinely run forever on inputs that take that path.
Extra: Every branch must decrease the variant, as with a step size $k = 0$.

---

Q: [Ch3 / Variants] May the variant be negative after the loop exits?
A: Yes. Nonnegativity is required only while the guard is true.
Extra: This differs from the invariant, which must also hold at exit, since exit uses it.

---

Q: [Ch3 / Binary search] Why does binary search need the question to switch from "no" to "yes" only once across the array?
A: With a single switch, one look at the middle tells which side the boundary is on, so a whole side can be discarded.
Extra: On sorted data, "$a[i] \ge x$" is such a single-switch question.

---

Q: [Ch3 / Binary search] State the boundary invariant for the unknown region $[lo, hi)$.
A: Everything left of $lo$ is proven $< x$, and everything from $hi$ on is proven $\ge x$.
Extra: Initially the region is the whole array, so both proven sides are empty and initialization holds trivially.

---

Q: [Ch3 / Binary search] At exit ($lo = hi$), why is $lo$ the correct answer?
A: Everything before $lo$ is $< x$ and everything from $lo$ on is $\ge x$, so $lo$ is the first index with $a[i] \ge x$.
Extra: This covers $n = 0$ (return 0) and all values $< x$ (return $n$) with no special-case code.

---

Q: [Ch3 / Binary search] Why does binary search take at most $\lfloor \log_2 n \rfloor + 1$ iterations?
A: The variant, the region's size, at least halves each iteration, so it reaches 0 after at most $\lfloor \log_2 n \rfloor + 1$ steps.
Extra: The same halving argument gives termination and the logarithmic cost.

---

Q: [Ch3 / Binary search] With repeated values, which position does the invariant force binary search to return?
A: The first position with $a[i] \ge x$.
Extra: The invariant says everything left of $lo$ is $< x$, so no earlier element can be $\ge x$.

---

Q: [Ch3 / Binary search] Can binary search ever be correct on unsorted data?
A: Yes, if the question being asked still switches from "no" to "yes" only once.
Extra: Sortedness is just one way to guarantee a single switch. The invariant and variant proofs never use sortedness itself.
