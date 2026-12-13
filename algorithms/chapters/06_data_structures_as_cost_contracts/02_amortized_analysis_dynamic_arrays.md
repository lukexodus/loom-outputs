## Amortized analysis: dynamic arrays

### Advance Organizer

**Goal.** Prove that $n$ appends to a doubling array cost at most $3n$ in total, using two independent arguments: an *aggregate sum* and a *credit invariant*. Along the way you will learn what a cost promise about a *sequence* of operations means, and what it does not mean.

**Quick refreshers (from earlier units).**

- *Abstract data types and representation invariants:* a structure's hidden layout must obey a rule that every operation preserves. Here the rule is that the first `size` slots hold the elements in order and `size ≤ capacity`.
- *Geometric series:* when the ratio between terms is above 1, the **last term controls** the sum. For example, $1+2+4+\dots+2^J = 2^{J+1}-1$, about twice the last term.
- *Asymptotic algebra:* if a total is at most $c\cdot n$ and at least $n$, it is $\Theta(n)$.

**New words, defined once.**

- A **dynamic array** is a list built on a fixed-size block of memory. **Capacity** is how many slots the block has. **Size** is how many slots are in use. `append(x)` puts $x$ in the next free slot.
- When the block is full, `append` must **grow**: get a new block of double the capacity, **copy** every existing element across, then write the new element.
- **Amortized cost** (the word comes from paying off a loan in small instalments) means *total actual cost of a sequence of operations, divided by the number of operations*. The sequence starts from an empty structure, and the bound must hold for **every** sequence.

**Cost model (a stated default).** Writing one element into one slot costs 1. Copying one existing element into the new block costs 1. Getting the new block is free. The array starts empty with capacity 1.

**When this procedure applies.** Use it when an operation is usually cheap but occasionally very expensive, and you want a guarantee for the whole run rather than for each step.

---

> [!question] Entry Prediction  
> Using the rules above, answer before reading on:
>
> 1. What does the **9th** append cost?
> 2. A naive reading says "one append can cost about $n$, and there are $n$ appends, so the total is about $n^2$." For 1000 appends, is the true total closer to 1,000, to 3,000, or to 1,000,000?
>
> > [!check]- Answer & Why
> >
> > 1. **9.** Before the 9th append, size = 8 and capacity = 8, so the array is full. It copies 8 elements and writes 1.
> > 2. **Closer to 3,000.** The naive reading assumes *every* append is expensive. An expensive append (copying $m$ elements) leaves the array half empty, so the next $m-1$ appends are cheap. The expensive ones are spaced further and further apart, which is why a geometric series appears below.

---

### Conceptual Why + Worked Example

#### Step 0 — Concrete: watch the costs

Each row is one append, with its actual cost (copies plus the 1 write):

| Append # | Size → capacity before | What happens | Copies | Cost | Running total |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 / 1 | room: write | 0 | 1 | 1 |
| 2 | 1 / 1 | full → cap 2, copy 1 | 1 | 2 | 3 |
| 3 | 2 / 2 | full → cap 4, copy 2 | 2 | 3 | 6 |
| 4 | 3 / 4 | room: write | 0 | 1 | 7 |
| 5 | 4 / 4 | full → cap 8, copy 4 | 4 | 5 | 12 |
| 6 | 5 / 8 | room | 0 | 1 | 13 |
| 7 | 6 / 8 | room | 0 | 1 | 14 |
| 8 | 7 / 8 | room | 0 | 1 | 15 |
| 9 | 8 / 8 | full → cap 16, copy 8 | 8 | 9 | 24 |

