## Counting Steps: How Work Grows with Input

### Advance Organizer

So far you have asked one question of a program: **does it give the right answer?** This unit adds a second: **how much more work does it do when the input gets bigger?**

A program that feels instant on 10 items can be painfully slow on 100,000. You will learn to see that coming by reading the loops, and then to check your prediction with a clock.

| You already have | This unit adds | Next |
| --- | --- | --- |
| Loops and accumulators, traced line by line | Counting steps, growth patterns, timing | Writing small programs from a blank file |

**Refreshers**

- An *accumulator* is a name that you keep rebinding to build up a result inside a loop.
- `import` makes another module's tools available, and `time`, used here, comes with Python, so there is nothing to install.

The **input size**, written $n$, is how many items the program has to handle. Array tools for numerical work come later, so everything here uses plain loops.

---

### Entry Prediction

> [!question] Commit before reading on
>
> 
>
```python
steps = 0
for i in range(n):
    for j in range(n):
        steps = steps + 1
```
>
> 1. With `n = 10`, `steps` ends at 100. What is it with `n = 1000`?
> 2. If this loop takes 0.03 seconds for `n = 1000`, roughly how long will it take for `n = 4000`: 0.12 seconds or 0.48 seconds?

> [!check]- Answer & Why
>
> 1. **1,000,000.** For each of the 1000 values of `i`, the inner loop runs 1000 times.
> 2. **About 0.48 seconds.** The input grew 4 times, but *both* loops grew 4 times, so the work grew $4 \times 4 = 16$ times.
>
> If you chose 0.12, you assumed time grows in step with input. That is true for some programs, but not this one.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: handshakes and name tags

A room has $n$ guests and $n$ chairs.

- **Name tags:** you give each guest one tag. With 10 guests you do 10 actions.
- **Chair trials:** each guest tries every chair. With 10 guests you do $10 \times 10 = 100$ actions.

Double the guests (and chairs) to 20. Tags need 20 actions, which is **2 times** as many. Chair trials need 400, which is **4 times** as many.

#### Representational: put a counter in the loop

A **basic operation** is a small piece of work that costs about the same however big $n$ is, such as one addition or one comparison. To measure work, pick the basic operation that repeats the most and count how often it runs.

A **step counter** is an accumulator that does this counting for you. Save this as `count_steps.py`:

```python
def single_steps(n):
    steps = 0
    for i in range(n):
        steps = steps + 1
    return steps

def nested_steps(n):
    steps = 0
    for i in range(n):
        for j in range(n):
            steps = steps + 1
    return steps

assert single_steps(3) == 3
assert nested_steps(3) == 9

n = 10
while n <= 1000:
    print(n, single_steps(n), nested_steps(n))
    n = n * 10
```

Run `python count_steps.py`:

```plaintext
10 10 100
100 100 10000
1000 1000 1000000
```

#### Worked trace: `nested_steps(3)`

A **nested** loop is a loop inside another loop. Trace it as you did before:

| `i` (outer) | `j` values (inner) | Times the counter line runs | `steps` afterwards |
| --- | --- | --- | --- |
| start | none | 0 | 0 |
| 0 | 0, 1, 2 | 3 | 3 |
| 1 | 0, 1, 2 | 3 | 6 |
| 2 | 0, 1, 2 | 3 | 9 |

The key row-by-row fact: `j` **starts again from 0** every time `i` moves on. So the total is (number of outer passes) × (inner passes each time) $= 3 \times 3$.

```mermaid
flowchart TD
    A["steps = 0"] --> B{"Another i in range(n)?"}
    B -- "yes" --> C{"Another j in range(n)?"}
    C -- "yes" --> D["steps = steps + 1"]
    D --> C
    C -- "no: inner loop finished" --> B
    B -- "no" --> E["return steps"]
```

#### Picture what doubling does

