## Omega, Theta, and what a bound means

### Advance Organizer

A **cost function** turns an input size $n$ into a number of steps. A **bound** is a limit on that function, either a ceiling or a floor. We care about bounds that hold from some threshold onward, which is what the word *asymptotic* refers to.

You already have two tools:

- **Cases (refresher):** for each size $n$, the worst case is the largest cost over all inputs of that size, and the best case is the smallest.
- **Big-O (refresher):** $f(n) = O(g(n))$ means there exist $c > 0$ and $n_0$ such that $f(n) \le c \cdot g(n)$ for all $n \ge n_0$.

Big-O gives only a ceiling. A program taking $2n+1$ steps is $O(n)$, but it is also $O(n^2)$ and $O(n^{100})$. All three statements are true, so a ceiling alone cannot tell you how fast the cost really grows.

| Where you have been | This unit | What comes next |
| --- | --- | --- |
| Count steps, pick a case, prove ceilings | Prove **floors**, then ceiling and floor together | Algebra for comparing growth rates |

Here is the program used throughout.

```python
def linear_search(A, x):
    for i in range(len(A)):
        if A[i] == x:
            return i
    return -1
```

**Cost model:** each loop pass costs 2 steps (move the index, compare), and returning costs 1 step. We write $n$ for `len(A)`.

> [!question] Entry Prediction  
> The worst-case cost of this program is $W(n) = 2n+1$. The best-case cost, for $n \ge 1$, is $B(n) = 3$. Decide true or false for each, and write down your reason.
>
> - **P1.** $W(n)$ is $O(n^2)$.
> - **P2.** $B(n)$ is $O(n)$.
> - **P3.** There is a constant $c > 0$ such that $B(n) \ge c \cdot n$ for all large $n$.

> [!check]- Answer & Why
>
> - **P1 is true.** $2n+1 \le 3n^2$ for all $n \ge 1$. Big-O only asks for a ceiling, and a generous ceiling is still a ceiling.
> - **P2 is true.** $3 \le 3n$ for all $n \ge 1$. Big-O can be applied to a best case.
> - **P3 is false.** Whatever positive $c$ you pick, $c \cdot n$ exceeds 3 once $n > 3/c$. A constant cannot stay above a growing floor.
>
> If you rejected P1 or P2, the misconception sections below are aimed at you.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete runs

Take `A = [7, 2, 9, 4]`, so $n = 4$.

| Search for | Passes made | Steps |
| --- | --- | --- |
| 7 (index 0) | 1 | 3 |
| 2 (index 1) | 2 | 5 |
| 9 (index 2) | 3 | 7 |
| 4 (index 3) | 4 | 9 |
| 5 (absent) | 4 | 9 |

The size is the same every time, but the cost differs. So "the cost at size 4" is not a single number until you choose a case. Now let the size grow:

| $n$ | Best case $B(n)$ | Worst case $W(n)$ | $2n$ | $3n$ |
| --- | --- | --- | --- | --- |
| 1 | 3 | 3 | 2 | 3 |
| 4 | 3 | 9 | 8 | 12 |
| 100 | 3 | 201 | 200 | 300 |
| 1000 | 3 | 2001 | 2000 | 3000 |

#### Step 2: The picture