#### Representational: the same data as a picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 232" width="520" height="232" role="img">  
<title>(svg_diagram) Actual cost of each of the first nine appends, with the dashed line at 3</title>  
<desc>Bars show costs 1, 2, 3, 1, 5, 1, 1, 1, 9 for appends 1 to 9. A dashed horizontal line marks the value 3.</desc>  
<line x1="40" y1="190" x2="490" y2="190" stroke="currentColor" stroke-width="1" />  
<line x1="40" y1="142" x2="490" y2="142" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<text x="40" y="22" font-size="12" fill="currentColor">Dashed line: 3 per append (the amortized bound)</text>  
<rect x="48" y="174" width="32" height="16" fill="currentColor" opacity="0.35" />  
<rect x="96" y="158" width="32" height="32" fill="currentColor" opacity="0.6" />  
<rect x="144" y="142" width="32" height="48" fill="currentColor" opacity="0.6" />  
<rect x="192" y="174" width="32" height="16" fill="currentColor" opacity="0.35" />  
<rect x="240" y="110" width="32" height="80" fill="currentColor" opacity="0.6" />  
<rect x="288" y="174" width="32" height="16" fill="currentColor" opacity="0.35" />  
<rect x="336" y="174" width="32" height="16" fill="currentColor" opacity="0.35" />  
<rect x="384" y="174" width="32" height="16" fill="currentColor" opacity="0.35" />  
<rect x="432" y="46" width="32" height="144" fill="currentColor" opacity="0.6" />  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="64" y="170">1</text><text x="112" y="154">2</text><text x="160" y="138">3</text>  
<text x="208" y="170">1</text><text x="256" y="106">5</text><text x="304" y="170">1</text>  
<text x="352" y="170">1</text><text x="400" y="170">1</text><text x="448" y="42">9</text>  
<text x="64" y="206">1</text><text x="112" y="206">2</text><text x="160" y="206">3</text>  
<text x="208" y="206">4</text><text x="256" y="206">5</text><text x="304" y="206">6</text>  
<text x="352" y="206">7</text><text x="400" y="206">8</text><text x="448" y="206">9</text>  
<text x="265" y="226">append number</text>  
</g>  
</svg>

Some bars tower over the dashed line, yet the bars below it make up the difference. That is the whole idea, and the next two methods make it rigorous.

#### Abstract method 1 — Aggregate: add up everything, then divide

**Why it works.** The total cost is an ordinary sum. If we can bound the whole sum, dividing by $n$ gives the per-operation figure, and we never need to analyse any single operation.

1. **Split the total.** Every append does exactly one write, so writes contribute $n$. The rest is copying: $\text{total} = n + \text{(all copies)}$.
2. **Find when copies happen.** Capacity starts at $1 = 2^0$ and doubles at each growth, so the array is full exactly when size is $1, 2, 4, 8, \dots, 2^j$. Appending to a full array of size $2^j$ is append number $2^j+1$, and it copies $2^j$ elements. *Check against the table: append 9 = 8+1 copies 8.*
3. **Find which growths fit inside $n$ appends.** Growth $j$ happens only if $2^j+1 \le n$, that is, $2^j \le n-1$. For $n \ge 2$, let $J$ be the largest such $j$. (For $n=1$ there is no growth and the total is 1.)
4. **Sum the copies (geometric series, multiply-and-subtract).** Let $S = 1+2+4+\dots+2^J$. Then $2S = 2+4+\dots+2^{J+1}$, so $2S - S = 2^{J+1} - 1$. Hence $S = 2^{J+1}-1$.
5. **Bound it using the definition of $J$.** Since $2^J \le n-1$, we get $2^{J+1} \le 2(n-1) < 2n$. So $S < 2n$. This is the "last term controls" fact: the sum is about twice its biggest term, and that term is below $n$.
6. **Combine.** $\text{total} = n + S < n + 2n = 3n$.

**Check with the table.** For $n=9$: $J=3$ (since $8 \le 8$), $S = 15$, total $= 9+15 = 24 < 27 = 3\cdot 9$. ✓

**Conclusion.** Amortized cost $\le 3$ per append. Each append also pays at least 1 for its write, so the amortized cost is $\Theta(1)$.

#### Abstract method 2 — Accounting: prepaid credits

**Why it works.** Instead of summing the real costs, we *set a price* for each operation, called its **charge**. We pay the real cost out of the charge and keep any surplus in a **bank** (the stored credits). If we can prove the bank is never overdrawn, then total real cost $\le$ total charged, because money spent can never exceed money taken in.

**Our price: charge 3 per append.** Rules:

- Pay 1 from the charge for the write. Put the other 2 coins in the bank.
- If the append triggers a growth, pay the copies from the bank. Any coins left from the charge go back into the bank.

