## Deriving invariants from the postcondition

### Advance Organizer

**Goal.** By the end of this unit you will be able to start from the *final claim* a loop must establish (its postcondition) and *derive* a loop invariant from it, rather than hoping to think one up. From the invariant you will then write the loop it implies.

**What you already have.**

- *Termination (ch03.it03):* a loop stops if some nonnegative whole number strictly decreases on every pass. That is the variant. Here we will mostly assume termination is handled and focus on correctness.
- *Loops and arrays (ch00.it04):* a loop repeats a state update, and an array of length $n$ has positions $0, 1, \dots, n-1$.
- *Loop invariants (ch03.it02):* an invariant is a statement that is true before every test of the loop condition. You check **initialization** (true before the first pass), **maintenance** (if true before a pass, still true after it), and **exit** (invariant plus "the loop condition is false" implies the postcondition).

**When this procedure applies.** Any time you have a loop that builds up an answer step by step and you must prove it right. The three loops we will work: linear search, array maximum, and selection sort.

**What is new here (three ideas).**

1. *Generalizing the postcondition:* replace a constant in the final claim by the loop variable.
2. *Prefix invariants:* the part of the array already processed is already correct.
3. *Strengthening an invariant* that fails to maintain.

> [!question] Entry Prediction  
> A loop scans an array `A` of length $n$ to find the largest value, keeping it in `m`. The final claim is: "`m` is at least every element of `A`." A student proposes the invariant "`m` is at least every element of `A`," the same sentence as the postcondition. Before reading on, predict: at the start (when `i = 1`, before looking at anything beyond `A[0]`), is that invariant true? What goes wrong?
>
> > [!check]- Answer & Why  
> > It is **false at the start** unless the array is already known to have its largest value at `A[0]`. After only setting `m = A[0]`, we have looked at one element, so we cannot claim `m` beats *all* elements. The postcondition talks about the *whole* array, but the loop has only processed part of it so far. An invariant must be true at *every* test of the loop condition, including the first, so it has to describe only what has been processed. That is exactly what "generalizing the postcondition" fixes: we replace the whole array with the part seen so far.

### Conceptual Why + Worked Example

#### Why derivation works

An invariant is a snapshot of progress. At the moment the loop ends, the snapshot must be strong enough to give the postcondition. So we **work backward**: write the postcondition, find a constant in it that stands for "everything" (like $n$, the full length), and replace that constant with the loop variable $i$, which stands for "everything so far." Then check that, when the loop stops (when $i$ reaches $n$), the generalized claim turns back into the original.

```mermaid
flowchart LR
  P["Postcondition:<br/>claim about ALL n elements"] -->|"replace the constant n<br/>by the loop variable i"| G["Generalized claim:<br/>claim about the first i elements"]
  G -->|"is it true when i = start?"| I["Initialization"]
  G -->|"does one pass keep it true?"| M["Maintenance"]
  G -->|"loop ends when i = n:<br/>generalized claim becomes the postcondition"| E["Exit"]
```

The diagram shows the causal chain: the postcondition suggests the invariant, and the three checks (initialization, maintenance, exit) confirm it. Notice that *exit is nearly free*, because we built the invariant to turn into the postcondition when $i = n$.

#### Worked Example 1: linear search (a prefix invariant)

**Problem.** Given an array `A` of length $n$ and a target value `x`, return the smallest index $j$ with `A[j] == x`, or $-1$ if `x` does not occur.

**Step 1: write the postcondition.** Two cases:

- If the loop returns $j$, then `A[j] == x` and no index below $j$ holds `x`.
- If the loop returns $-1$, then `x` appears nowhere in `A[0..n-1]`.

**Step 2: find the constant to replace.** The "$-1$" claim says: *no index from 0 up to $n-1$ holds `x`*. The constant is $n$. Replace it with the loop variable $i$:

> **Invariant:** no index $k$ with $0 \le k < i$ has `A[k] == x`.

