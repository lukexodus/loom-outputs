## Counting Ordered Choices

### Advance Organizer

**Goal.** Count how many ways a multi-step choice can turn out when the order of the picks matters. You will build one rule, the **multiplication principle**, and use it to derive two tools: the **factorial** and the **permutation** formula.

**Prerequisite refreshers (one line each):**

- *ch16.it01 Sets and Events:* a **sample space** is the set of all possible outcomes, and counting outcomes means finding the size of that set.
- *ch00.it07 Multiplying and Dividing Fractions:* a common factor in the numerator and denominator cancels, so $\frac{6\cdot 5\cdot 4\cdot 3}{4\cdot 3} = 6\cdot 5$.

**When this procedure applies.** Use it when an outcome is built in **stages** (first pick, then second pick, and so on) and two outcomes count as different if the same items show up in a different order. Typical cases are passwords, rankings, seat assignments, officer roles, and race finishes.

**New vocabulary, defined before use:**

| Term | Plain meaning |
| --- | --- |
| Stage | One step of the build ("choose the shirt") |
| Ordered selection | A list where position matters: (Ana, Ben) ≠ (Ben, Ana) |
| Without repetition | Once an item is used it cannot be picked again |
| $n!$ ("$n$ factorial") | $n\cdot(n-1)\cdot(n-2)\cdots 2\cdot 1$ |
| $P(n,k)$ | Number of ordered selections of $k$ items from $n$ distinct items, no repetition |

> [!question] Entry Prediction  
> A café sells 4 drinks and 3 pastries. An order is exactly one drink and one pastry. Before reading on, predict how many different orders are possible. Many people answer $4 + 3 = 7$. Is that right?

> [!check]- Answer & Why  
> **12, not 7.** The number 7 counts the *items on the menu*. It does not count the *orders*. Choose a drink first. Each of the 4 drinks can be paired with any of the 3 pastries, so you get 4 separate groups of 3 orders each. Four copies of 3 is $4\times 3 = 12$, which is exactly the "a copies of b" meaning of multiplication. Adding the choices from successive stages is the core error this unit refutes.

---

### Conceptual Why + Worked Example

#### Concrete: listing every outcome

You own 3 shirts (A, B, C) and 2 pairs of pants (1, 2). An outfit is one shirt followed by one pair of pants. The tree below lays out every outcome. Each path from the start to a leaf is one outfit.

```mermaid
graph LR
  S((start)) --> A[Shirt A]
  S --> B[Shirt B]
  S --> C[Shirt C]
  A --> A1[A,1]
  A --> A2[A,2]
  B --> B1[B,1]
  B --> B2[B,2]
  C --> C1[C,1]
  C --> C2[C,2]
```

There are 6 leaves. The structural reason is visible in the tree: **every** first-stage branch splits into the **same** number (2) of second-stage branches. Three branches that each split into 2 give $3\times 2$ leaves.

#### Representational to abstract: the multiplication principle

> **Multiplication principle.** Suppose an outcome is built in $k$ stages. Stage 1 can be done in $n_1$ ways. Whatever happened earlier, stage 2 can always be done in $n_2$ ways, stage 3 in $n_3$ ways, and so on. Then the total number of outcomes is
>
> $$
> n_1 \cdot n_2 \cdot n_3 \cdots n_k.
> $$

The condition "whatever happened earlier" is essential. The *particular* options available at a stage may depend on earlier picks, but the *number* of options must not.

> [!question] Quick check  
> A lock code is 3 digits, and each digit is 0–9 with repeats allowed. How many codes are there?

> [!check]- Answer & Why  
> $10\cdot 10\cdot 10 = 10^3 = 1000$. There are three stages, and each stage always has 10 options because repeats are allowed. When every stage has the same count $n$ and there are $k$ stages, the total is $n^k$. This is the powers-as-repeated-multiplication idea applied to counting.

#### Factorial: arranging everything

Now count the ways to line up 4 different books on a shelf. Think of the four positions as slots.

| Slot | 1st | 2nd | 3rd | 4th |
| --- | --- | --- | --- | --- |
| Choices left | 4 | 3 | 2 | 1 |
| Reason | any book | one already used | two used | only one remains |

By the multiplication principle the total is $4\cdot3\cdot2\cdot1 = 24$. This descending product appears often enough to get its own name and symbol:

$$
n! = n\cdot(n-1)\cdots 2\cdot 1, \qquad\text{and } n! = n\cdot (n-1)! \text{ for } n\ge 1.
$$

**Why $0! = 1$.** We want the pattern $n! = n\cdot(n-1)!$ to keep working at $n=1$. That requires $1! = 1\cdot 0!$, and since $1! = 1$, we get $0! = 1$. There is also a counting reading: there is exactly one way to arrange nothing, namely the empty arrangement.

