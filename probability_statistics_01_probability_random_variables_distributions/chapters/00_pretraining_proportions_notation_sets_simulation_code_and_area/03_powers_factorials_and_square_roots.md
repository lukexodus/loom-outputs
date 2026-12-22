## Powers, Factorials and Square Roots

### Advance Organizer

**Goal.** By the end you can work out four kinds of shorthand by hand: powers ($2^5$, $0.8^3$), factorials ($5!$), squares ($7^2$) and square roots ($\sqrt{49}$). You can also simplify one factorial divided by another.

**Why it matters.** Probability involves a lot of counting. Writing out every possibility works for 8 cases but not for 8 million, and this shorthand does the counting for you.

| When you see this situation | You will reach for |
| --- | --- |
| The same number is multiplied again and again | A **power** |
| Different items are all placed in order, each used once | A **factorial** |
| A number is multiplied by itself | A **square** |
| You know the result of squaring and want the starting number | A **square root** |

**Refresher (A Fraction of a Fraction).** Taking $\tfrac{1}{2}$ of $\tfrac{3}{4}$ of something means multiplying: $\tfrac{1}{2} \times \tfrac{3}{4} = \tfrac{3}{8}$ of the original whole.

**Words used below.**

- A **bit** is a symbol that is either 0 or 1.
- A **string** is a row of symbols where position matters, so 01 and 10 are different strings.
- An **ordering** is one way of lining items up from first to last.

> [!question] Entry Prediction  
> Write down a guess for each before reading on.
>
> 1. How many different 3-bit strings are there?
> 2. In how many orders can books A, B and C stand on a shelf?
> 3. What is $\sqrt{9 + 16}$? (The sign $\sqrt{\ }$ means "square root", explained in Part C.)

> [!check]- Answer & Why
>
> 1. **8.** A guess of 6 usually comes from computing $2 \times 3$. Each new position *doubles* the number of strings.
> 2. **6.** The choices shrink as books get used up: 3, then 2, then 1.
> 3. **5.** A guess of 7 comes from taking the root of 9 and of 16 separately and adding. Add first, then take the root.

### Conceptual Why + Worked Example

#### Part A: Powers

**Concrete case.** Here is every 3-bit string:

`000 001 010 011 100 101 110 111`

There are 8. The tree shows why. Read it from left to right, adding one bit at each step.

```mermaid
graph LR
  S["start"] --> a["0"]
  S --> b["1"]
  a --> aa["00"]
  a --> ab["01"]
  b --> ba["10"]
  b --> bb["11"]
  aa --> n1["000"]
  aa --> n2["001"]
  ab --> n3["010"]
  ab --> n4["011"]
  ba --> n5["100"]
  bb --> n7["110"]
  ba --> n6["101"]
  bb --> n8["111"]
```

**Why multiply?** Every branch splits into 2 again. So the count goes $2$, then $2 \times 2 = 4$, then $2 \times 2 \times 2 = 8$.

**The shorthand.** An **exponent** tells you how many copies of a number to multiply together:

$$
2^3 = 2 \times 2 \times 2 = 8
$$

The large number (2) is the **base**, the thing being multiplied. The small raised number (3) is the **exponent**, the number of copies. A base with its exponent is called a **power**. For strings, the base is the *choices per position* and the exponent is the *number of positions*.

Swapping them changes the answer: $2^3 = 8$, while $3^2 = 3 \times 3 = 9$.

**Misconception to drop: "$2^n$ means $2 \times n$."** The letter $n$ stands for a whole number that you fill in.

| $n$ | $2 \times n$ (adding 2s) | $2^n$ (multiplying 2s) |
| --- | --- | --- |
| 1 | 2 | 2 |
| 2 | 4 | 4 |
| 3 | 6 | **8** |
| 4 | 8 | **16** |
| 5 | 10 | **32** |

The two agree at $n = 1$ and $n = 2$, which is why the mistake can survive a quick test. Check with $n = 3$ or higher.

**What about $2^0$?** Going down the powers, each step divides by 2: $8, 4, 2$, and the next is $2 \div 2 = 1$. So $2^0 = 1$. The same holds for any base other than 0.

#### Worked Example A: a fraction raised to a power

