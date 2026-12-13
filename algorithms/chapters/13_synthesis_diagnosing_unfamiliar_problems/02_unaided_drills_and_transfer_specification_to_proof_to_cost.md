## Unaided drills and transfer: specification to proof to cost

### Advance Organizer

**Goal.** Take a problem you have never seen and, with no hints, produce a complete solution: a precise specification, code, a cost, and a proof. Then audit it. Every earlier chapter trained one piece of this. Here you assemble the pieces under conditions where nobody tells you which technique to use.

**What you already have, one line each:**

- *Diagnosing from structure (ch13.it01):* ask whether the problem has independent pieces, a safe local choice, overlapping subproblems, a hidden graph, or a known problem in disguise.
- *Recursion trees (ch04.it06):* the cost of a recursive routine is the sum, level by level, of (nodes on the level) × (work per node).
- *Loop invariants (ch03.it02):* an **invariant** is a statement that is true before every test of the loop condition. You prove it by initialization, maintenance, and exit.
- *Bellman-Ford (ch10.it03):* the state "how many edges are allowed" turned shortest paths with negative weights into a table-filling problem, so the weights' sign changed which tool applied.
- *Randomized quicksort (ch11.it02):* when a cost is an expectation over coin flips, the answer must say so.

**Four new ideas (the only new vocabulary in this unit):**

1. **Full solution from a blank page:** specification, code, cost, proof, in that order.
2. **Choosing the proof tool** (invariant, induction, exchange, cut-and-paste, contradiction) by the property that holds or fails, not by the problem's name.
3. **Interleaved problems whose surface features mislead:** look-alike problems that need different tools.
4. **Self-audit checklist:** edge cases, termination, base cases, units.

**When to use it.** Whenever a task says "design and justify" instead of "apply method X": exams, interviews, and real code where nobody hands you a name.

> [!question] Entry Prediction  
> Two tasks use the same cast. A meeting has a start $s$ and finish $f$, and occupies the half-open interval $[s,f)$. Two meetings are *compatible* if one finishes at or before the other starts.
>
> **Task P:** choose as many pairwise compatible meetings as possible.  
> **Task Q:** each meeting also has a payoff; choose pairwise compatible meetings with maximum *total payoff*.
>
> A friend proposes one rule for both: "Sort by finish time, scan once, take every meeting compatible with those already taken." Predict whether it solves P, and whether it solves Q. Then test it on Q with A = $[0,10)$ payoff 10, B = $[0,4)$ payoff 1, C = $[5,10)$ payoff 1.

> [!check]- Answer & Why  
> The rule solves P but not Q. On Q's instance the sorted order is B (finish 4), then A and C (both finish 10). The rule takes B, skips A (it starts at 0, before B ends), and takes C (it starts at 5, after B ends). Total payoff is 2, but A alone pays 10.
>
> For P, a *stays-ahead* argument (ch08.it01) shows that the $k$-th meeting the rule takes finishes no later than the $k$-th meeting of any other valid schedule. So the rule never runs out of room before a rival does. That argument tracks only the *count* of meetings, because every meeting is worth exactly 1. With payoffs, "finishes early" no longer means "at least as good", since taking B used room that A's payoff of 10 needed.
>
> The cast of characters is the same, but the property the proof needs (all items equally valuable) holds in P and fails in Q. Remember this: **you choose the tool by the property, not by the story.** Q needs a different tool: each meeting is either taken or skipped, and the rest is a smaller instance of the same problem.

### Conceptual Why + Worked Example

#### Why the pieces come in this order

| Deliverable | Question it answers | What goes wrong if you skip it |
| --- | --- | --- |
| **Specification** (precondition and postcondition) | For which inputs, and what exactly must come back? | You solve a neighbouring problem; edge cases stay invisible. |
| **Diagnosis plus small counterexample hunt** | Which technique's property actually holds? | You commit to a greedy rule that fails on 4 elements. |
| **Code** | What are the steps? | Nothing to analyze. |
| **Cost** | How many unit-cost steps (primitive operations) as a function of input size? | A hidden quadratic ships. |
| **Proof** | Why does the code meet the specification on *every* valid input? | Passing tests is mistaken for being right. |