In words: *the prefix `A[0..i-1]`, the part already looked at, contains no `x`.* This is a **prefix invariant**: it describes the processed part of the array and says that part is already "correct" (here, correct means "x is not in it").

**Step 3: write the loop it implies.**

```
i = 0
while i < n and A[i] != x:
    i = i + 1
if i < n: return i
else: return -1
```

**Step 4: check the three obligations.**

| Check | Reasoning | Why it works |
| --- | --- | --- |
| **Initialization** | At the first test, $i = 0$. The prefix `A[0..-1]` has no elements. | A "for all" claim over an empty set is true: there is no index $k$ to break it. |
| **Maintenance** | Assume no $k < i$ has `A[k] == x`. The loop body runs only if $i < n$ **and** `A[i] != x`. So after the body, the prefix is `A[0..i]`; the old part has no `x` (hypothesis) and the new element `A[i]` is not `x` (loop condition). Then $i$ increases to $i+1$, and the invariant holds with the new $i$. | This is induction on iterations. The hypothesis is used for the old part; the loop condition covers the one new element. |
| **Exit** | The loop stops when $i \ge n$ **or** `A[i] == x`. If $i = n$: the invariant says no index below $n$ holds `x`, so $-1$ is right. If $i < n$ and `A[i] == x`: the invariant says nothing below $i$ holds `x`, so $i$ is the *smallest* such index. | Both postcondition cases follow from invariant plus exit condition. |

**Termination (brief).** The quantity $n - i$ is a nonnegative integer that drops by 1 each pass, so the loop stops.

#### Worked Example 2: array maximum (generalize, then notice the data)

**Problem.** Given a nonempty array `A` of length $n$, return its largest value.

**Step 1: postcondition.** "`m` is an element of `A`, and `m >= A[k]` for every $k$ with $0 \le k < n$."

**Step 2: generalize.** Replace $n$ by $i$:

> **Invariant:** `m` is an element of `A[0..i-1]`, and `m >= A[k]` for every $k$ with $0 \le k < i$.

Notice what this mentions: not just the counter $i$, but the **data** (`m` and the array contents). An invariant that talked only about $i$ (for example "$0 \le i \le n$") would be true but useless: it cannot imply "`m` is the largest." Useful invariants connect the counter to the data.

**Step 3: the loop it implies.** The invariant is true at $i = 1$ if we set `m = A[0]` (the prefix is just one element, and `m` is that element). Then each pass must extend the prefix by one element:

```
m = A[0]
i = 1
while i < n:
    if A[i] > m:
        m = A[i]
    i = i + 1
return m
```

**Step 4: checks.**

- *Initialization:* at $i = 1$, the prefix is `A[0..0]`, and `m = A[0]` is both an element and at least every element of that one-element prefix.
- *Maintenance:* assume the invariant for $i$. Case `A[i] > m`: the new `m = A[i]` is an element of `A[0..i]`, beats `A[i]` (equal), and beats all earlier elements because `A[i] > old m >= them`. Case `A[i] <= m`: `m` is unchanged, still an element of the prefix, and still beats the old prefix and now also `A[i]`. Either way the invariant holds for $i+1$.
- *Exit:* the loop stops when $i = n$. Substitute $i = n$ into the invariant: `m` is an element of `A[0..n-1]` and at least every element. That *is* the postcondition.

> **Why start at $i = 1$ and not $0$?** Because the invariant must be true at the first test. With $i = 0$ the prefix is empty, and "`m` is an element of the empty prefix" is false. Deriving the invariant first tells you where the loop must begin; you do not guess.

### Faded Example

Here the invariant is partly derived for you. Complete the missing steps.

**Problem: selection sort, outer loop.** Sort `A` of length $n$ into nondecreasing order. The algorithm:

```
i = 0
while i < n - 1:
    j = index of the smallest value in A[i..n-1]
    swap A[i] and A[j]
    i = i + 1
```

