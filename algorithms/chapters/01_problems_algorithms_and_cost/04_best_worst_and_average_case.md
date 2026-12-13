## Best, worst, and average case

### Advance Organizer

In the last unit you counted steps in loops and got a cost function $T(n)$. That works when every input of size $n$ makes the loop do the same work. Many algorithms can **stop early**, so two inputs of the same size can cost very different amounts.

This unit answers one question: **when one size $n$ has many costs, which number do you report?**

Two refreshers:

- **Counting steps in loops:** choose what costs one step, then add up how many times each such step runs.
- **Random variables and expectation:** a random variable attaches a number to each outcome, and its expected value is the probability-weighted average of those numbers.

Our running example is **linear search**: check the array elements one at a time, from the front, until you find the target.

```python
def linear_search(A, x):
    i = 0                    # 1 step
    while i < len(A):        # 1 step each time it is tested
        if A[i] == x:        # 1 step each time (a "comparison")
            return i         # 1 step
        i = i + 1            # 1 step
    return -1                # 1 step: x is not in A
```

An **instance** is one particular input, here a specific array `A` together with a specific target `x`. The **input size** $n$ is the length of `A`.

> [!question] Entry Prediction  
> `A` has 1,000 elements.
>
> 1. How many times does `A[i] == x` run?
> 2. A colleague asks, "Can this search be too slow?" Which number would you give them?
>
> Write both answers down before continuing.

> [!check]- Answer & Why
>
> 1. There is no single answer. It can be anything from 1 to 1,000, because the count depends on where `x` is, or whether it is there at all.
> 2. Give 1,000. The question asks whether *any* allowed input could cost too much, so you need the largest count.
>
> If you answered "500", you silently assumed something about where `x` tends to be. The length of the array does not tell you that.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: five face-down cards

Five cards lie face down in the order `7, 2, 9, 4, 1`. You flip them from the left until you see your target. Every search below has $n = 5$.

| Target | Position $p$ (counting from 1) | Comparisons | Total steps |
| --- | --- | --- | --- |
| 7 | 1 | 1 | 4 |
| 2 | 2 | 2 | 7 |
| 9 | 3 | 3 | 10 |
| 4 | 4 | 4 | 13 |
| 1 | 5 | 5 | 16 |
| 8 | absent | 5 | 18 |

The size never changed, but the cost did. **Cost depends on the instance, not only on $n$.**