The order matters because each step feeds the next. The specification defines what the proof must establish. The counterexample hunt costs minutes and can save an hour of proving a false claim. The proof's shape follows from the code's shape.

#### Choosing the proof tool by the property

Every tool below is induction in a different costume. Read the diagram top to bottom: ask the question, find the property, pick the tool.

```mermaid
flowchart TD
  A["Fresh problem: write the spec, then ask structural questions"] --> B{"Does a loop change state step by step?"}
  B -- "yes" --> C["Loop invariant plus variant"]
  A --> D{"Does the instance split into smaller instances of the same problem?"}
  D -- "independent parts" --> E["Strong induction on input size; cost recurrence"]
  D -- "parts overlap" --> F["Define state; recurrence over every first or last choice; cut-and-paste; induction on state order"]
  A --> G{"Does the algorithm commit to one choice and never revisit it?"}
  G -- "a swap into the greedy choice never hurts" --> H["Exchange or stays-ahead"]
  G -- "a small instance breaks the rule" --> I["Counterexample found: abandon greedy"]
  I --> D
  A --> J{"Is the claim an impossibility or a uniqueness?"}
  J -- "yes" --> K["Contradiction"]
```

Pre-training the terms:

- **Variant:** a nonnegative integer quantity that strictly decreases each iteration. It forces termination, since positive integers cannot descend forever.
- **Exchange argument:** take any optimal solution that disagrees with the greedy choice, swap one piece toward greedy, and show the value did not get worse.
- **Cut-and-paste:** if an optimal solution contained a non-optimal solution to its remainder, paste in a better remainder and get a better whole. That contradicts optimality, so the remainder must itself be optimal.

#### Worked example: a problem from a blank page

> **Problem as a stranger would state it:** "Here is a sorted list of numbers and a target. Find two entries that add up to the target."

**Step 1: Specification.** The statement is ambiguous, so take defensible defaults and write them down.

- **Precondition:** $A[0..n-1]$ holds integers with $A[0] \le A[1] \le \dots \le A[n-1]$, and $t$ is an integer. Here $n \ge 0$.
- **Postcondition:** if there exist indices $i<j$ with $A[i]+A[j]=t$, return some such pair $(i,j)$. Otherwise return `None`.
- **Decisions:** duplicates in values are allowed, but the two *indices* must differ. Any valid pair may be returned.

*Rationale:* the postcondition's two halves ("if exists, return one" and "otherwise None") are exactly what the exit proof will have to establish.

**Step 2: Diagnose from structure.**

| Question | Answer here |
| --- | --- |
| Independent pieces? | Nothing natural to split. |
| Safe local choice? | Possibly: compare the two extremes. |
| Overlapping subproblems? | No recursion in sight. |
| Hidden graph? | No. |
| Known problem in disguise? | "Sorted plus target" screams binary search. |

*Rationale for suspicion:* binary search discards half the array by comparing the target to **one element**. Here the answer is a **pair**, so a single comparison cannot justify discarding anything. Running binary search once per $i$ works at $\Theta(n \log n)$, but we look for something that eliminates one index per constant-time test.

**Step 3: Find the safe elimination.** Look at the extremes, positions $lo=0$ and $hi=n-1$, and let $s = A[lo]+A[hi]$.

- If $s<t$: partnering $A[lo]$ with anything at or below position $hi$ gives at most $s<t$. So $lo$ can never be in a solution. Discard it.
- If $s>t$: partnering $A[hi]$ with anything at or above $lo$ gives at least $s>t$. Discard $hi$.
- If $s=t$: done.

### Worked Example (continued): code, trace, proof, cost, audit

**Step 4: Code.**

```python
def pair_with_sum(A, t):
    lo, hi = 0, len(A) - 1
    while lo < hi:
        s = A[lo] + A[hi]
        if s == t:
            return (lo, hi)
        elif s < t:
            lo += 1
        else:
            hi -= 1
    return None
```

