## Chapter 4 Synthesis: Recursion and Recurrences

This chapter follows one question through a chain of tools. Is this recursive code correct? How much work does it do? What formula describes that work? Is the bound you guessed actually true? The map below shows how the units feed into each other.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Recursive code"] --> B["Correctness by induction: base case, valid and smaller calls"]
  B --> B2["Strong induction when the size jumps by more than 1"]
  A --> C["Five questions: size, calls that run, call sizes, local work, base case"]
  B -. "same calls: valid and smaller" .-> C
  C --> D["Recurrence T(n) = calls + local work"]
  D --> E["Unrolling: pattern, depth, sum, small-n check"]
  D --> F["Recursion tree: one row per level, row cost"]
  F --> G["Ratio r = a / b^d between rows"]
  G --> H["Master pattern: r<1 root, r=1 every level, r>1 leaves"]
  D --> I["Beyond the template: n-c steps, unequal fractions, many n-c calls"]
  E --> J["A guessed bound"]
  F --> J
  H --> J
  I --> J
  J --> K["Substitution: same c every time, strengthen if a small leftover"]
  K --> L["Verified Big-O or Theta bound"]
  H --> L
```

**How to read it.** The top row of the map is about *what the code does*: it is correct and it has a cost equation. The middle is about *finding* a solution (unroll, tree, master pattern). The bottom is about *proving* it. A tree or unrolling gives you a guess, and substitution turns the guess into a proof.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | What goes wrong if you mix them |
| --- | --- | --- | --- |
| **Valid** vs **smaller** (correctness) | Valid: the argument still meets the precondition, so the contract applies. | Smaller: the size strictly drops, so the chain of calls must end. | `n-2` is smaller but can leave the precondition (for example $n=1 \to -1$). You need both. |
| **Simple** vs **strong induction** | Simple: the call is on exactly $n-1$. | Strong: the call is on something like $\lfloor n/2 \rfloor$, so you need $P(m)$ for all $m<n$. | Using only $P(n-1)$ for a halving call leaves a gap in the proof. |
| **$a$** vs **$b$** | $a$ is the number of calls that run. | $b$ is the divisor in each call's size $n/b$. | Reading $2T(n/3)$ as three calls, or as a halving. |
| Calls **in the text** vs calls **that run** | Count calls on the path actually taken. | An `if/else` with a call in each branch runs only one. | Pricing $T(n/2)+T(n/2)$ when only one branch runs gives the wrong $a$. |
| **Unrolling** vs **tree** vs **substitution** vs **master pattern** | Unrolling: one call per level, such as $T(n-1)$ or $T(n/2)$. Tree: several calls, to see the shape. | Master pattern: clean $aT(n/b)+\Theta(n^d)$. Substitution: you already have a guess to prove. | The master pattern on an unequal split or a subtraction. A table fit or a tree picture used as a proof. |
| **Dividing** vs **subtracting** | Dividing ($n/b$): depth about $\log_b n$. | Subtracting ($n-c$): depth about $n/c$. | Writing $\log n$ levels for $T(n-1)$ and getting $\log n$ instead of $n$. |
| Row ratio $r<1$ vs $r=1$ vs $r>1$ | $r<1$: root dominates, $\Theta(n^d)$. $r=1$: all rows equal, $\Theta(n^d \log n)$. | $r>1$: leaves dominate, $\Theta(n^{\log_b a})$. | Assuming "$n \log n$" every time, or "leaves $= n$" when it is $a^{\log_b n}$. |
| Sizes **add to $n$** vs **cost is $n$** | Sizes add to $n$: each full level has total size $n$. | Cost per level also depends on the local work $f$. | Treating "total size $n$" as "total cost $n$". |
| **Recurrence** vs **its solution** | The recurrence is the equation, derived from the code. | The solution is the closed form or $\Theta$ bound. | Stopping after writing $T(n)=\dots$ and calling it the running time. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: From code to bound (units: deriving, tree, regimes).**  
> Consider this function (precondition: integer $n \ge 1$):
>
> 
>
```python
def work(n):
    if n == 1:
        return 1
    total = 0
    for i in range(n):        # runs n times
        total += i
    return work(n // 2) + work(n // 2) + total
```
>
> (a) Write the recurrence and find its $\Theta$ bound.  
> (b) Now suppose the last line were `if n % 2 == 0: return work(n // 2) + total` / `else: return work(n // 2) + total + 1`. What changes?

> [!check]- Answer & Why  
> **(a)** Run the five questions. The size is $n$. Two calls run (both execute). Each call has size $n/2$. The local work is the loop, which is $n$. The base case is $T(1)=\Theta(1)$. So
>
> $$
> T(n) = 2\,T(n/2) + n, \qquad T(1) = 1.
> $$
>
> Here $a=2$, $b=2$, $d=1$, so $r = a/b^d = 2/2 = 1$. In the tree, row $i$ has $2^i$ nodes, each with local work $n/2^i$, so every row costs $n$. There are $\log_2 n + 1$ rows. Equal rows mean cost is row cost times the number of rows: $\Theta(n \log n)$.  
> **(b)** Now only one branch runs per call, so $a=1$ (the text contains two calls, but only one executes). The recurrence is $T(n)=T(n/2)+n$, so $r = 1/2^1 = 1/2 < 1$. The rows shrink and the root dominates: $\Theta(n)$. The trap here is counting calls in the source instead of calls that run.

> [!question]  
> **Problem 2: Correct but is it terminating? (units: correctness, deriving, unrolling).**  
> Precondition: $n \ge 0$ is an integer.
>
> 
>
```python
def skip_sum(n):
    if n == 0:
        return 0
    return n + skip_sum(n - 2)
```
>
> (a) Is every call valid and smaller? What happens for $n=3$?  
> (b) Fix the code with the smallest change.  
> (c) For the fixed code, write the cost recurrence and solve it by unrolling.

> [!check]- Answer & Why  
> **(a)** Every call is *smaller*, but not always *valid*. For $n=3$ the chain is $3 \to 1 \to -1 \to -3 \dots$. It skips over the base case $0$ and leaves the precondition $n \ge 0$, so the hypothesis cannot be used on the call with $-1$. Odd inputs never reach a base case, so the base cases do not cover every way a chain can end.  
> **(b)** Add a second base case for the other parity: `if n == 1: return 1` (or combine as `if n <= 1: return n`). Now every chain ends at $0$ or $1$, and since $n \ge 2$ gives $n-2 \ge 0$, every call stays valid.  
> **(c)** Each call does constant local work and makes one call on $n-2$: $T(n) = T(n-2) + c$, with $T(0)=T(1)=\Theta(1)$.  
> Unroll: $T(n) = T(n-2) + c = T(n-4) + 2c = \dots = T(n-2k) + kc$.  
> The $k$-th form is proven by a quick induction on $k$. Reaching the base size needs $n - 2k \le 1$, so $k \approx n/2$. The sum is about $(n/2)\,c$ plus the base term, so $T(n)=\Theta(n)$. The depth is about $n/2$, **not** $\log n$, because the size shrinks by subtraction.

> [!question]  
> **Problem 3: Tree first, then proof (units: tree regimes, substitution).**  
> Take $T(n) = 2T(n/2) + 1$ with $T(1)=1$, with $n$ a power of 2.  
> (a) Use the tree to predict the growth rate.  
> (b) Try to prove $T(n) \le c\,n$ by substitution. What happens?  
> (c) Repair the proof and choose the constants.

> [!check]- Answer & Why  
> **(a)** Here $a=2$, $b=2$, $d=0$ (constant local work), so $r = 2/2^0 = 2 > 1$. The rows grow and the leaves dominate: $\Theta(n^{\log_2 2}) = \Theta(n)$. So $O(n)$ is a good guess.  
> **(b)** Assume $T(n/2) \le c\,n/2$. Then $T(n) \le 2(c\,n/2) + 1 = c\,n + 1$. That is *not* $\le c\,n$. The step ends at the wrong form with a leftover of $+1$. Since the tree says the guess is right, this is not evidence that the bound is false. Do not write "$(c+1)n$, which is $O(n)$": that is constant drift.  
> **(c)** Strengthen by subtracting a lower-order term of the same size as the leftover. Claim $T(n) \le c\,n - d$.  
> Step: $2(c\,n/2 - d) + 1 = c\,n - 2d + 1 \le c\,n - d$ exactly when $d \ge 1$.  
> Base case ($n=1$): $T(1)=1 \le c - d$ needs $c \ge d+1$.  
> Choose once: $d=1$, $c=2$. Then $T(n) \le 2n-1$ for all $n \ge 1$ (powers of 2). Check: $T(2)=3$ and $T(4)=7$ both meet the bound exactly. So $T(n)=O(n)$, with the same $c$ and $d$ throughout.

> [!question]  
> **Problem 4: Pick the tool (units: master pattern, beyond the template).**  
> For each recurrence, say which tool you would reach for and give the $\Theta$ bound ($T(1)=1$):  
> (a) $T(n) = 4T(n/2) + n$  
> (b) $T(n) = T(n-1) + n$  
> (c) $T(n) = T(n/3) + T(2n/3) + n$

> [!check]- Answer & Why  
> **(a)** This is a clean template: $a=4$, $b=2$, $d=1$, and $r = 4/2 = 2 > 1$. The leaves dominate: $\Theta(n^{\log_2 4}) = \Theta(n^2)$.  
> **(b)** The size shrinks by subtraction, so the master pattern does not apply. Unroll into a sum: $n + (n-1) + (n-2) + \dots + 1 = n(n+1)/2 = \Theta(n^2)$. The depth is $n$, not $\log n$.  
> **(c)** The two calls have different fractions, so the template does not apply. The fractions add to $1$, so every *full* level has total size $n$ and local cost $n$ (but only if the level is full). The shortest path ($n \to n/3 \to \dots$) has about $\log_3 n$ levels, so the tree is certainly full that far: $\Omega(n \log n)$. The longest path ($n \to 2n/3 \to \dots$) has about $\log_{3/2} n$ levels, after which the tree has certainly ended: $O(n \log n)$. Both depths are $\Theta(\log n)$ (different log bases differ by a constant), so the bounds match and $T(n)=\Theta(n \log n)$.

### Novel Transfer Challenge

> [!question]  
> A puzzle solver moves a stack of $n$ discs from peg A to peg C using peg B as a helper. The recursive rule is:
>
> 
>
```python
def move(n, src, dst, helper):   # precondition: n >= 0
    if n == 0:
        return                   # nothing to move
    move(n - 1, src, helper, dst)
    print("move one disc", src, "->", dst)   # 1 step
    move(n - 1, helper, dst, src)
```
>
> A teammate says: "Two calls that each shrink the problem, so it is just like merge sort, about $n \log n$ steps." Use ideas from this chapter to:  
> (a) Write the recurrence for the number of printed moves $T(n)$.  
> (b) Solve it by unrolling, including the depth.  
> (c) Prove your closed form by induction, and say which kind.  
> (d) Explain what is wrong with the teammate's claim.

> [!check]- Answer & Why  
> **(a)** Size: $n$ discs. Calls that run: 2. Call sizes: $n-1$ each. Local work: 1 print. Base case: $T(0)=0$. So
>
> $$
> T(n) = 2\,T(n-1) + 1, \qquad T(0)=0.
> $$
>
> **(b)** Unroll:  
> $T(n) = 2T(n-1)+1 = 4T(n-2) + 2 + 1 = 8T(n-3) + 4 + 2 + 1 = \dots$  
> The $k$-th form is $T(n) = 2^k\,T(n-k) + (2^k - 1)$. Check that the pattern holds at the next step: $2^k\big(2T(n-k-1)+1\big) + 2^k - 1 = 2^{k+1}T(n-k-1) + 2^{k+1} - 1$. ✓  
> Depth: the size drops by 1 each level, so $n - k = 0$ gives $k=n$ (depth $n$, not $\log n$). Then $T(n) = 2^n \cdot T(0) + 2^n - 1 = 2^n - 1$. The base term $2^k T(0)$ carries the multiplier, though here it is $0$.  
> **(c)** Claim $P(n)$: $T(n) = 2^n - 1$.  
> Base: $P(0)$: $T(0)=0 = 2^0 - 1$. ✓  
> Step: assume $P(n-1)$. The call on $n-1$ is valid (still $\ge 0$) and smaller. Then $T(n) = 2(2^{n-1} - 1) + 1 = 2^n - 1$. ✓  
> Because the jump is exactly 1, simple induction is enough; no strong induction is needed.  
> **(d)** The teammate matched "two calls" to merge sort, but merge sort's calls are on $n/2$, which gives $\log n$ levels and a total size of $n$ per level. Here the calls are on $n-1$, so the tree is $n$ levels deep and each level *doubles* the number of nodes, giving $2^n - 1$ moves in total. Sizes do not add up to $n$ (each call has size $n-1$), and the master pattern does not apply to subtraction. A substitution check also catches a too-small guess: trying $T(n) \le c\,2^n$ leaves a leftover (it gives $c\,2^n + 1$), and strengthening to $c\,2^n - 1$ succeeds. The guess $n\log n$ is far too small: for $n=10$ it is about 33 steps, while the true count is $1023$.
