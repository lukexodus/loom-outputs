## Chapter 1 Synthesis: Problems, Algorithms, and Cost

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Problem: precondition + postcondition"] -->|"legal inputs are"| I["Instances"]
    P -->|"can be solved by many"| A["Algorithms"]
    A -->|"can be written as many"| G["Programs"]
    I -->|"each has a"| N["Input size n"]
    M["Cost model: fixed menu of primitive steps"] --> C["Cost C(I) of one instance"]
    A -->|"determines which steps run"| C
    I -->|"is the data the steps run on"| C
    L["Loop counting: multiply or sum"] -->|"computes"| C
    N -->|"group instances of equal size"| S["Costs for size n"]
    C --> S
    S -->|"smallest"| B["Best case B(n)"]
    S -->|"largest"| W["Worst case W(n)"]
    S -->|"weighted by probability"| AV["Average case A(n)"]
    D["Input distribution"] -->|"required for"| AV
    W -->|"times seconds per step"| T["Can it be too slow?"]
```

The chapter in one line: **a problem says what counts as correct, an algorithm says how to get there, and a cost model says how much work that takes as inputs grow.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Problem** vs **algorithm** | stating what must be true of inputs and outputs | describing the steps taken | The specification forbids other correct methods. |
| **Algorithm** vs **program** | reasoning about the procedure in any language | talking about code in one language | A language detail is treated as part of the method. |
| **Problem** vs **instance** | describing all legal inputs | tracing one concrete input | One successful test is taken as proof of correctness. |
| **Value** $N$ vs **size** $b$ | saying how large a number is | saying how much is needed to write it | A loop running $N$ times looks cheap, but it is exponential in $b$. |
| **$T(n)$** vs **seconds** | comparing algorithms | predicting time on a particular machine | A faster computer is mistaken for a better algorithm. |
| **Multiply** vs **sum** | the inner count is the same every pass | the inner count changes with the outer variable | You overcount or undercount nested loops. |
| **Floor** vs **ceiling** of a logarithm | halving with `while n > 1` | doubling from 1 with `while i < n` | Off by one when $n$ is not a power of 2. |
| **Worst** vs **average** | you need a guarantee | you know the distribution and want typical cost | A good average hides an input that is too slow. |
| **Best case** vs **small input** | $n$ is fixed and the instance is favorable | $n$ itself is small | "Best case is $n = 1$" says nothing about large inputs. |

One refinement on preconditions: they rule out inputs with no correct output, but they can rule out other inputs too. "Search a *sorted* array" excludes unsorted arrays by choice, even though a search answer still exists for them.

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] 1. The repeated badge
>
> 
>
```python
def has_duplicate(a):
    n = len(a)
    for i in range(n):
        for j in range(i + 1, n):
            if a[i] == a[j]:
                return True
    return False
```
>
> (a) Write a precondition and postcondition for the problem this solves.  
> (b) Counting only `a[i] == a[j]` comparisons, find $B(n)$ and $W(n)$ for $n \ge 2$.  
> (c) Does the worst case happen only when there is no duplicate?

> [!check]- Answer & Why  
> **(a)** Precondition: `a` is a finite array of values that can be compared for equality (it may be empty). Postcondition: the result is `True` if two *different positions* hold equal values, and `False` otherwise. Neither mentions loops, so a sorting-based method could satisfy the same specification.
>
> **(b)** $B(n) = 1$, when `a[0] == a[1]`. In the worst case the inner counts are $n-1, n-2, \dots, 0$, so we **sum**:
>
> $$
> W(n) = \frac{n(n-1)}{2}
> $$
>
> Check with $n = 4$: $3 + 2 + 1 = 6$.
>
> **(c)** No. If the only equal pair is in the last two positions, it is found on the very last comparison, so the cost is also $\frac{n(n-1)}{2}$. The worst case describes a cost, and several kinds of instance can reach it.

> [!question] 2. Two ways to use up a number  
> Both functions receive a whole number $N \ge 1$.
>
> 
>
```python
def halve(N):
    while N > 1:
        N = N // 2

def count_down(N):
    while N > 0:
        N = N - 1
