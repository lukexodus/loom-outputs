## Binary search: boundary invariants and logarithmic cost

### Advance Organizer

**Where you are.** You are in the chapter on proving loops correct. This unit applies those tools to a short loop that is easy to get subtly wrong.

**What you already have:**

- **Deriving invariants:** take the statement you want at the end, loosen it so it is easy to make true at the start, then tighten it while keeping it true.
- **Logarithms:** $\log_2 n$ is the power of 2 that gives $n$, so it measures how many halvings take $n$ down to 1.

**The problem.** An **array** (a numbered row of values, starting at position 0) is **sorted**, meaning its values never decrease from left to right. Given a number $x$, find where the values stop being smaller than $x$.

> [!question] Entry Prediction  
> A sorted array holds 1,000 numbers. You may look at one position at a time. In the worst case, how many looks do you need to find where 500 belongs: about 500, 100, or 10? What fact about the array lets you skip the rest?

> [!check]- Answer & Why  
> **10.** Because the array is sorted, one look settles more than one position. If the middle value is below 500, everything to its left is also below 500. Each look therefore discards at least half of what is still unknown.

### Concrete-to-Abstract Model

#### Concrete: one question, asked at every position

Take $a = [3, 5, 8, 8, 13, 21, 34]$ and $x = 8$. Ask each position: "is your value at least 8?"

| position | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| value | 3 | 5 | 8 | 8 | 13 | 21 | 34 |
| $\ge 8$? | no | no | yes | yes | yes | yes | yes |

The answers form a block of **no** followed by a block of **yes**. The **boundary** is the first "yes" position, here 2. Binary search finds that switch.

#### Specification

- **Precondition:** `a` holds $n \ge 0$ integers in sorted order, and `x` is an integer.
- **Postcondition:** return $p$ with $0 \le p \le n$ such that every position before $p$ holds a value $< x$, and every position from $p$ onward holds a value $\ge x$.

If every value is below $x$, then $p = n$. To test whether $x$ is present, check `p < n and a[p] == x`.

#### Representational: three regions

While searching, each position is known small, known big, or not yet known.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 165" role="img">  
<title>Three regions of the search (svg_diagram)</title>  
<rect x="0" y="0" width="560" height="165" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="280" y="20">Search for 8 after two looks (svg_diagram)</text>  
<text x="105" y="47">known &lt; 8</text>  
<text x="210" y="47">unknown</text>  
<text x="385" y="47">known ≥ 8</text>  
<rect x="35" y="55" width="140" height="36" fill="`#cfe2ff`" />  
<rect x="175" y="55" width="70" height="36" fill="`#fff3bf`" />  
<rect x="245" y="55" width="280" height="36" fill="`#d3f9d8`" />  
<path d="M35 55H525V91H35Z M105 55V91 M175 55V91 M245 55V91 M315 55V91 M385 55V91 M455 55V91" fill="none" stroke="`#333333`" />  
<text x="70" y="78">3</text>  
<text x="140" y="78">5</text>  
<text x="210" y="78">8</text>  
<text x="280" y="78">8</text>  
<text x="350" y="78">13</text>  
<text x="420" y="78">21</text>  
<text x="490" y="78">34</text>  
<text x="70" y="108">0</text>  
<text x="140" y="108">1</text>  
<text x="210" y="108">2</text>  
<text x="280" y="108">3</text>  
<text x="350" y="108">4</text>  
<text x="420" y="108">5</text>  
<text x="490" y="108">6</text>  
<path d="M175 135V115 M170 122L175 115L180 122 M245 135V115 M240 122L245 115L250 122" fill="none" stroke="`#111111`" />  
<text x="175" y="152">lo = 2</text>  
<text x="245" y="152">hi = 3</text>  
</g>  
</svg>

#### Abstract: the invariant on a search interval

An **interval** is a run of consecutive positions. The unknown region is described by two variables, `lo` and `hi`. We get the invariant by replacing the single boundary $p$ in the postcondition with these two variables:

> **Invariant $I$:**
>
> 1. $0 \le lo \le hi \le n$
> 2. every position $i < lo$ has $a[i] < x$
> 3. every position $i \ge hi$ (and $i < n$) has $a[i] \ge x$

When `lo` and `hi` meet, the unknown region is gone and they mark the boundary.

#### Interval conventions

A **convention** is your decision about whether `hi` itself belongs to the unknown region. Either choice works if every line of code agrees with it.

|  | Half-open $[lo, hi)$ | Closed $[lo, hi]$ |
| --- | --- | --- |
| Is position `hi` unknown? | No | Yes |
| Number of unknown positions | $hi - lo$ | $hi - lo + 1$ |
| Empty when | $lo = hi$ | $lo > hi$ |
| Start with whole array | $hi = n$ | $hi = n - 1$ |

This unit uses **half-open** unless it says otherwise.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build it from the invariant