**Step 5: Trace it** on $A=[1,3,4,6,9]$ so the abstract claim has a concrete picture.

| $t$ | $lo$ | $hi$ | $A[lo]+A[hi]$ | Compare | Action |
| --- | --- | --- | --- | --- | --- |
| 13 | 0 | 4 | 10 | $<13$ | $lo \leftarrow 1$ |
| 13 | 1 | 4 | 12 | $<13$ | $lo \leftarrow 2$ |
| 13 | 2 | 4 | 13 | $=13$ | return $(2,4)$ |
| 11 | 0 | 4 | 10 | $<11$ | $lo \leftarrow 1$ |
| 11 | 1 | 4 | 12 | $>11$ | $hi \leftarrow 3$ |
| 11 | 1 | 3 | 9 | $<11$ | $lo \leftarrow 2$ |
| 11 | 2 | 3 | 10 | $<11$ | $lo \leftarrow 3$ |
| 11 | 3 | 3 | none: $lo \ge hi$ | loop ends | return `None` |

**Step 6: Proof.** Choose the tool: this is a loop that narrows a window, so use an invariant over a search interval.

**Invariant $I$:** every pair $(i,j)$ with $i<j$ and $A[i]+A[j]=t$ satisfies $lo \le i$ and $j \le hi$. In words, no solution has been thrown away.

- *Initialization.* Initially $lo=0$ and $hi=n-1$, and all indices lie in $0..n-1$, so $I$ holds.
- *Maintenance, case $s<t$.* Assume $I$ and a solution $(i,j)$. By $I$, $lo \le i$. Suppose $i=lo$. Since $j \le hi$ and the array is sorted, $A[j] \le A[hi]$, so $A[i]+A[j] \le A[lo]+A[hi] = s < t$, contradicting that it is a solution. So $i \ge lo+1$, and $I$ holds with the new $lo$. (Note the use of **contradiction** inside the invariant step, and of sortedness.)
- *Maintenance, case $s>t$.* Symmetric: if $j=hi$, then $A[i] \ge A[lo]$ gives sum $\ge s>t$. So $j \le hi-1$.
- *Exit, by return.* The returned pair has $lo<hi$ and sums to $t$, so it meets the postcondition.
- *Exit, by loop test failing.* Now $lo \ge hi$. If a solution $(i,j)$ existed, $I$ would give $lo \le i < j \le hi$, so $lo<hi$, a contradiction. No solution exists, so `None` is correct.
- *Termination.* The variant $hi-lo$ is an integer. It is at least 1 when the loop body starts and drops by exactly 1 per iteration that does not return.

**Step 7: Cost.** Primitive operations: index reads, one addition, comparisons, one pointer move. Each iteration does a constant number. The variant starts at $n-1$ and drops by 1 each time, so there are at most $n-1$ iterations. Worst case is $\Theta(n)$ (no pair, or the pair is found last). Best case is $\Theta(1)$ (the first pair of extremes works). Compare nested loops, $\Theta(n^2)$, and one binary search per element, $\Theta(n\log n)$.

**Step 8: Self-audit.**

| Check | Result |
| --- | --- |
| **Edge cases** | $n=0$ or $1$: test $lo<hi$ fails at once, `None` is correct. $A=[3,3]$, $t=6$: returns $(0,1)$, which is valid. Negative values: the proof never used a sign. |
| **Termination** | Variant $hi-lo$ strictly decreases, and the loop stops at 0 or below. |
| **Base cases** | No recursion, so none needed. State that explicitly rather than skipping it. |
| **Units** | $n$ is the array length. Additions count as unit-cost assuming the numbers fit in a machine word. |

#### Look-alikes: same surface, different property

| Surface description | Hidden property | Tool | What to verify |
| --- | --- | --- | --- |
| Sorted array plus a target value | Looking for one element vs. a pair | Binary search interval invariant vs. window-of-all-solutions invariant | Does one comparison justify the discard? |
| Meetings: count vs. payoff | All items worth the same vs. not | Stays-ahead greedy vs. take-or-skip DP | Does swapping into the greedy choice lose value? |
| Cheapest route | Non-negative weights vs. a negative edge | Settle-the-closest greedy with invariant (ch10.it02) vs. path-length DP | Does a settled vertex's estimate stay true? |
| Fill a hold with valued items | Divisible vs. indivisible items | Exchange argument vs. DP over (items, capacity) | Can freed capacity be refilled exactly? |

