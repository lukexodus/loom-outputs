---
deck: Learning::algorithms
tags: [weave, ch13]
status: draft
---

Q: [Algorithms / Ch13 / Diagnosis] Why must you write the specification (input, valid answer, best valid answer) before asking which technique fits?
A: The technique's obligation is stated *about* the specification, so without it there is nothing to check the obligation against.
Extra: Changing the spec can change the obligation, so the diagnosis cannot start from the story or the keywords.

---

Q: [Algorithms / Ch13 / Obligation] A technique is correct *because* its obligation holds. What follows when the obligation fails on an allowed instance?
A: You have no reason to trust the algorithm. It may still happen to work on some instances, but nothing justifies it.
Extra: The obligation is the "because" behind the technique, and it must hold for every allowed instance, not just typical ones.

---

Q: [Algorithms / Ch13 / Evidence] Why does one counterexample settle a "this technique works" claim while ten passing instances do not?
A: The claim is a for-all statement. One failing instance refutes it, while passing instances only support it.
Extra: This is why the counterexample hunt on small instances comes before committing to a technique.

---

Q: [Algorithms / Ch13 / Decision cost] Why is it better to test a candidate technique before accepting it than to reject it on suspicion?
A: Wrongly rejecting a technique costs only speed, but wrongly accepting one costs correctness.
Extra: The costs are asymmetric, so accepting is the move that needs evidence.

---

Q: [Algorithms / Ch13 / Spec vs obligation] Why can weighted and unweighted meeting scheduling get different verdicts for the same greedy rule?
A: Adding weights changes the specification, which changes what the greedy rule must guarantee, so the old obligation may fail.
Extra: A verdict belongs to (technique, specification), not to the technique alone.

---

Q: [Algorithms / Ch13 / Keywords vs structure] The word "path" appears in both word ladder and longest simple path. What does this show about keyword-based technique selection?
A: Keywords don't determine the technique. Word ladder is a shortest-path question on a hidden graph, while longest simple path lacks that structure.
Extra: Words and verdicts come apart, so diagnose from the obligation, not the vocabulary.

---

Q: [Algorithms / Ch13 / Template trap] Capacity-only knapsack fits the DP "state + recurrence" template. Why does that not make the DP correct?
A: Filling in the template doesn't meet the obligation. A state of only remaining capacity fails state sufficiency, because it omits information that later choices depend on.
Extra: The check is whether the state contains everything the future needs, not whether the template shape fits.

---

Q: [Algorithms / Ch13 / Hidden graph] For "fewest single-letter changes from word A to word B", what are the nodes, the edges, and the obligation that makes BFS correct?
A: Nodes are words and edges are single-letter changes. BFS is correct because every edge costs the same, so fewest edges means cheapest.
Extra: If edges had unequal costs, the unit-cost obligation would fail and BFS would no longer be justified.

---

Q: [Algorithms / Ch13 / Unaided drill] When you meet a new problem statement, what do you write first and which edge cases must it cover?
A: The precondition and postcondition, including the n=0 and n=1 cases.
Extra: Degenerate sizes are where an unstated postcondition (empty result? "none"?) turns out to be underspecified.

---

Q: [Algorithms / Ch13 / Greedy] You think of a tempting greedy rule. What do you do before attempting a proof, and why?
A: Hand-test it on instances of at most 4 elements to hunt for a counterexample.
Extra: A proof attempt on a false rule wastes effort, and a small counterexample is cheap to find and decisive.

---

Q: [Algorithms / Ch13 / Loops] Why does a loop proof need both an invariant and a variant?
A: The invariant (initialization, maintenance, exit) gives correctness when the loop stops, and the variant shows that it does stop.
Extra: An invariant alone proves only partial correctness, since it says nothing about termination.

---

Q: [Algorithms / Ch13 / Recursion] Recursion splits a problem into independent smaller instances. Which proof tool and which cost reading apply?
A: Strong induction on instance size for correctness, and a cost recurrence read as local work plus the children's costs.
Extra: Strong induction fits because the subproblems may have any smaller size, not just n−1.

---

Q: [Algorithms / Ch13 / DP vs greedy] "Best over all first or last choices" with repeated subproblems calls for DP. What is the proof skeleton?
A: Define the state, write a recurrence over every choice, justify it by cut-and-paste, and prove it by induction on state order.
Extra: DP considers all choices, so it never has to show that a single early choice is safe, unlike a commit-and-never-revisit greedy.

---

Q: [Algorithms / Ch13 / Greedy proof] Which proof tools fit steps that commit to a choice and never revisit it?
A: Exchange argument or stays-ahead.
Extra: Both show the committed choice loses nothing relative to an optimal solution, which is the obligation greedy must meet.

---

Q: [Algorithms / Ch13 / Contradiction] Which proof tool fits a claim of impossibility or uniqueness, and why?
A: Proof by contradiction.
Extra: Assuming the forbidden thing exists (or that two distinct solutions exist) gives a concrete object to derive a falsehood from.

---

Q: [Algorithms / Ch13 / Postcondition] Why can a correctness proof that handles only the "found" case still be incomplete?
A: The proof must establish the whole postcondition, including the "none" branch when no valid answer exists.
Extra: Search and optimization specs usually promise something in both outcomes, and the missing branch is where bugs hide.

---

Q: [Algorithms / Ch13 / Recursive calls] Why must every recursive call receive a smaller *and* valid instance?
A: Smaller guarantees termination, and valid ensures the induction hypothesis (the algorithm is correct on valid inputs) applies to the call.
Extra: A call that shrinks the size but breaks the precondition leaves the inductive step unjustified.

---

Q: [Algorithms / Ch13 / Cost] How do you compute the cost of a DP or an iterative algorithm, and in what units?
A: Cost is (number of states or iterations) × (work per one), measured in the input's own size units.
Extra: Measuring in the wrong units misleads. For example, O(nW) knapsack depends on the numeric value W, not on the number of bits that encode it.

---

Q: [Algorithms / Ch13 / Property vs story] Fractional knapsack allows greedy but 0/1 knapsack does not. What property decides this, rather than the story?
A: Whether items are divisible, which determines whether the greedy exchange argument holds.
Extra: Tool selection depends on properties (equal items, divisible, non-negative weights), so the same story with a different property gets a different tool.

---

Q: [Algorithms / Ch13 / Error traps] Why is "passes the samples" not the same as finished, and which cheap checks catch what samples miss?
A: Samples exercise the typical path. Edge cases (n=0, n=1, ties, duplicates) and the loop's last iteration (`<` vs `<=`) are where failures concentrate.
Extra: Run the invariant through the final iteration and each degenerate instance, not only the happy path.
