## Adding and Subtracting Fractions

### Advance Organizer

**Goal.** Compute any sum or difference of two signed fractions, such as $\frac{1}{2}+\frac{1}{3}$ or $-\frac{5}{6}+\frac{3}{8}$, and explain why each step is allowed.

**Refresher (from *Fractions as Numbers*).** A fraction $\frac{a}{b}$ is $a$ copies of $\frac{1}{b}$, where $\frac{1}{b}$ is one piece when a whole is cut into $b$ equal pieces. The top number (the **numerator**) counts pieces. The bottom number (the **denominator**) names how big each piece is.

**Tools you already own.**

- Equivalent fractions (multiplying by 1 in disguise) and reducing by a common factor.
- Least common multiple and prime factorization (from *Factors, Primes, GCF, and LCM*).
- Signed addition as movement on the number line, and subtraction as adding the opposite (from *Adding and Subtracting Signed Numbers*).

**Use this procedure** whenever two fractions are joined by $+$ or $-$ and their bottoms differ. If the bottoms already match, you can skip straight to counting.

**New ideas in this unit:** the common denominator (a shared unit) and the least common denominator.

---

> [!question] Entry Prediction  
> A student adds the tops and adds the bottoms:
>
> $$
> \frac{1}{2}+\frac{1}{3}=\frac{1+1}{2+3}=\frac{2}{5}
> $$
>
> Without learning any new rule, decide whether this answer can possibly be right. *Hint:* rewrite both $\frac{1}{2}$ and $\frac{2}{5}$ with a bottom of $10$ and compare them.

> [!check]- Answer & Why  
> It cannot be right. Using equivalent fractions, $\frac{1}{2}=\frac{5}{10}$ and $\frac{2}{5}=\frac{4}{10}$, so $\frac{2}{5}$ sits to the **left** of $\frac{1}{2}$ on the number line. But adding a positive amount is movement to the right, so $\frac{1}{2}+\frac{1}{3}$ must land to the right of $\frac{1}{2}$. The student's answer is smaller than a number they started with. The shortcut breaks because the bottoms are not counts to be added. They name the size of the piece, and you will see why that matters next.

---

### Conceptual Why + Worked Example

#### Why only like units combine

Compare two sentences:

| Sentence | Result | Why it works |
| --- | --- | --- |
| 3 apples + 2 apples | 5 apples | Same unit, so the counts add and the unit stays |
| 3 fifths + 2 fifths | 5 fifths | Same unit, so the counts add and the unit stays |
| 3 apples + 2 oranges | no single count | Different units, so there is nothing to count together |

In symbols, $\frac{3}{5}$ is $3$ copies of $\frac{1}{5}$ and $\frac{2}{5}$ is $2$ copies of $\frac{1}{5}$. Together that is $5$ copies of $\frac{1}{5}$:

$$
\frac{3}{5}+\frac{2}{5}=\frac{5}{5+0}\text{ is wrong; the correct result is }\frac{5}{5}\ \text{only if the unit were}\ \tfrac{1}{5}\ \text{five times}.
$$

That line is muddled, so here it is cleanly. $3$ copies of $\frac{1}{5}$ plus $2$ copies of $\frac{1}{5}$ is $5$ copies of $\frac{1}{5}$, which is $\frac{5}{5}$. The bottom stayed $5$ because the piece size did not change. Only the count changed.

A half and a third are different-sized pieces, like apples and oranges. "One half plus one third" is not "two of anything."

#### The fix: re-cut into a shared piece

We can't change the value of a fraction, but we can re-cut it into smaller equal pieces without changing how much it represents. That is exactly what equivalent fractions do. If both fractions are re-cut into the **same** piece size, the counts can be added.

**Key Points**

- A **common denominator** is a bottom number that both fractions can be rewritten to share. It is a *shared unit*.
- Any common multiple of the two bottoms works. For $2$ and $3$, the numbers $6$, $12$, and $18$ all work.
- The **least common denominator (LCD)** is the smallest one. It is the least common multiple of the two bottoms, so you already know how to find it.

#### The procedure

1. **Find the LCD.** Take the least common multiple of the bottoms.
2. **Re-cut each fraction.** Multiply top and bottom by the same number, namely LCD $\div$ old bottom. This multiplies by 1, so the value is unchanged.
3. **Combine the tops as signed numbers.** Keep the bottom. For subtraction, add the opposite of the second top.
4. **Reduce** by the greatest common factor of the new top and bottom.

---

#### Worked Example 1: $\frac{1}{2}+\frac{1}{3}$

