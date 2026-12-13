## When greedy is valid: choice property and substructure

### Advance Organizer

You have proved two greedy algorithms correct: **interval scheduling** (by stays-ahead) and **minimizing maximum lateness** (by exchange). This unit extracts the reusable pattern behind such proofs, so that you can test a new greedy idea instead of hoping it works.

**Refresher.** An *exchange argument* takes an optimal solution and swaps it, step by step, toward the greedy one without making it worse. *Divide and conquer* splits a problem into several smaller independent ones. A greedy algorithm instead makes one choice and is left with **one** smaller problem.

| Term | Plain meaning |
| --- | --- |
| **Feasible** solution | A selection that obeys all the rules |
| **Value** | The score of a solution |
| **Optimal** solution | A feasible solution with the best possible value |
| $\text{OPT}(I)$ | The value of an optimal solution for instance $I$ |
| **Greedy rule** | A simple test for picking the next item |
| **Commit** | Keep that pick permanently, never revisiting it |

> [!question] Entry Prediction  
> A bag holds at most 5 kg.
>
| Item | Weight | Value | Value per kg |
| --- | --- | --- | --- |
| A | 1 kg | 6 | 6 |
| B | 2 kg | 10 | 5 |
| C | 3 kg | 12 | 4 |
>
> The rule is to take items in order of highest value per kg.
>
> 1. If items must be taken whole, does the rule find the best value?
> 2. If items can be cut (like rice or flour), does it?
> 3. If you solve what is left after the first pick *perfectly*, must the total be the best possible?
>
> Commit to three answers before opening.

> [!check]- Answer & Why
>
> 1. **No.** The rule takes A and B (value 16), and C no longer fits. Taking B and C fills the bag exactly for value 22.
> 2. **Yes.** It takes A, B, and 2 kg of C, for $6 + 10 + 8 = 24$. No capacity is wasted, and every kilogram is as valuable as possible.
> 3. **No.** After committing to A, the best you can do with the remaining 4 kg is C alone, for a total of 18. The leftover was solved perfectly, but the first pick was wrong.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: booking one room

Each request is a time interval $[s, f)$ with $s < f$. It includes its start $s$ and excludes its finish $f$, so one booking may begin exactly when another ends. Two requests are **compatible** if they do not overlap. Accept as many as possible.

| Request | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Start | 1 | 3 | 0 | 5 | 3 | 5 | 6 | 8 |
| Finish | 4 | 5 | 6 | 7 | 9 | 9 | 10 | 11 |

The rule is **earliest finish first**.

| Step | What remains | Pick | Why |
| --- | --- | --- | --- |
| 1 | A through H | A | It frees the room soonest, at time 4 |
| 2 | Starts $\ge 4$: D, F, G, H | D | Earliest finish among these, at 7 |
| 3 | Starts $\ge 7$: H | H | Only one left |

The result is {A, D, H}. Notice that after each pick, what remains is *the same kind of question* on fewer requests.

#### Representational: the swap

Suppose someone hands you a different optimal answer, $O$ = {B, D, H}, which does not contain A.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 175" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Exchanging interval B for greedy interval A (svg_diagram)</title>  
<text x="60" y="16" fill="currentColor">(svg_diagram) O: optimal, without A</text>  
<g fill="`#888888`" fill-opacity="0.25" stroke="currentColor">  
<rect x="210" y="24" width="100" height="24" />  
<rect x="310" y="24" width="100" height="24" />  
<rect x="460" y="24" width="150" height="24" />  
<rect x="310" y="88" width="100" height="24" />  
<rect x="460" y="88" width="150" height="24" />  
</g>  
<rect x="110" y="88" width="150" height="24" fill="`#2e9e6b`" fill-opacity="0.4" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="260" y="41">B</text><text x="360" y="41">D</text><text x="535" y="41">H</text>  
<text x="185" y="105">A</text><text x="360" y="105">D</text><text x="535" y="105">H</text>  
</g>  
<text x="60" y="78" fill="currentColor">O′: B swapped out, A swapped in</text>  
<line x1="260" y1="52" x2="260" y2="135" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="310" y1="52" x2="310" y2="135" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="60" y1="135" x2="610" y2="135" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="60" y="155">0</text><text x="110" y="155">1</text><text x="160" y="155">2</text><text x="210" y="155">3</text><text x="260" y="155">4</text><text x="310" y="155">5</text><text x="360" y="155">6</text><text x="410" y="155">7</text><text x="460" y="155">8</text><text x="510" y="155">9</text><text x="560" y="155">10</text><text x="610" y="155">11</text>  
</g>  
</svg>