```python
def lower_bound(a, x):
    lo = 0
    hi = len(a)
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if a[mid] < x:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

`//` means divide and round down. `mid` is the **midpoint** of the unknown region.

| Line | Why the invariant forces it |
| --- | --- |
| `lo = 0`, `hi = len(a)` | Nothing is known yet, so both known regions must be empty. |
| `while lo < hi` | Continue exactly while some position is unknown. |
| `if a[mid] < x` | Ask the yes/no question at one unknown position. |
| `lo = mid + 1` | `mid` is proven small, so it leaves the unknown region. |
| `hi = mid` | `mid` is proven big. Under half-open, `hi` is already outside the unknown region. |
| `return lo` | At exit, `lo` is the boundary. |

(In languages with fixed-size integers, `lo + (hi - lo) // 2` also avoids the too-large intermediate sum that `(lo + hi) // 2` can create.)

**Trace** for $x = 8$:

| look | lo | hi | mid | a[mid] | a[mid] < 8? | update |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 7 | 3 | 8 | no | hi = 3 |
| 2 | 0 | 3 | 1 | 5 | yes | lo = 2 |
| 3 | 2 | 3 | 2 | 8 | no | hi = 2 |

Now `lo = hi = 2`, the first 8. Finding an 8 at position 3 did not end the search, because an earlier 8 might exist.

#### Worked proof

**Midpoint fact.** Let $s = hi - lo$. Inside the loop $s \ge 1$, so $0 \le \lfloor s/2 \rfloor \le s - 1$. Therefore $lo \le mid < hi$: every look is at a real, unknown position.

**Initialization.** With $lo = 0$ and $hi = n$, there are no positions below `lo` or from `hi` to $n-1$. A claim about "every member" of an empty group is true, since nothing can break it.

**Maintenance.** Assume $I$ holds and $lo < hi$.

- If $a[mid] < x$: sortedness gives $a[i] \le a[mid] < x$ for every $i \le mid$. So setting $lo = mid+1$ keeps claim 2. Also $mid + 1 \le hi$.
- Otherwise: sortedness gives $a[i] \ge a[mid] \ge x$ for every $i \ge mid$. So setting $hi = mid$ keeps claim 3. Also $mid \ge lo$.

**Exit.** The loop stops when $lo < hi$ is false. Claim 1 says $lo \le hi$, so $lo = hi$. Claims 2 and 3 are then exactly the postcondition.

**Termination.** The **variant** (a nonnegative integer that strictly decreases) is $s = hi - lo$. The two possible new sizes are:

- going right: $s - \lfloor s/2 \rfloor - 1$
- going left: $\lfloor s/2 \rfloor$

Both are at most $\lfloor s/2 \rfloor$, which is less than $s$ when $s \ge 1$. So the loop ends.

```mermaid
flowchart TD
    A["Initialization: known regions are empty"] --> I["Invariant holds at every loop test"]
    S["Precondition: array is sorted"] --> M["Maintenance: one look settles mid and one whole side"]
    M --> I
    I --> E["Exit with lo = hi"]
    V["Variant: hi - lo at least halves"] --> E
    E --> P["Postcondition: lo is the boundary"]
    V --> C["At most floor(log2 n) + 1 looks"]
```

#### Cost: why it is logarithmic

The variant shows more than termination. Each iteration leaves at most half of the previous size. By induction on the number of iterations, after $k$ iterations:

$$
s \le \frac{n}{2^k}
$$

Take $n \ge 1$. For another iteration to run after those $k$, we need $s \ge 1$:

$$
1 \le \frac{n}{2^k} \;\Rightarrow\; 2^k \le n \;\Rightarrow\; k \le \log_2 n
$$

So $k$ can be at most $\lfloor \log_2 n \rfloor$ when another iteration starts, which gives

$$
\text{iterations} \le \lfloor \log_2 n \rfloor + 1
$$

For $n = 0$, the loop runs zero times.

**The bound is reached.** If $x \le a[0]$, the search always goes left. For $n = 8$ the sizes are $8 \to 4 \to 2 \to 1 \to 0$: four iterations. Each iteration costs a constant number of primitive steps, so worst-case time is $\Theta(\log n)$.

| $n$ | 1 | 7 | 8 | 1,000 | 1,000,000 |
| --- | --- | --- | --- | --- | --- |
| maximum iterations | 1 | 3 | 4 | 10 | 20 |

Doubling $n$ adds just one iteration.

#### Faded step 1: trace a missing value

> [!question] Fill in looks 2 and 3  
> Same array, $x = 14$. Look 1: `lo=0, hi=7, mid=3, a[mid]=8`, so `lo = 4`. Complete the trace, give the return value, and say whether 14 is present.

> [!check]- Answer & Why
>
> - Look 2: `lo=4, hi=7, mid=5, a[mid]=21`. It is not below 14, so `hi = 5`.
> - Look 3: `lo=4, hi=5, mid=4, a[mid]=13`. It is below 14, so `lo = 5`.
>
> Return **5**. Since `a[5] = 21 ≠ 14`, the value is absent. The result is still meaningful: 5 is where 14 could be inserted while keeping the array sorted.

