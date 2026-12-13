## Chapter 9 Synthesis: Dynamic Programming

The chapter is one chain of questions: **What must I remember? What can I do next? Why is that right? In what order do I compute it, and at what cost?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Best value or count over a series of decisions"]
    S["State: what must I know to finish?"]
    SH["State shape: prefix, two prefixes, interval, subset, tree node, capacity"]
    C["Enumerate every possible first or last choice"]
    R["Recurrence plus base cases"]
    OV{"Same state requested many times?"}
    DC["Plain recursion is enough"]
    DP["Memoize or tabulate"]
    AC["Every choice leads to a smaller state"]
    ORD["Valid fill order: dependencies first"]
    OS["Optimal substructure: cut-and-paste"]
    PF["Correctness by induction over the order"]
    COST["Cost: sum over states of work per state"]
    PP["Table indexed by a numeric value: pseudo-polynomial"]
    TB["Traceback recovers the actual solution"]
    G["Greedy-choice property too? Greedy may replace DP"]

    Q --> S
    S --> SH
    S --> C
    C --> R
    R --> OV
    OV -->|No| DC
    OV -->|Yes| DP
    R --> AC
    AC --> ORD
    ORD --> DP
    R --> OS
    OS --> PF
    C -->|"all cases covered"| PF
    ORD --> PF
    OS --> G
    SH --> COST
    DP --> COST
    COST --> PP
    DP --> TB
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Plain divide and conquer** vs **DP** | Subproblems do not repeat (merge sort) | The same state is requested repeatedly (Fibonacci) | A useless cache, or exponential running time |
| **Memoization** vs **tabulation** | Only some states are reachable, or the order is awkward to write | Most states are needed and the order is clear | Deep recursion, or reading a cell before it is filled |
| **Greedy** vs **DP** | You have *proved* a greedy-choice property | A locally attractive choice can block a better total | Wrong answers that still pass the samples |
| **Unlimited-use items** vs **use-once items** | State is the remaining amount $a$ | State is $(i, a)$: items considered and amount left | Silently reusing an item |
| **$OPT(p(j))$** vs **$OPT(j-1)$** | You *take* job $j$ | You *skip* job $j$ | Schedules that contain overlapping jobs |
| **LCS** vs **edit distance** | You want the longest shared subsequence (maximize) | You want the fewest edits (minimize) | Wrong borders, or a diagonal step that is not allowed |
| **Prefix state** vs **interval state** | What remains is anchored at one end | A choice leaves pieces that can start and end anywhere | Some legal solutions are never considered |
| **Subset state** vs **tree state** | *Which* items are left matters and they have no order | Choosing a node splits the rest into independent subtrees | Exponential states where linear would do, or missing information |
| **Overlapping subproblems** vs **optimal substructure** | You are asking whether caching *saves time* | You are asking whether the recurrence is *correct* | Caching a wrong formula, or assuming overlap proves correctness |
| **Polynomial** vs **pseudo-polynomial** | Cost is polynomial in the input's length in bits | Cost is polynomial in a numeric *value* such as $W$ or $A$ | Expecting $\Theta(nW)$ to stay fast when $W$ is enormous |

### Interleaved Practice Set

Before opening an answer, write down the **state**, **choices**, **base cases** and **cost**. Deciding which tool applies is part of the problem.

> [!question] Problem 1: The voucher drawer  
> You hold exactly one voucher of each value $\{1, 5, 6, 9\}$. You must pay **exactly** 12 using as few vouchers as possible.
>
> 1. What happens if you always take the largest voucher that fits?
> 2. Define a state and recurrence.
> 3. A teammate reuses the coin change code, with the remaining amount as the only state. What answer do they get, and why is it wrong?
> 4. Is your algorithm polynomial time?

> [!check]- Answer & Why  
> **1. Greedy gets stuck.** It takes 9, then 1, and has 2 left with no usable voucher. A solution does exist: $1+5+6=12$.
>
> **2. State:** $F(i,a)$ is the fewest vouchers from the first $i$ that total exactly $a$.
>
> $$
> F(i,a)=\min\{F(i-1,a),\; 1+F(i-1,a-d_i)\}
> $$
>
> The second option exists only if $d_i \le a$. Base cases: $F(0,0)=0$, and $F(0,a)=\infty$ for $a>0$. The answer is $F(4,12)=3$.
>
> **3. They get 2**, from $6+6$, but you own only one 6. The amount alone fails the state test: two histories with the same amount left can have different vouchers still available.
>
> **4. No, it is pseudo-polynomial.** It takes $\Theta(nA)$ time, where $A$ is the target amount. $A$ can be written with about $\log_2 A$ bits.
>
> **Units blended:** greedy failure, state choice, knapsack structure, pseudo-polynomial cost.

> [!question] Problem 2: The cleaning gap  
> A studio rents one room. Each booking is (start, finish, fee):
>
> A = (0, 3, 4), B = (2, 5, 6), C = (4, 7, 5), D = (6, 9, 4)
>
> After any booking, the room needs **1 hour of cleaning** before the next can start. Maximize the total fee. What changes from ordinary weighted interval scheduling, and why does the proof still work?

