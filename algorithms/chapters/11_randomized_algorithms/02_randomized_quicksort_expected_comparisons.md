## Randomized quicksort: expected comparisons

### Advance Organizer

**Goal.** Derive, without looking anything up, the expected number of comparisons made by randomized quicksort, and show it is $O(n \log n)$. The trick is to **count pairs of elements instead of following the recursion**.

**Two refreshers.**

- *Expected cost over the algorithm's own coins (ch11.it01):* for a fixed input, the running time depends on the random pivot choices, so we measure the probability-weighted average over those choices.
- *Bounding sums (ch00.it11):* to tame a messy sum, replace it with a simpler larger one, or group terms in powers of two so each group is at most 1.

**When this applies.** The random cost is a count of events that happen to pairs of items, and a recurrence on subproblem sizes would be awkward.

**Setup, assumed throughout.** All $n$ values are distinct. A *pivot* is the element a group is split around, and a *comparison* means the pivot is checked against another element in its group.

```
RQS(A):
    if A has 0 or 1 elements: return
    pick pivot p uniformly at random from A
    compare p with every other element of A      # |A| - 1 comparisons
    L = elements smaller than p;  R = elements larger than p
    RQS(L);  RQS(R)                              # p is now in its final place
```

Comparisons are the only place cost can pile up here, since the other work in each call is proportional to $|A|$, which is the same $|A|-1$ comparisons plus constants.

> [!question] Entry Prediction  
> Randomized quicksort sorts the four distinct numbers 10, 20, 30, 40. Every pivot is chosen uniformly at random from its current group.
>
> (a) What is the probability that 20 and 30 (neighbours in sorted order) are ever compared with each other?  
> (b) What is the probability that 10 and 40 (the two extremes) are ever compared?
>
> Commit to two numbers before opening the answer.

> [!check]- Answer & Why  
> **(a) 1. (b) 1/2.**
>
> For 20 and 30 to avoid each other, some pivot must land *strictly between* them and push them to opposite sides. No value lies strictly between 20 and 30, so nothing can separate them. They stay in the same group until one of them is the pivot, and at that moment they are compared.
>
> For 10 and 40, all four numbers start in one group. The first pivot is one of the four, each equally likely. If it is 10 or 40 (2 of 4 choices), they are compared. If it is 20 or 30, the two extremes are split apart forever.
>
> The naive trap is to guess one probability for every pair, such as 1/2 or 1/4, or to try tracing the whole recursion. The probability depends on how many values sit *between* the two elements.

### Conceptual Why + Worked Example

#### Why count pairs?

Following the recursion means tracking random group sizes, which is hard. Pairs are easier to handle because of two facts:

1. **A pair is compared at most once.** A comparison happens only when one of the two is the pivot. Right after that, the pivot is in its final place and never appears in a later group. So the total number of comparisons equals the number of pairs that ever get compared.
2. **Whether a pair is compared is decided by one moment**, the first time a pivot lands in the range between them (inclusive). The next steps make this precise.

#### Worked Example 1: one concrete run ($n = 4$)

Name the elements by sorted rank: $z_1 = 10,\ z_2 = 20,\ z_3 = 30,\ z_4 = 40$. The algorithm never computes ranks, so these names are for the analysis only. Input order: 30, 10, 40, 20.

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1 | The pivot is 30 ($z_3$). It is compared with 10, 40, 20, which is 3 comparisons. $L=\{10,20\}$, $R=\{40\}$. | 30 lies between 10 and 40, so $z_1$ and $z_4$ are now on opposite sides and can never meet. The same goes for $z_2$ and $z_4$. |
| 2 | In $L$ the pivot is 10. It is compared with 20, which is 1 comparison. | Both were in the same group when one became pivot, so they were compared. |
| 3 | $R$ has one element, so nothing happens. |  |

The run made 4 comparisons. The compared pairs were $(z_3,z_1),(z_3,z_4),(z_3,z_2),(z_1,z_2)$. The never-compared pairs were $(z_1,z_4)$ and $(z_2,z_4)$, and each was split by a pivot strictly between its members.

### Faded Example