#### Faded step 2: switch to the closed convention

> [!question] Fill the three blanks  
> Here the unknown region is $[lo, hi]$. Positions before `lo` are known small, and positions **after** `hi` are known big.
>
> 
>
```python
lo, hi = 0, len(a) - 1
while ______:
    mid = lo + (hi - lo) // 2
    if a[mid] < x:
        lo = ______
    else:
        hi = ______
return lo
```

> [!check]- Answer & Why  
> `lo <= hi`, then `mid + 1`, then `mid - 1`.
>
> - `lo <= hi`: when `lo == hi`, one position is still unknown.
> - `mid - 1`: `hi` must be the last **unknown** position, and `mid` is now known.
> - `return lo`: at exit $lo = hi + 1$, so "before `lo`" and "after `hi`" cover the whole array.

#### Misconception repair 1: "Off-by-one errors are fixed by trying ±1 until tests pass"

Put the closed-style update `hi = mid - 1` into the half-open code. On $a = [1, 3, 5]$:

| search for | returns | correct answer |
| --- | --- | --- |
| 1 | 0 | 0 |
| 5 | 2 | 2 |
| 3 | **0** | **1** |

Two tests pass and the code is still wrong. For $x = 3$, setting `hi = 0` claims that position 0 holds a value $\ge 3$. It holds 1, so the invariant is broken.

The opposite slip, `lo = mid`, fails differently. With `lo=0, hi=1`, we get `mid=0`. If $a[0] < x$, then `lo` stays 0 forever: the variant does not decrease.

**Repair:** choose the convention first, then check each update against the invariant (is the claim proven?) and the variant (did the region shrink?). Tests can expose a bug but cannot show there is none.

#### Misconception repair 2: "Binary search works on any array"

Search for 8 in $[8, 1, 2]$. The first look sees 1 and discards positions 0 and 1. The second sees 2 and returns 3, reporting that 8 is absent, although it sits at position 0.

The loop still terminates. The proof fails at **maintenance**: "$a[1] < 8$, so everything to its left is below 8" needs sorted order.

What the method really needs is a **single switch** from no to yes for the question being asked. Sorted order guarantees this for every $x$.

### Exit Check (Production & Transfer)

Before opening the answers, write `lower_bound` from a blank page. State your convention and invariant first.

> [!question] Explain the cause  
> In the half-open version, why is `hi = mid` safe even when `a[mid] == x`, and why is returning `mid` immediately not safe for this specification?

> [!check]- Answer & Why  
> `hi = mid` records that positions from `mid` onward are at least $x$. It does not discard `mid` as a possible **answer**, because the boundary can equal `hi`. It only removes `mid` from the positions still needing a look.
>
> Returning `mid` is unsafe because equality does not show that every earlier value is smaller than $x$. In $[8, 8, 8]$, the first look is at position 1, but the answer is 0.

> [!question] Transfer: no array  
> Given an integer $m \ge 0$, find the largest integer $r$ with $r^2 \le m$, using only integer arithmetic. State the invariant, the code, and an iteration bound.

> [!check]- Answer & Why  
> Ask of each integer $t$ from 0 to $m$: "is $t^2 > m$?" Squares of nonnegative integers increase, so the answers switch once from no to yes. Find that switch, then step back one.
>
> **Invariant:** $0 \le lo \le hi \le m+1$; every $t$ with $0 \le t < lo$ has $t^2 \le m$; every integer $t \ge hi$ has $t^2 > m$.
>
> 
>
```python
def integer_sqrt(m):
    lo, hi = 0, m + 1
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if mid * mid <= m:
            lo = mid + 1
        else:
            hi = mid
    return lo - 1
```
>
> **Why it is correct:** $hi = m+1$ is valid at the start since $(m+1)^2 > m$. At exit, `lo` is the first integer whose square exceeds $m$. Since $0^2 \le m$, `lo` is at least 1, so `lo - 1` is a valid answer.
>
> **Bound:** there are $m+1$ candidates, so at most $\lfloor \log_2 (m+1) \rfloor + 1$ iterations. For $m = 1{,}000{,}000$, that is 20. The count grows with the number of bits needed to write $m$.

### Retention Anchors

**Core primitives**

- Unknown region, under a stated convention.
- Invariant: left of the region is proven small, right of it is proven big.
- Variant: the region's size.

**Causal edges**

- Single no-to-yes switch → one look settles a whole side.
- Invariant + empty region → boundary found.
- Size at least halves → termination and at most $\lfloor \log_2 n \rfloor + 1$ iterations.

**Boundary conditions**

- $n = 0$: no iterations, return 0.
- All values $< x$: return $n$.
- Repeated values: return the first position with $a[i] \ge x$.
- Unsorted data: no guarantee, unless the question being asked still switches only once.
