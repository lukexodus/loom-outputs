---
deck: Learning::algorithms
tags: [weave, ch11]
status: draft
---

Q: [Ch11 / Expected cost over coins] In the guarantee $\max_x \mathbb{E}_r[T(x,r)]$, which quantifier is outside and which is inside, and what is random?
A: The maximum over inputs is outside and the expectation over coins is inside. $T(x,r)$ is random only through the algorithm's coins $r$ for each fixed $x$.
Extra: Putting the max outside means no input, however adversarial, can push the expected cost past the bound.

---

Q: [Ch11 / Expected cost over coins] Why is "expectation over the algorithm's coins" NOT the same thing as average-case analysis?
A: Average-case analysis averages over a distribution on inputs. Here the input is fixed and the sample space is the coins.
Extra: Average-case results fail when real inputs aren't distributed as assumed; coin-based bounds hold for every input.

---

Q: [Ch11 / Expected cost over coins] Why does a uniformly random pivot give the same expected-time recurrence for every input arrangement?
A: A uniform pivot position gives a uniform pivot rank no matter how the input is arranged, so the recurrence depends only on $n$.
Extra: The arrangement only decides which element sits at each position, and uniform choice makes that irrelevant to the rank distribution.

---

Q: [Ch11 / Las Vegas vs Monte Carlo] Contrast Las Vegas and Monte Carlo algorithms: which quantity is random in each?
A: Las Vegas: the answer is always correct and the running time is random. Monte Carlo: the running time is fixed and the answer may be wrong with bounded probability.
Extra: Randomized quicksort is Las Vegas; its output is always sorted and only the comparison count varies.

---

Q: [Ch11 / Las Vegas vs Monte Carlo] A colleague says "randomized means probably correct." Which example refutes this, and why?
A: Randomized quicksort refutes it. Its output is always sorted, and the randomness affects only the running time.
Extra: Only Monte Carlo algorithms trade correctness for time; Las Vegas algorithms trade nothing on correctness.

---

Q: [Ch11 / Amplification] Why does running a Monte Carlo algorithm $k$ times independently drive its failure probability down exponentially?
A: Independent runs all fail with probability $p^k$, since failure probabilities multiply. So $k \ge \log(1/\delta)/\log(1/p)$ runs reach target failure $\delta$.
Extra: This needs independent coins per run and a way to combine the runs (e.g. one-sided error, where any "yes" is trustworthy).

---

Q: [Ch11 / Amplification] A one-sided-error Monte Carlo test fails with probability at most $1/2$ per run. How many independent runs reach failure probability at most $2^{-20}$?
A: $k = 20$, since $(1/2)^{20} = 2^{-20}$, matching $k \ge \log(1/\delta)/\log(1/p)$.
Extra: Each extra run costs one more unit of running time but halves the failure probability, so the cost grows only logarithmically in $1/\delta$.

---

Q: [Ch11 / Pitfalls] Why does choosing a "random-looking" pivot by hashing the input contents NOT give a randomized algorithm?
A: The choice is a deterministic function of the input, so an adversary can build an input that makes every pivot bad.
Extra: The coins must be independent of the input; otherwise there is no sample space to take an expectation over.

---

Q: [Ch11 / Las Vegas vs Monte Carlo] Given a Las Vegas algorithm with expected time $T$ on every input, how can you get a Monte Carlo algorithm with bounded time?
A: Stop after $2T$ steps and output a guess if unfinished. By Markov's inequality, the failure probability is at most $1/2$.
Extra: This converts random time into random correctness, so the Las Vegas and Monte Carlo classes are linked by a time cutoff.

---

Q: [Ch11 / Quicksort expected comparisons] The cost is a count of events over pairs and each pair can occur at most once. What analysis technique does this trigger?
A: Define an indicator $X_{ij}$ for each pair (compared or not) and use linearity of expectation: $E[C]=\sum_{i<j}\Pr[X_{ij}=1]$.
Extra: The at-most-once property is what makes each count a 0/1 indicator rather than a count that needs its own expectation.

---

Q: [Ch11 / Quicksort expected comparisons] Why is any pair of elements compared at most once in quicksort?
A: Elements are compared only when one of them is the pivot, and a pivot leaves all later groups, so it is never compared again.
Extra: This is why the total comparison count is a sum of indicators $X_{ij}\in\{0,1\}$.

