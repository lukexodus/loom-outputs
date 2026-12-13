## Correctness of recursive algorithms by induction

### Advance Organizer

**Where we are.** This is the first unit of Chapter 4. Earlier chapters used induction to prove claims about numbers and loop invariants to prove claims about loops. Here the same tool is applied to a function that calls itself.

**What you already have.**

- *Induction* proves a claim for every size by checking a starting case and then showing that earlier cases force later ones.
- *Recursion* defines something by a base case plus a rule that uses a smaller input. A *call stack* holds the calls that are waiting for answers.
- *Specifications and testing* say a function is correct when it meets its contract: if the input meets the *precondition* (what must hold on entry), the output meets the *postcondition* (what must hold on exit). Tests can expose bugs but cannot prove there are none.

**The problem this unit solves.** A recursive function can make thousands of nested calls. We cannot trace them all, and tests only sample some inputs. We need a way to prove, in a few lines, that *every* input gets a correct answer. The proof will turn out to have the same shape as the function itself.

**Three ideas to learn:**

1. A recursive function is built from **base cases** plus a **reduction** of the input to a smaller instance (an *instance* is one concrete input).
2. Its correctness is proved by **strong induction on input size**.
3. Each recursive call carries an **obligation**: it must receive a *valid* instance (one meeting the precondition) that is *smaller* than the current one.

---

> [!question] Entry Prediction  
> Here is a recursive function for powers, where $\lfloor\cdot\rfloor$ is the floor (round down):
>
> 
>
```
Power(x, n):            // precondition: n is an integer, n >= 0
    if n == 0: return 1
    h = Power(x, floor(n/2))
    if n is even: return h * h
    else:         return h * h * x
```
>
> A colleague says: "I can't believe it works for every $n$. I'd have to trace the calls for $n = 1, 2, 3, \dots$ forever." **Predict:** how many *kinds* of facts do you actually need to establish to be sure it returns $x^n$ for every $n \ge 0$? Name them before opening the answer.
>
> > [!check]- Answer & Why  
> > Three kinds of facts are enough, and none requires tracing deep recursions.
> >
> > 1. **The base case is right:** $n = 0$ returns $1 = x^0$.
> > 2. **The recursive call is legitimate:** for every $n \ge 1$, $\lfloor n/2 \rfloor$ is a valid input (an integer $\ge 0$) and is smaller than $n$.
> > 3. **The finishing step is right, if the call is right:** *assuming* `Power(x, floor(n/2))` returns $x^{\lfloor n/2\rfloor}$, the even and odd branches produce $x^n$.
> >
> > This works because each fact is checked at one level only. The "assuming" in fact 3 is justified by the same argument applied to the smaller input, and sizes cannot shrink forever, so the chain ends at the base case. That is induction.

---

### Concrete-to-Abstract Model

**Concrete: one trace.** Take `Power(2, 5)`, where the answer should be $2^5 = 32$.

```mermaid
flowchart TD
    A["Power(2,5)  size n=5<br/>h = 4, odd: 4*4*2 = 32"] -->|"asks for floor(5/2)=2"| B["Power(2,2)  size n=2<br/>h = 2, even: 2*2 = 4"]
    B -->|"asks for floor(2/2)=1"| C["Power(2,1)  size n=1<br/>h = 1, odd: 1*1*2 = 2"]
    C -->|"asks for floor(1/2)=0"| D["Power(2,0)  size n=0<br/>BASE CASE returns 1"]
```

Read the diagram from the bottom up. The base case returns 1, which is right. Then $h=1$ gives $2 = 2^1$, which is right *because* the call below it was right. Then $h=2$ gives $4 = 2^2$, and $h=4$ gives $32 = 2^5$. Every step up the chain rests on the step below, and the bottom rests on nothing.

**Representational: what each arrow demands.** Each downward arrow in the diagram is a call. Each call must satisfy two conditions:

| Obligation | In the trace | Why it matters |
| --- | --- | --- |
| **Valid** | $2, 1, 0$ are all integers $\ge 0$ | The precondition holds, so the contract promises a correct answer |
| **Smaller** | $5 > 2 > 1 > 0$ | The chain of calls cannot go on forever, and the claim for the smaller input is available as a hypothesis |

If either condition fails, the proof has a hole. A call with an invalid input comes with no promise at all. A call that is not smaller either never reaches the base case or leans on the very claim being proved.

**Abstract: the template.** Define the **size** of an instance as the number that shrinks (here $n$). Then:

1. **State $P(n)$:** "for every valid instance of size $n$, the function's output meets the postcondition."
2. **Base case(s):** prove $P$ directly for each size that does not make a recursive call.
3. **Inductive step (strong):** take any size $n$ above the base cases. Assume $P(m)$ for **every** valid size $m < n$. Then show three things:
   - (a) every recursive call receives a **valid** instance,
   - (b) its size $m$ is **strictly smaller** than $n$, so the hypothesis covers it,
   - (c) given the calls' outputs are correct, the code that follows the calls produces a correct output for size $n$.
