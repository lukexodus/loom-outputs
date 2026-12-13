## Fewer subproblems, smaller exponent: Karatsuba

### Advance Organizer

**Goal.** Multiply two $n$-digit numbers faster than the schoolbook method. You will derive the recurrence for a naive divide-and-conquer attempt, see it gain nothing, then use one algebraic identity to remove a subproblem and shrink the exponent.

**Refreshers from earlier units.**

- *Merge sort (ch05.it02):* divide the input, solve the pieces recursively, combine the answers. The combine step costs extra work.
- *Recursion-tree pattern (ch04.it06):* for $T(n)=a\,T(n/b)+f(n)$, compare $a/b^d$ with $1$ when $f(n)=n^d$. If it is above 1, the leaves dominate and the total is about the leaf count.
- *Algebra (ch00.it06):* expanding a product and rearranging one equation for one unknown.

**Conventions (stated defaults).**

- The input size $n$ is the number of digits.
- One *primitive operation* is one single-digit add or multiply.
- $n$ is a power of 2, so halving always works.
- We use base 10.

**Baseline.** Schoolbook multiplication multiplies every digit of $x$ by every digit of $y$. That is $n\cdot n = n^2$ digit products, so $\Theta(n^2)$.

**When this applies.** Use this procedure when a problem splits into independent same-type subproblems and you can trade one recursive call for a few cheap linear-time operations.

---

> [!question] Entry Prediction  
> Split $x$ and $y$ (each $n$ digits) at the middle. Let $m=n/2$ and $B=10^m$. Write $x = a\cdot B + b$ and $y = c\cdot B + d$, where $a,b,c,d$ each have $m$ digits.
>
> Expanding, $xy = ac\cdot B^2 + (ad+bc)\cdot B + bd$.
>
> Suppose you compute the four products $ac,\ ad,\ bc,\ bd$ by recursive calls. Everything else is shifting (appending zeros) and adding, which costs about $n$ steps in total. **Predict:** what recurrence does this give, and is it faster than $\Theta(n^2)$?
>
> > [!check]- Answer & Why  
> > Each call makes **4** recursive calls on **half-size** inputs, plus linear work:
> >
> > $$
> > T(n)=4T(n/2)+n.
> > $$
> >
> > Here $a=4$, $b=2$, $d=1$, so $a/b^d = 4/2 = 2 > 1$. The leaves dominate. There are $4^{\log_2 n}=(2^{\log_2 n})^2=n^2$ leaves, so $T(n)=\Theta(n^2)$.
> >
> > Splitting alone gains nothing. Each halving makes a problem four times smaller in total work, but you get four of them, and these two effects cancel exactly in the exponent.

---

### Conceptual Why + Worked Example

**The idea.** The exponent is set by the *number of subproblems per call* ($a=4$). If we could get the middle term $ad+bc$ using only **one** product instead of two, we would need three products total. The tool is expanding and rearranging.

**Step 1: Concrete numbers.** Take $x=1234$, $y=5678$, $m=2$, $B=100$. Then $a=12,\ b=34,\ c=56,\ d=78$.

**Step 2: The four-product way (for reference).**

- $ac=12\cdot56=672$
- $bd=34\cdot78=2652$
- $ad=12\cdot78=936$
- $bc=34\cdot56=1904$
- $ad+bc=2840$

$xy = 672\cdot10^4 + 2840\cdot10^2 + 2652 = 7{,}006{,}652$.

**Step 3: One product that contains the middle term.** Compute $(a+b)(c+d)=46\cdot134=6164$. This is not $2840$, but it is close in structure. Subtract the two products we already have:

$$
6164-672-2652 = 2840.
$$

That is exactly $ad+bc$. We got it from **one** extra product, not two.

**Step 4: Why it works (the abstract identity).** Expand:

$$
(a+b)(c+d)=ac+ad+bc+bd.
$$

Rearrange for the unknown we want:

$$
ad+bc=(a+b)(c+d)-ac-bd.
$$

This holds for any numbers. We were already computing $ac$ and $bd$, so only $(a+b)(c+d)$ is new.

```mermaid
flowchart TD
    A["Call on x, y (n digits)"] --> S["Split: a,b and c,d (n/2 digits each)"]
    S --> P1["Recursive call: ac"]
    S --> P2["Recursive call: bd"]
    S --> P3["Recursive call: (a+b)(c+d)"]
    P1 --> C["Combine in linear time: middle = P3 - P1 - P2, then shift and add"]
    P2 --> C
    P3 --> C
    C --> R["Result: ac*B^2 + middle*B + bd"]
```

