## Knapsack and pseudo-polynomial time

### Advance Organizer

**Where we are.** This is Chapter 9 (Dynamic Programming). Three earlier ideas feed in:

- **ch09.it05 (LCS and edit distance):** the state was a pair of lengths, and cost was *number of states × work per state*.
- **ch08.it03 (when greedy is valid):** greedy needs the greedy-choice property and optimal substructure. Fractional knapsack has both. 0/1 knapsack has neither, and the next section shows a failure.
- **ch01.it02 (cost model):** cost is measured against input size, and a number's size is how many bits it takes to write it.

**The problem (0/1 knapsack).** There are $n$ items numbered $1,\dots,n$. Item $i$ has an integer weight $w_i \ge 1$ and an integer value $v_i \ge 0$. A bag holds total weight at most $W$ (an integer). We choose a set of items, each taken whole or left out entirely (that is the "0/1"), so that the total weight is at most $W$ and the total value is as large as possible.

Trying every subset costs $2^n$. This unit does four things:

1. Find the right state.
2. Derive and prove a recurrence.
3. Count the cost, which is $\Theta(nW)$.
4. Explain why that count is *not* polynomial in the input size, which earns it the name **pseudo-polynomial**.

> [!question] Entry Prediction  
> Capacity $W = 6$. Greedy takes items in order of best value per unit of weight, as long as each fits.
>
| Item | Weight | Value | Value per weight |
| --- | --- | --- | --- |
| A | 4 | 8 | 2.00 |
| B | 3 | 5 | about 1.67 |
| C | 3 | 5 | about 1.67 |
>
> Predict the total value greedy reaches and the best possible total value. Then say what extra piece of information a subproblem must record, beyond "which items are still undecided".

> [!check]- Answer & Why  
> Greedy takes A first (weight 4), leaving room 2. B and C each need 3, so neither fits. Greedy ends with value **8**. The best choice is B and C together: weight 6, value **10**.
>
> The gap appears because taking A leaves 2 units of room that nothing can use. Whether a choice is good depends on **how much room remains**. So a subproblem must record the remaining capacity. In the fractional version greedy would fill that room with $\tfrac{2}{3}$ of B and reach about 11.33. That is exactly why fractional knapsack is greedy-friendly and 0/1 is not.

### Concrete-to-Abstract Model

#### Step 1: What do the remaining decisions depend on?

Decide items in a fixed order and imagine items $1,\dots,i$ are already decided. For the remaining items, what matters about those past decisions?

Only **one number**: the room left, $c = W - (\text{weight taken so far})$. Which particular items were taken does not matter. Suppose the order were B, C, A, and compare "took B" with "took C". Both leave room 3 and the same items still to decide, so the future is identical.

This gives the state:

> **State = (items considered, remaining capacity) = $(i, c)$**, with $0 \le i \le n$ and $0 \le c \le W$.

There are only $(n+1)(W+1)$ states, while the number of distinct histories of choices grows like $2^i$. We name what each state stores:

$$
K(i,c) = \text{the largest total value of any set of items chosen from } \{1,\dots,i\} \text{ whose total weight is at most } c.
$$

The answer to the whole problem is $K(n, W)$. Any fixed numbering of the items works, so no sorting is needed.

#### Step 2: The table for the entry instance

Items 1, 2, 3 are A (4, 8), B (3, 5), C (3, 5). Each cell is $K(i,c)$.

| $i \backslash c$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 (no items) | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 (A) | 0 | 0 | 0 | 0 | 8 | 8 | 8 |
| 2 (A, B) | 0 | 0 | 0 | 5 | 8 | 8 | 8 |
| 3 (A, B, C) | 0 | 0 | 0 | 5 | 8 | 8 | **10** |

Look at the last cell, $K(3,6) = 10$. Item 3 (C) either stays out, giving $K(2,6)=8$, or goes in. If it goes in, we gain 5 and have room $6-3=3$ left for items 1 and 2, giving $5 + K(2,3) = 5 + 5 = 10$. The larger option wins.

#### Step 3: Structure of one cell

