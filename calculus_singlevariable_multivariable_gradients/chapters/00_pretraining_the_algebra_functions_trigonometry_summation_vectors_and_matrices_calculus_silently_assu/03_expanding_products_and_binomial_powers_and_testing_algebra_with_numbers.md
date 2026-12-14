## Expanding products and binomial powers, and testing algebra with numbers

### Advance Organizer

**Goal.** By the end you will be able to:

- remove brackets from products like $(x+h)(x+h)$ and powers like $(x+h)^3$ without losing terms;
- predict the first two terms of $(x+h)^n$ on sight;
- test any claimed algebra rule by plugging in numbers.

**What you already have.** A function is a rule that gives exactly one output per input, so $f(x)=x^2$ means "multiply the input by itself". Order of operations says brackets are evaluated first.

**Vocabulary, pre-trained:**

- A **term** is a piece of an expression separated by $+$ signs, like the three pieces in $x^2+6x+9$.
- A **bracket** (or parenthesis) groups terms so they are treated as one lump.
- To **expand** is to rewrite a bracketed product as a plain sum of terms.
- A **coefficient** is the plain number multiplying a letter-part. In $6x$, the coefficient is $6$.
- An **identity** is a claim that two expressions are equal for every allowed number you could put in.
- A **counterexample** is one set of numbers that makes a claimed identity false.

**When to use this.** Whenever a formula contains a bracketed sum that is multiplied or raised to a power. Later, the expression $f(x+h)$ will appear constantly, and to use it you must be able to expand it.

> [!question] Entry Prediction  
> A classmate says $(a+b)^2 = a^2 + b^2$. Take $a=3$ and $b=2$. Work out both sides with arithmetic only. Do they match? If they don't, guess what the left side contains that the right side is missing.

> [!check]- Answer & Why  
> Left side: $(3+2)^2 = 5^2 = 25$. Right side: $3^2+2^2 = 9+4 = 13$. They do not match, so the claim is false.
>
> The difference is $25-13=12$, which is exactly $2\cdot 3\cdot 2$. The squared bracket produces *cross terms* (3 meeting 2, twice) that the classmate's version never creates. The rest of this unit explains where those cross terms come from.

---

### Conceptual Why + Worked Example

#### Step A: the distributive law, concretely

Start with plain numbers. Compute $3\times(4+5)$ two ways:

- Bracket first: $3\times 9 = 27$.
- Multiply the 3 into each piece: $3\times4 + 3\times5 = 12+15 = 27$. ✓

This is the **distributive law**: a multiplier outside a bracket multiplies every term inside.

$$
c\,(a+b) = ca + cb
$$

Picture a rectangle of height $c$ and width $a+b$. Cutting the width into an $a$-part and a $b$-part cuts the area into two rectangles, $ca$ and $cb$. The total area doesn't change.

#### Step B: two brackets, "everyone meets everyone"

For $(a+b)(c+d)$, treat the second bracket as one lump and distribute the first bracket over it:

$$
(a+b)(c+d) = a(c+d) + b(c+d) = ac + ad + bc + bd
$$

Every term in the first bracket meets every term in the second, giving $2\times2=4$ products. Numeric test: $(2+3)(4+5)=5\cdot9=45$, and $2\cdot4+2\cdot5+3\cdot4+3\cdot5 = 8+10+12+15 = 45$. ✓

#### Step C: worked example, $(x+h)^2$

A power means repeated multiplication, so $(x+h)^2$ is $(x+h)(x+h)$.

| Step | Work | Why |
| --- | --- | --- |
| 1 | $(x+h)(x+h)$ | Squaring means multiplying the bracket by itself. |
| 2 | $= x\cdot x + x\cdot h + h\cdot x + h\cdot h$ | Everyone meets everyone: four products. |
| 3 | $= x^2 + xh + hx + h^2$ | $x\cdot x$ is two $x$'s multiplied, written $x^2$. |
| 4 | $= x^2 + 2xh + h^2$ | $hx$ and $xh$ are the same product, because $2\times3=3\times2$. Two copies of the same term combine to $2xh$. |

**Number check.** With $x=3$ and $h=2$: the left side is $5^2=25$. The right side is $9+12+4=25$. ✓