**Problem.** 1,000 parts go through 3 inspections. Each inspection passes 0.8 of the parts *that reach it*. What fraction of the original parts passes all three?

| Step | Parts remaining | Why |
| --- | --- | --- |
| Start | 1,000 | This is the original whole. |
| After inspection 1 | $0.8 \times 1000 = 800$ | Take 0.8 of everything. |
| After inspection 2 | $0.8 \times 800 = 640$ | The reference whole is now the 800 survivors. |
| After inspection 3 | $0.8 \times 640 = 512$ | The reference whole is now 640. |

This is a fraction of a fraction of a fraction, with the same fraction each time:

$$
0.8^3 = 0.8 \times 0.8 \times 0.8 = 0.512 = \frac{512}{1000}
$$

In general, $p^k$ means "multiply $k$ copies of $p$". Here $p = 0.8$ and $k = 3$.

**Sense check.** $0.8 \times 3 = 2.4$ would mean that the survivors are 2.4 times the original batch, which is impossible. When a fraction between 0 and 1 is raised to higher powers, the result gets *smaller*.

#### Part B: Factorials

**Concrete case.** Here is every ordering of three different books:

`ABC ACB BAC BCA CAB CBA`

```mermaid
graph LR
  S["empty shelf"] --> A["A"]
  S --> B["B"]
  S --> C["C"]
  A --> AB["AB"]
  A --> AC["AC"]
  B --> BA["BA"]
  B --> BC["BC"]
  C --> CA["CA"]
  C --> CB["CB"]
  AB --> o1["ABC"]
  AC --> o2["ACB"]
  BA --> o3["BAC"]
  BC --> o4["BCA"]
  CA --> o5["CAB"]
  CB --> o6["CBA"]
```

**Why the numbers shrink.** The first spot has 3 choices. That book is now used, so the second spot has 2 choices. The last spot has 1. The count is $3 \times 2 \times 1 = 6$.

**The shorthand.** The **factorial** of $n$, written $n!$ and read "$n$ factorial", multiplies all the whole numbers from $n$ down to 1:

$$
3! = 3 \times 2 \times 1 = 6
$$

**Why $0! = 1$.** Follow the pattern downward.

| Factorial | Value | How to get the next row down |
| --- | --- | --- |
| $4!$ | 24 | $24 \div 4 = 6$ |
| $3!$ | 6 | $6 \div 3 = 2$ |
| $2!$ | 2 | $2 \div 2 = 1$ |
| $1!$ | 1 | $1 \div 1 = 1$ |
| $0!$ | **1** |  |

It also fits the counting: there is exactly **one** way to arrange zero books, which is to leave the shelf empty.

#### Worked Example B: cancelling factorial ratios

**Problem 1.** Find $\dfrac{8!}{6!}$.

$$
\frac{8!}{6!} = \frac{8 \times 7 \times 6!}{6!} = 8 \times 7 = 56
$$

- **Unroll the larger factorial** only until the smaller one appears, because $8! = 8 \times 7 \times 6!$.
- **Cancel** $6!$ on top with $6!$ underneath, because a number divided by itself is 1.

**Problem 2.** Find $\dfrac{10!}{8! \times 2!}$.

$$
\frac{10!}{8! \times 2!} = \frac{10 \times 9 \times 8!}{8! \times 2 \times 1} = \frac{90}{2} = 45
$$

- Cancel the **larger** factorial underneath, since that removes the most work.
- Write out the small one ($2! = 2$) and divide.

**Trap.** You cannot divide the numbers inside the factorial signs. $\dfrac{6!}{3!} = \dfrac{720}{6} = 120$, but $\left(\dfrac{6}{3}\right)! = 2! = 2$.

#### Part C: Squares and square roots

**Square.** To **square** a number is to multiply it by itself: $3^2 = 3 \times 3 = 9$. The name comes from 3 rows of 3 dots, which form a square shape.

**Square root.** A **square root** runs this backward. $\sqrt{9}$ asks: "Which number that is zero or positive, multiplied by itself, gives 9?" The answer is 3.