**Step 5: Read off the recurrence.** Each call makes **three** half-size recursive calls. The extra work is a constant number of linear-time operations on $O(n)$-digit numbers: computing $a+b$ and $c+d$, two subtractions, shifts, and final additions. Call it $cn$ for some constant $c$:

$$
T(n)=3T(n/2)+cn.
$$

(Detail: $a+b$ can have $m+1$ digits. This one-digit growth only affects constants, not the exponent. We treat the subproblem size as $n/2$.)

---

#### Step 6: Solve it with the recursion tree

| Level $i$ | Nodes | Size per node | Work per node | Level total |
| --- | --- | --- | --- | --- |
| 0 | $1$ | $n$ | $cn$ | $cn$ |
| 1 | $3$ | $n/2$ | $cn/2$ | $\tfrac32\,cn$ |
| 2 | $9$ | $n/4$ | $cn/4$ | $(\tfrac32)^2cn$ |
| $i$ | $3^i$ | $n/2^i$ | $cn/2^i$ | $cn\,(\tfrac32)^i$ |
| $L=\log_2 n$ | $3^L$ | $1$ | base case | about $3^L$ |

The level totals grow by the ratio $3/2>1$, so the **last level controls** the geometric sum:

$$
\sum_{i=0}^{L} cn\left(\tfrac32\right)^i=cn\cdot\frac{(3/2)^{L+1}-1}{1/2}\le 3\,cn\left(\tfrac32\right)^L = 3cn\cdot\frac{3^L}{2^L}=3c\cdot 3^L,
$$

because $2^L=n$.

**Leaf count.** Write $3=2^{\log_2 3}$. Then

$$
3^{L}=3^{\log_2 n}=\left(2^{\log_2 3}\right)^{\log_2 n}=\left(2^{\log_2 n}\right)^{\log_2 3}=n^{\log_2 3}.
$$

$$
\boxed{T(n)=\Theta\!\left(n^{\log_2 3}\right)\approx\Theta(n^{1.585})}
$$

since $2^{1.585}\approx3$. Compare the two recurrences:

| Recurrence | $a/b^d$ | Leaves | Result |
| --- | --- | --- | --- |
| $4T(n/2)+n$ | $2$ | $n^{\log_2 4}=n^2$ | $\Theta(n^2)$ |
| $3T(n/2)+n$ | $1.5$ | $n^{\log_2 3}$ | $\Theta(n^{1.585})$ |

Both are leaf-dominated, with the same linear combine cost. Only the subproblem count $a$ changed, and that is what moved the exponent.

---

### Faded Example

Multiply $x=4321$ and $y=1234$ with the three-product method. Fill each blank, then open the answer.

> [!question] Faded Example
>
> 1. Split with $m=2$, $B=100$: $a=43,\ b=21,\ c=12,\ d=34$.
> 2. $ac=\_\_\_$ and $bd=\_\_\_$.
> 3. $a+b=\_\_\_$ and $c+d=\_\_\_$, so $(a+b)(c+d)=\_\_\_$.
> 4. Middle term: $ad+bc=(a+b)(c+d)-ac-bd=\_\_\_$.
> 5. Combine: $xy=ac\cdot10^4+(\text{middle})\cdot10^2+bd=\_\_\_$.
> 6. Without computing $ad$ and $bc$ separately, how would you check step 4?
>
> > [!check]- Answer & Why  
> > 2. $ac=43\cdot12=516$, $bd=21\cdot34=714$.  
> > 3. $a+b=64$, $c+d=46$, $64\cdot46=2944$.  
> > 4. $2944-516-714=1714$.  
> > 5. $516\cdot10^4+1714\cdot10^2+714=5{,}160{,}000+171{,}400+714=5{,}332{,}114$.  
> > 6. Check with the identity. $ad+bc=43\cdot34+21\cdot12=1462+252=1714$, which matches. This confirms the algebra, because $(a+b)(c+d)$ contains $ad+bc$ plus the two products we subtract away. You can also confirm $4321\cdot1234=5{,}332{,}114$ by schoolbook multiplication.

---

### Boundary Conditions & Failure Modes

**Misconception 1: "Fewer multiplications always means faster at every size."** The exponent wins only for large $n$. Karatsuba does extra additions and subtractions, which raise the constant $c$. Suppose (an assumed constant, for illustration only) schoolbook costs $n^2$ and Karatsuba costs $10\,n^{1.585}$:

| $n$ | $n^2$ | $10\,n^{1.585}$ (approx.) | Faster |
| --- | --- | --- | --- |
| 16 | 256 | 810 | schoolbook |
| 256 | 65,536 | 65,500 | about equal |
| 1024 | 1,048,576 | 590,000 | Karatsuba |