### Faded Example

**Problem (stairs with tolls).** A staircase has stairs numbered $0..n-1$, with $n \ge 1$. Stepping onto stair $i$ costs a toll $c[i] \ge 0$. You start on the ground, one position below stair 0, and each move goes up 1 or 2 positions. You finish upon reaching position $n$ or beyond (the top). Minimize the total toll.

*Specification, diagnosis, and the temptation are given:* the tempting rule is "from where you stand, step onto the cheaper of the two reachable stairs."

> [!question] Faded step 1: counterexample before commitment  
> Run the tempting rule on $c=[1,2,100,1]$ (so $n=4$). Then find a cheaper route by hand.

> [!check]- Answer & Why  
> Rule: from the ground, stair 0 costs 1 and stair 1 costs 2, so it takes stair 0. From stair 0 the options are stair 1 (2) and stair 2 (100), so it takes stair 1. From stair 1 the options are stair 2 (100) and stair 3 (1), so it takes stair 3. From stair 3 it reaches the top. Total $1+2+1=4$.
>
> Better: ground $\to$ stair 1 $\to$ stair 3 $\to$ top costs $2+1=3$. The rule took the cheap stair 0 *now*, which cost an extra step it never needed. Local cheapness ignored what the choice does to later options. A small instance has killed the greedy rule, so we move to the "overlapping subproblems" branch.

> [!question] Faded step 2: state and recurrence  
> Let $f(i)$ be the minimum total toll to finish *given you are standing on stair $i$ and have just paid $c[i]$*. Write the base cases, the recurrence, and where the final answer comes from. (Hint: what is the cost once you are at position $\ge n$?)

> [!check]- Answer & Why  
> Treat "at or beyond the top" as cost 0: $f(i)=0$ for $i \ge n$. For $0 \le i < n$:
>
> $$
> f(i) = c[i] + \min\bigl(f(i+1),\, f(i+2)\bigr).
> $$
>
> The answer is $\min(f(0), f(1))$, because the ground reaches stair 0 or stair 1 first.
>
> *Why:* the recurrence enumerates **every** first move from stair $i$ (only two exist). The state "which stair I stand on" is all the remaining decisions depend on, because the future toll does not care how you got here. Check on $c=[1,2,100,1]$: $f(4)=f(5)=0$, $f(3)=1$, $f(2)=100+\min(1,0)=100$, $f(1)=2+\min(100,1)=3$, $f(0)=1+\min(3,100)=4$. The answer is $\min(4,3)=3$, matching the hand-found route.

> [!question] Faded step 3: cost, proof tool, and audit  
> (a) How many states and how much work per state? (b) Name the proof tool and state its key step. (c) What does the formula give for $n=1$?

> [!check]- Answer & Why  
> (a) There are $n+2$ states (positions $0$ to $n+1$) and constant work each (one addition and one minimum), so time is $\Theta(n)$ when filled from $i=n-1$ down to $0$. The input has $n$ numbers, so this is linear in input size.
>
> (b) Tool: **cut-and-paste plus induction on subproblem order** (descending $i$). Key step: any route from stair $i$ pays $c[i]$ and then follows some route from $i+1$ or $i+2$. If the remainder were not optimal, pasting in an optimal remainder would lower the total. So the best total is $c[i]$ plus the better of the two optimal remainders. Induction supplies correctness of $f(i+1)$ and $f(i+2)$ because they come later in the fill order.
>
> (c) For $n=1$, position 1 is already $\ge n$, so $f(1)=0$ and the answer is $\min(c[0],0)=0$. That is correct: from the ground, a 2-step lands on the top at no cost. Catching this is what an edge-case audit is for.

### Boundary Conditions & Failure Modes

