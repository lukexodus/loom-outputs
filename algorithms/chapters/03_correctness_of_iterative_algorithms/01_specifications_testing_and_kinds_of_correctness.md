## Specifications, testing, and kinds of correctness

### Advance Organizer

You already know that a **problem** is a rule saying which outputs are acceptable for which inputs, and an **instance** is one particular input. You also know that one **counterexample** refutes a "for all" claim.

This chapter is about showing that programs with loops are correct. Before proving anything, you need to say exactly what is being claimed. This unit answers three questions:

1. **What did the code promise?** You will write that promise down.
2. **What can running the code on examples tell you?**
3. **Does "the answer is right" include "an answer arrives"?**

Throughout, assume that integers can be any size with no rounding, and that the same input always produces the same run.

> [!question] Entry Prediction  
> This function should return the warmest of a list of whole-number temperature readings.
>
> 
>
```python
def largest(A):
    best = 0
    for x in A:
        if x > best:
            best = x
    return best
```
>
> It passes all five tests:
>
| Input | Output |
| --- | --- |
| `[31, 28, 30]` | 31 |
| `[5]` | 5 |
| `[0, 7, 7]` | 7 |
| `[-2, 4]` | 4 |
| `[22, 21, 19]` | 22 |
>
> Would you declare it correct? Commit to yes or no. If no, write down an input that breaks it.

> [!check]- Answer & Why  
> **No.** On freezer readings `[-18, -20]` it returns `0`, which is not one of the readings. The line `best = 0` silently assumes that some reading is at least 0. All five tests happen to satisfy that assumption, so none of them could reveal it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what exactly was promised?

"Returns the warmest reading" contains two separate demands on the returned value `m`:

- `m` **is** one of the readings.
- `m` is **at least as large as** every reading.

| Input `A` | Returned | Is it in `A`? | At least every element? | Verdict |
| --- | --- | --- | --- | --- |
| `[31, 28, 30]` | 31 | yes | yes | fine |
| `[-2, 4]` | 4 | yes | yes | fine |
| `[-18, -20]` | 0 | **no** | yes | **broken** |

What about the empty list `[]`? No number can be a member of an empty list, so *no program* could satisfy the first demand. The promise has to exclude that input up front.

So a complete promise has two sides. This two-sided promise is called a **contract**:

- The **precondition** is what the caller must guarantee about the input. Here: `A` is a non-empty array of integers.
- The **postcondition** is what the code guarantees about the result, provided the precondition held. Here: the returned `m` equals `A[i]` for some index `i`, and `m >= A[j]` for every index `j`.

The word **specification** means this pair. If the caller breaks the precondition, the contract promises nothing.

#### Representational: where can things go wrong?

A program **halts** (also: **terminates**) on an input if the run eventually stops. Follow one input through the contract:

```mermaid
flowchart TD
    I["Input x"] --> P{"Does x satisfy the precondition?"}
    P -- no --> N["Contract promises nothing"]
    P -- yes --> H{"Does the run on x halt?"}
    H -- no --> F1["Failure of termination"]
    H -- yes --> Q{"Does the output satisfy the postcondition?"}
    Q -- no --> F2["Failure of partial correctness"]
    Q -- yes --> OK["This input is fine"]
```

The diagram has **two different failure exits**. They need different arguments.

#### Abstract: the rule

Write $P(x)$ for "input $x$ satisfies the precondition" and $Q(x,y)$ for "output $y$ satisfies the postcondition for input $x$".

| Property | Statement, for **every** input $x$ | To refute it, find one $x$ with $P(x)$ such that |
| --- | --- | --- |
| **Partial correctness** | if $P(x)$ and the run halts with output $y$, then $Q(x,y)$ | the run halts with a $y$ where $Q(x,y)$ is false |
| **Termination** | if $P(x)$, then the run halts | the run never halts |
| **Total correctness** | both of the above | either of the above happens |

"Partial" means the guarantee covers only the runs that finish.

#### Worked example: auditing a loop

```python
def exact_quotient(a, d):
    q = 0
    while q * d != a:
        q = q + 1
    return q
```

**Step 1: Write the postcondition.** The code seems to be dividing, so we want: the result `q` is a non-negative integer with `q * d == a`.  
*Why first:* without a target, "correct" has no meaning.

**Step 2: Try a first precondition.** Guess: `a >= 0` and `d > 0`, both integers.

**Step 3: Check partial correctness.** A `while` loop stops only when its test is false. The test `q * d != a` being false means `q * d == a`. Also, `q` starts at 0 and only goes up by 1, so it is a non-negative integer. The postcondition holds **whenever the loop stops**.  
*Why this is enough:* we never asked *whether* it stops.

**Step 4: Check termination by probing inputs.**

| Call | Values of `q * d`, in order | Result |
| --- | --- | --- |
| `(6, 2)` | 0, 2, 4, 6 | stops, returns 3 |
| `(7, 2)` | 0, 2, 4, 6, 8, 10, ... | jumps over 7, never stops |

