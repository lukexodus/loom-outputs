---
deck: Learning::algorithms
tags: [weave, ch02]
status: draft
---

Q: [Asymptotic Growth / Doubling test] For $T(n)=a\,f(n)$, why can $T(2n)/T(n)$ reveal the shape of $f$ without knowing $a$?
A: $a$ appears in both numerator and denominator, so it cancels, leaving $f(2n)/f(n)$.
Extra: The test therefore says nothing about which of two same-shaped programs has the smaller constant.

---

Q: [Asymptotic Growth / Doubling test] A program takes 3.0 s at $n=10^5$ and 12.1 s at $n=2\cdot10^5$. Which growth rate on the ladder do these timings suggest?
A: Quadratic, since the ratio is about 4.
Extra: Timings are evidence about the measured range, not a proof of an asymptotic bound.

---

Q: [Asymptotic Growth / Logarithmic growth] If $T(n)=a\log_2 n$, how does $T$ change when $n$ doubles?
A: It increases by the constant $a$.
Extra: $\log_2(2n)=\log_2 n+1$, so the ratio $T(2n)/T(n)$ tends to 1.

---

Q: [Asymptotic Growth / Exponential growth] If $T(n)=2^n$, how is $T(2n)$ related to $T(n)$?
A: $T(2n)=T(n)^2$.
Extra: With $T(n)=a\,2^n$ this becomes $T(2n)=T(n)^2/a$; the ratio still grows with $n$.

---

Q: [Asymptotic Growth / Small-input trap] For $T(n)=n^2+1000n$, why does doubling from $n=10$ make the program look linear?
A: The $1000n$ term still dominates at that size, so the ratio is only about 2.
Extra: The ratio approaches 4 only once $n$ is large compared with 1000.

---

Q: [Asymptotic Growth / Constants vs growth rate] Program A takes $1000n$ steps and program B takes $n^2$. Which takes fewer steps at $n=100$, and does that last?
A: B does at $n=100$, but A wins for every $n>1000$.
Extra: A constant is a fixed handicap, while the higher growth rate pays a further penalty at every doubling.

---

Q: [Asymptotic Growth / Same rung] Programs take $2n\log_2 n$ and $50n\log_2 n$ steps. Why does increasing $n$ never let the second catch up?
A: Their ratio is always 25 for $n>1$, because the growth factors cancel.
Extra: A crossover from growth rate needs different rungs.

---

Q: [Asymptotic Growth / Big-O quantifiers] In a proof that $f=O(g)$, why may $c$ not depend on $n$?
A: One fixed $c$ must work for every $n\ge n_0$; it is chosen before $n$.
Extra: If $c$ could be $n$, the false claim $n^2=O(n)$ would pass.

---

Q: [Asymptotic Growth / Big-O disproof] To disprove $f=O(g)$, who chooses $c$, $n_0$ and $n$?
A: $c$ and $n_0$ are arbitrary (not yours to choose); you then construct an $n\ge n_0$ with $f(n)>c\,g(n)$.
Extra: Your $n$ may depend on both $c$ and $n_0$.

---

Q: [Asymptotic Growth / Big-O witnesses] Give witnesses $c$ and $n_0$ showing $3n^2+5n+7=O(n^2)$ by raising every term to $n^2$.
A: $c=15$, $n_0=1$.
Extra: For $n\ge1$, $5n\le5n^2$ and $7\le7n^2$; other witness pairs also work.

---

Q: [Asymptotic Growth / Big-O disproof] Given arbitrary $c>0$ and $n_0$, what $n$ can you choose to show $n^2$ is not $O(n)$?
A: $n=\max(n_0,\lfloor c\rfloor+1)$.
Extra: This gives both $n\ge n_0$ and $n>c$, hence $n^2>cn$.

---

Q: [Asymptotic Growth / Failed witness] For $5n=O(n)$, the choice $c=2$ fails. Why is this not a disproof?
A: The claim only needs some $c$ to work, and $c=5$ does.
Extra: A disproof must defeat every possible pair $c,n_0$.

---

Q: [Asymptotic Growth / Meaning of "="] Both $n=O(n^2)$ and $n^2=O(n^2)$ are true. Why does it not follow that $n=n^2$?
A: Here "=" means membership in the set $O(n^2)$, not equality.
Extra: Read $f=O(g)$ as $f\in O(g)$.

---

Q: [Asymptotic Growth / Inequality chains] While proving $n^2+n=O(n^2)$, why is the step $n^2+n\le n^2$ invalid for $n\ge1$?
A: It discards a positive term, making the right side smaller than the left.
Extra: An upper-bound step may replace $n$ by $n^2$, giving $n^2+n\le 2n^2$.

