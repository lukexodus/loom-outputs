---
deck: Learning::foundations_of_mathematics
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Signed Numbers · Contrast] Why is $-8 < -3$ even though $8 > 3$?
A: $-8$ lies farther left on the number line, and order is decided by position, not by distance from zero.
Extra: When both numbers are negative, the one farther from zero is farther left, so it is the lesser one.

---

Q: [Ch00 / Opposites · Boundary] Is $-x$ always negative?
A: No. $-x$ is the opposite of $x$, so its sign depends on $x$. If $x = -5$, then $-x = 5$.
Extra: Taking the opposite switches the side and keeps the distance from zero.

---

Q: [Ch00 / Opposite vs Absolute Value · Contrast] What does $-a$ do to $a$'s side that $\lvert a \rvert$ does not?
A: $-a$ switches the side. $\lvert a \rvert$ drops the side entirely and keeps only the distance.
Extra: This is why $\lvert a \rvert$ is never negative, while $-a$ can be either sign.

---

Q: [Ch00 / Subtracting Signed Numbers · Transfer] Rewrite $-6 - (-9)$ as an addition and evaluate it.
A: $-6 + 9 = 3$.
Extra: Only the operation and the sign of the second number change. The first number is never flipped.

---

Q: [Ch00 / Adding Signed Numbers · Why] In $-11 + 4$, why does the result take the sign of $-11$?
A: $-11$ has the larger absolute value, so its move outweighs the move of $4$. The result is $-7$.
Extra: To find which number wins the sign, compare sizes (absolute values), not positions.

---

Q: [Ch00 / Sums vs Products · Contrast] Does "two negatives make a positive" apply to $-3 + (-4)$?
A: No. $-3 + (-4) = -7$. The rule holds only for multiplying and dividing.
Extra: Two leftward moves stay left, while two sign flips cancel each other.

---

Q: [Ch00 / Subtraction · Invariant] How are $a - b$ and $b - a$ always related?
A: They are opposites. For example, $2 - 7 = -5$ and $7 - 2 = 5$.
Extra: Their sum is $(a - b) + (b - a) = 0$, which is exactly what defines opposites.

---

Q: [Ch00 / Multiplying Signed Numbers · Why] Why is $(-3)(-4)$ forced to equal $+12$?
A: Splitting must keep working. $(-3)\big(4 + (-4)\big) = (-3)(0) = 0$, which equals $-12 + (-3)(-4)$, so $(-3)(-4) = 12$.
Extra: Any other value contradicts both the distributive property and the pattern table, so the sign rule is not arbitrary.

---

Q: [Ch00 / Division by Zero · Why] Why is $5 \div 0$ undefined instead of $0$?
A: The division asks for a number with $? \times 0 = 5$. Anything times $0$ is $0$, so no such number exists.
Extra: "Undefined" means there is no answer. It does not mean the answer is zero.

---

Q: [Ch00 / Zero in Division · Contrast] $0 \div 7$ vs $7 \div 0$: which is defined?
A: $0 \div 7 = 0$ is defined. $7 \div 0$ is undefined.
Extra: The check $0 \times 7 = 0$ works, but nothing satisfies $? \times 0 = 7$.

---

Q: [Ch00 / Signed Division · Why] Why does division follow the same sign rule as multiplication?
A: Division is defined by multiplication: $a \div b = q$ means $q \times b = a$.
Extra: The quotient must carry whatever sign makes the check product come out right.

---

Q: [Ch00 / Opposite of an Opposite · Link] What single fact links $7 - (-5) = 7 + 5$ to $(-1)(-5) = 5$?
A: The opposite of an opposite is the original number: $-(-5) = 5$.
Extra: Subtraction rewrites to adding the opposite, and multiplying by $-1$ takes the opposite.

---

Q: [Ch00 / Primes · Boundary] Why is $1$ not a prime?
A: A prime has exactly two different factors. $1$ has only one factor.
Extra: Excluding $1$ keeps prime factorizations unique.

---