```
(svg_diagram below)
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 250" width="100%" role="img">  
<title>(svg_diagram) One half and one third re-cut into sixths</title>  
<text x="30" y="22" font-size="14" fill="currentColor">1/2 : two equal pieces, one shaded</text>  
<rect x="30" y="30" width="180" height="34" fill="`#4C9BE8`" fill-opacity="0.6" stroke="currentColor" />  
<rect x="210" y="30" width="180" height="34" fill="none" stroke="currentColor" />  
<text x="30" y="88" font-size="14" fill="currentColor">1/3 : three equal pieces, one shaded</text>  
<rect x="30" y="96" width="120" height="34" fill="`#F29C38`" fill-opacity="0.6" stroke="currentColor" />  
<rect x="150" y="96" width="120" height="34" fill="none" stroke="currentColor" />  
<rect x="270" y="96" width="120" height="34" fill="none" stroke="currentColor" />  
<text x="30" y="154" font-size="14" fill="currentColor">Both re-cut into sixths: 3 blue + 2 orange = 5 sixths</text>  
<rect x="30" y="162" width="60" height="34" fill="`#4C9BE8`" fill-opacity="0.6" stroke="currentColor" />  
<rect x="90" y="162" width="60" height="34" fill="`#4C9BE8`" fill-opacity="0.6" stroke="currentColor" />  
<rect x="150" y="162" width="60" height="34" fill="`#4C9BE8`" fill-opacity="0.6" stroke="currentColor" />  
<rect x="210" y="162" width="60" height="34" fill="`#F29C38`" fill-opacity="0.6" stroke="currentColor" />  
<rect x="270" y="162" width="60" height="34" fill="`#F29C38`" fill-opacity="0.6" stroke="currentColor" />  
<rect x="330" y="162" width="60" height="34" fill="none" stroke="currentColor" />  
<text x="30" y="226" font-size="14" fill="currentColor">The shared piece (1/6) lets the shaded parts be counted together.</text>  
</svg>

- **Step 1, LCD.** Multiples of $2$: $2,4,6,8,\dots$. Multiples of $3$: $3,6,9,\dots$. The first shared one is $6$, so the LCD is $6$.
- **Step 2, re-cut.** $2\times 3=6$, so multiply by $\frac{3}{3}$ (which is $1$): $\frac{1}{2}=\frac{1\times 3}{2\times 3}=\frac{3}{6}$. Likewise $3\times 2=6$, so $\frac{1}{3}=\frac{1\times 2}{3\times 2}=\frac{2}{6}$.
- **Step 3, combine.** $3$ copies of $\frac{1}{6}$ plus $2$ copies of $\frac{1}{6}$ is $5$ copies of $\frac{1}{6}$:

  $$
  \frac{3}{6}+\frac{2}{6}=\frac{5}{6}
  $$
- **Step 4, reduce.** $5$ and $6$ share no common factor except $1$, so $\frac{5}{6}$ stays.
- **Sanity check.** $\frac{5}{6}$ is to the right of $\frac{1}{2}=\frac{3}{6}$, as the entry prediction required.

#### Worked Example 2: $\frac{7}{12}-\frac{1}{4}$

- **Step 1, LCD.** $12=2\cdot2\cdot3$ and $4=2\cdot2$. The least common multiple uses each prime as often as it appears most: $2\cdot2\cdot3=12$. The LCD is $12$, which is already one of the bottoms, so $\frac{7}{12}$ needs no change.
- **Step 2, re-cut.** $12\div4=3$, so $\frac{1}{4}=\frac{1\times3}{4\times3}=\frac{3}{12}$.
- **Step 3, combine.** Subtraction is adding the opposite, so we add $-\frac{3}{12}$ to $\frac{7}{12}$. That means start at $7$ twelfths and move $3$ twelfths to the left, landing on $4$ twelfths:

  $$
  \frac{7}{12}-\frac{3}{12}=\frac{4}{12}
  $$
- **Step 4, reduce.** The greatest common factor of $4$ and $12$ is $4$. Dividing top and bottom by $4$ gives $\frac{1}{3}$.

---

### Faded Example

Work $\frac{7}{10}-\frac{11}{15}$. Step 1 is done for you.

- **Step 1.** $10=2\cdot5$ and $15=3\cdot5$, so the LCD is $2\cdot3\cdot5=30$.
- **Step 2.** $\frac{7}{10}=\frac{7\times3}{10\times3}=\frac{\ ?\ }{30}$ and $\frac{11}{15}=\frac{11\times\ ?\ }{15\times\ ?\ }=\frac{\ ?\ }{30}$.
- **Step 3.** Subtract the new tops by adding the opposite. Where does the result land relative to zero?
- **Step 4.** Reduce if possible.

> [!question] Fill in the missing steps  
> Complete Steps 2 to 4 and give the final fraction.

