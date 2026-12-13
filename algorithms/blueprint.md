# Course Blueprint: Algorithms

- **Expertise Level:** `novice`
- **Learning Goal:** Derive recurrences and prove correctness unaided; recognise patterns from first principles instead of recalling names.
- **Assumed Prerequisites:** Integer and fraction arithmetic, Rearranging a single equation for one unknown, Reading short programs at auditing level, Everyday if-then, and, or, not reasoning in natural language
- **Detected Pre-Training Gaps:** Formal logic: quantifiers and their order, negation, implication, contrapositive, Writing code from a blank page: state, conditionals, functions, loops, arrays, Sets, functions, and sequences as precise objects, Integer tools: floor, ceiling, remainders, binary representation, Multi-step algebra: expanding, factoring, substituting, simplifying fractions, Inequality manipulation, bounding, and 'eventually true' thresholds, without calculus, Exponents and logarithms as doubling and halving, Summation notation, arithmetic and geometric series, bounding sums, Proof technique: direct proof, counterexample, contradiction, weak and strong induction, Recursion as a definition and as a running program (call stack), Discrete probability and expectation: counting, independence, indicator variables, linearity

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Algorithms | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Quantifiers, negation, and implication"]
    ch00_it02["ch00.it02: Writing code I: state, conditionals, functions"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Sets, functions, and sequences"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Writing code II: loops and arrays"]
    ch00_it02 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Integer tools: floor, ceiling, remainder, binary"]
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Algebra I: multi-step rewriting"]
    ch00_it03 --> ch00_it06
    ch00_it07["ch00.it07: Algebra II: inequalities, bounds, thresholds"]
    ch00_it01 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Exponents"]
    ch00_it05 --> ch00_it08
    ch00_it06 --> ch00_it08
    ch00_it09["ch00.it09: Logarithms"]
    ch00_it05 --> ch00_it09
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Summation notation"]
    ch00_it04 --> ch00_it10
    ch00_it06 --> ch00_it10
    ch00_it11["ch00.it11: Geometric series and bounding sums"]
    ch00_it07 --> ch00_it11
    ch00_it08 --> ch00_it11
    ch00_it09 --> ch00_it11
    ch00_it10 --> ch00_it11
    ch00_it12["ch00.it12: Direct proof, counterexample, contradiction"]
    ch00_it01 --> ch00_it12
    ch00_it05 --> ch00_it12
    ch00_it13["ch00.it13: Induction: weak, strong, well-ordering"]
    ch00_it07 --> ch00_it13
    ch00_it08 --> ch00_it13
    ch00_it10 --> ch00_it13
    ch00_it12 --> ch00_it13
    ch00_it14["ch00.it14: Recursion: definitions, unfolding, call stack"]
    ch00_it02 --> ch00_it14
    ch00_it04 --> ch00_it14
    ch00_it06 --> ch00_it14
    ch00_it13 --> ch00_it14
    ch00_it15["ch00.it15: Discrete probability: outcomes, events, independence"]
    ch00_it03 --> ch00_it15
    ch00_it10 --> ch00_it15
    ch00_it16["ch00.it16: Random variables and expectation"]
    ch00_it10 --> ch00_it16
    ch00_it15 --> ch00_it16
    ch01_it01["ch01.it01: Problems, instances, and levels of abstraction"]
    ch00_it02 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch01_it02["ch01.it02: A cost model: primitive steps and input size"]
    ch01_it01 --> ch01_it02
    ch00_it09 --> ch01_it02
    ch01_it03["ch01.it03: Counting steps in loops"]
    ch01_it02 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch00_it09 --> ch01_it03
    ch00_it10 --> ch01_it03
    ch01_it04["ch01.it04: Best, worst, and average case"]
    ch01_it03 --> ch01_it04
    ch00_it16 --> ch01_it04
    ch02_it01["ch02.it01: Growth ladders and the doubling test"]
    ch01_it03 --> ch02_it01
    ch00_it08 --> ch02_it01
    ch00_it09 --> ch02_it01
    ch02_it02["ch02.it02: Big-O from the definition"]
    ch02_it01 --> ch02_it02
    ch00_it01 --> ch02_it02
    ch00_it07 --> ch02_it02
    ch02_it03["ch02.it03: Omega, Theta, and what a bound means"]
    ch02_it02 --> ch02_it03
    ch01_it04 --> ch02_it03
    ch02_it04["ch02.it04: Asymptotic algebra and dominance proofs"]
    ch02_it03 --> ch02_it04
    ch00_it09 --> ch02_it04
    ch00_it13 --> ch02_it04
    ch03_it01["ch03.it01: Specifications, testing, and kinds of correctness"]
    ch01_it01 --> ch03_it01
    ch00_it12 --> ch03_it01
    ch03_it02["ch03.it02: Loop invariants: initialization, maintenance, exit"]
    ch03_it01 --> ch03_it02
    ch00_it04 --> ch03_it02
    ch00_it13 --> ch03_it02
    ch03_it03["ch03.it03: Termination: variant functions"]
    ch03_it02 --> ch03_it03
    ch00_it13 --> ch03_it03
    ch03_it04["ch03.it04: Deriving invariants from the postcondition"]
    ch03_it03 --> ch03_it04
    ch00_it04 --> ch03_it04
    ch03_it05["ch03.it05: Binary search: boundary invariants and logarithmic cost"]
    ch03_it04 --> ch03_it05
    ch00_it09 --> ch03_it05
    ch04_it01["ch04.it01: Correctness of recursive algorithms by induction"]
    ch00_it13 --> ch04_it01
    ch00_it14 --> ch04_it01
    ch03_it01 --> ch04_it01
    ch04_it02["ch04.it02: Deriving a recurrence from recursive code"]
    ch04_it01 --> ch04_it02
    ch01_it03 --> ch04_it02
    ch00_it14 --> ch04_it02
    ch04_it03["ch04.it03: Solving recurrences by unrolling"]
    ch04_it02 --> ch04_it03
    ch00_it06 --> ch04_it03
    ch00_it09 --> ch04_it03
    ch00_it11 --> ch04_it03
    ch04_it04["ch04.it04: Recursion trees and the three regimes"]
    ch04_it03 --> ch04_it04
    ch00_it11 --> ch04_it04
    ch04_it05["ch04.it05: Substitution method: proving a guessed bound"]
    ch04_it04 --> ch04_it05
    ch00_it13 --> ch04_it05
    ch02_it02 --> ch04_it05
    ch04_it06["ch04.it06: Deriving the master pattern from the recursion tree"]
    ch04_it04 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch00_it09 --> ch04_it06
    ch04_it07["ch04.it07: Recurrences beyond the template"]
    ch04_it06 --> ch04_it07
    ch00_it11 --> ch04_it07
    ch05_it01["ch05.it01: The divide-conquer-combine pattern"]
    ch04_it06 --> ch05_it01
    ch05_it02["ch05.it02: Merge sort: merging by invariant"]
    ch05_it01 --> ch05_it02
    ch03_it04 --> ch05_it02
    ch04_it01 --> ch05_it02
    ch05_it03["ch05.it03: Quicksort: partition and unbalanced recursion"]
    ch05_it02 --> ch05_it03
    ch04_it07 --> ch05_it03
    ch05_it04["ch05.it04: Fewer subproblems, smaller exponent: Karatsuba"]
    ch05_it02 --> ch05_it04
    ch04_it06 --> ch05_it04
    ch00_it06 --> ch05_it04
    ch05_it05["ch05.it05: Lower bound for comparison sorting"]
    ch05_it02 --> ch05_it05
    ch00_it11 --> ch05_it05
    ch00_it15 --> ch05_it05
    ch06_it01["ch06.it01: Abstract data types and representation invariants"]
    ch01_it01 --> ch06_it01
    ch03_it02 --> ch06_it01
    ch00_it04 --> ch06_it01
    ch06_it02["ch06.it02: Amortized analysis: dynamic arrays"]
    ch06_it01 --> ch06_it02
    ch00_it11 --> ch06_it02
    ch02_it04 --> ch06_it02
    ch06_it03["ch06.it03: Binary heaps: invariant and logarithmic operations"]
    ch06_it01 --> ch06_it03
    ch00_it09 --> ch06_it03
    ch06_it04["ch06.it04: Binary search trees and why balance gives log height"]
    ch06_it03 --> ch06_it04
    ch00_it13 --> ch06_it04
    ch04_it07 --> ch06_it04
    ch07_it01["ch07.it01: Graphs as models: vertices, edges, paths, trees"]
    ch01_it01 --> ch07_it01
    ch00_it03 --> ch07_it01
    ch07_it02["ch07.it02: Representations and input size (V, E)"]
    ch07_it01 --> ch07_it02
    ch01_it02 --> ch07_it02
    ch00_it10 --> ch07_it02
    ch07_it03["ch07.it03: Breadth-first search: layers and fewest-edge paths"]
    ch07_it02 --> ch07_it03
    ch06_it01 --> ch07_it03
    ch03_it04 --> ch07_it03
    ch07_it04["ch07.it04: Depth-first search, cycles, and topological order"]
    ch07_it03 --> ch07_it04
    ch04_it01 --> ch07_it04
    ch00_it14 --> ch07_it04
    ch08_it01["ch08.it01: Greedy commitment and stays-ahead proofs"]
    ch00_it12 --> ch08_it01
    ch00_it13 --> ch08_it01
    ch03_it01 --> ch08_it01
    ch05_it02 --> ch08_it01
    ch08_it02["ch08.it02: Exchange arguments: minimizing maximum lateness"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: When greedy is valid: choice property and substructure"]
    ch08_it02 --> ch08_it03
    ch05_it01 --> ch08_it03
    ch08_it04["ch08.it04: Disjoint sets: union-find with union by size"]
    ch06_it01 --> ch08_it04
    ch06_it02 --> ch08_it04
    ch00_it09 --> ch08_it04
    ch08_it05["ch08.it05: Minimum spanning trees: cut property, Kruskal, Prim"]
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch07_it02 --> ch08_it05
    ch06_it03 --> ch08_it05
    ch09_it01["ch09.it01: Overlap, memoization, tabulation, and cost"]
    ch04_it07 --> ch09_it01
    ch07_it04 --> ch09_it01
    ch00_it04 --> ch09_it01
    ch09_it02["ch09.it02: Finding the state and recurrence by enumerating choices"]
    ch09_it01 --> ch09_it02
    ch04_it02 --> ch09_it02
    ch09_it03["ch09.it03: Proving a DP correct: substructure and induction over order"]
    ch09_it02 --> ch09_it03
    ch08_it03 --> ch09_it03
    ch00_it13 --> ch09_it03
    ch09_it04["ch09.it04: One-dimensional DP: weighted intervals and coin change"]
    ch09_it03 --> ch09_it04
    ch08_it01 --> ch09_it04
    ch03_it05 --> ch09_it04
    ch09_it05["ch09.it05: Two-dimensional DP: LCS and edit distance"]
    ch09_it04 --> ch09_it05
    ch09_it06["ch09.it06: Knapsack and pseudo-polynomial time"]
    ch09_it05 --> ch09_it06
    ch08_it03 --> ch09_it06
    ch01_it02 --> ch09_it06
    ch09_it07["ch09.it07: State-shape patterns: prefix, interval, subset, tree"]
    ch09_it06 --> ch09_it07
    ch07_it04 --> ch09_it07
    ch10_it01["ch10.it01: Weighted paths and relaxation"]
    ch07_it03 --> ch10_it01
    ch00_it07 --> ch10_it01
    ch10_it02["ch10.it02: Dijkstra's algorithm: greedy proof and heap cost"]
    ch10_it01 --> ch10_it02
    ch08_it03 --> ch10_it02
    ch06_it03 --> ch10_it02
    ch10_it03["ch10.it03: Bellman-Ford: dynamic programming over path length"]
    ch10_it01 --> ch10_it03
    ch09_it03 --> ch10_it03
    ch09_it01 --> ch10_it03
    ch11_it01["ch11.it01: Expected cost over the algorithm's own coins"]
    ch00_it16 --> ch11_it01
    ch01_it04 --> ch11_it01
    ch05_it03 --> ch11_it01
    ch11_it02["ch11.it02: Randomized quicksort: expected comparisons"]
    ch11_it01 --> ch11_it02
    ch00_it11 --> ch11_it02
    ch12_it01["ch12.it01: Decision problems, polynomial time, and certificates"]
    ch01_it02 --> ch12_it01
    ch09_it06 --> ch12_it01
    ch03_it01 --> ch12_it01
    ch07_it01 --> ch12_it01
    ch12_it02["ch12.it02: Polynomial-time reductions: direction and two-way correctness"]
    ch12_it01 --> ch12_it02
    ch07_it01 --> ch12_it02
    ch00_it01 --> ch12_it02
    ch12_it03["ch12.it03: NP-completeness and a chain of reductions"]
    ch12_it02 --> ch12_it03
    ch13_it01["ch13.it01: Diagnosing a problem from its structure"]
    ch05_it01 --> ch13_it01
    ch07_it01 --> ch13_it01
    ch08_it03 --> ch13_it01
    ch09_it03 --> ch13_it01
    ch12_it02 --> ch13_it01
    ch13_it02["ch13.it02: Unaided drills and transfer: specification to proof to cost"]
    ch13_it01 --> ch13_it02
    ch04_it06 --> ch13_it02
    ch03_it02 --> ch13_it02
    ch10_it03 --> ch13_it02
    ch11_it02 --> ch13_it02
```

## Chapter 0: Pretraining: Foundations Every Later Chapter Assumes *(Pre-Training)*

Build, with unaided practice, the logic, code-writing, algebra, proof, recursion, and probability tools that all later chapters use.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Quantifiers, negation, and implication | `conceptual` | For-all and there-exists, and why their order matters, Negating quantified statements, Implication, contrapositive, and converse | Everyday if-then, and, or, not reasoning in natural language | [Inference] The negation of 'for all x, P' is 'for all x, not P'; [Inference] 'If P then Q' also guarantees 'if Q then P' |
| `ch00.it02` | Writing code I: state, conditionals, functions | `procedural` | Variables as changing state, Conditionals and boolean expressions, Turning a written specification into a function | Reading short programs at auditing level, ch00.it01 | [Inference] Being able to read code means being able to write it; [Inference] The assignment x = x + 1 states an equation |
| `ch00.it03` | Sets, functions, and sequences | `mixed` | Set and membership, Function as a rule from inputs to outputs, Sequence as a function on 0, 1, 2, ... | ch00.it01 | [Inference] A function must be given by a single formula; [Inference] A set remembers order and duplicates |
| `ch00.it04` | Writing code II: loops and arrays | `procedural` | Loop as repeated state update, Array indexing from zero, Accumulator pattern | ch00.it02, ch00.it03 | [Inference] Off-by-one errors are best fixed by trial and error; [Inference] The last valid index of an array equals its length |
| `ch00.it05` | Integer tools: floor, ceiling, remainder, binary | `mixed` | Floor and ceiling, Divisibility and remainder (mod), Binary representation and powers of two | Integer and fraction arithmetic, ch00.it03 | [Inference] Floor is the same as rounding to the nearest integer; [Inference] ceiling(n/2) equals floor(n/2) + 1 for every n |
| `ch00.it06` | Algebra I: multi-step rewriting | `procedural` | Expanding and factoring, Substituting an expression for a symbol, Simplifying fractions and nested fractions | Rearranging a single equation for one unknown, ch00.it03 | [Inference] a/(b+c) equals a/b + a/c; [Inference] (a+b)^2 equals a^2 + b^2 |
| `ch00.it07` | Algebra II: inequalities, bounds, thresholds | `procedural` | Inequality rules including the sign flip, Bounding an expression by a simpler one, Threshold n0: claims true from some point on | ch00.it01, ch00.it06 | [Inference] Multiplying both sides of an inequality by any number keeps its direction; [Inference] A claim true for small n stays true for larger n |
| `ch00.it08` | Exponents | `conceptual` | Exponent as repeated multiplication (doubling), Exponent laws for products, quotients, powers, Zero and negative exponents | ch00.it05, ch00.it06 | [Inference] 2^a * 2^b equals 2^(ab); [Inference] Doubling an exponent doubles the value |
| `ch00.it09` | Logarithms | `conceptual` | Logarithm as the inverse of an exponent, log2 n as the number of halvings from n to 1, Log laws and change of base | ch00.it05, ch00.it08 | [Inference] log(a+b) equals log a + log b; [Inference] Logarithms in different bases grow at different rates |
| `ch00.it10` | Summation notation | `procedural` | Sigma notation (index, bounds, summand), Splitting sums and pulling out constants, Arithmetic series 1 + 2 + ... + n by pairing | ch00.it04, ch00.it06 | [Inference] A sum from i = a to b has b - a terms; [Inference] The sum of products equals the product of sums |
| `ch00.it11` | Geometric series and bounding sums | `procedural` | Geometric series closed form by multiply-and-subtract, Ratio below 1: first term controls; above 1: last term controls, Crude and split bounds on a sum, Harmonic sum bounded by grouping in powers of two | ch00.it07, ch00.it08, ch00.it09, ch00.it10 | [Inference] A sum of terms that shrink toward zero must stay bounded; [Inference] 1 + 2 + 4 + ... + 2^k is about k times its largest term |
| `ch00.it12` | Direct proof, counterexample, contradiction | `procedural` | Direct proof (assume hypothesis, derive conclusion), Counterexample to refute a for-all claim, Proof by contradiction | ch00.it01, ch00.it05 | [Inference] Checking several examples proves a universal claim; [Inference] A proof may start by assuming the conclusion |
| `ch00.it13` | Induction: weak, strong, well-ordering | `procedural` | Base case and inductive step (assume P(k), prove P(k+1)), Where the induction hypothesis is used, Strong induction and multiple base cases, Well-ordering: positive integers cannot descend forever | ch00.it07, ch00.it08, ch00.it10, ch00.it12 | [Inference] The inductive step may assume P(n) for all n; [Inference] One base case always suffices |
| `ch00.it14` | Recursion: definitions, unfolding, call stack | `procedural` | Recursive definition: base case plus rule on smaller input, Unfolding by repeated substitution, Call stack and call tree, Writing recursive functions with correct base cases | ch00.it02, ch00.it04, ch00.it06, ch00.it13 | [Inference] A recursive definition without a base case is still well-defined; [Inference] All recursive calls share one copy of local variables |
| `ch00.it15` | Discrete probability: outcomes, events, independence | `conceptual` | Sample space and outcomes, Counting outcomes (product rule, n!), Event and probability as favorable over total, Independence: probabilities multiply | ch00.it03, ch00.it10 | [Inference] Outcomes are always equally likely; [Inference] Independent events cannot both happen |
| `ch00.it16` | Random variables and expectation | `mixed` | Random variable as a number attached to outcomes, Expected value as a probability-weighted average, Indicator variables, Linearity of expectation | ch00.it10, ch00.it15 | [Inference] An expected value must be a value the variable can take; [Inference] Linearity of expectation requires independence |

## Chapter 1: Problems, Algorithms, and Cost

Separate what must be computed from how it is computed and from what it costs as a function of input size.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Problems, instances, and levels of abstraction | `conceptual` | Problem as input-output specification (pre/postcondition), Instance versus problem, Abstraction levels: specification, algorithm, program | ch00.it02, ch00.it03 | [Inference] An algorithm is the same as a program in some language; [Inference] A specification says how to compute the answer |
| `ch01.it02` | A cost model: primitive steps and input size | `conceptual` | Primitive operation (unit-cost step), Input size n, including size in bits for numbers, Cost function T(n) | ch01.it01, ch00.it09 | [Inference] Running time is seconds measured on one machine; [Inference] The size of a number is its value |
| `ch01.it03` | Counting steps in loops | `procedural` | Single loop as a sum, Nested loops as a double sum, Doubling or halving loops give logarithms | ch01.it02, ch00.it04, ch00.it09, ch00.it10 | [Inference] Nested loops always cost n squared; [Inference] A loop that halves its variable costs about n steps |
| `ch01.it04` | Best, worst, and average case | `conceptual` | Cost depends on the instance, not only on n, Worst case: maximum over instances of size n, Best and average case as different summaries | ch01.it03, ch00.it16 | [Inference] Worst case is a rare input rather than a guarantee for all inputs; [Inference] Average case needs no assumption about the input distribution |

## Chapter 2: Asymptotic Growth

Compare cost functions by what happens eventually, using definitions you can apply rather than rules you recall.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Growth ladders and the doubling test | `conceptual` | Doubling test: how cost changes when n doubles, Growth ladder: log n, n, n log n, n^2, 2^n, Constant factors versus growth rate | ch01.it03, ch00.it08, ch00.it09 | [Inference] The smaller constant factor always means faster; [Inference] log n is a large factor comparable to n |
| `ch02.it02` | Big-O from the definition | `procedural` | Definition: exists c, n0 with f(n) <= c*g(n) for all n >= n0, Choosing witnesses c and n0, Disproving Big-O by negating the quantifiers | ch02.it01, ch00.it01, ch00.it07 | [Inference] The constants c and n0 may depend on n; [Inference] The '=' in f(n) = O(g(n)) is ordinary equality |
| `ch02.it03` | Omega, Theta, and what a bound means | `conceptual` | Big-Omega as a lower bound, Big-Theta as matching upper and lower bounds, Bound versus case are independent ideas | ch02.it02, ch01.it04 | [Inference] Big-O means worst case and Big-Omega means best case; [Inference] O(n^2) says the algorithm takes about n^2 steps |
| `ch02.it04` | Asymptotic algebra and dominance proofs | `procedural` | Sum and product rules derived from the definition, Logarithm base is only a constant factor, Polynomial below exponential by ratio argument and induction, Why the growth ladder is a theorem | ch02.it03, ch00.it09, ch00.it13 | [Inference] O(n) - O(n) cancels to zero; [Inference] Constants in exponents can be dropped, so 2^(2n) is O(2^n) |

## Chapter 3: Correctness of Iterative Algorithms

A correctness proof is an induction over loop iterations, and the loop invariant is its induction hypothesis.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Specifications, testing, and kinds of correctness | `conceptual` | Precondition and postcondition as a contract, Tests expose bugs but cannot prove their absence, Partial correctness versus termination | ch01.it01, ch00.it12 | [Inference] Passing many tests means the algorithm is correct; [Inference] Termination is a detail that can be skipped |
| `ch03.it02` | Loop invariants: initialization, maintenance, exit | `procedural` | Loop invariant: true before every iteration test, Initialization and maintenance as induction on iterations, Invariant plus exit condition implies the postcondition | ch03.it01, ch00.it04, ch00.it13 | [Inference] An invariant must hold after every line of the loop body; [Inference] The invariant is just the postcondition restated |
| `ch03.it03` | Termination: variant functions | `mixed` | Variant: nonnegative integer that strictly decreases, Well-ordering as the reason a variant forces termination, Recognizing loops with no valid variant | ch03.it02, ch00.it13 | [Inference] Any quantity that keeps changing guarantees termination; [Inference] A real-valued quantity that always shrinks guarantees termination |
| `ch03.it04` | Deriving invariants from the postcondition | `procedural` | Generalize the postcondition by replacing a constant with a loop variable, Prefix invariants: the processed part is already correct, Strengthening an invariant that fails to maintain | ch03.it03, ch00.it04 | [Inference] Good invariants come from inspiration rather than derivation; [Inference] An invariant should mention only the loop counter, not the data |
| `ch03.it05` | Binary search: boundary invariants and logarithmic cost | `mixed` | Invariant on a search interval, Interval conventions and off-by-one choices, Halving bounds iterations by floor(log2 n) + 1 | ch03.it04, ch00.it09 | [Inference] Binary search works on any array; [Inference] Off-by-one errors are fixed by trying lo+1 or hi-1 until tests pass |

## Chapter 4: Recursion and Recurrences

A recursive algorithm's correctness is an induction and its cost is a recurrence, both read off the same structure.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Correctness of recursive algorithms by induction | `mixed` | Base cases plus reduction to smaller instances, Correctness by strong induction on input size, Obligation: each call gets a smaller valid instance | ch00.it13, ch00.it14, ch03.it01 | [Inference] Trust requires tracing the whole recursion rather than assuming smaller calls are correct; [Inference] The hypothesis may be assumed for the same size n |
| `ch04.it02` | Deriving a recurrence from recursive code | `procedural` | Cost of a call = local work + costs of its recursive calls, Base-case cost, Reading off T(n) = a*T(n/b) + f(n) or T(n) = T(n-1) + f(n) | ch04.it01, ch01.it03, ch00.it14 | [Inference] The recurrence is the answer rather than an equation to solve; [Inference] The subproblem size is always n/2 |
| `ch04.it03` | Solving recurrences by unrolling | `procedural` | Unroll k levels and spot the pattern, Solve for the depth where the base case is reached, Sum the per-level costs | ch04.it02, ch00.it06, ch00.it09, ch00.it11 | [Inference] A pattern seen after two unrollings is automatically right for all k; [Inference] The recursion depth is always n |
| `ch04.it04` | Recursion trees and the three regimes | `conceptual` | Nodes per level and work per node, Total cost as a sum over levels, Root-dominated, balanced, and leaf-dominated level costs | ch04.it03, ch00.it11 | [Inference] Work per level is the same in every recursion tree; [Inference] The number of leaves equals n |
| `ch04.it05` | Substitution method: proving a guessed bound | `procedural` | Guess from a tree, then verify by induction, Strengthening the hypothesis, One fixed constant c throughout the induction | ch04.it04, ch00.it13, ch02.it02 | [Inference] A failed induction attempt proves the guessed bound false; [Inference] The constant in the hypothesis may change between steps |
| `ch04.it06` | Deriving the master pattern from the recursion tree | `mixed` | Leaf count a^(log_b n) = n^(log_b a), Compare a/b^d with 1 to get three cases, Where the simple template stops applying | ch04.it04, ch04.it05, ch00.it09 | [Inference] Memorizing the case table suffices for any recurrence; [Inference] Every recurrence of the form aT(n/b) + f(n) fits the table |
| `ch04.it07` | Recurrences beyond the template | `procedural` | Subtractive recurrences such as T(n) = T(n-1) + n, Unequal splits bounded by shortest and longest paths, Exponential growth of two-term recurrences | ch04.it06, ch00.it11 | [Inference] Only equal-size splits can be analyzed; [Inference] If subproblem sizes sum to n the total cost is linear |

## Chapter 5: Divide and Conquer

Split, solve smaller copies, combine, and let the recurrence show where the work and the opportunities lie.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | The divide-conquer-combine pattern | `conceptual` | Divide, conquer, combine, Independent subproblems of the same type, Cost split: divide plus combine = f(n) | ch04.it06 | [Inference] Divide and conquer always means halving an array; [Inference] Splitting a problem always makes it faster |
| `ch05.it02` | Merge sort: merging by invariant | `mixed` | Merge of two sorted lists with a loop invariant, Sort correct by strong induction plus merge correctness, T(n) = 2T(n/2) + Theta(n) gives Theta(n log n) | ch05.it01, ch03.it04, ch04.it01 | [Inference] Merging must compare every element with every other; [Inference] Merge sort naturally sorts in place with constant extra space |
| `ch05.it03` | Quicksort: partition and unbalanced recursion | `mixed` | Partition around a pivot with a three-region invariant, Balanced split: T(n) = 2T(n/2) + Theta(n), Worst split: T(n) = T(n-1) + Theta(n) | ch05.it02, ch04.it07 | [Inference] A sorted array is a best case with the first element as pivot; [Inference] After partitioning, the pivot sits in the middle |
| `ch05.it04` | Fewer subproblems, smaller exponent: Karatsuba | `procedural` | Four half-size products for n-digit multiplication, An algebraic identity that saves one product, Exponent log2(3) from the recurrence | ch05.it02, ch04.it06, ch00.it06 | [Inference] Fewer multiplications always means faster at every input size; [Inference] The extra additions change the asymptotic exponent |
| `ch05.it05` | Lower bound for comparison sorting | `mixed` | Decision tree of comparisons, At least n! leaves, so height at least log2(n!), log2(n!) = Omega(n log n) | ch05.it02, ch00.it11, ch00.it15 | [Inference] The bound applies to sorting algorithms that do not compare elements; [Inference] A lower bound proof must analyze one specific algorithm |

## Chapter 6: Data Structures as Cost Contracts

Treat a data structure as an interface with a cost contract, and prove the implementation preserves its invariant.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Abstract data types and representation invariants | `conceptual` | Interface versus implementation, Stack and queue contracts, Representation invariant preserved by every operation | ch01.it01, ch03.it02, ch00.it04 | [Inference] The interface forces a particular memory layout; [Inference] An invariant only needs to hold after the last operation |
| `ch06.it02` | Amortized analysis: dynamic arrays | `procedural` | Amortized cost: total over a sequence divided by its length, Aggregate method with doubling, Accounting method with prepaid credits | ch06.it01, ch00.it11, ch02.it04 | [Inference] Amortized cost is an average over random inputs; [Inference] Every single operation is cheap in an amortized-cheap structure |
| `ch06.it03` | Binary heaps: invariant and logarithmic operations | `mixed` | Binary tree vocabulary and array indexing, Heap-order invariant, Sift-up and sift-down bounded by height floor(log2 n) | ch06.it01, ch00.it09 | [Inference] A heap is fully sorted; [Inference] Heap order relates siblings to each other |
| `ch06.it04` | Binary search trees and why balance gives log height | `mixed` | BST order invariant and structural induction, Cost equals height, between about log2 n and n, Minimum nodes N(h) = N(h-1) + N(h-2) + 1 forces O(log n) height | ch06.it03, ch00.it13, ch04.it07 | [Inference] The BST invariant only compares a node with its two children; [Inference] BST operations always take O(log n) |

## Chapter 7: Graphs: Modeling and Traversal

Many problems are graph problems in disguise; model them, choose a representation, and prove a traversal invariant.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Graphs as models: vertices, edges, paths, trees | `mixed` | Vertex, edge, directed versus undirected, Path, cycle, connectivity, Tree as a connected acyclic graph | ch01.it01, ch00.it03 | [Inference] The geometry of a drawing is part of the graph; [Inference] The number of edges is always proportional to the number of vertices |
| `ch07.it02` | Representations and input size (V, E) | `mixed` | Adjacency matrix versus adjacency list, Sparse versus dense: E from 0 to about V^2, Degree sum equals 2E by double counting | ch07.it01, ch01.it02, ch00.it10 | [Inference] An adjacency matrix is always better because edge lookup is constant; [Inference] E is proportional to V |
| `ch07.it03` | Breadth-first search: layers and fewest-edge paths | `mixed` | Queue-driven frontier expansion, Invariant: queue holds distance-d vertices then distance-(d+1) vertices, Cost O(V + E) by counting each vertex and edge once | ch07.it02, ch06.it01, ch03.it04 | [Inference] BFS finds minimum-weight paths in weighted graphs; [Inference] BFS needs no visited marks |
| `ch07.it04` | Depth-first search, cycles, and topological order | `mixed` | Recursive exploration with discovery and finish times, A directed graph has a cycle iff DFS finds a back edge, Decreasing finish time is a topological order of a DAG | ch07.it03, ch04.it01, ch00.it14 | [Inference] DFS visits vertices in the same order as BFS; [Inference] A DAG has a unique topological order |

## Chapter 8: Greedy Algorithms

Commit to a local choice only after proving it can never hurt; the proof, not the idea, makes it an algorithm.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Greedy commitment and stays-ahead proofs | `mixed` | Candidate greedy rules killed by small counterexamples, Stays-ahead argument by induction on the k-th choice, Interval scheduling: sort, then one scan | ch00.it12, ch00.it13, ch03.it01, ch05.it02 | [Inference] A greedy rule that works on several examples is correct; [Inference] An optimal schedule is unique |
| `ch08.it02` | Exchange arguments: minimizing maximum lateness | `mixed` | Exchange: transform an optimal solution toward the greedy one without worsening it, Inversions between greedy order and another order, Earliest-deadline-first for maximum lateness | ch08.it01 | [Inference] An exchange argument assumes the greedy answer is optimal; [Inference] Each swap must strictly improve the solution |
| `ch08.it03` | When greedy is valid: choice property and substructure | `conceptual` | Greedy-choice property, Optimal substructure: the remainder is a smaller instance of the same problem, Fractional knapsack succeeds where 0/1 knapsack fails | ch08.it02, ch05.it01 | [Inference] Optimal substructure alone justifies a greedy algorithm; [Inference] Greedy is valid for every optimization problem |
| `ch08.it04` | Disjoint sets: union-find with union by size | `mixed` | Find and union as an interface on partitions, Forest representation with union by size, Depth grows only when an element's set at least doubles | ch06.it01, ch06.it02, ch00.it09 | [Inference] Union by size and arbitrary union have the same worst-case depth; [Inference] Find must scan the whole set |
| `ch08.it05` | Minimum spanning trees: cut property, Kruskal, Prim | `mixed` | Spanning tree and cut, Cut property with an exchange proof, Kruskal and Prim as two uses of the cut property | ch08.it03, ch08.it04, ch07.it02, ch06.it03 | [Inference] A shortest-path tree from one vertex is a minimum spanning tree; [Inference] The minimum spanning tree is always unique |

## Chapter 9: Dynamic Programming

Dynamic programming is recursion with memory: define the subproblem, enumerate choices for the recurrence, and prove it by induction.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Overlap, memoization, tabulation, and cost | `mixed` | Overlapping subproblems make naive Fibonacci exponential, Memoization: cache results of calls, Bottom-up tabulation in dependency order, Cost = number of states times work per state | ch04.it07, ch07.it04, ch00.it04 | [Inference] Recursion is inherently inefficient; [Inference] The bottom-up fill order can be chosen arbitrarily |
| `ch09.it02` | Finding the state and recurrence by enumerating choices | `procedural` | State: the information the remaining decisions depend on, Recurrence by enumerating every first or last choice, Base cases and where the answer lives | ch09.it01, ch04.it02 | [Inference] A good state is whatever is convenient to index in code; [Inference] Base cases are details to fill in last |
| `ch09.it03` | Proving a DP correct: substructure and induction over order | `mixed` | Cut-and-paste proof of optimal substructure, Recurrence correct by induction on subproblem order, Longest simple path lacks optimal substructure | ch09.it02, ch08.it03, ch00.it13 | [Inference] If a recurrence matches sample answers no proof is needed; [Inference] Every optimization problem has optimal substructure |
| `ch09.it04` | One-dimensional DP: weighted intervals and coin change | `procedural` | Weighted interval scheduling: take or skip the last interval, Predecessor lookup by binary search, Coin change where greedy fails and DP succeeds | ch09.it03, ch08.it01, ch03.it05 | [Inference] The earliest-finish rule still works once intervals carry weights; [Inference] Greedy coin change is right for every coin system |
| `ch09.it05` | Two-dimensional DP: LCS and edit distance | `procedural` | State as a pair of prefix lengths, Recurrence by cases on the last characters, Reconstructing a solution by tracing stored choices | ch09.it04 | [Inference] A subsequence must be contiguous; [Inference] Table values alone give the solution without tracing choices |
| `ch09.it06` | Knapsack and pseudo-polynomial time | `mixed` | State: items considered and remaining capacity, Time Theta(nW), Pseudo-polynomial: polynomial in the number W, exponential in its bit length | ch09.it05, ch08.it03, ch01.it02 | [Inference] Theta(nW) is polynomial time in the input size; [Inference] A dynamic program shows knapsack is easy in every sense |
| `ch09.it07` | State-shape patterns: prefix, interval, subset, tree | `conceptual` | Prefix and suffix states for sequences, Interval states for split-point problems, Subset and tree-node states | ch09.it06, ch07.it04 | [Inference] Every DP is a table indexed by a prefix; [Inference] Adding more state variables is free |

## Chapter 10: Weighted Shortest Paths

Shortest-path algorithms are a greedy proof (Dijkstra) and a dynamic-programming proof (Bellman-Ford) over one relaxation invariant.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch10.it01` | Weighted paths and relaxation | `conceptual` | Path weight and shortest-path distance, Relaxation: improve an estimate through one edge, Upper-bound invariant: estimates never fall below true distance | ch07.it03, ch00.it07 | [Inference] Fewest edges means smallest weight; [Inference] A relaxation can push an estimate below the true distance |
| `ch10.it02` | Dijkstra's algorithm: greedy proof and heap cost | `mixed` | Settle the closest unsettled vertex, Invariant: a settled vertex's estimate is its true distance, needing non-negative weights, Cost O((V + E) log V) with a binary heap | ch10.it01, ch08.it03, ch06.it03 | [Inference] Adding a large constant to every weight removes negative edges without changing the answer; [Inference] A vertex's estimate is final once first assigned |
| `ch10.it03` | Bellman-Ford: dynamic programming over path length | `mixed` | Subproblem: shortest path using at most k edges, A shortest simple path has at most V-1 edges, Negative-cycle detection and cost O(VE) | ch10.it01, ch09.it03, ch09.it01 | [Inference] Shortest paths always exist when edges may be negative; [Inference] Relaxing each edge once is enough |

## Chapter 11: Randomized Algorithms

Randomness moves bad luck from the input to the algorithm's coin flips, where expectation can measure it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch11.it01` | Expected cost over the algorithm's own coins | `conceptual` | Las Vegas versus Monte Carlo, Expectation over internal coins versus average over inputs, Independent repetition shrinks failure probability | ch00.it16, ch01.it04, ch05.it03 | [Inference] Average-case analysis and expectation over internal coins are the same thing; [Inference] Randomized algorithms are only probably correct |
| `ch11.it02` | Randomized quicksort: expected comparisons | `procedural` | Indicator X_ij for 'elements i and j are ever compared', Pr[compared] = 2/(j-i+1), Harmonic sum gives O(n log n) | ch11.it01, ch00.it11 | [Inference] Expected cost is the average of the best and worst cases; [Inference] Summing indicator variables requires them to be independent |

## Chapter 12: Reductions and Intractability

Reductions transfer algorithms downward and hardness upward, turning 'I recognise this problem' into a proof.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch12.it01` | Decision problems, polynomial time, and certificates | `conceptual` | Decision problem (yes/no), Class P: polynomial time measured in input bits, Certificate and polynomial-time verifier: the class NP | ch01.it02, ch09.it06, ch03.it01, ch07.it01 | [Inference] NP stands for 'not polynomial'; [Inference] Pseudo-polynomial time counts as polynomial time |
| `ch12.it02` | Polynomial-time reductions: direction and two-way correctness | `mixed` | Reduction A <=p B maps instances of A to instances of B, Direction: B easy implies A easy; A hard implies B hard, Two-way proof: yes maps to yes and yes pulls back to yes | ch12.it01, ch07.it01, ch00.it01 | [Inference] To prove B is hard, reduce B to a known hard problem; [Inference] Showing only that yes-instances map to yes-instances makes a reduction correct |
| `ch12.it03` | NP-completeness and a chain of reductions | `mixed` | NP-complete: in NP and every NP problem reduces to it, Gadget reduction from 3-SAT to Independent Set, Independent Set to Vertex Cover by complement | ch12.it02 | [Inference] A problem in NP is automatically NP-complete; [Inference] NP-complete problems can never be solved, so exact search and heuristics are pointless |

## Chapter 13: Synthesis: Diagnosing Unfamiliar Problems

Combine every proof obligation into a diagnostic habit, then produce complete solutions unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch13.it01` | Diagnosing a problem from its structure | `conceptual` | Structural questions: independent pieces, safe local choice, overlapping subproblems, hidden graph, known problem in disguise, Each technique's proof obligation, Small-instance counterexample before commitment | ch05.it01, ch07.it01, ch08.it03, ch09.it03, ch12.it02 | [Inference] A technique can be chosen by matching keywords in the problem statement; [Inference] Filling in a technique's template meets its proof obligation |
| `ch13.it02` | Unaided drills and transfer: specification to proof to cost | `procedural` | Full solution from a blank page: specification, code, cost, proof, Choosing the proof tool: invariant, induction, exchange, cut-and-paste, contradiction, Interleaved problems whose surface features mislead, Self-audit checklist: edge cases, termination, base cases, units | ch13.it01, ch04.it06, ch03.it02, ch10.it03, ch11.it02 | [Inference] A solution is finished once the code passes sample tests; [Inference] Problems that look alike are solved by the same technique |
