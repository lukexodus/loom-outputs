## Chapter 3 Synthesis: Correctness of Iterative Algorithms

This chapter builds one pipeline for justifying a loop. State the contract, derive an invariant from the postcondition, check three obligations for partial correctness, then add a variant for termination. Testing can only refute that argument, never replace it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  SPEC["Contract: precondition + postcondition"]
  TEST["Testing: finitely many inputs"]
  REF["Can refute: one failing valid input disproves"]
  POST["Postcondition: replace the constant with the loop variable"]
  INV["Loop invariant: true at every loop test"]
  OBL["Three obligations: initialization, maintenance, exit"]
  STRONG["Maintenance stuck: add the missing fact"]
  PART["Partial correctness: if it halts, the result is right"]
  TERM["Termination: halts on every valid input"]
  VAR["Variant: nonnegative integer, strictly decreasing"]
  WO["Well-ordering: no infinite descent"]
  HALT["Guard must eventually fail"]
  TOTAL["Total correctness"]
  BS["Binary search: boundary invariant + shrinking region"]
  LOG["At most floor of log2 n, plus 1 iterations"]

  SPEC --> PART
  SPEC --> TERM
  TEST --> REF
  REF -.->|"cannot certify"| PART
  SPEC --> POST
  POST --> INV
  INV --> OBL
  OBL --> PART
  OBL -->|"maintenance fails"| STRONG
  STRONG --> INV
  TERM --> VAR
  VAR --> WO
  WO --> HALT
  HALT --> TOTAL
  PART --> TOTAL
  INV --> BS
  VAR --> BS
  BS --> LOG
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode if confused |
| --- | --- | --- | --- |
| **Partial correctness** vs **termination** | You are proving "if it stops, the answer is right" (invariant). | You are proving "it does stop" (variant). | Proving only one and claiming total correctness. A loop that never halts is partially correct for every contract. |
| **Testing** vs **proof** | You are hunting for a counterexample, since one valid failing input refutes the claim. | You need to certify all valid inputs (invariant + variant). | Treating "many tests passed" as certification. The tests may share a hidden assumption. |
| **Postcondition** vs **invariant** | You are stating what must be true once, at exit. | You need a fact true at every loop test, starting before the first iteration. | Using the postcondition as the invariant. It usually fails initialization. |
| **Invariant** vs **variant** | You need what stays true (data facts relating the processed part to the rest). | You need what changes (a nonnegative integer that strictly shrinks). | An invariant about only the counter, or a "variant" that is not strictly decreasing on some path. |
| **Precondition** vs **postcondition** | You are asking what the caller must supply. | You are asking what the code promises back. | Blaming the code for an input outside the precondition, or assuming a promise the contract never made. |
| **Guard `i < n`** vs **guard `v != 0`** | The exit gives an inequality, so the invariant must also bound the counter (`i <= n`) to reach `i = n`. | The exit gives an exact value, but steps can jump over it. The variant must stay at or above 0 on every path. | Exit proves only `i >= n`. Or `v` goes negative while `v != 0` is still true, and the loop never stops. |
| **Weak invariant** vs **strengthened invariant** | Initialization and maintenance hold and the exit step still gives the postcondition. | Maintenance gets stuck, or exit does not imply the postcondition. Add the fact the failure revealed. | A weak invariant that the buggy code also satisfies, so it certifies nothing. |

Which obligation broke?

