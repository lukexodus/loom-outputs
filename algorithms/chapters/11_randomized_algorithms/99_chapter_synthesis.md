## Chapter 11 Synthesis: Randomized Algorithms

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    C["Fresh coins r, independent of input x"]
    C --> T["For a fixed x, running time T(x, r) is random"]
    T --> G["Guarantee: max over x of expected T over r"]
    C --> U["Every pivot is uniform within its group"]
    U --> D["First pivot chosen from z_i..z_j decides that pair"]
    D --> P["Pr(z_i and z_j compared) = 2 / (j - i + 1)"]
    P --> L["Linearity: add over pairs, no independence needed"]
    L --> B["Expected comparisons at most 2n log2 n, for every input"]
    B --> G
    G --> LV["Las Vegas: answer always right, time random"]
    LV -->|"cap the running time"| MC["Monte Carlo: time bounded, may fail"]
    MC --> K["Independent reruns"]
    C --> K
    K --> F["All k runs fail with probability at most p^k"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Expectation over coins** vs **average over inputs** | The algorithm flips coins and you want a promise for *every* input | You assume a probability distribution on inputs | Claiming a guarantee for all inputs when it only holds for "typical" ones |
| **Expected cost** vs **worst case over coins** | You care about cost averaged over the coins, on the hardest input | You need a limit that no unlucky run can exceed | Reading $2n\log_2 n$ as a hard ceiling (quicksort can still take $\binom{n}{2}$ comparisons) |
| **Las Vegas** vs **Monte Carlo** | A wrong answer is unacceptable and running time may vary | A time limit is strict and a small failure chance is acceptable | Thinking "randomized" always means "might be wrong" |
| **Adding expectations** vs **multiplying probabilities** | You are totaling counts (dependence is fine) | You need several *independent* events to all happen | Demanding independence for linearity, or multiplying dependent probabilities |
| **Random coins** vs **random-looking rule** | The choice is drawn independently of the input | Never a substitute: a value computed from the input is deterministic | Using a probability proof where there is no randomness |
| **Sorted rank** vs **input position** | Analyzing which pairs quicksort compares | Describing where an element sits before sorting | Computing $2/(j-i+1)$ with array indices |

### Interleaved Practice Set

Assume all values being sorted are distinct.

> [!question] Problem 1: The clever shortcut  
> A programmer avoids a random number generator. For a group of size $m$, she picks the pivot at index (sum of the group's values) mod $m$, counting from 0. She says, "The index jumps around unpredictably, so quicksort still has expected cost at most $2n\log_2 n$ on every input." Which step of the proof no longer works?

> [!check]- Answer & Why  
> The step $\Pr[z_i, z_j \text{ compared}] = \dfrac{2}{j-i+1}$ fails.
>
> That step needs the first pivot from $\{z_i,\dots,z_j\}$ to be **equally likely** to be any of its members. Here the pivot is fully determined by the input. Run the same array twice and you get the same pivots, so each pair is compared with probability 0 or 1.
>
> With no coins, there is nothing to take an expectation over. She could study the average over random *inputs*, but that is a different claim and does not cover every input.

> [!question] Problem 2: Three pairs, one array  
> Randomized quicksort runs on $[40, 10, 70, 20, 60, 30, 50]$.
>
> 1. What is the probability that 20 and 60 are compared?
> 2. What about 10 and 20? And 10 and 70?
> 3. The first pivot turns out to be 40. Now what is the probability that 20 and 60 are compared?
> 4. Would your answer to part 1 change if the array arrived already sorted?

> [!check]- Answer & Why  
> Sorted order is $10, 20, 30, 40, 50, 60, 70$.
>
> 1. 20 and 60 have ranks 2 and 6, so the range has 5 members: $2/5$.
> 2. 10 and 20 are neighbors in sorted order: $2/2 = 1$. For 10 and 70: $2/7$.
> 3. **0.** The pivot 40 lies strictly between them, so they go to different groups and never meet. The $2/5$ was the probability *before* any coins were revealed.
> 4. **No.** The formula depends on sorted ranks, and the pivot is uniform for every arrangement.

> [!question] Problem 3: Hunting for a 1  
> An array of $n$ bits is promised to be exactly half 1s. You want the index of any 1.
>
> - **A:** Probe uniformly random indices until you see a 1.
> - **B:** Probe at most $k$ random indices, then report "not found".
>
> Classify A and B. What is A's expected number of probes? What $k$ makes B fail with probability at most $0.001$? What happens to A if the promise is false and there are no 1s?

> [!check]- Answer & Why  
> **A is Las Vegas:** any index it returns really holds a 1, but the number of probes is random. **B is Monte Carlo:** it makes at most $k$ probes but may fail.
>
> For A, let $E$ be the expected number of probes. You always make one, and with probability $1/2$ you start over: $E = 1 + \tfrac12 E$, so $E = 2$.
>
> For B, the probes are independent and each misses with probability $1/2$. We need $(1/2)^k \le 0.001$, so $k = 10$ (since $2^{10} = 1024$).
>
> With no 1s, **A never stops**. Its termination depends on the promise. B still stops after $k$ probes.

> [!question] Problem 4: The smallest element's workload  
> A classmate says: "Whether the minimum $z_1$ is compared with $z_2$ is linked to whether it is compared with $z_3$. The events are dependent, so we cannot add their probabilities to get an expectation."
>
> Correct the claim, then find the expected number of comparisons involving $z_1$ when $n = 4$.

> [!check]- Answer & Why  
> Linearity of expectation **does not require independence**. Write the count as $X_{12}+X_{13}+X_{14}$. Its expectation is the sum of the three expectations, however the indicators are linked.
>
> $$
> E = \frac22 + \frac23 + \frac24 = \frac{13}{6} \approx 2.17
> $$
>
> Independence would matter if you wanted the probability that $z_1$ is compared with *all* of them by multiplying. Also, $13/6$ is an average over coins. An unlucky run can still use 3 comparisons involving $z_1$.

### Novel Transfer Challenge

> [!question] Nuts and bolts on a deadline  
> You have $n$ bolts of distinct sizes and $n$ matching nuts, all mixed up. You can only try a **nut against a bolt**, which tells you "too small", "too big", or "fits". You cannot compare two nuts or two bolts.
>
> 1. Design a randomized method that matches every pair.
> 2. Bound its expected number of tries, for any initial arrangement.
> 3. A robot has a hard limit on tries, and you want it to fail with probability at most $0.001$. It must never report a wrong match. What do you do?
>
> You may use this fact: a nonnegative random cost exceeds 4 times its expected value with probability at most $1/4$.

> [!check]- Answer & Why  
> **1. Method.** Pick a uniformly random bolt. Try it on every nut in the group, which finds its matching nut and splits the other nuts into smaller and larger. Then try that matching nut on the other bolts to split them the same way. Recurse on the smaller side and the larger side.
>
> **2. Expected cost.** A group of size $m$ uses at most $m + (m-1) = 2(m-1) + 1$ tries. Quicksort uses $m-1$ comparisons on such a group, and the group sizes here have the same distribution because the pivot rank is uniform. There are at most $n$ groups, one per matched pair. So
>
> $$
> E[\text{tries}] \le 2\,E[C] + n \le 4n\log_2 n + n.
> $$
>
> This holds for every arrangement, because the randomness comes from your choice of bolt.
>
> **3. Deadline.** Let $M = 4n\log_2 n + n$. Run the method with a budget of $4M$ tries. If it has not finished, stop and restart with **fresh coins**. Each attempt fails with probability at most $1/4$. After $k$ attempts, failure is at most $(1/4)^k$, and $4^5 = 1024$, so $k = 5$ is enough.
>
> The hard limit is $20M$ tries, which is still $O(n\log n)$. The method is now Monte Carlo: it may report "gave up", but every match it reports was confirmed by a "fits", so it is never wrong.
>
> **The synthesis:** pivot analysis gives the expected cost, the cap turns a Las Vegas method into a Monte Carlo one, and independent restarts shrink the failure probability.
