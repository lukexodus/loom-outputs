## Chapter 13 Synthesis: Synthesis: Diagnosing Unfamiliar Problems

[Inference] This label covers the whole sheet: the concept links are my synthesis of your unit anchors, and the practice scenarios are invented, with answers worked by hand rather than run as code.

### Cross-Unit Mental Model Map

Check that you know these words before reading the map:

- **Specification:** what inputs are allowed (*precondition*) and what a correct output must satisfy (*postcondition*).
- **Obligation:** the "because" that must be true for a technique to work.
- **Invariant:** a statement that stays true each time a loop repeats.
- **Variant:** a whole number, never below zero, that shrinks each repeat, so the loop must stop.

```mermaid
flowchart TD
    A["Write the specification"] --> B["Ask the five diagnosis questions"]
    B --> C["Pick a candidate technique"]
    C --> D["State its obligation"]
    D --> E{"Small counterexample found?"}
    E -- "Yes, so reject" --> B
    E -- "No, so try a proof" --> F["Prove the whole postcondition"]
    F -- "Proof has a gap" --> D
    F -- "Proof holds" --> G["Count cost: states or steps times work each"]
    G -- "Too slow" --> B
    A -. "A changed specification can change the verdict" .-> D
```

The five questions, in order, are about independent pieces, a safe local choice, overlapping subproblems, a hidden graph and a known problem in disguise.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if mixed up |
| --- | --- | --- | --- |
| A: **Greedy** (commit to one choice). B: **Dynamic programming** (try all choices, save results) | You can prove one local choice is always safe | The best choice depends on results of repeated subproblems | Unproved greedy can give a worse answer |
| A: **Divide and conquer.** B: **Dynamic programming** | Smaller pieces can be solved separately, with little or no repetition | The same subproblems keep reappearing | Plain recursion may redo work, sometimes exponentially often |
| A: **Breadth-first search** (explore by number of steps). B: **Dijkstra's algorithm** (explore by total cost) | Every step costs the same | Step costs differ and none is negative | Fewest steps may not be cheapest |
| A: **Counterexample.** B: **Proof** | You want to reject a claim | You want to accept it for every allowed input | Passing examples get mistaken for proof |
| A: **Exchange argument** (swap in the greedy choice without getting worse). B: **Cut-and-paste** (a better sub-answer would improve the whole) | Justifying a greedy choice | Justifying a dynamic programming recurrence | The proof addresses the wrong obligation |
| A: **Invariant.** B: **Variant** | Showing the answer is right | Showing the loop stops | A correct loop may never end, or a loop ends with a wrong answer |

### Interleaved Practice Set

For each one, write the specification and your reasoning before opening the answer.

> [!question] 1. The lift  
> A building has floors 1 to 10. A lift has two buttons: up 3 and down 2. A press that would leave the building is not allowed.  
> (a) What is the fewest presses from floor 1 to floor 8?  
> (b) The buttons change to up 4 and down 2. What should your algorithm report?

> [!check]- Answer & Why  
> **Specification:** return the shortest legal press sequence from start to target, or "none" if no sequence exists.
>
> **Diagnosis:** this is a hidden graph. Floors are points (*vertices*) and legal presses are one-way links (*edges*). Every press costs 1, so breadth-first search fits.
>
> **(a)** Four presses: 1 → 4 → 7 → 10 → 8. To gain 7 floors you need at least three up presses. Three ups gain 9, so one down press is also needed.
>
> **(b)** Report "none". Both moves change the floor by an even number, so from floor 1 you only reach odd floors. "The floor is odd" is an invariant, and 8 is even.
>
> **Cost:** each floor is visited at most once and has at most 2 moves, so work grows in proportion to the number of floors.

> [!question] 2. One room, many meetings  
> You want the **most** meetings with no overlap. A meeting may start exactly when another ends. A friend says, "Always take the shortest one that still fits."  
> (a) Test the rule. (b) Give a correct method. (c) Each meeting now has a non-negative value and you want the largest total. What changes?

> [!check]- Answer & Why  
> **(a)** Take times 0–5, 4–6 and 5–10. The rule picks 4–6, which blocks both others, giving 1. The best is 2 (0–5 and 5–10).
>
> **(b)** Repeatedly take the compatible meeting that **finishes first**. *Exchange:* in any best schedule, swap its first meeting for the earliest-finishing one. The new one ends no later, so nothing new overlaps and the count is unchanged. Apply the same argument to the meetings that remain (induction). Sorting makes the cost $O(n \log n)$, meaning work grows roughly as $n$ times the logarithm of $n$.
>
> **(c)** The obligation fails. With 0–2 worth 1 and 1–3 worth 5, earliest finish earns 1 instead of 5. Sort by finish time and use
>
> $$
> best(i)=\max\big(best(i-1),\; v_i + best(p(i))\big),\qquad best(0)=0
> $$
>
> Here $v_i$ is meeting $i$'s value, and $p(i)$ counts the meetings that finish by the time meeting $i$ starts. The two options are "skip it" and "take it". With binary search to find $p(i)$, the cost stays $O(n \log n)$.

