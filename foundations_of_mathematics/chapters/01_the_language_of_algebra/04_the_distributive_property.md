## The Distributive Property

### Advance Organizer

**Where you are:** In the last unit you learned that the commutative and associative properties let you reorder and regroup numbers that are *added* together, or numbers that are *multiplied* together, without changing the result. Those properties each stay inside one operation.

**The problem this unit solves:** Many expressions mix both operations, such as $3(4 + 2)$, a factor multiplying a group of added terms. You need a rule for what the multiplication does to what is inside the parentheses. Without one, you cannot safely rewrite these expressions in either direction.

**What you will learn:**

| New idea | Plain meaning |
| --- | --- |
| **Distribution** (as an area picture) | Multiplying a group means multiplying *every* added part of that group. |
| **Expanding** | Rewriting $a(b + c)$ as $ab + ac$, removing the parentheses. |
| **Factoring out a common factor** | Rewriting $ab + ac$ as $a(b + c)$, pulling a shared factor out in front. |

Recall that *terms* are the added parts of an expression and *factors* are the multiplied parts. This unit is about how a factor outside parentheses acts on the terms inside.

> [!question] Entry Prediction  
> Compute $3(4 + 2)$ by doing the parentheses first. Then compute $3 \cdot 4 + 3 \cdot 2$. Before you calculate, predict whether the two results will be equal. Then explain why they would or would not be.

> [!check]- Answer & Why  
> Parentheses first: $3(4 + 2) = 3 \cdot 6 = 18$. The other way: $3 \cdot 4 + 3 \cdot 2 = 12 + 6 = 18$. They are equal. Multiplying by 3 means "take 3 copies of the whole group." Each copy contains a 4 and a 2, so 3 copies contain three 4s and three 2s. Counting the group first or counting its parts first gives the same total.

### Concrete-to-Abstract Model

**Grounded case.** A tile floor has 3 rows. Each row has a block of 4 white tiles followed by a block of 2 gray tiles. How many tiles are there?

- **Whole-row view:** each row has $4 + 2 = 6$ tiles, so $3 \cdot 6 = 18$.
- **Block view:** the white blocks hold $3 \cdot 4 = 12$ tiles and the gray blocks hold $3 \cdot 2 = 6$ tiles, so $12 + 6 = 18$.

Both views count the same tiles, so they must agree.

**Structural picture.** The floor is one rectangle, 3 tall and $4 + 2$ wide. A dividing line splits it into two smaller rectangles.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 210" role="img" aria-label="Area model of 3 times (4 + 2) (svg_diagram)">  
 <title>Area model: 3(4 + 2) = 3·4 + 3·2 (svg_diagram)</title>  
 <rect x="60" y="50" width="160" height="120" fill="`#4a90d9`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
 <rect x="220" y="50" width="80" height="120" fill="`#e0a030`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
 <text x="140" y="115" text-anchor="middle" font-size="18" fill="currentColor">3 · 4 = 12</text>  
 <text x="260" y="115" text-anchor="middle" font-size="18" fill="currentColor">3 · 2 = 6</text>  
 <text x="140" y="38" text-anchor="middle" font-size="16" fill="currentColor">4</text>  
 <text x="260" y="38" text-anchor="middle" font-size="16" fill="currentColor">2</text>  
 <line x1="60" y1="44" x2="300" y2="44" stroke="currentColor" stroke-width="1" />  
 <text x="180" y="20" text-anchor="middle" font-size="16" fill="currentColor">whole width: 4 + 2</text>  
 <text x="40" y="115" text-anchor="end" font-size="16" fill="currentColor">3</text>  
 <text x="180" y="196" text-anchor="middle" font-size="16" fill="currentColor">3(4 + 2) = 3·4 + 3·2</text>  
</svg>

**The invariant.** The total area does not change however you count it. Replace 3, 4, and 2 with any numbers $a$, $b$, and $c$ and the picture still works:

$$
a(b + c) = ab + ac
$$

Reading left to right is **expanding**. Reading right to left is **factoring out a common factor**, where $a$ is the factor that both terms share. It is the same fact used in two directions.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: expanding with a variable

Expand $5(x + 7)$.

1. **Identify the shape.** The last operation is multiplication, with factor $5$ outside and the group $x + 7$ inside. The group has two added terms, $x$ and $7$.
2. **Multiply the outside factor by each term.** Doing so gives $5 \cdot x$ and $5 \cdot 7$. Both terms must be multiplied because 5 copies of the group means 5 copies of each term.
3. **Add the results.** $5x + 35$.

#### Worked example 2: a negative factor

Expand $-(7 - 3)$. First, the direct value: $7 - 3 = 4$, so $-(7 - 3) = -4$.

1. **Make the subtraction visible as addition.** Subtraction is adding the opposite, so $7 - 3 = 7 + (-3)$.
2. **Treat the leading minus sign as a factor of $-1$.** So $-(7 + (-3)) = (-1)(7) + (-1)(-3)$.
3. **Apply the sign rules.** $-7 + 3 = -4$. This matches the direct value.

So $-(a - b) = -a + b$. The minus sign flips **both** terms, including the one that was already negative.

