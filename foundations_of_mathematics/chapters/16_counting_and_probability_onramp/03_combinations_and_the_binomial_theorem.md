## Combinations and the Binomial Theorem

### Advance Organizer

**Where you are.** This is the third step of the counting on-ramp: you have counted *ordered* choices, and now you will count *unordered* ones.

**The problem it solves.** Multiplying out $(a+b)^{10}$ one bracket at a time is slow. By the end of this unit you can find any single term of it directly, and explain why your method works.

**What we need first, and why:**

- **Counting ordered choices:** multiply the number of options at each stage, so $k$ different items picked in order from $n$ can be picked in $n(n-1)\cdots(n-k+1)=\dfrac{n!}{(n-k)!}$ ways (a *permutation* count, with $0!=1$). We need this because we will start from ordered lists and correct them.
- **Multiplying polynomials:** every term in one bracket multiplies every term in the others. We need this because it shows where coefficients come from.
- **Sigma notation:** $\sum_{k=0}^{n}$ means "add the expression for $k=0,1,2,\dots,n$." We need this to write the final theorem compactly.

**Learning path:** count groups → see the same groups inside brackets → write the general theorem.

> [!question] Entry Prediction  
> When $(a+b)^4$ is multiplied out and like terms are collected, what number will be in front of $a^2b^2$: $4$, $6$, $12$, or $16$? Write down your choice **and the reason** before reading on.

> [!check]- Answer & Why  
> **It is $6$.** To make $a^2b^2$, exactly two of the four brackets must supply $b$. The possible pairs of brackets are 12, 13, 14, 23, 24, and 34, which makes six.
>
> If you chose $12$, you probably counted "bracket 1 then bracket 2" and "bracket 2 then bracket 1" separately. Both describe the same product. The number $16$ counts *all* the raw products before sorting them by type.

### Concrete-to-Abstract Model

#### Step 1: From ordered lists to groups

Ana, Ben, Cal, and Dee are available. Compare two tasks.

- **Task A:** pick a captain, then a scorekeeper. There are $4\cdot 3=12$ ordered picks.
- **Task B:** pick a 2-person team. Nobody has a special role.

In Task B, "Ana then Ben" and "Ben then Ana" give the same team.

```mermaid
graph LR
  O1["Ana then Ben"] --> G1["Team: Ana and Ben"]
  O2["Ben then Ana"] --> G1
  O3["Ana then Cal"] --> G2["Team: Ana and Cal"]
  O4["Cal then Ana"] --> G2
  O5["8 other ordered picks"] --> G3["4 other teams"]
```

Every team has been counted **exactly twice**, so the number of teams is $12\div 2=6$.

A **subset** is a collection of members taken from a set, where order does not matter. A **combination** is a choice of $k$ items from $n$ different items without regard to order. So counting combinations means counting $k$-member subsets.

#### Step 2: The general rule (dividing out order)

We write $\dbinom{n}{k}$, read "$n$ choose $k$," for the number of $k$-member subsets of an $n$-member set.

| Line | Reason |
| --- | --- |
| Ordered lists of $k$ items $=\dfrac{n!}{(n-k)!}$ | Counting ordered choices |
| Each group of $k$ items appears in $k!$ lists | A group of $k$ can be arranged in $k!$ orders |
| $\dbinom{n}{k}\cdot k!=\dfrac{n!}{(n-k)!}$ | (number of groups) × (lists per group) = all lists |
| $\dbinom{n}{k}=\dfrac{n!}{k!\,(n-k)!}$ | Divide both sides by $k!$, which is never zero |

This holds for whole numbers with $0\le k\le n$.

> [!question] Checkpoint 1  
> Five books are on a shelf and you will pack three of them. How many different packs are possible, and why do you divide by $6$ instead of subtracting $6$?

> [!check]- Answer & Why  
> There are $5\cdot4\cdot3=60$ ordered lists. Each pack of three books appears in $3!=6$ orders, so there are $60\div6=10$ packs.
>
> We divide because the $60$ lists split into **equal-sized bundles** of $6$, and we want the number of bundles. Subtracting $6$ would only remove one bundle's worth of lists.

#### Step 3: The same groups inside brackets

Now expand $(a+b)^3=(a+b)(a+b)(a+b)$. Before collecting like terms, each product takes **one letter from each bracket**. That gives $2\cdot2\cdot2=8$ products. Label the brackets 1, 2, and 3.