```mermaid
flowchart TD
    S["State (i, c): items 1..i considered, c room left"]
    S -->|"leave item i out: gain 0"| L["State (i-1, c)"]
    S -->|"take item i, needs w_i <= c: gain v_i"| T["State (i-1, c - w_i)"]
    L --> R["Row i-1 is already filled"]
    T --> R
```

Every cell depends only on the row above it. That fixes the fill order: row 0, then row 1, and so on.

#### Step 4: The recurrence and its proof

$$
K(0,c) = 0, \qquad K(i,c) = \begin{cases} K(i-1,\,c) & \text{if } w_i > c,\\[2pt] \max\{\,K(i-1,\,c),\ v_i + K(i-1,\,c-w_i)\,\} & \text{if } w_i \le c.\end{cases}
$$

**Proof that this identity holds for the defined $K$.**

- *Base.* With no items, the only set is $\emptyset$, so the value is 0.
- *Case $w_i > c$.* Any set containing item $i$ weighs at least $w_i > c$, so it is infeasible. The feasible sets for $(i,c)$ are exactly those for $(i-1,c)$, so $K(i,c)=K(i-1,c)$.
- *Case $w_i \le c$.* Split the feasible sets into two groups.
  - *Without item $i$:* these are exactly the feasible sets for $(i-1,c)$, and their best value is $K(i-1,c)$.
  - *With item $i$:* write the set as $T \cup \{i\}$ with $T \subseteq \{1,\dots,i-1\}$. Its weight is $\text{weight}(T)+w_i \le c$ exactly when $\text{weight}(T)\le c-w_i$. So $T$ ranges over the feasible sets for $(i-1,\,c-w_i)$, and the value is $v_i+\text{value}(T)$. The best is $v_i + K(i-1,c-w_i)$.

  The overall best is the larger of the two group-bests.

This is the **cut-and-paste** argument in action. If the part $T$ of an optimal set were not optimal for its subproblem, swapping in a better $T'$ would give a feasible set of higher value. That is a contradiction.

**Why the computed table equals $K$.** Row 0 is correct by the base case. Row $i$ is computed only from row $i-1$ using the identity above. By induction on $i$, every row is correct, and $K(n,W)$ is the optimum.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: filling a table and tracing back

Capacity $W=5$. Items: 1 = (weight 2, value 3), 2 = (3, 4), 3 = (4, 5).

**Row 1 (item 1, $w=2$, $v=3$).** For $c<2$ the item does not fit, so the cell copies row 0, which is 0. For $c \ge 2$, taking it gives $3 + K(0,c-2) = 3$, which beats 0. Row 1 is `0 0 3 3 3 3`.

**Row 2 (item 2, $w=3$, $v=4$).**

- For $c=0,1,2$ the item does not fit, so the cells copy row 1: `0 0 3`.
- $c=3$: $\max\{K(1,3)=3,\ 4+K(1,0)=4\} = 4$. Taking item 2 uses all the room.
- $c=4$: $\max\{3,\ 4+K(1,1)=4\} = 4$.
- $c=5$: $\max\{3,\ 4+K(1,2)=7\} = 7$. This is the reason for tracking room: item 2 leaves exactly 2 units, and item 1 fits there.

Row 2 is `0 0 3 4 4 7`.

**Row 3 (item 3, $w=4$, $v=5$).**

- For $c \le 3$ the item does not fit, so the cells copy row 2: `0 0 3 4`.
- $c=4$: $\max\{K(2,4)=4,\ 5+K(2,0)=5\} = 5$.
- $c=5$: $\max\{K(2,5)=7,\ 5+K(2,1)=5\} = 7$.

Row 3 is `0 0 3 4 5 7`, so the optimum is $K(3,5)=7$.

**Tracing back to find the items.** At $(3,5)$ we have $7 = K(2,5)$, so item 3 was left out. At $(2,5)$ we have $7 \ne K(1,5)=3$, so item 2 was taken, and we move to $(1,\,5-3)=(1,2)$. There $3 \ne K(0,2)=0$, so item 1 was taken. The chosen set is $\{1,2\}$ with weight 5 and value 7.

#### Faded example