> [!question] Faded step 1  
> Fill in the blank: $-2(x - 5) = -2(x + (-5)) = (-2)(x) + (-2)(-5) = -2x + \underline{\ \ \ }$

> [!check]- Answer & Why  
> The blank is $10$. The product of two negatives is positive, so $(-2)(-5) = +10$. The outside factor $-2$ multiplies *both* terms, and the second term was already negative, so its sign flips to positive.

#### Worked example 3: factoring out a common factor

Factor $12 + 18$ by pulling out the greatest common factor.

1. **Find the GCF.** Prime factorization gives $12 = 2^2 \cdot 3$ and $18 = 2 \cdot 3^2$. The shared primes are $2 \cdot 3$, so the GCF is $6$.
2. **Write each term as 6 times something.** $12 = 6 \cdot 2$ and $18 = 6 \cdot 3$.
3. **Pull the 6 out in front.** $6 \cdot 2 + 6 \cdot 3 = 6(2 + 3)$.
4. **Check by expanding back.** $6(2 + 3) = 6 \cdot 5 = 30$ and $12 + 18 = 30$.

> [!question] Faded step 2  
> Factor $12x + 18$ by pulling out the greatest common factor. Write the common factor, then the group that remains.

> [!check]- Answer & Why  
> $6(2x + 3)$. The GCF of $12$ and $18$ is $6$. The term $12x$ is $6 \cdot 2x$ and the term $18$ is $6 \cdot 3$. Expanding $6(2x + 3)$ gives $12x + 18$, which confirms the result.

#### Misconception repair

**Error 1:** $-(a - b) = -a - b$. Test it with $a = 7$ and $b = 3$. The left side is $-(7 - 3) = -4$. The right side is $-7 - 3 = -10$. They disagree. The minus sign acts on *both* terms, and $-(-b) = +b$, so the correct result is $-a + b$.

**Error 2:** $a(b + c) = ab + c$. Test it with $a = 3$, $b = 4$, and $c = 2$. The left side is $3 \cdot 6 = 18$. The right side is $12 + 2 = 14$. They disagree. The outside factor must reach *every* term in the group. In the picture, $c$ is not a lone width of 2. It sits in a rectangle that is also 3 tall.

### Exit Check (Production & Transfer)

> [!question] Question 1: Causal explanation  
> In your own words, explain why $a(b + c)$ must equal $ab + ac$. Use the area picture or the idea of copies of a group. Then say what goes wrong in $a(b + c) = ab + c$.

> [!check]- Answer & Why  
> $a(b + c)$ is $a$ copies of a group containing $b$ and $c$. Counting by blocks, $a$ copies of $b$ give $ab$ and $a$ copies of $c$ give $ac$, and together they give $ab + ac$. In the picture, a rectangle $a$ tall and $b + c$ wide has the same area as two rectangles $a$ tall, one $b$ wide and one $c$ wide. The wrong version leaves $c$ as a single copy, so it counts only one copy of the second block instead of $a$ copies. Testing with $a = 3$, $b = 4$, $c = 2$ shows the mismatch: $18 \neq 14$.

> [!question] Question 2: Novel application  
> **(a)** Expand $-4(2x - 3)$.  
> **(b)** Factor $-3x - 6$ by pulling out $-3$.  
> **(c)** Use distribution to compute $7 \cdot 52$ without a calculator.

> [!check]- Answer & Why  
> **(a)** $-4(2x - 3) = -4(2x + (-3)) = (-4)(2x) + (-4)(-3) = -8x + 12$. Both terms are multiplied by $-4$, and the second product is positive because two negatives multiply to a positive.
>
> **(b)** $-3x - 6 = (-3)(x) + (-3)(2) = -3(x + 2)$. Check by expanding: $-3 \cdot x + (-3) \cdot 2 = -3x - 6$. Pulling out a negative factor makes every remaining term positive here, because each original term was negative.
>
> **(c)** $7 \cdot 52 = 7(50 + 2) = 7 \cdot 50 + 7 \cdot 2 = 350 + 14 = 364$. Splitting 52 into easy parts turns one hard multiplication into two easy ones. This is expanding used as a calculation shortcut.

### Retention Anchors

**Core primitives**

- Distribution: $a(b + c) = ab + ac$, backed by an area picture in which one rectangle is split into two.
- Expanding goes from $a(b + c)$ to $ab + ac$. Factoring out a common factor goes from $ab + ac$ to $a(b + c)$.
- A leading minus sign acts as a factor of $-1$: $-(a - b) = -a + b$.

**Causal edges**

- Multiplication by $a$ means $a$ copies of the whole group, so every added term in the group gets multiplied.
- Subtraction is adding the opposite, so a negative term inside the group has its sign flipped by a negative outside factor.
- The GCF is the best factor to pull out because it leaves the smallest remaining terms.

**Boundary conditions**

- Distribution needs a *factor times a group of added terms*. It does not apply to a product of two groups of terms, which this unit does not cover.
- After factoring, expand back to confirm you recover the original expression.
- Next unit: the ch01.it05 preview builds on rewriting expressions by recognizing which parts of an expression can be gathered, and on recording why each rewrite is allowed.
