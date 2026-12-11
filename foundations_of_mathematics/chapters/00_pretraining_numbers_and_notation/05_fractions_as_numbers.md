## Fractions as Numbers

### Advance Organizer

You can already place whole numbers and their opposites on the number line. Fractions fill in points **between** them.

This unit answers two questions you will meet constantly in algebra and calculus:

1. Which of two fractions is larger?
2. When may you cross something out, and why is that allowed?

Two refreshers:

- **Signed division (ch00.it03):** when you divide two nonzero numbers, matching signs give a positive result and different signs give a negative result.
- **Factors (ch00.it04):** a factor of a whole number divides it exactly, and the greatest common factor (GCF) of two numbers is the largest factor they share.

In this unit, the top and bottom of a fraction are whole numbers or their opposites, and the bottom is never $0$.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. Which is larger, $\frac{3}{7}$ or $\frac{3}{5}$?
> 2. Does $\frac{2+3}{2}$ equal $3$, by crossing out the $2$s?

> [!check]- Answer & Why
>
> 1. $\frac{3}{5}$ is larger. Both take 3 pieces, but cutting a whole into 5 pieces makes **bigger** pieces than cutting it into 7.
> 2. No. The top is the number $5$, so the fraction is $\frac{5}{2}$: five halves. Three wholes would need six halves.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a ribbon

Take a ribbon 1 metre long. Cut it into $4$ **equal** pieces. Each piece is "one fourth" of a metre, written $\frac{1}{4}$. Lay $3$ of those pieces end to end and you have $\frac{3}{4}$ of a metre.

- The **denominator** (bottom number) says how many equal pieces make one whole. It sets the **size** of a piece.
- The **numerator** (top number) says how many of those pieces you have. It is the **count**.

Now cut every fourth in half. The whole holds $8$ pieces, and your length holds $6$ of them. You have changed the cuts, not the length.