Q: [Ch00 / Prime Test · Application] To test whether $91$ is prime, which primes must you try, and what is the result?
A: Try $2, 3, 5, 7$, stopping once $p^2 > 91$. Since $91 = 7 \times 13$, it is not prime.
Extra: Any factor above $\sqrt{n}$ pairs with a factor below it, so checking past that point finds nothing new.

---

Q: [Ch00 / Unique Factorization · Why] Why can a factor tree for $60$ start with any split, such as $6 \times 10$ or $4 \times 15$?
A: Unique factorization guarantees that every tree ends in the same primes: $2^2 \cdot 3 \cdot 5$.
Extra: Only the order of the primes can differ.

---

Q: [Ch00 / GCF vs LCM · Contrast] For $12 = 2^2 \cdot 3$ and $18 = 2 \cdot 3^2$, how do the GCF and LCM choose prime counts?
A: The GCF uses shared primes at the fewer count: $2 \cdot 3 = 6$. The LCM uses all primes at the greater count: $2^2 \cdot 3^2 = 36$.
Extra: GCF $\le$ the smaller number, and LCM $\ge$ the larger number.

---

Q: [Ch00 / LCM · Why] Why is $\text{LCM}(12, 18)$ smaller than $12 \times 18$?
A: The shared primes ($2 \cdot 3$) are counted twice in the product but only once in the LCM.
Extra: GCF $\times$ LCM $=$ product, so the LCM is $216 \div 6 = 36$.

---

Q: [Ch00 / LCM · Boundary] When does "just multiply the two numbers" give the LCM?
A: Only when the numbers share no primes, meaning GCF $= 1$. For example, $\text{LCM}(8, 15) = 120$.
Extra: With no overlap, the product counts no prime twice.

---

Q: [Ch00 / GCF & LCM · Boundary] $6$ divides $18$. What are their GCF and LCM?
A: GCF $= 6$ and LCM $= 18$.
Extra: When one number divides the other, both bounds are hit exactly: the GCF is the smaller number and the LCM is the larger.

---

Q: [Ch00 / Fraction Size · Contrast] Which is larger, $\tfrac{1}{5}$ or $\tfrac{1}{8}$, and why?
A: $\tfrac{1}{5}$ is larger, because cutting a whole into more pieces makes each piece smaller.
Extra: With the same positive top, a bigger bottom gives a smaller fraction.

---

Q: [Ch00 / Equivalent Fractions · Why] Why does $\tfrac{3}{4} = \tfrac{6}{8}$?
A: Cutting every quarter in two doubles both the piece count and the pieces per whole, so the position stays the same.
Extra: It is the same as multiplying by $\tfrac{2}{2} = 1$.

---

Q: [Ch00 / Reducing · Error Trap] Can you cancel the 3s in $\tfrac{13}{32}$ to get $\tfrac{1}{2}$?
A: No. $\tfrac{13}{32} \approx 0.41$, which is not $0.5$. Shared digits are not shared factors.
Extra: You can only remove a common factor of the whole top and the whole bottom, and $13$ and $32$ share none.

---

Q: [Ch00 / Ordering Negative Fractions · Boundary] Given $\tfrac{2}{5} < \tfrac{3}{5}$, how do $-\tfrac{2}{5}$ and $-\tfrac{3}{5}$ compare?
A: $-\tfrac{2}{5} > -\tfrac{3}{5}$.
Extra: Taking opposites mirrors the numbers across zero, which reverses their order.

---

Q: [Ch00 / Adding Fractions · Error Trap] Why is $\tfrac{1}{2} + \tfrac{1}{2}$ not $\tfrac{2}{4}$?
A: The bottom names the piece size, so it is never added. The correct sum is $\tfrac{2}{2} = 1$.
Extra: A sum of positive numbers that is smaller than one of its inputs signals an error.

---

Q: [Ch00 / Adding Fractions · Transfer] Compute $\tfrac{5}{6} + \tfrac{3}{8}$.
A: The LCD is $24$, so $\tfrac{20}{24} + \tfrac{9}{24} = \tfrac{29}{24}$.
Extra: LCD $= \text{LCM}(6, 8)$. Scale each fraction by LCD $\div$ its old bottom.