The crossover depends on the real constant, which is why practical implementations switch to schoolbook below a cutoff size. Asymptotic growth rate and cost at a specific $n$ are different questions (recall: constant factors versus growth rate).

**Misconception 2: "The extra additions change the exponent."** They do not here. The additions are $\Theta(n)$, so $f(n)=cn$, $d=1$, and $3/2^1>1$: the leaves still dominate. The additions affect only the constant. The exponent would change if the combine step were larger. If it cost $\Theta(n^2)$, the ratio would be $3/4<1$ and the **root** would dominate, giving $\Theta(n^2)$ again.

**Other failure modes.**

- **Odd length or unequal halves.** Pad with leading zeros to a power of 2, which changes $n$ by at most a factor of 2.
- **Carry growth.** $a+b$ may have $m+1$ digits. This only perturbs constants.
- **Forgetting the base case.** Stop at single digits (or a larger cutoff) and multiply directly.
- **Counting only multiplications.** The recurrence must include *all* linear work in $f(n)$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (unassisted)  
> Close the notes. For multiplying two $n$-digit numbers by splitting into halves:  
> (a) Write the recurrence when all four products are computed recursively, and solve it.  
> (b) Derive the identity that gives $ad+bc$ from one product.  
> (c) Write and solve the recurrence for the three-product method.
>
> > [!check]- Answer & Why  
> > (a) $T(n)=4T(n/2)+n$. Ratio $4/2=2>1$, so leaves dominate: $4^{\log_2 n}=n^2$ leaves, giving $\Theta(n^2)$. No gain over schoolbook.
> >
> > (b) Expand $(a+b)(c+d)=ac+ad+bc+bd$. Subtract $ac$ and $bd$, which are already computed: $ad+bc=(a+b)(c+d)-ac-bd$.
> >
> > (c) $T(n)=3T(n/2)+cn$. Level $i$ has $3^i$ nodes, each doing $cn/2^i$ work, so level cost is $cn(3/2)^i$. The ratio $3/2>1$ makes the last level control the sum. Leaves: $3^{\log_2 n}=n^{\log_2 3}$. So $T(n)=\Theta(n^{\log_2 3})\approx\Theta(n^{1.585})$.

> [!question] Transfer (novel case)  
> Instead of halves, someone splits each number into **thirds** (pieces of $n/3$ digits). The naive method needs $9$ pieces-products. A clever identity might reduce this to $k$ products of size $n/3$, plus $cn$ linear work, so $T(n)=k\,T(n/3)+cn$.  
> (a) What is the exponent for $k=9$? For $k=6$? For $k=5$?  
> (b) Does $k=6$ beat Karatsuba? What is the largest whole $k$ that does?
>
> > [!check]- Answer & Why  
> > (a) The ratio is $k/3>1$ for these values, so leaves dominate. The depth is $\log_3 n$, so the leaf count is $k^{\log_3 n}=n^{\log_3 k}$.
> >
> > - $k=9$: $\log_3 9=2$, giving $\Theta(n^2)$.
> > - $k=6$: $\log_3 6=\frac{\ln 6}{\ln 3}\approx1.63$.
> > - $k=5$: $\log_3 5\approx1.465$.
> >
> > (b) $k=6$ gives about $1.63$, which is **larger** than Karatsuba's $1.585$, so it does not beat it. It still beats schoolbook's exponent of $2$. To beat Karatsuba we need $\log_3 k<\log_2 3$, that is $k<3^{\log_2 3}\approx5.70$. The largest whole $k$ is **5**. The general lesson is that the exponent is $\log_b a$, so what matters is how few subproblems you need relative to how much you shrink them.

---

### Retention Anchors

| Decision trigger | Action |
| --- | --- |
| A recursive method makes $a$ subproblems of size $n/b$ with linear combine | Exponent is $\log_b a$ when $a>b$ (leaves dominate) |
| Splitting gives no speedup | Look for an identity that reduces the subproblem count $a$, not one that shrinks the pieces |
| Need a quantity from several products | Expand a combined product and subtract what you already have |

**Invariants to keep in mind.**

- Total work is the sum over levels. With ratio $>1$ the last level dominates, and its size is the leaf count $a^{\log_b n}=n^{\log_b a}$.
- The identity $ad+bc=(a+b)(c+d)-ac-bd$ is exact algebra. It never changes the answer, only the number of products.

**Common error traps.**

- Concluding the additions raise the exponent. They only affect the constant while the combine cost stays $\Theta(n)$.
- Assuming Karatsuba is faster at *every* $n$. The crossover depends on constants, so use schoolbook for small inputs.
- Writing $T(n)=3T(n/2)$ and forgetting the $+cn$ term.
- Mixing up $\log_2 3\approx1.585$ with $\log_3 2\approx0.63$.