---

Q: [Ch11 / Quicksort expected comparisons] Why do all of $\{z_i,\dots,z_j\}$ stay in the same group until one of them is chosen as a pivot?
A: A pivot outside the range puts the whole range on one side of the split, so the range is never separated.
Extra: Hence the first pivot chosen from the range is the "decisive moment" that fixes whether $z_i$ and $z_j$ are ever compared.

---

Q: [Ch11 / Quicksort expected comparisons] At the decisive moment (first pivot in $\{z_i,\dots,z_j\}$), which pivot choices cause $z_i,z_j$ to be compared and which prevent it?
A: Choosing $z_i$ or $z_j$ compares them. Choosing an interior $z_k$ with $i<k<j$ sends them to different groups, so they are never compared.
Extra: Only the first pivot in the range matters, because it either compares the pair or separates it.

---

Q: [Ch11 / Quicksort expected comparisons] Why is $\Pr[z_i \text{ and } z_j \text{ compared}] = \dfrac{2}{j-i+1}$?
A: The first pivot in the range is uniform over its $j-i+1$ members, and exactly 2 of them (the endpoints) lead to a comparison.
Extra: Uniformity over the range holds because each pivot is uniform over its current group, which contains the entire range.

---

Q: [Ch11 / Quicksort expected comparisons] What is the probability that $z_i$ and $z_{i+1}$ (adjacent in sorted order) are compared, and why?
A: It is $1$: the range has $j-i+1=2$ members, both endpoints, so $2/2=1$.
Extra: Adjacent ranks can never be separated by an interior pivot, so they must be compared directly.

---

Q: [Ch11 / Quicksort expected comparisons] Contrast $\Pr[\text{compared}]$ for neighbors versus $z_1$ and $z_n$. Why is "$2/n$ for every pair" wrong?
A: Neighbors are compared with probability 1, while $z_1$ and $z_n$ are compared with probability $2/n$. The probability depends on the rank gap $j-i$, not on $n$ alone.
Extra: Far-apart pairs are very likely separated by an interior pivot, which is why the total is only $O(n\log n)$.

---

Q: [Ch11 / Quicksort expected comparisons] Why does linearity of expectation still work even though the indicators $X_{ij}$ are dependent?
A: Linearity holds for any random variables, dependent or not, so $E[\sum X_{ij}]=\sum E[X_{ij}]$.
Extra: Independence is needed only for products or variances, never for sums of expectations.

---

Q: [Ch11 / Quicksort expected comparisons] How do you bound $\sum_{i<j}\frac{2}{j-i+1}$ by $2n\log_2 n$?
A: For each fixed $i$, the inner sum is at most $2\sum_{k=2}^{n}\frac1k\le 2\log_2 n$. Summing over at most $n$ values of $i$ gives $2n\log_2 n$.
Extra: The step $\sum_{k=2}^n \frac1k \le \log_2 n$ uses $H_n\le 1+\log_2 n$, proved by grouping terms in blocks $[2^t,2^{t+1})$ that each contribute at most 1.

---

Q: [Ch11 / Quicksort expected comparisons] Is the expected cost of randomized quicksort roughly the average of its best and worst case?
A: No, it is $O(n\log n)$, near the best case (about $n\log n$) and far below the worst case (about $n^2/2$).
Extra: Bad pivots are individually unlikely and do not dominate the average, so the expectation sits close to the best case.

---

Q: [Ch11 / Quicksort expected comparisons] Why is the pair-comparison analysis done in sorted rank $z_1<\dots<z_n$ rather than by input position?
A: Whether two elements are compared depends only on pivot ranks within their range, and it is the same for every input arrangement.
Extra: Positions describe one particular arrangement, while ranks describe the structure the randomness acts on.

---

Q: [Ch11 / Quicksort expected comparisons] Transfer: deterministic quicksort always pivots on the first element. What is the exact comparison count on an already sorted input, and what does the pair argument say?
A: It is $\binom n2$. The first pivot in any range $\{z_i,\dots,z_j\}$ is always $z_i$, an endpoint, so every pair is compared.
Extra: Random pivots turn "always an endpoint" into probability $2/(j-i+1)$, which is why the input stops mattering.