---

Q: [Asymptotic Growth / O vs Θ] Why is $3n=O(n^2)$ true but $3n=\Theta(n^2)$ false?
A: $n^2$ is a valid ceiling for $3n$ but not a floor.
Extra: $\Theta$ requires both $O$ and $\Omega$ with the same $g$; $O$ alone may be very loose.

---

Q: [Asymptotic Growth / Cases vs bounds] Is "the worst-case running time is $\Omega(n^2)$" a meaningful statement?
A: Yes. "Worst case" selects the function, and $\Omega$ gives a floor on that function.
Extra: $O$ does not mean worst case, and $\Omega$ does not mean best case.

---

Q: [Asymptotic Growth / Worst-case floor] To prove a worst-case time is $\Omega(g)$, how many bad inputs are needed at each large size $n$?
A: One input of size $n$ costing at least $c\,g(n)$.
Extra: The worst case is a maximum, so it is at least the cost of any single input.

---

Q: [Asymptotic Growth / Worst-case ceiling] Why can testing one slow input not prove that a worst-case time is $O(g)$?
A: The ceiling must hold for every input of each large size.
Extra: Another input of the same size could cost more.

---

Q: [Asymptotic Growth / Omega with subtraction] Show a floor for $n^2/2-3n$: with $c=1/4$, what threshold $n_0$ works?
A: $n_0=12$.
Extra: Spend $n^2/4$ of the leading term to cover $3n$, which needs $n\ge12$.

---

Q: [Asymptotic Growth / Lower-bounding a sum] How can you show $\sum_{i=1}^{n} i=\Omega(n^2)$ using only the larger terms?
A: Keep the terms with $i\ge n/2$: there are at least $n/2$ of them, each at least $n/2$, so the sum is at least $n^2/4$.
Extra: Dropping non-negative terms is safe for a lower bound.

---

Q: [Asymptotic Growth / Sum rule] Why does $f+g=\Theta(\max(f,g))$ for non-negative $f$ and $g$?
A: Because $\max(f,g)\le f+g\le 2\max(f,g)$.
Extra: The same idea works for any fixed number of terms.

---

Q: [Asymptotic Growth / Growing number of terms] Why does "keep the largest term" not give $\sum_{i=1}^{n} i=O(n)$?
A: The number of terms grows with $n$; $n$ terms of at most $n$ give $O(n^2)$.
Extra: The sum rule covers a fixed number of terms.

---

Q: [Asymptotic Growth / Combining thresholds] One bound holds for $n\ge n_1$ and another for $n\ge n_2$. From which point can you use both?
A: From $n\ge\max(n_1,n_2)$.
Extra: The smaller threshold guarantees only one of the two bounds.

---

Q: [Asymptotic Growth / Log base] Why can the base be ignored in $\Theta(\log n)$ but not in $2^{\log_b n}$?
A: Changing base multiplies a log by a constant, but inside an exponent that constant changes the power of $n$.
Extra: $2^{\log_2 n}=n$, whereas $2^{\log_4 n}=\sqrt n$.

---

Q: [Asymptotic Growth / Exponents] Why is $2^{n+1}=O(2^n)$ but $2^{2n}$ is not?
A: $2^{n+1}$ is $2\cdot2^n$, while $2^{2n}$ is $2^n\cdot2^n$.
Extra: The first extra factor is constant; the second grows without bound.

---

Q: [Asymptotic Growth / Dividing bounds] Both $f=n^2$ and $g=n$ are $O(n^2)$. What does this show about "cancelling" the bounds to get $f/g=O(1)$?
A: It is invalid, since $f/g=n$ is not $O(1)$.
Extra: An upper bound on the denominator gives no upper bound on a quotient.

---

Q: [Asymptotic Growth / Dominance induction] In proving $n^2\le 2^n$ by induction, why is $(1+1/k)^2\le2$ the useful inequality?
A: Going from $k$ to $k+1$ multiplies $n^2$ by $(1+1/k)^2$ and $2^n$ by 2, so the inequality is preserved.
Extra: The ratio condition holds for $k\ge3$, but the induction starts at $n=4$ because $3^2>2^3$.

---

Q: [Asymptotic Growth / Checking values] The inequality $n^2\le2^n$ holds at $n=1$ and $n=2$. Why does that not prove it for all $n\ge1$?
A: Finitely many checks say nothing about untested values; it fails at $n=3$.
Extra: A proof needs an argument covering every $n\ge n_0$, here with $n_0=4$.
