## Expected cost over the algorithm's own coins

### Advance Organizer

**Where this fits.** Every analysis so far asked one question: how does cost grow with the input size $n$, when the input is the only unknown? Chapter 11 changes that. The *algorithm itself* may now make random choices, which we call **coins** (a die roll, a random index, anything the code draws at random). Cost and even correctness can then depend on the coins as well as on the input.

**What problem it solves.** In ch05.it03 you saw that quicksort with a fixed pivot rule (say, "always the first element") degrades to $T(n) = T(n-1) + \Theta(n)$ on some inputs, such as an already-sorted array. A person who knows your pivot rule can *choose* an input that triggers the bad case. Coins taken from inside the algorithm take that power away.

**Refreshers (one line each).**

- *Random variable and expectation (ch00.it16):* a random variable is a number attached to each outcome, and its expectation is the probability-weighted average of those numbers.
- *Best, worst, and average case (ch01.it04):* worst case is the maximum cost over inputs of size $n$, while average case needs an assumed distribution over inputs.
- *Quicksort (ch05.it03):* partition around a pivot, recurse on both sides, and a lopsided split makes the recursion unbalanced.

**Three ideas introduced here:** Las Vegas versus Monte Carlo algorithms; expectation over the algorithm's coins versus an average over inputs; and independent repetition shrinking failure probability.

### Entry Prediction

> [!question] Commit before reading on  
> A quicksort chooses its pivot by rolling an $n$-sided die: each of the $n$ positions is equally likely. It runs on an already-sorted array of $n$ distinct numbers.  
> (a) Is the output guaranteed to be sorted?  
> (b) Will the running time be identical on every run?  
> (c) Will the *expected* running time be quadratic, as first-element pivoting is on sorted input?
>
> > [!check]- Answer & Why  
> > (a) **Yes, always.** Partitioning around *any* element puts smaller values on one side and larger on the other, so the sortedness proof never depends on which element was chosen. (b) **No.** Different dice rolls give different splits, so the cost changes from run to run. (c) **No.** Sorted input is not special any more: whatever order the values arrive in, the die makes every pivot *rank* (its place in sorted order) equally likely. The rest of this unit shows why.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: finding an `a` in a half-`a` array

An array $A$ has $n$ entries. Each entry is `a` or `b`, and exactly half are `a`. The task is to return an index holding `a`.

A left-to-right scan is deterministic. An adversary (anyone who picks the input and knows your code) puts all the `b`s first. Your scan then makes $n/2 + 1$ probes on that input.

Instead, **probe a uniformly random index**. Whatever arrangement the adversary chose, each probe hits an `a` with probability exactly $1/2$, because half the positions hold one.

```mermaid
flowchart TD
  S["Start: array A with n entries, half of them a"] --> P["Draw a fresh random index i"]
  P --> C{"Is A at i equal to a?"}
  C -- "yes, probability 1/2" --> R["Return i (always correct)"]
  C -- "no, probability 1/2" --> P
```

**Worked example: expected number of probes.** Let $E$ be the expected number of probes.

1. The first probe always happens, so it contributes $1$.
2. With probability $1/2$ we succeed and stop, adding nothing more.
3. With probability $1/2$ we fail. The next draw is fresh, so the situation is identical to the start, and the expected remaining cost is again $E$.
4. Combine the cases: $E = 1 + \tfrac12 E$.
5. Rearrange for the one unknown: $\tfrac12 E = 1$, so $E = 2$.

The answer does not mention $n$, and it does not mention the arrangement. The adversary has nothing to aim at. A single unlucky run can still take 30 probes (probability $(1/2)^{30}$), so $2$ is an *average over coins*, not a promise about one run.

#### Representational: what is random?

| Kind | Answer correct? | Running time | What the probability is over |
| --- | --- | --- | --- |
| Deterministic | always | fixed for each input | nothing random |
| **Las Vegas** (retry until success) | **always** | random | the algorithm's coins |
| **Monte Carlo** (fixed budget) | **may be wrong** | bounded in advance | the algorithm's coins |

