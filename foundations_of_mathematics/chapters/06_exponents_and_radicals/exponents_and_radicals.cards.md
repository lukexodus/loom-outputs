---
deck: Learning::foundations_of_mathematics
tags: [weave, ch06]
status: draft
---

Q: [Ch6 Exponents & Radicals / Product law] Why does $a^m \cdot a^n = a^{m+n}$ add the exponents instead of multiplying them?
A: Multiplying joins a strip of $m$ factors of $a$ to a strip of $n$ factors, giving $m+n$ factors in total.
Extra: The exponent counts factors, and joining strips adds counts. It only works when both strips are the same base.

---

Q: [Ch6 Exponents & Radicals / Quotient law] Why does $a^m / a^n = a^{m-n}$ subtract the exponents?
A: Each of the $n$ factors in the denominator cancels with one in the numerator (each pair is $1$), leaving $m-n$ factors.
Extra: This needs $a\neq 0$, and in this unit $m>n$. The case $m=n$ is deferred to the zero-exponent unit.

---

Q: [Ch6 Exponents & Radicals / Power of a power] Why does $(a^m)^n = a^{mn}$ multiply the exponents?
A: The block of $m$ factors is copied $n$ times, so the total count is $m \cdot n$.
Extra: A repeated block is multiplication of counts, not addition.

---

Q: [Ch6 Exponents & Radicals / Product vs. power-of-power] How do $2^3\cdot 2^4$ and $(2^3)^4$ differ, and why?
A: $2^3\cdot2^4 = 2^7$ and $(2^3)^4 = 2^{12}$.
Extra: The product joins two different strips (counts add). The power copies one block four times (counts multiply).

---

Q: [Ch6 Exponents & Radicals / Power of a product] Why does $(ab)^n = a^n b^n$?
A: Writing out $n$ copies of the pair $ab$ and regrouping gives $n$ factors of $a$ and $n$ factors of $b$.
Extra: Each factor inside gets the exponent $n$. The quotient version $(a/b)^n = a^n/b^n$ also needs $b\neq0$.

---

Q: [Ch6 Exponents & Radicals / Same-base requirement] Simplify $4^2\cdot 2^3$ to a single power of $2$. What step makes the product law applicable?
A: Rewrite $4 = 2^2$ so that $(2^2)^2\cdot 2^3 = 2^4\cdot 2^3 = 2^7 = 128$.
Extra: Check by evaluating: $16\cdot 8 = 128$. The product law counts factors of one base, so mixed bases must be rewritten first.

---

Q: [Ch6 Exponents & Radicals / Boundary: sums] Why is $(a+b)^2 \neq a^2+b^2$ in general?
A: $(a+b)^2 = a^2 + 2ab + b^2$, and the two cross rectangles of area $ab$ in the area picture are the dropped terms.
Extra: Counterexample: $(1+2)^2 = 9 \neq 5$. No exponent law distributes over $+$ or $-$.

---

Q: [Ch6 Exponents & Radicals / Boundary: binding] Contrast $-3^2$ and $(-3)^2$.
A: $-3^2 = -9$ and $(-3)^2 = 9$.
Extra: An exponent binds only to its immediate base. In $-3^2$ the base is $3$, and the minus sign is applied after squaring.

---

Q: [Ch6 Exponents & Radicals / Boundary: binding] Contrast $2\cdot 3^2$ and $(2\cdot 3)^2$.
A: $2\cdot3^2 = 18$ and $(2\cdot3)^2 = 36$.
Extra: Without parentheses the exponent reaches only the $3$. With parentheses the power-of-a-product law gives $2^2\cdot3^2$.

---

Q: [Ch6 Exponents & Radicals / Method] When you are unsure whether an exponent law applies to an expression, what is the fallback check?
A: Write out the factors. If the expansion does not support the law, the law does not apply.
Extra: Every law is a count of factors of one base, so the expansion is the ground truth.

---

Q: [Ch6 Exponents & Radicals / Zero exponent] Why must $a^0 = 1$ for $a\neq0$?
A: The product law has to keep holding: $a^0\cdot a^n = a^{0+n} = a^n$, so $a^0$ must be $1$.
Extra: Equivalently, $a^m/a^m = 1$ by cancellation, and the quotient law gives $a^{m-m} = a^0$.

---

Q: [Ch6 Exponents & Radicals / Negative exponent] Why is $a^{-n} = \dfrac{1}{a^n}$?
A: The product law requires $a^n\cdot a^{-n} = a^0 = 1$, so $a^{-n}$ must be the reciprocal of $a^n$.
Extra: The law is forced by consistency, not chosen arbitrarily.

---

Q: [Ch6 Exponents & Radicals / Exponent pattern] In the sequence $2^3, 2^2, 2^1, 2^0, 2^{-1}$, what does lowering the exponent by 1 do, and where does the pattern lead?
A: Each step divides by the base once: $8,4,2,1,\tfrac12$.
Extra: Continuing the pattern past $2^0$ produces reciprocals, which matches $a^{-n} = 1/a^n$.

---

Q: [Ch6 Exponents & Radicals / Boundary: base 0] Why is $0^{-n}$ undefined, and does the same argument settle $0^0$?
A: $0^{-n} = 1/0^n$ requires dividing by zero. The step-down argument divides by the base, which fails when the base is $0$. The same argument does not settle $0^0$.
Extra: Every zero- and negative-exponent law in this chapter assumes $a\neq0$.

---