---

Q: [Ch00 / Multiplying Fractions · Why] Why is the bottom of $\tfrac{2}{3} \cdot \tfrac{4}{5}$ equal to $15$?
A: Cutting thirds into fifths makes $3 \times 5 = 15$ equal pieces per whole.
Extra: The tops multiply because the kept block is $2 \times 4$ of those pieces.

---

Q: [Ch00 / Dividing Fractions · Transfer] Evaluate $\tfrac{3}{4} \div \tfrac{3}{8}$ and verify the result.
A: $\tfrac{3}{4} \times \tfrac{8}{3} = 2$. Check: $2 \times \tfrac{3}{8} = \tfrac{3}{4}$.
Extra: Flip only the divisor, and verify by multiplying the answer back by the divisor.

---

Q: [Ch00 / Size of Result · Contrast] For a positive number, does multiplying by $\tfrac{1}{3}$ make it grow or shrink? What about dividing by $\tfrac{1}{3}$?
A: Multiplying by $\tfrac{1}{3}$ shrinks it. Dividing by $\tfrac{1}{3}$ grows it, since that is the same as $\times 3$.
Extra: For division, compare the reciprocal of the divisor to $1$.

---

Q: [Ch00 / Cancelling · Boundary] Can anything cancel in $\tfrac{1}{2} + \tfrac{2}{3}$?
A: No. Cancelling between a top and a bottom is valid only across multiplication.
Extra: In a sum, each fraction is a separate term, so a factor in one cannot cancel with the other.

---

Q: [Ch00 / Percent Change · Why] A price rises $20\%$ and then falls $20\%$. What is the net effect?
A: A $4\%$ drop overall, because $1.2 \times 0.8 = 0.96$.
Extra: $(1 + r)(1 - r) = 1 - r^2 < 1$, so equal percent changes in opposite directions never cancel.

---

Q: [Ch00 / Undoing a Percent · Transfer] After a $25\%$ increase, a price is $\$150$. What was the original price?
A: $150 \div 1.25 = \$120$.
Extra: Undo a change by multiplying by the reciprocal of its factor. Taking $25\%$ off gives $\$112.50$, which is wrong.

---

Q: [Ch00 / Ratios · Boundary] Does adding $2$ to both parts of $2:3$ keep the ratio the same?
A: No. $4:5$ is a different ratio. Only scaling both parts by the same factor keeps it, as in $2:3 = 4:6$.
Extra: A ratio compares by multiplication, so adding the same amount to both parts distorts it.

---

Q: [Ch00 / Terminating Decimals · Why] Why does $\tfrac{7}{40}$ terminate as a decimal while $\tfrac{7}{12}$ repeats?
A: $40 = 2^3 \cdot 5$ has only the primes $2$ and $5$. $12$ has a factor of $3$.
Extra: Decimal places are powers of $10 = 2 \cdot 5$, so they can only absorb the primes $2$ and $5$.

---

Q: [Ch00 / Comparing Decimals · Error Trap] Which is larger, $0.7$ or $0.65$?
A: $0.7$, because padding gives $0.70$, and $70 > 65$ hundredths.
Extra: Pad both to the same last place, then compare the counts of equal-size units.

---

Q: [Ch00 / Powers · Contrast] What is $-3^2$, and what is $(-3)^2$?
A: $-3^2 = -9$ and $(-3)^2 = 9$.
Extra: An exponent attaches only to what is directly beside it. In $-3^2$, that is just the $3$.

---

Q: [Ch00 / Order of Operations · Error Trap] Evaluate $12 \div 3 \times 2$.
A: $8$.
Extra: $\times$ and $\div$ are on the same level, so you go left to right. Doing "multiplication first" wrongly gives $2$.

---

Q: [Ch00 / Fraction Bar · Transfer] If $\dfrac{8+4}{2+4}$ is typed as `8+4/2+4`, what changes?
A: The intended value is $\tfrac{12}{6} = 2$, but the typed line gives $8 + 2 + 4 = 14$.
Extra: A fraction bar groups its top and its bottom, so a one-line version needs parentheses around each.