In the last two columns, $W(n)$ never drops below $2n$ and, from $n = 1$ on, never rises above $3n$. It is **sandwiched**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" role="img" aria-label="Worst-case linear search sandwiched between 2n and 3n (svg_diagram)">  
<title>Worst-case linear search sandwiched between 2n and 3n (svg_diagram)</title>  
<polygon points="110,221 410,26 410,104 110,234" fill="`#4c8bf5`" fill-opacity="0.15" />  
<line x1="50" y1="260" x2="430" y2="260" stroke="currentColor" stroke-width="1" />  
<line x1="50" y1="260" x2="50" y2="18" stroke="currentColor" stroke-width="1" />  
<line x1="50" y1="260" x2="410" y2="26" stroke="`#e5533d`" stroke-width="2" />  
<line x1="50" y1="247" x2="410" y2="91" stroke="`#4c8bf5`" stroke-width="3" />  
<line x1="50" y1="260" x2="410" y2="104" stroke="`#2e9e5b`" stroke-width="2" />  
<line x1="110" y1="260" x2="110" y2="40" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<circle cx="110" cy="221" r="4" fill="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="416" y="30">3n (ceiling)</text>  
<text x="416" y="91">2n + 1 (W)</text>  
<text x="416" y="111">2n (floor)</text>  
<text x="96" y="36">n₀ = 1</text>  
<text x="107" y="276">1</text>  
<text x="167" y="276">2</text>  
<text x="227" y="276">3</text>  
<text x="287" y="276">4</text>  
<text x="347" y="276">5</text>  
<text x="407" y="276">6</text>  
<text x="434" y="264">n</text>  
<text x="28" y="186">6</text>  
<text x="22" y="108">12</text>  
<text x="22" y="30">18</text>  
<text x="56" y="18">steps</text>  
</g>  
</svg>

#### Step 3: The abstract rule

Let $f$ and $g$ be nonnegative from some point on.

**Big-Omega (a floor).** $f(n) = \Omega(g(n))$ means:

$$
\exists\, c > 0,\ \exists\, n_0,\ \forall n \ge n_0:\quad f(n) \ge c \cdot g(n)
$$

**Big-Theta (floor and ceiling with the same $g$).** $f(n) = \Theta(g(n))$ means $f(n) = O(g(n))$ **and** $f(n) = \Omega(g(n))$. Written as one statement:

$$
\exists\, c_1, c_2 > 0,\ \exists\, n_0,\ \forall n \ge n_0:\quad c_1 \cdot g(n) \le f(n) \le c_2 \cdot g(n)
$$

A Theta bound is often called **tight**, meaning the floor and the ceiling have the same growth shape, so neither can be improved by more than a constant factor.

#### Worked Example 1: $W(n) = 2n+1$ is $\Theta(n)$

| Step | Work | Why this step |
| --- | --- | --- |
| 1. State the goal | Find $c_1, c_2, n_0$ with $c_1 n \le 2n+1 \le c_2 n$ | Theta is two inequalities, so prove both |
| 2. Floor | $2n+1 \ge 2n$, so $c_1 = 2$ | Removing a positive term can only make the value smaller |
| 3. Ceiling | For $n \ge 1$: $2n+1 \le 2n+n = 3n$, so $c_2 = 3$ | Replacing $1$ by the larger $n$ can only make the value bigger |
| 4. One threshold | $n_0 = 1$ | Both inequalities must hold at the same $n$ |
| 5. Conclude | $2n \le W(n) \le 3n$ for all $n \ge 1$, so $W(n) = \Theta(n)$ | The witnesses satisfy the definition |

For the best case, $3 \cdot 1 \le B(n) \le 3 \cdot 1$ for all $n \ge 1$, so $B(n) = \Theta(1)$.

You can now say it precisely: **linear search is $\Theta(n)$ in the worst case and $\Theta(1)$ in the best case.**

#### Worked Example 2: a floor when something is subtracted

Show that $3n - 5 = \Theta(n)$.

1. **Ceiling:** $3n - 5 \le 3n$, because subtracting only lowers the value. So $c_2 = 3$.
2. **Floor, the difficulty:** we cannot simply drop the $-5$, since that would make the value *bigger*, which proves nothing about a floor.
3. **Floor, the idea:** aim lower than $3n$, say at $2n$. The spare $n$ pays for the $5$.
4. **Solve for the threshold:** $3n - 5 \ge 2n$ exactly when $n \ge 5$. So $c_1 = 2$.
5. **Conclude:** with $n_0 = 5$, we have $2n \le 3n-5 \le 3n$.

