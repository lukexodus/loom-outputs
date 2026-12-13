## One-dimensional DP: weighted intervals and coin change

### Advance Organizer

**Goal.** By the end you can:

1. Derive and prove $OPT(j)=\max\bigl(OPT(j-1),\; w_j+OPT(p(j))\bigr)$ from a blank page.
2. Find the "predecessor" $p(j)$ quickly with binary search.
3. Build a coin system where the greedy rule fails but dynamic programming (DP) gives the right answer.

**Refreshers (one sentence each).**

- *Proving a DP correct (ch09.it03):* show that an optimal solution contains optimal solutions to smaller subproblems (cut-and-paste), then use induction over the order in which subproblems are solved.
- *Greedy and stays-ahead (ch08.it01):* greedy commits to one choice at a time, and a stays-ahead argument shows by induction that after $k$ choices it is never behind any other solution.
- *Binary search (ch03.it05):* keep an interval whose boundary is guarded by an invariant, so each step halves the interval and the cost is $O(\log n)$.

**When this procedure applies.** Use it when you want the best value over many choices and can name **one number** that captures "what is still undecided". Here that number is either a job index $j$ or a remaining amount $a$. That is why the unit is called one-dimensional. Each recurrence below follows the same six moves:

1. Name the state.
2. List every possible last (or first) decision.
3. Notice that each decision leaves a smaller instance of the same problem.
4. Write the base cases.
5. Fill the table in increasing order.
6. Prove two inequalities: every solution is covered by some case, and every case yields a real solution.

> [!question] Entry Prediction  
> You have two jobs. Job A runs during $[0,5)$ and pays $1$. Job B runs during $[1,9)$ and pays $10$. A *half-open* interval $[s,f)$ includes its start time but not its end time, so a job ending at 5 and another starting at 5 do **not** overlap. Two jobs that do not overlap are called *compatible*. You can only take compatible jobs, and you want to maximize total pay.
>
> The earliest-finish-first rule from ch08.it01 picks whichever remaining compatible job finishes first. What total does it earn here? What is the best possible total? In one sentence, say what the stays-ahead proof was counting that no longer matches what we want.

> [!check]- Answer & Why  
> Job A finishes at 5, before B finishes at 9, so the rule takes A. A and B overlap on $[1,5)$, so B is now blocked. The rule earns $1$, but taking B alone earns $10$.
>
> The stays-ahead proof counted **how many** jobs were chosen: "after $k$ picks, greedy's $k$-th job finishes no later than anyone else's." That works when every job is worth the same, because more jobs means more value. With weights, one slow, valuable job can outweigh many quick, cheap ones. Finishing early no longer implies being better, so the rule's guarantee is gone. This is the first misconception to discard: **adding weights breaks earliest-finish-first.**

### Conceptual Why + Worked Example

#### Setting up the weighted problem

The input is $n$ jobs. Job $i$ has a start $s_i$, a finish $f_i > s_i$, and a positive weight $w_i$. The output is a set of pairwise compatible jobs with maximum total weight.

**Step 1: sort by finish time**, so $f_1\le f_2\le\dots\le f_n$. This looks like a ch08 habit, but here it does a different job. It makes the jobs compatible with job $j$ form a *prefix* of the earlier jobs.

**Step 2: define the predecessor.** Let $p(j)$ be the largest index $i<j$ with $f_i\le s_j$, or $0$ if no such job exists. Index $0$ is a *sentinel*, a placeholder meaning "no job", and we define $OPT(0)=0$.

**Fact.** For $i<j$, job $i$ is compatible with job $j$ exactly when $i\le p(j)$.

*Proof.*

- If $i\le p(j)$, then $f_i\le f_{p(j)}\le s_j$ because of the sorting. Job $i$ ends before $j$ starts, so they are compatible.
- If $p(j)<i<j$, then $p(j)$ being the *largest* qualifying index means $f_i>s_j$. Also $s_i<f_i\le f_j$. So $i$ starts before $j$ ends and ends after $j$ starts, which means they overlap. $\blacksquare$

**Step 3: define the state.** Let $OPT(j)$ be the maximum weight of a compatible set using only jobs $1,\dots,j$. The answer to the whole problem is $OPT(n)$.

#### Deriving the recurrence by enumerating the last choice

Take an optimal set $S$ for jobs $1..j$. Job $j$ is either in it or not, and these are the only two possibilities.

