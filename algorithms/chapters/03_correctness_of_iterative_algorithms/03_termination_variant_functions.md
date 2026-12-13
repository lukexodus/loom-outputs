## Termination: variant functions

### Advance Organizer

**Where you are.** In the last unit you learned the loop invariant: a statement that is true before every iteration test. Initialization and maintenance work like induction on the number of iterations, and invariant plus exit condition gives the postcondition. That earns you **partial correctness**: *if* the loop ever stops, the answer is right.

**The gap.** An invariant says nothing about whether the loop stops. A loop that never ends satisfies "if it stops, the answer is right" vacuously. A correctness proof needs a second half, called **termination**: the loop does stop, on every input that meets the precondition.

**The tool.** You will build it from induction and well-ordering (from ch00.it13): positive integers cannot descend forever. This unit introduces three ideas:

1. A **variant**: a nonnegative integer that strictly decreases on every iteration.
2. **Well-ordering** as the reason a variant forces termination.
3. **Recognizing loops with no valid variant.**

> [!question] Entry Prediction  
> Consider these two loops, both started with an integer $n \ge 1$.
>
> 
>
```
A:  while n != 1:          B:  while n != 1:
        n = n - 1                  if n is even: n = n / 2
                                   else:         n = 3*n + 1
```
>
> In loop A, $n$ changes on every iteration. In loop B, $n$ also changes on every iteration. Does "it keeps changing" tell you that both loops stop? Commit to an answer, and say what evidence you would need.
>
> > [!check]- Answer & Why  
> > **No.** Changing is not enough. Loop A stops for every $n \ge 1$ because $n$ drops by exactly 1 each time, so it must land on 1. Loop B (the Collatz process) changes $n$ each time, but $n$ sometimes goes *up* ($3n+1$), so the changes do not march toward the exit condition. As far as anyone knows, no proof exists that B stops for every starting $n$. [Unverified: it has been checked by computer for very large starting values, but that is testing, and testing cannot prove the absence of a bug.] To *prove* a loop stops you need a measure that provably decreases and cannot decrease forever. That measure is the variant.

### Concrete-to-Abstract Model

#### Step 1: A grounded case

Picture a countdown: you hold a stack of 5 cards and remove one per iteration until the stack is empty.

| Iteration test | Cards left |
| --- | --- |
| 1st test | 5 |
| 2nd test | 4 |
| 3rd test | 3 |
| 4th test | 2 |
| 5th test | 1 |
| 6th test | 0, so the loop exits |

The count of cards left is a whole number that is never negative, and it shrinks by at least 1 each iteration. Since whole numbers $\ge 0$ cannot shrink forever, the loop must stop within 5 iterations. Notice what you did not need: you never had to know *what the cards were*. Only the count mattered.

#### Step 2: The structure

```mermaid
flowchart LR
    A["Iteration test<br/>v = 5"] --> B["Body runs<br/>v becomes smaller"]
    B --> C["Iteration test<br/>v = 4"]
    C --> D["..."]
    D --> E["Iteration test<br/>v = 0"]
    E --> F["Guard false:<br/>loop exits"]
    G["Rule 1: v is an integer, v >= 0 while guard is true"] -.-> A
    H["Rule 2: v strictly decreases each iteration"] -.-> B
```

The two rules in the diagram are exactly the two obligations in the definition below.

#### Step 3: The abstract definition

Let a loop have guard $G$ (the condition tested before each iteration). A **variant** (also called a **variant function** or **termination measure**) is an expression $v$ over the loop's variables such that:

1. **Nonnegative integer while running:** whenever the guard $G$ is true at an iteration test, $v$ is an integer with $v \ge 0$.
2. **Strict decrease:** each execution of the body makes $v$ smaller. Writing $v_k$ for the value of $v$ at the $k$-th iteration test, $v_{k+1} < v_k$ (and since both are integers, $v_{k+1} \le v_k - 1$).

**Why this forces termination (well-ordering).** Suppose the loop ran forever. Then $v_0 > v_1 > v_2 > \cdots$ would be an infinite strictly decreasing sequence of integers, all $\ge 0$. But the set $\{v_0, v_1, v_2, \dots\}$ is a nonempty set of nonnegative integers, so by well-ordering it has a smallest element $v_m$. Then $v_{m+1} < v_m$ contradicts $v_m$ being smallest. So the loop cannot run forever. This is a proof by contradiction that leans on well-ordering, exactly the tools from ch00.it13.

A quick sanity bound also follows: $v_k \le v_0 - k$, and $v_k \ge 0$, so the loop runs at most $v_0$ more iterations. [Inference: this bound only counts iterations; it is a ceiling on iterations, not a proof of cost.]

**Where the guard comes in.** Rule 1 only has to hold *while the guard is true*. When the guard turns false the loop exits, so what $v$ does afterward does not matter. This matters in practice: usually the guard itself is what keeps $v \ge 0$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a counting-down loop

```
i = n                  # precondition: n is an integer, n >= 0
while i > 0:
    i = i - 2
```