> [!question] Faded Example  
> Show that $f(n) = \dfrac{n^2}{2} - 3n$ is $\Theta(n^2)$.
>
> 1. Ceiling: $f(n) \le$ ______ $\cdot\, n^2$, because ______.
> 2. Floor: aim for $f(n) \ge \dfrac{n^2}{4}$. This holds exactly when $n \ge$ ______.
> 3. Witnesses: $c_1 =$ ______, $c_2 =$ ______, $n_0 =$ ______.

> [!check]- Answer & Why
>
> 1. $f(n) \le \dfrac12 n^2$, because dropping the subtracted $3n$ can only raise the value.
> 2. $\dfrac{n^2}{2} - 3n \ge \dfrac{n^2}{4}$ is the same as $\dfrac{n^2}{4} \ge 3n$. Dividing by $n > 0$ and multiplying by 4 gives $n \ge 12$.
> 3. $c_1 = \dfrac14$, $c_2 = \dfrac12$, $n_0 = 12$.
>
> **Why it works:** half of the leading term is kept as the floor, and the other half is spent covering $3n$. That covering only succeeds once $n$ is large enough, which is why a threshold exists.

### First-Principles Mechanism & Misconceptions

#### Why the details of the definition matter

- **Two inequalities:** a ceiling rules out growing too fast. It says nothing against growing much slower. The floor rules that out.
- **$c > 0$:** if $c = 0$ were allowed, the floor would read $f(n) \ge 0$, and every cost function would be $\Omega$ of everything.
- **One $n_0$:** if the ceiling holds from $n_a$ and the floor from $n_b$, take the larger of the two. Both then hold.
- **Disproving a floor:** negate the quantifiers. For *every* $c > 0$ and $n_0$, find *some* $n \ge n_0$ with $f(n) < c \cdot g(n)$.

Here is that negation in use, showing that $2n+1$ is **not** $\Omega(n^2)$. Take any $c > 0$ and $n_0$. Choose a whole number $n$ larger than $n_0$, $1$, and $3/c$. Then $2n+1 \le 3n$, and $3n < c n^2$ because $cn > 3$. So $2n+1 < cn^2$, and no witnesses can exist.

#### Case and bound are independent choices

A **case** chooses *which function* you are studying. A **bound** chooses *which direction* you limit it. Make the first choice, then the second.

```mermaid
flowchart LR
    A["Program and all inputs of size n"] --> K{"Choice 1: which cost function?"}
    K --> W["Worst case W(n) = 2n+1"]
    K --> B["Best case B(n) = 3"]
    W --> D{"Choice 2: which bound?"}
    B --> D
    D --> O["O: ceiling"]
    D --> M["Ω: floor"]
    D --> T["Θ: ceiling and floor"]
```

Every combination is a meaningful claim:

| Function | $O(n)$ | $\Omega(n)$ | $O(1)$ | $\Omega(1)$ |
| --- | --- | --- | --- | --- |
| $W(n) = 2n+1$ | true | true | false | true |
| $B(n) = 3$ | true | false | true | true |

The case also decides **how many inputs your proof must cover**. This follows from "largest" and "smallest". For each $n \ge n_0$:

| Claim | What you must show |
| --- | --- |
| Worst case is $O(g)$ | **Every** input of size $n$ costs at most $c \cdot g(n)$ |
| Worst case is $\Omega(g)$ | **At least one** input of size $n$ costs at least $c \cdot g(n)$ |
| Best case is $O(g)$ | **At least one** input of size $n$ costs at most $c \cdot g(n)$ |
| Best case is $\Omega(g)$ | **Every** input of size $n$ costs at least $c \cdot g(n)$ |

For example, to show that the worst case of linear search is $\Omega(n)$, one bad input per size is enough: search for an absent value. The maximum cannot be smaller than the cost of that input.

#### Misconception 1: "Big-O means worst case, Big-Omega means best case"

> [!question] Predict  
> Is the sentence "the worst case of linear search is $\Omega(n)$" meaningful? Is it true?