**The invariant (a claim true after every append).**

$$
\text{bank} \;\ge\; 2\cdot\text{size} - \text{capacity}.
$$

This also quietly says the bank never needs to go negative when we spend from it, which is the thing we must prove.

**Proof by induction on the number of appends.**

- *Base.* Before any append, bank $=0$, size $=0$, capacity $=1$. The right side is $-1$, and $0 \ge -1$. ✓
- *Step: assume the invariant holds before an append (this is the induction hypothesis), and show it holds after.*
  - *Case A, room available.* Size rises by 1 and capacity is unchanged, so the right side rises by 2. We paid 1 for the write and banked 2, so the bank also rises by 2. The inequality is preserved. ✓
  - *Case B, array full (size = capacity $= m$).* **Here we use the hypothesis:** the bank is at least $2m - m = m$, which is exactly enough to pay for the $m$ copies, so we never overdraw. The write costs 1 from the charge, and the remaining 2 coins go in the bank. The new bank is at least $(\text{old bank}) - m + 2 \ge 2$. After this append, size $= m+1$ and capacity $= 2m$, so the right side is $2(m+1) - 2m = 2$. Since $\text{bank} \ge 2$, the invariant holds. ✓

**Finish.** The bank is never overdrawn, so $\text{actual total} = \text{charged total} - \text{final bank} \le 3n$.

Both methods reach the same bound, $3n$, by different routes. The aggregate sum is quick to derive but only works when you can write the total down. The credit invariant also works for mixed operations, where a single closed form is hard.

---

### Faded Example

**Problem.** Change the growth rule: when full, the capacity **triples** instead of doubling (start: capacity 1). Same cost model. Complete the aggregate argument.

1. Writes contribute ____ in total.
2. The array is full at sizes $1, 3, 9, \dots, 3^j$, so the growth at append $3^j+1$ copies ____ elements.
3. Growth $j$ fits inside $n$ appends when $3^j \le$ ____. Let $J$ be the largest such $j$.
4. Copies total $S = 1+3+\dots+3^J$. Multiply-and-subtract: $3S - S =$ ____, so $S =$ ____.
5. Using step 3, bound $S$ by a constant times $n$ and conclude a total of at most ____ $\cdot\, n$.

> [!question] Fill in the five blanks, then open the key
>
> > [!check]- Answer & Why
> >
> > 1. $n$ (one write per append, as before).
> > 2. $3^j$ (the array is full, so every element is copied).
> > 3. $n-1$ (growth happens at append $3^j+1$, which must be at most $n$).
> > 4. $3S - S = 3^{J+1} - 1$, so $S = \dfrac{3^{J+1}-1}{2}$.
> > 5. Since $3^J \le n-1$, we have $3^{J+1} \le 3n-3$, so $S \le \dfrac{3n-4}{2} < 1.5n$. Total $< n + 1.5n = 2.5n$.
> >
> > **Why.** The ratio is 3, still above 1, so the last term controls the sum. The constant changes (2.5 instead of 3), but the structure of the argument does not. Any flat charge of 2.5 per append would be justified by this bound.

---

### Boundary Conditions & Failure Modes

**Where the proof leans on its assumptions.**

| Situation | What breaks | Why |
| --- | --- | --- |
| Grow by adding a fixed amount (e.g. +10) instead of multiplying | Amortized cost is no longer constant | Copy sizes $10, 20, 30, \dots$ form an *arithmetic* series, which sums to about $n^2$ (see the Exit Check) |
| Charge too small (say 2 per append) | The bank is overdrawn | Bank after appends 1 to 4 is $1, 1, 0, 1$. Append 5 needs 5 coins but has only $1+2=3$. Real total $12 > 10$ |
| Shrinking the array as soon as it is half full, mixed with appends | The invariant is broken | Alternating "remove, append" at the boundary can trigger a full copy on every step. Any added operation needs its own invariant check |
| Bound starts from a non-empty or "debt-carrying" state | The "from empty" guarantee does not apply | The bank would have to start with credits already in it |
| You need every single append to be fast | Amortized is not enough | One append can still cost $2^j+1$, which is $\Theta(n)$ |