4. **Conclude:** $P(n)$ holds for all $n$.

We use *strong* induction because a call may land on any smaller size, not just $n-1$. In the trace, size 5 jumped to size 2. The hypothesis must therefore cover all sizes below $n$.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: recursive maximum

**Specification.** `RecMax(A, n)` takes an array `A` and an integer $n$ with $1 \le n \le$ length of `A`. It must return the largest value among `A[0], …, A[n-1]`. The size is $n$, the number of elements being examined.

```
RecMax(A, n):
    if n == 1: return A[0]
    m = RecMax(A, n - 1)
    if A[n-1] > m: return A[n-1]
    else:          return m
```

**Step 1: State $P(n)$.** For every array `A` with at least $n$ elements, `RecMax(A, n)` returns the largest of `A[0..n-1]`.

*Why first:* without an exact statement, "the hypothesis" has no content and the induction cannot be written.

**Step 2: Base case $n=1$.** The only element examined is `A[0]`, and the code returns it. The largest of a one-element list is that element, so $P(1)$ holds.

*Why:* the precondition forces $n \ge 1$, so $n=1$ is the smallest valid size, and the code makes no recursive call here.

**Step 3: Inductive step.** Let $n \ge 2$ and assume $P(m)$ for every valid $m<n$. The code makes one call, `RecMax(A, n-1)`.

- **(a) Valid.** Since $n \ge 2$, we get $n-1 \ge 1$. Also $n-1 \le n \le$ length of `A`. The precondition holds.
- **(b) Smaller.** $n-1 < n$. So the hypothesis applies with $m = n-1$: `m` is the largest of `A[0..n-2]`.
- **(c) Finishing step.** The largest of `A[0..n-1]` is either the new element `A[n-1]` or the largest of the others, whichever is bigger. The code compares `A[n-1]` with `m` and returns the bigger one. That is exactly the required answer.

So $P(n)$ holds. By induction, $P(n)$ holds for all $n\ge1$. $\blacksquare$

**Notice:** the proof never opened up the call `RecMax(A, n-1)` to look at its internals. It used only what $P(n-1)$ *promises*.

#### Faded Example: repeated squaring

Prove `Power` from the entry prediction correct. Let $P(n)$: "for every number $x$, `Power(x, n)` returns $x^n$." The first two steps are done for you.

**Base case $n=0$.** The code returns $1$, and $x^0 = 1$. ✔

**Inductive step.** Let $n \ge 1$ and assume $P(m)$ for every integer $0 \le m < n$. The call is `Power(x, floor(n/2))`.

**(a) Valid and (b) smaller.** Write $m = \lfloor n/2 \rfloor$. Then $m$ is an integer, and $m \ge 0$ because $n \ge 1$. Also $m \le n/2 < n$ because $n \ge 1$. So the hypothesis applies and $h = x^{m}$.

> [!question] Faded step (c)  
> Finish the proof. Handle the even case $n = 2k$ and the odd case $n = 2k+1$, and say what $m$ equals in each.
>
> > [!check]- Answer & Why
> >
> > - **Even, $n=2k$:** $m = \lfloor 2k/2 \rfloor = k$, so $h = x^k$. The code returns $h\cdot h = x^k \cdot x^k = x^{2k} = x^n$. ✔ (Exponent law: multiplying powers of the same base adds exponents.)
> > - **Odd, $n=2k+1$:** $m = \lfloor (2k+1)/2 \rfloor = k$, because $(2k+1)/2 = k + \tfrac12$ rounds down to $k$. So $h = x^k$. The code returns $h\cdot h\cdot x = x^{2k}\cdot x = x^{2k+1} = x^n$. ✔
> >
> > In both cases the output is $x^n$, so $P(n)$ holds and the induction is complete.
> >
> > *Why strong induction:* $m = k$ is about $n/2$, not $n-1$. A weak hypothesis ("$P(n-1)$ holds") would say nothing about $P(k)$. The hypothesis "$P(m)$ for all $m<n$" covers it.

#### Misconception Repair