> [!check]- Answer & Why  
> It is both meaningful and true.
>
> **Refute:** if $\Omega$ meant "best case", this sentence would contradict itself. Yet $W(n) = 2n+1 \ge 2n$ is a plain floor under the worst-case function.
>
> **Repair:** "worst" and "best" name functions. $O$ and $\Omega$ name directions of an inequality. State both: "the **worst case** is $\Omega(n)$."
>
> The mix-up is tempting because "upper" sounds like "worst" and "lower" sounds like "best".

#### Misconception 2: "$O(n^2)$ says the algorithm takes about $n^2$ steps"

> [!question] Predict  
> A report says linear search is $O(n^2)$. At $n = 1000$, roughly how many steps does its worst case take?

> [!check]- Answer & Why  
> It takes exactly $2001$ steps, not about $1{,}000{,}000$.
>
> **Refute:** $2n+1 \le 3n^2$ for $n \ge 1$, so the report is *true*, while "about $n^2$ steps" is badly false.
>
> **Repair:** $O(n^2)$ means "eventually at most some fixed multiple of $n^2$". It permits anything slower.
>
> Even $\Theta(n^2)$ does not give a step count: $n^2/100$ and $100n^2$ are both $\Theta(n^2)$. Theta fixes the growth shape and leaves the constant open.

### Contrasting Cases

**Case A: linear search.** Best and worst cases grow differently: $\Theta(1)$ and $\Theta(n)$.

**Case B: finding the largest value** in a non-empty array.

```python
def largest(A):
    best = A[0]
    for i in range(1, len(A)):
        if A[i] > best:
            best = A[i]
    return best
```

Count 1 step to set `best` at the start, 2 per pass, 1 more for each update, and 1 to return. The best case is $2n$ (largest value first). The worst case is $3n-1$ (strictly increasing values). Every input therefore costs between $2n$ and $3n$, so you may say "`largest` is $\Theta(n)$" without naming a case.

**Non-example: a scan that runs only for even sizes.**

```python
def even_total(A):
    total = 0
    if len(A) % 2 == 0:
        for value in A:
            total = total + value
    return total
```

With 1 step each for setup, test and return, plus 2 per pass, the cost is $3$ for odd $n$ and $2n+3$ for even $n$.

- It is $O(n)$ and $\Omega(1)$.
- It is **not** $\Theta(n)$: for any $c > 0$, a large enough odd $n$ gives $3 < cn$.
- It is **not** $\Theta(1)$: for any ceiling $c$, a large enough even $n$ gives $2n+3 > c$.

| Program | Best case | Worst case | One Theta for all inputs? |
| --- | --- | --- | --- |
| `linear_search` | $\Theta(1)$ | $\Theta(n)$ | No, the cases differ |
| `largest` | $\Theta(n)$ | $\Theta(n)$ | Yes, $\Theta(n)$ |
| `even_total` | neither $\Theta(1)$ nor $\Theta(n)$ | same as best | Neither $\Theta(1)$ nor $\Theta(n)$ |

In `even_total`, all inputs of a given size cost the same, so there is no difference between cases. The trouble is that the cost jumps as $n$ changes. A matching floor and ceiling are something you must prove, not something every function gets automatically with a simple $g$.

### Exit Check (Unassisted Production)

Write your answers before opening each block.

> [!question] 1. Mechanism recall  
> From memory, write the definitions of $\Omega$ and $\Theta$ with their quantifiers. Then state what you must show to prove that $f$ is **not** $\Omega(g)$.

> [!check]- Answer & Why
>
> - $\Omega$: there exist $c > 0$ and $n_0$ such that for all $n \ge n_0$, $f(n) \ge c\,g(n)$.
> - $\Theta$: there exist $c_1, c_2 > 0$ and $n_0$ such that for all $n \ge n_0$, $c_1 g(n) \le f(n) \le c_2 g(n)$.
> - Not $\Omega$: for all $c > 0$ and all $n_0$, there exists $n \ge n_0$ with $f(n) < c\,g(n)$.
>
> **Why:** negation swaps "there exists" with "for all" and reverses $\ge$ into $<$. One failing $n$ for one particular $c$ is not enough, because a smaller $c$ might still work.