> [!check]- Answer & Why  
> **Only $p(j)$ changes.** It now counts the earlier jobs with $f_i \le s_j - 1$. The jobs are already sorted by finish time, so the compatible ones still form a prefix $1..p(j)$.
>
| $j$ | Job | $p(j)$ | Skip: $OPT(j-1)$ | Take: $w_j+OPT(p(j))$ | $OPT(j)$ |
| --- | --- | --- | --- | --- | --- |
| 1 | A | 0 | 0 | 4 | 4 |
| 2 | B | 0 | 4 | 6 | 6 |
| 3 | C | 1 | 6 | $5+4=9$ | 9 |
| 4 | D | 2 | 9 | $4+6=10$ | **10** |
>
> **Traceback:** D is taken, so jump to $p(4)=2$. B is taken, so jump to 0. The schedule is **{B, D}**.
>
> **Why the proof holds:** every schedule either skips job $j$ or takes it. If it takes $j$, the rest must be a best schedule of $1..p(j)$, because any better one could be pasted in legally.
>
> **Units blended:** one-dimensional DP, traceback, cut-and-paste.

> [!question] Problem 3: The tired courier  
> A courier can earn $r_i$ on day $i$ but may **never work three days in a row**. A teammate writes `best(i, streak)`, where `streak` is the number of consecutive days just worked. To "save memory," they cache results using only `i` as the key.
>
> Is this safe? Give the correct recurrence, fill order, and cost.

> [!check]- Answer & Why  
> **It is not safe.** Suppose day 3 pays 10 and is the last day. Arriving with `streak = 2`, you must rest and earn 0. Arriving with `streak = 0`, you can earn 10. One cache key would hold two different correct values.
>
> **Recurrence,** with $k \in \{0,1,2\}$:
>
> $$
> V(i,k)=\max\{V(i+1,0),\; r_i+V(i+1,k+1)\}
> $$
>
> The work option exists only if $k<2$. Base case: $V(n+1,k)=0$. The answer is $V(1,0)$.
>
> **Fill order:** $i$ from $n$ down to 1, since each day reads only the next day.
>
> **Cost:** $3n$ states times $O(1)$ work gives $\Theta(n)$. The extra variable only triples the table.
>
> **Units blended:** memoization, state sufficiency, fill order, cost.

> [!question] Problem 4: Sort the tools, not the stories  
> Pick a state shape for each, or say DP is not needed.
>
> - (a) Merge a row of sand piles into one. Only **neighbors** may merge, and each merge costs the combined size.
> - (b) Visit 15 delivery stops in any order, starting at a depot, minimizing total travel distance.
> - (c) Invite staff to a party for maximum total fun, never inviting both a person and their direct manager.
> - (d) Find the largest number in an array by splitting it in half recursively.

> [!check]- Answer & Why  
> **(a) Interval $(i,j)$.** The final merge joins two neighboring blocks:
>
> $$
> M(i,j)=\min_{i\le k<j}\,[M(i,k)+M(k+1,j)]+\text{sum}(i..j)
> $$
>
> with $M(i,i)=0$. It takes $\Theta(n^3)$ time, using prefix sums for $\text{sum}(i..j)$.
>
> **(b) Subset plus last stop.** You need to know which stops are done *and* where you are standing. That is $2^n \cdot n$ states with $O(n)$ work each, so $O(n^2 2^n)$. For $n=15$ this is about 7.4 million basic steps, compared with about $1.3 \times 10^{12}$ possible orders.
>
> **(c) Tree node plus flag** (invited or not), assuming the reporting structure is a tree. Each subtree is independent once you know the flag, giving $O(n)$ time.
>
> **(d) No DP.** The halves never overlap, so a cache would never be hit.
>
> **Units blended:** state shapes, overlap, cost.

### Novel Transfer Challenge

> [!question] The symmetrical bracelet  
> A jeweler has a straight strand of $n$ colored beads. It must read the **same from both ends**. She may only **remove** beads, and removing bead $i$ costs $c_i \ge 0$. Kept beads stay in their order.
>
> 1. Define the state and recurrence, including base cases.
> 2. Argue that it is correct.
> 3. Give the fill order, the cost, and how to list which beads to remove.
> 4. A teammate says: "Take the LCS of the strand and its reverse, and remove everything else." Test this on colors **A B B** with removal costs **10, 1, 1**.

> [!check]- Answer & Why  
> **1. State:** $D(i,j)$ is the cheapest cost to make beads $i..j$ symmetrical. What is left after deciding about an end bead is a smaller interval.
>
> - Base cases: an empty interval or a single bead costs 0.
> - Always allowed: $c_i + D(i+1,j)$ (remove the left end) and $c_j + D(i,j-1)$ (remove the right end).
> - Also allowed **if the end colors match**: $D(i+1,j-1)$ (keep both).
>
> $D(i,j)$ is the minimum of the allowed options.
>
> **2. Correctness:**
>
> - **All cases are covered:** either the left end is removed, or the right end is removed, or both are kept.
> - **Keeping both needs matching colors,** because they become the first and last kept beads.
> - **Cut-and-paste:** after the end decision, any cheaper solution for the inner interval could be swapped in. The result stays symmetrical and costs less, contradicting optimality.
> - **Induction** on interval length completes the proof.
>
> **3. Order and cost:** fill by increasing length. There are $\Theta(n^2)$ states with $O(1)$ work each, so $\Theta(n^2)$ time. To recover the removals, record the winning option in each cell and follow it from $D(1,n)$.
>
> **4. The teammate is wrong for unequal costs.** The LCS of ABB and BBA is BB, so their method removes A at a cost of **10**. Removing both B's costs only **2**:
>
> $$
> D(1,3)=\min\{10+D(2,3),\; 1+D(1,2)\}=\min\{10+0,\;1+1\}=2
> $$
>
> LCS maximizes the **number** of beads kept, but the jeweler is minimizing the **cost** of beads removed. Those goals agree when all costs are equal and positive, not in general.
>
> **Units blended:** enumerating choices, interval state, the proof template, fill order, traceback, and the limits of reducing to LCS.
