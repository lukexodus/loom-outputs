## Chapter 0 Synthesis: Pretraining: Numbers and Notation

This chapter built one toolkit in layers. Signed numbers gave you **side + distance**. Operations on them came next, then the prime pieces inside whole numbers, then fractions, decimals, and percents built from those pieces. The last layer was a set of ordering rules so that everyone reads the same expression the same way. The map below shows how each layer feeds the next.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Signed numbers: side + distance from zero"]
    B["Opposite and absolute value"]
    C["Add and subtract: subtraction = add the opposite"]
    D["Multiply and divide: size from sizes, sign from flips"]
    E["Factors, primes, GCF, LCM"]
    F["Fractions as numbers: one position, reduce by common factor"]
    G["Add and subtract fractions: LCD is the LCM of the bottoms"]
    H["Multiply and divide fractions: of means multiply, flip the divisor"]
    I["Decimals, percents, proportion: changes are multipliers"]
    J["Powers, grouping, order of operations"]
    K["Next chapter: letters hold the place of numbers"]

    A -->|"gives meaning to"| B
    B -->|"opposite powers the rewrite"| C
    B -->|"absolute value measures each move"| C
    C -->|"repeated moves and flips"| D
    D -->|"fluency splits numbers into factors"| E
    E -->|"common factor lets pieces be glued"| F
    E -->|"LCM gives the common bottom"| G
    F -->|"same position, different cuts"| G
    C -->|"signs tracked as movement"| G
    F -->|"cancel only across multiplication"| H
    D -->|"sign rule carries over"| H
    G -->|"fractions with bottom 100"| I
    H -->|"successive changes multiply"| I
    I -->|"every rule needs a reading order"| J
    D -->|"products inside powers"| J
    J -->|"same rules, new symbols"| K