*Why `(7, 2)` really runs forever:* the values only increase. They are below 7 up to $q=3$ and above 7 from $q=4$ on, so none equals 7. This is a proof, not an impatient guess.

**Step 5: Repair the contract.** Add to the precondition: `d` divides `a` (that is, `a mod d = 0`).

**Step 6: Prove termination under the new precondition.** Now $a = m \cdot d$ for some non-negative integer $m$. The variable `q` takes the values $0, 1, 2, \dots$, so after $m$ passes it equals $m$. The test is then false and the loop stops. Together with Step 3, the function is **totally correct** for this contract.

#### Faded example: your turn

```python
def root(n):
    k = 0
    while k * k != n:
        k = k + 1
    return k
```

It passes tests on `n = 0, 1, 4, 9, 16`.

> [!question] Faded step A: contract and partial correctness  
> Assume the precondition "`n` is an integer, `n >= 0`". State a postcondition. Then argue partial correctness in one or two sentences.

> [!check]- Answer & Why  
> **Postcondition:** the result `k` is a non-negative integer with `k * k == n`.
>
> **Partial correctness:** the loop stops only when `k * k != n` is false, so `k * k == n`. `k` started at 0 and only increased by 1. The exit test itself supplies the fact we need.

> [!question] Faded step B: termination  
> Find a valid input on which `root` never halts, and prove that it never halts. Then repair the precondition and argue that the loop now halts.

> [!check]- Answer & Why  
> **Failing input:** `n = 2`. For $k = 0$ or $1$, $k^2 \le 1 < 2$. For every $k \ge 2$, $k^2 \ge 4 > 2$. So $k^2 = 2$ never happens.
>
> **Repair:** require `n` to be a perfect square, meaning $n = m^2$ for some integer $m \ge 0$. Then `k` counts $0, 1, 2, \dots$ and reaches $m$, where the test is false.
>
> **Why the tests missed it:** every tested value was a perfect square.

### First-Principles Mechanism & Misconceptions

#### Why tests can refute but cannot certify

A **test** runs the code on one instance and checks the postcondition. Correctness is a claim about *every* valid instance. That creates an imbalance:

- **One failing test settles the question.** It is a counterexample.
- **A passing test settles one instance.** It says nothing logically binding about the others.

> [!question] Misconception 1, predict  
> "My function passed 10,000 tests, so it is correct." Suppose it had passed 10 million. Does the conclusion follow then?

> [!check]- Answer & Why  
> **No.** Take any finite list of test inputs. Imagine a program that returns the right answer on exactly those inputs and a wrong answer on everything else. It passes every one of your tests and is still wrong. The test results alone cannot tell it apart from a correct program.

**Refute.** Real bugs behave like this without any cheating. `largest` is right on every list containing a value of at least 0, and wrong on every non-empty list of only negatives. You can generate millions of passing tests from the first group and never touch the second.

**Repair.** Use tests to *hunt* for counterexamples, and use an argument about the code to establish correctness.

**One boundary case.** If the valid inputs are finitely many and you test *all* of them, checking each answer, that is a proof by cases. It works for one 8-bit number (256 inputs). For two 32-bit numbers there are $2^{64} \approx 1.8 \times 10^{19}$ inputs, which at a billion tests per second takes about 585 years.

#### How to hunt for a failing input

1. Read the precondition. Your input **must satisfy it**, or it proves nothing.
2. Ask what each line silently assumes: a starting value, a loop limit, a comparison.
3. Build an input that violates that assumption. Useful candidates are: one element, all equal, all negative, zero, repeated values, a searched-for value that is absent.
4. Check the output against **every** clause of the postcondition.

#### Why termination is a separate obligation

> [!question] Misconception 2, predict  
> Here is a "sorting" program:
>
> 
>
```python
def mystery_sort(A):
    while True:
        pass          # "pass" means: do nothing
    return A
```
>
> Is it partially correct for the problem of sorting?

> [!check]- Answer & Why  
> **Yes.** Partial correctness says "**if** the run halts, **then** the output is right". The run never halts, so the "if" part is never true, and an if-then with a false "if" part holds. There is no halting run that could serve as a counterexample.

**Refute.** "Termination is a detail" would mean accepting this program as a sorting algorithm.

**Repair.** A useful algorithm needs both: it halts, *and* what it returns is right.

Testing is especially weak here. If a run has not finished after an hour, you cannot tell from waiting whether it is slow or will never stop. You need reasoning, like the $k^2 = 2$ argument above.

A `for` loop over a fixed array, as in `largest`, halts for a simple reason: it does one pass per element, provided each pass finishes and the array does not grow. A `while` loop comes with no such automatic limit.

#### Two traps when writing contracts

- **A clause is missing.** If `largest` only had to return something at least as large as every element, returning a billion would pass for small readings.
- **The input gets changed.** A program could overwrite `A` with `[0]` and return 0. The postcondition must refer to `A` **as it was when the call began**.

### Contrasting Cases

#### Same code, different contract

| Precondition for `largest` | Verdict |
| --- | --- |
| non-empty array of integers | **wrong**: `[-1]` gives 0 |
| non-empty array of integers, all `>= 0` | meets the postcondition |