#### Representational: one bar per kind of instance

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img" font-family="sans-serif">  
<title>Comparisons per instance, n = 5 (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="320" fill="`#ffffff`" />  
<text x="20" y="24" font-size="15" font-weight="bold" fill="`#111111`">Comparisons per instance, n = 5 (svg_diagram)</text>  
<g fill="`#7da7d9`">  
<rect x="70" y="220" width="50" height="40" />  
<rect x="145" y="180" width="50" height="80" />  
<rect x="220" y="140" width="50" height="120" />  
<rect x="295" y="100" width="50" height="160" />  
<rect x="370" y="60" width="50" height="200" />  
</g>  
<rect x="445" y="60" width="50" height="200" fill="`#e8a066`" />  
<line x1="55" y1="260" x2="510" y2="260" stroke="`#111111`" />  
<line x1="55" y1="60" x2="510" y2="60" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="55" y1="140" x2="510" y2="140" stroke="`#6c3483`" stroke-width="2" stroke-dasharray="2 4" />  
<line x1="55" y1="220" x2="510" y2="220" stroke="`#1e8449`" stroke-width="2" stroke-dasharray="7 4" />  
<g font-size="13" fill="`#111111`">  
<text x="518" y="64">worst = 5</text>  
<text x="518" y="144">average* = 3</text>  
<text x="518" y="224">best = 1</text>  
<g text-anchor="middle">  
<text x="95" y="278">find 7</text>  
<text x="170" y="278">find 2</text>  
<text x="245" y="278">find 9</text>  
<text x="320" y="278">find 4</text>  
<text x="395" y="278">find 1</text>  
<text x="470" y="278">find 8</text>  
<text x="470" y="293">(absent)</text>  
</g>  
<text x="20" y="312">*Assumes the target is present, with each of the 5 positions equally likely.</text>  
</g>  
</svg>

The worst case is the tallest bar and the best case is the shortest. The average depends on **how often each bar happens**, which the picture alone cannot tell you.

#### Abstract: three summaries of many costs

Let $\mathcal{I}_n$ be the set of all instances of size $n$, and let $C(I)$ be the cost of running the algorithm on instance $I$. "max" means the largest value and "min" the smallest.

$$
W(n) = \max_{I \in \mathcal{I}_n} C(I) \qquad \text{(worst case)}
$$

$$
B(n) = \min_{I \in \mathcal{I}_n} C(I) \qquad \text{(best case)}
$$

$$
A(n) = E[C] = \sum_{c} c \cdot \Pr(C = c) \qquad \text{(average case)}
$$

In the last formula, $c$ runs over the possible cost values. The probabilities come from an **input distribution**: a statement of how likely each kind of instance is.

```mermaid
flowchart TD
  I["All instances of size n"] --> C["One cost C(I) for each instance"]
  C --> W["Worst W(n): largest cost"]
  C --> B["Best B(n): smallest cost"]
  C --> A["Average A(n): probability-weighted cost"]
  D["Input distribution: an assumption you must state"] --> A
```

#### Worked Example: all three for linear search ($n \ge 1$)

**Step 1. Express the cost of one instance.** *Why:* you cannot take a max or an average until you know what varies. Here it is the position of `x`.

Suppose `x` is first found at position $p$. The code runs `i = 0` once, the loop test $p$ times, the comparison $p$ times, the increment $p-1$ times, and `return i` once:

$$
1 + p + p + (p-1) + 1 = 3p + 1 \text{ steps}, \quad p \text{ comparisons}
$$

If `x` is absent, the loop test runs $n+1$ times (the last test fails):

$$
1 + (n+1) + n + n + 1 = 3n + 3 \text{ steps}, \quad n \text{ comparisons}
$$

**Step 2. Best case.** *Why this way:* make the loop stop as soon as possible **without changing $n$**. Put `x` first: $B(n) = 1$ comparison, or 4 steps.

**Step 3. Worst case.** *Why two parts:* a maximum must be both never exceeded and actually reached.

- **Never exceeded:** `i` starts at 0, rises by 1, and the loop stops by $i = n$. So *every* instance makes at most $n$ comparisons.
- **Reached:** an absent target makes exactly $n$ comparisons.

So $W(n) = n$ comparisons. In total steps, $W(n) = 3n+3$, since $3p+1 \le 3n+1 < 3n+3$.

**Step 4. Average case.** *Why an assumption comes first:* expectation needs probabilities, and the code supplies none. The algorithm does nothing random. The uncertainty is about **which input arrives**.

**Assume** the elements are distinct, `x` is present, and each position has probability $1/n$. Then, pairing terms in the arithmetic series:

$$
A(n) = \sum_{p=1}^{n} p \cdot \frac{1}{n} = \frac{1}{n} \cdot \frac{n(n+1)}{2} = \frac{n+1}{2} \text{ comparisons}
$$

By linearity of expectation, the average step count is $3 \cdot \frac{n+1}{2} + 1 = \frac{3n+5}{2}$.

#### Faded Example: the target is sometimes missing

> [!question] Fill the blanks  
> **New assumption:** `x` is present with probability $q$ (each position equally likely), and absent with probability $1-q$. Count comparisons.
>
> 1. Probability that `x` is at one particular position $p$: ______
> 2. Cost when absent: ______
> 3. $A(n) = \sum_{p=1}^{n} p \cdot$ ______ $+$ ______ $\cdot (1-q)$
> 4. Simplified: $A(n) =$ ______
> 5. Check your formula at $q = 1$ and $q = 0$.

> [!check]- Answer & Why
>
> 1. $q/n$, because "present" (probability $q$) is shared equally among $n$ positions.
> 2. $n$, because every element must be checked.
> 3. $A(n) = \sum_{p=1}^{n} p \cdot \frac{q}{n} + n(1-q)$
> 4. $A(n) = q\,\dfrac{n+1}{2} + (1-q)\,n$
> 5. At $q=1$ you get $\frac{n+1}{2}$, matching the worked example. At $q=0$ you get $n$, because every search fails.
>
> **Why it matters:** same code and same $n$, but a different assumption gives a different average. $B(n)$ and $W(n)$ did not move.

### First-Principles Mechanism & Misconceptions

#### Why the costs differ

The `return i` inside the loop lets **the data decide when the loop ends**. If the number of iterations is controlled only by $n$, all instances of that size cost the same.

#### What "worst case" promises

Saying $W(n) = M$ makes two claims:

$$
\forall I \in \mathcal{I}_n:\; C(I) \le M \qquad \text{and} \qquad \exists I \in \mathcal{I}_n:\; C(I) = M
$$

The first is the **guarantee**. The second says the guarantee is not padded: claiming "at most $2n$ comparisons" is true, but $2n$ is not the worst case because no instance reaches it.

#### Boundary conditions

- **Fix $n$ first.** "The best case is an empty array" is wrong, because it changes the size instead of choosing among instances of size $n$.
- **$n = 1$:** there is at most one comparison to make, so $B = A = W = 1$.
- **Order of the three:** $B(n) \le A(n) \le W(n)$ under any distribution, because a weighted average of numbers lies between the smallest and largest of them.
- **What you count matters:** a last-position hit and a miss tie at $n$ comparisons, but take $3n+1$ and $3n+3$ total steps.

#### Misconception 1

> [!question] Predict  
> [Inference] A tempting belief: "The worst case is a rare, unlucky input, so I can mostly ignore it."
>
> A program checks whether a new username is already taken by searching the list of existing names. Most requested names are new. How often does the worst case occur?

> [!check]- Answer & Why  
> **Refute:** most of the time. A new name is absent from the list, so the search makes all $n$ comparisons.
>
> **Repair:** the definition of $W(n)$ contains **no probabilities**. A worst-case instance may be rare or common. $W(n)$ is a guarantee that covers every instance of size $n$, whichever ones actually arrive.

#### Misconception 2

> [!question] Predict  
> [Inference] A tempting belief: "The average case is just the average. For linear search it is $(n+1)/2$, halfway between best and worst."
>
> Take $n = 4$ with `x` always present. The probabilities of positions 1 to 4 are $0.7, 0.1, 0.1, 0.1$. What is the average number of comparisons?

> [!check]- Answer & Why
>
> $$
> A(4) = 1(0.7) + 2(0.1) + 3(0.1) + 4(0.1) = 1.6
> $$
>
> **Refute:** halfway would be $2.5$. Reverse the probabilities to $0.1, 0.1, 0.1, 0.7$ and the average becomes $3.4$.
>
> **Repair:** an average is defined only **relative to a distribution**. $(n+1)/2$ is correct for the "present, equally likely positions" model. That it equals $(B+W)/2$ is a feature of that model's symmetry, not a general rule.

#### Which number answers "can this be too slow?"

Take $n = 1{,}000{,}000$, a deadline of 8 ms, and an **assumed** (not measured) time of 10 ns per comparison, ignoring other work.

| Summary | Comparisons | Time | What it tells you |
| --- | --- | --- | --- |
| Best | 1 | 10 ns | Some input is this fast |
| Average (present, uniform) | 500,000.5 | about 5 ms | Long-run typical cost under that model |
| Worst | 1,000,000 | 10 ms | **Some input misses the deadline** |

The average is under 8 ms, yet every target beyond position 800,000 is too slow. Under the uniform model that is 20% of successful searches. To answer "can this be too slow?", use the **worst case**.

### Contrasting Cases

All counts below are for arrays of size $n \ge 1$.

| Task | Stops early? | Best | Worst | An instance that is worst |
| --- | --- | --- | --- | --- |
| Find `x`, stop at first match (comparisons) | Yes | $1$ | $n$ | `x` absent |
| Check all values are non-negative, stop at first negative (sign checks) | Yes | $1$ | $n$ | All data is valid |
| Add up all elements (additions) | No | $n$ | $n$ | Every instance |
| Count how many elements equal `x` (comparisons) | No | $n$ | $n$ | Every instance |

- **Rows 1 and 2:** same shape. In row 2 the worst case is the *healthy* input, which may well be the usual one.
- **Rows 1 and 4:** both involve looking for `x`. Only row 1 can stop, so only row 1 has a cost that varies.
- **Rows 3 and 4:** $B = W$, so the average also equals $n$ under **every** distribution. No assumption is needed here because there is nothing to average over.

**Non-example:** "Searching `[4, 8, 1]` for `8` takes 2 comparisons." This is $C(I)$ for one instance. It is not a best, worst, or average case.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why do you need two separate arguments to show that the worst case of linear search is $n$ comparisons? Give both.

> [!check]- Answer & Why
>
> - **For all instances:** `i` goes from 0 upward by 1 and the loop stops by $n$, so no instance exceeds $n$ comparisons.
> - **There exists an instance:** an absent target uses exactly $n$.
>
> The first alone would also allow a loose number such as $2n$. The second alone leaves open that some other instance costs more.

> [!question] 2. Discrimination  
> Label each statement as worst, best, average, or not a valid case claim.
>
> - (a) "No array of length $n$ forces more than $n$ comparisons, and some array forces exactly $n$."
> - (b) "It is fastest when the array is empty."
> - (c) "It typically takes about $n/2$ comparisons."
> - (d) "With the target present and each position equally likely, it takes $(n+1)/2$."

> [!check]- Answer & Why
>
> - (a) **Worst case.** It has both the guarantee and the instance that reaches it.
> - (b) **Not valid.** It changes $n$. Best case compares instances of the same size.
> - (c) **Not valid as stated.** "Typically" needs a distribution, and none is given.
> - (d) **Average case.** The assumption is stated.

> [!question] 3. Novel transfer  
> Find the best and worst number of element comparisons for $n \ge 2$, and name an instance for each.
>
> 
>
```python
def has_duplicate(A):
    n = len(A)
    for i in range(n):
        for j in range(i + 1, n):
            if A[i] == A[j]:
                return True
    return False
```

> [!check]- Answer & Why  
> **Best:** $1$ comparison, when `A[0] == A[1]`. At least one comparison is unavoidable for $n \ge 2$.
>
> **Worst, never exceeded:** each pair $i < j$ is compared at most once, so the count is at most
>
> $$
> \sum_{i=0}^{n-1} (n-1-i) = \frac{n(n-1)}{2}
> $$
>
> **Worst, reached:** when all elements are distinct, the function never returns early and compares every pair.
>
> **Why it matters:** "no duplicates" may be the normal input, and it is the most expensive one.

> [!question] 4. Spiral link: indicators and linearity  
> Assume `x` is present with each position equally likely. Let $X_j = 1$ if linear search makes a $j$-th comparison, and $0$ otherwise. Derive $A(n)$ using these indicator variables.

> [!check]- Answer & Why  
> A $j$-th comparison happens exactly when the position of `x` is at least $j$:
>
> $$
> \Pr(X_j = 1) = \frac{n-j+1}{n}
> $$
>
> The number of comparisons is $X_1 + \cdots + X_n$. By linearity of expectation:
>
> $$
> A(n) = \sum_{j=1}^{n} \frac{n-j+1}{n} = \frac{1}{n} \sum_{k=1}^{n} k = \frac{n+1}{2}
> $$
>
> **Why it works:** linearity does not require independence. These indicators are clearly dependent, since comparison 3 can happen only if comparison 2 did.

### Retention Anchors

**Primitives**

- $C(I)$: the cost of one instance.
- $W(n)$: the largest cost among instances of size $n$.
- $B(n)$: the smallest cost among instances of size $n$.
- $A(n)$: the expected cost under a stated input distribution.

**Causal edges**

- Data-dependent early exit → instances of the same size can have different costs.
- Different costs → you must say which summary you mean.
- A change of distribution → $A(n)$ can change, while $B(n)$ and $W(n)$ stay put (for the same set of allowed instances).
- "Can this be too slow?" → check $W(n)$ against the limit.

**For linear search, in comparisons ($n \ge 1$)**

- $B(n) = 1$
- $W(n) = n$
- $A(n) = \frac{n+1}{2}$, for a present target with equally likely positions

**Refuted**

- ✗ "Worst case means rare." ✓ It is a guarantee over all instances, however often each occurs.
- ✗ "Average needs no assumption." ✓ No distribution, no average.
- ✗ "Best case means smallest $n$." ✓ $n$ is fixed and the instance varies.