The names are only labels. The random-probe loop above is Las Vegas.

Now cap the loop at $k$ probes and report "not found" if none hits. That is Monte Carlo. Time is at most $k$ probes, a returned index is always right, and the failure probability is $(1/2)^k$.

### First-Principles Mechanism & Misconceptions

#### The abstract rule: where the probability lives

Write $T(x, r)$ for the cost on input $x$ when the coins come out as $r$. For a *fixed* $x$ this is a random variable over the coin outcomes $r$.

```mermaid
flowchart LR
  X["Input x: fixed in advance, chosen by anyone"] --> A["The algorithm"]
  R["Coins r: drawn inside the algorithm"] --> A
  A --> O["Output and cost T of x and r"]
```

The guarantee for a randomized algorithm puts the maximum *outside* and the expectation *inside*:

$$
T_{\text{exp}}(n) \;=\; \max_{|x| = n}\; \mathbb{E}_r\big[T(x, r)\big]
$$

The average-case summary from ch01.it04 puts the expectation over *inputs* instead, using an assumed distribution $D$ on inputs:

$$
T_{\text{avg}}(n) \;=\; \mathbb{E}_{x \sim D}\big[T(x)\big]
$$

The first needs no assumption about the world. The second is only as good as the guess about $D$.

#### Why random pivots give the same expected cost on every input

*Defaults for this unit:* values are distinct, and cost counts comparisons against the pivot. Partitioning $m$ elements costs $m - 1$ comparisons, and sizes $0$ and $1$ cost nothing.

**Key fact.** Pick a position uniformly at random. Each position holds exactly one element, and each pivot *rank* $k \in \{1, \dots, n\}$ is held by exactly one position. So rank $k$ is chosen with probability $1/n$ **for every arrangement of the input**. The left part then has $k - 1$ elements and the right part has $n - k$.

**Worked example, $n = 3$.** Let $E(m)$ be the expected cost on $m$ elements, so $E(0) = E(1) = 0$ and $E(2) = 1$.

| Pivot rank $k$ | Probability | Left size | Right size | Partition cost | Cost of recursive calls | Total |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1/3 | 0 | 2 | 2 | $E(0) + E(2) = 1$ | 3 |
| 2 | 1/3 | 1 | 1 | 2 | $E(1) + E(1) = 0$ | 2 |
| 3 | 1/3 | 2 | 0 | 2 | $E(2) + E(0) = 1$ | 3 |

$$
E(3) = \tfrac13(3 + 2 + 3) = \tfrac83
$$

Now try the input $[3, 1, 2]$. Positions $1, 2, 3$ hold ranks $3, 1, 2$. Rolling the die lands on each rank with probability $1/3$ again. The rows of the table come in a different order, but the average is unchanged.

> [!question] Faded example: compute $E(4)$  
> Use the pattern from the table. Fill in the blanks.
>
> 1. Partition cost on 4 elements: ___ comparisons.
> 2. Each rank $k = 1, 2, 3, 4$ has probability ___.
> 3. Size pairs $(k-1, 4-k)$: $(0,3), (1,2), (2,1), (3,0)$. Their recursive costs sum to $E(0) + E(3)$, $E(1) + E(2)$, $E(2) + E(1)$, $E(3) + E(0)$ $=$ ___ in total.
> 4. Combine: $E(4) = $ ___. Compare with the first-element pivot on sorted input of size 4.
>
> > [!check]- Answer & Why
> >
> > 1. $3$. 2. $\tfrac14$. 3. $\tfrac83 + 1 + 1 + \tfrac83 = \tfrac{22}{3}$. 4. $E(4) = 3 + \tfrac14 \cdot \tfrac{22}{3} = 3 + \tfrac{11}{6} = \tfrac{29}{6} \approx 4.83$. The first-element pivot on sorted input costs $3 + 2 + 1 = 6$. The recurrence mentions only the *size*, so every input of size 4 gets the same $29/6$.

#### Turning the pattern into a proof