#### Worked Example: officers from a club

**Problem.** A club has 10 members. It elects a President, a Vice-President, and a Secretary. No one may hold two roles. How many different slates of officers are possible?

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Stages are President, then VP, then Secretary | The roles are distinct, so order matters |
| 2 | President: 10 ways | Anyone can be chosen |
| 3 | VP: 9 ways | Whoever is President is excluded; the count is 9 no matter who that was |
| 4 | Secretary: 8 ways | Two people are excluded; the count is always 8 |
| 5 | Total $= 10\cdot 9\cdot 8 = 720$ | Multiplication principle |

**Sanity check.** The slate (Ana = P, Ben = VP, Cy = S) differs from (Ben = P, Ana = VP, Cy = S). These really are different results, so counting both is correct.

#### Deriving the permutation formula

Generalize the example to choosing $k$ ordered positions from $n$ distinct items without repetition. Slot $j$ has $n-(j-1)$ choices, so the last slot (slot $k$) has $n-k+1$ choices:

$$
P(n,k) = n(n-1)(n-2)\cdots(n-k+1) \qquad (k \text{ factors}).
$$

To write this compactly, multiply by 1 in the form $\frac{(n-k)!}{(n-k)!}$. That is the same "equivalent fraction" move you already know:

$$
P(n,k) = \frac{n(n-1)\cdots(n-k+1)\cdot (n-k)!}{(n-k)!} = \frac{n!}{(n-k)!}.
$$

**Check against the club:** $P(10,3) = \frac{10!}{7!}$. The factors $7\cdot6\cdots1$ appear in both numerator and denominator, so they cancel, just as a common factor cancels in a fraction. What remains is $10\cdot 9\cdot 8 = 720$. ✓

**Special cases:**

- $P(n,n) = \frac{n!}{0!} = n!$, which means arranging all $n$ items.
- $P(n,0) = 1$, which means one way to choose nothing.

---

### Faded Example

**Problem.** Eight runners finish a race with no ties. How many different gold–silver–bronze results are possible?

Fill in the missing lines.

| Line | Statement | Reason |
| --- | --- | --- |
| 1 | Stages: gold, then silver, then bronze | Medals are distinct, so order matters |
| 2 | Gold: 8 ways | Any runner can win |
| 3 | Silver: **?** ways | **?** |
| 4 | Bronze: **?** ways | **?** |
| 5 | Total $=$ **?** | **?** |
| 6 | Formula check: $P(8,3) = \frac{8!}{?!} =$ **?** | **?** |

> [!question] Fill lines 3–6.

> [!check]- Answer & Why
>
> - **Line 3:** 7 ways. The gold winner cannot also take silver, and exactly 7 runners remain regardless of who won gold.
> - **Line 4:** 6 ways. Two runners already have medals, which always leaves 6.
> - **Line 5:** $8\cdot7\cdot6 = 336$, by the multiplication principle.
> - **Line 6:** $\frac{8!}{5!} = 8\cdot 7\cdot 6 = 336$. The factor $5! = 5\cdot4\cdot3\cdot2\cdot1$ appears in both numerator and denominator, so it cancels. The denominator is $(n-k)! = (8-3)! = 5!$.
> - **Why not $8+7+6 = 21$?** That number adds the menu sizes of successive stages. Each gold winner starts a separate branch with 7 silver options, so the counts multiply.

> [!question] Second fade: unknown $n$  
> Simplify $\dfrac{(n+1)!}{(n-1)!}$ for $n \ge 1$, giving a reason for each line.