Does it stop? Let us try the obvious candidate and see whether the checks pass.

**Candidate variant:** $v = i$.

- **Check rule 1 (nonnegative integer while guard is true).** The guard is $i > 0$, so whenever the body is about to run, $i \ge 1$, which is $\ge 0$. Also $i$ is an integer because it starts as an integer $n$ and only has 2 subtracted. Rule 1 holds.
- **Check rule 2 (strict decrease).** The body sets $i$ to $i - 2$, so $v_{k+1} = v_k - 2 < v_k$. Rule 2 holds.
- **Conclude.** By the well-ordering argument above, the loop terminates. It runs at most $\lceil n/2 \rceil$ iterations (from $v_k = n - 2k$, the guard fails once $n - 2k \le 0$).

*Why each step is there:* rule 1 is what stops the sequence from sliding down through negative numbers forever; rule 2 is what makes it actually move. Dropping either one breaks the proof, and the next two examples show how.

#### Faded example: a search loop

```
lo = 0
hi = len(A)            # precondition: A is an array
while lo < hi:
    mid = (lo + hi) // 2
    if A[mid] < x:  lo = mid + 1
    else:           hi = mid
```

You will prove termination with the variant $v = hi - lo$. The first rule is done for you; you finish the second.

- **Rule 1 (done).** The guard is $lo < hi$, so while the body runs, $hi - lo \ge 1 \ge 0$. Both are integers, so $v$ is an integer.
- **Rule 2 (your turn).** Show $v$ strictly decreases in both branches. Hint: first show $lo \le mid < hi$, using $mid = \lfloor (lo+hi)/2 \rfloor$ and $lo < hi$.

> [!question] Faded Step  
> Prove that $hi - lo$ strictly decreases in each branch. Use $lo \le mid < hi$ and write the new value of $v$ explicitly in each branch.
>
> > [!check]- Answer & Why  
> > **Bounds on mid.** Since $lo < hi$, we have $lo + hi \ge 2lo + 1$, so $(lo+hi)/2 \ge lo + \tfrac12$, and the floor of a number that is at least $lo + \tfrac12$ is at least $lo$ (as $lo$ is an integer). So $mid \ge lo$. Also $lo + hi \le 2hi - 1$, so $(lo+hi)/2 \le hi - \tfrac12$, and the floor is at most $hi - 1$. So $mid \le hi - 1 < hi$. Hence $lo \le mid < hi$.
> >
> > **Branch 1** ($A[mid] < x$): new $lo' = mid + 1$, $hi$ unchanged. New variant $v' = hi - (mid+1) = hi - mid - 1$. Since $mid \ge lo$, $v' \le hi - lo - 1 = v - 1 < v$. Strict decrease.
> >
> > **Branch 2** (else): new $hi' = mid$, $lo$ unchanged. New variant $v' = mid - lo$. Since $mid < hi$, $v' < hi - lo = v$. Strict decrease.
> >
> > **Why the case analysis is needed:** the body has two paths and the variant must decrease on *every* path. A proof that only checks one branch would miss, for instance, a version where branch 1 said `lo = mid` (no `+1`): then $v' = hi - mid$, which can equal $v$ when $mid = lo$, so the variant fails to decrease and the loop can spin forever. The `+1` is doing real work for termination.

#### Misconception repair

**Misconception 1: "Any quantity that keeps changing guarantees termination."** [Inference: a common error when learners first see variants.]

Refutation by counterexample: loop B in the Entry Prediction. The quantity $n$ changes every iteration, yet the changes include increases, so no decreasing measure is visible. Changing says nothing about *direction*. A variant needs a *strict decrease every iteration* plus a *floor*.

**Misconception 2: "A real-valued quantity that always shrinks guarantees termination."** [Inference]

Refutation by counterexample:

```
x = 1.0
while x > 0:
    x = x / 2
```

Real arithmetic: $x$ takes the values $1, \tfrac12, \tfrac14, \dots$. It strictly decreases every iteration and is always positive, yet it never reaches 0, so the guard $x > 0$ is true forever. The sequence $\tfrac12, \tfrac14, \tfrac18, \dots$ is an infinite strictly decreasing sequence of nonnegative *reals*. Well-ordering holds for the nonnegative **integers**, not for the nonnegative reals, so the contradiction argument has nothing to bite on. (In real floating-point hardware this particular loop eventually stops, because the numbers underflow to 0. That is an accident of the hardware, not a proof; the algorithm as written over real numbers does not stop.)

The fix is to measure something that lives in the integers, or to make decrease by a **fixed minimum amount** (for example at least 1) so that integer-like reasoning applies.

#### Recognizing loops with no valid variant

A loop has no valid variant when you cannot find any expression satisfying both rules. Typical warning signs:

| Sign | Example | Why a variant fails |
| --- | --- | --- |
| Measure goes up on some path | Collatz loop B: $3n+1$ branch | Rule 2 fails on that path |
| Measure can be constant | `while i != n: i = i + k` with $k$ possibly 0 | $v = n - i$ stays the same when $k = 0$; rule 2 fails |
| Measure can skip the exit | `while i != 10: i = i + 3` from $i = 0$ | $i$ goes $0,3,6,9,12,\dots$ and never equals 10. Any candidate $v = 10 - i$ becomes negative; rule 1 fails |
| Measure lives in the reals | halving loop above | Well-ordering does not apply |

The third row is worth a pause. The guard is `!=`, not `<`. A guard like `i < 10` would stop the loop at 12, but `i != 10` can be stepped over. When an exit condition tests for exact equality, ask whether the variable can jump past it.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part A (causal).** In your own words, explain why the proof of termination needs *both* "nonnegative integer" and "strictly decreases." Describe a loop where only one of the two holds and the loop does not stop.
>
> **Part B (transfer).** Decide whether each loop terminates. If it does, give a variant and justify both rules. If it does not for some inputs, say which inputs and why no variant exists.
>
> 
>
```
(i)  i = n            # n >= 0, integer
     while i >= 0:
         i = i - 1

(ii) i = 1
     while i < n:     # n >= 1, integer
         i = i * 2

(iii) i = 0
      while i != n:   # n >= 0, integer
          i = i + 2
```
>
> > [!check]- Answer & Why  
> > **Part A.** *Strict decrease alone is not enough:* the halving loop on reals shrinks forever because the values are not integers, so there is no smallest value for well-ordering to find. *Nonnegative integer alone is not enough:* a loop with `while i > 0: i = i + 1 - 1` keeps $i$ a nonnegative integer but never decreases it, so it can run forever. Termination needs a **floor** (so the descent has to end) *and* a **forced drop** (so the descent actually happens). Well-ordering supplies the first, strict decrease supplies the second.
> >
> > **Part B.**  
> > **(i)** Does **not** stop in the sense of reaching a nonnegative-only state, and more importantly check the rules. The guard is $i \ge 0$. Try $v = i$: when the guard is true, $i \ge 0$, so rule 1 holds, and the body subtracts 1, so rule 2 holds. By the proof, the loop terminates. It exits when $i = -1$. Note the loop exits with $i$ equal to $-1$, so $v$ is negative *after* the exit, which is allowed: rule 1 only has to hold while the guard is true. This is the case where learners wrongly think a negative value breaks the proof. Number of iterations: $n + 1$ (values $n, n-1, \dots, 0$).
> >
> > **(ii)** Terminates. Variant: $v = n - i$. While $i < n$, $v \ge 1 \ge 0$ and is an integer. The body doubles $i$; since $i \ge 1$ throughout (starts at 1, only doubles), $i' = 2i \ge i + 1$, so $v' = n - 2i \le n - i - 1 = v - 1 < v$. Strict decrease holds because $i \ge 1$. If $i$ could be 0, doubling would not change it and the variant would fail, so the initialization `i = 1` is doing real work. The loop runs about $\lceil \log_2 n \rceil$ times, but that count is a cost fact; the termination proof only needs the variant.
> >
> > **(iii)** Terminates **only when $n$ is even.** If $n$ is even, $v = n - i$ works: $i$ stays even, $v$ drops by 2 each time, and $v$ hits exactly 0. If $n$ is odd, $i$ is always even so $i = n$ never happens: $i$ passes $n$ and keeps growing, and $v = n - i$ goes negative while the guard $i \ne n$ is still true, so rule 1 fails and no valid variant exists. The loop runs forever on odd $n$. The repair is the guard `i < n`, which makes the loop stop on every input (variant $\lceil (n - i)/2 \rceil$, or simply $n - i$ with the guard $i < n$ keeping it positive).

### Retention Anchors

**Core primitives**

- **Termination** is a separate obligation from partial correctness: the invariant proves "if it stops the answer is right," and the variant proves "it stops."
- A **variant** is an expression $v$ that, while the guard is true, is a nonnegative integer and strictly decreases each iteration.
- **Well-ordering** (nonnegative integers cannot descend forever) is the engine of the proof; the argument is a contradiction on an infinite descending sequence.

**Causal edges**

- Floor (nonnegative integer) + forced drop (strict decrease) $\Rightarrow$ the sequence of $v$ values must end $\Rightarrow$ the guard eventually fails.
- Every branch of the body must decrease $v$; one non-decreasing path is enough to break the proof.
- Equality guards (`!=`) can be stepped over, which pushes $v$ below 0 while the guard is still true.

**Boundary conditions**

- Rule 1 only needs to hold while the guard is true; $v$ may be negative after the exit.
- Real-valued measures can shrink forever without reaching the exit; use integers or a guaranteed minimum drop.
- A variant that is not strictly decreasing on some input (such as $k = 0$ in a step) means the proof fails, and the loop may genuinely run forever on that input.
- Pairing: the invariant gives partial correctness, the variant gives termination, and together they give **total correctness**. This links directly to ch03.it02 (invariants: initialization, maintenance, exit) and ch00.it13 (induction and well-ordering).