| Failure | Symptom | What to do |
| --- | --- | --- |
| **Sample tests pass, code is wrong** | A subtle off-by-one: change `lo < hi` to `lo <= hi` in the pair-sum code and $A=[1,3,5]$, $t=6$ still returns $(0,2)$. But $t=2$ returns $(0,0)$, pairing an element with itself, which violates the spec. | Run the *exit* argument. With `<=` the loop can end with $lo>hi$ yet the body ran at $lo=hi$, so "no pair exists" cannot be derived. Tests only expose bugs they happen to hit. |
| **The tool's property fails** | A tiny counterexample (the weighted meetings, the stair rule). | Drop the tool and return to the structural questions. Never try to patch a proof of a false claim. |
| **Invariant will not maintain** | One case of the maintenance step cannot be completed. | Read which case breaks. Either strengthen the invariant with the missing fact, or the technique's hypothesis is false (Dijkstra's invariant needs non-negative weights). |
| **State lacks optimal substructure** | Longest *simple* path: the remainder depends on which vertices were already used, so the state must carry a visited set. | The state becomes exponentially large. Suspect hardness and look for a known problem to reduce from. |
| **Cost in the wrong units** | A knapsack table of size $\Theta(nW)$ called "polynomial". | Measure input size in bits. Time polynomial in the *number* $W$ but exponential in its bit length is pseudo-polynomial. |
| **Cost is an expectation** | Randomized algorithm analysis stated as worst case. | State which: expected over internal coins vs. worst case over inputs. |
| **No technique's property holds** | Every candidate dies on small instances. | Try reducing a known hard problem *to* yours. If yes-instances map to yes-instances both ways, a fast algorithm for yours would give one for it. |

This procedure organizes the search and rules out dead ends quickly. It cannot invent the key idea for you. What it guarantees is that you will know whether you actually have one.

### Exit Check (Unassisted Problem & Transfer)

Cover everything above, and write out your solution before expanding any answer. Order your work: specification, counterexample hunt, recurrence, cost, proof, audit.

> [!question] Unassisted problem: rod cutting  
> A rod has integer length $n \ge 0$. A piece of integer length $k$ sells for $p[k] > 0$, for $k=1..n$. Cut the rod into pieces to maximize total revenue.
>
> (a) State the specification.  
> (b) Test the rule "repeatedly cut off the piece with the best price per unit length" on $n=4$, $p[1..4]=[1,5,8,9]$.  
> (c) Give a recurrence with base case.  
> (d) Derive the cost of the plain recursion (no caching) and of the cached version.  
> (e) Name the proof tool and give its key step.  
> (f) Audit one edge case and the base case.

> [!check]- Answer & Why  
> **(a)** Input: $n \ge 0$ and prices $p[1..n]$, all positive. Output: the maximum, over all ways to write $n$ as a sum of positive integers, of the sum of the matching prices. For $n=0$ the revenue is 0. To also report the cuts, store which $k$ attained each maximum and trace back.
>
> **(b)** Ratios are $1, 2.5, 2.67, 2.25$, so the rule takes length 3 (revenue 8) and then length 1 (revenue 1), total 9. But $2+2$ earns $5+5=10$. The rule fails on a 4-unit instance, so greedy is dead.
>
> **(c)** Let $r(j)$ be the best revenue for length $j$. Then $r(0)=0$ and, for $j \ge 1$,
>
> $$
> r(j) = \max_{1 \le k \le j}\bigl(p[k] + r(j-k)\bigr).
> $$
>
> Here $k$ is the length of the first piece, so the max enumerates every first choice. Check: $r=[0,1,5,8,10]$, so $r(4)=10$.
>
> **(d)** Plain recursion: $T(j) = 1 + \sum_{i=0}^{j-1} T(i)$ with $T(0)=1$ (one call to this level, plus the calls for each remainder $j-k=i$). Claim $T(j)=2^j$. Base: $T(0)=1=2^0$. Step: $T(j) = 1 + \sum_{i<j} 2^i = 1 + (2^j - 1) = 2^j$ (geometric series). So the plain recursion is $\Theta(2^n)$, because the same $r(i)$ are recomputed many times. Cached or bottom-up: $n+1$ states, and state $j$ tries $j$ values of $k$, giving $\sum_{j=1}^{n} j = n(n+1)/2 = \Theta(n^2)$. The input has $n$ prices, so this is polynomial in input size.
>
> **(e)** **Cut-and-paste plus induction on $j$.** Assume $r(i)$ is optimal for all $i<j$. *Upper bound:* in any solution for $j$, let $k$ be its first piece. Its remainder is a solution for $j-k$, which earns at most $r(j-k)$ by hypothesis (if it earned less, pasting in the optimal remainder would improve it). So its total is at most $p[k]+r(j-k) \le r(j)$. *Lower bound:* for the $k$ that attains the max, one piece of length $k$ plus an optimal solution for $j-k$ is a valid solution earning exactly $r(j)$. So the optimum equals $r(j)$.
>
> **(f)** $n=0$: the formula gives 0, which is correct (no cuts). Base case: $r(0)=0$ is used whenever $k=j$, the whole rod as one piece. Every recursive argument $j-k$ satisfies $0 \le j-k < j$, which is a smaller valid instance, as the induction requires.