| Squaring | Square root | Note |
| --- | --- | --- |
| $7^2 = 49$ | $\sqrt{49} = 7$ | Exact |
| $0.3^2 = 0.09$ | $\sqrt{0.09} = 0.3$ | On a 10-by-10 unit square, 3 rows and 3 columns overlap in 9 of 100 cells. |
| $1^2 = 1$ and $2^2 = 4$ | $\sqrt{2} \approx 1.414$ | Use a calculator. The sign $\approx$ means "approximately equals". |

A negative times a negative is positive, so $(-3) \times (-3)$ is also 9. The sign $\sqrt{9}$ still means only the positive answer, 3.

#### Worked Example C: a root over a sum

**Problem.** Find $\sqrt{3^2 + 4^2}$.

1. **Square each number:** $3^2 = 9$ and $4^2 = 16$. The exponents belong to the individual numbers.
2. **Add:** $9 + 16 = 25$. The bar of the root sign groups everything under it, so finish the inside first.
3. **Take the root:** $\sqrt{25} = 5$, because $5 \times 5 = 25$.

**Misconception to drop: "$\sqrt{a^2 + b^2} = a + b$."** With $a = 3$ and $b = 4$, this would give 7. But $7^2 = 49$, not 25.

To see where the extra 24 comes from, take a grid of 7 rows and 7 columns, and split both into 3 and 4:

|  | 3 columns | 4 columns |
| --- | --- | --- |
| **3 rows** | $3^2 = 9$ cells | 12 cells |
| **4 rows** | 12 cells | $4^2 = 16$ cells |

The full grid $(3+4)^2$ has 49 cells. The sum $3^2 + 4^2$ counts only two of the four blocks, and misses the two blocks of 12.

### Faded Example

Fill in each blank on paper before opening the key. Each problem gives you less help than the one before.

> [!question] Faded 1: a power  
> How many 4-bit strings are there?
>
> Choices per position: 2. Number of positions: 4.  
> Count $= 2^{4} = 2 \times 2 \times 2 \times 2 =$ ____

> [!check]- Answer & Why  
> **16.** Each of the 4 positions doubles the count: 2, 4, 8, 16. The answer $2 \times 4 = 8$ would be only the number of 3-bit strings.

> [!question] Faded 2: a fraction to a power  
> Each of 3 stages keeps 0.2 of what reaches it. Start with 1,000 items.
>
> $1000 \to 200 \to$ ____ $\to$ ____  
> As a power: ____ $=$ ____

> [!check]- Answer & Why  
> $1000 \to 200 \to \mathbf{40} \to \mathbf{8}$, so $\mathbf{0.2^3 = 0.008}$. Each stage takes 0.2 of the *new* reference whole. The final 8 out of the original 1,000 is 0.008.

> [!question] Faded 3: factorials  
> (a) Four different books on a shelf: $4 \times$ ____ $\times$ ____ $\times$ ____ $=$ ____  
> (b) $\dfrac{7!}{5!} =$ ____

> [!check]- Answer & Why  
> (a) $4 \times 3 \times 2 \times 1 = \mathbf{24}$. Each placed book leaves one fewer choice.  
> (b) $\dfrac{7 \times 6 \times 5!}{5!} = \mathbf{42}$. Unroll $7!$ until $5!$ appears, then cancel.

> [!question] Faded 4: a root  
> Find $\sqrt{6^2 + 8^2}$. Show all three steps yourself.

> [!check]- Answer & Why  
> $6^2 + 8^2 = 36 + 64 = 100$, and $\sqrt{100} = \mathbf{10}$. Adding $6 + 8 = 14$ fails the check, since $14^2 = 196$.

### Boundary Conditions & Failure Modes

**1. A factorial breaks when choices can repeat.** You have books A, B, C and pick one to read on each of 3 evenings.

| Rule | Choices on each evening | Count |
| --- | --- | --- |
| No book may be read twice | 3, 2, 1 | $3! = 6$ |
| Repeats are allowed | 3, 3, 3 | $3^3 = 27$ |

**2. $n!$ needs items you can tell apart.** With two identical copies of A and one B, the only visible orderings are AAB, ABA and BAA. That is 3, not $3! = 6$, because swapping the two copies changes nothing.

**3. A power needs the same number every time.**

- If a code is one bit followed by one of the letters X, Y, Z, the count is $2 \times 3 = 6$. Just multiply the choices.
- If three stages keep 0.8, then 0.5, then 0.9, compute $0.8 \times 0.5 \times 0.9 = 0.36$. Writing $0.8^3$ would be wrong.