#### Representational: the number line

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" width="100%" role="img">  
<title>Three fourths and six eighths are the same point (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="60" y1="70" x2="540" y2="70" />  
<line x1="60" y1="165" x2="540" y2="165" />  
<path d="M60 62v16M180 62v16M300 62v16M420 62v16M540 62v16" />  
<path d="M60 157v16M120 157v16M180 157v16M240 157v16M300 157v16M360 157v16M420 157v16M480 157v16M540 157v16" />  
</g>  
<g stroke="`#d9730d`" fill="none">  
<path d="M60 70H420M60 165H420" stroke-width="6" />  
<path d="M420 70V165" stroke-width="2" stroke-dasharray="6 5" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="300" y="22">Same point, finer cuts (svg_diagram)</text>  
<text x="60" y="50">0</text><text x="180" y="50">1/4</text><text x="300" y="50">2/4</text><text x="420" y="50">3/4</text><text x="540" y="50">1</text>  
<text x="60" y="195">0</text><text x="120" y="195">1/8</text><text x="180" y="195">2/8</text><text x="240" y="195">3/8</text><text x="300" y="195">4/8</text><text x="360" y="195">5/8</text><text x="420" y="195">6/8</text><text x="480" y="195">7/8</text><text x="540" y="195">1</text>  
</g>  
</svg>

A fraction is **one number**, with one position on the line. $\frac{3}{4}$ and $\frac{6}{8}$ are two names for that position. Fractions with the same value are called **equivalent**.

#### Abstract: the rules that never change

**Rule 1: a fraction counts equal pieces.**

$$
\frac{\text{top}}{\text{bottom}} = \text{top copies of } \frac{1}{\text{bottom}}
$$

**Rule 2: cutting every piece the same way keeps the value.**

$$
\frac{\text{top} \times \text{cut}}{\text{bottom} \times \text{cut}} = \frac{\text{top}}{\text{bottom}} \qquad \text{cut} \neq 0
$$

This is called **multiplying by 1**. In the ribbon example, the cut was $2$:

$$
\frac{3}{4}\times\frac{2}{2}=\frac{6}{8}
$$

Here $\frac{2}{2}$ means two copies of $\frac{1}{2}$, which is exactly $1$. Multiplying by $1$ changes no number. Read "$\times\frac{2}{2}$" as "multiply the top by 2 and the bottom by 2". The cutting picture is what justifies this move.

---

### First-Principles Mechanism & Misconceptions

#### Why reducing works

**Reducing** is cutting run backwards: you glue small pieces into bigger ones. To glue in groups of $6$, **both** counts must split into complete groups of $6$:

- the pieces you have, and
- the pieces in the whole.

So the number you remove must be a **factor of the entire top and the entire bottom**. A fraction is **fully reduced** when top and bottom share no factor bigger than $1$.

```mermaid
flowchart TD
    A["Find the single number on top and on bottom"] --> B["Write each as a product of factors"]
    B --> C{"Do both share a factor bigger than 1?"}
    C -->|Yes| D["Match them: factor over same factor equals 1"]
    D --> E["Remove that 1. The value is unchanged"]
    E --> C
    C -->|No| F["Fully reduced"]
```

#### Worked Example 1: reduce 12/18

| Step | Work | Why it is allowed |
| --- | --- | --- |
| 1 | $12 = 2\times2\times3$ and $18 = 2\times3\times3$ | Prime factorization shows every factor. |
| 2 | GCF $= 2\times3 = 6$ | These primes appear in both. |
| 3 | $\frac{12}{18}=\frac{2\times6}{3\times6}$ | $6$ is a factor of the whole top and whole bottom. |
| 4 | $=\frac{2}{3}\times\frac{6}{6}$ | This is Rule 2 with a cut of $6$. |
| 5 | $=\frac{2}{3}\times 1=\frac{2}{3}$ | Six sixths make $1$. |

Using the GCF finishes in one pass. Removing $2$ and then $3$ gives the same result.

#### Faded Example 1

> [!question] Fill the gaps: reduce 30/42
>
> - $30 = 2\times3\times5$ and $42 = 2\times3\times7$
> - GCF $=$ ___
> - $\frac{30}{42}=\frac{5\times \_\_}{7\times \_\_}$
> - Result: ___, because ___

> [!check]- Answer & Why  
> GCF $=2\times3=6$. Then $\frac{30}{42}=\frac{5\times6}{7\times6}=\frac{5}{7}$, because $\frac{6}{6}=1$. Since $5$ and $7$ share no factor bigger than $1$, the fraction is fully reduced.

#### Where signs and zero fit

**A fraction is also a division result.** Four copies of $\frac{3}{4}$ make $12$ fourths, which is $3$ wholes. So $\frac{3}{4}$ is the number that, taken $4$ times, gives $3$. That is what $3 \div 4$ means.

The signed division rules therefore apply:

$$
\frac{-3}{4}=\frac{3}{-4}=-\frac{3}{4}
$$

All three name the opposite of $\frac{3}{4}$, the same distance to the **left** of $0$. Also, $\frac{-3}{-4}=\frac{3}{4}$.

**Boundaries:**

- $\frac{0}{5}=0$, since you have zero pieces.
- $\frac{5}{5}=1$, since you have every piece of one whole.
- $\frac{5}{4}$ is more than $1$: five pieces, where four make a whole.
- $\frac{5}{0}$ is undefined. No number taken $0$ times gives $5$.

#### Misconception 1: "A bigger bottom means a bigger fraction"

> [!question] Predict  
> A friend says $\frac{1}{10}$ is larger than $\frac{1}{3}$ because $10$ is larger than $3$. What happens to each piece as you cut a ribbon into more pieces?

> [!check]- Answer & Why  
> **Refute:** each piece gets shorter, so $\frac{1}{10}<\frac{1}{3}$.
>
> **Repair:** the bottom controls piece **size**, in the opposite direction. The top controls **count**. For positive fractions, judge both together.

#### Comparing positive fractions

| What you notice | Reasoning | Example |
| --- | --- | --- |
| Same bottom | Same size pieces, so more pieces wins. | $\frac{5}{9}>\frac{4}{9}$ |
| Same top | Same count, so bigger pieces (smaller bottom) win. | $\frac{3}{5}>\frac{3}{7}$ |
| More pieces **and** bigger pieces | Both features favour one side. | $\frac{5}{8}>\frac{4}{9}$ |
| Each is one piece short of $1$ | The smaller missing piece wins. | $\frac{7}{8}>\frac{5}{6}$ |
| One is under half, one over | Halfway separates them. | $\frac{5}{9}>\frac{3}{7}$ |

These five checks do not settle every pair. They do train you to reason about size before calculating.

#### Worked Example 2: compare 3/7 and 5/9

1. **Notice:** the tops differ and the bottoms differ, so test each against one half.
2. **Test $\frac{3}{7}$:** two copies give $\frac{6}{7}$, which is short of $\frac{7}{7}=1$. So $\frac{3}{7}$ is under half.
3. **Test $\frac{5}{9}$:** two copies give $\frac{10}{9}$, which is past $\frac{9}{9}=1$. So $\frac{5}{9}$ is over half.
4. **Conclude:** $\frac{3}{7}<\frac{5}{9}$.

#### Faded Example 2

> [!question] Fill the gaps: compare 9/10 and 11/12
>
> - $\frac{9}{10}$ is short of $1$ by ___
> - $\frac{11}{12}$ is short of $1$ by ___
> - The smaller gap is ___, so the larger fraction is ___

> [!check]- Answer & Why  
> The gaps are $\frac{1}{10}$ and $\frac{1}{12}$. Twelfths are smaller pieces, so $\frac{1}{12}$ is the smaller gap. Therefore $\frac{11}{12}>\frac{9}{10}$, because it stops closer to $1$.

#### Misconception 2: "Matching digits can be crossed out"

> [!question] Predict  
> Crossing out the $2$s in $\frac{4+2}{2}$ seems to leave $4$. What is the actual value?

> [!check]- Answer & Why  
> **Refute:** the top is $6$, and $\frac{6}{2}=3$, not $4$.
>
> **Repair:** find the whole top first, then factor it: $\frac{6}{2}=\frac{3\times2}{1\times2}=\frac{3}{1}=3$. The $2$ you remove must be a factor of **all** of $6$. The $2$ that was added is only a portion of the top.
>
> The same test handles the entry question: $\frac{2+3}{2}=\frac{5}{2}$, and $2$ is not a factor of $5$, so nothing can be removed.

---

### Contrasting Cases

| Case | Move | Verdict | Reason |
| --- | --- | --- | --- |
| $\frac{15}{20}$ | $\frac{3\times5}{4\times5}=\frac{3}{4}$ | Valid | Removes $\frac{5}{5}=1$. |
| $\frac{-14}{21}$ | $\frac{-2\times7}{3\times7}=\frac{-2}{3}$ | Valid | Removes $\frac{7}{7}=1$ and the sign stays. |
| $\frac{7\times4}{7\times9}$ | $\frac{4}{9}$ | Valid | $7$ is a factor of both. |
| $\frac{7+4}{7+9}$ | crossing out the $7$s to get $\frac{4}{9}$ | **Invalid** | The value is $\frac{11}{16}$. |

You can check the last row without any new method. $\frac{11}{16}$ is over half, since two copies give $\frac{22}{16}$. $\frac{4}{9}$ is under half, since two copies give $\frac{8}{9}$. They cannot be equal.

**The key contrast:** multiplying top and bottom by the same nonzero number keeps the value. **Adding** the same number to both usually changes it. For example, adding $1$ to the top and bottom of $\frac{1}{2}$ gives $\frac{2}{3}$, which is over half.

---

### Exit Check (Unassisted Production)

Answer from memory, and say **why** at each step.

> [!question] 1. Mechanism recall  
> Explain why $\frac{18}{24}$ and $\frac{3}{4}$ are the same number. Use pieces, then name the factor equal to $1$.

> [!check]- Answer & Why  
> Start with $24$ equal pieces in a whole, of which you have $18$. Glue them in groups of $6$. The whole now has $4$ pieces and you have $3$. The length never changed.
>
> In symbols, $\frac{18}{24}=\frac{3}{4}\times\frac{6}{6}=\frac{3}{4}$. The factor equal to $1$ is $\frac{6}{6}$.

> [!question] 2. Discrimination  
> Which claims are correct?
>
> - A: $\frac{5\times3}{5\times8}=\frac{3}{8}$
> - B: $\frac{5+3}{5+8}=\frac{3}{8}$
> - C: $\frac{6+9}{12}=\frac{5}{4}$

> [!check]- Answer & Why  
> **A is correct:** $5$ is a factor of the whole top and bottom.
>
> **B is wrong:** the value is $\frac{8}{13}$, which is over half, while $\frac{3}{8}$ is under half.
>
> **C is correct:** the top is $15$, and $\frac{15}{12}=\frac{5\times3}{4\times3}=\frac{5}{4}$. Addition on top does not forbid reducing. You just have to find the whole top before looking for factors.

> [!question] 3. Size judgment  
> Pick the larger in each pair: $\frac{7}{13}$ or $\frac{4}{9}$, and $\frac{8}{9}$ or $\frac{11}{12}$.

> [!check]- Answer & Why  
> $\frac{7}{13}$ is larger: $14$ thirteenths pass $1$, so it is over half, while $8$ ninths fall short, so $\frac{4}{9}$ is under half.
>
> $\frac{11}{12}$ is larger: its gap to $1$ is $\frac{1}{12}$, which is smaller than the gap $\frac{1}{9}$.

> [!question] 4. Novel transfer  
> Download A has finished $45$ of $60$ equal chunks. Download B has finished $28$ of $36$ equal chunks. Which is further along?

> [!check]- Answer & Why  
> Reduce first: $\frac{45}{60}=\frac{3}{4}$ (remove $\frac{15}{15}$) and $\frac{28}{36}=\frac{7}{9}$ (remove $\frac{4}{4}$).
>
> The gaps to $1$ are $\frac{1}{4}$ and $\frac{2}{9}$. Rewrite $\frac{1}{4}=\frac{2}{8}$. Now the tops match, and ninths are smaller than eighths, so $\frac{2}{9}<\frac{2}{8}$.
>
> **B is further along**, because less of it remains.

> [!question] 5. Spiral link  
> Use prime factorization to reduce $\frac{-84}{126}$ in one step. Is the result greater or less than $-\frac{3}{4}$?

> [!check]- Answer & Why  
> $84=2\times2\times3\times7$ and $126=2\times3\times3\times7$, so the GCF is $2\times3\times7=42$. Then $\frac{-84}{126}=\frac{-2\times42}{3\times42}=-\frac{2}{3}$.
>
> Compare the positive versions first: $\frac{3}{4}$ is $\frac{1}{4}$ short of $1$ and $\frac{2}{3}$ is $\frac{1}{3}$ short, so $\frac{3}{4}>\frac{2}{3}$. Taking opposites mirrors them across $0$, which reverses the order. So $-\frac{2}{3}>-\frac{3}{4}$, since it sits further right.

---

### Retention Anchors

**Primitives**

- Bottom: how many equal pieces make a whole (piece size).
- Top: how many pieces you have (count).
- A fraction is one number with one position on the line.
- A nonzero number over itself equals $1$.

**Causal edges**

- More cuts → smaller pieces.
- Cut every piece the same way → both counts multiply → same position.
- Factor shared by the whole top and whole bottom → pieces can be glued → reduce.
- Opposites → order on the number line reverses.

**Refuted**

- "A bigger bottom means a bigger fraction." With the same positive top, it means a smaller one.
- "Matching digits cancel." Only a common **factor** of the whole top and whole bottom can be removed.