> [!question] 3. The search that passed its samples  
> `A` is sorted and has $n$ items. Find the bug.
>
> 
>
```text
lo = 0;  hi = n - 1
while lo < hi:
    mid = (lo + hi) // 2        # // rounds down
    if A[mid] == x: return mid
    if A[mid] < x:  lo = mid + 1
    else:           hi = mid - 1
return "none"
```

> [!check]- Answer & Why  
> **Counterexample:** `A = [7]`, `x = 7`. Here `lo = hi = 0`, so the loop never runs and the code wrongly returns "none".
>
> **Fix:** use `lo <= hi`.
>
> **Invariant:** if `x` is in `A`, some copy of it lies between positions `lo` and `hi`. It holds at the start, and sortedness means each update discards only positions that cannot hold `x`. When the range is empty, "none" is therefore correct.
>
> **Variant:** the range size `hi - lo + 1` shrinks on every repeat that does not return.
>
> **Edge case:** for $n=0$, `hi = -1`, so it returns "none". **Cost:** the range at least halves each time, giving $O(\log n)$ for large $n$.

> [!question] 4. Making change  
> Coins are worth 1, 3 and 4, with unlimited copies. Make 6 with the fewest coins. Does "largest coin first" work? If not, what does?

> [!check]- Answer & Why  
> **Counterexample:** largest first gives 4 + 1 + 1 (3 coins), but 3 + 3 uses 2.
>
> **State:** $best(a)$ is the fewest coins that make amount $a$.
>
> **Recurrence:** $best(0)=0$. For $a>0$, $best(a)=1+\min best(a-c)$ over every coin $c \le a$.
>
| $a$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $best(a)$ | 0 | 1 | 2 | 1 | 1 | 2 | 2 |
>
> **Why it works:** remove the last coin from a best answer. What remains must be a best answer for the smaller amount, or you could paste in a better one and improve the whole.
>
> **The "none" branch:** for other coin sets, treat an impossible amount as infinity. With coins 3 and 4, amount 5 is "none".
>
> **Cost:** for target $A$ and $k$ coin types, $O(Ak)$. $A$ can be written with about $\log A$ digits, so this can be exponential in the input's written length (called *pseudo-polynomial*).

### Novel Transfer Challenge

> [!question] Nesting envelopes  
> You have $n$ envelopes, each with a width and a height. One fits inside another only if **both** its width and height are strictly smaller. No rotating. Find the largest number that can be nested one inside the next.
>
> A proposed rule: "Go through envelopes from smallest area to largest, and keep each one that holds the last one kept."
>
> Diagnose the problem, test the rule, then give an algorithm, its proof idea and its cost.

> [!check]- Answer & Why  
> **Specification:** return the length of the longest chain. For $n=0$ it is 0, and for $n=1$ it is 1.
>
> **Test the rule** on (1,1), (2,5), (4,3), (5,4), written as (width, height). It keeps (1,1), then (2,5), and nothing later holds (2,5), so it gets 2. The chain (1,1) → (4,3) → (5,4) has length 3.
>
> **Hidden graph:** draw an edge from each envelope to every envelope that can hold it. You want the path with the most envelopes. Width strictly increases along every edge, so there can be no cycle.
>
> **Overlapping subproblems:** let $L(e)$ be the longest chain whose outermost envelope is $e$.
>
> $$
> L(e)=1+\max\{L(f): f \text{ fits inside } e\}
> $$
>
> Use 0 for the maximum if nothing fits. Compute in increasing width order, and return the largest $L(e)$.
>
> On the test instance, $L$ is 1, 2, 2 and 3.
>
> **Proof idea:** use induction in width order. Removing $e$ from a best chain ending at $e$ must leave a best chain ending at the envelope just inside it (cut-and-paste).
>
> **Cost:** $n$ states, each checking up to $n$ envelopes, gives $O(n^2)$.
>
> **The link to notice:** "longest path" sounds like the hard longest simple path problem. Here the graph has no cycles, and that structure is what makes this method work.