> [!question] 2. Discrimination  
> Judge each statement and give a reason.
>
> - (a) The worst case of linear search is $\Omega(n^2)$.
> - (b) The best case of linear search is $O(n^{100})$.
> - (c) P's worst case is $O(n^2)$ and Q's worst case is $O(n)$, so Q's worst case grows more slowly than P's.

> [!check]- Answer & Why
>
> - **(a) False.** $2n+1$ eventually drops below $c n^2$ for every $c > 0$, as shown above.
> - **(b) True.** $3 \le 3n^{100}$ for $n \ge 1$. It is a very loose ceiling, but looseness does not make it false.
> - **(c) Not justified.** Both facts are ceilings. P's worst case could be $2n+1$, or even constant. You would need a **floor** for P, such as $\Omega(n^2)$, together with the ceiling $O(n)$ for Q.

> [!question] 3. Novel transfer  
> Give tight bounds for the best and worst cases of this function. Count only the comparisons `A[i] == A[j]`, and assume $n \ge 2$.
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
> **Worst case:** if all values are distinct, every pair is compared, and no input can cause more comparisons than that:
>
> $$
> W(n) = \sum_{i=0}^{n-1} (n-1-i) = \frac{n(n-1)}{2}
> $$
>
> - Ceiling: $\dfrac{n(n-1)}{2} \le \dfrac12 n^2$.
> - Floor: for $n \ge 2$, $n-1 \ge n/2$, so $\dfrac{n(n-1)}{2} \ge \dfrac14 n^2$.
>
> So $W(n) = \Theta(n^2)$ with $c_1 = \frac14$, $c_2 = \frac12$, $n_0 = 2$.
>
> **Best case:** if `A[0] == A[1]`, there is one comparison, and no input with $n \ge 2$ can use fewer. So $B(n) = 1 = \Theta(1)$.
>
> **Why no unqualified claim:** "`has_duplicate` is $\Theta(n^2)$" is false for the inputs that stop at once. Name the case.

> [!question] 4. Spiral link: average case  
> In `linear_search`, suppose `x` is present, $n \ge 1$, and each index $k$ from $0$ to $n-1$ is equally likely. Finding it at index $k$ costs $2k+3$. Find the average cost $E(n)$ and give a Theta bound with witnesses.

> [!check]- Answer & Why  
> Each index has probability $1/n$, so by the definition of expected value:
>
> $$
> E(n) = \frac1n \sum_{k=0}^{n-1} (2k+3) = \frac1n\big(n(n-1) + 3n\big) = n+2
> $$
>
> For $n \ge 1$, $n \le n+2 \le 3n$, so $E(n) = \Theta(n)$ with $c_1 = 1$, $c_2 = 3$, $n_0 = 1$.
>
> **Why it matters:** average case is a third *function*. The same three bounds apply to it, which again shows that case and bound are separate choices. The result depends on the stated probability assumption.

### Retention Anchors

**Primitives**

- $O$: eventual ceiling, up to a constant.
- $\Omega$: eventual floor, up to a constant.
- $\Theta$: both, with the same $g$.

**Causal edges**

- Choose a case → get a function → bound that function.
- Upper-bounding a sum → replace terms by bigger ones.
- Lower-bounding with a subtraction → give up part of the leading term to pay for it, then solve for $n_0$.
- Worst case is a maximum → one bad input per size proves its floor, but its ceiling needs every input.
- Disproof → negate the quantifiers and construct the failing $n$.

**Refuted misconceptions**

- ~~$O$ is worst case and $\Omega$ is best case.~~ Cases pick functions, and symbols pick directions.
- ~~$O(n^2)$ means about $n^2$ steps.~~ It is only a ceiling, and it may be very loose.