#### Representation: the $n=4$ probabilities as a table

For a pair $(z_i, z_j)$ with $i<j$, let $S = \{z_i, z_{i+1}, \dots, z_j\}$ be every value from $z_i$ up to $z_j$. It has $j-i+1$ members.

| Pair | $S$ | $\lvert S\rvert$ | Pr[compared] |
| --- | --- | --- | --- |
| $(z_1,z_2)$, $(z_2,z_3)$, $(z_3,z_4)$ | the two neighbours | 2 | $1$ each |
| $(z_1,z_3)$, $(z_2,z_4)$ | three consecutive | 3 | $2/3$ each |
| $(z_1,z_4)$ | all four | 4 | $1/2$ |

Table values are not guesses. Each entry is $2/|S|$, and the next section explains why.

#### Abstract: the general derivation, step by step

**Step 1. Define an indicator per pair.** For $i<j$, let $X_{ij}=1$ if $z_i$ and $z_j$ are ever compared, and $0$ otherwise. By fact 1 above, the total comparison count is $C=\sum_{i<j} X_{ij}$.

**Step 2. Use linearity of expectation.**

$$
E[C]=\sum_{i<j}E[X_{ij}]=\sum_{i<j}\Pr[X_{ij}=1].
$$

This step needs **no independence**. Linearity of expectation holds for any random variables. Independence would matter only if we multiplied probabilities or asked for a variance.

The $X_{ij}$ are in fact dependent. $X_{13}=0$ requires $z_2$ to be a pivot before $z_3$, and $X_{24}=0$ requires $z_3$ to be a pivot before $z_2$. Both cannot hold, so $\Pr[X_{13}=0 \text{ and } X_{24}=0]=0$. But $\Pr[X_{13}=0]\cdot\Pr[X_{24}=0]=\tfrac13\cdot\tfrac13\neq 0$.

**Step 3. Find $\Pr[X_{ij}=1]$ from the decisive moment.** Look at $S=\{z_i,\dots,z_j\}$.

- *Pivot outside $S$:* it is smaller than every member of $S$ or larger than every member, so all of $S$ goes to the same side. $S$ stays together.
- *Pivot is $z_i$ or $z_j$:* the other is in the same group, so they are compared.
- *Pivot strictly between:* $z_i$ goes left and $z_j$ goes right, so they are never compared.

```mermaid
flowchart TD
  A["All of S = z_i .. z_j sit in one group"] --> B{"Next pivot chosen from this group"}
  B -->|"outside S: S moves together to one side"| A
  B -->|"z_i or z_j: 2 of the j-i+1 members of S"| C["z_i and z_j compared"]
  B -->|"strictly between: j-i-1 members of S"| D["z_i left, z_j right: never compared"]
```

The first pivot to hit $S$ is uniform over $S$. Each pivot is uniform over its whole group, which contains all of $S$. So any single member of $S$ is equally likely to be the first member picked, and the group size cancels. Since $|S|\ge2$, the group has at least 2 elements and keeps being split, so some member of $S$ is eventually picked. Therefore

$$
\Pr[X_{ij}=1]=\frac{2}{j-i+1}.
$$

**Step 4. Sum and bound.** Fix $i$ and substitute $m=j-i+1$, which runs from $2$ to $n-i+1$:

$$
\sum_{j=i+1}^{n}\frac{2}{j-i+1}=2\sum_{m=2}^{n-i+1}\frac1m \le 2\,(H_n-1),\qquad H_n = 1+\tfrac12+\dots+\tfrac1n.
$$

Group $H_n$ in powers of two: $1$; then $\tfrac12+\tfrac13$; then $\tfrac14+\dots+\tfrac17$; and so on. The group starting at $1/2^k$ has $2^k$ terms, each at most $1/2^k$, so each group sums to at most $1$. There are $\lfloor\log_2 n\rfloor+1$ groups, so $H_n-1\le\log_2 n$.

Summing over the $n-1$ values of $i$:

$$
E[C]\le 2(n-1)\log_2 n\le 2n\log_2 n = O(n\log n),
$$

with witnesses $c=2,\ n_0=1$.