A finishes at 4 and B at 5. Replacing B with A can only leave *more* room for whatever comes later. The count stays at 3, so $O'$ is also optimal, and it contains the greedy pick.

#### Abstract: the two properties

Let $g$ be the greedy pick in instance $I$, and let $I'$ be what remains after committing to $g$.

**1. Greedy-choice property.** For every instance where a pick is possible, **at least one** optimal solution contains $g$.

**2. Optimal substructure.** $I'$ is a smaller instance of the same problem, and:

- **Glue:** $g$ plus any feasible solution of $I'$ is feasible for $I$.
- **Peel:** removing $g$ from a feasible solution of $I$ that contains it leaves a feasible solution of $I'$.
- **Combine:** the total value comes from $g$ and the rest in a way where a better rest never gives a worse total (for example, by adding).

Together these say that **the best solution containing $g$ is $g$ plus a best solution of $I'$**.

#### Why the two properties prove the algorithm

```python
def greedy(I):
    if no_pick_possible(I):
        return []
    g = greedy_pick(I)
    return [g] + greedy(remainder(I, g))
```

**Claim.** `greedy(I)` returns an optimal solution. We use strong induction on the size of $I$.

- **Base case:** no pick is possible, so the empty solution is the only one and is optimal.
- **Hypothesis:** the claim holds for all smaller instances.
- **Step:** $I'$ is smaller, so the recursive call returns an optimal solution of $I'$. By substructure, adding $g$ gives the best solution *containing* $g$. By the choice property, some optimal solution contains $g$. So our answer is optimal for $I$. ∎

```mermaid
flowchart TD
    G["Greedy rule picks g in instance I"] --> C["Choice property: some optimal solution contains g"]
    G --> S["Substructure: best solution with g = g + best of remainder"]
    C --> E["g + best of remainder is optimal for I"]
    S --> E
    H["Induction hypothesis: recursion solves the smaller remainder"] --> R["Greedy is correct on I"]
    E --> R
```

#### Worked Example: verify both for interval scheduling

Here $g$ is an interval with the earliest finish, and $I'$ is the set of intervals with start $\ge f_g$.

**Choice property**

| Step | Argument | Why we do it |
| --- | --- | --- |
| 1 | Take any optimal $O$. If $g \in O$, we are done. | The property only needs one optimal solution with $g$ |
| 2 | Otherwise let $o$ be the earliest-finishing interval in $O$. | It is the natural one to trade for $g$ |
| 3 | Every other $x \in O$ has $s_x \ge f_o$. | If instead $x$ came before $o$, then $f_x \le s_o < f_o$, contradicting the choice of $o$ |
| 4 | $f_g \le f_o$, so $s_x \ge f_g$. | This shows $g$ clashes with none of them |
| 5 | $O' = (O \setminus \{o\}) \cup \{g\}$ is feasible and the same size. | So $O'$ is optimal and contains $g$ |

Here $O \setminus \{o\}$ means "$O$ with $o$ removed", and $\cup$ means "combined with".

**Optimal substructure**

| Part | Argument |
| --- | --- |
| Smaller | $I'$ is again a set of intervals, and it excludes $g$ |
| Glue | Everything in $I'$ starts after $g$ finishes, so nothing clashes with $g$ |
| Peel | An interval compatible with $g$ cannot end before $g$ starts, since it would then finish earlier than $g$. So it starts at $f_g$ or later, and lies in $I'$ |
| Combine | Count $= 1 +$ count of the rest |

Both hold. Sorting by finish time once and scanning turns the recursion into the familiar $O(n \log n)$ algorithm.

#### Faded Example: fractional knapsack