**Postcondition.** `A` is a rearrangement of the original array, and `A[0] <= A[1] <= ... <= A[n-1]`.

**Step 1 (given): generalize.** Replace the full length by $i$ in the sortedness claim:

> `A[0..i-1]` is sorted, and `A` is a rearrangement of the original.

**Step 2 (you fill in): try this as an invariant.** Check maintenance. Suppose `A[0..i-1]` is sorted. After the body, `A[0..i]` has one more element, `A[i]` (the new value from the swap). Is `A[0..i]` guaranteed sorted? What could go wrong?

> [!question] Faded Step A  
> Using only "`A[0..i-1]` is sorted and `A` is a rearrangement," can you prove `A[0..i]` is sorted after one pass? Give a concrete array of length 4 where this invariant holds at $i = 2$ but maintenance **fails**.
>
> > [!check]- Answer & Why  
> > It cannot be proved. Take `A = [1, 5, 2, 3]` at $i = 2$. The prefix `[1, 5]` is sorted, so the invariant holds. The smallest of the rest is `2` at index 2; swapping `A[2]` with itself changes nothing, and the new prefix is `[1, 5, 2]`, which is **not sorted**. The invariant says the prefix is sorted but says nothing about how the prefix relates to the *unprocessed* part. So a small value could still be sitting out there, and the loop would place it after a larger one. The invariant is too weak: it is true but does not support maintenance.

**Step 3 (you fill in): strengthen.** What extra fact about the *relationship between the prefix and the rest* would make the new element safely extend a sorted prefix? Write the stronger invariant.

> [!question] Faded Step B  
> Write a strengthened invariant, then use it to argue maintenance in two sentences.
>
> > [!check]- Answer & Why  
> > **Strengthened invariant:** (1) `A[0..i-1]` is sorted; (2) every element of `A[0..i-1]` is less than or equal to every element of `A[i..n-1]`; (3) `A` is a rearrangement of the original.
> >
> > **Maintenance:** The body picks `A[j]`, the smallest in `A[i..n-1]`, and moves it to position $i$. By (2), every element of the old prefix is `<=` everything in `A[i..n-1]`, so in particular `<=` the new `A[i]`; with the old prefix sorted, `A[0..i]` is sorted. The new `A[i]` was the smallest of the rest, so it is `<=` every element still in `A[i+1..n-1]`, which restores (2) for $i+1$.
> >
> > **Why this works:** the weak version failed because it ignored the unprocessed part. Adding (2) is the move "strengthen the invariant": add a fact that makes the maintenance step provable. At exit, $i = n - 1$, so the prefix `A[0..n-2]` is sorted and every element in it is `<=` the single remaining element `A[n-1]`, giving a fully sorted array.

### Boundary Conditions & Failure Modes

The procedure "write the postcondition, replace a constant with the loop variable, check three things" is reliable, but it can break or mislead in these ways.

| Failure mode | What it looks like | How to catch it |
| --- | --- | --- |
| **Invariant mentions only the counter** | "$0 \le i \le n$" | It is true but cannot imply the postcondition at exit. Ask: *does this say anything about the data?* |
| **Wrong starting value** | Invariant is false at the first test (the array maximum with $i = 0$) | Check initialization on the *smallest* case before anything else. |
| **Too weak (fails maintenance)** | Selection sort with only "prefix is sorted" | Try to prove maintenance; if you are stuck on "what about the rest?", you need a relationship to the unprocessed part. |
| **Too strong (fails initialization)** | Claiming "`m` is the maximum of the *whole* array" from the start | Not true until the end. Strengthen only with facts that are true at the start. |
| **Exit does not give the postcondition** | The generalized claim at $i = n$ is not the original claim | You replaced the wrong constant. Go back and re-derive. |