**Sanity check.** At $n=4$ the table sum is $3+\tfrac43+\tfrac12=\tfrac{29}{6}$. The recurrence $C(n)=(n-1)+\frac1n\sum_{k=1}^{n}\big(C(k-1)+C(n-k)\big)$, with $C(0)=C(1)=0$, gives $C(2)=1$, $C(3)=\tfrac83$, and $C(4)=3+\tfrac12\left(1+\tfrac83\right)=\tfrac{29}{6}$. The two methods agree.

> [!question] Faded Example A: five elements  
> Compute $E[C]$ for $n=5$. Fill every blank.
>
> 1. The number of pairs at rank distance $d=j-i$ is $5-d$, so $d=1,2,3,4$ give ___, ___, ___, ___ pairs.
> 2. Each pair at distance $d$ has probability $2/(d+1)$, so the four distances give ___, ___, ___, ___.
> 3. $E[C]=\sum_d (5-d)\cdot\frac{2}{d+1}=$ ___.
> 4. Cross-check using the recurrence, given $C(0..4)=0,0,1,\tfrac83,\tfrac{29}{6}$: $C(5)=4+\tfrac{1}{5}\cdot 2\,(C(0)+\dots+C(4))=$ ___.

> [!check]- Answer & Why
>
> 1. $4,3,2,1$ pairs.
> 2. $1,\ \tfrac23,\ \tfrac12,\ \tfrac25$.
> 3. $4\cdot1+3\cdot\tfrac23+2\cdot\tfrac12+1\cdot\tfrac25=4+2+1+0.4=7.4=\tfrac{37}{5}$.
> 4. The sum $C(0)+\dots+C(4)=1+\tfrac83+\tfrac{29}{6}=\tfrac{51}{6}$. Then $4+\tfrac25\cdot\tfrac{51}{6}=4+\tfrac{17}{5}=\tfrac{37}{5}$.
>
> The two methods agree because both count the same quantity. The pair method counts per pair of elements, and the recurrence counts per pivot choice.

> [!question] Faded Example B: finish the bound  
> Complete the steps: E[C]=\sum_{i=1}^{n-1}\Big[2\sum_{m=2}^{\text{___}}\tfrac1m\Big]\le\sum_{i=1}^{n-1}2(H_n-\text{___})\le(n-1)\cdot 2\cdot\text{___}\le\text{___}.

> [!check]- Answer & Why  
> The upper limit is $n-i+1$, which is the largest $m=j-i+1$ when $j=n$. Next, $\sum_{m=2}^{n-i+1}\tfrac1m=H_{n-i+1}-1\le H_n-1$, because adding more positive terms never decreases a sum. Then $H_n-1\le\lfloor\log_2 n\rfloor\le\log_2 n$ by the power-of-two grouping. The final line is $E[C]\le 2(n-1)\log_2 n\le 2n\log_2 n$.
>
> The sum depends on $i$ only through its upper limit, so we replace every inner sum by its largest possible value. That is a crude bound, which is fine for $O(\cdot)$.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Values repeat | "Strictly between" no longer separates ties the same way, so the clean probability $2/(j-i+1)$ is not guaranteed. | Assume distinct values here. Ties need the partition rule specified. |
| Pivot is not uniform (e.g. always the first element) | The "first pivot from $S$ is uniform over $S$" step fails. On sorted input this is the unbalanced recursion $T(n)=T(n-1)+n$ from ch05.it03, costing $n(n-1)/2$ comparisons. | The randomness must come from the algorithm's own coins, not from a hoped-for random input. |
| Reading "expected" as a guarantee | A single run can still be quadratic. That outcome is possible but very unlikely. | Say "expected $O(n\log n)$ comparisons, always correct": a Las Vegas algorithm with random running time. |
| Using $\Pr[\text{both}]=\Pr\cdot\Pr$ | The $X_{ij}$ are dependent (see Step 2). | Use independence only if you truly have it. Linearity never requires it. |
| Writing $2/n$ or $1/n$ for every pair | The probability depends on the distance $j-i+1$, not on $n$. | Rebuild $S$ for each pair and count its members. |