Capacity $W=4$. Items: 1 = (2, 4), 2 = (1, 1), 3 = (3, 5). Rows 0 to 2 are given:

| $i \backslash c$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 4 | 4 | 4 |
| 2 | 0 | 1 | 4 | 5 | 5 |

> [!question]  
> Compute $K(3,3)$ and $K(3,4)$, and state which choice for item 3 wins in each.

> [!check]- Answer & Why  
> Item 3 has $w_3=3$, $v_3=5$.
>
> - $K(3,3)=\max\{K(2,3)=5,\ 5+K(2,0)=5\}=5$. The two options tie, so either choice is optimal.
> - $K(3,4)=\max\{K(2,4)=5,\ 5+K(2,1)=6\}=6$. Taking item 3 wins, because the 1 unit of room it leaves is filled by item 2.
>
> The reason the method works is that "take item 3" never looks at which items filled the old room. It only looks up the best value for the smaller room, $K(2,c-3)$.

#### Worked example B: cost, and why it is not polynomial

**Counting the cost.** The table has $(n+1)(W+1)$ cells. Each cell needs a fixed number of primitive steps: two lookups, one subtraction, one addition, and one max. Every cell is filled, so the time is $\Theta(nW)$.

**Measuring the input.** The input is $2n$ numbers (weights and values) plus $W$. A number $x$ takes $\lfloor \log_2 x\rfloor + 1$ bits to write. So $W$ contributes only about $\log_2 W$ bits, but the loop bound is $W$ itself. Take $n=100$ items:

| $W$ | Bits to write $W$ | Cells $\approx nW$ |
| --- | --- | --- |
| $10^3$ | 10 | $10^5$ |
| $10^6$ | 20 | $10^8$ |
| $10^9$ | 30 | $10^{11}$ |
| $10^{12}$ | 40 | $10^{14}$ |

Each extra 10 bits multiplies the work by about 1000. This is the doubling test applied to the input *length*. One extra bit doubles $W$ and so doubles the time. A truly polynomial algorithm, say one running in $N^2$ steps on $N$ input bits, grows only slightly when the input gains one bit.

**Proof that $\Theta(nW)$ is not polynomial in input size.** Fix $n=10$ and let $W=2^b$, with every weight and value at most $W$. Then the input has size $N \le 21(b+1)$ bits, but the time is $\Theta(10\cdot 2^b)$. If the time were at most $c\,N^k$ for constants $c$ and $k$, we would need $10\cdot 2^b \le c\,(21(b+1))^k$ for all large $b$. That is impossible, because exponentials outgrow polynomials.

**Definition.** A running time is **pseudo-polynomial** if it is polynomial in $n$ and in the *numerical value* of the input numbers (here $W$), but exponential in their *bit length*.

> [!question]  
> $n = 20$, $W = 2^{40}$, and all weights and values are at most $2^{40}$. Estimate (a) the input size in bits and (b) the number of table cells. Then say whether this algorithm is practical here.

> [!check]- Answer & Why  
> (a) Each number needs at most 41 bits, and there are $2\cdot 20 + 1 = 41$ numbers, so the input is about $41 \times 41 \approx 1700$ bits, a few hundred bytes.
>
> (b) The table has $21\,(2^{40}+1) \approx 2.3\times 10^{13}$ cells. At a billion cells per second that is hours of computing time, and storing the table would take tens of terabytes.
>
> It is not practical. The input is tiny, but the cost is set by the *value* of $W$, not by how long it is to write.

#### Misconception repair

| Claim | Why it feels right | Why it fails |
| --- | --- | --- |
| **"$\Theta(nW)$ is polynomial time."** | It looks like a product of two input quantities, like $n^2$ or $nm$. | It is polynomial in the *number* $W$, not in its *length* $b \approx \log_2 W$. Since $W \approx 2^b$, the cost is about $n\cdot 2^b$, exponential in the length. The table above shows 10 more bits costing 1000 times more work. |
| **"A DP shows knapsack is easy in every sense."** | We replaced $2^n$ by a table that is quick to fill. | It is easy only when $W$ is small, for example $W \le n^k$ for a fixed $k$, where $nW$ really is polynomial in $n$. For general inputs, no algorithm whose time is polynomial in the *bit length* is known. It is widely believed that none exists, though that is not proven [Inference]. |

