## Arithmetic and Geometric Series

### Advance Organizer

**Where you are.** Chapter 15 is about sequences and sums. The last unit gave you sigma notation: $\sum_{k=1}^{n} a_k$ means "add the terms $a_k$ as the index $k$ runs from 1 to $n$." This unit asks whether you can get that total without adding term by term, and what happens when the list never ends.

**Words pre-trained for this unit:**

- **Series:** the sum of the terms of a sequence.
- **Partial sum $S_n$:** the sum of only the first $n$ terms.
- **Closed form:** a formula that gives $S_n$ straight from a few inputs, with no long addition.
- **Arithmetic sequence:** each term is the previous one plus a constant *difference* $d$, so $a_k = a_1 + (k-1)d$.
- **Geometric sequence:** each term is the previous one times a constant *ratio* $r$, so $a_k = a\,r^{k-1}$, where $a$ is the first term.

**Two refreshers.**

- *Rational expressions (ch08.it02):* you may divide both sides by a nonzero quantity, so we will divide by $1-r$ only when $r \neq 1$.
- *Absolute value (ch04.it03):* $|x|$ is the distance of $x$ from 0, so $|r|<1$ means $r$ lies less than 1 unit from zero.

**Problem solved.** Adding 1,000 terms by hand is slow, and adding infinitely many terms by hand is impossible. You will derive two closed forms, then use one of them to decide whether an endless sum settles on a number. That idea is the base for how calculus and probability treat "infinitely many steps."

**Introduced here (3):** the pairing argument, the shift-and-subtract argument, and convergence when $|r|<1$.

---

> [!question] Entry Prediction  
> Commit to an answer for each part *before* opening the answer below.
>
> **(a)** To add $1+2+3+\cdots+100$, pair the first term with the last, the second with the second-to-last, and so on. What does each pair add to, how many pairs are there, and what is the total?
>
> **(b)** Piece by piece, add $\tfrac12+\tfrac14+\tfrac18+\tfrac1{16}+\cdots$ with no end. Every term is positive and there are infinitely many. Does the running total eventually pass any number you name, or does it stay below some ceiling? If it stays below one, what is the ceiling?

> [!check]- Answer & Why  
> **(a)** Every pair adds to 101 ($1+100,\ 2+99,\ 3+98,\dots$). There are 50 pairs, so the total is $50\cdot101=5050$. The pairs match because moving one end up by 1 moves the other end down by 1, and the two changes cancel.
>
> **(b)** It stays below a ceiling, and the ceiling is 1. Each new term fills exactly half of what is still empty in a bar of length 1, so the uncovered gap halves every step and never disappears. If you guessed "grows forever," that is the misconception this unit repairs.

---

### Concrete-to-Abstract Model

#### Step 1: Arithmetic, from a concrete list to the pairing argument

Take the concrete list $2,\,5,\,8,\,11,\,14$ ($a_1=2$, $d=3$, $n=5$). Write it forwards, then backwards underneath, and add each column.

| position $k$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| forwards | 2 | 5 | 8 | 11 | 14 |
| backwards | 14 | 11 | 8 | 5 | 2 |
| column sum | 16 | 16 | 16 | 16 | 16 |

Both rows together contain $S$ twice, so $2S = 5\cdot16 = 80$ and $S=40$. Check: $2+5+8+11+14=40$ ✓.

**Why every column is equal (the abstract version).** Column $k$ pairs $a_k$ with $a_{n+1-k}$:

$$
a_k + a_{n+1-k} = \big[a_1+(k-1)d\big] + \big[a_1+(n-k)d\big] = 2a_1+(n-1)d = a_1+a_n.
$$

The $k$ cancels. Going one step right on the top row adds $d$, and going one step right on the bottom row subtracts $d$. This is the **pairing argument**. It gives $2S_n = n(a_1+a_n)$, so

$$
\boxed{S_n=\frac{n\,(a_1+a_n)}{2}}
$$

In words, the sum is the number of terms times the average of the first and last term. Since $a_n = a_1+(n-1)d$, an equivalent form is $S_n=\frac{n}{2}\big(2a_1+(n-1)d\big)$.