**Two misconceptions, refuted directly.**

- *"Amortized cost is an average over random inputs."* No. Nothing here is random. The guarantee is about the **worst possible sequence**: every sequence of $n$ appends costs at most $3n$. It is a deterministic, adversary-proof statement, unlike an expected value over a probability distribution.
- *"Every operation is cheap."* No. The 9th append cost 9, and the $(2^j+1)$-th costs $2^j+1$. Amortized-cheap means the *total* is small because costly operations are rare and pay for themselves through earlier cheap ones.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A dynamic array starts with capacity 10 and, when full, grows by **adding 10** slots (capacity $10 \to 20 \to 30 \dots$), copying every element. Show that the amortized cost per append is **not** bounded by any constant. (Hint: take $n = 10k+1$ appends and count the copies.)
>
> > [!check]- Answer & Why  
> > Growth happens at appends number $11, 21, 31, \dots$ (append $10j+1$ finds the array full at size $10j$ and copies $10j$ elements). With $n = 10k+1$ appends, the growths are $j = 1, \dots, k$, so the copies total
> >
> > $$
> > 10(1+2+\dots+k) = 5k(k+1) \ge 5k^2.
> > $$
> >
> > The per-append average is therefore at least $\dfrac{5k^2}{10k+1} \ge \dfrac{5k^2}{11k} = \dfrac{5k}{11}$ (valid for $k \ge 1$). For any proposed constant $c$, choose $k > 11c/5$ and the average exceeds $c$. So no constant works.
> >
> > **Why.** The copy sizes form an arithmetic series (ratio 1), where the *whole sum* matters, not just the last term. Doubling makes the ratio 2, which lets the last term control the sum.

> [!question] Transfer: a binary counter  
> A counter stores a number in binary, as an array of bits starting at all zeros. Each `increment` adds 1 and its **cost is the number of bits it flips** (e.g. 0111 → 1000 flips 4). Use the aggregate method to show that $n$ increments from zero cost less than $2n$ in total. (Hint: bit $i$, worth $2^i$, flips once every $2^i$ increments.)
>
> > [!check]- Answer & Why  
> > Bit $i$ flips on increments number $2^i, 2\cdot 2^i, 3\cdot 2^i, \dots$, so within $n$ increments it flips $\lfloor n/2^i \rfloor \le n/2^i$ times. Summing over all bits,
> >
> > $$
> > \text{total} \le \sum_{i\ge 0} \frac{n}{2^i} = n\left(1+\tfrac12+\tfrac14+\dots\right) < 2n.
> > $$
> >
> > The ratio is below 1, so the **first term controls** and the series stays under twice that term.
> >
> > **Why it transfers.** A single increment can be expensive (0111 → 1000 flips 4, and $1\ldots1 \to 10\ldots0$ flips every bit), yet the total is $O(n)$. The pattern is the same: expensive operations are rare, and their frequency decays geometrically.

---

### Retention Anchors

**Decision triggers.**

- An operation is *usually cheap, occasionally expensive* and the expensive ones leave the structure "roomy" again. Reach for amortized analysis.
- You can write the total as a sum with a clear pattern. Use the **aggregate method**.
- Operations are mixed, or the pattern is messy. Use the **accounting method** and look for an invariant on the bank.

**Invariants and facts to keep.**

- Aggregate: total $= n$ writes $+$ copies $< n + 2n = 3n$ for doubling.
- Accounting: charge 3 per append, with $\text{bank} \ge 2\cdot\text{size} - \text{capacity}$. Base case, then the two cases (room, full). The hypothesis is used exactly where the bank pays for the copies.
- Growth must be **multiplicative**. A fixed additive increment gives a quadratic total.

**Common error traps.**

- Calling amortized cost "average-case" or bringing in probability. It is worst case over *sequences*.
- Believing every operation is cheap. A single append can cost $\Theta(n)$.
- Charging a number that is plausible but too small. Check that the invariant survives the largest growth.
- Forgetting the base case, or forgetting where the hypothesis is used, in the credit induction.
- Forgetting that the bound is for sequences **starting from empty**.