> [!check]- Answer & Why
>
> - $(n+1)! = (n+1)\cdot n\cdot (n-1)!$, by applying $m! = m\cdot(m-1)!$ twice.
> - $\dfrac{(n+1)\,n\,(n-1)!}{(n-1)!} = (n+1)n$. The common factor $(n-1)!$ cancels, which is allowed because it is a product and never zero.
> - Result: $n^2 + n$. Check with $n=3$: $\frac{4!}{2!} = \frac{24}{2} = 12$, and $3^2+3 = 12$. ✓
> - This is $P(n+1, 2)$, the number of ordered pairs drawn from $n+1$ items.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| **Adding stage counts** | $4+3$ counts menu items, not combined outcomes | Ask "for *each* first choice, how many second choices?" When the answer is "the same number every time," multiply. |
| **Stage count depends on earlier picks** | Example: 3-digit numbers where the second digit must be larger than the first. A first digit of 1 leaves 8 options; a first digit of 8 leaves 1. There is no single $n_2$. | The plain principle fails here. Split into cases by the first choice, count each case, then combine the cases. |
| **Restricted positions** | Example: the first digit of a PIN can't be 0. Filling the slots left to right can leave a later slot with a count that varies. | **Fill the most restricted slot first.** Its count is fixed, and the remaining slots then have counts that don't vary. |
| **Repetition allowed vs not** | Using $P(n,k)$ when repeats are allowed undercounts | With repeats allowed, each stage keeps all $n$ options, so the total is $n^k$. Without repeats, it is $P(n,k)$. |
| **Identical items** (letters of BOOK) | $4! = 24$ treats the two O's as different, so swapping them is counted as a new arrangement even though it isn't | $n!$ requires **distinct** items. For now, flag the overcount and list the outcomes directly. A systematic correction comes later. |
| **Order doesn't matter** (a 3-person committee with no roles) | $P(n,k)$ counts {Ana, Ben, Cy} once for every ordering, so it overcounts | This procedure is only for *ordered* selections. The next unit handles unordered ones. |
| **$k > n$** | You can't fill 5 distinct roles from 3 people | $P(n,k) = 0$. The product reaches a factor of 0, while $\frac{n!}{(n-k)!}$ would need a negative factorial, which is undefined. |
| **Negative or fractional $n$ in $n!$** | Undefined in this course | $n!$ is defined only for whole numbers $n \ge 0$. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 4-digit PIN uses digits 0–9. No digit may repeat, and the first digit cannot be 0. How many PINs are possible? Give a reason for each stage count.

> [!check]- Answer & Why  
> **4536.**
>
> - **First digit:** 9 ways (1–9). This is the most restricted slot, so it is filled first.
> - **Second digit:** 9 ways. All ten digits 0–9 are available except the one already used. Zero is now allowed, and the count is 9 regardless of which digit came first.
> - **Third digit:** 8 ways. **Fourth digit:** 7 ways.
> - **Total:** $9\cdot9\cdot8\cdot7 = 4536$.
> - **A common trap:** computing $P(10,4) = 5040$ and stopping. That total includes PINs beginning with 0. Those number $1\cdot P(9,3) = 504$, and $5040 - 504 = 4536$ ✓. This is a second route to the same answer and a useful consistency check.

> [!question] Transfer (novel case)  
> Five friends, including Dana, sit in a row of 5 seats for a photo. Dana must sit at one of the two ends. How many seatings are possible? Then explain why the answer is **not** $2 + 4!$.

> [!check]- Answer & Why  
> **48.**
>
> - **Stage 1, Dana's seat:** 2 ways (left end or right end). This is the most restricted choice, so it goes first.
> - **Stage 2, everyone else:** the 4 other friends fill the 4 remaining seats in $4! = 24$ ways. The count is 24 whichever end Dana took.
> - **Total:** $2\cdot 24 = 48$.
> - **Why not $2+24$:** each of Dana's 2 seat choices starts a separate branch containing all 24 arrangements of the others. Two copies of 24 make 48. Adding the counts would treat the two stages as alternatives to each other, when in fact both stages happen in every seating.
> - **Sample-space view (ch16.it01):** the sample space of all seatings has $5! = 120$ elements, and the event "Dana at an end" is a subset with 48 elements.

---

### Retention Anchors

**Decision triggers:**

- "First…, then…," or distinct roles, ranks, or positions → **order matters** → use the multiplication principle.
- All $n$ distinct items placed in order → $n!$.
- $k$ of $n$ distinct items placed in order, no repeats → $P(n,k) = \frac{n!}{(n-k)!} = n(n-1)\cdots(n-k+1)$.
- Repeats allowed, $k$ stages of $n$ options each → $n^k$.
- A slot has a special restriction → **fill it first**.

**Invariants:**

- Multiply only when every stage's *count* is the same no matter what was chosen earlier.
- $n! = n\cdot(n-1)!$, and $0! = 1$.
- $P(n,k)$ has exactly $k$ descending factors, starting at $n$.
- $\frac{n!}{(n-k)!}$ simplifies by cancelling the shared tail $(n-k)!$, the same move as reducing a fraction by a common factor.

**Common error traps:**

1. **Adding successive stage counts.** Repair it by picturing the tree: branches multiply.
2. Treating identical items as distinct, which overcounts.
3. Using an ordered count when roles don't exist, which also overcounts. That case belongs to the next unit.
4. Filling an unrestricted slot before a restricted one, which makes later stage counts vary.
5. Writing $\frac{10!}{7!}$ as $\frac{10}{7}$ or as $3!$. Factorials don't divide that way. Expand the factors and cancel the shared ones.
