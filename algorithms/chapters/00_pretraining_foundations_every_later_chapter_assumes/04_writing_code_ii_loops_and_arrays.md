## Writing code II: loops and arrays

### Advance Organizer

**Goal.** Write a loop from a blank page that goes through a row of values and produces one result (a sum, a count, or the largest value), and show by tracing that it is correct.

**What you already have.**

- *Writing code I:* a program is state (variables) that changes step by step, with conditionals choosing which step runs and functions packaging the work.
- *Sets, functions, and sequences:* a sequence is a function whose inputs are $0, 1, 2, \dots$ and whose outputs are the values.

**New tools (three).**

1. **Loop:** a block of code that runs again and again, updating the same state each time, until a stated condition fails.
2. **Array:** a row of $n$ numbered boxes, each holding a value. This is the sequence idea made concrete in memory. The box numbers are called **indices**, and the first box is index $0$.
3. **Accumulator:** a variable that carries a running result through the loop.

**When this applies.** Whenever a question about a whole collection ("total", "how many", "largest") can be answered by looking at each item once, in order.

**Notation used here.** Code is Python-style pseudocode. `len(a)` is the number of items in array `a`. `a[i]` is the item at index `i`. Using an index outside the valid range is an error that stops the program.

> [!question] Entry Prediction  
> The array `a = [4, 7, 1]` has three items. A programmer reasons "three items, so I'll count 1, 2, 3" and writes:
>
> 
>
```
total = 0
i = 1
while i <= 3:
    total = total + a[i]
    i = i + 1
```
>
> Before reading on, predict what happens. What does `total` hold along the way, and where does the program go wrong?
>
> > [!check]- Answer & Why  
> > It adds `a[1]` = 7, then `a[2]` = 1, so `total` is 8. Then `i` becomes 3 and the program tries `a[3]`, which does not exist, so it crashes. Two things went wrong at once. The first item, 4, was never added, because the boxes are numbered 0, 1, 2 and not 1, 2, 3. And the loop ran one step too far. Both mistakes come from the same wrong belief about how the boxes are numbered. The next section builds the right picture.

### Conceptual Why + Worked Example

#### Concrete: coins on a table

You have a row of coins and want the total value. Nobody adds them all in one mental leap. You touch the first coin and say its value. You move to the next and update your running total. You stop when no coins remain. Your running total is the accumulator. Moving along the row one at a time is the loop.

#### Representational: boxes, indices, and trace tables

For `a = [4, 7, 1]`, the length is $n = 3$:

| index | 0 | 1 | 2 |
| --- | --- | --- | --- |
| value | 4 | 7 | 1 |

Counting starts at $0$ because the index says how many boxes you skip from the front to reach this one. The first box needs no skipping. This matches your earlier work: a sequence is a function on $0, 1, 2, \dots$, and an array of length $n$ is that function restricted to the inputs $0, 1, \dots, n-1$. There are $n$ valid indices, so **the last valid index is $n-1$, not $n$**. Here $n = 3$ and the last box is number 2.

#### Abstract: the loop as repeated state update

Here is the sum, with the control flow drawn:

```mermaid
flowchart TD
  A["total = 0, i = 0"] --> B{"i < n ?"}
  B -- yes --> C["total = total + a[i]"]
  C --> D["i = i + 1"]
  D --> B
  B -- no --> E["return total"]
```

```
def sum_array(a):
    n = len(a)
    total = 0          # (1)
    i = 0              # (2)
    while i < n:       # (3)
        total = total + a[i]   # (4)
        i = i + 1              # (5)
    return total       # (6)
```

**Why each line is there:**

1. `total` is the accumulator. Before any item is seen, the sum of no items is $0$, and starting there means the first addition changes nothing it shouldn't.
2. `i` is the loop's own state: which box we are about to read. We start at $0$ because that is the first box.
3. The loop continues while a valid box remains. The valid indices are $0, \dots, n-1$, so the test is `i < n`. When `i` reaches $n$, no box has that number, and the test fails.
4. This is the update that makes the accumulator useful.
5. Without this line, `i` never changes, the test never fails, and the loop never ends.
6. This runs only after the test fails, which means all items have been absorbed.

**Trace for `[4, 7, 1]`** (the state at the top of each test, then what the body does):