**Doubling n: one row compared with a full grid (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 220" role="img">  
<title>Doubling n: one row compared with a full grid (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="`#888888`">  
<text x="20" y="28">n = 3: 9 steps</text>  
<text x="150" y="28">n = 6: 36 steps</text>  
<text x="285" y="100">nested: 4 times</text>  
<text x="285" y="115">as much work</text>  
<text x="285" y="192">single: 2 times</text>  
<text x="285" y="207">as much work</text>  
</g>  
<g fill="`#4a90d9`" fill-opacity="0.35">  
<rect x="20" y="40" width="60" height="60" />  
<rect x="150" y="40" width="60" height="60" />  
<rect x="210" y="100" width="60" height="60" />  
<rect x="20" y="185" width="60" height="20" />  
<rect x="150" y="185" width="60" height="20" />  
</g>  
<g fill="`#e8a33d`" fill-opacity="0.35">  
<rect x="210" y="40" width="60" height="60" />  
<rect x="150" y="100" width="60" height="60" />  
<rect x="210" y="185" width="60" height="20" />  
</g>  
<g stroke="`#888888`" stroke-width="1" fill="none">  
<path d="M20 40H80V100H20Z M40 40V100 M60 40V100 M20 60H80 M20 80H80" />  
<path d="M150 40H270V160H150Z M170 40V160 M190 40V160 M230 40V160 M250 40V160 M150 60H270 M150 80H270 M150 120H270 M150 140H270" />  
<path d="M20 185H80V205H20Z M40 185V205 M60 185V205" />  
<path d="M150 185H270V205H150Z M170 185V205 M190 185V205 M210 185V205 M230 185V205 M250 185V205" />  
</g>  
<path d="M210 40V160 M150 100H270" stroke="`#888888`" stroke-width="3" fill="none" />  
</svg>

Each small square is one run of the counter line. The top grids have shape (rows, columns) = $(n, n)$. Doubling $n$ doubles **both sides**, giving four copies of the old grid.

#### Abstract: the rule

| Loop shape | Count | Name | When $n$ doubles |
| --- | --- | --- | --- |
| One loop over `range(n)` | $n$ | **linear** growth | count × 2 |
| Loop over `range(n)` inside another | $n \times n$ | **quadratic** growth | count × 4 |

More generally, when $n$ becomes $k$ times bigger, linear work becomes $k$ times bigger and quadratic work $k \times k$ times bigger.

---

### First-Principles Mechanism & Misconceptions

#### Checking with a clock

The counter predicts. A clock tests the prediction.

`time.perf_counter()` returns a precise clock reading in seconds, as a floating-point number. The reading alone means nothing, because its starting point is arbitrary. The **difference** between two readings is the time that passed.

Save as `time_growth.py`:

```python
import time

def single_steps(n):
    steps = 0
    for i in range(n):
        steps = steps + 1
    return steps

def nested_steps(n):
    steps = 0
    for i in range(n):
        for j in range(n):
            steps = steps + 1
    return steps

n = 500
while n <= 4000:
    start = time.perf_counter()
    single_steps(n)
    single_seconds = time.perf_counter() - start

    start = time.perf_counter()
    nested_steps(n)
    nested_seconds = time.perf_counter() - start

    print(n, "single:", single_seconds, "nested:", nested_seconds)
    n = n * 2
```

Keep `print` **outside** the two timed stretches, or you will time the printing too.

#### Reading the results

These are from one run on a Linux cloud machine with Python 3.13, rounded. Your seconds will differ.

| $n$ | Single (seconds) | Change | Nested (seconds) | Change |
| --- | --- | --- | --- | --- |
| 500 | 0.000017 |  | 0.0076 |  |
| 1000 | 0.000032 | 1.9× | 0.026 | 3.5× |
| 2000 | 0.000040 | 1.2× | 0.078 | 3.0× |
| 4000 | 0.000076 | 1.9× | 0.33 | 4.2× |

Python may show a small number as `1.7e-05`, which means $1.7 \div 100000 = 0.000017$.

The changes are **near** 2 and 4, not exact. The computer is also doing other things, and very short timings wobble the most. The counts are exact; timings are measurements. Run a timing several times before trusting it.

#### Why it happens

Running time is roughly:

$$
\text{seconds} \approx \text{number of steps} \times \text{seconds per step}
$$

The **seconds per step** depends on the machine and on what each step does. The **number of steps** depends on how the loops are built. As $n$ gets large, a faster machine lowers every time, but quadratic work still becomes about 4 times longer when $n$ doubles.

#### Misconception 1: "Fewer lines of code means faster code"

Both functions below count the cells on one diagonal of an $(n, n)$ grid: the cells where `row + col == n - 1`.

> [!question] Predict  
> Which is faster for `n = 2000`: `diagonal_short` or `diagonal_long`?
>
> 
>
```python
def diagonal_short(n):
    found = 0
    for row in range(n):
        for col in range(n):
            if row + col == n - 1:
                found = found + 1
    return found

def diagonal_long(n):
    found = 0
    for row in range(n):
        col = n - 1 - row
        if col >= 0:
            if col < n:
                found = found + 1
    return found
```

> [!check]- Answer & Why  
> **Refute:** `diagonal_long` wins. In the same test setup it took about 0.00012 seconds, against 0.16 seconds for `diagonal_short`, roughly 1,300 times faster.
>
> **Why:** the short one checks all $2000 \times 2000 = 4{,}000{,}000$ cells. The long one rearranges `row + col == n - 1` into `col = n - 1 - row` and goes straight to the one useful cell in each row: 2000 passes.
>
> **Repair:** do not count lines on the page. Count **how many times lines run**.

#### Misconception 2: "Doubling the input always doubles the runtime"

> [!question] Predict  
> `nested_steps(10)` returns 100. What does `nested_steps(20)` return, and why is it not 200?

> [!check]- Answer & Why  
> **Refute:** it returns **400**.
>
> **Why:** there are twice as many outer passes, *and* each one now does twice as much inner work: $2 \times 2 = 4$.
>
> **Repair:** before predicting, ask which loop limits depend on $n$. One such loop gives ×2. Two nested ones give ×4.

#### Boundary: counts rank growth, not seconds

Here `heavy_linear` does 20 steps per item, so its count is $20n$. That is still linear. `plain_quadratic` has count $n \times n$. Each was called 1000 times so the clock had enough to measure.

```python
def heavy_linear(n):
    steps = 0
    for i in range(n):
        for k in range(20):
            steps = steps + 1
    return steps

def plain_quadratic(n):
    steps = 0
    for i in range(n):
        for j in range(n):
            steps = steps + 1
    return steps
```

| $n$ | Linear count | Quadratic count | Linear (s, 1000 calls) | Quadratic (s, 1000 calls) | Faster |
| --- | --- | --- | --- | --- | --- |
| 5 | 100 | 25 | 0.0013 | 0.0005 | **quadratic** |
| 20 | 400 | 400 | 0.0060 | 0.0060 | tie |
| 80 | 1,600 | 6,400 | 0.027 | 0.10 | linear |
| 320 | 6,400 | 102,400 | 0.11 | 1.92 | linear |

On tiny inputs, the method with the worse growth can win. As $n$ keeps rising, it falls further and further behind.

The counting model also **breaks** if one line hides a lot of work. A line such as `total = nested_steps(n)` looks like one step but performs $n \times n$ steps inside. Count what a called function does.

---

### Contrasting Cases

#### Case A: two loops, one after the other (linear)

```python
for i in range(n):
    steps = steps + 1
for j in range(n):
    steps = steps + 1
```

Count: $n + n = 2n$. Doubling $n$ doubles it.

#### Case B: two loops, one inside the other (quadratic)

```python
for i in range(n):
    for j in range(n):
        steps = steps + 1
```

Count: $n \times n$. **Sequential loops add; nested loops multiply.**

#### Non-example: nested, but not quadratic

```python
for i in range(n):
    for j in range(3):
        steps = steps + 1
```

Count: $3n$. The inner limit stays at 3 however large $n$ gets, so this is linear. "Two indented loops" is not enough: check what each limit depends on.

#### Faded example 1: fill in the counts

```python
def mixed_steps(n):
    steps = 0
    for i in range(n):
        steps = steps + 1
    for i in range(n):
        for j in range(n):
            steps = steps + 1
    return steps
```

> [!question] Complete the blanks  
> The first loop contributes ___. The nested pair contributes $n \times n$. For `n = 10`, `100` and `1000`, the totals are ___, ___ and ___. The growth is mainly ___.

> [!check]- Answer & Why  
> The first loop contributes $n$. The totals are **110**, **10,100** and **1,001,000**. The growth is mainly **quadratic**.
>
> At $n = 1000$, the single loop supplies only 1,000 of 1,001,000 steps. The fastest-growing part dominates.

#### Faded example 2: fill in the timer

> [!question] Complete the two blanks
>
> 
>
```python
start = ______
nested_steps(1000)
seconds = ______
```

> [!check]- Answer & Why
>
> 
>
```python
start = time.perf_counter()
nested_steps(1000)
seconds = time.perf_counter() - start
```
>
> Read the clock before and after, then subtract the earlier reading from the later one. The file also needs `import time` and the function definition.

#### Shape-debugging exercise

> [!question] Find the bug  
> This should visit every cell of a grid with shape `(n_rows, n_cols)`.
>
> 
>
```python
def count_cells(n_rows, n_cols):
    steps = 0
    for row in range(n_rows):
        for col in range(n_rows):
            steps = steps + 1
    return steps
```
>
> 1. What does `count_cells(3, 5)` return?
> 2. Which row-major positions (`row * n_cols + col`, with `n_cols = 5`) does this loop visit?
> 3. Fix the bug. Why would testing only `count_cells(4, 4)` miss it?

> [!check]- Answer & Why
>
> 1. **9**, but the grid has $3 \times 5 = 15$ cells.
> 2. **0, 1, 2, 5, 6, 7, 10, 11, 12.** The last two columns of every row are skipped.
> 3. The inner line should be `for col in range(n_cols):`. On a square grid, `n_rows` equals `n_cols`, so the wrong name gives the right number.
>
> **Habit:** test grid code with unequal sides, such as `assert count_cells(3, 5) == 15`. The count here is `n_rows * n_cols`. It grows 4 times when both sides double, but only 2 times when one side doubles.

---

### Exit Check (Unassisted Production)

Work without looking back. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Explain in two sentences why nested loops over `range(n)` do 4 times the work when $n$ doubles.

> [!check]- Answer & Why  
> The inner loop runs completely once for every outer pass, so the count is $n \times n$. Doubling $n$ doubles the number of outer passes and also the length of each inner run, giving $2n \times 2n = 4 \times n \times n$.

> [!question] 2. Discrimination  
> Label each as linear or quadratic in $n$, and give its count.
>
> - **P:** one loop over `range(5 * n)`
> - **Q:** a loop over `range(n)` containing a loop over `range(100)`
> - **R:** a loop over `range(n)` containing a loop over `range(2 * n)`
> - **S:** three separate loops over `range(n)`, one after another

> [!check]- Answer & Why
>
> - **P:** linear, $5n$. One loop with a fixed multiple of $n$.
> - **Q:** linear, $100n$. The inner limit does not depend on $n$.
> - **R:** quadratic, $2 \times n \times n$. Both limits grow with $n$.
> - **S:** linear, $3n$. Sequential loops add.

> [!question] 3. Blank-file production, with a link to loop tracing  
> Create `pair_steps.py` from an empty file. It must:
>
> 1. Define `count_pairs(n)`, with an outer loop `for i in range(n)`, an inner loop `for j in range(i)`, and a step counter.
> 2. `assert` the result for `n = 3`, after you work it out in a state table.
> 3. Print the counts for 10, 100 and 1000, after you predict them.
> 4. Time `n = 1000` and `n = 2000`, and print both times.
>
> Then decide: is the growth linear or quadratic?

> [!check]- Answer & Why  
> State table for `n = 3`:
>
| `i` | `j` values | `steps` afterwards |
| --- | --- | --- |
| 0 | none | 0 |
| 1 | 0 | 1 |
| 2 | 0, 1 | 3 |
>
> 
>
```python
import time

def count_pairs(n):
    steps = 0
    for i in range(n):
        for j in range(i):
            steps = steps + 1
    return steps

assert count_pairs(3) == 3

n = 10
while n <= 1000:
    print(n, count_pairs(n))
    n = n * 10

n = 1000
while n <= 2000:
    start = time.perf_counter()
    count_pairs(n)
    seconds = time.perf_counter() - start
    print(n, seconds)
    n = n * 2
```
>
> The counts are **45**, **4,950** and **499,500**. The growth is **quadratic**. The inner loop averages about half of $n$ passes, so the total is about half of $n \times n$. Halving the count does not change the pattern: doubling $n$ still multiplies the work by about 4. Your timing ratio should be near 4, allowing for noise.

> [!question] 4. Transfer: forecasting  
> A program takes 2 seconds on 1,000 records. Estimate its time on 5,000 records (a) if its work is linear and (b) if it is quadratic. Assume growth of the steps is what dominates the time.

> [!check]- Answer & Why  
> The input is 5 times bigger.
>
> - (a) $2 \times 5 = 10$ seconds.
> - (b) $2 \times 5 \times 5 = 50$ seconds.
>
> These are estimates, since real timings vary.

> [!question] 5. Transfer: when does the winner change?  
> Method A takes $100n$ steps and Method B takes $n \times n$ steps. Each step costs the same. Which does less work at $n = 10$ and at $n = 1000$? At what positive $n$ do they tie?

> [!check]- Answer & Why
>
> - At $n = 10$: A does 1,000 and B does 100, so **B** wins.
> - At $n = 1000$: A does 100,000 and B does 1,000,000, so **A** wins.
> - Tie: $100n = n \times n$. Divide both sides by $n$ (allowed because $n$ is positive) to get $n = 100$.
>
> The quadratic method can be the better choice for small inputs. You need the expected input size to choose.

---

### Retention Anchors

**Primitives**

- **Basic operation:** work whose cost does not depend on $n$.
- **Step counter:** an accumulator that counts how often that work runs.
- **Timer:** `start = time.perf_counter()`, run the work, then `time.perf_counter() - start`.

**Causal edges**

- Loops one after another → counts **add**.
- Loops nested → counts **multiply**.
- One limit grows with $n$ → **linear** → double the input, double the work.
- Two nested limits grow with $n$ → **quadratic** → double the input, four times the work.

**Refuted**

- ~~Fewer lines means faster~~ → count how often lines run.
- ~~Double the input, double the time~~ → it depends on the loop structure.

**Boundary**

- Counts rank growth; they do not give seconds.
- On tiny inputs, the worse-growing method may win.
- A single line that calls a function may hide many steps.
