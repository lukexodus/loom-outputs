## Recurrences beyond the template

### Advance Organizer

**Goal.** Solve three kinds of recurrence that the equal-split pattern does not cover, using only trees, sums and induction.

A **recurrence** is an equation that gives the cost on input size $n$ in terms of the cost on smaller sizes.

**Refreshers**

- **Master pattern:** for $T(n)=aT(n/b)+n^d$, level $k$ of the call tree costs $n^d(a/b^d)^k$, so comparing $a/b^d$ with 1 shows which levels control the total.
- **Geometric series:** when each term is a fixed multiple of the one before, a ratio below 1 means the first term controls the sum, and a ratio above 1 means the last term controls it.

**When these procedures apply**

| Shape | Plain name | Example |
| --- | --- | --- |
| Smaller size is $n$ **minus** a fixed amount | Subtractive recurrence | $T(n)=T(n-1)+n$ |
| Calls receive **different fractions** of $n$ | Unequal split | $T(n)=T(n/3)+T(2n/3)+n$ |
| **Two** calls, each only slightly smaller | Two-term subtractive recurrence | $T(n)=T(n-1)+T(n-2)$ |

Three tree words are used throughout. The **depth** of a call is how many steps it sits below the first call. A **leaf** is a call that makes no further calls. A **path** is a chain of calls from the first call down to a leaf.

> [!question] Entry Prediction  
> Consider $T(n)=T(n/3)+T(2n/3)+n$. The two smaller sizes add up to exactly $n$. Does that make the total cost proportional to $n$? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **No. The total is $\Theta(n\log n)$.**
>
> The sizes adding to $n$ means that **one level** of the tree costs $n$. The level below also costs $n$, and so does the next. The total is (cost per level) × (number of levels), and the number of levels grows like $\log n$.
>
> "The sizes add to $n$" is a statement about each level, not about the whole tree.

### Conceptual Why + Worked Example

The method is the same in all three cases: draw what one call creates, find how far down the calls go, then add up the work. What changes is the shape of the tree.

#### Worked Example 1: Subtract a fixed amount each time

**Concrete.** This function counts index pairs $(i,j)$ with $i\le j<n$ and `a[i] == a[j]`.

```python
def count_matches(a, n):
    if n == 0:
        return 0
    found = 0
    for i in range(n):              # n comparisons
        if a[i] == a[n - 1]:
            found += 1
    return count_matches(a, n - 1) + found
```

**Why it is correct** (strong induction on $n$):

- **Base case:** with $n=0$ there are no pairs, and the function returns 0.
- **Smaller valid instance:** the call uses $n-1\ge 0$.
- **Step:** every pair has either $j<n-1$ or $j=n-1$, never both. The recursive call counts the first group, by the induction hypothesis. The loop counts the second.

**Representational.** For `a = [5, 3, 5]`, the "tree" is a single chain:

| Call | Comparisons here | Matches found here |
| --- | --- | --- |
| $n=3$ | 3 | 2 |
| $n=2$ | 2 | 1 |
| $n=1$ | 1 | 1 |
| $n=0$ | 0 | 0 |
| **Total** | **6** | **4** |

**Abstract.** Counting comparisons, $T(0)=0$ and $T(n)=T(n-1)+n$.

1. **Unfold**, to see the pattern: $T(n)=T(n-2)+(n-1)+n$.
2. **After $k$ steps:** $T(n)=T(n-k)+(n-k+1)+\dots+n$.
3. **Stop at the base case:** $n-k=0$, so $k=n$. The depth is $n$, not $\log n$, because subtracting 1 shrinks the input slowly.
4. **Sum:**

$$
T(n)=1+2+\dots+n=\frac{n(n+1)}{2}
$$

This lies between $\tfrac12 n^2$ and $n^2$ for $n\ge1$, so $T(n)=\Theta(n^2)$.

#### Worked Example 2: Unequal fractions

Take $T(n)=T(n/3)+T(2n/3)+n$, with $T(n)=1$ when $n\le 1$. First treat the sizes as exact fractions. Rounding is handled at the end.

**Concrete.** Start with $n=81$. Each node shows its size, which is also its local work.

```mermaid
flowchart TD
    A["81<br/>level 0 total: 81"] --> B["27"]
    A --> C["54<br/>level 1 total: 27 + 54 = 81"]
    B --> D["9"]
    B --> E["18"]
    C --> F["18"]
    C --> G["36<br/>level 2 total: 9 + 18 + 18 + 36 = 81"]
```

Each node passes all of its size on to its two children, so a level with no missing branches costs exactly $n$.