| Symptom | Broken piece |
| --- | --- |
| Invariant is false before the first test | Initialization (often a wrong starting counter, or the postcondition used as the invariant) |
| True at a test, false at the next, on one branch only | Maintenance (an `if` branch was not checked) |
| Invariant holds throughout but exit does not give the answer | Exit (the invariant is too weak, or the counter's bounds are missing) |
| Invariant holds throughout but the loop runs forever | Termination (some path does not decrease the variant) |

### Interleaved Practice Set

> [!question] Problem 1: The perfect test suite  
> A student writes this code with precondition $n \ge 0$ (integer) and postcondition "returns 0":
>
> 
>
```python
def count_down(n):
    while n != 0:
        n = n - 2
    return n
```
>
> They test $n = 0, 2, 4, 6, 100$. Every test returns 0, so they say it is correct.  
> (a) Find a valid input that refutes this. (b) Which kind of correctness does the code have, and why? (c) Name two repairs and what each costs.

> [!check]- Answer & Why  
> **(a)** $n = 3$. The values are $3, 1, -1, -3, \dots$ and never equal 0, so the loop never halts. Every test was even, which is a shared hidden assumption.
>
> **(b)** It is partially correct. If the loop exits, the guard `n != 0` is false, so $n = 0$ and the return value is right. It is not totally correct, because termination fails for odd $n$. The candidate variant $v = n$ goes negative while the guard is still true, which breaks the "nonnegative while the guard is true" rule. The equality guard lets the step jump over 0.
>
> **(c)** Either tighten the precondition to even $n$. Then $n$ stays a nonnegative even integer, drops by 2 each time, and lands exactly on 0. The cost is that the caller takes on more duty. Or change the guard to `n > 0`. Then $v = n$ works, but the exit gives only $n \le 0$, so the postcondition must weaken (the result may be $-1$). The cost is a weaker promise.

> [!question] Problem 2: Derive, then check everything  
> Precondition: `A` has $n \ge 0$ elements. Postcondition: the return value is the number of positions $j$ in $0..n-1$ with $A[j] = x$.
>
> 
>
```python
c = 0
i = 0
while i < n:
    if A[i] == x:
        c += 1
    i += 1
return c
```
>
> (a) Derive the invariant from the postcondition. (b) Check initialization, maintenance (both branches), and exit. (c) Give a variant and say what the pair proves.

> [!check]- Answer & Why  
> **(a)** Replace the "everything" constant $n$ with the loop variable $i$: *$0 \le i \le n$, and $c$ equals the number of $j$ in $0..i-1$ with $A[j] = x$.* It mentions the data, not just the counter, and it includes both bounds of $i$.
>
> **(b)** *Initialization:* $i = 0$ and $c = 0$, and an empty prefix has zero matches. *Maintenance:* the guard is true, so $i < n$ and $i + 1 \le n$. If $A[i] = x$, then $c$ grows by 1 and the prefix gains exactly one match. If $A[i] \ne x$, then $c$ is unchanged and the prefix gains no match. Both branches preserve the invariant. *Exit:* the guard is false, so $i \ge n$. Together with $i \le n$ this gives $i = n$, so $c$ counts matches in $A[0..n-1]$, which is the postcondition. The upper bound on $i$ is what turns an inequality into an equality here.
>
> **(c)** $v = n - i$. While the guard is true it is a positive integer, and `i += 1` sits outside the `if`, so every path decreases it by exactly 1. Invariant (partial correctness) plus variant (termination) gives total correctness.

> [!question] Problem 3: The binary search that "mostly works"  
> A lower-bound search on a sorted array `a` of length $n$ uses the convention that the unknown region is $[lo, hi)$:
>
> 
>
```python
lo, hi = 0, n
while lo < hi:
    mid = (lo + hi) // 2
    if a[mid] < x:
        lo = mid        # bug?
    else:
        hi = mid
return lo
```
>
> The invariant is: everything in `a[0..lo-1]` is $< x$, and everything in `a[hi..n-1]` is $\ge x$. (a) Does maintenance hold on both branches? (b) What is the variant, and which branch breaks it? (c) Give a concrete failing input and the fix. (d) Which kind of correctness does this code have?

> [!check]- Answer & Why  
> **(a)** Yes. In the first branch, `a[mid] < x` and sortedness give `a[0..mid] < x`, which is more than the invariant needs for `lo = mid`. In the second branch, `a[mid] >= x` and sortedness give `a[mid..n-1] >= x`, so `hi = mid` is safe.
>
> **(b)** The variant is the region size $hi - lo$. The `else` branch is fine because $mid < hi$ whenever $lo < hi$, so $hi$ strictly drops. The `lo = mid` branch breaks the variant: when $hi = lo + 1$, we get $mid = lo$, so `lo = mid` changes nothing and the size does not shrink.
>
> **(c)** `a = [1, 3]`, $x = 3$. First $mid = 1$ and `a[1] < 3` is false, so $hi = 1$. Then $lo = 0$, $hi = 1$, $mid = 0$, and `a[0] < 3` is true, so $lo$ stays 0 forever. The fix is `lo = mid + 1`, which still satisfies the invariant and makes the region strictly smaller.
>
> **(d)** It is partially correct (the invariant holds and the exit gives the right boundary) but not totally correct. Every branch must decrease the variant, and one non-decreasing path is enough to break termination.

> [!question] Problem 4: A weak invariant that the bug also satisfies  
> Precondition: $n \ge 1$. Postcondition: the return value is an element of `A[0..n-1]` that is at least every element of it. Someone writes:
>
> 
>
```python
m = A[0]
i = 1
while i < n:
    m = A[i]            # no comparison
    i += 1
return m
```
>
> Their tests use only ascending arrays and all pass. They propose the invariant "$m$ is an element of `A[0..i-1]`." (a) Why do the tests pass? (b) Does the proposed invariant hold for this code? What does that say about it? (c) What fact must be added, and on which input does the buggy code violate the strengthened invariant?

> [!check]- Answer & Why  
> **(a)** In an ascending array the last element is the maximum, and this code returns the last element. The tests share a hidden assumption (sortedness), so passing proves nothing about other inputs.
>
> **(b)** Yes, it holds. It is true initially ($m = A[0]$, $i = 1$) and maintained (`m = A[i]` puts $m$ in the prefix `A[0..i]`). But at exit it gives only "$m$ is an element," not "$m$ is the largest." The buggy code satisfies it, so it is too weak. A correct invariant must be one the bug cannot satisfy.
>
> **(c)** Add "$m \ge$ every element of `A[0..i-1]`." On `A = [5, 2]`, at $i = 1$ we have $m = 5$, then `m = A[1] = 2` makes $m < 5$, so maintenance fails. The correct code, `if A[i] > m: m = A[i]`, passes on both branches. The invariant method exposes the bug that the tests missed.

### Novel Transfer Challenge

> [!question] Euclid's algorithm, unseen  
> Precondition: integers $a_0, b_0 \ge 0$, not both 0. Postcondition: return $\gcd(a_0, b_0)$.
>
> 
>
```python
a, b = a0, b0
while b != 0:
    a, b = b, a % b
return a
```
>
> You may use two facts: for $b > 0$, $\gcd(a, b) = \gcd(b,\ a \bmod b)$; and for $a > 0$, $\gcd(a, 0) = a$. Also, for $b > 0$, $0 \le a \bmod b < b$.  
> (a) Derive an invariant. Which part of the postcondition do you generalize? (b) Verify initialization, maintenance, and exit. (c) Give a variant. This loop has an equality guard `b != 0`, so explain why it does not suffer the overshoot problem from Problem 1. (d) State what is proved, and why testing a few hundred pairs would not have proved it.

> [!check]- Answer & Why  
> **(a)** The postcondition mentions the fixed inputs $a_0, b_0$. Generalize by letting the current pair stand in for the answer: *$a, b \ge 0$, $a$ and $b$ not both 0, and $\gcd(a, b) = \gcd(a_0, b_0)$.* The invariant relates the changing data to the original input, and the non-negativity is included because the variant will need it.
>
> **(b)** *Initialization:* $(a, b) = (a_0, b_0)$, so the gcd equality is trivial and the precondition gives the rest. *Maintenance:* the guard is true, so $b > 0$. The new pair is $(b,\ a \bmod b)$. Both entries are $\ge 0$ and the new first entry $b$ is positive, so they are not both 0. By the first fact, $\gcd(b, a \bmod b) = \gcd(a, b) = \gcd(a_0, b_0)$. *Exit:* the guard is false, so $b = 0$ and $a > 0$ (not both 0). Then the second fact gives $\gcd(a_0, b_0) = \gcd(a, 0) = a$, which is the returned value.
>
> **(c)** The variant is $v = b$. While the guard is true, $b > 0$ is a nonnegative integer. The new $b$ is $a \bmod b$, which is in $[0, b-1]$, so $v$ strictly decreases. Unlike `n = n - 2`, the step can never jump below 0, because a remainder is always at least 0 and strictly less than the divisor. So the equality guard is safe here. Well-ordering then says $b$ cannot descend forever, so it must reach 0.
>
> **(d)** The invariant gives partial correctness and the variant gives termination, so the algorithm is totally correct for every input meeting the precondition. A few hundred test pairs cover finitely many of infinitely many inputs. They could refute the claim but could not certify it, whereas the proof covers all valid inputs at once.