**Misconception 1: "To trust a recursive function, I must trace the whole recursion."**  
Tracing is a way to *see* the induction, not part of the proof. Look at the `RecMax` proof. It checked one level (the code, the call's input, and the follow-up comparison) and used $P(n-1)$ as given. That is sound because $P(n-1)$ is proved by the same argument one level down, and so on, until sizes reach the base case. Trust comes from three small checks, not from simulating thousands of calls.

**Misconception 2: "I may assume the claim for size $n$ itself."**  
Assuming $P(n)$ to prove $P(n)$ is circular. Consider a broken variant that uses $\lceil n/2 \rceil$ instead of $\lfloor n/2 \rfloor$:

```
BadPower(x, n):
    if n == 0: return 1
    h = BadPower(x, ceil(n/2))     // for n = 1 this asks for ceil(1/2) = 1
    ...
```

For $n=1$, the call asks for `BadPower(x, 1)`, the same instance, which waits on itself forever. Failing obligation (b) is therefore not a technicality: the "proof" would assume exactly what it is trying to show, and the program really never finishes.

**Misconception 3 (a close cousin): "Smaller is enough."**  
Suppose `RecMax` had the base case $n=1$ but called `RecMax(A, n-2)`. For $n=2$ this calls `RecMax(A, 0)`, which violates the precondition $n\ge1$. The size is smaller, but obligation (a) fails, and the contract promises nothing for that call.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words, explain why the inductive step is allowed to *assume* the function works on smaller inputs without that being circular. Which two properties of each recursive call make the assumption legitimate, and what role does the base case play?
>
> > [!check]- Answer & Why  
> > The assumption is not made about the call being proved. It is made about *different, smaller* instances, and those are proved by the same argument at their own sizes.
> >
> > - **Valid input** means the call falls inside the contract, so the hypothesis $P(m)$ actually applies to it.
> > - **Strictly smaller size** means the chain of dependencies ($n$ relies on $m<n$, which relies on something smaller still) strictly descends. Whole numbers cannot descend forever (well-ordering), so every chain ends.
> > - **The base case** is where the chain ends. It is proved directly, with no assumption.
> >
> > Remove any one of these and the argument breaks: invalid input gives no promise, non-decreasing size gives circularity, and no base case leaves the chain with no end.

> [!question] Novel application  
> Consider this function for the number of binary digits of a positive integer (for example 5 is `101`, which has 3 digits):
>
> 
>
```
Bits(n):                // precondition: n is an integer, n >= 1
    if n == 1: return 1
    return 1 + Bits(floor(n/2))
```
>
> Prove it correct. Hint: dropping the last binary digit of $n$ gives the binary representation of $\lfloor n/2 \rfloor$.
>
> > [!check]- Answer & Why  
> > **$P(n)$:** `Bits(n)` returns the number of binary digits of $n$, for every integer $n \ge 1$.
> >
> > **Base case $n=1$:** the binary form is `1`, which has 1 digit, and the code returns 1. ✔
> >
> > **Inductive step:** let $n \ge 2$ and assume $P(m)$ for all integers $1 \le m < n$.
> >
> > - **(a) Valid:** $n \ge 2$ gives $\lfloor n/2 \rfloor \ge 1$, an integer. ✔
> > - **(b) Smaller:** $\lfloor n/2 \rfloor \le n/2 < n$. ✔ So `Bits(floor(n/2))` equals the number of binary digits of $\lfloor n/2 \rfloor$.
> > - **(c) Finishing step:** the binary form of $n$ is the binary form of $\lfloor n/2 \rfloor$ with one extra digit on the end. So $n$ has one more digit than $\lfloor n/2 \rfloor$, and the code returns exactly $1 + {}$(that count). ✔
> >
> > Hence $P(n)$ holds for all $n\ge1$. *Why the base case is $n=1$ and not $0$:* the precondition excludes $0$, and for $n \ge 2$ the call never reaches $0$ because $\lfloor n/2 \rfloor \ge 1$. This repeated halving is why the result equals $\lfloor \log_2 n\rfloor + 1$, the halving count you already know.

---

### Retention Anchors

**Core primitives**

- **Base case:** a size handled directly, with no recursive call.
- **Reduction:** the rule that turns an instance into one or more smaller instances.
- **$P(n)$:** the exact claim "for every valid instance of size $n$, the output meets the postcondition."
- **Valid and smaller:** the two obligations every recursive call must meet.

**Causal edges**

- Valid input → the contract applies → the hypothesis can be used on that call.
- Strictly smaller size → well-ordering ends every chain of calls → no circularity, and the base case is eventually reached.
- Correct answer from the call + correct finishing code → correct answer for size $n$.
- The jump may be larger than 1 (for example $n \to \lfloor n/2 \rfloor$) → we need the hypothesis for **all** sizes below $n$, so we use strong induction.

**Boundary conditions**

- Assuming $P(n)$ for the same $n$ is circular (for example `ceil(n/2)` at $n=1$).
- Smaller does not mean valid: `n-2` can leave the precondition.
- Every size that makes no recursive call needs its own base case, so check that the base cases cover every way a chain can end.
- The proof never traces the whole call tree. It checks one level and trusts the hypothesis for the rest.

**Looking ahead.** The next unit, ch04.it02, starts from recursive code like this and asks how to write down the amount of work it does.