```

**How to read it:** follow any arrow and ask "what does this idea *force* on the next one?" For example, *opposite* is the reason subtraction can be rewritten as addition. LCM is the reason fractions can be added after re-cutting.

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Opposite** $-a$ vs **absolute value** $\lvert a \rvert$ | A: you want the mirror image across zero (side switches, distance stays) | B: you want only the distance from zero (side dropped) | Treating $-x$ as "always negative," or thinking $\lvert -5 \rvert = -5$ |
| **Order** (which is lesser) vs **size** (which is farther from zero) | A: comparing positions on the line, where farther left is lesser | B: comparing distances, using absolute values | Claiming $-8 > -3$ because $8 > 3$ |
| **Sign rule for sums** vs **sign rule for products** | A (sums): matching signs add sizes and keep the sign; different signs subtract sizes and take the sign of the larger size | B (products and quotients): same signs give positive, different signs give negative | Saying $-3 + (-4) = 7$ ("two negatives make a positive") |
| **Subtracting** $a - b$ vs **flipping the first number** | A: rewrite as $a + (-b)$, changing only the operation and the second number's sign | B: (never) change the first number's sign | Turning $5 - 8$ into $-5 + 8$ |
| **Factor** vs **multiple** | A: the number divides *into* the target exactly (6 is a factor of 18) | B: the target is the number times 1, 2, 3, … (18 is a multiple of 6) | Mixing the two directions, so the GCF comes out too big or the LCM too small |
| **GCF** vs **LCM** | A (GCF): shared primes only, each at its *fewer* count, for reducing or splitting into equal groups | B (LCM): all primes, each at its *greater* count, for common bottoms or repeating cycles that must line up | Using the product as the LCM when the numbers share primes, which overshoots |
| **Adding fractions** vs **multiplying fractions** | A: bottoms must match first, so re-cut to the LCD and combine only the tops | B: no common bottom needed, so multiply tops and multiply bottoms | Writing $\frac{a}{b}+\frac{c}{d}=\frac{a+c}{b+d}$ (half plus half would be $\frac{2}{4}$) |
| **Dividing by a fraction** vs **multiplying by it** | A: dividing, so keep the dividend and flip only the divisor | B: multiplying, so no flip | Flipping the wrong fraction, or flipping both |
| **Cancelling** vs **combining** | A: a common factor across *multiplication* may cancel | B: across addition or subtraction, nothing cancels; only the LCD and same-bottom combining work | "Cancelling" in $\frac{1}{2}+\frac{2}{3}$ |
| **Percent change** vs **percent of a base** | A: a rise or fall is a multiplier on the current amount, and a chain multiplies | B: a single percent of one fixed base can be added to other percents of the *same* base | Adding $+25\%$ and $-25\%$ to get "no change," when the factors give $\frac{15}{16}$ |
| **Scaling a ratio** vs **adding to a ratio** | A: multiply both parts by the same factor to keep the ratio | B: adding the same amount to both parts *changes* the ratio | Turning $2:3$ into $4:5$ and calling it "the same" |
| $-3^2$ vs $(-3)^2$ | A: the power attaches to the thing directly beside it, so $-3^2 = -9$ | B: parentheses finish first, so $(-3)^2 = 9$ | Dropping or adding parentheses, which flips the sign of the answer |

### Interleaved Practice Set

Do each problem in order. Before computing, **predict** the sign or rough size. Then compute, then compare.

> [!question]  
> **Problem 1.** Evaluate $-2^2 + (-3)(-4) - 5$. Predict whether the answer is positive or negative first.

> [!check]- Answer & Why  
> **Answer: $3$.**
>
> **Prediction:** the product $(-3)(-4)$ has matching signs, so it is positive and fairly big. The power term is small. The answer should be slightly positive.
>
> **Compute using the order of operations:**
>
> 1. Powers first: $-2^2$ means the power sticks to the $2$, so it is $-4$ (not $+4$).
> 2. Products next: $(-3)(-4) = 12$, since two flips give positive.
> 3. Now the line is $-4 + 12 - 5$. Rewrite the subtraction as $-4 + 12 + (-5)$.
> 4. Go left to right: $-4 + 12 = 8$, then $8 + (-5) = 3$.
>
> **Why:** the power rule, the product sign rule, and "subtraction = add the opposite" all fire in one line. The trap is reading $-2^2$ as $(-2)^2 = 4$, which would give $11 - 5 = 6$.

> [!question]  
> **Problem 2.** Compute $\frac{5}{12} - \frac{7}{18}$. Find the common bottom using prime factorizations, predict the sign of the answer, and give a fully reduced result.

> [!check]- Answer & Why  
> **Answer: $\frac{1}{36}$.**
>
> **Prediction:** $\frac{5}{12}\approx 0.417$ and $\frac{7}{18}\approx 0.389$, so the first is slightly larger. The answer is a small positive number.
>
> **Compute:**
>
> 1. Prime factorizations: $12 = 2^2\cdot 3$ and $18 = 2\cdot 3^2$.
> 2. LCD = LCM of the bottoms: each prime at its greater count gives $2^2\cdot 3^2 = 36$.
> 3. Re-cut (multiply by $1$): $\frac{5}{12}=\frac{5\cdot 3}{12\cdot 3}=\frac{15}{36}$ and $\frac{7}{18}=\frac{7\cdot 2}{18\cdot 2}=\frac{14}{36}$.
> 4. Subtract as adding the opposite of the top: $\frac{15}{36}+\frac{-14}{36}=\frac{1}{36}$.
> 5. Reduce: the GCF of $1$ and $36$ is $1$, so it is already reduced.
>
> **Why:** the LCM from the factors unit gives the LCD, and the subtraction rewrite from the signed-numbers unit does the combining. The tempting shortcut $\frac{5-7}{12-18}=\frac{1}{3}$ is wrong and also fails the sign prediction check.

> [!question]  
> **Problem 3.** A $\$800$ item rises $25\%$ in price, then the new price falls $25\%$.  
> (a) Write each change as a fraction multiplier and find the single combined multiplier.  
> (b) Find the final price. Is it back to $\$800$?

> [!check]- Answer & Why  
> **Answer: (a) $\frac{5}{4}\times\frac{3}{4}=\frac{15}{16}$. (b) $\$750$, not $\$800$.**
>
> **Compute:**
>
> 1. A $25\%$ rise has multiplier $1+\frac{25}{100}=1+\frac14=\frac{5}{4}$. A $25\%$ fall has multiplier $1-\frac14=\frac{3}{4}$.
> 2. Successive changes multiply: $\frac{5}{4}\cdot\frac{3}{4}=\frac{15}{16}$. (Tops multiply, bottoms multiply.)
> 3. Final price: $800\cdot\frac{15}{16}$. Cancel across multiplication: $800\div 16 = 50$, and $50\cdot 15 = 750$.
>
> **Why:** the fall applies to the *new, larger* price, not the original, so the two changes do not cancel. With $r=\frac14$, the factors $(1+r)(1-r)=1-r^2=1-\frac1{16}=\frac{15}{16}$, which is below $1$. The final price is $\$50$ less than the start, a drop of $\frac{1}{16}=6.25\%$.

> [!question]  
> **Problem 4.** Compute $\left(-\dfrac{3}{4}\right)\div\left(-\dfrac{9}{8}\right)$. Predict the sign and whether the result is larger or smaller (in distance from zero) than $\frac{3}{4}$. Then verify by multiplying back.

> [!check]- Answer & Why  
> **Answer: $\frac{2}{3}$.**
>
> **Prediction:** both numbers are negative, so the quotient is positive (matching signs). The divisor's distance from zero, $\frac{9}{8}$, is greater than $1$, so its reciprocal is less than $1$, and the result should be *smaller* than $\frac34$.
>
> **Compute:**
>
> 1. Keep the dividend, flip only the divisor: $-\frac{3}{4}\times\left(-\frac{8}{9}\right)$.
> 2. Cancel common factors across the multiplication: $3$ with $9$ leaves $1$ and $3$, and $8$ with $4$ leaves $2$ and $1$. The product is $\frac{1\cdot 2}{1\cdot 3}=\frac{2}{3}$.
>
> **Verify:** $\frac{2}{3}\times\left(-\frac{9}{8}\right)=-\frac{18}{24}=-\frac{3}{4}$, which is the starting number. ✓
>
> **Why:** the sign comes from the multiplication and division unit, the flip from the fraction division unit, and the cancelling from the GCF idea. As a decimal, $\frac23=0.666\ldots$ repeats, because the reduced bottom contains the prime $3$, not just $2$ and $5$.

### Novel Transfer Challenge

> [!question]  
> A reservoir's water level is tracked relative to a painted mark at $0$ cm. Negative means below the mark. At hour $0$ the level is $-6$ cm.
>
> - **Pump A** runs every $4$ hours and raises the level by $\frac{3}{2}$ cm each time.
> - **Valve B** runs every $6$ hours and lowers the level by $\frac{5}{4}$ cm each time.
> - Both first run together at hour $0$, and that start-up run is already included in the $-6$ cm reading.
>
> **(a)** After how many hours do A and B next run at the same moment?  
> **(b)** **Predict:** over that stretch, will the level end up higher or lower than $-6$? Then find the exact level at the end of it.  
> **(c)** The level's distance from the mark went from $6$ cm to a smaller number. By what percent did that distance shrink? Give the exact fraction and the decimal.  
> **(d)** If this $12$-hour pattern repeats and you only check the level at the end of each cycle, after how many hours does the level first read $0$?

> [!check]- Answer & Why  
> **Answers: (a) $12$ hours. (b) Higher; the level is $-4$ cm. (c) $\frac{1}{3}$, which is $33.\overline{3}\%$. (d) $36$ hours.**
>
> **(a)** Runs of A happen at multiples of $4$, runs of B at multiples of $6$. They coincide at the least positive common multiple, the LCM. $4=2^2$ and $6=2\cdot 3$, so the LCM is $2^2\cdot 3=12$. (The product $24$ is too big because $4$ and $6$ share the prime $2$.)
>
> **(b)** In hours $1$ to $12$, A runs at hours $4, 8, 12$, which is $3$ times. B runs at hours $6, 12$, which is $2$ times.
>
> - **Prediction:** A raises $3\cdot\frac32=\frac92=4.5$ cm in total and B lowers $2\cdot\frac54=\frac52=2.5$ cm, so the raises win and the level ends higher.
> - **Compute:** net change $=\frac{9}{2}+\left(-\frac{5}{2}\right)=\frac{4}{2}=2$ cm. New level: $-6+2=-4$ cm. Higher than $-6$ ✓, and still below the mark (still negative).
>
> **(c)** Absolute values measure distance: $\lvert -6\rvert=6$ and $\lvert -4\rvert=4$. The distance shrank by $6-4=2$ cm, which is $\frac{2}{6}=\frac13$ of the original. As a percent, $\frac13=33.\overline{3}\%$. The decimal repeats because the reduced bottom, $3$, has a prime other than $2$ or $5$.
>
> **(d)** Each full cycle adds $+2$ cm: $-6\to-4\to-2\to0$. That takes $3$ cycles, and $3\cdot 12=36$ hours.
>
> **Why this uses the whole chapter:** the level is a signed number measured against zero. LCM finds when the cycles line up. Multiplying whole numbers by fractions gives the totals, and adding the opposite handles the lowering. Absolute value gives the distance, the percent is a fraction written per hundred, and the repeating decimal comes from the prime-factor rule. Predicting the direction first caught what the arithmetic had to confirm.