The same fact appears as an area. A square of side $a+b$ must contain four pieces, and the two $ab$ rectangles are the cross terms.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 290" role="img" width="300" height="290">  
 <title>(svg_diagram) Square of side a+b split into pieces a², ab, ab, b²</title>  
 <rect x="10" y="10" width="160" height="160" fill="`#cfe3f7`" stroke="#333" stroke-width="2" />  
 <rect x="170" y="10" width="80" height="160" fill="`#f7e3b5`" stroke="#333" stroke-width="2" />  
 <rect x="10" y="170" width="160" height="80" fill="`#f7e3b5`" stroke="#333" stroke-width="2" />  
 <rect x="170" y="170" width="80" height="80" fill="`#d6efd0`" stroke="#333" stroke-width="2" />  
 <text x="90" y="95" font-size="20" text-anchor="middle" fill="#111">a·a = a²</text>  
 <text x="210" y="95" font-size="18" text-anchor="middle" fill="#111">a·b</text>  
 <text x="90" y="215" font-size="18" text-anchor="middle" fill="#111">a·b</text>  
 <text x="210" y="215" font-size="18" text-anchor="middle" fill="#111">b²</text>  
 <text x="90" y="272" font-size="14" text-anchor="middle" fill="#111">side a</text>  
 <text x="210" y="272" font-size="14" text-anchor="middle" fill="#111">side b</text>  
</svg>

Total area $=(a+b)^2 = a^2 + ab + ab + b^2$. The cross terms are real area, which is why $a^2+b^2$ alone comes up short.

#### Step D: worked example, $(x+h)^3$

Build it from the square you already have: $(x+h)^3 = (x+h)\cdot(x+h)^2 = (x+h)(x^2+2xh+h^2)$.

Distribute the $x$ across the second bracket:

$$
x\cdot x^2 + x\cdot 2xh + x\cdot h^2 = x^3 + 2x^2h + xh^2
$$