- **Skip.** If $j\notin S$, then $S$ uses only jobs $1..j-1$, so $w(S)\le OPT(j-1)$.
- **Take.** If $j\in S$, every other member of $S$ is compatible with $j$, so by the Fact it lies in $1..p(j)$. Those members are also compatible with each other. So $S\setminus\{j\}$ has weight at most $OPT(p(j))$, and $w(S)\le w_j+OPT(p(j))$.

That gives $OPT(j)\le\max(\dots)$. For the other direction, both options can actually be achieved:

- An optimal set for $1..j-1$ is also allowed for $1..j$.
- An optimal set $T$ for $1..p(j)$ plus job $j$ is compatible by the Fact. This is the cut-and-paste step: we paste a best prefix solution next to $j$.

So $OPT(j)\ge\max(\dots)$ too, and

$$
OPT(j)=\max\bigl(OPT(j-1),\; w_j+OPT(p(j))\bigr),\qquad OPT(0)=0.
$$

**Why the table is right.** Let $T[j]$ be what the loop computes, using $T[j]=\max(T[j-1],\,w_j+T[p(j)])$. We show $T[j]=OPT(j)$ by strong induction on $j$. The base case is $T[0]=0=OPT(0)$. For the step, $j-1$ and $p(j)$ are both smaller than $j$, so the **induction hypothesis** gives $T[j-1]=OPT(j-1)$ and $T[p(j)]=OPT(p(j))$. Substituting these makes $T[j]$ equal to the right side of the recurrence, which is $OPT(j)$.

#### Worked example: six jobs, already sorted by finish time

| job $j$ | $s_j$ | $f_j$ | $w_j$ |
| --- | --- | --- | --- |
| 1 | 1 | 4 | 5 |
| 2 | 3 | 5 | 1 |
| 3 | 0 | 6 | 12 |
| 4 | 4 | 7 | 4 |
| 5 | 3 | 9 | 6 |
| 6 | 5 | 10 | 3 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 222" role="img" width="100%">  
 <title>(svg_diagram) Six weighted intervals on a time axis from 0 to 10; the dashed line marks the start of job 6</title>  
 <rect x="0" y="0" width="580" height="222" fill="`#ffffff`" />  
 <g stroke="`#dddddd`" stroke-width="1">  
 <line x1="40" y1="14" x2="40" y2="196" /><line x1="90" y1="14" x2="90" y2="196" />  
 <line x1="140" y1="14" x2="140" y2="196" /><line x1="190" y1="14" x2="190" y2="196" />  
 <line x1="240" y1="14" x2="240" y2="196" /><line x1="340" y1="14" x2="340" y2="196" />  
 <line x1="390" y1="14" x2="390" y2="196" /><line x1="440" y1="14" x2="440" y2="196" />  
 <line x1="490" y1="14" x2="490" y2="196" /><line x1="540" y1="14" x2="540" y2="196" />  
 </g>  
 <g fill="`#cfd8dc`" stroke="`#455a64`" stroke-width="1.5">  
 <rect x="90" y="24" width="150" height="22" />  
 <rect x="190" y="52" width="100" height="22" />  
 <rect x="40" y="80" width="300" height="22" />  
 <rect x="240" y="108" width="150" height="22" />  
 <rect x="190" y="136" width="300" height="22" />  
 <rect x="290" y="164" width="250" height="22" />  
 </g>  
 <g font-family="sans-serif" font-size="12" fill="`#111111`">  
 <text x="96" y="40">job 1 (w=5)</text>  
 <text x="196" y="68">job 2 (w=1)</text>  
 <text x="46" y="96">job 3 (w=12)</text>  
 <text x="246" y="124">job 4 (w=4)</text>  
 <text x="196" y="152">job 5 (w=6)</text>  
 <text x="296" y="180">job 6 (w=3)</text>  
 </g>  
 <line x1="290" y1="14" x2="290" y2="196" stroke="`#c62828`" stroke-width="1.5" stroke-dasharray="5,4" />  
 <text x="296" y="11" font-family="sans-serif" font-size="11" fill="`#c62828`">s6 = 5: jobs 1, 2 end by here, so p(6) = 2</text>  
 <line x1="40" y1="196" x2="540" y2="196" stroke="`#455a64`" stroke-width="1.5" />  
 <g font-family="sans-serif" font-size="11" fill="`#111111`" text-anchor="middle">  
 <text x="40" y="212">0</text><text x="90" y="212">1</text><text x="140" y="212">2</text>  
 <text x="190" y="212">3</text><text x="240" y="212">4</text><text x="290" y="212">5</text>  
 <text x="340" y="212">6</text><text x="390" y="212">7</text><text x="440" y="212">8</text>  
 <text x="490" y="212">9</text><text x="540" y="212">10</text>  
 </g>  