| Brackets that supply $b$ | Raw product | Equals |
| --- | --- | --- |
| none | $aaa$ | $a^3$ |
| 1 | $baa$ | $a^2b$ |
| 2 | $aba$ | $a^2b$ |
| 3 | $aab$ | $a^2b$ |
| 1 and 2 | $bba$ | $ab^2$ |
| 1 and 3 | $bab$ | $ab^2$ |
| 2 and 3 | $abb$ | $ab^2$ |
| 1, 2, and 3 | $bbb$ | $b^3$ |

Collecting like terms gives $a^3+3a^2b+3ab^2+b^3$.

**Check by multiplying polynomials:** $(a^2+2ab+b^2)(a+b)=a^3+2a^2b+ab^2+a^2b+2ab^2+b^3$, which collects to the same result.

#### Step 4: The invariant

An **invariant** is something that stays true in every case. Here it is: *each raw product matches exactly one subset of the brackets, namely the brackets that supplied $b$.*

```mermaid
graph TD
  P["Choose which k of the n brackets supply b"] --> C["Number of ways: n choose k"]
  C --> S["Counts the k-member subsets of the n bracket labels"]
  C --> T["Counts the raw products with k copies of b"]
  T --> K["Like terms combine, so this is the coefficient"]
```

The other $n-k$ brackets must supply $a$. So each such product equals $a^{n-k}b^k$, and there are $\dbinom{n}{k}$ of them. Adding over every possible $k$ gives the **binomial theorem**. (A *binomial* is an expression with two terms, such as $a+b$.)

$$
(a+b)^n=\sum_{k=0}^{n}\binom{n}{k}a^{n-k}b^{k}
$$

Here $n$ is a positive whole number. In this formula, the end factors $a^0$ and $b^0$ are read as $1$.

> [!question] Checkpoint 2  
> Without expanding, what is the coefficient of $a^4b$ in $(a+b)^5$? Explain it in terms of brackets.

> [!check]- Answer & Why  
> It is $\dbinom{5}{1}=5$. Exactly one of the five brackets supplies $b$, and there are five choices for which one. The other four are then forced to supply $a$.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Computing a count

Find $\dbinom{7}{3}$.

| Line | Reason |
| --- | --- |
| $\dbinom{7}{3}=\dfrac{7!}{3!\,4!}$ | Use the formula with $n=7$, $k=3$ |
| $=\dfrac{7\cdot6\cdot5\cdot4!}{3!\,4!}$ | Write $7!$ so that $4!$ is visible |
| $=\dfrac{7\cdot6\cdot5}{3\cdot2\cdot1}$ | Cancel the common **factor** $4!$ |
| $=35$ | $210\div6$ |

#### Worked Example 2: A full expansion

Expand $(x+2)^4$. Here $a=x$, $b=2$, and $n=4$.

| Line | Reason |
| --- | --- |
| $\displaystyle\sum_{k=0}^{4}\binom{4}{k}x^{4-k}2^k$ | Binomial theorem |
| $=1x^4+4x^3(2)+6x^2(4)+4x(8)+1(16)$ | Write the terms for $k=0$ to $4$ |
| $=x^4+8x^3+24x^2+32x+16$ | Multiply the numbers in each term |

**Check at $x=1$:** the left side is $3^4=81$, and the right side is $1+8+24+32+16=81$. A match at one value is a useful error check, though it is not a proof.

#### Worked Example 3: One term only

Find the $x^3$ term of $(2x-3)^5$.

| Line | Reason |
| --- | --- |
| $a=2x,\; b=-3,\; n=5$ | Subtraction is adding the opposite |
| General term: $\dbinom{5}{k}(2x)^{5-k}(-3)^k$ | $k$ brackets supply $-3$ |
| $5-k=3$, so $k=2$ | We need $x$ from three brackets |
| $\dbinom{5}{2}(2x)^3(-3)^2$ | Substitute, keeping parentheses |
| $=10\cdot8x^3\cdot9=720x^3$ | The $2$ is cubed along with $x$ |

#### Faded Example: You finish it

> [!question] Find the $x^2$ term of $(x-2)^6$  
> Given: $a=x$, $b=-2$, $n=6$, and the general term is $\dbinom{6}{k}x^{6-k}(-2)^k$.
>
> 1. What is $k$, and why?
> 2. What is $\dbinom{6}{k}$?
> 3. What is the full term?

> [!check]- Answer & Why
>
> 1. We need $6-k=2$, so $k=4$. Four brackets supply $-2$ and two supply $x$.
> 2. $\dbinom{6}{4}=\dfrac{6!}{4!\,2!}=\dfrac{6\cdot5}{2}=15$.
> 3. $15\cdot x^2\cdot(-2)^4=240x^2$. The result is positive because there are an even number of negative factors.