#### Step 2: Geometric, from a concrete list to the shift-and-subtract argument

Take $3+6+12+24+48$ ($a=3$, $r=2$, $n=5$). Multiply the whole sum by $r=2$. Each term becomes the *next* term in the list, so the copy lines up one slot to the right:

```plaintext
 S = 3 + 6 + 12 + 24 + 48
2S =     6 + 12 + 24 + 48 + 96
```

Subtract the top line from the bottom line. Everything in the middle cancels, leaving $2S - S = 96 - 3$, so $S=93$. Check: $3+6+12+24+48=93$ ✓.

**Abstract version.** Write $S_n = a + ar + \cdots + ar^{n-1}$. Then:

| Line | Reason |
| --- | --- |
| $rS_n = ar + ar^2+\cdots+ar^{n-1}+ar^{n}$ | multiplying by $r$ moves every term one slot over |
| $S_n - rS_n = a - ar^n$ | the middle terms appear in both lines and cancel |
| $(1-r)S_n = a(1-r^n)$ | factoring out the common factor $S_n$ on the left and $a$ on the right |
| $S_n = a\,\dfrac{1-r^n}{1-r}$ | divide by $1-r$, which is legal only when $r\neq1$ |

This is the **shift-and-subtract argument**. The excluded value $r=1$ is a hidden division by zero. In that case every term equals $a$, so $S_n = na$ directly. Because the steps work for any $n$, the formula holds for every $n$.

---

#### Step 3: When an endless geometric series settles

Rewrite the closed form by splitting the fraction. Let $L=\dfrac{a}{1-r}$. Then

$$
S_n = \frac{a}{1-r} - \frac{a}{1-r}\,r^n = L - L\,r^n,\qquad\text{so}\qquad |S_n - L| = |L|\,|r|^n.
$$

The distance between the running total and $L$ is $|L|$ times $|r|^n$. Taking absolute values only removes any sign from $r^n$, so that distance depends on how $|r|^n$ behaves:

- **If $|r|<1$:** each extra factor multiplies the distance by a number less than 1, so the gap shrinks toward 0. Beyond some $n$ the running total stays closer to $L$ than any gap you name. We say the series **converges** (it *settles*), and its sum is $\dfrac{a}{1-r}$.
- **If $|r|\ge1$:** $|r|^n$ stays at least 1, so the totals never close in on $L$. Examples: $r=1$ gives $S_n=na$, which grows. $r=-1$ gives $a,0,a,0,\dots$, which bounces. $r=2$ gives totals that grow in size.

In sigma notation, $\sum_{k=1}^{\infty} a r^{k-1}=\sum_{k=0}^{\infty} a r^{k}=\dfrac{a}{1-r}$ when $|r|<1$. The two sums have the same terms, and only the starting index has shifted.

The entry example: $a=\tfrac12$ and $r=\tfrac12$ give $S_n = 1-(\tfrac12)^n$, which is $0.5,\ 0.75,\ 0.875,\ 0.9375,\dots$, and the sum is $\dfrac{1/2}{1-1/2}=1$.

(svg_diagram) Each piece fills half the remaining bar, so the gap halves and the total approaches 1.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 135" width="460" height="135" role="img" aria-labelledby="t1 d1">  
<title id="t1">(svg_diagram) Halving pieces fitting inside a bar of length 1</title>  
<desc id="d1">A bar from 0 to 1 is covered by pieces of length one half, one quarter, one eighth, one sixteenth and so on. A small uncovered gap remains at the right end and halves with every new piece.</desc>  
<rect x="20" y="40" width="200" height="40" fill="`#cfe3f7`" stroke="#333" />  
<rect x="220" y="40" width="100" height="40" fill="`#e6f0fb`" stroke="#333" />  
<rect x="320" y="40" width="50" height="40" fill="`#cfe3f7`" stroke="#333" />  
<rect x="370" y="40" width="25" height="40" fill="`#e6f0fb`" stroke="#333" />  
<rect x="395" y="40" width="12.5" height="40" fill="`#cfe3f7`" stroke="#333" />  
<rect x="407.5" y="40" width="12.5" height="40" fill="none" stroke="#333" stroke-dasharray="3 2" />  
<text x="120" y="65" font-size="14" text-anchor="middle" font-family="sans-serif">1/2</text>  
<text x="270" y="65" font-size="14" text-anchor="middle" font-family="sans-serif">1/4</text>  
<text x="345" y="65" font-size="12" text-anchor="middle" font-family="sans-serif">1/8</text>  
<text x="382" y="33" font-size="10" text-anchor="middle" font-family="sans-serif">1/16</text>  
<text x="413" y="33" font-size="10" text-anchor="middle" font-family="sans-serif">gap</text>  
<text x="20" y="100" font-size="12" text-anchor="middle" font-family="sans-serif">0</text>  
<text x="420" y="100" font-size="12" text-anchor="middle" font-family="sans-serif">1</text>  
<text x="230" y="125" font-size="12" text-anchor="middle" font-family="sans-serif">After n pieces the uncovered gap is (1/2)^n: it halves every step.</text>  
</svg>