> [!check]- Answer & Why  
> **Step 2:** $\frac{7}{10}=\frac{21}{30}$, and $30\div15=2$, so $\frac{11}{15}=\frac{22}{30}$.  
> **Step 3:** $21+(-22)$: start at $21$ thirtieths and move $22$ thirtieths left. That passes zero and ends one step past it, at $-1$. So the result is $-\frac{1}{30}$.  
> **Step 4:** $1$ has no common factor with $30$ besides $1$, so it stays.  
> **Why the answer is negative:** $\frac{22}{30}$ is more than $\frac{21}{30}$, so taking away the larger amount from the smaller one lands left of zero. This is the same signed-movement idea as with whole numbers. Only the unit changed, from ones to thirtieths.

---

### Boundary Conditions & Failure Modes

**The tempting shortcut.** The rule "add tops, add bottoms," written $\frac{a}{b}+\frac{c}{d}=\frac{a+c}{b+d}$, is false. A one-line counterexample: half plus half must be a whole, but

$$
\frac{1}{2}+\frac{1}{2}\overset{?}{=}\frac{1+1}{2+2}=\frac{2}{4},
$$

which reduces to $\frac{1}{2}$. Adding the bottoms makes the pieces smaller, so the answer cannot grow the way a sum must.

| Failure mode | What it looks like | Fix |
| --- | --- | --- |
| Adding bottoms | $\frac{3}{6}+\frac{2}{6}=\frac{5}{12}$ | Same-size pieces stay the same size. Keep the bottom: $\frac{5}{6}$. |
| Changing only one number when re-cutting | $\frac{1}{2}\to\frac{1}{6}$ | Multiply top **and** bottom by the same number so you multiply by $1$. |
| Using the wrong multiplier | $\frac{1}{3}\to\frac{3}{6}$ | The multiplier is LCD $\div$ old bottom, so here $6\div3=2$. |
| Losing the sign in subtraction | $\frac{3}{8}-\frac{5}{8}=\frac{2}{8}$ | Add the opposite: $3+(-5)=-2$, so $-\frac{2}{8}=-\frac{1}{4}$. |
| Reducing too early | Reducing pieces before they share a unit | Re-cut first, combine, then reduce the final top and bottom. |

**When the procedure is fine but heavy.** Any common denominator gives a correct answer. A non-least one just leaves more reducing to do. The procedure never fails when bottoms are nonzero, and they always are, because division by zero is undefined and a fraction with bottom $0$ is not a number.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check  
> **Part A (unassisted).** Compute $-\frac{5}{6}+\frac{3}{8}$ and reduce fully.
>
> **Part B (transfer).** Compute $\frac{1}{6}+\frac{1}{4}$ twice: once with a common denominator of $24$, and once with the LCD. Compare the two results and explain what this shows about common denominators.

> [!check]- Answer & Why  
> **Part A.** $6=2\cdot3$ and $8=2\cdot2\cdot2$, so the LCD is $2\cdot2\cdot2\cdot3=24$. Then $-\frac{5}{6}=-\frac{20}{24}$ (multiplier $24\div6=4$) and $\frac{3}{8}=\frac{9}{24}$ (multiplier $24\div8=3$). Start at $-20$ and move $9$ to the right: $-11$. The result is $-\frac{11}{24}$. Since $11$ is prime and does not divide $24$, it is already reduced. The sign is negative because the negative amount ($20$ twenty-fourths) is larger than the positive amount ($9$).
>
> **Part B.** With $24$: $\frac{4}{24}+\frac{6}{24}=\frac{10}{24}$, and dividing top and bottom by their greatest common factor $2$ gives $\frac{5}{12}$. With the LCD $12$: $\frac{2}{12}+\frac{3}{12}=\frac{5}{12}$. The two results are identical. **Why:** any shared unit lets you count the pieces, so every common denominator is valid. The LCD is just the coarsest shared unit, so it keeps the numbers small and often leaves nothing to reduce.

---

### Retention Anchors

**Decision triggers**

- Same bottoms? Combine the tops and keep the bottom.
- Different bottoms? Find the LCD (the LCM of the bottoms), re-cut both, then combine.
- Subtracting? Add the opposite of the second top, and track the sign as movement on the number line.
- Finished? Reduce by the GCF of the final top and bottom.

**Invariants**

- The bottom names the piece size, so it is **never added**.
- Re-cutting multiplies by $1$, so the value never changes.
- The answer to $\frac{a}{b}+\frac{c}{d}$ with positive parts is to the right of both inputs, so a result smaller than either input signals an error.

**Error traps**

- $\frac{a}{b}+\frac{c}{d}=\frac{a+c}{b+d}$ is false. Half plus half gives $\frac{2}{4}$ under that rule instead of a whole.
- Multiply top and bottom by the *same* number, and use LCD $\div$ old bottom as that number.
- Keep track of signs by adding opposites.

**Next Steps**

- Practice finding LCDs quickly with prime factorizations, since step 1 drives everything else.
- The next unit, *Multiplying and Dividing Fractions*, changes the situation: you will see what happens when fractions are combined by operations other than addition and subtraction.