```
>
> Count loop iterations for $N = 1024$. Then describe each count using the number of bits $b$.

> [!check]- Answer & Why  
> $1024$ needs $b = \lfloor \log_2 1024 \rfloor + 1 = 11$ bits.
>
> - `halve` runs $\lfloor \log_2 N \rfloor = 10$ times, which is $b - 1$. This grows **linearly** in the input size.
> - `count_down` runs $N = 1024$ times. A $b$-bit number is at least $2^{b-1}$, so this grows **exponentially** in the input size.
>
> Both are single `while` loops that look alike. What differs is how the variable changes. (We count iterations only. For very large numbers, one arithmetic operation would no longer be a fair single step.)

> [!question] 3. Same ingredients, different cost  
> Count the calls to `work()` for $n = 8$, then give a general formula for each ($n \ge 1$).
>
> 
>
```python
# Loop X
for i in range(n):
    j = 1
    while j < n:
        work()
        j = j * 2

# Loop Y
i = 1
while i < n:
    for j in range(i):
        work()
    i = i * 2
```

> [!check]- Answer & Why  
> **Loop X:** the inner loop runs $\lceil \log_2 n \rceil$ times on every pass, whatever `i` is, so we **multiply**: $n \lceil \log_2 n \rceil$. For $n = 8$ that is $8 \cdot 3 = 24$.
>
> **Loop Y:** the inner count *is* the outer variable, so we **sum** $1 + 2 + 4 + \dots$ over the values below $n$. With $k = \lceil \log_2 n \rceil$ outer passes, the total is $2^k - 1$. For $n = 8$ that is $1 + 2 + 4 = 7$.
>
> Both contain a doubling loop and a counting loop. Which one is inside, and what its bound depends on, changes the result from $n \log n$ growth to less than $2n$.

> [!question] 4. "On average we're fine"  
> Linear search runs on 9 items and may make at most 8 comparisons before a deadline. The target is present half the time (all positions equally likely) and absent the other half. A teammate computes the average and declares the search safe. Are they right?

> [!check]- Answer & Why  
> A present target costs $\frac{9+1}{2} = 5$ on average. An absent target costs $9$. So
>
> $$
> A(9) = 0.5 \cdot 5 + 0.5 \cdot 9 = 7
> $$
>
> The average is under 8, but $W(9) = 9$, so the search is **not** guaranteed to meet the deadline. A deadline that applies to every run is a worst-case question.
>
> The specification also has to say what to return when the target is absent, such as $-1$. Without that, the postcondition does not cover half of these runs.

### Novel Transfer Challenge

> [!question] The switch lock  
> A lock has $k$ on/off switches, and exactly one setting opens it. A robot tries settings in binary counting order, from all-off to all-on, and stops when the lock opens. Assume that setting the switches and testing the lock counts as **one try**, and the robot makes 1,000 tries per second.
>
> 1. State the problem without describing the robot's method.
> 2. Find the best, worst, and average number of tries, assuming every setting is equally likely.
> 3. Estimate the worst-case time for $k = 10, 20, 30$.
> 4. The maker offers a robot that is 1,000 times faster. About how many more switches can it handle in the same worst-case time?
> 5. A survey shows 90% of owners leave the leftmost (highest) switch off, with settings equally likely within each half. Which of your answers to question 2 change?
> 6. A colleague objects: "One try is not really one primitive step." When is the colleague right?

> [!check]- Answer & Why  
> **1.** Precondition: a lock with $k$ switches, where exactly one setting opens it. Postcondition: the output is the setting that opens the lock. Counting order belongs to the algorithm, not the problem.
>
> **2.** There are $2^k$ settings, so $B = 1$, $W = 2^k$, and $A = \frac{2^k + 1}{2}$.
>
> **3.**
>
| $k$ | Worst-case tries | Time at 1,000 per second |
| --- | --- | --- |
| 10 | 1,024 | about 1 second |
| 20 | 1,048,576 | about 17.5 minutes |
| 30 | 1,073,741,824 | about 12.4 days |
>
> **4.** About **10 more**, because $2^{10} = 1024 \approx 1000$. Each extra switch doubles the worst case, so a large speedup buys only a small increase in $k$.
>
> **5.** Only the average changes. With $h = 2^{k-1}$ settings in each half:
>
> $$
> A = 0.9 \cdot \frac{h+1}{2} + 0.1 \cdot \left(h + \frac{h+1}{2}\right) = \frac{h+1}{2} + 0.1h
> $$
>
> For $k = 10$ this is about $308$ tries, down from $512.5$. Best and worst stay at $1$ and $1024$, since every setting is still possible.
>
> **6.** The colleague is right if the robot must move or check switches one at a time. The work per try then grows with $k$, so it cannot be charged as 1. Charging up to $k$ steps per try gives a worst case of at most $k \cdot 2^k$ steps. The assumption "one try = one step" must be stated, and the timing in question 3 depends on it.
