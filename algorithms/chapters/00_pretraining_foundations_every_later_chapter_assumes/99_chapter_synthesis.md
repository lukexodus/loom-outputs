## Chapter 0 Synthesis: Pretraining: Foundations Every Later Chapter Assumes

This chapter gave you the tools to do three jobs in every later chapter: say a claim precisely (logic, sets, sequences), turn it into a procedure (state, conditionals, loops, recursion), and measure or justify it (algebra, exponents, logs, sums, proofs, induction, probability). The sections below weave those jobs together.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  Logic["Quantifiers, negation, implication"]
  Sets["Sets, functions, sequences"]
  Code1["Code I: state, conditionals, functions"]
  Code2["Code II: loops and arrays"]
  Int["Integer tools: floor, ceiling, mod, binary"]
  AlgI["Algebra I: multi-step rewriting"]
  AlgII["Algebra II: inequalities and bounds"]
  Exp["Exponents"]
  Log["Logarithms"]
  Sum["Summation notation"]
  Geo["Geometric series and bounding sums"]
  Proof["Direct proof, counterexample, contradiction"]
  Ind["Induction: weak, strong, well-ordering"]
  Rec["Recursion and call stack"]
  Prob["Discrete probability"]
  RV["Random variables and expectation"]
  Correct["Later chapters: is the algorithm correct?"]
  Cost["Later chapters: how much does it cost?"]

  Logic -->|"negation gives the counterexample shape"| Proof
  Proof -->|"adds a base case and a step"| Ind
  Ind -->|"correctness of recursion is an induction"| Rec
  Code1 -->|"repeat state change under a condition"| Code2
  Sets -->|"sequence is a function on 0,1,2..., cut at n-1"| Code2
  Code1 -->|"functions calling themselves"| Rec
  Int -->|"n // 2 is a smaller input"| Rec
  Int -->|"repeated halving counts bits"| Log
  Exp -->|"log is the exponent, the inverse of doubling"| Log
  AlgI -->|"legal rewrites"| AlgII
  Code2 -->|"accumulator loop is a sum"| Sum
  AlgII -->|"upper-bound chains"| Geo
  Sum -->|"multiply by r and subtract"| Geo
  Log -->|"group harmonic terms by powers of two"| Geo
  Sets -->|"events are subsets of the sample space"| Prob
  Prob -->|"attach numbers to outcomes"| RV
  Sum -->|"weighted sum of values"| RV
  Proof --> Correct
  Ind --> Correct
  Rec --> Correct
  Geo --> Cost
  Log --> Cost
  Exp --> Cost
  RV --> Cost