</svg>

Reading the picture for job 6: only jobs 1 and 2 have finished by time 5, and job 2 is the later of them. So $p(6)=2$. Job 4 ends at 7, so it overlaps job 6.

Now fill the table in increasing $j$. Each row needs only entries from earlier rows, so the order is safe. Each row compares **skip** $=OPT(j-1)$ against **take** $=w_j+OPT(p(j))$.

| $j$ | $p(j)$ | skip | take | $OPT(j)$ | why |
| --- | --- | --- | --- | --- | --- |
| 0 | – | – | – | 0 | base case |
| 1 | 0 | 0 | $5+0=5$ | 5 | nothing ends by time 1, so take adds to $OPT(0)$ |
| 2 | 0 | 5 | $1+0=1$ | 5 | job 2 starts at 3, before job 1 ends at 4, so $p(2)=0$ |
| 3 | 0 | 5 | $12+0=12$ | 12 | job 3 starts at 0, so nothing precedes it |
| 4 | 1 | 12 | $4+5=9$ | 12 | job 1 ends at 4, exactly when job 4 starts, so they touch but are compatible |
| 5 | 0 | 12 | $6+0=6$ | 12 | job 5 starts at 3, before every finish time |
| 6 | 2 | 12 | $3+5=8$ | 12 |  |

The answer is $OPT(6)=12$, which is job 3 alone. **Earliest-finish-first** would take job 1 (finishes at 4), then job 4 (the earliest-finishing job that starts at or after 4), for a total of $9$. So the rule loses here.

```mermaid
graph TD
  O6["OPT(6)"] -->|skip| O5["OPT(5)"]
  O6 -->|"take, p(6)=2"| O2["OPT(2)"]
  O5 -->|skip| O4["OPT(4)"]
  O5 -->|"take, p(5)=0"| O0["OPT(0) = 0"]
  O4 -->|skip| O3["OPT(3)"]
  O4 -->|"take, p(4)=1"| O1["OPT(1)"]
  O3 -->|skip| O2
  O3 -->|"take, p(3)=0"| O0
  O2 -->|skip| O1
  O2 -->|"take, p(2)=0"| O0
  O1 -->|"skip or take, p(1)=0"| O0
```

This diagram shows why order matters. Every arrow points to a smaller index. Several states ($OPT(0)$, $OPT(1)$, $OPT(2)$) are reached from multiple parents, so a plain recursive version would recompute them again and again. This is the overlapping-subproblems problem from the Fibonacci example, and the table, filled from small $j$ to large, computes each state once. The cost is then (number of states) $\times$ (work per state), which is $n\times O(1)$.

#### Finding $p(j)$ fast: predecessor lookup by binary search

Computing $p(j)$ by scanning backwards costs $O(n)$ per job and $O(n^2)$ overall. Because the finish times are sorted, we can do better. We want the **largest index whose finish time is $\le s_j$**. The test "$f_i\le s_j$" is true for a prefix of indices and false afterward, which is the boundary shape binary search needs. Store $f$ with a dummy value at position 0 so that real jobs sit at positions $1..n$:

```python
def pred(f, n, s):             # f[1..n] sorted ascending; return largest i with f[i] <= s, else 0
    lo, hi = 0, n              # invariant: lo == 0 or f[lo] <= s;  hi == n or f[hi+1] > s
    while lo < hi:
        mid = (lo + hi + 1) // 2   # upper middle, so lo = mid always makes progress
        if f[mid] <= s:
            lo = mid           # mid is good; the answer is at least mid
        else:
            hi = mid - 1       # mid is bad; the answer is below mid
    return lo
```

- **Invariant.** The answer always lies in $[lo,hi]$, with everything at or below $lo$ passing the test and everything above $hi$ failing it.
- **Termination.** The variant $hi-lo$ is a nonnegative integer. Since $lo<hi$, the upper middle satisfies $lo<mid\le hi$. So $lo=mid$ strictly increases $lo$, and $hi=mid-1$ strictly decreases $hi$.
- **Exit.** At exit $lo=hi$, the interval has one element, and that element is the answer.

Trace for job 6 with $f=[\_,4,5,6,7,9,10]$ and $s=5$:

| $lo$ | $hi$ | $mid$ | $f[mid]\le5$? | next |
| --- | --- | --- | --- | --- |
| 0 | 6 | 3 | $6\le5$ no | $hi=2$ |
| 0 | 2 | 1 | $4\le5$ yes | $lo=1$ |
| 1 | 2 | 2 | $5\le5$ yes | $lo=2$ |

The result is $p(6)=2$, which matches the picture. Total cost: sorting is $O(n\log n)$, the $n$ predecessor lookups are $O(n\log n)$, and the table is $O(n)$. So the whole algorithm is $O(n\log n)$.

#### Coin change: the same shape with a different state

Now a different problem. We have coin values $d_1,\dots,d_k$ (positive integers, unlimited supply of each) and a target amount $A$. We want the **fewest coins that add up to exactly $A$**. By default we assume a coin of value $1$ exists, so every amount is reachable. Section "Boundary Conditions" covers what happens without it.

Start concrete with coins $\{1,3,4\}$ and $A=6$. The greedy rule is "repeatedly take the largest coin that fits." It gives $4+1+1$, which is $3$ coins. But $3+3$ is only $2$ coins. This is the second misconception to discard: **greedy coin change is right only for some coin systems**, not for the problem in general.

For the DP, ask what the remaining decisions depend on. After choosing some coins, only the **remaining amount** matters, not which coins were used. So the state is the amount $a$. Let $C(a)$ be the fewest coins making exactly $a$, with $C(0)=0$ (zero coins make zero).

Enumerate every possible first coin $d\le a$. After taking it, we need $a-d$ more, which is a smaller instance of the same problem:

$$
C(a)=1+\min_{d\in\text{coins},\ d\le a} C(a-d)\qquad(a\ge1).
$$

**Proof sketch.**

- *Covered:* take an optimal solution for $a$ and pick any coin $d$ in it. Removing that coin leaves a solution for $a-d$ using one fewer coin. If it were not optimal for $a-d$, we could replace it with a better one and beat the optimum for $a$ (cut-and-paste). So the optimum is at least $1+C(a-d)$ for that $d$, hence at least the minimum over all $d$.
- *Achievable:* for every $d\le a$, an optimal solution for $a-d$ plus one coin $d$ is a valid solution for $a$.
- *Induction:* $a-d<a$, so strong induction over amounts justifies using the already-computed $C(a-d)$.

Table for $\{1,3,4\}$:

| $a$ | candidates $C(a-d)$ | $C(a)$ |
| --- | --- | --- |
| 0 | – | 0 |
| 1 | $C(0)=0$ | 1 |
| 2 | $C(1)=1$ | 2 |
| 3 | $C(2)=2,\ C(0)=0$ | 1 |
| 4 | $C(3)=1,\ C(1)=1,\ C(0)=0$ | 1 |
| 5 | $C(4)=1,\ C(2)=2,\ C(1)=1$ | 2 |
| 6 | $C(5)=2,\ C(3)=1,\ C(2)=2$ | 2 |

$C(6)=2$, so DP beats greedy. The cost is (number of states) $\times$ (work per state) $=(A+1)\times k$, which is $O(kA)$.

**Building a failing system on purpose.** Take coins $\{1,k,k+1\}$ with $k\ge3$ and amount $2k$.

- Greedy takes $k+1$ first, leaving $k-1$, which is smaller than $k$. It must then use $k-1$ ones, for $k$ coins in total.
- The optimum is $k+k$, which is $2$ coins.

For $k=3$ this is the example above. For $k=5$ it is $\{1,5,6\}$ with $A=10$, where greedy uses $5$ coins and the best is $2$. The trick: the biggest coin leaves a remainder that the smaller coins cannot cover efficiently.

### Faded Example

**Part A: weighted intervals.** Four jobs, already sorted by finish time:

| $j$ | $s_j$ | $f_j$ | $w_j$ |
| --- | --- | --- | --- |
| 1 | 0 | 2 | 4 |
| 2 | 1 | 3 | 5 |
| 3 | 2 | 5 | 6 |
| 4 | 4 | 6 | 7 |

Already done: $p(1)=0,\ p(2)=0,\ OPT(0)=0,\ OPT(1)=4,\ OPT(2)=5$.

> [!question]  
> Find $p(3)$ and $p(4)$, then compute $OPT(3)$ and $OPT(4)$. For each $OPT$, write both the skip value and the take value before choosing the max.