(Here $x\cdot x^2$ is three $x$'s multiplied, so $x^3$. Likewise $x\cdot 2xh = 2x^2h$.)

Distribute the $h$ across it:

$$
h\cdot x^2 + h\cdot 2xh + h\cdot h^2 = x^2h + 2xh^2 + h^3
$$

Add both lists and combine **like terms**, meaning terms with the identical letter-part:

$$
x^3 + (2x^2h + x^2h) + (xh^2 + 2xh^2) + h^3 = x^3 + 3x^2h + 3xh^2 + h^3
$$

**Number check.** With $x=2$ and $h=1$: the left side is $3^3=27$. The right side is $8+12+6+1=27$. ✓

---

#### Step E: the pattern for any whole-number power $n$

| Power | Expansion | Coefficients |
| --- | --- | --- |
| $(x+h)^1$ | $x + h$ | 1, 1 |
| $(x+h)^2$ | $x^2 + 2xh + h^2$ | 1, 2, 1 |
| $(x+h)^3$ | $x^3 + 3x^2h + 3xh^2 + h^3$ | 1, 3, 3, 1 |

Reading across: the number of $x$'s falls by one each term, the number of $h$'s rises by one, and the first two terms are always $x^n$ and $n\cdot x^{n-1}h$. Here $x^{n-1}$ means $n-1$ copies of $x$ multiplied, so for $n=3$ it is $x^2$.

**Why the second term has coefficient $n$.** Expanding $(x+h)^n$ means picking either $x$ or $h$ from each of the $n$ brackets and multiplying. To get a term with exactly one $h$, choose $h$ from one bracket and $x$ from the other $n-1$. There are $n$ brackets to choose the $h$ from, so there are $n$ such terms, all equal to $x^{n-1}h$. For $n=3$ the three picks are $h\cdot x\cdot x$, $x\cdot h\cdot x$, and $x\cdot x\cdot h$, which is the $3x^2h$ in the table.

**Numeric sanity check for $n=4$.** Take $x=10$ and $h=1$. Then $(10+1)^4 = 11^4 = 14641$. The predicted first two terms give $10^4 + 4\cdot10^3\cdot1 = 10000+4000 = 14000$. The leftover $641$ comes from the terms containing $h$ two or more times, which are small next to the first two. We did not derive those middle terms here, and the first two terms are all you need for now.

---

#### Preview: why calculus wants this (nothing here is new material to learn)

Let $f(x)=x^2$. Writing $f(x+h)$ means feeding the input $x+h$ into the rule. In composition language, it is the outer function "square" applied after the inner function "add $h$".

$$
f(x+h) - f(x) = x^2+2xh+h^2 - x^2 = 2xh + h^2
$$

Take $x=3$ and $h=0.1$. Then $f(3.1)-f(3) = 9.61-9 = 0.61$, and $2xh+h^2 = 0.6+0.01 = 0.61$. ✓ Notice that the part containing a single $h$ (here $2xh=0.6$) dominates, and the $h^2$ part ($0.01$) is tiny.

For two inputs, take $g(x,y)=x^2+y^2$. Nudging only $x$ gives $g(x+h,y)-g(x,y) = 2xh+h^2$. Nudging only $y$ by $k$ gives $2yk+k^2$. The single-nudge coefficients, $2x$ and $2y$, are the numbers the gradient will later collect into one list. Expansion is the machinery that exposes them.

---

### Faded Example

**Faded 1.** Expand $(x+4)^2$, filling in each blank.

1. $(x+4)(x+4) = x\cdot x + x\cdot 4 + 4\cdot x + 4\cdot 4$
2. $= x^2 + \_\_\_x + \_\_\_x + \_\_\_$
3. Combine like terms: $= x^2 + \_\_\_x + \_\_\_$
4. Number check at $x=1$: left side $=\_\_\_$, right side $=\_\_\_$.

> [!question]  
> Fill in the four steps before opening the key.

> [!check]- Answer & Why  
> 2. $x^2 + 4x + 4x + 16$. The products $x\cdot4$ and $4\cdot x$ are each $4x$, and $4\cdot4=16$.  
> 3. $x^2 + 8x + 16$. The two $4x$ terms are like terms, so their coefficients add: $4+4=8$.  
> 4. Left: $(1+4)^2=25$. Right: $1+8+16=25$. ✓
>
> Cross-check with the pattern: the middle coefficient is $2\times4=8$, matching the "2" in $2xh$ with $h=4$.

**Faded 2 (less scaffolding).** Expand $(x+2)^3$ using the pattern from Step E with $h=2$.

> [!question]  
> Write the four terms, then check at $x=1$.  
> Hint: the terms are $x^3$, $3x^2h$, $3xh^2$, $h^3$ with $h=2$.

> [!check]- Answer & Why
>
> - $x^3$ stays as is.
> - $3x^2h = 3x^2\cdot2 = 6x^2$.
> - $3xh^2 = 3x\cdot(2\cdot2) = 3x\cdot4 = 12x$.
> - $h^3 = 2\cdot2\cdot2 = 8$.
>
> So $(x+2)^3 = x^3+6x^2+12x+8$.
>
> Check at $x=1$: left side $3^3=27$. Right side $1+6+12+8=27$. ✓
>
> The common slip is writing $3xh^2$ as $3x\cdot2$ instead of $3x\cdot4$. The square applies to the whole $h$.

---

### Boundary Conditions & Failure Modes

**1. Squaring a sum is not squaring each piece.**  
$(a+b)^2 \neq a^2+b^2$ because the cross terms $2ab$ are missing. The same failure appears for powers: $(x+h)^3\neq x^3+h^3$.

**2. Minus signs.** Treat subtraction as adding a negative number.

$$
(x-h)^2 = (x+(-h))^2 = x^2 + 2x(-h) + (-h)^2 = x^2 - 2xh + h^2
$$

Here $(-h)\cdot(-h)=+h^2$, because a negative times a negative is positive. Check with $x=5$ and $h=2$: left side $3^2=9$, right side $25-20+4=9$. ✓

**3. The "first two terms" pattern is a start, not the whole answer.** It says nothing about the middle terms of $(x+h)^n$, and it applies only to whole-number powers $n=1,2,3,\dots$ (counting brackets). Fractional and negative powers are not covered here.

**4. Numeric checks have asymmetric power.**

- **One failing example disproves an identity.** You are done, though you should recompute once in case your arithmetic slipped.
- **One passing example proves nothing.** Test $(a+b)^2 = a^2+b^2$ at $a=1$, $b=0$. The left side is $1$ and the right side is $1$, so it passes, yet the claim is false (we refuted it with $a=3$, $b=2$). Zero kills every term containing it, so zeros, ones, and equal pairs are poor test values.

```mermaid
flowchart TD
  A["Claimed identity"] --> B["Pick small numbers: not 0, not 1, not equal"]
  B --> C["Evaluate left side and right side separately"]
  C --> D{"Equal?"}
  D -- "No" --> E["Disproved: identity is false. Recheck arithmetic once, then stop"]
  D -- "Yes" --> F["Not proven: consistent with this one example only"]
  F --> G["Try a different pair, or justify the rule by expansion"]
```

A rule becomes trustworthy through a derivation (as above), with numbers used as a check on your work.

---

### Exit Check (Unassisted Problem & Transfer)

**Problem 1.** Expand $(x+5)^3$ and verify your answer with numbers.

> [!question]  
> Do this without looking back. Use any method from this unit.

> [!check]- Answer & Why  
> With $h=5$: $x^3 + 3x^2(5) + 3x(5^2) + 5^3 = x^3+15x^2+75x+125$.
>
> Check at $x=1$: left side $6^3=216$. Right side $1+15+75+125=216$. ✓
>
> Each coefficient comes from the pattern $1, 3, 3, 1$ times a power of 5: $1$, $3\cdot5$, $3\cdot25$, $125$.

**Problem 2.** Without expanding fully, give the first two terms of $(x+h)^7$.

> [!question]  
> State the pattern you are using, and why the coefficient is what it is.

> [!check]- Answer & Why  
> The first two terms are $x^7 + 7x^6h$.
>
> The first term is $h$ chosen from none of the 7 brackets, so every bracket gives $x$. The second is $h$ chosen from exactly one of the 7 brackets and $x$ from the other 6. There are 7 ways to pick which bracket supplies the $h$, so the coefficient is 7.

**Problem 3 (refute).** A classmate claims $(x+h)^3 = x^3+h^3$ and "checked it" at $x=1$, $h=0$. Is the claim true? Why did their check pass?

> [!question]  
> Give one counterexample, then explain what went wrong with their check.

> [!check]- Answer & Why  
> The claim is false. At $x=2$, $h=1$: left side $3^3=27$, right side $8+1=9$. One failing pair disproves it.
>
> Their check passed because $h=0$ makes every term containing $h$ vanish, leaving $1=1$. The missing terms $3x^2h$ and $3xh^2$ are exactly the ones that $h=0$ hides. A passing example can never prove an identity.

**Problem 4 (transfer).** A student writes $(x+h)^2 - x^2 = 2xh$. Test it at $x=3$, $h=1$. Then repair it, and check your repair at $x=3$, $h=0.1$.

> [!question]  
> Compute both sides at the first pair, decide, repair, and re-check.

> [!check]- Answer & Why  
> At $x=3$, $h=1$: left side $16-9=7$, right side $2\cdot3\cdot1=6$. They differ, so the claim is false.
>
> The expansion gives $(x+h)^2-x^2 = 2xh+h^2$. The student dropped the $h^2$ term.
>
> Repaired check at $x=3$, $h=0.1$: left side $3.1^2-9 = 9.61-9=0.61$, right side $0.6+0.01=0.61$. ✓
>
> This also shows why $2xh$ alone is close, but not equal, when $h$ is small.

---

### Retention Anchors

**Decision triggers**

- A bracket raised to a power, or two brackets multiplied, means expand with everyone-meets-everyone.
- A claimed rule you haven't derived means test it with small unequal numbers before trusting it.
- $(x+h)^n$ with large $n$ means write $x^n + n\,x^{n-1}h$ first, and treat the rest as "terms with at least $h^2$".

**Invariants**

- Expanding never changes the value. Left and right sides must agree for every number.
- Distributing over $k$ terms and $m$ terms produces $k\cdot m$ products before combining like terms.
- Cross terms exist because every term in one bracket meets every term in the other.

**Common error traps**

| Trap | Why it fails | Fix |
| --- | --- | --- |
| $(a+b)^2=a^2+b^2$ | Omits both cross products $ab$ | Write the bracket twice and expand. |
| "It worked for $a=1,b=0$, so it's true" | Zero and one hide missing terms | One pass never proves. Test unequal numbers, then derive. |
| $3xh^2 = 3x\cdot h\cdot 2$ | Misreads the square | Square $h$ first, then multiply. |
| Forgetting $(-h)^2=+h^2$ | Sign slip in $(x-h)^2$ | Rewrite $x-h$ as $x+(-h)$ first. |

The next unit runs this expansion in reverse, going from a sum of terms back to a product of brackets.