#### Misconception Repair: "Order matters in every selection"

This is a "for all" claim, so one counterexample disproves it. The team of Ana and Ben is the same team as Ben and Ana.

**Use the swap test:** swap the order of your picks. Did the outcome change?

| Situation (4 options, pick 2) | Swap changes outcome? | Count |
| --- | --- | --- |
| Captain and scorekeeper | Yes | $4\cdot3=12$ |
| Two-person team | No | $\dbinom{4}{2}=6$ |
| Which two of four brackets supply $b$ | No | $\dbinom{4}{2}=6$ |

Notice a subtle point in the last row. The *word* $abab$ has an order, and it differs from $aabb$. But to build $abab$ you choose the set of positions $\{2,4\}$ for $b$. Choosing "4 and then 2" gives that same word.

> [!question] Which counts need order?  
> From 8 students, count (i) the ways to award distinct gold and silver medals, and (ii) the ways to choose 2 hall monitors with identical duties.

> [!check]- Answer & Why  
> (i) $8\cdot7=56$. Swapping the two students changes who gets gold.
>
> (ii) $\dbinom{8}{2}=56\div2=28$. Swapping the two names leaves the same pair of monitors, so each pair was counted $2!$ times.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the connection  
> In your own words, why does $\dbinom{5}{2}$ count both the 2-member subsets of $\{1,2,3,4,5\}$ and the coefficient of $a^3b^2$ in $(a+b)^5$?

> [!check]- Answer & Why  
> Label the five brackets $1$ to $5$. Choosing a 2-member subset says exactly which brackets supply $b$, and the other three supply $a$. This produces one copy of $a^3b^2$. Different subsets produce different raw products, and every raw product of this type comes from one such subset. The two collections therefore match one for one, and both have $10$ members.

> [!question] 2. New setting: grid routes  
> You walk on a street grid and must take exactly $3$ blocks east and $2$ blocks north, moving only east or north. How many routes are there?

> [!check]- Answer & Why  
> There are $\dbinom{5}{2}=10$ routes. A route is a string of five moves, and it is fixed once you choose which two move positions are "north." The order of the *walk* matters, but the order in which you name the two north positions does not.

> [!question] 3. New algebra  
> Find the coefficient of $x^3$ in $(1-2x)^6$.

> [!check]- Answer & Why  
> Three of the six brackets must supply $-2x$, so the term is $\dbinom{6}{3}(1)^3(-2x)^3=20\cdot(-8x^3)=-160x^3$. The coefficient is $-160$. The count $20$ says how many raw products there are, and $(-2)^3$ says what number each one carries.

> [!question] 4. Stretch: count all subsets  
> Put $a=1$ and $b=1$ into the binomial theorem. What does the result say about a set with $n$ members?

> [!check]- Answer & Why  
> It gives $\displaystyle 2^n=\sum_{k=0}^{n}\binom{n}{k}$. The right side counts subsets of size $0$, size $1$, and so on up to size $n$. The left side counts the same subsets another way: each member is either in or out, giving $2$ options $n$ times.

**Ready to move on?** You should be able to answer questions 1 to 3 without looking back. If question 1 is hard, revisit the table in Step 3. If the counting is hard, revisit Step 1.

### Retention Anchors

**Core primitives**

- A combination is an unordered choice, which is a subset.
- $\dbinom{n}{k}=\dfrac{n!}{k!\,(n-k)!}$
- $\displaystyle(a+b)^n=\sum_{k=0}^{n}\binom{n}{k}a^{n-k}b^k$

**Causal links**

- Each group appears in $k!$ ordered lists → divide the ordered count by $k!$.
- Each raw product is fixed by which brackets supply $b$ → the coefficient is a subset count.
- Choosing $k$ items to take also chooses $n-k$ to leave → $\dbinom{n}{k}=\dbinom{n}{n-k}$.

**Boundary conditions**

- The counting formula assumes $n$ different items, each used at most once, with $0\le k\le n$.
- There is one way to choose nothing and one way to choose everything: $\dbinom{n}{0}=\dbinom{n}{n}=1$.
- The theorem as stated here is for whole-number powers.
- In general $(a+b)^n\ne a^n+b^n$. For example, $(1+1)^2=4$, while $1^2+1^2=2$.
- The coefficient of a term also includes any numbers inside $a$ and $b$, along with their signs.