> [!check]- Answer & Why
>
> - $p(3)=1$. Job 1 ends at 2, exactly when job 3 starts at 2, so $f_1\le s_3$ holds because the intervals only touch. Job 2 ends at 3, after job 3 starts, so it is not a predecessor.
> - $p(4)=2$. Job 2 ends at 3, which is $\le 4$. Job 3 ends at 5, which is $>4$, so it overlaps job 4. The largest qualifying index is 2.
> - $OPT(3)$: skip $=OPT(2)=5$. Take $=6+OPT(1)=10$. So $OPT(3)=10$.
> - $OPT(4)$: skip $=OPT(3)=10$. Take $=7+OPT(2)=12$. So $OPT(4)=12$.
>
> The take branch for job 4 uses $OPT(2)$, **not** $OPT(3)$. Job 3 overlaps job 4, and skipping past it is exactly what $p(4)$ encodes. A common slip is to write $w_4+OPT(3)$, which would allow overlapping jobs.

**Part B: coins.** Coins $\{1,4,6\}$, amount $A=8$. Already done: $C(0)=0,\ C(1)=1,\ C(2)=2,\ C(3)=3,\ C(4)=1$.

> [!question]  
> Compute $C(5),C(6),C(7),C(8)$, listing only the coins $d\le a$ as candidates each time. Then say how many coins greedy uses for $8$.

> [!check]- Answer & Why
>
> - $C(5)$: coins $1$ and $4$ fit. $1+\min(C(4),C(1))=1+\min(1,1)=2$. Coin 6 does not fit, so it is not a candidate.
> - $C(6)$: coins $1,4,6$ all fit. $1+\min(C(5),C(2),C(0))=1+\min(2,2,0)=1$.
> - $C(7)$: $1+\min(C(6),C(3),C(1))=1+\min(1,3,1)=2$.
> - $C(8)$: $1+\min(C(7),C(4),C(2))=1+\min(2,1,2)=2$, which is $4+4$.
>
> Greedy takes $6$, then $1$, then $1$, for **3** coins. This system is another failure case: the biggest coin leaves a remainder of $2$ that only the unit coin can cover.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| Not sorting by finish time | The Fact breaks: compatible earlier jobs need not form a prefix, so $OPT(p(j))$ is meaningless | Sort by $f$ first. Sorting by start time does **not** give a prefix property |
| Using $f_i<s_j$ instead of $f_i\le s_j$ | Touching jobs are wrongly treated as conflicts, and the answer can be too small | Match the interval convention. Here intervals are half-open, so $\le$ |
| Forgetting the sentinel | $p(j)=0$ has nothing to read | Define $OPT(0)=0$ and use index 0 for "no predecessor" |
| Writing take as $w_j+OPT(j-1)$ | Allows overlapping jobs | Take must jump to $p(j)$ |
| No coin of value 1 | Some amounts are unreachable, e.g. coins $\{4,6\}$ and $A=7$ | Define $C(a)=\infty$ when unreachable. Only consider $d\le a$, and let $1+\infty=\infty$ |
| Same coin allowed only once | Our recurrence reuses coins freely, so it solves a different problem | The state would have to remember more than one number, which is outside this unit |
| Calling recursion without a cache | $OPT(j)$ calls $OPT(j-1)$ and $OPT(p(j))$. If $p(j)=j-2$ for many $j$, the call tree grows like Fibonacci, which is exponential | Memoize, or fill the table bottom-up |
| Concluding "greedy is always wrong" | $\{1,5,10,25\}$ works with greedy | Greedy works for *some* systems, but only a proof (or exhaustive check) can show it. DP is correct for all of them |

When all weights are equal, the weighted recurrence still gives the right answer, and earliest-finish-first happens to be correct too. The DP does not need that luck.

### Exit Check (Unassisted Problem & Transfer)

**Problem 1 (unassisted).** Do not look back at the worked example. Five jobs, sorted by finish time:

| $j$ | $s_j$ | $f_j$ | $w_j$ |
| --- | --- | --- | --- |
| 1 | 0 | 3 | 2 |
| 2 | 1 | 4 | 5 |
| 3 | 3 | 6 | 4 |
| 4 | 4 | 7 | 6 |
| 5 | 6 | 8 | 3 |

> [!question]  
> (a) Write the recurrence from memory. (b) Compute $p(1..5)$ and $OPT(0..5)$. (c) What total does earliest-finish-first get?