**Structure of the whole unit:**

```mermaid
flowchart TD
  S["Series: add terms of a sequence. Partial sum S_n = first n terms"] --> A["Constant difference d (arithmetic)"]
  S --> G["Constant ratio r (geometric)"]
  A --> P["Pairing argument: write S_n forwards and backwards, then add"]
  P --> PF["S_n = n(a_1 + a_n)/2"]
  G --> H["Shift-and-subtract: S_n minus r times S_n leaves two terms"]
  H --> HF["S_n = a(1 - r^n)/(1 - r), r not equal to 1"]
  HF --> Q{"Is |r| < 1?"}
  Q -- "yes: gap |L||r|^n shrinks" --> C["Settles: sum = a/(1 - r)"]
  Q -- "no: gap does not shrink" --> D["Partial sums never settle"]
```

**Invariant to carry forward.** Each argument works because the structure cancels something. Pairing cancels the $k$-dependence, since $+d$ meets $-d$. Shift-and-subtract cancels all the middle terms. Convergence depends on one question: does $|r|^n$ shrink?

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: arithmetic, with term counting

**Find $7+11+15+\cdots+99$.**

1. **Identify the type.** $11-7=4$ and $15-11=4$, so the difference is constant: $a_1=7$, $d=4$.
2. **Find $n$.** The last term is $a_n = 99$, so $99 = 7+4(n-1)$. Subtract 7: $92=4(n-1)$. Divide by 4: $23=n-1$. So $n=24$. *Why $+1$:* 23 counts the steps between terms, and a list has one more term than it has steps.
3. **Apply the pairing formula.** $S_{24}=\dfrac{24(7+99)}{2}=12\cdot106=1272$.
4. **Reasonableness check.** The average of the first and last term is 53, and $24\cdot 53=1272$ ✓.

#### Faded Example 1

> [!question] Faded Step  
> **Find $3+8+13+\cdots+98$.** Fill in each blank.
>
> 1. $d=$ ___.
> 2. $98 = 3 + \_\_\,(n-1)$, so $n-1=$ ___ and $n=$ ___.
> 3. $S_n=\dfrac{n(a_1+a_n)}{2}=\dfrac{\_\_(3+98)}{2}=$ ___.

> [!check]- Answer & Why
>
> 1. $d=5$.
> 2. $98=3+5(n-1)$ gives $95=5(n-1)$, so $n-1=19$ and $n=20$.
> 3. $S_{20}=\dfrac{20\cdot101}{2}=10\cdot101=1010$.
>
> *Why:* the only step that needs care is counting. The 19 is the number of steps, so $n$ is one more. Check: the average of the ends is $50.5$, and $20\cdot50.5=1010$ ✓.

#### Worked Example 2: finite geometric with a negative ratio

**Find $5-10+20-40+80-160$.**

1. **Identify the type.** $\frac{-10}{5}=-2$ and $\frac{20}{-10}=-2$, so $a=5$, $r=-2$, and there are $n=6$ terms.
2. **Substitute with parentheses.** $S_6=5\cdot\dfrac{1-(-2)^6}{1-(-2)}$. The parentheses matter, because without them $-2^6$ would be $-64$.
3. **Evaluate.** An even power of a negative number is positive, so $(-2)^6=64$. The numerator is $1-64=-63$ and the denominator is $1+2=3$. Then $S_6=5\cdot\dfrac{-63}{3}=-105$.
4. **Check by direct addition.** $5-10=-5$, then $+20=15$, then $-40=-25$, then $+80=55$, then $-160=-105$ ✓.