For every input of size $n$:

$$
E(n) = (n - 1) + \frac1n \sum_{k=1}^{n} \big(E(k-1) + E(n-k)\big)
$$

**Claim:** every input of $n$ distinct values has expected cost exactly $E(n)$, a number depending on $n$ alone.

*Proof by strong induction on $n$.* Base cases $n \le 1$: cost is $0$. Step: the partition costs $n - 1$ whatever the input. The pivot rank is uniform by the key fact. The two sub-arrays are smaller inputs, and each uses fresh coins. By the induction hypothesis their expected costs are $E(k-1)$ and $E(n-k)$ *regardless of their arrangement*. Linearity of expectation adds the pieces. $\blacksquare$

Solving this recurrence to get $O(n \log n)$ is the job of the next unit (ch11.it02). Here the point is what the recurrence leaves out: any mention of the input's order.

#### Misconception 1: "Expectation over coins is just average-case analysis"

> [!question] Predict  
> Deterministic first-pivot quicksort runs in about $n \log n$ on average over random permutations of the input. A colleague says randomized quicksort "is the same thing." Your system always receives already-sorted arrays. Which of the two still runs in expected $O(n \log n)$ on your system?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute.** The deterministic version is quadratic on *every* run on your sorted arrays. Its average-case claim assumed a distribution (random permutations) that your system never supplies. The randomized version creates its own distribution, on the pivot choices, so its expected bound holds for sorted inputs too.  
> > **Repair.** Before trusting any "on average", ask what the sample space is. If it is *inputs*, it is an assumption about the world. If it is *the algorithm's coins*, it is a guarantee that holds for every input.

#### Misconception 2: "Randomized means only probably correct"

> [!question] Predict  
> Is randomized quicksort's output ever unsorted?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute.** Never. The partition invariant and the strong-induction correctness proof from earlier chapters hold for *any* choice of pivot. The coins choose *which* valid pivot, never *whether* the result is valid. Only the running time is random.  
> > **Repair.** For any randomized algorithm, ask: "which guarantee is the random one, the answer or the time?" Las Vegas randomizes time, Monte Carlo randomizes the answer.

### Contrasting Cases

| Case | Where is the randomness? | Answer always right? | Time guaranteed? | Bound holds for every input? |
| --- | --- | --- | --- | --- |
| **A.** Randomized quicksort (Las Vegas) | Pivot coins | Yes | No, only expected | Yes |
| **B.** Random probes, capped at $k$ (Monte Carlo) | Probe coins | Index returned is right; "not found" may be wrong | Yes, $\le k$ probes | Yes, failure $(1/2)^k$ |
| **C.** First-pivot quicksort on random permutations | The *input* | Yes | No | **No:** fails on sorted input |
| **Non-example:** pivot $=$ element at index (sum of all values mod $n$) | None. It looks random but is a fixed function of the input | Yes | Fixed per input | **No:** an adversary can compute which inputs always give a bad pivot |

**Why the non-example fails.** The coins must be independent of the input. A rule computed *from* the input is just another deterministic rule, so the adversary can read it and build the bad case.

#### Independent repetition

A Monte Carlo run fails with probability at most $p$ on any input. Run it $k$ times with *fresh* coins each time. If any run returns a verified answer, take it. All $k$ runs must fail for us to fail, and independent probabilities multiply:

$$
\Pr[\text{all } k \text{ runs fail}] \le p^k
$$

**Worked example.** Target failure probability $\delta = 10^{-9}$ with $p = 1/2$.

1. Need $(1/2)^k \le 10^{-9}$, that is, $2^k \ge 10^9$.
2. Take $\log_2$: $k \ge 9 \log_2 10 \approx 29.9$.
3. Round up: $k = 30$. Check: $2^{30} \approx 1.07 \times 10^9 \ge 10^9$, while $2^{29} \approx 5.4 \times 10^8$ is too small.