**4. Inputs have limits.**

- In this unit, factorials are only for the whole numbers 0, 1, 2, 3 and so on.
- A negative number has no square root among ordinary numbers, because no such number times itself gives a negative.

**5. Factorials grow very fast.** Many handheld calculators cannot show $100!$. Cancelling first still works: $\dfrac{100!}{98!} = 100 \times 99 = 9900$.

**6. Typing powers in Python.** Use `**`. The symbol `^` does something else.

```python
print(2 ** 3)   # shows 8, the power
print(2 ^ 3)    # shows 1, a different operation
```

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Use no calculator.

> [!question] Unassisted problem  
> Evaluate each one and show your steps.
>
> 1. $2^6$
> 2. $0.3^3$
> 3. $6!$
> 4. $\dfrac{9!}{7!}$
> 5. $\dfrac{6!}{4! \times 2!}$
> 6. $\dfrac{5!}{5! \times 0!}$
> 7. $\sqrt{0.49}$
> 8. $\sqrt{5^2 + 12^2}$

> [!check]- Answer & Why
>
> 1. **64.** Six copies of 2 multiplied together, not $2 \times 6$.
> 2. **0.027.** $0.3 \times 0.3 = 0.09$, then $0.09 \times 0.3 = 0.027$.
> 3. **720.** $6 \times 5 \times 4 \times 3 \times 2 \times 1$.
> 4. **72.** $9 \times 8 \times 7!$ over $7!$ leaves $9 \times 8$.
> 5. **15.** Cancel $4!$ to get $\dfrac{6 \times 5}{2} = 15$.
> 6. **1.** $0! = 1$, and $5!$ cancels with $5!$.
> 7. **0.7.** $0.7 \times 0.7 = 0.49$.
> 8. **13.** $25 + 144 = 169$, and $13 \times 13 = 169$. Adding $5 + 12$ would wrongly give 17.

> [!question] Transfer: new situations  
> Say which tool you are using and why.
>
> 1. Five people each order one of 3 drinks. Any drink can be ordered by several people. A list records each person's drink, person by person. How many different lists are possible?
> 2. Five runners finish a race with no ties. How many finishing orders are possible?
> 3. A message passes through 3 relays. Each relay forwards 0.9 of the messages that reach it. A friend says, "Each loses 0.1, so 0.7 get through." Test this with 1,000 messages.
> 4. Another friend writes $\sqrt{0.09 + 0.16} = 0.3 + 0.4 = 0.7$. Correct it.

> [!check]- Answer & Why
>
> 1. **$3^5 = 243$.** Drinks can repeat, so every person has 3 choices. The base is the choices (3) and the exponent is the positions (5). Using $5^3 = 125$ reverses them.
> 2. **$5! = 120$.** Each runner takes exactly one place, so the choices shrink: $5 \times 4 \times 3 \times 2 \times 1$.
> 3. **0.729, not 0.7.** The counts go $1000 \to 900 \to 810 \to 729$, which is $0.9^3$. The friend subtracted 100 each time, but the second and third relays lose 0.1 of a *smaller* group (90, then 81).
> 4. **0.5.** Add first: $0.09 + 0.16 = 0.25$, and $\sqrt{0.25} = 0.5$. Check the friend's answer: $0.7^2 = 0.49$, not 0.25.

### Retention Anchors

**Decision triggers**

| Ask yourself | If yes |
| --- | --- |
| Does each position have the same choices, with repeats allowed? | $\text{choices}^{\text{positions}}$ |
| Am I ordering *all* of $n$ different items, each used once? | $n!$ |
| Do the choices or fractions differ from step to step, in neither pattern? | Multiply the actual numbers. |

**Facts that always hold here**

- $2^0 = 1$ and $0! = 1$.
- $\sqrt{x}$ is the zero-or-positive number whose square is $x$.
- Work out everything under a root sign before taking the root.

**Error traps**

- $2^n$ is repeated **multiplication**, not $2 \times n$.
- $\sqrt{a^2 + b^2}$ is generally **not** $a + b$.
- Cancel factorials by unrolling them, never by dividing the numbers inside the signs.
- Before using $n!$, ask: "Can a choice be used again?"