| test | `i` | `total` | `i < 3`? | body adds | `total` afterward |
| --- | --- | --- | --- | --- | --- |
| 1st | 0 | 0 | yes | `a[0]` = 4 | 4 |
| 2nd | 1 | 4 | yes | `a[1]` = 7 | 11 |
| 3rd | 2 | 11 | yes | `a[2]` = 1 | 12 |
| 4th | 3 | 12 | no | (exit) | return 12 |

#### Why it is correct: a claim that stays true

A trace checks one input. To know the code works for every array, find a claim that is true at the top of every test. Here it is: **`total` equals the sum of the first `i` items** (indices $0$ up to $i-1$). Check it in three places:

1. **Before the first test:** $i = 0$ and `total` $= 0$. The first $0$ items sum to $0$, so the claim holds.
2. **Each iteration keeps it true:** if `total` is the sum of the first `i` items, adding `a[i]` makes it the sum of the first `i + 1` items. Then `i` becomes `i + 1`, so the claim holds again for the new `i`.
3. **At exit:** the test failed, so $i = n$. The claim now says `total` is the sum of all $n$ items, which is the goal.

Each trace row above is an instance of this claim: in row 3, $i = 2$ and `total` $= 11 = 4 + 7$.

#### The same shape, different accumulators

The loop skeleton never changes. Only what the accumulator means, where it starts, and how it updates change:

| Task | Accumulator means | Start | Update per item | Why that start |
| --- | --- | --- | --- | --- |
| Sum | total of items seen so far | `0` | `total = total + a[i]` | sum of no items is 0 |
| Count (items passing a test) | how many seen so far passed | `0` | add 1 only if the test is true | none seen yet |
| Maximum | largest item seen so far | `a[0]` | replace if `a[i]` is bigger | a starting value of 0 would beat every item when all are negative |

For the maximum, the accumulator already contains item 0 from the start. The loop can therefore begin at `i = 1`: **the first index to visit is the first item not yet absorbed into the start value.**

#### Repairing off-by-one errors by reasoning

An off-by-one error is a loop that runs one time too many or too few. Fixing it by changing `<` to `<=` and re-running until the crash disappears is guessing. A guess can pass the example you tried and fail another. Instead, derive the loop from three written answers:

1. **First index to visit?** (For a full pass: $0$.)
2. **Last index to visit?** (For a full pass: $n-1$.)
3. **What must the test say?** It must be true at the last index, $n-1$, and false one step later, at $n$. The condition `i < n` does exactly that.

Then check the two smallest cases by hand: $n = 0$ (the body should never run) and $n = 1$ (it should run once).

### Faded Example

Write a function that counts how many items in `a` equal a given `target`. The skeleton is the same as for the sum. Fill in the four blanks.

```
def count_equal(a, target):
    n = len(a)
    count = ___(1)
    i = 0
    while ___(2):
        if a[i] == target:
            count = ___(3)
        i = ___(4)
    return count
```

> [!question] Fill blanks (1) to (4)  
> Use the three-answer method from above for blank (2), and say what the claim-that-stays-true is for this function.
>
> > [!check]- Answer & Why
> >
> > 1. `0`: before any item is seen, none have matched.
> > 2. `i < n`: the indices to visit are $0, \dots, n-1$, and the test must fail at $i = n$.
> > 3. `count + 1`: a match adds exactly one to the tally.
> > 4. `i + 1`: it must sit **outside** the `if`, so it runs every iteration. If it were inside, `i` would stay put whenever an item did not match, and the loop would repeat forever on that item.
> >
> > The claim that stays true: `count` is the number of matches among the first `i` items. At the start, $i = 0$ and `count` $= 0$. Each iteration either adds 1 (when `a[i]` matches) or leaves `count` unchanged, and `i` advances either way, so the claim is preserved. At exit $i = n$, so `count` covers every item.

### Boundary Conditions & Failure Modes

| Failure | What you see | Cause | Repair |
| --- | --- | --- | --- |
| Loop test uses `i <= n` | Crash at `a[n]` | Treated the length as a valid index | Last valid index is $n-1$, so test `i < n` |
| Loop starts at `i = 1` when `a[0]` was never absorbed | Silently wrong total, no error | Counted boxes from 1 | Start at the first item not yet absorbed |
| `i = i + 1` missing or inside the `if` | Program never finishes | Loop state never advances on some path | Update `i` on every path through the body |
| Sum starts at `1`, or max starts at `0` | Wrong answer on some inputs | Start value does not match the meaning of the accumulator | Ask: what is the answer for "nothing seen yet"? |
| Maximum of an empty array | Crash at `a[0]` | There is no largest item of nothing | State a **precondition** (default here: the array is non-empty), or define a special return value |