Q: [Ch6 Exponents & Radicals / Refuted: sign] What is $4^{-2}$, and what misconception does it refute?
A: $4^{-2} = \tfrac1{16}$, which is positive. It refutes "negative exponent means negative value."
Extra: A negative exponent signals a reciprocal. The sign of the value does not change.

---

Q: [Ch6 Exponents & Radicals / Contrast: reciprocal of sum] Contrast $(2+3)^{-1}$ with $2^{-1}+3^{-1}$.
A: $(2+3)^{-1} = \tfrac15$, while $2^{-1}+3^{-1} = \tfrac56$.
Extra: Reciprocals do not split over sums, for the same reason no exponent law distributes over $+$.

---

Q: [Ch6 Exponents & Radicals / Rational exponents] Why is $a^{1/n}$ an $n$th root of $a$?
A: Power of a power gives $\left(a^{1/n}\right)^n = a^{(1/n)\cdot n} = a$, so $a^{1/n}$ is a number whose $n$th power is $a$.
Extra: Taking the principal root fixes it as one specific value, and this unit uses rational exponents only with positive bases.

---

Q: [Ch6 Exponents & Radicals / Transfer: rational exponents] Evaluate $27^{-2/3}$.
A: $27^{-2/3} = \dfrac{1}{\left(\sqrt[3]{27}\right)^2} = \dfrac{1}{3^2} = \dfrac19$.
Extra: Take the root first to keep the numbers small, then apply the power and the reciprocal for the negative sign.

---

Q: [Ch6 Exponents & Radicals / Principal root] Is $\sqrt{9} = \pm 3$? Why or why not?
A: No, $\sqrt9 = 3$. The radical symbol is function-like and has one output, the nonnegative principal root.
Extra: If $\sqrt9 = \pm3$ were valid, chaining would give $3 = -3$. The $\pm$ appears when solving $x^2 = 9$, not in the symbol.

---

Q: [Ch6 Exponents & Radicals / Absolute value] Why is $\sqrt{x^2} = |x|$ rather than $x$?
A: $x^2 = |x|^2$ and the principal root is nonnegative, so the result is $|x|$.
Extra: Counterexample: $x=-5$ gives $\sqrt{25} = 5$, not $-5$.

---

Q: [Ch6 Exponents & Radicals / Boundary: real roots] Contrast $\sqrt[3]{-8}$ with $\sqrt{-4}$ in the reals.
A: $\sqrt[3]{-8} = -2$ exists, because an odd root has a single real value. $\sqrt{-4}$ has no real value, because no real number squared is negative.
Extra: Since rational exponents are used here only with positive bases, write $\sqrt[3]{-8}$ in radical form, not as $(-8)^{1/3}$.

---

Q: [Ch6 Exponents & Radicals / Rational vs. irrational] For a whole number $a$, what are the only possibilities for $\sqrt{a}$?
A: $\sqrt{a}$ is either a whole number or irrational. It is never a non-whole fraction.
Extra: Examples: $\sqrt{16}=4$ and $\sqrt2$ is irrational. This is why a radical that does not simplify away stays as a radical.

---

Q: [Ch6 Exponents & Radicals / Why radicals split] Why does $\sqrt[n]{ab} = \sqrt[n]{a}\sqrt[n]{b}$ hold, and when?
A: It is the power-of-a-product law with exponent $1/n$: $(ab)^{1/n} = a^{1/n}b^{1/n}$. It holds for nonnegative $a,b$.
Extra: The quotient version needs $b\neq0$ and also comes from the power-of-a-quotient law.

---

Q: [Ch6 Exponents & Radicals / Boundary: radicals and sums] Why can't you split $\sqrt{9+16}$ into $\sqrt9+\sqrt{16}$?
A: $\sqrt{9+16} = \sqrt{25} = 5$, but $\sqrt9+\sqrt{16} = 7$.
Extra: Splitting comes from the product and quotient laws only. Evaluate inside a sum or difference first.

---

Q: [Ch6 Exponents & Radicals / Simplifying: extraction] Simplify $\sqrt{72}$ and state which primes exit the root.
A: $72 = 2^3\cdot 3^2$. One pair of $2$s and one pair of $3$s exit, giving $\sqrt{72} = 6\sqrt2$.
Extra: The index $n$ equals the group size of equal primes needed to leave the root. Check: $6\cdot1.414\approx 8.485\approx\sqrt{72}$.

---

Q: [Ch6 Exponents & Radicals / Simplifying: index matters] Simplify $\sqrt[3]{54}$.
A: $54 = 2\cdot 3^3$, so one group of three $3$s exits, giving $3\sqrt[3]{2}$.
Extra: For a cube root, groups of three leave, not pairs.

---

Q: [Ch6 Exponents & Radicals / Error trap] Why is $\sqrt8 = 2\sqrt2$ and not $4$?
A: $8 = 2\cdot2\cdot2$. Only one pair of $2$s exits, as a single $2$, and the leftover $2$ stays inside.
Extra: $4$ fails the check, since $4^2 = 16\neq 8$. A pair exits as one factor, not as the product of its members.

---

Q: [Ch6 Exponents & Radicals / Rationalizing] Rationalize $\dfrac{6}{\sqrt3}$. Why does the method preserve the value?
A: Multiply top and bottom by $\sqrt3$ to get $\dfrac{6\sqrt3}{3} = 2\sqrt3$. The factor $\frac{\sqrt3}{\sqrt3}=1$ leaves the value unchanged.
Extra: Both numerator and denominator must be multiplied, and the result must be reduced. Check: $6/1.732\approx3.464\approx 2\sqrt3$.
