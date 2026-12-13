## Table of Contents: Algorithms

### Pretraining: Foundations Every Later Chapter Assumes

- Quantifiers, negation, and implication
- Writing code I: state, conditionals, functions
- Sets, functions, and sequences
- Writing code II: loops and arrays
- Integer tools: floor, ceiling, remainder, binary
- Algebra I: multi-step rewriting
- Algebra II: inequalities, bounds, thresholds
- Exponents
- Logarithms
- Summation notation
- Geometric series and bounding sums
- Direct proof, counterexample, contradiction
- Induction: weak, strong, well-ordering
- Recursion: definitions, unfolding, call stack
- Discrete probability: outcomes, events, independence
- Random variables and expectation

### Problems, Algorithms, and Cost

- Problems, instances, and levels of abstraction
- A cost model: primitive steps and input size
- Counting steps in loops
- Best, worst, and average case

### Asymptotic Growth

- Growth ladders and the doubling test
- Big-O from the definition
- Omega, Theta, and what a bound means
- Asymptotic algebra and dominance proofs

### Correctness of Iterative Algorithms

- Specifications, testing, and kinds of correctness
- Loop invariants: initialization, maintenance, exit
- Termination: variant functions
- Deriving invariants from the postcondition
- Binary search: boundary invariants and logarithmic cost

### Recursion and Recurrences

- Correctness of recursive algorithms by induction
- Deriving a recurrence from recursive code
- Solving recurrences by unrolling
- Recursion trees and the three regimes
- Substitution method: proving a guessed bound
- Deriving the master pattern from the recursion tree
- Recurrences beyond the template

### Divide and Conquer

- The divide-conquer-combine pattern
- Merge sort: merging by invariant
- Quicksort: partition and unbalanced recursion
- Fewer subproblems, smaller exponent: Karatsuba
- Lower bound for comparison sorting

### Data Structures as Cost Contracts

- Abstract data types and representation invariants
- Amortized analysis: dynamic arrays
- Binary heaps: invariant and logarithmic operations
- Binary search trees and why balance gives log height

### Graphs: Modeling and Traversal

- Graphs as models: vertices, edges, paths, trees
- Representations and input size (V, E)
- Breadth-first search: layers and fewest-edge paths
- Depth-first search, cycles, and topological order

### Greedy Algorithms

- Greedy commitment and stays-ahead proofs
- Exchange arguments: minimizing maximum lateness
- When greedy is valid: choice property and substructure
- Disjoint sets: union-find with union by size
- Minimum spanning trees: cut property, Kruskal, Prim

### Dynamic Programming

- Overlap, memoization, tabulation, and cost
- Finding the state and recurrence by enumerating choices
- Proving a DP correct: substructure and induction over order
- One-dimensional DP: weighted intervals and coin change
- Two-dimensional DP: LCS and edit distance
- Knapsack and pseudo-polynomial time
- State-shape patterns: prefix, interval, subset, tree

### Weighted Shortest Paths

- Weighted paths and relaxation
- Dijkstra's algorithm: greedy proof and heap cost
- Bellman-Ford: dynamic programming over path length

### Randomized Algorithms

- Expected cost over the algorithm's own coins
- Randomized quicksort: expected comparisons

### Reductions and Intractability

- Decision problems, polynomial time, and certificates
- Polynomial-time reductions: direction and two-way correctness
- NP-completeness and a chain of reductions

### Synthesis: Diagnosing Unfamiliar Problems

- Diagnosing a problem from its structure
- Unaided drills and transfer: specification to proof to cost