**Misconception check: expected cost is not the midpoint of best and worst.** For $n=1000$, the best case is on the order of $n\log_2 n\approx 10{,}000$ comparisons and the worst is $n(n-1)/2=499{,}500$. Their midpoint would be about 250,000. Our proven bound gives $E[C]\le 2n\log_2 n\approx 20{,}000$. The expected cost sits near the best case because *most* pivot sequences split reasonably well, so the average is dominated by typical runs, not by the two extremes. The true expectation is about $2n\ln n\approx 1.39\,n\log_2 n$ (a known result, not derived here), so $O(n\log n)$ is tight.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Randomized quicksort sorts $n=6$ distinct elements.  
> (a) Without notes, justify in two or three sentences why $\Pr[z_2\text{ and }z_5\text{ are compared}]=\tfrac12$.  
> (b) Compute $E[C]$ for $n=6$ using the pair formula.

> [!check]- Answer & Why  
> **(a)** $S=\{z_2,z_3,z_4,z_5\}$ has 4 members. Any pivot outside $S$ keeps $S$ together. The first pivot from $S$ is uniform over its 4 members. If it is $z_2$ or $z_5$ (2 of 4), the pair is compared. If it is $z_3$ or $z_4$, it splits them. So the probability is $\tfrac24=\tfrac12$.
>
> **(b)** The number of pairs at distance $d=1,\dots,5$ is $5,4,3,2,1$, with probabilities $1,\tfrac23,\tfrac12,\tfrac25,\tfrac13$.  
> $E[C]=5+\tfrac83+\tfrac32+\tfrac45+\tfrac13=5+3+2.3=10.3=\tfrac{103}{10}$.
>
> Check by recurrence: $C(6)=5+\tfrac16\cdot2\cdot(0+0+1+\tfrac83+\tfrac{29}{6}+\tfrac{37}{5})=5+\tfrac13\cdot\tfrac{477}{30}=5+5.3=10.3$. The two methods agree.

> [!question] Transfer case  
> For $n$ distinct elements, what is the expected number of comparisons that involve the *smallest* element $z_1$? Give the exact sum, then a bound in terms of $\log_2 n$. Is this larger or smaller than you would guess, and why?

> [!check]- Answer & Why  
> The comparisons involving $z_1$ are the pairs $(z_1,z_j)$ for $j=2,\dots,n$. By linearity, the expected count is
>
> $$
> \sum_{j=2}^{n}\frac{2}{j}=2(H_n-1)\le 2\log_2 n.
> $$
>
> Check at $n=4$: $1+\tfrac23+\tfrac12=\tfrac{13}{6}=2(\tfrac12+\tfrac13+\tfrac14)$.
>
> This is small. The extreme element is compared only $O(\log n)$ times in expectation, not about $n$ times. Distant elements are rarely compared, because $z_1$ and $z_j$ are compared with probability only $2/j$, and an element is usually separated from them by an earlier pivot. Nothing here needs independence, only linearity.

### Retention Anchors

**Decision triggers**

- The cost is a count of events over *pairs*, and each pair can occur at most once: define $X_{ij}$ per pair and use linearity.
- You need a probability for a pair: find the "decisive moment", the first pivot in the range $\{z_i,\dots,z_j\}$, and count which of its $j-i+1$ members help versus hurt.
- A sum has a $1/m$ term: bound it with $H_n\le 1+\log_2 n$ by grouping in powers of two.

**Invariants to remember**

- All of $\{z_i,\dots,z_j\}$ stay in one group until one of its members is a pivot.
- A pair is compared exactly when that first pivot is one of its two endpoints, so $\Pr=\dfrac{2}{j-i+1}$.
- $E[C]=\sum_{i<j}\dfrac{2}{j-i+1}\le 2n\log_2 n$.

**Common error traps**

- Treating expected cost as the average of best and worst case (it is near the best case).
- Believing linearity needs independent indicators (it does not; the $X_{ij}$ are dependent).
- Using $1/n$ or $2/n$ for every pair instead of $2/(j-i+1)$.
- Counting by input position instead of sorted rank.
- Forgetting that a pivot leaves later groups, which is why a pair is compared at most once.