In the **knapsack problem** you fill a bag of capacity $W$ with items of positive weight and value. In the **fractional** version you may take any portion of an item. In the **0/1** version each item is taken entirely (1) or not at all (0). The **value density** of an item is its value per kg.

> [!question] Fill in the gaps  
> Let $g$ have the highest density $d_g$. Greedy takes $a = \min(w_g, W)$ kg of it, where $w_g$ is its weight. Assume a best filling exists.
>
> 1. An optimal $O$ uses $b < a$ kg of $g$. Let $\delta = a - b$.
> 2. $O$ holds $m$ kg of other items. Add $\delta$ kg of $g$ and remove $r = \,$____ kg of the others.
> 3. The new load is at most $W$ because ____.
> 4. The value changes by at least ____ because ____.
> 5. After taking $a$ kg of $g$, the remainder instance is ____.

> [!check]- Answer & Why  
> 2. $r = \min(\delta, m)$. You cannot remove more than is there.  
> 3. The new load is $a + m - r$. If $r = \delta$, this equals $b + m \le W$. If $r = m$, it equals $a \le W$.  
> 4. At least $\delta d_g - r d_g = (\delta - r)d_g \ge 0$. Every removed kilogram has density at most $d_g$. So the new filling is still optimal and contains the greedy amount: **choice property holds**.  
> 5. All items except $g$, with capacity $W - a$. Glue and peel work because the weights fit on both sides, and values add: **substructure holds**.
>
> In the opening example, start from B and C (value 22). Add 1 kg of A (+6) and remove 1 kg of C (−4) to reach 24. The swap *improved* it, which shows that 22 was not optimal for the fractional version.

### First-Principles Mechanism & Misconceptions

Each property does a different job.

| Property | Question it answers | Without it |
| --- | --- | --- |
| Greedy choice | May I start with $g$? | You might finish perfectly from a bad start |
| Substructure | After $g$, what is left to solve? | You cannot reuse the same rule on the rest |

**Boundary conditions**

- The choice property says *some* optimal solution contains $g$, not *every* one. In the worked example, {B, D, H} is optimal without A.
- It belongs to a **problem and rule together**. Changing the rule requires a new proof.
- The remainder must record everything that limits later picks, such as the reduced capacity in knapsack.

#### Misconception 1: "Optimal substructure alone justifies greedy"

> [!question] Predict  
> Does 0/1 knapsack have optimal substructure? If it does, is the density rule therefore correct?

> [!check]- Answer & Why  
> It **does** have substructure, and the rule is **still wrong**.
>
> **Substructure holds.** Let optimal $O$ contain item $j$. The rest of $O$ fits in capacity $W - w_j$ using the other items. If a better filling of that smaller bag existed, adding $j$ to it would beat $O$, which is impossible.
>
> **Choice property fails.** With capacity 5, the only optimal solution is {B, C}. It does not contain the greedy pick A.

**Refute: watch the exchange break.** To force A into {B, C}, you must remove a *whole* item.

| Trade | Result | Value |
| --- | --- | --- |
| Remove C, add A | A + B, 2 kg left empty | 16 |
| Remove B, add A | A + C, 1 kg left empty | 18 |

Both are worse than 22. In the fractional version you removed exactly as much weight as you needed. In 0/1, a whole item must go, and the leftover space is wasted.

**Repair:** substructure tells you how to *finish* a commitment. Only the choice property says the commitment is *safe*.

#### Misconception 2: "Greedy works for every optimization problem"

> [!question] Predict  
> Perhaps density was just the wrong rule. For 0/1 knapsack, try "most valuable first" and "lightest first". Can you break each?

> [!check]- Answer & Why  
> **Most valuable first**, capacity 4, items as (weight, value): (4, 5), (2, 3), (2, 3). Greedy gets 5, but the two small items give 6.
>
> **Lightest first**, capacity 2, items (1, 1) and (2, 5). Greedy gets 1, but the best is 5.

**Repair:** greedy is a *hypothesis* to be tested, not a default. First hunt for a small counterexample. If you find none, prove both properties. These examples defeat three natural rules; by themselves they do not prove that every conceivable rule fails.