The branches do not finish together:

- **Shortest path** (always take $n/3$): $81, 27, 9, 3, 1$. It ends at depth 4, which is $\log_3 81$.
- **Longest path** (always take $2n/3$): $81, 54, 36, 24, \dots$. It first drops to 1 or below at depth 11.

Here $\log_3 n$ is the number of divisions by 3 needed to get from $n$ down to 1. Similarly, $\log_{3/2} n$ counts multiplications by $2/3$.

**Representational.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Ragged recursion tree shape (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Ragged tree shape (svg_diagram)</text>  
<polygon points="300,45 200,155 401,155" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<polygon points="200,155 401,155 520,285 470,268 430,262 390,238 340,228 300,205 250,192" fill="currentColor" fill-opacity="0.06" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="10" y1="155" x2="630" y2="155" stroke="currentColor" stroke-opacity="0.4" stroke-dasharray="2 4" />  
<line x1="10" y1="285" x2="630" y2="285" stroke="currentColor" stroke-opacity="0.4" stroke-dasharray="2 4" />  
<text x="10" y="49">depth 0</text>  
<text x="10" y="149">shortest path ends:</text>  
<text x="10" y="171">log base 3 of n</text>  
<text x="10" y="279">longest path ends:</text>  
<text x="10" y="301">log base 3/2 of n</text>  
<text x="302" y="120" text-anchor="middle">full levels</text>  
<text x="302" y="140" text-anchor="middle">cost = n each</text>  
<text x="345" y="176" text-anchor="middle">partial levels</text>  
<text x="345" y="194" text-anchor="middle">cost ≤ n each</text>  
<text x="240" y="92" text-anchor="end">always n/3</text>  
<text x="475" y="220">always 2n/3</text>  
<circle cx="200" cy="155" r="4" />  
<circle cx="520" cy="285" r="4" />  
</svg>

**Abstract.** Squeeze the total between a floor and a ceiling. Take $n>1$.

1. **Lower bound.** A node at depth $k$ has size at least $n/3^k$. So every level with $k<\log_3 n$ is full and costs exactly $n$. There are at least $\log_3 n$ such levels:

   $$
   T(n)\ge n\log_3 n
   $$

   *Why this is safe:* it discards the lower part of the tree, which can only make the total smaller.
2. **Upper bound, non-leaf work.** A node at depth $k$ has size at most $n(2/3)^k$. So non-leaf calls exist only while $k<\log_{3/2}n$. Each level costs at most $n$.
3. **Upper bound, leaf work.** Splits conserve size, so the leaf sizes add up to $n$. Each leaf's parent is larger than 1, so each leaf is larger than $1/3$. Hence there are fewer than $3n$ leaves, each costing 1.
4. **Combine:**

   $$
   n\log_3 n\ \le\ T(n)\ \le\ n\left(\log_{3/2}n+1\right)+3n
   $$
5. **Change base.** $\log_3 n\approx 0.63\log_2 n$ and $\log_{3/2}n\approx1.71\log_2 n$. So for $n\ge2$:

   $$
   0.6\,n\log_2 n\le T(n)\le 6\,n\log_2 n
   $$

Therefore $T(n)=\Theta(n\log n)$, with $c_1=0.6$, $c_2=6$, $n_0=2$. The two paths have different lengths, but both lengths are constant multiples of $\log n$.

#### Checking the upper bound with rounding

Real code uses whole numbers: $T(n)=T(\lfloor n/3\rfloor)+T(\lfloor 2n/3\rfloor)+n$, with $T(0)=T(1)=1$. Use the tree's answer as a guess and verify it by induction.

**Claim:** $T(n)\le 2n\log_2 n$ for all $n\ge2$.

- **Base cases** $n=2,3,4,5$: the values are $T(n)=4,8,9,14$, and each is at most $2n\log_2 n$.
- **Step** ($n\ge6$): both smaller sizes are at least 2 and less than $n$, so the hypothesis applies to them. Rounding down only lowers $x\log_2 x$, so:

$$
T(n)\le 2\tfrac n3\log_2\tfrac n3+2\tfrac{2n}{3}\log_2\tfrac{2n}{3}+n
$$

$$
=2n\log_2 n-2n\left(\tfrac13\log_2 3+\tfrac23\log_2\tfrac32\right)+n\approx 2n\log_2 n-1.84n+n\le 2n\log_2 n
$$

The same constant 2 goes in and comes out, so the induction closes.

#### Worked Example 3: Two calls, each barely smaller

**Concrete.** This counts the ways to climb $n$ steps, taking 1 or 2 steps at a time.

```python
def ways(n):
    if n <= 1:
        return 1
    return ways(n - 1) + ways(n - 2)
```

**Why it is correct:** for $n\le1$ there is exactly one way. For $n\ge2$, the last move is either 1 step or 2 steps, never both. That leaves $n-1$ or $n-2$ steps, which the two smaller calls count correctly by strong induction.

The returned value satisfies $T(n)=T(n-1)+T(n-2)$ with $T(0)=T(1)=1$:

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $T(n)$ | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 | 89 |

**Abstract.** $T$ never decreases, because every term is positive. So $T(n-1)\ge T(n-2)$, which lets you replace one call by the other.

- **Lower bound:** $T(n)\ge 2T(n-2)$. Applying this $k=\lfloor n/2\rfloor$ times gives $T(n)\ge 2^kT(n-2k)=2^{\lfloor n/2\rfloor}$.
- **Upper bound:** $T(n)\le 2T(n-1)$, so $T(n)\le 2^n$.

$$
2^{\lfloor n/2\rfloor}\le T(n)\le 2^n
$$

The lower bound alone proves **exponential growth**: the value at least doubles every time $n$ rises by 2.

**Running time.** The number of calls is $C(n)=C(n-1)+C(n-2)+1$ with $C(0)=C(1)=1$. By induction $C(n)\ge T(n)$, so the running time is exponential too.

**A sharper base.** Guess $T(n)\ge r^{n-1}$. The induction step gives $r^{n-2}+r^{n-3}$, which is at least $r^{n-1}$ exactly when $r+1\ge r^2$. The value $r=1.6$ passes ($2.6\ge2.56$), and both base cases hold. So $T(n)\ge 1.6^{n-1}$.

### Faded Example

> [!question] Part A: unequal split  
> $T(n)=T(n/4)+T(3n/4)+n$, with $T(n)=1$ for $n\le1$. Use exact fractions and $n>1$. Fill each blank.
>
> 1. A full level costs ______ because ______.
> 2. The shortest path ends near depth ______. The longest ends near depth ______.
> 3. Every leaf is larger than ______, so there are fewer than ______ leaves.
> 4. Therefore ______ $\le T(n)\le$ ______, so $T(n)=\Theta($______$)$.
>
> **Part B: subtract 2**  
> $T(n)=T(n-2)+n$, with $T(0)=0$ and $n$ even.
>
> 1. After $k$ unfoldings, $T(n)=T($______$)+$ ______.
> 2. The base case is reached when $k=$ ______.
> 3. The closed form is ______, so $T(n)=\Theta($______$)$.

> [!check]- Answer & Why  
> **Part A**
>
> 1. $n$, because $n/4+3n/4=n$: no size is lost or added.
> 2. $\log_4 n$ and $\log_{4/3}n$. The smallest child controls the earliest stop, and the largest child controls the latest.
> 3. Each leaf is larger than $1/4$, so there are fewer than $4n$ leaves. Leaf sizes add to $n$.
> 4. $n\log_4 n\le T(n)\le n(\log_{4/3}n+1)+4n$, so $\Theta(n\log n)$. A more lopsided split changes the constants, not the growth rate, as long as both fractions are fixed.
>
> **Part B**
>
> 1. $T(n-2k)+\big[n+(n-2)+\dots+(n-2k+2)\big]$. Each unfolding adds the current size, then lowers it by 2.
> 2. $n-2k=0$ gives $k=n/2$.
> 3. $n+(n-2)+\dots+2=2\left(1+2+\dots+\tfrac n2\right)=\tfrac n2\left(\tfrac n2+1\right)$, so $\Theta(n^2)$. Halving the number of calls changes only the constant.

### Boundary Conditions & Failure Modes

#### When the sizes do not add to exactly $n$

The total of the fractions is the ratio between one full level and the next. This connects directly to the three regimes of recursion trees.

| Recurrence | Fractions add to | Level $k$ | Result |
| --- | --- | --- | --- |
| $T(n/3)+T(n/2)+n$ | $5/6<1$ | at most a constant × $n(5/6)^k$ | First level controls: $\Theta(n)$ |
| $T(n/3)+T(2n/3)+n$ | $1$ | at most $n$, exactly $n$ while full | All full levels matter: $\Theta(n\log n)$ |
| $T(n/2)+T(2n/3)+n$ | $7/6>1$ | $n(7/6)^k$ while full | Deep levels control: path bounds do **not** match |

In the last row, the shortest path gives a lower bound of order about $n^{1.22}$. The longest path gives an upper bound of order about $n^{1.38}$. Both statements are true, but they do not give a $\Theta$. Report the two bounds, not a guess.

#### Other ways the procedure breaks

- **Two subtractive calls with extra work.** $T(n)=2T(n-1)+1$ with $T(0)=0$ gives $2^n-1$. With one call, $T(n)=T(n-1)+1$ gives only $n$.
- **Missed base case.** $T(n)=T(n-2)+n$ with only $T(0)$ defined never stops correctly for odd $n$. It jumps from 1 to $-1$. Define $T(1)$ too.
- **Zero base values.** If $T(0)=T(1)=0$ in $T(n)=T(n-1)+T(n-2)$, every value is 0. The exponential lower bound needs positive base values.
- **Exponential does not mean $\Theta(2^n)$.** The bounds $2^{\lfloor n/2\rfloor}$ and $2^n$ differ by far more than a constant factor.
- **A wrong linear guess.** Assume $T(m)\le cm$ for smaller $m$ in the $n/3, 2n/3$ recurrence. The step gives $cn/3+2cn/3+n=(c+1)n$, which is not at most $cn$. The constant grows, so the proof fails.

A failed induction does not by itself prove the bound false. Here the lower bound $n\log_3 n$ does.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: derive and solve
>
> 
>
```python
def work(n):
    if n <= 1:
        return 1
    total = 0
    for i in range(n):
        total += 1
    return total + work(n // 6) + work(n // 3) + work(n // 2)
```
>
> Write the recurrence for the running time. Then find its $\Theta$, justifying both bounds. You may treat the divisions as exact.

> [!check]- Answer & Why  
> **Recurrence:** $T(n)=T(n/6)+T(n/3)+T(n/2)+n$, with constant cost for $n\le1$ (taken as 1). The $n$ is the loop, and each recursive call contributes its own cost.
>
> **Level cost:** $\tfrac16+\tfrac13+\tfrac12=1$, so each full level costs $n$.
>
> **Lower bound:** the fastest-shrinking path divides by 6, so about $\log_6 n$ levels are full. Hence $T(n)\ge n\log_6 n$.
>
> **Upper bound:** the slowest path divides by 2, so non-leaf calls stop before depth $\log_2 n$. Leaf sizes add to $n$ and each exceeds $1/6$, so there are fewer than $6n$ leaves. Hence $T(n)\le n(\log_2 n+1)+6n$.
>
> **Result:** $\Theta(n\log n)$. Three calls instead of two changes nothing in the method.

> [!question] Problem 2: a new case  
> You climb $n$ steps, taking **1 or 3** steps at a time.
>
> 1. Derive a recurrence for the number of ways, including base cases.
> 2. Justify that it is correct.
> 3. Prove that it grows exponentially.

> [!check]- Answer & Why  
> **1.** $T(n)=T(n-1)+T(n-3)$ for $n\ge3$, with $T(0)=T(1)=T(2)=1$. There are three base cases because the rule reaches back 3.
>
> **2.** For $n<3$, only single steps fit, so there is one way. For $n\ge3$, the last move is 1 or 3, never both. By strong induction, the two smaller values count those cases.
>
> **3.** All values are positive, so $T$ never decreases. Therefore $T(n-1)\ge T(n-3)$ and $T(n)\ge 2T(n-3)$ for $n\ge3$. Applying this $\lfloor n/3\rfloor$ times lands on a base case:
>
> $$
> T(n)\ge 2^{\lfloor n/3\rfloor}
> $$
>
> This is exponential: the value at least doubles every 3 steps. Also $T(n)\le 2T(n-1)$, so $T(n)\le 2^n$.

### Retention Anchors

**Decision triggers**

| What you see | What to do | What to expect |
| --- | --- | --- |
| One call on $n-c$, for a fixed $c$ | Unfold into a sum | Depth about $n/c$ |
| Different fixed fractions | Level sums, then shortest and longest paths | Fractions adding to 1 with work $n$ give $n\log n$ |
| Two or more calls on $n-c$ | Bound by repeated doubling | Exponential growth, given positive values |

**Invariants**

- A split whose sizes add to $n$ keeps the total size the same on every full level.
- The shortest path marks how far the tree is **certainly full**, which gives the lower bound.
- The longest path marks where the tree has **certainly ended**, which gives the upper bound.

**Error traps**

- Reading "sizes add to $n$" as "total cost is $n$".
- Assuming unequal sizes cannot be analysed.
- Using $\log n$ depth when the size shrinks by subtraction.
- Changing the constant $c$ in the middle of an induction.
- Stating a $\Theta$ when the lower and upper bounds have different growth rates.
