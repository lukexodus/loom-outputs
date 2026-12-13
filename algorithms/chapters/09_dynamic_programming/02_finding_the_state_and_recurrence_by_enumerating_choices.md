## Finding the state and recurrence by enumerating choices

### Advance Organizer

**Goal.** By the end you can take a new optimization or counting problem, name its *state*, list every choice, write the recurrence and base cases, and say where the final answer lives. You will do this from first principles, without recalling a problem's name.

**What you already have.**

- From *Overlap, memoization, tabulation, and cost*: naive recursion repeats the same subproblems, so storing results (caching top-down or filling a table bottom-up) makes total cost about (number of states) × (work per state).
- From *Deriving a recurrence from recursive code*: a recursive function's cost equals its local work plus the cost of its recursive calls. Here we write the *value* recurrence before any code exists.

**When this applies.** Use it when you must build a best (largest, smallest) or total (counted) result through a sequence of decisions, and after one decision what remains is a smaller instance of the same kind of problem.

**Three new terms**, each explained as we meet it:

- **State**: the information the remaining decisions depend on.
- **Enumerating choices**: writing the recurrence by listing every possible first (or last) decision.
- **Base cases and answer location**: where the recursion stops, and which state holds the final answer.

**Running problem (rod cutting).** A rod of integer length $n$ can be cut into integer-length pieces. A piece of length $i$ sells for $p[i]$ coins. Choose cuts to maximize total **revenue** (the sum of the selling prices). We compute only the best revenue number, not which cuts achieve it.

Prices for our small rod: $p[1]=1,\ p[2]=5,\ p[3]=8,\ p[4]=9$.

> [!question] Entry Prediction  
> The rod has length 4. A tempting rule is: "Cut off the piece with the best price per unit length, then repeat on what is left." Using the prices above, what total does this rule give? Is it the true maximum? If not, what is?
>
> > [!check]- Answer & Why  
> > Price per unit length is $1,\ 5/2=2.5,\ 8/3\approx2.67,\ 9/4=2.25$. The rule picks length 3 (earning 8), leaving length 1 (earning 1), for a total of **9**. But cutting two pieces of length 2 earns $5+5=\mathbf{10}$. So a simple rule can fail on a small instance, and one counterexample is enough to refute it.
> >
> > What does not fail is checking every possibility for the first piece. We build that method below, and it needs no guess about which piece looks best.

### Conceptual Why + Worked Example

#### Why enumerating choices works

Every complete way to cut a rod of length $r$ starts with some first piece, of length $i$ where $1\le i\le r$. Group all complete solutions by that first piece. Within one group, the first piece earns $p[i]$, and the rest of the solution is a way to cut the leftover rod of length $r-i$. The best overall solution is therefore the best group, and the best solution in a group is $p[i]$ plus the best way to cut the leftover.

The words "the best way to cut the leftover" are a smaller copy of the original problem. The leftover cares only about **how long it is**, not about how the earlier pieces were chosen. That fact is what makes $r$ a good state.

> **State** = the information the remaining decisions depend on, and nothing the remaining decisions ignore.

A state is good when two different histories that reach the same state have identical futures: the same remaining options and the same best future value. Convenience for indexing an array is not the test.

```mermaid
graph TD
R4["R(4): best revenue from a rod of length 4"]
R4 -->|"first piece 1, earns 1"| R3["R(3)"]
R4 -->|"first piece 2, earns 5"| R2["R(2)"]
R4 -->|"first piece 3, earns 8"| R1["R(1)"]
R4 -->|"first piece 4, earns 9"| R0["R(0) = 0, nothing left"]
```

Each arrow is one choice. Its label shows the immediate gain, and its target is the smaller state that remains. The recurrence says: take the best of (gain + value of the target).

#### The recipe, with the rod worked through

**Step 1: Name the state in a sentence.**  
Let $R(r)$ = the maximum revenue obtainable from a rod of length $r$.  
*Why:* a precise sentence tells you what every table entry means, and you will need it to check each later step.

**Step 2: Settle the smallest states first (base cases).**  
$R(0)=0$: a rod of length 0 has no pieces to sell, so it earns nothing.  
*Why now, not last:* every complete cutting ends by using up the rod, so every path through the recurrence lands on $R(0)$. Its value feeds into every answer.

**Step 3: Enumerate every choice for one decision.**  
For $r\ge 1$, the first piece has length $i\in\{1,\dots,r\}$. Choice $i$ earns $p[i]$ and leaves state $r-i$.  
*Why $i\ge1$:* a piece of length 0 would leave the state unchanged ($R(r)$ would call $R(r)$), and the recursion would never end. Each choice must lead to a strictly smaller state.  
*Why $i$ up to $r$:* $i=r$ means "sell the whole rod uncut," which is a real option.

**Step 4: Combine the choices.**  
We want the best, so take the maximum:

$$
R(r)=\max_{1\le i\le r}\bigl(p[i]+R(r-i)\bigr)\quad (r\ge 1),\qquad R(0)=0.
$$

**Step 5: Locate the answer.**  
The original question is a rod of length $n$, so the answer is $R(n)$. It lives at the state that describes the full, untouched instance.

#### Computing the table

Each $R(r)$ uses only smaller states, so we fill $r=0,1,2,3,4$ in order.

| $r$ | choices (first piece $i$: $p[i]+R(r-i)$) | $R(r)$ |
| --- | --- | --- |
| 0 | none (base case) | 0 |
| 1 | $i{=}1$: $1+R(0)=1$ | 1 |
| 2 | $i{=}1$: $1+R(1)=2$; $i{=}2$: $5+R(0)=5$ | 5 |
| 3 | $i{=}1$: $1+R(2)=6$; $i{=}2$: $5+R(1)=6$; $i{=}3$: $8+R(0)=8$ | 8 |
| 4 | $i{=}1$: $1+R(3)=9$; $i{=}2$: $5+R(2)=10$; $i{=}3$: $8+R(1)=9$; $i{=}4$: $9+R(0)=9$ | **10** |

The answer is $R(4)=10$, which matches the entry prediction.

#### The same recipe as a loop

```python
def rod(p, n):                 # p[i] = price of a piece of length i
    R = [0] * (n + 1)          # R[0] = 0 is the base case
    for r in range(1, n + 1):  # smaller states are filled before larger
        best = float("-inf")
        for i in range(1, r + 1):         # every first piece
            best = max(best, p[i] + R[r - i])
        R[r] = best
    return R[n]                # the answer lives at state n
```

**Cost.** There are $n$ states, and state $r$ has $r$ choices. The total work is $\sum_{r=1}^{n} r = \tfrac{n(n+1)}{2}=\Theta(n^2)$. This is the "states × work per state" rule, adjusted because the work per state varies.

### Faded Example

**Problem (stairs with fees).** Steps are numbered $0,1,\dots,n$. Step 0 is the ground. Whenever you land on step $k$ you pay $c[k]$, and $c[0]=0$. From any step you climb either 1 or 2 steps. Find the minimum total paid to land on step $n$.

Data: $n=4$, $c=[0,\,3,\,2,\,4,\,1]$ for steps $0$ to $4$.

Here is the first step, done for you:

1. **State.** $F(k)$ = the minimum total paid to land on step $k$.

You fill in the rest. This time enumerate the **last** climb instead of the first.

2. Base case $F(0)=\ ?$
3. What are the possible last climbs into step $k$, and which state does each come from?
4. Write $F(k)$ for $k\ge2$.
5. Step 1 is special. Which choice is missing, and what is $F(1)$?
6. Compute $F(2),F(3),F(4)$ and say where the answer lives.

> [!question] Fill in steps 2 to 6, then open the key.
>
> > [!check]- Answer & Why  
> > 2. $F(0)=0$. You start on the ground and pay nothing, and every path begins here.  
> > 3. The last climb into step $k$ was 1 step (from $k-1$) or 2 steps (from $k-2$). Whichever it was, you pay $c[k]$ to land.  
> > 4. $F(k)=c[k]+\min\bigl(F(k-1),\,F(k-2)\bigr)$ for $k\ge2$. The state is just the step you are standing on, because the cost of finishing the *earlier* part depends only on where that part ends.  
> > 5. The 2-step choice would come from step $-1$, which does not exist, so only the 1-step choice remains: $F(1)=c[1]+F(0)=3$. This is a second base case, forced by the boundary.  
> > 6. $F(2)=2+\min(3,0)=2$. $F(3)=4+\min(2,3)=6$. $F(4)=1+\min(6,2)=3$. The answer lives at $F(n)=F(4)=\mathbf{3}$, from the path $0\to2\to4$ paying $2+1$.

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Concrete check on rod cutting |
| --- | --- | --- |
| **State too small** | Two histories share a state but have different futures, so the table mixes them up. | Take the state "number of pieces cut so far." After one piece, "1 piece" could mean a length-1 piece (3 left, best future 8) or a length-2 piece (2 left, best future 5). Same state, different futures. |
| **State too big** | The recurrence is right but states never repeat, so memoization saves nothing. | Take the state "the ordered list of pieces so far." Fully cutting length $n$ in order gives $2^{n-1}$ possibilities (each of the $n-1$ gaps between unit marks is cut or not), so states almost never coincide. |
| **Wrong base case** | Every path ends at the base, so the error is added to every answer. | Set $R(0)=1$ by mistake: every complete cutting passes through $R(0)$ exactly once, so every answer is 1 too large. For $r\ge1$ the table gives $R'(r)=R(r)+1$, and $R'(4)=11$. |
| **Missing base case** | The recursion has nothing to stop at, or reads an undefined entry. | Without $R(0)$, the choice $i=r$ looks up $R(0)$ and fails. |
| **Choices not exhaustive** | The "best" is the best of an incomplete list. | If the loop stops at $i=r-1$, then $R(1)$ has no choices and stays $-\infty$. |
| **Choice does not shrink the state** | The recursion never terminates. | Allowing $i=0$ makes $R(r)$ call $R(r)$. |
| **Answer read from the wrong place** | The table is right but you report the wrong cell. | Reporting $R(0)$ instead of $R(n)$ reports the empty rod. |