Correctness is a relationship **between code and contract**, not a property of code alone. Narrowing the precondition changes what you promise; it does not improve the code. (A full proof of the second row, for arrays of every length, needs the next unit.)

#### One symbol changed

Contract: for an integer `n >= 0`, return `k` with `k * k == n`.

| Loop test | On `n = 2` | Partially correct? | Always halts? |
| --- | --- | --- | --- |
| `while k * k != n` | runs forever | yes | no |
| `while k * k < n` | returns 2 | **no** | yes |

The second loop halts because $k^2 \ge k$, so the test must be false by the time `k` reaches `n`. But stopping only tells you $k^2 \ge n$, which is weaker than $k^2 = n$.

#### Contract versus non-contract

| Statement | Is it a usable postcondition? |
| --- | --- |
| "Returns a value in `A` that is at least every element of `A`." | **Yes.** It can be checked from input and output. |
| "Goes through `A` and keeps the biggest so far." | **No.** It describes *how* the code works, not what must be true afterwards. |
| "Returns the right answer." | **No.** It never says what "right" is. |

### Exit Check (Unassisted Production)

Write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> Why can one test disprove correctness, while many passing tests usually cannot prove it? When can testing prove it?

> [!check]- Answer & Why  
> Correctness is a "for all valid inputs" statement. Its negation is "there exists a valid input where it fails", so one such input is enough to disprove it. Passing tests cover only the inputs tried. Testing proves correctness only when **every** valid input is tried and checked, including confirming that each run halts.

> [!question] 2. Discrimination  
> Contract: for an integer `n >= 0`, return 0. Classify each program as partially correct or not, and always halting or not.
>
> - **P:** `return 0`
> - **Q:** `while True: pass`
> - **R:** `return n`
> - **S:** `while n != 0: n = n - 2`, then `return n`

> [!check]- Answer & Why
>
| Program | Partially correct? | Always halts? | Reason |
| --- | --- | --- | --- |
| P | yes | yes | totally correct |
| Q | yes | no | no halting run exists to be wrong |
| R | no | yes | `n = 1` returns 1 |
| S | yes | no | stopping forces `n == 0`; from `n = 1` it goes -1, -3, ... and never hits 0 |
>
> S is the important one: it is right on every even input and silent forever on every odd input.

> [!question] 3. Novel transfer  
> `range(len(A) - 1)` gives `i = 0, 1, ..., len(A) - 2`.
>
> 
>
```python
def has_duplicate(A):
    for i in range(len(A) - 1):
        if A[i] == A[i + 1]:
            return True
    return False
```
>
> (a) Write a contract matching the function's name. (b) Give a failing input. (c) Does it halt? (d) Change **only the precondition** so that the code meets the contract, and justify it.

> [!check]- Answer & Why  
> **(a)** Precondition: `A` is an array of integers. Postcondition: returns `True` exactly when two *different* positions of `A` hold equal values, and `False` otherwise.
>
> **(b)** `[1, 2, 1]` returns `False`. The code only compares neighbors.
>
> **(c)** Yes. The `for` loop has a fixed, finite number of passes. For an array of length 0 or 1 it has none.
>
> **(d)** Add: `A` is sorted from smallest to largest (equal neighbors allowed). A `True` answer is always justified, because two positions were found equal. A `False` answer means no neighbors are equal. In a sorted array, each element is then strictly smaller than the next, so all values differ.

> [!question] 4. Spiral link: problems, instances, counterexamples  
> A classmate shows that a sorting program turns `[2, 1, 2]` into `[1, 2]`, and argues: "The output is in order, so the program passed." What is wrong, and what does this one run establish?

> [!check]- Answer & Why  
> The postcondition for sorting needs **two** clauses: the output is in order, **and** it contains each value exactly as many times as the original input did. A 2 was lost, so the second clause fails.
>
> `[2, 1, 2]` is one **instance** of the sorting **problem**. Because it satisfies the precondition and breaks the postcondition, it is a counterexample: the program does not solve the problem. A passing run on this instance would have shown only that this instance was handled.

### Retention Anchors

**Primitives**

- **Contract** = precondition (the caller's duty) + postcondition (the code's promise).
- **Partial correctness:** if it halts, the result is right.
- **Termination:** it halts on every valid input.
- **Total correctness:** partial correctness + termination.

**Causal edges**

- Correctness is a "for all" claim → one valid failing input refutes it.
- Finitely many tests leave other inputs unchecked → passing does not certify.
- A `while` loop stops only when its test is false → that false test is a fact you can use about the result.
- Using that fact assumes the loop stopped → termination needs its own argument.

**Refuted misconceptions**

- ~~"It passed many tests, so it is correct."~~ The tests may all share a hidden assumption, as `largest` showed.
- ~~"Termination is a detail."~~ A program that never halts is partially correct for every contract and solves nothing.

**Coming next:** in these loops, the exit test alone gave the needed fact. In `largest`, finishing the loop does not by itself tell you why `best` is the maximum. The next unit builds the tool for that.