```

Read the map in three streams:

- **Say it precisely.** Logic and sets feed proofs, and proofs feed induction and recursion.
- **Make it run.** State, conditionals, loops and integer tools build procedures. Loops lead to sums, and halving leads to logs.
- **Measure it.** Rewriting, inequalities, exponents, logs and geometric series bound the cost. Probability and expectation handle the average case.

### Side-by-Side Discrimination Table

| Pair | Reach for A when | Reach for B when | Failure mode if confused | Quick check |
| --- | --- | --- | --- | --- |
| Negating $\forall$ vs negating $\exists$ | Breaking a "for all" claim: find one failing case, so "there exists, not $P$" | Breaking a "there exists" claim: every case must fail, so "for all, not $P$" | Writing "for all, not $P$" as the negation of "for all, $P$" | Try an array where one item fails |
| Contrapositive vs converse | "If not $Q$ then not $P$": equivalent to the original | "If $Q$ then $P$": a different claim | Assuming the converse comes free | Find the single case where each one fails |
| $a_{n-1}$ vs $a_n - 1$ | Earlier term: work out the index, then look it up | Subtract 1 from the value | Reading a recurrence the wrong way | Plug in $n = 3$ and write both out |
| `<` vs `<=` in a loop test | Derive from the first and last index to visit | Never chosen by trial and error | Off-by-one, or reading `a[n]` | Check $n = 0$ and $n = 1$ |
| Floor vs ceiling | "How many full groups": $\lfloor n/d \rfloor$ | "How many boxes needed": $\lceil n/d \rceil$ | Undercounting containers by one | Does a nonzero remainder need a box? |
| Quotient vs remainder | $\lfloor n/2 \rfloor$ is $n$ with the lowest bit removed | $n \bmod 2$ is the lowest bit | Writing binary digits in the wrong order | Reverse the remainders from halving |
| $2^a \cdot 2^b$ vs $2^{a+b}$ vs $2^{ab}$ | Same base, multiply: add exponents | Power of a power: multiply exponents | Using $2^{ab}$ or $2^5$ for $2^3 + 2^2$ | Test with $a = 2, b = 3$ |
| $\log(ab)$ vs $\log(a+b)$ | Products, quotients and powers split | Sums do not split | $\log 8 \neq \log 4 + \log 4$ | Try $a = b = 4$ |
| Geometric with $r<1$ vs $r>1$ | $r<1$: first term controls, sum $< \tfrac{\text{first}}{1-r}$ | $r>1$: last term controls, sum $< \tfrac{r}{r-1}\times$ last | Using $k \cdot 2^k$ for $1 + 2 + \dots + 2^k$ | The sum is less than $2 \cdot 2^k$ |
| Geometric vs harmonic | Fixed ratio: closed form | Terms like $1/i$: group by powers of two, about $\log n$ | Thinking shrinking terms always give a bounded sum | $H_n$ keeps growing, like $\log n$ |
| Direct proof vs contradiction | Forward path exists: assume the hypothesis, unpack, conclude | Conclusion says "no" or "not", or is hard to build | Assuming the conclusion on line one | Does the impossibility come from the assumption? |
| Counterexample vs example | One witness with hypothesis true and conclusion false | Examples never prove a "for all" | Treating passing traces as proof | Does your witness satisfy the hypothesis? |
| Weak vs strong induction | Step uses only $P(k)$ | Step uses smaller cases of unpredictable size, or reaches back $j > 1$ places | Too few base cases, or assuming $P$ for all $n$ | Circle the line using the IH |
| Induction vs recursion | Proving a claim about all $n \ge n_0$ | Defining or computing something from smaller inputs | Forgetting the base case | Base case matches base case |
| Independent vs mutually exclusive | $P(A \text{ and } B) = P(A)P(B)$ | $A$ and $B$ cannot both happen | Treating exclusive events with positive probability as independent | If $A$ happens, does $B$'s chance change? |
| Linearity vs products | $E[X+Y] = E[X] + E[Y]$ always holds | $E[XY] = E[X]E[Y]$ needs more | Demanding independence for sums, or assuming it for products | Do you need independence? Only for products |

### Interleaved Practice Set

> [!question] Problem 1: Halving loop with a cost
>
> 
>
```
work = 0
n = 37
while n >= 1:
    work = work + n
    n = n // 2