> **Important limit.** Strengthening is a search, not a formula. Failing maintenance tells you *what is missing*: the failing example (like `[1, 5, 2, 3]`) shows exactly which fact you lack. Derivation gives you a good first candidate and a clear way to repair it, but it does not promise the first candidate works.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: counting  
> A loop counts how many elements of `A` (length $n$) equal `x`:
>
> 
>
```
c = 0
i = 0
while i < n:
    if A[i] == x: c = c + 1
    i = i + 1
return c
```
>
> The postcondition is "`c` is the number of indices $k$ with $0 \le k < n$ and `A[k] == x`." Derive the invariant from the postcondition, then verify initialization, maintenance, and exit.
>
> > [!check]- Answer & Why  
> > **Derive:** replace $n$ with $i$: *`c` equals the number of indices $k$ with $0 \le k < i$ and `A[k] == x`.* (It mentions the data `c` and `A`, not only $i$.)
> >
> > **Initialization:** at $i = 0$, no indices qualify, so the count is 0, and `c = 0`. ✔
> >
> > **Maintenance:** assume `c` counts matches in `A[0..i-1]`. If `A[i] == x`, one new match joins the prefix and `c` rises by 1; otherwise nothing changes. In both cases `c` counts matches in `A[0..i]`, which is the invariant for $i+1$. ✔
> >
> > **Exit:** the loop ends when $i = n$; the invariant becomes the postcondition exactly. ✔
> >
> > **Why:** this is the same pattern as array maximum: generalize, check the empty/first case, extend the prefix by one element, and read off the answer at $i = n$.

> [!question] Transfer: a new problem  
> A loop computes the sum of the first $n$ whole numbers:
>
> 
>
```
s = 0
i = 1
while i <= n:
    s = s + i
    i = i + 1
```
>
> The postcondition is $s = 1 + 2 + \dots + n$. What invariant do you derive? Be careful: the loop stops when $i = n + 1$, not $i = n$. Show the exit step.
>
> > [!check]- Answer & Why  
> > **Derive:** replace the endpoint $n$ by "one less than $i$," since $i$ is the *next* number to add: $s = 1 + 2 + \dots + (i-1)$, that is $s = \dfrac{(i-1)\,i}{2}$ by the pairing formula for an arithmetic series.
> >
> > **Initialization:** at $i = 1$, the sum $1 + \dots + 0$ is empty, so $s = 0$. ✔
> >
> > **Maintenance:** if $s = 1 + \dots + (i-1)$, then $s + i = 1 + \dots + i$, and after $i$ increases to $i+1$ the invariant reads $s = 1 + \dots + ((i+1) - 1)$. ✔
> >
> > **Exit:** the condition $i \le n$ is false and $i \le n + 1$ is part of what we track, so $i = n + 1$. Substituting, $s = 1 + \dots + n$. ✔
> >
> > **Why:** the generalization is not always "replace $n$ by $i$." You replace $n$ by whatever expression equals $n$ at the exit value of the counter, here $i - 1$. Always check what the counter equals when the loop stops.

### Retention Anchors

**Decision triggers (when to use this procedure).**

- You must prove a loop correct and cannot "see" the invariant: write the postcondition, find the constant that means "everything," replace it with the loop variable.
- The first candidate fails maintenance: look at the failing example and add the missing fact, usually about how the processed part relates to the unprocessed part.

**Key invariants to remember.**

- *Linear search:* the prefix `A[0..i-1]` contains no `x`.
- *Array maximum:* `m` is an element of, and at least every element of, `A[0..i-1]`.
- *Selection sort:* prefix sorted **and** every prefix element `<=` every element of the rest.

**Common error traps.**

- Believing invariants come from inspiration. They come from the postcondition by a repeatable step.
- Writing an invariant about only the counter. It must mention the data.
- Starting the counter at the wrong value, so initialization fails.
- Forgetting to check what the counter equals at exit.
- Stopping at a weak invariant: when maintenance gets stuck, strengthen it by adding what the failure revealed.

**One-line summary.** *Generalize the postcondition into a claim about the processed prefix; confirm it starts true, stays true, and turns into the postcondition at exit; if it will not stay true, strengthen it.*