#### Worked Example 3: does an endless series settle?

**Decide whether $12+4+\tfrac43+\cdots$ settles, and find its sum if it does.**

1. **Find the ratio.** $r=\dfrac{4}{12}=\dfrac13$, and the next check is $\dfrac{4/3}{4}=\dfrac13$ ✓.
2. **Test the condition.** $|r|=\tfrac13<1$, so the series settles.
3. **Apply $\dfrac{a}{1-r}$.** $\dfrac{12}{1-\frac13}=\dfrac{12}{\frac23}=12\cdot\dfrac32=18$. (Division is multiplication by the reciprocal.)
4. **Check against partial sums.** $S_1=12,\ S_2=16,\ S_3\approx17.33,\ S_4\approx17.78$. The gaps from 18 are $6,\ 2,\ \tfrac23,\ \tfrac29$. These match $18\cdot(\tfrac13)^n$, and each is one third of the last ✓.

#### Faded Example 2

> [!question] Faded Step  
> **Decide whether $6-3+\tfrac32-\tfrac34+\cdots$ settles, and find its sum if it does.**
>
> 1. $r=\dfrac{-3}{6}=$ ___, so $|r|=$ ___, which is (less than / not less than) 1.
> 2. If it settles, the sum is $\dfrac{a}{1-r}=\dfrac{6}{1-(\_\_)}=$ ___.
> 3. Check: compute $S_1,S_2,S_3,S_4$ and compare each to your sum.

> [!check]- Answer & Why
>
> 1. $r=-\tfrac12$, $|r|=\tfrac12$, which is less than 1, so it settles.
> 2. $\dfrac{6}{1-(-\frac12)}=\dfrac{6}{\frac32}=4$.
> 3. $S_1=6,\ S_2=3,\ S_3=4.5,\ S_4=3.75$. The totals bounce above and below 4, and each gap is half the previous one: $2,\ 1,\ 0.5,\ 0.25$.
>
> *Why:* a negative $r$ flips the direction of each step, but only $|r|$, the distance from zero, controls whether the gap shrinks. Alternating signs do not stop a series from settling.

#### Misconception Repair

> **Claim:** "If you add infinitely many positive terms, the total must be infinite."

This is a "for all" claim: *every* endless sum of positive numbers is infinite. One counterexample refutes it, and you already have one. $\tfrac12+\tfrac14+\tfrac18+\cdots$ has infinitely many terms, all positive, and its total is 1. The bar picture shows it directly, because the pieces never leave the bar.

**Why the intuition fails.** "Infinitely many" describes how *many* terms there are, not how *large* they are. Each term here is a fixed fraction $r$ of the one before. When $|r|<1$ the terms shrink fast enough that the total is capped.

**Boundary on the repair.** Shrinking terms are not automatically enough in general. The sum $1+\tfrac12+\tfrac13+\tfrac14+\cdots$ also has shrinking terms but grows without bound. For *geometric* series, though, the test is exact: it settles when $|r|<1$ and not otherwise.

**A companion trap.** The expression $\dfrac{a}{1-r}$ can be evaluated at $r=2$, giving $\dfrac{1}{1-2}=-1$ for $1+2+4+\cdots$. That is absurd, because every term is positive and growing. The formula is valid only when $|r|<1$. This links to rational function graphs (ch12.it03): as a function of $r$, $\dfrac{a}{1-r}$ has a vertical asymptote at $r=1$, and the excluded value is exactly where we divided by zero. The graph is a curve, but only the stretch with $|r|<1$ describes sums that settle.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words: (i) Why does subtracting $rS_n$ from $S_n$ leave only two terms in a geometric series? (ii) Would the pairing argument work on $3+6+12+24+48$? Test it on the columns, then explain what property of the sequence decides whether pairing works.

