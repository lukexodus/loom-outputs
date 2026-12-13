## Chapter 2 Synthesis: Asymptotic Growth

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Doubling test: T(2n) / T(n) at large n"] -->|"constants cancel"| B["Measures shape only"]
  B --> C["Growth rate (shape f) vs constant factor (multiplier a)"]
  C --> D["Ladder: log n, n, n log n, n^2, 2^n"]
  C --> E["Different rungs: a crossover always exists"]
  C --> F["Same rung: the constant decides forever"]
  D --> G["Big-O definition: there exist c and n0 with f ≤ c·g for all n ≥ n0"]
  E --> G
  G --> H["Proof of O: fix c and n0, then show the inequality for every n ≥ n0"]
  G --> I["Disproof of O: negate the quantifiers, build one bad n ≥ n0"]
  G --> J["Omega is a floor; Theta is O and Omega with the same g"]
  K["Choose a case: best, worst, average"] -->|"gives a function"| L["T_case(n)"]
  L -->|"then bound it"| G
  J --> M["Asymptotic algebra: sum rule, product rule, log base, rewrite exponents first"]
  H --> M
  I --> M
  M --> N["Dominance proofs: induction using (1 + 1/k)^d ≤ 2"]
  N -.->|"justifies the order of"| D
```

**How to read it:** The doubling test separates *shape* from *constant*. That split creates the ladder and the crossover idea. The definition of Big-O turns "eventually dominated" into $c$ and $n_0$. Proofs, disproofs, the case-vs-direction distinction, algebra rules, and dominance proofs all reuse that same definition.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Constant factor** vs **growth rate** | You compare two algorithms on the *same* rung, where the constant decides forever. | You compare *different* rungs, where the rung wins eventually. | Believing a smaller constant is always faster. A $1000\times$ handicap on a lower rung is erased at a finite $n$. |
| **$O$** vs **$\Omega$** vs **$\Theta$** | $O$: you need an eventual ceiling. $\Omega$: you need an eventual floor. | $\Theta$: you can show both with the same $g$. | Reading $O(n^2)$ as "about $n^2$ steps". It is only a ceiling and may be very loose. |
| **Case** (best/worst) vs **bound direction** ($O$/$\Omega$) | Choosing a case gives you a *function*, such as $T_{\text{worst}}(n)$. | Choosing a symbol gives you a *direction* for bounding that function. | "$O$ is worst case, $\Omega$ is best case." Cases pick functions, and symbols pick directions. |
| **Proving** $f=O(g)$ vs **disproving** it | Prove: *display* $c$ and $n_0$, then show the inequality for all $n\ge n_0$. | Disprove: take *arbitrary* $c$ and $n_0$, then construct a bad $n\ge n_0$. | Treating one failed $c$ as a disproof, or letting $c$ or $n_0$ depend on $n$. |
| **Sum rule** vs **product rule** | A *fixed number* of added terms: keep the largest. | *Multiplied* factors: bound each, then multiply. | Summing $n$ terms as if there were a fixed number, or "cancelling" $O$ terms. |
| **$2^n$** vs **$2^{2n}$** (and other exponent expressions) | Rewrite with exponent laws *before* simplifying. | Compare only after the exponent is in a clean form. | Treating $2^{2n}$ like $2\cdot 2^n$. Actually $2^{2n}=4^n$, which is a different rung of the growth family. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: Timings, rungs, and a rival.**  
> A program takes 2 s on $n = 50{,}000$ items and 8.1 s on $n = 100{,}000$ items.  
> (a) Which rung is it on, and roughly how long should $n = 400{,}000$ take?  
> (b) A rival algorithm takes 100 s at $n = 50{,}000$ and 205 s at $n = 100{,}000$. Its constant is far larger. Treating its ratio as linear growth, roughly where does the first program stop being faster?

> [!check]- Answer & Why  
> **(a)** The ratio is $8.1/2 \approx 4.05 \approx 4$, so the program is on the **$n^2$ rung**. The constant cancels in $T(2n)/T(n)$, so the ratio reveals only the shape. From $100{,}000$ to $400{,}000$ is two doublings, so multiply by about $4^2 = 16$: $8.1 \times 4.05 \times 4.05 \approx 33$ s.  
> **(b)** The ratio is $205/100 \approx 2.05$, so the rival looks **linear** (or $n\log n$, which gives a bit over ×2). Model the first program as $2r^2$ s and the rival as $100r$ s, with $r = n/50{,}000$. They cross when $2r^2 = 100r$, so $r = 50$ and $n \approx 2.5$ million. Below that, the quadratic program wins despite its worse rung. Beyond it, the rival wins forever. The constant is a one-time gap, while the higher rung adds a repeating penalty at every doubling.

> [!question]  
> **Problem 2: A full proof pair.**  
> Show that $f(n) = 5n^2 + 3n + 7$ is $O(n^2)$ and also $\Omega(n^2)$. State your witnesses. What do you conclude?

> [!check]- Answer & Why  
> **Upper bound:** take $n \ge 1$. Then $3n \le 3n^2$ and $7 \le 7n^2$, so $f(n) \le 5n^2 + 3n^2 + 7n^2 = 15n^2$. Witnesses: $c = 15$, $n_0 = 1$. They are fixed numbers that never mention $n$. Every step *enlarges* the right side, which is what an upper bound needs.  
> **Lower bound:** for all $n \ge 1$, $f(n) \ge 5n^2$ because the dropped terms are positive. Witnesses: $c = 5$, $n_0 = 1$.  
> **Conclusion:** both bounds hold with the same $g = n^2$, so $f(n) = \Theta(n^2)$.

> [!question]  
> **Problem 3: Cases versus symbols.**  
> An algorithm has best-case time $T_{\text{best}}(n) = n$ and worst-case time $T_{\text{worst}}(n) = n^2$. Decide whether each statement is true, and for any false one give a disproof.  
> (a) $T_{\text{worst}}(n) = \Omega(n^2)$  
> (b) $T_{\text{best}}(n) = O(n^2)$  
> (c) $T_{\text{worst}}(n) = O(n)$

> [!check]- Answer & Why  
> **(a) True.** The case gives the function $n^2$, and the floor $n^2 \ge 1\cdot n^2$ holds with $c = 1$, $n_0 = 1$. A worst case is a maximum, so one bad input per size is enough to prove the floor.  
> **(b) True, but loose.** $n \le 1\cdot n^2$ for $n \ge 1$. This shows that $O$ is only a ceiling. It does not mean the best case takes about $n^2$ steps, and $T_{\text{best}}$ is not "$\Omega$-only".  
> **(c) False.** Disproof: let $c$ and $n_0$ be arbitrary. Choose $n = \max(n_0, \lfloor c \rfloor + 1)$. Then $n \ge n_0$ and $n > c$, so $n^2 > c\cdot n$. That is a bad $n \ge n_0$ for *every* $c$ and $n_0$, so no witnesses exist. Note that the chosen $n$ may depend on $c$ and $n_0$, which is allowed in a disproof. Showing that one particular $c$ fails would not be a disproof.

> [!question]  
> **Problem 4: Algebra, then a doubling check.**  
> Let $f(n) = 4n\log_2 n + 7\cdot 2^{\log_2 n} + \log_{10} n$.  
> (a) Simplify and give the tight bound.  
> (b) At $n = 2^{20}$, roughly what ratio should the doubling test show?

> [!check]- Answer & Why  
> **(a)** Rewrite the exponent *first*: $2^{\log_2 n} = n$, so the middle term is $7n$. There are a fixed number (three) of terms, so the sum rule says to keep the largest. A different log base is only a constant factor, so $\log_{10} n$ is also absorbed. The result is $f(n) = \Theta(n\log n)$. For a concrete check on the upper bound, when $n\ge 2$ we have $7n \le 7n\log_2 n$ and $\log_{10} n \le n\log_2 n$, so $f(n) \le 12\,n\log_2 n$, giving $c = 12$ and $n_0 = 2$.  
> **(b)** At $n = 2^{20}$: $f(n) \approx 2^{20}(4\cdot 20 + 7) = 87\cdot 2^{20}$, and at $2n$: $f(2n) \approx 2^{21}(4\cdot 21 + 7) = 91\cdot 2^{21}$. The ratio is $2\cdot 91/87 \approx 2.09$, which is "a bit over ×2", the signature of the $n\log n$ rung. The tiny $\log_{10} n$ term does not matter at large $n$.

### Novel Transfer Challenge

> [!question]  
> A data pipeline processes $n$ records in two sequential stages. Stage 1 costs $2000n$ operations. Stage 2 compares records and costs $n^2/100$ operations. The total is $T(n) = 2000n + n^2/100$.  
> (a) Give a tight $\Theta$ bound and justify it with witnesses.  
> (b) Find where Stage 2 starts to cost more than Stage 1.  
> (c) You measure $T(2n)/T(n)$ at $n = 1000$ and again at $n = 10^7$. Predict both ratios and explain the difference.  
> (d) A colleague says: "Stage 2's constant is tiny, so the pipeline is $O(n)$." Disprove this.

> [!check]- Answer & Why  
> **(a)** $T(n) = \Theta(n^2)$.  
> *Upper:* for $n \ge 1$, $2000n \le 2000n^2$, so $T(n) \le 2000n^2 + 0.01n^2 \le 2001\,n^2$. Witnesses: $c = 2001$, $n_0 = 1$.  
> *Lower:* $T(n) \ge n^2/100$ for all $n \ge 1$. Witnesses: $c = 1/100$, $n_0 = 1$.  
> Both bounds use the same $g = n^2$.  
> **(b)** Solve $n^2/100 > 2000n$, which gives $n > 200{,}000$. At $n = 200{,}000$ the two stages cost the same.  
> **(c)** At $n = 1000$: $T(1000) = 2{,}000{,}000 + 10{,}000 = 2{,}010{,}000$ and $T(2000) = 4{,}000{,}000 + 40{,}000 = 4{,}040{,}000$, so the ratio is about **2.01**, which looks linear. At $n = 10^7$: $T = 2\times10^{10} + 10^{12} \approx 1.02\times10^{12}$ and $T(2\cdot 10^7) \approx 4.04\times10^{12}$, so the ratio is about **3.96**, which looks quadratic. The small-$n$ reading is misleading because the lower-order term dominates there. The doubling test is trustworthy only at large $n$, where lower-order terms have faded. This is the sum rule seen in action: the largest term wins, but only eventually.  
> **(d)** Suppose $T(n) = O(n)$ with witnesses $c$ and $n_0$. Choose $n = \max(n_0, \lfloor 100c \rfloor + 1)$. Then $n \ge n_0$ and $n > 100c$, so $T(n) \ge n^2/100 > c\cdot n$. This contradicts the claimed bound for any $c$ and $n_0$, so $T(n) \ne O(n)$. The colleague confused a small constant with a lower rung. A constant is a one-time gap, but a higher rung adds a repeating penalty at every doubling.