```
>
> (a) Trace the values of `n` and the final value of `work`.  
> (b) How many iterations ran, and how does that compare with the binary numeral of 37?  
> (c) For a general starting $n$, use a geometric-series bound to show that `work` stays below $2n$. Check it for $n = 37$.

> [!check]- Answer & Why  
> (a) `n` takes the values 37, 18, 9, 4, 2, 1. After the last pass, $1 // 2 = 0$ and the test fails. So `work` $= 37 + 18 + 9 + 4 + 2 + 1 = 71$.
>
> (b) There are 6 iterations. The binary numeral of 37 is $100101$, which has 6 digits. Repeated halving strips one bit per pass, so the count is $\lfloor \log_2 37 \rfloor + 1 = 5 + 1 = 6$. The remainders come out lowest-first as $1,0,1,0,0,1$, and reversing them gives $100101$.
>
> (c) After $i$ halvings, $n_i = \lfloor n/2^i \rfloor \le n/2^i$. So $\text{work} \le n\left(1 + \tfrac12 + \tfrac14 + \dots\right) < n \cdot \tfrac{1}{1 - 1/2} = 2n$. The ratio is below 1, so the first term controls the sum. For $n = 37$: $71 < 74$. ✓ Each halving makes the work per pass smaller, so the total is a constant multiple of the starting size, not $n$ times the number of passes.

> [!question] Problem 2: Ascents in a shuffled array  
> An array `a` of $n$ distinct numbers is shuffled so that every ordering is equally likely. An *ascent* is an index $i$ with $1 \le i \le n-1$ and `a[i] > a[i-1]`.  
> (a) How many indices $i$ are checked, and what is the probability that a given one is an ascent?  
> (b) Find the expected number of ascents, and evaluate it for $n = 10$.  
> (c) For $n = 3$, show that "ascent at $i=1$" and "ascent at $i=2$" are not independent. Why does (b) still work?

> [!check]- Answer & Why  
> (a) The indices run from 1 to $n-1$, so there are $n - 1 + 1 - 1 = n-1$ of them (last index minus first index plus 1, with first $=1$ and last $=n-1$). For any adjacent pair of distinct numbers, each of the two orders is equally likely by symmetry, so the probability is $\tfrac12$.
>
> (b) Let $I_i$ be the indicator of an ascent at $i$. Then $E[I_i] = \tfrac12$, and the number of ascents is $\sum_{i=1}^{n-1} I_i$. By linearity, $E = \sum_{i=1}^{n-1} \tfrac12 = \tfrac{n-1}{2}$. For $n=10$ this is $4.5$, a value the count itself can never take. That is allowed, because an expectation is an average, not a possible outcome.
>
> (c) $P(\text{both}) = P(a_0 < a_1 < a_2) = \tfrac{1}{3!} = \tfrac16$, since only one of the $3! = 6$ orderings works. But $P(\text{ascent at 1}) \cdot P(\text{ascent at 2}) = \tfrac12 \cdot \tfrac12 = \tfrac14 \ne \tfrac16$, so the events are dependent. Part (b) still works because linearity of expectation of sums needs no independence.

> [!question] Problem 3: A recurrence, a closed form, and a wrong claim  
> Define $T(0) = 1$ and $T(n) = 2\,T(n-1) + 1$ for $n \ge 1$.  
> (a) Compute $T(1), T(2), T(3)$ and guess a closed form in terms of a power of 2.  
> (b) Prove your closed form by induction.  
> (c) A student claims $T(n) = 2^{n+1}$ for all $n \ge 0$. Settle it in one line.

> [!check]- Answer & Why  
> (a) $T(1) = 3$, $T(2) = 7$, $T(3) = 15$. Each is one less than a power of 2, so guess $T(n) = 2^{n+1} - 1$.
>
> (b) Claim $P(n)$: $T(n) = 2^{n+1} - 1$.
>
> - **Base case ($n=0$):** $T(0) = 1 = 2^1 - 1$. ✓ This is checked directly from the definition.
> - **Step:** Take a generic $k \ge 0$ and assume $P(k)$, so $T(k) = 2^{k+1} - 1$. Then $T(k+1) = 2T(k) + 1 = 2(2^{k+1} - 1) + 1 = 2^{k+2} - 2 + 1 = 2^{k+2} - 1$. ✓ The IH is used on the second step, and the exponent rule "exponent $+1$ means value $\times 2$" does the algebra.
>
> The rule reaches back one place, so one base case suffices. This is weak induction, and it matches the one-step recursion.
>
> (c) A counterexample settles it: at $n = 0$, $T(0) = 1 \ne 2^1 = 2$. The hypothesis ($n \ge 0$) holds and the conclusion fails. Checking a few values is how you find a closed form, not how you prove one.

> [!question] Problem 4: A claim about an array  
> Claim about the array `a = [4, 6, 7, -3]`: "For every index $i$, if `a[i] > 0` then `a[i]` is even."  
> (a) Write the negation in words, and decide whether the claim is true for this array.  
> (b) State the contrapositive and the converse of the inner implication. Which one is equivalent to the original, and which isn't?  
> (c) Write a loop that returns the first index violating the claim (or $-1$ if none), and say what it returns for an empty array.

> [!check]- Answer & Why  
> (a) The negation is: "there exists an index $i$ with `a[i] > 0` and `a[i]` odd." At $i = 2$, `a[2] = 7` is positive and odd, so the claim is false for this array. Index 3 (`-3`) is not a violation: its hypothesis `a[3] > 0` is false, so the implication is true there.
>
> (b) The contrapositive is "if `a[i]` is odd then `a[i] <= 0`." It is equivalent, because it fails in the same single case ($P$ true, $Q$ false), index 2 here. The converse is "if `a[i]` is even then `a[i] > 0`," a different claim that fails in a different case, for example at a hypothetical `a[i] = -4`. Nothing guarantees it.
>
> (c)
>
> 
>
```
i = 0
while i < n:
    if a[i] > 0 and a[i] % 2 == 1:
        return i
    i = i + 1