**Boundary conditions.** The result depends on the cost model from ch01.it02, where numbers are measured in bits. If $W$ were written in unary (as $W$ tally marks), the input would have length about $W$, and $nW$ would count as polynomial. The model decides the label, but real inputs are written in binary.

### Exit Check (Production & Transfer)

> [!question]  
> **Production.** In your own words, explain (a) why the state is $(i,c)$ and not "the set of items chosen so far", and (b) why a running time of $\Theta(nW)$ cannot be called polynomial time even though it looks like a product of two input quantities.

> [!check]- Answer & Why  
> (a) Future decisions depend on the past only through the room left. Two different sets of chosen items that leave the same room $c$ have the same set of remaining items and the same capacity, so they are interchangeable for the future. Storing the full set would create about $2^i$ states, but the pair $(i,c)$ gives $(n+1)(W+1)$ states. Merging histories with the same remaining capacity is what makes the subproblems *overlap*, which is the condition that lets a table help.
>
> (b) The table has about $nW$ cells. The number $W$ takes only $b\approx \log_2 W$ bits to write, so $W\approx 2^b$ and the time is about $n\cdot 2^b$. That is exponential in the length of the input. A time is polynomial only if it is bounded by a polynomial in the number of *bits*. Here one extra bit of $W$ doubles the work.

> [!question]  
> **Transfer.** In **unbounded knapsack**, each item $i$ may be taken *any number of times* (zero or more). Capacity is $W$. Derive a recurrence for $U(c)$, the best value with capacity $c$. State what the state needs to be, the base case, and the running time, and say whether the time is pseudo-polynomial.

> [!check]- Answer & Why  
> Because items are never used up, nothing about *which* items remain matters. The state is just the room $c$, with no item index.
>
> Enumerate the choices for one copy placed in the bag. If the bag is non-empty in an optimal solution, it contains some item $i$ with $w_i \le c$. Removing one copy of it leaves an optimal solution for room $c-w_i$ (cut-and-paste). So:
>
> $$
> U(0)=0,\qquad U(c)=\max\Big(0,\ \max_{i:\ w_i\le c}\{\,v_i + U(c-w_i)\,\}\Big).
> $$
>
> The answer is $U(W)$. There are $W+1$ states, each doing $O(n)$ work, so the time is $\Theta(nW)$. This is **pseudo-polynomial** for the same reason as 0/1 knapsack: the cost grows with the *value* $W$, which is exponential in its bit length.

### Retention Anchors

**Core primitives**

- **State:** $(i,c)$, meaning items $1,\dots,i$ have been considered and $c$ is the remaining capacity. $K(i,c)$ is the best value over sets from items $1,\dots,i$ with weight at most $c$.
- **Recurrence:** $K(i,c)=\max\{K(i-1,c),\ v_i+K(i-1,c-w_i)\}$, where the second option exists only if $w_i\le c$. The base is $K(0,c)=0$ and the answer is $K(n,W)$.
- **Cost:** $(n+1)(W+1)$ cells, each $O(1)$, so $\Theta(nW)$.
- **Pseudo-polynomial:** polynomial in the *value* $W$, exponential in its *bit length* $\approx \log_2 W$.

**Causal edges**

- Greedy fails on 0/1 knapsack because unusable leftover room cannot be refilled with fractions.
- The past matters only through remaining room, so histories merge and subproblems overlap.
- Each cell depends only on the row above, which fixes the fill order and makes the induction proof work.
- Adding one bit to $W$ doubles $W$ and doubles the time, which is the sign of exponential growth.

**Boundary conditions**

- If $W$ is bounded by a polynomial in $n$, the algorithm really is polynomial. If $W$ is huge but written in few bits, it is not.
- A DP over a table is "easy" only relative to the size of the numbers. In general, no algorithm polynomial in the bit length is known [Inference: widely believed impossible].
- The recurrence needs integer weights, because they index table columns.
- The unbounded variant drops the item index because items are never used up.