**Two cautions.** The recipe assumes the leftover problem really is independent of how you got there; if it is not, the state is too small, which is the first row. The next unit proves, rigorously, why a recurrence built this way is correct. Here our job is to write it down carefully.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted: counting, not maximizing)  
> A strip of length $n$ is covered by tiles: squares of length 1 and dominoes of length 2. Count the different tilings. For example, a strip of length 2 has 2 tilings (two squares, or one domino). Define the state, base cases, recurrence, and answer location, and compute the count for $n=5$.
>
> > [!check]- Answer & Why  
> > **State.** $T(r)$ = the number of ways to tile a strip of length $r$.  
> > **Choices.** The first tile is a square (leaving length $r-1$) or a domino (leaving length $r-2$).  
> > **Recurrence.** $T(r)=T(r-1)+T(r-2)$ for $r\ge2$. We **add** because we are counting, and adding is correct because the two groups never overlap: a tiling starts with exactly one of the two tile kinds.  
> > **Base cases.** $T(0)=1$: the empty strip has exactly one tiling, the one using no tiles. Setting it to 0 would make every count 0. $T(1)=1$: only a square fits, and the domino choice would reach length $-1$, which does not exist.  
> > **Table.** $T(0..5)=1,1,2,3,5,8$.  
> > **Answer.** $T(5)=\mathbf{8}$, at the state for the full strip.

> [!question] Problem 2 (transfer: a new rule on the same rod)  
> Use the same rod prices ($p[1..4]=1,5,8,9$), but now **each cut costs a fee of $f=1$ coin**, and selling the rod uncut costs nothing. Keep the state "length remaining" and write the recurrence. Choosing a first piece shorter than the whole rod requires one cut. Then compute the best revenue for $n=4$.
>
> > [!check]- Answer & Why  
> > **Recurrence.** Choosing first piece $i$ with $i<r$ requires one cut, so it earns $p[i]-f$. Choosing $i=r$ (sell whole) requires no cut and earns $p[r]$. Every later cut is charged inside $R(r-i)$ when that leftover is cut further. So
> >
> > $$
> > R(r)=\max_{1\le i\le r}\bigl(p[i]-f\cdot[\,i<r\,]+R(r-i)\bigr),\qquad R(0)=0,
> > $$
> >
> > where $[\,i<r\,]$ is 1 if the condition holds and 0 otherwise. The state is unchanged: the fee does not depend on history, only on whether this choice cuts, so length remaining is still sufficient.  
> > **Table.**  
> > $R(1)=1$.  
> > $R(2)=\max(5,\ 1-1+R(1))=\max(5,1)=5$.  
> > $R(3)=\max(8,\ 0+R(2)=5,\ 4+R(1)=5)=8$.  
> > $R(4)=\max(9,\ 0+R(3)=8,\ 4+R(2)=9,\ 7+R(1)=8)=\mathbf{9}$.  
> > The fee makes the two-pieces-of-2 solution worth $5+5-1=9$, tying with selling the rod whole. The base case $R(0)=0$ still does its job: it is the only reason "sell whole" can be scored as $p[r]+0$.

### Retention Anchors

**Decision triggers**

- A question asks for best, smallest, largest, or a count over a sequence of decisions, and what remains after a decision looks like a smaller version of the same question: write a recurrence by enumerating choices.
- You cannot decide what to index by: ask "what must I know to finish, and nothing more?" and make that the state.

**Invariants to check on every recurrence**

- **State test:** two histories reaching the same state must have the same remaining options and the same best future value.
- **Completeness:** every possible first (or last) decision appears in the list, including the "use everything at once" option.
- **Progress:** every choice leads to a strictly smaller state, so the recursion terminates.
- **Cost:** (number of states) × (work per state), summed if the work varies by state.

**Common error traps**

| Trap | Counter |
| --- | --- |
| "I'll pick the state that is easiest to index." | Indexability is not the test; sufficiency for the future is. |
| "Base cases are details; fill them in last." | Settle them second: every path ends there, and a wrong one shifts every answer. |
| "Max works for every problem." | Use max or min for best, sum for counting disjoint cases. |
| "The answer is the last table cell I computed." | Locate it from the original question: the state describing the full instance. |