> [!check]- Answer & Why  
> (a) $OPT(0)=0$ and $OPT(j)=\max(OPT(j-1),\,w_j+OPT(p(j)))$.
>
> (b) $p=(0,0,1,2,3)$, derived as follows:
>
> - Job 1 starts at 0, so $p(1)=0$.
> - $f_1=3>s_2=1$, so $p(2)=0$.
> - $f_1=3\le s_3=3$ (touching) while $f_2=4>3$, so $p(3)=1$.
> - $f_2=4\le s_4=4$ while $f_3=6>4$, so $p(4)=2$.
> - $f_3=6\le s_5=6$ while $f_4=7>6$, so $p(5)=3$.
>
> The table:
>
| $j$ | skip | take | $OPT(j)$ |
| --- | --- | --- | --- |
| 0 | – | – | 0 |
| 1 | 0 | $2+0=2$ | 2 |
| 2 | 2 | $5+0=5$ | 5 |
| 3 | 5 | $4+OPT(1)=6$ | 6 |
| 4 | 6 | $6+OPT(2)=11$ | 11 |
| 5 | 11 | $3+OPT(3)=9$ | 11 |
>
> The answer is $11$.
>
> (c) Earliest-finish-first takes job 1 (finish 3), then job 3 (finish 6, the earliest-finishing job starting at or after 3), then job 5 (finish 8). That totals $2+4+3=9<11$. It misses jobs 2 and 4, which are compatible and together weigh $11$. The recurrence finds them because the take branch for job 4 jumps to $OPT(2)$.

**Problem 2 (novel case).** Stalls stand in a row, and stall $i$ has treasure $v_i$ with $v=[3,7,4,6,5]$ for stalls $1..5$. You may collect from any set of stalls **with no two adjacent**, and you want maximum total treasure.

> [!question]  
> Using the same method, name the state, derive the recurrence, give base cases, and compute the answer. Which job-scheduling quantity plays the role of $p(j)$?

> [!check]- Answer & Why  
> **State:** $R(j)$ is the best total using only stalls $1..j$.
>
> **Last decision:** skip stall $j$ and get $R(j-1)$, or take it. Taking stall $j$ forbids stall $j-1$, so the rest must come from stalls $1..j-2$.
>
> **Recurrence:** $R(j)=\max\bigl(R(j-1),\,v_j+R(j-2)\bigr)$. Base cases are $R(0)=0$ and $R(1)=v_1$.
>
> **Values:** $R(2)=\max(3,7)=7$, $R(3)=\max(7,\,4+3)=7$, $R(4)=\max(7,\,6+7)=13$, $R(5)=\max(13,\,5+7)=13$. The answer is **13**.
>
> The role of $p(j)$ is played by $j-2$, the last stall compatible with stall $j$. The correctness proof has the same two halves as before: every solution either skips or takes the last stall, and each case's rest is an optimal solution to a smaller prefix.

### Retention Anchors

**Decision triggers.**

- "Best value, and each item is either in or out" suggests: name a one-number state and enumerate the last choice.
- "Items carry weights" suggests: drop earliest-finish-first and check the recurrence.
- "Exact amount, minimum coins" suggests: state $=$ remaining amount, and try every coin $d\le a$.
- "Greedy seems to work" suggests: try small counterexamples such as $\{1,k,k+1\}$ with amount $2k$, because greedy is a property of the coin system.

**Invariants and facts to keep.**

- After sorting by finish time, the jobs compatible with $j$ among earlier jobs are exactly $1..p(j)$.
- $OPT(j)$ is the best over jobs $1..j$. The recurrence is $\max(OPT(j-1),\,w_j+OPT(p(j)))$, with $OPT(0)=0$.
- Binary search for $p(j)$: everything at or below $lo$ has $f\le s_j$, and everything above $hi$ has $f>s_j$.
- Cost = (number of states) $\times$ (work per state). Weighted intervals: $O(n\log n)$ total. Coins: $O(kA)$.
- Correctness has two halves: every solution falls into some case (upper bound), and every case yields a real solution (lower bound). Strong induction over the table order ties them together.

**Error traps.**

- Using $OPT(j-1)$ in the take branch instead of $OPT(p(j))$.
- Using strict inequality $f_i<s_j$ when touching intervals are allowed.
- Forgetting the sentinel $OPT(0)=0$, or forgetting unreachable amounts when no coin has value $1$.
- Believing "greedy worked on my example, so it works on the system."