**In general:** $p^k \le \delta \iff k \ge \dfrac{\log(1/\delta)}{\log(1/p)}$. (Taking logs of $p^k \le \delta$ gives $k \log p \le \log \delta$, and dividing by the negative $\log p$ flips the inequality.) Each extra run halves the failure bound when $p = 1/2$, so ten more runs cut it about a thousandfold.

**Boundary conditions.** Reusing the *same* coins repeats the same outcome, so there is no gain. Taking "any verified answer" as the final answer works here because a returned index can be *checked* and is never wrong. Algorithms that can err in both directions need a different combining rule, which this unit does not cover.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In three sentences or fewer, explain why randomized quicksort has the same expected cost on a sorted array and on a shuffled array of the same size.
>
> > [!check]- Answer & Why  
> > Each position holds a distinct element and each rank is held by one position, so a uniform position choice makes every pivot rank equally likely, whatever the arrangement. The expected-cost recurrence therefore depends only on $n$. By strong induction on size, every input of size $n$ has the same expected cost $E(n)$.

> [!question] 2. Discrimination  
> Classify each algorithm as deterministic, Las Vegas, or Monte Carlo, and say which guarantee (answer or time) is random if any. (a) Probe random indices until an `a` is found. (b) Probe at most 20 random indices, else return $-1$. (c) Pivot is the median of the first, middle, and last elements.
>
> > [!check]- Answer & Why  
> > (a) **Las Vegas:** answer always correct, time random. (b) **Monte Carlo:** time capped at 20 probes, the answer $-1$ can be wrong. (c) **Deterministic:** the pivot is a fixed function of the input, so nothing is random, and an adversary can construct inputs that defeat it.

> [!question] 3. Novel transfer  
> A Monte Carlo algorithm fails with probability at most $1/3$ per independent run, and a returned answer is always right. How many independent runs push the failure probability to at most $10^{-6}$? What goes wrong if all runs reuse the same coins?
>
> > [!check]- Answer & Why  
> > Need $(1/3)^k \le 10^{-6}$, so $k \ge 6 / \log_{10} 3 \approx 6 / 0.477 \approx 12.6$, giving $k = 13$. Check: $3^{13} = 1{,}594{,}323 \ge 10^6$, but $3^{12} = 531{,}441 < 10^6$. With identical coins every run repeats the same outcome, so the failure probability stays $1/3$ and independence (the reason probabilities multiply) is lost.

> [!question] 4. Spiral link (ch05.it03 and ch00.it16)  
> For $n = 5$ with a uniform random pivot, which pivot ranks produce the most unbalanced split, and with what probability? What is the expected size of the left part?
>
> > [!check]- Answer & Why  
> > Ranks $1$ and $5$ give sizes $(0, 4)$ and $(4, 0)$, so the probability is $2/5$. The left size $k - 1$ takes values $0, 1, 2, 3, 4$ each with probability $1/5$, so its expectation (probability-weighted average) is $(0 + 1 + 2 + 3 + 4)/5 = 2$. The expected split is balanced even though a single bad split is possible.

### Retention Anchors

- **Primitive:** $T(x, r)$ is a random variable over coins $r$ for each *fixed* input $x$. The guarantee is $\max_x \mathbb{E}_r[T(x, r)]$: maximum outside, expectation inside.
- **Causal edge:** uniform pivot position $\Rightarrow$ uniform pivot rank for *every* arrangement $\Rightarrow$ the recurrence depends only on $n$ $\Rightarrow$ the same expected bound for every input.
- **Causal edge:** independent runs $\Rightarrow$ failure probabilities multiply $\Rightarrow$ $k \ge \log(1/\delta)/\log(1/p)$ runs reach target $\delta$.
- **Classification:** Las Vegas = answer always right, time random. Monte Carlo = time fixed, answer may fail with bounded probability.
- **Refuted:** "Expectation over coins is average-case analysis" (the sample space is the coins, not the inputs). "Randomized means probably correct" (quicksort's output is always sorted).
- **Pitfall:** a "random-looking" choice computed from the input is deterministic. Coins must be independent of the input.