### Contrasting Cases

| Problem and rule | Remainder | Choice property | Substructure | Verdict |
| --- | --- | --- | --- | --- |
| Intervals, earliest finish | Intervals starting at $f_g$ or later | ✅ | ✅ | Correct |
| Fractional knapsack, density | Other items, less capacity | ✅ | ✅ | Correct |
| 0/1 knapsack, density | Other items, less capacity | ❌ | ✅ | Wrong |
| **Non-example:** intervals, shortest first | Intervals compatible with $g$ | ❌ | ✅ | Wrong |

For the last row, take $[1,5)$, $[4,7)$, $[6,10)$. The shortest is $[4,7)$, which blocks both others. The optimum takes those two. The *problem* is the same as in row one; only the rule changed.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state both properties. In the induction step, where is each one used, and where is the induction hypothesis used?

> [!check]- Answer & Why  
> **Choice:** some optimal solution contains $g$. **Substructure:** the remainder is a smaller instance of the same problem, and $g$ plus its best solution is the best solution containing $g$.
>
> The hypothesis says the recursive call solves the remainder optimally. Substructure turns that into the best solution containing $g$. The choice property turns "best containing $g$" into "best overall".

> [!question] 2. Discrimination  
> Pick numbers from a row to get the largest sum, never picking two neighbors. The rule takes the largest number still allowed. Which property fails? Give an instance.

> [!check]- Answer & Why  
> The **choice property** fails. In $[4, 5, 4]$, greedy takes 5 and blocks both 4s. The optimum is 8 and does not contain 5.
>
> Substructure holds: after a pick, delete it and its neighbors from the allowed positions. You face the same problem on fewer positions, and values add. Remember which positions were originally neighbors.

> [!question] 3. Novel transfer  
> A drive has capacity $W$. Store as **many** whole files as possible; every file counts equally. Propose a rule and prove both properties.

> [!check]- Answer & Why  
> **Rule:** take the smallest file that fits.
>
> **Choice:** let $O$ be optimal and $g$ the smallest file. If $g \notin O$, then $O$ is nonempty because $g$ fits by itself. Swap any file $o \in O$ for $g$. Since $w_g \le w_o$, it still fits and the count is unchanged.
>
> **Substructure:** the remainder is the other files with capacity $W - w_g$. Glue and peel follow from adding or subtracting $w_g$, and count $= 1 +$ count of the rest.
>
> This is 0/1 knapsack with all values equal. The swap works because it never loses value or needs extra space.

> [!question] 4. Spiral link: maximum lateness  
> Jobs run one at a time from time $T$. A job's lateness is how far it finishes past its deadline, or 0 if on time. After committing to the earliest-deadline job $g$ with duration $t_g$, what is the remainder instance? How do values combine? What did your earlier exchange proof establish?

> [!check]- Answer & Why  
> **Remainder:** the other jobs, with start time $T + t_g$. The new start time must be part of the instance.
>
> **Combine:** total $= \max(\text{lateness of } g,\ \text{maximum lateness of the rest})$. Lowering the second term can never raise the maximum, so solving the remainder optimally is safe.
>
> **Exchange:** removing inversions (neighboring jobs out of deadline order) never increases maximum lateness. So some optimal schedule runs $g$ first, which is the **choice property**. Stays-ahead and exchange are two ways to justify greedy commitments.

### Retention Anchors

**Primitives**

- **Greedy-choice property:** some optimal solution includes the greedy pick.
- **Optimal substructure:** after a pick, a smaller instance of the same problem remains, and its best solution completes the pick optimally.
- **Fractional vs. 0/1 knapsack:** cutting items permits an exact exchange; whole items do not.

**Causal edges**

- Choice + substructure + strong induction → greedy is correct.
- Exchange without worsening → choice property.
- Glue + peel + compatible combining → substructure.
- Indivisible items → swaps can waste capacity → the density rule can fail.

**Refuted**

- ~~Substructure alone justifies greedy.~~ 0/1 knapsack has it, yet the density rule fails.
- ~~Greedy is valid for every optimization problem.~~ Validity must be proved for each problem and rule.