The silent failures (starting at `1`, wrong start value) are more dangerous than the crashes, because nothing flags them. Only the claim-that-stays-true check and the $n = 0$ and $n = 1$ tests catch them.

**When this procedure does not fit:** if the answer for item `i` depends on a decision about items later in the array, or the loop must stop early or skip around instead of visiting every index in order, a plain one-pass accumulator is not enough. The tracing habit still applies, but the loop's shape changes.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: unassisted  
> Write `max_of(a)` from a blank page. It returns the largest item of a **non-empty** array. Your code must return `-2` for `[-5, -2, -9]`. State the claim that stays true and verify it at the start, in each iteration, and at exit. Then say what your code does for `[8]`.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```
> > def max_of(a):
> >     n = len(a)
> >     best = a[0]
> >     i = 1
> >     while i < n:
> >         if a[i] > best:
> >             best = a[i]
> >         i = i + 1
> >     return best
> > ```
> >
> > **Claim:** `best` is the largest among the first `i` items.
> >
> > - *Start:* $i = 1$ and `best` is `a[0]`, the only item among the first 1. True.
> > - *Each iteration:* if `a[i]` beats `best`, `best` becomes `a[i]`; otherwise `best` already beats it. Either way `best` is the largest of the first `i + 1` items, and `i` then increases by 1, so the claim holds again.
> > - *Exit:* $i = n$, so `best` is the largest of all $n$ items.
> >
> > Starting `best` at `0` would return `0` for `[-5, -2, -9]`, which is wrong. For `[8]`, $n = 1$, the test `1 < 1` fails at once, and the function returns `a[0]` = 8, which is correct.

> [!question] Part B: transfer to a new problem  
> Write `count_rises(a)`: it counts the positions `i` where `a[i] < a[i + 1]` (an item followed by a larger item). For `[3, 1, 4, 1, 5]` the answer is `2`. Decide the loop test using the three-answer method, and say what happens when `a` is empty.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```
> > def count_rises(a):
> >     n = len(a)
> >     count = 0
> >     i = 0
> >     while i < n - 1:
> >         if a[i] < a[i + 1]:
> >             count = count + 1
> >         i = i + 1
> >     return count
> > ```
> >
> > The body reads **two** boxes, `i` and `i + 1`, and both must be valid. The largest valid index is $n-1$, so the largest `i` allowed is $n-2$, and the test must fail at $i = n-1$. That gives `i < n - 1`. Using `i < n` would read `a[n]` on the last pass and crash. Checking the example: pairs (3,1) no, (1,4) yes, (4,1) no, (1,5) yes, so 2. For an empty array, $n - 1 = -1$ and the test `0 < -1` is false, so the body never runs and the result is `0`. The same happens for $n = 1$, which has no pairs.

### Retention Anchors

**Decision triggers**

- A question about "total", "how many", or "largest" over a collection suggests an accumulator loop.
- Before writing the test, write down the first and last index to visit. If the body reads `a[i + 1]`, the last index is one earlier.

**Invariants to keep in your head**

- An array of length $n$ has valid indices $0, 1, \dots, n-1$. The count of indices is $n$. The last one is $n-1$.
- The accumulator's start value is the correct answer for "nothing seen yet", and the first index to visit is the first item not yet absorbed.
- The claim that stays true at the top of each test (for example, "`total` is the sum of the first `i` items") is true at the start, preserved by the body, and gives the goal at exit.

**Common error traps**

- Believing the last index equals the length (it is length minus 1).
- Fixing a loop bound by changing `<` to `<=` and re-running (derive it from first and last index instead).
- Putting `i = i + 1` inside the `if`.
- Skipping the $n = 0$ and $n = 1$ checks.

**Connections to carry forward.** A loop is the "variables as changing state" idea from *Writing code I*, repeated under a condition. An array is the "sequence as a function on $0, 1, 2, \dots$" idea from *Sets, functions, and sequences*, cut off at $n-1$. The next unit adds integer tools that make index arithmetic more precise.