> [!question] Transfer problem: a look-alike with a different property  
> A salvage crew has a hold of capacity $W$ kg. There are $m$ bins of scrap. Bin $i$ holds $w_i$ kg worth $v_i$ in total, and the crew may take **any amount** $x_i$ with $0 \le x_i \le w_i$ from a bin, earning $v_i \cdot x_i/w_i$. Maximize earnings. It looks like rod cutting (sizes, values, capacity). Which technique applies, why is the table not needed, and what is the key step of the proof?

> [!check]- Answer & Why  
> **Greedy by value per kg, proved by an exchange argument.** The property that decides it is *divisibility*. Take an optimal plan that differs from the greedy plan. Then somewhere it uses some amount from a lower-ratio bin $b$ while a higher-ratio bin $a$ is not full. Move $\varepsilon$ kg of the plan from $b$ to $a$. The weight is unchanged, and the value changes by $\varepsilon(r_a - r_b) \ge 0$, so it does not get worse. Repeat until the plan agrees with greedy, which fills bins in descending ratio order. Greedy is therefore optimal.
>
> The cost is a sort, $\Theta(m \log m)$, plus one scan. Compare the indivisible (0/1) version: freed capacity can no longer be refilled *exactly*, the exchange step has no valid swap, and greedy fails. That version needs a DP over (items considered, remaining capacity), costing $\Theta(mW)$, which is pseudo-polynomial.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A new problem statement | Write the pre- and postcondition first, including $n=0$ and $n=1$. |
| A tempting greedy rule | Hand-test on instances of $\le 4$ elements *before* proving anything. |
| A loop | Invariant (initialization, maintenance, exit) plus a variant. |
| Recursion on independent smaller instances | Strong induction on size; cost recurrence read as local work plus children's costs. |
| "Best of all first/last choices" with repeated subproblems | State, recurrence over every choice, cut-and-paste, induction on state order. |
| Commit-and-never-revisit steps | Exchange or stays-ahead. |
| A claim of impossibility or uniqueness | Contradiction. |

**Invariants to hold yourself to**

- The proof must establish the *whole* postcondition: both the "exists" branch and the "none" branch.
- Every recursive call must receive a smaller, *valid* instance.
- Cost is (number of states or iterations) × (work per one), measured in the input's own size units.
- Tool selection depends on the property (all items equal, divisible, non-negative weights), not on the story.

**Common error traps**

- Treating "passes the samples" as "finished".
- Assuming problems that read alike share a technique.
- Skipping the small-instance counterexample before committing.
- Using the wrong loop bound (`<` vs `<=`) and checking only the happy path.
- Forgetting an edge case ($n=0$, $n=1$, ties, duplicates).
- Calling pseudo-polynomial time "polynomial".
- Leaving out which kind of cost is claimed (worst case, expected, amortized).