> [!check]- Answer & Why  
> **(i)** Multiplying by $r$ turns each term $ar^{k-1}$ into $ar^{k}$, which is the *next* term in the same list. So $rS_n$ is $S_n$ shifted one slot, and the overlapping terms cancel when you subtract. Only the unmatched first term $a$ and last term $ar^n$ remain.
>
> **(ii)** No. Forwards-plus-backwards columns give $3+48=51$, $6+24=30$ and $12+12=24$, which are not equal. Pairing needs a constant *difference*, so that each step right on one row ($+d$) is cancelled by the matching step on the other ($-d$). A geometric list changes by a *factor*, not an amount, so the columns do not cancel. Constant difference suits pairing, and constant ratio suits shift-and-subtract.

> [!question] Transfer 1: apply and decide  
> **(a)** A savings plan puts in 100 pesos in week 1 and 20 pesos more each week than the week before, for 26 weeks. What is the total saved?
>
> **(b)** A ball is dropped from 10 m. After every bounce it rises to 60% of its previous height. Assuming it keeps bouncing forever, what total distance does it travel (down and up)?

> [!check]- Answer & Why  
> **(a)** This is arithmetic with $a_1=100$, $d=20$, $n=26$. Then $a_{26}=100+25\cdot20=600$, and $S_{26}=\dfrac{26(100+600)}{2}=13\cdot700=9100$ pesos. Check: the average of the ends is 350, and $26\cdot350=9100$ ✓.
>
> **(b)** The first drop is 10 m. After that, each bounce goes up and then down by the same height. The heights are $6,\ 3.6,\ 2.16,\dots$, which is geometric with $a=6$, $r=0.6$, and $|r|<1$, so it settles. Their sum is $\dfrac{6}{1-0.6}=\dfrac{6}{0.4}=15$. The up-and-down travel is $2\cdot15=30$, and the total is $10+30=40$ m. The sum is finite even with infinitely many bounces, because each is 60% of the last.

> [!question] Transfer 2: spot the misuse  
> A student writes $1-1+1-1+\cdots=\dfrac{1}{1-(-1)}=\dfrac12$. Use the settling test and the partial sums to say what is wrong.

> [!check]- Answer & Why  
> Here $a=1$ and $r=-1$, so $|r|=1$, which is not less than 1. The condition for $\dfrac{a}{1-r}$ fails, and the formula does not apply. The partial sums confirm it: $1,0,1,0,\dots$ bounce forever and never settle on one number. In the gap formula $|S_n-L|=|L||r|^n$, we have $|r|^n=1$ for every $n$, so the gap to $\tfrac12$ never shrinks.

---

### Retention Anchors

**Core primitives**

- **Partial sum $S_n$:** the sum of the first $n$ terms. A series is the sum of a whole sequence.
- **Arithmetic:** $S_n=\dfrac{n(a_1+a_n)}{2}$, which is the number of terms times the average of the first and last.
- **Geometric:** $S_n=a\dfrac{1-r^n}{1-r}$ for $r\ne1$, and $S_n=na$ when $r=1$.
- **Infinite geometric:** if $|r|<1$, the sum is $\dfrac{a}{1-r}$.

**Causal edges**

- Constant difference $\to$ the column sums in pairing are equal $\to$ the closed form.
- Constant ratio $\to$ multiplying by $r$ shifts the list $\to$ the middle cancels $\to$ the closed form.
- $|S_n - L| = |L|\,|r|^n$ $\to$ the gap shrinks exactly when $|r|<1$ $\to$ the series settles.
- Counting: $n=\dfrac{a_n-a_1}{d}+1$, because steps are one fewer than terms.

**Boundary conditions**

- Shift-and-subtract divides by $1-r$, so it needs $r\ne1$. The case $r=1$ is handled separately.
- $\dfrac{a}{1-r}$ is valid only for $|r|<1$, and not merely $r\neq 1$. Check the test first, then use the formula.
- Infinitely many positive terms can have a finite total. For geometric series the test is exact, but for other series, shrinking terms alone do not guarantee it.
- These formulas were derived from structure for a general $n$. The next unit (ch15.it04) introduces a step-by-step proof style that confirms results like these in a new way.