return -1
```
>
> The valid indices are $0, \dots, n-1$, so the test is `i < n`, not `<=`. The `i = i + 1` sits outside the `if`, so the loop advances on every pass. `return` ends the function at the first witness. For an empty array ($n = 0$) the loop body never runs and it returns $-1$. That is consistent with a "for all" over nothing being true: no case can fail.

### Novel Transfer Challenge

> [!question] The growing list  
> A list starts with capacity 1 and size 0. To add an item, if the list is full (size equals capacity), it first allocates a new block of **double** the capacity and **copies every existing item** into it, at a cost equal to the current size. Then it inserts the new item at a cost of 1. Suppose we append $n = 100$ items.
>
> (a) At which appends does a resize happen, how many resizes are there, and what is the total copying cost?  
> (b) Show for general $n$ that the total copying cost is less than $2n$, so the total cost is less than $3n$. Include a proof that $1 + 2 + 4 + \dots + 2^m = 2^{m+1} - 1$.  
> (c) A student argues: "There are about $\log_2 n$ resizes, each copying up to $n$ items, so the cost is about $n \log_2 n$." Is that wrong, or just loose?

> [!check]- Answer & Why  
> (a) Resizes happen when the list is full, which is at sizes $1, 2, 4, 8, 16, 32, 64$, that is, when appending items $2, 3, 5, 9, 17, 33, 65$. The copy costs are $1 + 2 + 4 + 8 + 16 + 32 + 64 = 127$. There are 7 resizes, which equals $\lceil \log_2 100 \rceil$, since $\log_2 100 \approx 6.64$ rounds up to 7 (a nonzero remainder still needs its own "box"). Capacity ends at 128, enough for 100 items. The total cost is $127 + 100 = 227 < 300 = 3n$. ✓
>
> (b) Let the last resize happen at size $2^m$. A resize at size $2^m$ happens only when item $2^m + 1$ is appended, so $2^m + 1 \le n$, that is, $2^m < n$. The copy costs form a geometric series with ratio $r = 2 > 1$: $1 + 2 + \dots + 2^m$.
>
> *Closed form by multiply-and-subtract.* Let $S = 1 + 2 + \dots + 2^m$, which has $m + 1$ terms. Then $2S = 2 + 4 + \dots + 2^{m+1}$. Subtracting, all middle terms cancel, leaving $2S - S = 2^{m+1} - 1$. So $S = 2^{m+1} - 1$.
>
> *Same result by induction on $m$.* Base ($m=0$): $1 = 2^1 - 1$. ✓ Step: assume $1 + \dots + 2^k = 2^{k+1} - 1$. Then $1 + \dots + 2^k + 2^{k+1} = 2^{k+1} - 1 + 2^{k+1} = 2^{k+2} - 1$. ✓ The IH is used on the first $k+1$ terms.
>
> *Bound.* Since $2^m < n$, we get $S = 2^{m+1} - 1 < 2 \cdot 2^m < 2n$. This matches "for $r > 1$, the last term controls: the sum is less than $\tfrac{r}{r-1} \times \text{last} = 2 \times \text{last}$." Adding the $n$ inserts gives a total cost below $3n$, a constant 3 per append on average. For $n = 100$: $127 < 200$. ✓
>
> (c) It is loose, not false. "Count $\times$ largest" is a valid upper bound, but it only fits terms that are nearly equal. Here the terms double, so most of them are tiny. The correct total is within a constant factor of the last term, which is less than $n$, not $n \log_2 n$. The log shows up in how *many* resizes occur, not in the total copying cost.
